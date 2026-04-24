# Configuration

HexaBale provides several configuration options to customize the client behavior.

---

## HexaBaleOptions

The `HexaBaleOptions` class contains all configurable settings for the Bale API client.

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `TimeoutSeconds` | `int` | `30` | HTTP request timeout in seconds |
| `MaxRetries` | `int` | `3` | Maximum number of retry attempts for failed requests |
| `BaseUrl` | `string` | `https://tapi.bale.ai/bot{token}/` | Custom API endpoint URL |
| `EnableLogging` | `bool` | `false` | Enables diagnostic logging |
| `RetryDelayMilliseconds` | `int` | `1000` | Base delay between retries in milliseconds |
| `MaxConcurrentRequests` | `int` | `10` | Maximum concurrent API requests |
| `UserAgent` | `string` | `HexaBale/1.0.0` | Custom User-Agent header |

---

## Basic Configuration

### Option 1: Direct Configuration

```csharp
var options = new HexaBaleOptions
{
    TimeoutSeconds = 60,
    MaxRetries = 5,
    EnableLogging = true
};

var client = new HexaBaleClient("YOUR_BOT_TOKEN", options);
```
### Option 2: Using DI with Options (ASP.NET Core)

```csharp
// Program.cs

builder.Services.AddHexaBale("YOUR_BOT_TOKEN", options =>
{
    options.TimeoutSeconds = 60;
    options.MaxRetries = 5;
    options.EnableLogging = true;
});
```
### Option 3: From Configuration File (appsettings.json)

```json
{
  "BotToken": "YOUR_BOT_TOKEN",
  "BotOptions": {
    "TimeoutSeconds": 45,
    "MaxRetries": 3,
    "EnableLogging": true
  }
}
```
```csharp
// Program.cs

var botToken = builder.Configuration["BotToken"];
var botOptions = builder.Configuration.GetSection("BotOptions").Get<HexaBaleOptions>();

builder.Services.AddHexaBale(botToken, options =>
{
    options.TimeoutSeconds = botOptions.TimeoutSeconds;
    options.MaxRetries = botOptions.MaxRetries;
    options.EnableLogging = botOptions.EnableLogging;
});
```
---

## Advanced Configuration

### Custom Base URL

If you need to use a proxy or different API endpoint:

```csharp
var options = new HexaBaleOptions
{
    BaseUrl = "https://your-proxy.example.com/bot{token}/"
};

var client = new HexaBaleClient("YOUR_BOT_TOKEN", options);
```
### Retry Policy Configuration

```csharp
var options = new HexaBaleOptions
{
    MaxRetries = 5,
    RetryDelayMilliseconds = 2000
};
```
### Logging Configuration

When `EnableLogging` is true, HexaBale logs:
- Request URLs and methods
- Response status codes
- Error details
- Retry attempts

```csharp
var options = new HexaBaleOptions
{
    EnableLogging = true
};

// Log output example:
// [HexaBale] Request: POST sendMessage
// [HexaBale] Response: 200 OK
// [HexaBale] Retry 1/3 after 1000ms (Rate Limited)
```
---

## HexaBaleBuilder

The `HexaBaleBuilder` is returned by `AddHexaBale` for additional configuration.

### Methods

| Method | Description |
|--------|-------------|
| `ConfigureOptions(Action<HexaBaleOptions> configureOptions)` | Configures options after registration |
| `AddHttpMessageHandler<T>()` | Adds custom HTTP message handler |

### Example

```csharp
builder.Services.AddHexaBale("TOKEN")
    .ConfigureOptions(options => options.TimeoutSeconds = 60);
```
---

## Environment Variables

You can also configure HexaBale using environment variables:

| Environment Variable | Maps To |
|---------------------|---------|
| `HEXABALE_TIMEOUT_SECONDS` | `TimeoutSeconds` |
| `HEXABALE_MAX_RETRIES` | `MaxRetries` |
| `HEXABALE_ENABLE_LOGGING` | `EnableLogging` |

### Example

```bash
# Set environment variables
export HEXABALE_TIMEOUT_SECONDS=60
export HEXABALE_MAX_RETRIES=5
export HEXABALE_ENABLE_LOGGING=true
```
```csharp
var timeout = Environment.GetEnvironmentVariable("HEXABALE_TIMEOUT_SECONDS");
var options = new HexaBaleOptions
{
    TimeoutSeconds = timeout != null ? int.Parse(timeout) : 30
};
```
---

## Best Practices

### Production Recommendations

| Setting | Recommended Value | Reason |
|---------|-------------------|--------|
| `TimeoutSeconds` | 30-60 | Allows for network delays |
| `MaxRetries` | 3 | Handles transient failures |
| `EnableLogging` | `true` | Helps debug issues |
| `RetryDelayMilliseconds` | 1000 | Prevents rate limit flooding |

### Rate Limit Handling

HexaBale automatically handles rate limits (HTTP 429) using exponential backoff:
Retry 1: wait 1 second
Retry 2: wait 2 seconds
Retry 3: wait 4 seconds

### Example with Polly (Advanced Retry)

For more advanced retry policies, you can integrate Polly:

```csharp
builder.Services.AddHexaBale("TOKEN")
    .AddHttpMessageHandler(() => new PollyRetryHandler());
```
---

## Summary

| Configuration Method | Best For |
|---------------------|----------|
| Direct constructor | Console apps, simple scenarios |
| DI with options | ASP.NET Core applications |
| appsettings.json | Configuration management |
| Environment variables | Containerized deployments (Docker) |
| HexaBaleBuilder | Advanced HTTP configuration |
