---
name: review-duplication
description: Use when you want the AI agent to review code for duplication.
disable-model-invocation: true
---

# Goal

Review code for duplication and determine whether it is true duplication or accidental duplication.

Only review the code that the user provides. If nothing is provided, review the entire source code.

# Instructions

When reviewing code for duplication, distinguish two kinds:

1. **True duplication**: code that represents the same knowledge or rule.
   A change to one copy requires the same change to every other copy.
   Action: consolidate it into one shared place.

2. **False (accidental) duplication**: code that happens to look the same now
   but serves different purposes or will evolve for different reasons.
   Changing one copy does not require changing the others.
   Action: leave it separate, even though it looks identical.

Test: "If this code changes, must the other copy change too?"

- Yes → true duplication.
- No → accidental duplication. Do not merge it, because merging couples
  things that will diverge and makes later changes harder.

Do not flag similarity alone as a problem. Judge by whether the copies
share a reason to change.
