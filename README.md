```markdown
# Localization RU — INARI: The Seven Daughters

<p align="center">
  <img alt="BepInEx 5" src="https://img.shields.io/badge/BepInEx-5.x-blueviolet">
  <img alt="Unity" src="https://img.shields.io/badge/Unity-6000.3-black">
  <img alt="Languages" src="https://img.shields.io/badge/Mod%20Languages-RU%20%7C%20PT--BR%20%7C%20ES%20%7C%20ZH--Hans%20%7C%20ZH--Hant-crimson">
  <img alt="Languages" src="https://img.shields.io/badge/Mod%20Languages-RU%20%7C%20PT--BR%20%7C%20ES%20%7C%20ZH--Hans%20%7C%20ZH--Hant-crimson">
</p>

> **Required BepInEx 5.x.**  
>If you are obtaining the files directly from the repository (rather than using a pre-built archive from [Releases](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/releases/latest)), you must first install [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) into the game's root directory. The pre-built releases already include BepInEx and are ready for installation right out of the box.

<details open>
<summary><b>🇬🇧 English</b></summary>

### What is this?

A **BepInEx**-based localization plugin for **INARI: The Seven Daughters** (Playtest / Alpha) that injects new languages directly into the game's settings:
- **Russian (`ru`)**
- **Portuguese (Brazil) (`pt-BR`)**
- **Spanish (`es`)**
- **Spanish (`es`)**
- **Simplified Chinese (`zh-Hans`)**
- **Traditional Chinese (`zh-Hant`)**

> This does **not replace original game files** — native locales and assets remain untouched.

All dialogues and UI texts available in the Playtest build are translated.

#### Features:
- **Automatic CJK font support** — automatically detects Windows system fonts or font files in `Data/Fonts/` for Simplified and Traditional Chinese (no manual font installation required).
- **In-game update checker** — notifies you when a new version is available with an INARI-styled changelog window and release links.
- **UI text layout overrides** — built-in text position/size rules (`Data/text_overrides.json`) and an in-game **DevTools** overlay.

---

### Download & Installation

1. Download the latest archive from [**Releases**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/releases/latest).
2. Extract the archive into the **game's root folder** (where the `.exe` is located, so `BepInEx/` and `winhttp.dll` are next to it).
3. Launch the game.
4. Select your preferred language in the main menu.

> **Using files from the repository instead of Releases?**  
> You need a working [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) installation in the game root first. Releases already include BepInEx; the repository contains the plugin source / data only.

> **Using files from the repository instead of Releases?**  
> You need a working [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) installation in the game root first. Releases already include BepInEx; the repository contains the plugin source / data only.

#### Steam Deck / Linux (Proton)
Add the following to the game's Steam launch options:
```text
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

---

### Uninstallation

Simply switch the language back in the game menu **or** delete the following from the game folder:
- `BepInEx/` folder
- `winhttp.dll`
- `doorstop_config.ini`

---

### Configuration (Optional)

After the first launch, a config file is generated at `BepInEx/config/com.localization.ru.cfg`.

| Section | Key | Description |
| :--- | :--- | :--- |
| `General` | `Enabled` | Enable / disable the plugin (`true` / `false`) |
| `General` | `Mode` | `Follow` — translate based on in-game language; `Force` — always translate to `ForceLocale`; `Off` — disabled |
| `General` | `ForceLocale` | Locale code used in `Force` mode (`ru`, `pt-BR`, `es`, `zh-Hans`, `zh-Hant`) |
| `General` | `ForceLocale` | Locale code used in `Force` mode (`ru`, `pt-BR`, `es`, `zh-Hans`, `zh-Hant`) |
| `General` | `TranslatorCredit` | Translator credit shown in the main menu corner (leave empty to hide) |
| `Updates` | `CheckForUpdates` | Check for updates on game startup (`true` / `false`) |
| `DevTools` | `ToggleKey` / `PickKey` | Hotkeys for the in-game text layout editor (`F8` and `F7` by default) |

---

### Notes

Spanish translation by **senm1t**. Plugin/mod by the repository author.

Spanish translation by **senm1t**. Plugin/mod by the repository author.

