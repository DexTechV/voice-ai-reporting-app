# Voice AI Reporting App

An offline-first **React** web application designed around direct browser audio capture, automated speech-to-text transcription pipelines, resilient client-side persistence (`LocalForage`), and instant multi-format PDF report exports.

## Core Capabilities

- **Direct Audio Capture & Upload Pipeline**: Captures audio reliably on both desktop and mobile browsers, streaming binary payloads directly to transcription services without relying on fragile native speech APIs.
- **Offline-First Storage**: Persists drafts and session records locally using `LocalForage` backed by IndexedDB, syncing seamlessly with **Supabase**.
- **Automated PDF Generation**: Produces styled, printable reports directly in the browser via `jsPDF`, `jspdf-autotable`, and `html2canvas`.

## Tech Stack

- **Frontend**: React, Vite, Lucide Icons
- **Persistence & Backend**: LocalForage (IndexedDB), Supabase
- **Reporting**: `jsPDF`, `jspdf-autotable`, `html2canvas`

## Local Setup

```bash
git clone https://github.com/DexTechV/voice-ai-reporting-app.git
cd voice-ai-reporting-app
npm install
npm run dev
```

---

Built and maintained by [DexTechV](https://github.com/DexTechV).
