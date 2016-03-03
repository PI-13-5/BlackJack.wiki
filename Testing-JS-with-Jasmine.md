
Jasmine - это BDD фреймворк для тестирования JS кода. Основной источник по Jasmine - [официальная документация](http://jasmine.github.io/edge/introduction.html).


# Запуск тестов
В нашем проекте папка с тестами находится в каталоге `WebContent/spec`. Для единоразовой автоматической прогонки всех тестов достаточно выполнить команду `gulp jasmine` в консоли, находясь в директории `WebContent` (естественно, заранее имея установленными все npm модули, [подробнее смотри тут](https://github.com/PI-13-5/BlackJack/wiki/NodeJS-Set-Up)). Также, при работе над тестами, может быть удобным запустить `gulp jasmine:watch`, чтобы при каждом сохранении какого-либа файла в каталоге `spec` тесты перезапускались сами.

# Основы Jasmine

Все тесты в Jasmine делятся на группы (`suits`), которые определяются блоком/областью видимости функции `describe`. Внутри `describe` находятся сами тесты, которые обозначаются функцией/блоком `it`. Чтобы что-нибудь протестировать, нужно создать блок `describe` и внутри него, в блоке `it` использовать какой-либо из мэтчеров для какой-нибудь функции (которою нужно будет предварительно импортировать в файл с тестом).

Пример простого теста на Jasmine:

```javascript
// Импортируем функцию random из файла another.js
import { random } from '../js/another';


// Объявляем блок describe, который принимает аргументами описание и функцию.
// Описание - просто строка, описывающая группу тестов. Вторым аргументом идёт
// функция, которая объявляется следующим образом: () => {  .../some code/... }
describe('test suit example', () => {
    // Объявляем блок it. Такой блок объявляет 1 тест. Он, так же, как и блок describe
    // принимает в качестве аргументов описание и функцию, в которой непосредсвенно
    // выполняется само тестирование нашей функции random.
    it('has to return a number and not null', () => {
        // Получаем значение, возвращаемое функцией random из файла another.js
        const testVar = random();

        // Выполняем метчинг значений. Синтаксис Jasmine говорит сам за себя:
        // мы ожидаем, что значение testVar, полученное из нашей функции,
        // не будет равным null.
        expect(testVar).not.toBeNull();
    });
});
```

Еще пример:

```javascript
import { helloWorld } from '../js/helloWorld.js';

describe("Hello world", () => {
    it("says world", () => {
        expect(helloWorld()).toContain("world");
    });

    it("says hello", () => {
        expect(helloWorld()).toEqual("Hello world!");
    });
});
```


# Мэтчеры в Jasmine

Jasmine предлагает ряд различных мэтчеров (matchers) для более гибкого тестирования. Ниже представлены некоторые из них:

```javascript
// Проверка на тип объекта
expect(...).toBe(...);
expect(...).not.toBe(...);

// Проверка на равенство
expect(...).toEqual(...);
expect(...).not.toEqual(...);

// Проверка на содержание
expect(...).toContain(...);
expect(...).not.toContain(...);

// Проверка на совпадение со строкой/регулярным выражением
expect(...).toMatch(/regex/);
expect(...).toMatch(string);
expect(...).not.toMatch(/regex/);
expect(...).not.toMatch(string);

// Проверка объекта на undefined
expect(...).toBeUndefined();
expect(...).not.toBeUndefined();
expect(...).toBeDefined();
expect(...).not.toBeDefined();

// Проверка объекта на null
expect(...).toBeNull();
expect(...).not.toBeNull();

// Проверка булевого значения
expect(...).toBeTruthy();
expect(...).not.toBeTruthy();
expect(...).toBeFalsy();
expect(...).not.toBeFalsy();

// Арифметические сравнения
expect(...).toBeGreaterThan(...);
expect(...).not.toBeGreaterThan(...);
expect(...).toBeLessThan(...);
expect(...)not.toBeLessThan(...);
```

Больше информации по мэтчерам пожно найти в [официальной документации по Jasmine](http://jasmine.github.io/edge/introduction.html).

### Отключение тестов

Чтобы отключить отдельный тесты (игнорировать их при запуске `gulp jasmine`), к определению блока можно добавить символ `x`:

1. игнорируем блок `describe`: `xdescribe`

2. игнорируем блок `it`: `xit`

Также, для того чтобы обозначить тест как незаконченный, можно внутри блока `it` выставть функцию `pending`. Название теста будет отображаться при прогонке всех тестов в консоли, но результат теста с вызванной функцией `pending` засчитываться не будет. Ниже представлен простой пример:

```javascript
import { helloWorld } from '../js/helloWorld.js';

describe("Hello world", () => {
    it("says world", () => {
        expect(helloWorld()).toContain("world");
        pending('this is why it is pending'); // Объявляем данный тест незаконченным
    });

    // Игнорируем данный тест.
    xit("says hello", () => {
        expect(helloWorld()).toEqual("Hello world!");
    });
});

// Игнорируем весю группу тестов
xdescribe("Hello world", () => {
    it("says world", () => {
        expect(helloWorld()).toContain("world");
    });
});
```

# Заключение

Нужно заметить, что блоки `describe` можно вкладывать друг в друга. Также, описания к блокам должны быть понятными и отображать смысл группы или теста.

В [официальной документации по Jasmine](http://jasmine.github.io/2.0/introduction.html) примедено намного больше примеров, чем в данном гайде, а сам фреймворк предлагает намного больше возможностей, чем было описано выше.