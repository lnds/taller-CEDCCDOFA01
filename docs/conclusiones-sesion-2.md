# ---------------------
# Parte 0 - Preparación
# ---------------------
# Parte 0 - ITEM 5
root@67fdc6eee204:/work# make test
cd services/incidents && uv run pytest
Using CPython 3.12.16 interpreter at: /usr/local/bin/python3
Creating virtual environment at: .venv
      Built pager-incidents @ file:///work/services/incidents
Installed 36 packages in 583ms
..................................................................................                                                                   [100%]
82 passed in 4.46s
cd services/catalog && npm test

> pager-catalog@0.1.0 test
> vitest run


 RUN  v5.0.3 /work/services/catalog

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

 ✓ tests/services.test.ts (11 tests) 167ms
stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/shifts.test.ts (17 tests) 191ms

 Test Files  2 passed (2)
      Tests  28 passed (28)
   Start at  16:44:27
   Duration  1.52s (transform 55%, import 27%, tests 16%, worker 1%)

cd services/notifications && go test ./...
ok      github.com/lnds/pager/services/notifications    0.011s

# Parte 0 - ITEM 6
root@67fdc6eee204:/work# tarea/mutar.sh services/catalog/src/shifts.ts
SOBREVIVE  línea 8    «<=» por «<»
SOBREVIVE  línea 8    «<» por «<=»
MUERTO     línea 8    «&&» por «||»
SOBREVIVE  línea 20   «<» por «<=»
SOBREVIVE  línea 20   «&&» por «||»

Mutantes: 5   muertos: 1   sobreviven: 4   puntaje: 20 %

# Parte 0 - ITEM 7
root@67fdc6eee204:/work# cd /work/services/catalog && npm run coverage

> pager-catalog@0.1.0 coverage
> vitest run --coverage

 RUN  v5.0.3 /work/services/catalog
      Coverage enabled with v8

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/services.test.ts (11 tests) 126ms
 ✓ tests/shifts.test.ts (17 tests) 167ms

 Test Files  2 passed (2)
      Tests  28 passed (28)
   Start at  18:13:39
   Duration  1.26s (transform 39%, import 36%, tests 21%, worker 5%)

 % Coverage report from v8
----------------------|---------|----------|---------|---------|-----------------------------------------------------------
File                  | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
----------------------|---------|----------|---------|---------|-----------------------------------------------------------
All files             |   65.74 |       50 |    62.5 |   66.14 |
 app.ts               |    82.6 |    59.32 |      80 |   83.96 | 71,87,102,106-107,116-117,159,163-164,174,179-182,205-206
 domain.ts            |     100 |      100 |     100 |     100 |
 json.ts              |      50 |      100 |      50 |      50 | 8
 memory-repository.ts |   82.97 |       44 |      88 |   88.23 | 38-41,59
 repository.ts        |       0 |        0 |       0 |       0 | 26-133
 server.ts            |       0 |        0 |       0 |       0 | 6-22
 shifts.ts            |      80 |      100 |      80 |      80 | 15
----------------------|---------|----------|---------|---------|-----------------------------------------------------------
root@67fdc6eee204:/work/services/catalog#




# ---------------------------------
# Parte 1 - Un bug, de rojo a verde
# ---------------------------------
# Parte 1 - ITEM 1
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git apply tarea/01-prueba-que-falla.patch
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git diff --stat
 services/catalog/tests/shifts.test.ts | 4 ++++
 1 file changed, 4 insertions(+)

# Parte 1 - ITEM 2
# INI TERMINAL
root@67fdc6eee204:/work# cd /work/services/catalog && npm test

> pager-catalog@0.1.0 test
> vitest run

 RUN  v5.0.3 /work/services/catalog

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/services.test.ts (11 tests) 211ms
stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ❯ tests/shifts.test.ts (18 tests | 1 failed) 273ms
   ❯ isActiveOn (3)
     ✓ cubre un día intermedio 8ms
     ✓ no cubre un día anterior al turno 1ms
     × cubre el último día del turno 21ms
   ✓ currentShift (2)
     ✓ devuelve undefined si no hay turnos 2ms
     ✓ elige el turno vigente 1ms
   ✓ overlaps (1)
     ✓ detecta turnos que se cruzan 1ms
   ✓ POST /shifts (5)
     ✓ crea un turno 102ms
     ✓ responde 404 si el servicio no existe 7ms
     ✓ rechaza un correo inválido 11ms
     ✓ rechaza una fecha mal formada 8ms
     ✓ rechaza un turno que se cruza con el vigente 13ms
   ✓ GET /shifts (2)
     ✓ lista los turnos 12ms
     ✓ filtra por servicio 12ms
   ✓ GET /shifts/current/:serviceId (2)
     ✓ devuelve quien está de guardia hoy 17ms
     ✓ responde 404 si nadie está de guardia 9ms
   ✓ PUT /shifts/:id (3)
     ✓ cambia la persona del turno 23ms
     ✓ rechaza fechas invertidas 10ms
     ✓ responde 404 si el turno no existe 4ms

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯ Failed Tests 1 ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯

 FAIL  tests/shifts.test.ts > isActiveOn > cubre el último día del turno
AssertionError: expected false to be true // Object.is equality

- Expected
+ Received

- true
+ false

 ❯ tests/shifts.test.ts:24:45
     22|
     23|   it("cubre el último día del turno", () => {
     24|     expect(isActiveOn(shift, "2026-10-31")).toBe(true);
       |                                             ^
     25|   });
     26| });

 Test Files  1 failed | 1 passed (2)
      Tests  1 failed | 28 passed (29)
   Start at  21:12:34
   Duration  1.32s (transform 39%, import 36%, tests 24%, worker 1%)
# FIN TERMINAL

# Parte 1 - ITEM 3
Se creó un Pull Request desde la rama "tarea-2" hacia "main".

Anotamos los resultados del CI:
- "catalog-service": rojo, falló.
- "integration": gris, omitido (skipped).
- "incidents-service": verde, exitoso.
- "notifications-service": verde, exitoso.

El job que falla es "catalog-service".

# Parte 1 - ITEM 4
Prueba que falla:

- Archivo: "tests/shifts.test.ts"
- Grupo: "isActiveOn"
- Prueba: "cubre el último día del turno"

Resultado esperado:
"true"

Resultado obtenido:
"false"

Resumen de pruebas:
- 1 prueba falló.
- 28 pruebas pasaron.
- Total: 29 pruebas.

El fallo ocurre en:

"tests/shifts.test.ts:24"

La validación es:

"expect(isActiveOn(shift, "2026-10-31")).toBe(true);"

La función isActiveOn(...) está tratando el último día del turno como si no perteneciera al rango. 
Es probable que ocurra algo como:
date < endDate

y deberia considerar el último día:
date <= endDate


# Parte 1 - ITEM 5 (Aplicamos el parche)
# ACA COPIAMOS LA SALIDA DEL TERMINAL
# INI TERMINAL
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git apply tarea/02-correccion.patch
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git diff
diff --git a/services/catalog/src/shifts.ts b/services/catalog/src/shifts.ts
index 0986459..81d8658 100644
--- a/services/catalog/src/shifts.ts
+++ b/services/catalog/src/shifts.ts
@@ -5,7 +5,7 @@ import type { Shift } from "./domain.js";
  * comparar como texto porque el orden lexicográfico coincide con el cronológico.
  */
 export function isActiveOn(shift: Shift, day: string): boolean {
-  return shift.start_date <= day && day < shift.end_date;
+  return shift.start_date <= day && day <= shift.end_date;
 }

 /** El turno vigente en `day`; si hay más de uno, el que se registró primero. */
# FIN TERMINAL

# EXPLICACION
Se aplicó el parche "tarea/02-correccion.patch".

El cambio realizado fue en la función "isActiveOn" del archivo
"services/catalog/src/shifts.ts".

Antes se estaba validando el fin del turno con:
`day < shift.end_date`
y se corrigió por lo siguiente:
`day <= shift.end_date`

Podemos analizar que el último día del turno también se considera como un día activo.

# Parte 1 - ITEM 6
# INI TERMINAL
root@67fdc6eee204:/work/services/catalog# npm test

> pager-catalog@0.1.0 test
> vitest run


 RUN  v5.0.3 /work/services/catalog

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/services.test.ts (11 tests) 260ms
stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/shifts.test.ts (18 tests) 297ms

 Test Files  2 passed (2)
      Tests  29 passed (29)
   Start at  10:00:46
   Duration  2.14s (transform 43%, import 38%, tests 18%, worker 1%)

root@67fdc6eee204:/work/services/catalog#
# FIN TERMINAL

# EXPLICACION
Después de aplicar la corrección se ejecutaron nuevamente las pruebas con "npm test".

Antes:
- 1 prueba fallaba.
- 28 pruebas pasaban.
- La prueba fallida era: `isActiveOn > cubre el último día del turno`.

Después:
- 29 pruebas pasan.
- 0 pruebas fallan.
- 2 archivos de pruebas pasan correctamente.
La corrección permitió que el último día del turno sea considerado como parte válida del rango.

# Parte 1 - ITEM 7
Anota: antes de estos cambios el CI estaba en verde y el bug ya existía. ¿Qué te dice eso de un CI en verde? ¿Por qué conviene que la prueba llegue en un commit aparte, antes de la corrección?

# RESPUESTA:
Esto significaría que un CI en verde no necesariamente puede significar que el aplicativo no tenga bugs, sólo
significa que dichas pruebas definifidas pasaron. Cuando se agregó la prueba incluyendo la fecha "2026-10-31"
ahí recién el CI pudo detectar la falla en el aplicativo. Al agregar en "commit" separado, primero la prueba
pasa de verde a rojo (existe un bug); después aplicamos el parche (corrección del bug), aplicamos un segundo
"commit" y el CI vuelve a verde, o sea, la corrección solucionó dicho problema específico detectado.




# ----------------------------------------
# Parte 2 - ¿Las pruebas detectan cambios?
# ----------------------------------------
# Parte 2 - ITEM 1
# INICIO TERMINAL
root@67fdc6eee204:/work/services/catalog# cd /work && tarea/mutar.sh services/catalog/src/shifts.ts
SOBREVIVE  línea 8    «<=» por «<»
MUERTO     línea 8    «&&» por «||»
SOBREVIVE  línea 20   «<» por «<=»
SOBREVIVE  línea 20   «&&» por «||»

Mutantes: 4   muertos: 1   sobreviven: 3   puntaje: 25 %
# FIN TERMINAL

# COMPARACIÓN PARTE 0 V/S PARTE 2
# Mutantes muertos y sobrevivientes, antes y después, y el cambio.
Resultados Parte 0:
Mutantes    : 5
Muertos     : 1
Sobreviven  : 4
Puntaje     : 20%

Resultados Parte 2:
Mutantes    : 4
Muertos     : 1
Sobreviven  : 3
Puntaje     : 25%

Comparación:
- El total dde mutantes bajaron de 5 a 4
- Los mutantes muertos se mantuvieron en 1
- Los mutantes que sobrevivieron bajaron de 4 a 3
- Hubo una mejora de 20% a 25%

Conclusión:
Se puede observar que hubo una mejora pero, esta mejora, sigue siendo pequeña.
Además siguen existiendo 3 mutantes.

# Parte 2 - ITEM 2
# INICIO TERMINAL
root@67fdc6eee204:/work# cd /work/services/catalog && npm run coverage

> pager-catalog@0.1.0 coverage
> vitest run --coverage


 RUN  v5.0.3 /work/services/catalog
      Coverage enabled with v8

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/services.test.ts (11 tests) 259ms
 ✓ tests/shifts.test.ts (18 tests) 214ms

 Test Files  2 passed (2)
      Tests  29 passed (29)
   Start at  15:10:34
   Duration  2.66s (transform 54%, import 29%, tests 13%, worker 3%)

 % Coverage report from v8