If you find an untranslated line, text overflow, or translation issue, please open an [**Issue**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/issues) (describe where and how it occurred, and attach a screenshot if possible).

No third-party translations were used during development (apart from the Spanish contribution by **senm1t**) — I simply didn't know about them `╮( ╯ ╰ )╭`
No third-party translations were used during development (apart from the Spanish contribution by **senm1t**) — I simply didn't know about them `╮( ╯ ╰ )╭`

---

### Changelog

#### v0.2.4-Alpha
* Added update checker
* Added Spanish language (by senm1t)

#### v0.2.3-Alpha
* Added Traditional Chinese (繁體中文 / `zh-Hant`) localization support
* Fixed Chinese font generation returning `null` and CJK characters failing to render in-game
* Applied CJK font fallback globally across all game texts (`TextMeshPro` & legacy `UI.Text`) with automatic OS font detection (no manual font installation required)
* Fixed translator credit display in the main menu for non-Russian languages and `Force` mode

#### v0.2.2-Alpha
* Fixed Russian translation issues (thanks to **blessme**).
</details>

<details>
<summary><b>🇷🇺 Русский</b></summary>

### Что это такое?

Это плагин на основе **BepInEx** для **INARI: The Seven Daughters** (Playtest / Alpha), который добавляет с нуля новые языки в настройки игры:
- **Русский (`ru`)**
- **Португальский (Бразилия) (`pt-BR`)**
- **Испанский (`es`)**
- **Испанский (`es`)**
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

1. Скачайте актуальный архив со страницы [**Releases**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/releases/latest).
2. Распакуйте содержимое архива в **корневую папку игры** (туда, где находится `.exe` файл игры, чтобы папка `BepInEx` и файл `winhttp.dll` лежали рядом с ним).
3. Запустите игру.
4. В главном меню выберите нужный язык (например, **«Русский»**).

> **Берёте файлы из репозитория, а не из Releases?**  
> Сначала установите [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) в корень игры. В релизах BepInEx уже включён; в репозитории — только плагин и данные локализации.

> **Берёте файлы из репозитория, а не из Releases?**  
> Сначала установите [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) в корень игры. В релизах BepInEx уже включён; в репозитории — только плагин и данные локализации.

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

| Секция | Параметр | Описание |
| :--- | :--- | :--- |
| `General` | `Enabled` | Включить / выключить плагин (`true` / `false`) |
| `General` | `Mode` | `Follow` — перевод по языку из меню игры; `Force` — принудительный перевод на `ForceLocale`; `Off` — выключен |
| `General` | `ForceLocale` | Код языка для режима `Force` (`ru`, `pt-BR`, `es`, `zh-Hans`, `zh-Hant`) |
| `General` | `ForceLocale` | Код языка для режима `Force` (`ru`, `pt-BR`, `es`, `zh-Hans`, `zh-Hant`) |
| `General` | `TranslatorCredit` | Подпись переводчика в углу главного меню (оставьте пустым, чтобы скрыть) |
| `Updates` | `CheckForUpdates` | Проверять обновления при запуске игры (`true` / `false`) |
| `DevTools` | `ToggleKey` / `PickKey` | Клавиши внутриигрового редактора отступов текста (по умолчанию `F8` и `F7`) |

---

### Примечание

Испанский перевод — **senm1t**. Плагин/мод — автора репозитория.

Испанский перевод — **senm1t**. Плагин/мод — автора репозитория.

Если встретите непереведённый фрагмент, текст, выходящий за рамки, или неточность в переводе — создайте [**Issue**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/issues) (укажите, где именно и при каких действиях это появилось, по возможности приложите скриншот).

При разработке не использовались чужие переводы (кроме испанского от **senm1t**) — я о них просто не знал `╮( ╯ ╰ )╭`
При разработке не использовались чужие переводы (кроме испанского от **senm1t**) — я о них просто не знал `╮( ╯ ╰ )╭`

---

### История изменений

#### v0.2.4-Alpha
* Добавлена система проверки обновлений
* Добавлен испанский язык (от senm1t)

