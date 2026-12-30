---
id: romper-lo-que-chequea-cada-test
status: accepted
origin: observed
applies_to: [implementer]
scope: "*"
classes: [test-cannot-fail]
severity: fix
accepted: 2026-12-30
---
Antes de pedir review, rompé o sacá lo que chequea cada test nuevo, un cambio por vez, y mirá que ese test falle; si pasa igual, corregí el test. Anotá en el cuerpo del PR qué rompiste y qué test falló.

## Por qué
Un test que pasa con el código roto no protege nada, y en verde no se nota. El registro en el PR deja ver qué se probó. La persona la aprobó para todos los proyectos el 2026-12-30.

## Evidencia
- lautioliver/barrilete-kit#470: en 367545e0, los 209 casos de `test-install-encargado.sh` pasaban también sin la protección que evita copiar enlaces (`not os.path.islink(path)` en `memory-index`). El caso del enlace solo miraba que la copia no fuera un enlace, y sin la protección llegaba como archivo común. Se volvió a correr el 2026-12-30: 209 de 209 con la protección y sin ella.

Las formas de shell y Python que esconden un fallo en el kit están en `rojo-que-falla-si-se-borra-lo-chequeado`. Para el reviewer, la regla es `revisar-que-el-test-falle`.
