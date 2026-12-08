<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/logo-light.png">
    <img src="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/logo-light.png" width="100" height="100" alt="Logotipo de CapyWatcher">
  </picture>

  <h1>CapyWatcher: ¿quién creó este archivo?</h1>

  <p><strong>Haz clic derecho en un archivo nuevo de Windows y mira qué programa lo creó, y qué agente de IA inició ese programa.</strong></p>

  <p><a href="https://apps.microsoft.com/detail/xpdn41dl68vztm"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/store/es-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/store/es-dark.svg">
    <img src="https://raw.githubusercontent.com/capywatcher/capywatcher/main/images/store/es-dark.svg" height="48" alt="Descargar desde Microsoft Store">
  </picture></a></p>

  <p><a href="https://apps.microsoft.com/detail/xpdn41dl68vztm">Instalar desde Microsoft Store</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/es/">Sitio web oficial de CapyWatcher</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/es/download">Descargar la prueba gratuita</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/es/pricing">Ver precios</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/es/release-notes">Leer las notas de la versión</a> &nbsp;·&nbsp; <a href="https://capywatcher.com/es/docs">Leer la guía de uso</a></p>

  <p>Windows 11, o Windows 10 versión 1803 o posterior, de 64 bits (x64). Gratis durante 7 días, sin tarjeta y sin correo.</p>

  <p>Última versión: <strong>1.2.0</strong>, del 4 de diciembre de 2026.</p>

  <p>
    <a href="https://x.com/CapyWatcherApp"><img src="https://img.shields.io/badge/X-CapyWatcherApp-000000?style=flat-square&logo=x&logoColor=white" alt="Seguir a @CapyWatcherApp en X"></a>
    &nbsp;
    <a href="https://capywatcher.com/es/release-notes/rss.xml"><img src="https://img.shields.io/badge/RSS-capywatcher.com-FF7A1A?style=flat-square&logo=rss&logoColor=white" alt="Feed RSS de las notas de la versión"></a>
    &nbsp;
    <a href="mailto:support@capywatcher.com"><img src="https://img.shields.io/badge/Email-support%40capywatcher.com-30363D?style=flat-square&logo=maildotru&logoColor=white" alt="Escribir a support@capywatcher.com"></a>
  </p>

  <p><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.de.md">Deutsch</a> &nbsp;·&nbsp; Español &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <a href="README.it.md">Italiano</a> &nbsp;·&nbsp; <a href="README.pl.md">Polski</a> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="README.zh-TW.md">繁體中文</a></p>
</div>

![Quién creó este archivo: la respuesta con clic derecho nombra el programa que creó un archivo nuevo, con el usuario y la hora.](images/es/answer.png)

## Para qué sirve

Windows no guarda qué programa creó un archivo, y la mayoría de las herramientas solo ven lo que pasa mientras las miras. CapyWatcher funciona en segundo plano y registra cada archivo nuevo en las carpetas que elijas: el programa que lo creó, el programa que inició a ese, el usuario y la hora. Cuando aparece un archivo y te preguntas de dónde salió, la respuesta ya está ahí.

Está pensado para quienes usan agentes de IA de programación como Claude Code, Codex o Cursor, para usuarios avanzados de Windows con archivos misteriosos, y para cualquiera que quiera saber qué instalador, juego, descarga o script dejó un archivo en su equipo.

## Funciones

### La respuesta con clic derecho

Haz clic derecho en un archivo en el Explorador de archivos (en Windows 11, en Mostrar más opciones) y selecciona CapyWatcher: ¿quién creó este archivo? Una ventana pequeña muestra qué programa lo creó, cuándo, para qué usuario, y la cadena de programas que lo iniciaron. También puedes consultar un archivo desde la app, o soltar archivos y carpetas en su ventana.

### El submenú del Explorador

Haz clic derecho en un archivo, una carpeta o una unidad, también pendrives y unidades de red, para abrir el submenú de CapyWatcher: mostrarlo en Historial, supervisarlo o dejar de hacerlo, bloquear o desbloquear una carpeta, y activar o desactivar sus avisos de borrado o de modificación.

### Qué está usando este archivo

Haz clic derecho en un archivo o una carpeta para ver cada programa que lo usa, con su icono, su nombre y su usuario. Cierra un programa desde ahí, o detenlo si no se cierra. En una carpeta, la app comprueba los primeros 5000 archivos.

### El historial por programa

Empieza por un programa y mira cada archivo que creó. Busca en rutas, programas y usuarios, y filtra por programa, proceso principal, usuario e intervalo de tiempo, con un recuento junto a cada uno. Oculta un proceso que crea archivos todo el día (con Deshacer) y guarda las filas filtradas en un archivo CSV. Los archivos eliminados se ven atenuados, y Ocultar eliminados los oculta. Selecciona varias filas para copiar sus rutas. De un archivo que un programa modificó, la columna Modificado por muestra el último programa que lo modificó, su usuario y la hora.

![Historial filtrado por un programa: cada archivo nuevo que creó en tus carpetas supervisadas, con búsqueda y exportación a CSV.](images/es/history.png)

### Lo que escribió tu agente de IA

Un archivo escrito por `cargo.exe` o `node.exe` también indica el programa que lo inició, por ejemplo `claude.exe`. Así ves qué escribió tu agente de IA y dónde. Como `git blame`, para archivos nuevos.

