# Русификатор SDR++ для Windows

Неофициальный перевод интерфейса SDR++ для Windows x64. В словаре 285 подписей, включая источник RTL-SDR, радио, водопад, запись и список частот. Отдельные сообщения модулей пока отображаются на английском.

## Установка

1. Возьмите официальную SDR++ 1.3.2 для Windows x64 с отметкой `Built at 21:21:29, Nov 18 2026`. Это сборка коммита [`bad387c`](https://github.com/AlexandreRouma/SDRPlusPlus/commit/bad387c032d7299b6927a0c462cf98eaedaba835). На [странице сборки GitHub Actions](https://github.com/AlexandreRouma/SDRPlusPlus/actions/runs/44399354243#artifacts) войдите в GitHub и скачайте `sdrpp_windows_x64` из раздела **Artifacts**. Артефакт доступен до 16 февраля 2027 года. Из скачанного архива извлеките `sdrpp_windows_x64.zip`, проверьте его по SHA-256 ниже и распакуйте в отдельную папку.
2. Соберите загрузчик по инструкции ниже и замените `sdrpp_core.dll` в отдельной копии официальной SDR++.
3. [Скачайте и распакуйте языковой пакет](./SDRpp-RU-language-pack.zip?raw=1). В официальной сборке папки `locales` обычно нет. Внутри папки `res` создайте папку `locales`, если её ещё нет. Скопируйте в неё папку `ru` из архива и перезапустите SDR++.

Итоговый путь к словарю — `res/locales/ru/labels.json`. Для обновления перевода достаточно заменить папку `ru` и перезапустить программу. Для возврата к английскому переместите эту папку из `res/locales`. Если в копии есть словарь из предыдущего русификатора `res/ru.json`, переместите и его.

Проверенный SHA-256 официального `sdrpp_windows_x64.zip`:

```text
19d846960e5da2f499c717cea868bafd4d4435cdf5e74f2d9eb89b64220068cb
```

## Сборка загрузчика

[Архив исходников](./sdrpp-locale-loader-source.zip?raw=1) содержит полные изменённые исходники соответствующей версии SDR++ и сценарий сборки. [Патч `sdrpp-ru.patch`](./sdrpp-ru.patch) показывает изменения относительно коммита `bad387c032d7299b6927a0c462cf98eaedaba835` и применяется к его чистой копии.

Проверенная среда — Visual Studio 2026 с компонентами C++, CMake 4.x и SDK PothosSDR для Windows x64. Установите в vcpkg пакеты `fftw3`, `glfw3` и `zstd` для триплета `x64-windows`. После распаковки исходников задайте пути к своим инструментам и запустите приложенный `build-sdrpp-ru.ps1`:

```powershell
vcpkg install fftw3 glfw3 zstd --triplet x64-windows
.\build-sdrpp-ru.ps1 -Source .\SDRPlusPlus -Build .\build -CMake (Get-Command cmake).Source `
    -Vcpkg 'C:\path\to\vcpkg' -PothosSdk 'C:\Program Files\PothosSDR'
```

Результат сборки — `build/core/Release/sdrpp_core.dll`. Загрузчик ищет словарь при запуске. Для подписей, которых нет в словаре, используется исходный текст. Настройки и внутренние идентификаторы интерфейса используют исходные ключи.

## Авторы и лицензия

© 2026 [TimohaChampion](https://github.com/TimohaChampion) — русская локализация и изменения загрузчика перевода от 3 декабря 2026 года.

SDR++ разработан [AlexandreRouma и участниками оригинального проекта](https://github.com/AlexandreRouma/SDRPlusPlus). Локализация и изменённые исходники распространяются на условиях [GNU GPL v3](./LICENSE).
