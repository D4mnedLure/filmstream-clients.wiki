# Архитектура и разработка

## Устройство проекта

`vite.config.js` создаёт две HTML-точки входа, относительные asset URL (`base: './'`) и legacy bundle. `@vitejs/plugin-legacy` ориентирован на Chrome 47, modern chunks выключены. Проверяйте новые браузерные API на целевой платформе: транспиляция синтаксиса не добавляет каждую отсутствующую возможность.

| Путь | Назначение |
|---|---|
| `src/main.js`, `src/router.js` | TV entry и маршруты |
| `src/remote.js`, `src/nav.js` | Пульт, фокус и навигация |
| `src/player.js` | Воспроизведение TV |
| `src/api.js`, `src/auth.js`, `src/device.js` | API, JWT и device flow |
| `src/mobile/` | Сенсорный интерфейс |
| `src/config.js` | Endpoints, версия и настройки обновлений |
| `src/update.js` | Проверка Android-обновлений |
| `android/` | Capacitor Android |
| `tizen/` | Manifest и иконка Tizen |

## Команды

Из корня: `npm ci`, затем `npm run dev`. `npm run build` создаёт `dist`; `npm run preview` позволяет посмотреть собранный web bundle. `npm run build:apk` дополнительно запускает `scripts/obfuscate.mjs`. `npm run wgt` собирает обычный web bundle и подписывает Tizen package.

В `package.json` нет отдельной команды unit tests. Успешная сборка подтверждает компиляцию, но не навигацию пультом или воспроизведение на устройстве.

## Мобильный web

Vite собирает `mobile.html` вместе с TV entry. Для размещения под `/m/` настройте статический сервер так, чтобы `/m/` отдавал `mobile.html`, сохранив относительные пути к assets. Одно копирование `dist/` не создаёт такое правило автоматически. PWA-возможности проверяйте по фактическому manifest/service worker и поведению браузера; offline-просмотр видео не заявляется.

## Перед изменением player

Проверьте TV и mobile отдельно: выбор эпизода, возврат назад, восстановление фокуса, сохранение прогресса, повторный запуск. Не переносите Android-обфускацию в Tizen pipeline без проверки на старом телевизоре.
