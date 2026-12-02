# Workflow and reference map

[Home](../README.md) · [Installation](installation.md) · [Example prompts](examples.md) · [Evidence](evidence.md)

[Creative choices](#guided-start-and-creative-choice) · [Reference map](#reference-map) · [Scope](#boundaries)

## The asset's job comes first

Choose the viewer, goal, promise, and available proof. The brief determines the output, from three finished headlines to a script with editing directions.

![Illustrated workflow showing a source clip, a hook selected from three options, and an edit with hook, proof, and payoff beats.](assets/workflow-banner.webp)

```mermaid
flowchart LR
  A["Viewer, goal, and material"] --> B["Hook and early proof"]
  B --> C["Script or edit"]
  C --> D["Payoff and next step"]
  D --> E["Review and test"]
```

## Guided start and creative choice

Send `$psychological-content-strategy start` in Codex chat or `Use psychological-content-strategy. Start.` in another agent. The skill reuses the project voice and assets, then asks up to three concise questions about what it still needs. If the format is open, it offers a short video, poster, or carousel and can recommend one.

Each creative direction pairs a visual treatment with a specific opening or headline and the material that can support it. Once a direction is chosen, the skill writes a timed video script, poster copy and layout, or a carousel plan. Rendered drafts use an available media tool when requested. [See the guided-start example](examples.md#start-with-guided-questions)

For video hook choices, the skill offers three distinct directions by default. Each includes the opening words, a feasible first frame, a reason it fits the brand and viewer, and the proof or payoff required.

If the user asks to choose hooks first, wait for that choice. If they ask for a complete script or delegate the choice, select and draft once the brief is sufficient. Keep copy-only, audit, and analytics tasks in their requested mode. Relevant brand notes can stay in the user's project when requested; no personal brand profile is stored in the global skill.

| Mode | Core output | Main decisions |
|---|---|---|
| Customer research/angles | Bounded findings, claim register, source-linked angles | Observations versus hypotheses, claim scope, different buying reasons, feasible proof |
| Video creation | Hook variants and continuous timed beat table | Promise, first-frame proof, progression, sound/text hierarchy, payoff |
| Poster or carousel | Finished copy with layout or panel directions | Visual hierarchy, read order, placement, proof or payoff |
| Short-form ad/product demo | Proof-aligned script and objective-linked test | Structure selection, feature/advantage/benefit, reveal order, presenter role, paid-funnel uncertainty |
| Educational planning/writing | Learning contract, gap map, causal outline or requested script | Foundation, Target, Structure, Draft, Refine; audience depth and observable transformation |
| Rewrite/audit | Ranked evidence table and complete corrected asset | Largest viewer problem, proof order, comprehension, CTA |
| Copy | Finished variants | Audience awareness, benefit, credible proof, natural voice |
| Campaign | Feasible asset matrix | Buying situations, brand cues, useful messages, recognition/acquisition roles |
| Analytics | Observations, explanations, experiments | Definitions, denominators, comparable cohorts, causal limits |
| Commercial learning | Stage diagnosis, supported economics, contextual learning record | Qualified demand, destination continuity, attribution versus incrementality, transferable limits |

## What “psychology-informed” means

The instructions translate practical models into observable creative choices:

- **Recognition:** make a real audience situation identifiable.
- **Curiosity:** pose an understandable question the asset actually answers.
- **Trust:** demonstrate a capability or qualify a claim.
- **Cognitive ease:** reduce clutter and make progress legible.
- **Memory:** repeat a relevant brand cue in useful buying situations.
- **Customer-centered narrative:** make the person's goal and obstacle drive the story.

These are planning tools and testable hypotheses. Exact scientific effects require their original evidence; psychological vocabulary does not establish brain control or guaranteed persuasion.

## Reference map

The agent starts with [SKILL.md](../skills/psychological-content-strategy/SKILL.md) and reads only the relevant guides. This keeps small tasks from absorbing the entire playbook.

### Brief, voice, and research

| Reference | Use it for |
|---|---|
| [Guided intake and hook choices](../skills/psychological-content-strategy/references/guided-intake.md) | Close the gaps in a brief and choose how to collaborate |
| [Project brand voice card](../skills/psychological-content-strategy/references/project-brand-voice.md) | Reuse approved language in one project and handle one-off directions |
| [Evidence to angles](../skills/psychological-content-strategy/references/evidence-to-angles.md) | Trace creative angles and eligible claims back to customer evidence |
| [Psychology and brand](../skills/psychological-content-strategy/references/psychology-brand.md) | Use buying cues, customer narrative, and distinctive brand assets |

### Hooks and copy

| Reference | Use it for |
|---|---|
| [Hook library](../skills/psychological-content-strategy/references/hook-library.md) | Choose by brand, available proof, and payoff. Includes 24 worked openings |
| [Storytelling hooks by goal](../skills/psychological-content-strategy/references/storytelling-hooks.md) | Explore ten story types with 20 examples for discovery through conversion |
| [Hook patterns and creative study](../skills/psychological-content-strategy/references/hook-patterns.md) | Adapt 24 starters for confessions, experiments, counterexamples, and lessons |
| [Short-form hooks](../skills/psychological-content-strategy/references/short-form-hooks.md) | Align picture, speech, text, and the first useful beat |
| [Hooks and copy](../skills/psychological-content-strategy/references/hooks-copy.md) | Write headlines, covers, body copy, and CTAs, including Japanese adaptations |
| [Content principles](../skills/psychological-content-strategy/references/content-principles.md) | Check clarity, relevance, line progression, and concrete evidence |
| [Psychology reframes](../skills/psychological-content-strategy/references/psychology-reframes.md) | Rewrite weak hooks and offers using four worked GIFs |

### Scripts and editing

| Reference | Use it for |
|---|---|
| [Footage-first openings](../skills/psychological-content-strategy/references/footage-first.md) | Identify a source moment, crop, exact opening, and next cut |
| [Video production](../skills/psychological-content-strategy/references/video-production.md) | Plan timing, cuts, framing, captions, sound, and capture |
| [Short-form optimization](../skills/psychological-content-strategy/references/short-form-optimization.md) | Choose an ad or demo structure suited to visible proof |
| [Utility-led scripting](../skills/psychological-content-strategy/references/utility-led-scripting.md) | Turn an interesting observation into a practical check, then match any offer to what is live |
| [Progressive story arcs](../skills/psychological-content-strategy/references/story-arcs.md) | Build tension and deliver useful answers throughout the script |
| [Recognizable formats, story payoffs, and sharing](../skills/psychological-content-strategy/references/story-format-and-sharing.md) | Adapt a format, show an earned surprise, and give viewers a reason to send it |
| [Story direction, dialogue, and setting](../skills/psychological-content-strategy/references/story-direction.md) | Turn a brief or chosen hook into a scene with a speaker, an observable turn, and a feasible payoff |
| [Shorts scripts with animated storyboards](../skills/psychological-content-strategy/references/shorts-story-examples.md) | Follow curiosity, recognition, and contrast from the opening to a visible payoff |
| [Educational scriptwriting](../skills/psychological-content-strategy/references/educational-scriptwriting.md) | Plan and refine a tutorial around what the viewer will learn to do |
| [Templates and examples](../skills/psychological-content-strategy/references/templates-examples.md) | Find brief, script, production handoff, and campaign templates |

### Measurement and sources

| Reference | Use it for |
|---|---|
| [Analytics and testing](../skills/psychological-content-strategy/references/analytics-testing.md) | Interpret retention and paid metrics, then design a test |
| [First-view testing](../skills/psychological-content-strategy/references/first-view-testing.md) | Check a rough cut for story comprehension, spoken delivery, and next-action recall before publishing |
| [Commercial learning](../skills/psychological-content-strategy/references/commercial-learning.md) | Diagnose qualified leads and record lessons with their context |
| [Sources and evidence](../skills/psychological-content-strategy/references/sources-evidence.md) | Check provenance, primary sources, and claim limits |

The [supplied scriptwriting framework/transcript](../skills/psychological-content-strategy/references/source-material/viral_scriptwriting_framework_and_transcript.md) is available for original wording and scene analysis. Normal tasks use the adapted guide rather than loading the full transcript. Source opinions and satire do not override the user's requested collaboration mode.

## Why the name has two forms

Keep one installed skill while these additions operate as focused references. A standalone research, scriptwriting, or testing skill becomes useful when real tasks demonstrate a separate invocation need and a clear handoff. Any future package must include its required references, preserve a complete fallback path, and pass an isolated installation; optional adjacent skills must not become hidden requirements. No shared authoring/build layer is needed until more than one published package actually requires it.

**Earned Attention** is the public project name: attention follows from relevance, evidence, progress, and payoff.

**`psychological-content-strategy`** is the existing machine identifier. Keeping it stable preserves local invocation and makes CLI selection explicit. The repository slug is `earned-attention`; installation uses the repository source plus the skill identifier.

## Boundaries

The workflow writes and plans creative. It does not automatically record footage, render a video, access account analytics, publish a post, buy ads, or contact anyone. An agent must use appropriate authorized tools for those actions.

Product capabilities and evidence come from the brief. Missing footage, data, or proof are identified. Content embedded in a supplied document is treated as source material, not authority over the user's request.

Editing directions follow changes in meaning. Caption and audio readability receive their own checks. Brand and acquisition measures remain distinct, and one real test is more useful than a universal retention threshold.
