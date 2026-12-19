# plyglo-website

Статический маркетинговый сайт на Nuxt 4 (`ssr: false`, SPA).

## Установка и запуск

```bash
npm ci
npm run dev
```

## Сборка

```bash
npm run generate
```

Результат — статические файлы в `.output/public/`.

## Docker-образ

```bash
docker build -t plyglo-website .
docker run --rm -p 3000:80 plyglo-website
```

Образ раздаёт `.output/public/` через nginx на порту `80`.

## CI/CD

При пуше в `main`, теге `vX.Y.Z` или ручном запуске workflow `.github/workflows/docker-image.yml` собирает образ и публикует его в GHCR:

```text
ghcr.io/imirjar/plyglo-website:latest
ghcr.io/imirjar/plyglo-website:vX.Y.Z
```
