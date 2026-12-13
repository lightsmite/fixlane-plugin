# Fixlane Security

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
