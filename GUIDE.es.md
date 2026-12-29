# Writing Room — Guía de usuario

Writing Room nace del proceso real de revisión de una autora de ficción de larga extensión. Reúne el relato, las notas de investigación, las propuestas de revisión y el historial de versiones, mientras que el control definitivo sigue en manos de quien escribe.

## Primeros pasos

Instala Node.js 22.13 o posterior, extrae el paquete de código fuente, ejecuta `npm start` en su carpeta y abre `http://127.0.0.1:8787`. Crea una obra.

## Trabajar con un asistente (ejemplo ficticio)

1. Selecciona una obra. Ve a su última actualización y lee el capítulo revisado dentro de su contexto.
2. Dile o escribe a tu asistente de IA de confianza: «Capítulo 3, párrafo 12: el capitán conoce al niño desde hace solo un día. Haz que su reacción sea más contenida».
3. El asistente propone exactamente ese cambio. Una integración local de revisión de confianza configurada por separado puede enviar la propuesta para su aprobación; de lo contrario, copia manualmente la sugerencia y usa las notas para registrarla.
4. Lee la redacción más reciente en su ubicación original. Despliega el texto anterior para compararlo si es necesario y anota lo que siga estando mal. Aprueba cada párrafo propuesto con la marca de verificación y deja los demás pendientes.
5. Espera a que termine el guardado. Cuando regreses, ve a la última actualización o cambia de obra. Los borradores, las notas y las versiones se mantienen separados.

La versión pública no incluye Dot, IA integrada, reconocimiento de voz ni sincronización entre dispositivos. La base de datos predeterminada es local y se encuentra en `data/writing-room.sqlite`. Cierra la aplicación antes de hacer una copia de seguridad de toda la carpeta `data`. Nunca expongas la base de datos. Envía preguntas y errores a [Issues](https://github.com/yszwf69rmc-blip/writing-room/issues), sin incluir información privada.

## Temas de apariencia

Hay siete temas disponibles (el último es el predeterminado):

- Retro japonés
- Morado y amarillo
- Invención a contraluz
- Negro, blanco y gris
- Negro y gris de medianoche
- Macaron
- **Patio del viento**

Se conserva el tema elegido anteriormente si sigue disponible. Los temas retirados se sustituyen por Patio del viento. Manuscritos, notas, versiones y otras preferencias no cambian.

## Ancho de lectura en escritorio

El espacio de escritorio se amplía con la ventana. La barra de lectura permite elegir Amplio (predeterminado) o Cómodo; la preferencia se guarda por obra y el diseño móvil no cambia.

## v0.3: configuración inicial, personajes e importación

- En el primer inicio, elige el idioma, comprueba la carpeta local y crea o importa una obra. Si ya tienes obras, accedes directamente a su gestión. La nube no está conectada y no hay sincronización ni inicio de sesión externo. Cierra la aplicación normalmente antes de copiar toda la carpeta de datos como respaldo; no uses la misma base de datos activa en varios equipos.
- Personajes es una pestaña junto al manuscrito y las notas. Cada obra guarda por separado los nombres, perfiles y notas de hasta 200 personajes. Elige una imagen JPG/PNG/WebP (hasta 8 MB y 12 megapíxeles); solo se guarda una miniatura JPEG local (lado mayor de 512 px y hasta 350 KiB). Puedes reemplazarla o eliminarla; la imagen original no se conserva.
- En Obras, usa Importar una obra existente y elige TXT/Markdown UTF-8 (hasta 800 KB) o pega texto. El original y el texto organizado admiten hasta 200.000 unidades de código UTF-16 cada uno. Previsualiza todo el manuscrito y el desglose de capítulos; conserva las líneas vacías o crea un párrafo por línea no vacía. No se inventan títulos. Confirma para crear una obra nueva; el original se archiva aparte y puede descargarse. Cancelar antes de confirmar no guarda ni sobrescribe obras.
- Pulsa el lápiz al lado de un párrafo del borrador para editarlo allí mismo o añade un párrafo al final de un capítulo. Guarda o cancela explícitamente. Se conserva automáticamente la versión anterior; las revisiones pendientes o los conflictos impiden la sobrescritura y mantienen el texto introducido.
- Con el foco en las pestañas, usa las flechas; Alt+1/2/3 cambia entre Manuscrito/Notas/Personajes. Space/Shift+Space desplaza la lectura abajo/arriba, sin interferir con campos de texto, IME ni diálogos. El encabezado muestra la hora local del dispositivo en formato de 24 horas.

## Instalación en Windows

[ZIP de instalación en línea](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-online.zip) · [ZIP sin conexión x64](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-offline-x64.zip)

Extrae el ZIP y haz doble clic en `Install.cmd`. El paquete sin conexión incluye el entorno de ejecución oficial; el instalador en línea pide permiso antes de descargarlo si falta. Es una versión preliminar en ZIP, no un EXE/MSI firmado; falta verificar la instalación nativa en Windows.
