# No aparece el Wi-Fi de mi receptor

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Si antes le guardaste el Wi-Fi de tu casa, ya no crea su propia red, se conecta a tu módem. Con tu celular en esa misma red, abre elrs_rx.local en el navegador.

## Primero: mira la luz del receptor

| La luz | Qué quiere decir |
|---|---|
| **Parpadea rápido** (o verde que sube y baja) | Ya está en modo Wi-Fi. Sigue los pasos |
| **Parpadea lento** | Todavía espera a tu control |
| **Fija** | No es Wi-Fi: está en modo de carga o falló al actualizar |

## Si parpadea rápido

1. **Prueba en el Wi-Fi de tu casa.** Conecta ahí tu celular o computadora y abre `http://elrs_rx.local`.
2. **¿No abre?** Apaga un momento tu módem o aléjate de él, y reinicia el dron. El receptor vuelve a crear su red.
3. **Acércate.** Pega el dron a tu celular: su Wi-Fi alcanza muy poco.
4. **Usa 2.4 GHz.** El receptor no trabaja en 5 GHz. Revisa que tu computadora busque redes de 2.4.

Cuando salga **ExpressLRS RX**, la contraseña es `expresslrs` y la página es `10.0.0.1`.

## Si parpadea lento

Apaga tu control, desconecta el dron y vuelve a conectarlo. Espera **un minuto completo** sin prender el control.

## Si se queda fija

- **¿Pasó al actualizar?** Aquí está cómo revivirlo: [ya no responde](actualizar-elrs.md).
- **¿Es nuevo o lo acabas de soldar?** Desconecta sus cables RX y TX de la controladora y préndelo. Si así ya parpadea, pásalo a otro puerto.
- **Revisa el botón BOOT.** El termo muy apretado puede dejarlo presionado.

## Ojo con esto

- Al esperar con la batería puesta, ponle un **ventilador** al transmisor de video.
- Cuando diga **Success**, no desconectes todavía. Espera a que la luz vuelva a parpadear lento.

Fuentes: ExpressLRS, [cómo actualizar un receptor](https://www.expresslrs.org/quick-start/receivers/updating/) y [solución de problemas](https://www.expresslrs.org/quick-start/troubleshooting/).

---
Fuente: https://ramdron.com/ayuda/elrs-wifi-no-aparece/
