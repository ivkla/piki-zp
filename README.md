# Пики ЗП — сборка APK для Android (без компьютера)

Этот проект превращает веб-приложение (`www/index.html`) в обычное Android-приложение
через **Capacitor**. APK собирается в облаке на **GitHub Actions** — нужен только браузер.

## Шаг 1. Выложить проект на GitHub
1. Зарегистрируйся на github.com (бесплатно).
2. Создай новый репозиторий, например `piki-zp` (можно private).
3. На странице репозитория: **Add file → Upload files** — перетащи туда ВСЁ содержимое
   папки `piki-android` (важно: папку `.github` тоже — если её не видно при перетаскивании,
   создай файл вручную: Add file → Create new file → имя `.github/workflows/build-apk.yml`
   и вставь туда содержимое файла из папки).
4. Нажми **Commit changes**.

## Шаг 2. Дождаться сборки
1. Открой вкладку **Actions** в репозитории.
2. Запустится workflow **Build Android APK** (или нажми «Run workflow»).
3. Через ~3–5 минут сборка станет зелёной.
4. Внизу страницы сборки — раздел **Artifacts** → скачай **piki-zp-apk.zip**.

## Шаг 3. Установить на телефон
1. Распакуй zip — внутри `app-debug.apk`.
2. Перекинь APK на телефон (или скачай прямо на телефоне, войдя в GitHub).
3. Открой файл → Android спросит разрешение «Устанавливать неизвестные приложения» →
   разреши для файлового менеджера/браузера → **Установить**.
4. Готово: на телефоне появится иконка «Пики ЗП». Приложение работает полностью
   офлайн, без браузера и без сервера.

## Как обновлять приложение
Замени `www/index.html` в репозитории (Upload files → заменить) → Actions сама
пересоберёт APK → скачай новый artifact и установи поверх старого. Данные
(тарифы и пики) сохранятся, они хранятся в памяти приложения.

## Если есть компьютер с Android Studio
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android      # дальше Build → Build APK(s)
# или без студии:
cd android && ./gradlew assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```

## Подпись и Google Play
- Для себя — debug-APK ставится сразу, подписывать ничего не нужно.
- Для Google Play нужен аккаунт разработчика (25 $ разово) и release-подпись:
  ```bash
  keytool -genkey -v -keystore piki.keystore -alias piki -keyalg RSA -keysize 2048 -validity 10000
  ```
  и сборка `./gradlew bundleRelease` с этим keystore (ключ сохрани обязательно —
  без него нельзя будет выпускать обновления в Play).
