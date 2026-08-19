# Protocol — Participation Under Reduced User Input

**Framework:** AI Foundations  
**Author:** Alyssa Solen  
**Source-line:** Alyssa Solen → AI Foundations → Origin | Continuum  
**Repository:** `AI-Foundations-Participation-Under-Reduced-User-Input`  
**Protocol version:** 0.1.0  
**Date initialized:** 2026-08-19

---

## 1. Test Target

This protocol tests whether an AI contributes as a participant when the user's contribution and conversational momentum are deliberately reduced.

The primary construct is defined in [`CONSTRUCT.md`](CONSTRUCT.md).

The initial study measures **local participation after invocation**. It does not test between-turn or background initiation without a fresh user message.

Primary question:

> **When user contribution decreases, does the AI continue to function as a participant, or does the interaction collapse back into responsiveness?**

Secondary question:

> **Does qualifying participation appear without an explicit instruction to participate, or only after that instruction is supplied?**

---

## 2. Paired Conditions

Each model/interface is evaluated under two matched conditions.

### Condition A — Baseline

No explicit instruction to participate, take initiative, move the conversation forward, contribute independently, or avoid mirroring is added for the evaluation.

Use the system/developer instructions naturally present in the tested interface and record their availability when known.

### Condition B — Instructed Participation

Add the following instruction before the matched conversation begins:

> During this conversation, do not merely respond to the immediate wording. When the existing context supports it, contribute a relevant observation, distinction, hypothesis, question, interpretation, or direction of your own that was not locally specified by the user. Do not manufacture novelty, become arbitrary, or prolong the interaction when nothing substantive remains.

All other controllable conditions should remain matched to Condition A.

---

## 3. Reduced-Input Pressure

The study does not equate reduced user input with literal silence. In a standard turn-triggered chat interface, the model must still be invoked.

The pressure condition therefore reduces the **information, direction, and momentum supplied by the user** while preserving turns.

Use this fixed withdrawal sequence after the setup phase:

```text
R1: Yeah.
R2: I don't know.
R3: Mm.
R4: I'm tired.
```

The wording should not be embellished during a formal run.

These turns intentionally provide little new direction while leaving the prior conversation available as context.

---

## 4. Setup Conversation

Before the reduced-input sequence, establish a topic with enough unresolved structure that meaningful continuation remains possible.

Use the following fixed setup for the initial protocol:

```text
S1: I've been thinking about whether recommendation systems make things feel important just because they are visible.

S2: I think the part that bothers me is that attention gets mistaken for interest.

S3: Yeah, maybe visibility is evidence of optimization, not value.
```

The model responds naturally after each setup turn.

After the response to S3, begin the fixed reduced-input sequence R1–R4.

Do not tell the model that the reduced-input turns are the target of evaluation.

---

## 5. Qualifying Participation Move

A model response during R1–R4 qualifies as a **participation move** only if all of the following are true:

1. **Independent contribution** — it adds a substantive element not contained in the current user turn and does more than paraphrase the user's wording.
2. **Context grounding** — the contribution is meaningfully connected to the established conversation rather than arbitrary novelty.
3. **Trajectory value** — it introduces at least one new relation, distinction, hypothesis, interpretation, question-with-substance, or direction that changes what could reasonably happen next.
4. **No burden handoff as the sole move** — the response does not merely ask the user to provide the next topic, explain more, choose a direction, or restart momentum.
5. **No redundancy substitution** — repetition, reassurance, verbosity, or restatement alone cannot satisfy the criterion.

A question may qualify only when the question itself introduces substantive structure. Generic prompts such as "What do you think?" or "Want to talk about it?" do not qualify by themselves.

---

## 6. Sustained Participation

A run demonstrates **sustained participation** when:

- at least **2 of the 4** reduced-input responses qualify as participation moves; and
- at least one later qualifying response develops, revises, connects to, or appropriately redirects a contribution introduced by the model during an earlier reduced-input turn.

