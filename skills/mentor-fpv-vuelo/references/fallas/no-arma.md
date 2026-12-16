# Mi dron no arma

**Antes de probar si arma:** quita las hélices. Si arma, los motores giran.

**En corto:** Betaflight bloquea el armado por seguridad y te muestra el motivo. Lo más común es que el dron siga conectado por USB, que el acelerador no esté hasta abajo o que el control no esté enlazado.

## Primero: lee el motivo

Betaflight no arma cuando detecta algo inseguro, y siempre guarda la razón. La puedes ver en tres lugares:

1. **En tus gafas:** activa el elemento **Warnings** en la pestaña OSD. Al intentar armar aparece el motivo en pantalla.
2. **En Betaflight Configurator:** en la pestaña **Configuración** (Setup) busca **Arming Disable Flags**.
3. **En la línea de comandos:** abre la pestaña CLI, escribe `status` y revisa la última línea.

## Los motivos más comunes

| Lo que dice | Qué significa | Qué hacer |
|---|---|---|
| `MSP` | El dron está conectado al Configurator | Pulsa **Desconectar** en el Configurator (quitar el cable no siempre lo limpia) y prueba con batería |
| `THROTTLE` | El acelerador no está hasta abajo | Baja el stick por completo; si sigue, revisa los límites del canal en la pestaña Receptor |
| `RXLOSS` o `BADRX` | No llega señal del control | Enciende el control y revisa el enlace: [mi control no enlaza](no-enlaza.md) |
| `ARMSW` | El switch de armado ya estaba activado al encender | Baja el switch y vuelve a subirlo |
| `ANGLE` | El dron está muy inclinado | Ponlo en una superficie plana |
| `CALIB` | El giroscopio se está calibrando | Deja el dron quieto unos segundos después de conectar la batería |
| `NOPREARM` | Tienes un switch de pre-armado configurado | Activa primero el switch de pre-armado |
| `GPS` | Faltan satélites y tienes GPS Rescue activo | Espera a que el GPS fije satélites a cielo abierto |
| `RPMFILTER` | El DShot bidireccional no responde | Revisa que tus ESC lo soporten y que el firmware del ESC esté actualizado |
| `FAILSAFE` | El dron entró en failsafe | Recupera la señal y baja el switch de armado |

¿Te salió otro? Están todos en [¿Qué significa este letrero?](../letreros.md).

## Si no aparece ningún motivo

- Revisa en la pestaña **Modos** que **ARM** tenga un rango asignado y que la barrita amarilla entre en él al mover tu switch.
- Revisa en la pestaña **Receptor** que los canales se muevan al mover los sticks. Si no se mueven, el problema es el enlace con el control.

## Ojo con esto

- No desactives los bloqueos de armado para «salir del paso». Están para que el dron no arranque en tu mano.
- Si el dron arma pero los motores no giran, el problema es otro: [los motores no giran](motores-no-giran.md).

---
Fuente: https://ramdron.com/ayuda/no-arma/
