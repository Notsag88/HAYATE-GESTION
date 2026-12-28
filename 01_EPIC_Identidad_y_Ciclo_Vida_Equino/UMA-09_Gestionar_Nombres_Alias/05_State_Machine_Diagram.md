
```mermaid
classDiagram
    direction TB

    namespace Domain_Layer {
        class Equino {
            <<Aggregate Root>>
            - id: UUID
            - did: DID
            - nombre: string
            - raza: Raza?
            - sexo: Sexo
            - fechaNacimiento: Date?
            - capa: Capa?
            - estadoVital: EstadoVital
            - tenantId: TenantId
            - version: number
            - createdAt: DateTime
            - updatedAt: DateTime
            - deletedAt: DateTime?
            - identificadores: Identificador[]
            - propietarios: Propietario[]
            - genealogia: Genealogia?
            - documentos: DocumentoEquino[]
            - domainEvents: DomainEvent[]
            + create(command: CrearEquinoCommand)$ Result~Equino, Error~
            + agregarIdentificador(id: Identificador) Result~void, Error~
            + asignarPropietario(prop: Propietario) Result~void, Error~
            + agregarGenealogia(gen: Genealogia) Result~void, Error~
            + agregarDocumento(doc: DocumentoEquino) Result~void, Error~
            + cambiarEstadoVital(nuevo: EstadoVital, razon: string) Result~void, Error~
            + getEvents() DomainEvent[]
            + clearEvents() void
        }

        class Identificador {
            <<Entity>>
            - id: UUID
            - tipo: TipoIdentificador
            - valor: string
            - verificado: boolean
            - fechaVinculacion: DateTime
            - organismoCertificador: string?
            - fechaVerificacion: DateTime?
            - activo: boolean
            + verificar(organismo: string) Result~void, Error~
            + desvincular() Result~void, Error~
        }

        class Propietario {
            <<Entity>>
            - id: UUID
            - actorDID: DID
            - tipo: TipoPropietario
            - fechaAdquisicion: DateTime
            - fechaTransferencia: DateTime?
            - activo: boolean
            - documentoTransferenciaId: UUID?
            + transferir(nuevo: Propietario, doc: DocumentoEquino) Result~void, Error~
        }

        class Genealogia {
            <<Entity>>
            - id: UUID
            - padreDID: DID?
            - madreDID: DID?
            - abueloPaternoDID: DID?
            - abuelaPaternaDID: DID?
            - abueloMaternoDID: DID?
            - abuelaMaternaDID: DID?
            - certificadoDNAId: UUID?
            - studBook: string?
            - numeroRegistro: string?
            - coeficienteConsanguinidad: number?
            + validarConsanguinidad() Result~boolean, Error~
        }

        class DocumentoEquino {
            <<Entity>>
            - id: UUID
            - tipo: TipoDocumento
            - url: URI
            - hashSHA512: string
            - firmaPQC: FirmaHibrida
            - fechaEmision: DateTime
            - organismoEmisor: string?
            - ltvArchiveRef: string?
            - tamanoBytes: number?
            - mimeType: string?
            + verificarIntegridad() Result~boolean, Error~
        }

        class DID {
            <<Value Object>>
            - method: string
            - identifier: string
            + create()$ Result~DID, Error~
            + parse(didString: string)$ Result~DID, Error~
            + toString() string
            + equals(other: DID) boolean
            + validar() boolean
        }

        class Microchip {
            <<Value Object>>
            - numero: string
            + create(numero: string)$ Result~Microchip, Error~
            + validar() boolean
            + getCodigoPais() string
            + getCodigoFabricante() string
            + getNumeroSerial() string
        }

        class UELN {
            <<Value Object>>
            - codigo: string
            + create(codigo: string)$ Result~UELN, Error~
            + validar() boolean
            + getCodigoPais() string
            + getCodigoRaza() string
            + getNumeroSerial() string
        }

        class EstadoVital {
            <<Value Object>>
            - valor: EstadoVitalEnum
            + crear(valor: EstadoVitalEnum)$ Result~EstadoVital, Error~
            + transicionesPermitidas() EstadoVitalEnum[]
            + esTransicionValida(nuevo: EstadoVital) boolean
        }

        class Visibilidad {
            <<Value Object>>
            - nivel: NivelVisibilidadEnum
            - camposOcultos: string[]
            - zkpProof: string?
        }

        class FirmaHibrida {
            <<Value Object>>
            - clasica: string
            - pqc: string
            - timestamp: DateTime
            - ltvArchiveRef: string
            + validar() boolean
        }

        class EquinoRegistrado {
            <<Domain Event>>
            + equinoId: UUID
            + did: DID
            + nombre: string
            + microchip: Microchip?
            + ueln: UELN?
            + estadoVital: EstadoVital
            + tenantId: TenantId
            + actorDID: DID
            + timestamp: DateTime
        }

        class EquinoRepository {
            <<Port>>
            <<interface>>
            + save(equino: Equino) Promise~Result~void, Error~~
            + findById(id: UUID) Promise~Result~Equino, Error~~
            + findByDID(did: DID) Promise~Result~Equino, Error~~
            + findByMicrochip(microchip: Microchip) Promise~Result~Equino, Error~~
            + findByUELN(ueln: UELN) Promise~Result~Equino, Error~~
            + existsByMicrochip(microchip: Microchip) Promise~boolean~
            + existsByUELN(ueln: UELN) Promise~boolean~
        }
    }

    namespace Application_Layer {
        class RegistrationCoordinatorService {
            - authValidator: AuthenticationValidator
            - authzValidator: AuthorizationValidator
            - inputValidator: InputValidator
            - uniquenessChecker: UniquenessChecker
            - duplicateDetector: DuplicateDetector
            - didGenerator: DIDGenerator
            - persistenceManager: PersistenceManager
            - eventPublisher: EventPublisher
            - sealingManager: SealingManager
            + registerEquino(command: CrearEquinoCommand, actor: ActorContext) Promise~Result~EquinoResponse, Error~~
        }

        class AuthenticationValidator {
            - shugoClient: SHUGOClient
            + validateToken(token: string) Promise~Result~Claims, Error~~
        }

        class AuthorizationValidator {
            - shugoClient: SHUGOClient
            + checkPermission(claims: Claims, action: string, resource: Resource) Promise~Result~boolean, Error~~
        }

        class InputValidator {
            + validate(command: CrearEquinoCommand) Result~void, ValidationError[]~
        }

        class UniquenessChecker {
            - repository: EquinoRepository
            - senasaClient: SENASAClient
            - studBookClient: StudBookClient
            + checkUniqueness(identifiers: IdentificadorDTO[]) Promise~Result~void, Error~~
        }

        class DuplicateDetector {
            - mlClient: MLServiceClient
            + detectDuplicates(data: EquinoData) Promise~Result~DuplicateDetection, Error~~
        }

        class DIDGenerator {
            - kizushiClient: KIZUSHIClient
            + generateDID() Promise~Result~DID, Error~~
            + createDIDDocument(did: DID, keys: KeyPair) Promise~Result~DIDDocument, Error~~
            + publishDIDDocument(did: DID, document: DIDDocument) Promise~Result~void, Error~~
        }

        class PersistenceManager {
            - repository: EquinoRepository
            + persistEquino(equino: Equino) Promise~Result~void, Error~~
        }

        class EventPublisher {
            - kafkaProducer: KafkaProducer
            + publishEvent(event: DomainEvent) Promise~Result~void, Error~~
        }

        class SealingManager {
            - kizushiClient: KIZUSHIClient
            + sealEvent(event: DomainEvent) Promise~Result~LTVArchive, Error~~
        }
    }

    namespace Interface_Layer {
        class EquinoController {
            - coordinator: RegistrationCoordinatorService
            + post(body: CrearEquinoDTO, headers: RequestHeaders) Promise~Response~
        }

        class CrearEquinoDTO {
            + nombre: string
            + sexo: string
            + raza: string?
            + fecha_nacimiento: string?
            + capa: string?
            + microchip: string?
            + ueln: string?
            + tenant_id: string
        }

        class EquinoResponseDTO {
            + id: string
            + did: string
            + nombre: string
            + estado_vital: string
            + identificadores: IdentificadorDTO[]
            + propietario_activo: PropietarioDTO?
        }
    }

    namespace Infrastructure_Layer {
        class PostgreSQLEquinoRepository {
            - connection: Pool
            + save(equino: Equino) Promise~Result~void, Error~~
            + findById(id: UUID) Promise~Result~Equino, Error~~
        }

        class KafkaEventPublisher {
            - producer: Producer
            + publishEvent(event: DomainEvent) Promise~Result~void, Error~~
        }

        class KIZUSHIClient {
            - grpcChannel: Channel
            + sealEvent(event: DomainEvent) Promise~Result~LTVArchive, Error~~
        }

        class SHUGOClient {
            - httpClient: HttpClient
            + introspectToken(token: string) Promise~Result~TokenInfo, Error~~
            + evaluatePolicies(claims: Claims) Promise~Result~Decision, Error~~
        }

        class SENASAClient {
            - httpClient: HttpClient
            + verifyMicrochip(microchip: string) Promise~Result~SENASAResponse, Error~~
        }
    }

    %% Relaciones de dominio
    Equino "1" *-- "1..*" Identificador
    Equino "1" *-- "0..*" Propietario
    Equino "1" *-- "0..1" Genealogia
    Equino "1" *-- "0..*" DocumentoEquino
    Equino "1" --> "1" DID
    Equino "1" --> "1" EstadoVital
    Equino "1" --> "1" Visibilidad

    Identificador "0..*" --> "0..1" Microchip
    Identificador "0..*" --> "0..1" UELN

    DocumentoEquino "1" --> "1" FirmaHibrida

    Equino ..> EquinoRegistrado : emits

    %% Relaciones de aplicacion
    RegistrationCoordinatorService --> AuthenticationValidator
    RegistrationCoordinatorService --> AuthorizationValidator
    RegistrationCoordinatorService --> InputValidator
    RegistrationCoordinatorService --> UniquenessChecker
    RegistrationCoordinatorService --> DuplicateDetector
    RegistrationCoordinatorService --> DIDGenerator
    RegistrationCoordinatorService --> PersistenceManager
    RegistrationCoordinatorService --> EventPublisher
    RegistrationCoordinatorService --> SealingManager

    PersistenceManager --> EquinoRepository
    EventPublisher --> EquinoRegistrado
    SealingManager --> KIZUSHIClient

    %% Relaciones de interfaz
    EquinoController --> RegistrationCoordinatorService
    EquinoController --> CrearEquinoDTO
    EquinoController --> EquinoResponseDTO

    %% Relaciones de infraestructura
    PostgreSQLEquinoRepository ..|> EquinoRepository
    KafkaEventPublisher ..|> EventPublisher
```