#### v0.2.3-Alpha
* Добавлена поддержка традиционного китайского языка (繁體中文 / `zh-Hant`)
* Исправлена ошибка генерации китайского шрифта (`return null`) и отображение иероглифов в игре
* Глобальный фолбэк CJK-шрифта теперь применяется ко всем текстам игры (`TextMeshPro` и `UI.Text`), добавлен автоподхват системных шрифтов Windows без ручной установки
* Исправлено отображение подписи переводчика в главном меню для не-русских языков и режима `Force`

#### v0.2.2-Alpha
* Исправлен перевод в русском языке (спасибо **blessme**).
</details>

<details>
<summary><b>🇨🇳 简体中文</b></summary>

### 这是什么？

这是一个基于 **BepInEx** 开发的 **《INARI: The Seven Daughters》**（Playtest / Alpha）本地化模组，可以直接向游戏设置中添加全新语言：
- **俄语 (`ru`)**
- **葡萄牙语（巴西） (`pt-BR`)**
- **西班牙语 (`es`)**
- **西班牙语 (`es`)**
- **简体中文 (`zh-Hans`)**
- **繁體中文 (`zh-Hant`)**

> 本模组**不会替换游戏原始文件**，游戏原生语言与资源均保持完整。

已翻译 Playtest 测试版中全部可用的对话与界面文本。

#### 主要特性：
- **自动支持 CJK 字体** — 自动识别 Windows 系统自带中文字体或 `Data/Fonts/` 中的字体文件，无需手动安装字体。
- **游戏内更新检查** — 有新版本时会在游戏内弹出与原版 UI 风格一致的更新提示窗口，支持查看更新日志与跳转下载。
- **UI 文本排版修正** — 内置文本位置与字号修正规则（`Data/text_overrides.json`）及游戏内 **DevTools** 调试面板。

---

### 下载与安装

1. 前往 [**Releases**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/releases/latest) 页面下载最新压缩包。
2. 将压缩包内容解压至**游戏根目录**（即 `.exe` 可执行文件所在目录，确保 `BepInEx` 文件夹和 `winhttp.dll` 与其位于同一级）。
3. 启动游戏。
4. 在主菜单中选择你需要的语言。

> **直接使用仓库文件而不是 Releases？**  
> 请先自行安装 [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) 到游戏根目录。Release 包已内含 BepInEx；仓库仅包含插件与本地化数据。

> **直接使用仓库文件而不是 Releases？**  
> 请先自行安装 [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) 到游戏根目录。Release 包已内含 BepInEx；仓库仅包含插件与本地化数据。

