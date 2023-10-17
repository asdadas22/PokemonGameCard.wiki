# Que es una SPA
Es una aplicación o pagina web que tiene solo una pagina la cual va actualizando su contenido en base a las necesidades del usuario. Esta dividida en 2 *partes Back y Front. Esto aumenta la complejidad del desarrollo ya que se deberá aprender un framework extra para poder manejar front (JS), pero dando así un mejor control y manejo de la información.

## ¿Que ventajas tiene trabajar con una aplicación SPA?
* El proyecto funciona de una manera mas eficaz, ya que no tiene que esperar la respuesta de un servidor para modificar el html/vista
* Al ser un proyecto separado entre BACK y FRONT se pueden generar aplicaciones mas complejas.
* Es mucho mas fácil consultar al backend. Al solo esperar una respuesta (por lo general) en formato JSON es mas rápido manejar estos datos


# Ciclo de vida de un componente en angular
Cada componente creado consta de 8 etapas, sin contar el constructor. Cada uno de estos pasos en el ciclo de vida me ayudan a controlar de distintas maneras el componente.
Estas etapas están divididas en 2 principales partes: Las que afectan al componente **padre** y las que afectan a los componentes **hijos** (en caso de tener claramente)

* ngOnChanges: Etapa que se ejecuta cuando se detecta en el componente tanto padre como hijo un cambio de algun elemento de tipo input.
* ngOnInit: Paso el que se utiliza principalmente para inicializar la data que utilizara el componente.
* ngDoCheck: Este paso es similar a ngOnChange con la diferencia que solo detecta cambios del componente donde se declara.
* ngAfterContentInit: Etapa que se llama cuando se muestra cualquier tipo de contenido dentro de la vista HTML.
* ngAfterContentChecked: Se llama posterior a la detección de todos los eventos de cambios en un componente.
* ngAfterViewInit: evento que se ejecuta una vez realizado el render completo del componente.
* ngOnDestroy: Metodo que se ejecuta antes de la destrucción total del componente.
<img width="583" alt="image" src="https://github.com/asdadas22/PokemonGameCard/assets/72568695/2ccdedf4-0334-40b9-a48f-3cccd05cc2fd">
