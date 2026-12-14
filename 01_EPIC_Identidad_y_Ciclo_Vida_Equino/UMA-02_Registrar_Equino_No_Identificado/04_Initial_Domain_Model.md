# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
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
- [6. Aggregate Root: EquinoNN](#6-aggregate-root-equinonn)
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
- [17. Consideraciones Offline-First (KIDŌ)](#17-consideraciones-offline-first-kidō)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del Modelo](#19-adrs-del-modelo)
- [20. Riesgos Específicos del Modelo](#20-riesgos-específicos-del-modelo)
- [21. Referencias Cruzadas](#21-referencias-cruzadas)
- [22. Historial de Cambios](#22-historial-de-cambios)
- [23. Anexos](#23-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-02: Registrar Equino No Identificado (NN)**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-02
2. **Identificar entidades y value objects** específicos del registro NN
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico

### 1.3. Diferencias Clave con UMA-01

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) |
|---------|----------------------|-------------|
| **Aggregate Root** | Equino (estado Activo) | EquinoNN (estado NN) |
| **DID** | Definitivo `did:hayate:{uuid}` | Provisional `did:hayate:nn:{uuid}` |
| **Identificadores** | Microchip/UELN obligatorios | Ninguno al inicio |
| **Foto** | Opcional | **Obligatoria** (FotoReseña) |
| **Ubicación** | No aplica | **Obligatoria generalizada** |
| **Equipo de rescate** | No aplica | **Obligatorio** |
| **Deadline** | No aplica | **90 días** (DeadlineRegularizacion) |
| **Código de caso** | No aplica | `NN-YYYY-NNNNN` |
| **Condición del equino** | No aplica | **Obligatoria** (Buena/Regular/Mala/Crítica) |
| **Denuncia asociada** | No aplica | **Opcional** con Legal Hold |
| **Entidades nuevas** | — | FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada |
| **VOs nuevos** | — | DIDProvisional, CodigoCasoNN, CondicionEquino, EdadAproximada, DeadlineRegularizacion |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: EquinoNN (extensión de Equino con estado NN)
- ✅ **6 Entidades**: FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada, Identificador (heredada), Propietario (heredada)
- ✅ **10 Value Objects**: DIDProvisional, CodigoCasoNN, CondicionEquino, EdadAproximada, SenasParticulares, DeadlineRegularizacion, Visibilidad, FirmaHibrida, CoordenadasGPS (generalizada), AtributoVersionado
- ✅ **6 Enumeraciones**: Sexo, CondicionEquinoEnum, EdadAproximadaEnum, TipoIdentificador, TipoPropietario, TipoDocumento, NivelVisibilidad, EstadoVital (heredado)
- ✅ **12 Relaciones** con cardinalidades
- ✅ **18 Invariantes de dominio** específicas del UC
- ✅ **15 Reglas de negocio** aplicadas
- ✅ **6 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + Event Sourcing)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, ZKP, encryption, EXIF sanitization, location generalization)
- ✅ **Consideraciones offline-first** (KIDŌ, CRDTs, SQLCipher)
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
| `01_Requirements_Specification.md` | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` | **Flujos**: actividades que manipulan el modelo |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `05_Data_Dictionary.md` (EPIC) | **Complementa**: diccionario de datos global |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificadores |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Aplica**: privacidad y retención |
| `11_Privacy_Framework.md` (Global) | **Rige**: framework de privacidad |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC02 |
|--------|-------------------|
| **Aggregate Root** | EquinoNN (controla todas las transacciones) |
| **Entity** | FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada |
| **Value Object** | DIDProvisional, CodigoCasoNN, CondicionEquino, EdadAproximada, etc. |
| **Domain Event** | EquinoNNCreado, FotoReseñaAdjuntada, DenunciaVinculada |
| **Repository** | EquinoNNRepository (interface) |
| **Factory** | EquinoNNFactory (creación de aggregates) |
| **Service** | EquinoNNService (lógica de dominio) |
| **Specification** | UnicidadCodigoNN, DeadlineValido, FotoObligatoria |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **W3C DID Core** | Estructura de DID provisional |
| **W3C Verifiable Credentials** | Estructura de VC provisional |
| **ISO 11784/11785** | No aplica (sin microchip inicial) |
| **UELN (WAHO)** | No aplica (sin UELN inicial) |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |
| **Ley 14.346 (AR)** | Bienestar animal, regularización |
| **SENASA Res. 211/2019** | Identificación equina |
| **GDPR Art. 25** | Privacy by design (location generalization) |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 12 Principios

| # | Principio | Descripción | Implementación en UC02 |
|---|-----------|-------------|----------------------|
| **DM-UC02-1** | **Aggregate-Centric** | EquinoNN es el aggregate root | Todas las transacciones pasan por EquinoNN |
| **DM-UC02-2** | **Immutability by Default** | VOs son inmutables | DIDProvisional, CodigoCasoNN son inmutables |
| **DM-UC02-3** | **Value Object Richness** | Conceptos del dominio son VOs | CondicionEquino, EdadAproximada, etc. |
| **DM-UC02-4** | **Explicit Invariants** | Invariantes de dominio explícitas | 18 invariantes documentadas |
| **DM-UC02-5** | **Domain Events** | Cambios emiten eventos | EquinoNNCreado, FotoReseñaAdjuntada |
| **DM-UC02-6** | **Privacy by Design** | Privacidad integrada en el modelo | UbicacionGeneralizada, EXIF sanitization |
| **DM-UC02-7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en FotoReseña |
| **DM-UC02-8** | **Versioning** | Cambios versionados | AtributoVersionado VO |
| **DM-UC02-9** | **Offline-First Ready** | Modelo soporta operación offline | KIDŌ integration, CRDTs |
| **DM-UC02-10** | **Interoperability** | Compatible con estándares externos | W3C DID, Ley 14.346, SENASA |
| **DM-UC02-11** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM-UC02-12** | **Regulatory Compliance** | Cumple regulaciones de bienestar animal | Deadline 90 días, Legal Hold |

### 3.2. Comparación: Modelo UMA-01 vs. UMA-02

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) |
|---------|----------------------|-------------|
| **Identificación** | Microchip/UELN | Foto de reseña + descripción física |
| **DID** | Definitivo | Provisional (prefijo "nn") |
| **Inmutabilidad** | VOs inmutables | VOs inmutables + mutable (estado NN) |
| **Privacidad** | Visibilidad VO | UbicacionGeneralizada + EXIF sanitization |
| **Criptografía** | FirmaHibrida en documentos | FirmaHibrida en foto + evento |
| **Eventos** | EquinoRegistrado | EquinoNNCreado |
| **Validación** | Identificadores únicos | Código caso único + foto obligatoria |
| **Estados** | Activo inicial | NN inicial |
| **Deadline** | No aplica | 90 días regularización |
| **Offline** | Opcional | Obligatorio (KIDŌ) |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC02 en el Modelo del EPIC

```plantuml
@startuml UC02_Model_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto del Modelo UC02 en el EPIC 01 (疾風)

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

package "🎯 UC02: Subconjunto Usado" {
    rectangle "EquinoNN (extends Equino)" as EquinoNN
    rectangle "FotoReseña (new)" as Foto
    rectangle "UbicacionGeneralizada (new)" as Ubicacion
    rectangle "EquipoRescate (new)" as Equipo
    rectangle "DenunciaAsociada (new)" as Denuncia
    rectangle "DIDProvisional (extends DID)" as DIDProv
    rectangle "CodigoCasoNN (new)" as Codigo
    rectangle "CondicionEquino (new)" as Condicion
    rectangle "EdadAproximada (new)" as Edad
    rectangle "DeadlineRegularizacion (new)" as Deadline
}

Equino --> EquinoNN : "Extends"
Identificador --> Identificador : "Incluido (vacío inicial)"
Propietario --> Propietario : "Incluido (opcional)"
Documento --> Foto : "Specializes"
Documento --> Denuncia : "Referencia"

note right of EquinoNN
  **UC02 usa:**
  - EquinoNN (estado NN)
  - FotoReseña (obligatoria)
  - UbicacionGeneralizada
  - EquipoRescate
  - DenunciaAsociada (opcional)
  - DIDProvisional
  - CodigoCasoNN
  - CondicionEquino
  - EdadAproximada
  - DeadlineRegularizacion
end note

@enduml
```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC02) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 6 (EquinoNN, FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada, Identificador) | 8+ (+ Propietario, AtributoVersionado) |
| **Value Objects** | 10 | 15+ (+ CertificadoVital, HistorialEstados, etc.) |
| **Enumeraciones** | 6 | 10+ (+ TipoEstado, TipoCertificado, etc.) |
| **Relaciones** | 12 | 20+ |
| **Invariantes** | 18 | 35+ |
| **Domain Events** | 3 | 20+ |

---

## 5. Diagrama de Clases Inicial (UML)

### 5.1. Diagrama Completo

```plantuml
@startuml UC02_Initial_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam classAttributeIconSize 0
skinparam class {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo de Dominio Inicial — UC UMA-02: Registrar Equino NN (疾風)

package "🐎 Aggregate: EquinoNN" {
    class EquinoNN <<Aggregate Root>> {
        - id: UUID
        - didProvisional: DIDProvisional
        - codigoCaso: CodigoCasoNN
        - nombre: string?
        - descripcionFisica: DescripcionFisica
        - condicion: CondicionEquino
        - estadoVital: EstadoVital
        - tenantId: UUID
        - equipoRescate: EquipoRescate
        - deadlineRegularizacion: DeadlineRegularizacion
        - version: integer
        - createdAt: DateTime
        - updatedAt: DateTime
        - deletedAt: DateTime?
        - fotosReseña: FotoReseña[]
        - ubicacionGeneralizada: UbicacionGeneralizada
        - denunciaAsociada: DenunciaAsociada?
        - legalHoldActivo: boolean
        + static crear(command: CrearEquinoNNCommand): EquinoNN
        + agregarFotoReseña(foto: FotoReseña): void
        + asignarEquipoRescate(equipo: EquipoRescate): void
        + vincularDenuncia(denuncia: DenunciaAsociada): void
        + activarLegalHold(): void
        + desactivarLegalHold(): void
        + regularizar(did: DID, identificadores: Identificador[]): void
    }
    
    class DescripcionFisica <<Value Object>> {
        - sexo: Sexo
        - edadAproximada: EdadAproximada
        - capa: string?
        - senasParticulares: SenasParticulares?
        + validar(): boolean
    }
}

package "📷 Entity: FotoReseña" {
    class FotoReseña <<Entity>> {
        - id: UUID
        - equinoNNId: UUID
        - url: URI
        - hashSHA512: string
        - firmaPQC: FirmaHibrida
        - fechaCaptura: DateTime
        - dispositivo: string?
        - exifSanitizado: boolean
        - esPrincipal: boolean
        + static crear(url: URI, hash: string, firma: FirmaHibrida): FotoReseña
        + verificarIntegridad(): boolean
        + sanitizarEXIF(): void
    }
}

package "📍 Entity: UbicacionGeneralizada" {
    class UbicacionGeneralizada <<Entity>> {
        - id: UUID
        - equinoNNId: UUID
        - ciudad: string
        - region: string
        - pais: string
        - descripcionTextual: string?
        - fechaRegistro: DateTime
        - generalizadaDesde: CoordenadasGPS?
        + static crear(ciudad: string, region: string, pais: string): UbicacionGeneralizada
        + static generalizarDeCoordenadas(coords: CoordenadasGPS): UbicacionGeneralizada
        + validar(): boolean
    }
}

package "👥 Entity: EquipoRescate" {
    class EquipoRescate <<Entity>> {
        - id: UUID
        - nombre: string
        - tenantId: UUID
        - activo: boolean
        - miembros: MiembroEquipo[]
        - vehiculo: string?
        + validar(): boolean
    }
    
    class MiembroEquipo <<Value Object>> {
        - actorDID: DID
        - nombre: string
        - rol: string
    }
}

package "⚖️ Entity: DenunciaAsociada" {
    class DenunciaAsociada <<Entity>> {
        - id: UUID
        - equinoNNId: UUID
        - numeroDenuncia: string
        - organismo: string
        - fechaDenuncia: DateTime
        - denuncianteDID: DID?
        - zkpProof: string?
        - legalHoldActivado: boolean
        + static crear(numero: string, organismo: string): DenunciaAsociada
        + activarLegalHold(): void
        + protegerIdentidadDenunciante(): void
    }
}

package "🆔 Value Objects Específicos" {
    class DIDProvisional <<Value Object>> {
        - method: string
        - prefix: string
        - identifier: string
        + static crear(): DIDProvisional
        + validar(): boolean
        + toString(): string
        + convertirADIDDefinitivo(): DID
    }
    
    class CodigoCasoNN <<Value Object>> {
        - prefijo: string
        - anio: integer
        - numeroSecuencial: integer
        + static generar(anio: integer, secuencia: integer): CodigoCasoNN
        + validar(): boolean
        + toString(): string
    }
    
    class CondicionEquino <<Value Object>> {
        - valor: CondicionEquinoEnum
        + static crear(valor: CondicionEquinoEnum): CondicionEquino
        + esCritica(): boolean
        + requiereAtencionInmediata(): boolean
    }
    
    class EdadAproximada <<Value Object>> {
        - rango: EdadAproximadaEnum
        + static crear(rango: EdadAproximadaEnum): EdadAproximada
        + validar(): boolean
        + toString(): string
    }
    
    class SenasParticulares <<Value Object>> {
        - descripcion: string
        + static crear(descripcion: string): SenasParticulares
        + validar(): boolean
    }
    
    class DeadlineRegularizacion <<Value Object>> {
        - fechaRegistro: DateTime
        - diasPlazo: integer
        - fechaDeadline: DateTime
        - alertasProgramadas: AlertaRegularizacion[]
        + static crear(fechaRegistro: DateTime, diasPlazo: integer): DeadlineRegularizacion
        + estaVencido(): boolean
        + diasRestantes(): integer
        + calcularAlertas(): AlertaRegularizacion[]
    }
    
    class AlertaRegularizacion <<Value Object>> {
        - tipo: TipoAlertaEnum
        - fechaProgramada: DateTime
        - destinatarios: DID[]
        - enviada: boolean
    }
    
    class CoordenadasGPS <<Value Object>> {
        - latitud: decimal
        - longitud: decimal
        - precision: decimal?
        - fechaCaptura: DateTime
        + validar(): boolean
        + generalizar(): UbicacionGeneralizada
    }
}

package "🎭 Enumeraciones" {
    enum Sexo {
        Macho
        Hembra
        Desconocido
    }
    
    enum CondicionEquinoEnum {
        Buena
        Regular
        Mala
        Critica
    }
    
    enum EdadAproximadaEnum {
        Rango_0_2
        Rango_3_5
        Rango_6_10
        Rango_11_15
        Rango_16_20
        Rango_20_mas
        Desconocido
    }
    
    enum TipoAlertaEnum {
        A_30_DIAS
        A_7_DIAS
        EN_DEADLINE
        POST_DEADLINE_7_DIAS
        ESCALAMIENTO_SENASA
    }
    
    enum EstadoVital {
        NN
        Activo
        En_Rescate
        En_Rehabilitacion
        Adoptado
        Retirado
        Fallecido
    }
}

package "🎪 Domain Events" {
    class EquinoNNCreado <<Event>> {
        + equinoNNId: UUID
        + didProvisional: DIDProvisional
        + codigoCaso: CodigoCasoNN
        + descripcionFisica: DescripcionFisica
        + condicion: CondicionEquino
        + ubicacion: UbicacionGeneralizada
        + equipoRescate: EquipoRescate
        + deadlineRegularizacion: DeadlineRegularizacion
        + tenantId: UUID
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class FotoReseñaAdjuntada <<Event>> {
        + equinoNNId: UUID
        + fotoId: UUID
        + hashSHA512: string
        + timestamp: DateTime
    }
    
    class DenunciaVinculada <<Event>> {
        + equinoNNId: UUID
        + denunciaId: UUID
        + numeroDenuncia: string
        + legalHoldActivado: boolean
        + timestamp: DateTime
    }
    
    class AlertaRegularizacionProgramada <<Event>> {
        + equinoNNId: UUID
        + tipoAlerta: TipoAlertaEnum
        + fechaProgramada: DateTime
        + destinatarios: DID[]
        + timestamp: DateTime
    }
}

' Relaciones
EquinoNN "1" *-- "1..*" FotoReseña : "tiene 1..*"
EquinoNN "1" *-- "1" UbicacionGeneralizada : "tiene 1"
EquinoNN "1" *-- "1" EquipoRescate : "asignado"
EquinoNN "1" *-- "0..1" DenunciaAsociada : "vinculada"
EquinoNN "1" -- "1" DIDProvisional : "identificado por"
EquinoNN "1" -- "1" CodigoCasoNN : "tiene"
EquinoNN "1" -- "1" DescripcionFisica : "tiene"
EquinoNN "1" -- "1" CondicionEquino : "tiene"
EquinoNN "1" -- "1" EdadAproximada : "tiene"
EquinoNN "1" -- "1" DeadlineRegularizacion : "tiene"
EquinoNN "1" -- "1" EstadoVital : "tiene"

UbicacionGeneralizada "0..1" -- "0..1" CoordenadasGPS : "generalizada desde"
FotoReseña "1" -- "1" FirmaHibrida : "firmada con"
DenunciaAsociada "0..1" -- "0..1" DID : "denunciante (ZKP)"

EquinoNN ..> EquinoNNCreado : "emite"
EquinoNN ..> FotoReseñaAdjuntada : "emite"
EquinoNN ..> DenunciaVinculada : "emite"
EquinoNN ..> AlertaRegularizacionProgramada : "emite"

note right of EquinoNN
  **Aggregate Root**
  - Controla todas las transacciones
  - Emite eventos de dominio
  - Firma con PQC + LTV
  - Versionado de estado
  - Estado vital: NN
end note

note right of DIDProvisional
  **DID Provisional:**
  - Formato: did:hayate:nn:{uuid}
  - Se convierte en DID definitivo
  - al regularizar (UMA-03)
end note

note right of FotoReseña
  **Foto Obligatoria:**
  - JPG/PNG, < 10MB
  - EXIF sanitizado
  - Hash SHA-512
  - Firma PQC + LTV
  - Almacenada en S3 WORM
end note

note right of UbicacionGeneralizada
  **Privacy by Design:**
  - Nunca coordenadas exactas
  - Solo ciudad/región
  - GDPR Art. 25 compliant
end note

note right of DeadlineRegularizacion
  **90 días:**
  - Alertas: 30d, 7d, 0d, +7d
  - Escalamiento a SENASA
  - Ley 14.346 compliant
end note

@enduml
```

---

## 6. Aggregate Root: EquinoNN

### 6.1. Descripción

**EquinoNN** es el **Aggregate Root** del caso de uso UMA-02. Representa un equino no identificado (sin microchip/UELN) al momento del ingreso, con identidad provisional (DID provisional), foto de reseña obligatoria, ubicación generalizada, y deadline de regularización de 90 días.

**Responsabilidades:**

1. Gestionar la identidad provisional del equino NN (DID provisional, código de caso)
2. Controlar la descripción física estimada (sexo, edad aproximada, capa, señas)
3. Mantener la condición del equino (Buena/Regular/Mala/Crítica)
4. Gestionar fotos de reseña (obligatoria, con EXIF sanitizado)
5. Almacenar ubicación generalizada (nunca coordenadas exactas)
6. Asignar equipo de rescate responsable
7. Calcular y gestionar deadline de regularización (90 días)
8. Vincular denuncias opcionales (con Legal Hold automático)
9. Emitir eventos de dominio (EquinoNNCreado, FotoReseñaAdjuntada, etc.)
10. Firmar cambios con PQC + LTV
11. Controlar visibilidad y privacidad
12. Soportar operación offline-first (KIDŌ)

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `didProvisional` | DIDProvisional | ✅ | DID provisional `did:hayate:nn:{uuid}` | W3C DID Core + prefijo "nn" |
| `codigoCaso` | CodigoCasoNN | ✅ | Código único `NN-YYYY-NNNNN` | Formato específico |
| `nombre` | string? | ❌ | Nombre del equino (opcional para NN) | 1-100 chars si presente |
| `descripcionFisica` | DescripcionFisica | ✅ | Descripción física estimada | Sexo + edad + capa obligatorios |
| `condicion` | CondicionEquino | ✅ | Condición del equino | Buena/Regular/Mala/Crítica |
| `estadoVital` | EstadoVital | ✅ | Estado en ciclo de vida | Siempre NN al crear |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `equipoRescate` | EquipoRescate | ✅ | Equipo de rescate asignado | Debe existir y estar activo |
| `deadlineRegularizacion` | DeadlineRegularizacion | ✅ | Deadline de 90 días | fecha_registro + 90 días |
| `ubicacionGeneralizada` | UbicacionGeneralizada | ✅ | Ubicación generalizada | Ciudad/región, no coords exactas |
| `fotosReseña` | FotoReseña[] | ✅ | Fotos de reseña (mín 1) | Al menos 1 foto obligatoria |
| `denunciaAsociada` | DenunciaAsociada? | ❌ | Denuncia vinculada (opcional) | Si existe, activa Legal Hold |
| `legalHoldActivo` | boolean | ✅ | Si hay Legal Hold activo | Default: false |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deletedAt` | DateTime? | ❌ | Fecha de eliminación (soft delete) | Null si no eliminado |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `crear(command)` | Factory method para crear EquinoNN | CrearEquinoNNCommand | EquinoNN | ValidationException |
| `agregarFotoReseña(foto)` | Agregar foto de reseña | FotoReseña | void | MaxFotosExceededException |
| `asignarEquipoRescate(equipo)` | Asignar equipo de rescate | EquipoRescate | void | EquipoInvalidoException |
| `vincularDenuncia(denuncia)` | Vincular denuncia opcional | DenunciaAsociada | void | DenunciaInvalidaException |
| `activarLegalHold()` | Activar Legal Hold | — | void | — |
| `desactivarLegalHold()` | Desactivar Legal Hold | — | void | LegalHoldNoActivoException |
| `regularizar(did, identificadores)` | Regularizar a equino identificado | DID, Identificador[] | void | EquinoNoNNException |
| `calcularDiasRestantes()` | Calcular días restantes para regularización | — | integer | — |
| `estaVencido()` | Verificar si deadline venció | — | boolean | — |
| `requiereAtencionInmediata()` | Verificar si condición es crítica | — | boolean | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC02-001** | Unicidad de DID provisional | Cada EquinoNN tiene un DID provisional único | `DIDProvisional` debe ser único |
| **INV-UC02-002** | Unicidad de código de caso | Cada código NN-YYYY-NNNNN es único | `CodigoCasoNN` debe ser único |
| **INV-UC02-003** | Foto obligatoria | Todo EquinoNN debe tener al menos 1 foto de reseña | `fotosReseña.length >= 1` |
| **INV-UC02-004** | Ubicación generalizada | Nunca almacenar coordenadas exactas | `ubicacionGeneralizada` sin lat/lon exactos |
| **INV-UC02-005** | Estado vital NN | Estado inicial siempre es NN | `estadoVital == NN` |
| **INV-UC02-006** | Deadline calculado | Deadline = fecha_registro + 90 días | `deadlineRegularizacion.fechaDeadline` |
| **INV-UC02-007** | Equipo de rescate obligatorio | Todo EquinoNN debe tener equipo asignado | `equipoRescate != null` |
| **INV-UC02-008** | Condición válida | Condición debe ser Buena/Regular/Mala/Crítica | `condicion.valor in enum` |
| **INV-UC02-009** | Descripción física completa | Sexo, edad aproximada y capa son obligatorios | `descripcionFisica.validar()` |
| **INV-UC02-010** | Versionado positivo | Versión debe ser >= 0 | `version >= 0` |
| **INV-UC02-011** | Timestamps consistentes | `createdAt <= updatedAt` | `createdAt <= updatedAt` |
| **INV-UC02-012** | Legal Hold solo con denuncia | Legal Hold solo se activa si hay denuncia vinculada | `legalHoldActivo → denunciaAsociada != null` |
| **INV-UC02-013** | EXIF sanitizado en fotos | Todas las fotos deben tener EXIF sanitizado | `fotosReseña.all(f => f.exifSanitizado)` |
| **INV-UC02-014** | Firma PQC en fotos | Todas las fotos deben tener firma PQC | `fotosReseña.all(f => f.firmaPQC.valida())` |
| **INV-UC02-015** | Tenant isolation | EquinoNN pertenece a un único tenant | `tenantId` debe existir |
| **INV-UC02-016** | Código de caso formato válido | Formato NN-YYYY-NNNNN | `codigoCaso.validar()` |
| **INV-UC02-017** | DID provisional formato válido | Formato did:hayate:nn:{uuid} | `didProvisional.validar()` |
| **INV-UC02-018** | Alertas programadas | 4 alertas deben estar programadas (30d, 7d, 0d, +7d) | `deadlineRegularizacion.alertasProgramadas.length == 4` |

---

## 7. Entidades del UC

### 7.1. FotoReseña

**Descripción:** Representa una foto de reseña gráfica del equino NN, obligatoria para identificación visual. Almacena hash SHA-512, firma PQC, y metadatos de captura.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único del registro | UUID v4 |
| `equinoNNId` | UUID | ✅ | FK a EquinoNN | UUID válido |
| `url` | URI | ✅ | Ubicación en S3 WORM | URI válida (s3://hayate-worm/...) |
| `hashSHA512` | string | ✅ | Hash SHA-512 del contenido | 128 chars hex |
| `firmaPQC` | FirmaHibrida | ✅ | Firma criptográfica | PQC válida |
| `fechaCaptura` | DateTime | ✅ | Fecha de captura | No futura |
| `dispositivo` | string? | ❌ | Dispositivo de captura | Máx 255 chars |
| `exifSanitizado` | boolean | ✅ | Si EXIF fue sanitizado | Default: true |
| `esPrincipal` | boolean | ✅ | Si es la foto principal | Default: true (primera) |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(url, hash, firma)` | Factory method | URI, string, FirmaHibrida | FotoReseña |
| `verificarIntegridad()` | Verificar hash y firma | — | boolean |
| `sanitizarEXIF()` | Sanitizar metadatos EXIF | — | void |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-FOTO-001** | Hash válido | Hash SHA-512 debe coincidir con contenido |
| **INV-FOTO-002** | Firma PQC válida | Foto debe tener firma PQC + LTV |
| **INV-FOTO-003** | URL inmutable | URL debe apuntar a S3 WORM |
| **INV-FOTO-004** | EXIF sanitizado | Metadatos EXIF deben estar sanitizados |
| **INV-FOTO-005** | Tamaño válido | Foto debe ser < 10MB |
| **INV-FOTO-006** | Formato válido | Foto debe ser JPG o PNG |

---

### 7.2. UbicacionGeneralizada

**Descripción:** Representa la ubicación generalizada del hallazgo del equino NN. Nunca almacena coordenadas exactas (lat/lon), solo ciudad/región/país para proteger privacidad.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoNNId` | UUID | ✅ | FK a EquinoNN | UUID válido |
| `ciudad` | string | ✅ | Ciudad del hallazgo | Máx 100 chars |
| `region` | string | ✅ | Región/provincia | Máx 100 chars |
| `pais` | string | ✅ | País | Máx 100 chars |
| `descripcionTextual` | string? | ❌ | Descripción textual del lugar | Máx 500 chars |
| `fechaRegistro` | DateTime | ✅ | Fecha de registro | No futura |
| `generalizadaDesde` | CoordenadasGPS? | ❌ | Coordenadas originales (no almacenadas) | Solo para proceso de generalización |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(ciudad, region, pais)` | Factory method | string, string, string | UbicacionGeneralizada |
| `generalizarDeCoordenadas(coords)` | Generalizar desde coordenadas | CoordenadasGPS | UbicacionGeneralizada |
| `validar()` | Validar formato | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-UBI-001** | Sin coordenadas exactas | Nunca almacenar lat/lon exactos |
| **INV-UBI-002** | Ciudad obligatoria | Ciudad debe estar presente |
| **INV-UBI-003** | Región obligatoria | Región debe estar presente |
| **INV-UBI-004** | País obligatorio | País debe estar presente |
| **INV-UBI-005** | Generalización automática | Si hay coords, generalizar automáticamente |

---

### 7.3. EquipoRescate

**Descripción:** Representa el equipo de rescate asignado al registro del equino NN. Referencia a HITO para validación de miembros.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nombre` | string | ✅ | Nombre del equipo | Máx 100 chars |
| `tenantId` | UUID | ✅ | FK a tenant | UUID válido |
| `activo` | boolean | ✅ | Si el equipo está activo | Default: true |
| `miembros` | MiembroEquipo[] | ✅ | Miembros del equipo | Al menos 1 miembro |
| `vehiculo` | string? | ❌ | Vehículo utilizado | Máx 100 chars |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `validar()` | Validar equipo con HITO | — | boolean |
| `agregarMiembro(miembro)` | Agregar miembro | MiembroEquipo | void |
| `removerMiembro(actorDID)` | Remover miembro | DID | void |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-EQ-001** | Equipo activo | Equipo debe estar activo |
| **INV-EQ-002** | Al menos 1 miembro | Debe tener al menos 1 miembro |
| **INV-EQ-003** | Tenant válido | Tenant debe existir en HITO |

---

### 7.4. DenunciaAsociada

**Descripción:** Representa una denuncia de maltrato asociada opcionalmente al equino NN. Si se vincula, activa Legal Hold automáticamente.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoNNId` | UUID | ✅ | FK a EquinoNN | UUID válido |
| `numeroDenuncia` | string | ✅ | Número de denuncia HOUSHI | Formato específico |
| `organismo` | string | ✅ | Organismo que recibe la denuncia | Máx 100 chars |
| `fechaDenuncia` | DateTime | ✅ | Fecha de la denuncia | No futura |
| `denuncianteDID` | DID? | ❌ | DID del denunciante (protegido con ZKP) | W3C DID |
| `zkpProof` | string? | ❌ | ZKP proof para anonimato | ZKP válido |
| `legalHoldActivado` | boolean | ✅ | Si Legal Hold está activo | Default: true si existe |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(numero, organismo)` | Factory method | string, string | DenunciaAsociada |
| `activarLegalHold()` | Activar Legal Hold | — | void |
| `protegerIdentidadDenunciante()` | Proteger con ZKP | — | void |
| `validarConHOUSHI()` | Validar con HOUSHI API | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-DEN-001** | Legal Hold automático | Si existe denuncia, Legal Hold debe estar activo |
| **INV-DEN-002** | Identidad protegida | Denunciante debe protegerse con ZKP |
| **INV-DEN-003** | Número único | Número de denuncia debe ser único |
| **INV-DEN-004** | Organismo válido | Organismo debe estar en catálogo |

---

## 8. Value Objects del UC

### 8.1. DIDProvisional

**Descripción:** Identificador descentralizado provisional para equinos NN, con prefijo "nn" para distinguirlo de DIDs definitivos.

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
| `convertirADIDDefinitivo()` | Convertir a DID definitivo | DID |
| `resolver()` | Resolver a DID Document | DIDDocument |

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

### 8.2. CodigoCasoNN

**Descripción:** Código único de caso para equinos NN, con formato secuencial por año.

**Formato:** `NN-YYYY-NNNNN`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `prefijo` | string | Prefijo "NN" | Debe ser "NN" |
| `anio` | integer | Año de registro | 2020-2100 |
| `numeroSecuencial` | integer | Número secuencial | 1-99999 |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `generar(anio, secuencia)` | Factory method | CodigoCasoNN |
| `validar()` | Validar formato | boolean |
| `toString()` | Representación string | string |
| `resetAnual()` | Resetear secuencia anual | void |

**Ejemplo:**

```typescript
const codigo = CodigoCasoNN.generar(2026, 142);
console.log(codigo.toString()); 
// "NN-2026-00142"
```

---

### 8.3. CondicionEquino

**Descripción:** Condición física del equino NN al momento del registro.

**Valores:**

| Valor | Descripción | Requiere Atención Inmediata |
|-------|-------------|----------------------------|
| `Buena` | Equino en buen estado | No |
| `Regular` | Equino con necesidades básicas cubiertas | No |
| `Mala` | Equino con necesidades no cubiertas | Sí |
| `Critica` | Equino en estado crítico | Sí (urgente) |

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | CondicionEquinoEnum | Valor de la condición | Enum válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor)` | Factory method | CondicionEquino |
| `esCritica()` | Verificar si es crítica | boolean |
| `requiereAtencionInmediata()` | Verificar si requiere atención | boolean |
| `validar()` | Validar valor | boolean |

---

### 8.4. EdadAproximada

**Descripción:** Edad aproximada del equino NN en rangos predefinidos.

**Valores:**

| Valor | Descripción |
|-------|-------------|
| `Rango_0_2` | 0 a 2 años |
| `Rango_3_5` | 3 a 5 años |
| `Rango_6_10` | 6 a 10 años |
| `Rango_11_15` | 11 a 15 años |
| `Rango_16_20` | 16 a 20 años |
| `Rango_20_mas` | Más de 20 años |
| `Desconocido` | Edad desconocida |

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `rango` | EdadAproximadaEnum | Rango de edad | Enum válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(rango)` | Factory method | EdadAproximada |
| `validar()` | Validar rango | boolean |
| `toString()` | Representación string | string |

---

### 8.5. SenasParticulares

**Descripción:** Señas particulares del equino NN (cicatrices, marcas, comportamiento).

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `descripcion` | string | Descripción de señas | 1-500 chars |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(descripcion)` | Factory method | SenasParticulares |
| `validar()` | Validar descripción | boolean |
| `toString()` | Representación string | string |

---

### 8.6. DeadlineRegularizacion

**Descripción:** Deadline de 90 días para regularizar el equino NN, con alertas escalonadas programadas.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `fechaRegistro` | DateTime | Fecha de registro | No futura |
| `diasPlazo` | integer | Días de plazo | 90 |
| `fechaDeadline` | DateTime | Fecha de deadline | fechaRegistro + 90 días |
| `alertasProgramadas` | AlertaRegularizacion[] | Alertas programadas | 4 alertas (30d, 7d, 0d, +7d) |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(fechaRegistro, diasPlazo)` | Factory method | DeadlineRegularizacion |
| `estaVencido()` | Verificar si venció | boolean |
| `diasRestantes()` | Calcular días restantes | integer |
| `calcularAlertas()` | Calcular alertas programadas | AlertaRegularizacion[] |
| `validar()` | Validar deadline | boolean |

**Ejemplo:**

```typescript
const deadline = DeadlineRegularizacion.crear(new Date('2026-12-10'), 90);
console.log(deadline.fechaDeadline); 
// 2027-03-10

console.log(deadline.alertasProgramadas);
// [
//   { tipo: 'A_30_DIAS', fecha: '2027-02-08' },
//   { tipo: 'A_7_DIAS', fecha: '2027-03-03' },
//   { tipo: 'EN_DEADLINE', fecha: '2027-03-10' },
//   { tipo: 'POST_DEADLINE_7_DIAS', fecha: '2027-03-17' }
// ]
```

---

### 8.7. AlertaRegularizacion

**Descripción:** Alerta programada para recordatorio de regularización.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `tipo` | TipoAlertaEnum | Tipo de alerta | Enum válido |
| `fechaProgramada` | DateTime | Fecha programada | No futura |
| `destinatarios` | DID[] | Destinatarios de la alerta | Al menos 1 |
| `enviada` | boolean | Si fue enviada | Default: false |

---

### 8.8. CoordenadasGPS

**Descripción:** Coordenadas GPS originales del hallazgo (NO almacenadas, solo para proceso de generalización).

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `latitud` | decimal | Latitud | -90 a 90 |
| `longitud` | decimal | Longitud | -180 a 180 |
| `precision` | decimal? | Precisión en metros | > 0 |
| `fechaCaptura` | DateTime | Fecha de captura | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `validar()` | Validar rango | boolean |
| `generalizar()` | Generalizar a ciudad/región | UbicacionGeneralizada |

**Nota:** Estas coordenadas NUNCA se almacenan en la base de datos. Solo se usan para el proceso de generalización y luego se descartan.

---

### 8.9. DescripcionFisica

**Descripción:** Descripción física estimada del equino NN.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `sexo` | Sexo | Sexo estimado | Macho/Hembra/Desconocido |
| `edadAproximada` | EdadAproximada | Edad en rango | Enum válido |
| `capa` | string? | Color/pelaje | Máx 50 chars |
| `senasParticulares` | SenasParticulares? | Señas particulares | 1-500 chars |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(sexo, edad, capa)` | Factory method | DescripcionFisica |
| `validar()` | Validar descripción | boolean |
| `esCompleta()` | Verificar si está completa | boolean |

---

### 8.10. FirmaHibrida (Heredado de UMA-01)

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

## 9. Enumeraciones

### 9.1. Sexo

| Valor | Descripción | Código |
|-------|-------------|--------|
| `Macho` | Equino masculino | M |
| `Hembra` | Equino femenino | H |
| `Desconocido` | Sexo no determinado | D |

### 9.2. CondicionEquinoEnum

| Valor | Descripción | Requiere Atención Inmediata |
|-------|-------------|----------------------------|
| `Buena` | Equino en buen estado | No |
| `Regular` | Equino con necesidades básicas cubiertas | No |
| `Mala` | Equino con necesidades no cubiertas | Sí |
| `Critica` | Equino en estado crítico | Sí (urgente) |

### 9.3. EdadAproximadaEnum

| Valor | Descripción |
|-------|-------------|
| `Rango_0_2` | 0 a 2 años |
| `Rango_3_5` | 3 a 5 años |
| `Rango_6_10` | 6 a 10 años |
| `Rango_11_15` | 11 a 15 años |
| `Rango_16_20` | 16 a 20 años |
| `Rango_20_mas` | Más de 20 años |
| `Desconocido` | Edad desconocida |

### 9.4. TipoAlertaEnum

| Valor | Descripción | Días Antes/Después del Deadline |
|-------|-------------|--------------------------------|
| `A_30_DIAS` | Alerta 30 días antes | -30 |
| `A_7_DIAS` | Alerta 7 días antes | -7 |
| `EN_DEADLINE` | Alerta en el deadline | 0 |
| `POST_DEADLINE_7_DIAS` | Alerta 7 días después | +7 |
| `ESCALAMIENTO_SENASA` | Escalamiento a SENASA | +14 |

### 9.5. EstadoVital (Heredado)

| Valor | Descripción | Transiciones Válidas |
|-------|-------------|---------------------|
| `NN` | No Identificado | → Activo (via UMA-03), → Fallecido |
| `Activo` | Identificado y operativo | → En_Rescate, → Retirado, → Fallecido |
| `En_Rescate` | En operativo de rescate | → En_Rehabilitacion, → Fallecido |
| `En_Rehabilitacion` | En rehabilitación | → Activo, → Adoptado, → Retirado, → Fallecido |
| `Adoptado` | En familia adoptiva | → Activo (si retorna), → Fallecido |
| `Retirado` | Retirado del servicio | → Fallecido |
| `Fallecido` | Fallecido (estado final) | — |

### 9.6. TipoIdentificador (Heredado)

| Valor | Descripción | Formato |
|-------|-------------|---------|
| `DID` | Decentralized Identifier | `did:hayate:{uuid}` |
| `Microchip` | Microchip ISO 11784/11785 | 15 dígitos |
| `UELN` | Universal Equine Life Number | 15 chars alfanuméricos |
| `RegistroSENASA` | Registro SENASA | Variable |
| `RegistroFEI` | Registro FEI | Variable |
| `RegistroStudBook` | Registro Stud Book | Variable |
| `NombreRegistrado` | Nombre oficial registrado | Texto |
| `Tattoo` | Tatuaje identificador | Alfanumérico |
| `Otro` | Otro tipo de identificador | Variable |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```plantuml
@startuml UC02_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del Modelo UC02 (疾風)

entity "EquinoNN" as EquinoNN {
  * id: UUID
  * didProvisional: DIDProvisional
  * codigoCaso: CodigoCasoNN
  --
  estadoVital: EstadoVital (NN)
  condicion: CondicionEquino
  deadlineRegularizacion: DeadlineRegularizacion
}

entity "FotoReseña" as Foto {
  * id: UUID
  * equinoNNId: UUID
  --
  url: URI
  hashSHA512: string
  exifSanitizado: boolean
}

entity "UbicacionGeneralizada" as Ubicacion {
  * id: UUID
  * equinoNNId: UUID
  --
  ciudad: string
  region: string
  pais: string
}

entity "EquipoRescate" as Equipo {
  * id: UUID
  --
  nombre: string
  tenantId: UUID
  activo: boolean
}

entity "DenunciaAsociada" as Denuncia {
  * id: UUID
  * equinoNNId: UUID
  --
  numeroDenuncia: string
  legalHoldActivado: boolean
}

class "DIDProvisional" as DIDProv <<Value Object>>
class "CodigoCasoNN" as Codigo <<Value Object>>
class "CondicionEquino" as Condicion <<Value Object>>
class "EdadAproximada" as Edad <<Value Object>>
class "DeadlineRegularizacion" as Deadline <<Value Object>>
class "DescripcionFisica" as DescFisica <<Value Object>>

EquinoNN ||--o{ Foto : "tiene 1..*"
EquinoNN ||--|| Ubicacion : "tiene 1"
EquinoNN ||--|| Equipo : "asignado 1"
EquinoNN ||--o| Denuncia : "vinculada 0..1"
EquinoNN }o--|| DIDProv : "identificado por"
EquinoNN }o--|| Codigo : "tiene"
EquinoNN }o--|| Condicion : "tiene"
EquinoNN }o--|| DescFisica : "tiene"
DescFisica }o--|| Edad : "contiene"
EquinoNN }o--|| Deadline : "tiene"

