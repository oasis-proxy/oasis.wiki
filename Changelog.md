# Changelog

[**Back to Documentation Guides**](Home#documentation)

All notable changes to Oasis Proxy will be documented in this file.

## [v2.0.3] - 2026-02-25

### Core Features

- **Cloud Data Sync**: Implemented automatic cloud data synchronization on startup and real-time syncing when cloud storage data changes.
- **Auto Policy Quick Add Restrictions**: The quick add functionality is now restricted to Auto Policy users, with localized error messaging tailored to the configuration.
- **Enhanced Monitor Display**: Refined the display logic for the monitor icon and quick tab; they now evaluate data availability and specific protocol support independently.

### Refactoring & Architecture

- **UI Modularity**: Extracted the policy rule listing and management logic into a new dedicated `PolicyRuleList` component, streamlining related localization strings and logic.

---

## [v2.0.2] - 2026-02-25

### Core Features

- **Language-Aware Onboarding**: The extension now automatically opens the English or Chinese Changelog upon installation or update, based on the user's interface language.

### Bug Fixes

- **Configuration Persistence**: Refactored save/load logic to improve reactivity and synchronization reliability across the extension.

### Documentation & Chores

- **Wiki Refactor**: Thoroughly revised all documentation to enforce an objective, technical writing style and added new architectural guides.
- **Build Processes**: Updated ESLint to use the flat config format and added a Vite plugin to clean up build artifacts (`.vite` directory).

---

## [v2.0.1] - 2026-02-23

### Core Features

- **Auto Proxy Preview Modal**: Added a modal to preview internal rule conversions.
- **Enhanced Rule Priorities**: Temporary rules now explicitly take precedence over Auto Policy and Smart Rules.
- **Automated Updates**: Implemented self-hosted Chrome Extension update mechanism (`dist.xml`).
- **Policy Merging**: Enhanced system to handle conflicts and merge smart rules effectively.

---

## [v2.0.0] - 2026-02-15

### Core Features

- **Smart Rules**: Introduction of the core Auto Policy features with domain and pattern matching.
- **Quick Add / Temporary Rules**: Quickly add temporary overrides directly from the extension popup.
