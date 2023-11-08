## ¿Qué es el store de ngrx?
El store es una de las partes principales de la estructura de NGRX, El cual contiene la información necesaria para que un proyecto lleve acabo sus distintas funciones. Se podría decir que es el corazón de este controlador de estados.
## ¿Como podemos manipular el store?
El store es parte de un estado (state) dentro de esta estructura y una de las reglas mas importantes es que no debe ser manipulado directamente, por lo cual ngrx dispone de acciones (actions), Las cuales me permiten cambiar de forma controlada que parte del store quiero modificar mediante un reducer. El reducer es como el portero... el cual recibe la acción con el estado actual del store, devolviendo el nuevo estado en caso de que haya sido cambiado.


## Ventajas y desventajas de navegar con route de ngrx
* Una de las principales **ventajas** que se puede encontrar al momento de navegar, es que podemos despachar acciones al momento de cambiar a una ruta distinta. Lo que me da la posibilidad de manipular el store mediante otra acción. Por ejemplo. cambiando la ruta X a la ruta Y puedo obtener de la misma URL información relevante que me permitirá accionar distintos efectos disparados por la acción de cambio de ruta.
* Así mismo una de las grandes **desventajas** (a mi parecer), es que cada vez que haga un cambio de url independientemente si lleva datos relevantes, despachare una acción que puede estar condicionada a un efecto el cual no hará nada ya que solo quiero cambiar de ruta haciendo que se hagan llamados innecesarios.
 
