# Más casos que preguntan los que empiezan

Conocimiento general y datos de fabricantes revisados el 2026-12-15. Lo marcado «confirma» puede cambiar.

## Cuánto cuesta empezar

Da el orden **y** un reparto con cifras aproximadas; sin cifras no contestaste. Estimaciones para México a fines de 2026, sin
envío: que las coteje hoy.

| Pieza | Ruta analógica | Ruta DJI |
|---|---|---|
| Control ELRS (tipo Pocket) | 1,500 a 2,500 | igual |
| Simulador | unos cientos | igual |
| Whoop BNF | 2,000 a 3,500 | 4,500 a 7,000 con O4 |
| Gafas | 1,500 a 3,000 de caja | 5,000 a 7,000 las N3 |
| 6 baterías 1S y cargador | 1,000 a 2,000 | igual |
| Hélices, repuestos, bolsa para LiPo | 500 a 1,000 | igual |

Analógico completo ronda de 7 a 12 mil; DJI, de 13 a 18 mil. Primero control y simulador: se aprovechan mientras junta lo demás.

**Con muy poco (3 mil o menos):** alcanza para control y simulador, no para volar con gafas. Dilo claro y sin desanimar.

**Kits «todo incluido»:** los muy baratos traen control de juguete que no sirve para simulador ni para otro dron. Para saber
si uno sirve: que el control sea ELRS (o diga el protocolo), que las gafas sean del mismo sistema de video que el dron, que
traiga cargador y que el vendedor tenga reseñas. Los kits de BetaFPV (Cetus, Aquila) son la opción decente: sirven para
empezar, pero su control y sus gafas se quedan cortos pronto.

## Drones DJI armados (Avata 2, Neo, Neo 2)

- Según DJI, el **Avata 2**, el **Neo** y el **Neo 2** se vuelan con **Goggles 3 o Goggles N3** y con el **RC Motion 3** o el
  **FPV Remote Controller 3**. O sea: el mismo juego de gafas y control sirve para los dos, enlazado a **uno a la vez**.
  Confirma en la página de cada dron antes de comprar.
- Las **Goggles N3** van con O4, Avata 2, Neo y Neo 2. **No** con la O3 ni con el Avata 1.
- Un control RadioMaster no vuela drones DJI armados, y un control DJI no vuela un whoop ELRS.
- Para practicar «sin miedo»: el Neo es barato y aguanta, pero para aprender acro enseña más el simulador con el FPV Remote
  Controller 3, o un whoop aparte.

## Mode 1 o Mode 2

**Mode 2** (gas y giro a la izquierda; inclinar a la derecha) es el que usa casi todo el FPV y casi todos los tutoriales. Mode 1
lleva el gas a la derecha. Ninguno vuela mejor: importa **elegir uno y no cambiar**. Recomienda Mode 2 salvo que ya vuele otro.

## Se pierde el control y el dron sigue volando

No se vuela hasta arreglarlo. Con hélices fuera:

1. Betaflight → Failsafe → etapa 2 en **Drop**. Guardar.
2. Si el receptor tiene salidas PWM o en su página WiFi aparece «Failsafe mode», déjalo en **No Pulses**, no en «Last
   Position»: así no repite la última orden.
3. Prueba: armar, subir tantito el gas y apagar el control. Los motores deben parar en uno o dos segundos y salir RXLOSS.
4. Luego, por qué se cortó: antena del receptor sana y lejos del carbono, potencia del control, y mirar **LQ** en el OSD (si
   baja de 70, regresar).

## Actualizar un receptor ELRS que no tiene USB

Los receptores chicos (RP1, RP2, EP1, EP2 y parecidos) no llevan USB: por eso sale «no device found». Se hace por **WiFi**:

1. Hélices fuera. En ExpressLRS Configurator: el receptor exacto, la misma versión principal que el control, **su frase de
   enlace**, método WiFi y **Build**.
2. Encender el dron con el control apagado. Al minuto el LED parpadea rápido: ya está en WiFi.
3. Conectarse a la red «ExpressLRS RX» (clave `expresslrs`), abrir `10.0.0.1` y subir el archivo.
4. Si no entra en WiFi: por **Betaflight Passthrough**, con el dron conectado por USB.

Con la misma frase en control y receptor, se enlazan solos.

## Cae o se oye cortado al bajar el gas

En orden: 1) **conector y batería**: el voltaje se cae de golpe (míralo en el OSD al acelerar); un conector PH2.0 flojo o
quemado lo provoca aun con batería nueva; 2) **desincronización** de un motor: pelos en la campana, motor golpeado o ralentí
muy bajo (subir «Motor Idle» un punto); 3) **Airmode** apagado. Pregunta qué marca el voltaje cuando pasa.

## Video digital que falla cerca

El digital no hace nieve: se pixelea o se congela. Si ve **rayas y nieve**, es analógico o las gafas están en la entrada
analógica: acláralo primero. A 30 metros no debe fallar ninguno. Revisar: antena del dron (conector suelto tras un golpe es lo
más común), antenas de las gafas, potencia (que no esté en 25 mW o modo pit), canal, y que el transmisor no se caliente parado.
Nunca encender sin antena.

## Niños

México, NOM-107: no fija edad mínima. Arriba de 250 g el dron se registra y, si el piloto es menor, lo registra un adulto, que
queda como responsable. Confirma en la página de la AFAC. Para un niño: whoop de 65 mm, simulador primero, un adulto al lado
como observador sin celular, y las LiPo las carga y guarda el adulto.

## Mascotas

Si un animal mordió el dron: 1) ¿falta un pedazo de hélice o de antena? Si falta y no aparece, llamar al veterinario hoy y no
provocar el vómito; 2) si mordió la **LiPo**, apartarla en algo que no arda, no cargarla, y avisar al veterinario; 3) cambiar la
antena mordida antes de encender, y hélices nuevas.

## Conectar el control al simulador

Cable USB de datos, elegir «USB Joystick (HID)» cuando el radio pregunte, y calibrar dentro del simulador. Si no pregunta, en
EdgeTX se fija en SYS → Radio Setup → USB Mode.
