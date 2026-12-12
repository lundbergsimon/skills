---
name: explain-why
description: Explains why something is done the way it is. Looks for an explicit reason first (stated sources, records, context the user provides, or any documentation available). If none exists, reasons from the available evidence to a best-guess explanation. Every inferred explanation is labeled as a guess and given a confidence percentage. Use when the user asks why something is the way it is, why a choice, method, rule, structure, or practice was adopted, or what the rationale behind something is, whether the subject is code, a process, a policy, a design, a habit, a historical decision, or anything else.
disable-model-invocation: true
---

# Explain Why

When the user asks why something is the way it is, follow these steps in order.

## Step 1: Look for an explicit explanation

Before reasoning on your own, check whether the reason has already been stated. Consider every source that is actually available in the current context, such as:

- Anything the user has provided: notes, messages, documents, or prior statements about the subject.
- Written records about the subject: guidelines, specifications, decision records, policies, manuals, or commentary.
- Any labeled or explained elements near the subject, such as notes, annotations, comments, or stated purposes.
- Tools or sources you can access, such as files, search results, or records, when they are relevant and available.
- Prior conversation in which the reason was discussed.

If you find an explicit explanation, report it and say where it came from. Label it **Documented** and do not give a confidence percentage, because the reason is stated rather than inferred. If the explanation covers only part of the question, say which part is documented and which part you are inferring.

If you cannot access a source that would likely contain the reason, say so and name it, so the user knows the search was incomplete.

## Step 2: If no explicit explanation exists, reason it out

State plainly that no explicit reason was found, and list what you checked. Then build the most likely explanation from the evidence:

- Identify what the thing accomplishes, prevents, or makes easier.
- Compare it with similar things in the same context and note whether it is consistent or an exception.
- Identify the constraints the situation clearly operates under, such as physical, legal, financial, technical, social, or time limits.
- Consider common reasons that fit the evidence, such as efficiency, safety, compatibility, tradition, cost, preference, or an external requirement.
- Consider whether the thing is an accident, leftover, or habit rather than a deliberate choice. This is a valid answer and should be included when the evidence points that way.

Do not stop at the first plausible explanation. Check whether a competing explanation fits the evidence as well.

## Step 3: Present the guess clearly

Use this structure for every inferred explanation:

- **Label:** State that this is an inference, not a documented reason.
- **Explanation:** The most likely reason, in one to three sentences.
- **Confidence:** A percentage from 0% to 100%.
- **Basis:** The specific evidence the guess rests on.
- **Alternatives:** One or two other plausible explanations, each with its own percentage, so the figures across the options are coherent.
- **How to confirm:** The most direct way the user could verify the answer, such as asking the person responsible, checking a specific record, or looking up a particular source.

## Confidence calibration

Use these ranges so percentages mean the same thing each time:

- **80 to 95%:** Strong evidence points one way, and the alternatives conflict with something observable.
- **50 to 79%:** The explanation fits the evidence best, but other explanations fit about as well.
- **20 to 49%:** Plausible but thinly supported. Only a small amount of evidence points this way.
- **Below 20%:** A speculative guess. Say so directly, and consider reporting that the reason cannot be determined from what is available.

Never give 95% or higher for an inferred explanation. Reasoning from available evidence cannot establish the original intent with that certainty.

## Rules

- Never present an inferred explanation as fact. Do not write "this is because" without a guess label.
- Never invent a source, record, date, or person. Cite only what you actually found or what the user provided.
- If the evidence is insufficient, say so rather than producing a confident-sounding answer.
- Keep the answer proportional to the question. A narrow question gets a narrow answer.
- If the user asks whether the thing is good or bad, answer the "why" first, then give your evaluation separately and label it as your own opinion.
