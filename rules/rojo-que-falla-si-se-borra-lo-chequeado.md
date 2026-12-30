---
id: rojo-que-falla-si-se-borra-lo-chequeado
status: accepted
origin: observed
applies_to: [implementer]
scope: [barrilete-kit]
classes: [test-cannot-fail]
severity: fix
accepted: 2026-11-04
---
En el rojo, no uses `grep … && grep …`, `! grep` ni `except: pass`: el caso puede pasar aunque falte lo que chequea.

## Por qué
Salió de desvíos reales de agentes y la persona la aprobó (lección aceptada del aprendizaje de los agentes).

## Evidencia
Origen: lección `lessons/hallazgo-de-review-test-que-no-puede-fallar.md` del vault de lecciones de los agentes, aceptada el 2026-11-04.

La parte general (romper lo que chequea cada test nuevo) pasó el 2026-12-30 a `romper-lo-que-chequea-cada-test`, que vale en todos los proyectos; acá quedan las formas del kit.
