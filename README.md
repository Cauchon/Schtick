# Schtick

**Give a character a voice, and let it run.**

Write a personality in plain English. Schtick turns it into a bot that posts
AI-generated, in-character quotes to Bluesky (and optionally X/Twitter) on a
schedule — on its own, in public, indefinitely.

A chatbot waits for you, and whatever it says disappears into a private thread.
A Schtick character is the opposite: it performs *without* you, out in the open,
on a timer, and it doesn't repeat itself (there's a dedup cache). You write who
the character is; Schtick handles the showing up.

Free and open source. Your characters, your accounts, your keys.

## Meet the cast

Two characters run on Schtick today. They're the proof it works.

Both character files select OpenAI, using the provider's `gpt-6-luna` default
with low reasoning effort. New characters still default to Gemini unless
another provider is selected. Kramer and Larry David run with X cross-posting off.

**Larry David** — neurotic, blunt, morally certain about things that don't matter.

> If your group chat has a name, it has become a government, and I did not vote for this.

> One sample. Two at the most. You're not conducting a taste orientation, you're getting a scoop of mint chip.

**Kramer** — manic schemes, hipster-doofus energy, explaining it all to Jerry.

> I'm implementing a reverse-peephole. I want to see what's going on in my own apartment when I'm not there!

> The bus is the only way to fly! You get to see the people, Jerry. The real people!

## Write a character in 10 minutes

You'll need three things (AI usage may require payment, depending on the provider):

