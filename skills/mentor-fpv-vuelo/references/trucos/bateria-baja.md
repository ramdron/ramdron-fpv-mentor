# Batería baja: tu dron te avisa solito

**En corto:** Qué significan LOW BATTERY y LAND NOW en tus gafas, a cuántos volts por celda salen en Betaflight y cómo ajustar el aviso.

## Qué problema resuelve

Si vuelas hasta que la batería se acaba, el dron se cae y la LiPo se daña. Betaflight vigila el voltaje de cada celda y te avisa en las gafas antes de que eso pase. Viene activado de fábrica.

## Qué significa cada letrero

- **LOW BATTERY:** cada celda bajó a **3.5 V**. Ya es hora de ir regresando.
- **LAND NOW:** cada celda bajó a **3.3 V**. Aterriza ya.

Una LiPo llena anda en 4.2 V por celda. Betaflight multiplica el umbral por el número de celdas, así que funciona igual en 1S que en 6S.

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

En la pantalla de estadísticas (STATS) del OSD te dice **MIN BATTERY**: lo más bajo que llegó el voltaje en el vuelo. Si ves que bajas mucho, aterriza antes la próxima vez.

## Repaso

- **LOW BATTERY** = 3.5 V por celda, ve regresando.
- **LAND NOW** = 3.3 V por celda, aterriza ya.
- Si parpadea con el gas, te queda poquito.
- Se ajusta en **Power & Battery** y en la **OSD**.

Los nombres pueden cambiar un poco según la versión de Betaflight Configurator.

¿Y para guardarla? Si la dejas llena o vacía en el cajón se puede inflar: [mi batería se infló](../fallas/bateria-inflada.md).

---
Fuente: https://ramdron.com/trucos/bateria-baja/
