**Descripción del proyecto**

El proyecto consiste en el desarrollo de un programa de software para la creación de diagramas lógicos a partir de compuertas lógicas. En este se muestran una serie de compuertas lógicas básicas para la creación de los primeros diagramas. También incluye la opción de guardar los diagramas creados en un nuevo objeto que funcionará como otra compuerta lógica nueva. Al terminar de armar el diagrama el programa ofrece una opción de mostrar los resultados de las salidas en formato de ceros y unos para las diferentes entradas ingresadas por el usuario.

**Lista de características**

La interfaz del programa deberá contener las siguientes características mínimas:
1. Un menú donde se dispongan las compuertas lógicas básicas: AND, OR, NOT, NAND, NOR, XOR y XNOR.
2. Un menú donde se dispongan las compuertas guardadas por el usuario.
3. Una tabla donde el usuario pueda ingresar valores, de 1 y 0, para las entradas del circuito y a partir de estas se muestren los resultados.
4. Un panel a donde se puedan arrastrar las compuertas lógicas. Al estar aquí, las compuertas mostraran sus respectivos códigos para las entradas y salidas, tipo i<número> para entradas y  o<número> para salidas.
5. Una linea de unión con un color aleatorio entre dos compuertas, cuando se conectan.
6. Dos botones, uno para guardar un diagrama en una compuerta personalizada y otro para iniciar la simulación del circuito.

De forma interna, el programa deberá ser capaz de realizar las siguientes tareas:
1. Realizar el cálculo en base a los valores ingresados por el usuario y tomando en cuenta el tipo de compuerta, y devolver la respuesta correspondiente.
2. Guardar en un archivo de texto el diseño de las compuertas personalizadas del usuario, a partir del tipo de cada compuerta y su posición respecto a un punto de origen.
3. Enlazar dos o más compuertas cuando se realiza la conexión entre estas utilizando el concepto de listas enlazadas y considerando cada compuerta como un nodo.


