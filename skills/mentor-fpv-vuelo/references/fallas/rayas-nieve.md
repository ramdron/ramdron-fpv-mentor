# Mi video tiene rayas o nieve

**En corto:** Rayas que cambian con el acelerador = ruido eléctrico (capacitor, tierras, alimentación de la cámara y el VTX). Nieve al alejarte o detrás de algo = antenas y potencia. Nieve aunque estés cerca = alguien más en tu canal o una antena dañada.

¿No ves nada de imagen? Eso es otra página: [no tengo video en las gafas](sin-video.md).

## Primero: cómo se ve la falla

| Lo que ves | Qué es | Dónde buscar |
|---|---|---|
| Rayas que **aumentan al acelerar** | Ruido eléctrico de los motores | Capacitor, tierras, alimentación |
| Nieve que **aumenta al alejarte** o detrás de árboles | Señal débil | Antenas, potencia, dónde te paras |
| Nieve o imagen encimada **aunque estés cerca** | Otro piloto en tu canal, o antena rota | Canal, antena |
| La imagen **se va un instante al acelerar fuerte** | El voltaje se cae de golpe | Batería, capacitor, alimentación |
| Bandas oscuras que **suben o bajan** despacio | La cámara contra la luz de focos | Ajuste de la cámara (50/60 Hz) |
| Imagen en blanco y negro o que rueda | Formato de video distinto (PAL/NTSC) | Igualar cámara, VTX, OSD y gafas |
| Imagen que **tiembla como gelatina** | Vibración, no señal | [Mi dron vibra](vibra.md) |

## Rayas al acelerar (ruido eléctrico)

1. **Capacitor.** Suelda un capacitor de bajo ESR en las terminales de la batería del ESC, del voltaje correcto para tus celdas. Muchos ESC lo traen en la caja y se queda sin poner.
2. **Alimentación limpia.** Alimenta la cámara y el VTX desde una salida regulada de la controladora (5 V, 9 V o 10 V según lo que pidan), no directo de la batería, si tu equipo lo permite.
3. **Una sola tierra.** Que cámara y VTX tomen la tierra del mismo punto que su señal. Dos caminos de tierra distintos meten ruido.
4. **Cables lejos del ruido.** Aleja el cable del video de los cables de los motores y de la batería.
5. **Último recurso:** un filtro LC en la alimentación del VTX o de la cámara.

## Nieve al alejarte (alcance)

1. **Antenas compatibles.** Las del dron y las de las gafas deben tener la misma polarización: RHCP con RHCP, o LHCP con LHCP. Si no coinciden, pierdes mucha señal.
2. **Antenas sanas.** Revisa que no estén dobladas, rotas o flojas. Un golpe en el conector basta.
3. **Potencia.** Con 25 mW el alcance es corto. Revisa en el menú del VTX que no se quedó en modo pit o en potencia baja.
4. **Dónde te paras.** No vueles detrás de árboles, paredes ni del cerro. Párate alto y con vista despejada hacia donde vuelas.
5. **Antena del dron.** Que apunte hacia afuera, no tapada por la batería ni por el frame.

## Nieve aunque estés cerca

- **Cambia de canal.** Si hay más pilotos, cada quien en su canal, lo más separados posible (por ejemplo los de Raceband): [qué canal usar](elegir-canal-video.md).
- **Revisa la antena del dron** y la de las gafas: una antena rota da nieve hasta de cerca.
- **No enciendas el dron en la mesa junto a otro** con el VTX en el mismo canal.

## Video digital: se ve cuadriculado o se congela

- **Cuadritos o borroso:** la señal está débil y el sistema bajó la calidad. Revisa antenas y dónde te paras, igual que en analógico.
- **Se congela:** vas en el límite del alcance o detrás de algo. Regresa por donde viniste.
- **Revisa la potencia y el ancho de banda** en el menú de tus gafas: algunos modos dan mejor imagen y menos alcance.

## Ojo con esto

- **Nunca enciendas el VTX sin antena.** Se puede quemar en segundos.
- Si la nieve aparece de repente después de un choque, casi siempre es la antena o su conector.

---
Fuente: https://ramdron.com/ayuda/rayas-nieve/
