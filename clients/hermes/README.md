# CourtFit for Hermes

Look up a tennis strength exercise in English, Portuguese or Spanish. Ask for a movement first. For example, try “Explícame la sentadilla goblet sin abrir el vídeo.” The assistant should use the current catalog and give instructions in Spanish. You can read the explanation without opening a player.

When checking a proposed session, CourtFit uses the time, experience, confirmed equipment and relevant prerequisites you provide. It requires confirmation of adult status and absence of current pain or restrictions before personalized session planning. Do not supply a medical history, calendar data or identifying information. This is general adult fitness education.

## What connects

This portable Agent Plugins package provides one skill. Its `mcp.json` declares a Streamable HTTP connection to `https://plugin.courtfit.app/mcp`. It offers three read-only operations through the remote server.

- `courtfit_search_exercises` finds catalog movements.
- `courtfit_show_exercise` returns localized teaching and a link to the original demonstration.
- `courtfit_show_session` checks supplied exercises against structured constraints and estimates time.

Calling the tools sends the supplied structured fields to the CourtFit host. A supported client or browser can request media from `plugin.courtfit.app` when you open a demonstration. Keep the original link. Do not attach copies or redistribute the media. The client handles the conversation according to its own settings.

The package includes no local executable, dependencies, shell commands, automatic updates, hooks, authentication or background service. It does not ask for API keys or read files, calendars, subscriptions or iPhone workouts. There is no checkout. The free plugin works independently of CourtFit Pro for iPhone. The host may have separate access requirements.

[Service privacy policy](https://plugin.courtfit.app/privacy) · [Source repository](https://github.com/davidmosiah/courtfit-plugin) · [Support](https://plugin.courtfit.app/support)
