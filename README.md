# ParentsPad Second Brain — Showcase

An always-listening second brain built around the **Galaxy Watch** you already wear. It captures conversations, hands the audio to the phone, and turns the day into **searchable transcripts, summaries, action items and memories**.

## The problem
Important details from meetings, calls and conversations get lost. Wearable recorders exist, but they mean extra hardware and send data to someone else's cloud.

## Intent and vision
- Always on while worn, one-tap mute, auto-pause off the wrist
- Battery-smart: voice detection on the watch and batched transfers
- **Local-first:** transcription and AI summaries run on a home server with open models. Nothing leaves home by default.
- Your AI, your choice: cloud models only if turned on per feature
- Notes land where Steven takes notes: an Obsidian vault, synced to the home NAS
- Call cliff-notes from the phone's own call recordings

## Status
As of 4 December 2026, this is past "app code starts next." The private source now includes Watch and phone app work, notes and vault handling, and related services, along with the original research and plan documents. Phase 0/1 acceptance work continues; this is not a finished product. This showcase does not include source code.

## Architecture
```mermaid
flowchart LR
  Watch[Wear OS app] -->|batched audio| Phone[Android phone]
  Phone --> Home[Home server: Whisper + local LLM + vector store]
  Home --> Vault[Obsidian vault] --> NAS[Home NAS]
```

## Tech stack
Kotlin (Wear OS and Android), faster-whisper, Ollama with Gemma, local vector store, Obsidian, Syncthing.

## Roadmap
Phase 1 capture and transcription, then summaries and action items, then To Do and OneNote integration.

---
**Source code is private.** This showcase describes the project and is updated as it progresses.
