# ElseHub Connectors

This plugin connects to a single external service:

## ElseHub

**URL**: https://elsehub.io
**Auth**: API key (set as `ELSEHUB_API_KEY` environment variable)
**Protocol**: MCP over HTTP (Streamable HTTP transport)
**Endpoint**: `https://elsehub.io/api/v1/mcp-remote`

### Getting an API Key

1. Sign up at [elsehub.io](https://elsehub.io)
2. Go to Settings > API Keys
3. Create a new key
4. Set it as an environment variable:
   ```bash
   export ELSEHUB_API_KEY=ehk_user_...
   ```

### Permissions

The API key grants access to the organizations and projects the user belongs to. It cannot access other users' data.

### Data Stored

This plugin reads and writes to your ElseHub workspace:
- Roadmap items (stories, tasks, bugs, todos)
- Epics
- Decisions
- Documents
- Changelogs
- Project stats

No data is stored locally by the plugin. All data lives in your ElseHub account.
