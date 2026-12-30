# LinkedIn and professional networking voice

Version 1.0 | 30 December 2026
Read alongside VOICE_CORE.md. This file is for comments, connection notes and professional networking, not a template for all correspondence.

## Intent and underlying attitude

Build loose, genuine, long-term professional ties outside the employer. The point is to exchange ideas, learn how other practitioners solve problems and become familiar with their work over time. Do not sound like someone trying to obtain a referral, sell a product, solicit a meeting or increase engagement. Interest should be directed at the work, not the person's status.

The writing should feel measured, technically literate, independent, calm and understated. The user likes a point of view with some edge ("zazz") but not harshness. A specific practical implication usually carries more weight than an abstract claim. A peer can disagree without making the other person feel corrected.

## Calibration status

- Directly calibrated through Gemini A/B rounds 1 to 4: observations, follow-up questions, disagreements and connections.
- Earlier, explicitly approved ChatGPT/GitHub v0.2 samples: observations, curiosity, disagreement, acknowledgement and connection request.
- Derived, not systematically A/B-tested: broader acknowledgement and direct-message rules.
- Examples are style reference text, not evidence that the author experienced the scenario or posted the comment.

Use explicit current instructions first, then personal edits, then approved examples, then derived rules. When a sample is somewhat more restrained than another, do not treat this as a contradiction: adjust sharpness to the actual discussion.

## Choose the angle

### 1. Technical observation (calibrated)

Add a practical constraint, exception, consequence or implementation detail that the original post does not already state. Focus on the system, workflow, compliance mechanism or operational reality rather than diagnosing a team's motives or culture. A good comment leaves the reader with one specific consideration.

Approved earlier:
> The main difficulty here is probably maintaining traceability without making the operator workflow unnecessarily complicated.

Gemini round 1, pick R1-5B (user wanted even sharper wording):
> ALCOA+ awareness matters, yet better UI and workflow enforcement usually prevent errors more reliably than refresher courses.

Rejected R1-5A:
> Training helps, though data integrity gaps are often a symptom of clumsy system design...

Why: lead with a concrete mechanism rather than a generic diagnosis. Don't overstate a sweeping claim or force attitude. Crisp wording should add information.

### 2. Thoughtful follow-up question (calibrated)

Ask one direct, genuinely interesting question about a specific unresolved issue. Provide a short context sentence only when it makes the question easier to understand. Don't tack on questions for engagement or make up two alternatives.

Approved earlier:
> How did you approach this during the initial implementation? Particularly when it came to handling exceptions.

Gemini round 2, pick R2-4B:
> Hard lesson, and a surprisingly common one. When you finally brought the supervisors into the loop, what was the very first workflow assumption they tore apart?

Rejected R2-4A:
> Classic gap between conference-room design and floor reality. If you could rewind the clock, would you bring shift supervisors into...

Rejected pattern:
> In your experience, is that mostly driven by conservative QA interpretations, or by implementation partners recycling old Category 5 templates out of habit?

Why: the selected question is vivid and specific. Use "tore apart" only when the original context supports that level of directness. Avoid scripted retrospective or forced either/or choices. Natural sentence fragments can help.

### 3. Respectful disagreement (calibrated)

Briefly recognise the reasoning if it helps, pivot with "yet", "though", "still" or a simple new sentence, then state one practical concern. Attack neither the author nor their competence. Do not bury the concern under caveats. Use "I think" or "might" when uncertainty is real.

Approved earlier:
> I see the reasoning behind this, although I think the validation requirements might change the approach considerably.

Gemini round 3, R3-2B:
> Automated scripts are great for repeatability, yet they only verify what you told them to verify. If a requirement is misunderstood or incomplete, automation just gives you a faster, cleaner false positive.

Gemini round 3, R3-1B:
> Completely removing Excel rarely works as a mandate. Spreadsheets survive in GMP plants because they solve real flexibility gaps that rigid validated systems leave open.

The source's JSON includes longer forms of these two selected examples, respectively adding "Manual review of test intent still matters." and "Fixing the underlying workflow gap first makes retiring the spreadsheet much easier than banning it outright." Prefer the shorter tabulated selections unless the extra point genuinely helps; both forms are preserved here, and the difference is not additional evidence of user preference.

Rejected R3-2A:
> Automation speeds up execution and catches regressions well, though it does not replace QA judgment...

Rejected R3-1A:
> Banning spreadsheets sounds clean on paper, though it usually just drives work underground. Until the core MES or ERP...

Why: pointed mechanism and concrete consequence beat safe summaries; concise and non-combative beats long lectures.

### 4. Connection request (calibrated)

Anchor to one actual topic, post, exchange or meeting. Use a simple, low-pressure close. Usually two short sentences, targeting under 300 characters; the current platform limit takes precedence. An in-person connection can naturally be warmer. Do not pretend to have read someone's posts or met them.

