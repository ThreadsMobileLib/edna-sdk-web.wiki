| **Attribute** | **Description** | **Default value** |
| --- | --- | --- |
| filename | Widget core (Javascript-file) | none |
| webchat/locale | Widget language | &quot;ru&quot; |
| webchat/package, webchat/uid | Settings of Threads API | none |
| webchat/hideWelcome | Hidewelcome block | false |
| webchat/welcome | Welcome block setting. Welcome block consists of lines: pre (invitation introduce yourself, image 1) and post (message after introduction, image 2) | { &quot;pre&quot;: { &quot;text&quot;: &quot; Chat with us!&quot;, &quot;notice&quot;: &quot;&quot; }, &quot;post&quot;: { &quot;text&quot;: &quot; Hello!&quot;, &quot;notice&quot;: &quot; How can we help you today?&quot; } } |
| webchat/chatEndPoll | Poll settings | { &quot;text&quot;: { &quot;ru&quot;: &quot;Специалистответилнавсевашивопросы, продолжитьконсультацию?&quot;, &quot;en&quot;: &quot; Do you have any other questions for us?&quot; }, &quot;yes&quot;: { &quot;ru&quot;: &quot;Да&quot;, &quot;en&quot;: &quot;Yes&quot; }, &quot;no&quot;: { &quot;ru&quot;: &quot;Нет&quot;, &quot;en&quot;: &quot;No&quot; } } |
| webchat/typing | Typing text | &quot;typing...&quot; |
| webchat/appMarker | Application ID, used if case of several channel applications | none |
| webchat/clientId | Name of the windows property containing client ID of the authorized client | &quot;clientId&quot; |
| webchat/clientData | Name of the windows property containing client data of the authorized client | &quot;clientData&quot; |
| webchat/style | Path to the CSS-file contacting additional styles | none |
| webchat/checkURL | Address of the service checking network connection | none |
| webchat/datastore | Address of the file storage | &quot;[https://datastore.threads.im/files](https://datastore.threads.im/files)&quot; |
| webchat/icons | Pictogram settings | { &quot;poll&quot;: { &quot;simple&quot;: &quot;&quot;, &quot;extended&quot;: &quot;&quot; } } |
| webchat/schedule | Chatavailabilitysetting | { &quot;interval&quot;: 1000 } |
| webchat/inactivityForm | Settings of the form shown when the chat is offline. You can add standard fields: phone, email, name. Also, you can change the text above the feedback form and the confirmation message. | { &quot;phone&quot;: true, &quot;email&quot;: true, &quot;name&quot;: true, &quot;text&quot;: &quot;Chat will be online at ${ day }. c ${ time }&quot;, &quot;sent&quot;: &quot;Thanks for your inquiry. We will respond as soon as possible&quot; } |
| webchat/activePages | Array of webpage addresses where the chat is enabled | [] |
| webchat/history | Settings of the message history loading interface | { &quot;url&quot;: &quot;https://datastore.threads.im/history&quot;, &quot;count&quot;: 20 } |
| webchat/cloudStorage | Settings of the file storage interface | none |
| webchat/webNotification | Notification settings | { &quot;title&quot;: &quot;&quot;, &quot;icon&quot;: &quot;&quot; } |
| webchat/webNotification/title | Custom title of notifications | см. webchat/webNotification |
| webchat/webNotification/icon | Custom notification button in the format base64 (jpg/png) | см. webchat/webNotification |
| webchat/disableGeoRequest | Location request setting (true/false) | false |
| webchat/disableWebNotification | Notification request setting (true/false) | false |
| webchat/chatHeader | Widget header | { &quot;title&quot;: &quot;Welcome to the chat!&quot;, &quot;search&quot;: &quot;Looking for operator&quot;, &quot;operatorSubTitle&quot;: &quot;operator&quot; } |
| webchat/chatHeader/title | Header title | see webchat/chatHeader |
| webchat/chatHeader/search | Title of operator search | see webchat/chatHeader |
| webchat/chatHeader/operatorSubTitle | Operator title - (operator / agent / etc) | see webchat/chatHeader |
| webchat/isContainerHidden | Start chat button visibility settings. See &quot;Visibility Settings&quot; | false |
`webchat/socialLinks` | Configuration of [special link block](Настройка-темы-оформления#sociallinks) | <code>{<br>&nbsp;"visible": false,<br>&nbsp;"text": {<br>&nbsp;&nbsp;"ru": "Спросить в мессенджере",<br>&nbsp;&nbsp;"en": "Ask in the messenger"<br>&nbsp;},<br>&nbsp;"buttons": [<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;"url": "https://vk.com/",<br>&nbsp;&nbsp;&nbsp;"tooltip": "VK",<br>&nbsp;&nbsp;&nbsp;"image": "\<skipped\>"<br>&nbsp;&nbsp;}<br>&nbsp;]<br>}</code>
`webchat/socialLinks/visible` | Enable / disable special link block (`true`/`false`) | `false`
`webchat/socialLinks/text` | Text coming out of special link block as a buffer of localized strings. | <code>{<br>&nbsp;"ru": "Спросить в мессенджере",<br>&nbsp;"en": "Ask in the messenger"<br>}</code>
`webchat/socialLinks/buttons` | Buttons of special link panel. The collection of objects containing three properties: `url` (link), `tooltip` (hover tip) and `image` (the link to image or [data: URL](http://base64.resampled.ru/) od image) | <code>[<br>&nbsp;{<br>&nbsp;&nbsp;"url": "https://vk.com/",<br>&nbsp;&nbsp;"tooltip": "VK",<br>&nbsp;&nbsp;"image": "\<skipped\>"<br>&nbsp;}<br>]</code>


![Img. 1. Message after sending contact data](images/eng/WelcomeSend.png)

Img. 1. Message after sending contact data

![Img. 2. Out-of-hours feedback form](images/eng/InactivityForm.png)

Img. 2. Out-of-hours feedback form

![Рис. 3. Browser notification](images/eng/WebNotification.png)

Img. 3. Browser notification