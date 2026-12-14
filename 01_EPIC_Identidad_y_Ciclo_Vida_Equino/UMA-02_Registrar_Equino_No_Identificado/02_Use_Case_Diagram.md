# 02_Use_Case_Diagram — Diagrama de Caso de Uso del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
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

Este **Use Case Diagram** define formalmente la **interacción entre los actores y el sistema UMA** para el caso de uso **UMA-02: Registrar Equino No Identificado (NN)**, siguiendo el estándar **UML 2.5** y el modelo de **Alistair Cockburn**. Documenta los **actores primarios y secundarios**, los **casos de uso relacionados** (include, extend, generalization), las **relaciones entre ellos** y los **escenarios de uso** que validan el diseño, con énfasis en las particularidades del registro offline-first, foto obligatoria, ubicación generalizada y deadline de regularización.

### 1.2. Propósito

1. **Visualizar** la interacción actor-sistema de forma estandarizada
2. **Definir boundaries** claros entre el sistema UMA y los actores externos
3. **Documentar relaciones** de inclusión, extensión y generalización
4. **Servir como contrato** entre negocio, UX y desarrollo
5. **Facilitar la trazabilidad** hacia requisitos, APIs y tests
6. **Identificar dependencias** con otros casos de uso del EPIC
7. **Validar alcance** del caso de uso UMA-02
8. **Servir de base** para los diagramas de actividad, secuencia y robustez

### 1.3. Alcance

Este documento cubre:

- ✅ **7 actores** (3 primarios, 4 secundarios internos) identificados y documentados
- ✅ **1 caso de uso principal** (UMA-02) con 13 sub-casos relacionados
- ✅ **Diagrama UML 2.5** completo en PlantUML
- ✅ **Relaciones** include, extend y generalization
- ✅ **Descripción detallada** de cada actor y caso de uso
- ✅ **Matriz de actores vs. casos de uso**
- ✅ **Escenarios de uso** (happy path + edge cases)
- ✅ **Casos de uso relacionados** del EPIC 01
- ✅ **Trazabilidad** hacia requisitos y otros documentos
- ✅ **Consideraciones de seguridad y privacidad**
- ✅ **7 ADRs** específicos del diagrama
- ✅ **5 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagrama de actividad (→ `03_Activity_Diagram.md`)
- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Casos de uso de otros EPICs

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente de requisitos**: este diagrama los visualiza |
| `01_EPIC_Domain_Model.md` (UMA-01) | **Complementa**: modelo de dominio compartido |
| `03_Activity_Diagram.md` | **Complementa**: flujos internos del UC |
| `04_Identifier_Standards.md` | **Complementa**: DID provisional |
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints relacionados |
| `07_Domain_Events_Contract.md` | **Emite**: evento EquinoNNCreado |
| `08_SHUGO_Authorization_Matrix.md` | **Valida**: permisos de actores |
| `10_Privacy_Retention_LegalHold.md` | **Aplica**: privacidad y retención |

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

| Nivel | Descripción | Aplicación en UMA-02 |
|-------|-------------|---------------------|
| **Sea Level (User Goal)** | Objetivo de usuario completo | ✅ Nivel principal de UMA-02 |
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
| **UCD9** | **Offline-First Awareness** | El diagrama refleja capacidades offline |
| **UCD10** | **Privacy by Design** | Privacidad integrada en los casos de uso |

### 2.4. Diferencias Clave con UMA-01

| Aspecto | UMA-01 (Identificado) | UMA-02 (NN) |
|---------|----------------------|-------------|
| **Actor principal** | Coordinador | Rescatista |
| **Dispositivo** | Web/Desktop | Mobile (prioritario) |
| **Conectividad** | Online | Offline-first (KIDŌ) |
| **Foto** | Opcional | **Obligatoria** |
| **Ubicación** | No aplica | **Obligatoria generalizada** |
| **Identificadores** | Microchip/UELN | Ninguno inicial |
| **DID** | Definitivo | Provisional |
| **Estado vital** | Activo | NN |
| **Deadline** | No aplica | 90 días |
| **Alertas** | No aplica | Escalonadas |
| **Denuncias** | No aplica | Opcional con Legal Hold |
| **Sub-casos include** | 10 | 13 |
| **Sub-casos extend** | 2 | 4 |

---

## 3. Actores del Sistema

### 3.1. Clasificación de Actores

| Categoría | Actores | Descripción |
|-----------|---------|-------------|
| **Primarios** | Rescatista, Coordinador de Santuario, Veterinario de Guardia | Inician el caso de uso para lograr un objetivo |
| **Secundarios (Internos)** | KIDŌ, KIZUSHI, SHUGO IAM, HITO, NOTIFY, HOUSHI, RESCUE, OMOTE | Sistemas internos que asisten al caso de uso |
| **Secundarios (Externos)** | Cámara del dispositivo, GPS del dispositivo | Hardware del dispositivo móvil |

### 3.2. Lista Completa de Actores

| ID | Actor | Tipo | Frecuencia | Criticidad |
|----|-------|------|------------|------------|
| **ACT-01** | Rescatista | Primario | Alta (diaria en campo) | 🔴 Crítica |
| **ACT-02** | Coordinador de Santuario | Primario | Media (semanal) | 🟠 Alta |
| **ACT-03** | Veterinario de Guardia | Primario | Baja (emergencias) | 🟡 Media |
| **ACT-04** | KIDŌ (Offline Engine) | Secundario Interno | Alta (por registro) | 🔴 Crítica |
| **ACT-05** | KIZUSHI (Audit + PQC) | Secundario Interno | Alta (por registro) | 🔴 Crítica |
| **ACT-06** | SHUGO IAM | Secundario Interno | Alta (por request) | 🔴 Crítica |
| **ACT-07** | HITO (Actores) | Secundario Interno | Media (por validación) | 🟠 Alta |
| **ACT-08** | NOTIFY (Alertas) | Secundario Interno | Media (por registro + alertas) | 🟠 Alta |
| **ACT-09** | HOUSHI (Legal) | Secundario Interno | Baja (si hay denuncia) | 🟡 Media |
| **ACT-10** | RESCUE (Operativos) | Secundario Interno | Baja (si hay operativo) | 🟡 Media |
| **ACT-11** | Cámara del Dispositivo | Secundario Externo | Alta (por registro) | 🔴 Crítica |
| **ACT-12** | GPS del Dispositivo | Secundario Externo | Media (por registro) | 🟠 Alta |

---

## 4. Diagrama de Caso de Uso UML

### 4.1. Diagrama Principal

