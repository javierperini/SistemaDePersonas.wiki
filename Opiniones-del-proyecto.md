## ¿Como arranque el proyecto?

Lo primero que hice fue setupear el proyecto con django, instalar todas las dependencias y poder levantar un servidor. Después empece haciendo tests de los requerimientos que tenia que cumplir, y a partir de esos tests fui construyendo las cosas que me faltaban( Ya sea views, urls, templates, objectos, etc.).
Desde esta manera se me hizo mas fácil tener los objetivos en claro y hacia donde iba a ir. 
El ciclo termina cuando agrego los estilos o javascript que hacen falta para completar el comportamiento en el cliente.

## Que haría si tuviera mas tiempo.
Primero que nada trataría de que el circuito de registrar una persona y agregarle una imagen este unificado y sea como un formulario paso a paso (Tipo cuando compras una entrada de cine que primero te pide la peli, después las asientos y por ultima los datos de la tarjeta), esto mejoraría mucho la experiencia del usuario y hace que la creación y la subida de imagen sean parte de un mismo proceso.

> Registrar el usuario -> Pedir datos del usuario -> Pedir imagenes -> Cerrar pedido

También trataría de meter algún tipo de unicidad en los usuario para que no crear usuario repetidos, esto lo haría pidiendo el numero de documento (el dni es único, por suerte).
Metería unos filtros para las lista de usuarios así el que lo use puede buscar por un campo determinado.

## Lo que arreglaría si tuviera mas tiempo
* Me gustaría limpiar requeriments porque tengo muchas dependencias que no termine usando.
* Poder arreglar los archivos estáticos, porque Django no me los estaba tomando y pedir mucho tiempo con eso, por eso los códigos js estan el html, entiendo que eso esta mal pero no tenia otra forma ya que no tenia mas tiempo para cerrarlo.
* También me falto hacer que se puedan subir multiples imágenes y no solo una, y verificar los formatos de las imágenes

## Actualización 14/5/18

### Agregar imágenes por ajax en momento de la creación
En realidad el problema no es de dificultad sino que lleva mucho mas tiempo. La gran "dificultad" de hacerlo asincronicamente es que tenes que tener un id para identificar a quien pertenece esas imágenes, entonces si los post van por separado, necesitas a la hora de enviar las imágenes el id de la persona que estas creando, y como "la estas creando" no lo tenes.

### ¿como lo harías?
Yo creo que se debería enviar el post con los datos de la persona y una vez que termine ese proceso enviaría las imágenes por un post ajax.
Seria algo como, enviar el post por formulario normal, tomaria la respuesta del form( me tiene que venir con el id de la persona creada) con una función de jquery que se llama `.done(function ...` y en esta función le pondría el código para enviar las imágenes.

La funcion seria algo maso menos asi
`$(form).submit().done(function(data) {  postAjaxDeImagenes(data.id) })`

El proceso
> creo la persona -> envió el id de la persona creada -> Con el id de la persona envió las imágenes por ajax

Con esto hago que en la creación se puedan enviar las imágenes y lo hago de manera asincronica.


