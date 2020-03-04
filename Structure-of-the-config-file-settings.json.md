Attribute | Description | Default value
--- | --- | ---
`filename` | Widget core (Javascript-file) | <code>"../../threadswidget-3.17.1.min.js"</code>
`style` | Path to the CSS-file with widget styles | <code>"../../threadswidget-3.17.1.min.css"</code>
`webchat/locale` | Widget language. Available values: "ru", "en" | <code>"ru"</code>
`webchat/connectDelay` | The time from the initialization of the widget to the establishment of the WebSocket connection (ms). | <code>0</code>
`webchat/wsReconnectType` | A way to reconnect WebSocket in case of loss of connection. 0 - (default) reconnect automatically. 1 - reconnect when a user sends a message | <code>0</code>
`webchat/wsMaxRetries` | Try to reconnect WebSocket this many times | <code>30</code>
`webchat/wsRetryTimeoutMs` | WebSocket reconnect timeout in ms | none
`webchat/allowedTypes` | Array of allowed file types | none
`webchat/package, webchat/uid` | Settings of Threads API | none
`webchat/hideWelcome` | Hide welcome block | <code>false</code>
`webchat/maximizeOnInit` | Maximize chat when the page opens. | <code>false</code>
`webchat/disableInputOnQuickReplies` | Block chat input when receiving buttons. | <code>false</code>
`webchat/welcome` | Welcome block setting. Welcome block consists of lines: pre (invitation introduce yourself, image 1) and post (message after introduction, image 2) | <code>{<br>&nbsp;"pre": {<br>&nbsp;&nbsp;"text": "Появились вопросы к нам? Давайте обсудим здесь.",<br>&nbsp;&nbsp;"notice": "Представьтесь, пожалуйста, и начнём."<br>&nbsp;},<br>&nbsp;"post": {<br>&nbsp;&nbsp;"text": "Спасибо за то, что представились.",<br>&nbsp;&nbsp;"notice": "Это необходимо для идентификации."<br>&nbsp;}<br>}</code>
`webchat/welcomeForm` | Welcome form settings. You can set available fields: phone, email, name. By default form contains all this parameters. Visibility (`visible`) and mandatory fill (`required`) are specified for each field.<br>You can set a template for the phone. Use X to determine the position of the digits. For example: set the template "+7 (XXX) XXX-XX-XX" for line "+7 (\_\_\_) \_\_\_\-\_\_\-\_\_". By default, no template is specified. Only digits are allowed.<br>Errors are [highlighted](Configuration-of-appearance-theme#inputtext) | <code>{<br>&nbsp;"phone": {<br>&nbsp;&nbsp;"visible": true,<br>&nbsp;&nbsp;"required": false,<br>&nbsp;&nbsp;"mask": "+7 (XXX) XXX-XX-XX"<br>&nbsp;},<br>&nbsp;"email": {<br>&nbsp;&nbsp;"visible": true,<br>&nbsp;&nbsp;"required": true<br>&nbsp;},<br>&nbsp;"name": {<br>&nbsp;&nbsp;"visible": true,<br>&nbsp;&nbsp;"required": false<br>&nbsp;}<br>}</code>
`webchat/chatEndPoll` | Poll settings | <code>{<br>&nbsp;"text": {<br>&nbsp;&nbsp;"ru": "Специалист ответил на все ваши вопросы, продолжить консультацию?",<br>&nbsp;&nbsp;"en": "Do you have any other questions for us?"<br>&nbsp;},<br>&nbsp;"yes": {<br>&nbsp;&nbsp;"ru": "Да",<br>&nbsp;&nbsp;"en": "Yes"<br>&nbsp;},<br>&nbsp;"no": {<br>&nbsp;&nbsp;"ru": "Нет",<br>&nbsp;&nbsp;"en": "No"<br>&nbsp;}<br>}</code>
`webchat/typing` | Typing text | <code>"печатает..."</code>
`webchat/appMarker` | Application ID, used if case of several channel applications. | none
`webchat/clientId` | Name of the windows property containing client ID of the authorized client. | <code>"clientId"</code>
`webchat/clientData` | Name of the `window` property containing client data of the authorized client | <code>"clientData"</code>
`webchat/signature` | Name of the `window` property containing signature. | <code>"signature"</code>
`webchat/checkURL` | Address of the service checking network connection. | none
`webchat/datastore` | Address of the file storage | none
`webchat/schedule` | Chat availability settings. | <code>{<br>&nbsp;"interval": 1000<br>}</code>
`webchat/schedule/interval` | Update interval (ms). | <code>1000</code>
`webchat/inactivityForm` | Settings of the form shown when the chat is offline. You can add standard fields: phone, email, name. Also, you can change the text above the feedback form and the confirmation message. | <code>{<br>&nbsp;"phone": true,<br>&nbsp;"email": true,<br>&nbsp;"name": true,<br>&nbsp;"text": "Чат будет доступен в ${ day }. c ${ time }",<br>&nbsp;"sent": "Ваше сообщение доставлено в&nbsp;контактный центр. Ожидайте ответа оператора."<br>}</code>
`webchat/activePages` | Array of webpage addresses where the chat is enabled. | <code>[]</code>
`webchat/history` | Settings of the message history loading interface. | <code>{<br>&nbsp;"url": "FIX_ME",<br>&nbsp;"count": 20<br>}</code>
`webchat/cloudStorage` | Settings of the file storage interface. | none
`webchat/webNotification` | Notification settings *(image 3)* | <code>{<br>&nbsp;"title": "",<br>&nbsp;"icon": ""<br>}</code>
`webchat/webNotification/title` | Custom title of notifications. | none
`webchat/webNotification/icon` | Custom notification button in the format base64 (jpg/png). | none
`webchat/disableQuoting` | Disable message quoting (`true`/`false`) | <code>false</code>
`webchat/disableGeoRequest` | Location request setting (`true`/`false`). | <code>false</code>
`webchat/disableWebNotification` | Notification request setting (`true`/`false`). | <code>false</code>
`webchat/chatHeader` | Widget header | <code>{<br>&nbsp;"title": "Добро пожаловать в чат!",<br>&nbsp;"search": "Поиск оператора",<br>&nbsp;"operatorSubTitle": "оператор"<br>}</code>
`webchat/chatHeader/title` | Header title. | <code>"Добро пожаловать в чат!"</code>
`webchat/chatHeader/search` | Title of operator search. | <code>"Поиск оператора"</code>
`webchat/chatHeader/hideSearchText` | Hide seraching indication. | <code>false</code>
`webchat/chatHeader/operatorSubTitle` | Operator title - (operator / agent / etc). | <code>"оператор"</code>
`webchat/chatHeader/showOrganisationUnit` | Show organization unit in chat header | <code>false</code>
`webchat/isContainerHidden` | Start chat button visibility settings. See "Visibility Settings". | <code>false</code>
`webchat/socialLinks` | Configuration of [special link block](Настройка-темы-оформления#sociallinks) | <code>{<br>&nbsp;"visible": false,<br>&nbsp;"text": {<br>&nbsp;&nbsp;"ru": "Спросить в мессенджере",<br>&nbsp;&nbsp;"en": "Ask in the messenger"<br>&nbsp;},<br>&nbsp;"buttons": [<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;"url": "https://vk.com/",<br>&nbsp;&nbsp;&nbsp;"tooltip": "VK",<br>&nbsp;&nbsp;&nbsp;"image": "http://..."<br>&nbsp;&nbsp;}<br>&nbsp;]<br>}</code>
`webchat/socialLinks/visible` | Enable / disable special link block (`true`/`false`) | <code>false</code>
`webchat/socialLinks/text` | Text coming out of special link block as a buffer of localized strings. | <code>{<br>&nbsp;"ru": "Спросить в мессенджере",<br>&nbsp;"en": "Ask in the messenger"<br>}</code>
`webchat/socialLinks/buttons` | Buttons of special link panel. The collection of objects containing three properties: url (link), tooltip (hover tip) and image (the link to image or [data: URL](http://base64.resampled.ru/) or image) | <code>[<br>&nbsp;{<br>&nbsp;&nbsp;"url": "https://vk.com/",<br>&nbsp;&nbsp;"tooltip": "VK",<br>&nbsp;&nbsp;"image": "http://..."<br>&nbsp;}<br>]</code>


![Img. 1. Message after sending contact data](assets/en/WelcomeSend.png)

Img. 1. Message after sending contact data

![Img. 2. Out-of-hours feedback form](assets/en/InactivityForm.png)

Img. 2. Out-of-hours feedback form

![Рис. 3. Browser notification](assets/en/WebNotification.png)

Img. 3. Browser notification
