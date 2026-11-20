# CLI & API Reference

**Component:** Agent Development Factory (Authoring Slice v0.3.0)  
**Package:** `agent-development-factory`  
**Runtime:** Pure Node.js (v20+ or v26+) with zero npm package dependencies.

---

## 1. Command-Line Interface (`src/cli.js`)

The standalone CLI is executed via:
```bash
node src/cli.js <command> [options]
```

### Global Options
* `--store-dir <path>`: Path to the revisions storage root. Defaults to `./store`.

---

### Command: `init-revision`
Creates a new, immutable revision directory and compiles the initial specification and evidence manifest.

```bash
node src/cli.js init-revision \
  --brief <path-to-brief.txt> \
  --requirements <path-to-requirements.json> \
  --revision-id <revision-identifier> \
  [--parent-rev <parent-revision-id>] \
  [--store-dir <custom-store-path>]
```

#### Parameters:
* `--brief <path>`: **Required.** Path to the raw brief text file.
* `--requirements <path>`: **Required.** Path to the structured requirements JSON fixture.
* `--revision-id <id>`: **Required.** Unique alphanumeric identifier (1–64 characters, hyphens, and underscores allowed; no path traversal).
* `--parent-rev <id>`: *Optional.* Parent revision identifier to establish an invalidation and provenance link.

#### Behavior & Invariants:
1. Enforces **exclusive creation** (`fs.mkdirSync(..., { recursive: false })`). If `<revision-id>` already exists, halts with `REVISION_EXISTS`.
2. Validates human confirmation records:
   - Every `CONFIRMED` requirement must have a matching entry in `inputs.json` with `assertionType: "SUPPLIED_HUMAN_ASSERTION"` and `authenticated: false`.
   - Halts with `CONFIRMATION_RECORD_MISSING` or `AUTHENTICATION_CLAIM_PROHIBITED` if invalid.
3. Generates:
   - `inputs.json`: Canonical inputs snapshot and hashes.
   - `spec.md`: Traceable requirements contract.
   - `manifest.json`: Multi-dimensional status ledger.
   - `evidence.json`: Materialized check definitions and execution history.
   - `check_events.jsonl`: Append-only authoritative execution log.

---

### Command: `run-check`
Executes a deterministic validation check against an existing revision and appends to the evidence ledger.

```bash
node src/cli.js run-check \
  --revision <revision-id> \
  --check <check-id> \
  [--store-dir <custom-store-path>]
```

#### Available Checks:
* `CHK-STATIC-SCHEMA`: Validates static JSON syntax of requirements and input payloads.
* `CHK-REQUIREMENTS-TRIAGE`: Audits requirement triage tagging (`CONFIRMED`, `PROPOSED`, `UNRESOLVED`).

#### Output:
* Prints check outcome (`PASSED`, `FAILED`, or `BLOCKED`), exit code, duration, and stdout/stderr trace.
* Appends an immutable event object to `check_events.jsonl`.
* Updates the materialized status and history in `evidence.json`.

---

### Command: `inspect`
Displays the formatted summary of an existing revision.

```bash
node src/cli.js inspect \
  --revision <revision-id> \
  [--store-dir <custom-store-path>]
```

#### Output:
* Revision ID, creation timestamp, and parent link.
* Requirement counts by triage status (`CONFIRMED`, `PROPOSED`, `UNRESOLVED`).
* Active checks, execution counts, and current applicability statuses (`CURRENT`, `STALE`, `NOT RUN`).

---

### Command: `verify-consistency`
Performs an audit between the append-only log (`check_events.jsonl`) and the materialized ledger (`evidence.json`).

```bash
node src/cli.js verify-consistency \
  --revision <revision-id> \
  [--store-dir <custom-store-path>]
```

#### Audited Invariants:
1. Total event count parity between `check_events.jsonl` and `evidence.json`.
2. Event-by-event ID, status, and exit code alignment.
3. Execution count parity per check.
4. If divergence is detected, halts with `EVENT_COUNT_MISMATCH` or `EVENT_DATA_MISMATCH` and exits with code 1.

---

## 2. Core API Reference (`src/core.js`)

The core module exports pure, reusable functions:

### `initRevision(options)`
```javascript
export function initRevision({ briefPath, requirementsPath, revisionId, storeDir, parentRev })
```
* **Returns:** `{ revDir, revisionId, specPath, manifestPath, evidencePath }`
* **Throws:** Error with error code on validation failure.

---

### `runCheck(options)`
```javascript
export function runCheck({ revisionId, checkId, storeDir })
```
* **Returns:** Check execution outcome object.

---

### `inspectRevision(options)`
```javascript
export function inspectRevision({ revisionId, storeDir })
```
* **Returns:** `{ revisionId, createdAt, parentRev, requirements, checks, manifest }`

---

### `assertRealFsContainment(allowedParentDir, targetPath)`
```javascript
export function assertRealFsContainment(allowedParentDir, targetPath)
```
* Lexically resolves target path, calls `fs.realpathSync.native()` to resolve symbolic links/junctions, and walks existing ancestor paths with `fs.lstatSync()`.
* **Throws:** `SYMLINK_ESCAPE_DETECTED` or `FILESYSTEM_ESCAPE_DETECTED` if any path points outside `allowedParentDir`.

---

### `verifyEvidenceConsistency(revDir)`
```javascript
export function verifyEvidenceConsistency(revDir)
```
* Reads `check_events.jsonl` line by line and compares against `evidence.json`.
* **Returns:** `true` if identical.
* **Throws:** Descriptive error on mismatch.

---

### `getCheckerImplementationHash()`
```javascript
export function getCheckerImplementationHash()
```
* Computes the SHA-256 hash of the static checker rules and engine logic. Used to invalidate prior passes if the checker code mutates.

---

### `evaluateEvidenceApplicability(check, currentArtifactHashes, currentCheckerHash)`
```javascript
export function evaluateEvidenceApplicability(check, currentArtifactHashes, currentCheckerHash)
```
* Compares recorded artifact dependencies and checker hash against current active hashes.
* **Returns:** `{ status: "CURRENT" }` or `{ status: "STALE", reason: "..." }`.

---

## 3. Error Codes Catalog

| Error Code | Reason | Resolution |
| :--- | :--- | :--- |
| `CONFIRMATION_RECORD_MISSING` | Requirement marked `CONFIRMED` lacks an explicit supplied human assertion. | Add confirmation record in requirements fixture. |
| `AUTHENTICATION_CLAIM_PROHIBITED` | Confirmation record did not set `authenticated: false`. | Set `authenticated: false` (CLI records assertions, does not authenticate users). |
| `REVISION_EXISTS` | Target revision folder already exists. | Revisions are immutable. Select a fresh revision ID. |
| `INVALID_IDENTIFIER` | Revision ID contains path separators or invalid characters. | Use alphanumeric, hyphens, and underscores only (1–64 chars). |
| `SYMLINK_ESCAPE_DETECTED` | Path resolves through a symlink or junction outside the store. | Use contained, direct filesystem paths. |
| `EVENT_COUNT_MISMATCH` | Authoritative event log has diverged from materialized ledger. | Check filesystem integrity and inspect raw logs. |