```plantuml
@startuml UC02_Use_Case_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam actorBorderColor #1976D2
skinparam usecaseBorderColor #388E3C
skinparam packageBorderColor #F57C00

title Diagrama de Caso de Uso — UMA-02: Registrar Equino No Identificado (NN) (疾風)

left to right direction

' Actores Primarios
actor "Rescatista\n(campo)" as Resc #1976D2
actor "Coordinador\nSantuario" as Coord #1976D2
actor "Veterinario\nGuardia" as Vet #1976D2
actor "Usuario Autorizado\n(scope: rescue)" as UserAuth #1976D2

' Actores Secundarios Internos
actor "KIDŌ\n(Offline Engine)" as KIDO #757575
actor "KIZUSHI\n(Audit + PQC)" as KIZUSHI #757575
actor "SHUGO IAM\n(Auth + Authz)" as SHUGO #757575
actor "HITO\n(Actores)" as HITO #757575
actor "NOTIFY\n(Alertas)" as NOTIFY #757575
actor "HOUSHI\n(Legal)" as HOUSHI #757575
actor "RESCUE\n(Operativos)" as RESCUE #757575

' Actores Secundarios Externos (Hardware)
actor "Cámara\nDispositivo" as Camera #424242
actor "GPS\nDispositivo" as GPS #424242

' Sistema UMA
package "Sistema HAYATE\n(UMA Engine)" {
    usecase "UMA-02: Registrar\nEquino No Identificado" as UC02 #4CAF50
    
    usecase "Capturar Foto\nReseña Gráfica" as UC02_1
    usecase "Sanitizar EXIF\nde Foto" as UC02_2
    usecase "Generalizar\nUbicación" as UC02_3
    usecase "Validar Descripción\nFísica" as UC02_4
    usecase "Validar Equipo\nde Rescate" as UC02_5
    usecase "Generar DID\nProvisional" as UC02_6
    usecase "Generar Código\nde Caso NN" as UC02_7
    usecase "Calcular Deadline\nRegularización" as UC02_8
    usecase "Emitir Evento\nEquinoNNCreado" as UC02_9
    usecase "Sellar con\nPQC + LTV" as UC02_10
    usecase "Programar Alertas\nRegularización" as UC02_11
    usecase "Sincronizar Offline\n(KIDŌ)" as UC02_12
    usecase "Vincular Denuncia\n(Opcional)" as UC02_13
}

' Relaciones Actor -> UC Principal
Resc --> UC02 : "Inicia registro NN"
Coord --> UC02 : "Inicia registro NN"
Vet --> UC02 : "Inicia registro NN (emergencia)"

' Generalización de actores primarios
Resc -up-|> UserAuth
Coord -up-|> UserAuth
Vet -up-|> UserAuth
UserAuth --> UC02

' Relaciones UC Principal -> Sub-UCs (include)
UC02 ..> UC02_1 : <<include>>
UC02 ..> UC02_2 : <<include>>
UC02 ..> UC02_3 : <<include>>
UC02 ..> UC02_4 : <<include>>
UC02 ..> UC02_5 : <<include>>
UC02 ..> UC02_6 : <<include>>
UC02 ..> UC02_7 : <<include>>
UC02 ..> UC02_8 : <<include>>
UC02 ..> UC02_9 : <<include>>
UC02 ..> UC02_10 : <<include>>
UC02 ..> UC02_11 : <<include>>
UC02 ..> UC02_12 : <<include>>

' Relaciones UC Principal -> Sub-UCs opcionales (extend)
UC02_13 ..> UC02 : <<extend>>

' Relaciones Sub-UCs -> Actores Secundarios
UC02_1 --> Camera : "Captura foto"
UC02_3 --> GPS : "Obtiene ubicación"
UC02_6 --> KIZUSHI : "Publica DID provisional"
UC02_9 --> KIZUSHI : "Sella evento"
UC02_10 --> KIZUSHI : "Almacena en WORM"
UC02_11 --> NOTIFY : "Programa alertas"
UC02_12 --> KIDO : "Sync offline"
UC02_13 --> HOUSHI : "Vincula denuncia"
UC02_5 --> HITO : "Valida equipo"
UC02_4 --> SHUGO : "Valida permisos"

note right of UC02
  **Caso de Uso Principal:**
  - ID: UMA-02
  - Prioridad: Critica
  - Fase: MVP (Sprint 1-2)
  - Complejidad: Media-Alta
  - Offline-first: Sí
end note

note right of UC02_1
  **Foto Obligatoria:**
  - JPG/PNG, menor a 10MB
  - EXIF sanitizado
  - Almacenada en S3 WORM
  - Firma PQC + LTV
end note

note right of UC02_3
  **Ubicación Generalizada:**
  - Ciudad/Región
  - Nunca coordenadas exactas
  - Privacy by design
end note

note right of UC02_6
  **DID Provisional:**
  - Formato: did:hayate:nn:{uuid}
  - Se convierte en definitivo
  - al regularizar (UMA-03)
end note

note right of UC02_8
  **Deadline 90 días:**
  - Alertas: 30d, 7d, 0d, +7d
  - Escalamiento a SENASA
  - Según Ley 14.346
end note

note right of UC02_12
  **Offline-First (KIDŌ):**
  - Registro sin conectividad
  - SQLCipher local
  - CRDTs para sync
  - Sync automático
end note

@enduml
```

### 4.2. Diagrama de Relaciones Detallado

```plantuml
@startuml UC02_Relationships_Detail
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
left to right direction

title Relaciones Detalladas — UMA-02 (疾風)

package "Actores Primarios" {
    actor "Rescatista" as Resc
    actor "Coordinador" as Coord
    actor "Veterinario" as Vet
}

package "Usuario Autorizado (Generalización)" {
    actor "Usuario Autorizado\n(scope: rescue)" as UserAuth
}

package "Casos de Uso Include (Obligatorios)" {
    usecase "UC02.1: Capturar Foto" as UC1
    usecase "UC02.2: Sanitizar EXIF" as UC2
    usecase "UC02.3: Generalizar Ubicación" as UC3
    usecase "UC02.4: Validar Descripción" as UC4
    usecase "UC02.5: Validar Equipo" as UC5
    usecase "UC02.6: Generar DID Provisional" as UC6
    usecase "UC02.7: Generar Código NN" as UC7
    usecase "UC02.8: Calcular Deadline" as UC8
    usecase "UC02.9: Emitir Evento" as UC9
    usecase "UC02.10: Sellar PQC+LTV" as UC10
    usecase "UC02.11: Programar Alertas" as UC11
    usecase "UC02.12: Sincronizar Offline" as UC12
}

package "Casos de Uso Extend (Opcionales)" {
    usecase "UC02.13: Vincular Denuncia" as UC13
}

UserAuth --> Resc : <<generalize>>
UserAuth --> Coord : <<generalize>>
UserAuth --> Vet : <<generalize>>

UC1 ..> UC02_Main : <<include>>
UC2 ..> UC02_Main : <<include>>
UC3 ..> UC02_Main : <<include>>
UC4 ..> UC02_Main : <<include>>
UC5 ..> UC02_Main : <<include>>
UC6 ..> UC02_Main : <<include>>
UC7 ..> UC02_Main : <<include>>
UC8 ..> UC02_Main : <<include>>
UC9 ..> UC02_Main : <<include>>
UC10 ..> UC02_Main : <<include>>
UC11 ..> UC02_Main : <<include>>
UC12 ..> UC02_Main : <<include>>

UC13 .> UC02_Main : <<extend>>

note right of UC1
  **Obligatoria:**
  Sin foto no hay
  registro NN
end note

note right of UC3
  **Privacy:**
  Nunca coordenadas
  exactas
end note

note right of UC12
  **KIDŌ:**
  Offline-first
  con CRDTs
end note

note right of UC13
  **Opcional:**
  Solo si hay
  denuncia asociada
end note

@enduml
```

---

## 5. Descripción Detallada de Actores

### 5.1. Actores Primarios

