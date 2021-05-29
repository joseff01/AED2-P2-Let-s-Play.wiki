Para este proyecto se desarrolló una lista enlazada, llamada List, de uso general que se utilizó ampliamente en ambos subproyectos

#List

## Aspectos técnicos

### Tipo de lista enlazada
List es una lista doblemente enlazada lo cual facilita operaciones de acceso, inserción y de borrar elementos al final de la lista. De esta manera puede ser utilizada como stack, aunque igual permito cualquier uso que se le desee darle (como queue o sin estructura específica).

### Copy constructor y operator=
Se le hizo overload al copy constructor y al operador de asignación '=' de manera que si estos son utilizados para asignar una lista a otra lista se genera un **deep copy**. Esto hace que sea más sencillo para el usuario no solo crear copias de la lista sino evita errores donde se tengan varios punteros accesando la misma dirección de memoria y cambiándola por lados diferentes.

### Conversión a JSON
Se definieron los métodos `to_json(json &j, const List<U> &l)` y `from_json(const json &j, List<U> &l)` en la clase, estos son una característica de la librería nlohmann/json que permite realizar conversiones implícitas entre la lista y objetos json. Al realizar estas conversiones lo que se genera es un json array sin llave donde los elementos son el valor de cada nodo en la lista enlazada. Esto simplifica todos los procesos para transmitir información guardada en una lista a través del medio de json.

### Deconstructor
El deconstructor de la lista llama el método _clear_ de esta, este método vacía la lista completamente dealocando toda la memoria de cada nodo, de esta manera al utilizar la lista no hay que preocuparse del manejo de memoria y se asegura de que esta sea segura en términos de memoria.

## Ejemplos de uso

### Genetic Algorithm
En la clase GeneticAlgorithm se guarda como un atributo "List<int>" para guardar en cada objeto GeneticIndividual de cada generación la lista de sus genes. Similarmente se guarda en un atributo "List<GeneticIndividual>" de la clase GeneticPopulation para guardar la lista de todos los individuos. En los algoritmos de selección, crossover y mutación se realizan múltiples copias de las lista, así como reemplazo de valores en las listas de genes para realizar. A continuación se presenta un abstracto del algoritmo de crossover donde se copian y reemplazan datos con frecuencia:
```c++

        List<int> geneListParent1 = geneticPopulation.getIndividualsList()[i].getGeneList();
        List<int> geneListParent2 = geneticPopulation.getIndividualsList()[i+1].getGeneList();
        //Random point using the distribution and the mt engine
        int crossoverPoint = dist(mt);
        //loop to exchange genes
        for (int j = 0; j < crossoverPoint; j++){
            List<int> geneListParent1Copy = geneListParent1;
            geneListParent1.replace(j, geneListParent2[j]);
            geneListParent2.replace(j, geneListParent1Copy[j]);
        }
        //creating a pair of empty individuals to store the gene lists
        GeneticIndividual crossedChild1 = GeneticIndividual(genepoolSize);
        GeneticIndividual crossedChild2 = GeneticIndividual(genepoolSize);

```

### GenerativeImg
GenerativeImg es la clase encargada de recibir la imagen que se le ingresa en la aplicación del algoritmo genético, partirla en trozos y luego ensamblarla en el orden que se indique para mostrar los resultados obtenidos por el algoritmo genético. Esta tiene un atributo `List<QImage> chunks` que se encarga de guardar los segmentos de la imagen y luego se utiliza para reensamblarlos en el método `getFrankenImg(List<int> orderList)`. A continuación se muestra el fragmento de código principal de este método donde se reensambla una imágen cuyo orden de segmentos es definida por otra lista enlazada (de ints) llamada orderList:

    int i = 0;
    for (int rowChunk = 0; rowChunk < rows / blockSizeR; rowChunk++)
    {
        for (int columnChunk = 0; columnChunk < columns / blockSizeC; columnChunk++)
        {
            if (orderList[i] < 0 || orderList[i] >= this->chunks.length())
            {
                throw std::invalid_argument("Error (...)");
            }
            painter.drawImage(columnChunk * blockSizeC, rowChunk * blockSizeR, this->chunks[orderList[i]]);
            i++;
        }
    }
    return frankenstein;

### AstarAlgorithm
En la clase responsable del algoritmo de pathfinding A* se encuentra un atributo `List<ANode> nodes` (donde ANode es un struct definido dentro de la misma clase que represena a un tile en el grid utilizado para el algoritmo). Esta lista se usa a través de la clase para poder no solo darle un índice a cada nodo, sino iterar a través de estos y accesarlos y realizar operaciones sin tener que preocuparse por el manejo de memoria en un heap o errores que pueden llegar a ser sumamente difíciles de encontrar al manejar un array puro de C.