----------------------|---------|----------|---------|---------|-----------------------------------------------------------
File                  | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
----------------------|---------|----------|---------|---------|-----------------------------------------------------------
All files             |   65.74 |       50 |    62.5 |   66.14 |
 app.ts               |    82.6 |    59.32 |      80 |   83.96 | 71,87,102,106-107,116-117,159,163-164,174,179-182,205-206
 domain.ts            |     100 |      100 |     100 |     100 |
 json.ts              |      50 |      100 |      50 |      50 | 8
 memory-repository.ts |   82.97 |       44 |      88 |   88.23 | 38-41,59
 repository.ts        |       0 |        0 |       0 |       0 | 26-133
 server.ts            |       0 |        0 |       0 |       0 | 6-22
 shifts.ts            |      80 |      100 |      80 |      80 | 15
----------------------|---------|----------|---------|---------|-----------------------------------------------------------
# FIN TERMINAL

# COMPARACIÓN CON PARTE 0 v/s PARTE 2
Resultados Parte 0 (para shifts.ts):
% Stmts : 80
% Branch: 100
% Funcs : 80
% Lines : 80
Uncovered Line #s   : 15
Pruebas             : Tests  28 passed (28)

Resultados Parte 2 (para shifts.ts):
% Stmts : 80
% Branch: 100 
% Funcs : 80
% Lines : 80  
Uncovered Line #s   : 15 
Pruebas             : Tests  29 passed (29)

Comparación y resultados:
# Cobertura de shifts.ts antes y después. ¿Cambió? ¿Estaba cubierto el código del bug cuando el bug existía?
# Una línea cubierta, ¿está verificada?
Despues de agregar la prueba y corregir el bugs se obtuvo un resultado similar, por lo
que se puede inferir que la cobertura de "shifts.ts" no cambio. Pero en la Parte 2 se agregó
un prueba que detectó un bug real según los resultados.
Acá podemos concluir que el código donde estaba el bug ya esta cubierto, pero existía una 
prueba de condición de borde donde se caía el aplicativo; con esto podemos inferir que una línea
cubierta no necesariamente está "correctamente verificada".

# Parte 2 - ITEM 3
root@67fdc6eee204:/work/services/catalog# cd /work/services/incidents && uv run pytest --cov=incidents

# INICIO TERMINAL (COMANDO A)
Name                          Stmts   Miss  Cover
-------------------------------------------------
src/incidents/__init__.py         0      0   100%
src/incidents/admin.py           50      6    88%
src/incidents/api.py            493     82    83%
src/incidents/clients.py         47     28    40%
src/incidents/config.py           9      0   100%
src/incidents/domain.py          67      0   100%
src/incidents/main.py             8      8     0%
src/incidents/memory.py          95     15    84%
src/incidents/notifier.py        57      9    84%
src/incidents/repository.py      99     67    32%
-------------------------------------------------
TOTAL                           925    215    77%
82 passed in 10.36s
# FIN TERMINAL (COMANDO A)

# INICIO TERMINAL (COMANDO B)
root@67fdc6eee204:/work/services/incidents# cd /work/services/notifications && go test -cover ./...
ok      github.com/lnds/pager/services/notifications    0.025s  coverage: 70.3% of statements
root@67fdc6eee204:/work/services/notifications#
# FIN TERMINAL (COMANDO B)

# Resultados obtenidos:
Incidentes:
82 pruebas pasaron y cobertura total de 77%.

# Notificaciones:
Hay una cobertura total de 70,3%

# Quedan mutantes que sobreviven. ¿Qué significa para el CI? ¿Qué le pedirías al equipo dueño de ese código?
Conclusiones y repuestas:
Todavía quedan 3 mutantes que sobreviven lo que significa que existen cambios de lógica que las pruebas 
actuales aún no detectan, por lo tanto el CI podría arrojar resultados en verde aunque existan otros casos
de errores. Por lo tanto yo suguiero al equipo de desarrollo del aplicativo agregar otras pruebas específicas relacionadas a los "mutantes sobrevivientes", por ejemplo condiciones de borde, fechas límites u otro similar.




# ---------------------------
# Parte 3 - Análisis estático
# ---------------------------
# root@67fdc6eee204:/work# km score
Code Health Score
──────────────────────────────────────────────────────────────────
 Project Score:  C (71.1)
 Files Analyzed: 23
 Total LOC:      2,679
──────────────────────────────────────────────────────────────────
 Dimension                 Weight   Score   Grade
──────────────────────────────────────────────────────────────────
 Cognitive Complexity         32%    34.0   F--
 Duplication                  21%    91.9   A
 Indentation Complexity       16%    87.0   A-
 Halstead Effort              21%    82.9   B
 File Size                    10%    95.8   A+
──────────────────────────────────────────────────────────────────

 Files Needing Attention (worst per-file scores, excl. duplication)
──────────────────────────────────────────────────────────────────
 Score  Grade  File                                       Issues
──────────────────────────────────────────────────────────────────
  42.1  F-     services/incidents/src/incidents/api.py    Cognitive: 399
  51.8  F      services/notifications/server.go           Cognitive: 52
  52.6  F      services/catalog/src/app.ts                Cognitive: 76
  55.7  F      ...ces/incidents/src/incidents/memory.py   Cognitive: 46
  61.5  D      ...incidents/src/incidents/static/app.js   Cognitive: 42
  64.8  D+     ...s/incidents/src/incidents/notifier.py   Cognitive: 35
  76.4  C+     ...ices/incidents/src/incidents/admin.py   Cognitive: 18
  78.1  B-     scripts/seed.py                            Cognitive: 16
  90.4  A      ...ices/catalog/src/memory-repository.ts
  90.7  A      tarea/mutar.sh
──────────────────────────────────────────────────────────────────

# root@67fdc6eee204:/work# km smells
Code Smells
──────────────────────────────────────────────────────────────────────────────────────
 File                                            Total  magic  long  param  todo  comm
──────────────────────────────────────────────────────────────────────────────────────
 services/incidents/src/incidents/api.py            79     78     1      0     0     0
 services/catalog/src/app.ts                        23     22     1      0     0     0
 services/incidents/src/incidents/repository.py     14      3     0     11     0     0
 services/incidents/src/incidents/static/app.js      9      9     0      0     0     0
 services/incidents/src/incidents/memory.py          7      2     0      5     0     0
 services/incidents/src/incidents/notifier.py        6      4     1      1     0     0
 services/incidents/src/incidents/clients.py         5      5     0      0     0     0
 services/notifications/server.go                    2      1     1      0     0     0
 scripts/seed.py                                     1      0     1      0     0     0
 services/catalog/src/json.ts                        1      1     0      0     0     0
──────────────────────────────────────────────────────────────────────────────────────
 Total (10 files)                                  147    125     5     17     0     0

# root@67fdc6eee204:/work# km infra smells
Infrastructure smells — security smells of infrastructure code
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 File                      Line  Smell              Detail
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 compose.yaml              9     Hard-coded secret  `POSTGRES_PASSWORD` holds a literal
 compose.yaml              25    Hard-coded secret  `POSTGRES_PASSWORD` holds a literal
 compose.yaml              57    Hard-coded secret  `NOTIFICATIONS_API_KEY` holds a literal
 compose.yaml              83    Hard-coded secret  `NOTIFICATIONS_API_KEY` holds a literal
 compose.yaml              84    Hard-coded secret  `ADMIN_TOKEN` holds a literal
 .github/workflows/ci.yml  24    Unpinned           action `actions/checkout@v4` is not pinned to a commit
 .github/workflows/ci.yml  25    Unpinned           action `astral-sh/setup-uv@v6` is not pinned to a commit
 .github/workflows/ci.yml  40    Unpinned           action `actions/checkout@v4` is not pinned to a commit
 .github/workflows/ci.yml  41    Unpinned           action `actions/setup-node@v4` is not pinned to a commit
 .github/workflows/ci.yml  50    Unpinned           action `actions/upload-artifact@v4` is not pinned to a commit
 .github/workflows/ci.yml  62    Unpinned           action `actions/checkout@v4` is not pinned to a commit
 .github/workflows/ci.yml  63    Unpinned           action `actions/setup-go@v5` is not pinned to a commit
 .github/workflows/ci.yml  70    Unpinned           action `actions/upload-artifact@v4` is not pinned to a commit
 .github/workflows/ci.yml  80    Unpinned           action `actions/checkout@v4` is not pinned to a commit
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 14 smells in 2 of 6 files: hard-coded secret 5, unpinned 9

# Resultados:
 Project Score          : C (71.1)
 Archivos analizados    : 23
 Total LOC              : 2,679

# Los 3 archivos con peor nota
Archivo : `services/incidents/src/incidents/api.py`
Puntaje : 42.1
Nota    : F-
Principal problema: complejidad cognitiva (399)

Archivo : `services/notifications/server.go`
Puntaje : 51.8
Nota    : F
Principal problema: complejidad cognitiva (52)

Archivo : `services/catalog/src/app.ts`
Puntaje : 52.6
Nota    : F
Principal problema: complejidad cognitiva (76)

El tipo de hallazco mas frecuente es "Complejidad cognitiva" con:
Peso            : 32%
Puntuación      : 34.0
Calificación    : F--

# Tipo de hallazgo más frecuente encontrado
El hallazgo mas frecuente es "magic" con 125 coincidencias de 147 code smells. 

# Qué es un riesgo real y qué es ruido
`POSTGRES_PASSWORD` (smell "Hard-coded secret"):
Es un riesgo real ya que una contraseña escrita directamente (por ejemplo en un archivo compose) puede quedar 
expuesta en el repositorio y expuesta a personas que no corresponden que la vean.

`NOTIFICATIONS_API_KEY` (smell "Hard-coded secret"):
Es un riesgo real ya que una clave de API KEY almacenada como literal podría ser vista por alguna persona que 
tenga acceso al código. Por ejemplo una API KEY de Google y puede ser robada y mal utilizada.

`ADMIN_TOKEN` (smell "Hard-coded secret"):
Es un riesgo porque un token administrativo visible y expuesto permitiía acceso privilegiado a personas que no
corresonden.

Los "Unpinned" pueden consideranse como ruido porque, si bien no son falsos positivos, son menos críticos ya que
hacen referencia, por ejemplo, a versiones deprecadas de código u tras cosas de menor peligro para el aplicativo.




# ---------------------------------
# Parte 4 - Dependencias y secretos
# ---------------------------------
# Parte 4  - ITEM 1 (Dependencias de catalog)
# Respuesta (terminal "Herramientas") de consulta base de vulnerabildades (incluyendo dependencias de desarrollo)
root@67fdc6eee204:/work# cd /work/services/catalog && npm audit
# npm audit report
@hono/node-server  2.0.0 - 2.1.5
Severity: moderate
@hono/node-server: Backslash in the request path is parsed as a path separator, bypassing path-based access control at a reverse proxy - https://github.com/advisories/GHSA-jpvv-r467-5p4w
@hono/node-server: Unhandled `ECONNRESET` on the socket during an asynchronous WebSocket upgrade crashes the process - https://github.com/advisories/GHSA-qv5m-9pm6-hqp3
fix available via `npm audit fix --force`
Will install @hono/node-server@2.1.11, which is outside the stated dependency range
node_modules/@hono/node-server

hono  <=4.13.15
Severity: moderate
Hono: `mount()` and `app.mount()` can forward a path that bypasses middleware scoped inside the mount prefix - https://github.com/advisories/GHSA-4m76-xfj5-7975
Hono: RegExpRouter skips wildcard middleware for some route sets and for paths with an encoded line terminator - https://github.com/advisories/GHSA-h7mg-cq63-vhpq
Hono: `csrf()` does not check requests sent by hyperlink auditing (`text/ping`) - https://github.com/advisories/GHSA-46wx-v44x-9hh2
Hono: `validator('form')` skips validation for `multipart/form-data` requests with extra parameters - https://github.com/advisories/GHSA-4h7h-rv7c-7m2v
Hono: `css` helper does not escape a closing tag split between the template and an interpolated value, allowing HTML injection - https://github.com/advisories/GHSA-3gg2-335m-rxc6
fix available via `npm audit fix --force`
Will install hono@4.13.23, which is outside the stated dependency range
node_modules/hono