### Varios archivos y cambios de nombre

Selecciona varios archivos, haz clic derecho y mira el programa de cada uno. Una descarga renombrada al terminar sigue indicando el navegador que la guardó.

### Solo las carpetas que elijas

Elige las carpetas que quieres supervisar, en cualquier unidad de tu equipo, un pendrive, o una unidad de red o carpeta compartida que añadas. Una unidad que no está conectada conserva su configuración hasta que vuelve. Carpetas supervisadas también muestra cuántos archivos se crearon y se borraron en cada una: hoy, en 7 o 30 días, o desde que empezó la supervisión.

### Bloqueos, avisos de borrado y avisos de modificación

Cada carpeta supervisada tiene su propio candado y su propia campana, y puedes usar uno de los dos o ambos. Bloquea una carpeta supervisada, y nada podrá borrar, mover ni cambiar el nombre de sus archivos hasta que la desbloquees. Un programa que se ejecute como administrador puede quitar el bloqueo, y CapyWatcher lo vuelve a poner en menos de 2 segundos y te avisa. Activa los avisos de borrado desde la campana de una carpeta supervisada, y una notificación de Windows te dirá qué programa borró archivos, los primeros que borró y cuántos más, con botones para bloquear la carpeta o detener el programa. Activa los avisos de modificación desde la misma campana, y una notificación te dirá qué programa modificó qué archivos. Puedes silenciar un programa de confianza en esa carpeta o detenerlo.

### Un historial bajo tu control

Elige cuánto tiempo se conserva el historial, cuánto puede crecer, qué pasa al llegar al límite y en qué carpeta se guarda. Bórralo entero cuando quieras.

### Discreto, junto al reloj

La app se inicia con Windows en el área de notificación, junto al reloj. Las notificaciones de Windows te avisan cuando hay una actualización lista y cuando el historial está casi lleno, y las versiones nuevas pueden instalarse solas.

### A tu manera

Temas claro y oscuro, y contraste alto de Windows. Cada vista se maneja por completo con el teclado y con un lector de pantalla, y sigue el ajuste Tamaño del texto de Windows hasta el 225 %. Guarda tu configuración en un archivo y cárgala en otro equipo.

### Ligero para tu equipo

El servicio en segundo plano usa unos 8 MB de memoria. La aplicación usa unos 4 MB y casi nada de CPU en el área de notificación, 23 MB minimizada y de 50 a 90 MB con la ventana abierta. El servicio se mantiene cerca del 0 % de CPU en reposo y en torno al 1 % incluso cuando se escriben miles de archivos por segundo. Medido en el Administrador de tareas en Windows 11 con 12 núcleos.

### En 9 idiomas

Inglés, alemán, español, francés, italiano, polaco, portugués (Brasil), japonés y chino tradicional. La app usa el idioma de Windows si lo tiene.

## Privacidad

El historial se queda en tu equipo, y el servicio que supervisa tus carpetas no tiene acceso a la red. Allí está cifrado, así que otros programas no pueden leerlo, y una copia no se puede abrir en ningún otro equipo, ni siquiera en uno con CapyWatcher y una licencia válida. Sin cuenta y sin estadísticas de uso. Dos comprobaciones se conectan a internet, al servidor de la app: la comprobación de la licencia y la búsqueda de actualizaciones. Nunca envían tus archivos, tu historial ni el nombre de tu equipo.

[Leer la política de privacidad](https://capywatcher.com/es/privacy)

## Los límites, con sinceridad

- Registra los archivos nuevos desde que lo instalas, así que no puede decirte nada de los anteriores.
- El Historial registra los archivos creados o renombrados en las carpetas supervisadas. Muestra cuándo se elimina un archivo registrado, pero no qué programa lo eliminó. De un archivo modificado muestra el último programa que lo modificó, pero no qué cambió dentro.
- En una unidad de red o una carpeta compartida, solo registra lo que hacen los programas de tu equipo.
- Registra qué programa creó un archivo. Una carpeta bloqueada no deja borrar, mover ni cambiar de nombre sus archivos, pero sí crear archivos nuevos.

## Precio

Prueba todas las funciones gratis durante 7 días, sin tarjeta y sin correo. Después pagas una sola vez: 49 $ para hasta 3 equipos, o desde 13,30 $ por equipo con el plan flexible. Para muchos equipos, pon la clave en el comando de instalación, como muestra la [página de descarga](https://capywatcher.com/es/download#it), y cada equipo la activa por sí solo.

Los precios están en dólares estadounidenses. Al pagar se pueden añadir impuestos, según dónde vivas.

[Ver precios](https://capywatcher.com/es/pricing)

## Sobre este repositorio

CapyWatcher es de código cerrado, así que este repositorio contiene su página de producto, no su código.

Todos los derechos reservados. Los [términos de uso](https://capywatcher.com/es/terms#ip) dicen lo que puedes hacer con la app.

## Blog

- Blog: [capywatcher.com/es/blog](https://capywatcher.com/es/blog), con un [feed RSS](https://capywatcher.com/es/blog/rss.xml)

## Hecho por Admiral Capy

[Seguir a @AdmiralCapy en X](https://x.com/AdmiralCapy) · [Leer sobre el creador](https://capywatcher.com/es/about)
