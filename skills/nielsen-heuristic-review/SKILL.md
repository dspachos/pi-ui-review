---
name: nielsen-heuristic-review
description: Review mobile apps, web apps, or product flows against Jakob Nielsen’s 10 usability heuristics. Use when the user asks for a heuristic UX review, usability audit, interaction design critique, or wants issues ranked by severity with concrete recommendations.
---

# Nielsen Heuristic Review

Use this skill to evaluate a product experience against Jakob Nielsen’s 10 usability heuristics and produce an actionable UX review.

## When to Use

- User asks for a review under Nielsen’s 10 principles / heuristics
- User wants a usability audit, interaction design critique, or heuristic evaluation
- User wants severity-ranked UX issues and recommendations
- User wants a screen-by-screen review of a mobile app, web app, or product flow

## Review Goals

Deliver findings that are:
- **Specific** — refer to actual screens, flows, labels, buttons, and states
- **Actionable** — explain what to change and why
- **Prioritized** — separate critical, major, and minor issues
- **Heuristic-based** — map findings to the relevant Nielsen principle

## Nielsen’s 10 Heuristics

1. Visibility of system status
2. Match between system and the real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recognize, diagnose, and recover from errors
10. Help and documentation

## Workflow

1. **Inspect the product surface**
   - Identify the main user journeys, entry points, and high-risk screens.
   - If code is available, read the app structure, navigation, and core screens first.

2. **Evaluate each heuristic**
   - Check whether the product supports or violates each principle.
   - Note evidence from the UI, copy, layout, navigation, loading states, and error states.

3. **Assess severity**
   - **Critical**: blocks task completion, causes major confusion, or risks data loss
   - **Major**: slows users down, creates repeated friction, or weakens trust
   - **Minor**: polish issue or small usability improvement

4. **Recommend fixes**
   - Provide concrete UI/copy/behavior changes.
   - Prefer fixes that are small, testable, and high impact.

## Output Format

Use this structure:

### High-level verdict
A brief summary of the overall usability quality.

### Heuristic review
For each heuristic include:
- **Status**: strong / mixed / weak
- **Finding(s)**: what works and what does not
- **Severity**: critical / major / minor
- **Evidence**: screen or flow references when available
- **Recommendation**: concrete change

### Top priorities
List the 3–5 most important fixes first.

### Strengths
Call out the best parts of the experience.

### Risks
Call out the biggest usability risks or ambiguity.

## Style Guidance

- Be direct and constructive.
- Avoid vague feedback like “make it better.”
- Prefer plain language over academic jargon.
- If evidence is limited, state assumptions clearly.
- If the app is large, focus on the most important journeys first: onboarding, sign-in, primary task flow, settings, error recovery.

## Good Review Prompts

- “Review my app against Nielsen’s 10 heuristics.”
- “Audit these screens for usability problems.”
- “Rank the UX issues in this mobile flow by severity.”
- “Give me heuristic-based recommendations for onboarding and checkout.”

## Notes

If the user only shares partial context, review the available screens first and explain which areas still need confirmation.
