#Web servís RES en PXP

#RES

REST describe un conjunto de principios de la arquitectura por el cual los datos se pueden transmitir a través de una interfaz estandarizada (por ejemplo, HTTP). RESTO no contiene una capa adicional de mensajería y se centra en las reglas de diseño para la creación de servicios sin estado. Un cliente puede acceder al recurso mediante el único URI se devuelve y una representación del recurso. Con cada representación nuevo recurso, se dice que el cliente para transferir estado. Si bien el acceso a los recursos REST con el protocolo HTTP, la dirección URL del recurso sirve como el identificador de recursos y GET, PUT, DELETE, POST y HEAD son las operaciones HTTP estándar que se deben realizar en ese recurso.

#PXP archivos

estos archivos puedes 
#[DESCARGAR](https://github.com/kplian/pxp/blob/master/documentacion/img/pxp.rar)

este descargara un rar con todo los contenidos 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/wb1.png)


esto es lo que contiene el rar 
para la programación
 
![](https://github.com/kplian/pxp/blob/master/documentacion/img/wb.png)

#USO DE REST
##ejemplo slider

para esto debemos buscar sobre que trabajar para ello descargue una plantilla y les marcare el área donde  vamos a trabajar 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/wb2.png)

esta es la planilla 

después agregare nuestros archivos a la plantilla


![](https://github.com/kplian/pxp/blob/master/documentacion/img/wb4.png)

una vez agregados a estos los llama para utilizar sus funciones 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/wb5.png)

ubico el área de código de mi slider para poder trabajar sobre el 
 
acá ya lo tengo ubicado 

![](https://github.com/kplian/pxp/blob/master/documentacion/img/wb3.png)

sobre este escribiré una etiqueta **script** para comenzar  a programar y poner lo siguiente 

```javascript

   <script>

              ajax_dyd.data = {start: "0", limit: "50", sort: "orden", dir: "DESC"};
              ajax_dyd.type = 'POST';
              ajax_dyd.url = 'pxp/lib/rest/portal/Slider/listarSlider';
              ajax_dyd.dataType = 'json';
              ajax_dyd.async = true;
              ajax_dyd.peticion_ajax(function (callback) {



                var m = '';
                $.each(callback.datos,function(k,v){
                    m+='<li><img src="'+ajax_dyd.ruta_dinamica+'uploaded_files/sis_portal/Slider/'+v.nombre_archivo+'.'+v.extension+'" alt="" /><div class="banner mp-ban-1"><span class="row-1">putting our</span><span class="row-2">heart &amp; soul</span><span class="row-3">into the field</span></div></li>';
                });
                $("#items_slider_pxp").append(m);
                $('.mp-slider')._TMS({
            show:0,
            pauseOnHover:false,
            prevBu:'.mp-prev',
            nextBu:'.mp-next',
            duration:1000,
            preset:'simpleFade',
            pagination:false,//'.pagination',true,'<ul></ul>'
            pagNums:false,
            slideshow:7000,
            numStatus:false,
            banners:'fade',// fromLeft, fromRight, fromTop, fromBottom
            waitBannerAnimation:false
        })      


            });


```

con este código ya tenemos una respuesta desde nuestro **PXP** cual ira tomando las imágenes de nuestro **PXP**
