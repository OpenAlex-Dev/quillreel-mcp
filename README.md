# QuillReel Remote MCP Server

Official companion repository and discovery manifest for **[QuillReel](https://quillreel.com)** — an audio-first viral video script extractor, 0–5s hook & WPM pacing telemetry studio, and Creator Watchlist for TikTok, Instagram Reels, YouTube Shorts, YouTube, X, Facebook, and Podcasts.

- **Website**: https://quillreel.com
- **MCP Documentation**: https://quillreel.com/mcp
- **Remote Endpoint (Streamable HTTP)**: `https://quillreel.com/api/mcp`
- **Official MCP Registry ID**: [`com.quillreel/quillreel`](https://registry.modelcontextprotocol.io/v0.1/servers?search=quillreel)
- **Discovery Manifest**: https://quillreel.com/.well-known/mcp.json
- **LLMs Index**: https://quillreel.com/llms.txt

## Capabilities

- **Audio-First Video Script Extraction**: Pull clean, punctuated spoken scripts from public TikTok, Instagram Reels, YouTube Shorts, YouTube, X, Facebook, and Podcast links—even when captions are turned off or burned into pixels.
- **0–5s Hook & WPM Pacing Telemetry**: Automatically measure opening hook word count, words-per-minute (WPM) speaking pace curves, and Story Beats structure.
- **Creator Watchlist Feeds**: Monitor target creators and pull structured recent scripts directly into your agent workflows.
- **Multi-Format Exports & 21-Language Translation**: Export Markdown, TXT, PDF, SRT, VTT, Word, and CSV.

## Quick Connect (Streamable HTTP)

Generate a personal API key at [quillreel.com/settings/apikeys](https://quillreel.com/settings/apikeys), then add QuillReel to any MCP-compatible client:

### Claude Code / Claude Desktop / Cursor / Windsurf / Antigravity

```json
{
  "mcpServers": {
    "quillreel": {
      "url": "https://quillreel.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_QUILLREEL_API_KEY"
      }
    }
  }
}
```

### OpenAI Codex CLI

```toml
[mcp_servers.quillreel]
url = "https://quillreel.com/api/mcp"
bearer_token_env_var = "QUILLREEL_API_KEY"
```

### OpenClaw / Hermes Agent / Custom HTTP Clients

- **Transport**: Streamable HTTP (`POST https://quillreel.com/api/mcp`)
- **Auth**: `Authorization: Bearer YOUR_QUILLREEL_API_KEY`

## Support

- Documentation & interactive setup: https://quillreel.com/mcp
- Contact: support@quillreel.com
