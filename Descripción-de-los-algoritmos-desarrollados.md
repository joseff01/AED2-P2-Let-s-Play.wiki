A continuación se dará una explicación de los algoritmos y las clases más importantes de ambos subproyectos.

# BP Game

## AstarAlgorithm
Esta es la clase encargada de llevar a cabo el pathfinding de A*. Recibe de input una matriz de ints representando el mapa del juego, luego al llamar su método findPath este lleva a cabo el algoritmo de pathfinding A*. 

### findPath
El funcionamiento de findPath se resume en 3 etapas. En la primera etapa este setea todo lo necesario para llevar a cabo el algoritmo A*. Esto implica crear nodos para cada tile en el mapa, darles la configuración correcta y agregarlos a la lista enlazada de nodos. En la segunda etapa se lleva a cabo el algoritmo A* tal como es, utilizando la lista de nodos para llevar a cabo su operación junto con una lista abierta de nodos por visitar y una lista cerrada de nodos ya visitados. Finalmente, cuando el algoritmo llega al estado donde evalúa un nodo vecino al objetivo, este decide que se completó y evalúa recursivamente la cadena de padres de dicho nodo para generar la matriz de ints que retorna con el camino más corto.

## BacktrackingAlgorithm 
BacktrackingAlgorithm es un algoritmo que utiliza el método de backtracking para realizar ineficientemente la búsqueda del primer camino válido que encuentre según la matriz dada. El algoritmo está diseñado con un bias para realizar el camino hacia la izquierda, siempre intentando primero moverse hacia la izquierda, luego moverse en las diagonales izquierdas, luego moverse al norte o al sur, y por último intentará moverse en el grid hacia la derecha junto con sus diagonales. Al moverse de alguna manera al norte o sur(incluyendo las diagonales) siempre escoge el que lo lleve más cerca de la meta. 
Este algoritmo recibe una matriz que describe el tablero de juego de la siguiente manera:

* Un 0 representa una celda vacía
* Un 1 representa los obstáculos
* Un 2 representa la meta
* Un 3 representa el punto de partida

## FrogSpawn
Esta clase se enfoca en en realizar la creacion de las ranas en el juego. Este algoritmo realiza dos vectores con cada una de las posibles posiciones en el grid del juego. Luego, toma el numero de elemento que se quieren colocar en pantalla y recorre los vectores previamente creados y seleccion a una posicion del vecto al azar para colocar la rana. 

# Genetic Puzzle

## GeneticAlgorithm

Esta clase encargada de llevar a cabo el algoritmo genético, el método principal donde lo lleva a cabo es MÉTODO

### MÉTODO

Funciona de equis manera y este es el ejemplo de cómo se utiliza:




