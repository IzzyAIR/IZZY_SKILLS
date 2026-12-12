# Оптимизация образа и сборки

Приёмы идут по убыванию эффекта. Перед правками замерь исходное состояние, после — повтори замер.

## Содержание

- [Замер](#замер)
- [Размер образа](#размер-образа)
- [Кеш слоёв](#кеш-слоёв)
- [Cache mounts](#cache-mounts)
- [Паттерны multi-stage](#паттерны-multi-stage)
- [Кеш в CI](#кеш-в-ci)
- [Несколько платформ](#несколько-платформ)
- [SBOM и provenance](#sbom-и-provenance)

## Замер

```bash
# Размер
docker image ls myapp
# Слои и их размер: ищи крупные слои и кеш пакетных менеджеров
docker history --no-trunc --format '{{.Size}}\t{{.CreatedBy}}' myapp:check
# Время без кеша
time docker build --no-cache -t myapp:check .
# Время после правки одного файла исходников (то, что видит разработчик каждый день)
touch src/index.ts && time docker build -t myapp:check .
# Подробный разбор слоёв и «потерянного» места
dive myapp:check
# Сколько места занимает кеш BuildKit
docker buildx du
```

Ориентиры для финального образа (сильно зависят от зависимостей):

| Стек | Без оптимизации | После |
|---|---|---|
| Go | ~1 ГБ (`golang`) | 5–30 МБ (distroless/static, scratch) |
| Node.js | ~1 ГБ (`node`) | 100–250 МБ (alpine, multi-stage) |
| Python | ~1 ГБ (`python`) | 100–300 МБ (slim, multi-stage) |
| Java | ~500 МБ+ (JDK) | 200–350 МБ (JRE) |
| .NET | ~800 МБ (SDK) | 100–200 МБ (aspnet chiseled) |

## Размер образа

1. **Multi-stage.** Самый большой эффект. Компиляторы, SDK, dev-зависимости, исходники — в build.
   В runtime — артефакт и рантайм.
2. **Базовый образ.** `node` → `node:*-alpine`, `python` → `python:*-slim`, JDK → JRE,
   SDK → runtime, Go → distroless/static.
3. **`.dockerignore`.** Меньше контекст → нет случайных файлов в `COPY . .`.
4. **Очистка в том же слое.** Файл, удалённый в следующем `RUN`, остаётся в предыдущем слое.

```dockerfile
# Плохо: 300 МБ build-зависимостей остаются в образе
RUN apk add --no-cache gcc musl-dev
RUN pip install -r requirements.txt
RUN apk del gcc musl-dev

# Хорошо в один слой (если multi-stage невозможен)
RUN apk add --no-cache --virtual .build-deps gcc musl-dev \
 && pip install --no-cache-dir -r requirements.txt \
 && apk del .build-deps
```

5. **Production-зависимости.** `npm prune --omit=dev`, `uv sync --no-dev`, отдельный
   `requirements-dev.txt`, `go build -ldflags="-s -w"` (без отладочной информации).

Не используй `docker build --squash` и `docker export | import`: теряется кеш слоёв и метаданные,
а multi-stage даёт тот же результат.

## Кеш слоёв

Слой пересобирается, если изменилась инструкция или файлы, которые она копирует. Все слои после
него пересобираются тоже. Поэтому порядок:

```dockerfile
# 1. базовый образ — меняется редко
FROM node:24-alpine
# 2. системные пакеты — редко
RUN apk add --no-cache tini
WORKDIR /app
# 3. манифесты зависимостей — иногда
COPY package.json package-lock.json ./
RUN npm ci
# 4. код — постоянно
COPY . .
RUN npm run build
```

- Значение `ARG`, которое меняется на каждой сборке (`REVISION`, `BUILD_DATE`), объявляй как можно
  ниже: оно сбрасывает кеш всех следующих `RUN`.
- `COPY --link` делает слой независимым от предыдущих: при смене базового образа он не
  пересобирается, а переиспользуется.
- Bind mount вместо `COPY`, если файл нужен только одному `RUN`:
  `RUN --mount=type=bind,source=go.sum,target=go.sum --mount=type=bind,source=go.mod,target=go.mod go mod download`.

## Cache mounts

Кеш пакетного менеджера сохраняется между сборками на машине сборки и не попадает в образ.
Требует `# syntax=docker/dockerfile:1`.

| Менеджер | Mount |
|---|---|
| npm | `--mount=type=cache,target=/root/.npm` |
| pnpm | `--mount=type=cache,target=/root/.local/share/pnpm/store` |
| yarn (classic) | `--mount=type=cache,target=/usr/local/share/.cache/yarn` |
| pip | `--mount=type=cache,target=/root/.cache/pip` |
| uv | `--mount=type=cache,target=/root/.cache/uv` |
| Go | `--mount=type=cache,target=/go/pkg/mod` и `--mount=type=cache,target=/root/.cache/go-build` |
| Maven | `--mount=type=cache,target=/root/.m2` |
| Gradle | `--mount=type=cache,target=/root/.gradle` |
| NuGet | `--mount=type=cache,target=/root/.nuget/packages` |
| Cargo | `--mount=type=cache,target=/usr/local/cargo/registry` и `--mount=type=cache,target=/app/target` |
| apt | см. ниже |

Пути даны для сборки от root. Если стадия работает от другого пользователя, укажи его домашний
каталог и `uid=` у mount.

С cache mount флаги `--no-cache-dir` / `npm cache clean` не нужны — они бы обнулили пользу кеша.

apt с кешем: в Debian-образах есть правило, которое удаляет скачанные пакеты. Его нужно отключить:

```dockerfile
RUN rm -f /etc/apt/apt.conf.d/docker-clean
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends gcc
```

`target/` Cargo в cache mount не попадёт в образ: скопируй бинарник в другой каталог в том же `RUN`.

## Паттерны multi-stage

Стадия тестов: запускается отдельно, в финальный образ не попадает.

```dockerfile
FROM deps AS test
COPY . .
RUN npm test

FROM deps AS build
COPY . .
RUN npm run build
```

```bash
docker build --target test .      # прогнать тесты
docker build --target runtime .   # собрать образ (стадия test не выполняется)
```

BuildKit строит только стадии, от которых зависит цель, и независимые стадии — параллельно:

```dockerfile
FROM node:24-alpine AS frontend
WORKDIR /web
COPY web/ .
RUN npm ci && npm run build

FROM golang:1.27-alpine AS backend
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=backend /out/server /server
COPY --from=frontend /web/dist /static
ENTRYPOINT ["/server"]
```

Dev и prod из одного файла: общая стадия `base`, затем `dev` (с hot reload, dev-зависимостями)
и `runtime`. Compose выбирает стадию через `build.target: dev`.

Отладка стадии: `docker build --target build -t myapp:build . && docker run --rm -it myapp:build sh`.

## Кеш в CI

На раннерах CI локального кеша BuildKit обычно нет. Внешний кеш:

```bash
# Кеш в registry (работает в любом CI)
docker buildx build \
  --cache-from type=registry,ref=registry.example.com/myapp:buildcache \
  --cache-to type=registry,ref=registry.example.com/myapp:buildcache,mode=max \
  -t registry.example.com/myapp:1.4.0 --push .

# GitHub Actions: кеш в сервисе Actions
docker buildx build --cache-from type=gha --cache-to type=gha,mode=max .
```

`mode=max` кеширует слои всех стадий, а не только финальной. Cache mounts этими способами не
экспортируются. Детали пайплайна — в скилле `cicd`.

## Несколько платформ

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t registry.example.com/myapp:1.4.0 --push .
```

- Для компилируемых языков сборка под чужую архитектуру через QEMU в 5–20 раз медленнее.
  Кросс-компиляция: `FROM --platform=$BUILDPLATFORM ...` в build-стадии и
  `GOOS=$TARGETOS GOARCH=$TARGETARCH` (шаблон Go в templates.md).
- Нативные зависимости (npm-модули с C, Python wheels) собирай под целевой платформой — без
  `$BUILDPLATFORM` на этой стадии.
- Локально загрузить мультиплатформенный образ (`--load`) можно с containerd image store
  (Docker Desktop по умолчанию). Иначе — по одной платформе.

## SBOM и provenance

```bash
docker buildx build --sbom=true --provenance=mode=max -t registry.example.com/myapp:1.4.0 --push .
docker buildx imagetools inspect registry.example.com/myapp:1.4.0 --format '{{json .SBOM}}'
```

- SBOM — список пакетов в образе для скана уязвимостей и лицензий.
- Provenance — как и из чего собран образ. С `mode=max` в него попадают значения `ARG`: ещё одна
  причина не передавать секреты через `ARG`.
- Скан готового образа: `trivy image`, `docker scout cves`, `grype`. Подпись: `cosign sign`.
