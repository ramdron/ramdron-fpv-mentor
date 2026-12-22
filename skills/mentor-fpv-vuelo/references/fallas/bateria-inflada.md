# Mi batería se infló

**En corto:** Casi siempre es por guardarla llena (o dejarla vaciarse). Una LiPo inflada ya no se carga ni se pica, se lleva a reciclar. Las demás se guardan a 3.8 V por celda, en reposo, con el modo Storage de tu cargador.

## Si ya se infló

1. **No la cargues** y no la vuelvas a volar. Una LiPo inflada tiene gas adentro y puede incendiarse.
2. **No la piques ni la aplastes** para «sacarle el aire».
3. Guárdala sola en una **bolsa antiflama o caja de metal**, lejos de lo que arde, mientras la llevas a reciclar.
4. Llévala a un **punto de reciclaje de baterías** (muchas tiendas de electrónica y centros de acopio las reciben). No la tires a la basura.

## Por qué pasa

| Cómo la guardaste | Qué le pasa |
|---|---|
| **Llena** (4.2 V por celda en reposo) | El voltaje alto la va gastando por dentro: pierde capacidad, sube su resistencia y puede soltar gas e inflarse. |
| **Vacía** o conectada al dron | Se sigue descargando. Si en reposo baja de 3.0 V por celda, se daña y muchos cargadores ya no la reconocen. |
| **A 3.8 V por celda en reposo** | Así aguanta semanas o meses sin problema. Es el voltaje de almacenamiento. |

## Cómo guardarla bien

- **Modo Storage:** casi todos los cargadores lo traen. Carga o descarga la batería hasta su punto (3.8–3.85 V por celda en reposo).
- **¿Te sobró carga?** Échate un vuelito tranquilo antes de guardarla.
- **No la dejes llena más de uno o dos días.** Carga el día que vas a volar.
- **Bolsa antiflama o caja de metal** que deje salir el gas, en un lugar fresco. Nunca en el carro al sol. Cuál conviene: [dónde guardar mis baterías](guardar-lipos.md).
- **Desconéctala del dron** al terminar: aunque esté apagado, algunos consumen poquito y la vacían en días.

En video: [deja de guardar tu batería llena en el cajón](https://youtube.com/shorts/4dHlyYrjoEQ).

## Ojo con esto

- Al volar, el OSD te avisa con **LOW BATTERY** y **LAND NOW**, y al conectar una batería a medias con **BATT < FULL**. Qué significa cada uno: [¿Qué significa este letrero?](../letreros.md).
- Para que tu dron te avise a tiempo y no la exprimas de más: [batería baja, tu dron te avisa solito](../trucos/bateria-baja.md).
- Unos minutos después de aterrizar, mide la batería **en reposo**. Si queda debajo de 3.5 V por celda seguido, estás volando de más. El **MIN BATTERY** de **STATS** es otra cosa: el punto más bajo en vuelo, que se hunde al acelerar.
- ¿No está inflada pero ya no aguanta como antes? Revisa [mi batería dura muy poco](bateria-dura-poco.md).

Fuentes de los voltajes: Oscar Liang, [guía de LiPo](https://oscarliang.com/lipo-battery-guide/); código de Betaflight, [osd.c](https://github.com/betaflight/betaflight/blob/2026.12.2/src/main/osd/osd.c#L688).

---
Fuente: https://ramdron.com/ayuda/bateria-inflada/
