#1.3.1 PASOS PARA LA INSTALACION DEL  FRAMEWORCK

Para poder instalar el frameworck es de irse al repositorio en git subido ya el link es [Instalar PXP](https://github.com/kplian/instalador_framework.pxp) donde encontraras paso a paso y los requisitos mínimos para poder instalar 


Elemental primero configurar las tarjetas de red de nuestra maquina virtual 
la **eth0** tiene la siguiente configuracion en

**cd /etc/sysconfig/networck-scripts/ifconf-eth0**


![](https://github.com/kplian/pxp/blob/master/documentacion/img/c1.png)

luego copiar este archivo hacer una copia en la misma ruta 

**cp ifconf-eth0 ifconf-eth1**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/c2.png)

despues configuramos **eth1** de la siguiente forma ya sea con la ip y mascara que tu le otorgues

![](https://github.com/kplian/pxp/blob/master/documentacion/img/c3.png)

Para esta operación la realizaremos por la herramienta putty  cual lo puedes [DESCARGAR](http://www.putty.org/)de aquí

**En el bloke que dice HOST NAME FOR IP ADDRESS se coloca la IP de nuestra máquina virtual**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/5.1.png)

**Dándonos una consola a si y nos conectamos**

cual al pricipio nos pedira el usuario root
luego pondremos la contraseña de la maquina

![](https://github.com/kplian/pxp/blob/master/documentacion/img/5.2.png)


de este modo terminando el ingreso a nuestra maquina podremos empezar a instalar el PXP

empezamos a insertar los comandos de acuerdo a los pasos que indica en la página

**1**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/5.3.png)

**2**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/5.5.png)

**3**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/5.6.png)

**4**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/5.7.png)

**5**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/5.8.png)

**6**

![](https://github.com/kplian/pxp/blob/master/documentacion/img/5.9.png)



Ya el PXP estará instalado y listo para utilizar y empezar a usarlo 