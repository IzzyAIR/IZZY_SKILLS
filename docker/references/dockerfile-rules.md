# Правила Dockerfile

Правила по инструкциям, безопасность, соответствие ID проверок, частые ошибки и чек-лист ревью.
Номера D1–D16 — из таблицы в SKILL.md.

## Содержание

- [Инструкции](#инструкции)
- [Безопасность](#безопасность)
- [ID проверок](#id-проверок)
- [Частые ошибки](#частые-ошибки)
- [Чек-лист ревью](#чек-лист-ревью)

## Инструкции

Комментарий в Dockerfile — только целой строкой, начиная с `#`. Текст после инструкции
(`COPY a b ./  # пояснение`) считается её аргументами и ломает сборку.

### FROM

```dockerfile
# плохо: неявный latest
FROM node
# плохо
FROM node:latest
# хорошо
FROM node:24-alpine
# лучше для prod: неизменяемый образ
FROM node:24-alpine@sha256:...
# стадии называй по смыслу: deps, build, test, runtime
FROM node:24-alpine AS build
```

- `AS` пиши в том же регистре, что `FROM` (BuildKit `FromAsCasing`).
- Версию держи в `ARG` до первого `FROM`, если она нужна нескольким стадиям.
  Такой `ARG` виден только в строках `FROM`. Внутри стадии его нужно объявить заново: `ARG NODE_VERSION`.
- `--platform=$BUILDPLATFORM` ставь только на стадии, которые умеют кросс-компилировать (Go, Rust,
  .NET, JS-бандлы). Не ставь на runtime-стадию.
- Выбор рантайм-образа:

| Образ | Shell | Пакетный менеджер | Когда |
|---|---|---|---|
| `*-alpine` | да (ash) | apk | Node, Go, статические бинарники. Libc — musl |
| `*-slim` (Debian) | да (bash) | apt | Python, Ruby, всё с glibc-зависимостями |
| distroless (`gcr.io/distroless/*`) | нет | нет | Go, Java, Node, Python в prod |
| chiseled (`*-noble-chiseled`) | нет | нет | .NET в prod |
| `scratch` | нет | нет | Статический бинарник, сам добавляешь CA и tzdata |

### RUN

```dockerfile
# Плохо: update в отдельном слое закешируется и устареет
RUN apt-get update
RUN apt-get install -y curl

# Хорошо: один слой, без рекомендованных пакетов, кеш удалён в том же RUN
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

# Alpine
RUN apk add --no-cache curl ca-certificates

# Конвейер должен падать при ошибке
# Debian/Ubuntu
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
# Alpine
SHELL ["/bin/ash", "-eo", "pipefail", "-c"]
RUN curl -fsSL https://example.com/file | tar -xz
```

- Пакеты сортируй по алфавиту, по одному на строку в длинных списках.
- Закрепление версий apt/apk (hadolint DL3008 / DL3018) ломается, когда репозиторий удаляет старую
  версию. Допустимо не закреплять, если закреплён базовый образ. Тогда поставь
  `# hadolint ignore=DL3008` над `RUN` и упомяни это в «Допущениях».
- Не используй `sudo`, `apt-get upgrade` / `dist-upgrade` (обновляй базовый образ), `cd`
  (используй `WORKDIR`).
- Объединяй связанные команды. Не объединяй всё подряд: отдельный слой для зависимостей нужен кешу.

### COPY и ADD

```dockerfile
# хорошо
COPY package.json package-lock.json ./
COPY --chmod=755 entrypoint.sh /usr/local/bin/
COPY --from=build /out/app /app
# слой не зависит от предыдущих, лучше переиспользуется
COPY --link --from=build /out/app /app
# ADD — только для распаковки локального архива
ADD app.tar.gz /opt/
# URL — только с checksum
ADD --checksum=sha256:<hash> https://example.com/tool.tar.gz /tmp/
```

- `COPY . .` ставь после установки зависимостей.
- Не копируй стадию целиком (`COPY --from=build /app /app`), если там исходники и инструменты.
  Копируй артефакты. Исключение — шаблон Python с uv, где в `/app` только код и `.venv`.
- `--chown` ставь только на то, куда приложение пишет. Код, принадлежащий root и доступный
  только на чтение, нельзя подменить из взломанного процесса.

### WORKDIR, ENV, ARG

- `WORKDIR` — абсолютный путь. Каталог создаётся автоматически, владелец root.
- `ENV KEY=value`, а не `ENV KEY value` (BuildKit `LegacyKeyValueFormat`).
- `ARG` не хранит секреты: значение видно в `docker history` и в provenance.
- Значения `ENV` остаются в образе и видны в `docker inspect`. Только несекретные настройки.

### USER

```dockerfile
# Debian / Ubuntu
RUN useradd --system --uid 10001 --no-create-home app
USER 10001

# Alpine
RUN addgroup -S -g 10001 app && adduser -S -u 10001 -G app app
USER 10001

# Готовые пользователи: node = 1000 (node:*), nonroot = 65532 (distroless),
# $APP_UID = 1654 (.NET chiseled). Пиши числом: USER 1000, USER 65532:65532
```

- Числовой UID нужен Kubernetes `runAsNonRoot: true`: по имени он не проверит, что это не root.
- `USER` ставь в финальной стадии после всех `RUN`, которым нужен root.
- Каталоги для записи (`/app/data`, `/tmp/cache`) создай и отдай пользователю до `USER`.
  Лучше — монтируй том или `tmpfs` при запуске.

### CMD и ENTRYPOINT

```dockerfile
# плохо: shell-форма, PID 1 — sh, SIGTERM не дойдёт до node
CMD node server.js
# плохо: npm не передаёт сигналы надёжно
CMD ["npm", "start"]
# хорошо
CMD ["node", "server.js"]
# исполняемый файл
ENTRYPOINT ["/app"]
# аргументы по умолчанию к ENTRYPOINT
CMD ["--port", "8080"]
```

- Процесс с PID 1 не получает обработчиков сигналов по умолчанию. Приложение должно обрабатывать
  SIGTERM само, иначе используй `docker run --init` или `tini`.
- Скрипт-обёртка заканчивается `exec "$@"`.

### EXPOSE, HEALTHCHECK, LABEL

```dockerfile
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD ["wget", "-qO-", "http://127.0.0.1:8080/health"]
ARG VERSION=dev
ARG REVISION=unknown
LABEL org.opencontainers.image.source="https://github.com/org/repo" \
      org.opencontainers.image.version="$VERSION" \
      org.opencontainers.image.revision="$REVISION"
```

- `EXPOSE` только документирует. Порт публикует `docker run -p`.
- Порты ниже 1024 Docker разрешает не-root процессам, а другие среды (Kubernetes с некоторыми
  runtime, Podman rootless) — не всегда. Бери 8080, 8000, 3000.
- `HEALTHCHECK` лёгкий: проверка процесса, а не всей БД. Инструмент проверки (`wget`, `curl`) должен
  быть в образе. В alpine `wget` есть в busybox, в slim нет ни того, ни другого — используй рантайм
  (`node -e`, `python -c`).
- `MAINTAINER` устарел — `LABEL org.opencontainers.image.authors=...`.

## Безопасность

### Секреты

```dockerfile
# critical: секрет в образе навсегда, даже если удалить в следующем слое
ENV API_KEY=sk_live_123
ARG NPM_TOKEN
COPY .env .
RUN echo "$TOKEN" > /root/.npmrc && npm ci && rm /root/.npmrc

# Правильно: секрет монтируется только на время одного RUN и не попадает в слой
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
RUN --mount=type=secret,id=api_key,env=API_KEY ./configure
RUN --mount=type=ssh git clone git@github.com:org/private.git
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc .
docker build --secret id=api_key,env=API_KEY .
docker build --ssh default .
```

Секреты для работы приложения передаются при запуске: `docker run --env-file`, Docker secrets,
Kubernetes Secret. Не при сборке.

Если секрет уже попал в образ или в историю git: он скомпрометирован. Отзови его и выпусти новый.
Пересборка без секрета не помогает: старые образы уже в registry и кешах.

### Поверхность атаки

- В финальном образе нет: компиляторов, `git`, `ssh`, `sudo`, редакторов, пакетного менеджера
  (если можно — distroless / chiseled).
- Не открывай `EXPOSE 22`. Для отладки — `docker exec` / `kubectl debug`.
- Загрузка бинарников — с проверкой суммы:

```dockerfile
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
ARG TOOL_VERSION=1.2.3
ARG TOOL_SHA256=<sha256 из релиза>
RUN curl -fsSLo /tmp/tool.tgz "https://example.com/tool-${TOOL_VERSION}-linux-amd64.tgz" \
 && echo "${TOOL_SHA256}  /tmp/tool.tgz" | sha256sum -c - \
 && tar -xzf /tmp/tool.tgz -C /usr/local/bin tool \
 && rm /tmp/tool.tgz
```

Или скопируй бинарник из официального образа: `COPY --from=ghcr.io/astral-sh/uv:0.13 /uv /bin/`.

### Запуск (подсказки для docker run / compose / k8s)

Это не Dockerfile, но упомяни в отчёте, если пользователь запускает образ сам:
- `--read-only` + `--tmpfs /tmp` — файловая система только для чтения;
- `--cap-drop=ALL`, `--security-opt=no-new-privileges`;
- без `--privileged` и без монтирования `/var/run/docker.sock`;
- лимиты `--memory`, `--cpus`.

## ID проверок

Соответствие правил D# и проверок инструментов. Используй в отчёте режима «Проверить».

| Правило | hadolint | BuildKit `--check` | Checkov |
|---|---|---|---|
| D1 тег, не latest | DL3006, DL3007 | — | CKV_DOCKER_7 |
| D4 не root, числовой UID | DL3002, DL3066 | — | CKV_DOCKER_3, CKV_DOCKER_8 |
| D5 секреты | DL3064 | SecretsUsedInArgOrEnv | — |
| D7 pip / npm без закрепления | DL3013, DL3016 | — | — |
| D8 apt: update отдельно, кеш, recommends | DL3009, DL3015, DL3008 | — | CKV_DOCKER_5, CKV_DOCKER_9 |
| D8 apk: `--no-cache`, версии | DL3019, DL3018 | — | — |
| D8 pip `--no-cache-dir` | DL3042 | — | — |
| D9 exec-форма | DL3025 | JSONArgsRecommended | — |
| D10 COPY вместо ADD | DL3020 | — | CKV_DOCKER_4 |
| D12 абсолютный WORKDIR, без `cd` | DL3000, DL3003 | WorkdirRelativePath | CKV_DOCKER_10 |
| D13 pipefail | DL4006 | — | — |
| D14 HEALTHCHECK | — | — | CKV_DOCKER_2 |
| D14 / безопасность: порт 22 | — | — | CKV_DOCKER_1 |
| sudo | DL3004 | — | — |
| ssh, vim, shutdown и т. п. в RUN | DL3001 | — | — |
| MAINTAINER | DL4000 | MaintainerDeprecated | CKV_DOCKER_6 |
| несколько CMD / ENTRYPOINT | DL4003, DL4004 | MultipleInstructionsDisallowed | — |
| регистр `FROM ... AS` | — | FromAsCasing | — |
| `ENV key value` | — | LegacyKeyValueFormat | — |
| неизвестная переменная | — | UndefinedVar, UndefinedArgInFrom | — |
| `--platform=$BUILDPLATFORM` на финальной стадии / константа | — | RedundantTargetPlatform, FromPlatformFlagConstDisallowed | — |
| файл исключён `.dockerignore`, но копируется | — | CopyIgnoredFile | — |

Подавление: `# hadolint ignore=DL3008` над строкой, `# check=skip=JSONArgsRecommended` в начале файла
(BuildKit), `#checkov:skip=CKV_DOCKER_2:причина`. Каждое подавление — с причиной в комментарии.

## Частые ошибки

| Симптом | Причина | Исправление |
|---|---|---|
| `"/package-lock.json": not found`, `failed to compute cache key` | Файла нет в контексте: исключён `.dockerignore` или неверный путь контекста | Проверь `.dockerignore` и аргумент контекста (`.`) в `docker build` |
| `tsc: not found`, `vite: not found` при `npm run build` | Зависимости поставлены с `--omit=dev` до сборки | Полный `npm ci` в build-стадии, `npm prune --omit=dev` после |
| `exec /app: no such file or directory`, хотя файл есть | Бинарник собран с glibc / cgo, а запускается на alpine / scratch / static | `CGO_ENABLED=0` или runtime `distroless/base`; на alpine — собирать на alpine |
| `exec ./entrypoint.sh: no such file or directory` | CRLF в shebang (файл с Windows) | `.gitattributes`: `*.sh text eol=lf`, перевести файл в LF |
| `exec format error` | Образ под другую архитектуру или у скрипта нет shebang | `--platform`, мультиплатформенная сборка; первая строка `#!/bin/sh` |
| `permission denied` при старте | Нет `+x` у скрипта или процесс не root пишет в каталог root | `COPY --chmod=755`; создать каталог с `chown` до `USER` или том |
| `unexpected '#'`, лишние аргументы у `COPY` / `CMD` | Комментарий в конце строки с инструкцией | Перенести комментарий на отдельную строку |
| `E: Unable to locate package` | `apt-get update` в отдельном закешированном слое | `update` и `install` в одном `RUN` |
| `x509: certificate signed by unknown authority` | В `scratch` / минимальном образе нет CA | `ca-certificates` или `COPY` сертификатов из build-стадии |
| Контейнер останавливается 10 секунд и убивается | Shell-форма `CMD`, `npm start`, скрипт без `exec` | Exec-форма, `exec "$@"`, `--init` |
| Контейнер сразу завершается с кодом 0 | Процесс уходит в фон (демон) | Запуск на переднем плане: `nginx -g 'daemon off;'`, без `&` |
| Каждая сборка ставит зависимости заново | `COPY . .` до установки зависимостей или контекст меняется (`.git`, логи) | Порядок слоёв, `.dockerignore` |
| `secret ... not found` / пустой файл секрета | Не передан `--secret` при сборке | Добавить `--secret id=...` в команду сборки и в CI |
| Сборка в CI сильно медленнее локальной | Нет внешнего кеша, BuildKit начинает с нуля | `--cache-from` / `--cache-to` (см. optimization.md) |
| Python: сборка wheels идёт долго на alpine | musl, нет готовых wheels | Перейти на `python:<v>-slim` |
| `HEALTHCHECK` всегда `unhealthy` | В образе нет `curl` / `wget`, неверный порт, `localhost` резолвится в IPv6 | Проверка рантаймом, `127.0.0.1`, правильный порт |

## Чек-лист ревью

Безопасность:
- [ ] Нет секретов в `ENV`, `ARG`, `LABEL`, `COPY`, `RUN` (D5).
- [ ] `.dockerignore` исключает `.env*`, ключи, `.git` (D11).
- [ ] Финальная стадия: `USER` не root, лучше числовой UID (D4).
- [ ] Нет `curl | sh`, загрузки проверяются по сумме, `ADD <url>` только с `--checksum` (D10, D15).
- [ ] Нет `EXPOSE 22`, ssh, sudo в финальном образе.

Воспроизводимость:
- [ ] Базовые образы с тегом версии, без `latest`; digest для prod (D1).
- [ ] Зависимости по lock-файлу (D7).
- [ ] Первая строка `# syntax=docker/dockerfile:1` (D16).

Размер и скорость:
- [ ] Multi-stage, в финальном образе нет компиляторов и dev-зависимостей (D3).
- [ ] Минимальный рантайм-образ (D2).
- [ ] Манифесты зависимостей копируются раньше кода (D6).
- [ ] Кеш apt / apk / pip / npm не остаётся в слое (D8).

Работа в рантайме:
- [ ] `CMD` / `ENTRYPOINT` в exec-форме, сигнал доходит до приложения (D9).
- [ ] `WORKDIR` абсолютный (D12), `pipefail` для конвейеров (D13).
- [ ] `EXPOSE` совпадает с портом приложения; `HEALTHCHECK` есть, если запуск не в Kubernetes (D14).
- [ ] Каталоги для записи созданы с нужным владельцем или вынесены в тома.
