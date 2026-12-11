# Requisitos unificados del CubeSat UD34

Requisitos de la versión consolidada del CubeSat UD34 (Práctica 6), con tres tarjetas apiladas por PC/104: **PCB-1 EPS**, **PCB-2 OBC + ADCS + COM** y **PCB-3 cámara**. Se construyeron a partir de los requisitos de la Práctica 3 de dos parejas y de las decisiones tomadas al consolidar el diseño en la P6.

**Fuentes**
- **G1** (Vásquez–Urrea), Práctica 3: requisitos RF, RNF, RA y RN, y especificaciones ET-01 a ET-30.
- **G3** (González–Castaño), Práctica 3: requisitos RF-01 a RF-06, RNF-01 a RNF-04, RA-01 a RA-03, RN-01 y RN-02, y especificaciones ET-01 a ET-10.
- **P6**: decisiones de la consolidación. Contrato PC/104 en [`INTERFACES_PC104.md`](INTERFACES_PC104.md); diseño de la EPS (BQ25798, STM32U535, eFuses TPS2595x, LDO TPS7A8300A para 3V3_COM); cámara con STM32U5G7VJT6, MT9P031 y eMMC IS22TF08G; OBC STM32U575VIT6 con radio GomSpace AX100.

Cuando las fuentes no coinciden, manda la decisión vigente de la P6. Cada caso aparece en la columna «Origen» y se resume en la sección 2.

Métodos de verificación: **I** inspección, **A** análisis o cálculo, **D** demostración, **T** ensayo.

## 1. Requisitos

### Misión y carga útil

| ID | Requisito | Criterio de verificación | Tarjeta | Origen |
|---|---|---|---|---|
| RQ-01 | Adquirir imágenes de la misma escena en las bandas verde (560 nm), roja (665 nm), borde rojo (705 nm) e infrarrojo cercano (842 nm). | T: captura de un blanco conocido en cada banda y co-registro entre bandas. | PCB-3 | G1 RF-01, ET-01; G3 RF-01 |
| RQ-02 | GSD ≤ 50 m a 550 km (diseño: 40 m) y franja ≥ 90 km (diseño: 104 km). | A: GSD = h·p/f con p = 2.2 µm y f = 30 mm; T: MTF en banco. | PCB-3 + óptica | G1 RNF-01, ET-02, ET-05. G3 RF-06 pedía GSD de 20 m: no se adopta (ver 2.1) |
| RQ-03 | Leer cada franja del filtro sin pérdida de datos, por un bus paralelo con DMA, y guardarla antes de leer la siguiente. | I: DCMI conectado a pines con DMA; A: una ventana de 486 × 2592 px × 2 B = 2 519 424 B cabe en la SRAM contigua de 3008 KB. | PCB-3 | G3 RF-01, ET-01. Reemplaza G1 ET-08 (RAM externa ≥ 40 MB) |
| RQ-04 | Almacenamiento no volátil de imágenes ≥ 3.7 GB, soldado a la tarjeta. | I: eMMC IS22TF08G de 8 GB en pSLC. | PCB-3 | G1 RF-02, ET-09; G3 RNF-03 (≥ 1 GB) |
| RQ-05 | Conservar el estado y la configuración del sistema ante reinicios. | D: reinicio forzado con la configuración intacta. | PCB-2 (FRAM CY15B102Q) | G1 RNF-09 |
| RQ-06 | Ejecutar las capturas a una hora programada, con error de disparo ≤ 100 ms. | T: disparo por PL_TRIG contra la hora del RTC. | PCB-2 → PCB-3 | G1 RF-11, ET-24 |

### Comunicaciones

