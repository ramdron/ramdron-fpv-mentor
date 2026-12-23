# Letreros del OSD de Betaflight

Busca por el texto que sale en las gafas. Algunos cambian de nombre según la versión.

## En pleno vuelo

Avisos que salen mientras vuelas. Los que parpadean son los urgentes.

- **LOW BATTERY**: En ese momento, cada celda bajó al voltaje de aviso (3.5 V en vuelo, de fábrica). **Qué hacer:** Ve regresando. Si se quita al soltar el gas, te queda tantito.
- **LAND NOW**: En ese momento, la batería llegó al mínimo (3.3 V por celda en vuelo, de fábrica). **Qué hacer:** Aterriza ya. Seguir volando daña la LiPo y el dron se puede caer.
- **FAIL SAFE** (también: !FS!, FAILSAFE): El dron dejó de recibir tu control y entró en failsafe. **Qué hacer:** Si recuperas la señal, retomas el control. Revisa tu enlace y tu antena al aterrizar.
- **RSSI LOW**: La fuerza de la señal del control bajó del límite de aviso. **Qué hacer:** Regresa hacia ti o sube un poco. No te metas detrás de obstáculos.
- **LINK QUALITY** (también: LQ): La calidad del enlace con tu control (LQ) bajó del límite de aviso. **Qué hacer:** Acércate. Si pasa siempre cerca, revisa la antena del receptor.
- **RSSI DBM**: La señal del control, medida en dBm, bajó del límite de aviso. **Qué hacer:** Lo mismo que RSSI LOW: acércate y evita obstáculos.
- **RSNR LOW**: La relación señal-ruido del enlace bajó del límite (receptores ELRS y Crossfire). **Qué hacer:** Hay ruido o estás lejos. Acércate.
- **OVER CAP**: Ya gastaste los mAh que configuraste como límite de la batería. **Qué hacer:** Aterriza. Ajusta el límite según la capacidad real de tu LiPo.
- **ESC** (también: ESC 1R, ESC 2T, ESC 3C): Un ESC reporta un problema. El número es el motor y la letra el motivo: R = pocas RPM, T = temperatura alta, C = corriente alta. **Qué hacer:** Aterriza y revisa ese motor: hélice, tornillos, basura o un motor dañado.
- **CORE** (también: CORE TEMP): La controladora (FC) está muy caliente. **Qué hacer:** Aterriza y deja que se enfríe. Revisa que le llegue aire.
- **CPU OVERLOAD**: El procesador de la controladora va al límite. **Qué hacer:** Baja la frecuencia del PID loop o apaga funciones que no uses.
- **HEADFREE**: Tienes activo el modo Headfree. **Qué hacer:** Si no lo querías, quítalo del switch en la pestaña Modos.
- **`* * * *`** (también: VISUAL BEEPER): Es el buzzer visual: el dron está pitando (batería, beacon o un aviso). **Qué hacer:** Fíjate en los otros letreros para saber por qué pita.

## GPS Rescue y Position Hold

Solo salen si tu dron trae GPS.

- **RESCUE N/A**: Armaste, pero GPS Rescue no está disponible todavía (pocos satélites o no hay casa guardada). **Qué hacer:** Espera a cielo abierto a que el GPS fije satélites antes de despegar.
- **RESCUE OFF**: En versiones anteriores de Betaflight: GPS Rescue no está activo como respaldo si pierdes la señal. **Qué hacer:** Si quieres que el dron regrese solo, configúralo en el failsafe.
- **RESCUE FAIL**: GPS Rescue está activo pero no está funcionando bien (perdió el GPS o algo falla). **Qué hacer:** Toma el control en cuanto puedas.
- **HEADING N/A**: GPS Rescue todavía no sabe hacia dónde apunta el dron. **Qué hacer:** Vuela derecho unos segundos para que lo calcule.
- **POSHOLD FAIL**: Position Hold no pudo sostener la posición. **Qué hacer:** Toma el control y revisa el GPS y el viento.

## Antes de despegar

Avisos con el dron en el suelo.

- **BATT < FULL**: Conectaste una batería que no está llena. **Qué hacer:** Cámbiala por una cargada, o vuela menos tiempo.
- **CRASH FLIP** (también: >CRASH FLIP<, CRASHFLIP SW, TURTLE): Tienes activo el modo tortuga. «CRASHFLIP SW» sale si el switch está activo con el dron desarmado. **Qué hacer:** Arma y mueve el stick para voltear el dron. Después baja el switch.
- **BEACON ON** (también: ARM IN): El DShot Beacon está pitando. «ARM IN» es la cuenta para poder armar después del beacon. **Qué hacer:** Espera a que termine la cuenta para armar.
- **DISARMED**: El dron está desarmado: los motores no van a girar. **Qué hacer:** Normal en el suelo. Arma con tu switch cuando estés listo.
- **STATS** (también: --- STATS ---, MIN BATTERY): Es el resumen de tu vuelo al desarmar: tiempo, voltaje mínimo, distancia y más. **Qué hacer:** Fíjate en MIN BATTERY para saber cuánto exprimiste la LiPo.

