Para este proyecto se desarrolló una lista enlazada, llamada List, de uso general que se utilizó ampliamente en ambos subproyectos

#List

## Aspectos técnicos

### Tipo de lista enlazada
List es una lista doblemente enlazada lo cual facilita operaciones de acceso, inserción y de borrar elementos al final de la lista. De esta manera puede ser utilizada como stack.

### Copy constructor y operator=
Se le hizo overload al copy constructor y al operador de asignación '=' de manera que si estos son utilizados para asignar una lista a otra lista se genera un **deep copy**. Esto hace que sea más sencillo para el usuario no solo crear copias de la lista sino evita errores donde se tengan varios punteros accesando la misma dirección de memoria y cambiándola por lados diferentes.

### Conversión a JSON
Se definieron los métodos _to\_json_ y _from\_json_ en la clase, estos son una característica de la librería nlohmann/json que permite realizar conversiones implícitas entre la lista y objetos json. Al realizar estas conversiones lo que se genera es un json array sin llave donde los elementos son el valor de cada nodo en la lista enlazada. Esto simplifica todos los procesos para transmitir información guardada en una lista a través del medio de json.

### Deconstructor
El deconstructor de la lista llama el método _clear_ de esta, este método vacía la lista completamente dealocando toda la memoria de cada nodo, de esta manera al utilizar la lista no hay que preocuparse del manejo de memoria y se asegura de que esta sea segura en términos de memoria.

## Ejemplos de uso
