# GPS Rescue: tu dron regresa solito

**En corto:** Si se corta la señal, GPS Rescue hace que tu dron suba, voltee hacia casa y regrese volando. Qué necesitas y cómo configurarlo en Betaflight.

## Qué problema resuelve

Sin señal, el dron ya no recibe tus comandos y normalmente se apaga y se cae. Con GPS Rescue y un módulo GPS, el dron sube, voltea hacia el punto de despegue y regresa volando.

## Qué necesitas

- Un **módulo GPS** conectado a un puerto UART libre de tu controladora.
- Paciencia para esperar satélites antes de cada vuelo.

## Cómo configurarlo

1. Conecta el dron por USB **sin hélices** y abre Betaflight Configurator.
2. En **Puertos** (Ports), en el UART donde soldaste el GPS, elige **GPS** en «Entrada de sensor» y guarda. En Betaflight 2026.12, elige ese puerto en la pestaña **GPS**.
3. En **Configuración**, activa la función **GPS** y guarda.
4. En la pestaña **GPS**, comprueba al aire libre que aparecen satélites.
5. En **Failsafe** (activa el modo experto si no ves la pestaña), en la etapa 2 elige **GPS Rescue**.
6. En **Modos**, asigna también **GPS RESCUE** a un switch. Así lo puedes probar sin esperar a perder la señal.
7. Pulsa **Guardar**.

## Antes de cada vuelo

**Espera 10 satélites o más antes de armar.** De fábrica, Betaflight te deja armar con 8, pero entre más tengas, más seguro es el regreso. Míralo en el OSD.

Ese mínimo se puede cambiar desde **5** en los ajustes de GPS Rescue (`gps_rescue_min_sats`). **No lo bajes:** con pocos satélites el dron se controla mal y puede desarmarse en el aire.

El punto de casa es donde armaste, y ahí es a donde va a regresar.

## Cómo probarlo

En un lugar abierto y sin gente, aléjate unos 100 metros, sube a buena altura y activa el switch de GPS RESCUE. El dron debe subir, girar hacia ti y acercarse. Apaga el switch para retomar el control.

## Ojo con esto

- GPS Rescue te regresa el dron hacia casa, pero no esquiva árboles, cables ni edificios.
- Desde Betaflight 2026.12, de fábrica también se desarma solo al tocar el suelo.
- No subas la velocidad de regreso a más de **15 m/s** sin probar antes, en campo abierto.
- Pruébalo siempre con el switch antes de confiar en él para una pérdida de señal real.

Fuentes: documentación de Betaflight sobre [GPS Rescue](https://betaflight.com/docs/wiki/guides/current/GPS-Rescue) y [notas de Betaflight 2026.12](https://betaflight.com/docs/wiki/release/Betaflight-2026-12-Release-Notes).

---
Fuente: https://ramdron.com/trucos/gps-rescue/