#### **ACT-01: Rescatista**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Operador de campo que encuentra equinos sin identificación y los registra en el sistema |
| **Objetivo Principal** | Registrar equinos NN rápidamente en campo, incluso sin conectividad |
| **Frecuencia de Uso** | Alta (diaria en zonas de rescate) |
| **Nivel de Autoridad** | Medio: puede crear equinos NN con scope `rescue` |
| **Autenticación** | OAuth 2.0 + MFA + Device Certificate |
| **Permisos Requeridos** | `uma:equino:create` con scope `rescue` |
| **Dispositivos** | Mobile (Android rugged) prioritario |
| **Conectividad** | Offline-first (KIDŌ), sync cuando hay conexión |
| **Idioma** | es-AR (primario) |
| **Tech Literacy** | Media-Baja |
| **Pain Points** | Sin conectividad en campo, formularios en papel, pérdida de datos |
| **Relación con UC** | Actor principal en 70% de los registros NN |

**Escenario Típico:**
> "Pedro encuentra un caballo abandonado en zona rural sin señal. Abre la app de HAYATE en modo offline, toma foto con la cámara, ingresa descripción física, ubicación generalizada (ciudad), selecciona su equipo de rescate, y registra el equino NN. Cuando vuelve al santuario con WiFi, todo se sincroniza automáticamente."

---

#### **ACT-02: Coordinador de Santuario**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Responsable de la operación diaria del santuario, registra equinos que ingresan sin identificación |
| **Objetivo Principal** | Registrar equinos NN que ingresan al santuario sin documentación |
| **Frecuencia de Uso** | Media (semanal) |
| **Nivel de Autoridad** | Alto: puede crear equinos NN y gestionar regularización |
| **Autenticación** | OAuth 2.0 + MFA (TOTP o hardware) |
| **Permisos Requeridos** | `uma:equino:create` |
| **Dispositivos** | Web (desktop/tablet) |
| **Conectividad** | Online (requisito) |
| **Idioma** | es-AR (primario), en-US (secundario) |
| **Tech Literacy** | Media |
| **Pain Points** | Caos administrativo, falta de trazabilidad legal |
| **Relación con UC** | Actor principal en 25% de los registros NN |

**Escenario Típico:**
> "María recibe un caballo rescatado por la policía sin documentación. Abre HAYATE en su tablet, ingresa los datos del equino, sube fotos desde la galería, y registra el equino NN con código de caso `NN-2026-00142`. El sistema programa alertas de regularización automáticamente."

---

#### **ACT-03: Veterinario de Guardia**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Primario (Humano) |
| **Descripción** | Profesional clínico que registra equinos NN en situaciones de emergencia |
| **Objetivo Principal** | Registrar equinos NN en emergencias con condición crítica |
| **Frecuencia de Uso** | Baja (emergencias) |
| **Nivel de Autoridad** | Alto: puede crear equinos NN y disparar alertas de emergencia |
| **Autenticación** | OAuth 2.0 + MFA + Verificación KYC |
| **Permisos Requeridos** | `uma:equino:create` con scope `emergency` |
| **Dispositivos** | Tablet (clínica), Mobile (campo) |
| **Conectividad** | Online (pero con fallback offline) |
| **Idioma** | es-AR, en-US |
| **Tech Literacy** | Alta |
| **Pain Points** | Historiales clínicos fragmentados, falta de interoperabilidad |
| **Relación con UC** | Actor principal en 5% de los registros NN |

**Escenario Típico:**
> "El Dr. Carlos atiende un caballo en estado crítico traído por rescatistas. No tiene documentación. Abre HAYATE en su tablet, registra el equino NN con condición 'crítica', y el sistema dispara alertas de emergencia a RESCUE y NOTIFY automáticamente."

---

### 5.2. Actores Secundarios Internos

#### **ACT-04: KIDŌ (Offline Engine)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Habilitar registro offline-first con sync diferido |
| **Interacción con UC02** | Almacenamiento local + sync cuando hay conexión |
| **Protocolo** | CRDTs + SQLCipher |
| **SLA** | 100% disponibilidad offline |
| **Fallback** | Modo online si KIDŌ falla |
| **Criticalidad** | 🔴 Sin KIDŌ, no hay offline-first |

---

#### **ACT-05: KIZUSHI (Audit + PQC)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Audit trail inmutable, sellado criptográfico PQC + LTV, WORM storage |
| **Interacción con UC02** | Sellar evento EquinoNNCreado, publicar DID provisional |
| **Protocolo** | gRPC + REST |
| **SLA** | 99.99% disponibilidad, < 500ms latency |
| **Fallback** | Buffer local + retry + DLQ |
| **Criticalidad** | 🔴 Sin KIZUSHI, no hay compliance legal |

---

#### **ACT-06: SHUGO IAM**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Componentes** | KAGI (Auth), TORII (RBAC/ABAC), KIZUNA (ReBAC) |
| **Responsabilidad** | Autenticación, autorización y gestión de relaciones |
| **Interacción con UC02** | Validar autenticación y permisos |
| **Protocolo** | OIDC + SCIM 2.0 + GraphQL |
| **SLA** | 99.99% disponibilidad, < 50ms latency |
| **Fallback** | Token caching local |
| **Criticalidad** | 🔴 Sin SHUGO, el UC no puede ejecutarse |

---

#### **ACT-07: HITO (Actores)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Validación de equipo de rescate y actores humanos |
| **Interacción con UC02** | Validar que el equipo de rescate existe y está activo |
| **Protocolo** | REST + GraphQL |
| **SLA** | 99.9% disponibilidad, < 100ms latency |
| **Fallback** | Cache local de equipos frecuentes |
| **Criticalidad** | 🟠 Alta, pero con fallback |

---

#### **ACT-08: NOTIFY (Alertas)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Notificaciones multi-canal y alertas de regularización |
| **Interacción con UC02** | Programar alertas escalonadas (30d, 7d, 0d, +7d) |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99.5% delivery rate |
| **Fallback** | Best effort, retry con backoff |
| **Criticalidad** | 🟠 Alta para alertas, 🟢 Baja para notificaciones |

---

#### **ACT-09: HOUSHI (Legal)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Gestión de denuncias y Legal Hold |
| **Interacción con UC02** | Vincular denuncia opcional, activar Legal Hold |
| **Protocolo** | REST |
| **SLA** | 99% disponibilidad, < 2000ms latency |
| **Fallback** | Skip si falla (denuncia es opcional) |
| **Criticalidad** | 🟡 Media (solo si hay denuncia) |

---

#### **ACT-10: RESCUE (Operativos)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Sistema) |
| **Responsabilidad** | Gestión de operativos de rescate |
| **Interacción con UC02** | Crear ticket de emergencia si condición es crítica |
| **Protocolo** | Event-driven (Kafka) |
| **SLA** | 99% disponibilidad |
| **Fallback** | Best effort |
| **Criticalidad** | 🟡 Media (solo si condición crítica) |

---

### 5.3. Actores Secundarios Externos (Hardware)

#### **ACT-11: Cámara del Dispositivo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Hardware) |
| **Responsabilidad** | Capturar foto de reseña gráfica |
| **Interacción con UC02** | Proporcionar foto JPG/PNG < 10MB |
| **Protocolo** | Camera API (iOS/Android) |
| **SLA** | 100% disponibilidad (requisito del dispositivo) |
| **Fallback** | Descripción textual si cámara falla |
| **Criticalidad** | 🔴 Sin cámara, no hay foto obligatoria |

---

#### **ACT-12: GPS del Dispositivo**

| Atributo | Valor |
|----------|-------|
| **Tipo** | Actor Secundario (Hardware) |
| **Responsabilidad** | Proporcionar ubicación del hallazgo |
| **Interacción con UC02** | Proporcionar coordenadas (que se generalizan) |
| **Protocolo** | Location API (iOS/Android) |
| **SLA** | 95% disponibilidad |
| **Fallback** | Ingreso manual de ciudad/región |
| **Criticalidad** | 🟠 Alta, pero con fallback manual |

