# Mi control no enlaza

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Mira el LED del receptor. Si no queda fijo, el control y el receptor no están enlazados. Si queda fijo pero los sticks no se mueven en Betaflight, falta configurar el puerto del receptor.

## Primero: mira el LED del receptor

Estos son los estados de un receptor **ExpressLRS**, el sistema más común hoy:

| LED del receptor | Qué significa |
|---|---|
| Fijo | Enlazado con el control |
| Parpadeo lento | Encendido, buscando al control |
| Doble parpadeo | En modo de enlace (bind) |
| Triple parpadeo | Enlazado, pero el modelo no coincide (Model Match) |
| Parpadeo muy rápido | En modo WiFi |
| Apagado | Sin corriente: revisa el cableado |

Si usas otro sistema, revisa el manual de tu receptor: los parpadeos cambian.

## Si el LED no queda fijo: falla el enlace

1. **Misma frase de enlace.** En ExpressLRS, el control y el receptor se enlazan solos cuando tienen la misma *binding phrase*. Revisa que esté escrita idéntica en los dos.
2. **Misma versión principal.** Un módulo en versión 3 no enlaza con un receptor en versión 2, por ejemplo. Actualiza los dos a la misma.
3. **Misma frecuencia.** Un módulo de 2.4 GHz no enlaza con un receptor de 900 MHz.
4. **Modelo correcto en el control.** Revisa que el modelo seleccionado use el módulo de radio correcto, interno o externo, y que esté encendido.
5. **Model Match.** Si está activado, el número de receptor del modelo debe coincidir con el que guardaste en el receptor.

## Si todo coincide y sigue sin enlazar: modo bind

1. Conecta y desconecta la batería del dron **tres veces** seguidas y déjala conectada la tercera.
2. El LED del receptor hace **doble parpadeo**: ya está en modo bind.
3. En el control, abre el menú **ExpressLRS** (script Lua) y elige **[Bind]**.
4. Cuando el LED queda **fijo**, ya están enlazados.

## Si el LED queda fijo pero los sticks no se mueven

El enlace por radio funciona; lo que falla es la comunicación entre el receptor y la controladora.

1. **Pestaña Puertos:** activa **Serial RX** en el UART donde soldaste el receptor. Guarda. En Betaflight 2026.12, elige ese puerto en la pestaña **Receptor**.
2. **Pestaña Receptor:** elige **Serial (via UART)** y el protocolo **CRSF**. Guarda.
3. **Revisa el cableado:** el cable TX del receptor va al pad RX de la controladora, y el RX del receptor al TX. Van cruzados.
4. **Revisa el voltaje:** casi todos los receptores se alimentan con 5 V.

## Si los sticks se mueven pero en el canal equivocado

En la pestaña **Receptor**, cambia el **mapa de canales**. Para ExpressLRS normalmente es **AETR1234**.

Revisa también que cada canal vaya de 1000 a 2000 y descanse en 1500.

## Ojo con esto

- Configura el **failsafe** antes de volar: apaga el control con el dron armado sin hélices y confirma que los motores se detienen.
- Cuida la antena del receptor. Si queda cortada o pegada al carbono, pierdes alcance aunque el enlace funcione en la mesa.

---
Fuente: https://ramdron.com/ayuda/no-enlaza/
