# Android: сборка, установка и релизы

## Локальная сборка

Нужны Node.js 20, JDK 21, Android SDK 35 (compile/target SDK 35, min SDK 23 в `android/variables.gradle`) и принятые SDK licenses. Настройте `.env`, затем:

```bash
npm ci
npm run build:apk
npx cap sync android
cd android
./gradlew assembleDebug
```

APK: `android/app/build/outputs/apk/debug/app-debug.apk`. При отсутствии SDK задайте `sdk.dir` в `android/local.properties` для своей машины. `cap sync` должен выполняться после web-сборки, иначе APK может содержать старые assets.

```bash
adb devices
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

Последнюю команду выполняйте из корня репозитория и выбирайте устройство через `adb -s SERIAL`, если подключено несколько. Обновление поверх установленной версии требует совместимой подписи; не удаляйте приложение автоматически при ошибке установки, чтобы не потерять его данные.

## CI

`.github/workflows/release-android.yml` запускается на push/PR в `main` и вручную. Markdown, `docs/**`, LICENSE и `.gitignore` исключены фильтром. GitHub-hosted runner использует Node.js 20 и Temurin JDK 21, выполняет `npm ci`, `build:apk`, `cap sync`, `assembleDebug`.

Repository secrets: `VITE_FILM_BASE`, `VITE_AUTH_BASE`. Без них может собраться приложение с placeholder endpoints. Код из fork PR не получает обычные repository secrets: зелёная сборка такого PR сама по себе не подтверждает реальные URL.

Push в main/ручной запуск публикует release `v<version>-b<run_number>` с `filmstream-tv-<version>-b<run_number>.apk`. PR сборка release не публикует. CI использует debug signing; выпуск для магазина требует отдельной настройки ключей и release build.

## Проверка APK

Проверьте запуск, D-pad/Back, device login, загрузку каталога, воспроизведение и возврат к списку, сохранение прогресса, отображение версии и доступность обновления. Desktop preview не заменяет проверку Android WebView.
