# Mi dron tiembla a medio acelerador

**En corto:** Si pasa siempre en el mismo punto del acelerador, busca algo flojo o doblado: hélices, tornillos, brazos y torre. Después activa el filtro RPM. Los PIDs van al final, y con vuelos cortos.

## Por qué en ese punto

Cada velocidad del motor hace vibrar el dron distinto. Si un brazo o un tornillo «canta» justo a esas vueltas, el giroscopio siente el temblor, la controladora trata de corregirlo y lo empeora. Se llama **resonancia**.

## Primero: cuándo pasa

| Cuándo tiembla | Qué suele ser |
|---|---|
| **Siempre en el mismo punto** del gas | Algo flojo o un brazo que flexiona. Sigue aquí |
| Solo **a fondo** | D alta para ese acelerador. Ve a TPA, más abajo |
| **Al bajar** o en vueltas cerradas | [Aire revuelto](tiembla-al-bajar.md) |
| **Todo el tiempo** | [Vibración](vibra.md) |

## 1. Lo mecánico, sin batería

1. **Hélices nuevas**, bien apretadas. Una golpeada no siempre se ve.
2. **Tornillos** de motores, brazos y marco.
3. **Dobla con cuidado cada brazo** y compáralo con los otros. Si uno cede más, cruje o tiene una raya, revísalo: [se rompió un brazo](brazo-roto.md).
4. **La torre.** Firme, pero sobre sus gomas. Que ningún cable la empuje ni toque el marco.
5. **Gira cada motor** con el dedo. Si uno raspa: [un motor se traba](motor-trabado.md).

Un marco que flexiona no se arregla con PIDs.

## 2. El filtro RPM

En la pestaña **Motores**, activa **Bidirectional DShot**. Quita el ruido de los motores a cualquier velocidad. Tu ESC tiene que soportarlo.

Deja también activo el **filtro dinámico** (Dynamic Notch). Ese ataca la resonancia del marco.

## 3. Los PIDs

- **¿Los moviste y ahí empezó?** Regresa a tu [respaldo](../trucos/respaldo-diff.md) o carga un [preset](../trucos/presets.md) para tu tamaño.
- **Tiembla rápido, con zumbido agudo, y los motores salen calientes:** baja un poco la **D** (Damping).
- **Un cambio por vuelo**, y vuelos de 10 a 30 segundos. Aterriza, desconecta y toca los motores.

## ¿Y el TPA?

El **TPA** baja la D cuando aceleras más allá de un punto. Sirve si vuela bien abajo y a la mitad, y solo tiembla **con mucho acelerador**. Si tu problema es a la mitad, primero revisa lo de arriba: bajar la D puede esconder un tornillo flojo.

## Si nada lo quita

Graba un vuelo con la **Blackbox** subiendo el gas despacio, de abajo hasta arriba. Una raya de ruido entre **100 y 250 Hz** que no se mueve al acelerar apunta al marco o a algo flojo. [Cómo grabar con Blackbox](blackbox-no-graba.md).

## Ojo con esto

- Si los motores queman, **no sigas volando** para probar. Se pueden arruinar.
- Un dron que tiembla fuerte puede caer sin aviso. Prueba bajito, en un lugar abierto y sin gente.
- La guía de Betaflight no trata el temblor a medio acelerador por separado. Este orden junta lo que recomiendan Oscar Liang y Unmanned Tech.

Fuentes: Unmanned Tech, [marcos que flexionan](https://www.unmannedtechshop.co.uk/blogs/knowledge-base/fpv-frame-stiffness-why-wobbly-frame-ruins-pid-tune); Oscar Liang, [ajuste de drones FPV](https://oscarliang.com/fpv-drone-tuning/) y [filtros con Blackbox](https://oscarliang.com/pid-filter-tuning-blackbox/); Betaflight, [guía de ajuste](https://betaflight.com/docs/wiki/guides/current/PID-Tuning-Guide).

---
Fuente: https://ramdron.com/ayuda/tiembla-medio-acelerador/
