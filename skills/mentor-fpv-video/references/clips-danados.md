# Clips cortados o que no abren

## Por qué pasa

Casi siempre la grabación se cortó sin cerrarse: se acabó la batería, se desconectó tras un choque o se sacó la tarjeta. El
archivo tiene el video adentro, pero le falta el índice del final, y por eso ningún reproductor lo abre.

## Qué hacer, en orden

1. **No borres ni formatees nada.** Copia el archivo a la computadora y trabaja sobre la copia.
2. **Vuelve a meter la tarjeta (o conecta la unidad) y enciende el dron** un minuto. Algunas cámaras, entre ellas las DJI y las
   GoPro, intentan reparar solas el último archivo al encender.
3. **Prueba con VLC.** Si lo abre aunque sea sin poder adelantar, el contenido está bien: se puede convertir a un archivo nuevo.
4. **Repararlo con un archivo bueno de la misma cámara.** Los programas de reparación toman la «receta» de un clip sano grabado
   con la **misma cámara y los mismos ajustes** (mejor, del mismo día) y reconstruyen el índice del roto. Herramientas gratuitas
   conocidas: `untrunc` y sus variantes, y `recover_mp4`. Hay servicios de pago; antes de pagar, que muestren una vista previa.
5. **Comprueba el resultado:** velo completo. Un clip reparado puede traer tramos con franjas verdes o cuadros rotos; esos tramos
   se recortan.

## Qué sí y qué no se rescata

| Caso | Se rescata |
|---|---|
| Archivo grande que no abre | Casi siempre, completo o casi |
| Archivo de 0 bytes | No |
| Archivo que solo trae audio | No |
| Tarjeta formateada o archivo borrado | A veces, con programas de recuperación (PhotoRec), si no se ha vuelto a grabar encima |

- En un caso medido con 22 clips cortados de varias cámaras se recuperaron 17.
- El sonido puede perderse en la reparación. En FPV casi nunca importa.
- Si la reparación conserva las pistas de datos del dron, Gyroflow todavía puede estabilizar el clip; si no, queda sin estabilizar.

## Para que no vuelva a pasar

- **Detén la grabación antes de desconectar la batería.** Es la causa número uno.
- Aterriza con margen: si la batería se desploma, la cámara se apaga sin guardar.
- Tarjeta rápida (V30 o U3), de marca conocida, y formatearla **en la cámara** de vez en cuando.
- Graba varios clips cortos en vez de uno larguísimo: si uno se daña, se pierde menos.
- Después de un choque fuerte, deja el dron encendido unos segundos para que termine de guardar, si es seguro acercarse.
