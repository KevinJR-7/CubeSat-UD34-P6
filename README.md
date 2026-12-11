# CubeSat UD34 — Práctica 6

Repositorio del proyecto CubeSat UD34. Aquí se reúnen los proyectos de Altium, la documentación de las tarjetas EPS, OBC y cámara, los requisitos e interfaces del sistema, el modelo mecánico y los archivos disponibles para revisión y fabricación.

## Integrantes

| Pareja | Integrantes | Diseño de origen |
|---|---|---|
| G1 | Juan José Vásquez Urrutia, Jorge Andrés Urrea Franco | OBC + ADCS + COM con STM32U575 (P4–P5) |
| G2 | Luis Alberto Ardila Páez, Daniel Esteban Tirado Rojas | OBC con STM32H743 (P4–P5) |
| G3 | Juan Pablo González Blandón, Santiago Castaño Loaiza | OBC + ADCS con STM32H753 (P3–P4) |
| G4 | Kevin Jiménez Rincón, Manuel Velásquez | Cámara (P4) |

## Documentos del sistema

- [Requisitos unificados y matriz de verificación](02_Sistema/REQUISITOS_UD34.md)
- [Interfaces del stack PC/104](02_Sistema/INTERFACES_PC104.md): pinout de J1/J2 y contrato mecánico.
- [Plan de pruebas para la puesta en marcha](02_Sistema/PLAN_DE_PRUEBAS.md)
- Guías de esquemático: [EPS](03_Hardware/EPS/EPS_guia_esquematico.pdf) y [cámara](03_Hardware/CAM/CAM_guia_esquematico.pdf).

## Recorrido del CubeSat

Haz clic en la imagen para ver la grabación en YouTube:

[![Ver recorrido del CubeSat UD34](https://img.youtube.com/vi/U2MNJsOfqg4/hqdefault.jpg)](https://www.youtube.com/watch?v=U2MNJsOfqg4)

[Ver el video en YouTube](https://www.youtube.com/watch?v=U2MNJsOfqg4)

## Tarjetas electrónicas

- **EPS:** proyecto editable de Altium, esquemáticos, librerías, PCB y documentación disponible en `03_Hardware/EPS/`.
- **OBC:** la tarjeta definida como versión de trabajo/final es la PCB manual: [`PCB_manual.PcbDoc`](03_Hardware/OBC/PCB_manual.PcbDoc). El OutJob del proyecto quedó preparado para generar fabricación y verificación desde esa PCB.
- **Cámara:** esquemáticos en `03_Hardware/CAM/Esquematicos/` y PCB enrutada en `03_Hardware/CAM/PCB/CAM.PcbDoc`. Todavía no tiene DRC ni salidas de fabricación en el repositorio.

**Estado de fabricación de OBC:** los Gerber que actualmente están en `04_Fabricacion/OBC/GerberX2/` llevan el prefijo `PCB_automático2_` y pertenecen a la PCB automática; no deben usarse para fabricar la PCB manual. Las salidas de taladrado, pick-and-place y DRC con nombre `PCB_manual` sí están disponibles. Los Gerber de la manual aún requieren regeneración y revisión en Altium. También hay que confirmar que el PDF de Draftsman use `PCB_manual.PcbDoc` antes de liberarlo.

### Revisión de cada tarjeta

| Tarjeta | Proyecto | PCB | Commit de la PCB | DRC |
|---|---|---|---|---|
| PCB-1 EPS | `03_Hardware/EPS/UD34_EPS_PCB1.PrjPcb` | `UD34_EPS_PCB1.PcbDoc` | `9b8f0c9` | 23 avisos: 0 cortos, 0 sin enrutar ([reporte](07_Verificacion/EPS/UD34_EPS_PCB1.html)) |
| PCB-2 OBC | `03_Hardware/OBC/P6_CUBE_SAT_UD34.PrjPcb` | `PCB_manual.PcbDoc` | `9b8f0c9` | 2 avisos: islas de J3 ([reporte](07_Verificacion/OBC/PCB_manual.html)) |
| PCB-3 cámara | `03_Hardware/CAM/PCB/PCB_Camera.PrjPcb` | `CAM.PcbDoc` | `0513c86` | Pendiente |

### Cómo abrir los proyectos

Abre el `.PrjPcb` de cada tarjeta en Altium Designer. Las librerías asociadas están dentro de la carpeta de cada proyecto. El proyecto de la cámara apunta a los esquemáticos con rutas de otro equipo (`..\..\..\Public\Documents\Altium\PCB_Camera\`): si no los encuentra, agrégalos desde `03_Hardware/CAM/Esquematicos/`.

## Modelo mecánico

En `05_Mecanica/` está el modelo 3D en STEP.

- [Descargar modelo STEP](05_Mecanica/CubeSat_UD34_100mm_Rev3.step)
- [Ver video del recorrido en YouTube](https://www.youtube.com/watch?v=U2MNJsOfqg4)

El STEP se almacena mediante Git LFS.

## Organización del repositorio

- `02_Sistema/`: requisitos, interfaces y plan de pruebas.
- `03_Hardware/`: proyectos y esquemáticos de las tarjetas.
- `04_Fabricacion/`: BOM, archivos de taladrado, Gerber disponibles y planos.
- `05_Mecanica/`: modelo STEP y documentación mecánica.
- `06_Presupuestos_y_costos/`: BOM por tarjeta y [presupuesto consolidado para 1, 10, 100 y 1000 unidades](06_Presupuestos_y_costos/Presupuesto_CubeSatUD34_1_10_100_1000.xlsx). Los precios de componentes son estimados; faltan cotizaciones de fabricación y ensamble, así que el costo total está incompleto.
- `07_Verificacion/`: reportes de DRC y estado disponibles.

## Riesgos y pendientes

- **J1/J2 de la cámara:** en `CAM.PcbDoc` la huella del PC/104 no es la de la OBC y la EPS. El pin 1 coincide, pero la fila par queda corrida 5.08 mm. Hay que cambiar la huella antes de fabricar.
- **Salidas de fabricación incompletas:** los Gerber de la OBC son de la PCB automática; en `04_Fabricacion/EPS/Gerber/` solo están los reportes, sin archivos `.gbr`; la cámara no tiene paquete.
- **Margen de energía:** +11.7 % por órbita sin calefactor y +5.2 % con él, por debajo del 10 % pedido.
- **3V3_COM en el AX100:** la ventana es 3.30–3.40 V y el margen inferior depende de la resistencia de contacto del PC/104, que no está publicada. Se mide en banco.
- **Sensor de la cámara:** el MT9P031 está en fin de vida; hay que confirmar existencias.
- **Alturas:** el portapilas con las celdas supera los 10 mm de la cara superior de la EPS (excepción por confirmar en el modelo 3D).
- Pendientes de proveedor: ICD de la antena y los kill switches de ISISPACE, arranque de la rueda CW0017.

El detalle de cada punto, con su método de verificación y estado, está en la [matriz de verificación](02_Sistema/REQUISITOS_UD34.md#3-matriz-de-verificación).

## Video

La grabación está alojada en YouTube:  
https://www.youtube.com/watch?v=U2MNJsOfqg4
