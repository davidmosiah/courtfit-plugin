# CourtFit for Claude

CourtFit helps adults understand strength exercises for tennis and adapt a session when time, equipment or match timing changes. It teaches in English, Portuguese and Spanish.

## Start with one movement

Try “Explain a goblet squat and show me the video.” You can also ask “Como faço o agachamento goblet?” or “¿Cómo se hace la sentadilla goblet?” The teaching text works even when a player is unavailable. Video playback depends on the client.

For a session, share only the time, equipment and supports available, experience, tennis schedule and relevant exercise prerequisites. Confirm that you are an adult and can exercise comfortably without pain or restrictions. Do not share medical records. Stop if an exercise is painful. CourtFit provides general education and cannot diagnose injuries, prescribe rehabilitation or determine medical clearance.

## Connect

The plugin root is `clients/claude` in the [public CourtFit repository](https://github.com/davidmosiah/courtfit-plugin). A compatible host loads the tennis training skill and the remote HTTP server declared in `.mcp.json`. Review the remote connection and any permissions your client requests. No CourtFit login or API key is required. The host may require an account or plan.

| Tool | Result |
| --- | --- |
| `courtfit_search_exercises` | Matching exercises and requirements from the hosted catalog |
| `courtfit_show_exercise` | Localized teaching, reference dose and a link to an anatomical demonstration |
| `courtfit_show_session` | A session checked against the supplied constraints, or the reason it cannot be displayed |

## Network and privacy

The plugin sends structured exercise requests to [CourtFit](https://plugin.courtfit.app/mcp). Its 200 exercise references stay on the server. Opening or displaying a video can make an additional request to that host. The plugin has no local executable, hooks, background process or file access requirement. It cannot access iPhone workouts, Apple Health, calendars, purchases or private training history. It does not sync a plan.

The CourtFit service processes the submitted fields in memory without saving a workout history. Network providers may receive operational metadata. Claude handles conversations, tool calls and media according to its own controls and policies. See the [CourtFit service privacy policy](https://plugin.courtfit.app/privacy) and [terms](https://plugin.courtfit.app/terms). For help, use the [support page](https://plugin.courtfit.app/support) or [email support](mailto:support@courtfit.app). Do not send sensitive information to support.

## Source and rights

The [repository license](https://github.com/davidmosiah/courtfit-plugin/blob/main/LICENSE) covers the original code and documentation it identifies. The CourtFit name, icon, catalog, videos and illustrations are excluded. Original anatomical media may be displayed on demand through the service. No media library is bundled or licensed for redistribution or sublicensing.
