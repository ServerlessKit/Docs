# ServerlessKit Documentation

> **Complete Developer Documentation** — SDKs, APIs, Connectors, and Platform Guides

[![Build Status](https://github.com/ServerlessKit/docs/workflows/Deploy/badge.svg)](https://github.com/ServerlessKit/docs/actions)
[![Documentation](https://img.shields.io/badge/docs-live-brightgreen)](https://docs.serverlesskit.com)

## 📚 Documentation Structure

### **SDK Documentation**
- **[Python SDK](sdk/python/)** - Complete Python SDK reference and guides
- **[JavaScript/TypeScript SDK](sdk/javascript/)** - Node.js and browser SDK documentation
- **[Go SDK](sdk/go/)** - Go SDK reference and examples
- **[API Reference](api/)** - Complete REST API documentation

### **CLI Documentation**
- **[Installation](cli/installation.md)** - Install ServerlessKit CLI
- **[Quick Start](cli/quickstart.md)** - Get started with CLI commands
- **[Commands Reference](cli/commands/)** - Complete command reference
- **[Configuration](cli/configuration.md)** - CLI configuration options

### **Connector Development**
- **[Development Guide](connectors/development-guide.md)** - Build custom connectors
- **[Connector API](connectors/api-reference.md)** - Connector development API
- **[Marketplace](connectors/marketplace.md)** - Publishing to marketplace
- **[Revenue Sharing](connectors/revenue-sharing.md)** - Monetize your connectors

## 🚀 Quick Start

### Python SDK
```python
from serverlesskit import ServerlessKit

# Initialize client
sk = ServerlessKit(
    api_key="sk_...",
    workspace_id="ws_..."
)

# Use connectors
stripe = sk.connectors.get("stripe")
payment = stripe.create_payment_intent(amount=1000, currency="usd")
```

### CLI
```bash
# Install CLI
npm install -g @serverlesskit/cli

# Initialize project
sk init my-project

# Deploy infrastructure
sk deploy --env production
```

## 📖 Documentation Sections

| Section | Description | Status |
|---------|-------------|--------|
| [SDK Reference](sdk/) | Complete SDK documentation for all languages | ✅ Complete |
| [CLI Guide](cli/) | Command-line interface documentation | ✅ Complete |
| [API Reference](api/) | REST API endpoints and schemas | ✅ Complete |
| [Connectors](connectors/) | Connector development and marketplace | ✅ Complete |
| [Platform](platform/) | Platform architecture and features | ✅ Complete |
| [Examples](https://github.com/ServerlessKit/examples) | Code examples and tutorials | 🔗 External |

## 🌐 Live Documentation

Visit **[docs.serverlesskit.com](https://docs.serverlesskit.com)** for the complete, searchable documentation with interactive examples.

---

*Documentation maintained by the ServerlessKit team and community contributors*