vite  8.3.0 - 8.3.2
Severity: high
launch-editor: escapeCmdArgs() omits % escaping on Windows - https://github.com/advisories/GHSA-698v-4r3x-3vcv
launch-editor: Editor CLI flag misinterpretation causing arbitrary command execution for some editors - https://github.com/advisories/GHSA-r825-w8mm-5pxw
launch-editor: `fs.existsSync()` existence check can be bypassed on Windows - https://github.com/advisories/GHSA-587h-7wmj-h5pm
Vite: Cross origin script execution through Vite custom middleware - https://github.com/advisories/GHSA-9jrq-w75r-8gcw
Vite: Files outside `server.fs.allow` could be served when project paths match system paths on non-Windows machine - https://github.com/advisories/GHSA-rq7h-c2jc-7f22
Vite: First 4 bytes of files outside of `server.fs` setting is exposed by `?vite-wasm-instance` - https://github.com/advisories/GHSA-vfpm-58rq-9qcg
fix available via `npm audit fix`
node_modules/vite

zod  <4.6.6
Severity: high
Zod can exhaust memory while validating oversized constrained collections - https://github.com/advisories/GHSA-mrhx-c7xc-m3w5
fix available via `npm audit fix --force`
Will install zod@4.6.7, which is outside the stated dependency range
node_modules/zod

4 vulnerabilities (2 moderate, 2 high)

To address issues that do not require attention, run:
  npm audit fix

To address all issues, run:
  npm audit fix --force

# Vulnerabilidades (incluyendo dependencias de desarrollo)
Vulnerabilidades totales    : 4
Moderadas                   : 2
Altas                       : 2

# 2 Vulnerabilidades altas (incluyendo dependencias de desarrollo)
`vite` (Severidad: high):
Brechas de seguridad relacionadas con ejecución de comandos, acceso a archivos y ejecución de scripts.

`zod` (Severidad: high):
Puede provocar agotamiento de memoria al validar colecciones sobredimensionadas.


# Respuesta (terminal "Herramientas") consulta base de vulnerabildades ("NO" incluyendo dependencias de desarrollo)
root@67fdc6eee204:/work/services/catalog# npm audit --omit=dev
# npm audit report

@hono/node-server  2.0.0 - 2.1.5
Severity: moderate
@hono/node-server: Backslash in the request path is parsed as a path separator, bypassing path-based access control at a reverse proxy - https://github.com/advisories/GHSA-jpvv-r467-5p4w
@hono/node-server: Unhandled `ECONNRESET` on the socket during an asynchronous WebSocket upgrade crashes the process - https://github.com/advisories/GHSA-qv5m-9pm6-hqp3
fix available via `npm audit fix --force`
Will install @hono/node-server@2.1.11, which is outside the stated dependency range
node_modules/@hono/node-server

hono  <=4.13.15
Severity: moderate
Hono: `mount()` and `app.mount()` can forward a path that bypasses middleware scoped inside the mount prefix - https://github.com/advisories/GHSA-4m76-xfj5-7975
Hono: RegExpRouter skips wildcard middleware for some route sets and for paths with an encoded line terminator - https://github.com/advisories/GHSA-h7mg-cq63-vhpq
Hono: `csrf()` does not check requests sent by hyperlink auditing (`text/ping`) - https://github.com/advisories/GHSA-46wx-v44x-9hh2
Hono: `validator('form')` skips validation for `multipart/form-data` requests with extra parameters - https://github.com/advisories/GHSA-4h7h-rv7c-7m2v
Hono: `css` helper does not escape a closing tag split between the template and an interpolated value, allowing HTML injection - https://github.com/advisories/GHSA-3gg2-335m-rxc6
fix available via `npm audit fix --force`
Will install hono@4.13.23, which is outside the stated dependency range
node_modules/hono

zod  <4.6.6
Severity: high
Zod can exhaust memory while validating oversized constrained collections - https://github.com/advisories/GHSA-mrhx-c7xc-m3w5
fix available via `npm audit fix --force`
Will install zod@4.6.7, which is outside the stated dependency range

# Vulnerabilidades (excluyendo dependencias de desarrollo)
Vulnerabilidades totales    : 3
Moderadas                   : 2
Altas                       : 1

# 1 Vulnerabilidad alta (excluyendo dependencias de desarrollo)
`zod` (Severidad: high):
Puede provocar agotamiento de memoria al validar colecciones sobredimensionadas.

# Respuesta:
Al excluir las dependencias de desarrollo, las vulnerabilidades bajan de 4 a 3.
Desaparece la brecha `vite`, por lo tanto, podemos inferir que esta corresponde a una 
dependencia de desarrollo. Además, podemos concluir que es más importante atender la 
vulnerabilidad `zod` porque sigue apareciendo al excluir dependencias de desarrollo.

# Parte 4  - ITEM 2 (Dependencias de incidents)
root@67fdc6eee204:/work/services/catalog# cd /work/services/incidents
root@67fdc6eee204:/work/services/incidents# uv export --frozen --no-dev --no-hashes --no-emit-project -o /tmp/req.txt
# This file was autogenerated by uv via the following command:
# uv export --frozen --no-dev --no-hashes --no-emit-project -o /tmp/req.txt
annotated-doc==0.0.5
    # via fastapi
annotated-types==0.8.0
    # via pydantic
anyio==4.15.1
    # via
    #   httpx
    #   starlette
    #   watchfiles
certifi==2026.7.22
    # via
    #   httpcore
    #   httpx
click==8.5.0
    # via uvicorn
fastapi==0.142.2
    # via pager-incidents
h11==0.16.0
    # via
    #   httpcore
    #   uvicorn
httpcore==1.0.9
    # via httpx
httptools==0.8.0
    # via uvicorn
httpx==0.28.1
    # via pager-incidents
idna==3.20
    # via
    #   anyio
    #   httpx
opentelemetry-api==1.45.0
    # via fastapi
prometheus-client==0.26.0
    # via pager-incidents
psycopg==3.3.6
    # via pager-incidents
psycopg-binary==3.3.6 ; implementation_name != 'pypy'
    # via psycopg
psycopg-pool==3.3.3
    # via psycopg
pydantic==2.13.5
    # via fastapi
pydantic-core==2.46.5
    # via pydantic
python-dotenv==1.2.4
    # via uvicorn
pyyaml==6.0.3
    # via uvicorn
starlette==1.7.0
    # via fastapi
typing-extensions==4.16.0
    # via
    #   anyio
    #   fastapi
    #   opentelemetry-api
    #   psycopg
    #   psycopg-pool
    #   pydantic
    #   pydantic-core
    #   starlette
    #   typing-inspection
typing-inspection==0.4.4
    # via
    #   fastapi
    #   pydantic
tzdata==2026.5 ; sys_platform == 'win32'
    # via psycopg
uvicorn==0.54.0
    # via pager-incidents
uvloop==0.23.0 ; platform_python_implementation != 'PyPy' and sys_platform != 'cygwin' and sys_platform != 'win32'
    # via uvicorn
watchfiles==1.3.0
    # via uvicorn
websockets==17.2
    # via uvicorn

# root@67fdc6eee204:/work/services/incidents# pip-audit -r /tmp/req.txt --no-deps --disable-pip
WARNING:pip_audit._cli:--no-deps is supported, but users are encouraged to fully hash their pinned dependencies
WARNING:pip_audit._cli:Consider using a tool like `pip-compile`: https://pip-tools.readthedocs.io/en/latest/#using-hashes
Found 4 known vulnerabilities in 2 packages
Name              Version   ID              Fix Versions
----------------- --------- --------------- ------------
certifi           2026.7.22 PYSEC-2026-4320 2026.10.18
certifi           2026.7.22 PYSEC-2026-4320 2026.10.18
opentelemetry-api 1.45.0    CVE-2026-114603 1.45.1
opentelemetry-api 1.45.0    CVE-2026-126360 1.45.2

# Resultados (Dependencias de incidents):
Se realizó un análisis de las dependencias de producción con `pip-audit`.

Vulnerabilidades conocidas  : 4
Paquetes afectados          : 2

Los paquetes que están afectados son:

Nombre paquete          : `certifi 2026.7.22`
ID paquete              : PYSEC-2026-4320
Versión de corrección   : 2026.10.18

Nombre paquete          : `opentelemetry-api 1.45.0`
ID paquete              : CVE-2026-126360
Versión de corrección   : 1.45.2

# Parte 4  - ITEM 3 (Dependencias de notifications)
# root@67fdc6eee204:/work/services/incidents# cd /work/services/notifications && govulncheck ./...
=== Symbol Results ===

Vulnerability #1: GO-2026-6859
    HTTP/1 server crash due to MaxBytesReader header race in net/http
  More info: https://pkg.go.dev/vuln/GO-2026-6859
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.26.11
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #2: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.Header.Del
      #3: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.Header.Get
      #4: main.go:19:31: notifications.main calls http.ListenAndServe
      #5: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #6: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Close
      #7: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #8: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #9: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #10: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #11: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #12: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #13: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #14: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.expectContinueReader.Close
      #15: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #16: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #17: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #18: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #19: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #20: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readTrackingBody.Close
      #21: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #22: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #23: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error

Vulnerability #2: GO-2026-6809
    Distrust compromised intermediate certificates in crypto/x509
  More info: https://pkg.go.dev/vuln/GO-2026-6809
  Standard library
    Found in: crypto/x509@go1.23.12
    Fixed in: crypto/x509@go1.26.10
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.Verify

Vulnerability #3: GO-2026-6617
    HTTP/2 server crash due to HPACK encoder race in net/http
  More info: https://pkg.go.dev/vuln/GO-2026-6617
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.26.9
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #2: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #3: main.go:19:31: notifications.main calls http.ListenAndServe
      #4: main.go:19:31: notifications.main calls http.ListenAndServe
      #5: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #6: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #7: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #8: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #9: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #10: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #11: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #12: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #13: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #14: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #15: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #16: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #17: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #18: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #19: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #20: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #21: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #22: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #23: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ConnectionError.Error
      #24: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ConnectionError.Error
      #25: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ErrCode.String
      #26: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ErrCode.String
      #27: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameHeader.String
      #28: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameHeader.String
      #29: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameType.String
      #30: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameType.String
      #31: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameWriteRequest.String
      #32: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameWriteRequest.String
      #33: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2GoAwayError.Error
      #34: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2GoAwayError.Error
      #35: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2Setting.String
      #36: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2Setting.String
      #37: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2SettingID.String
      #38: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2SettingID.String
      #39: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2StreamError.Error
      #40: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2StreamError.Error
      #41: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2chunkWriter.Write
      #42: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2chunkWriter.Write
      #43: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2connError.Error
      #44: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2connError.Error
      #45: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2duplicatePseudoHeaderError.Error
      #46: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2duplicatePseudoHeaderError.Error
      #47: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2gzipReader.Read
      #48: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2gzipReader.Read
      #49: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldNameError.Error
      #50: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldNameError.Error
      #51: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldValueError.Error
      #52: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldValueError.Error
      #53: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2pseudoHeaderError.Error
      #54: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2pseudoHeaderError.Error
      #55: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2responseWriter.Write
      #56: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2responseWriter.Write
      #57: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2responseWriter.WriteString
      #58: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2responseWriter.WriteString
      #59: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2stickyErrWriter.Write
      #60: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2stickyErrWriter.Write
      #61: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2transportResponseBody.Read
      #62: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2transportResponseBody.Read
      #63: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2writeData.String
      #64: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2writeData.String
      #65: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #66: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #67: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #68: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #69: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #70: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #71: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #72: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #73: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #74: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #75: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #76: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #77: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error
      #78: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error

