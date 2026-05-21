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
4.  **Ignored Designs:** See [Ignored Designs](#13a-ignored-designs) below.

### 1.3a Ignored Designs

Some "designs" in the source data are not real one-design classes — generic labels
like `yacht`, `custom`, `monohull`, or junk text. Treating these as designs
fragments a boat's history: the same physical boat appears once as a design-less
record and again as a `…-yacht` record, and neither sees the other's races.

To prevent this, designs can be marked **ignored**:

- **Storage:** the `ignored:` list in `hpf-data/config/design.yaml` is the single
  source of truth. It can also be toggled at runtime via `DataStore.setDesignIgnored`,
  which writes back to `design.yaml` and reloads the design catalogue.
- **Lookup:** `DataStore.isDesignIgnored(designId)` answers whether a design is
  currently ignored (delegates to `designCatalogue.isIgnored`).

**Effect on matching (`findOrCreateBoat`):**

1.  **Incoming record:** after design-alias and override resolution, if the resolved
    design is ignored it is cleared — `designId` becomes `""` and `rawDesign`
    becomes `null`. The incoming boat is matched as **design-less**.
2.  **Candidate records:** during the sail+name candidate scan, any existing boat
    whose *stored* design is now ignored is **skipped entirely**. It is treated as a
    stale orphan so it cannot block or split an otherwise unambiguous match.
3.  **Design creation:** `findOrCreateDesign` returns `null` for an ignored design
    id, so a new ignored-design record can never be created.

**Cascade when a design is newly ignored (`setDesignIgnored(id, true)`):**

`cascadeIgnoreDesign` rewrites every boat currently carrying that design:

- The boat id is regenerated without the design suffix (`sailNo-name-design` →
  `sailNo-name`) and `designId` is cleared.
- If a boat already occupies the target id, the two are **merged** — certificates
  deduplicated, sources unioned, club ids merged, finisher references rewritten
  from the old id to the target id.
- Otherwise the boat is simply renamed in place, with finisher references and the
  club-config boat-id mapping rewritten.
- An `Ignored:<designId>` entry is added to the affected boat's `sources` for
  traceability.

Un-ignoring a design (`setDesignIgnored(id, false)`) only flips the flag; boats
already de-designed by a previous cascade are **not** restored — the original
design is unrecoverable. Callers must `save()` to persist entity-level changes.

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
    - If the incoming record's design is "ignored": treat the incoming record as `null` (design-less).
    - If a *candidate* boat's stored design is "ignored": skip that candidate — it is a stale orphan and never matches.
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

## 2A. Matching Without a Sail Number (Name + Club Lookup)

The sail number is the primary matching key. Some sources, however, publish
results pages with **no Sail-No column at all** — several TopYacht clubs (e.g.
RYCT) list only the boat name. The importer must still attach those finishers to
the right boat, but it must **never** invent a brand-new design-less boat from a
bare name, because names are far less unique than sail numbers.

### Importer side (`TopYachtImporter`)

- Sail-No is treated as an **optional** column. A division is no longer skipped
  when the sail column is missing; only name + time (or finish/start) are
  required.
- When merging rows across result pages, rows are keyed by sail number when
  present, and otherwise by `"name:" + normalisedName`.
- `resolveBoat` chooses the lookup path:
  - **Sail present** → normal `DataStore.findOrCreateBoat` (sail + name keyed).
  - **Sail absent** → `DataStore.findBoatByNameAndClub(name, organisingClubId)`.
    If that returns empty (no match, or ambiguous), the finisher row is
    **skipped with a WARN** — no boat is created.

### Store side (`DataStore.findBoatByNameAndClub`)

A deliberately strict, **read-only** lookup:

- Scope is restricted to boats already known to belong to the **organising
  club** (`Boat.hasClub(clubId)`). A name-only match across the whole database
  would be far too loose.
- Matching is case-insensitive on the **normalised** boat name.
- Candidates whose stored design is currently **ignored** are skipped (mirrors
  the orphan-tolerance in `findOrCreateBoat`).
- Returns the boat **only when exactly one** candidate matches. Zero matches or
  two-plus matches both return `Optional.empty()`, so an ambiguous name never
  silently picks a boat.

This keeps the no-sail path purely additive: it can link a finisher to an
already-known club boat, but it can never fabricate identity from a name alone.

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
