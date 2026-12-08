# Conclusiones Sesión 2: Un CI de calidad para el taller

## Parte 0. Preparación

* **Pruebas (`make test` / salida capturada):**
  * **Test files:** 2 passed (2)
  * **Tests:** 28 passed (28)
  * **Duración:** 681 ms (inicio a las 15:33:23; transform 42%, import 34%, tests 22%, worker 1%)
  * *(Nota: si en tu consola `make test` mostró también el resumen de `incidents` y `notifications` arriba del bloque capturado, agrega aquí sus cantidades de pruebas pasadas/fallidas y tiempos).*

* **Mutación (`tarea/mutar.sh services/catalog/src/shifts.ts`):**
  * **Total de mutantes:** 5
  * **Mutantes MUERTOS:** 1 (`puntaje: 20 %`) — línea 8 (`&&` por `||`)
  * **Mutantes SOBREVIVIENTES:** 4:
    * Línea 8: `<=` por `<`
    * Línea 8: `<` por `<=`
    * Línea 20: `<` por `<=`
    * Línea 20: `&&` por `||`

* **Cobertura (`catalog` -> `npm run coverage`):**
  * **Total del servicio (`All files`):** 65.74 % statements | 50 % branches | 62.5 % functions | 66.14 % lines
  * **Archivo `shifts.ts`:**
    * **Porcentaje:** 80 % statements | 100 % branches | 80 % functions | 80 % lines
    * **Líneas sin cubrir:** `15`
	
# Revisado con gemini apunta a un detalle interesante que ya se deja ver desde esta línea base: en shifts.ts la cobertura de ramas figura en 100 %, 
# pero en el análisis de mutación 4 de los 5 mutantes sobreviven (incluyendo los cambios de <= y < en la línea 8), lo que anticipa exactamente 
# por qué la cobertura por sí sola no garantiza que se detecten errores de condición o de borde.

## Parte 1. Un bug, de rojo a verde

* **Paso 1 (`git apply tarea/01-prueba-que-falla.patch` + `git diff --stat`):**
  * Archivo modificado: `services/catalog/tests/shifts.test.ts`
  * Líneas agregadas: `4` inserciones (`1 file changed, 4 insertions(+)`)
* **Paso 2 (`npm test` con la prueba):**
  * Test files: `1 failed | 1 passed (2)`
  * Tests: `1 failed | 28 passed (29)` (Duración: `384ms`)
  * Prueba que falla: `tests/shifts.test.ts > isActiveOn > cubre el último día del turno` (`AssertionError: expected false to be true`, esperando `true` en `"2026-10-31"` y recibiendo `false`)
  * Comparación con Parte 0: En la Parte 0 pasaban las 28 pruebas (`28 passed`); ahora el total sube a 29 pruebas y 1 falla al evaluar el último día del turno. **Sí hubo mejora**, porque se pasa de un falso verde a reproducir de forma determinista el bug reportado por los usuarios
* **Paso 4 (PR de `tarea-2` hacia `main` en tu fork — solo prueba):**
  * `CI / catalog-service (pull_request)`: **Rojo** (*Failing after 10s*)
  * `CI / incidents-service (pull_request)`: **Verde** (*Successful in 14s*)
  * `CI / notifications-service (pull_request)`: **Verde** (*Successful in 33s*)
  * `CI / integration (pull_request)`: **Omitido / gris** (*Skipped now*)
  * Prueba que falla: `tests/shifts.test.ts > isActiveOn > cubre el último día del turno`
* **Paso 5 (`git apply tarea/02-correccion.patch` + `git diff`):**
  * Archivo modificado: `services/catalog/src/shifts.ts`
  * Cambio realizado: En la función `isActiveOn(shift: Shift, day: string): boolean`, se cambió la condición de borde superior de `day < shift.end_date` a `day <= shift.end_date`, quedando `return shift.start_date <= day && day <= shift.end_date;`
* **Paso 6 y 7 (`npm test` y push de la corrección):**
  * Resultado local (`npm test`): `29 passed (29)` en `2` test files (`tests/shifts.test.ts` con `18 tests` en `125ms`; duración total `538ms`)
  * Comparación con paso 2: Se corrige el fallo en `isActiveOn > cubre el último día del turno` (`1 failed` pasa a `0 failed`), logrando que pasen las 29 pruebas
  * Color de los jobs en el PR tras el push (`All checks have passed` — `4 successful checks`):
    * `CI / catalog-service (pull_request)`: **Verde** (*Successful in 15s*)
    * `CI / incidents-service (pull_request)`: **Verde** (*Successful in 15s*)
    * `CI / integration (pull_request)`: **Verde** (*Successful in 53s*)
    * `CI / notifications-service (pull_request)`: **Verde** (*Successful in 24s*)[cite: 3, 4, 10, 14, 15, 16, 17, 18, 19]

