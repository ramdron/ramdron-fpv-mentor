# Los mAh del OSD no son reales

**En corto:** Vuela una batería, anota los mAh del OSD y luego los que le metió el cargador. Multiplica tu escala actual por los mAh del OSD y divide entre los del cargador. Esa es tu escala nueva.

## Primero: ¿tu dron tiene sensor?

El sensor va en el **ESC**. Parece una resistencia grande, cerca de donde sueldas el cable de la batería.

| Qué ves | Qué revisar |
|---|---|
| **Siempre marca 0** | En **Power & Battery**, pon **Current Meter Source** en **Onboard ADC** |
| **Números al azar, aun quieto** | Quizá tu ESC no tiene sensor |
| **Cambia al acelerar, pero no coincide** | Falta calibrarlo. Sigue abajo |

## Cómo calibrarlo

Usa una batería en buen estado. Una gastada te da una cuenta falsa.

1. Pon **Battery current mAh drawn** en el OSD.
2. Vuela hasta que las gafas marquen cerca de **3.5 V por celda** y aterriza.
3. Anota los mAh del OSD **antes de desconectar**.
4. Carga la batería completa y anota cuántos mAh le metió el cargador.
5. En **Power & Battery**, anota el valor de **Scale** en **Amperage Meter**.
6. Haz esta cuenta:

**Escala nueva = escala actual × mAh del OSD ÷ mAh del cargador**

Por ejemplo: 400 × 1520 ÷ 1703 = **357**.

Escribe un número entero, guarda y repite con otro vuelo. Suelen hacer falta dos o tres. Deja **Offset** en 0.

## Ojo: va al revés

**Subir la escala baja la lectura.** Si el OSD marca de más, la escala sube. Si marca de menos, baja.

## Revisa también el voltaje

Mide la batería con un multímetro y compárala con Betaflight. Hasta **0.1 V** de diferencia está bien. Si es más: [el voltaje no coincide](voltaje-no-coincide.md).

## Si no tienes sensor

Betaflight puede estimar el gasto según el acelerador. Es menos exacto. Para volar cerca, guíate por el **voltaje por celda** y pon [el aviso de batería baja](../trucos/bateria-baja.md).

## Ojo con esto

- **No aterrices por los mAh hasta que lo hayas calibrado.** Si marca de menos, vas a agotar la batería sin darte cuenta.
- Quita las hélices antes de conectar la batería en la mesa.
- No midas la corriente de todo el dron con un multímetro común. La mayoría aguanta 10 o 20 A.

Fuentes: Oscar Liang, [calibrar corriente y voltaje](https://oscarliang.com/current-sensor-calibration/) y [cómo usar el multímetro](https://oscarliang.com/multimeter-fpv/).

---
Fuente: https://ramdron.com/ayuda/corriente-irreal/
