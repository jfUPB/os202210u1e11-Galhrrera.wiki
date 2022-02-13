# Uso de la memoria en la solución planteada

En general, como desarrolladores tenemos la posibilidad de usar, por decirlo de alguna forma, 3 tipos de memoria:
* Estática
* Heap (montículo)
* Stack (pila)

Para la solución, se contempla la idea de utilizar **Heap** y **Stack**

Durante la solución se reserva espacio en el Heap en las siguientes ocasiones:

1. En el programa principal (main) se reserva un espacio de memoria en el **Heap** para la creación de la lista de eventos. En el método principal se llama al método CreateEventList(), en el que se está reservando un espacio de memoria en el **Heap** del tamaño de un eventList.
2. En diversos métodos (que serán explicados más adelante), cada vez que se crea un evento, se reserva es pacio de memoria en el **Heap** para cada uno de los eventos.

## Crear lista de eventos

Haga click en el link para ver una imagen
[Crear lista de eventos en el método main](https://ibb.co/VTFtYJq)

## Agregar un evento

Para agregar eventos, se contemplan 3 casos:

### Agregar un evento en una lista vacía

Haga click en el link para ver una imagen
[Añadir un evento a una lista vacía](https://ibb.co/GTH3LtT)

Se crea la variable local en el **stack** que apunta a una dirección en la memoria **heap** con el evento. Apunta a este mismo evento como head y como last

### Agregar un evento en una lista con un evento

Haga click en el link para ver una imagen
[Agregar un evento a una lista con un evento](https://ibb.co/QQdZVwV)

El last de la lista apunta al nuevo evento en el **heap**, mientras que el next del evento que ya se encontraba en el **heap** apunta ahora al nuevo evento creado, cuyo next será Null.

### Agregar un evento a una lista con muchos eventos

Haga click en el link para ver una imagen
[Agregar un evento a una lista con varios eventos](https://ibb.co/yh0J4Yr)

El last de la lista apunta al nuevo evento en el **heap**, al igual que el next del anterior evento last. El next del nuevo evento será NUll.

## Preguntar por eventos

Se quiere retornar los eventos de la lsita e imprimir sus nombres

En este caso, se realiza una búsqueda iterativa sobre la lista de eventos, comenzando desde el primero (head) hasta llegar al último evento (cuyo next será null). Lo que hace el método es imprimir en consola los nombres de cada uno de los eventos.

La variable local eventList se encuentra en el **stack**, mientras que los eventos se encuentran en el **heap**.

## Eliminar un evento de la lista

Haga  click en el link para ver una imagen
[Eliminar evento de la lista](https://ibb.co/PWHtgHS)

## Buscar un evento en particular

En este caso, el proceso es muy similar a la pregunta por los eventos, ,solo que en este caso, no se quiere imprimir el nombre de todos los eventos en la lista, sino preguntar si existe un evento en particular e imprimir su nombre si existe u otro mensaje si no es el caso.

Se realiza una busqueda iterativa en el **heap** comparando cada uno de los nombres de los eventos que hay allí con el nombre que se envía como parámetro, el cual está en el **stack**.
Si los nombres coinciden entonces se retornara ese evento desde el **heap** y se imprime su nombre.


## Verificar si se destruye un evento

Este método hace uso de métodos ya explicados, como AddEvent y SearchEvent, por lo que la explicación decada uno de ellas ya debe estar clara. En este método se comparan un par de eventos que se están creando en la memoria **stack** para validar si es posible eliminar un evento que ya está en la lista de eventos.

## Para resumir

En cada uno de los métodos se hace uso de variables locales, cuyo uso de la memoria SIEMPRE será en la memoria **stack**.
Hay unos casos particulares en los que se hace uso de a memoria **heap** del sistema, que es cuando se llaman a los métodos de CreateEvent() y CreateEventList(), ya que en ellos estamos haciendo uso de la memoria de manera manual.
Al final, cuando se elemina un evento definitivamente, o incluso cuando se destruye la lista de eventos, también se está modificando algo en el **heap**, y es que se está liberando la memoria que antes había reservada para ese fin.



