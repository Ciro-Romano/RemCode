# Modelo de receta

> Estado: borrador para revisión · Fecha: 2026-11-28

Una **receta** es la unidad de contenido de RemCode: una tarea que el usuario quiere hacer ("activar un entorno virtual") con el comando para cada sistema y shell.

## Campos

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `id` | texto (slug) | sí | Identificador estable, por ejemplo `venv.activar`. El prefijo es la categoría. |
| `titulo` | texto | sí | Lo que el usuario quiere hacer, en infinitivo: "Activar entorno virtual". |
| `descripcion` | texto | sí | Una o dos frases sobre qué hace y cuándo usarla. |
| `categoria` | texto | sí | `venv`, `pip`, `git`, o una categoría del usuario. |
| `etiquetas` | lista de texto | no | Para filtrar: `python`, `windows`, `dependencias`. |
| `alias` | lista de texto | no | Otras formas de buscarla, en español e inglés: `activate`, `entrar al entorno`. |
| `variables` | lista de [Variable](#variable) | no | Valores que el usuario completa. |
| `variantes` | lista de [Variante](#variante) | sí (al menos una) | El comando para cada combinación de sistema y shell. |
| `notas` | texto | no | Advertencias o contexto extra; se muestran debajo del comando. |
| `riesgo` | `seguro` · `modifica` · `destructivo` | sí | `modifica` cambia configuración o archivos; `destructivo` borra algo y la interfaz lo resalta. |
| `origen` | `fabrica` · `usuario` | sí | Las recetas de fábrica no se editan, se duplican. |
| `version` | entero | sí | Se incrementa cuando cambia una receta de fábrica, para actualizar sin pisar copias del usuario. |
| `creada`, `actualizada` | fecha y hora | sí | Mantenidas por la app. |

### Variable

| Campo | Tipo | Descripción |
|---|---|---|
| `nombre` | texto | Nombre en la plantilla: `entorno` se usa como `{{entorno}}`. Solo letras minúsculas, números y `_`. |
| `etiqueta` | texto | Texto del campo en la interfaz: "Nombre del entorno". |
| `defecto` | texto | Valor inicial. Si no hay y la variable es obligatoria, el comando no se puede copiar hasta completarla. |
| `obligatoria` | booleano | Por defecto `true`. |
| `patron` | regex | Validación opcional. Por ejemplo `^\d+\.\d+$` para una versión de Python. |
| `ayuda` | texto | Pista opcional bajo el campo. |

### Variante

| Campo | Tipo | Descripción |
|---|---|---|
| `sistema` | `linux` · `windows` · `macos` · `todos` | Sistema operativo. |
| `shell` | `bash` · `zsh` · `powershell` · `cmd` · `cualquiera` | Shell. `cualquiera` sirve cuando el comando es idéntico en todas, como `deactivate`. |
| `comando` | texto | Plantilla con `{{variables}}`. Puede tener varias líneas. |
| `notas` | texto | Notas solo para esta variante. |

## Plantillas

- Las variables se escriben `{{nombre}}`. Para un `{{` literal se escribe `\{{`.
- El reemplazo es texto plano: RemCode no agrega comillas. Si un valor puede tener espacios, la receta pone las comillas en la plantilla (`cd "{{carpeta}}"`).
- Una variable que aparece en una variante debe estar declarada en `variables`; se valida al guardar.

## Cómo se elige la variante

1. Variante con el sistema actual **y** la shell preferida del usuario para ese sistema (por defecto `bash` en Linux y `powershell` en Windows).
2. Si no hay, variante del sistema actual con `shell: cualquiera`.
3. Si no hay, variante con `sistema: todos`.
4. Si no hay ninguna, se muestra la primera variante con un aviso "no hay versión para tu sistema".

El usuario siempre puede cambiar de variante a mano en la paleta.

## Búsqueda

Se busca sobre `titulo`, `alias`, `etiquetas` y `categoria`, sin distinguir mayúsculas ni tildes y tolerando errores de tipeo. El título pesa más que los alias, y los alias más que las etiquetas. Las recetas usadas recientemente suben en el orden.

## Ejemplo

```yaml
id: venv.crear
titulo: Crear entorno virtual
descripcion: Crea un entorno virtual de Python en la carpeta actual.
categoria: venv
etiquetas: [python, entorno]
alias: [nuevo venv, create venv, virtualenv]
riesgo: modifica
variables:
  - nombre: entorno
    etiqueta: Nombre del entorno
    defecto: .venv
    patron: '^[\w.-]+$'
variantes:
  - sistema: linux
    shell: cualquiera
    comando: python3 -m venv {{entorno}}
  - sistema: windows
    shell: cualquiera
    comando: py -m venv {{entorno}}
    notas: Si no tenés el lanzador py, usá python -m venv {{entorno}}.
notas: Agregá la carpeta del entorno a .gitignore.
```

## Guardado en SQLite (borrador)

```
receta(id PK, titulo, descripcion, categoria, notas, riesgo, origen, version, creada, actualizada)
receta_etiqueta(receta_id FK, etiqueta)
receta_alias(receta_id FK, alias)
variable(receta_id FK, orden, nombre, etiqueta, defecto, obligatoria, patron, ayuda)
variante(receta_id FK, orden, sistema, shell, comando, notas)
uso(receta_id FK, usada_en)          -- para "usadas recientemente"
```

La búsqueda puede apoyarse en una tabla FTS5 sobre título, alias y etiquetas. Se define en el paso 2.
