# No tengo video en las gafas

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Fíjate en qué ves. Nieve significa que no llega señal del transmisor; pantalla negra con letras del OSD significa que falla la cámara; imagen sin letras significa que falla el OSD.

## Primero: qué ves en las gafas

| Lo que ves | Qué falla | Dónde buscar |
|---|---|---|
| Nieve o estática | No llega señal del transmisor de video (VTX) | Canal, antena o VTX apagado |
| Pantalla negra **con** letras del OSD | La cámara | Cable de la cámara |
| Imagen **sin** letras del OSD | El OSD | Formato de video o cableado |
| Imagen con rayas que cambian con el acelerador | Ruido eléctrico | Capacitor y tierras |
| «Sin señal» en gafas digitales | Gafas y dron no están enlazados | Enlace y versiones de firmware |

## Video analógico

1. **Mismo canal en las dos partes.** Las gafas y el VTX deben estar en la misma banda y canal. Usa la búsqueda automática de las gafas para confirmar que el dron transmite.
2. **Revisa la antena del dron.** Debe estar bien enroscada o bien conectada. Un conector suelto después de un choque es muy común.
3. **Revisa si está en modo pit.** En modo pit el VTX transmite con potencia mínima y solo se ve a centímetros. Se sale desde el menú del OSD o con el switch que tengas asignado.
4. **Revisa que el VTX encienda.** Debe tener sus luces prendidas con la batería conectada. Si no enciende, revisa su cable de alimentación.
5. **Revisa la tabla del VTX.** Si en Betaflight no puedes cambiar canal ni potencia, falta cargar la **VTX Table** en la pestaña Transmisor de video.

## Video digital

1. **Enlaza de nuevo** las gafas con la unidad del dron siguiendo el procedimiento de tu sistema.
2. **Iguala las versiones.** Gafas y unidad de video deben tener firmware compatible. Si actualizaste una parte, actualiza la otra.
3. **Activa el equipo si es nuevo.** Algunos sistemas piden activación la primera vez antes de transmitir con toda la potencia.
4. **Revisa el cable.** El conector entre la cámara y la unidad de video es delicado y se zafa con los choques.

## Pantalla negra con OSD

La controladora funciona pero no le llega imagen de la cámara.

- Revisa el cable de la cámara en los dos extremos.
- Revisa que la cámara reciba el voltaje que pide.
- Si puedes, prueba con otra cámara para confirmar.

## Rayas o ruido al acelerar

- Suelda un **capacitor** en las terminales de la batería si tu dron no lo tiene.
- Revisa que la cámara y el VTX compartan la misma tierra.

¿Sí tienes imagen pero con rayas, nieve al alejarte o cuadritos? Está a detalle en [mi video tiene rayas o nieve](rayas-nieve.md).

## Ojo con esto

- **Nunca enciendas el VTX sin antena.** Se puede quemar en segundos.
- Deja que el VTX tenga aire. En la mesa, con potencia alta y sin viento, se sobrecalienta.

---
Fuente: https://ramdron.com/ayuda/sin-video/
