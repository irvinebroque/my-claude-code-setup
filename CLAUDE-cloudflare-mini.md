# CLAUDE.md - Cloudflare Quick Template

## Project: [NAME]
Auth: Clerk | Platform: Cloudflare Workers (or Pages)

---

## CRITICAL: Verify Before Coding

### Step 1: Detect Stack & CLI
Inspect project files:
- [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) -> Use `cf` CLI (`cf dev`, `cf build`, `cf deploy`)
- `wrangler.jsonc` / `wrangler.toml` (no `cloudflare.config.ts`) -> Keep Wrangler (or run `cf migrate --dry-run` / `cf migrate`; do not run `cf init .` or `cf deploy` before migrating)
- `package.json` -> Node/TS (check deps: hono, next -> use `vinext`, react-router/remix, astro, sveltekit, vite)
- `requirements.txt` / `pyproject.toml` -> Python Workers
- `go.mod` -> Go | `Cargo.toml` -> Rust
- `index.html` (no `package.json`) -> Static HTML -> Workers Static Assets (`cf deploy .` or Workers Builds); or Pages Git Integration
- No files? -> Run `cf init my-app` (existing unconfigured app? -> Run `cf init .`)

### Step 2: Fetch Documentation
Use MCP tools or `cf cli search "<task>"` / `cf docs search "<question>"`, otherwise web fetch these URLs:

**Cloudflare:**
| Service | URL |
|---------|-----|
| Workers | https://developers.cloudflare.com/workers/ |
| Workers Static Assets | https://developers.cloudflare.com/workers/static-assets/ |
| Workers Builds | https://developers.cloudflare.com/workers/ci-cd/builds/ |
| Cloudflare CLI (`cf`) | https://developers.cloudflare.com/cf/ |
| `cloudflare.config.ts` | https://developers.cloudflare.com/cf/projects/cloudflare-config/ |
| `cf` for Coding Agents | https://developers.cloudflare.com/cf/agents/ |
| D1 Get Started | https://developers.cloudflare.com/d1/get-started/ |
| KV | https://developers.cloudflare.com/kv/ |
| R2 | https://developers.cloudflare.com/r2/ |
| Durable Objects | https://developers.cloudflare.com/durable-objects/ |
| Sandbox SDK | https://developers.cloudflare.com/sandbox/ |
| Containers | https://developers.cloudflare.com/containers/ |
| Pages | https://developers.cloudflare.com/pages/ |
| Pages Git Integration | https://developers.cloudflare.com/pages/get-started/git-integration/ |
| Pages Functions | https://developers.cloudflare.com/pages/functions/ |

**Clerk:**
| Resource | URL |
|----------|-----|
| JS Backend SDK | https://clerk.com/docs/js-backend/getting-started/quickstart |
| authenticateRequest() | https://clerk.com/docs/reference/backend/authenticate-request |
| Hono Middleware | https://github.com/honojs/middleware/tree/main/packages/clerk-auth |
| Next.js | https://clerk.com/docs/reference/nextjs/overview |

**Frameworks:**
| Framework | URL |
|-----------|-----|
| Hono on Workers | https://hono.dev/docs/getting-started/cloudflare-workers |
| Next.js on Workers (`vinext`) | https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/ |
| React + Vite on Workers | https://developers.cloudflare.com/workers/framework-guides/web-apps/react/ |
| Drizzle+D1 | https://orm.drizzle.team/docs/get-started/d1-new |
| Next.js on Pages | https://developers.cloudflare.com/pages/framework-guides/nextjs/ |

---

## Configuration (`cloudflare.config.ts`)

Run `cf init my-app` or `cf init .` to auto-generate `cloudflare.config.ts` (requires `"type": "module"` in `package.json`, Node.js 22.18+; add `.cloudflare/` to `.gitignore`). Customize only for bindings, triggers, asset routing, or modes:

```typescript
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "app",
    entrypoint,
    compatibilityDate: "2026-04-01",
    compatibilityFlags: ["nodejs_compat"],
    env: {
      DB: bindings.d1({ name: "x", id: "x" }),
      KV: bindings.kv({ id: "x" }),
      BUCKET: bindings.r2({ bucketName: "x" }),
    },
  },
});
```

