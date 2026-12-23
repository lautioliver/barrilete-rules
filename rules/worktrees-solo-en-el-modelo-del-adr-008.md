---
id: worktrees-solo-en-el-modelo-del-adr-008
status: accepted
origin: observed
applies_to: [implementer, reviewer, encargado]
scope: "*"
classes: []
severity: fix
accepted: 2026-11-30
---
Create worktrees only in `<repo>-wt/`, next to the main checkout, and only the ones of the worktree model: `develop/`, `<N>/` (epic), `<N>-test/` and `review-<pr>-<suffix>/`. Implementers get theirs with `prepare.sh <n> --worktree`; the reviewer creates `review-<pr>-<suffix>/` and removes it with `git worktree remove` when the review ends. The worktrees that Orca creates for its workers in its own workspaces folder (`~/orca/workspaces/<repo>/<name>/`) are also valid. Never in `$TMPDIR`, next to the repo or inside it.

## Por qué
Los worktrees fuera de `<repo>-wt/` (`<repo>-review-<pr>-<sufijo>` al lado del repo, copias en `$TMPDIR`) quedan huérfanos: nadie los borra y `cleanup.sh` solo mira `<repo>-wt/`. Los que crea Orca para sus workers quedan registrados en Orca (`orca worktree list`).

## Evidencia
- 2026-11-29: una limpieza a mano encontró worktrees de revisión huérfanos, copias parciales y archivos sueltos dentro de `<repo>-wt/` (lautioliver/barrilete-kit#373).
- El ADR del modelo de worktrees del kit (lautioliver/barrilete-kit#375) fija los nombres y dónde va cada worktree; lautioliver/barrilete-kit#378 lo lleva a los agentes. El texto no cita su número porque cambia de un proyecto a otro.
- La persona decidió aceptar también los worktrees que crea Orca para sus workers.
