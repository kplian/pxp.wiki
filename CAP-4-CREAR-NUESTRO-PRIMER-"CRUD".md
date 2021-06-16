Para la creación de una vista se debe embeber javascript en un archivo php para poder acceder a todos los recursos necesarios.
### paso 1: crear un esquema ejecutando en postgres o creando un sistema desde interfaz (seguridad->procesos->sistema->nuevo sistema)
```
CREATE SCHEMA cur;
```

### paso 2: crear una tabla con herencia tabla pxp
este script se debe guardar en el patch0001.sql
```
CREATE TABLE cur.tmy_file (
                                              id_my_file SERIAL,
                                              some_field varchar(255),
                                              CONSTRAINT pk_tmy_file__id_my_file PRIMARY KEY(id_my_file)
) INHERITS (pxp.tbase);

```


### paso 3: crear nuestra funcion sel y ime.
la función sel es para obtener datos (SELECT) y la función ime es para INSERTAR, MODIFICAR, ELIMINAR.

función sel cur.ft_my_file_sel.sql
```

CREATE OR REPLACE FUNCTION "cur"."ft_my_file_sel"(    
                p_administrador integer, p_id_usuario integer, p_tabla character varying, p_transaccion character varying)
RETURNS character varying AS
$BODY$
/**************************************************************************
 SISTEMA:        cur
 FUNCION:         cur.ft_my_file_sel
 DESCRIPCION:    alguna descripción
 AUTOR:          (admin)
 FECHA:            17-04-2020 01:54:37
 COMENTARIOS:    
***************************************************************************
 HISTORIAL DE MODIFICACIONES:
#ISSUE                FECHA                AUTOR                DESCRIPCION
 #0                17-04-2020 01:54:37      Favio Figueroa                     Created
 #
 ***************************************************************************/

DECLARE

    v_consulta            varchar;
    v_parametros          record;
    v_nombre_funcion       text;
    v_resp                varchar;

BEGIN

    v_nombre_funcion = 'decr.ft_liquidacion_sel';
    v_parametros = pxp.f_get_record(p_tabla);

    /*********************************    
     #TRANSACCION:  'CUR_MYFILE_SEL'
     #DESCRIPCION:    Consulta de datos
     #AUTOR:        Favio Figueroa
     #FECHA:        17-04-2020 01:54:37
    ***********************************/

    if(p_transaccion='CUR_MYFILE_SEL')then


        begin

           v_consulta:= 'select tmf.id_my_file,
						tmf.estado_reg,
						tmf.some_field,
						tmf.id_usuario_reg,
						tmf.fecha_reg,
						tmf.usuario_ai,
						tmf.id_usuario_ai,
						tmf.id_usuario_mod,
						tmf.fecha_mod,
						usu1.cuenta as usr_reg,
						usu2.cuenta as usr_mod
                         FROM cur.tmy_file tmf
                         inner join segu.tusuario usu1 on usu1.id_usuario = tmf.id_usuario_reg
                         left join segu.tusuario usu2 on usu2.id_usuario = tmf.id_usuario_mod
                          where  ';

--Definicion de la respuesta
            v_consulta:=v_consulta||v_parametros.filtro;
            v_consulta:=v_consulta||' order by ' ||v_parametros.ordenacion|| ' ' || v_parametros.dir_ordenacion || ' limit ' || v_parametros.cantidad || ' offset ' || v_parametros.puntero;

            --Devuelve la respuesta
            return v_consulta;

        end;

    /*********************************
     #TRANSACCION:  'CUR_MYFILE_CONT'
     #DESCRIPCION:    Conteo de registros
     #AUTOR:        Favio Figueroa
     #FECHA:        17-04-2020 01:54:37
    ***********************************/

    elsif(p_transaccion='DECR_LIQUI_CONT')then

        begin
            --Sentencia de la consulta de conteo de registros
            v_consulta:='select count(tmf.id_my_file)
                        FROM cur.tmy_file tmf
                         inner join segu.tusuario usu1 on usu1.id_usuario = tmf.id_usuario_reg
                         left join segu.tusuario usu2 on usu2.id_usuario = tmf.id_usuario_mod
                          where  ';

            --Definicion de la respuesta
            v_consulta:=v_consulta||v_parametros.filtro;

            --Devuelve la respuesta
            return v_consulta;

        end;

else
					     
		raise exception 'Transaccion inexistente';
					         
	end if;
					
EXCEPTION
					
	WHEN OTHERS THEN
			v_resp='';
			v_resp = pxp.f_agrega_clave(v_resp,'mensaje',SQLERRM);
			v_resp = pxp.f_agrega_clave(v_resp,'codigo_error',SQLSTATE);
			v_resp = pxp.f_agrega_clave(v_resp,'procedimientos',v_nombre_funcion);
			raise exception '%',v_resp;
END;
$BODY$
LANGUAGE 'plpgsql' VOLATILE
COST 100;
ALTER FUNCTION "cur"."ft_my_file_sel"(integer, integer, character varying, character varying) OWNER TO postgres;


```




