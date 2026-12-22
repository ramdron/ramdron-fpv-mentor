# No sé cómo cargar una batería Li-ion

**En corto:** Usa el modo Li-ion de tu cargador, el número de celdas de la etiqueta y los amperes que diga el fabricante. No la cargues a menos de 0 °C. Al volar, puede bajar más que una LiPo, hasta unos 3.0 V por celda.

## ¿Es Li-ion o LiPo?

Las Li-ion para dron son **celdas redondas de metal**, como pilas gordas: **18650** o **21700**. Las LiPo son bloques planos y blandos. Si no estás seguro, busca el tipo en la etiqueta.

## Compara las dos

| | LiPo | Li-ion |
|---|---|---|
| Llena, por celda en reposo | 4.20 V | 4.20 V en las más comunes |
| Hasta dónde bajarla, en vuelo | Unos 3.5 V | Unos 3.0 V |
| Fuerza | Mucha | Poca |
| Para qué | Freestyle y carreras | Vuelo tranquilo y largo |

Hay celdas Li-ion con otros voltajes. **Manda la etiqueta**, no la tabla.

## Cómo cargarla

1. Revisa que no tenga la envoltura rota ni golpes.
2. Conecta el cable grueso **y el de balanceo**.
3. Elige el modo **Li-ion** (algunos cargadores dicen **LiIo**), carga con balance y el número de celdas.
4. Pon los **amperes que indique el fabricante**. Por ejemplo, Auline recomienda 3 A para su paquete de 3000 mAh.
5. Quédate cerca hasta que termine.

¿No encuentras el dato? Usa la **mitad de la capacidad**: 1.5 A para 3000 mAh. Tarda más, y es lo que suelen aconsejar en los foros.

## Si queda en 4.1 V

No está dañada. El modo Li-ion de algunos cargadores termina en **4.1 V** por celda. Solo queda un poco menos llena. No subas el límite si la etiqueta no dice 4.2 V.

## Al volar

- **Vuela suave.** Si le pides mucha corriente, el voltaje se cae.
- **Fija el número de celdas.** Cuando una 6S baja de 18 V, Betaflight la puede confundir con una 5S y mostrarte un voltaje falso, más alto. En la CLI, con tu número de celdas:

```
set force_battery_cell_count = 6
save
```

Si después usas una batería con otro número de celdas, cambia ese valor. Con **0** lo detecta solo otra vez.

## Ojo con esto

- **Nunca la cargues a menos de 0 °C.** Parece cargar normal, pero se daña por dentro y queda menos segura. Si viene fría, deja que llegue a temperatura ambiente.
- Los paquetes para dron no suelen traer un circuito que corte la corriente, porque te tiraría el dron. **Tú vigilas el voltaje.**
- No armes tu propio paquete si apenas aprendes a soldar.

Fuentes: Oscar Liang, [baterías Li-ion](https://oscarliang.com/li-ion-battery-long-range/) y [Auline V45 y S70](https://oscarliang.com/auline-v45-6s-3000mah-s70-4500mah-li-ion-battery/); Battery University, [cargar con frío o calor](https://batteryuniversity.com/article/bu-410-charging-at-high-and-low-temperatures); foro IntoFPV, [amperes y modo LiIo](https://intofpv.com/t-li-ion-battery-charging).

---
Fuente: https://ramdron.com/ayuda/cargar-li-ion/