### Preguntas de cierre — Parte 1

* **¿Qué te dice esto de un CI en verde?**
  Que un CI en verde solo confirma que el código cumple con las pruebas existentes, no que el sistema esté libre de bugs ni que respete todas las reglas del dominio. Cuando falta una prueba para un caso límite (como incluir `end_date`), el pipeline puede pasar en verde mientras el sistema falla en producción
* **¿Por qué conviene que la prueba llegue en un commit aparte, antes de la corrección?**
  Porque separa la evidencia de que el bug existe y falla de forma reproducible (evitando falsos positivos de una prueba que nunca se vio fallar) del cambio que lo corrige, dejando un historial claro y auditable en Git para revisar cambios
  
  
  ## Parte 2. ¿Las pruebas detectan cambios?

* **Paso 1 — Mutation testing (`tarea/mutar.sh services/catalog/src/shifts.ts`):**
  * **Antes (Parte 0):** 5 mutantes totales — **1 muerto**, **4 sobrevivientes** (puntaje: `20 %`).
  * **Después (Parte 2):** 4 mutantes totales — **1 muerto**, **3 sobrevivientes** (puntaje: `25 %`):
    * `MUERTO` línea 8: `&&` por `||`
    * `SOBREVIVE` línea 8: `<=` por `<` (primer operador `<=`, correspondiente al borde de `start_date`)
    * `SOBREVIVE` línea 20: `<` por `<=`
    * `SOBREVIVE` línea 20: `&&` por `||`
  * **Cambio:** Se elimina el mutante del borde superior (`day < end_date` que antes sobrevivía porque ese era justamente el bug) y sube el puntaje de `20 %` a `25 %`, pero aún sobreviven **3 mutantes** (incluyendo el borde inferior `start_date <= day` en la línea 8 y las condiciones de la línea 20).

* **Paso 2 — Cobertura de `catalog` (`npm run coverage`):**
  * **Pruebas:** 2 test files passed (2), 29 tests passed (29) en `673ms`.
  * **Total del servicio (`All files`):** `65.74 %` statements | `50 %` branches | `62.5 %` functions | `66.14 %` lines.
  * **Archivo `shifts.ts`:**
    * **Antes (Parte 0):** `80 %` statements | `100 %` branches | `80 %` functions | `80 %` lines (línea `15` sin cubrir).
    * **Después (Parte 2):** `80 %` statements | `100 %` branches | `80 %` functions | `80 %` lines (línea `15` sin cubrir).
    * **¿Cambio?** **Sin cambio** (`0 %` de variación).
    * **¿Estaba cubierto el código del bug cuando el bug existía?** **Sí**, la línea de `isActiveOn` ya se ejecutaba en las pruebas de la Parte 0 (de hecho `shifts.ts` ya marcaba `100 %` en ramas), pero el test del caso límite (`end_date`) no existía.

* **Paso 3 — Cobertura de los otros dos servicios:**
  * **`incidents` (`uv run pytest --cov=incidents`):** **77 %** total (`925` statements, `215` miss; `82 passed in 5.02s`).
  * **`notifications` (`go test -cover ./...`):** **70.3 %** of statements (`ok github.com/lnds/pager/services/notifications` en `0.009s`)[cite: 5, 11, 12, 20, 21, 22, 23].

### Preguntas de cierre — Parte 2

* **Una línea cubierta, ¿está verificada?**
  **No.** La cobertura de código solo mide que una línea o rama fue ejecutada durante las pruebas, no que su comportamiento haya sido validado mediante aserciones precisas. Como se comprobó en `shifts.ts`, la línea del bug tenía `100 %` de cobertura de ramas en la Parte 0, pero el defecto seguía pasando desapercibido porque no se probaba el valor frontera (`end_date`)