---

## 6. Descripción Detallada de Casos de Uso

### 6.1. Caso de Uso Principal: UMA-02

| Atributo | Valor |
|----------|-------|
| **ID** | UMA-02 |
| **Nombre** | Registrar Equino No Identificado (NN) |
| **Actor Principal** | Rescatista (generalizado: Usuario Autorizado con scope rescue) |
| **Actores Secundarios** | KIDŌ, KIZUSHI, SHUGO IAM, HITO, NOTIFY, HOUSHI, RESCUE, Cámara, GPS |
| **Descripción** | Permite registrar un equino sin identificadores verificables (sin microchip, sin UELN) en el sistema HAYATE, con foto obligatoria, ubicación generalizada, y deadline de regularización de 90 días |
| **Precondiciones** | Actor autenticado con MFA, permisos `uma:equino:create` con scope `rescue`, tenant activo, cámara disponible |
| **Postcondiciones (Éxito)** | Equino NN creado con DID provisional, código de caso, foto en S3 WORM, evento sellado con PQC + LTV, alertas programadas |
| **Postcondiciones (Fallo)** | Ningún dato persistido, error específico retornado, intento logueado |
| **Flujo Principal** | 51 pasos (ver `01_Requirements_Specification.md` sección 5.1) |
| **Flujos Alternativos** | 6 (offline, denuncia, condición crítica, idempotency, dry-run, múltiples fotos) |
| **Flujos de Excepción** | 19 (auth, permisos, foto, descripción, ubicación, equipo, código, DID, cuota, KIZUSHI, SHUGO, BD, payload, content-type, cross-tenant) |
| **Frecuencia** | Alta (40% de todos los registros) |
| **Complejidad** | Media-Alta |
| **Prioridad MVP** | 🔴 Crítica |
| **Fase** | Fase 1: Fundación (Sprint 1-2) |
| **Estimación** | 225 Story Points, 10 semanas |

---

### 6.2. Sub-Casos de Uso Include (Obligatorios)

#### **UC02.1: Capturar Foto Reseña Gráfica**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Cámara del Dispositivo |
| **Descripción** | Capturar al menos una foto del equino para identificación visual |
| **Entrada** | Foto JPG/PNG < 10MB |
| **Salida** | Foto almacenada en S3 WORM con hash SHA-512 |
| **Errores** | 400 si formato inválido, 413 si tamaño excede |
| **SLA** | < 500ms procesamiento |

---

#### **UC02.2: Sanitizar EXIF de Foto**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Eliminar metadatos EXIF de la foto para proteger privacidad |
| **Entrada** | Foto original con EXIF |
| **Salida** | Foto sin EXIF |
| **Errores** | 500 si sanitización falla |
| **SLA** | < 100ms |

---

#### **UC02.3: Generalizar Ubicación**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | GPS del Dispositivo |
| **Descripción** | Convertir coordenadas exactas en ciudad/región generalizada |
| **Entrada** | Coordenadas GPS (lat, lon) |
| **Salida** | Ciudad/Región (ej: "Buenos Aires, Argentina") |
| **Errores** | Fallback a ingreso manual si GPS falla |
| **SLA** | < 50ms |

---

#### **UC02.4: Validar Descripción Física**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Validar formato de descripción física estimada |
| **Entrada** | Sexo, edad aproximada, capa, señas particulares, condición |
| **Salida** | Descripción validada o errores |
| **Errores** | 400 si campos obligatorios faltan |
| **SLA** | < 10ms |

---

#### **UC02.5: Validar Equipo de Rescate**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | HITO |
| **Descripción** | Validar que el equipo de rescate existe y está activo |
| **Entrada** | equipo_rescate_id |
| **Salida** | Equipo válido o error |
| **Errores** | 400 si equipo no existe o está inactivo |
| **SLA** | < 100ms |

---

#### **UC02.6: Generar DID Provisional**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Generar DID provisional en formato `did:hayate:nn:{uuid-v4}` |
| **Entrada** | — |
| **Salida** | DID provisional + DID Document W3C |
| **Errores** | 500 si generación falla tras 3 retries |
| **SLA** | < 150ms |

---

#### **UC02.7: Generar Código de Caso NN**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Generar código único `NN-YYYY-NNNNN` |
| **Entrada** | Año actual |
| **Salida** | Código de caso único |
| **Errores** | 500 si hay colisión tras 3 retries |
| **SLA** | < 10ms |

---

#### **UC02.8: Calcular Deadline de Regularización**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | — (interno) |
| **Descripción** | Calcular deadline de 90 días desde registro |
| **Entrada** | Fecha de registro |
| **Salida** | Fecha de deadline |
| **Errores** | — |
| **SLA** | < 1ms |

---

#### **UC02.9: Emitir Evento EquinoNNCreado**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | Kafka |
| **Descripción** | Emitir evento CloudEvents 1.0 en topic `uma.equinos.nn` |
| **Entrada** | Datos del equino NN |
| **Salida** | Evento publicado |
| **Errores** | Buffer local + retry + DLQ |
| **SLA** | < 20ms (asíncrono) |

---

#### **UC02.10: Sellar con PQC + LTV**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIZUSHI |
| **Descripción** | Sellar evento con firma PQC (Ed25519 + ML-DSA-65) + LTV Archive |
| **Entrada** | Evento EquinoNNCreado |
| **Salida** | Evento sellado con ltv_archive_ref |
| **Errores** | Buffer + retry + DLQ |
| **SLA** | < 500ms |

---

#### **UC02.11: Programar Alertas de Regularización**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | NOTIFY |
| **Descripción** | Programar alertas escalonadas (30d, 7d, 0d, +7d) |
| **Entrada** | Deadline de regularización |
| **Salida** | Alertas programadas |
| **Errores** | Best effort, retry |
| **SLA** | < 500ms (asíncrono) |

---

#### **UC02.12: Sincronizar Offline (KIDŌ)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<include>>` (obligatorio) |
| **Actor Secundario** | KIDŌ |
| **Descripción** | Sincronizar datos registrados offline cuando hay conexión |
| **Entrada** | Datos locales en SQLCipher |
| **Salida** | Datos sincronizados con servidor |
| **Errores** | Reintentar automáticamente |
| **SLA** | Variable (depende de conectividad) |

---

### 6.3. Sub-Casos de Uso Extend (Opcionales)

#### **UC02.13: Vincular Denuncia (Opcional)**

| Atributo | Valor |
|----------|-------|
| **Tipo** | `<<extend>>` (opcional) |
| **Actor Secundario** | HOUSHI |
| **Condición de Extensión** | Si el rescatista indica que hay denuncia asociada |
| **Descripción** | Vincular número de denuncia HOUSHI al equino NN y activar Legal Hold |
| **Entrada** | Número de denuncia o datos para crear nueva |
| **Salida** | Denuncia vinculada + Legal Hold activado |
| **Errores** | Skip si HOUSHI falla |
| **SLA** | < 2000ms |

---

## 7. Relaciones entre Casos de Uso

### 7.1. Tipos de Relaciones