Vulnerability #4: GO-2026-6613
    HTTP/1 server connection desynchronization after 2xx CONNECT response in
    net/http
  More info: https://pkg.go.dev/vuln/GO-2026-6613
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.26.9
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #2: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.Header.Del
      #3: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.Header.Get
      #4: main.go:19:31: notifications.main calls http.ListenAndServe
      #5: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #6: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Close
      #7: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #8: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #9: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #10: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #11: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #12: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #13: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #14: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.expectContinueReader.Close
      #15: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #16: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #17: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #18: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #19: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #20: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readTrackingBody.Close
      #21: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #22: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #23: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error

Vulnerability #5: GO-2026-6612
    Double flow control refund on HTTP/2 server streams in net/http
  More info: https://pkg.go.dev/vuln/GO-2026-6612
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.26.9
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #2: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #3: main.go:19:31: notifications.main calls http.ListenAndServe
      #4: main.go:19:31: notifications.main calls http.ListenAndServe
      #5: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #6: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #7: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #8: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #9: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #10: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #11: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #12: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #13: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #14: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #15: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #16: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #17: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #18: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #19: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #20: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #21: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #22: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #23: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ConnectionError.Error
      #24: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ConnectionError.Error
      #25: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ErrCode.String
      #26: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ErrCode.String
      #27: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameHeader.String
      #28: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameHeader.String
      #29: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameType.String
      #30: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameType.String
      #31: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameWriteRequest.String
      #32: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameWriteRequest.String
      #33: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2GoAwayError.Error
      #34: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2GoAwayError.Error
      #35: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2Setting.String
      #36: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2Setting.String
      #37: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2SettingID.String
      #38: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2SettingID.String
      #39: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2StreamError.Error
      #40: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2StreamError.Error
      #41: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2chunkWriter.Write
      #42: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2chunkWriter.Write
      #43: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2connError.Error
      #44: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2connError.Error
      #45: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2duplicatePseudoHeaderError.Error
      #46: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2duplicatePseudoHeaderError.Error
      #47: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2gzipReader.Read
      #48: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2gzipReader.Read
      #49: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldNameError.Error
      #50: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldNameError.Error
      #51: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldValueError.Error
      #52: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldValueError.Error
      #53: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2pseudoHeaderError.Error
      #54: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2pseudoHeaderError.Error
      #55: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2responseWriter.Write
      #56: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2responseWriter.Write
      #57: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2responseWriter.WriteString
      #58: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2responseWriter.WriteString
      #59: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2stickyErrWriter.Write
      #60: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2stickyErrWriter.Write
      #61: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2transportResponseBody.Read
      #62: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2transportResponseBody.Read
      #63: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2writeData.String
      #64: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2writeData.String
      #65: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #66: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #67: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #68: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #69: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #70: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #71: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #72: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #73: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #74: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #75: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #76: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #77: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error
      #78: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error

Vulnerability #6: GO-2026-6611
    Excessive CPU consumption from repeated initial window changes in net/http
  More info: https://pkg.go.dev/vuln/GO-2026-6611
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.26.9
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #2: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #3: main.go:19:31: notifications.main calls http.ListenAndServe
      #4: main.go:19:31: notifications.main calls http.ListenAndServe
      #5: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #6: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #7: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #8: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #9: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #10: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #11: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #12: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #13: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #14: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #15: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #16: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #17: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #18: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #19: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #20: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #21: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #22: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #23: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ConnectionError.Error
      #24: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ConnectionError.Error
      #25: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ErrCode.String
      #26: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ErrCode.String
      #27: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameHeader.String
      #28: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameHeader.String
      #29: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameType.String
      #30: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameType.String
      #31: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameWriteRequest.String
      #32: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameWriteRequest.String
      #33: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2GoAwayError.Error
      #34: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2GoAwayError.Error
      #35: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2Setting.String
      #36: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2Setting.String
      #37: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2SettingID.String
      #38: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2SettingID.String
      #39: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2StreamError.Error
      #40: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2StreamError.Error
      #41: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2chunkWriter.Write
      #42: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2chunkWriter.Write
      #43: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2connError.Error
      #44: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2connError.Error
      #45: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2duplicatePseudoHeaderError.Error
      #46: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2duplicatePseudoHeaderError.Error
      #47: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2gzipReader.Read
      #48: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2gzipReader.Read
      #49: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldNameError.Error
      #50: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldNameError.Error
      #51: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldValueError.Error
      #52: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldValueError.Error
      #53: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2pseudoHeaderError.Error
      #54: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2pseudoHeaderError.Error
      #55: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2responseWriter.Write
      #56: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2responseWriter.Write
      #57: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2responseWriter.WriteString
      #58: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2responseWriter.WriteString
      #59: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2stickyErrWriter.Write
      #60: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2stickyErrWriter.Write
      #61: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2transportResponseBody.Read
      #62: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2transportResponseBody.Read
      #63: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2writeData.String
      #64: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2writeData.String
      #65: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #66: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #67: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #68: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #69: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #70: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #71: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #72: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #73: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #74: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #75: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #76: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #77: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error
      #78: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error

Vulnerability #7: GO-2026-6610
    HTTP/2 transport accepts malformed framing-related headers in net/http
  More info: https://pkg.go.dev/vuln/GO-2026-6610
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.26.9
    Example traces found:
      #1: server.go:58:26: notifications.deliverWebhook calls http.Client.Post
      #2: server.go:58:26: notifications.deliverWebhook calls http.Client.Post

Vulnerability #8: GO-2026-6608
    Memory limit bypass when parsing MIME headers in net/textproto,
    mime/multipart
  More info: https://pkg.go.dev/vuln/GO-2026-6608
  Standard library
    Found in: net/textproto@go1.23.12
    Fixed in: net/textproto@go1.26.9
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls textproto.Reader.ReadMIMEHeader

Vulnerability #9: GO-2026-6607
    Reject malformed ECH outer extension references in crypto/tls
  More info: https://pkg.go.dev/vuln/GO-2026-6607
  Standard library
    Found in: crypto/tls@go1.23.12
    Fixed in: crypto/tls@go1.26.9
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.HandshakeContext
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Read
      #3: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Write
      #4: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls tls.Dialer.DialContext

Vulnerability #10: GO-2026-6605
    HTTP/1 client connection desynchronization after CONNECT rejection in
    net/http
  More info: https://pkg.go.dev/vuln/GO-2026-6605
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.26.9
    Example traces found:
      #1: server.go:58:26: notifications.deliverWebhook calls http.Client.Post

Vulnerability #11: GO-2026-6603
    HTTP/2 server memory exhaustion due to Trailer headers in net/http
  More info: https://pkg.go.dev/vuln/GO-2026-6603
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.26.9
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #2: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.CanonicalHeaderKey
      #3: main.go:19:31: notifications.main calls http.ListenAndServe
      #4: main.go:19:31: notifications.main calls http.ListenAndServe
      #5: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #6: server.go:71:16: notifications.NewServer calls http.ServeMux.HandleFunc
      #7: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #8: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.body.Read
      #9: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #10: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bodyEOFSignal.Read
      #11: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #12: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.bufioFlushWriter.Write
      #13: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #14: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.cancelTimerBody.Read
      #15: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #16: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.checkConnErrorWriter.Write
      #17: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #18: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.chunkWriter.Write
      #19: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #20: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.connReader.Read
      #21: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #22: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.gzipReader.Read
      #23: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ConnectionError.Error
      #24: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ConnectionError.Error
      #25: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ErrCode.String
      #26: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2ErrCode.String
      #27: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameHeader.String
      #28: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameHeader.String
      #29: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameType.String
      #30: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameType.String
      #31: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameWriteRequest.String
      #32: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2FrameWriteRequest.String
      #33: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2GoAwayError.Error
      #34: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2GoAwayError.Error
      #35: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2Setting.String
      #36: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2Setting.String
      #37: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2SettingID.String
      #38: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2SettingID.String
      #39: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2StreamError.Error
      #40: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2StreamError.Error
      #41: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2chunkWriter.Write
      #42: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2chunkWriter.Write
      #43: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2connError.Error
      #44: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2connError.Error
      #45: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2duplicatePseudoHeaderError.Error
      #46: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2duplicatePseudoHeaderError.Error
      #47: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2gzipReader.Read
      #48: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2gzipReader.Read
      #49: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldNameError.Error
      #50: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldNameError.Error
      #51: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldValueError.Error
      #52: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2headerFieldValueError.Error
      #53: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2pseudoHeaderError.Error
      #54: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2pseudoHeaderError.Error
      #55: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2responseWriter.Write
      #56: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2responseWriter.Write
      #57: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2responseWriter.WriteString
      #58: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2responseWriter.WriteString
      #59: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2stickyErrWriter.Write
      #60: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2stickyErrWriter.Write
      #61: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2transportResponseBody.Read
      #62: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.http2transportResponseBody.Read
      #63: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2writeData.String
      #64: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.http2writeData.String
      #65: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #66: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.loggingConn.Write
      #67: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #68: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.onceCloseListener.Close
      #69: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #70: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.persistConn.Read
      #71: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #72: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.persistConnWriter.Write
      #73: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #74: main.go:12:19: notifications.main calls os.Getenv, which eventually calls http.readWriteCloserBody.Read
      #75: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #76: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.response.Write
      #77: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error
      #78: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls http.transportReadFromServerError.Error

Vulnerability #12: GO-2026-6218
    Avoid quadratic complexity in resolvePath in net/url
  More info: https://pkg.go.dev/vuln/GO-2026-6218
  Standard library
    Found in: net/url@go1.23.12
    Fixed in: net/url@go1.25.13
    Example traces found:
      #1: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls url.URL.Parse

Vulnerability #13: GO-2026-6090
    Limit handshake messages we are willing to accept post-handshake in
    crypto/tls
  More info: https://pkg.go.dev/vuln/GO-2026-6090
  Standard library
    Found in: crypto/tls@go1.23.12
    Fixed in: crypto/tls@go1.25.13
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.HandshakeContext
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Read
      #3: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Write
      #4: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls tls.Dialer.DialContext

Vulnerability #14: GO-2026-6089
    Apply ReadHeaderTimeout when doing unencrypted HTTP/2 check in net/http
  More info: https://pkg.go.dev/vuln/GO-2026-6089
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.25.13
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe

Vulnerability #15: GO-2026-5972
    Enforce maximum recursion depth in encoding/asn1
  More info: https://pkg.go.dev/vuln/GO-2026-5972
  Standard library
    Found in: encoding/asn1@go1.23.12
    Fixed in: encoding/asn1@go1.25.13
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls asn1.Unmarshal

Vulnerability #16: GO-2026-5856
    Invoking Encrypted Client Hello privacy leak in crypto/tls
  More info: https://pkg.go.dev/vuln/GO-2026-5856
  Standard library
    Found in: crypto/tls@go1.23.12
    Fixed in: crypto/tls@go1.25.12
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.HandshakeContext
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Read
      #3: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Write
      #4: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls tls.Dialer.DialContext

Vulnerability #17: GO-2026-5039
    Arbitrary inputs are included in errors without any escaping in
    net/textproto
  More info: https://pkg.go.dev/vuln/GO-2026-5039
  Standard library
    Found in: net/textproto@go1.23.12
    Fixed in: net/textproto@go1.25.11
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls textproto.Reader.ReadMIMEHeader

Vulnerability #18: GO-2026-5037
    Inefficient candidate hostname parsing in crypto/x509
  More info: https://pkg.go.dev/vuln/GO-2026-5037
  Standard library
    Found in: crypto/x509@go1.23.12
    Fixed in: crypto/x509@go1.25.11
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.Verify
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.VerifyHostname
      #3: main.go:20:15: notifications.main calls slog.Logger.Error, which eventually calls x509.HostnameError.Error