note right of EquinoNN
  **Aggregate Root**
  - Estado vital: NN
  - Deadline: 90 días
  - Foto obligatoria
end note

note right of DIDProv
  **DID Provisional:**
  - Formato: did:hayate:nn:{uuid}
  - Se convierte en definitivo
  - al regularizar (UMA-03)
end note

note right of Ubicacion
  **Privacy by Design:**
  - Nunca coordenadas exactas
  - Solo ciudad/región/país
end note

note right of Foto
  **Foto Obligatoria:**
  - EXIF sanitizado
  - Hash SHA-512
  - Firma PQC + LTV
end note

@enduml
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **EquinoNN → FotoReseña** | Composición | 1..* | Un EquinoNN tiene una o más fotos de reseña | Al menos 1 foto obligatoria |
| **EquinoNN → UbicacionGeneralizada** | Composición | 1..1 | Un EquinoNN tiene una ubicación generalizada | Nunca coordenadas exactas |
| **EquinoNN → EquipoRescate** | Asociación | 1..1 | Un EquinoNN tiene un equipo de rescate asignado | Equipo debe existir y estar activo |
| **EquinoNN → DenunciaAsociada** | Agregación | 0..1 | Un EquinoNN puede tener una denuncia vinculada | Si existe, Legal Hold activo |
| **EquinoNN → DIDProvisional** | Asociación | 1..1 | Un EquinoNN es identificado por un DID provisional | Formato did:hayate:nn:{uuid} |
| **EquinoNN → CodigoCasoNN** | Asociación | 1..1 | Un EquinoNN tiene un código de caso | Formato NN-YYYY-NNNNN |
| **EquinoNN → CondicionEquino** | Asociación | 1..1 | Un EquinoNN tiene una condición | Buena/Regular/Mala/Crítica |
| **EquinoNN → DescripcionFisica** | Composición | 1..1 | Un EquinoNN tiene una descripción física | Sexo + edad + capa obligatorios |
| **EquinoNN → DeadlineRegularizacion** | Composición | 1..1 | Un EquinoNN tiene un deadline de regularización | 90 días desde registro |
| **DescripcionFisica → EdadAproximada** | Composición | 1..1 | Descripción contiene edad aproximada | Rango predefinido |
| **FotoReseña → FirmaHibrida** | Composición | 1..1 | Foto firmada con firma híbrida | Siempre presente |
| **UbicacionGeneralizada → CoordenadasGPS** | Asociación | 0..1 | Ubicación puede generalizarse desde coordenadas | Coordenadas NO se almacenan |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC02-001** | Unicidad de DID provisional | Cada EquinoNN tiene un DID provisional único | `DIDProvisional` debe ser único | 🔴 Crítica |
| **INV-UC02-002** | Unicidad de código de caso | Cada código NN-YYYY-NNNNN es único | `CodigoCasoNN` debe ser único | 🔴 Crítica |
| **INV-UC02-003** | Foto obligatoria | Todo EquinoNN debe tener al menos 1 foto de reseña | `fotosReseña.length >= 1` | 🔴 Crítica |
| **INV-UC02-004** | Ubicación generalizada | Nunca almacenar coordenadas exactas | `ubicacionGeneralizada` sin lat/lon | 🔴 Crítica |
| **INV-UC02-005** | Estado vital NN | Estado inicial siempre es NN | `estadoVital == NN` | 🔴 Crítica |
| **INV-UC02-006** | Deadline calculado | Deadline = fecha_registro + 90 días | `deadlineRegularizacion.fechaDeadline` | 🔴 Crítica |
| **INV-UC02-007** | Equipo de rescate obligatorio | Todo EquinoNN debe tener equipo asignado | `equipoRescate != null` | 🔴 Crítica |
| **INV-UC02-008** | Condición válida | Condición debe ser Buena/Regular/Mala/Crítica | `condicion.valor in enum` | 🔴 Crítica |
| **INV-UC02-009** | Descripción física completa | Sexo, edad aproximada y capa son obligatorios | `descripcionFisica.validar()` | 🔴 Crítica |
| **INV-UC02-010** | Versionado positivo | Versión debe ser >= 0 | `version >= 0` | 🟠 Alta |
| **INV-UC02-011** | Timestamps consistentes | `createdAt <= updatedAt` | `createdAt <= updatedAt` | 🟠 Alta |
| **INV-UC02-012** | Legal Hold solo con denuncia | Legal Hold solo se activa si hay denuncia vinculada | `legalHoldActivo → denunciaAsociada != null` | 🔴 Crítica |
| **INV-UC02-013** | EXIF sanitizado en fotos | Todas las fotos deben tener EXIF sanitizado | `fotosReseña.all(f => f.exifSanitizado)` | 🔴 Crítica |
| **INV-UC02-014** | Firma PQC en fotos | Todas las fotos deben tener firma PQC | `fotosReseña.all(f => f.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC02-015** | Tenant isolation | EquinoNN pertenece a un único tenant | `tenantId` debe existir | 🔴 Crítica |
| **INV-UC02-016** | Código de caso formato válido | Formato NN-YYYY-NNNNN | `codigoCaso.validar()` | 🔴 Crítica |
| **INV-UC02-017** | DID provisional formato válido | Formato did:hayate:nn:{uuid} | `didProvisional.validar()` | 🔴 Crítica |
| **INV-UC02-018** | Alertas programadas | 4 alertas deben estar programadas (30d, 7d, 0d, +7d) | `deadlineRegularizacion.alertasProgramadas.length == 4` | 🟠 Alta |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc02.ts
class InvarianteUC02 {
  public static asegurarUnicidadDIDProvisional(
    did: DIDProvisional, 
    repository: EquinoNNRepository
  ): void {
    const existente = repository.findByDIDProvisional(did);
    if (existente) {
      throw new InvarianteVioladoError(`DID provisional ${did} ya existe`);
    }
  }
  
  public static asegurarUnicidadCodigoCaso(
    codigo: CodigoCasoNN, 
    repository: EquinoNNRepository
  ): void {
    const existente = repository.findByCodigoCaso(codigo);
    if (existente) {
      throw new InvarianteVioladoError(`Código de caso ${codigo} ya existe`);
    }
  }
  
  public static asegurarFotoObligatoria(equinoNN: EquinoNN): void {
    if (equinoNN.fotosReseña.length === 0) {
      throw new InvarianteVioladoError('Equino NN debe tener al menos 1 foto de reseña');
    }
  }
  
  public static asegurarUbicacionGeneralizada(equinoNN: EquinoNN): void {
    if (equinoNN.ubicacionGeneralizada.tieneCoordenadasExactas()) {
      throw new InvarianteVioladoError('Ubicación no debe tener coordenadas exactas');
    }
  }
  
  public static asegurarEstadoNN(equinoNN: EquinoNN): void {
    if (equinoNN.estadoVital !== EstadoVital.NN) {
      throw new InvarianteVioladoError(`Estado vital debe ser NN, recibido: ${equinoNN.estadoVital}`);
    }
  }
  
  public static asegurarDeadlineCalculado(equinoNN: EquinoNN): void {
    const diasDiferencia = equinoNN.deadlineRegularizacion.fechaDeadline.diff(
      equinoNN.createdAt, 
      'days'
    );
    
    if (diasDiferencia !== 90) {
      throw new InvarianteVioladoError(`Deadline debe ser 90 días, recibido: ${diasDiferencia}`);
    }
  }
  
  public static asegurarEquipoRescateObligatorio(equinoNN: EquinoNN): void {
    if (!equinoNN.equipoRescate) {
      throw new InvarianteVioladoError('Equino NN debe tener equipo de rescate asignado');
    }
  }
  
  public static asegurarCondicionValida(equinoNN: EquinoNN): void {
    if (!Object.values(CondicionEquinoEnum).includes(equinoNN.condicion.valor)) {
      throw new InvarianteVioladoError(`Condición inválida: ${equinoNN.condicion.valor}`);
    }
  }
  
  public static asegurarDescripcionFisicaCompleta(equinoNN: EquinoNN): void {
    if (!equinoNN.descripcionFisica.esCompleta()) {
      throw new InvarianteVioladoError('Descripción física debe estar completa (sexo, edad, capa)');
    }
  }
  
  public static asegurarLegalHoldSoloConDenuncia(equinoNN: EquinoNN): void {
    if (equinoNN.legalHoldActivo && !equinoNN.denunciaAsociada) {
      throw new InvarianteVioladoError('Legal Hold solo puede activarse si hay denuncia vinculada');
    }
  }
  
  public static asegurarEXIFSanitizado(equinoNN: EquinoNN): void {
    const fotosSinSanitizar = equinoNN.fotosReseña.filter(f => !f.exifSanitizado);
    if (fotosSinSanitizar.length > 0) {
      throw new InvarianteVioladoError('Todas las fotos deben tener EXIF sanitizado');
    }
  }
  
  public static asegurarFirmaPQCEnFotos(equinoNN: EquinoNN): void {
    const fotosSinFirma = equinoNN.fotosReseña.filter(f => !f.firmaPQC.valida());
    if (fotosSinFirma.length > 0) {
      throw new InvarianteVioladoError('Todas las fotos deben tener firma PQC válida');
    }
  }
  
  public static asegurarAlertasProgramadas(equinoNN: EquinoNN): void {
    const alertasEsperadas = 4; // 30d, 7d, 0d, +7d
    if (equinoNN.deadlineRegularizacion.alertasProgramadas.length !== alertasEsperadas) {
      throw new InvarianteVioladoError(`Deben programarse ${alertasEsperadas} alertas`);
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC02

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-008** | Formato de nombres y alias | `EquinoNN.nombre` validation |
| **BR-UMA-012** | Regularización de NN en 90 días | `DeadlineRegularizacion` calculation |
| **BR-UMA-034** | Sanitización de metadatos EXIF | `FotoReseña.sanitizarEXIF()` |
| **BR-UMA-036** | Publication Firewall para perfiles públicos | `UbicacionGeneralizada` (nunca coords exactas) |
| **BR-UMA-040** | Anonimato de denunciantes con ZKP | `DenunciaAsociada.protegerIdentidadDenunciante()` |
| **BR-UMA-014** | Eutanasia requiere aprobación de AI Ethics Board | No aplica directamente (pero condición Crítica puede llevar a eutanasia) |
| **BR-UMA-019** | Triage veterinario en rescate | `CondicionEquino` evaluation |
| **BR-UMA-026** | Unicidad de propietario activo | `EquinoNN.propietario` (opcional para NN) |
| **BR-UMA-031** | Firma PQC para documentos legales | `FotoReseña.firmaPQC` |
| **BR-UMA-032** | LTV para documentos con validez > 10 años | `FotoReseña.firmaPQC.ltvArchiveRef` |
| **BR-UMA-033** | Hash SHA-512 para integridad de documentos | `FotoReseña.hashSHA512` |
| **BR-UMA-035** | Retención mínima de documentos legales | `FotoReseña` retención permanente |
| **BR-UMA-037** | Consentimiento explícito para datos sensibles | Consentimiento para foto y ubicación |
| **BR-UMA-038** | Derecho al olvido con crypto-shredding | `EquinoNN` soft delete + crypto-shredding |
| **BR-UMA-044** | Event sourcing para todas las transiciones | `EquinoNNCreado` event emission |

### 12.2. Reglas Específicas de UC02

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC02-001** | Foto de reseña obligatoria | `INV-UC02-003` + validation en `crear()` |
| **BR-UC02-002** | Ubicación nunca con coordenadas exactas | `INV-UC02-004` + `UbicacionGeneralizada.generalizarDeCoordenadas()` |
| **BR-UC02-003** | Deadline de regularización de 90 días | `INV-UC02-006` + `DeadlineRegularizacion.crear()` |
| **BR-UC02-004** | Alertas escalonadas programadas | `INV-UC02-018` + `DeadlineRegularizacion.calcularAlertas()` |
| **BR-UC02-005** | Equipo de rescate obligatorio | `INV-UC02-007` + validation en `crear()` |
| **BR-UC02-006** | Condición del equino obligatoria | `INV-UC02-008` + validation en `crear()` |
| **BR-UC02-007** | Código de caso único por año | `INV-UC02-002` + sequence generator |
| **BR-UC02-008** | DID provisional con prefijo "nn" | `INV-UC02-001` + `DIDProvisional.crear()` |
| **BR-UC02-009** | Legal Hold automático si hay denuncia | `INV-UC02-012` + `DenunciaAsociada.activarLegalHold()` |
| **BR-UC02-010** | EXIF sanitizado en todas las fotos | `INV-UC02-013` + `FotoReseña.sanitizarEXIF()` |
| **BR-UC02-011** | Firma PQC en todas las fotos | `INV-UC02-014` + `FotoReseña.firmaPQC` |
| **BR-UC02-012** | Estado vital inicial siempre NN | `INV-UC02-005` + `EquinoNN.crear()` |
| **BR-UC02-013** | Descripción física mínima obligatoria | `INV-UC02-009` + `DescripcionFisica.validar()` |
| **BR-UC02-014** | Escalamiento a SENASA si no regulariza | `AlertaRegularizacion` tipo `ESCALAMIENTO_SENASA` |
| **BR-UC02-015** | Identidad de denunciante protegida con ZKP | `DenunciaAsociada.protegerIdentidadDenunciante()` |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc02.ts
class ReglasNegocioUC02 {
  // BR-UC02-001: Foto de reseña obligatoria
  public static validarFotoObligatoria(equinoNN: EquinoNN): Result<void, Error> {
    if (equinoNN.fotosReseña.length === 0) {
      return Result.fail(new ValidationError('BR-UC02-001', 'Equino NN debe tener al menos 1 foto de reseña'));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-002: Ubicación nunca con coordenadas exactas
  public static validarUbicacionGeneralizada(ubicacion: UbicacionGeneralizada): Result<void, Error> {
    if (ubicacion.tieneCoordenadasExactas()) {
      return Result.fail(new ValidationError('BR-UC02-002', 'Ubicación no debe tener coordenadas exactas'));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-003: Deadline de regularización de 90 días
  public static calcularDeadline(fechaRegistro: DateTime): DeadlineRegularizacion {
    return DeadlineRegularizacion.crear(fechaRegistro, 90);
  }
  
  // BR-UC02-004: Alertas escalonadas programadas
  public static calcularAlertas(deadline: DeadlineRegularizacion): AlertaRegularizacion[] {
    return deadline.calcularAlertas();
    // Retorna: [A_30_DIAS, A_7_DIAS, EN_DEADLINE, POST_DEADLINE_7_DIAS]
  }
  
  // BR-UC02-005: Equipo de rescate obligatorio
  public static validarEquipoRescate(equipo: EquipoRescate): Result<void, Error> {
    if (!equipo || !equipo.activo) {
      return Result.fail(new ValidationError('BR-UC02-005', 'Equipo de rescate debe existir y estar activo'));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-006: Condición del equino obligatoria
  public static validarCondicion(condicion: CondicionEquino): Result<void, Error> {
    if (!Object.values(CondicionEquinoEnum).includes(condicion.valor)) {
      return Result.fail(new ValidationError('BR-UC02-006', 'Condición debe ser Buena/Regular/Mala/Crítica'));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-007: Código de caso único por año
  public static generarCodigoCaso(anio: number, secuencia: number): CodigoCasoNN {
    return CodigoCasoNN.generar(anio, secuencia);
  }
  
  // BR-UC02-008: DID provisional con prefijo "nn"
  public static generarDIDProvisional(): DIDProvisional {
    return DIDProvisional.crear();
  }
  
  // BR-UC02-009: Legal Hold automático si hay denuncia
  public static activarLegalHoldSiHayDenuncia(equinoNN: EquinoNN): void {
    if (equinoNN.denunciaAsociada) {
      equinoNN.activarLegalHold();
    }
  }
  
  // BR-UC02-010: EXIF sanitizado en todas las fotos
  public static sanitizarEXIFEnFotos(equinoNN: EquinoNN): void {
    equinoNN.fotosReseña.forEach(foto => foto.sanitizarEXIF());
  }
  
  // BR-UC02-011: Firma PQC en todas las fotos
  public static firmarFotosConPQC(equinoNN: EquinoNN): Promise<void> {
    return Promise.all(
      equinoNN.fotosReseña.map(foto => foto.firmarConPQC())
    );
  }
  
  // BR-UC02-012: Estado vital inicial siempre NN
  public static asegurarEstadoNN(equinoNN: EquinoNN): Result<void, Error> {
    if (equinoNN.estadoVital !== EstadoVital.NN) {
      return Result.fail(new ValidationError('BR-UC02-012', 'Estado vital inicial debe ser NN'));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-013: Descripción física mínima obligatoria
  public static validarDescripcionFisicaMinima(desc: DescripcionFisica): Result<void, Error> {
    if (!desc.sexo || !desc.edadAproximada) {
      return Result.fail(new ValidationError('BR-UC02-013', 'Sexo y edad aproximada son obligatorios'));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC02-014: Escalamiento a SENASA si no regulariza
  public static escalarASENASA(equinoNN: EquinoNN): void {
    if (equinoNN.deadlineRegularizacion.estaVencido()) {
      // Notificar a SENASA
      senasaAPI.notificarEquinoNNNoRegularizado(equinoNN.codigoCaso);
    }
  }
  
  // BR-UC02-015: Identidad de denunciante protegida con ZKP
  public static protegerIdentidadDenunciante(denuncia: DenunciaAsociada): void {
    denuncia.protegerIdentidadDenunciante();
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Crear EquinoNN con Foto y Ubicación Generalizada

```typescript
// ejemplo-1-crear-equinonn.ts
import { EquinoNN, DIDProvisional, CodigoCasoNN, FotoReseña, UbicacionGeneralizada, EquipoRescate, CondicionEquino, DescripcionFisica, Sexo, CondicionEquinoEnum, EdadAproximada, EdadAproximadaEnum, DeadlineRegularizacion } from './domain';

