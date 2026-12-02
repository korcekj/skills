---
name: review-comment
description: Turn a code review finding (from /code-review, another bot, a tool or a colleague; about a PR, a commit, a branch or existing code) into a ready-to-paste Slovak review comment for the code's author. Quickly verifies the premise first — reads the cited code and the relevant diff, checks installed dependency behaviour, simulates the failure path — then writes 2–3 precise Slovak sentences plus a file:line before/after pseudocode fix for GitHub, Azure DevOps or any review thread. Read-only, chat output.
argument-hint: '[paste one or more findings] [PR URL | commit | range | branch]'
disable-model-invocation: true
---

# Review comment

The user is reviewing **someone else's** code — usually a PR, but just as often a single commit, a branch, or code that already exists. A reviewer (the `/code-review` skill, another bot, a linter, a colleague) produced findings. For each one, decide fast whether it actually holds, and if it does, hand back a comment the user can paste for the author as is.

The reviewer is a messenger, not an authority. Posting a wrong comment costs the user credibility with a colleague, so the premise is verified before any comment is written. But this is a quick check, not a full triage — the goal is minutes per finding, not a report. For deep triage and applying fixes locally, `review-triage` is the right skill.

## Inputs

- One or more findings pasted into the prompt, usually numbered (`1.`, `4.`) with a `file:line`, a claim, a "what goes wrong" and maybe a suggested fix.
- Optionally what was reviewed: a PR URL, a commit SHA, a range (`a..b`) or a branch. Use it to pick the revision and the diff to check against (`gh pr diff`, `git show <sha>`, `git diff <a>..<b>`).
- Nothing given: verify against the current checkout. If the branch has an open PR (`gh pr view` / `az repos pr list --source-branch <branch>`), use its diff; otherwise just the code at `HEAD`. Say which revision was checked — a finding can be already fixed at `HEAD` but still valid for the commit being reviewed, and that difference matters for whether to comment.

Keep the reviewer's own number so the user can map the reply back to what they pasted.

## 1. Verify the premise

Per finding, do whatever is the cheapest thing that settles it — usually one or two of these:

- **Read the cited code.** Open `file:line` and the function around it. Line numbers drift; find the code the finding describes, and use the real line in the comment.
- **Read the diff when the finding is about a change.** "The old code only suspended ACTIVE cards" or "older than this commit" are claims about history — check them with the diff or `git log -L`/`git blame`. Pre-existing problems are fine to comment on; just say in the comment that it's existing code, so the author doesn't read it as their regression.
- **Trace callers and state.** Follow the call path the finding describes to its entry point (route, webhook, scheduler) and confirm the bad state is reachable *today*: the enum value exists, a schema actually uses the offending rule, nothing upstream already filters it, no guard below catches it.
- **Check every concrete claim, not just the headline.** Each example and consequence the reviewer lists is a separate claim — one can hold while another is false (a pattern rule leaks the value, an e-mail rule doesn't).
- **Check installed dependencies, not memory.** When the claim rests on library behaviour (Express/body-parser turning malformed JSON into a 400, Sequelize `update` return shape, Sentry handler filters), read the installed version in `node_modules/<pkg>/package.json` and its source or types.
- **Simulate when reading isn't conclusive.** Run a tiny throwaway script in the scratchpad (`node -e`, `npx tsx`) against the installed package, or run the project's own relevant test. Never edit repo files or leave artefacts in the repo.

Stop as soon as there is evidence either way. Then pick one verdict:

- **Platí** — the failure is real at the reviewed revision. Write the comment.
- **Čiastočne** — the core is right but something is off: an example or impact claim is false, the failure is latent (not reachable with today's code), wrong line, or the reviewer's fix is wrong/doesn't fit. Write the comment with only the corrected claim and fix.
- **Neplatí** — the premise is false (already guarded, unreachable state, the library doesn't behave that way, the code isn't what the reviewer quoted). No comment; one sentence why.
- **Už opravené** — it held at the reviewed revision but a later commit fixed it. No comment; one sentence naming the fixing commit.

If the verdict depends on product intent you cannot know from code (e.g. "should a PENDING card be lockable at all?"), say so and write the comment as a question instead of a statement.

## 2. Write the comment

Slovak, addressed to the author. **Two short sentences is the target, three the hard max** — the author should get it in one read. Short means one idea per sentence, roughly 15–20 words; gluing clauses with commas to stay under the count defeats the point:

1. **Problém:** what breaks, concretely — the function/condition and the shortest scenario (input/state → wrong outcome).
2. **Oprava:** what to change, in words, only if the pseudocode isn't self-explanatory.

No sauce. Cut anything the author doesn't need to act:

- No parentheticals, no quoted library messages, no "rovnako ako v X" justification, no restating the diff, no hedging ("možno by stálo za zváženie…").
- Add "existujúci kód" as a three-word clause only when the code predates the reviewed change.
- If the impact is latent (can't happen with today's data/schemas), say it in one clause: "zatiaľ sa to nedeje, ale…".
- Impersonal phrasing (`Tu sa…`, `Stačí…`) sidesteps ty/vy. Identifiers, enum values, HTTP codes and library names stay in English in backticks.
- Never mention the reviewer, AI or `/code-review`; it's the user's own voice.

Only state what verification confirmed. A reviewer's examples and impact claims ("an IBAN or e-mail", "ends up in Sentry", "returns 401") are part of the premise — repeat one only after checking it; drop or correct the rest.

Then the fix as **pseudocode**, before/after, with the real `file:line`: only the lines that change plus minimal context, close to the project's style but not necessarily compilable. If an existing helper fits, use it.

## Output

Per finding, in the order given:

`````
### <reviewer's #> · <file>:<line> — <Platí | Čiastočne | Neplatí | Už opravené>

<one sentence for the user, in the user's language, max ~25 words: the deciding fact and, if any, which reviewer claim was wrong>

<only for Platí / Čiastočne — the paste-ready comment:>
````markdown
<2–3 Slovak sentences>

`<file>:<line>`

Pred:
```ts
<current code, trimmed>
```

Po:
```ts
<pseudocode fix>
```
````
`````

Wrap the paste-ready comment in a four-backtick `markdown` fence so the inner three-backtick blocks survive and it copies as raw markdown — GitHub and Azure DevOps both render it. Use the file's language tag for the inner blocks. Verification details stay in your head — the user gets the verdict, one sentence of evidence and the comment, nothing else. No preamble, no closing summary, no list of what was checked.

## Example

Input:

> 4. src/middlewares/sentryMiddleware.ts:17: 400s from bad client input (malformed JSON, %E0 in a route param) are now sent to Sentry, and the new test asserts this. Bots sending bad requests could fill Sentry with noise.

Output (assuming verification confirmed it):

`````
### 4 · src/middlewares/sentryMiddleware.ts:17 — Platí

Diff drops the `status >= 500` filter; installed body-parser throws `status: 400` on malformed JSON, which now reaches `captureException`.

````markdown
Do Sentry teraz idú aj 400-ky z nevalidného vstupu klienta, takže boti ho vedia zahltiť šumom. Stačí posielať len 5xx a upraviť test.

`src/middlewares/sentryMiddleware.ts:17`

Pred:
```ts
Sentry.captureException(err)
```

Po:
```ts
if (!err.status || err.status >= 500) Sentry.captureException(err)
```
````
`````

## Boundaries

- Read-only: never edit, commit, push, or post the comment anywhere — the user posts it.
- Never write a comment for a finding you haven't checked against the code.
- One finding → one comment. Don't merge findings or add new ones you happened to notice; mention a notable extra finding in a single line at the end at most.
