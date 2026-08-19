# Diagrama UML de casos de uso
Este diagrama representa las funcionalidades disponibles para el usuario.El usuario puede crear una contraseña y autenticarse para acceder al diario. Una vez autenticado, puede registrar, consultar, modificar, eliminar, filtrar y exportar sus momentos.


```mermaid
flowchart LR
    User([Usuario])

    subgraph System["Mi Diario — Inside Out"]
        CreatePassword([Crear contraseña])
        Authenticate([Autenticarse])
        AddMoment([Registrar un momento])
        ListMoments([Consultar momentos])
        ModifyMoment([Modificar un momento])
        DeleteMoment([Eliminar un momento])
        FilterEmotion([Filtrar por emoción])
        FilterMonth([Filtrar por mes y año])
        ExportCSV([Exportar momentos a CSV])
    end

    User --> CreatePassword
    User --> Authenticate
    User --> AddMoment
    User --> ListMoments
    User --> ModifyMoment
    User --> DeleteMoment
    User --> FilterEmotion
    User --> FilterMonth
    User --> ExportCSV

    AddMoment -. requiere .-> Authenticate
    ListMoments -. requiere .-> Authenticate
    ModifyMoment -. requiere .-> Authenticate
    DeleteMoment -. requiere .-> Authenticate
    FilterEmotion -. requiere .-> Authenticate
    FilterMonth -. requiere .-> Authenticate
    ExportCSV -. requiere .-> Authenticate
```

# Diagrama de secuencia
El siguiente ejemplo representa el proceso previsto para registrar un momento. 
Aunque durante la ejecución se utiliza `InMemoryMomentRepository`, el caso de uso depende de la interfaz `MomentRepository`. La implementación concreta se proporciona mediante inyección de dependencias.


```mermaid
classDiagram
    namespace Presentation {
        class ConsoleView
        class MomentController
    }

    namespace Application_DTO {
        class CreateMomentRequest {
            <<record>>
            String title
            String description
            Emotion emotion
            LocalDate momentDate
            LocalDate creationDate
        }

        class UpdateMomentRequest {
            <<record>>
            String title
            String description
            Emotion emotion
            LocalDate momentDate
        }

        class MomentResponse {
            <<record>>
            Long id
            String title
            String description
            Emotion emotion
            LocalDate momentDate
        }

        class AuthenticateUserRequest {
            <<record>>
            String password
        }

        class AuthenticateUserResponse {
            <<record>>
            boolean authenticated
        }
    }

    namespace Application_UseCases {
        class AddMomentUseCase {
            +execute(CreateMomentRequest) MomentResponse
        }

        class ModifyMomentUseCase {
            +execute(Long, UpdateMomentRequest) MomentResponse
        }

        class DeleteMomentUseCase {
            +execute(Long) void
        }

        class GetAllMomentsUseCase {
            +execute() List~Moment~
        }

        class GetAllMomentsByEmotionUseCase {
            +execute(Emotion) List~Moment~
        }

        class GetAllMomentsByMonthUseCase {
            +execute(int, int) List~Moment~
        }

        class ExportMomentsToCSVUseCase {
            +execute() void
        }

        class CreatePasswordUseCase {
            +execute(String) void
        }

        class AuthenticateUserUseCase {
            +execute(AuthenticateUserRequest) AuthenticateUserResponse
        }
    }

    namespace Domain {
        class Moment {
            -Long id
            -String title
            -String description
            -Emotion emotion
            -LocalDate momentDate
            -LocalDate creationDate
            -LocalDate modificationDate
            +getId() Long
            +getTitle() String
            +getDescription() String
            +getEmotion() Emotion
            +getMomentDate() LocalDate
            +setTitle(String) void
            +setDescription(String) void
            +setEmotion(Emotion) void
            +setMomentDate(LocalDate) void
        }

        class Emotion {
            <<enumeration>>
            ALEGRIA
            TRISTEZA
            IRA
            ASCO
            MIEDO
            ANSIEDAD
            ENVIDIA
            VERGUENZA
            ABURRIMIENTO
            NOSTALGIA
        }

        class MomentRepository {
            <<interface>>
            +add(Moment) Moment
            +findById(Long) Moment
            +modify(Moment) Moment
            +findAllMoments() List~Moment~
            +delete(Long) void
            +filterByEmotion(Emotion) List~Moment~
            +filterByMonth(int, int) List~Moment~
        }

        class PasswordRepository {
            <<interface>>
            +passwordExists() boolean
            +savePassword(String) void
            +verifyPassword(String) boolean
        }
    }

    namespace Infrastructure {
        class InMemoryMomentRepository {
            -Map~Long, Moment~ moments
            -long nextId
        }
    }

    ConsoleView --> MomentController

    MomentController --> AddMomentUseCase
    MomentController --> ModifyMomentUseCase
    MomentController --> DeleteMomentUseCase
    MomentController --> GetAllMomentsUseCase
    MomentController --> GetAllMomentsByEmotionUseCase
    MomentController --> GetAllMomentsByMonthUseCase
    MomentController --> ExportMomentsToCSVUseCase
    MomentController --> CreatePasswordUseCase
    MomentController --> AuthenticateUserUseCase

    AddMomentUseCase --> CreateMomentRequest
    AddMomentUseCase --> MomentResponse
    AddMomentUseCase --> MomentRepository

    ModifyMomentUseCase --> UpdateMomentRequest
    ModifyMomentUseCase --> MomentResponse
    ModifyMomentUseCase --> MomentRepository

    DeleteMomentUseCase --> MomentRepository
    GetAllMomentsUseCase --> MomentRepository
    GetAllMomentsByEmotionUseCase --> MomentRepository
    GetAllMomentsByMonthUseCase --> MomentRepository
    ExportMomentsToCSVUseCase --> MomentRepository

    CreatePasswordUseCase --> PasswordRepository
    AuthenticateUserUseCase --> PasswordRepository
    AuthenticateUserUseCase --> AuthenticateUserRequest
    AuthenticateUserUseCase --> AuthenticateUserResponse

    Moment --> Emotion
    MomentRepository --> Moment
    MomentRepository --> Emotion

    MomentRepository <|.. InMemoryMomentRepository
```


