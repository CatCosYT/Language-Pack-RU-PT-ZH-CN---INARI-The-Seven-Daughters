# Localization RU — INARI: The Seven Daughters

<p align="center">
  <img alt="BepInEx 5" src="https://img.shields.io/badge/BepInEx-5.x-blueviolet">
  <img alt="Unity" src="https://img.shields.io/badge/Unity-6000.3-black">
  <img alt="Languages" src="https://img.shields.io/badge/Languages-RU%20%7C%20PT--BR%20%7C%20ZH--Hans%20%7C%20ZH--Hant-crimson">
</p>

Мод локализации для **INARI: The Seven Daughters** (Playtest / Alpha), созданный на базе **BepInEx**.

<details>
<summary><b>🇬🇧 English description</b></summary>

A **BepInEx**-based localization plugin for **INARI: The Seven Daughters** (Playtest).  
It injects new languages directly into the game's language settings without replacing original game files:
- **Russian (`ru`)**
- **Portuguese (Brazil) (`pt-BR`)**
- **Simplified Chinese (`zh-Hans`)**
- **Traditional Chinese (`zh-Hant`)**

**Installation:**
1. Download the latest archive from [**Releases**](https://github.com/OWNER/REPO/releases/latest).
2. Extract the contents into the game's root folder (next to the `.exe` file, so `BepInEx/` and `winhttp.dll` sit beside it).
3. Launch the game and select your language in the main menu.
4. **Steam Deck / Linux (Proton):** add to Steam launch options:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

</details>

---

### Что это такое?

Это плагин на основе **BepInEx**, который добавляет с нуля новые языки в настройки игры:
- **Русский (`ru`)**
- **Португальский (Бразилия) (`pt-BR`)**
- **Китайский упрощённый (`zh-Hans`)**
- **Китайский традиционный (`zh-Hant`)**

> Это **не подмена существующих файлов** игры — оригинальные локали и ресурсы остаются нетронутыми.

Переведены все диалоги и тексты интерфейса, доступные в Playtest-версии.

#### Особенности:
- **Автоподдержка CJK-шрифтов** — автоматический подбор системных шрифтов Windows или файлов из `Data/Fonts/` для упрощённого и традиционного китайского (ручная установка шрифтов не требуется).
- **Проверка обновлений в игре** — при выходе новой версии появляется окно в стиле меню игры со списком изменений и ссылкой на скачивание.
- **Коррекция UI-текста** — встроенные правила выравнивания и размеров текста (`Data/text_overrides.json`) и оверлей **DevTools** для тонкой настройки.

---

### Как скачать и установить?

1. Скачайте актуальный архив со страницы [**Releases**](https://github.com/OWNER/REPO/releases/latest).
2. Распакуйте содержимое архива в **корневую папку игры** (туда, где находится `.exe` файл игры, чтобы папка `BepInEx` и файл `winhttp.dll` лежали рядом с ним).
3. Запустите игру.
4. В главном меню выберите нужный язык (например, **«Русский»**).

#### Для пользователей Steam Deck / Linux (Proton)
Добавьте в параметры запуска игры в Steam следующую строку:
```text
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

---

### Как удалить?

Достаточно переключить язык обратно в меню игры **или** удалить из папки с игрой:
- папку `BepInEx`
- файл `winhttp.dll`
- файл `doorstop_config.ini`

---

### Настройки (опционально)

После первого запуска игры создаётся файл конфигурации `BepInEx/config/com.localization.ru.cfg`.

<details>
<summary>Основные параметры конфига</summary>

| Секция | Параметр | Описание |
| :--- | :--- | :--- |
| `General` | `Enabled` | Включить / выключить плагин (`true` / `false`) |
| `General` | `Mode` | `Follow` — перевод по языку из меню игры; `Force` — принудительный перевод на `ForceLocale`; `Off` — выключен |
| `General` | `ForceLocale` | Код языка для режима `Force` (`ru`, `pt-BR`, `zh-Hans`, `zh-Hant`) |
| `General` | `TranslatorCredit` | Подпись переводчика в углу главного меню (оставьте пустым, чтобы скрыть) |
| `Updates` | `CheckForUpdates` | Проверять обновления при запуске игры (`true` / `false`) |
| `DevTools` | `ToggleKey` / `PickKey` | Клавиши внутриигрового редактора отступов текста (по умолчанию `F8` и `F7`) |

</details>

---

### Примечание

Если встретите непереведённый фрагмент, текст, выходящий за рамки, или неточность в переводе — создайте [**Issue**](https://github.com/OWNER/REPO/issues) (укажите, где именно и при каких действиях это появилось, по возможности приложите скриншот).

При разработке не использовались чужие переводы — я о них просто не знал `╮( ╯ ╰ )╭`

---

### История изменений

#### v0.2.3-Alpha
* Added Traditional Chinese (繁體中文 / zh-Hant) localization support
* Добавлена поддержка традиционного китайского языка (繁體中文 / zh-Hant)
* 新增繁體中文（繁體中文 / zh-Hant）支持
* Fixed Chinese font generation returning null and CJK characters failing to render in-game
* Исправлена ошибка генерации китайского шрифта (return null) и отображение иероглифов в игре
* 修复中文字体烘焙生成返回 null 以及游戏内汉字无法显示的问题
* Applied CJK font fallback globally across all game texts (TextMeshPro & legacy UI.Text) with automatic OS font detection (no manual font installation required)
* Глобальный фолбэк CJK-шрифта теперь применяется ко всем текстам игры (TextMeshPro и UI.Text), добавлен автоподхват системных шрифтов Windows без ручной установки
* 将 CJK 字体回退全局应用至游戏内所有文本（TextMeshPro 与 UI.Text），支持自动识别系统自带中文字体（无需手动安装字体）
* Fixed translator credit display in the main menu for non-Russian languages and Force mode
* Исправлено отображение подписи переводчика в главном меню для не-русских языков и режима Force
* 修复非俄语界面及 Force 模式下主菜单署名无法显示的问题

#### v0.2.2-Alpha
* Исправлен перевод в русском языке (спасибо **blessme**).
