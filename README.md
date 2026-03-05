<p align="center">
  <img src="https://ml.ink/logo.png" alt="Ink MCP" width="80" />
</p>

<h1 align="center">Ink MCP</h1>

<p align="center">
  <strong>One MCP to deploy them all.</strong><br/>
  Deploy full-stack apps from any AI agent. One tool call, one URL, no dashboards.
</p>

<p align="center">
  <a href="https://ml.ink">Website</a> ·
  <a href="https://docs.ml.ink">Docs</a> ·
  <a href="https://ink.instatus.com">Status</a>
</p>

---

## What is Ink MCP?

Ink MCP is a deployment platform built for AI agents. Connect via OAuth or API key, deploy via a single `create_service` tool call, and get a live URL back in under 60 seconds.

```
Agent: create_service(repo="my-saas", name="my-saas")
→ 47 seconds later: https://my-saas.ml.ink is live
```

**No Docker. No CI/CD. No dashboard.** The agent handles everything — build detection, deployment, health checks, error recovery.

### Why Ink MCP?

| Without Ink MCP | With Ink MCP |
|----------------|-------------|
| Create Railway account | `create_service("my-app")` |
| Create Neon account | That's it. |
| Deploy app manually | |
| Provision database | |
| Copy connection strings | |
| Set environment variables | |
| Configure domain | |
| Wait for SSL | |
| **~30 minutes** | **~60 seconds** |

---

## Quick Start

### Method 1: OAuth (Recommended)

OAuth is the easiest way to connect. Your MCP client handles the login flow automatically — no keys to copy.

### Method 2: API Key