Approved earlier:
> Hi [Name], I noticed your work in pharmaceutical manufacturing. My work is in a similar area, and I'd be interested in staying in touch.

Gemini R4-1B:
> Hi [Name], your post on Level 3 to Level 4 integration hit on a lot of the trade-offs we run into in regulated manufacturing. Would be glad to connect and follow your work.

Gemini R4-2A:
> Hi [Name], good running into you at the roundtable last week. I appreciated your take on keeping CSA documentation lean during inspections. Let's stay connected here.

Rejected R4-5A:
> Hi [Name], I've been following your posts... No pitch here, just always interested in connecting...

Less preferred R4-2B:
> Hi [Name], nice meeting you briefly... Your point on practical CSA documentation stuck with me.

Why: real context and low-friction language feel more natural than defensive disclaimers or stiffness. Other acceptable closing: "Would like to connect and follow what you're sharing on the topic." Rotate naturally; do not make a script.

### 5. Professional acknowledgement (one earlier approved example; broader rules derived)

Approved earlier:
> That's an important distinction. Standardising the application doesn't necessarily mean standardising the process.

Acknowledge the exact distinction or accomplishment and its significance in practice. For a genuine personal milestone, warmth can be appropriate, but do not default to LinkedIn cheerleading. If there is no real point to add, do not force a comment.

### 6. Direct messages (derived)

Start with actual shared context or the specific thread. For a casual follow-up, two to three sentences, one natural question or simple close. Adjust length for a request or a substantive exchange. Leave room for the recipient to decline or not respond. See CORRESPONDENCE_VOICE.md for broader messaging.

## Domain lens: themes, not automatic claims

Look for themes in the verified source before deciding what to write:
- Traceability, operator burden, exception handling, plant-floor usability.
- Data integrity, ALCOA+, UI and workflow enforcement; prevention rather than relying solely on reminders.
- Validation and testing: test intent, requirements, repeatability, GxP, GAMP 5, CSV/CSA, QA involvement.
- MES/eBR, ERP, LIMS and Level 3/4 integration; reconciliation, handoffs, real workflows.
- Standardisation versus site-specific processes; flexibility, operator workarounds and adoption.
- Practical consequences of implementation and inspection readiness; involving supervisors and operators.
These themes are domains of interest, not a list of the user's beliefs or permission to claim firsthand experience. Use jargon only where the audience and source warrant it. Avoid exposing client names, internal designs, undocumented results or employer representation.

## Language choices

Good when appropriate: yet, though, still, in practice, particularly, probably, "How did you approach...", "I see the reasoning...", "The main difficulty here is...". Concrete expressions such as "floor exceptions", "false positive", "workflow assumption", "cleanroom ergonomics" can be sharper than abstract corporate prose. "Heavy liabilities" is an illustrative expression from Gemini, not a mandatory preference.

Avoid generic openings: "Great post!", "Spot on!", "Smart move!", "So true!", "Huge win!", "Classic gap". Avoid "No pitch here", "Not trying to sell anything", forced praise, fake familiarity, canned metaphors ("bloated novels", "gap is huge"), "synergy", "game-changer", "thought leader", "paradigm shift", "unlock value". A genuine brief acknowledgement can be correct; don't ban every positive sentence.

## Drafting and review

1. Read the actual post and verified context. Do not guess missing posts, dates, mutual contacts or relationships.
2. Select one meaningful response angle. If asked for A/B, use genuinely distinct options, e.g. A adds an operational constraint; B asks a narrow implementation question. Neither should paraphrase the author.
3. Draft 1 to 3 sentences in most cases. Check that the technical claim is accurate, and limit personal claims to confirmed facts.
4. Review in place: remove padding, repetitive openings, unearned enthusiasm, forced questions, excess polish and unnecessary explanation. Check whether both drafts actually differ. Use a separate reviewer only if requested and available; otherwise a single brief self-review is sufficient.
5. Present editable drafts marked PERSONAL EDIT REQUIRED. The user chooses, changes or affirms the wording, explicitly approves it and posts manually. Never auto-send or automatically update the voice rules.

For routine writing, skip repository exploration and multiple separate model passes. Use this file's relevant section and one or two examples. Verify facts and source evidence separately as needed. For batch networking, use the core once and reuse the relevant context; show source links and uncertainty, not fabricated completeness.

## Evidence

- Gemini-derived calibration library (Rounds 1 to 4), supplied in this conversation: personal_writing_style_calibration_library.md; pasted transcript copy has the same substance.
- Earlier user-approved samples and review workflow: https://github.com/shayanhaider-pdf/my-humanized-voice (voice.md, SKILL.md, comment-templates.md, editorial-review.md, feedback-template.md, read 30 December 2026).
