# Подключение API и авторизации

## Endpoints

В `.env` задаются `VITE_FILM_BASE` и `VITE_AUTH_BASE` без завершающего `/`. Значения встраиваются при сборке: изменение окружения статического сервера не меняет уже созданный APK или `dist`.

`src/config.js` предпочитает plaintext `VITE_*_BASE`, затем декодирует `VITE_*_BASE_ENC` (base64 перевёрнутой строки), затем использует `*.example.com`. CI получает исходные URL из repository secrets `VITE_FILM_BASE`, `VITE_AUTH_BASE`. Это обфускация, а не шифрование секретов.

## Контракт reverse proxy

| Внешний путь | Upstream |
|---|---|
| `FILM_BASE/tv-api/...` | FastAPI `/api/...` |
| `FILM_BASE/hls/...` | FastAPI `/hls/...` |
| `AUTH_BASE/device/code` | Auth device flow |
| `AUTH_BASE/device/token` | Auth token polling |

Пример маршрута для своего nginx внутри HTTPS server block:

```nginx
location /tv-api/ {
    proxy_pass http://127.0.0.1:5555/api/;
    proxy_buffering off;
}
location /hls/ {
    proxy_pass http://127.0.0.1:5555/hls/;
    proxy_buffering off;
}
```

Адрес upstream замените под своё размещение. Это фрагмент маршрутизации, не полный production-конфиг. Не добавляйте дублирующие CORS-заголовки одновременно в nginx и приложение.

## CORS и токены

Для web-разработки разрешите `http://localhost:5173` в backend `TV_APP_ORIGINS` и auth `CORS_ORIGINS`. Tizen из `file://` может отправлять origin `null`; Android использует origin WebView согласно его конфигурации. Проверяйте фактический Origin в запросе.

JWT хранится по ключу `filmstream_jwt`. Для запросов, где player/EventSource не позволяют задать заголовок, используется query `token`. Не записывайте полные такие URL в публичные логи. Ключ HS256 и OAuth credentials остаются на серверах.

## Вход

TV получает `device_code`/`user_code`, показывает QR, опрашивает auth с рекомендованным интервалом и сохраняет JWT после подтверждения с телефона. `authorization_pending` — ожидаемое состояние; `expired_token` требует нового кода. Полный контракт описан в [auth Wiki](https://github.com/D4mnedLure/auth-service/wiki/Device-Flow).

`VITE_APP_BUILD`, `VITE_APP_VERSION` задают встроенную версию. `VITE_UPDATE_REPO` переопределяет публичный источник Android releases; по умолчанию это `D4mnedLure/filmstream-clients`.
