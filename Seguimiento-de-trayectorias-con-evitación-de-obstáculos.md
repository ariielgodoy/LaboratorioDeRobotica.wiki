## Seguimiento de Trayectorias con Evitación de Obstáculos

Para implementar el seguimiento de trayectorias con evitación de obstáculos, empleamos una combinación de las técnicas estudiadas anteriormente: el **bloque Pure Pursuit** y el **diagrama de estados**.

### Combinación de Técnicas
- **Bloque Pure Pursuit**: Mantiene su función principal de calcular las velocidades lineales y angulares necesarias para que el robot siga una trayectoria predefinida utilizando waypoints.
- **Diagrama de Estados**: Actúa como un controlador dinámico que determina cómo el robot debe reaccionar ante diferentes situaciones del entorno, según la detección de obstáculos.

<div align="left">
  <img src="https://github.com/user-attachments/assets/1ea0f890-1a16-4a8a-9c29-50cb9dfb17c6" alt="Look up tables" width="1100">
</div>



### Función del Diagrama de Estados
El diagrama de estados desempeña un papel clave como controlador de alto nivel. Su objetivo es gestionar las diferentes situaciones que pueden surgir durante la navegación, tales como:
- **Obstáculo a la izquierda**: Realiza maniobras para evitarlo sin desviarse excesivamente de la trayectoria planificada.
- **Obstáculo a la derecha**: Ajusta la dirección para esquivarlo de forma segura.
- **Obstáculo al frente**: Modifica el rumbo para rodearlo y continuar el trayecto.

<div align="left">
  <img src="https://github.com/user-attachments/assets/7ba6b6f9-b1ad-42db-b47c-79a5906eb881" alt="Look up tables" width="1100">
</div>



### Integración del Sistema
La integración entre estas técnicas se logra mediante la adición de un **bloque Switch** en el modelo de Simulink. Este bloque es responsable de alternar el control del robot entre:
1. **El bloque Pure Pursuit**, que guía al robot cuando no se detectan obstáculos.
2. **El diagrama de estados**, que toma el control cuando se identifican obstáculos y genera comandos específicos para sortearlos.

### Ventajas del Sistema Integrado
Esta metodología presenta múltiples beneficios:
- **Flexibilidad**: Permite alternar entre el seguimiento de trayectorias y la evitación de obstáculos sin interrupciones.
- **Reacción Inteligente**: Garantiza que el robot pueda adaptarse rápidamente a cambios en el entorno.
- **Fiabilidad**: Combina la precisión en el seguimiento de trayectorias con una navegación segura, incluso en entornos impredecibles.

En resumen, esta integración permite al robot navegar eficientemente en escenarios complejos, asegurando tanto la adherencia a la trayectoria planificada como la capacidad de evitar obstáculos de forma autónoma.

### Resultado

https://github.com/user-attachments/assets/493dc2e0-ed18-422c-9b09-f50e18d80e7a

