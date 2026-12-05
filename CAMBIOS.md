# Cambios de miamiOS

## 2.0.1 — 5 de diciembre de 2026
- Incluye todo lo de 2.0, que no alcanzó a publicarse.
- Ajustes sin repetidos: "Batería real" pasa a Carga › Estado de la batería; fuera "Uso de red por app", el selector de color duplicado y el índice del Panel (ahora "Antenas y satélite").
- Carga rápida: vuelve a cargar a 9 V; con pantalla encendida ya no baja a 300 mA por un sensor de placa caliente, y se protege con la temperatura real de la batería.
- WiFi: menos saltos entre router y repetidor (puntuación de roaming activada).
- Satélites 2.2 y Datos por satélite pasan a ser parte del sistema; desaparece el aviso de integridad.

## 2.0 — 26 de noviembre de 2026
- Incluye todo lo de 1.8.5 (Diagnóstico, Señal con medidor de subida, Cámara 1.1, SOS satelital), que no alcanzó a publicarse.
- Señal rehecha al estilo nativo de Ajustes (Redes e Internet).
- Solo Starlink: nuevo modo "4G normal (datos completos)", activado de fábrica; la red Entel SpaceX se usa como 4G común, sin marcarla satelital. Se puede volver al modo satelital en Afinar.
- Si la red rechaza la conexión (por ejemplo "hay cobertura de Entel"), Panel lo muestra, limpia la red bloqueada y reintenta con esperas de 2, 5 y 15 minutos. Nueva fila "Último rechazo".
- Datos por satélite: elige qué apps usan la red satelital, con cupo de datos, y sigue funcionando en segundo plano con el ahorro de batería activo.

## 1.8.5 — 25 de noviembre de 2026
- Diagnóstico reemplaza a Fallos: revisa el teléfono por dentro, guarda los reportes solo en el teléfono y avisa únicamente cuando algo falla, con botón Reportar. La app Fallos se retira.
- Gestos: dos giros de muñeca guardan lo que está pasando y abren Diagnóstico. El chop chop sigue prendiendo la linterna.
- Señal (Ajustes > Redes e Internet): medidor de potencia de subida y, a mano, fijar el 4G en un canal con señal y probar internet 30 s. Viene apagado y vuelve solo a automático al reiniciar o si en 30 s no hay servicio. El 5G no se toca.
- Cámara miamiOS 1.1: foto y video con pausa.
- Satélite: SOS y mensajes por satélite nativos de Android para SIM Entel (Panel › Conexión satelital › Activar SOS), abre Conectividad satelital de Ajustes. El enganche real a Entel SpaceX solo se confirma en terreno.
- Todas las apps propias se rearmaron con la versión 1.8.5.
- Queda para después: el parche de kernel pendiente y el teclado miamiOS.

## 1.8.4 — 17 de noviembre de 2026
- Nueva pantalla Panel > Ajustes de conexión > Conexión satelital: muestra en vivo la red (operador, 4G o 5G, banda y canal, señal, itinerancia), busca las redes cercanas y deja conectarse a una a mano o fijar banda y canal para probar "Entel SpaceX".
- Toda prueba vuelve sola a la red automática a la hora elegida, al reiniciar, o con "Volver a red automática ahora".
- Se puede marcar una red como satelital para que el teléfono la trate como tal. No deja marcar la red de tu SIM ni las redes de tierra de Chile; "Quitar marcas" deja todo como venía.
- La app Satélites tiene un botón que abre esta pantalla.
- No cambia el IMEI ni se hace pasar por otro modelo: si Entel deja entrar a este teléfono lo decide Entel.

## 1.8.3 — 16 de noviembre de 2026
- Nueva sección Ajustes > Internet y redes > Satélites: dice si hay un satélite de mensajes de Entel (Starlink directo al celular) a la vista, cuándo pasa el próximo, la cobertura de las próximas horas y una mira para apuntar el teléfono.
- También muestra otros tipos: estaciones espaciales, meteorológicos, de radioaficionados, los más brillantes, Iridium y geoestacionarios.
- No da internet, llamadas ni mensajes por satélite: eso depende de Entel. Funciona sin señal con los datos orbitales que trae; con internet los renueva solo mientras la pantalla está abierta.

