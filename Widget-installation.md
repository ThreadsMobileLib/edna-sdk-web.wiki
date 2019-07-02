### Widget code

Add the following code before the closing tag `</body>` to enable chat widget on the webpage:

```html
<!-- BEGIN THREADS {literal} -->
<script type="text/javascript">!function(e){"use strict";var t=window,n=document;function a(e,n){var a=setInterval(function(){t.ThreadsWidget&&!t.ThreadsWidget.isDummy&&(clearInterval(a),t.ThreadsWidget[e]&&t.ThreadsWidget[e](n))},100)}t.ThreadsWidget={isDummy:!0,showChat:function(){a("showChat")},hideChat:function(){a("hideChat")},onHideChat:function(e){a("onHideChat",e)},onScenarios:function(e){a("onScenarios",e)}};var i,s=e,r=(i=new XMLHttpRequest,function(e,t,n,a){i.onreadystatechange=function(){if(4===i.readyState)if(200===this.status)n(i.response);else{if("function"!=typeof a)throw new Error(i.response);a(i)}},i.open(e,t),i.send()});function o(){r("GET",s+"?rnd="+Math.random(),function(e){var t=JSON.parse(e);t.webchat&&(t.webchat.filename=t.filename),sessionStorage.setItem("__threadsWidget",JSON.stringify(t.webchat));var a=n.createElement("script");a.type="text/javascript",a.async=!0,a.src=t.filename;var i=n.getElementsByTagName("script")[0];i?i.parentNode.insertBefore(a,i):n.body.appendChild(a)})}"complete"===n.readyState?o():t.attachEvent?t.attachEvent("onload",o):t.addEventListener("load",o,!1)}("settings.json");</script>
<!-- {/literal} END THREADS -->
```

### Settings file

Copy file `settings.json` to the chat directory. 

**IMPORTANT!**
The path to the settings file `settings.json` is set at the end of the initialization script:

```js
... ("settings.json")
```  

Use the absolute path from the root of your website. Example:

```js
("/your/path/to/settings.json")
```  

### Widget configuration

Chat settings are set in the provided file `settings.json`. The file contains file storage connection data, appearance theme settings, connection settings and API keys.

#### Connection to external Threads API and the datastore

The settings are unique for each connection. In the examples Threads SDK they are set as `"FIX_ME"` and should be edited before the launch. The parameters:
       
* `webchat/package = <application_package>`
* `webchat/uid = <application_uid>`
* `webchat/pushserver = <push server URL>`
* `webchat/websocket = <push server websocket URL>`
* `webchat/datastore = <datastore URL>`
* `webchat/history/url = <datastore history URL>`

You will get the values of these parameters from the deployment manager. 

**Note** In case of on-premise deployment of Threads parameters  `webchat/datastore` and `webchat/history/url` depend on the address of the installed Threads Datastore.

#### Authorized and unauthorized zones

The chat widget can be in one of the modes:

1. **Guest mode**. The user session exists within the current browser tab. The chat history is linked to the tab, remains same at page refresh but is cleared when the tab is closed.
2. **Authorized mode**. The mode can be activated for the authorized website user by passing the unique user identifier to the chat to create a link "Threads client" - "website user". The session of authorized user is not linked to the browser tab - the user will see the chat history on any tab with the opened webchat. Set the parameter `clientId` in the `settings.json` file in the global Javascript-object [window](https://developer.mozilla.org/ru/docs/Web/API/Window) to pass the unique identifier of authorized user. Do this before the chat initialization. The string in the `settings.json` can be as follows:

```json
"clientId": "clientId",
```

So if you decided to place the unique user identifier in the property of the object `window`, which you decided to name `clientId` (as in the example above), insert the following string before the initialization code.

```js
window.clientId = "user identifier";
```

You can pass additional client data in the same way (in JSON format). To do so set the parameter `clientData` in the global Javascript-object `window`. The string can be as follows:

```json
"clientData": "clientData",
```

If you set the property `clientData` as in the example above, insert the following string before the initialization code

```js
window.clientData = <JSON data>;
```

clientData - json string, where you can pass additional custom user data. The parameters which will be displayed as client general information: name, phone, email. Example:
```
{
  "name": "Name Surname",
  "phone": "+7-999-999-99-99",
  "email": "e@mail.com",
  "customField":"customValue"
}
```

**NOTE**: Examples in the SDK contain all necessary settings.

### Chat launch

When the settings are saved, open the webpage with the chat in your browser. You will see the chat button in the right bottom corner. Upon clicking it the start chat window is displayed (img. 1).

![Img. 1. Start chat window](images/eng/welcome.png)

Img. 1. Start chat window