*(Static assets come from Vite's build / `cf init .` / positional `cf deploy ./dist` — `cloudflare.config.ts` has no `assets.directory` field; use `worker.assets.notFoundHandling` for SPA `"single-page-application"` or `"404-page"`.)*

**Existing Wrangler projects (`wrangler.jsonc`):**
```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "app",
  "main": "src/index.ts",
  "compatibility_date": "2024-12-01",
  "compatibility_flags": ["nodejs_compat"],
  "d1_databases": [{ "binding": "DB", "database_name": "x", "database_id": "x" }],
  "kv_namespaces": [{ "binding": "KV", "id": "x" }],
  "r2_buckets": [{ "binding": "BUCKET", "bucket_name": "x" }]
}
```

---

## Cloudflare Workers: Static Assets & Builds

For static sites, SPAs, and full-stack apps. Docs: https://developers.cloudflare.com/workers/static-assets/ | https://developers.cloudflare.com/workers/ci-cd/builds/

```bash
npm install --global cf
cf deploy .                        # Deploy static HTML directly (or cf deploy ./dist after build)
cf init . && cf dev && cf deploy   # Auto-configure existing app, develop locally, and deploy

# Next.js on Workers with vinext (https://vinext.dev/):
npx vinext check && npx vinext init && npm run build:vinext && npx @vinext/cloudflare deploy
```

**Git CI/CD (Workers Builds):** **Dashboard > Workers & Pages > Create > Workers > Connect a Git repository** (supports auto-config and branch preview URLs).

---

## Cloudflare Pages: Static HTML via GitHub

For static HTML sites (no build step). Docs: https://developers.cloudflare.com/pages/get-started/git-integration/

### Setup (Dashboard)
1. **Dashboard > Workers & Pages > Create > Pages > Connect to Git**
2. Select GitHub repo
3. Build command: *(empty)* | Output directory: `/` or `/public`
4. Deploy

### Static Site Structure
```
/
├── index.html
├── about.html
├── css/style.css
├── js/app.js
├── _headers          # Optional: caching/security headers
└── _redirects        # Optional: redirect rules
```

### Adding API Routes (Pages Functions)
```
/
├── index.html
├── functions/
│   └── api/
│       └── hello.ts  # -> /api/hello
```

**functions/api/hello.ts:**
```typescript
// Use PagesFunction<Env> when you have bindings (D1, KV, etc.)
export const onRequest: PagesFunction = async (context) => {
  return Response.json({ message: 'Hello!' })
}
```

### CLI Commands
```bash
wrangler pages dev ./              # Local dev
wrangler pages deploy ./ --project-name=my-site  # Deploy
```

---

## Clerk Patterns (VERIFY CURRENT API BEFORE USE)

**Hono (@hono/clerk-auth):**
```typescript
import { Hono } from 'hono'
import { clerkMiddleware, getAuth } from '@hono/clerk-auth'

const app = new Hono<{ Bindings: Env }>()
app.use('*', clerkMiddleware())
app.get('/api/*', (c) => {
  const auth = getAuth(c)
  if (!auth?.userId) return c.json({ error: 'Unauthorized' }, 401)
  return c.json({ userId: auth.userId })
})
export default app
```

**Raw Workers (@clerk/backend):**
```typescript
import { createClerkClient } from '@clerk/backend'

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // BOTH keys required!
    const clerkClient = createClerkClient({
      secretKey: env.CLERK_SECRET_KEY,
      publishableKey: env.CLERK_PUBLISHABLE_KEY,
    })
    
    const { isAuthenticated, toAuth } = await clerkClient.authenticateRequest(request, {
      authorizedParties: ['https://your-domain.com']
    })
    
    if (!isAuthenticated) {
      return new Response('Unauthorized', { status: 401 })
    }
    
    const auth = toAuth()
    return new Response(JSON.stringify({ userId: auth.userId }))
  }
}
```

---

## Sandbox SDK (Code Execution)

Run untrusted code in isolated containers. Docs: https://developers.cloudflare.com/sandbox/

**Use cases:** AI agents, CI/CD, cloud REPLs, data analysis

**Setup:**
```bash
npm create cloudflare@latest -- my-sandbox --template=cloudflare/sandbox-sdk/examples/minimal
```

**Wrangler config:**
```jsonc
"containers": [{ "class_name": "Sandbox", "image": "./Dockerfile", "instance_type": "lite", "max_instances": 5 }],
"durable_objects": { "bindings": [{ "class_name": "Sandbox", "name": "Sandbox" }] },
"migrations": [{ "tag": "v1", "new_sqlite_classes": ["Sandbox"] }]
```

**Dockerfile:**
```dockerfile
FROM docker.io/cloudflare/sandbox:latest
RUN pip3 install --no-cache-dir pandas numpy
EXPOSE 8080  # Required for wrangler dev
```

**Basic usage (CRITICAL: proxyToSandbox first!):**
```typescript
import { getSandbox, proxyToSandbox, type Sandbox } from '@cloudflare/sandbox';
export { Sandbox } from '@cloudflare/sandbox';

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // CRITICAL: Must call first for preview URLs
    const proxyResponse = await proxyToSandbox(request, env);
    if (proxyResponse) return proxyResponse;

    const sandbox = getSandbox(env.Sandbox, 'my-sandbox', { normalizeId: true });
    const result = await sandbox.exec('python3 -c "print(2+2)"');
    // result.stdout, result.stderr, result.exitCode, result.success

    await sandbox.writeFile('/workspace/file.txt', 'content');  // Use /workspace!
    const file = await sandbox.readFile('/workspace/file.txt');
    return Response.json({ output: result.stdout });
  }
};
```

**Instance types:**
| Type | vCPU | Memory |
|------|------|--------|
| lite | 0.5 | 256MB |
| standard | 1 | 512MB |
| heavy | 2 | 1GB |

**Sandbox Gotchas:**
- `proxyToSandbox()` MUST be called first
- Requires Docker locally for dev
- First deploy: 2-3 min; cold start: 2-3s
- Use `/workspace` for persistent files
- Preview URLs need custom domain + wildcard DNS + `normalizeId: true`
- `keepAlive: true` requires `destroy()` call

---

## Secrets
- `.dev.vars` for local (gitignore!)
- `cf workers secrets update KEY --worker <worker> --text "<value>" --type secret_text` (or `cf deploy --secrets-file .env.production`) for prod
- Existing Wrangler projects: `wrangler secret put KEY`
- **Required for Clerk:** `CLERK_SECRET_KEY` AND `CLERK_PUBLISHABLE_KEY`

---

## Commands Reference

### Cloudflare CLI (`cf`)
Full reference: https://developers.cloudflare.com/cf/ | Coding agents: https://developers.cloudflare.com/cf/agents/

```bash
# Discovery & safety
cf cli search "create a D1 database"        # Find commands locally (JSON)
cf schema d1 create                         # Inspect request/flags
cf docs search "workers static assets"      # Search live Cloudflare docs
# Add --dry-run to preview any command without sending

# Project setup, dev, build & deploy
cf init my-app                              # New Workers project
cf init .                                   # Auto-configure existing project
cf dev                                      # Local dev server (Local Explorer at /cdn-cgi/local/explorer)
cf dev --port 3000                          # Custom port
cf build                                    # Build to .cloudflare/output/v1/
cf deploy                                   # Build & deploy Worker
cf deploy ./dist                            # Deploy static assets directory directly
cf deploy --prebuilt --mode production      # Deploy prebuilt output in CI
cf previews deploy                          # Deploy branch Worker Preview
cf migrate --dry-run && cf migrate          # Convert existing Wrangler project

# Resources (--local supports KV keys, D1 raw/migrations, R2 objects)
cf d1 create --name <db-name>
cf d1 raw <database-id> --sql "SELECT 1" --local
cf d1 migrations apply <database-id> --local
cf kv namespaces create --title <name>
cf kv keys put <key> --namespace-id <id> --body "val" --local
cf r2 buckets create --name <bucket-name>
cf r2 objects put <key> --bucket-name <bucket-name> --file ./file.txt --local

# Types, logs & auth
cf workers types                            # Generate .cloudflare/types/index.d.ts
cf observability tail --worker <name>       # Stream live logs (requires Workers Logs)
cf auth login && cf auth whoami             # Auth (use CLOUDFLARE_API_TOKEN in CI)
```

### Wrangler CLI Documentation (Existing Wrangler Projects & Pages)
Full reference: https://developers.cloudflare.com/workers/wrangler/commands/

```bash
# ============================================================================
# PROJECT SETUP
# Docs: https://developers.cloudflare.com/workers/get-started/guide/
# ============================================================================
npm create cloudflare@latest              # Interactive project creation
npm create cloudflare@latest my-app       # Named project
npm create cloudflare@latest -- --template hono  # With template

# ============================================================================
# LOCAL DEVELOPMENT
# Workers: https://developers.cloudflare.com/workers/wrangler/commands/#dev
# Pages: https://developers.cloudflare.com/pages/functions/local-development/
# ============================================================================
wrangler dev                    # Workers dev server (localhost:8787)
wrangler dev --port 3000        # Custom port
wrangler dev --remote           # Use REAL cloud resources (CAUTION!)

wrangler pages dev ./           # Pages dev server (localhost:8788)
wrangler pages dev ./dist       # Pages with build output dir
wrangler pages dev ./ --d1=DB   # Pages with D1 binding

# ============================================================================
# DEPLOYMENT
# Docs: https://developers.cloudflare.com/workers/wrangler/commands/#deploy
# ============================================================================
wrangler deploy                 # Deploy Worker to production
wrangler deploy --env staging   # Deploy to environment

wrangler pages deploy ./dist --project-name=my-site  # Deploy Pages
wrangler pages project create my-site                 # Create Pages project first

# ============================================================================
# D1 DATABASE (SQLite)
# Docs: https://developers.cloudflare.com/d1/wrangler-commands/
# ============================================================================
wrangler d1 create <db-name>    # Create DB (returns database_id for config)
wrangler d1 list                # List all databases

# Execute SQL (--local for dev, --remote for production)
wrangler d1 execute <db> --local --file=./schema.sql   # Local
wrangler d1 execute <db> --remote --file=./schema.sql  # PRODUCTION (careful!)
wrangler d1 execute <db> --local --command="SELECT * FROM users"

# Migrations (recommended for schema changes)
# Docs: https://developers.cloudflare.com/d1/reference/migrations/
wrangler d1 migrations create <db> <name>   # Create migration file
wrangler d1 migrations apply <db> --local   # Apply locally
wrangler d1 migrations apply <db> --remote  # Apply to production

# ============================================================================
# KV STORAGE (Key-Value, eventually consistent)
# Docs: https://developers.cloudflare.com/kv/reference/kv-commands/
# ============================================================================
wrangler kv namespace create <name>         # Create namespace (returns id)
wrangler kv namespace create <name> --preview  # Create preview namespace
wrangler kv namespace list                  # List namespaces

wrangler kv key put --binding=KV "key" "value" --local  # Put (local)
wrangler kv key put --binding=KV "key" "value"          # Put (production)
wrangler kv key get --binding=KV "key"                  # Get value
wrangler kv key list --binding=KV                       # List keys

# ============================================================================
# R2 OBJECT STORAGE (S3-compatible)
# Docs: https://developers.cloudflare.com/r2/api/wrangler/
# ============================================================================
wrangler r2 bucket create <name>            # Create bucket
wrangler r2 bucket list                     # List buckets
wrangler r2 object put <bucket>/<key> --file=./file.txt  # Upload
wrangler r2 object get <bucket>/<key>       # Download

# ============================================================================
# SECRETS (Encrypted env vars for production)
# Docs: https://developers.cloudflare.com/workers/wrangler/commands/#secret
# ============================================================================
wrangler secret put <NAME>                  # Add secret (prompts for value)
echo "value" | wrangler secret put <NAME>   # Add from stdin (CI/CD)
wrangler secret list                        # List secret names
wrangler secret delete <NAME>               # Delete secret

# ============================================================================
# TYPESCRIPT & DEBUGGING
# ============================================================================
wrangler types                  # Generate Env types from config
                                # Docs: https://developers.cloudflare.com/workers/wrangler/commands/#types

wrangler tail                   # Stream production logs
wrangler tail --status=error    # Filter by status
wrangler tail --format=json     # JSON output
                                # Docs: https://developers.cloudflare.com/workers/wrangler/commands/#tail

# ============================================================================
# AUTH
# ============================================================================
wrangler login                  # Login to Cloudflare (opens browser)
wrangler whoami                 # Check current user
wrangler logout                 # Logout
```

### Key Command Patterns for AI

```bash
# Pattern: Local vs Remote operations
# --local  = Uses local simulation (safe for development)
# --remote = Uses PRODUCTION resources (be careful!)

# Pattern: Bindings in Pages dev
# Pass bindings via CLI when no wrangler.toml:
wrangler pages dev ./ --d1=DB --kv=CACHE --r2=STORAGE

# Pattern: Environment-specific operations
wrangler deploy --env staging
wrangler secret put API_KEY --env staging
wrangler tail --env staging

# Pattern: Get resource IDs for wrangler config
wrangler d1 create my-db      # Output includes database_id
wrangler kv namespace create CACHE  # Output includes namespace id
# Add these IDs to wrangler.toml/wrangler.jsonc bindings
```

---

## Key Constraints
| Limit | Value |
|-------|-------|
| D1 rows/query | 1000 (use pagination) |
| KV consistency | Eventually consistent |
| Workers CPU | 30s paid / 10ms free |
| R2 object size | 5TB max |

**Gotchas:**
- `cf` CLI / `cloudflare.config.ts` requires Node.js 22.18+ (no Bun) and `"type": "module"` in `package.json`; keep Wrangler or run `cf migrate` in existing Wrangler projects
- Clone request before reading body twice
- Use `nodejs_compat` flag for Node APIs
- Clerk `@clerk/backend` needs BOTH secretKey AND publishableKey
- D1 transactions: `await db.batch([stmt1, stmt2])`
- Set `authorizedParties` in Clerk to prevent CSRF
- Sandbox: `proxyToSandbox()` MUST be called first
- Sandbox requires Docker locally; first deploy takes 2-3 min
- Use `/workspace` for persistent files in Sandbox

---

## Notes
<!-- Project-specific notes -->