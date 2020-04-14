<!--mdMenu:ru-->

Атрибут | Описание | По умолчанию
--- | --- | ---
`filename` | Ядро виджета Чата (Javascript-файл) | <code>"../../threadswidget-3.20.0.min.js"</code>
`style` | Путь к файлу с CSS-стилями Чата | <code>"../../threadswidget-3.20.0.min.css"</code>
`webchat/locale` | Локаль виджета. Доступные варианты: `ru`, `en`, `id`, `az` | <code>"ru"</code>
`webchat/locales` | Перепоределение [локализационных текстов](Настройка-языковой-локализации) | <code>locales": {}</code>
`webchat/connectDelay` | Время от момента инициализации Чата до установки WebSocket-соединения (мс). | <code>0</code>
`webchat/wsReconnectType` | Способ переподключения WebSocket при потере подключения. 0 - (по умолчанию) переподключаться автоматически. 1 - переподключаться при отправке сообщения пользователем | <code>0</code>
`webchat/wsMaxRetries` | Количество попыток переподключения WebSocket | <code>30</code>
`webchat/wsRetryTimeoutMs` | Начальное время между попытками переподключения WebSocket (мс). Каждая новая попытка увеличивает предыдущее время вдвое | отсутствует
`webchat/allowedTypes` | Массив расширений файлов, разрешенных к загрузке | отсутствует
`webchat/package, webchat/uid` | Настройки интеграции с Threads API | отсутствует
`webchat/hideWelcome` | Настройка, позволяющая отключить показ [блока приветствия](Настройка-темы-оформления#chatwelcome) | <code>false</code>
`webchat/maximizeOnInit` | Настройка, позволяющая автоматически разворачивать окно Чата при первой инициализации приложения. Следующие запуски Чата будут игнорировать эту настройку (будет использоваться последнее известное состояние). Данная опция работает только при использовании [стандартной стартовой кнопки](Настройка-темы-оформления#chatbutton), для этого параметр `isContainerHidden` (см. ниже) должен иметь значение `false` | <code>false</code>
`webchat/disableInputOnQuickReplies` | Установка этой настройки в значение `true` блокирует отправку сообщений при получении сообщения с быстрыми ответами | <code>false</code>
`webchat/welcomeForm` | Настройки [контактной](Настройка-темы-оформления#chatwelcome) формы в блоке приветствия. Видимость блока приветствия (предложения представиться) настраиватеся с помощью параметров `pre.text` и `pre.notice`.<br>Для формы доступно использование любого набора полей из имеющихся: телефон, email, имя клиента. При отсутствии настройки форма содержит полный набор этих параметров. Для каждого поля задается отображение (`visible`) и обязательность заполнения (`required`).<br>Для телефона можно задать маску. Для определения позиции цифр используется латинский символ X. Например: строка "+7 (XXX) XXX-XX-XX" задает маску "+7 (\_\_\_) \_\_\_\-\_\_\-\_\_". По умолчанию маска не задана, для номера телефона допускается ввод только цифр.<br>Ошибки заполнения полей [подсвечиваются](Настройка-темы-оформления#inputtext) | <code>{<br>&nbsp;"pre": {<br>&nbsp;&nbsp;"text": true,<br>&nbsp;&nbsp;"notice": true<br>&nbsp;},<br>&nbsp;"phone": {<br>&nbsp;&nbsp;"visible": true,<br>&nbsp;&nbsp;"required": false,<br>&nbsp;&nbsp;"mask": "+7 (XXX) XXX-XX-XX"<br>&nbsp;},<br>&nbsp;"email": {<br>&nbsp;&nbsp;"visible": true,<br>&nbsp;&nbsp;"required": true<br>&nbsp;},<br>&nbsp;"name": {<br>&nbsp;&nbsp;"visible": true,<br>&nbsp;&nbsp;"required": false<br>&nbsp;}<br>}</code>
`webchat/appMarker` | Идентификатор приложения, используется для работы с несколькими приложениями в рамках одного канала. | отсутствует
`webchat/clientId` | Имя свойства объекта `window` в котором ожидается идентификатор авторизованного пользователя | <code>"clientId"</code>
`webchat/clientData` | Имя свойства объекта `window` в котором ожидается дополнительная информация о клиенте | <code>"clientData"</code>
`webchat/signature` | Имя свойства объекта `window` в котором ожидается цифровая подпись идентификатора авторизованного пользователя | <code>"signature"</code>
`webchat/checkURL` | Адрес сервиса проверки доступности сети и push-платформы. | отсутствует
`webchat/datastore` | Адрес файлового хранилища | отсутствует
`webchat/schedule` | Настройки доступности Чата. | <code>{<br>&nbsp;"interval": 1000<br>}</code>
`webchat/schedule/interval` | Частота (в миллисекундах) с которой в интерфейсе происходит отображение изменений настройки "Режим работы чата" (настройка выполняется в АРМ Администратора). Отображение изменений будет происходить не чаще одного раза в указанный период, даже если в течение этого периода изменение настройки "Режим работы чата" произойдет много раз - все промежуточные события будут проигнорированы. | <code>1000</code>
`webchat/inactivityForm` | Настройки формы, отображаемой в режиме недоступности Чата *(рис. 2)*. Имеется возможность создать свой набор полей из имеющихся (телефон, электропочта, имя клиента). Также, в этой секции можно изменить текст выводимый над формой и после отправки формы. | <code>{<br>&nbsp;"phone": true,<br>&nbsp;"email": true,<br>&nbsp;"name": true<br>}</code>
`webchat/activePages` | Массив адресов страниц, на которых разрешен виджет Чата | <code>[]</code>
`webchat/history` | Настройки интерфейса подгрузки истории сообщений. | <code>{<br>&nbsp;"url": "FIX_ME",<br>&nbsp;"count": 20<br>}</code>
`webchat/cloudStorage` | Настройки интерфейса работы с файловым хранилищем. | отсутствует
`webchat/webNotification` | Настройки нотификаций *(рис. 3)* | <code>{<br>&nbsp;"title": "",<br>&nbsp;"icon": ""<br>}</code>
`webchat/webNotification/title` | Заголовок нотификаций | отсутствует
`webchat/webNotification/icon` | Иконка нотификации в формате base64 (jpg/png). | отсутствует
`webchat/disableQuoting` | Настройка запрещающая цитирование сообщений (`true`/`false`) | <code>false</code>
`webchat/enableGeoRequest` | Настройка включения запрос местоположения (`true`/`false`). | <code>false</code>
`webchat/disableWebNotification` | Настройка для отправки нотификаций (`true`/`false`). | <code>false</code>
`webchat/chatHeader` | Настройка [шапки Чата](Настройка-темы-оформления#chatheader) | <code>{<br>&nbsp;"showOrganisationUnit": false,<br>&nbsp;"hideSearchText": false<br>}</code>
`webchat/chatHeader/hideSearchText` | Настройка, отключающая отображение текста в шапке Чата, выводимого при поиске оператора. | <code>false</code>
`webchat/chatHeader/showOrganisationUnit` | Настройка, включающая отображение подразделения подключившегося оператора в шапке Чата | <code>false</code>
`webchat/isContainerHidden` | Управление видимостью стартовой кнопки чата. Подробности по управлению видимостью главного окна чата см. раздел “Управление видимостью виджета” | <code>false</code>
`webchat/socialLinks` | Настройка [блока социальных ссылок](Настройка-темы-оформления#sociallinks) | <code>{<br>&nbsp;"visible": false,<br>&nbsp;"buttons": [<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;"url": "https://vk.com/",<br>&nbsp;&nbsp;&nbsp;"tooltip": "VK",<br>&nbsp;&nbsp;&nbsp;"image": "http://..."<br>&nbsp;&nbsp;}<br>&nbsp;]<br>}</code>
`webchat/socialLinks/visible` | Включение / отключение блока социальных ссылок (`true`/`false`) | <code>false</code>
`webchat/socialLinks/buttons` | Кнопки панели социальных ссылок. Коллекция объектов, каждый из которых содержит три свойства: `url` (ссылка), `tooltip` (подсказка при наведении) и `image` (ссылка на изображение или [data: URL](http://base64.resampled.ru/) изображения) | <code>[<br>&nbsp;{<br>&nbsp;&nbsp;"url": "https://vk.com/",<br>&nbsp;&nbsp;"tooltip": "VK",<br>&nbsp;&nbsp;"image": "http://..."<br>&nbsp;}<br>]</code>
`webchat/unauthorizedHistory` | Настройка подгрузки истории сообщений, для неавторизованной зоны. url - адрес сервера для получения истори.<br>count - количество подгружаемых сообщений за одно обращение к серверу<br>enable: true/false включение/отключение режима хранения истории.<br>cookie: объект настройки хранения идентификатора клиента, для получения истории сообщений. Ключ по умолчанию Max-Age - время хранения. Так же доступны другие параметры хранения, согласно [официальной документации](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) | <code>{<br>&nbsp;"url": "URL_TO_DATASTORE",<br>&nbsp;"count": 20,<br>&nbsp;"enable": false,<br>&nbsp;"cookie": {<br>&nbsp;&nbsp;"Max-Age": 3600<br>&nbsp;}<br>}</code>
`webchat/opengraph` | Настройка протокола OpenGraph, для получения превью при вставке ссылок в тексте сообщения | <code><URL_TO_DATASTORE>/opengraph?href=</code>



![Рис. 1. Сообщение после отправки формы ввода контактных данных](assets/ru/WelcomeSend.png)

Рис. 1. Сообщение после отправки формы ввода контактных данных

![Рис. 2. Форма, отображаемая в режиме недоступности Чата](assets/ru/InactivityForm.png)

Рис. 2. Форма, отображаемая в режиме недоступности Чата

![Рис. 3. Браузерная нотификация](assets/ru/WebNotification.png)

Рис. 3. Браузерная нотификация
