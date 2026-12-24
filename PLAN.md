# BNL-NSB Command — Execution Plan (Approved Architecture)

> Full-stack, dark-mode Next.js (App Router) + TypeScript + Tailwind CSS v3.4 web application for training High School competitors for the **DOE National Science Bowl — Long Island Regional at Brookhaven National Laboratory (BNL)**.

## Milestone Split

- **Current Run (Milestone 1):** Phases 1, 2, and 3 complete + Phase 4 clean route shells (`/study`, `/study/[subject]`, `/study/diagrams`), fully compiling and playable.
- **Follow-Up Chats (Milestone 2 — Phase 4):** Author all 47 textbook-grade Study Guide modules across 6 subjects and all 12 custom interactive inline SVG diagrams inside the established shells and schemas.

---

## Core Architectural Decisions & Official NSB Rules

1. **Official HS NSB Rule Engine (`src/lib/engine/ruleEngine.ts`):**
   - **6 Categories:** Biology, Chemistry, Earth & Space Science, Energy, Mathematics, Physics.
   - **Formats:** Multiple Choice (`W`, `X`, `Y`, `Z` strictly — never A/B/C/D) and Short Answer with fuzzy grading + explicit `doNotAccept[]` precedence over `accept[]`, plus `[read as: ...]` pronunciation metadata.
   - **Match Format:** 23 Toss-Up/Bonus pairs; two 8-minute halves + skippable 2-minute halftime (any question started before 0:00 finishes to completion); 5-Question Tiebreaker mode (5 Toss-Ups, no Bonuses).
   - **Separated Timers:**
     - **Post-Read Buzz Window:** `5.0s` (`5000 ms`) after TTS finishes reading a Toss-Up.
     - **Post-Buzz Response Window:** `2.5s` (`2500 ms`) once a player buzzes in (interrupt or post-read) to start/submit an answer.
     - **Bonus Timer:** `20.0s` (`20000 ms`) with audible + visual `"5 SECONDS"` warning at `15.0s` elapsed.
   - **Interrupt Rule (Full Re-Read):**
     - Mid-read buzz halts TTS immediately.
     - Wrong answer or 2.5s response timeout awards **+4 penalty points** to the opposing team, locks out the interrupting team, and transitions to **`RE_READING_FULL_TOSSUP_OPPONENT`**, re-reading the **ENTIRE toss-up from word 1** for the opposing team followed by a 5.0s buzz window.
     - Post-read wrong answer / timeout gives **0 penalty**, locks out the buzzing team, and passes to the opposing team.

2. **Brookhaven Rounds 1–17 Ladder & Seed Bank:**
   - **Phase 1 — Morning Round Robin (`Rounds 1–8`):** Emerald/Blue (`Early Regional`)
   - **Phase 2 — Afternoon Double Elimination (`Rounds 9–12`):** Amber (`BNL Double-Elim`)
   - **Phase 3 — Brookhaven Semifinals & Finals (`Rounds 13–17`):** Crimson/Gold (`BNL Finals / Nationals-Tier`)
   - **Phase 4 — Official Tiebreaker (`5-Q Sudden Death`):** Purple
   - **Built-In Seed Bank:** 12 high-rigor HS NSB Toss-Up/Bonus pairs (2 per subject spanning Rounds 1–8, 9–12, and 13–17) + 3 Tiebreaker Toss-Ups, ready to play out of the box and seamlessly augmented by the Official DOE Sample Packet Bulk Importer (Sets 1–15+, Rounds 1–17).

3. **Full-Stack Multiplayer (`Practice With Others`):**
   - **Flexible Roster Builder:** `2v2`, `3v2`, `3v3`, `4v4`, `2v1`, `All Together (Co-op)`, plus custom asymmetric teams, Captain badges, and Subject Specialty tags.
   - **Dual Input Modes:**
     - **Local Shared-Keyboard Club Mode:** Zero-setup single-laptop play (`A/S/D/F` vs. `J/K/L/;`, customizable).
     - **Online 4-Letter Room Mode:** Next.js App Router `/api/rooms` + Server-Sent Events backed by a `globalThis`-anchored in-memory store (HMR-safe) with server-timestamp buzzer lockout, plus a drop-in Firebase Realtime DB adapter when `NEXT_PUBLIC_FIREBASE_DATABASE_URL` is configured.
   - **Live Moderator Console & Work All Together Co-op HUD.**

4. **Verification Gate:**
   - `npx vitest run` (rule engine, answer matcher, SM-2 scheduler, DOE regex parser, seed integrity)
   - `npx tsc --noEmit`
   - `npm run build`
