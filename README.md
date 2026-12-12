# Awesome China AI for Overseas Developers

A curated, **engineering-first** index of China-origin model APIs, open-weight licenses, and overseas-reachable tools.

This README is a static snapshot companion to **[cnai.dev](https://cnai.dev/)**. Live prices, full license notes, tool cards, and alternatives briefs stay on the site—do not treat this file as a live price feed.

> **Honesty rules**
>
> - Prices below are **OpenRouter listed** USD per 1M tokens from `cnai.dev` snapshot **2026-12-12** (`src/data/history/2026-12-12.json`). They are **not** vendor invoices.
> - **No quality benchmarks, latency numbers, or win-rate scores** are claimed here—cnai.dev does not invent bake-offs.
> - License rows are an **engineering reference only, not legal advice**. Confirm the linked official LICENSE before shipping.

## Live trackers on cnai.dev

| Page | What you get |
| --- | --- |
| [Prices](https://cnai.dev/prices/) | OpenRouter whitelist, multipliers vs fixed GPT-6.1 Sol / Claude Opus 5.5 baselines, observed history (no interpolation), monthly cost estimate |
| [Licenses](https://cnai.dev/licenses/) | China open-weight commercial license & overseas hosting matrix |
| [Tools](https://cnai.dev/tools/) | Editor-verified directory (coding, agents, media, API infra, productivity) |
| [Alternatives](https://cnai.dev/alternatives/) | China vs Claude / OpenAI / Gemini / Runway / Cursor / Midjourney / ElevenLabs / Sora / Perplexity / HeyGen / GitHub Copilot / n8n / Notion AI briefs with sources |
| [Submit](https://cnai.dev/submit/) | Free editorial queue / Fast-Track review / labeled sponsorship (no “buy rankings” packages) |

## OpenRouter listed price snapshot (2026-12-12)

Source: OpenRouter `https://openrouter.ai/api/v1/models` via cnai.dev fetch · unit USD / 1M tokens · missing that day: `bytedance-seed/seed-2.0-code`.

Fixed baselines used by cnai.dev multipliers (not re-read as “live vendor MSRP”):

| Baseline id | Input | Output |
| --- | ---: | ---: |
| `openai/gpt-6.1-sol` | $2.00 | $10.00 |
| `anthropic/claude-opus-5.5` | $4.00 | $20.00 |

### China whitelist (listed)

| Model id | Input $/MTok | Output $/MTok |
| --- | ---: | ---: |
| `deepseek/deepseek-v4-pro` | 0.89 | 1.5069 |
| `deepseek/deepseek-v4.1-flash` | 0.14 | 0.42 |
| `deepseek/deepseek-v3.2` | 0.28 | 0.42 |
| `qwen/qwen3.8-max-0902` | 2.00 | 6.00 |
| `qwen/qwen3.8-flash` | 0.15 | 0.47 |
| `qwen/qwen3-coder` | 0.30 | 1.00 |
| `moonshotai/kimi-k3.1-pro` | 0.253 | 8.10 |
| `moonshotai/kimi-k3` | 1.50 | 7.50 |
| `moonshotai/kimi-k2.7-code` | 0.63 | 3.50 |
| `z-ai/glm-5.3` | 0.0697 | 1.40 |
| `z-ai/glm-5.3-flash` | 0.074 | 0.24 |
| `bytedance-seed/seed-2.0-lite` | 0.25 | 2.00 |

Full history + calculator: https://cnai.dev/prices/

## Open-weight commercial license cheat sheet (verified 2026-12-08 unless noted)

Source: `https://cnai.dev/licenses/` / `src/data/licenses.json`. **Not legal advice.**

| Family | Open weights | License type | Commercial posture (short) | Status |
| --- | --- | --- | --- | --- |
| DeepSeek | yes | MIT | Permissive MIT (retain notice) | verified |
| Qwen | yes | Apache-2.0 | Permissive Apache-2.0 | verified |
| GLM (Z.ai) | partial | MIT (GLM-4.5+); older custom | Prefer MIT cards for 4.5+; older glm-4 custom needs registration | verified |
| Kimi (Moonshot) | yes | Modified MIT | Conditional: >100M MAU or >$20M monthly revenue → prominent “Kimi K2” | verified |
| MiniMax | yes | Apache-2.0 (M1); Modified MIT (M2) | M2: >100M MAU or >$30M ARR → prominent “MiniMax M2” | verified |
| Hunyuan | yes | Tencent Hunyuan Community License | Territory excludes **EU / UK / KR**; >100M MAU may need separate Tencent license | verified |
| Xiaomi MiMo | yes | MIT | Permissive MIT (confirm card per checkpoint) | verified |
| ByteDance Seed / BytePlus | no | Proprietary API only | Hosted API only via BytePlus ModelArk (ToS, DPA; cross-region spillover routing may apply) | verified (2026-12-11) |

## Overseas-reachable tools (editor-verified seeds)

See the live cards (pros/cons, payment notes, residency) at https://cnai.dev/tools/ — **80 editor-verified seeds** across five categories (api-infra, coding-devtools, agents-mcp, media-gen, productivity-saas). T10 batch expands each category to ≥14 tools (Phase 1 target); see cnai.dev/tools/ cards for verification dates and sources. Draft-only until the next companion-repo sync after merge/deploy.

## Alternatives briefs

- [Claude API alternatives](https://cnai.dev/alternatives/claude-api-alternatives/)
- [OpenAI API alternatives](https://cnai.dev/alternatives/openai-api-alternatives/)
- [Gemini API alternatives](https://cnai.dev/alternatives/gemini-api-alternatives/)
- [Runway alternatives](https://cnai.dev/alternatives/runway-alternatives/)
- [Cursor alternatives](https://cnai.dev/alternatives/cursor-alternatives/)
- [Midjourney alternatives](https://cnai.dev/alternatives/midjourney-alternatives/)
- [ElevenLabs alternatives](https://cnai.dev/alternatives/elevenlabs-alternatives/)
- [Sora alternatives](https://cnai.dev/alternatives/sora-alternatives/)
- [Perplexity alternatives](https://cnai.dev/alternatives/perplexity-alternatives/)
- [HeyGen alternatives](https://cnai.dev/alternatives/heygen-alternatives/)
- [GitHub Copilot alternatives](https://cnai.dev/alternatives/github-copilot-alternatives/)
- [n8n alternatives](https://cnai.dev/alternatives/n8n-alternatives/)
- [Notion AI alternatives](https://cnai.dev/alternatives/notion-ai-alternatives/)

## Contributing

Prefer a PR against this awesome list **only** for link hygiene. Product inclusion on cnai.dev goes through https://cnai.dev/submit/ (editorial review). Do not open issues asking to fabricate benchmarks.

## License

README content © vanslay / cnai.dev contributors. Linked projects keep their own licenses.
