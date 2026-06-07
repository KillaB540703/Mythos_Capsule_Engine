# Mythos_Capsule_Engine
**Tier:** 5 — Subsystem / Story / Symbol Layer  
**Status:** FINISHED  
**Studio:** Consuming Fire Studio | KillaB540703  

## Core Function
Creates mythic structures, archetypes, and symbolic frameworks.

## CLI Hook
```
run --mythos --generate
```

## Dependencies
Sandbox_Storytelling_Engine

## Architecture Rules
- SOVEREIGN: This system owns only its own output folder.
- MERGE_ALLOWED: false — outputs are never blended with other systems.
- DRIFT_GUARD: true — harness validates input/output schema on every run.
- READ_OTHERS_OUTPUT: true — may read other systems' output files as input.
- WRITE_OTHERS_OUTPUT: false — NEVER writes to another system's folder.

## Folder Structure
```
/Mythos_Capsule_Engine/
  capsule_manifest.json   ← system identity and harness rules
  README.md               ← this file
  harness/
    harness.py            ← boundary enforcement wrapper
  output/
    session_*.json        ← all outputs land here, SHA-256 sealed
```

## Output Format
Every output is a SHA-256 sealed JSON file stored in `./output/`.
No output is written to any other system's folder.
