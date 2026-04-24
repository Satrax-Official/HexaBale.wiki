# Examples

Complete code examples for common HexaBale scenarios.

---

## Prerequisites

All examples assume you have:

```csharp
using HexaBale;
using HexaBale.Core;
using HexaBale.Models;
using HexaBale.Enums;
using HexaBale.Extensions;

var client = new HexaBaleClient("YOUR_BOT_TOKEN");
```
---

## 1. Echo Bot

Simple bot that echoes any message back to the sender.

```csharp
client.OnMessage += async (sender, args) =>
{
    var message = args.Message;
    var chatId = message.Chat.Id;
    var text = message.Text;

    if (!string.IsNullOrEmpty(text))
    {
        await client.SendMessageAsync(chatId, $"Echo: {text}");
    }
};

await client.StartReceivingAsync();

Console.WriteLine("Bot is running. Press any key to stop.");
Console.ReadKey();

await client.StopReceivingAsync();
```
---

## 2. Command Handler

Bot that responds to /start, /help, and /info commands.

```csharp
client.OnMessage += async (sender, args) =>
{
    var message = args.Message;
    var chatId = message.Chat.Id;
    var text = message.Text;

    if (string.IsNullOrEmpty(text)) return;

    if (text.StartsWith("/"))
    {
        var command = text.Split(' ')[0].ToLower();

        switch (command)
        {
            case "/start":
                await client.SendMessageAsync(chatId, "Welcome to HexaBale Bot! 🎉");
                break;

            case "/help":
                await client.SendMessageAsync(chatId, "Available commands:\n/start - Welcome\n/help - This message\n/info - Bot info");
                break;

            case "/info":
                var me = await client.GetMeAsync();
                await client.SendMessageAsync(chatId, $"Bot: {me.FirstName}\nID: {me.Id}");
                break;

            default:
                await client.SendMessageAsync(chatId, $"Unknown command: {command}");
                break;
        }
    }
};

await client.StartReceivingAsync();
```
---

## 3. Inline Keyboard

Send a message with interactive buttons.

```csharp
var keyboard = new BleInlineKeyboardMarkup()
    .AddCallbackButton("Yes ✅", "yes")
    .AddCallbackButton("No ❌", "no")
    .NewRow()
    .AddUrlButton("Visit Website", "https://example.com");

await client.SendMessageWithKeyboardAsync(chatId, "Do you like HexaBale?", keyboard);

// Handle callback queries
client.OnCallbackQuery += async (sender, args) =>
{
    var query = args.CallbackQuery;
    var data = query.Data;
    var messageId = query.Message.MessageId;

    if (data == "yes")
    {
        await client.EditMessageTextAsync(query.Message.Chat.Id, messageId, "Thanks for your feedback! ✅");
    }
    else if (data == "no")
    {
        await client.EditMessageTextAsync(query.Message.Chat.Id, messageId, "Sorry to hear that 😢");
    }

    await client.AnswerCallbackQueryAsync(query.Id, "You selected " + data);
};
```
---

## 4. Send Media Group (Album)

Send multiple photos and videos as an album.

```csharp
var media = new List<BleInputMedia>
{
    BleInputMedia.Photo("https://example.com/photo1.jpg", "First photo"),
    BleInputMedia.Photo("https://example.com/photo2.jpg", "Second photo"),
    BleInputMedia.Video("https://example.com/video.mp4", "Check this video")
};

var messages = await client.SendMediaGroupAsync(chatId, media);

Console.WriteLine($"Sent {messages.Count} media messages");
```
---

## 5. Check If User Joined Channel

Verify if a user is a member of your channel before granting access.

```csharp
public async Task<bool> IsUserMemberOfChannel(string channelUsername, long userId)
{
    try
    {
        var member = await client.GetChatMemberAsync(channelUsername, userId);
        return member.Status == BleChatMemberStatus.Member ||
               member.Status == BleChatMemberStatus.Administrator ||
               member.Status == BleChatMemberStatus.Creator;
    }
    catch (BleApiException)
    {
        return false;
    }
}

// Usage
client.OnMessage += async (sender, args) =>
{
    var userId = args.Message.From.Id;
    var chatId = args.Message.Chat.Id;

    if (await IsUserMemberOfChannel("@my_channel", userId))
    {
        await client.SendMessageAsync(chatId, "✅ Access granted!");
    }
    else
    {
        await client.SendMessageAsync(chatId, "❌ Please join @my_channel first to use this bot.");
    }
};
```
---

