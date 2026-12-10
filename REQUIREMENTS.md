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

## Release acceptance scenario

Using example data, save a role, add a second opening at the same company, and record an application already in progress. Move it to Interviewing, log two rounds in different time zones, and complete a follow-up from the overview. Reopen the tracker, find the record by company and stage, and verify the history and export. Archive the role and verify it can be found again.

## Decisions for scope review

- Should the first release run on one device or sync across devices? This determines the storage and sign-in requirements.
- Are in-app due dates enough for launch, or do reminders need to reach the seeker through email, push, or a calendar?
- Does launch need import from an existing spreadsheet? Which fields and stages need to come across?
- Which stages and optional fields match how the first users actually track applications?

## Later product and service candidates

- **Application capture** to save postings from a browser or job board.
- **Interview workspace** for structured preparation and debriefs.
- **Search analytics** for response rates, stage conversion, and source performance.
- **Coaching and accountability** with seeker-controlled sharing.

## Architecture direction

The suite may span multiple repositories and distributed components as it grows. Keep product requirements and cross-repository decisions in this repository. Before introducing a new repository or independently deployed component, document the product need, ownership, data boundaries, and expected operational cost.
