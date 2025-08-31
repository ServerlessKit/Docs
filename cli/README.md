# ServerlessKit CLI Documentation

Complete documentation for the ServerlessKit Command Line Interface.

## Installation

```bash
npm install -g @serverlesskit/cli
```

## Quick Start

```bash
# Initialize new project
sk init my-project

# Configure credentials
sk config set api-key sk_test_...
sk config set workspace-id ws_...

# Deploy infrastructure
sk deploy --env production
```

## Command Reference

### [Project Management](commands/project.md)
- `sk init` - Initialize new project
- `sk deploy` - Deploy infrastructure
- `sk destroy` - Destroy infrastructure

### [Connector Management](commands/connectors.md)
- `sk connectors list` - List available connectors
- `sk connectors install` - Install connector
- `sk connectors configure` - Configure connector

### [Configuration](commands/config.md)
- `sk config get` - Get configuration value
- `sk config set` - Set configuration value
- `sk config list` - List all configuration

## Configuration

The CLI stores configuration in `~/.serverlesskit/config.json`:

```json
{
  "api_key": "sk_test_...",
  "workspace_id": "ws_...",
  "base_url": "https://api.serverlesskit.com",
  "default_env": "development"
}
```

## Examples

See [examples/cli/](../../examples/cli/) for complete CLI usage examples.