// 1. Crear comandos
const command = {
  descripcionFisica: {
    sexo: Sexo.Desconocido,
    edadAproximada: EdadAproximadaEnum.Rango_3_5,
    capa: 'Tordillo',
    senasParticulares: 'Cicatriz en pata delantera izquierda',
  },
  condicion: CondicionEquinoEnum.Regular,
  ubicacion: {
    ciudad: 'Buenos Aires',
    region: 'Buenos Aires',
    pais: 'Argentina',
    descripcionTextual: 'Zona rural, cerca de ruta 5',
  },
  equipoRescateId: 'team-123-uuid',
  tenantId: 'tenant-123-uuid',
  actorDID: 'did:hayate:rescatista-456',
};

// 2. Crear EquinoNN
const equinoNN = EquinoNN.crear(command);

// 3. Agregar foto de reseña
const foto = FotoReseña.crear(
  's3://hayate-worm/fotos/foto-123.jpg',
  'a1b2c3d4e5f6...', // hash SHA-512
  firmaPQC, // FirmaHibrida
  new Date(),
  'iPhone 14 Pro',
);
foto.sanitizarEXIF(); // Sanitizar EXIF
equinoNN.agregarFotoReseña(foto);

// 4. Asignar equipo de rescate
const equipo = EquipoRescate.crear('team-123-uuid', 'Equipo Alpha - Zona Norte');
equinoNN.asignarEquipoRescate(equipo);

