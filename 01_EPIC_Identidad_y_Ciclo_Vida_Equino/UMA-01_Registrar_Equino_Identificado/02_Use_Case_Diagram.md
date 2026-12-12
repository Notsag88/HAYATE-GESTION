# 02_Use_Case_Diagram — Diagrama de Caso de Uso del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Caso de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, UX Designers, Business Analysts, Tech Leads y auditores de negocio  
> **Estándar de Referencia:** UML 2.5, Cockburn Use Case Model, IEEE 830, ISO/IEC/IEEE 29148  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Actores del Sistema](#3-actores-del-sistema)
- [4. Diagrama de Caso de Uso UML](#4-diagrama-de-caso-de-uso-uml)
- [5. Descripción Detallada de Actores](#5-descripción-detallada-de-actores)
- [6. Descripción Detallada de Casos de Uso](#6-descripción-detallada-de-casos-de-uso)
- [7. Relaciones entre Casos de Uso](#7-relaciones-entre-casos-de-uso)
- [8. Matriz de Actores vs. Casos de Uso](#8-matriz-de-actores-vs-casos-de-uso)
- [9. Escenarios de Uso](#9-escenarios-de-uso)
- [10. Casos de Uso Relacionados (EPIC 01)](#10-casos-de-uso-relacionados-epic-01)
- [11. Trazabilidad](#11-trazabilidad)
- [12. Consideraciones de Seguridad y Privacidad](#12-consideraciones-de-seguridad-y-privacidad)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos del Diagrama](#14-riesgos-específicos-del-diagrama)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Use Case Diagram** define formalmente la **interacción entre los actores y el sistema UMA** para el caso de uso **UMA-01: Registrar Equino Identificado**, siguiendo el estándar **UML 2.5** y el modelo de **Alistair Cockburn**. Documenta los **actores primarios y secundarios**, los **casos de uso relacionados** (include, extend, generalization), las **relaciones entre ellos** y los **escenarios de uso** que validan el diseño.

### 1.2. Propósito

1. **Visualizar** la interacción actor-sistema de forma estandarizada
2. **Definir boundaries** claros entre el sistema UMA y los actores externos
3. **Documentar relaciones** de inclusión, extensión y generalización
4. **Servir como contrato** entre negocio, UX y desarrollo
5. **Facilitar la trazabilidad** hacia requisitos, APIs y tests
6. **Identificar dependencias** con otros casos de uso del EPIC
7. **Validar alcance** del caso de uso UMA-01
8. **Servir de base** para los diagramas de actividad, secuencia y robustez

### 1.3. Alcance

Este documento cubre:

- ✅ **7 actores** (3 primarios, 4 secundarios) identificados y documentados
- ✅ **1 caso de uso principal** (UMA-01) con 12 sub-casos relacionados
- ✅ **Diagrama UML 2.5** completo en PlantUML
- ✅ **Relaciones** include, extend y generalization
- ✅ **Descripción detallada** de cada actor y caso de uso
- ✅ **Matriz de actores vs. casos de uso**
- ✅ **Escenarios de uso** (happy path + edge cases)
- ✅ **Trazabilidad** hacia requisitos y otros documentos
- ✅ **Consideraciones de seguridad y privacidad**
- ✅ **3 ADRs** específicos del diagrama

### 1.4. No Alcance

- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Casos de uso de otros EPICs

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente de requisitos**: este diagrama los visualiza |
| `03_Activity_Diagram.md` | **Complementa**: flujos internos del UC |
| `04_Initial_Domain_Model.md` | **Complementa**: entidades involucradas |
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints relacionados |
| `08_SHUGO_Authorization_Matrix.md` | **Valida**: permisos de actores |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en este documento |
|----------|----------|----------------------|
| **Actor** | Stick figure | Representa roles que interactúan con el sistema |
| **Use Case** | Elipse | Representa funcionalidad observable |
| **System Boundary** | Rectángulo | Delimita el sistema UMA |
| **Association** | Línea sólida | Relación actor-caso de uso |
| **Include** | Línea punteada con `<<include>>` | Comportamiento obligatorio |
| **Extend** | Línea punteada con `<<extend>>` | Comportamiento opcional |
| **Generalization** | Línea sólida con triángulo | Herencia entre actores o casos de uso |

### 2.2. Modelo de Cockburn

**Niveles de caso de uso aplicados:**

| Nivel | Descripción | Aplicación en UMA-01 |
|-------|-------------|---------------------|
| **Sea Level (User Goal)** | Objetivo de usuario completo | ✅ Nivel principal de UMA-01 |
| **Fish Level (Subfunction)** | Sub-función reutilizable | ✅ Casos de uso `<<include>>` |
| **Clam Level (Summary)** | Resumen de alto nivel | ✅ Casos de uso `<<extend>>` |

### 2.3. Principios de Diseño del Diagrama

| # | Principio | Descripción |
|---|-----------|-------------|
| **UCD1** | **Actor-Centric** | Cada actor tiene un propósito claro |
| **UCD2** | **Goal-Oriented** | Cada caso de uso representa un objetivo |
| **UCD3** | **Minimal Coupling** | Casos de uso independientes cuando es posible |
| **UCD4** | **Maximal Cohesion** | Cada caso de uso hace una sola cosa |
| **UCD5** | **Boundary Clarity** | Límites del sistema bien definidos |
| **UCD6** | **Traceability** | Cada elemento es trazable a requisitos |
| **UCD7** | **Completeness** | Todos los actores y casos de uso documentados |
| **UCD8** | **Consistency** | Notación UML estándar en todo el diagrama |

---

## 3. Actores del Sistema

### 3.1. Clasificación de Actores

| Categoría | Actores | Descripción |
|-----------|---------|-------------|
| **Primarios** | Coordinador de Santuario, Rescatista, Veterinario | Inician el caso de uso para lograr un objetivo |
| **Secundarios (Internos)** | SHUGO IAM, KIZUSHI, HITO, NOTIFY | Sistemas internos que asisten al caso de uso |
| **Secundarios (Externos)** | SENASA, Stud Books, FEI | Sistemas externos que proveen validación |

### 3.2. Lista Completa de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad |
|----|-------|------|------------|------------|
| **ACT-01** | Coordinador de Santuario | Primario | Alta (diaria) | 🔴 Crítica |
| **ACT-02** | Rescatista | Primario | Media (semanal) | 🟠 Alta |
| **ACT-03** | Veterinario | Primario | Media (semanal) | 🟠 Alta |
| **ACT-04** | SHUGO IAM | Secundario Interno | Alta (por request) | 🔴 Crítica |
| **ACT-05** | KIZUSHI | Secundario Interno | Alta (por registro) | 🔴 Crítica |
| **ACT-06** | HITO | Secundario Interno | Media (por validación) | 🟠 Alta |
| **ACT-07** | NOTIFY | Secundario Interno | Media (por éxito) | 🟡 Media |
| **ACT-08** | SENASA | Secundario Externo | Media (por validación) | 🟠 Alta |
| **ACT-09** | Stud Books | Secundario Externo | Baja (opcional) | 🟡 Media |
| **ACT-10** | FEI | Secundario Externo | Baja (opcional) | 🟢 Baja |

---

## 4. Diagrama de Caso de Uso UML

### 4.1. Diagrama Principal

```plantuml
@startuml UC01_Use_Case_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam actorBorderColor #1976D2
skinparam usecaseBorderColor #388E3C
skinparam packageBorderColor #F57C00

title Diagrama de Caso de Uso — UMA-01: Registrar Equino Identificado (疾風)

left to right direction

' Actores Primarios
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Rescatista" as Resc #1976D2
actor "Veterinario" as Vet #1976D2
actor "Usuario Autorizado" as UserAuth #1976D2

' Actores Secundarios Internos
actor "SHUGO IAM\n(Auth + Authz)" as SHUGO #757575
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Notificaciones)" as NOTIFY #757575

' Actores Secundarios Externos
actor "SENASA" as SENASA #424242
actor "Stud Books" as StudBook #424242
actor "FEI" as FEI #424242

' Sistema UMA
package "Sistema HAYATE — Motor UMA" {
    usecase "UMA-01: Registrar\nEquino Identificado" as UC01 #4CAF50
    
    usecase "Validar\nAutenticación" as UC01_1
    usecase "Validar\nPermisos" as UC01_2
    usecase "Validar Formato\nde Datos" as UC01_3
    usecase "Verificar Unicidad\nGlobal" as UC01_4
    usecase "Detectar\nDuplicados (ML)" as UC01_5
    usecase "Generar DID\nSoberano" as UC01_6
    usecase "Persistir\nEquino" as UC01_7
    usecase "Emitir Evento\nEquinoRegistrado" as UC01_8
    usecase "Sellar con\nPQC + LTV" as UC01_9
    usecase "Notificar\nÉxito" as UC01_10
    usecase "Verificar con\nSENASA" as UC01_11
    usecase "Verificar con\nStud Book" as UC01_12
}

' Relaciones Actor -> UC Principal
Coord --> UC01 : "Inicia"
Resc --> UC01 : "Inicia"
Vet --> UC01 : "Inicia"

' Generalización de actores primarios
Coord -up-|> UserAuth
Resc -up-|> UserAuth
Vet -up-|> UserAuth
UserAuth --> UC01

' Relaciones UC Principal -> Sub-UCs (include)
UC01 ..> UC01_1 : <<include>>
UC01 ..> UC01_2 : <<include>>
UC01 ..> UC01_3 : <<include>>
UC01 ..> UC01_4 : <<include>>
UC01 ..> UC01_5 : <<include>>
UC01 ..> UC01_6 : <<include>>
UC01 ..> UC01_7 : <<include>>
UC01 ..> UC01_8 : <<include>>
UC01 ..> UC01_9 : <<include>>
UC01 ..> UC01_10 : <<include>>

' Relaciones UC Principal -> Sub-UCs opcionales (extend)
UC01_11 ..> UC01 : <<extend>>
UC01_12 ..> UC01 : <<extend>>

' Relaciones Sub-UCs -> Actores Secundarios
UC01_1 --> SHUGO : "OIDC introspection"
UC01_2 --> SHUGO : "RBAC/ABAC check"
UC01_6 --> KIZUSHI : "DID resolution"
UC01_7 --> HITO : "Validar propietario"
UC01_8 --> KIZUSHI : "Sellado PQC"
UC01_9 --> KIZUSHI : "WORM storage"
UC01_10 --> NOTIFY : "Enviar notificación"
UC01_11 --> SENASA : "Verificar microchip"
UC01_12 --> StudBook : "Verificar UELN"

note right of UC01
  **Caso de Uso Principal:**
  - ID: UMA-01
  - Prioridad: Critica
  - Fase: MVP (Sprint 1-2)
  - Complejidad: Alta
end note

note right of UC01_6
  **DID Generation:**
  - Formato: did:hayate:{uuid-v4}
  - W3C DID Core compliant
  - Ed25519 + ML-DSA-65 keys
end note

note right of UC01_9
  **PQC + LTV Sealing:**
  - Hash SHA-512
  - Firma Ed25519 + ML-DSA-65
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
end note

@enduml
```

### 4.2. Diagrama de Relaciones Detallado

```plantuml
@startuml UC01_Relationships_Detail
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
left to right direction

title Relaciones Detalladas — UMA-01 (疾風)

package "Actores Primarios" {
    actor "Coordinador" as Coord
    actor "Rescatista" as Resc
    actor "Veterinario" as Vet
}

package "Usuario Autorizado (Generalización)" {
    actor "Usuario Autorizado" as UserAuth
}

package "Casos de Uso Include (Obligatorios)" {
    usecase "UC01.1: Validar Autenticación" as UC1
    usecase "UC01.2: Validar Permisos" as UC2
    usecase "UC01.3: Validar Formato" as UC3
    usecase "UC01.4: Verificar Unicidad" as UC4
    usecase "UC01.5: Detectar Duplicados ML" as UC5
    usecase "UC01.6: Generar DID" as UC6
    usecase "UC01.7: Persistir Equino" as UC7
    usecase "UC01.8: Emitir Evento" as UC8
    usecase "UC01.9: Sellar PQC+LTV" as UC9
    usecase "UC01.10: Notificar Éxito" as UC10
}

package "Casos de Uso Extend (Opcionales)" {
    usecase "UC01.11: Verificar SENASA" as UC11
    usecase "UC01.12: Verificar Stud Book" as UC12
}

UserAuth --> Coord : <<generalize>>
UserAuth --> Resc : <<generalize>>
UserAuth --> Vet : <<generalize>>

UC1 ..> UC01_Main : <<include>>
UC2 ..> UC01_Main : <<include>>
UC3 ..> UC01_Main : <<include>>
UC4 ..> UC01_Main : <<include>>
UC5 ..> UC01_Main : <<include>>
UC6 ..> UC01_Main : <<include>>
UC7 ..> UC01_Main : <<include>>
UC8 ..> UC01_Main : <<include>>
UC9 ..> UC01_Main : <<include>>
UC10 ..> UC01_Main : <<include>>

UC11 .> UC01_Main : <<extend>>
UC12 .> UC01_Main : <<extend>>

@enduml
```

---

## 5. Descripción Detallada de Actores

### 5.1. Actores Primarios

#### **ACT-01: Coordinador de Santuario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Responsable de la operación diaria del santuario, con permisos administrativos sobre los equinos registrados |
| **Objetivo Principal** | Registrar equinos identificados para mantener trazabilidad legal y operativa |
| **Frecuencia de Uso** | Alta (diaria, 5-20 registros/día en santuarios medianos) |
| **Nivel de Autoridad** | Alto: puede crear, leer, actualizar equinos del tenant |
| **Autenticación** | OAuth 2.0 + MFA (TOTP o hardware) |
| **Permisos Requeridos** | `uma:equino:create`, `uma:identificador:create` |
| **Dispositivos** | Desktop (oficina), Tablet (campo) |
| **Conectividad** | Online (requisito para validación SENASA) |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media |
| **Pain Points** | Caos administrativo, falta de trazabilidad legal |
| **Relación con UC** | Actor principal en 80% de los registros |

**Escenario Típico:**
> "María, coordinadora del Refugio Los Aromos, recibe un caballo rescatado con microchip ya implantado. Abre HAYATE, navega a 'Registrar Equino', ingresa el microchip, y el sistema valida automáticamente con SENASA. En 5 minutos, el equino tiene identidad digital soberana."

---

#### **ACT-02: Rescatista**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Operador de campo que realiza operativos de rescate y puede registrar equinos identificados en el momento |
| **Objetivo Principal** | Registrar equinos rescatados con identificación previa para trazabilidad inmediata |
| **Frecuencia de Uso** | Media (semanal, 1-5 registros/semana por rescatista) |
| **Nivel de Autoridad** | Medio: puede crear equinos con scope limitado |
| **Autenticación** | OAuth 2.0 + MFA + Device Certificate |
| **Permisos Requeridos** | `uma:equino:create` (scope: rescue) |
| **Dispositivos** | Mobile (Android rugged) |
| **Conectividad** | Offline-first (KIDŌ), sync cuando hay conexión |
| **Idioma** | es-AR |
| **Tech Literacy** | Media-Baja |
| **Pain Points** | Formularios en papel, pérdida de datos en campo |
| **Relación con UC** | Actor principal en 15% de los registros |

**Escenario Típico:**
> "Pedro encuentra un caballo con microchip en zona rural sin señal. Usa la app offline de HAYATE, registra el equino con el microchip leído, y cuando vuelve al santuario, todo se sincroniza automáticamente."

---

#### **ACT-03: Veterinario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Profesional clínico que registra equinos identificados durante consultas o procedimientos |
| **Objetivo Principal** | Registrar equinos con identidad verificada para historial clínico |
| **Frecuencia de Uso** | Media (semanal, 3-10 registros/semana) |
| **Nivel de Autoridad** | Alto: puede crear equinos y vincular datos clínicos |
| **Autenticación** | OAuth 2.0 + MFA + Verificación KYC |
| **Permisos Requeridos** | `uma:equino:create`, `vita:historia-clinica:create` |
| **Dispositivos** | Tablet (consultorio), Desktop (oficina) |
| **Conectividad** | Online |
| **Idioma** | es-AR, en-US |
| **Tech Literacy** | Alta |
| **Pain Points** | Historiales clínicos fragmentados, falta de interoperabilidad |
| **Relación con UC** | Actor principal en 5% de los registros |

**Escenario Típico:**
> "El Dr. Carlos atiende un caballo en su clínica con microchip ya implantado. Registra el equino en HAYATE para crear su historia clínica digital desde el día 1."

---

### 5.2. Actores Secundarios Internos

#### **ACT-04: SHUGO IAM**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Componentes** | KAGI (Auth), TORII (RBAC/ABAC), KIZUNA (ReBAC) |
| **Responsabilidad** | Autenticación, autorización y gestión de relaciones |
| **Interacción con UC01** | Validar autenticación (UC01.1) y permisos (UC01.2) |
| **Protocolo** | OIDC introspection, SCIM 2.0, GraphQL |
| **SLA** | 99.99% disponibilidad, < 50ms latency |
| **Fallback** | Token caching local si SHUGO cae |
| **Criticalidad** | 🔴 Sin SHUGO, el UC no puede ejecutarse |

---

#### **ACT-05: KIZUSHI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Audit trail inmutable, sellado criptográfico PQC + LTV, WORM storage |
| **Interacción con UC01** | Sellar evento EquinoRegistrado (UC01.9), almacenar en WORM |
| **Protocolo** | gRPC + REST |
| **SLA** | 99.99% disponibilidad, < 200ms latency |
| **Fallback** | Buffer local + retry + DLQ |
| **Criticalidad** | 🔴 Sin KIZUSHI, no hay compliance legal |

---

#### **ACT-06: HITO**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Gestión de actores humanos, consentimiento, verificación KYC/KYB |
| **Interacción con UC01** | Validar propietario (UC01.7), verificar consentimiento |
| **Protocolo** | REST + GraphQL |
| **SLA** | 99.9% disponibilidad, < 100ms latency |
| **Fallback** | Cache local de propietarios frecuentes |
| **Criticalidad** | 🟠 Alta, pero con fallback |

---

#### **ACT-07: NOTIFY**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Notificaciones multi-canal (email, SMS, push, WhatsApp) |
| **Interacción con UC01** | Enviar notificación de éxito (UC01.10) |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99.5% delivery rate |
| **Fallback** | Best effort, retry con backoff |
| **Criticalidad** | 🟡 Media, no bloquea el UC |

---

### 5.3. Actores Secundarios Externos

#### **ACT-08: SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación oficial de microchips en Argentina |
| **Interacción con UC01** | Verificar microchip (UC01.11) |
| **Protocolo** | REST API |
| **SLA** | 99.5% (externo, no controlado) |
| **Fallback** | Flag para verificación posterior |
| **Criticalidad** | 🟠 Alta, pero con fallback |

---

#### **ACT-09: Stud Books**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación de UELN y genealogía |
| **Interacción con UC01** | Verificar UELN (UC01.12) |
| **Protocolo** | REST API |
| **SLA** | Variable (depende del Stud Book) |
| **Fallback** | Validación local + flag |
| **Criticalidad** | 🟡 Media |

---

#### **ACT-10: FEI**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema Externo) |
| **Responsabilidad** | Validación de identificador FEI para competiciones |
| **Interacción con UC01** | Opcional, para equinos de competición |
| **Protocolo** | REST API |
| **SLA** | Variable |
| **Fallback** | No bloquea el registro |
| **Criticalidad** | 🟢 Baja |

---

## 6. Descripción Detallada de Casos de Uso

### 6.1. Caso de Uso Principal: UMA-01

| Atributo | Valor |
|----------|-------|
| **ID** | UMA-01 |
| **Nombre** | Registrar Equino Identificado |
| **Actor Principal** | Coordinador de Santuario (generalizado: Usuario Autorizado) |
| **Actores Secundarios** | SHUGO IAM, KIZUSHI, HITO, NOTIFY, SENASA, Stud Books |
| **Descripción** | Permite registrar un nuevo equino en el sistema HAYATE cuando este ya posee al menos un identificador verificable (microchip ISO 11784/11785, UELN, o registro oficial) |
| **Precondiciones** | Actor autenticado, permisos válidos, tenant activo, consentimiento vigente |
| **Postcondiciones (Éxito)** | Equino creado con DID, evento sellado en KIZUSHI, notificación enviada |
| **Postcondiciones (Fallo)** | Ningún dato persistido, error específico retornado, intento logueado |
| **Flujo Principal** | 41 pasos (ver `01_Requirements_Specification.md` sección 5.1) |
| **Flujos Alternativos** | 6 (ver sección 5.2 del mismo documento) |
| **Flujos de Excepción** | 19 (ver sección 5.3 del mismo documento) |
| **Frecuencia** | Alta (diaria) |
| **Complejidad** | Alta |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 1-2) |
| **Estimación** | 158 Story Points, 8 semanas |

---

### 6.2. Sub-Casos de Uso Include (Obligatorios)

#### **UC01.1: Validar Autenticación**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | SHUGO KAGI |
| **Descripción** | Valida que el actor está autenticado con OAuth 2.0 + MFA |
| **Entrada** | JWT Bearer token |
| **Salida** | Token válido + claims (sub, roles, tenant_id) |
| **Errores** | 401 AUTHENTICATION_REQUIRED |
| **SLA** | < 10ms (cache), < 50ms (introspection) |

---

#### **UC01.2: Validar Permisos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | SHUGO TORII + KIZUNA |
| **Descripción** | Valida que el actor tiene permiso `uma:equino:create` y relación ReBAC con el tenant |
| **Entrada** | Actor DID, recurso, acción |
| **Salida** | Allow/Deny decision |
| **Errores** | 403 INSUFFICIENT_PERMISSIONS |
| **SLA** | < 50ms |

---

#### **UC01.3: Validar Formato de Datos**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Valida formato de nombre, sexo, fecha nacimiento, capa, raza según reglas BR-UMA-XXX |
| **Entrada** | Request body |
| **Salida** | Datos validados o errores de validación |
| **Errores** | 400 VALIDATION_ERROR |
| **SLA** | < 5ms |

---

#### **UC01.4: Verificar Unicidad Global**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno, DB) |
| **Descripción** | Verifica que microchip y UELN no existen en otro equino |
| **Entrada** | Microchip, UELN |
| **Salida** | Único o duplicado |
| **Errores** | 409 DUPLICATE_RESOURCE |
| **SLA** | < 20ms |

---

#### **UC01.5: Detectar Duplicados (ML)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | ML Service |
| **Descripción** | Detecta duplicados probables por similitud (nombre + fecha + raza + sexo) |
| **Entrada** | Datos del equino |
| **Salida** | Score de similitud + equinos candidatos |
| **Errores** | 202 DUPLICATE_REVIEW_REQUIRED (si score > 0.85) |
| **SLA** | < 100ms |

---

#### **UC01.6: Generar DID Soberano**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI (resolver) |
| **Descripción** | Genera DID en formato `did:hayate:{uuid-v4}` con DID Document W3C |
| **Entrada** | — |
| **Salida** | DID + DID Document con claves Ed25519 + ML-DSA-65 |
| **Errores** | 500 DID_GENERATION_FAILED |
| **SLA** | < 50ms |

---

#### **UC01.7: Persistir Equino**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | HITO (validar propietario), PostgreSQL |
| **Descripción** | Persiste equino, identificadores, propietario en BD con transacción ACID |
| **Entrada** | Equino + Identificadores + Propietario |
| **Salida** | Equino persistido con ID |
| **Errores** | 500 INTERNAL_ERROR |
| **SLA** | < 50ms |

---

#### **UC01.8: Emitir Evento EquinoRegistrado**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Kafka |
| **Descripción** | Emite evento CloudEvents 1.0 en topic `uma.equinos` |
| **Entrada** | Equino creado |
| **Salida** | Evento publicado |
| **Errores** | Buffer local + retry + DLQ |
| **SLA** | < 20ms (asíncrono) |

---

#### **UC01.9: Sellar con PQC + LTV**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Calcula hash SHA-512, firma con Ed25519 + ML-DSA-65, obtiene timestamp RFC 3161, crea LTV Archive |
| **Entrada** | Evento |
| **Salida** | Evento sellado con firma PQC + LTV |
| **Errores** | Buffer + retry + DLQ |
| **SLA** | < 200ms |

---

#### **UC01.10: Notificar Éxito**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | NOTIFY |
| **Descripción** | Envía notificación de éxito al actor y propietario |
| **Entrada** | Equino creado, actor DID |
| **Salida** | Notificación enviada |
| **Errores** | Best effort, retry |
| **SLA** | < 500ms (asíncrono) |

---

### 6.3. Sub-Casos de Uso Extend (Opcionales)

#### **UC01.11: Verificar con SENASA**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | SENASA API |
| **Condición de Extensión** | Si el equino tiene microchip y SENASA está disponible |
| **Descripción** | Valida microchip contra base de datos oficial de SENASA |
| **Entrada** | Microchip |
| **Salida** | Válido/Inválido/Pendiente |
| **Errores** | Timeout → flag para verificación posterior |
| **SLA** | < 2000ms (con timeout) |

---

#### **UC01.12: Verificar con Stud Book**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | Stud Book API |
| **Condición de Extensión** | Si el equino tiene UELN y Stud Book está disponible |
| **Descripción** | Valida UELN y genealogía contra Stud Book oficial |
| **Entrada** | UELN |
| **Salida** | Válido/Inválido/Pendiente |
| **Errores** | Timeout → flag para verificación posterior |
| **SLA** | < 2000ms (con timeout) |

---

## 7. Relaciones entre Casos de Uso

### 7.1. Tipos de Relaciones

| Tipo | Notación UML | Descripción | Ejemplo en UC01 |
|------|--------------|-------------|-----------------|
| **Include** | `<<include>>` | Comportamiento obligatorio reutilizado | UC01 incluye UC01.1 a UC01.10 |
| **Extend** | `<<extend>>` | Comportamiento opcional que extiende | UC01.11 y UC01.12 extienden UC01 |
| **Generalization** | Triángulo vacío | Herencia entre actores o casos de uso | Coordinador, Rescatista, Veterinario generalizan Usuario Autorizado |

### 7.2. Matriz de Relaciones

| Caso de Uso | Include | Extend | Generalize |
|-------------|---------|--------|------------|
| **UC01 (Principal)** | UC01.1 a UC01.10 | UC01.11, UC01.12 | — |
| **UC01.1 (Auth)** | — | — | — |
| **UC01.2 (Permisos)** | — | — | — |
| **UC01.3 (Formato)** | — | — | — |
| **UC01.4 (Unicidad)** | — | — | — |
| **UC01.5 (Duplicados ML)** | — | — | — |
| **UC01.6 (DID)** | — | — | — |
| **UC01.7 (Persistir)** | — | — | — |
| **UC01.8 (Evento)** | — | — | — |
| **UC01.9 (PQC+LTV)** | — | — | — |
| **UC01.10 (Notificar)** | — | — | — |
| **UC01.11 (SENASA)** | — | UC01 | — |
| **UC01.12 (Stud Book)** | — | UC01 | — |

### 7.3. Diagrama de Relaciones

```plantuml
@startuml UC01_Relationships_Matrix
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz de Relaciones — UMA-01 (疾風)

rectangle "UC01: Registrar Equino Identificado" as UC01

rectangle "Include (Obligatorio)" as Include {
    rectangle "UC01.1: Validar Autenticación" as UC1
    rectangle "UC01.2: Validar Permisos" as UC2
    rectangle "UC01.3: Validar Formato" as UC3
    rectangle "UC01.4: Verificar Unicidad" as UC4
    rectangle "UC01.5: Detectar Duplicados ML" as UC5
    rectangle "UC01.6: Generar DID" as UC6
    rectangle "UC01.7: Persistir Equino" as UC7
    rectangle "UC01.8: Emitir Evento" as UC8
    rectangle "UC01.9: Sellar PQC+LTV" as UC9
    rectangle "UC01.10: Notificar Éxito" as UC10
}

rectangle "Extend (Opcional)" as Extend {
    rectangle "UC01.11: Verificar SENASA" as UC11
    rectangle "UC01.12: Verificar Stud Book" as UC12
}

UC01 ..> UC1 : <<include>>
UC01 ..> UC2 : <<include>>
UC01 ..> UC3 : <<include>>
UC01 ..> UC4 : <<include>>
UC01 ..> UC5 : <<include>>
UC01 ..> UC6 : <<include>>
UC01 ..> UC7 : <<include>>
UC01 ..> UC8 : <<include>>
UC01 ..> UC9 : <<include>>
UC01 ..> UC10 : <<include>>

UC11 .> UC01 : <<extend>>
UC12 .> UC01 : <<extend>>

note right of Include
  **10 sub-casos obligatorios:**
  Se ejecutan siempre que
  UC01 se ejecuta
end note

note right of Extend
  **2 sub-casos opcionales:**
  Se ejecutan solo si
  se cumplen condiciones
end note

@enduml
```

---

## 8. Matriz de Actores vs. Casos de Uso

### 8.1. Matriz Completa

| Actor \ Caso de Uso | UC01 | UC01.1 | UC01.2 | UC01.3 | UC01.4 | UC01.5 | UC01.6 | UC01.7 | UC01.8 | UC01.9 | UC01.10 | UC01.11 | UC01.12 |
|---------------------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|
| **Coordinador** | ✅ I | — | — | — | — | — | — | — | — | — | — | — | — |
| **Rescatista** | ✅ I | — | — | — | — | — | — | — | — | — | — | — | — |
| **Veterinario** | ✅ I | — | — | — | — | — | — | — | — | — | — | — | — |
| **SHUGO IAM** | — | ✅ S | ✅ S | — | — | — | — | — | — | — | — | — | — |
| **KIZUSHI** | — | — | — | — | — | — | ✅ S | — | ✅ S | ✅ S | — | — | — |
| **HITO** | — | — | — | — | — | — | — | ✅ S | — | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — |
| **SENASA** | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — |
| **Stud Books** | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S |
| **FEI** | — | — | — | — | — | — | — | — | — | — | — | — | — |

**Leyenda:** ✅ I = Actor Primario (Inicia), ✅ S = Actor Secundario (Asiste), — = No participa

### 8.2. Análisis de la Matriz

| Métrica | Valor |
|---------|-------|
| **Actores Primarios** | 3 (Coordinador, Rescatista, Veterinario) |
| **Actores Secundarios Internos** | 4 (SHUGO, KIZUSHI, HITO, NOTIFY) |
| **Actores Secundarios Externos** | 3 (SENASA, Stud Books, FEI) |
| **Total de Actores** | 10 |
| **Casos de Uso Include** | 10 |
| **Casos de Uso Extend** | 2 |
| **Total de Casos de Uso** | 13 (1 principal + 12 sub-casos) |
| **Complejidad de Interacción** | Alta (10 actores × 13 UCs) |

---

## 9. Escenarios de Uso

### 9.1. Escenario 1: Happy Path (Coordinador, Microchip + UELN)

**Actor:** Coordinador de Santuario  
**Contexto:** Equino rescatado con microchip y UELN verificables

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Coordinador navega a "Registrar Equino" | Formulario de 4 pasos |
| 2 | Ingresa nombre "Relámpago", sexo "Macho", raza "Criollo" | Validación OK |
| 3 | Ingresa microchip "032123456789012" y UELN "ARG001234567890" | Validación OK |
| 4 | Sistema verifica unicidad | Sin duplicados |
| 5 | Sistema verifica con SENASA | Microchip válido |
| 6 | Sistema verifica con Stud Book | UELN válido |
| 7 | Coordinador confirma propietario "Refugio Los Aromos" | Validación OK |
| 8 | Coordinador revisa resumen y confirma | — |
| 9 | Sistema genera DID `did:hayate:550e8400-...` | DID único |
| 10 | Sistema persiste equino + identificadores + propietario | Transacción ACID OK |
| 11 | Sistema emite evento EquinoRegistrado | Publicado en Kafka |
| 12 | Sistema sella evento con PQC + LTV en KIZUSHI | Sellado OK |
| 13 | Sistema notifica éxito a Coordinador | Email + push |
| 14 | Sistema retorna HTTP 201 con EquinoResponse | DID, ID, estado Activo |

**Resultado:** Equino "Relámpago" registrado con identidad digital soberana.

---

### 9.2. Escenario 2: Solo Microchip (sin UELN)

**Actor:** Rescatista  
**Contexto:** Equino rescatado con microchip pero sin UELN registrado

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Rescatista inicia registro offline (KIDŌ) | Formulario simplificado |
| 2 | Ingresa nombre "Esperanza", sexo "Hembra" | Validación OK |
| 3 | Ingresa microchip "076123456789012" | Validación OK |
| 4 | Sistema verifica unicidad | Sin duplicados |
| 5 | Sistema NO verifica con Stud Book (sin UELN) | Skip |
| 6 | Rescatista confirma propietario | Validación OK |
| 7 | Sistema genera DID y persiste | Éxito |
| 8 | Cuando hay conexión, sincroniza con SENASA | Verificación posterior |

**Resultado:** Equino registrado solo con microchip. UELN puede agregarse después vía UMA-04.

---

### 9.3. Escenario 3: Detección de Duplicado

**Actor:** Veterinario  
**Contexto:** Intenta registrar equino con microchip ya existente

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Veterinario ingresa microchip "032123456789012" | — |
| 2 | Sistema detecta duplicado exacto | Match encontrado |
| 3 | Sistema retorna HTTP 409 | `DUPLICATE_RESOURCE` |
| 4 | Sistema sugiere equino existente | "Relámpago" con DID `did:hayate:...` |
| 5 | Veterinario consulta equino existente | Perfil completo |

**Resultado:** No se duplica el registro. Veterinario consulta equino existente.

---

### 9.4. Escenario 4: SENASA Caído

**Actor:** Coordinador  
**Contexto:** SENASA API no responde durante registro

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Coordinador ingresa microchip válido | — |
| 2 | Sistema intenta verificar con SENASA | Timeout 2000ms |
| 3 | Circuit breaker se abre | SENASA marked as down |
| 4 | Sistema continúa con validación local | Microchip formato OK |
| 5 | Sistema flaggea para verificación posterior | `pending_senasa_verification` |
| 6 | Registro exitoso con flag | HTTP 201 |
| 7 | Job de reconciliación verifica después | SENASA recovery |

**Resultado:** Registro exitoso con verificación SENASA pendiente.

---

### 9.5. Escenario 5: KIZUSHI Caído

**Actor:** Coordinador  
**Contexto:** KIZUSHI no disponible durante sellado de evento

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Coordinador confirma registro | — |
| 2 | Sistema persiste equino en BD | Éxito |
| 3 | Sistema intenta sellar en KIZUSHI | Timeout 1000ms |
| 4 | Sistema bufferiza evento localmente | Máx 1000 eventos |
| 5 | Sistema retorna HTTP 202 Accepted | `EVENT_PENDING` |
| 6 | Retry con exponential backoff | 3 intentos |
| 7 | Si falla, envía a DLQ | Alerta a SRE |
| 8 | KIZUSHI recovery, procesa buffer | Sellado completado |

**Resultado:** Registro exitoso, evento sellado posteriormente.

---

## 10. Casos de Uso Relacionados (EPIC 01)

### 10.1. Mapa de Casos de Uso del EPIC 01

```plantuml
@startuml EPIC01_UC_Map
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Casos de Uso — EPIC 01 UMA (疾風)

package "🔴 MVP Crítico (12 UCs)" {
    usecase "UMA-01: Registrar\nEquino Identificado" as UC01
    usecase "UMA-02: Registrar\nEquino NN" as UC02
    usecase "UMA-03: Regularizar\nIdentidad" as UC03
    usecase "UMA-04: Gestionar\nIdentificadores" as UC04
    usecase "UMA-05: Detectar\nDuplicados" as UC05
    usecase "UMA-06: Registrar\nNacimiento" as UC06
    usecase "UMA-11: Gestionar\nGenealogía" as UC11
    usecase "UMA-14: Buscar\nEquinos" as UC14
    usecase "UMA-15: Consultar\nPerfil" as UC15
    usecase "UMA-17: Generar\nPasaporte Vida" as UC17
    usecase "UMA-18: Gestionar\nTransiciones" as UC18
    usecase "UMA-20: Gestionar\nLegal Hold" as UC20
}

package "🟡 Fase 2 (7 UCs)" {
    usecase "UMA-07: Importación\nMasiva" as UC07
    usecase "UMA-08: Gestionar\nReseña Gráfica" as UC08
    usecase "UMA-09: Gestionar\nNombres/Alias" as UC09
    usecase "UMA-10: Actualizar\nAtributos" as UC10
    usecase "UMA-12: Gestionar\nMultimedia" as UC12
    usecase "UMA-13: Gestionar\nDocumentos" as UC13
    usecase "UMA-16: Gestionar\nVisibilidad" as UC16
}

package "🟢 Fase 3 (1 UC)" {
    usecase "UMA-19: Archivar\nRestaurar" as UC19
}

UC01 --> UC04 : "Gestiona IDs"
UC01 --> UC05 : "Detecta duplicados"
UC01 --> UC17 : "Genera VC"
UC01 --> UC18 : "Transiciones"
UC02 --> UC03 : "Regulariza NN"
UC03 --> UC01 : "Convierte a identificado"
UC11 --> UC06 : "Genealogía de cría"
UC14 --> UC15 : "Búsqueda → Perfil"
UC18 --> UC20 : "Legal Hold"

note right of UC01
  **UC Fundacional:**
  Punto de entrada
  de todo el sistema
end note

@enduml
```

### 10.2. Relaciones con Otros UCs del EPIC

| UC Relacionado | Tipo de Relación | Descripción |
|----------------|------------------|-------------|
| **UMA-02** | Complementario | Registro de equinos sin identificación |
| **UMA-03** | Consecuente | Regularización de NN a identificado |
| **UMA-04** | Dependiente | Gestión posterior de identificadores |
| **UMA-05** | Include | Detección de duplicados (UC01.5) |
| **UMA-06** | Relacionado | Registro de nacimientos (genealogía) |
| **UMA-11** | Relacionado | Gestión de genealogía y DNA |
| **UMA-14** | Complementario | Búsqueda de equinos registrados |
| **UMA-15** | Complementario | Consulta de perfil integral |
| **UMA-17** | Consecuente | Generación de Pasaporte de Vida |
| **UMA-18** | Consecuente | Transiciones de estado vital |
| **UMA-20** | Relacionado | Legal Hold sobre equinos registrados |

---

## 11. Trazabilidad

### 11.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de Negocio** | REQ-001: Identidad única y verificable |
| **Stakeholder Need** | SN-001: Coordinadores necesitan registrar equinos |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino |
| **Business Rules** | BR-UMA-001 a BR-UMA-010 |
| **UC Registry** | UMA-01 en `04_Master_UC_Registry.md` |

### 11.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/equinos` en `06_API_Contract_OpenAPI.md` |
| **Eventos** | `EquinoRegistrado` en `07_Domain_Events_Contract.md` |
| **Entidades** | `Equino`, `Identificador`, `Propietario` en `01_EPIC_Domain_Model.md` |
| **Tests** | `UMA-01-T-*` en `13_Test_Strategy_and_Acceptance.md` |
| **Compliance** | GDPR Art. 5, 6, 25; Ley 25.326; ISO 11784 |
| **ADRs** | ADR-UMA-001 a ADR-UMA-007 |
| **Riesgos** | RISK-TECH-001, RISK-SEC-002, RISK-DEP-001 |
| **Flujos** | Sección 5 de `01_Requirements_Specification.md` |

### 11.3. Matriz de Trazabilidad

| Actor | UC01 | UC01.1 | UC01.2 | UC01.6 | UC01.9 | UC01.11 |
|-------|:----:|:------:|:------:|:------:|:------:|:-------:|
| **Coordinador** | I | — | — | — | — | — |
| **SHUGO IAM** | — | S | S | — | — | — |
| **KIZUSHI** | — | — | — | S | S | — |
| **SENASA** | — | — | — | — | — | S |

---

## 12. Consideraciones de Seguridad y Privacidad

### 12.1. Seguridad por Actor

| Actor | Autenticación | Autorización | Audit Trail |
|-------|---------------|--------------|-------------|
| **Coordinador** | OAuth 2.0 + MFA | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Rescatista** | OAuth 2.0 + MFA + Device Cert | RBAC (scope limitado) | KIZUSHI WORM + PQC |
| **Veterinario** | OAuth 2.0 + MFA + KYC | RBAC + ABAC | KIZUSHI WORM + PQC |
| **SHUGO IAM** | mTLS + JWT | Internal | Internal logs |
| **KIZUSHI** | mTLS + JWT | Internal | Self-audit |
| **SENASA** | API Key + OAuth 2.0 | API scope | External logs |

### 12.2. Privacidad por Actor

| Actor | Datos que Accede | Nivel de Privacidad | Consentimiento Requerido |
|-------|------------------|---------------------|--------------------------|
| **Coordinador** | Equinos del tenant | 🔵 Interno | ✅ Sí (propietario) |
| **Rescatista** | Equinos rescatados | 🟡 Confidencial | ✅ Sí (propietario) |
| **Veterinario** | Equinos atendidos | 🟠 Restringido | ✅ Sí (propietario) |
| **SHUGO IAM** | Actor metadata | 🔵 Interno | ✅ Sí (actor) |
| **KIZUSHI** | Eventos sellados | 🔴 Crítico | ✅ Sí (propietario) |
| **SENASA** | Microchip | 🟠 Restringido | ✅ Sí (propietario) |

### 12.3. Controles de Seguridad en el Diagrama

| Control | Implementación | UC Relacionado |
|---------|----------------|----------------|
| **Authentication** | OAuth 2.0 + MFA | UC01.1 |
| **Authorization** | RBAC + ABAC + ReBAC | UC01.2 |
| **Input Validation** | JSON Schema + BR-UMA-XXX | UC01.3 |
| **Uniqueness Check** | DB constraints + ML | UC01.4, UC01.5 |
| **Cryptographic Sealing** | PQC + LTV | UC01.9 |
| **Audit Trail** | KIZUSHI WORM | UC01.9 |
| **Rate Limiting** | Per tenant + endpoint | UC01 (global) |
| **Data Encryption** | AES-256-GCM at rest | UC01.7 |
| **TLS 1.3** | In transit | Todos |

---

## 13. ADRs del Diagrama

### 13.1. ADR-UCD-001: Generalización de Actores Primarios

- **Estado**: ✅ Accepted
- **Contexto:** Coordinador, Rescatista y Veterinario comparten el mismo objetivo (registrar equinos) pero con diferentes scopes y permisos.
- **Decisión:** Modelar "Usuario Autorizado" como actor generalizado, con los tres roles como especializaciones.
- **Consecuencias:**
  - ✅ Diagrama más limpio y mantenible
  - ✅ Permisos diferenciados por rol
  - ✅ Fácil agregar nuevos roles (ej: Criador)
  - ⚠️ Requiere lógica de scope en UC01.2
  - ⚠️ Puede complicar UX si los flujos son muy diferentes

### 13.2. ADR-UCD-002: Include vs. Extend para Validaciones Externas

- **Estado**: ✅ Accepted
- **Contexto:** SENASA y Stud Book son validaciones importantes pero no bloqueantes.
- **Decisión:** Modelar UC01.11 y UC01.12 como `<<extend>>` en lugar de `<<include>>`.
- **Consecuencias:**
  - ✅ UC01 no se bloquea si SENASA/Stud Book caen
  - ✅ Fallback claro (flag para verificación posterior)
  - ✅ Resiliencia del sistema
  - ⚠️ Posible registro de equinos con identificadores no verificados
  - ⚠️ Requiere job de reconciliación

### 13.3. ADR-UCD-003: KIZUSHI como Include, no como Extend

- **Estado**: ✅ Accepted
- **Contexto:** El sellado criptográfico es crítico para compliance legal.
- **Decisión:** Modelar UC01.9 (Sellar con PQC + LTV) como `<<include>>` obligatorio.
- **Consecuencias:**
  - ✅ Compliance legal garantizado
  - ✅ Audit trail inmutable
  - ⚠️ UC01 falla si KIZUSHI cae (mitigado con buffer + retry)
  - ⚠️ Latencia adicional (~200ms)

---

## 14. Riesgos Específicos del Diagrama

| ID | Riesgo | Prob | Impact | Score | Mitigación |
|----|--------|------|--------|-------|------------|
| **RISK-UCD-001** | Actor secundario externo (SENASA) cae frecuentemente | 4 | 3 | 12 | Fallback a flag + job de reconciliación |
| **RISK-UCD-002** | Generalización de actores oculta diferencias de UX | 3 | 3 | 9 | UX adaptativa por rol |
| **RISK-UCD-003** | KIZUSHI include bloquea UC01 si cae | 2 | 5 | 10 | Buffer local + retry + DLQ |
| **RISK-UCD-004** | Demasiados sub-casos de uso complejizan el diagrama | 3 | 2 | 6 | Documentación detallada en este doc |
| **RISK-UCD-005** | Actores secundarios no documentados correctamente | 2 | 3 | 6 | Review con owners de cada motor |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` | Requisitos que este diagrama visualiza |
| `03_Activity_Diagram.md` | Flujos internos del UC |
| `04_Initial_Domain_Model.md` | Entidades involucradas |
| `06_API_Contract_OpenAPI.md` | APIs expuestas |
| `07_Domain_Events_Contract.md` | Eventos emitidos |
| `08_SHUGO_Authorization_Matrix.md` | Permisos de actores |
| `13_Test_Strategy_and_Acceptance.md` | Tests de UC |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV para UC01.9 |
| `10_AI_Ethics_Standards.md` | Ética en UC01.5 (ML) |
| `11_Privacy_Framework.md` | Privacidad por actor |
| `Security_Threat_Model.md` | Amenazas STRIDE |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Use Case Model** | Cockburn | https://alistair.cockburn.us/ | Modelo de casos de uso |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | DID generation |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **UC Management** | Jira, Azure DevOps | Tracking de UCs |
| **Documentation** | Markdown, Git | Versionado |
| **Validation** | Custom scripts | Trazabilidad automática |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Use Case Diagram con 10 actores, 13 casos de uso (1 principal + 10 include + 2 extend), diagrama UML 2.5, descripciones detalladas, matriz de actores, escenarios, trazabilidad, seguridad/privacidad y 3 ADRs |

---

## 17. Anexos

- **Anexo A:** Diagrama UML en formato editable (PlantUML source)
- **Anexo B:** Matriz de Actores vs. Casos de Uso (CSV)
- **Anexo C:** Glosario de Términos UML
- **Anexo D:** Referencia UML 2.5 (https://www.omg.org/spec/UML/)
- **Anexo E:** Use Case Model de Cockburn (https://alistair.cockburn.us/)
- **Anexo F:** IEEE 830 Standard (https://en.wikipedia.org/wiki/IEEE_830)
- **Anexo G:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo H:** W3C DID Core Specification (https://www.w3.org/TR/did-core/)

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de caso de uso como mapa de interacción actor-sistema en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎭 Este documento contiene el diagrama de caso de uso del UC UMA-01. Acceso obligatorio para Product Owners, UX Designers, Business Analysts y Tech Leads.</i>
</div>