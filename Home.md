# Descripción del problema

## ¿De qué trata?

Let's Play! Es un proyecto que consta de 2 subproyectos principales. El primero es realizar un juego que es una mezcla entre pool y futbolín, se llama BPGame. El segundo es una aplicación a la que uno le puede ingresar una imagen, esta la parte en pedazos y luego la aproxima a través de algoritmos genéticos.

## Características de BPGame

BPGame es un juego que es una mezcla entre pool y futbolín. Se tiene una cancha en la que aparecen "jugadores" que son immóviles y funcionan solo como obstáculos. Los "jugadores" en nuestra versión de BPGame son ranas, igual que la bola, el tema de nuestro juego es de ranitas. La bola se puede lanzar y se muestra una flecha indicando la dirección e intensidad del lanzamiento que se va a realizar, también se muestra una flecha con una dirección de lanzamiento sugerida por un algoritmo de pathfind A*. Este juego tiene modalidad de jugar contra la computadora, la cual estima sus lanzamientos utilizando un pathfind basado en un algoritmo de backtracking.

## Características del Genetic Puzzle

Genetic Puzzle es una aplicación gráfica en la que el usuario ingresa alguna imagen a la aplicación para que sea procesada. Al ingresar una imagen esta es segmentada en pedazos, luego estos son aleatoriamente reacomodados y luego un algoritmo genético intenta aproximar el orden de los segmentos para reacomodarlos y formar la imagen original de nuevo. Todas las generaciones son guardadas en archivos XML y luego en la aplicación estos archivos se cargan para mostrar el individuo más apto de cada generación, escogiendo la generación con un slider en la parte inferior de la aplicación.

## Aspectos técnicos del proyecto

El lenguaje que se utiliza para desarrollar el proyecto es C++ junto con las bibliotecas externas:

* Qt 
* nlohmann/json.hpp
* leethomason/tinyxml2




## Implantación de elementos del curso CE1103

Para el desarrollo del proyecto se utiliza las prácticas de programación de:

* Programación Orientada a Objetos
* Diagramas de Clase
* Planificación y Modelización 
* Patrones de Diseño
* Manejo de memoria
* Algoritmos de búsqueda
* Algoritmos genéticos

Por último para la planificación y modelización del proyecto se realiza con Jira.