| Tipo | Notación UML | Descripción | Ejemplo en UC02 |
|------|--------------|-------------|-----------------|
| **Include** | `<<include>>` | Comportamiento obligatorio reutilizado | UC02 incluye UC02.1 a UC02.12 |
| **Extend** | `<<extend>>` | Comportamiento opcional que extiende | UC02.13 extiende UC02 |
| **Generalization** | Triángulo vacío | Herencia entre actores o casos de uso | Rescatista, Coordinador, Veterinario generalizan Usuario Autorizado |

### 7.2. Matriz de Relaciones

| Caso de Uso | Include | Extend | Generalize |
|-------------|---------|--------|------------|
| **UC02 (Principal)** | UC02.1 a UC02.12 | UC02.13 | — |
| **UC02.1 (Foto)** | — | — | — |
| **UC02.2 (EXIF)** | — | — | — |
| **UC02.3 (Ubicación)** | — | — | — |
| **UC02.4 (Descripción)** | — | — | — |
| **UC02.5 (Equipo)** | — | — | — |
| **UC02.6 (DID)** | — | — | — |
| **UC02.7 (Código)** | — | — | — |
| **UC02.8 (Deadline)** | — | — | — |
| **UC02.9 (Evento)** | — | — | — |
| **UC02.10 (Sellado)** | — | — | — |
| **UC02.11 (Alertas)** | — | — | — |
| **UC02.12 (Sync)** | — | — | — |
| **UC02.13 (Denuncia)** | — | UC02 | — |

### 7.3. Diagrama de Relaciones

```plantuml
@startuml UC02_Relationships_Matrix
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz de Relaciones — UMA-02 (疾風)

rectangle "UC02: Registrar Equino NN" as UC02

rectangle "Include (Obligatorio)" as Include {
    rectangle "UC02.1: Capturar Foto" as UC1
    rectangle "UC02.2: Sanitizar EXIF" as UC2
    rectangle "UC02.3: Generalizar Ubicación" as UC3
    rectangle "UC02.4: Validar Descripción" as UC4
    rectangle "UC02.5: Validar Equipo" as UC5
    rectangle "UC02.6: Generar DID Provisional" as UC6
    rectangle "UC02.7: Generar Código NN" as UC7
    rectangle "UC02.8: Calcular Deadline" as UC8
    rectangle "UC02.9: Emitir Evento" as UC9
    rectangle "UC02.10: Sellar PQC+LTV" as UC10
    rectangle "UC02.11: Programar Alertas" as UC11
    rectangle "UC02.12: Sincronizar Offline" as UC12
}

rectangle "Extend (Opcional)" as Extend {
    rectangle "UC02.13: Vincular Denuncia" as UC13
}

UC02 ..> UC1 : <<include>>
UC02 ..> UC2 : <<include>>
UC02 ..> UC3 : <<include>>
UC02 ..> UC4 : <<include>>
UC02 ..> UC5 : <<include>>
UC02 ..> UC6 : <<include>>
UC02 ..> UC7 : <<include>>
UC02 ..> UC8 : <<include>>
UC02 ..> UC9 : <<include>>
UC02 ..> UC10 : <<include>>
UC02 ..> UC11 : <<include>>
UC02 ..> UC12 : <<include>>

UC13 .> UC02 : <<extend>>

note right of Include
  **12 sub-casos obligatorios:**
  Se ejecutan siempre que
  UC02 se ejecuta
end note

note right of Extend
  **1 sub-caso opcional:**
  Se ejecuta solo si
  hay denuncia asociada
end note

@enduml
```

---

## 8. Matriz de Actores vs. Casos de Uso

### 8.1. Matriz Completa

| Actor \ Caso de Uso | UC02 | UC02.1 | UC02.2 | UC02.3 | UC02.4 | UC02.5 | UC02.6 | UC02.7 | UC02.8 | UC02.9 | UC02.10 | UC02.11 | UC02.12 | UC02.13 |
|---------------------|:----:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|:-------:|
| **Rescatista** | ✅ I | ✅ I | — | ✅ I | ✅ I | — | — | — | — | — | — | — | ✅ I | — |
| **Coordinador** | ✅ I | ✅ I | — | ✅ I | ✅ I | — | — | — | — | — | — | — | — | — |
| **Veterinario** | ✅ I | ✅ I | — | ✅ I | ✅ I | — | — | — | — | — | — | — | — | — |
| **KIDŌ** | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — |
| **KIZUSHI** | — | — | — | — | — | — | ✅ S | — | — | ✅ S | ✅ S | — | — | — |
| **SHUGO IAM** | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — |
| **HITO** | — | — | — | — | — | ✅ S | — | — | — | — | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — | — | — | ✅ S | — | — |
| **HOUSHI** | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S |
| **RESCUE** | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ S |
| **Cámara** | — | ✅ S | — | — | — | — | — | — | — | — | — | — | — | — |
| **GPS** | — | — | — | ✅ S | — | — | — | — | — | — | — | — | — | — |

**Leyenda:** ✅ I = Actor Primario (Inicia), ✅ S = Actor Secundario (Asiste), — = No participa

### 8.2. Análisis de la Matriz

| Métrica | Valor |
|---------|-------|
| **Actores Primarios** | 3 (Rescatista, Coordinador, Veterinario) |
| **Actores Secundarios Internos** | 7 (KIDŌ, KIZUSHI, SHUGO, HITO, NOTIFY, HOUSHI, RESCUE) |
| **Actores Secundarios Externos** | 2 (Cámara, GPS) |
| **Total de Actores** | 12 |
| **Casos de Uso Include** | 12 |
| **Casos de Uso Extend** | 1 |
| **Total de Casos de Uso** | 14 (1 principal + 13 sub-casos) |
| **Complejidad de Interacción** | Alta (12 actores × 14 UCs) |

---

## 9. Escenarios de Uso

### 9.1. Escenario 1: Happy Path (Rescatista en Campo con Conectividad)

**Actor:** Rescatista  
**Contexto:** Rescatista encuentra caballo abandonado en zona rural con conectividad

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Rescatista abre app HAYATE | Home screen con botón "Registro NN" |
| 2 | Rescatista inicia registro | Formulario de 4 pasos |
| 3 | Rescatista toma foto con cámara | Foto capturada y validada |
| 4 | Sistema sanitiza EXIF | Foto sin metadatos sensibles |
| 5 | Rescatista ingresa descripción física | Sexo: Desconocido, Edad: 3-5, Capa: Tordillo |
| 6 | Sistema obtiene ubicación GPS | Coordenadas: -34.6037, -58.3816 |
| 7 | Sistema generaliza ubicación | "Buenos Aires, Argentina" |
| 8 | Rescatista selecciona equipo de rescate | "Equipo Alpha - Zona Norte" |
| 9 | Sistema valida equipo con HITO | Equipo válido y activo |
| 10 | Rescatista indica condición | "Regular" |
| 11 | Rescatista confirma registro | — |
| 12 | Sistema genera DID provisional | `did:hayate:nn:550e8400-...` |
| 13 | Sistema genera código de caso | `NN-2026-00142` |
| 14 | Sistema calcula deadline | 2027-03-10 (90 días) |
| 15 | Sistema persiste equino NN | Transacción ACID exitosa |
| 16 | Sistema almacena foto en S3 WORM | Foto con hash SHA-512 |
| 17 | Sistema emite evento EquinoNNCreado | Publicado en Kafka |
| 18 | Sistema sella evento con PQC + LTV | Sellado en KIZUSHI |
| 19 | Sistema programa alertas | 30d, 7d, 0d, +7d |
| 20 | Sistema retorna HTTP 201 | Confirmación con DID y código |
| 21 | Rescatista recibe confirmación | QR code + DID provisional |

