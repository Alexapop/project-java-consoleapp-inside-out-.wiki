# Arquitectura

El proyecto **Mi Diario – Inside Out** está organizado siguiendo los principios de **Clean Architecture**. La aplicación separa la lógica de negocio, los casos de uso, las implementaciones técnicas y la interacción con el usuario.

Para la interfaz de consola se utiliza el patrón **MVC (Modelo–Vista–Controlador)**.

## Capas de la aplicación

### Domain

Es el núcleo de la aplicación y no depende de las demás capas.

Contiene:

- Las entidades principales del negocio:
  - `Moment`
  - `Emotion`
- Los contratos de persistencia:
  - `MomentRepository`
  - `PasswordRepository`

Esta capa representa los datos y las reglas fundamentales del diario.

### Application

Contiene los casos de uso que definen las operaciones disponibles en la aplicación:

- Añadir un momento.
- Modificar un momento.
- Eliminar un momento.
- Consultar todos los momentos.
- Filtrar momentos por emoción.
- Filtrar momentos por mes y año.
- Crear una contraseña.
- Autenticar al usuario.
- Exportar momentos.

También contiene los DTO utilizados para recibir datos y devolver resultados:

- `CreateMomentRequest`
- `UpdateMomentRequest`
- `MomentResponse`
- `AuthenticateUserRequest`
- `AuthenticateUserResponse`

Los casos de uso dependen de las interfaces definidas en `Domain`.

### Infrastructure

Contiene las implementaciones técnicas de las interfaces definidas en el dominio.

- `InMemoryMomentRepository`, que almacena los momentos en memoria utilizando una colección.


### Presentation

Gestiona la interacción con el usuario mediante la consola.

Contiene:

- `ConsoleView`: muestra los menús, presenta los resultados y recoge los datos introducidos por el usuario.
- `MomentController`: recibe las acciones del usuario, transforma los datos de entrada y ejecuta los casos de uso correspondientes.
- `App`: actúa como punto de entrada y configura las dependencias de la aplicación.

## Patrón MVC

Dentro de la capa de presentación se aplica el patrón MVC:

- **Model:** normalmente incluye las entidades, los DTO y los casos de uso. En este proyecto no se implementa como una capa independiente, ya que esta lógica se encuentra en la capa Domain, siguiendo los principios de Clean Architecture.
- **View:** está representada por `ConsoleView`, responsable de mostrar información y recoger datos.
- **Controller:** está representado por `MomentController`, que conecta la vista con los casos de uso.

## Flujo de la aplicación
El flujo previsto para una operación es el siguiente:
`Usuario → ConsoleView → MomentController → Caso de uso → Repositorio`

- `Presentation` depende de los casos de uso de Application.
- `Application` depende de las entidades y de las interfaces de repositorio de Domain.
- `Infrastructure` implementa las interfaces de repositorio definidas en Domain.
- `Domain` no depende de ninguna otra capa del proyecto.
De esta forma, la capa Domain permanece independiente de la consola, del sistema de almacenamiento y de cualquier otro detalle técnico. Esto permite modificar la presentación o la persistencia sin afectar a las reglas principales del negocio.