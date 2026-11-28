# Catálogo inicial de recetas (V0.1.0)

> Estado: borrador para revisión · Fecha: 2026-11-28

Recetas de fábrica que trae V0.1.0. Siguen el [modelo de receta](02-modelo-de-receta.md). En el paso 4 se pasan a un archivo YAML que la app carga al iniciar.

Convenciones:
- Variable por defecto del entorno: `{{entorno}}` = `.venv`.
- **bash** vale también para zsh. **PS** es PowerShell (5.1 y 7). **cmd** es el Símbolo del sistema de Windows.
- Riesgo: 🟢 seguro · 🟡 modifica · 🔴 destructivo.
- Cada comando se marca como probado cuando se verifique a mano en su shell (criterio de aceptación 3).

## venv: entornos virtuales

### venv.crear · Crear entorno virtual 🟡
Crea un entorno virtual en la carpeta actual.
Alias: nuevo venv, create venv, virtualenv · Variables: `entorno`

| Shell | Comando |
|---|---|
| bash | `python3 -m venv {{entorno}}` |
| PS / cmd | `py -m venv {{entorno}}` |

Nota (Windows): si no está el lanzador `py`, usar `python -m venv {{entorno}}`.

### venv.crear-version · Crear entorno virtual con una versión de Python concreta 🟡
Alias: venv python 3.12, elegir versión · Variables: `entorno`, `version` (patrón `^\d+\.\d+$`, ej. `3.12`)

| Shell | Comando |
|---|---|
| bash | `python{{version}} -m venv {{entorno}}` |
| PS / cmd | `py -{{version}} -m venv {{entorno}}` |

### venv.activar · Activar entorno virtual 🟢
Alias: activate, entrar al entorno, source · Variables: `entorno`

| Shell | Comando |
|---|---|
| bash | `source {{entorno}}/bin/activate` |
| PS | `.\{{entorno}}\Scripts\Activate.ps1` |
| cmd | `{{entorno}}\Scripts\activate.bat` |

Nota (PS): si aparece "la ejecución de scripts está deshabilitada", ver `venv.politica-ps`.

### venv.desactivar · Desactivar entorno virtual 🟢
Alias: deactivate, salir del entorno

| Shell | Comando |
|---|---|
| cualquiera | `deactivate` |

### venv.politica-ps · Permitir scripts en PowerShell para activar el venv 🟡
Soluciona el error "no se puede cargar Activate.ps1 porque la ejecución de scripts está deshabilitada".
Alias: execution policy, Activate.ps1 error, scripts deshabilitados

