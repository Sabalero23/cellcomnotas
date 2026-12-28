![Cellcom Notas: organiza, planifica, recuerda](docs/banner.png)

# Cellcom Notas

App de notas para Android: textos, listas de verificación, recordatorios, calendario y notas adhesivas en la pantalla de inicio. Sin publicidad y sin crear una cuenta.

**[Descargar la última versión](https://github.com/Sabalero23/cellcomnotas/releases/latest)** · Android 5.0 o superior

## Funciones

| | |
| --- | --- |
| **Notas y listas** | Texto libre o listas para marcar, ordenar arrastrando y pegar varios renglones de una vez |
| **Colores** | Nueve grupos con nombre propio ("Trabajo", "Compras") y cantidad de notas |
| **Recordatorios** | Con hora o de todo el día; una vez, o cada día, semana, mes o año |
| **Calendario** | Las notas de cada día, incluidas las que se repiten |
| **Siempre a la vista** | Widget de nota adhesiva y notas fijadas en la barra de estado |
| **Bloqueo** | Contraseña maestra que cifra el contenido de las notas elegidas |
| **Copias** | En un archivo o cifradas en tu propio servidor, con respaldo diario automático |
| **Enlaces** | Teléfonos, webs, correos, direcciones y vínculos `[[a otra nota]]` |
| **Búsqueda** | Ignora mayúsculas y acentos; también busca en la web el texto seleccionado |
| **Orden** | Archivo, papelera, lista o cuadrícula, y modo oscuro |

## Instalación

1. Descargá el archivo `.apk` desde [Releases](https://github.com/Sabalero23/cellcomnotas/releases/latest).
2. Abrilo en el teléfono y, si Android lo pide, permití instalar apps de esa fuente.
3. Aceptá las notificaciones para recibir los recordatorios.

Para actualizar, instalá la versión nueva encima de la anterior: las notas se conservan.

## Privacidad y seguridad

- Las notas se guardan en el teléfono. La app no tiene publicidad ni estadísticas de uso.
- Las notas bloqueadas se cifran con AES-256-GCM. La contraseña no se guarda: **si se olvida, esas notas no se pueden recuperar**. El título queda visible.
- Las copias en línea se cifran en el teléfono antes de subirse al servidor que configures.
- Las copias en archivo incluyen en texto legible las notas que no están bloqueadas.
- Si el teléfono tiene activada la copia de seguridad de Google, Android también puede guardar ahí la base de notas.

## Compilar

Hace falta JDK 17 o superior y Android SDK 35.

```
git clone https://github.com/Sabalero23/cellcomnotas.git
cd cellcomnotas
./gradlew assembleDebug
```

En Windows: `.\gradlew assembleDebug`. El APK queda en `app/build/outputs/apk/debug/`.

La [guía](docs/GUIA.md) explica cómo firmar y publicar versiones, instalar el servidor de copias y cambiar la gráfica.

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `app/` | La aplicación, en Java y sin librerías externas |
| `servidor/` | Servidor de copias: un solo archivo PHP 8.1+, sin base de datos |
| `docs/` | Guía y novedades de la versión |
| `diseno/` | Kit gráfico original |

## Problemas frecuentes

**Un recordatorio no suena.** Algunas marcas frenan las apps para ahorrar batería. En los ajustes del teléfono, poné la batería de Cellcom Notas en "Sin restricciones" y permití el inicio automático.

**No se puede instalar una actualización.** La versión instalada tiene otra firma. Guardá una copia desde Ajustes antes de desinstalarla.

## Licencia

© 2026 [Cellcom Technology](https://www.cellcomweb.com.ar). Todos los derechos reservados.