* **Quedan mutantes que sobreviven. ¿Qué significa para el CI? ¿Qué le pedirías al equipo dueño de ese código?**
  * **Para el CI:** Significa que existen cambios lógicos (como alterar `<=` por `<` en `start_date` o modificar las condiciones de la línea 20) que podrían introducirse por error en futuros cambios y el pipeline seguiría pasando en verde sin alertar
  * **Al equipo dueño del código:** Que no confíe únicamente en el porcentaje de cobertura (`80 %` o `100 %` de ramas), sino que agregue pruebas unitarias específicas para los casos borde que dejaron mutantes vivos (por ejemplo, probar explícitamente el primer día del turno `start_date` y las condiciones de la función en la línea 20)
  
## Parte 3. Análisis estático

* **Nota del proyecto (`km score`):**
  * **Calificación general:** `C (71.1)` sobre 23 archivos analizados y 2,679 líneas de código (`LOC`).
  * **Dimensiones:** *Cognitive Complexity* `34.0` (`F--`, peso 32%), *Duplication* `91.9` (`A`, peso 21%), *Indentation Complexity* `87.0` (`A-`, peso 16%), *Halstead Effort* `82.9` (`B`, peso 21%) y *File Size* `95.8` (`A+`, peso 10%).

* **Tres archivos con peor nota (`km score`):**
  1. `services/incidents/src/incidents/api.py` — Nota: `42.1` (`F-`, *Cognitive: 399*)
  2. `services/notifications/server.go` — Nota: `51.8` (`F`, *Cognitive: 52*)
  3. `services/catalog/src/app.ts` — Nota: `52.6` (`F`, *Cognitive: 76*)

* **Tipo de hallazgo más frecuente (`km smells`):**
  * **Magic literals / constantes mágicas (`magic`)**, con **125** ocurrencias de un total de **147** *code smells* en 10 archivos (frente a `17` de `param`, `5` de `long`, `0` de `todo` y `0` de `comm`).

* **Análisis de `km infra smells` (14 smells en 2 de 6 archivos: `hard-coded secret: 5`, `unpinned: 9`):**
  * **Riesgo real — `Hard-coded secret` en `compose.yaml` (`POSTGRES_PASSWORD`, `NOTIFICATIONS_API_KEY`, `ADMIN_TOKEN`):** Exponer credenciales o tokens literales en un archivo versionado del repositorio facilita su filtración en el historial de Git y compromete entornos si se reutilizan valores reales o débiles.
  * **Ruido (o menor urgencia operativa) — `Unpinned` en `.github/workflows/ci.yml` (`actions/checkout@v4`, `astral-sh/setup-uv@v6`, `actions/setup-node@v4`, `actions/upload-artifact@v4`, `actions/setup-go@v5`):** Aunque fijar por SHA de commit mejora la inmutabilidad en la cadena de suministro de CI, usar tags mayores de acciones oficiales en este taller es una práctica habitual y de menor riesgo inmediato que las credenciales literales en `compose.yaml`
  
 ## Parte 4. Dependencias y secretos

* **Paso 1 — Dependencias de `catalog` (`npm audit` y `npm audit --omit=dev`):**
  * **Total de vulnerabilidades (`npm audit`):** **4** (`2 moderate`, `2 high`):
    * `@hono/node-server` (`2.0.0 - 2.1.5`) — Severidad: `moderate` (`GHSA-jpvv-r467-5p4w`, `GHSA-qv5m-9pm6-hqp3`)
    * `hono` (`<=4.13.15`) — Severidad: `moderate` (`GHSA-4m76-xfj5-7975`, `GHSA-h7mg-cq63-vhpq`, `GHSA-46wx-v44x-9hh2`, `GHSA-4h7h-rv7c-7m2v`, `GHSA-3gg2-335m-rxc6`)
    * `vite` (`8.3.0 - 8.3.2`) — Severidad: `high` (`GHSA-698v-4r3x-3vcv`, `GHSA-r825-w8mm-5pxw`, `GHSA-587h-7wmj-h5pm`, `GHSA-9jrq-w75r-8gcw`, `GHSA-rq7h-c2jc-7f22`, `GHSA-vfpm-58rq-9qcg`)
    * `zod` (`<4.6.6`) — Severidad: `high` (`GHSA-mrhx-c7xc-m3w5`, agotamiento de memoria al validar colecciones restringidas de gran tamaño)
  * **Sin dependencias de desarrollo (`npm audit --omit=dev`):** Quedan **3** vulnerabilidades (`2 moderate`, `1 high`), ya que desaparece `vite` (devDependency).
  * **Vulnerabilidades de severidad alta (`high`):**
    * Con todas las dependencias: `vite` y `zod`.
    * Excluyendo `devDependencies` (`--omit=dev`): **`zod`** (`<4.6.6`, corregible con `zod@4.6.7`).
	
