## Human-Centric Intelligent Email Workflow Framework (HCIEWF)
An Explainable AI and Human-in-the-Loop architecture for intelligent email processing.

HCIEWF analyses incoming Gmail messages with large language models and presents AI recommendations, with reasons, to the user for approval. No email is sent without the user's explicit approval.

## About
<!--Detailed Description about the project-->
The Human-Centric Intelligent Email Workflow Framework (HCIEWF) is an Explainable AI (XAI) driven Human-in-the-Loop (HITL) system for intelligent email processing. Email overload makes it hard to find important messages and write good replies, and fully autonomous AI assistants can send wrong or inappropriate replies without the user knowing why. HCIEWF addresses this by separating AI analysis from action. Incoming emails are fetched through the Gmail API, parsed, and analysed by four AI modules (summarization, classification, priority analysis, reply generation). A central Decision Engine combines their results into one Decision Envelope that is saved with a `PENDING` status. The user then reviews the summary, category, priority, reasoning, and suggested reply in a Streamlit dashboard and chooses to approve, reject, or save the draft. Every step is recorded in an audit log and decision timeline.

## Features
<!--List the features of the project as shown below-->
- Secure Gmail access using OAuth 2.0 and the Gmail API.
- Email summarization, classification, priority analysis, and AI reply generation.
- Explainable output: reasoning, reply rationale, and AI confidence estimate for every email.
- Central Decision Engine that produces a single Decision Envelope per email.
- Human-in-the-Loop approval: approve, reject, save draft, or create a Gmail draft.
- Validated workflow states: PENDING, DRAFT_SAVED, GMAIL_DRAFT_SAVED, APPROVED, SENT, REJECTED.
- SQLite database with audit log, decision timeline, and schema migration.
- Streamlit dashboard with filters by sender, category, status, and risk level.
- Telegram notifications for newly processed emails.
- Modular architecture that separates AI inference, workflow, persistence, and user interface.

## Requirements
<!--List the requirements of the project as shown below-->
* Operating System: Windows 10 or Ubuntu (any OS that supports Python 3).
* Development Environment: Python 3.x for the whole application.
* AI Platform: OpenRouter API key to access the large language models.
* Email Service: Gmail API with OAuth 2.0 credentials from Google Cloud Console.
* Database: SQLite (built into Python).
* User Interface: Streamlit for the approval dashboard.
* Notifications: Telegram Bot API (bot token and chat ID).
* Version Control: Git for code management.
* IDE: VSCode or any Python editor.
* Additional Dependencies: install everything listed in `requirements.txt` with `pip install -r requirements.txt`.

## System Architecture
<!--Embed the system architecture diagram as shown below-->
<img width="1024" height="559" alt="system-architecture" src="https://github.com/user-attachments/assets/db7a9125-4805-4e63-8085-c8a43430054e" />

#### Email Processing Pipeline
<img width="1024" height="559" alt="email-processing-pipeline" src="https://github.com/user-attachments/assets/3aac6913-63b7-40b0-ba71-7fb6eccef462" />

#### Decision Engine and Decision Envelope
<img width="1024" height="559" alt="decision-engine" src="https://github.com/user-attachments/assets/f3be5b74-5c6e-4ef5-b163-5f6c7ad6b5a6" />

#### Workflow State Machine
<img width="1024" height="559" alt="workflow-state-machine" src="https://github.com/user-attachments/assets/87e494b5-ee22-48a1-9f01-b0b7122fa963" />

#### Sequence Diagram
<img width="1024" height="559" alt="sequence-diagram" src="https://github.com/user-attachments/assets/113d6988-3240-4b78-95ee-0b47c2558d20" />

#### Database Schema
<img width="1024" height="559" alt="database-schema" src="https://github.com/user-attachments/assets/1657472b-113f-496f-85ef-e6e8a321b9e2" />

## Output
<!--Embed the Output picture at respective places as shown below as shown below-->
#### Output1 - Gmail Login and Email Fetching
The user signs in with Google (OAuth 2.0). The system fetches unread emails and parses the sender, subject, and body.
<img width="1200" height="700" alt="output1" src="https://github.com/user-attachments/assets/a570da91-aa0a-46c0-9e09-8a6b75389324" />

