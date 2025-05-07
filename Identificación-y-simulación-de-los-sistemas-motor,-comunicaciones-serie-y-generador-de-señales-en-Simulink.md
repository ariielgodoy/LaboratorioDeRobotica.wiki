# Comunicación Serie

## 1. **Función en el Proyecto**  
En este proyecto, la comunicación serie es utilizada para:  
- Enviar comandos desde el sistema principal hacia los periféricos.  
- Recibir datos desde los sensores o actuadores para procesarlos en el sistema.  

---

## 2. **Pruebas Realizadas**  
Para garantizar que la comunicación serie funciona correctamente, se realizaron las siguientes pruebas:  
1. **Identificación de los periféricos conectados:**  
   - Se envió un comando simple para verificar la conexión con los dispositivos.  
2. **Recepción de datos:**  
   - Los sensores enviaron lecturas que fueron interpretadas por el sistema, verificando su integridad.  
3. **Transmisión de datos:**  
   - Se enviaron comandos hacia los actuadores para asegurarnos de que respondieran correctamente.  

---

## 3. **Conclusión**  
Aunque la comunicación serie es sencilla en este proyecto, su correcto funcionamiento es crucial para coordinar las acciones de los diferentes componentes del sistema.  



# Identificación y Pruebas de Motores  

## 1. **Identificación de Motores**  
El primer paso consiste en identificar qué motor corresponde al lado izquierdo y derecho. Para ello:  
1. Se realiza una sencilla prueba de excitación enviando señales de activación a cada motor.  
2. Observamos cuál responde para etiquetarlo correctamente.  

Esta identificación es crucial para asegurar una correcta asignación en etapas posteriores del control.  

---

<div align="center">
  <img src="https://github.com/user-attachments/assets/c346f3a3-8562-4d09-b399-85b1cb7c615c" alt="I/0 Arduino Mega 2560" width="1100">
</div>


## 2. **Pruebas con Generador de Señales**  

Una vez identificados los motores, utilizamos un **Signal Generator** en Simulink para realizar pruebas con diferentes tipos de señales de entrada. Estas pruebas permiten evaluar la respuesta dinámica de los motores.  


### **2.1. Entrada de Rampa**  
- Se emplea una señal de rampa para analizar cómo los motores reaccionan ante cambios graduales en la velocidad.  
- Permite evaluar:  
  - La suavidad de la respuesta del motor.  
  - Su comportamiento frente a entradas que aumentan de forma progresiva.  

<div align="center">
  <img src="https://github.com/user-attachments/assets/5a8e4765-71df-4c7e-850d-55948f714d10" alt="I/0 Arduino Mega 2560" width="1100">
</div>


### **2.2. Entrada de Pulso**  
- Se utiliza una señal de pulso para excitar los motores y observar cómo responden ante cambios bruscos de velocidad.  
- Esta prueba ayuda a determinar:  
  - La capacidad de los motores para adaptarse a cambios rápidos.  
  - Posibles limitaciones en su rendimiento.  

<div align="center">
  <img src="https://github.com/user-attachments/assets/6400a747-7884-4069-9ea0-6de1d790d27e" alt="Pulso Motores" width="1100">
</div>

---

**Vemos que además de solo la generación de señales, están añadidos bloques de salida para guardar datos en el workspace de matlab y el bloque de Piero Hardware, el cual contiene el bloque de funcionamiento de los motores y el bloque de medidor de velocidad presentados anteriormente; dentro de este bloque recibe el input los motores y el output es generado por el medidor de velocidad y recogido en el workspace para su futuro trabajo**


<div align="center">
  <img src="https://github.com/user-attachments/assets/d280c554-8524-4a82-8a81-95b9c69988e8" alt="Bloque de generación de señales" width="1100">
</div>


## 3. **Objetivo de las Pruebas**  

Estas pruebas cumplen dos propósitos principales:  
1. **Evaluar la calidad de los motores:**  
   - Analizamos si los motores pueden realizar su trabajo adecuadamente sin controladores adicionales.  
2. **Preparación para el control:**  
   - Los datos obtenidos son fundamentales para diseñar los sistemas de control en bucle abierto y bucle cerrado.  

---

## 4. **Conclusión**  

- La señal de pulso revela qué tan rápido los motores pueden variar su velocidad de forma abrupta.  
- La señal de rampa muestra cómo se comportan ante cambios graduales, permitiéndonos evaluar su estabilidad y precisión.  

Estas pruebas nos proporcionan información valiosa sobre el desempeño de los motores y constituyen un paso esencial antes de implementar sistemas de control más avanzados.  


