# API Documentation Sample

## AuthFlow API Reference

This sample demonstrates REST API documentation for a user authentication service. It includes endpoint specifications, request/response examples, error handling, and authentication flows.

**Documentation Type:** API Reference
**Audience:** Backend developers, integration engineers
**Skills Demonstrated:** Technical accuracy, code examples, error taxonomy, developer experience

---

# AuthFlow API v2.0

AuthFlow provides secure user authentication via REST API. This documentation covers user registration, login, token management, and two-factor authentication endpoints.

## Base URL

```
Production: https://api.authflow.io/v2
Sandbox:    https://sandbox.authflow.io/v2
```

## Authentication

All API requests require a Bearer token in the `Authorization` header:

```bash
Authorization: Bearer <your_api_key>
```

Obtain your API key from the [AuthFlow Dashboard](https://dashboard.authflow.io/api-keys).

---

## Endpoints

### User Registration

Creates a new user account.

```
POST /users/register
```

#### Request Headers

| Header | Type | Required | Description |
|--------|------|----------|-------------|
| `Authorization` | string | Yes | Bearer token |
| `Content-Type` | string | Yes | Must be `application/json` |
| `X-Request-ID` | string | No | Unique request identifier for tracing |

#### Request Body

```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "name": "Jane Doe",
  "metadata": {
    "referral_source": "google",
    "plan": "premium"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `email` | string | Yes | Valid email address. Must be unique. |
| `password` | string | Yes | Minimum 8 characters. Must include uppercase, lowercase, and number. |
| `name` | string | Yes | User's display name. 2-100 characters. |
| `metadata` | object | No | Custom key-value pairs for your application. |

#### Response

**201 Created**

```json
{
  "id": "usr_7x9kLmNp2vQr",
  "email": "user@example.com",
  "name": "Jane Doe",
  "email_verified": false,
  "created_at": "2024-01-15T10:30:00Z",
  "metadata": {
    "referral_source": "google",
    "plan": "premium"
  }
}
```

#### Error Responses

| Status | Code | Description |
|--------|------|-------------|
| 400 | `invalid_email` | Email format is invalid |
| 400 | `weak_password` | Password does not meet complexity requirements |
| 409 | `email_exists` | An account with this email already exists |
| 429 | `rate_limited` | Too many requests. Retry after the time specified in `Retry-After` header |

**Example Error Response:**

```json
{
  "error": {
    "code": "email_exists",
    "message": "An account with this email already exists",
    "details": {
      "email": "user@example.com"
    }
  }
}
```

---

### User Login

Authenticates a user and returns access and refresh tokens.

```
POST /users/login
```

#### Request Body

```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

#### Response

**200 OK**

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "ref_8mPqWxYz3nKj",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": {
    "id": "usr_7x9kLmNp2vQr",
    "email": "user@example.com",
    "name": "Jane Doe"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `access_token` | string | JWT for authenticating API requests. Valid for 1 hour. |
| `refresh_token` | string | Token for obtaining new access tokens. Valid for 30 days. |
| `expires_in` | integer | Access token lifetime in seconds |

#### Error Responses

| Status | Code | Description |
|--------|------|-------------|
| 401 | `invalid_credentials` | Email or password is incorrect |
| 403 | `account_locked` | Account locked due to too many failed attempts |
| 403 | `email_not_verified` | Email verification required before login |

---

### Refresh Token

Exchanges a refresh token for a new access token.

```
POST /tokens/refresh
```

#### Request Body

```json
{
  "refresh_token": "ref_8mPqWxYz3nKj"
}
```

#### Response

**200 OK**

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 3600
}
```

#### Error Responses

| Status | Code | Description |
|--------|------|-------------|
| 401 | `token_expired` | Refresh token has expired. User must log in again. |
| 401 | `token_revoked` | Refresh token was revoked |

---

### Enable Two-Factor Authentication

Initiates 2FA setup and returns a TOTP secret.

```
POST /users/{user_id}/2fa/enable
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | string | The user's unique identifier |

#### Response

**200 OK**

