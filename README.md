# ShyFox CSSHacks (Firefox 161+)

Порт и адаптация темы [**ShyFox**](https://github.com/Naezr/ShyFox) на базе модулей [**MrOtherGuy/firefox-csshacks**](https://github.com/MrOtherGuy/firefox-csshacks) для актуальных версий **Firefox (161+ / Nova UI)**.

## Особенности сборки

- **База из `MrOtherGuy/firefox-csshacks`:**
  - UI (`chrome/chrome/`): `hide_tabs_toolbar_v2`, `hide_toolbox_top_bottom_borders`, `urlbar_centered_text`, `adjustable_ui_rounding`, `rounded_menupopups`, `compact_proton`, `iconized_main_menu`, `iconized_*_context_menu`.
  - Контент (`chrome/content/`): `dark_settings_pages`, `css_scrollbar_width_color`, `about_page_scrollbars`, `compact_about_config`, `compact_addons_manager`, `limit_css_data_leak`.
- **Адаптация 3-панельного интерфейса ShyFox под Firefox 161+:**
  - Переход на актуальный CSS-синтаксис Firefox (`-moz-pref(...)`, `:not([chromehidden~="toolbar"])`, `[_moz-menuactive]`, `[collapsed]`, `[disabled]`, `[inFullscreen]`, `[inDOMFullscreen]`, `[open]`).
  - Совместимость с новой разметкой боковой панели (`#sidebar-container`, `.sidebar-browser-stack`, `#sidebar-panel-header`) и Top-Layer Popover API (`#urlbar:popover-open`).
  - Единая 4-сторонняя скруглённая обводка области контента (`.browserContainer`) без асимметрии Firefox Nova.
  - Чистая анимация скрытия всех 3 панелей без остаточных рамок (`transition-property`).
  - Кнопки управления окном перенесены в `#TabsToolbar`: при скрытых верхней и правой панелях в верхней рамке отображаются 3 аккуратные точки-индикатора, разворачивающиеся в полноразмерную капсулу при наведении.
  - Исправлен контраст текста акцентных кнопок (`--button-text-color-primary: #ffffff`).
  - Всплывающая по центру адресная строка (*Floating Search*) сделана опциональной и по умолчанию отключена (`shyfox.disable.floating.search = true`).

## Структура репозитория

```text
.
├── chrome/
│   ├── chrome/            # Модули UI из MrOtherGuy/firefox-csshacks
│   ├── content/           # Модули контента из MrOtherGuy/firefox-csshacks
│   ├── icons/             # Монохромные иконки
│   ├── ShyFox/            # Адаптированные стили ShyFox
│   ├── userChrome.css     # Сборка и слой совместимости для Firefox 161+
│   ├── userContent.css    # Контент-стили, Sidebery, about:* и новая вкладка
│   ├── wallpaper.png
│   └── wallpaper-light.png
├── sidebery-settings.json # Настройки Sidebery
├── user.js                # Необходимые параметры Firefox
├── LICENSE                # MPL-2.0
└── README.md
```

## Установка

1. Установите расширения:
   - [**Sidebery**](https://addons.mozilla.org/firefox/addon/sidebery)
   - [**Userchrome Toggle Extended**](https://addons.mozilla.org/firefox/addon/userchrome-toggle-extended/)
2. Откройте папку профиля Firefox (`about:support` → *Папка профиля* → *Открыть папку*) и закройте браузер.
3. Скопируйте в папку профиля содержимое репозитория: папку `chrome/` и файл `user.js`.
4. Запустите Firefox:
   - В настройках **Sidebery** импортируйте `sidebery-settings.json`.
   - В настройках **Userchrome Toggle Extended** включите *Allow multiple styles to be active together*, активируйте первые 4 переключателя и задайте сочетания клавиш в `about:addons` → ⚙️ → *Управление сочетаниями клавиш расширений*:
     - `Hide Sidebar`: `Ctrl + Alt + A`
     - `Hide Toolbar`: `Ctrl + Alt + D`
     - `Hide Navbar`: `Ctrl + Alt + S`
     - `Clean Mode`: `Ctrl + Alt + X`
5. В *Настройке панели инструментов* перенесите нужные кнопки на правую панель (`#TabsToolbar`) и верхнюю панель (`#nav-bar`).

## Опции `about:config`

| Параметр | По умолчанию (`user.js`) | Описание |
| :--- | :--- | :--- |
| `shyfox.disable.floating.search` | `true` | Отключает всплывающую по центру адресную строку (при `false` возвращает её) |
| `shyfox.enable.ext.mono.toolbar.icons` | `true` | Монохромные иконки поддерживаемых расширений на панели |
| `shyfox.enable.ext.mono.context.icons` | `true` | Монохромные иконки поддерживаемых расширений в контекстных меню |
| `shyfox.enable.context.menu.icons` | `false` | Иконки ShyFox в контекстных меню (отключены, используются модули `firefox-csshacks`) |
| `shyfox.larger.context.menu` | `false` | Увеличенные отступы в контекстных меню |
| `shyfox.disable.compact.unified.extensions` | `false` | Отключает сетку расширений `4×N` |
| `shyfox.remove.window.controls` | `false` | Полностью скрывает кнопки управления окном |
| `shyfox.force.native.controls` | `false` | Использовать нативные системные кнопки окна на Linux |

## Лицензия и благодарности

Распространяется под лицензией **Mozilla Public License 2.0 (MPL-2.0)**.

Основано на проектах:
- [**Naezr/ShyFox**](https://github.com/Naezr/ShyFox)
- [**MrOtherGuy/firefox-csshacks**](https://github.com/MrOtherGuy/firefox-csshacks)
