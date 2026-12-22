# Seguridad, baterías y reglas

## Lista antes del primer vuelo real

Todo se configura y se prueba **sin hélices**; las hélices van al final.

1. Los sticks mueven la barra correcta en la pestaña Receptor de Betaflight.
2. El armado va en un switch, no en un stick.
3. El **failsafe** está probado: armado y sin hélices, al apagar el control los motores se detienen.
4. Sabe **desarmar sin pensarlo**. Que lo practique diez veces.
5. Beeper y modo tortuga configurados.
6. Baterías cargadas y sin inflar.
7. Gafas en el mismo canal que el dron, y VTX **con antena**.
8. Hélices en el sentido correcto y apretadas.
9. Lugar abierto, sin gente ni animales, y un **observador**: con gafas no se ve alrededor.

Si pierde el video o el control: baja el acelerador y desarma. Mejor un choque controlado.

## Baterías LiPo

| Voltaje por celda | Cómo se mide | Qué es |
|---|---|---|
| 4.2 V | En reposo | Llena (LiHV: 4.35 V, solo si la batería lo dice) |
| 3.8 V | En reposo | Para guardarla (storage) |
| 3.5 V | En vuelo, lo que marcan las gafas | Ve regresando |
| 3.3 V | En vuelo, lo que marcan las gafas | Aterriza ya |
| Menos de 3.0 V | En reposo | Casi siempre dañada. Si el cargador la rechaza, está inflada o una celda marca 0 V, a reciclar. Nunca la fuerces: [qué revisar](fallas/bateria-muy-baja.md) |

En vuelo el voltaje se hunde al acelerar y en reposo sube. Para saber si aterrizó a tiempo: unos minutos después, en reposo, debe
quedar arriba de 3.5 V por celda.

- Carga **con alguien presente**, sobre algo que no arda, en el modo y número de celdas correctos.
- A 1C salvo que la etiqueta permita más: una de 1500 mAh se carga a 1.5 A.
- No la dejes llena más de uno o dos días, ni en el carro al sol.
- **Inflada, golpeada, perforada o caliente:** no se carga ni se vuela. Aparte, lejos de lo que arde, y a un punto de
  reciclaje de baterías.
- **Si echa humo o fuego:** aléjate, saca a la gente, no respires el humo y llama a emergencias si no está controlado. No
  intentes salvar el dron.
- **En avión:** las LiPo sueltas van en **equipaje de mano**, nunca documentadas, y con las terminales cubiertas. La regla de
  la FAA, parecida en casi todo el mundo, es hasta **100 Wh por batería**; de 101 a 160 Wh, con permiso de la aerolínea.
  Wh = voltaje × Ah: una 1S de 300 mAh tiene como 1 Wh y una 6S de 1300 mAh, unos 29 Wh. La aerolínea puede poner un
  límite de piezas: que lo confirme antes.

## Reglas para volar

Esto es orientación, no asesoría legal, y **cambia según el país**. Pregunta el país si no lo sabes, no supongas México, y
manda a la página de la autoridad de aviación. Si puedes buscar en internet, verifica la regla de hoy.

- **México (AFAC, NOM-107-SCT3-2019):** registro para drones de más de 250 g, de día, con línea de vista, a menos de unos
  120 m de altura y lejos de aeropuertos. Al volar con gafas, con observador al lado.
- **Colombia (Aerocivil):** rige el RAC 100, que reemplazó a reglas anteriores. La prensa cita obligaciones desde los 200 g;
  un 5 pulgadas lo rebasa. Que confirme el registro en la página de la Aerocivil.
- **Otros países:** casi todos piden algo parecido (registro según peso, altura máxima, línea de vista u observador, lejos
  de aeropuertos y de gente), pero los números cambian.

En todos lados: nunca sobre personas ni carros, respeta la privacidad y pide permiso en propiedad privada.

## Primera conexión de un dron recién armado o reparado

Sin hélices y con un **smoke stopper** (corta la corriente si hay un corto). Si no tiene uno, que revise con un multímetro
que no haya continuidad entre positivo y negativo antes de conectar la batería.