## 1.8.2 — 15 de noviembre de 2026
- Diseño propio de miamiOS: nueva pantalla Ajustes > Pantalla > Estilo miamiOS (acento, forma de tarjetas, letra, densidad) y las apps propias (Energía, Gestos, Canciones, Seguridad, Fallos, Panel, Puente Mac) con el estilo de la pantalla Carga. Todo se puede volver a fábrica.
- Kernel: el medidor de batería reintenta al arrancar, para que no quede una "batería falsa" si el chip tarda en contestar.
- Carga: medidor de watts en vivo siempre en pantalla. La carga rápida llega al tope de fábrica del equipo (unos 52 W en la batería); los 65 W son la etiqueta del cargador.

## 1.8.1 — 15 de noviembre de 2026
- Más liviana: los módulos de integridad ya no se instalan solos (se metían en cada app). Si la 1.8 los puso, se quitan.
- Aspecto Pixel en negro AMOLED en todo el sistema: Ajustes con tarjetas redondas e íconos a color, fuente Google Sans Flex, Inicio con buscador abajo. En lo visible dice miamiOS.
- Ultra ahorro real: pausa todas las apps menos las que eliges y las devuelve al salir.
- Pantalla siempre activa prendida por defecto (se apaga en Ajustes > Pantalla > Pantalla de bloqueo).
- Nuevo regulador de carga en Ajustes > Batería > Carga: velocidad lenta, normal o rápida, límite 80 / 90 / 100 % y watts en vivo.
- Kernel propio recompilado (5.4.302-miamiOS) con el control de velocidad de carga.

## 1.8 — 15 de noviembre de 2026
- Diseño Pixel oscuro en las apps propias (Panel, Energía, Fallos, Seguridad, Gestos y Canciones) y modo oscuro del sistema por defecto.
- Gestos y Canciones ahora vienen incluidas en la ROM.
- Base para Play Integrity: módulos de integridad instalados en el primer arranque, con una guarda que los apaga si el arranque falla 3 veces. No incluye keybox.
- Pantalla siempre a 120 Hz.

## 1.7.4 — 14 de noviembre de 2026
- Primer pase de la interfaz nueva en Ajustes: tema negro y gris sobrio en Configuración. Antenas,
  Ultra ahorro, Fallos, Seguridad y el Panel ahora viven dentro de su pantalla nativa de Ajustes
  (red, batería, seguridad), en vez de quedar sueltos como opciones aparte.

## 1.7.3 — 14 de noviembre de 2026
- Encontrar mi dispositivo: Google Play Services, Encontrar mi dispositivo y los servicios de Google quedan
  fuera del reposo profundo (Doze) y del ahorro de datos, fijo desde el sistema. Así los localizadores
  deberían actualizarse en el teléfono sin tener que abrir la web.

## 1.7.2 — 14 de noviembre de 2026
- Ultra ahorro: ahora existe de verdad. App "Ultra ahorro" con su ícono y pantalla, y mosaico en
  Ajustes rápidos. Al activarlo: apaga Wi-Fi y sincronización, baja el tiempo de pantalla a 15 s,
  quita animaciones y enciende el ahorro de batería de Android. Al apagarlo (o si apagas el ahorro
  de Android) devuelve todo como estaba. La pantalla sigue siempre a 120 Hz.

## 1.7.1 — 13 de noviembre de 2026
- Vuelta a la 1.7: la 1.8 no funcionó bien y se retiró. Esta versión es la 1.7 tal cual, con fecha
  nueva para que el teléfono la acepte. La pantalla queda siempre en 120 Hz, también en ahorro de energía.

## 1.7 — 8 de noviembre de 2026
- Pánico: 5 toques al botón de encendido ya **no llaman a emergencias**. Bloquean el teléfono,
  apagan la huella (pide PIN) y cortan datos, Wi-Fi y Bluetooth. Se restaura desde Panel.
