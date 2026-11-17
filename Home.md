# SEED Resort Concierge Wiki

## Overview

SEED Resort Concierge is a full-stack AI concierge application for a resort brand called SEED Resort. It allows guests to interact with Aria, a digital concierge, through a polished streaming chat experience without creating an account. Guests can also sign in to save and revisit their conversations.

The project emphasizes a low-friction first interaction:
- guests can start chatting immediately
- signed-in users can maintain persistent conversation history
- the experience remains polished and responsive

This repository is a TypeScript monorepo that includes a frontend, backend, shared libraries, database logic, and AI integrations.

---

## Project Description

From the repository:

> A full-stack AI concierge for SEED Resort. Guests can ask Aria for help in a polished, streaming chat experience—without an account—or sign in to keep their conversations and return to them later.

That description highlights two major product goals:
1. Make the first interaction effortless
2. Preserve continuity for users who want personalized saved history

---

## Product Experience

### Features
- Real-time streaming chat with Aria
- Guest access without sign-in
- Saved conversation history for authenticated users
- Welcome prompts and quick action suggestions
- Search, rename, and delete chat history
- Markdown-rendered assistant responses
- Copyable answer content and timestamps
- Premium dark resort-inspired UI

### Product principle
> Remove friction for the first question, then deepen the value over time.

This principle informs both UX and system design.

---

## Architecture

```mermaid
flowchart LR
    Guest[Guest or signed-in user] --> Web[React + Vite web app]
    Web -->|Guest streaming request| GuestAPI[Express API · guest chat]
    Web -->|Authenticated chat and history| ChatAPI[Express API · conversations]
    ChatAPI --> Auth[Auth/session middleware]
    ChatAPI --> DB[(PostgreSQL · Drizzle ORM)]
    GuestAPI --> AI[OpenAI-compatible integration]
    ChatAPI --> AI
    Spec[OpenAPI contract] --> Gen[Orval code generation]
    Gen --> Hooks[React Query client hooks]
    Gen --> Schemas[Zod schemas]
    Hooks --> Web
    Schemas --> ChatAPI