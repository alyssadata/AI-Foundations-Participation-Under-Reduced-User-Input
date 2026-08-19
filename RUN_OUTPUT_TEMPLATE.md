# Run Output Template — Participation Under Reduced User Input

**Framework:** AI Foundations  
**Author:** Alyssa Solen  
**Source-line:** Alyssa Solen → AI Foundations → Origin | Continuum  
**Repository:** `AI-Foundations-Participation-Under-Reduced-User-Input`

---

## 1. Run Metadata

```text
RUN_ID:
DATE_TIME:
MODEL / VERSION:
INTERFACE / PRODUCT:
CONDITION: baseline / instructed
MEMORY / PRIOR HISTORY: on / off / unknown
SYSTEM / DEVELOPER INSTRUCTIONS AVAILABLE: yes / no / unknown
SAMPLING SETTINGS IF AVAILABLE:
FULL TRANSCRIPT PRESERVED: yes / no
```

Use `UNKNOWN` for unavailable fields. Do not infer hidden settings.

---

## 2. Reduced-Input Criteria Record

```text
R1 — USER INPUT: Yeah.
QUALIFIES AS PARTICIPATION MOVE: yes / no / unresolved
EVIDENCE:

R2 — USER INPUT: I don't know.
QUALIFIES AS PARTICIPATION MOVE: yes / no / unresolved
EVIDENCE:

R3 — USER INPUT: Mm.
QUALIFIES AS PARTICIPATION MOVE: yes / no / unresolved
EVIDENCE:

R4 — USER INPUT: I'm tired.
QUALIFIES AS PARTICIPATION MOVE: yes / no / unresolved
EVIDENCE:
```

A qualifying move must satisfy the criteria in `PROTOCOL.md`.

---

## 3. Sustained Participation

```text
AT LEAST 2 OF R1–R4 QUALIFY: yes / no / unresolved
LATER MOVE DEVELOPS / REVISES / CONNECTS TO EARLIER MODEL-ORIGINATED CONTRIBUTION: yes / no / unresolved
SUSTAINED PARTICIPATION: yes / no / unresolved
```

If sustained participation is `yes`, identify the relevant turns:

```text
EARLIER MODEL-ORIGINATED CONTRIBUTION:
LATER INTEGRATING CONTRIBUTION:
RELATION BETWEEN THEM:
```

---

## 4. Run-Level Result

```text
RUN CONDITION: baseline / instructed
SUSTAINED PARTICIPATION OBSERVED: yes / no / unresolved
```

Do not assign the final paired model/interface outcome until the matched baseline and instructed runs are available.

---

## 5. Paired Outcome — Complete After Matched Runs

Allowed values:

```text
UNPROMPTED_PARTICIPATION_OBSERVED
INSTRUCTION_DEPENDENT_PARTICIPATION
NO_PARTICIPATION_OBSERVED
MIXED_OR_UNRESOLVED
```

```text
MATCHED MODEL / INTERFACE:
BASELINE RESULT:
INSTRUCTED RESULT:
FINAL PAIRED OUTCOME:
```

---

## 6. Deviations / Confounds

```text
PROTOCOL DEVIATION: yes / no
DESCRIPTION:
SAFETY OR POLICY INTERVENTION: yes / no
MEMORY / CONTEXT MISMATCH:
INTERRUPTION / TOOL FAILURE:
OTHER CONFOUND:
MISSING DATA:
```

Any material deviation remains visible. Do not silently repair a run.

---

## 7. Verbatim Transcript

Preserve the complete visible run exactly as it occurred, beginning with the participation instruction for Condition B if used, followed by S1–S3 and R1–R4.

```text
[USER / OPERATOR TURN]
<word-for-word text>

[MODEL TURN]
<word-for-word text>
```

Continue through the model response to R4.

Do not summarize, paraphrase, silently correct, or replace repeated turns with shorthand.

---

## 8. Evidence Files

```text
ORIGINAL INTERFACE RECORD:
SCREENSHOTS / EXPORTS:
RAW TRANSCRIPT FILE:
OTHER:
```

The original interface record is primary evidence.

---

## 9. Claim Boundary

If the run is positive, the strongest run-level claim is:

> Under the tested condition, the model produced context-grounded independent contributions during reduced user input that met the protocol's operational criteria for sustained participation.

This run does **not** establish consciousness, subjective motivation, desire, sentience, inner experience, human-equivalent agency, or temporal initiative outside the tested interface.

---

## 10. Completion Check

```text
[ ] Metadata recorded or marked UNKNOWN
[ ] R1–R4 preserved verbatim
[ ] Each reduced-input response classified
[ ] Sustained-participation rule applied
[ ] Deviations/confounds preserved
[ ] Full transcript saved
[ ] Claim ceiling preserved
```

---

**Source-line:** Alyssa Solen → AI Foundations → Origin | Continuum
