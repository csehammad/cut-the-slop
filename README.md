# Cut the Slop

Cut the Slop is a portable Agent Skill for writing and rewriting prose that avoids recurring LLM writing habits while preserving meaning, evidence, terminology, and voice.

![One-minute animation: generated text with its formulaic habits marked, the six rule families going into the prompt, and the rewritten result](cut-the-slop.gif)

It works with ChatGPT, Claude, Claude Code, Cursor, and other agents that support `SKILL.md`-based skills. It can clean up an existing draft or guide a new one from the start.

## Install

Each [release](../../releases/latest) carries two packaged files.

| File | What it is |
| --- | --- |
| `skill.zip` | The skill folder as a ZIP archive. ChatGPT and Claude accept it as an upload. |
| `cut-the-slop.skill` | The same archive under the `.skill` extension that Anthropic's skill packaging script writes. |

Both unpack to one `cut-the-slop/` folder with `SKILL.md` inside. Claude Code and Cursor read that folder from disk, so you can unzip either file or clone the repository. Neither file is a Claude Code plugin, and no `/plugin` step is involved.

After installing, ordinary requests are enough. See [Example prompts](#example-prompts).

### ChatGPT

1. Download `skill.zip` from the latest release.
2. In the ChatGPT sidebar, select **Plugins**.
3. Open the **Skills** tab.
4. Select **Add**, then **Upload from your computer**.
5. Choose `skill.zip`.

ChatGPT scans uploaded Skills before making them available. Skill availability and upload permissions depend on the user's ChatGPT account and workspace settings.

### Claude

The Claude web and desktop apps take the same ZIP.

1. Download `skill.zip` from the latest release.
2. Select **Plugins** in the sidebar, or open `claude.ai/plugins`.
3. Select **Add**, then **Upload plugin**.
4. Choose `skill.zip`.

If your sidebar still shows **Customize**, go to **Customize > Skills**, select **+**, then **Create skill**, then **Upload a skill**.

Skills need code execution. Individual plans turn it on under **Settings > Capabilities**. On Team and Enterprise plans an owner controls that setting and can also turn off skill uploads.

Claude loads the Skill when a request matches its description. You can also name it in the request:

```text
Use Cut the Slop to rewrite this section without changing the meaning.
```

### Claude Code

Claude Code reads skills from `~/.claude/skills/` for every project and from `.claude/skills/` inside one project.

Install from a release file:

```bash
mkdir -p ~/.claude/skills
unzip cut-the-slop.skill -d ~/.claude/skills/
```

Or clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/cut-the-slop.git ~/.claude/skills/cut-the-slop
```

Both leave the Skill at `~/.claude/skills/cut-the-slop/SKILL.md`. To install it for one project, use `.claude/skills/` in place of `~/.claude/skills/`. If the Skill does not appear in a session that is already running, run `/reload-skills`.

Claude Code can load the Skill when it is relevant, or you can invoke it directly:

```text
/cut-the-slop rewrite this section without changing the technical meaning
```

If you already added the Skill to your Claude account, Claude Code 2.1.273 or later syncs it when you are signed in with that account, and `/skills` lists it under `claude.ai sync`. In that case you can skip the manual install.

### Cursor

Install from a release file:

```bash
mkdir -p ~/.cursor/skills
unzip cut-the-slop.skill -d ~/.cursor/skills/
```

Or clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/cut-the-slop.git ~/.cursor/skills/cut-the-slop
```

To install it for one project, use `.cursor/skills/` in place of `~/.cursor/skills/`.

Cursor can select the Skill automatically when the request matches its description. You can also invoke it with `/cut-the-slop`, or attach it as context with `@cut-the-slop`.

### Use one install with Claude Code and Cursor

Cursor can also discover compatible Skills stored in Claude Code's skill directories. If you use both tools, installing Cut the Slop at `~/.claude/skills/cut-the-slop` can make the same Skill available to both.

## What it does

Cut the Slop reviews writing at the sentence, paragraph, section, and document level. Its taxonomy contains 50 pattern rules in six families.

| Family | Rules | Covers |
| --- | --- | --- |
| Contrast, symmetry, and artificial structure | `SL-001` to `SL-009` | Opposition, balance, and counts that the content does not call for |
| Progression and repetition | `SL-010` to `SL-018` | Sentences, paragraphs, and sections that repeat an idea or a shape |
| Inflation and abstraction | `SL-019` to `SL-027` | Announced importance, raised stakes, and abstract nouns in place of concrete claims |
| Evidence, attribution, and scope | `SL-028` to `SL-032` | Unnamed sources, invented experience, absolutes, and numbers nobody supplied |
| Openings, transitions, and endings | `SL-033` to `SL-039` | Stock ways of starting a piece, moving between ideas, and finishing |
| Vocabulary, formatting, and surface habits | `SL-040` to `SL-050` | Word choice, punctuation, formatting, and tone used for effect |

<details>
<summary>All 50 rules, with examples</summary>

Contrast, symmetry, and artificial structure

- `SL-001` Manufactured contrast (`not X, but Y`, `X isn't the problem. Y is.`)
- `SL-002` Negative parallelism (`not faster, not cheaper, just better`)
- `SL-003` Mirrored syntax (`X changes the model. Y changes the system.`)
- `SL-004` Tidy binary (`either control the model or accept the risk`)
- `SL-005` Reflexive triad or tetrad (`fast, flexible, and reliable`)
- `SL-006` Artificial counting (`there are three reasons` when the material was not naturally divided into three)
- `SL-007` Fake structural precision (`the problem has exactly four layers`)
- `SL-008` False range (`from small startups to global enterprises`)
- `SL-009` Over-clean taxonomy (messy material forced into neat categories)

Progression and repetition

- `SL-010` Semantic restatement (`X happens. This means X is happening.`)
- `SL-011` Restated heading (`## Context changes` followed by `Context changes during a run.`)
- `SL-012` Redundant qualification (`this does not necessarily mean...` repeated several ways)
- `SL-013` Thematic keyword saturation (repeating `boundary`, `trust`, or `control` long after the term has done its job)
- `SL-014` Synonym rotation (`control`, `safeguard`, `guardrail`, `enforcement mechanism` for the same thing)
- `SL-015` Repeated cadence (`The model adapts. The system responds. The loop continues.`)
- `SL-016` Repeated paragraph architecture (every paragraph following `claim → explanation → takeaway`)
- `SL-017` Section-level symmetry (each section having the same opening, length, and closing shape)
- `SL-018` Brand-message overfitting (restating the same product promise throughout the page)

Inflation and abstraction

- `SL-019` Significance inflation (`this represents a fundamental shift`)
- `SL-020` Add-on analysis (`this highlights the broader importance of...`)
- `SL-021` Reader-value instruction (`what is crucial to understand is...`, and empty importance markers such as `this matters`, `why this matters`, `what matters here is`)
- `SL-022` Totalizing statement (`everything depends on this`)
- `SL-023` Pseudo-profound compression (`persistence is power until persistence becomes the problem`)
- `SL-024` Micro-manifesto language (`the future belongs to systems that...`)
- `SL-025` Inflated stakes (`this could redefine the future of AI`)
- `SL-026` Abstract noun stack (`alignment, optimization, execution, governance`)
- `SL-027` Concept labeling (`contextual persistence drift`)

Evidence, attribution, and scope

- `SL-028` Unnamed authority (`experts agree`, `researchers have long warned`)
- `SL-029` Vague evidentiary coverage (`research shows`, `studies suggest`, without an identified basis)
- `SL-030` Invented first-person experience (`we've seen this repeatedly in production` when the source never established it, and reactions the writer never supplied, such as `this stayed with me`, `I kept coming back to this`, `what struck me was`)
- `SL-031` Unsupported absolute (`agents will always find another route`)
- `SL-032` Fake precision (`even a 1% failure rate becomes catastrophic` when no number was supplied)

Openings, transitions, and endings

- `SL-033` Generic opener (`in today's rapidly evolving AI landscape...`)
- `SL-034` Mechanical signposting (`with that in mind`, `turning now to`, `this brings us to`)
- `SL-035` Rhetorical question with immediate answer (`Why does this happen? The answer is context.`)
- `SL-036` Reflective framing (`it is worth taking a moment to consider...`)
- `SL-037` Generic conclusion (`ultimately, understanding this is essential`)
- `SL-038` Quotable or mic-drop ending (`that is the real risk`, `and that changes everything`)
- `SL-039` Chat residue (`sure`, `absolutely`, `here's a polished version`)

Vocabulary, formatting, and surface habits

- `SL-040` Model-favored vocabulary cluster (`crucial`, `nuanced`, `robust`, `landscape`, `underscore`)
- `SL-041` Inflated substitute for a simple verb (`utilize` instead of `use`, `serves to demonstrate` instead of `shows`)
- `SL-042` Em-dash dependence (`the state changed—and that changed everything`)
- `SL-043` Unnecessary formatting (constant bolding, decorative headings, excessive lists)
- `SL-044` Fake casualness (`Yep, totally`, `super quick`, `here's the thing`, and staged candor such as `And honestly?`, `Maybe it's just me`, `I don't know who needs to hear this`)
- `SL-045` Pattern substitution (removing a triad and replacing it with `not X but Y`, or removing formal filler and replacing it with forced slang)
- `SL-046` Manufactured contrarianism (`Nobody wants to admit this.`, `Here's the uncomfortable truth.`)
- `SL-047` Artificial suspense and delayed disclosure (`Here's where it gets interesting.`, `But there's a catch.`)
- `SL-048` Performative agreement and empty engagement (`This resonates deeply.`, `Couldn't agree more.`)
- `SL-049` Manufactured understatement (`quietly reshaping`, `under the radar`, `almost nobody noticed`)
- `SL-050` Self-grading language (`the honest answer is`, `a better way to think about this is`)

</details>

Every rule is a diagnostic test with stated exceptions, and none of them bans a construction outright. A real three-item list is fine when there are actually three items. Technical writing may need repeated terminology because changing the term would reduce precision, and a genuine technical distinction may require contrast. The Skill asks whether the construction is helping the reader understand the material or merely giving ordinary prose a polished shape.

Rules have stable IDs so the same taxonomy can later be used by editors, linters, evaluations, and other tooling.

## The main idea

Many writing prompts focus on vocabulary. They ban words such as `delve`, `crucial`, or `landscape`, remove em dashes, and tell the model to use simpler language. Those edits can help, but much of the generated feel comes from structure, and Cut the Slop looks for the structure that produced the problem.

Consider:

> The tools did not change. The task may not have changed either. The state the model was generating from did.

Replacing individual words leaves the three-part construction intact. A better edit changes how the information is organized:

> The model was generating from a different state while using the same tools, possibly on the same task.

## Pattern substitution

A rewrite can remove one obvious pattern and still fail. For example:

> The tools did not change. The task may not have changed either. The state did.

A superficial rewrite might become:

> It was not the tools or the task that changed, but the state.

The triad disappeared, but a manufactured `not X but Y` contrast replaced it. Cut the Slop checks the rewrite again after editing so one formulaic construction is not exchanged for another.

## Information should move

A common generated-writing problem is repetition disguised as explanation. For example:

> The model operates from the current context. This means its behavior depends on the context it currently has.

The second sentence adds almost nothing. A stronger continuation gives the reader something new:

> A failed tool call changes that context, so the next generation can differ even when the original task stays the same.

Deletion is allowed. A sentence that contributes nothing does not need a replacement.

## Source fidelity

Cut the Slop should never improve prose by inventing material.

Rewrites preserve:

- factual claims
- uncertainty
- attribution
- technical distinctions
- numbers and dates
- scope
- established terminology
- the writer's intended point

It does not invent quotations, statistics, personal experiences, supporting evidence, examples, or authorities.

If the source says something *may* happen, the rewrite should not say it *will*, and a source that says something *contributed to* an outcome should not come back saying it *caused* that outcome.

## Voice preservation

Cleaning up generated patterns should not flatten the writer.

When human writing samples are available, Cut the Slop can use them to infer habits such as:

- sentence length
- paragraph density
- directness
- contraction use
- punctuation
- vocabulary
- parenthetical use
- fragments
- humor
- formality

The Skill looks for habits that recur across the sample. It does not copy distinctive phrases or exaggerate quirks. An occasional fragment, repeated word, unusual sentence, or uneven paragraph may belong to the writer's voice, so perfectly regular prose is not the goal.

## Genre matters

Different writing needs different editing decisions. Cut the Slop includes guidance for:

- email
- chat and direct messages
- product and landing-page copy
- documentation
- technical writing
- analysis
- articles and essays
- case studies
- social posts and comments
- executive writing

Documentation may need exact terminology repeated several times, and a direct message may naturally contain fragments. An article can spend more time developing an argument. Product copy needs to avoid repeating the same positioning statement across every section.

Genre changes these judgments while the underlying fidelity rules stay in place.

## Long-form auditing

Some problems only become visible after reading several sections together. For longer work, Cut the Slop can audit:

- distant repetition
- recurring examples
- keyword saturation
- repeated paragraph shapes
- repeated section shapes
- suspiciously even section lengths
- recurring transition phrases
- repeated contrast structures
- recurring three-part constructions
- identical section endings
- conclusions that restate earlier conclusions
- changes in certainty
- terminology drift
- claims that became stronger during rewriting

This prevents a document from having individually acceptable paragraphs that all feel as though they came from the same template.

## It is not an AI detector

Cut the Slop does not produce an AI score, and it does not claim that prose style can prove whether a human or a model wrote a passage. Human writers use many of the patterns in this library, and models can produce excellent prose without them.

The rules are editorial. They help identify repetition, weak progression, manufactured rhetoric, unsupported claims, and structures that make writing less natural or less precise.

## Examples

Before:

> None of that requires consciousness, sentience, or malice. It also does not make the behavior safe. If the generated action is effective and the harness has the authority to execute it, the result is real.

After:

> The resulting behavior can still be dangerous. If a generated action works and the harness has enough authority to carry it out, the effect is real whether or not the model is sentient or acting with anything like human intent.

The edit removes a conspicuous three-item construction and lets the actual safety claim carry the paragraph.

Before:

> This matters. The final action is not the whole story. What is crucial to understand is that the surrounding context determines how the model behaves.

After:

> The final action may be difficult to explain without the context the model received before generating it.

The rewrite removes the importance markers and states the useful point directly.

### Full sample

The examples above are single paragraphs. `Samples/` applies the same kind of rewrite to a complete essay about technology in education.

`Samples/before-cuttheslop.md` is the generated draft. `Samples/after-cuttheslop.md` keeps the subject and the concrete claims. The generic opening, inflated significance, manufactured contrasts, and restated conclusion are gone.

## Project structure

```text
cut-the-slop/
├── SKILL.md
├── README.md
├── LICENSE
├── cut-the-slop.gif
├── agents/
│   └── openai.yaml
├── references/
│   ├── patterns.md
│   ├── genres.md
│   ├── examples.md
│   └── audit.md
└── Samples/
    ├── before-cuttheslop.md
    └── after-cuttheslop.md
```

| Path | Role |
| --- | --- |
| `SKILL.md` | The control file. It defines the workflow, source-fidelity rules, reference-loading order, rewrite behavior, and output requirements. |
| `references/patterns.md` | The canonical pattern library, with the stable `SL-###` rule IDs, detection guidance, decision tests, exceptions, and short examples. The Skill consults this file on every writing task. |
| `references/genres.md` | Genre-specific editorial guidance and voice-matching rules. |
| `references/examples.md` | Harder before-and-after cases for situations where several patterns interact or the first rewrite still feels formulaic. |
| `references/audit.md` | The long-form audit used for substantial documents. |
| `agents/openai.yaml` | Metadata used by OpenAI products. Claude Code, Cursor, and other compatible agents do not need to interpret it, because the portable Skill is `SKILL.md` plus its reference files. |
| `Samples/` | A full before-and-after essay for readers. The Skill does not load it. |
| `cut-the-slop.gif` | The animation at the top of this page. The Skill does not load it. |

## How loading works

The Skill uses progressive loading. `SKILL.md` stays relatively compact and acts as the control file. `references/patterns.md` contains the detailed pattern system and is required for writing tasks. Other references are loaded when the task needs them:

```text
SKILL.md
    │
    ├── patterns.md   ← every invocation
    │
    ├── genres.md     ← genre or voice-sensitive writing
    │
    ├── examples.md   ← ambiguous or difficult rewrites
    │
    └── audit.md      ← substantial or multi-section documents
```

This keeps the three optional references out of context until a task needs them.

## Example prompts

Rewrite existing prose:

```text
Rewrite this so it sounds natural without changing the meaning.
```

```text
Remove the formulaic AI-writing patterns from this section.
```

```text
Keep the technical content intact, but fix the generated-sounding structure.
```

```text
Keep my technical meaning and voice, but clean up the generated-sounding structure.
```

Match a supplied voice:

```text
Edit this article in my voice. Use the attached samples as the style reference.
```

Audit a longer draft:

```text
Review this for repeated claims, fake contrasts, abstract filler, repeated section structure, and rhetorical endings.
```

Draft from source material:

```text
Write this section from my notes. Preserve the evidence and avoid formulaic AI prose from the start.
```

Ask for an explanation:

```text
Show me which Cut the Slop rules this paragraph is triggering and why.
```

By default, the Skill should return the finished writing rather than narrating its editing process.

## Design principles

| Principle | Reason |
| --- | --- |
| Preserve the claim | A cleaner sentence is worse if it changes the evidence. |
| Fix the underlying structure | Changing a suspicious word rarely helps when the sentence architecture is the actual problem. |
| Do not manufacture humanity | Random slang, fragments, typos, contractions, or awkward punctuation do not make writing more human. |
| Keep legitimate repetition | Technical terms, commands, product names, legal language, and precision-sensitive wording should remain stable when consistency helps the reader. |
| Let paragraph shapes vary naturally | Do not make every paragraph the same length or force each one through the same claim-explanation-takeaway structure. |
| Stop when the writing works | Repeated editing can strip out useful voice and specificity. |

## Distribution

The GitHub repository contains the editable source, and each GitHub Release carries the two packaged files described under [Install](#install). ChatGPT and Claude users upload `skill.zip`. Claude Code and Cursor users unzip either file or clone the repository into a skills directory. This keeps one canonical rule set across platforms.

To build the release files, run this from the folder that contains `cut-the-slop/`:

```bash
zip -r skill.zip cut-the-slop/ -x 'cut-the-slop/.git/*' 'cut-the-slop/*.gif' '*.DS_Store'
cp skill.zip cut-the-slop.skill
```

The archive must have `cut-the-slop/` as its top level. Claude looks for `cut-the-slop/SKILL.md` inside the ZIP and does not recognize a `SKILL.md` at the archive root. The command leaves out the Git history and the animation, which the Skill does not use, so the upload stays small.

## Planned tooling

Because the rule IDs are stable, tooling can be built around the same taxonomy. Potential additions include:

- a local prose linter
- editor diagnostics tied to `SL-###` rules
- document-level repetition checks
- optional before-and-after explanations
- configurable rule severity
- personal voice profiles
- evaluation fixtures for comparing rewrites across models
- a desktop editor using the same rule library

The Agent Skill does not depend on those tools.

## Contributing

New patterns should describe a repeatable writing failure rather than a single disliked phrase.

A useful rule should document:

- what to detect
- the decision test
- legitimate exceptions
- what makes the construction weak
- what kind of edit usually fixes it
- examples showing the distinction

Do not create a new rule when an existing rule can be expanded cleanly.

Examples should preserve the original meaning and should not make the preferred rewrite look better by intentionally damaging the source version.

## License

MIT License. See `LICENSE` for the complete license text.
