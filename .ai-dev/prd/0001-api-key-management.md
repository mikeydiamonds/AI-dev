# PRD: API Key Management Dashboard

## Introduction/Overview

Currently, our SaaS platform has API access, but key management is manual and insecure, leading to support tickets and security concerns. This feature introduces a self-service API Key Management Dashboard that allows users to securely generate, view, rotate, revoke, and monitor their API keys.

The goal is to provide developers and administrators with a secure, user-friendly interface to manage API authentication credentials, reducing support burden and improving overall API security.

## Goals

1. **Enable self-service API key management** - Allow users to create and manage their own API keys without contacting support
2. **Improve API security** - Implement secure key storage (hashing), one-time display, and revocation capabilities
3. **Reduce support tickets** - Decrease API access-related support requests by 50% within 3 months of launch
4. **Provide usage visibility** - Give users basic insights into their API key usage (request counts, last used)
5. **Prevent unauthorized access** - Enable users to immediately revoke compromised keys

## User Stories

1. **As a developer**, I want to generate a new API key with a custom name, so that I can integrate my application with the platform API.

2. **As a developer**, I want to see my API key value only once during creation, so that I'm forced to store it securely from the start.

3. **As an administrator**, I want to view all API keys for my account with masked values, so that I can audit which keys are active without exposing sensitive data.

4. **As a developer**, I want to rotate an existing API key while keeping the same key ID, so that I can update my integration without changing references.

5. **As a security-conscious user**, I want to immediately revoke an API key if it's been compromised, so that unauthorized access stops instantly.

6. **As a user**, I want to see when each API key was last used and how many requests it has made, so that I can identify unused or suspicious keys.

7. **As a developer**, I want to set an expiration date on API keys, so that temporary integrations don't leave permanent access vectors.

8. **As a user**, I want to copy API keys to my clipboard with one click, so that I can easily paste them into my configuration files.

9. **As a developer**, I want confirmation modals before revoking or rotating keys, so that I don't accidentally break my production integration.

10. **As an administrator**, I want to distinguish between active and revoked keys in the dashboard, so that I can quickly understand the current state of API access.

## Functional Requirements

### Key Generation
1. The system **must** allow users to create new API keys from the Account Settings page.
2. The system **must** require users to provide a custom name for each API key (for identification purposes).
3. The system **must** allow users to optionally set an expiration date during key creation.
4. The system **must** display the full API key value exactly once, immediately after creation, with a clear warning that it won't be shown again.
5. The system **must** hash API keys before storing them in the database (using a cryptographically secure algorithm).
6. The system **must** set a default rate limit of 100 requests per minute for each newly created key.

### Key Viewing
7. The system **must** display all API keys in a table format on the dashboard.
8. The table **must** show: key name, masked key value (e.g., `sk_live_****1234`), creation date, expiration date (if set), status (active/revoked), last used timestamp, and total request count.
9. The system **must** mask key values by default, showing only the last 4 characters.
10. The system **must not** allow users to reveal the full key value after initial creation (security requirement).
11. The system **must** visually distinguish between active and revoked keys (e.g., different background colors, status badges).

### Key Management
12. The system **must** provide a "Rotate Key" action that generates a new key value while preserving the key ID and name.
13. The system **must** show a confirmation modal before rotating a key, warning that the old value will stop working immediately.
14. The system **must** display the new key value after rotation (one-time display, same as creation).
15. The system **must** provide a "Revoke Key" action that immediately invalidates the key.
16. The system **must** show a confirmation modal before revoking a key, indicating this action is irreversible.
17. Revoked keys **must** remain visible in the dashboard (for audit purposes) but clearly marked as revoked.

### Copy to Clipboard
18. The system **must** provide a copy-to-clipboard button next to the full key value (during one-time display).
19. The system **should** provide visual feedback when the key is successfully copied (e.g., toast notification, button state change).

### Usage Statistics
20. The system **must** track and display the total request count for each API key.
21. The system **must** track and display the last used timestamp for each API key.
22. The system **must** update usage statistics in near real-time (acceptable delay: up to 5 minutes).
23. Keys that have never been used **must** display "Never used" for the last used timestamp.

### Rate Limiting
24. The system **must** enforce a hard rate limit of 100 requests per minute per API key.
25. The system **must** display the current rate limit for each key in the dashboard.
26. The MVP **must not** allow users to modify rate limits (fixed at 100 req/min).

### User Interface
27. The dashboard **must** integrate into the existing Account Settings page.
28. The UI **must** follow the existing React-based design system and component library.
29. All destructive actions (revoke, rotate) **must** require explicit confirmation via modal dialogs.
30. The dashboard **must** be responsive and work on desktop screens (mobile optimization is a non-goal for MVP).

## Non-Goals (Out of Scope)

The following are explicitly **not** included in this feature to maintain focus:

