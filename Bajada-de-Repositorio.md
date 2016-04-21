 Este manual es para bajar repositorios en git
para ello tenemos que tener instalado previamente el framework pxp

<img href="///E:/IMAGES/kp/2.png" with="300px" height="250">

Tambien tenemos que tener encendido nuestro centOS

Comenzamos entrando o estando dentro de la ubicacion /var/www/html/kerp/
luego, dentro de esta ubicacion escribimos el comando 'git clone https://github.com/usuario/sis_example.git'
esperamos a que termine de clonar y nos dirigimos al archivo 'sistemas.txt' el cual se encuentra dentro de la ubicacion en la que estamos(/var/www/html/kerp/)
editamos con vi seguido del nombre del archivo 'sistemas.txt'
ahi dentro agregamos el nombre del sistema 
../../../sis_example/

luego continuamos con la restauracion de la base de datos

vamos a pxp/utilidades/reataurar_bd/

dentro de esta ubicacion le damos el comando 'su postgres -'
luego restauramos la base de datos con './restaurar_todo.py'
va a tardar un poco y cuando termina de restaurar le damos exit para salir