## Por qué no arma

Cuando el dron no arma, Betaflight escribe el motivo. Algunos cambian de nombre según la versión.

- **MSP**: El dron está conectado al Configurator. **Qué hacer:** Pulsa Desconectar en el Configurator y prueba con batería.
- **THROTTLE**: El acelerador no está hasta abajo. **Qué hacer:** Baja el stick del gas por completo.
- **RXLOSS**: No llega señal del control. **Qué hacer:** Enciende el control y revisa el enlace.
- **FAILSAFE**: El dron sigue en failsafe. **Qué hacer:** Recupera la señal y baja el switch de armado.
- **ARM_SWITCH** (también: ARMSWITCH, ARMSW): El switch de armado ya estaba activo al encender. **Qué hacer:** Baja el switch y vuelve a subirlo.
- **ANGLE**: El dron está muy inclinado. **Qué hacer:** Ponlo en una superficie plana.
- **CALIB**: El giroscopio se está calibrando. **Qué hacer:** Deja el dron quieto unos segundos después de conectar la batería.
- **NOPREARM**: Tienes un switch de pre-armado configurado. **Qué hacer:** Activa primero el switch de pre-armado.
- **GPS**: Faltan satélites y GPS Rescue está activo. **Qué hacer:** Espera a que el GPS fije satélites a cielo abierto.
- **DSHOT_TELEM** (también: RPMFILTER): El DShot bidireccional no responde (lo usa el filtro RPM). **Qué hacer:** Revisa que tus ESC lo soporten y que su firmware esté actualizado.
- **NO_ACC_CAL** (también: ACC_CALIB): El acelerómetro no está calibrado y lo necesita un modo que tienes activo. **Qué hacer:** Calíbralo en la pestaña Configuración con el dron plano.
- **CRASH**: El dron detectó un choque (crash recovery). **Qué hacer:** Desarma y vuelve a armar.
- **RUNAWAY**: Se activó la protección contra despegue descontrolado. **Qué hacer:** Desarma. Revisa la dirección de los motores y de las hélices antes de volver a armar.
- **NOGYRO**: La controladora no encuentra el giroscopio. **Qué hacer:** Reinicia. Si sigue, revisa el firmware o la controladora puede estar dañada.
- **BOOTGRACE**: El dron acaba de encender y espera unos segundos antes de dejarte armar. **Qué hacer:** Espera un momento.
- **LOAD**: El procesador está saturado. **Qué hacer:** Baja la frecuencia del PID loop o apaga funciones que no uses.
- **CLI**: Tienes abierta la línea de comandos (CLI). **Qué hacer:** Cierra la pestaña CLI o desconecta.
- **CMS**: Tienes abierto el menú en las gafas (CMS). **Qué hacer:** Sal del menú.
- **PARALYZE**: Está activo el modo Paralyze (sirve para cambiar ajustes sin que el dron arme). **Qué hacer:** Reinicia el dron.
- **BOXFAILSAFE**: Tienes activo el switch de failsafe. **Qué hacer:** Baja ese switch.
- **RESCUE_SW**: El switch de GPS Rescue está activo. **Qué hacer:** Baja el switch de GPS Rescue.
- **FLIP_SWITCH**: El switch del modo tortuga está activo cuando no toca. **Qué hacer:** Baja el switch de crash flip.
- **ALT_HOLD_SW** (también: POS_HOLD_SW): Tienes activo el switch de Altitude Hold o de Position Hold al armar. **Qué hacer:** Bájalo, arma y actívalo ya en el aire.
- **REBOOT_REQD**: Cambiaste un ajuste que necesita reiniciar el dron. **Qué hacer:** Desconecta y vuelve a conectar la batería.
- **MOTOR_PROTO**: No hay protocolo de motores configurado. **Qué hacer:** Elige DShot en la pestaña Motores.
- **DSHOT_BBANG**: Falla el DShot por bitbang. **Qué hacer:** Cambia la opción de DShot bitbang en la pestaña Motores o en la CLI.

---
Fuente: https://ramdron.com/ayuda/letreros/
