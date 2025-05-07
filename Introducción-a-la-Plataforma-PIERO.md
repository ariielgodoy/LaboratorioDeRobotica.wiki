# Conceptos iniciales


El **Arduino Mega 2560** es una placa de desarrollo ampliamente utilizada debido a su versatilidad, capacidad de expansión y facilidad de uso. En el entorno de **Simulink**, se aprovechan sus capacidades mediante una librería específica que conecta el hardware con un entorno gráfico y matemático ideal para simulaciones y modelado.  

---

## Características principales del Arduino Mega 2560  
- **Microcontrolador**: ATmega2560  
- **Entradas/Salidas digitales**: 54 (15 PWM)  
- **Entradas analógicas**: 16 (resolución de 10 bits)  
- **Memoria Flash**: 256 KB (8 KB reservados para el bootloader)  
- **Frecuencia de reloj**: 16 MHz  
- **Conectividad**: Comunicación serie (UART) y USB  

---

## Configuración del Arduino Mega 2560 en Simulink  

### 1. Instalación de herramientas necesarias  
Para conectar Simulink con el Arduino Mega 2560, se necesitan los siguientes paquetes:  
- **MATLAB Support Package for Arduino Hardware**  
- **Simulink Support Package for Arduino Hardware**  

Ambos paquetes se instalan desde el "Add-Ons Explorer" en MATLAB.  

---

### 2. Configuración del entorno en Simulink  
1. Abrir Simulink y crear un nuevo modelo.  
2. En la barra de herramientas, seleccionar la pestaña *Library Browser* y buscar "Arduino".  
3. Elegir bloques específicos como:  
   - **Digital Write/Read**: Para manipular pines digitales.  
   - **Analog Write/Read**: Para trabajar con señales analógicas.  
   - **PWM**: Para generar señales PWM.  

---

### 3. Conexión del hardware  
1. Conectar la placa Arduino Mega 2560 al PC mediante USB.  
2. Configurar el bloque de parámetros de hardware en Simulink:  
   - Seleccionar "Arduino Mega 2560" como dispositivo.  
   - Verificar que Simulink detecte el puerto COM correcto.  

---

### 4. Generación de código y descarga  
Simulink permite generar automáticamente código C/C++ compatible con Arduino utilizando **Simulink Coder**.  
1. Generar el código desde el modelo de Simulink.  
2. Descargarlo directamente a la placa desde el entorno.  

---

## Librerías específicas en Simulink  

Simulink incluye bloques especializados para trabajar con periféricos del Arduino Mega:  
- **Motores DC**: Control mediante bloques de PWM.  
- **Sensores ultrasónicos**: Lectura precisa de distancia.  
- **Encoders**: Gestión de señales cuadradas y cálculo de posición/velocidad.  
- **I2C/SPI**: Para conectar módulos externos (sensores avanzados, displays, etc.).  

Además, el entorno permite simulaciones previas, verificando el comportamiento del algoritmo antes de desplegarlo en hardware.  

---

## Ventajas de usar Simulink para programar Arduino Mega 2560  
1. **Entorno visual**: No es necesario escribir código extensivo; el diseño se realiza gráficamente.  
2. **Simulación previa**: Probar el modelo antes de ejecutarlo en el hardware.  
3. **Bloques reutilizables**: Construcción y prueba de algoritmos mediante bloques predefinidos.  
4. **Optimización automática**: Generación de código eficiente para el microcontrolador.  
5. **Integración con MATLAB**: Transferencia de datos y resultados entre entornos.  

---

Este enfoque es ideal para proyectos como la navegación y el control del robot móvil PIERO, facilitando el desarrollo iterativo y eficiente de sistemas de control complejos.  

# I/0 del Arduino Mega
<div align="center">
  <img src="https://github.com/user-attachments/assets/2bf636af-9d84-462b-8924-989f56f7c7ac" alt="I/0 Arduino Mega 2560" width="1100">
</div>



## Interrupciones
Las interrupciones o “Interruption Service Routine (ISR)” son funciones que permiten a los microcontroladores poder colocar ciertas acciones como prioritarias, las cuales van a detener cualquier cosa que este haciendo el microcontrolador y realizarlo.

### 1. ¿Qué hay de diferente con las interrupciones? ¿Cuál es la ventaja? ¿Ejemplo?
La unión entre la lectura de encoders y las interrupciones es que gracias a ellas podemos realizar la lectura de los datos proporcionados por el encoder.

