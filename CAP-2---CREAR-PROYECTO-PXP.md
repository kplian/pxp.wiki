Comandos necesarios para crear un proyecto

Dar permisos a apache en los siguientes folders

```setfacl -R -m u:apache:wrx your_path_of_project/uploaded_files```

```setfacl -R -m u:apache:wrx your_path_of_project/reportes_generados```

**despues de crear tu proyecto con sus configuraciones debes ejecutar esto: **

```chcon -Rv --type=httpd_sys_rw_content_t your_path_of_project```


Comando para restaurar database:

``` your_path_of_project/pxp/utilidades/restaurar_bd/./restaurar_todo.py ```