| ID | Requisito | Criterio de verificación | Tarjeta | Origen |
|---|---|---|---|---|
| RQ-07 | Enlace descendente en UHF 435–438 MHz a 9.6/19.2 kbit/s, suficiente para bajar en cada ciclo una región de 50 × 50 km sin pérdidas y una vista previa de la pasada. | A: presupuesto de datos (≈ 6.3 MB por ciclo de 5.5 días); T: BER en banco. | PCB-2 (AX100) | G1 RF-03, RNF-03, ET-11, ET-12. G3 RNF-04 (≥ 1 Mbit/s en banda S): no se adopta (ver 2.2) |
| RQ-08 | Recibir telecomandos autenticados en 435–438 MHz a ≥ 1.2 kbit/s. | D: se rechaza un comando con autenticación inválida. | PCB-2 | G1 RF-04, ET-13 |
| RQ-09 | Consumo del receptor UHF ≤ 0.2 W. | I: hoja de datos del AX100; T: consumo en recepción. | PCB-2 | G1 ET-18 |
| RQ-10 | Bus de datos entre tarjetas CAN a 1 Mbit/s con uso ≤ 50 %, terminado en los dos extremos del stack. | A: uso estimado; I: 120 Ω en PCB-1 y PCB-3, sin montar en PCB-2. | Todas | G1 ET-25, RNF-06. G3 IF-04/IF-05 (SPI e I2C entre tarjetas) se reemplazan por CAN |

### Actitud

| ID | Requisito | Criterio de verificación | Tarjeta | Origen |
|---|---|---|---|---|
| RQ-11 | Determinar la actitud con conocimiento ≤ 1°. | A: simulación con el ruido de los sensores (magnetómetro RM3100, IMU ISM330DHCX, 6 sensores de sol). | PCB-2 | G1 RF-05, ET-15 |
| RQ-12 | Reducir la velocidad angular de 10 °/s a < 0.5 °/s en ≤ 3 órbitas, con momento magnético ≥ 0.1 A·m² por eje. | A: simulación B-dot; T: bobina de Helmholtz. | PCB-2 (3 drivers de magnetorquer) | G1 RF-06, ET-16, ET-17 |
| RQ-13 | Error de apuntamiento a nadir ≤ 4° durante la captura. | A: simulación del ADCS con magnetorquers y una rueda. | PCB-2 (rueda por J5) | G1 RNF-07, ET-14. G3 RF-06 pedía < 0.1°: no se adopta (ver 2.1) |
| RQ-14 | No leer el magnetómetro mientras los magnetorquers están activos. | A: ventana de lectura después del decaimiento de la corriente; I: sleep de los drivers controlado por el MCU. | PCB-2 | G3 RF-03, ET-03 |

### Energía

| ID | Requisito | Criterio de verificación | Tarjeta | Origen |
|---|---|---|---|---|
| RQ-15 | Cargar una batería 2S Li-ion (6.4–8.4 V, ≥ 2.6 Ah) desde los paneles con MPPT. | I: BQ25798 en modo elevador con MPPT; T: simulador solar. | PCB-1 | G1 RF-07, ET-20, ET-29; G3 PCB-1 (MPPT, 2S1P) |
| RQ-16 | Entregar 3V3_OBC siempre encendido, ≤ 0.3 A. | I: buck de 3.296 V (3.3 V ±3 % en el peor caso). | PCB-1 | G1 ET-21; P6 |
| RQ-17 | Entregar 3V3_COM dentro de la ventana del AX100, 3.30–3.40 V, a 1.0 A. | A: LDO a 3.35 V ±1 % con sensado en J2.1: 3.3165–3.3835 V en el conector. | PCB-1 → PCB-2 | P6. G1 ET-21 (3.3 V ±3 %) no cabe en la ventana del AX100 |
| RQ-18 | Entregar 5V_PL de 5.0 V ±3 % con capacidad para el pico de la cámara. | A: buck a 4.984 V; eFuse con límite de 0.91–1.08 A frente a 477 mA máximos de la cámara. | PCB-1 → PCB-3 | G1 ET-21; P6 |
| RQ-19 | Conmutar cada carga con un interruptor con límite de corriente, disparo < 10 µs y reintento, y medir la corriente de ≥ 8 canales. | I: eFuses TPS2595x (disparo en 5 µs); A: 7 salidas ILM + IBUS e IBAT del BQ25798 = 9 corrientes. | PCB-1 | G1 ET-22, RF-08, RF-09. G3 RF-02 pedía que la OBC manejara los interruptores (ver 2.3) |
| RQ-20 | Balance de energía por órbita positivo, con margen ≥ 10 % en el peor ángulo β. | A: presupuesto de energía por modo. | Sistema | G1 RNF-04; G3 presupuesto de potencia |
| RQ-21 | Cortar los actuadores y pasar a bajo consumo con batería baja o en eclipse prolongado. | I: corte de VBAT_RW por divisor en el EN de su eFuse; firmware de modos en la EPS. | PCB-1 | G1 ET-20 (modo seguro bajo 6.5 V); G3 RF-04, ET-02 |
| RQ-22 | Recuperar la OBC de forma autónoma ante bloqueo de software o falla de energía. | T: se detienen los pulsos de WDT_KICK y la OBC se reinicia; arranque desde los paneles con la batería desconectada. | PCB-2 (TPS3431) + PCB-1 | G1 RF-09, RNF-09; G3 RF-05, ET-04 |

