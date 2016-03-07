# Вступление

SASS - CSS-препроцессор. Он манимулирует CSS, используя переменные, примеси, наследование, циклы, условия и волженности. С помощью SASS стили писать проще, удобнее и быстрее. Первоисточник - [официальный гайд по SASS](http://sass-lang.com/guide).

# Переменные

Переменные в sass объявляются следующим образом: `$var-name: value;`. Пример:

```sass
$my-var1: #1abc9c;
$my-var2: 5em;
$my-var3: Arial, sans-serif;
```

Переменные можно использовать где угодно в коде стилей, они помогают избегать повторений в коде и добавляют гибкости при разработке и отладке. Возможные типы переменных в SASS: строки ("string example"), числа (1px, 5rem, 10), цвета (violet, #333, #1abc84), true/false, null, списки (пример списка - `$list-var: 5px solid white`, `$list-var: .3s all ease-in`) .В css правилах переменные можно использовать следующим образом:

```sass
a {
    padding: 15px $my-var2;
    color: $my-var1;
    font-family: $my-var3;
}
```
В нашем проекте переменные стоит объявлять в файле `sass/helpers/_variables.scss`.

# Примести (миксины) и функции

## Миксины

Примеси или миксины в SASS - это как-бы функции, которые позволяют переиспользовать повторяющийся css код, дают возможности выпонлять различные преобразования, могут иметь входные параметры. В отличие от чистых функций, миксины просто выводят значение, полученное из миксина, а не возвращает его.

Пример миксина:

```sass
@mixin general-transition {
    -webkit-transition: .3s all ease-in;
    -moz-transition: .3s all ease-in;
    -ms-transition: .3s all ease-in;
    -o-transition: .3s all ease-in;
    transition: .3s all ease-in;
}

@mixin big-paragraph ($color, $size) {
    color: $color;
    font-size: $size;
}
```

Использование:

```sass
p {
    @include big-paragraph(#777, 2.5em);
    font-family: Tahoma, sans-serif;
}
```

## Функции

Функции в SASS похожи на миксины, однако функции *возвращают* значение, а не выводят его прямиком в css-правило. Функции целесообразно использовать, например, для вычислений размерностей, либо каких-то других числовых значений.

Пример объявления функции:
```sass
@function calc-container-width($target, $container) {
  @return ($target / $container) * 100%;
}
```

Пример использования:
```sass
.container {
    width: calc-container-width(500px, 1200px);
}
```
Также, SASS предлагает некоторые функции из коробки, например `darken(color, amount)`, `lighten(color, amount)`, `saturate(color, amount)`, `desaturate(color, amount)`, `alpha(color)` и другие.

Миксины и функции в нашем проекте должны размещатсья в файле `sass/helpers/_mixins.scss`.

# Наследование

Наследование в SASS используется для расширения одного css-правила другим. Возьмём пример из официального гайда:

```sass
.message {
    border: 1px solid #ccc;
    padding: 10px;
    color: #333;
}

.success {
    @extend .message;
    border-color: green;
}

.error {
    @extend .message;
    border-color: red;
}
```

После компиляции в css код примет следующий вид:

```css
.message, .success, .error, .warning {
    border: 1px solid #cccccc;
    padding: 10px;
    color: #333;
}

.success {
    border-color: green;
}

.error {
    border-color: red;
}
```

# Циклы и условия

Циклы и условия в SASS работают также, как и в любом другом языке программирования. С помощью циклов удобно генерировать повторяющиеся классы, сетки и т.д.

Примеры циклов:

```sass
$colors: $color1, $color2, $color3, $color4;

@for $i from 1 through length($colors) {
    li:nth-child(#{$i}) {
      color: nth($colors, $i);
    } 
}
``` 

После компиляции код, приведённый выше, превратится в 4 отдельных css селектора.

Приведём пример, работающий аналогично, но с циклом `@each`:

```sass
$colors: $color1, $color2, $color3, $color4;

@each $color in $colors {
    li {
        color: $color;
    }
}
```

Пример с циклом `@while`:

```sass
$colors: $color1, $color2, $color3, $color4;
$colors-len: length($colors);

@while $colors-len > 0 {
    li {
        color: nth($colors, $colors-len)
    }
    $colors-len: $colors-len - 1;
}
```

И, напоследок, пример условий `@if-@else`:

```sass
$time: morning;

a {
    @if $time == morning {
      color: red;
    } @else if $time == afternoon {
      color: blue;
    } @else {
      color: grey;
    }
}
```

# Вложенности

SASS позволяет вкладывать css-селекторы друг в друга. Ниже будут приведены примеры влоденностей:

```sass
.contaiener {
    color: red;

    a {
        cursor: pointer;
    }
}
```
После компиляции код, приведённый выше, превратится в следйющий css код:

```css
.container {
   color: red;
}

.container a {
    cursor: pointer;
}
```

Особенностью вложенностей является возможность обратиться к селектору, находящемуся на уровень выше в иерархии вложенности. Это полезно, например, когда нужно добавить псевдоклассы `:hover`, `:active` и другие, при этом написав только одно sass правило. Для обращения на 1 ступень вверх по иерархии используется символ `&`. Очевидно, что если мы напишем css правило, и вложим в него селектор с амперсандом (`&`), то вложенное правило будет обращено к правилу на урвоень выше, то есть к самому себе. Пример:

```sass
a {
   color: red;

   &:hover {
       color: green;
   }

   &::before {
      content: 'test';
   }
}
```

Приведённый выше код скомпилируется в следующий набор css правил:

```css
a {
    color: red;
}

a:hover {
    color: green;
}

a::before {
    content: 'test';
}
```

--------------

# Заключение

В данном гайде расписана лишь часть возможностей SASS, основные моменты, которые желательно знать. Для более полного понимания SASS стоит изучить [официальную документацию](http://sass-lang.com/documentation/file.SASS_REFERENCE.html) и [гайд](http://sass-lang.com/guide).