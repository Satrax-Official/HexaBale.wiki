# HexaBale

Unofficial Bale Messenger Bot API client for .NET 8+.

---

## Installation

### .NET CLI
```bash
dotnet add package HexaBale
```
### Package Manager Console
```bash
Install-Package HexaBale
```
---

## Basic Usage

```csharp
using HexaBale;

var bot = new BaleBotClient("YOUR_BOT_TOKEN");
var me = await bot.GetMeAsync();
await bot.SendMessageAsync("chat_id", "Hello");
```
---

## Error Handling

```csharp
try
{
    await bot.SendMessageAsync("invalid_chat", "text");
}
catch (BaleApiException ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```
```
---

## Requirements

- .NET 8.0+
- Bale Bot Token

---

## Links

- NuGet: https://www.nuget.org/packages/HexaBale
- GitHub: https://github.com/Satrax-Official/HexaBale
- Issues: https://github.com/Satrax-Official/HexaBale/issues

---

## License

MIT