- An **AI API key** — Gemini from [aistudio.google.com](https://aistudio.google.com) (free tier works), Claude from [console.anthropic.com](https://console.anthropic.com), DeepSeek from [platform.deepseek.com](https://platform.deepseek.com), or OpenAI from [platform.openai.com](https://platform.openai.com).
- A **Bluesky account** plus an **app password** — make one at bsky.app → Settings → App Passwords.
- A **machine that stays on** to run the bot (your laptop while you test; a Docker host or Raspberry Pi to keep it live — see [Keep it running](#keep-it-running)).

Then:

```bash
git clone https://github.com/Cauchon/Schtick.git
cd Schtick
pip install -r requirements.txt
python -m schtick new
```

Needs Python 3.11 or newer. `requirements.txt` is the pinned list the Docker
image installs; run the commands below from the checkout and they'll find the
engine. Prefer an installed package (and a plain `schtick` command you can run
from anywhere)? Use `pip install -e .` instead — same dependencies, resolved
from the ranges in `pyproject.toml`. Keep it editable: the engine locates your
`characters/` directory next to the package.

The `new` wizard asks for the character's name, which AI should write its quotes
(Gemini, Claude, DeepSeek or OpenAI), then your Bluesky handle, app password, and that AI's API key
(credentials are hidden as you type; leave any blank to drop in a placeholder you
can fill in later). It writes two files: your character at `characters/<slug>.md`
and its credentials at `.env.<slug>`. It also asks whether to enable X/Twitter
cross-posting, defaulting to **No**. Opting in collects X credentials with hidden
input; X API usage requires paid credits separately from your AI provider.

Now bring the character to life:

```bash
# 1. Edit characters/<slug>.md — write the voice (this is the fun part)
# 2. Check the setup — no API calls, no posting:
python -m schtick doctor <slug>
# 3. Hear it before going live:
python -m schtick preview <slug>        # generate one quote, no posting
python -m schtick preview <slug> -n 5   # hear five
# 4. Go live — it posts immediately, then on a schedule:
python -m schtick run <slug>
```

`doctor` catches unfilled template text, malformed settings, missing or
placeholder credentials, unusable fallbacks, and an unwritable data directory.
It is offline by default. Add `--live` to generate one sample and test the
Bluesky login without publishing anything; that mode uses generation quota.

Each `preview` quote is one live API call, so it costs quota (or money) against
your key — a handful at a time is plenty.

## The character file

A character is a markdown file: a short frontmatter header, then the voice
itself written as plain prose. Here's a complete (invented) one:

```markdown
---
name: Aunt Carol
char_target: 240
post_interval_minutes: 214
fallbacks:
  - "I'm not saying it's the phone. I'm just saying it started with the phone."
  - "Everyone's gluten-free now. Nobody was gluten-free at my wedding."
---
You are Aunt Carol, a retired schoolteacher who has an opinion about everyone's
choices and delivers it as concern. You mean well. You are also always right.

Write ONE short line in her voice — a warm-sounding observation with a blade in it.

Her signature moves (use at least one):
- Open with agreement, then undercut it.
- Cite a relative as evidence ("Your cousin tried that").
- Frame a judgment as a health tip.

Topics she riffs on: thermostats, other people's diets, texting at dinner,
airline seats, everyone's houseplants, the youths, screen time, decaf.

Rules:
- Under 240 characters.
- Land on a punchline; don't just state an opinion.
- Output the quote text ONLY: no wrapping quotes, no hashtags, no emoji.
```

You don't need to handle recent-quote avoidance yourself — the engine
automatically tells the model what the character said recently so it doesn't
repeat.

Frontmatter fields:

| Field                   | Required | Default | What it does |
|-------------------------|----------|---------|--------------|
| `name`                  | yes      | —       | Display name, e.g. `Aunt Carol`. |
| `char_target`           | no       | `240`   | Soft length target; `preview` flags quotes that run over. |
| `post_interval_minutes` | no       | `214`   | How often it posts (214 min ≈ every 3h 34m). |
| `provider`              | no       | `gemini`| Which AI writes the quotes: `gemini`, `anthropic`, `deepseek` or `openai`. |
| `model`                 | no       | —       | Override the provider's default model, e.g. `claude-opus-5`. |
| `generation`            | no       | —       | Extra kwargs for the provider's API call. Omit for defaults. |
| `fallbacks`             | no       | —       | Hand-written lines used if generation fails. |

Everything below the closing `---` is the voice. The sharper the character, the
sharper the quotes.

### Choosing the AI

Each character picks its own AI service, so one checkout can run a Gemini
character and a Claude character side by side.

| `provider`  | Default model       | API key env var     | Get a key |
|-------------|---------------------|---------------------|-----------|
| `gemini`    | `gemini-helium`    | `GEMINI_API_KEY`    | [aistudio.google.com](https://aistudio.google.com) |
| `anthropic` | `claude-haiku-5-5` | `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com) |
| `deepseek`  | `deepseek-flash`   | `DEEPSEEK_API_KEY`  | [platform.deepseek.com](https://platform.deepseek.com) |
| `openai`    | `gpt-6-luna`      | `OPENAI_API_KEY`    | [platform.openai.com](https://platform.openai.com) |

Defaults for one short character post every few hours:

- **Gemini:** use the stable [Gemini Helium](https://aistudio.google.com/docs/models/gemini-helium)
  model, available on the free API tier subject to quota. Its paid rates exceed
  the [weekly review](docs/model-review.md) limits for automatic upgrades.
  Set `model: gemini-3.8-flash` to keep the previous model for a character.
- **Claude:** start with the current small model,
  [Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview).
  Sonnet 5.5 remains available as a per-character override if its humor and
  voice justify the extra cost. This sizing choice has not been voice-tested.
- **DeepSeek:** use the current documented
  [`deepseek-flash` API name](https://api-docs.deepseek.com/), served by
  V4.1 Flash 1017 at review time. The provider disables thinking by default;
  the service otherwise defaults to high-effort thinking, unnecessary for
  this workload. This service name can move to newer releases.
- **OpenAI:** use [GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna)
  through the Responses API with low reasoning effort. The installed `openai`
  SDK serves both OpenAI and DeepSeek, using separate clients and credentials.

These are documentation-based choices verified with offline tests, not live
availability or humor evaluations. Changing defaults takes effect when a bot
using them is restarted with the updated code/image.

To use OpenAI, add `provider: openai` to a character's frontmatter and set
`OPENAI_API_KEY` in its `.env.<slug>` (or `.env` when no persona-specific file
exists). The files are alternatives, not merged; a key in `.env` is not loaded
when `.env.<slug>` exists. You can also provide the key through the process
environment. `python -m schtick new` offers OpenAI and scaffolds the matching
credential file.

OpenAI's `generation` block accepts native
[Responses API options](https://developers.openai.com/api/docs/guides/text),
for example `reasoning: {effort: none}` or `text: {verbosity: low}`.
Defaults are `reasoning: {effort: low}` and `store: false`; character settings
can override either. Use `max_output_tokens`, not Chat Completions'
`max_tokens`, if setting an output budget. Incomplete responses, refusals and
empty output are rejected so the existing fallback path handles them.

To run a character on Claude, add two lines to its frontmatter and put the key in
its `.env.<slug>`:

```yaml
provider: anthropic
model: claude-sonnet-5-5    # optional — omit for claude-haiku-5-5
```

`generation` is passed straight through to that provider's API call, so its keys
are provider-specific: `thinking_level: low` for Gemini 3, `max_tokens: 2048` or
`output_config: {effort: low}` for Anthropic, and the OpenAI-shaped names
(`temperature`, `max_tokens`, `top_p`) for DeepSeek, or Responses API options
for OpenAI. Current Claude models
**reject** `temperature`, `top_p`, and `top_k`, and Gemini 3.x models deprecate
them — steer the voice in the prompt instead. If you switch a character's
provider, check its `generation` block still applies.

To opt a DeepSeek character into thinking, use
`generation: {extra_body: {thinking: {type: enabled}}, reasoning_effort: low}`.
See DeepSeek's [thinking-mode parameter rules](https://api-docs.deepseek.com/guides/thinking_mode/):
some sampling options are ignored depending on the model and thinking mode.

One DeepSeek note: it honors the "under N characters" rule most of the time
but occasionally runs long. The engine rejects anything over Bluesky's
300-character limit and regenerates, so you don't need to cap `max_tokens` —
and a small cap is worse than the overrun, because it truncates mid-sentence
into a short, broken line that passes the length check.

## Keeping models current

The [weekly model review](docs/model-review.md) uses GPT-6 through the Responses
API to research stable, economical model updates and open draft PRs with
official sources and unpublished OpenAI comparisons. It runs on Mondays,
skips duplicate work while a proposal awaits review, and never merges or
deploys changes. API usage uses the existing organization’s eligible credits
and billing. See the guide for request limits, setup and manual runs.

## Running your cast

One checkout can run several characters side by side. The wizard already gave
each one its own `.env.<slug>` file (e.g. `.env.aunt_carol`), and each `run`
loads the matching file automatically — so different characters can post from
different Bluesky accounts.

```bash
python -m schtick list              # every character you've written
python -m schtick run aunt_carol    # go live with one
python -m schtick status            # is everyone alive? when did they last post?
python -m schtick health            # exit 0 if everyone is current, else 1
```

`status` answers "is it still going?" without a dashboard. For each character it
reports the last post (how long ago, and the text), when the next one is due —
flagged **OVERDUE** if that moment has passed, which is the sign a bot has
stopped — plus the tail of its log. It only reads the files a running bot
writes, so it never posts or spends API quota. Pass a slug to narrow it to one
character, `--log-lines N` for a longer tail, and `--data-dir DIR` (or
`SCHTICK_DATA_DIR`) to say where the state lives — on a Docker host that's the
checkout's `data/` tree, so run `SCHTICK_DATA_DIR=./data python -m schtick status`
(or `--data-dir data`) from the checkout.

For scripts and monitors, `status --json` emits the same report as structured
JSON while retaining `status`'s report-only behavior: an overdue bot is reported
but does not make the command fail. Use `health` when the exit code matters:

```bash
python -m schtick status --data-dir data --json
python -m schtick health --data-dir data
python -m schtick health aunt_carol --data-dir data --quiet
```

`health` exits 1 for missing, unreadable, or sufficiently overdue state. Its
default 10-minute grace period avoids false alarms while a scheduled generation
is retrying; change it with `--grace-minutes N`. It also supports `--json`.

### Optional X/Twitter cross-posting

**X is off by default.** Schtick posts to Bluesky unless you explicitly set
`X_ENABLED=true` in the character's `.env.<slug>` (or `.env` when there is no
persona-specific file). Saved `TWITTER_*` credentials alone do not enable X.
This also applies to existing installations upgrading from credential-based
automatic cross-posting: explicitly opt in to keep posting to X.

To enable X, set `X_ENABLED=true`, add all five `TWITTER_*` credentials from
[`env.example`](env.example), and fund the applicable developer account's
[X API credits](https://console.x.com/). X's API is paid; see the
[current pricing](https://docs.x.com/x-api/getting-started/pricing).
`doctor` reports whether X is disabled or enabled and checks required credentials
offline; it does not verify X login, permissions or credit balance.

Set `X_ENABLED=false` to turn X off without removing credentials. Restart the
process after changing settings; with Compose, recreate the affected bot
container so it receives the new environment. Bluesky remains the baseline:
an X failure does not fail a successful Bluesky slot, and missed X posts are
not queued for replay. Quotes longer than 280 characters skip X without truncation.

## Keep it running

`run` holds the terminal open, which is fine for testing. To keep a character
live across reboots, run it as a container on your own machine.

### Docker

The wizard prints a ready-to-paste Compose service block when it finishes. Add
it to [`docker-compose.yml`](docker-compose.yml) (the two live characters are
already there as `schtick-larry-david` and `schtick-kramer`), then:

```bash
mkdir -p data/aunt_carol
sudo chown -R 1000:1000 data      # the container runs as uid 1000
docker compose up -d --build
```

Each service bind-mounts `data/<slug>` so the dedup cache and log survive
restarts. The generated service block includes a Docker health check backed by
the same read-only `health` command. All services share one image,
`schtick:latest`. (Renaming services
from an older setup? Add `--remove-orphans` to that command to clean up the old
containers.)

Full Raspberry Pi walkthrough, including fitting this into an existing Compose
stack: **[RASPBERRY_PI.md](RASPBERRY_PI.md)**.

## How it works

- The engine (`schtick/`) reads your character file — the frontmatter and the voice.
- For each post, the character's AI — Gemini or Claude — writes a fresh line in that voice.
- A dedup cache remembers the last 100 posts and retries so the character doesn't repeat itself.
- If the AI is overloaded or rate-limited, it waits and tries again — up to five attempts over about three minutes — before giving up on the slot.
- If generation fails anyway, it posts a `fallback` it hasn't used yet — and once they're all used, it skips that slot rather than repeat itself.
- It posts on startup unless it already posted within the last `post_interval_minutes` (so a restart doesn't cost you an extra post), then every `post_interval_minutes` — forever.
- The engine is generic: `schtick/` contains zero character-specific code. Everything about a character lives in its markdown file.

## Contributing

Open source, PRs welcome. Write a new character, sharpen an example, or improve
the engine — issues and pull requests are all fair game.

### Development

```bash
pip install -r requirements.txt   # the pinned runtime deps
pip install -e ".[dev]"           # the engine (editable) plus pytest
python -m pytest                  # the offline test suite
```

The suite is hermetic — no network, no API keys, no posting — so it's safe to
run as often as you like. CI runs it on Python 3.11 and 3.12.

## License

[MIT](LICENSE). Use it, fork it, cast whoever you want.

The bundled characters are unofficial parody. Schtick isn't affiliated with
or endorsed by the people or shows they're based on.

---

*"You know what I like about this bot? It's like having me in your pocket, but without the social anxiety."* — Larry David

*"It's not a bot, Jerry, it's an extension of myself! It's out there posting at 3 AM, giddy, giving the people what they need!"* — Kramer
