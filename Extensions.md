# Extensions

HexaBale provides extension methods to simplify common operations.

---

## BleChatExtensions

Extension methods for `BleChat` objects.

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `IsPrivate(this BleChat chat)` | `bool` | Checks if the chat is a private chat |
| `IsGroup(this BleChat chat)` | `bool` | Checks if the chat is a group or supergroup |
| `IsChannel(this BleChat chat)` | `bool` | Checks if the chat is a channel |
| `GetDisplayName(this BleChat chat)` | `string` | Gets display name (title, username, or ID) |

### Example

```csharp
if (chat.IsGroup())
{
    Console.WriteLine($"Group name: {chat.GetDisplayName()}");
}
else if (chat.IsPrivate())
{
    Console.WriteLine($"Private chat with: {chat.GetDisplayName()}");
}
```
---

## BleMessageExtensions

Extension methods for `BleMessage` objects.

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `GetMessageType(this BleMessage message)` | `BleMessageType` | Gets type based on content |
| `HasMedia(this BleMessage message)` | `bool` | Checks if message contains any media |
| `GetFileId(this BleMessage message)` | `string?` | Extracts file ID from media |
| `GetFileSize(this BleMessage message)` | `long?` | Extracts file size in bytes |
| `GetFileName(this BleMessage message)` | `string?` | Extracts or generates file name |
| `GetDisplayText(this BleMessage message)` | `string?` | Gets text or caption |
| `IsPartOfAlbum(this BleMessage message)` | `bool` | Checks if message is in a media group |
| `IsReply(this BleMessage message)` | `bool` | Checks if message is a reply |
| `GetChatId(this BleMessage message)` | `long?` | Gets the chat ID |
| `GetUserId(this BleMessage message)` | `long?` | Gets the sender's user ID |

### Example

```csharp
var message = update.Message;

if (message.HasMedia())
{
    var fileId = message.GetFileId();
    Console.WriteLine($"File ID: {fileId}");
}

switch (message.GetMessageType())
{
    case BleMessageType.Text:
        Console.WriteLine($"Text: {message.GetDisplayText()}");
        break;
    case BleMessageType.Photo:
        Console.WriteLine("Photo received");
        break;
}
```
---

## BleUpdateExtensions

Extension methods for `BleUpdate` objects.

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `GetUpdateType(this BleUpdate update)` | `BleUpdateType` | Gets the update type |
| `GetChatId(this BleUpdate update)` | `long?` | Extracts chat ID from update |
| `GetUserId(this BleUpdate update)` | `long?` | Extracts user ID from update |
| `GetMessageText(this BleUpdate update)` | `string?` | Extracts message text |
| `IsCallbackQuery(this BleUpdate update)` | `bool` | Checks if update is callback query |
| `HasMessage(this BleUpdate update)` | `bool` | Checks if update contains a message |
| `IsChannelPost(this BleUpdate update)` | `bool` | Checks if update is a channel post |
| `GetMessage(this BleUpdate update)` | `BleMessage?` | Extracts message object |

### Example

```csharp
switch (update.GetUpdateType())
{
    case BleUpdateType.Message:
        var msg = update.GetMessage();
        Console.WriteLine($"Message from {update.GetUserId()}: {msg?.Text}");
        break;
    case BleUpdateType.CallbackQuery:
        Console.WriteLine($"Callback data: {update.GetMessageText()}");
        await client.AnswerCallbackQueryAsync(update.CallbackQuery!.Id);
        break;
}
```
---

## BleInlineKeyboardExtensions

Fluent extension methods for building inline keyboards.

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `AddCallbackButton(keyboard, text, callbackData)` | `BleInlineKeyboardMarkup` | Adds callback button |
| `AddUrlButton(keyboard, text, url)` | `BleInlineKeyboardMarkup` | Adds URL button |
| `AddWebAppButton(keyboard, text, webAppUrl)` | `BleInlineKeyboardMarkup` | Adds Web App button |
| `AddLoginButton(keyboard, text, loginUrl, botUsername)` | `BleInlineKeyboardMarkup` | Adds login button |
| `AddCopyButton(keyboard, text, copyText)` | `BleInlineKeyboardMarkup` | Adds copy text button |
| `NewRow(keyboard)` | `BleInlineKeyboardMarkup` | Starts a new row |
| `SingleButton(text, callbackData)` | `BleInlineKeyboardMarkup` | Creates keyboard with one button |
| `RowButtons(params (string Text, string CallbackData)[] buttons)` | `BleInlineKeyboardMarkup` | Creates row of callback buttons |
| `RowUrlButtons(params (string Text, string Url)[] buttons)` | `BleInlineKeyboardMarkup` | Creates row of URL buttons |

