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


## Funciones
Formato de funciones: `$('#mi-div').kGrid('nombre de la función','objeto parámetro')`

### Funciones disponibles

##### recargar
Recargar la grilla haciendo una petición AJAX con los parametros de `data`.

###### Formato del parámetro
El parámetro reemplaza la configuración del data . Es opcional y en caso de omisión se mantiene la configuración previa. 

##### pagina
Cargar a la grilla los datos de la página especificada.

###### Formato del parámetro
El parámetro es requerido y puede tener uno de los siguientes valores:
- "primera"
- "anterior"
- "siguiente"
- "ultima"
- El número de la página específica que desea cargarse.

##### buscar
Filtrar los resultados bajo cierto criterio o _clave_ de búsqueda.

###### Formato del parámetro
	{
	    data: 'clave de busqueda global (requerido)',
	    reglas: [
	             field: 'nombre del campo (requerido)',
	             data: 'opcional, por defecto toma el valor de aux.data',
	             op: 'opcional, por defecto cn'
	         ]
	    groupOp: 'opcional, por defecto es AND'
	}

##### seleccionar
Seleccionar todas las entradas indicadas en el parámetro, sólo se puede utilizar cuando está habilitada la opción `seleccionable`.

###### Formato del parámetro
Array con los ids de las entradas a seleccionar.

##### agregar
Agregar nueva entrada a la grilla.

###### Formato del parámetro
Objeto que se agregará al final de la página actual, en caso de omisión se agregará una entrada vacía editable al principio de dicha página.


## Data
Información accesible con jQuery: `$('#mi-div').data('opción de data')`

### Opciones para Data

##### datos
Retorna un objeto donde los objetos recibidos en la página actual se mapean a sus respectivos identificadores únicos o Primary Keys.

##### totalDatos
Cantidad total de entradas.

##### pagina
Página actual.

##### totalPaginas
Cantidad total de páginas.

##### seleccionados
Retorna el array de ids de las entradas seleccionadas. Solo funciona en el formato simple y cuando `seleccionable=true`.

## Personalización

### Temas
Para personalizar la apariencia de kGrid se cuenta con soporte para temas. Para aplicar un tema en particular sólo se debe importar una hoja de estilos (css) en el \<head\>. 

#### Crear tu propio tema
Para crear tu propio tema solo debes reescribir el código del tema por defecto.

	.kgrid .kbtn {
		cursor:pointer;
	}

	.kgrid .kbtn:hover {
		background:#ECECF0;
		border:1px solid #cacaca;
	}

	.kgrid h2 {
		padding-bottom:10px;
	}

	.kgrid .kscore {
		width:0;
		height:0;
		border:1px solid #999;
		background:#ECECF0;
		font-size:1.7em;
		margin-left:10px;
		overflow:hidden;
		border-radius:50%;
	}

	.kgrid .kscore p {
		margin-top:25%;
	}

	.kgrid .kscore small {
		font-size:.5em;
	}

	.kgrid .klabel {
		margin-top:20px;
	}

	.kgrid .kaccion {
		margin-left:15px;
	}

	.kgrid .kpagina {
		overflow:hidden;
		padding-top:2px;
	}

	.kgrid .kpagina input {
		text-align:center;
		margin:0 5px;
	}