Vulnerability #19: GO-2026-5026
    Invoking failure to reject ASCII-only Punycode-encoded labels in
    golang.org/x/net/idna
  More info: https://pkg.go.dev/vuln/GO-2026-5026
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.25.13
    Example traces found:
      #1: server.go:58:26: notifications.deliverWebhook calls http.Client.Post

Vulnerability #20: GO-2026-4971
    Panic in Dial and LookupPort when handling NUL byte on Windows in net
  More info: https://pkg.go.dev/vuln/GO-2026-4971
  Standard library
    Found in: net@go1.23.12
    Fixed in: net@go1.25.10
    Example traces found:
      #1: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls net.Dialer.DialContext
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls net.Listen

Vulnerability #21: GO-2026-4947
    Unexpected work during chain building in crypto/x509
  More info: https://pkg.go.dev/vuln/GO-2026-4947
  Standard library
    Found in: crypto/x509@go1.23.12
    Fixed in: crypto/x509@go1.25.9
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.Verify

Vulnerability #22: GO-2026-4946
    Inefficient policy validation in crypto/x509
  More info: https://pkg.go.dev/vuln/GO-2026-4946
  Standard library
    Found in: crypto/x509@go1.23.12
    Fixed in: crypto/x509@go1.25.9
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.Verify

Vulnerability #23: GO-2026-4918
    Infinite loop in HTTP/2 transport when given bad SETTINGS_MAX_FRAME_SIZE in
    net/http/internal/http2 in golang.org/x/net
  More info: https://pkg.go.dev/vuln/GO-2026-4918
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.25.10
    Example traces found:
      #1: server.go:58:26: notifications.deliverWebhook calls http.Client.Post

Vulnerability #24: GO-2026-4870
    Unauthenticated TLS 1.3 KeyUpdate record can cause persistent connection
    retention and DoS in crypto/tls
  More info: https://pkg.go.dev/vuln/GO-2026-4870
  Standard library
    Found in: crypto/tls@go1.23.12
    Fixed in: crypto/tls@go1.25.9
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.HandshakeContext
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Read
      #3: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Write
      #4: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls tls.Dialer.DialContext

Vulnerability #25: GO-2026-4601
    Incorrect parsing of IPv6 host literals in net/url
  More info: https://pkg.go.dev/vuln/GO-2026-4601
  Standard library
    Found in: net/url@go1.23.12
    Fixed in: net/url@go1.25.8
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls url.Parse
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls url.ParseRequestURI
      #3: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls url.URL.Parse

Vulnerability #26: GO-2026-4341
    Memory exhaustion in query parameter parsing in net/url
  More info: https://pkg.go.dev/vuln/GO-2026-4341
  Standard library
    Found in: net/url@go1.23.12
    Fixed in: net/url@go1.24.12
    Example traces found:
      #1: server.go:179:22: notifications.NewServer calls url.URL.Query

Vulnerability #27: GO-2026-4340
    Handshake messages may be processed at the incorrect encryption level in
    crypto/tls
  More info: https://pkg.go.dev/vuln/GO-2026-4340
  Standard library
    Found in: crypto/tls@go1.23.12
    Fixed in: crypto/tls@go1.24.12
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.HandshakeContext
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Read
      #3: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Write
      #4: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls tls.Dialer.DialContext

Vulnerability #28: GO-2026-4337
    Unexpected session resumption in crypto/tls
  More info: https://pkg.go.dev/vuln/GO-2026-4337
  Standard library
    Found in: crypto/tls@go1.23.12
    Fixed in: crypto/tls@go1.24.13
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.HandshakeContext
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Read
      #3: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Write
      #4: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls tls.Dialer.DialContext

Vulnerability #29: GO-2025-4175
    Improper application of excluded DNS name constraints when verifying
    wildcard names in crypto/x509
  More info: https://pkg.go.dev/vuln/GO-2025-4175
  Standard library
    Found in: crypto/x509@go1.23.12
    Fixed in: crypto/x509@go1.24.11
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.Verify

Vulnerability #30: GO-2025-4155
    Excessive resource consumption when printing error string for host
    certificate validation in crypto/x509
  More info: https://pkg.go.dev/vuln/GO-2025-4155
  Standard library
    Found in: crypto/x509@go1.23.12
    Fixed in: crypto/x509@go1.24.11
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.Verify
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.VerifyHostname

Vulnerability #31: GO-2025-4013
    Panic when validating certificates with DSA public keys in crypto/x509
  More info: https://pkg.go.dev/vuln/GO-2025-4013
  Standard library
    Found in: crypto/x509@go1.23.12
    Fixed in: crypto/x509@go1.24.8
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.Verify

Vulnerability #32: GO-2025-4012
    Lack of limit when parsing cookies can cause memory exhaustion in net/http
  More info: https://pkg.go.dev/vuln/GO-2025-4012
  Standard library
    Found in: net/http@go1.23.12
    Fixed in: net/http@go1.24.8
    Example traces found:
      #1: server.go:58:26: notifications.deliverWebhook calls http.Client.Post

Vulnerability #33: GO-2025-4011
    Parsing DER payload can cause memory exhaustion in encoding/asn1
  More info: https://pkg.go.dev/vuln/GO-2025-4011
  Standard library
    Found in: encoding/asn1@go1.23.12
    Fixed in: encoding/asn1@go1.24.8
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls asn1.Unmarshal

Vulnerability #34: GO-2025-4010
    Insufficient validation of bracketed IPv6 hostnames in net/url
  More info: https://pkg.go.dev/vuln/GO-2025-4010
  Standard library
    Found in: net/url@go1.23.12
    Fixed in: net/url@go1.24.8
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls url.Parse
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls url.ParseRequestURI
      #3: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls url.URL.Parse

Vulnerability #35: GO-2025-4009
    Quadratic complexity when parsing some invalid inputs in encoding/pem
  More info: https://pkg.go.dev/vuln/GO-2025-4009
  Standard library
    Found in: encoding/pem@go1.23.12
    Fixed in: encoding/pem@go1.24.8
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls pem.Decode

Vulnerability #36: GO-2025-4008
    ALPN negotiation error contains attacker controlled information in
    crypto/tls
  More info: https://pkg.go.dev/vuln/GO-2025-4008
  Standard library
    Found in: crypto/tls@go1.23.12
    Fixed in: crypto/tls@go1.24.8
    Example traces found:
      #1: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.HandshakeContext
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Read
      #3: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls tls.Conn.Write
      #4: server.go:58:26: notifications.deliverWebhook calls http.Client.Post, which eventually calls tls.Dialer.DialContext

Vulnerability #37: GO-2025-4007
    Quadratic complexity when checking name constraints in crypto/x509
  More info: https://pkg.go.dev/vuln/GO-2025-4007
  Standard library
    Found in: crypto/x509@go1.23.12
    Fixed in: crypto/x509@go1.24.9
    Example traces found:
      #1: main.go:12:19: notifications.main calls os.Getenv, which eventually calls x509.CertPool.AppendCertsFromPEM
      #2: main.go:19:31: notifications.main calls http.ListenAndServe, which eventually calls x509.Certificate.Verify
      #3: main.go:12:19: notifications.main calls os.Getenv, which eventually calls x509.ParseCertificate

Your code is affected by 37 vulnerabilities from the Go standard library.
This scan also found 8 vulnerabilities in packages you import and 15
vulnerabilities in modules you require, but your code doesn't appear to call
these vulnerabilities.
Use '-show verbose' for more details

# Resultados (Dependencias de notifications):
- El código se está viendo afectado por 37 vulnerabilidades de la librería estándar de Go.
- Se encuentran 8 vulnerabilidades en paquetes importados y 15 en módulos requeridos, pero el 
código parece "no invocar" o "ejecutar" dichas rutas vulnerables.

Un problema importante sería la versión de Go utilizada, go1.23.12, cuya librería estándar contiene varias vulnerabilidades conocidas. La corrección podría ser actualizar la versión de Go a una versión corregida estable.

# Parte 4  - ITEM 4 (Secretos en el historial de git)
# root@67fdc6eee204:/work/services/notifications# cd /work && gitleaks detect --redact -v

    ○
    │╲
    │ ○
    ○ ░
    ░    gitleaks

Finding:     "NOTIFICATIONS_API_KEY", "REDACTED"
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.405856
File:        services/incidents/src/incidents/config.py
Line:        10
Commit:      e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd
Author:      Eduardo Díaz
Email:       ediaz@dcc8090.cl
Date:        2026-11-16T15:41:00Z
Fingerprint: e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd:services/incidents/src/incidents/config.py:generic-api-key:10
Link:        https://github.com/AEMS1980/taller-CEDCCDOFA01/blob/e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd/services/incidents/src/incidents/config.py#L10

Finding:     +      CATALOG_API_KEY: REDACTED
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.296338
File:        tarea/03-secreto.patch
Line:        9
Commit:      0f489eee8924a3fb2480d50d6c25c0f552de6d9d
Author:      Eduardo Díaz
Email:       ediaz@dcc8090.cl
Date:        2026-11-18T20:15:53Z
Fingerprint: 0f489eee8924a3fb2480d50d6c25c0f552de6d9d:tarea/03-secreto.patch:generic-api-key:9
Link:        https://github.com/AEMS1980/taller-CEDCCDOFA01/blob/0f489eee8924a3fb2480d50d6c25c0f552de6d9d/tarea/03-secreto.patch#L9

Finding:     const defaultAPIKey = "REDACTED"
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.405856
File:        services/notifications/server.go
Line:        15
Commit:      e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd
Author:      Eduardo Díaz
Email:       ediaz@dcc8090.cl
Date:        2026-11-16T15:41:00Z
Fingerprint: e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd:services/notifications/server.go:generic-api-key:15
Link:        https://github.com/AEMS1980/taller-CEDCCDOFA01/blob/e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd/services/notifications/server.go#L15

Finding:     NOTIFICATIONS_API_KEY: REDACTED
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.405856
File:        compose.yaml
Line:        57
Commit:      e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd
Author:      Eduardo Díaz
Email:       ediaz@dcc8090.cl
Date:        2026-11-16T15:41:00Z
Fingerprint: e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd:compose.yaml:generic-api-key:57
Link:        https://github.com/AEMS1980/taller-CEDCCDOFA01/blob/e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd/compose.yaml#L57

Finding:     NOTIFICATIONS_API_KEY: REDACTED
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.405856
File:        compose.yaml
Line:        83
Commit:      e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd
Author:      Eduardo Díaz
Email:       ediaz@dcc8090.cl
Date:        2026-11-16T15:41:00Z
Fingerprint: e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd:compose.yaml:generic-api-key:83
Link:        https://github.com/AEMS1980/taller-CEDCCDOFA01/blob/e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd/compose.yaml#L83

Finding:     -H 'X-Api-Key: REDACTED' \
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     4.405856
File:        services/notifications/README.md
Line:        23
Commit:      e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd
Author:      Eduardo Díaz
Email:       ediaz@dcc8090.cl
Date:        2026-11-16T15:41:00Z
Fingerprint: e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd:services/notifications/README.md:generic-api-key:23
Link:        https://github.com/AEMS1980/taller-CEDCCDOFA01/blob/e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd/services/notifications/README.md?plain=1#L23

Finding:     curl -X POST localhost:8082/notify \
  -H 'Content-Type: application/json' \
  -H 'X-Api-Key:                       REDACTED' \
Secret:      REDACTED
RuleID:      curl-auth-header
Entropy:     4.405856
File:        services/notifications/README.md
Line:        21
Commit:      e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd
Author:      Eduardo Díaz
Email:       ediaz@dcc8090.cl
Date:        2026-11-16T15:41:00Z
Fingerprint: e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd:services/notifications/README.md:curl-auth-header:21
Link:        https://github.com/AEMS1980/taller-CEDCCDOFA01/blob/e9de2fe8e39a6d1ca29b6523036f4b97bd0485dd/services/notifications/README.md?plain=1#L21-L23

