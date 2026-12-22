# No sé qué motor ni qué KV comprar

**En corto:** Primero define la hélice, luego las celdas y al final el motor. Para 5 pulgadas en 6S, un 2207 o 2306 de 1700 a 2100 KV. En 4S, de 2300 a 2700. Si solo cambias uno, cómpralo igual a los otros tres.

## Qué dicen los números

En un motor **2207 1900KV**:

- **22** es el ancho del estator, en milímetros. Es la parte con el alambre.
- **07** es su altura.
- **1900KV** son las vueltas por minuto por cada volt, **sin hélice**.

Estator más grande, más fuerza para mover una hélice grande. También más peso.

## Con qué empezar

| Hélice | Batería | Motor | KV |
|---|---|---|---|
| **Tinywhoop 65 mm** | 1S | 0702 o 0802 | 23000 a 30000 |
| **Tinywhoop 75 mm** | 1S | 1002 o 1102 | 20000 a 23000 |
| **3 pulgadas** | 4S | 1404 o 1505 | 3000 a 4200 |
| **5 pulgadas** | 4S | 2207 o 2306 | 2300 a 2700 |
| **5 pulgadas** | 6S | 2207 o 2306 | 1700 a 2100 |
| **7 pulgadas, larga distancia** | 6S | 2806 o 2809 | 980 a 1300 |

Son rangos de Oscar Liang para hélices de tres palas, en vuelo normal o freestyle. Un dron ultraligero o de carreras usa otros.

## En qué orden escogerlo

1. **Tu frame** dice la hélice más grande que cabe.
2. **Tu batería** dice las celdas: [4S o 6S](4s-o-6s.md).
3. Con eso, busca el tamaño y el KV en la tabla.
4. **Los tornillos.** Mide la separación en el brazo. En 5 pulgadas suele ser de 16 mm, y en 7, de 19.
5. **Tu ESC** debe aguantar los amperes que pide el motor con **tu hélice**. Eso viene en la tabla de pruebas del fabricante.
6. **El empuje.** Suma el de los cuatro: por lo menos el **doble** de lo que pesa tu dron con batería. Para freestyle vas a querer bastante más.

## Por qué más KV no es mejor

Con el mismo voltaje y la misma hélice, un KV más alto gira más rápido, pide más corriente y se calienta más. La batería se acaba antes.

Por eso un motor de 2400 KV pensado para 4S es mala idea con 6S. La cuenta rápida:

**KV para 6S = KV de 4S × 4 ÷ 6.** Uno de 2400 en 4S equivale a uno de 1600 en 6S.

## Si solo vas a cambiar uno

Compra **el mismo modelo y el mismo KV** que los otros tres. Si ya no lo venden, cambia los cuatro. Antes, confirma que de verdad es el motor: [cómo saber si se quemó](un-motor-quema.md).

## Ojo con esto

- La tabla es un punto de partida. Manda la hoja del fabricante para tu hélice y tus celdas.
- Después del primer vuelo corto, desconecta y toca los motores. Si no puedes dejar el dedo, algo está mal: [vibran o se calientan](vibra.md).
- La tabla de Oscar Liang cambia con el tiempo. Los datos son de diciembre de 2026.

Fuentes: Oscar Liang, [tabla de motores, hélices y baterías](https://oscarliang.com/table-prop-motor-lipo-weight/), [guía de motores](https://oscarliang.com/motors/) y [6S en drones FPV](https://oscarliang.com/6s-mini-quad-racing-drone/); IntoFPV, [qué KV para 5 pulgadas](https://intofpv.com/t-confusion-on-motor-kv-matching-for-5-freestyle-quad) (foro).

---
Fuente: https://ramdron.com/ayuda/elegir-motor/
