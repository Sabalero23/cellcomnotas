![Cellcom Notas: organiza, planifica, recuerda](docs/banner.png)

# Cellcom Notas

App de notas para Android: textos, listas de verificación, recordatorios, calendario y notas adhesivas en la pantalla de inicio. Sin publicidad y sin crear una cuenta.

**[Descargar la última versión](https://github.com/Sabalero23/cellcomnotas/releases/latest)** · Android 5.0 o superior

## Funciones

| | |
| --- | --- |
| **Notas y listas** | Texto libre o listas para marcar, ordenar arrastrando y pegar varios renglones de una vez |
| **Por voz** | Decí "Recordame mañana a las 9 llamar a Juan" o "Lista de compras con leche y pan", revisá y guardá |
| **Colores** | Nueve grupos con nombre propio ("Trabajo", "Compras") y cantidad de notas |
| **Recordatorios** | Suenan como una alarma, también con el teléfono bloqueado. Con hora o de todo el día; una vez, o cada día, semana, mes o año |
| **Calendario** | Las notas de cada día, incluidas las que se repiten |
| **Siempre a la vista** | Widget de nota adhesiva y notas fijadas en la barra de estado |
| **Bloqueo** | Contraseña maestra que cifra el contenido de las notas elegidas |
| **Copias** | En un archivo o cifradas en tu propio servidor, con respaldo diario automático |
| **Enlaces** | Teléfonos, webs, correos, direcciones y vínculos `[[a otra nota]]` |
| **Búsqueda** | Ignora mayúsculas y acentos; también busca en la web el texto seleccionado |
| **Actualizaciones** | Avisa cuando hay una versión nueva y la instala si aceptás |
| **Orden** | Archivo, papelera, lista o cuadrícula, y modo oscuro |

## Instalación

1. Descargá el archivo `.apk` desde [Releases](https://github.com/Sabalero23/cellcomnotas/releases/latest).
2. Abrilo en el teléfono y, si Android lo pide, permití instalar apps de esa fuente.
3. Aceptá las notificaciones para recibir los recordatorios.

La app avisa cuando hay una versión nueva y ofrece instalarla. Las notas se conservan.

## Privacidad y seguridad

- Las notas se guardan en el teléfono. La app no tiene publicidad ni estadísticas de uso.
- Una vez por día consulta en GitHub si hay una versión nueva, sin enviar notas ni datos tuyos. Se puede desactivar en Ajustes.
- El dictado usa el reconocimiento de voz del teléfono, normalmente el de Google, que puede procesar el audio en internet. La app no graba ni guarda audio.
- Las notas bloqueadas se cifran con AES-256-GCM. La contraseña no se guarda: **si se olvida, esas notas no se pueden recuperar**. El título queda visible.
- Las copias en línea se cifran en el teléfono antes de subirse al servidor que configures.
- Las copias en archivo incluyen en texto legible las notas que no están bloqueadas.
- Si el teléfono tiene activada la copia de seguridad de Google, Android también puede guardar ahí la base de notas.

La [guía](docs/GUIA.md) explica cómo compilar con Android Studio, firmar y publicar versiones, instalar el servidor de copias y cambiar la gráfica.

## Problemas frecuentes

**Un recordatorio no suena.** En la app, abrí Ajustes → Recordatorios, corregí lo que aparezca con ✗ y tocá "Probar un recordatorio". En Xiaomi, Oppo, Vivo, Huawei y similares, activá también el inicio automático.

**No se puede instalar una actualización.** La versión instalada tiene otra firma. Guardá una copia desde Ajustes antes de desinstalarla.

## Licencia

© 2026 [Cellcom Technology](https://www.cellcomweb.com.ar). Todos los derechos reservados.
