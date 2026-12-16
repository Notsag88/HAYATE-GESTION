# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, Legal Counsel y auditores de diseño  
> **Estándar de Referencia:** DDD (Eric Evans), UML 2.5, ISO/IEC/IEEE 29148, W3C DID Core, Ley 14.346, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama de Clases Inicial (UML)](#5-diagrama-de-clases-inicial-uml)
- [6. Aggregate Root: Equino (con migración de estado)](#6-aggregate-root-equino-con-migración-de-estado)
- [7. Entidades del UC](#7-entidades-del-uc)
- [8. Value Objects del UC](#8-value-objects-del-uc)
- [9. Enumeraciones](#9-enumeraciones)
- [10. Relaciones y Cardinalidades](#10-relaciones-y-cardinalidades)
- [11. Invariantes de Dominio Específicas del UC](#11-invariantes-de-dominio-específicas-del-uc)
- [12. Reglas de Negocio Aplicadas](#12-reglas-de-negocio-aplicadas)
- [13. Ejemplos de Instanciación](#13-ejemplos-de-instanciación)
- [14. Evolución hacia el Modelo Final](#14-evolución-hacia-el-modelo-final)
- [15. Consideraciones de Persistencia](#15-consideraciones-de-persistencia)
- [16. Consideraciones de Seguridad y Privacidad](#16-consideraciones-de-seguridad-y-privacidad)
- [17. Consideraciones Regulatorias](#17-consideraciones-regulatorias)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del Modelo](#19-adrs-del-modelo)
- [20. Riesgos Específicos del Modelo](#20-riesgos-específicos-del-modelo)
- [21. Referencias Cruzadas](#21-referencias-cruzadas)
- [22. Historial de Cambios](#22-historial-de-cambios)
- [23. Anexos](#23-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-03: Regularizar Identidad Provisional**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-03
2. **Identificar entidades y value objects** específicos de la regularización
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse durante la migración
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico
9. **Modelar migración de identidad** (DID provisional → definitivo)
10. **Modelar transición de estado vital** (NN → Activo)

### 1.3. Diferencias Clave con UMA-01 y UMA-02

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) | UMA-03 (Regularización) |
|---------|----------------------|-------------|------------------------|
| **Aggregate Root** | Equino (creación) | EquinoNN (creación) | Equino (actualización + migración) |
| **DID** | Definitivo desde inicio | Provisional | **Migración** provisional → definitivo |
| **Identificadores** | Obligatorios al crear | Ninguno | **Obligatorios** al regularizar |
| **Estado vital** | Activo desde inicio | NN desde inicio | **Transición** NN → Activo |
| **Foto** | Opcional | Obligatoria | No aplica (ya existe) |
| **Ubicación** | No aplica | Obligatoria generalizada | No aplica (ya existe) |
| **Equipo de rescate** | No aplica | Obligatorio | No aplica (ya existe) |
| **Deadline** | No aplica | 90 días | **Debe estar vigente** |
| **Alertas** | No aplica | 4 escalonadas | **Cancelar pendientes** |
| **Legal Hold** | No aplica | Opcional | **Debe resolverse** |
| **Validación externa** | SENASA/Stud Book | Opcional | **Obligatoria** |
| **Notificaciones** | NOTIFY | NOTIFY | **SENASA + Stud Book + NOTIFY** |
| **Entidades nuevas** | — | FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada | HistorialEstados, DIDMigracion, AlertaCancelada |
| **VOs nuevos** | — | DIDProvisional, CodigoCasoNN, etc. | DIDDefinitivo, TransicionEstado, IdentificadorVinculado |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino (con migración de estado)
- ✅ **7 Entidades**: Equino, Identificador, Propietario, Genealogia, DocumentoEquino, HistorialEstados, AlertaRegularizacion
- ✅ **12 Value Objects**: DID, DIDProvisional, DIDDefinitivo, Microchip, UELN, EstadoVital, TransicionEstado, Visibilidad, FirmaHibrida, AtributoVersionado, CoordenadasGPS, IdentificadorVinculado
- ✅ **6 Enumeraciones**: Sexo, TipoIdentificador, TipoPropietario, TipoDocumento, NivelVisibilidad, EstadoVital, TipoAlerta
- ✅ **15 Relaciones** con cardinalidades
- ✅ **20 Invariantes de dominio** específicas del UC
- ✅ **18 Reglas de negocio** aplicadas
- ✅ **7 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + Event Sourcing)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, ZKP, encryption)
- ✅ **Consideraciones regulatorias** (Ley 14.346, SENASA)
- ✅ **Trazabilidad completa** hacia requisitos y otros documentos
- ✅ **10 ADRs** específicos del modelo
- ✅ **10 Riesgos** específicos

### 1.5. No Alcance

- ❌ Modelo completo del EPIC (→ `01_EPIC_Domain_Model.md`)
- ❌ Máquina de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Modelo de datos específico (→ `10_UC_Specific_Data_Model.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-03) | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-03) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-03) | **Flujos**: actividades que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-02) | **Predecesor**: equino NN debe existir |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `02_Equine_Lifecycle_State_Model.md` (EPIC) | **Complementa**: transición NN → Activo |
| `05_Data_Dictionary.md` (EPIC) | **Complementa**: diccionario de datos global |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Aplica**: Legal Hold y privacidad |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC03 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla migración y transición) |
| **Entity** | Identificador, Propietario, Genealogia, DocumentoEquino, HistorialEstados, AlertaRegularizacion |
| **Value Object** | DID, DIDProvisional, DIDDefinitivo, Microchip, UELN, EstadoVital, TransicionEstado, etc. |
| **Domain Event** | EquinoRegularizado, DIDMigrado, LegalHoldResuelto, AlertasCanceladas |
| **Repository** | EquinoRepository (interface) |
| **Factory** | EquinoFactory (migración) |
| **Service** | RegularizacionService (lógica de dominio) |
| **Specification** | DeadlineValido, LegalHoldResuelto, IdentificadoresValidos |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **W3C DID Core** | Migración de DID provisional a definitivo |
| **W3C Verifiable Credentials** | Estructura de Pasaporte de Vida post-regularización |
| **ISO 11784/11785** | Formato de microchip |
| **UELN (WAHO)** | Formato de número de vida universal |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |
| **Ley 14.346 (AR)** | Bienestar animal, regularización obligatoria |
| **SENASA Res. 211/2019** | Identificación equina, notificación de regularización |
| **GDPR Art. 25** | Privacy by design |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 12 Principios

| # | Principio | Descripción | Implementación en UC03 |
|---|-----------|-------------|----------------------|
| **DM-UC03-1** | **Aggregate-Centric** | Equino es el aggregate root | Todas las transacciones de migración pasan por Equino |
| **DM-UC03-2** | **Immutability by Default** | VOs son inmutables | DID, Microchip, UELN son inmutables |
| **DM-UC03-3** | **Value Object Richness** | Conceptos del dominio son VOs | DIDProvisional, DIDDefinitivo, TransicionEstado |
| **DM-UC03-4** | **Explicit Invariants** | Invariantes de dominio explícitas | 20 invariantes documentadas |
| **DM-UC03-5** | **Domain Events** | Cambios emiten eventos | EquinoRegularizado, DIDMigrado |
| **DM-UC03-6** | **Privacy by Design** | Privacidad integrada en el modelo | Visibilidad VO, PII encryption |
| **DM-UC03-7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en documentos |
| **DM-UC03-8** | **Versioning** | Cambios versionados | AtributoVersionado VO |
| **DM-UC03-9** | **Regulatory Compliance** | Cumple regulaciones de bienestar animal | Deadline 90 días, notificaciones SENASA |
| **DM-UC03-10** | **Interoperability** | Compatible con estándares externos | W3C DID, ISO 11784, UELN |
| **DM-UC03-11** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM-UC03-12** | **Atomic Migration** | Migración de identidad es atómica | Transacción ACID para DID + estado + identificadores |

### 3.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) | UMA-03 (Regularización) |
|---------|----------------------|-------------|------------------------|
| **Operación principal** | Crear | Crear | **Actualizar + Migrar** |
| **Identificación** | Microchip/UELN | Foto + descripción | **Microchip/UELN obligatorios** |
| **DID** | Definitivo | Provisional | **Migración** provisional → definitivo |
| **Inmutabilidad** | VOs inmutables | VOs inmutables | **Migración atómica** de VOs |
| **Privacidad** | Visibilidad VO | UbicacionGeneralizada | **Preservación de historial** |
| **Criptografía** | FirmaHibrida en documentos | FirmaHibrida en foto + evento | **FirmaHibrida en migración** |
| **Eventos** | EquinoRegistrado | EquinoNNCreado | **EquinoRegularizado + DIDMigrado** |
| **Validación** | Identificadores únicos | Foto obligatoria | **Validación regulatoria** |
| **Estados** | Activo inicial | NN inicial | **Transición** NN → Activo |
| **Deadline** | No aplica | 90 días | **Debe estar vigente** |
| **Alertas** | No aplica | 4 escalonadas | **Cancelar pendientes** |
| **Legal Hold** | No aplica | Opcional | **Debe resolverse** |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC03 en el Modelo del EPIC

```plantuml
@startuml UC03_Model_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto del Modelo UC03 en el EPIC 01 (疾風)

package "📦 EPIC 01: Modelo Completo" {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "Identificador" as Identificador
    rectangle "Propietario" as Propietario
    rectangle "Genealogía" as Genealogia
    rectangle "DocumentoEquino" as Documento
    rectangle "AtributoVersionado" as Atributo
    rectangle "HistorialEstados" as Historial
    rectangle "CertificadoVital" as Certificado
}

package "🎯 UC03: Subconjunto Usado" {
    rectangle "Equino (update)" as EquinoUC
    rectangle "Identificador (create)" as IdentificadorUC
    rectangle "Propietario (update)" as PropietarioUC
    rectangle "Genealogía (create opcional)" as GenealogiaUC
    rectangle "DocumentoEquino (create opcional)" as DocumentoUC
    rectangle "HistorialEstados (create)" as HistorialUC
    rectangle "AlertaRegularizacion (cancel)" as AlertaUC
    rectangle "DIDMigracion (create)" as DIDMigUC
}

Equino --> EquinoUC : "Update (migración)"
Identificador --> IdentificadorUC : "Create (vincular)"
Propietario --> PropietarioUC : "Update (verificar)"
Genealogia --> GenealogiaUC : "Create (opcional)"
Documento --> DocumentoUC : "Create (opcional)"
Historial --> HistorialUC : "Create (transición)"
AlertaRegularizacion --> AlertaUC : "Cancel (pendientes)"

note right of EquinoUC
  **UC03 usa:**
  - Equino (actualizar)
  - Identificador (crear 1..*)
  - Propietario (actualizar)
  - Genealogía (crear opcional)
  - Documento (crear opcional)
  - HistorialEstados (crear)
  - AlertaRegularizacion (cancelar)
  - DIDMigracion (crear)
end note

@enduml
```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC03) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 7 (Equino, Identificador, Propietario, Genealogia, DocumentoEquino, HistorialEstados, AlertaRegularizacion) | 8+ (+ DIDMigracion) |
| **Value Objects** | 12 | 15+ (+ CertificadoVital, etc.) |
| **Enumeraciones** | 6 | 10+ (+ TipoEstado, TipoCertificado, etc.) |
| **Relaciones** | 15 | 20+ |
| **Invariantes** | 20 | 35+ |
| **Domain Events** | 4 | 20+ |

---

## 5. Diagrama de Clases Inicial (UML)

### 5.1. Diagrama Completo

```plantuml
@startuml UC03_Initial_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam classAttributeIconSize 0
skinparam class {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo de Dominio Inicial — UC UMA-03: Regularizar Identidad Provisional (疾風)

package "🐎 Aggregate: Equino" {
    class Equino <<Aggregate Root>> {
        - id: UUID
        - didProvisional: DIDProvisional
        - didDefinitivo: DIDDefinitivo?
        - nombre: string
        - raza: string?
        - sexo: Sexo
        - fechaNacimiento: Date?
        - capa: string?
        - estadoVital: EstadoVital
        - tenantId: UUID
        - version: integer
        - createdAt: DateTime
        - updatedAt: DateTime
        - deletedAt: DateTime?
        - identificadores: Identificador[]
        - propietarios: Propietario[]
        - genealogia: Genealogia?
        - documentos: DocumentoEquino[]
        - historialEstados: HistorialEstados[]
        - alertasPendientes: AlertaRegularizacion[]
        - domainEvents: DomainEvent[]
        + static regularizar(equinoNN: Equino, command: RegularizarEquinoCommand): Result<Equino, Error>
        + migrarDID(didDefinitivo: DIDDefinitivo): Result<void, Error>
        + vincularIdentificador(id: Identificador): Result<void, Error>
        + actualizarEstadoVital(nuevoEstado: EstadoVital, razon: string): Result<void, Error>
        + cancelarAlertasPendientes(): Result<void, Error>
        + resolverLegalHold(): Result<void, Error>
        + agregarHistorialEstado(historial: HistorialEstados): Result<void, Error>
        + getEvents(): DomainEvent[]
        + clearEvents(): void
    }
}

package "🔗 Entity: Identificador" {
    class Identificador <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - tipo: TipoIdentificador
        - valor: string
        - verificado: boolean
        - fechaVinculacion: DateTime
        - organismoCertificador: string?
        - fechaVerificacion: DateTime?
        - activo: boolean
        + static crear(tipo: TipoIdentificador, valor: string): Result<Identificador, Error>
        + verificar(organismo: string): Result<void, Error>
        + desvincular(): Result<void, Error>
    }
}

package "👤 Entity: Propietario" {
    class Propietario <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - actorDID: DID
        - tipo: TipoPropietario
        - fechaAdquisicion: DateTime
        - fechaTransferencia: DateTime?
        - activo: boolean
        - documentoTransferenciaId: UUID?
        + verificarPropiedad(): Result<void, Error>
        + transferir(nuevo: Propietario, doc: DocumentoEquino): Result<void, Error>
    }
}

package "🧬 Entity: Genealogia" {
    class Genealogia <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - padreDID: DID?
        - madreDID: DID?
        - abueloPaternoDID: DID?
        - abuelaPaternaDID: DID?
        - abueloMaternoDID: DID?
        - abuelaMaternaDID: DID?
        - certificadoDNAId: UUID?
        - studBook: string?
        - numeroRegistro: string?
        - coeficienteConsanguinidad: decimal?
        + static crear(padreDID: DID?, madreDID: DID?): Result<Genealogia, Error>
        + validarConsanguinidad(): Result<boolean, Error>
    }
}

package "📄 Entity: DocumentoEquino" {
    class DocumentoEquino <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - tipo: TipoDocumento
        - url: URI
        - hashSHA512: string
        - firmaPQC: FirmaHibrida
        - fechaEmision: DateTime
        - organismoEmisor: string?
        - ltvArchiveRef: string?
        - tamanoBytes: long?
        - mimeType: string?
        + static crear(tipo: TipoDocumento, url: URI): Result<DocumentoEquino, Error>
        + verificarIntegridad(): Result<boolean, Error>
    }
}

package "📊 Entity: HistorialEstados" {
    class HistorialEstados <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - estadoAnterior: EstadoVital
        - estadoNuevo: EstadoVital
        - didProvisionalAnterior: DIDProvisional?
        - didDefinitivoNuevo: DIDDefinitivo?
        - razon: string
        - actorDID: DID
        - fechaTransicion: DateTime
        + static crear(estadoAnterior: EstadoVital, estadoNuevo: EstadoVital, razon: string): Result<HistorialEstados, Error>
    }
}

package "⏰ Entity: AlertaRegularizacion" {
    class AlertaRegularizacion <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - tipo: TipoAlerta
        - fechaProgramada: DateTime
        - destinatarios: DID[]
        - enviada: boolean
        - cancelada: boolean
        - fechaCancelacion: DateTime?
        + cancelar(): Result<void, Error>
    }
}

package "🆔 Value Objects" {
    class DID <<Value Object>> {
        - method: string
        - identifier: string
        + static crear(): Result<DID, Error>
        + validar(): boolean
        + toString(): string
        + equals(other: DID): boolean
    }
    
    class DIDProvisional <<Value Object>> {
        - method: string
        - prefix: string
        - identifier: string
        + static crear(): Result<DIDProvisional, Error>
        + validar(): boolean
        + toString(): string
        + convertirADIDDefinitivo(): DIDDefinitivo
    }
    
    class DIDDefinitivo <<Value Object>> {
        - method: string
        - identifier: string
        + static crear(): Result<DIDDefinitivo, Error>
        + validar(): boolean
        + toString(): string
    }
    
    class Microchip <<Value Object>> {
        - numero: string
        + static crear(numero: string): Result<Microchip, Error>
        + validar(): boolean
        + getCodigoPais(): string
        + getCodigoFabricante(): string
        + getNumeroSerial(): string
    }
    
    class UELN <<Value Object>> {
        - codigo: string
        + static crear(codigo: string): Result<UELN, Error>
        + validar(): boolean
        + getCodigoPais(): string
        + getCodigoRaza(): string
        + getNumeroSerial(): string
    }
    
    class EstadoVital <<Value Object>> {
        - valor: EstadoVitalEnum
        + static crear(valor: EstadoVitalEnum): Result<EstadoVital, Error>
        + esValido(): boolean
        + transicionesPermitidas(): EstadoVitalEnum[]
        + esTransicionValida(nuevo: EstadoVital): boolean
    }
    
    class TransicionEstado <<Value Object>> {
        - estadoAnterior: EstadoVital
        - estadoNuevo: EstadoVital
        - fecha: DateTime
        - razon: string
        + static crear(estadoAnterior: EstadoVital, estadoNuevo: EstadoVital, razon: string): Result<TransicionEstado, Error>
        + esValida(): boolean
    }
    
    class Visibilidad <<Value Object>> {
        - nivel: NivelVisibilidadEnum
        - camposOcultos: string[]
        - zkpProof: string?
    }
    
    class FirmaHibrida <<Value Object>> {
        - clasica: string
        - pqc: string
        - timestamp: DateTime
        - ltvArchiveRef: string
        + validar(): boolean
    }
    
    class AtributoVersionado <<Value Object>> {
        - nombre: string
        - valor: any
        - version: integer
        - fechaCambio: DateTime
        - actorDID: DID
        - justificacion: string
    }
    
    class CoordenadasGPS <<Value Object>> {
        - latitud: decimal
        - longitud: decimal
        - precision: decimal?
        - fechaCaptura: DateTime
        + validar(): boolean
        + sanitizar(): CoordenadasGPS
    }
    
    class IdentificadorVinculado <<Value Object>> {
        - tipo: TipoIdentificador
        - valor: string
        - fechaVinculacion: DateTime
        - organismoCertificador: string?
        + static crear(tipo: TipoIdentificador, valor: string): Result<IdentificadorVinculado, Error>
        + validar(): boolean
    }
}

package "🎭 Enumeraciones" {
    enum Sexo {
        Macho
        Hembra
        Capon
    }
    
    enum TipoIdentificador {
        DID
        Microchip
        UELN
        RegistroSENASA
        RegistroFEI
        RegistroStudBook
        NombreRegistrado
        Tattoo
        Otro
    }
    
    enum TipoPropietario {
        Particular
        Santuario
        Haras
        Federacion
        Estado
        Otro
    }
    
    enum TipoDocumento {
        CertificadoNacimiento
        CertificadoDefuncion
        ContratoAdopcion
        ContratoTransferencia
        CertificadoSanitario
        CertificadoVacunacion
        CertificadoDNA
        CertificadoCompetencia
        PasaporteVida
        Foto
        Video
        Otro
    }
    
    enum NivelVisibilidad {
        Publico
        Restringido
        Privado
        Anonimo
    }
    
    enum EstadoVitalEnum {
        NN
        Activo
        En_Rescate
        En_Rehabilitacion
        Adoptado
        Retirado
        Fallecido
    }
    
    enum TipoAlerta {
        A_30_DIAS
        A_7_DIAS
        EN_DEADLINE
        POST_DEADLINE_7_DIAS
        ESCALAMIENTO_SENASA
    }
}

package "🎪 Domain Events" {
    class EquinoRegularizado <<Event>> {
        + equinoId: UUID
        + didProvisionalAnterior: DIDProvisional
        + didDefinitivoNuevo: DIDDefinitivo
        + identificadoresVinculados: Identificador[]
        + estadoVitalAnterior: EstadoVital
        + estadoVitalNuevo: EstadoVital
        + tenantId: UUID
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class DIDMigrado <<Event>> {
        + equinoId: UUID
        + didProvisional: DIDProvisional
        + didDefinitivo: DIDDefinitivo
        + timestamp: DateTime
    }
    
    class LegalHoldResuelto <<Event>> {
        + equinoId: UUID
        + denunciaId: UUID
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class AlertasCanceladas <<Event>> {
        + equinoId: UUID
        + alertasCanceladas: AlertaRegularizacion[]
        + timestamp: DateTime
    }
}

' Relaciones
Equino "1" *-- "0..*" Identificador : "tiene"
Equino "1" *-- "0..*" Propietario : "historial"
Equino "1" *-- "0..1" Genealogia : "tiene"
Equino "1" *-- "0..*" DocumentoEquino : "tiene"
Equino "1" *-- "1..*" HistorialEstados : "tiene"
Equino "1" *-- "0..*" AlertaRegularizacion : "tiene pendientes"

Equino "1" -- "1" DIDProvisional : "identificado por (anterior)"
Equino "1" -- "0..1" DIDDefinitivo : "identificado por (nuevo)"
Equino "1" -- "1" EstadoVital : "tiene"

Identificador "0..*" -- "0..1" Microchip : "puede ser"
Identificador "0..*" -- "0..1" UELN : "puede ser"

DocumentoEquino "1" -- "1" FirmaHibrida : "firmado con"

Equino ..> EquinoRegularizado : "emite"
Equino ..> DIDMigrado : "emite"
Equino ..> LegalHoldResuelto : "emite"
Equino ..> AlertasCanceladas : "emite"

note right of Equino
  **Aggregate Root:**
  - Controla migración de DID
  - Controla transición de estado
  - Emite eventos de dominio
  - Firma con PQC + LTV
  - Versionado de estado
end note

note right of DIDProvisional
  **DID Provisional:**
  - Formato: did:hayate:nn:{uuid}
  - Se migra a DID definitivo
  - Preservado en historial
end note

note right of DIDDefinitivo
  **DID Definitivo:**
  - Formato: did:hayate:{uuid}
  - Generado en regularización
  - Publicado en resolver
end note

note right of HistorialEstados
  **Historial de Estados:**
  - Registra transición NN → Activo
  - Preserva DID provisional
  - Audit trail inmutable
end note

@enduml
```

---

## 6. Aggregate Root: Equino (con migración de estado)

### 6.1. Descripción

**Equino** es el **Aggregate Root** del caso de uso UMA-03. Representa un equino que está siendo regularizado desde estado NN a identificado, con migración de DID provisional a definitivo, vinculación de identificadores, actualización de estado vital, cancelación de alertas y resolución de Legal Hold.

**Responsabilidades:**

1. Gestionar la migración de identidad (DID provisional → definitivo)
2. Controlar la transición de estado vital (NN → Activo)
3. Vincular identificadores (microchip y/o UELN)
4. Cancelar alertas de regularización pendientes
5. Resolver Legal Hold si aplica
6. Mantener historial de transiciones de estado
7. Emitir eventos de dominio (EquinoRegularizado, DIDMigrado, etc.)
8. Firmar cambios con PQC + LTV
9. Controlar visibilidad y privacidad
10. Soportar validación regulatoria (SENASA, Stud Book)

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `didProvisional` | DIDProvisional | ✅ | DID provisional anterior | W3C DID Core con prefijo "nn" |
| `didDefinitivo` | DIDDefinitivo? | ❌ | DID definitivo nuevo (se genera en regularización) | W3C DID Core |
| `nombre` | string | ✅ | Nombre del equino | 1-100 chars |
| `raza` | string? | ❌ | Raza del equino | Catálogo de razas |
| `sexo` | Sexo | ✅ | Sexo biológico | Macho/Hembra/Capon |
| `fechaNacimiento` | Date? | ❌ | Fecha de nacimiento | No futura, no < 1950 |
| `capa` | string? | ❌ | Color/pelaje | Catálogo de capas |
| `estadoVital` | EstadoVital | ✅ | Estado en ciclo de vida | NN → Activo (transición) |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deletedAt` | DateTime? | ❌ | Fecha de eliminación (soft delete) | Null si no eliminado |
| `identificadores` | Identificador[] | ✅ | Identificadores vinculados | Al menos 1 después de regularización |
| `propietarios` | Propietario[] | ✅ | Historial de propietarios | Al menos 1 activo |
| `genealogia` | Genealogia? | ❌ | Genealogía (opcional) | Si se proporciona |
| `documentos` | DocumentoEquino[] | ❌ | Documentos asociados | Si se proporcionan |
| `historialEstados` | HistorialEstados[] | ✅ | Historial de transiciones | Al menos 1 (NN → Activo) |
| `alertasPendientes` | AlertaRegularizacion[] | ✅ | Alertas a cancelar | Todas se cancelan en regularización |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `regularizar(equinoNN, command)` | Factory method para regularizar equino NN | Equino, RegularizarEquinoCommand | Result<Equino, Error> | DeadlineExceededException, LegalHoldActiveException |
| `migrarDID(didDefinitivo)` | Migrar DID provisional a definitivo | DIDDefinitivo | Result<void, Error> | DIDMigrationException |
| `vincularIdentificador(id)` | Vincular identificador al equino | Identificador | Result<void, Error> | DuplicateIdentifierException |
| `actualizarEstadoVital(nuevoEstado, razon)` | Actualizar estado vital | EstadoVital, string | Result<void, Error> | InvalidTransitionException |
| `cancelarAlertasPendientes()` | Cancelar alertas de regularización | — | Result<void, Error> | AlertCancellationException |
| `resolverLegalHold()` | Resolver Legal Hold si aplica | — | Result<void, Error> | LegalHoldResolutionException |
| `agregarHistorialEstado(historial)` | Agregar entrada al historial | HistorialEstados | Result<void, Error> | HistoryException |
| `getEvents()` | Obtener eventos de dominio pendientes | — | DomainEvent[] | — |
| `clearEvents()` | Limpiar eventos de dominio | — | void | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC03-001** | Unicidad de DID definitivo | Cada equino regularizado tiene un DID definitivo único | `DIDDefinitivo` debe ser único |
| **INV-UC03-002** | Al menos un identificador | Todo equino regularizado debe tener al menos un identificador | `identificadores.length >= 1` |
| **INV-UC03-003** | Un solo propietario activo | Solo un propietario activo a la vez | `propietarios.filter(p => p.activo).length <= 1` |
| **INV-UC03-004** | Estado vital válido | Estado debe ser uno de los valores permitidos | `EstadoVital.validar()` |
| **INV-UC03-005** | Transición de estado válida | Solo se permite transición NN → Activo | `estadoVitalAnterior == NN && estadoVitalNuevo == Activo` |
| **INV-UC03-006** | Versionado positivo | Versión debe ser >= 0 | `version >= 0` |
| **INV-UC03-007** | Timestamps consistentes | `createdAt <= updatedAt` | `createdAt <= updatedAt` |
| **INV-UC03-008** | Nombre no vacío | Nombre debe tener 1-100 caracteres | `nombre.length >= 1 && nombre.length <= 100` |
| **INV-UC03-009** | Sexo válido | Sexo debe ser Macho, Hembra o Capon | `sexo in [Macho, Hembra, Capon]` |
| **INV-UC03-010** | DID provisional preservado | El DID provisional debe mantenerse en historial | `historialEstados.exists(h => h.didProvisionalAnterior != null)` |
| **INV-UC03-011** | Identificadores verificados | Los identificadores deben estar verificados | `identificadores.all(i => i.verificado)` |
| **INV-UC03-012** | Alertas canceladas | Todas las alertas pendientes deben estar canceladas | `alertasPendientes.all(a => a.cancelada)` |
| **INV-UC03-013** | Legal Hold resuelto | Si había Legal Hold, debe estar resuelto | `!legalHoldActivo || legalHoldResuelto` |
| **INV-UC03-014** | Historial completo | Debe haber al menos una entrada en historial | `historialEstados.length >= 1` |
| **INV-UC03-015** | Migración atómica | DID, estado e identificadores deben migrarse juntos | Transacción ACID |
| **INV-UC03-016** | Deadline vigente | La regularización debe ocurrir dentro del deadline | `fechaRegularizacion <= deadline` |
| **INV-UC03-017** | Validación regulatoria | Microchip/UELN deben estar validados con SENASA/Stud Book | `identificadores.all(i => i.verificado)` |
| **INV-UC03-018** | Tenant isolation | Equino pertenece a un único tenant | `tenantId` debe existir |
| **INV-UC03-019** | PII encryption | Campos PII deben estar cifrados | Encryption check |
| **INV-UC03-020** | Audit trail | Todos los cambios deben estar logueados | KIZUSHI logging |

---

## 7. Entidades del UC

### 7.1. Identificador

**Descripción:** Representa un identificador único vinculado al equino durante la regularización (microchip ISO 11784/11785 o UELN).

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único del registro | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `tipo` | TipoIdentificador | ✅ | Tipo de identificador | Microchip o UELN |
| `valor` | string | ✅ | Valor del identificador | Según tipo |
| `verificado` | boolean | ✅ | Si fue verificado por organismo certificador | Default: false |
| `fechaVinculacion` | DateTime | ✅ | Fecha en que se vinculó al equino | No futura |
| `organismoCertificador` | string? | ❌ | Organismo que certificó el identificador | SENASA o Stud Book |
| `fechaVerificacion` | DateTime? | ❌ | Fecha de verificación | >= fechaVinculacion |
| `activo` | boolean | ✅ | Si el identificador está activo | Default: true |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(tipo, valor)` | Factory method | TipoIdentificador, string | Result<Identificador, Error> |
| `verificar(organismo)` | Marcar identificador como verificado | string | Result<void, Error> |
| `desvincular()` | Desvincular identificador del equino | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ID-001** | Unicidad por tipo y valor | No dos identificadores activos del mismo tipo y valor para el mismo equino |
| **INV-ID-002** | Formato válido | Valor debe cumplir formato según tipo (microchip: 15 dígitos, UELN: 15 chars) |
| **INV-ID-003** | Fecha consistente | `fechaVinculacion <= fechaVerificacion` |
| **INV-ID-004** | Verificación obligatoria | Identificador debe estar verificado para regularización |

---

### 7.2. Propietario

**Descripción:** Representa la relación de propiedad entre un actor humano (DID) y el equino, con verificación de propiedad durante la regularización.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único del registro | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `actorDID` | DID | ✅ | DID del propietario | W3C DID |
| `tipo` | TipoPropietario | ✅ | Tipo de propietario | Enum |
| `fechaAdquisicion` | DateTime | ✅ | Fecha de inicio de propiedad | No futura |
| `fechaTransferencia` | DateTime? | ❌ | Fecha de fin de propiedad (si aplica) | >= fechaAdquisicion |
| `activo` | boolean | ✅ | Si es el propietario actual | Default: true |
| `documentoTransferenciaId` | UUID? | ❌ | FK a documento de transferencia | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `verificarPropiedad()` | Verificar que el actor es propietario | — | Result<void, Error> |
| `transferir(nuevo, doc)` | Transferir propiedad a nuevo propietario | Propietario, DocumentoEquino | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-PROP-001** | Un solo activo | Solo un propietario activo a la vez |
| **INV-PROP-002** | Documento firmado | Transferencia requiere documento con firma PQC |
| **INV-PROP-003** | Historial inmutable | No se pueden modificar registros pasados |
| **INV-PROP-004** | Verificación de propiedad | Propietario debe ser verificado en regularización |

---

### 7.3. Genealogia

**Descripción:** Representa el árbol genealógico del equino, opcionalmente registrado durante la regularización.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `padreDID` | DID? | ❌ | DID del padre | W3C DID |
| `madreDID` | DID? | ❌ | DID de la madre | W3C DID |
| `abueloPaternoDID` | DID? | ❌ | DID del abuelo paterno | W3C DID |
| `abuelaPaternaDID` | DID? | ❌ | DID de la abuela paterna | W3C DID |
| `abueloMaternoDID` | DID? | ❌ | DID del abuelo materno | W3C DID |
| `abuelaMaternaDID` | DID? | ❌ | DID de la abuela materna | W3C DID |
| `certificadoDNAId` | UUID? | ❌ | FK a documento de certificado DNA | UUID válido |
| `studBook` | string? | ❌ | Registro en Stud Book oficial | Máx 255 chars |
| `numeroRegistro` | string? | ❌ | Número de registro en Stud Book | Máx 100 chars |
| `coeficienteConsanguinidad` | decimal? | ❌ | Coeficiente de consanguinidad (0-1) | 0.0000 - 1.0000 |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(padreDID, madreDID)` | Factory method | DID?, DID? | Result<Genealogia, Error> |
| `validarConsanguinidad()` | Validar coeficiente < 0.25 | — | Result<boolean, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-GEN-001** | No auto-referencia | Padre y madre no pueden ser el mismo equino |
| **INV-GEN-002** | Coeficiente válido | Coeficiente de consanguinidad debe ser < 0.25 |
| **INV-GEN-003** | Certificado DNA válido | Si hay certificado, debe estar firmado por laboratorio acreditado |
| **INV-GEN-004** | DIDs de padres válidos | Si se proporcionan, deben existir en el sistema |

---

### 7.4. DocumentoEquino

**Descripción:** Representa un documento asociado al equino, opcionalmente adjuntado durante la regularización.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `tipo` | TipoDocumento | ✅ | Tipo de documento | Enum |
| `url` | URI | ✅ | Ubicación del documento (S3 WORM) | URI válida |
| `hashSHA512` | string | ✅ | Hash SHA-512 del contenido | 128 chars hex |
| `firmaPQC` | FirmaHibrida | ✅ | Firma criptográfica | PQC válida |
| `fechaEmision` | DateTime | ✅ | Fecha de emisión | No futura |
| `organismoEmisor` | string? | ❌ | Organismo que emitió el documento | Máx 255 chars |
| `ltvArchiveRef` | string? | ❌ | Referencia al archivo LTV | Máx 255 chars |
| `tamanoBytes` | long? | ❌ | Tamaño del documento en bytes | > 0 |
| `mimeType` | string? | ❌ | Tipo MIME del documento | MIME válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(tipo, url)` | Factory method | TipoDocumento, URI | Result<DocumentoEquino, Error> |
| `verificarIntegridad()` | Verificar hash y firma | — | Result<boolean, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-DOC-001** | Hash válido | Hash SHA-512 debe coincidir con contenido |
| **INV-DOC-002** | Firma PQC válida | Documento legal debe tener firma PQC + LTV |
| **INV-DOC-003** | URL inmutable | URL debe apuntar a storage inmutable (S3 WORM) |
| **INV-DOC-004** | Tipo válido | Tipo debe ser uno de los valores permitidos |

---

### 7.5. HistorialEstados

**Descripción:** Representa el historial de transiciones de estado vital del equino, preservando el DID provisional anterior.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `estadoAnterior` | EstadoVital | ✅ | Estado anterior a la transición | NN |
| `estadoNuevo` | EstadoVital | ✅ | Estado nuevo después de la transición | Activo |
| `didProvisionalAnterior` | DIDProvisional? | ❌ | DID provisional antes de la migración | Si aplica |
| `didDefinitivoNuevo` | DIDDefinitivo? | ❌ | DID definitivo después de la migración | Si aplica |
| `razon` | string | ✅ | Razón de la transición | Máx 500 chars |
| `actorDID` | DID | ✅ | DID del actor que realizó la transición | W3C DID |
| `fechaTransicion` | DateTime | ✅ | Fecha de la transición | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(estadoAnterior, estadoNuevo, razon)` | Factory method | EstadoVital, EstadoVital, string | Result<HistorialEstados, Error> |
| `esTransicionValida()` | Validar transición | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-HIST-001** | Transición válida | Solo se permiten transiciones válidas según máquina de estados |
| **INV-HIST-002** | DID provisional preservado | Si hay migración de DID, debe preservarse en historial |
| **INV-HIST-003** | Actor identificado | El actor que realizó la transición debe estar identificado |
| **INV-HIST-004** | Fecha consistente | Fecha de transición debe ser no futura |

---

### 7.6. AlertaRegularizacion

**Descripción:** Representa una alerta de regularización pendiente que debe cancelarse durante la regularización.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `tipo` | TipoAlerta | ✅ | Tipo de alerta | A_30_DIAS, A_7_DIAS, EN_DEADLINE, POST_DEADLINE_7_DIAS, ESCALAMIENTO_SENASA |
| `fechaProgramada` | DateTime | ✅ | Fecha programada de la alerta | No futura |
| `destinatarios` | DID[] | ✅ | Destinatarios de la alerta | Al menos 1 |
| `enviada` | boolean | ✅ | Si fue enviada | Default: false |
| `cancelada` | boolean | ✅ | Si fue cancelada | Default: false |
| `fechaCancelacion` | DateTime? | ❌ | Fecha de cancelación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `cancelar()` | Cancelar alerta | — | Result<void, Error> |
| `marcarEnviada()` | Marcar como enviada | — | void |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ALERT-001** | Cancelación obligatoria | Todas las alertas pendientes deben cancelarse en regularización |
| **INV-ALERT-002** | Tipo válido | Tipo debe ser uno de los valores permitidos |
| **INV-ALERT-003** | Destinatarios válidos | Debe haber al menos 1 destinatario |
| **INV-ALERT-004** | Fecha consistente | Fecha programada debe ser no futura |

---

## 8. Value Objects del UC

### 8.1. DID (Decentralized Identifier)

**Descripción:** Identificador descentralizado según estándar W3C DID Core.

**Formato:** `did:hayate:{uuid-v4}`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `method` | string | Método DID | Debe ser "hayate" |
| `identifier` | string | Identificador único | UUID v4 válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear()` | Factory method | DID |
| `validar()` | Validar formato | boolean |
| `toString()` | Representación string | string |
| `resolver()` | Resolver a DID Document | DIDDocument |

**Ejemplo:**

```typescript
const did = DID.crear();
console.log(did.toString()); 
// "did:hayate:550e8400-e29b-41d4-a716-446655440000"
```

---

### 8.2. DIDProvisional

**Descripción:** Identificador descentralizado provisional para equinos NN, con prefijo "nn".

**Formato:** `did:hayate:nn:{uuid-v4}`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `method` | string | Método DID | Debe ser "hayate" |
| `prefix` | string | Prefijo provisional | Debe ser "nn" |
| `identifier` | string | Identificador único | UUID v4 válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear()` | Factory method | DIDProvisional |
| `validar()` | Validar formato | boolean |
| `toString()` | Representación string | string |
| `convertirADIDDefinitivo()` | Convertir a DID definitivo | DIDDefinitivo |

**Ejemplo:**

```typescript
const didProv = DIDProvisional.crear();
console.log(didProv.toString()); 
// "did:hayate:nn:550e8400-e29b-41d4-a716-446655440000"

const didDef = didProv.convertirADIDDefinitivo();
console.log(didDef.toString()); 
// "did:hayate:550e8400-e29b-41d4-a716-446655440000"
```

---

### 8.3. DIDDefinitivo

**Descripción:** Identificador descentralizado definitivo para equinos identificados.

**Formato:** `did:hayate:{uuid-v4}`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `method` | string | Método DID | Debe ser "hayate" |
| `identifier` | string | Identificador único | UUID v4 válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear()` | Factory method | DIDDefinitivo |
| `validar()` | Validar formato | boolean |
| `toString()` | Representación string | string |

**Ejemplo:**

```typescript
const didDef = DIDDefinitivo.crear();
console.log(didDef.toString()); 
// "did:hayate:550e8400-e29b-41d4-a716-446655440000"
```

---

### 8.4. Microchip

**Descripción:** Identificador físico según ISO 11784/11785 (15 dígitos numéricos).

**Formato:** `[Código País 3][Código Fabricante 4][Número Serial 8]`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `numero` | string | Número de microchip | 15 dígitos numéricos |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(numero)` | Factory method | Microchip |
| `validar()` | Validar formato y checksum | boolean |
| `getCodigoPais()` | Obtener código de país | string (3 chars) |
| `getCodigoFabricante()` | Obtener código de fabricante | string (4 chars) |
| `getNumeroSerial()` | Obtener número serial | string (8 chars) |

**Ejemplo:**

```typescript
const microchip = Microchip.crear('032123456789012');
console.log(microchip.getCodigoPais()); // "032" (Argentina)
console.log(microchip.getCodigoFabricante()); // "1234"
console.log(microchip.getNumeroSerial()); // "56789012"
```

---

### 8.5. UELN (Universal Equine Life Number)

**Descripción:** Número de vida universal para équidos, estándar internacional.

**Formato:** `[Código País 3][Código Raza 3][Número Secuencial 9]`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `codigo` | string | Código UELN completo | 15 chars alfanuméricos |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(codigo)` | Factory method | UELN |
| `validar()` | Validar formato | boolean |
| `getCodigoPais()` | Obtener código de país | string (3 chars) |
| `getCodigoRaza()` | Obtener código de raza | string (3 chars) |
| `getNumeroSerial()` | Obtener número serial | string (9 chars) |

**Ejemplo:**

```typescript
const ueln = UELN.crear('ARG001234567890');
console.log(ueln.getCodigoPais()); // "ARG" (Argentina)
console.log(ueln.getCodigoRaza()); // "001" (Criollo)
console.log(ueln.getNumeroSerial()); // "234567890"
```

---

### 8.6. EstadoVital

**Descripción:** Estado del equino en el ciclo de vida.

**Valores:**

| Valor | Descripción | Transiciones Válidas |
|-------|-------------|---------------------|
| `NN` | No Identificado | → Activo (via regularización), → Fallecido |
| `Activo` | Identificado y operativo | → En_Rescate, → Retirado, → Fallecido |
| `En_Rescate` | En operativo de rescate | → En_Rehabilitacion, → Fallecido |
| `En_Rehabilitacion` | En rehabilitación | → Activo, → Adoptado, → Retirado, → Fallecido |
| `Adoptado` | En familia adoptiva | → Activo (si retorna), → Fallecido |
| `Retirado` | Retirado del servicio | → Fallecido |
| `Fallecido` | Fallecido (estado final) | — |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor)` | Factory method | EstadoVital |
| `esValido()` | Validar que es un estado permitido | boolean |
| `transicionesPermitidas()` | Obtener transiciones válidas | EstadoVitalEnum[] |
| `esTransicionValida(nuevo)` | Validar transición | boolean |

---

### 8.7. TransicionEstado

**Descripción:** Representa una transición de estado vital del equino.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `estadoAnterior` | EstadoVital | Estado anterior | Estado válido |
| `estadoNuevo` | EstadoVital | Estado nuevo | Estado válido |
| `fecha` | DateTime | Fecha de transición | No futura |
| `razon` | string | Razón de transición | Máx 500 chars |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(estadoAnterior, estadoNuevo, razon)` | Factory method | TransicionEstado |
| `esValida()` | Validar transición | boolean |

---

### 8.8. Visibilidad

**Descripción:** Controla qué campos del perfil del equino son visibles públicamente.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nivel` | NivelVisibilidadEnum | Nivel de visibilidad | Enum |
| `camposOcultos` | string[] | Campos específicos a ocultar | Lista de campos |
| `zkpProof` | string? | ZKP para verificar sin revelar | ZKP válido |

**Niveles:**

| Nivel | Descripción | Acceso |
|-------|-------------|--------|
| `Publico` | Visible para todos | Sin autenticación |
| `Restringido` | Solo usuarios autorizados | Autenticación + autorización |
| `Privado` | Solo propietario y autoridades | Autenticación + ownership |
| `Anonimo` | Identidad protegida con ZKP | ZKP verification |

---

### 8.9. FirmaHibrida

**Descripción:** Firma criptográfica híbrida (clásica + post-cuántica) con LTV.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `clasica` | string | Firma Ed25519 (base64) | Base64 válido |
| `pqc` | string | Firma ML-DSA-65 (base64) | Base64 válido |
| `timestamp` | DateTime | Timestamp RFC 3161 | Timestamp válido |
| `ltvArchiveRef` | string | Referencia al archivo LTV | Referencia válida |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `validar()` | Validar ambas firmas | boolean |

---

### 8.10. AtributoVersionado

**Descripción:** Representa un cambio en un atributo del equino, con versionado y audit trail.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nombre` | string | Nombre del atributo | Máx 100 chars |
| `valor` | any | Nuevo valor del atributo | Según tipo |
| `version` | integer | Número de versión | >= 1 |
| `fechaCambio` | DateTime | Fecha del cambio | No futura |
| `actorDID` | DID | DID del actor que realizó el cambio | W3C DID |
| `justificacion` | string | Razón del cambio | Máx 500 chars |

---

### 8.11. CoordenadasGPS

**Descripción:** Coordenadas geográficas con sanitización para privacidad.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `latitud` | decimal | Latitud (-90 a 90) | -90 <= lat <= 90 |
| `longitud` | decimal | Longitud (-180 a 180) | -180 <= lon <= 180 |
| `precision` | decimal? | Precisión en metros | > 0 |
| `fechaCaptura` | DateTime | Fecha de captura | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `validar()` | Validar rango de coordenadas | boolean |
| `sanitizar()` | Reducir precisión para privacidad | CoordenadasGPS |

---

### 8.12. IdentificadorVinculado

**Descripción:** Representa un identificador vinculado al equino durante la regularización.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipo` | TipoIdentificador | Tipo de identificador | Microchip o UELN |
| `valor` | string | Valor del identificador | Según tipo |
| `fechaVinculacion` | DateTime | Fecha de vinculación | No futura |
| `organismoCertificador` | string? | Organismo que certificó | SENASA o Stud Book |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(tipo, valor)` | Factory method | IdentificadorVinculado |
| `validar()` | Validar formato | boolean |

---

## 9. Enumeraciones

### 9.1. Sexo

| Valor | Descripción | Código |
|-------|-------------|--------|
| `Macho` | Equino masculino | M |
| `Hembra` | Equino femenino | H |
| `Capon` | Equino masculino castrado | C |

### 9.2. TipoIdentificador

| Valor | Descripción | Formato | Ejemplo |
|-------|-------------|---------|---------|
| `DID` | Decentralized Identifier | `did:hayate:{uuid}` | `did:hayate:550e8400-...` |
| `Microchip` | Microchip ISO 11784/11785 | 15 dígitos | `032123456789012` |
| `UELN` | Universal Equine Life Number | 15 chars alfanuméricos | `ARG001234567890` |
| `RegistroSENASA` | Registro SENASA | Variable | `SEN-2020-12345` |
| `RegistroFEI` | Registro FEI | Variable | `FEI-ARG-12345` |
| `RegistroStudBook` | Registro Stud Book | Variable | `SB-ARG-12345` |
| `NombreRegistrado` | Nombre oficial registrado | Texto | `Relámpago del Sur` |
| `Tattoo` | Tatuaje identificador | Alfanumérico | `TAT-12345` |
| `Otro` | Otro tipo de identificador | Variable | `CUSTOM-123` |

### 9.3. TipoPropietario

| Valor | Descripción | Ejemplo |
|-------|-------------|---------|
| `Particular` | Persona física | Juan Pérez |
| `Santuario` | Organización de rescate | Refugio Los Aromos |
| `Haras` | Establecimiento de cría | Haras El Paraíso |
| `Federacion` | Federación ecuestre | Federación Ecuestre Argentina |
| `Estado` | Entidad gubernamental | SENASA |
| `Otro` | Otro tipo | ONG Animal Welfare |

### 9.4. TipoDocumento

| Valor | Descripción | Retención | Requiere PQC |
|-------|-------------|-----------|--------------|
| `CertificadoNacimiento` | Certificado de nacimiento | Permanente | ✅ Sí |
| `CertificadoDefuncion` | Certificado de defunción | Permanente | ✅ Sí |
| `ContratoAdopcion` | Contrato de adopción | 20 años | ✅ Sí |
| `ContratoTransferencia` | Contrato de transferencia | 20 años | ✅ Sí |
| `CertificadoSanitario` | Certificado sanitario | 10 años | ✅ Sí |
| `CertificadoVacunacion` | Certificado de vacunación | 5 años | ❌ No |
| `CertificadoDNA` | Certificado de parentesco DNA | Permanente | ✅ Sí |
| `CertificadoCompetencia` | Certificado de competición | 10 años | ❌ No |
| `PasaporteVida` | Pasaporte de Vida (VC consolidado) | Permanente | ✅ Sí |
| `Foto` | Fotografía del equino | 5 años | ❌ No |
| `Video` | Video del equino | 5 años | ❌ No |
| `Otro` | Otro tipo de documento | Variable | Según caso |

### 9.5. NivelVisibilidad

| Valor | Descripción | Acceso |
|-------|-------------|--------|
| `Publico` | Visible para todos | Sin autenticación |
| `Restringido` | Solo usuarios autorizados | Autenticación + autorización |
| `Privado` | Solo propietario y autoridades | Autenticación + ownership |
| `Anonimo` | Identidad protegida con ZKP | ZKP verification |

### 9.6. EstadoVitalEnum

| Valor | Descripción | Transiciones Válidas |
|-------|-------------|---------------------|
| `NN` | No Identificado | → Activo (via regularización), → Fallecido |
| `Activo` | Identificado y operativo | → En_Rescate, → Retirado, → Fallecido |
| `En_Rescate` | En operativo de rescate | → En_Rehabilitacion, → Fallecido |
| `En_Rehabilitacion` | En rehabilitación | → Activo, → Adoptado, → Retirado, → Fallecido |
| `Adoptado` | En familia adoptiva | → Activo (si retorna), → Fallecido |
| `Retirado` | Retirado del servicio | → Fallecido |
| `Fallecido` | Fallecido (estado final) | — |

### 9.7. TipoAlerta

| Valor | Descripción | Días Antes/Después del Deadline |
|-------|-------------|--------------------------------|
| `A_30_DIAS` | Alerta 30 días antes | -30 |
| `A_7_DIAS` | Alerta 7 días antes | -7 |
| `EN_DEADLINE` | Alerta en el deadline | 0 |
| `POST_DEADLINE_7_DIAS` | Alerta 7 días después | +7 |
| `ESCALAMIENTO_SENASA` | Escalamiento a SENASA | +14 |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```plantuml
@startuml UC03_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del Modelo UC03 (疾風)

entity "Equino" as Equino {
  * id: UUID
  * didProvisional: DIDProvisional
  * didDefinitivo: DIDDefinitivo
  --
  estadoVital: EstadoVital
  version: integer
}

entity "Identificador" as Identificador {
  * id: UUID
  * equinoId: UUID
  --
  tipo: TipoIdentificador
  valor: string
  verificado: boolean
}

entity "Propietario" as Propietario {
  * id: UUID
  * equinoId: UUID
  --
  actorDID: DID
  tipo: TipoPropietario
  activo: boolean
}

entity "Genealogia" as Genealogia {
  * id: UUID
  * equinoId: UUID
  --
  padreDID: DID
  madreDID: DID
  coeficienteConsanguinidad: decimal
}

entity "DocumentoEquino" as Documento {
  * id: UUID
  * equinoId: UUID
  --
  tipo: TipoDocumento
  url: URI
  hashSHA512: string
}

entity "HistorialEstados" as Historial {
  * id: UUID
  * equinoId: UUID
  --
  estadoAnterior: EstadoVital
  estadoNuevo: EstadoVital
  didProvisionalAnterior: DIDProvisional
  didDefinitivoNuevo: DIDDefinitivo
}

entity "AlertaRegularizacion" as Alerta {
  * id: UUID
  * equinoId: UUID
  --
  tipo: TipoAlerta
  fechaProgramada: DateTime
  cancelada: boolean
}

Equino ||--o{ Identificador : "tiene 0..*"
Equino ||--o{ Propietario : "historial 0..*"
Equino ||--o| Genealogia : "tiene 0..1"
Equino ||--o{ Documento : "tiene 0..*"
Equino ||--o{ Historial : "tiene 1..*"
Equino ||--o{ Alerta : "tiene pendientes 0..*"

note right of Equino
  **Aggregate Root**
  - Controla migración
  - Controla transición
  - Emite eventos
end note

note right of Historial
  **Preserva DID provisional**
  en transición NN → Activo
end note

@enduml
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Equino → Identificador** | Composición | 0..* | Un equino puede tener múltiples identificadores | Al menos 1 después de regularización |
| **Equino → Propietario** | Agregación | 0..* | Historial de propietarios (solo uno activo) | Un solo propietario activo |
| **Equino → Genealogía** | Composición | 0..1 | Genealogía opcional | Máximo una genealogía |
| **Equino → DocumentoEquino** | Agregación | 0..* | Documentos asociados | Sin límite |
| **Equino → HistorialEstados** | Composición | 1..* | Historial de transiciones de estado | Al menos 1 (NN → Activo) |
| **Equino → AlertaRegularizacion** | Agregación | 0..* | Alertas pendientes de regularización | Todas se cancelan en regularización |
| **Equino → DIDProvisional** | Asociación | 1..1 | Un equino es identificado por un DID provisional | Formato did:hayate:nn:{uuid} |
| **Equino → DIDDefinitivo** | Asociación | 0..1 | Un equino puede ser identificado por un DID definitivo | Formato did:hayate:{uuid} |
| **Identificador → Microchip** | Asociación | 0..1 | Puede ser microchip | Si tipo = Microchip |
| **Identificador → UELN** | Asociación | 0..1 | Puede ser UELN | Si tipo = UELN |
| **DocumentoEquino → FirmaHibrida** | Composición | 1..1 | Firmado con firma híbrida | Siempre presente |
| **HistorialEstados → TransicionEstado** | Composición | 1..1 | Contiene transición de estado | Siempre presente |
| **AlertaRegularizacion → TipoAlerta** | Asociación | 1..1 | Tiene un tipo de alerta | Siempre presente |
| **Equino → TransicionEstado** | Asociación | 1..* | Tiene múltiples transiciones | Al menos 1 |
| **Equino → IdentificadorVinculado** | Asociación | 0..* | Tiene identificadores vinculados | Al menos 1 después de regularización |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC03-001** | Unicidad de DID definitivo | Cada equino regularizado tiene un DID definitivo único | `DIDDefinitivo` debe ser único | 🔴 Crítica |
| **INV-UC03-002** | Al menos un identificador | Todo equino regularizado debe tener al menos un identificador | `identificadores.length >= 1` | 🔴 Crítica |
| **INV-UC03-003** | Un solo propietario activo | Solo un propietario activo a la vez | `propietarios.filter(p => p.activo).length <= 1` | 🔴 Crítica |
| **INV-UC03-004** | Estado vital válido | Estado debe ser uno de los valores permitidos | `EstadoVital.validar()` | 🔴 Crítica |
| **INV-UC03-005** | Transición de estado válida | Solo se permite transición NN → Activo | `estadoVitalAnterior == NN && estadoVitalNuevo == Activo` | 🔴 Crítica |
| **INV-UC03-006** | Versionado positivo | Versión debe ser >= 0 | `version >= 0` | 🟠 Alta |
| **INV-UC03-007** | Timestamps consistentes | `createdAt <= updatedAt` | `createdAt <= updatedAt` | 🟠 Alta |
| **INV-UC03-008** | Nombre no vacío | Nombre debe tener 1-100 caracteres | `nombre.length >= 1 && nombre.length <= 100` | 🔴 Crítica |
| **INV-UC03-009** | Sexo válido | Sexo debe ser Macho, Hembra o Capon | `sexo in [Macho, Hembra, Capon]` | 🔴 Crítica |
| **INV-UC03-010** | DID provisional preservado | El DID provisional debe mantenerse en historial | `historialEstados.exists(h => h.didProvisionalAnterior != null)` | 🔴 Crítica |
| **INV-UC03-011** | Identificadores verificados | Los identificadores deben estar verificados | `identificadores.all(i => i.verificado)` | 🔴 Crítica |
| **INV-UC03-012** | Alertas canceladas | Todas las alertas pendientes deben estar canceladas | `alertasPendientes.all(a => a.cancelada)` | 🔴 Crítica |
| **INV-UC03-013** | Legal Hold resuelto | Si había Legal Hold, debe estar resuelto | `!legalHoldActivo || legalHoldResuelto` | 🔴 Crítica |
| **INV-UC03-014** | Historial completo | Debe haber al menos una entrada en historial | `historialEstados.length >= 1` | 🔴 Crítica |
| **INV-UC03-015** | Migración atómica | DID, estado e identificadores deben migrarse juntos | Transacción ACID | 🔴 Crítica |
| **INV-UC03-016** | Deadline vigente | La regularización debe ocurrir dentro del deadline | `fechaRegularizacion <= deadline` | 🔴 Crítica |
| **INV-UC03-017** | Validación regulatoria | Microchip/UELN deben estar validados con SENASA/Stud Book | `identificadores.all(i => i.verificado)` | 🔴 Crítica |
| **INV-UC03-018** | Tenant isolation | Equino pertenece a un único tenant | `tenantId` debe existir | 🔴 Crítica |
| **INV-UC03-019** | PII encryption | Campos PII deben estar cifrados | Encryption check | 🔴 Crítica |
| **INV-UC03-020** | Audit trail | Todos los cambios deben estar logueados | KIZUSHI logging | 🔴 Crítica |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc03.ts
class InvarianteUC03 {
  public static asegurarUnicidadDIDDefinitivo(
    did: DIDDefinitivo, 
    repository: EquinoRepository
  ): void {
    const existente = repository.findByDIDDefinitivo(did);
    if (existente) {
      throw new InvarianteVioladoError(`DID definitivo ${did} ya existe`);
    }
  }
  
  public static asegurarAlMenosUnIdentificador(equino: Equino): void {
    if (equino.identificadores.length === 0) {
      throw new InvarianteVioladoError('Equino regularizado debe tener al menos un identificador');
    }
  }
  
  public static asegurarUnSoloPropietarioActivo(equino: Equino): void {
    const activos = equino.propietarios.filter(p => p.activo);
    if (activos.length > 1) {
      throw new InvarianteVioladoError('Solo puede haber un propietario activo');
    }
  }
  
  public static asegurarTransicionEstadoValida(equino: Equino, nuevoEstado: EstadoVital): void {
    if (equino.estadoVital !== EstadoVital.NN || nuevoEstado !== EstadoVital.Activo) {
      throw new InvarianteVioladoError(`Transición inválida: ${equino.estadoVital} → ${nuevoEstado}`);
    }
  }
  
  public static asegurarDIDProvisionalPreservado(equino: Equino): void {
    const historialConDID = equino.historialEstados.filter(h => h.didProvisionalAnterior != null);
    if (historialConDID.length === 0) {
      throw new InvarianteVioladoError('DID provisional debe preservarse en historial');
    }
  }
  
  public static asegurarIdentificadoresVerificados(equino: Equino): void {
    const noVerificados = equino.identificadores.filter(i => !i.verificado);
    if (noVerificados.length > 0) {
      throw new InvarianteVioladoError('Todos los identificadores deben estar verificados');
    }
  }
  
  public static asegurarAlertasCanceladas(equino: Equino): void {
    const noCanceladas = equino.alertasPendientes.filter(a => !a.cancelada);
    if (noCanceladas.length > 0) {
      throw new InvarianteVioladoError('Todas las alertas pendientes deben estar canceladas');
    }
  }
  
  public static asegurarLegalHoldResuelto(equino: Equino): void {
    if (equino.legalHoldActivo && !equino.legalHoldResuelto) {
      throw new InvarianteVioladoError('Legal Hold debe estar resuelto para regularizar');
    }
  }
  
  public static asegurarHistorialCompleto(equino: Equino): void {
    if (equino.historialEstados.length < 1) {
      throw new InvarianteVioladoError('Debe haber al menos una entrada en historial');
    }
  }
  
  public static asegurarMigracionAtomica(equino: Equino): void {
    // Verificar que DID, estado e identificadores se migraron juntos
    const didMigrado = equino.didDefinitivo != null;
    const estadoActualizado = equino.estadoVital === EstadoVital.Activo;
    const identificadoresVinculados = equino.identificadores.length > 0;
    
    if (!(didMigrado && estadoActualizado && identificadoresVinculados)) {
      throw new InvarianteVioladoError('Migración debe ser atómica: DID + estado + identificadores');
    }
  }
  
  public static asegurarDeadlineVigente(equino: Equino, fechaRegularizacion: DateTime): void {
    const deadline = equino.fechaRegistro.plus({ days: 90 });
    if (fechaRegularizacion > deadline) {
      throw new InvarianteVioladoError(`Regularización fuera de deadline: ${deadline}`);
    }
  }
  
  public static asegurarValidacionRegulatoria(equino: Equino): void {
    const microchipValidado = equino.identificadores.some(i => 
      i.tipo === TipoIdentificador.Microchip && i.verificado
    );
    const uelnValidado = equino.identificadores.some(i => 
      i.tipo === TipoIdentificador.UELN && i.verificado
    );
    
    if (!microchipValidado && !uelnValidado) {
      throw new InvarianteVioladoError('Al menos un identificador debe estar validado regulatoriamente');
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC03

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-001** | Identidad única para cada equino | `INV-UC03-001` (unicidad DID definitivo) |
| **BR-UMA-002** | Unicidad de microchip | `INV-ID-001` (unicidad por tipo y valor) |
| **BR-UMA-003** | Formato de microchip ISO 11784/11785 | `Microchip.validar()` |
| **BR-UMA-004** | Formato de UELN | `UELN.validar()` |
| **BR-UMA-005** | Al menos un identificador obligatorio | `INV-UC03-002` |
| **BR-UMA-006** | Unicidad de UELN | `INV-ID-001` (unicidad por tipo y valor) |
| **BR-UMA-007** | Verificación con SENASA/Stud Book | `INV-UC03-017` |
| **BR-UMA-008** | Formato de nombres y alias | `Equino.nombre` validation |
| **BR-UMA-009** | Migración de DID con preservación de historial | `INV-UC03-010` |
| **BR-UMA-010** | Vinculación de identificadores | `Identificador.crear()` |
| **BR-UMA-011** | Transiciones de estado válidas | `INV-UC03-005` |
| **BR-UMA-012** | Regularización en 90 días | `INV-UC03-016` |
| **BR-UMA-013** | Cancelación de alertas al regularizar | `INV-UC03-012` |
| **BR-UMA-014** | Eutanasia requiere aprobación de AI Ethics Board | No aplica directamente |
| **BR-UMA-015** | Notificación a SENASA post-regularización | `INV-UC03-017` |
| **BR-UMA-016** | Notificación a Stud Book post-regularización | `INV-UC03-017` |
| **BR-UMA-017** | Legal Hold debe resolverse antes de regularizar | `INV-UC03-013` |
| **BR-UMA-018** | Preservación de DID provisional en historial | `INV-UC03-010` |

### 12.2. Reglas Específicas de UC03

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC03-001** | Migración atómica de DID | `INV-UC03-015` + transacción ACID |
| **BR-UC03-002** | Transición de estado NN → Activo | `INV-UC03-005` + state machine |
| **BR-UC03-003** | Validación regulatoria obligatoria | `INV-UC03-017` + SENASA/Stud Book APIs |
| **BR-UC03-004** | Cancelación automática de alertas | `INV-UC03-012` + Alert Scheduler |
| **BR-UC03-005** | Resolución de Legal Hold | `INV-UC03-013` + HOUSHI validation |
| **BR-UC03-006** | Preservación de historial | `INV-UC03-010` + HistorialEstados entity |
| **BR-UC03-007** | Notificación a stakeholders | `INV-UC03-017` + NOTIFY + SENASA + Stud Book |
| **BR-UC03-008** | Deadline vigente | `INV-UC03-016` + date validation |
| **BR-UC03-009** | Identificadores verificados | `INV-UC03-011` + verification check |
| **BR-UC03-010** | Tenant isolation | `INV-UC03-018` + RLS policies |
| **BR-UC03-011** | PII encryption | `INV-UC03-019` + AES-256-GCM |
| **BR-UC03-012** | Audit trail | `INV-UC03-020` + KIZUSHI logging |
| **BR-UC03-013** | Versionado optimistic locking | `INV-UC03-006` + version field |
| **BR-UC03-014** | Transacción ACID completa | `INV-UC03-015` + database transaction |
| **BR-UC03-015** | Fallback graceful para APIs externas | Circuit breakers + local validation |
| **BR-UC03-016** | Idempotency para reintentos | Idempotency-Key header |
| **BR-UC03-017** | Dry-run mode para validación | X-Dry-Run header |
| **BR-UC03-018** | Migración de DID con preservación | `INV-UC03-010` + historial |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc03.ts
class ReglasNegocioUC03 {
  // BR-UC03-001: Migración atómica de DID
  public static async migrarDIDAtomicamente(
    equino: Equino, 
    didDefinitivo: DIDDefinitivo
  ): Promise<Result<void, Error>> {
    // Iniciar transacción ACID
    const transaction = await db.beginTransaction();
    
    try {
      // 1. Generar DID definitivo
      const didDoc = await DIDDocument.crear(didDefinitivo);
      
      // 2. Publicar en resolver
      await didResolver.publicar(didDoc);
      
      // 3. Actualizar equino
      equino.didDefinitivo = didDefinitivo;
      
      // 4. Preservar DID provisional en historial
      const historial = HistorialEstados.crear(
        equino.estadoVital,
        EstadoVital.Activo,
        `Migración DID: ${equino.didProvisional} → ${didDefinitivo}`
      );
      historial.didProvisionalAnterior = equino.didProvisional;
      historial.didDefinitivoNuevo = didDefinitivo;
      
      equino.historialEstados.push(historial);
      
      // 5. Commit transacción
      await transaction.commit();
      
      return Result.ok(undefined);
    } catch (error) {
      await transaction.rollback();
      return Result.fail(new DIDMigrationError(error));
    }
  }
  
  // BR-UC03-002: Transición de estado NN → Activo
  public static validarTransicionNNaActivo(equino: Equino): Result<void, Error> {
    if (equino.estadoVital !== EstadoVital.NN) {
      return Result.fail(new InvalidTransitionError(
        `Estado actual: ${equino.estadoVital}, esperado: NN`
      ));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC03-003: Validación regulatoria obligatoria
  public static async validarRegulatoriamente(
    identificadores: Identificador[]
  ): Promise<Result<void, Error>> {
    for (const id of identificadores) {
      if (id.tipo === TipoIdentificador.Microchip) {
        const validacion = await senasaAPI.validarMicrochip(id.valor);
        if (!validacion.esValido) {
          return Result.fail(new RegulatoryValidationError(
            `Microchip ${id.valor} no válido según SENASA`
          ));
        }
      } else if (id.tipo === TipoIdentificador.UELN) {
        const validacion = await studBookAPI.validarUELN(id.valor);
        if (!validacion.esValido) {
          return Result.fail(new RegulatoryValidationError(
            `UELN ${id.valor} no válido según Stud Book`
          ));
        }
      }
    }
    return Result.ok(undefined);
  }
  
  // BR-UC03-004: Cancelación automática de alertas
  public static async cancelarAlertasAutomaticamente(
    equinoId: UUID
  ): Promise<Result<void, Error>> {
    const alertas = await alertaRepository.findByEquinoId(equinoId);
    const alertasPendientes = alertas.filter(a => !a.enviada && !a.cancelada);
    
    for (const alerta of alertasPendientes) {
      await alerta.cancelar();
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC03-005: Resolución de Legal Hold
  public static async resolverLegalHold(
    equino: Equino
  ): Promise<Result<void, Error>> {
    if (!equino.legalHoldActivo) {
      return Result.ok(undefined); // No hay Legal Hold que resolver
    }
    
    // Validar con HOUSHI que la denuncia fue archivada
    const denuncia = await houshiAPI.obtenerDenuncia(equino.denunciaId);
    if (!denuncia.archivada) {
      return Result.fail(new LegalHoldNotResolvedError(
        'La denuncia no ha sido archivada por autoridad competente'
      ));
    }
    
    // Resolver Legal Hold
    equino.legalHoldActivo = false;
    equino.legalHoldResuelto = true;
    
    return Result.ok(undefined);
  }
  
  // BR-UC03-006: Preservación de historial
  public static asegurarPreservacionHistorial(equino: Equino): Result<void, Error> {
    const historialConDID = equino.historialEstados.filter(h => 
      h.didProvisionalAnterior != null
    );
    
    if (historialConDID.length === 0) {
      return Result.fail(new HistoryPreservationError(
        'DID provisional debe preservarse en historial'
      ));
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC03-007: Notificación a stakeholders
  public static async notificarStakeholders(
    equino: Equino,
    identificadores: Identificador[]
  ): Promise<Result<void, Error>> {
    // Notificar a propietario
    await notifyAPI.enviarNotificacion(equino.propietarioActivo.actorDID, {
      tipo: 'equino_regularizado',
      equinoId: equino.id,
      didDefinitivo: equino.didDefinitivo,
    });
    
    // Notificar a coordinador
    await notifyAPI.enviarNotificacion(equino.coordinadorDID, {
      tipo: 'equino_regularizado',
      equinoId: equino.id,
    });
    
    // Notificar a SENASA si hay microchip
    const microchip = identificadores.find(i => i.tipo === TipoIdentificador.Microchip);
    if (microchip) {
      await senasaAPI.notificarRegularizacion({
        equinoId: equino.id,
        microchip: microchip.valor,
        didDefinitivo: equino.didDefinitivo,
      });
    }
    
    // Notificar a Stud Book si hay UELN
    const ueln = identificadores.find(i => i.tipo === TipoIdentificador.UELN);
    if (ueln) {
      await studBookAPI.notificarRegularizacion({
        equinoId: equino.id,
        ueln: ueln.valor,
        didDefinitivo: equino.didDefinitivo,
      });
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC03-008: Deadline vigente
  public static validarDeadlineVigente(equino: Equino): Result<void, Error> {
    const deadline = equino.fechaRegistro.plus({ days: 90 });
    const hoy = DateTime.now();
    
    if (hoy > deadline) {
      return Result.fail(new DeadlineExceededError(
        `Deadline de regularización vencido: ${deadline}`
      ));
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Regularización Completa con Microchip y UELN

```typescript
// ejemplo-1-regularizacion-completa.ts
import { Equino, RegularizarEquinoCommand, DIDDefinitivo, Microchip, UELN, EstadoVital } from './domain';

// 1. Cargar equino NN existente
const equinoNN = await equinoRepository.findById('equino-nn-123');

// 2. Preparar command de regularización
const command: RegularizarEquinoCommand = {
  microchip: '032123456789012',
  ueln: 'ARG001234567890',
  actorDID: 'did:hayate:coordinador-456',
  tenantId: 'tenant-123-uuid',
};

// 3. Regularizar equino
const resultado = await Equino.regularizar(equinoNN, command);

if (resultado.isFailure) {
  console.error('Error:', resultado.error.message);
  return;
}

const equinoRegularizado = resultado.value;

// 4. Resultado
console.log('DID definitivo:', equinoRegularizado.didDefinitivo.toString()); 
// "did:hayate:550e8400-e29b-41d4-a716-446655440000"

console.log('Estado vital:', equinoRegularizado.estadoVital.valor); 
// "Activo"

console.log('Identificadores:', equinoRegularizado.identificadores.length); 
// 2 (microchip + UELN)

console.log('Historial de estados:', equinoRegularizado.historialEstados.length); 
// 1 (NN → Activo)

console.log('Alertas canceladas:', equinoRegularizado.alertasPendientes.filter(a => a.cancelada).length); 
// 4 (30d, 7d, 0d, +7d)
```

---

### 13.2. Ejemplo 2: Regularización Solo con Microchip

```typescript
// ejemplo-2-regularizacion-solo-microchip.ts
import { Equino, RegularizarEquinoCommand } from './domain';

const equinoNN = await equinoRepository.findById('equino-nn-456');

const command: RegularizarEquinoCommand = {
  microchip: '076123456789012',
  // Sin UELN
  actorDID: 'did:hayate:veterinario-789',
  tenantId: 'tenant-123-uuid',
};

const resultado = await Equino.regularizar(equinoNN, command);

if (resultado.isSuccess) {
  console.log('Equino regularizado solo con microchip');
  console.log('Identificadores:', resultado.value.identificadores.length); 
  // 1 (solo microchip)
}
```

---

### 13.3. Ejemplo 3: Regularización con Genealogía

```typescript
// ejemplo-3-regularizacion-con-genealogia.ts
import { Equino, RegularizarEquinoCommand, Genealogia } from './domain';

const equinoNN = await equinoRepository.findById('equino-nn-789');

const command: RegularizarEquinoCommand = {
  microchip: '032123456789012',
  ueln: 'ARG001234567890',
  genealogia: {
    padreDID: 'did:hayate:padre-uuid',
    madreDID: 'did:hayate:madre-uuid',
    coeficienteConsanguinidad: 0.0625,
  },
  actorDID: 'did:hayate:coordinador-456',
  tenantId: 'tenant-123-uuid',
};

const resultado = await Equino.regularizar(equinoNN, command);

if (resultado.isSuccess) {
  console.log('Equino regularizado con genealogía');
  console.log('Coeficiente de consanguinidad:', resultado.value.genealogia?.coeficienteConsanguinidad); 
  // 0.0625
}
```

---

### 13.4. Ejemplo 4: Regularización con Legal Hold Resuelto

```typescript
// ejemplo-4-regularizacion-con-legal-hold.ts
import { Equino, RegularizarEquinoCommand } from './domain';

const equinoNN = await equinoRepository.findById('equino-nn-012');

// Verificar que Legal Hold está resuelto
if (equinoNN.legalHoldActivo && !equinoNN.legalHoldResuelto) {
  console.error('Legal Hold activo sin resolver');
  return;
}

const command: RegularizarEquinoCommand = {
  microchip: '032123456789012',
  actorDID: 'did:hayate:coordinador-456',
  tenantId: 'tenant-123-uuid',
};

const resultado = await Equino.regularizar(equinoNN, command);

if (resultado.isSuccess) {
  console.log('Equino regularizado con Legal Hold resuelto');
  console.log('Legal Hold activo:', resultado.value.legalHoldActivo); 
  // false
}
```

---

### 13.5. Ejemplo 5: Regularización con Deadline Vencido (Excepción)

```typescript
// ejemplo-5-regularizacion-deadline-vencido.ts
import { Equino, RegularizarEquinoCommand, DeadlineExceededError } from './domain';

const equinoNN = await equinoRepository.findById('equino-nn-013');

// Verificar deadline
const deadline = equinoNN.fechaRegistro.plus({ days: 90 });
const hoy = DateTime.now();

if (hoy > deadline) {
  console.error('Deadline de regularización vencido');
  
  // Notificar a SENASA automáticamente
  await senasaAPI.notificarIncumplimiento({
    equinoId: equinoNN.id,
    codigoCaso: equinoNN.codigoCaso,
    fechaRegistro: equinoNN.fechaRegistro,
    deadline: deadline,
  });
  
  // Actualizar estado a "No Regularizado"
  equinoNN.estadoVital = EstadoVital.NoRegularizado;
  await equinoRepository.save(equinoNN);
  
  return;
}

// Continuar con regularización normal
const command: RegularizarEquinoCommand = {
  microchip: '032123456789012',
  actorDID: 'did:hayate:coordinador-456',
  tenantId: 'tenant-123-uuid',
};

const resultado = await Equino.regularizar(equinoNN, command);
```

---

### 13.6. Ejemplo 6: Regularización con Documentos Adicionales

```typescript
// ejemplo-6-regularizacion-con-documentos.ts
import { Equino, RegularizarEquinoCommand, DocumentoEquino } from './domain';

const equinoNN = await equinoRepository.findById('equino-nn-014');

const command: RegularizarEquinoCommand = {
  microchip: '032123456789012',
  ueln: 'ARG001234567890',
  documentos: [
    {
      tipo: 'CertificadoSanitario',
      url: 's3://hayate-worm/docs/cert-sanitario-123.pdf',
      hashSHA512: 'a1b2c3d4e5f6...',
      fechaEmision: new Date(),
      organismoEmisor: 'SENASA',
    },
    {
      tipo: 'Foto',
      url: 's3://hayate-worm/fotos/foto-adicional-123.jpg',
      hashSHA512: 'b2c3d4e5f6a1...',
      fechaEmision: new Date(),
    },
  ],
  actorDID: 'did:hayate:coordinador-456',
  tenantId: 'tenant-123-uuid',
};

const resultado = await Equino.regularizar(equinoNN, command);

if (resultado.isSuccess) {
  console.log('Equino regularizado con documentos adicionales');
  console.log('Documentos:', resultado.value.documentos.length); 
  // 2 (certificado sanitario + foto)
}
```

---

### 13.7. Ejemplo 7: Migración de DID con Preservación de Historial

```typescript
// ejemplo-7-migracion-did-historial.ts
import { Equino, DIDProvisional, DIDDefinitivo, HistorialEstados } from './domain';

const equinoNN = await equinoRepository.findById('equino-nn-015');

// 1. Generar DID definitivo
const didDefinitivo = DIDDefinitivo.crear();

// 2. Migrar DID
const resultadoMigracion = await equinoNN.migrarDID(didDefinitivo);

if (resultadoMigracion.isFailure) {
  console.error('Error en migración de DID:', resultadoMigracion.error.message);
  return;
}

// 3. Verificar que DID provisional está en historial
const historialConDIDProvisional = equinoNN.historialEstados.filter(h => 
  h.didProvisionalAnterior != null
);

console.log('Historial con DID provisional:', historialConDIDProvisional.length); 
// 1

console.log('DID provisional anterior:', historialConDIDProvisional[0].didProvisionalAnterior.toString()); 
// "did:hayate:nn:550e8400-e29b-41d4-a716-446655440000"

console.log('DID definitivo nuevo:', historialConDIDProvisional[0].didDefinitivoNuevo.toString()); 
// "did:hayate:550e8400-e29b-41d4-a716-446655440000"
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 7 entidades, 12 VOs, 7 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar validaciones de transición |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 8+ entidades, 15+ VOs, 10+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 7 | 8+ | Agregar DIDMigracion entity |
| **Value Objects** | 12 | 15+ | Agregar CertificadoVital, etc. |
| **Enumeraciones** | 7 | 10+ | Agregar TipoEstado, TipoCertificado |
| **Relaciones** | 15 | 20+ | Agregar relaciones con otros UCs |
| **Domain Events** | 4 | 20+ | Agregar todos los eventos del EPIC |

### 14.3. Criterios de Evolución

El modelo evoluciona cuando:

1. **Nuevos requisitos** del UC lo requieren
2. **Diagramas de estados** revelan nuevas entidades
3. **Diagramas de robustez** identifican nuevos boundaries
4. **Diagramas de secuencia** muestran nuevas interacciones
5. **Modelo de datos** requiere normalización adicional

---

## 15. Consideraciones de Persistencia

### 15.1. Estrategia de Persistencia

**Event Sourcing + CQRS:**

- **Command Side**: Equino aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 15.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **Equino** | `uma.equinos` | Aggregate root table |
| **Identificador** | `uma.identificadores` | Child table con FK |
| **Propietario** | `uma.propietarios` | Child table con FK |
| **Genealogia** | `uma.genealogias` | 1:1 relationship |
| **DocumentoEquino** | `uma.documentos` | Child table con FK |
| **HistorialEstados** | `uma.historial_estados` | Child table con FK |
| **AlertaRegularizacion** | `uma.alertas_regularizacion` | Child table con FK |
| **DIDProvisional** | Embedded en `equinos.did_provisional` | Value object column |
| **DIDDefinitivo** | Embedded en `equinos.did_definitivo` | Value object column |
| **Microchip** | Embedded en `identificadores.valor` | Value object column |
| **UELN** | Embedded en `identificadores.valor` | Value object column |
| **EstadoVital** | Embedded en `equinos.estado_vital` | Enum column |
| **Visibilidad** | Embedded en `equinos.visibilidad` | JSONB column |
| **FirmaHibrida** | Embedded en `documentos.firma_pqc` | JSONB column |
| **TransicionEstado** | Embedded en `historial_estados.transicion` | JSONB column |

### 15.3. Schema Inicial

```sql
-- Schema inicial para UC03
CREATE TABLE uma.equinos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    did_provisional VARCHAR(255) NOT NULL,
    did_definitivo VARCHAR(255) UNIQUE,
    nombre VARCHAR(100) NOT NULL,
    raza VARCHAR(100),
    sexo VARCHAR(10) NOT NULL,
    fecha_nacimiento DATE,
    capa VARCHAR(50),
    estado_vital VARCHAR(50) NOT NULL DEFAULT 'NN',
    tenant_id UUID NOT NULL,
    version INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE,
    
    CONSTRAINT chk_equinos_sexo CHECK (sexo IN ('Macho', 'Hembra', 'Capon')),
    CONSTRAINT chk_equinos_estado_vital CHECK (estado_vital IN ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido')),
    CONSTRAINT chk_equinos_version CHECK (version >= 0),
    CONSTRAINT chk_equinos_did_provisional CHECK (did_provisional ~ '^did:hayate:nn:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'),
    CONSTRAINT chk_equinos_did_definitivo CHECK (did_definitivo IS NULL OR did_definitivo ~ '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$')
);

CREATE TABLE uma.identificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    tipo VARCHAR(50) NOT NULL,
    valor VARCHAR(255) NOT NULL,
    verificado BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_vinculacion TIMESTAMP WITH TIME ZONE NOT NULL,
    organismo_certificador VARCHAR(255),
    fecha_verificacion TIMESTAMP WITH TIME ZONE,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    
    CONSTRAINT fk_identificadores_equino FOREIGN KEY (equino_id) REFERENCES uma.equinos(id) ON DELETE CASCADE,
    CONSTRAINT uk_identificadores_equino_tipo_valor UNIQUE (equino_id, tipo, valor),
    CONSTRAINT chk_identificadores_tipo CHECK (tipo IN ('DID', 'Microchip', 'UELN', 'RegistroSENASA', 'RegistroFEI', 'RegistroStudBook', 'NombreRegistrado', 'Tattoo', 'Otro'))
);

CREATE TABLE uma.propietarios (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    tipo VARCHAR(50) NOT NULL,
    fecha_adquisicion TIMESTAMP WITH TIME ZONE NOT NULL,
    fecha_transferencia TIMESTAMP WITH TIME ZONE,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    documento_transferencia_id UUID,
    
    CONSTRAINT fk_propietarios_equino FOREIGN KEY (equino_id) REFERENCES uma.equinos(id) ON DELETE CASCADE,
    CONSTRAINT chk_propietarios_tipo CHECK (tipo IN ('Particular', 'Santuario', 'Haras', 'Federacion', 'Estado', 'Otro')),
    CONSTRAINT chk_propietarios_activo_unico UNIQUE (equino_id) WHERE activo = true
);

CREATE TABLE uma.genealogias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID UNIQUE NOT NULL,
    padre_did VARCHAR(255),
    madre_did VARCHAR(255),
    abuelo_paterno_did VARCHAR(255),
    abuela_paterna_did VARCHAR(255),
    abuelo_materno_did VARCHAR(255),
    abuela_materna_did VARCHAR(255),
    certificado_dna_id UUID,
    stud_book VARCHAR(255),
    numero_registro VARCHAR(100),
    coeficiente_consanguinidad DECIMAL(5,4),
    
    CONSTRAINT fk_genealogias_equino FOREIGN KEY (equino_id) REFERENCES uma.equinos(id) ON DELETE CASCADE,
    CONSTRAINT chk_genealogias_coeficiente CHECK (coeficiente_consanguinidad >= 0 AND coeficiente_consanguinidad <= 1)
);

CREATE TABLE uma.documentos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    tipo VARCHAR(100) NOT NULL,
    url TEXT NOT NULL,
    hash_sha512 VARCHAR(128) NOT NULL,
    firma_pqc JSONB NOT NULL,
    fecha_emision TIMESTAMP WITH TIME ZONE NOT NULL,
    organismo_emisor VARCHAR(255),
    ltv_archive_ref VARCHAR(255),
    tamano_bytes BIGINT,
    mime_type VARCHAR(100),
    
    CONSTRAINT fk_documentos_equino FOREIGN KEY (equino_id) REFERENCES uma.equinos(id) ON DELETE CASCADE,
    CONSTRAINT chk_documentos_tipo CHECK (tipo IN ('CertificadoNacimiento', 'CertificadoDefuncion', 'ContratoAdopcion', 'ContratoTransferencia', 'CertificadoSanitario', 'CertificadoVacunacion', 'CertificadoDNA', 'CertificadoCompetencia', 'PasaporteVida', 'Foto', 'Video', 'Otro')),
    CONSTRAINT chk_documentos_hash CHECK (hash_sha512 ~ '^[a-f0-9]{128}$')
);

CREATE TABLE uma.historial_estados (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    estado_anterior VARCHAR(50) NOT NULL,
    estado_nuevo VARCHAR(50) NOT NULL,
    did_provisional_anterior VARCHAR(255),
    did_definitivo_nuevo VARCHAR(255),
    razon VARCHAR(500) NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    fecha_transicion TIMESTAMP WITH TIME ZONE NOT NULL,
    
    CONSTRAINT fk_historial_estados_equino FOREIGN KEY (equino_id) REFERENCES uma.equinos(id) ON DELETE CASCADE,
    CONSTRAINT chk_historial_estados_estado_anterior CHECK (estado_anterior IN ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido')),
    CONSTRAINT chk_historial_estados_estado_nuevo CHECK (estado_nuevo IN ('NN', 'Activo', 'En_Rescate', 'En_Rehabilitacion', 'Adoptado', 'Retirado', 'Fallecido'))
);

CREATE TABLE uma.alertas_regularizacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    tipo VARCHAR(50) NOT NULL,
    fecha_programada TIMESTAMP WITH TIME ZONE NOT NULL,
    destinatarios JSONB NOT NULL,
    enviada BOOLEAN NOT NULL DEFAULT FALSE,
    cancelada BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_cancelacion TIMESTAMP WITH TIME ZONE,
    
    CONSTRAINT fk_alertas_regularizacion_equino FOREIGN KEY (equino_id) REFERENCES uma.equinos(id) ON DELETE CASCADE,
    CONSTRAINT chk_alertas_regularizacion_tipo CHECK (tipo IN ('A_30_DIAS', 'A_7_DIAS', 'EN_DEADLINE', 'POST_DEADLINE_7_DIAS', 'ESCALAMIENTO_SENASA'))
);

-- Índices
CREATE INDEX idx_equinos_did_provisional ON uma.equinos(did_provisional);
CREATE INDEX idx_equinos_did_definitivo ON uma.equinos(did_definitivo);
CREATE INDEX idx_equinos_tenant_id ON uma.equinos(tenant_id);
CREATE INDEX idx_equinos_estado_vital ON uma.equinos(estado_vital);
CREATE INDEX idx_equinos_created_at ON uma.equinos(created_at DESC);
CREATE INDEX idx_equinos_updated_at ON uma.equinos(updated_at DESC);

CREATE INDEX idx_identificadores_equino_id ON uma.identificadores(equino_id);
CREATE INDEX idx_identificadores_tipo ON uma.identificadores(tipo);
CREATE INDEX idx_identificadores_valor ON uma.identificadores(valor);
CREATE INDEX idx_identificadores_verificado ON uma.identificadores(verificado);

CREATE INDEX idx_propietarios_equino_id ON uma.propietarios(equino_id);
CREATE INDEX idx_propietarios_actor_did ON una.propietarios(actor_did);
CREATE INDEX idx_propietarios_activo ON uma.propietarios(activo);

CREATE INDEX idx_genealogias_equino_id ON uma.genealogias(equino_id);
CREATE INDEX idx_genealogias_padre_did ON uma.genealogias(padre_did);
CREATE INDEX idx_genealogias_madre_did ON uma.genealogias(madre_did);

CREATE INDEX idx_documentos_equino_id ON uma.documentos(equino_id);
CREATE INDEX idx_documentos_tipo ON uma.documentos(tipo);
CREATE INDEX idx_documentos_hash_sha512 ON uma.documentos(hash_sha512);

CREATE INDEX idx_historial_estados_equino_id ON uma.historial_estados(equino_id);
CREATE INDEX idx_historial_estados_fecha_transicion ON uma.historial_estados(fecha_transicion DESC);

CREATE INDEX idx_alertas_regularizacion_equino_id ON uma.alertas_regularizacion(equino_id);
CREATE INDEX idx_alertas_regularizacion_fecha_programada ON uma.alertas_regularizacion(fecha_programada);
CREATE INDEX idx_alertas_regularizacion_cancelada ON uma.alertas_regularizacion(cancelada);

-- Row Level Security (RLS)
ALTER TABLE uma.equinos ENABLE ROW LEVEL SECURITY;
CREATE POLICY equinos_tenant_isolation ON uma.equinos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY identificadores_tenant_isolation ON uma.identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.propietarios ENABLE ROW LEVEL SECURITY;
CREATE POLICY propietarios_tenant_isolation ON uma.propietarios
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.genealogias ENABLE ROW LEVEL SECURITY;
CREATE POLICY genealogias_tenant_isolation ON uma.genealogias
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.documentos ENABLE ROW LEVEL SECURITY;
CREATE POLICY documentos_tenant_isolation ON uma.documentos
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.historial_estados ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_estados_tenant_isolation ON uma.historial_estados
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.alertas_regularizacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_regularizacion_tenant_isolation ON uma.alertas_regularizacion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger for updated_at
CREATE OR REPLACE FUNCTION uma.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER equinos_updated_at
    BEFORE UPDATE ON uma.equinos
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **Equino.didDefinitivo** | 🟢 Público | Visible en perfiles públicos |
| **Equino.didProvisional** | 🟡 Confidencial | Solo en historial |
| **Equino.nombre** | 🟢 Público | Visible en perfiles públicos |
| **Identificador.valor (Microchip)** | 🟠 Restringido | Sanitizado en perfiles públicos |
| **Identificador.valor (UELN)** | 🟢 Público | Visible en perfiles públicos |
| **Propietario.actorDID** | 🟠 Restringido | No visible en perfiles públicos |
| **DocumentoEquino.url** | 🟠 Restringido | No visible en perfiles públicos |
| **DocumentoEquino.firmaPQC** | 🔴 Crítico | Almacenado en WORM con LTV |
| **HistorialEstados.didProvisionalAnterior** | 🟡 Confidencial | Solo en historial |
| **AlertaRegularizacion.destinatarios** | 🟡 Confidencial | No visible públicamente |
| **Visibilidad** | 🟡 Confidencial | Controla acceso a datos |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Cifrado at rest** | AES-256-GCM | Todos los campos PII |
| **Cifrado in transit** | TLS 1.3 + mTLS | Todas las comunicaciones |
| **Firma PQC** | Ed25519 + ML-DSA-65 | DocumentoEquino.firmaPQC |
| **Hash de integridad** | SHA-512 | DocumentoEquino.hashSHA512 |
| **Access control** | RBAC + ABAC + ReBAC | Equino (via tenant_id) |
| **Audit trail** | KIZUSHI WORM | Todos los cambios |
| **Privacy by design** | Visibilidad VO | Equino.visibilidad |
| **Migración atómica** | Transacción ACID | Equino + Identificador + HistorialEstados |
| **Legal Hold enforcement** | HOUSHI validation | Equino.legalHoldActivo |
| **Deadline validation** | Date comparison | Equino.fechaRegistro + 90 días |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Data minimization** | Solo campos necesarios | Equino (campos opcionales) |
| **Purpose limitation** | Consentimiento granular | Propietario (via HITO) |
| **Storage limitation** | Políticas de retención | DocumentoEquino (retención por tipo) |
| **Right to be forgotten** | Crypto-shredding | Equino (via KMS key destruction) |
| **Publication Firewall** | Visibilidad VO | Equino.visibilidad |
| **ZKP for verification** | zk-STARKs | Visibilidad.zkpProof |
| **Historial preservado** | DID provisional en historial | HistorialEstados.didProvisionalAnterior |

---

## 17. Consideraciones Regulatorias

### 17.1. Cumplimiento de Ley 14.346 (Bienestar Animal)

| Requisito Legal | Implementación en Modelo | Verificación |
|-----------------|--------------------------|--------------|
| **Art. 3: Identificación obligatoria** | `INV-UC03-002` (al menos un identificador) | Unit test |
| **Art. 5: Denuncias de maltrato** | `INV-UC03-013` (Legal Hold resuelto) | Integration test |
| **Regularización en 90 días** | `INV-UC03-016` (deadline vigente) | Unit test |
| **Notificación a SENASA** | `INV-UC03-017` (validación regulatoria) | Integration test |
| **Trazabilidad completa** | `INV-UC03-020` (audit trail) | Audit test |

### 17.2. Cumplimiento de SENASA Res. 211/2019

| Requisito SENASA | Implementación en Modelo | Verificación |
|------------------|--------------------------|--------------|
| **Microchip ISO 11784/11785** | `Microchip.validar()` (15 dígitos + checksum) | Unit test |
| **Registro oficial** | `Identificador.verificado` (SENASA validation) | Integration test |
| **Notificación de regularización** | `ReglasNegocioUC03.notificarStakeholders()` | Integration test |
| **Trazabilidad de identificadores** | `HistorialEstados` entity | Audit test |

### 17.3. Cumplimiento de GDPR Art. 25 (Privacy by Design)

| Requisito GDPR | Implementación en Modelo | Verificación |
|----------------|--------------------------|--------------|
| **Data minimization** | Solo campos necesarios en Equino | Privacy audit |
| **Purpose limitation** | Consentimiento granular en Propietario | Consent audit |
| **Right to be forgotten** | Crypto-shredding en Equino | DPO audit |
| **Privacy by default** | Visibilidad VO con default Privado | Privacy audit |
| **Audit trail** | KIZUSHI WORM + HistorialEstados | Compliance audit |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **Equino (Aggregate Root)** | `01_EPIC_Domain_Model.md` Sección 4.1 (extendido) |
| **Identificador (Entity)** | `01_EPIC_Domain_Model.md` Sección 5.1 |
| **Propietario (Entity)** | `01_EPIC_Domain_Model.md` Sección 5.2 |
| **Genealogia (Entity)** | `01_EPIC_Domain_Model.md` Sección 5.3 |
| **DocumentoEquino (Entity)** | `01_EPIC_Domain_Model.md` Sección 5.4 |
| **HistorialEstados (Entity)** | `02_Equine_Lifecycle_State_Model.md` Sección 6 |
| **AlertaRegularizacion (Entity)** | `01_Requirements_Specification.md` (UMA-02) Sección 8 |
| **DID (VO)** | `04_Identifier_Standards.md` Sección 3 |
| **DIDProvisional (VO)** | `04_Identifier_Standards.md` Sección 3 (extendido) |
| **DIDDefinitivo (VO)** | `04_Identifier_Standards.md` Sección 3 (nuevo) |
| **Microchip (VO)** | `04_Identifier_Standards.md` Sección 4 |
| **UELN (VO)** | `04_Identifier_Standards.md` Sección 5 |
| **EstadoVital (VO)** | `02_Equine_Lifecycle_State_Model.md` Sección 4 |
| **TransicionEstado (VO)** | `02_Equine_Lifecycle_State_Model.md` Sección 5 (nuevo) |
| **Visibilidad (VO)** | `10_Privacy_Retention_LegalHold.md` Sección 8 |
| **FirmaHibrida (VO)** | `09_Cryptographic_Standards.md` Sección 3 |
| **AtributoVersionado (VO)** | `01_EPIC_Domain_Model.md` Sección 6 |
| **CoordenadasGPS (VO)** | `01_EPIC_Domain_Model.md` Sección 6 |
| **IdentificadorVinculado (VO)** | `01_Requirements_Specification.md` (UMA-03) Sección 8 (nuevo) |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **Equino** | `05_State_Machine_Diagram.md` (transición NN → Activo), `08_Final_Class_Design.md` |
| **Identificador** | `10_UC_Specific_Data_Model.md` (tabla `uma.identificadores`) |
| **Propietario** | `08_SHUGO_Authorization_Matrix.md` (permisos) |
| **Genealogia** | `UMA-11_Gestionar_Genealogia_DNA` |
| **DocumentoEquino** | `UMA-12_Gestionar_Multimedia_Documentos` |
| **HistorialEstados** | `05_State_Machine_Diagram.md` (historial de transiciones) |
| **AlertaRegularizacion** | `UMA-02_Registrar_Equino_NN` (cancelación) |
| **DID** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **DIDProvisional** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **DIDDefinitivo** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **Microchip** | `06_API_Contract_OpenAPI.md` (validación) |
| **UELN** | `06_API_Contract_OpenAPI.md` (validación) |
| **EstadoVital** | `05_State_Machine_Diagram.md` (transiciones) |
| **TransicionEstado** | `05_State_Machine_Diagram.md` (validación) |
| **Visibilidad** | `12_UX_Flows_and_Wireframes.md` (Publication Firewall) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (implementación) |
| **AtributoVersionado** | `08_Final_Class_Design.md` (versionado) |
| **CoordenadasGPS** | `10_UC_Specific_Data_Model.md` (tabla) |
| **IdentificadorVinculado** | `08_Final_Class_Design.md` (vinculación) |

### 18.3. Matriz de Trazabilidad

| Elemento | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|----------|-----|------|--------|------|---------|-------|
| **Equino** | RF-001 a RF-090 | RNF-001 a RNF-070 | BR-UMA-001 a BR-018 | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | UMA-03-T-* |
| **Identificador** | RF-010, RF-011, RF-024 | RNF-027 a RNF-037 | BR-UMA-002, BR-003, BR-004, BR-006, BR-007 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-I-* |
| **Propietario** | RF-043 | RNF-029 a RNF-030 | BR-UMA-026 a BR-030 | HITO API | — | UMA-03-T-I-* |
| **Genealogia** | RF-074 | RNF-027 a RNF-037 | BR-UMA-021 a BR-025 | PUT /v1/equinos/nn/{id}/genealogia | — | UMA-03-T-I-* |
| **DocumentoEquino** | RF-075 | RNF-027 a RNF-037 | BR-UMA-031 a BR-035 | POST /v1/equinos/nn/{id}/documentos | — | UMA-03-T-I-* |
| **HistorialEstados** | RF-004, RF-005 | RNF-067 | BR-UMA-009, BR-018 | — | DIDMigrado | UMA-03-T-U-* |
| **AlertaRegularizacion** | RF-048 | RNF-020 | BR-UMA-012, BR-013 | NOTIFY API | AlertasCanceladas | UMA-03-T-I-* |
| **DID** | RF-017, RF-018 | RNF-021 | — | DID Resolver | — | UMA-03-T-U-* |
| **DIDProvisional** | RF-018 | RNF-021 | BR-UMA-009 | DID Resolver | DIDMigrado | UMA-03-T-U-* |
| **DIDDefinitivo** | RF-017, RF-018 | RNF-021 | — | DID Resolver | EquinoRegularizado | UMA-03-T-U-* |
| **Microchip** | RF-005, RF-010, RF-078 | RNF-031 | BR-UMA-003, BR-006 | SENASA API | — | UMA-03-T-U-* |
| **UELN** | RF-006, RF-011, RF-079 | RNF-031 | BR-UMA-004, BR-007 | Stud Book API | — | UMA-03-T-U-* |
| **EstadoVital** | RF-002, RF-023 | RNF-031 | BR-UMA-011 | — | EquinoRegularizado | UMA-03-T-U-* |
| **TransicionEstado** | RF-005, RF-023 | RNF-031 | BR-UMA-011 | — | EquinoRegularizado | UMA-03-T-U-* |
| **Visibilidad** | RF-056 | RNF-034 | BR-UMA-036 | OMOTE API | — | UMA-03-T-S-* |
| **FirmaHibrida** | RF-041 a RF-047 | RNF-067 | BR-UMA-031, BR-032 | KIZUSHI API | — | UMA-03-T-I-* |
| **AtributoVersionado** | RF-025 | RNF-032 | — | — | — | UMA-03-T-U-* |
| **CoordenadasGPS** | RF-017 | RNF-041 | BR-UMA-036 | — | — | UMA-03-T-S-* |
| **IdentificadorVinculado** | RF-024 | RNF-032 | BR-UMA-010 | — | — | UMA-03-T-I-* |

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC03-001: Equino como Aggregate Root con Migración de Estado

- **Estado**: ✅ Accepted
- **Contexto:** La regularización requiere actualizar múltiples aspectos del equino (DID, estado, identificadores, alertas, Legal Hold) de forma atómica.
- **Decisión:** Mantener Equino como Aggregate Root, extendiendo el modelo de UMA-01/02 con métodos de migración y transición.
- **Consecuencias:**
  - ✅ Consistencia transaccional garantizada
  - ✅ Clear ownership de invariantes
  - ✅ Facilita event sourcing
  - ⚠️ Aggregate más complejo
  - ⚠️ Requiere validación de múltiples invariantes
  - ⚠️ Posible contención en alta concurrencia

### 19.2. ADR-DM-UC03-002: DIDProvisional y DIDDefinitivo como VOs Separados

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID requiere preservar el DID provisional en el historial mientras se genera el DID definitivo.
- **Decisión:** Modelar DIDProvisional y DIDDefinitivo como VOs separados con método de conversión.
- **Consecuencias:**
  - ✅ Claridad de intención (provisional vs definitivo)
  - ✅ Preservación de historial
  - ✅ Type safety en migración
  - ⚠️ Duplicación de código (ambos extienden DID)
  - ⚠️ Requiere método de conversión
  - ⚠️ Posible confusión si no se documenta bien

### 19.3. ADR-DM-UC03-003: HistorialEstados como Entity Separada

- **Estado**: ✅ Accepted
- **Contexto:** El historial de transiciones de estado debe ser inmutable y auditable, con preservación del DID provisional.
- **Decisión:** Modelar HistorialEstados como entity separada con relación 1..* a Equino.
- **Consecuencias:**
  - ✅ Inmutabilidad garantizada
  - ✅ Audit trail completo
  - ✅ Preservación de DID provisional
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Requiere validación de transiciones

### 19.4. ADR-DM-UC03-004: AlertaRegularizacion como Entity con Cancelación

- **Estado**: ✅ Accepted
- **Contexto:** Las alertas de regularización deben cancelarse automáticamente cuando el equino se regulariza.
- **Decisión:** Modelar AlertaRegularizacion como entity con método `cancelar()` y flag `cancelada`.
- **Consecuencias:**
  - ✅ Cancelación explícita y auditable
  - ✅ Trazabilidad de alertas canceladas
  - ✅ Fácil querying de alertas pendientes
  - ⚠️ Storage adicional para alertas canceladas
  - ⚠️ Requiere integración con Alert Scheduler
  - ⚠️ Necesita cleanup periódico de alertas canceladas

### 19.5. ADR-DM-UC03-005: TransicionEstado como VO para Validación de Transiciones

- **Estado**: ✅ Accepted
- **Contexto:** Las transiciones de estado vital deben validarse contra la máquina de estados del EPIC.
- **Decisión:** Modelar TransicionEstado como VO con validación de transiciones permitidas.
- **Consecuencias:**
  - ✅ Validación encapsulada
  - ✅ Type safety en transiciones
  - ✅ Fácil extensión de nuevas transiciones
  - ⚠️ Requiere definición clara de transiciones permitidas
  - ⚠️ Posible complejidad si hay muchas transiciones
  - ⚠️ Necesita mantenimiento de máquina de estados

### 19.6. ADR-DM-UC03-006: IdentificadorVinculado como VO para Regularización

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores vinculados durante la regularización necesitan validación regulatoria (SENASA/Stud Book).
- **Decisión:** Modelar IdentificadorVinculado como VO con validación de formato y verificación regulatoria.
- **Consecuencias:**
  - ✅ Validación regulatoria encapsulada
  - ✅ Type safety en vinculación
  - ✅ Fácil extensión a nuevos tipos de identificadores
  - ⚠️ Requiere integración con SENASA/Stud Book APIs
  - ⚠️ Posible latencia en validación regulatoria
  - ⚠️ Necesita fallback si APIs externas fallan

### 19.7. ADR-DM-UC03-007: Migración Atómica de DID + Estado + Identificadores

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID, actualización de estado vital y vinculación de identificadores deben ser atómicas para mantener consistencia.
- **Decisión:** Implementar migración como transacción ACID que actualiza Equino, Identificador, HistorialEstados y AlertaRegularizacion juntos.
- **Consecuencias:**
  - ✅ Consistencia fuerte garantizada
  - ✅ Rollback automático si falla
  - ✅ Sin estados intermedios inválidos
  - ⚠️ Transacción más compleja
  - ⚠️ Posible contención en alta concurrencia
  - ⚠️ Requiere isolation level adecuado

### 19.8. ADR-DM-UC03-008: Preservación de DID Provisional en Historial

- **Estado**: ✅ Accepted
- **Contexto:** El DID provisional debe preservarse en el historial de transiciones para trazabilidad completa, incluso después de la migración a DID definitivo.
- **Decisión:** Almacenar el DID provisional en el campo `did_provisional_anterior` de HistorialEstados, y mantener referencia en el DID Document definitivo.
- **Consecuencias:**
  - ✅ Trazabilidad completa de identidad
  - ✅ Compatibilidad con sistemas que consultan DID provisional
  - ✅ Audit trail inmutable
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Requiere documentación clara de migración

### 19.9. ADR-DM-UC03-009: Validación Regulatoria con Fallback Graceful

- **Estado**: ✅ Accepted
- **Contexto:** Las validaciones con SENASA y Stud Book son obligatorias regulatoriamente, pero las APIs externas pueden fallar.
- **Decisión:** Implementar validación regulatoria con fallback graceful: si la API falla, continuar con validación local + flag para verificación posterior.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Regularización no bloqueada
  - ⚠️ Posible regularización sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

### 19.10. ADR-DM-UC03-010: Legal Hold con Resolución Automática si Denuncia Archivada

- **Estado**: ✅ Accepted
- **Contexto:** El Legal Hold debe resolverse automáticamente si la denuncia fue archivada por autoridad competente, pero requiere validación con HOUSHI.
- **Decisión:** Implementar resolución automática de Legal Hold con validación de HOUSHI API, con fallback manual si HOUSHI falla.
- **Consecuencias:**
  - ✅ Resolución automática cuando es posible
  - ✅ Validación con autoridad competente
  - ✅ Fallback manual si HOUSHI falla
  - ⚠️ Dependencia de HOUSHI API
  - ⚠️ Posible bloqueo si HOUSHI está caído
  - ⚠️ Requiere coordinación con Legal Counsel

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC03-001** | Migración de DID deja equino en estado inconsistente | 2 | 5 | 10 | Transacción ACID + rollback automático | Architect |
| **RISK-DM-UC03-002** | Transición de estado inválida (no NN → Activo) | 2 | 4 | 8 | State machine validation + testing | QA Lead |
| **RISK-DM-UC03-003** | Alertas no se cancelan después de regularización | 3 | 3 | 9 | Testing exhaustivo + monitoring | SRE Lead |
| **RISK-DM-UC03-004** | Legal Hold no se resuelve correctamente | 2 | 5 | 10 | Validación con HOUSHI + fallback manual | Legal Counsel |
| **RISK-DM-UC03-005** | Identificadores duplicados no se detectan | 2 | 5 | 10 | Uniqueness check + database constraints | DBA Lead |
| **RISK-DM-UC03-006** | Deadline vencido no se detecta correctamente | 2 | 4 | 8 | Validación de fecha + testing | QA Lead |
| **RISK-DM-UC03-007** | SENASA/Stud Book APIs fallan durante validación | 3 | 4 | 12 | Circuit breaker + fallback local + flag | Integration Lead |
| **RISK-DM-UC03-008** | Historial de estados no preserva DID provisional | 2 | 4 | 8 | Invariante + testing + audit | Architect |
| **RISK-DM-UC03-009** | Migración atómica falla parcialmente | 2 | 5 | 10 | Transacción ACID + rollback | DBA Lead |
| **RISK-DM-UC03-010** | Race condition en regularización concurrente | 2 | 4 | 8 | Database constraints + optimistic locking | Architect |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-03) | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-03) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-03) | Flujos que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-02) | Predecesor: equino NN debe existir |
| `01_EPIC_Domain_Model.md` | Modelo completo del EPIC (superconjunto) |
| `02_Equine_Lifecycle_State_Model.md` | Transición NN → Activo |
| `03_Business_Rules_Catalog.md` | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` | Estándares de identificadores |
| `05_Data_Dictionary.md` | Diccionario de datos |
| `05_State_Machine_Diagram.md` | Estados del equino |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Evolución del modelo |
| `10_UC_Specific_Data_Model.md` | Mapeo a base de datos |
| `11_UC_Specific_Security_Threats.md` | Amenazas de seguridad |
| `12_UC_Specific_Performance_Benchmarks.md` | Benchmarks de performance |
| `13_Test_Strategy_and_Acceptance.md` | Tests de modelo |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 21.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en FirmaHibrida |
| `10_AI_Ethics_Standards.md` | ML en detección de duplicados |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 21.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **DDD** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas de clases |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | Credenciales verificables |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **RFC 4122** | IETF | https://tools.ietf.org/html/rfc4122 | UUID |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos |

### 21.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart, draw.io | Diagramas UML |
| **DDD** | ArchUnit, jqassistant | Validación de arquitectura |
| **Persistence** | PostgreSQL, Prisma, TypeORM | ORM y base de datos |
| **Validation** | Zod, Joi, class-validator | Validación de VOs |
| **Testing** | Jest, Pytest | Unit tests de invariantes |
| **Documentation** | Markdown, Git | Versionado de modelo |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (Equino con migración), 7 entidades (Identificador, Propietario, Genealogia, DocumentoEquino, HistorialEstados, AlertaRegularizacion), 12 value objects (DID, DIDProvisional, DIDDefinitivo, Microchip, UELN, EstadoVital, TransicionEstado, Visibilidad, FirmaHibrida, AtributoVersionado, CoordenadasGPS, IdentificadorVinculado), 7 enumeraciones, 15 relaciones, 20 invariantes, 18 reglas de negocio, 7 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, regulatorias, trazabilidad completa, 10 ADRs y 10 riesgos |

---

## 23. Anexos

- **Anexo A:** Diagrama de Clases en PlantUML (source code)
- **Anexo B:** Diagrama de Relaciones en PlantUML (source code)
- **Anexo C:** Schema PostgreSQL completo (SQL)
- **Anexo D:** Ejemplos de Instanciación en TypeScript (code)
- **Anexo E:** Invariantes de Dominio (lista completa)
- **Anexo F:** Reglas de Negocio Aplicadas (mapeo completo)
- **Anexo G:** DDD Reference (Eric Evans)
- **Anexo H:** UML 2.5 Specification
- **Anexo I:** W3C DID Core Specification
- **Anexo J:** W3C Verifiable Credentials Data Model
- **Anexo K:** ISO 11784/11785 Standard
- **Anexo L:** UELN Standard (WAHO)
- **Anexo M:** NIST PQC Standards (FIPS 203, 204, 205)
- **Anexo N:** RFC 3126 (LTV)
- **Anexo O:** RFC 3161 (Timestamp)
- **Anexo P:** RFC 4122 (UUID)
- **Anexo Q:** GDPR Art. 25 (Privacy by Design)
- **Anexo R:** Ley 14.346 (Bienestar Animal Argentina)
- **Anexo S:** SENASA Resolución 211/2019
- **Anexo T:** State Machine Specification (EPIC 01)

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base de la regularización de identidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-03. Acceso obligatorio para Domain Architects, Tech Leads y desarrolladores.</i>
</div>