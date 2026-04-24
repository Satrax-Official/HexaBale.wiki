# Models

HexaBale provides strongly-typed models for all Bale API responses.

---

## BleUser

Represents a user or bot on Bale Messenger.

| Property | Type | Description |
|----------|------|-------------|
| Id | long | Unique identifier |
| IsBot | bool | True if this is a bot |
| FirstName | string? | User's first name |
| LastName | string? | User's last name (optional) |
| Username | string? | User's username (optional) |
| LanguageCode | string? | IETF language tag |
| DisplayName | string | Computed: full name or username |

---

## BleChat

Represents a chat (private, group, supergroup, or channel).

| Property | Type | Description |
|----------|------|-------------|
| Id | long | Unique identifier |
| Type | BleChatType | private, group, supergroup, channel |
| Title | string? | Chat title (groups/channels) |
| Username | string? | Chat username |
| FirstName | string? | First name (private chats) |
| LastName | string? | Last name (private chats) |
| DisplayName | string | Computed display name |

---

## BleMessage

Represents a message sent or received.

| Property | Type | Description |
|----------|------|-------------|
| MessageId | int | Unique message ID |
| From | BleUser? | Sender |
| Chat | BleChat? | Chat where sent |
| Date | int | Unix timestamp |
| SentAt | DateTime | Computed DateTime |
| Text | string? | Text content |
| Caption | string? | Media caption |
| MediaGroupId | string? | Album identifier |
| Photo | BlePhotoSize[]? | Photo attachments |
| Video | BleVideo? | Video attachment |
| Document | BleDocument? | Document attachment |
| Audio | BleAudio? | Audio attachment |
| Voice | BleVoice? | Voice message |
| Sticker | BleSticker? | Sticker |
| Animation | BleAnimation? | GIF animation |
| Contact | BleContact? | Contact |
| Location | BleLocation? | Location |
| Venue | BleVenue? | Venue |
| Poll | BlePoll? | Poll |
| Dice | BleDice? | Dice game |
| Game | BleGame? | Game |
| ReplyToMessage | BleMessage? | Replied message |
| NewChatMembers | BleUser[]? | Members added |
| LeftChatMember | BleUser? | Member removed |
| ContentType | BleMessageType | Computed message type |

---

## BleUpdate

Represents an incoming update from Bale API.

| Property | Type | Description |
|----------|------|-------------|
| UpdateId | long | Unique update ID |
| Message | BleMessage? | New message |
| EditedMessage | BleMessage? | Edited message |
| ChannelPost | BleMessage? | Channel post |
| EditedChannelPost | BleMessage? | Edited channel post |
| CallbackQuery | BleCallbackQuery? | Button click |
| InlineQuery | BleInlineQuery? | Inline query |
| ShippingQuery | BleShippingQuery? | Shipping query |
| PreCheckoutQuery | BlePreCheckoutQuery? | Pre-checkout query |
| Poll | BlePoll? | Poll update |
| PollAnswer | BlePollAnswer? | Poll answer |
| MyChatMember | BleChatMemberUpdated? | Bot status change |
| ChatMember | BleChatMemberUpdated? | Member status change |
| ChatJoinRequest | BleChatJoinRequest? | Join request |
| Type | BleUpdateType | Computed update type |
| ChatId | long? | Computed chat ID |

---

## BleApiResponse<T>

Standard API response wrapper.

| Property | Type | Description |
|----------|------|-------------|
| Ok | bool | True if successful |
| Result | T? | Response data |
| ErrorCode | int? | Error code on failure |
| Description | string? | Error description |
| Parameters | BleResponseParameters? | Additional error info |

---

## Media Models

### BlePhotoSize

| Property | Type | Description |
|----------|------|-------------|
| FileId | string? | File identifier |
| FileUniqueId | string? | Unique file ID |
| Width | int | Width in pixels |
| Height | int | Height in pixels |
| FileSize | long | Size in bytes |

### BleVideo

| Property | Type | Description |
|----------|------|-------------|
| FileId | string? | File identifier |
| Width | int | Width in pixels |
| Height | int | Height in pixels |
| Duration | int | Duration in seconds |
| Thumbnail | BlePhotoSize? | Video thumbnail |
| MimeType | string? | MIME type |
| FileSize | long | Size in bytes |

### BleDocument

| Property | Type | Description |
|----------|------|-------------|
| FileId | string? | File identifier |
| FileName | string? | Original filename |
| MimeType | string? | MIME type |
| Thumbnail | BlePhotoSize? | Document thumbnail |
| FileSize | long | Size in bytes |

### BleAudio

| Property | Type | Description |
|----------|------|-------------|
| FileId | string? | File identifier |
| Duration | int | Duration in seconds |
| Performer | string? | Artist name |
| Title | string? | Track title |
| FileSize | long | Size in bytes |

