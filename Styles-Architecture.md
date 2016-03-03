# Дерево каталогов стилей


Вот так выглядит дерево каталогов для стилей:

```
sass
├── base
│   ├── _normalize.scss
│   └── _typography.scss
├── components
│   ├── _buttons.scss
│   └── _navigation.scss
├── helpers
│   ├── _mixins.scss
│   └── _variables.scss
├── layout
│   ├── _footer.scss
│   ├── _grid.scss
│   └── _header.scss
├── main.scss
├── pages
├── themes
└── vendors
    ├── _bootstrap.scss
    └── _jquery-ui.scss
```
---------

### Каталог base

Тут находятся базовые стили, общие для всех страниц приложения. Здесь же должны находиться файлы сброса стилей (normalize или reset). Также, в этом каталоге, в файле `_typography.scss` должны находиться общие стили для текста (шрифты, рызмеры, начертания, вертикальный ритм, т.д.).