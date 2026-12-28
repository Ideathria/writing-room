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
