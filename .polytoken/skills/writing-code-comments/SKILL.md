---
name: writing-code-comments
description: Writing or judging code comments. Use when adding or changing code comments, when reviewing comments in a change, when removing verbose or substance-free comments, or when the user says "yap".
---

# Writing Code Comments

Every comment is judged, and the default is removal. A comment earns its place only by recording something the code cannot say itself: a decision the operator made on purpose. Words written to think out loud rather than to inform a reader are **yap** — verbose residue with no payload. Do not ship yap.

## Required Sub-Skills

**ALWAYS REQUIRED:**
- `ste-writing` - A style guide for writing in ASD-STE100 Simplified Technical English

## The rule

No comment is allowed in any file — source, test, script, build file, configuration — if it does either of these:

- **It describes a change over time.** What the code used to do, what was added, fixed, replaced or reverted, when, and under which ticket. The signals are words like *previously*, *formerly*, *no longer*, *now*, *legacy*, *originally*, a date, a ticket id, or the name of an incident. Git history is the record of change; a comment that repeats it is a second copy that nobody keeps true.
- **It restates the code.** It names what the next line does, paraphrases a function or variable name, is a banner labelling the section under it, narrates what a fixture sets up, or is commented-out code.

Remove it. Do not reword it into a shorter history note or another restatement.

## The one kind that stays

A comment stays only when it records **operator intent**: the operator made a binding decision, made it deliberately, and said to remember it or persist it. It sits beside the code it governs and states the decision and what the decision protects.

An approval is not a decision to persist. "I asked and the operator said OK" is the record of a change; it goes. A rule that an instruction file already requires is operator intent written down once; follow that rule and add no second copy beside the code.

Text that something consumes is documentation, not a comment: a doc comment on a public API, a schema `description`, a generated page. It follows the writing rules for that documentation and is outside this skill.

## Everything else is suspicious

A warning, a rationale, a "why" comment, a TODO: none of them is kept by default. Ask what would go wrong if it were deleted.

- Nothing, or the build or a test would say so: remove it.
- A constraint would be broken silently: make the code hold it — a type, an assert, a validation that rejects the wrong state — or add the assertion to a test that already covers that path, and remove the comment. Replacing a comment never creates a new test, a new pin or a new record: an existing test is strengthened, nothing more, and when no existing test reaches the path the enforcement lives in the code itself. Tests are still added for the reason they always were: a changed behavior that needs proof. When the constraint is a product decision the operator has not made, ask the operator. Once the operator decides and says to persist it, it is operator intent and is written as in the section above.

## For reviewers

Judge every comment the change adds or touches, inside the review loop (@skill:code-review), and record one of three dispositions with the finding:

- `remove` — history, or a restatement of the code.
- `enforce` — a constraint the code does not hold; name the code that should hold it, or the existing test that should assert it. Never ask for a new test in place of a comment; this limits comment findings only, not coverage requests.
- `keep` — operator intent; cite where the operator said to persist it. No citation is a `remove`.

A comment the change adds that breaks the rule is removed in the loop, because removal is trivial. A pre-existing comment inside a touched hunk gets the same disposition. A pre-existing comment elsewhere is left for a codebase-wide pass and is never a ticket.

## For writers

Write no comment unless it is operator intent as defined above. When a line seems to need explanation, change the code: a better name, a type that makes the wrong state impossible, or an assertion in a test that already covers that path. Never add a test to carry a constraint a comment used to carry. A fix that must not be undone is a decision for the operator: ask, and persist the answer only when the operator says to.

A comment that survives is written in `ste-writing`, sits beside the code it explains, and is short: every sentence survives only if a future reader acts on it.

## Yap red flags

| Pattern | Fix |
|---|---|
| Paraphrases the prompt or task ("This function parses the config as requested") | Delete. Describe the code, never the request. |
| Restates the adjacent code in prose (`i++ // increment i`) | Delete. |
| Narrates history ("We used to use X, now we use Y") | Delete. Git holds the past; do not keep a shorter history note. |
| Wall-of-text comment atop a file or big function | Break it up and judge each part by the rule; only operator intent stays beside the code it governs. |
| Explains the obvious at length, skips the one hard part | Judge the hard part by the rule; delete the rest. |
| Right content, wrong spot (**misplaced yap**) | Move operator intent closer to the code it governs; delete the rest. |

## The yap test

For every comment written, before finishing:

1. Does it record operator intent the operator said to persist? No → delete it.
2. If a competent reader deleted this comment, would they lose anything the code doesn't already say? No → delete it.
3. Is it next to the code it explains? No → move it, or delete it.
4. Would half the words say the same thing? Cut them.

Default is **no comment**. Silence beats yap.
