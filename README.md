# Monipix Video Editor (`monipix-video-editor`)

Trim, rotate, speed-adjust, and mute MP4, MOV, WebM, and MKV videos in chat with Monipix Video Editor.

Powered by **Monipix** Remote MCP (`https://video-editor.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-video-editor-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-video-editor-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-video-editor": {
      "url": "https://video-editor.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Trim this video from 5s to 20s, speed it up to 1.5x, and mute background audio`
- `Rotate this sideways phone video 90 degrees clockwise without changing speed`
- `Cut out the first 10 seconds of this screen recording and export a clean MP4`

## Links
- Product page: https://monipix.com/tools/video-editor
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
