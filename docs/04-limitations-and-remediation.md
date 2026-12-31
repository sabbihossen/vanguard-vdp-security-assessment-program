# Limitations and Defensive Recommendations

## Assessment limitations

- Dynamic authenticated application testing was not performed.
- Authentication bypass, IDOR/BOLA, SQL injection, SSRF, privilege escalation, and business-logic testing were not performed.
- The HTML review was limited to a downloaded public document and selected patterns.
- Comprehensive JavaScript bundle/source-map analysis was not documented as completed.
- Production exploitation was not performed.
- The assessment is not a comprehensive security audit of all Vanguard systems.

## Recommended areas for future authorized assessment

1. **Authentication and session security:** review MFA enforcement, session lifecycle, cookie flags, logout invalidation, recovery flows, and rate limiting where permitted.
2. **Authorization:** verify server-side object- and function-level authorization using approved test accounts and non-sensitive test data.
3. **API security:** document endpoint inventory, authentication requirements, authorization boundaries, and input validation without accessing real user data.
4. **Injection prevention:** use parameterized queries and context-aware output encoding; validate with safe test cases in an authorized environment.
5. **SSRF protection:** enforce destination allowlists, block private/link-local ranges where appropriate, and validate redirects and DNS resolution.
6. **Secrets management:** prevent secrets from entering client bundles, logs, repositories, and public configuration; rotate any exposed credentials.
7. **Transport security:** maintain modern TLS configuration, HSTS, and secure cookie settings; validate configuration with an appropriately scoped review.
8. **Frontend dependencies:** maintain an inventory, monitor advisories, and update dependencies through a tested release process.

These are general defensive recommendations, not evidence that the corresponding weaknesses were found in the target.
