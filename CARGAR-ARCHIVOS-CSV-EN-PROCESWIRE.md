El documento excel (mejor utilizar libre office, porque ya nos lo guarda separándolo con comas )lo hemos de GUARDAR COMO  csv (separado por comas)  

![](http://grabilla.com/0550b-5fd1f609-dc7b-45a7-8ea2-b5ac73005c50.png)

Si partimos de un excel, es posible que al **guardarlo como** no nos lo guarde correctamente, en tal caso podemos o abrirlo con Libre Office o con Sublimetext:  
creando un archivo nuevo en Sublime y arrastrando desde el escritorio el archivo excel.  
Luego tendríamos que cambiar todos los **;** (seleccionar el primero y luego **Ctrl** **d** todos los demás) a **;**  
Lo guardamos en el escritorio para posteriormente exportarlo.  

Luego vamos a la web de processwire y en el buscador ponemos csv  

Entramos en IMPORT PAGES FROM CSV FILES y descargamos el archivo zip  (también podemos copiar el **classname** y lo pegarlo en el lugar correspondiente).  

![](http://grabilla.com/05418-8805e559-b460-4a3d-9961-2ebd554946b9.png)

Volvemos a nuestro processwire y entramos en MODULOS y pegamos el nombre del módulo que obtenemos de la página de la descarga  

![](http://grabilla.com/05418-ede80782-6044-4e65-ba3b-f644ed647d86.png)

![](http://grabilla.com/05418-44d90cf0-3fd8-4384-8743-a7c6acaab3a1.png)

Hacemos clic en DESCARGAR E INSTALAR  

![](http://grabilla.com/05418-c6d79df3-8389-48a6-a9bd-47b1c25f4bf3.png)


![](http://grabilla.com/05418-c88f81be-7629-4753-9e08-1ac9e8a190df.png)

INSTALAR AHORA  

![](http://grabilla.com/05418-4d6b51c6-52af-42f7-b6a5-4c771039afa0.png)

ENVIAR  

Si vamos a CONFIGURACIÓN veremos que el nuevo módulo ya aparece.  

![](http://grabilla.com/05418-ba4705a4-a013-4079-a471-ac11e4591381.png)

Entramos en el nuevo módulo y lo cumplimentamos  

![](http://grabilla.com/05418-e880f1e2-c9ff-4913-863b-b626701001ca.png)

Ahora tendríamos que hacer clic en MORE OPCIONS  

![](http://grabilla.com/0550b-e27479b8-9507-4d29-adc8-b0d4b678d241.png)

![](http://grabilla.com/0550b-129d0df7-242a-44ca-bf39-a67ec8edcf5d.png)

Seleccionamos el archivo a importar y vamos al paso dos  

![](http://grabilla.com/05418-3f059226-8bef-48c4-b101-85e345a76710.png)

En el paso dos tendríamos que conectar los campos de nuestro archivo con los de la plantilla  

![](http://grabilla.com/0550b-61ae0a66-d673-401d-a98f-ee9f4c89c7ca.png)

Aquellos campos que no vinculemos no serán importados.  

Después pulsamos  

![](http://grabilla.com/0550b-bcff7cdb-4c57-4457-9141-410c40b2e46f.png)

Después podremos ver que nos ha importado las páginas (hijos) que hemos solicitado   

![](http://grabilla.com/0550b-21bf5572-e159-4dde-a158-b11f5fd1fcbb.png)

El siguiente paso será ir a crear en php el código que nos vincule todos los hijos con la plantilla padre.  