La ventaja de las interrupciones frente a una función que chequee todo el rato es que no debemos estar constantemente mirando la entrada para ver si ha cambiado o no ya que podemos perder información debido a que si se realiza una variación en la entrada tan rápida que ocurre en la fracción de tiempo en la que no la estamos mirando, vamos a creer que no ha pasado nada.

### 2. ¿Cómo se realiza la lectura de un encoder?
Para leer el encóder conectaremos los pines 2 y 3 del Arduino a los canales A y B del encóder. Estos pines disponen de una interrupción asociada que utilizaremos para invocar a funciones que incrementarán o decrementarán un valor que nos indicará la posición del motor. (Este es un ejemplo para el Arduino UNO, sin embargo, serían los mismos pines para el Arduino mega)

### 3. Para nuestra placa de desarrollo, ¿Qué pines podemos usar a la hora de realizar interrupciones?
El Arduino Mega dispone de 6 interrupciones, en los pines 2, 3, 21, 20, 19 y 18 respectivamente. Arduino Due dispone de interrupciones en todos sus pines.




# Proceso de construcción del Piero DIY
En primer lugar hicimos una búsqueda exhaustiva de las piezas del robot intentando abaratar lo máximo posible el coste comprando en tiendas online como amazon o aliexpress los cuales ofrecen diferentes opciones de componentes y diferentes distribuidores.


## Costos del Proyecto


