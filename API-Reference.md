# API Reference

*Complete API documentation for all classes, methods, and interfaces.*

## Table of Contents

- [Core Classes](#core-classes)
- [Model Interfaces](#model-interfaces)
- [Factory Classes](#factory-classes)
- [Middleware](#middleware)
- [Adapters](#adapters)
- [Configuration](#configuration)
- [Exceptions](#exceptions)

# API Reference

*Complete API documentation for all classes, methods, and interfaces.*

## Table of Contents

- [Core Classes](#core-classes)
- [Model Interfaces](#model-interfaces)
- [Factory Classes](#factory-classes)
- [Middleware](#middleware)
- [Adapters](#adapters)
- [Configuration](#configuration)
- [Exceptions](#exceptions)

## Core Classes

### PhpChatbot

The main chatbot class that provides the primary interface for sending messages and managing conversations.

#### Constructor

```php
public function __construct(array $config = [])
```

**Parameters:**
- `$config` (array): Configuration array with the following options:
  - `model` (string): AI model provider ('openai', 'anthropic', 'google', etc.)
  - `api_key` (string): API key for the chosen provider
  - `temperature` (float): Controls randomness (0.0 - 1.0, default: 0.7)
  - `max_tokens` (int): Maximum tokens in response (default: 150)
  - `timeout` (int): Request timeout in seconds (default: 30)
  - `model_name` (string): Specific model name (optional)

**Example:**
```php
use Rumenx\PhpChatbot\PhpChatbot;
use Rumenx\PhpChatbot\Models\OpenAiModel;

$chatbot = new PhpChatbot(new OpenAiModel('sk-your-openai-key'));
```

The constructor takes an `AiModelInterface`. It does not accept a provider-name array. Optional later arguments are a config array, conversation memory, a rate limiter, and a cache.

#### ask()

```php
public function ask(string $input, array $context = []): string
```

There is no `sendMessage()` method. `ask()` returns the reply string. The second argument is runtime context merged with the chatbot config, not a conversation array. Conversation history is handled by `ConversationMemory`.

**Throws:** `ApiException` when the provider request fails, and `RateLimiting\RateLimitException` when a configured limiter rejects the call.

**Example:**
```php
$reply = $chatbot->ask('Hello, how are you?');
echo $reply;
```

#### setModel()

```php
public function setModel(AiModelInterface $model): void
```

Replaces the model instance. It does not accept a provider name and it does not return `$this`.

**Example:**
```php
$chatbot->setModel(new AnthropicModel('your-anthropic-key'));
echo $chatbot->ask('Hello');
```

#### getConfig()

```php
public function getConfig(): array
```

Returns the current configuration.

**Returns:**
Array containing all configuration options

#### getModel()

```php
public function getModel(): AiModelInterface
```

Returns the current AI model instance.

**Returns:**
Instance of the current AI model

### ModelFactory

`ModelFactory::make()` builds a model from a configuration array. The `model` value is the class name, not a provider string. There is no `create()`, `createMultiple()`, or `getSupportedModels()` method.

```php
use Rumenx\PhpChatbot\Models\ModelFactory;
use Rumenx\PhpChatbot\Models\OpenAiModel;
use Rumenx\PhpChatbot\Models\AnthropicModel;

$openAiModel = ModelFactory::make([
    'model' => OpenAiModel::class,
    'openai' => [
        'api_key' => 'sk-your-key',
        // Optional. The default is gpt-5.4-mini.
        'model' => 'gpt-5.4-mini',
    ],
]);

$anthropicModel = ModelFactory::make([
    'model' => AnthropicModel::class,
    'anthropic' => [
        'api_key' => 'your-anthropic-key',
        // Optional. The default is claude-sonnet-5.
    ],
]);
```

Registered classes and their default model names:

| Class | Config key | Default model |
| --- | --- | --- |
| `OpenAiModel` | `openai` | `gpt-5.4-mini` |
| `AnthropicModel` | `anthropic` | `claude-sonnet-5` |
| `XaiModel` | `xai` | `grok-4.6` |
| `GeminiModel` | `gemini` | `gemini-3.8-flash` |
| `MetaModel` | `meta` | `llama-3.3-70b-versatile` |
| `DeepSeekAiModel` | `deepseek` | `deepseek-chat` |

`OllamaModel` and `DefaultAiModel` are constructed directly. `OllamaModel` reads `model` from its own config array and defaults to `llama2`. It does not stream. `DeepSeekAiModel` does not stream either.

## Model Interfaces

### AiModelInterface

Every model implements `getResponse()`, `getModel()`, and `setModel()`. Streaming models also implement `StreamableModelInterface`: `getStreamingResponse()` and `supportsStreaming()`. There is no `sendMessage()`, `getConfig()`, or `validateConfig()` method on the interface.

### Model Implementation Classes

#### OpenAiModel

OpenAI GPT model implementation.

```php
use RumenX\PhpChatbot\Models\OpenAiModel;

$model = new OpenAiModel([
    'api_key' => 'sk-your-openai-key',
    'model_name' => 'gpt-4',          // or 'gpt-3.5-turbo', 'gpt-4-turbo'
    'temperature' => 0.7,
    'max_tokens' => 150,
    'top_p' => 1.0,
    'frequency_penalty' => 0.0,
    'presence_penalty' => 0.0,
]);
```

**Specific Methods:**

```php
public function setSystemMessage(string $systemMessage): self
```

Sets the system message for OpenAI models.

#### AnthropicModel

Anthropic Claude model implementation.

```php
use RumenX\PhpChatbot\Models\AnthropicModel;

$model = new AnthropicModel([
    'api_key' => 'your-anthropic-key',
    'model_name' => 'claude-3-sonnet-20240229', // or 'claude-3-opus-20240229', 'claude-3-haiku-20240307'
    'temperature' => 0.7,
    'max_tokens' => 150,
    'top_p' => 1.0,
]);
```

#### GeminiModel

Google Gemini model implementation.

```php
use RumenX\PhpChatbot\Models\GeminiModel;

$model = new GeminiModel([
    'api_key' => 'your-google-api-key',
    'model_name' => 'gemini-pro',      // or 'gemini-pro-vision'
    'temperature' => 0.7,
    'max_tokens' => 150,
]);
```

#### OllamaModel

Ollama local model implementation.

```php
use RumenX\PhpChatbot\Models\OllamaModel;

$model = new OllamaModel([
    'base_url' => 'http://localhost:11434',
    'model_name' => 'llama2',          // or any installed Ollama model
    'temperature' => 0.7,
    'timeout' => 60,
]);
```

#### XaiModel

xAI Grok model implementation.

```php
use RumenX\PhpChatbot\Models\XaiModel;

$model = new XaiModel([
    'api_key' => 'your-xai-api-key',
    'model_name' => 'grok-beta',
    'temperature' => 0.7,
    'max_tokens' => 150,
]);
```

#### DeepSeekAiModel

DeepSeek AI model implementation.

```php
use RumenX\PhpChatbot\Models\DeepSeekAiModel;

$model = new DeepSeekAiModel([
    'api_key' => 'your-deepseek-key',
    'model_name' => 'deepseek-chat',
    'temperature' => 0.7,
    'max_tokens' => 150,
]);
```

#### MetaModel

Meta LLaMA model implementation (via API).

```php
use RumenX\PhpChatbot\Models\MetaModel;

$model = new MetaModel([
    'api_key' => 'your-meta-api-key',
    'model_name' => 'llama-2-70b-chat',
    'temperature' => 0.7,
    'max_tokens' => 150,
]);
```

## Middleware

### ChatMessageFilterMiddleware

Middleware for filtering and processing chat messages.

#### Constructor

```php
public function __construct(
    array $instructions = [],
    array $profanities = [],
    array $aggressionPatterns = [],
    string $linkPattern = ''
)
```

`handle()` does not take a middleware closure.

```php
public function handle(string $message, array $context = []): array
```

Processes a message through the filter.

**Parameters:**
- `$message` (string): Message to filter
- `$next` (Closure): Next middleware in chain

**Returns:**
Filtered message or exception

**Example:**
```php
use RumenX\PhpChatbot\Middleware\ChatMessageFilterMiddleware;

$filter = new ChatMessageFilterMiddleware([
    'max_length' => 1000,
    'blocked_words' => ['spam', 'inappropriate'],
    'allow_html' => false,
]);

$filteredMessage = $filter->handle($message, function($msg) {
    return $msg; // Continue processing
});
```

#### addBlockedWord()

```php
public function addBlockedWord(string $word): self
```

Adds a word to the blocked words list.

#### removeBlockedWord()

```php
public function removeBlockedWord(string $word): self
```

Removes a word from the blocked words list.

#### getBlockedWords()

```php
public function getBlockedWords(): array
```

Returns the list of blocked words.

## Adapters

### Laravel Adapter

Laravel framework integration adapter.

#### ServiceProvider

```php
use RumenX\PhpChatbot\Laravel\PhpChatbotServiceProvider;
```

Automatically registers the service provider.

#### Facade

```php
use RumenX\PhpChatbot\Laravel\Facades\PhpChatbot;

// Usage
$response = $chatbot->ask('Hello');
```

#### Configuration

Publish the configuration file:

```bash
php artisan vendor:publish --provider="RumenX\PhpChatbot\Laravel\PhpChatbotServiceProvider"
```

Configuration file: `config/chatbot.php`

```php
return [
    'default' => env('CHATBOT_DEFAULT_MODEL', 'openai'),
    
    'models' => [
        'openai' => [
            'api_key' => env('OPENAI_API_KEY'),
            'model_name' => env('OPENAI_MODEL', 'gpt-4'),
            'temperature' => env('OPENAI_TEMPERATURE', 0.7),
            'max_tokens' => env('OPENAI_MAX_TOKENS', 150),
        ],
        
        'anthropic' => [
            'api_key' => env('ANTHROPIC_API_KEY'),
            'model_name' => env('ANTHROPIC_MODEL', 'claude-3-sonnet-20240229'),
            'temperature' => env('ANTHROPIC_TEMPERATURE', 0.7),
            'max_tokens' => env('ANTHROPIC_MAX_TOKENS', 150),
        ],
    ],
];
```

#### Artisan Commands

```bash
# Test chatbot configuration
php artisan chatbot:test

# Clear chatbot cache
php artisan chatbot:clear-cache

# List available models
php artisan chatbot:models
```

### Symfony Adapter

Symfony framework integration adapter.

#### Service Registration

```yaml
# config/services.yaml
services:
    RumenX\PhpChatbot\PhpChatbot:
        arguments:
            $config:
                model: '%env(CHATBOT_MODEL)%'
                api_key: '%env(CHATBOT_API_KEY)%'
                temperature: 0.7
```

#### Configuration

```yaml
# config/packages/php_chatbot.yaml
php_chatbot:
    default_model: 'openai'
    models:
        openai:
            api_key: '%env(OPENAI_API_KEY)%'
            model_name: '%env(OPENAI_MODEL)%'
            temperature: 0.7
            max_tokens: 150
```

#### Symfony Bundle (if available)

```php
use RumenX\PhpChatbot\Symfony\PhpChatbotBundle;

// In bundles.php
return [
    // ...
    RumenX\PhpChatbot\Symfony\PhpChatbotBundle::class => ['all' => true],
];
```

## Configuration

### Global Configuration Options

All configuration options available across all model providers:

```php
$config = [
    // Provider settings
    'model' => 'openai',                    // Provider name
    'api_key' => 'your-api-key',           // API key
    'model_name' => 'gpt-4',               // Specific model
    
    // Generation parameters
    'temperature' => 0.7,                  // 0.0-1.0, controls randomness
    'max_tokens' => 150,                   // Maximum response tokens
    'top_p' => 1.0,                        // Nucleus sampling parameter
    'frequency_penalty' => 0.0,            // -2.0 to 2.0
    'presence_penalty' => 0.0,             // -2.0 to 2.0
    
    // Request settings
    'timeout' => 30,                       // Request timeout in seconds
    'retry_attempts' => 3,                 // Number of retry attempts
    'retry_delay' => 1,                    // Delay between retries
    
    // Caching
    'cache_enabled' => true,               // Enable response caching
    'cache_ttl' => 3600,                   // Cache TTL in seconds
    
    // Logging
    'log_requests' => false,               // Log API requests
    'log_responses' => false,              // Log API responses
    
    // Security
    'rate_limit' => [
        'enabled' => true,
        'requests_per_minute' => 20,
    ],
    'content_filter' => [
        'enabled' => true,
        'max_length' => 2000,
    ],
];
```

### Environment Variables

Standard environment variables for configuration:

```bash
# Global settings
CHATBOT_DEFAULT_MODEL=openai
CHATBOT_CACHE_ENABLED=true
CHATBOT_LOG_REQUESTS=false

# OpenAI
OPENAI_API_KEY=sk-your-openai-key
OPENAI_MODEL=gpt-4
OPENAI_TEMPERATURE=0.7
OPENAI_MAX_TOKENS=150

# Anthropic
ANTHROPIC_API_KEY=your-anthropic-key
ANTHROPIC_MODEL=claude-3-sonnet-20240229
ANTHROPIC_TEMPERATURE=0.7

# Google
GOOGLE_API_KEY=your-google-key
GOOGLE_MODEL=gemini-pro

# Local models (Ollama)
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama2

# xAI
XAI_API_KEY=your-xai-key
XAI_MODEL=grok-beta

# DeepSeek
DEEPSEEK_API_KEY=your-deepseek-key
DEEPSEEK_MODEL=deepseek-chat

# Meta
META_API_KEY=your-meta-key
META_MODEL=llama-3.3-70b-versatile
```

## Exceptions

The package does not define `ChatbotException`, `ValidationException`, `ConfigurationException`, or `ModelNotFoundException`. `PhpChatbot` is constructed with an `AiModelInterface`, and the request method is `ask()`, not `sendMessage()`.

| Class | Extends | Role |
| --- | --- | --- |
| `Rumenx\PhpChatbot\Exceptions\PhpChatbotException` | `\Exception` | Base type |
| `Rumenx\PhpChatbot\Exceptions\ApiException` | `PhpChatbotException` | API response failure. `getStatusCode()` and `getResponseBody()` |
| `Rumenx\PhpChatbot\Exceptions\NetworkException` | `PhpChatbotException` | Transport failure |
| `Rumenx\PhpChatbot\Exceptions\InvalidConfigException` | `PhpChatbotException` | Invalid model configuration |
| `Rumenx\PhpChatbot\Exceptions\ModelException` | `PhpChatbotException` | Model could not be created |
| `Rumenx\PhpChatbot\Exceptions\MemoryException` | `PhpChatbotException` | Conversation storage failure |
| `Rumenx\PhpChatbot\RateLimiting\RateLimitException` | `PhpChatbotException` | Local rate limit. `getResetIn()`, not `getRetryAfter()` |

```php
use Rumenx\PhpChatbot\PhpChatbot;
use Rumenx\PhpChatbot\Models\OpenAiModel;
use Rumenx\PhpChatbot\Exceptions\ApiException;
use Rumenx\PhpChatbot\Exceptions\PhpChatbotException;
use Rumenx\PhpChatbot\RateLimiting\RateLimitException;

try {
    $chatbot = new PhpChatbot(new OpenAiModel('your-key'));
    $response = $chatbot->ask('Hello');
} catch (RateLimitException $e) {
    echo 'Rate limited. Retry after ' . $e->getResetIn() . ' seconds.';
} catch (ApiException $e) {
    echo 'API error ' . $e->getStatusCode() . ': ' . $e->getMessage();
} catch (PhpChatbotException $e) {
    echo 'Chatbot error: ' . $e->getMessage();
}
```

### Custom Exception Handling

```php
// Custom error handler
class CustomChatbotErrorHandler
{
    public function handleException(\Throwable $e)
    {
        if ($e instanceof RateLimitException) {
            return $this->handleRateLimit($e);
        }
        
        if ($e instanceof ApiException) {
            return $this->handleApiError($e);
        }
        
        return $this->handleGenericError($e);
    }
    
    private function handleRateLimit(RateLimitException $e): array
    {
        return [
            'error' => true,
            'type' => 'rate_limit',
            'message' => 'Please slow down your requests',
            'retry_after' => $e->getResetIn(),
        ];
    }
    
    private function handleApiError(ApiException $e): array
    {
        return [
            'error' => true,
            'type' => 'api_error',
            'message' => 'Service temporarily unavailable',
            'status_code' => $e->getStatusCode(),
        ];
    }
    
    private function handleGenericError(\Throwable $e): array
    {
        // Log the error
        error_log("Chatbot error: " . $e->getMessage());
        
        return [
            'error' => true,
            'type' => 'internal_error',
            'message' => 'Something went wrong. Please try again.',
        ];
    }
}
```

---

This completes the comprehensive API reference documentation. For more examples and implementation details, see the [Examples](Examples) and [Best Practices](Best-Practices) guides.

---

**Next:** [Examples](Examples)