1. Sign up at [ml.ink](https://ml.ink)
2. Go to **Settings** → **API Keys** → **Generate**
3. Copy your key (`dk_live_...`)

---

## Setup by Client

### Claude Code

**OAuth (recommended):**

```bash
claude mcp add --transport http ink https://mcp.ml.ink/mcp
```

Claude Code will open a browser window for you to sign in. No key needed.

**API key:**

```bash
claude mcp add --transport http ink https://mcp.ml.ink/mcp \
  --header "Authorization: Bearer dk_live_YOUR_API_KEY"
```

---

### Claude Desktop

Add to your `claude_desktop_config.json`:

**OAuth:**

```json
{
  "mcpServers": {
    "ink": {
      "url": "https://mcp.ml.ink/mcp"
    }
  }
}
```

**API key:**

```json
{
  "mcpServers": {
    "ink": {
      "url": "https://mcp.ml.ink/mcp",
      "headers": {
        "Authorization": "Bearer dk_live_YOUR_API_KEY"
      }
    }
  }
}
```

---

### Cursor

Open **Settings** → **MCP** → **Add new MCP server**, then:

**OAuth:**

```json
{
  "mcpServers": {
    "ink": {
      "url": "https://mcp.ml.ink/mcp"
    }
  }
}
```

**API key:**

```json
{
  "mcpServers": {
    "ink": {
      "url": "https://mcp.ml.ink/mcp",
      "headers": {
        "Authorization": "Bearer dk_live_YOUR_API_KEY"
      }
    }
  }
}
```

---

### Windsurf

Open **Settings** → **MCP** → **Add Server**:

**OAuth:**

```json
{
  "mcpServers": {
    "ink": {
      "serverUrl": "https://mcp.ml.ink/mcp"
    }
  }
}
```

**API key:**

```json
{
  "mcpServers": {
    "ink": {
      "serverUrl": "https://mcp.ml.ink/mcp",
      "headers": {
        "Authorization": "Bearer dk_live_YOUR_API_KEY"
      }
    }
  }
}
```

---

### OpenAI Codex CLI

```bash
codex mcp add --transport http ink https://mcp.ml.ink/mcp \
  --header "Authorization: Bearer dk_live_YOUR_API_KEY"
```

---

### ChatGPT

Available as an MCP App. Go to **Settings** → **Apps** → search for **Ink** and connect via OAuth.

---

### Cline / Roo Code (VS Code)

Open the MCP settings in the extension and add:

```json
{
  "mcpServers": {
    "ink": {
      "url": "https://mcp.ml.ink/mcp",
      "headers": {
        "Authorization": "Bearer dk_live_YOUR_API_KEY"
      }
    }
  }
}
```

---

### Any MCP Client

The server endpoint is:

```
https://mcp.ml.ink/mcp
```

- **Transport**: Streamable HTTP
- **Auth**: OAuth 2.1 (Authorization Code + PKCE) or API key via `Authorization: Bearer` header

---

## Tools

### Services

| Tool | Description |
|------|-------------|
| `create_service` | Deploy a service from a git repo |
| `list_services` | List all deployed services |
| `get_service` | Get service details, build/runtime logs |
| `update_service` | Update config (repo, branch, port, env, resources, commands) |
| `redeploy_service` | Redeploy to pull latest code |
| `delete_service` | Delete a service and its resources |

### Databases

| Tool | Description |
|------|-------------|
| `create_resource` | Provision a database (SQLite via Turso) |
| `list_resources` | List all databases |
| `get_resource` | Get connection details (URL + auth token) |
| `delete_resource` | Delete a database |

### Git

| Tool | Description |
|------|-------------|
| `create_repo` | Create a git repo (internal or GitHub) |
| `get_git_token` | Get a temporary token to push code |

### Custom Domains & DNS

| Tool | Description |
|------|-------------|
| `add_custom_domain` | Attach a custom domain to a service |
| `remove_custom_domain` | Remove a custom domain |
| `list_delegations` | List delegated zones and their status |
| `add_dns_record` | Add DNS record (A/AAAA/CNAME/MX/TXT/CAA) |
| `delete_dns_record` | Remove a DNS record |
| `list_dns_records` | List records in a zone |

### Workspaces

| Tool | Description |
|------|-------------|
| `workspace_list` | List workspaces you own or belong to |
| `workspace_create` | Create a team workspace |
| `workspace_delete` | Delete a workspace |
| `workspace_invite` | Invite a user by email or git username |
| `workspace_accept_invite` | Accept a workspace invite |
| `workspace_decline_invite` | Decline a workspace invite |
| `workspace_revoke_invite` | Revoke a pending invite |
| `workspace_remove_member` | Remove a member |
| `workspace_list_members` | List members and roles |
| `workspace_list_invites` | List pending invites |

### Projects & Identity

| Tool | Description |
|------|-------------|
| `list_projects` | List projects in a workspace |
| `account_status` | Get account details, balance, GitHub App status |

### Chat & Audit

| Tool | Description |
|------|-------------|
| `chat` | Send or read messages in workspace/project chat |
| `list_action_log` | Query audit log |

---

## Examples

### Deploy a Next.js app

```
You: Deploy my-app from GitHub

Agent: create_service(repo="user/my-app", name="my-app", host="github.com")
→ https://my-app.ml.ink
```

### Deploy with environment variables

```
You: Deploy my-api with a database URL

Agent: create_service(
  repo="user/my-api",
  name="my-api",
  env_vars={"DATABASE_URL": "libsql://..."}
)
→ https://my-api.ml.ink
```

### Deploy from internal git (no GitHub needed)

```
You: Create a repo and deploy my code

Agent: create_repo(name="my-project")
Agent: get_git_token(name="my-project")
→ Push code to git.ml.ink
Agent: create_service(repo="my-project", name="my-project")
→ https://my-project.ml.ink
```

### Provision a database and wire it up

```
You: I need a database for my app

Agent: create_resource(name="my-db", type="sqlite")
Agent: get_resource(name="my-db")
→ Returns URL + auth token
Agent: update_service(name="my-app", env_vars={"DB_URL": "libsql://...", "DB_TOKEN": "..."})
Agent: redeploy_service(name="my-app")
```

---

## Supported Frameworks

Ink MCP auto-detects your framework and build settings. No configuration needed for:

**JavaScript/TypeScript** — Next.js, Remix, SvelteKit, Nuxt, Astro, Express, Fastify, Hono

**Python** — FastAPI, Flask, Django, Starlette

**Go** — Any Go server

**Rust** — Axum, Actix, Rocket

**Ruby** — Rails, Sinatra

**Static** — HTML/CSS/JS, Vite, Create React App

Custom Dockerfiles are also supported via `build_pack="dockerfile"`.

---

## Pricing

Every account starts with **$2 free credits** — no credit card required.

| Tier | Plan Fee | Included Credits | Services |
|------|----------|-----------------|----------|
| **Free** | $0 | $2 trial | 3 |
| **Hobby** | $5/mo | $5/mo | 25 |
| **Pro** | $20/mo | $20/mo | 200 |

Usage is metered per-minute for CPU and memory. See [ml.ink/pricing](https://ml.ink) for details.

---

## How It Works

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Agent   │────▶│ Ink MCP  │────▶│ Build    │────▶│ Deploy   │
│          │     │ Server   │     │ (auto)   │     │ to k8s   │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
                                                        │
                                                        ▼
                                                  Live URL at
                                                  *.ml.ink
```

1. Agent calls `create_service` with a repo name
2. Ink clones the repo, auto-detects the framework
3. Builds via BuildKit (cached — repeat builds are fast)
4. Deploys to Kubernetes with gVisor sandboxing
5. Returns the live URL

Push to your repo → auto-redeploy. The agent can read build and runtime logs via `get_service` to self-debug failures.

---

## Security

- All containers run in **gVisor sandboxes** (syscall-level isolation)
- **Network policies** block access to internal infrastructure
- **No privilege escalation**, all capabilities dropped
- API keys are **bcrypt-hashed** (only prefix stored for lookup)
- OAuth 2.1 with **PKCE** (no client secrets exposed)

---

## Links

- **Website**: [ml.ink](https://ml.ink)
- **Documentation**: [docs.ml.ink](https://docs.ml.ink)
- **Status**: [ink.instatus.com](https://ink.instatus.com)

---

## License

MIT