* **Paso 2 — Dependencias de `incidents` (`uv export` + `pip-audit`):**
  * **Total reportado:** `Found 4 known vulnerabilities in 2 packages`
  * `certifi` (`2026.7.22`): ID `PYSEC-2026-4320` (aparece listado dos veces en la salida), versión corregida (`Fix Versions`): `2026.10.18`
  * `opentelemetry-api` (`1.45.0`): ID `CVE-2026-114603` (`Fix Versions`: `1.45.1`) y ID `CVE-2026-126360` (`Fix Versions`: `1.45.2`)
  
* **Paso 3 — Dependencias de `notifications` (`govulncheck ./...`):**
  * **Total que afecta al código (`Standard library`):** **37 vulnerabilidades** (`GO-2026-6859` a `GO-2025-4007`), todas detectadas en `go1.23.12` dentro de paquetes de la biblioteca estándar de Go (`net/http`, `crypto/x509`, `net/textproto`, `mime/multipart`, `crypto/tls`, `net`, `net/url`, `encoding/asn1`, `encoding/pem`) con trazas de llamadas alcanzables desde `main.go` y `server.go`.
  * **Adicionales no alcanzables desde el código:** Se reportaron además `8` vulnerabilidades en paquetes importados y `15` en módulos requeridos que el código no parece invocar.
  * **Ejemplos clave de `Found in` / `Fixed in`:**
    * `GO-2026-6859` (`net/http`): `Found in: net/http@go1.23.12` | `Fixed in: net/http@go1.26.11`
    * `GO-2026-6809` (`crypto/x509`): `Found in: crypto/x509@go1.23.12` | `Fixed in: crypto/x509@go1.26.10`
    * `GO-2026-6617`, `GO-2026-6613`, `GO-2026-6612`, `GO-2026-6611`, `GO-2026-6610`, `GO-2026-6603` (`net/http`): `Found in: net/http@go1.23.12` | `Fixed in: net/http@go1.26.9`
    * `GO-2026-6218` (`net/url`): `Found in: net/url@go1.23.12` | `Fixed in: net/url@go1.25.13`
    * `GO-2026-4341` (`net/url`): `Found in: net/url@go1.23.12` | `Fixed in: net/url@go1.24.12`
    * `GO-2025-4007` (`crypto/x509`): `Found in: crypto/x509@go1.23.12` | `Fixed in: crypto/x509@go1.24.9`
	
* **Paso 4 — Secretos en el historial de git (`gitleaks detect --redact -v`):**
  * **Total reportado:** `leaks found: 7` (en `8` commits escaneados, `~466.87 KB` en `503ms`).
  * **Archivos y hallazgos:**
    * `tarea/03-secreto.patch` (línea `9`, regla `generic-api-key`, `CATALOG_API_KEY`)
    * `compose.yaml` (líneas `57` y `83`, regla `generic-api-key`, `NOTIFICATIONS_API_KEY`)
    * `services/incidents/src/incidents/config.py` (línea `10`, regla `generic-api-key`, `NOTIFICATIONS_API_KEY`)
    * `services/notifications/README.md` (líneas `21` y `23`, reglas `curl-auth-header` y `generic-api-key`, cabecera `X-Api-Key`)
    * `services/notifications/server.go` (línea `15`, regla `generic-api-key`, `const defaultAPIKey`)[cite: 34]

