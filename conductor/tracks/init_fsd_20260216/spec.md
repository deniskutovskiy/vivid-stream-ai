# Specification - Initialize VividStream AI Architecture & Core Features

## Overview
Bootstrap "VividStream AI" as a high-performance, enterprise-grade media application following 2026 industry standards. The focus is on a video-led, content-heavy experience for the UK market, utilizing Feature-Sliced Design (FSD) and the React Native New Architecture (Fabric/TurboModules) via Expo.

## Functional Requirements
- **FSD Architecture:** Full directory structure setup (app, pages, widgets, features, entities, shared).
- **Core Models:** Definition of `NewsArticle` and `VideoContent` interfaces with metadata for aspect ratios and caching.
- **Media Component:** Atomic `MediaCard` optimized for high-performance scrolling in `FlashList`.
- **Feed Logic:** `VideoFeed` widget with viewability tracking and a singleton `PlaybackManager`.
- **AI Integration:** `useSummarize` hook for video summarization with state management and caching.

## Non-Functional Requirements
- **Performance:** 120 FPS scrolling targets.
- **Memory Management:** Efficient media handling to prevent leaks.
- **Main Thread Performance:** Minimal blocking logic, utilizing JSI-based interactions.
- **Scalability:** FSD-compliant structure for enterprise-level growth.
- **Type Safety:** Strict TypeScript 5.x mode.

## Tech Stack
- **Framework:** Expo (Managed Workflow).
- **Architecture:** Feature-Sliced Design (FSD).
- **UI:** NativeWind v4, `@shopify/flash-list`.
- **State:** Zustand (Global), TanStack Query v6 (Server).
- **Navigation:** Expo Router.
- **Media:** `expo-video`.
- **AI:** OpenAI SDK.

## Acceptance Criteria
- [ ] Directory structure follows FSD precisely.
- [ ] `ADR.md` exists explaining architectural choices.
- [ ] `NewsArticle` and `VideoContent` types are strictly defined.
- [ ] `MediaCard` uses `React.memo` and demonstrates optimization for `FlashList`.
- [ ] `PlaybackManager` ensures only one video plays at a time.
- [ ] `useSummarize` handles loading, skeletons, and TanStack Query caching.
- [ ] Code passes strict TypeScript checks and follows style guides.
