### The structure of section webchat.theme in the configuration file settings.json

```json
{
    "fonts": [
        "/font1.css",    
        "https://example.com/font2.css"    
    ],
    "desktop": {
        "Global": {},
        "component1": {},
        "component2": {},
        "componentN": {}
    },
    "mobile": {
        "Global": {},
        "component1": {},
        "component2": {},
        "componentN": {}
    }
}
```

### First configuration level. Application type

There are following sections on the first configuration level:
* `fonts` - array of references to CSS-files of web fonts
* `desktop` - widget style for desktop browsers
* `mobile` - widget style for mobile browsers. Inherits styles of desktop section and allows to override them
* `mobileS` - styles in this section are used for the mobile devices withe the display width up to 320px. Inherits the styles of section `mobile` and allows to override them
* `mobileM` - styles in this section are used for the mobile devices withe the display width from 321px to 425px. Inherits the styles of section `mobile` and allows to override them
* `mobileL` - styles in this section are used for the mobile devices withe the display width from 376px to 425px. Inherits the styles of section `mobile` and allows to override them
* `tablet` - styles in this section are used for the mobile devices withe the display width from 426px to 1023px. Inherits the styles of section `mobile` and allows to override them

### Second configuration level. Component styles

The second level contain components and their styles. Also, the level contains section `Global` which has styles to be inherited by the second level components (but can be overridden by component styles). For example, Global contains color text, this color will be used by all components, if the other color is not defined in the component styles. The inheritance chain is as follows:

`desktop/Global` --> `desktop/Component` --> `mobile/Global` --> `mobile/Component`

### Component styles

The most of the settings are just standard CSS-properties. The list of the components available for the editing is listed below.

#### Global

The basic properties. Applicable to all components if not overridden by the component properties.

