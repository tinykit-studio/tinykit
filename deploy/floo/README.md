# Deploying tinykit to Floo

[Floo](https://getfloo.com) runs production web apps for agents, with hosting,
managed Postgres, sign-in, scheduled jobs, file storage, secrets, and logs
managed through its MCP server and API. This guide deploys tinykit on Floo
hosting, reusing the same build and start commands as the
[Railway](../railway/README.md) and [Docker](../docker/README.md) guides.

## Prerequisites

- A Floo account and API key
- An MCP-capable agent (for example Muse, Cursor, or Codex)
- Optional: an LLM API key (OpenAI, Anthropic, Gemini, or DeepSeek). AI can
  also be configured later in Settings, as with Docker.

## Quick Deploy

### 1. Connect your agent to Floo

Add the remote Floo MCP server to your agent's MCP configuration. It uses
Streamable HTTP and accepts OAuth, or an `Authorization: Bearer` header with
your Floo API key:

```json
{
  "mcpServers": {
    "floo": {
      "type": "http",
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${FLOO_KEY}"
      }
    }
  }
}
```

Keep the key itself in your agent's secret or environment configuration, not
in a committed config file. See the
[Floo MCP docs](https://getfloo.com/docs/guides/mcp) for setup details.

### 2. Ask your agent to deploy tinykit

From a checkout of this repository, ask your agent to create a Floo app for
tinykit with:

- **Build command:** `npm install && npm run build`
  (`npm install` also downloads the PocketBase binary via `postinstall`)
- **Start command:** `chmod +x ./deploy/railway/start.sh && ./deploy/railway/start.sh`

  Despite the path, that script is the shared production start script: it
  starts PocketBase on `127.0.0.1:8091`, waits for its health check, then
  starts the built SvelteKit server. The Docker image uses it too.
- **Health check path:** `/tinykit`

### 3. Add persistent storage (CRITICAL)

tinykit keeps state on disk, so attach persistent storage for both paths
before first use:

1. **`pocketbase/pb_data`** (`/app/pocketbase/pb_data` in the Docker image)
   - Stores the database, auth, setup credentials, and uploaded files
   - Recommended: 1GB (500MB minimum, 5GB if using file uploads)
2. **`workspace`** (`/app/workspace`, or wherever `WORKSPACE_DIR` points)
   - Stores project source code and compiled output
   - Recommended: 1GB (500MB minimum, 2GB for heavy use)

**Without persistent storage for these paths, all data is lost when the app
restarts or redeploys.** Confirm both paths are on persistent storage before
creating your account or building projects you care about.

### 4. Configure environment variables

Set these as Floo app secrets / environment variables:

```bash
# Server config
HOST=0.0.0.0
# PORT: use the port Floo assigns the app; do not hard-code one if Floo sets it
BODY_SIZE_LIMIT=10M
WORKSPACE_DIR=/app/workspace

# Optional: AI provider (or configure AI in Settings after setup)
# A nonempty LLM_API_KEY or LLM_BASE_URL overrides saved AI settings.
# LLM_PROVIDER=openai
# LLM_API_KEY=sk-...
# LLM_MODEL=gpt-4
```

### 5. Deploy and finish setup

Deploy the app, then open its Floo URL:

1. Visit `/setup` and create your account. Complete setup before sharing the
   URL publicly.
2. Open `/tinykit` and start building, or configure an AI provider in
   Settings first.

## Environment Variables Reference

### Optional: AI provider

AI configuration is optional. Use templates and the editor, configure a
provider in Settings, or set:

| Variable | Description | Example |
|----------|-------------|---------|
| `LLM_PROVIDER` | AI provider | `openai`, `anthropic`, `gemini`, `deepseek` |
| `LLM_API_KEY` | API key for the LLM provider | `sk-...` |
| `LLM_MODEL` | Model to use | `gpt-4`, `claude-sonnet-4.5` |
| `LLM_BASE_URL` | Custom LLM endpoint | Provider default |

See [AI providers](../../docs/ai-providers.md) for DeepSeek and custom URLs.

### Server

| Variable | Description | Default |
|----------|-------------|---------|
| `HOST` | Server host | `0.0.0.0` |
| `PORT` | Server port (use the port Floo assigns) | Platform-assigned |
| `BODY_SIZE_LIMIT` | Maximum request body size | `10M` |
| `WORKSPACE_DIR` | Project storage path | `/app/workspace` |
| `POCKETBASE_URL` | External PocketBase URL (only if not using the built-in one) | `http://127.0.0.1:8091` |

## Persistent Storage and Backups

- `pocketbase/pb_data` contains the database, uploaded files, and setup
  credentials. Keep it on persistent storage when redeploying, and back it
  up before updating tinykit. Backups include app data and credentials, so
  store them securely.
- `workspace` contains project source and compiled output. It does not store
  `node_modules`, which is not needed at runtime.
- Typical size per project is 500KB to 20MB (source and compiled HTML are
  each roughly 50-200KB; data files vary by app).

## Monitoring and Logs

Ask your agent to fetch the Floo app's logs through the Floo MCP server, or
check them in Floo. A healthy deployment answers on `/tinykit`, and
PocketBase answers its internal health check on `127.0.0.1:8091` during
startup.

## Troubleshooting

### Deployment failed

1. Check the build logs in Floo.
2. Verify the build command is `npm install && npm run build` and Node.js
   is 18 or newer.
3. Verify the start command points at `deploy/railway/start.sh`.

### PocketBase not starting

1. Check the app logs for the PocketBase startup messages.
2. Verify persistent storage is attached at `pocketbase/pb_data`.
3. Check nothing else is using internal port 8091.

### App not accessible

1. Verify the deployment completed and the health check on `/tinykit`
   passes.
2. Verify `HOST=0.0.0.0` and that `PORT` matches the port Floo assigns.
3. Complete `/setup` before expecting the builder at `/tinykit` to work.

### Lost data after restart

**Cause:** persistent storage was not attached.
**Fix:** attach persistent storage for `pocketbase/pb_data` and `workspace`
(see step 3), then redeploy. Data from before the fix cannot be recovered
from the ephemeral filesystem.

## Support

- **Issues:** https://github.com/tinykit-studio/tinykit/issues
- **Floo MCP docs:** https://getfloo.com/docs/guides/mcp
- **Other targets:** [Railway](../railway/README.md),
  [Docker](../docker/README.md)
