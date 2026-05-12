# 🚑 PIO DURAN EMS NCII Training Platform

> A comprehensive, offline-capable Progressive Web App for preparing for the TESDA Emergency Medical Services National Certificate II (NCII) competency assessment in the Philippines.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss)
![PWA](https://img.shields.io/badge/PWA-Ready-purple)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Application Sections](#-application-sections)
- [Learning Roadmap Modules](#-learning-roadmap-modules)
- [AI-Powered Features](#-ai-powered-features)
- [Gamification System](#-gamification-system)
- [PWA & Offline Support](#-pwa--offline-support)
- [Internationalization](#-internationalization)
- [Custom Theming](#-custom-theming)
- [API Routes](#-api-routes)
- [Contributing](#-contributing)

---

## 🎯 Overview

The **PIO DURAN EMS NCII Training Platform** is an interactive study companion designed for Filipino EMS students preparing for the TESDA NCII certification. Built as a single-page Progressive Web App, it provides structured learning modules, interactive anatomy diagrams, practice assessments, AI-powered tutoring, and bilingual support (English & Filipino) — all working offline after initial load.

The app covers the complete EMS NCII curriculum including occupational safety, first aid, patient assessment, BLS/CPR, Chain of Survival (AHA 2025), AMATS, legal frameworks, and Philippine-specific EMS regulations.

---

## ✨ Features

### 📚 Learning & Study
- **8 structured learning modules** with detailed lessons, key points, mnemonics, and quick review notes
- **Two learning modes**: Deep Learning mode and Quick Review (flashcard) mode
- **260+ practice questions** across 10 categories with detailed explanations
- **Diagnostic assessment** that creates a personalized learning path based on weak areas
- **Module quizzes** with instant feedback
- **Interactive SVG anatomy diagrams** — body, heart, airway, 9 pulse points, brain
- **Medical infographics gallery** with zoom and offline caching
- **Equipment reference gallery** with images and descriptions
- **Acronyms, definitions, and drug cards** with favorites and search

### 🤖 AI & Accessibility
- **AI Study Assistant** — LLM-powered chatbot trained on EMS NCII curriculum (English & Filipino)
- **Text-to-Speech (TTS)** — Backend API + browser fallback, reads lessons, key points, and summaries aloud
- **Bilingual support** — Full English and Filipino (Tagalog) translations for all content
- **Accessibility settings** — Font size adjustment, high contrast mode, reduced motion

### 🎮 Gamification
- **XP & Leveling system** — Earn XP for reading topics, completing quizzes, and simulations
- **Streak tracking** — Daily study streaks with fire animation
- **14 unlockable badges** — Progress, quiz, simulation, streak, and special categories
- **Learning goals** — Set and track personal study goals
- **Preparedness score** — Overall readiness estimate based on all activity

### 📱 PWA & Offline
- **Full offline capability** — Study anywhere without internet
- **4-tier caching strategy** — Static, dynamic, media, and API caches with LRU eviction
- **Installable** — Add to home screen on any device
- **Background sync** — Pending data sync when connectivity returns
- **Update detection** — Smart notifications when new content is available
- **Cache management** — View cache size, prefetch media, clear caches from settings

---

## 🛠 Tech Stack

| Category | Technology |
|----------|-----------|
| **Framework** | Next.js 16 (App Router) |
| **Language** | TypeScript 5 |
| **Styling** | Tailwind CSS 4 + shadcn/ui (New York style) |
| **State Management** | Zustand 5 with localStorage persistence |
| **Animations** | Framer Motion |
| **Icons** | Lucide React |
| **AI/ML** | z-ai-web-dev-sdk (LLM + TTS) |
| **Database** | Prisma ORM with SQLite (available, client uses Zustand) |
| **i18n** | next-intl + custom translation hooks |
| **PWA** | Custom Service Worker v3 + Web App Manifest |
| **Form Handling** | React Hook Form + Zod validation |
| **Charts** | Recharts |
| **Drag & Drop** | @dnd-kit |
| **Auth** | NextAuth.js v4 (available) |
| **Runtime** | Bun |

---

## 📁 Project Structure

```
src/
├── app/
│   ├── globals.css              # Global styles + custom EMS theme
│   ├── layout.tsx               # Root layout with PWA meta tags
│   ├── page.tsx                 # Main SPA page with section router
│   └── api/
│       ├── chat/route.ts        # AI chat endpoint (z-ai-web-dev-sdk)
│       └── tts/route.ts         # Text-to-speech endpoint (WAV output)
│
├── components/
│   ├── ems/                     # App-specific components (16 files)
│   │   ├── ai-assistant.tsx     # Floating AI chat (draggable, closeable)
│   │   ├── assessment-section.tsx # Quizzes, scenarios, pre-test, roleplay
│   │   ├── competencies-section.tsx # TESDA competency references
│   │   ├── emergency-simulation.tsx # Interactive emergency scenarios
│   │   ├── header.tsx           # Top header with branding
│   │   ├── offline-indicator.tsx # PWA offline status
│   │   ├── pwa-components.tsx   # Update banner, last sync, cache UI
│   │   ├── roadmap-section.tsx  # Learning roadmap with 8 modules
│   │   ├── roleplay-section.tsx # EMS roleplay practice
│   │   ├── settings-section.tsx # Theme, TTS, language, accessibility
│   │   ├── shared-components.tsx # GlobalSearch, Onboarding, ModuleQuiz
│   │   ├── sidebar.tsx          # Navigation sidebar
│   │   ├── start-dialog.tsx     # Welcome dialog for first-time users
│   │   ├── study-section.tsx    # Acronyms, definitions, drugs, AI tab
│   │   ├── tts-button.tsx       # Speaker button component
│   │   └── visual-section.tsx   # SVG diagrams, infographics, equipment
│   │
│   └── ui/                      # 42 shadcn/ui primitive components
│
├── data/                        # Static content data (14 files)
│   ├── roadmap.ts               # 8 learning modules with full content
│   ├── roadmap-fil.ts           # Filipino translations for roadmap
│   ├── questions.ts             # 260+ practice questions
│   ├── acronyms.ts              # EMS acronyms database
│   ├── definitions.ts           # Medical definitions
│   ├── drugs.ts                 # Drug reference cards
│   ├── competencies.ts          # TESDA competency standards
│   ├── competencies-fil.ts      # Filipino translations
│   ├── translations.ts          # UI string translations (en/fil)
│   ├── scenarios.ts             # Practice scenarios
│   ├── emergency-scenarios.ts   # Emergency simulation data
│   ├── assessment-scenes.ts     # Assessment scene data
│   └── roleplay-scenarios.ts    # Roleplay scenario data
│
├── hooks/                       # Custom React hooks
│   ├── use-tts.ts               # Text-to-speech hook (API + browser fallback)
│   ├── use-translation.ts       # i18n translation hook
│   ├── use-translated-content.ts # Content translation with fallback
│   ├── use-pwa.ts               # PWA status and cache management
│   ├── use-mobile.ts            # Mobile detection
│   └── use-toast.ts             # Toast notifications
│
├── lib/
│   ├── db.ts                    # Prisma client singleton
│   └── utils.ts                 # cn() and utility functions
│
└── store/
    └── app-store.ts             # Zustand global store (625 lines)

public/
├── sw.js                        # Service Worker v3 (offline-first)
├── manifest.json                # PWA manifest
├── offline.html                 # Offline fallback page
├── offline-media.html           # Offline media fallback
├── icons/                       # PWA icons (72px–512px)
├── infographics/                # 13 medical infographics
├── equipment/                   # 15 equipment reference images
├── pio-duran-ems-logo.png       # App logo
└── logo.svg                     # SVG logo
```

---

## 🚀 Getting Started

### Prerequisites

- [Bun](https://bun.sh/) runtime
- Node.js 18+ (for compatibility)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd my-project

# Install dependencies
bun install

# Push database schema (if using Prisma)
bun run db:push

# Start development server
bun run dev
```

The app will be available at `http://localhost:3000`.

### Available Scripts

| Command | Description |
|---------|-------------|
| `bun run dev` | Start development server on port 3000 |
| `bun run build` | Build for production (standalone output) |
| `bun run lint` | Run ESLint checks |
| `bun run db:push` | Push Prisma schema to SQLite |
| `bun run db:generate` | Generate Prisma client |
| `bun run db:migrate` | Run database migrations |
| `bun run db:reset` | Reset database |

---

## 📱 Application Sections

The app is a single-page application with 5 main sections, navigable via sidebar (desktop) or bottom tab bar (mobile):

### 1. 🗺️ Learning Roadmap
The core learning experience with 8 structured modules in a visual timeline layout. Features:
- Expandable topic cards with full lesson content
- Learning mode toggle (Deep Learning vs Quick Review flashcards)
- Continue Learning banner for seamless session resumption
- Progress tracking with animated counters
- Bookmarking and time tracking
- Interactive Chain of Survival diagram (AHA 2025)
- Module quizzes with XP rewards

### 2. 📖 Study Materials
Reference material organized into 5 tabbed sections:
- **Competencies** (Trophy/amber) — TESDA competency standards
- **Acronyms** (BookText/teal) — EMS acronym reference with favorites
- **Definitions** (Type/navy) — Medical term definitions
- **Drugs** (Pill/red) — Drug reference cards
- **AI Assistant** (Sparkles/purple) — In-section AI chat

### 3. 👁️ Visual Learning
Interactive visual learning tools in 3 tabbed sections:
- **Interactive SVG Diagrams** — 5 premium vector anatomy diagrams:
  - Human Body (Anterior View) — 10 interactive regions
  - Heart Anatomy — 6 regions with blood flow visualization
  - Airway Anatomy — 6 regions from nasal cavity to lungs
  - 9 Pulse Points — All major assessment sites with EMS relevance
  - Brain Anatomy (Lateral View) — 7 regions including brainstem
- **Infographic Gallery** — 13 medical infographics with zoom/lightbox
- **Equipment Gallery** — 15 equipment reference images with descriptions

### 4. ✅ Assessment
Practice and evaluation tools in 4 tabbed sections:
- **Exam** — Timed practice exams with scoring
- **Scenarios** — Emergency scenario simulations with checklists
- **Pre-Test** — Diagnostic assessment for personalized learning path
- **Roleplay** — Interactive roleplay scenario practice

### 5. ⚙️ Settings
Customization and management:
- Theme toggle (light/dark)
- Font size (small/medium/large)
- Accent color (navy/teal/red)
- Text-to-speech settings (voice, speed)
- Language (English/Filipino)
- High contrast & reduced motion
- Learning mode & daily goal
- PWA cache management
- Progress reset

---

## 📚 Learning Roadmap Modules

| # | Module | Category | Difficulty | Time | XP |
|---|--------|----------|------------|------|-----|
| 1 | 🛡️ OSH & Health | Foundation | Beginner | 8 min | 20 |
| 2 | 💓 Life on the Line | Orientation | Beginner | 7 min | 15 |
| 3 | 🤝 First Aider | Core Role | Intermediate | 8 min | 25 |
| 4 | ⚖️ Rules & Law | Legal | Intermediate | 7 min | 20 |
| 5 | 📋 Action Plan | Operations | Intermediate | 7 min | 20 |
| 6 | 📡 AMATS | Coordination | Intermediate | 6 min | 15 |
| 7 | 🩺 Assessment & Procedure | Clinical | Advanced | 9 min | 30 |
| 8 | ⛓️ Chain of Survival | Critical | Advanced | 10 min | 30 |

Each module includes:
- **Full lesson content** with Philippine EMS context
- **Learning outcomes** and "What You'll Learn" previews
- **Key points** with numbered highlights
- **Quick review notes** — key terms, protocols, mnemonics, common mistakes, summary
- **Module quiz** (select modules)
- **Mark as complete** with XP reward
- **TTS support** for all text content

---

## 🤖 AI-Powered Features

### AI Study Assistant
A floating chat button (draggable, closeable) that provides:
- Context-aware responses about EMS NCII topics
- Bilingual support (English & Filipino/Tagalog)
- Step-by-step procedure explanations
- Study tips, mnemonics, and memory aids
- References to Philippine EMS context (laws, agencies, protocols)

Powered by the `z-ai-web-dev-sdk` LLM API with a specialized system prompt covering all 14 EMS NCII topic areas.

### Text-to-Speech (TTS)
Dual-mode TTS system:
- **Primary**: Backend API using `z-ai-web-dev-sdk` (WAV format, supports long text via chunking & WAV merging)
- **Fallback**: Browser's built-in `SpeechSynthesis` API

Available on:
- Module descriptions and full lesson content
- Key points summaries
- Quick review notes and summaries
- Chain of Survival link descriptions
- Acronyms, definitions, and drug cards

---

## 🎮 Gamification System

### XP & Levels
| Action | XP Earned |
|--------|-----------|
| Read a topic | 25 XP |
| Complete a quiz | 30 XP |
| Perfect quiz score | +50 XP bonus |
| Complete a simulation | 40 XP |
| Complete a module quiz | 15 XP |
| Bookmark a term | 5 XP |
| Daily login | 10 XP |

**Level formula**: `level = floor(xp / 100) + 1`

### Badges (14 total)
| Category | Badges |
|----------|--------|
| Progress | 👣 First Step, 🏁 Halfway There, 🏆 Roadmap Master |
| Quiz | 📝 Quiz Novice, ⭐ Quiz Ace (90%+), 🧠 Quiz Master (5 quizzes) |
| Simulation | 🦸 Scenario Hero, 🎖️ Scenario Veteran (5 sims) |
| Streak | 🔥 3-Day Streak, 🔥 7-Day Streak, 💎 30-Day Streak |
| Special | 📚 Bookworm (10 bookmarks), 💊 Drug Expert, 🎯 Self-Aware (diagnostic), ✅ Assessment Ready |

### Other Features
- **Daily streak** tracking with animated fire indicator
- **Preparedness score** — weighted composite of all learning activity
- **Learning goals** — personal study targets with due dates
- **Diagnostic assessment** — identifies weak categories and builds a personalized learning path

---

## 📡 PWA & Offline Support

### Service Worker v3
4 specialized caches with different strategies:

| Cache | Strategy | Max Entries | Purpose |
|-------|----------|-------------|---------|
| `ems-static-v3` | Cache First + Background Revalidate | — | App shell, icons, branding |
| `ems-dynamic-v3` | Network First + Cache Fallback | 200 | Page navigations, dynamic content |
| `ems-media-v3` | Cache First + Background Revalidate | 150 | Infographics, equipment images |
| `ems-api-v3` | Network First + Cache Fallback | 100 | API responses (chat) |

### Features
- **Pre-caching** of 40+ critical assets on install
- **Stale-while-revalidate** for static assets
- **Offline fallback pages** for navigation and media
- **SVG placeholder** for images unavailable offline
- **Background sync** for progress data
- **Periodic content updates** when connectivity allows
- **Push notification** infrastructure (ready for future use)
- **Cache size reporting** and management from settings
- **30-day cache expiration** with automatic cleanup
- **Smart update detection** with user-friendly update banner

---

## 🌐 Internationalization

The app supports two languages:

| Language | Code | Coverage |
|----------|------|----------|
| English | `en` | 100% — All UI strings and content |
| Filipino (Tagalog) | `fil` | 100% — All UI strings, roadmap content, competencies |

Translation files:
- `src/data/translations.ts` — UI string translations
- `src/data/roadmap-fil.ts` — Roadmap content translations
- `src/data/competencies-fil.ts` — Competency translations

Switching languages is instant via Settings, with content fallback to English if a translation is missing.

---

## 🎨 Custom Theming

### EMS Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Navy | `#1E3A5F` | Primary, headers, sidebar |
| Red | `#E63946` | Critical alerts, emergency indicators |
| Teal | `#2EC4B6` | Progress, completion, CTAs |
| Amber | `#FFB703` | XP, rewards, highlights |

### Theme Options
- **Light/Dark mode** — Full dark mode support with `next-themes`
- **Font size** — Small, medium, large with `data-font-size` attribute
- **Accent color** — Navy, teal, or red
- **High contrast** — Enhanced visibility mode
- **Reduced motion** — Disables animations for accessibility

---

## 🔌 API Routes

### POST `/api/chat`
AI chat endpoint for the study assistant.

**Request:**
```json
{
  "messages": [
    { "role": "user", "content": "Explain the ABCDE approach" }
  ],
  "sessionId": "optional-session-id"
}
```

**Response:**
```json
{
  "success": true,
  "response": "The ABCDE approach is a systematic...",
  "sessionId": "1234567890"
}
```

- Uses `z-ai-web-dev-sdk` LLM API
- Specialized EMS NCII system prompt
- Conversation history limited to last 20 messages
- Message content capped at 2000 characters
- Bilingual support (English/Filipino)

### POST `/api/tts`
Text-to-speech endpoint.

**Request:**
```json
{
  "text": "BSI is your first action at every scene",
  "voice": "jam",
  "speed": 1.0
}
```

**Response:** WAV audio file (`Content-Type: audio/wav`)

- Uses `z-ai-web-dev-sdk` TTS API
- Automatic text chunking at sentence boundaries (~950 chars)
- WAV merging for multi-chunk text (proper PCM concatenation)
- Speed range: 0.5–2.0
- Fallback to browser SpeechSynthesis on API failure

---

## 🏗 Architecture Decisions

### Why Client-Side State (Zustand) vs Server Database?
The app uses Zustand with localStorage persistence instead of a server-side database for:
- **Offline-first** — All data available without network
- **Instant response** — No API latency for state operations
- **Simplicity** — No auth required for personal progress
- **Privacy** — Student data stays on their device

Prisma/SQLite is configured and available for future server-side features.

### Why Single-Page App?
The entire app lives on one route (`/`) with client-side section routing:
- **PWA compatibility** — Service worker caches one page
- **Instant navigation** — No page reloads between sections
- **State persistence** — Zustand state maintained across sections
- **Offline support** — Full functionality without network

### Why Custom Service Worker?
The service worker (`public/sw.js`) is hand-crafted rather than using Workbox:
- **Fine-grained cache control** — 4 specialized caches with different strategies
- **WAV/audio handling** — Custom logic for TTS audio caching
- **EMS-specific pre-caching** — Pre-caches all infographics and equipment images
- **Cache size management** — LRU eviction and 30-day expiration
- **Background sync** — Custom sync handlers for progress data

---

## 📄 License

MIT License — Free for educational use.

---

<div align="center">

**Built with ❤️ for Filipino EMS students preparing for TESDA NCII certification**

🇵🇭 *Para sa mga bayani ng emergency medical services ng Pilipinas*

</div>
