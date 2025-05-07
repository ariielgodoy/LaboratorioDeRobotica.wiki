# Inicio al seguimiento de trayectorias

Ahora que tenemos todo lo necesario y hemos verificado que nuestro robot cumple las condiciones necesarias para no introducir desviaciones al seguir una referencia, podemos realizar nuestro primer acercamiento al **seguimiento de trayectorias**.

<div align="left">
  <img src="https://github.com/user-attachments/assets/0e5c4af4-de95-4733-ad09-b6c7ea1d66de" alt="Look up tables" width="1100">
</div>

**Cabe recalcar que aquí no añadimos nada en comparación con los anteriores modelos, solo cambia la excitación**

## Primer Acercamiento al Seguimiento de Trayectorias  

Para empezar, hemos diseñado una trayectoria que define acciones específicas dependiendo del tiempo de ejecución del programa. La secuencia es la siguiente:  
1. El robot **sale de una habitación**.  
2. **Gira 90 grados a la izquierda**.  
3. Continúa **avanzando en línea recta**.  
4. Realiza un **giro de 45 grados hacia la derecha**.  
5. Finalmente, el robot **llega hasta la puerta de casa**.  

<div align="left">
  <img src="https://github.com/user-attachments/assets/a1c7c7c4-9929-4a20-9035-374ab8a7d839" alt="Look up tables" width="1100">
</div>

### Ventajas de este Enfoque  

Este tipo de trayectorias ofrece la ventaja de permitir varios ajustes en términos de:  
- Velocidad deseada.  
- Ángulos de giro.  

Esto lo hace ideal como un **primer acercamiento** al control de trayectorias.  

### Limitaciones  

Sin embargo, este enfoque tiene limitaciones importantes:  
- Es una solución **simple**, adecuada únicamente para trayectorias predefinidas.  
- No es capaz de **anticipar situaciones futuras**, como la aparición de objetos delante del robot u otras alteraciones inesperadas del entorno.  

En futuras implementaciones, exploraremos métodos más avanzados que permitan al robot reaccionar de manera dinámica y eficiente frente a situaciones no previstas.

### Resultado

https://github.com/user-attachments/assets/1ff8f1d2-f848-4c0c-971a-fe0c1f1bc548



# Seguimiento de Trayectorias con Condiciones Basadas en Posición  

Tras verificar que las trayectorias con señales temporizadas funcionan correctamente, pasamos al siguiente nivel de implementación: **eliminamos el tiempo como factor de control** en las trayectorias.  

## Implementación con Diagrama de Estados  

En esta nueva aproximación, utilizamos un **diagrama de estados** para gestionar el seguimiento de trayectorias.  


<div align="left">
  <img src="https://github.com/user-attachments/assets/c778f070-d6d0-477f-ad81-f29f6784bd83" alt="Look up tables" width="1100">
</div>


**El diagrama de estados viene acompañado con el siguiente esquemático: **

![image](https://github.com/user-attachments/assets/54103210-9704-4d48-bdcf-d6b2b79be03f)


### Principales Cambios  

- Las **condiciones de cambio** para las velocidades lineales y angulares ya **no dependen del tiempo**.  
- Ahora las **posiciones alcanzadas por el robot en X e Y** determinan las transiciones entre los estados.  

### Ventajas de este Enfoque  

Este enfoque tiene importantes beneficios:  
1. **Robustez frente a perturbaciones**:  
   - Si el robot experimenta una perturbación, como una rueda que gira más lentamente de lo esperado, las condiciones siguen siendo válidas.  
   - Esto permite que el robot continúe su trayectoria sin errores acumulados debido a factores externos.  

2. **Mejora frente al enfoque basado en tiempo**:  
   - En el enfoque anterior, el robot ejecutaba acciones basándose únicamente en el tiempo programado, independientemente de su posición real.  
   - Ahora, las acciones son coherentes con la posición real del robot, lo que mejora significativamente la precisión y fiabilidad del sistema.  

### Desventajas de este Enfoque  

1. **Dependencia de la exactitud**:
   - Ahora va a entrar en juego la exactitud de nuestros sensores y cuan bien lo hayamos calibrado, lo cual puede generar que no se realicen bien los giros con los grados exactos que necesitamos o que se realicen en momentos no deseados.

### Resultado aplicando desfases en el propio diagrama de estados

https://github.com/user-attachments/assets/29e55acd-c30a-4457-ac04-d3b6729b0fbe



### Arreglo de las desventajas presentadas

Estas desventajas son eliminadas gracias a un controlador PD, el cual nos permite cumplir el ángulo de los giros de una manera muy precisa, lo cual era la mayor desventaja de nuestro acercamiento solo con el diagrama de estados.
Lo que buscaríamos con este controlador PD es un tiempo de establecimiento de alrededor de 2 segundos y un tiempo de subido no muy brusco para hacer nuestro robot lo más real posible, debido a que las aceleraciones no suelen ser casi instantáneas en los coches de la vida real y tampoco tan bruscas como para que se estabilicen y se alcancen en décimas de segundo.

Nuestro esquemático tendría la siguiente forma:

<div align="left">
  <img src="https://github.com/user-attachments/assets/2f0a0572-7a11-4687-8b15-9c47f0a8dbaa" alt="esq con contr" width="1100">
</div>

Y nuestro diagrama de estados tiene que tener un feedback y una salida deseada de orientación para poder cumplir con las especificaciones; lo cual obtenemos con el siguiente:

<div align="left">
  <img src="https://github.com/user-attachments/assets/f8d66e93-71df-4b73-80c0-fe1146ad6e16" alt="FSM" width="1100">
</div>

En comparación con antes, ahora obtenemos unos giros que cumplen perfectamente los 90 grados de giro deseados e incluso cualquier ángulo, lo cual es un gran avance frente al anterior diagrama de estados el cual muchas veces no realizaba un giro preciso y en mi caso, se quedaba corto en cuanto a los ángulos.

**PD implementado**

<div align="left">
  <img src="https://github.com/user-attachments/assets/42b483f0-3461-4a56-80be-8489c9c314ca" alt="PID" width="1100">
</div>

**A la hora de simular, podemos obtener la trayectoria que realiza el robot en el bloque XY graph, viendo que en comparación con el diagrama de estados sin control, este realiza de manera más exhaustiva la trayectoria impuesta**

### Ejemplo de Aplicación  

En este sistema, el robot:  
- Cambia de velocidad o ajusta su ángulo únicamente cuando alcanza una posición específica en el espacio.  
- Se adapta dinámicamente a las condiciones del entorno, eliminando la dependencia de un cronómetro rígido.  

Con esta implementación, nos acercamos a un control de trayectorias más avanzado, adecuado para escenarios más complejos y dinámicos.

### Resultado añadiendo el control de orientación

https://github.com/user-attachments/assets/5ac45e91-78c2-4ebd-843a-7f00cbcec359



