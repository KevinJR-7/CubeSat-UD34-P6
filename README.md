# CubeSat UD34 — Práctica 6

Repositorio del proyecto CubeSat UD34. Aquí se reúnen los proyectos de Altium, la documentación de las tarjetas EPS y OBC, el modelo mecánico y los archivos disponibles para revisión y fabricación.

## Recorrido del CubeSat

Haz clic en la imagen para ver la grabación en YouTube:

[![Ver recorrido del CubeSat UD34](https://img.youtube.com/vi/U2MNJsOfqg4/hqdefault.jpg)](https://www.youtube.com/watch?v=U2MNJsOfqg4)

[Ver el video en YouTube](https://www.youtube.com/watch?v=U2MNJsOfqg4)

## Tarjetas electrónicas

- **EPS:** proyecto editable de Altium, esquemáticos, librerías, PCB y documentación disponible en `03_Hardware/EPS/`.
- **OBC:** la tarjeta definida como versión de trabajo/final es la PCB manual: [`PCB_manual.PcbDoc`](03_Hardware/OBC/PCB_manual.PcbDoc). El OutJob del proyecto quedó preparado para generar fabricación y verificación desde esa PCB.
- **Cámara:** se incluyen los seis esquemáticos en `03_Hardware/CAM/Esquematicos/`. La PCB de cámara no está incluida en esta entrega.

**Estado de fabricación de OBC:** los Gerber que actualmente están en `04_Fabricacion/OBC/GerberX2/` llevan el prefijo `PCB_automático2_` y pertenecen a la PCB automática; no deben usarse para fabricar la PCB manual. Las salidas de taladrado, pick-and-place y DRC con nombre `PCB_manual` sí están disponibles. Los Gerber de la manual aún requieren regeneración y revisión en Altium. También hay que confirmar que el PDF de Draftsman use `PCB_manual.PcbDoc` antes de liberarlo.

Para abrir una tarjeta, abre su archivo `.PrjPcb` en Altium Designer. Las librerías asociadas están dentro de la carpeta de cada proyecto.

## Modelo mecánico

En `05_Mecanica/` está el modelo 3D en STEP.

- [Descargar modelo STEP](05_Mecanica/CubeSat_UD34_100mm_Rev3.step)
- [Ver video del recorrido en YouTube](https://www.youtube.com/watch?v=U2MNJsOfqg4)

El STEP se almacena mediante Git LFS.

## Organización del repositorio

- `01_Antecedentes/`: entregas y documentación previa de las prácticas.
- `02_Sistema/`: guía y documentación de la Práctica 6.
- `03_Hardware/`: proyectos y esquemáticos de las tarjetas.
- `04_Fabricacion/`: BOM, archivos de taladrado, Gerber disponibles y planos.
- `05_Mecanica/`: modelo STEP y documentación mecánica.
- `06_Presupuestos_y_costos/`: presupuestos y BOM por tarjeta.
- `07_Verificacion/`: reportes de DRC y estado disponibles.

## Video

La grabación está alojada en YouTube:  
https://www.youtube.com/watch?v=U2MNJsOfqg4
