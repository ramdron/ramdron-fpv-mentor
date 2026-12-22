# Mi dron se voltea de golpe al acelerar

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Si pasa en acelerones o frenadas fuertes, el ESC pudo perder el paso de un motor (desync). Revisa soldaduras, motor y capacitor. Después, en el configurador del ESC, sube Demag Compensation a High.

¿Se voltea en el suelo, apenas despega? Eso es otra cosa: [se voltea al despegar](se-voltea.md).

## Primero: ¿de verdad es un desync?

Mira la grabación de las gafas y fíjate **qué esquina cae primero**.

| Qué ves | Qué puede ser |
|---|---|
| Siempre la **misma esquina**, en acelerones | Motor, ESC o soldadura de ese brazo |
| Cambia de esquina, en acelerones | Ajuste del ESC o ruido eléctrico |
| Se apaga todo o se desarma | Otra cosa: [se desarma en el aire](se-desarma.md) |

También revisa la hélice: una que se suelta en el aire se ve casi igual.

## Lo físico primero, sin batería

1. **Motor.** Gíralo a mano: que no raspe ni se frene. Que ningún tornillo toque el alambre.
2. **Soldaduras** de ese motor y de la batería en el ESC.
3. **Capacitor.** Debe tener uno **low ESR** soldado donde entra la batería al ESC. Limpia los picos de voltaje.
4. **Cámbialo de lugar.** Pon ese motor en otro brazo. Si la falla se va con él, es el motor. Si se queda, es el ESC.

## Después, los ajustes del ESC

Primero anota o guarda lo que tienes, y cambia **una cosa a la vez**.

| Ajuste | BLHeli_S y BLHeli_32 | AM32 |
|---|---|---|
| **Demag Compensation** | **High** | No aplica |
| **Motor Timing** | En BLHeli_32, prueba **24°** | **15°** o **Auto** |
| **Rampup Power** | Bájalo un poco | Déjalo como viene |

En Betaflight puedes subir un poco el **Motor Idle**, de 5.5 a 6 o 6.5. Ayuda sobre todo en drones chicos.

## Ojo con esto

- **Pruébalo bajito y sobre pasto**, lejos de la gente. Puede volver a caer.
- Más timing calienta los motores. Vuela 30 segundos, aterriza y tócalos.
- Si no se quita, cambia el ESC o el motor antes de volar alto.

Fuentes: Oscar Liang, [cómo arreglar el desync](https://oscarliang.com/fix-esc-desync/), [ajustes de BLHeli_32](https://oscarliang.com/best-blheli-32-settings/) y [ajustes de AM32](https://oscarliang.com/best-am32-settings/).

---
Fuente: https://ramdron.com/ayuda/se-voltea-en-el-aire/