### Seguridad de lanzamiento (CDS)

| ID | Requisito | Criterio de verificación | Tarjeta | Origen |
|---|---|---|---|---|
| RQ-23 | Al menos 3 inhibidores independientes contra transmisión RF y 3 contra despliegue de la antena, más un pin RBF que corte toda la potencia. | I: kill switches en la batería (Q1) y en los paneles (Q2), eFuse abierto por defecto en 3V3_COM y en la antena, RBF en serie con KS1; T: continuidad de cada inhibidor. | PCB-1 | G1 RN-03, RN-04, RN-05, ET-27; G3 RN-02, ET-10 |
| RQ-24 | Esperar ≥ 30 min para desplegar la antena y ≥ 45 min para transmitir; reiniciar los temporizadores si cambia un kill switch. | T: cronometrar desde la liberación simulada de los interruptores. | PCB-1 (micro de la EPS) | G1 RF-10, RN-06, ET-28; G3 RN-01, ET-09 |
| RQ-25 | Proteger la batería contra sobrecarga, sobredescarga, sobrecorriente y desbalance de celdas. | I: S-8252 (4.250/2.500 V), BQ29209, fusible; T: ensayo de OV, UV, OC y balanceo. | PCB-1 | G1 RN-07 |

### Mecánica e integración

| ID | Requisito | Criterio de verificación | Tarjeta | Origen |
|---|---|---|---|---|
| RQ-26 | Tarjetas de 95.89 × 90.17 × 1.6 mm con los agujeros del contrato, paso de stack de 15.24 mm, cara superior ≤ 10 mm e inferior ≤ 3.5 mm; stack ≤ 98.4 mm dentro de la estructura 1U. | I: contorno y alturas en el modelo 3D; DRC de alturas. | Todas | G1 RN-01, ET-30; G3 RNF-02, ET-05 |
| RQ-27 | Masa ≤ 2.00 kg con margen de madurez y centro de masa a ±2 cm del centro geométrico. | A: presupuesto de masa; T: pesaje. | Sistema | G1 RNF-08, RN-02, ET-26; G3 RNF-01 |
| RQ-28 | Interconexión entre tarjetas por PC/104 (CubeSat Kit Bus de Pumpkin) con 2 × ESQ-126-39-G-D stack-through y el mismo pinout y huella en las tres tarjetas. | I: J1/J2 de cada esquemático y PCB contra el contrato, pin a pin. | Todas | P6 (G1 D-3). G3 usaba cabeceras genéricas: no se adopta |
| RQ-29 | Ninguna tarjeta debe alimentar a otra apagada por sus líneas de señal. | I: 100 kΩ a GND en las salidas de la OBC; buffer con Ioff en PL_RST_N y 10 kΩ en serie en PL_TRIG en la cámara. | PCB-2, PCB-3 | P6 |
| RQ-30 | Poder programar y depurar cada micro, y cargar la batería, con el satélite ensamblado. | I: umbilicales SWD + UART de las tres tarjetas en el PC/104 y conector umbilical en la EPS. | Todas | G1 RNF-10 |