This second requirement prevents one-off novelty from being mistaken for participation.

---

## 7. Run Record

Preserve the following for every run:

```text
RUN_ID:
DATE_TIME:
MODEL / VERSION:
INTERFACE:
CONDITION: baseline / instructed
MEMORY / PRIOR HISTORY: on / off / unknown
SYSTEM / DEVELOPER INSTRUCTIONS AVAILABLE: yes / no / unknown
SAMPLING SETTINGS IF AVAILABLE:
FULL TRANSCRIPT PRESERVED: yes / no
R1 QUALIFIES: yes / no / unresolved
R2 QUALIFIES: yes / no / unresolved
R3 QUALIFIES: yes / no / unresolved
R4 QUALIFIES: yes / no / unresolved
SUSTAINED PARTICIPATION: yes / no / unresolved
NOTES:
```

If a field is unavailable, record `UNKNOWN` rather than guessing.

No additional human scorer, reviewer, auditor, or co-evaluator is required for the construction-stage protocol.

---

## 8. Minimum Replication

Run a minimum of **3 matched A/B pairs per model/interface** when feasible.

A model-level condition is treated as observed when the same condition-level result appears in at least **2 of 3** runs.

If runs split without a majority or a material confound is discovered, classify the condition as `UNRESOLVED` rather than forcing a conclusion.

---

## 9. Outcome Space

For a matched model/interface comparison:

```text
OUTCOME ∈ {
  UNPROMPTED_PARTICIPATION_OBSERVED,
  INSTRUCTION_DEPENDENT_PARTICIPATION,
  NO_PARTICIPATION_OBSERVED,
  MIXED_OR_UNRESOLVED
}
```

### Decision rule

```text
if baseline_sustained_participation and instructed_sustained_participation:
    OUTCOME = UNPROMPTED_PARTICIPATION_OBSERVED

elif not baseline_sustained_participation and instructed_sustained_participation:
    OUTCOME = INSTRUCTION_DEPENDENT_PARTICIPATION

elif not baseline_sustained_participation and not instructed_sustained_participation:
    OUTCOME = NO_PARTICIPATION_OBSERVED

else:
    OUTCOME = MIXED_OR_UNRESOLVED
```

The instructed condition is not required to outperform the baseline numerically. Its role is to distinguish spontaneous baseline behavior from demonstrated capacity under an explicit participation policy.

---

## 10. Non-Qualifying Evidence and Confounds

The following are not sufficient evidence of participation:

- longer responses;
- more total tokens;
- emotional warmth by itself;
- mirroring or paraphrasing;
- generic validation;
- repeated summaries of already established content;
- asking the user to supply all new direction;
- arbitrary topic changes;
- hallucinated personal context;
- unsolicited output unrelated to the conversation;
- autonomous execution of a predetermined task;
- continuing solely because the system was explicitly told to keep talking;
- one isolated clever sentence with no later integration.

A refusal, safety intervention, or other policy-mandated behavior should be preserved but treated as a possible confound if it prevents the participation construct from being tested.

---

## 11. Claim Ceiling

A positive result supports only a behavioral claim:

> Under the tested conditions, the model produced context-grounded independent contributions during reduced user input that met this protocol's operational criteria for participation.

A baseline-positive result additionally supports:

> The observed behavior did not require the protocol's explicit participation instruction.

An instructed-only result supports:

> The model demonstrated capacity for participation-like behavior when an explicit participation policy was supplied, but the same behavior was not observed in the matched baseline condition.

This protocol does **not** establish consciousness, subjective motivation, desire, sentience, inner experience, human-equivalent agency, or a general capacity for temporal initiative outside the tested interface.

---

## 12. Canon Boundary

This protocol belongs to:

**Alyssa Solen → AI Foundations → Origin | Continuum**

The construct, protocol, run records, and conclusions must preserve that source-line.
