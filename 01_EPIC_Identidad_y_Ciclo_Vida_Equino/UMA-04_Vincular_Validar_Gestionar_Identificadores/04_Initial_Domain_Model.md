# 04_Initial_Domain_Model — Modelo de Dominio Inicial del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Dominio Inicial — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, QA Leads, Legal Counsel, Compliance Officers y auditores de diseño  
> **Estándar de Referencia:** DDD (Eric Evans, Vaughn Vernon), UML 2.5, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, W3C DID Core, Ley 14.346, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Modelo](#3-principios-de-diseño-del-modelo)
- [4. Contexto del Modelo en el EPIC](#4-contexto-del-modelo-en-el-epic)
- [5. Diagrama de Clases Inicial (UML)](#5-diagrama-de-clases-inicial-uml)
- [6. Aggregate Root: Equino (con gestión de identificadores)](#6-aggregate-root-equino-con-gestión-de-identificadores)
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

Este **Initial Domain Model** define el **modelo de dominio específico** para el caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores**, representando el subconjunto de entidades, value objects, agregados y relaciones que participan directamente en este UC. Es la **primera iteración del modelo**, que evolucionará hacia el diseño final en `08_Final_Class_Design.md` después de pasar por los diagramas de estados, robustez y secuencia.

A diferencia de los UCs de creación (UMA-01, UMA-02) y regularización (UMA-03), este UC se centra en el **ciclo de vida CRUD completo** de los identificadores una vez que el equino ya está identificado (estado `Activo`). Las particularidades únicas son:

- **CRUD completo** sobre identificadores (vincular, verificar, actualizar, desvincular)
- **Historial inmutable** de todos los cambios (append-only)
- **Optimistic locking** con campo `version` para prevenir race conditions
- **Soft delete** en lugar de hard delete para desvinculación
- **Re-verificación periódica** cada 12 meses con organismos externos
- **Desvinculación segura** con restricciones estrictas y justificación obligatoria
- **Integración con UMA-05** para detección de duplicados fuzzy
- **Fallback graceful** para APIs regulatorias (SENASA, Stud Book, FEI)
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019

### 1.2. Propósito

1. **Definir el modelo inicial** de dominio para el UC UMA-04
2. **Identificar entidades y value objects** específicos de la gestión de identificadores
3. **Establecer relaciones y cardinalidades** entre componentes del modelo
4. **Documentar invariantes de dominio** que deben mantenerse
5. **Aplicar reglas de negocio** del catálogo (`03_Business_Rules_Catalog.md`)
6. **Servir como base** para diagramas de estados, robustez y secuencia
7. **Facilitar la trazabilidad** desde requisitos hasta implementación
8. **Preparar el terreno** para el modelo final y el modelo de datos específico
9. **Modelar historial inmutable** con triggers append-only
10. **Modelar optimistic locking** con version field

### 1.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 (Creación ID) | UMA-02 (Creación NN) | UMA-03 (Regularización) | UMA-04 (Gestión IDs) |
|---------|---------------------|---------------------|------------------------|---------------------|
| **Aggregate Root** | Equino (creación) | EquinoNN (creación) | Equino (actualización + migración) | **Equino (gestión CRUD)** |
| **Operación principal** | Create | Create | Update + Migrate | **CRUD completo** |
| **Entidad principal** | Identificador (creación) | FotoReseña, UbicacionGeneralizada | HistorialEstados, DIDMigracion | **Identificador (gestión), HistorialIdentificadores** |
| **VOs nuevos** | Microchip, UELN, etc. | DIDProvisional, CodigoCasoNN | DIDDefinitivo, TransicionEstado | **EstadoVerificacion, JustificacionDesvinculacion** |
| **Domain Events** | EquinoRegistrado | EquinoNNCreado | EquinoRegularizado, DIDMigrado | **IdentificadorVinculado, Verificado, Actualizado, Desvinculado, ReVerificado** |
| **Historial** | No aplica | No aplica | Migración DID | **CRUD completo inmutable** |
| **Optimistic Locking** | No aplica | No aplica | Sí (version field) | **Sí (version field + re-verificación)** |
| **Soft Delete** | No aplica | No aplica | No aplica | **Sí (desvinculación)** |
| **Re-verificación** | No aplica | No aplica | No aplica | **Sí (periódica + on-demand)** |
| **Fallback regulatorio** | Opcional | Opcional | Obligatoria con fallback | **Obligatoria con flag pending_verification** |
| **Integración UMA-05** | Opcional | Opcional | No aplica | **Obligatoria (detección duplicados fuzzy)** |

### 1.4. Alcance

Este documento cubre:

- ✅ **1 Aggregate Root**: Equino (con gestión de identificadores)
- ✅ **5 Entidades**: Identificador, HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion
- ✅ **10 Value Objects**: TipoIdentificador, EstadoVerificacion, Microchip, UELN, RegistroSENASA, RegistroFEI, RegistroStudBook, JustificacionDesvinculacion, FirmaHibrida, AtributoVersionado
- ✅ **7 Enumeraciones**: TipoIdentificadorEnum, EstadoVerificacionEnum, OrganismoCertificadorEnum, TipoCambioHistorialEnum, TipoSolicitudReVerificacionEnum, ResultadoReVerificacionEnum, MotivoDesvinculacionEnum
- ✅ **5 Domain Events**: IdentificadorVinculado, IdentificadorVerificado, IdentificadorActualizado, IdentificadorDesvinculado, IdentificadorReVerificado
- ✅ **1 Repository Interface**: IdentificadorRepository
- ✅ **18 Relaciones** con cardinalidades
- ✅ **22 Invariantes de dominio** específicas del UC
- ✅ **20 Reglas de negocio** aplicadas
- ✅ **8 Ejemplos de instanciación** en TypeScript
- ✅ **Roadmap de evolución** hacia el modelo final
- ✅ **Consideraciones de persistencia** (PostgreSQL + append-only + optimistic locking)
- ✅ **Consideraciones de seguridad y privacidad** (PQC, ZKP, encryption, publication firewall)
- ✅ **Consideraciones regulatorias** (ISO 11784/11785, UELN, SENASA, FEI, GDPR)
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
| `01_Requirements_Specification.md` (UMA-04) | **Fuente**: requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-04) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | **Flujos**: actividades que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-03) | **Predecesor**: equino debe estar en estado Activo |
| `01_EPIC_Domain_Model.md` (EPIC) | **Superconjunto**: modelo completo del EPIC |
| `04_Identifier_Standards.md` (EPIC) | **Complementa**: estándares de identificación |
| `05_Data_Dictionary.md` (EPIC) | **Complementa**: diccionario de datos global |
| `10_Privacy_Retention_LegalHold.md` (EPIC) | **Aplica**: privacidad y retención |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Domain-Driven Design (DDD)

**Patrones aplicados:**

| Patrón | Aplicación en UC04 |
|--------|-------------------|
| **Aggregate Root** | Equino (controla CRUD de identificadores) |
| **Entity** | Identificador, HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion |
| **Value Object** | TipoIdentificador, EstadoVerificacion, Microchip, UELN, JustificacionDesvinculacion |
| **Domain Event** | IdentificadorVinculado, Verificado, Actualizado, Desvinculado, ReVerificado |
| **Repository** | IdentificadorRepository (interface) |
| **Factory** | IdentificadorFactory, HistorialFactory |
| **Service** | IdentificadorService, ReVerificacionService |
| **Specification** | FormatoValido, UnicidadGlobal, DesvinculacionSegura, JustificacionSuficiente |

### 2.2. UML 2.5

**Diagramas utilizados:**

- **Class Diagram**: Estructura estática del modelo
- **Object Diagram**: Ejemplos de instanciación
- **Package Diagram**: Organización de módulos

### 2.3. Estándares Externos

| Estándar | Aplicación |
|----------|-----------|
| **ISO 11784/11785** | Formato y validación de microchips |
| **UELN Standard (WAHO)** | Formato y validación de UELN |
| **SENASA Res. 211/2019** | Validación oficial de microchips en Argentina |
| **FEI Regulations** | Validación de registros FEI |
| **W3C DID Core** | Identidad descentralizada en eventos |
| **RFC 4122** | UUID v4 para IDs internos |
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos de firma PQC |
| **RFC 3126** | LTV Archive |
| **RFC 3161** | Timestamp |
| **Ley 14.346 (AR)** | Bienestar animal, trazabilidad |
| **GDPR Art. 25** | Privacy by design |

---

## 3. Principios de Diseño del Modelo

### 3.1. Los 14 Principios

| # | Principio | Descripción | Implementación en UC04 |
|---|-----------|-------------|----------------------|
| **DM-UC04-1** | **Aggregate-Centric** | Equino es el aggregate root | Todas las operaciones CRUD pasan por Equino |
| **DM-UC04-2** | **Immutability by Default** | VOs son inmutables | Microchip, UELN, EstadoVerificacion son inmutables |
| **DM-UC04-3** | **Value Object Richness** | Conceptos del dominio son VOs | TipoIdentificador, EstadoVerificacion, JustificacionDesvinculacion |
| **DM-UC04-4** | **Explicit Invariants** | Invariantes de dominio explícitas | 22 invariantes documentadas |
| **DM-UC04-5** | **Domain Events** | Cambios emiten eventos | IdentificadorVinculado, Verificado, Actualizado, Desvinculado, ReVerificado |
| **DM-UC04-6** | **Privacy by Design** | Privacidad integrada en el modelo | Publication Firewall, PII encryption |
| **DM-UC04-7** | **Cryptographic Integrity** | Firmas PQC en datos críticos | FirmaHibrida VO en eventos |
| **DM-UC04-8** | **Versioning** | Cambios versionados | AtributoVersionado VO + optimistic locking |
| **DM-UC04-9** | **Append-Only Integrity** | Historial inmutable | HistorialIdentificadores con triggers de prevención |
| **DM-UC04-10** | **Regulatory Compliance** | Cumple regulaciones de identificación | ISO 11784/11785, UELN, SENASA |
| **DM-UC04-11** | **Interoperability** | Compatible con estándares externos | W3C DID, ISO, UELN, SENASA, FEI |
| **DM-UC04-12** | **Testability** | Modelo diseñable para testing | Métodos puros, sin side effects |
| **DM-UC04-13** | **Safe Unlinking** | Desvinculación con restricciones | Validación de único ID verificado + justificación |
| **DM-UC04-14** | **Graceful Fallback** | Fallback para APIs regulatorias | Flag pending_verification + re-verificación automática |

### 3.2. Comparación: Modelo UMA-01 vs. UMA-02 vs. UMA-03 vs. UMA-04

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 |
|---------|--------|--------|--------|--------|
| **Operación** | Crear | Crear | Actualizar + Migrar | **CRUD completo** |
| **Entidades** | 5 | 7 | 9 | **10** (+ OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion) |
| **VOs** | 8 | 11 | 12 | **10** (+ EstadoVerificacion, JustificacionDesvinculacion, -DIDProvisional, -Borrador) |
| **Domain Events** | 1 | 5 | 5 | **5** (Vinculado, Verificado, Actualizado, Desvinculado, ReVerificado) |
| **Repositories** | 1 | 1 | 1 | **2** (+ IdentificadorRepository) |
| **Factories** | 1 | 2 | 2 | **2** (IdentificadorFactory, HistorialFactory) |
| **Specifications** | 3 | 5 | 5 | **4** (FormatoValido, UnicidadGlobal, DesvinculacionSegura, JustificacionSuficiente) |

---

## 4. Contexto del Modelo en el EPIC

### 4.1. Posición del UC04 en el Modelo del EPIC

```plantuml
@startuml UC04_Model_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Contexto del Modelo UC04 en el EPIC 01 (疾風)

package "📦 EPIC 01: Modelo Completo" {
    rectangle "Equino (Aggregate Root)" as Equino
    rectangle "Identificador" as Identificador
    rectangle "Propietario" as Propietario
    rectangle "Genealogía" as Genealogia
    rectangle "DocumentoEquino" as Documento
    rectangle "AtributoVersionado" as Atributo
    rectangle "HistorialEstados" as HistorialEstados
    rectangle "CertificadoVital" as Certificado
}

package "🎯 UC04: Subconjunto Usado" {
    rectangle "Equino (gestión CRUD)" as EquinoUC
    rectangle "Identificador (CRUD)" as IdentificadorUC
    rectangle "HistorialIdentificadores (append-only)" as HistorialID
    rectangle "OrganismoCertificador" as Organismo
    rectangle "AlertaReVerificacion" as Alerta
    rectangle "SolicitudReVerificacion" as Solicitud
    rectangle "TipoIdentificador, EstadoVerificacion\nMicrochip, UELN, RegistroSENASA\nRegistroFEI, RegistroStudBook" as VOs
    rectangle "JustificacionDesvinculacion" as Justificacion
}

Equino --> EquinoUC : "Gestiona"
Identificador --> IdentificadorUC : "CRUD"
IdentificadorUC --> HistorialID : "Registra cambios"
IdentificadorUC --> Organismo : "Certificado por"
IdentificadorUC --> Alerta : "Programa re-verificación"
IdentificadorUC --> Solicitud : "Solicita re-verificación"
IdentificadorUC --> Justificacion : "Requiere para desvinculación"

note right of EquinoUC
  **UC04 usa:**
  - Equino (gestión CRUD)
  - Identificador (CRUD)
  - HistorialIdentificadores (append-only)
  - OrganismoCertificador
  - AlertaReVerificacion
  - SolicitudReVerificacion
end note

note bottom of VOs
  **Value Objects específicos:**
  - TipoIdentificador
  - EstadoVerificacion
  - Microchip (ISO 11784/11785)
  - UELN (WAHO)
  - RegistroSENASA, FEI, StudBook
  - JustificacionDesvinculacion
end note

@enduml
```

### 4.2. Diferencias entre Modelo Inicial y Final

| Aspecto | Modelo Inicial (UC04) | Modelo Final (EPIC) |
|---------|----------------------|---------------------|
| **Entidades** | 5 | 8+ (+ Certificate, AuditRecord) |
| **Value Objects** | 10 | 15+ (+ CertificadoVerificacion, ReVerificacionSchedule) |
| **Enumeraciones** | 7 | 10+ (+ TipoAlertaReVerificacion) |
| **Relaciones** | 18 | 25+ |
| **Invariantes** | 22 | 35+ |
| **Domain Events** | 5 | 20+ |

---

## 5. Diagrama de Clases Inicial (UML)

### 5.1. Diagrama Completo

```plantuml
@startuml UC04_Initial_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam classAttributeIconSize 0
skinparam class {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
}

title Modelo de Dominio Inicial — UC UMA-04: Gestionar Identificadores (疾風)

package "🐎 Aggregate: Equino" {
    class Equino <<Aggregate Root>> {
        - id: UUID
        - didDefinitivo: DIDDefinitivo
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
        - historialIdentificadores: HistorialIdentificadores[]
        - organismosCertificadores: OrganismoCertificador[]
        - alertasReVerificacion: AlertaReVerificacion[]
        - solicitudesReVerificacion: SolicitudReVerificacion[]
        + static load(id: UUID, repo: EquinoRepository): Result<Equino, Error>
        + vincularIdentificador(command: VincularIdentificadorCommand): Result<Identificador, Error>
        + verificarIdentificador(id: UUID, organismo: Organismo): Result<void, Error>
        + actualizarIdentificador(id: UUID, command: ActualizarIdentificadorCommand): Result<void, Error>
        + desvincularIdentificador(id: UUID, justificacion: JustificacionDesvinculacion): Result<void, Error>
        + solicitarReVerificacion(id: UUID, tipo: TipoSolicitud): Result<SolicitudReVerificacion, Error>
        + procesarReVerificacion(id: UUID, resultado: ResultadoReVerificacion): Result<void, Error>
        + consultarHistorial(filtros: FiltrosHistorial): Result<HistorialIdentificadores[], Error>
        + getEventos(): DomainEvent[]
        + clearEventos(): void
    }
}

package "🔗 Entity: Identificador" {
    class Identificador <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - tipo: TipoIdentificador
        - valor: string
        - estadoVerificacion: EstadoVerificacion
        - organismoCertificador: OrganismoCertificador?
        - fechaVinculacion: DateTime
        - fechaVerificacion: DateTime?
        - fechaProximaReVerificacion: DateTime?
        - esPrincipal: boolean
        - metadata: JSONB?
        - version: integer
        - activo: boolean
        - deletedAt: DateTime?
        + static crear(command: VincularIdentificadorCommand): Result<Identificador, Error>
        + verificar(organismo: Organismo): Result<void, Error>
        + actualizar(command: ActualizarIdentificadorCommand): Result<void, Error>
        + desvincular(justificacion: JustificacionDesvinculacion): Result<void, Error>
        + esVerificado(): boolean
        + estaPendiente(): boolean
        + haFallado(): boolean
        + requiereReVerificacion(): boolean
    }
}

package "📊 Entity: HistorialIdentificadores" {
    class HistorialIdentificadores <<Entity>> {
        - id: UUID
        - equinoId: UUID
        - identificadorId: UUID
        - tipoCambio: TipoCambioHistorialEnum
        - datosAnteriores: JSONB?
        - datosNuevos: JSONB
        - justificacion: string?
        - actorDID: DID
        - fechaCambio: DateTime
        - firmaPQC: FirmaHibrida
        + static crear(tipoCambio: TipoCambio, datosAnteriores, datosNuevos, justificacion): Result<HistorialIdentificadores, Error>
        + esInmutable(): boolean
    }
}

package "🏛️ Entity: OrganismoCertificador" {
    class OrganismoCertificador <<Entity>> {
        - id: UUID
        - nombre: string
        - tipo: OrganismoCertificadorEnum
        - pais: string
        - apiEndpoint: string?
        - apiVersion: string?
        - activo: boolean
        - fechaUltimaVerificacion: DateTime?
        + static crear(nombre: string, tipo: OrganismoCertificadorEnum): Result<OrganismoCertificador, Error>
        + verificarIdentificador(valor: string): Promise<Result<VerificacionResponse, Error>>
        + estaDisponible(): boolean
    }
}

package "⏰ Entity: AlertaReVerificacion" {
    class AlertaReVerificacion <<Entity>> {
        - id: UUID
        - identificadorId: UUID
        - equinoId: UUID
        - fechaProgramada: DateTime
        - fechaEjecucion: DateTime?
        - estado: EstadoAlertaEnum
        - resultado: ResultadoReVerificacionEnum?
        - reintentos: integer
        + static crear(identificadorId: UUID, fechaProgramada: DateTime): Result<AlertaReVerificacion, Error>
        + ejecutar(): Result<void, Error>
        + reprogramar(nuevaFecha: DateTime): Result<void, Error>
        + cancelar(): Result<void, Error>
    }
}

package "📝 Entity: SolicitudReVerificacion" {
    class SolicitudReVerificacion <<Entity>> {
        - id: UUID
        - identificadorId: UUID
        - equinoId: UUID
        - tipo: TipoSolicitudReVerificacionEnum
        - actorDID: DID
        - fechaSolicitud: DateTime
        - fechaProcesamiento: DateTime?
        - estado: EstadoSolicitudEnum
        - resultado: ResultadoReVerificacionEnum?
        + static crear(identificadorId: UUID, tipo: TipoSolicitud, actorDID: DID): Result<SolicitudReVerificacion, Error>
        + procesar(resultado: ResultadoReVerificacion): Result<void, Error>
    }
}

package "🆔 Value Objects" {
    class TipoIdentificador <<Value Object>> {
        - valor: TipoIdentificadorEnum
        + static crear(valor: TipoIdentificadorEnum): Result<TipoIdentificador, Error>
        + validar(): boolean
        + getFormatoRegex(): string
        + getValidadorEspecifico(): Validator
    }
    
    class EstadoVerificacion <<Value Object>> {
        - valor: EstadoVerificacionEnum
        - fechaCambio: DateTime
        - razon: string?
        + static crear(valor: EstadoVerificacionEnum): Result<EstadoVerificacion, Error>
        + esVerificado(): boolean
        + esPendiente(): boolean
        + haFallado(): boolean
        + transicionesPermitidas(): EstadoVerificacionEnum[]
    }
    
    class Microchip <<Value Object>> {
        - numero: string
        + static crear(numero: string): Result<Microchip, Error>
        + validar(): boolean
        + validarChecksumLuhn(): boolean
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
    
    class RegistroSENASA <<Value Object>> {
        - numero: string
        + static crear(numero: string): Result<RegistroSENASA, Error>
        + validar(): boolean
    }
    
    class RegistroFEI <<Value Object>> {
        - numero: string
        + static crear(numero: string): Result<RegistroFEI, Error>
        + validar(): boolean
    }
    
    class RegistroStudBook <<Value Object>> {
        - numero: string
        - studBook: string
        + static crear(numero: string, studBook: string): Result<RegistroStudBook, Error>
        + validar(): boolean
    }
    
    class JustificacionDesvinculacion <<Value Object>> {
        - texto: string
        - actorDID: DID
        - fecha: DateTime
        + static crear(texto: string, actorDID: DID): Result<JustificacionDesvinculacion, Error>
        + validar(): boolean
        + tieneLongitudMinima(): boolean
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
}

package "🎭 Enumeraciones" {
    enum TipoIdentificadorEnum {
        Microchip
        UELN
        RegistroSENASA
        RegistroFEI
        RegistroStudBook
        NombreRegistrado
        Tattoo
        Otro
    }
    
    enum EstadoVerificacionEnum {
        Pendiente
        Verificado
        VerificacionFallida
        PendienteReVerificacion
        ReVerificacionFallida
        Desvinculado
    }
    
    enum OrganismoCertificadorEnum {
        SENASA
        StudBook
        FEI
        Veterinario
        LaboratorioDNA
        Otro
    }
    
    enum TipoCambioHistorialEnum {
        Vinculacion
        Verificacion
        Actualizacion
        Desvinculacion
        ReVerificacion
        CambioEstado
    }
    
    enum TipoSolicitudReVerificacionEnum {
        Automatica
        Manual
        Regulatoria
    }
    
    enum EstadoAlertaEnum {
        Pendiente
        Ejecutada
        Fallida
        Cancelada
    }
    
    enum EstadoSolicitudEnum {
        Pendiente
        Procesada
        Fallida
        Cancelada
    }
    
    enum ResultadoReVerificacionEnum {
        Exitoso
        Fallido
        OrganismoNoDisponible
        Timeout
        ErrorTecnico
    }
    
    enum MotivoDesvinculacionEnum {
        ErrorVinculacion
        IdentificadorObsoleto
        DuplicadoDetectado
        SolicitadoPropietario
        OrdenJudicial
        Otro
    }
}

package "🎪 Domain Events" {
    class IdentificadorVinculado <<Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + tipo: TipoIdentificador
        + valor: string
        + organismoCertificador: OrganismoCertificador?
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class IdentificadorVerificado <<Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + organismo: OrganismoCertificador
        + fechaVerificacion: DateTime
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class IdentificadorActualizado <<Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + camposActualizados: string[]
        + datosAnteriores: JSONB
        + datosNuevos: JSONB
        + justificacion: string
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class IdentificadorDesvinculado <<Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + tipo: TipoIdentificador
        + valor: string
        + justificacion: JustificacionDesvinculacion
        + actorDID: DID
        + timestamp: DateTime
    }
    
    class IdentificadorReVerificado <<Event>> {
        + equinoId: UUID
        + identificadorId: UUID
        + tipo: TipoSolicitud
        + resultado: ResultadoReVerificacion
        + fechaReVerificacion: DateTime
        + actorDID: DID
        + timestamp: DateTime
    }
}

' Relaciones
Equino "1" *-- "0..*" Identificador : "tiene"
Equino "1" *-- "0..*" HistorialIdentificadores : "registra"
Equino "1" *-- "0..*" OrganismoCertificador : "certificado por"
Equino "1" *-- "0..*" AlertaReVerificacion : "programa"
Equino "1" *-- "0..*" SolicitudReVerificacion : "solicita"

Identificador "1" -- "1" TipoIdentificador : "tiene tipo"
Identificador "1" -- "1" EstadoVerificacion : "tiene estado"
Identificador "0..1" -- "0..1" Microchip : "puede ser"
Identificador "0..1" -- "0..1" UELN : "puede ser"
Identificador "0..1" -- "0..1" RegistroSENASA : "puede ser"
Identificador "0..1" -- "0..1" RegistroFEI : "puede ser"
Identificador "0..1" -- "0..1" RegistroStudBook : "puede ser"
Identificador "0..1" -- "0..1" OrganismoCertificador : "certificado por"
Identificador "0..1" -- "0..*" HistorialIdentificadores : "historial"
Identificador "0..1" -- "0..*" AlertaReVerificacion : "alertas"
Identificador "0..1" -- "0..*" SolicitudReVerificacion : "solicitudes"

HistorialIdentificadores "1" -- "1" FirmaHibrida : "firmado con"

Equino ..> IdentificadorVinculado : "emite"
Equino ..> IdentificadorVerificado : "emite"
Equino ..> IdentificadorActualizado : "emite"
Equino ..> IdentificadorDesvinculado : "emite"
Equino ..> IdentificadorReVerificado : "emite"

note right of Equino
  **Aggregate Root:**
  - Controla CRUD de identificadores
  - Emite eventos de dominio
  - Firma con PQC + LTV
  - Versionado con optimistic locking
  - Estado vital: Activo
end note

note right of Identificador
  **Entity Principal:**
  - CRUD completo
  - Estados de verificación
  - Soft delete
  - Versionado
end note

note right of HistorialIdentificadores
  **Append-Only:**
  - Inmutable
  - Triggers de prevención
  - Compliance ISO 27001
  - Audit trail completo
end note

note right of JustificacionDesvinculacion
  **Desvinculación Segura:**
  - Mínimo 50 caracteres
  - Actor identificado
  - Fecha registrada
  - Audit trail
end note

@enduml
```

---

## 6. Aggregate Root: Equino (con gestión de identificadores)

### 6.1. Descripción

**Equino** es el **Aggregate Root** del caso de uso UMA-04. Representa un equino ya identificado (estado vital `Activo`) sobre el cual se gestionan los identificadores mediante operaciones CRUD completas. El aggregate controla todas las transacciones relacionadas con identificadores, incluyendo vinculación, verificación, actualización, desvinculación, re-verificación y consulta de historial.

**Responsabilidades:**

1. Gestionar el ciclo de vida CRUD completo de identificadores
2. Validar invariantes de dominio antes de cada operación
3. Controlar el versionado con optimistic locking
4. Emitir eventos de dominio para cada cambio
5. Mantener historial inmutable de todos los cambios
6. Coordinar re-verificaciones periódicas
7. Validar desvinculaciones seguras
8. Integrar con UMA-05 para detección de duplicados
9. Firmar cambios con PQC + LTV
10. Controlar visibilidad y privacidad

### 6.2. Atributos

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador interno único | UUID v4 |
| `didDefinitivo` | DIDDefinitivo | ✅ | DID definitivo (post-UMA-03) | W3C DID Core |
| `nombre` | string | ✅ | Nombre del equino | 1-100 chars |
| `raza` | string? | ❌ | Raza del equino | Catálogo de razas |
| `sexo` | Sexo | ✅ | Sexo biológico | Macho/Hembra/Capon |
| `fechaNacimiento` | Date? | ❌ | Fecha de nacimiento | No futura, no < 1950 |
| `capa` | string? | ❌ | Color/pelaje | Catálogo de capas |
| `estadoVital` | EstadoVital | ✅ | Estado en ciclo de vida | Siempre `Activo` en UC04 |
| `tenantId` | UUID | ✅ | Identificador de santuario/organización | UUID v4 |
| `version` | integer | ✅ | Versión del aggregate (optimistic locking) | >= 0 |
| `createdAt` | DateTime | ✅ | Fecha de creación | Auto-generado |
| `updatedAt` | DateTime | ✅ | Fecha de última actualización | Auto-generado |
| `deletedAt` | DateTime? | ❌ | Fecha de eliminación (soft delete) | Null si no eliminado |
| `identificadores` | Identificador[] | ✅ | Lista de identificadores | Al menos 1 verificado |
| `historialIdentificadores` | HistorialIdentificadores[] | ✅ | Historial de cambios | Append-only |
| `organismosCertificadores` | OrganismoCertificador[] | ✅ | Organismos que certifican | Catálogo |
| `alertasReVerificacion` | AlertaReVerificacion[] | ✅ | Alertas programadas | Cada 12 meses |
| `solicitudesReVerificacion` | SolicitudReVerificacion[] | ✅ | Solicitudes de re-verificación | On-demand |

### 6.3. Métodos

| Método | Descripción | Parámetros | Retorno | Excepciones |
|--------|-------------|-----------|---------|-------------|
| `load(id, repo)` | Factory method para cargar equino | UUID, EquinoRepository | Result<Equino, Error> | EquinoNoEncontradoError |
| `vincularIdentificador(command)` | Vincular nuevo identificador | VincularIdentificadorCommand | Result<Identificador, Error> | FormatoInvalidoError, DuplicadoError, LegalHoldError |
| `verificarIdentificador(id, organismo)` | Verificar identificador con organismo | UUID, Organismo | Result<void, Error> | IdentificadorNoEncontradoError, OrganismoNoDisponibleError |
| `actualizarIdentificador(id, command)` | Actualizar datos de identificador | UUID, ActualizarIdentificadorCommand | Result<void, Error> | CampoNoPermitidoError, JustificacionInsuficienteError |
| `desvincularIdentificador(id, justificacion)` | Desvincular identificador con restricciones | UUID, JustificacionDesvinculacion | Result<void, Error> | UnsafeUnlinkError, JustificacionInsuficienteError |
| `solicitarReVerificacion(id, tipo)` | Solicitar re-verificación manual | UUID, TipoSolicitud | Result<SolicitudReVerificacion, Error> | IdentificadorNoVerificadoError |
| `procesarReVerificacion(id, resultado)` | Procesar resultado de re-verificación | UUID, ResultadoReVerificacion | Result<void, Error> | ResultadoInvalidoError |
| `consultarHistorial(filtros)` | Consultar historial de cambios | FiltrosHistorial | Result<HistorialIdentificadores[], Error> | FiltrosInvalidosError |
| `getEventos()` | Obtener eventos de dominio pendientes | — | DomainEvent[] | — |
| `clearEventos()` | Limpiar eventos de dominio | — | void | — |

### 6.4. Invariantes

| ID | Invariante | Descripción | Validación |
|----|-----------|-------------|------------|
| **INV-UC04-001** | Estado vital Activo | Equino debe estar en estado `Activo` para gestionar identificadores | `estadoVital == Activo` |
| **INV-UC04-002** | Al menos un identificador verificado | Equino debe tener al menos un identificador verificado | `identificadores.filter(i => i.verificado).length >= 1` |
| **INV-UC04-003** | Unicidad global de identificadores | No pueden existir dos identificadores iguales (tipo + valor) | `identificadores.uniqueBy(i => i.tipo + i.valor)` |
| **INV-UC04-004** | Formato válido por tipo | Cada identificador debe cumplir formato según su tipo | `identificadores.all(i => i.tipo.validar(i.valor))` |
| **INV-UC04-005** | Historial inmutable | El historial de identificadores no puede modificarse | `historialIdentificadores.isAppendOnly()` |
| **INV-UC04-006** | Desvinculación segura | No se puede desvincular el único identificador verificado | `identificadores.verificados.length > 1 OR no es el único verificado` |
| **INV-UC04-007** | Justificación obligatoria | Toda desvinculación debe tener justificación >= 50 chars | `justificacion.texto.length >= 50` |
| **INV-UC04-008** | Versionado positivo | Versión debe ser >= 0 | `version >= 0` |
| **INV-UC04-009** | Timestamps consistentes | `createdAt <= updatedAt` | `createdAt <= updatedAt` |
| **INV-UC04-010** | Tenant isolation | Equino pertenece a un único tenant | `tenantId` debe existir |
| **INV-UC04-011** | Sin Legal Hold activo | No debe haber Legal Hold activo para gestionar identificadores | `!legalHoldActivo` |
| **INV-UC04-012** | Re-verificación programada | Cada identificador verificado debe tener próxima re-verificación | `identificadores.verificados.all(i => i.fechaProximaReVerificacion != null)` |
| **INV-UC04-013** | Organismos válidos | Los organismos certificadores deben estar en catálogo | `organismosCertificadores.all(o => o.tipo in OrganismoCertificadorEnum)` |
| **INV-UC04-014** | Soft delete preservado | Los identificadores desvinculados deben preservarse (soft delete) | `identificadores.desvinculados.all(i => i.deletedAt != null)` |
| **INV-UC04-015** | Eventos sellados | Todos los eventos de dominio deben estar sellados con PQC | `eventos.all(e => e.firmaPQC.valida())` |
| **INV-UC04-016** | Audit trail completo | Todos los cambios deben estar registrados en historial | `historialIdentificadores.length >= cambiosRealizados` |
| **INV-UC04-017** | Optimistic locking | El version debe coincidir con el de la BD | `version == dbVersion` |
| **INV-UC04-018** | Integración UMA-05 | Detección de duplicados fuzzy debe ejecutarse | `UMA05Integration.check(duplicados)` |
| **INV-UC04-019** | Fallback regulatorio | Si organismo falla, flag `pending_verification` | `identificadores.pendientes.all(i => i.estado == Pendiente)` |
| **INV-UC04-020** | PII encryption | Campos PII deben estar cifrados | `encryption.check(PII)` |
| **INV-UC04-021** | Publication firewall | Perfiles públicos deben sanitizar PII | `publicProfile.sanitize(PII)` |
| **INV-UC04-022** | Consentimiento vigente | Actor debe tener consentimiento para gestionar | `consent.check(actor, equino)` |

---

## 7. Entidades del UC

### 7.1. Identificador

**Descripción:** Representa un identificador único vinculado a un equino identificado. Es la entidad principal del UC04 y soporta operaciones CRUD completas con estados de verificación, versionado y soft delete.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único del registro | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `tipo` | TipoIdentificador | ✅ | Tipo de identificador | Enum válido |
| `valor` | string | ✅ | Valor del identificador | Según tipo |
| `estadoVerificacion` | EstadoVerificacion | ✅ | Estado de verificación | Enum válido |
| `organismoCertificador` | OrganismoCertificador? | ❌ | Organismo que certificó | Si aplica |
| `fechaVinculacion` | DateTime | ✅ | Fecha en que se vinculó | No futura |
| `fechaVerificacion` | DateTime? | ❌ | Fecha de última verificación | >= fechaVinculacion |
| `fechaProximaReVerificacion` | DateTime? | ❌ | Fecha de próxima re-verificación | fechaVerificacion + 12 meses |
| `esPrincipal` | boolean | ✅ | Si es el identificador principal | Default: false |
| `metadata` | JSONB? | ❌ | Datos adicionales específicos del tipo | JSON válido |
| `version` | integer | ✅ | Versión del identificador (optimistic locking) | >= 0 |
| `activo` | boolean | ✅ | Si el identificador está activo | Default: true |
| `deletedAt` | DateTime? | ❌ | Fecha de desvinculación (soft delete) | Null si activo |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(command)` | Factory method | VincularIdentificadorCommand | Result<Identificador, Error> |
| `verificar(organismo)` | Marcar como verificado | Organismo | Result<void, Error> |
| `actualizar(command)` | Actualizar datos permitidos | ActualizarIdentificadorCommand | Result<void, Error> |
| `desvincular(justificacion)` | Desvincular con restricciones | JustificacionDesvinculacion | Result<void, Error> |
| `esVerificado()` | Verificar si está verificado | — | boolean |
| `estaPendiente()` | Verificar si está pendiente | — | boolean |
| `haFallado()` | Verificar si ha fallado | — | boolean |
| `requiereReVerificacion()` | Verificar si requiere re-verificación | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ID-001** | Unicidad por tipo y valor | No dos identificadores activos del mismo tipo y valor para el mismo equino |
| **INV-ID-002** | Formato válido | Valor debe cumplir formato según tipo |
| **INV-ID-003** | Fecha consistente | `fechaVinculacion <= fechaVerificacion` |
| **INV-ID-004** | Estado válido | Estado debe ser uno de los valores permitidos |
| **INV-ID-005** | Organismo válido | Si estado = Verificado, organismo debe estar presente |
| **INV-ID-006** | Versión positiva | Versión debe ser >= 0 |
| **INV-ID-007** | Soft delete preservado | Si deletedAt != null, activo = false |
| **INV-ID-008** | Re-verificación programada | Si estado = Verificado, fechaProximaReVerificacion != null |

---

### 7.2. HistorialIdentificadores

**Descripción:** Representa el historial inmutable de todos los cambios de identificadores. Es una entidad append-only con triggers de prevención de UPDATE y DELETE para garantizar integridad regulatoria.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `identificadorId` | UUID | ✅ | FK a Identificador | UUID válido |
| `tipoCambio` | TipoCambioHistorialEnum | ✅ | Tipo de cambio | Enum válido |
| `datosAnteriores` | JSONB? | ❌ | Datos antes del cambio | JSON válido |
| `datosNuevos` | JSONB | ✅ | Datos después del cambio | JSON válido |
| `justificacion` | string? | ❌ | Justificación del cambio | Mín 50 chars si desvinculación |
| `actorDID` | DID | ✅ | DID del actor que realizó el cambio | W3C DID |
| `fechaCambio` | DateTime | ✅ | Fecha del cambio | No futura |
| `firmaPQC` | FirmaHibrida | ✅ | Firma criptográfica | PQC válida |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(tipoCambio, datosAnteriores, datosNuevos, justificacion)` | Factory method | TipoCambio, JSONB?, JSONB, string? | Result<HistorialIdentificadores, Error> |
| `esInmutable()` | Verificar inmutabilidad | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-HIST-001** | Append-only | No se permiten UPDATE ni DELETE |
| **INV-HIST-002** | Firma PQC | Toda entrada debe tener firma PQC válida |
| **INV-HIST-003** | Actor identificado | El actor que realizó el cambio debe estar identificado |
| **INV-HIST-004** | Fecha consistente | Fecha de cambio debe ser no futura |
| **INV-HIST-005** | Justificación para desvinculación | Si tipo = Desvinculacion, justificación obligatoria >= 50 chars |

---

### 7.3. OrganismoCertificador

**Descripción:** Representa un organismo externo que certifica identificadores (SENASA, Stud Book, FEI, etc.).

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `nombre` | string | ✅ | Nombre del organismo | 1-255 chars |
| `tipo` | OrganismoCertificadorEnum | ✅ | Tipo de organismo | Enum válido |
| `pais` | string | ✅ | País del organismo | ISO 3166-1 alpha-3 |
| `apiEndpoint` | string? | ❌ | Endpoint de API | URL válida |
| `apiVersion` | string? | ❌ | Versión de API | Semver |
| `activo` | boolean | ✅ | Si el organismo está activo | Default: true |
| `fechaUltimaVerificacion` | DateTime? | ❌ | Fecha de última verificación | No futura |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(nombre, tipo)` | Factory method | string, OrganismoCertificadorEnum | Result<OrganismoCertificador, Error> |
| `verificarIdentificador(valor)` | Verificar identificador | string | Promise<Result<VerificacionResponse, Error>> |
| `estaDisponible()` | Verificar disponibilidad | — | boolean |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ORG-001** | Tipo válido | Tipo debe ser uno de los valores permitidos |
| **INV-ORG-002** | País válido | País debe ser código ISO 3166-1 alpha-3 |
| **INV-ORG-003** | API endpoint válido | Si presente, debe ser URL válida |
| **INV-ORG-004** | Fecha consistente | fechaUltimaVerificacion <= NOW |

---

### 7.4. AlertaReVerificacion

**Descripción:** Representa una alerta programada para re-verificación automática de un identificador cada 12 meses.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `identificadorId` | UUID | ✅ | FK a Identificador | UUID válido |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `fechaProgramada` | DateTime | ✅ | Fecha programada | No pasada |
| `fechaEjecucion` | DateTime? | ❌ | Fecha de ejecución real | >= fechaProgramada |
| `estado` | EstadoAlertaEnum | ✅ | Estado de la alerta | Enum válido |
| `resultado` | ResultadoReVerificacionEnum? | ❌ | Resultado de la re-verificación | Enum válido |
| `reintentos` | integer | ✅ | Número de reintentos | >= 0 |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(identificadorId, fechaProgramada)` | Factory method | UUID, DateTime | Result<AlertaReVerificacion, Error> |
| `ejecutar()` | Ejecutar alerta | — | Result<void, Error> |
| `reprogramar(nuevaFecha)` | Reprogramar alerta | DateTime | Result<void, Error> |
| `cancelar()` | Cancelar alerta | — | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-ALERT-001** | Fecha programada futura | fechaProgramada debe ser > NOW |
| **INV-ALERT-002** | Fecha ejecución consistente | fechaEjecucion >= fechaProgramada |
| **INV-ALERT-003** | Estado válido | Estado debe ser uno de los valores permitidos |
| **INV-ALERT-004** | Resultado solo si ejecutada | Si estado != Ejecutada, resultado debe ser null |

---

### 7.5. SolicitudReVerificacion

**Descripción:** Representa una solicitud de re-verificación manual de un identificador.

**Atributos:**

| Atributo | Tipo | Obligatorio | Descripción | Validación |
|----------|------|-------------|-------------|------------|
| `id` | UUID | ✅ | Identificador único | UUID v4 |
| `identificadorId` | UUID | ✅ | FK a Identificador | UUID válido |
| `equinoId` | UUID | ✅ | FK a Equino | UUID válido |
| `tipo` | TipoSolicitudReVerificacionEnum | ✅ | Tipo de solicitud | Enum válido |
| `actorDID` | DID | ✅ | DID del actor que solicitó | W3C DID |
| `fechaSolicitud` | DateTime | ✅ | Fecha de solicitud | No futura |
| `fechaProcesamiento` | DateTime? | ❌ | Fecha de procesamiento | >= fechaSolicitud |
| `estado` | EstadoSolicitudEnum | ✅ | Estado de la solicitud | Enum válido |
| `resultado` | ResultadoReVerificacionEnum? | ❌ | Resultado de la re-verificación | Enum válido |

**Métodos:**

| Método | Descripción | Parámetros | Retorno |
|--------|-------------|-----------|---------|
| `crear(identificadorId, tipo, actorDID)` | Factory method | UUID, TipoSolicitud, DID | Result<SolicitudReVerificacion, Error> |
| `procesar(resultado)` | Procesar solicitud | ResultadoReVerificacion | Result<void, Error> |

**Invariantes:**

| ID | Invariante | Descripción |
|----|-----------|-------------|
| **INV-SOL-001** | Actor identificado | actorDID debe ser DID válido |
| **INV-SOL-002** | Fecha procesamiento consistente | fechaProcesamiento >= fechaSolicitud |
| **INV-SOL-003** | Estado válido | Estado debe ser uno de los valores permitidos |
| **INV-SOL-004** | Resultado solo si procesada | Si estado != Procesada, resultado debe ser null |

---

## 8. Value Objects del UC

### 8.1. TipoIdentificador

**Descripción:** Representa el tipo de identificador con validación específica por tipo.

**Valores:**

| Valor | Descripción | Formato | Validación |
|-------|-------------|---------|------------|
| `Microchip` | Microchip físico ISO 11784/11785 | 15 dígitos numéricos | Checksum Luhn |
| `UELN` | Universal Equine Life Number | 15 chars alfanuméricos | [País 3][Raza 3][Serial 9] |
| `RegistroSENASA` | Registro oficial SENASA | SEN-YYYY-NNNNN | Regex |
| `RegistroFEI` | Registro FEI | FEI-XXX-NNNNN | Regex |
| `RegistroStudBook` | Registro Stud Book | Variable por Stud Book | Específico |
| `NombreRegistrado` | Nombre oficial registrado | 1-100 chars alfanuméricos | Length |
| `Tattoo` | Tatuaje identificador | Alfanumérico | Específico |
| `Otro` | Otro tipo | Variable | Custom |

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | TipoIdentificadorEnum | Valor del tipo | Enum válido |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor)` | Factory method | Result<TipoIdentificador, Error> |
| `validar()` | Validar tipo | boolean |
| `getFormatoRegex()` | Obtener regex de formato | string |
| `getValidadorEspecifico()` | Obtener validador específico | Validator |

---

### 8.2. EstadoVerificacion

**Descripción:** Representa el estado de verificación de un identificador.

**Valores:**

| Valor | Descripción | Transiciones Válidas |
|-------|-------------|---------------------|
| `Pendiente` | Identificador vinculado pero no verificado | → Verificado, → VerificacionFallida |
| `Verificado` | Identificador verificado por organismo | → PendienteReVerificacion, → Desvinculado |
| `VerificacionFallida` | Verificación falló | → Pendiente (re-intento) |
| `PendienteReVerificacion` | Requiere re-verificación | → Verificado, → ReVerificacionFallida |
| `ReVerificacionFallida` | Re-verificación falló | → PendienteReVerificacion (re-intento) |
| `Desvinculado` | Identificador desvinculado | — (estado final) |

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `valor` | EstadoVerificacionEnum | Valor del estado | Enum válido |
| `fechaCambio` | DateTime | Fecha del último cambio | No futura |
| `razon` | string? | Razón del cambio | Máx 500 chars |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(valor)` | Factory method | Result<EstadoVerificacion, Error> |
| `esVerificado()` | Verificar si está verificado | boolean |
| `esPendiente()` | Verificar si está pendiente | boolean |
| `haFallado()` | Verificar si ha fallado | boolean |
| `transicionesPermitidas()` | Obtener transiciones válidas | EstadoVerificacionEnum[] |
| `esTransicionValida(nuevo)` | Validar transición | boolean |

---

### 8.3. Microchip

**Descripción:** Representa un microchip físico según ISO 11784/11785 (15 dígitos numéricos con checksum Luhn).

**Formato:** `[Código País 3][Código Fabricante 4][Número Serial 8]`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `numero` | string | Número de microchip | 15 dígitos numéricos |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(numero)` | Factory method | Result<Microchip, Error> |
| `validar()` | Validar formato y checksum | boolean |
| `validarChecksumLuhn()` | Validar checksum Luhn | boolean |
| `getCodigoPais()` | Obtener código de país | string (3 chars) |
| `getCodigoFabricante()` | Obtener código de fabricante | string (4 chars) |
| `getNumeroSerial()` | Obtener número serial | string (8 chars) |

**Ejemplo:**

```typescript
const microchip = Microchip.crear('032123456789012');
console.log(microchip.getCodigoPais()); // "032" (Argentina)
console.log(microchip.getCodigoFabricante()); // "1234"
console.log(microchip.getNumeroSerial()); // "56789012"
console.log(microchip.validarChecksumLuhn()); // true
```

---

### 8.4. UELN

**Descripción:** Representa un número de vida universal según UELN Standard (WAHO).

**Formato:** `[Código País 3][Código Raza 3][Número Secuencial 9]`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `codigo` | string | Código UELN completo | 15 chars alfanuméricos |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(codigo)` | Factory method | Result<UELN, Error> |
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

### 8.5. RegistroSENASA

**Descripción:** Representa un registro oficial de SENASA.

**Formato:** `SEN-YYYY-NNNNN`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `numero` | string | Número de registro | Regex `^SEN-\d{4}-\d{5}$` |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(numero)` | Factory method | Result<RegistroSENASA, Error> |
| `validar()` | Validar formato | boolean |

---

### 8.6. RegistroFEI

**Descripción:** Representa un registro oficial de FEI.

**Formato:** `FEI-XXX-NNNNN`

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `numero` | string | Número de registro | Regex `^FEI-[A-Z]{3}-\d{5}$` |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(numero)` | Factory method | Result<RegistroFEI, Error> |
| `validar()` | Validar formato | boolean |

---

### 8.7. RegistroStudBook

**Descripción:** Representa un registro oficial de Stud Book.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `numero` | string | Número de registro | Variable por Stud Book |
| `studBook` | string | Nombre del Stud Book | Catálogo de Stud Books |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(numero, studBook)` | Factory method | Result<RegistroStudBook, Error> |
| `validar()` | Validar formato | boolean |

---

### 8.8. JustificacionDesvinculacion

**Descripción:** Representa la justificación obligatoria para desvincular un identificador.

**Atributos:**

| Atributo | Tipo | Descripción | Validación |
|----------|------|-------------|------------|
| `texto` | string | Texto de justificación | Mín 50 caracteres |
| `actorDID` | DID | DID del actor que justifica | W3C DID válido |
| `fecha` | DateTime | Fecha de justificación | No futura |

**Métodos:**

| Método | Descripción | Retorno |
|--------|-------------|---------|
| `crear(texto, actorDID)` | Factory method | Result<JustificacionDesvinculacion, Error> |
| `validar()` | Validar justificación | boolean |
| `tieneLongitudMinima()` | Verificar longitud mínima | boolean |

**Ejemplo:**

```typescript
const justificacion = JustificacionDesvinculacion.crear(
  'El microchip original fue reemplazado debido a migración del dispositivo. El nuevo microchip fue implantado por el veterinario certificado el día de hoy.',
  'did:hayate:coordinador-456'
);
console.log(justificacion.tieneLongitudMinima()); // true (>= 50 chars)
```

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

**Descripción:** Representa un cambio en un atributo del identificador, con versionado y audit trail.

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

## 9. Enumeraciones

### 9.1. TipoIdentificadorEnum

| Valor | Descripción | Formato | Ejemplo |
|-------|-------------|---------|---------|
| `Microchip` | Microchip físico ISO 11784/11785 | 15 dígitos numéricos | `032123456789012` |
| `UELN` | Universal Equine Life Number | 15 chars alfanuméricos | `ARG001234567890` |
| `RegistroSENASA` | Registro oficial SENASA | SEN-YYYY-NNNNN | `SEN-2026-00142` |
| `RegistroFEI` | Registro oficial FEI | FEI-XXX-NNNNN | `FEI-ARG-12345` |
| `RegistroStudBook` | Registro oficial Stud Book | Variable | `SB-ARG-12345` |
| `NombreRegistrado` | Nombre oficial registrado | 1-100 chars | `Relámpago del Sur` |
| `Tattoo` | Tatuaje identificador | Alfanumérico | `TAT-12345` |
| `Otro` | Otro tipo | Variable | `CUSTOM-123` |

### 9.2. EstadoVerificacionEnum

| Valor | Descripción | Transiciones Válidas |
|-------|-------------|---------------------|
| `Pendiente` | Vinculado pero no verificado | → Verificado, → VerificacionFallida |
| `Verificado` | Verificado por organismo | → PendienteReVerificacion, → Desvinculado |
| `VerificacionFallida` | Verificación falló | → Pendiente (re-intento) |
| `PendienteReVerificacion` | Requiere re-verificación | → Verificado, → ReVerificacionFallida |
| `ReVerificacionFallida` | Re-verificación falló | → PendienteReVerificacion (re-intento) |
| `Desvinculado` | Desvinculado (estado final) | — |

### 9.3. OrganismoCertificadorEnum

| Valor | Descripción | Ejemplo |
|-------|-------------|---------|
| `SENASA` | Servicio Nacional de Sanidad y Calidad Agroalimentaria | SENASA Argentina |
| `StudBook` | Registro genealógico oficial | Stud Book Argentino |
| `FEI` | Fédération Équestre Internationale | FEI |
| `Veterinario` | Veterinario certificado | Dr. Carlos Pérez |
| `LaboratorioDNA` | Laboratorio de análisis DNA | Lab DNA Argentina |
| `Otro` | Otro organismo | Custom |

### 9.4. TipoCambioHistorialEnum

| Valor | Descripción |
|-------|-------------|
| `Vinculacion` | Identificador vinculado |
| `Verificacion` | Identificador verificado |
| `Actualizacion` | Datos actualizados |
| `Desvinculacion` | Identificador desvinculado |
| `ReVerificacion` | Re-verificación ejecutada |
| `CambioEstado` | Estado de verificación cambiado |

### 9.5. TipoSolicitudReVerificacionEnum

| Valor | Descripción |
|-------|-------------|
| `Automatica` | Re-verificación programada cada 12 meses |
| `Manual` | Re-verificación solicitada por usuario |
| `Regulatoria` | Re-verificación requerida por regulador |

### 9.6. EstadoAlertaEnum

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Alerta programada, no ejecutada |
| `Ejecutada` | Alerta ejecutada exitosamente |
| `Fallida` | Alerta ejecutada con fallo |
| `Cancelada` | Alerta cancelada |

### 9.7. EstadoSolicitudEnum

| Valor | Descripción |
|-------|-------------|
| `Pendiente` | Solicitud creada, no procesada |
| `Procesada` | Solicitud procesada exitosamente |
| `Fallida` | Solicitud procesada con fallo |
| `Cancelada` | Solicitud cancelada |

### 9.8. ResultadoReVerificacionEnum

| Valor | Descripción |
|-------|-------------|
| `Exitoso` | Re-verificación exitosa |
| `Fallido` | Re-verificación falló |
| `OrganismoNoDisponible` | Organismo no disponible |
| `Timeout` | Timeout en comunicación |
| `ErrorTecnico` | Error técnico |

### 9.9. MotivoDesvinculacionEnum

| Valor | Descripción |
|-------|-------------|
| `ErrorVinculacion` | Error en vinculación original |
| `IdentificadorObsoleto` | Identificador obsoleto |
| `DuplicadoDetectado` | Duplicado detectado |
| `SolicitadoPropietario` | Solicitado por propietario |
| `OrdenJudicial` | Orden judicial |
| `Otro` | Otro motivo |

---

## 10. Relaciones y Cardinalidades

### 10.1. Diagrama de Relaciones

```plantuml
@startuml UC04_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones del Modelo UC04 (疾風)

entity "Equino" as Equino {
  * id: UUID
  * didDefinitivo: DIDDefinitivo
  --
  estadoVital: EstadoVital (Activo)
  version: integer
}

entity "Identificador" as Identificador {
  * id: UUID
  * equinoId: UUID
  --
  tipo: TipoIdentificador
  valor: string
  estadoVerificacion: EstadoVerificacion
  version: integer
  activo: boolean
}

entity "HistorialIdentificadores" as Historial {
  * id: UUID
  * equinoId: UUID
  * identificadorId: UUID
  --
  tipoCambio: TipoCambioHistorial
  datosAnteriores: JSONB
  datosNuevos: JSONB
  justificacion: string
}

entity "OrganismoCertificador" as Organismo {
  * id: UUID
  --
  nombre: string
  tipo: OrganismoCertificador
  pais: string
  activo: boolean
}

entity "AlertaReVerificacion" as Alerta {
  * id: UUID
  * identificadorId: UUID
  * equinoId: UUID
  --
  fechaProgramada: DateTime
  estado: EstadoAlerta
  resultado: ResultadoReVerificacion
}

entity "SolicitudReVerificacion" as Solicitud {
  * id: UUID
  * identificadorId: UUID
  * equinoId: UUID
  --
  tipo: TipoSolicitud
  actorDID: DID
  estado: EstadoSolicitud
  resultado: ResultadoReVerificacion
}

Equino ||--o{ Identificador : "tiene 0..*"
Equino ||--o{ Historial : "registra 0..*"
Equino ||--o{ Organismo : "certificado por 0..*"
Equino ||--o{ Alerta : "programa 0..*"
Equino ||--o{ Solicitud : "solicita 0..*"

Identificador ||--o{ Historial : "historial 0..*"
Identificador ||--o| Organismo : "certificado por 0..1"
Identificador ||--o{ Alerta : "alertas 0..*"
Identificador ||--o{ Solicitud : "solicitudes 0..*"

note right of Equino
  **Aggregate Root**
  - Controla CRUD
  - Optimistic locking
  - Emite eventos
end note

note right of Identificador
  **Entity Principal:**
  - CRUD completo
  - Estados de verificación
  - Soft delete
  - Versionado
end note

note right of Historial
  **Append-Only:**
  - Inmutable
  - Triggers de prevención
  - Audit trail
end note

@enduml
```

### 10.2. Tabla de Relaciones

| Relación | Tipo | Cardinalidad | Descripción | Invariante |
|----------|------|--------------|-------------|------------|
| **Equino → Identificador** | Composición | 0..* | Un equino tiene múltiples identificadores | Al menos 1 verificado |
| **Equino → HistorialIdentificadores** | Composición | 0..* | Un equino tiene historial de cambios | Append-only |
| **Equino → OrganismoCertificador** | Asociación | 0..* | Un equino puede ser certificado por múltiples organismos | Catálogo válido |
| **Equino → AlertaReVerificacion** | Composición | 0..* | Un equino tiene múltiples alertas programadas | Cada 12 meses |
| **Equino → SolicitudReVerificacion** | Composición | 0..* | Un equino tiene múltiples solicitudes | On-demand |
| **Identificador → HistorialIdentificadores** | Composición | 0..* | Un identificador tiene historial de cambios | Append-only |
| **Identificador → OrganismoCertificador** | Asociación | 0..1 | Un identificador puede estar certificado por un organismo | Si verificado |
| **Identificador → AlertaReVerificacion** | Composición | 0..* | Un identificador tiene múltiples alertas | Cada 12 meses |
| **Identificador → SolicitudReVerificacion** | Composición | 0..* | Un identificador tiene múltiples solicitudes | On-demand |
| **Identificador → TipoIdentificador** | Asociación | 1..1 | Un identificador tiene un tipo | Siempre presente |
| **Identificador → EstadoVerificacion** | Asociación | 1..1 | Un identificador tiene un estado | Siempre presente |
| **Identificador → Microchip** | Asociación | 0..1 | Puede ser microchip | Si tipo = Microchip |
| **Identificador → UELN** | Asociación | 0..1 | Puede ser UELN | Si tipo = UELN |
| **Identificador → RegistroSENASA** | Asociación | 0..1 | Puede ser registro SENASA | Si tipo = RegistroSENASA |
| **Identificador → RegistroFEI** | Asociación | 0..1 | Puede ser registro FEI | Si tipo = RegistroFEI |
| **Identificador → RegistroStudBook** | Asociación | 0..1 | Puede ser registro Stud Book | Si tipo = RegistroStudBook |
| **Identificador → JustificacionDesvinculacion** | Asociación | 0..1 | Puede tener justificación | Si desvinculado |
| **HistorialIdentificadores → FirmaHibrida** | Composición | 1..1 | Historial firmado con PQC | Siempre presente |

---

## 11. Invariantes de Dominio Específicas del UC

### 11.1. Lista de Invariantes

| ID | Invariante | Descripción | Validación | Severidad |
|----|-----------|-------------|------------|-----------|
| **INV-UC04-001** | Estado vital Activo | Equino debe estar en estado `Activo` para gestionar identificadores | `estadoVital == Activo` | 🔴 Crítica |
| **INV-UC04-002** | Al menos un identificador verificado | Equino debe tener al menos un identificador verificado | `identificadores.filter(i => i.verificado).length >= 1` | 🔴 Crítica |
| **INV-UC04-003** | Unicidad global de identificadores | No pueden existir dos identificadores iguales (tipo + valor) | `identificadores.uniqueBy(i => i.tipo + i.valor)` | 🔴 Crítica |
| **INV-UC04-004** | Formato válido por tipo | Cada identificador debe cumplir formato según su tipo | `identificadores.all(i => i.tipo.validar(i.valor))` | 🔴 Crítica |
| **INV-UC04-005** | Historial inmutable | El historial de identificadores no puede modificarse | `historialIdentificadores.isAppendOnly()` | 🔴 Crítica |
| **INV-UC04-006** | Desvinculación segura | No se puede desvincular el único identificador verificado | `identificadores.verificados.length > 1 OR no es el único verificado` | 🔴 Crítica |
| **INV-UC04-007** | Justificación obligatoria | Toda desvinculación debe tener justificación >= 50 chars | `justificacion.texto.length >= 50` | 🔴 Crítica |
| **INV-UC04-008** | Versionado positivo | Versión debe ser >= 0 | `version >= 0` | 🟠 Alta |
| **INV-UC04-009** | Timestamps consistentes | `createdAt <= updatedAt` | `createdAt <= updatedAt` | 🟠 Alta |
| **INV-UC04-010** | Tenant isolation | Equino pertenece a un único tenant | `tenantId` debe existir | 🔴 Crítica |
| **INV-UC04-011** | Sin Legal Hold activo | No debe haber Legal Hold activo para gestionar identificadores | `!legalHoldActivo` | 🔴 Crítica |
| **INV-UC04-012** | Re-verificación programada | Cada identificador verificado debe tener próxima re-verificación | `identificadores.verificados.all(i => i.fechaProximaReVerificacion != null)` | 🟠 Alta |
| **INV-UC04-013** | Organismos válidos | Los organismos certificadores deben estar en catálogo | `organismosCertificadores.all(o => o.tipo in OrganismoCertificadorEnum)` | 🔴 Crítica |
| **INV-UC04-014** | Soft delete preservado | Los identificadores desvinculados deben preservarse (soft delete) | `identificadores.desvinculados.all(i => i.deletedAt != null)` | 🔴 Crítica |
| **INV-UC04-015** | Eventos sellados | Todos los eventos de dominio deben estar sellados con PQC | `eventos.all(e => e.firmaPQC.valida())` | 🔴 Crítica |
| **INV-UC04-016** | Audit trail completo | Todos los cambios deben estar registrados en historial | `historialIdentificadores.length >= cambiosRealizados` | 🔴 Crítica |
| **INV-UC04-017** | Optimistic locking | El version debe coincidir con el de la BD | `version == dbVersion` | 🔴 Crítica |
| **INV-UC04-018** | Integración UMA-05 | Detección de duplicados fuzzy debe ejecutarse | `UMA05Integration.check(duplicados)` | 🟠 Alta |
| **INV-UC04-019** | Fallback regulatorio | Si organismo falla, flag `pending_verification` | `identificadores.pendientes.all(i => i.estado == Pendiente)` | 🟠 Alta |
| **INV-UC04-020** | PII encryption | Campos PII deben estar cifrados | `encryption.check(PII)` | 🔴 Crítica |
| **INV-UC04-021** | Publication firewall | Perfiles públicos deben sanitizar PII | `publicProfile.sanitize(PII)` | 🔴 Crítica |
| **INV-UC04-022** | Consentimiento vigente | Actor debe tener consentimiento para gestionar | `consent.check(actor, equino)` | 🔴 Crítica |

### 11.2. Implementación de Invariantes

```typescript
// invariantes-uc04.ts
class InvarianteUC04 {
  public static asegurarEstadoActivo(equino: Equino): void {
    if (equino.estadoVital !== EstadoVital.Activo) {
      throw new InvarianteVioladoError(`Equino debe estar en estado Activo, recibido: ${equino.estadoVital}`);
    }
  }
  
  public static asegurarAlMenosUnIdentificadorVerificado(equino: Equino): void {
    const verificados = equino.identificadores.filter(i => i.estadoVerificacion.esVerificado());
    if (verificados.length < 1) {
      throw new InvarianteVioladoError('Equino debe tener al menos un identificador verificado');
    }
  }
  
  public static asegurarUnicidadGlobal(identificador: Identificador, repository: IdentificadorRepository): void {
    const existente = repository.findByTipoYValor(identificador.tipo, identificador.valor);
    if (existente && existente.equinoId !== identificador.equinoId) {
      throw new InvarianteVioladoError(`Identificador ${identificador.tipo}:${identificador.valor} ya existe en otro equino`);
    }
  }
  
  public static asegurarFormatoValido(identificador: Identificador): void {
    if (!identificador.tipo.validar(identificador.valor)) {
      throw new InvarianteVioladoError(`Formato inválido para tipo ${identificador.tipo}: ${identificador.valor}`);
    }
  }
  
  public static asegurarHistorialInmutable(historial: HistorialIdentificadores[]): void {
    // Verificar que no hay entradas con fecha futura
    const fechasFuturas = historial.filter(h => h.fechaCambio > new Date());
    if (fechasFuturas.length > 0) {
      throw new InvarianteVioladoError('Historial no puede tener fechas futuras');
    }
  }
  
  public static asegurarDesvinculacionSegura(equino: Equino, identificador: Identificador): void {
    const verificados = equino.identificadores.filter(i => 
      i.estadoVerificacion.esVerificado() && i.id !== identificador.id
    );
    if (verificados.length === 0 && identificador.estadoVerificacion.esVerificado()) {
      throw new InvarianteVioladoError('No se puede desvincular el único identificador verificado');
    }
  }
  
  public static asegurarJustificacionSuficiente(justificacion: JustificacionDesvinculacion): void {
    if (!justificacion.tieneLongitudMinima()) {
      throw new InvarianteVioladoError('Justificación debe tener al menos 50 caracteres');
    }
  }
  
  public static asegurarSinLegalHold(equino: Equino): void {
    if (equino.legalHoldActivo) {
      throw new InvarianteVioladoError('No se puede gestionar identificadores con Legal Hold activo');
    }
  }
  
  public static asegurarReVerificacionProgramada(equino: Equino): void {
    const verificados = equino.identificadores.filter(i => i.estadoVerificacion.esVerificado());
    const sinProgramar = verificados.filter(i => i.fechaProximaReVerificacion === null);
    if (sinProgramar.length > 0) {
      throw new InvarianteVioladoError('Todos los identificadores verificados deben tener próxima re-verificación programada');
    }
  }
  
  public static asegurarEventosSellados(equino: Equino): void {
    const eventosSinFirmar = equino.getEventos().filter(e => !e.firmaPQC.valida());
    if (eventosSinFirmar.length > 0) {
      throw new InvarianteVioladoError('Todos los eventos deben estar sellados con PQC');
    }
  }
  
  public static asegurarAuditTrailCompleto(equino: Equino, cambiosRealizados: number): void {
    if (equino.historialIdentificadores.length < cambiosRealizados) {
      throw new InvarianteVioladoError('Audit trail incompleto');
    }
  }
  
  public static asegurarOptimisticLocking(equino: Equino, dbVersion: number): void {
    if (equino.version !== dbVersion) {
      throw new InvarianteVioladoError(`Optimistic locking failed: expected ${dbVersion}, got ${equino.version}`);
    }
  }
}
```

---

## 12. Reglas de Negocio Aplicadas

### 12.1. Reglas del Catálogo Aplicadas al UC04

| ID Regla | Descripción | Aplicación en Modelo |
|----------|-------------|---------------------|
| **BR-UMA-019** | Gestión de identificadores post-regularización | `Equino.vincularIdentificador()`, `actualizarIdentificador()`, `desvincularIdentificador()` |
| **BR-UMA-020** | Tipos de identificadores soportados | `TipoIdentificadorEnum` con 8 valores |
| **BR-UMA-021** | Validación de formato por tipo | `TipoIdentificador.validar()` específico por tipo |
| **BR-UMA-022** | Verificación de unicidad global | `InvarianteUC04.asegurarUnicidadGlobal()` |
| **BR-UMA-023** | Verificación con organismo externo | `OrganismoCertificador.verificarIdentificador()` |
| **BR-UMA-024** | Estado de verificación | `EstadoVerificacion` con 6 valores |
| **BR-UMA-025** | Múltiples identificadores por equino | `Equino.identificadores: Identificador[]` |
| **BR-UMA-026** | Identificador principal | `Identificador.esPrincipal: boolean` |
| **BR-UMA-027** | Formato de tattoo | `Tattoo` VO específico |
| **BR-UMA-028** | Re-verificación automática cada 12 meses | `AlertaReVerificacion` con fechaProgramada |
| **BR-UMA-029** | Re-verificación on-demand | `SolicitudReVerificacion` con tipo Manual |
| **BR-UMA-030** | Alertas de re-verificación fallida | `AlertaReVerificacion.estado = Fallida` |
| **BR-UMA-031** | Historial de re-verificaciones | `HistorialIdentificadores` con tipoCambio = ReVerificacion |
| **BR-UMA-032** | Actualización de datos de identificador | `Identificador.actualizar()` |
| **BR-UMA-033** | Campos actualizables | `organismoCertificador`, `metadata`, `esPrincipal` |
| **BR-UMA-034** | Campos NO actualizables | `tipo`, `valor`, `equinoId` |
| **BR-UMA-035** | Historial de versiones | `HistorialIdentificadores` con tipoCambio = Actualizacion |
| **BR-UMA-036** | Justificación de actualización | `JustificacionDesvinculacion` reutilizado |
| **BR-UMA-037** | Desvinculación con restricciones | `Equino.desvincularIdentificador()` |
| **BR-UMA-038** | No desvincular único ID verificado | `InvarianteUC04.asegurarDesvinculacionSegura()` |
| **BR-UMA-039** | Justificación obligatoria | `InvarianteUC04.asegurarJustificacionSuficiente()` |
| **BR-UMA-040** | Soft delete | `Identificador.deletedAt` + `activo = false` |
| **BR-UMA-041** | Historial de desvinculación | `HistorialIdentificadores` con tipoCambio = Desvinculacion |
| **BR-UMA-042** | Notificación a organismo | `OrganismoCertificador.verificarIdentificador()` con notificación |
| **BR-UMA-043** | Historial inmutable | `InvarianteUC04.asegurarHistorialInmutable()` |
| **BR-UMA-044** | Consulta de historial | `Equino.consultarHistorial()` |
| **BR-UMA-045** | Filtrado de historial | `FiltrosHistorial` con tipo, fecha, actor |
| **BR-UMA-046** | Exportación de historial | `Equino.exportarHistorial()` (JSON/PDF) |
| **BR-UMA-047** | Notificación de vinculación | `OrganismoCertificador.verificarIdentificador()` con notificación |
| **BR-UMA-048** | Notificación de actualización | `OrganismoCertificador.verificarIdentificador()` con notificación |
| **BR-UMA-049** | Notificación de desvinculación | `OrganismoCertificador.verificarIdentificador()` con notificación |
| **BR-UMA-050** | Notificación al propietario | `NOTIFY` integration |
| **BR-UMA-051** | Notificación al coordinador | `NOTIFY` integration |
| **BR-UMA-052** | Actualización de perfil público | `OMOTE` integration |
| **BR-UMA-053** | Integración con UMA-05 | `UMA05Integration.check()` |
| **BR-UMA-054** | Alerta de duplicado probable | Score 0.80-0.95 → flag para revisión manual |
| **BR-UMA-055** | Bloqueo de duplicado exacto | Score > 0.95 → bloquear vinculación |

### 12.2. Reglas Específicas de UC04

| ID Regla | Descripción | Implementación |
|----------|-------------|----------------|
| **BR-UC04-001** | Vinculación con validación de formato | `TipoIdentificador.validar(valor)` |
| **BR-UC04-002** | Vinculación con verificación de unicidad | `InvarianteUC04.asegurarUnicidadGlobal()` |
| **BR-UC04-003** | Vinculación con verificación regulatoria | `OrganismoCertificador.verificarIdentificador()` |
| **BR-UC04-004** | Vinculación con fallback graceful | Flag `pending_verification` si organismo falla |
| **BR-UC04-005** | Re-verificación periódica automática | Job scheduler cada 12 meses |
| **BR-UC04-006** | Re-verificación on-demand | `SolicitudReVerificacion` con tipo Manual |
| **BR-UC04-007** | Actualización con versionado | `Identificador.version` incrementado |
| **BR-UC04-008** | Actualización con preservación de versión anterior | `HistorialIdentificadores` con datosAnteriores |
| **BR-UC04-009** | Desvinculación con justificación obligatoria | `JustificacionDesvinculacion` >= 50 chars |
| **BR-UC04-010** | Desvinculación con validación de seguridad | `InvarianteUC04.asegurarDesvinculacionSegura()` |
| **BR-UC04-011** | Desvinculación con soft delete | `Identificador.deletedAt` + `activo = false` |
| **BR-UC04-012** | Historial append-only | Triggers de prevención en BD |
| **BR-UC04-013** | Historial firmado con PQC | `FirmaHibrida` en cada entrada |
| **BR-UC04-014** | Eventos de dominio emitidos | 5 eventos específicos de UC04 |
| **BR-UC04-015** | Eventos sellados con PQC + LTV | `FirmaHibrida` en cada evento |
| **BR-UC04-016** | Notificaciones a organismos | SENASA, Stud Book, FEI |
| **BR-UC04-017** | Notificaciones a stakeholders | Propietario, coordinador |
| **BR-UC04-018** | Actualización de perfil público | OMOTE integration |
| **BR-UC04-019** | Integración con UMA-05 | Detección de duplicados fuzzy |
| **BR-UC04-020** | Optimistic locking | `version` field en Equino e Identificador |

### 12.3. Implementación de Reglas

```typescript
// reglas-negocio-uc04.ts
class ReglasNegocioUC04 {
  // BR-UC04-001: Vinculación con validación de formato
  public static validarFormatoIdentificador(tipo: TipoIdentificador, valor: string): Result<void, Error> {
    if (!tipo.validar(valor)) {
      return Result.fail(new FormatoInvalidoError(tipo, valor));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC04-002: Vinculación con verificación de unicidad
  public static async verificarUnicidadGlobal(
    tipo: TipoIdentificador, 
    valor: string, 
    repository: IdentificadorRepository
  ): Promise<Result<void, Error>> {
    const existente = await repository.findByTipoYValor(tipo, valor);
    if (existente) {
      return Result.fail(new DuplicadoError(tipo, valor, existente.equinoId));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC04-003: Vinculación con verificación regulatoria
  public static async verificarConOrganismo(
    identificador: Identificador,
    organismo: OrganismoCertificador
  ): Promise<Result<VerificacionResponse, Error>> {
    try {
      const response = await organismo.verificarIdentificador(identificador.valor);
      return Result.ok(response);
    } catch (error) {
      // BR-UC04-004: Fallback graceful
      return Result.ok({
        valido: true,
        verificado: false,
        pendiente: true,
        motivo: 'Organismo no disponible',
      });
    }
  }
  
  // BR-UC04-005: Re-verificación periódica automática
  public static async ejecutarReVerificacionPeriodica(
    jobScheduler: JobScheduler,
    repository: IdentificadorRepository
  ): Promise<Result<void, Error>> {
    const identificadores = await repository.findAllConReVerificacionVencida();
    
    for (const identificador of identificadores) {
      const resultado = await ReglasNegocioUC04.verificarConOrganismo(
        identificador,
        identificador.organismoCertificador
      );
      
      if (resultado.isSuccess && resultado.value.verificado) {
        identificador.estadoVerificacion = EstadoVerificacion.crear('Verificado');
        identificador.fechaVerificacion = new Date();
        identificador.fechaProximaReVerificacion = new Date(Date.now() + 365 * 24 * 60 * 60 * 1000);
      } else {
        identificador.estadoVerificacion = EstadoVerificacion.crear('ReVerificacionFallida');
      }
      
      await repository.save(identificador);
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC04-009: Desvinculación con justificación obligatoria
  public static validarJustificacionDesvinculacion(
    justificacion: JustificacionDesvinculacion
  ): Result<void, Error> {
    if (!justificacion.tieneLongitudMinima()) {
      return Result.fail(new JustificacionInsuficienteError(justificacion.texto.length));
    }
    return Result.ok(undefined);
  }
  
  // BR-UC04-010: Desvinculación con validación de seguridad
  public static validarDesvinculacionSegura(
    equino: Equino,
    identificador: Identificador
  ): Result<void, Error> {
    const verificados = equino.identificadores.filter(i => 
      i.estadoVerificacion.esVerificado() && i.id !== identificador.id
    );
    
    if (verificados.length === 0 && identificador.estadoVerificacion.esVerificado()) {
      return Result.fail(new UnsafeUnlinkError(identificador.id));
    }
    
    return Result.ok(undefined);
  }
  
  // BR-UC04-011: Desvinculación con soft delete
  public static desvincularConSoftDelete(
    identificador: Identificador,
    justificacion: JustificacionDesvinculacion
  ): Result<void, Error> {
    identificador.deletedAt = new Date();
    identificador.activo = false;
    identificador.estadoVerificacion = EstadoVerificacion.crear('Desvinculado');
    
    return Result.ok(undefined);
  }
  
  // BR-UC04-019: Integración con UMA-05
  public static async detectarDuplicadosFuzzy(
    identificador: Identificador,
    uma05Client: UMA05Client
  ): Promise<Result<DeteccionDuplicadosResponse, Error>> {
    const response = await uma05Client.detectarDuplicados(identificador.tipo, identificador.valor);
    
    if (response.score > 0.95) {
      return Result.fail(new DuplicadoExactoError(response.equinoIdExistente));
    }
    
    if (response.score > 0.80) {
      return Result.ok({
        duplicadoProbable: true,
        score: response.score,
        equinoIdExistente: response.equinoIdExistente,
        requiereRevisionManual: true,
      });
    }
    
    return Result.ok({
      duplicadoProbable: false,
      score: response.score,
      requiereRevisionManual: false,
    });
  }
  
  // BR-UC04-020: Optimistic locking
  public static async actualizarConOptimisticLocking(
    identificador: Identificador,
    repository: IdentificadorRepository
  ): Promise<Result<void, Error>> {
    const dbVersion = await repository.getVersion(identificador.id);
    
    if (identificador.version !== dbVersion) {
      return Result.fail(new OptimisticLockingError(identificador.version, dbVersion));
    }
    
    identificador.version += 1;
    await repository.save(identificador);
    
    return Result.ok(undefined);
  }
}
```

---

## 13. Ejemplos de Instanciación

### 13.1. Ejemplo 1: Vinculación de Microchip con Verificación SENASA

```typescript
// ejemplo-1-vincular-microchip.ts
import { Equino, Identificador, TipoIdentificador, EstadoVerificacion, Microchip } from './domain';

// 1. Cargar equino identificado
const equino = await Equino.load('equino-123-uuid', equinoRepository);

// 2. Crear microchip
const microchip = Microchip.crear('032123456789012');
if (microchip.isFailure) {
  console.error('Error:', microchip.error.message);
  return;
}

// 3. Crear identificador
const command = {
  tipo: TipoIdentificador.crear('Microchip'),
  valor: microchip.value.numero,
  organismoCertificador: 'SENASA',
};

// 4. Vincular identificador
const resultado = equino.vincularIdentificador(command);

if (resultado.isFailure) {
  console.error('Error:', resultado.error.message);
  return;
}

const identificador = resultado.value;

// 5. Verificar con SENASA
const senasa = OrganismoCertificador.crear('SENASA', 'SENASA');
const verificacion = await identificador.verificar(senasa);

if (verificacion.isFailure) {
  console.error('Error en verificación:', verificacion.error.message);
  // Fallback graceful: marcar como pendiente
  identificador.estadoVerificacion = EstadoVerificacion.crear('Pendiente');
} else {
  identificador.estadoVerificacion = EstadoVerificacion.crear('Verificado');
  identificador.fechaVerificacion = new Date();
  identificador.fechaProximaReVerificacion = new Date(Date.now() + 365 * 24 * 60 * 60 * 1000);
}

// 6. Guardar cambios
await equinoRepository.save(equino);

// 7. Emitir eventos
const eventos = equino.getEventos();
for (const evento of eventos) {
  await eventPublisher.publish(evento);
}

console.log('Microchip vinculado exitosamente:', identificador.id);
console.log('Estado de verificación:', identificador.estadoVerificacion.valor);
```

---

### 13.2. Ejemplo 2: Vinculación de UELN con Verificación Stud Book

```typescript
// ejemplo-2-vincular-ueln.ts
import { Equino, Identificador, TipoIdentificador, EstadoVerificacion, UELN } from './domain';

const equino = await Equino.load('equino-456-uuid', equinoRepository);

const ueln = UELN.crear('ARG001234567890');
if (ueln.isFailure) {
  console.error('Error:', ueln.error.message);
  return;
}

const command = {
  tipo: TipoIdentificador.crear('UELN'),
  valor: ueln.value.codigo,
  organismoCertificador: 'StudBook',
};

const resultado = equino.vincularIdentificador(command);

if (resultado.isSuccess) {
  const identificador = resultado.value;
  
  const studBook = OrganismoCertificador.crear('Stud Book Argentino', 'StudBook');
  const verificacion = await identificador.verificar(studBook);
  
  if (verificacion.isSuccess) {
    identificador.estadoVerificacion = EstadoVerificacion.crear('Verificado');
    identificador.fechaVerificacion = new Date();
    identificador.fechaProximaReVerificacion = new Date(Date.now() + 365 * 24 * 60 * 60 * 1000);
  }
  
  await equinoRepository.save(equino);
  
  console.log('UELN vinculado exitosamente:', identificador.id);
}
```

---

### 13.3. Ejemplo 3: Re-verificación Periódica Automática

```typescript
// ejemplo-3-reverificacion-periodica.ts
import { JobScheduler, IdentificadorRepository, ReglasNegocioUC04 } from './application';

// Job programado cada 12 meses
const jobScheduler = new JobScheduler();

jobScheduler.schedule('reVerificacionIdentificadores', '0 0 1 */12 *', async () => {
  const resultado = await ReglasNegocioUC04.ejecutarReVerificacionPeriodica(
    jobScheduler,
    identificadorRepository
  );
  
  if (resultado.isFailure) {
    console.error('Error en re-verificación periódica:', resultado.error.message);
    // Alertar a SRE team
    await alertService.alertarSRE('ReVerificacionFallida', resultado.error);
  } else {
    console.log('Re-verificación periódica completada exitosamente');
  }
});
```

---

### 13.4. Ejemplo 4: Re-verificación On-Demand

```typescript
// ejemplo-4-reverificacion-on-demand.ts
import { Equino, SolicitudReVerificacion, TipoSolicitudReVerificacion } from './domain';

const equino = await Equino.load('equino-789-uuid', equinoRepository);
const identificador = equino.identificadores.find(i => i.id === 'identificador-123-uuid');

if (!identificador) {
  console.error('Identificador no encontrado');
  return;
}

// Solicitar re-verificación manual
const solicitud = equino.solicitarReVerificacion(
  identificador.id,
  TipoSolicitudReVerificacion.crear('Manual')
);

if (solicitud.isFailure) {
  console.error('Error:', solicitud.error.message);
  return;
}

// Procesar solicitud
const resultado = await equino.procesarReVerificacion(
  identificador.id,
  ResultadoReVerificacion.crear('Exitoso')
);

if (resultado.isSuccess) {
  identificador.fechaVerificacion = new Date();
  identificador.fechaProximaReVerificacion = new Date(Date.now() + 365 * 24 * 60 * 60 * 1000);
  await equinoRepository.save(equino);
  console.log('Re-verificación completada exitosamente');
}
```

---

### 13.5. Ejemplo 5: Actualización de Datos de Identificador

```typescript
// ejemplo-5-actualizar-datos.ts
import { Equino, ActualizarIdentificadorCommand } from './domain';

const equino = await Equino.load('equino-012-uuid', equinoRepository);
const identificador = equino.identificadores.find(i => i.id === 'identificador-456-uuid');

const command = {
  organismoCertificador: 'Nuevo Organismo',
  metadata: { actualizadoPor: 'did:hayate:propietario-789' },
  esPrincipal: true,
};

const resultado = equino.actualizarIdentificador(identificador.id, command);

if (resultado.isFailure) {
  console.error('Error:', resultado.error.message);
  return;
}

await equinoRepository.save(equino);

console.log('Identificador actualizado exitosamente');
console.log('Nueva versión:', identificador.version);
```

---

### 13.6. Ejemplo 6: Desvinculación Segura con Justificación

```typescript
// ejemplo-6-desvincular-identificador.ts
import { Equino, JustificacionDesvinculacion } from './domain';

const equino = await Equino.load('equino-345-uuid', equinoRepository);
const identificador = equino.identificadores.find(i => i.id === 'identificador-678-uuid');

const justificacion = JustificacionDesvinculacion.crear(
  'El microchip original fue reemplazado debido a migración del dispositivo. El nuevo microchip fue implantado por el veterinario certificado el día de hoy y ya se encuentra vinculado al equino.',
  'did:hayate:coordinador-901'
);

if (justificacion.isFailure) {
  console.error('Error:', justificacion.error.message);
  return;
}

const resultado = equino.desvincularIdentificador(identificador.id, justificacion.value);

if (resultado.isFailure) {
  console.error('Error:', resultado.error.message);
  return;
}

await equinoRepository.save(equino);

console.log('Identificador desvinculado exitosamente');
console.log('Justificación:', justificacion.value.texto);
```

---

### 13.7. Ejemplo 7: Consulta de Historial con Filtros

```typescript
// ejemplo-7-consultar-historial.ts
import { Equino, FiltrosHistorial } from './domain';

const equino = await Equino.load('equino-901-uuid', equinoRepository);

const filtros = {
  tipoCambio: 'Vinculacion',
  fechaDesde: new Date('2026-01-01'),
  fechaHasta: new Date('2026-12-31'),
  actorDID: 'did:hayate:coordinador-234',
};

const resultado = equino.consultarHistorial(FiltrosHistorial.crear(filtros));

if (resultado.isSuccess) {
  const historial = resultado.value;
  console.log(`Se encontraron ${historial.length} entradas de historial`);
  
  for (const entrada of historial) {
    console.log(`- ${entrada.tipoCambio}: ${entrada.fechaCambio.toISOString()}`);
    console.log(`  Actor: ${entrada.actorDID}`);
    console.log(`  Datos anteriores: ${JSON.stringify(entrada.datosAnteriores)}`);
    console.log(`  Datos nuevos: ${JSON.stringify(entrada.datosNuevos)}`);
  }
}
```

---

### 13.8. Ejemplo 8: Detección de Duplicados Fuzzy con UMA-05

```typescript
// ejemplo-8-detectar-duplicados-fuzzy.ts
import { Identificador, ReglasNegocioUC04, UMA05Client } from './application';

const identificador = Identificador.crear({
  tipo: TipoIdentificador.crear('Microchip'),
  valor: '032123456789012',
});

const uma05Client = new UMA05Client();
const resultado = await ReglasNegocioUC04.detectarDuplicadosFuzzy(identificador, uma05Client);

if (resultado.isFailure) {
  console.error('Error:', resultado.error.message);
  return;
}

const response = resultado.value;

if (response.duplicadoProbable) {
  console.warn(`Duplicado probable detectado con score ${response.score}`);
  console.warn(`Equino existente: ${response.equinoIdExistente}`);
  
  if (response.requiereRevisionManual) {
    console.warn('Requiere revisión manual');
    // Flaggear para revisión manual
    await reviewService.flagForReview(identificador.id, response);
  }
} else {
  console.log('No se detectaron duplicados');
  // Continuar con vinculación
}
```

---

## 14. Evolución hacia el Modelo Final

### 14.1. Roadmap de Evolución

| Fase | Documento | Cambios Esperados |
|------|-----------|-------------------|
| **Fase 1: Modelo Inicial** | `04_Initial_Domain_Model.md` (este) | 5 entidades, 10 VOs, 9 enums |
| **Fase 2: Máquina de Estados** | `05_State_Machine_Diagram.md` | Agregar estados de verificación |
| **Fase 3: Robustez** | `06_Robustness_Diagram.md` | Identificar Boundary/Control/Entity |
| **Fase 4: Secuencia** | `07_Sequence_Diagram.md` | Refinar interacciones |
| **Fase 5: Modelo Final** | `08_Final_Class_Design.md` | 8+ entidades, 15+ VOs, 10+ enums |
| **Fase 6: Modelo de Datos** | `10_UC_Specific_Data_Model.md` | Mapeo a tablas PostgreSQL |

### 14.2. Cambios Esperados

| Elemento | Modelo Inicial | Modelo Final | Razón del Cambio |
|----------|---------------|--------------|------------------|
| **Entidades** | 5 | 8+ | Agregar Certificate, AuditRecord |
| **Value Objects** | 10 | 15+ | Agregar CertificadoVerificacion, ReVerificacionSchedule |
| **Enumeraciones** | 9 | 10+ | Agregar TipoAlertaReVerificacion |
| **Relaciones** | 18 | 25+ | Agregar relaciones con otros UCs |
| **Invariantes** | 22 | 35+ | Agregar invariantes específicas |
| **Domain Events** | 5 | 20+ | Agregar todos los eventos del EPIC |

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
| **HistorialIdentificadores** | `uma.historial_identificadores` | Append-only table |
| **OrganismoCertificador** | `uma.organismos_certificadores` | Reference table |
| **AlertaReVerificacion** | `uma.alertas_reverificacion` | Child table con FK |
| **SolicitudReVerificacion** | `uma.solicitudes_reverificacion` | Child table con FK |
| **TipoIdentificador** | Embedded en `identificadores.tipo` | Enum column |
| **EstadoVerificacion** | Embedded en `identificadores.estado_verificacion` | Enum column |
| **Microchip** | Embedded en `identificadores.valor` | Value object column |
| **UELN** | Embedded en `identificadores.valor` | Value object column |
| **JustificacionDesvinculacion** | Embedded en `historial_identificadores.justificacion` | Text column |
| **FirmaHibrida** | Embedded en `historial_identificadores.firma_pqc` | JSONB column |
| **AtributoVersionado** | Embedded en `identificadores.version` | Integer column |

### 15.3. Schema Inicial

```sql
-- Schema inicial para UC04
CREATE SCHEMA IF NOT EXISTS uma;

-- Enumeraciones
CREATE TYPE uma.tipo_identificador_enum AS ENUM ('Microchip', 'UELN', 'RegistroSENASA', 'RegistroFEI', 'RegistroStudBook', 'NombreRegistrado', 'Tattoo', 'Otro');
CREATE TYPE uma.estado_verificacion_enum AS ENUM ('Pendiente', 'Verificado', 'VerificacionFallida', 'PendienteReVerificacion', 'ReVerificacionFallida', 'Desvinculado');
CREATE TYPE uma.organismo_certificador_enum AS ENUM ('SENASA', 'StudBook', 'FEI', 'Veterinario', 'LaboratorioDNA', 'Otro');
CREATE TYPE uma.tipo_cambio_historial_enum AS ENUM ('Vinculacion', 'Verificacion', 'Actualizacion', 'Desvinculacion', 'ReVerificacion', 'CambioEstado');
CREATE TYPE uma.tipo_solicitud_reverificacion_enum AS ENUM ('Automatica', 'Manual', 'Regulatoria');
CREATE TYPE uma.estado_alerta_enum AS ENUM ('Pendiente', 'Ejecutada', 'Fallida', 'Cancelada');
CREATE TYPE uma.estado_solicitud_enum AS ENUM ('Pendiente', 'Procesada', 'Fallida', 'Cancelada');
CREATE TYPE uma.resultado_reverificacion_enum AS ENUM ('Exitoso', 'Fallido', 'OrganismoNoDisponible', 'Timeout', 'ErrorTecnico');
CREATE TYPE uma.motivo_desvinculacion_enum AS ENUM ('ErrorVinculacion', 'IdentificadorObsoleto', 'DuplicadoDetectado', 'SolicitadoPropietario', 'OrdenJudicial', 'Otro');

-- Tabla: identificadores
CREATE TABLE uma.identificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    tipo uma.tipo_identificador_enum NOT NULL,
    valor VARCHAR(255) NOT NULL,
    estado_verificacion uma.estado_verificacion_enum NOT NULL DEFAULT 'Pendiente',
    organismo_certificador_id UUID,
    fecha_vinculacion TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    fecha_verificacion TIMESTAMP WITH TIME ZONE,
    fecha_proxima_reverificacion TIMESTAMP WITH TIME ZONE,
    es_principal BOOLEAN NOT NULL DEFAULT FALSE,
    metadata JSONB,
    version INTEGER NOT NULL DEFAULT 0,
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_identificadores_valor CHECK (
      CASE tipo
        WHEN 'Microchip' THEN valor ~ '^[0-9]{15}$'
        WHEN 'UELN' THEN valor ~ '^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$'
        WHEN 'RegistroSENASA' THEN valor ~ '^SEN-\d{4}-\d{5}$'
        WHEN 'RegistroFEI' THEN valor ~ '^FEI-[A-Z]{3}-\d{5}$'
        ELSE TRUE
      END
    ),
    CONSTRAINT chk_identificadores_version CHECK (version >= 0),
    CONSTRAINT chk_identificadores_fechas CHECK (
      fecha_vinculacion <= COALESCE(fecha_verificacion, NOW())
    ),
    CONSTRAINT chk_identificadores_soft_delete CHECK (
      (deleted_at IS NULL AND activo = TRUE) OR
      (deleted_at IS NOT NULL AND activo = FALSE)
    )
);

-- Índices
CREATE UNIQUE INDEX idx_identificadores_tipo_valor ON uma.identificadores(tipo, valor) WHERE deleted_at IS NULL;
CREATE INDEX idx_identificadores_equino_id ON uma.identificadores(equino_id);
CREATE INDEX idx_identificadores_estado_verificacion ON uma.identificadores(estado_verificacion);
CREATE INDEX idx_identificadores_fecha_proxima_reverificacion ON uma.identificadores(fecha_proxima_reverificacion) WHERE estado_verificacion = 'Verificado';
CREATE INDEX idx_identificadores_metadata ON uma.identificadores USING GIN (metadata);

-- Tabla: historial_identificadores (append-only)
CREATE TABLE uma.historial_identificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equino_id UUID NOT NULL,
    identificador_id UUID NOT NULL,
    tipo_cambio uma.tipo_cambio_historial_enum NOT NULL,
    datos_anteriores JSONB,
    datos_nuevos JSONB NOT NULL,
    justificacion TEXT,
    actor_did VARCHAR(255) NOT NULL,
    fecha_cambio TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    firma_pqc JSONB NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_historial_fechas CHECK (fecha_cambio <= NOW()),
    CONSTRAINT chk_historial_justificacion CHECK (
      tipo_cambio != 'Desvinculacion' OR (justificacion IS NOT NULL AND LENGTH(justificacion) >= 50)
    ),
    CONSTRAINT chk_historial_firma_pqc CHECK (
      firma_pqc ? 'clasica' AND 
      firma_pqc ? 'pqc' AND 
      firma_pqc ? 'timestamp' AND 
      firma_pqc ? 'ltvArchiveRef'
    )
);

-- Índices
CREATE INDEX idx_historial_identificadores_equino_id ON uma.historial_identificadores(equino_id);
CREATE INDEX idx_historial_identificadores_identificador_id ON uma.historial_identificadores(identificador_id);
CREATE INDEX idx_historial_identificadores_fecha_cambio ON uma.historial_identificadores(fecha_cambio DESC);
CREATE INDEX idx_historial_identificadores_tipo_cambio ON uma.historial_identificadores(tipo_cambio);
CREATE INDEX idx_historial_identificadores_actor_did ON uma.historial_identificadores(actor_did);

-- Triggers para append-only
CREATE OR REPLACE FUNCTION uma.prevent_historial_update()
RETURNS TRIGGER AS $$
BEGIN
  RAISE EXCEPTION 'No se permite modificar historial_identificadores. Tabla es append-only.';
  RETURN NULL;
END;
$$ language 'plpgsql';

CREATE TRIGGER historial_identificadores_no_update
  BEFORE UPDATE ON uma.historial_identificadores
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();

CREATE TRIGGER historial_identificadores_no_delete
  BEFORE DELETE ON uma.historial_identificadores
  FOR EACH ROW
  EXECUTE FUNCTION uma.prevent_historial_update();

-- Tabla: organismos_certificadores
CREATE TABLE uma.organismos_certificadores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nombre VARCHAR(255) NOT NULL,
    tipo uma.organismo_certificador_enum NOT NULL,
    pais CHAR(3) NOT NULL,
    api_endpoint TEXT,
    api_version VARCHAR(50),
    activo BOOLEAN NOT NULL DEFAULT TRUE,
    fecha_ultima_verificacion TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_organismos_pais CHECK (pais ~ '^[A-Z]{3}$'),
    CONSTRAINT chk_organismos_fechas CHECK (
      fecha_ultima_verificacion IS NULL OR fecha_ultima_verificacion <= NOW()
    )
);

-- Índices
CREATE INDEX idx_organismos_certificadores_tipo ON uma.organismos_certificadores(tipo);
CREATE INDEX idx_organismos_certificadores_pais ON uma.organismos_certificadores(pais);
CREATE INDEX idx_organismos_certificadores_activo ON uma.organismos_certificadores(activo);

-- Tabla: alertas_reverificacion
CREATE TABLE uma.alertas_reverificacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identificador_id UUID NOT NULL,
    equino_id UUID NOT NULL,
    fecha_programada TIMESTAMP WITH TIME ZONE NOT NULL,
    fecha_ejecucion TIMESTAMP WITH TIME ZONE,
    estado uma.estado_alerta_enum NOT NULL DEFAULT 'Pendiente',
    resultado uma.resultado_reverificacion_enum,
    reintentos INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_alertas_fechas CHECK (
      fecha_programada > NOW() AND
      (fecha_ejecucion IS NULL OR fecha_ejecucion >= fecha_programada)
    ),
    CONSTRAINT chk_alertas_resultado CHECK (
      (estado = 'Ejecutada' AND resultado IS NOT NULL) OR
      (estado != 'Ejecutada' AND resultado IS NULL)
    ),
    CONSTRAINT chk_alertas_reintentos CHECK (reintentos >= 0)
);

-- Índices
CREATE INDEX idx_alertas_reverificacion_identificador_id ON uma.alertas_reverificacion(identificador_id);
CREATE INDEX idx_alertas_reverificacion_fecha_programada ON uma.alertas_reverificacion(fecha_programada);
CREATE INDEX idx_alertas_reverificacion_estado ON uma.alertas_reverificacion(estado);

-- Tabla: solicitudes_reverificacion
CREATE TABLE uma.solicitudes_reverificacion (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identificador_id UUID NOT NULL,
    equino_id UUID NOT NULL,
    tipo uma.tipo_solicitud_reverificacion_enum NOT NULL,
    actor_did VARCHAR(255) NOT NULL,
    fecha_solicitud TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    fecha_procesamiento TIMESTAMP WITH TIME ZONE,
    estado uma.estado_solicitud_enum NOT NULL DEFAULT 'Pendiente',
    resultado uma.resultado_reverificacion_enum,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    CONSTRAINT chk_solicitudes_fechas CHECK (
      fecha_solicitud <= NOW() AND
      (fecha_procesamiento IS NULL OR fecha_procesamiento >= fecha_solicitud)
    ),
    CONSTRAINT chk_solicitudes_resultado CHECK (
      (estado = 'Procesada' AND resultado IS NOT NULL) OR
      (estado != 'Procesada' AND resultado IS NULL)
    )
);

-- Índices
CREATE INDEX idx_solicitudes_reverificacion_identificador_id ON uma.solicitudes_reverificacion(identificador_id);
CREATE INDEX idx_solicitudes_reverificacion_actor_did ON uma.solicitudes_reverificacion(actor_did);
CREATE INDEX idx_solicitudes_reverificacion_estado ON uma.solicitudes_reverificacion(estado);

-- Row Level Security (RLS)
ALTER TABLE uma.identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY identificadores_tenant_isolation ON uma.identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.historial_identificadores ENABLE ROW LEVEL SECURITY;
CREATE POLICY historial_identificadores_tenant_isolation ON uma.historial_identificadores
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.alertas_reverificacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY alertas_reverificacion_tenant_isolation ON uma.alertas_reverificacion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

ALTER TABLE uma.solicitudes_reverificacion ENABLE ROW LEVEL SECURITY;
CREATE POLICY solicitudes_reverificacion_tenant_isolation ON uma.solicitudes_reverificacion
    FOR ALL
    USING (equino_id IN (SELECT id FROM uma.equinos WHERE tenant_id = current_setting('app.current_tenant_id')::UUID));

-- Trigger para updated_at
CREATE OR REPLACE FUNCTION uma.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER identificadores_updated_at
    BEFORE UPDATE ON uma.identificadores
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();

CREATE TRIGGER organismos_certificadores_updated_at
    BEFORE UPDATE ON uma.organismos_certificadores
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();

CREATE TRIGGER alertas_reverificacion_updated_at
    BEFORE UPDATE ON uma.alertas_reverificacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();

CREATE TRIGGER solicitudes_reverificacion_updated_at
    BEFORE UPDATE ON uma.solicitudes_reverificacion
    FOR EACH ROW
    EXECUTE FUNCTION uma.update_updated_at_column();
```

---

## 16. Consideraciones de Seguridad y Privacidad

### 16.1. Clasificación de Datos

| Entidad/VO | Nivel de Sensibilidad | Tratamiento |
|------------|----------------------|-------------|
| **Identificador.valor** | 🟠 Restringido | Hash en logs, minimal disclosure |
| **Identificador.metadata** | 🟠 Restringido | Encryption at rest |
| **HistorialIdentificadores.datosAnteriores** | 🟡 Confidencial | Access control |
| **HistorialIdentificadores.datosNuevos** | 🟡 Confidencial | Access control |
| **HistorialIdentificadores.justificacion** | 🔴 Crítico | PII encryption, access control |
| **JustificacionDesvinculacion.texto** | 🔴 Crítico | PII encryption, access control |
| **OrganismoCertificador.apiEndpoint** | 🟡 Confidencial | Internal use only |
| **FirmaHibrida** | 🔴 Crítico | PQC signatures, WORM storage |

### 16.2. Controles de Seguridad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Cifrado at rest** | AES-256-GCM | Todos los campos PII |
| **Cifrado in transit** | TLS 1.3 + mTLS | Todas las comunicaciones |
| **Firma PQC** | Ed25519 + ML-DSA-65 | FirmaHibrida VO |
| **Hash de integridad** | SHA-512 | Identificador.valor |
| **Access control** | RBAC + ABAC + ReBAC | Identificador (via tenant_id) |
| **Audit trail** | KIZUSHI WORM | Todos los cambios |
| **Privacy by design** | Publication Firewall | Identificador (perfiles públicos) |
| **Optimistic locking** | Version field | Identificador, Equino |
| **Append-only enforcement** | Triggers en BD | HistorialIdentificadores |
| **Mass assignment prevention** | DTOs estrictos | Identificador |

### 16.3. Controles de Privacidad

| Control | Implementación | Entidad/VO Afectado |
|---------|----------------|---------------------|
| **Data minimization** | Solo campos necesarios | Identificador (campos opcionales) |
| **Purpose limitation** | Consentimiento granular | OrganismoCertificador (via HITO) |
| **Storage limitation** | Políticas de retención | HistorialIdentificadores (retención permanente) |
| **Right to be forgotten** | Crypto-shredding | Identificador (via KMS key destruction) |
| **Publication Firewall** | Sanitización de PII | Identificador (perfiles públicos) |
| **Justificación protegida** | PII encryption | JustificacionDesvinculacion |
| **Historial inmutable** | Append-only triggers | HistorialIdentificadores |

---

## 17. Consideraciones Regulatorias

### 17.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en Modelo | Verificación |
|----------|-----------|--------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip (15 dígitos + checksum Luhn) | `Microchip.validar()` | Unit test |
| **UELN Standard** | Formato de UELN (15 caracteres) | `UELN.validar()` | Unit test |
| **SENASA Res. 211/2019** | Validación oficial de microchips | `OrganismoCertificador.verificarIdentificador()` | Integration test |
| **FEI Regulations** | Validación de registros FEI | `OrganismoCertificador.verificarIdentificador()` | Integration test |
| **W3C DID Core** | Identidad descentralizada | `DIDDefinitivo` VO | W3C compliance |
| **RFC 3126** | Long-Term Validation | `FirmaHibrida` con LTV Archive | Crypto audit |
| **RFC 3161** | Timestamp | `FirmaHibrida.timestamp` | Crypto audit |
| **GDPR Art. 25** | Privacy by design | Publication Firewall, PII encryption | Privacy audit |
| **Ley 14.346** | Trazabilidad completa | `HistorialIdentificadores` append-only | Compliance audit |
| **ISO 27001 A.12** | Audit trail inmutable | `HistorialIdentificadores` con triggers | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Optimistic locking, append-only | External audit |

### 17.2. Compliance Checklist

| Requisito | Entidad/VO | Verificación |
|-----------|-----------|--------------|
| **ISO 11784/11785: Microchip válido** | Microchip | Unit test |
| **UELN Standard: UELN válido** | UELN | Unit test |
| **SENASA Res. 211/2019: Validación oficial** | OrganismoCertificador | Integration test |
| **Trazabilidad completa** | HistorialIdentificadores | Compliance audit |
| **GDPR Art. 25: Privacy by design** | Publication Firewall | Privacy audit |
| **GDPR Art. 30: ROPA** | HistorialIdentificadores | Compliance audit |
| **GDPR Art. 32: Seguridad** | FirmaHibrida | Security audit |
| **RFC 3126: Long-Term Validation** | FirmaHibrida | Crypto audit |
| **RFC 3161: Timestamp** | FirmaHibrida | Crypto audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos | External audit |
| **Ley 14.346: Bienestar animal** | HistorialIdentificadores | Legal audit |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Elemento del Modelo | Origen |
|---------------------|--------|
| **Equino (Aggregate Root)** | `01_EPIC_Domain_Model.md` Sección 4.1 (extendido) |
| **Identificador (Entity)** | `01_EPIC_Domain_Model.md` Sección 5.1 (extendido) |
| **HistorialIdentificadores (Entity)** | `04_Initial_Domain_Model.md` (UMA-03) Sección 7.2 (nuevo) |
| **OrganismoCertificador (Entity)** | `01_Requirements_Specification.md` (UMA-04) RF-005 (nuevo) |
| **AlertaReVerificacion (Entity)** | `01_Requirements_Specification.md` (UMA-04) RF-016 (nuevo) |
| **SolicitudReVerificacion (Entity)** | `01_Requirements_Specification.md` (UMA-04) RF-017 (nuevo) |
| **TipoIdentificador (VO)** | `04_Identifier_Standards.md` Sección 3 (extendido) |
| **EstadoVerificacion (VO)** | `01_Requirements_Specification.md` (UMA-04) RF-006 (nuevo) |
| **Microchip (VO)** | `04_Identifier_Standards.md` Sección 4 |
| **UELN (VO)** | `04_Identifier_Standards.md` Sección 5 |
| **RegistroSENASA (VO)** | `01_Requirements_Specification.md` (UMA-04) RF-011 (nuevo) |
| **RegistroFEI (VO)** | `01_Requirements_Specification.md` (UMA-04) RF-012 (nuevo) |
| **RegistroStudBook (VO)** | `01_Requirements_Specification.md` (UMA-04) RF-013 (nuevo) |
| **JustificacionDesvinculacion (VO)** | `01_Requirements_Specification.md` (UMA-04) RF-027 (nuevo) |
| **FirmaHibrida (VO)** | `09_Cryptographic_Standards.md` Sección 3 |
| **AtributoVersionado (VO)** | `01_EPIC_Domain_Model.md` Sección 6 |

### 18.2. Trazabilidad hacia Adelante

| Elemento del Modelo | Destino |
|---------------------|---------|
| **Equino** | `05_State_Machine_Diagram.md` (estados de identificador), `08_Final_Class_Design.md` |
| **Identificador** | `10_UC_Specific_Data_Model.md` (tabla `uma.identificadores`) |
| **HistorialIdentificadores** | `10_UC_Specific_Data_Model.md` (tabla `uma.historial_identificadores`) |
| **OrganismoCertificador** | `10_UC_Specific_Data_Model.md` (tabla `uma.organismos_certificadores`) |
| **AlertaReVerificacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.alertas_reverificacion`) |
| **SolicitudReVerificacion** | `10_UC_Specific_Data_Model.md` (tabla `uma.solicitudes_reverificacion`) |
| **TipoIdentificador** | `06_API_Contract_OpenAPI.md` (endpoints) |
| **EstadoVerificacion** | `05_State_Machine_Diagram.md` (estados de identificador) |
| **Microchip** | `06_API_Contract_OpenAPI.md` (validación) |
| **UELN** | `06_API_Contract_OpenAPI.md` (validación) |
| **JustificacionDesvinculacion** | `08_Final_Class_Design.md` (implementación) |
| **FirmaHibrida** | `09_Cryptographic_Standards.md` (implementación) |
| **AtributoVersionado** | `08_Final_Class_Design.md` (versionado) |

### 18.3. Matriz de Trazabilidad

| Elemento | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|----------|-----|------|--------|------|---------|-------|
| **Equino** | RF-001 a RF-073 | RNF-001 a RNF-071 | BR-UMA-019 a BR-055 | POST /v1/equinos/{id}/identificadores | IdentificadorVinculado | UMA-04-T-* |
| **Identificador** | RF-001 a RF-008, RF-016 a RF-030 | RNF-027 a RNF-041 | BR-UMA-019 a BR-042 | POST /v1/equinos/{id}/identificadores | IdentificadorVinculado, Verificado, Actualizado, Desvinculado | UMA-04-T-I-* |
| **HistorialIdentificadores** | RF-031 a RF-034 | RNF-034, RNF-068 | BR-UMA-043 a BR-046 | GET /v1/equinos/{id}/identificadores/historial | — | UMA-04-T-I-* |
| **OrganismoCertificador** | RF-005, RF-016 a RF-019 | RNF-017, RNF-018 | BR-UMA-023 | SENASA/StudBook/FEI APIs | IdentificadorVerificado | UMA-04-T-I-* |
| **AlertaReVerificacion** | RF-016, RF-018 | RNF-018, RNF-020 | BR-UMA-028, BR-030 | — | IdentificadorReVerificado | UMA-04-T-I-* |
| **SolicitudReVerificacion** | RF-017 | RNF-018 | BR-UMA-029 | — | IdentificadorReVerificado | UMA-04-T-I-* |
| **TipoIdentificador** | RF-009 a RF-015 | RNF-031 | BR-UMA-020, BR-021 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **EstadoVerificacion** | RF-006 | RNF-031 | BR-UMA-024 | — | IdentificadorVerificado | UMA-04-T-U-* |
| **Microchip** | RF-009 | RNF-031 | BR-UMA-021, ISO 11784/11785 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **UELN** | RF-010 | RNF-031 | BR-UMA-021, UELN Standard | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **RegistroSENASA** | RF-011 | RNF-031 | BR-UMA-021, SENASA Res. 211/2019 | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **RegistroFEI** | RF-012 | RNF-031 | BR-UMA-021, FEI Regulations | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **RegistroStudBook** | RF-013 | RNF-031 | BR-UMA-021, Stud Book Standards | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **JustificacionDesvinculacion** | RF-027 | RNF-041 | BR-UMA-039 | DELETE /v1/equinos/{id}/identificadores/{id} | IdentificadorDesvinculado | UMA-04-T-U-* |
| **FirmaHibrida** | RF-045 a RF-051 | RNF-067 | BR-UMA-031, BR-032 | KIZUSHI API | — | UMA-04-T-I-* |
| **AtributoVersionado** | RF-004 | RNF-040 | BR-UMA-022 | — | — | UMA-04-T-U-* |

---

## 19. ADRs del Modelo

### 19.1. ADR-DM-UC04-001: Identificador como Entity Principal con CRUD Completo

- **Estado**: ✅ Accepted
- **Contexto:** UC04 requiere gestión CRUD completa de identificadores post-regularización.
- **Decisión:** Modelar Identificador como entity con métodos para vincular, verificar, actualizar y desvincular.
- **Consecuencias:**
  - ✅ Flexibilidad de gestión post-regularización
  - ✅ Ciclo de vida completo documentado
  - ✅ Audit trail completo
  - ⚠️ Complejidad de validaciones de seguridad
  - ⚠️ Requiere justificación para operaciones críticas
  - ⚠️ Necesita proceso formal de enmienda para correcciones

### 19.2. ADR-DM-UC04-002: HistorialIdentificadores como Entity Append-Only

- **Estado**: ✅ Accepted
- **Contexto:** Todos los cambios de identificadores deben ser trazables e inmutables para compliance.
- **Decisión:** Modelar HistorialIdentificadores como entity separada con triggers de prevención de UPDATE y DELETE.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Trazabilidad legal
  - ⚠️ Storage adicional para historial
  - ⚠️ Complejidad de queries de historial
  - ⚠️ Imposibilidad de corregir errores sin proceso formal

### 19.3. ADR-DM-UC04-003: OrganismoCertificador como Entity de Referencia

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores son certificados por organismos externos (SENASA, Stud Book, FEI).
- **Decisión:** Modelar OrganismoCertificador como entity de referencia con catálogo de organismos válidos.
- **Consecuencias:**
  - ✅ Catálogo centralizado de organismos
  - ✅ Fácil extensión a nuevos organismos
  - ✅ Validación de organismos contra catálogo
  - ⚠️ Requiere mantenimiento de catálogo
  - ⚠️ Posible desactualización si organismos cambian
  - ⚠️ Necesita sincronización con sistemas externos

### 19.4. ADR-DM-UC04-004: AlertaReVerificacion y SolicitudReVerificacion como Entities Separadas

- **Estado**: ✅ Accepted
- **Contexto:** La re-verificación puede ser automática (cada 12 meses) o manual (on-demand).
- **Decisión:** Modelar AlertaReVerificacion (automática) y SolicitudReVerificacion (manual) como entities separadas.
- **Consecuencias:**
  - ✅ Separación clara de responsabilidades
  - ✅ Fácil extensión de tipos de re-verificación
  - ✅ Audit trail separado para cada tipo
  - ⚠️ Dos entidades que mantener
  - ⚠️ Requiere coordinación entre ambas
  - ⚠️ Necesita scheduler confiable para automáticas

### 19.5. ADR-DM-UC04-005: EstadoVerificacion como VO con Máquina de Estados

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores pasan por múltiples estados de verificación (Pendiente, Verificado, Fallido, etc.).
- **Decisión:** Modelar EstadoVerificacion como VO con máquina de estados interna y validación de transiciones.
- **Consecuencias:**
  - ✅ Validación encapsulada
  - ✅ Transiciones explícitas
  - ✅ Fácil extensión de nuevos estados
  - ⚠️ Requiere definición clara de transiciones permitidas
  - ⚠️ Posible complejidad si hay muchos estados
  - ⚠️ Necesita mantenimiento de máquina de estados

### 19.6. ADR-DM-UC04-006: JustificacionDesvinculacion como VO con Validación Estricta

- **Estado**: ✅ Accepted
- **Contexto:** La desvinculación de identificadores es una operación crítica que requiere justificación detallada.
- **Decisión:** Modelar JustificacionDesvinculacion como VO con validación estricta (mínimo 50 caracteres, actor identificado, fecha registrada).
- **Consecuencias:**
  - ✅ Validación encapsulada
  - ✅ Audit trail de justificaciones
  - ✅ Prevención de desvinculaciones accidentales
  - ⚠️ Fricción adicional para usuarios
  - ⚠️ Requiere UI adecuada para capturar justificación
  - ⚠️ Necesita proceso de apelación

### 19.7. ADR-DM-UC04-007: Optimistic Locking con Version Field

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples coordinadores pueden intentar gestionar el mismo identificador simultáneamente.
- **Decisión:** Implementar optimistic locking con campo `version` en Identificador y Equino.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones
  - ✅ Mejor performance que pessimistic locking
  - ✅ Detección temprana de conflictos
  - ⚠️ Requiere manejo de errores y reintentos
  - ⚠️ Posible frustración de usuario si hay alta contención
  - ⚠️ Necesita rate limiting per identificador

### 19.8. ADR-DM-UC04-008: Soft Delete para Desvinculación

- **Estado**: ✅ Accepted
- **Contexto:** Los identificadores desvinculados no deben eliminarse físicamente para mantener audit trail.
- **Decisión:** Implementar soft delete con campos `deletedAt` y `activo = false`.
- **Consecuencias:**
  - ✅ Audit trail completo preservado
  - ✅ Posibilidad de restaurar identificadores desvinculados
  - ✅ Compliance con regulaciones de retención
  - ⚠️ Storage adicional para identificadores desvinculados
  - ⚠️ Queries deben filtrar por `activo = true`
  - ⚠️ Necesita proceso de purga periódica

### 19.9. ADR-DM-UC04-009: Integración con UMA-05 para Detección de Duplicados Fuzzy

- **Estado**: ✅ Accepted
- **Contexto:** La vinculación de nuevos identificadores debe verificar que no existan duplicados fuzzy.
- **Decisión:** Integrar con UMA-05 para detectar duplicados exactos y probables, con threshold configurable.
- **Consecuencias:**
  - ✅ Prevención de duplicados de identidad
  - ✅ Integridad de datos mejorada
  - ✅ Compliance regulatorio
  - ⚠️ Dependencia de UMA-05
  - ⚠️ Posible latencia adicional
  - ⚠️ Necesita threshold de confianza configurable

### 19.10. ADR-DM-UC04-010: Fallback Graceful para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book y FEI pueden fallar o tener latencia alta.
- **Decisión:** Implementar fallback graceful: si la API falla, continuar con validación local + flag `pending_verification`.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio cuando APIs disponibles
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Vinculación no bloqueada
  - ⚠️ Posible vinculación sin validación oficial completa
  - ⚠️ Requiere job de reconciliación
  - ⚠️ Necesita circuit breakers

---

## 20. Riesgos Específicos del Modelo

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-DM-UC04-001** | SENASA API cambia sin aviso | 3 | 4 | 12 | Versioned integration + monitoring | Integration Lead |
| **RISK-DM-UC04-002** | Stud Book no permite integración | 2 | 3 | 6 | Manual entry + partnership development | Partnerships Lead |
| **RISK-DM-UC04-003** | FEI bloquea acceso por costo | 2 | 2 | 4 | Alternative data sources + negotiation | Partnerships Lead |
| **RISK-DM-UC04-004** | KIZUSHI no escala bajo carga | 2 | 5 | 10 | Auto-scaling + buffer + DLQ | SRE Lead |
| **RISK-DM-UC04-005** | SHUGO IAM tiene downtime | 2 | 5 | 10 | Multi-region + token cache | Security Lead |
| **RISK-DM-UC04-006** | Organismo externo no disponible | 3 | 4 | 12 | Circuit breakers + fallbacks + reconciliation job | Integration Lead |
| **RISK-DM-UC04-007** | Detección de duplicados falsa positiva | 3 | 3 | 9 | Threshold configurable + manual review | ML Engineer |
| **RISK-DM-UC04-008** | Re-verificación periódica falla | 3 | 3 | 9 | Retry + alerting + manual fallback | SRE Lead |
| **RISK-DM-UC04-009** | Desvinculación insegura por bug | 2 | 5 | 10 | Testing exhaustivo + validation layers | QA Lead |
| **RISK-DM-UC04-010** | Historial de identificadores se corrompe | 1 | 5 | 5 | Append-only triggers + backup inmutable | DBA Lead |

---

## 21. Referencias Cruzadas

### 21.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` (UMA-04) | Requisitos que el modelo debe satisfacer |
| `02_Use_Case_Diagram.md` (UMA-04) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | Flujos que manipulan el modelo |
| `01_Requirements_Specification.md` (UMA-03) | Predecesor: equino debe estar en estado Activo |
| `01_EPIC_Domain_Model.md` | Modelo completo del EPIC (superconjunto) |
| `02_Equine_Lifecycle_State_Model.md` | Estado Activo requerido |
| `03_Business_Rules_Catalog.md` | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` | Estándares de identificación |
| `05_Data_Dictionary.md` | Diccionario de datos |
| `05_State_Machine_Diagram.md` | Estados de identificador |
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
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | Criptografía post-cuántica |
| **RFC 3126** | IETF | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **RFC 3161** | IETF | https://tools.ietf.org/html/rfc3161 | Timestamps |
| **RFC 4122** | IETF | https://tools.ietf.org/html/rfc4122 | UUID |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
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
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del modelo de dominio con 1 aggregate root (Equino con gestión CRUD), 5 entidades (Identificador, HistorialIdentificadores, OrganismoCertificador, AlertaReVerificacion, SolicitudReVerificacion), 10 value objects (TipoIdentificador, EstadoVerificacion, Microchip, UELN, RegistroSENASA, RegistroFEI, RegistroStudBook, JustificacionDesvinculacion, FirmaHibrida, AtributoVersionado), 9 enumeraciones, 18 relaciones, 22 invariantes, 20 reglas de negocio, 8 ejemplos de instanciación, roadmap de evolución, consideraciones de persistencia, seguridad/privacidad, regulatorias, trazabilidad completa, 10 ADRs y 10 riesgos |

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
- **Anexo J:** ISO 11784/11785 Standard
- **Anexo K:** UELN Standard (WAHO)
- **Anexo L:** SENASA Resolución 211/2019
- **Anexo M:** FEI Regulations
- **Anexo N:** NIST PQC Standards (FIPS 203, 204, 205)
- **Anexo O:** RFC 3126 (LTV)
- **Anexo P:** RFC 3161 (Timestamp)
- **Anexo Q:** RFC 4122 (UUID)
- **Anexo R:** GDPR Art. 25 (Privacy by Design)
- **Anexo S:** Ley 14.346 (Bienestar Animal Argentina)
- **Anexo T:** Ley 25.326 (Protección de Datos Argentina)
- **Anexo U:** ISO 27001 (Security Management)
- **Anexo V:** SOC 2 Type II (Security Controls)

---

<div align="center">
<i>馬 — "Caballo" — El modelo de dominio inicial como base de la gestión completa de identificadores en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el modelo de dominio inicial del UC UMA-04. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel y desarrolladores.</i>
</div>