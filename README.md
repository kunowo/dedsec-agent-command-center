# DEDSEC Agent Command Center Mini App

Telegram Mini App static frontend for the DedSecAgentMonitor bot.

## Deployment
Hosted on GitHub Pages from the `main` branch root:
https://kunowo.github.io/dedsec-agent-command-center/

## Telegram integration
The bot exposes the app through a persistent reply-keyboard Web App button. The app sends an action payload through `Telegram.WebApp.sendData`; Telegram closes the Mini App and sends a `web_app_data` service message to the bot. The bot validates the Telegram sender ID and updates its existing dashboard message.

The UI deliberately shows placeholders until a verified bot snapshot is loaded; it never invents agent counts. No bot token or private task data is stored in this public repository.
