Los campos son objetos que definen cada atributo que poseen las entidades que se utilizan tanto en [[kGrid|kgrid]] como en [[kForm|kform]]

##### nombre
*Requerido*. Nombre del atributo


##### titulo
Es opcional, por defecto toma el valor del atributo nombre.


##### placeholder
Es opcional, por defecto toma el valor del atributo titulo


##### mensaje
Es opcional, se utiliza en el tooltip de las validaciones


##### requerido
Es opcional, sirve para validar un campo como requerido. Su valor por defecto es false.

##### oculto
Es opcional, sirve para ocultar el campo del formulario. Por defecto es false.

##### simple
Es opcional, sirve para especificar que no se desea tener icono. Por defecto es true.
No tiene efecto para los tipos fecha, hora, fecha-hora y combo, éstos siempre tendrán íconos.


##### icono
Es opcional, determina el ícono que se mostrará delante del input, debe ser una clase de Font-awesome, pero sin el prefijo "fa-", por ejemplo "at" en lugar de "fa-at".


##### ancho
No se utiliza en el tipo tarjeta ni en kForm.


##### tipo
Es opcional y sus valores posibles se dividen en dos grupos: 

###### Cuando kGrid es tipo tarjeta
Cuando kGrid está configurado con el tipo tarjeta, las opciones para tipo son: 
* encabezado
* destacado
* score

###### kGrid y kForm
Cuando kGrid no es del tipo tarjeta, o si se trata de kForm, las opciones para el atributo tipo son:

* texto (es el tipo por defecto)
* booleano
* numero (enteros)
* decimal 
* archivo
* combo
* fecha
* hora
* fecha-hora


##### atributos
Son los atributos extras que se desean agregar al input

    atributo1: 'valor',
    atributo2: 'valor'

En kGrid puede ser necesario añadir una regla de readonly a un atributo y pretender que éste sí pueda ser editable en los formularios de agregar entrada, para hacer esto posible se dispone del siguiente atributo:

    data-creable: true

El campo será editable siempre en el formulario de agregar entrada, incluso cuando se ha aplicado una regla de solo lectura o *readonly* al campo para los casos de edición.


##### formato
Función para mostrar algo distinto a lo recibido del servicio.


##### opciones
Requerido cuando tipo es "combo", en los otros tipos no tiene utilidad.  Este campo consiste en un objeto con los siguientes atributos:
                           
###### origen
*Requerido*. Puede ser una URL a un servicio o un array con objetos.

###### id
*Requerido*. Se utiliza para definir el atributo "value" de los \<option\>

###### formato
*Requerido*. Puede ser un string con el nombre del campo que se utilizará como dato visible, o  una función que recibirá como argumento un objeto de la lista y en base al mismo podrás formatear la salida visible.

###### ajax
Es Opcional, por defecto GET. Sólo sirve cuando origen es string.


###### data 
Es opcional, son los parámetros que se enviarán al servicio origen, solo tiene utilidad cuando origen es un string. Por defecto tiene el siguiente contenido:
 
    _search: false,
    filters: null,
    page:    1,
    rows:    10,
    sidx:    /* acá va el valor de campo.opciones.id */,
    sord:    asc,
    todos:   true