9:50PM INF 10 commits scanned.
9:50PM INF scanned ~480494 bytes (480.49 KB) in 859ms
9:50PM WRN leaks found: 7

# Resultados (Secretos en el historial de git)
En 10 commit analizados se encontraron 7 filtraciones en el historial de Git en los siguientes archivos:
services/incidents/src/incidents/config.py  : "generic-api-key" en linea 10
tarea/03-secreto.patch                      : "generic-api-key" en línea 9
services/notifications/server.go            : "generic-api-key" en línea 15
compose.yaml                                : "generic-api-key" en líneas 57 y 83
services/notifications/README.md            : "generic-api-key" en línea 23
services/notifications/README.md            : "curl-auth-header" en líneas 21 y 23

Como observación importante, podemos mencionar que, aunque se elimine un secreto de un archivo,
este puede permanecer expuesto en el historial del Git. Una buena práctica podria ser, una vez
encontrado el secreto expuesto, generarlo nuevamente o limpiar el historial del Git.

# Parte 4  - ITEM 5 (Crear un triaje con hallazgos importantes)
Intentaría atacar los puntos más críticos de vulnerabilidad y subsanar posibles secretos expuestos.
| Hallazgo | Decisión | Justificación |
| Secretos detectados por `gitleaks` | `Corregir` | Secretos expuestos en el historial Git deben eliminarse |
| Vulnerabilidad alta en `zod` | `Corregir` | Sigue presente al excluir dependencias de desarrollo y afectaría producción |
| Vulnerabilidad alta en `vite` | `Aceptar` | Sólo aparece en dependencias de desarrollo y no afectaría en producción |
| GitHub Actions sin pin a SHA | `Posponer hasta 2026-12-12` | Es un riesgo válido, pero menos prioritario que secretos y vulnerabilidades de runtime. |
| Alta complejidad cognitiva en `api.py` | `Posponer hasta 2027-01-20` | Requiere refactor amplio y no bloquea esta entrega. |
| Mutantes sobrevivientes | Corregir | Hay cambios en las pruebas actuales no detectan y CI podría quedar verde con errores |

# Parte 4  - ITEM 6 (Corrige la vulnerabilidad alta de catalog y comprueba)

# root@67fdc6eee204:/work# cd /work/services/catalog && npm install --save-exact zod@4.6.7
changed 1 package, and audited 61 packages in 6s

16 packages are looking for funding
  run `npm fund` for details

3 vulnerabilities (2 moderate, 1 high)

To address issues that do not require attention, run:
  npm audit fix

To address all issues, run:
  npm audit fix --force

Run `npm audit` for details.

# root@67fdc6eee204:/work/services/catalog# npm audit --omit=dev
# npm audit report
@hono/node-server  2.0.0 - 2.1.5
Severity: moderate
@hono/node-server: Backslash in the request path is parsed as a path separator, bypassing path-based access control at a reverse proxy - https://github.com/advisories/GHSA-jpvv-r467-5p4w
@hono/node-server: Unhandled `ECONNRESET` on the socket during an asynchronous WebSocket upgrade crashes the process - https://github.com/advisories/GHSA-qv5m-9pm6-hqp3
fix available via `npm audit fix --force`
Will install @hono/node-server@2.1.11, which is outside the stated dependency range
node_modules/@hono/node-server

hono  <=4.13.15
Severity: moderate
Hono: `mount()` and `app.mount()` can forward a path that bypasses middleware scoped inside the mount prefix - https://github.com/advisories/GHSA-4m76-xfj5-7975
Hono: RegExpRouter skips wildcard middleware for some route sets and for paths with an encoded line terminator - https://github.com/advisories/GHSA-h7mg-cq63-vhpq
Hono: `csrf()` does not check requests sent by hyperlink auditing (`text/ping`) - https://github.com/advisories/GHSA-46wx-v44x-9hh2
Hono: `validator('form')` skips validation for `multipart/form-data` requests with extra parameters - https://github.com/advisories/GHSA-4h7h-rv7c-7m2v
Hono: `css` helper does not escape a closing tag split between the template and an interpolated value, allowing HTML injection - https://github.com/advisories/GHSA-3gg2-335m-rxc6
fix available via `npm audit fix --force`
Will install hono@4.13.23, which is outside the stated dependency range
node_modules/hono

2 moderate severity vulnerabilities

To address all issues, run:
  npm audit fix --force

# root@67fdc6eee204:/work/services/catalog# npm test
> pager-catalog@0.1.0 test
> vitest run

 RUN  v5.0.3 /work/services/catalog

stdout | tests/shifts.test.ts > POST /shifts > crea un turno
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > POST /shifts > rechaza un turno que se cruza con el vigente
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > lista los turnos
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts > filtra por servicio
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > GET /shifts/current/:serviceId > devuelve quien está de guardia hoy
shift 1 created for checkout: Ana Soto <ana@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/services.test.ts (11 tests) 282ms
stdout | tests/shifts.test.ts > PUT /shifts/:id > cambia la persona del turno
shift 1 updated for checkout: Beto Díaz <beto@example.com>

stdout | tests/shifts.test.ts > PUT /shifts/:id > rechaza fechas invertidas
shift 1 created for checkout: Ana Soto <ana@example.com>

 ✓ tests/shifts.test.ts (18 tests) 320ms

 Test Files  2 passed (2)
      Tests  29 passed (29)
   Start at  02:49:29
   Duration  2.34s (transform 55%, import 29%, tests 15%, worker 1%)

  Transform  transforming modules took 2.19s · 55% of tracked time, re-done on every run
             persist transforms across runs with fsModuleCache: true
             learn more: https://vitest.dev/guide/improving-performance#caching-between-reruns

# Resultados (Corrección la vulnerabilidad alta de catalog y comprobación)
Despues de ejecutar los comandos se realiza una actualización de "zod" a la versión "4.6.7".
Antes de esta actualización existían 2 vulnerabilidades moderadas y 1 alta ("zod") y, después 
de actualizar, desaparece la vulnerabilidad alta "zod". Además, tras la actualización, no se 
rompió ninguna de las pruebas realizadas anteriormente (29 pruebas pasaron correctamente).


# Parte 4  - ITEM 7 (Corrige las de incidents y comprueba)
# root@67fdc6eee204:/work/services/catalog# cd /work/services/incidents
# root@67fdc6eee204:/work/services/incidents# uv lock --upgrade-package certifi --upgrade-package opentelemetry-api
Resolved 38 packages in 1.55s
Updated certifi v2026.7.22 -> v2026.11.20
Updated opentelemetry-api v1.45.0 -> v1.46.1
# root@67fdc6eee204:/work/services/incidents# uv run pytest
Uninstalled 2 packages in 101ms
Installed 2 packages in 92ms
[100%]
======================= warnings summary ============================
.venv/lib/python3.12/site-packages/fastapi/telemetry/_api.py:10
  /work/services/incidents/.venv/lib/python3.12/site-packages/fastapi/telemetry/_api.py:10: DeprecationWarning: The opentelemetry._logs module is deprecated since version 1.46.0 and will be removed in a future release. Use opentelemetry.logs instead.
    from opentelemetry._logs import Logger, LoggerProvider, SeverityNumber

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
82 passed, 1 warning in 5.82s

# Parte 4  - ITEM 7 (Auditamos después de la corrección de las incidents con comandos del Paso 2)
# root@67fdc6eee204:/work/services/incidents# uv export --frozen --no-dev --no-hashes --no-emit-project -o /tmp/req.txt
# This file was autogenerated by uv via the following command:
#    uv export --frozen --no-dev --no-hashes --no-emit-project -o /tmp/req.txt
annotated-doc==0.0.5
    # via fastapi
annotated-types==0.8.0
    # via pydantic
anyio==4.15.1
    # via
    #   httpx
    #   starlette
    #   watchfiles
certifi==2026.11.20
    # via
    #   httpcore
    #   httpx
click==8.5.0
    # via uvicorn
fastapi==0.142.2
    # via pager-incidents
h11==0.16.0
    # via
    #   httpcore
    #   uvicorn
httpcore==1.0.9
    # via httpx
httptools==0.8.0
    # via uvicorn
httpx==0.28.1
    # via pager-incidents
idna==3.20
    # via
    #   anyio
    #   httpx
opentelemetry-api==1.46.1
    # via fastapi
prometheus-client==0.26.0
    # via pager-incidents
psycopg==3.3.6
    # via pager-incidents
psycopg-binary==3.3.6 ; implementation_name != 'pypy'
    # via psycopg
psycopg-pool==3.3.3
    # via psycopg
pydantic==2.13.5
    # via fastapi
pydantic-core==2.46.5
    # via pydantic
python-dotenv==1.2.4
    # via uvicorn
pyyaml==6.0.3
    # via uvicorn
starlette==1.7.0
    # via fastapi
typing-extensions==4.16.0
    # via
    #   anyio
    #   fastapi
    #   opentelemetry-api
    #   psycopg
    #   psycopg-pool
    #   pydantic
    #   pydantic-core
    #   starlette
    #   typing-inspection
typing-inspection==0.4.4
    # via
    #   fastapi
    #   pydantic
tzdata==2026.5 ; sys_platform == 'win32'
    # via psycopg
uvicorn==0.54.0
    # via pager-incidents
uvloop==0.23.0 ; platform_python_implementation != 'PyPy' and sys_platform != 'cygwin' and sys_platform != 'win32'
    # via uvicorn
watchfiles==1.3.0
    # via uvicorn
websockets==17.2
    # via uvicorn
# root@67fdc6eee204:/work/services/incidents# pip-audit -r /tmp/req.txt --no-deps --disable-pip
WARNING:pip_audit._cli:--no-deps is supported, but users are encouraged to fully hash their pinned dependencies
WARNING:pip_audit._cli:Consider using a tool like `pip-compile`: https://pip-tools.readthedocs.io/en/latest/#using-hashes
No known vulnerabilities found


# Resultados (Corrección de los incidents y comprobación)
Updated certifi v2026.7.22          -> v2026.11.20 (actualizado)
Updated opentelemetry-api v1.45.0   -> v1.46.1 (actualizado)

Antes existían 4 vulnerabilidades conocidas y 2 paquetes afectados. Después de la auditoría (comandos del paso 2),
el resultado entregado fue: "No known vulnerabilities found", es decir, "No existen vulnerabilidades conocidas".
Además, la actualizaciòn no rompió ninguna de las 82 pruebas realizadas y éstas pasaron sin problema. 

# La tabla de triaje. ¿Qué hallazgo fue el más difícil de decidir y por qué? 
RESPUESTA: 
Uno de los hallazgos más difíciles de decidir fue el de las GitHub Actions sin pin a un SHA.
Es un riesgo real de cadena de suministro, porque una referencia como `actions/checkout@v4` puede cambiar dentro de esa versión. Sin embargo, en este taller se utilizan acciones conocidas y relativamente oficiales y se consideran menos 
urgente que los secretos expuestos o las vulnerabilidades de dependencias usadas en producción.
Se decide posponer su corrección y priorizan primero los hallazgos considerados más peligrosos.


# ¿Por qué los hallazgos de Go no se arreglan con un comando como los otros? 
RESPUESTA:
En `catalog` y `incidents`, las brechas de seguridad estaban en dependencias del proyecto tales como:
`zod`, `certifi` y `opentelemetry-api`. Estas dependencias pueden actualizarse directamente con los "npm"
de paquetes.

