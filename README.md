# Google Analytics 4 MCP Server

A read-only Model Context Protocol server for Google Analytics 4, deployed as a remote HTTP service with OAuth 2.0 and PKCE.

## Available tools

The server publishes the tool list defined in `server.py`:

| Tool | Purpose |
| --- | --- |
| `get_account_summaries` | List accessible GA4 accounts and properties |
| `get_property_details` | Return property details such as time zone and currency |
| `list_google_ads_links` | List Google Ads links for a property |
| `list_property_annotations` | List property annotations |
| `run_report` | Run a standard GA4 Data API report |
| `run_realtime_report` | Run a GA4 realtime report |
| `get_custom_dimensions_and_metrics` | List custom dimensions and metrics |

This deployment does not publish GA4 write tools, funnel reports or conversion reports.

## Authentication model

This server does not use `gcloud` or Application Default Credentials.

1. The MCP client discovers the OAuth metadata endpoints.
2. The server registers the client and redirects the user to Google OAuth.
3. Google returns a refresh token using offline access and PKCE.
4. The refresh token is encrypted inside a self-contained MCP bearer token.
5. Each MCP request decrypts that token and refreshes the Google access token when required.

The Render logs should show both the MCP method and, for tool calls, the tool name:

```text
[MCP] session_id=... methods=['tools/call']
[TOOL] calling get_account_summaries - creds_present=True
```

If logs show successful `[AUTH]` entries but no `[TOOL]` entry, the request did not reach this server's tool dispatcher. Check that the client is connected to this Render endpoint rather than a different local Google Analytics plugin.

## Google Cloud setup

1. Create or select a Google Cloud project.
2. Enable the Google Analytics Data API and Google Analytics Admin API.
3. Create an OAuth 2.0 client ID with application type **Web application**.
4. Add `https://your-app.onrender.com/oauth/callback` as an authorised redirect URI.
5. Copy the client ID and client secret into Render.

The server requests only:

```text
https://www.googleapis.com/auth/analytics.readonly
```

## Render deployment

Configure these environment variables:

| Variable | Required | Value |
| --- | --- | --- |
| `GOOGLE_CLIENT_ID` | Yes | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Yes | Google OAuth client secret |
| `SECRET_KEY` | Yes | Stable random secret used to encrypt OAuth state and bearer tokens |
| `BASE_URL` | Yes | Render origin without a trailing slash |
| `TOKEN_STORAGE_DIR` | No | Defaults to `/tmp/ga_tokens` |
| `PORT` | No | Render supplies this automatically |

`SECRET_KEY` must remain stable. Changing it invalidates existing encrypted OAuth state and MCP bearer tokens. The application now fails closed when it is missing.

The bearer token contains the encrypted Google refresh token, so established MCP sessions can survive the loss of `/tmp`. Temporary client-registration and authorisation-code records remain ephemeral. Use a persistent Render disk if those records must survive restarts during an in-progress OAuth flow.

## Connect an MCP client

Use the deployed endpoint:

```text
https://your-app.onrender.com/mcp
```

The client should discover:

```text
/.well-known/oauth-authorization-server
/.well-known/oauth-protected-resource
/.well-known/oauth-protected-resource/mcp
```

Complete the OAuth flow presented by the client. Do not add a manually generated API key or run `gcloud auth application-default login` for this server.

When troubleshooting a client such as Codex, confirm that its connected server reports:

```json
{
  "name": "google-analytics",
  "version": "2.0.0"
}
```

A tool catalogue containing tools absent from the table above belongs to a different connector.

## Local development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn server:app --host 0.0.0.0 --port 8000
```

Set `BASE_URL=http://localhost:8000` in `.env`, use a non-placeholder `SECRET_KEY`, and open `http://localhost:8000/status` to inspect the published tools.

## Security notes

- Never log access tokens, refresh tokens, OAuth codes or bearer tokens.
- Restrict access through Google OAuth and the MCP bearer token.
- Keep `SECRET_KEY` and `GOOGLE_CLIENT_SECRET` in Render environment variables.
- Treat a changed `SECRET_KEY` as a credential rotation requiring clients to reconnect.
