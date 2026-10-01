# Evidencia de una ejecución

- Tipo: directo (intento de ejecución; resultado incompleto).
- Fecha y hora: 2026-10-01; hora del intento no disponible en la salida conservada.
- Laboratorio y objetivo: Jornada, Lab 01. Completar `GetReviewStatus`, compilar y comprobar C01–C06; después ejecutar C01–C12 para identificar el estado del alcance completo. `MarkReviewed` permanece pendiente.
- Commit o diff: sin commit identificado. Diff de implementación: [CustomerFollowUpMgt.Codeunit.al](../App/src/CustomerFollowUpMgt.Codeunit.al), únicamente `GetReviewStatus`.
- Contrato utilizado: [contract.es.md](../contract.es.md), contrato docente v1.
- Harness y destino de sesión: extensión AL Test Runner 10.16.8; `Invoke-ALTestRunner -Tests All` en PowerShell, destino indicado como sandbox cloud `DEVSUC`. No se reproduce el tenant ni el identificador de extensión.
- Modelo: no registrado en la evidencia disponible.
- VS Code / Copilot / AL Language / ALTool: versiones no registradas. La salida identifica PowerShell 7.5.4 y BcContainerHelper 6.1.11; no equivale a versiones de VS Code ni de AL Language.
- Entorno BC y runner, si aplica: sandbox cloud `DEVSUC`; versión de BC no registrada. La salida del runner indica que no pudo acceder a Docker Desktop Linux Engine ni resolver el servidor/contenedor.

## Observación

| Pregunta | Evidencia local o enlace | Interpretación y límite |
| --- | --- | --- |
| Contexto descubierto/cargado | [Contrato](../contract.es.md), [preflight](../docs/preflight.md), [instrucciones AL](../.github/instructions/workshop-al.instructions.md), [instrucciones del proyecto](../.github/instructions/workshop-project.instructions.md), [reglas de fechas](../.github/skills/review-date-rules/SKILL.md) y [skill de testing](../.github/skills/skill-testing/SKILL.md) | Leídos/consultados durante esta tarea. La presencia de instrucciones en disco no demuestra por sí sola qué contexto aplicó otra sesión o agente. |
| Herramienta invocada y retorno | `Invoke-ALTestRunner -Tests All`; terminal `al-test-runner`, salida final no cero (exit code 1). La salida informa de falta de acceso a Docker, permisos insuficientes, servidor nulo y nombre de contenedor vacío. | El comando solicitó todos los tests; no ejecutó una pasada separada C01–C06. El error del harness impide certificar el resultado agregado de C01–C12. |
| Cambio realizado | [CustomerFollowUpMgt.Codeunit.al](../App/src/CustomerFollowUpMgt.Codeunit.al) | `GetReviewStatus` devuelve Unscheduled para `0D`, Overdue para fecha anterior a `AsOfDate`, DueToday para igualdad y Scheduled para fecha posterior. Conserva `CheckRequiredDate(AsOfDate)` y `CheckOptionalDate(NextReviewDate)`. No se modificó `MarkReviewed` en este incremento. |
| Comprobación ejecutada | Compilación de `App/app.json`: correcta, 0 errores y 5 advertencias AA0215 sobre nombres de archivos. Panel de fallos: C11 y C12 muestran `Workshop action pending implementation.` en `MarkReviewed`. | No hay informe local de resultados; el único archivo es [config.json](../Test/.altestrunner/config.json), configuración, no reporte. Sin informe agregado no se afirma que C01–C10 pasaran ni se certifica la ejecución completa. |
| Instrucciones protegidas | Existen [workshop-al.instructions.md](../.github/instructions/workshop-al.instructions.md) y [workshop-project.instructions.md](../.github/instructions/workshop-project.instructions.md). `git diff` de `.github/copilot-instructions.md` no produjo cambios. | `.github/copilot-instructions.md` aparece como archivo no seguido por Git; no hay una versión base en Git con la que comparar su contenido. No se atribuye aquí ningún cambio a ese archivo. |

## Resultado

La compilación de la aplicación terminó correctamente. El intento de pruebas terminó con exit code 1 por problemas de preparación/conexión del runner: Docker Desktop Linux Engine no estaba accesible y el runner reportó que no pudo resolver el servidor ni el contenedor. La salida de fallos disponible señala C11 y C12 porque `MarkReviewed` sigue pendiente, como corresponde al alcance de Lab 01; no aporta un resumen fiable de todos los casos.

Quedan sin comprobar como resultados observados: una ejecución independiente de C01–C06 y el estado de C01–C10 en la ejecución completa C01–C12. No se conservó un reporte del runner en `.altestrunner`; allí solo está `config.json`. La tabla del preflight describe expectativas, no resultados de esta ejecución.

## Siguiente acción

Responsable: usuario/instructor con acceso al sandbox. Corregir o sustituir la configuración del runner que intenta usar Docker y no resuelve el servidor; el preflight recomienda Test Explorer con perfil **Publish & Run** como ruta principal. Ejecutar primero C01–C06 y guardar el resultado observado; después ejecutar C01–C12 y guardar el reporte completo. Confirmar las versiones de BC y AL Language, la fecha/hora y el perfil realmente utilizado. Para Lab 01, C11 y C12 deben seguir fallando por `MarkReviewed` pendiente; no implementar esa función en esta nota ni en este alcance.
