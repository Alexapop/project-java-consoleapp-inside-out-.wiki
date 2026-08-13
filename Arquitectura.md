El proyecto está organizado siguiendo los principios de **Clean Architecture** y utiliza el patrón **MVC (Modelo-Vista-Controlador)** para la interacción con la consola.

## Capas de la aplicación

### Domain

Contiene las entidades y las reglas principales del negocio. 

### Application

Contiene los casos de uso de la aplicación y coordina la lógica necesaria para realizar las operaciones del diario.

### Infrastructure

Contiene las implementaciones técnicas, como la persistencia y el almacenamiento de los momentos vividos.

### Presentation

Gestiona la interacción con el usuario mediante la consola.

Dentro de esta capa se aplica el patrón MVC:

- **Model:** está representado por las entidades y los casos de uso.
- **View:** muestra la información y recoge los datos introducidos por el usuario.
- **Controller:** recibe las acciones del usuario y las comunica a los casos de uso.

