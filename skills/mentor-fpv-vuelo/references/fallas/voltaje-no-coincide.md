# El voltaje en mis gafas no es el real

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Mide la batería con un multímetro mientras está conectada al dron. En la pestaña Power & Battery pulsa Calibrate, escribe ese número y guarda.

## Primero: qué número está mal

| Qué ves | Qué pasa |
|---|---|
| El total siempre marca de más o de menos | Falta calibrar |
| El total está bien, pero el **voltaje por celda** no | Contó mal las celdas |
| Marca 0 | La fuente del voltaje está mal elegida |
| Solo baja al acelerar y luego se recupera | Es normal: la batería se cae con el esfuerzo |

## Cómo calibrarlo

1. **Sin hélices**, conecta el USB y la batería. Pon un ventilador al transmisor de video.
2. Mide con el multímetro **mientras está conectada**. Si la mides suelta, siempre sale un poco más alta.
3. En **Power & Battery**, la fuente debe ser **Onboard ADC**.
4. Pulsa **Calibrate**, escribe lo que marcó tu multímetro, aplica y guarda.

Con que coincida al primer decimal es suficiente.

**¿Prefieres a mano?** Mueve **Voltage Scale** de 3 en 3: bájalo si las gafas marcan de más y súbelo si marcan de menos.

## Si cuenta mal las celdas

Betaflight cuenta las celdas al conectar la batería. Una 6S medio vacía le puede parecer una 5S llena, y entonces te avisa tarde.

- Conecta siempre **baterías cargadas**.
- Si usas **LiHV**, sube el voltaje máximo por celda a **4.35 V**.
- Si siempre vuelas con el mismo tipo de batería, fija el número en la CLI. Para 6S: `set force_battery_cell_count = 6` y luego `save`.

## Ojo con esto

- **No juntes las puntas del multímetro** sobre el conector: haces un corto.
- Pon en las gafas el **voltaje por celda** y los **mAh usados**. Juntos dicen mejor cuándo volver.
- Ya con el número bueno, revisa tu aviso: [batería baja](../trucos/bateria-baja.md).

Fuentes: Oscar Liang, [calibrar voltaje y corriente](https://oscarliang.com/current-sensor-calibration/) y [corregir el voltaje del OSD](https://oscarliang.com/fix-wrong-voltage-betaflight/); código de Betaflight, [battery.c](https://github.com/betaflight/betaflight/blob/2026.12.2/src/main/sensors/battery.c#L205).

---
Fuente: https://ramdron.com/ayuda/voltaje-no-coincide/