## 6. File Download

Download a file using its file_id.

```csharp
public async Task<byte[]> DownloadFileAsync(string fileId)
{
    var file = await client.GetFileAsync(fileId);
    var fileUrl = $"https://api.bale.ai/file/bot{token}/{file.FilePath}";

    using var httpClient = new HttpClient();
    return await httpClient.GetByteArrayAsync(fileUrl);
}

// Usage with message
client.OnMessage += async (sender, args) =>
{
    var message = args.Message;
    var fileId = message.GetFileId();

    if (fileId != null)
    {
        var fileData = await DownloadFileAsync(fileId);
        Console.WriteLine($"Downloaded {fileData.Length} bytes");
        await client.SendMessageAsync(message.Chat.Id, $"File downloaded! Size: {fileData.Length} bytes");
    }
};
```
---

## 7. Inline Query Handler (Inline Mode)

Handle inline queries from users typing @yourbot in any chat.

```csharp
client.OnInlineQuery += async (sender, args) =>
{
    var query = args.InlineQuery;
    var queryText = query.Query;

    var results = new List<BleInlineQueryResult>();

    if (string.IsNullOrEmpty(queryText))
    {
        results.Add(new BleInlineQueryResultArticle
        {
            Id = "1",
            Title = "Type something",
            InputMessageContent = new BleInputTextMessageContent
            {
                MessageText = "Send me a query to search!"
            }
        });
    }
    else
    {
        results.Add(new BleInlineQueryResultArticle
        {
            Id = "1",
            Title = $"Search: {queryText}",
            InputMessageContent = new BleInputTextMessageContent
            {
                MessageText = $"You searched for: {queryText}"
            }
        });
    }

    await client.AnswerInlineQueryAsync(query.Id, results);
};
```
---

## 8. Polling with GetUpdates

Alternative to webhooks using polling.

```csharp
int lastUpdateId = 0;

while (true)
{
    var updates = await client.GetUpdatesAsync(offset: lastUpdateId + 1, timeout: 30);

    foreach (var update in updates)
    {
        Console.WriteLine($"Update ID: {update.UpdateId}");

        if (update.Message != null)
        {
            var msg = update.Message;
            Console.WriteLine($"Message from {msg.From.Username}: {msg.Text}");
        }

        lastUpdateId = update.UpdateId;
    }

    await Task.Delay(100);
}
```
---

## 9. Webhook Setup (ASP.NET Core)

Set up a webhook in an ASP.NET Core application.

```csharp
// Program.cs
var app = builder.Build();

app.MapPost("/webhook", async (HttpContext context, HexaBaleClient client) =>
{
    var json = await new StreamReader(context.Request.Body).ReadToEndAsync();
    var update = JsonSerializer.Deserialize<BleUpdate>(json);

    if (update?.Message != null)
    {
        var chatId = update.Message.Chat.Id;
        await client.SendMessageAsync(chatId, "Received via webhook!");
    }

    return Results.Ok();
});

await client.SetWebhookAsync("https://yourdomain.com/webhook");

app.Run();
```
---

## 10. Error Handling with Retry

Implement robust error handling for production.

```csharp
public async Task SendMessageWithRetryAsync(long chatId, string text, int maxRetries = 3)
{
    int attempt = 0;

    while (attempt < maxRetries)
    {
        try
        {
            await client.SendMessageAsync(chatId, text);
            return;
        }
        catch (BleRateLimitException ex)
        {
            attempt++;
            var waitTime = ex.RetryAfterSeconds * 1000;
            Console.WriteLine($"Rate limited. Retry {attempt}/{maxRetries} after {ex.RetryAfterSeconds}s");
            await Task.Delay(waitTime);
        }
        catch (BleServiceUnavailableException)
        {
            attempt++;
            Console.WriteLine($"Service unavailable. Retry {attempt}/{maxRetries}");
            await Task.Delay(2000);
        }
        catch (BleApiException ex)
        {
            Console.WriteLine($"API error: {ex.Message}");
            throw;
        }
    }

    throw new Exception($"Failed to send message after {maxRetries} retries");
}
```
---

