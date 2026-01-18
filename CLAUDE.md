# CLAUDE.md - Environment Configuration Guide

This document provides a comprehensive guide to all environment variables required and optional for running Eigent locally or in development.

## Table of Contents

- [Quick Start](#quick-start)
- [Frontend Environment Variables](#frontend-environment-variables)
- [Backend Environment Variables](#backend-environment-variables)
- [Development/Tracing Variables](#developmenttracing-variables)
- [Local Setup Examples](#local-setup-examples)

---

## Quick Start

Eigent requires environment variables for both the **frontend** (React/Vite) and **backend** (FastAPI/Python).

**Minimum required files:**
- `.env.development` (frontend root)
- `server/.env` (backend)

---

## Frontend Environment Variables

Create a `.env.development` file in the project root with the following variables:

### Core Variables (Required)

#### `VITE_BASE_URL`
- **Type:** String
- **Required:** Yes (for production builds)
- **Default:** `/api`
- **Purpose:** Base API endpoint URL used in production builds
- **Example:**
  ```env
  VITE_BASE_URL=/api
  ```

#### `VITE_PROXY_URL`
- **Type:** String (URL)
- **Required:** Yes
- **Default:** None
- **Purpose:** Proxy server URL for API calls in development and production
- **Options:**
  - Cloud backend: `https://dev.eigent.ai`
  - Local backend: `http://localhost:3001`
- **Example:**
  ```env
  VITE_PROXY_URL=http://localhost:3001
  ```

#### `VITE_USE_LOCAL_PROXY`
- **Type:** Boolean (string)
- **Required:** No
- **Default:** `false`
- **Purpose:** Toggle between local backend and cloud services
- **Values:** `"true"` or `"false"`
- **Example:**
  ```env
  VITE_USE_LOCAL_PROXY=true
  ```
- **Note:** Set to `"true"` when running local backend server

---

### Authentication Variables (Optional)

These are required only if using [Stack.com](https://stack.com) for authentication:

#### `VITE_STACK_PROJECT_ID`
- **Type:** String
- **Required:** No (only if using Stack auth)
- **Purpose:** Stack.com authentication project ID
- **Example:**
  ```env
  VITE_STACK_PROJECT_ID=your_project_id_here
  ```

#### `VITE_STACK_PUBLISHABLE_CLIENT_KEY`
- **Type:** String
- **Required:** No (only if using Stack auth)
- **Purpose:** Stack.com publishable client key for client-side initialization
- **Example:**
  ```env
  VITE_STACK_PUBLISHABLE_CLIENT_KEY=your_publishable_key_here
  ```

#### `VITE_STACK_SECRET_SERVER_KEY`
- **Type:** String
- **Required:** No (only if using Stack auth)
- **Purpose:** Stack.com secret server key for backend operations
- **Example:**
  ```env
  VITE_STACK_SECRET_SERVER_KEY=your_secret_key_here
  ```

---

### Debug Variables (Optional)

#### `VITE_DEV_SERVER_URL`
- **Type:** String (URL)
- **Required:** No
- **Default:** `http://127.0.0.1:7777/`
- **Purpose:** VS Code debugging dev server URL
- **Example:**
  ```env
  VITE_DEV_SERVER_URL=http://127.0.0.1:7777/
  ```

#### `VSCODE_DEBUG`
- **Type:** Boolean
- **Required:** No
- **Purpose:** Enable VS Code debugging mode
- **Example:**
  ```env
  VSCODE_DEBUG=true
  ```

---

## Backend Environment Variables

Create a `server/.env` file (copy from `server/.env.example`) with the following variables:

### Core Variables (Required)

#### `database_url`
- **Type:** String (PostgreSQL connection string)
- **Required:** Yes
- **Purpose:** PostgreSQL database connection
- **Format:** `postgresql://[user]:[password]@[host]:[port]/[database]`
- **Example:**
  ```env
  database_url=postgresql://postgres:123456@localhost:5432/postgres
  ```
- **Note:** Ensure PostgreSQL is running and accessible

#### `secret_key`
- **Type:** String
- **Required:** Yes
- **Purpose:** Secret key for JWT token encoding/decoding and session management
- **Security:** Use a strong, random string in production
- **Example:**
  ```env
  secret_key=your_very_secure_secret_key_here_at_least_32_chars
  ```
- **Generation tip:** Use `openssl rand -hex 32` to generate a secure key

---

### API Configuration (Optional)

#### `debug`
- **Type:** Boolean (string)
- **Required:** No
- **Default:** `false`
- **Values:** `"on"`, `"off"`, `"true"`, `"false"`
- **Purpose:** Enable/disable debug mode and SQL query logging
- **Example:**
  ```env
  debug=false
  ```

#### `url_prefix`
- **Type:** String
- **Required:** No
- **Default:** `/api`
- **Purpose:** API endpoint prefix for all routes
- **Example:**
  ```env
  url_prefix=/api
  ```
- **Note:** Must match `VITE_BASE_URL` on frontend

---

### Chat Sharing (Optional)

#### `CHAT_SHARE_SECRET_KEY`
- **Type:** String
- **Required:** No
- **Purpose:** Encryption key for chat sharing functionality
- **Security:** Use a strong, random string
- **Example:**
  ```env
  CHAT_SHARE_SECRET_KEY=your_chat_share_secret_key_here
  ```

#### `CHAT_SHARE_SALT`
- **Type:** String
- **Required:** No
- **Purpose:** Salt for chat share encryption
- **Security:** Use a unique random string
- **Example:**
  ```env
  CHAT_SHARE_SALT=your_unique_salt_here
  ```

#### `CHAT_SHARE_EXPIRATION_SECONDS`
- **Type:** Integer
- **Required:** No
- **Default:** `86400` (24 hours)
- **Purpose:** Chat share link expiration time in seconds
- **Example:**
  ```env
  CHAT_SHARE_EXPIRATION_SECONDS=86400
  ```

---

### Static Files (Optional)

#### `PUBLIC_DIR`
- **Type:** String (path)
- **Required:** No
- **Default:** `{server_root}/app/public`
- **Purpose:** Directory for serving public static files
- **Example:**
  ```env
  PUBLIC_DIR=/path/to/custom/public/directory
  ```

---

## Development/Tracing Variables

These variables are optional and used for TraceRoot integration (development/debugging telemetry):

### TraceRoot Configuration

Add these to `.env.development` if you want to use TraceRoot for observability:

#### `TRACEROOT_TOKEN`
- **Type:** String
- **Required:** No (only for TraceRoot users)
- **Purpose:** API token for TraceRoot service
- **Example:**
  ```env
  TRACEROOT_TOKEN=your_traceroot_token_here
  ```

#### `TRACEROOT_SERVICE_NAME`
- **Type:** String
- **Default:** `eigent`
- **Purpose:** Service identifier for tracing
- **Example:**
  ```env
  TRACEROOT_SERVICE_NAME=eigent
  ```

#### `TRACEROOT_GITHUB_OWNER`
- **Type:** String
- **Default:** `eigent`
- **Purpose:** GitHub repository owner for context
- **Example:**
  ```env
  TRACEROOT_GITHUB_OWNER=eigent
  ```

#### `TRACEROOT_GITHUB_REPO_NAME`
- **Type:** String
- **Default:** `eigent-ai`
- **Purpose:** GitHub repository name for context
- **Example:**
  ```env
  TRACEROOT_GITHUB_REPO_NAME=eigent-ai
  ```

#### `TRACEROOT_GITHUB_COMMIT_HASH`
- **Type:** String
- **Default:** `main`
- **Purpose:** Git commit hash for tracing context
- **Example:**
  ```env
  TRACEROOT_GITHUB_COMMIT_HASH=main
  ```

#### TraceRoot Export Flags (All default to `false`)

These boolean flags control what telemetry data is exported:

- `TRACEROOT_ENABLE_SPAN_CLOUD_EXPORT` - Export spans to cloud
- `TRACEROOT_ENABLE_LOG_CLOUD_EXPORT` - Export logs to cloud
- `TRACEROOT_ENABLE_SPAN_CONSOLE_EXPORT` - Export spans to console
- `TRACEROOT_ENABLE_LOG_CONSOLE_EXPORT` - Export logs to console
- `TRACEROOT_TRACER_VERBOSE` - Enable verbose tracer logging
- `TRACEROOT_LOGGER_VERBOSE` - Enable verbose logger output

**Example:**
```env
TRACEROOT_ENABLE_SPAN_CLOUD_EXPORT=false
TRACEROOT_ENABLE_LOG_CLOUD_EXPORT=false
TRACEROOT_ENABLE_SPAN_CONSOLE_EXPORT=false
TRACEROOT_ENABLE_LOG_CONSOLE_EXPORT=false
TRACEROOT_TRACER_VERBOSE=false
TRACEROOT_LOGGER_VERBOSE=false
```

---

## Local Setup Examples

### Example 1: Full Local Development Setup

**Frontend (`.env.development`):**
```env
# API Configuration
VITE_BASE_URL=/api
VITE_PROXY_URL=http://localhost:3001
VITE_USE_LOCAL_PROXY=true

# TraceRoot (optional - can be omitted)
TRACEROOT_TOKEN=your_traceroot_token_here
TRACEROOT_SERVICE_NAME=eigent
TRACEROOT_GITHUB_OWNER=eigent
TRACEROOT_GITHUB_REPO_NAME=eigent-ai
TRACEROOT_GITHUB_COMMIT_HASH=main
TRACEROOT_ENABLE_SPAN_CLOUD_EXPORT=false
TRACEROOT_ENABLE_LOG_CLOUD_EXPORT=false
TRACEROOT_ENABLE_SPAN_CONSOLE_EXPORT=false
TRACEROOT_ENABLE_LOG_CONSOLE_EXPORT=false
TRACEROOT_TRACER_VERBOSE=false
TRACEROOT_LOGGER_VERBOSE=false
```

**Backend (`server/.env`):**
```env
# Required
database_url=postgresql://postgres:123456@localhost:5432/postgres
secret_key=your_very_secure_secret_key_minimum_32_characters_long

# API Configuration
debug=false
url_prefix=/api

# Chat Sharing (optional)
CHAT_SHARE_SECRET_KEY=your_chat_share_secret_key_here
CHAT_SHARE_SALT=your_unique_salt_value_here
CHAT_SHARE_EXPIRATION_SECONDS=86400
```

---

### Example 2: Cloud-Connected Development

**Frontend (`.env.development`):**
```env
# Use cloud backend
VITE_BASE_URL=/api
VITE_PROXY_URL=https://dev.eigent.ai
VITE_USE_LOCAL_PROXY=false

# Stack Authentication (if using)
VITE_STACK_PROJECT_ID=your_stack_project_id
VITE_STACK_PUBLISHABLE_CLIENT_KEY=your_stack_publishable_key
VITE_STACK_SECRET_SERVER_KEY=your_stack_secret_key
```

---

### Example 3: Production Build

**Frontend (`.env.production`):**
```env
VITE_BASE_URL=/api
VITE_PROXY_URL=https://api.eigent.ai
VITE_USE_LOCAL_PROXY=false
```

**Backend (`server/.env`):**
```env
database_url=postgresql://prod_user:secure_password@db.example.com:5432/eigent_prod
secret_key=production_secret_key_64_chars_minimum_for_maximum_security_here
debug=false
url_prefix=/api

# Chat Sharing
CHAT_SHARE_SECRET_KEY=production_chat_share_key_32_chars_minimum
CHAT_SHARE_SALT=production_salt_value_unique_random_string
CHAT_SHARE_EXPIRATION_SECONDS=86400
```

---

## Environment Variable Priority

Eigent loads environment variables in the following order (later sources override earlier ones):

1. System environment variables
2. `.env` files (`.env.development`, `.env.production`, etc.)
3. Command-line arguments (if applicable)

---

## Security Best Practices

1. **Never commit `.env` files to version control**
   - Use `.env.example` as a template
   - Add `.env*` to `.gitignore` (already configured)

2. **Use strong secrets in production**
   - Generate random keys using: `openssl rand -hex 32`
   - Minimum 32 characters for secret keys
   - Rotate keys periodically

3. **Secure database credentials**
   - Use strong passwords
   - Restrict database access to necessary hosts
   - Consider using connection pooling for production

4. **Environment-specific configurations**
   - Use separate credentials for dev/staging/production
   - Never use development keys in production

---

## Verification

To verify your environment setup:

**Frontend:**
```bash
npm run dev
```

**Backend:**
```bash
cd server
uv run uvicorn main:app --reload --host 0.0.0.0 --port 3001
```

If everything is configured correctly, you should see:
- Frontend running on `http://localhost:5173` (or your configured port)
- Backend running on `http://localhost:3001`
- No errors about missing environment variables

---

## Troubleshooting

### Common Issues

1. **"Database connection failed"**
   - Verify `database_url` is correct
   - Ensure PostgreSQL is running
   - Check database credentials

2. **"VITE_PROXY_URL not defined"**
   - Ensure `.env.development` exists in project root
   - Restart the dev server after creating/modifying `.env` files

3. **"Invalid secret_key"**
   - Ensure `secret_key` is at least 32 characters
   - Avoid special characters that might need escaping

4. **Backend API not accessible**
   - Verify `url_prefix` matches `VITE_BASE_URL`
   - Check that backend is running on the port specified in `VITE_PROXY_URL`

---

## Additional Resources

- [Main README](./README.md)
- [Local Deployment Guide](./server/README_EN.md)
- [Contributing Guidelines](./CONTRIBUTING.md)
- [Official Documentation](https://docs.eigent.ai)

---

## Support

For questions or issues with environment configuration:
- **GitHub Issues:** [Submit an issue](https://github.com/eigent-ai/eigent/issues)
- **Discord:** [Join our community](https://discord.com/invite/CNcNpquyDc)
- **Email:** info@eigent.ai

---

*Last updated: 2026-01-18*
