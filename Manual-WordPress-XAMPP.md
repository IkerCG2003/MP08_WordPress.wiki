# **_Hola buenas, os voy a explicar como instalar WordPress en local_**

## Esta instalación está hecha en Windows 10.

### Instalación XAMPP

Lo primero que tenemos que saber sobre WordPress son los requisitos necesarios para poder utilizar esta aplicación. WordPress necesita una serie de aplicaciones externas para funcionar, estas aplicaciones son: PHP, MySQL y HTTPS. Otra opción es utilizar XAMPP, que incluye estas tres en uno. Nosotros hemos optado por utilizar XAMPP. Para descargar XAMPP iremos a la página oficial de la descarga: https://www.apachefriends.org/es/download.html

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/xampp.PNG)

Una vez descargado, lo iniciamos. Tendremos que seleccionar los componentes que queramos que tenga XAMPP, de la pestaña Server activamos MySQL, de la pestaña Program Languages clicamos en PHP y phpMyAdmin.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/1.%20Selector%20de%20componentes.PNG)

Una vez añadidas las funciones, tendremos que seleccionar la ruta donde queramos que se instale. Se nos instalará en el disco C:.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/2.%20Ruta%20instalaci%C3%B3n.PNG)

Después seleccionamos el idioma, nosotros lo pondremos en inglés, porque es el que mas manejamos.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/3.%20Selecci%C3%B3n%20idioma.PNG)

En la siguiente pestaña nos darán la opción de instalar BITNAMI para mejorar la experiencia con XAMPP, pero no nos interesa, asique desmarcamos la opción.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/4.%20Aplicaciones%20Externas.PNG)

Y empezará la instalación

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/5.%20Instalando....PNG)

Una vez descargado, iniciamos MySQL y Apache. Para hacerlo clicamos en "Start".

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/6.%20iniciar%20apache%20y%20sql.PNG)

### Instalación WordPress

Ahora vamos a descargar WordPress. Para descargarlo vamos a la página web de WordPress y descargamos la versión más reciente (a día de hoy es la 5.6).

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/17.%20descargar%20wordpress.png)

Se nos descargará una carpeta comprimida, la ponemos en el escritorio y la descomprimimos. 

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/8.%20comprimir%20y%20descomprimir%20y%20cambiar%20nombre.PNG)

Lo que tenemos que hacer es cambiar el nombre de la carpeta descomprimida a "m8wordpress" (por ejemplo) y la ponemos en la siguiente ruta: C:>XAMPP>htdocs.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/9.%20ponemos%20el%20archivo%20descomprimido%20en%20esa%20ruta.PNG)

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/m8wordpress.png)

En las capturas podemos ver la ruta y carpeta llamada "m8wordpress" dentro.

### Configuración WordPress
Para poder hacer esto debemos entrar en: localhost/phpmyadmin, clicaremos en crear tabla, le ponemos un nombre, en nuestro se llamará "blog_travel".

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/captura1-phpmyadmin.PNG)

Ahora, lo que tenemos que hacer es ir a cualquier navegador y buscar: localhost/blog_travel (en mi caso, ya que mi carpeta se llama así).

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/10.%20en%20el%20navegador%20buscamos%20lo%20siguiente.png)

Una vez puesta la dirección anterior, nos redirige a la pestaña de configuración de WordPress, en la que tenemos que cumplir con una serie de pasos para poder acceder a nuestro sitio. **Esto está configurado desde nuestra perspectiva, es decir, con nuestros datos**.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/11.%20deber%C3%ADa%20de%20salirnos%20esto.png) 

Ahora tendremos que ponerle un nombre a la base de datos, un nombre de usuario, el anfitrión  de la base de datos y el prefijo de la tabla. El prefijo es con lo que empezará la tabla. **Ejemplo: _wp_nombredelatabla_**.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/12.%20en%20mi%20caso%20lo%20relleno%20as%C3%AD.png)

Una vez rellenados los campos, empezará la instalación.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/13.%20le%20damos%20a%20instalar.png)

Y clicamos en "Envía". Nos enviará a una pestaña donde tendremos que ejecutar una instalación. 

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/13.%20le%20damos%20a%20instalar.png)

Una vez instalado, tenemos que  ponerle nombre a la base de datos, un nombre de usuario y una contraseña y el correo electrónico para poder acceder a ella. **Esta relleno con nuestros datos**

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/Captura2-basedatos.PNG)

Para comprobar que se ha creado, vamos a cualquier navegador y ponemos: localhost/blog_travel. Podremos editarla y ponerle una categoría.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/Captura.PNG)

Y ya se habría instalado.

### GLOSARIO

**Front End**: El front end es directamente lo que el usuario ve de tu web cuando entra en www.tuweb.com

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/front%20end.jpg)

**Back End** : El back end sería el panel de mandos de tu nave, desde donde controlas lo que quieres mostrar en tu web.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/back%20end.jpg)

**DataBase** : Conjunto de datos en una estructura coherente y accesibles de la página web, de modo que cualquiera de estos datos puede ser extraída del conjunto y actualizada, sin afectar ni la estructura del conjunto ni los otros datos.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/base%20datos.png)

**Htdocs** : Es la carpeta que se crea cuando instalamos xampp en el directorio C:/xampp, es donde se guarde la información de nuestra web.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/htdocs.PNG)

**php** : Lenguaje de programación que utiliza WordPress.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/php.png)

**PhpMyAdmin** : Es una herramienta de administración. Aquí es donde crearemos las bases de datos de WordPress.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/phpmyadmin.PNG)

**Role** : Son las cosas que puede hacer cada usuario según su función. WordPress tiene 5 roles con funciones diferentes.

Super Admin --> Quien cuenta con acceso a la característica de administración de la red de blogs completa. (Referencia: Crear una red -en inglés).

Administrador --> Quien tiene acceso a todas las características de administración de un sitio en particular.

Editor --> Quien puede publicar y editar entradas, propias y de otros usuarios.

Autor --> Quien puede publicar y editar sus propias entradas.

Colaborador --> Quien puede escribir y editar sus propias entradas pero no publicarlas.

Subscriptor --> Quien solamente puede editar su perfil.

![](https://github.com/IkerCG2003/MP08_WordPress/blob/main/roles.jpg)

**Web Server** : Es un servidor que guarda HTML.

**Widget** : Un widget es una aplicación que de normal está abierta en el escritorio que te facilita su uso







