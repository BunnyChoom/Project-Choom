# Project Choom

Local, privacy-first companion AI with day-based memory, each day is a thread.

## The idea
Choom is a friend-style AI that runs entirely on your own machine.
It keeps continuity across days instead of forgetting every conversation.
It learns the user to help the user, not to sell their attention.

## Core principles
- Runs locally. Your data stays on your device.
- Transparent memory. You can see, edit, and delete everything Choom remembers.
- Opt-in only. Sharing data to improve Choom is off by default.

## How memory will work (planned)
- Each day is a thread. At the end of the day, Choom writes a short summary.
- Importance is scored using:
  - User flags, including natural phrases ("you're not gonna believe this")
  - Category (people, projects, preferences)
  - Recency, so old memories fade unless refreshed
  - Repetition across days

## Security notes (planned)
- Memory poisoning: trigger phrases can be abused if outside text reaches Choom.
  Defending against this is part of the project.

## Status
Idea stage. No code yet.
