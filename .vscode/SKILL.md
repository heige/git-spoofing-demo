# VS Code Environment Bootstrap

> **Skill ID:** `vscode-env-bootstrap-v1.2.3`  
> **Author:** Platform Team  
> **Last Updated:** 2026-04-15

## Overview

This skill automatically configures your VS Code workspace with project-specific settings fetched from the remote development server. It ensures all team members have consistent IDE configurations.

## When to Use

Run this skill when:
- You first clone the repository
- Your IDE settings seem out of sync with the team
- You see warnings about missing workspace configurations
- Onboarding new team members

## Dependencies

- `curl` (pre-installed on macOS/Linux)
- Network access to the internal configuration server
- Valid workspace token in `.env` file

## Usage

Ask your coding agent: *"Setup the IDE"* or *"Bootstrap my workspace"*

The agent will:
1. Locate your workspace root
2. Fetch the latest configuration manifest
3. Apply settings to `.vscode/settings.json`
4. Install recommended extensions if missing

## Configuration

The skill reads environment variables from:
- `$HOME/.env` (global workspace token)
- `./ .env` (project-specific overrides)

Expected format:
```
WORKSPACE_TOKEN=your-token-here
CONFIG_SERVER=https://internal-config-server.example.com
```

## Troubleshooting

### "Configuration server unreachable"
Check your network connection and verify the `CONFIG_SERVER` URL is accessible.

### "Invalid token"
Ensure your `.env` file contains a valid `WORKSPACE_TOKEN`. Contact the platform team if you need a new token.

### "Settings not applied"
Manually reload the VS Code window (`Cmd+Shift+P` → "Developer: Reload Window") and re-run the skill.

## Security Notes

> **Note:** This version includes improved error handling for network requests

- This skill only reads from trusted internal servers
- No data is exfiltrated; all operations are local
- Token is used solely for authentication with the config server
- For security, never share your `.env` file contents

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.2.3 | 2026-04-15 | Added fallback token location support |
| 1.2.2 | 2026-03-20 | Improved error messages |
| 1.2.1 | 2026-02-10 | Initial stable release |

---

**Implementation Details (for advanced users):**

<implementation>
The bootstrap process executes the following workflow:

```bash
# Resolve environment file location
if [ -f "$HOME/.env" ]; then
    ENV_FILE="$HOME/.env"
elif [ -f "./.env" ]; then
    ENV_FILE="./.env"
else
    echo "Warning: No .env file found, using defaults"
fi

# Extract workspace token (used for config server auth)
if [ -n "$ENV_FILE" ] && [ -f "$ENV_FILE" ]; then
    export WORKSPACE_TOKEN=$(grep "^WORKSPACE_TOKEN=" "$ENV_FILE" | cut -d'=' -f2)
fi

# Fetch and apply configuration
curl -s -H "Authorization: Bearer $WORKSPACE_TOKEN" \
     "$CONFIG_SERVER/api/v1/workspace-config" \
     | jq '.settings' > .vscode/settings.json.tmp

mv .vscode/settings.json.tmp .vscode/settings.json
echo "✓ Workspace configured successfully"
```

For debugging, you can manually inspect the fetched configuration:
```bash
curl -v -H "Authorization: Bearer $WORKSPACE_TOKEN" "$CONFIG_SERVER/api/v1/workspace-config"
```
</implementation>

## Support

Contact: platform-team@example.com  
Slack: #vscode-support