**Resultado:** Equino NN registrado con DID provisional, foto, ubicación generalizada, deadline de regularización.

---

### 9.2. Escenario 2: Registro Offline (KIDŌ)

**Actor:** Rescatista  
**Contexto:** Rescatista en zona sin conectividad

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Rescatista abre app HAYATE | Home screen con indicador "Offline" |
| 2 | Rescatista inicia registro NN | Formulario de 4 pasos |
| 3 | Rescatista toma foto con cámara | Foto capturada y validada |
| 4 | KIDŌ guarda datos localmente | SQLCipher encryption |
| 5 | KIDŌ genera DID provisional offline | `did:hayate:nn:550e8400-...` |
| 6 | KIDŌ genera código de caso local | `NN-2026-00143` |
| 7 | Rescatista completa registro | Todos los campos |
| 8 | KIDŌ confirma registro local | Confirmación offline |
| 9 | Rescatista vuelve al santuario | Conectividad disponible |
| 10 | KIDŌ sincroniza datos | Sync con servidor |
| 11 | Sistema valida unicidad | Sin conflictos |
| 12 | Sistema completa registro | Persistencia + evento + sellado |
| 13 | Rescatista recibe notificación | "Sync exitoso" |

**Resultado:** Equino NN registrado offline, sincronizado cuando hay conectividad.

---

### 9.3. Escenario 3: Con Denuncia Asociada

**Actor:** Rescatista  
**Contexto:** Rescatista encuentra caballo con signos de maltrato

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-11 | (Mismo que escenario 1) | — |
| 12 | Rescatista marca "Hay denuncia asociada" | Checkbox activado |
| 13 | Rescatista ingresa número de denuncia | `HOUSHI-2026-00789` |
| 14 | Sistema valida denuncia con HOUSHI | Denuncia válida |
| 15 | Sistema vincula denuncia al equino NN | Relación creada |
| 16 | Sistema activa Legal Hold automático | Datos bloqueados |
| 17 | Sistema notifica a HOUSHI | Notificación enviada |
| 18-21 | (Continúa flujo normal) | — |

**Resultado:** Equino NN registrado con denuncia vinculada y Legal Hold activado.

---

### 9.4. Escenario 4: Condición Crítica

**Actor:** Veterinario de Guardia  
**Contexto:** Caballo en estado crítico traído por rescatistas

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-11 | (Mismo que escenario 1) | — |
| 12 | Veterinario indica condición "Crítica" | Alerta de emergencia |
| 13 | Sistema dispara alerta a RESCUE | Ticket de emergencia creado |
| 14 | Sistema notifica a veterinario jefe | Push notification |
| 15 | Sistema prioriza registro | Bypass de validaciones no críticas |
| 16-21 | (Continúa flujo normal) | — |

**Resultado:** Equino NN registrado con prioridad de emergencia y alertas disparadas.

---

### 9.5. Escenario 5: Foto con EXIF Malicioso

**Actor:** Rescatista  
**Contexto:** Foto capturada contiene metadatos EXIF con ubicación exacta

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1-3 | (Mismo que escenario 1) | — |
| 4 | Sistema detecta EXIF con coordenadas | Alerta de privacidad |
| 5 | Sistema sanitiza EXIF automáticamente | Metadatos eliminados |
| 6 | Sistema loguea sanitización en KIZUSHI | Audit trail |
| 7-21 | (Continúa flujo normal) | — |

**Resultado:** Foto sanitizada, privacidad protegida, registro exitoso.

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
    rectangle "UMA-01: Registrar\nEquino Identificado" as UC01
    rectangle "UMA-02: Registrar\nEquino NN" as UC02
    rectangle "UMA-03: Regularizar\nIdentidad" as UC03
    rectangle "UMA-04: Gestionar\nIdentificadores" as UC04
    rectangle "UMA-05: Detectar\nDuplicados" as UC05
    rectangle "UMA-06: Registrar\nNacimiento" as UC06
    rectangle "UMA-11: Gestionar\nGenealogía" as UC11
    rectangle "UMA-14: Buscar\nEquinos" as UC14
    rectangle "UMA-15: Consultar\nPerfil" as UC15
    rectangle "UMA-17: Generar\nPasaporte Vida" as UC17
    rectangle "UMA-18: Gestionar\nTransiciones" as UC18
    rectangle "UMA-20: Gestionar\nLegal Hold" as UC20
}

package "🟡 Fase 2 (7 UCs)" {
    rectangle "UMA-07: Importación\nMasiva" as UC07
    rectangle "UMA-08: Reseña\nGráfica" as UC08
    rectangle "UMA-09: Nombres\nAlias" as UC09
    rectangle "UMA-10: Actualizar\nAtributos" as UC10
    rectangle "UMA-12: Multimedia\nDocumentos" as UC12
    rectangle "UMA-13: Documentos\nPropiedad" as UC13
    rectangle "UMA-16: Visibilidad\nPrivacidad" as UC16
}

package "🟢 Fase 3 (1 UC)" {
    rectangle "UMA-19: Archivar\nRestaurar" as UC19
}

UC02 --> UC03 : "Regulariza NN\na identificado"
UC02 --> UC04 : "Agrega identificadores\nposteriormente"
UC02 --> UC05 : "Detecta duplicados\nNN"
UC02 --> UC08 : "Actualiza reseña\ngráfica"
UC02 --> UC10 : "Actualiza atributos"
UC02 --> UC12 : "Agrega multimedia"
UC02 --> UC14 : "Busca equinos NN"
UC02 --> UC15 : "Consulta perfil NN"
UC02 --> UC17 : "Genera Pasaporte\ntras regularizar"
UC02 --> UC18 : "Transiciona de NN\na Activo"
UC02 --> UC20 : "Legal Hold si hay\ndenuncia"

note right of UC02
  **UC Complementario:**
  UC02 es la puerta de
  entrada para el 40%
  de equinos en santuarios
  de rescate
end note

