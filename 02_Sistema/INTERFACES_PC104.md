# Interfaces del stack PC/104 — CubeSat UD34

Contrato eléctrico y mecánico entre las tres tarjetas: PCB-1 EPS, PCB-2 OBC + ADCS + COM y PCB-3 cámara. El pinout sigue el CubeSat Kit Bus de Pumpkin (Motherboard Rev. E, pp. 13–16) y es el de la hoja `CONN.SchDoc` de la OBC (`03_Hardware/OBC/`). La EPS y la cámara deben coincidir pin a pin con esta tabla.

## Resumen por tarjeta

### PCB-1 EPS: lo que entrega

| Red | Pines | Condición |
|---|---|---|
| 3V3_OBC | J2.27–28 | Siempre encendido, ≤ 0.3 A. |
| 3V3_COM | J2.1–2 | Conmutado, 3.35 V (LDO TPS7A8300A con sensado en J2.1). Ventana del AX100: 3.30–3.40 V, ≤ 1.0 A. |
| 5V_PL | J2.25–26 | Conmutado, 5.0 V ±3 %. Llega a la PCB-3 pasando por la PCB-2. |
| VBAT_MTQ | J2.3–4 | Conmutado, 6.4–8.4 V, unos 2 A de pico. |
| VBAT_RW | J2.5–6 | Conmutado, 6.4–8.4 V. Se corta con batería baja. |
| VBATT | J2.45–46 | Batería 2S sin regular, 6.4–8.4 V. |

### PCB-1 EPS: lo que intercambia

| Red | Pines | Sentido y nivel |
|---|---|---|
| CAN_H / CAN_L | J1.1–2 | Bus de todas las tarjetas, 1 Mbit/s. Terminación de 120 Ω en la EPS. |
| WDT_KICK | J1.5 | PCB-2 → PCB-1, pulsos de vida del OBC. |
| EPS_IRQ_N | J1.6 | PCB-1 → PCB-2, colector abierto, activo en bajo. |
| EPS_SWDIO, EPS_SWCLK, EPS_NRST, EPS_TX, EPS_RX | J2.9–13 | Umbilical del micro de la EPS. |
| S0–S5 | J2.33–44 | Interruptores de separación y RBF. Pasan por todas las tarjetas. |

### PCB-3 cámara

| Red | Pines | Sentido y nivel |
|---|---|---|
| 5V_PL | J2.25–26 | Entrada de alimentación. Consumo máximo 477 mA al capturar, 51 mA en espera, 0 con el riel apagado. Capacidad de entrada 4 × 2.2 µF. |
| CAN_H / CAN_L | J1.1–2 | Terminación de 120 Ω en la cámara (extremo del bus). |
| PL_TRIG | J1.7 | PCB-2 → PCB-3, activo en alto. |
| PL_RST_N | J1.8 | PCB-2 → PCB-3, activo en bajo; con 100 kΩ a GND en la OBC la cámara queda en reset. |
| PL_IRQ | J1.9 | PCB-3 → PCB-2, activo en alto. |
| PL_SWDIO, PL_SWCLK, PL_NRST, PL_TX, PL_RX | J1.47–51 | Umbilical del micro de la cámara. Pasan por la PCB-2 sin llegar a su MCU. |

### PCB-2 OBC + ADCS + COM

Recibe 3V3_OBC, 3V3_COM, VBAT_MTQ y VBAT_RW; maneja CAN, WDT_KICK, EPS_IRQ_N y PL_TRIG/RST_N/IRQ; su umbilical está en J1.11–16. 5V_PL, VBATT, S0–S5 y los umbilicales de las otras dos tarjetas solo la atraviesan.

## Reglas para todas las tarjetas

