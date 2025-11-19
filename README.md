# Translate Template

A professional web3 project i18n translation template for OneKey wallet localization.

## Setup

1. Clone this repository
2. Copy the example configuration files:
   ```bash
   cp .mcp.json.example .mcp.json
   cp .gemini/settings.json.example .gemini/settings.json
   ```
3. Edit `.mcp.json` and `.gemini/settings.json` with your Lokalise API credentials
4. Never commit files containing API keys to version control

## Supported Languages

English (United States), Bengali, Chinese Simplified, Chinese Traditional, Chinese Traditional (Hong Kong), French (France), German, Hindi (India), Indonesian, Italian (Italy), Japanese (Japan), Korean (Korea), Portuguese, Portuguese (Brazil), Russian, Spanish, Thai (Thailand), Ukrainian (Ukraine), Vietnamese

## Translation Namespaces

global, onboarding, wallet, swap, earn, market, browser, settings, prime

## Security

**Important:** The following files contain sensitive information and are excluded from version control:

- `.mcp.json` - Contains Lokalise API key
- `.gemini/settings.json` - Contains Lokalise API key
- `.claude/settings.local.json` - Local Claude settings

Always use the `.example` files as templates and add your own credentials locally.
