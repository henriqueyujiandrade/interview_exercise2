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