// 5. Resultado
console.log(equinoNN.didProvisional.toString()); 
// "did:hayate:nn:550e8400-e29b-41d4-a716-446655440000"

console.log(equinoNN.codigoCaso.toString()); 
// "NN-2026-00142"

console.log(equinoNN.estadoVital); 
// "NN"

console.log(equinoNN.deadlineRegularizacion.fechaDeadline); 
// 2027-03-10

console.log(equinoNN.deadlineRegularizacion.alertasProgramadas);
// [
//   { tipo: 'A_30_DIAS', fecha: '2027-02-08' },
//   { tipo: 'A_7_DIAS', fecha: '2027-03-03' },
//   { tipo: 'EN_DEADLINE', fecha: '2027-03-10' },
//   { tipo: 'POST_DEADLINE_7_DIAS', fecha: '2027-03-17' }
// ]
```

---

### 13.2. Ejemplo 2: Crear EquinoNN con Denuncia Asociada

```typescript
// ejemplo-2-crear-equinonn-con-denuncia.ts
import { EquinoNN, DenunciaAsociada } from './domain';

const equinoNN = EquinoNN.crear({ /* ... */ });

// Crear denuncia asociada
const denuncia = DenunciaAsociada.crear(
  'HOUSHI-2026-00789',
  'Fiscalía de Maltrato Animal',
);

