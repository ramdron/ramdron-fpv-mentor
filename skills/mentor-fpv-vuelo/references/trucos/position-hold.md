# Position Hold: sueltas los sticks y se queda quieto

**En corto:** Betaflight 2025.12 trae Altitude Hold y Position Hold. Con GPS, tu dron FPV se queda en su lugar aunque sueltes los sticks.

## Qué problema resuelve

Un dron FPV no se queda quieto solo: si sueltas los sticks, el viento se lo lleva. Betaflight 2025.12 trae dos modos nuevos:

- **Altitude Hold** mantiene la altura.
- **Position Hold**, con GPS, lo deja en su lugar.

## Qué necesitas

- Betaflight **2025.12** o más nuevo en tu controladora.
- Un **módulo GPS** con buena señal de satélites. Desde Betaflight 2026.12 también funciona con un sensor de flujo óptico, sin GPS.
- De preferencia, **brújula** (magnetómetro): le ayuda a saber hacia dónde apunta.

## Cómo activarlo

1. Conecta el dron por USB **sin hélices** y abre Betaflight Configurator.
2. Deja el GPS funcionando, igual que para [GPS Rescue](gps-rescue.md).
3. Ve a la pestaña **Modos** (Modes).
4. Asigna **ALT HOLD** a una posición de un switch y **POS HOLD** a otra.
5. Pulsa **Guardar**.

> Si los modos no aparecen en la lista, revisa que tu firmware los incluya al flashear.

## Cómo probarlo

1. En un lugar abierto, espera a tener satélites y arma.
2. Despega y déjalo a unos metros de altura.
3. Activa primero Altitude Hold y suelta el gas al centro: debe mantener la altura.
4. Luego activa Position Hold y suelta los sticks: debe quedarse en su lugar.

## Ojo con esto

- Son modos nuevos. Pruébalos bajito, con espacio y con el dedo listo en el switch para regresar a tu modo normal.
- Si usas GPS y tienes pocos satélites, Position Hold no funciona.

Fuente: [notas de Betaflight 2026.12](https://betaflight.com/docs/wiki/release/Betaflight-2026-12-Release-Notes).

---
Fuente: https://ramdron.com/trucos/position-hold/
