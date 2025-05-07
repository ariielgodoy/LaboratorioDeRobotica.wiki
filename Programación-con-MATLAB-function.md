## Implementación del Seguimiento de Trayectorias con Función Personalizada en MATLAB

En esta sección explicaremos cómo se ha diseñado una función personalizada en MATLAB para realizar el seguimiento de trayectorias en un robot móvil utilizando una lista de waypoints. Esta función, basada en un algoritmo simple y efectivo, calcula las velocidades lineales y angulares necesarias para dirigir al robot hacia los puntos deseados. A continuación, se detalla el funcionamiento del código y sus componentes clave.


    function [v, o, i1] = fcn(pose, waypoints, i)
    %#codegen
    LA=0.30;
    %if isempty (indice) 
     % persistent indice = 0;
    v = 0.205;
     i = i+1;
     i1=0;
     x = pose(1);
     y = pose(2);
     O = pose(3);

     if(length(waypoints) >= i)
        distancia=sqrt((waypoints(i,1)-x)^2 + (waypoints(i,2)-y)^2);
         while(distancia < LA) && (length(waypoints)>i)
             i=i+1;
             distancia = sqrt((waypoints(i,1)-x)^2 + (waypoints(i,2)-y)^2);
             v = 0.1;
         end
         o=atan2(waypoints(i,2)-y, waypoints(i,1)-x);
     else
         o=pose(3);
         v=0;
     end
     if(length(waypoints) > i)
         i1=i-1;
     else
         i1=i;
     end




### Código de la Función
La función se define como `fcn` y recibe los siguientes parámetros de entrada:
- **pose**: Vector de estado del robot `[x, y, θ]`, que representa la posición en coordenadas `x` e `y` y la orientación `θ`.
- **waypoints**: Matriz de `N x 2` que contiene los puntos por los que el robot debe pasar.
- **i**: Índice del waypoint actual en el que se encuentra el robot.

Los parámetros de salida son:
- **v**: Velocidad lineal calculada para alcanzar el waypoint.
- **o**: Orientación angular deseada hacia el siguiente waypoint.
- **i1**: Índice actualizado del waypoint alcanzado.

### Lógica de la Función
La función opera mediante los siguientes pasos:

1. **Definición del Lookahead Distance (LA)**:
   - Se establece una distancia de previsión fija, `LA=0.30`. Este parámetro define la proximidad necesaria entre el robot y un waypoint para considerar que se ha alcanzado y proceder al siguiente.

2. **Cálculo de la Distancia Actual**:
   - La distancia entre el robot y el waypoint objetivo se calcula usando la fórmula euclidiana:
     ```matlab
     distancia = sqrt((waypoints(i,1)-x)^2 + (waypoints(i,2)-y)^2);
     ```
   - Si la distancia es menor que `LA`, se avanza al siguiente waypoint. Este proceso se repite en un bucle `while` hasta encontrar un waypoint que supere la distancia mínima.

3. **Asignación de Velocidades**:
   - Cuando el robot está próximo a un waypoint, la velocidad lineal se reduce a `v = 0.1` para mejorar la precisión.
   - Si el robot sigue un waypoint válido, se calcula la orientación angular hacia el siguiente punto utilizando:
     ```matlab
     o = atan2(waypoints(i,2)-y, waypoints(i,1)-x);
     ```
   - Si no quedan más waypoints, la velocidad lineal se reduce a `v = 0` y la orientación angular se mantiene constante.

4. **Actualización del Índice**:
   - El índice del waypoint alcanzado (`i1`) se actualiza para reflejar el progreso del robot en la trayectoria.

### Ventajas de Esta Implementación
1. **Simplicidad y Eficiencia**:
   - La estructura del código es directa y se centra en un cálculo eficiente de distancias y ángulos.
2. **Flexibilidad**:
   - Este enfoque permite ajustar dinámicamente la distancia de previsión `LA` y las velocidades para adaptarse a diferentes escenarios.
3. **Robustez**:
   - El algoritmo garantiza que el robot no intenta dirigirse hacia waypoints ya alcanzados, evitando movimientos innecesarios.

### Implementación en nuestro caso

<div align="left">
  <img src="https://github.com/user-attachments/assets/6fcacb0a-1113-4709-8d4f-3a5f4bcae040" alt="Mfunction" width="1100">
</div>

### Resultado
![Imagen de WhatsApp 2025-01-22 a las 21 57 33_1248d2ac](https://github.com/user-attachments/assets/dd01ce13-ec67-41f2-9151-8012267cd7bd)


Vemos que tenemos giros bastante bruscos y un error debido al paso sobre una alfombra, sin embargo, obtenemos un resultado bastante aceptable


https://github.com/user-attachments/assets/0009670a-6816-418a-8a3f-64ec2e41c212


