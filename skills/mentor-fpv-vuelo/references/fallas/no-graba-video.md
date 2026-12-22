# Mi video no se grabó o no abre

**En corto:** Las gafas y el dron graban por separado, cada uno en su propia memoria. Si el archivo no abre, regresa la tarjeta al mismo equipo y enciéndelo, porque DJI intenta repararlo solo.

## Quién graba qué

| Equipo | Dónde guarda |
|---|---|
| **DJI O4 Air Unit** (la chica) | Memoria interna de 23 GB. No lleva tarjeta |
| **DJI O4 Air Unit Pro** | 4 GB internos y microSD de hasta 512 GB |
| **DJI Goggles 3** | Graban lo que ves en la pantalla, a 1080p, en su propia microSD |
| **Gafas analógicas** | El DVR guarda en la tarjeta de las gafas |

Si buscas en las gafas lo que grabó el dron, no va a estar ahí.

## No se grabó nada

1. **Revisa el botón.** En DJI puedes activar que grabe solo al armar: **Settings → Camera → Advanced Camera Settings**. Si está apagado, tienes que grabar a mano.
2. **¿Se llenó?** Con la memoria llena, deja de grabar.
3. **¿Se calentó?** Si la unidad pasa del límite de temperatura, detiene la grabación. En tierra, espera con el modo de baja potencia activado: [qué es ese modo](dji-low-power.md).
4. **¿Aviso de tarjeta lenta?** Prueba con una de la lista de DJI. Son **U3, A2 y V30**. No basta con que diga U3.

En las gafas DJI hay otra causa: si se pierde la señal, su grabación también se corta. La del dron no depende de eso.

## El archivo no abre

Suele pasar por **quitar la batería antes de detener la grabación**.

1. No formatees la tarjeta.
2. Regrésala al **mismo equipo** que grabó.
3. Enciéndelo y dale un momento. El manual de la O3 dice que intenta recuperar el archivo solo.

¿No funcionó? Prueba con [el rescate de videos](https://ramdron.com/apps/rescate/).

## El video salió en pedazos

Es normal. Con tarjetas en FAT32, cada archivo llega a unos **4 GB** y sigue en otro. Ponlos en orden en tu editor y no se nota el corte.

## DVR analógico

La mayoría pide tarjeta en **FAT32** y de **32 GB o menos**. ¿Se graba en blanco y negro aunque tú lo viste a color? Mira [el video analógico salta](video-analogico-salta.md).

## Ojo con esto

- **Formatear borra todo.** Copia primero tus videos.
- Formatea la tarjeta desde el menú del equipo que la va a usar.
- Haz una grabación de diez segundos y ábrela antes de un vuelo que te importe.

Fuentes: DJI, [especificaciones de la O4](https://www.dji.com/o4-air-unit/specs), [preguntas de la O4](https://www.dji.com/my/o4-air-unit/faq) y [preguntas de Goggles 3](https://www.dji.com/goggles-3/faq); [manual de la O3](https://www.manualsdir.com/manuals/857172/dji-o3-air-unit.html?page=12); Oscar Liang, [DJI O4 Pro](https://oscarliang.com/how-to-setup-dji-o4-pro/) y [tarjetas SD](https://oscarliang.com/sd-cards-fpv/).

---
Fuente: https://ramdron.com/ayuda/no-graba-video/
