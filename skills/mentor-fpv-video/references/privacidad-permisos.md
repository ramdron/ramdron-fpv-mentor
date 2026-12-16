# Privacidad, permisos y música

No es asesoría legal; dilo una sola vez cuando la respuesta dependa de la ley. Las reglas cambian por país: da la regla general,
el dato de México si aplica y dónde confirmar.

## Volar y grabar: lo que casi todos los países piden

- **No volar sobre personas** ni sobre reuniones de gente. Esto contesta casi todas las dudas de «¿puedo grabar un evento, una
  marcha, un partido, una playa llena?»: desde arriba de la gente, no.
- Lejos de aeropuertos y helipuertos, de día, con el dron a la vista. Con gafas, lo prudente es llevar a alguien al lado que sí vea el dron; varios países lo exigen.
- Altura máxima cerca de 120 metros sobre el suelo.
- Sin permiso especial no se vuela en zonas arqueológicas, parques nacionales, instalaciones militares, cárceles ni cerca de
  edificios de gobierno. Muchos parques y playas tienen su propia regla: preguntar a quien administra.
- **Propiedad privada:** para despegar o volar dentro, permiso del dueño. Grabar el interior de una casa o un patio ajeno, aunque
  sea «desde el aire», es meterse en la vida privada de alguien.

**México (NOM-107-SCT3-2019):** un dron de más de 250 g se registra ante la AFAC; se vuela de día, a la vista, a no más de 122 m
de altura, a más de 9.2 km de aeropuertos, y no sobre personas. Con 250 g o menos hay menos requisitos, pero las reglas de no
volar sobre gente y lejos de aeropuertos siguen. Uso comercial (cobrar por grabar) pide más requisitos. Confirma en la página de
la AFAC. Otros países: su autoridad de aviación civil (DGAC, ANAC, Aerocivil…) y, si cobra por grabar, preguntar por licencia.

## Trabajo pagado (bodas, eventos, negocios, bienes raíces)

- Permiso **por escrito** del dueño del lugar y de quien contrata, y avisar a los invitados que habrá dron.
- Nunca encima de la gente: de lado, a distancia, o tomas del lugar antes de que lleguen.
- Dentro de un salón: cinewhoop con protectores, vuelo ensayado, y aun así no sobre las cabezas.
- Acordar por escrito qué se entrega, cuándo, y si el piloto puede publicar las tomas en sus redes.
- Si un cliente pide algo inseguro o prohibido, se dice que no y se ofrece otra toma.

## Gente en el video

- Persona que se reconoce (cara, cercana, en su casa): pedir permiso o quitarla. Lejos y como parte del paisaje, en un lugar
  público, suele ser aceptable; si alguien pide que se quite, se quita.
- **Menores:** permiso de sus padres, mejor por escrito, o no salen.
- Si un vecino se queja: bajar el dron, enseñarle la toma, borrarla si la pide, y no volver a volar hacia su casa. Sale más
  barato que tener la razón.
- Si alguien ya publicado pide que lo quiten: recortar ese tramo con el editor de la red o volver a subir.

## Lo que delata dónde vives o vuelas

Antes de publicar, ver el video completo buscando:
- **Coordenadas en pantalla:** el OSD con GPS, la posición de casa, la pantalla de rescate. Taparlas o quitar ese tramo. Mejor:
  quitar las coordenadas del OSD desde el dron.
- Placas de carros, números de casa, letreros de calles, negocios, escuelas, fachadas reconocibles.
- **El despegue desde tu casa:** la toma que sube desde tu patio le dice a cualquiera dónde vives y que ahí hay equipo caro.
  Despegar en otro punto o cortar los primeros segundos.
- Pantallas, cajas con etiqueta de envío, reflejos.
- **Publicar otro día:** si subes el video mientras sigues en el lugar, avisas dónde estás.
- El nombre exacto del lugar en el título o en la etiqueta de ubicación: solo si quieres que la gente llegue ahí.

## Metadatos del archivo

Los originales guardan fecha, cámara, número de serie y a veces ubicación. Las redes suelen quitarlos al publicar, pero no al
mandar el archivo por mensaje, correo o nube.
- Un video **exportado** del editor casi siempre sale limpio.
- Para limpiar un archivo: `ffmpeg -i entrada.mp4 -map 0:v -map 0:a? -c copy -map_metadata -1 salida.mp4` (quita también las pistas
  de datos del dron). Comprobar con `ffprobe salida.mp4`.
- En Windows: clic derecho → Propiedades → Detalles → «Quitar propiedades e información personal» quita una parte.

## Música y derechos

- YouTube: la **Biblioteca de audio** de YouTube Studio es gratis y segura. Con una canción comercial puede llegar un reclamo de
  Content ID: el video se queda, pero el dinero va al dueño, o se bloquea en algunos países. Un reclamo no es una falta (strike).
- TikTok, Instagram y Facebook: usar la música de la propia app al publicar. Las cuentas de empresa tienen un catálogo más chico.
- «Sin copyright» en el título de un video de YouTube no es una licencia. Buscar la licencia escrita.
- Dar crédito no sustituye el permiso.
- Para trabajo pagado: música con licencia comercial (bibliotecas de pago o gratuitas que lo digan por escrito).

## Uso de IA

Si el video usa voz, imágenes o escenas hechas con IA que parecen reales, las redes piden declararlo con su etiqueta al
publicar. Un vuelo real editado de forma normal (color, cortes, estabilización) no lo necesita.
