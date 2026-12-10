# deadline-decoder — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| real API | Anthropic Messages API (api.anthropic.com/v1/messages) | optional AI reading of a pasted letter | the user's own Anthropic API key | index.html:54 says the pasted letter text is sent to Anthropic; the key is kept in sessionStorage (src/app.js:127) | live | the user's own Anthropic API key, typed into the page (index.html:57); no vault item | the deadline result, which never comes from the AI (index.html:54) |
| real API | Azure AI Speech TTS (Dragon HD voice) | demo narration for the video, built by scripts/build_video.py; not called by the app | unclear | JP's Dragon HD choice is noted in scripts/build_video.py:8; terms unclear | live (build script) | Azure Speech key read from ~/.config/speech-to-cli/config.json (scripts/build_video.py:7, :15) | unclear |
| feed | Google Fonts CSS (fonts.googleapis.com, fonts.gstatic.com) | page typography (Atkinson Hyperlegible, Fraunces) | none in repo | terms unclear | live (index.html:8-9) | none (public stylesheet) | yes, a public stylesheet link (index.html:9) |
| support | Google Calendar and Outlook add-event links | opens a prefilled event in the user's browser | the user's own calendar account | deep links only; no API call (src/app.js:56-57) | live | none | yes, a link (src/app.js:56-57) |

## Where this came from

- Anthropic Messages API: src/app.js:125, src/app.js:127 (sessionStorage), src/app.js:135 (fetch), src/app.js:138 (model); index.html:54, index.html:57; README.md:36
- Azure AI Speech TTS: scripts/build_video.py:7 (config path), scripts/build_video.py:8 (voice, JP note), scripts/build_video.py:15-20 (key, region, request); README.md:36
- Google Fonts: index.html:8-9; README.md:35
- Calendar and Outlook links: src/app.js:56-57

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
