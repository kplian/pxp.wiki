#Generar una vista en PXP 

para generar una vista debemos crear un sistema primero POR LO cual el nos  mostrara el siguiente formulario para llegar a el primero debemos ingresar a **SEGU** como muestra la imagen 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/C8.png)

una vez ya desplegado el menu ingresar a **procesos** don de estará la pestaña **sistema**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/C9.png)

nos mostrara una lista de todos los sistemas ya creados dentro de nuestro **
PXP** en el cual podemos crear uno nuevo, modificar o eliminar

![](https://github.com/kplian/pxp/blob/master/documentacion/img/C10.png)

este es el formulario donde se ingresa los datos obligatorios para crear un nuevo sistema 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/C11.png)

una vez llenados los datos podemos ver que fue agregado en la lista de sistemas ya existentes 

Continuando una vez creado nos vamos a nuestro **SQL MANAYER POSGRES**
donde veremos que en nuestro schemas creo un grupo con el  prefijo **bn**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/D1.png)

luego crearemos una tabla con el lenguaje **sql** dentro de este esquema  

![](https://github.com/kplian/pxp/blob/master/documentacion/img/D2.png)

una vez ejecutada nos creara nuestra tabla con nuestros datos mas los datos que hereda del frameworck 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/D3.png)

ya creada nuestra tabla **Generaremos** su código por el frameworck

ingresaremos al **generador** de esta manera 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G1.png)

una vez dentro veremos una lista donde se encuentra ya todo lo generado con el nombre del sistema que pertenece y la respectiva tabla del sistema

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G2.png)

generaremos código para nuestra tabla con este pequeño formulario cual pide información obliga torea para generar 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G4.png)


una vez ya llenado el formulario se nos agrega ala lista 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G5.png)

se selecciona de lista y se va a la pestaña de arriba para poder generar el código

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G3.png)

una vez ya generado nos vamos al aptana etudio donde ya estando conectados al pxp 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G7.png)

 podamos encontrar nuestra carpeta 
y poder editar lo siguiente nos crea cada archivo con la palabra **gen** por defecto la cual debemos ir borrando de cada uno de nuestros archivos 


![](https://github.com/kplian/pxp/blob/master/documentacion/img/G8.png)

una vez borrados pasamos a abrir las funcione que se encuentran en la carpeta **funciones** que esta en **base**

este es el archivo **ime**
![](https://github.com/kplian/pxp/blob/master/documentacion/img/G9.png)


este es el archivo **sel**
![](https://github.com/kplian/pxp/blob/master/documentacion/img/G10.png)

ambos archivos debemos copiarlos en un **sql**
 y ejecutarlo en  nuestra base de datos 

**1**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G11.png)


**2**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G12.png)

una vez ejecutados los encontraremos de este modo en nuestro gestor de base de datos


![](https://github.com/kplian/pxp/blob/master/documentacion/img/G13.png)

Pasamos a generar la interfaz en nuestro PXP es de la siguiente manera se ingresa  a **sistema** que se encuentra dentro de **segu**


![](https://github.com/kplian/pxp/blob/master/documentacion/img/G14.png)

pero a hora seleccionamos el sistema y nos vamos al botón interfaces para poder crear una  


![](https://github.com/kplian/pxp/blob/master/documentacion/img/G15.png)

donde nos mostrara la siguiente ventana donde esta el menú de navegación donde encontraremos nuestro sistema 
y crearemos la interfaz


![](https://github.com/kplian/pxp/blob/master/documentacion/img/G16.png)

**2**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G17.png)

**3**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G18.png)

en el momento de dar en **nuevo** nos mandara al siguiente formulario donde tendremos que llenar los siguientes campos 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G19.png)

de vemos de escribir bien la dirección de nuestro archivo que lo obtenemos por aptana


![](https://github.com/kplian/pxp/blob/master/documentacion/img/G20.png)

ya revisando bien la dirección el nombre de archivo en el PXP ya sera generada nuestra interfaz 
de esta forma 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/G21.png)
