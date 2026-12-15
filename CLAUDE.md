# CLAUDE.md

<!-- handoff:learnings:begin -->
## Session Learnings (auto-updated by handoff)

### Implicit Rules
- Stack: single self-contained index.html, vanilla JS ES5 style, no build, no new deps; Supabase JS via jsdelivr CDN
- Deploy: manual paste of #btlab block into EasyFunnels Custom HTML element; GitHub merge does NOT deploy
- Supabase tables tone_lab_presets (device_id-scoped, owner-only RLS) and tone_lab_feedback (insert-only); publishable key in CONFIG is intended public
- Never rename device id or control id after release — saved presets reference them
- Do not touch: auth setup, emails, keys, footer, licence, existing pedal data/presets

### Key Decisions
- Decision: no migration/kind column — Reason: device_id already separates amps (amp-* ids) from pedals; existing owner-only RLS update policy covers rename
- Decision: map Postgres 23505 on rename to friendly duplicate-name message — Reason: unique (user_id, device_id, name)
- Decision: generic amps use maker '' + fullName(d) helper; subtitle shows 'GENERIC ·' — Reason: avoid repeating name, no brands
- Decision: GUITAR_AMP/BASS_AMP layout helpers; bass SHAPE switch FLAT/CONTOUR/ULTRA LO in own group — Reason: 3-option switch clipped at 390px inside EQ group
- Decision: keep Darkglass AO900, listed after generic amps — Reason: do-not-touch existing data; user did not answer whether to drop it
- Decision: inline rename (pencil button, Enter/blur save, Esc cancel) in LocalStore + CloudStore — Reason: same flow for pedals and amps
- Decision: feedback select follows tab (pedal_request/amp_request) — Reason: amp requests from Amps tab
- Decision: branch claude/dazzling-babbage-w1odgv not sprint/2026-12-amps — Reason: session push restriction

<!-- handoff:learnings:end -->
