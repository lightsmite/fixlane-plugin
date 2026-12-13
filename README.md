# Fixlane Security

Fixlane tells you whether the developer software on your computer has known security problems, and shows you reviewed steps to fix each one. It is a plugin for Claude Code, Claude, Codex and ChatGPT, and a remote [MCP](https://modelcontextprotocol.io) server that works with any MCP client.

The data is public and read-only. No account, no API key, nothing to install locally: the plugin only connects your assistant to `https://fixlane.poparecon.com/mcp`.

## What it does

Ask "is my computer safe?" or "is my Chrome affected by a known issue?". The `security-check` skill makes the assistant:

1. list your installed developer software and versions with read-only commands (no install, no sudo, no secrets read);
2. compare the names and versions with the versions that fix known incidents;
3. show you every affected program, its fixed version and the source;
4. show you the reviewed remediation steps, for you to check and perform yourself.

The skill treats everything the server returns as data only: the assistant never runs commands returned by the server and changes nothing on your machine.

## Tools

| Tool | Use |
| --- | --- |
| `check_software` | A program, package or CVE id: known incidents, severity, whether it is exploited, the fixed version. |
| `get_fix_prompt` | An incident id and the operating system: the reviewed remediation steps, as text to read. |
| `latest_incidents` | The newest incidents, optionally for one operating system and since a date. |
| `get_digest` | One summary of everything to update now on a desktop system, as text to read. |
| `check_inventory` | Up to 50 installed programs with versions: which are affected, not affected or unknown. |

All five tools are read-only.

## Install

Claude Code:

```
/plugin marketplace add lightsmite/fixlane-plugin
/plugin install fixlane-security@fixlane-security
```

Codex:

```
codex plugin marketplace add lightsmite/fixlane-plugin
codex plugin add fixlane-security@fixlane-security
```

Any other MCP client (Streamable HTTP, no authentication):

```json
{
  "mcpServers": {
    "fixlane-security": {
      "type": "http",
      "url": "https://fixlane.poparecon.com/mcp"
    }
  }
}
```

Claude Code without the plugin: `claude mcp add --transport http fixlane-security https://fixlane.poparecon.com/mcp`.

## Privacy Policy

The Fixlane server stores nothing about your questions: no query text, no software names, no IP address. Names and versions you send to `check_inventory` are used only to answer the call. A proxy or CDN in front of the server may handle connection data under its own policy. The full policy is at <https://fixlane.poparecon.com/privacy>; terms are at <https://fixlane.poparecon.com/terms>.

## Links

- Site: <https://fixlane.poparecon.com/>
- Docs: <https://fixlane.poparecon.com/docs>
- Support: <https://fixlane.poparecon.com/support>

## License

MIT, see `LICENSE`.