```json
{
  "secret": "JBSWY3DPEHPK3PXP",
  "qr_code_url": "https://api.authflow.io/v2/qr/totp/usr_7x9kLmNp2vQr",
  "backup_codes": [
    "a1b2c3d4",
    "e5f6g7h8",
    "i9j0k1l2",
    "m3n4o5p6",
    "q7r8s9t0"
  ]
}
```

> **Important:** Store `backup_codes` securely. They cannot be retrieved after this response.

---

### Verify 2FA Code

Validates a TOTP code from the user's authenticator app.

```
POST /users/{user_id}/2fa/verify
```

#### Request Body

```json
{
  "code": "123456"
}
```

#### Response

**200 OK**

```json
{
  "verified": true,
  "2fa_enabled": true
}
```

#### Error Responses

| Status | Code | Description |
|--------|------|-------------|
| 400 | `invalid_code` | The provided code is incorrect or expired |
| 400 | `code_already_used` | This code was already used. Wait for a new code. |

---

## Code Examples

### Python

```python
import requests

API_KEY = "your_api_key"
BASE_URL = "https://api.authflow.io/v2"

def register_user(email, password, name):
    response = requests.post(
        f"{BASE_URL}/users/register",
        headers={
            "Authorization": f"Bearer {API_KEY}",
            "Content-Type": "application/json"
        },
        json={
            "email": email,
            "password": password,
            "name": name
        }
    )
    response.raise_for_status()
    return response.json()

# Example usage
user = register_user("jane@example.com", "SecurePass123!", "Jane Doe")
print(f"User created: {user['id']}")
```

### JavaScript (Node.js)

```javascript
const axios = require('axios');

const API_KEY = 'your_api_key';
const BASE_URL = 'https://api.authflow.io/v2';

async function loginUser(email, password) {
  const response = await axios.post(`${BASE_URL}/users/login`, {
    email,
    password
  }, {
    headers: {
      'Authorization': `Bearer ${API_KEY}`,
      'Content-Type': 'application/json'
    }
  });

  return response.data;
}

// Example usage
loginUser('jane@example.com', 'SecurePass123!')
  .then(data => console.log('Access token:', data.access_token))
  .catch(err => console.error('Login failed:', err.response.data));
```

### cURL

```bash
curl -X POST https://api.authflow.io/v2/users/login \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"email": "jane@example.com", "password": "SecurePass123!"}'
```

---

## Rate Limits

| Endpoint | Limit | Window |
|----------|-------|--------|
| `/users/register` | 10 requests | per minute |
| `/users/login` | 20 requests | per minute |
| `/tokens/refresh` | 60 requests | per minute |
| All other endpoints | 100 requests | per minute |

When rate limited, the API returns `429 Too Many Requests` with a `Retry-After` header indicating when to retry.

---

## Webhooks

AuthFlow can send real-time notifications to your server for account events.

### Supported Events

| Event | Description |
|-------|-------------|
| `user.created` | A new user registered |
| `user.login` | A user logged in |
| `user.password_changed` | A user changed their password |
| `2fa.enabled` | A user enabled two-factor authentication |
| `2fa.disabled` | A user disabled two-factor authentication |

### Webhook Payload

```json
{
  "id": "evt_9xKlMnPq2rSt",
  "type": "user.login",
  "created_at": "2024-01-15T10:35:00Z",
  "data": {
    "user_id": "usr_7x9kLmNp2vQr",
    "ip_address": "192.168.1.1",
    "user_agent": "Mozilla/5.0..."
  }
}
```

### Verifying Webhook Signatures

All webhooks include an `X-AuthFlow-Signature` header containing an HMAC-SHA256 signature. Verify this signature using your webhook secret:

```python
import hmac
import hashlib

def verify_signature(payload, signature, secret):
    expected = hmac.new(
        secret.encode(),
        payload.encode(),
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, signature)
```

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 2.0 | 2024-01-15 | Added 2FA endpoints, webhook signatures |
| 1.5 | 2023-09-01 | Added rate limiting, refresh tokens |
| 1.0 | 2023-06-01 | Initial release |
