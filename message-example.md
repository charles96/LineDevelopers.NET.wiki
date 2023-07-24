# [Text message](https://developers.line.biz/en/reference/messaging-api/#text-message)
* example
```json
// Text message example
{
    "type": "text",
    "text": "Hello, world"
}

// Text message example with LINE emoji
{
    "type": "text",
    "text": "$ LINE emoji $",
    "emojis": [
      {
        "index": 0,
        "productId": "5ac1bfd5040ab15980c9b435",
        "emojiId": "001"
      },
      {
        "index": 13,
        "productId": "5ac1bfd5040ab15980c9b435",
        "emojiId": "002"
      }
    ]
}
```
* implement
```csharp
IMessage message1 = new TextMessage()
{
    Text = "Hello, World",
};

IMessage message2 = new TextMessage()
{
    Text = "$ LINE emoji $",
    Emojis = new List<Emoji>()
    { 
        new Emoji()
        { 
            Index = 0,
            ProductId = "5ac1bfd5040ab15980c9b435",
            EmojiId = "001"
        },
        new Emoji()
        {
            Index = 13,
            ProductId = "5ac1bfd5040ab15980c9b435",
            EmojiId = "002"
        }
    }
};
```

# [Sticker message](https://developers.line.biz/en/reference/messaging-api/#sticker-message)
* example
```json
{
  "type": "sticker",
  "packageId": "446",
  "stickerId": "1988"
}
```
* implement
```csharp
IMessage message = new StickerMessage()
{
    PackageId = "446",
    StickerId = "1988"
};
```
# [Image message](https://developers.line.biz/en/reference/messaging-api/#image-message)
* example
```json
{
  "type": "image",
  "originalContentUrl": "https://example.com/original.jpg",
  "previewImageUrl": "https://example.com/preview.jpg"
}
```
* implement
```csharp
IMessage message = new ImageMessage()
{
    OriginalContentUrl = "https://example.com/original.jpg",
    PreviewImageUrl = "https://example.com/preview.jpg"
};
```
