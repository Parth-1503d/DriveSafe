## 2025-02-18 - Accessibility Suppression Pattern
**Learning:** This codebase uses `tools:ignore` to suppress standard accessibility checks (LabelFor, TouchTargetSizeCheck) in XML layouts instead of addressing them.
**Action:** When modifying layouts, check for and remove accessibility-related `tools:ignore` attributes, replacing them with proper accessibility attributes (e.g., `android:labelFor`, `android:minHeight`).
