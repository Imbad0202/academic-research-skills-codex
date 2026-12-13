# Model currency check — 2026-12-13

This check updates configuration and current recommendations. It is not a
system-card audit, live provider test, or transfer of earlier ARS measurements.

| Surface | Current target | Evidence |
| --- | --- | --- |
| Codex project config and planner | `gpt-6.3-astra` | Local Codex 0.177.4 catalog, fetched 2026-12-13T04:35:29.480747Z; [OpenAI model documentation](https://developers.openai.com/api/docs/models/gpt-6.3-astra) |
| Explicit OpenAI cross-model verification | `gpt-6.3-astra` | [ARS v3.24.6](https://github.com/Imbad0202/academic-research-skills/releases/tag/v3.24.6): provisional; upstream entry-gate smoke on the ChatGPT-subscription citation transport only; no API smoke or promotion bakeoff |
| Explicit Google cross-model verification | `gemini-4-neon` | [Google model documentation](https://aistudio.google.com/docs/models/gemini-4-neon) and the upstream v3.24.6 catalog; provisional, no smoke or bakeoff |
| Explicit optional E4 Claude configuration | `claude-opus-5-5` | [Anthropic model IDs](https://platform.claude.com/docs/en/models/overview); earlier Opus 5 results remain historical |
| Explicit optional Fable configuration | `claude-fable-5-2` | [Anthropic model IDs](https://platform.claude.com/docs/en/models/overview); no ARS measurement or new system-card audit |

The Codex catalog lists `low`, `medium`, `high`, `xhigh`, `max`, `ultra` and
`persistent` for GPT-6.3 Astra. This adapter keeps its existing fixed-effort
choices and explicit `ultra` support. It does not configure persistent mode.
The project default remains `xhigh`; routine plans use `medium`. These choices
are repository policy, not measured optimal settings. The Responses API's
fixed efforts are `low` through `max`; Codex-only settings do not establish API
support. The contained citation transport continues rejecting `ultra`.

The upstream guard refuses `gemini-4-argon` before sending a request and reports
single-model fallback. Historical Argon results, older validated model labels,
negative retired-model tests, caller-observation fixtures and frozen cohorts
keep their original identities. The earlier `gpt-6-astra` panel-claim result
does not establish accuracy for GPT-6.3 Astra, nor do Argon scores establish
accuracy for Neon. Explicit provider/content/cost consent still applies.

No model was invoked for this check. Installing this package cannot change an
active session. The September audit and its source hashes remain unchanged.
