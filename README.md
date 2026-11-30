# Meeting Summarizer & Plan of Action Generator

> Turn meeting recordings into concise summaries and clear, owned next steps — with minimal manual work.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status: Prototype](https://img.shields.io/badge/status-prototype-yellow.svg)](#project-status)
[![Privacy: Local-first option](https://img.shields.io/badge/privacy-local--first-green.svg)](#security--privacy)

---

## Overview

Meeting decisions and follow-ups are easy to lose in long recordings and unfinished notes. This project automates the path from **recording → transcript → summary → action plan → delivery**, so attendees leave with a short, actionable record of what was decided and who owns what.

The original prototype (May 2024) was built as an internship project around Microsoft Teams recordings, OpenAI Whisper, and an LLM-generated plan of action. It was presented at **Infosys Springboard Summit 2024**.

## Project status

> [!NOTE]
> The current default branch intentionally contains documentation only. The working prototype was archived as a ZIP in commit [`2cf2f35a`](https://github.com/Jassu78/Meeting-Summarizer-and-Plan-of-Action-Generator/commit/2cf2f35a) and is being migrated into a maintained, credential-safe implementation. See [Roadmap](#roadmap) for the current focus.

Screenshots from the working prototype:

| Interface | Generated email |
| :---: | :---: |
| ![Streamlit interface](https://github.com/user-attachments/assets/77329fba-4bb1-4d59-ba7e-3c0191976501) | ![Output email](https://github.com/user-attachments/assets/42acb2a0-4422-4698-b2a8-107b22346af6) |

## What it does

- **Recording ingestion** — lists and downloads session recordings from a Microsoft 365 `Recordings` folder via Microsoft Graph.
- **Transcription** — extracts audio with `ffmpeg` and transcribes it with OpenAI Whisper.
- **Summarization** — produces topic, meeting type, category, related field, and a concise summary.
- **Action planning** — generates a short, prioritized plan of action with at most five points.
- **Delivery** — emails an HTML-formatted summary and plan to a configurable recipient list.
- **Local capture companion** — a related Chrome extension records Google Meet video and exports Meet captions as `.vtt` without uploading audio: [`google-meet-recorder-video-vtt`](https://github.com/Jassu78/google-meet-recorder-video-vtt).

## Pipeline

```mermaid
flowchart LR
    A[Meeting recording] --> B[Graph API / local capture]
    B --> C[ffmpeg: audio extraction]
    C --> D[Whisper: transcript]
    D --> E[LLM: summary + action items]
    E --> F[Streamlit review]
    F --> G[Email / team notification]
```

## Target stack

| Layer | Technology |
| --- | --- |
| UI | Streamlit |
| Recording source | Microsoft Graph (OneDrive / SharePoint), Google Meet captions |
| Audio processing | `ffmpeg`, OpenAI Whisper |
| Language model | OpenAI API (planned: pluggable providers + structured output) |
| Notification | SMTP with HTML email (planned: Teams/Slack/Telegram webhooks) |
| Configuration | Environment variables / secret manager — never source-controlled |

## Example output

```text
Topic of Meeting: Q3 Delivery Review
Meeting Type: Weekly status
Category: Internal / Engineering
Related Field: Platform

Summary:
The team reviewed delivery milestones and agreed to move the release candidate
to staging by Thursday. Two blockers remain: pending authentication review and
an unresolved data migration ticket.

Plan of Action:
1. Complete the authentication review — Owner: Security — Due: Wednesday
2. Move the release candidate to staging — Owner: DevOps — Due: Thursday
3. Follow up on the migration ticket — Owner: Platform — Due: Friday
```

## Security & privacy

Meeting recordings can contain sensitive personal and business data. The migrated implementation follows these rules:

- **No credentials in source.** API keys, client secrets, tenant IDs, and mailbox passwords belong in environment variables or a secret manager. Any credentials embedded in the archived prototype should be considered compromised and rotated.
- **Least privilege.** Microsoft Graph access is scoped to the specific recordings required, with organization consent reviewed before deployment.
- **Explicit delivery.** Recipients are supplied deliberately at review time; no automatic bulk sends.
- **Local-first option.** The Meet companion extension keeps video and captions on the user's machine.
- **Retention.** Temporary audio and downloaded recordings are removed after processing.

## Roadmap

- [x] Prototype: Graph recording retrieval, Whisper transcription, LLM summary/plan, email delivery
- [ ] Restore prototype source into a maintained branch with dependency pinning
- [ ] Replace hardcoded credentials with environment-based configuration
- [ ] Migrate to the current OpenAI API with typed/structured extraction (`summary`, `decisions`, `action_items[]`)
- [ ] Add transcript chunking for long meetings and citation-backed action items
- [ ] Add deduplication so the same action item is never sent twice
- [ ] Add automated tests, CI, and containerized setup
- [ ] Add Teams/Slack notification adapters and an action-item tracker integration

## Getting the archived prototype

The prototype ZIP is still reachable through Git history:

```bash
git show 2cf2f35a:Meeting-Summarizer-and-plan-of-action-generator-using-NLP_May_2024-Jaswanth_Jogi.zip > prototype.zip
python -m zipfile -e prototype.zip prototype/
```

> [!WARNING]
> The archived code contains embedded credentials and uses a deprecated OpenAI SDK. Use it as a reference for workflow and prompts only — do not run it as-is or reuse any keys found in it.

## Contributing

Contributions are welcome. Please open an issue describing the change, keep pull requests focused, and never commit secrets, real meeting data, or customer identifiers. Match the style of the migrated implementation and include tests where practical.

## Contact

For questions or collaboration: **jaswanthjogi7815@gmail.com**

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.
