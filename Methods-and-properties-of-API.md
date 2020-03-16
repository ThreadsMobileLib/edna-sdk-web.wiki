#### Table of contents
* [General info](#general-info)
* [Visibility settings](#visibility-settings)
	* [`SDK API ThreadsWidget.showChat()`](#`sdk-api-threadswidgetshowchat`)
		* [Example](#example)
	* [`SDK API ThreadsWidget.hideChat()`](#`sdk-api-threadswidgethidechat`)
		* [Example](#example)
	* [`SDK API ThreadsWidget.onHideChat(callback)`](#`sdk-api-threadswidgetonhidechatcallback`)
		* [Parameters](#parameters)
		* [Example](#example)
	* [`SDK API ThreadsWidget.version()`](#`sdk-api-threadswidgetversion`)
		* [Example](#example)
	* [`SDK API ThreadsWidget.commitHash()`](#`sdk-api-threadswidgetcommithash`)
		* [Example](#example)
	* [`SDK API ThreadsWidget.onLoad(callback)`](#`sdk-api-threadswidgetonloadcallback`)
		* [Parameters](#parameters)
		* [Example](#example)
	* [`SDK API ThreadsWidget.setLocale(locale)`](#`sdk-api-threadswidgetsetlocalelocale`)
		* [Example](#example)

### General info

Use global object `ThreadsWidget` to access methods and properties of API.

### Visibility settings

The below methods are devised to manage chat visibility. For example, use them if you deploy custom methods to show/hide the chat instead of the start button [стандартной стартовой кнопки](Настройка-темы-оформления#chatbutton). To switch the chat in the mode without standard start button set the parameter `isContainerHidden` in [конфигурации Чата](Структура-конфигурационного-файла-settings.json) as `true`:

```json
"isContainerHidden": true
``` 

The full example of custom button creation to manage the visibility of the chat you can find in the folder `examples/Custom button`.

#### `SDK API ThreadsWidget.showChat()`

Show chat container. 

##### Example

```html
<button onclick="ThreadsWidget.showChat()">Show</button>
```

#### `SDK API ThreadsWidget.hideChat()`

Hide chat container.

##### Example

```html
<button onclick="ThreadsWidget.hideChat()">Hide</button>
```

#### `SDK API ThreadsWidget.onHideChat(callback)`

The method is used to identify the callback function executed at the chat closure. E.g., the function can be used to make the custom button visible.

##### Parameters

`callback` - function executed at the chat closure

##### Example

```js
ThreadsWidget.onHideChat(function() {
    $('#custom').fadeIn('fast')
})
```

#### `SDK API ThreadsWidget.version()`

Method returning chat version

##### Example

```js
ThreadsWidget.version()
```

#### `SDK API ThreadsWidget.commitHash()`

Method returning the hash of the commit of the chat build

##### Example

```js
ThreadsWidget.commitHash()
```

#### `SDK API ThreadsWidget.onLoad(callback)`

The method is used to identify the callback function executed when the chat is loaded.

##### Parameters

`callback` - function executed when the chat is loaded 

##### Example

```js
ThreadsWidget.onLoad(function() {
    // remove preloaders etc.
})
```

#### `SDK API ThreadsWidget.setLocale(locale)`

Method changing chat locale language

##### Example

```js
ThreadsWidget.setLocale('ru')
```
