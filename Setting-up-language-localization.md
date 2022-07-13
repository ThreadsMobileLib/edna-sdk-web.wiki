#### Table of contents
* [Configuration file parameters responsible for localization](#configuration-file-parameters-responsible-for-localization)
* [Localization application logic](#localization-application-logic)
* [Structure of the `locales` section of the settings.json configuration file](#structure-of-the-locales-section-of-the-settingsjson-configuration-file)
* [Description of localization keys](#description-of-localization-keys)
	* [Error texts](#error-texts)
	* [Warning about incomplete browser support](#warning-about-incomplete-browser-support)
	* [Widget dialog area](#widget-dialog-area)
	* [Welcome form and feedback form](#welcome-form-and-feedback-form)
	* [Chat header](#chat-header)
	* [Surveys and requests to clients](#surveys-and-requests-to-clients)
	* [Message input field](#message-input-field)
	* [Client notifications](#client-notifications)
	* [Emoji window localization](#emoji-window-localization)
* [Example of redefining some locales](#example-of-redefining-some-locales)
* [Default structure and values](#default-structure-and-values)

## Widget Language Localization

You can customize your labels and text to match the widget to your website localization. 
The package includes localization for all widget labels in the following languages: Russian (ru), English (en), Indonesian (id), Azerbaijani (az). They are included in the widget code. You can add any number of additional locales or override the settings of the existing ones. 
You manage localizations in the `settings.json` file.
For configuration, specify the label key, the language code, and the value for this language in the `settings.json` file in the `locales` branch. In [this example](../tree/master/examples/Locale), you can see a setting option where some labels have been changed.

### Configuration file parameters responsible for localization

You manage the localization settings in the `settings.json` file.

| Parameter| Data Type    | Default      | Description                                                                                                           |
| -------- | ------------ | ------------ | --------------------------------------------------------------------------------------------------------------------- |
| locale   | string       | "en"         | Preferred locale – a language code in the ISO 639-1 format                                                            |
| locales  | JSON object  | {}           | Object with keys to define locales. Only the keys and language codes whose values you want to override are specified. |

### Localization application logic 

When setting up localization in `settings.json`, you can specify a preferred locale. 
To change the widget locale on the fly, use the [`setLocale`](<methods-and-properties-od-api#`SDK-API-ThreadsWidget.setLocale(locale)`>) method.

The label locale in the widget is defined using the following logic:

1. Current locale: the link specified during widget initialization or specified by the locale change method. If the current one is not set, then:
2. Preferred: the one selected in  `settings.json`. If the preferred locale is not set, then:
3. Default: the `en` locale.

Priority of label display:

1. Redefined (overridden) in the `setting.json`. If they are not set, then:
2. [Default](#user-content-Default-structure-and-values)

### Structure of the `locales` section of the settings.json configuration file

```json
{
  "section": {
    "subsection": {
      "element1": {
        "language1": "value for language 1",
        "language2": "value for language 2"
      }
    }
  }
}
```

### Description of localization keys

The final value of the key is an object that contains `language code`: `values for language` in the properties of the pair (see the [structure](#user-content-Default-structure-and-values))

#### Error texts

| |Key|Description|
|----|----|--------|
|1|`errors.file.restricted.type`|Текст ошибки прикрепления файла

#### Warning about incomplete browser support

| |Key|Description|
|----|----|--------|
|1|`BadBrowser.headerPartial`|Шапка чата. Предупреждение о неполной поддержке браузера

#### Widget dialog area

| |Key|Description|
|----|----|--------|
|1|`common.time.today`|Плавающая метка даты - сегодня
|2|`common.time.yesterday`|Плавающая метка даты - вчера
|3|`common.typing`|Идентификатор набора текста оператором 
|4|`RateIndicator.of`|Предлог, используется в сообщении с результатами пройденного опроса CSI - проставленная оценка **из** максимально возможной. Пример: `"ChatMessage": { "of": "из" }`, при оценке 4 в 5-балльном опросе будет указано "4 **из** 5"
|5|`ChatMessage.yourself`|Местоимение "Вы" в заголовке сообщения. Указывает клиенту, что отправитель сообщения - он.
|6|`ChatMessage.youWrote`|Метка "вы"
|7|`ChatMessage.operatorWrote`|Метка "оператор"
|8|`ChatMessage.audio.compatibility`|Сообщение в случае если браузер не поддерживает аудио контент
|8|`SocialLinks.text`|Название панели со ссылками на социальные сети и мессенджеры
|9|`ChatMessage.audio.errorPlayback`|Сообщение об ошибке воспроизведения аудио-файла
|9|`webview.loadError`|Сообщение - ошибка загрузки данных для webview
|10|`ChatMessage.audio.errorSpeech`|Сообщение об ошибке распознавания
|11|`ChatMessage.audio.quoteInfo`|Название аудио сообщения в цитатах
|12|`ChatMessage.downloadError`|Сообщение об ошибке сохранения вложения

![Widget dialog area (1)](assets/en/locale_Common_1.png)


#### Welcome form and feedback form

| |Key|Description|
|----|----|--------|
|1|`LimitedTextarea.chars`|Поле ввода формы обратной связи, индикатор оставшихся для ввода символов "N символ(ов)"
|2|`ChatWelcome.sendWelcome`|Форма приветствия - текст на кнопке отправки формы
|3|`ChatWelcome.identification.pre.text`|Форма приветствия - заголовок приветственного сообщения
|4|`ChatWelcome.identification.pre.notice`|Форма приветствия - подзаголовок приветственного сообщения
|5|`ChatWelcome.identification.post.text`|Экран чата после представления клиента: заголовок приветственной фразы
|6|`ChatWelcome.identification.post.notice`|Экран чата после представления клиента: подзаголовок приветственной фразы
|7|`ChatWelcome.form.phone.placeholder`|Форма приветствия - подсказка для ввода телефона, если маска не задана
|8|`ChatWelcome.form.email.placeholder`|Подсказка для ввода электронной почты
|9|`ChatWelcome.form.name.placeholder`|Подсказка для ввода имени
|10|`ChatWelcome.inactivityForm.sent`|Форма обратной связи - уведомление после отправки сообщения
|11|`ChatWelcome.inactivityForm.sendMessage`|Форма обратной связи - кнопка отправки

![Welcome form and feedback form (1)](assets/en/locale_Forms_1.png)


#### Chat header

| |Key|Description|
|----|----|--------|
|1|`ChatHeader.empty`|Заголовок чата. Виджет в процессе инициализации и установки подключения
|2|`ChatHeader.title`|Заголовок чата. У клиента нет активного обращения, чат доступен
|3|`ChatHeader.search`|Заголовок чата. У клиента есть активное обращение, оператор или бот еще не подключился: выполняется поиск
|4|`ChatHeader.operatorSubTitle`|Заголовок чата, у клиента есть активное обращение, бот или оператор назначен: название должности или другая информация
|5|`ChatHeader.inactive`|Заголовок чата, чат недоступен

![Chat header (1)](assets/en/locale_ChatHeader_1.png)


#### Surveys and requests to clients

| |Key|Description|
|----|----|--------|
|1|`ChatPoll.post.text`|Текст после оценки
|2|`ChatEndPoll.text`|Текст запроса клиенту - предложение завершить диалог
|3|`ChatEndPoll.continue`|Текст ответа клиента на запрос - продолжить диалог
|4|`ChatEndPoll.close`|Текст ответа клиента на запрос - завершить диалог

![Surveys and requests to clients (1)](assets/en/locale_ChatPoll_1.png)


#### Message input field

| |Key|Description|
|----|----|--------|
|1|`ChatInput.errorSize`|Поле ввода сообщения - cсообщение о превышении допустимого размера прикрепляемого файла
|2|`ChatInput.errorFormat`|Ошибка недопустимого формата прикрепляемого файла
|3|`ChatInput.placeholder`|Подсказка для ввода сообщения (плейсхолдер)
|4|`ChatInput.attachments.uploading`|Сообщение о процессе загрузки вложения
|5|`ChatInput.attachments.uploaded`|Сообщение о готовности вложения к отправке
|6|`ChatInput.attachments.error`|Ошибка загрузки вложения

![Message input field (1)](assets/en/locale_ChatInput_1.png)


#### Client notifications

| |Key|Description|
|----|----|--------|
|1|`Offline.down.text`|Сообщение о потере связи с сервером - заголовок
|2|`Offline.down.notice`|Сообщение о потере связи с сервером - подзаголовок
|3|`Offline.reconnect`|Текст на кнопке переподключения
|4|`WebNotifications.new`|Веб-уведомление о новом сообщении
|5|`WebNotifications.attachments`|Веб-уведомление о новом вложении

![Client notifications (1)](assets/en/locale_Notifications_1.png)


#### Emoji window localization

| |Key|Description|
|----|----|--------|
|1|`Emoji.recent`|Эмоджи - вкладка "Недавние"
|2|`Emoji.people`|Эмоджи - вкладка "Смайлики и люди"
|3|`Emoji.nature`|Эмоджи - вкладка "Животные и природа"
|4|`Emoji.foods`|Эмоджи - вкладка "Еда и напитки"
|5|`Emoji.activity`|Эмоджи - вкладка "Активности"
|6|`Emoji.places`|Эмоджи - вкладка "Путешествия и места"
|7|`Emoji.objects`|Эмоджи - вкладка "Предметы"
|8|`Emoji.symbols`|Эмоджи - вкладка "Символы"

![Emoji window localization (1)](assets/en/locale_Emoji_1.png)



### Example of redefining some locales

`settings.json`:

```json
{
    "locale": "ru",

    ... // other settings

    "locales": {
        "ChatWelcome": {
            "remained": {
                "ru": "Осталось"
            },
            "identification": {
                "pre": {
                    "notice": {
                        "ru": "Представьтесь, пожалуйста, и начнём.",
                        "en": "Please, introduce yourself."
                    }
                }
            }
        },
        "ChatInput": {
            "placeholder": {
                "en": "Type your message here..."
            }
        }
    }
}
```

### Default structure and values

```json
{
    "errors": {
        "file": {
            "restricted": {
                "type": {
                    "ru": "Файл не может быть прикреплен",
                    "en": "File cannot be attached",
                    "az": "File cannot be attached",
                    "id": "File cannot be attached"
                }
            }
        }
    },
    "BadBrowser": {
        "headerPartial": {
            "ru": "Возможна некорректная работа виджета в вашем браузере. Рекомендуемые браузеры – [Safari](https://www.apple.com/safari/) и [Chrome](https://www.google.com/chrome/).",
            "en": "The widget may work incorrectly in your browser. Recommended browsers are [Safari](https://www.apple.com/safari/) and [Chrome](https://www.google.com/chrome/).",
            "az": "The widget may work incorrectly in your browser. Recommended browsers are [Safari](https://www.apple.com/safari/) and [Chrome](https://www.google.com/chrome/).",
            "id": "The widget may work incorrectly in your browser. Recommended browsers are [Safari](https://www.apple.com/safari/) and [Chrome](https://www.google.com/chrome/)."
        }
    },
    "common": {
        "time": {
            "today": {
                "ru": "сегодня",
                "en": "today",
                "az": "today",
                "id": "hari ini"
            },
            "yesterday": {
                "ru": "вчера",
                "en": "yesterday",
                "az": "yesterday",
                "id": "kemarin"
            }
        },
        "typing": {
            "ru": "печатает...",
            "en": "typing...",
            "az": "typing...",
            "id": "typing..."
        }
    },
    "LimitedTextarea": {
        "chars": {
            "ru": "осталось символов",
            "en": "characters left",
            "az": "qalan işarələr",
            "id": "simbol kiri"
        }
    },
    "ChatHeader": {
        "empty": {
            "ru": "Чат",
            "en": "Chat"
        },
        "title": {
            "ru": "Добро пожаловать в чат!",
            "en": "Welcome to chat"
        },
        "search": {
            "ru": "Поиск оператора",
            "en": "Looking for operator"
        },
        "operatorSubTitle": {
            "ru": "оператор",
            "en": "operator"
        },
        "inactive": {
            "ru": "Чат временно недоступен",
            "en": "Chat temporarily unavailable"
        }
    },
    "ChatWelcome": {
        "sendWelcome": {
            "ru": "Представиться",
            "en": "Start chat",
            "az": "Çata başlamaq",
            "id": "Start chat"
        },
        "identification": {
            "pre": {
                "text": {
                    "ru": "Появились вопросы к нам? Давайте обсудим здесь.",
                    "en": "Can we help you? Let's discuss it in chat.",
                    "az": "Sizə necə kömək edə bilərik?",
                    "id": "Bisakah kami membantu Anda? Mari kita bahas dalam obrolan."
                },
                "notice": {
                    "ru": "Представьтесь, пожалуйста, и начнём.",
                    "en": "Please, tell us something about yourself.",
                    "az": "Zəhmət olmasa, özünüz barədə məlumat verin.",
                    "id": "Tolong, beri tahu kami sesuatu tentang diri Anda."
                }
            },
            "post": {
                "text": {
                    "ru": "Спасибо за то, что представились.",
                    "en": "Thank you for sharing.",
                    "az": "Bölüşdüyünz üçün təşəkkür edirik.",
                    "id": "Terima kasih sudah berbagi."
                },
                "notice": {
                    "ru": "Это необходимо для идентификации.",
                    "en": "It will help us to support you later.",
                    "az": "Bu bizə sizə daha sonra xidmət göstərməyə kömək edəcək.",
                    "id": "Ini akan membantu kami untuk mendukung Anda nanti."
                }
            }
        },
        "form": {
            "phone": {
                "placeholder": {
                    "ru": "Номер телефона",
                    "en": "Phone number",
                    "az": "Phone number",
                    "id": "Phone number"
                }
            },
            "email": {
                "placeholder": {
                    "ru": "Электронная почта",
                    "en": "Email",
                    "az": "Email",
                    "id": "Email"
                }
            },
            "name": {
                "placeholder": {
                    "ru": "Ваше имя",
                    "en": "Name",
                    "az": "Name",
                    "id": "Name"
                }
            }
        },
        "inactivityForm": {
            "sent": {
                "ru": "Ваше сообщение отправлено в&nbsp;контактный центр. С Вами свяжется оператор.",
                "en": "Your message was sent to the contact center. Wait for the reply."
            },
            "sendMessage": {
                "ru": "Отправить",
                "en": "Send",
                "az": "Göndərmək",
                "id": "Send"
            }
        }
    },
    "ChatPoll": {
        "post": {
            "text": {
                "ru": "Спасибо за вашу оценку",
                "en": "We appreciate your choice",
                "az": "Seçiminiz üçün təşəkkür edirik!",
                "id": "Kami menghargai pilihan Anda"
            }
        }
    },
    "ChatEndPoll": {
        "text": {
            "ru": "Вы получили ответы на все вопросы, завершить консультацию?",
            "en": "Do you have any other questions for us?",
            "az": "Əlavə sualınız olacaqmı?",
            "id": "Apakah Anda memiliki pertanyaan lain untuk kami?"
        },
        "continue": {
            "ru": "Продолжить",
            "en": "Yes",
            "az": "Bəli",
            "id": "Ya"
        },
        "close": {
            "ru": "Завершить",
            "en": "No",
            "az": "Xeyr",
            "id": "Tidak"
        }
    },
    "ChatInput": {
        "errorSize": {
            "ru": "превышен максимальный размер",
            "en": "the uploaded file exceeds the",
            "az": "Yüklədiyiniz fayl ….. aşır",
            "id": "the uploaded file exceeds the"
        },
        "errorFormat": {
            "ru": "недопустимый формат файла",
            "en": "invalid file format",
            "az": "Yanlış fayl formatı",
            "id": "invalid file format"
        },
        "placeholder": {
            "ru": "Ваше сообщение...",
            "en": "Type your message here...",
            "az": "Mesajınızı burada yazın...",
            "id": "Masukan pesan anda disini..."
        },
        "attachments": {
            "uploading": {
                "ru": "Загрузка вложения...",
                "en": "Uploading...",
                "az": "Yüklənir...",
                "id": "Uploading..."
            },
            "uploaded": {
                "ru": "Готов. Отправить – Enter.",
                "en": "uploaded. Press Enter.",
                "az": "Yükləndi. Enter-i tıklayın.",
                "id": "uploaded. Press Enter."
            },
            "error": {
                "ru": "Не удалось загрузить вложение",
                "en": "Upload failed",
                "az": "Yükləmə baş tutmadı",
                "id": "Upload failed"
            }
        }
    },
    "RateIndicator": {
        "of": {
            "ru": "из",
            "en": "of",
            "az": "of",
            "id": "of"
        }
    },
    "ChatMessage": {
        "yourself": {
            "ru": "Вы",
            "en": "You"
        },
        "youWrote": {
            "ru": "Вы",
            "en": "You"
        },
        "operatorWrote": {
            "ru": "Оператор {{name}}",
            "en": "Operator {{name}}"
        },
        "audio": {
            "compatibility": {
                "ru": "Ваш браузер не поддерживает аудио контент",
                "en": "Your browser does not support audio playback",
                "id": "Your browser does not support audio playback",
                "az": "Your browser does not support audio playback"
            },
            "errorPlayback": {
                "ru": "Аудио сообщение не может быть воспроизведено",
                "en": "Audio message can't be played",
                "id": "Audio message can't be played",
                "az": "Audio message can't be played"
            },
            "errorSpeech": {
                "ru": "Ошибка распознавания",
                "en": "Recognition error",
                "id": "Recognition error",
                "az": "Recognition error"
            },
            "quoteInfo": {
                "ru": "аудиосообщение",
                "en": "audio message",
                "id": "audio message",
                "az": "audio message"
            }
        },
        "downloadError": {
            "ru": "Ошибка загрузки",
            "en": "Download error"
        }
    },
    "Offline": {
        "down": {
            "text": {
                "ru": "Потеряна связь с сервером",
                "en": "Connection is dropped",
                "az": "Bağlantı kəsildi",
                "id": "Connection is dropped"
            },
            "notice": {
                "ru": "проверьте ваше подключение к сети интернет",
                "en": "check your internet connection",
                "az": "İnternetlə bağlantınızı yoxlayın",
                "id": "check your internet connection"
            }
        },
        "reconnect": {
            "ru": "Подключиться снова",
            "en": "Reconnect",
            "az": "Təkrar bağlan",
            "id": "Reconnect"
        }
    },
    "WebNotifications": {
        "new": {
            "ru": "Новое сообщение: ",
            "en": "New message: ",
            "az": "Yeni mesaj: ",
            "id": "New message: "
        },
        "attachments": {
            "ru": "Новое вложение",
            "en": "New attachment",
            "az": "New attachment",
            "id": "New attachment"
        }
    },
    "SocialLinks": {
        "text": {
            "ru": "Спросить в мессенджере",
            "en": "Ask in the messenger",
            "id": "Bertanya the messenger"
        }
    },
    "webview": {
        "loadError": {
            "ru": "Ошибка загрузки данных",
            "en": "Error loading data from server",
            "id": "Error loading data from server"
        }
    },
    "Emoji": {
        "recent": {
            "ru": "Недавние",
            "en": "Frequently Used",
            "id": "Sering digunakan",
            "az": "Son istifadə olunmuş"
        },
        "people": {
            "ru": "Смайлики и люди",
            "en": "Smileys & People",
            "id": "Smiley & Orang",
            "az": "Smayllar və insanlar"
        },
        "nature": {
            "ru": "Животные и природа",
            "en": "Animals & Nature",
            "id": "Hewan & Alam",
            "az": "Heyvanlar və təbiət"
        },
        "foods": {
            "ru": "Еда и напитки",
            "en": "Food & Drink",
            "id": "Makanan Minuman",
            "az": "Qida və içkilər"
        },
        "activity": {
            "ru": "Активности",
            "en": "Activity",
            "id": "Aktivitas",
            "az": "Fəallıq"
        },
        "places": {
            "ru": "Путешествия и места",
            "en": "Travel & Places",
            "id": "Travel & Places",
            "az": "Səyahət və yerlər"
        },
        "objects": {
            "ru": "Предметы",
            "en": "Objects",
            "id": "Benda",
            "az": "Əşyalar"
        },
        "symbols": {
            "ru": "Символы",
            "en": "Symbols",
            "id": "Simbol",
            "az": "Simvollar"
        }
    }
}
```
