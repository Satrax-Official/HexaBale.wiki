# Enums

HexaBale provides strongly-typed enums for all Bale API parameters and responses.

---

## BleParseMode

Represents the parsing mode for message text formatting.

| Value | JSON Value | Description |
|-------|------------|-------------|
| Html | `HTML` | HTML formatting tags for message styling |
| MarkdownV2 | `MarkdownV2` | MarkdownV2 formatting with escaped special characters |
| Markdown | `Markdown` | Legacy Markdown formatting (deprecated) |

### HTML Supported Tags

```html
<b>bold</b>
<i>italic</i>
<a href="https://example.com">link</a>
<code>inline code</code>
<pre>preformatted text</pre>
```
### MarkdownV2 Formatting

```markdown
*bold*
_italic_
[link](https://example.com)
`inline code`
```preformatted text```
```
---

## BleChatType

Represents the type of a chat in Bale Messenger.

| Value | JSON Value | Description |
|-------|------------|-------------|
| Private | `private` | Private chat between a single user and the bot |
| Group | `group` | Basic group chat with multiple participants |
| Supergroup | `supergroup` | Supergroup chat with advanced features |
| Channel | `channel` | Channel chat for broadcasting messages |

---

## BleChatMemberStatus

Represents the status of a user in a chat or channel.

| Value | JSON Value | Description |
|-------|------------|-------------|
| Creator | `creator` | User is the creator/owner of the chat |
| Administrator | `administrator` | User is an administrator with special privileges |
| Member | `member` | User is a regular member of the chat |
| Restricted | `restricted` | User has restricted permissions |
| Left | `left` | User has left the chat voluntarily |
| Kicked | `kicked` | User was kicked or banned from the chat |

### Usage Example

```csharp
var member = await client.GetChatMemberAsync(chatId, userId);
switch (member.Status)
{
    case BleChatMemberStatus.Creator:
        Console.WriteLine("User is the owner");
        break;
    case BleChatMemberStatus.Administrator:
        Console.WriteLine("User is an admin");
        break;
    case BleChatMemberStatus.Member:
        Console.WriteLine("User is a member");
        break;
}
```
---

## BleUpdateType

Represents the type of update received from Bale API.

| Value | JSON Value | Description |
|-------|------------|-------------|
| Message | `message` | New incoming message of any kind |
| EditedMessage | `edited_message` | Edited message update |
| ChannelPost | `channel_post` | New channel post update |
| EditedChannelPost | `edited_channel_post` | Edited channel post update |
| CallbackQuery | `callback_query` | Callback query from inline keyboard button click |
| InlineQuery | `inline_query` | Inline query from a user (for inline bots) |
| ChosenInlineResult | `chosen_inline_result` | Result of a chosen inline query |
| ShippingQuery | `shipping_query` | Shipping query for payment processing |
| PreCheckoutQuery | `pre_checkout_query` | Pre-checkout query for payment processing |
| Poll | `poll` | Poll state update |
| PollAnswer | `poll_answer` | User's answer to a poll |
| MyChatMember | `my_chat_member` | Bot's chat member status update |
| ChatMember | `chat_member` | Chat member status update |
| ChatJoinRequest | `chat_join_request` | Request to join a chat |

### Usage Example

```csharp
var updates = await client.GetUpdatesAsync();
foreach (var update in updates)
{
    if (update.Type == BleUpdateType.Message)
    {
        Console.WriteLine($"New message: {update.Message?.Text}");
    }
    else if (update.Type == BleUpdateType.CallbackQuery)
    {
        Console.WriteLine($"Callback: {update.CallbackQuery?.Data}");
    }
}
```
---

## BleMessageType

Represents the type of content in a message.

| Value | JSON Value | Description |
|-------|------------|-------------|
| Text | `text` | Regular text message |
| Photo | `photo` | Photo/image message |
| Video | `video` | Video message |
| Document | `document` | Document/file message (PDF, ZIP, etc.) |
| Audio | `audio` | Audio message (music file) |
| Voice | `voice` | Voice message (recorded voice) |
| Sticker | `sticker` | Sticker message |
| Animation | `animation` | Animation/GIF message |
| Contact | `contact` | Contact sharing message |
| Location | `location` | Location sharing message |
| Venue | `venue` | Venue sharing message |
| Poll | `poll` | Poll message |
| Dice | `dice` | Dice message (random value) |
| Game | `game` | Game message |
| Service | `service` | Service message (member joined, left, etc.) |

### Usage Example

```csharp
var message = update.Message;
switch (message.Type)
{
    case BleMessageType.Text:
        Console.WriteLine($"Text: {message.Text}");
        break;
    case BleMessageType.Photo:
        Console.WriteLine($"Photo: {message.Photo?.First().FileId}");
        break;
    case BleMessageType.Video:
        Console.WriteLine($"Video: {message.Video?.FileId}");
        break;
}
```
---

## BleInlineKeyboardButtonType

Represents the type of action an inline keyboard button performs.

| Value | JSON Value | Description |
|-------|------------|-------------|
| Callback | `callback_data` | Button sends a callback query to the bot when clicked |
| Url | `url` | Button opens a URL in the user's browser |
| SwitchInlineQuery | `switch_inline_query` | Button switches to inline query mode |
| SwitchInlineQueryCurrentChat | `switch_inline_query_current_chat` | Button switches to inline query mode in current chat |
| WebApp | `web_app` | Button launches a Web App within Bale Messenger |
| LoginUrl | `login_url` | Button opens a login URL for authentication |
| CopyText | `copy_text` | Button copies specified text to clipboard |
| CallbackGame | `callback_game` | Button launches a game |
| Pay | `pay` | Button that requires payment to interact |

### Usage Example

```csharp
var buttons = new List<List<BleInlineKeyboardButton>>
{
    new()
    {
        BleInlineKeyboardButton.WithCallbackData("Click Me", "callback_data"),
        BleInlineKeyboardButton.WithUrl("Open Google", "https://google.com")
    },
    new()
    {
        BleInlineKeyboardButton.WithCopyText("Copy Code", "CODE123")
    }
};

var keyboard = new BleInlineKeyboardMarkup(buttons);
await client.SendMessageWithKeyboardAsync(chatId, "Choose:", keyboard);
```