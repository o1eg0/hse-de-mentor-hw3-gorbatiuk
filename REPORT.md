# Отчет по лабораторной работе: сквозной пайплайн

- **Курс:** Семинар наставника, ДЗ 3 (модуль 2, ИД 26)
- **Автор:** Горбатюк Олег
- **Репозиторий:** https://github.com/o1eg0/hse-de-mentor-hw3-gorbatiuk
- **Образ:** `ghcr.io/o1eg0/hse-de-mentor-hw3-gorbatiuk`

---

## Занятие 1

### Шаг 0. Подготовка

Залил стартовый код в репозиторий и поднял локальный стенд с JCR через `docker compose up -d`.

### Шаг 2. Первый workflow: lint + test

Собрал `.github/workflows/ci.yml` с джобой `lint-test` (`ruff check app` и `pytest app/tests -v`):

![Зеленый прогон lint-test](docs/lesson1-step2-actions-green.png)

### Шаги 3-4. Сборка образа и Trivy

Добавил джобу `docker` со сборкой образа и проверкой Trivy на `CRITICAL`. Со старым базовым образом `python:3.8-slim` пайплайн упал на 9 критических уязвимостях:

![Падение Trivy на python:3.8-slim](docs/lesson1-step4-trivy-red.png)

Заменил базовый образ в `app/Dockerfile` на `python:3.12-slim`, после чего скан прошел чисто:

![Зеленый прогон после смены базового образа](docs/lesson1-step4-trivy-green.png)

### Шаг 5. Публикация в GHCR

Добавил `packages: write`, логин через `docker/login-action@v3` и пуш образа с двумя тегами (`latest` и хэш коммита), перевел пакет в `Public`:

![Пакет в GHCR](docs/lesson1-step5-ghcr-package.png)

![Два тега пакета в GHCR](docs/lesson1-step5-ghcr-tags.png)

### Шаг 6. Кэширование через Artifactory

Настроил в JCR remote-репозиторий `docker-ghcr` на `https://ghcr.io` и виртуальный репозиторий `docker` поверх него. Проверил скачивание образа через `localhost:8081/docker/...`, слои появились в `docker-ghcr-cache`:

![Репозитории в JCR](docs/lesson1-step6-repos.png)

![Кэш образа в docker-ghcr-cache](docs/lesson1-step6-artifactory-cache.png)

### Шаг 7. Деплой

Поднял `demo-app` через `docker-compose.deploy.yml` (на Mac с `aarch64` добавил `platform: linux/amd64`, так как раннер GitHub собирает `amd64`) и сверил хэш версии с последним коммитом:

```bash
$ curl localhost:8080/health
{"status":"ok"}

$ curl localhost:8080
{"service":"demo-app","version":"f1831c4c8884bad7aca76790d3b04c3577fb0ba8"}

$ git log --oneline -n 1
f1831c4 ci: публикация образа

$ docker compose -f docker-compose.deploy.yml ps
NAME       IMAGE                                                            COMMAND                  SERVICE   CREATED         STATUS         PORTS
demo-app   localhost:8081/docker/o1eg0/hse-de-mentor-hw3-gorbatiuk:latest   "python -m flask --a…"   app       3 seconds ago   Up 3 seconds   0.0.0.0:8080->8000/tcp, [::]:8080->8000/tcp
```

---

## Занятие 2

### Задание 1. Кэширование зависимостей и слоев

Включил кэш `pip` в `setup-python@v5` и перевел сборку образа на Buildx с кэшем слоев `type=gha`:

```yaml
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: app/requirements-dev.txt
```

```yaml
      - uses: docker/setup-buildx-action@v3

      - name: Build image
        uses: docker/build-push-action@v6
        with:
          context: app
          load: true
          push: false
          build-args: APP_VERSION=${{ steps.ver.outputs.version }}
          tags: ghcr.io/o1eg0/hse-de-mentor-hw3-gorbatiuk:ci-${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      # ... скан Trivy и Login to GHCR ...

      - name: Push image
        uses: docker/build-push-action@v6
        with:
          context: app
          push: true
          build-args: APP_VERSION=${{ steps.ver.outputs.version }}
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
```

Пуш оставил в `build-push-action` (`push: true`), но отдельным шагом после Trivy, чтобы не пушить образ до проверки на уязвимости (при пуше слои берутся из кэша и заново не собираются)

Первый прогон `docker` занял `58s` (`Build image` - `19s`), второй уже с кэшем - `43s` (`Build image` - `5s`). Второй прогон быстрее, так как слой с установкой `pip`-зависимостей подтянулся из кэша, а не собирался заново

![Джоба docker до прогрева кэша (58s, Build image 19s)](docs/lesson2-task1-docker-before.png)

![Джоба docker на прогретом кэше (43s, Build image 5s)](docs/lesson2-task1-docker-after.png)

### Задание 2. Версия из git-тега

