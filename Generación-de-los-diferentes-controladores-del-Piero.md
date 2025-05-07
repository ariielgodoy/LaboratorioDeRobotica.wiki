# Control en Bucle Abierto

## Introducción  
El control en bucle abierto fue generado utilizando el generador de señales de Simulink, específicamente configurado con una señal de rampa. Este enfoque nos permitió analizar el comportamiento de los motores bajo diferentes condiciones y establecer una base para un control más avanzado.

---

## Procedimiento  
1. **Generación de la Señal de Rampa:**  
   - Usamos el generador de señales para proporcionar una entrada de tipo rampa a los motores.  
   - Esto nos permitió observar cómo respondían los motores al aumento progresivo de la señal de entrada.  

2. **Recopilación de Datos:**  
   - Los valores generados por los motores se registraron en forma de tabla en el *workspace*.  
   - Cada valor de velocidad se correspondía con un ciertos valores de PWM, por lo que intentamos escoger valores en los que veamos que la velocidad es estable.  

3. **Análisis de Resultados:**  
   - Observamos que para una misma velocidad deseada, los valores de PWM requeridos para los motores izquierdo y derecho eran diferentes.  
   - Esto destacó la necesidad de un mecanismo para ajustar individualmente el PWM de cada motor.

---

## Datos que obtuvimos gracias a la entrada rampa
![Imagen de WhatsApp 2025-01-22 a las 20 25 42_4294c6f4](https://github.com/user-attachments/assets/5d7abad0-7bc2-440a-9001-75f1bbc658d8)
![Imagen de WhatsApp 2025-01-22 a las 20 27 06_d4c160d0](https://github.com/user-attachments/assets/48614565-862f-4de0-a009-08ec81596ac0)
![Imagen de WhatsApp 2025-01-22 a las 20 28 17_865b897b](https://github.com/user-attachments/assets/e44aff78-afc8-49b1-9c44-ba73f06feb75)
![Imagen de WhatsApp 2025-01-22 a las 20 29 27_741c579b](https://github.com/user-attachments/assets/a9b52f34-048b-415b-aaa4-ca1a0d3dfe60)
![Imagen de WhatsApp 2025-01-22 a las 20 30 00_cc3bb9c7](https://github.com/user-attachments/assets/039ad702-3b4e-4e16-a822-99e35cdfbe6f)
![Imagen de WhatsApp 2025-01-22 a las 20 31 57_f37588ad](https://github.com/user-attachments/assets/2abe0c7f-3a1c-437b-8bd9-f66cbe8ff636)
![Imagen de WhatsApp 2025-01-22 a las 20 32 16_e9b63c70](https://github.com/user-attachments/assets/86938796-ec70-4f7d-a134-4892a0d3b57d)
![Imagen de WhatsApp 2025-01-22 a las 20 32 51_00100481](https://github.com/user-attachments/assets/ba77f40d-4c85-4bf9-8f79-740c109fcc98)


## Implementación de la Look-Up Table  
Para solucionar las discrepancias entre los valores de PWM, implementamos una **Look-Up Table**. Esta herramienta permite seleccionar automáticamente el valor de PWM adecuado para cada motor con base en la velocidad deseada.  

### Ventajas de la Look-Up Table:  
- Garantiza que ambos motores alcancen la velocidad deseada, independientemente de las diferencias entre ellos.  
- Simplifica el proceso de control, ya que los valores de PWM son seleccionados automáticamente en función de los datos previamente obtenidos.

**Imagen del modelo de bucle abierto e implementación de las look-up table**
<div align="center">
  <img src="https://github.com/user-attachments/assets/b97869b3-e271-4013-9bb1-74f9f8cb8005" alt="Bucle abierto" width="1100">
</div>

**Implementación de las Look-Up table**

<div align="center">
  <img src="https://github.com/user-attachments/assets/ebf8149d-9b7e-4e5e-a61f-a335688adef3" alt="Look up tables" width="1100">
</div>

**Realización de una de las Look-Up Table**

<div align="center">
  <img src="https://github.com/user-attachments/assets/abba9d08-27e8-45a9-a515-2cd189130015" alt="Look up tables" width="1100">
</div>

---

## Conclusión  

Vemos que añadimos una gran cantidad de puntos para ser lo más preciso posible en el control y evitar interpolaciones erróneas a la hora de escoger el PWM a la hora del control, ya que sabemos que la función que realiza la velocidad frente al PWM no es del todo una línea recta, por lo que una interpolación entre valores muy separados puede dar valores de PWM de entrada a los motores erróneos a la hora de generar la velocidad deseada.

Gracias a este enfoque, logramos una calibración inicial que permite un control de velocidad más preciso para cada motor. La Look-Up Table actúa como una solución eficiente para ajustar las diferencias entre los motores, asegurando un rendimiento uniforme.  

## Resultado


https://github.com/user-attachments/assets/5a5dcc6a-41d6-4f1f-aac2-d5035f3c4255



# Control en Bucle Cerrado

## Introducción  
El control en bucle cerrado se diseñó con el objetivo de obtener un desempeño más preciso en la velocidad y trayectoria de las ruedas del robot. Este proceso involucra el modelado de las funciones de transferencia de las ruedas y la implementación de controladores PID que cumplan con las especificaciones de desempeño requeridas.

Se puede pensar que el control el bucle cerrado no hará nada diferente comparado con el bucle abierto, sin embargo, el bucle cerrado nos permite reaccionar ante perturbaciones externas durante la ejecución de la tarea, lo cual el bucle abierto no es capaz de realizar.
Un ejemplo de esto sería cuando aplicamos una fuerza sobre una rueda, el controlador nos va a dar entrada para los motores mayor, sin embargo, aunque apliquemos una fuerza con solo teniendo el bucle abierto, este no cambiará la señal de PWM que envía debido a que no hay feedback como en el bucle cerrado.


---


<div align="center">
  <img src="https://github.com/user-attachments/assets/1d198b5e-08fb-4c23-b905-0f98842a9d31" alt="Look up tables" width="1100">
</div>

## Procedimiento  

### 1. **Modelado de Funciones de Transferencia**  
   - Para modelar las funciones de transferencia de las ruedas, utilizamos el toolbox de MATLAB llamado **System Identification**.  
   - **Datos de entrada:**  
     - Los datos fueron obtenidos previamente utilizando señales de pulso generadas con el **Signal Generator**.  
   - **Uso de la herramienta:**  
     - Introdujimos los datos generados y ajustamos la herramienta para obtener las funciones de transferencia.  
     - Seleccionamos modelos que evitaban ceros innecesarios y aseguraban más del **90% de fidelidad** con los datos obtenidos.  

   **Nota:**  
   Debido a diferencias intrínsecas entre las ruedas, las funciones de transferencia generadas para cada una fueron distintas.  

---
<div align="center">
  <img src="https://github.com/user-attachments/assets/a962c392-7465-4f7e-85fa-46c4717d17a8" alt="Look up tables" width="1100">
</div>


<div align="center">
  <img src="https://github.com/user-attachments/assets/504f7711-701e-4914-8db8-a5150ac969f4" alt="Look up tables" width="1100">
</div>

**Comparación entre las diferentes funciones de transferencia**
<div align="center">
  <img src="https://github.com/user-attachments/assets/7dbd527c-bd4c-4282-853c-3135e0eb3768" alt="Look up tables" width="1100">
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/4cb5e565-7b76-4207-9f96-d25a80172be8" alt="Look up tables" width="1100">
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/ae3dc2a5-213e-49a4-b14b-9cc1c69e6a42" alt="Look up tables" width="1100">
</div>

**Ahora lo mismo para la rueda derecha**
<div align="center">
  <img src="https://github.com/user-attachments/assets/a2397e43-0450-467b-b838-45ee5da310bd" alt="Look up tables" width="1100">
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/a4197d1e-b384-4f2b-a17d-f6b93e903619" alt="Look up tables" width="1100">
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/52d04954-9c17-4db2-a51b-0e0e1a03d219" alt="Look up tables" width="1100">
</div>

**Como podemos ver, estamos obligados a escoger para la rueda derecha una función de transferencia diferente a la de la izquierda debido a la poca fidelidad, sin embargo, aunque podríamos estar tentados a tomar la función de transferencia con un cero, es mejor no tomarla debido al aumento en la complejidad**

**Funciones de transferencia finales:**

Rueda izquierda

<div align="center">
  <img src="https://github.com/user-attachments/assets/f85082ed-9f66-44a5-a4a4-386e029471d6" alt="Look up tables" width="1100">
</div>

![image](https://github.com/user-attachments/assets/2ec29651-fb27-4cea-b365-b6d8aaa62dc9)


Rueda derecha


<div align="center">
  <img src="https://github.com/user-attachments/assets/20de0d11-1a21-48c6-9402-da2bd20fcf92" alt="Look up tables" width="1100">
</div>

![image](https://github.com/user-attachments/assets/868a2fc3-8bc9-4747-bdf9-887e1576abac)


### 2. **Diseño del Controlador PID**  
   - Una vez obtenidas las funciones de transferencia, utilizamos la herramienta **PID Tuner** de MATLAB para diseñar los controladores.  
   - **Especificaciones del controlador:**  
     - **Rápido:** Tiempo de establecimiento y subida mínimos.  
     - **Estable:** Baja oscilación para evitar comportamientos no deseados, como aceleraciones bruscas seguidas de desaceleraciones extremas.  

   **Importancia del equilibrio entre ruedas:**  
   - Los parámetros de tiempo de establecimiento y tiempo de subida fueron ajustados para ser similares entre las dos ruedas. Esto garantiza que ambas ruedas trabajen de manera sincronizada, evitando desviaciones desde el inicio del movimiento.  

---

**Distribución de los PIDs para las ruedas**
<div align="left">
  <img src="https://github.com/user-attachments/assets/ebd9f692-d613-4bbc-9722-e4e07ae1137d" alt="Look up tables" width="1100">
</div>


**La manera en la que hemos realizado el tuneado de los PIDs es de la forma siguiente con la herramienta del PID tunner**


 Para la rueda izquierda


<div align="left">
  <img src="https://github.com/user-attachments/assets/3003082b-e294-4487-8236-9529c34f09f7" alt="Look up tables" width="1100">
</div>


Para la rueda derecha


<div align="left">
  <img src="https://github.com/user-attachments/assets/f3d53da4-97eb-47aa-9599-0da83eb8f334" alt="Look up tables" width="1100">
</div>


**Ejemplo de PID de las ruedas izquierda y derecha respectivamente**
<div align="left">
  <img src="https://github.com/user-attachments/assets/e73fa6e1-96cd-430d-8011-af5f757cf816" alt="Look up tables" width="1100">
</div>


<div align="left">
  <img src="https://github.com/user-attachments/assets/9e82f784-1440-4851-a8bb-8ae3a172a889" alt="Look up tables" width="1100">
</div>

### 3. **Implementación en Simulink**  
   - Añadimos un bloque llamado **Piero** con un nodo denominado **Variant Source**.  
   - Este bloque permite alternar entre el robot físico y el robot simulado con las funciones de transferencia. Esto nos brinda flexibilidad para realizar pruebas tanto en simulación como a bordo (*on-board testing*).  

---

<div align="center">
  <img src="https://github.com/user-attachments/assets/18e1e265-9fc2-46ee-b100-b66882cbc5bf" alt="Look up tables" width="1100">
</div>


## Conclusión  
El control en bucle cerrado, basado en funciones de transferencia y controladores PID, asegura un desempeño robusto y preciso del robot. La implementación del **Variant Source** permite una transición fluida entre simulación y pruebas físicas, facilitando el desarrollo y validación del sistema.  

## Resultado



https://github.com/user-attachments/assets/287ca423-2f9e-45f2-b532-f939231fb0c8

