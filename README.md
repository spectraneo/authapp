# AuthApp

A .NET console application that authenticates with Azure AD using Microsoft Authentication Library (MSAL).

## Requirements

- .NET 8.0
- Azure AD app registration

## Setup

1. Create a `.env` file with:
```
CLIENT_ID=your_azure_app_client_id
TENANT_ID=your_azure_tenant_id
```

2. Run the application:
```bash
dotnet run
```

## What it does

- Loads configuration from `.env` file
- Attempts silent authentication first
- Falls back to interactive authentication if needed
- Outputs the acquired access token