#### Steam Deck / Linux (Proton) 用户
请在 Steam 游戏启动选项中添加以下参数：
```text
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

---

### 如何卸载？

只需在游戏菜单中切换回原版语言，**或者**从游戏目录中删除以下内容：
- `BepInEx` 文件夹
- `winhttp.dll`
- `doorstop_config.ini`

---

### 配置文件（可选）

首次启动游戏后会生成配置文件 `BepInEx/config/com.localization.ru.cfg`。
首次启动游戏后会生成配置文件 `BepInEx/config/com.localization.ru.cfg`。

| 分类 | 参数 | 说明 |
| :--- | :--- | :--- |
| `General` | `Enabled` | 启用 / 禁用插件（`true` / `false`） |
| `General` | `Mode` | `Follow` — 跟随游戏菜单语言；`Force` — 强制使用 `ForceLocale`；`Off` — 关闭 |
| `General` | `ForceLocale` | `Force` 模式下使用的语言代码（`ru`、`pt-BR`、`es`、`zh-Hans`、`zh-Hant`） |
| `General` | `TranslatorCredit` | 主菜单角落显示的译者署名（留空则隐藏） |
| `Updates` | `CheckForUpdates` | 启动游戏时自动检查更新（`true` / `false`） |
| `DevTools` | `ToggleKey` / `PickKey` | 游戏内文本排版编辑器的快捷键（默认为 `F8` 和 `F7`） |

---

### 备注

西班牙语翻译由 **senm1t** 提供。插件/模组由仓库作者维护。

西班牙语翻译由 **senm1t** 提供。插件/模组由仓库作者维护。

如果遇到未翻译片段、文本超出边框或翻译不准确之处，欢迎提交 [**Issue**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/issues)（请说明具体位置及触发操作，如有截图更佳）。

开发过程中未使用任何第三方翻译（西班牙语部分由 **senm1t** 提供）——我只是根本不知道它们的存在 `╮( ╯ ╰ )╭`
开发过程中未使用任何第三方翻译（西班牙语部分由 **senm1t** 提供）——我只是根本不知道它们的存在 `╮( ╯ ╰ )╭`

---

### 更新日志

#### v0.2.4-Alpha
* 新增了更新检查系统
* 新增西班牙语（由 senm1t 提供）

#### v0.2.3-Alpha
* 新增繁體中文（繁體中文 / `zh-Hant`）支持
* 修复中文字体烘焙生成返回 `null` 以及游戏内汉字无法显示的问题
* 将 CJK 字体回退全局应用至游戏内所有文本（`TextMeshPro` 与 `UI.Text`），支持自动识别系统自带中文字体（无需手动安装字体）
* 修复非俄语界面及 `Force` 模式下主菜单署名无法显示的问题

#### v0.2.2-Alpha
* 修正了俄语文本翻译（感谢 **blessme**）。

</details>

<details>
<summary><b>🇹🇼 繁體中文</b></summary>

### 這是什麼？

這是一個基於 **BepInEx** 開發的 **《INARI: The Seven Daughters》**（Playtest / Alpha）在地化模組，可直接向遊戲設定中新增語言：
- **俄語 (`ru`)**
- **葡萄牙語（巴西） (`pt-BR`)**
- **西班牙語 (`es`)**
- **西班牙語 (`es`)**
- **簡體中文 (`zh-Hans`)**
- **繁體中文 (`zh-Hant`)**

> 本模組**不會覆蓋遊戲原始檔案**，遊戲原生語言與資源皆保持完整。

已翻譯 Playtest 測試版中所有可用的對話與介面文字。

#### 主要功能：
- **自動支援 CJK 字體** — 自動偵測 Windows 系統內建中文字體或 `Data/Fonts/` 內的字體檔案，無需手動安裝字體。
- **遊戲內更新檢查** — 有新版本時會在遊戲內彈出符合原版 UI 風格的更新視窗，可檢視更新日誌並開啟下載連結。
- **UI 文字排版修正** — 內建文字位置與字級修正規則（`Data/text_overrides.json`）及遊戲內 **DevTools** 調整工具。

---

### 下載與安裝

1. 前往 [**Releases**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/releases/latest) 頁面下載最新壓縮檔。
2. 將壓縮檔內容解壓縮至**遊戲根目錄**（即 `.exe` 執行檔所在資料夾，讓 `BepInEx` 資料夾與 `winhttp.dll` 位於其旁）。
3. 啟動遊戲。
4. 在主選單中選擇您需要的語言。

> **直接使用倉庫檔案而不是 Releases？**  
> 請先自行安裝 [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) 到遊戲根目錄。Release 包已內含 BepInEx；倉庫僅包含外掛與在地化資料。

> **直接使用倉庫檔案而不是 Releases？**  
> 請先自行安裝 [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) 到遊戲根目錄。Release 包已內含 BepInEx；倉庫僅包含外掛與在地化資料。

#### Steam Deck / Linux (Proton) 使用者
請在 Steam 遊戲啟動選項中加入以下參數：
```text
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

---

### 如何移除？

只需在遊戲選單中切換回原本的語言，**或者**從遊戲資料夾刪除以下項目：
- `BepInEx` 資料夾
- `winhttp.dll`
- `doorstop_config.ini`

---

### 設定檔（選用）

首次啟動遊戲後會產生設定檔 `BepInEx/config/com.localization.ru.cfg`。
首次啟動遊戲後會產生設定檔 `BepInEx/config/com.localization.ru.cfg`。

