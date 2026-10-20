# Configuration Reference

MAP reads settings from the server-side environment. Never commit live credentials or paste secrets into issue reports.

## Multi-panel configuration

Each panel should have a unique stable ID. Tool calls use that ID to select the target instance.

Common fields in provider-aware builds include:

| Field | Purpose |
|---|---|
| id | Unique short ID used by tool calls. |
| name | Human-readable label. |
| base_url | HTTPS panel origin, without credentials, query, or fragment. |
| provider | Provider adapter name, where supported. |
| panel_version | Optional version hint for version-specific behavior. |
| client_api_key | Pterodactyl-compatible Client API key. |
| application_api_key | Pterodactyl-compatible Application API key. |
| admin_api_key | Admin API credential only for versions that support it. |
| api_key | Generic provider key where used. |
| auth_type | Provider-specific authentication mode, if implemented. |
| api_base_path | API prefix for supported generic REST configurations. |

Exact fields vary by release. The installed .env.example and configuration code are canonical; do not assume every provider accepts every field.

## Common environment settings

| Variable | Purpose |
|---|---|
| MAP_HOST | Bind address. Prefer 127.0.0.1 behind a reverse proxy. |
| MAP_PORT | HTTP port; current default is 8765. |
| MAP_MCP_BEARER_TOKEN | Strong bearer token for protected HTTP deployments where supported. |
| MAP_MAX_RESPONSE_CHARS | Caps large text responses. |
| MAP_MAX_INLINE_FILE_BYTES | Caps inline transfer sizes. |
| MAP_TRUSTED_WINGS_HOSTS | Comma-separated exact Wings hostnames permitted for transfers. |
| CURL_CFFI_IMPERSONATE | Optional TLS client impersonation profile where supported. |

Check the current .env.example for the complete list and defaults.

## Credentials
- Prefer separate keys per panel and environment.
- Use minimum required scopes and permissions.
- Use hidden/interactive configuration tooling when provided.
- Restrict environment file permissions to root and the service account.
- Never include keys in examples, screenshots, test fixtures, or CI logs.
- Rotate any credential exposed in a commit or log.

## Versions and API prefixes

Pterodactyl-compatible endpoints commonly use /api/client and /api/application; /api/admin is version-specific. Generic REST and third-party APIs may use different prefixes. Do not duplicate prefixes if the chosen adapter adds them automatically. Always check the active tool schema and vendor documentation.

## Validate a configuration

1. Parse test configuration with fake credentials.
2. Call list_panels and verify target IDs, providers, and authentication readiness.
3. Check a harmless read endpoint.
4. Ensure invalid credentials yield a safe error.
5. Check returned data and logs for leaked secrets.
