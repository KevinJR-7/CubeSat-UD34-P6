# Plan de pruebas para la puesta en marcha

Secuencia propuesta para cuando se fabriquen las tarjetas. No se ha ejecutado. Cada paso se hace primero con cada tarjeta sola y después con el stack armado. Los puntos de medida son los pines del PC/104 (ver [`INTERFACES_PC104.md`](INTERFACES_PC104.md)) y los pads de los componentes, porque las tarjetas tienen pocos puntos de prueba dedicados.

## Instrumentos

- Fuente de laboratorio con límite de corriente (0–10 V, ≥ 3 A).
- Multímetro y medidor de resistencia baja (4 hilos para la caída en el conector).
- Osciloscopio de 2 canales, ≥ 100 MHz.
- Carga electrónica (≥ 2 A).
- Depurador SWD (ST-LINK) y adaptador USB-UART de 3.3 V.
- Adaptador USB-CAN o una segunda tarjeta como nodo del bus.
- Cámara térmica o termopar.
- Para la EPS: fuente que emule el panel (o simulador solar) y un paquete 2S con protección.

## 1. Inspección (sin energía)

- Revisión visual con lupa o microscopio: puentes de soldadura, componentes faltantes, polaridad de diodos, celdas y electrolíticos, orientación del pin 1 en los integrados.
- Comparar con el plano de ensamble del Draftsman y la BOM de cada tarjeta.
- Revisar J1/J2: que la huella sea la misma en las tres tarjetas y que los pines encajen sin forzar al apilar.

## 2. Cortos (sin energía)

Medir resistencia a GND en cada riel, en el PC/104:

| Riel | Pines | Tarjeta que lo genera |
|---|---|---|
| VBATT | J2.45–46 | PCB-1 |
| 3V3_OBC | J2.27–28 | PCB-1 |
| 3V3_COM | J2.1–2 | PCB-1 |
| 5V_PL | J2.25–26 | PCB-1 |
| VBAT_MTQ | J2.3–4 | PCB-1 |
| VBAT_RW | J2.5–6 | PCB-1 |

Se espera una lectura que sube con la carga de los condensadores, sin quedarse en pocos ohmios. Repetir en la PCB-2 y la PCB-3 en los mismos pines.

## 3. Encendido con corriente limitada

1. **PCB-1 sola**, sin celdas ni kill switches activados: fuente en la entrada del umbilical o de la batería con límite de 100 mA, subiendo la tensión despacio. Medir la corriente de reposo.
2. Antes de aplicar 9 V en la entrada de carga, leer por I2C el registro REG10 (VAC_OVP) del BQ25798 con el micro de la EPS, para confirmar su valor de arranque.
3. Comprobar que los inhibidores cortan: con los kill switches en posición de lanzamiento y con el RBF puesto, ningún riel debe tener tensión.
4. **PCB-2 y PCB-3 solas**: alimentar 3V3_OBC (PCB-2) y 5V_PL (PCB-3) desde la fuente, con 50 mA de límite al principio, y subir hasta el consumo esperado (PCB-3: 51 mA en espera).

## 4. Alimentaciones

| Medida | Dónde | Valor esperado |
|---|---|---|
| 3V3_OBC | J2.27 | 3.20–3.40 V |
| 3V3_COM en vacío y a 1.0 A (carga electrónica) | J2.1 y en los pines del AX100 | 3.30–3.40 V en el AX100 |
| 5V_PL a 0.5 A | J2.25 | 4.85–5.15 V |
| Rizado de los bucks | Salida de cada buck, sonda con resorte de tierra | Registrar |
| Disparo de cada eFuse | Carga electrónica subiendo hasta el límite | Corte y reintento automático |
| Temperatura del LDO de 3V3_COM a 1.0 A | Cámara térmica | Registrar la subida de la placa |
| Corte de VBAT_RW con batería baja | J2.5, bajando la tensión de la fuente | Corte en el umbral del divisor |

## 5. Interfaces y subsistemas

1. **Programación:** cargar firmware por SWD en cada micro a través del umbilical (OBC: J1.11–16; cámara: J1.47–51; EPS: J2.9–13).
2. **CAN:** medir 60 Ω entre CAN_H y CAN_L con el stack armado y sin energía (dos terminaciones de 120 Ω). Después, intercambio de tramas entre las tres tarjetas a 1 Mbit/s.
3. **Watchdog:** detener los pulsos de WDT_KICK (J1.5) y comprobar el reinicio de la OBC y el aviso en la EPS.
4. **Líneas de la cámara:** PL_RST_N (J1.8) mantiene la cámara en reset; PL_TRIG (J1.7) inicia una captura; PL_IRQ (J1.9) avisa cuando termina.
5. **Cámara:** lectura del sensor por I2C, captura de una ventana a la SRAM y escritura en la eMMC; medir la velocidad de escritura sostenida.
6. **ADCS:** lectura del magnetómetro, la IMU, los sensores de sol y los termistores; activar cada magnetorquer y la rueda, y medir la corriente de arranque de la rueda.
7. **Radio:** AX100 con antena de prueba o carga de 50 Ω y atenuador; medir la tensión en sus pines mientras transmite.
8. **Temporizadores:** simular la separación con los kill switches y cronometrar 30 min para el despliegue y 45 min para la radio.

## 6. Pruebas de sistema (futuras)

- Consumo por modo del stack completo, para contrastar el presupuesto de energía.
- Arranque desde los paneles con la batería desconectada.
- Ciclo térmico, vacío y vibración, cuando haya un modelo de calificación.
