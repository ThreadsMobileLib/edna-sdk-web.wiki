#### Содержание
* [Общая информация](#Общая-информация)
* [Управление видимостью виджета](#Управление-видимостью-виджета)
	* [`SDK API ThreadsWidget.showChat()`](#`sdk-api-threadswidgetshowchat`)
		* [Пример](#Пример)
	* [`SDK API ThreadsWidget.hideChat()`](#`sdk-api-threadswidgethidechat`)
		* [Пример](#Пример)
	* [`SDK API ThreadsWidget.onHideChat(callback)`](#`sdk-api-threadswidgetonhidechatcallback`)
		* [Параметры](#Параметры)
		* [Пример](#Пример)
	* [`SDK API ThreadsWidget.version()`](#`sdk-api-threadswidgetversion`)
		* [Пример](#Пример)
	* [`SDK API ThreadsWidget.commitHash()`](#`sdk-api-threadswidgetcommithash`)
		* [Пример](#Пример)
	* [`SDK API ThreadsWidget.onLoad(callback)`](#`sdk-api-threadswidgetonloadcallback`)
		* [Параметры](#Параметры)
		* [Пример](#Пример)

### Общая информация

Для обращения методам и свойствам API используется глобальный объект `ThreadsWidget`

### Управление видимостью виджета

Нижеприведенные методы предназначены для управления видимостью Чата. Их следует использовать в случае, когда вместо [стандартной стартовой кнопки](Настройка-темы-оформления#chatbutton) используется другой способ (например, пользовательская стартовая кнопка) чтобы показать/скрыть Чат. Для переключения Чата в режим без стандартной стартовой кнопки нужно установить в [конфигурации Чата](Структура-конфигурационного-файла-settings.json) параметр `isContainerHidden` в значение `true`:

```json
"isContainerHidden": true
``` 

Полный пример создания собственной кнопки для управления видимостью Чата вы найдете в директории `examples/Custom button` SDK.

#### `SDK API ThreadsWidget.showChat()`

Отобразить контейнер с Чатом. 

##### Пример

```html
<button onclick="ThreadsWidget.showChat()">Показать</button>
```

#### `SDK API ThreadsWidget.hideChat()`

Скрыть контейнер с Чатом. 

##### Пример

```html
<button onclick="ThreadsWidget.hideChat()">Скрыть</button>
```

#### `SDK API ThreadsWidget.onHideChat(callback)`

Метод позволяет указать функцию обратного вызова, выполняющуюся при закрытии Чата. Например, эта функция может использована для того, чтобы сделать пользовательскую стартовую кнопку видимой.

##### Параметры

`callback` - функция, которая будет выполнена при закрытии Чата

##### Пример

```js
ThreadsWidget.onHideChat(function() {
    $('#custom').fadeIn('fast')
})
```

#### `SDK API ThreadsWidget.version()`

Метод, возвращающий версию Чата

##### Пример

```js
ThreadsWidget.version()
```

#### `SDK API ThreadsWidget.commitHash()`

Метод, возвращающий хеш коммита, на котором собран Чат

##### Пример

```js
ThreadsWidget.commitHash()
```

#### `SDK API ThreadsWidget.onLoad(callback)`

Метод позволяет указать функцию обратного вызова, выполняющуюся при завершении загрузки Чата. 

##### Параметры

`callback` - функция, которая будет выполнена при завершении загрузки Чата

##### Пример

```js
ThreadsWidget.onLoad(function() {
    // remove preloaders etc.
})
```
