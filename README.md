# genframe plugin for Cursor (Grok Build)

Create pictures, short videos and SVG vectors with many AI models without leaving the editor. The plugin connects the hosted genframe MCP server and adds one skill that shows the agent how to use it.

## What you can do

- Create pictures from a description, with optional reference pictures
- Make a short video from text or from a picture
- Turn a picture into an SVG
- Upscale a picture or remove its background
- See your recent creations and your credit balance

## Setup

1. Install the plugin.
2. Ask for something, for example: `Create a 16:9 hero image of a cozy coffee shop at sunrise and save it to public/hero.png`.
3. When genframe asks, sign in with your genframe account and click **Allow**. There is no API key to paste.

To connect without the plugin, add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "genframe": {
      "url": "https://app.genframe.ai/mcp"
    }
  }
}
```

## Account and cost

The plugin is free. A genframe account is required: create one at https://app.genframe.ai. Generations use the credits of that account at the same prices as on the site, and failed generations are refunded. Checking the balance, models and job status is free. Some models and tools depend on the plan. Prices: https://genframe.ai/pricing/

## Data

The server receives the prompts and pictures you send to its tools and the account you sign in with. The plugin contains no code that runs on your computer. You can remove access at any time by removing the server.

- Privacy policy: https://genframe.ai/privacy/
- Terms of service: https://genframe.ai/terms/

## Support

info@genframe.ai · https://genframe.ai/contacts/

Made by Graphicmania OÜ, Estonia.
