# risify-mcp (retired)

> **This local install is retired and gets no more updates.** Risify now connects to your AI assistant directly, with no install and no API key:
>
> 1. In your AI assistant, add Risify as a custom connector with the URL `https://mcp.risify.app/mcp`.
> 2. Sign in through Risify when asked.
> 3. Remove the old local `risify-mcp` from your assistant's settings.
>
> You can also find this URL in the Risify app under **Settings > MCP**. Existing local installs keep working for now.
>
> **This repository is archived (read-only) since 2026-12-16.** Why: Risify's MCP server now runs inside Risify itself, at `https://mcp.risify.app/mcp`. You connect it once in your AI assistant and sign in with your Risify account: no program to install, no API key to copy, and every update arrives automatically. The local program in this repository is no longer developed. Its existing releases stay available here, so current installs keep working until you switch.

## Uninstall the local version

First remove the `risify` entry from your AI assistant's MCP settings, then delete the program.

### macOS / Linux

```bash
sudo rm /usr/local/bin/risify-mcp
```

### Windows (PowerShell)

```powershell
Remove-Item "$env:LOCALAPPDATA\risify-mcp" -Recurse -Force
```

After removal, you may also want to remove `%LOCALAPPDATA%\risify-mcp` from your PATH environment variable via System Settings.
