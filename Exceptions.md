# Exceptions

HexaBale provides a comprehensive exception hierarchy for handling Bale API errors.

---

## Exception Hierarchy
```mermaid
graph TD
    Exception --> BleApiException
    BleApiException --> BleValidationException
    BleApiException --> BleUnauthorizedException
    BleApiException --> BleForbiddenException
    BleApiException --> BleNotFoundException
    BleApiException --> BleConflictException
    BleApiException --> BleRateLimitException
    BleApiException --> BleServiceUnavailableException
    
    BleValidationException --> |400 Bad Request| B1
    BleUnauthorizedException --> |401 Unauthorized| B2
    BleForbiddenException --> |403 Forbidden| B3
    BleNotFoundException --> |404 Not Found| B4
    BleConflictException --> |409 Conflict| B5
    BleRateLimitException --> |429 Too Many Requests| B6
    BleServiceUnavailableException --> |503 Service Unavailable| B7
```
---

## BleApiException

Base exception for all Bale API related errors.

| Property | Type | Description |
|----------|------|-------------|
| StatusCode | HttpStatusCode | HTTP status code from the response |
| ResponseBody | string? | Raw response body from the API |
| ApiErrorCode | int? | Error code from API response |
| RetryAfter | int? | Retry after value (for rate limits) |
| ParameterName | string? | Parameter that caused the error |

### Example

```csharp
try
{
    var me = await client.GetMeAsync();
}
catch (BleApiException ex)
{
    Console.WriteLine($"Error: {ex.StatusCode}");
    Console.WriteLine($"Details: {ex.ResponseBody}");
}
```
---

## BleValidationException

Thrown when validation fails (HTTP 400 - Bad Request).

| Property | Type | Description |
|----------|------|-------------|
| ValidationErrors | Dictionary<string, string> | Field-specific validation errors |

### Common Scenarios

- Invalid chat ID format
- Message text too long (exceeds 4096 characters)
- Invalid parse mode
- Missing required parameters

### Example

```csharp
catch (BleValidationException ex)
{
    foreach (var error in ex.ValidationErrors)
    {
        Console.WriteLine($"{error.Key}: {error.Value}");
    }
}
```
---

## BleUnauthorizedException

Thrown when authentication fails (HTTP 401 - Unauthorized).

### Common Scenarios

- Invalid bot token
- Expired bot token
- Bot token revoked

### Example

```csharp
catch (BleUnauthorizedException ex)
{
    Console.WriteLine("Invalid bot token. Please check your token.");
}
```
---

## BleForbiddenException

Thrown when access is forbidden (HTTP 403 - Forbidden).

| Property | Type | Description |
|----------|------|-------------|
| ChatId | long? | Chat ID that access was denied for |

### Common Scenarios

- Bot is not an admin in the chat
- Bot is blocked by the user
- Bot cannot access the resource
- Bot does not have permission to perform the action

### Example

```csharp
catch (BleForbiddenException ex)
{
    if (ex.ChatId.HasValue)
    {
        Console.WriteLine($"Access denied to chat {ex.ChatId}. Make sure the bot is admin.");
    }
}
```
---

## BleNotFoundException

Thrown when a resource is not found (HTTP 404 - Not Found).

| Property | Type | Description |
|----------|------|-------------|
| ResourceType | string? | Type of resource not found |
| ResourceId | string? | Identifier of the resource |

### Common Scenarios

- User ID does not exist
- Chat ID does not exist
- Message ID not found
- File ID not found

### Example

```csharp
catch (BleNotFoundException ex)
{
    if (ex.ResourceType != null)
    {
        Console.WriteLine($"{ex.ResourceType} '{ex.ResourceId}' was not found");
    }
}
```
---

## BleConflictException

Thrown when there is a conflict with the current state (HTTP 409 - Conflict).

### Common Scenarios

- Chat that the bot left
- Webhook already set
- Message cannot be edited (too old or already edited)

### Example

