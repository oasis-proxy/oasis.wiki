# Changelog

[**Back to Documentation Guides**](Home#documentation)

All notable changes to Oasis Proxy will be documented in this file.

## [v2.0.7] - 2026-11-04

### Enhancements

- **Tab Strip Context Menu**: Added the quick-add menu to tab strip context menus in Chrome 150 and later.
- **Public Suffix List Domain Matching**: Use Chrome's `publicSuffix` API to identify registrable domains in AutoFix, rule merge optimization, and quick add. Older Chrome versions continue to use the bundled suffix data.

## [v2.0.6.2] - 2026-05-26

### Bug Fixes

- **Chinese Policy Name Compatibility**: Fixed an issue where Simplified Chinese policy names could cause `chrome.proxy.settings` to reject the generated PAC script because `pacScript.data` only accepts ASCII content.

## [v2.0.6.1] - 2026-05-19

### Bug Fixes

Fixed Non-Standard PAC Proxy Prefix: Corrected the proxy return protocol string prefix for HTTP/HTTPS from HTTP to the standard PROXY (e.g., PROXY 127.0.0.1:8080 instead of HTTP 127.0.0.1:8080). This conforms strictly to standard PAC (Proxy Auto-Config) specifications, ensuring seamless proxy resolution across different browsers, platforms, and strict network environments.

## [v2.0.6] - 2026-03-07

### Enhanced Features

- **Dynamic Update Streaming**: Refactored the internal rule update engine to support real-time progress streaming. The `UpdateStatusModal` now opens immediately upon clicking "Update", showing all targets (PACs and RuleSets) as "Updating". Statuses are dynamically flipped to "OK" or "ERR" as tasks resolve.

### Bug Fixes

- **Persistence Fix**: Resolved an issue where RuleSet update failures could lead to unexpected cache clearing in certain edge cases.

---

## [v2.0.5.1] - 2026-03-03

### Experience Optimization

- **Proxy Node Protection**: Introduced a more rigorous deletion protection mechanism for proxy nodes. The system now verifies if the current node is referenced by an active Proxy Group or Policy. When deletion is blocked, a notification bubble clearly displays the specific usage contexts.

### Bug Fixes

- **Auto Policy Fix**: Resolved an issue where reject rulesets were not taking effect within Auto Policy mode.
- **Policy Selection**: Fixed an issue where the current policy would be forcefully reset to `direct` during configuration synchronization.

---

## [v2.0.5] - 2026-02-28

### Core Features:

- **Automated Debugging**: Introducing the **Policy Assistant** (accessible via the Monitor page). This tool automates the process of adding policies for websites by:
  - Automatically reloading the tab and capturing failed requests in real-time.
  - Suggesting and adding wildcard rules to your temporary session to resolve dependency chains.
  - Iterating through multiple rounds until the page is fully functional.

### Fixes & Optimizations

- **Improved Dirty State Tracking**: Implemented deep object comparison (Deep Equality) for configuration tracking to provide more accurate "unsaved changes" warnings for complex ruleset properties.
- **Proactive RuleSet Fetching**: Fetching now occurs on input `blur`, "Update" button clicks, or during policy Saving. This ensures rules are fresh without excessive server requests during editing.
- **Enhanced AutoProxy Validation**: Supports custom headers (e.g., `[AutoProxy 0.2.2]`) and resilient Base64 decoding, ensuring broader compatibility with various rule providers.

---

## [v2.0.4] - 2026-02-26

### Core Features

- **Sync Conflict Resolution**: Introduced a robust optimistic locking mechanism (`lastSyncedVersion`) to prevent data loss during multi-device synchronization. The system now detects when cloud data is newer than the local baseline and halts automatic uploads to prevent overwriting cloud changes.
- **Conflict Management UI**: Added a dedicated "Sync Conflict Modal" in the Data Sync settings, empowering users to manually resolve conflicts by either forcefully overwriting the cloud or pulling the latest cloud data to the local device.

### Bug Fixes

- **Migration Safety**: Added backward-compatible initialization logic to silently adapt older client versions to the new sync conflict detection system without triggering false positive conflicts.
- **Sync State Integrity**: Refined the local data reset process to fully scrub ghost synchronizations states, and ensured all background sync errors correctly bubble up to update the UI status immediately.

---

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
