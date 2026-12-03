# Digital Arcade · Mando Android

Canal público de distribución de APK de prueba. Este repositorio contiene solo documentación y metadatos de distribución; no contiene las fuentes del sitio ni del servidor.

## Descargar

Abrí [la última release](https://github.com/ArvoSalmi/digital-arcade-apk/releases/latest) y descargá el APK. Android 8/API26 o posterior. Instalalo como actualización sobre la versión anterior con la misma firma; no hace falta desinstalar ni borrar datos. El instalador de Android y el usuario confirman la instalación.

Desde la app0.3.0, Opciones → Actualizar app consulta este canal por HTTPS. Una nueva versión se descarga temporalmente para comprobar SHA256, packageId, versionCode y certificado contra la app instalada, y luego permite abrir la descarga oficial en el navegador. Android sigue a cargo de instalar; no hay instalación silenciosa. Para pasar de0.2.0 a0.3.0, descargar manualmente esta primera versión con actualizador.

`latest.json` en la release publica versión, integridad y huella pública de firma. La clave privada no se publica. Un APK es un binario analizable; la ausencia de fuentes en este repositorio no implica secreto absoluto del código cliente. No incluye credenciales ni servidor.

La app necesita conectarse a una instalación de Digital Arcade accesible mediante HTTPS confiable. Este repositorio no aloja el servidor de juegos. La versión es de prueba: su instalación y hardware se verifican en el dispositivo del propietario.
