# Vivid Stream AI - Tech Stack

## Core Technologies
- **Programming Language:** TypeScript (v5.9+)
- **Mobile Framework:** React Native (v0.81+) with Expo (v54+)
- **Routing & Navigation:** Expo Router (v6+) - File-based routing

## UI & Styling
- **Styling:** NativeWind (Tailwind CSS for React Native)
- **Animations:** React Native Reanimated (v4+)
- **Components:** Custom components following the project's Professional & Clean guidelines.

## Media & AI Logic
- **Playback Management:** Custom `PlaybackManager` located in `src/shared/lib/media/` for optimized video streaming.
- **AI Integration:** Feature-based implementation for video summarization in `src/features/summarization/`.

## Architecture & Project Structure
- **Design Pattern:** Hybrid Expo Router structure with elements of Feature-Sliced Design (FSD) organized within the `src/` directory.
- **State Management:** React Hooks for local and component-level state.

## Development Environment
- **Platform:** Expo CLI
- **Build System:** Metro (default Expo bundler)
