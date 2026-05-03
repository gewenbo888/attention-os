# Attention OS · 注意力操作系统

A system to measure and control human attention. Five interactive modules treat attention as the budget it is — track where it goes, find the leaks, run focus sessions, measure cognitive load, get AI guidance.

## Modules

1. **Attention Tracking** — 7-category donut chart with hourly timeline bar (deep work · shallow work · communication · social media · content · transit · rest)
2. **Distraction Map** — 12 attention leaks (notifications, tabs, infinite feed, meetings, context switching, email, multitasking, phone, sleep, sugar, noise, worry) with severity, time toll, and the single intervention that closes each
3. **Focus Engine** — live timer with 4 methods (Pomodoro · 90-min Ultradian · Deep Work block · Flowtime). Animated progress ring + clock + session counter + start/reset/skip controls
4. **Cognitive Load Model** — Sweller's 3-component model + sleep-debt + grind-time → live needle gauge from 0-100 with verdict and likely symptoms
5. **AI Guidance** — pick time of day / energy / recent task / available time → get a specific recommendation with rationale and 3 concrete actions

## Features

- **Bilingual EN ↔ 中文** instant toggle, localStorage-persisted
- **Working timer** runs at 1 Hz with progress ring animation
- **Live SVG gauge** in cognitive load module with smooth needle transition
- **Procedural recommendation engine** in AI guidance covers 6 distinct contexts
- **Bilingual injection done correctly** from start

## Stack

Plain HTML + CSS + vanilla JS — single-file, zero build, Vercel static hosting. Instrument Serif display + IBM Plex Sans + JetBrains Mono.

## Links

- **Live:** [attention.psyverse.fun](https://attention.psyverse.fun)
- **Vercel:** [attention-os.vercel.app](https://attention-os.vercel.app)
- **GitHub:** [github.com/gewenbo888/attention-os](https://github.com/gewenbo888/attention-os)

## About

Part of the [Psyverse](https://psyverse.fun) portfolio by [Gewenbo](https://psyverse.fun) — a constellation of bilingual instruments for thinking at planetary scale.
