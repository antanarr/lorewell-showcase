# Lorewell

**[lorewell.org](https://lorewell.org)** · a private vault for the judgment people learn on the job, with question answering that cites it

I designed and built Lorewell end to end. The code is private; what follows covers how it works and how I evaluate it.

![Lorewell home page](images/home.png)

## The problem

Most of what experienced people know never gets written down: why a technician escalates one fault and not another, or when a founder walks away from a discounted deal. A general AI assistant can't answer from that knowledge because it doesn't exist anywhere. Lorewell captures it in the person's own words and makes it answerable later, while keeping it private until they choose to share it.

## How it works

**Capture.** Someone speaks or types one lesson, called a Spark. Lorewell transcribes the recording, runs it through a moderation check, and drafts a titled, searchable card that the person reviews and edits before saving. For bigger decisions, a guided interview asks what they noticed, why they made the call and when they'd do it differently. Each question builds on the answers already saved, and coverage tracks examples, decisions, warning signs and exceptions.

**Evidence before approval.** An interview becomes a draft decision guide plus the Sparks it draws on. Every claim in the draft links to the answer that supports it, and Lorewell checks the quoted words against that answer and keeps the original wording. Nothing enters the vault until the person approves it.

**Ask.** A person can later ask their vault a question. The answer cites the Sparks it used, with a link to the original words. If the vault doesn't cover the question, Lorewell says so instead of answering from general knowledge.

**Teams.** An organization can share approved guides with a workspace. Teammates can ask questions and see which guide version an answer came from, and questions the guide can't answer go back to the expert. The expert's full interviews and private vault stay private.

```mermaid
flowchart LR
  Voice[Voice or text] --> T[Transcription if spoken]
  T --> M[Risk screening]
  M --> D[Draft Spark or guide<br/>claims linked to answers]
  D --> R{Owner reviews}
  R -->|approves| V[(Private vault)]
  R -->|edits| D
  V --> E[Embeddings]
  Q[Question] --> S[Retrieve sources<br/>semantic plus keyword]
  E --> S
  S -->|sources clear relevance bar| A[Answer citing<br/>up to 3 Sparks]
  S -->|nothing relevant| N["Your vault doesn't cover this yet."]
```

## Grounding and refusal

Ask retrieves candidate Sparks by embedding distance, merged with keyword-scored matches. A source has to clear a fixed relevance threshold before the model sees it, and at most three sources go into an answer. When none clears the bar, Ask returns a fixed not-covered response. For a tool built on what one person learned, a confident answer that didn't come from their vault is worse than no answer.

## Evaluation

The grounding logic has an offline evaluation that runs without network calls or real user data.

| Evaluation | Cases | Result |
| --- | ---: | ---: |
| Ask: refusal recall | 10 out-of-scope questions | 100% |
| Ask: refusal precision | 20 questions | 100% |
| Ask: correct source selected | 10 answerable questions | 100% |
| Vector discovery: Recall@3 | synthetic public examples | 1.00 |

The out-of-scope set includes questions a vault of personal lessons shouldn't try to answer, such as tenant law, tax entity choice, surgery recovery and immigration. The evaluation fails if refusal recall drops below 90%. Vector discovery across public Sparks stays switched off until its relevance and cost evidence passes on production indexes.

## Privacy and cost controls

- **Private by default.** Each Spark is private, shared with trusted contacts, unlisted, public under a name, or public anonymously, and the owner chooses. Firestore and Storage security rules have their own emulator test suite that checks allow and deny paths for owners, strangers, shared recipients, signed-out visitors and admins.
- **Live smoke test.** An end-to-end Playwright run against lorewell.org signs up a test account, captures private Sparks, confirms they stay off public pages, publishes named and anonymous Sparks, checks public search for identity leaks, and cleans up after itself.
- **AI cost ledger.** Model calls are recorded with its feature, model, tokens, audio seconds and estimated cost, and a model the price table doesn't recognize is logged as unknown rather than given an invented cost.

## Stack

TypeScript, Next.js App Router, Tailwind CSS · Firebase Auth, Firestore, Storage, Cloud Functions, App Check · OpenAI Responses, Moderation, Transcription and Embeddings APIs · Stripe · Vitest, Playwright · Google Cloud Run

---

Built by [Anthony Anarr, DMSc, PA](https://github.com/antanarr)
