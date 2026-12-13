# Historial de versiones / Changelog

Cada versión tiene su instalador en [Releases](https://github.com/cesarmugica/EC-Cam/releases). La fecha y hora de cada compilación aparecen dentro de la app, debajo del nombre EC-Cam.

## 2.4.4 — La ventana vuelve a abrirse después de actualizar / The window reopens after updating
- Después de actualizar, EC-Cam siempre vuelve a quedar con su ventana abierta. Antes, si la ventana vieja alcanzaba a avisar que seguía abierta y justo después se cerraba, ya no se abría ninguna (la app quedaba corriendo, pero sin ventana).
- *EN:* After updating, EC-Cam always ends up with its window open again. Before, if the old window managed to report it was still open and closed right after, none opened (the app kept running, but without a window).

## 2.4.3 — Abrir y actualizar sin tropiezos / Opening and updating without hiccups
- Ya no pueden quedar dos copias de EC-Cam abiertas al mismo tiempo en Windows: si ya hay una, al abrirla de nuevo solo se muestra su ventana. Antes la segunda abría el mismo puerto y las dos se repartían la ventana.
- *EN:* Two copies of EC-Cam can no longer stay open at the same time on Windows: if one is already running, opening it again just shows its window. Before, the second one opened the same port and both shared the window.
- Al actualizar, el instalador espera a que EC-Cam termine de cerrarse antes de copiar los archivos nuevos. Si estaba usando la tarjeta de video tardaba unos segundos, la actualización no se completaba y no se volvía a abrir sola.
- *EN:* When updating, the installer waits for EC-Cam to finish closing before copying the new files. If it was using the graphics card it took a few seconds, the update didn't complete and it didn't reopen by itself.
- El registro ya no se llena de avisos cuando la ventana corta una petición (por ejemplo, al cerrarla o recargarla).
- *EN:* The log no longer fills up with warnings when the window cuts a request (for example, when you close or reload it).

## 2.4.2 — Al actualizar ya no se queda la ventana vieja / Old window no longer stays after updating
- Al darle **⬆ Actualizar**, la versión vieja se cierra sola en cuanto arranca el instalador y su ventana también se cierra. Si Edge no deja cerrarla, se recarga sola con la versión nueva y no se abre una segunda ventana.
- *EN:* When you click **⬆ Update**, the old version closes as soon as the installer starts, and so does its window. If Edge doesn't allow closing it, it reloads with the new version and no second window opens.

## 2.4.1 — «Buscar actualización» a la vista / "Check for updates" in sight
- El botón **⬆ Buscar actualización** ahora está arriba, junto al idioma (antes era un enlace chiquito en el pie de página), igual que en EC-Tok y EC-Tube. Abajo se ve la versión instalada.
- *EN:* The **⬆ Check for updates** button is now at the top, next to the language (it used to be a small link at the bottom), like in EC-Tok and EC-Tube. The installed version is shown at the bottom.

## 2.4.0 — Botón «Actualizar» / "Update" button
- EC-Cam busca versión nueva al iniciar y cada 6 horas. Si hay, muestra **⬆ Actualizar** arriba: la baja de los Releases de este repo, revisa que no venga dañada (SHA-256), se instala en silencio (en tu idioma) y el servicio vuelve a arrancar solo. Sin pasar por Edge, así que ya no sale el aviso de «no se descarga comúnmente». Las versiones marcadas ⚠️ (como la 2.3.0) se ignoran.
- «Buscar actualización» abajo, junto a la versión.
- *EN:* EC-Cam checks for new versions at start and every 6 hours and shows **⬆ Update**: it downloads from this repo's Releases, verifies SHA-256, installs silently and restarts. "Check for updates" link at the bottom.

## 2.3.0 — ⚠️ No superó la prueba (se quitó el instalador)
- **Resultado de la prueba:** en Windows 11 con el **Control inteligente de aplicaciones** encendido, el propio instalador quedó bloqueado («Unable to execute file in the temporary directory… Error 4551: An Application Control policy has blocked this file»). El instalador de Inno Setup tampoco está firmado, así que el cambio no resolvió el problema. Se quitó el instalador de esta versión; usa la 2.2.1 y, en Windows 11, desactiva el Control inteligente.
- **Lo que se intentó** (el código se revirtió a la 2.2.1):
  - Dejar de compilar EC-Cam a un `.exe` propio sin firma y correrlo con el **Python oficial de python.org, firmado por la Python Software Foundation**, instalado junto con EC-Cam.
  - «Detener servicio EC-Cam» pidiéndole al servicio que se cierre, en vez de cerrar el proceso por nombre.

## 2.2.1
- El en vivo deja un colchón de ~1 segundo: las pausas cortas de internet ya casi no detienen la imagen (a cambio de ir ~1 s detrás del en vivo).

## 2.2.0 — Video más fluido
- **Nuevo reproductor del en vivo (Media Source Extensions):** EC-Cam le pasa el video a la ventana fragmento por fragmento, se mantiene pegado al en vivo y borra lo ya visto. Evita que la imagen se congele cada 20–60 segundos (pasaba sobre todo en la C500 con la ventana de Edge).
- Si el navegador no puede usar ese reproductor, EC-Cam vuelve solo al anterior.

## 2.1.3
- La reconexión automática de un video congelado ahora espera 5 segundos (antes 8 y 9).

## 2.1.2
- Si la imagen se queda congelada aunque el video siga «corriendo», EC-Cam ahora lo detecta (cuenta los cuadros que de verdad se pintan) y se reconecta solo en unos 8 segundos, sin tener que volver a elegir la cámara.

## 2.1.1
- Las cámaras **sin memoria SD** ahora salen como «— Sin memoria SD» en la prueba y en Grabaciones, en vez de marcarse como falla.

## 2.1.0 — Probar mis cámaras
- **🧪 Probar mis cámaras:** prueba en un clic el video en vivo, la lista de grabaciones de la SD y la reproducción de cada cámara, y muestra una tabla con ✅/❌ y el motivo de cada falla. No mueve las cámaras.
- **📤 Enviar reporte:** abre en GitHub el reporte de compatibilidad ya llenado, uno por cada modelo y firmware. Solo lleva modelo, firmware, versión de EC-Cam y resultados; nunca el nombre de tus cámaras ni datos de tu cuenta Tapo.
- La lista de cámaras ahora incluye firmware y versión de hardware.

## 2.0.1 — Idiomas y orden
- **Español / English:** selector de idioma en la app (🌐), que se recuerda. El instalador también es bilingüe, y el idioma que elijas al instalar es el idioma inicial de la app.
- Repositorio ordenado por carpetas: `src/`, `docs/`, `tools/`, `windows/`.
- Este historial y el reporte para el autor de Topo (`docs/HALLAZGOS-TOPO.md`).

## 1.2.x — Escritorio
- **1.2.2:** EC-Cam abre en **su propia ventana** (Edge o Chrome en modo aplicación, sin barra de direcciones).
- **1.2.1:** la app instalada desde el navegador se llama **EC-Cam Web**, para distinguirla del acceso **EC-Cam** del instalador.
- **1.2.0:** ícono de cámara de vigilancia en el mosaico; el acceso del escritorio se llama solo **EC-Cam**.

## 1.1.x — Grabaciones de la SD y arranque
- **1.1.10:** corrige la 1.1.9. La compilación ahora verifica que los módulos propios queden dentro del ejecutable.
- **1.1.9 ⚠️ defectuosa:** no arranca («No module named 'tapo_cloud_app'»). No la uses.
- **1.1.8:** las grabaciones **se ven mientras se descargan**; al cerrar Grabaciones o cambiar de clip se cancela la descarga y vuelve el en vivo.
- **1.1.7:** mensaje claro cuando el firmware no permite reproducir (C200 1.3.17 build 58281 → `-52402`).
- **1.1.6:** diagnóstico de reproducción (`/api/app/playtest`).
- **1.1.5:** se apaga el en vivo antes de reproducir una grabación (la cámara no puede hacer las dos cosas; `-52207 passthrough fail`).
- **1.1.4:** reproducción con confirmaciones de lo recibido; reintento con un solo canal.
- **1.1.3:** botón **▶ Iniciar EC-Cam** cuando el servicio está detenido (enlace `eccam://`); el instalador arranca el servicio al terminar.
- **1.1.2:** la búsqueda de grabaciones se hace por páginas de 50 (con días de muchos clips, la nube devolvía una respuesta vacía).
- **1.1.1:** diagnóstico de búsqueda de grabaciones (`/api/app/sdtest`).
- **1.1.0:** app local para cada PC, sin login propio: solo responde dentro de la PC, con protección contra DNS rebinding y CSRF.

## 1.0.x — Video en vivo estable
- **1.0.7:** versión y fecha de publicación visibles en la app.
- **1.0.6:** **protocolo de vista previa de la app oficial**: petición de video, confirmaciones y latido. Con esto funcionan los firmwares nuevos (C200 1.3.17 build 58281), que no mandaban video.
- **1.0.5:** visor de **una cámara a la vez**, con carrusel y mosaico sin video.
- **1.0.4:** mensajes claros por cámara («sin conexión», «no está enviando video») y reintentos espaciados.
- **1.0.3:** diagnóstico de conexión por cámara (`/api/app/relaytest`).
- **1.0.2:** diagnóstico de cámaras (`/api/app/diag`) y errores del relay en el registro.
- **1.0.1:** **video ligero y estable**: un visor nuevo ya no corta el video a los demás, se reparten fragmentos MP4 completos, el mosaico va en SD y solo se transmiten las cámaras visibles.
- **1.0.0:** primera versión, basada en el motor de [Topo 0.1.7](https://github.com/filirnd/topo): interfaz en español, app instalable e instalador de Windows.