* **Paso 5 — Tabla de triaje

	* Hallazgo / Paquete / Secreto | Servicio / Ubicación | Severidad | Decisión | Justificación / Fecha |
	* :--- | :--- | :--- | :--- | :--- |
	* `zod <4.6.6` (`GHSA-mrhx-c7xc-m3w5`) | `catalog` (prod) | Alta (`high`) | **Corregir** | Dependencia en producción con fix disponible (`zod@4.6.7`); se actualiza de inmediato
	* `certifi` (`PYSEC-2026-4320`) y `opentelemetry-api` (`CVE-2026-114603`, `CVE-2026-126360`) | `incidents` (prod) | Media / Alta | **Corregir** | Vulnerabilidades en dependencias de producción con versiones corregidas en `uv`
	* `GO-2026-6859` y `36` hallazgos adicionales en `stdlib` Go (`go1.23.12`) | `notifications` (`net/http`, `crypto/x509`, etc.) | Media / Alta | **Posponer** | Requiere actualizar el toolchain/versión de Go (`go1.24.x`–`go1.26.x`) y validar regresiones. Fecha límite: `2026-12-22`
	* `CATALOG_API_KEY` en `tarea/03-secreto.patch` | `tarea/03-secreto.patch` (línea 9) | Baja / Prueba | **Aceptar** | Es un secreto sintético de prueba incluido en la carpeta `tarea/` para probar el bloqueo del gate
	* `vite 8.3.0 - 8.3.2` (`GHSA-698v-4r3x-3vcv`, etc.) | `catalog` (`devDependencies`) | Alta (`high`) | **Aceptar** | Pertenece a dependencia de desarrollo/build local; desaparece al auditar con `--omit=dev`
	* `NOTIFICATIONS_API_KEY` / `defaultAPIKey` en código y `compose.yaml` | `compose.yaml`, `config.py`, `server.go`, `README.md` | Alta | **Posponer** | Requiere coordinar externalización por variables de entorno/secret manager y rotación en los servicios. Fecha límite: `2026-12-18`
	
* **Paso 6 — Corrección de vulnerabilidad alta en `catalog` (`zod@4.6.7`):**
  * **Instalación (`npm install --save-exact zod@4.6.7`):** Cambió 1 paquete y auditó 61 paquetes en `5s`; el reporte general bajó de `4` a `3` vulnerabilidades (`2 moderate`, `1 high`, quedando solo `vite` en dev).
  * **Auditoría de producción (`npm audit --omit=dev`):** Quedan **2 vulnerabilidades** (`2 moderate severity vulnerabilities`: `@hono/node-server` y `hono`); la vulnerabilidad alta (`zod`) quedó resuelta.
  * **Pruebas (`npm test`):** Siguen pasando todas — `2 test files passed (2)`, `29 tests passed (29)` en `768ms` (`tests/services.test.ts` 11 tests, `tests/shifts.test.ts` 18 tests)[cite: 35, 36, 37].
  
  * **Paso 7 — Actualización de dependencias en `incidents` (`uv lock --upgrade-package` + `uv run pytest`):**
  * **Paquetes actualizados (38 resueltos en `1.14s`):** `certifi` pasó de `v2026.7.22` a `v2026.11.20` (superando la versión corregida `2026.10.18` de `PYSEC-2026-4320`) y `opentelemetry-api` pasó de `v1.45.0` a `v1.46.1` (superando las versiones corregidas `1.45.1` / `1.45.2` de `CVE-2026-114603` y `CVE-2026-126360`).
  * **Pruebas (`uv run pytest`):** `82 passed, 1 warning in 2.68s` (apareciendo un `DeprecationWarning` en `fastapi/telemetry/_api.py` por el módulo `opentelemetry._logs` en la versión `1.46.1`).

### Preguntas de cierre — Parte 4

* **¿Qué hallazgo fue el más difícil de decidir y por qué?**
  Los hallazgos de secretos hardcodeados (`NOTIFICATIONS_API_KEY` en `compose.yaml` y `services/incidents/src/incidents/config.py`, `defaultAPIKey` en `services/notifications/server.go` y el ejemplo en `services/notifications/README.md`) y las 37 vulnerabilidades de la biblioteca estándar de Go (`go1.23.12`): no basta con subir un paquete del proyecto, sino que implican cambios transversales (extraer claves a variables de entorno o gestor de secretos, rotar credenciales y actualizar el runtime/toolchain de Go) y coordinar su impacto operativo sin romper el entorno del taller ni otros servicios.

* **¿Por qué los hallazgos de Go no se arreglan con un comando como los otros?**
  Porque las 37 vulnerabilidades reportadas por `govulncheck` están en la **biblioteca estándar de Go** (`net/http`, `crypto/x509`, `net/url`, `crypto/tls`, `net/textproto`, `encoding/asn1`, `encoding/pem`) compilada con `go1.23.12`, no en una dependencia de `go.mod` que se pueda parchear solo con `go get` o `npm install`; corregirlas requiere actualizar la versión del compilador/runtime de Go (por ejemplo, a `go1.24.x`–`go1.26.x`, según el `Fixed in` de cada advisory) y recompilar/validar el servicio.

