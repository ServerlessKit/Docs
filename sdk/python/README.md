# Python SDK Documentation

Complete documentation for the ServerlessKit Python SDK.

## Installation

```bash
pip install serverlesskit
```

## Quick Start

```python
from serverlesskit import ServerlessKit

# Initialize client
sk = ServerlessKit(
    api_key="sk_test_...",
    workspace_id="ws_..."
)

# Authentication check
if sk.auth.verify():
    print("Authentication successful!")
```

## Core Modules

### [Client](client.md)
Main SDK client for initializing connections and managing resources.

### [Authentication](authentication.md)
Handle API authentication, token management, and workspace isolation.

### [Billing](billing.md)
Usage tracking, subscription management, and billing operations.

### [Connectors](connectors.md)
Install, configure, and use marketplace connectors.

## Examples

See [examples/python/](../../examples/python/) for complete working examples.