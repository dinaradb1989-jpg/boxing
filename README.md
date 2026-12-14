# Boxing: сборка APK

## Способ 1. Без Android Studio (через GitHub)
1. Создай на github.com новый репозиторий (можно приватный) и загрузи в него всё содержимое этой папки,
   включая скрытую папку .github.
2. Открой вкладку Actions, выбери Build APK и нажми Run workflow (или просто дождись запуска после загрузки).
3. Через 5-10 минут открой завершённый запуск, внизу в Artifacts скачай zerkalo-apk.
4. Распакуй архив, перекинь app-debug.apk на телефон и установи (разреши установку из неизвестных источников).

## Способ 2. На своём компьютере
Нужны Node.js 22+, JDK 21 и Android Studio.
    npm install
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK будет в android/app/build/outputs/apk/debug/app-debug.apk

## Правка приложения
Весь интерфейс и логика лежат в www/index.html. После правки выполни npx cap sync android и пересобери.
