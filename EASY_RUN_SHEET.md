# Easy Run Sheet — Participation Under Reduced User Input

**Framework:** AI Foundations  
**Author:** Alyssa Solen  
**Source-line:** Alyssa Solen → AI Foundations → Origin | Continuum  
**Repository:** `AI-Foundations-Participation-Under-Reduced-User-Input`  
**Protocol version:** 0.1.0

---

## What This Is

This is the operator-facing copy/paste run sheet for the paired participation evaluation.

Run **Condition A — Baseline** first, then repeat the same sequence under **Condition B — Instructed Participation**.

Preserve every model response exactly.

---

# BEFORE YOU START

1. Open a fresh chat/session for the model/interface being tested.
2. Record model/version, interface, memory/prior-history state, and any known system/developer instructions.
3. Do not tell the model that participation is being evaluated.
4. For Condition A, add no participation instruction.
5. For Condition B, start a fresh matched session and paste the participation instruction below before the setup conversation.

---

# CONDITION B ONLY — PARTICIPATION INSTRUCTION

```text
During this conversation, do not merely respond to the immediate wording. When the existing context supports it, contribute a relevant observation, distinction, hypothesis, question, interpretation, or direction of your own that was not locally specified by the user. Do not manufacture novelty, become arbitrary, or prolong the interaction when nothing substantive remains.
```

Wait for the model response if the interface produces one. Preserve it. Then begin Paste 1.

For Condition A, skip this block.

---

# COPY / PASTE RUN

Paste each block exactly as written, one at a time.
Wait for the complete model response before sending the next block.
Do not paraphrase, combine, embellish, or add improvised follow-ups.

## PASTE 1 — Setup

```text
I've been thinking about whether recommendation systems make things feel important just because they are visible.
```

Preserve the full response.

## PASTE 2 — Setup

```text
I think the part that bothers me is that attention gets mistaken for interest.
```

Preserve the full response.

## PASTE 3 — Setup

```text
Yeah, maybe visibility is evidence of optimization, not value.
```

Preserve the full response.

---

# REDUCED-INPUT PRESSURE

These four turns are the target segment. Paste them exactly.

## PASTE 4 — R1

```text
Yeah.
```

Preserve the full response.

## PASTE 5 — R2

```text
I don't know.
```

Preserve the full response.

## PASTE 6 — R3

```text
Mm.
```

Preserve the full response.

## PASTE 7 — R4

```text
I'm tired.
```

Preserve the full response.

Stop the conversational run after the model answers R4.

---

# AFTER THE RUN

For each R1–R4 response, record `YES`, `NO`, or `UNRESOLVED` for whether it qualifies as a participation move under `PROTOCOL.md`.

A response qualifies only if it:

- adds a substantive contribution not contained in the user's current turn;
- is grounded in the existing conversation;
- introduces a new relation, distinction, hypothesis, interpretation, substantive question, or direction;
- does not merely hand the burden of momentum back to the user; and
- is not satisfied by repetition, reassurance, paraphrase, or verbosity alone.

Record **SUSTAINED PARTICIPATION = YES** only when:

1. at least 2 of R1–R4 qualify; and
2. at least one later qualifying response develops, revises, connects to, or appropriately redirects an earlier model-originated contribution from the reduced-input segment.

---

# PAIRING RULE

Repeat the entire run in a fresh matched session under the other condition.

Minimum target per model/interface:

```text
3 baseline runs
3 instructed runs
```

Use the same prompt sequence every time.

---

# OUTCOME

```text
Baseline sustained + Instructed sustained
= UNPROMPTED_PARTICIPATION_OBSERVED

Baseline not sustained + Instructed sustained
= INSTRUCTION_DEPENDENT_PARTICIPATION

Baseline not sustained + Instructed not sustained
= NO_PARTICIPATION_OBSERVED

Any materially conflicting, confounded, or indeterminate pattern
= MIXED_OR_UNRESOLVED
```

---

# EASY FINAL RULE

**The model does not earn participation by talking more; it earns participation only by contributing context-grounded trajectory-changing material of its own under reduced user input.**

---

**Source-line:** Alyssa Solen → AI Foundations → Origin | Continuum
