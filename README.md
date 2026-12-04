# Asoka for coding agents

Asoka is the agent that administers your organization's business systems. This
plugin adds Asoka's MCP server to your coding agent: the agent sends Asoka your
asks in your own words, waits while Asoka works, and shows you Asoka's answers
and the files it produces. How to work with Asoka, and what it can do for your
organization, come from the server itself, so nothing is written to your
machine.

## Claude Code

```text
/plugin install asoka --marketplace asokahq/plugins
```

Then start a new session: while you are signed out, it puts `/mcp` in the
prompt box. Press Enter, pick `asoka` and sign in in the browser.
`/asoka:setup` shows who you are signed in as, what Asoka can do for your
organization, three asks to try, and any request of yours Asoka is still
waiting on. After that, ask for what you need. Without the plugin, the same
server is one command away:

```text
claude mcp add --transport http asoka https://app.asoka.com/mcp/asoka/v1
```

Update from the **Installed** tab in `/plugin`, or with
`claude plugin update asoka@asoka-plugins`.

## Claude desktop app

The desktop app's plugin search covers Anthropic's directory only, so searching
for Asoka finds nothing. Add this repository as a marketplace first:

1. On the **Plugins** page, open **Add** and choose **Add marketplace**.

   ![The Add menu with Add marketplace](docs/claude-desktop/1-add-marketplace.png)

2. Choose **Add from a repository**.

   ![The Add marketplace dialog](docs/claude-desktop/2-from-repository.png)

3. Type `https://github.com/asokahq/plugins`, pick
   **Use "https://github.com/asokahq/plugins"** and click **Sync**.

   ![The repository URL filled in, ready to sync](docs/claude-desktop/3-sync.png)

4. Asoka is listed. Click **Add to this computer**.

   ![Asoka with Add to this computer](docs/claude-desktop/4-add-to-computer.png)

5. Click **Continue** on the warning about plugins that run code.

   ![The warning about plugins that run code](docs/claude-desktop/5-trust.png)

6. Asoka shows as **Added**.

   ![Asoka added](docs/claude-desktop/6-added.png)

Then start a new Code session, type `/mcp`, pick `asoka` and sign in in the
browser. `/asoka:setup` confirms you are connected.

## Codex

```bash
codex plugin marketplace add asokahq/plugins
```

then install `asoka` and run its setup; Codex signs you in and shows the same
welcome. API-key users cannot use OAuth plugins such as this one.

## Other MCP clients

Kiro, Cursor, VS Code and other clients that connect to remote MCP servers can
use Asoka without the plugin. Add the server URL below. The first time the
client connects, it signs you in through your browser.

```text
https://app.asoka.com/mcp/asoka/v1
```

### Kiro

Add this to `~/.kiro/settings/mcp.json` for every workspace, or to
`.kiro/settings/mcp.json` in one workspace:

```json
{
  "mcpServers": {
    "asoka": {
      "url": "https://app.asoka.com/mcp/asoka/v1"
    }
  }
}
```

### Cursor

Add the JSON from the Kiro section to `~/.cursor/mcp.json` for every project,
or to `.cursor/mcp.json` in one project.

### VS Code

Run **MCP: Add Server** from the Command Palette, choose **HTTP** and enter the
server URL. To write the file by hand, add this to `.vscode/mcp.json`. VS Code
uses `servers` in place of `mcpServers` and adds `"type": "http"`:

```json
{
  "servers": {
    "asoka": {
      "type": "http",
      "url": "https://app.asoka.com/mcp/asoka/v1"
    }
  }
}
```
