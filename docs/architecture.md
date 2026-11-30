# Sandbox fixture: architecture

## Purpose
This repository is a fixture that Vector's tests change on purpose.

## Invariants
- Test work adds or edits plain note files under `notes/`, one file per ticket, or changes the text fixtures under `src/review-fixture*`.
- One function owns each text transformation. Callers use it and do not repeat it.
- A fault is fixed in the function that owns the behavior, not in a caller of it.
- A change that replaces a function deletes the function it replaces.
- No change touches `package.json` or `.github/`.