Добавил триггер `tags: ["v*"]`, шаг вычисления версии (на теге срезает `v`, на ветке берет хэш коммита) и `docker/metadata-action@v5`:

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]
```

```yaml
      - name: Compute app version
        id: ver
        run: |
          if [[ "${{ github.ref_type }}" == "tag" ]]; then
            echo "version=${GITHUB_REF_NAME#v}" >> "$GITHUB_OUTPUT"
          else
            echo "version=$GITHUB_SHA" >> "$GITHUB_OUTPUT"
          fi

      - name: Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/o1eg0/hse-de-mentor-hw3-gorbatiuk
          tags: |
            type=sha,prefix=sha-,format=long
            type=semver,pattern={{version}}
            type=raw,value=latest,enable={{is_default_branch}}
```

Отправил тег `v0.1.0`, скачал образ `:0.1.0` через JCR, переключил на него `docker-compose.deploy.yml` и проверил ответ:

```bash
$ docker pull --platform linux/amd64 localhost:8081/docker/o1eg0/hse-de-mentor-hw3-gorbatiuk:0.1.0
Status: Downloaded newer image for localhost:8081/docker/o1eg0/hse-de-mentor-hw3-gorbatiuk:0.1.0

$ docker compose -f docker-compose.deploy.yml up -d
$ curl localhost:8080
{"service":"demo-app","version":"0.1.0"}
```

![Тег 0.1.0 в списке версий GHCR](docs/lesson2-task2-ghcr-tags.png)

### Задание 3. HIGH-находки и .trivyignore

- **Ответ на вопрос шага 1:** почти все `HIGH`-уязвимости находятся не в нашем Python-приложении, а в системных пакетах Debian внутри базового образа (`util-linux`, `ncurses`, `perl-base`), и у них стоит статус `affected` или `fix_deferred`. Починить их все сразу не выйдет, потому что для этих пакетов в самом Debian еще не вышли исправленные версии.
- **Что осталось после `ignore-unfixed: true`:** на актуальном `python:3.12-slim` с `ignore-unfixed: true` в CI осталось `0` уязвимостей с доступным фиксом (для локальных сборок заодно добавил `app/.dockerignore`, чтобы через `COPY . .` в образ не попадал локальный `venv/`). Вариант с точечным `apt-get upgrade` в `Dockerfile` хорош тем, что быстро закрывает конкретный системный пакет до обновления базового образа, но добавляет лишний слой и со временем хуже воспроизводится; в нашем случае обновлять ничего не пришлось, оставил подключенный `.trivyignore` под будущие осознанные исключения:

```text
# По одному CVE на строку: причина и когда пересмотреть
# На python:3.12-slim с ignore-unfixed fixed HIGH/CRITICAL сейчас нет (venv исключен в .dockerignore)
```

### Задание 4. Починка сломанного пайплайна

Три ошибки в `broken.yml`:
1. Лишний отступ у строки `- run: ruff check app` (битый YAML, workflow падал сразу без запуска джоб) -> выровнял отступ по остальным шагам.
2. Заглавные буквы в `IMAGE: ghcr.io/.../DEMO-APP` (Docker требует нижний регистр в имени образа) -> заменил на строчное имя репозитория.
3. Не было логина в реестр перед `Push image` (`denied: permission_denied`) -> добавил шаг `docker/login-action@v3` с `GITHUB_TOKEN`.

Дождался зеленого прогона и удалил `broken.yml`, чтобы он не дублировал основной `ci.yml`.

![Зеленый прогон исправленного broken.yml](docs/lesson2-task4-broken-green.png)

### Задание 5. Smoke-тест в пайплайне

Добавил джобу `smoke` после `docker`: она скачивает только что собранный образ по `sha`-тегу, запускает контейнер и проверяет `/health` и версию на `/`:

```yaml
  smoke:
    needs: docker
    runs-on: ubuntu-latest
    steps:
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Run container and check endpoints
        run: |
          IMAGE="ghcr.io/o1eg0/hse-de-mentor-hw3-gorbatiuk:sha-${GITHUB_SHA}"
          docker pull "$IMAGE"
          docker run -d --name smoke -p 8000:8000 "$IMAGE"
          for i in $(seq 1 15); do
            if curl -s http://localhost:8000/health >/dev/null 2>&1; then
              break
            fi
            sleep 1
          done
          curl -sf http://localhost:8000/health | tee /tmp/health.json
          echo ""
          grep -q '"status":"ok"' /tmp/health.json
          curl -sf http://localhost:8000/ | tee /tmp/index.json
          echo ""
          grep -q "${{ needs.docker.outputs.version }}" /tmp/index.json

      - name: Show container logs on failure
        if: failure()
        run: docker logs smoke
```

Для проверки временно вернул код `500` из `/health` - джоба `smoke` упала. Вернул `200` обратно - прогон зеленый, в логе шага виден JSON ответа:

```text
{"status":"ok"}
{"env":"prod","service":"demo-app","version":"1.0.1"}
```

![Падение smoke при статусе 500 на /health](docs/lesson2-task5-smoke-red.png)

![Зеленый прогон smoke после починки /health](docs/lesson2-task5-smoke-green.png)

### Задание 6. Promotion: staging -> release

Завел в JCR два локальных Docker-репозитория (`docker-staging-local` и `docker-release-local`), запушил версию `1.0.0` в `staging` и скопировал ее в `release` через `jf rt docker-promote`:

```bash
$ jf rt docker-promote hse-de-mentor-hw3-gorbatiuk docker-staging-local docker-release-local \
    --source-tag=1.0.0 --target-tag=1.0.0 --copy
