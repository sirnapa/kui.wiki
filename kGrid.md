KGrid es una librería javascript que responde a las necesidades más comunes de listado, edición y selección. Busca ser una alternativa para [Jqgrid](http://www.trirand.com/blog/) en los proyectos desarrollados con Bootstrap, en consecuencia el formato requerido para los servicios es el mismo que el de dicho plugin.

Se centra en las opciones de edición rápida y las tarjetas de información. En esta etapa de desarrollo ya cuenta con soporte parcial para responsive design, especialmente en el tipo grilla. 

## Parámetros

### Requeridos
<table class="table table-bordered">
<thead>
<tr>
<th>Campo</th>
<th>Descripción</th>
<th>Valor</th>
</tr>
</thead>
<tbody>
<tr>
<td>
url
</td>
<td>
URL del servicio para listar objetos de la clase.
</td>
<td>
<em>string</em>
</td>
</tr>

<tr>
<td>
id
</td>
<td>
Nombre del atributo que será considerado como identificador único o <em>Primary Key</em> de la clase.
</td>
<td>
<em>string</em>
</td>
</tr>

<tr>
<td>
campos
</td>
<td>
Array de campos de la entidad.
</td>
<td>
[[Ver sección sobre la definición de campos|campos]]
</td>
</tr>
</tbody>
</table>