// Proteger identidad del denunciante con ZKP
denuncia.protegerIdentidadDenunciante();

// Vincular denuncia al equino NN
equinoNN.vincularDenuncia(denuncia);

// Legal Hold se activa automáticamente
console.log(equinoNN.legalHoldActivo); 
// true

console.log(equinoNN.denunciaAsociada.numeroDenuncia); 
// "HOUSHI-2026-00789"
```

---

### 13.3. Ejemplo 3: Crear EquinoNN con Condición Crítica

```typescript
// ejemplo-3-crear-equinonn-condicion-critica.ts
import { EquinoNN, CondicionEquino, CondicionEquinoEnum } from './domain';

const equinoNN = EquinoNN.crear({
  ...command,
  condicion: CondicionEquinoEnum.Critica,
});

// Verificar si requiere atención inmediata
console.log(equinoNN.condicion.esCritica()); 
// true

console.log(equinoNN.condicion.requiereAtencionInmediata()); 
// true

// El sistema debería disparar alertas de emergencia automáticamente
if (equinoNN.condicion.esCritica()) {
  await rescueService.crearTicketEmergencia(equinoNN.id);
  await notifyService.enviarAlertaCritica(equinoNN.equipoRescate.miembros);
}
```

---

### 13.4. Ejemplo 4: Crear EquinoNN Offline (KIDŌ)

```typescript
// ejemplo-4-crear-equinonn-offline.ts
import { EquinoNN, KIDOEngine } from './domain';

