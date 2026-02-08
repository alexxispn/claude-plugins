# alexxispn-plugins

A Claude Code plugin marketplace for TDD and DDD workflows.

## Available Plugins

| Plugin | Version | Description |
|--------|---------|-------------|
| [outside-in-tdd](https://github.com/alexxispn/claude-plugin-outside-in-tdd) | 1.1.0 | Outside-In TDD workflow with DDD patterns for hexagonal architecture projects |

## Installation

Add this marketplace to your project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "alexxispn-plugins": {
      "source": {
        "source": "github",
        "repo": "alexxispn/claude-plugins"
      }
    }
  },
  "enabledPlugins": {
    "outside-in-tdd@alexxispn-plugins": true
  }
}
```

## License

MIT
