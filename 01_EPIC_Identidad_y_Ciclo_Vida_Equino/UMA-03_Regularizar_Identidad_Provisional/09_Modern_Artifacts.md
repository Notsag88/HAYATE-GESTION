# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-03: Regularizar Identidad Provisional

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-03 — Regularizar Identidad Provisional  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Product Owners, Business Analysts, UX Designers, Legal Counsel, DPOs y auditores de arquitectura  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping, ISO/IEC/IEEE 29148, Ley 14.346, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC03](#8-event-storming-del-uc03)
- [9. User Journey Map](#9-user-journey-map)
- [10. Domain Storytelling](#10-domain-storytelling)
- [11. Example Mapping](#11-example-mapping)
- [12. Impact Mapping](#12-impact-mapping)
- [13. Data Flow Diagram](#13-data-flow-diagram)
- [14. Matriz de Artefactos vs. Requisitos](#14-matriz-de-artefactos-vs-requisitos)
- [15. Trazabilidad](#15-trazabilidad)
- [16. ADRs de Artefactos Modernos](#16-adrs-de-artefactos-modernos)
- [17. Riesgos Específicos](#17-riesgos-específicos)
- [18. Referencias Cruzadas](#18-referencias-cruzadas)
- [19. Historial de Cambios](#19-historial-de-cambios)
- [20. Anexos](#20-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Modern Artifacts** documento complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-03: Regularizar Identidad Provisional**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema, con énfasis en las particularidades críticas de este UC:

- **Migración atómica de identidad**: De DID provisional (`did:hayate:nn:{uuid}`) a DID definitivo (`did:hayate:{uuid}`).
- **Transición de estado vital**: De `NN` a `Activo`.
- **Validación regulatoria obligatoria**: Integración con SENASA (microchip) y Stud Books (UELN).
- **Resolución de Legal Hold**: Validación con HOUSHI para denuncias archivadas.
- **Cancelación de alertas escalonadas**: Gestión automática de alertas de regularización.
- **Notificaciones a stakeholders regulatorios**: Comunicación automática con SENASA y Stud Books.
- **Cumplimiento normativo**: Ley 14.346 (Bienestar Animal), SENASA Res. 211/2019, GDPR Art. 25.

### 1.2. Propósito

1. **Visualizar arquitectura** a múltiples niveles de abstracción (C4 Model) con foco en integraciones regulatorias.
2. **Descubrir eventos de dominio** y flujos de negocio complejos (Event Storming).
3. **Mapear experiencia de usuario** para coordinadores, veterinarios y propietarios (User Journey).
4. **Contar historias de dominio** con lenguaje ubicuo (Domain Storytelling).
5. **Ejemplificar reglas de negocio** regulatorias y de migración (Example Mapping).
6. **Alinear objetivos de negocio y compliance** con funcionalidades (Impact Mapping).
7. **Documentar flujo de datos** sensibles y regulatorios (Data Flow).
8. **Facilitar comunicación** entre negocio, desarrollo, legal y compliance.
9. **Servir como herramienta** de descubrimiento y validación.
10. **Complementar diagramas UML** tradicionales con perspectivas modernas.

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code)
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots regulatorios
- ✅ **User Journey Map** con 3 personas (Coordinador, Veterinario, Propietario) y sus flujos de regularización
- ✅ **Domain Storytelling** con 6 historias de dominio específicas de UC03
- ✅ **Example Mapping** con 8 ejemplos de reglas de negocio regulatorias y de migración
- ✅ **Impact Mapping** con objetivos, actores, impactos y entregables
- ✅ **Data Flow Diagram** con flujos de datos críticos incluyendo validaciones externas
- ✅ **Matriz de artefactos** vs. requisitos
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **7 ADRs** específicos de artefactos modernos
- ✅ **5 riesgos** específicos
- ✅ **Referencias cruzadas** completas

### 1.4. No Alcance

- ❌ Diagramas UML tradicionales (→ documentos 02-08)
- ❌ Implementación de código (→ repositorio)
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`)
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-03) | **Fuente**: 90 RFs + 70 RNFs |
| `02_Use_Case_Diagram.md` (UMA-03) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-03) | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-03) | **Complementa**: modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-03) | **Complementa**: máquina de estados |
| `06_Robustness_Diagram.md` (UMA-03) | **Complementa**: componentes BCE |
| `07_Sequence_Diagram.md` (UMA-03) | **Complementa**: interacciones |
| `08_Final_Class_Design.md` (UMA-03) | **Complementa**: diseño de clases |

---

## 2. Metodologías y Estándares Aplicados

### 2.1. C4 Model (Simon Brown)

**Niveles de abstracción:**

| Nivel | Nombre | Audiencia | Propósito |
|-------|--------|-----------|-----------|
| **Level 1** | System Context | Todos los stakeholders | Visión general del sistema y actores externos regulatorios |
| **Level 2** | Container | Arquitectos, DevOps | Tecnologías y contenedores (incluyendo servicios regulatorios) |
| **Level 3** | Component | Desarrolladores | Componentes internos del UMA Engine y Regulatory Services |
| **Level 4** | Code | Desarrolladores | Código fuente (opcional) |

### 2.2. Event Storming (Alberto Brandolini)

**Elementos:**

| Elemento | Color | Descripción |
|----------|-------|-------------|
| **Command** | Azul | Acción iniciada por usuario/sistema |
| **Domain Event** | Naranja | Algo que ocurrió en el dominio |
| **Aggregate** | Amarillo | Grupo de entidades relacionadas |
| **Policy** | Lila | Regla de negocio que responde a eventos |
| **Read Model** | Verde | Vista de datos para tomar decisiones |
| **External System** | Rosa | Sistema externo (SENASA, Stud Book, HOUSHI) |
| **Hotspot** | Rojo | Problema o pregunta abierta |
| **Actor** | Stick figure | Quien ejecuta el command |

### 2.3. User Journey Mapping

**Fases:**

1. **Awareness**: Usuario toma conciencia de la necesidad de regularizar (deadline approaching).
2. **Consideration**: Usuario evalúa opciones y reúne documentación (microchip, UELN).
3. **Decision**: Usuario decide iniciar la regularización en el sistema.
4. **Action**: Usuario ejecuta la acción de regularización (validaciones, migración).
5. **Post-Action**: Usuario recibe confirmación y next steps (Pasaporte de Vida).

### 2.4. Domain Storytelling

**Elementos:**

| Elemento | Símbolo | Descripción |
|----------|---------|-------------|
| **Actor** | Stick figure | Participante en la historia |
| **Activity** | Flecha con verbo | Acción realizada |
| **Work Object** | Rectángulo | Objeto manipulado |
| **System** | Rectángulo con borde grueso | Sistema involucrado |

### 2.5. Example Mapping

**Estructura:**

| Elemento | Color | Descripción |
|----------|-------|-------------|
| **Rule** | Azul | Regla de negocio |
| **Example** | Verde | Ejemplo concreto |
| **Question** | Rojo | Pregunta abierta |
| **Task** | Amarillo | Tarea de implementación |

### 2.6. Impact Mapping

**Niveles:**

1. **Why**: Objetivo de negocio y compliance.
2. **Who**: Actores que pueden ayudar/obstaculizar.
3. **How**: Impactos en comportamiento de actores.
4. **What**: Entregables que generan esos impactos.

### 2.7. Data Flow Diagram (DFD)

**Elementos:**

| Elemento | Símbolo | Descripción |
|----------|---------|-------------|
| **Process** | Círculo | Transformación de datos |
| **Data Store** | Rectángulo abierto | Almacenamiento de datos |
| **External Entity** | Rectángulo | Fuente/destino externo (SENASA, Stud Book) |
| **Data Flow** | Flecha | Movimiento de datos |

---

## 3. Principios de Artefactos Modernos

### 3.1. Los 12 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **MA1** | **Multiple Perspectives** | Diferentes artefactos para diferentes audiencias | C4 levels, Journey maps |
| **MA2** | **Progressive Disclosure** | De lo general a lo específico | C4 Level 1 → 4 |
| **MA3** | **Ubiquitous Language** | Mismo lenguaje en todos los artefactos | Domain Storytelling |
| **MA4** | **Collaborative Discovery** | Artefactos creados con stakeholders | Event Storming workshops |
| **MA5** | **Living Documentation** | Artefactos actualizados con el código | Code-level C4 diagrams |
| **MA6** | **Visual First** | Diagramas sobre texto cuando es posible | Todos los artefactos visuales |
| **MA7** | **Traceability** | Cada artefacto trazable a requisitos | Matrices de trazabilidad |
| **MA8** | **Testability** | Artefactos verificables con tests | Example Mapping → BDD tests |
| **MA9** | **Business Alignment** | Artefactos alineados con objetivos de negocio | Impact Mapping |
| **MA10** | **User-Centric** | Artefactos centrados en el usuario | User Journey Maps |
| **MA11** | **Regulatory Compliance by Design** | Cumplimiento normativo integrado desde el diseño | C4, Event Storming, Data Flow |
| **MA12** | **Atomic Identity Migration** | Migración de DID modelada como operación atómica | Event Storming, Domain Storytelling |

### 3.2. Comparación: UML Tradicional vs. Artefactos Modernos

| Aspecto | UML Tradicional | Artefactos Modernos |
|---------|----------------|---------------------|
| **Audiencia** | Desarrolladores | Todos los stakeholders (incluyendo Legal y Compliance) |
| **Nivel de abstracción** | Fijo (clases, secuencia) | Múltiple (C4 4 levels) |
| **Descubrimiento** | Análisis previo | Colaborativo (Event Storming) |
| **Lenguaje** | Técnico | Ubicuo (Domain Storytelling) |
| **Ejemplos** | Casos de uso abstractos | Ejemplos concretos (Example Mapping) |
| **Negocio** | Implícito | Explícito (Impact Mapping) |
| **Usuario** | Actor genérico | Journey completo (User Journey) |
| **Datos** | Modelo relacional | Flujo de datos (DFD) |
| **Mantenimiento** | Manual | Living documentation |
| **Colaboración** | Individual | Workshop grupal |
| **Regulatory** | No considerado explícitamente | Compliance by Design explícito |
| **Identity Migration** | No modelado | Atomic Migration explícito |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```plantuml
@startuml UC03_C4_Context
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title C4 Level 1: System Context - UC03

Person(coordinador, "Coordinador de Santuario", "Regulariza equinos NN antes del deadline")
Person(veterinario, "Veterinario", "Regulariza equinos atendidos en clinica")
Person(propietario, "Propietario", "Regulariza sus propios equinos NN")

System_Ext(senasa, "SENASA", "Validacion oficial de microchips y notificacion de regularizacion")
System_Ext(studbook, "Stud Books", "Validacion oficial de UELN y notificacion de regularizacion")
System_Ext(houshi, "HOUSHI", "Sistema de denuncias y resolucion de Legal Hold")
System_Ext(fei, "FEI", "Federacion Ecuestre Internacional (consultas)")

System(hayate, "HAYATE\n(Motor UMA + Regulatory Services)", "Sistema de Gestion Equina Premium con regularizacion atomica")

Rel(coordinador, hayate, "Inicia regularizacion", "Web/Mobile")
Rel(veterinario, hayate, "Inicia regularizacion", "Clinica")
Rel(propietario, hayate, "Inicia regularizacion", "Portal")

Rel(hayate, senasa, "Valida microchip / Notifica regularizacion")
Rel(hayate, studbook, "Valida UELN / Notifica regularizacion")
Rel(hayate, houshi, "Valida resolucion de denuncia / Resuelve Legal Hold")
Rel(hayate, fei, "Consulta identificaciones")

note right of hayate
  **Motor UMA + Regulatory Services:**
  - Migracion atomica de DID
  - Transicion de estado vital
  - Validacion regulatoria (SENASA/Stud Book)
  - Resolucion de Legal Hold
  - Cancelacion de alertas
  - Notificaciones a stakeholders
end note

@enduml
```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Coordinador de Santuario** | Person | Usuario primario que gestiona operaciones diarias | Iniciar regularización de equinos NN antes del deadline |
| **Veterinario** | Person | Profesional clínico que atiende equinos | Regularizar equinos atendidos en clínica |
| **Propietario** | Person | Dueño legal del equino | Regularizar sus propios equinos NN |
| **SENASA** | External System | Servicio Nacional de Sanidad y Calidad Agroalimentaria | Validar microchips, recibir notificaciones de regularización |
| **Stud Books** | External System | Registros genealógicos oficiales | Validar UELN, recibir notificaciones de regularización |
| **HOUSHI** | External System | Sistema de denuncias y expedientes judiciales | Validar resolución de denuncias, resolver Legal Hold |
| **FEI** | External System | Fédération Équestre Internationale | Consultar identificaciones |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium con motor UMA + Regulatory Services | Gestionar migración de identidad, transición de estado, validación regulatoria, resolución de Legal Hold, cancelación de alertas, notificaciones |

### 4.3. Relaciones y Flujos

| Origen | Destino | Relación | Frecuencia | Protocolo |
|--------|---------|----------|------------|-----------|
| **Coordinador** | HAYATE | Inicia regularización | Media (semanal) | HTTPS + Web/Mobile |
| **Veterinario** | HAYATE | Inicia regularización | Baja (por atención) | HTTPS + Web/Tablet |
| **Propietario** | HAYATE | Inicia regularización | Baja (una vez por equino) | HTTPS + Web |
| **HAYATE** | SENASA | Valida microchip, notifica regularización | Por regularización | REST API |
| **HAYATE** | Stud Books | Valida UELN, notifica regularización | Por regularización | REST API |
| **HAYATE** | HOUSHI | Valida resolución de denuncia, resuelve Legal Hold | Por regularización (si aplica) | REST API |
| **HAYATE** | FEI | Consulta identificaciones | Opcional | REST API |

### 4.4. Límites del Sistema

**Incluido en HAYATE (Motor UMA + Regulatory Services):**
- Validación de existencia y estado NN del equino
- Validación de deadline de regularización (90 días)
- Validación de Legal Hold con HOUSHI
- Validación de formato de identificadores (microchip/UELN)
- Verificación de unicidad de identificadores
- Validación regulatoria con SENASA/Stud Book (con fallback graceful)
- Migración atómica de DID provisional a definitivo
- Transición de estado vital de NN a Activo
- Cancelación de alertas de regularización pendientes
- Resolución de Legal Hold si la denuncia fue archivada
- Persistencia en BD con transacción ACID compleja
- Emisión de eventos de dominio (EquinoRegularizado, DIDMigrado, etc.)
- Sellado criptográfico de eventos con PQC + LTV
- Notificación a stakeholders (propietario, coordinador, SENASA, Stud Book, OMOTE)

**Excluido de HAYATE (otros motores/sistemas):**
- Creación de equino NN (→ **UMA-02**)
- Gestión posterior de identificadores (→ **UMA-04**)
- Detección de duplicados (→ **UMA-05**)
- Registro de nacimientos (→ **UMA-06**)
- Genealogía avanzada (→ **UMA-11**)
- Pasaporte de Vida (VC completo) (→ **UMA-17**)
- Transiciones de estado posteriores (→ **UMA-18**)
- Legal Hold management (→ **UMA-20**)
- Notificaciones (→ **NOTIFY**)
- Portal público (→ **OMOTE**)
- Gestión de denuncias (→ **HOUSHI**)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```plantuml
@startuml UC03_C4_Containers
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title C4 Level 2: Containers - UC03

Person(coordinador, "Coordinador de Santuario")
Person(veterinario, "Veterinario")
Person(propietario, "Propietario")

System_Boundary(hayate, "HAYATE System") {
    Container(webapp, "Web Application", "React, TypeScript", "Interfaz web para regularizacion")
    Container(mobileapp, "Mobile Application", "React Native", "App para regularizacion en campo")
    Container(api, "API Gateway", "NestJS, TypeScript", "REST API para regularizacion")
    Container(uma, "UMA Engine", "Node.js, TypeScript", "Motor de identidad equina con foco en regularizacion")
    Container(regulatory, "Regulatory Services", "Node.js, TypeScript", "Validacion con SENASA/Stud Book/HOUSHI")
    Container(shugo, "SHUGO IAM", "Go, OAuth 2.0", "Autenticacion y autorizacion")
    Container(kizushi, "KIZUSHI", "Rust, gRPC", "Audit trail con PQC + LTV, DID Resolver")
    Container(hito, "HITO", "Node.js, TypeScript", "Gestion de actores humanos y propietarios")
    Container(notify, "NOTIFY", "Node.js, TypeScript", "Notificaciones y cancelacion de alertas")
    Container(houshi, "HOUSHI", "Node.js, TypeScript", "Gestion de denuncias y Legal Hold")
    Container(omote, "OMOTE", "Node.js, TypeScript", "Portal publico y actualizacion de perfiles")
    ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+", "Base de datos principal con RLS")
    ContainerDb(redis, "Redis", "Redis 7+", "Cache y sesiones")
    ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+", "Event streaming")
    ContainerDb(s3, "S3 WORM", "AWS S3", "Almacenamiento inmutable de documentos")
}

System_Ext(senasa, "SENASA API")
System_Ext(studbook, "Stud Book API")

Rel(coordinador, webapp, "HTTPS")
Rel(veterinario, webapp, "HTTPS")
Rel(propietario, webapp, "HTTPS")
Rel(coordinador, mobileapp, "HTTPS + BLE")
Rel(webapp, api, "HTTPS")
Rel(mobileapp, api, "HTTPS")
Rel(api, uma, "gRPC")
Rel(uma, regulatory, "gRPC")
Rel(uma, shugo, "HTTPS")
Rel(uma, kizushi, "gRPC")
Rel(uma, hito, "HTTPS")
Rel(uma, notify, "Kafka")
Rel(uma, houshi, "HTTPS")
Rel(uma, omote, "HTTPS")
Rel(regulatory, senasa, "HTTPS")
Rel(regulatory, studbook, "HTTPS")
Rel(uma, postgres, "SQL")
Rel(uma, redis, "Redis Protocol")
Rel(uma, kafka, "Kafka Protocol")
Rel(uma, s3, "HTTPS")

note right of uma
  **UMA Engine:**
  - RegularizationCoordinator
  - DIDMigrator
  - StateTransitionManager
  - AlertCanceller
  - LegalHoldResolver
end note

note right of regulatory
  **Regulatory Services:**
  - SENASA Validator
  - StudBook Validator
  - HOUSHI Validator
  - Circuit Breakers
end note

@enduml
```

### 5.2. Descripción de Contenedores

| Contenedor | Tecnología | Responsabilidad | SLA |
|------------|-----------|-----------------|-----|
| **Web Application** | React, TypeScript, Next.js | Interfaz web para coordinadores, veterinarios y propietarios | 99.9% uptime |
| **Mobile Application** | React Native | App para regularización en campo | 99.5% uptime |
| **API Gateway** | NestJS, TypeScript, Kong | REST API, rate limiting, auth | 99.99% uptime |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de regularización | 99.99% uptime |
| **Regulatory Services** | Node.js, TypeScript | Validación con SENASA, Stud Book, HOUSHI | 99.9% uptime |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable, DID Resolver, sellado criptográfico | 99.99% uptime |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos y propietarios | 99.9% uptime |
| **NOTIFY** | Node.js, TypeScript | Notificaciones y cancelación de alertas | 99.5% uptime |
| **HOUSHI** | Node.js, TypeScript | Gestión de denuncias y Legal Hold | 99.5% uptime |
| **OMOTE** | Node.js, TypeScript | Portal público y actualización de perfiles | 99.5% uptime |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID con RLS | 99.99% uptime |
| **Redis** | Redis 7+ | Cache, sesiones, rate limiting | 99.9% uptime |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de documentos | 99.999999999% durability |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos |
|--------|---------|-----------|------------|-------|
| **Web App** | API Gateway | HTTPS | Por request | JSON |
| **Mobile App** | API Gateway | HTTPS | Por request | JSON |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf |
| **UMA Engine** | Regulatory Services | gRPC | Por request | Protobuf |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf |
| **UMA Engine** | HITO | HTTPS | Por request | JSON |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents |
| **UMA Engine** | HOUSHI | HTTPS | Por request | JSON |
| **UMA Engine** | OMOTE | HTTPS | Por request | JSON |
| **Regulatory Services** | SENASA API | HTTPS | Por validación | JSON |
| **Regulatory Services** | Stud Book API | HTTPS | Por validación | JSON |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON |
| **UMA Engine** | S3 WORM | HTTPS | Por documento | Binary |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine

```plantuml
@startuml UC03_C4_Components
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 3: Components - UMA Engine + Regulatory Services

Container_Boundary(uma, "UMA Engine") {
    Component(regcoord, "Regularization\nCoordinator", "TypeScript", "Orquesta el flujo de regularizacion")
    Component(authval, "Authentication\nValidator", "TypeScript", "Valida tokens JWT con SHUGO")
    Component(authzval, "Authorization\nValidator", "TypeScript", "Valida permisos RBAC/ABAC/ReBAC")
    Component(ownerval, "Owner\nValidator", "TypeScript", "Valida propiedad del equino con HITO")
    Component(equinoval, "Equino\nValidator", "TypeScript", "Valida existencia y estado NN")
    Component(deadlineval, "Deadline\nValidator", "TypeScript", "Valida deadline de regularizacion")
    Component(legalholdval, "Legal Hold\nValidator", "TypeScript", "Valida Legal Hold con HOUSHI")
    Component(idval, "Identifier\nValidator", "TypeScript", "Valida formato de identificadores")
    Component(uniqcheck, "Uniqueness\nChecker", "TypeScript", "Verifica unicidad de identificadores")
    Component(didmig, "DID\nMigrator", "TypeScript", "Migra DID provisional a definitivo")
    Component(statemgr, "State Transition\nManager", "TypeScript", "Actualiza estado vital NN -> Activo")
    Component(alertcancel, "Alert\nCanceller", "TypeScript", "Cancela alertas de regularizacion")
    Component(legalholdres, "Legal Hold\nResolver", "TypeScript", "Resuelve Legal Hold si aplica")
    Component(persistmgr, "Persistence\nManager", "TypeScript", "Persiste datos en PostgreSQL")
    Component(eventpub, "Event\nPublisher", "TypeScript", "Publica eventos en Kafka")
    Component(sealmgr, "Sealing\nManager", "TypeScript", "Sella eventos con PQC + LTV")
    Component(stakeholdernotif, "Stakeholder\nNotifier", "TypeScript", "Notifica a stakeholders")

    Component(equino, "Equino\nAggregate", "TypeScript", "Aggregate Root del dominio")
    Component(identif, "Identificador\nEntity", "TypeScript", "Entity de identificadores")
    Component(historial, "HistorialEstados\nEntity", "TypeScript", "Entity de historial")
    Component(alerta, "AlertaRegularizacion\nEntity", "TypeScript", "Entity de alertas")
    Component(denuncia, "DenunciaAsociada\nEntity", "TypeScript", "Entity de denuncias")
    Component(didmigent, "DIDMigracion\nEntity", "TypeScript", "Entity de migracion DID")

    Component(didprov, "DIDProvisional\nVO", "TypeScript", "VO DID provisional")
    Component(diddef, "DIDDefinitivo\nVO", "TypeScript", "VO DID definitivo")
    Component(transest, "TransicionEstado\nVO", "TypeScript", "VO transicion de estado")
    Component(firma, "FirmaHibrida\nVO", "TypeScript", "VO firma PQC")
}

Container_Boundary(regulatory, "Regulatory Services") {
    Component(regval, "Regulatory\nValidator", "TypeScript", "Valida con SENASA/Stud Book")
    Component(senasaclient, "SENASA\nClient", "TypeScript", "Cliente HTTP para SENASA")
    Component(studbookclient, "StudBook\nClient", "TypeScript", "Cliente HTTP para Stud Book")
    Component(houshiclient, "HOUSHI\nClient", "TypeScript", "Cliente HTTP para HOUSHI")
}

Container(api, "API Gateway", "NestJS")
Container(shugo, "SHUGO IAM", "Go")
Container(kizushi, "KIZUSHI", "Rust")
Container(hito, "HITO", "Node.js")
Container(notify, "NOTIFY", "Node.js")
Container(houshi, "HOUSHI", "Node.js")
Container(omote, "OMOTE", "Node.js")
ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+")
ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+")
ContainerDb(s3, "S3 WORM", "AWS S3")
System_Ext(senasa, "SENASA API")
System_Ext(studbook, "Stud Book API")

Rel(api, regcoord, "regularizarEquinoNN(command)")
Rel(regcoord, authval, "validateToken(token)")
Rel(regcoord, authzval, "checkPermission(claims)")
Rel(regcoord, ownerval, "validateOwner(actorDID)")
Rel(regcoord, equinoval, "validateEquinoNN(equinoNNId)")
Rel(regcoord, deadlineval, "validateDeadline(equinoNN)")
Rel(regcoord, legalholdval, "validateLegalHold(equinoNN)")
Rel(regcoord, idval, "validateIdentifiers(identifiers)")
Rel(regcoord, uniqcheck, "checkUniqueness(identifiers)")
Rel(regcoord, regval, "validateRegulatorily(identifiers)")
Rel(regcoord, didmig, "migrateDID(equinoNN)")
Rel(regcoord, statemgr, "updateState(equinoNN, identifiers)")
Rel(regcoord, alertcancel, "cancelAlerts(equinoNNId)")
Rel(regcoord, legalholdres, "resolveLegalHold(equinoNN)")
Rel(regcoord, persistmgr, "persistData(equinoNN, identifiers)")
Rel(regcoord, eventpub, "publishEvents(equinoNN)")
Rel(regcoord, sealmgr, "sealEvents(events)")
Rel(regcoord, stakeholdernotif, "notifyStakeholders(equinoNN, identifiers)")

Rel(authval, shugo, "introspectToken(token)")
Rel(authzval, shugo, "evaluatePolicies(claims)")
Rel(ownerval, hito, "validateOwner(actorDID)")
Rel(legalholdval, houshiclient, "validateDenuncia(denunciaId)")
Rel(regval, senasaclient, "validateMicrochip(microchip)")
Rel(regval, studbookclient, "validateUELN(ueln)")
Rel(didmig, kizushi, "publishDIDDocument(didDefinitivo)")
Rel(persistmgr, postgres, "INSERT/UPDATE")
Rel(eventpub, kafka, "publish(topic, event)")
Rel(sealmgr, kizushi, "sealEvent(event)")
Rel(sealmgr, s3, "storeInWORM(archive)")
Rel(stakeholdernotif, notify, "notifyOwner/Coordinator")
Rel(stakeholdernotif, senasaclient, "notifyRegularization(microchip)")
Rel(stakeholdernotif, studbookclient, "notifyRegularization(ueln)")
Rel(stakeholdernotif, omote, "updatePublicProfile(equinoNN)")
Rel(legalholdres, houshiclient, "validateDenunciaArchived(denunciaId)")
Rel(legalholdres, houshiclient, "notifyResolution(equinoNNId)")
Rel(alertcancel, notify, "cancelAlerts(alertas)")

Rel(senasaclient, senasa, "REST API")
Rel(studbookclient, studbook, "REST API")
Rel(houshiclient, houshi, "REST API")

@enduml
```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA |
|------------|-----------------|--------------|-----|
| **Regularization Coordinator** | Orquestar flujo completo de regularización | Todos los demás componentes | < 3000ms total |
| **Authentication Validator** | Validar autenticación con SHUGO | SHUGO IAM | < 50ms |
| **Authorization Validator** | Validar permisos RBAC/ABAC/ReBAC | SHUGO IAM | < 50ms |
| **Owner Validator** | Validar propiedad del equino con HITO | HITO | < 100ms |
| **Equino Validator** | Validar existencia y estado NN del equino | PostgreSQL | < 30ms |
| **Deadline Validator** | Validar que deadline NO ha vencido | — | < 5ms |
| **Legal Hold Validator** | Validar Legal Hold con HOUSHI | HOUSHI | < 2000ms |
| **Identifier Validator** | Validar formato de identificadores | — | < 10ms |
| **Uniqueness Checker** | Verificar unicidad de identificadores | PostgreSQL | < 20ms |
| **Regulatory Validator** | Validar con SENASA/Stud Book | SENASA, Stud Book | < 2000ms |
| **DID Migrator** | Migrar DID provisional a definitivo | KIZUSHI, DID Resolver | < 150ms |
| **State Transition Manager** | Actualizar estado vital NN → Activo | — | < 10ms |
| **Alert Canceller** | Cancelar alertas de regularización | NOTIFY | < 200ms |
| **Legal Hold Resolver** | Resolver Legal Hold si aplica | HOUSHI | < 2000ms |
| **Persistence Manager** | Persistir datos en PostgreSQL con ACID | PostgreSQL | < 80ms |
| **Event Publisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms |
| **Sealing Manager** | Sellar eventos con PQC + LTV | KIZUSHI, S3 | < 500ms |
| **Stakeholder Notifier** | Notificar a stakeholders | NOTIFY, SENASA, Stud Book, OMOTE | < 500ms |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **Equino Aggregate** | Aggregate Root | Controlar todas las transacciones de regularización | 20 invariantes |
| **Identificador Entity** | Entity | Representar identificador único | 4 invariantes |
| **Propietario Entity** | Entity | Representar relación de propiedad | 4 invariantes |
| **Genealogia Entity** | Entity | Representar árbol genealógico | 4 invariantes |
| **DocumentoEquino Entity** | Entity | Representar documento asociado | 4 invariantes |
| **HistorialEstados Entity** | Entity | Representar transición de estado | 4 invariantes |
| **AlertaRegularizacion Entity** | Entity | Representar alerta de regularización | 4 invariantes |
| **DenunciaAsociada Entity** | Entity | Representar denuncia vinculada | 4 invariantes |
| **DIDMigracion Entity** | Entity | Representar migración de DID | 3 invariantes |
| **DIDProvisional VO** | Value Object | Identificador descentralizado provisional | Formato did:hayate:nn:{uuid} |
| **DIDDefinitivo VO** | Value Object | Identificador descentralizado definitivo | Formato did:hayate:{uuid} |
| **Microchip VO** | Value Object | Identificador físico ISO 11784/11785 | 15 dígitos + checksum |
| **UELN VO** | Value Object | Número de vida universal | 15 chars alfanuméricos |
| **EstadoVital VO** | Value Object | Estado en ciclo de vida | 7 estados válidos |
| **TransicionEstado VO** | Value Object | Transición de estado vital | Estado anterior/nuevo válido |
| **Visibilidad VO** | Value Object | Control de visibilidad | 4 niveles |
| **FirmaHibrida VO** | Value Object | Firma criptográfica PQC | Ed25519 + ML-DSA-65 |
| **AtributoVersionado VO** | Value Object | Atributo con versionado | Versión >= 0 |
| **CoordenadasGPS VO** | Value Object | Coordenadas geográficas | Rango válido |
| **IdentificadorVinculado VO** | Value Object | Identificador vinculado | Tipo + valor válido |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del RegularizationCoordinator

```plantuml
@startuml UC03_C4_Code
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 4: Code — RegularizationCoordinatorService (疾風)

package "application/services" {
    class RegularizationCoordinatorService {
        - equinoRepo: EquinoRepository
        - didMigrator: DIDMigrator
        - stateMgr: StateTransitionManager
        - alertCancel: AlertCanceller
        - legalHoldRes: LegalHoldResolver
        - regValidator: RegulatoryValidator
        - eventBus: EventBus
        - uow: UnitOfWork
        + regularizar(command: RegularizarCommand, actor: ActorContext): Promise<Result<EquinoRegularizadoResponse, Error>>
        - validatePreConditions(equino: Equino, actor: ActorContext): Promise<Result<void, Error>>
        - buildResponse(equino: Equino): EquinoRegularizadoResponse
    }
}

package "application/services" {
    class DIDMigratorService {
        - resolver: DIDResolverPort
        - kizushi: KIZUSHIClient
        - crypto: CryptoService
        + migrate(equino: Equino, tx: Transaction): Promise<Result<void, Error>>
        - buildDIDDocument(did: DIDDefinitivo): DIDDocument
        - signDocument(document: DIDDocument, keys: KeyPair): Signature
    }
}

package "application/services" {
    class RegulatoryValidatorService {
        - senasaClient: SENASAHttpClient
        - studbookClient: StudBookHttpClient
        - circuitBreaker: CircuitBreaker
        + validate(identifiers: Identificador[]): Promise<Result<void, Error>>
        - validateWithSENASA(microchip: Microchip): Promise<Result<void, Error>>
        - validateWithStudBook(ueln: UELN): Promise<Result<void, Error>>
        - handleFallback(identifier: Identificador): void
    }
}

package "domain/entities" {
    class Equino {
        - id: UUID
        - didProvisional: DIDProvisional
        - didDefinitivo: DIDDefinitivo
        - estadoVital: EstadoVital
        - version: number
        + static load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>>
        + regularizar(command: RegularizarCommand): Result<void, Error>
        - migrarDID(): Result<DIDDefinitivo, Error>
        - transicionarEstado(): Result<void, Error>
        - vincularIdentificadores(ids: Identificador[]): Result<void, Error>
        - cancelarAlertas(): Result<void, Error>
        - resolverLegalHold(): Result<void, Error>
    }
}

package "domain/value-objects" {
    class DIDProvisional {
        - method: string
        - prefix: string
        - identifier: string
        + validar(): boolean
        + toString(): string
    }
    
    class DIDDefinitivo {
        - method: string
        - identifier: string
        + static generar(): Result<DIDDefinitivo, Error>
        + validar(): boolean
        + toString(): string
    }
    
    class TransicionEstado {
        - estadoAnterior: EstadoVital
        - estadoNuevo: EstadoVital
        - fecha: DateTime
        - razon: string
        + esValida(): boolean
    }
}

package "domain/events" {
    class EquinoRegularizado {
        + equinoId: UUID
        + didDefinitivo: DIDDefinitivo
        + identificadores: Identificador[]
        + timestamp: DateTime
        + toCloudEvent(): CloudEvent
    }
    
    class DIDMigrado {
        + equinoId: UUID
        + didProvisional: DIDProvisional
        + didDefinitivo: DIDDefinitivo
        + timestamp: DateTime
        + toCloudEvent(): CloudEvent
    }
}

RegularizationCoordinatorService --> Equino : "loads & updates"
RegularizationCoordinatorService --> DIDMigratorService : "uses"
RegularizationCoordinatorService --> RegulatoryValidatorService : "uses"
Equino --> DIDProvisional : "has"
Equino --> DIDDefinitivo : "has"
Equino --> TransicionEstado : "creates"
Equino --> EquinoRegularizado : "emits"
Equino --> DIDMigrado : "emits"
DIDMigratorService --> DIDDefinitivo : "generates"
RegulatoryValidatorService --> senasaClient : "uses"
RegulatoryValidatorService --> studbookClient : "uses"

@enduml
```

### 7.2. Estructura de Código

```
src/
├── domain/
│   ├── entities/
│   │   ├── equino.entity.ts
│   │   ├── identificador.entity.ts
│   │   ├── propietario.entity.ts
│   │   ├── genealogia.entity.ts
│   │   ├── documento-equino.entity.ts
│   │   ├── historial-estados.entity.ts
│   │   ├── alerta-regularizacion.entity.ts
│   │   ├── denuncia-asociada.entity.ts
│   │   └── did-migracion.entity.ts
│   ├── value-objects/
│   │   ├── did-provisional.vo.ts
│   │   ├── did-definitivo.vo.ts
│   │   ├── microchip.vo.ts
│   │   ├── ueln.vo.ts
│   │   ├── estado-vital.vo.ts
│   │   ├── transicion-estado.vo.ts
│   │   ├── visibilidad.vo.ts
│   │   ├── firma-hibrida.vo.ts
│   │   ├── atributo-versionado.vo.ts
│   │   ├── coordenadas-gps.vo.ts
│   │   └── identificador-vinculado.vo.ts
│   ├── events/
│   │   ├── equino-regularizado.event.ts
│   │   ├── did-migrado.event.ts
│   │   ├── legal-hold-resuelto.event.ts
│   │   ├── alertas-canceladas.event.ts
│   │   └── identificadores-vinculados.event.ts
│   ├── ports/
│   │   ├── equino-repository.port.ts
│   │   ├── regulatory-validator.port.ts
│   │   ├── legal-hold-resolver.port.ts
│   │   └── did-resolver.port.ts
│   └── base/
│       ├── aggregate-root.ts
│       ├── entity.ts
│       ├── value-object.ts
│       ├── domain-event.ts
│       └── result.ts
├── application/
│   ├── services/
│   │   ├── regularization-coordinator.service.ts
│   │   ├── did-migrator.service.ts
│   │   ├── state-transition-manager.service.ts
│   │   ├── alert-canceller.service.ts
│   │   ├── legal-hold-resolver.service.ts
│   │   ├── regulatory-validator.service.ts
│   │   ├── authentication-validator.service.ts
│   │   ├── authorization-validator.service.ts
│   │   ├── owner-validator.service.ts
│   │   ├── equino-validator.service.ts
│   │   ├── deadline-validator.service.ts
│   │   ├── legal-hold-validator.service.ts
│   │   ├── identifier-validator.service.ts
│   │   ├── uniqueness-checker.service.ts
│   │   ├── persistence-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   ├── sealing-manager.service.ts
│   │   └── stakeholder-notifier.service.ts
│   ├── dtos/
│   │   ├── regularizar-equino.command.ts
│   │   ├── equino-regularizado-response.dto.ts
│   │   ├── identificador.dto.ts
│   │   └── actor-context.dto.ts
│   ├── factories/
│   │   ├── equino-factory.ts
│   │   └── historial-factory.ts
│   └── specifications/
│       ├── deadline-valido.specification.ts
│       ├── legal-hold-resuelto.specification.ts
│       ├── identificadores-unicos.specification.ts
│       ├── formato-identificadores.specification.ts
│       └── transicion-estado-valida.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   └── postgresql-equino.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   ├── adapters/
│   │   ├── senasa-regulatory.validator.ts
│   │   ├── studbook-regulatory.validator.ts
│   │   ├── houshi-legal-hold.resolver.ts
│   │   ├── kizushi-did.resolver.ts
│   │   └── kizushi-sealing.manager.ts
│   └── clients/
│       ├── senasa.http-client.ts
│       ├── studbook.http-client.ts
│       ├── houshi.http-client.ts
│       ├── shugo.http-client.ts
│       ├── hito.http-client.ts
│       ├── notify.http-client.ts
│       └── omote.http-client.ts
└── interface/
    ├── controllers/
    │   └── regularization.controller.ts
    └── adapters/
        ├── webform.adapter.ts
        └── mobileapp.adapter.ts
```

---

## 8. Event Storming del UC03

### 8.1. Diagrama de Event Storming

```plantuml
@startuml UC03_Event_Storming
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Event Storming - UC03: Regularizar Identidad Provisional

|Coordinador|
start

:Iniciar regularizacion de equino NN;

|WebForm|
:Submit datos de regularizacion;

|API Gateway|
:POST /v1/equinos/nn/{id}/regularizar;

|RegularizationCoordinator|
:Recibir command;

|AuthenticationValidator|
:Validar token JWT;

note right
  **Command:**
  validateToken(token)
end note

|SHUGO IAM|
:Introspect token;

|AuthenticationValidator|
:Retornar claims;

|AuthorizationValidator|
:Evaluar politicas RBAC/ABAC/ReBAC;

|SHUGO IAM|
:Retornar decision allow/deny;

if (Permisos OK?) then (si)
    |OwnerValidator|
    :Validar propiedad del equino;

    |HITO|
    :Retornar propietario valido;

    |EquinoValidator|
    :Validar existencia y estado NN;

    |DeadlineValidator|
    :Validar deadline de regularizacion;

    if (Deadline vigente?) then (si)
        |LegalHoldValidator|
        :Validar Legal Hold con HOUSHI;

        |HOUSHI|
        :Retornar estado de denuncia;

        if (Legal Hold resuelto?) then (si)
            |IdentifierValidator|
            :Validar formato de identificadores;

            |UniquenessChecker|
            :Verificar unicidad de identificadores;

            |RegulatoryValidator|
            :Validar con SENASA/Stud Book;

            |SENASA|
            :Validar microchip;

            |StudBook|
            :Validar UELN;

            |DIDMigrator|
            :Migrar DID provisional a definitivo;

            note right
              **Domain Event:**
              DIDMigrado
            end note

            |KIZUSHI|
            :Publicar DID definitivo;

            |StateTransitionManager|
            :Actualizar estado vital NN -> Activo;

            |AlertCanceller|
            :Cancelar alertas de regularizacion;

            note right
              **Domain Event:**
              AlertasCanceladas
            end note

            |LegalHoldResolver|
            :Resolver Legal Hold si aplica;

            note right
              **Domain Event:**
              LegalHoldResuelto
            end note

            |PersistenceManager|
            :Persistir datos en BD (ACID);

            |EventPublisher|
            :Emitir eventos de dominio;

            note right
              **Domain Events:**
              EquinoRegularizado
              DIDMigrado
              LegalHoldResuelto
              AlertasCanceladas
            end note

            |SealingManager|
            :Sellar eventos con PQC + LTV;

            |StakeholderNotifier|
            :Notificar a stakeholders;

            |NOTIFY|
            :Notificar a propietario/coordinador;

            |SENASA|
            :Notificar regularizacion (si microchip);

            |StudBook|
            :Notificar regularizacion (si UELN);

            |OMOTE|
            :Actualizar perfil publico;

            |API Gateway|
            :Retornar HTTP 200 OK;

            |WebForm|
            :Mostrar confirmacion;

            |Coordinador|
            :Ver DID definitivo y descargar Pasaporte de Vida;
        else (Legal Hold activo sin resolver)
            |API Gateway|
            :Retornar HTTP 403;

            |Coordinador|
            :Ver error de Legal Hold;
        endif
    else (Deadline vencido)
        |API Gateway|
        :Retornar HTTP 422;

        |SENASA|
        :Notificar incumplimiento;

        |Coordinador|
        :Ver error de deadline vencido;
    endif
else (Sin permisos)
    |API Gateway|
    :Retornar HTTP 403;

    |Coordinador|
    :Ver error de permisos;
endif

stop

@enduml
```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **EquinoRegularizado** | Equino | regularizar | KIZUSHI, NOTIFY, OMOTE, SENASA, Stud Book |
| **DIDMigrado** | Equino | migrateDID | KIZUSHI, DID Resolver |
| **LegalHoldResuelto** | Equino | resolveLegalHold | KIZUSHI, HOUSHI |
| **AlertasCanceladas** | Equino | cancelAlerts | NOTIFY |
| **IdentificadoresVinculados** | Equino | vincularIdentificadores | KIZUSHI |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **SENASA/Stud Book API latency** | APIs externas pueden ser lentas o caer | Circuit breaker + fallback local + flag |
| **HOUSHI API availability** | API puede no estar disponible | Fallback manual + SLA de resolución |
| **DID migration atomicity** | Migración debe ser atómica con estado | Unit of Work pattern + ACID transaction |
| **Legal Hold resolution complexity** | Resolución puede ser compleja | Validation con HOUSHI + fallback manual |
| **Alert cancellation reliability** | Cancelación debe ser confiable | Retry + DLQ + monitoring |
| **Regulatory compliance** | Cumplimiento normativo es crítico | Audit trail + KIZUSHI logging |

---

## 9. User Journey Map

### 9.1. Journey del Coordinador de Santuario

```plantuml
@startsalt
{#
  Fase | Awareness | Consideration | Decision | Action | Post-Action
  Actividades | Recibe notificacion de deadline proximo para equino NN | Evalua opciones de regularizacion, reune documentacion (microchip, UELN) | Decide usar HAYATE para regularizar | Inicia regularizacion en WebForm, ingresa identificadores, valida con SENASA/Stud Book, confirma | Recibe confirmacion con DID definitivo, descarga Pasaporte de Vida, comparte perfil publico
  Pensamientos | "Este equino NN esta cerca del deadline" | "Tengo toda la documentacion necesaria?" | "HAYATE puede ayudarme a regularizar rapidamente" | "Espero que la validacion con SENASA sea rapida" | "Excelente, el equino ya esta identificado y tiene Pasaporte de Vida"
  Emociones | Preocupado por el deadline | Pensativo | Decidido | Tranquilo | Satisfecho
  Pain Points | Notificaciones de deadline | Falta de documentacion | Curva de aprendizaje | Validacion regulatoria lenta | Necesita descargar VC
  Oportunidades | Alertas automaticas | Checklist de documentacion | Tutorial interactivo | Circuit breakers + fallbacks | QR code para compartir, Pasaporte de Vida
  Touchpoints | Email/Push | Oficina | Web Browser | WebForm | Email/SMS
  Duracion | Inmediato | 1-2 dias | 1 hora | 5-10 minutos | Inmediato
}
@endsalt
```

### 9.2. Journey del Veterinario

```plantuml
@startsalt
{#
  Fase | Awareness | Consideration | Decision | Action | Post-Action
  Actividades | Atiende equino NN en clinica, identifica necesidad de regularizacion | Evalua condicion del equino, reune datos clinicos | Decide regularizar equino durante la atencion | Inicia regularizacion en WebForm/Tablet, ingresa microchip, valida con SENASA | Recibe confirmacion con DID definitivo, actualiza historia clinica
  Pensamientos | "Este equino necesita ser identificado" | "Tengo el microchip y los datos necesarios?" | "HAYATE puede ayudarme a regularizar rapidamente" | "Espero que la validacion con SENASA sea rapida" | "Excelente, el equino ya esta identificado"
  Emociones | Urgente | Decisivo | Enfocado | Tenso | Aliviado
  Pain Points | Tiempo limitado en clinica | Falta de datos clinicos | Necesita bypass de validaciones | Validacion regulatoria lenta | Seguimiento post-regularizacion
  Oportunidades | Modo emergencia con bypass | Validaciones minimas | Registro rapido de 2 pasos | Circuit breakers + fallbacks | Actualizacion automatica de historia clinica
  Touchpoints | Clinica veterinaria | Clinica | Tablet/Web | WebForm | Tablet/Web
  Duracion | Inmediato | 30 segundos | 10 segundos | 2-3 minutos | Automatico
}
@endsalt
```

### 9.3. Journey del Propietario

```plantuml
@startsalt
{#
  Fase | Awareness | Consideration | Decision | Action | Post-Action
  Actividades | Recibe notificacion de que su equino NN necesita regularizacion | Evalua opciones, reune documentacion (microchip/UELN) | Decide regularizar su equino | Inicia regularizacion en Portal, ingresa identificadores, valida con SENASA/Stud Book | Recibe confirmacion con DID definitivo, descarga Pasaporte de Vida, comparte perfil publico
  Pensamientos | "Necesito regularizar mi equino" | "Tengo la documentacion necesaria?" | "HAYATE puede ayudarme a regularizar facilmente" | "Espero que el proceso sea simple" | "Excelente, mi equino ya esta identificado y tiene Pasaporte de Vida"
  Emociones | Preocupado | Pensativo | Decidido | Tranquilo | Satisfecho
  Pain Points | Notificaciones de deadline | Falta de documentacion | Curva de aprendizaje | Validacion regulatoria lenta | Necesita descargar VC
  Oportunidades | Alertas automaticas | Checklist de documentacion | Tutorial interactivo | Circuit breakers + fallbacks | QR code para compartir, Pasaporte de Vida
  Touchpoints | Email/Push | Oficina | Web Browser | Portal | Email/SMS
  Duracion | Inmediato | 1-2 dias | 1 hora | 5-10 minutos | Inmediato
}
@endsalt
```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Regularización Exitosa con Microchip y UELN

```
**Actores:** Coordinador de Santuario, HAYATE System, SENASA, Stud Book

**Historia:**
1. Coordinador recibe notificación de que el equino NN "Esperanza" está a 30 días del deadline
2. Coordinador abre HAYATE WebForm
3. Coordinador ingresa datos de regularización: microchip "032123456789012" y UELN "ARG001234567890"
4. HAYATE valida existencia y estado NN del equino
5. HAYATE valida que el deadline NO ha vencido
6. HAYATE valida que no hay Legal Hold activo
7. HAYATE valida formato de microchip (ISO 11784/11785) y UELN (15 caracteres)
8. HAYATE verifica unicidad de microchip y UELN en la base de datos
9. HAYATE valida microchip con SENASA API
10. SENASA retorna que el microchip es válido
11. HAYATE valida UELN con Stud Book API
12. Stud Book retorna que el UELN es válido
13. HAYATE genera DID definitivo "did:hayate:550e8400-..."
14. HAYATE migra DID provisional a definitivo, preservando historial
15. HAYATE actualiza estado vital de NN a Activo
16. HAYATE vincula microchip y UELN al equino
17. HAYATE cancela las 4 alertas de regularización pendientes
18. HAYATE persiste todos los cambios en BD con transacción ACID
19. HAYATE emite eventos EquinoRegularizado y DIDMigrado
20. HAYATE sella eventos con PQC + LTV en KIZUSHI
21. HAYATE notifica a SENASA y Stud Book la regularización
22. HAYATE actualiza perfil público en OMOTE
23. HAYATE retorna HTTP 200 OK con EquinoRegularizadoResponse
24. Coordinador recibe confirmación con DID definitivo y descarga Pasaporte de Vida
```

### 10.2. Historia 2: Regularización con Deadline Vencido

```
**Actores:** Coordinador de Santuario, HAYATE System, SENASA

**Historia:**
1. Coordinador intenta regularizar equino NN "Trueno" después de 95 días del registro
2. HAYATE valida existencia y estado NN del equino
3. HAYATE valida deadline de regularización
4. HAYATE detecta que el deadline ha vencido (95 días > 90 días)
5. HAYATE retorna HTTP 422 DEADLINE_EXCEEDED
6. HAYATE notifica automáticamente a SENASA el incumplimiento
7. HAYATE loguea incumplimiento en KIZUSHI audit trail
8. HAYATE actualiza estado vital a "No Regularizado"
9. Coordinador recibe error de deadline vencido
10. SENASA inicia proceso de inspección y regularización forzosa
```

### 10.3. Historia 3: Regularización con Legal Hold Activo

```
**Actores:** Coordinador de Santuario, HAYATE System, HOUSHI

**Historia:**
1. Coordinador intenta regularizar equino NN "Relámpago" que tiene Legal Hold activo por denuncia
2. HAYATE valida existencia y estado NN del equino
3. HAYATE valida deadline de regularización (vigente)
4. HAYATE valida Legal Hold con HOUSHI API
5. HOUSHI retorna que la denuncia está activa (no archivada)
6. HAYATE retorna HTTP 403 LEGAL_HOLD_ACTIVE
7. HAYATE informa que debe resolverse la denuncia primero
8. Coordinador contacta a Legal Counsel para resolver la denuncia
9. Una vez archivada la denuncia, Coordinador puede regularizar el equino
```

### 10.4. Historia 4: Regularización con SENASA API Caída

```
**Actores:** Coordinador de Santuario, HAYATE System, SENASA

**Historia:**
1. Coordinador intenta regularizar equino NN "Tormenta" con microchip
2. HAYATE valida existencia, estado NN, deadline, Legal Hold, formato y unicidad de identificadores
3. HAYATE intenta validar microchip con SENASA API
4. SENASA API retorna timeout > 2000ms
5. HAYATE activa circuit breaker para SENASA
6. HAYATE continúa con validación local y flaggea microchip como "pending_senasa_verification"
7. HAYATE completa la regularización exitosamente
8. HAYATE retorna HTTP 200 OK con aviso de validación pendiente
9. Job de reconciliación verifica microchip con SENASA posteriormente
10. Una vez verificado, HAYATE actualiza estado de verificación
```

### 10.5. Historia 5: Regularización con Migración de DID y Preservación de Historial

```
**Actores:** HAYATE System, KIZUSHI

**Historia:**
1. HAYATE inicia proceso de regularización para equino NN "Esperanza"
2. HAYATE genera DID definitivo "did:hayate:550e8400-..."
3. HAYATE migra DID provisional "did:hayate:nn:550e8400-..." a definitivo
4. HAYATE crea entrada en HistorialEstados con DID provisional anterior y DID definitivo nuevo
5. HAYATE publica DID definitivo en KIZUSHI DID Resolver
6. HAYATE persiste HistorialEstados en BD
7. HAYATE emite evento DIDMigrado
8. HAYATE sella evento con PQC + LTV en KIZUSHI
9. Sistemas externos pueden consultar DID provisional en historial para trazabilidad
```

### 10.6. Historia 6: Regularización con Resolución de Legal Hold

```
**Actores:** Coordinador de Santuario, HAYATE System, HOUSHI

**Historia:**
1. Coordinador intenta regularizar equino NN "Relámpago" que tenía Legal Hold activo
2. HAYATE valida Legal Hold con HOUSHI API
3. HOUSHI retorna que la denuncia fue archivada por autoridad competente
4. HAYATE resuelve Legal Hold automáticamente
5. HAYATE desactiva Legal Hold en DenunciaAsociada
6. HAYATE notifica a HOUSHI la resolución
7. HAYATE continúa con el proceso de regularización
8. HAYATE completa regularización exitosamente
9. HAYATE emite evento LegalHoldResuelto
10. HAYATE sella evento con PQC + LTV en KIZUSHI
```

---

## 11. Example Mapping

### 11.1. Regla: Deadline de Regularización de 90 Días

**Regla:** La regularización debe ocurrir dentro de los 90 días posteriores al registro NN.

| Ejemplo | Fecha Registro | Fecha Regularización | Resultado |
|---------|---------------|---------------------|-----------|
| **Válido** | 2026-12-10 | 2027-03-09 (89 días) | ✅ Aceptado |
| **Válido (límite)** | 2026-12-10 | 2027-03-10 (90 días) | ✅ Aceptado |
| **Inválido** | 2026-12-10 | 2027-03-11 (91 días) | ❌ Rechazado: "Deadline vencido" |
| **Inválido (muy tarde)** | 2026-12-10 | 2027-06-10 (180 días) | ❌ Rechazado + Notificación SENASA |

**Preguntas abiertas:**
- ¿Qué pasa si el deadline cae en fin de semana? → Se mantiene la fecha exacta
- ¿Se puede extender el deadline? → Solo con autorización legal (Legal Hold)
- ¿Qué pasa si SENASA no responde al escalamiento? → Retry + escalation manual

---

### 11.2. Regla: Legal Hold debe estar Resuelto

**Regla:** Si el equino NN tiene Legal Hold activo, la denuncia debe estar archivada por autoridad competente.

| Ejemplo | Legal Hold | Denuncia | Resultado |
|---------|-----------|----------|-----------|
| **Válido** | No activo | — | ✅ Aceptado |
| **Válido** | Activo | Archivada | ✅ Aceptado |
| **Inválido** | Activo | Activa | ❌ Rechazado: "Legal Hold activo" |
| **Inválido** | Activo | Sin resolver | ❌ Rechazado: "Legal Hold activo" |

**Preguntas abiertas:**
- ¿Quién puede desactivar Legal Hold? → Solo Legal Counsel con autorización
- ¿Qué pasa si la denuncia es falsa? → Proceso de revisión manual
- ¿Se puede regularizar con Legal Hold activo? → No, es automático

---

### 11.3. Regla: Identificadores Únicos Globalmente

**Regla:** Cada microchip y UELN debe ser único en el sistema.

| Ejemplo | Microchip | UELN | Resultado |
|---------|-----------|------|-----------|
| **Válido** | 032123456789012 (nuevo) | ARG001234567890 (nuevo) | ✅ Aceptado |
| **Inválido** | 032123456789012 (existente) | — | ❌ Rechazado: "Microchip duplicado" |
| **Inválido** | — | ARG001234567890 (existente) | ❌ Rechazado: "UELN duplicado" |
| **Válido** | 076123456789012 (nuevo) | BRA002345678901 (nuevo) | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Qué pasa si hay colisión de microchip? → Retornar 409 con existing_equino_id
- ¿Qué pasa si hay colisión de UELN? → Retornar 409 con existing_equino_id
- ¿Se puede transferir microchip entre equinos? → No, requiere proceso de desvinculación

---

### 11.4. Regla: Formato de Microchip ISO 11784/11785

**Regla:** El microchip debe tener exactamente 15 dígitos numéricos y pasar checksum Luhn.

| Ejemplo | Microchip | Resultado |
|---------|-----------|-----------|
| **Válido** | 032123456789012 | ✅ Aceptado |
| **Inválido (corto)** | 03212345678901 | ❌ Rechazado: "Debe tener 15 dígitos" |
| **Inválido (largo)** | 0321234567890123 | ❌ Rechazado: "Debe tener 15 dígitos" |
| **Inválido (letras)** | 0321234567890AB | ❌ Rechazado: "Solo dígitos numéricos" |
| **Inválido (checksum)** | 032123456789013 | ❌ Rechazado: "Checksum inválido" |

**Preguntas abiertas:**
- ¿Qué pasa si el microchip tiene leading zeros? → Se mantienen como string
- ¿Se valida el código de país? → Sí, contra lista de países ISO

---

### 11.5. Regla: Formato de UELN

**Regla:** UELN debe tener 15 caracteres: 3 letras (país) + 3 alfanuméricos (raza) + 9 dígitos (serial).

| Ejemplo | UELN | Resultado |
|---------|------|-----------|
| **Válido** | ARG001234567890 | ✅ Aceptado |
| **Inválido (corto)** | ARG00123456789 | ❌ Rechazado: "Debe tener 15 caracteres" |
| **Inválido (país)** | XX001234567890 | ❌ Rechazado: "Código de país inválido" |
| **Inválido (raza)** | ARG00123456789A | ❌ Rechazado: "Parte numérica debe ser dígitos" |
| **Válido (Brasil)** | BRA002345678901 | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Se valida contra catálogo de razas? → Sí, si está disponible
- ¿Qué pasa si el país no está en la lista? → Se acepta pero se flaggea para revisión

---

### 11.6. Regla: Migración Atómica de DID

**Regla:** La migración de DID provisional a definitivo debe ser atómica con la actualización de estado vital.

| Ejemplo | DID Provisional | DID Definitivo | Estado Vital | Resultado |
|---------|----------------|---------------|-------------|-----------|
| **Válido** | did:hayate:nn:550e... | did:hayate:550e... | NN → Activo | ✅ Aceptado |
| **Inválido** | did:hayate:nn:550e... | null | NN → Activo | ❌ Rechazado: "Migración incompleta" |
| **Inválido** | did:hayate:nn:550e... | did:hayate:550e... | NN → NN | ❌ Rechazado: "Transición incompleta" |
| **Inválido** | null | did:hayate:550e... | NN → Activo | ❌ Rechazado: "DID provisional faltante" |

**Preguntas abiertas:**
- ¿Qué pasa si la migración falla a mitad de camino? → Rollback completo de transacción
- ¿Se puede revertir la migración? → No, es irreversible
- ¿Cómo se preserva el DID provisional? → En HistorialEstados

---

### 11.7. Regla: Cancelación Automática de Alertas

**Regla:** Todas las alertas de regularización pendientes deben cancelarse automáticamente durante la regularización.

| Ejemplo | Alertas Pendientes | Alertas Canceladas | Resultado |
|---------|-------------------|-------------------|-----------|
| **Válido** | 4 (30d, 7d, 0d, +7d) | 4 | ✅ Aceptado |
| **Inválido** | 4 | 3 | ❌ Rechazado: "Cancelación incompleta" |
| **Inválido** | 4 | 0 | ❌ Rechazado: "Cancelación fallida" |
| **Válido** | 2 (solo 30d, 7d) | 2 | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Qué pasa si la cancelación falla? → Continuar con regularización, cancelar asincrónicamente
- ¿Se pueden reactivar alertas? → No, una vez canceladas son definitivas
- ¿Se loguea la cancelación? → Sí, en KIZUSHI audit trail

---

### 11.8. Regla: Notificación Regulatoria Obligatoria

**Regla:** La regularización debe notificarse a SENASA (si hay microchip) y Stud Book (si hay UELN).

| Ejemplo | Microchip | UELN | Notificación SENASA | Notificación Stud Book | Resultado |
|---------|-----------|------|---------------------|------------------------|-----------|
| **Válido** | Sí | Sí | ✅ Enviada | ✅ Enviada | ✅ Aceptado |
| **Válido** | Sí | No | ✅ Enviada | ⏭️ Omitida | ✅ Aceptado |
| **Válido** | No | Sí | ⏭️ Omitida | ✅ Enviada | ✅ Aceptado |
| **Inválido** | Sí | Sí | ❌ Fallida | ✅ Enviada | ⚠️ Aceptado con flag |
| **Inválido** | Sí | Sí | ✅ Enviada | ❌ Fallida | ⚠️ Aceptado con flag |

**Preguntas abiertas:**
- ¿Qué pasa si la notificación falla? → Retry + DLQ + monitoring
- ¿Se puede regularizar sin notificar? → No, es obligatorio regulatoriamente
- ¿Se loguea la notificación? → Sí, en KIZUSHI audit trail

---

## 12. Impact Mapping

### 12.1. Impact Map del UC03

```plantuml
@startuml UC03_Impact_Mapping
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Impact Mapping — UC03: Regularizar Identidad Provisional (疾風)

rectangle "🎯 Why: Objetivo de Negocio" as Why {
    rectangle "Cumplir Ley 14.346 y SENASA Res. 211/2019\npara regularización de equinos NN\nen 90 días" as Goal
}

rectangle "👥 Who: Actores" as Who {
    rectangle "Coordinadores de Santuario" as Coordinadores
    rectangle "Veterinarios" as Veterinarios
    rectangle "Propietarios" as Propietarios
    rectangle "SENASA\n(regulador)" as SENASA
    rectangle "Stud Books\n(regulador)" as StudBooks
    rectangle "HOUSHI\n(legal)" as HOUSHI
}

rectangle "💡 How: Impactos en Comportamiento" as How {
    rectangle "Validar identificadores con organismos oficiales" as Impact1
    rectangle "Migrar DID provisional a definitivo" as Impact2
    rectangle "Transicionar estado vital NN → Activo" as Impact3
    rectangle "Cancelar alertas de regularización" as Impact4
    rectangle "Resolver Legal Hold si aplica" as Impact5
    rectangle "Notificar a stakeholders regulatorios" as Impact6
    rectangle "Preservar historial de identidad" as Impact7
}

rectangle "📦 What: Entregables" as What {
    rectangle "UC03: Regularizar Identidad Provisional" as UC03
    rectangle "Regulatory Validator" as RegVal
    rectangle "DID Migrator" as DIDMig
    rectangle "State Transition Manager" as StateMgr
    rectangle "Alert Canceller" as AlertCancel
    rectangle "Legal Hold Resolver" as LegalHoldRes
    rectangle "Stakeholder Notifier" as StakeholderNotif
    rectangle "Historial Estados" as Historial
}

Goal --> Coordinadores
Goal --> Veterinarios
Goal --> Propietarios
Goal --> SENASA
Goal --> StudBooks
Goal --> HOUSHI

Coordinadores --> Impact1
Coordinadores --> Impact2
Coordinadores --> Impact3
Veterinarios --> Impact1
Veterinarios --> Impact2
Veterinarios --> Impact3
Propietarios --> Impact1
Propietarios --> Impact2
Propietarios --> Impact3
SENASA --> Impact6
StudBooks --> Impact6
HOUSHI --> Impact5

Impact1 --> RegVal
Impact2 --> DIDMig
Impact3 --> StateMgr
Impact4 --> AlertCancel
Impact5 --> LegalHoldRes
Impact6 --> StakeholderNotif
Impact7 --> Historial

note right of Goal
  **Métricas:**
  - 200,000 equinos regularizados en 5 años
  - 95% regularizados dentro del deadline
  - 100% con validación regulatoria
  - 100% con DID definitivo
  - 0 fugas de identidad
  - 100% con historial preservado
end note

@enduml
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Cumplir Ley 14.346** | Coordinador | Validar identificadores con organismos oficiales | Regulatory Validator | 100% validación regulatoria |
| **Migrar identidad** | Coordinador | Migrar DID provisional a definitivo | DID Migrator | 100% migración atómica |
| **Transicionar estado** | Coordinador | Transicionar estado vital NN → Activo | State Transition Manager | 100% transición válida |
| **Cancelar alertas** | Coordinador | Cancelar alertas de regularización | Alert Canceller | 100% cancelación automática |
| **Resolver Legal Hold** | Coordinador | Resolver Legal Hold si aplica | Legal Hold Resolver | 100% resolución con HOUSHI |
| **Notificar regulatorios** | SENASA/Stud Book | Notificar a stakeholders regulatorios | Stakeholder Notifier | 100% notificación enviada |
| **Preservar historial** | Auditores | Preservar historial de identidad | Historial Estados | 100% historial completo |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```plantuml
@startuml UC03_DFD_Level0
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Flow Diagram Level 0 — UC03 (疾風)

entity "Coordinador" as Coord
entity "Veterinario" as Vet
entity "Propietario" as Prop

process "HAYATE\nUMA + Regulatory Services" as HAYATE

entity "SENASA" as SENASA
entity "Stud Books" as StudBook
entity "HOUSHI" as HOUSHI

Coord --> HAYATE : "Datos de regularización\n(identificadores)"
Vet --> HAYATE : "Datos de regularización\n(identificadores)"
Prop --> HAYATE : "Datos de regularización\n(identificadores)"

HAYATE --> Coord : "DID definitivo + Confirmación\n+ Pasaporte de Vida"
HAYATE --> Vet : "DID definitivo + Confirmación\n+ Pasaporte de Vida"
HAYATE --> Prop : "DID definitivo + Confirmación\n+ Pasaporte de Vida"

HAYATE --> SENASA : "Validar microchip\nNotificar regularización"
SENASA --> HAYATE : "Resultado validación\nConfirmación notificación"

HAYATE --> StudBook : "Validar UELN\nNotificar regularización"
StudBook --> HAYATE : "Resultado validación\nConfirmación notificación"

HAYATE --> HOUSHI : "Validar resolución de denuncia\nResolver Legal Hold"
HOUSHI --> HAYATE : "Estado de denuncia\nConfirmación resolución"

@enduml
```

### 13.2. DFD Level 1 (Detailed)

```plantuml
@startuml UC03_DFD_Level1
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Data Flow Diagram Level 1 - UC03

entity "Coordinador" as Coord

rectangle "1.0\nValidar Autenticacion" as P1
rectangle "2.0\nValidar Permisos" as P2
rectangle "3.0\nValidar Propietario" as P3
rectangle "4.0\nValidar Equino NN" as P4
rectangle "5.0\nValidar Deadline" as P5
rectangle "6.0\nValidar Legal Hold" as P6
rectangle "7.0\nValidar Identificadores" as P7
rectangle "8.0\nVerificar Unicidad" as P8
rectangle "9.0\nValidar Regulatoriamente" as P9
rectangle "10.0\nMigrar DID" as P10
rectangle "11.0\nTransicionar Estado" as P11
rectangle "12.0\nCancelar Alertas" as P12
rectangle "13.0\nResolver Legal Hold" as P13
rectangle "14.0\nPersistir Datos" as P14
rectangle "15.0\nEmitir Eventos" as P15
rectangle "16.0\nSellar Criptograficamente" as P16
rectangle "17.0\nNotificar Stakeholders" as P17

database "D1:\nPostgreSQL" as D1
database "D2:\nRedis Cache" as D2
queue "D3:\nKafka" as D3
database "D4:\nS3 WORM" as D4
database "D5:\nKIZUSHI" as D5

entity "SENASA" as SENASA
entity "StudBook" as StudBook
entity "HOUSHI" as HOUSHI

Coord --> P1 : "Token JWT"
P1 --> D2 : "Cache lookup"
D2 --> P1 : "Claims (cache hit)"
P1 --> P2 : "Claims validos"

P2 --> P3 : "Permisos OK"
P3 --> P4 : "Propietario valido"
P4 --> P5 : "Equino NN valido"
P5 --> P6 : "Deadline vigente"
P6 --> P7 : "Legal Hold resuelto"
P7 --> P8 : "Identificadores validos"
P8 --> P9 : "Sin duplicados"

P9 --> SENASA : "Validar microchip"
SENASA --> P9 : "Resultado validacion"
P9 --> StudBook : "Validar UELN"
StudBook --> P9 : "Resultado validacion"
P9 --> P10 : "Validacion regulatoria OK"

P10 --> D5 : "Publicar DID definitivo"
D5 --> P10 : "Confirmacion"
P10 --> P11 : "DID migrado"

P11 --> P12 : "Estado actualizado"
P12 --> P13 : "Alertas canceladas"
P13 --> P14 : "Legal Hold resuelto"

P14 --> D1 : "INSERT/UPDATE equinos, identificadores, historial, alertas, denuncias, DID migracion"
D1 --> P14 : "Confirmacion"

P14 --> P15 : "Datos persistidos"
P15 --> D3 : "Publish EquinoRegularizado, DIDMigrado, LegalHoldResuelto, AlertasCanceladas"
D3 --> P16 : "Eventos"

P16 --> D5 : "Sellar con PQC + LTV"
D5 --> P16 : "ltv_archive_ref"
P16 --> D4 : "Store in WORM"
D4 --> P16 : "Confirmacion"

P16 --> P17 : "Eventos sellados"
P17 --> SENASA : "Notificar regularizacion (si microchip)"
P17 --> StudBook : "Notificar regularizacion (si UELN)"
P17 --> HOUSHI : "Notificar resolucion Legal Hold"
SENASA --> P17 : "Confirmacion"
StudBook --> P17 : "Confirmacion"
HOUSHI --> P17 : "Confirmacion"

P17 --> Coord : "HTTP 200 + EquinoRegularizadoResponse"

@enduml
```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen | Sensibilidad |
|-------|--------|---------|-------|------------|---------|--------------|
| **F01** | Coordinador | HAYATE | Identificadores (microchip/UELN) | Por regularización | ~1KB | 🟠 Restringido |
| **F02** | HAYATE | SENASA | Validación microchip | Por regularización | ~1KB | 🟠 Restringido |
| **F03** | HAYATE | StudBook | Validación UELN | Por regularización | ~1KB | 🟢 Público |
| **F04** | HAYATE | HOUSHI | Validación denuncia | Por regularización (si Legal Hold) | ~1KB | 🔴 Crítico |
| **F05** | HAYATE | PostgreSQL | Equino, identificadores, historial, alertas, denuncias, DID migración | Por regularización | ~5KB | 🟠 Restringido |
| **F06** | HAYATE | Kafka | Eventos EquinoRegularizado, DIDMigrado, LegalHoldResuelto, AlertasCanceladas | Por regularización | ~3KB | 🟠 Restringido |
| **F07** | HAYATE | KIZUSHI | Sellado de eventos | Por regularización | ~10KB | 🔴 Crítico |
| **F08** | KIZUSHI | S3 WORM | LTV Archive + documentos | Por regularización | ~50KB | 🔴 Crítico |
| **F09** | HAYATE | SENASA | Notificación de regularización | Por regularización (si microchip) | ~1KB | 🟠 Restringido |
| **F10** | HAYATE | StudBook | Notificación de regularización | Por regularización (si UELN) | ~1KB | 🟢 Público |
| **F11** | HAYATE | HOUSHI | Notificación de resolución Legal Hold | Por regularización (si Legal Hold) | ~1KB | 🔴 Crítico |
| **F12** | HAYATE | NOTIFY | Notificaciones a propietario/coordinador | Por regularización | ~500B | 🟡 Confidencial |
| **F13** | HAYATE | OMOTE | Actualización de perfil público | Por regularización | ~2KB | 🟢 Público |

### 13.4. Consideraciones de Privacidad en Flujos de Datos

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **F01** | Identificadores del equino | 🟠 Restringido | Encryption in transit, access control |
| **F02** | Microchip | 🟠 Restringido | Hash in logs, minimal disclosure |
| **F03** | UELN | 🟢 Público | Public data, no special controls |
| **F04** | Denuncia metadata | 🔴 Crítico | ZKP proof, access control |
| **F05** | Todos los datos del equino | 🟠 Restringido | Encryption at rest, RLS, access control |
| **F06** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **F07** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **F08** | LTV Archive | 🔴 Crítico | PQC signatures, WORM storage |
| **F09** | Microchip + equino_id | 🟠 Restringido | Encryption, minimal disclosure |
| **F10** | UELN + equino_id | 🟢 Público | Public data, no special controls |
| **F11** | Denuncia metadata | 🔴 Crítico | ZKP proof, access control |
| **F12** | Notificaciones | 🟡 Confidencial | Encryption, minimal disclosure |
| **F13** | Perfil público | 🟢 Público | Publication Firewall, PII masking |

---

## 14. Matriz de Artefactos vs. Requisitos

### 14.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura |
|-----------|---------------|----------------|-------------|
| **C4 Context** | RF-001 a RF-090 | RNF-014 a RNF-023 | 100% |
| **C4 Containers** | RF-001 a RF-090 | RNF-001 a RNF-029 | 100% |
| **C4 Components** | RF-001 a RF-090 | RNF-001 a RNF-070 | 100% |
| **C4 Code** | RF-001 a RF-090 | RNF-051 a RNF-059 | 100% |
| **Event Storming** | RF-033 a RF-056 | RNF-018, RNF-019 | 60% |
| **User Journey (Coordinador)** | RF-001 a RF-090 | RNF-041 a RNF-050 | 50% |
| **User Journey (Veterinario)** | RF-001 a RF-090 | RNF-041 a RNF-050 | 50% |
| **User Journey (Propietario)** | RF-001 a RF-090 | RNF-041 a RNF-050 | 50% |
| **Domain Storytelling** | RF-001 a RF-090 | RNF-001 a RNF-070 | 100% |
| **Example Mapping** | RF-003, RF-004, RF-010, RF-011, RF-017, RF-018, RF-048, RF-049 | RNF-031, RNF-034 | 30% |
| **Impact Mapping** | RF-001 a RF-090 | RNF-001 a RNF-070 | 100% |
| **Data Flow** | RF-001 a RF-090 | RNF-030 a RNF-040 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Legal Counsel | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:-------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey (Coordinador)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ⚠️ |
| **User Journey (Veterinario)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ⚠️ |
| **User Journey (Propietario)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ⚠️ |
| **Domain Storytelling** | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ⚠️ | ✅ |
| **Example Mapping** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ |
| **Impact Mapping** | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ✅ | ⚠️ | ✅ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |

**Leyenda:** ✅ = Principal audiencia, ⚠️ = Audiencia secundaria, ❌ = No relevante

---

## 15. Trazabilidad

### 15.1. Trazabilidad hacia Atrás

| Artefacto | Origen |
|-----------|--------|
| **C4 Context** | `02_Use_Case_Diagram.md` (actores y sistemas) |
| **C4 Containers** | `06_Robustness_Diagram.md` (componentes BCE) |
| **C4 Components** | `08_Final_Class_Design.md` (clases) |
| **C4 Code** | `08_Final_Class_Design.md` (código TypeScript) |
| **Event Storming** | `03_Activity_Diagram.md` (flujos) + `07_Domain_Events_Contract.md` (eventos) |
| **User Journey** | `12_UX_Flows_and_Wireframes.md` (flujos UX) |
| **Domain Storytelling** | `01_Requirements_Specification.md` (requisitos) |
| **Example Mapping** | `03_Business_Rules_Catalog.md` (reglas de negocio) |
| **Impact Mapping** | `Product_Vision.md` (visión de producto) |
| **Data Flow** | `05_Data_Dictionary.md` (estructura de datos) + `10_Privacy_Retention_LegalHold.md` (privacidad) |

### 15.2. Trazabilidad hacia Adelante

| Artefacto | Destino |
|-----------|---------|
| **C4 Context** | `Integration_Guide.md` (integraciones externas) |
| **C4 Containers** | `Disaster_Recovery_Plan.md` (infraestructura) |
| **C4 Components** | `13_Test_Strategy_and_Acceptance.md` (tests de integración) |
| **C4 Code** | Repositorio de código (implementación) |
| **Event Storming** | `07_Domain_Events_Contract.md` (contratos de eventos) |
| **User Journey** | `12_UX_Flows_and_Wireframes.md` (diseño UX) |
| **Domain Storytelling** | `01_Requirements_Specification.md` (validación de requisitos) |
| **Example Mapping** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |
| **Impact Mapping** | `08_MVP_Roadmap_and_Release_Plan.md` (roadmap) |
| **Data Flow** | `10_Privacy_Retention_LegalHold.md` (privacidad de datos) + `11_UC_Specific_Security_Threats.md` (amenazas) |

### 15.3. Matriz de Trazabilidad Completa

| Artefacto | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-----------|-----|------|--------|------|---------|-------|
| **C4 Context** | RF-001 a RF-090 | RNF-014 a RNF-023 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-090 | RNF-001 a RNF-029 | — | — | — | — |
| **C4 Components** | RF-001 a RF-090 | RNF-001 a RNF-070 | — | — | — | — |
| **C4 Code** | RF-001 a RF-090 | RNF-051 a RNF-059 | — | — | — | — |
| **Event Storming** | RF-033 a RF-056 | RNF-018, RNF-019 | — | — | EquinoRegularizado, DIDMigrado | UMA-03-T-I-08 |
| **User Journey (Coordinador)** | RF-001 a RF-090 | RNF-041 a RNF-050 | — | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-E-01 |
| **User Journey (Veterinario)** | RF-001 a RF-090 | RNF-041 a RNF-050 | — | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-E-02 |
| **User Journey (Propietario)** | RF-001 a RF-090 | RNF-041 a RNF-050 | — | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-E-03 |
| **Domain Storytelling** | RF-001 a RF-090 | RNF-001 a RNF-070 | BR-UMA-001 a BR-018 | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | UMA-03-T-* |
| **Example Mapping** | RF-003, RF-004, RF-010, RF-011, RF-017, RF-018, RF-048, RF-049 | RNF-031, RNF-034 | BR-UMA-003, BR-004, BR-006, BR-007, BR-009, BR-012, BR-013, BR-040 | POST /v1/equinos/nn/{id}/regularizar | — | UMA-03-T-U-03 a 10 |
| **Impact Mapping** | RF-001 a RF-090 | RNF-001 a RNF-070 | — | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | — |
| **Data Flow** | RF-001 a RF-090 | RNF-030 a RNF-040 | — | POST /v1/equinos/nn/{id}/regularizar | EquinoRegularizado | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-UC03-001: C4 Model con Regulatory Services como Contenedores Separados

- **Estado**: ✅ Accepted
- **Contexto:** Los servicios regulatorios (SENASA, Stud Book, HOUSHI) son críticos para la regularización y merecen visibilidad propia en la arquitectura.
- **Decisión:** Modelar Regulatory Services como contenedor separado en C4 Level 2, con sus propios componentes (SENASA Validator, StudBook Validator, HOUSHI Validator).
- **Consecuencias:**
  - ✅ Claridad de responsabilidades regulatorias
  - ✅ Fácil evolución independiente de Regulatory Services
  - ✅ Mejor comunicación con stakeholders de compliance
  - ⚠️ Requiere mantener sincronización entre contenedores
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Necesita documentación de interfaces regulatorias

### 16.2. ADR-MA-UC03-002: Event Storming con Focus en Atomic Identity Migration

- **Estado**: ✅ Accepted
- **Contexto:** La migración de DID provisional a definitivo es una operación crítica que debe ser atómica con la transición de estado vital.
- **Decisión:** Incluir eventos de migración (DIDMigrado) y transición (EquinoRegularizado) como parte central del Event Storming, con énfasis en atomicidad.
- **Consecuencias:**
  - ✅ Visibilidad completa del flujo de migración
  - ✅ Identificación temprana de puntos de fallo atómico
  - ✅ Mejor diseño de Unit of Work
  - ⚠️ Event Storming más complejo
  - ⚠️ Requiere expertise en transacciones distribuidas
  - ⚠️ Necesita validación con casos de rollback

### 16.3. ADR-MA-UC03-003: User Journey Maps con 3 Personas Distintas

- **Estado**: ✅ Accepted
- **Contexto:** Coordinador, Veterinario y Propietario tienen necesidades y contextos muy diferentes para regularizar equinos NN.
- **Decisión:** Crear 3 User Journey Maps separados, uno por cada persona, con énfasis en sus pain points específicos.
- **Consecuencias:**
  - ✅ UX optimizada para cada persona
  - ✅ Identificación de pain points específicos
  - ✅ Mejor empatía con usuarios
  - ⚠️ Requiere 3x effort de research
  - ⚠️ Posible inconsistencia entre journeys
  - ⚠️ Necesita validación con usuarios reales de cada tipo

### 16.4. ADR-MA-UC03-004: Domain Storytelling con Focus en Regulatory Compliance

- **Estado**: ✅ Accepted
- **Contexto:** UC03 maneja validaciones regulatorias obligatorias (SENASA, Stud Book, HOUSHI) que requieren compliance estricto.
- **Decisión:** Incluir consideraciones de compliance explícitas en cada historia de dominio, con énfasis en validaciones regulatorias, notificaciones y audit trail.
- **Consecuencias:**
  - ✅ Compliance integrado desde el diseño
  - ✅ Cumplimiento de Ley 14.346, SENASA Res. 211/2019
  - ✅ Mejor comunicación con Legal Counsel
  - ⚠️ Historias más largas y complejas
  - ⚠️ Requiere expertise en regulatory compliance
  - ⚠️ Necesita validación con auditores de compliance

### 16.5. ADR-MA-UC03-005: Example Mapping con Reglas Regulatorias Específicas

- **Estado**: ✅ Accepted
- **Contexto:** UC03 tiene reglas de negocio únicas (deadline 90 días, Legal Hold, validación SENASA/Stud Book, migración DID atómica) que no existen en otros UCs.
- **Decisión:** Crear examples específicos para cada regla regulatoria única de UC03, con énfasis en edge cases de compliance.
- **Consecuencias:**
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD específicos de UC03
  - ✅ Detección temprana de ambigüedades regulatorias
  - ⚠️ Requiere tiempo de workshop con Legal
  - ⚠️ Puede generar muchos examples
  - ⚠️ Necesita mantenimiento con cambios regulatorios

### 16.6. ADR-MA-UC03-006: Impact Mapping con Métricas de Compliance

- **Estado**: ✅ Accepted
- **Contexto:** UC03 tiene objetivos de compliance explícitos (100% validación regulatoria, 95% regularización en deadline) que deben medirse.
- **Decisión:** Incluir métricas de compliance en el Impact Mapping, junto con métricas de negocio tradicionales.
- **Consecuencias:**
  - ✅ Alineación clara con objetivos de compliance
  - ✅ Métricas de éxito de compliance definidas
  - ✅ Priorización basada en impacto regulatorio
  - ⚠️ Requiere participación de Legal Counsel
  - ⚠️ Puede cambiar con cambios regulatorios
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-UC03-007: Data Flow Diagram con Clasificación de Sensibilidad Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** UC03 maneja datos con diferentes niveles de sensibilidad regulatoria (microchip = 🟠 Restringido, UELN = 🟢 Público, denuncia = 🔴 Crítico).
- **Decisión:** Incluir clasificación de sensibilidad regulatoria en cada flujo de datos del DFD, con controles específicos por nivel.
- **Consecuencias:**
  - ✅ Visibilidad de flujos de datos regulatorios
  - ✅ Identificación de puntos de control de compliance
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios regulatorios
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con Legal Counsel y DPO

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-MA-UC03-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Living documentation + CI/CD validation | Tech Lead |
| **RISK-MA-UC03-002** | Event Storming sin participación de Legal Counsel | 3 | 4 | 12 | Workshop obligatorio con Legal + domain experts | Product Owner |
| **RISK-MA-UC03-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research con coordinadores/veterinarios/propietarios + usability testing | UX Designer |
| **RISK-MA-UC03-004** | Example Mapping genera demasiados examples para reglas regulatorias | 3 | 2 | 6 | Priorización de examples críticos + review con Legal | QA Lead |
| **RISK-MA-UC03-005** | Impact Mapping no incluye métricas de compliance | 2 | 4 | 8 | Incluir Legal Counsel en workshop de Impact Mapping | Product Owner |
| **RISK-MA-UC03-006** | Data Flow no considera flujos regulatorios | 3 | 4 | 12 | Incluir Regulatory Services en DFD + validación con Legal | Security Engineer |
| **RISK-MA-UC03-007** | C4 Model no refleja complejidad de migración DID | 2 | 3 | 6 | Documentar DIDMigrator en C4 Components + validation con architects | Architect |
| **RISK-MA-UC03-008** | Domain Storytelling no cubre casos de Legal Hold | 2 | 4 | 8 | Incluir historia específica de Legal Hold + validation con Legal Counsel | Business Analyst |
| **RISK-MA-UC03-009** | Regulatory APIs cambian sin aviso | 3 | 4 | 12 | Versioned integration + monitoring + fallback graceful | Integration Lead |
| **RISK-MA-UC03-010** | Compliance requirements cambian frecuentemente | 3 | 3 | 9 | Regulatory monitoring + flexible architecture | Legal Counsel |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-03) | Requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-03) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-03) | Flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-03) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-03) | Máquina de estados |
| `06_Robustness_Diagram.md` (UMA-03) | Componentes BCE |
| `07_Sequence_Diagram.md` (UMA-03) | Interacciones |
| `08_Final_Class_Design.md` (UMA-03) | Diseño de clases |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Tests basados en ejemplos |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Product_Vision.md` | Objetivos de negocio para Impact Mapping |
| `Stakeholder_Map.md` | Actores para User Journey |
| `09_Cryptographic_Standards.md` | PQC + LTV en Event Storming |
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en Data Flow |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (Ley 14.346, SENASA) |

### 18.3. Estándares y Frameworks Externos

| Estándar/Framework | Autor/Organización | URL | Aplicación |
|--------------------|-------------------|-----|------------|
| **C4 Model** | Simon Brown | https://c4model.com/ | Arquitectura a múltiples niveles |
| **Event Storming** | Alberto Brandolini | https://www.eventstorming.com/ | Descubrimiento de eventos de dominio |
| **User Journey Mapping** | Various | https://www.nngroup.com/articles/customer-journey-mapping/ | Experiencia de usuario |
| **Domain Storytelling** | Henning Schwentner | https://domainstorytelling.org/ | Lenguaje ubicuo |
| **Example Mapping** | Matt Wynne | https://cucumber.io/docs/communication/example-mapping/ | Reglas de negocio con ejemplos |
| **Impact Mapping** | Gojko Adzic | https://impactmapping.org/ | Alineación con negocio |
| **Data Flow Diagrams** | Yourdon & Coad | https://en.wikipedia.org/wiki/Data-flow_diagram | Flujos de datos |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |

### 18.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **C4 Model** | Structurizr, PlantUML, draw.io | Diagramas de arquitectura |
| **Event Storming** | Miro, Mural, sticky notes | Workshops colaborativos |
| **User Journey** | Figma, Miro, UXPressia | Mapas de experiencia |
| **Domain Storytelling** | Egon.io, draw.io | Historias de dominio |
| **Example Mapping** | Cucumber, Jira | Gestión de ejemplos |
| **Impact Mapping** | Miro, Impact Mapping tool | Mapas de impacto |
| **Data Flow** | draw.io, Lucidchart | Diagramas de flujo de datos |
| **Documentation** | Markdown, Git | Versionado de artefactos |
| **Regulatory Compliance** | Custom scripts, Legal review | Validación de compliance |
| **DID Resolution** | KIZUSHI, W3C DID Resolver | Publicación de DID |

---

## 19. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, 3 User Journey Maps (Coordinador, Veterinario, Propietario), 6 Domain Stories, 8 Example Mappings, Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 7 ADRs y 10 riesgos |

---

## 20. Anexos

- **Anexo A:** C4 Model Diagrams en PlantUML (source code)
- **Anexo B:** Event Storming Board en Miro (link)
- **Anexo C:** User Journey Maps en Figma (link)
- **Anexo D:** Domain Storytelling Diagrams en draw.io (source)
- **Anexo E:** Example Mapping Cards (PDF)
- **Anexo F:** Impact Mapping en Miro (link)
- **Anexo G:** Data Flow Diagrams en PlantUML (source code)
- **Anexo H:** C4 Model Specification (https://c4model.com/)
- **Anexo I:** Event Storming Guide (https://www.eventstorming.com/)
- **Anexo J:** User Journey Mapping Guide (https://www.nngroup.com/articles/customer-journey-mapping/)
- **Anexo K:** Domain Storytelling Book (https://domainstorytelling.org/)
- **Anexo L:** Example Mapping Guide (https://cucumber.io/docs/communication/example-mapping/)
- **Anexo M:** Impact Mapping Book (https://impactmapping.org/)
- **Anexo N:** Data Flow Diagrams Guide (https://en.wikipedia.org/wiki/Data-flow_diagram)
- **Anexo O:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo P:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo Q:** GDPR - Protección de Datos
- **Anexo R:** W3C DID Core Specification
- **Anexo S:** ISO 11784/11785 - Microchips de Animales
- **Anexo T:** UELN Standard (WAHO)

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio, compliance y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-03 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-03. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Domain Architects, Legal Counsel, DPOs y Compliance Officers.</i>
</div>