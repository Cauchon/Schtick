# Model review — 2026-12-15

Review date: 2026-12-15 UTC. No default changes recommended: the documented current defaults already match suitable stable models in their requested small-model families. Google’s official documentation retrieved confirms Gemini 3.8 Flash is stable, but the official pricing page could not be retrieved, so its price is unknown and requires attention under the stated price-verification rule. No writing-voice or reliability testing is claimed.

This is a proposal. Human approval and a separate deployment are required.
No bot was started and no sample was published.

## openai: keep

`gpt-6-luna` → `gpt-6-luna`

The official model catalog describes GPT-6 Luna as a cost-efficient model for focused, high-volume tasks, and documents the exact model ID, Responses API endpoint, and standard token prices. No suitable newer small-model candidate with a concrete benefit was established, so keep the existing default.

Compatibility: The exact model supports Responses. The documented Responses API and reasoning-effort options support the stated integration settings; no model change or provider-code change is indicated.

Lifecycle: The official deprecations page was retrieved, but no retirement notice for gpt-6-luna was established in the retrieved results. No shutdown date is documented here.

Candidate price per million tokens: input $0.1; output $0.5.

- <https://developers.openai.com/api/docs/models/gpt-6-luna>
- <https://developers.openai.com/api/docs/pricing>
- <https://developers.openai.com/api/docs/deprecations>

## anthropic: keep

`claude-haiku-5-5` → `claude-haiku-5-5`

The official Haiku 5.5 overview identifies this exact model ID and documents standard short-prompt pricing of $0.10 input and $0.50 output per million tokens. It is the current suitable Haiku-family default; no concrete benefit justifying a change was established.

Compatibility: The official model overview documents adaptive thinking as on by default and advises omitting temperature, top_p, and top_k. Messages with max_tokens 4096 and default adaptive thinking are compatible with the documented model behavior.

Lifecycle: The official lifecycle page lists Claude Haiku 5.5 as active, with tentative retirement not sooner than October 15, 2026. That date is already past as of the review date, so verify current lifecycle status before relying on this default; documentation retrieved did not provide a later retirement date.

Candidate price per million tokens: input $0.1; output $0.5.

- <https://platform.claude.com/docs/en/models/haiku-5-5/overview>
- <https://platform.claude.com/docs/en/about-claude/pricing>
- <https://docs.anthropic.com/en/docs/about-claude/model-deprecations>

## gemini: attention

`gemini-3.8-flash` → `gemini-3.8-flash`

Evidence validation: some official citations were not retrieved, or no sources were supplied. No model change is proposed; verify this assessment manually. Google AI Studio’s official model page identifies gemini-3.8-flash as a stable model. However, an official pricing page for this model could not be retrieved in the allowed official documentation search, so its standard on-demand prices remain unverified. Under the review rules, unknown price requires attention rather than an unconditional keep or update.

Compatibility: The official model page lists the stable model ID and text input/output support. With no model change proposed, retain the existing Gemini request behavior, including omitting generation config when absent.

Lifecycle: The retrieved official model page marks the model stable and shows a September 2026 latest update. No retirement date was established in the retrieved official material.

Candidate price per million tokens: input $None; output $None.

- <https://aistudio.google.com/docs/models/gemini-3.8-flash>
- <https://ai.google.dev/gemini-api/docs/models>

## deepseek: keep

`deepseek-flash` → `deepseek-flash`

DeepSeek’s official documentation explicitly allows the stable service name deepseek-flash and lists its current model version as DeepSeek-V4.1-Flash-1017. The official changelog dated December 14, 2026 says the service now accesses the updated V4.1 Flash-1214 without changing the API name or pricing. Peak standard prices are $0.30 input and $1.32 output per million tokens, within the stated limits. Keep the existing service name; no rename is needed.

Compatibility: The official Chat Completions reference supports deepseek-flash and the thinking setting. The specified OpenAI Chat Completions integration with extra_body.thinking.type disabled matches the documented non-thinking mode.

Lifecycle: The pricing documentation says retired legacy names are served by the Flash service, while the December 14 changelog confirms the service name remains usable for the latest update. No retirement date for deepseek-flash was established.

Candidate price per million tokens: input $0.3; output $1.32.

- <https://api-docs.deepseek.com/quick_start/pricing/>
- <https://api-docs.deepseek.com/updates/>
- <https://api-docs.deepseek.com/api/create-chat-completion/>
- <https://api-docs.deepseek.com/guides/thinking_mode/>

## Unpublished OpenAI comparison

One sample per character/model is a smoke check, not a statistical evaluation. Judge voice and humor before merging. Other providers are documentation-only; they receive no paid generation calls from this workflow.

## Validation and usage

The workflow runs the offline test suite before opening this draft PR. It does not merge, deploy, or change secrets.

Research usage: `{"input_tokens": 56004, "input_tokens_details": {"cache_write_tokens": 5012, "cached_tokens": 0, "cache_write_tokens_details": {"ttl_12h_tokens": 0, "ttl_30m_tokens": 5012}}, "output_tokens": 2231, "output_tokens_details": {"reasoning_tokens": 859}, "total_tokens": 58235}`