- Todo pasa: los 104 pines atraviesan todas las tarjetas (conector stack-through). Los pares con el mismo nombre se unen con un puente corto en el layout.
- Una sola tierra en 8 pines: J1.3, 4, 10, 52 y J2.29–32 (AGND unida a DGND).
- Lógica de 3.3 V. EPS_IRQ_N es de colector abierto, activo en bajo.
- Tarjeta apagada: con 5V_PL cortado, la OBC deja PL_TRIG y PL_RST_N en bajo (100 kΩ a GND), así no alimenta la cámara por sus entradas. La cámara recibe PL_RST_N con un buffer de drenador abierto con Ioff (SN74LVC1G07) y PL_TRIG por 10 kΩ en serie. WDT_KICK también tiene 100 kΩ a GND: si la OBC está apagada, la EPS ve «sin pulsos».
- Corriente: 3 A por pin según Pumpkin (p. 3). Cada riel usa 2 pines.
- Terminación CAN de 120 Ω solo en los extremos: PCB-1 y PCB-3. En la PCB-2 queda sin montar.
- Orden del stack: antena, PCB-1, PCB-2, PCB-3, con la cámara hacia −Z.
- No usar los pines de función fija de Pumpkin (J1.17–46) sin acordarlo. Para señales nuevas quedan libres J2.7–8, J2.14–24 y J2.47–52.

## Contrato mecánico

| Dato | Valor |
|---|---|
| Contorno | 95.89 × 90.17 mm, 1.6 mm de espesor |
| Agujeros | Ø3.2 sin chapar en (5.08, 5.08), (5.08, 85.09), (90.81, 7.62), (90.81, 81.28); zona libre Ø6 mm |
| Conectores | 2 × Samtec ESQ-126-39-G-D (sin -001: esa versión tapa la posición 1, que aquí es CAN_H y 3V3_COM) |
| Huella de J1/J2 | La misma en las tres tarjetas: J1.1 en (83.19, 76.20), J1.2 en (85.73, 76.20), J2.1 en (88.27, 76.20) |
| Paso del stack | 15.24 mm; 13.64 mm libres entre tarjetas |
| Alturas | Cara superior ≤ 10 mm, inferior ≤ 3.5 mm. Excepción: el portapilas con las celdas en la cara superior de la EPS (ver requisitos, RQ-26) |
| Marco | Origen abajo a la izquierda, vista superior, J1/J2 en el borde +X, pin 1 arriba |

## Decisiones cerradas en la P6

- La EPS lleva su propio microcontrolador (STM32U535) en el bus CAN y maneja sus interruptores de carga. La OBC no tiene líneas de habilitación de rieles.
- S0–S5 pasan por el bus hasta la EPS.
- 5V_PL: la cámara consume como máximo 477 mA; el eFuse de la EPS limita entre 0.91 y 1.08 A.

## Lo que sigue abierto

- Dónde va el conector umbilical externo que recoge las líneas de depuración de las tres tarjetas.
- Si la rueda o el AX100 traen terminación CAN propia (no confirmado).
- Resistencia de contacto del ESQ-126: Samtec no la publica, y de ella depende el margen de 3V3_COM en el AX100.

## Pinout completo

### J1 (H1): CAN, señales de control y umbilicales

