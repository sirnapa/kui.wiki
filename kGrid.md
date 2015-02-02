KGrid es una librería javascript que responde a las necesidades más comunes de listado, edición y selección. Busca ser una alternativa para [Jqgrid](http://www.trirand.com/blog/) en los proyectos desarrollados con Bootstrap, en consecuencia el formato requerido para los servicios es el mismo que el de dicho plugin.

Se centra en las opciones de edición rápida y las tarjetas de información. En esta etapa de desarrollo ya cuenta con soporte parcial para responsive design, especialmente en el tipo grilla. 

## Parámetros

#### Requeridos
***

##### url
URL del servicio para listar objetos de la clase.


##### id
Nombre del atributo que será considerado como identificador único o *Primary Key* de la clase.


##### campos
Array de campos de la entidad. [[Ver sección sobre la definición de campos|campos]]


#### Opcionales
***


##### tarjetas
Presentación de los datos con apariencia de tarjetas. Por defecto es `false`.


##### titulos
Presentación de los títulos de cada columna. No se utiliza en el tipo tarjeta. 	Por defecto es `true`.


##### ajax
Tipo de petición. Por defecto es "GET"


##### data
Parámetros a ser enviados en la petición AJAX. Valor por defecto:
    _search:false,
    filters:null,
    page:1,
    rows: 10 // Cuando tarjeta es false rows: 10, caso contrario es 5. 
    sidx:dato.id,
    sord:'asc', 
    todos:false


##### permisos
Habilita las funciones de editar, activar y remover objetos. Soporta dos valores posibles:
* Booleano: Habilita acciones predeterminadas para los permisos.
* Función: Habilita acciones personalizadas para los permisos.

Los permisos son:

###### editar
Acción predeterminada: Habilitar la edición rápida "inline"

###### guardar
Función para guardar tras la edición inline. También puede ser un string con la URL a un servicio POST.

###### agregar
Función o URL de un servicio POST para guardar nuevas entradas, en caso de omisión se llama al permiso de guardar.

###### activar
No tiene acción predeterminada

###### remover
Acción predeterminada: Remueve el objeto solo de la vista actual (no persiste el cambio)


##### botones
Lista de objetos para incluir botones adicionales para cada entrada. Cada objeto de la lista debe tener los siguientes elementos:

###### comentario
*Requerido*. Texto para el tooltip

###### icono
*Requerido*. ícono a mostrar

###### enlace
href o enlace del a, por defecto Javascript:void(0);

###### mostrar
`function(item){},` Función que define cuando muestrar el botón.

###### onclick
`function(item){},` Función onclick, recibe como argumento al item

###### atributos
Objeto con los atributos para el *a* 

    atributo1: 'valor',
    atributo2: 'valor',...


##### estado
Función que debe retornar `true` cuando se mostrará el objeto como activo, y `false` cuando será identificado como un objeto deshabilitado. Por defecto:

    function(){return false}; 


##### seleccionable
Habilitar la casilla de selección múltiple en la primera columna. Solo funciona en el formato simple. Por defecto es false.


##### seleccionados
Lista de elementos marcados como pre-seleccionados. Solo funciona en el formato simple y cuando seleccionable=true.


##### loadComplete
Función adicional que se llama al terminar la carga de los objetos.

##### paginador
*id* del div que se utilizará como paginador. En caso de omisión kGrid crea un div paginador debajo de la grilla.

##### onclick
Se aplica cuando se hace click en la entrada. Si es un string se asume que es una url, también puede ser una función.

##### ondblclick
Se aplica cuando se hace doble click en la entrada. Sólo puede ser utilizado cuando no hay la orden "onclick". Puede tener uno de los siguientes valores:
* Booleano: Cuando es true, llama al permiso de "editar".
* Función: `function(){ /* Acción personalizada aquí */ };`
