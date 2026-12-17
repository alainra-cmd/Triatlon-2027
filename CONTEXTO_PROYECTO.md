# CONTEXTO DEL PROYECTO — TRIATLÓN 2027

Este documento transfiere a Codex el contexto funcional y las decisiones acumuladas en el proyecto de ChatGPT. Léelo junto con `AGENTS.md` antes de planificar o modificar código.

## 1. Propósito
Aplicación personal instalable (PWA/Android) para descubrir, consultar y organizar pruebas de triatlón y duatlón de 2027, y comparar sus fechas con el calendario laboral Michelin del propietario.

Repositorio: `alainra-cmd/Triatlon-2027`.

## 2. Regla principal de trabajo
**Los cambios se acumulan; NO se debe compilar, publicar, desplegar, empaquetar ni cambiar la versión hasta que el propietario lo pida expresamente.** Una petición de corregir o actualizar algo no equivale a permiso para lanzar una versión.

Antes de cada tarea:
- Comprueba el estado real del repositorio y la versión actual en los archivos.
- Lee `AGENTS.md` y este documento.
- Distingue entre una petición de análisis, una petición de cambio y una autorización explícita de publicación.
- No des por hecho que una propuesta está aprobada.
- Conserva datos, estados de inscripción y preferencias existentes.

## 3. Diseño y experiencia de usuario
- Estética PRO, oscura, deportiva y compacta.
- Fondo negro/azul muy oscuro ligeramente aclarado para diferenciarlo de pestañas y tarjetas; no convertirlo en un tema claro.
- Acentos azul eléctrico/turquesa y naranja.
- Cabecera deportiva con collage de natación, ciclismo y carrera; texto de marca «ALAIN RASTROLLO» y «TRIATLÓN 2027».
- Cabecera fija y estable, sin cambios de tamaño ni parpadeos al desplazarse.
- Prioridad a la experiencia móvil y a una interfaz compacta.
- Navegación principal en la parte superior, por encima de los filtros.
- Mantener coherencia visual con los componentes ya existentes; evitar rediseños generales no solicitados.

## 4. Secciones y comportamiento esperado

### Calendario de pruebas
- Listado de triatlones y duatlones de 2027.
- Filtros compactos para distancia, comunidad autónoma, mes y franquicia (por ejemplo, Ironman y Challenge); controles preferiblemente en una sola fila de iconos cuando el diseño actual lo permita.
- Botón pequeño para limpiar filtros.
- Mostrar el total de pruebas resultantes.
- Mostrar estado de inscripción: abierta, completa u otro estado disponible y verificable.
- Botón «Actualizar estado» junto al título del calendario; la actualización manual debe ejecutar la búsqueda/actualización, no limitarse a abrir una página.
- Imágenes pequeñas de las pruebas o de sus ubicaciones cuando haya recursos adecuados.

### Fuentes de pruebas
- Considerar fuentes como Planeta Triatlón, Kirolprobak, RockTheSport, Federación Española y federaciones autonómicas, además de Ironman y Challenge Europe.
- Incluir federaciones de España y Portugal.
- En «Datos y ajustes», mostrar las fuentes configuradas y permitir añadir URLs.
- Agrupar las fuentes en un desplegable bajo la zona de búsqueda si encaja con la estructura actual.
- No inventar pruebas, fechas, estados ni URLs. Conservar la procedencia de los datos.

### Mi temporada
- Mostrar primero las pruebas en las que el usuario está inscrito.
- Las pruebas con estado «Inscrito» deben distinguirse con un fondo verde suave.
- Las pruebas con estado «Me interesa» deben distinguirse con un fondo naranja suave.
- Mantener estados y datos personales existentes; no reinicializarlos.

### Calendario laboral Michelin
- Permitir importar el calendario laboral del usuario y compararlo con las fechas de las pruebas.
- Interpretar el sistema de turnos Michelin 4x8 y las marcas «X» según los datos/configuración importados; no asumir que una «X» significa siempre lo mismo sin comprobar el parser y el calendario.
- En la vista mensual, los días laborables deben mostrarse en naranja y los días libres en blanco.
- Los días con pruebas deben destacarse en verde; los días libres no deben quedar negros por ausencia de turno.
- La vista mensual debe ser compacta, con navegación entre meses.
- La sección de importación del calendario laboral debe estar debajo del calendario mensual, no encima.
- Se han proporcionado imágenes de calendarios como material de referencia en conversaciones anteriores; no inventar sus datos ni sobrescribir importaciones del usuario.

### Mapa
- Mostrar el mapa primero y la zona de importación/configuración del mapa debajo.
- Representar las pruebas relevantes con ubicaciones verificadas.
- No inventar coordenadas ni ubicaciones. Si una prueba carece de localización fiable, indicarlo y no colocar un pin ficticio.

### Datos, ajustes y fuentes
- Permitir consultar las fuentes activas y añadir URLs nuevas.
- Permitir importar calendario de pruebas desde JSON cuando la funcionalidad existente lo soporte.
- Conservar los datos del usuario al actualizar los feeds.

## 5. Automatización y arquitectura conocida
La aplicación principal está concentrada en `index.html`. El repositorio también contiene:
- `sw.js`: service worker y caché offline.
- `manifest.webmanifest`: metadatos de instalación.
- `race-feed.json`: feed de pruebas.
- `status-feed.json`: estados de pruebas.
- `scripts/update_race_feed.py`: extractor/actualizador del feed.
- `scripts/test_update_race_feed.py`: pruebas unitarias del extractor.
- `.github/workflows/update-race-calendar.yml`: workflow programado/manual para ejecutar pruebas y actualizar el feed.
- `cloudflare/`: utilidades y documentación auxiliares.

No asumas que existe una suite de pruebas frontend. Inspecciona la configuración real antes de elegir comandos o afirmar cobertura.

## 6. Requisitos de calidad
- Evitar regresiones en móvil, instalación PWA, funcionamiento offline, filtros, importaciones y persistencia local.
- Cambios pequeños y localizados; no reescribir todo `index.html` para resolver un defecto puntual.
- Verificar que los feeds remotos no sustituyen los datos personales locales.
- Para cambios de calendario, probar límites de mes/año, días sin turno y días con evento.
- Para cambios en fuentes, revisar duplicados, fechas, zonas horarias, estados y trazabilidad.
- Informar claramente qué se ha probado y qué no se ha podido probar.

## 7. Primera tarea recomendada para Codex
Realizar una auditoría de solo lectura del repositorio:
1. Describir arquitectura, flujo de datos y persistencia.
2. Revisar errores potenciales de JavaScript, accesibilidad y diseño responsive.
3. Revisar el parser del calendario laboral y el tratamiento de días libres.
4. Revisar importación/exportación JSON y protección de datos locales.
5. Revisar fuentes, deduplicación, estados y workflow automático.
6. Ejecutar las pruebas existentes que sean viables.
7. Entregar un informe priorizado (crítico/alto/medio/bajo) con archivos y referencias concretas.

**En esta primera auditoría no modificar archivos, no crear commits, no cambiar versión, no desplegar y no publicar.** Después, esperar instrucciones del propietario.