| 區塊 | 參數 | 說明 |
| :--- | :--- | :--- |
| `General` | `Enabled` | 啟用 / 停用外掛（`true` / `false`） |
| `General` | `Mode` | `Follow` — 跟隨遊戲選單語言；`Force` — 強制使用 `ForceLocale`；`Off` — 關閉 |
| `General` | `ForceLocale` | `Force` 模式使用的語言代碼（`ru`、`pt-BR`、`es`、`zh-Hans`、`zh-Hant`） |
| `General` | `TranslatorCredit` | 主選單角落顯示的譯者署名（留空即可隱藏） |
| `Updates` | `CheckForUpdates` | 啟動遊戲時自動檢查更新（`true` / `false`） |
| `DevTools` | `ToggleKey` / `PickKey` | 遊戲內文字排版編輯器的快捷鍵（預設為 `F8` 與 `F7`） |

---

### 備註

西班牙語翻譯由 **senm1t** 提供。外掛/模組由倉庫作者維護。

西班牙語翻譯由 **senm1t** 提供。外掛/模組由倉庫作者維護。

若遇到未翻譯片段、文字超出邊框或翻譯不準確之處，歡迎建立 [**Issue**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/issues)（請註明出現位置與觸發方式，若能附上截圖更好）。

開發過程中未使用任何第三方翻譯（西班牙語部分由 **senm1t** 提供）——我只是單純不知道它們的存在 `╮( ╯ ╰ )╭`

---

### 更新日誌

#### v0.2.4-Alpha
* 新增了更新檢查系統
* 新增西班牙語（由 senm1t 提供）

#### v0.2.3-Alpha
* 新增繁體中文（繁體中文 / `zh-Hant`）支援
* 修復中文字體烘焙生成回傳 `null` 及遊戲內漢字無法顯示的問題
* 將 CJK 字體備援套用至遊戲內所有文字（`TextMeshPro` 與 `UI.Text`），支援自動偵測系統內建中文字體（無需手動安裝字體）
* 修復非俄語介面及 `Force` 模式下主選單署名無法顯示的問題

#### v0.2.2-Alpha
* 修正俄語文本翻譯（感謝 **blessme**）。

</details>

<details>
<summary><b>🇧🇷 Português (Brasil)</b></summary>

### O que é isso?

Este é um mod baseado em **BepInEx** para **INARI: The Seven Daughters** (Playtest / Alpha) que adiciona novos idiomas diretamente nas configurações do jogo:
- **Russo (`ru`)**
- **Português (Brasil) (`pt-BR`)**
- **Espanhol (`es`)**
- **Espanhol (`es`)**
- **Chinês Simplificado (`zh-Hans`)**
- **Chinês Tradicional (`zh-Hant`)**

> Ele **não substitui os arquivos originais** do jogo — os idiomas e recursos nativos permanecem intactos.

Todos os diálogos e textos de interface disponíveis na versão Playtest foram traduzidos.

#### Recursos:
- **Suporte automático a fontes CJK** — detecta automaticamente fontes do sistema Windows ou arquivos em `Data/Fonts/` para chinês simplificado e tradicional (sem necessidade de instalação manual).
- **Verificação de atualizações no jogo** — exibe uma janela estilizada como o menu do jogo quando há uma nova versão disponível, com notas de atualização e link para download.
- **Ajustes de layout de texto** — regras integradas de posição e tamanho de texto (`Data/text_overrides.json`) e o painel **DevTools** no jogo.

---

### Como baixar e instalar?

1. Baixe o arquivo mais recente na página [**Releases**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/releases/latest).
2. Extraia o conteúdo na **pasta raiz do jogo** (onde fica o arquivo `.exe`, de modo que a pasta `BepInEx` e o arquivo `winhttp.dll` fiquem ao lado dele).
3. Inicie o jogo.
4. No menu principal, selecione o idioma desejado.

> **Usando arquivos do repositório em vez de Releases?**  
> Você precisa instalar o [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) na raiz do jogo primeiro. Os Releases já incluem o BepInEx; o repositório contém apenas o plugin e os dados de localização.

> **Usando arquivos do repositório em vez de Releases?**  
> Você precisa instalar o [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) na raiz do jogo primeiro. Os Releases já incluem o BepInEx; o repositório contém apenas o plugin e os dados de localização.

