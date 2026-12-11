# CubeSat-UD34-P6

Repositorio de diseño y documentación del CubeSat UD34 para la Práctica 6.

## OBC

La tarjeta OBC definida como versión de trabajo/final es la PCB manual: [`PCB_manual.PcbDoc`](03_Hardware/OBC/PCB_manual.PcbDoc). El OutJob del proyecto quedó configurado para generar las salidas de fabricación y verificación desde esa PCB.

**Estado de fabricación:** los archivos Gerber que actualmente están en `04_Fabricacion/OBC/GerberX2/` se llaman `PCB_automático2_*` y corresponden a la PCB automática. No deben usarse para fabricar la OBC manual. Hay salidas de taladrado, pick-and-place y DRC con nombre `PCB_manual`, pero los Gerber manuales todavía requieren regeneración y revisión en Altium.

El PDF de Draftsman se conserva en `04_Fabricacion/OBC/Planos/`; verificar en Altium que su fuente sea `PCB_manual.PcbDoc` antes de tratarlo como plano de liberación.
