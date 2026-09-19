# Hermes + Vercel execution stack

Verified current Hermes documentation:
- Hermes supports Vercel Sandbox as a first-class terminal backend.
- Vercel Sandbox provides a cloud microVM with snapshot-backed filesystem persistence.
- Persistent mode snapshots filesystem state, not live processes/PID space/sandbox identity.
- Hermes supports skills, subagent delegation, cron jobs, session search, and code execution.
- Cron supports skill-backed jobs, script-only no-agent jobs, workdirs, local-file delivery, and event-triggered/webhook execution.

Architecture:
Hermes = operator/executor
Logic Lattice = authorization
ThreadLocker = evidence/export ledger
Vercel Sandbox = disposable execution computer
PiecePipe = work transfer
Obsidian = durable human-readable knowledge

Recommended export mechanism: reusable ThreadLocker skill + deterministic script. Skill defines capture contract; script writes export/source/artifact/manifest/ledger, commits, pushes, and verifies. Cron is recovery/reconciliation rather than the primary per-response trigger.
