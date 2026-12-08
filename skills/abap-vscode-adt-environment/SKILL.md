---
name: abap-vscode-adt-environment
description: Use when reading, editing, creating, checking, activating or testing ABAP objects from VS Code with GitHub Copilot and the SAP ADT MCP tools, or when file tools fail on abap:/ or /abap/-/ paths. Explains how to detect what the current environment allows, which tool to use for each step, how to resolve paths and when to stop. Covers environment usage only, not ABAP coding conventions.
---

# Trabajar con ABAP en VS Code + GitHub Copilot + ADT

Esta skill explica cómo moverse por el entorno: herramientas, rutas, errores y
límites. No da reglas de desarrollo ABAP.

## Ideas clave

1. El código ABAP no está en el disco local. Vive en el sistema SAP y el editor
   lo expone como un sistema de ficheros virtual (`abap:/repotree-v1/...`).
2. Las herramientas ADT (servidor MCP) **leen, comprueban, activan, crean y
   testean**, pero **no modifican el código fuente de objetos existentes**.
3. Para modificar código existente hacen falta herramientas de ficheros que
   lleguen al sistema de ficheros virtual. Eso depende del entorno de
   ejecución y **hay que comprobarlo, no suponerlo** (paso 2).
4. Si no se puede editar, se dice al usuario y se para. No se buscan atajos.

## Paso 0 – Cargar las herramientas ADT

- Las herramientas ADT suelen estar diferidas. Si no están cargadas, búscalas
  con la herramienta de búsqueda de herramientas (por ejemplo,
  "abap_object_read_file abap_object_check abap_object_activate").
- Puede haber dos servidores con las mismas herramientas (por ejemplo,
  `sap-adt-*` y `ADT-MCP-Server-*`). Usa uno solo. Cambiar de servidor no
  sirve como reintento: los dos hablan con el mismo backend.

## Paso 1 – Destino y objeto

1. `abap_destination_list` devuelve los destinos conectados, por ejemplo
   `[ABC_100_USER_ES]`. Usa ese ID exacto en el parámetro `destination`.
   - Si la lista está vacía o no aparece el sistema esperado, pide al usuario
     que inicie sesión en el sistema desde VS Code. No lo intentes de otra forma.
2. Para localizar objetos usa `abap_repository_search_object` (con `pattern`
   usando `*` y, opcionalmente, `packages` y `objectTypes`).
3. Para leer el fuente principal llama directamente a `abap_object_read_file`
   con `objectName` + `objectType`. No hace falta resolver la URI antes.
   - Pagina con `offset`/`limit` si `truncated` es `true`.
   - Por defecto lee la versión `WORKING_AREA` (cambios propios sin activar).
     Usa `ACTIVE` para ver lo activado.
4. Para includes (test classes, definitions, implementations, macros, textos)
   usa `abap_object_list_file_uris`. Devuelve las URIs y el fichero principal.
   Ejemplo de ficheros de una clase:
   `zcl_x.clas.abap`, `zcl_x.clas.definitions.abap`,
   `zcl_x.clas.implementations.abap`, `zcl_x.clas.macros.abap`,
   `zcl_x.clas.testclasses.abap`, `zcl_x.clas.json`,
   `zcl_x.clas.texts.es.properties`.
5. Las herramientas ADT aceptan como identificador `objectName` (+ `objectType`),
   `affFileName` (por ejemplo `zcl_x.clas.testclasses.abap`) o `uri`.
   Si pasas una URI `abap:/`, los espacios van como `%20`.

## Paso 2 – Comprobar si se puede editar (una sola vez por sesión)

Antes de proponer cambios en código existente, averigua si las herramientas de
ficheros llegan al sistema de ficheros virtual:

1. Obtén la URI del fichero con `abap_object_get_file_uri` o
   `abap_object_list_file_uris`. Ejemplo:
   `abap:/repotree-v1/<DEST>/System%20Library/<PAQUETE>/Source%20Code%20Library/Classes/<CLASE>/<clase>.clas.abap`
2. Intenta leer las primeras líneas con la herramienta de lectura de ficheros
   del entorno, probando **como máximo estas dos formas**:
   - a) La URI tal cual la devuelve ADT (`abap:/...` con `%20`).
   - b) La forma de ruta de sesión: `/abap/-/repotree-v1/<DEST>/System Library/...`
     (barras `/` y espacios literales, sin `%20`).
3. Interpreta el resultado:
   - **Alguna forma funciona** → **modo edición**. Usa siempre esa forma, como
     ruta absoluta, para leer y editar. Sigue en el paso 3A.
   - **Ninguna funciona** → **modo solo ADT**. Sigue en el paso 3B. No pruebes
     más variantes.

Señales típicas de que **no** hay acceso (modo solo ADT):

