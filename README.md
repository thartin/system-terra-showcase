# ⟁ System: Terra

**Your real life is the game.** System: Terra is a life-gamification RPG for iPhone and Android in which lifts become Strength, miles become Endurance, books become Wisdom and real credentials become Skills. What you actually do decides how you fare when you duel, explore the wilds and meet other players.

By **Adam Hatefi** · [Owrang Studios](https://owrang.io/studios/) · In private beta: [terra.owrang.io](https://terra.owrang.io/) · [Join the beta](https://terra.owrang.io/beta/)

> This showcase repository describes the game and how it is built, although the source code itself is private and is not included here.

---

## What it is

Whereas most fitness and habit apps hand out points for showing up, Terra turns the evidence of your real life (workouts, runs, reading time, puzzles solved, places visited, certificates earned) into a character that other players can meet, challenge and team up with.

Terra is AI-native: Claude gives the world its voice, greeting you each morning, naming your techniques, narrating your battles, reading the screenshots you submit as evidence and writing a monthly chronicle of who you are becoming. Although the AI does all of that, it does not decide any number in the game.

> The Golden Rule: the AI names, narrates and proposes. The database owns every number, every state change and every award.

## The game

- Five stats (Strength, Speed, Endurance, Intelligence and Wisdom) are each graded F to S and computed from what you actually did: your lifts (or bodyweight training, for anyone without a gym), a sprint time, a long run or swim, a timed puzzle and your reading hours.
- Players can take an optional trial that sorts them into one of sixteen classes, which is written once. Although your class does not change any of your numbers, it changes how your abilities appear in the story the game writes about you.
- Certificates and qualifications become skills, each with a depth assessed from the evidence behind it.
- Quests include daily trials and adventures that use the real world as content (trails, water, escape rooms and gatherings near you), which players complete by checking in on location. The System also adds upcoming festivals and conventions near each player months ahead, while players can forge quests of their own and publish them for others.
- Players challenge one another in classic duels or in turn-based duels that use techniques the AI forges for each character, with the outcome computed from both players' real stats.
- The social side includes friends, chat, parties, hangouts and events, along with profile privacy controls, blocking and reporting.
- You also have your own thread with the System, a running conversation with the game itself that remembers what you have done.

## How it works

```mermaid
flowchart LR
  L["Real life<br/>health data, reading,<br/>puzzles, screenshots,<br/>credentials"] --> V["Evidence checks"]
  V --> DB[("Database<br/>owns every number:<br/>stats, XP, ranks,<br/>duel results")]
  AI["Claude<br/>names, narrates,<br/>reads, proposes"] --> G["Server-side limits<br/>clamps · allow-lists · quotas"]
  G --> DB
  DB --> APP["The app<br/>character, quests,<br/>duels, social"]
  AI --> APP
```

Everything the AI produces passes through server-side limits (allowed values, caps and quotas) before it can touch the game's state. The game's math is written in three places (on the phone, in the server functions and in the database), with an automated check confirming that all three agree, although the database's copy is the one that counts.

## Built with

| Layer | Tools |
|---|---|
| App | Expo and React Native, TypeScript (strict), expo-router, Reanimated |
| State | Zustand, TanStack Query |
| Backend | Supabase: Postgres, Auth, Storage, Realtime, PostGIS, scheduled jobs, edge functions |
| AI | Anthropic's Claude for text and vision; OpenAI image models for portraits and artwork, and OpenAI's moderation check for reported content |
| Device | Apple HealthKit and Android Health Connect, maps, a native Android module for reading time |
| Payments | App Store and Google Play subscriptions through RevenueCat |
| Phone verification | Twilio Verify |

## How it is kept trustworthy

- The AI cannot touch the score, because its output does not contain any XP value; where an AI judgment does feed a number, the database bounds it.
- The stat formulas are mirrored on the phone, the server and the database, while an automated check fails if the copies ever disagree.
- Every database change is a new numbered step that leaves earlier history untouched, rehearsed locally first and built to check itself when it is applied.
- Safety is built in through reporting and blocking, moderation of reported words and pictures, age gates on adult features, and published privacy, child-safety and account-deletion pages.
- Terra is built with Claude Code under a written specification and process, with automated guards and an independent review at every phase.

## Where it stands (December 2026)

Terra is in private beta in the United States, on iPhone (TestFlight) and Android (Google Play testing). Its core game is live (characters, stats, quests, duels, social and the AI "Living System"), with new features shipping to testers in regular updates.

---

### About this repository

This repository does not contain any of the source code for System: Terra, whose name, game and code are proprietary.
Copyright © 2026 Owrang Studios Inc. All rights reserved.
Questions about the game can be sent through the contact page at [owrang.io/contact](https://owrang.io/contact/).
