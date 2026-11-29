# BronzePanther Launcher

[English](#english) · [Русский](#русский)

## English

A distribution repository for the BronzePanther Minecraft launcher and its modpack. It hosts Windows and Steam Deck builds, an update-channel manifest and source for mod ports, compatibility tools, localization and quests.

**Stack** · Java 25, Gradle, NeoForge and ModDevGradle, Minecraft 26.1.2, JSON/JSON5, SHA-256, Ed25519, GitHub Releases.

### Libraries and tools

The visible Java ports use Gradle and NeoForge ModDevGradle. Build files declare CodeChickenLib and BrandonsCore as shared mod libraries, Quack for Java utilities, JEI and EnderStorage as compile-time integration APIs in applicable ports, and JUnit Jupiter / Platform for test tooling. Draconic Evolution and BronzePanther Core are included as source projects. The release channel publishes a JSON envelope with an Ed25519 signature field and SHA-256 for artifacts. The standalone launcher source is outside the public tree.

[Update channel](updates/stable.json) · [Ports and build files](ports/26.1.2) · [Windows installer](../../releases/tag/launcher-v1.3.4) · [Steam Deck build](../../releases/tag/steamdeck-v1.3.6)

## Русский

Репозиторий дистрибуции Minecraft-лаунчера BronzePanther и его сборки. Содержит релизы для Windows и Steam Deck, манифест канала обновлений и исходники портов модов, инструментов совместимости, локализации и квестов.

**Стек** · Java 25, Gradle, NeoForge and ModDevGradle, Minecraft 26.1.2, JSON/JSON5, SHA-256, Ed25519, GitHub Releases.

### Библиотеки и инструменты

Открытые Java-порты используют Gradle и NeoForge ModDevGradle. В сборках указаны общие библиотеки модов CodeChickenLib и BrandonsCore, Java-утилиты Quack, API интеграций JEI и EnderStorage там, где они нужны, и тестовые инструменты JUnit Jupiter / Platform. В дереве есть исходники Draconic Evolution и BronzePanther Core. JSON канала обновлений содержит поле подписи Ed25519 и SHA-256 артефактов. Исходники отдельного приложения-лаунчера не входят в открытое дерево.

[Update channel](updates/stable.json) · [Ports and build files](ports/26.1.2) · [Windows installer](../../releases/tag/launcher-v1.3.4) · [Steam Deck build](../../releases/tag/steamdeck-v1.3.6)

## Project documentation / Документация проекта

Русский лаунчер сообщества **BronzePanther** для Windows 10/11 x64.

## Скачать

**[Скачать установщик BronzePanther для Windows](https://github.com/bodia229/bronzepanther-launcher/releases/download/launcher-v1.3.4/BronzePanther-Setup-1.3.4.exe)**

[Все выпуски](https://github.com/bodia229/bronzepanther-launcher/releases)

Установи лаунчер, зарегистрируйся или войди в разделе «Аккаунт» и нажми «Играть». Для первой подготовки нужен интернет: необходимые Minecraft, NeoForge и Java 25 будут подготовлены автоматически. Актуальный адрес сервера поступает от администратора автоматически.

## Сборки

| Сборка | Статус |
|---|---|
| Техномагия RPG | Доступна — Minecraft 26.1.2, NeoForge 26.1.2.122; 55 модов, 233 квеста, 19 глав |
| Индустрия | Скоро |
| Приключения | Скоро |

В Техномагии RPG есть магия, технологии, Applied Energistics 2, Powah, Industrial Neo, Twilight Forest, прокачка персонажа и удобства для инвентаря.

## Обновления

При включённом автообновлении лаунчер проверяет канал перед запуском. Обновление самого приложения предлагается отдельно с перезапуском. Пакеты проверяются по подписанному каналу Ed25519 и контрольным суммам SHA-256; миры, скриншоты и личные настройки сохраняются.

## Аккаунты и скины

Ник закрепляется за аккаунтом. В лаунчере доступны вход по паролю, запоминание зашифрованной сессии, загрузка PNG-скина и предпросмотр Steve/Alex. После изменения скина перезайди в игру. Для сервера сообщества требуется лаунчер 1.1.0 или новее.

Аккаунты обслуживает сервис сообщества, работающий на компьютере владельца. Вход через Microsoft и Realms не реализованы.

Неофициальный проект сообщества, не связанный с Mojang или Microsoft. Моды и библиотеки сохраняют собственные лицензии.