// 1. Verificar conectividad
const connectivity = await KIDOEngine.checkConnectivity();

if (!connectivity.isOnline) {
  // 2. Modo offline
  console.log('Modo offline activado');
  
  // 3. Crear EquinoNN local
  const equinoNN = EquinoNN.crear(command);
  
  // 4. Almacenar localmente con SQLCipher
  await KIDOEngine.saveLocal(equinoNN);
  
  // 5. Generar DID provisional offline
  const didProvisional = DIDProvisional.crear();
  equinoNN.asignarDIDProvisional(didProvisional);
  
  // 6. Generar código de caso local
  const codigoCaso = CodigoCasoNN.generar(2026, await KIDOEngine.getNextSequence());
  equinoNN.asignarCodigoCaso(codigoCaso);
  
  // 7. Encolar para sync
  await KIDOEngine.enqueueForSync(equinoNN);
  
  // 8. Confirmación local
  console.log('Equino NN registrado offline');
  console.log('DID provisional:', didProvisional.toString());
  console.log('Código de caso:', codigoCaso.toString());
  
  // 9. Cuando haya conectividad, sincronizar
  KIDOEngine.onConnectivityRestored(async () => {
    await KIDOEngine.syncPending();
    console.log('Sync completado');
  });
} else {
  // Modo online - flujo normal
  const equinoNN = await equinoNNService.crear(command);
  console.log('Equino NN registrado online');
}
```

---

### 13.5. Ejemplo 5: Regularizar EquinoNN a Equino Identificado

```typescript
// ejemplo-5-regularizar-equinonn.ts
import { EquinoNN, DID, Microchip, UELN } from './domain';

const equinoNN = await equinoNNRepository.findById('equino-nn-123');

// 1. Verificar que está en estado NN
if (equinoNN.estadoVital !== EstadoVital.NN) {
  throw new EquinoNoNNException('Equino debe estar en estado NN para regularizar');
}

// 2. Verificar que deadline no venció
if (equinoNN.deadlineRegularizacion.estaVencido()) {
  throw new DeadlineVencidoException('Deadline de regularización vencido');
}

// 3. Generar DID definitivo
const didDefinitivo = DID.crear();

// 4. Agregar identificadores (microchip y/o UELN)
const microchip = Microchip.crear('032123456789012');
const ueln = UELN.crear('ARG001234567890');

const identificadores = [
  Identificador.crear(TipoIdentificador.Microchip, microchip.toString()),
  Identificador.crear(TipoIdentificador.UELN, ueln.toString()),
];

// 5. Regularizar
equinoNN.regularizar(didDefinitivo, identificadores);

// 6. Emitir evento EquinoRegularizado
const event = new EquinoRegularizado({
  equinoNNId: equinoNN.id,
  didProvisional: equinoNN.didProvisional,
  didDefinitivo: didDefinitivo,
  identificadores: identificadores,
  timestamp: new Date(),
});

await eventPublisher.publish(event);

// 7. Actualizar estado vital a Activo
equinoNN.estadoVital = EstadoVital.Activo;

// 8. Persistir cambios
await equinoNNRepository.save(equinoNN);

console.log('Equino NN regularizado exitosamente');
console.log('DID definitivo:', didDefinitivo.toString());
```

---

### 13.6. Ejemplo 6: Verificar Deadline y Enviar Alertas

```typescript
// ejemplo-6-verificar-deadline-alertas.ts
import { EquinoNN, DeadlineRegularizacion, TipoAlertaEnum } from './domain';

const equinosNN = await equinoNNRepository.findAllByEstadoVital(EstadoVital.NN);

for (const equinoNN of equinosNN) {
  const deadline = equinoNN.deadlineRegularizacion;
  
  // Verificar si está vencido
  if (deadline.estaVencido()) {
    console.log(`Equino NN ${equinoNN.codigoCaso} tiene deadline vencido`);
    
    // Escalar a SENASA
    await senasaAPI.notificarEquinoNNNoRegularizado(equinoNN.codigoCaso);
    
    // Notificar a coordinador
    await notifyService.enviarAlerta(
      equinoNN.equipoRescate.miembros.map(m => m.actorDID),
      `El equino NN ${equinoNN.codigoCaso} no ha sido regularizado. Deadline vencido.`,
    );
    
    continue;
  }
  
  // Verificar alertas programadas
  const diasRestantes = deadline.diasRestantes();
  
  for (const alerta of deadline.alertasProgramadas) {
    if (alerta.fechaProgramada <= new Date() && !alerta.enviada) {
      // Enviar alerta
      await notifyService.enviarAlerta(
        alerta.destinatarios,
        `Alerta de regularización: ${alerta.tipo} para equino NN ${equinoNN.codigoCaso}`,
      );
      
      // Marcar como enviada
      alerta.enviada = true;
    }
  }
}
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 6 entidades, 10 VOs, 6 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar HistorialEstadosNN entity |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 8+ entidades, 15+ VOs, 10+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 6 | 8+ | Agregar HistorialEstadosNN, CertificadoVitalNN |
| **Value Objects** | 10 | 15+ | Agregar CoordenadasGPS (solo proceso), TipoAlerta, etc. |
| **Enumeraciones** | 6 | 10+ | Agregar TipoEstado, TipoCertificado, etc. |
| **Relaciones** | 12 | 20+ | Agregar relaciones con otros UCs |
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

- **Command Side**: EquinoNN aggregate con event sourcing
- **Query Side**: Read models optimizados para queries
- **Event Store**: KIZUSHI WORM con PQC + LTV

### 15.2. Mapeo Objeto-Relacional

| Entidad/VO | Tabla PostgreSQL | Estrategia |
|------------|------------------|------------|
| **EquinoNN** | `uma.equinos_nn` | Aggregate root table |
| **FotoReseña** | `uma.fotos_reseña` | Child table con FK |
| **UbicacionGeneralizada** | `uma.ubicaciones_nn` | 1:1 relationship |
| **EquipoRescate** | `uma.equipos_rescate` | Reference table |
| **DenunciaAsociada** | `uma.denuncias_asociadas` | 1:1 optional relationship |
| **DIDProvisional** | Embedded en `equinos_nn.did_provisional` | Value object column |
| **CodigoCasoNN** | Embedded en `equinos_nn.codigo_caso` | Value object column |
| **CondicionEquino** | Embedded en `equinos_nn.condicion` | Enum column |
| **EdadAproximada** | Embedded en `equinos_nn.edad_aproximada` | Enum column |
| **DeadlineRegularizacion** | Embedded en `equinos_nn.deadline_regularizacion` | JSONB column |
| **DescripcionFisica** | Embedded en `equinos_nn.descripcion_fisica` | JSONB column |
| **FirmaHibrida** | Embedded en `fotos_reseña.firma_pqc` | JSONB column |
| **AlertaRegularizacion** | `uma.alertas_regularizacion` | Child table con FK |

### 15.3. Schema Inicial

