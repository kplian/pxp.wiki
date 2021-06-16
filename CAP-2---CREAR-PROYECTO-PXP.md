### 1. Comandos necesarios para crear un proyecto

Dar permisos a apache en los siguientes folders

```setfacl -R -m u:apache:wrx your_path_of_project/uploaded_files```

```setfacl -R -m u:apache:wrx your_path_of_project/reportes_generados```

**despues de crear tu proyecto con sus configuraciones debes ejecutar esto: **

```chcon -Rv --type=httpd_sys_rw_content_t your_path_of_project```



### 2. Comandos psql para crear database y usuario en postgresql:

iniciamos postgres ```su postgres -```

entramos a psql ```/usr/pgsql-12/bin/psql```

crear data database: ```CREATE DATABASE dbname WITH ENCODING='UTF-8';```

crear usuario db: ```CREATE USER dbname_conexion WITH PASSWORD 'dbname_conexion';```

Modificar Rol: ```ALTER ROLE dbname_conexion SUPERUSER;```

salir de postgres pgsql: ```\q```

exit del bash: ```exit```

### 3. Configuraciones Globales
** Crear archivo con el nombre de ** ```DatosGenerales.php"``` dentro de ```pxp/lib```.
puedes usar ```DatosGenerales.sample.php```
con el comando 

```cp DatosGenerales.sample.php DatosGenerales.php```

Modificar las variables:
```$_SESSION["_FOLDER"] = "/name_of_project/";```

``` $_SESSION["_CONTRASENA_CONEXION"]       = "dbname_conexion" ;```
 
```$_SESSION["_BASE_DATOS"]= "dbname";```

crear el archivo en tu root folder ```sistemas.txt```

Comando para restaurar database:


```cd your_path_of_project/pxp/utilidades/restaurar_bd```

```su postgres -```

```./restaurar_todo.py ```

elegir la opción restaurar todo