En `notifications`, gran parte de los hallazgos de `govulncheck` están en la librería estándar de Go tales como:
`net/http`, `crypto/tls` y `crypto/x509`. Estas librerías forman parte del propio runtime de Go y no son paquetes independientes del proyecto. Por eso no se corrigen con un comando equivalente a `npm install zod@`. Para 
hacer su corrección se necesita actualizar la versión de Go utilizada para compilar y ejecutar la aplicación y 
después volver a ejecutar las respectivas pruebas.

# Uno de los hallazgos de secretos está en la carpeta tarea/: ¿es un secreto real?
RESPUESTA:
El hallazgo que se encuentra en:
`tarea/03-secreto.patch`
probablemente no corresponde a una credencial real de producción, sino a un valor incluido intencionalmente como parte del ejercicio para que herramientas como `gitleaks` lo detecten. Además, está en la carpeta "tarea" en donde hay una conexión a una base de datos postgres y CATALOG_API_KEY puede ser una línea de código intencional para que sea detectada en la revisión y
"no un secreto real" de producción.
De todas formas, en un proyecto real no hay que descartar ningún hallazgo, hay que verificarlo, ver si se llama en alguna
parte del proyecto y posteriormente mitigarlo o descartarlo. No basta con descartar un secreto aunque esté en una
ubicación que no corresponde del código fuente. 


# Parte 4  - ITEM 8 (Sube las correcciones y espera el CI)
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git branch --show-current
tarea-2
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git remote -v
origin  https://github.com/AEMS1980/taller-CEDCCDOFA01.git (fetch)
origin  https://github.com/AEMS1980/taller-CEDCCDOFA01.git (push)
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git commit -am "fix(deps): actualiza zod, certifi y opentelemetry-api"
[tarea-2 6d3a9b5] fix(deps): actualiza zod, certifi y opentelemetry-api
 4 files changed, 1654 insertions(+), 29 deletions(-)
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git push
Enumerating objects: 19, done.
Counting objects: 100% (19/19), done.
Delta compression using up to 8 threads
Compressing objects: 100% (10/10), done.
Writing objects: 100% (10/10), 19.38 KiB | 3.23 MiB/s, done.
Total 10 (delta 7), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (7/7), completed with 7 local objects.
To https://github.com/AEMS1980/taller-CEDCCDOFA01.git
   bbf25a0..6d3a9b5  tarea-2 -> tarea-2
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$

# REVISIÓN EN GIT HUB:
Se pudo observar que, después de subir las correcciones de dependencias, el CI del Pull Request se ejecutó nuevamente.
Todos los jobs (en github) finalizaron correctamente y quedaron en verde: con esto podemos que, dichas actualizaciones
de dependencias, no rompieron el pipeline ni las pruebas automatizadas. 
La salida del GitHub se copia a continuación:

All checks have passed
4 successful checks

successful checks

CI / catalog-service (pull_request)Successful in 15s
CI / incidents-service (pull_request)Successful in 10s
CI / integration (pull_request)Successful in 1m
CI / notifications-service (pull_request)Successful in 30s




# ---------------------------
# Parte 5 - El gate en el CI
# ---------------------------
# Parte 5  - ITEM 1 (Tu terminal. Copia el workflow a su lugar y súbelo)
# Parte 5  - ITEM 2 (En el pull request, mira los jobs nuevos calidad-y-seguridad y construye-imagenes. Anota su color)

RESULTADOS OBSERVADOS EN EL PR DE GITHUB:
Se agregó el workflow `gate-calidad.yml` al CI.
Después del push, GitHub ejecutó 6 checks en total.

# CI
`incidents-service`     : verde
`catalog-service`       : verde
`notifications-service` : verde
`integration`           : verde

# Gate de calidad
- `calidad-y-seguridad` : verde
- `construye-imagenes`  : verde

Todos los checks finalizaron correctamente.

NOTA: Al finalizar la ejecución del job correctamente y en verde no fue necesario repetir los pasos
6 y 7 d ela parte 4.

# Parte 5  - ITEM 3 (Abre tarea/gate-calidad.yml y ubica cada paso del job calidad-y-seguridad)
# No hay que cambiar nada: identifica qué comando de las partes 3 y 4 corre cada uno, y cuál lleva 
# continue-on-error: true.
Paso en calidad-y-seguridad         |   Comando equivalente         |       Parte
...                                 |   ...                         |       ...
Nota del código	                    |   km score	                |       Parte 3
Code smells	                        |   km smells	                |       Parte 3
Seguridad de infraestructura	    |   km infra smells	            |       Parte 3
Dependencias de catalog	            |   npm audit --omit=dev        |	    Parte 4
Dependencias de incidents	        |   uv export + pip-audit       |	    Parte 4
Dependencias de notifications	    |   govulncheck 	            |       Parte 4
Secretos	                        |   gitleaks detect --redact -v	|       Parte 4

RESPUESTA:
El comando que lleva "continue-on-error: true" es el de "Dependencias de notifications" (el que ejecuta "govulncheck").
Eso significaria que si "govulncheck" encuentra vulnerabilidades, ese paso puede reportarlas sin hacer fallar todo el
Job. Entiendo que podria ser cuando uno usaba por ejemplo en legguaje .NET el "try..catch" al programar (error controlado).

# Parte 5  - ITEM 4
# Exige los jobs calidad-y-seguridad y construye-imagenes como requisito del merge, igual que en la sesión 1, 
# pero en tu fork: # Settings, Branches, y en la regla de main (si no existe, Add classic branch protection rule 
# con main como patrón) marca Require status checks to pass before merging, 
# busca calidad-y-seguridad y construye-imagenes, selecciónalos y guarda. 
# Los jobs aparecen en el buscador solo después de haber corrido una vez, por eso este paso va después del paso 2.

RESPUESTA:
Se ejecuta correctamente la regla solicitada en mi "Fork" (rama "main") y la salida es:
main
Currently applies to 1 branch

# Parte 5  - ITEM 5
# (Comprueba que el gate bloquea. Tu terminal. Aplica el parche y mira qué trae. Anota qué cambió en compose.yaml)

# EJECUTAMOS LOS COMANDOS:

# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git switch -c prueba-gate
Switched to a new branch 'prueba-gate'

# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git apply tarea/03-secreto.patch
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git diff
diff --git a/compose.yaml b/compose.yaml
index d9f85ba..652d81a 100644
--- a/compose.yaml
+++ b/compose.yaml
@@ -63,6 +63,7 @@ services:
     build: ./services/catalog
     environment:
       DATABASE_URL: postgres://pager:pager@catalog-db:5432/catalog
+      CATALOG_API_KEY: <secreto_eliminado>
     ports:
       - "8081:8080"
     healthcheck:

# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git commit -am "prueba: secreto literal en compose.yaml"
[prueba-gate a599c98] prueba: secreto literal en compose.yaml
 2 files changed, 48 insertions(+), 2 deletions(-)

# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git push -u origin prueba-gate
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 8 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (5/5), 1.74 KiB | 445.00 KiB/s, done.
Total 5 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
remote:
remote: Create a pull request for 'prueba-gate' on GitHub by visiting:
remote:      https://github.com/AEMS1980/taller-CEDCCDOFA01/pull/new/prueba-gate
remote:
To https://github.com/AEMS1980/taller-CEDCCDOFA01.git
 * [new branch]      prueba-gate -> prueba-gate
branch 'prueba-gate' set up to track 'origin/prueba-gate'.

# RESPUESTA (lo que cambio en el compose.yaml):
RESPUESTA:
El parche agregó el siguiente secreto literal:
CATALOG_API_KEY: <secreto_eliminado>


# Parte 5  - ITEM 6
# (En GitHub, abre un segundo pull request, de prueba-gate hacia main de tu fork. Revisa otra vez que «base repository» 
# sea TU-USUARIO/taller-CEDCCDOFA01 y no lnds. Anota el color de calidad-y-seguridad, qué paso falla y cuántos secretos
# reporta ese paso.)

# RESPUESTA:
Se crea el Pull Request "prueba gate" hacia "main".
Los resultados después de la ejecución de "Prueba gate" son:
`calidad-y-seguridad`       : rojo (PRUEBA FALLIDA)
`construye-imagenes`        : verde (OK)
`catalog-service`           : verde (OK)
`incidents-service`         : verde (OK)
`integration`               : verde (OK)
`notifications-service`     : verde (OK)

El paso que falla en el job `calidad-y-seguridad` es "Seguridad de la infraestructura".
Se observa que el job `calidad-y-seguridad` es obligatorio, por lo que el merge queda bloqueado mientras este check.


# Parte 5  - ITEM 7
# Tu terminal. Quita el secreto, sube y mira calidad-y-seguridad. Anota el color.

EJECUTAMOS LOS COMANDOS:
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git apply -R tarea/03-secreto.patch
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git commit -am "revierte el secreto de prueba"
[prueba-gate 55367c4] revierte el secreto de prueba
 2 files changed, 123 insertions(+), 1 deletion(-)

# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git push
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 8 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (5/5), 2.54 KiB | 519.00 KiB/s, done.
Total 5 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
To https://github.com/AEMS1980/taller-CEDCCDOFA01.git
   a599c98..55367c4  prueba-gate -> prueba-gate


# Parte 5  - ITEM 8
# Cierra ese segundo pull request sin hacer merge y vuelve a tu rama.
amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ git switch tarea-2
M       docs/conclusiones-sesion-2.md
Already on 'tarea-2'
Your branch is up to date with 'origin/tarea-2'.

# Parte 5  -  PREGUNTAS
# Qué bloquea tu gate y qué deja pasar. Nombra un problema que se le escaparía.
RESPUESTA:
El gate bloquea el Pull Request (PR) cuando detecta problemas configurados como obligatorios como pasó con
los secretos hardcodeados en infraestructura. En esta prueba el job "calidad-y-seguridad" quedó con color 
"ROJO" porque "km infra smells" detectó secretos literales en compose.yaml.