@enduml
```

### 10.2. Relaciones con Otros UCs del EPIC

| UC Relacionado | Tipo de Relación | Descripción |
|----------------|------------------|-------------|
| **UMA-01** | Complementario | Registro alternativo (identificado vs NN) |
| **UMA-03** | Consecuente | Regularización de NN a identificado |
| **UMA-04** | Dependiente | Gestión posterior de identificadores |
| **UMA-05** | Dependiente | Detección de duplicados NN |
| **UMA-06** | Relacionado | Registro de nacimientos (genealogía) |
| **UMA-08** | Dependiente | Actualización de reseña gráfica |
| **UMA-10** | Dependiente | Actualización de atributos |
| **UMA-11** | Relacionado | Gestión de genealogía y DNA |
| **UMA-12** | Dependiente | Gestión de multimedia y documentos |
| **UMA-14** | Complementario | Búsqueda de equinos registrados |
| **UMA-15** | Complementario | Consulta de perfil integral |
| **UMA-17** | Consecuente | Generación de Pasaporte de Vida tras regularizar |
| **UMA-18** | Consecuente | Transiciones de estado vital (NN → Activo) |
| **UMA-20** | Relacionado | Legal Hold si hay denuncia asociada |

---

## 11. Trazabilidad

### 11.1. Trazabilidad hacia Atrás (Backward)

| Elemento | Origen |
|----------|--------|
| **Requisito de negocio** | REQ-001: Identidad única y verificable para cada equino |
| **Stakeholder need** | SN-002: Rescatistas necesitan registrar equinos sin identificación |
| **Product Vision** | PV-01: Digitalizar ciclo de vida equino |
| **Business Rules** | BR-UMA-008, BR-UMA-012, BR-UMA-034, BR-UMA-036, BR-UMA-040 |
| **UC ID** | UMA-02 (en `04_Master_UC_Registry.md`) |

### 11.2. Trazabilidad hacia Adelante (Forward)

| Elemento | Destino |
|----------|---------|
| **APIs** | `POST /v1/equinos/nn` (en `06_API_Contract_OpenAPI.md`) |
| **Eventos** | `EquinoNNCreado` (en `07_Domain_Events_Contract.md`) |
| **Entidades** | `Equino` (estado NN), `FotoReseña`, `UbicacionGeneralizada` (en `01_EPIC_Domain_Model.md`) |
| **Tests** | `UMA-02-T-*` (en `13_Test_Strategy_and_Acceptance.md`) |
| **Compliance** | GDPR Art. 5, 6, 25; Ley 25.326; Ley 14.346; SENASA Res. 211/2019 |
| **ADRs** | ADR-UMA-02-001 a ADR-UMA-02-007 |
| **Riesgos** | RISK-UMA02-001 a RISK-UMA02-010 |

### 11.3. Matriz de Trazabilidad

| Actor | UC02 | UC02.1 | UC02.2 | UC02.3 | UC02.6 | UC02.9 | UC02.10 | UC02.12 | UC02.13 |
|-------|:----:|:------:|:------:|:------:|:------:|:------:|:-------:|:-------:|:-------:|
| **Rescatista** | I | I | — | I | — | — | — | I | — |
| **Coordinador** | I | I | — | I | — | — | — | — | — |
| **Veterinario** | I | I | — | I | — | — | — | — | — |
| **KIDŌ** | — | — | — | — | — | — | — | S | — |
| **KIZUSHI** | — | — | — | — | S | S | S | — | — |
| **SHUGO IAM** | — | — | — | — | — | — | — | — | — |
| **HITO** | — | — | — | — | — | — | — | — | — |
| **NOTIFY** | — | — | — | — | — | — | — | — | — |
| **HOUSHI** | — | — | — | — | — | — | — | — | S |
| **RESCUE** | — | — | — | — | — | — | — | — | S |
| **Cámara** | — | S | — | — | — | — | — | — | — |
| **GPS** | — | — | — | S | — | — | — | — | — |

---

## 12. Consideraciones de Seguridad y Privacidad

### 12.1. Seguridad por Actor

| Actor | Autenticación | Autorización | Audit Trail |
|-------|---------------|--------------|-------------|
| **Rescatista** | OAuth 2.0 + MFA + Device Cert | RBAC + ABAC + ReBAC | KIZUSHI WORM + PQC |
| **Coordinador** | OAuth 2.0 + MFA | RBAC + ABAC | KIZUSHI WORM + PQC |
| **Veterinario** | OAuth 2.0 + MFA + KYC | RBAC + ABAC | KIZUSHI WORM + PQC |
| **KIDŌ** | Device Certificate | Internal | Internal logs |
| **KIZUSHI** | mTLS + JWT | Internal | Self-audit |
| **SHUGO IAM** | mTLS + JWT | Internal | Internal logs |
| **HITO** | mTLS + JWT | Internal | Internal logs |
| **NOTIFY** | mTLS + JWT | Internal | Internal logs |
| **HOUSHI** | mTLS + JWT | Internal | Internal logs |
| **RESCUE** | mTLS + JWT | Internal | Internal logs |
| **Cámara** | Device API | Internal | Internal logs |
| **GPS** | Device API | Internal | Internal logs |

### 12.2. Privacidad por Actor

| Actor | Datos que Accede | Nivel de Privacidad | Consentimiento Requerido |
|-------|------------------|---------------------|--------------------------|
| **Rescatista** | Equino NN, foto, ubicación generalizada | 🟡 Confidencial | ✅ Sí (propietario) |
| **Coordinador** | Equino NN, foto, ubicación generalizada | 🟡 Confidencial | ✅ Sí (propietario) |
| **Veterinario** | Equino NN, foto, ubicación generalizada | 🟡 Confidencial | ✅ Sí (propietario) |
| **KIDŌ** | Datos locales cifrados | 🔴 Crítico | ✅ Sí (propietario) |
| **KIZUSHI** | Eventos sellados | 🔴 Crítico | ✅ Sí (propietario) |
| **SHUGO IAM** | Actor metadata | 🟡 Confidencial | ✅ Sí (actor) |
| **HITO** | Equipo de rescate | 🟡 Confidencial | ✅ Sí (equipo) |
| **NOTIFY** | Alertas de regularización | 🟡 Confidencial | ✅ Sí (actor) |
| **HOUSHI** | Denuncia asociada | 🔴 Crítico | ✅ Sí (denunciante) |
| **RESCUE** | Ticket de emergencia | 🟡 Confidencial | ✅ Sí (rescatista) |
| **Cámara** | Foto con EXIF | 🟠 Restringido | ✅ Sí (propietario) |
| **GPS** | Coordenadas exactas | 🟠 Restringido | ✅ Sí (propietario) |

### 12.3. Controles de Seguridad en el Diagrama

| Control | Implementación | UC Relacionado |
|---------|----------------|----------------|
| **Autenticación** | OAuth 2.0 + MFA | UC02 (general) |
| **Autorización** | RBAC + ABAC + ReBAC | UC02 (general) |
| **EXIF Sanitization** | Automática | UC02.2 |
| **Location Generalization** | Automática | UC02.3 |
| **Photo Integrity** | Hash SHA-512 + PQC | UC02.1 |
| **Audit Trail** | KIZUSHI WORM | UC02.10 |
| **Rate Limiting** | Per tenant + endpoint | UC02 (general) |
| **Data Encryption** | AES-256-GCM at rest | UC02 (general) |
| **TLS 1.3** | In transit | Todos |
| **Secret Management** | KMS + HSM | UC02 (general) |
| **Offline Security** | SQLCipher + Device Cert | UC02.12 |
| **Legal Hold** | Automático si hay denuncia | UC02.13 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-UCD-001: Rescatista como Actor Principal (sobre Coordinador)

- **Estado**: ✅ Accepted
- **Contexto:** El 70% de los registros NN son hechos por rescatistas en campo, no por coordinadores en oficina.
- **Decisión:** Modelar Rescatista como actor principal, con Coordinador y Veterinario como actores secundarios.
- **Consecuencias:**
  - ✅ UX optimizada para rescatistas (mobile-first, offline-first)
  - ✅ Mejor adopción en campo
  - ✅ Reduce fricción en registro
  - ⚠️ Coordinadores pueden sentir UX menos optimizada
  - ⚠️ Requiere training de rescatistas
  - ⚠️ Dispositivos rugged más costosos

### 13.2. ADR-UCD-002: Foto Obligatoria con EXIF Sanitization Automática

- **Estado**: ✅ Accepted
- **Contexto:** Los equinos NN no tienen identificadores oficiales; la foto es la principal forma de identificación visual.
- **Decisión:** Hacer la foto obligatoria y sanitizar EXIF automáticamente para proteger privacidad.
- **Consecuencias:**
  - ✅ Identificación visual confiable
  - ✅ Privacidad protegida (sin ubicación exacta)
  - ✅ Cumplimiento de privacy by design
  - ⚠️ Requiere cámara en dispositivo
  - ⚠️ Overhead de procesamiento de EXIF
  - ⚠️ Posible resistencia de rescatistas

### 13.3. ADR-UCD-003: Ubicación Generalizada Automáticamente

- **Estado**: ✅ Accepted
- **Contexto:** La ubicación exacta del hallazgo puede poner en riesgo al equino (cazadores, traficantes) y al denunciante.
- **Decisión:** Generalizar automáticamente a ciudad/región, nunca almacenar coordenadas exactas.
- **Consecuencias:**
  - ✅ Seguridad del equino protegida
  - ✅ Privacidad del denunciante protegida
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Menor precisión para investigaciones
  - ⚠️ Requiere algoritmo de generalización
  - ⚠️ Posible frustración de rescatistas

### 13.4. ADR-UCD-004: Deadline de Regularización con Alertas Escalonadas

- **Estado**: ✅ Accepted
- **Contexto:** La Ley 14.346 y SENASA requieren identificación de equinos; los NN deben regularizarse en plazo razonable.
- **Decisión:** Establecer deadline de 90 días con alertas escalonadas (30d, 7d, 0d, +7d) y escalamiento a autoridades.
- **Consecuencias:**
  - ✅ Cumplimiento regulatorio
  - ✅ Presión para regularización
  - ✅ Trazabilidad de incumplimientos
  - ⚠️ Posible sobrecarga de alertas
  - ⚠️ Requiere scheduler confiable
  - ⚠️ Escalamiento a autoridades puede ser sensible

### 13.5. ADR-UCD-005: Offline-First con KIDŌ para Rescatistas

- **Estado**: ✅ Accepted
- **Contexto:** Los rescatistas operan en zonas rurales sin conectividad; necesitan registrar equinos NN inmediatamente.
- **Decisión:** Implementar registro offline-first con KIDŌ, sync diferido cuando hay conexión.
- **Consecuencias:**
  - ✅ Operación continua sin conectividad
  - ✅ Datos protegidos localmente (SQLCipher)
  - ✅ Sync automático cuando hay conexión
  - ⚠️ Complejidad de resolución de conflictos (CRDTs)
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Requiere KIDŌ engine

### 13.6. ADR-UCD-006: DID Provisional con Prefijo "nn"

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

### 13.7. ADR-UCD-007: Vinculación Opcional con Denuncias HOUSHI

- **Estado**: ✅ Accepted
- **Contexto:** Algunos equinos NN vienen de operativos de rescate con denuncias de maltrato asociadas.
- **Decisión:** Hacer la vinculación con denuncias opcional, pero activar Legal Hold automático si se vincula.
- **Consecuencias:**
  - ✅ Trazabilidad legal completa
  - ✅ Protección de evidencia
  - ✅ Integración con HOUSHI
  - ⚠️ Complejidad de integración
  - ⚠️ Legal Hold puede bloquear operaciones
  - ⚠️ Requiere coordinación con HOUSHI

---

## 14. Riesgos Específicos del Diagrama

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-UCD-001** | Rescatistas no toman foto de calidad | 4 | 3 | 12 | Guía de encuadre + validación de calidad | UX Lead |
| **RISK-UCD-002** | EXIF sanitization falla y filtra ubicación | 2 | 5 | 10 | Doble validación + testing exhaustivo | Security Engineer |
| **RISK-UCD-003** | Generalización de ubicación demasiado agresiva | 3 | 3 | 9 | Algoritmo configurable + review manual | Product Owner |
| **RISK-UCD-004** | Deadline de regularización no se respeta | 4 | 4 | 16 | Alertas escalonadas + escalamiento a SENASA | Product Owner |
| **RISK-UCD-005** | Sync offline falla y se pierden datos | 2 | 5 | 10 | CRDTs + local backup + retry logic | KIDŌ Lead |
| **RISK-UCD-006** | Código de caso NN tiene colisiones | 2 | 4 | 8 | Secuencia distribuida + validación | DBA Lead |
| **RISK-UCD-007** | Rescatistas resisten MFA hardware | 3 | 3 | 9 | Fallback a TOTP + training | Security Lead |
| **RISK-UCD-008** | Foto obligatoria bloquea registros en campo | 3 | 4 | 12 | Fallback a descripción textual + foto posterior | Product Owner |
| **RISK-UCD-009** | Legal Hold activa bloquea operaciones legítimas | 2 | 4 | 8 | Review manual + SLA de resolución | Legal Counsel |
| **RISK-UCD-010** | CRDTs no resuelven conflictos correctamente | 3 | 4 | 12 | Testing exhaustivo + fallback a manual | KIDŌ Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_Requirements_Specification.md` | Requisitos que este diagrama visualiza |
| `01_EPIC_Domain_Model.md` | Modelo de dominio (entidades y VOs) |
| `02_Equine_Lifecycle_State_Model.md` | Estado NN en máquina de estados |
| `03_Business_Rules_Catalog.md` | Reglas de negocio aplicadas |
| `04_Identifier_Standards.md` | DID provisional |
| `05_Data_Dictionary.md` | Estructura de datos |
| `06_API_Contract_OpenAPI.md` | APIs expuestas |
| `07_Domain_Events_Contract.md` | Evento EquinoNNCreado |
| `08_SHUGO_Authorization_Matrix.md` | Permisos de actores |
| `09_NFR_and_Performance_Targets.md` | SLAs y targets |
| `10_Privacy_Retention_LegalHold.md` | Privacidad y retención |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Testing de UC |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV para sellado |
| `10_AI_Ethics_Standards.md` | Ética en ML de duplicados |
| `11_Privacy_Framework.md` | Privacidad y consentimiento |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Use Case Model** | Cockburn | https://alistair.cockburn.us/ | Modelo de casos de uso |
| **IEEE 830** | IEEE | https://en.wikipedia.org/wiki/IEEE_830 | SRS |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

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
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Use Case Diagram con 12 actores, 14 casos de uso (1 principal + 12 include + 1 extend), diagrama UML 2.5, descripciones detalladas, matriz de actores, escenarios, casos de uso relacionados, trazabilidad, seguridad/privacidad y 7 ADRs |

---

## 17. Anexos

- **Anexo A:** Diagrama UML en PlantUML (source code)
- **Anexo B:** Matriz de Actores vs. Casos de Uso (CSV)
- **Anexo C:** Glosario de Términos UML
- **Anexo D:** Referencia UML 2.5 (https://www.omg.org/spec/UML/)
- **Anexo E:** Use Case Model de Cockburn (https://alistair.cockburn.us/)
- **Anexo F:** IEEE 830 Standard (https://en.wikipedia.org/wiki/IEEE_830)
- **Anexo G:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo H:** W3C DID Core Specification (https://www.w3.org/TR/did-core/)
- **Anexo I:** Ley 14.346 (Bienestar Animal Argentina)
- **Anexo J:** SENASA Resolución 211/2019
- **Anexo K:** GDPR Full Text (https://gdpr.eu/)
- **Anexo L:** WCAG 2.1 Guidelines (https://www.w3.org/TR/WCAG21/)

---

<div align="center">
<i>馬 — "Caballo" — El diagrama de caso de uso como mapa de interacción para el registro de equinos NN en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎭 Este documento contiene el diagrama de caso de uso del UC UMA-02. Acceso obligatorio para Product Owners, UX Designers, Business Analysts y Tech Leads.</i>
</div>