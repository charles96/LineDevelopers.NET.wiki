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
  * implement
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
* implement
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
* implement
```csharp
// Example of opening a specified URL in LINE's in-app browser
IAction action1 = new UriAction()
{
    Label = "Menu",
    Uri = "https://example.com/menu"
};

// Example of opening different URLs for smartphone and desktop versions of LINE
IAction action2 = new UriAction()
{
    Label = "View details",
    Uri = "http://example.com/page/222",
    AltUri = new AlternativeUrl()
    { 
        Desktop = "http://example.com/pc/page/222"
    }
};

// Example of opening a call app by specifying a phone number
IAction action3 = new UriAction()
{
    Label = "Phone order",
    Uri = "tel:09001234567"
};

// Example of sharing LINE Official Account through LINE URL scheme
IAction action4 = new UriAction()
{
    Label = "Recommend to friends",
    Uri = "https://line.me/R/nv/recommendOA/%40linedevelopers"
};
```
# [Datetime picker action](https://developers.line.biz/en/reference/messaging-api/#datetime-picker-action)
* example
```json
{
  "type": "datetimepicker",
  "label": "Select date",
  "data": "storeId=12345",
  "mode": "datetime",
  "initial": "2017-12-25t00:00",
  "max": "2018-01-24t23:59",
  "min": "2017-12-25t00:00"
}
```
* implement
```csharp
IAction action1 = new DateTimePickerAction()
{
    Label = "Select date",
    Data = "storeId=12345",
    Mode = ActionModeType.Datetime,
    Initial = "2017-12-25t00:00",
    Max = "2018-01-24t23:59",
    Min = "2017-12-25t00:00"
};
```
# [Camera action](https://developers.line.biz/en/reference/messaging-api/#camera-action)
* example
```json
{
  "type": "camera",
  "label": "Camera"
}
```
* implement
```csharp
IAction action = new CameraAction()
{
    Label = "Camera"
};
```
# [Camera roll action](https://developers.line.biz/en/reference/messaging-api/#camera-roll-action)
* example
```json
{
  "type": "cameraRoll",
  "label": "Camera roll"
}
```
* implement
```csharp
IAction action = new CameraRollAction()
{
    Label = "Camera roll"
};
```
# [Location action](https://developers.line.biz/en/reference/messaging-api/#location-action)
* example
```json
{
  "type": "location",
  "label": "Location"
}
```
* implement
```csharp
IAction action = new LocationAction()
{
    Label = "Location"
};
```

# [Rich menu switch action](https://developers.line.biz/en/reference/messaging-api/#richmenu-switch-action)
* example
```json
{
  "type": "richmenuswitch",
  "richMenuAliasId": "richmenu-alias-b",
  "data": "richmenu-changed-to-b"
}
```
* implement
```csharp
IAction action = new RichMenuSwitchAction()
{
    RichMenuAliasId = "richmenu-alias-b",
    Data = "richmenu-changed-to-b"
};
```