### BleVoice

| Property | Type | Description |
|----------|------|-------------|
| FileId | string? | File identifier |
| Duration | int | Duration in seconds |
| FileSize | long | Size in bytes |

### BleAnimation

| Property | Type | Description |
|----------|------|-------------|
| FileId | string? | File identifier |
| Width | int | Width in pixels |
| Height | int | Height in pixels |
| Duration | int | Duration in seconds |
| Thumbnail | BlePhotoSize? | Thumbnail |
| FileName | string? | Original filename |
| MimeType | string? | MIME type |
| FileSize | long | Size in bytes |

### BleSticker

| Property | Type | Description |
|----------|------|-------------|
| FileId | string? | File identifier |
| Width | int | Width in pixels |
| Height | int | Height in pixels |
| IsAnimated | bool | Is animated |
| IsVideo | bool | Is video sticker |
| Emoji | string? | Associated emoji |
| FileSize | long | Size in bytes |

---

## Location Models

### BleLocation

| Property | Type | Description |
|----------|------|-------------|
| Longitude | float | Longitude |
| Latitude | float | Latitude |
| HorizontalAccuracy | float? | Accuracy in meters |
| LivePeriod | int? | Live period in seconds |
| Heading | int? | Movement direction |
| ProximityAlertRadius | int? | Alert radius |

### BleVenue

| Property | Type | Description |
|----------|------|-------------|
| Location | BleLocation? | Coordinates |
| Title | string? | Venue name |
| Address | string? | Venue address |
| FoursquareId | string? | Foursquare ID |
| GooglePlaceId | string? | Google Places ID |

### BleContact

| Property | Type | Description |
|----------|------|-------------|
| PhoneNumber | string? | Phone number |
| FirstName | string? | First name |
| LastName | string? | Last name |
| UserId | long? | User ID (if known) |
| Vcard | string? | vCard data |

---

## Keyboard Models

### BleInlineKeyboardButton

Represents a single inline keyboard button.

| Property | Type | Description |
|----------|------|-------------|
| Text | string? | Button label |
| Url | string? | URL to open |
| CallbackData | string? | Callback data sent to bot |
| WebApp | BleWebAppInfo? | Web App to launch |
| LoginUrl | BleLoginUrl? | Login URL |
| SwitchInlineQuery | string? | Inline query text |
| CopyText | BleCopyTextButton? | Text to copy |

### BleInlineKeyboardMarkup

| Property | Type | Description |
|----------|------|-------------|
| InlineKeyboard | List<List<BleInlineKeyboardButton>> | Button rows |

### BleWebAppInfo

| Property | Type | Description |
|----------|------|-------------|
| Url | string? | Web App URL |

### BleLoginUrl

| Property | Type | Description |
|----------|------|-------------|
| Url | string? | Login URL |
| ForwardText | string? | Button text |
| BotUsername | string? | Bot username |
| RequestWriteAccess | bool? | Request write access |

### BleCopyTextButton

| Property | Type | Description |
|----------|------|-------------|
| Text | string? | Text to copy |

---

## Payment Models

### BleOrderInfo

| Property | Type | Description |
|----------|------|-------------|
| Name | string? | Customer name |
| PhoneNumber | string? | Phone number |
| Email | string? | Email address |
| ShippingAddress | BleShippingAddress? | Shipping address |

### BleShippingAddress

| Property | Type | Description |
|----------|------|-------------|
| CountryCode | string? | ISO country code |
| State | string? | State/province |
| City | string? | City |
| StreetLine1 | string? | Street address line 1 |
| StreetLine2 | string? | Street address line 2 |
| PostCode | string? | Postal code |

### BlePreCheckoutQuery

| Property | Type | Description |
|----------|------|-------------|
| Id | string? | Query ID |
| From | BleUser? | User |
| Currency | string? | Currency code |
| TotalAmount | int | Total in smallest unit |
| InvoicePayload | string? | Invoice payload |
| OrderInfo | BleOrderInfo? | Order information |

### BleShippingQuery

| Property | Type | Description |
|----------|------|-------------|
| Id | string? | Query ID |
| From | BleUser? | User |
| InvoicePayload | string? | Invoice payload |
| ShippingAddress | BleShippingAddress? | Shipping address |

---

## Poll Models

### BlePoll

| Property | Type | Description |
|----------|------|-------------|
| Id | string? | Poll ID |
| Question | string? | Poll question |
| Options | BlePollOption[]? | Options |
| TotalVoterCount | int | Total votes |
| IsClosed | bool | Is closed |
| IsAnonymous | bool | Is anonymous |
| AllowsMultipleAnswers | bool | Multiple allowed |

### BlePollOption

| Property | Type | Description |
|----------|------|-------------|
| Text | string? | Option text |
| VoterCount | int | Vote count |

