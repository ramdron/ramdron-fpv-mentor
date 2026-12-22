# Mi batería dura muy poco

**En corto:** Primero compara con lo normal: un FPV de 5 pulgadas vuela de 3 a 5 minutos, no 15. Si antes duraba más con la misma batería, casi siempre ya está gastada (muchos ciclos o guardada llena). Si es nueva, revisa que cargue completa, el peso, las hélices y cuánto acelerador usas.

¿La batería parece almohada o el cargador no la reconoce? Eso es otra página: [mi batería se infló](bateria-inflada.md).

## Primero: ¿de verdad dura poco?

Un dron FPV gasta mucho más que uno de cámara: no está hecho para flotar, sino para ir rápido. Estos tiempos son aproximados y cambian mucho con el peso, las hélices y cómo vuelas.

| Dron | Tiempo normal de vuelo |
|---|---|
| **Whoop** (65–75 mm, 1S) | 2 a 4 minutos |
| **Toothpick o 2–3 pulgadas** | 3 a 6 minutos |
| **5 pulgadas, freestyle** | 3 a 5 minutos |
| **5 pulgadas, crucero tranquilo** | 5 a 8 minutos |
| **Long range** (7 pulgadas, Li-ion) | 10 a 20 minutos o más |

Si tu dron está dentro de su rango, no está fallando: así vuelan los FPV.

## Si antes duraba más (batería gastada)

1. **Ciclos.** Una LiPo aguanta unos cientos de cargas. Después pierde capacidad y el voltaje se cae en cuanto aceleras.
2. **Cómo se guardó.** Si pasó días llena o se quedó vacía, se gasta mucho más rápido: [mi batería se infló](bateria-inflada.md).
3. **Resistencia interna.** Muchos cargadores la miden (IR). Si una celda tiene bastante más que las otras, o todas subieron mucho desde que era nueva, esa batería ya está cansada.
4. **Compárala.** Vuela igual con otra batería del mismo tamaño. Si con la otra dura más, el problema es la batería, no el dron.

## Si la batería es nueva

1. **¿Carga completa?** Al terminar, todavía en el cargador, cada celda debe marcar **4.2 V** (o 4.35 V si es LiHV y la cargaste en ese modo). Revisa que el cargador esté en el tipo de batería y número de celdas correctos, y que cargue con balanceo.
2. **El tamaño correcto.** Una batería muy chica para tu dron se vacía rápido y se calienta. Una muy grande pesa tanto que gastas más cargándola. Usa la que recomienda el fabricante del dron o del frame.
3. **El peso.** Cámara de acción, soportes, GPS, protectores: todo suma. Cada gramo de más es tiempo de vuelo de menos.
4. **Hélices y motores.** Hélices más agresivas (más paso o más palas) y motores de [KV alto](elegir-motor.md) jalan más corriente. Si buscas tiempo, prueba hélices más suaves.
5. **Cómo vuelas.** Ir a fondo todo el tiempo vacía la batería en la mitad del tiempo. Vuela un paquete tranquilo y compara.
6. **El frío.** Con frío la LiPo entrega menos. Guárdala tibia antes de volar y empieza suave el primer minuto.

## Revisa que no sea el aviso

Puede que la batería esté bien y el dron te avise antes de tiempo:

- En Betaflight, pestaña **Power & Battery**, el aviso normal es **3.5 V** por celda, medidos en vuelo. Si alguien lo subió, te va a pedir aterrizar con batería de sobra: [batería baja, tu dron te avisa solito](../trucos/bateria-baja.md).
- Revisa que el **voltaje del OSD** coincida con el de un medidor o tu cargador. Si no coincide, ajusta la escala del voltímetro en esa misma pestaña.
- Si el aviso solo parpadea al acelerar fuerte y se quita al soltar, todavía te queda un poco.

## Cómo medirlo bien

- Pon en el OSD los **mAh usados**. Al aterrizar, una batería sana debe haber dado cerca del 70 al 80 % de lo que dice su etiqueta.
- Al cargarla, fíjate cuántos mAh le entraron: debe parecerse a lo que marcó el OSD.
- En la pantalla de **STATS**, al desarmar, mira **MIN BATTERY**: es lo más bajo que llegó en vuelo, casi siempre al acelerar a fondo. Un bajón corto a 3.3 V por celda es normal. Si unos minutos después, **en reposo**, no sube de 3.5 V, estás volando de más y la vas a gastar.

## Ojo con esto

- **No la exprimas** para ganar un minuto: si en vuelo marca 3.3 V por celda y no se recupera al soltar el gas, aterriza. Vaciarla de más seguido la gasta mucho más rápido.
- Una batería gastada no se recupera. Retírala de los vuelos fuertes y úsala para pruebas o en el banco.

Fuentes de los voltajes: Oscar Liang, [guía de LiPo](https://oscarliang.com/lipo-battery-guide/); código de Betaflight, [battery.c](https://github.com/betaflight/betaflight/blob/2026.12.2/src/main/sensors/battery.c#L288) y [osd.c](https://github.com/betaflight/betaflight/blob/2026.12.2/src/main/osd/osd.c#L688).

---
Fuente: https://ramdron.com/ayuda/bateria-dura-poco/
