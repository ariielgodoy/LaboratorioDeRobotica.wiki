# Plataforma Robótica PIERO: Modelado, Control y Navegación con Simulink y Arduino

## Descripción
Este proyecto explora el modelado, la simulación y el control de la plataforma robótica PIERO, utilizando herramientas avanzadas como Simulink y Arduino para implementar sistemas de navegación y seguimiento de trayectorias. Se enfoca en aplicaciones educativas y prototipado.

## Objetivos del Proyecto
- Estudiar y modelar la plataforma robótica PIERO.
- Implementar controladores avanzados para navegación autónoma.
- Desarrollar algoritmos de seguimiento de trayectorias con evitación de obstáculos.

## Índice
1. [Introducción a la Plataforma PIERO](Introducción-a-la-Plataforma-PIERO)
   - [Conceptos básicos](Introducción-a-la-Plataforma-PIERO#conceptos-iniciales)
   - [I/0 del Arduino Mega](Introducción-a-la-Plataforma-PIERO#i0-del-arduino-mega)
   - [Proceso de construcción del Piero DIY](Introducción-a-la-Plataforma-PIERO#proceso-de-construcción-del-piero-diy)
   - [Navegación reactiva básica](Introducción-a-la-Plataforma-PIERO#navegación-reactiva-básica)

2. [Lectura y calibración de sensores y encoders](Lectura-y-calibración-de-sensores-y-encoders)
3. [Identificación y simulación de los sistemas motor, comunicaciones serie y generador de señales en Simulink](Identificación-y-simulación-de-los-sistemas-motor,-comunicaciones-serie-y-generador-de-señales-en-Simulink)
4. [Generación de los diferentes controladores del Piero](Generación-de-los-diferentes-controladores-del-Piero)
   - [Control en bucle abierto](Generación-de-los-diferentes-controladores-del-Piero#control-en-bucle-abierto)
   - [Control en bucle cerrado](Generación-de-los-diferentes-controladores-del-Piero#control-en-bucle-cerrado)

5. [Modelado cinemático](Modelado-cinemático)

6. [Control y seguimiento de trayectorias](Control-y-seguimiento-de-trayectorias)
   - [Señales de relés](Control-y-seguimiento-de-trayectorias#primer-acercamiento-al-seguimiento-de-trayectorias)
   - [Diagramas de estados](Control-y-seguimiento-de-trayectorias#seguimiento-de-trayectorias-con-condiciones-basadas-en-posición)
   - [Seguimiento de trayectorias con control de orientación](Control-y-seguimiento-de-trayectorias#arreglo-de-las-desventajas-presentadas)
   - [Persecución pura](Persecución-pura)
   - [Programación con MATLAB function](Programación-con-MATLAB-function)

7. [Seguimiento de trayectorias con evitación de obstáculos](Seguimiento-de-trayectorias-con-evitación-de-obstáculos)

8. [Conclusiones y aprovechamiento del curso](Conclusiones-y-aprovechamiento-del-curso)

## Imagen Representativa
<a href="https://github.com/user-attachments/assets/4fbf2b16-5ec7-4f51-9913-bdd2c220884f">
  <img src="https://github.com/user-attachments/assets/4fbf2b16-5ec7-4f51-9913-bdd2c220884f" alt="Imagen Representativa" width="270">
</a>
<a href="https://github.com/user-attachments/assets/da11a69b-c733-4c90-b9a9-1b16f32cf451">
  <img src="https://github.com/user-attachments/assets/da11a69b-c733-4c90-b9a9-1b16f32cf451" alt="Imagen Representativa" width="270">
</a>
<a href="https://github.com/user-attachments/assets/f6fcf340-b8f5-4322-82e5-b6a72a6f40b5">
  <img src="https://github.com/user-attachments/assets/41691c73-cae6-4337-8f0f-4d60b1d86861" alt="Imagen Representativa" width="270" height="360">
</a>



https://github.com/user-attachments/assets/7b1efc4b-5c6b-44cb-a22a-08890a62c35a




## Requisitos y Público Objetivo
- **Público objetivo:** Estudiantes, aficionados a la robótica y amigos.
- **Requisitos previos:** Conocimientos básicos de Simulink, Arduino, fundamentos de control y cierta habilidad con matlab.

---

**Autor:** Juan Ariel Godoy Báez

**Director/Profesorado:** Antonio José Muñoz Ramírez

*Proyecto desarrollado en el marco de la Ingeniería Electrónica, Robótica y Mecatrónica.*
