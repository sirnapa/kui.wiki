Los campos son objetos que definen cada atributo que poseen las entidades que se utilizan tanto en [[kGrid|kgrid]] como en [[kForm|kform]]

    nombre: '',          		// (requerido) nombre del atributo
    titulo: '',
    tipo: '',            		// Solo para tipo tarjeta, opciones: encabezado, destacado o score
    ancho: '',			// No se utiliza en el tipo tarjeta
    atributos: {			// Atributos para el input 
        atributo1: 'valor',
        atributo2: 'valor',...
        data-creable: true 	// El campo será editable siempre en el formulario de agregar entrada
    },
    formato: function(){}		// Función para mostrar algo distinto a lo recibido del servicio