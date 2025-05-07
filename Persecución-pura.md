# Seguimiento de Trayectorias con el Bloque Pure Pursuit de MATLAB

## Descripción del Bloque Pure Pursuit

El bloque **Pure Pursuit** de la Toolbox de Robótica de MATLAB calcula los comandos de velocidad lineal y angular para que un robot diferencial siga una trayectoria basada en un conjunto de puntos de referencia (*waypoints*) y la pose actual del robot.

### Entradas:
1. **Pose**: Acepta un vector de estado de tres elementos en formato `[x y theta]`, donde:
   - `x` e `y` son las coordenadas de posición actuales.
   - `theta` es el ángulo de orientación del robot.
2. **Waypoints**: Acepta una matriz de `N x 2` que contiene las coordenadas `[x y]` de los puntos de referencia.

### Salidas:
1. **LinVel**: Devuelve la velocidad lineal del robot como un valor escalar.
2. **AngVel**: Devuelve la velocidad angular del robot como un valor escalar.
3. **TargetDir**: Devuelve un ángulo en relación con la dirección hacia adelante del robot, donde los ángulos positivos se miden en sentido antihorario.

### Configuración:
- El parámetro **Lookahead Distance** permite ajustar qué tan cerca sigue el robot la trayectoria deseada:
  - Una distancia de seguimiento (*lookahead distance*) más pequeña mejora la precisión del seguimiento, pero puede generar inestabilidad en trayectorias complejas.

---

## Implementación en Nuestro Proyecto

Vamos a reutilizar el esquema del **diagrama de estados con el control de orientación**, pero ahora incluiremos el bloque **Pure Pursuit** de la Toolbox de Robótica de MATLAB.


<div align="left">
  <img src="https://github.com/user-attachments/assets/e81ba339-bd72-4acd-9ffa-ed17f616f008" alt="pp" width="1100">
</div>



**Configuración del bloque Pure Pursuit**:


<div align="left">
  <img src="https://github.com/user-attachments/assets/1b62caa2-fde7-42cb-8b57-000d0189341f" alt="pp" width="1100">
</div>

### Proceso:
1. **Entrada de la Pose Actual**: 
   Se introduce la posición actual `[x y theta]` del robot, obtenida mediante los sensores de posición y orientación.
2. **Definición de Waypoints**: 
   Creamos una serie de puntos de referencia `[x1, y1; x2, y2; ...]` que definen la trayectoria deseada.
3. **Generación de Velocidades**: 
   El bloque calcula automáticamente las velocidades lineales y angulares necesarias para que el robot siga la trayectoria.

### Ventajas:
- Este enfoque es más robusto frente a perturbaciones. A diferencia de las trayectorias basadas en tiempo, aquí las condiciones dependen de la posición actual del robot, asegurando un control más preciso incluso si hay retrasos en los motores o perturbaciones externas.
- Simplifica la creación de trayectorias complejas al generar automáticamente las velocidades necesarias para cada waypoint.

### Resultado:
El bloque **Pure Pursuit** nos permite implementar un seguimiento de trayectorias eficiente y preciso en nuestro robot móvil, combinando facilidad de uso con un desempeño robusto.