| **Setting name** | **CSS-property** | **Description** |
| --- | --- | --- |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Font family |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size |
| color | [color](http://htmlbook.ru/css/color) | Font color |

#### AttachmentButton

![AttachmentButton](images/eng/AttachmentButton.png)

Used to add attachments.

| **Setting name** | **CSS-property** | **Description** |
| --- | --- | --- |
| borderColor | [border-color](http://htmlbook.ru/css/border-color) | Border color |
| borderLeftWidth | [border-left-width](http://htmlbook.ru/css/border-left-width) | Left border width |
| backgroundSize | [background-size](http://htmlbook.ru/css/background-size) | Buttonimagesize |
| height | [height](http://htmlbook.ru/css/height) | Button height |
| width | [width](http://htmlbook.ru/css/width) | Button width |
| top | [top](http://htmlbook.ru/css/top) | Top margin relative to the parent component |
| right | [right](http://htmlbook.ru/css/right) | Rigth margin relative to the parent component |
| left | [left](http://htmlbook.ru/css/left) | Left margin relative to the parent component |
| backgroundImage | [background-image](http://htmlbook.ru/css/background-image) | Image path |
| backgroundImageHover | [background-image](http://htmlbook.ru/css/background-image) | Imagepath(hover) |

#### BackButton

![BackButton](images/eng/BackButton.png)

Button "Back" in the chat header

| **Setting name** | **CSS-property** | **Description** |
|-----------------------|--------------|----------|
| top | [top](http://htmlbook.ru/css/top) | Top margin relative to chat header |
| left | [left](http://htmlbook.ru/css/left) | Left margin relative to chat header |
| right | [right](http://htmlbook.ru/css/right) | Rigth margin relative to chat header |
| width | [width](http://htmlbook.ru/css/width) | Button width |
| height | [height](http://htmlbook.ru/css/height) | Button height|
| backgroundSize | [background-size](http://htmlbook.ru/css/background-size) | Image size |
| backgroundImage | [background-image](http://htmlbook.ru/css/background-image) | Path to image |
| backgroundImageHover | [background-image](http://htmlbook.ru/css/background-image) | Path to image (hover) |

#### Button

![Button](images/eng/Button.png)

Buttons in the form.

| **Setting name** | **CSS-property** | **Description** |
| --- | --- | --- |
| padding | [padding](http://htmlbook.ru/css/padding) | Padding |
| maxHeight | [max-height](http://htmlbook.ru/css/max-height) | Max height |
| maxWidth | [max-width](http://htmlbook.ru/css/max-width) | Max width |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| backgroundImage | [background-image](http://htmlbook.ru/css/background-image) | Image path |
| backgroundPosition | [background-position](http://htmlbook.ru/css/background-position) | Image position |
| color | [color](http://htmlbook.ru/css/color) | Text color |
| fontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Font weight |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Font family |
| borderRadius | [border-radius](http://htmlbook.ru/css/border-radius) | Border radius |
| borderWidth | [border-width](http://htmlbook.ru/css/border-width) | Border width |
| borderColor | [border-color](http://htmlbook.ru/css/border-color) | Border color |
| borderStyle | [border-style](http://htmlbook.ru/css/border-style) | Border style |
| fontSizeHover | [font-size](http://htmlbook.ru/css/font-size) | Font size (hover) |
| colorHover | [color](http://htmlbook.ru/css/color) | Font color (hover) |
| backgroundColorHover | [background-color](http://htmlbook.ru/css/background-color) | Background color (hover) |

#### Chat

![Chat](images/eng/Chat.png)

General setting of the chat window.

| **Setting name** | **CSS-property** | **Description** |
| --- | --- | --- |
| borderRadius | [border-radius](http://htmlbook.ru/css/border-radius) | Border radius |
| boxShadow | [box-shadow](http://htmlbook.ru/css/box-shadow) | Shadow |
| height | [height](http://htmlbook.ru/css/height) | Height |
| width | [width](http://htmlbook.ru/css/width) | Width |
| right | [right](http://htmlbook.ru/css/right) | Margin from the right edge of the screen |
| bottom | [bottom](http://htmlbook.ru/css/bottom) | Margin from the bottom edge of the screen |
| scrollbarBackgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Color of the scroll bar |
| scrollbarBorderRadius | [border-radius](http://htmlbook.ru/css/border-radius) | Border radius of the scroll bar |

#### ChatBody

![ChatBody](images/eng/ChatBody.png)

Chat section.

| **Setting name** | **CSS-property **|** Description** |
| --- | --- | --- |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| boxShadow | [box-shadow](http://htmlbook.ru/css/box-shadow) | Shadow 

#### ChatButton

![ChatButton](assets/ChatButton.png)

Start button.

| **Setting name** | **CSS-property** | **Description** |
| --- | --- | --- |
| backgroundSize | [background-size](http://htmlbook.ru/css/background-size) | Image size |
| backgroundImage | [background-image](http://htmlbook.ru/css/background-image) | Image path |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Button background |
| borderRadius | [border-radius](http://htmlbook.ru/css/border-radius) | Border radius |
| boxShadow | [box-shadow](http://htmlbook.ru/css/box-shadow) | Button shadow |
| height | [height](http://htmlbook.ru/css/height) | Button height |
| width | [width](http://htmlbook.ru/css/width) | Button width |
| right | [right](http://htmlbook.ru/css/right) | Margin from the right edge of the screen |
| bottom | [bottom](http://htmlbook.ru/css/bottom) | Margin from the bottom edge of the screen |

#### ChatHeader

![ChatHeader](images/eng/ChatHeader.png)

Chat header.

| **Setting name** | **CSS-property** | **Description** |
| --- | --- | --- |
| searchingFontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size &quot;Looking for operator&quot; |
| searchingFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Font weight &quot;Looking for operator&quot; |
| borderBottom | [border-bottom](http://htmlbook.ru/css/border-bottom) | Bottom border of the component |
| padding | [padding](http://htmlbook.ru/css/padding) | Padding |
| align | [text-align](http://htmlbook.ru/css/text-align) | Textalignment |
| height | [height](http://htmlbook.ru/css/height) | Height |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Font family |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size |
| color | [color](http://htmlbook.ru/css/color) | Text color |
| avatarWidth | [width](http://htmlbook.ru/css/width) | Avatar width |
| avatarHeight | [height](http://htmlbook.ru/css/height) | Avatar height |
| agentNameColor | [color](http://htmlbook.ru/css/color) | Agent name color |
| agentNameFontSize | [font-size](http://htmlbook.ru/css/font-size) | Agent name font size |
| agentNameFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Agent name font weight |
| agentInfoColor | [color](http://htmlbook.ru/css/color) | Additional info color |
| agentInfoFontSize | [font-size](http://htmlbook.ru/css/font-size) | Additional info font size |
| agentInfoFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Additional info font weight |
| agentInfoMaxWidth | [max-width](http://htmlbook.ru/css/max-width) | Max width of additional info |

#### ChatInput

![ChatInput](images/eng/ChatInput.png)

Message input field.
| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| submitButtonDisplay | [display](http://htmlbook.ru/css/display) | Display style of the send button |
| limiterWidth | [width](http://htmlbook.ru/css/width) | Limiter width |
| limiterMaxHeight | [max-height](http://htmlbook.ru/css/max-height) | Limiter max height |
| wrapperBorder | [border](http://htmlbook.ru/css/border) | Border |
| wrapperPadding | [padding](http://htmlbook.ru/css/padding) | Inner margins |
| wrapperBackgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| placeholderColor | [color](http://htmlbook.ru/css/color) | Placeholder text color |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Input field background color |
| color | [color](http://htmlbook.ru/css/color) | Input filed textcolor |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size |
| fontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Font weight |
| borderTopWidth | [border-top-width](http://htmlbook.ru/css/border-top-width) | Top border width |
| borderRightWidth | [border-right-width](http://htmlbook.ru/css/border-right-width) | Right border width |
| borderBottomWidth | [border-bottom-width](http://htmlbook.ru/css/border-bottom-width) | Bottom border width |
| borderLeftWidth | [border-left-width](http://htmlbook.ru/css/border-left-width) | Left border width |
| borderColor | [border-color](http://htmlbook.ru/css/border-color) | Border color |
| padding | [padding](http://htmlbook.ru/css/padding) | Input field padding |

#### ChatInvite

![ChatInvite](images/eng/ChatInvite.png)

Invitation bubble.

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| color | [color](http://htmlbook.ru/css/color) | Text color |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Font family |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size |
| borderRadius | [border-radius](http://htmlbook.ru/css/border-radius) | Border radius |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| boxShadow | [box-shadow](http://htmlbook.ru/css/box-shadow) | Shadow |
| height | [height](http://htmlbook.ru/css/height) | Height |
| width | [width](http://htmlbook.ru/css/width) | Width |
| right | [right](http://htmlbook.ru/css/right) | Margin from the right edge of the screen |
| bottom | [bottom](http://htmlbook.ru/css/bottom) | Margin from the bottom edge of the screen |
| buttonColor | [color](http://htmlbook.ru/css/color) | Color of &quot;x&quot; in the &quot;x&quot; button |
| buttonBackgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color of "close" button |

#### ChatPoll

![ChatPoll](images/eng/ChatPoll.png)

Poll.

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| starDisabledOutlineImage | [background-image](http://htmlbook.ru/css/background-image) | Path to "empty unselected" star |
| starOutlineImage | [background-image](http://htmlbook.ru/css/background-image) | Path to "unselected" star |
| starFilledImage | [background-image](http://htmlbook.ru/css/background-image) | Path to "selected" star |
| starFilledRatedImage | [background-image](http://htmlbook.ru/css/background-image) | Path to "selected" star for result output |
| color | [color](http://htmlbook.ru/css/color) | Question text color |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Question font size |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Question font family |
| fontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Question font weight |
| thanksFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Thanks font weight |
| thanksColor | [color](http://htmlbook.ru/css/color) | Thanks font color |
| thanksFontSize | [font-size](http://htmlbook.ru/css/font-size) | Thanks font size |
| thanksFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Thanks font family |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |

#### ChatWelcome

![ChatWelcome](images/eng/ChatWelcome.png)

Welcome section.

| **Setting name** | **CSS-property**|**Description** |
|-----------------------|--------------|----------|
| width | [width](http://htmlbook.ru/css/width) | Цшвер|
| maxWidth | [max-width](http://htmlbook.ru/css/max-width) | Max width |
| textAlign | [text-align](http://htmlbook.ru/css/text-align) | Text alignment |
| margin | [margin](http://htmlbook.ru/css/margin) | Margins |
| headerMargin | [margin](http://htmlbook.ru/css/margin) | Titlemargin |
| buttonMargin | [margin](http://htmlbook.ru/css/margin) | Button margin |
| buttonFontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size of the button text |
| textColor | [color](http://htmlbook.ru/css/color) | Main text color |
| textFontSize | [font-size](http://htmlbook.ru/css/font-size) | Main text font size |
| textFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Main text font family |
| textTextAlign | [text-align](http://htmlbook.ru/css/text-align) | Main text alignment |
| textMarginBottom | [margin-bottom](http://htmlbook.ru/css/margin-bottom) | Main text bottom margin |
| subtextColor | [color](http://htmlbook.ru/css/color) | Additional text color |
| subtextFontSize | [font-size](http://htmlbook.ru/css/font-size) | Additional text font size |
| subtextFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Additional text font family |
| subtextTextAlign | [text-align](http://htmlbook.ru/css/text-align) | Additional text alignment |
| subtextMarginBottom | [margin-bottom](http://htmlbook.ru/css/margin-bottom) | Additional text bottom margin |
| greetTextColor | [color](http://htmlbook.ru/css/color) | The color of main text of the welcome message |
| greetTextFontSize | [font-size](http://htmlbook.ru/css/font-size) | The font size of main text of the welcome message |
| greetTextFontFamily | [font-family](http://htmlbook.ru/css/font-family) | The font family of main text of the welcome message |
| greetTextTextAlign | [text-align](http://htmlbook.ru/css/text-align) | The text align of main text of the welcome message |
| greetTextMarginBottom | [margin-bottom](http://htmlbook.ru/css/margin-bottom) | The bottom margin of main text of the welcome message |
| greetSubtextColor | [color](http://htmlbook.ru/css/color) | The color of the additional text of the welcome message |
| greetSubtextFontSize | [font-size](http://htmlbook.ru/css/font-size) | The font size of the additional text of the welcome message  |
| greetSubtextFontFamily | [font-family](http://htmlbook.ru/css/font-family) | The font family of the additional text of the welcome message |
| greetSubtextTextAlign | [text-align](http://htmlbook.ru/css/text-align) | The align of the additional text of the welcome message |
| greetSubtextMarginBottom | [margin-bottom](http://htmlbook.ru/css/margin-bottom) | The bottom margin of the additional text of the welcome message |
| greetImageDisplay | [display](http://htmlbook.ru/css/display) | The display type of the image of the welcome message |
| greetImageMargin | [margin](http://htmlbook.ru/css/margin) | The margin of the image of the welcome message  |
| greetImageBackgroundImage | [background-image](http://htmlbook.ru/css/background-image) | The path to the image of the welcome message |
| feedbackPadding | [padding](http://htmlbook.ru/css/padding) | Message text padding |
| feedbackTextAlign | [text-align](http://htmlbook.ru/css/text-align) | Message text alignment |
| feedbackFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Message text font weight |
| feedbackColor | [color](http://htmlbook.ru/css/color) | Message text color |
| feedbackFontSize | [font-size](http://htmlbook.ru/css/font-size) | Message text font size |
| feedbackFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Message text font family |
| feedbackPlaceholderColor | [color](http://htmlbook.ru/css/color) | The color of message place holder |
| feedbackMargin | [margin](http://htmlbook.ru/css/margin) | Messagetext margin |
| feedbackBackgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Messagebackground color |
| feedbackBorderRadius | [border-radius](http://htmlbook.ru/css/border-radius) | Messageborder radius |
| feedbackBorderTopWidth | [border-top-width](http://htmlbook.ru/css/border-top-width) | Messagetop border width |
| feedbackBorderRightWidth | [border-right-width](http://htmlbook.ru/css/border-right-width) | Messageright border width |
| feedbackBorderBottomWidth | [border-bottom-width](http://htmlbook.ru/css/border-bottom-width) | Messagebottom border width |
| feedbackBorderLeftWidth | [border-left-width](http://htmlbook.ru/css/border-left-width) | Messageleft border width |
| feedbackBorderColor | [border-color](http://htmlbook.ru/css/border-color) | Messageborder color |

#### CloseButton

![CloseButton](images/eng/CloseButton.png)

Chat closing button

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| top | [top](http://htmlbook.ru/css/top) | Margin from the top edge of the chat |
| left | [left](http://htmlbook.ru/css/left) | Margin from the left edge of the chat |
| right | [right](http://htmlbook.ru/css/right) | Margin from the right edge of the chat |
| width | [width](http://htmlbook.ru/css/width) | Button width |
| height | [height](http://htmlbook.ru/css/height) | Button height |
| backgroundSize | [background-size](http://htmlbook.ru/css/background-size) | Image size |
| backgroundImage | [background-image](http://htmlbook.ru/css/background-image) | Path to image |
| backgroundImageHover | [background-image](http://htmlbook.ru/css/background-image) | Path to image (hover) |

#### EmojiButton

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| borderColor | [border-color](http://htmlbook.ru/css/border-color) | Border color |
| borderLeftWidth | [border-left-width](http://htmlbook.ru/css/border-left-width) | Left border width |
| backgroundSize | [background-size](http://htmlbook.ru/css/background-size) | Size of button image |
| height | [height](http://htmlbook.ru/css/height) | Button widht |
| width | [width](http://htmlbook.ru/css/width) | Button height |
| top | [top](http://htmlbook.ru/css/top) | Top margin relative to the parent element |
| right | [right](http://htmlbook.ru/css/right) | Right margin relative to the parent element |
| left | [left](http://htmlbook.ru/css/left) | Left margin relative to the parent element |
| backgroundImage | [background-image](http://htmlbook.ru/css/background-image) | Image path |
| backgroundImageHover | [background-image](http://htmlbook.ru/css/background-image) | Image path (hover) |

#### InputText

![InputText](images/eng/InputText.png)

Text input fields inside the form

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| placeholderColor | [color](http://htmlbook.ru/css/color) | Placeholder text color |
| margin | [margin](http://htmlbook.ru/css/margin) | Margin |
| padding | [padding](http://htmlbook.ru/css/padding) | Padding |
| textAlign | [text-align](http://htmlbook.ru/css/text-align) | Text alignment |
| fontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Font weight |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| color | [color](http://htmlbook.ru/css/color) | Text color |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Font family |
| borderRadius | [border-radius](http://htmlbook.ru/css/border-radius) | Border radius |
| borderTopWidth | [border-top-width](http://htmlbook.ru/css/border-top-width) | Top border width |
| borderRightWidth | [border-right-width](http://htmlbook.ru/css/border-right-width) | Right border width |
| borderBottomWidth | [border-bottom-width](http://htmlbook.ru/css/border-bottom-width) | Bottom border width |
| borderLeftWidth | [border-left-width](http://htmlbook.ru/css/border-left-width) | Left border width |
| borderColor | [border-color](http://htmlbook.ru/css/border-color) | Border color |

#### Link

Weblink preview

| **Setting name** | **CSS-property **|**Description** |
| --- | --- | --- |
| containerType | - | Type of link preview display: &quot;full&quot; (default), &quot;compact&quot; |
| containerBorder | [border](http://htmlbook.ru/css/border) | Link preview border |
| titleFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Page title font weight |
| titleFontSize | [font-size](http://htmlbook.ru/css/font-size) | Pagetitlefontsize |
| titleColor | [color](http://htmlbook.ru/css/color) | Page title text color |
| urlFontSize | [font-size](http://htmlbook.ru/css/font-size) | Link font size |
| urlColor | [color](http://htmlbook.ru/css/color) | Link font color |
| descriptionFontSize | [font-size](http://htmlbook.ru/css/font-size) | Description font size |
| descriptionColor | [color](http://htmlbook.ru/css/color) | Link font color |

#### MessageClient

![MessageClient](images/eng/MessageClient.png)

Outgoing message

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| margin | [margin](http://htmlbook.ru/css/margin) | Message margin |
| color | [color](http://htmlbook.ru/css/color) | Text color |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Font family |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| borderTopLeftRadius | [border-top-left-radius](http://htmlbook.ru/css/border-top-left-radius) | Top left border radius |
| borderBottomLeftRadius | [border-bottom-left-radius](http://htmlbook.ru/css/border-bottom-left-radius) | Bottom left border radius |
| borderTopRightRadius | [border-top-right-radius](http://htmlbook.ru/css/border-top-right-radius) | Top right border radius |
| borderBottomRightRadius | [border-bottom-right-radius](http://htmlbook.ru/css/border-bottom-right-radius) | Bottom right border radius |
| pointerDisplay | [display](http://htmlbook.ru/css/display) | Pointerdisplaytype |
| dateFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Sending date font family |
| dateFontSize | [font-size](http://htmlbook.ru/css/font-size) | Sending date font size |
| quoteColor | [color](http://htmlbook.ru/css/color) | Quote text color |
| quoteFontSize | [font-size](http://htmlbook.ru/css/font-size) | Quote font size |
| quoteDateFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Quote date font family |
| quoteDateFontSize | [font-size](http://htmlbook.ru/css/font-size) | Quote date font size |
| quoteDateColor | [color](http://htmlbook.ru/css/color) | Quote date text color |
| quoteBorderColor | [border-color](http://htmlbook.ru/css/border-color) | Quote border color |
| addQuoteImage | [background-image](http://htmlbook.ru/css/background-image) | Path to quote button image |
| attachmentImageType | - | Display type of attached image: &quot;compact&quot; (default), &quot;full&quot;. |
| attachmentImageWidth | [width](http://htmlbook.ru/css/width) | Attached image width |
| attachmentImageHeight | [height](http://htmlbook.ru/css/height) | Attached image height |
| attachmentImagePadding | [padding](http://htmlbook.ru/css/padding) | Margin of message with attached image |
| attachmentImageInfoColor | [color](http://htmlbook.ru/css/color) | Description color of attached image |
| attachmentImageInfoFontSize | [font-size](http://htmlbook.ru/css/font-size) | Text color of attached image |
| statusIconWidth | [width](http://htmlbook.ru/css/width) | The width of the icon showing message reading status |
| statusIconHeight | [height](http://htmlbook.ru/css/height) | The heigth of the icon showing message reading status |

#### MessageOperator

![MessageOperator](images/eng/MessageOperator.png)

Incoming messages

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| notificationColor | [color](http://htmlbook.ru/css/color) | Notification text color |
| notificationFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Notification font family |
| notificationFontSize | [font-size](http://htmlbook.ru/css/font-size) | Notification font size |
| notificationJoinDisplay | [display](http://htmlbook.ru/css/display) | Display type of notification &quot;Operator has joined&quot; |
| notificationJoinBorderTop | [border-top](http://htmlbook.ru/css/border-top) | Top border of notification &quot;Operator has joined&quot; |
| notificationJoinBorderBottom | [border-bottom](http://htmlbook.ru/css/border-bottom) | Bottom border of notification &quot;Operator has joined&quot;&quot; |
| notificationJoinPadding | [padding](http://htmlbook.ru/css/padding) | Padding of notification &quot;Operator has joined&quot; |
| notificationJoinMargin | [margin](http://htmlbook.ru/css/margin) | Margin of notification &quot;Operator has joined&quot; |
| notificationJoinAvatarDisplay | [display](http://htmlbook.ru/css/display) | Display type of operator&#39;s avatar in the notification &quot;Operator has joined&quot; |
| notificationJoinAvatarWidth | [width](http://htmlbook.ru/css/width) | Operator&#39;s avatar width in the notification &quot;Operator has joined&quot; |
| notificationJoinAvatarHeight | [height](http://htmlbook.ru/css/height) | Operator&#39;s avatar height in the notification &quot;Operator has joined&quot; |
| notificationJoinNameDisplay | [display](http://htmlbook.ru/css/display) | Display type of operator&#39;s name in the notification &quot;Operator has joined&quot; |
| notificationJoinNameFontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size of operator&#39;s name in the notification &quot;Operator has joined&quot; |
| notificationJoinNameFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Font weight of operator&#39;s name in the notification &quot;Operator has joined&quot; |
| notificationJoinTextDisplay | [display](http://htmlbook.ru/css/display) | Display type of message in the notification &quot;Operator has joined&quot; |
| notificationJoinDateDisplay | [display](http://htmlbook.ru/css/display) | Display type of date in the notification &quot;Operator has joined&quot; |
| notificationJoinDateFontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size of date in the notification &quot;Operator has joined&quot; |
| notificationJoinDateColor | [color](http://htmlbook.ru/css/color) | Text color of date in the notification &quot;Operator has joined&quot; |
| notificationLeftDisplay | [display](http://htmlbook.ru/css/display) | Display type of notification &quot;Operator has left&quot; |
| notificationLeftBorderTop | [border-top](http://htmlbook.ru/css/border-top) | Top border of notification &quot;Operator has left&quot; |
| notificationLeftBorderBottom | [border-bottom](http://htmlbook.ru/css/border-bottom) | Bottom border of notification &quot;Operator has left&quot; |
| notificationLeftPadding | [padding](http://htmlbook.ru/css/padding) | Padding of notification &quot;Operator has left&quot; |
| notificationLeftMargin | [margin](http://htmlbook.ru/css/margin) | Margin of notification &quot;Operator has left&quot; |
| notificationLeftAvatarDisplay | [display](http://htmlbook.ru/css/display) | Display type of operator&#39;s avatar in the notification &quot;Operator has left&quot; |
| notificationLeftAvatarWidth | [width](http://htmlbook.ru/css/width) | Operator&#39;s avatar width in the notification &quot;Operator has left&quot; |
| notificationLeftAvatarHeight | [height](http://htmlbook.ru/css/height) | Operator&#39;s avatar height in the notification &quot;Operator has left&quot; |
| notificationLeftNameDisplay | [display](http://htmlbook.ru/css/display) | Display type of operator&#39;s name in the notification &quot;Operator has left&quot; |
| notificationLeftNameFontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size of operator&#39;s name in the notification &quot;Operator has left&quot; |
| notificationLeftNameFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Font weight of operator&#39;s name in the notification &quot;Operator has left&quot; |
| notificationLeftTextDisplay | [display](http://htmlbook.ru/css/display) | Display type of message in the notification &quot;Operator has left&quot; |
| notificationLeftDateDisplay | [display](http://htmlbook.ru/css/display) | Display type of date in the notification &quot;Operator has left&quot; |
| notificationLeftDateFontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size of date in the notification &quot;Operator has left&quot; |
| notificationLeftDateColor | [color](http://htmlbook.ru/css/color) | Text color of date in the notification &quot;Operator has left&quot; |
| avatarDisplay | [display](http://htmlbook.ru/css/display) | Avatar display type |
| avatarImage | [background-image](http://htmlbook.ru/css/background-image) | Path to avatar image by default |
| avatarWidth | [width](http://htmlbook.ru/css/width) | Avatar height |
| avatarHeight | [height](http://htmlbook.ru/css/height) | Avatar width |
| margin | [margin](http://htmlbook.ru/css/margin) | Message margin |
| color | [color](http://htmlbook.ru/css/color) | Message text color |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Message font family |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Message font size |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| borderTopLeftRadius | [border-top-left-radius](http://htmlbook.ru/css/border-top-left-radius) | Top left border radius |
| borderBottomLeftRadius | [border-bottom-left-radius](http://htmlbook.ru/css/border-bottom-left-radius) | Bottom left border radius |
| borderTopRightRadius | [border-top-right-radius](http://htmlbook.ru/css/border-top-right-radius) | Top right border radius |
| borderBottomRightRadius | [border-bottom-right-radius](http://htmlbook.ru/css/border-bottom-right-radius) | Bottom right border radius |
| pointerDisplay | [display](http://htmlbook.ru/css/display) | Pointer display type |
| dateFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Sending date font family |
| dateFontSize | [font-size](http://htmlbook.ru/css/font-size) | Sending date font size |
| quoteColor | [color](http://htmlbook.ru/css/color) | Quote text color |
| quoteFontSize | [font-size](http://htmlbook.ru/css/font-size) | Quote text font size |
| quoteDateFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Quote date font family |
| quoteDateFontSize | [font-size](http://htmlbook.ru/css/font-size) | Quote date font size |
| quoteDateColor | [color](http://htmlbook.ru/css/color) | Quote date text color |
| quoteBorderColor | [border-color](http://htmlbook.ru/css/border-color) | Quotebordercolor |
| addQuoteImage | [background-image](http://htmlbook.ru/css/background-image) | Path to quote button image |
| attachmentImageType | - | Display type of attached image: &quot;compact&quot; (default), &quot;full&quot;. |
| attachmentImageWidth | [width](http://htmlbook.ru/css/width) | Attached image width |
| attachmentImageHeight | [height](http://htmlbook.ru/css/height) | Attached image height |
| attachmentImagePadding | [padding](http://htmlbook.ru/css/padding) | Margin of message with attached image |
| attachmentImageInfoColor | [color](http://htmlbook.ru/css/color) | Text color of description of attached image |
| attachmentImageInfoFontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size of description of attached image |

#### Offline

Connection error

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| maxWidth | [max-width](http://htmlbook.ru/css/max-width) | Max width |
| textAlign | [text-align](http://htmlbook.ru/css/text-align) | Text alignment |
| textColor | [color](http://htmlbook.ru/css/color) | Main text color |
| textFontSize | [font-size](http://htmlbook.ru/css/font-size) | Main text font size |
| textFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Main text font family |
| subtextFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Main text font weight |
| subtextColor | [color](http://htmlbook.ru/css/color) | Additional text color |
| subtextFontSize | [font-size](http://htmlbook.ru/css/font-size) | Additional text font size |
| subtextFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Additional text font family |
| subtextFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Additional text font weight |
| buttonMargin | [margin](http://htmlbook.ru/css/margin) | Button margin |

#### Preview

![Preview](images/eng/Preview.png)

Область предпросмотра вложений и цитируемых сообщений

| **Setting name** | **CSS-property **|**Description** |
| --- | --- | --- |
| padding | [padding](http://htmlbook.ru/css/padding) | Padding |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| color | [color](http://htmlbook.ru/css/color) | Text color |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Font family |
| buttonBackgroundImage | [background-image](http://htmlbook.ru/css/background-image) | Image of button "close" |
| buttonWidth | [width](http://htmlbook.ru/css/width) | Close button widht |
| buttonHeight | [height](http://htmlbook.ru/css/height) | Close button height |
| quotedMessageBorderLeft | [border-left](http://htmlbook.ru/css/border-left) | The left border of the quoted message |
| quotedMessageBorderRight | [border-right](http://htmlbook.ru/css/border-right) | The right border of the quoted message |
| quotedMessageBorderTop | [border-top](http://htmlbook.ru/css/border-top) | The tio border of the quoted message |
| quotedMessageBorderBottom | [border-bottom](http://htmlbook.ru/css/border-bottom) | The bottom border of the quoted message |
| quotedMessagePadding | [padding](http://htmlbook.ru/css/padding) | The padding of the quoted message |
| quotedMessageWidth | [width](http://htmlbook.ru/css/width) | The block width of the quoted message |
| quotedMessageMargin | [margin](http://htmlbook.ru/css/margin) | The margin of the quoted message |
| quotedMessageFontFamily | [font-family](http://htmlbook.ru/css/font-family) | The font family of the quoted message |
| quotedMessageColor | [color](http://htmlbook.ru/css/color) | The text color of the quoted message |
| quotedMessageFontSize | [font-size](http://htmlbook.ru/css/font-size) | The font size of the quoted message |
| quotedMessageFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | The font weight of the quoted message |
| dateFontFamily | [font-family](http://htmlbook.ru/css/font-family) | The font familty of the date |
| dateFontSize | [font-size](http://htmlbook.ru/css/font-size) | The font size of the date |
| dateColor | [color](http://htmlbook.ru/css/color) | The text color of the date |
| dateFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | The font weight of the date |
| linkFontFamily | [font-family](http://htmlbook.ru/css/font-family) | The font family of the link |
| linkFontSize | [font-size](http://htmlbook.ru/css/font-size) | The font sizeof the link |
| linkColor | [color](http://htmlbook.ru/css/color) | The text color of the link  |
| linkFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | The font weight of the link |

#### QuickQuestions

Panel of quick questions

| **Setting name** | **CSS-property** | **Description** |
| --- | --- | --- |
| containerBackground | [background](http://htmlbook.ru/css/background) | Container background |
| buttonFontWeight | [font-weight](http://htmlbook.ru/css/font-weight) | Element font weight |
| buttonFontSize | [font-size](http://htmlbook.ru/css/font-size) | Element font size |
| buttonFontFamily | [font-family](http://htmlbook.ru/css/font-family) | Element font family |
| buttonBorderRadius | [border-radius](http://htmlbook.ru/css/border-radius) | Element border radius |
| buttonMargin | [margin](http://htmlbook.ru/css/margin) | Margin |
| buttonBorder | [border](http://htmlbook.ru/css/border) | Border |
| buttonBackground | [background](http://htmlbook.ru/css/background) | Element background |
| buttonColor | [color](http://htmlbook.ru/css/color) | Element text color |
| buttonBorderHover | [border](http://htmlbook.ru/css/border) | Element border (hover) |
| buttonBackgroundHover | [background](http://htmlbook.ru/css/background) | Element background (hover) |
| buttonColorHover | [color](http://htmlbook.ru/css/color) | Element text color (hover) |
| buttonBorderActive | [border](http://htmlbook.ru/css/border) | Element border (onclick) |
| buttonBackgroundActive | [background](http://htmlbook.ru/css/background) | Element background (onclick) |
| buttonColorActive | [color](http://htmlbook.ru/css/color) | Element text color (onclick) |

#### ScrollButton

![ScrollButton](images/eng/ScrollButton.png)

Button to scroll message history

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| marginTop | [margin-top](http://htmlbook.ru/css/margin-top) | Top margin |
| width | [width](http://htmlbook.ru/css/width) | Button width |
| height | [height](http://htmlbook.ru/css/height) | Button height |
| backgroundSize | [background-size](http://htmlbook.ru/css/background-size) | Button image size |
| backgroundImage | [background-image](http://htmlbook.ru/css/background-image) | Path to button image |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Button background color |

#### SocialLinks

Social link panel

| **Setting name** | **CSS-property**|**Description** |
| --- | --- | --- |
| padding | [padding](http://htmlbook.ru/css/padding) | padding |
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Background color |
| fontFamily | [font-family](http://htmlbook.ru/css/font-family) | Font family |
| fontSize | [font-size](http://htmlbook.ru/css/font-size) | Font size |
| color | [color](http://htmlbook.ru/css/color) | Text color |
| cellWidth | [width](http://htmlbook.ru/css/width) | Width of button cell |
| buttonSize | [width](http://htmlbook.ru/css/width) | Button size (width and height) |
| buttonBackgroundColor | [background-color](http://htmlbook.ru/css/background-color) | Button background color |
| buttonImageSize | [background-size](http://htmlbook.ru/css/background-size) | Button image size |

#### Typing

![Typing](images/eng/Typing.png)

Notification about operator typing

| **Setting name** | **CSS-property** | **Description** |
| --- | --- | --- |
| atarDisplay | [display](http://htmlbook.ru/css/display) | Avatar display type |
| containerPadding | [padding](http://htmlbook.ru/css/padding) | Padding |
| containerBackground | [background](http://htmlbook.ru/css/background) | Background color |
| containerWidth | [width](http://htmlbook.ru/css/width) | Width |
| borderTopLeftRadius | [border-top-left-radius](http://htmlbook.ru/css/border-top-left-radius) | Top left border radius |
| borderBottomLeftRadius | [border-bottom-left-radius](http://htmlbook.ru/css/border-bottom-left-radius) | Bottom left border radius |
| borderTopRightRadius | [border-top-right-radius](http://htmlbook.ru/css/border-top-right-radius) | Top right border radius |
| borderBottomRightRadius | [border-bottom-right-radius](http://htmlbook.ru/css/border-bottom-right-radius) | Bottom right border radius |
| animationPreset | - | Animation type: integer from 1 to 2 |

#### WebView

Container to show the content of the external resource

| **Setting name** | **CSS-property** | **Description** |
|-----------------------|--------------|----------|
| backgroundColor | [background-color](http://htmlbook.ru/css/background-color) | The background color |
| errorTextColor | [color](http://htmlbook.ru/css/color) | The color of error message |
| errorTextFontSize | [font-size](http://htmlbook.ru/css/font-size) | The font size of error message |
| errorTextFontFamily | [font-family](http://htmlbook.ru/css/font-family) | The font family of error message |
| errorTextTextAlign | [text-align](http://htmlbook.ru/css/text-align) | The text align of error message  |


