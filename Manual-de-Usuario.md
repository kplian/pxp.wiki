#Manual de Usuario

##INTRODUCCION

El sistema de Parámetros tiene como objetivo principal el de concentrar los datos básicos intrínsecos para todos los sistemas, evitando el doble registro de datos en los diferentes módulos; como ser las Monedas, Tipos de cambio, unidades de medida, financiadores, etc.

##MANEJO DE FORMULARIOS Y GRILLAS
-   Grillas

A continuación se detalla las funcionalidades generales de las grillas de datos y de los formularios de ingreso de datos. Todas las interfaces de todos los sistemas tienen las mismas características, pudiendo tener más acciones representados por botones en la barra de herramientas, y campos específicos en los formularios.

![](https://github.com/kplian/pxp/blob/master/documentacion/img/mu1.png)

1. Pestaña: pestaña contenedora de la interfaz. La x en el extremo permite cerrar la pestaña seleccionada.
2. Guardar: Opción que permite almacenar los datos modificados de la grilla en la base de datos.
3. Nuevo: Botón que despliega una ventana emergente para el registro de una nueva Gestión.
4. Editar: opción que despliega ventana emergente con los datos del registro seleccionado de la grilla, y permite realizar la modificación del mismo.
5. Eliminar: opción para eliminar de la base de datos el registro seleccionado. El sistema solicitará la confirmación de la eliminación.
6. Actualizar: botón que al ser presionado actualiza la información cargada en la grilla de datos.
7. Exportar: opción del sistema que da la posibilidad de exportar la información de la grilla en dos de los formatos más utilizados: PDF y CSV.
8. Columnas de la grilla: las columnas desplegadas tienen varias opciones; pueden cambiarse de orden con drag and drop, ordenarse ascendente o descendentemente haciendo click sobre la columna deseada, ocultar o mostrar columnas y filtrar datos por una o la combinación de varias columnas.
9. Numeración de las filas: la grilla genera un correlativo automático al conjunto de datos desplegado.
10. Barra de Paginación: el sistema para ser más efectivo y rápido obtiene los datos por página para no sobrecargar el servidor, y esta barra permite navegar entre páginas, teniendo flechas intuitivas para la navegación.
11. Total de registros: despliega el total de registros del conjunto de datos, es decir, la cantidad de registros de todas las páginas.

- Formulario de ingreso de datos

![](https://github.com/kplian/pxp/blob/master/documentacion/img/mu2.png)

1. Título del formulario.
2. Botón para maximizar la ventana.
3. Botón para cerrar la ventana descartando cualquier dato.
4. *: el asterisco significa que el dato es de registro obligatorio
5. Mensajes de error de validación: cuando algún campo no cumpla con alguna validación, el sistema despliega el o los mensajes de error debajo del campo del formulario y de color rojo. Mientras existan errores de este tipo no puede almacenar ningún cambio.
6. Guardar + Nuevo: botón que previamente valida que se hayan registrado los datos obligatorios, y luego almacena los datos en la base de datos, manteniendo abierta la ventana reseteando el valor de todos los campos del formulario.
7. Guardar + reset: botón que previamente valida que se hayan registrado los datos obligatorios, y luego almacena los datos en la base de datos, manteniendo abierta la ventana reseteando el valor de todos los campos del formulario.
8. Guardar + Duplicar: botón que previamente valida que se hayan registrado los datos obligatorios, y luego almacena los datos en la base de datos, manteniendo abierta la ventana y conservando los valores de los campos del formulario.
9. Guardar: botón que previamente valida que se hayan registrado los datos obligatorios, y luego almacena los datos en la base de datos, y cierra la ventana del formulario.
10. Declinar: botón para cancelar la grabación del nuevo registro, luego cierre de la ventana del formulario.

Interfaces

###1. GESTION

La lógica general del sistema ERP es anualizada para el manejo de los parámetros de todos los sistemas y de la información en si. La Gestión es el parámetro único a nivel del sistema que indica la fecha de inicio y finalización del periodo empresarial.

![](https://github.com/kplian/pxp/blob/master/documentacion/img/mu3.png)

1. Generar Periodo Subsistema: opcion que genera la gestion y periodos para los sistemas nuevos o creados recientemente.
2. Periodos: Cada gestion está compuesta por períodos; esta grilla despliega los datos de la Gestión seleccionada en el maestro. Estos registros se crean automaticamente al crear la Gestion. Solo tiene habilitada las opciones de lectura.
3. Periodo Subsistema: despliega el estado, si está abierto cerrado, de los periodos por cada subsistema, del período seleccionado.
4. Gestión: lista de seleccion de una gestión especifica.
5. Cerrar Período: opcion para cerrar el periodo de un subsistema.

![](https://github.com/kplian/pxp/blob/master/documentacion/img/mu4.png)

1. Empresa: lista de seleccion de las empresas registradas.
2. Gestion: definicion de la gestion a registrar.
3. Moneda: lista de seleccion de las monedas registradas. Define la moneda base de la nueva gestion.
4. Estado: estado del registro de la gestion nueva.

###2. Centro de Costo
El centro de costo es un concepto financiero que, sin embargo, es utilizado por los diferentes módulos con insumo inicial para una generación automática de movimientos contables.