```csharp
catch (BleConflictException ex)
{
    Console.WriteLine("Operation conflicted with current state. The bot may have left the chat.");
}
```
---

## BleRateLimitException

Thrown when rate limit is hit (HTTP 429 - Too Many Requests).

| Property | Type | Description |
|----------|------|-------------|
| RetryAfterSeconds | int | Number of seconds to wait before retrying |

### Common Scenarios

- Too many requests sent to the API
- Flood control limits exceeded

### Example

```csharp
catch (BleRateLimitException ex)
{
    Console.WriteLine($"Rate limited. Wait {ex.RetryAfterSeconds} seconds.");
    await Task.Delay(ex.RetryAfterSeconds * 1000);
    // Retry the request
}
```
---

## BleServiceUnavailableException

Thrown when the Bale API service is unavailable (HTTP 503 - Service Unavailable).

| Property | Type | Description |
|----------|------|-------------|
| RetryAfter | int? | Seconds to wait before retrying (if provided) |

### Common Scenarios

- Server maintenance
- Temporary server issues
- High server load

### Example

```csharp
catch (BleServiceUnavailableException ex)
{
    int waitTime = ex.RetryAfter ?? 5;
    Console.WriteLine($"Service unavailable. Retry after {waitTime} seconds.");
    await Task.Delay(waitTime * 1000);
    // Retry the request
}
```
---

## Complete Error Handling Example

```csharp
try
{
    var result = await client.SendMessageAsync(chatId, text);
}
catch (BleValidationException ex)
{
    // Invalid parameters
    Console.WriteLine($"Invalid request: {ex.Message}");
    foreach (var error in ex.ValidationErrors)
    {
        Console.WriteLine($"  {error.Key}: {error.Value}");
    }
}
catch (BleUnauthorizedException ex)
{
    // Invalid token - critical error
    Console.WriteLine("Invalid bot token. Please update your configuration.");
}
catch (BleForbiddenException ex)
{
    // Bot doesn't have permission
    Console.WriteLine($"Cannot send message to chat {chatId}. Is the bot an admin?");
}
catch (BleNotFoundException ex)
{
    // Resource not found
    Console.WriteLine($"Resource not found: {ex.ResourceType} '{ex.ResourceId}'");
}
catch (BleConflictException ex)
{
    // State conflict - may be temporary
    Console.WriteLine($"Conflict: {ex.Message}");
}
catch (BleRateLimitException ex)
{
    // Rate limit - implement retry with exponential backoff
    Console.WriteLine($"Rate limited. Wait {ex.RetryAfterSeconds} seconds.");
    await Task.Delay(ex.RetryAfterSeconds * 1000);
    // Retry the operation
}
catch (BleServiceUnavailableException ex)
{
    // Server error - implement retry
    int delay = ex.RetryAfter ?? 5;
    Console.WriteLine($"Service unavailable. Retry after {delay} seconds.");
    await Task.Delay(delay * 1000);
    // Retry the operation
}
catch (BleApiException ex)
{
    // Generic API error
    Console.WriteLine($"Bale API error: {ex.StatusCode} - {ex.Message}");
}
```
---

## Best Practices

### 1. Always Handle Rate Limits

```csharp
catch (BleRateLimitException ex)
{
    await Task.Delay(ex.RetryAfterSeconds * 1000);
    // Retry the request
}
```
### 2. Retry on Service Unavailable

```csharp
int retryCount = 0;
int maxRetries = 3;

while (retryCount < maxRetries)
{
    try
    {
        return await client.SendMessageAsync(chatId, text);
    }
    catch (BleServiceUnavailableException)
    {
        retryCount++;
        await Task.Delay(1000 * retryCount); // Exponential backoff
    }
}
```
### 3. Log All Exceptions for Debugging

```csharp
catch (BleApiException ex)
{
    logger.LogError(ex, "Bale API error. Status: {StatusCode}, Body: {ResponseBody}",
        ex.StatusCode, ex.ResponseBody);
    throw;
}
```