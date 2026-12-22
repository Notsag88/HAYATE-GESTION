# 06_Robustness_Diagram — Diagrama de Robustez del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Robustez (BCE) — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Legal Counsel, Compliance Officers, DPOs, QA Leads y auditores de diseño  
> **Estándar de Referencia:** UML 2.5, Jacobson's Boundary-Control-Entity (BCE), ICONIX Process, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama de Robustez](#3-principios-de-diseño-del-diagrama-de-robustez)
- [4. Contexto en el Proceso de Diseño](#4-contexto-en-el-proceso-de-diseño)
- [5. Diagrama de Robustez Principal (BCE Completo)](#5-diagrama-de-robustez-principal-bce-completo)
- [6. Componentes Boundary (Interfaces)](#6-componentes-boundary-interfaces)
- [7. Componentes Control (Coordinadores)](#7-componentes-control-coordinadores)
- [8. Componentes Entity (Entidades de Dominio)](#8-componentes-entity-entidades-de-dominio)
- [9. Actores Externos](#9-actores-externos)
- [10. Reglas de Conexión BCE](#10-reglas-de-conexión-bce)
- [11. Matriz de Componentes vs. Requisitos](#11-matriz-de-componentes-vs-requisitos)
- [12. Matriz de Componentes vs. Actividades](#12-matriz-de-componentes-vs-actividades)
- [13. Matriz de Componentes vs. Estados](#13-matriz-de-componentes-vs-estados)
- [14. Flujos de Interacción Principales](#14-flujos-de-interacción-principales)
- [15. Consideraciones de Seguridad y Privacidad](#15-consideraciones-de-seguridad-y-privacidad)
- [16. Consideraciones de Performance](#16-consideraciones-de-performance)
- [17. Consideraciones Regulatorias, de Compliance y Éticas](#17-consideraciones-regulatorias-de-compliance-y-éticas)
- [18. Trazabilidad](#18-trazabilidad)
- [19. ADRs del Diagrama](#19-adrs-del-diagrama)
- [20. Riesgos Específicos](#20-riesgos-específicos)
- [21. Evolución hacia el Diagrama de Secuencia](#21-evolución-hacia-el-diagrama-de-secuencia)
- [22. Referencias Cruzadas](#22-referencias-cruzadas)
- [23. Historial de Cambios](#23-historial-de-cambios)
- [24. Anexos](#24-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Robustness Diagram** (también conocido como **Boundary-Control-Entity** o **BCE**) modela la **arquitectura estática de interacción** del caso de uso **UMA-06: Registrar Nacimiento**, siguiendo la metodología de **Ivar Jacobson** y el proceso **ICONIX**. Documenta cómo los **actores** interactúan con las **interfaces (Boundary)**, cómo la **lógica de coordinación (Control)** orquesta las operaciones, y cómo las **entidades de dominio (Entity)** persisten y validan el estado del sistema, con énfasis en las particularidades únicas de este UC:

- **Registro de nacimiento** con información genealógica completa
- **Vinculación con padres** (madre y padre verificados)
- **Asignación de identificadores provisionales** (UELN provisional, código de caso)
- **Validación de información genealógica** con stud books oficiales
- **Verificación de parentesco mediante DNA** (opcional pero recomendado)
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración bidireccional** con UMA-05 (detección duplicados) y UMA-11 (genealogía)
- **Fallback graceful** a validación manual cuando stud books fallan
- **Certificado temporal** cuando emisión permanente falla
- **Notificación diferida** cuando SENASA no responde
- **Protección especial** para datos DNA (GDPR Art. 9)
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Puente entre análisis y diseño**: Conecta el Use Case Diagram y el Activity Diagram con el Sequence Diagram y el Class Design
2. **Identificar componentes**: Boundary, Control y Entity con responsabilidades claras
3. **Validar arquitectura**: Verificar que el diseño soporta todos los requisitos y flujos
4. **Detectar gaps**: Identificar componentes faltantes antes de la implementación
5. **Facilitar trazabilidad**: Mapear componentes a requisitos, actividades y estados
6. **Servir de base**: Para el diagrama de secuencia y el diseño final de clases
7. **Documentar responsabilidades**: De cada componente del sistema
8. **Validar reglas BCE**: Asegurar que las conexiones siguen las reglas de Jacobson
9. **Modelar genealogía**: Componentes específicos para validación con stud books
10. **Modelar certificación**: Componentes para emisión de certificados con validez legal
11. **Modelar integración bidireccional**: Con UMA-05 y UMA-11
12. **Modelar fallbacks graceful**: A validación manual, notificación diferida, certificado temporal

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama de robustez principal** con todos los componentes BCE
- ✅ **12 componentes Boundary** (interfaces de usuario, API, sistemas regulatorios, ML, genealogía)
- ✅ **26 componentes Control** (coordinadores de lógica de negocio)
- ✅ **6 componentes Entity** (aggregate root, entidades, VOs relacionados)
- ✅ **10 componentes Value Object** (tipos, estados, identificadores)
- ✅ **12 actores** (3 primarios, 6 secundarios internos, 3 secundarios externos)
- ✅ **Reglas de conexión BCE** validadas
- ✅ **3 matrices de trazabilidad** (vs. requisitos, actividades, estados)
- ✅ **8 flujos de interacción** principales (uno por cada operación clave)
- ✅ **Consideraciones de seguridad, privacidad, performance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **10 riesgos** específicos
- ✅ **Evolución** hacia el diagrama de secuencia

### 1.4. No Alcance

- ❌ Diagrama de secuencia detallado (→ `07_Sequence_Diagram.md`)
- ❌ Diseño final de clases (→ `08_Final_Class_Design.md`)
- ❌ Implementación de código (→ repositorio de código)
- ❌ Diagrama de componentes/deploy (→ `UMA_Engine_Architecture.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | **Fuente**: requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-06) | **Refina**: actores y casos de uso en componentes |
| `03_Activity_Diagram.md` (UMA-06) | **Implementa**: actividades como componentes BCE |
| `04_Initial_Domain_Model.md` (UMA-06) | **Refina**: entidades y VOs en componentes Entity |
| `05_State_Machine_Diagram.md` (UMA-06) | **Complementa**: estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/11) | **Integración bidireccional**: validación de padres, detección duplicados, genealogía |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones dinámicas entre componentes |
| `08_Final_Class_Design.md` | **Evoluciona**: diseño final de clases |
| `10_Privacy_Retention_LegalHold.md` | **Rige**: privacidad (GDPR Art. 9 para DNA) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Jacobson's Boundary-Control-Entity (BCE)

**Origen:** Propuesto por Ivar Jacobson en "Object-Oriented Software Engineering" (1992).

**Conceptos clave:**

| Concepto | Símbolo UML | Responsabilidad | Ejemplo en UC06 |
|----------|-------------|-----------------|-----------------|
| **Actor** | Stick figure | Inicia o recibe información del sistema | Coordinador, Veterinario, Propietario |
| **Boundary** | Rectángulo con círculo y línea | Interfaz entre sistema y actores | WebFormRegistro, APIEndpoint, StudBookService_IF |
| **Control** | Rectángulo con círculo y flecha curva | Coordina lógica de negocio | NacimientoRegistrationCoordinator, StudBookValidator |
| **Entity** | Rectángulo con círculo y línea inferior | Datos persistentes del dominio | Nacimiento, CertificadoNacimiento, ValidacionGenealogica |

### 2.2. Reglas de Conexión BCE

| Regla | Descripción | Validación en UC06 |
|-------|-------------|-------------------|
| **R1** | Actor → Boundary | ✅ Coordinador → WebFormRegistro |
| **R2** | Boundary → Control | ✅ WebFormRegistro → NacimientoRegistrationCoordinator |
| **R3** | Control → Entity | ✅ NacimientoRegistrationCoordinator → Nacimiento |
| **R4** | Control → Control | ✅ NacimientoRegistrationCoordinator → StudBookValidator |
| **R5** | Entity → Entity | ✅ Nacimiento → CertificadoNacimiento |
| **R6** | ❌ Actor → Control (prohibido) | ✅ No existe en UC06 |
| **R7** | ❌ Actor → Entity (prohibido) | ✅ No existe en UC06 |
| **R8** | ❌ Boundary → Boundary (prohibido) | ✅ No existe en UC06 |
| **R9** | ❌ Boundary → Entity (prohibido) | ✅ No existe en UC06 |
| **R10** | ❌ Entity → Control (prohibido) | ✅ No existe en UC06 |
| **R11** | ❌ Entity → Boundary (prohibido) | ✅ No existe en UC06 |

### 2.3. Proceso ICONIX

**Fases aplicadas:**

1. **Domain Modeling** → `04_Initial_Domain_Model.md` ✅
2. **Use Case Modeling** → `02_Use_Case_Diagram.md` ✅
3. **Robustness Analysis** → **Este documento** 🎯
4. **Sequence Diagrams** → `07_Sequence_Diagram.md` ⏳
5. **Class Design** → `08_Final_Class_Design.md` ⏳

### 2.4. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **RD1** | **Single Responsibility** | Cada componente tiene una responsabilidad clara |
| **RD2** | **High Cohesion** | Componentes relacionados están juntos |
| **RD3** | **Low Coupling** | Dependencias mínimas entre componentes |
| **RD4** | **BCE Compliance** | Todas las conexiones siguen reglas de Jacobson |
| **RD5** | **Traceability** | Cada componente trazable a requisitos |
| **RD6** | **Testability** | Componentes diseñados para ser testeables |
| **RD7** | **Reusability** | Controls reutilizables entre UCs |
| **RD8** | **Completeness** | Todos los flujos cubiertos por componentes |
| **RD9** | **Consistency** | Notación UML estándar en todo el diagrama |
| **RD10** | **Readability** | Diagrama legible y bien organizado |
| **RD11** | **Genealogy-Aware** | Componentes específicos para gestión genealógica |
| **RD12** | **Certification-Aware** | Componentes para emisión de certificados legales |
| **RD13** | **Regulatory-Aware** | Componentes para integración con SENASA, stud books |
| **RD14** | **Privacy-Aware** | Componentes para protección de datos DNA (GDPR Art. 9) |
| **RD15** | **Graceful Fallback** | Componentes para fallbacks (manual, diferido, temporal) |
| **RD16** | **Bidirectional Integration** | Componentes para integración con UMA-05 y UMA-11 |
| **RD17** | **DNA Verification** | Componentes para verificación opcional de parentesco |

---

## 3. Principios de Diseño del Diagrama de Robustez

### 3.1. Convenciones de Nomenclatura

| Tipo | Convención | Ejemplo |
|------|-----------|---------|
| **Actor** | Sustantivo en mayúsculas | `Coordinador`, `Veterinario`, `Propietario` |
| **Boundary** | Sustantivo + tipo de interfaz | `WebFormRegistro`, `APIEndpoint`, `StudBookService_IF` |
| **Control** | Sustantivo + "Coordinator/Service/Manager/Validator" | `NacimientoRegistrationCoordinator`, `StudBookValidator` |
| **Entity** | Sustantivo de dominio | `Nacimiento`, `CertificadoNacimiento`, `ValidacionGenealogica` |
| **Value Object** | Sustantivo de dominio | `UELNProvisional`, `CodigoCaso`, `FechaNacimiento` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Boundary | Interfaces de usuario y API |
| **🟢 Verde** | Control | Lógica de coordinación |
| **🟠 Naranja** | Entity | Entidades de dominio |
| **🟣 Morado** | Value Object | Objetos de valor inmutables |
| **⚫ Negro** | Actor | Actores humanos y sistemas |
| **🔴 Rojo** | Regulatory Component | Componentes regulatorios (SENASA, stud books) |
| **🟡 Amarillo** | Certification Component | Componentes de certificación |
| **🟤 Marrón** | DNA Component | Componentes de verificación DNA |

### 3.3. Anotaciones de Componentes

Cada componente incluye:

```
[Nombre]
<<stereotype>>
- atributos clave
+ métodos públicos
[SLA: <target]
[RFs: RF-XXX]
[REG: ISO/UELN/SENASA]
[ETH: GDPR Art. 9]
```

---

## 4. Contexto en el Proceso de Diseño

### 4.1. Posición del Robustness Diagram en el Flujo de Diseño

```plantuml
@startuml Design_Process_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Diseño — Posición del Robustness Diagram (疾風)

rectangle "📋 Análisis" {
    rectangle "Requirements\nSpecification" as Req
    rectangle "Use Case\nDiagram" as UC
    rectangle "Activity\nDiagram" as Act
}

rectangle "🏗️ Diseño" {
    rectangle "Domain Model\n(Initial)" as DM
    rectangle "State Machine\nDiagram" as SM
    rectangle "Robustness\nDiagram" as RD
    rectangle "Sequence\nDiagram" as SD
    rectangle "Final Class\nDesign" as CD
}

rectangle "⚙️ Implementación" {
    rectangle "Código\nTypeScript" as Code
    rectangle "Tests\nUnit/Int/E2E" as Tests
}

Req --> UC : "Refina"
UC --> Act : "Detalla flujos"
Act --> DM : "Identifica entidades"
DM --> SM : "Modela estados"
SM --> RD : "Asigna responsabilidades"
RD --> SD : "Define interacciones"
SD --> CD : "Diseña clases"
CD --> Code : "Implementa"
Code --> Tests : "Valida"

note right of RD
  **ESTE DOCUMENTO:**
  Puente entre análisis
  estático y diseño
  dinámico
end note

@enduml
```

### 4.2. Evolución desde el Modelo de Dominio Inicial

| Elemento en `04_Initial_Domain_Model.md` | Evolución en Robustness Diagram |
|------------------------------------------|--------------------------------|
| **Aggregate Root: Equino** | → Entity `Equino` + Control `NacimientoRegistrationCoordinator` |
| **Entity: Nacimiento** | → Entity `Nacimiento` + Controls `UELNGenrator`, `CodigoCasoGenerator` |
| **Entity: CertificadoNacimiento** | → Entity `CertificadoNacimiento` + Control `CertificateIssuer` |
| **Entity: ValidacionGenealogica** | → Entity `ValidacionGenealogica` + Control `StudBookValidator` |
| **Entity: VerificacionDNA** | → Entity `VerificacionDNA` + Control `DNAVerificationService` |
| **Entity: Genealogia** | → Entity `Genealogia` + Control `GenealogyService` |
| **VO: UELNProvisional** | → VO `UELNProvisional` + Control `UELNGenrator` |
| **VO: CodigoCaso** | → VO `CodigoCaso` + Control `CodigoCasoGenerator` |
| **VO: FechaNacimiento** | → VO `FechaNacimiento` + Control `FechaValidator` |
| **VO: LugarNacimiento** | → VO `LugarNacimiento` |
| **VO: Sexo** | → VO `Sexo` |
| **VO: Raza** | → VO `Raza` + Control `CompatibilidadValidator` |
| **VO: ColorCapa** | → VO `ColorCapa` |
| **VO: CaracteristicasDistintivas** | → VO `CaracteristicasDistintivas` |
| **VO: Foto** | → VO `Foto` + Control `PhotoEncryptionService` |
| **VO: ResultadoDNA** | → VO `ResultadoDNA` + Control `DNAResultValidator` |

### 4.3. Diferencias Clave con UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 |
|---------|--------|--------|--------|--------|--------|--------|
| **Boundaries** | 9 | 13 | 12 | 12 | 14 | **12** (+ StudBookService_IF, SENASA_IF, DNALab_IF) |
| **Controls** | 10 | 18 | 20 | 26 | 28 | **26** (+ NacimientoRegistrationCoordinator, ParentValidator, CompatibilityValidator, UELNGenrator, CodigoCasoGenerator, StudBookValidator, CertificateIssuer, DNAVerificationService, GenealogyService, UMA05IntegrationService, UMA11IntegrationService, FallbackManager) |
| **Entities** | 5 | 7 | 9 | 6 | 8 | **6** (+ Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia) |
| **Value Objects** | 8 | 11 | 12 | 10 | 12 | **10** (+ UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa, CaracteristicasDistintivas, Foto, ResultadoDNA) |
| **Actors** | 11 | 13 | 11 | 13 | 14 | **12** (+ SENASA, Stud Books, Laboratorio DNA) |
| **Regulatory Components** | 0 | 0 | 3 | 3 | 3 | **3** (SENASA, Stud Books, Laboratorio DNA) |
| **Certification Components** | 0 | 0 | 0 | 0 | 0 | **1** (CertificateIssuer) |
| **Genealogy Components** | 0 | 0 | 0 | 0 | 0 | **2** (StudBookValidator, GenealogyService) |
| **DNA Components** | 0 | 0 | 0 | 0 | 0 | **2** (DNAVerificationService, DNAResultValidator) |
| **Fallback Components** | 0 | 0 | 0 | 0 | 0 | **1** (FallbackManager) |
| **Bidirectional Integration** | No | No | No | No | Sí | **Sí** (UMA-05 + UMA-11) |

---

## 5. Diagrama de Robustez Principal (BCE Completo)

### 5.1. Diagrama UML Completo

```plantuml
@startuml UC06_Robustness_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 7
skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #424242
}

title Diagrama de Robustez (BCE) — UC06: Registrar Nacimiento (疾風)

' ===== ACTORES PRIMARIOS =====
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Veterinario\nDNA" as Vet #1976D2
actor "Propietario" as Prop #1976D2

' ===== ACTORES SECUNDARIOS INTERNOS =====
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "SHUGO IAM" as SHUGO #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575
actor "UMA-05\n(Detección Duplicados)" as UMA05 #757575
actor "UMA-11\n(Gestión Genealogía)" as UMA11 #757575

' ===== ACTORES SECUNDARIOS EXTERNOS =====
actor "SENASA\n(Regulador)" as SENASA #D32F2F
actor "Stud Books\n(Registros Genealógicos)" as StudBooks #D32F2F
actor "Laboratorio DNA\n(Certificación)" as DNALab #795548

' ===== BOUNDARIES =====
package "🔵 Boundaries (Interfaces)" {
    boundary "WebForm\nRegistro Nacimiento" as WebForm #1976D2
    boundary "API Endpoint\n/v1/nacimientos/*" as API #1976D2
    boundary "StudBook Service\nInterface" as StudBook_IF #D32F2F
    boundary "SENASA Interface\n(REST)" as SENASA_IF #D32F2F
    boundary "DNA Lab\nInterface" as DNALab_IF #795548
    boundary "UMA-05\nInterface" as UMA05_IF #1976D2
    boundary "UMA-11\nInterface" as UMA11_IF #1976D2
    boundary "SHUGO Interface\n(OIDC + SCIM)" as SHUGO_IF #1976D2
    boundary "KIZUSHI Interface\n(gRPC + REST)" as KIZUSHI_IF #1976D2
    boundary "HITO Interface\n(REST)" as HITO_IF #1976D2
    boundary "NOTIFY Interface\n(Event-driven)" as NOTIFY_IF #1976D2
    boundary "Job Scheduler\nInterface" as Scheduler_IF #1976D2
}

' ===== CONTROLS =====
package "🟢 Controls (Coordinadores)" {
    control "Nacimiento\nRegistration\nCoordinator" as NacRegCoord #388E3C
    control "Authentication\nValidator" as AuthVal #388E3C
    control "Authorization\nValidator" as AuthzVal #388E3C
    control "Parent\nValidator" as ParentVal #388E3C
    control "Compatibility\nValidator" as CompatVal #388E3C
    control "UELN\nGenerator" as UELNGen #388E3C
    control "CodigoCaso\nGenerator" as CodigoGen #388E3C
    control "StudBook\nValidator" as StudBookVal #D32F2F
    control "DNA Verification\nService" as DNAVerif #795548
    control "DNA Result\nValidator" as DNAResultVal #795548
    control "Certificate\nIssuer" as CertIssuer #F57C00
    control "Genealogy\nService" as GenealogySvc #388E3C
    control "UMA-05\nIntegration" as UMA05Int #388E3C
    control "UMA-11\nIntegration" as UMA11Int #388E3C
    control "Fallback\nManager" as FallbackMgr #388E3C
    control "Notification\nService" as NotifSvc #388E3C
    control "Audit Trail\nManager" as AuditMgr #388E3C
    control "Persistence\nManager" as PersistMgr #388E3C
    control "Event\nPublisher" as EventPub #388E3C
    control "Sealing\nManager" as SealMgr #388E3C
    control "Stakeholder\nNotifier" as StakeNotif #388E3C
    control "Photo Encryption\nService" as PhotoEnc #388E3C
    control "DNA Data\nEncryption" as DNAEnc #795548
    control "Job Scheduler\nService" as JobSvc #388E3C
    control "Consent\nValidator" as ConsentVal #388E3C
    control "ZKP\nGenerator" as ZKPGen #795548
}

' ===== ENTITIES =====
package "🟠 Entities (Dominio)" {
    entity "Equino\n(Aggregate Root)" as Equino #F57C00
    entity "Nacimiento" as Nacimiento #F57C00
    entity "CertificadoNacimiento" as Certificado #F57C00
    entity "ValidacionGenealogica" as ValGen #F57C00
    entity "VerificacionDNA" as VerifDNA #795548
    entity "Genealogia" as Genealogia #F57C00
}

' ===== VALUE OBJECTS =====
package "🟣 Value Objects" {
    entity "UELNProvisional" as UELN #7B1FA2
    entity "CodigoCaso" as Codigo #7B1FA2
    entity "FechaNacimiento" as Fecha #7B1FA2
    entity "LugarNacimiento" as Lugar #7B1FA2
    entity "Sexo" as Sexo #7B1FA2
    entity "Raza" as Raza #7B1FA2
    entity "ColorCapa" as Color #7B1FA2
    entity "CaracteristicasDistintivas" as Caract #7B1FA2
    entity "Foto" as Foto #7B1FA2
    entity "ResultadoDNA" as ResultDNA #7B1FA2
    entity "AuditEntry" as AuditEntry #7B1FA2
    entity "FirmaHibrida" as Firma #7B1FA2
}

' ===== RELACIONES ACTOR → BOUNDARY =====
Coord --> WebForm : "Registra nacimiento\nVincula padres\nSolicita certificado"
Vet --> WebForm : "Verifica DNA\n(emite resultado)"
Prop --> WebForm : "Solicita certificado\nConsulta genealogía"
Scheduler_IF --> JobSvc : "Trigger reintentos"

' ===== RELACIONES BOUNDARY → CONTROL =====
WebForm --> NacRegCoord : "Submit registro"
API --> NacRegCoord : "Forward request"
StudBook_IF --> StudBookVal : "Validate genealogy"
SENASA_IF --> NotifSvc : "Notify birth"
DNALab_IF --> DNAVerif : "Verify parentage"
UMA05_IF --> UMA05Int : "Detect duplicates"
UMA11_IF --> UMA11Int : "Register genealogy"
SHUGO_IF --> AuthVal : "Introspect token"
SHUGO_IF --> AuthzVal : "Evaluate policies"
HITO_IF --> ParentVal : "Validate parents"
KIZUSHI_IF --> AuditMgr : "Log audit entry"
KIZUSHI_IF --> SealMgr : "Seal certificate"
NOTIFY_IF --> StakeNotif : "Send notifications"

' ===== RELACIONES CONTROL → CONTROL =====
NacRegCoord --> AuthVal : "Validate auth"
NacRegCoord --> AuthzVal : "Validate perms"
NacRegCoord --> ParentVal : "Validate parents"
NacRegCoord --> CompatVal : "Validate compatibility"
NacRegCoord --> UELNGen : "Generate UELN"
NacRegCoord --> CodigoGen : "Generate code"
NacRegCoord --> StudBookVal : "Validate with stud book"
NacRegCoord --> DNAVerif : "Verify DNA"
NacRegCoord --> CertIssuer : "Issue certificate"
NacRegCoord --> GenealogySvc : "Register genealogy"
NacRegCoord --> UMA05Int : "Detect duplicates"
NacRegCoord --> UMA11Int : "Register in UMA-11"
NacRegCoord --> FallbackMgr : "Handle fallbacks"
NacRegCoord --> NotifSvc : "Notify stakeholders"
NacRegCoord --> AuditMgr : "Log audit entry"
NacRegCoord --> PersistMgr : "Persist data"
NacRegCoord --> EventPub : "Publish events"
NacRegCoord --> SealMgr : "Seal events"
NacRegCoord --> StakeNotif : "Notify stakeholders"

ParentVal --> HITO_IF : "Validate parents"
CompatVal --> Raza : "Check compatibility"
StudBookVal --> StudBook_IF : "Validate genealogy"
StudBookVal --> FallbackMgr : "Fallback if fails"
DNAVerif --> DNALab_IF : "Verify parentage"
DNAVerif --> DNAEnc : "Encrypt DNA data"
DNAVerif --> ZKPGen : "Generate ZKP proof"
DNAVerif --> DNAResultVal : "Validate result"
DNAVerif --> ConsentVal : "Validate consent"
CertIssuer --> KIZUSHI_IF : "Seal certificate"
CertIssuer --> FallbackMgr : "Fallback if fails"
GenealogySvc --> UMA11_IF : "Register genealogy"
UMA05Int --> UMA05_IF : "Detect duplicates"
UMA11Int --> UMA11_IF : "Register genealogy"
FallbackMgr --> JobSvc : "Schedule retries"
NotifSvc --> SENASA_IF : "Notify SENASA"
NotifSvc --> StudBook_IF : "Notify stud books"
NotifSvc --> NOTIFY_IF : "Notify stakeholders"
AuditMgr --> KIZUSHI_IF : "Log audit"
SealMgr --> KIZUSHI_IF : "Seal with PQC"
PhotoEnc --> Foto : "Encrypt photo"
DNAEnc --> VerifDNA : "Encrypt DNA data"
ZKPGen --> VerifDNA : "Generate ZKP proof"
JobSvc --> Scheduler_IF : "Schedule job"

' ===== RELACIONES CONTROL → ENTITY =====
PersistMgr --> Equino : "Load/Update"
PersistMgr --> Nacimiento : "Create/Update"
PersistMgr --> Certificado : "Create"
PersistMgr --> ValGen : "Create/Update"
PersistMgr --> VerifDNA : "Create/Update"
PersistMgr --> Genealogia : "Create"

NacRegCoord --> Equino : "Load parents"
ParentVal --> Equino : "Validate parents"
CompatVal --> Equino : "Check compatibility"
UELNGen --> Nacimiento : "Assign UELN"
CodigoGen --> Nacimiento : "Assign code"
CertIssuer --> Certificado : "Issue certificate"
StudBookVal --> ValGen : "Validate"
DNAVerif --> VerifDNA : "Verify"
GenealogySvc --> Genealogia : "Register"

' ===== RELACIONES ENTITY → ENTITY =====
Equino --> Nacimiento : "has 0..*"
Equino --> Certificado : "has 0..*"
Equino --> ValGen : "has 0..*"
Equino --> VerifDNA : "has 0..*"
Equino --> Genealogia : "has 0..*"

Nacimiento --> UELN : "has"
Nacimiento --> Codigo : "has"
Nacimiento --> Fecha : "has"
Nacimiento --> Lugar : "has"
Nacimiento --> Sexo : "has"
Nacimiento --> Raza : "has"
Nacimiento --> Color : "has 0..1"
Nacimiento --> Caract : "has 0..1"
Nacimiento --> Foto : "has 0..*"

Certificado --> Firma : "signed with"

ValGen --> AuditEntry : "signed with"

VerifDNA --> ResultDNA : "has 0..1"
VerifDNA --> AuditEntry : "signed with"

Genealogia --> Equino : "hijo"
Genealogia --> Equino : "madre"
Genealogia --> Equino : "padre"

' ===== RELACIONES CONTROL → ACTOR (sistemas) =====
AuthVal --> SHUGO : "OIDC introspection"
AuthzVal --> SHUGO : "RBAC/ABAC check"
ParentVal --> HITO : "Validate parents"
StudBookVal --> StudBooks : "Validate genealogy"
DNAVerif --> DNALab : "Verify parentage"
NotifSvc --> SENASA : "Notify birth"
NotifSvc --> StudBooks : "Notify registration"
StakeNotif --> NOTIFY : "Send notifications"
StakeNotif --> UMA05 : "Detect duplicates"
StakeNotif --> UMA11 : "Register genealogy"
AuditMgr --> KIZUSHI : "Log audit"
SealMgr --> KIZUSHI : "Seal with PQC"

note right of NacRegCoord
  **Control Principal:**
  Coordina todas las operaciones
  de registro de nacimiento
  con información genealógica
end note

note right of StudBookVal
  **Validación Genealógica:**
  - Consulta stud books oficiales
  - Verifica pureza de raza
  - Valida líneas de sangre
  - Fallback a validación manual
end note

note right of DNAVerif
  **Verificación DNA:**
  - Opcional pero recomendada
  - Confirma parentesco biológico
  - GDPR Art. 9 compliance
  - Cifrado AES-256-GCM + ZKP
end note

note right of CertIssuer
  **Emisión de Certificado:**
  - Validez legal
  - Firma PQC + LTV
  - Información genealógica
  - Almacenado en KIZUSHI WORM
end note

note right of FallbackMgr
  **Fallback Manager:**
  - Validación manual si stud book falla
  - Notificación diferida si SENASA falla
  - Certificado temporal si KIZUSHI falla
end note

@enduml
```

### 5.2. Resumen de Componentes

| Tipo | Cantidad | Ejemplos Clave |
|------|----------|----------------|
| **Actores Primarios** | 3 | Coordinador, Veterinario, Propietario |
| **Actores Secundarios Internos** | 6 | KIZUSHI, SHUGO, HITO, NOTIFY, UMA-05, UMA-11 |
| **Actores Secundarios Externos** | 3 | SENASA, Stud Books, Laboratorio DNA |
| **Boundaries** | 12 | WebForm, API, StudBook Service, SENASA, DNA Lab, UMA-05, UMA-11, SHUGO, KIZUSHI, HITO, NOTIFY, Job Scheduler |
| **Controls** | 26 | NacimientoRegistrationCoordinator, ParentValidator, CompatibilityValidator, UELNGenrator, CodigoCasoGenerator, StudBookValidator, DNAVerificationService, DNAResultValidator, CertificateIssuer, GenealogyService, UMA05Integration, UMA11Integration, FallbackManager, NotificationService, AuditTrailManager, PersistenceManager, EventPublisher, SealingManager, StakeholderNotifier, PhotoEncryptionService, DNADataEncryption, JobSchedulerService, ConsentValidator, ZKPGenerator |
| **Entities** | 6 | Equino, Nacimiento, CertificadoNacimiento, ValidacionGenealogica, VerificacionDNA, Genealogia |
| **Value Objects** | 12 | UELNProvisional, CodigoCaso, FechaNacimiento, LugarNacimiento, Sexo, Raza, ColorCapa, CaracteristicasDistintivas, Foto, ResultadoDNA, AuditEntry, FirmaHibrida |
| **TOTAL** | **64** | — |

---

## 6. Componentes Boundary (Interfaces)

### 6.1. Catálogo de Boundaries

| ID | Boundary | Tipo | Actor Principal | Protocolo | SLA | Regulatory/Ethics |
|----|----------|------|-----------------|-----------|-----|-------------------|
| **B-001** | WebForm Registro Nacimiento | UI Web | Coordinador/Veterinario/Propietario | HTTPS + WebSocket | < 200ms render | GDPR Art. 9 |
| **B-002** | API Endpoint /v1/nacimientos/* | REST API | Todos | HTTPS + JSON | < 500ms p95 | — |
| **B-003** | StudBook Service Interface | REST | Sistema | HTTPS + API Key | < 2000ms | UELN Standard |
| **B-004** | SENASA Interface | REST | Sistema | HTTPS + API Key | < 2000ms | SENASA Res. 211/2019 |
| **B-005** | DNA Lab Interface | REST + File upload | Sistema | HTTPS + API Key | < 5000ms | DNA testing regulations |
| **B-006** | UMA-05 Interface | Event-driven + REST | Sistema | Kafka + REST | < 500ms | — |
| **B-007** | UMA-11 Interface | Event-driven + REST | Sistema | Kafka + REST | < 500ms | — |
| **B-008** | SHUGO Interface | OIDC + SCIM | Sistema | HTTPS + JWT | < 50ms | — |
| **B-009** | KIZUSHI Interface | gRPC + REST | Sistema | mTLS + Protobuf | < 200ms | RFC 3126, RFC 3161 |
| **B-010** | HITO Interface | REST | Sistema | HTTPS + JWT | < 100ms | — |
| **B-011** | NOTIFY Interface | Event-driven | Sistema | Kafka + HTTPS | < 500ms async | — |
| **B-012** | Job Scheduler Interface | REST | Sistema | HTTPS + JWT | < 200ms | — |

### 6.2. Descripción Detallada de Boundaries

#### **B-001: WebForm Registro Nacimiento**

| Atributo | Valor |
|----------|-------|
| **Tipo** | UI Web (React/Next.js) |
| **Responsabilidad** | Interfaz web para registro de nacimientos |
| **Actor Principal** | Coordinador de Santuario |
| **Flujo** | Formulario de registro + selección de padres + validación genealógica + emisión de certificado |
| **Características** | Validación en tiempo real, búsqueda de padres, preview de certificado, descarga PDF |
| **Accesibilidad** | WCAG 2.1 AA compliant |
| **Offline** | No (requiere conectividad para validación con stud books) |
| **Idiomas** | es-AR, en-US, pt-BR |
| **RFs Relacionados** | RF-001 a RF-008, RF-009 a RF-016 |
| **RNFs Relacionados** | RNF-037 a RNF-046 |
| **Ética** | GDPR Art. 9 (consentimiento para DNA) |

**Interacciones:**

```
Coordinador → WebForm: Ingresa datos de nacimiento
WebForm → NacimientoRegistrationCoordinator: Submit registro
NacimientoRegistrationCoordinator → WebForm: Retorna resultado (201/400/404/409)
WebForm → Coordinador: Muestra confirmación o error
```

---

#### **B-003: StudBook Service Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Validación de genealogía con stud books oficiales |
| **Actor Principal** | Sistema (NacimientoRegistrationCoordinator → StudBookValidator) |
| **Flujo** | Enviar datos genealógicos → Stud book valida → Retornar resultado |
| **Características** | Validación de pureza de raza, validación de líneas de sangre, circuit breaker |
| **Protocolo** | HTTPS + API Key |
| **SLA** | < 2000ms |
| **Fallback** | Validación manual con ticket |
| **RFs Relacionados** | RF-021, RF-022, RF-023 |
| **RNFs Relacionados** | RNF-004 |
| **Regulatory** | UELN Standard, Stud Book Standards |

**Interacciones:**

```
StudBookValidator → StudBook_IF: POST /v1/studbook/validate
StudBook_IF → StudBooks: REST call
StudBooks → StudBook_IF: ValidationResult
StudBook_IF → StudBookValidator: Resultado
```

---

#### **B-004: SENASA Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API |
| **Responsabilidad** | Notificación oficial de nacimientos |
| **Actor Principal** | Sistema (NotificationService → SENASA) |
| **Flujo** | Enviar datos de nacimiento → SENASA confirma → Retornar ack |
| **Características** | Notificación automática, circuit breaker, fallback a notificación diferida |
| **Protocolo** | HTTPS + API Key |
| **SLA** | < 2000ms |
| **Fallback** | Job diferido con exponential backoff |
| **RFs Relacionados** | RF-039 |
| **RNFs Relacionados** | RNF-019 |
| **Regulatory** | SENASA Res. 211/2019 |

---

#### **B-005: DNA Lab Interface**

| Atributo | Valor |
|----------|-------|
| **Tipo** | REST API + File upload |
| **Responsabilidad** | Verificación de parentesco mediante DNA |
| **Actor Principal** | Sistema (DNAVerificationService → Laboratorio DNA) |
| **Flujo** | Enviar muestras → Laboratorio procesa → Retornar resultado |
| **Características** | Procesamiento asíncrono (días/semanas), resultados cifrados |
| **Protocolo** | HTTPS + API Key |
| **SLA** | < 5000ms (upload), días/semanas (procesamiento) |
| **Fallback** | Registro sin verificación DNA |
| **RFs Relacionados** | RF-026, RF-027, RF-028 |
| **RNFs Relacionados** | RNF-004 |
| **Ética** | GDPR Art. 9 (datos sensibles) |

---

## 7. Componentes Control (Coordinadores)

### 7.1. Catálogo de Controls

| ID | Control | Responsabilidad | SLA | RFs Relacionados | Regulatory/Ethics |
|----|---------|-----------------|-----|------------------|-------------------|
| **C-001** | NacimientoRegistrationCoordinator | Coordina todas las operaciones de registro de nacimiento | < 3500ms total | RF-001 a RF-070 | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| **C-002** | AuthenticationValidator | Valida autenticación con SHUGO | < 50ms | RF-029 | — |
| **C-003** | AuthorizationValidator | Valida permisos RBAC/ABAC/ReBAC | < 50ms | RF-030 | — |
| **C-004** | ParentValidator | Valida existencia y estado de padres | < 100ms | RF-009 a RF-014 | — |
| **C-005** | CompatibilityValidator | Valida compatibilidad de razas | < 50ms | RF-015 | — |
| **C-006** | UELNGenrator | Genera UELN provisional único | < 50ms | RF-017, RF-019 | UELN Standard |
| **C-007** | CodigoCasoGenerator | Genera código de caso único | < 50ms | RF-018, RF-020 | — |
| **C-008** | StudBookValidator | Valida genealogía con stud books | < 2000ms | RF-021 a RF-025 | UELN Standard |
| **C-009** | DNAVerificationService | Gestiona verificación DNA | Variable | RF-026 a RF-030 | GDPR Art. 9 |
| **C-010** | DNAResultValidator | Valida resultados DNA | < 100ms | RF-028, RF-029, RF-030 | GDPR Art. 9 |
| **C-011** | CertificateIssuer | Emite certificado de nacimiento | < 1000ms | RF-031 a RF-038 | RFC 3126, RFC 3161 |
| **C-012** | GenealogyService | Gestiona relaciones genealógicas | < 500ms | RF-047, RF-048 | — |
| **C-013** | UMA05Integration | Integra con UMA-05 para detección de duplicados | < 1000ms | RF-045, RF-046 | — |
| **C-014** | UMA11Integration | Integra con UMA-11 para gestión de genealogía | < 500ms | RF-047, RF-048 | — |
| **C-015** | FallbackManager | Gestiona fallbacks graceful | < 100ms | RF-024, RF-037, RF-043 | — |
| **C-016** | NotificationService | Gestiona notificaciones a organismos | < 500ms | RF-039, RF-040, RF-043 | SENASA Res. 211/2019 |
| **C-017** | AuditTrailManager | Gestiona audit trail inmutable | < 200ms | RF-049 a RF-053 | ISO 27001 A.12 |
| **C-018** | PersistenceManager | Persiste datos en BD con ACID | < 80ms | RF-032 | — |
| **C-019** | EventPublisher | Publica eventos de dominio en Kafka | < 20ms | RF-054 a RF-062 | — |
| **C-020** | SealingManager | Sella eventos con PQC + LTV en KIZUSHI | < 500ms | RF-035, RF-036 | RFC 3126, RFC 3161 |
| **C-021** | StakeholderNotifier | Notifica a stakeholders | < 500ms | RF-041, RF-042, RF-044 | — |
| **C-022** | PhotoEncryptionService | Cifra fotos del potro | < 100ms | RF-008 | GDPR Art. 25 |
| **C-023** | DNADataEncryption | Cifra datos DNA | < 100ms | RF-026 a RF-030 | GDPR Art. 9 |
| **C-024** | JobSchedulerService | Gestiona jobs de reintento | < 100ms | RF-037, RF-038, RF-043 | — |
| **C-025** | ConsentValidator | Valida consentimiento para DNA | < 50ms | RF-026 | GDPR Art. 9 |
| **C-026** | ZKPGenerator | Genera Zero-Knowledge Proofs | < 500ms | RF-026 a RF-030 | GDPR Art. 9 |

### 7.2. Descripción Detallada de Controls

#### **C-001: NacimientoRegistrationCoordinator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Orchestrator Control |
| **Responsabilidad** | Coordinar todas las operaciones de registro de nacimiento |
| **Dependencias** | C-002 a C-026, B-001 a B-012 |
| **Patrón** | Orchestrator (no Choreography) |
| **Transaccionalidad** | Coordina transacción ACID en C-018 |
| **Manejo de fallos** | Circuit breakers + retry + fallback + DLQ |
| **RFs Relacionados** | RF-001 a RF-070 (todos) |
| **RNFs Relacionados** | RNF-001 a RNF-065 (todos) |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346 |

**Métodos públicos:**

```typescript
class NacimientoRegistrationCoordinator {
  async registrarNacimiento(datos: RegistrarNacimientoCommand, actor: ActorContext): Promise<Result<NacimientoResponse, Error>>;
  async emitirCertificado(nacimientoId: UUID, actor: ActorContext): Promise<Result<CertificadoResponse, Error>>;
  async validarGenealogia(nacimientoId: UUID, actor: ActorContext): Promise<Result<ValidacionResponse, Error>>;
  async verificarDNA(nacimientoId: UUID, resultado: ResultadoDNA, actor: ActorContext): Promise<Result<VerificacionResponse, Error>>;
  async consultarNacimiento(nacimientoId: UUID, actor: ActorContext): Promise<Result<NacimientoResponse, Error>>;
  async listarNacimientos(filtros: FiltrosNacimiento, actor: ActorContext): Promise<Result<Nacimiento[], Error>>;
  async consultarAuditTrail(nacimientoId: UUID, actor: ActorContext): Promise<Result<AuditEntry[], Error>>;
  
  private async validateAuthentication(token: string): Promise<Result<Claims, Error>>;
  private async validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>;
  private async validateParents(madreId: UUID, padreId: UUID): Promise<Result<void, Error>>;
  private async validateCompatibility(madre: Equino, padre: Equino): Promise<Result<void, Error>>;
  private async generateUELN(): Promise<Result<UELNProvisional, Error>>;
  private async generateCodigoCaso(): Promise<Result<CodigoCaso, Error>>;
  private async validateWithStudBook(nacimiento: Nacimiento): Promise<Result<ValidacionGenealogica, Error>>;
  private async verifyDNA(nacimiento: Nacimiento, resultado: ResultadoDNA): Promise<Result<VerificacionDNA, Error>>;
  private async issueCertificate(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>;
  private async registerGenealogy(nacimiento: Nacimiento): Promise<Result<Genealogia, Error>>;
  private async detectDuplicates(nacimiento: Nacimiento): Promise<Result<void, Error>>;
  private async persistData(nacimiento: Nacimiento): Promise<Result<void, Error>>;
  private async publishEvents(nacimiento: Nacimiento): Promise<Result<void, Error>>;
  private async sealEvents(events: DomainEvent[]): Promise<Result<void, Error>>;
  private async notifyStakeholders(nacimiento: Nacimiento): Promise<Result<void, Error>>;
}
```

**Flujo de coordinación:**

```
1. validateAuthentication() → SHUGO KAGI
2. validateAuthorization() → SHUGO TORII + KIZUNA
3. validateParents() → HITO
4. validateCompatibility() → Catálogo de razas
5. detectDuplicates() → UMA-05
6. generateUELN() → UELN generator
7. generateCodigoCaso() → Codigo generator
8. persistData() → PersistenceManager (ACID transaction)
9. registerGenealogy() → UMA-11
10. validateWithStudBook() → StudBookValidator
11. [Si DNA solicitado] verifyDNA() → DNAVerificationService
12. issueCertificate() → CertificateIssuer
13. publishEvents() → EventPublisher (Kafka)
14. sealEvents() → SealingManager (KIZUSHI)
15. notifyStakeholders() → StakeholderNotifier + NOTIFY + SENASA + Stud Books
```

---

#### **C-008: StudBookValidator**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Validator Control |
| **Responsabilidad** | Validar genealogía con stud books oficiales |
| **Dependencias** | StudBook Service Interface, FallbackManager |
| **Patrón** | Validator + Circuit Breaker + Fallback |
| **RFs Relacionados** | RF-021 a RF-025 |
| **RNFs Relacionados** | RNF-004, RNF-018 |
| **Regulatory** | UELN Standard, Stud Book Standards |

**Métodos públicos:**

```typescript
class StudBookValidator {
  async validateGenealogy(nacimiento: Nacimiento): Promise<Result<ValidacionGenealogica, Error>>;
  async checkPurezaRaza(madre: Equino, padre: Equino, potro: Equino): Promise<Result<boolean, Error>>;
  async checkLineasSangre(madre: Equino, padre: Equino): Promise<Result<JSONB, Error>>;
  async createManualValidationTicket(nacimiento: Nacimiento, reason: string): Promise<Result<UUID, Error>>;
  
  private async callStudBookAPI(nacimiento: Nacimiento): Promise<Result<StudBookResponse, Error>>;
  private async handleFallback(nacimiento: Nacimiento, error: Error): Promise<Result<ValidacionGenealogica, Error>>;
}
```

---

#### **C-009: DNAVerificationService**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Service Control |
| **Responsabilidad** | Gestionar verificación DNA opcional |
| **Dependencias** | DNA Lab Interface, DNADataEncryption, ZKPGenerator, ConsentValidator, DNAResultValidator |
| **Patrón** | Service + Encryption + ZKP |
| **RFs Relacionados** | RF-026 a RF-030 |
| **RNFs Relacionados** | RNF-004, RNF-036 |
| **Ética** | GDPR Art. 9 (datos sensibles) |

**Métodos públicos:**

```typescript
class DNAVerificationService {
  async requestVerification(nacimiento: Nacimiento, veterinarioDID: DID, consentimiento: Consentimiento): Promise<Result<VerificacionDNA, Error>>;
  async processResult(verificacionId: UUID, resultado: ResultadoDNA): Promise<Result<void, Error>>;
  async encryptDNAData(data: JSONB): Promise<Result<JSONB, Error>>;
  async generateZKPProof(data: JSONB): Promise<Result<JSONB, Error>>;
  async validateConsent(consentimiento: Consentimiento): Promise<Result<boolean, Error>>;
  
  private async sendToLab(nacimiento: Nacimiento, muestras: MuestrasDNA): Promise<Result<void, Error>>;
  private async receiveResultFromLab(labId: UUID): Promise<Result<ResultadoDNA, Error>>;
}
```

---

#### **C-011: CertificateIssuer**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Issuer Control |
| **Responsabilidad** | Emitir certificado de nacimiento con validez legal |
| **Dependencias** | SealingManager, KIZUSHI Interface, FallbackManager |
| **Patrón** | Issuer + Sealing + Fallback |
| **RFs Relacionados** | RF-031 a RF-038 |
| **RNFs Relacionados** | RNF-006, RNF-062, RNF-063 |
| **Regulatory** | RFC 3126, RFC 3161 |

**Métodos públicos:**

```typescript
class CertificateIssuer {
  async issueCertificate(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>;
  async issueTemporaryCertificate(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>;
  async sealCertificate(certificado: CertificadoNacimiento): Promise<Result<LTVArchive, Error>>;
  async storeInWORM(archive: LTVArchive): Promise<Result<string, Error>>;
  async scheduleRetryJob(certificadoId: UUID): Promise<Result<void, Error>>;
  
  private async generateCertificateContent(nacimiento: Nacimiento): Promise<Result<JSONB, Error>>;
  private async signWithPQC(content: JSONB): Promise<Result<FirmaHibrida, Error>>;
}
```

---

#### **C-015: FallbackManager**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Manager Control |
| **Responsabilidad** | Gestionar fallbacks graceful ante fallos de servicios externos |
| **Dependencias** | JobSchedulerService, StudBookValidator, NotificationService, CertificateIssuer |
| **Patrón** | Manager + Circuit Breaker + Retry |
| **RFs Relacionados** | RF-024, RF-025, RF-037, RF-038, RF-043 |
| **RNFs Relacionados** | RNF-017, RNF-018, RNF-019 |

**Métodos públicos:**

```typescript
class FallbackManager {
  async handleStudBookFallback(nacimiento: Nacimiento): Promise<Result<ValidacionGenealogica, Error>>;
  async handleSENASAFallback(nacimiento: Nacimiento): Promise<Result<void, Error>>;
  async handleKIZUSHIFallback(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>;
  async scheduleRetryJob(jobType: string, data: JSONB, delay: number): Promise<Result<void, Error>>;
  async createManualValidationTicket(nacimiento: Nacimiento, reason: string): Promise<Result<UUID, Error>>;
  
  private async notifyFallbackActivation(fallbackType: string, data: JSONB): Promise<Result<void, Error>>;
  private async logFallbackInAuditTrail(fallbackType: string, data: JSONB): Promise<Result<void, Error>>;
}
```

---

## 8. Componentes Entity (Entidades de Dominio)

### 8.1. Catálogo de Entities

| ID | Entity | Tipo | Aggregate Root | RFs Relacionados | Regulatory/Ethics |
|----|--------|------|----------------|------------------|-------------------|
| **E-001** | Equino | Aggregate Root | ✅ Sí | RF-001 a RF-070 | ISO 11784/11785, UELN, SENASA |
| **E-002** | Nacimiento | Entity | ❌ No | RF-001 a RF-020, RF-049 a RF-053 | Ley 14.346 |
| **E-003** | CertificadoNacimiento | Entity | ❌ No | RF-031 a RF-038 | RFC 3126, RFC 3161 |
| **E-004** | ValidacionGenealogica | Entity | ❌ No | RF-021 a RF-025 | UELN Standard |
| **E-005** | VerificacionDNA | Entity | ❌ No | RF-026 a RF-030 | GDPR Art. 9 |
| **E-006** | Genealogia | Entity | ❌ No | RF-047, RF-048 | — |

### 8.2. Descripción Detallada de Entities

#### **E-001: Equino (Aggregate Root)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Aggregate Root |
| **Responsabilidad** | Controlar todas las operaciones de registro de nacimiento |
| **Invariantes** | INV-UC06-001 a INV-UC06-022 |
| **Relaciones** | 0..* Nacimiento, 0..* CertificadoNacimiento, 0..* ValidacionGenealogica, 0..* VerificacionDNA, 0..* Genealogia |
| **RFs Relacionados** | RF-001 a RF-070 |
| **RNFs Relacionados** | RNF-001 a RNF-065 |
| **Regulatory** | ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations, Ley 14.346 |

**Métodos públicos:**

```typescript
class Equino extends AggregateRoot<EquinoProps> {
  static load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>>;
  registrarNacimiento(datos: DatosNacimiento): Result<Nacimiento, Error>;
  emitirCertificado(nacimientoId: UUID): Result<CertificadoNacimiento, Error>;
  validarGenealogia(nacimientoId: UUID): Result<ValidacionGenealogica, Error>;
  verificarDNA(nacimientoId: UUID, resultado: ResultadoDNA): Result<VerificacionDNA, Error>;
  registrarGenealogia(nacimientoId: UUID): Result<Genealogia, Error>;
  getEvents(): DomainEvent[];
  clearEvents(): void;
}
```

---

#### **E-002: Nacimiento**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar el registro de un nacimiento con información genealógica completa |
| **Invariantes** | INV-NAC-001 a INV-NAC-006 |
| **Relaciones** | Pertenece a 1 Equino (hijo), 1 Equino (madre), 1 Equino (padre); tiene 1 UELNProvisional, 1 CodigoCaso, 1 FechaNacimiento, 1 LugarNacimiento, 1 Sexo, 1 Raza, 0..1 ColorCapa, 0..* Foto |
| **RFs Relacionados** | RF-001 a RF-020, RF-049 a RF-053 |
| **Regulatory** | Ley 14.346 |

**Métodos públicos:**

```typescript
class Nacimiento extends Entity<NacimientoProps> {
  static crear(equinoId: UUID, madreId: UUID, padreId: UUID, datos: DatosNacimiento): Result<Nacimiento, Error>;
  actualizarEstado(nuevoEstado: EstadoNacimiento): Result<void, Error>;
  asignarUELN(ueln: UELNProvisional): Result<void, Error>;
  asignarCodigoCaso(codigo: CodigoCaso): Result<void, Error>;
  esValido(): boolean;
  tienePadresVerificados(): boolean;
}
```

---

#### **E-003: CertificadoNacimiento**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar un certificado de nacimiento con validez legal |
| **Invariantes** | INV-CERT-001 a INV-CERT-005 |
| **Relaciones** | Pertenece a 1 Nacimiento, 1 Equino; tiene 1 FirmaHibrida |
| **RFs Relacionados** | RF-031 a RF-038 |
| **RNFs Relacionados** | RNF-006, RNF-062, RNF-063 |
| **Regulatory** | RFC 3126, RFC 3161 |

**Métodos públicos:**

```typescript
class CertificadoNacimiento extends Entity<CertificadoProps> {
  static crear(nacimientoId: UUID, equinoId: UUID, tipo: EstadoCertificado): Result<CertificadoNacimiento, Error>;
  sellar(firma: FirmaHibrida, ltvRef: string): Result<void, Error>;
  esTemporal(): boolean;
  esPermanente(): boolean;
  estaVigente(): boolean;
}
```

---

#### **E-004: ValidacionGenealogica**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una validación de genealogía con stud books oficiales |
| **Invariantes** | INV-VAL-001 a INV-VAL-004 |
| **Relaciones** | Pertenece a 1 Nacimiento, 0..1 StudBook; tiene 1 AuditEntry |
| **RFs Relacionados** | RF-021 a RF-025 |
| **RNFs Relacionados** | RNF-004, RNF-018 |
| **Regulatory** | UELN Standard, Stud Book Standards |

**Métodos públicos:**

```typescript
class ValidacionGenealogica extends Entity<ValidacionProps> {
  static crear(nacimientoId: UUID, studBookId: UUID?): Result<ValidacionGenealogica, Error>;
  validarConStudBook(studBook: StudBook): Result<void, Error>;
  marcarPendienteManual(): Result<void, Error>;
  completarValidacion(pureza: boolean, lineas: JSONB): Result<void, Error>;
  esValida(): boolean;
}
```

---

#### **E-005: VerificacionDNA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una verificación DNA opcional para confirmar parentesco biológico |
| **Invariantes** | INV-DNA-001 a INV-DNA-006 |
| **Relaciones** | Pertenece a 1 Nacimiento, 1 Laboratorio; tiene 0..1 ResultadoDNA, 1 AuditEntry |
| **RFs Relacionados** | RF-026 a RF-030 |
| **RNFs Relacionados** | RNF-004, RNF-036 |
| **Ética** | GDPR Art. 9 (datos sensibles) |

**Métodos públicos:**

```typescript
class VerificacionDNA extends Entity<VerificacionProps> {
  static crear(nacimientoId: UUID, laboratorioId: UUID, veterinarioDID: DID): Result<VerificacionDNA, Error>;
  registrarResultado(resultado: ResultadoDNA): Result<void, Error>;
  esVerificado(): boolean;
  esInconsistente(): boolean;
}
```

---

#### **E-006: Genealogia**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Entity |
| **Responsabilidad** | Representar una relación genealógica padre-madre-hijo |
| **Invariantes** | INV-GEN-001 a INV-GEN-003 |
| **Relaciones** | Pertenece a 1 Nacimiento, 3 Equinos (hijo, madre, padre) |
| **RFs Relacionados** | RF-047, RF-048 |
| **RNFs Relacionados** | RNF-008 |

**Métodos públicos:**

```typescript
class Genealogia extends Entity<GenealogiaProps> {
  static crear(nacimientoId: UUID, equinoId: UUID, madreId: UUID, padreId: UUID): Result<Genealogia, Error>;
  registrarEnUMA11(): Result<void, Error>;
  esCompleta(): boolean;
}
```

---

## 9. Actores Externos

### 9.1. Catálogo de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad | Regulatory/Ethics |
|----|-------|------|------------|------------|-------------------|
| **A-001** | Coordinador de Santuario | Primario (Humano) | Alta (diaria) | 🔴 Crítica | — |
| **A-002** | Veterinario DNA | Primario (Humano) | Media (semanal) | 🟠 Alta | GDPR Art. 9 |
| **A-003** | Propietario | Primario (Humano) | Baja (por nacimiento) | 🟡 Media | — |
| **A-004** | KIZUSHI | Secundario (Sistema) | Alta (por registro) | 🔴 Crítica | RFC 3126, RFC 3161 |
| **A-005** | SHUGO IAM | Secundario (Sistema) | Alta (por request) | 🔴 Crítica | — |
| **A-006** | HITO | Secundario (Sistema) | Media (por validación) | 🟠 Alta | — |
| **A-007** | NOTIFY | Secundario (Sistema) | Media (por registro) | 🟠 Alta | — |
| **A-008** | UMA-05 | Secundario (Sistema) | Alta (por registro) | 🔴 Crítica | — |
| **A-009** | UMA-11 | Secundario (Sistema) | Alta (por registro) | 🔴 Crítica | — |
| **A-010** | SENASA | Secundario Externo | Media (por registro) | 🔴 Crítica | SENASA Res. 211/2019 |
| **A-011** | Stud Books | Secundario Externo | Media (por registro) | 🔴 Crítica | UELN Standard |
| **A-012** | Laboratorio DNA | Secundario Externo | Baja (opcional) | 🟡 Media | DNA testing regulations |

### 9.2. Descripción Detallada de Actores

*(Ver `02_Use_Case_Diagram.md` Sección 5 para descripción completa de cada actor)*

---

## 10. Reglas de Conexión BCE

### 10.1. Validación de Reglas

| Regla | Descripción | Estado en UC06 | Ejemplo |
|-------|-------------|----------------|---------|
| **R1** | Actor → Boundary | ✅ Cumplida | Coordinador → WebFormRegistro |
| **R2** | Boundary → Control | ✅ Cumplida | WebFormRegistro → NacimientoRegistrationCoordinator |
| **R3** | Control → Entity | ✅ Cumplida | NacimientoRegistrationCoordinator → Nacimiento |
| **R4** | Control → Control | ✅ Cumplida | NacimientoRegistrationCoordinator → StudBookValidator |
| **R5** | Entity → Entity | ✅ Cumplida | Nacimiento → CertificadoNacimiento |
| **R6** | Actor → Control (prohibido) | ✅ No violada | — |
| **R7** | Actor → Entity (prohibido) | ✅ No violada | — |
| **R8** | Boundary → Boundary (prohibido) | ✅ No violada | — |
| **R9** | Boundary → Entity (prohibido) | ✅ No violada | — |
| **R10** | Entity → Control (prohibido) | ✅ No violada | — |
| **R11** | Entity → Boundary (prohibido) | ✅ No violada | — |

### 10.2. Matriz de Conexiones

| From \ To | Actor | Boundary | Control | Entity | VO |
|-----------|:-----:|:--------:|:-------:|:------:|:--:|
| **Actor** | — | ✅ | ❌ | ❌ | ❌ |
| **Boundary** | ✅ | ❌ | ✅ | ❌ | ❌ |
| **Control** | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Entity** | ❌ | ❌ | ❌ | ✅ | ✅ |
| **VO** | ❌ | ❌ | ✅ | ✅ | ✅ |

**Leyenda:** ✅ = Conexión permitida, ❌ = Conexión prohibida, — = No aplica

### 10.3. Diagrama de Validación de Reglas

```plantuml
@startuml BCE_Rules_Validation
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Validación de Reglas BCE — UC06 (疾風)

rectangle "✅ Reglas Cumplidas" as OK {
    rectangle "R1: Actor → Boundary\n(Coordinador → WebFormRegistro)" as R1
    rectangle "R2: Boundary → Control\n(WebFormRegistro → NacimientoRegistrationCoordinator)" as R2
    rectangle "R3: Control → Entity\n(NacimientoRegistrationCoordinator → Nacimiento)" as R3
    rectangle "R4: Control → Control\n(NacimientoRegistrationCoordinator → StudBookValidator)" as R4
    rectangle "R5: Entity → Entity\n(Nacimiento → CertificadoNacimiento)" as R5
}

rectangle "✅ Reglas No Violadas" as NO_VIOLATION {
    rectangle "R6: Actor → Control (prohibido)" as R6
    rectangle "R7: Actor → Entity (prohibido)" as R7
    rectangle "R8: Boundary → Boundary (prohibido)" as R8
    rectangle "R9: Boundary → Entity (prohibido)" as R9
    rectangle "R10: Entity → Control (prohibido)" as R10
    rectangle "R11: Entity → Boundary (prohibido)" as R11
}

note right of OK
  **5 reglas cumplidas:**
  Todas las conexiones
  permitidas están presentes
end note

note right of NO_VIOLATION
  **6 reglas no violadas:**
  Ninguna conexión prohibida
  existe en el diagrama
end note

@enduml
```

---

## 11. Matriz de Componentes vs. Requisitos

### 11.1. Cobertura de Requisitos Funcionales

| Componente | RFs Cubiertos | % Cobertura |
|------------|---------------|-------------|
| **WebForm (B-001)** | RF-001 a RF-008, RF-009 a RF-016, RF-031 a RF-038 | 51.4% |
| **API Endpoint (B-002)** | RF-001 a RF-070 | 100% |
| **StudBook Service Interface (B-003)** | RF-021 a RF-025 | 7.1% |
| **SENASA Interface (B-004)** | RF-039 | 1.4% |
| **DNA Lab Interface (B-005)** | RF-026 a RF-030 | 7.1% |
| **UMA-05 Interface (B-006)** | RF-045, RF-046 | 2.9% |
| **UMA-11 Interface (B-007)** | RF-047, RF-048 | 2.9% |
| **NacimientoRegistrationCoordinator (C-001)** | RF-001 a RF-070 | 100% |
| **AuthenticationValidator (C-002)** | RF-029 | 1.4% |
| **AuthorizationValidator (C-003)** | RF-030 | 1.4% |
| **ParentValidator (C-004)** | RF-009 a RF-014 | 8.6% |
| **CompatibilityValidator (C-005)** | RF-015 | 1.4% |
| **UELNGenerator (C-006)** | RF-017, RF-019 | 2.9% |
| **CodigoCasoGenerator (C-007)** | RF-018, RF-020 | 2.9% |
| **StudBookValidator (C-008)** | RF-021 a RF-025 | 7.1% |
| **DNAVerificationService (C-009)** | RF-026 a RF-030 | 7.1% |
| **DNAResultValidator (C-010)** | RF-028, RF-029, RF-030 | 4.3% |
| **CertificateIssuer (C-011)** | RF-031 a RF-038 | 11.4% |
| **GenealogyService (C-012)** | RF-047, RF-048 | 2.9% |
| **UMA05Integration (C-013)** | RF-045, RF-046 | 2.9% |
| **UMA11Integration (C-014)** | RF-047, RF-048 | 2.9% |
| **FallbackManager (C-015)** | RF-024, RF-025, RF-037, RF-038, RF-043 | 7.1% |
| **NotificationService (C-016)** | RF-039, RF-040, RF-043 | 4.3% |
| **AuditTrailManager (C-017)** | RF-049 a RF-053 | 7.1% |
| **PersistenceManager (C-018)** | RF-032 | 1.4% |
| **EventPublisher (C-019)** | RF-054 a RF-062 | 12.9% |
| **SealingManager (C-020)** | RF-035, RF-036, RF-042 | 4.3% |
| **StakeholderNotifier (C-021)** | RF-041, RF-042, RF-044 | 4.3% |
| **PhotoEncryptionService (C-022)** | RF-008 | 1.4% |
| **DNADataEncryption (C-023)** | RF-026 a RF-030 | 7.1% |
| **JobSchedulerService (C-024)** | RF-037, RF-038, RF-043 | 4.3% |
| **ConsentValidator (C-025)** | RF-026 | 1.4% |
| **ZKPGenerator (C-026)** | RF-026 a RF-030 | 7.1% |
| **Equino (E-001)** | RF-001 a RF-070 | 100% |
| **Nacimiento (E-002)** | RF-001 a RF-020, RF-049 a RF-053 | 34.3% |
| **CertificadoNacimiento (E-003)** | RF-031 a RF-038 | 11.4% |
| **ValidacionGenealogica (E-004)** | RF-021 a RF-025 | 7.1% |
| **VerificacionDNA (E-005)** | RF-026 a RF-030 | 7.1% |
| **Genealogia (E-006)** | RF-047, RF-048 | 2.9% |

### 11.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Escalabilidad** | RNF-021 a RNF-026 | 100% |
| **Seguridad** | RNF-027 a RNF-036 | 100% |
| **Usabilidad** | RNF-037 a RNF-046 | 100% |
| **Mantenibilidad** | RNF-047 a RNF-054 | 100% |
| **Compliance** | RNF-055 a RNF-065 | 100% |
| **TOTAL** | **65 RNFs** | **100%** |

### 11.3. Cobertura de Requisitos de Ética en IA

| Categoría RE | REs Cubiertos | % Cobertura |
|--------------|---------------|-------------|
| **Privacy (DNA)** | RE-004 | 5% |
| **Consent** | RE-016 | 5% |
| **Transparency** | RE-001 | 5% |
| **Accountability** | RE-003 | 5% |
| **Data Minimization** | RE-004 | 5% |
| **Purpose Limitation** | RE-004 | 5% |
| **TOTAL** | **6 REs aplicables** | **100%** |

---

## 12. Matriz de Componentes vs. Actividades

### 12.1. Mapeo Actividades → Componentes

| Actividad (03_Activity_Diagram) | Componente BCE | Tipo | Regulatory/Ethics |
|--------------------------------|----------------|------|-------------------|
| **Registrar información de nacimiento** | WebForm, API, NacimientoRegistrationCoordinator | Boundary + Control | — |
| **Validar autenticación** | AuthenticationValidator | Control | — |
| **Validar permisos** | AuthorizationValidator | Control | — |
| **Validar madre** | ParentValidator | Control | — |
| **Validar padre** | ParentValidator | Control | — |
| **Validar compatibilidad de razas** | CompatibilityValidator | Control | — |
| **Detectar duplicados** | UMA05Integration | Control | — |
| **Asignar UELN provisional** | UELNGenrator | Control | UELN Standard |
| **Asignar código de caso** | CodigoCasoGenerator | Control | — |
| **Crear registro de nacimiento** | PersistenceManager | Control | — |
| **Registrar genealogía** | GenealogyService, UMA11Integration | Control | — |
| **Validar con stud book** | StudBookValidator | Control | UELN Standard |
| **Verificar DNA** | DNAVerificationService | Control | GDPR Art. 9 |
| **Emitir certificado** | CertificateIssuer | Control | RFC 3126, RFC 3161 |
| **Sellar con PQC + LTV** | SealingManager | Control | RFC 3126, RFC 3161 |
| **Notificar a SENASA** | NotificationService | Control | SENASA Res. 211/2019 |
| **Notificar a stud books** | NotificationService | Control | UELN Standard |
| **Notificar a stakeholders** | StakeholderNotifier | Control | — |
| **Emitir eventos** | EventPublisher | Control | — |
| **Loggear en audit trail** | AuditTrailManager | Control | ISO 27001 A.12 |
| **Fallback a validación manual** | FallbackManager | Control | — |
| **Fallback a notificación diferida** | FallbackManager | Control | — |
| **Fallback a certificado temporal** | FallbackManager | Control | — |
| **Cifrar fotos** | PhotoEncryptionService | Control | GDPR Art. 25 |
| **Cifrar datos DNA** | DNADataEncryption | Control | GDPR Art. 9 |
| **Generar ZKP proof** | ZKPGenerator | Control | GDPR Art. 9 |
| **Validar consentimiento** | ConsentValidator | Control | GDPR Art. 9 |
| **Programar job de reintento** | JobSchedulerService | Control | — |

### 12.2. Distribución de Actividades por Tipo de Componente

| Tipo de Componente | Cantidad de Actividades | % del Total |
|--------------------|-------------------------|-------------|
| **Boundary** | 12 | 20.0% |
| **Control** | 45 | 75.0% |
| **Entity** | 3 | 5.0% |
| **TOTAL** | **60** | **100%** |

### 12.3. Distribución de Actividades por Categoría

| Categoría | Cantidad de Actividades | % del Total |
|-----------|-------------------------|-------------|
| **Validación** | 12 | 20.0% |
| **Registro** | 8 | 13.3% |
| **Genealogía** | 6 | 10.0% |
| **DNA** | 5 | 8.3% |
| **Certificación** | 4 | 6.7% |
| **Notificación** | 5 | 8.3% |
| **Persistencia** | 4 | 6.7% |
| **Eventos** | 3 | 5.0% |
| **Fallback** | 3 | 5.0% |
| **Seguridad/Privacidad** | 6 | 10.0% |
| **Otras** | 4 | 6.7% |
| **TOTAL** | **60** | **100%** |

---

## 13. Matriz de Componentes vs. Estados

### 13.1. Mapeo Estados → Componentes

| Estado (05_State_Machine_Diagram) | Componentes BCE Involucrados |
|-----------------------------------|------------------------------|
| **Idle** | WebForm, API |
| **ValidatingAuth** | AuthenticationValidator, SHUGO Interface |
| **ValidatingPerms** | AuthorizationValidator, SHUGO Interface |
| **ValidatingParents** | ParentValidator, HITO Interface |
| **ValidatingCompatibility** | CompatibilityValidator |
| **DetectingDuplicates** | UMA05Integration, UMA-05 Interface |
| **AssigningIdentifiers** | UELNGenrator, CodigoCasoGenerator |
| **CreatingNacimiento** | PersistenceManager, PostgreSQL |
| **RegisteringGenealogy** | GenealogyService, UMA11Integration, UMA-11 Interface |
| **ValidatingWithStudBook** | StudBookValidator, StudBook Interface |
| **HandlingFallbackManual** | FallbackManager |
| **PendingManual** | FallbackManager, JobSchedulerService |
| **ProcessingDNA** | DNAVerificationService, DNA Lab Interface |
| **HandlingDNAFailure** | DNAVerificationService, StakeholderNotifier |
| **EmittingCertificate** | CertificateIssuer |
| **HandlingFallbackCertificate** | FallbackManager, JobSchedulerService |
| **SealingCertificate** | SealingManager, KIZUSHI Interface |
| **NotifyingStakeholders** | StakeholderNotifier, NOTIFY Interface |
| **NotifyingSENASA** | NotificationService, SENASA Interface |
| **HandlingFallbackNotification** | FallbackManager, JobSchedulerService |
| **NotifyingStudBooks** | NotificationService, StudBook Interface |
| **EmittingEvents** | EventPublisher, Kafka |
| **AdjustingThresholds** | ThresholdManager, MLMetricsMonitor |
| **DeactivatingML** | MLTrainingService, EthicsAuditor, NOTIFY Interface |
| **Completed** | API, NOTIFY Interface, KIZUSHI Interface |
| **Failed** | API, KIZUSHI Interface |
| **EventPending** | EventPublisher, KIZUSHI Interface |

### 13.2. Cobertura de Estados

| Métrica | Valor |
|---------|-------|
| **Total de estados** | 23 (proceso) + 8 (nacimiento) + 6 (validación) + 7 (DNA) + 6 (certificado) = 50 |
| **Estados cubiertos por componentes** | 50 |
| **% Cobertura** | 100% |
| **Estados regulatorios** | 5 (AssigningIdentifiers, ValidatingWithStudBook, NotifyingSENASA, NotifyingStudBooks, SealingCertificate) |
| **Estados éticos** | 2 (ProcessingDNA, HandlingDNAFailure) |
| **Estados de fallback** | 3 (HandlingFallbackManual, HandlingFallbackCertificate, HandlingFallbackNotification) |
| **Estados de integración** | 4 (DetectingDuplicates, RegisteringGenealogy, ValidatingWithStudBook, ProcessingDNA) |
| **Estados con múltiples componentes** | 20 |
| **Estados con un solo componente** | 3 |

---

## 14. Flujos de Interacción Principales

### 14.1. Flujo 1: Registro Completo de Nacimiento

```
Coordinador → WebForm: MSG-001: solicitarRegistroNacimiento(datos)\n{< 100ms}
activate WebForm
WebForm → API: MSG-002: POST /v1/nacimientos/registrar\n{body: RegistrarNacimientoCommand}\n{< 500ms}
activate API
API → NacRegCoord: MSG-003: registrarNacimiento(command, actor)\n{< 3500ms total}
activate NacRegCoord

== Autenticación y Autorización ==
NacRegCoord → AuthVal: MSG-004: validateToken(token)\n{SLA: <50ms}
activate AuthVal
AuthVal → SHUGO: MSG-005: introspectToken(token)\n{OIDC}
activate SHUGO
SHUGO --> AuthVal: MSG-006: return Claims\n{sub, roles, tenant_id}
deactivate SHUGO
AuthVal --> NacRegCoord: MSG-007: return Result<Claims>\n{[token válido]}
deactivate AuthVal

NacRegCoord → AuthzVal: MSG-008: checkPermission(claims, "uma:nacimiento:register")\n{SLA: <50ms}
activate AuthzVal
AuthzVal → SHUGO: MSG-009: evaluatePolicies(claims)\n{OPA/Rego}
activate SHUGO
SHUGO --> AuthzVal: MSG-010: return Decision\n{allow}
deactivate SHUGO
AuthzVal --> NacRegCoord: MSG-011: return Result<boolean>\n{[allow]}
deactivate AuthzVal

== Validación de Padres ==
NacRegCoord → ParentVal: MSG-012: validateParents(madreId, padreId)\n{SLA: <100ms}
activate ParentVal
ParentVal → HITO: MSG-013: validateEquino(madreId)\n{REST}
activate HITO
HITO --> ParentVal: MSG-014: return Equino\n{madre}
deactivate HITO
ParentVal → HITO: MSG-015: validateEquino(padreId)\n{REST}
activate HITO
HITO --> ParentVal: MSG-016: return Equino\n{padre}
deactivate HITO
ParentVal --> NacRegCoord: MSG-017: return Result<void>\n{[padres válidos]}
deactivate ParentVal

== Validación de Compatibilidad ==
NacRegCoord → CompatVal: MSG-018: validateCompatibility(madre, padre)\n{SLA: <50ms}
activate CompatVal
CompatVal --> NacRegCoord: MSG-019: return Result<void>\n{[compatibles]}
deactivate CompatVal

== Detección de Duplicados ==
NacRegCoord → UMA05Int: MSG-020: detectDuplicates(datos)\n{SLA: <1000ms}
activate UMA05Int
UMA05Int → UMA05: MSG-021: detectarDuplicados(datos)\n{Event-driven}
activate UMA05
UMA05 --> UMA05Int: MSG-022: return Result<void>\n{[sin duplicados]}
deactivate UMA05
UMA05Int --> NacRegCoord: MSG-023: return Result<void>\n{[sin duplicados]}
deactivate UMA05Int

== Generación de Identificadores ==
NacRegCoord → UELNGen: MSG-024: generateUELN()\n{SLA: <50ms}
activate UELNGen
UELNGen --> NacRegCoord: MSG-025: return UELNProvisional\n{ARG-2026-000123}
deactivate UELNGen

NacRegCoord → CodigoGen: MSG-026: generateCodigoCaso()\n{SLA: <50ms}
activate CodigoGen
CodigoGen --> NacRegCoord: MSG-027: return CodigoCaso\n{NAC-2026-000456}
deactivate CodigoGen

== Creación de Registro ==
NacRegCoord → PersistMgr: MSG-028: persistData(nacimiento)\n{SLA: <80ms}
activate PersistMgr

critical Transacción ACID
    PersistMgr → Nacimiento: MSG-029: save()\n{Entity}
    activate Nacimiento
    Nacimiento --> PersistMgr: MSG-030: return Nacimiento\n{guardado}
    deactivate Nacimiento
end

PersistMgr --> NacRegCoord: MSG-031: return Result<void>\n{[commit exitoso]}
deactivate PersistMgr

== Registro de Genealogía ==
NacRegCoord → UMA11Int: MSG-032: registerGenealogy(nacimiento)\n{SLA: <500ms}
activate UMA11Int
UMA11Int → UMA11: MSG-033: registrarGenealogia(datos)\n{Event-driven}
activate UMA11
UMA11 --> UMA11Int: MSG-034: return Result<void>\n{[genealogía registrada]}
deactivate UMA11
UMA11Int --> NacRegCoord: MSG-035: return Result<void>\n{[genealogía registrada]}
deactivate UMA11Int

== Validación con Stud Book ==
NacRegCoord → StudBookVal: MSG-036: validateWithStudBook(nacimiento)\n{SLA: <2000ms}
activate StudBookVal
StudBookVal → StudBook: MSG-037: validarGenealogia(datos)\n{REST, timeout 2s}
activate StudBook
StudBook --> StudBookVal: MSG-038: return ValidationResult\n{pureza: true, lineas: [...]}
deactivate StudBook
StudBookVal --> NacRegCoord: MSG-039: return Result<ValidacionGenealogica>\n{[validación exitosa]}
deactivate StudBookVal

== Emisión de Certificado ==
NacRegCoord → CertIssuer: MSG-040: issueCertificate(nacimiento)\n{SLA: <1000ms}
activate CertIssuer
CertIssuer --> NacRegCoord: MSG-041: return Result<CertificadoNacimiento>\n{[certificado emitido]}
deactivate CertIssuer

== Sellado con PQC + LTV ==
NacRegCoord → SealMgr: MSG-042: sealEvents(events)\n{SLA: <500ms}
activate SealMgr

par Sellado Criptográfico en Paralelo
    SealMgr → SealMgr: MSG-043: calculateSHA512(event)\n{< 10ms}
else
    SealMgr → SealMgr: MSG-044: signWithEd25519(hash)\n{< 5ms}
else
    SealMgr → SealMgr: MSG-045: signWithMLDSA65(hash)\n{< 100ms}
else
    SealMgr → KIZUSHI: MSG-046: getTimestamp(hash)\n{RFC 3161, < 50ms}
    activate KIZUSHI
    KIZUSHI --> SealMgr: MSG-047: return Timestamp
    deactivate KIZUSHI
end

SealMgr --> NacRegCoord: MSG-048: return Result<LTVArchive>\n{[eventos sellados]}
deactivate SealMgr

== Notificación a Stakeholders ==
NacRegCoord → StakeNotif: MSG-049: notifyStakeholders(nacimiento)\n{SLA: <500ms}
activate StakeNotif

par Notificaciones en Paralelo
    StakeNotif → NOTIFY: MSG-050: notifyPropietario()\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeNotif: MSG-051: return ack
    deactivate NOTIFY
else
    StakeNotif → NOTIFY: MSG-052: notifyCoordinador()\n{Event-driven, async}
    activate NOTIFY
    NOTIFY --> StakeNotif: MSG-053: return ack
    deactivate NOTIFY
else
    StakeNotif → SENASA: MSG-054: notifySENASA()\n{REST, timeout 2s}
    activate SENASA
    SENASA --> StakeNotif: MSG-055: return confirmation\n{[notificación recibida]}
    deactivate SENASA
else
    StakeNotif → StudBooks: MSG-056: notifyStudBooks()\n{REST, timeout 2s}
    activate StudBooks
    StudBooks --> StakeNotif: MSG-057: return confirmation\n{[notificación recibida]}
    deactivate StudBooks
end

StakeNotif --> NacRegCoord: MSG-058: return Result<void>\n{[stakeholders notificados]}
deactivate StakeNotif

== Respuesta al Cliente ==
NacRegCoord → API: MSG-059: return NacimientoResponse\n{id, ueln, codigo, certificado}\n{HTTP 201 Created}
deactivate NacRegCoord
API → WebForm: MSG-060: return 201 + certificate details\n+ X-Hayate-Signature\n+ X-Hayate-PQC-Signature\n+ X-Request-Id
deactivate API
WebForm → Coordinador: MSG-061: showConfirmation("Nacimiento registrado exitosamente")\n{Certificado disponible para descarga}
deactivate WebForm

== Métricas y Audit Trail (Async) ==
NacRegCoord → NacRegCoord: MSG-062: incrementMetric("nacimientos_registrados_total")\n{Self message}

NacRegCoord → KIZUSHI: MSG-063: logAuditTrail(\ntype: "NacimientoRegistrado",\nactor: actorDID,\nresource: nacimiento_id)\n{Async}
activate KIZUSHI
KIZUSHI --> NacRegCoord: MSG-064: return confirmation
deactivate KIZUSHI
```

**Duración total estimada:** ~2000ms (p50), ~3500ms (p95)

---

### 14.2. Flujo 2: Verificación DNA Opcional

```
Veterinario → WebForm: MSG-DNA-001: solicitarVerificacionDNA(nacimientoId)\n{< 100ms}
activate WebForm
WebForm → API: MSG-DNA-002: POST /v1/nacimientos/{id}/dna\n{body: DNAVerificationRequest}\n{< 500ms}
activate API
API → NacRegCoord: MSG-DNA-003: verificarDNA(nacimientoId, resultado, actor)\n{< Variable}
activate NacRegCoord

== Validación de Consentimiento ==
NacRegCoord → ConsentVal: MSG-DNA-004: validateConsent(consentimiento)\n{SLA: <50ms}
activate ConsentVal
ConsentVal --> NacRegCoord: MSG-DNA-005: return Result<void>\n{[consentimiento válido]}
deactivate ConsentVal

== Cifrado de Datos DNA ==
NacRegCoord → DNAEnc: MSG-DNA-006: encryptDNAData(datos)\n{SLA: <100ms}
activate DNAEnc
DNAEnc --> NacRegCoord: MSG-DNA-007: return Result<JSONB>\n{[datos cifrados]}
deactivate DNAEnc

== Generación de ZKP Proof ==
NacRegCoord → ZKPGen: MSG-DNA-008: generateZKPProof(datos)\n{SLA: <500ms}
activate ZKPGen
ZKPGen --> NacRegCoord: MSG-DNA-009: return Result<JSONB>\n{[ZKP proof]}
deactivate ZKPGen

== Envío a Laboratorio ==
NacRegCoord → DNAVerif: MSG-DNA-010: sendToLab(nacimiento, muestras)\n{SLA: <5000ms}
activate DNAVerif
DNAVerif → DNALab: MSG-DNA-011: processSamples(muestras)\n{REST, timeout 5s}
activate DNALab
DNALab --> DNAVerif: MSG-DNA-012: return JobId\n{job en proceso}
deactivate DNALab
DNAVerif --> NacRegCoord: MSG-DNA-013: return Result<VerificacionDNA>\n{[verificación en proceso]}
deactivate DNAVerif

== Espera de Resultado (días/semanas) ==
note right of DNAVerif
  **Procesamiento Asincrónico:**
  Laboratorio DNA procesa muestras
  en días/semanas
  Resultado se recibe vía callback
end note

== Recepción de Resultado ==
DNALab → DNAVerif: MSG-DNA-014: callback(resultado)\n{REST}
activate DNAVerif
DNAVerif → DNAResultVal: MSG-DNA-015: validateResult(resultado)\n{SLA: <100ms}
activate DNAResultVal
DNAResultVal --> DNAVerif: MSG-DNA-016: return Result<void>\n{[resultado válido]}
deactivate DNAResultVal
DNAVerif --> NacRegCoord: MSG-DNA-017: return Result<VerificacionDNA>\n{[resultado recibido]}
deactivate DNAVerif

== Actualización de Registro ==
NacRegCoord → PersistMgr: MSG-DNA-018: updateDNAVerification(verificacion)\n{SLA: <80ms}
activate PersistMgr
PersistMgr --> NacRegCoord: MSG-DNA-019: return Result<void>\n{[actualizado]}
deactivate PersistMgr

== Emisión de Eventos ==
NacRegCoord → EventPub: MSG-DNA-020: publishEvents(DNAVerificado)\n{SLA: <20ms}
activate EventPub
EventPub → Kafka: MSG-DNA-021: publish(DNAVerificado)\n{Async}
activate Kafka
Kafka --> EventPub: MSG-DNA-022: return ack
deactivate Kafka
EventPub --> NacRegCoord: MSG-DNA-023: return Result<void>\n{[evento publicado]}
deactivate EventPub

== Sellado de Eventos ==
NacRegCoord → SealMgr: MSG-DNA-024: sealEvents(events)\n{SLA: <500ms}
activate SealMgr
SealMgr → KIZUSHI: MSG-DNA-025: sealWithPQC(event)\n{gRPC}
activate KIZUSHI
KIZUSHI --> SealMgr: MSG-DNA-026: return ltv_archive_ref
deactivate KIZUSHI
SealMgr --> NacRegCoord: MSG-DNA-027: return Result<LTVArchive>\n{[eventos sellados]}
deactivate SealMgr

== Notificación a Stakeholders ==
NacRegCoord → StakeNotif: MSG-DNA-028: notifyStakeholders(verificacion)\n{SLA: <500ms}
activate StakeNotif
StakeNotif → NOTIFY: MSG-DNA-029: notifyVeterinario()\n{Event-driven, async}
activate NOTIFY
NOTIFY --> StakeNotif: MSG-DNA-030: return ack
deactivate NOTIFY
StakeNotif --> NacRegCoord: MSG-DNA-031: return Result<void>\n{[stakeholders notificados]}
deactivate StakeNotif

== Respuesta al Cliente ==
NacRegCoord → API: MSG-DNA-032: return VerificacionResponse\n{id, estado, resultado}\n{HTTP 200 OK}
deactivate NacRegCoord
API → WebForm: MSG-DNA-033: return 200 + verification details
deactivate API
WebForm → Veterinario: MSG-DNA-034: showConfirmation("DNA verificado exitosamente")
deactivate WebForm

== Audit Trail ==
NacRegCoord → KIZUSHI: MSG-DNA-035: logAuditTrail(\ntype: "DNAVerificado",\nactor: actorDID,\nresource: verificacion_id)\n{Async}
activate KIZUSHI
KIZUSHI --> NacRegCoord: MSG-DNA-036: return confirmation
deactivate KIZUSHI
```

**Duración total estimada:** ~2000ms (p50, sin espera de laboratorio), Variable (con espera de laboratorio)

---

### 14.3. Flujo 3: Fallback a Validación Manual cuando Stud Book no está Disponible

```
NacRegCoord → StudBookVal: MSG-FB-001: validateWithStudBook(nacimiento)\n{SLA: <2000ms}
activate StudBookVal

StudBookVal → StudBook: MSG-FB-002: validarGenealogia(datos)\n{REST, timeout 2s}
activate StudBook

alt [Stud Book disponible]
    StudBook --> StudBookVal: MSG-FB-003: return ValidationResult\n{pureza: true, lineas: [...]}
    deactivate StudBook
    StudBookVal --> NacRegCoord: MSG-FB-004: return Result<ValidacionGenealogica>\n{[validación exitosa]}
    deactivate StudBookVal
else [Stud Book no disponible]
    StudBook --> StudBookVal: MSG-FB-005: return Error\n{timeout OR connection refused}
    deactivate StudBook
    
    StudBookVal → StudBookVal: MSG-FB-006: activateCircuitBreaker()\n{Self message}
    
    note right of StudBookVal
      **RNF-UMA-06-018:**
      Circuit breaker se abre
      tras 5 fallos consecutivos
    end note
    
    StudBookVal → FallbackMgr: MSG-FB-007: handleStudBookFallback(nacimiento)\n{SLA: <100ms}
    activate FallbackMgr
    
    FallbackMgr → FallbackMgr: MSG-FB-008: createManualValidationTicket()\n{Self message}
    
    FallbackMgr → PersistMgr: MSG-FB-009: persistTicket(ticket)\n{SLA: <80ms}
    activate PersistMgr
    PersistMgr --> FallbackMgr: MSG-FB-010: return Result<void>\n{[ticket persistido]}
    deactivate PersistMgr
    
    FallbackMgr → StakeNotif: MSG-FB-011: notifyCoordinador(ticket)\n{SLA: <500ms}
    activate StakeNotif
    StakeNotif → NOTIFY: MSG-FB-012: notifyCoordinador()\n{Event-driven, async}
    activate NOTIFY
   
    NOTIFY --> StakeNotif: MSG-FB-013: return ack
    deactivate NOTIFY
    StakeNotif --> FallbackMgr: MSG-FB-014: return Result<void>\n{[coordinador notificado]}
    deactivate StakeNotif
    
    FallbackMgr --> StudBookVal: MSG-FB-015: return Result<ValidacionGenealogica>\n{[ticket creado]}
    deactivate FallbackMgr
    
    StudBookVal --> NacRegCoord: MSG-FB-016: return Result<ValidacionGenealogica>\n{[validación pendiente manual]}
    deactivate StudBookVal
    
    note right of FallbackMgr
      **RF-UMA-06-024:**
      **UC06.17 (Fallback)**
      Validación manual activada,
      ticket creado, coordinador
      notificado
    end note
end
```

**Duración total estimada:** ~2100ms (p50, con fallback), ~300ms (p95, con fallback)

---

### 14.4. Flujo 4: Certificado Temporal cuando KIZUSHI no está Disponible

```
NacRegCoord → CertIssuer: MSG-CT-001: issueCertificate(nacimiento)\n{SLA: <1000ms}
activate CertIssuer

CertIssuer → SealMgr: MSG-CT-002: sealCertificate(certificado)\n{SLA: <500ms}
activate SealMgr

SealMgr → KIZUSHI: MSG-CT-003: sealWithPQC(event)\n{gRPC, timeout 1s}
activate KIZUSHI

alt [KIZUSHI disponible]
    KIZUSHI --> SealMgr: MSG-CT-004: return ltv_archive_ref
    deactivate KIZUSHI
    SealMgr --> CertIssuer: MSG-CT-005: return Result<CertificadoNacimiento>\n{[certificado permanente]}
    deactivate SealMgr
    CertIssuer --> NacRegCoord: MSG-CT-006: return Result<CertificadoNacimiento>\n{[certificado permanente]}
    deactivate CertIssuer
else [KIZUSHI no disponible]
    KIZUSHI --> SealMgr: MSG-CT-007: return Error\n{timeout OR connection refused}
    deactivate KIZUSHI
    
    SealMgr → SealMgr: MSG-CT-008: activateCircuitBreaker()\n{Self message}
    
    note right of SealMgr
      **RNF-UMA-06-017:**
      Circuit breaker se abre
      tras 5 fallos consecutivos
    end note
    
    SealMgr → FallbackMgr: MSG-CT-009: handleKIZUSHIFallback(nacimiento)\n{SLA: <100ms}
    activate FallbackMgr
    
    FallbackMgr → CertIssuer: MSG-CT-010: issueTemporaryCertificate(nacimiento)\n{SLA: <500ms}
    activate CertIssuer
    CertIssuer --> FallbackMgr: MSG-CT-011: return Result<CertificadoNacimiento>\n{[certificado temporal]}
    deactivate CertIssuer
    
    FallbackMgr → JobSvc: MSG-CT-012: scheduleRetryJob(certificadoId)\n{SLA: <100ms}
    activate JobSvc
    JobSvc --> FallbackMgr: MSG-CT-013: return Result<void>\n{[job programado]}
    deactivate JobSvc
    
    FallbackMgr --> SealMgr: MSG-CT-014: return Result<CertificadoNacimiento>\n{[certificado temporal]}
    deactivate FallbackMgr
    
    SealMgr --> CertIssuer: MSG-CT-015: return Result<CertificadoNacimiento>\n{[certificado temporal]}
    deactivate SealMgr
    CertIssuer --> NacRegCoord: MSG-CT-016: return Result<CertificadoNacimiento>\n{[certificado temporal]}
    deactivate CertIssuer
    
    note right of FallbackMgr
      **RF-UMA-06-037:**
      **UC06.18 (Certificado Temporal)**
      Certificado temporal emitido,
      job de reintento programado,
      buffer + retry activado
    end note
end
```

**Duración total estimada:** ~1000ms (p50, KIZUSHI OK), ~600ms (p95, con fallback)

---

### 14.5. Flujo 5: Notificación Diferida cuando SENASA no está Disponible

```
NacRegCoord → NotifSvc: MSG-NS-001: notifySENASA(nacimiento)\n{SLA: <2000ms}
activate NotifSvc

NotifSvc → SENASA: MSG-NS-002: notificarNacimiento(datos)\n{REST, timeout 2s}
activate SENASA

alt [SENASA disponible]
    SENASA --> NotifSvc: MSG-NS-003: return confirmation\n{[notificación recibida]}
    deactivate SENASA
    NotifSvc --> NacRegCoord: MSG-NS-004: return Result<void>\n{[SENASA notificado]}
    deactivate NotifSvc
else [SENASA no disponible]
    SENASA --> NotifSvc: MSG-NS-005: return Error\n{timeout OR connection refused}
    deactivate SENASA
    
    NotifSvc → NotifSvc: MSG-NS-006: activateCircuitBreaker()\n{Self message}
    
    note right of NotifSvc
      **RNF-UMA-06-019:**
      Circuit breaker se abre
      tras 5 fallos consecutivos
    end note
    
    NotifSvc → FallbackMgr: MSG-NS-007: handleSENASAFallback(nacimiento)\n{SLA: <100ms}
    activate FallbackMgr
    
    FallbackMgr → JobSvc: MSG-NS-008: scheduleRetryJob(nacimientoId, "SENASA")\n{SLA: <100ms}
    activate JobSvc
    JobSvc --> FallbackMgr: MSG-NS-009: return Result<void>\n{[job programado]}
    deactivate JobSvc
    
    FallbackMgr --> NotifSvc: MSG-NS-010: return Result<void>\n{[notificación diferida]}
    deactivate FallbackMgr
    
    NotifSvc --> NacRegCoord: MSG-NS-011: return Result<void>\n{[notificación diferida]}
    deactivate NotifSvc
    
    note right of FallbackMgr
      **RF-UMA-06-043:**
      **UC06.19 (Notificación Diferida)**
      Job de reintento programado
      con exponential backoff:
      1min, 5min, 15min, 1h, 6h
    end note
end
```

**Duración total estimada:** ~2000ms (p50, SENASA OK), ~200ms (p95, con fallback)

---

### 14.6. Flujo 6: Integración Bidireccional con UMA-05

```
NacRegCoord → UMA05Int: MSG-UM5-001: detectDuplicates(nacimiento)\n{SLA: <1000ms}
activate UMA05Int

UMA05Int → UMA05: MSG-UM5-002: detectarDuplicados(nacimiento)\n{Event-driven}
activate UMA05

alt [Sin duplicados]
    UMA05 --> UMA05Int: MSG-UM5-003: return Result<void>\n{[sin duplicados]}
    deactivate UMA05
    UMA05Int --> NacRegCoord: MSG-UM5-004: return Result<void>\n{[sin duplicados]}
    deactivate UMA05Int
else [Duplicado detectado]
    UMA05 --> UMA05Int: MSG-UM5-005: return Result<Duplicado>\n{[duplicado detectado, score: 0.97]}
    deactivate UMA05
    UMA05Int --> NacRegCoord: MSG-UM5-006: return Result.fail()\n{[duplicado detectado]}
    deactivate UMA05Int
    
    NacRegCoord → API: MSG-UM5-007: return HTTP 409\n{DUPLICADO_DETECTADO}
    API → WebForm: MSG-UM5-008: return 409 + error details
    WebForm → Coordinador: MSG-UM5-009: showError("Duplicado detectado")
    
    note right of UMA05Int
      **RF-UMA-06-045, RF-06-046:**
      Integración bidireccional
      con UMA-05 para detección
      de duplicados en nacimientos
    end note
end
```

**Duración total estimada:** ~500ms (p50), ~1000ms (p95)

---

### 14.7. Flujo 7: Integración Bidireccional con UMA-11

```
NacRegCoord → UMA11Int: MSG-UM11-001: registerGenealogy(nacimiento)\n{SLA: <500ms}
activate UMA11Int

UMA11Int → UMA11: MSG-UM11-002: registrarGenealogia(datos)\n{Event-driven}
activate UMA11

alt [UMA-11 disponible]
    UMA11 --> UMA11Int: MSG-UM11-003: return Result<void>\n{[genealogía registrada]}
    deactivate UMA11
    UMA11Int --> NacRegCoord: MSG-UM11-004: return Result<void>\n{[genealogía registrada]}
    deactivate UMA11Int
else [UMA-11 no disponible]
    UMA11 --> UMA11Int: MSG-UM11-005: return Error\n{timeout OR connection refused}
    deactivate UMA11
    
    UMA11Int → UMA11Int: MSG-UM11-006: bufferGenealogy()\n{Self message}
    
    UMA11Int → JobSvc: MSG-UM11-007: scheduleRetryJob(genealogiaId)\n{SLA: <100ms}
    activate JobSvc
    JobSvc --> UMA11Int: MSG-UM11-008: return Result<void>\n{[job programado]}
    deactivate JobSvc
    
    UMA11Int --> NacRegCoord: MSG-UM11-009: return Result<void>\n{[genealogía bufferizada]}
    deactivate UMA11Int
    
    note right of UMA11Int
      **RF-UMA-06-047, RF-06-048:**
      Integración bidireccional
      con UMA-11 para gestión
      de genealogía
      Fallback: buffer + retry
    end note
end
```

**Duración total estimada:** ~250ms (p50), ~500ms (p95)

---

### 14.8. Flujo 8: Protección Especial de Datos DNA (GDPR Art. 9)

```
NacRegCoord → DNAVerif: MSG-PD-001: processDNAVerification(nacimiento, resultado)\n{SLA: <1000ms}
activate DNAVerif

== Validación de Consentimiento ==
DNAVerif → ConsentVal: MSG-PD-002: validateConsent(consentimiento)\n{SLA: <50ms}
activate ConsentVal
ConsentVal --> DNAVerif: MSG-PD-003: return Result<void>\n{[consentimiento válido]}
deactivate ConsentVal

== Cifrado de Datos DNA ==
DNAVerif → DNAEnc: MSG-PD-004: encryptDNAData(datos)\n{SLA: <100ms}
activate DNAEnc
DNAEnc --> DNAVerif: MSG-PD-005: return Result<JSONB>\n{[datos cifrados con AES-256-GCM]}
deactivate DNAEnc

== Generación de ZKP Proof ==
DNAVerif → ZKPGen: MSG-PD-006: generateZKPProof(datos)\n{SLA: <500ms}
activate ZKPGen
ZKPGen --> DNAVerif: MSG-PD-007: return Result<JSONB>\n{[ZKP proof generado]}
deactivate ZKPGen

== Persistencia de Datos Cifrados ==
DNAVerif → PersistMgr: MSG-PD-008: persistDNAVerification(verificacion)\n{SLA: <80ms}
activate PersistMgr

critical Transacción ACID
    PersistMgr → VerifDNA: MSG-PD-009: save()\n{Entity}
    activate VerifDNA
    VerifDNA --> PersistMgr: MSG-PD-010: return VerificacionDNA\n{guardado}
    deactivate VerifDNA
end

PersistMgr --> DNAVerif: MSG-PD-011: return Result<void>\n{[commit exitoso]}
deactivate PersistMgr

== Audit Trail Específico para DNA ==
DNAVerif → AuditMgr: MSG-PD-012: logDNAVerification(verificacion)\n{SLA: <200ms}
activate AuditMgr
AuditMgr → KIZUSHI: MSG-PD-013: logAudit(entry)\n{gRPC, timeout 1s}
activate KIZUSHI
KIZUSHI --> AuditMgr: MSG-PD-014: return confirmation
deactivate KIZUSHI
AuditMgr --> DNAVerif: MSG-PD-015: return Result<void>\n{[audit logged]}
deactivate AuditMgr

DNAVerif --> NacRegCoord: MSG-PD-016: return Result<VerificacionDNA>\n{[verificación completada]}
deactivate DNAVerif

note right of DNAEnc
  **GDPR Art. 9 Compliance:**
  - Cifrado AES-256-GCM
  - ZKP proof para privacidad
  - Audit trail específico
  - Acceso restringido
end note

note right of ZKPGen
  **Zero-Knowledge Proof:**
  - Prueba de validez sin revelar datos
  - Generado con circom/snarkjs
  - Verificable públicamente
end note
```

**Duración total estimada:** ~700ms (p50), ~1000ms (p95)

---

## 15. Consideraciones de Seguridad y Privacidad

### 15.1. Seguridad por Componente

| Componente | Controles de Seguridad | Amenazas Mitigadas (STRIDE) |
|------------|----------------------|----------------------------|
| **WebForm (B-001)** | Input validation, CSRF tokens, HTTPS | XSS, CSRF |
| **API Endpoint (B-002)** | Rate limiting, WAF, JWT validation, PQC signatures | DoS, spoofing, tampering |
| **StudBook Service Interface (B-003)** | mTLS, API Key, certificate pinning | Spoofing, tampering |
| **SENASA Interface (B-004)** | mTLS, API Key, certificate pinning | Spoofing, tampering |
| **DNA Lab Interface (B-005)** | mTLS, API Key, encryption in transit | Spoofing, information disclosure |
| **AuthenticationValidator (C-002)** | Token validation, MFA check | Spoofing |
| **AuthorizationValidator (C-003)** | RBAC + ABAC + ReBAC, SoD check | Elevation of privilege |
| **ParentValidator (C-004)** | Database constraints, parameterized queries | SQL injection, tampering |
| **DNAVerificationService (C-009)** | Encryption at rest, access control, audit trail | Information disclosure, tampering |
| **CertificateIssuer (C-011)** | PQC signatures, LTV archives, WORM storage | Repudiation, tampering |
| **AuditTrailManager (C-017)** | Append-only enforcement, PQC signatures | Tampering, repudiation |
| **PersistenceManager (C-018)** | ACID transactions, encryption at rest | Tampering |
| **EventPublisher (C-019)** | Idempotency keys, at-least-once delivery | Repudiation |
| **SealingManager (C-020)** | PQC signatures, LTV archives, WORM storage | Repudiation, tampering |
| **PhotoEncryptionService (C-022)** | AES-256-GCM encryption | Information disclosure |
| **DNADataEncryption (C-023)** | AES-256-GCM encryption, ZKP | Information disclosure |
| **ConsentValidator (C-025)** | Consent tracking, versioning | Privacy violation |
| **ZKPGenerator (C-026)** | Zero-Knowledge Proofs | Information disclosure |
| **Nacimiento (E-002)** | Domain invariants, versioning | Tampering |
| **VerificacionDNA (E-005)** | Encryption at rest, access control | Information disclosure |

### 15.2. Privacidad por Componente

| Componente | Datos Personales | Nivel de Sensibilidad | Controles de Privacidad |
|------------|------------------|----------------------|------------------------|
| **WebForm (B-001)** | Datos del nacimiento, padres | 🟠 Restringido | Input validation, encryption in transit |
| **API Endpoint (B-002)** | Todos los datos del request | 🟠 Restringido | PII masking in logs, encryption |
| **DNA Lab Interface (B-005)** | Muestras DNA, resultados | 🔴 Crítico | Encryption at rest, ZKP, GDPR Art. 9 |
| **DNAVerificationService (C-009)** | Datos DNA, resultados | 🔴 Crítico | Encryption at rest, ZKP, access control |
| **CertificateIssuer (C-011)** | Certificado con datos genealógicos | 🟠 Restringido | Publication Firewall, PQC signatures |
| **AuditTrailManager (C-017)** | Audit trail completo | 🔴 Crítico | PQC signatures, WORM storage |
| **PersistenceManager (C-018)** | Todos los datos | 🟠 Restringido | Encryption at rest, access control |
| **PhotoEncryptionService (C-022)** | Fotos del potro | 🟡 Confidencial | Encryption at rest |
| **DNADataEncryption (C-023)** | Datos DNA | 🔴 Crítico | AES-256-GCM, ZKP |
| **ConsentValidator (C-025)** | Consentimientos | 🔴 Crítico | Versioning, granular control |
| **ZKPGenerator (C-026)** | Pruebas ZKP | 🔴 Crítico | Zero-Knowledge Proofs |
| **Nacimiento (E-002)** | Datos de nacimiento | 🟠 Restringido | Encryption at rest, access control |
| **VerificacionDNA (E-005)** | Datos DNA | 🔴 Crítico | Encryption at rest, ZKP, access control |
| **CertificadoNacimiento (E-003)** | Certificado | 🟢 Público | Publication Firewall |

### 15.3. Controles de Seguridad Transversales

| Control | Implementación | Componentes Afectados |
|---------|----------------|----------------------|
| **Autenticación** | OAuth 2.0 + MFA | B-001, B-002, C-002 |
| **Autorización** | RBAC + ABAC + ReBAC | C-003 |
| **KYC para veterinarios** | HITO integration | C-009 |
| **Cifrado en tránsito** | TLS 1.3 + mTLS | Todos los Boundaries |
| **Cifrado en reposo** | AES-256-GCM | E-002 a E-006 |
| **Firma PQC** | Ed25519 + ML-DSA-65 | C-020, E-003 |
| **ZKP para datos DNA** | Zero-Knowledge Proofs | C-026, E-005 |
| **Audit trail** | KIZUSHI WORM | C-017, B-009 |
| **Rate limiting** | Per tenant + endpoint | B-002 |
| **Input validation** | JSON Schema + custom | C-004, C-009 |
| **Output sanitization** | PII masking | C-021, B-001 |
| **Secret management** | KMS + HSM | C-020 |
| **Mass assignment prevention** | DTOs estrictos | B-002 |
| **BOLA prevention** | RLS + tenant validation | E-001 a E-006 |
| **Optimistic locking** | Version field | C-018, E-002 |
| **Append-only enforcement** | Triggers en BD | C-017, E-005 |
| **Consent tracking** | Granular + versioning | C-025 |
| **Circuit breakers** | Resilience4j | C-008, C-016 |
| **Fallback graceful** | Manual validation, deferred notification, temporary certificate | C-015 |
| **Regulatory compliance** | ISO 11784/11785, UELN, SENASA, Ley 14.346 | C-006, C-008, C-016 |
| **Ethics compliance** | GDPR Art. 9 | C-009, C-023, C-025, C-026 |

---

## 16. Consideraciones de Performance

### 16.1. Latencia por Componente

| Componente | p50 | p95 | p99 | SLA |
|------------|-----|-----|-----|-----|
| **WebForm (B-001)** | 100ms | 200ms | 300ms | < 200ms render |
| **API Endpoint (B-002)** | 50ms | 100ms | 200ms | < 200ms |
| **StudBook Service Interface (B-003)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **SENASA Interface (B-004)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **DNA Lab Interface (B-005)** | 2500ms | 4500ms | 5000ms | < 5000ms |
| **UMA-05 Interface (B-006)** | 500ms | 900ms | 1000ms | < 1000ms |
| **UMA-11 Interface (B-007)** | 250ms | 450ms | 500ms | < 500ms |
| **SHUGO Interface (B-008)** | 5ms | 10ms | 20ms | < 50ms |
| **KIZUSHI Interface (B-009)** | 100ms | 180ms | 200ms | < 200ms |
| **HITO Interface (B-010)** | 50ms | 90ms | 100ms | < 100ms |
| **NOTIFY Interface (B-011)** | 200ms | 400ms | 500ms | < 500ms async |
| **Job Scheduler Interface (B-012)** | 100ms | 180ms | 200ms | < 200ms |
| **NacimientoRegistrationCoordinator (C-001)** | 1500ms | 2500ms | 3500ms | < 3500ms |
| **AuthenticationValidator (C-002)** | 5ms | 10ms | 20ms | < 50ms |
| **AuthorizationValidator (C-003)** | 20ms | 40ms | 50ms | < 50ms |
| **ParentValidator (C-004)** | 50ms | 90ms | 100ms | < 100ms |
| **CompatibilityValidator (C-005)** | 25ms | 45ms | 50ms | < 50ms |
| **UELNGenerator (C-006)** | 25ms | 45ms | 50ms | < 50ms |
| **CodigoCasoGenerator (C-007)** | 25ms | 45ms | 50ms | < 50ms |
| **StudBookValidator (C-008)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **DNAVerificationService (C-009)** | 500ms | 900ms | 1000ms | < 1000ms |
| **DNAResultValidator (C-010)** | 50ms | 90ms | 100ms | < 100ms |
| **CertificateIssuer (C-011)** | 500ms | 900ms | 1000ms | < 1000ms |
| **GenealogyService (C-012)** | 250ms | 450ms | 500ms | < 500ms |
| **UMA05Integration (C-013)** | 500ms | 900ms | 1000ms | < 1000ms |
| **UMA11Integration (C-014)** | 250ms | 450ms | 500ms | < 500ms |
| **FallbackManager (C-015)** | 50ms | 90ms | 100ms | < 100ms |
| **NotificationService (C-016)** | 1000ms | 1800ms | 2000ms | < 2000ms |
| **AuditTrailManager (C-017)** | 100ms | 180ms | 200ms | < 200ms |
| **PersistenceManager (C-018)** | 60ms | 75ms | 80ms | < 80ms |
| **EventPublisher (C-019)** | 10ms | 18ms | 20ms | < 20ms |
| **SealingManager (C-020)** | 300ms | 450ms | 500ms | < 500ms |
| **StakeholderNotifier (C-021)** | 300ms | 450ms | 500ms | < 500ms |
| **PhotoEncryptionService (C-022)** | 50ms | 90ms | 100ms | < 100ms |
| **DNADataEncryption (C-023)** | 100ms | 180ms | 200ms | < 200ms |
| **JobSchedulerService (C-024)** | 50ms | 90ms | 100ms | < 100ms |
| **ConsentValidator (C-025)** | 25ms | 45ms | 50ms | < 50ms |
| **ZKPGenerator (C-026)** | 250ms | 450ms | 500ms | < 500ms |

### 16.2. Optimizaciones de Performance

| Optimización | Componente Afectado | Impacto | Implementación |
|--------------|---------------------|---------|----------------|
| **Cache de autenticación** | C-002 | -80% latencia | SHUGO token cache |
| **Cache de padres** | C-004 | -90% latencia | HITO cache |
| **Cache de stud books** | C-008 | -80% latencia | Redis cache (24h TTL) |
| **Cache de compatibilidad** | C-005 | -70% latencia | Redis cache (1h TTL) |
| **Batch inserts** | C-018 | -40% latencia | Múltiples INSERTs en una query |
| **Emisión asíncrona** | C-019 | No bloquea | Kafka producer async |
| **Sellado asíncrono** | C-020 | No bloquea | Buffer + retry |
| **Notificaciones asíncronas** | C-021 | No bloquea | NOTIFY event-driven |
| **Circuit breakers** | C-008, C-016 | Previene cascading failures | Resilience4j |
| **Fallback a reglas locales** | C-015 | No bloquea | Validación local |
| **ZKP caching** | C-026 | -50% latencia | Cache de proofs |
| **DNA data compression** | C-023 | -30% storage | Compression before encryption |

### 16.3. Bottlenecks Identificados

| Bottleneck | Componente | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Validación con stud book** | C-008 | API externa lenta | Cache + circuit breaker | Integration Lead |
| **Verificación DNA** | C-009 | Proceso externo (días/semanas) | Opcional + async | Integration Lead |
| **Emisión de certificado** | C-011 | PQC signing lento | Async sealing + buffer | Crypto Lead |
| **Sellado PQC** | C-020 | ML-DSA-65 es lento | Parallel operations | Crypto Lead |
| **Notificaciones múltiples** | C-021 | Múltiples destinos | Batch notifications | Integration Lead |
| **ZKP generation** | C-026 | Cómputo intensivo | Caching + async | Crypto Lead |
| **DNA data encryption** | C-023 | Cifrado de datos grandes | Compression + streaming | Security Lead |

---

## 17. Consideraciones Regulatorias, de Compliance y Éticas

### 17.1. Componentes Regulatorios

| Componente | Regulación | Requisito | Implementación |
|------------|-----------|-----------|----------------|
| **UELNGenerator (C-006)** | UELN Standard | Formato de UELN | Validador específico |
| **StudBookValidator (C-008)** | UELN Standard, Stud Book Standards | Validación oficial de genealogía | Stud Book API integration |
| **NotificationService (C-016)** | SENASA Res. 211/2019 | Notificación oficial de nacimientos | SENASA API call |
| **DNAVerificationService (C-009)** | DNA testing regulations | Verificación oficial de parentesco | Laboratorio DNA integration |
| **AuditTrailManager (C-017)** | ISO 27001 A.12, SOC 2 | Audit trail inmutable | Append-only tables + triggers |
| **SealingManager (C-020)** | RFC 3126, RFC 3161 | Validez legal 20+ años | PQC + LTV Archive |
| **CertificateIssuer (C-011)** | RFC 3126, RFC 3161 | Certificado con validez legal | PQC + LTV + WORM |
| **ConsentValidator (C-025)** | GDPR Art. 9 | Consentimiento explícito para DNA | Consent tracking + versioning |
| **ZKPGenerator (C-026)** | GDPR Art. 25 | Privacy by design para DNA | Zero-Knowledge Proofs |

### 17.2. Componentes Éticos

| Componente | Principio Ético | Implementación |
|------------|-----------------|----------------|
| **DNAVerificationService (C-009)** | Privacy | Cifrado AES-256-GCM + ZKP |
| **DNADataEncryption (C-023)** | Privacy | Encryption at rest |
| **ConsentValidator (C-025)** | Consent | Consentimiento explícito |
| **ZKPGenerator (C-026)** | Privacy | Zero-Knowledge Proofs |
| **CertificateIssuer (C-011)** | Transparency | Certificado con información completa |
| **AuditTrailManager (C-017)** | Accountability | Audit trail inmutable |
| **StudBookValidator (C-008)** | Reliability | Validación oficial con stud books |
| **FallbackManager (C-015)** | Safety | Fallback graceful ante fallos |

### 17.3. Compliance Checklist

| Requisito | Componente | Verificación |
|-----------|-----------|--------------|
| **UELN Standard: Formato de UELN** | C-006 | Unit test |
| **SENASA Res. 211/2019: Notificación oficial** | C-016 | Integration test |
| **Stud Book Standards: Validación genealógica** | C-008 | Integration test |
| **DNA testing regulations: Verificación DNA** | C-009 | Integration test |
| **Trazabilidad completa** | C-017 | Compliance audit |
| **GDPR Art. 9: Consentimiento explícito para DNA** | C-025 | Privacy audit |
| **GDPR Art. 25: Privacy by design** | C-023, C-026 | Privacy audit |
| **GDPR Art. 30: ROPA** | C-017, C-020 | Compliance audit |
| **GDPR Art. 32: Seguridad** | C-020, C-018 | Security audit |
| **RFC 3126: Long-Term Validation** | C-020 | Crypto audit |
| **RFC 3161: Timestamp** | C-020 | Crypto audit |
| **ISO 11784/11785: Formato de microchip** | C-006 | Unit test |
| **Ley 14.346: Registro de nacimientos** | C-001 | Legal audit |
| **ISO 27001: Gestión de seguridad** | Todos | Internal audit |
| **SOC 2 Type II: Controles de seguridad** | Todos | External audit |

---

## 18. Trazabilidad

### 18.1. Trazabilidad hacia Atrás

| Componente BCE | Origen |
|----------------|--------|
| **Boundaries** | `02_Use_Case_Diagram.md` (actores), `06_API_Contract_OpenAPI.md` (endpoints) |
| **Controls** | `03_Activity_Diagram.md` (actividades), `01_Requirements_Specification.md` (requisitos) |
| **Entities** | `04_Initial_Domain_Model.md` (entidades y VOs) |
| **Actors** | `02_Use_Case_Diagram.md` (catálogo de actores) |

### 18.2. Trazabilidad hacia Adelante

| Componente BCE | Destino |
|----------------|---------|
| **Boundaries** | `07_Sequence_Diagram.md` (interacciones), `12_UX_Flows_and_Wireframes.md` (UI) |
| **Controls** | `07_Sequence_Diagram.md` (lógica), `08_Final_Class_Design.md` (implementación) |
| **Entities** | `08_Final_Class_Design.md` (clases), `10_UC_Specific_Data_Model.md` (modelo de datos) |
| **Actors** | `08_SHUGO_Authorization_Matrix.md` (permisos) |

### 18.3. Matriz de Trazabilidad Completa

| Componente | RFs | RNFs | REs | Reglas | APIs | Eventos | Tests |
|------------|-----|------|-----|--------|------|---------|-------|
| **WebForm (B-001)** | RF-001 a RF-008, RF-009 a RF-016, RF-031 a RF-038 | RNF-037 a RNF-046 | — | BR-UMA-101 a BR-UMA-138 | POST/GET/PATCH/DELETE /v1/nacimientos/* | — | UMA-06-T-E-01 |
| **API Endpoint (B-002)** | RF-001 a RF-070 | RNF-001 a RNF-034 | — | BR-UMA-101 a BR-UMA-153 | POST/GET/PATCH/DELETE /v1/nacimientos/* | Todos | UMA-06-T-I-01 |
| **StudBook Service Interface (B-003)** | RF-021 a RF-025 | RNF-004, RNF-018 | — | BR-UMA-121 a BR-UMA-125 | Stud Book API REST | GenealogiaValidada | UMA-06-T-I-02 |
| **SENASA Interface (B-004)** | RF-039 | RNF-019 | — | BR-UMA-139 | SENASA API REST | — | UMA-06-T-I-03 |
| **DNA Lab Interface (B-005)** | RF-026 a RF-030 | RNF-004, RNF-036 | RE-004 | BR-UMA-126 a BR-UMA-130 | DNA Lab API REST | DNAVerificado | UMA-06-T-I-04 |
| **UMA-05 Interface (B-006)** | RF-045, RF-046 | RNF-010 | — | BR-UMA-145, BR-UMA-146 | UMA-05 Event-driven + REST | DuplicadoDetectado | UMA-06-T-I-05 |
| **UMA-11 Interface (B-007)** | RF-047, RF-048 | RNF-008 | — | BR-UMA-147, BR-UMA-148 | UMA-11 Event-driven + REST | GenealogiaValidada | UMA-06-T-I-06 |
| **NacimientoRegistrationCoordinator (C-001)** | RF-001 a RF-070 | RNF-001 a RNF-065 | RE-001 a RE-006 | BR-UMA-101 a BR-UMA-153 | POST/GET/PATCH/DELETE /v1/nacimientos/* | Todos | UMA-06-T-I-01 |
| **AuthenticationValidator (C-002)** | RF-029 | RNF-029 | — | — | SHUGO KAGI | — | UMA-06-T-S-01 |
| **AuthorizationValidator (C-003)** | RF-030 | RNF-030 | — | — | SHUGO TORII | — | UMA-06-T-S-02 |
| **ParentValidator (C-004)** | RF-009 a RF-014 | RNF-031 | — | BR-UMA-109 a BR-UMA-114 | HITO | — | UMA-06-T-I-02 |
| **CompatibilityValidator (C-005)** | RF-015 | RNF-031 | — | BR-UMA-115 | — | — | UMA-06-T-U-04 |
| **UELNGenerator (C-006)** | RF-017, RF-019 | RNF-004 | — | BR-UMA-117, BR-UMA-119 | — | — | UMA-06-T-U-05 |
| **CodigoCasoGenerator (C-007)** | RF-018, RF-020 | RNF-004 | — | BR-UMA-118, BR-UMA-120 | — | — | UMA-06-T-U-06 |
| **StudBookValidator (C-008)** | RF-021 a RF-025 | RNF-004, RNF-018 | — | BR-UMA-121 a BR-UMA-125 | Stud Book API | GenealogiaValidada, ValidacionManualRequerida | UMA-06-T-I-03 |
| **DNAVerificationService (C-009)** | RF-026 a RF-030 | RNF-004, RNF-036 | RE-004 | BR-UMA-126 a BR-UMA-130 | DNA Lab API | DNAVerificado | UMA-06-T-I-04 |
| **DNAResultValidator (C-010)** | RF-028, RF-029, RF-030 | RNF-004 | RE-004 | BR-UMA-128 a BR-UMA-130 | — | DNAVerificado | UMA-06-T-U-10 |
| **CertificateIssuer (C-011)** | RF-031 a RF-038 | RNF-006, RNF-062, RNF-063 | — | BR-UMA-131 a BR-UMA-138 | POST /v1/nacimientos/{id}/certificado | CertificadoEmitido, CertificadoTemporalEmitido | UMA-06-T-I-07 |
| **GenealogyService (C-012)** | RF-047, RF-048 | RNF-008 | — | BR-UMA-147, BR-UMA-148 | UMA-11 | GenealogiaValidada | UMA-06-T-I-06 |
| **UMA05Integration (C-013)** | RF-045, RF-046 | RNF-010 | — | BR-UMA-145, BR-UMA-146 | UMA-05 | DuplicadoDetectado | UMA-06-T-I-05 |
| **UMA11Integration (C-014)** | RF-047, RF-048 | RNF-008 | — | BR-UMA-147, BR-UMA-148 | UMA-11 | GenealogiaValidada | UMA-06-T-I-06 |
| **FallbackManager (C-015)** | RF-024, RF-025, RF-037, RF-038, RF-043 | RNF-017, RNF-018, RNF-019 | — | BR-UMA-124, BR-UMA-125, BR-UMA-137, BR-UMA-138, BR-UMA-143 | — | ValidacionManualRequerida, CertificadoTemporalEmitido | UMA-06-T-I-08 |
| **NotificationService (C-016)** | RF-039, RF-040, RF-043 | RNF-019 | — | BR-UMA-139, BR-UMA-140, BR-UMA-143 | SENASA API, Stud Book API | — | UMA-06-T-I-03 |
| **AuditTrailManager (C-017)** | RF-049 a RF-053 | RNF-062 | RE-003 | BR-UMA-149 a BR-UMA-153 | GET /v1/nacimientos/{id}/audit-trail | — | UMA-06-T-I-09 |
| **PersistenceManager (C-018)** | RF-032 | RNF-008 | — | — | — | — | UMA-06-T-I-10 |
| **EventPublisher (C-019)** | RF-054 a RF-062 | RNF-051 | — | — | Kafka | Todos | UMA-06-T-I-11 |
| **SealingManager (C-020)** | RF-035, RF-036, RF-042 | RNF-062, RNF-063 | — | BR-UMA-135, BR-UMA-136 | KIZUSHI | EventSealed | UMA-06-T-I-12 |
| **StakeholderNotifier (C-021)** | RF-041, RF-042, RF-044 | RNF-019 | — | BR-UMA-141, BR-UMA-142, BR-UMA-144 | NOTIFY, SENASA, Stud Books | — | UMA-06-T-I-13 |
| **PhotoEncryptionService (C-022)** | RF-008 | RNF-036 | RE-004 | BR-UMA-108 | — | — | UMA-06-T-U-09 |
| **DNADataEncryption (C-023)** | RF-026 a RF-030 | RNF-036 | RE-004 | BR-UMA-126 a BR-UMA-130 | — | — | UMA-06-T-I-04 |
| **JobSchedulerService (C-024)** | RF-037, RF-038, RF-043 | RNF-019 | — | BR-UMA-137, BR-UMA-138, BR-UMA-143 | — | — | UMA-06-T-I-08 |
| **ConsentValidator (C-025)** | RF-026 | RNF-036 | RE-016 | BR-UMA-126 | — | — | UMA-06-T-S-03 |
| **ZKPGenerator (C-026)** | RF-026 a RF-030 | RNF-036 | RE-004 | BR-UMA-126 a BR-UMA-130 | — | — | UMA-06-T-I-04 |

---

## 19. ADRs del Diagrama

### 19.1. ADR-RD-UC06-001: Orchestrator Pattern con NacimientoRegistrationCoordinator

- **Estado**: ✅ Accepted
- **Contexto:** El flujo de registro de nacimiento tiene múltiples operaciones (registro, validación, certificación, notificación) con dependencias complejas, incluyendo integración con stud books, SENASA, UMA-05, UMA-11, y verificación DNA opcional.
- **Decisión**: Usar NacimientoRegistrationCoordinator como orchestrator central que coordina todas las operaciones.
- **Consecuencias**:
  - ✅ Control centralizado del flujo
  - ✅ Fácil debugging y monitoring
  - ✅ Manejo de fallos consistente
  - ⚠️ Single point of failure (mitigado con HA)
  - ⚠️ Coordinator puede volverse complejo
  - ⚠️ Requiere mantenimiento del coordinator

### 19.2. ADR-RD-UC06-002: Separación de Validators en Controls Independientes

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de validación (padres, compatibilidad, stud book, DNA) son responsabilidades distintas con diferentes SLAs y requisitos regulatorios.
- **Decisión**: Separar en múltiples Validators independientes (ParentValidator, CompatibilityValidator, StudBookValidator, DNAVerificationService, DNAResultValidator, ConsentValidator) en lugar de un solo Validator.
- **Consecuencias**:
  - ✅ Single Responsibility Principle
  - ✅ Testing independiente
  - ✅ Reutilización en otros UCs
  - ✅ Cumplimiento regulatorio explícito
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Posible duplicación de código

### 19.3. ADR-RD-UC06-003: Managers Separados para Cada Operación de Resolución

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de resolución (certificado, genealogía, fallbacks) tienen responsabilidades y validaciones distintas.
- **Decisión**: Modelar cada operación de resolución como un Manager separado (CertificateIssuer, GenealogyService, FallbackManager).
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cada operación puede evolucionar independientemente
  - ✅ Fácil reemplazo de estrategias
  - ⚠️ Más componentes que mantener
  - ⚠️ Overhead de coordinación
  - ⚠️ Necesita documentación clara de responsabilidades

### 19.4. ADR-RD-UC06-004: StudBookValidator y DNAVerificationService como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** La validación con stud books y la verificación DNA son procesos complejos con requisitos regulatorios específicos (UELN Standard, GDPR Art. 9).
- **Decisión**: Modelar StudBookValidator (validación genealógica) y DNAVerificationService (verificación DNA) como controls separados con responsabilidad exclusiva.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cumplimiento regulatorio explícito
  - ✅ Fácil evolución independiente
  - ⚠️ Dos controls que mantener
  - ⚠️ Requiere coordinación entre ambos
  - ⚠️ Necesita manejo de fallbacks

### 19.5. ADR-RD-UC06-005: FallbackManager como Control Dedicado para Fallbacks Graceful

- **Estado**: ✅ Accepted
- **Contexto:** UC06 tiene 3 fallbacks específicos: validación manual (stud books), notificación diferida (SENASA), certificado temporal (KIZUSHI).
- **Decisión**: Modelar FallbackManager como control separado con responsabilidad exclusiva de gestionar todos los fallbacks.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Cumplimiento de resiliencia
  - ✅ Continuidad del servicio
  - ⚠️ Requiere JobSchedulerService
  - ⚠️ Complejidad de manejo de múltiples fallbacks
  - ⚠️ Necesita monitoring de uso de fallbacks

### 19.6. ADR-RD-UC06-006: DNADataEncryption y ZKPGenerator para Protección de Datos DNA

- **Estado**: ✅ Accepted
- **Contexto:** Los datos DNA son altamente sensibles (GDPR Art. 9) y requieren protección especial con cifrado y Zero-Knowledge Proofs.
- **Decisión**: Modelar DNADataEncryption (cifrado AES-256-GCM) y ZKPGenerator (Zero-Knowledge Proofs) como controls separados con responsabilidad exclusiva de protección de datos DNA.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado + ZKP
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 19.7. ADR-RD-UC06-007: UMA05Integration y UMA11Integration como Controls Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** UC06 debe integrarse bidireccionalmente con UMA-05 (detección de duplicados) y UMA-11 (gestión de genealogía).
- **Decisión**: Modelar UMA05Integration y UMA11Integration como controls separados con responsabilidad exclusiva de integración bidireccional.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Integración bidireccional clara
  - ✅ Fácil evolución independiente
  - ⚠️ Dos controls que mantener
  - ⚠️ Requiere coordinación entre ambos
  - ⚠️ Necesita manejo de fallbacks

### 19.8. ADR-RD-UC06-008: ConsentValidator como Control Dedicado para GDPR Art. 9

- **Estado**: ✅ Accepted
- **Contexto:** La verificación DNA requiere consentimiento explícito del propietario (GDPR Art. 9).
- **Decisión**: Modelar ConsentValidator como control separado con responsabilidad exclusiva de validación de consentimiento.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Consentimiento explícito garantizado
  - ✅ Audit trail de consentimientos
  - ⚠️ Requiere tracking de consentimientos
  - ⚠️ Necesita versionado de consentimientos
  - ⚠️ Posible fricción para usuarios

### 19.9. ADR-RD-UC06-009: PhotoEncryptionService para Cifrado de Fotos

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos del potro son datos sensibles que requieren protección.
- **Decisión**: Modelar PhotoEncryptionService como control separado con responsabilidad exclusiva de cifrado de fotos.
- **Consecuencias**:
  - ✅ Protección de fotos
  - ✅ Integridad verificada
  - ✅ Cumplimiento de privacidad
  - ⚠️ Overhead de cifrado
  - ⚠️ Requiere key management
  - ⚠️ Necesita validación de hash

### 19.10. ADR-RD-UC06-010: JobSchedulerService para Reintentos Programados

- **Estado**: ✅ Accepted
- **Contexto:** UC06 tiene 3 tipos de reintentos programados: certificado temporal (KIZUSHI), notificación diferida (SENASA), validación manual (stud books).
- **Decisión**: Modelar JobSchedulerService como control separado con responsabilidad exclusiva de gestionar todos los reintentos programados.
- **Consecuencias**:
  - ✅ Separación de responsabilidades
  - ✅ Reintentos confiables
  - ✅ Continuidad del servicio
  - ⚠️ Requiere distributed locks
  - ⚠️ Complejidad de manejo de múltiples jobs
  - ⚠️ Necesita monitoring de jobs

---

## 20. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-RD-UC06-001** | NacimientoRegistrationCoordinator se vuelve demasiado complejo | 4 | 3 | 12 | Refactorizar en sub-coordinators si crece | Architect |
| **RISK-RD-UC06-002** | Stud Book API no disponible | 3 | 4 | 12 | Fallback a validación manual + ticket | Integration Lead |
| **RISK-RD-UC06-003** | SENASA API no disponible | 3 | 4 | 12 | Notificación diferida + job de reintento | Integration Lead |
| **RISK-RD-UC06-004** | KIZUSHI no disponible | 2 | 5 | 10 | Certificado temporal + job de reintento | SRE Lead |
| **RISK-RD-UC06-005** | Laboratorio DNA no certificado | 2 | 3 | 6 | Verificación de certificaciones + lista blanca | Legal Counsel |
| **RISK-RD-UC06-006** | UMA-05 no detecta duplicados | 2 | 5 | 10 | Fallback a detección local + testing exhaustivo | QA Lead |
| **RISK-RD-UC06-007** | UMA-11 no registra genealogía | 2 | 4 | 8 | Buffer + job de reintento | QA Lead |
| **RISK-RD-UC06-008** | Padres no están correctamente registrados | 3 | 4 | 12 | Validación exhaustiva de padres | QA Lead |
| **RISK-RD-UC06-009** | Razas incompatibles no detectadas | 2 | 4 | 8 | Catálogo de compatibilidad de razas + validación | Domain Expert |
| **RISK-RD-UC06-010** | Datos DNA se filtran | 1 | 5 | 5 | Cifrado AES-256-GCM + ZKP + access control | Security Lead |

---

## 21. Evolución hacia el Diagrama de Secuencia

### 21.1. Mapeo de Componentes a Objetos de Secuencia

| Componente BCE | Objeto en Sequence Diagram | Lifeline |
|----------------|---------------------------|----------|
| **Coordinador** | `:Coordinador` | Actor lifeline |
| **Veterinario** | `:Veterinario` | Actor lifeline |
| **Propietario** | `:Propietario` | Actor lifeline |
| **WebForm** | `:WebForm` | Boundary lifeline |
| **API Endpoint** | `:API_Endpoint` | Boundary lifeline |
| **StudBook Service Interface** | `:StudBook_IF` | Boundary lifeline |
| **SENASA Interface** | `:SENASA_IF` | Boundary lifeline |
| **DNA Lab Interface** | `:DNALab_IF` | Boundary lifeline |
| **UMA-05 Interface** | `:UMA05_IF` | Boundary lifeline |
| **UMA-11 Interface** | `:UMA11_IF` | Boundary lifeline |
| **NacimientoRegistrationCoordinator** | `:NacRegCoord` | Control lifeline |
| **AuthenticationValidator** | `:AuthVal` | Control lifeline |
| **AuthorizationValidator** | `:AuthzVal` | Control lifeline |
| **ParentValidator** | `:ParentVal` | Control lifeline |
| **CompatibilityValidator** | `:CompatVal` | Control lifeline |
| **UELNGenerator** | `:UELNGen` | Control lifeline |
| **CodigoCasoGenerator** | `:CodigoGen` | Control lifeline |
| **StudBookValidator** | `:StudBookVal` | Control lifeline |
| **DNAVerificationService** | `:DNAVerif` | Control lifeline |
| **DNAResultValidator** | `:DNAResultVal` | Control lifeline |
| **CertificateIssuer** | `:CertIssuer` | Control lifeline |
| **GenealogyService** | `:GenealogySvc` | Control lifeline |
| **UMA05Integration** | `:UMA05Int` | Control lifeline |
| **UMA11Integration** | `:UMA11Int` | Control lifeline |
| **FallbackManager** | `:FallbackMgr` | Control lifeline |
| **NotificationService** | `:NotifSvc` | Control lifeline |
| **AuditTrailManager** | `:AuditMgr` | Control lifeline |
| **PersistenceManager** | `:PersistMgr` | Control lifeline |
| **EventPublisher** | `:EventPub` | Control lifeline |
| **SealingManager** | `:SealMgr` | Control lifeline |
| **StakeholderNotifier** | `:StakeNotif` | Control lifeline |
| **PhotoEncryptionService** | `:PhotoEnc` | Control lifeline |
| **DNADataEncryption** | `:DNAEnc` | Control lifeline |
| **JobSchedulerService** | `:JobSvc` | Control lifeline |
| **ConsentValidator** | `:ConsentVal` | Control lifeline |
| **ZKPGenerator** | `:ZKPGen` | Control lifeline |
| **Equino** | `:Equino` | Entity lifeline |
| **Nacimiento** | `:Nacimiento` | Entity lifeline |
| **CertificadoNacimiento** | `:Certificado` | Entity lifeline |
| **ValidacionGenealogica** | `:ValGen` | Entity lifeline |
| **VerificacionDNA** | `:VerifDNA` | Entity lifeline |
| **Genealogia** | `:Genealogia` | Entity lifeline |
| **SHUGO IAM** | `:SHUGO_IAM` | System lifeline |
| **KIZUSHI** | `:KIZUSHI` | System lifeline |
| **HITO** | `:HITO` | System lifeline |
| **NOTIFY** | `:NOTIFY` | System lifeline |
| **UMA-05** | `:UMA05` | System lifeline |
| **UMA-11** | `:UMA11` | System lifeline |
| **SENASA** | `:SENASA` | System lifeline |
| **Stud Books** | `:StudBooks` | System lifeline |
| **Laboratorio DNA** | `:DNALab` | System lifeline |
| **Kafka** | `:Kafka` | System lifeline |

### 21.2. Mensajes Principales

| De | A | Mensaje | Tipo |
|----|---|---------|------|
| Coordinador | WebForm | `solicitarRegistroNacimiento(datos)` | Sync |
| WebForm | API | `POST /v1/nacimientos/registrar` | Sync |
| API | NacRegCoord | `registrarNacimiento(command, actor)` | Sync |
| NacRegCoord | AuthVal | `validateToken(token)` | Sync |
| AuthVal | SHUGO | `introspectToken(token)` | Sync |
| SHUGO | AuthVal | `return Claims` | Reply |
| AuthVal | NacRegCoord | `return Result<Claims>` | Reply |
| NacRegCoord | AuthzVal | `checkPermission(claims, action)` | Sync |
| AuthzVal | SHUGO | `evaluatePolicies(claims)` | Sync |
| SHUGO | AuthzVal | `return Decision` | Reply |
| AuthzVal | NacRegCoord | `return Result<boolean>` | Reply |
| NacRegCoord | ParentVal | `validateParents(madreId, padreId)` | Sync |
| ParentVal | HITO | `validateEquino(madreId)` | Sync |
| HITO | ParentVal | `return Equino` | Reply |
| ParentVal | HITO | `validateEquino(padreId)` | Sync |
| HITO | ParentVal | `return Equino` | Reply |
| ParentVal | NacRegCoord | `return Result<void>` | Reply |
| NacRegCoord | CompatVal | `validateCompatibility(madre, padre)` | Sync |
| CompatVal | NacRegCoord | `return Result<void>` | Reply |
| NacRegCoord | UMA05Int | `detectDuplicates(datos)` | Sync |
| UMA05Int | UMA05 | `detectarDuplicados(datos)` | Sync |
| UMA05 | UMA05Int | `return Result<void>` | Reply |
| UMA05Int | NacRegCoord | `return Result<void>` | Reply |
| NacRegCoord | UELNGen | `generateUELN()` | Sync |
| UELNGen | NacRegCoord | `return UELNProvisional` | Reply |
| NacRegCoord | CodigoGen | `generateCodigoCaso()` | Sync |
| CodigoGen | NacRegCoord | `return CodigoCaso` | Reply |
| NacRegCoord | PersistMgr | `persistData(nacimiento)` | Sync |
| PersistMgr | Nacimiento | `save()` | Sync |
| Nacimiento | PersistMgr | `return Nacimiento` | Reply |
| PersistMgr | NacRegCoord | `return Result<void>` | Reply |
| NacRegCoord | UMA11Int | `registerGenealogy(nacimiento)` | Sync |
| UMA11Int | UMA11 | `registrarGenealogia(datos)` | Sync |
| UMA11 | UMA11Int | `return Result<void>` | Reply |
| UMA11Int | NacRegCoord | `return Result<void>` | Reply |
| NacRegCoord | StudBookVal | `validateWithStudBook(nacimiento)` | Sync |
| StudBookVal | StudBooks | `validarGenealogia(datos)` | Sync |
| StudBooks | StudBookVal | `return ValidationResult` | Reply |
| StudBookVal | NacRegCoord | `return Result<ValidacionGenealogica>` | Reply |
| NacRegCoord | CertIssuer | `issueCertificate(nacimiento)` | Sync |
| CertIssuer | NacRegCoord | `return Result<CertificadoNacimiento>` | Reply |
| NacRegCoord | SealMgr | `sealEvents(events)` | Sync |
| SealMgr | KIZUSHI | `sealWithPQC(event)` | Sync |
| KIZUSHI | SealMgr | `return ltv_archive_ref` | Reply |
| SealMgr | NacRegCoord | `return Result<LTVArchive>` | Reply |
| NacRegCoord | StakeNotif | `notifyStakeholders(nacimiento)` | Sync |
| StakeNotif | NOTIFY | `notifyPropietario()` | Async |
| NOTIFY | StakeNotif | `return ack` | Async |
| StakeNotif | NOTIFY | `notifyCoordinador()` | Async |
| NOTIFY | StakeNotif | `return ack` | Async |
| StakeNotif | SENASA | `notifySENASA()` | Sync |
| SENASA | StakeNotif | `return confirmation` | Reply |
| StakeNotif | StudBooks | `notifyStudBooks()` | Sync |
| StudBooks | StakeNotif | `return confirmation` | Reply |
| StakeNotif | NacRegCoord | `return Result<void>` | Reply |
| NacRegCoord | API | `return NacimientoResponse` | Sync |
| API | WebForm | `return 201 + certificate details` | Sync |
| WebForm | Coordinador | `showConfirmation("Nacimiento registrado")` | Sync |

### 21.3. Fragmentos de Interacción

| Fragmento | Tipo | Condición | Componentes |
|-----------|------|-----------|-------------|
| **alt** | Alternativa | Stud book disponible / no disponible | StudBookValidator, FallbackManager |
| **alt** | Alternativa | SENASA disponible / no disponible | NotificationService, FallbackManager |
| **alt** | Alternativa | KIZUSHI disponible / no disponible | CertificateIssuer, FallbackManager |
| **alt** | Alternativa | DNA solicitado / no solicitado | DNAVerificationService |
| **alt** | Alternativa | DNA válido / inválido | DNAResultValidator |
| **alt** | Alternativa | UMA-05 detecta duplicado / no detecta | UMA05Integration |
| **alt** | Alternativa | UMA-11 disponible / no disponible | UMA11Integration |
| **alt** | Alternativa | Padres válidos / inválidos | ParentValidator |
| **alt** | Alternativa | Razas compatibles / incompatibles | CompatibilityValidator |
| **alt** | Alternativa | Consentimiento válido / inválido | ConsentValidator |
| **loop** | Bucle | Para cada reintento de certificado | JobSchedulerService |
| **loop** | Bucle | Para cada reintento de notificación SENASA | JobSchedulerService |
| **loop** | Bucle | Para cada reintento de validación manual | JobSchedulerService |
| **par** | Paralelo | Validación de madre + padre | ParentValidator |
| **par** | Paralelo | Notificaciones a stakeholders | StakeholderNotifier |
| **par** | Paralelo | Sellado criptográfico | SealingManager |
| **par** | Paralelo | Validaciones regulatorias | StudBookValidator, NotificationService |
| **break** | Excepción | Error de BD | PersistenceManager |
| **critical** | Región crítica | Transacción ACID | PersistenceManager |
| **opt** | Opcional | Notificación a SENASA | NotificationService |
| **opt** | Opcional | Notificación a stud books | NotificationService |
| **opt** | Opcional | Verificación DNA | DNAVerificationService |
| **opt** | Opcional | Justificación para validación manual | FallbackManager |

---

## 22. Referencias Cruzadas

### 22.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | Requisitos que los componentes deben satisfacer |
| `02_Use_Case_Diagram.md` (UMA-06) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | Actividades mapeadas a componentes |
| `04_Initial_Domain_Model.md` (UMA-06) | Entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-06) | Estados gestionados por Controls |
| `01_Requirements_Specification.md` (UMA-01/02/03/04/05/11) | Integración bidireccional |
| `07_Sequence_Diagram.md` | Evoluciona a interacciones dinámicas |
| `08_Final_Class_Design.md` | Evoluciona a diseño final de clases |
| `10_UC_Specific_Data_Model.md` | Modelo de datos específico |
| `13_Test_Strategy_and_Acceptance.md` | Tests de componentes |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 22.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + ZKP en SealingManager, DNADataEncryption, ZKPGenerator |
| `10_Privacy_Framework.md` | Privacidad en componentes DNA |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9) |

### 22.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Jacobson BCE** | Ivar Jacobson | https://www.ivarjacobson.com/ | Boundary-Control-Entity |
| **ICONIX Process** | ICONIX | https://www.iconixprocess.com/ | Proceso de diseño |
| **GRASP Patterns** | Craig Larman | https://craiglarman.com/ | Patrones de responsabilidad |
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID | Principios de diseño |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ | Patrones de dominio |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **ISO 27001** | ISO | https://www.iso.org/standard/27001 | Gestión de seguridad |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 22.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Architecture Validation** | ArchUnit, jqassistant | Validación de reglas BCE |
| **Code Generation** | OpenAPI Generator, Swagger Codegen | Generación de código |
| **Testing** | Jest, Pytest | Tests de componentes |
| **Documentation** | Markdown, Git | Versionado |
| **Monitoring** | Datadog, Grafana | Métricas de componentes |

---

## 23. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial del Robustness Diagram con 12 Boundaries, 26 Controls, 6 Entities, 10 Value Objects, 12 actores, reglas BCE validadas, 3 matrices de trazabilidad, 8 flujos de interacción, consideraciones de seguridad/privacidad/performance/regulatorias/éticas, 10 ADRs y 10 riesgos |

---

## 24. Anexos

- **Anexo A:** Diagrama de Robustez en PlantUML (source code)
- **Anexo B:** Matriz de Componentes vs. Requisitos (CSV)
- **Anexo C:** Matriz de Componentes vs. Actividades (CSV)
- **Anexo D:** Matriz de Componentes vs. Estados (CSV)
- **Anexo E:** Reglas BCE Validation Script (ArchUnit)
- **Anexo F:** Component Catalog (JSON)
- **Anexo G:** Jacobson's BCE Original Paper
- **Anexo H:** ICONIX Process Documentation
- **Anexo I:** GRASP Patterns Reference
- **Anexo J:** SOLID Principles Reference
- **Anexo K:** UML 2.5 Specification
- **Anexo L:** Domain-Driven Design Reference
- **Anexo M:** ISO 11784/11785 Standard
- **Anexo N:** UELN Standard (WAHO)
- **Anexo O:** SENASA Resolución 211/2019
- **Anexo P:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Q:** GDPR Art. 9 - Special Categories of Data
- **Anexo R:** GDPR - Protección de Datos
- **Anexo S:** ISO 27001 - Gestión de Seguridad
- **Anexo T:** SOC 2 Type II - Controles de Seguridad
- **Anexo U:** Lista de Stud Books Oficiales
- **Anexo V:** Lista de Laboratorios DNA Certificados
- **Anexo W:** Catálogo de Razas Equinas
- **Anexo X:** Catálogo de Compatibilidad de Razas
- **Anexo Y:** Catálogo de Colores/Capas
- **Anexo Z:** Formato de UELN Provisional
- **Anexo AA:** Formato de Código de Caso
- **Anexo AB:** Template de Certificado de Nacimiento
- **Anexo AC:** Proceso de Validación Manual de Stud Books
- **Anexo AD:** Proceso de Notificación Diferida a SENASA
- **Anexo AE:** Proceso de Reintento de Certificado Permanente

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de robustez como puente entre análisis y diseño del registro genealógico en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🏗️ Este documento contiene el diagrama de robustez (BCE) del UC UMA-06. Acceso obligatorio para Domain Architects, Tech Leads, Legal Counsel, Compliance Officers, DPOs y desarrolladores.</i>
</div>