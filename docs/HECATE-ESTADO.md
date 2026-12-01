# Estado del repositorio (Hecate / DisplayConnect)

Qué es cada cosa, para no perderse.

## Ramas
- `master`: base del proyecto. Contiene los workflows de compilación.
- `hecate-new-v3-app34-20261126`, `hecate-ota-generico-app38-20261130`, `hecate-aid-app39-20261201`: cadena actual de la app Android (builds por overlay, workflow `6-app34-workflow.yml`). No borrar.
- `hecate-firmware-fuentes`: fuentes cambiadas de cada firmware de Hecate, una carpeta por versión en `fuentes-firmware/<versión>/` (archivo `.tgz.b64.txt`; se decodifica con `base64 -d`). Copia de seguridad además de la de Drive.
- `test/0.24-contract`: rama de pruebas 0.24; sus commits también están en los tags 0.24.0-shadow-r1/r2/r3.

## Tags de archivo
`archive/<rama>`: ramas de pruebas de noviembre y ramas de fuentes de firmware ya eliminadas. Los commits siguen recuperables: `git checkout -b <rama> archive/<rama>`.

## Releases
- `hecate-firmware-use`: canal OTA del firmware de Hecate (manifiesto `firmware-hecate-175g.json` y todos los firmwares firmados). No tocar sin necesidad: el manifiesto lo lee la app.
- Resto (0.23, 0.23.1, 0.23.2, 0.24.0-shadow-*, v20 a v22, hecate-0.28.23/24): builds y pruebas anteriores.

## Workflows
- `6-app34-workflow.yml`: genera el paquete de la app por overlay.
- `build-displayconnect-apk.yml`: compila el APK con firma verificada.
- `limpieza-repo.yml`: usado una vez para la limpieza del 1/12; se puede borrar.