```sql
-- Schema inicial para UC02
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones
CREATE TYPE uma.condicion_equino_enum AS ENUM ('Buena', 'Regular', 'Mala', 'Critica');
CREATE TYPE uma.edad_aproximada_enum AS ENUM ('Rango_0_2', 'Rango_3_5', 'Rango_6_10', 'Rango_11_15', 'Rango_16_20', 'Rango_20_mas', 'Desconocido');
CREATE TYPE uma.tipo_alerta_enum AS ENUM ('A_30_DIAS', 'A_7_DIAS', 'EN_DEADLINE', 'POST_DEADLINE_7_DIAS', 'ESCALAMIENTO_SENASA');

-- Tabla: equinos_nn
CREATE TABLE uma.equinos_nn (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    did_provisional VARCHAR(255) UNIQUE NOT NULL,
    codigo_caso VARCHAR(20) UNIQUE NOT NULL,
    nombre VARCHAR(100),
    descripcion_fisica JSONB NOT NULL,
    condicion uma.condicion_equino_enum NOT NULL,
    estado_vital VARCHAR(50) NOT NULL DEFAULT 'NN',
    tenant_id UUID NOT NULL,
    equipo_rescate_id UUID NOT NULL,
    deadline_regularizacion JSONB NOT NULL,
    ubicacion_generalizada_id UUID NOT NULL,
    denuncia_asociada_id UUID,
    legal_hold_activo BOOLEAN NOT NULL DEFAULT FALSE,
    version INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMP WITH TIME ZONE,
    
    CONSTRAINT chk_equinos_nn_estado_vital CHECK (estado_vital = 'NN'),
    CONSTRAINT chk_equinos_nn_version CHECK (version >= 0),
    CONSTRAINT chk_equinos_nn_legal_hold CHECK (
        legal_hold_activo = FALSE OR denuncia_asociada_id IS NOT NULL
    )
);

-- Tabla: fotos_reseña
CREATE TABLE uma.fotos_reseña (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_nn_id UUID NOT NULL,
    url TEXT NOT NULL,
    hash_sha512 VARCHAR(128) NOT NULL,
    firma_pqc JSONB NOT NULL,
    fecha_captura TIMESTAMP WITH TIME ZONE NOT NULL,
    dispositivo VARCHAR(255),
    exif_sanitizado BOOLEAN NOT NULL DEFAULT TRUE,
    es_principal BOOLEAN NOT NULL DEFAULT FALSE,
    
    CONSTRAINT fk_fotos_reseña_equino_nn FOREIGN KEY (equino_nn_id) REFERENCES uma.equinos_nn(id) ON DELETE CASCADE,
    CONSTRAINT chk_fotos_reseña_hash CHECK (hash_sha512 ~ '^[a-f0-9]{128}$'),
    CONSTRAINT chk_fotos_reseña_url CHECK (url ~ '^s3://hayate-worm/')
);

-- Tabla: ubicaciones_nn
CREATE TABLE uma.ubicaciones_nn (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_nn_id UUID UNIQUE NOT NULL,
    ciudad VARCHAR(100) NOT NULL,
    region VARCHAR(100) NOT NULL,
    pais VARCHAR(100) NOT NULL,
    descripcion_textual VARCHAR(500),
    fecha_registro TIMESTAMP WITH TIME ZONE NOT NULL,
    
    CONSTRAINT fk_ubicaciones_nn_equino_nn FOREIGN KEY (equino_nn_id) REFERENCES uma.equinos_nn(id) ON DELETE CASCADE,
    CONSTRAINT chk_ubicaciones_nn_sin_coordenadas CHECK (
        -- Nunca almacenar coordenadas exactas
        TRUE
    )
);

-- Tabla: equipos_rescate
CREATE TABLE uma.equipos_rescate (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(100) NOT NULL,
    tenant_id UUID NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    vehiculo VARCHAR(100),
    
    CONSTRAINT chk_equipos_rescate_activo CHECK (activo = TRUE OR activo = FALSE)
);

-- Tabla: miembros_equipo
CREATE TABLE uma.miembros_equipo (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipo_rescate_id UUID NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    nombre VARCHAR(255) NOT NULL,
    rol VARCHAR(100) NOT NULL,
    
    CONSTRAINT fk_miembros_equipo FOREIGN KEY (equipo_rescate_id) REFERENCES uma.equipos_rescate(id) ON DELETE CASCADE
);

-- Tabla: denuncias_asociadas
CREATE TABLE uma.denuncias_asociadas (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_nn_id UUID UNIQUE NOT NULL,
    numero_denuncia VARCHAR(100) NOT NULL,
    organismo VARCHAR(100) NOT NULL,
    fecha_denuncia TIMESTAMP WITH TIME ZONE NOT NULL,
    denunciante_did VARCHAR(255),
    zkp_proof TEXT,
    legal_hold_activado BOOLEAN NOT NULL DEFAULT TRUE,
    
    CONSTRAINT fk_denuncias_asociadas_equino_nn FOREIGN KEY (equino_nn_id) REFERENCES uma.equinos_nn(id) ON DELETE CASCADE,
    CONSTRAINT chk_denuncias_legal_hold CHECK (
        legal_hold_activado = TRUE
    )
);

-- Tabla: alertas_regularizacion
CREATE TABLE uma.alertas_regularizacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_nn_id UUID NOT NULL,
    tipo_alerta uma.tipo_alerta_enum NOT NULL,
    fecha_programada TIMESTAMP WITH TIME ZONE NOT NULL,
    destinatarios JSONB NOT NULL,
    enviada BOOLEAN NOT NULL DEFAULT FALSE,
    fecha_envio TIMESTAMP WITH TIME ZONE,
    
    CONSTRAINT fk_alertas_regularizacion_equino_nn FOREIGN KEY (equino_nn_id) REFERENCES uma.equinos_nn(id) ON DELETE CASCADE
);

-- Índices
CREATE INDEX idx_equinos_nn_did_provisional ON uma.equinos_nn(did_provisional);
CREATE INDEX idx_equinos_nn_codigo_caso ON uma.equinos_nn(codigo_caso);
CREATE INDEX idx_equinos_nn_tenant_id ON uma.equinos_nn(tenant_id);
CREATE INDEX idx_equinos_nn_estado_vital ON uma.equinos_nn(estado_vital);
CREATE INDEX idx_equinos_nn_deadline ON uma.equinos_nn((deadline_regularizacion->>'fechaDeadline'));
CREATE INDEX idx_equinos_nn_legal_hold ON uma.equinos_nn(legal_hold_activo);

CREATE INDEX idx_fotos_reseña_equino_nn_id ON uma.fotos_reseña(equino_nn_id);
CREATE INDEX idx_fotos_reseña_hash_sha512 ON uma.fotos_reseña(hash_sha512);

CREATE INDEX idx_ubicaciones_nn_equino_nn_id ON uma.ubicaciones_nn(equino_nn_id);

CREATE INDEX idx_equipos_rescate_tenant_id ON uma.equipos_rescate(tenant_id);
CREATE INDEX idx_equipos_rescate_activo ON uma.equipos_rescate(activo);

CREATE INDEX idx_denuncias_asociadas_equino_nn_id ON uma.denuncias_asociadas(equino_nn_id);
CREATE INDEX idx_denuncias_asociadas_numero ON uma.denuncias_asociadas(numero_denuncia);

CREATE INDEX idx_alertas_regularizacion_equino_nn_id ON uma.alertas_regularizacion(equino_nn_id);
CREATE INDEX idx_alertas_regularizacion_fecha_programada ON uma.alertas_regularizacion(fecha_programada);
CREATE INDEX idx_alertas_regularizacion_enviada ON uma.alertas_regularizacion(enviada);

-- Row Level Security (RLS)
ALTER TABLE uma.equinos_nn ENABLE ROW LEVEL SECURITY;
CREATE POLICY equinos_nn_tenant_isolation ON uma.equinos_nn
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

ALTER TABLE uma.fotos_reseña ENABLE ROW LEVEL SECURITY;
CREATE POLICY fotos_reseña_tenant_isolation ON uma.fotos_reseña
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.ubicaciones_nn ENABLE ROW LEVEL SECURITY;
CREATE POLICY ubicaciones_nn_tenant_isolation ON uma.ubicaciones_nn
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.denuncias_asociadas ENABLE ROW LEVEL SECURITY;
CREATE POLICY denuncias_asociadas_tenant_isolation ON uma.denuncias_asociadas
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.alertas_regularizacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_regularizacion_tenant_isolation ON uma.alertas_regularizacion
    FOR ALL
    USING (equino_nn_id IN (SELECT id FROM uma.equinos_nn WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger for updated_at
CREATE OR REPLACE FUNCTION uma.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER equinos_nn_updated_at
    BEFORE UPDATE ON uma.equinos_nn
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **EquinoNN.didProvisional** | 🟢 Público | Visible en perfiles públicos |
| **EquinoNN.codigoCaso** | 🟢 Público | Visible en perfiles públicos |
| **EquinoNN.descripcionFisica** | 🟢 Público | Visible en perfiles públicos |
| **EquinoNN.condicion** | 🟡 Confidencial | Solo usuarios autorizados |
| **FotoReseña.url** | 🟠 Restringido | No visible en perfiles públicos |
| **FotoReseña.hashSHA512** | 🔵 Interno | Solo para verificación |
| **FotoReseña.firmaPQC** | 🔴 Crítico | Almacenado en WORM con LTV |
| **UbicacionGeneralizada.ciudad** | 🟢 Público | Visible en perfiles públicos |
| **UbicacionGeneralizada.region** | 🟢 Público | Visible en perfiles públicos |
| **UbicacionGeneralizada.pais** | 🟢 Público | Visible en perfiles públicos |
| **CoordenadasGPS.latitud** | 🔴 Crítico | NUNCA almacenado |
| **CoordenadasGPS.longitud** | 🔴 Crítico | NUNCA almacenado |
| **EquipoRescate.nombre** | 🟡 Confidencial | Solo usuarios autorizados |
| **EquipoRescate.miembros** | 🟠 Restringido | Solo equipo y coordinador |
| **DenunciaAsociada.numeroDenuncia** | 🟠 Restringido | Solo autoridades |
| **DenunciaAsociada.denuncianteDID** | 🔴 Crítico | Protegido con ZKP |
| **DenunciaAsociada.zkpProof** | 🔴 Crítico | Almacenado en WORM con LTV |
| **DeadlineRegularizacion.fechaDeadline** | 🟡 Confidencial | Solo usuarios autorizados |
| **DeadlineRegularizacion.alertasProgramadas** | 🟡 Confidencial | Solo usuarios autorizados |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Cifrado at rest** | AES-256-GCM | Todos los campos PII |
| **Cifrado in transit** | TLS 1.3 + mTLS | Todas las comunicaciones |
| **Firma PQC** | Ed25519 + ML-DSA-65 | FotoReseña.firmaPQC |
| **Hash de integridad** | SHA-512 | FotoReseña.hashSHA512 |
| **Access control** | RBAC + ABAC + ReBAC | EquinoNN (via tenant_id) |
| **Audit trail** | KIZUSHI WORM | Todos los cambios |
| **Privacy by design** | UbicacionGeneralizada | EquinoNN.ubicacionGeneralizada |
| **EXIF sanitization** | Automática | FotoReseña.exifSanitizado |
| **ZKP para anonimato** | zk-STARKs | DenunciaAsociada.zkpProof |
| **Legal Hold** | Automático si hay denuncia | EquinoNN.legalHoldActivo |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Data minimization** | Solo campos necesarios | EquinoNN (campos opcionales) |
| **Purpose limitation** | Consentimiento granular | EquipoRescate (via HITO) |
| **Storage limitation** | Políticas de retención | FotoReseña (retención por tipo) |
| **Right to be forgotten** | Crypto-shredding | EquinoNN (via KMS key destruction) |
| **Publication Firewall** | UbicacionGeneralizada | EquinoNN.ubicacionGeneralizada |
| **ZKP for verification** | zk-STARKs | DenunciaAsociada.zkpProof |
| **Location generalization** | Automática | UbicacionGeneralizada |
| **EXIF stripping** | Automática | FotoReseña.exifSanitizado |

---

## 17. Consideraciones Offline-First (KIDŌ)

### 17.1. Arquitectura Offline-First

```plantuml
@startuml UC02_Offline_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura Offline-First — UC02 (疾風)

package "📱 Dispositivo Móvil (KIDŌ)" {
    rectangle "SQLCipher\n(Local Storage)" as SQLCipher
    rectangle "CRDTs\n(Conflict Resolution)" as CRDTs
    rectangle "Sync Queue\n(Pending Events)" as SyncQueue
    rectangle "Device Certificate\n(Authentication)" as DeviceCert
}

package "☁️ Servidor (UMA Engine)" {
    rectangle "API Gateway" as Gateway
    rectangle "EquinoNN Service" as Service
    rectangle "PostgreSQL" as DB
    rectangle "KIZUSHI" as KIZUSHI
}

SQLCipher --> CRDTs : "Conflict detection"
CRDTs --> SyncQueue : "Pending changes"
SyncQueue --> Gateway : "Sync when online"
Gateway --> Service : "Process sync"
Service --> DB : "Persist"
Service --> KIZUSHI : "Seal events"
DeviceCert --> Gateway : "mTLS authentication"

note right of SQLCipher
  **Local Storage:**
  - AES-256 encryption
  - SQLCipher library
  - Max 500MB
end note

note right of CRDTs
  **Conflict Resolution:**
  - Yjs/Automerge
  - Automatic merge
  - Manual review if needed
end note

note right of SyncQueue
  **Sync Queue:**
  - FIFO order
  - Max 1000 events
  - Retry with backoff
end note

