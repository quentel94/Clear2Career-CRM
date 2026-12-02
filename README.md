# Clear2Career CRM

The Clear2Career Command Center: one page that runs the sales side of Clear2Career.

## What it does
- **Today:** morning brief, one "next move" at a time, focus sprint timer, strategist
- **Pipeline and contacts:** deal stages, lifecycle stages, fit scores (1–10) with reasons
- **Emails:** templates, "Draft with Claude", send through Gmail, automatic stage and follow-up updates, reply checking
- **Campaigns:** targeted sequences for Cap2Map, Gap2Hired, Tired2Hired and Position2Hired
- **Sales Room:** pitch deck per program, present mode, demo video, talk track, share email, growth plan
- **Lead finder:** organizations found by the daily lead search, scored for fit
- **Social posts:** schedule posts, posting calendar, engagement tracking

## How it runs
`index.html` is a single self-contained page built to run as a Claude artifact. Its data, Gmail,
voice and AI features come from the Claude runtime (`claude.use("db")`, `"mcp"`, `"dictation"`,
`"tts"`, `"sample"`, `"assets"`). Opened anywhere else, the page loads but shows no records.

The live version is published as a private Claude artifact; this repository is the source of record.