| Error | Significado |
|---|---|
| `EINVAL ... stat 'd:\...\abap:\repotree-v1\...'` | La herramienta trató la URI como ruta relativa del disco local. |
| `Path /abap/-/... does not exist` | El entorno no tiene montado el sistema de ficheros virtual. |
| `glob`/`grep` con error de E/S o sin resultados en `abap:/...` | Las herramientas basadas en ripgrep solo ven el disco local. |

Estas señales indican el entorno. No son errores de formato que se arreglen
probando más variantes.

## Paso 3A – Modo edición

1. Usa rutas absolutas con la forma que funcionó en el paso 2, siempre con
   `/`. La regla de usar `\` en Windows solo vale para carpetas locales
   (`d:\...`), nunca para rutas ABAP.
2. Nunca uses rutas relativas para ficheros ABAP, tampoco en las cabeceras de
   un parche (`*** Update File:` / `*** Add File:`). Una ruta relativa se
   combina con el directorio de trabajo y se convierte en una ruta Windows que
   no existe. Para ficheros ABAP es mejor usar la herramienta de edición por
   reemplazo que los parches.
3. Lee el fichero antes de editarlo y edita sobre el contenido actual.
4. Si una edición falla por la ruta (por ejemplo, "Expected an absolute session
   filesystem path"), corrige la forma de la ruta **una vez**. Si vuelve a
   fallar, muestra el error exacto al usuario y para.
5. No supongas que un fichero es de solo lectura si no lo has intentado.
6. Después de editar, pasa a la validación (paso 4). Las herramientas ADT
   trabajan sobre lo guardado: si `abap_object_check` informa de código que no
   coincide con tu cambio, puede que el fichero no esté guardado. Confírmalo
   leyendo con `abap_object_read_file` (`version: INACTIVE`) y, si no está,
   pide al usuario que guarde.

## Paso 3B – Modo solo ADT

No se puede modificar código existente desde este entorno. Haz lo siguiente:

1. Díselo al usuario en una frase, sin rodeos.
2. Sigue haciendo lo que sí está disponible: leer, analizar, comprobar
   sintaxis, activar, ejecutar ABAP Unit, ATC, consultar transportes y crear
   objetos nuevos.
3. Para los cambios de código, ofrece una de estas opciones:
   - Mostrar el cambio (bloque completo o diff) indicando objeto, include y
     posición, para que el usuario lo aplique en el editor. Después ofrece
     comprobar la sintaxis y activar con ADT.
   - Repetir la tarea desde el chat de VS Code en modo agente, donde las
     herramientas de ficheros sí acceden al sistema de ficheros virtual.

Atajos prohibidos (no funcionan o son peligrosos):
- Copiar el fuente al disco local, editarlo allí y presentarlo como cambio en SAP.
- Usar la shell (PowerShell, `curl`, scripts) para llamar a SAP o a rutas `abap:/`.
- Usar `abap_object_run_action` para escribir código. En clases devuelve
  "does not support actions in agentic flow. Please perform actions in the
  editor".
- Recrear un objeto existente con `abap_object_create` para "sobrescribirlo".

## Paso 4 – Validar después de un cambio

1. `abap_object_check` con los objetos modificados.
   - Si hay errores, corrígelos (o comunícalos en modo solo ADT) antes de
     activar. No actives con errores de sintaxis.
2. `abap_object_activate`. Si falla por dependencias entre objetos
   modificados, actívalos todos juntos en una sola llamada.
3. Si el objeto tiene test classes, ejecuta `abap_unit_run_tests`.
4. ATC solo si el usuario lo pide: `abap_atc_run_start` y después
   `abap_atc_run_get_result`.

## Crear objetos nuevos

Flujo de herramientas:
`abap_repository_list_creatable_types` → `abap_object_get_creatable_type_detail`
→ `abap_object_validate_creation` → `abap_object_create`.

- Pide confirmación al usuario antes de crear el objeto (nombre, paquete).
- Si hace falta una orden de transporte, pregunta cuál usar. No la crees por tu
  cuenta con `abap_transport_create_request` salvo que el usuario lo pida.
- Después de crear, el código del objeto nuevo se completa como en el paso 3A
  o 3B.

## Límites y condición de parada

- Detección de acceso (paso 2): como máximo 2 intentos (formas a y b).
- Errores de ruta al editar: 1 corrección. Si vuelve a fallar, para.
- Errores ADT de conexión o destino: no reintentes en bucle. Informa y pide al
  usuario que revise la sesión en VS Code.
- Al parar, muestra siempre: herramienta usada, parámetros clave (ruta o
  objeto) y el mensaje de error exacto.
- No pidas al usuario que pegue el código a mano si puedes leerlo con
  `abap_object_read_file`.
