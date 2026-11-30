# Meeting Summarizer & Plan of Action Generator

> Turn meeting recordings into concise summaries and clear, owned next steps — with minimal manual work.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![OpenAI Whisper](https://img.shields.io/badge/OpenAI-Whisper-412991.svg)](https://openai.com/research/whisper)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4629.svg)](https://streamlit.io)
[![Microsoft Graph](https://img.shields.io/badge/Source-Microsoft%20Graph-0078D4.svg)](https://developer.microsoft.com/graph)

---

## Overview

Meeting decisions and follow-ups are easy to lose in long recordings and unfinished notes. This project automates the path from **recording → transcript → summary → action plan → delivery**, so attendees leave with a short, actionable record of what was decided and who owns what.

The prototype was built around Microsoft Teams recordings, OpenAI Whisper, and an LLM-generated plan of action, and was presented at **Infosys Springboard Summit 2024**.

## Features

- **Recording ingestion** — lists and downloads session recordings from a Microsoft 365 `Recordings` folder via Microsoft Graph.
- **Transcription** — extracts audio with `ffmpeg` and transcribes it with OpenAI Whisper.
- **Summarization** — produces topic, meeting type, category, related field, and a concise summary.
- **Action planning** — generates a short, prioritized plan of action with at most five points.
- **Delivery** — emails an HTML-formatted summary and plan to a configurable recipient list.
- **Local capture companion** — a related Chrome extension records Google Meet video and exports Meet captions as `.vtt` without uploading audio: [`google-meet-recorder-video-vtt`](https://github.com/Jassu78/google-meet-recorder-video-vtt).

## How it works

```mermaid
flowchart LR
    A[Meeting recording] --> B[Graph API / local capture]
    B --> C[ffmpeg: audio extraction]
    C --> D[Whisper: transcript]
    D --> E[LLM: summary + action items]
    E --> F[Streamlit review]
    F --> G[Email notification]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| UI | Streamlit |
| Recording source | Microsoft Graph (OneDrive / SharePoint), Google Meet captions |
| Audio processing | `ffmpeg`, OpenAI Whisper |
| Language model | OpenAI API |
| Notification | SMTP with HTML email |
| Configuration | Environment variables / secret manager |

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

## Screenshots

| Interface | Generated email |
| :---: | :---: |
| ![Streamlit interface](https://github.com/user-attachments/assets/77329fba-4bb1-4d59-ba7e-3c0191976501) | ![Output email](https://github.com/user-attachments/assets/42acb2a0-4422-4698-b2a8-107b22346af6) |

## Contact

For questions or collaboration: **jaswanthjogi7815@gmail.com**

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.
