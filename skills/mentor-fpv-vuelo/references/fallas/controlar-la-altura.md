# No puedo mantener la altura

**En corto:** Practica primero con toques chiquitos. Si tu dron flota con muy poco acelerador, baja el límite con Throttle Limit en SCALE, o suaviza la zona donde flota con Hover Point, Throttle Mid y Throttle Expo.

## Primero, la técnica

- En Acro el dron **no se queda quieto solo**. Todos corregimos el acelerador todo el tiempo.
- Da toques chiquitos y **antes** de que baje. Si esperas a verlo caer, ya vas tarde.
- Al inclinarte pierdes altura. Sube un poco el gas en cada vuelta.

¿Sube solo con el stick abajo? Eso es otra cosa: [mi dron sube solo](sube-solo.md).

## Mide con cuánto flota

1. En Betaflight, pestaña **OSD**, activa la **posición del acelerador**.
2. Anota tus valores y pon **Throttle Expo en 0**. Si no, el número puede engañarte.
3. Vuela bajito, con una batería a media carga, y fíjate qué porcentaje marca al flotar.

Un dron típico flota con **20 a 30 %**. Entre menos marque, más nervioso se siente.

## Opción fácil: bajar la potencia

En la pestaña de **PID**, en la sección de rates:

1. En **Throttle Limit**, escoge **SCALE**.
2. Pon **80 %**.
3. Guarda y vuela.

Ahora todo el recorrido del stick reparte menos fuerza y es más fácil ser fino. **También pierdes potencia para recuperarte**, así que pruébalo alto y en un lugar abierto.

## Opción fina: suavizar solo la zona donde flotas

**En Betaflight 2025.12 o más nuevo:**

- **Hover Point:** el acelerador con el que flota. Si midió 25 %, pon **0.25**.
- **Throttle Mid:** en qué parte del stick quieres que flote, por ejemplo **0.35**.
- **Throttle Expo:** empieza en **0.65**.

**En versiones anteriores** no existe Hover Point:

- **Throttle Mid:** cerca de donde flota o avanza tranquilo, por ejemplo **0.25**.
- **Throttle Expo:** empieza en **0.65**.

De fábrica, Hover Point y Throttle Mid vienen en 0.50 y Expo en 0: la curva es recta. **Con Expo en 0, no hacen nada.**

Entre más Expo, más suave alrededor de ese punto y más brusco lejos de él.

## Ajústalo poco a poco

- Mueve Throttle Mid de **0.01 en 0.01**, una batería a la vez.
- En versiones nuevas: si te cuesta bajar, súbelo un poco. Si cae demasiado rápido, bájalo.
- ¿Lo sientes flojo o sin respuesta? Baja el Expo.

## Ojo con esto

- Haz los cambios **sin hélices** y guarda antes tus valores: [respaldo](../trucos/respaldo-diff.md).
- El primer vuelo después del cambio se siente raro. Flota bajito antes de irte lejos.
- Con Expo puesto, el porcentaje del OSD ya no es el acelerador real de los motores. Si vas a configurar **GPS Rescue**, mide con Expo en 0.
- No pongas dos curvas a la vez, una en la radio y otra en Betaflight.

Fuentes: Oscar Liang, [Throttle Mid, Hover Point y Expo](https://oscarliang.com/throttle-mid-expo/) y [Throttle Limit](https://oscarliang.com/throttle-scale/); Betaflight, [valores de fábrica en su código](https://github.com/betaflight/betaflight/blob/master/src/main/fc/controlrate_profile.c). Los números para empezar son de Oscar Liang.

---
Fuente: https://ramdron.com/ayuda/controlar-la-altura/
