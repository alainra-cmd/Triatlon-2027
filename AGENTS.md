# AGENTS.md — TRIATLÓN 2027

## Objetivo del proyecto
PWA personal de calendario de triatlón/duatlón 2027. La aplicación principal está implementada en `index.html`; los datos públicos se sirven desde JSON y el calendario se actualiza mediante GitHub Actions.

## Reglas obligatorias
- No cambies el número de versión visible de la app ni la versión/nombre de caché del service worker salvo petición expresa del propietario.
- No publiques, despliegues, compiles ZIP ni generes una nueva versión salvo petición expresa.
- No borres, regeneres ni sobrescribas datos de usuario. En particular, conserva `race-feed.json`, `status-feed.json` y los datos locales de la PWA salvo que la tarea lo requiera expresamente.
- No hagas cambios funcionales no solicitados. Antes de modificar, inspecciona el flujo relacionado y los archivos dependientes.
- Para cambios de interfaz, conserva el tema oscuro PRO, la navegación y la compatibilidad móvil existentes.
- Mantén los cambios pequeños y acotados. Evita reescrituras completas de `index.html`.
- No añadas dependencias sin justificar su necesidad.
- Nunca incluyas tokens, claves, contraseñas ni secretos en el repositorio, logs o commits.
- No hagas push directo a `main` como parte de una tarea de Codex. Presenta los cambios en una rama y solicita revisión mediante Pull Request.

## Estructura conocida
- `index.html`: interfaz, estilos y lógica principal de la PWA.
- `sw.js`: service worker y caché offline. Si cambia un recurso cacheado, analiza si hace falta invalidar caché; no cambies su identificador de versión sin autorización.
- `manifest.webmanifest`: metadatos de instalación.
- `race-feed.json`: feed de pruebas descubierto por el proceso automático.
- `status-feed.json`: estados de pruebas.
- `scripts/update_race_feed.py`: extracción de calendarios y construcción de `race-feed.json`.
- `scripts/test_update_race_feed.py`: pruebas unitarias del extractor.
- `.github/workflows/update-race-calendar.yml`: ejecución programada y manual del extractor y sus pruebas.
- `cloudflare/`: documentación y lógica auxiliar del control de actualización.

## Comprobaciones antes de proponer cambios
1. Lee los archivos afectados y sus dependencias.
2. Comprueba el estado de Git y trabaja en una rama aislada.
3. Ejecuta las pruebas existentes:
   ```bash
   python -m py_compile scripts/update_race_feed.py scripts/test_update_race_feed.py
   python -m unittest discover -s scripts -p 'test_*.py' -v
   ```
4. Para cambios en JavaScript, valida la sintaxis con Node.js si está disponible. Como la app es actualmente un HTML monolítico y no hay `package.json` ni suite frontend declarada, no afirmes que existen pruebas frontend automatizadas si no se han añadido y ejecutado.
5. Inspecciona el diff final para detectar cambios colaterales, datos modificados accidentalmente o cambios de versión.
6. Resume archivos cambiados, pruebas ejecutadas y resultados. Si una prueba no puede ejecutarse, indícalo claramente.

## Criterio de entrega
Entrega cambios revisables en una rama/PR. No integres ni publiques hasta que el propietario lo apruebe.
