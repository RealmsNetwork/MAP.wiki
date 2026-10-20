# Security Model

MAP is a privileged bridge between MCP callers and panel APIs. Treat any connected MCP client as able to invoke every tool it is permitted to see unless a separate, tested authorization layer restricts it.

## Boundaries
- Panel API keys define panel-side authorization; MAP cannot safely elevate their permissions.
- MCP access may enable server power changes, console commands, file writes/deletes, backup deletion, and generic mutating API calls.
- Network egress and signed transfer URLs must be validated to prevent SSRF and credential forwarding.
- Keys, tokens, cookies, session identifiers, and signed URLs must not appear in output or logs.
- Panel-admin API access is not equivalent to SSH or operating-system root access.

## Deployment rules

1. Bind to loopback by default.
2. Require TLS and strong authentication before remote access.
3. Use least-privilege credentials.
4. Restrict generic requests to configured providers and HTTPS origins.
5. Bound methods, paths, request sizes, timeouts, responses, and file transfers.
6. Validate panel IDs, provider IDs, and server identifiers.
7. Disable unsafe redirects where they could forward credentials.
8. Trust only exact Wings hostnames controlled by the operator.
9. Keep secrets outside Git and restrict environment file permissions.
10. Test destructive actions on a disposable panel first.

## File transfers

Signed URLs are credentials. Never expose them to the MCP caller or logs. Only allow HTTPS and explicitly trusted hostnames; reject private/reserved addresses where applicable. Stream downloads and enforce a hard size cap instead of trusting Content-Length alone.

## Error handling and redaction

Errors should provide useful diagnostics without echoing secrets, session cookies, signed URLs, authorization headers, or unbounded HTML responses. Sanitize nested JSON and URL query parameters as well as top-level fields.

## Vulnerability reports

Use the repository's private vulnerability reporting feature when available. Include affected version/commit, impact, sanitized logs, and safe reproduction steps. Never publish live credentials or exploit details before a fix is available.

## Limitations

Bearer authentication alone may not provide per-user tool authorization or audit identity. Use MAP only within a trusted client boundary and consider network restrictions plus independent panel-side permission controls.
