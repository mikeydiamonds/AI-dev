# Task List: API Key Management Dashboard

## Relevant Files

- `migrations/YYYYMMDDHHMMSS_create_api_keys_table.sql` - Database migration for api_keys table
- `models/ApiKey.js` - API key model with validation and methods
- `routes/api/keys.js` - Express routes for key management endpoints
- `services/apiKeyService.js` - Business logic for key operations
- `services/rateLimitService.js` - Rate limiting implementation with Redis
- `middleware/rateLimiter.js` - Express middleware for rate limit enforcement
- `components/Dashboard/ApiKeyDashboard.jsx` - Main dashboard component
- `components/Dashboard/KeyList.jsx` - Component for displaying key list
- `components/Dashboard/KeyForm.jsx` - Form for creating new keys
- `components/Dashboard/KeyStats.jsx` - Component for usage statistics
- `utils/keyGenerator.js` - Utility for generating secure API keys
- `utils/keyHasher.js` - Utility for hashing keys with bcrypt/argon2
- `tests/unit/apiKeyService.test.js` - Unit tests for key service
- `tests/integration/keyEndpoints.test.js` - Integration tests for API endpoints
- `docs/api-key-management.md` - User documentation for the feature

## Tasks

### 1.0 Set up database schema and backend infrastructure
- [ ] 1.1 Create database migration file for `api_keys` table with all required fields (id, user_id, name, key_hash, key_prefix, last_4_chars, status, rate_limit, timestamps)
- [ ] 1.2 Add indexes to api_keys table for user_id, status, and created_at columns
- [ ] 1.3 Run migration and verify table structure in development database
- [ ] 1.4 Create ApiKey model file with field definitions and validation rules
- [ ] 1.5 Add model methods for common queries (findByUserId, findActiveKeys, etc.)
- [ ] 1.6 Set up Redis connection configuration for rate limiting storage
- [ ] 1.7 Test database connection and model CRUD operations

### 2.0 Create backend API endpoints for key management
- [ ] 2.1 Create routes file for API key endpoints (`/api/keys`)
- [ ] 2.2 Implement POST `/api/keys` endpoint for creating new keys
- [ ] 2.3 Implement GET `/api/keys` endpoint for listing user's keys
- [ ] 2.4 Implement GET `/api/keys/:id` endpoint for retrieving single key details
- [ ] 2.5 Implement PUT `/api/keys/:id` endpoint for updating key name and rate limit
- [ ] 2.6 Implement DELETE `/api/keys/:id` endpoint for soft-deleting (revoking) keys
- [ ] 2.7 Add authentication middleware to verify user owns the key being accessed
- [ ] 2.8 Add request validation middleware for all endpoints (validate input schemas)
- [ ] 2.9 Implement error handling for database errors, validation failures, and not found cases

### 3.0 Implement rate limiting and usage tracking system
- [ ] 3.1 Create rateLimitService.js with Redis client initialization
- [ ] 3.2 Implement checkRateLimit(keyId, limit) function using Redis sliding window algorithm
- [ ] 3.3 Implement incrementUsageCount(keyId) function to track request counts
- [ ] 3.4 Create middleware to extract API key from Authorization header
- [ ] 3.5 Create middleware to validate API key and load key record from database
- [ ] 3.6 Create middleware to check rate limit before allowing request through
- [ ] 3.7 Add logic to update last_used_at timestamp on each request
- [ ] 3.8 Implement GET `/api/keys/:id/stats` endpoint to retrieve usage statistics
- [ ] 3.9 Test rate limiting with multiple concurrent requests

### 4.0 Build React dashboard UI components
- [ ] 4.1 Create ApiKeyDashboard.jsx container component with state management
- [ ] 4.2 Add API client functions for fetching keys, creating keys, and revoking keys
- [ ] 4.3 Create KeyList.jsx component to display table of API keys with name, prefix, last 4 chars, status, created date
- [ ] 4.4 Add "Copy" buttons with clipboard functionality for key prefix/last 4 display
- [ ] 4.5 Create KeyForm.jsx component with form fields for name and rate limit
- [ ] 4.6 Implement one-time key display modal that shows full key after creation
- [ ] 4.7 Create KeyStats.jsx component to display usage count and last used timestamp
- [ ] 4.8 Add loading states and error handling to all components
- [ ] 4.9 Style components using existing design system (tables, forms, buttons, modals)

### 5.0 Implement key lifecycle actions (create, rotate, revoke)
- [ ] 5.1 Create keyGenerator.js utility to generate cryptographically random 32-character keys
- [ ] 5.2 Create keyHasher.js utility with functions to hash and verify keys using bcrypt/argon2
- [ ] 5.3 Implement key creation logic in apiKeyService.js (generate, hash, store, return plaintext once)
- [ ] 5.4 Add POST `/api/keys/:id/rotate` endpoint to generate new key for existing record
- [ ] 5.5 Implement rotate logic: generate new key, update hash, return new plaintext key
- [ ] 5.6 Add PUT `/api/keys/:id/revoke` endpoint to set status to 'revoked' and set revoked_at timestamp
- [ ] 5.7 Add optional expires_at functionality in key creation form
- [ ] 5.8 Implement automatic expiration check in validation middleware (reject if past expires_at)
- [ ] 5.9 Add UI buttons in KeyList for Rotate and Revoke actions with confirmation dialogs

### 6.0 Add security features and validations
- [ ] 6.1 Add input validation for key name (max 100 chars, alphanumeric + spaces/hyphens only)
- [ ] 6.2 Add input validation for rate_limit (must be positive integer, max 1000 req/min)
- [ ] 6.3 Implement permission checks: users can only access their own keys
- [ ] 6.4 Add HTTPS enforcement check in production environment
- [ ] 6.5 Implement secure key prefix format: "sk_live_" for production keys
- [ ] 6.6 Add audit logging for sensitive operations (create, rotate, revoke)
- [ ] 6.7 Implement account-wide key limit (max 10 active keys per user)
- [ ] 6.8 Add rate limit validation: reject requests to keys with status 'revoked'
- [ ] 6.9 Review code for SQL injection, XSS, and other OWASP Top 10 vulnerabilities

### 7.0 Write tests and documentation
- [ ] 7.1 Write unit tests for keyGenerator.js (randomness, format, uniqueness)
- [ ] 7.2 Write unit tests for keyHasher.js (hash generation, verification, invalid keys)
- [ ] 7.3 Write unit tests for apiKeyService.js (create, rotate, revoke, find methods)
- [ ] 7.4 Write unit tests for rateLimitService.js (rate limit enforcement, counter increment)
- [ ] 7.5 Write integration tests for POST /api/keys endpoint (success, validation errors)
- [ ] 7.6 Write integration tests for GET /api/keys endpoint (list, filtering, permissions)
- [ ] 7.7 Write integration tests for rotate and revoke endpoints
- [ ] 7.8 Write integration tests for rate limiting middleware (within limit, exceed limit scenarios)
- [ ] 7.9 Create user documentation explaining how to create, use, rotate, and revoke keys
- [ ] 7.10 Add inline code comments for complex logic (rate limiting algorithm, key generation)
