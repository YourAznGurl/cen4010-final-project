# MatterTrace
 
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
 
MatterTrace is a final project prototype for a personal-injury law office. Records arrive from different sources, and staff need to know where each timeline entry came from and who checked it. MatterTrace suggests entries from sample text, flags possible conflicts, and lets staff review the timeline before the assigned attorney approves it.
 
- [GitHub repository](https://github.com/YourAznGurl/cen4010-final-project)
- [MatterTrace PDF (Solution Design Report)](https://github.com/YourAznGurl/cen4010-final-project/blob/main/MatterTrace_Solution_Design_Report.pdf)
 
## Contents
 
[Demo](#demo) · [Features](#features) · [Architecture](#architecture) · [Run locally](#run-locally) · [Configuration](#configuration) · [Try the approval workflow](#try-the-approval-workflow) · [How it works](#how-it-works) · [Testing](#testing) · [Project layout](#project-layout) · [Limits and AI assistance](#limits-and-ai-assistance) · [Next steps](#next-steps) · [Contributing and license](#contributing-and-license)
 
## Demo
 
![MatterTrace demo showing review, escalation, and timeline approval](./MatterTrace.gif)
 
## Features
 
- Suggests timeline entries from sample text, each with a source ID, the source sentence, and a label (Client said, From a document, Checked by a person, Mismatch or unclear).
- Holds documents that have no case, and flags duplicate and unreadable documents.
- Flags entries that disagree on the amount for the same date, and lists records that are mentioned but missing.
- Lets a paralegal approve, fix, reject, or mark an entry unclear. Only a person can mark an entry "Checked by a person".
- Sends mismatches, court or deadline mentions, and unclear entries to an attorney queue. Only the attorney can approve the timeline.
- Shows the timeline as Draft until approved, and keeps an activity log of recorded actions.
 
## Architecture
 
![MatterTrace architecture following the course's Document Intelligence pipeline](architecture.png)
 
MatterTrace follows the course's **Document Intelligence** architecture in one Flask app. The table in [How it works](#how-it-works) maps each element of the pipeline to the code.
 
## Run locally
 
Use Python 3.10 or newer:
 
```bash
git clone https://github.com/YourAznGurl/cen4010-final-project.git
cd cen4010-final-project
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m app.main
```
 
On Windows PowerShell, activate the environment with `.\.venv\Scripts\Activate.ps1` after creating it.
 
Open [MatterTrace](http://127.0.0.1:5000). The synthetic case **Doe v. Acme Trucking Co.** loads automatically. Restarting the app resets the case.
 
## Configuration
 
No configuration is needed. The app uses no API keys, environment variables, database, or external services. It runs at `http://127.0.0.1:5000`, keeps all data in memory, and stops with `Ctrl+C`. Dependencies are listed in `requirements.txt`.
 
## Try the approval workflow
 
1. Log in as `dana_intake` and click **Needs a Case** to see the unassigned fax.
2. Log out and log in as `pat_paralegal`. Click **Cases → Open**. Look for the duplicate, unreadable documents, and missing-record notices.
3. Click **Approve** on the client's **$1,200** statement. It moves to **Checked entries**. Click **Approve** on a **Mismatch or unclear** suggestion to send it to the attorney queue. Review the remaining suggestions.
4. Log out and log in as `alex_attorney`. Open the case and click **Approve Timeline** before resolving the queue. The timeline stays Draft.
5. Open **Attorney Queue** and resolve each synthetic item. Return to the case and click **Approve Timeline → Export Timeline**. After the queue is clear and every included entry is checked, the export shows **Approved by attorney**.
 
**Ask MatterTrace** directs users to an attorney when it recognizes a legal-advice request. It gives a general scope reply to other questions. The **Activity Log** shows recorded actions and their details when available.
 
## How it works
 
| Course element | What MatterTrace uses |
| --- | --- |
| API / CLI Ingestion | Flask form for pasted text and case assignment |
| Document Store | In-memory text and document metadata |
| GenAI Extraction Service | Fixed rules in `app/extraction.py` |
| Knowledge / Fact Store | In-memory timeline entries, source IDs, source sentences, and review status |
| Human Review Workbench | Review page for checking, correcting, rejecting, or escalating suggestions |
| GenAI Report Service | HTML timeline export with review labels and source IDs |
| Authorized Reviewer / Decision Maker | Assigned attorney who resolves queued items and approves the timeline |
 
The extractor proposes entries. Staff make review decisions. Processing new eligible evidence or changing an entry's review clears the prior timeline approval.
 
## Testing
 
```bash
python -m pytest -q tests
```
 
All **33 tests** passed locally after the approval fix. The suite mainly checks store and extraction rules. A separate browser check showed that six unchecked entries blocked approval even with an empty queue. After all six were checked and the queue was clear, the attorney approved the timeline and the export displayed the approved status.
 
## Project layout
 
| Path | Contents |
| --- | --- |
| `app/` | Flask app: routes, in-memory store, extraction rules, HTML templates, demo data |
| `tests/` | pytest suite |
| `architecture.png` | Architecture diagram |
| `MatterTrace_Solution_Design_Report.pdf` | Solution Design Report |
| `MatterTrace.gif` | Animated demo |
| `LICENSE`, `CONTRIBUTING.md` | License and contribution notes |
 
## Limits and AI assistance
 
- The demo uses synthetic text, a role picker, and in-memory storage. Use synthetic data. The app makes no external model calls.
- The export displays source IDs. Clickable source navigation is future work.
- Mismatch detection compares amounts on the same date string. Reopening individual entries when new evidence contradicts them remains future work.
- Extraction accuracy, timing, and label comprehension have yet to be formally measured. The project uses the instructor's law-office scenario. No stakeholder interviews were conducted.
 
Claude helped draft the architecture, code, tests, and documentation. ChatGPT helped audit the code, verify the approval behavior, and revise the project materials. The Solution Design Report explains the results and remaining limitations.
 
## Next steps
 
- Replace the rule-based extractor with a language model that only suggests entries and cites its sources.
- Add clickable source navigation and per-entry "needs a second look" flags when new evidence contradicts an entry.
- Compare people and descriptions, not only amounts, when looking for conflicts.
- Add real login and a database before any real data is used.
- Measure extraction accuracy and speed, and test label comprehension with real users.
 
## Contributing and license
 
See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to run the tests and what to check before changing the review rules. The project is released under the license in [LICENSE](./LICENSE).
 
## Author
 
Ena Tarumi  
Z23664744
 
