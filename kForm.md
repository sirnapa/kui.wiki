KForm es una librería javascript que genera formularios html en base a una serie de definiciones.

Se centra en la implementación rápida de formularios. Se encuentra en las primera etapa de desarrollo.

## Parámetros


### Requeridos
***

##### submit
Función o servicio que se ejecutará al guardar o finalizar (submit) el formulario.

Acepta dos tipos de valores:
* String. Sería la url al servicio (por defecto POST) al que se llamará enviando como atributos los campos visibles en el formulario.
* Function. Una función que recibe como argumento el formulario serializado, es decir un objeto que tiene como atributos los campos visibles del formulario.


##### campos
Array de campos de la entidad. [[Ver sección sobre la definición de campos|campos]]


### Opcionales
***

##### origen
Campo que define los datos iniciales del formulario, cuando se omite se considera un formulario de creación. Acepta dos tipos de valores:

* String. URL del servicio (GET por defecto).
* Object. Los datos a utilizar en el formulario.

Valor por defecto: {}


##### ajaxOrigen
Tipo de petición para el servicio de origen. Sólo se utiliza cuando origen es del tipo string. 	Valor por defecto: "GET".


##### dataOrigen
Parámetros a ser enviados en la petición AJAX del servicio de origen. Sólo se utiliza cuando origen es del tipo string. Por defecto es: {}


##### soloLectura
Campo que permite la creación de formularios de solo lectura (fieldset=disabled). Su valor por defecto es `false`.


##### ajaxSubmit
Tipo de petición para el servicio de submit. Sólo se utiliza cuando submit es del tipo string. 	Por defecto es "POST".


##### botonSubmit
id del botón (o clase de los botones) que se utilizarán para hacer submit al formulario. En caso de omisión kGrid crea un botón debajo del formulario.


##### loadComplete
Función adicional que se ejecuta al terminar la carga de los objetos. 

##### afterSubmit
Función adicional que se ejecuta al finalizar la acción definida en [submit](#submit)