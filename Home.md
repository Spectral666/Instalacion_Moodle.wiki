# Instalación Moodle 3.10.1+ en Windows 10
## Requisitos previos
Para poder instalar Moodle en local, deberemos de tener un servidor local el cual nos permita crear una base de datos, ya que Moodle utiliza php y MySQL con MariaDB, para ello le dejo un enlace donde explico el proceso de instalación de xampp y su respectiva base de datos: [Instalación de XAMPP y creación de database](https://github.com/Spectral666/UF3A4-worpress/wiki/Documentaci%C3%B3n-Instalaci%C3%B3n-Wordpress-LOCAL).

![](https://camo.githubusercontent.com/fcc0fe2aae0a3c98c7276055a0b8e3e14cb62f2ecf264dfe43fad50e66df2cb2/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f656e2f7468756d622f372f37382f58414d50505f6c6f676f2e7376672f32303070782d58414d50505f6c6f676f2e7376672e706e67)

## Pasos a seguir:
### Descarga de Moodle:
Nos dirigiremos a la pagina oficial de Moodle, al apartado de Downloads. https://download.moodle.org/releases/latest/.
Descargaremos la versión que muestro en la imagen y en nuestro caso el archivo .zip.
![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/Descargademoodle.PNG)

### Donde ubicamos moodle?
Una vez hayamos descargado el .zip deberemos de descomprimir el archivo y como veréis se nos quedará una carpeta con el nombre de "Moodle". Y una vez descomprimido, deberemos de ubicar la carpeta en nuestro htdocs de nuestro xampp.

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/Descompresionmoodle.PNG)
![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/Ubicacionmoodle.PNG)

### Comenzamos!!!
Ponemos en marcha nuestro xampp, habiendo creado nuestra base de datos para Moodle, como explico en mi otra Wiki. En nuestro navegador ponemos localhost y entramos en la carpeta de Moodle.

### Primeros pasos
* **Selección de idioma:** lo primero que nos aparecerá será la selección de idioma, en nuestro caso seleccionaremos el español.

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/Selecciondeidioma.PNG)

* **Selección de las rutas:** en este paso, nosotros dejaremos las rutas tal y como vienen ya, en vuestro caso si os sale distinto, lo configuráis de tal manera que vuestra ruta sea "http://localhost/moodle", el resto tal y como está:

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/rutas.PNG)

* **Tipo de base de datos:** este paso es muy importante, debemos de poner que sea de tipo MariaDB:

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/basededatos.PNG)

### Ajustes de base de datos
En este apartado deberemos de poner cual es el servidor de la base de datos, que es localhost. **MUY IMPORTANTE** poner el nombre de la base de datos que deberemos de haber creado previamente para nuestro Moodle (recuerdo que lo podéis ver en mi otra docuementación de Wordpress). Y como dato importante también, deberemos de iniciar sesión con el usuario root, sin contraseña. Y el prefijo de las tablas lo dejaremos con mdl_.

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/7parametrosmoodle.PNG)

Aceptamos los términos y condiciones de Moodle:

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/8terminosmoodle.PNG)

### Posible ERROR en la configuración de XAMPP para los requisitos de Moodle
En mi caso no ha sucedido los errores, porque lo cambié previamente. Pero es muy probable que en los requisitos de la instalación de Moodle, aparezcan ciertos parámetros que necesitan ser cambiados para poder usarlo y continuar con la instalación de Moodle.
Para arreglar estos errores, que se deben a una configuración que se ha de hacer en nuestro servidor localhost de xampp.

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/12error.PNG)

Para ello, nos dirigiremos a nuestro panel de xampp y en la configuración de xampp, presionaremos en "PHP(php.ini)"

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/9error.PNG)

Una vez dentro, nos abrirá un documento de texto, donde buscaremos y quitaremos el punto y coma inicial de los parámetros subrayados en las imágenes de abajo. A continuación guardamos los cambios.

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/10errorintl.PNG)
![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/11errorsoap_xmlrpc.PNG)

Cuando hayamos cambiado los parámetros de xampp, recargamos la página y os tendrá que aparecer todo perfecto, y cuando bajemos para continuar, nos aparecerá lo que se muestra en la imagen de abajo.
![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/13requisitos.PNG)

Una vez hecho todo lo anterior, se nos comenzará a instalar, y esperaremos a que nos aparezca lo siguiente.

### Configuración de Usuario
En este apartado, ya habremos instalado Moodle, en este momento deberemos de crear un usuario. Aquí lo configuráis a vuestra manera.

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/15usuarionombre.PNG)

### Ajustes de la página central
Aquí simplemente deberemos de poner un nombre a la página, podemos poner una descripción a nuestro gusto...

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/16nombre%20del%20sitio.PNG)

### INSTALACIÓN COMPLETADA
Y ya estaría!!! Habiendo configurado todo lo anterior deberíamos de tener instalado ya correctamente Moodle en nuestro servidor local!!!

![](https://github.com/Spectral666/Instalacion_Moodle/blob/main/17final.PNG)