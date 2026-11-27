# ui-kit

Этот модуль предназначен для всего что связано с UI-китом.
Сюда стоит складывать стили, темы, цвета, иконки (кроме специфичных для проекта), кастомные вьюхи (которые можно переиспользовать на других проектах).

Специфичные для приложения стили, настройки тем и кастомные вьюхи всё так же следует помещать в модуль `app`.

## Подключение

1. Подключите модуль в `settings.gradle(.kts)` проекта:

```kotlin
include(":core:compose-ui")
project(":core:compose-ui").projectDir = File(rootDir, "/AndroidCoreBase/compose-ui")
```

2. Добавьте в buildscript корневого проекта classpath плагинов AGP, Kotlin и `org.jetbrains.kotlin:compose-compiler-gradle-plugin`.
3. Объявите version catalog `libs`. `build.gradle.kts` модуля читает из него:
    - `versions`: `minSdk`, `targetSdk`, `compileSdk`, `testInstrumentationRunner`;
    - `plugins`: `android-library`, `kotlin-android`, `compose-compiler`;
    - `bundles`: `compose`;
    - `libraries`: `compose-ui-tooling`, `compose-ui-test-manifest`.
4. Объявите в модуле `app` стиль `Theme.App`. `AndroidManifest.xml` модуля задаёт его для `<application>`.

## Демо

Чтобы разработчики видели все доступные UI-компоненты и могли посмотреть как они выглядят в текущей теме, реализована функция демонстрации UI-kit'а.
Чтобы посмотреть демо, нужно запустить `UiKitDemoActivity`:

```kotlin
startActivity(UiKitDemoActivity.newIntent(context))
```

По умолчанию в демо есть два пункта: Типографика и Кнопки.
Остальные необходимые пункты нужно добавлять самостоятельно.
Чтобы добавить новый пункт, нужно:

1. Создать экран с демонстрационными данными на Compose.
2. Добавить название пункта меню в `debug/res/strings.xml`
3. Добавить созданный экран в граф навигации `UiKitGraph` по примеру существующих.
4. Добавить в метод `getItems()` экрана `TocScreen` пункт для отображения и навигации на новый экран демонстрационных данных.


[mtb]: https://github.com/material-components/material-components-android-examples/tree/develop/MaterialThemeBuilder
[shapes]: https://material.io/design/shape/about-shape.html#shape-customization-tool
[colors]: https://material.io/design/color/the-color-system.html#color-theme-creation
[e2e]: https://developer.android.com/training/gestures/edge-to-edge