* **Uno de los hallazgos de secretos está en la carpeta `tarea/ : ¿es un secreto real?**
  **No.** El hallazgo en `tarea/03-secreto.patch` (`CATALOG_API_KEY`) es un secreto sintético de prueba incluido dentro del material del taller para verificar la detección de secretos por parte de `gitleaks`, por lo que no corresponde a una credencial real de producción.
```
## Parte 5. El gate de calidad en CI

* **Paso 2 — Ejecución inicial del workflow `Gate de calidad` (modo informativo):**
  * **Estado general:** Ambos jobs pasaron en **verde** (`#1`):
    * `calidad-y-seguridad`: **Verde** (`38s`) — ejecutó `Nota del código`, `Code smells`, `Seguridad de la infraestructura`, `Dependencias de catalog`, `Dependencias de incidents`, `Dependencias de notifications` y `Secretos` sin detener el flujo porque los pasos aún operan en modo informativo (`continue-on-error: true`).
    * `construye-imagenes`: **Verde** (`44s`) — construyó `pager-incidents`, `pager-catalog` y `pager-notifications` al no existir bloqueo previo.
	
	* **Paso 3 — Reglas configuradas en el gate (`gate-calidad.yml`):**
  * **Bloquean el gate (hacen fallar el check si no se cumplen):**
    * `Nota del código` (`km score --trend "$BASE" --fail-if-worse --gate-scope changed`): falla si un archivo modificado en el PR empeora su nota respecto a la rama base.
    * `Seguridad de la infraestructura` (`km infra smells --since-ref "$BASE" --fail-on hard-coded-secret,empty-password`): falla si algún archivo de infraestructura tocado contiene secretos literales o contraseñas vacías.
    * `Dependencias de catalog` (`npm audit --omit=dev --audit-level=high`): falla si existen vulnerabilidades de severidad alta o crítica en dependencias de producción (`--omit=dev`).
    * `Dependencias de incidents` (`uv export` + `pip-audit ... --no-deps --disable-pip`): falla si `pip-audit` detecta vulnerabilidades conocidas en las dependencias de producción exportadas.
    * `Secretos` (`gitleaks detect --redact -v --log-opts="$BASE..HEAD"`): falla si se detectan secretos en los commits introducidos por el PR.
  * **Solo informan / no bloquean:**
    * `Code smells` (`km smells --since-ref "$BASE"`): reporta hallazgos en los archivos modificados sin detener el job.
    * `Dependencias de notifications` (`govulncheck ./...` con `continue-on-error: true`): informa vulnerabilidades alcanzables del código, pero no bloquea porque los hallazgos detectados corresponden a la biblioteca estándar de Go y requieren actualizar la versión de Go del servicio.
	
	* **Regla de protección de rama en `main` (fork):** Se configuró en `Settings -> Branches` sobre `main` la exigencia de que los status checks `calidad-y-seguridad` y `construye-imagenes` pasen antes de permitir el merge.
	
	* **Paso 5 — Prueba del gate con secreto literal (`prueba-gate`):**
  * Se agregó `CATALOG_API_KEY` en `compose.yaml`, se confirmó con `git diff`, se comprometió en la rama `prueba-gate` (commit `a2b84e6`) y se publicó en `origin/prueba-gate` para abrir el PR hacia `main`[cite: 23].
  * **Resultado en el PR:** `[Anotar qué checks fallaron —por ejemplo, Seguridad de la infraestructura y/o Secretos— y si el merge quedó bloqueado por la protección de rama]`.
  
  * **Paso 6 — Bloqueo efectivo en el Pull Request (`prueba-gate`):**
  * El check obligatorio `Gate de calidad / calidad-y-seguridad (pull_request)` falló (`Failing after 19s`), mientras `Gate de calidad / construye-imagenes (pull_request)` pasó (`Successful in 44s`).
  * Gracias a la regla de protección de rama en `main`, el botón **Merge pull request** quedó bloqueado (no permite mergear sin que pasen los checks requeridos)[cite: 24].

### Preguntas de cierre — Parte 5

