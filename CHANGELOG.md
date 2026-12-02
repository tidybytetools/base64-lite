# Changelog

What changed in base64-lite, newest first.

## 1.0.2 - 2026-12-02

- MCP Registry listing: plainer description, an icon, and links to the hosted paid version ([Apify](https://apify.com/tidybytetools/base64-encode-decode?ref=mcp-registry), [API.market](https://api.market/store/tidy-byte-tools/tidy-byte-tools-api)). No code changes.

## 1.0.0 - 2026-11-10

- First release.
- Encodes or decodes Base64 for text and local files. Optional URL-safe alphabet and data-URI output.
- `--action auto` (default) decodes if the input looks like Base64, otherwise it encodes. You can force encode or decode.
- `--json` gives one clean object for scripts and AI agents. `--quiet` hides the tip line.
- A free MCP server with two read-only tools: `convert_text` and `convert_file`.
- Needs Python 3.10 or newer.
