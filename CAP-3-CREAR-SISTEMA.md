Para crear una vista necesitamos tener una estructura de archivos predeterminada:

```
sis_ejemplo
    base
       funciones
       data000001.sql
       dependencies000001.sql
       patch000001.sql
       schema.sql
    modelo
    control
    vista

```

ejemplo funciones
```
funciones
    esquema.ft_alguna_vista_ime.sql
    esquema.ft_alguna_vista_sel.sql
```


ejemplo Vista:
```
vista
    alguna_vista
        AlgunaVista.php
```

ejemplo Control:
```
control
    ACTAlgunaVista.php
```


ejemplo Modelo:
```
modelo
    MODAlgunaVista.php
```