* **Qué bloquea tu gate y qué deja pasar. Nombra un problema que se le escaparía.**
  * **Bloquea:** Que un archivo modificado empeore su nota de salud de código (`km score --trend "$BASE" --fail-if-worse --gate-scope changed`), que un archivo de infraestructura tocado tenga secretos literales o contraseñas vacías (`km infra smells --since-ref "$BASE" --fail-on hard-coded-secret,empty-password`), que existan vulnerabilidades altas o críticas en dependencias de producción de `catalog` (`npm audit --omit=dev --audit-level=high`) o vulnerabilidades en `incidents` (`pip-audit`), y que `gitleaks` detecte secretos en el rango de commits del PR (`--log-opts="$BASE..HEAD"`).
  * **Deja pasar:** Los *code smells* de los archivos modificados (`km smells --since-ref "$BASE"`), los *smells* de infraestructura que no estén en `--fail-on` (como acciones sin fijar por SHA), las vulnerabilidades moderadas de `catalog` (`--audit-level=high`), las vulnerabilidades de `devDependencies` (`--omit=dev`) y los hallazgos de `govulncheck` en `notifications` (`continue-on-error: true`).
  * **Un problema que se le escaparía:** Un bug lógico o de regla de negocio que pase las pruebas existentes (como un mutante sobreviviente o un caso borde no cubierto por tests, o un defecto en un archivo no tocado por el PR), o bien una vulnerabilidad de severidad moderada en producción que supere el umbral `--audit-level=high`.

* **¿Cuántos secretos reportó el paso y cuántos agregó el parche? Si no coinciden, ¿por qué? ¿Qué le pasará al próximo que cambie `compose.yaml`?**
  * El parche agregó **1** secreto (`CATALOG_API_KEY` en `compose.yaml`), y el paso de `gitleaks` sobre `$BASE..HEAD` reporta **1** hallazgo correspondiente a ese nuevo secreto agregado en el PR (a diferencia del escaneo completo del historial de la Parte 4, que detectó `7` hallazgos en commits anteriores).
  * **¿Qué le pasará al próximo que cambie `compose.yaml`?** Como `km infra smells --since-ref "$BASE" --fail-on hard-coded-secret,empty-password` evalúa **completo** cualquier archivo de infraestructura tocado en el PR, si alguien modifica `compose.yaml` en un PR futuro y ese archivo aún conserva un secreto literal, el gate fallará aunque el secreto no haya sido introducido en ese mismo commit.

* **El paso de `notifications` no bloquea aunque encuentra vulnerabilidades. ¿Es una buena decisión? ¿Hasta cuándo?**
  * **Sí, es una decisión pragmática** en este contexto, porque los hallazgos de `govulncheck` en `notifications` están en la biblioteca estándar de Go (`go1.23.12`) y no se resuelven con un simple bump de dependencia en `go.mod`, sino actualizando el runtime/versión de Go del servicio y validando el entorno.
  * **¿Hasta cuándo?** Solo de forma temporal, hasta que se actualice la versión de Go del servicio a una versión parcheada (según el `Fixed in` de cada vulnerabilidad) y se verifique que el servicio compila y pasa pruebas sin regresiones; ahí debería quitarse `continue-on-error: true` para que vuelva a bloquear regresiones.

* **Quitaste el secreto con un commit nuevo. ¿Sigue en el historial de la rama `prueba-gate`? ¿Qué habría que hacer si fuera un secreto real?**
  * **Sí, sigue en el historial** de la rama `prueba-gate` (y en el rango de commits del PR), porque un commit nuevo que borra la línea no reescribe la historia anterior de Git.
  * **¿Qué habría que hacer si fuera un secreto real?** Primero **revocar y rotar** de inmediato la credencial/clave expuesta (asumiendo que pudo quedar comprometida desde que se subió), luego **limpiar el historial** de Git (por ejemplo, con `git filter-repo` o BFG) y forzar la actualización de las ramas/refs si corresponde, asegurándose finalmente de inyectar el nuevo secreto mediante variables de entorno o un gestor de secretos y no en código o archivos versionados.
  
  ## Parte 6. Seguridad de contenedores

