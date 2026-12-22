# Mi video analógico salta o se recorre

**En corto:** Pon el mismo formato, PAL o NTSC, en la cámara y en la pestaña OSD de Betaflight, y no lo dejes en Auto. Luego enciende primero el dron y después las gafas.

## Qué son PAL y NTSC

Son dos formatos de video analógico. Los dos sirven. **Lo que falla es mezclarlos.**

| | PAL | NTSC |
|---|---|---|
| Imagen | 720 × 576 | 720 × 480 |
| Cuadros por segundo | 25 | 30 |
| Renglones del OSD | 16 | 13 |

## Señales de que es esto

- La imagen se recorre: lo de la izquierda aparece a la derecha.
- Parpadea en negro y regresa sola.
- Falta la parte de abajo del OSD, o no sale.
- En las gafas se ve bien, pero el DVR graba en blanco y negro o sin OSD.

¿Lo que ves son **rayas o nieve**? Es otra falla: [rayas y nieve](rayas-nieve.md).

## Cómo arreglarlo

1. **Mira qué formato usa tu cámara.** Entra a su menú con el control que trae, o busca el modelo.
2. En Betaflight abre la pestaña **OSD** y busca **Video Format**. Elige el **mismo**, PAL o NTSC. **Auto** a veces adivina mal.
3. Guarda, y desconecta todo.
4. **Enciende primero el dron** y espera a que arranque el video. Después enciende las gafas, para que tomen el formato correcto.

¿No aparece la opción PAL o NTSC? Conecta primero la batería, **sin hélices**, y después el USB.

## Si sigue igual

- Prueba el dron **con otras gafas**. Si ahí se ve bien, el problema es de las tuyas o de su receptor.
- Prueba las gafas **con otro dron**.
- Si no hay imagen: [no veo video](sin-video.md). Si solo falta el OSD: [el OSD no sale](osd-no-sale.md).

## Ojo con esto

- No vueles si la imagen se va a ratos, aunque regrese sola. En esos segundos vas a ciegas.
- Mientras pruebas, el transmisor se calienta. Ponle un ventilador, déjalo en potencia baja y **siempre con antena**.

Fuentes: Betaflight, [pestaña OSD](https://betaflight.com/docs/wiki/app/osd-tab); Oscar Liang, [cámaras FPV, PAL y NTSC](https://oscarliang.com/best-fpv-camera-quadcopter/); IntoFPV, [imagen que se recorre](https://intofpv.com/t-video-sync-format-issue), [DVR y orden de encendido](https://intofpv.com/archive/index.php/thread-13119.html) y [opciones que no aparecen](https://intofpv.com/archive/index.php/thread-15473.html).

---
Fuente: https://ramdron.com/ayuda/video-analogico-salta/
