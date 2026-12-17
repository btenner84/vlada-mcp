# Installing the Vlada Health MCP server (for AI agents)

Vlada is a hosted remote MCP server. There is nothing to clone, build or run.

1. Endpoint (Streamable HTTP):
   - Every client: `https://mcp.vladahealth.com/mcp`. The first call returns 401 with a `WWW-Authenticate` header pointing at the protected-resource metadata; follow it, and the user signs in or creates a free account in the browser (OAuth 2.1, PKCE).
   - Headless clients that cannot open a browser: the same URL with header `Authorization: Bearer <VLADA_API_KEY>`. The user gets a key on their account page at https://www.vladahealth.com/account.
2. Cline (`cline_mcp_settings.json`):
   ```json
   {"mcpServers": {"vlada": {"type": "streamableHttp", "url": "https://mcp.vladahealth.com/mcp", "headers": {"Authorization": "Bearer ${VLADA_API_KEY}"}}}}
   ```
3. Verify: call `find_data_sources` with a question such as "Medicare Advantage enrollment by county". A list of sources with coverage means it works.

Every tool is read-only. No patient records are served.
