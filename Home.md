# Metaheurística GRASP para TSP

## Qué se intenta resolver
El problema del viajante de comercio (TSP – travelling salesman problem) trata de determinar el camino que debe seguir un comerciante que, con origen y destino en la misma ciudad, tiene que visitar n ciudades intermedias de modo que la distancia recorrida sea mínima.  
Como hoy en día no se conoce ningún algoritmo que resuelva en tiempo polinomial este problema, recurrimos a utilizar esta metaheurística de GRASP que, si bien no nos dará siempre el valor óptimo, fue programada de forma tal que nos genere soluciones cercanas al mismo en tiempo polinomial.

## Pre-requisitos
- Python 3.10
- dependencias del proyecto: numpy y mathplotlib.

## Cómo funciona
Para correr este proyecto se deberá:
1. Elegir del directorio `./recursos` la instancia de grafo que desee ejecutar, o en su defecto, crear uno y colocarlo en dicha carpeta, respetando el formato de los que se encuentran allí.
2. Elegir una ciudad de origen.
3. En el root del proyecto ejecutar `py main.py [_nombre_archivo_] [_ciudad_inicial_]` 
Podrá ir viendo por consola los distintos puntajes obtenidos en cada iteración de GRASP y la cantidad de iteraciones de búsqueda local realizadas para esa iteración de GRASP.
Al finalizar la ejecución, se guardará en el directorio `output` el puntaje y el circuito del mejor resultado obtenido y, a su vez, se le abrirán dos gráficos, uno que representa la cantidad de iteraciones GRASP contra el puntaje obtenido en cada una, y la otra la cantidad de iteraciones de búsqueda local contra el puntaje obtenido en cada una. Dichos gráficos poseen una interfaz para poder explorarlos en detalle. Adicionalmente, puede optar por guardar los gráficos generados en la carpeta `output` seteando la variable `guardar_graficos` en el archivo `main.py` en True (por defecto se encuentra en False).  
Ejemplo:
> py main.py d198 0  
> [#198] puntaje greedy: 38251.5721360292  
> [#198] puntaje búsqueda local: 16667.59103569119  
> [#198] iteraciones en búsqueda local: 140  
> 
> [#197] puntaje greedy: 31999.47148442694  
> [#197] puntaje búsqueda local: 16817.45370307013  
> [#197] iteraciones en búsqueda local: 125  
> ...  

Gráficos generados:  
![image](https://user-images.githubusercontent.com/57112653/177480794-b1108128-43ef-454a-a2d2-1b641309587d.png)  
![image](https://user-images.githubusercontent.com/57112653/177480953-1f26b350-d20e-4bf0-9afd-c95337fe0012.png)
