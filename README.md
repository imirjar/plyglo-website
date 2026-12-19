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

Результат — статические файлы в `.output/public/`. Их можно отдавать любым веб-сервером с SPA-fallback (`try_files $uri $uri/ /index.html`).

## Релизы

При теге вида `v1.2.3` workflow `.github/workflows/release.yaml` собирает `.output/public/` и прикрепляет к GitHub Release архив `plyglo-website-v1.2.3.tar.gz` и его sha256. Ручной запуск workflow отдаёт архив как artifact.
