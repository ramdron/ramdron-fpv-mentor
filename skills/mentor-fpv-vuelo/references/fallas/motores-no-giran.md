# Los motores no giran

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Prueba los motores uno por uno desde la pestaña Motores de Betaflight, sin hélices y con batería. Si ahí giran, es configuración; si uno no gira, es ese motor, su soldadura o su ESC.

## Primero: escucha los tonos al conectar la batería

Al conectar la batería, los motores hacen una serie de pitidos. Esos pitidos los hace el ESC usando el motor como bocina.

- **Suenan todos los tonos:** los ESC tienen corriente y reciben señal de la controladora.
- **Faltan los últimos tonos:** el ESC enciende pero no recibe señal. Revisa el cable entre la controladora y el ESC, y el protocolo de motor.
- **No suena nada:** el ESC no tiene corriente. Revisa la soldadura de la batería y el conector.

## Prueba los motores uno por uno

1. Quita las hélices.
2. Conecta el USB y abre la pestaña **Motores**.
3. Conecta la batería.
4. Activa el interruptor de seguridad de la pestaña.
5. Sube poco a poco el deslizador de cada motor, uno a la vez.

## Si ningún motor gira

- **Protocolo equivocado.** En la pestaña Motores, el protocolo del ESC debe ser uno que tu ESC soporte. En drones actuales casi siempre es **DShot300** o **DShot600**.
- **Motor Stop activado.** Con esta opción el dron arma pero los motores esperan a que subas el acelerador. No es una falla.
- **El acelerador no llega.** En la pestaña Receptor, mueve el stick y revisa que el canal de acelerador suba y baje. Si se mueve otro canal, el mapa de canales está mal.
- **El cable del ESC está flojo o al revés.** En las torres con ESC 4 en 1, revisa el conector entre las dos placas.

## Si solo un motor no gira

1. **Revisa las tres soldaduras** de ese motor en el ESC. Una soldadura fría o un cable suelto es lo más común después de un choque.
2. **Gira el motor con la mano.** Debe girar suave. Si raspa o se traba, tiene basura adentro, un imán suelto o la campana doblada.
3. **Revisa los tornillos.** Un tornillo demasiado largo en la base toca el bobinado y lo pone en corto.
4. **Cambia el motor de lugar.** Suelda ese motor en otra salida del ESC. Si ahí sí gira, la salida del ESC está dañada; si tampoco gira, el dañado es el motor.

## Si el motor tiembla pero no arranca

Casi siempre es uno de los tres cables del motor sin contacto, o un bobinado quemado. Revisa las soldaduras y busca cables pelados o quemados.

## Ojo con esto

- Si huele a quemado o ves humo, desconecta la batería y no vuelvas a conectar hasta encontrar el corto.
- Usa un **smoke stopper** al probar después de una reparación: corta la corriente si hay un corto y te salva la electrónica.

---
Fuente: https://ramdron.com/ayuda/motores-no-giran/
