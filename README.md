<h1 align="center">CS Crawler MCP</h1>

<p align="center">
  A web crawling MCP server, by Steff Vanhaverbeke, <a href="https://coachsteff.live">CoachSteff.live</a>.
</p>

<p align="center">
  <a href="https://github.com/CoachSteff/cs-crawler-mcp/releases"><img alt="Release" src="https://img.shields.io/github/v/release/CoachSteff/cs-crawler-mcp?color=00BFFF&label=release"></a>
  <a href="LICENSE"><img alt="Licence: MIT" src="https://img.shields.io/github/license/CoachSteff/cs-crawler-mcp?color=659E2E"></a>
  <a href="TRADEMARKS.md"><img alt="Brand: all rights reserved" src="https://img.shields.io/badge/brand-all%20rights%20reserved-393939"></a>
  <a href="CONTRIBUTING.md"><img alt="Educational example" src="https://img.shields.io/badge/purpose-educational%20example-7E00FF"></a>
  <a href="CONTRIBUTING.md"><img alt="Contributions: not accepted" src="https://img.shields.io/badge/contributions-not%20accepted-A61C38"></a>
  <br>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white">
  <img alt="MCP server" src="https://img.shields.io/badge/MCP-server-393939">
  <a href="https://github.com/unclecode/crawl4ai"><img alt="Built on crawl4ai" src="https://img.shields.io/badge/built%20on-crawl4ai-393939"></a>
</p>

> **An example for educational purposes.** This is a real tool Steff built for her own use, published so others can
> learn from it. Copy it freely and make it your own; please do not contribute to it. No issues or pull requests, see
> [CONTRIBUTING.md](CONTRIBUTING.md).

A Model Context Protocol (MCP) server that provides web crawling functionality via the crawl4ai library.

## Features

- Web crawling with multiple output formats
- Metadata extraction
- MCP integration
- Easy deployment

## Quick Start

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Install Playwright: `python -m playwright install chromium`
4. Configure your MCP client

## Installation

```bash
git clone https://github.com/CoachSteff/cs-crawler-mcp.git
cd cs-crawler-mcp
pip install -r requirements.txt
python -m playwright install chromium
```

### Local configuration

This project uses a local `config.json` (ignored by git) and ships a `config.json.template`.

```bash
cp config.json.template config.json
# Edit python_path and server_path to your environment
```

CI/tests will fall back to `config.json.template` for schema checks when `config.json` is absent.

## Usage

Add to your MCP client configuration (Claude Desktop, Cursor, etc.). Two options:

- NPX (no Python pre-install, auto-bootstraps a local venv on first run):

```json
{
  "mcpServers": {
    "cs-crawler": {
      "command": "npx",
      "args": ["-y", "github:CoachSteff/cs-crawler-mcp@main"],
      "env": {}
    }
  }
}
```

- Direct Python entrypoint (after `pip install -r requirements.txt`):

```json
{
  "mcpServers": {
    "cs-crawler": {
      "command": "python3",
      "args": ["/absolute/path/to/cs-crawler-mcp/server.py"],
      "env": {}
    }
  }
}
```

## Available Tools

- `crawl_url` - Crawl a single URL
- `get_metadata` - Extract page metadata

## License

MIT, see [LICENSE](LICENSE). The CoachSteff name is not covered: [TRADEMARKS.md](TRADEMARKS.md).
