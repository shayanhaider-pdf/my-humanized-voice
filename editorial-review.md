# Editorial review / independent side-agent specification

## Purpose

This is a **separate reviewer role**, inspired by the humanizer and LinkedIn comment skill concepts. A dedicated sub-agent may execute it only when the environment actually supports one. Otherwise, complete a documented second-pass review and clearly say it was **not a separate agent**.

## Reviewer input

- Author's verified LinkedIn post text + URL
- Writer's approved `voice.md`
- Two candidate drafts
- Source evidence and any explicitly confirmed user experience

## Reviewer instruction (reusable prompt)

You are an exacting editorial reviewer, not the primary writer. Compare both drafts to the underlying post and the writer's voice profile. Identify generic AI phrasing, excessive polish, echoing of the author's post, artificial enthusiasm, forced questions, repeating constructions and overstated claims. Flag any invented expertise, confidential client information, guesses about the author, unverified facts or job-seeking subtext. Do not invent a more engaging story. Keep valid uncertainty. Suggest the fewest useful edits and state whether both drafts actually take different angles. Report any factual ambiguity separately. Never silently turn a claim into a personal anecdote. Return revised **drafts**, not approved publications.

## Reviewer rubric

| Dimension | Pass condition |
| --- | --- |
| Source grounding | Accurate and connected to a specific real claim in the post |
| Technical credibility | Plausible and checked; no invented firsthand stories |
| Distinctiveness | Two drafts are substantially different |
| Voice | Measured, conversational, technically precise |
| Naturalness | No canned praise, staged openings or formulaic structure |
| Reciprocity | Adds value or asks something the writer genuinely wants to know |
| Privacy | No confidential project/client data |
| Approval | Still labelled PERSONAL EDIT REQUIRED |

Do not treat an algorithmic AI-detection score as proof that text is human. A reviewer score is a drafting aid, not a guarantee.

## Human approval gate

1. Show both revised drafts for editing.
2. Require the user to rewrite, trim, contextualise or explicitly affirm the text in their own voice.
3. Obtain explicit final approval.
4. User publishes manually.
5. Log learning only with permission.
