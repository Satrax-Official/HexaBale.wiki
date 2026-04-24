# Getting Started

## Prerequisites

- .NET 8.0 or later
- A Bale bot token. Get one from [Bale Bot Father](https://t.me/BotFather) on Telegram.

## Installation

### .NET CLI
```bash
dotnet add package HexaBale
```
### Package Manager Console
```bash
Install-Package HexaBale
```
## Create a Bot Client

```csharp
using HexaBale;

var bot = new BaleBotClient("YOUR_BOT_TOKEN");
```
## Send Your First Message

```csharp
await bot.SendMessageAsync("CHAT_ID_OR_USERNAME", "Hello from HexaBale");
```
## Receive Messages (Polling)

```csharp
bot.OnMessage += async (sender, args) =>
{
    var receivedText = args.Message.Text;
    var chatId = args.Message.Chat.Id;

    await bot.SendMessageAsync(chatId, $"You said: {receivedText}");
};

await bot.StartReceivingAsync();

Console.WriteLine("Bot is running. Press any key to stop.");
Console.ReadKey();

await bot.StopReceivingAsync();
```
## Get Bot Information

```csharp
var botInfo = await bot.GetMeAsync();
Console.WriteLine($"Logged in as: {botInfo.FirstName} (@{botInfo.Username})");
```
## Complete Minimal Example

```csharp
using HexaBale;

var bot = new BaleBotClient("YOUR_BOT_TOKEN");

var me = await bot.GetMeAsync();
Console.WriteLine($"Bot started: {me.FirstName}");

bot.OnMessage += async (sender, args) =>
{
    if (args.Message.Text == "/start")
        await bot.SendMessageAsync(args.Message.Chat.Id, "Welcome to HexaBale!");
    else
        await bot.SendMessageAsync(args.Message.Chat.Id, $"Echo: {args.Message.Text}");
};

await bot.StartReceivingAsync();
Console.ReadKey();
await bot.StopReceivingAsync();
```
## Next Steps

- Read the [API Reference](API-Reference) for all available methods
- See the [Examples](Examples) page for common use cases
- Check [Models](Models) and [Enums](Enums) for object structures

## Troubleshooting

### "Bot token is invalid"

Make sure you are using the correct token from Bot Father.

### No messages received

Verify your bot is an admin in the chat/channel you are testing with.

### Timeout errors

Check your network connection and firewall settings.