### BlePollAnswer

| Property | Type | Description |
|----------|------|-------------|
| PollId | string? | Poll ID |
| User | BleUser? | User who answered |
| OptionIds | int[]? | Selected options |

---

## Game Models

### BleGame

| Property | Type | Description |
|----------|------|-------------|
| Title | string? | Game title |
| Description | string? | Game description |
| Photo | BlePhotoSize[]? | Game thumbnail |
| Text | string? | Game text |
| Animation | BleAnimation? | Game animation |

---

## Dice Model

### BleDice

| Property | Type | Description |
|----------|------|-------------|
| Emoji | string? | Dice emoji (🎲, 🎯, 🏀, ⚽, 🎰) |
| Value | int | Random value |

---

## Callback Query Models

### BleCallbackQuery

| Property | Type | Description |
|----------|------|-------------|
| Id | string? | Query ID |
| From | BleUser? | User who clicked |
| Message | BleMessage? | Associated message |
| Data | string? | Callback data |
| ChatId | long? | Computed chat ID |

---

## Chat Member Models

### BleChatMember

| Property | Type | Description |
|----------|------|-------------|
| User | BleUser? | User information |
| Status | BleChatMemberStatus | Member status |
| UntilDate | int? | Restriction end date |
| CanBeEdited | bool? | Can be edited |
| CanManageChat | bool? | Can manage chat |
| CanDeleteMessages | bool? | Can delete messages |
| CanRestrictMembers | bool? | Can restrict members |
| CanPromoteMembers | bool? | Can promote members |

### BleChatMemberUpdated

| Property | Type | Description |
|----------|------|-------------|
| Chat | BleChat? | Chat |
| From | BleUser? | Actor |
| Date | int | Unix timestamp |
| OldChatMember | BleChatMember? | Previous status |
| NewChatMember | BleChatMember? | New status |

### BleChatJoinRequest

| Property | Type | Description |
|----------|------|-------------|
| Chat | BleChat? | Chat |
| From | BleUser? | User requesting |
| Date | int | Request date |
| Bio | string? | User bio |
| InviteLink | BleChatInviteLink? | Invite link used |

---

## Webhook Models

### BleWebhookInfo

| Property | Type | Description |
|----------|------|-------------|
| Url | string? | Webhook URL |
| HasCustomCertificate | bool | Has custom cert |
| PendingUpdateCount | int | Pending updates |
| LastErrorDate | int? | Last error date |
| LastErrorMessage | string? | Last error message |
| MaxConnections | int? | Max connections |
| AllowedUpdates | List<string>? | Allowed update types |

---

## Input Models (For Sending)

### BleInputMedia

Used for `SendMediaGroupAsync` method.

| Property | Type | Description |
|----------|------|-------------|
| Type | string | "photo" or "video" |
| Media | string | URL or file_id |
| Caption | string? | Optional caption |
| ParseMode | BleParseMode? | Parse mode |

### Static Factory Methods

```csharp
// Create photo media
var photo = BleInputMedia.Photo("https://example.com/photo.jpg", "Caption");

// Create video media
var video = BleInputMedia.Video("https://example.com/video.mp4", "Video caption");
```
---

## Response Models

### BleResponseParameters

Additional error information.

| Property | Type | Description |
|----------|------|-------------|
| RetryAfter | int? | Seconds to wait before retry |
| MigrateToChatId | long? | Chat ID to migrate to |

### BleChatInviteLink

| Property | Type | Description |
|----------|------|-------------|
| InviteLink | string? | Invite link URL |
| Creator | BleUser? | Link creator |
| IsPrimary | bool? | Is primary link |
| IsRevoked | bool? | Is revoked |
| Name | string? | Link name |
| ExpireDate | int? | Expiration timestamp |
| MemberLimit | int? | Member limit |

---

## Summary Table

| Category | Models |
|----------|--------|
| Core | BleUser, BleChat, BleMessage, BleUpdate |
| Media | BlePhotoSize, BleVideo, BleDocument, BleAudio, BleVoice, BleAnimation, BleSticker |
| Location | BleLocation, BleVenue, BleContact |
| Keyboard | BleInlineKeyboardButton, BleInlineKeyboardMarkup, BleWebAppInfo, BleLoginUrl, BleCopyTextButton |
| Payment | BleOrderInfo, BleShippingAddress, BlePreCheckoutQuery, BleShippingQuery |
| Poll | BlePoll, BlePollOption, BlePollAnswer |
| Game | BleGame |
| Chat Member | BleChatMember, BleChatMemberUpdated, BleChatJoinRequest, BleChatInviteLink |
| Webhook | BleWebhookInfo |
| Input | BleInputMedia |
| Response | BleApiResponse<T>, BleResponseParameters |