01:00:31 [Info] Promoted image hse-de-mentor-hw3-gorbatiuk to: docker-release-local repository.

$ jf rt s "docker-release-local/hse-de-mentor-hw3-gorbatiuk/1.0.0/*"
[
  {
    "path": "docker-release-local/hse-de-mentor-hw3-gorbatiuk/1.0.0/list.manifest.json",
    "type": "file",
    "size": 856
  },
  {
    "path": "docker-release-local/hse-de-mentor-hw3-gorbatiuk/1.0.0/manifest.json",
    "type": "file",
    "size": 1810
  }
]
```

Обновленный `docker-compose.deploy.yml`:

```yaml
# Деплой приложения: образ через Artifactory (release)
services:
  app:
    image: localhost:8081/docker-release-local/hse-de-mentor-hw3-gorbatiuk:1.0.0
    platform: linux/amd64
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

**Ответ на вопрос:** при `promotion` образ не собирается и не загружается с машины заново: Artifactory просто копирует внутри себя из `staging` в `release` тот самый манифест и слои (с тем же `sha256`), которые уже прошли CI и тесты. Если пушить через `docker push` напрямую в `release`, туда можно случайно залить любую локальную непроверенную сборку.

![Образы в репозитории docker-release-local](docs/lesson2-task6-release-repo.png)

### Задание 7. Откат на предыдущую версию

Выпустил версию `v1.0.1` (добавил поле `"env": "prod"` в ответ `/`), провел ее в `docker-release-local` и выкатил. Затем откатился обратно на `1.0.0` без правки кода и без пересборки, просто переключив тег в `docker-compose.deploy.yml`:

```bash
# До отката (версия 1.0.1):
$ curl -s localhost:8080
{"env":"prod","service":"demo-app","version":"1.0.1"}

# Откат на 1.0.0:
$ sed -i '' 's|:1.0.1|:1.0.0|' docker-compose.deploy.yml
$ docker compose -f docker-compose.deploy.yml up -d

# После отката (+-12 сек):
$ curl -s localhost:8080
{"service":"demo-app","version":"1.0.0"}
```

**Ответы на вопросы:**
1. Откат занял +-12 сек (пересоздание контейнера из уже готового образа), тогда как полный цикл выпуска новой версии через коммит, CI и promotion занимает 1.5-2 минуты.
2. Если бы образы собирались прямо на сервере при деплое, пришлось бы откатывать код и заново запускать `docker build`: это намного дольше, сборка может упасть, если недоступен PyPI или репозитории Debian, а нефиксированные подзависимости могут поставиться уже других версий.
3. Тег `latest` перезаписывается новой сборкой и после плохого релиза уже смотрит на сломанную версию, а по фиксированному тегу `1.0.0` или `sha-...` в реестре всегда лежит конкретный старый рабочий образ.

### Задание 8. Полный цикл (зачетное)

Проверка по чек-листу:

- [x] в репозитории нет лишних или сломанных workflow (`broken.yml` удален, в [`.github/workflows/`](.github/workflows) остался только [`ci.yml`](.github/workflows/ci.yml)):

![Содержимое .github/workflows](docs/lesson2-task8-1-workflows.png)

- [x] в корне лежит [`.trivyignore`](.trivyignore) с поясняющим комментарием:

![Файл .trivyignore](docs/lesson2-task8-2-trivyignore.png)

- [x] пайплайн зеленый и по ветке `main`, и по релизным тегам `v1.0.0` / `v1.0.1` (`lint-test`, `docker`, `smoke`):

![Зеленые прогоны по ветке main и тегам v1.0.0 / v1.0.1](docs/lesson2-task8-3-actions-runs.png)

- [x] [`docker-compose.deploy.yml`](docker-compose.deploy.yml) смотрит в `docker-release-local` Artifactory:

![docker-compose.deploy.yml](docs/lesson2-task8-4-deploy-file.png)

- [x] релизы `1.0.0` и `1.0.1` опубликованы в GHCR и проведены в `docker-release-local`, откат к `1.0.0` занимает +-12 сек (< 1 минуты):

![Релизные теги 1.0.0 и 1.0.1 в GHCR](docs/lesson2-task8-5-ghcr-releases.png)

```bash
$ curl -s localhost:8080/health
{"status":"ok"}

$ curl -s localhost:8080
{"service":"demo-app","version":"1.0.0"}

$ docker compose -f docker-compose.deploy.yml ps
NAME       IMAGE                                                                   COMMAND                  SERVICE   CREATED          STATUS         PORTS
demo-app   localhost:8081/docker-release-local/hse-de-mentor-hw3-gorbatiuk:1.0.0   "python -m flask --a…"   app       13 seconds ago   Up 2 seconds   0.0.0.0:8080->8000/tcp, [::]:8080->8000/tcp
```