# Diagrama UML de clases

```mermaid
classDiagram
    namespace Presentation {
        class ConsoleView
        class MomentController
    }

    namespace Application_DTO {
        class CreateMomentRequest {
            <<record>>
            String title
            String description
            Emotion emotion
            LocalDate momentDate
            LocalDate creationDate
        }

        class UpdateMomentRequest {
            <<record>>
            String title
            String description
            Emotion emotion
            LocalDate momentDate
        }

        class MomentResponse {
            <<record>>
            Long id
            String title
            String description
            Emotion emotion
            LocalDate momentDate
        }

        class AuthenticateUserRequest {
            <<record>>
            String password
        }

        class AuthenticateUserResponse {
            <<record>>
            boolean authenticated
        }
    }

    namespace Application_UseCases {
        class AddMomentUseCase {
            +execute(CreateMomentRequest) MomentResponse
        }

        class ModifyMomentUseCase {
            +execute(Long, UpdateMomentRequest) MomentResponse
        }

        class DeleteMomentUseCase {
            +execute(Long) void
        }

        class GetAllMomentsUseCase {
            +execute() List~Moment~
        }

        class GetAllMomentsByEmotionUseCase {
            +execute(Emotion) List~Moment~
        }

        class GetAllMomentsByMonthUseCase {
            +execute(int, int) List~Moment~
        }

        class ExportMomentsToCSVUseCase {
            +execute() void
        }

        class CreatePasswordUseCase {
            +execute(String) void
        }

        class AuthenticateUserUseCase {
            +execute(AuthenticateUserRequest) AuthenticateUserResponse
        }
    }

    namespace Domain {
        class Moment {
            -Long id
            -String title
            -String description
            -Emotion emotion
            -LocalDate momentDate
            -LocalDate creationDate
            -LocalDate modificationDate
            +getId() Long
            +getTitle() String
            +getDescription() String
            +getEmotion() Emotion
            +getMomentDate() LocalDate
            +setTitle(String) void
            +setDescription(String) void
            +setEmotion(Emotion) void
            +setMomentDate(LocalDate) void
        }

        class Emotion {
            <<enumeration>>
            ALEGRIA
            TRISTEZA
            IRA
            ASCO
            MIEDO
            ANSIEDAD
            ENVIDIA
            VERGUENZA
            ABURRIMIENTO
            NOSTALGIA
        }

        class MomentRepository {
            <<interface>>
            +add(Moment) Moment
            +findById(Long) Moment
            +modify(Moment) Moment
            +findAllMoments() List~Moment~
            +delete(Long) void
            +filterByEmotion(Emotion) List~Moment~
            +filterByMonth(int, int) List~Moment~
        }

        class PasswordRepository {
            <<interface>>
            +passwordExists() boolean
            +savePassword(String) void
            +verifyPassword(String) boolean
        }
    }

    namespace Infrastructure {
        class InMemoryMomentRepository {
            -Map~Long, Moment~ moments
            -long nextId
        }
    }

    ConsoleView --> MomentController

    MomentController --> AddMomentUseCase
    MomentController --> ModifyMomentUseCase
    MomentController --> DeleteMomentUseCase
    MomentController --> GetAllMomentsUseCase
    MomentController --> GetAllMomentsByEmotionUseCase
    MomentController --> GetAllMomentsByMonthUseCase
    MomentController --> ExportMomentsToCSVUseCase
    MomentController --> CreatePasswordUseCase
    MomentController --> AuthenticateUserUseCase

    AddMomentUseCase --> CreateMomentRequest
    AddMomentUseCase --> MomentResponse
    AddMomentUseCase --> MomentRepository

    ModifyMomentUseCase --> UpdateMomentRequest
    ModifyMomentUseCase --> MomentResponse
    ModifyMomentUseCase --> MomentRepository

    DeleteMomentUseCase --> MomentRepository
    GetAllMomentsUseCase --> MomentRepository
    GetAllMomentsByEmotionUseCase --> MomentRepository
    GetAllMomentsByMonthUseCase --> MomentRepository
    ExportMomentsToCSVUseCase --> MomentRepository

    CreatePasswordUseCase --> PasswordRepository
    AuthenticateUserUseCase --> PasswordRepository
    AuthenticateUserUseCase --> AuthenticateUserRequest
    AuthenticateUserUseCase --> AuthenticateUserResponse

    Moment --> Emotion
    MomentRepository --> Moment
    MomentRepository --> Emotion

    MomentRepository <|.. InMemoryMomentRepository
```