### Example

```csharp
// Fluent builder
var keyboard = new BleInlineKeyboardMarkup()
    .AddCallbackButton("Yes", "yes")
    .AddCallbackButton("No", "no")
    .NewRow()
    .AddUrlButton("Google", "https://google.com");

// One-row helper
var simple = BleInlineKeyboardMarkup.RowButtons(
    ("Option 1", "opt1"),
    ("Option 2", "opt2")
);

await client.SendMessageWithKeyboardAsync(chatId, "Choose:", keyboard);
```
---

## BleStringExtensions

String manipulation utilities for message formatting.

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `EscapeMarkdownV2(this string text)` | `string` | Escapes special chars for MarkdownV2 |
| `EscapeHtml(this string text)` | `string` | Escapes special chars for HTML |
| `ApplyParseMode(this string text, BleParseMode parseMode)` | `string` | Applies escaping based on parse mode |
| `ToUserMention(this string username, string displayName, BleParseMode parseMode)` | `string` | Creates a user mention link |
| `ToChannelLink(this string channelUsername, string displayName, BleParseMode parseMode)` | `string` | Creates a channel link |
| `Truncate(this string text, int maxLength)` | `string` | Truncates text with ellipsis |

### Example

```csharp
// Escape user input for MarkdownV2
string userInput = "Hello (world)!";
string safe = userInput.EscapeMarkdownV2();
// Result: "Hello \(world\)\!"

// Create a mention
string mention = "john_doe".ToUserMention("John", BleParseMode.Html);
// Result: "<a href=\"https://t.me/john_doe\">John</a>"

// Truncate long text
string longText = "This is a very long message...";
string short = longText.Truncate(20);
// Result: "This is a very..."
```
---

## BleExtensions

Dependency injection registration methods for ASP.NET Core.

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `AddHexaBale(services, token)` | `HexaBaleBuilder` | Adds client with token |
| `AddHexaBale(services, token, configureOptions)` | `HexaBaleBuilder` | Adds client with options |
| `AddHexaBale(services, tokenFactory)` | `HexaBaleBuilder` | Adds client with token factory |
| `AddHexaBale(services, tokenFactory, configureOptions)` | `HexaBaleBuilder` | Adds client with factory and options |

### Example

```csharp
// Program.cs

// Simple registration
builder.Services.AddHexaBale("YOUR_BOT_TOKEN");

// With options
builder.Services.AddHexaBale("YOUR_BOT_TOKEN", options =>
{
    options.TimeoutSeconds = 60;
});

// From configuration
builder.Services.AddHexaBale(sp => 
    sp.GetRequiredService<IConfiguration>()["BotToken"]);

// Usage in your service
public class MyBotService
{
    private readonly HexaBaleClient _client;
    
    public MyBotService(HexaBaleClient client)
    {
        _client = client;
    }
}
```
---

## HexaBaleBuilder

Fluent builder returned by `AddHexaBale` for additional configuration.

### Methods

| Method | Description |
|--------|-------------|
| `ConfigureOptions(Action<HexaBaleOptions> configureOptions)` | Configures options |
| `AddHttpMessageHandler<T>()` | Adds custom HTTP handler |

### Example

```csharp
builder.Services.AddHexaBale("TOKEN")
    .ConfigureOptions(options => options.TimeoutSeconds = 60);
```
---

## Summary Table

| Extension Class | Purpose |
|----------------|---------|
| BleChatExtensions | Chat type checking and display names |
| BleMessageExtensions | Message content analysis and extraction |
| BleUpdateExtensions | Update type detection and data extraction |
| BleInlineKeyboardExtensions | Fluent keyboard building |
| BleStringExtensions | Text escaping and formatting |
| BleExtensions | DI registration for ASP.NET Core |
