# Batería baja: tu dron te avisa solito

**En corto:** Qué significan LOW BATTERY y LAND NOW en tus gafas, a cuántos volts por celda salen en Betaflight y cómo ajustar el aviso.

## Qué problema resuelve

Si vuelas hasta que la batería se acaba, el dron se cae y la LiPo se daña. Betaflight vigila el voltaje de cada celda y te avisa en las gafas antes de que eso pase. Viene activado de fábrica.

## Qué significa cada letrero

- **LOW BATTERY:** en ese momento, cada celda marca **3.5 V**. Ya es hora de ir regresando.
- **LAND NOW:** en ese momento, cada celda marca **3.3 V**. Aterriza ya.

Es el voltaje **en vuelo**, con los motores jalando corriente. En reposo, la misma batería marca más.

Una LiPo llena marca 4.2 V por celda en reposo. Betaflight multiplica el umbral por el número de celdas, así que funciona igual en 1S que en 6S.

## Por qué el letrero sale y se quita

Cuando le das todo el gas, el voltaje se hunde un momento y vuelve a subir al soltar. Por eso el aviso parpadea cuando andas cerca del límite.

- **Si se quita al soltar el gas:** te queda tantito. Ve regresando.
- **Si ya no se quita:** regrésate y aterriza.

## Cómo ajustarlo

1. Conecta el dron por USB **sin hélices** y abre Betaflight Configurator.
2. En la pestaña **Power & Battery** (Energía y batería), revisa **Warning Cell Voltage** (aviso, 3.5 V) y **Minimum Cell Voltage** (mínimo, 3.3 V).
3. En la pestaña **OSD**, deja prendido el aviso de batería y pon en pantalla el voltaje.
4. Pulsa **Guardar**.

Si traes buzzer, también pita solito con la batería baja.

También puedes hacerlo en la **CLI** (los valores van en centésimas de volt):

```
set vbat_warning_cell_voltage = 350
set vbat_min_cell_voltage = 330
save
```

## Después de aterrizar

En la pantalla de estadísticas (STATS) del OSD te dice **MIN BATTERY**: lo más bajo que llegó el voltaje **en vuelo**, casi siempre al acelerar a fondo. Un bajón corto ahí es normal.

Para saber si aterrizaste a tiempo, espera unos minutos y mide la batería **en reposo**. Lo ideal es que quede arriba de 3.5 a 3.6 V por celda. Si quedó más abajo, aterriza antes la próxima vez.

## Repaso

- **LOW BATTERY** = 3.5 V por celda en vuelo, ve regresando.
- **LAND NOW** = 3.3 V por celda en vuelo, aterriza ya.
- Ya en reposo, busca que quede arriba de 3.5 V por celda.
- Si parpadea con el gas, te queda poquito.
- Se ajusta en **Power & Battery** y en la **OSD**.

Los nombres pueden cambiar un poco según la versión de Betaflight Configurator.

¿Y para guardarla? Si la dejas llena o vacía en el cajón se puede inflar: [mi batería se infló](../fallas/bateria-inflada.md).

Fuentes: Oscar Liang, [guía de LiPo](https://oscarliang.com/lipo-battery-guide/); código de Betaflight, [battery.c](https://github.com/betaflight/betaflight/blob/2026.12.2/src/main/sensors/battery.c#L288) y [osd.c](https://github.com/betaflight/betaflight/blob/2026.12.2/src/main/osd/osd.c#L688).

---
Fuente: https://ramdron.com/trucos/bateria-baja/
