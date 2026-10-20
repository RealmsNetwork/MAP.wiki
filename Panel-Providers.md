# Panel Providers and Compatibility

MAP routes requests according to the selected provider. “Multi-panel” means one MAP installation can connect to multiple panel instances; it does not mean every panel implements identical endpoints.

## Compatibility overview

| Provider | Integration approach | Compatibility notes |
|---|---|---|
| Pterodactyl 1.x | Client and Application APIs | Do not assume the Admin API exists on 1.x. |
| Pterodactyl 2.x | Client, Application, and supported Admin APIs | Admin actions require the matching API key and permissions. |
| Pelican | Pterodactyl-compatible APIs where exposed | Verify endpoint and permission behavior for the installed version. |
| MCSManager | Native adapter | Routes, token requirements, and actions can differ by version. |
| AMP / CubeCoders | Native session-based adapter | Session authentication and API methods are distinct from bearer APIs. |
| Other REST panels | Generic native REST adapter where supported | Caller must know the vendor's path, method, auth scheme, and schema. |

This is an integration overview, not a guarantee that every operation exists in every build. Use the current README, installed tool schemas, source code, and tests as the source of truth.

## Pterodactyl 1.x versus 2.x

The Client API and Application API are separate. A user-facing server listing is available through the Client API at GET /api/client. It is incorrect to force every older installation through a newer Admin endpoint. The Application API is used for panel-level operations exposed to the token. Admin API availability depends on the installed Pterodactyl version.

A Client key and an Application key have different scopes. Admin calls should not silently fall back to a Client key. If an installed version lacks an API namespace, MAP should report the limitation rather than inventing a route.

## MCSManager

MCSManager has its own API and authentication conventions. Use the native adapter and verify the documented API version installed on the target. Do not assume Pterodactyl paths work for MCSManager. Test listing, power, console, and logs independently before production use.

## AMP / CubeCoders

AMP uses native session-oriented API calls. Its session lifecycle differs from bearer-token APIs. Protect credentials and session material, and confirm that a requested action is implemented in the deployed MAP build.

## Generic REST routing

The generic adapter can cover a documented HTTPS API when its auth mechanism, prefix, methods, and request schemas are compatible with the adapter. It does not automatically create dedicated server tools or normalize vendor-specific data.

Crafty Controller, PufferPanel, and similar projects have different APIs. Treat them as generic REST integrations unless a dedicated, tested adapter is explicitly present in the current source and test suite.

## Add a provider adapter

1. Record supported panel versions and link official API documentation.
2. Implement the adapter in its own module.
3. Reuse URL validation, timeouts, secret redaction, request-size limits, and safe error handling.
4. Register only actions actually implemented for that provider.
5. Test success, auth failures, missing resources, invalid payloads, redirects, timeouts, and redaction using mocked HTTP.
6. Document version coverage and unsupported features.
7. Run CI and security workflows before merge.