| Pin | Pin Pumpkin | Red | Tipo | Sentido | Nota |
|---|---|---|---|---|---|
| 1 | IO.23 | CAN_H | Bus CAN | Todas | Diferencial con CAN_L, 1 Mbit/s máx. del TCAN334. |
| 2 | IO.22 | CAN_L | Bus CAN | Todas | Pareja de CAN_H. GND al lado (J1.3 y J1.4). |
| 3 | IO.21 | GND | Tierra | — | Tierra junto a CAN_H. |
| 4 | IO.20 | GND | Tierra | — | Tierra junto a CAN_L. |
| 5 | IO.19 | WDT_KICK | OBC ↔ EPS | PCB-2 → PCB-1 | Pulsos de vida del OBC. 100 kΩ a GND en la PCB-2: sin OBC, la EPS ve «sin pulsos». |
| 6 | IO.18 | EPS_IRQ_N | OBC ↔ EPS | PCB-1 → PCB-2 | Aviso de la EPS, activo en bajo, colector abierto. 10 kΩ a 3V3_OBC en la PCB-2. |
| 7 | IO.17 | PL_TRIG | OBC ↔ PCB-3 | PCB-2 → PCB-3 | Disparo de captura, activo en alto. 100 kΩ a GND en la PCB-2. |
| 8 | IO.16 | PL_RST_N | OBC ↔ PCB-3 | PCB-2 → PCB-3 | Reset de la carga útil, activo en bajo. 100 kΩ a GND: queda en reset si el OBC no la maneja. |
| 9 | IO.15 | PL_IRQ | OBC ↔ PCB-3 | PCB-3 → PCB-2 | Aviso de la carga útil, activo en alto. 100 kΩ a GND en la PCB-2. |
| 10 | IO.14 | GND | Tierra | — |  |
| 11 | IO.13 | SWDIO | Umbilical | Umbilical ↔ PCB-2 | Depuración del OBC. |
| 12 | IO.12 | SWCLK | Umbilical | Umbilical → PCB-2 | Depuración del OBC. |
| 13 | IO.11 | SWO | Umbilical | PCB-2 → umbilical | Depuración del OBC. |
| 14 | IO.10 | NRST | Umbilical | Umbilical ↔ PCB-2 | Reset del OBC. |
| 15 | IO.9 | DBG_TX | Umbilical | PCB-2 → umbilical | UART de depuración del OBC. |
| 16 | IO.8 | DBG_RX | Umbilical | Umbilical → PCB-2 | UART de depuración del OBC. |
| 17 | IO.7 (URX1, MHX/USB) | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 18 | IO.6 (UTX1, MHX/USB) | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 19 | IO.5 (URX0) | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 20 | IO.4 (UTX0) | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 21 | IO.3 (SCK0, tarjeta SD) | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 22 | IO.2 (SDI0, tarjeta SD) | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 23 | IO.1 (SDO0, tarjeta SD) | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 24 | IO.0 (−CS_SD) | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 25 | −FAULT | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 26 | VREF0 | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 27 | SENSE | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 28 | VREF2 | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 29 | −RESET | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 30 | VREF1 | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 31 | OFF_VCC | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 32 | +5V_USB | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 33 | PWR_MHX | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 34 | −RST_MHX | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 35 | −CTS_MHX | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 36 | −RTS_MHX | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 37 | −DSR_MHX | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 38 | −DTR_MHX | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 39 | TXD_MHX | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 40 | RXD_MHX | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 41 | SDA_SYS | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 42 | VBACKUP | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 43 | SCL_SYS | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 44 | RSVD0 | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 45 | RSVD1 | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 46 | RSVD2 | — | Función fija de Pumpkin, sin uso | — | Reservado por Pumpkin; sin conectar (pasa). |
| 47 | USER0 | PL_SWDIO | Umbilical | Umbilical ↔ PCB-3 | Depuración de la carga útil. Pasa por la PCB-2. |
| 48 | USER1 | PL_SWCLK | Umbilical | Umbilical → PCB-3 |  |
| 49 | USER2 | PL_NRST | Umbilical | Umbilical ↔ PCB-3 |  |
| 50 | USER3 | PL_TX | Umbilical | PCB-3 → umbilical | UART de la carga útil. |
| 51 | USER4 | PL_RX | Umbilical | Umbilical → PCB-3 |  |
| 52 | USER5 | GND | Tierra | — |  |

### J2 (H2): rieles de potencia, tierras e inhibidores

