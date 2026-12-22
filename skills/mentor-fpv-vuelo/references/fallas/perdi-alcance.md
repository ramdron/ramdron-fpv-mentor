# Mi control perdió alcance de repente

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Casi siempre es una antena floja, rota o tapada. Pon el control en su potencia más baja, deja el dron a un metro y mira la señal. Si marca peor que -40 dBm en 2.4 GHz, revisa las antenas.

## La prueba de un metro

1. Pon el control en su **potencia mínima**.
2. Deja el dron a **un metro**, con las antenas en la misma dirección.
3. Mira el **RSSI en dBm**, en las gafas o en la telemetría del control (**1RSS**).

| En 2.4 GHz | Qué quiere decir |
|---|---|
| Entre **-25 y -40 dBm** | La antena está bien. Busca en los ajustes |
| Mucho peor, como **-60 o -70** | Antena floja, rota o tapada |

Son números negativos: **entre más lejos del cero, peor señal**.

## Si es la antena

- **En el dron:** el conector del receptor es diminuto y se zafa con un golpe. Debe entrar con un clic.
- **El cable:** puede verse bien y estar roto por dentro. Si tienes otra antena, cámbiala.
- **Que no quede tapada:** lejos del carbono, la batería y el transmisor de video. [Dónde ponerla](montar-antena.md).
- **En el control:** que esté bien apretada.

## Si es un ajuste

Desde el menú de ExpressLRS en tu control:

1. **Packet Rate.** Más rápido significa menos alcance. Para ir más lejos, baja de 500 a **250** o **150 Hz**.
2. **Telem Ratio.** Déjalo en **Std**. En **Off** o **Race**, la potencia dinámica no sabe cuándo subir.
3. **El armado en AUX1.** ExpressLRS lo usa para saber si ya estás volando.

## Si solo falla en un lugar o en una dirección

- **Obstáculos.** Árboles, paredes y cerros tapan más de lo que ganas subiendo la potencia.
- **La punta de la antena.** Por ahí casi no sale señal. No apuntes la antena del control directo al dron.
- **Interferencia.** Si el RSSI está bien, pero el **LQ** (calidad del enlace) se cae, hay ruido en la zona, como redes Wi-Fi.

## Ojo con esto

- **Nunca prendas el control sin antena.** Se puede quemar el módulo.
- Pon **LQ** y **RSSI dBm** en las gafas: el LQ puede pasar de 100 a 0 casi de golpe.
- Prueba tu [failsafe](../trucos/failsafe.md) antes de volver a ir lejos.

Fuentes: ExpressLRS, [salud de la señal](https://www.expresslrs.org/info/signal-health/), [potencia dinámica](https://www.expresslrs.org/software/dynamic-transmit-power/) y [antes del primer vuelo](https://www.expresslrs.org/quick-start/pre-1stflight/).

---
Fuente: https://ramdron.com/ayuda/perdi-alcance/
