# Exercise 1 — URL Shortener

## Context

Your team needs to build a service similar to bit.ly that converts long URLs into short links.

The service must allow users to generate a short URL and later redirect users to the original URL.

## Requirements

Implement a REST API with the following endpoints.

### Create Short URL
**POST** `/shorten`

#### Request:
```json
{
  "url": "https://example.com/articles/how-to-build-an-api"
}
```

#### Response:
```json
{
  "short_url": "http://short.ly/abc123"
}
```

### Redirect
**GET** `/{short_code}`

#### Behavior:
Redirect the client to the original URL.

### Analytics
**GET** `/stats/{short_code}`

#### Response:
```json
{
  "url": "https://example.com/articles/how-to-build-an-api",
  "clicks": 42,
  "created_at": "2026-03-11T10:00:00Z"
}
```

## Constraints

The system should handle:
- **1,000 requests per second**

## Bonus
- URL expiration
- Rate limiting
- Caching
