# Blackbox no guarda mis vuelos

**En corto:** En la pestaña Blackbox revisa dos cosas, dónde se guarda y cuánto espacio queda. Si la memoria está llena, no graba nada más. Copia tus registros, bórrala y vuelve a volar.

Blackbox es el registro del vuelo: giroscopio, palancas y motores. Sirve para encontrar vibraciones y ajustar los PID.

## 1. Dónde se guarda

En la pestaña **Blackbox** elige lo que tu controladora sí tiene:

- **Onboard Flash:** un chip de memoria en la placa.
- **SD Card:** una ranura para microSD.
- **Serial:** un grabador aparte, conectado a un puerto.

Si dice que no hay chip, busca una ranura de microSD. Guarda con **Save and Reboot**.

## 2. Si la memoria está llena

Es la causa más común. Un chip de 16 MB guarda entre **5 y 10 minutos**. Cuando se llena, deja de grabar.

1. Copia los registros a la computadora.
2. Pulsa **Erase flash** y espera a que termine.
3. Revisa que el espacio usado haya bajado.

## 3. Si dice que borró, pero sigue llena

Hay una falla reportada en noviembre de 2026. Si el dispositivo guardado **no** es **Onboard Flash**, el borrado se ignora y no aparece ningún error. Elige **Onboard Flash**, guarda y borra otra vez.

## 4. Si usas microSD

- Debe ser de **32 GB o menos** y estar en **FAT32** o FAT16. Las SDXC, de 64 GB en adelante, no funcionan.
- Betaflight llena como máximo **4 GB**. Después deja de grabar hasta que borres o formatees.
- Métela **antes** de conectar la batería.
- La primera vez tarda unos segundos en prepararla.

## 5. Si solo graba a ratos

En la pestaña **Modes**, mira si **Blackbox** tiene un switch. Si lo tiene, solo graba con el switch activado.

Recuerda que empieza **al armar** y termina al desarmar. Mover los motores desde la computadora no cuenta.

## Para que te alcance la memoria

- Graba a **1 kHz**. Es suficiente para ajustar los PID. Usa 2 kHz solo para revisar filtros.
- Quita de la lista lo que no vas a usar, como GPS o barómetro.

## Ojo con esto

- **Espera unos segundos** entre desarmar y quitar la batería, para que termine de guardar. Con microSD, mínimo 5 antes de sacarla.
- Borrar no tiene regreso. Copia primero.
- Quita las hélices cuando conectes el dron a la computadora con batería.

Fuentes: Betaflight, [Blackbox](https://betaflight.com/docs/wiki/guides/current/Black-Box-logging-and-usage) y [reporte del borrado](https://github.com/betaflight/betaflight/issues/16103); Oscar Liang, [cómo usar Blackbox](https://oscarliang.com/blackbox/).

---
Fuente: https://ramdron.com/ayuda/blackbox-no-graba/