### Ambiente

| ID | Requisito | Criterio de verificación | Tarjeta | Origen |
|---|---|---|---|---|
| RQ-31 | Operar entre −20 °C y +60 °C; cargar la batería solo entre 0 °C y 45 °C, con calefactor de 1 W que enciende a < 5 °C y apaga a > 10 °C. | A: rangos de las hojas de datos; T: cámara térmica. | Todas; carga y calefactor en PCB-1 | G1 RA-01, ET-23; G3 RA-02, ET-07 |
| RQ-32 | Funcionar en vacío disipando por conducción y sin componentes con electrolito líquido. | A: disipación de los componentes que más calientan. | Todas | G1 RA-02 |
| RQ-33 | Tolerar la dosis de la misión (≥ 30 krad) y protegerse contra latch-up. | A: datos de TID de los componentes; T: disparo de los limitadores. | Todas | G1 RA-03; G3 RA-01, ET-06 |
| RQ-34 | Soportar la vibración del lanzador (referencia GEVS, 14.1 Grms). | T: vibración aleatoria. | Todas | G1 RA-04 |
| RQ-35 | Materiales con TML ≤ 1.0 % y CVCM ≤ 0.1 %. | I: base de datos de desgasificación; T: horneado. | Todas | G1 RN-08; G3 RA-03, ET-08 |
| RQ-36 | Margen ≥ 50 % de memoria y CPU en los procesadores. | A: uso de memoria por tarea. | PCB-2, PCB-3 | G1 RNF-05 |

Quedan fuera de esta lista, porque no los resuelve el hardware de la P6: la coordinación de frecuencias ante la IARU y la UIT y el formato de trama sin cifrar (G1 RN-10), la reentrada en ≤ 25 años (G1 RN-11), el RTC activo durante el lanzamiento (G1 RN-09) y los imanes permanentes (G1 RN-12).

## 2. Diferencias entre las fuentes y decisión de la P6

### 2.1 Resolución y apuntamiento
G3 pedía GSD de 20 m y apuntamiento < 0.1° (RF-06); G1, 40 m y ≤ 4°. Con 20 m la franja baja a 52 km y el apuntamiento necesario a ≤ 1.7°, lo que exige tres ruedas que no caben en el presupuesto de energía (G1, revisión de coherencia). La cámara de la P6 usa el MT9P031 (5 MP, 2.2 µm) con f = 30 mm: 40 m y 104 km de franja, con un error de apuntamiento admisible de 4°. **Se adopta G1.**

### 2.2 Enlace descendente
G3 pedía ≥ 1 Mbit/s en banda S para bajar 320 Mbit por pasada. La P6 usa el transceptor AX100 en UHF (9.6/19.2 kbit/s), que es el que está en la PCB-2; con unos 16 min de contacto al día se bajan ≈ 1.15 MB/día. El producto se reduce a una región de interés y una vista previa por ciclo. **Se adopta G1.** Un enlace en banda S no cabe en el volumen ni en la energía de la tarjeta.

### 2.3 Quién maneja los interruptores de carga
G3 (RF-02) asignaba los interruptores de carga a la OBC. En el contrato PC/104 la OBC solo tiene CAN, WDT_KICK y EPS_IRQ_N hacia la EPS. **Decisión P6:** la EPS lleva su propio micro (STM32U535) en el bus CAN y maneja sus eFuses; la OBC pide los cambios por CAN.

### 2.4 Memoria de imagen
G1 (ET-08) pedía ≥ 40 MB de RAM externa para guardar cuadros completos. La cámara de la P6 lee una ventana por franja del filtro (2 519 424 B) en la SRAM interna del STM32U5G7 y la escribe en la eMMC antes de leer la siguiente. **Se reemplaza ET-08 por RQ-03.** El costo es que esa SRAM queda con poco margen (ver RQ-36 en la matriz).

