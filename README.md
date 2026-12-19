# plyglo-website

Nuxt 4 SPA-сайт (`ssr: false`) с `server/api` обработчиками.

## Установка и запуск

```bash
npm ci
npm run dev
```

## Сборка

```bash
npm run build
```

Результат сборки — `.output/` (Nitro server + публичная статика).

Запуск:

```bash
node .output/server/index.mjs
```

## Релизы

При теге вида `v1.2.3` workflow `.github/workflows/release.yaml` собирает проект и прикрепляет к GitHub Release архив `plyglo-website-v1.2.3.tar.gz` (содержимое `.output/`) и его sha256. Ручной запуск workflow отдаёт архив как artifact.
