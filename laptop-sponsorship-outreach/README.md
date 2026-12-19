# Laptop Sponsorship Outreach

A structured, evidence-led project to identify legitimate organizations that may offer educational laptop grants, device donations, refurbished-device programs, or direct student sponsorship.

## Applicant requirements (working target)
- CPU: Intel Core i5 12th Gen or newer, or equivalent/better
- RAM: 16 GB minimum
- Storage: 512 GB SSD minimum
- Acceptable alternatives: equivalent AMD Ryzen 5/7 or Apple Silicon only where performance and support needs are comparable
- Preferred outcome: laptop donation; alternative: documented education grant or partial financial support

## Operating rules
1. Research targets from official company, foundation, CSR, education, community, or authorized retailer sources.
2. Record one row per distinct legal organization or genuinely separate branch/program. Do not create duplicate contacts for the same organization merely to inflate the count.
3. Prefer published sponsorship, donation, CSR, education, or contact channels. Do not guess email addresses.
4. Record source URLs and the date checked for every target.
5. Personalize each proposal using verified facts about the organization and the applicant's truthful, user-approved profile only.
6. Keep outreach low-volume, relevant, respectful, and compliant with applicable law and provider policies. Do not automate indiscriminate bulk sending.
7. Drafts may be prepared in batches of 50–100, but sending requires the user's review and explicit approval for the relevant batch.
8. Honor no-contact requests immediately. Never contact a target again after an opt-out or rejection unless they invite follow-up.
9. Never include bank/account details in an initial request. Share payment details only after independently verifying a legitimate grant process and the recipient's identity.
10. Never pay application, delivery, customs, processing, or verification fees to claim a supposed free laptop without independent verification.

## Batch workflow
- Research and qualify 50–100 targets.
- Deduplicate against the master tracker using normalized organization name + official domain + branch/program.
- Verify the correct public contact channel.
- Prepare individualized drafts and a source note.
- Review all drafts; user approves each batch before any sending.
- Track sent date, response, follow-up permission, outcome, and next action.
- Stop or reduce outreach if deliverability, complaints, or policy concerns arise.

## Status values
`DISCOVERED`, `QUALIFIED`, `DRAFTED`, `APPROVED`, `SENT`, `REPLIED`, `FOLLOW_UP_ALLOWED`, `DECLINED`, `OPTED_OUT`, `SUCCESSFUL`, `INVALID`

## Applicant information still required
Do not invent any of the following. Obtain the user's confirmation before inserting into a proposal:
- Full name and preferred signature
- Current education/course and institution
- Intended laptop use and learning goals
- Verifiable portfolio, project, or profile links
- Existing device limitations (only if the user wants to disclose them)
- Country/city for eligibility and delivery checks
- Whether partial funding is acceptable and any safe payment method preference

## Folder map
- `MASTER_TRACKER.csv`: canonical deduplicated target database
- `BATCHES/`: batch manifests and research notes
- `DRAFTS/`: individualized draft messages (no sending credentials)
- `REPLIES/`: response summaries and next steps, with sensitive details minimized
- `POLICY_AND_SOURCES.md`: compliance and source-quality notes

## Important limitation
A 10,000-target goal is a research ceiling, not a promise that 10,000 suitable or contactable sponsors exist. Prioritize fit and legitimate application pathways over volume.
