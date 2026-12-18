# Job Search Tracker Requirements Draft

The first product is for one person managing their own job search. It should let them save an opportunity, track what happened, and see what needs their attention next. The first-release scope below is proposed for review before implementation.

## Proposed first release

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| REQ-01 | Save and edit opportunities | A seeker can create a record with a company and role. Posting URL, location or work arrangement, source, deadline, and actual application date are optional. Existing records can be edited. Separate openings at the same company can be tracked independently. |
| REQ-02 | Track stages and outcomes | A seeker can set or correct the stage, including for an application already in progress. Proposed stages are Saved, Applied, Screening, Interviewing, Offer, Accepted, Rejected, and Withdrawn. Dated stage changes remain visible in the record history. |
| REQ-03 | Keep notes and contact details | A seeker can add and edit notes and contact information on an opportunity and review notes alongside dated stage changes. |
| REQ-04 | Track next actions and interviews | A seeker can set, reschedule, and complete a dated next action, and log multiple interview rounds with date, time, and time zone. The overview shows overdue actions and upcoming actions and interviews. |
| REQ-05 | Find and review applications | A seeker can see company, role, stage, and next action at a glance, search by company or role, filter by stage, and retrieve archived records. |
| REQ-06 | Protect and manage search data | Records persist across sessions and are private to the seeker. The seeker can export their records, notes, contacts, and activity in a documented format and permanently delete a selected opportunity after confirmation. |
| REQ-07 | Record application and interview questions | The seeker can save a question and an initial answer, then reopen the pair to review or edit it. The seeker can associate a question with an application and, when relevant, an interview round. |
| REQ-08 | Find saved questions by approximate wording | The seeker can search across saved question text. Exact matches, partial wording, and common typos surface the relevant questions. Each result shows enough application or interview context to distinguish similar questions. |
| REQ-09 | Generate an AI response suggestion | The seeker can request and preview a proposed rewrite based on the question and current saved answer. The suggestion should preserve the seeker's factual claims and avoid inventing experience, qualifications, or results. A generation failure leaves the saved answer intact and the seeker can retry. |
| REQ-10 | Replace the saved answer with the AI suggestion | The seeker can explicitly apply the previewed suggestion to replace the current saved answer. Dismissing the suggestion preserves the existing answer. |
| REQ-11 | Edit an answer after applying an AI suggestion | The seeker can reopen and edit the replacement answer, save their changes, and see the edited version on reopening. |
| REQ-12 | View and restore answer versions | For each answer, the seeker can see the original saved answer, every applied AI rewrite, subsequent saved edits, and restorations. The history shows each version's text, save date and time, and how it was created, and identifies the current version. The seeker can restore any earlier version as a new current version while keeping the full history available. |

## Release acceptance scenarios

Using example data, save a role, add a second opening at the same company, and record an application already in progress. Move it to Interviewing, log two rounds in different time zones, and complete a follow-up from the overview. Reopen the tracker, find the record by company and stage, and verify the history and export. Archive the role and verify it can be found again.

Save one application question and one interview question with initial answers. Find the interview question using a partial query with a typo. Request an AI rewrite, dismiss it, and confirm the initial answer is still saved. Request another rewrite, explicitly apply it, then edit and save the new answer. Reopen the question and verify that the edited answer is current. Open its history and review the original answer, the applied AI rewrite, and the saved edit. Restore the original and reopen the question. Verify that the restored text is current and that the AI rewrite and later edit can still be viewed and restored.

## Decisions for scope review

- Should the first release run on one device or sync across devices? This determines the storage and sign-in requirements.
- Are in-app due dates enough for launch, or do reminders need to reach the seeker through email, push, or a calendar?
- Does launch need import from an existing spreadsheet? Which fields and stages need to come across?
- Which stages and optional fields match how the first users actually track applications?
- Which AI provider and data-handling terms are acceptable for generating suggestions from a seeker's question and answer?

## Later product and service candidates

- **Application capture** to save postings from a browser or job board.
- **Interview workspace** for structured preparation and debriefs.
- **Search analytics** for response rates, stage conversion, and source performance.
- **Coaching and accountability** with seeker-controlled sharing.

## Architecture direction

The suite may span multiple repositories and distributed components as it grows. Keep product requirements and cross-repository decisions in this repository. Before introducing a new repository or independently deployed component, document the product need, ownership, data boundaries, and expected operational cost.