| Componente              | Cantidad | Costo Unitario (€) | Costo Total (€) | Enlace de Compra             |
|-------------------------|----------|---------------------|-----------------|------------------------------|
| Arduino Mega 2560       | 1        | 26                 | 26           | [Ver Producto](https://www.amazon.es/dp/B06Y3ZHPWC/?coliid=I24VEQOXY7QOT2&colid=1REOAKSHFO1NL&psc=1&ref_=lv_ov_lig_dp_it) |
| Motores DC con rueda    | 2        | 11,50              | 23          | [Ver Producto](https://es.aliexpress.com/item/1005001279982165.html?spm=a2g0o.order_list.order_list_main.122.5ec4194d6XHKfr&gatewayAdapt=glo2esp)    |
| Sensores ultrasonido    | 2        | 1,60              | 3,20          | [Ver Producto](https://a.aliexpress.com/_EwTOlLr)      |
| Driver de potencia      | 1        | 4,59               | 4,59          | [Ver Producto](https://es.aliexpress.com/item/1005006208083845.html?spm=a2g0o.productlist.main.1.3f4dlJndlJndgR&algo_pvid=0cb8bfab-8632-409f-8e79-e632f25cb3f5&algo_exp_id=0cb8bfab-8632-409f-8e79-e632f25cb3f5-0&pdp_npi=4%40dis%21EUR%215.49%210.99%21%21%2142.13%217.59%21%40210391a017271317460298951ef3f0%2112000036321799393%21sea%21ES%210%21ABX&curPageLogUid=AR5xKlNUzJmD&utparam-url=scene%3Asearch%7Cquery_from%3A)      |
| Voltímetro              | 1        | 1,52                 | 1,52           | [Ver Producto](https://es.aliexpress.com/item/32922905194.html?spm=a2g0o.productlist.0.0.68a01b0fJO4I1q&algo_pvid=6ce25351-2af0-47f8-851b-c49715d894c6&algo_expid=6ce25351-2af0-47f8-851b-c49715d894c6-29&btsid=0b0a050116013169608085056e72f7&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) |
| Sensor de batería       | 1        | 2,50                 | 2,50           | [Ver Producto](https://ejemplo.com/placa-arduino) |
| Cargador pilas          | 1        | 10,50                | 10,50           | [Ver Producto](https://www.amazon.es/Cargador-BONAI-Inteligente-baterías-Recargables/dp/B088R5VLSV/ref=sr_1_3?__mk_es_ES=ÅMÅŽÕÑ&crid=B24QFDPG360Z&dib=eyJ2IjoiMSJ9.vlQJiAao4yNxPnbp4vHVAaeHwK3l8laNT2IMe1Khjltw-RNHZFvjU3LjY7o3yUYneplWMuIyURTKt3qok_AImQ3Vawme-DL2_OyXvLqBz0f-fv8FkQqbNQx-7eWmgvBS4qC-2z3wNZcjpfcJoCq6Ha6pnJwBP1SmZWZYAaYzL6UrgWi4A0i8hgEoTjE45NNw3zn6cwhKm4I0rA3ZZiwGKdBbX4sb94LgU09BZ-gDVoxci5Xqpv4KH6HrDy5AAvKvgELS0Au-y0A_LHpomyq_PGS5qh5bXljmb9E8cHUBw3I.wOHktInBtaYXSefHxnApd-sFIU7nKrOhjU2pQZXrMik&dib_tag=se&keywords=cargador+de+pilas+18650+bonai&qid=1727133147&s=electronics&sprefix=cargador+de+pilas+18650+bonai%2Celectronics%2C92&sr=1-3) |
| Led RGB                 | 1        | 1,75                 | 1,75           | [Ver Producto](https://www.amazon.es/AZDelivery-⭐⭐⭐⭐⭐-Módulo-Sensor-Arduino/dp/B07DQP1VCB/ref=sr_1_6?dchild=1&keywords=LED%2BRGB%2BSMD&qid=1601313827&sr=8-6&th=1) |
| Tupper 5L               | 1        | 4                   | 4           | [Ver Producto](https://ejemplo.com/placa-arduino) |
| Pilas 18650             | 3        | 2,20                 | 6,60           | Tienda cualquiera |
| Interruptor             | 1        | 1,10                 | 1,10           | Tienda mas cercana |
| Cables du pont          | 1 pack   | 2,70                 | 2,70           | [Ver Producto](https://www.amazon.es/dp/B01NGTXASZ/?coliid=I2I7BZZRJ3MMNX&colid=1REOAKSHFO1NL&psc=1&ref_=lv_ov_lig_dp_it) |
| Portabaterías triple    | 1        | 1,10                 | 1,10           | [Ver Producto](https://es.aliexpress.com/item/1005006283625827.html?spm=a2g0o.productlist.main.1.25c3583aMEhJ58&algo_pvid=42659dbc-ee0b-4e1e-bbf7-a9d15c9e635a&algo_exp_id=42659dbc-ee0b-4e1e-bbf7-a9d15c9e635a-0&pdp_npi=4%40dis%21EUR%211.99%210.99%21%21%2115.25%217.54%21%40211b664d17271320580486610e0b49%2112000036604532386%21sea%21ES%210%21ABX&curPageLogUid=o3VVsSdbG63v&utparam-url=scene%3Asearch%7Cquery_from%3A) |
| Tornillos y tuercas     | 1 pack   | 1           | 1    |      Ferretería mas cercana                    |
| **Total**               |          |                     | **85,92**     |                               |


## Ensamblaje
Una vez hemos recibido todos los componentes del proyecto, decidimos juntar conocimientos y realizar el ensamblaje de cada una de las piezas juntos en una misma casa pero cada uno con su propio Piero DIY.
Primeramente comenzamos realizando agujeros al tupper que sería el chasis de nuestro robot; hicimos diferentes huecos para los sensores, los tornillos que aguantarían algunos componentes, tales como el Arduino Mega 2560 y para el soporte de los motores DC.

Antes de realizar la distribución del resto de componentes, fue muy importante realizar la planificación de la situación de los componentes debido a que la cantidad de cables du pont era limitada y además, no queriamos que una vez realizado el ensamblaje con tornillos y tuercas, haya componentes que se queden con cables con mucha tensión o demasiado estirados debido a que podría haber riesgo de rotura.

Como se puede ver en la foto inicial de presentación, el driver de potencia o puente H (L298N) se encuentra en medio del robot ya que es por el cual van a pasar muchos cables y es el que más cerca debe de estar al resto de componentes como el arduino, el portabaterías y obviamente los motores.
El driver de potencia nos va a permitir realizar el cambio de sentido de las ruedas, lo cual como base tiene transistores MOS, los cuales pueden ser controlados con un microcontrolador de una manera relativamente fácil.

Cabe mencionar también que el driver de potencia nos va a servir para alimentar los encoders de los motores, esto viene debido a que anteriormente estos estaban conectados al Arduino, sin embargo, estos deben soltar pulsos de corriente con mucha frecuencia para poder controlarlos, por lo que se acababan apagando muy rápidamente, por lo que esto se soluciona conectándolo al driver de potencia, lo cual está alimentado con las baterías de 12 voltios.


# Navegación reactiva básica

La **navegación reactiva** es una técnica en robótica para controlar el movimiento de un robot en tiempo real, basada en la información sensorial del entorno inmediato, en nuestro caso, usando sensores de ultrasonido. No requiere mapas completos ni planificación global.

## Características principales

- **Reacción inmediata:** Responde rápidamente a estímulos del entorno.  
- **Simplicidad:** Algoritmos eficientes y de bajo costo computacional.  
- **Adaptabilidad:** Ideal para entornos dinámicos o desconocidos.  
- **Sin planificación previa:** Funciona sin mapas predefinidos.

## Ventajas

- Eficiencia computacional.  
- Fácil implementación.  
- Buen rendimiento en entornos dinámicos.

## Desventajas

- Posibles ciclos de comportamiento repetitivo.  
- Limitado para trayectorias largas o planificación avanzada.

## Aplicaciones

- Robots de limpieza.  
- Drones en exploraciones rápidas.  
- Vehículos autónomos en espacios desconocidos.

## Aplicación al Piero DIY
En simulink hemos realizado un esquemático con cuatro bloques como podemos ver en la siguiente imagen, siendo el más importante el de Evitador_Paredes_Controlador, el cual alberga la lógica.
<div align="center">
  <img src="https://github.com/user-attachments/assets/d42aed95-4a27-4419-b8b0-e96833ab2c27" alt="I/0 Arduino Mega 2560" width="500">
</div>


Dentro del bloque de Evitador_Paredes_Controlador nos encontramos con los siguiente:

<div align="center">
  <img src="https://github.com/user-attachments/assets/19be8e41-3554-41fd-8891-d0332b51c58c" alt="oa" width="500">
</div>



Cabe recalcar que tenemos unas velocidades impuestas negativas para que cuando se encuentre con objetos por delante, sea capaz de salir de esa situación y no se quede en un bucle constante.


El bloque de detector de obstáculos lo utilizamos como flags, los cuales nos facilitan la lógica de actuación en la parte del controlador. Aquí tenemos diferentes puertas lógicas que nos sirven para saber por donde se encuentra el obstáculo a esquivar.

<div align="center">
  <img src="https://github.com/user-attachments/assets/fed667a1-dd7f-4864-bf52-f1d2c3576521" alt="I/0 Arduino Mega 2560" width="500">
</div>


Después presentamos los bloques de sensor_distancia, funcionamiento_motores y led, los cuales son solo displays, esquemáticos encargados de la actuación y de la recogida de datos:

Sensor_distancia es el encargado de recoger los datos de los sensores de ultrasonido:

<div align="center">
  <img src="https://github.com/user-attachments/assets/1c9cd93c-b6ce-4fdf-9459-12c3af5353da" alt="I/0 Arduino Mega 2560" width="500">
</div>

Podemos ver que antes del output tiene un bloque de rate transition, ya que los sensores de ultrasonido no son sensores muy rápidos y su tiempo de muestreo es de 0.05 segundos, por lo que necesitamos ese bloque para realizar el paso de una parte a otra de todo el modelo, el cual generalmente funciona a 0.01 segundos de tiempo de muestro.

A continuación presento la lógica de los leds, lo cual depende de la posición del obstáculo a evitar:

<div align="center">
  <img src="https://github.com/user-attachments/assets/daa601b7-558b-441c-b46e-cb6c14fc41d4" alt="I/0 Arduino Mega 2560" width="500">
</div>


https://github.com/user-attachments/assets/866f9208-59f2-49f8-b481-2697c5ceae75


Y finalmente aquí se encuentra el funcionamiento de los motores con su respectiva asignación de pines:

<div align="center">
  <img src="https://github.com/user-attachments/assets/737d9cbd-0486-4887-ae64-b35983597e1b" alt="I/0 Arduino Mega 2560" width="500">
</div>

Como ya expliqué anteriormente, esta técnica de navegación no es la más óptima debido a que existen bucles en los cuales el robot puede quedarse, entonces, nosotros le hemos hecho algunos ajustes a la lógica para evitar este tipo de situaciones, sin embargo, existen muchas veces que el robot puede que cumpla su función de una manera la cual no es la más óptima.
Un ejemplo de esto podría ser el avance y retroceso hacia un mismo obstáculo, sin embargo, esto se soluciona de una manera parcial gracias a la aplicación de un retroceso dispar en las ruedas, lo cual generaría que a lo largo del tiempo, el robot lograra evitarlo.

## Resultado



https://github.com/user-attachments/assets/40afcb8e-c1e8-455b-a90b-a1e375eaa948


