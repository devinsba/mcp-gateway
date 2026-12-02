# The Gateway is its own OAuth 2.1 authorization server, federating to generic OIDC

In multi-user mode the Gateway is its own OAuth 2.1 authorization server for Clients and federates user login to any generic OIDC provider (Keycloak is only the default example, not a dependency). The provider is only the front door; Upstream credentials stay in the Gateway's Secret backend.

## Consequences

- The canonical user ID is issuer plus subject, never email, since emails change and differ across providers.
- A Local admin account (direct login, outside OIDC) bootstraps the system and is the break-glass account when the provider is down or misconfigured. Its logins are recorded prominently.
- Admin can also come from a configurable claim, role or group, since providers differ.
