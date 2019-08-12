# 3.3 comboBox en PXP

Buenos dias, tardes o noches. sea cual sea la hora en la que estes viendo esta wiki :game_die: 

Hoy vamos a generar comboBox en el Framework PXP, para ello tenemos que tener un sistema creado, con sus vistas y todo eso. tambien tener creada su base de datos en SQLPostgre. Por mi cuenta cree dias atras un sistemas llamado sis_almacen  con el alias 'al'en el que le cree 3 tablas.
estas tablas, llamadas categoria, marca y producto. La tabla producto es la que recibirá de las tablas categoria y marca, sus descripciones mediante un comboBox. estas tablas tienen  que tener datos llenados para esto.

Bueno empecemos!

En esta imagen pueden observar mi pequeño sistema almacen, en el estan esas 3 tablas que mencione anteriormente.Principalmente la interfaz de producto.

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo1.png)

en esta imagen pueden ver que me muestra este error que se debe a que no tengo el codigo del comboBox.ahi mismo lo indica. pero no se alarmen, no hay drama. eso es lo que vamos a corregir.

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo2.png)

Bien, lo que vamos a hacer ahora es entrar al PostgreSQL y buscar el alias de schema de mi sistema este alias es el llamado 'al'.Buscamos dentro de sus funciones  el producto_sel. Siendo este el que recibirá los datos de las otras dos tablas con ayuda del comboBox.


![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo3.png)

entramos en ese archivo para editar la consulta.

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo4.png)

dentro del panel objeto en la bandeja función de PostgreSQL, presionamos en la barra donde se encuentra la flecha verde y asi la ampliamos para tener una mejor vista del código y luego buscamos por donde se encuentre la consulta 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo5.png)

ahora bien, podemos hacer join pero es mejor copiar y pegar en el editor, es mas amigable a la hora de editar, entonces copiamos

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo6.png)

buscamos en el menú superior Tools -> Show Sql Editor o si gustan presionan F12

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo7.png)

pegamos la consulta que copiamos del producto_sel

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo8.png)

bueno acá, ya agregue las líneas que son necesarias para hacer join.
1º escribimos los join (lo que esta en la parte baja de la imagen)
    Comenzamos escribiendo join, seguido del prefijo de nuestro SISTEMA. En mi caso, el prefijo de mi sistema es 'al' seguido de '.' y el nombre de la tabla la cual queremos hacer join a ella le bautizamos con algun nombre que hace referencia a dicha tabla (tmarca -> mar) es mejor mantenerlo igual que el alias por las dudas. seguido de 'on' el nombre con el que bautizamos a la tabla '.' para lo que sigue tenemos que tener el mismo campo en ambas tablas (tproducto ->> id_marca, tmarca ->> id_marca) seguido del id en comun con la otra tabla(id_marca)  '=' el nombre con el que se bautizo la tabla producto, pueden ver que esta como 'pro' seguido del '.' e id en comun. recuperando lo que queremos con ayuda de sus id. 
Lo mismo para categoria.

2º declaramos los nombre arriba.

Como ya escribi antes, 'cat' hace referencia a la tabla tcategoria, asi la bautice. Al igual que 'mar' que hace referencia a la tabla tmarca. 
Comenzamos escribiendo el nombre con el que bautizamos a la tabla (mar)  seguido del nombre del campo que queremos obtener (mi tabla tmarca tiene los datos id_marca y nombre, por ello escribo nombre que es el que nos interesa) seguido de 'as ' y descripcion de lo que vamos a recibir (desc_marca) . lo mismo para categoría.

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo9.png)

ejecutamos esta consulta

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo10.png)

Nos indica que todo salio bien

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo11.png)

volvemos a la pestaña Edit y copiamos todo, desde el select hasta pro.id_marca. Todo para compilarlo en el sel_producto

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo12.png)

vamos a reemplazar la anterior consulta, que fue la que seleccionamos en un principio.

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo13.png)

lo que esta en recuadro vamos a seleccionar

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo14.png)

copiamos 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo15.png)

vamos un poco abajo buscando una pequeña consulta

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo16.png)

reemplazamos, vamos donde dice Compile

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo17.png)

le damos a Commit y hasta aca llego PostgreSQL, nos pasamos al Aptana

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo18.png)

Buscamos la carpeta de nuestro sistema 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo19.png)

Dentro de modelo, editamos en MODProducto.php 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo20.png)

copiamos esa linea de codigo  y cambiar los datos que son necesarios,estos datos tienen que ser iguales que los que escribimos en el sel_producto (desc_categoria, desc_marca)

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo21.png)

esas dos lineas son las que tenemos que tener, luego guardamos con Ctrl+S

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo22.png)

Ahora entramos en la vista de Producto.php para seguir editando el codigo

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo23.png)

aca estoy marcando donde debemos cambiar o agregar datos para recibir la categoria en nuestra tabla producto

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo24.png)

Y aca para recibir de la tabla marca

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo25.png)

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo26.png)

Aca ya escribi como deberia quedarles si tuviesen el mismo sistema, en la url por ejemplo escribimos la ubicación del metodo que puede mostrarnos los nombres en este caso categoria.
  

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo27.png)

ahora estoy en la ubicacion exacta de donde recibo la lista de categorias registradas (sis_almacen/control/Categoria/listarCategoria)

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo27-1.png)

lo que tocamos solo es el nombre, id y desc, tambien la url

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo28.png)

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo29.png)

Aca tambien le agregamos el desc_categoria y desc_marca. estos tienen que ser iguales a lo que escribimos en la consulta

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo30.png)


![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo31.png)

Guardamos y nos dirigimos al framework para ver nuestro resultado

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo32.png)

entramos a la tabla producto, nuestro comboBox ya deberia listarnos las categorias y marcas. Actualizamos

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo33.png)

volvemos a entrar a la tabla producto

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo34.png)

Dentro de Producto agregamos un nuevo producto 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo35.png)ç

Y bien nos lista las categorias

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo36.png)

y aca nos lista las marcas

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo37.png)

lo guardo

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo38.png)

y lo tenemos registrado.

![](https://github.com/kplian/pxp/blob/master/documentacion/img/combo39.png)