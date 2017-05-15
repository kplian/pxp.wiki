#Maestro Detalle

(tenemos un vídeo ecuatorial  acá https://www.youtube.com/watch?v=uUVevOzYDy4)

para generar el maestro detalle necesitamos diferenciar las tablas fuertes de las débiles

**TABLAS FUERTES**

la entidad fuerte es independiente, osea su existencia no depende de otra entidad.
es decir eta no depende te tener datos de otra para poder utilizarse 

**TABLAS DÉBILES**

la entidad débil, depende de otra entidad, y se dividen en dos categorías:
es decir que esta tabla consta de datos de otras entidades para su existencia

una vez entendido esto paso a mostrar un maestro detalle cual verán dos interfaces combinadas
donde mi tabla fuerte es **BANCO** y mi tabla débil es **CUENTAS**


![](https://github.com/kplian/pxp/blob/master/documentacion/img/md1.png)

**INTERFAZ FUERTE**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-2.png)


**INTERFAZ DÉBIL**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-3.png)



para empezar debemos ingresar al aptana e ir donde nuestros archivos y ejecutar nuestras vistas que usaremos 
y agregar el código necesario para poder crear nuestro maestro detalle 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-4.png)

#AGREGAR CÓDIGO A LA INTERFAZ FUERTE

todo lo que se ve en la imagen son los datos que se llena para unir las dos interfaces


1. la **url** es la dirección completa de nuestro sistema 

2. el **TITLE** es el titulo que le damos a la interfaz

3. el **WIDTH** es la proporcion del tamaño que le darás a la interfaz 

4. el **cls** es la clase de la vista que estas agregando 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-6.png)

#AGREGAR CÓDIGO A LA INTERFAZ DÉBIL

en el débil de la misma forma se debe agregar dos condicionales siclo if  cual manejara las funciones de los valores iniciados y la pagina

como lo verán en la imagen con el id_banco de la tabla fuerte 


![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-5.png)

#Agregación de código en el **CONTROL**

En la siguiente imagen se agrega esto al control que se encuentra en: 


![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-10.png)


**usaremos el control de la interfaz débil**


![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-11.png)

este pedazo de código es el que trabajara con el control de los datos de la tabla débil y de la tabla fuerte 


![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-7.png)

un detalle muy importante en la parte marcada que veran es uno de los errores mas frecuentes por que no lo ponen o ponen otro alias 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-12.png)

para identificar nuestro alias correcto debemos irnos a la función **SEL** de esta tabla

![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-13.png)

tomar en cuenta 
```
cub.id_banco 

```

 
Este trozo de código permite en evaluar los parámetros   del menú  si esta activo o inactivo 
si creamos un maestro de detalle de esta tabla débil debemos bloquear su menú parra que solo 
funcione en el maestro detalle 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-9.png)


para ello lo cambiamos por este codigo que lleva la funcion



```
this.bloquearMenus();

```




![](https://github.com/kplian/pxp/blob/master/documentacion/img/md-8.png)

una vez bloqueado la barra de  menu de la tbla debil podemos dar por terminada la crecion del maestro etakke