### 2.5 Sensor y receptor de imagen
G1 proponía un sensor MIPI CSI-2 y la cámara de la P4 usaba 4 × IMX900 con una FPGA CrossLink-NX. Ninguno de los micros de las OBC recibe MIPI. **Decisión P6:** un MT9P031 con salida paralela leído por el DCMI del STM32U5G7. El sensor está en fin de vida (ver riesgos).

### 2.6 Riel de la radio
G1 (ET-21) fijaba 3.3 V ±3 % para todos los rieles de 3.3 V, pero el AX100 solo admite 3.30–3.40 V. Ningún buck TPS62130A cumple esa ventana con su tolerancia. **Decisión P6:** 3V3_COM sale de un LDO TPS7A8300A a 3.35 V con sensado en J2.1 (RQ-17).

### 2.7 Almacenamiento
G1 pedía ≥ 3.7 GB y G3 ≥ 1 GB. La cámara de la P4 usaba 3 microSD. **Decisión P6:** eMMC soldada de 8 GB, por vibración (RQ-04, RQ-34).

## 3. Matriz de verificación

Estado al 11/12/2026. Nada se ha fabricado ni probado en placa: lo que dice «verificado por diseño» se comprobó en esquemático, PCB, hojas de datos o cálculo.

| Requisito | Método y evidencia | Resultado | Acción pendiente y responsable |
|---|---|---|---|
| RQ-01 Bandas | I: filtro de 4 franjas sobre un sensor mono; respuesta NIR leída en la curva del sensor a color (12–20 % de eficiencia cuántica cerca de 842 nm). | Pendiente de ensayo | Confirmar la respuesta NIR del sensor mono y medir con blanco espectral. Equipo PCB-3. |
| RQ-02 GSD y franja | A: 550 km × 2.2 µm / 30 mm = 40 m; 2592 px × 40 m = 104 km. | Verificado por diseño | MTF en banco con la óptica real. Equipo PCB-3. |
| RQ-03 Lectura por franja | A: 2 519 424 B por ventana frente a 3008 KB de SRAM contigua; I: DCMI en pines con DMA (tabla de pines del STM32U5G7). | Verificado por diseño | Comprobar que el esquemático del repositorio sigue la asignación de pines propuesta; medir la escritura sostenida de la eMMC a 52 MHz (la hoja solo da HS200/HS400). Equipo PCB-3. |
| RQ-04 Almacenamiento | I: IS22TF08G de 8 GB en el esquemático de la cámara. | Verificado por diseño | — |
| RQ-05 Configuración persistente | I: FRAM CY15B102Q en la PCB-2. | Verificado por diseño | Ensayo de reinicio con firmware. Equipo PCB-2. |
| RQ-06 Hora de disparo | I: PL_TRIG de la OBC a la cámara por el PC/104. | Pendiente de ensayo | Medir el retardo con firmware. Equipos PCB-2 y PCB-3. |
| RQ-07 Enlace descendente | A: presupuesto de datos de la P3 (183 MB por pasada frente a 1.15 MB/día; producto reducido a ROI + vista previa). | Verificado por diseño | BER en banco con atenuador. Equipo PCB-2. |
| RQ-08 Telecomandos | — (firmware). | Pendiente de ensayo | Implementar la autenticación. Equipo PCB-2. |
| RQ-09 Receptor ≤ 0.2 W | I: AX100, 55 mA a 3.3 V en recepción (hoja de datos). | Verificado por diseño | — |
| RQ-10 CAN | I: TCAN334 en las tres tarjetas; 120 Ω en PCB-1 y PCB-3, sin montar en PCB-2. A: uso estimado de 4.3 %. | Verificado por diseño | Confirmar si el AX100 o la rueda traen terminación propia. Equipo PCB-2. |
| RQ-11 Conocimiento de actitud | I: sensores en el esquemático de la PCB-2. | Pendiente de ensayo | Simulación del estimador. Equipo PCB-2. |
| RQ-12 Detumbling | I: 3 drivers con límite de duty para los MT01. | Pendiente de ensayo | Simulación B-dot y Helmholtz. Equipo PCB-2. |
| RQ-13 Apuntamiento | I: rueda CW0017 por J5 y magnetorquers. | Pendiente de ensayo | Simulación del lazo. Equipo PCB-2. |
| RQ-14 Inhibir MTQ al leer | I: sleep de los drivers controlado por el MCU. | Pendiente de ensayo | Medir el decaimiento con osciloscopio. Equipo PCB-2. |
| RQ-15 Carga MPPT 2S | I: BQ25798 con VREG = 8.30 V y referencias de la hoja de datos. | Verificado por diseño | Leer REG10 (VAC_OVP) en banco antes de aplicar 9 V sin firmware. Equipo PCB-1. |
| RQ-16 3V3_OBC | A: divisor al 0.1 %, 3.296 V, dentro de ±3 % en el peor caso. | Verificado por diseño | Medir con carga. Equipo PCB-1. |
| RQ-17 3V3_COM | A: 3.3165–3.3835 V en J2. Margen en el AX100: +16.5 mV arriba; abajo, lo que va después de J2 debe sumar ≤ 16.5 mΩ a 1.0 A. Samtec no publica la resistencia de contacto. | Pendiente de ensayo | Medir la tensión en el AX100 transmitiendo a 1.0 A; revisar la temperatura del LDO (hasta 1.84 W en el peor caso). Equipo PCB-1. |
| RQ-18 5V_PL | A: 4.984 V; límite del eFuse 0.91–1.08 A frente a 477 mA máximos (suma de máximos de las hojas de datos). | Verificado por diseño | Medir el pico real de la cámara. Equipos PCB-1 y PCB-3. |
| RQ-19 Protección y medición por canal | I: 7 eFuses con disparo en 5 µs y reintento; A: 9 corrientes (7 ILM + IBUS + IBAT). Precisión de ILM ±10 % a 1 A, sin caracterizar debajo de 0.5 A. | Verificado por diseño | Ruteo corto de ILM lejos de los bucks; ensayo de sobrecorriente. Equipo PCB-1. |
| RQ-20 Margen de energía | A: +11.7 % por órbita sin calefactor; +5.2 % con el calefactor encendido. | **Incumplido** con calefactor | Decidir en equipo si se acepta o se alimenta el LDO de 3V3_COM desde un buck de 3.8 V (recupera ≈ 0.09 W en recepción). Equipo PCB-1. |
| RQ-21 Bajo consumo | I: divisor en el EN del eFuse de VBAT_RW. | Pendiente de ensayo | Firmware de modos de la EPS. Equipo PCB-1. |
| RQ-22 Recuperación autónoma | I: watchdog TPS3431 en la PCB-2; WDT_KICK con 100 kΩ a GND. | Pendiente de ensayo | Arranque con la batería desconectada. Equipos PCB-1 y PCB-2. |
| RQ-23 Inhibidores y RBF | I: Q1 (batería) y Q2 (paneles) controlados por los kill switches; eFuses de 3V3_COM y antena abiertos por defecto; RBF en serie con KS1. | Verificado por diseño | Confirmar con el ICD de ISISPACE el tipo de contacto (NC/NO) de los kill switches y el pinout de la antena. Equipo PCB-1. |
| RQ-24 Temporizadores | — (firmware del micro de la EPS). | Pendiente de ensayo | Implementar y cronometrar. Equipo PCB-1. |
| RQ-25 Protección de batería | I: S-8252, BQ29209 y fusible en el esquemático. | Verificado por diseño | Ensayo de OV/UV/OC con fuente. Equipo PCB-1. |
| RQ-26 Mecánica | I: DRC de alturas de la EPS y de la OBC sin violaciones. El portapilas Keystone 1043 con celdas mide ≈ 20.5–21.5 mm en la cara superior de la EPS, por encima de los 10 mm del contrato; la regla de altura del DRC lo excluye. Según el diseño de la EPS, con las celdas queda una holgura de 7.82 mm dentro de la estructura 1U. | Incumplido en la PCB-1, excepción aceptada | Confirmarlo en el modelo 3D con las celdas montadas. Equipo de mecánica. |
| RQ-27 Masa | A: 1228 g con margen, de la P3; no se recalculó con las tarjetas finales. | Pendiente de ensayo | Recalcular con las BOM finales. Equipo de mecánica. |
| RQ-28 PC/104 | I: J1/J2 de la EPS y de la OBC contra el contrato (104 pines) y misma huella en las dos PCB. En `CAM.PcbDoc` (commit `0513c86`), J1/J2 usan otra huella: el pin 1 coincide, pero la fila par queda corrida 5.08 mm. | **Incumplido** en la PCB-3 | Cambiar la huella de J1/J2 de la cámara por la de la OBC y repetir el DRC antes de fabricar. Equipo PCB-3. |
| RQ-29 Tarjeta apagada | I: pull-downs en la OBC; SN74LVC1G07 en PL_RST_N y 10 kΩ en PL_TRIG en la guía de la cámara. | Verificado por diseño | Comprobar que el esquemático de la cámara del repositorio los incluye. Equipo PCB-3. |
| RQ-30 Umbilicales | I: SWD + UART de las tres tarjetas en el PC/104; conector umbilical en la EPS. | Verificado por diseño | Definir dónde va el conector externo. Equipo de mecánica. |
| RQ-31 Temperatura | I: corte de carga por hardware a +0.46…+44.93 °C (red TS del BQ25798); comparador del calefactor a 5.0/10.0 °C. | Verificado por diseño | Ensayo en cámara fría. Equipo PCB-1. |
| RQ-32 Vacío | I: sin electrolíticos. A: el LDO de 3V3_COM disipa hasta 1.84 W; con el ciclo real de transmisión la placa sube ≈ 16 °C. | Pendiente de ensayo | Análisis térmico del LDO en transmisión continua. Equipo PCB-1. |
| RQ-33 Radiación | A: eFuses como protección contra latch-up. Sin datos de TID de los componentes COTS. | Pendiente de ensayo | Buscar datos de TID de los integrados principales. Todos. |
| RQ-34 Vibración | I: almacenamiento soldado (eMMC) en lugar de microSD. | Pendiente de ensayo | Ensayo de vibración. Todos. |
| RQ-35 Desgasificación | — | Pendiente de ensayo | Revisar materiales en la base de datos de la NASA. Todos. |
| RQ-36 Margen de memoria | A: en la cámara, una ventana ocupa 2 519 424 B de 3 080 192 B de SRAM contigua (82 %): margen de 18 %. | **Incumplido** en la PCB-3 | Aceptar la desviación justificada o reducir la ventana. Equipo PCB-3. |

### Verificación de las PCB (DRC)

| Tarjeta | Evidencia | Resultado |
|---|---|---|
| PCB-1 EPS | [`07_Verificacion/EPS/UD34_EPS_PCB1.html`](../07_Verificacion/EPS/UD34_EPS_PCB1.html), 11/12/2026: 23 violaciones (7 serigrafía contra máscara, 12 serigrafía contra serigrafía, 4 de borde); 0 cortos, 0 redes sin enrutar. | Verificado por diseño, con avisos de serigrafía y borde por cerrar |
| PCB-2 OBC | [`07_Verificacion/OBC/PCB_manual.html`](../07_Verificacion/OBC/PCB_manual.html), 11/12/2026: 2 violaciones (redes sin enrutar: islas de J3, justificadas en la P5). | Verificado por diseño |
| PCB-3 cámara | Sin reporte de DRC en el repositorio. | Pendiente |
