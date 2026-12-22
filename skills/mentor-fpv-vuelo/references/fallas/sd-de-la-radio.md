# Mi radio no lee la tarjeta SD

**En corto:** La tarjeta debe estar en FAT32, no en exFAT, y de preferencia ser de 32 GB o menos. Copia primero las carpetas MODELS y RADIO, y después ponle el contenido de EdgeTX para tu radio.

Esto es para radios con **EdgeTX 2.5 o más nuevo**, como TX16S, Boxer, Pocket o Zorro.

## Antes que nada: haz una copia

Si la computadora todavía lee la tarjeta, **copia todo** a una carpeta con la fecha. Lo más importante:

- **MODELS:** tus modelos, uno por dron.
- **RADIO:** los ajustes de la radio.

También puedes hacerlo sin sacarla: conecta la radio por USB y elige **USB Storage (SD)**.

## Preparar una tarjeta nueva

1. Usa una de marca conocida, de **32 GB o menos**. Con 8 GB sobra.
2. Formatéala en **FAT32**. EdgeTX no lee **exFAT**, que es como vienen casi todas las de 64 GB en adelante.
3. Baja el contenido oficial para **el tamaño de pantalla de tu radio**, de la página de EdgeTX.
4. Descomprímelo y copia **lo que hay adentro** a la raíz de la tarjeta, no la carpeta completa.
5. Copia encima tus carpetas **MODELS** y **RADIO**.
6. Expulsa la tarjeta desde la computadora y ponla con la radio apagada.

| Radio | Archivo |
|---|---|
| Pocket, Boxer, Zorro, TX12 MKII | bw128x64 |
| TX16S y TX16S MKII | c480x272 |
| TX15 | c480x320 |
| TX16S MK3 | c800x480 |

La herramienta [Buddy](https://buddy.edgetx.org), de EdgeTX, hace casi todo esto por ti.

## Según lo que te diga la radio

- **No SD Card:** sácala y vuelve a meterla. Si sigue, revisa que sea FAT32 o prueba otra tarjeta. Las que vienen con la radio a veces fallan.
- **Storage Warning:** faltan archivos o se dañaron. Copia otra vez el contenido oficial.
- **Emergency Mode:** falta o se dañó el archivo de ajustes. Regresa tu carpeta **RADIO**.
- **No salen tus modelos:** revisa que estén en **MODELS** y no en la carpeta de borrados.

## Ojo con esto

- **Formatear borra todo.** Comprueba que tu copia abre antes de hacerlo, y revisa dos veces la letra de la unidad.
- Antes de volar, revisa en la radio **cada switch y las palancas**. Un modelo equivocado puede armar con otro switch.
- Haz una copia cada vez que vayas a actualizar.

Fuentes: EdgeTX, [contenido de la tarjeta](https://github.com/EdgeTX/edgetx-sdcard), [carpetas de la tarjeta](https://manual.edgetx.org/color-radios/radio-settings/sd-card) y [cómo actualizar](https://manual.edgetx.org/installing-and-updating-edgetx/update-from-an-earlier-version-of-edgetx-using-the-bootloader); RadioMaster, [copia y restauración](https://radiomasterrc.freshdesk.com/support/solutions/articles/64000248823-how-do-i-back-and-restore-my-sd-card-and-firmware-).

---
Fuente: https://ramdron.com/ayuda/sd-de-la-radio/
