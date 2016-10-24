# **Diagrama Entidad-Relación Sistema Seguridad**
![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/E-R%20%20Seguridad.png)
***
# **Tabla Usuario**

![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/segu.tusuario.png)
##**Descripción:**  
Estructura que se encarga de almacenar los campos comunes a un usuario  que son nick o cuenta y la contraseña  que van a ser exigidos para poder ingresar a los sistemas que el E.R.P. gestiona.

***

# **Tabla Rol**

![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/segu.trol.png)
##**Descripción:**  
Estructura que almacena los datos de los roles gestionados por el E.R.P, cuyos roles permiten a un usuario poder manipular los sistema, tareas como INSERTAR, MODIFICAR, ELIMINAR datos a los cuales tiene acceso de  acuerdo a al cargo que desempeña el Usuario.

***

# **Relacion Usuario-Rol**

![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/segu.tusuario_rol.png)
##**Descripción:** 
Relación que permite la asignación  de Roles a un Usuario para poder realizar tareas asignadas por medio de Entidad Rol.

***

# **Tabla Subsistema**
![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/segu.tsubsistema.png)
##**Descripción:** 
Relación que permite almacenar datos de los sistemas actuales, por ejemplo sis_presupuestos, sis_adquisiciones, sis_organigrama, sis_parametros.

***

#**Relacion entre las tablas** 
#**tsubsistema-tfuncion-tgui-trol**
![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/r_segu.tsubsistema.png)
##**Descripción:** 

# **Relación Tipo Árbol** 
![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/Relasion%20arbol.png) 
##**Descripción:** 
En la tabla gui se guarda toda las interfaces de los sistemas, la tabla estructura_gui se almacena si la interfaz se encuentra activo o inactivo donde en la relación de tipo árbol id_gui es el hijo y fk_gui es el padre. 

# **Verificar Registro**
![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/verificar%20registro%20.png)
##**Descripción:**    
La relación de las tablas rol y gui_rol donde los sistemas tiene un ajax donde busca la relación.  
 
# **Procedimiento Almacenado**    
![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/Esdado.png)
##**Descripción:** 
La relación de la tablas función y subsistema  es el estado del framework.    

# **Transacciones Procedimientos**   
![prueba](https://github.com/kplian/pxp/blob/master/sis_seguridad/docs/img/transacciones.png)
##**Descripción:** 
La tabla procedimiento esta relacionado con la tabla funciones donde esta relaciona a mas de una interfaz relacionado con la tabla procedimiento_gui para dar permisos a las interfaces para cada usuario tabla rol_procedimiento_gui relacionado con procedimiento_gui.