# ¿Cuántos secretos reportó el paso y cuántos agregó el parche? Si no coinciden, ¿por qué? 
# ¿Qué le pasará al próximo que cambie compose.yaml?
RESPUESTA:
Al ingresar al paso fallido se observa los siguiente:
12 infrastructure smells.
6 hard-coded secret`.
6 unpinned.

El paso reportó 6 secretos hardcodeados:
POSTGRES_PASSWORD
POSTGRES_PASSWORD
NOTIFICATIONS_API_KEY
CATALOG_API_KEY
NOTIFICATIONS_API_KEY
ADMIN_TOKEN

El parche agregó específicamente un nuevo `CATALOG_API_KEY` literal en `compose.yaml`.

La cantidad no coincide porque compose.yaml ya contenía otros valores literales considerados secretos, 
como POSTGRES_PASSWORD, NOTIFICATIONS_API_KEY y ADMIN_TOKEN.

# El paso de notifications no bloquea aunque encuentra vulnerabilidades. ¿Es una buena decisión? ¿Hasta cuándo?
RESPUESTA:
Puede ser una decisión aceptable por un tiempo ya que las vulnerabilidades que se encontraron por parte del govulncheck
están en realidad en la biblioteca estándar de la versión de Go utilizada y no posible corregir con tan solo actualizar 
una dependencia del proyecto.

Así se configuró continue-on-error: true: se informa el problema, pero no se bloquea inmediatamente el desarrollo.

Sin embargo, esta excepción no debería mantenerse para siempre. Yo asignaría fecha para actualizar la versión de Go y posteriormente quitar el continue-on-error.

# Quitaste el secreto con un commit nuevo. ¿Sigue en el historial de la rama prueba-gate? 
# ¿Qué habría que hacer si fuera un secreto real?
RESPUESTA:
Sí. Aunque el secreto se elimine mediante un commit nuevo, sigue existiendo en un commit anterior de la rama `prueba-gate`.
Borrar el valor del archivo actual no elimina el contenido histórico almacenado por Git.
NOTA IMPORTANTE: De hecho me ocurrio con el archivo .md se debiò recuperar de otra rama para esta tarea.

Si fuera un secreto real, habría que:

1) revocarlo o rotarlo inmediatamente.
2) generar una credencial nueva.
3) dejar de almacenarlo directamente en el repositorio.
4) usar variables de entorno, GitHub Secrets o un gestor de secretos.
5) y, si es necesario, limpiar el historial Git para eliminar la credencial expuesta.

La acción más importante es rotar o revocar el secreto, porque una vez publicado en Git debe considerarse comprometido.

# ----------------------
# Parte 6 - Contenedores
# ----------------------

# Parte 6  - ITEM 1 (Construye las tres imágenes)
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ docker build -t pager-incidents services/incidents
[+] Building 45.2s (16/16) FINISHED                                                                 

# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ docker build -t pager-catalog services/catalog
[+] Building 48.5s (15/15) FINISHED 

# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ docker build -t pager-notifications services/notifications
[+] Building 60.2s (14/14) FINISHED        


# Parte 6  - ITEM 2 (Compara los tamaños. Anota el de cada imagen)
REPOSITORY              TAG         IMAGE ID       CREATED              SIZE
pager-notifications     latest      5286fd63cc17   46 seconds ago       14.7MB
pager-catalog           latest      c417816dcc2f   3 minutes ago        254MB
pager-incidents         latest      d4cc2bd9138d   37 minutes ago       266MB

# Parte 6  - ITEM 3 (Revisa pager-incidents contra la lista de una imagen reproducible. Anota qué cumple y qué no)
RESPUESTA:
Abrimos el archivo \services\incidents\Dockerfile y encontramos estas 4 lineas:
# FROM python:3.12-slim AS builder
# COPY --from=ghcr.io/astral-sh/uv:0.7 /uv /bin/uv
# FROM python:3.12-slim
# COPY --from=builder /app /app

# Usuario sin privilegios:
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ docker inspect -f '{{.Config.User}}' pager-incidents
nobody

# Sin secretos en las capas:
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ docker history pager-incidents
IMAGE          CREATED       CREATED BY                                      SIZE      COMMENT
d4cc2bd9138d   5 hours ago   CMD ["/bin/sh" "-c" "uvicorn incidents.main:…   0B        buildkit.dockerfile.v0
<missing>      5 hours ago   EXPOSE map[8080/tcp:{}]                         0B        buildkit.dockerfile.v0
<missing>      5 hours ago   USER nobody                                     0B        buildkit.dockerfile.v0
<missing>      5 hours ago   ENV PATH=/app/.venv/bin:/usr/local/bin:/usr/…   0B        buildkit.dockerfile.v0
<missing>      5 hours ago   COPY /app /app # buildkit                       69.6MB    buildkit.dockerfile.v0
<missing>      5 hours ago   WORKDIR /app                                    8.19kB    buildkit.dockerfile.v0
<missing>      2 weeks ago   CMD ["python3"]                                 0B        buildkit.dockerfile.v0
<missing>      2 weeks ago   RUN /bin/sh -c set -eux;  for src in idle3 p…   16.4kB    buildkit.dockerfile.v0
<missing>      2 weeks ago   RUN /bin/sh -c set -eux;   savedAptMark="$(a…   41.4MB    buildkit.dockerfile.v0
<missing>      2 weeks ago   ENV PYTHON_SHA256=b5796915dc45ff745cfb4e990a…   0B        buildkit.dockerfile.v0
<missing>      2 weeks ago   ENV PYTHON_VERSION=3.12.16                      0B        buildkit.dockerfile.v0
<missing>      2 weeks ago   ENV GPG_KEY=7169605F62C751356D054A26A821E680…   0B        buildkit.dockerfile.v0
<missing>      2 weeks ago   RUN /bin/sh -c set -eux;  apt-get update;  a…   4.93MB    buildkit.dockerfile.v0
<missing>      2 weeks ago   ENV LANG=C.UTF-8                                0B        buildkit.dockerfile.v0
<missing>      2 weeks ago   ENV PATH=/usr/local/bin:/usr/local/sbin:/usr…   0B        buildkit.dockerfile.v0
<missing>      2 weeks ago   # debian.sh --arch 'amd64' out/ 'trixie' '@1…   87.7MB    debuerreotype 0.17

# .dockerignore presente:
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ ls -a services/incidents
.  ..  .coverage  .dockerignore  .gitignore  .pytest_cache  .venv  Dockerfile  README.md  migrations  pyproject.toml  src  tests  uv.lock

# Revisión final de pager-incidents ¿Qué cumple la lista y qué no?:
Versión fija de la base: cumple parcialmente.
    Se utiliza `python:3.12-slim`, por lo que no se usa `latest`, pero la imagen no está fijada a una versión patch exacta 
    ni a un digest.

COPY --from versionado: cumple.
    Se utiliza `ghcr.io/astral-sh/uv:0.7`.

Usuario sin privilegios: cumple.
    La imagen se ejecuta con el usuario `nobody`.

Sin secretos en las capas: cumple.
    `docker history pager-incidents` no muestra contraseñas, tokens ni claves de API embebidas.

dockerignore presente: cumple.
    Existe el archivo `services/incidents/.dockerignore`.

CONCLUSIONES:
Podemos concluir que "pager-incidents" está, en general, bien construida, pero existe un punto débil 
y en el "FROM python:3.12-slim" porque, esa etiqueta podría cambiar con el transcurso del tiempo.


# Parte 6  - ITEM 4 (Arráncala con dos configuraciones distintas del puerto)

# (1) Ejecutamos el primer contenedor
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ docker run -d --rm --name pager-a -p 9001:8080 pager-incidents
363ea93340df7a563c3d37cfe0125ff5c3bcf38d7dd757209fa545321cbebdba

# (2) Ejecutamos el segundo contenedor
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ docker run -d --rm --name pager-b -e PORT=9090 -p 9002:9090 pager-incidents
651d102d1d53f0cac21e1c9ecc4b8e5004383d084996fe047d4420c16e2d627f

# (3) Verificación de los contenedores
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ docker ps
CONTAINER ID   IMAGE                COMMAND                     PORTS                                           NAMES
651d102d1d53   pager-incidents      "/bin/sh -c 'uvicorn…"      0.0.0.0:9002->9090/tcp, [::]:9002->9090/tcp     pager-b
363ea93340df   pager-incidents      "/bin/sh -c 'uvicorn…"      0.0.0.0:9001->8080/tcp, [::]:9001->8080/tcp     pager-a

# Parte 6  - ITEM 5 (Abre http://localhost:9001/health y http://localhost:9002/health. Anota qué responde cada una. Sin base de datos el resto de la aplicación no funciona, y para esta prueba no hace falta)
RESULTADOS:
http://localhost:9001/health respondió {"status":"ok"}
http://localhost:9002/health respondió {"status":"ok"}

CONCLUSIÓN:
La prueba demuestra que la misma imagen puede ejecutarse con distintas configuraciones de puerto sin necesidad 
de reconstruirla.

# Parte 6  - ITEM 6 (Detén los dos contenedores)
# amartinez_ubuntu@LAPTOP-E59VFIOP:~/c-devops/taller-CEDCCDOFA01$ docker stop pager-a pager-b
pager-a
pager-b

# Parte 6  - ITEM 7 (En el pull request, abre el job construye-imagenes. Es el mismo paso 1, corrido por el CI.)
Se revisó el job `construye-imagenes` del Pull Request.

El pipeline ejecuta las mismas construcciones realizadas localmente:
`docker build -t pager-incidents services/incidents`
`docker build -t pager-catalog services/catalog`
`docker build -t pager-notifications services/notifications`

Los tres pasos finalizaron correctamente.
El job también ejecuta `docker images` para verificar las imágenes construidas.

CONCLUSION:
las tres imágenes se pueden construir correctamente tanto en el entorno local como en el CI.

# Parte 6  -  PREGUNTAS
# ¿Qué cumple la lista y qué no?
RESPUESTA: (Respondida un poco más atrás en  Parte 6  - ITEM 3)

# ¿A qué se debe la diferencia de tamaño entre las tres imágenes?
La diferencia se debe principalmente al lenguaje, runtime y dependencias que necesita cada servicio.

pager-incidents utiliza Python y necesita incluir en la imagen final el intérprete, el entorno virtual y las 
dependencias instaladas. Por eso su tamaño llega a aproximadamente 266 MB.

pager-catalog tiene un tamaño similar, 254 MB, porque una aplicación basada en Node.js normalmente necesita 
incluir el runtime de Node y sus dependencias de node_modules.

En cambio, pager-notifications ocupa solo 14.7 MB. Esto es consistente con una aplicación compilada, como puede
ocurrir con Go, donde el resultado final puede ser un ejecutable autocontenido y la imagen no necesita incluir
un runtime pesado ni una gran cantidad de dependencias en tiempo de ejecución.

Por lo tanto, la diferencia de tamaño no se debe solamente al código de cada aplicación, sino principalmente a:
- imagen base utilizada
- runtime necesario
- dependencias incluidas
- uso de builds multietapa
- archivos que quedan dentro de la imagen final.

# Registro de IA
Se ejecutaron absolutamente todos los comandos de manera manual y el uso de la IA fue básicamente para que me explicara
algunas cosas que no lograba entender (como los errores y comandos) y corroborrar con imagenes la correcta ejecución en 
GitHub los Pull Request. Tambièn se utilizò para interpretar los test y algunos resultados técnicos que no se entendían
del todo.

Se me presentó un problema sobre unos secretos copiados en el archivo "docs/conclusiones-sesion-2.md" (por ejemplo cuando
copie las salidas y traté de corregirlo con la IA, funcionó, pero después nuevamente apareció). Actualmente se encuentra
corregido el archivo "docs/conclusiones-sesion-2.md" y se borraron del historial, pero algo ocurre en las siguientes
lineas (sin embargo los secretos se encuentran borrados):
- linea 66
- linea 2100
- linea 2128


# PREGUNTAS FINALES
# (1)¿Qué te dice la distancia entre «las pruebas pasan» y «las pruebas detectan»?

Que tener las pruebas en verde no significa necesariamente que los tests sean suficientemente buenos.

En este ejercicio, antes de corregir el problema, la cobertura de shifts.ts ya era alta y las pruebas existentes pasaban, 
pero el mutation testing mostró que varios cambios en la lógica podían sobrevivir sin que los tests fallaran.

Al agregar una prueba específica para el último día del turno, el error quedó expuesto y el test pasó de verde a rojo. 
Después de corregir la condición, volvió a verde.

Esto demuestra que «las pruebas pasan» indica que el código cumple lo que actualmente está siendo probado, mientras que «las pruebas detectan» indica que los tests tienen capacidad real para descubrir cambios incorrectos o casos límite.

# (2) De todos los controles que corriste, ¿cuál te dio más información y cuál menos?

El control de mutation testing me sirvio porque permitió identificar que algunos cambios de comportamiento podían realizarse sin que los tests los detectaran. Esto mostró una debilidad e indica que algunas pruebas pueden permanecer en verde, pero
realmente y aplicando otro comportamiento o condiciòn de borde puede generar un error no detectado.

También fue muy útil gitleaks, porque permitió comprobar de manera concreta cómo un secreto puede permanecer en el historial Git incluso después de eliminarlo del archivo actual.

El control que menos información nueva me entregó fue la cobertura por sí sola. La cobertura mostraba valores altos, incluso 100% de branch coverage en parte del código, pero eso no significaba que el comportamiento estuviera correctamente verificado.

# (3) Si tuvieras una hora más, ¿qué agregarías al pipeline y por qué?

Me hubiese gustado agregar una etapa de mutation testing automática al pipeline, al menos para los módulos más críticos y
los que realmente pueden provocar errores que afecten el negocio directamente.

Durante la tarea se comprobó que la cobertura puede ser alta y aun así existir mutantes sobrevivientes. Incorporar mutation testing permitiría detectar tests débiles y evitar que cambios lógicos incorrectos pasen solamente porque todas las líneas fueron ejecutadas.



