# Examples

*Real-world examples and use cases for php-chatbot implementation.*

## Table of Contents

- [Basic Examples](#basic-examples)
- [E-commerce Chatbot](#e-commerce-chatbot)
- [Customer Support](#customer-support)
- [Documentation Assistant](#documentation-assistant)
- [Multi-language Support](#multi-language-support)
- [Advanced Integrations](#advanced-integrations)
- [Performance Optimization](#performance-optimization)

# Examples

*Real-world examples and use cases for php-chatbot implementation.*

## Table of Contents

- [Basic Examples](#basic-examples)
- [Token & Cost Tracking](#token--cost-tracking)
- [E-commerce Chatbot](#e-commerce-chatbot)
- [Customer Support](#customer-support)
- [Documentation Assistant](#documentation-assistant)
- [Multi-language Support](#multi-language-support)
- [Advanced Integrations](#advanced-integrations)
- [Performance Optimization](#performance-optimization)

## Basic Examples

### Simple Chatbot Implementation

```php
<?php

require_once 'vendor/autoload.php';

use RumenX\PhpChatbot\PhpChatbot;

// Basic chatbot setup
$chatbot = new PhpChatbot([
    'model' => 'openai',
    'api_key' => $_ENV['OPENAI_API_KEY'],
    'temperature' => 0.7,
]);

// Handle incoming message
if ($_POST['message']) {
    $userMessage = $_POST['message'];
    $response = $chatbot->ask($userMessage);
    
    header('Content-Type: application/json');
    echo json_encode([
        'reply' => $response['reply'],
        'conversation_id' => $response['conversation_id'],
        'timestamp' => time()
    ]);
}
?>
```

### Laravel Controller Example

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use RumenX\PhpChatbot\PhpChatbot;

class ChatbotController extends Controller
{
    private PhpChatbot $chatbot;
    
    public function __construct()
    {
        $this->chatbot = new PhpChatbot([
            'model' => config('chatbot.default_model'),
            'api_key' => config('chatbot.api_keys.openai'),
            'max_tokens' => 150,
            'temperature' => 0.8,
        ]);
    }
    
    public function sendMessage(Request $request)
    {
        $request->validate([
            'message' => 'required|string|max:2000',
            'conversation_id' => 'nullable|string',
        ]);
        
        try {
            $response = $this->chatbot->sendMessage(
                $request->message,
                ['conversation_id' => $request->conversation_id]
            );
            
            // Log conversation for analytics
            $this->logConversation($request->message, $response);
            
            return response()->json([
                'success' => true,
                'reply' => $response['reply'],
                'conversation_id' => $response['conversation_id'],
            ]);
            
        } catch (\Exception $e) {
            \Log::error('Chatbot error: ' . $e->getMessage());
            
            return response()->json([
                'success' => false,
                'error' => 'Sorry, I encountered an error. Please try again.',
            ], 500);
        }
    }
    
    private function logConversation(string $message, array $response): void
    {
        \DB::table('chat_logs')->insert([
            'user_message' => $message,
            'bot_response' => $response['reply'],
            'conversation_id' => $response['conversation_id'],
            'model_used' => $this->chatbot->getCurrentModel(),
            'created_at' => now(),
        ]);
    }
}
```

### Symfony Service Example

```php
<?php

namespace App\Service;

use RumenX\PhpChatbot\PhpChatbot;
use Symfony\Component\HttpFoundation\JsonResponse;
use Psr\Log\LoggerInterface;

class ChatbotService
{
    private PhpChatbot $chatbot;
    private LoggerInterface $logger;
    
    public function __construct(LoggerInterface $logger)
    {
        $this->logger = $logger;
        $this->chatbot = new PhpChatbot([
            'model' => $_ENV['CHATBOT_MODEL'] ?? 'openai',
            'api_key' => $_ENV['OPENAI_API_KEY'],
            'system_prompt' => 'You are a helpful assistant for our Symfony application.',
        ]);
    }
    
    public function processMessage(string $message, ?string $conversationId = null): JsonResponse
    {
        $this->logger->info('Processing chatbot message', [
            'message' => $message,
            'conversation_id' => $conversationId,
        ]);
        
        try {
            $response = $this->chatbot->sendMessage($message, [
                'conversation_id' => $conversationId,
            ]);
            
            return new JsonResponse([
                'status' => 'success',
                'data' => $response,
            ]);
            
        } catch (\Exception $e) {
            $this->logger->error('Chatbot processing failed', [
                'message' => $message,
                'error' => $e->getMessage(),
            ]);
            
            return new JsonResponse([
                'status' => 'error',
                'message' => 'Failed to process your message',
            ], 500);
        }
    }
}
```

## Token & Cost Tracking

### Basic Token Usage Monitoring

```php
<?php

use Rumenx\PhpChatbot\PhpChatbot;
use Rumenx\PhpChatbot\Models\OpenAiModel;

$model = new OpenAiModel('your-api-key', 'gpt-4o');
$chatbot = new PhpChatbot($model);

// Process multiple requests and track usage
$prompts = [
    'What is PHP?',
    'Explain object-oriented programming',
    'What are design patterns?'
];

foreach ($prompts as $prompt) {
    $response = $chatbot->ask($prompt);
    echo "Q: $prompt\n";
    echo "A: $response\n\n";
    
    // Get token usage
    $usage = $chatbot->getLastTokenUsage();
    if ($usage) {
        echo "Tokens used: {$usage->totalTokens} ";
        echo "(prompt: {$usage->promptTokens}, ";
        echo "completion: {$usage->completionTokens})\n";
    }
    
    // Get cost
    $cost = $chatbot->getLastCost();
    if ($cost !== null) {
        echo "Cost: $" . number_format($cost, 6) . "\n";
    }
    
    echo str_repeat('-', 50) . "\n\n";
}
```

### Budget Management System

```php
<?php

use Rumenx\PhpChatbot\PhpChatbot;
use Rumenx\PhpChatbot\Models\OpenAiModel;

class ChatbotWithBudget
{
    private PhpChatbot $chatbot;
    private float $budget;
    private float $spent = 0.0;
    private array $history = [];
    
    public function __construct(string $apiKey, float $dailyBudget)
    {
        $model = new OpenAiModel($apiKey, 'gpt-4o-mini'); // Start with cheaper model
        $this->chatbot = new PhpChatbot($model);
        $this->budget = $dailyBudget;
    }
    
    public function ask(string $prompt): ?string
    {
        // Estimate cost before making request
        $estimatedCost = $this->chatbot->estimateCost($prompt);
        
        // Check if we're within budget
        if ($this->spent + $estimatedCost > $this->budget) {
            $this->logWarning("Budget exceeded. Cannot process request.");
            return "I'm sorry, but I've reached my daily budget limit. Please try again tomorrow.";
        }
        
        // Check if close to budget - switch to cheaper model
        $remaining = $this->budget - $this->spent;
        if ($remaining < 0.10 && $remaining > $estimatedCost) {
            $this->switchToCheaperModel();
        }
        
        // Make the request
        $response = $this->chatbot->ask($prompt);
        
        // Track actual cost
        $actualCost = $this->chatbot->getLastCost() ?? 0.0;
        $this->spent += $actualCost;
        
        // Log for analytics
        $this->history[] = [
            'prompt' => $prompt,
            'response' => (string) $response,
            'cost' => $actualCost,
            'tokens' => $this->chatbot->getLastTokenUsage()?->totalTokens ?? 0,
            'timestamp' => new \DateTime(),
        ];
        
        $this->logInfo("Request processed. Cost: $" . number_format($actualCost, 6));
        $this->logInfo("Remaining budget: $" . number_format($this->budget - $this->spent, 2));
        
        return $response;
    }
    
    private function switchToCheaperModel(): void
    {
        $calculator = $this->chatbot->getCostCalculator();
        $cheapest = $calculator->getCheapestModel('openai');
        
        $currentModel = $this->chatbot->getModel();
        if ($currentModel->getModel() !== $cheapest) {
            $currentModel->setModel($cheapest);
            $this->logInfo("Switched to cheaper model: $cheapest");
        }
    }
    
    public function getRemainingBudget(): float
    {
        return max(0, $this->budget - $this->spent);
    }
    
    public function getSpentAmount(): float
    {
        return $this->spent;
    }
    
    public function getTotalTokens(): int
    {
        return array_sum(array_column($this->history, 'tokens'));
    }
    
    public function getHistory(): array
    {
        return $this->history;
    }
    
    public function generateReport(): string
    {
        $report = "=== Daily Usage Report ===\n\n";
        $report .= "Total Requests: " . count($this->history) . "\n";
        $report .= "Total Tokens: " . $this->getTotalTokens() . "\n";
        $report .= "Total Cost: $" . number_format($this->spent, 4) . "\n";
        $report .= "Budget: $" . number_format($this->budget, 2) . "\n";
        $report .= "Remaining: $" . number_format($this->getRemainingBudget(), 2) . "\n";
        $report .= "Usage: " . number_format(($this->spent / $this->budget) * 100, 1) . "%\n";
        
        return $report;
    }
    
    private function logInfo(string $message): void
    {
        error_log("[ChatbotBudget] INFO: $message");
    }
    
    private function logWarning(string $message): void
    {
        error_log("[ChatbotBudget] WARNING: $message");
    }
}

// Usage example
$chatbot = new ChatbotWithBudget('your-api-key', 5.00); // $5 daily budget

$questions = [
    'What is artificial intelligence?',
    'Explain machine learning',
    'What are neural networks?',
    'How does deep learning work?',
    'What is natural language processing?',
];

foreach ($questions as $question) {
    $answer = $chatbot->ask($question);
    if ($answer) {
        echo "Q: $question\n";
        echo "A: $answer\n\n";
    } else {
        break; // Budget exceeded
    }
}

// Generate end-of-day report
echo "\n" . $chatbot->generateReport();
```

### Cost Tracking for Multi-User System

```php
<?php

use Rumenx\PhpChatbot\PhpChatbot;
use Rumenx\PhpChatbot\Models\ModelFactory;

class MultiUserCostTracker
{
    private array $userCosts = [];
    private \PDO $db;
    
    public function __construct(\PDO $db)
    {
        $this->db = $db;
    }
    
    public function processRequest(int $userId, string $message, array $config): string
    {
        $model = ModelFactory::make($config);
        $chatbot = new PhpChatbot($model, $config);
        
        // Process the request
        $response = $chatbot->ask($message);
        
        // Track costs per user
        $cost = $chatbot->getLastCost() ?? 0.0;
        $usage = $chatbot->getLastTokenUsage();
        
        $this->logUserUsage($userId, [
            'message' => $message,
            'response' => (string) $response,
            'cost' => $cost,
            'tokens' => $usage?->totalTokens ?? 0,
            'model' => $config['model'] ?? 'unknown',
            'timestamp' => new \DateTime(),
        ]);
        
        return $response;
    }
    
    private function logUserUsage(int $userId, array $data): void
    {
        $stmt = $this->db->prepare("
            INSERT INTO chatbot_usage 
            (user_id, message, response, cost, tokens, model, created_at)
            VALUES (?, ?, ?, ?, ?, ?, ?)
        ");
        
        $stmt->execute([
            $userId,
            $data['message'],
            $data['response'],
            $data['cost'],
            $data['tokens'],
            $data['model'],
            $data['timestamp']->format('Y-m-d H:i:s'),
        ]);
        
        // Update user totals
        $this->updateUserTotals($userId, $data['cost'], $data['tokens']);
    }
    
    private function updateUserTotals(int $userId, float $cost, int $tokens): void
    {
        $stmt = $this->db->prepare("
            INSERT INTO user_chatbot_stats (user_id, total_cost, total_tokens, request_count, last_request)
            VALUES (?, ?, ?, 1, NOW())
            ON DUPLICATE KEY UPDATE
                total_cost = total_cost + ?,
                total_tokens = total_tokens + ?,
                request_count = request_count + 1,
                last_request = NOW()
        ");
        
        $stmt->execute([$userId, $cost, $tokens, $cost, $tokens]);
    }
    
    public function getUserStats(int $userId): array
    {
        $stmt = $this->db->prepare("
            SELECT * FROM user_chatbot_stats WHERE user_id = ?
        ");
        $stmt->execute([$userId]);
        
        return $stmt->fetch(\PDO::FETCH_ASSOC) ?: [
            'total_cost' => 0,
            'total_tokens' => 0,
            'request_count' => 0,
        ];
    }
    
    public function getTopUsers(int $limit = 10): array
    {
        $stmt = $this->db->prepare("
            SELECT user_id, total_cost, total_tokens, request_count
            FROM user_chatbot_stats
            ORDER BY total_cost DESC
            LIMIT ?
        ");
        $stmt->execute([$limit]);
        
        return $stmt->fetchAll(\PDO::FETCH_ASSOC);
    }
    
    public function generateMonthlyReport(): string
    {
        $stmt = $this->db->query("
            SELECT 
                COUNT(DISTINCT user_id) as total_users,
                SUM(cost) as total_cost,
                SUM(tokens) as total_tokens,
                COUNT(*) as total_requests,
                AVG(cost) as avg_cost_per_request,
                AVG(tokens) as avg_tokens_per_request
            FROM chatbot_usage
            WHERE created_at >= DATE_SUB(NOW(), INTERVAL 1 MONTH)
        ");
        
        $stats = $stmt->fetch(\PDO::FETCH_ASSOC);
        
        $report = "=== Monthly Usage Report ===\n\n";
        $report .= "Active Users: " . $stats['total_users'] . "\n";
        $report .= "Total Requests: " . $stats['total_requests'] . "\n";
        $report .= "Total Tokens: " . number_format($stats['total_tokens']) . "\n";
        $report .= "Total Cost: $" . number_format($stats['total_cost'], 2) . "\n";
        $report .= "Avg Cost/Request: $" . number_format($stats['avg_cost_per_request'], 4) . "\n";
        $report .= "Avg Tokens/Request: " . number_format($stats['avg_tokens_per_request'], 0) . "\n";
        
        return $report;
    }
}

// Database schema
/*
CREATE TABLE chatbot_usage (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    message TEXT NOT NULL,
    response TEXT NOT NULL,
    cost DECIMAL(10, 6) NOT NULL,
    tokens INT NOT NULL,
    model VARCHAR(50) NOT NULL,
    created_at DATETIME NOT NULL,
    INDEX idx_user_id (user_id),
    INDEX idx_created_at (created_at)
);

CREATE TABLE user_chatbot_stats (
    user_id INT PRIMARY KEY,
    total_cost DECIMAL(10, 2) NOT NULL DEFAULT 0,
    total_tokens BIGINT NOT NULL DEFAULT 0,
    request_count INT NOT NULL DEFAULT 0,
    last_request DATETIME,
    INDEX idx_total_cost (total_cost)
);
*/
```

### Provider Cost Comparison

```php
<?php

use Rumenx\PhpChatbot\Support\CostCalculator;

class ProviderComparison
{
    private CostCalculator $calculator;
    
    public function __construct()
    {
        $this->calculator = new CostCalculator();
    }
    
    public function compareProviders(int $promptTokens, int $completionTokens): array
    {
        $models = [
            // OpenAI
            'gpt-4o' => 'OpenAI GPT-4o',
            'gpt-4o-mini' => 'OpenAI GPT-4o Mini',
            'gpt-3.5-turbo' => 'OpenAI GPT-3.5 Turbo',
            
            // Anthropic
            'claude-3-5-sonnet-20241022' => 'Claude 3.5 Sonnet',
            'claude-3-5-haiku-20241022' => 'Claude 3.5 Haiku',
            
            // Google
            'gemini-1.5-pro' => 'Gemini 1.5 Pro',
            'gemini-1.5-flash' => 'Gemini 1.5 Flash',
            
            // DeepSeek
            'deepseek-chat' => 'DeepSeek Chat',
            'deepseek-reasoner' => 'DeepSeek Reasoner',
        ];
        
        $comparison = [];
        
        foreach ($models as $modelId => $modelName) {
            $cost = $this->calculator->estimateCost($modelId, $promptTokens, $completionTokens);
            
            $comparison[] = [
                'model' => $modelName,
                'model_id' => $modelId,
                'cost' => $cost,
                'cost_formatted' => CostCalculator::formatCost($cost),
            ];
        }
        
        // Sort by cost (cheapest first)
        usort($comparison, fn($a, $b) => $a['cost'] <=> $b['cost']);
        
        return $comparison;
    }
    
    public function displayComparison(int $promptTokens = 1000, int $completionTokens = 500): void
    {
        echo "Cost Comparison for {$promptTokens} prompt + {$completionTokens} completion tokens:\n";
        echo str_repeat('=', 70) . "\n\n";
        
        $comparison = $this->compareProviders($promptTokens, $completionTokens);
        
        foreach ($comparison as $index => $data) {
            $rank = $index + 1;
            printf(
                "%d. %-30s %s\n",
                $rank,
                $data['model'],
                $data['cost_formatted']
            );
        }
        
        // Show savings
        $mostExpensive = end($comparison)['cost'];
        $cheapest = reset($comparison)['cost'];
        $savings = $mostExpensive - $cheapest;
        $savingsPercent = ($savings / $mostExpensive) * 100;
        
        echo "\n" . str_repeat('=', 70) . "\n";
        echo "Potential savings: " . CostCalculator::formatCost($savings);
        echo " (" . number_format($savingsPercent, 1) . "% cheaper)\n";
    }
    
    public function recommendModel(string $taskType): array
    {
        $recommendations = [
            'simple' => [
                'model' => 'gpt-4o-mini',
                'reason' => 'Best balance of cost and quality for simple tasks',
            ],
            'complex' => [
                'model' => 'gpt-4o',
                'reason' => 'Superior reasoning for complex analysis',
            ],
            'budget' => [
                'model' => 'deepseek-chat',
                'reason' => 'Most cost-effective option',
            ],
            'creative' => [
                'model' => 'claude-3-5-sonnet-20241022',
                'reason' => 'Excellent for creative writing and nuanced responses',
            ],
        ];
        
        return $recommendations[$taskType] ?? $recommendations['simple'];
    }
}

// Usage
$comparison = new ProviderComparison();

// Display cost comparison
$comparison->displayComparison(2000, 1000);

// Get recommendations
echo "\n\nRecommendations by task type:\n";
echo str_repeat('=', 70) . "\n";

$taskTypes = ['simple', 'complex', 'budget', 'creative'];
foreach ($taskTypes as $type) {
    $rec = $comparison->recommendModel($type);
    echo ucfirst($type) . " tasks: {$rec['model']}\n";
    echo "  → {$rec['reason']}\n\n";
}
```

## E-commerce Chatbot

### Product Recommendation Chatbot

```php
<?php

namespace App\Services;

use RumenX\PhpChatbot\PhpChatbot;
use App\Models\Product;
use App\Models\Category;

class EcommerceChatbot
{
    private PhpChatbot $chatbot;
    
    public function __construct()
    {
        $this->chatbot = new PhpChatbot([
            'model' => 'openai',
            'api_key' => config('services.openai.key'),
            'system_prompt' => $this->getEcommercePrompt(),
            'temperature' => 0.6,
        ]);
    }
    
    public function handleMessage(string $message, array $context = []): array
    {
        // Enhance message with product context
        $enhancedMessage = $this->addProductContext($message, $context);
        
        $response = $this->chatbot->sendMessage($enhancedMessage);
        
        // Post-process response to add product links
        $processedResponse = $this->addProductLinks($response['reply']);
        
        return [
            'reply' => $processedResponse,
            'conversation_id' => $response['conversation_id'],
            'suggested_products' => $this->extractProductSuggestions($response['reply']),
        ];
    }
    
    private function getEcommercePrompt(): string
    {
        return "You are a helpful e-commerce assistant for our online store. 
                Help customers find products, answer questions about items, 
                shipping, returns, and provide personalized recommendations. 
                Always be friendly and helpful. If you mention specific products, 
                use this format: [Product Name](product-id-123)";
    }
    
    private function addProductContext(string $message, array $context): string
    {
        $productContext = '';
        
        // Add current category context
        if (isset($context['category_id'])) {
            $category = Category::find($context['category_id']);
            $productContext .= "Current category: {$category->name}. ";
        }
        
        // Add recently viewed products
        if (isset($context['recent_products'])) {
            $recentProducts = Product::whereIn('id', $context['recent_products'])->get();
            $productNames = $recentProducts->pluck('name')->implode(', ');
            $productContext .= "Recently viewed: {$productNames}. ";
        }
        
        // Add cart context
        if (isset($context['cart_items'])) {
            $cartProducts = Product::whereIn('id', array_keys($context['cart_items']))->get();
            $cartNames = $cartProducts->pluck('name')->implode(', ');
            $productContext .= "Current cart: {$cartNames}. ";
        }
        
        return $productContext . "Customer message: " . $message;
    }
    
    private function addProductLinks(string $response): string
    {
        // Replace product mentions with actual links
        return preg_replace_callback(
            '/\[([^\]]+)\]\(product-id-(\d+)\)/',
            function ($matches) {
                $productName = $matches[1];
                $productId = $matches[2];
                $url = route('products.show', $productId);
                return "<a href='{$url}' class='product-link'>{$productName}</a>";
            },
            $response
        );
    }
    
    private function extractProductSuggestions(string $response): array
    {
        // Extract product IDs mentioned in response
        preg_match_all('/product-id-(\d+)/', $response, $matches);
        
        if (empty($matches[1])) {
            return [];
        }
        
        return Product::whereIn('id', $matches[1])
            ->select('id', 'name', 'price', 'image_url')
            ->get()
            ->toArray();
    }
}
```

### Shopping Cart Assistant

```php
<?php

namespace App\Services;

class ShoppingCartChatbot extends EcommerceChatbot
{
    public function handleCartOperation(string $message, int $userId): array
    {
        $intent = $this->detectIntent($message);
        
        switch ($intent) {
            case 'add_to_cart':
                return $this->handleAddToCart($message, $userId);
            case 'remove_from_cart':
                return $this->handleRemoveFromCart($message, $userId);
            case 'view_cart':
                return $this->handleViewCart($userId);
            case 'checkout':
                return $this->handleCheckout($userId);
            default:
                return parent::handleMessage($message, ['user_id' => $userId]);
        }
    }
    
    private function detectIntent(string $message): string
    {
        $message = strtolower($message);
        
        if (preg_match('/add.*cart|want.*buy|purchase/', $message)) {
            return 'add_to_cart';
        }
        
        if (preg_match('/remove.*cart|delete.*cart/', $message)) {
            return 'remove_from_cart';
        }
        
        if (preg_match('/show.*cart|view.*cart|what.*cart/', $message)) {
            return 'view_cart';
        }
        
        if (preg_match('/checkout|pay|order/', $message)) {
            return 'checkout';
        }
        
        return 'general';
    }
    
    private function handleAddToCart(string $message, int $userId): array
    {
        // Extract product mentions
        $products = $this->extractProductMentions($message);
        
        if (empty($products)) {
            return [
                'reply' => "I'd be happy to help you add items to your cart! Could you tell me which product you're interested in?",
                'type' => 'clarification'
            ];
        }
        
        $addedProducts = [];
        foreach ($products as $productId) {
            // Add to cart logic
            Cart::updateOrCreate(
                ['user_id' => $userId, 'product_id' => $productId],
                ['quantity' => DB::raw('quantity + 1')]
            );
            $addedProducts[] = Product::find($productId);
        }
        
        $productNames = collect($addedProducts)->pluck('name')->implode(', ');
        
        return [
            'reply' => "Great! I've added {$productNames} to your cart. Would you like to continue shopping or proceed to checkout?",
            'type' => 'success',
            'cart_count' => Cart::where('user_id', $userId)->sum('quantity')
        ];
    }
}
```

## Customer Support

### Helpdesk Integration

```php
<?php

namespace App\Services;

use RumenX\PhpChatbot\PhpChatbot;
use App\Models\Ticket;
use App\Models\User;

class SupportChatbot
{
    private PhpChatbot $chatbot;
    
    public function __construct()
    {
        $this->chatbot = new PhpChatbot([
            'model' => 'anthropic',
            'api_key' => config('services.anthropic.key'),
            'system_prompt' => $this->getSupportPrompt(),
            'temperature' => 0.3, // More consistent responses for support
        ]);
    }
    
    public function handleSupportQuery(string $message, ?User $user = null): array
    {
        $context = $this->buildUserContext($user);
        $enhancedMessage = $context . "\n\nUser query: " . $message;
        
        // Check if this needs human escalation
        if ($this->shouldEscalateToHuman($message)) {
            return $this->escalateToHuman($message, $user);
        }
        
        $response = $this->chatbot->sendMessage($enhancedMessage);
        
        // Log support interaction
        $this->logSupportInteraction($message, $response, $user);
        
        return [
            'reply' => $response['reply'],
            'conversation_id' => $response['conversation_id'],
            'escalated' => false,
            'suggested_articles' => $this->findRelatedArticles($message),
        ];
    }
    
    private function getSupportPrompt(): string
    {
        return "You are a customer support assistant. Help users with:
                - Order status and tracking
                - Account issues and billing
                - Product information and troubleshooting
                - Return and refund policies
                
                Always be empathetic and professional. If you cannot resolve 
                an issue, suggest escalating to a human agent. Use the knowledge 
                base information provided in the context.";
    }
    
    private function buildUserContext(?User $user): string
    {
        if (!$user) {
            return "Anonymous user - no account information available.";
        }
        
        $context = "User: {$user->name} (ID: {$user->id})\n";
        $context .= "Email: {$user->email}\n";
        $context .= "Account created: {$user->created_at->format('Y-m-d')}\n";
        
        // Recent orders
        $recentOrders = $user->orders()->latest()->take(3)->get();
        if ($recentOrders->count() > 0) {
            $context .= "Recent orders:\n";
            foreach ($recentOrders as $order) {
                $context .= "- Order #{$order->id}: {$order->status} ({$order->created_at->format('M d')})\n";
            }
        }
        
        // Open tickets
        $openTickets = $user->tickets()->where('status', 'open')->count();
        if ($openTickets > 0) {
            $context .= "Open support tickets: {$openTickets}\n";
        }
        
        return $context;
    }
    
    private function shouldEscalateToHuman(string $message): bool
    {
        $escalationKeywords = [
            'speak to human', 'talk to person', 'escalate', 'manager',
            'unsatisfied', 'angry', 'frustrated', 'complaint',
            'legal action', 'refund', 'cancel account'
        ];
        
        $message = strtolower($message);
        
        foreach ($escalationKeywords as $keyword) {
            if (strpos($message, $keyword) !== false) {
                return true;
            }
        }
        
        return false;
    }
    
    private function escalateToHuman(string $message, ?User $user): array
    {
        // Create support ticket
        $ticket = Ticket::create([
            'user_id' => $user?->id,
            'subject' => 'Escalated from chatbot',
            'message' => $message,
            'priority' => 'high',
            'status' => 'open',
        ]);
        
        // Notify support team
        event(new TicketCreated($ticket));
        
        return [
            'reply' => "I understand you'd like to speak with a human agent. I've created ticket #{$ticket->id} and our support team will contact you within 2 hours. Is there anything else I can help you with in the meantime?",
            'escalated' => true,
            'ticket_id' => $ticket->id,
            'estimated_response_time' => '2 hours',
        ];
    }
    
    private function findRelatedArticles(string $message): array
    {
        // Simple keyword matching for knowledge base articles
        $articles = collect([
            ['title' => 'How to track your order', 'url' => '/help/tracking', 'keywords' => ['track', 'order', 'shipping']],
            ['title' => 'Return policy', 'url' => '/help/returns', 'keywords' => ['return', 'refund', 'exchange']],
            ['title' => 'Account settings', 'url' => '/help/account', 'keywords' => ['account', 'password', 'profile']],
        ]);
        
        $message = strtolower($message);
        $relevant = [];
        
        foreach ($articles as $article) {
            foreach ($article['keywords'] as $keyword) {
                if (strpos($message, $keyword) !== false) {
                    $relevant[] = [
                        'title' => $article['title'],
                        'url' => $article['url']
                    ];
                    break;
                }
            }
        }
        
        return array_slice($relevant, 0, 3); // Return top 3 matches
    }
}
```

### Multi-channel Support Integration

```php
<?php

namespace App\Services;

class MultiChannelSupportBot
{
    private SupportChatbot $supportBot;
    
    public function __construct(SupportChatbot $supportBot)
    {
        $this->supportBot = $supportBot;
    }
    
    public function handleMessage(string $message, string $channel, array $metadata = []): array
    {
        // Adapt response based on channel
        $response = $this->supportBot->handleSupportQuery($message, $metadata['user'] ?? null);
        
        // Format response for specific channels
        switch ($channel) {
            case 'slack':
                return $this->formatForSlack($response);
            case 'discord':
                return $this->formatForDiscord($response);
            case 'whatsapp':
                return $this->formatForWhatsApp($response);
            default:
                return $response;
        }
    }
    
    private function formatForSlack(array $response): array
    {
        $blocks = [
            [
                'type' => 'section',
                'text' => [
                    'type' => 'mrkdwn',
                    'text' => $response['reply']
                ]
            ]
        ];
        
        // Add suggested articles as attachments
        if (!empty($response['suggested_articles'])) {
            $blocks[] = [
                'type' => 'section',
                'text' => [
                    'type' => 'mrkdwn',
                    'text' => '*Helpful articles:*'
                ]
            ];
            
            foreach ($response['suggested_articles'] as $article) {
                $blocks[] = [
                    'type' => 'section',
                    'text' => [
                        'type' => 'mrkdwn',
                        'text' => "• <{$article['url']}|{$article['title']}>"
                    ]
                ];
            }
        }
        
        return [
            'blocks' => $blocks,
            'response_type' => 'in_channel'
        ];
    }
    
    private function formatForWhatsApp(array $response): array
    {
        $message = $response['reply'];
        
        // Add quick reply buttons for WhatsApp
        $quickReplies = [];
        
        if ($response['escalated']) {
            $quickReplies[] = 'Check ticket status';
        } else {
            $quickReplies = ['More help', 'Speak to human', 'End chat'];
        }
        
        return [
            'text' => $message,
            'quick_replies' => $quickReplies,
        ];
    }
}
```

## Documentation Assistant

### API Documentation Helper

```php
<?php

namespace App\Services;

use RumenX\PhpChatbot\PhpChatbot;

class DocumentationChatbot
{
    private PhpChatbot $chatbot;
    private array $apiDocs;
    
    public function __construct()
    {
        $this->chatbot = new PhpChatbot([
            'model' => 'openai',
            'api_key' => config('services.openai.key'),
            'system_prompt' => $this->getDocumentationPrompt(),
            'temperature' => 0.2, // Very consistent for documentation
        ]);
        
        $this->loadApiDocumentation();
    }
    
    public function handleDocQuery(string $query): array
    {
        // Find relevant documentation sections
        $relevantDocs = $this->findRelevantDocumentation($query);
        
        // Enhance query with documentation context
        $enhancedQuery = $this->buildDocumentationContext($relevantDocs) . 
                        "\n\nUser question: " . $query;
        
        $response = $this->chatbot->sendMessage($enhancedQuery);
        
        return [
            'reply' => $response['reply'],
            'related_docs' => $relevantDocs,
            'code_examples' => $this->extractCodeExamples($response['reply']),
        ];
    }
    
    private function getDocumentationPrompt(): string
    {
        return "You are a technical documentation assistant. Help developers understand:
                - API endpoints and parameters
                - Code examples and usage patterns
                - Best practices and common pitfalls
                - Integration guides and troubleshooting
                
                Always provide accurate, practical answers with code examples when relevant.
                If you reference API endpoints, include the full URL and required parameters.";
    }
    
    private function loadApiDocumentation(): void
    {
        // Load API documentation from various sources
        $this->apiDocs = [
            'endpoints' => $this->loadFromOpenAPI(),
            'examples' => $this->loadCodeExamples(),
            'guides' => $this->loadGuides(),
        ];
    }
    
    private function findRelevantDocumentation(string $query): array
    {
        $relevantDocs = [];
        $queryLower = strtolower($query);
        
        // Search endpoints
        foreach ($this->apiDocs['endpoints'] as $endpoint) {
            $searchText = strtolower($endpoint['path'] . ' ' . $endpoint['description']);
            if ($this->calculateRelevance($queryLower, $searchText) > 0.3) {
                $relevantDocs['endpoints'][] = $endpoint;
            }
        }
        
        // Search examples
        foreach ($this->apiDocs['examples'] as $example) {
            $searchText = strtolower($example['title'] . ' ' . $example['description']);
            if ($this->calculateRelevance($queryLower, $searchText) > 0.3) {
                $relevantDocs['examples'][] = $example;
            }
        }
        
        return $relevantDocs;
    }
    
    private function calculateRelevance(string $query, string $text): float
    {
        $queryWords = explode(' ', $query);
        $textWords = explode(' ', $text);
        
        $intersection = array_intersect($queryWords, $textWords);
        $union = array_unique(array_merge($queryWords, $textWords));
        
        return count($intersection) / count($union);
    }
    
    private function buildDocumentationContext(array $relevantDocs): string
    {
        $context = "Relevant documentation:\n\n";
        
        // Add endpoint information
        if (isset($relevantDocs['endpoints'])) {
            $context .= "API Endpoints:\n";
            foreach ($relevantDocs['endpoints'] as $endpoint) {
                $context .= "- {$endpoint['method']} {$endpoint['path']}\n";
                $context .= "  Description: {$endpoint['description']}\n";
                $context .= "  Parameters: " . json_encode($endpoint['parameters']) . "\n\n";
            }
        }
        
        // Add code examples
        if (isset($relevantDocs['examples'])) {
            $context .= "Code Examples:\n";
            foreach ($relevantDocs['examples'] as $example) {
                $context .= "- {$example['title']}\n";
                $context .= "  {$example['code']}\n\n";
            }
        }
        
        return $context;
    }
    
    private function extractCodeExamples(string $response): array
    {
        // Extract code blocks from response
        preg_match_all('/```(\w+)?\n(.*?)```/s', $response, $matches);
        
        $examples = [];
        for ($i = 0; $i < count($matches[0]); $i++) {
            $examples[] = [
                'language' => $matches[1][$i] ?: 'text',
                'code' => trim($matches[2][$i]),
            ];
        }
        
        return $examples;
    }
}
```

## Multi-language Support

### Translation-Aware Chatbot

```php
<?php

namespace App\Services;

use RumenX\PhpChatbot\PhpChatbot;
use Illuminate\Support\Facades\Cache;

class MultiLanguageChatbot
{
    private array $chatbots = [];
    private string $defaultLanguage = 'en';
    
    public function __construct()
    {
        $this->initializeChatbots();
    }
    
    public function handleMessage(string $message, string $language = null): array
    {
        $language = $language ?: $this->detectLanguage($message);
        $chatbot = $this->getChatbotForLanguage($language);
        
        // Translate message if needed
        if ($language !== $this->defaultLanguage) {
            $translatedMessage = $this->translateToEnglish($message, $language);
            $response = $chatbot->ask($translatedMessage);
            $response['reply'] = $this->translateFromEnglish($response['reply'], $language);
        } else {
            $response = $chatbot->ask($message);
        }
        
        return [
            'reply' => $response['reply'],
            'conversation_id' => $response['conversation_id'],
            'detected_language' => $language,
            'confidence' => $this->getLanguageConfidence($message, $language),
        ];
    }
    
    private function initializeChatbots(): void
    {
        $supportedLanguages = ['en', 'es', 'fr', 'de', 'ja', 'zh'];
        
        foreach ($supportedLanguages as $lang) {
            $this->chatbots[$lang] = new PhpChatbot([
                'model' => 'openai',
                'api_key' => config('services.openai.key'),
                'system_prompt' => $this->getLanguageSpecificPrompt($lang),
                'temperature' => 0.7,
            ]);
        }
    }
    
    private function getLanguageSpecificPrompt(string $language): string
    {
        $prompts = [
            'en' => 'You are a helpful assistant. Respond in English.',
            'es' => 'Eres un asistente útil. Responde en español.',
            'fr' => 'Vous êtes un assistant utile. Répondez en français.',
            'de' => 'Sie sind ein hilfreicher Assistent. Antworten Sie auf Deutsch.',
            'ja' => 'あなたは親切なアシスタントです。日本語で答えてください。',
            'zh' => '你是一个有用的助手。请用中文回答。',
        ];
        
        return $prompts[$language] ?? $prompts['en'];
    }
    
    private function detectLanguage(string $text): string
    {
        // Cache language detection results
        return Cache::remember(
            'lang_detect_' . md5($text),
            3600,
            function () use ($text) {
                return $this->performLanguageDetection($text);
            }
        );
    }
    
    private function performLanguageDetection(string $text): string
    {
        // Simple language detection based on character patterns
        // In production, use a proper language detection service
        
        if (preg_match('/[ñáéíóúü]/i', $text)) {
            return 'es'; // Spanish
        }
        
        if (preg_match('/[àâäçéèêëîïôöùûü]/i', $text)) {
            return 'fr'; // French
        }
        
        if (preg_match('/[äöüß]/i', $text)) {
            return 'de'; // German
        }
        
        if (preg_match('/[\x{4e00}-\x{9faf}]/u', $text)) {
            return 'zh'; // Chinese
        }
        
        if (preg_match('/[\x{3040}-\x{309f}\x{30a0}-\x{30ff}]/u', $text)) {
            return 'ja'; // Japanese
        }
        
        return 'en'; // Default to English
    }
    
    private function getChatbotForLanguage(string $language): PhpChatbot
    {
        return $this->chatbots[$language] ?? $this->chatbots[$this->defaultLanguage];
    }
    
    private function translateToEnglish(string $text, string $fromLanguage): string
    {
        // Use translation service (Google Translate, Azure, etc.)
        return $this->translate($text, $fromLanguage, 'en');
    }
    
    private function translateFromEnglish(string $text, string $toLanguage): string
    {
        return $this->translate($text, 'en', $toLanguage);
    }
    
    private function translate(string $text, string $from, string $to): string
    {
        // Implementation would use actual translation service
        // This is a placeholder
        
        return Cache::remember(
            "translate_{$from}_{$to}_" . md5($text),
            3600,
            function () use ($text, $from, $to) {
                // Call translation API
                return $text; // Placeholder
            }
        );
    }
}
```

## Advanced Integrations

### Webhook Integration System

```php
<?php

namespace App\Services;

use RumenX\PhpChatbot\PhpChatbot;
use Illuminate\Support\Facades\Http;

class WebhookChatbot
{
    private PhpChatbot $chatbot;
    private array $webhooks;
    
    public function __construct()
    {
        $this->chatbot = new PhpChatbot([
            'model' => 'openai',
            'api_key' => config('services.openai.key'),
            'system_prompt' => $this->getWebhookPrompt(),
        ]);
        
        $this->webhooks = config('chatbot.webhooks', []);
    }
    
    public function processMessage(string $message, array $context = []): array
    {
        // Pre-processing webhooks
        $this->triggerWebhooks('pre_process', [
            'message' => $message,
            'context' => $context,
        ]);
        
        // Process with AI
        $response = $this->chatbot->sendMessage($message);
        
        // Post-processing webhooks
        $this->triggerWebhooks('post_process', [
            'message' => $message,
            'response' => $response,
            'context' => $context,
        ]);
        
        // Check for action triggers in response
        $actions = $this->extractActions($response['reply']);
        
        if (!empty($actions)) {
            $response['actions'] = $this->executeActions($actions, $context);
        }
        
        return $response;
    }
    
    private function getWebhookPrompt(): string
    {
        return "You are an intelligent assistant that can trigger actions.
                When appropriate, include action triggers in your response using this format:
                [ACTION:action_name:parameter1,parameter2]
                
                Available actions:
                - [ACTION:send_email:recipient,subject] - Send an email
                - [ACTION:create_ticket:priority,category] - Create support ticket
                - [ACTION:schedule_callback:datetime,phone] - Schedule a callback
                - [ACTION:update_user:field,value] - Update user information";
    }
    
    private function triggerWebhooks(string $event, array $data): void
    {
        if (!isset($this->webhooks[$event])) {
            return;
        }
        
        foreach ($this->webhooks[$event] as $webhook) {
            try {
                Http::timeout(5)->post($webhook['url'], [
                    'event' => $event,
                    'data' => $data,
                    'timestamp' => now()->toISOString(),
                ]);
            } catch (\Exception $e) {
                \Log::warning("Webhook failed: {$webhook['url']}", [
                    'error' => $e->getMessage(),
                ]);
            }
        }
    }
    
    private function extractActions(string $response): array
    {
        preg_match_all('/\[ACTION:([^:]+):([^\]]*)\]/', $response, $matches);
        
        $actions = [];
        for ($i = 0; $i < count($matches[1]); $i++) {
            $actions[] = [
                'name' => $matches[1][$i],
                'parameters' => explode(',', $matches[2][$i]),
            ];
        }
        
        return $actions;
    }
    
    private function executeActions(array $actions, array $context): array
    {
        $results = [];
        
        foreach ($actions as $action) {
            switch ($action['name']) {
                case 'send_email':
                    $results[] = $this->sendEmail($action['parameters'], $context);
                    break;
                case 'create_ticket':
                    $results[] = $this->createTicket($action['parameters'], $context);
                    break;
                case 'schedule_callback':
                    $results[] = $this->scheduleCallback($action['parameters'], $context);
                    break;
                default:
                    $results[] = ['error' => "Unknown action: {$action['name']}"];
            }
        }
        
        return $results;
    }
    
    private function sendEmail(array $params, array $context): array
    {
        [$recipient, $subject] = $params;
        
        try {
            \Mail::to($recipient)->send(new \App\Mail\ChatbotTriggeredEmail([
                'subject' => $subject,
                'context' => $context,
            ]));
            
            return ['status' => 'success', 'action' => 'email_sent'];
        } catch (\Exception $e) {
            return ['status' => 'error', 'message' => $e->getMessage()];
        }
    }
}
```

### Database Integration

```php
<?php

namespace App\Services;

class DatabaseIntegratedChatbot
{
    private PhpChatbot $chatbot;
    
    public function __construct()
    {
        $this->chatbot = new PhpChatbot([
            'model' => 'openai',
            'api_key' => config('services.openai.key'),
            'system_prompt' => $this->getDatabasePrompt(),
        ]);
    }
    
    public function queryWithDatabase(string $query, ?User $user = null): array
    {
        // Analyze query to determine what data might be needed
        $dataContext = $this->buildDataContext($query, $user);
        
        $enhancedQuery = $dataContext . "\n\nUser query: " . $query;
        $response = $this->chatbot->sendMessage($enhancedQuery);
        
        // Execute any database operations mentioned in response
        $dbOperations = $this->extractDatabaseOperations($response['reply']);
        $results = [];
        
        foreach ($dbOperations as $operation) {
            $results[] = $this->executeDatabaseOperation($operation, $user);
        }
        
        return [
            'reply' => $this->replacePlaceholders($response['reply'], $results),
            'conversation_id' => $response['conversation_id'],
            'data_sources' => array_keys($dataContext ? json_decode($dataContext, true) : []),
        ];
    }
    
    private function buildDataContext(string $query, ?User $user): string
    {
        $context = [];
        $queryLower = strtolower($query);
        
        // User-related queries
        if ($user && (strpos($queryLower, 'my ') !== false || strpos($queryLower, 'account') !== false)) {
            $context['user'] = [
                'id' => $user->id,
                'name' => $user->name,
                'email' => $user->email,
                'created_at' => $user->created_at->format('Y-m-d'),
            ];
        }
        
        // Order-related queries
        if (strpos($queryLower, 'order') !== false && $user) {
            $context['recent_orders'] = $user->orders()
                ->latest()
                ->take(5)
                ->get(['id', 'status', 'total', 'created_at'])
                ->toArray();
        }
        
        // Product-related queries
        if (preg_match('/product|item|stock/', $queryLower)) {
            $context['featured_products'] = \App\Models\Product::where('featured', true)
                ->take(10)
                ->get(['id', 'name', 'price', 'stock'])
                ->toArray();
        }
        
        return json_encode($context);
    }
    
    private function getDatabasePrompt(): string
    {
        return "You are a data-aware assistant with access to user information.
                When referencing data, use these placeholders:
                - {{USER_DATA:field}} for user information
                - {{ORDER_DATA:order_id:field}} for order information
                - {{PRODUCT_DATA:product_id:field}} for product information
                
                Example: 'Your order {{ORDER_DATA:123:status}} was placed on {{ORDER_DATA:123:created_at}}'";
    }
    
    private function extractDatabaseOperations(string $response): array
    {
        preg_match_all('/\{\{(\w+)_DATA:([^}]+)\}\}/', $response, $matches);
        
        $operations = [];
        for ($i = 0; $i < count($matches[1]); $i++) {
            $operations[] = [
                'type' => strtolower($matches[1][$i]),
                'params' => explode(':', $matches[2][$i]),
            ];
        }
        
        return array_unique($operations, SORT_REGULAR);
    }
    
    private function executeDatabaseOperation(array $operation, ?User $user): array
    {
        switch ($operation['type']) {
            case 'user':
                return $user ? $user->toArray() : [];
                
            case 'order':
                $orderId = $operation['params'][0];
                $order = $user?->orders()->find($orderId);
                return $order ? $order->toArray() : [];
                
            case 'product':
                $productId = $operation['params'][0];
                $product = \App\Models\Product::find($productId);
                return $product ? $product->toArray() : [];
                
            default:
                return [];
        }
    }
}
```

## Performance Optimization

### Caching Strategy

```php
<?php

namespace App\Services;

use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Redis;

class OptimizedChatbot
{
    private PhpChatbot $chatbot;
    private string $cachePrefix = 'chatbot:';
    
    public function __construct()
    {
        $this->chatbot = new PhpChatbot([
            'model' => 'openai',
            'api_key' => config('services.openai.key'),
        ]);
    }
    
    public function sendMessageWithCaching(string $message, array $options = []): array
    {
        // Create cache key based on message and relevant options
        $cacheKey = $this->generateCacheKey($message, $options);
        
        // Try to get cached response
        if ($cached = $this->getCachedResponse($cacheKey)) {
            return array_merge($cached, ['cached' => true]);
        }
        
        // Get fresh response
        $response = $this->chatbot->sendMessage($message, $options);
        
        // Cache the response
        $this->cacheResponse($cacheKey, $response);
        
        return array_merge($response, ['cached' => false]);
    }
    
    private function generateCacheKey(string $message, array $options): string
    {
        // Create deterministic cache key
        $keyData = [
            'message' => $message,
            'model' => $options['model'] ?? 'default',
            'temperature' => $options['temperature'] ?? 0.7,
            // Don't include conversation_id in cache key for broader caching
        ];
        
        return $this->cachePrefix . md5(json_encode($keyData));
    }
    
    private function getCachedResponse(string $cacheKey): ?array
    {
        return Cache::get($cacheKey);
    }
    
    private function cacheResponse(string $cacheKey, array $response): void
    {
        // Cache for 1 hour by default
        $ttl = config('chatbot.cache.ttl', 3600);
        
        // Don't cache conversation_id as it should be unique
        $cacheable = $response;
        unset($cacheable['conversation_id']);
        
        Cache::put($cacheKey, $cacheable, $ttl);
    }
    
    public function preloadCommonResponses(): void
    {
        $commonQueries = [
            'Hello',
            'How are you?',
            'What can you help me with?',
            'Thank you',
            'Goodbye',
        ];
        
        foreach ($commonQueries as $query) {
            $this->sendMessageWithCaching($query);
        }
    }
    
    public function warmUpCache(array $queries): void
    {
        foreach ($queries as $query) {
            try {
                $this->sendMessageWithCaching($query);
                usleep(100000); // 100ms delay to avoid rate limits
            } catch (\Exception $e) {
                \Log::warning("Failed to warm cache for query: {$query}");
            }
        }
    }
}
```

### Async Processing

```php
<?php

namespace App\Jobs;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;
use RumenX\PhpChatbot\PhpChatbot;

class ProcessChatMessage implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    
    public function __construct(
        private string $message,
        private string $userId,
        private string $channelId,
        private array $options = []
    ) {}
    
    public function handle(): void
    {
        $chatbot = new PhpChatbot([
            'model' => $this->options['model'] ?? 'openai',
            'api_key' => config('services.openai.key'),
        ]);
        
        try {
            $response = $chatbot->ask($this->message, $this->options);
            
            // Send response back to user via WebSocket or other channel
            $this->sendResponseToUser($response);
            
            // Log the interaction
            $this->logInteraction($response);
            
        } catch (\Exception $e) {
            \Log::error('Async chat processing failed', [
                'message' => $this->message,
                'user_id' => $this->userId,
                'error' => $e->getMessage(),
            ]);
            
            // Send error response to user
            $this->sendErrorToUser($e->getMessage());
        }
    }
    
    private function sendResponseToUser(array $response): void
    {
        // WebSocket implementation
        broadcast(new ChatMessageProcessed([
            'user_id' => $this->userId,
            'channel_id' => $this->channelId,
            'response' => $response,
        ]));
    }
    
    private function sendErrorToUser(string $error): void
    {
        broadcast(new ChatMessageFailed([
            'user_id' => $this->userId,
            'channel_id' => $this->channelId,
            'error' => 'Sorry, I encountered an error processing your message.',
        ]));
    }
}

// Usage
class ChatController extends Controller
{
    public function sendMessage(Request $request)
    {
        // Queue the message for async processing
        ProcessChatMessage::dispatch(
            $request->message,
            $request->user()->id,
            $request->channel_id,
            $request->options ?? []
        );
        
        return response()->json([
            'status' => 'queued',
            'message' => 'Your message is being processed...',
        ]);
    }
}
```

## Conversation Memory Examples

### Basic Memory Usage

```php
<?php

use Rumenx\PhpChatbot\PhpChatbot;

// Enable conversation memory
$chatbot = new PhpChatbot(
    apiKey: $_ENV['OPENAI_API_KEY'],
    provider: 'openai',
    enableMemory: true,
    maxHistory: 20
);

// User's unique session
$sessionId = 'user-' . $_SESSION['user_id'];

// First message - chatbot learns user's name
$response = $chatbot->ask('My name is Sarah', sessionId: $sessionId);
echo $response; // "Nice to meet you, Sarah!"

// Follow-up - chatbot remembers
$response = $chatbot->ask('What is my name?', sessionId: $sessionId);
echo $response; // "Your name is Sarah."

// View conversation history
$history = $chatbot->getConversationHistory($sessionId);
foreach ($history as $message) {
    echo "{$message['role']}: {$message['content']}\n";
}
```

### Multi-Turn Customer Support

```php
<?php

class SupportChatbot
{
    private PhpChatbot $chatbot;
    private string $ticketId;
    
    public function __construct(string $ticketId)
    {
        $this->ticketId = $ticketId;
        $this->chatbot = new PhpChatbot(
            apiKey: $_ENV['OPENAI_API_KEY'],
            provider: 'openai',
            enableMemory: true,
            maxHistory: 50 // Longer history for support context
        );
    }
    
    public function handleMessage(string $message): array
    {
        // Use ticket ID as session for context persistence
        $sessionId = "support-ticket-{$this->ticketId}";
        
        try {
            $response = $this->chatbot->ask($message, sessionId: $sessionId);
            
            // Log interaction
            $this->logInteraction($message, $response);
            
            // Check if issue is resolved
            if ($this->isIssueResolved($response)) {
                $this->markTicketResolved();
            }
            
            return [
                'success' => true,
                'response' => $response,
                'ticket_id' => $this->ticketId,
                'message_count' => $this->getMessageCount($sessionId)
            ];
            
        } catch (\Exception $e) {
            return [
                'success' => false,
                'error' => 'Unable to process your message. Please try again.'
            ];
        }
    }
    
    public function getConversationSummary(): array
    {
        $sessionId = "support-ticket-{$this->ticketId}";
        $history = $this->chatbot->getConversationHistory($sessionId);
        
        return [
            'ticket_id' => $this->ticketId,
            'message_count' => count($history),
            'first_message' => $history[0] ?? null,
            'last_message' => end($history) ?: null,
            'full_history' => $history
        ];
    }
    
    public function closeTicket(): void
    {
        $sessionId = "support-ticket-{$this->ticketId}";
        
        // Archive conversation before clearing
        $this->archiveConversation($sessionId);
        
        // Clear memory
        $this->chatbot->clearConversationHistory($sessionId);
    }
    
    private function getMessageCount(string $sessionId): int
    {
        $memory = $this->chatbot->getMemory();
        return $memory ? $memory->getMessageCount($sessionId) : 0;
    }
    
    private function isIssueResolved(string $response): bool
    {
        $resolvedKeywords = ['resolved', 'fixed', 'solved', 'working now'];
        foreach ($resolvedKeywords as $keyword) {
            if (stripos($response, $keyword) !== false) {
                return true;
            }
        }
        return false;
    }
    
    private function logInteraction(string $message, string $response): void
    {
        DB::table('support_interactions')->insert([
            'ticket_id' => $this->ticketId,
            'user_message' => $message,
            'bot_response' => $response,
            'created_at' => now()
        ]);
    }
    
    private function archiveConversation(string $sessionId): void
    {
        $history = $this->chatbot->getConversationHistory($sessionId);
        DB::table('archived_conversations')->insert([
            'session_id' => $sessionId,
            'ticket_id' => $this->ticketId,
            'conversation_data' => json_encode($history),
            'archived_at' => now()
        ]);
    }
    
    private function markTicketResolved(): void
    {
        DB::table('support_tickets')
            ->where('id', $this->ticketId)
            ->update(['status' => 'resolved', 'resolved_at' => now()]);
    }
}

// Usage
$support = new SupportChatbot($_POST['ticket_id']);
$result = $support->handleMessage($_POST['message']);

echo json_encode($result);
```

### E-Commerce Shopping Assistant with Memory

```php
<?php

class ShoppingAssistant
{
    private PhpChatbot $chatbot;
    private string $customerId;
    
    public function __construct(string $customerId)
    {
        $this->customerId = $customerId;
        
        // Configure with file storage
        $this->chatbot = new PhpChatbot(
            apiKey: $_ENV['OPENAI_API_KEY'],
            provider: 'openai',
            config: [
                'memory' => [
                    'enabled' => true,
                    'max_history' => 30,
                    'storage' => 'file',
                    'file_storage' => [
                        'path' => __DIR__ . '/storage/shopping-sessions'
                    ]
                ]
            ]
        );
        
        // Initialize with customer context
        $this->initializeCustomerContext();
    }
    
    public function chat(string $message): array
    {
        $sessionId = "customer-{$this->customerId}";
        
        // Add cart context to the message
        $contextualMessage = $this->addCartContext($message);
        
        $response = $this->chatbot->ask($contextualMessage, sessionId: $sessionId);
        
        // Extract any product recommendations
        $products = $this->extractProductMentions($response);
        
        return [
            'response' => $response,
            'suggested_products' => $products,
            'cart_items' => $this->getCurrentCart(),
            'session_id' => $sessionId
        ];
    }
    
    public function getShoppingHistory(): array
    {
        $sessionId = "customer-{$this->customerId}";
        $history = $this->chatbot->getConversationHistory($sessionId);
        
        $interactions = [];
        for ($i = 0; $i < count($history); $i += 2) {
            if (isset($history[$i]) && isset($history[$i + 1])) {
                $interactions[] = [
                    'question' => $history[$i]['content'],
                    'answer' => $history[$i + 1]['content'],
                    'timestamp' => time()
                ];
            }
        }
        
        return $interactions;
    }
    
    public function clearSession(): void
    {
        $sessionId = "customer-{$this->customerId}";
        $this->chatbot->clearConversationHistory($sessionId);
    }
    
    private function initializeCustomerContext(): void
    {
        $sessionId = "customer-{$this->customerId}";
        $memory = $this->chatbot->getMemory();
        
        // Only initialize if no existing conversation
        if ($memory && $memory->getMessageCount($sessionId) === 0) {
            // Get customer preferences from database
            $customer = $this->getCustomerData();
            
            $context = "Customer preferences: ";
            $context .= "Name: {$customer['name']}, ";
            $context .= "Preferred categories: " . implode(', ', $customer['categories']);
            
            $memory->addMessage($sessionId, 'system', $context);
        }
    }
    
    private function addCartContext(string $message): string
    {
        $cart = $this->getCurrentCart();
        
        if (empty($cart)) {
            return $message;
        }
        
        $context = " [Current cart: ";
        $items = array_map(function($item) {
            return "{$item['name']} (${$item['price']})";
        }, $cart);
        $context .= implode(', ', $items) . "]";
        
        return $message . $context;
    }
    
    private function getCurrentCart(): array
    {
        return $_SESSION['cart'] ?? [];
    }
    
    private function getCustomerData(): array
    {
        return DB::table('customers')
            ->where('id', $this->customerId)
            ->first();
    }
    
    private function extractProductMentions(string $response): array
    {
        // Simple extraction - in production use NLP or structured output
        preg_match_all('/\b[A-Z][a-z]+ [A-Z][a-z]+\b/', $response, $matches);
        return $matches[0] ?? [];
    }
}

// API Endpoint
Route::post('/api/shopping-assistant', function(Request $request) {
    $assistant = new ShoppingAssistant($request->user()->id);
    $result = $assistant->chat($request->input('message'));
    
    return response()->json($result);
});
```

### Redis-Backed High-Performance Chat

```php
<?php

use Rumenx\PhpChatbot\PhpChatbot;

// Production configuration with Redis
$chatbot = new PhpChatbot(
    apiKey: $_ENV['OPENAI_API_KEY'],
    provider: 'openai',
    config: [
        'memory' => [
            'enabled' => true,
            'max_history' => 25,
            'storage' => 'redis',
            'redis_storage' => [
                'host' => $_ENV['REDIS_HOST'],
                'port' => $_ENV['REDIS_PORT'],
                'password' => $_ENV['REDIS_PASSWORD'],
                'database' => 1, // Separate DB for chatbot
                'key_prefix' => 'chat:',
                'ttl' => 3600 // 1 hour sessions
            ]
        ]
    ]
);

// Handle thousands of concurrent users
$sessionId = "user-{$_SESSION['user_id']}";
$response = $chatbot->ask($_POST['message'], sessionId: $sessionId);

echo json_encode([
    'response' => $response,
    'session_id' => $sessionId
]);
```

### Database Storage with Session Analytics

```php
<?php

class AnalyticsChatbot
{
    private PhpChatbot $chatbot;
    private PDO $pdo;
    
    public function __construct()
    {
        // Setup database connection
        $this->pdo = new PDO(
            "mysql:host={$_ENV['DB_HOST']};dbname={$_ENV['DB_NAME']}",
            $_ENV['DB_USER'],
            $_ENV['DB_PASS']
        );
        
        // Configure chatbot with database storage
        $this->chatbot = new PhpChatbot(
            apiKey: $_ENV['OPENAI_API_KEY'],
            provider: 'openai',
            config: [
                'memory' => [
                    'enabled' => true,
                    'max_history' => 40,
                    'storage' => 'database',
                    'database_storage' => [
                        'driver' => 'mysql',
                        'host' => $_ENV['DB_HOST'],
                        'database' => $_ENV['DB_NAME'],
                        'username' => $_ENV['DB_USER'],
                        'password' => $_ENV['DB_PASS'],
                        'table_name' => 'chat_conversations'
                    ]
                ]
            ]
        );
    }
    
    public function chat(string $userId, string $message): array
    {
        $sessionId = "analytics-{$userId}";
        
        $startTime = microtime(true);
        $response = $this->chatbot->ask($message, sessionId: $sessionId);
        $responseTime = microtime(true) - $startTime;
        
        // Track analytics
        $this->trackAnalytics($userId, $message, $response, $responseTime);
        
        return [
            'response' => $response,
            'response_time' => round($responseTime, 3),
            'message_count' => $this->getMessageCount($sessionId)
        ];
    }
    
    public function getConversationMetrics(string $userId): array
    {
        $stmt = $this->pdo->prepare("
            SELECT 
                COUNT(*) as total_messages,
                AVG(response_time) as avg_response_time,
                MAX(created_at) as last_interaction
            FROM chat_analytics
            WHERE user_id = ?
        ");
        $stmt->execute([$userId]);
        
        return $stmt->fetch(PDO::FETCH_ASSOC);
    }
    
    public function getPopularTopics(): array
    {
        $stmt = $this->pdo->query("
            SELECT 
                topic,
                COUNT(*) as count
            FROM chat_analytics
            WHERE created_at > DATE_SUB(NOW(), INTERVAL 7 DAY)
            GROUP BY topic
            ORDER BY count DESC
            LIMIT 10
        ");
        
        return $stmt->fetchAll(PDO::FETCH_ASSOC);
    }
    
    private function trackAnalytics(
        string $userId,
        string $message,
        string $response,
        float $responseTime
    ): void {
        $topic = $this->extractTopic($message);
        
        $stmt = $this->pdo->prepare("
            INSERT INTO chat_analytics 
            (user_id, message, response, topic, response_time, created_at)
            VALUES (?, ?, ?, ?, ?, NOW())
        ");
        
        $stmt->execute([
            $userId,
            $message,
            $response,
            $topic,
            $responseTime
        ]);
    }
    
    private function getMessageCount(string $sessionId): int
    {
        $memory = $this->chatbot->getMemory();
        return $memory ? $memory->getMessageCount($sessionId) : 0;
    }
    
    private function extractTopic(string $message): string
    {
        // Simple keyword extraction
        $keywords = ['support', 'billing', 'technical', 'general'];
        
        foreach ($keywords as $keyword) {
            if (stripos($message, $keyword) !== false) {
                return $keyword;
            }
        }
        
        return 'general';
    }
}

// Usage
$chatbot = new AnalyticsChatbot();

// Handle chat
$result = $chatbot->chat($_SESSION['user_id'], $_POST['message']);
echo json_encode($result);

// Get user metrics
$metrics = $chatbot->getConversationMetrics($_SESSION['user_id']);
```

### Session Management and Cleanup

```php
<?php

class SessionManager
{
    private PhpChatbot $chatbot;
    
    public function __construct(PhpChatbot $chatbot)
    {
        $this->chatbot = $chatbot;
    }
    
    /**
     * Clean up old sessions (for file/database storage)
     */
    public function cleanupOldSessions(int $daysOld = 7): int
    {
        $memory = $this->chatbot->getMemory();
        if (!$memory) {
            return 0;
        }
        
        $storage = $memory->getStorage();
        $cleaned = 0;
        
        // For file storage
        if ($storage instanceof \Rumenx\PhpChatbot\Support\Storage\FileStorage) {
            $path = $storage->getStoragePath();
            $files = glob("{$path}/*.json");
            
            foreach ($files as $file) {
                if (filemtime($file) < time() - ($daysOld * 86400)) {
                    $sessionId = basename($file, '.json');
                    if ($this->chatbot->clearConversationHistory($sessionId)) {
                        $cleaned++;
                    }
                }
            }
        }
        
        // For database storage
        if ($storage instanceof \Rumenx\PhpChatbot\Support\Storage\DatabaseStorage) {
            // Implement database cleanup query
            $pdo = $storage->getPdo();
            $stmt = $pdo->prepare("
                DELETE FROM chatbot_conversations 
                WHERE updated_at < DATE_SUB(NOW(), INTERVAL ? DAY)
            ");
            $stmt->execute([$daysOld]);
            $cleaned = $stmt->rowCount();
        }
        
        return $cleaned;
    }
    
    /**
     * Archive active sessions
     */
    public function archiveSession(string $sessionId): bool
    {
        $history = $this->chatbot->getConversationHistory($sessionId);
        
        if (empty($history)) {
            return false;
        }
        
        // Save to archive table
        DB::table('archived_conversations')->insert([
            'session_id' => $sessionId,
            'conversation_data' => json_encode($history),
            'message_count' => count($history),
            'archived_at' => now()
        ]);
        
        // Clear active session
        return $this->chatbot->clearConversationHistory($sessionId);
    }
    
    /**
     * Restore archived session
     */
    public function restoreSession(string $sessionId): bool
    {
        $archived = DB::table('archived_conversations')
            ->where('session_id', $sessionId)
            ->first();
            
        if (!$archived) {
            return false;
        }
        
        $history = json_decode($archived->conversation_data, true);
        $memory = $this->chatbot->getMemory();
        
        foreach ($history as $message) {
            $memory->addMessage(
                $sessionId,
                $message['role'],
                $message['content']
            );
        }
        
        return true;
    }
    
    /**
     * Get session statistics
     */
    public function getSessionStats(string $sessionId): array
    {
        $history = $this->chatbot->getConversationHistory($sessionId);
        
        if (empty($history)) {
            return ['exists' => false];
        }
        
        $userMessages = array_filter($history, fn($m) => $m['role'] === 'user');
        $assistantMessages = array_filter($history, fn($m) => $m['role'] === 'assistant');
        
        return [
            'exists' => true,
            'total_messages' => count($history),
            'user_messages' => count($userMessages),
            'assistant_messages' => count($assistantMessages),
            'avg_message_length' => array_sum(array_map(
                fn($m) => strlen($m['content']), 
                $history
            )) / count($history),
            'first_message_at' => $history[0]['timestamp'] ?? null,
            'last_message_at' => end($history)['timestamp'] ?? null
        ];
    }
}

// Cron job for cleanup
$chatbot = new PhpChatbot(/* config */);
$manager = new SessionManager($chatbot);

// Clean sessions older than 30 days
$cleaned = $manager->cleanupOldSessions(30);
echo "Cleaned {$cleaned} old sessions\n";
```

---

These examples demonstrate real-world implementations of php-chatbot across various use cases. Each example includes production-ready patterns, error handling, and optimization strategies that you can adapt for your specific requirements.

**Next recommended reading:** [Best Practices](Best-Practices) for development and deployment guidelines.

---

**Next:** [Best Practices](Best-Practices)
