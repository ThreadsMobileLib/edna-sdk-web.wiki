Атрибут | Описание | По умолчанию
--- | --- | ---
`filename` | Ядро виджета Чата (Javascript-файл) | отсутствует
`webchat/locale` | Локаль виджета | `"ru"`
`webchat/package`, `webchat/uid` | Настройки интеграции с Threads API | отсутствует
`webchat/hideWelcome` | Настройка, позволяющая отключить показ [блока приветствия](Настройка-темы-оформления#chatwelcome) | `false`
`webchat/welcome` | Настройки блока приветствия. Блок приветствия состоит из двух частей - из [предложения представиться](Настройка-темы-оформления#chatwelcome) и сообщения после отправки формы контактных данных *(рис. 1)* | <code>{<br>&nbsp;"pre": {<br>&nbsp;&nbsp;"text": "Появились вопросы к нам? Давайте обсудим здесь.",<br>&nbsp;&nbsp;"notice": "Представьтесь, пожалуйста, и начнём."<br>&nbsp;},<br>&nbsp;"post": {<br>&nbsp;&nbsp;"text": "Спасибо за то, что представились.",<br>&nbsp;&nbsp;"notice": "Это необходимо для идентификации."<br>&nbsp;}<br>}</code>
`webchat/welcomeForm` | Настройки контактной формы в блоке приветствия. Имеется возможность создать свой набор полей из имеющихся (телефон, электропочта, имя клиента). При отсутствии этой настройки форма будет содержать полный набор доступных полей. | <code>{<br>&nbsp;"phone": true,<br>&nbsp;"email": true,<br>&nbsp;"name": true<br>}</code>
`webchat/chatEndPoll` | Настройки запроса на завершение треда | <code>{<br>&nbsp;"text": {<br>&nbsp;&nbsp;"ru": "Специалист ответил на все ваши вопросы, продолжить консультацию?",<br>&nbsp;&nbsp;"en": "Do you have any other questions for us?"<br>&nbsp;},<br>&nbsp;"yes": {<br>&nbsp;&nbsp;"ru": "Да",<br>&nbsp;&nbsp;"en": "Yes"<br>&nbsp;},<br>&nbsp;"no": {<br>&nbsp;&nbsp;"ru": "Нет",<br>&nbsp;&nbsp;"en": "No"<br>&nbsp;}<br>}</code>
`webchat/typing` | Текст уведомления о том, что собеседник набирает текст | `"печатает..."`
`webchat/appMarker` | Идентификатор приложения, используется для работы с несколькими приложениями в рамках одного канала. | отсутствует
`webchat/clientId` | Имя свойства объекта `window` в котором ожидается идентификатор авторизованного пользователя | `"clientId"`
`webchat/clientData` | Имя свойства объекта `window` в котором ожидается дополнительная информация о клиенте | `"clientData"`
`webchat/signature` | Имя свойства объекта `window` в котором ожидается цифровая подпись идентификатора авторизованного пользователя | `"signature"`
`webchat/checkURL` | Адрес сервиса проверки доступности сети и push-платформы. | отсутствует
`webchat/datastore` | Адрес файлового хранилища | отсутствует
`webchat/schedule` | Настройки доступности Чата. | ```{ "interval": 1000 }```
`webchat/schedule/interval` | Частота (в миллисекундах) с которой в интерфейсе происходит отображение изменений настройки "Режим работы чата" (настройка выполняется в АРМ Администратора). Отображение изменений будет происходить не чаще одного раза в указанный период, даже если в течение этого периода изменение настройки "Режим работы чата" произойдет много раз - все промежуточные события будут проигнорированы. | `1000`
`webchat/inactivityForm` | Настройки формы, отображаемой в режиме недоступности Чата *(рис. 2)*. Имеется возможность создать свой набор полей из имеющихся (телефон, электропочта, имя клиента). Также, в этой секции можно изменить текст выводимый над формой и после отправки формы. | <code>{<br>&nbsp;"phone": true,<br>&nbsp;"email": true,<br>&nbsp;"name": true,<br>&nbsp;"text": "Чат будет доступен в ${ day }. c ${ time }",<br>&nbsp;"sent": "Ваше сообщение доставлено в&nbsp;контактный центр. Ожидайте ответа оператора."<br>}</code>
`webchat/activePages` | Массив адресов страниц, на которых разрешен виджет Чата | ```[]```
`webchat/history` | Настройки интерфейса подгрузки истории сообщений. | ```{ "url": "FIX_ME", "count": 20 }```
`webchat/cloudStorage` | Настройки интерфейса работы с файловым хранилищем. | отсутствует
`webchat/webNotification` | Настройки нотификаций *(рис. 3)* | ```{ "title": "", "icon": "" }```
`webchat/webNotification/title` | Кастомный заголовок нотификаций | см. `webchat/webNotification`
`webchat/webNotification/icon` | Кастомная иконка нотификации в формате base64 (jpg/png) | см. `webchat/webNotification`
`webchat/disableQuoting` | Настройка запрещающая цитирование сообщений (`true`/`false`) | `false`
`webchat/disableGeoRequest` | Настройка отключающая запрос местоположения (`true`/`false`) | `false`
`webchat/disableWebNotification` | Настройка для отправки нотификаций (`true`/`false`) | `false`
`webchat/chatHeader` | Настройка [шапки Чата](Настройка-темы-оформления#chatheader) | <code>{<br>&nbsp;"title": "Добро пожаловать в чат!",<br>&nbsp;"search": "Поиск оператора",<br>&nbsp;"operatorSubTitle": "оператор"<br>}</code>
`webchat/chatHeader/title` | Текст приветствия в шапке Чата, выводящийся до подключения оператора к диалогу | `"Добро пожаловать в чат!"`
`webchat/chatHeader/search` | Текст, выводимый в шапке Чата при поиске доступного оператора | `"Поиск оператора"`
`webchat/chatHeader/hideSearchText` | Настройка, отключающая отображение текста в шапке Чата, выводимого при поиске оператора  | false
`webchat/chatHeader/operatorSubTitle` | Текст-подзаголовок, выводящийся в шапке Чата под именем подключившегося оператора. | `"оператор"`
`webchat/chatHeader/showOrganisationUnit` | Настройка, включающая отображение подразделения подключившегося оператора в шапке Чата | `false`
`webchat/isContainerHidden` | Управление видимостью стартовой кнопки чата. Подробности по управлению видимостью главного окна чата см. раздел “Управление видимостью виджета” | `false`
`webchat/socialLinks` | Настройка [блока социальных ссылок](Настройка-темы-оформления#sociallinks) | <code>{<br>&nbsp;"visible": false,<br>&nbsp;"text": {<br>&nbsp;&nbsp;"ru": "Спросить в мессенджере",<br>&nbsp;&nbsp;"en": "Ask in the messenger"<br>&nbsp;},<br>&nbsp;"buttons": [<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;"url": "https://vk.com/",<br>&nbsp;&nbsp;&nbsp;"tooltip": "VK",<br>&nbsp;&nbsp;&nbsp;"image": "\<skipped\>"<br>&nbsp;&nbsp;}<br>&nbsp;]<br>}</code>
`webchat/socialLinks/visible` | Включение / отключение блока социальных ссылок (`true`/`false`) | `false`
`webchat/socialLinks/text` | Текст, выводящийся на панели социальных ссылок. Представляет собой массив локализованных строк. | <code>{<br>&nbsp;"ru": "Спросить в мессенджере",<br>&nbsp;"en": "Ask in the messenger"<br>}</code>
`webchat/socialLinks/buttons` | Кнопки панели социальных ссылок. Коллекция объектов, каждый из которых содержит три свойства: `url` (ссылка), `tooltip` (подсказка при наведении) и `image` (ссылка на изображение или [data: URL](http://base64.resampled.ru/) изображения) | <code>[<br>&nbsp;{<br>&nbsp;&nbsp;"url": "https://vk.com/",<br>&nbsp;&nbsp;"tooltip": "VK",<br>&nbsp;&nbsp;"image": "\<skipped\>"<br>&nbsp;}<br>]</code>


![Рис. 1. Сообщение после отправки формы ввода контактных данных](assets/WelcomeSend.png)

Рис. 1. Сообщение после отправки формы ввода контактных данных

![Рис. 2. Форма, отображаемая в режиме недоступности Чата](assets/InactivityForm.png)

Рис. 2. Форма, отображаемая в режиме недоступности Чата

![Рис. 3. Браузерная нотификация](assets/WebNotification.png)

Рис. 3. Браузерная нотификация