| Shell | Comando |
|---|---|
| PS (solo esta sesión) | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` |
| PS (permanente, usuario actual) | `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` |

Nota: la opción de sesión no deja cambios; la permanente afecta a todos los scripts de tu usuario.

### venv.verificar · Ver qué entorno y qué Python están activos 🟢
Alias: which python, estoy en el venv, sys.prefix

| Shell | Comando |
|---|---|
| bash | `echo $VIRTUAL_ENV && which python` |
| PS | `$env:VIRTUAL_ENV; Get-Command python` |
| cmd | `echo %VIRTUAL_ENV% & where python` |

### venv.listar-pythons · Listar versiones de Python instaladas 🟢
Alias: py --list, versiones de python

| Shell | Comando |
|---|---|
| bash | `ls /usr/bin/python3* /usr/local/bin/python3* 2>/dev/null` |
| PS / cmd | `py --list` |

### venv.instalar-modulo-linux · Instalar el módulo venv en Debian/Ubuntu 🟡
Soluciona "ensurepip is not available" o "The virtual environment was not created successfully".
Alias: python3-venv, ensurepip

| Shell | Comando |
|---|---|
| bash | `sudo apt install python3-venv` |

Nota: si usás una versión concreta, el paquete puede ser `python3.12-venv`.

### venv.eliminar · Eliminar entorno virtual 🔴
Borra la carpeta del entorno. Desactivalo antes.
Alias: borrar venv, delete venv · Variables: `entorno`

| Shell | Comando |
|---|---|
| bash | `rm -rf {{entorno}}` |
| PS | `Remove-Item -Recurse -Force {{entorno}}` |
| cmd | `rmdir /s /q {{entorno}}` |

### venv.preparar-proyecto · Preparar un proyecto desde requirements.txt 🟡
Crea el entorno, lo activa, actualiza pip e instala las dependencias.
Alias: setup proyecto, clonar y preparar · Variables: `entorno`

| Shell | Comando |
|---|---|
| bash | `python3 -m venv {{entorno}} && source {{entorno}}/bin/activate && python -m pip install --upgrade pip && python -m pip install -r requirements.txt` |
| PS | `py -m venv {{entorno}}; .\{{entorno}}\Scripts\Activate.ps1; python -m pip install --upgrade pip; python -m pip install -r requirements.txt` |
| cmd | `py -m venv {{entorno}} && {{entorno}}\Scripts\activate.bat && python -m pip install --upgrade pip && python -m pip install -r requirements.txt` |

## pip: dependencias

Todas usan `python -m pip` para asegurar que se usa el pip del entorno activo.

### pip.instalar · Instalar un paquete 🟡
Alias: pip install, agregar paquete · Variables: `paquete`

| Shell | Comando |
|---|---|
| cualquiera | `python -m pip install {{paquete}}` |

### pip.instalar-requirements · Instalar dependencias desde requirements.txt 🟡
Alias: pip install -r · Variables: `archivo` (defecto `requirements.txt`)

| Shell | Comando |
|---|---|
| cualquiera | `python -m pip install -r {{archivo}}` |

### pip.congelar · Guardar dependencias en requirements.txt 🟡
Alias: pip freeze, exportar dependencias · Variables: `archivo` (defecto `requirements.txt`)

| Shell | Comando |
|---|---|
| bash / cmd | `python -m pip freeze > {{archivo}}` |
| PS | `python -m pip freeze \| Set-Content -Encoding ascii {{archivo}}` |

Nota (PS): en Windows PowerShell 5.1, `>` guarda el archivo en UTF-16 y otras herramientas lo leen mal. `Set-Content -Encoding ascii` lo evita y funciona igual en PowerShell 7.

### pip.actualizar-pip · Actualizar pip 🟡
Alias: upgrade pip

| Shell | Comando |
|---|---|
| cualquiera | `python -m pip install --upgrade pip` |

### pip.listar · Listar paquetes instalados 🟢
Alias: pip list, ver paquetes

| Shell | Comando |
|---|---|
| cualquiera | `python -m pip list` |

### pip.desactualizados · Ver paquetes desactualizados 🟢
Alias: pip outdated

| Shell | Comando |
|---|---|
| cualquiera | `python -m pip list --outdated` |

### pip.desinstalar · Desinstalar un paquete 🟡
Alias: pip uninstall, quitar paquete · Variables: `paquete`

| Shell | Comando |
|---|---|
| cualquiera | `python -m pip uninstall {{paquete}}` |

## git: complemento

Un conjunto chico, pensado para el momento de crear un proyecto con venv. La gestión completa de Git queda para Gitin WorkSpace.

### git.ignorar-venv · Agregar el entorno virtual a .gitignore 🟡
Alias: gitignore venv · Variables: `entorno`

| Shell | Comando |
|---|---|
| bash | `echo "{{entorno}}/" >> .gitignore` |
| PS | `Add-Content -Path .gitignore -Value "{{entorno}}/" -Encoding ascii` |
| cmd | `echo {{entorno}}/>> .gitignore` |

### git.identidad · Configurar nombre y correo de Git 🟡
Alias: git config user, identidad · Variables: `nombre`, `correo`

| Shell | Comando |
|---|---|
| bash / cmd | `git config --global user.name "{{nombre}}" && git config --global user.email "{{correo}}"` |
| PS | `git config --global user.name "{{nombre}}"; git config --global user.email "{{correo}}"` |

### git.iniciar · Iniciar un repositorio con rama main 🟡
Alias: git init

| Shell | Comando |
|---|---|
| cualquiera | `git init -b main` |

### git.nueva-rama · Crear una rama y cambiarse a ella 🟡
Alias: git switch -c, checkout -b · Variables: `rama`

| Shell | Comando |
|---|---|
| cualquiera | `git switch -c {{rama}}` |

### git.deshacer-commit · Deshacer el último commit sin perder los cambios 🟡
Alias: undo commit, reset soft

| Shell | Comando |
|---|---|
| cualquiera | `git reset --soft HEAD~1` |

Nota: no usar si el commit ya se subió al remoto.

### git.descartar-archivo · Descartar cambios de un archivo 🔴
Alias: git restore, deshacer cambios · Variables: `archivo`

| Shell | Comando |
|---|---|
| cualquiera | `git restore {{archivo}}` |

### git.historial · Ver historial compacto 🟢
Alias: git log

| Shell | Comando |
|---|---|
| cualquiera | `git log --oneline --graph -n 20` |

## Resumen

| Categoría | Recetas |
|---|---|
| venv | 10 |
| pip | 7 |
| git | 7 |
| **Total** | **24** |