#### Output2 - Decision Envelope for a Processed Email
Each email is analysed and stored with status `PENDING`. Example of the fields produced (sample values):

| Field | Example value |
|---|---|
| Sender | `professor@example.com` |
| Subject | Project review schedule |
| Summary | Asks the student to confirm availability for Review 1 on Friday. |
| Category | Meeting / Scheduling |
| Priority | High |
| AI Confidence Estimate | 0.85 (model self-assessment, not a calibrated probability) |
| Suggested Tone | Polite and formal |
| Reasoning | Contains a deadline and a direct request for confirmation. |
| Draft Reply | Dear Sir, I confirm my availability for Friday... |
| Workflow Status | PENDING |
<img width="1200" height="700" alt="output2" src="https://github.com/user-attachments/assets/d3fab391-807e-4fdc-b67b-b6f17fb3fc70" />

#### Output3 - Approval Dashboard
The Streamlit dashboard lists all processed emails with filters for sender, category, workflow status, and risk level. The user can open any email to see the AI summary, priority, reasoning, and suggested reply.
<img width="1200" height="700" alt="output3" src="https://github.com/user-attachments/assets/67185ff7-f903-41b4-93a3-a9db43c981ca" />

#### Output4 - Reviewing and Editing the AI Reply
The user can edit the generated reply, then choose Approve, Reject, or Save Draft.
<img width="1200" height="700" alt="output4" src="https://github.com/user-attachments/assets/0b7c9818-f98b-4713-9a5e-4034300fa263" />

#### Output5 - Telegram Notification
A Telegram message tells the user that a new email is waiting for review, so they do not need to keep the dashboard open.
<img width="1200" height="700" alt="output5" src="https://github.com/user-attachments/assets/7f4c702f-8f46-4b4f-8743-a978459690e9" />

#### Output6 - Email Sent / Gmail Draft Saved
After approval the status changes to `APPROVED` then `SENT`. If the user chooses to save the draft, the reply appears in the Gmail Drafts folder with status `GMAIL_DRAFT_SAVED`.
<img width="1200" height="700" alt="output6" src="https://github.com/user-attachments/assets/435408ab-65e6-4a3a-8980-5e9b637bb9b1" />

#### Output7 - Audit Log and Decision Timeline
Every action is recorded in the database, for example (sample):
<img width="1200" height="700" alt="output7" src="https://github.com/user-attachments/assets/658db31c-6b91-480e-b618-7270d9b0cc3f" />


| Time | Actor | Event |
|---|---|---|
| 10:02 | AI | Decision Envelope created (PENDING) |
| 10:05 | User | Reply edited |
| 10:06 | User | Approved |
| 10:06 | System | Email sent (SENT) |


#### WORKFLOW OUTPUT

<img width="1024" height="559" alt="system-architecture" src="https://github.com/user-attachments/assets/db7a9125-4805-4e63-8085-c8a43430054e" />

<img width="1024" height="559" alt="email-processing-pipeline" src="https://github.com/user-attachments/assets/3aac6913-63b7-40b0-ba71-7fb6eccef462" />

<img width="1024" height="559" alt="decision-engine" src="https://github.com/user-attachments/assets/f3be5b74-5c6e-4ef5-b163-5f6c7ad6b5a6" />

<img width="1024" height="559" alt="workflow-state-machine" src="https://github.com/user-attachments/assets/87e494b5-ee22-48a1-9f01-b0b7122fa963" />

<img width="1024" height="559" alt="sequence-diagram" src="https://github.com/user-attachments/assets/113d6988-3240-4b78-95ee-0b47c2558d20" />

<img width="1024" height="559" alt="database-schema" src="https://github.com/user-attachments/assets/1657472b-113f-496f-85ef-e6e8a321b9e2" />

## How to Run
```bash
git clone https://github.com/Revanth-2717/Projectwork1.git
cd Projectwork1
pip install -r requirements.txt
# add your Gmail credentials file and a .env file with your API keys
# run the email processing script, then start the dashboard:
streamlit run <your dashboard file>.py
```

## Limitations
- Depends on external language models, so quality depends on prompts and model availability.
- Works with Gmail only.
- Not yet tested on public benchmark email datasets.

## Authors
Revanth P (212223040143), Department of CSE, Saveetha Engineering College
