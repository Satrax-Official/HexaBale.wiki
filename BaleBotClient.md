# BaleBotClient

Main client class for Bale Messenger Bot API.

## Namespace

```csharp
using HexaBale.Core;
```
## Constructor

```csharp
public HexaBaleClient(string token, HexaBaleOptions? options = null, HttpClient? httpClient = null)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| token | string | Bot token from @BotFather on Bale |
| options | HexaBaleOptions? | Optional configuration options |
| httpClient | HttpClient? | Optional custom HttpClient instance |

### Example

```csharp
var client = new HexaBaleClient("YOUR_BOT_TOKEN");
```
---

## Core Methods

### GetMeAsync

Returns basic information about the bot.

```csharp
public Task<BleUser?> GetMeAsync(CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| cancellationToken | CancellationToken | Optional cancellation token |

| Returns | Type |
|---------|------|
| Success | BleUser? |

### Example

```csharp
var me = await client.GetMeAsync();
Console.WriteLine($"Bot name: {me.FirstName}");
```
---

### SendMessageAsync

Sends a text message to a chat.

```csharp
public Task<BleMessage?> SendMessageAsync(
    long chatId,
    string text,
    BleParseMode? parseMode = null,
    int? replyToMessageId = null,
    bool disableNotification = false,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| text | string | Text of the message to be sent |
| parseMode | BleParseMode? | Mode for parsing entities |
| replyToMessageId | int? | Identifier of the message to reply to |
| disableNotification | bool | Sends the message silently |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
var message = await client.SendMessageAsync(123456789, "Hello World");
```
---

### SendPhotoAsync

Sends a photo to a chat.

```csharp
public Task<BleMessage?> SendPhotoAsync(
    long chatId,
    string photo,
    string? caption = null,
    BleParseMode? parseMode = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| photo | string | File ID or URL of the photo |
| caption | string? | Photo caption (0-1024 characters) |
| parseMode | BleParseMode? | Mode for parsing entities in the caption |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.SendPhotoAsync(123456789, "https://example.com/photo.jpg", caption: "My photo");
```
---

### SendDocumentAsync

Sends a document to a chat.

```csharp
public Task<BleMessage?> SendDocumentAsync(
    long chatId,
    string document,
    string? caption = null,
    BleParseMode? parseMode = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| document | string | File ID or URL of the document |
| caption | string? | Document caption (0-1024 characters) |
| parseMode | BleParseMode? | Mode for parsing entities in the caption |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.SendDocumentAsync(123456789, "https://example.com/document.pdf", caption: "PDF file");
```
---

### SendVideoAsync

Sends a video to a chat.

```csharp
public Task<BleMessage?> SendVideoAsync(
    long chatId,
    string video,
    string? caption = null,
    BleParseMode? parseMode = null,
    int? duration = null,
    int? width = null,
    int? height = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| video | string | File ID or URL of the video |
| caption | string? | Video caption (0-1024 characters) |
| parseMode | BleParseMode? | Mode for parsing entities in the caption |
| duration | int? | Duration of the video in seconds |
| width | int? | Video width |
| height | int? | Video height |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.SendVideoAsync(123456789, "https://example.com/video.mp4", caption: "My video");
```
---

### SendAudioAsync

Sends an audio file to a chat.

```csharp
public Task<BleMessage?> SendAudioAsync(
    long chatId,
    string audio,
    string? caption = null,
    BleParseMode? parseMode = null,
    int? duration = null,
    string? performer = null,
    string? title = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| audio | string | File ID or URL of the audio |
| caption | string? | Audio caption (0-1024 characters) |
| parseMode | BleParseMode? | Mode for parsing entities in the caption |
| duration | int? | Duration of the audio in seconds |
| performer | string? | Performer of the audio |
| title | string? | Title of the audio |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.SendAudioAsync(123456789, "https://example.com/song.mp3", performer: "Artist", title: "Song Title");
```
---

### SendVoiceAsync

Sends a voice message to a chat.

```csharp
public Task<BleMessage?> SendVoiceAsync(
    long chatId,
    string voice,
    string? caption = null,
    BleParseMode? parseMode = null,
    int? duration = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| voice | string | File ID or URL of the voice message |
| caption | string? | Voice message caption (0-1024 characters) |
| parseMode | BleParseMode? | Mode for parsing entities in the caption |
| duration | int? | Duration of the voice message in seconds |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.SendVoiceAsync(123456789, "https://example.com/voice.ogg");
```
---

### SendAnimationAsync

Sends an animation (GIF) to a chat.

```csharp
public Task<BleMessage?> SendAnimationAsync(
    long chatId,
    string animation,
    string? caption = null,
    BleParseMode? parseMode = null,
    int? duration = null,
    int? width = null,
    int? height = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| animation | string | File ID or URL of the animation |
| caption | string? | Animation caption (0-1024 characters) |
| parseMode | BleParseMode? | Mode for parsing entities in the caption |
| duration | int? | Duration of the animation in seconds |
| width | int? | Animation width |
| height | int? | Animation height |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.SendAnimationAsync(123456789, "https://example.com/animation.gif");
```
---

### SendMediaGroupAsync

Sends a media group (album) containing photos and videos.

```csharp
public Task<List<BleMessage>?> SendMediaGroupAsync(
    string chatId,
    List<BleInputMedia> media,
    bool disableNotification = false,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | string | Target chat ID or username |
| media | List<BleInputMedia> | List of photos and videos to send |
| disableNotification | bool | Send silently |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
var media = new List<BleInputMedia>
{
    BleInputMedia.Photo("https://example.com/photo1.jpg", "First photo"),
    BleInputMedia.Photo("https://example.com/photo2.jpg", "Second photo"),
    BleInputMedia.Video("https://example.com/video.mp4", "Video caption")
};

var messages = await client.SendMediaGroupAsync("123456789", media);
```
---

### SendMessageWithKeyboardAsync

Sends a message with an inline keyboard.

```csharp
public Task<BleMessage?> SendMessageWithKeyboardAsync(
    long chatId,
    string text,
    BleInlineKeyboardMarkup replyMarkup,
    BleParseMode? parseMode = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| text | string | Text of the message |
| replyMarkup | BleInlineKeyboardMarkup | Inline keyboard markup |
| parseMode | BleParseMode? | Mode for parsing entities |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
var keyboard = new BleInlineKeyboardMarkup(new[]
{
    new[] { BleInlineKeyboardButton.WithCallbackData("Click me", "button_data") }
});

await client.SendMessageWithKeyboardAsync(123456789, "Choose an option:", keyboard);
```
---

## Update Methods

### GetUpdatesAsync

Gets updates using long polling.

```csharp
public Task<List<BleUpdate>> GetUpdatesAsync(
    int offset = 0,
    int limit = 100,
    int timeout = 30,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| offset | int | Identifier of the first update to be returned |
| limit | int | Limits the number of updates to be retrieved |
| timeout | int | Timeout in seconds for long polling |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
var updates = await client.GetUpdatesAsync(offset: 0, limit: 50);
foreach (var update in updates)
{
    Console.WriteLine($"Update ID: {update.Id}");
}
```
---

### SetWebhookAsync

Sets a webhook URL.

```csharp
public Task<bool> SetWebhookAsync(
    string url,
    int? maxConnections = null,
    List<string>? allowedUpdates = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| url | string | HTTPS URL to send updates to |
| maxConnections | int? | Maximum number of simultaneous connections |
| allowedUpdates | List<string>? | List of update types to receive |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.SetWebhookAsync("https://yourdomain.com/webhook");
```
---

### DeleteWebhookAsync

Deletes the webhook.

```csharp
public Task<bool> DeleteWebhookAsync(CancellationToken cancellationToken = default)
```
### Example

```csharp
await client.DeleteWebhookAsync();
```
---

### GetWebhookInfoAsync

Gets current webhook information.

```csharp
public Task<BleWebhookInfo?> GetWebhookInfoAsync(CancellationToken cancellationToken = default)
```
### Example

```csharp
var webhookInfo = await client.GetWebhookInfoAsync();
Console.WriteLine($"Webhook URL: {webhookInfo?.Url}");
```
---

## Chat Management Methods

### GetChatMemberAsync

Gets information about a chat member.

```csharp
public Task<BleChatMember?> GetChatMemberAsync(
    long chatId,
    long userId,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| userId | long | Unique identifier of the target user |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
var member = await client.GetChatMemberAsync(123456789, 987654321);
if (member?.Status == BleChatMemberStatus.Member)
{
    Console.WriteLine("User is a member");
}
```
---

## Callback Query Methods

### AnswerCallbackQueryAsync

Answers a callback query (button click).

```csharp
public Task<bool> AnswerCallbackQueryAsync(
    string callbackQueryId,
    string? text = null,
    bool showAlert = false,
    string? url = null,
    int? cacheTime = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| callbackQueryId | string | Unique identifier for the query to answer |
| text | string? | Text of the notification (0-200 characters) |
| showAlert | bool | If true, an alert will be shown |
| url | string? | URL to be opened by the user's client |
| cacheTime | int? | Maximum time in seconds to cache the result |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.AnswerCallbackQueryAsync("query_id", "You clicked the button!");
```
---

## Message Editing Methods

### EditMessageTextAsync

Edits the text of a message.

```csharp
public Task<BleMessage?> EditMessageTextAsync(
    long chatId,
    int messageId,
    string text,
    BleParseMode? parseMode = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| messageId | int | Identifier of the message to edit |
| text | string | New text of the message |
| parseMode | BleParseMode? | Mode for parsing entities |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.EditMessageTextAsync(123456789, 42, "Updated message text");
```
---

### EditMessageReplyMarkupAsync

Edits the reply markup (buttons) of a message.

```csharp
public Task<bool> EditMessageReplyMarkupAsync(
    long chatId,
    int messageId,
    BleInlineKeyboardMarkup? replyMarkup = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| messageId | int | Identifier of the message to edit |
| replyMarkup | BleInlineKeyboardMarkup? | New inline keyboard markup |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.EditMessageReplyMarkupAsync(123456789, 42, newKeyboard);
```
---

## Message Action Methods

### DeleteMessageAsync

Deletes a message.

```csharp
public Task<bool> DeleteMessageAsync(
    long chatId,
    int messageId,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| messageId | int | Identifier of the message to delete |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
await client.DeleteMessageAsync(123456789, 42);
```
---

### ForwardMessageAsync

Forwards a message to another chat.

```csharp
public Task<BleMessage?> ForwardMessageAsync(
    long chatId,
    long fromChatId,
    int messageId,
    bool disableNotification = false,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| fromChatId | long | Unique identifier for the source chat |
| messageId | int | Message identifier to forward |
| disableNotification | bool | Sends the message silently |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
var forwarded = await client.ForwardMessageAsync(123456789, 987654321, 42);
```
---

### CopyMessageAsync

Copies a message to another chat.

```csharp
public Task<BleMessage?> CopyMessageAsync(
    long chatId,
    long fromChatId,
    int messageId,
    string? caption = null,
    BleParseMode? parseMode = null,
    CancellationToken cancellationToken = default)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| chatId | long | Unique identifier for the target chat |
| fromChatId | long | Unique identifier for the source chat |
| messageId | int | Message identifier to copy |
| caption | string? | New caption for the copied message |
| parseMode | BleParseMode? | Mode for parsing entities in the caption |
| cancellationToken | CancellationToken | Optional cancellation token |

### Example

```csharp
var copied = await client.CopyMessageAsync(123456789, 987654321, 42, caption: "Copied message");
```
---

## Remarks

- The bot must be an admin in the chat to call `GetChatMemberAsync` on other users
- All methods support cancellation tokens for better control over long-running operations
- Webhook URL must be HTTPS
