# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads y auditores de diseño  
> **Estándar de Referencia:** DDD (Eric Evans), UML 2.5, ISO/IEC/IEEE 29148, W3C DID Core  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama de Clases Inicial (UML)](#5-diagrama-de-clases-inicial-uml)
- [6. Aggregate Root: Equino](#6-aggregate-root-equino)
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
- [17. Trazabilidad](#17-trazabilidad)
- [18. ADRs del Modelo](#18-adrs-del-modelo)
- [19. Riesgos Específicos del Modelo](#19-riesgos-específicos-del-modelo)
- [20. Referencias Cruzadas](#20-referencias-cruzadas)
- [21. Historial de Cambios](#21-historial-de-cambios)
- [22. Anexos](#22-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-01: Registrar Equino Identificado**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-01
2. **Identificar entidades y value objects** específicos del registro de equinos
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico

### 1.3. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino
- ✅ **4 Entidades**: Identificador, Propietario, Genealogía, DocumentoEquino
- ✅ **8 Value Objects**: DID, Microchip, UELN, EstadoVital, Visibilidad, FirmaHibrida, AtributoVersionado, CoordenadasGPS
- ✅ **4 Enumeraciones**: TipoIdentificador, TipoPropietario, TipoDocumento, NivelVisibilidad
- ✅ **10 Relaciones** con cardinalidades
- ✅ **15 Invariantes de dominio** específicas del UC
- ✅ **12 Reglas de negocio** aplicadas
- ✅ **5 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + Event Sourcing)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, ZKP, encryption)
- ✅ **Trazabilidad completa** hacia requisitos y otros documentos
- ✅ **3 ADRs** específicos del modelo
- ✅ **5 Riesgos** específicos del modelo

### 1.4. No Alcance

- ❌ Modelo completo del EPIC (→ `01_EPIC_Domain_Model.md`)
- ❌ Máquina de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Modelo de datos específico (→ `10_UC_Specific_Data_Model.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` | **Contexto**: actores y casos de uso relacionados |
| `03_Activity_Diagram.md` | **Flujos**: actividades que manipulan el modelo |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `05_State_Machine_Diagram.md` | **Evoluciona**: estados del equino |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_UC_Specific_Data_Model.md` | **Evoluciona**: modelo de datos específico |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC01 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla todas las transacciones) |
| **Entity** | Identificador, Propietario, Genealogía, DocumentoEquino |
| **Value Object** | DID, Microchip, UELN, EstadoVital, etc. |
| **Domain Event** | EquinoRegistrado, IdentificadorVinculado, etc. |
| **Repository** | EquinoRepository (interface) |
| **Factory** | EquinoFactory (creación de aggregates) |
| **Service** | EquinoService (lógica de dominio) |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **W3C DID Core** | Estructura de DID y DID Document |
| **W3C Verifiable Credentials** | Estructura de Pasaporte de Vida |
| **ISO 11784/11785** | Formato de microchip |
| **UELN (WAHO)** | Formato de número de vida universal |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 10 Principios

| # | Principio | Descripción | Implementación en UC01 |
|---|-----------|-------------|----------------------|
| **DM-UC01-1** | **Aggregate-Centric** | Equino es el aggregate root | Todas las transacciones pasan por Equino |
| **DM-UC01-2** | **Immutability by Default** | Value objects son inmutables | DID, Microchip, UELN son inmutables |
| **DM-UC01-3** | **Value Object Richness** | Conceptos del dominio son VOs, no primitivos | Microchip es VO, no string |
| **DM-UC01-4** | **Explicit Invariants** | Invariantes de dominio explícitas | 15 invariantes documentadas |
| **DM-UC01-5** | **Domain Events** | Cambios emiten eventos | EquinoRegistrado emitido al crear |
| **DM-UC01-6** | **Privacy by Design** | Privacidad integrada en el modelo | Visibilidad VO, PII encryption |
| **DM-UC01-7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en documentos |
| **DM-UC01-8** | **Versioning** | Cambios versionados | AtributoVersionado VO |
| **DM-UC01-9** | **Interoperability** | Compatible con estándares externos | W3C DID, ISO 11784, UELN |
| **DM-UC01-10** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |

### 3.2. Comparación: Modelo Tradicional vs. HAYATE/UC01

| Aspecto | Modelo Tradicional | Modelo HAYATE/UC01 |
|---------|-------------------|-------------------|
| **Identificación** | ID auto-incremental | DID soberano + UUID v4 |
| **Inmutabilidad** | Mutable por defecto | Inmutable (VOs) + versionado |
| **Privacidad** | No considerada | Visibilidad VO + encryption |
| **Criptografía** | No integrada | FirmaHibrida VO (PQC + LTV) |
| **Eventos** | No modelados | Domain Events explícitos |
| **Validación** | En aplicación | En VOs (self-validating) |
| **Relaciones** | Foreign keys | Aggregate references |
| **Estados** | Campos booleanos | EstadoVital VO con máquina de estados |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC01 en el Modelo del EPIC

```plantuml
@startuml UC01_Model_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto del Modelo UC01 en el EPIC 01 (疾風)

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

package "🎯 UC01: Subconjunto Usado" {
    rectangle "Equino" as EquinoUC
    rectangle "Identificador" as IdentificadorUC
    rectangle "Propietario" as PropietarioUC
    rectangle "Genealogía (opcional)" as GenealogiaUC
    rectangle "DocumentoEquino (opcional)" as DocumentoUC
}

Equino --> EquinoUC : "Include"
Identificador --> IdentificadorUC : "Include"
Propietario --> PropietarioUC : "Include"
Genealogia --> GenealogiaUC : "Optional"
Documento --> DocumentoUC : "Optional"

note right of EquinoUC
  **UC01 usa:**
  - Equino (crear)
  - Identificador (crear 1..*)
  - Propietario (crear 1)
  - Genealogía (crear 0..1)
  - Documento (crear 0..*)
end note

@enduml
```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC01) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 4 (Identificador, Propietario, Genealogía, Documento) | 6 (+ AtributoVersionado, HistorialEstados) |
| **Value Objects** | 8 | 12 (+ CertificadoVital, CoordenadasGPS, etc.) |
| **Enumeraciones** | 4 | 7 (+ TipoEstado, TipoCertificado, etc.) |
| **Relaciones** | 10 | 20+ |
| **Invariantes** | 15 | 30+ |
| **Domain Events** | 1 (EquinoRegistrado) | 20+ |

---

## 5. Diagrama de Clases Inicial (UML)

### 5.1. Diagrama Completo

```plantuml
@startuml UC01_Initial_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam classAttributeIconSize 0
skinparam class {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo de Dominio Inicial — UC UMA-01: Registrar Equino Identificado (疾風)

package "🐎 Aggregate: Equino" {
    class Equino <<Aggregate Root>> {
        - id: UUID
        - did: DID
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
        + crear(command: CrearEquinoCommand): Equino
        + agregarIdentificador(id: Identificador): void
        + asignarPropietario(prop: Propietario): void
        + agregarGenealogia(gen: Genealogia): void
        + agregarDocumento(doc: DocumentoEquino): void
        + cambiarEstadoVital(nuevo: EstadoVital, razon: string): void
    }
}

package "🔗 Entity: Identificador" {
    class Identificador <<Entity>> {
        - id: UUID
        - tipo: TipoIdentificador
        - valor: string
        - verificado: boolean
        - fechaVinculacion: DateTime
        - organismoCertificador: string?
        - fechaVerificacion: DateTime?
        - activo: boolean
        + verificar(organismo: string): void
        + desvincular(): void
    }
}

package "👤 Entity: Propietario" {
    class Propietario <<Entity>> {
        - id: UUID
        - actorDID: DID
        - tipo: TipoPropietario
        - fechaAdquisicion: DateTime
        - fechaTransferencia: DateTime?
        - activo: boolean
        - documentoTransferenciaId: UUID?
        + transferir(nuevo: Propietario, doc: DocumentoEquino): void
    }
}

package "🧬 Entity: Genealogía" {
    class Genealogia <<Entity>> {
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
        - coeficienteConsanguinidad: decimal?
        + validarConsanguinidad(): boolean
    }
}

package "📄 Entity: DocumentoEquino" {
    class DocumentoEquino <<Entity>> {
        - id: UUID
        - tipo: TipoDocumento
        - url: URI
        - hashSHA512: string
        - firmaPQC: FirmaHibrida
        - fechaEmision: DateTime
        - organismoEmisor: string?
        - ltvArchiveRef: string?
        - tamanoBytes: long?
        - mimeType: string?
        + verificarIntegridad(): boolean
    }
}

package "📊 Value Objects" {
    class DID <<Value Object>> {
        - method: string
        - identifier: string
        + crear(): DID
        + validar(): boolean
        + toString(): string
    }
    
    class Microchip <<Value Object>> {
        - numero: string
        + crear(numero: string): Microchip
        + validar(): boolean
        + getCodigoPais(): string
        + getCodigoFabricante(): string
        + getNumeroSerial(): string
    }
    
    class UELN <<Value Object>> {
        - codigo: string
        + crear(codigo: string): UELN
        + validar(): boolean
        + getCodigoPais(): string
        + getCodigoRaza(): string
        + getNumeroSerial(): string
    }
    
    class EstadoVital <<Value Object>> {
        - valor: string
        + esValido(): boolean
        + transicionesPermitidas(): EstadoVital[]
    }
    
    class Visibilidad <<Value Object>> {
        - nivel: NivelVisibilidad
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
}

package "🎪 Domain Events" {
    class EquinoRegistrado <<Event>> {
        + equinoId: UUID
        + did: DID
        + nombre: string
        + microchip: Microchip?
        + ueln: UELN?
        + estadoVital: EstadoVital
        + tenantId: UUID
        + actorDID: DID
        + timestamp: DateTime
    }
}

' Relaciones
Equino "1" *-- "1..*" Identificador : tiene >
Equino "1" *-- "0..*" Propietario : historial >
Equino "1" *-- "0..1" Genealogia : tiene >
Equino "1" *-- "0..*" DocumentoEquino : tiene >
Equino "1" -- "1" EstadoVital : tiene >
Equino "1" -- "1" DID : identificado por >
Equino "1" -- "1" Visibilidad : tiene >

Identificador "0..*" -- "0..1" Microchip : puede ser >
Identificador "0..*" -- "0..1" UELN : puede ser >

DocumentoEquino "1" -- "1" FirmaHibrida : firmado con >

Equino ..> EquinoRegistrado : emite >

note right of Equino
  **Aggregate Root**
  - Controla todas las transacciones
  - Emite eventos de dominio
  - Firma con PQC + LTV
  - Versionado de estado
end note

note right of DID
  **W3C DID Core**
  - Identidad soberana
  - Resoluble globalmente
  - Controlado por propietario
end note

note right of FirmaHibrida
  **PQC Hybrid**
  - Ed25519 (clásica)
  - ML-DSA-65 (post-cuántica)
  - Validez 20+ años
end note

@enduml
```

---

## 6. Aggregate Root: Equino

### 6.1. Descripción

**Equino** es el **Aggregate Root** del caso de uso UMA-01. Representa un equino individual con su identidad completa, incluyendo identificadores, propietario, genealogía y documentos asociados.

**Responsabilidades:**

1. Gestionar la identidad única del equino (DID, identificadores)
2. Controlar transiciones de estado vital
3. Mantener historial de propietarios
4. Gestionar documentos asociados
5. Emitir eventos de dominio
6. Firmar cambios con PQC + LTV
7. Controlar visibilidad y privacidad

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `did` | DID | ✅ | Identificador descentralizado | W3C DID Core |
| `nombre` | string | ✅ | Nombre del equino | 1-100 chars |
| `raza` | string? | ❌ | Raza del equino | Catálogo de razas |
| `sexo` | Sexo | ✅ | Sexo biológico | Macho/Hembra/Capon |
| `fechaNacimiento` | Date? | ❌ | Fecha de nacimiento | No futura, no < 1950 |
| `capa` | string? | ❌ | Color/pelaje | Catálogo de capas |
| `estadoVital` | EstadoVital | ✅ | Estado en ciclo de vida | NN/Activo/En_Rescate/etc. |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deletedAt` | DateTime? | ❌ | Fecha de eliminación (soft delete) | Null si no eliminado |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `crear(command)` | Factory method para crear equino | CrearEquinoCommand | Equino | ValidationException |
| `agregarIdentificador(id)` | Agregar identificador al equino | Identificador | void | DuplicateIdentifierException |
| `asignarPropietario(prop)` | Asignar propietario al equino | Propietario | void | MultipleActiveOwnersException |
| `agregarGenealogia(gen)` | Agregar genealogía al equino | Genealogia | void | InvalidGenealogyException |
| `agregarDocumento(doc)` | Agregar documento al equino | DocumentoEquino | void | InvalidDocumentException |
| `cambiarEstadoVital(nuevo, razon)` | Cambiar estado vital | EstadoVital, string | void | InvalidTransitionException |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC01-001** | Unicidad de DID | Cada equino tiene un DID único | `DID` debe ser único en el sistema |
| **INV-UC01-002** | Al menos un identificador | Todo equino tiene al menos un identificador | `identificadores.length >= 1` |
| **INV-UC01-003** | Un solo propietario activo | Solo un propietario activo a la vez | `propietarios.filter(p => p.activo).length <= 1` |
| **INV-UC01-004** | Estado vital válido | Estado debe ser uno de los valores permitidos | `EstadoVital.validar()` |
| **INV-UC01-005** | Versionado positivo | Versión debe ser >= 0 | `version >= 0` |
| **INV-UC01-006** | Timestamps consistentes | `createdAt <= updatedAt` | `createdAt <= updatedAt` |
| **INV-UC01-007** | Nombre no vacío | Nombre debe tener 1-100 caracteres | `nombre.length >= 1 && nombre.length <= 100` |
| **INV-UC01-008** | Sexo válido | Sexo debe ser Macho, Hembra o Capon | `sexo in [Macho, Hembra, Capon]` |

---

## 7. Entidades del UC

### 7.1. Identificador

**Descripción:** Representa un identificador único vinculado al equino (microchip, UELN, registro SENASA, etc.).

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único del registro | UUID v4 |
| `tipo` | TipoIdentificador | ✅ | Tipo de identificador | Enum |
| `valor` | string | ✅ | Valor del identificador | Según tipo |
| `verificado` | boolean | ✅ | Si fue verificado por organismo certificador | Default: false |
| `fechaVinculacion` | DateTime | ✅ | Fecha en que se vinculó al equino | No futura |
| `organismoCertificador` | string? | ❌ | Organismo que certificó el identificador | Máx 255 chars |
| `fechaVerificacion` | DateTime? | ❌ | Fecha de verificación | >= fechaVinculacion |
| `activo` | boolean | ✅ | Si el identificador está activo | Default: true |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `verificar(organismo)` | Marcar identificador como verificado | string | void |
| `desvincular()` | Desvincular identificador del equino | — | void |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ID-001** | Unicidad por tipo y valor | No dos identificadores activos del mismo tipo y valor para el mismo equino |
| **INV-ID-002** | Formato válido | Valor debe cumplir formato según tipo (microchip: 15 dígitos, UELN: 15 chars) |
| **INV-ID-003** | Fecha consistente | `fechaVinculacion <= fechaVerificacion` |

---

### 7.2. Propietario

**Descripción:** Representa la relación de propiedad entre un actor humano (DID) y el equino, con historial de transferencias.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único del registro | UUID v4 |
| `actorDID` | DID | ✅ | DID del propietario (referencia a HITO) | W3C DID |
| `tipo` | TipoPropietario | ✅ | Tipo de propietario | Enum |
| `fechaAdquisicion` | DateTime | ✅ | Fecha de inicio de propiedad | No futura |
| `fechaTransferencia` | DateTime? | ❌ | Fecha de fin de propiedad (si aplica) | >= fechaAdquisicion |
| `activo` | boolean | ✅ | Si es el propietario actual | Default: true |
| `documentoTransferenciaId` | UUID? | ❌ | FK a documento de transferencia | UUID válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `transferir(nuevo, doc)` | Transferir propiedad a nuevo propietario | Propietario, DocumentoEquino | void |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-PROP-001** | Un solo activo | Solo un propietario activo a la vez |
| **INV-PROP-002** | Documento firmado | Transferencia requiere documento con firma PQC |
| **INV-PROP-003** | Historial inmutable | No se pueden modificar registros pasados |

---

### 7.3. Genealogía

**Descripción:** Representa el árbol genealógico del equino, con referencias a ascendientes y certificado de DNA.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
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
| `validarConsanguinidad()` | Validar que coeficiente < 0.25 | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-GEN-001** | No auto-referencia | Padre y madre no pueden ser el mismo equino |
| **INV-GEN-002** | Coeficiente válido | Coeficiente de consanguinidad debe ser < 0.25 |
| **INV-GEN-003** | Certificado DNA válido | Si hay certificado, debe estar firmado por laboratorio acreditado |

---

### 7.4. DocumentoEquino

**Descripción:** Representa un documento asociado al equino (certificados, contratos, imágenes), con firma PQC y LTV para validez legal.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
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
| `verificarIntegridad()` | Verificar hash y firma | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-DOC-001** | Hash válido | Hash SHA-512 debe coincidir con contenido |
| **INV-DOC-002** | Firma PQC válida | Documento legal debe tener firma PQC + LTV |
| **INV-DOC-003** | URL inmutable | URL debe apuntar a storage inmutable (S3 WORM) |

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

### 8.2. Microchip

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

### 8.3. UELN (Universal Equine Life Number)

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

### 8.4. EstadoVital

**Descripción:** Estado del equino en el ciclo de vida.

**Valores:**

| Valor | Descripción | Transiciones Válidas |
|-------|-------------|---------------------|
| `NN` | No Identificado | → Activo, → Fallecido |
| `Activo` | Identificado y operativo | → En_Rescate, → Retirado, → Fallecido |
| `En_Rescate` | En operativo de rescate | → En_Rehabilitacion, → Fallecido |
| `En_Rehabilitacion` | En rehabilitación | → Activo, → Adoptado, → Retirado, → Fallecido |
| `Adoptado` | En familia adoptiva | → Activo (si retorna), → Fallecido |
| `Retirado` | Retirado del servicio | → Fallecido |
| `Fallecido` | Fallecido (estado final) | — |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `esValido()` | Validar que es un estado permitido | boolean |
| `transicionesPermitidas()` | Obtener transiciones válidas | EstadoVital[] |

---

### 8.5. Visibilidad

**Descripción:** Controla qué campos del perfil del equino son visibles públicamente.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `nivel` | NivelVisibilidad | Nivel de visibilidad | Enum |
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

### 8.6. FirmaHibrida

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

### 8.7. AtributoVersionado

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

### 8.8. CoordenadasGPS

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

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```plantuml
@startuml UC01_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del Modelo UC01 (疾風)

entity "Equino" as Equino {
  * id: UUID
  * did: DID
  --
  nombre: string
  estadoVital: EstadoVital
}

entity "Identificador" as Identificador {
  * id: UUID
  * equinoId: UUID
  --
  tipo: TipoIdentificador
  valor: string
}

entity "Propietario" as Propietario {
  * id: UUID
  * equinoId: UUID
  --
  actorDID: DID
  tipo: TipoPropietario
}

entity "Genealogia" as Genealogia {
  * id: UUID
  * equinoId: UUID
  --
  padreDID: DID
  madreDID: DID
}

entity "Documento" as Documento {
  * id: UUID
  * equinoId: UUID
  --
  tipo: TipoDocumento
  url: URI
}

Equino ||--o{ Identificador : "tiene 1..*"
Equino ||--o{ Propietario : "historial 0..*"
Equino ||--o| Genealogia : "tiene 0..1"
Equino ||--o{ Documento : "tiene 0..*"

note right of Equino
  **Aggregate Root**
  Controla todas las
  transacciones
end note

note right of Identificador
  **Unique per type**
  Solo un identificador
  activo por tipo
end note

note right of Propietario
  **Single active**
  Solo un propietario
  activo a la vez
end note

@enduml
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Equino → Identificador** | Composición | 1..* | Un equino tiene uno o más identificadores | Al menos un identificador |
| **Equino → Propietario** | Agregación | 0..* | Historial de propietarios (solo uno activo) | Un solo propietario activo |
| **Equino → Genealogía** | Composición | 0..1 | Genealogía opcional | Máximo una genealogía |
| **Equino → Documento** | Agregación | 0..* | Documentos asociados | Sin límite |
| **Identificador → Microchip** | Asociación | 0..1 | Puede ser microchip | Si tipo = Microchip |
| **Identificador → UELN** | Asociación | 0..1 | Puede ser UELN | Si tipo = UELN |
| **Documento → FirmaHibrida** | Composición | 1..1 | Firmado con firma híbrida | Siempre presente |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC01-001** | Unicidad de DID | Cada equino tiene un DID único | `DID` debe ser único en el sistema | 🔴 Crítica |
| **INV-UC01-002** | Al menos un identificador | Todo equino tiene al menos un identificador | `identificadores.length >= 1` | 🔴 Crítica |
| **INV-UC01-003** | Un solo propietario activo | Solo un propietario activo a la vez | `propietarios.filter(p => p.activo).length <= 1` | 🔴 Crítica |
| **INV-UC01-004** | Estado vital válido | Estado debe ser uno de los valores permitidos | `EstadoVital.validar()` | 🔴 Crítica |
| **INV-UC01-005** | Versionado positivo | Versión debe ser >= 0 | `version >= 0` | 🟠 Alta |
| **INV-UC01-006** | Timestamps consistentes | `createdAt <= updatedAt` | `createdAt <= updatedAt` | 🟠 Alta |
| **INV-UC01-007** | Nombre no vacío | Nombre debe tener 1-100 caracteres | `nombre.length >= 1 && nombre.length <= 100` | 🔴 Crítica |
| **INV-UC01-008** | Sexo válido | Sexo debe ser Macho, Hembra o Capon | `sexo in [Macho, Hembra, Capon]` | 🔴 Crítica |
| **INV-UC01-009** | Microchip único | No dos equinos con mismo microchip | `Microchip` debe ser único | 🔴 Crítica |
| **INV-UC01-010** | UELN único | No dos equinos con mismo UELN | `UELN` debe ser único | 🔴 Crítica |
| **INV-UC01-011** | Documento firmado | Documentos legales deben tener firma PQC | `documento.firmaPQCValida()` | 🔴 Crítica |
| **INV-UC01-012** | Hash de integridad | Documentos deben tener hash SHA-512 | `documento.hashSHA512 !== null` | 🔴 Crítica |
| **INV-UC01-013** | Genealogía sin consanguinidad | Padre y madre no son parientes cercanos | `genealogia.validarConsanguinidad()` | 🟠 Alta |
| **INV-UC01-014** | DID válido | DID sigue formato W3C | `DID.validar()` | 🔴 Crítica |
| **INV-UC01-015** | Tenant isolation | Equino pertenece a un único tenant | `tenantId` debe existir | 🔴 Crítica |

### 11.2. Implementación de Invariantes

```typescript
// invariantes.ts
class Invariante {
  public static asegurarUnicidadDID(did: DID, repositorio: EquinoRepository): void {
    const existente = repositorio.findByDID(did);
    if (existente) {
      throw new InvarianteVioladoError(`DID ${did} ya existe`);
    }
  }
  
  public static asegurarAlMenosUnIdentificador(equino: Equino): void {
    if (equino.identificadores.length === 0) {
      throw new InvarianteVioladoError('Equino debe tener al menos un identificador');
    }
  }
  
  public static asegurarUnSoloPropietarioActivo(equino: Equino): void {
    const activos = equino.propietarios.filter(p => p.activo);
    if (activos.length > 1) {
      throw new InvarianteVioladoError('Solo puede haber un propietario activo');
    }
  }
  
  public static asegurarEstadoVitalValido(estado: EstadoVital): void {
    if (!Object.values(EstadoVital).includes(estado)) {
      throw new InvarianteVioladoError(`Estado vital inválido: ${estado}`);
    }
  }
  
  public static asegurarVersionPositiva(version: number): void {
    if (version < 0) {
      throw new InvarianteVioladoError(`Versión debe ser >= 0, recibido: ${version}`);
    }
  }
  
  public static asegurarTimestampsConsistentes(createdAt: Date, updatedAt: Date): void {
    if (createdAt > updatedAt) {
      throw new InvarianteVioladoError('createdAt debe ser <= updatedAt');
    }
  }
  
  public static asegurarNombreValido(nombre: string): void {
    if (nombre.length < 1 || nombre.length > 100) {
      throw new InvarianteVioladoError('Nombre debe tener entre 1 y 100 caracteres');
    }
  }
  
  public static asegurarSexoValido(sexo: Sexo): void {
    if (!Object.values(Sexo).includes(sexo)) {
      throw new InvarianteVioladoError(`Sexo inválido: ${sexo}`);
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC01

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-001** | Formato de microchip ISO 11784/11785 | `Microchip.validar()` |
| **BR-UMA-002** | Unicidad de microchip | `INV-UC01-009` |
| **BR-UMA-003** | Formato de DID W3C | `DID.validar()` |
| **BR-UMA-004** | Formato de UELN | `UELN.validar()` |
| **BR-UMA-006** | Obligatoriedad de al menos un identificador | `INV-UC01-002` |
| **BR-UMA-007** | Unicidad de UELN | `INV-UC01-010` |
| **BR-UMA-008** | Formato de nombres y alias | `Equino.nombre` validation |
| **BR-UMA-010** | Obligatoriedad de nombre para equinos identificados | `INV-UC01-007` |
| **BR-UMA-011** | Transiciones de estado válidas | `EstadoVital.transicionesPermitidas()` |
| **BR-UMA-022** | Coeficiente de consanguinidad máximo | `Genealogia.validarConsanguinidad()` |
| **BR-UMA-026** | Unicidad de propietario activo | `INV-UC01-003` |
| **BR-UMA-031** | Firma PQC para documentos legales | `DocumentoEquino.firmaPQC` |

### 12.2. Implementación de Reglas

```typescript
// reglas-negocio.ts
class ReglasNegocio {
  // BR-UMA-001: Formato de microchip
  public static validarMicrochip(microchip: string): Result<void, Error> {
    if (!/^[0-9]{15}$/.test(microchip)) {
      return Result.fail(new ValidationError('Microchip debe tener 15 dígitos'));
    }
    return Result.ok(undefined);
  }
  
  // BR-UMA-003: Formato de DID
  public static validarDID(did: string): Result<void, Error> {
    const regex = /^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
    if (!regex.test(did)) {
      return Result.fail(new ValidationError('DID debe tener formato did:hayate:{uuid-v4}'));
    }
    return Result.ok(undefined);
  }
  
  // BR-UMA-004: Formato de UELN
  public static validarUELN(ueln: string): Result<void, Error> {
    if (!/^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$/.test(ueln)) {
      return Result.fail(new ValidationError('UELN debe tener formato [País 3][Raza 3][Número 9]'));
    }
    return Result.ok(undefined);
  }
  
  // BR-UMA-022: Coeficiente de consanguinidad
  public static validarConsanguinidad(coeficiente: number): Result<void, Error> {
    if (coeficiente > 0.25) {
      return Result.fail(new ValidationError('Coeficiente de consanguinidad debe ser <= 0.25'));
    }
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Crear Equino con Microchip

```typescript
// ejemplo-1-crear-equino-con-microchip.ts
import { Equino, DID, Microchip, EstadoVital, Sexo } from './domain';

// 1. Crear comandos
const command = {
  nombre: 'Relámpago',
  sexo: Sexo.Macho,
  microchip: '032123456789012',
  raza: 'Criollo',
  fechaNacimiento: new Date('2020-05-15'),
  capa: 'Tordillo',
  tenantId: 'tenant-123-uuid'
};

// 2. Crear equino
const equino = Equino.crear(command);

// 3. Agregar identificador
const microchip = Microchip.crear(command.microchip);
const identificador = new Identificador({
  tipo: TipoIdentificador.Microchip,
  valor: microchip.toString(),
  verificado: true,
  fechaVinculacion: new Date(),
  organismoCertificador: 'SENASA Argentina'
});
equino.agregarIdentificador(identificador);

// 4. Asignar propietario
const propietario = new Propietario({
  actorDID: DID.crear('did:hayate:user-123'),
  tipo: TipoPropietario.Santuario,
  fechaAdquisicion: new Date(),
  activo: true
});
equino.asignarPropietario(propietario);

// 5. Resultado
console.log(equino.did.toString()); 
// "did:hayate:550e8400-e29b-41d4-a716-446655440000"
console.log(equino.estadoVital.valor); 
// "Activo"
console.log(equino.identificadores.length); 
// 1
```

---

### 13.2. Ejemplo 2: Crear Equino con UELN y Genealogía

```typescript
// ejemplo-2-crear-equino-con-ueln-y-genealogia.ts
import { Equino, UELN, Genealogia } from './domain';

const command = {
  nombre: 'Tormenta',
  sexo: Sexo.Hembra,
  ueln: 'ARG001234567891',
  raza: 'Criollo',
  fechaNacimiento: new Date('2019-08-20'),
  tenantId: 'tenant-123-uuid'
};

const equino = Equino.crear(command);

// Agregar UELN
const ueln = UELN.crear(command.ueln);
const identificador = new Identificador({
  tipo: TipoIdentificador.UELN,
  valor: ueln.toString(),
  verificado: true,
  fechaVinculacion: new Date(),
  organismoCertificador: 'Federación Gaucha Argentina'
});
equino.agregarIdentificador(identificador);

// Agregar genealogía
const genealogia = new Genealogia({
  padreDID: DID.crear('did:hayate:padre-uuid'),
  madreDID: DID.crear('did:hayate:madre-uuid'),
  studBook: 'Stud Book Argentino - Tomo XLV',
  numeroRegistro: 'SB-2019-12345',
  coeficienteConsanguinidad: 0.0625
});
equino.agregarGenealogia(genealogia);

console.log(equino.genealogia?.coeficienteConsanguinidad); 
// 0.0625
```

---

### 13.3. Ejemplo 3: Crear Equino con Documentos

```typescript
// ejemplo-3-crear-equino-con-documentos.ts
import { Equino, DocumentoEquino, FirmaHibrida } from './domain';

const equino = Equino.crear({ /* ... */ });

// Agregar certificado de nacimiento
const certificado = new DocumentoEquino({
  tipo: TipoDocumento.CertificadoNacimiento,
  url: 's3://hayate-worm/docs/cert-nac-123.pdf',
  hashSHA512: 'a1b2c3d4e5f6...',
  firmaPQC: new FirmaHibrida({
    clasica: 'Ed25519_signature_base64...',
    pqc: 'ML-DSA-65_signature_base64...',
    timestamp: new Date(),
    ltvArchiveRef: 'ltv-archive-ref-123'
  }),
  fechaEmision: new Date(),
  organismoEmisor: 'SENASA Argentina',
  tamanoBytes: 2048576,
  mimeType: 'application/pdf'
});
equino.agregarDocumento(certificado);

console.log(equino.documentos.length); 
// 1
```

---

### 13.4. Ejemplo 4: Equino con Múltiples Identificadores

```typescript
// ejemplo-4-equino-multiples-identificadores.ts
import { Equino, Microchip, UELN } from './domain';

const equino = Equino.crear({ /* ... */ });

// Agregar microchip
equino.agregarIdentificador(new Identificador({
  tipo: TipoIdentificador.Microchip,
  valor: '032123456789012',
  verificado: true
}));

// Agregar UELN
equino.agregarIdentificador(new Identificador({
  tipo: TipoIdentificador.UELN,
  valor: 'ARG001234567890',
  verificado: true
}));

// Agregar registro SENASA
equino.agregarIdentificador(new Identificador({
  tipo: TipoIdentificador.RegistroSENASA,
  valor: 'SEN-2020-12345',
  verificado: true
}));

console.log(equino.identificadores.length); 
// 3
```

---

### 13.5. Ejemplo 5: Equino con Visibilidad Privada

```typescript
// ejemplo-5-equino-visibilidad-privada.ts
import { Equino, Visibilidad, NivelVisibilidad } from './domain';

const equino = Equino.crear({ /* ... */ });

// Configurar visibilidad privada
const visibilidad = new Visibilidad({
  nivel: NivelVisibilidad.Privado,
  camposOcultos: ['propietario', 'ubicacion_exacta', 'documentos_legales'],
  zkpProof: null
});
equino.configurarVisibilidad(visibilidad);

console.log(equino.visibilidad.nivel); 
// "Privado"
console.log(equino.visibilidad.camposOcultos); 
// ['propietario', 'ubicacion_exacta', 'documentos_legales']
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 4 entidades, 8 VOs, 4 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar HistorialEstados entity |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 6+ entidades, 12+ VOs, 7+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 4 | 6+ | Agregar HistorialEstados, CertificadoVital |
| **Value Objects** | 8 | 12+ | Agregar CoordenadasGPS, TipoEstado, etc. |
| **Enumeraciones** | 4 | 7+ | Agregar TipoEstado, TipoCertificado |
| **Relaciones** | 10 | 20+ | Agregar relaciones con otros UCs |
| **Domain Events** | 1 | 20+ | Agregar todos los eventos del EPIC |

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
| **Genealogía** | `uma.genealogias` | 1:1 relationship |
| **DocumentoEquino** | `uma.documentos` | Child table con FK |
| **DID** | Embedded en `equinos.did` | Value object column |
| **Microchip** | Embedded en `identificadores.valor` | Value object column |
| **EstadoVital** | Embedded en `equinos.estado_vital` | Enum column |
| **Visibilidad** | Embedded en `equinos.visibilidad` | JSONB column |
| **FirmaHibrida** | Embedded en `documentos.firma_pqc` | JSONB column |

### 15.3. Schema Inicial

```sql
-- Schema inicial para UC01
CREATE TABLE uma.equinos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    did VARCHAR(255) UNIQUE NOT NULL,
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
    CONSTRAINT chk_equinos_version CHECK (version >= 0)
);

CREATE TABLE uma.identificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    tipo VARCHAR(50) NOT NULL,
    valor VARCHAR(255) NOT NULL,
    verificado BOOLEAN NOT NULL DEFAULT false,
    fecha_vinculacion TIMESTAMP WITH TIME ZONE NOT NULL,
    organismo_certificador VARCHAR(255),
    fecha_verificacion TIMESTAMP WITH TIME ZONE,
    activo BOOLEAN NOT NULL DEFAULT true,
    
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
    activo BOOLEAN NOT NULL DEFAULT true,
    documento_transferencia_id UUID,
    
    CONSTRAINT fk_propietarios_equino FOREIGN KEY (equino_id) REFERENCES uma.equinos(id) ON DELETE CASCADE,
    CONSTRAINT chk_propietarios_tipo CHECK (tipo IN ('Particular', 'Santuario', 'Haras', 'Federacion', 'Estado', 'Otro')),
    CONSTRAINT chk_propietarios_activo_unico UNIQUE (equino_id) WHERE activo = true
);

CREATE TABLE uma.genealogias (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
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
    CONSTRAINT uk_genealogias_equino UNIQUE (equino_id),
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
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **Equino.did** | 🟢 Público | Visible en perfiles públicos |
| **Equino.nombre** | 🟢 Público | Visible en perfiles públicos |
| **Identificador.valor (Microchip)** | 🟠 Restringido | Sanitizado en perfiles públicos |
| **Identificador.valor (UELN)** | 🟢 Público | Visible en perfiles públicos |
| **Propietario.actorDID** | 🟠 Restringido | No visible en perfiles públicos |
| **DocumentoEquino.url** | 🟠 Restringido | No visible en perfiles públicos |
| **DocumentoEquino.firmaPQC** | 🔴 Crítico | Almacenado en WORM con LTV |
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

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Data minimization** | Solo campos necesarios | Equino (campos opcionales) |
| **Purpose limitation** | Consentimiento granular | Propietario (via HITO) |
| **Storage limitation** | Políticas de retención | DocumentoEquino (retención por tipo) |
| **Right to be forgotten** | Crypto-shredding | Equino (via KMS key destruction) |
| **Publication Firewall** | Visibilidad VO | Equino.visibilidad |
| **ZKP for verification** | zk-STARKs | Visibilidad.zkpProof |

---

## 17. Trazabilidad

### 17.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **Equino (Aggregate Root)** | `01_EPIC_Domain_Model.md` Sección 4.1 |
| **Identificador (Entity)** | `01_EPIC_Domain_Model.md` Sección 5.1 |
| **Propietario (Entity)** | `01_EPIC_Domain_Model.md` Sección 5.2 |
| **Genealogía (Entity)** | `01_EPIC_Domain_Model.md` Sección 5.3 |
| **DocumentoEquino (Entity)** | `01_EPIC_Domain_Model.md` Sección 5.4 |
| **DID (VO)** | `04_Identifier_Standards.md` Sección 3 |
| **Microchip (VO)** | `04_Identifier_Standards.md` Sección 4 |
| **UELN (VO)** | `04_Identifier_Standards.md` Sección 5 |
| **EstadoVital (VO)** | `02_Equine_Lifecycle_State_Model.md` Sección 4 |
| **Visibilidad (VO)** | `10_Privacy_Retention_LegalHold.md` Sección 8 |
| **FirmaHibrida (VO)** | `09_Cryptographic_Standards.md` Sección 3 |

### 17.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **Equino** | `05_State_Machine_Diagram.md`, `08_Final_Class_Design.md` |
| **Identificador** | `10_UC_Specific_Data_Model.md` |
| **Propietario** | `08_SHUGO_Authorization_Matrix.md` |
| **Genealogía** | `UMA-11_Gestionar_Genealogia_DNA` |
| **DocumentoEquino** | `UMA-12_Gestionar_Multimedia_Documentos` |
| **DID** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **Microchip** | `06_API_Contract_OpenAPI.md` (validación) |
| **UELN** | `06_API_Contract_OpenAPI.md` (validación) |
| **EstadoVital** | `05_State_Machine_Diagram.md` (transiciones) |
| **Visibilidad** | `12_UX_Flows_and_Wireframes.md` (Publication Firewall) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (implementación) |

### 17.3. Matriz de Trazabilidad

| Elemento | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|----------|-----|------|--------|------|---------|-------|
| **Equino** | RF-001 a RF-078 | RNF-001 a RNF-064 | BR-UMA-001 a BR-UMA-035 | POST /v1/equinos | EquinoRegistrado | UMA-01-T-* |
| **Identificador** | RF-011 a RF-017 | RNF-027 a RNF-037 | BR-UMA-001 a BR-UMA-007 | POST /v1/equinos/{id}/identificadores | IdentificadorVinculado | UMA-01-T-I-* |
| **Propietario** | RF-026 a RF-030 | RNF-029 a RNF-030 | BR-UMA-026 a BR-UMA-030 | POST /v1/equinos/{id}/propietarios | PropietarioAsignado | UMA-01-T-I-* |
| **Genealogía** | RF-021 a RF-025 | RNF-027 a RNF-037 | BR-UMA-021 a BR-UMA-025 | PUT /v1/equinos/{id}/genealogia | GenealogiaRegistrada | UMA-01-T-I-* |
| **DocumentoEquino** | RF-031 a RF-035 | RNF-027 a RNF-037 | BR-UMA-031 a BR-UMA-035 | POST /v1/equinos/{id}/documentos | DocumentoAdjuntado | UMA-01-T-I-* |

---

## 18. ADRs del Modelo

### 18.1. ADR-DM-UC01-001: Equino como Aggregate Root

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de consistencia transaccional y control de invariantes.
- **Decisión:** Equino es el Aggregate Root, controlando todas las transacciones sobre entidades relacionadas.
- **Consecuencias:**
  - ✅ Consistencia transaccional garantizada
  - ✅ Clear ownership de invariantes
  - ✅ Facilita event sourcing
  - ⚠️ Aggregates grandes pueden tener performance issues
  - ⚠️ Requiere disciplina de no acceder a entidades internas desde fuera
  - ⚠️ Puede generar contention en high-throughput scenarios

### 18.2. ADR-DM-UC01-002: Value Objects para Identificadores

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores (DID, Microchip, UELN) tienen validaciones complejas y comportamientos específicos.
- **Decisión:** Modelar como Value Objects en lugar de primitivos (strings).
- **Consecuencias:**
  - ✅ Validación encapsulada en el VO
  - ✅ Type safety en el modelo
  - ✅ Comportamientos específicos (getCodigoPais, etc.)
  - ⚠️ Overhead de creación de objetos
  - ⚠️ Requiere conversión desde/to strings en APIs
  - ⚠️ Curva de aprendizaje para desarrolladores

### 18.3. ADR-DM-UC01-003: FirmaHibrida como Value Object

- **Estado**: ✅ Accepted
- **Contexto:** Las firmas PQC + LTV son críticas para validez legal y deben ser inmutables.
- **Decisión:** Modelar FirmaHibrida como Value Object inmutable.
- **Consecuencias:**
  - ✅ Inmutabilidad garantiza integridad
  - ✅ Validación encapsulada
  - ✅ Fácil de comparar (equality by value)
  - ⚠️ No se puede modificar una vez creada
  - ⚠️ Requiere crear nueva firma para actualizar
  - ⚠️ Storage adicional para firmas grandes (~2.4KB)

---

## 19. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-001** | Aggregate Equino demasiado grande | 3 | 4 | 12 | Split en sub-aggregates si crece | Architect |
| **RISK-DM-002** | Value Objects no validan correctamente | 2 | 4 | 8 | Unit tests exhaustivos | QA Lead |
| **RISK-DM-003** | Relaciones mal modeladas causan inconsistencias | 2 | 5 | 10 | Invariantes explícitas + tests | Architect |
| **RISK-DM-004** | Performance de queries con múltiples joins | 3 | 3 | 9 | Indexing strategy + caching | DBA Lead |
| **RISK-DM-005** | Evolución del modelo rompe compatibilidad | 3 | 4 | 12 | Versioning + migration strategy | Architect |

---

## 20. Referencias Cruzadas

### 20.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` | Actores y casos de uso relacionados |
| `03_Activity_Diagram.md` | Flujos que manipulan el modelo |
| `05_State_Machine_Diagram.md` | Estados del equino |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Evolución del modelo |
| `10_UC_Specific_Data_Model.md` | Mapeo a base de datos |

### 20.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | Modelo completo del EPIC |
| `04_Identifier_Standards.md` | Estándares de identificadores |
| `05_Data_Dictionary.md` | Diccionario de datos |
| `09_Cryptographic_Standards.md` | Estándares PQC |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |

### 20.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **DDD** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Diagramas de clases |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | Credenciales verificables |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |

### 20.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Modeling** | PlantUML, Lucidchart | Diagramas UML |
| **DDD** | ArchUnit, jqassistant | Validación de arquitectura |
| **Persistence** | PostgreSQL, Prisma, TypeORM | ORM y base de datos |
| **Validation** | Zod, Joi, class-validator | Validación de VOs |
| **Testing** | Jest, Pytest | Unit tests de invariantes |
| **Documentation** | Markdown, Git | Versionado de modelo |

---

## 21. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root, 4 entidades, 8 value objects, 5 enumeraciones, 10 relaciones, 15 invariantes, 12 reglas de negocio, 5 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad y privacidad, trazabilidad completa, 3 ADRs y 5 riesgos |

---

## 22. Anexos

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

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base del registro de equinos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-01. Acceso obligatorio para Domain Architects, Tech Leads y desarrolladores.</i>
</div>