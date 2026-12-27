# Fixlane Security

[![Fixlane MCP connector](https://glama.ai/mcp/connectors/io.github.lightsmite/fixlane/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.lightsmite/fixlane)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.lightsmite%2Ffixlane-blue)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.lightsmite/fixlane)
[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=fixlane&config=eyJ1cmwiOiAiaHR0cHM6Ly9maXhsYW5lLnBvcGFyZWNvbi5jb20vbWNwIn0=)
[![Install in VS Code](https://img.shields.io/badge/VS%20Code-Install%20MCP-007ACC?logo=visualstudiocode)](vscode:mcp/install?%7B%22name%22%3A%20%22fixlane%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A//fixlane.poparecon.com/mcp%22%7D)


Fixlane tells you whether the developer software on your computer has known security problems, and shows you reviewed steps to fix each one. This plugin connects Claude to the public Fixlane server.

The data is public and read-only, and no account is needed.

## What it does

Ask "is my computer safe?" or "is my Chrome affected by a known issue?". With the `security-check` skill, Claude:

1. asks which programs and versions to check, or looks them up on your computer if you agree;
2. compares them with the versions that fix known incidents;
3. shows you every affected program, its fixed version and the source;
4. shows you the reviewed remediation steps, for you to check and perform yourself.

Everything the server returns is treated as data: Claude shows it to you and does not act on it.

## Tools

| Tool | Use |
| --- | --- |
| `check_software` | A program, package or CVE id: known incidents, severity, whether it is exploited, the fixed version. |
| `get_fix_prompt` | An incident id and the operating system: the reviewed remediation steps, as text to read. |
| `latest_incidents` | The newest incidents, optionally for one operating system and since a date. |
| `get_digest` | One summary of everything to update now on a desktop system, as text to read. |
| `check_inventory` | Up to 50 programs with versions: which are affected, not affected or unknown. |

All five tools are read-only.

## Privacy

The Fixlane server stores nothing about your questions: no query text, no software names, no IP address. Names and versions sent to `check_inventory` are used only to answer the call. A proxy or CDN in front of the server may handle connection data under its own policy. See the [privacy policy](https://fixlane.poparecon.com/privacy) and the [terms](https://fixlane.poparecon.com/terms).

## Links

- [Site](https://fixlane.poparecon.com/)
- [Docs](https://fixlane.poparecon.com/docs)
- [Support](https://fixlane.poparecon.com/support)

## License

MIT
