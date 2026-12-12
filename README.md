# Voices: AI output styles powered by Vale

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.svg">
  <img alt="A hedged draft with seventeen flagged spans on the left, the clean rewrite on the right." src=".github/assets/hero-light.svg" width="1000">
</picture>

<p align="center">
  Writing voices from the <a href="https://github.com/smixs/awesome-claude-output-styles#the-styles">output-style catalog</a>, written as <a href="https://vale.sh">Vale</a> rules instead of prompts. Checked on every draft rather than remembered, and free until something breaks one.
</p>

<div align="center">
<table>
<thead>
<tr>
<th><a href="https://vale.sh/blog/voices">Demo</a></th>
<th><a href="Voices/styles/Voices/Brief.md">Briefs</a></th>
<th><a href="https://github.com/vale-cli/agent-tools">Agent tools</a></th>
<th><a href="https://vale.sh/docs/install">Install Vale</a></th>
</tr>
</thead>
</table>
</div>

## :package: Install

> Voices requires Vale v3.23.0 or later, and builds on [Std](https://github.com/vale-cli/Std),
> the standard library its length rules extend. Sync pulls Std in
> automatically; it stays present without being enabled.

```ini
Packages = Voices

[*.md]
BasedOnStyles = Voices, Direct
```

```console
$ vale sync
```

`Voices` is in the [package library](https://vale.sh/explorer), so the name
is enough. To pin a version, give its release URL instead:
`https://github.com/jdkato/voices/releases/download/<version>/Voices.zip`.

`Voices` is the shared core and is always on. Add one voice beside it.

| Voice | From | Adds |
| ----- | ---- | ---- |
| [`Voices`](Voices/styles/Voices) | [`no-ai-slop`](https://github.com/smixs/awesome-claude-output-styles/blob/main/output-styles/no-ai-slop.md) | Inflated words, binary contrasts, throat-clearing, puffery, weasel attribution, colon reveals, recap endings, weak verbs |
| [`Direct`](Voices/styles/Direct) | [`no-slop`](https://github.com/smixs/awesome-claude-output-styles/blob/main/output-styles/no-slop.md) | No hedging, no preamble, sentences under 25 words, paragraphs above 50 on reading ease |
| [`GenZ`](Voices/styles/GenZ) | [`gen-z`](https://github.com/smixs/awesome-claude-output-styles/blob/main/output-styles/gen-z.md), [`street`](https://github.com/smixs/awesome-claude-output-styles/blob/main/output-styles/street.md) | One slang term a sentence, two a paragraph, at least one |
| [`Coach`](Voices/styles/Coach) | [`coach`](https://github.com/smixs/awesome-claude-output-styles/blob/main/output-styles/coach.md) | One note (100 words), one image, one "Next:" action |
| [`Simple`](Voices/styles/Simple) | [`thing-explainer`](https://github.com/smixs/awesome-claude-output-styles/blob/main/output-styles/thing-explainer.md) | Only the 850 words of Basic English, paragraphs above 80 on reading ease |
| [`Human`](Voices/styles/Human) | the published counts of words that rose with machine-written prose | No tics, no "Great question" openers, no "hope this helps" closers, one dash a paragraph |
| [`Claude`](Voices/styles/Claude) | Anthropic's published [system prompt](https://platform.claude.com/docs/en/release-notes/system-prompts) | No "genuinely", no emoji, no bullets in a refusal, two headers, three bold spans, fifteen sentences, no "Done." alone |

The catalog holds dozens of styles. These are the ones a linter can hold
as rules. Each one checks a different thing, such as the words, the tone,
the shape, or the word list, so they stack instead of overlapping.

`Coach` needs `Voices.ColonReveal = NO` in your config. Its `Next:` label
is a colon reveal, which the shared core forbids.

`Claude` is the demo for the argument: the formatting section of a production
system prompt is already a linter. Each rule quotes the sentence it enforces.
The sentences come from the claude.ai prompts Anthropic publishes, for Claude
Fable 5.1 and Claude Opus 4.8. The voice is derived from those prompts and is
not Anthropic's. It holds a reply to the prompt's defaults. Where the prompt
says "unless the person asks", the config is where you say they did:
`Claude.Emoji = NO`.

See [vale.sh/blog/voices](https://vale.sh/blog/voices) for one draft run through each voice.

## :control_knobs: Tune a voice

A voice is a named setting of dials, and the dials are addressable. Levels
and toggles from your config, as always; scalars with the bracket key:

```ini
[*.md]
BasedOnStyles = Voices, Direct
Direct.Length[max] = 30
Voices.ColonReveal = NO
```

To change what a rule matches, extend it in a style of your own -- your name
on the alert, the machinery inherited:

```yaml
# styles/House/Hedging.yml
extends: Direct.Hedging
message: "We don't hedge."
level: error
tokens+:
  - perhaps the best answer is
```

```ini
[*.md]
BasedOnStyles = Voices, Direct
House.Hedging = YES
Direct.Hedging = NO
```

The pair of lines says exactly what happens: your rule in, its parent out. The
disable matters -- the child matches everything its parent does, and with both
enabled every hedge would be reported twice. Leave both on only when that's
the intent: a broad parent at `suggestion` under a narrowed child at `error`
is a legitimate shape.

## :writing_hand: Build your own

The voices here describe how someone else wants writing to sound. To hold
an agent's drafts to how you already write, measure your writing instead:

- The [Voice Builder](https://vale.sh/tools/voice-builder) runs in the
  browser. It reads three or more pieces you wrote and downloads a style.
  Your writing stays in your browser.
- The `voice` skill in the
  [agent tools](https://github.com/vale-cli/agent-tools) plugin builds the
  same style with an agent, from a folder of your writing. Ask Claude to
  "match my voice."

Both measure reading ease, sentence length, paragraph length, and how often
you use long words. Each measure becomes a rule that reports a draft outside
the range your pieces fall in. Give either one some writing on the same
subject that isn't yours, such as an AI draft. It then finds your habits too.
A habit your writing never has becomes a ban. If your writing always uses one
of a pair, such as contractions or full forms, the other one is banned.

The Voice Builder also keeps the habits found in most of your pieces, such
as contractions or em dashes. The style asks a draft for your usual rate of
each one. Its message quotes a sentence of yours with the habit in it, so an
agent sees how you use it as well as how often.

The style isn't for checking your own writing. It guides an agent. Vale runs
on each draft the agent writes, and the agent revises until nothing is
reported. Your style holds the draft to how you write, and `Voices` holds it
to rules that apply to anyone's writing. Copy the style into your
`StylesPath` and list the two together:

```ini
[*.md]
BasedOnStyles = Voices, House
```

[One draft run through each voice](https://vale.sh/blog/voices) shows that
loop from the first alert to a clean run.

If a rule from here reports a phrase your own writing uses, switch that rule
off for those files. The phrase is part of your voice.

## :robot: Use it with an agent

Install the [Vale agent tools](https://github.com/vale-cli/agent-tools) plugin:

```
/plugin marketplace add vale-cli/agent-tools
/plugin install vale@agent-tools
```

Every prose file Claude writes is linted, and the alerts go back into the same turn. Rules with one right answer carry the replacement, so those are applied without a decision.

> [!TIP]
> The hook relays **errors** only. `Simple` is advisory by design. Widen the hook's level in `/plugin`, or raise a rule with `Simple.Vocabulary = error`.

To prime the model as well as check it, each style carries a brief, `Brief.md` beside its rules. The brief says how the voice should sound and names every word its rules ban. The briefs ship in the archive, so after `vale sync` they sit on your `StylesPath` at `styles/<Voice>/Brief.md`. Paste the core and the voice you picked into the file your agent reads:

```console
$ cat styles/Voices/Brief.md styles/Direct/Brief.md >> CLAUDE.md
```

Outside Claude Code, Vale reads stdin and sets an exit code:

```console
$ vale --ext=.md --output=JSON < draft.md
```

## :heart: Credit

The core's word lists and patterns come from [no-ai-slop](https://github.com/petergyang/no-ai-slop) by Peter Yang, MIT. The voices follow [awesome-claude-output-styles](https://github.com/smixs/awesome-claude-output-styles) by Serge Shima, also MIT. `Simple` uses Basic English, C. K. Ogden's 850-word vocabulary from 1930.

[`NOTICE`](NOTICE) has the full attribution, and ships inside the archive.

## :test_tube: Tests

```console
$ ./test.sh
```

One draft against every voice, compared to a golden file; then each rewrite, required to produce nothing. A Vale rule that matches nothing fails silently, so the paired fixture is what tells "no violations" from "no rule". `test.sh` expects a [Std](https://github.com/vale-cli/Std) checkout beside this repository, or `STD` pointing at one.

## License

MIT.
