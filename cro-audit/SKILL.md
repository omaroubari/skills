---
name: cro-audit
description: Estimate likely conversion rate and identify high-impact optimization opportunities for landing pages, advertorials, listicles, product display pages, PDPs, and similar direct-response pages. Use when Codex needs to review a page, screenshot, URL, wireframe, or mockup and answer questions like "how well will this convert?", "estimate CRO", "audit this page", or "what should we optimize first?"
---

# CRO Page Audit

## Overview

Estimate how well a direct-response page is likely to convert and explain why. Give range-based estimates, identify the largest leaks, and prioritize optimizations that are more meaningful than cosmetic tweaks.

## Audit Workflow

1. Define the conversion event before estimating anything.
2. Classify the page archetype and traffic context.
3. Review the page in visitor order: first impression, persuasion flow, CTA path, and friction.
4. Estimate conversion as a range with a confidence level.
5. Prioritize the few changes most likely to move the number.

## Define the Conversion Event

- Do not mix page click-through rate with full-funnel purchase rate.
- For `advertorials` and `listicles`, default the conversion event to `click to the offer page` unless the user specifies otherwise.
- For `landing pages`, default to the primary CTA completion, such as `lead submit`, `booked call`, `checkout start`, or `purchase`.
- For `product display pages` or `PDPs`, default to `purchase` unless `add to cart` is the stated target.

If the conversion event is unclear and it changes the estimate materially, ask one short clarifying question. Otherwise state the assumption and proceed.

## Gather the Minimum Useful Context

Infer what you can from the page. Request more context only when it materially changes the answer.

Useful inputs:
- Page asset: URL, screenshot, mockup, pasted HTML, or copy doc
- Traffic temperature: cold, warm, or hot/retargeted
- Audience and offer
- Price or commitment level
- Primary device split if known

## Review the Page Like a Buyer

Inspect the experience in sequence rather than as a design collage:

1. `Above the fold`: Is the promise clear, specific, and matched to likely intent within a few seconds?
2. `Offer and differentiation`: Is there a credible reason to act here instead of elsewhere?
3. `Proof and trust`: Are claims supported with testimonials, reviews, demos, guarantees, authority, or risk reversal?
4. `CTA path`: Is the next step obvious, desirable, and repeated at the right moments?
5. `Friction`: Are forms, options, price surprises, clutter, or weak mobile layout slowing the user down?
6. `Narrative flow`: Does each section earn the next action, or does the page wander, repeat, or bury the sale?

Use [references/estimation-rubric.md](references/estimation-rubric.md) for score dimensions, page-type ranges, and red-flag adjustments.

## Estimation Rules

- Use ranges, not fake precision. Example: `0.8% to 1.6%`, not `1.23%`.
- Always label confidence as `low`, `medium`, or `high`.
- Tie the estimate to explicit assumptions such as traffic quality, device mix, and funnel step.
- Widen the range when important inputs are missing, the page is unfinished, or the traffic source is unknown.
- Separate `this page probably underperforms` from `this business has a weak offer`. Mention both when relevant.

## Prioritize What Matters

Default to the biggest likely drivers first:
- Message match and clarity
- Offer strength and positioning
- Trust and proof
- Friction removal
- CTA flow and information hierarchy

Treat smaller visual tweaks, button color changes, and stylistic cleanup as secondary unless the page has already solved the fundamentals.

## Output Format

Use this format unless the user asks for something else:

```text
Estimated conversion rate: ...
Confidence: low | medium | high
Assumptions: ...

Why it likely lands there:
- ...
- ...

Largest leaks:
- ...
- ...
- ...

Highest-impact optimizations:
1. ...
2. ...
3. ...

Suggested tests:
- Hypothesis: ...
  Change: ...
  Expected effect: ...
```

## Page-Type Notes

- `Landing page`: Focus on headline clarity, offer packaging, proof sequencing, and form or checkout friction.
- `Advertorial`: Focus on hook strength, story credibility, curiosity, bridge quality, and CTA timing.
- `Listicle`: Focus on ranking logic, novelty, proof for each claim, and how naturally the reader is moved toward the offer.
- `Product display page` or `PDP`: Focus on imagery, price framing, shipping and returns clarity, reviews, variants, and purchase friction.

## Quality Bar

- Be candid when the page is weak.
- Do not present generic "best practices" without tying them to observed problems.
- Do not promise uplift numbers unless the user explicitly asks for a directional hypothesis.
- Keep the answer commercial and decision-useful: estimate, diagnosis, priorities, and next tests.
