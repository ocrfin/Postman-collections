# Holistiplan Public API V2 — Postman Collection

Official Postman collection for the [Holistiplan](https://www.holistiplan.com) public REST API (V2).

This collection is automatically kept in sync with the latest API endpoints.

## Prerequisites

- [Postman](https://www.postman.com/downloads/) (desktop app or web)
- Holistiplan API credentials (`client_id` and `client_secret`) — contact [support@holistiplan.com](mailto:support@holistiplan.com) to request access

## Getting Started

### 1. Import the Collection

- Open Postman and click **Import** (top-left)
- Select or drag in `Holistiplan-API-V2.postman_collection.json`

### 2. Import an Environment

Import the environment file that matches your target:

| Environment | File | Description |
|---|---|---|
| **Production** | `Holistiplan-API-V2-Production.postman_environment.json` | Live API |
| **Staging** | `Holistiplan-API-V2-Staging.postman_environment.json` | Pre-release testing |

### 3. Select the Environment

Use the **environment dropdown** in the top-right corner of Postman to select the environment you imported (e.g., "Holistiplan API V2 - Production").

### 4. Add Your Credentials

Click the **eye icon** next to the environment dropdown, then set the **Current value** for:

| Variable | Value |
|---|---|
| `client_id` | Your OAuth2 client ID |
| `client_secret` | Your OAuth2 client secret |

### 5. Authenticate

Open the **Authentication** folder in the collection sidebar and send the **Get Access Token** request. On a successful response, the `access_token` variable is automatically saved — all other requests in the collection will use it for authentication.

When your token expires, simply re-send the **Get Access Token** request to refresh it.

### 6. Explore the API

All endpoints are organized into folders by resource (Households, Clients, Users, etc.). Select any request, review the pre-filled parameters, and click **Send**.

## Collection Variables

These variables are defined at the collection level and populated by the selected environment:

| Variable | Description |
|---|---|
| `base_url` | API base URL (set by environment) |
| `token_url` | OAuth2 token endpoint (set by environment) |
| `client_id` | Your OAuth2 client ID |
| `client_secret` | Your OAuth2 client secret |
| `access_token` | Bearer token (auto-populated after authentication) |

## API Documentation

Full interactive API documentation is available at:

https://app.holistiplan.com/api/public/docs/v2/

> **Note:** You must be logged in to your Holistiplan account to access the documentation.

## Support

For API access, credentials, or questions:

- Email: [support@holistiplan.com](mailto:support@holistiplan.com)
- Documentation: https://app.holistiplan.com/api/public/docs/v2/ (login required)
