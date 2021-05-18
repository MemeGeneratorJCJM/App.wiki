

***
## Idea principal 💡
Quisimos crear este generador de memes ya que nos parecía un proyecto divertido a la par que interesante, ya que estas imagenes generadas por lo que la cultura popular considera gracioso, se han convertido en el día a día tanto de usuarios que consumen contenido audiovisual como de aquellos profesionales que se dedican a crearlo, por lo que vimos un amplio alcance para el futuro de la aplicación.
***
## Descripción de la aplicación
Esta aplicación tendrá la esquematica que siguen las aplicaciones de generar contenido.
* Pantalla de login: con el formulario de inscripción, de no poseer una cuenta se puede acceder mediante el botón de registro a la pantalla/formulario de registro.
* Pantalla editor de memes, donde el usuario puede editar memes bajados de la red o subir una imagen para editarla y subirla como meme
* Pantalla buscador de memes: en esta pantalla podemos buscar los memes subidos por la comunidad para bajarlos y editarlos con la app
* Pantalla datos Usuario: en esta pantalla se pueden visionar los datos de los memes que ha subido el usuario

***

## Tecnologias Usadas
* [NodeJS](https://nodejs.org/es/) - Entorno de ejecución de JavaScript
* [Cordova](https://cordova.apache.org/) - Framework de desarrollo para la aplicación
* [MySQL](https://www.mysql.com/) - Gestor de la BD relacional
* [PostgreSQL](https://www.postgresql.org/) - Gestor de la BD relacional
* [Heroku](https://www.heroku.com/) - PaaS que gestiona la API
### ¿Porqué estas tecnologias?
* NodeJS y Cordova son los entornos para desarrollar una aplicación multiplataforma que mejor se adecuan a nuestras necesidades, ademas de ofrecernos muchas funcionalidades y personalización.
* MySQL nos facilita mucho la gestión de la persistencia de datos ya que no buscamos una estructura de datos muy compleja
* Cambiamos de MySQL a PostgreSQL ya que no podiamos crear una base de datos accesible desde fuera del propio dispositivo (localhost) ya que la mayoria de servicios eran de pago y heroku nos facilitaba una herramienta para gestionar PostgreSQL
* Heroku nos permite no tener que pensar en como será la infraestructura que la componga ya que ella misma se encarga por software de gestionarla, lo cual nos permite obtener mas tiempo para la creación de codigo.