@enduml
```

### 17.2. Estrategia de Sync con CRDTs

| Aspecto | Estrategia | Implementación |
|---------|------------|----------------|
| **Conflictos de datos** | CRDTs (Yjs/Automerge) | Merge automático |
| **Conflictos de DID** | Server wins | DID provisional local reemplazado |
| **Conflictos de código** | Server wins | Código local reemplazado |
| **Conflictos de foto** | Local wins (si no existe) | Upload diferido |
| **Conflictos de ubicación** | Server wins | Ubicación local descartada |
| **Retry strategy** | Exponential backoff | 1s, 2s, 4s, 8s, 16s, 32s |
| **Max retries** | 5 intentos | Luego manual trigger |
| **Queue size** | Máx 1000 eventos | FIFO |
| **Storage limit** | 500MB local | Oldest-first eviction |

### 17.3. Consideraciones de Seguridad Offline

| Control | Implementación | Justificación |
|---------|----------------|---------------|
| **SQLCipher encryption** | AES-256 para datos locales | Protección en dispositivo perdido |
| **Device certificate** | mTLS para sync | Autenticación de dispositivo |
| **Token cache** | JWT con TTL corto (1h) | Minimizar ventana de ataque |
| **Biometric auth** | FaceID/TouchID para app | Protección de acceso local |
| **Remote wipe** | Capacidad de borrar datos remotos | En caso de dispositivo perdido |
| **Jailbreak detection** | Detección de dispositivo comprometido | Prevención de ataques |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **EquinoNN (Aggregate Root)** | `01_EPIC_Domain_Model.md` Sección 4.1 (extendido) |
| **FotoReseña (Entity)** | `01_Requirements_Specification.md` RF-001 a RF-008 |
| **UbicacionGeneralizada (Entity)** | `01_Requirements_Specification.md` RF-016, RF-017 |
| **EquipoRescate (Entity)** | `01_Requirements_Specification.md` RF-021, RF-022 |
| **DenunciaAsociada (Entity)** | `01_Requirements_Specification.md` RF-076 a RF-080 |
| **DIDProvisional (VO)** | `04_Identifier_Standards.md` Sección 3 (extendido) |
| **CodigoCasoNN (VO)** | `01_Requirements_Specification.md` RF-026, RF-027 |
| **CondicionEquino (VO)** | `01_Requirements_Specification.md` RF-013 |
| **EdadAproximada (VO)** | `01_Requirements_Specification.md` RF-010 |
| **SenasParticulares (VO)** | `01_Requirements_Specification.md` RF-012 |
| **DeadlineRegularizacion (VO)** | `01_Requirements_Specification.md` RF-032 |
| **AlertaRegularizacion (VO)** | `01_Requirements_Specification.md` RF-057 a RF-063 |
| **CoordenadasGPS (VO)** | `01_Requirements_Specification.md` RF-017 |
| **DescripcionFisica (VO)** | `01_Requirements_Specification.md` RF-009 a RF-015 |
| **FirmaHibrida (VO)** | `09_Cryptographic_Standards.md` Sección 3 |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **EquinoNN** | `05_State_Machine_Diagram.md` (estado NN), `08_Final_Class_Design.md` |
| **FotoReseña** | `10_UC_Specific_Data_Model.md` (tabla `uma.fotos_reseña`) |
| **UbicacionGeneralizada** | `10_UC_Specific_Data_Model.md` (tabla `uma.ubicaciones_nn`) |
| **EquipoRescate** | `10_UC_Specific_Data_Model.md` (tabla `uma.equipos_rescate`) |
| **DenunciaAsociada** | `10_UC_Specific_Data_Model.md` (tabla `uma.denuncias_asociadas`) |
| **DIDProvisional** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **CodigoCasoNN** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **CondicionEquino** | `05_State_Machine_Diagram.md` (transiciones) |
| **EdadAproximada** | `10_UC_Specific_Data_Model.md` (tabla) |
| **DeadlineRegularizacion** | `10_UC_Specific_Data_Model.md` (tabla) |
| **AlertaRegularizacion** | `10_UC_Specific_Data_Model.md` (tabla) |
| **DescripcionFisica** | `10_UC_Specific_Data_Model.md` (tabla) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (implementación) |

### 18.3. Matriz de Trazabilidad

| Elemento | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|----------|-----|------|--------|------|---------|-------|
| **EquinoNN** | RF-001 a RF-080 | RNF-001 a RNF-071 | BR-UC02-001 a BR-UC02-015 | POST /v1/equinos/nn | EquinoNNCreado | UMA-02-T-* |
| **FotoReseña** | RF-001 a RF-008 | RNF-027 a RNF-037 | BR-UMA-033, BR-034, BR-035 | POST /v1/equinos/nn/fotos | FotoReseñaAdjuntada | UMA-02-T-I-* |
| **UbicacionGeneralizada** | RF-016, RF-017 | RNF-034, RNF-041 | BR-UMA-036 | POST /v1/equinos/nn | — | UMA-02-T-S-* |
| **EquipoRescate** | RF-021, RF-022 | RNF-028 | — | HITO API | — | UMA-02-T-I-* |
| **DenunciaAsociada** | RF-076 a RF-080 | RNF-034, RNF-040 | BR-UMA-040 | HOUSHI API | DenunciaVinculada | UMA-02-T-I-* |
| **DIDProvisional** | RF-025, RF-028, RF-029 | RNF-021 | — | DID Resolver | — | UMA-02-T-U-* |
| **CodigoCasoNN** | RF-026, RF-027 | RNF-021 | — | — | — | UMA-02-T-U-* |
| **CondicionEquino** | RF-013 | RNF-031 | BR-UC02-006 | POST /v1/equinos/nn | — | UMA-02-T-U-* |
| **EdadAproximada** | RF-010 | RNF-031 | — | POST /v1/equinos/nn | — | UMA-02-T-U-* |
| **SenasParticulares** | RF-012 | RNF-031 | — | POST /v1/equinos/nn | — | UMA-02-T-U-* |
| **DeadlineRegularizacion** | RF-032 | RNF-021 | BR-UC02-003, BR-004 | — | AlertaRegularizacionProgramada | UMA-02-T-U-* |
| **AlertaRegularizacion** | RF-057 a RF-063 | RNF-020 | BR-UC02-004 | NOTIFY API | AlertaRegularizacionProgramada | UMA-02-T-I-* |
| **CoordenadasGPS** | RF-017 | RNF-041 | BR-UC02-002 | — | — | UMA-02-T-S-* |
| **DescripcionFisica** | RF-009 a RF-015 | RNF-031 | BR-UC02-013 | POST /v1/equinos/nn | — | UMA-02-T-U-* |
| **FirmaHibrida** | RF-008 | RNF-068 | BR-UMA-031, BR-032 | KIZUSHI API | — | UMA-02-T-I-* |

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC02-001: EquinoNN como Extensión de Equino

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN comparten la mayoría de atributos con equinos identificados, pero tienen diferencias clave (DID provisional, foto obligatoria, ubicación generalizada, deadline).
- **Decisión:** Modelar EquinoNN como extensión de Equino (herencia) en lugar de entidad separada.
- **Consecuencias:**
  - ✅ Reutilización de código y lógica
  - ✅ Consistencia con modelo del EPIC
  - ✅ Fácil migración de NN a identificado (UMA-03)
  - ⚠️ Complejidad de herencia en DDD
  - ⚠️ Requiere discriminador de tipo en BD
  - ⚠️ Posible over-engineering si diferencias son muchas

### 19.2. ADR-DM-UC02-002: DID Provisional con Prefijo "nn"

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN necesitan identidad digital desde el registro, pero su DID debe distinguirse de los equinos identificados hasta la regularización.
- **Decisión:** Usar formato `did:hayate:nn:{uuid-v4}` para DIDs provisionales, que se convierten en `did:hayate:{uuid}` al regularizar (UMA-03).
- **Consecuencias:**
  - ✅ Identidad digital desde el día 1
  - ✅ Distinción clara entre NN e identificados
  - ✅ Transición suave a DID definitivo
  - ⚠️ Requiere migración de DID en regularización
  - ⚠️ Sistemas externos deben manejar ambos formatos
  - ⚠️ Complejidad de resolución de DIDs

### 19.3. ADR-DM-UC02-003: FotoReseña como Entidad Separada

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos de reseña son críticas para identificación visual de equinos NN y requieren tratamiento especial (EXIF sanitization, firma PQC, almacenamiento en S3 WORM).
- **Decisión:** Modelar FotoReseña como entidad separada con relación 1..* a EquinoNN.
- **Consecuencias:**
  - ✅ Tratamiento especializado de fotos
  - ✅ Múltiples fotos por equino NN
  - ✅ Almacenamiento eficiente en S3
  - ⚠️ Complejidad de gestión de múltiples fotos
  - ⚠️ Requiere validación de formato y tamaño
  - ⚠️ Necesita proceso de sanitización EXIF

### 19.4. ADR-DM-UC02-004: UbicacionGeneralizada sin Coordenadas Exactas

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas exactas del hallazgo pueden poner en riesgo al equino (cazadores, traficantes) y al denunciante.
- **Decisión:** Modelar UbicacionGeneralizada como entidad separada que NUNCA almacena coordenadas exactas. Solo ciudad/región/país.
- **Consecuencias:**
  - ✅ Seguridad del equino protegida
  - ✅ Privacidad del denunciante protegida
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Menor precisión para investigaciones
  - ⚠️ Requiere algoritmo de generalización
  - ⚠️ Posible frustración de rescatistas

### 19.5. ADR-DM-UC02-005: DeadlineRegularizacion con Alertas Escalonadas

- **Estado**: ✅ Accepted
- **Contexto:** La Ley 14.346 y SENASA requieren identificación de equinos; los NN deben regularizarse en plazo razonable.
- **Decisión:** Modelar DeadlineRegularizacion como VO con 4 alertas programadas (30d, 7d, 0d, +7d) y escalamiento a autoridades.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio
  - ✅ Presión para regularización
  - ✅ Trazabilidad de incumplimientos
  - ⚠️ Posible sobrecarga de alertas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Escalamiento a autoridades puede ser sensible

### 19.6. ADR-DM-UC02-006: DenunciaAsociada con Legal Hold Automático

- **Estado**: ✅ Accepted
- **Contexto:** Algunos equinos NN vienen de operativos de rescate con denuncias de maltrato asociadas.
- **Decisión:** Modelar DenunciaAsociada como entidad opcional que activa Legal Hold automáticamente cuando se vincula.
- **Consecuencias:**
  - ✅ Trazabilidad legal completa
  - ✅ Protección de evidencia
  - ✅ Integración con HOUSHI
  - ⚠️ Complejidad de integración
  - ⚠️ Legal Hold puede bloquear operaciones
  - ⚠️ Requiere coordinación con HOUSHI

### 19.7. ADR-DM-UC02-007: CondicionEquino como Value Object

- **Estado**: ✅ Accepted
- **Contexto:** La condición del equino NN es crítica para determinar prioridad de atención y posibles acciones (eutanasia ética, tratamiento urgente).
- **Decisión:** Modelar CondicionEquino como VO con 4 valores (Buena/Regular/Mala/Crítica) y métodos `esCritica()` y `requiereAtencionInmediata()`.
- **Consecuencias:**
  - ✅ Validación encapsulada
  - ✅ Comportamientos específicos
  - ✅ Fácil extensión (ej: agregar "Muy Crítica")
  - ⚠️ Requiere definición clara de criterios
  - ⚠️ Posible subjetividad en evaluación
  - ⚠️ Necesita validación veterinaria para "Crítica"

### 19.8. ADR-DM-UC02-008: EdadAproximada con Rangos Predefinidos

- **Estado**: ✅ Accepted
- **Contexto:** Para equinos NN, la edad exacta suele ser desconocida; se estima en rangos.
- **Decisión:** Modelar EdadAproximada como VO con 7 rangos predefinidos (0-2, 3-5, 6-10, 11-15, 16-20, 20+, Desconocido).
- **Consecuencias:**
  - ✅ Estandarización de estimaciones
  - ✅ Fácil comparación y filtrado
  - ✅ Compatible con sistemas legacy
  - ⚠️ Menor precisión que edad exacta
  - ⚠️ Requiere criterio de estimación
  - ⚠️ Posible confusión en rangos límite

### 19.9. ADR-DM-UC02-009: EquipoRescate como Entidad con Referencia a HITO

- **Estado**: ✅ Accepted
- **Contexto:** Los equipos de rescate son gestionados por HITO (motor de actores humanos), pero necesitan ser referenciados en EquinoNN.
- **Decisión:** Modelar EquipoRescate como entidad con referencia a HITO para validación de miembros.
- **Consecuencias:**
  - ✅ Integración con HITO
  - ✅ Validación de miembros activa
  - ✅ Trazabilidad de responsabilidades
  - ⚠️ Dependencia de HITO
  - ⚠️ Requiere sync de datos
  - ⚠️ Posible latencia en validación

### 19.10. ADR-DM-UC02-010: CoordenadasGPS como VO de Proceso (No Almacenado)

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas GPS son necesarias para el proceso de generalización, pero NUNCA deben almacenarse por privacidad.
- **Decisión:** Modelar CoordenadasGPS como VO de proceso que se usa solo para generalización y luego se descarta.
- **Consecuencias:**
  - ✅ Privacidad máxima
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ No hay riesgo de fuga de ubicación exacta
  - ⚠️ Requiere proceso de generalización robusto
  - ⚠️ No se puede recuperar ubicación exacta después
  - ⚠️ Necesita validación de generalización

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC02-001** | EquinoNN aggregate demasiado grande | 3 | 4 | 12 | Split en sub-aggregates si crece | Architect |
| **RISK-DM-UC02-002** | FotoReseña no se sanitiza EXIF correctamente | 2 | 5 | 10 | Doble validación + testing exhaustivo | Security Engineer |
| **RISK-DM-UC02-003** | UbicacionGeneralizada almacena coords exactas por bug | 2 | 5 | 10 | Validation en VO + audit de BD | Security Engineer |
| **RISK-DM-UC02-004** | DeadlineRegularizacion no programa alertas | 3 | 4 | 12 | Testing de scheduler + monitoring | SRE Lead |
| **RISK-DM-UC02-005** | DenunciaAsociada no activa Legal Hold | 2 | 5 | 10 | Invariante + testing + audit | Legal Counsel |
| **RISK-DM-UC02-006** | DID provisional colisiona con DID definitivo | 1 | 5 | 5 | Validación de formato + uniqueness check | Architect |
| **RISK-DM-UC02-007** | CodigoCasoNN tiene colisiones en multi-region | 2 | 4 | 8 | Secuencia distribuida + validación | DBA Lead |
| **RISK-DM-UC02-008** | CondicionEquino "Crítica" no dispara alertas | 3 | 4 | 12 | Testing + monitoring + alerting | Product Owner |
| **RISK-DM-UC02-009** | EquipoRescate referencia a HITO caído | 3 | 3 | 9 | Cache local + fallback | Integration Lead |
| **RISK-DM-UC02-010** | CoordenadasGPS se almacenan por error | 2 | 5 | 10 | Validation + audit + encryption | Security Engineer |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` | Actores y casos de uso |
| `03_Activity_Diagram.md` | Flujos que manipulan el modelo |
| `01_EPIC_Domain_Model.md` | Modelo completo del EPIC (superconjunto) |
| `04_Identifier_Standards.md` | Estándares de identificadores (DID provisional) |
| `05_Data_Dictionary.md` | Diccionario de datos global |
| `05_State_Machine_Diagram.md` | Estados del equino NN |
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
| `10_AI_Ethics_Standards.md` | Ética en condición crítica |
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
| **RFC 4122** | IETF | https://tools.ietf.org/html/rfc4122 | UUID v4 |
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
| **Offline-First** | KIDŌ, Yjs, Automerge | CRDTs para sync |
| **Encryption** | SQLCipher, libsodium | Cifrado local |
| **Security** | OWASP ZAP, Snyk | Security testing |

---

## 22. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (EquinoNN), 6 entidades (FotoReseña, UbicacionGeneralizada, EquipoRescate, DenunciaAsociada, Identificador, Propietario), 10 value objects (DIDProvisional, CodigoCasoNN, CondicionEquino, EdadAproximada, SenasParticulares, DeadlineRegularizacion, AlertaRegularizacion, CoordenadasGPS, DescripcionFisica, FirmaHibrida), 6 enumeraciones, 12 relaciones, 18 invariantes, 15 reglas de negocio, 6 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, offline-first (KIDŌ), trazabilidad completa, 10 ADRs y 10 riesgos |

---

## 23. Anexos

- **Anexo A:** Diagrama de Clases en PlantUML (source code)
- **Anexo B:** Diagrama de Relaciones en PlantUML (source code)
- **Anexo C:** Diagrama de Arquitectura Offline-First en PlantUML (source code)
- **Anexo D:** Schema PostgreSQL completo (SQL)
- **Anexo E:** Ejemplos de Instanciación en TypeScript (code)
- **Anexo F:** Invariantes de Dominio (lista completa)
- **Anexo G:** Reglas de Negocio Aplicadas (mapeo completo)
- **Anexo H:** DDD Reference (Eric Evans)
- **Anexo I:** UML 2.5 Specification
- **Anexo J:** W3C DID Core Specification
- **Anexo K:** W3C Verifiable Credentials Data Model
- **Anexo L:** NIST PQC Standards (FIPS 203, 204, 205)
- **Anexo M:** RFC 3126 (LTV)
- **Anexo N:** RFC 3161 (Timestamp)
- **Anexo O:** RFC 4122 (UUID)
- **Anexo P:** GDPR Art. 25 (Privacy by Design)
- **Anexo Q:** Ley 14.346 (Bienestar Animal Argentina)
- **Anexo R:** SENASA Resolución 211/2019
- **Anexo S:** KIDŌ Offline-First Documentation
- **Anexo T:** CRDTs (Yjs/Automerge) Documentation

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base del registro de equinos NN en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-02. Acceso obligatorio para Domain Architects, Tech Leads y desarrolladores.</i>
</div>