1. **OAuth/SSO integration** - This feature manages API keys only, not OAuth tokens or SSO authentication.
2. **Team-based permission management** - No role-based access control for keys (individual user keys only).
3. **Advanced API analytics** - No detailed endpoint breakdowns, error rates, or analytics dashboards beyond basic counts.
4. **API billing/quota management** - No usage-based billing or quota tracking tied to keys.
5. **Custom rate limits** - Users cannot modify the 100 req/min rate limit in this version.
6. **Key scoping/permissions** - All keys have full API access; no read-only or scoped permissions.
7. **IP allowlisting** - No IP-based restrictions on key usage.
8. **Automatic key rotation** - No scheduled or automatic key rotation features.
9. **Mobile-optimized UI** - Dashboard is desktop-only for MVP.
10. **Bulk operations** - No ability to revoke or manage multiple keys at once.

## Design Considerations

### UI/UX Requirements
- **Design System**: Use the existing React component library and design tokens
- **Layout**: Integrate as a new section within Account Settings (e.g., "API Keys" tab)
- **Table Design**: Use standard data table component with sortable columns
- **Modals**: Use existing modal component for confirmations
- **Visual Hierarchy**:
  - Active keys: default/neutral styling
  - Revoked keys: muted gray styling with "Revoked" badge
  - Expiring soon keys (< 7 days): warning yellow styling
- **Copy UX**: Show checkmark icon + brief toast notification on successful copy

### Key Display Patterns
- **One-time display after creation/rotation**:
  - Large, prominent display of full key value
  - Copy button with high visibility
  - Warning banner: "Save this key now. You won't be able to see it again."
  - Dismissible only after user acknowledges
- **Masked display in table**: `sk_live_••••••••1234` (show prefix and last 4 chars)

## Technical Considerations

### Security Requirements
- API keys **must** be hashed using bcrypt or argon2 before database storage
- Only store: `key_hash`, `key_prefix` (for display), `last_4_chars` (for identification)
- Never log full API key values
- Use HTTPS for all API key transmission
- Implement CSRF protection on all key management endpoints

### Data Storage
Since this is greenfield implementation, the following database schema is suggested:

**`api_keys` table** (suggested fields):
- `id` (UUID, primary key)
- `user_id` (foreign key to users table)
- `name` (string, user-provided name)
- `key_hash` (string, bcrypt/argon2 hash)
- `key_prefix` (string, e.g., "sk_live_")
- `last_4_chars` (string, for display purposes)
- `status` (enum: active, revoked)
- `rate_limit` (integer, requests per minute - default 100)
- `created_at` (timestamp)
- `expires_at` (timestamp, nullable)
- `revoked_at` (timestamp, nullable)
- `last_used_at` (timestamp, nullable)
- `request_count` (integer, default 0)

### API Endpoints (Backend)
The following backend endpoints will need to be created:
- `POST /api/v1/keys` - Create new API key
- `GET /api/v1/keys` - List all keys for authenticated user
- `POST /api/v1/keys/:id/rotate` - Rotate specific key
- `POST /api/v1/keys/:id/revoke` - Revoke specific key
- `GET /api/v1/keys/:id/stats` - Get usage statistics (if needed separately)

### Rate Limiting Implementation
- Use in-memory cache (Redis recommended) to track request counts per key per minute window
- Return HTTP 429 (Too Many Requests) when limit exceeded
- Include rate limit headers in API responses:
  - `X-RateLimit-Limit: 100`
  - `X-RateLimit-Remaining: 47`
  - `X-RateLimit-Reset: <timestamp>`

### Key Format
Suggested format: `sk_live_<random_32_characters>`
- `sk_` = secret key prefix
- `live_` = environment indicator
- 32 random alphanumeric characters for uniqueness

## Success Metrics

1. **Adoption Rate**: 60% of active users create at least one API key within 60 days of launch
2. **Support Ticket Reduction**: 50% reduction in API access-related support tickets within 3 months
3. **Security Improvement**: Zero incidents of exposed/leaked keys reported by users (vs. previous manual process)
4. **User Satisfaction**: Positive feedback from at least 80% of users in post-launch survey
5. **Key Rotation Usage**: 20% of users rotate at least one key within 90 days (indicates active security management)
6. **Revocation Response Time**: Users can revoke compromised keys in < 30 seconds from dashboard access

## Open Questions

1. **Key naming validation**: Should we enforce any restrictions on key names (length limits, allowed characters)?
2. **Maximum keys per user**: Should there be a limit on how many API keys a single user can create?
3. **Expired key cleanup**: Should expired keys be automatically revoked, or do they need manual revocation?
4. **Usage statistics retention**: How long should we retain request count and last-used data? Forever, or with some retention policy?
5. **Admin override capabilities**: Should platform administrators be able to view/revoke keys on behalf of users for support purposes?
6. **Key generation entropy**: What cryptographic random number generator should be used for key generation?
7. **Migration path**: Are there existing API keys that need to be migrated into this new system?
