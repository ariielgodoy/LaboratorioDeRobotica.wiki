# Calibración de encoders

## Introducción  

Para convertir las lecturas del encoder en distancias en metros, es necesario realizar un proceso de calibración. Este proceso nos permite obtener un factor de conversión preciso entre las lecturas del encoder y la distancia recorrida por la rueda.  

## Método  

1. **Determinación de lecturas por vuelta:**  
   Para minimizar el error visual al medir una sola vuelta, realizamos el experimento dando **10 vueltas completas** a la rueda y calculamos el promedio de las lecturas del encoder:  

       Lectura por vuelta = Lectura total para 10 vueltas / 10

2. **Fórmula de conversión:**  
Dado que el diámetro de la rueda es **0.068 metros** y la lectura promedio para una vuelta es **898.2**, la ganancia para convertir lecturas del encoder a distancia en metros se define como:  

       Ganancia = (π * diámetro) / (lectura por vuelta)



**Sustituyendo valores:**  

       Ganancia = (0.068 * π) / 898.2



## Implementación en Simulink  

<div align="center">
  <img src="https://github.com/user-attachments/assets/d2ef29e7-a73b-4005-b7ab-469a4d62c79e" alt="I/0 Arduino Mega 2560" width="1100">
</div>


# Calibración de Sensores de Ultrasonido

## Introducción  

En el caso de los sensores de ultrasonido, las lecturas se procesan como señales analógicas, que se combinan mediante un multiplexor. Esto genera un bus que posteriormente se somete a un ajuste mediante una ganancia para obtener las medidas en centímetros.  

## Configuración  

1. **Ganancia:**  
   Debido a la configuración de los sensores, la ganancia necesaria para convertir las lecturas del bus a centímetros es:  

       Ganancia = 100 / 1024


Esta configuración asume que el puerto de **range** del sensor está flotante.

2. **Tiempo de muestreo:**  
Los sensores de ultrasonido tienen un tiempo de muestreo más lento, configurado a **0.05 segundos**, mientras que el sistema completo de PIERO utiliza un tiempo de muestreo de **0.01 segundos**.  

3. **Bloque de Rate Transition:**  
Para sincronizar las diferentes frecuencias de muestreo, es necesario utilizar un bloque de **Rate Transition** en Simulink. Esto asegura una correcta interacción entre los datos de los sensores de ultrasonido y el resto del sistema.  

## Implementación en Simulink  

- Configurar la ganancia con el valor **100/1024** para convertir las lecturas a centímetros.  
- Añadir el bloque de **Rate Transition** para ajustar el tiempo de muestreo de **0.05 segundos** a **0.01 segundos**.  

<div align="left">
  <img src="https://github.com/user-attachments/assets/a8114aec-47c1-4b88-b7b1-9600f5b874e2" alt="I/0 Arduino Mega 2560" width="1100">
</div>



> Esta configuración asegura una correcta integración de los sensores de ultrasonido en el sistema PIERO, evitando problemas relacionados con el tiempo de muestreo y las conversiones de datos.
