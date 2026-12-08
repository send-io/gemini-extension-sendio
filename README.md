# send.io extension for Gemini CLI

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Connects [Gemini CLI](https://geminicli.com) to the hosted
[send.io](https://www.send.io) MCP server at `https://api.send.io/mcp`. Send
email, check domain setup, manage templates, contacts and broadcast drafts,
and find out why an email did not arrive.

## Install

```bash
gemini extensions install https://github.com/send-io/gemini-extension-sendio
```

Then sign in with send.io (it opens your browser):

```
/mcp auth sendio
```

You choose the team and the access (Full access, Sending only or Read only)
on send.io. A new connection starts on Drafts only: its send tools are refused
until an admin of the team allows sending under Connected apps.

You need a send.io account.

## With an API key instead

Add the server to `~/.gemini/settings.json` yourself:

```json
{
  "mcpServers": {
    "sendio": {
      "type": "http",
      "url": "https://api.send.io/mcp",
      "headers": { "Authorization": "Bearer $SENDIO_API_KEY" }
    }
  }
}
```

## Docs

- MCP server and its tools: https://developer.send.io/docs/mcp
- Other clients (Claude, Cursor, VS Code, Codex, Zed): same page

## License

MIT. See [LICENSE](LICENSE).
