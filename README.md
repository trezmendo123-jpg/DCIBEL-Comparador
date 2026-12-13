# DCIBEL – Comparador de Importaciones

Proyecto Android basado en Capacitor. La aplicación compara dos ofertas con tasas de cambio y costes de importación independientes. Los datos se guardan localmente en el dispositivo mediante almacenamiento del navegador integrado en la app.

## Compilación automática
1. Sube el contenido de esta carpeta a la raíz de un repositorio GitHub (incluido `.github/workflows/build-apk.yml`).
2. Abre la pestaña **Actions** del repositorio y permite ejecutar workflows si GitHub lo solicita.
3. Ejecuta **Generar APK DCIBEL** con **Run workflow** o realiza un commit a `main`.
4. Al terminar, abre la ejecución y descarga el artefacto **DCIBEL-APK-debug**. Dentro está `app-debug.apk`.

La APK debug es para pruebas e instalación manual, no una versión publicada en Play Store.