| Pin | Pin Pumpkin | Red | Tipo | Sentido | Nota |
|---|---|---|---|---|---|
| 1 | IO.47 | 3V3_COM | Potencia | PCB-1 → PCB-2 | Conmutado. Radio AX100: ≤ 1.0 A (hoja de datos AX100, p. 11). |
| 2 | IO.46 | 3V3_COM | Potencia | PCB-1 → PCB-2 | Par del pin 1. |
| 3 | IO.45 | VBAT_MTQ | Potencia | PCB-1 → PCB-2 | Conmutado, 6.4–8.4 V. Tres magnetorquers: ≈ 0.65 A cada uno, unos 2 A de pico. |
| 4 | IO.44 | VBAT_MTQ | Potencia | PCB-1 → PCB-2 | Par del pin 3. |
| 5 | IO.43 | VBAT_RW | Potencia | PCB-1 → PCB-2 | Conmutado, 6.4–8.4 V. Rueda CW0017: 0.85 W de pico (arranque sin confirmar). Sale a J5 de la PCB-2. |
| 6 | IO.42 | VBAT_RW | Potencia | PCB-1 → PCB-2 | Par del pin 5. |
| 7 | IO.41 | — | Libre | — | Libre para una señal nueva. |
| 8 | IO.40 | — | Libre | — | Libre para una señal nueva. |
| 9 | IO.39 | EPS_SWDIO | Umbilical | Umbilical ↔ PCB-1 | Depuración del micro de la EPS. |
| 10 | IO.38 | EPS_SWCLK | Umbilical | Umbilical → PCB-1 |  |
| 11 | IO.37 | EPS_NRST | Umbilical | Umbilical ↔ PCB-1 |  |
| 12 | IO.36 | EPS_TX | Umbilical | PCB-1 → umbilical | UART de la EPS. |
| 13 | IO.35 | EPS_RX | Umbilical | Umbilical → PCB-1 |  |
| 14 | IO.34 | — | Libre | — | Libre para una señal nueva. |
| 15 | IO.33 | — | Libre | — | Libre para una señal nueva. |
| 16 | IO.32 | — | Libre | — | Libre para una señal nueva. |
| 17 | IO.31 | — | Libre | — | Libre para una señal nueva. |
| 18 | IO.30 | — | Libre | — | Libre para una señal nueva. |
| 19 | IO.29 | — | Libre | — | Libre para una señal nueva. |
| 20 | IO.28 | — | Libre | — | Libre para una señal nueva. |
| 21 | IO.27 | — | Libre | — | Libre para una señal nueva. |
| 22 | IO.26 | — | Libre | — | Libre para una señal nueva. |
| 23 | IO.25 | — | Libre | — | Libre para una señal nueva. |
| 24 | IO.24 | — | Libre | — | Libre para una señal nueva. |
| 25 | +5V_SYS | 5V_PL | Potencia | PCB-1 → PCB-3 | Conmutado. Pasa por la PCB-2. La PCB-3 consume hasta 477 mA al capturar. |
| 26 | +5V_SYS | 5V_PL | Potencia | PCB-1 → PCB-3 | Par del pin 25. |
| 27 | VCC_SYS | 3V3_OBC | Potencia | PCB-1 → PCB-2 | Siempre encendido, ≤ 0.3 A. |
| 28 | VCC_SYS | 3V3_OBC | Potencia | PCB-1 → PCB-2 | Par del pin 27. |
| 29 | DGND | GND | Tierra | — |  |
| 30 | DGND | GND | Tierra | — |  |
| 31 | AGND | GND | Tierra | — | Unida a DGND: una sola tierra. |
| 32 | DGND | GND | Tierra | — |  |
| 33 | S0 (RBF, NC) | S0 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 34 | S0 (RBF, NC) | S0 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 35 | S1 (separación, NC) | S1 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 36 | S1 (separación, NC) | S1 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 37 | S2 (RBF, NO) | S2 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 38 | S2 (RBF, NO) | S2 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 39 | S3 (separación, NO) | S3 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 40 | S3 (separación, NO) | S3 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 41 | S4 (RBF, común) | S4 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 42 | S4 (RBF, común) | S4 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 43 | S5 (separación, común) | S5 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 44 | S5 (separación, común) | S5 | Inhibidores | Estructura ↔ PCB-1 | Interruptor de la estructura o RBF. Pasa por las demás tarjetas. |
| 45 | VBATT | VBATT | Potencia | PCB-1 → bus | Batería 2S sin regular, 6.4–8.4 V. Pasa por la PCB-2. |
| 46 | VBATT | VBATT | Potencia | PCB-1 → bus | Par del pin 45. |
| 47 | USER6 | — | Libre | — | Libre para una señal nueva. |
| 48 | USER7 | — | Libre | — | Libre para una señal nueva. |
| 49 | USER8 | — | Libre | — | Libre para una señal nueva. |
| 50 | USER9 | — | Libre | — | Libre para una señal nueva. |
| 51 | USER10 | — | Libre | — | Libre para una señal nueva. |
| 52 | USER11 | — | Libre | — | Libre para una señal nueva. |

Fuentes: hoja `CONN.SchDoc` de la PCB-2; Pumpkin CubeSat Kit Motherboard Rev. E, pp. 3 y 13–16; hoja de datos GomSpace AX100, p. 11 (3V3_COM ≤ 1.0 A); plano Samtec ESQ. Las corrientes de VBAT_MTQ y VBAT_RW son las de los actuadores elegidos (EXA MT01 y CubeSpace CW0017).
