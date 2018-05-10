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