* **Paso 2 — Imágenes locales disponibles (`docker images`):**
  * `pager-catalog:latest` — ID: `70ffbb36ac9c` | *Disk Usage*: `254MB` | *Content Size*: `62.9MB`
  * `pager-incidents:latest` — ID: `c5b1a88eea4c` | *Disk Usage*: `266MB` | *Content Size*: `62.5MB`
  * `pager-notifications:latest` — ID: `9f9047efa53f` | *Disk Usage*: `14.7MB` | *Content Size*: `3.31MB`
  
  * **Paso 3 — Inspección de `pager-incidents` (`Dockerfile`, usuario, historial y archivos):**
  * **Multi-stage build y base:** Usa `python:3.12-slim` como etapa `builder` (instalando dependencias con `uv sync --frozen --no-dev`) y `python:3.12-slim` como imagen final copiando `/app` desde `builder`.
  * **Usuario de ejecución:** `docker inspect -f '{{.Config.User}}'` devuelve `nobody` (confirmado también en el `Dockerfile` con `USER nobody`), evitando correr el proceso `uvicorn` como `root`.
  * **Capas y contexto (`docker history` y `ls -a services/incidents`):** La capa más pesada copiada en la etapa final corresponde a `COPY /app /app` (`69.6MB`), y en el directorio existen `.dockerignore`, `.gitignore`, `Dockerfile`, `README.md`, `migrations`, `pyproject.toml`, `src`, `tests` y `uv.lock` (además de artefactos locales como `.venv`, `.coverage` y `.pytest_cache`).
  
  * **Paso 4 — Ejecución de instancias y verificación (`pager-a` y `pager-b`):**
  * Se levantaron dos contenedores en segundo plano (`--detach --rm`) a partir de `pager-incidents`:
    * `pager-a` (`-p 9001:8080`, puerto por defecto `8080`)
    * `pager-b` (`-e PORT=9090 -p 9002:9090`, puerto parametrizado por variable de entorno)
  * La verificación del endpoint devolvió `{"status":"ok"}`, confirmando que la aplicación responde correctamente en los puertos expuestos
  
  ### Preguntas de cierre — Parte 6

* **Qué cumple la lista y qué no.**
  * **Cumple:**
    * Construcción de imágenes para los tres servicios (`pager-catalog`, `pager-incidents`, `pager-notifications`) y verificación de que `pager-incidents` responde `{"status":"ok"}` en ejecución[cite: 11, 15, 17].
    * Ejecución de `pager-incidents` bajo usuario no privilegiado (`nobody`), reduciendo el riesgo de escalamiento de privilegios si se compromete el proceso[cite: 16].
    * Parametrización del puerto de escucha mediante variable de entorno (`PORT`, por defecto `8080`, probado en `9090` dentro del contenedor)[cite: 16, 18].
  * **No cumple / aspectos a mejorar:**
    * `pager-incidents` usa `python:3.12-slim` con `USER nobody` sin fijar un UID numérico explícito ni endurecimiento adicional de contenedor (como sistema de archivos raíz de solo lectura `--read-only`, `cap_drop: ALL` o `no-new-privileges`), y en su directorio de trabajo local existen archivos de desarrollo/prueba (`.venv`, `.coverage`, `.pytest_cache`, `tests`) que conviene aislar vía `.dockerignore` según lo que necesite la imagen[cite: 16].
    * En la salida de `docker images` también se observa `pager-tools:latest` (`1.06GB`), una imagen de herramientas pesada que no debe mezclarse ni desplegarse como imagen de aplicación en producción[cite: 15].

* **¿A qué se debe la diferencia de tamaño entre las tres imágenes?**
  Se debe al **runtime, base y dependencias** de cada servicio y a su empaquetado (`pager-notifications` `14.7MB` / content size `3.31MB` vs. `pager-catalog` `254MB` / `62.9MB` y `pager-incidents` `266MB` / `62.5MB`)[cite: 15]:
  * `pager-notifications` (Go) compila un binario autocontenido liviano sin necesidad de arrastrar un intérprete pesado ni un árbol extenso de dependencias en tiempo de ejecución.
  * `pager-catalog` (Node.js) y `pager-incidents` (Python/`uv`) incluyen el runtime correspondiente y sus librerías/dependencias de aplicación (por ejemplo, `python:3.12-slim` y el entorno virtual generado con `uv`), lo que incrementa el tamaño total frente a un binario compilado en Go[cite: 15, 16].

* **La misma imagen corrió en dos puertos sin reconstruirla: ¿por qué importa eso para desplegar?**
  Porque garantiza **inmutabilidad del artefacto** (*build once, deploy anywhere*): el mismo digest/imagen validado en CI y pruebas se promueve a distintos entornos o instancias sin recompilar ni alterar el código empaquetado, cambiando solo la configuración externa (como `-e PORT=9090` y el mapeo de puertos `-p 9001:8080` / `-p 9002:9090`)[cite: 18]. Esto evita discrepancias entre lo probado y lo desplegado, y facilita escalar réplicas en el mismo host o entorno sin conflictos de puerto.
