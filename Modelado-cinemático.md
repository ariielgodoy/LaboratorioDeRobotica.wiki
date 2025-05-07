# Cinemática Diferencial del Robot

La cinemática diferencial es un paso fundamental previo al seguimiento de trayectorias en nuestro robot. Este proceso se divide en varias etapas clave:


<div align="left">
  <img src="https://github.com/user-attachments/assets/2310dffd-7ef1-49b5-9972-204e25db9da4" alt="Cin dif" width="1100">
</div>

## 1. Modelo Cinemático Inverso
El modelo cinemático inverso permite calcular las velocidades de las ruedas necesarias para alcanzar una velocidad cartesiana local deseada. Esta etapa asegura que el robot pueda convertir movimientos en el espacio cartesiano en comandos de velocidad específicos para cada rueda.
Donde cabe recalcar que el valor de la variable d es el espacio entre las ruedas en metros, siendo esta d = 0,189m.

![image](https://github.com/user-attachments/assets/b89ae6ed-07c8-412c-babb-683cd0bd2d5f)

<div align="left">
  <img src="https://github.com/user-attachments/assets/4b817a21-4bfb-41a3-9e38-58f9156a77c3" alt="Cin dif" width="1100">
</div>

## 2. Control en Bucle Cerrado
Una vez determinado el modelo cinemático inverso, colocamos el control en bucle cerrado para ajustar las velocidades de las ruedas el cual ya ha sido presentado anteriormente. Recordamos que esto incluye:
- **Controladores PID**: Reguladores para mantener la precisión en la velocidad de cada rueda.
- **Funciones de transferencia**: Simulan el comportamiento de los motores durante la simulación o controlan los motores físicos al operar el hardware del robot Piero.


## 3. Modelo Cinemático Directo
El modelo cinemático directo se utiliza para obtener las velocidades cartesianas locales a partir de las velocidades de avance de las ruedas. Este modelo es crucial para comprender cómo se traduce el movimiento de las ruedas en desplazamientos en el espacio cartesiano.

<div align="left">
  <img src="https://github.com/user-attachments/assets/87de0876-09b6-4cfa-abe8-5a1f0b8164f1" alt="mcd" width="1100">
</div>


## 4. Odometría
La etapa final consiste en calcular las velocidades globales del robot utilizando las siguientes ecuaciones de odometría:

    x' = Vx * cos(alpha) + Vy * sin(alpha) 
    y' = Vx * sin(alpha) + Vy * cos(alpha) 
    alpha' = w

<div align="left">
  <img src="https://github.com/user-attachments/assets/c308424a-7db1-41d0-adaa-cd3244008bf6" alt="Cin dif" width="1100">
</div>

## 5. Resultados

Aquí deberíamos observar nuestro robot haciendo un círculo en 10 segundos y pasando siempre por el mismo sitio.


https://github.com/user-attachments/assets/7d772ebf-23ed-4499-a77a-6416c2bda7e5