## 11. Edit Message After Sending

Send a message and edit it later.

```csharp
// Send initial message
var message = await client.SendMessageAsync(chatId, "Loading...");

// Simulate work
await Task.Delay(2000);

// Edit the message
await client.EditMessageTextAsync(chatId, message.MessageId, "Task completed! ✅");
```
---

## 12. Delete Message After Delay

Send a temporary message that auto-deletes.

```csharp
var message = await client.SendMessageAsync(chatId, "This message will self-destruct in 5 seconds!");

await Task.Delay(5000);
await client.DeleteMessageAsync(chatId, message.MessageId);
```
---

## 13. Send Formatted Text (HTML)

Use HTML formatting for rich text.

```csharp
var htmlText = @"
<b>Bold text</b>
<i>Italic text</i>
<a href='https://example.com'>Clickable link</a>
<code>inline code</code>
<pre>preformatted code block</pre>
";

await client.SendMessageAsync(chatId, htmlText, parseMode: BleParseMode.Html);
```
---

## 14. Send Formatted Text (MarkdownV2)

Use MarkdownV2 formatting for rich text.

```csharp
var markdownText = @"
*bold text*
_italic text_
[clickable link](https://example.com)
`inline code`
```preformatted code block```
";

await client.SendMessageAsync(chatId, markdownText, parseMode: BleParseMode.MarkdownV2);
```
---

## 15. Complete Bot with Multiple Features

A fully functional bot combining multiple features.

```csharp
using HexaBale;
using HexaBale.Core;
using HexaBale.Models;
using HexaBale.Enums;

var client = new HexaBaleClient("YOUR_BOT_TOKEN");

// Handle messages
client.OnMessage += async (sender, args) =>
{
    var msg = args.Message;
    var chatId = msg.Chat.Id;
    var text = msg.Text;

    if (string.IsNullOrEmpty(text)) return;

    // Command handling
    if (text == "/start")
    {
        var keyboard = new BleInlineKeyboardMarkup()
            .AddCallbackButton("Help", "help")
            .AddUrlButton("GitHub", "https://github.com/Satrax-Official/HexaBale");

        await client.SendMessageWithKeyboardAsync(chatId, "Welcome to HexaBale Bot!", keyboard);
    }
    else if (text == "/info")
    {
        var me = await client.GetMeAsync();
        await client.SendMessageAsync(chatId, $"🤖 Bot: {me.FirstName}\n📦 Version: 1.1.0");
    }
    else if (text.StartsWith("/echo "))
    {
        var echoText = text.Substring(6);
        await client.SendMessageAsync(chatId, $"🔊 Echo: {echoText}");
    }
    else
    {
        await client.SendMessageAsync(chatId, $"You said: {text}. Use /help for commands.");
    }
};

// Handle callback queries
client.OnCallbackQuery += async (sender, args) =>
{
    var query = args.CallbackQuery;
    var data = query.Data;

    await client.AnswerCallbackQueryAsync(query.Id, $"You clicked: {data}");

    if (data == "help")
    {
        await client.SendMessageAsync(query.Message.Chat.Id, "Available commands:\n/start - Start\n/info - Bot info\n/echo <text> - Echo message");
    }
};

// Start the bot
await client.StartReceivingAsync();

Console.WriteLine("Bot is running. Press any key to stop.");
Console.ReadKey();

await client.StopReceivingAsync();
```
---

## Summary Table

| Example | Use Case |
|---------|----------|
| Echo Bot | Basic message handling |
| Command Handler | Bot commands |
| Inline Keyboard | Interactive buttons |
| Media Group | Send albums |
| Check User in Channel | Access control |
| File Download | Get media files |
| Inline Query | Inline mode |
| Polling | Without webhooks |
| Webhook | ASP.NET Core |
| Error Handling | Production robust code |
| Edit Message | Update existing messages |
| Delete Message | Auto-cleanup |
| HTML Formatting | Rich text |
| MarkdownV2 Formatting | Rich text |
| Complete Bot | Full featured example |
