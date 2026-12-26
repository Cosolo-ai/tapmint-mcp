# Installing TapMint MCP (`https://tapmint.ai/mcp`)

TapMint is a remote Streamable HTTP MCP server requiring no local binary, Docker container, or environment variables.

## Steps for AI Clients
1. Add a remote HTTP MCP server named `tapmint` pointing to `https://tapmint.ai/mcp`:
   ```json
   {
     "mcpServers": {
       "tapmint": {
         "url": "https://tapmint.ai/mcp"
       }
     }
   }
   ```
2. Complete the browser WorkOS OAuth 2.1 sign-in prompt when your client connects (PKCE `S256`, RFC 9728 metadata at `https://tapmint.ai/.well-known/oauth-protected-resource/mcp`).
3. Verify the connection by calling the read-only tool `tapmint_explain` with `{"what": "capabilities"}`.