- Panel miamiOS (nueva app): antenas con mapa, batería real, red por app, conexiones en vivo y pánico.
  La primera vez pide permiso de Bluetooth y de notificaciones. Las conexiones en vivo piden root en KernelSU.
- Seguridad miamiOS (nueva app): muro que bloquea conexiones entrantes por Wi-Fi, vigía que avisa
  cambios del sistema, sin ssh.
- Termux de sistema: tras actualizar se instalan solos Termux, Termux:API, Termux:Boot y KernelSU-Next.
  Si ya los tienes, no se tocan. Al abrir Termux se bajan solos claude y agy con suma verificada.
  Nadie tiene root hasta que lo des en KernelSU-Next.
- Nodo Meshtastic virtual, solo MQTT, conectado a Mesh Chile (mqtt.meshchile.cl, msh/CL).
  Vive solo mientras Termux está abierto. No trae usuario ni clave del broker: se configuran en el teléfono.
- Fallos miamiOS sube todos los reportes por internet y avisa cuando la pantalla táctil se traba.

## 1.6 — 7 de noviembre de 2026
- Arreglo para los cortes de música y video, y para el Bluetooth que saltaba al parlante: "Hey Google"
  agotaba las sesiones de detección de voz y el sistema reiniciaba el audio una y otra vez.
- Fallos miamiOS ahora funciona: antes se caía al arrancar y no podía leer los fallos del sistema.
- Fallos también anota cuando el teléfono va lento: cuadros que no alcanzan los 120 Hz por app,
  memoria, CPU y calor. Mide una vez por hora, sin servicio residente, y deja el detalle en el teléfono.

## 1.5 — 4 de noviembre de 2026
- Reporte automático de fallos: nueva app "Fallos miamiOS". Junta las caídas, bloqueos y
  reinicios inesperados que el sistema ya guarda, les quita correos, IP, redes y nombres de apps
  de terceros, y los manda a un repo privado de GitHub. Sin servicio residente. Necesita que
  pegues una vez un token de GitHub en la app; sin él los reportes esperan en el teléfono.

## 1.4 — 4 de noviembre de 2026
- Brillo automático que aprende: con el brillo automático encendido, cada vez que mueves la barra
  queda guardado "con esta luz quiero este brillo" y la curva se recalibra (también para luces
  parecidas). Lo reciente pesa más; lo de hace meses se va olvidando. Nunca usa el modo luz solar.
  Se guarda y no se borra al apagar la pantalla ni al reiniciar.
- Más fluido y menos batería en pantalla: vuelve la caché de composición y el reposo del
  controlador de pantalla cuando nada se mueve (Motorola los traía apagados).
- Memoria: el sistema ya no manda tan rápido las apps y juegos a la memoria comprimida
  (swappiness 60 en vez de 100): menos tirones al volver a una app.
- Actualizador: ya dice miamiOS y la versión real (1.4) en vez de LineageOS 24.0; logo y textos propios.
- Seguridad: revisión completa del sistema; sin parches nuevos disponibles para miami este mes
  (el último de LineageOS para miami sigue en el boletín de octubre).

## 1.3 — 3 de noviembre de 2026
- Pantalla de bloqueo limpia: la hora queda siempre gigante, sin notificaciones encima.
  Deslizando hacia abajo aparecen completas, sin pedir clave (desbloquear sigue pidiendo PIN o huella).
- Reloj del bloqueo más grande (190 dp).
- Animación de arranque a 120 cuadros por segundo.
- Huella: arreglado el registro de huellas (permiso de la calibración del sensor).
- El canal de actualizaciones ya no vuelve a ofrecer la misma versión tras instalarla.

Ajustes que no viajan en la actualización (se cambian en Ajustes):
- Tono grafito frío: Fondo de pantalla y estilo → Colores.
- Hora sin segundos en la barra: en los ajustes de la barra de estado (reloj).