```
<?php
/**
 *@package pXP
 *@file myfile.php
 *@author  (Favio Figueroa)
 *@date 17-04-2021 01:54:37
 *@description Archivo con la interfaz de myfile
HISTORIAL DE MODIFICACIONES:
#ISSUE				FECHA				AUTOR				DESCRIPCION
#0				17-04-2020		        (favio figueroa)				CREACION
*/

header("content-type: text/javascript; charset=UTF-8");
?>
<script>
</script>
```

### Paso 2:

dentro de ```<script>```
```
Phx.vista.myFile=Ext.extend(Phx.gridInterfaz,{

	constructor:function(config){
		this.maestro=config.maestro;
    	//llama al constructor de la clase padre
		Phx.vista.myFile.superclass.constructor.call(this,config);
		this.init();
		this.load({params:{start:0, limit:this.tam_pag}})
	},
			
	Atributos:[
		{
			//configuracion del componente
			config:{
					labelSeparator:'',
					inputType:'hidden',
					name: 'id_of_your_table'
			},
			type:'Field',
			form:true 
		},
		{
			config:{
				name: 'estado_reg',
				fieldLabel: 'Estado Reg.',
				allowBlank: true,
				anchor: '80%',
				gwidth: 100,
				maxLength:10
			},
				type:'TextField',
				filters:{pfiltro:'your_alias_table.estado_reg',type:'string'},
				id_grupo:1,
				grid:true,
				form:false
		},
		
		{
			config:{
				name: 'some_field',
				fieldLabel: 'some_field',
				allowBlank: true,
				anchor: '80%',
				gwidth: 100,
				maxLength:255
			},
				type:'TextField',
				filters:{pfiltro:'your_alias_table.some_field',type:'string'},
				id_grupo:1,
				grid:true,
				form:true
		},
		{
			config:{
				name: 'usr_reg',
				fieldLabel: 'Creado por',
				allowBlank: true,
				anchor: '80%',
				gwidth: 100,
				maxLength:4
			},
				type:'Field',
				filters:{pfiltro:'usu1.cuenta',type:'string'},
				id_grupo:1,
				grid:true,
				form:false
		},
		{
			config:{
				name: 'fecha_reg',
				fieldLabel: 'Fecha creación',
				allowBlank: true,
				anchor: '80%',
				gwidth: 100,
							format: 'd/m/Y', 
							renderer:function (value,p,record){return value?value.dateFormat('d/m/Y H:i:s'):''}
			},
				type:'DateField',
				filters:{pfiltro:'your_alias_table.fecha_reg',type:'date'},
				id_grupo:1,
				grid:true,
				form:false
		},
		{
			config:{
				name: 'id_usuario_ai',
				fieldLabel: 'Fecha creación',
				allowBlank: true,
				anchor: '80%',
				gwidth: 100,
				maxLength:4
			},
				type:'Field',
				filters:{pfiltro:'your_alias_table.id_usuario_ai',type:'numeric'},
				id_grupo:1,
				grid:false,
				form:false
		},
		{
			config:{
				name: 'usuario_ai',
				fieldLabel: 'Funcionaro AI',
				allowBlank: true,
				anchor: '80%',
				gwidth: 100,
				maxLength:300
			},
				type:'TextField',
				filters:{pfiltro:'your_alias_table.usuario_ai',type:'string'},
				id_grupo:1,
				grid:true,
				form:false
		},
		{
			config:{
				name: 'usr_mod',
				fieldLabel: 'Modificado por',
				allowBlank: true,
				anchor: '80%',
				gwidth: 100,
				maxLength:4
			},
				type:'Field',
				filters:{pfiltro:'your_alias_table.cuenta',type:'string'},
				id_grupo:1,
				grid:true,
				form:false
		},
		{
			config:{
				name: 'fecha_mod',
				fieldLabel: 'Fecha Modif.',
				allowBlank: true,
				anchor: '80%',
				gwidth: 100,
							format: 'd/m/Y', 
							renderer:function (value,p,record){return value?value.dateFormat('d/m/Y H:i:s'):''}
			},
				type:'DateField',
				filters:{pfiltro:'your_alias_table.fecha_mod',type:'date'},
				id_grupo:1,
				grid:true,
				form:false
		}
	],
	tam_pag:50,	
	title:'My File',
	ActSave:'../../sis_yourproject/control/MyFile/insertarMyFile',
	ActDel:'../../sis_yourproject/control/MyFile/eliminarMyFile',
	ActList:'../../sis_yourproject/control/MyFile/listarMyFile',
	id_store:'id_of_your_table',
	fields: [
		{name:'id_of_your_table', type: 'numeric'},
		{name:'estado_reg', type: 'string'},
		{name:'some_field', type: 'string'},
		{name:'id_usuario_reg', type: 'numeric'},
		{name:'fecha_reg', type: 'date',dateFormat:'Y-m-d H:i:s.u'},
		{name:'id_usuario_ai', type: 'numeric'},
		{name:'usuario_ai', type: 'string'},
		{name:'id_usuario_mod', type: 'numeric'},
		{name:'fecha_mod', type: 'date',dateFormat:'Y-m-d H:i:s.u'},
		{name:'usr_reg', type: 'string'},
		{name:'usr_mod', type: 'string'},
		
	],
	sortInfo:{
		field: 'id_of_your_table',
		direction: 'ASC'
	},
	bdel:true,
	bsave:true
	}
)
```
