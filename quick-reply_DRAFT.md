# [Postback action](https://developers.line.biz/en/reference/messaging-api/#postback-action)
  * example
  ```json
  {
    "type": "postback",
    "label": "Buy",
    "data": "action=buy&itemid=111",
    "displayText": "Buy",
    "inputOption": "openKeyboard",
    "fillInText": "---\nName: \nPhone: \nBirthday: \n---"
  }
  ```
  * implementation
  ```csharp
  IAction action = new PostBackAction()
  {
    Label = "buy",
    Data = "action=buy&itemid=111",
    DisplayText = "Buy",
    InputOption = InputOptions.OpenKeyboard,
    FillInText = "---\nName: \nPhone: \nBirthday: \n---"
  };
  ```
# [Message Action](https://developers.line.biz/en/reference/messaging-api/#message-action)
* example
```json
{
  "type": "message",
  "label": "Yes",
  "text": "Yes"
}
```
* 
```csharp
IAction action = new MessageAction()
{
    Label = "Yes",
    Text = "Yes"
};
```
# [URI action](https://developers.line.biz/en/reference/messaging-api/#uri-action)
* example
```json
// Example of opening a specified URL in LINE's in-app browser
{
    "type": "uri",
    "label": "Menu",
    "uri": "https://example.com/menu"
}

// Example of opening different URLs for smartphone and desktop versions of LINE
{
   "type":"uri",
   "label":"View details",
   "uri":"http://example.com/page/222",
   "altUri": {
      "desktop" : "http://example.com/pc/page/222"
   }
}

// Example of opening a call app by specifying a phone number
{
    "type": "uri",
    "label": "Phone order",
    "uri": "tel:09001234567"
}

// Example of sharing LINE Official Account through LINE URL scheme
{
    "type": "uri",
    "label": "Recommend to friends",
    "uri": "https://line.me/R/nv/recommendOA/%40linedevelopers"
}
```
* 
```csharp
IAction action1 = new UriAction()
{
    Label = "Menu",
    Uri = "https://example.com/menu"
};

IAction action2 = new UriAction()
{
    Label = "View details",
    Uri = "http://example.com/page/222",
    AltUri = new AlternativeUrl()
    { 
        Desktop = "http://example.com/pc/page/222"
    }
};

IAction action3 = new UriAction()
{
    Label = "Phone order",
    Uri = "tel:09001234567"
};

IAction action4 = new UriAction()
{
    Label = "Recommend to friends",
    Uri = "https://line.me/R/nv/recommendOA/%40linedevelopers"
};
```