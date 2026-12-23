# Changelog

## 0.1.1 — 2026-12-23

- Pricing table refreshed against each provider's official pricing page:
  Claude Haiku 5.5 / Sonnet 5.6 / Opus 5.6 / Fable 5.2, GPT-6 Luna / 6.1 Terra /
  6.2 Sol / 6.3 Astra, Gemini 3.5 Flash-Lite / Hydrogen / Neon / Carbon,
  Grok 4.3 / 4.7. Removed Grok 4.1 Fast (no longer listed by xAI).

## 0.1.0 — 2026-08-27

Initial release.

- `beforeSubmitPrompt` hook: informational cost estimate on every prompt,
  optional hard-block above a `BLOCK_THRESHOLD_USD` variable with a
  resend-to-confirm recovery path.
- `hook-activity` skill: console / JSON / HTML report of every gate firing
  on this machine.
