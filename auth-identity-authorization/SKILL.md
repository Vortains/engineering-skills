---
name: auth-identity-authorization
description: Reference skill for authentication, OAuth2/OIDC, JWTs, Firebase Auth, Keycloak, and policy-based authorization with OPA. Use when implementing login flows, validating JWTs, configuring OIDC clients, managing Firebase Admin auth, setting up Keycloak realms, or writing Rego authorization policies.
---

# Authentication, Identity & Authorization

Reference guide synthesizing patterns from:
- `firebase/firebase-admin-node`
- `firebase/quickstart-js`
- `panva/openid-client`
- `keycloak/keycloak`
- `open-policy-agent/opa`
- `auth0/node-jsonwebtoken`

## 1. OAuth 2.0 & OIDC (`panva/openid-client`)
- **Flow Selection**: Use Authorization Code Flow with **PKCE** (`code_challenge_method: S256`) for SPAs, mobile, and confidential web apps; never use Implicit Flow.
- **Validation**: Verify `state`, `nonce`, `iss`, `aud`, `exp`, and signature via JWKS discovery (`/.well-known/openid-configuration`).
- **Token Handling**: Keep refresh tokens server-side (BFF pattern) or in `HttpOnly`, `Secure`, `SameSite=Lax/Strict` cookies; never store long-lived tokens in `localStorage`.

## 2. JWT Signing & Verification (`auth0/node-jsonwebtoken`)
- **Algorithm Pinning**: Explicitly specify allowed `algorithms` (e.g., `['RS256']` or `['EdDSA']`) during `jwt.verify()`; never accept `alg: "none"` or mix symmetric/asymmetric keys.
- **Claims**: Always validate `iss`, `aud`, `exp`, and `nbf` with minimal `clockTolerance`. Keep payloads small and free of sensitive PII.
- **Key Rotation**: Use `kid` headers with a JWKS endpoint and cache keys with bounded TTL + refresh on unknown `kid`.

## 3. Firebase Auth (`firebase-admin-node`, `quickstart-js`)
- **Server Verification**: Always verify client ID tokens on the backend with `getAuth().verifyIdToken(idToken, true)` (second arg checks revocation).
- **Custom Claims**: Use `setCustomUserClaims()` for RBAC roles/tenants (keep under 1000 bytes); force client token refresh (`getIdToken(true)`) after claim updates.
- **Session Cookies**: For SSR apps, exchange short-lived ID tokens for `createSessionCookie()` with `HttpOnly` cookies.

## 4. Identity Provider (`keycloak/keycloak`)
- **Realm Isolation**: Separate environments or tenants by Realm; manage realms declaratively via Realm Export/Terraform rather than manual UI clicks.
- **Client Scopes & Mappers**: Minimize default token size by attaching protocol mappers to optional client scopes.
- **Security**: Enable brute-force detection, short access token lifespans (1–5 min), and refresh token rotation.

## 5. Policy-Based Authorization (`open-policy-agent/opa`)
- **Decouple Policy from Code**: Express RBAC/ABAC/ReBAC rules in Rego (`package authz`, `default allow := false`).
- **Input Contract**: Pass structured `input` (`subject`, `action`, `resource`, `context`) and evaluate via OPA sidecar/REST API or compiled Wasm.
- **Testing**: Write unit tests (`*_test.rego`) for every policy rule covering allow, deny, and edge cases; run `opa test` in CI.
