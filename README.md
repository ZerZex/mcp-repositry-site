# MCP Registry (static)

This is a minimal static MCP registry site that exposes a single registry file containing only the GitHub Copilot (Cloud) MCP entry.

Files:
- `registry.json` — the registry file (only the GitHub Cloud MCP entry).
- `index.html` — simple UI that shows the entry.
- `styles.css` — minimal styles.

Deploy to Azure Storage Static Website (quick):

1. Create resource group and storage account:

```bash
az group create -n my-rg -l westus2
az storage account create -n mystorageacct$RANDOM -g my-rg -l westus2 --sku Standard_LRS --kind StorageV2
```

2. Enable static website and upload files:

```bash
az storage blob service-properties update --account-name <STORAGE_NAME> --static-website --index-document index.html
az storage blob upload-batch -s ./ -d '$web' --account-name <STORAGE_NAME>
```

3. The endpoint will be `https://<STORAGE_NAME>.z13.web.core.windows.net` (or similar) — check portal or `az storage account show` for the exact URL.

Deploy with Azure Static Web Apps (from GitHub): follow the Azure Static Web Apps GitHub Action setup for a static site repository.

Note: `registry.json` intentionally contains only the GitHub Copilot (Cloud) MCP entry as requested.