#### Para usuários de Steam Deck / Linux (Proton)
Adicione a seguinte linha nas opções de inicialização do jogo no Steam:
```text
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

---

### Como remover?

Basta trocar o idioma de volta no menu do jogo **ou** excluir da pasta do jogo:
- a pasta `BepInEx`
- o arquivo `winhttp.dll`
- o arquivo `doorstop_config.ini`

---

### Configurações (Opcional)

Após a primeira execução, o arquivo de configuração é criado em `BepInEx/config/com.localization.ru.cfg`.

| Seção | Parâmetro | Descrição |
| :--- | :--- | :--- |
| `General` | `Enabled` | Ativar / desativar o plugin (`true` / `false`) |
| `General` | `Mode` | `Follow` — traduz conforme o idioma do menu; `Force` — força `ForceLocale`; `Off` — desativado |
| `General` | `ForceLocale` | Código do idioma para o modo `Force` (`ru`, `pt-BR`, `es`, `zh-Hans`, `zh-Hant`) |
| `General` | `ForceLocale` | Código do idioma para o modo `Force` (`ru`, `pt-BR`, `es`, `zh-Hans`, `zh-Hant`) |
| `General` | `TranslatorCredit` | Crédito do tradutor no canto do menu principal (deixe vazio para ocultar) |
| `Updates` | `CheckForUpdates` | Verificar atualizações ao iniciar o jogo (`true` / `false`) |
| `DevTools` | `ToggleKey` / `PickKey` | Teclas de atalho do editor de texto no jogo (`F8` e `F7` por padrão) |

---

### Observações

Tradução para o espanhol por **senm1t**. Plugin/mod pelo autor do repositório.

Tradução para o espanhol por **senm1t**. Plugin/mod pelo autor do repositório.

Se encontrar algum trecho sem tradução, texto saindo da caixa ou erro de tradução, abra uma [**Issue**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/issues) (informe onde aconteceu e como reproduzir; se possível, anexe uma captura de tela).

Nenhuma tradução de terceiros foi usada durante o desenvolvimento (exceto a contribuição em espanhol de **senm1t**) — eu simplesmente não sabia que existiam `╮( ╯ ╰ )╭`
Nenhuma tradução de terceiros foi usada durante o desenvolvimento (exceto a contribuição em espanhol de **senm1t**) — eu simplesmente não sabia que existiam `╮( ╯ ╰ )╭`

---

### Histórico de alterações

#### v0.2.4-Alpha
* Adicionado um sistema de verificação de atualizações
* Adicionado idioma espanhol (por senm1t)

#### v0.2.3-Alpha
* Adicionado suporte para Chinês Tradicional (繁體中文 / `zh-Hant`)
* Corrigido erro na geração da fonte chinesa (`return null`) e falha ao renderizar caracteres CJK no jogo
* Fallback global de fonte CJK aplicado a todos os textos do jogo (`TextMeshPro` e `UI.Text`) com detecção automática de fontes do sistema (sem instalação manual)
* Corrigida a exibição dos créditos do tradutor no menu principal para idiomas não-russos e modo `Force`

#### v0.2.2-Alpha
* Corrigida a tradução em russo (obrigado **blessme**).

</details>

<details>
<summary><b>🇪🇸 Español</b></summary>

### ¿Qué es esto?

Es un plugin basado en **BepInEx** para **INARI: The Seven Daughters** (Playtest / Alpha) que añade nuevos idiomas directamente en los ajustes del juego:
- **Ruso (`ru`)**
- **Portugués (Brasil) (`pt-BR`)**
- **Español (`es`)**
- **Español (`es`)**
- **Chino simplificado (`zh-Hans`)**
- **Chino tradicional (`zh-Hant`)**

> **No reemplaza los archivos originales** del juego — los idiomas y recursos nativos permanecen intactos.

Están traducidos todos los diálogos y textos de la interfaz disponibles en la versión Playtest.

#### Características:
- **Soporte automático de fuentes CJK** — detecta automáticamente fuentes del sistema Windows o archivos en `Data/Fonts/` para chino simplificado y tradicional (no requiere instalación manual de fuentes).
- **Comprobación de actualizaciones en el juego** — muestra una ventana con el estilo visual del juego cuando hay una nueva versión disponible, con notas de cambios y enlace de descarga.
- **Ajustes de diseño de texto** — reglas integradas de posición y tamaño (`Data/text_overrides.json`) y un panel **DevTools** dentro del juego.

---

### ¿Cómo descargar e instalar?

1. Descarga el archivo más reciente desde la sección [**Releases**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/releases/latest).
2. Extrae el contenido en la **carpeta raíz del juego** (donde está el archivo `.exe`, de modo que la carpeta `BepInEx` y `winhttp.dll` queden junto a él).
3. Inicia el juego.
4. En el menú principal, selecciona el idioma que prefieras.

> **¿Usas los archivos del repositorio en lugar de Releases?**  
> Necesitas instalar [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) en la raíz del juego primero. Los Releases ya incluyen BepInEx; el repositorio solo contiene el plugin y los datos de localización.

> **¿Usas los archivos del repositorio en lugar de Releases?**  
> Necesitas instalar [BepInEx 5](https://github.com/BepInEx/BepInEx/releases) en la raíz del juego primero. Los Releases ya incluyen BepInEx; el repositorio solo contiene el plugin y los datos de localización.

#### Para usuarios de Steam Deck / Linux (Proton)
Añade la siguiente línea en los parámetros de lanzamiento del juego en Steam:
```text
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

