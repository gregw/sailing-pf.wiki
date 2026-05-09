# Boat Matching Specification (Revised)

## Overview

Boat matching determines whether two source records refer to the same physical boat. Matching is **deterministic** and relies on an existing alias resolution engine (`Aliases.java`) and data store (`DataStore.java`).

**Key Principles:**
1.  **No Fuzzy Matching:** No Jaro-Winkler or probabilistic scoring. Matches are exact after normalization or via explicit alias rules.
2.  **Implicit Normalization:** Certain transformations (e.g., country prefix stripping) are handled implicitly by the engine, not requiring explicit YAML entries.
3.  **Design Flexibility:** Design mismatches are handled via overrides, "ignored" design logic, and time-windowed resolution, not just hard failures.
4.  **Centralized Aliases:** All alias logic resides in `aliases.yaml` and `Aliases.java`. Boat records do not store their own alias lists.

---

## 1. Normalisation & Matching Rules

### 1.1 Sail Number Normalisation

**Rules:**
1.  Uppercase all letters.
2.  Strip all non-alphanumeric characters (spaces, hyphens, dots).
3.  **Country Prefix Handling:** The country prefix (e.g., `AUS`, `GBR`) is **preserved** in the normalized string but **stripped implicitly during matching**.
    - `aus-012345` → `AUS012345` (Normalized)
    - `AUS 1234` → `AUS1234` (Normalized)
    - `012345` → `012345` (Normalized)

**Matching Logic (Implicit):**
- The matching engine (`Aliases.java`) automatically treats `AUS1234` and `1234` as equivalent.
- Leading zeros are **stripped numerically** during comparison.
    - `AUS01234` matches `01234` (prefix stripped, leading zero stripped).
    - `AUS01234` matches `1234` (prefix stripped, leading zero stripped).
    - `AUS01234` matches `AUS1234` (prefix stripped, leading zero stripped).
- **Correction:** The previous spec incorrectly stated `AUS01234` would *not* match `AUS1234`. Under the current implementation, they **do match** because both reduce to `1234`.

### 1.2 Name Normalisation

**Rules:**
1.  Lowercase all letters.
2.  Strip **ALL** non-alphanumeric characters.
3.  **No Smart Stripping:** Sponsor prefixes are preserved unless an explicit alias exists.
    - `Komatsu Azzuro` → `komatsuazzuro`
    - `Azzuro` → `azzuro`
    - **Result:** `komatsuazzuro` ≠ `azzuro` (Requires explicit alias).

### 1.3 Design Normalisation

**Rules:**
1.  Lowercase all letters.
2.  Strip all non-alphanumeric characters.
3.  **Design Overrides:** `DataStore.java` supports time-windowed design overrides (`resolveDesignOverride`). If a boat changes design (e.g., refit), the override takes precedence for the specific date range.
4.  **Ignored Designs:** Designs marked as "ignored" in `design.yaml` (e.g., "yacht", "custom") are treated as **design-less** (`null`) for matching purposes. This prevents fragmentation between "design-less" and "ignored design" records.

---

## 2. Matching Algorithm (Existing Implementation)

The matching logic is encapsulated in `Aliases.java` and `DataStore.java`.

### Step 1: Normalize Inputs
Compute normalized sail number and name for both records.

### Step 2: Check Direct Match
1.  **Name:** Must match exactly after normalization.
2.  **Sail Number:** Match after implicit prefix/leading-zero stripping.
3.  **Design:**
    - If both have designs: Must match (or resolve via `design.yaml` aliases).
    - If one has an "ignored" design: Treat as `null`.
    - If one has `null` and the other has a design: Match (the design-less boat absorbs the design).
    - **Conflict:** If both have different, non-ignored designs, check for **Design Overrides** in `DataStore`. If no override exists, this is a potential mismatch requiring manual review.

### Step 3: Check Alias Match
If direct match fails, consult `aliases.yaml` via `Aliases.java`.

**Alias Types Supported:**
- **Sail Number Alias:** `AUS1234` → `5656`
- **Name Alias:** `Raging Bull` → `rbull`
- **Design Alias:** `sydney36od` → `sydney36cr` (handled in `designs:` section)
- **Implicit Prefix Alias:** `AUS1234` ≡ `1234` (Handled automatically, no YAML entry needed).

**Alias Resolution Logic:**
- The engine checks for exact matches on normalized keys.
- If a partial match exists (e.g., sail number matches, name differs), it checks if a name alias bridges the gap.
- **Combinatorics:** The engine handles the combination of sail-only and name-only aliases internally to avoid explosion.

### Step 4: Source Tracking & Merging
- **Source Tracking:** Every import adds a `<source>:<rawDesign>` tag to `Boat.sources` for traceability.
- **Merge Logic:**
    - If a match is found, the records are merged.
    - **Boat ID Upgrade:** If a design-less boat acquires a design (via match or override), its `boatId` changes. `DataStore.java` automatically rewrites all `Finisher.boatId` references in historical races (critical load-bearing logic).
    - **Orphan Absorption:** `Aliases.addAliases()` cleans up stale alias entries when identities are merged.

---

## 3. Handling Ambiguity (Design Conflicts)

### Problem
When a boat with no design matches multiple boats with different designs, or when designs conflict without an override.

### Current Behavior (vs. Spec Proposal)
- **No Formal Queue:** A formal `UnmatchedBoatQueue` with UI states (PENDING/RESOLVED) has been **descoped**.
- **Logging:** Ambiguous matches are logged to a file for manual review.
- **Resolution:** Admins manually edit `aliases.yaml` or `design.yaml` to resolve conflicts, then re-run the importer.
- **Design Overrides:** For boats that physically change designs, use `designCatalogue.resolveDesignOverride` in `DataStore` to map specific sail/name/date combinations to the correct design.

---

## 4. Alias Management

### Storage
- **Single Source of Truth:** `hpf-data/config/aliases.yaml`.
- **No Per-Boat Aliases:** Boat records do **not** store `List<TimedAlias>`. Embedding aliases on boats invites drift.
- **Timestamping:** If provenance is needed, add `addedAt` / `createdBy` fields to YAML entries, not the boat record.

### Workflow
1.  Admin identifies a mismatch or ambiguity.
2.  Admin edits `aliases.yaml` (boat aliases) or `design.yaml` (design overrides/ignores).
3.  Admin re-runs the relevant importer.
4.  `DataStore` handles ID upgrades and reference rewriting automatically.
