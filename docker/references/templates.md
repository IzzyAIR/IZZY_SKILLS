# Шаблоны Dockerfile

Шаблоны — отправная точка. Перед выдачей подставь версии, пути, порт и команду запуска из репозитория.
Теги проверены в декабре 2026. Если прошло время, проверь их командой из шага 4 SKILL.md.

Общее для всех шаблонов:
- первая строка `# syntax=docker/dockerfile:1` — включает cache / secret mounts и свежие проверки;
- версия рантайма вынесена в `ARG` до первого `FROM`, чтобы build и runtime стадии совпадали;
- файлы приложения принадлежат root и только читаются процессом. `--chown` нужен лишь для каталогов,
  куда приложение пишет;
- cache mounts (`--mount=type=cache`) ускоряют пересборку и не попадают в образ.

## Содержание

- [Node.js (с шагом сборки)](#nodejs-с-шагом-сборки)
- [Node.js (без шага сборки)](#nodejs-без-шага-сборки)
- [Next.js (standalone)](#nextjs-standalone)
- [Python (uv)](#python-uv)
- [Python (pip + venv)](#python-pip--venv)
- [Go](#go)
- [Java (Spring Boot, Maven)](#java-spring-boot-maven)
- [.NET](#net)
- [Статический фронтенд (nginx)](#статический-фронтенд-nginx)
- [Entrypoint-скрипт](#entrypoint-скрипт)
- [.dockerignore](#dockerignore)

## Node.js (с шагом сборки)

TypeScript, Vite, webpack и т. п. В build-стадии нужны dev-зависимости, поэтому сначала полный
`npm ci`, потом `npm prune --omit=dev`.

```dockerfile
# syntax=docker/dockerfile:1
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

FROM deps AS build
COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:${NODE_VERSION}-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/package.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
# В образе node уже есть пользователь node с UID 1000
USER 1000
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD ["node", "-e", "fetch('http://127.0.0.1:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
CMD ["node", "dist/index.js"]
```

pnpm: `RUN corepack enable` в стадии `deps`, lock-файл `pnpm-lock.yaml`,
`RUN --mount=type=cache,target=/root/.local/share/pnpm/store pnpm install --frozen-lockfile`,
`pnpm prune --prod`. Yarn Berry: `yarn install --immutable`.

Нативные модули (`node-gyp`): в стадии `deps` добавь `RUN apk add --no-cache python3 make g++`.
В runtime они не нужны.

## Node.js (без шага сборки)

```dockerfile
# syntax=docker/dockerfile:1
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev

FROM node:${NODE_VERSION}-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY . .
# пользователь node из базового образа
USER 1000
EXPOSE 3000
CMD ["node", "server.js"]
```

## Next.js (standalone)

Требует `output: 'standalone'` в `next.config.*`. Запуск через `node server.js`, не `npm start`.

```dockerfile
# syntax=docker/dockerfile:1
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

FROM deps AS build
ENV NEXT_TELEMETRY_DISABLED=1
COPY . .
RUN npm run build

FROM node:${NODE_VERSION}-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    HOSTNAME=0.0.0.0
COPY --from=build /app/public ./public
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
# пользователь node из базового образа
USER 1000
EXPOSE 3000
CMD ["node", "server.js"]
```

Если приложение пишет кеш ISR в `.next/cache`, создай каталог с владельцем `node`:
`RUN mkdir -p .next/cache && chown node:node .next/cache` перед `USER`.

## Python (uv)

Для проектов с `pyproject.toml` и `uv.lock`. Зависимости ставятся отдельным слоем до копирования кода.

```dockerfile
# syntax=docker/dockerfile:1
ARG PYTHON_VERSION=3.14

FROM python:${PYTHON_VERSION}-slim AS build
COPY --from=ghcr.io/astral-sh/uv:0.13 /uv /uvx /bin/
WORKDIR /app
ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=0
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --locked --no-dev --no-install-project
COPY . .
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev --no-editable

FROM python:${PYTHON_VERSION}-slim AS runtime
RUN useradd --system --uid 10001 --no-create-home app
WORKDIR /app
ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1
COPY --from=build /app /app
USER 10001
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Build и runtime должны быть на одном базовом образе: venv ссылается на путь к интерпретатору.

## Python (pip + venv)

Для `requirements.txt`. Вместо `pip install --user` — venv в `/opt/venv`: его просто скопировать
целиком и он не зависит от домашнего каталога пользователя.

```dockerfile
# syntax=docker/dockerfile:1
ARG PYTHON_VERSION=3.14

FROM python:${PYTHON_VERSION}-slim AS build
WORKDIR /app
# Компилятор нужен только пакетам без готовых wheels. Удали блок, если сборка проходит без него
# hadolint ignore=DL3008
RUN apt-get update \
 && apt-get install -y --no-install-recommends build-essential \
 && rm -rf /var/lib/apt/lists/*
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH" \
    PIP_DISABLE_PIP_VERSION_CHECK=1
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt

FROM python:${PYTHON_VERSION}-slim AS runtime
RUN useradd --system --uid 10001 --no-create-home app
WORKDIR /app
ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1
COPY --from=build /opt/venv /opt/venv
COPY . .
USER 10001
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app.wsgi:application"]
```

Django: `collectstatic` выполняй в build-стадии, миграции — отдельным запуском контейнера
(`docker run ... python manage.py migrate`) или job в оркестраторе, не в `CMD`.

Для Python бери `slim`, а не `alpine`: под musl многие wheels не готовы и собираются из исходников.

## Go

Кросс-компиляция: build-стадия работает на платформе сборщика (`$BUILDPLATFORM`) и собирает под
целевую. Это в разы быстрее эмуляции QEMU при `--platform linux/amd64,linux/arm64`.

```dockerfile
# syntax=docker/dockerfile:1
ARG GO_VERSION=1.27

FROM --platform=$BUILDPLATFORM golang:${GO_VERSION}-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
ARG TARGETOS TARGETARCH
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian13:nonroot AS runtime
COPY --from=build /out/app /app
# 65532 — пользователь nonroot в distroless
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["/app"]
```

- В distroless нет shell и curl. `HEALTHCHECK` возможен, только если бинарник сам умеет
  проверку: `HEALTHCHECK CMD ["/app", "healthcheck"]`.
- distroless/static уже содержит CA-сертификаты и tzdata. Для `scratch` их нужно скопировать
  из build-стадии: `COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/`.
- Нужен cgo → `CGO_ENABLED=1`, build на `golang:<v>` (Debian), runtime `gcr.io/distroless/base-debian13:nonroot`.
- Для отладки есть тег `:debug-nonroot` с busybox. В prod его не ставь.

## Java (Spring Boot, Maven)

Задай в `pom.xml` `<finalName>app</finalName>`, чтобы имя jar было предсказуемым.

```dockerfile
# syntax=docker/dockerfile:1
ARG JAVA_VERSION=25

FROM eclipse-temurin:${JAVA_VERSION}-jdk AS build
WORKDIR /src
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q dependency:go-offline
COPY src src
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q package -DskipTests \
 && java -Djarmode=tools -jar target/app.jar extract --layers --launcher --destination /out

FROM eclipse-temurin:${JAVA_VERSION}-jre AS runtime
RUN useradd --system --uid 10001 --no-create-home app
WORKDIR /app
# Слои от редко меняющихся к часто меняющимся: правка кода не трогает слой с зависимостями
COPY --from=build /out/dependencies/ ./
COPY --from=build /out/spring-boot-loader/ ./
COPY --from=build /out/snapshot-dependencies/ ./
COPY --from=build /out/application/ ./
USER 10001
EXPOSE 8080
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75"
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

- `extract --layers --launcher` работает в Spring Boot 3.3+. Для старых версий:
  `java -Djarmode=layertools -jar app.jar extract` и тот же `JarLauncher`
  (в Boot 2.x — `org.springframework.boot.loader.JarLauncher`).
- Не Spring Boot или нужна простота: `COPY --from=build /src/target/app.jar app.jar`
  и `ENTRYPOINT ["java", "-jar", "app.jar"]`.
- Gradle: `./gradlew --no-daemon bootJar`, кеш `--mount=type=cache,target=/root/.gradle`.
- `-DskipTests` в образе — нормально, если тесты идут в CI. Иначе вынеси их в стадию `test`
  (см. optimization.md).
- Health: в образе JRE нет гарантии curl. Для Kubernetes используй probes на `/actuator/health`.

## .NET

```dockerfile
# syntax=docker/dockerfile:1
ARG DOTNET_VERSION=10.0

FROM mcr.microsoft.com/dotnet/sdk:${DOTNET_VERSION} AS build
WORKDIR /src
COPY src/App/App.csproj src/App/
RUN --mount=type=cache,target=/root/.nuget/packages dotnet restore src/App/App.csproj
COPY . .
RUN --mount=type=cache,target=/root/.nuget/packages \
    dotnet publish src/App/App.csproj -c Release -o /out --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:${DOTNET_VERSION}-noble-chiseled AS runtime
WORKDIR /app
COPY --from=build /out .
# chiseled-образы уже содержат пользователя app; APP_UID задан в базовом образе
# hadolint ignore=DL3066
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "App.dll"]
```

ASP.NET Core 8+ слушает 8080 по умолчанию. В chiseled нет shell, поэтому `HEALTHCHECK` с curl не
сработает. Путь к `.csproj` подставь из репозитория. Если проект ссылается на другие проекты,
скопируй до `restore` все их `.csproj` (и `Directory.Build.props`, `Directory.Packages.props`, если есть).

## Статический фронтенд (nginx)

`nginx-unprivileged` слушает 8080 и работает не от root.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.31-alpine AS runtime
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
```

Для SPA в `nginx.conf` нужен `try_files $uri $uri/ /index.html;`. Переменные окружения фронтенда
вшиваются при сборке: секретов в них быть не должно.

## Entrypoint-скрипт

Нужен, когда перед стартом надо что-то подготовить. Последняя строка — `exec`, иначе
приложение не получит SIGTERM.

```sh
#!/bin/sh
set -eu
# подготовка: проверка переменных, шаблоны конфигов
: "${DATABASE_URL:?DATABASE_URL is required}"
exec "$@"
```

```dockerfile
COPY --chmod=755 docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["node", "dist/index.js"]
```

- Файл должен иметь окончания строк LF. На Windows добавь в `.gitattributes`: `*.sh text eol=lf`.
- `COPY --chmod` требует `# syntax=docker/dockerfile:1`.
- Если приложение порождает дочерние процессы и не собирает зомби, используй init:
  `docker run --init` или `tini` как `ENTRYPOINT ["/sbin/tini", "--", "docker-entrypoint.sh"]`
  (`apk add --no-cache tini`).

## .dockerignore

Создавай всегда. Чем меньше контекст, тем быстрее сборка и меньше шанс утащить секрет в образ.

```gitignore
# VCS и CI
.git
.gitignore
.gitattributes
.github
.gitea
.gitlab-ci.yml

# Секреты и локальные настройки
.env
.env.*
!.env.example
*.pem
*.key
id_rsa*
.npmrc
.pypirc
secrets/

# Docker
Dockerfile*
*.Dockerfile
.dockerignore
docker-compose*.yml
compose*.yml

# IDE и ОС
.vscode
.idea
*.swp
.DS_Store
Thumbs.db

# Логи и отчёты
*.log
logs
coverage
.nyc_output
test-results
.pytest_cache
.coverage

# Зависимости и артефакты — ставятся и собираются внутри образа
# **/ — в любом каталоге (монорепозитории)
**/node_modules
.next
dist
build
**/__pycache__
*.py[cod]
.venv
venv
*.egg-info
target
# .NET: **/bin и **/obj (не добавляй для Node: там bin/ часто с кодом)
```

Подстрой под проект:
- не исключай файлы, которые нужны сборке: lock-файлы, `tsconfig.json`, `README.md`,
  если его читает `pyproject.toml`;
- если `dist/` или `bin/` — это готовый артефакт, который `COPY` берёт с хоста, убери строку;
- `vendor/` исключай, только если зависимости ставятся в образе (Go с `go mod download`, PHP с composer);
- отдельный файл игнора для конкретного Dockerfile: `api.Dockerfile.dockerignore` рядом с `api.Dockerfile`.
