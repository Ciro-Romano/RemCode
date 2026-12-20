# RemCode V0.1.0: alcance

> Estado: borrador para revisión · Fecha: 2026-11-28

## 1. Qué es RemCode

RemCode es un asistente de escritorio que corre en segundo plano y funciona como **consultor rápido de comandos**. Vive en la bandeja del sistema; con un atajo de teclado global se abre una paleta de búsqueda, el usuario escribe lo que quiere hacer ("crear venv", "activar entorno") y RemCode muestra el comando correcto para su sistema operativo y su shell, listo para copiar.

La unidad de contenido es la **receta**: un comando con explicación, variantes por sistema y shell, y variables que el usuario completa (ver [02-modelo-de-receta.md](02-modelo-de-receta.md)).

## 2. Para quién

Desarrolladores que alternan entre Linux y Windows y no quieren recordar las diferencias de sintaxis entre bash, PowerShell y cmd para tareas que repiten a menudo. El primer usuario es el propio autor.

## 3. Problema que resuelve en V0.1.0

Los comandos de entornos virtuales de Python cambian según el sistema y la shell (`source venv/bin/activate` frente a `.\venv\Scripts\Activate.ps1`), tienen trampas conocidas (la política de ejecución de PowerShell, `python3-venv` faltante en Debian/Ubuntu, `pip freeze >` que en Windows PowerShell 5.1 escribe UTF-16) y se buscan una y otra vez en internet. V0.1.0 resuelve eso para **venv y pip**, con un conjunto chico de recetas de **Git** como complemento.

## 4. Casos de uso de V0.1.0

1. **Consultar un comando.** Pulso el atajo, escribo "activar", elijo la receta y veo el comando para mi shell actual.
2. **Completar variables.** La receta "Crear entorno virtual" me pide el nombre (por defecto `.venv`); el comando se actualiza mientras escribo.
3. **Copiar y volver.** Con Enter el comando va al portapapeles y la paleta se oculta.
4. **Ver otra variante.** Estoy en Linux pero quiero el comando para PowerShell (para documentar o ayudar a alguien): cambio la variante con una pestaña o con Tab.
5. **Entender antes de usar.** Cada receta muestra una explicación corta y, si corresponde, advertencias ("esto borra la carpeta").
6. **Agregar una receta propia.** Desde la ventana principal creo una receta con título, variantes y variables; queda guardada localmente y aparece en la búsqueda.

## 5. Qué entra en V0.1.0

| Área | Incluye |
|---|---|
| Segundo plano | Ícono en la bandeja con menú (Abrir paleta, Abrir RemCode, Salir). Arranca minimizado. |
| Atajo global | Un atajo configurable que muestra u oculta la paleta (propuesta: `Ctrl+Alt+Espacio`). |
| Paleta rápida | Búsqueda por título, alias y etiquetas, tolerante a errores de tipeo y a tildes. Navegación completa con teclado. |
| Variables | Campos para las variables de la receta, con valor por defecto y validación simple. |
| Variantes | Detección automática de sistema y shell preferida; cambio manual de variante. |
| Copiar | Copia al portapapeles con Enter; confirmación visual breve. |
| Catálogo inicial | Recetas de venv, pip y Git básicas incluidas de fábrica ([03-catalogo-inicial.md](03-catalogo-inicial.md)). Son de solo lectura, pero se pueden duplicar y editar. |
| Recetas propias | Crear, editar, duplicar y borrar recetas propias en la ventana principal. |
| Persistencia | SQLite local, sin cuenta ni conexión a internet. |
| Ajustes mínimos | Atajo, shell preferida por sistema, tema claro u oscuro, iniciar con el sistema. |
| Plataformas | Linux (X11 primero) y Windows 10/11. |

## 6. Qué no entra en V0.1.0

- **Ejecutar comandos** desde RemCode. Solo consultar y copiar; ejecutar trae riesgos y complejidad (terminal embebida, permisos, salida en vivo).
- Sincronización en la nube, cuentas o compartir recetas.
- Importar o exportar recetas (candidato para V0.2.0).
- Recetas con varios pasos encadenados (candidato para V0.2.0).
- Editor Monaco: para recetas de una línea alcanza un campo de texto con resaltado simple. Se reevalúa cuando haya recetas largas o scripts.
- macOS (no se prueba, aunque el diseño no debería impedirlo).
- Soporte completo de Wayland para el atajo global (ver decisiones abiertas).
- Integración con Gitin WorkSpace u otras apps.

## 7. Criterios de aceptación

V0.1.0 está terminada cuando:

1. En Linux (X11) y en Windows 11, RemCode arranca en la bandeja y el atajo abre la paleta en menos de 300 ms.
2. Desde el atajo hasta tener un comando de venv en el portapapeles hacen falta como máximo: atajo, 1 a 3 palabras, Enter.
3. Todas las recetas del catálogo inicial tienen variante para bash, PowerShell y cmd (o explican por qué una variante no aplica), y cada comando fue probado a mano en su shell.
4. Una receta propia creada por el usuario sobrevive a un reinicio de la app.
5. La app funciona sin conexión a internet.
6. Hay pruebas automatizadas para el motor de búsqueda, el reemplazo de variables y el acceso a datos.

## 8. Decisiones abiertas

Se resuelven en el paso 2 (arquitectura), salvo que se indique otra cosa.

1. **Atajo global en Linux con Wayland.** En Wayland las apps no pueden registrar atajos globales directamente. Opciones: soportar solo X11 en V0.1.0, usar el portal `GlobalShortcuts` de XDG donde exista, o documentar cómo crear el atajo desde el entorno de escritorio (que lance `remcode --toggle`).
2. **Bandeja y atajo desde Python.** Candidatas: `pystray` para la bandeja y `pynput` o `keyboard` para el atajo, junto con una ventana pywebview oculta que se muestra y se esconde.
3. **Una ventana o dos.** Paleta flotante sin bordes más ventana principal, o una sola ventana que cambia de modo.
4. **Idioma de la interfaz.** Propuesta: español en V0.1.0, con los textos centralizados para traducir después. Las recetas tienen alias en español y en inglés para la búsqueda.
5. **Formato del catálogo de fábrica.** Propuesta: archivo YAML versionado en el repo que se carga en SQLite al iniciar, para revisar los cambios del catálogo en las PR.
