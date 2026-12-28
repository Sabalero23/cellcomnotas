# Guía de compilación y uso

App Android (5.0 o superior), paquete `com.cellcom.notas`. Java puro, sin librerías externas, publicidad ni Firebase.

## Compilar con Android Studio

1. Poné el proyecto en una ruta corta y sin espacios, por ejemplo `C:\Apps\CellcomNotas`.
2. **Antes de compilar**, copiá en esa carpeta `firma.jks` y `firma.properties`, al lado de `settings.gradle`.
3. Android Studio → **Open** → elegí la carpeta `CellcomNotas`.
4. Esperá a que termine "Gradle Sync". La primera vez descarga varias cosas; si pide instalar **Android SDK 35**, aceptá. Si copiaste la firma después de abrir el proyecto, usá **File → Sync Project with Gradle Files**.
5. **Build → Select Build Variant** → en la columna *Active Build Variant* elegí **release**.
6. **Build → Generate App Bundles or APKs → Generate APKs** (en versiones anteriores: Build Bundle(s) / APK(s) → Build APK(s)).
7. El archivo queda en `app\build\outputs\apk\release\CellcomNotas-1.0.0-release.apk`.

Si el nombre termina en `release-unsigned.apk`, faltan los archivos de firma y no se puede instalar.
Si Android Studio ofrece actualizar el "Android Gradle Plugin", podés ignorarlo.

## Publicar una versión

La app consulta los releases de `Sabalero23/cellcomnotas`. **El repositorio tiene que ser público**: si es privado, no puede ver las versiones.

1. En `app/build.gradle`, cambiá los dos valores del principio: `numero` (uno más) y `nombre` (por ejemplo `1.0.1`). Para la 1.0.0 ya están bien.
2. Compilá la variante **release** y probá el APK en un teléfono.
3. Subí los cambios del código con `git add .`, `git commit -m "Versión 1.0.1"` y `git push`.
4. En GitHub: **Releases → Draft a new release**.
   - **Tag:** `v1.0.1`, la letra v y el mismo número que `nombre`.
   - **Title:** `Cellcom Notas 1.0.1`.
   - **Description:** las novedades. La app las muestra al proponer la actualización.
   - **Archivos:** arrastrá el `CellcomNotas-1.0.1-release.apk`.
   - No marques **Set as a pre-release**: la app ignora esas versiones y los borradores.
5. Tocá **Publish release**.

Los teléfonos se enteran la próxima vez que abran la app, con una consulta por día como máximo. Para verlo en el momento: Ajustes → Buscar actualizaciones.

## La firma: no la pierdas ni la publiques

Git ignora `firma.jks` y `firma.properties`: no los subas a mano desde la web. Guardá una copia fuera de la PC.
Todas las versiones tienen que llevar la misma firma. Si cambia, Android rechaza la actualización y hay que desinstalar, con lo que se pierden las notas.
Quien tenga esos archivos puede firmar un APK que pase por una actualización tuya.

## Copia en línea (opcional)

Es un solo archivo PHP (8.1 o superior), sin base de datos. Las notas llegan ya cifradas.

1. En aaPanel creá un sitio con SSL, por ejemplo `notas.tudominio.com.ar`.
2. Dentro de la carpeta del sitio creá `public` y subí ahí `servidor/respaldo.php`.
3. En la configuración del sitio → **Site directory**, poné `/public` como **Running directory**.
   Así las copias quedan en `notas_respaldos`, fuera de lo que se ve por internet.
4. Por SSH (cambiá el dominio):

```
mkdir -p /www/wwwroot/notas.tudominio.com.ar/notas_respaldos
chown www:www /www/wwwroot/notas.tudominio.com.ar/notas_respaldos
chmod 700 /www/wwwroot/notas.tudominio.com.ar/notas_respaldos
```

5. Abrí `https://notas.tudominio.com.ar/respaldo.php` en el navegador: tiene que decir **Sin permiso**. Eso indica que anda.
6. En la app: Ajustes → Copia en línea → Conectar.

El servidor guarda las últimas 7 copias de cada usuario y acepta hasta 200 usuarios; se cambia al principio del archivo.
Si se olvida la clave de respaldo, esas copias no se pueden abrir.

## Identidad visual

Todo sale del kit de marca, guardado en `diseno/` (no entra en el APK).
- `drawable-xxhdpi/pk_*.png`: íconos de funciones. Para cambiar uno, reemplazá el archivo con el mismo nombre (120 x 120, fondo transparente).
- `values/colores.xml`: colores de la marca y de las notas; `values-night/colores.xml`, los del modo oscuro.
- `drawable-*/ic_frente.png` y `drawable/icono_fondo.xml`: ícono de la app. `mipmap-*`: el mismo ícono para Android 7 o anterior.
- `drawable-v23/inicio.xml`: pantalla de inicio. En Android 12 o superior la arma el sistema con el ícono y `img_marca.png`.

## Cómo se usa lo que no está a la vista

- **Menú lateral** (tres rayitas): calendario, colores, archivo, papelera, ajustes y copias.
- **Mantener presionada una nota**: color, recordatorio, fijar, widget, bloquear, compartir, archivar, eliminar.
- **Mantener presionado un color** en la fila de arriba: ponerle nombre al grupo ("Trabajo", "Compras").
- **Vincular notas**: editando, menú ⋮ → Vincular otra nota. También se puede escribir `[[Título de la nota]]`.
- **Direcciones**: escribí `Dirección: San Martín 1234, Reconquista` y se abre en el mapa.
- **Buscar en la web**: seleccioná una palabra dentro de la nota y elegí "Buscar en la web".
- **Listas**: Enter crea otro elemento; pegar varios renglones crea uno por renglón; se ordenan arrastrando las dos rayitas.

## Para tener en cuenta

- Al bloquear una nota se cifra el contenido, pero **el título sigue visible**.
- La copia en archivo contiene en texto legible las notas que no están bloqueadas.
- Si el teléfono tiene activada la copia de seguridad de Google, Android también guarda la base de notas ahí.
- En Xiaomi, Samsung, Motorola y otros: si un recordatorio no suena, poné la app en batería "Sin restricciones" y permití el inicio automático.