---

### ¿Cómo desinstalar?

Solo cambia el idioma de vuelta en el menú del juego **o** elimina de la carpeta del juego:
- la carpeta `BepInEx`
- el archivo `winhttp.dll`
- el archivo `doorstop_config.ini`

---

### Configuración (Opcional)

Tras iniciar el juego por primera vez, se crea el archivo `BepInEx/config/com.localization.ru.cfg`.

| Sección | Parámetro | Descripción |
| :--- | :--- | :--- |
| `General` | `Enabled` | Activar / desactivar el plugin (`true` / `false`) |
| `General` | `Mode` | `Follow` — traduce según el idioma del menú; `Force` — fuerza `ForceLocale`; `Off` — desactivado |
| `General` | `ForceLocale` | Código de idioma para el modo `Force` (`ru`, `pt-BR`, `es`, `zh-Hans`, `zh-Hant`) |
| `General` | `ForceLocale` | Código de idioma para el modo `Force` (`ru`, `pt-BR`, `es`, `zh-Hans`, `zh-Hant`) |
| `General` | `TranslatorCredit` | Firma del traductor en la esquina del menú principal (déjalo vacío para ocultarla) |
| `Updates` | `CheckForUpdates` | Buscar actualizaciones al iniciar el juego (`true` / `false`) |
| `DevTools` | `ToggleKey` / `PickKey` | Teclas del editor de posición de texto en el juego (`F8` y `F7` por defecto) |

---

### Notas

La traducción al español fue proporcionada por **senm1t**. Plugin/mod del autor del repositorio.
La traducción al español fue proporcionada por **senm1t**. Plugin/mod del autor del repositorio.

Si encuentras algún fragmento sin traducir, texto que se salga de los bordes o algún error de traducción, abre un [**Issue**](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/issues) (indica dónde ocurrió y qué estabas haciendo; si es posible, adjunta una captura de pantalla).

Durante el desarrollo no se utilizaron otras traducciones de terceros además de la proporcionada por **senm1t** — simplemente no sabía que existían `╮( ╯ ╰ )╭`

---

### Historial de cambios

#### v0.2.4-Alpha
* Se añadió un sistema de comprobación de actualizaciones
* Se añadió el idioma español (por senm1t)

#### v0.2.3-Alpha
* Añadido soporte para Chino tradicional (繁體中文 / `zh-Hant`)
* Corregido el error de generación de fuente china (`return null`) y la visualización de caracteres CJK en el juego
* Aplicado respaldo global de fuente CJK a todos los textos del juego (`TextMeshPro` y `UI.Text`) con detección automática de fuentes del sistema (sin instalación manual)
* Corregida la visualización de la firma del tradutor en el menú principal para idiomas distintos del ruso y el modo `Force`

#### v0.2.2-Alpha
* Corregida la traducción al ruso (gracias a **blessme**).

</details>
```