#### Table of contents
* [**Файлы чата**](#user-content-Файлы-чата)
	* [**filename**](#filename)
	* [**style**](#style)
* [**Подключение к сервисам Чат-платформы**](#user-content-Подключение-к-сервисам-Чат-платформы)
	* [**webchat/package, webchat/uid**](#webchatpackage-webchatuid)
	* [**webchat/appMarker**](#webchatappmarker)
	* [**webchat/checkURL**](#webchatcheckurl)
	* [**webchat/datastore**](#webchatdatastore)
	* [**webchat/history**](#webchathistory)
	* [**webchat/unauthorizedHistory**](#webchatunauthorizedhistory)
	* [**webchat/opengraph**](#webchatopengraph)
	* [**webchat/apiUrl**](#webchatapiurl)
* [**Настройки WS**](#user-content-Настройки-ws)
	* [**webchat/websocket**](#webchatwebsocket)
	* [**webchat/connectDelay**](#webchatconnectdelay)
	* [**webchat/wsReconnectType**](#webchatwsreconnecttype)
	* [**webchat/wsMaxRetries**](#webchatwsmaxretries)
	* [**webchat/wsRetryTimeoutMs**](#webchatwsretrytimeoutms)
* [**Настройки доступности Чата**](#user-content-Настройки-доступности-Чата)
	* [**webchat/schedule**](#webchatschedule)
	* [**webchat/schedule/interval**](#webchatscheduleinterval)
	* [**webchat/activePages**](#webchatactivepages)
	* [**webchat/isContainerHidden**](#webchatiscontainerhidden)
* [**Настройки поведения Чата**](#user-content-Настройки-поведения-Чата)
	* [**webchat/allowedTypes**](#webchatallowedtypes)
	* [**webchat/maximizeOnInit**](#webchatmaximizeoninit)
	* [**webchat/disableQuoting**](#webchatdisablequoting)
	* [**webchat/disableFormatSimpleMessages**](#webchatdisableformatsimplemessages)
	* [**webchat/enableInlineMediaPlayers**](#webchatenableinlinemediaplayers)
	* [**webchat/typingInterval**](#webchattypinginterval)
* [**Локализация**](#user-content-Локализация)
	* [**webchat/locale**](#webchatlocale)
	* [**webchat/locales**](#webchatlocales)
* [**Настройки шапки Чата**](#user-content-Настройки-шапки-Чата)
	* [**webchat/hideBadBrowserWarning**](#webchathidebadbrowserwarning)
	* [**webchat/chatHeader**](#webchatchatheader)
	* [**webchat/chatHeader/hideSearchText**](#webchatchatheaderhidesearchtext)
	* [**webchat/chatHeader/showOrganisationUnit**](#webchatchatheadershoworganisationunit)
* [**Настройки приветственной и формы обратной связи**](#user-content-Настройки-приветственной-и-формы-обратной-связи)
	* [**webchat/hideWelcome**](#webchathidewelcome)
	* [**webchat/welcomeForm**](#webchatwelcomeform)
	* [**webchat/inactivityForm**](#webchatinactivityform)
* [**Данные клиента**](#user-content-Данные-клиента)
	* [**webchat/clientId**](#webchatclientid)
	* [**webchat/clientData**](#webchatclientdata)
	* [**webchat/extendedAuth**](#webchatextendedauth)
	* [**webchat/signature**](#webchatsignature)
* [**Настройки определения местоположения клиента**](#user-content-Настройки-определения-местоположения-клиента)
	* [**webchat/enableGeoRequest**](#webchatenablegeorequest)
	* [**webchat/enableIpRequest**](#webchatenableiprequest)
* [**Настройки Web-нотификаций и Push-нотификаций**](#user-content-Настройки-web-нотификаций-и-push-нотификаций)
	* [**webchat/webNotification**](#webchatwebnotification)
	* [**webchat/webNotification/title**](#webchatwebnotificationtitle)
	* [**webchat/webNotification/icon**](#webchatwebnotificationicon)
	* [**webchat/disableWebNotification**](#webchatdisablewebnotification)
	* [**webchat/pushNotification**](#webchatpushnotification)
* [**Настройки блока социальных ссылок**](#user-content-Настройки-блока-социальных-ссылок)
	* [**webchat/socialLinks**](#webchatsociallinks)
	* [**webchat/socialLinks/visible**](#webchatsociallinksvisible)
	* [**webchat/socialLinks/buttons**](#webchatsociallinksbuttons)

| Attribute | Description | Default value |
| --------- | ----------- | ------------- |


### **Файлы чата**

#### **filename**

Widget core (Javascript-file)

*По умолчанию:*
```
"../../threadswidget-3.52.0.min.js"
```

---

#### **style**

Path to the CSS-file with widget styles

*По умолчанию:*
```
"../../threadswidget-3.52.0.min.css"
```

---


### **Подключение к сервисам Чат-платформы**

#### **webchat/package, webchat/uid**

Settings of edna API

*По умолчанию:*
```
none
```

---

#### **webchat/appMarker**

Application ID, used if case of several channel applications.

*По умолчанию:*
```
none
```

---

#### **webchat/checkURL**

Address of the service checking network connection.

*По умолчанию:*
```
none
```

---

#### **webchat/datastore**

Address of the file storage

*По умолчанию:*
```
none
```

---

#### **webchat/history**

Settings of the message history loading interface.

*По умолчанию:*
```
{
    "url": "FIX_ME",
    "count": 20
}
```

---

#### **webchat/unauthorizedHistory**

Setting for history of messages for unauthorized zone. согласно [официальной документации](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)

*По умолчанию:*
```
{
    "url": "URL_TO_DATASTORE",
    "count": 20,
    "enable": false,
    "cookie": {
        "Max-Age": 3600
    }
}
```

---

#### **webchat/opengraph**

Setting for OpenGraph protocol, that get preview of inline links in message text

*По умолчанию:*
```
<URL_TO_DATASTORE>/opengraph?href=
```

---

#### **webchat/apiUrl**

Address for API requests

*По умолчанию:*
```
<URL_TO_DATASTORE>
```

---


### **Настройки WS**

#### **webchat/websocket**

Websocket server address

*По умолчанию:*
```
none
```

---

#### **webchat/connectDelay**

The time from the initialization of the widget to the establishment of the WebSocket connection (ms).

*По умолчанию:*
```
0
```

---

#### **webchat/wsReconnectType**

A way to reconnect WebSocket in case of loss of connection. 0 - (default) reconnect automatically. 1 - reconnect when a user sends a message

*По умолчанию:*
```
0
```

---

#### **webchat/wsMaxRetries**

Try to reconnect WebSocket this many times

*По умолчанию:*
```
30
```

---

#### **webchat/wsRetryTimeoutMs**

WebSocket reconnect timeout in ms

*По умолчанию:*
```
none
```

---


### **Настройки доступности Чата**

#### **webchat/schedule**

Chat availability settings.

*По умолчанию:*
```
{
    "interval": 1000
}
```

---

#### **webchat/schedule/interval**

Update interval (ms).

*По умолчанию:*
```
1000
```

---

#### **webchat/activePages**

Array of webpage addresses where the chat is enabled.

*По умолчанию:*
```
[]
```

---

#### **webchat/isContainerHidden**

Start chat button visibility settings. See "Visibility Settings".

*По умолчанию:*
```
false
```

---


### **Настройки поведения Чата**

#### **webchat/allowedTypes**

Array of allowed file types

*По умолчанию:*
```
none
```

---

#### **webchat/maximizeOnInit**

Maximize chat when the page opens.

*По умолчанию:*
```
false
```

---

#### **webchat/disableQuoting**

Disable message quoting (`true`/`false`)

*По умолчанию:*
```
false
```

---

#### **webchat/disableFormatSimpleMessages**

Disable markdown parsing and formatting for messages (exclude bot markdown messages) (`true`/`false`).

*По умолчанию:*
```
false
```

---

#### **webchat/enableInlineMediaPlayers**

Enable inline player for messages with media attcahment (`true`/`false`).

*По умолчанию:*
```
true
```

---

#### **webchat/typingInterval**

Send info of client typing to operator at most than value (ms)

*По умолчанию:*
```
3000
```

---


### **Локализация**

#### **webchat/locale**

Widget language. Available values: `ru`, `en`, `id`, `az`

*По умолчанию:*
```
"ru"
```

---

#### **webchat/locales**

Widget language. Available values: "ru", "en"

*По умолчанию:*
```
locales": {}
```

---


### **Настройки шапки Чата**

#### **webchat/hideBadBrowserWarning**

Hides the [warning](Configuration-of-appearance-theme#badbrowser) about unsupported browser

*По умолчанию:*
```
false
```

---

#### **webchat/chatHeader**

Widget [header](Configuration-of-appearance-theme#chatheader)

*По умолчанию:*
```
{
    "showOrganisationUnit": false,
    "hideSearchText": false
}
```

---

#### **webchat/chatHeader/hideSearchText**

Hide seraching indication.

*По умолчанию:*
```
false
```

---

#### **webchat/chatHeader/showOrganisationUnit**

Show organization unit in chat header

*По умолчанию:*
```
false
```

---


### **Настройки приветственной и формы обратной связи**

#### **webchat/hideWelcome**

Hide welcome block

*По умолчанию:*
```
false
```

---

#### **webchat/welcomeForm**

Welcome [form](Configuration-of-appearance-theme#chatwelcome) settings. You can set available fields: phone, email, name. By default form contains all this parameters. Visibility (`visible`) and mandatory fill (`required`) are specified for each field.<br>You can set a template for the phone:<br>- use `X` to determine the position of the digits;<br>- use `Y` for non-required positions (only for position at the end of the mask).<br>For example:<br>set the template "+7 (XXX) XXX-XX-XX" for line "+7 (\_\_\_) \_\_\_\-\_\_\-\_\_";<br>set the template "8 (XX) XXX-XX-YY" for line "8 (\_\_) \_\_\_\-\_\_\-\_\_" where 2 last positions not required.<br>If template is not specified, by default only digits are allowed, with length limit 15 digits.<br>Errors are [highlighted](Configuration-of-appearance-theme#inputtext)

*По умолчанию:*
```
{
    "pre": {
        "text": true,
        "notice": true
    },
    "phone": {
        "visible": true,
        "required": false,
        "mask": "+7 (XXX) XXX-XX-XX"
    },
    "email": {
        "visible": true,
        "required": true
    },
    "name": {
        "visible": true,
        "required": false
    }
}
```

---

#### **webchat/inactivityForm**

Settings of the form shown when the chat is offline. You can add standard fields: phone, email, name. Also, you can change the text above the feedback form and the confirmation message.

*По умолчанию:*
```
{
    "phone": true,
    "email": true,
    "name": true
}
```

---


### **Данные клиента**

#### **webchat/clientId**

Name of the windows property containing client ID of the authorized client.

*По умолчанию:*
```
"clientId"
```

---

#### **webchat/clientData**

Name of the `window` property containing client data of the authorized client

*По умолчанию:*
```
"clientData"
```

---

#### **webchat/extendedAuth**

Extended authorization params. Description in [Widget installation](Widget-installation#Extended-authorization)

*По умолчанию:*
```
{}
```

---

#### **webchat/signature**

Name of the `window` property containing signature.

*По умолчанию:*
```
"signature"
```

---


### **Настройки определения местоположения клиента**

#### **webchat/enableGeoRequest**

Location request setting (`true`/`false`).

*По умолчанию:*
```
false
```

---

#### **webchat/enableIpRequest**

Ip request setting (`true`/`false`).

*По умолчанию:*
```
true
```

---


### **Настройки Web-нотификаций и Push-нотификаций**

#### **webchat/webNotification**

Notification settings *(image 3)*

*По умолчанию:*
```
{
    "title": "",
    "icon": ""
}
```

---

#### **webchat/webNotification/title**

Custom title of notifications.

*По умолчанию:*
```
none
```

---

#### **webchat/webNotification/icon**

Custom notification button in the format base64 (jpg/png).

*По умолчанию:*
```
none
```

---

#### **webchat/disableWebNotification**

Notification request setting (`true`/`false`).

*По умолчанию:*
```
false
```

---

#### **webchat/pushNotification**

Push notifications configuration. For enable it set `enable: true`, and fill `firebaseConfig` with data from your [Firebase](https://console.firebase.google.com/u/0/) project

*По умолчанию:*
```
{
    "enable": "false",
    "firebaseConfig": {}
}
```

---


### **Настройки блока социальных ссылок**

#### **webchat/socialLinks**

Configuration of [special link block](Настройка-темы-оформления#sociallinks)

*По умолчанию:*
```
{
    "visible": false,
    "buttons": [
        {
            "url": "https://vk.com/",
            "tooltip": "VK",
            "image": "http://..."
        }
    ]
}
```

---

#### **webchat/socialLinks/visible**

Enable / disable special link block (`true`/`false`)

*По умолчанию:*
```
false
```

---

#### **webchat/socialLinks/buttons**

Buttons of special link panel. The collection of objects containing three properties: url (link), tooltip (hover tip) and image (the link to image or [data: URL](http://base64.resampled.ru/) or image)

*По умолчанию:*
```
[
    {
        "url": "https://vk.com/",
        "tooltip": "VK",
        "image": "http://..."
    }
]
```

---



![Img. 1. Message after sending contact data](assets/en/WelcomeSend.png)

Img. 1. Message after sending contact data

![Img. 2. Out-of-hours feedback form](assets/en/InactivityForm.png)

Img. 2. Out-of-hours feedback form

![Рис. 3. Browser notification](assets/en/WebNotification.png)

Img. 3. Browser notification
