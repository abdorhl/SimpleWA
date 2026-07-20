# PHP and Laravel client guide

This guide uses Guzzle to create a reusable client for PHP 8.1 and newer. The same client can be registered as a singleton in Laravel's service container.

## Prerequisites

- PHP 8.1+
- Composer
- A connected SimpleWA session
- An API key generated under **Dashboard → Settings → API Key**

```bash
composer require guzzlehttp/guzzle:^7.9

export SIMPLEWA_API_KEY="swa_live_..."
export SIMPLEWA_SESSION_ID="your-session-uuid"
```

## Reusable client

```php
<?php

use GuzzleHttp\Client;

final class SimpleWAClient
{
    private Client $http;

    public function __construct(string $apiKey, string $baseUrl = 'https://simplewa.com')
    {
        $this->http = new Client([
            'base_uri' => $baseUrl,
            'timeout' => 15,
            'headers' => [
                'X-API-Key' => $apiKey,
                'Accept' => 'application/json',
            ],
        ]);
    }

    private function post(string $path, array $body): array
    {
        $response = $this->http->post($path, ['json' => $body]);
        return json_decode((string) $response->getBody(), true, 512, JSON_THROW_ON_ERROR);
    }

    public function sendText(string $sessionId, string $to, string $body): array
    {
        $session = rawurlencode($sessionId);
        return $this->post("/api/saas/gateway/sessions/{$session}/message", compact('to', 'body'));
    }

    public function sendMedia(string $sessionId, array $body): array
    {
        $session = rawurlencode($sessionId);
        return $this->post("/api/saas/gateway/sessions/{$session}/send-media", $body);
    }

    public function sendLocation(string $sessionId, array $body): array
    {
        $session = rawurlencode($sessionId);
        return $this->post("/api/saas/gateway/sessions/{$session}/send-location", $body);
    }
}
```

## Send text

```php
$client = new SimpleWAClient($_ENV['SIMPLEWA_API_KEY']);

$result = $client->sendText(
    $_ENV['SIMPLEWA_SESSION_ID'],
    '15551234567',
    'Hello from SimpleWA and PHP!',
);
```

## Send a document

```php
$client->sendMedia($_ENV['SIMPLEWA_SESSION_ID'], [
    'to' => '15551234567',
    'base64' => base64_encode(file_get_contents('invoice.pdf')),
    'mimetype' => 'application/pdf',
    'filename' => 'invoice.pdf',
    'caption' => 'Your invoice',
]);
```

## Send a location

```php
$client->sendLocation($_ENV['SIMPLEWA_SESSION_ID'], [
    'to' => '15551234567',
    'latitude' => 40.7128,
    'longitude' => -74.0060,
    'description' => 'Meeting point',
]);
```

## Laravel registration

```php
// app/Providers/AppServiceProvider.php
$this->app->singleton(SimpleWAClient::class, fn () => new SimpleWAClient(
    config('services.simplewa.api_key'),
));
```

```php
// config/services.php
'simplewa' => [
    'api_key' => env('SIMPLEWA_API_KEY'),
],
```

Catch `GuzzleHttp\Exception\ClientException` for `4xx` responses, `ServerException` for `5xx` responses, and `ConnectException` for timeouts or network failures. Never log the API key or blindly retry permanent `4xx` failures.

See [Webhooks](webhooks.md), [Sending messages](sending-messages.md), and the full [API reference](api-reference.md).

