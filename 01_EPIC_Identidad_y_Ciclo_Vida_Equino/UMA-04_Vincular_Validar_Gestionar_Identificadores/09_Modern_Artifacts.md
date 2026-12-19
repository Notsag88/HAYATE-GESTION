# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Product Owners, Business Analysts, UX Designers, Legal Counsel, Compliance Officers y auditores de arquitectura  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC04](#8-event-storming-del-uc04)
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

Este **Modern Artifacts** documento complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema, con énfasis en las particularidades únicas de este UC:

- **CRUD completo** sobre identificadores (vincular, verificar, actualizar, desvincular, re-verificar, consultar historial)
- **Validación regulatoria multi-organismo** (SENASA, Stud Book, FEI) con fallback graceful
- **Re-verificación periódica** automática cada 12 meses con Job Scheduler
- **Desvinculación segura** con justificación obligatoria y soft delete
- **Historial inmutable** (append-only) de todos los cambios
- **Optimistic locking** con campo `version` para prevenir race conditions
- **Integración con UMA-05** para detección de duplicados fuzzy
- **Circuit breakers** para APIs regulatorias
- **6 estados de verificación** del identificador (ciclo de vida completo)
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations

### 1.2. Propósito

1. **Visualizar arquitectura** a múltiples niveles de abstracción (C4 Model)
2. **Descubrir eventos de dominio** y flujos de negocio (Event Storming)
3. **Mapear experiencia de usuario** para 3 personas (User Journey)
4. **Contar historias de dominio** con lenguaje ubicuo (Domain Storytelling)
5. **Ejemplificar reglas de negocio** con casos concretos (Example Mapping)
6. **Alinear objetivos de negocio** con entregables (Impact Mapping)
7. **Documentar flujo de datos** con clasificación de sensibilidad (Data Flow)
8. **Facilitar comunicación** entre negocio, desarrollo, legal y compliance
9. **Servir como herramienta** de descubrimiento y validación
10. **Complementar diagramas UML** tradicionales con perspectivas modernas

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code)
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots regulatorios
- ✅ **User Journey Map** con 3 personas (Coordinador, Veterinario, Propietario)
- ✅ **Domain Storytelling** con 6 historias de dominio específicas de UC04
- ✅ **Example Mapping** con 10 reglas de negocio regulatorias y CRUD
- ✅ **Impact Mapping** con objetivos, actores, impactos y entregables
- ✅ **Data Flow Diagram** con flujos de datos críticos incluyendo validaciones regulatorias
- ✅ **Matriz de artefactos** vs. requisitos
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos de artefactos modernos
- ✅ **10 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagramas UML tradicionales (→ documentos 02-08)
- ❌ Implementación de código (→ repositorio)
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`)
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-04) | **Fuente**: 73 RFs + 71 RNFs |
| `02_Use_Case_Diagram.md` (UMA-04) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-04) | **Complementa**: modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-04) | **Complementa**: máquina de estados |
| `06_Robustness_Diagram.md` (UMA-04) | **Complementa**: componentes BCE |
| `07_Sequence_Diagram.md` (UMA-04) | **Complementa**: interacciones |
| `08_Final_Class_Design.md` (UMA-04) | **Complementa**: diseño de clases |
| `10_UC_Specific_Data_Model.md` | **Evoluciona**: modelo de datos específico |

---

## 2. Metodologías y Estándares Aplicados

### 2.1. C4 Model (Simon Brown)

**Niveles de abstracción:**

| Nivel | Nombre | Audiencia | Propósito |
|-------|--------|-----------|-----------|
| **Level 1** | System Context | Todos los stakeholders | Visión general del sistema y actores externos regulatorios |
| **Level 2** | Container | Arquitectos, DevOps | Tecnologías y contenedores (incluyendo servicios regulatorios) |
| **Level 3** | Component | Desarrolladores | Componentes internos del UMA Engine y CRUD Managers |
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
| **External System** | Rosa | Sistema externo (SENASA, Stud Book, FEI) |
| **Hotspot** | Rojo | Problema o pregunta abierta |
| **Actor** | Stick figure | Quien ejecuta el command |

### 2.3. User Journey Mapping

**Fases:**

1. **Awareness**: Usuario toma conciencia de la necesidad de gestionar identificadores
2. **Consideration**: Usuario evalúa opciones y reúne documentación
3. **Decision**: Usuario decide iniciar la gestión en el sistema
4. **Action**: Usuario ejecuta la acción (vincular, verificar, actualizar, desvincular, re-verificar)
5. **Post-Action**: Usuario recibe confirmación y next steps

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

1. **Why**: Objetivo de negocio y compliance
2. **Who**: Actores que pueden ayudar/obstaculizar
3. **How**: Impactos en comportamiento de actores
4. **What**: Entregables que generan esos impactos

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
| **MA12** | **CRUD Lifecycle** | Ciclo de vida completo de identificadores modelado | Event Storming, Domain Storytelling |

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
| **CRUD Lifecycle** | No modelado | CRUD completo modelado |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```plantuml
@startuml UC04_C4_Context
!include <C4/C4_Context>

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title C4 Level 1 - System Context - UC04

Person(coordinador, "Coordinador de Santuario", "Gestiona identificadores de equinos identificados")
Person(veterinario, "Veterinario", "Vincula y verifica identificadores clínicos")
Person(propietario, "Propietario Verificado", "Actualiza datos propios de identificadores")

System_Ext(senasa, "SENASA", "Validación oficial de microchips y notificación de cambios")
System_Ext(studbook, "Stud Books", "Validación oficial de UELN y notificación de cambios")
System_Ext(fei, "FEI", "Validación oficial de registros FEI")
System_Ext(uma05, "UMA-05", "Motor de detección de duplicados fuzzy")

System(hayate, "HAYATE\n(Incluye motor UMA + CRUD Managers + Regulatory Services)", "Sistema de Gestión Equina Premium con CRUD completo de identificadores")

Rel(coordinador, hayate, "Gestiona identificadores", "Web/Mobile")
Rel(veterinario, hayate, "Vincula/Verifica identificadores", "Clínica")
Rel(propietario, hayate, "Actualiza datos propios", "Portal")

Rel(hayate, senasa, "Valida microchip / Notifica cambios")
Rel(hayate, studbook, "Valida UELN / Notifica cambios")
Rel(hayate, fei, "Valida registro FEI / Notifica cambios")
Rel(hayate, uma05, "Detecta duplicados fuzzy")

@enduml
```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Coordinador de Santuario** | Person | Usuario primario que gestiona identificadores | Vincular, verificar, actualizar, desvincular identificadores |
| **Veterinario** | Person | Profesional clínico que vincula identificadores | Vincular y verificar identificadores clínicos |
| **Propietario Verificado** | Person | Dueño legal del equino | Actualizar datos propios de identificadores |
| **SENASA** | External System | Servicio Nacional de Sanidad y Calidad Agroalimentaria | Validar microchips, recibir notificaciones de cambios |
| **Stud Books** | External System | Registros genealógicos oficiales | Validar UELN, recibir notificaciones de cambios |
| **FEI** | External System | Fédération Équestre Internationale | Validar registros FEI |
| **UMA-05** | External System | Motor de detección de duplicados | Detectar duplicados fuzzy |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium con motor UMA + CRUD Managers + Regulatory Services | Gestionar CRUD completo de identificadores, validación regulatoria, re-verificación periódica, historial inmutable |

### 4.3. Relaciones y Flujos

| Origen | Destino | Relación | Frecuencia | Protocolo |
|--------|---------|----------|------------|-----------|
| **Coordinador** | HAYATE | Gestiona identificadores | Alta (diaria) | HTTPS + Web/Mobile |
| **Veterinario** | HAYATE | Vincula/Verifica identificadores | Media (semanal) | HTTPS + Web/Tablet |
| **Propietario** | HAYATE | Actualiza datos propios | Baja (eventual) | HTTPS + Web |
| **HAYATE** | SENASA | Valida microchip, notifica cambios | Por vinculación/actualización | REST API |
| **HAYATE** | Stud Books | Valida UELN, notifica cambios | Por vinculación/actualización | REST API |
| **HAYATE** | FEI | Valida registro FEI | Por vinculación/actualización | REST API |
| **HAYATE** | UMA-05 | Detecta duplicados fuzzy | Por vinculación | Event-driven + REST |

### 4.4. Límites del Sistema

**Incluido en HAYATE (Motor UMA + CRUD Managers + Regulatory Services):**
- Vinculación de nuevos identificadores con validación regulatoria
- Verificación con organismos externos (SENASA, Stud Book, FEI)
- Actualización de datos permitidos con versionado
- Desvinculación segura con justificación obligatoria
- Re-verificación periódica automática cada 12 meses
- Consulta de historial inmutable
- Emisión de eventos de dominio
- Sellado criptográfico con PQC + LTV
- Notificaciones a stakeholders
- Integración con UMA-05 para detección de duplicados

**Excluido de HAYATE (otros motores/sistemas):**
- Creación de equino identificado (→ **UMA-01**)
- Creación de equino NN (→ **UMA-02**)
- Regularización de identidad (→ **UMA-03**)
- Detección de duplicados (→ **UMA-05**)
- Gestión de genealogía (→ **UMA-11**)
- Pasaporte de Vida (→ **UMA-17**)
- Transiciones de estado vital (→ **UMA-18**)
- Legal Hold management (→ **UMA-20**)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```plantuml
@startuml UC04_C4_Containers
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title C4 Level 2 - Containers - UC04 (HAYATE)

Person(coordinador, "Coordinador de Santuario")
Person(veterinario, "Veterinario")
Person(propietario, "Propietario")

System_Boundary(hayate, "HAYATE System") {
    Container(webapp, "Web Application", "React, TypeScript", "Interfaz web para gestión de identificadores")
    Container(mobileapp, "Mobile Application", "React Native", "App para gestión en campo")
    Container(api, "API Gateway", "NestJS, TypeScript", "REST API para CRUD de identificadores")
    Container(uma, "UMA Engine", "Node.js, TypeScript", "Motor de identidad equina con foco en CRUD de identificadores")
    Container(crud, "CRUD Managers", "Node.js, TypeScript", "Linking, Verifying, Updating, Unlinking, ReVerifying Managers")
    Container(regulatory, "Regulatory Services", "Node.js, TypeScript", "Validación con SENASA/Stud Book/FEI + Circuit Breakers")
    Container(shugo, "SHUGO IAM", "Go, OAuth 2.0", "Autenticación y autorización")
    Container(kizushi, "KIZUSHI", "Rust, gRPC", "Audit trail con PQC + LTV, DID Resolver")
    Container(hito, "HITO", "Node.js, TypeScript", "Gestión de actores humanos y propietarios")
    Container(notify, "NOTIFY", "Node.js, TypeScript", "Notificaciones y alertas de re-verificación")
    Container(omote, "OMOTE", "Node.js, TypeScript", "Portal público y actualización de perfiles")
    Container(uma05, "UMA-05", "Python, TensorFlow", "Detección de duplicados fuzzy con ML")
    Container(scheduler, "Job Scheduler", "Node.js, Bull", "Re-verificación periódica cada 12 meses")
    ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+", "Base de datos principal con RLS + append-only")
    ContainerDb(redis, "Redis", "Redis 7+", "Cache, optimistic locking, rate limiting")
    ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+", "Event streaming")
    ContainerDb(s3, "S3 WORM", "AWS S3", "Almacenamiento inmutable de LTV Archives")
}

System_Ext(senasa, "SENASA API")
System_Ext(studbook, "Stud Book API")
System_Ext(fei, "FEI API")

Rel(coordinador, webapp, "HTTPS")
Rel(veterinario, webapp, "HTTPS")
Rel(propietario, webapp, "HTTPS")
Rel(coordinador, mobileapp, "HTTPS + BLE")
Rel(webapp, api, "HTTPS")
Rel(mobileapp, api, "HTTPS")
Rel(api, uma, "gRPC")
Rel(uma, crud, "gRPC")
Rel(crud, regulatory, "gRPC")
Rel(uma, shugo, "HTTPS")
Rel(uma, kizushi, "gRPC")
Rel(uma, hito, "HTTPS")
Rel(uma, notify, "Kafka")
Rel(uma, omote, "HTTPS")
Rel(uma, uma05, "Event-driven")
Rel(crud, scheduler, "Schedule jobs")
Rel(regulatory, senasa, "HTTPS")
Rel(regulatory, studbook, "HTTPS")
Rel(regulatory, fei, "HTTPS")
Rel(uma, postgres, "SQL")
Rel(uma, redis, "Redis Protocol")
Rel(uma, kafka, "Kafka Protocol")
Rel(uma, s3, "HTTPS")

SHOW_LEGEND()
@enduml

```

### 5.2. Descripción de Contenedores

| Contenedor | Tecnología | Responsabilidad | SLA |
|------------|-----------|-----------------|-----|
| **Web Application** | React, TypeScript, Next.js | Interfaz web para gestión de identificadores | 99.9% uptime |
| **Mobile Application** | React Native | App para gestión en campo | 99.5% uptime |
| **API Gateway** | NestJS, TypeScript, Kong | REST API para CRUD de identificadores | 99.99% uptime |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de gestión de identificadores | 99.99% uptime |
| **CRUD Managers** | Node.js, TypeScript | Managers específicos para cada operación CRUD | 99.99% uptime |
| **Regulatory Services** | Node.js, TypeScript | Validación con SENASA, Stud Book, FEI + Circuit Breakers | 99.9% uptime |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable, DID Resolver, sellado criptográfico | 99.99% uptime |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos y propietarios | 99.9% uptime |
| **NOTIFY** | Node.js, TypeScript | Notificaciones y alertas de re-verificación | 99.5% uptime |
| **OMOTE** | Node.js, TypeScript | Portal público y actualización de perfiles | 99.5% uptime |
| **UMA-05** | Python, TensorFlow | Detección de duplicados fuzzy con ML | 99.5% uptime |
| **Job Scheduler** | Node.js, Bull | Re-verificación periódica cada 12 meses | 99.9% uptime |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID con RLS + append-only | 99.99% uptime |
| **Redis** | Redis 7+ | Cache, sesiones, rate limiting, optimistic locking | 99.9% uptime |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de LTV Archives | 99.999999999% durability |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos |
|--------|---------|-----------|------------|-------|
| **Web App** | API Gateway | HTTPS | Por request | JSON |
| **Mobile App** | API Gateway | HTTPS | Por request | JSON |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf |
| **UMA Engine** | CRUD Managers | gRPC | Por request | Protobuf |
| **CRUD Managers** | Regulatory Services | gRPC | Por request | Protobuf |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf |
| **UMA Engine** | HITO | HTTPS | Por request | JSON |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents |
| **UMA Engine** | OMOTE | HTTPS | Por request | JSON |
| **UMA Engine** | UMA-05 | Event-driven | Por vinculación | CloudEvents |
| **CRUD Managers** | Job Scheduler | REST | Por programación | JSON |
| **Regulatory Services** | SENASA API | HTTPS | Por validación | JSON |
| **Regulatory Services** | Stud Book API | HTTPS | Por validación | JSON |
| **Regulatory Services** | FEI API | HTTPS | Por validación | JSON |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON |
| **UMA Engine** | S3 WORM | HTTPS | Por documento | Binary |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine

```plantuml
@startuml UC04_C4_Components
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 3 - Components - UMA Engine + CRUD Managers + Regulatory Services

Container_Boundary(uma, "UMA Engine") {
    Component(idmgrcoord, "IdentifierManagement\nCoordinator", "TypeScript", "Orquesta todas las operaciones CRUD")
    Component(authval, "Authentication\nValidator", "TypeScript", "Valida tokens JWT con SHUGO")
    Component(authzval, "Authorization\nValidator", "TypeScript", "Valida permisos RBAC/ABAC/ReBAC")
    Component(ownerval, "Owner\nValidator", "TypeScript", "Valida propiedad del equino con HITO")
    Component(equinoval, "Equino\nValidator", "TypeScript", "Valida existencia y estado Activo")
    Component(legalholdval, "Legal Hold\nValidator", "TypeScript", "Valida Legal Hold con HITO/HOUSHI")
    Component(formatval, "Format\nValidator", "TypeScript", "Valida formato por tipo (Strategy)")
    Component(uniqcheck, "Uniqueness\nChecker", "TypeScript", "Verifica unicidad global")
    Component(dupdetect, "Duplicate\nDetector", "TypeScript", "Detecta duplicados fuzzy con UMA-05")
    Component(persistmgr, "Persistence\nManager", "TypeScript", "Persiste datos en PostgreSQL")
    Component(eventpub, "Event\nPublisher", "TypeScript", "Publica eventos en Kafka")
    Component(sealmgr, "Sealing\nManager", "TypeScript", "Sella eventos con PQC + LTV")
    Component(stakeholdernotif, "Stakeholder\nNotifier", "TypeScript", "Notifica a stakeholders")
    Component(justval, "Justification\nValidator", "TypeScript", "Valida justificación de desvinculación")
    Component(versionmgr, "Version\nManager", "TypeScript", "Gestiona optimistic locking")

    Component(equino, "Equino\nAggregate", "TypeScript", "Aggregate Root del dominio")
    Component(identif, "Identificador\nEntity", "TypeScript", "Entity principal de identificadores")
    Component(historial, "HistorialIdentificadores\nEntity", "TypeScript", "Entity append-only")
    Component(alerta, "AlertaReVerificacion\nEntity", "TypeScript", "Entity de alertas")
    Component(solicitud, "SolicitudReVerificacion\nEntity", "TypeScript", "Entity de solicitudes")

    Component(tipoid, "TipoIdentificador\nVO", "TypeScript", "VO tipo de identificador")
    Component(estadoverif, "EstadoVerificacion\nVO", "TypeScript", "VO estado de verificación")
    Component(microchip, "Microchip\nVO", "TypeScript", "VO microchip ISO 11784/11785")
    Component(ueln, "UELN\nVO", "TypeScript", "VO UELN")
    Component(justdesv, "JustificacionDesvinculacion\nVO", "TypeScript", "VO justificación")
    Component(firma, "FirmaHibrida\nVO", "TypeScript", "VO firma PQC")
}

Container_Boundary(crud, "CRUD Managers") {
    Component(linkmgr, "Linking\nManager", "TypeScript", "Gestiona vinculación")
    Component(verifymgr, "Verifying\nManager", "TypeScript", "Gestiona verificación")
    Component(updatemgr, "Updating\nManager", "TypeScript", "Gestiona actualización")
    Component(unlinkmgr, "Unlinking\nManager", "TypeScript", "Gestiona desvinculación")
    Component(reverifymgr, "ReVerifying\nManager", "TypeScript", "Gestiona re-verificación")
    Component(histmgr, "History\nManager", "TypeScript", "Gestiona historial inmutable")
}

Container_Boundary(regulatory, "Regulatory Services") {
    Component(microchipval, "Microchip\nValidator", "TypeScript", "Valida formato microchip")
    Component(uelnval, "UELN\nValidator", "TypeScript", "Valida formato UELN")
    Component(senasaval, "SENASA\nValidator", "TypeScript", "Valida con SENASA API")
    Component(studbookval, "StudBook\nValidator", "TypeScript", "Valida con Stud Book API")
    Component(feival, "FEI\nValidator", "TypeScript", "Valida con FEI API")
}

Container(api, "API Gateway", "NestJS")
Container(shugo, "SHUGO IAM", "Go")
Container(kizushi, "KIZUSHI", "Rust")
Container(hito, "HITO", "Node.js")
Container(notify, "NOTIFY", "Node.js")
Container(omote, "OMOTE", "Node.js")
Container(uma05, "UMA-05", "Python")
Container(scheduler, "Job Scheduler", "Node.js")
ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+")
ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+")
ContainerDb(s3, "S3 WORM", "AWS S3")
System_Ext(senasa, "SENASA API")
System_Ext(studbook, "Stud Book API")
System_Ext(fei, "FEI API")

Rel(api, idmgrcoord, "CRUD operations")
Rel(idmgrcoord, authval, "validateToken()")
Rel(idmgrcoord, authzval, "checkPermission()")
Rel(idmgrcoord, ownerval, "validateOwner()")
Rel(idmgrcoord, equinoval, "validateEquino()")
Rel(idmgrcoord, legalholdval, "validateLegalHold()")
Rel(idmgrcoord, formatval, "validateFormat()")
Rel(idmgrcoord, uniqcheck, "checkUniqueness()")
Rel(idmgrcoord, dupdetect, "detectDuplicates()")
Rel(idmgrcoord, linkmgr, "linkIdentifier()")
Rel(idmgrcoord, verifymgr, "verifyIdentifier()")
Rel(idmgrcoord, updatemgr, "updateIdentifier()")
Rel(idmgrcoord, unlinkmgr, "unlinkIdentifier()")
Rel(idmgrcoord, reverifymgr, "reVerifyIdentifier()")
Rel(idmgrcoord, histmgr, "queryHistory()")
Rel(idmgrcoord, persistmgr, "persistData()")
Rel(idmgrcoord, eventpub, "publishEvents()")
Rel(idmgrcoord, sealmgr, "sealEvents()")
Rel(idmgrcoord, stakeholdernotif, "notifyStakeholders()")

Rel(formatval, microchipval, "validateMicrochip()")
Rel(formatval, uelnval, "validateUELN()")

Rel(verifymgr, senasaval, "validateMicrochip()")
Rel(verifymgr, studbookval, "validateUELN()")
Rel(verifymgr, feival, "validateRegistroFEI()")

Rel(reverifymgr, senasaval, "reValidateMicrochip()")
Rel(reverifymgr, studbookval, "reValidateUELN()")
Rel(reverifymgr, feival, "reValidateRegistroFEI()")

Rel(unlinkmgr, justval, "validateJustification()")
Rel(linkmgr, versionmgr, "incrementVersion()")
Rel(updatemgr, versionmgr, "incrementVersion()")
Rel(unlinkmgr, versionmgr, "incrementVersion()")

Rel(senasaval, senasa, "REST API")
Rel(studbookval, studbook, "REST API")
Rel(feival, fei, "REST API")

Rel(authval, shugo, "OIDC introspection")
Rel(authzval, shugo, "RBAC/ABAC check")
Rel(ownerval, hito, "validateOwner()")
Rel(legalholdval, hito, "validateLegalHold()")
Rel(dupdetect, uma05, "detectDuplicates()")
Rel(persistmgr, postgres, "INSERT/UPDATE")
Rel(eventpub, kafka, "publish(topic, event)")
Rel(sealmgr, kizushi, "sealEvent()")
Rel(sealmgr, s3, "storeInWORM()")
Rel(stakeholdernotif, notify, "notifyOwner/Coordinator")
Rel(stakeholdernotif, senasa, "notifyChanges()")
Rel(stakeholdernotif, studbook, "notifyChanges()")
Rel(stakeholdernotif, fei, "notifyChanges()")
Rel(stakeholdernotif, omote, "updatePublicProfile()")
Rel(reverifymgr, scheduler, "scheduleReVerification()")

SHOW_LEGEND()
@enduml

```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA |
|------------|-----------------|--------------|-----|
| **IdentifierManagementCoordinator** | Orquestar todas las operaciones CRUD | Todos los demás componentes | < 2500ms total |
| **AuthenticationValidator** | Validar autenticación con SHUGO | SHUGO IAM | < 50ms |
| **AuthorizationValidator** | Validar permisos RBAC/ABAC/ReBAC | SHUGO IAM | < 50ms |
| **OwnerValidator** | Validar propiedad del equino con HITO | HITO | < 100ms |
| **EquinoValidator** | Validar existencia y estado Activo del equino | PostgreSQL | < 30ms |
| **LegalHoldValidator** | Validar Legal Hold con HITO/HOUSHI | HITO, HOUSHI | < 100ms |
| **FormatValidator** | Validar formato de identificadores por tipo (Strategy) | MicrochipValidator, UELNValidator | < 10ms |
| **UniquenessChecker** | Verificar unicidad global de identificadores | PostgreSQL | < 20ms |
| **DuplicateDetector** | Detectar duplicados fuzzy con UMA-05 | UMA-05 | < 500ms |
| **LinkingManager** | Gestionar vinculación de identificadores | IdentificadorRepository, HistorialRepository, VersionManager | < 100ms |
| **VerifyingManager** | Gestionar verificación con organismos | SENASAValidator, StudBookValidator, FEIValidator | < 2000ms |
| **UpdatingManager** | Gestionar actualización de datos | IdentificadorRepository, HistorialRepository, VersionManager | < 100ms |
| **UnlinkingManager** | Gestionar desvinculación segura | JustificationValidator, IdentificadorRepository, HistorialRepository, VersionManager | < 200ms |
| **ReVerifyingManager** | Gestionar re-verificación periódica | SENASAValidator, StudBookValidator, FEIValidator, JobScheduler | < 2000ms |
| **HistoryManager** | Gestionar historial inmutable | HistorialRepository, SealingManager | < 50ms |
| **PersistenceManager** | Persistir datos en PostgreSQL con ACID | PostgreSQL | < 80ms |
| **EventPublisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms |
| **SealingManager** | Sellar eventos con PQC + LTV en KIZUSHI | KIZUSHI, S3 | < 500ms |
| **StakeholderNotifier** | Notificar a stakeholders | NOTIFY, SENASA, Stud Book, FEI, OMOTE | < 500ms |
| **JustificationValidator** | Validar justificación de desvinculación | — | < 10ms |
| **VersionManager** | Gestionar optimistic locking | PostgreSQL | < 10ms |
| **MicrochipValidator** | Validar formato de microchip (ISO 11784/11785) | — | < 5ms |
| **UELNValidator** | Validar formato de UELN | — | < 5ms |
| **SENASAValidator** | Validar con SENASA API | SENASA | < 2000ms |
| **StudBookValidator** | Validar con Stud Book API | Stud Book | < 2000ms |
| **FEIValidator** | Validar con FEI API | FEI | < 2000ms |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **Equino Aggregate** | Aggregate Root | Controlar todas las operaciones CRUD sobre identificadores | 22 invariantes |
| **Identificador Entity** | Entity | Representar identificador único | 8 invariantes |
| **HistorialIdentificadores Entity** | Entity | Representar historial inmutable | 5 invariantes |
| **OrganismoCertificador Entity** | Entity | Representar organismo certificador | 4 invariantes |
| **AlertaReVerificacion Entity** | Entity | Representar alerta de re-verificación | 4 invariantes |
| **SolicitudReVerificacion Entity** | Entity | Representar solicitud de re-verificación | 4 invariantes |
| **TipoIdentificador VO** | Value Object | Representar tipo de identificador | Formato válido |
| **EstadoVerificacion VO** | Value Object | Representar estado de verificación | 6 estados válidos |
| **Microchip VO** | Value Object | Representar microchip ISO 11784/11785 | 15 dígitos + checksum Luhn |
| **UELN VO** | Value Object | Representar UELN | 15 chars alfanuméricos |
| **RegistroSENASA VO** | Value Object | Representar registro SENASA | Formato SEN-YYYY-NNNNN |
| **RegistroFEI VO** | Value Object | Representar registro FEI | Formato FEI-XXX-NNNNN |
| **RegistroStudBook VO** | Value Object | Representar registro Stud Book | Formato específico |
| **JustificacionDesvinculacion VO** | Value Object | Representar justificación de desvinculación | Mín 50 caracteres |
| **FirmaHibrida VO** | Value Object | Representar firma PQC | Ed25519 + ML-DSA-65 |
| **AtributoVersionado VO** | Value Object | Representar atributo versionado | Versión >= 0 |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del IdentifierManagementCoordinator

```plantuml
@startuml UC04_C4_Code
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 4: Code — IdentifierManagementCoordinatorService (疾風)

package "application/services" {
    class IdentifierManagementCoordinatorService {
        - equinoRepo: EquinoRepository
        - identificadorRepo: IdentificadorRepository
        - historialRepo: HistorialRepository
        - authVal: AuthenticationValidator
        - authzVal: AuthorizationValidator
        - ownerVal: OwnerValidator
        - equinoVal: EquinoValidator
        - legalHoldVal: LegalHoldValidator
        - formatVal: FormatValidator
        - uniqCheck: UniquenessChecker
        - dupDetect: DuplicateDetector
        - linkMgr: LinkingManager
        - verifyMgr: VerifyingManager
        - updateMgr: UpdatingManager
        - unlinkMgr: UnlinkingManager
        - reVerifyMgr: ReVerifyingManager
        - histMgr: HistoryManager
        - persistMgr: PersistenceManager
        - eventPub: EventPublisher
        - sealmgr: SealingManager
        - stakeholderNotif: StakeholderNotifier
        - uow: UnitOfWork
        + vincularIdentificador(equinoId: UUID, command: VincularIdentificadorCommand, actor: ActorContext): Promise<Result<IdentificadorResponse, Error>>
        + verificarIdentificador(equinoId: UUID, identificadorId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + actualizarIdentificador(equinoId: UUID, identificadorId: UUID, command: ActualizarIdentificadorCommand, actor: ActorContext): Promise<Result<void, Error>>
        + desvincularIdentificador(equinoId: UUID, identificadorId: UUID, justificacion: string, actor: ActorContext): Promise<Result<void, Error>>
        + solicitarReVerificacion(equinoId: UUID, identificadorId: UUID, tipo: TipoSolicitud, actor: ActorContext): Promise<Result<SolicitudReVerificacion, Error>>
        + consultarHistorial(equinoId: UUID, filtros: FiltrosHistorial, actor: ActorContext): Promise<Result<HistorialResponse, Error>>
    }
}

package "application/services" {
    class LinkingManagerService {
        - identificadorRepo: IdentificadorRepository
        - historialRepo: HistorialRepository
        - versionMgr: VersionManager
        + linkIdentifier(equino: Equino, command: VincularIdentificadorCommand): Result<Identificador, Error>
    }
    
    class VerifyingManagerService {
        - senasaVal: SENASAValidator
        - studbookVal: StudBookValidator
        - feiVal: FEIValidator
        + verifyIdentifier(identificador: Identificador, organismo: Organismo): Promise<Result<VerificacionResponse, Error>>
    }
    
    class UpdatingManagerService {
        - identificadorRepo: IdentificadorRepository
        - historialRepo: HistorialRepository
        - versionMgr: VersionManager
        + updateIdentifier(identificador: Identificador, command: ActualizarIdentificadorCommand): Result<void, Error>
    }
    
    class UnlinkingManagerService {
        - identificadorRepo: IdentificadorRepository
        - historialRepo: HistorialRepository
        - versionMgr: VersionManager
        - justVal: JustificationValidator
        + unlinkIdentifier(equino: Equino, identificador: Identificador, justificacion: JustificacionDesvinculacion): Result<void, Error>
        - validateSafeUnlink(equino: Equino, identificador: Identificador): Result<void, Error>
    }
    
    class ReVerifyingManagerService {
        - identificadorRepo: IdentificadorRepository
        - senasaVal: SENASAValidator
        - studbookVal: StudBookValidator
        - feiVal: FEIValidator
        - jobScheduler: JobSchedulerClient
        + schedulePeriodicReVerification(): Promise<Result<void, Error>>
        + executePeriodicReVerification(): Promise<Result<void, Error>>
        + requestOnDemandReVerification(equinoId: UUID, identificadorId: UUID, actorDID: DID): Promise<Result<SolicitudReVerificacion, Error>>
        + processReVerificationResult(identificadorId: UUID, resultado: ResultadoReVerificacion): Promise<Result<void, Error>>
    }
}

package "application/services" {
    class FormatValidatorService {
        - microchipVal: MicrochipValidator
        - uelnVal: UELNValidator
        - senasaFormatVal: SENASAFormatValidator
        - feiFormatVal: FEIFormatValidator
        - studbookFormatVal: StudBookFormatValidator
        + validate(tipo: TipoIdentificador, valor: string): Result<void, Error>
        - getValidator(tipo: TipoIdentificador): Validator
    }
    
    class SENASAValidatorService {
        - senasaClient: SENASAHttpClient
        - circuitBreaker: CircuitBreaker
        + validateMicrochip(microchip: Microchip): Promise<Result<VerificacionResponse, Error>>
    }
}

package "domain/entities" {
    class Equino {
        - id: UUID
        - didDefinitivo: DIDDefinitivo
        - estadoVital: EstadoVital
        - version: number
        + static load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>>
        + vincularIdentificador(command: VincularIdentificadorCommand): Result<Identificador, Error>
        + verificarIdentificador(id: UUID, organismo: Organismo): Result<void, Error>
        + actualizarIdentificador(id: UUID, command: ActualizarIdentificadorCommand): Result<void, Error>
        + desvincularIdentificador(id: UUID, justificacion: JustificacionDesvinculacion): Result<void, Error>
    }
    
    class Identificador {
        - id: UUID
        - tipo: TipoIdentificador
        - valor: string
        - estadoVerificacion: EstadoVerificacion
        - version: number
        - activo: boolean
        + static crear(command: VincularIdentificadorCommand): Result<Identificador, Error>
        + verificar(organismo: Organismo): Result<void, Error>
        + actualizar(command: ActualizarIdentificadorCommand): Result<void, Error>
        + desvincular(justificacion: JustificacionDesvinculacion): Result<void, Error>
    }
}

package "domain/value-objects" {
    class TipoIdentificador {
        - valor: TipoIdentificadorEnum
        + static crear(valor: TipoIdentificadorEnum): Result<TipoIdentificador, Error>
        + validar(): boolean
    }
    
    class EstadoVerificacion {
        - valor: EstadoVerificacionEnum
        + static crear(valor: EstadoVerificacionEnum): Result<EstadoVerificacion, Error>
        + esVerificado(): boolean
        + esPendiente(): boolean
        + haFallado(): boolean
    }
    
    class Microchip {
        - numero: string
        + static crear(numero: string): Result<Microchip, Error>
        + validar(): boolean
        + validarChecksumLuhn(): boolean
    }
    
    class UELN {
        - codigo: string
        + static crear(codigo: string): Result<UELN, Error>
        + validar(): boolean
    }
    
    class JustificacionDesvinculacion {
        - texto: string
        - actorDID: DID
        - fecha: DateTime
        + static crear(texto: string, actorDID: DID): Result<JustificacionDesvinculacion, Error>
        + validar(): boolean
        + tieneLongitudMinima(): boolean
    }
}

package "domain/events" {
    class IdentificadorVinculado {
        + equinoId: UUID
        + identificadorId: UUID
        + tipo: TipoIdentificador
        + valor: string
        + timestamp: DateTime
        + toCloudEvent(): CloudEvent
    }
    
    class IdentificadorVerificado {
        + equinoId: UUID
        + identificadorId: UUID
        + organismo: Organismo
        + fechaVerificacion: DateTime
        + timestamp: DateTime
        + toCloudEvent(): CloudEvent
    }
    
    class IdentificadorActualizado {
        + equinoId: UUID
        + identificadorId: UUID
        + camposActualizados: string[]
        + datosAnteriores: JSONB
        + datosNuevos: JSONB
        + timestamp: DateTime
        + toCloudEvent(): CloudEvent
    }
    
    class IdentificadorDesvinculado {
        + equinoId: UUID
        + identificadorId: UUID
        + tipo: TipoIdentificador
        + valor: string
        + justificacion: JustificacionDesvinculacion
        + timestamp: DateTime
        + toCloudEvent(): CloudEvent
    }
    
    class IdentificadorReVerificado {
        + equinoId: UUID
        + identificadorId: UUID
        + tipo: TipoSolicitud
        + resultado: ResultadoReVerificacion
        + fechaReVerificacion: DateTime
        + timestamp: DateTime
        + toCloudEvent(): CloudEvent
    }
}

IdentifierManagementCoordinatorService --> Equino : "loads & updates"
IdentifierManagementCoordinatorService --> LinkingManagerService : "uses"
IdentifierManagementCoordinatorService --> VerifyingManagerService : "uses"
IdentifierManagementCoordinatorService --> UpdatingManagerService : "uses"
IdentifierManagementCoordinatorService --> UnlinkingManagerService : "uses"
IdentifierManagementCoordinatorService --> ReVerifyingManagerService : "uses"
IdentifierManagementCoordinatorService --> FormatValidatorService : "uses"

Equino --> Identificador : "has 0..*"
Equino --> TipoIdentificador : "uses"
Equino --> EstadoVerificacion : "uses"
Identificador --> TipoIdentificador : "has"
Identificador --> EstadoVerificacion : "has"
Identificador --> Microchip : "can be"
Identificador --> UELN : "can be"
Identificador --> JustificacionDesvinculacion : "desvinculated with"

Equino ..> IdentificadorVinculado : "emits"
Equino ..> IdentificadorVerificado : "emits"
Equino ..> IdentificadorActualizado : "emits"
Equino ..> IdentificadorDesvinculado : "emits"
Equino ..> IdentificadorReVerificado : "emits"

VerifyingManagerService --> SENASAValidatorService : "uses"
SENASAValidatorService --> senasaClient : "uses"

@enduml
```

### 7.2. Estructura de Código

```
src/
├── domain/
│   ├── entities/
│   │   ├── equino.entity.ts
│   │   ├── identificador.entity.ts
│   │   ├── historial-identificadores.entity.ts
│   │   ├── organismo-certificador.entity.ts
│   │   ├── alerta-reverificacion.entity.ts
│   │   └── solicitud-reverificacion.entity.ts
│   ├── value-objects/
│   │   ├── tipo-identificador.vo.ts
│   │   ├── estado-verificacion.vo.ts
│   │   ├── microchip.vo.ts
│   │   ├── ueln.vo.ts
│   │   ├── registro-senasa.vo.ts
│   │   ├── registro-fei.vo.ts
│   │   ├── registro-studbook.vo.ts
│   │   ├── justificacion-desvinculacion.vo.ts
│   │   ├── firma-hibrida.vo.ts
│   │   └── atributo-versionado.vo.ts
│   ├── events/
│   │   ├── identificador-vinculado.event.ts
│   │   ├── identificador-verificado.event.ts
│   │   ├── identificador-actualizado.event.ts
│   │   ├── identificador-desvinculado.event.ts
│   │   └── identificador-reverificado.event.ts
│   ├── ports/
│   │   ├── identificador-repository.port.ts
│   │   ├── historial-repository.port.ts
│   │   ├── regulatory-validator.port.ts
│   │   └── legal-hold-resolver.port.ts
│   └── base/
│       ├── aggregate-root.ts
│       ├── entity.ts
│       ├── value-object.ts
│       ├── domain-event.ts
│       └── result.ts
├── application/
│   ├── services/
│   │   ├── identifier-management-coordinator.service.ts
│   │   ├── authentication-validator.service.ts
│   │   ├── authorization-validator.service.ts
│   │   ├── owner-validator.service.ts
│   │   ├── equino-validator.service.ts
│   │   ├── legal-hold-validator.service.ts
│   │   ├── format-validator.service.ts
│   │   ├── microchip-validator.service.ts
│   │   ├── ueln-validator.service.ts
│   │   ├── senasa-validator.service.ts
│   │   ├── studbook-validator.service.ts
│   │   ├── fei-validator.service.ts
│   │   ├── uniqueness-checker.service.ts
│   │   ├── duplicate-detector.service.ts
│   │   ├── linking-manager.service.ts
│   │   ├── verifying-manager.service.ts
│   │   ├── updating-manager.service.ts
│   │   ├── unlinking-manager.service.ts
│   │   ├── re-verifying-manager.service.ts
│   │   ├── history-manager.service.ts
│   │   ├── persistence-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   ├── sealing-manager.service.ts
│   │   ├── stakeholder-notifier.service.ts
│   │   ├── justification-validator.service.ts
│   │   └── version-manager.service.ts
│   ├── dtos/
│   │   ├── vincular-identificador.command.ts
│   │   ├── actualizar-identificador.command.ts
│   │   ├── identificador-response.dto.ts
│   │   └── historial-response.dto.ts
│   ├── factories/
│   │   ├── identificador-factory.ts
│   │   ├── historial-factory.ts
│   │   └── organismo-factory.ts
│   └── specifications/
│       ├── formato-valido.specification.ts
│       ├── unicidad-global.specification.ts
│       ├── desvinculacion-segura.specification.ts
│       └── justificacion-suficiente.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   ├── postgresql-equino.repository.ts
│   │   ├── postgresql-identificador.repository.ts
│   │   └── postgresql-historial.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   ├── adapters/
│   │   ├── senasa-regulatory.validator.ts
│   │   ├── studbook-regulatory.validator.ts
│   │   ├── fei-regulatory.validator.ts
│   │   ├── kizushi-sealing.manager.ts
│   │   └── uma05-duplicate.detector.ts
│   ├── clients/
│   │   ├── senasa.http-client.ts
│   │   ├── studbook.http-client.ts
│   │   ├── fei.http-client.ts
│   │   ├── shugo.http-client.ts
│   │   ├── hito.http-client.ts
│   │   ├── notify.http-client.ts
│   │   ├── omote.http-client.ts
│   │   ├── uma05.http-client.ts
│   │   └── job-scheduler.http-client.ts
│   └── schedulers/
│       └── re-verificacion.scheduler.ts
└── interface/
    ├── controllers/
    │   └── identificador.controller.ts
    └── adapters/
        ├── webform.adapter.ts
        └── mobileapp.adapter.ts
```

---

## 8. Event Storming del UC04

### 8.1. Diagrama de Event Storming

```plantuml
@startuml UC04_Event_Storming
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

skinparam rectangle {
    BackgroundColor<<Command>> #DCEEFF
    BorderColor<<Command>> #2B6CB0
    BackgroundColor<<Event>> #FEEBC8
    BorderColor<<Event>> #C05621
    BackgroundColor<<Aggregate>> #FEFCBF
    BorderColor<<Aggregate>> #B7791F
    BackgroundColor<<Policy>> #E9D8FD
    BorderColor<<Policy>> #6B46C1
    BackgroundColor<<ReadModel>> #C6F6D5
    BorderColor<<ReadModel>> #2F855A
    BackgroundColor<<System>> #EDF2F7
    BorderColor<<System>> #4A5568
    BackgroundColor<<Hotspot>> #FED7D7
    BorderColor<<Hotspot>> #C53030
}

title Event Storming - UC04: Gestionar Identificadores

' ===== ACTORES =====
actor "Coordinador" as Coord
actor "Veterinario" as Vet
actor "Propietario" as Prop
actor "Job Scheduler" as Scheduler

' ===== COMMANDS =====
rectangle "Vincular Identificador" as CmdVincular <<Command>>
rectangle "Verificar Identificador" as CmdVerificar <<Command>>
rectangle "Actualizar Identificador" as CmdActualizar <<Command>>
rectangle "Desvincular Identificador" as CmdDesvincular <<Command>>
rectangle "Solicitar Re-verificación" as CmdReVerificar <<Command>>
rectangle "Consultar Historial" as CmdHistorial <<Command>>
rectangle "Trigger Re-verificación Periódica" as CmdTrigger <<Command>>

' ===== EVENTS =====
rectangle "IdentificadorVinculado" as EvtVinculado <<Event>>
rectangle "IdentificadorVerificado" as EvtVerificado <<Event>>
rectangle "IdentificadorActualizado" as EvtActualizado <<Event>>
rectangle "IdentificadorDesvinculado" as EvtDesvinculado <<Event>>
rectangle "IdentificadorReVerificado" as EvtReVerificado <<Event>>
rectangle "ReVerificacionFallida" as EvtReVerifFallida <<Event>>
rectangle "DuplicadoFuzzyDetectado" as EvtDuplicado <<Event>>
rectangle "OrganismoNoDisponible" as EvtOrgNoDisp <<Event>>

' ===== AGGREGATES =====
rectangle "Equino" as AggEquino <<Aggregate>>
rectangle "Identificador" as AggIdentif <<Aggregate>>
rectangle "HistorialIdentificadores" as AggHistorial <<Aggregate>>

' ===== POLICIES =====
rectangle "Validar Formato ISO 11784/11785" as PolFormato <<Policy>>
rectangle "Verificar Unicidad Global" as PolUnicidad <<Policy>>
rectangle "Detectar Duplicados Fuzzy (UMA-05)" as PolDuplicados <<Policy>>
rectangle "Validar con SENASA/Stud Book/FEI" as PolRegulatoria <<Policy>>
rectangle "Fallback Graceful si API falla" as PolFallback <<Policy>>
rectangle "Programar Re-verificación cada 12 meses" as PolReVerif <<Policy>>
rectangle "Validar Desvinculación Segura" as PolDesvinculacion <<Policy>>
rectangle "Preservar Historial Append-Only" as PolHistorial <<Policy>>
rectangle "Optimistic Locking" as PolLocking <<Policy>>

' ===== READ MODELS =====
rectangle "Lista de Identificadores del Equino" as RMLista <<ReadModel>>
rectangle "Historial de Cambios" as RMHistorial <<ReadModel>>
rectangle "Estado de Verificación" as RMEstado <<ReadModel>>
rectangle "Alertas de Re-verificación" as RMAlertas <<ReadModel>>

' ===== EXTERNAL SYSTEMS =====
rectangle "SENASA API" as SENASA <<System>>
rectangle "Stud Book API" as StudBook <<System>>
rectangle "FEI API" as FEI <<System>>
rectangle "UMA-05" as UMA05 <<System>>
rectangle "KIZUSHI" as KIZUSHI <<System>>
rectangle "NOTIFY" as NOTIFY <<System>>
rectangle "OMOTE" as OMOTE <<System>>

' ===== HOTSPOTS =====
rectangle "¿Qué pasa si SENASA/Stud Book/FEI fallan?" as Hot1 <<Hotspot>>
rectangle "¿Cómo garantizar append-only del historial?" as Hot2 <<Hotspot>>
rectangle "¿Cómo manejar re-verificación masiva?" as Hot3 <<Hotspot>>
rectangle "¿Cómo prevenir desvinculación accidental?" as Hot4 <<Hotspot>>

' ===== FLUJO PRINCIPAL: VINCULACIÓN =====
Coord --> CmdVincular
CmdVincular --> AggEquino : "load()"
AggEquino --> PolFormato : "validate()"
PolFormato --> AggIdentif : "create()"
AggIdentif --> PolUnicidad : "check()"
PolUnicidad --> PolDuplicados : "detect()"
PolDuplicados --> UMA05 : "query()"
UMA05 --> EvtDuplicado : "if duplicate"
EvtDuplicado --> AggIdentif : "flag for review"
AggIdentif --> PolRegulatoria : "verify()"
PolRegulatoria --> SENASA : "validateMicrochip()"
PolRegulatoria --> StudBook : "validateUELN()"
PolRegulatoria --> FEI : "validateRegistroFEI()"
SENASA --> EvtOrgNoDisp : "if timeout"
EvtOrgNoDisp --> PolFallback : "continue with flag"
PolFallback --> AggIdentif : "mark as pending_verification"
AggIdentif --> EvtVinculado : "emit"
EvtVinculado --> AggHistorial : "append"
AggHistorial --> PolHistorial : "enforce append-only"
PolHistorial --> KIZUSHI : "seal with PQC"
KIZUSHI --> NOTIFY : "notify stakeholders"
NOTIFY --> SENASA : "notify vinculación"
NOTIFY --> StudBook : "notify vinculación"
NOTIFY --> OMOTE : "update public profile"

' ===== FLUJO: RE-VERIFICACIÓN PERIÓDICA =====
Scheduler --> CmdTrigger : "every 12 months"
CmdTrigger --> AggIdentif : "findAllWithReVerificacionVencida()"
AggIdentif --> PolReVerif : "schedule"
PolReVerif --> SENASA : "re-validate"
PolReVerif --> StudBook : "re-validate"
PolReVerif --> FEI : "re-validate"
SENASA --> EvtReVerificado : "if success"
EvtReVerificado --> AggIdentif : "update fechaVerificacion"
AggIdentif --> PolReVerif : "schedule next (+12 months)"
SENASA --> EvtReVerifFallida : "if failure"
EvtReVerifFallida --> NOTIFY : "alert coordinator"

' ===== FLUJO: DESVINCULACIÓN =====
Coord --> CmdDesvincular
CmdDesvincular --> AggIdentif : "load()"
AggIdentif --> PolDesvinculacion : "validate safe unlink"
PolDesvinculacion --> AggEquino : "check other verified IDs"
AggEquino --> PolLocking : "check version"
PolLocking --> AggIdentif : "soft delete"
AggIdentif --> EvtDesvinculado : "emit"
EvtDesvinculado --> AggHistorial : "append with justificacion"
AggHistorial --> KIZUSHI : "seal"
KIZUSHI --> NOTIFY : "notify stakeholders"
NOTIFY --> SENASA : "notify desvinculación"

' ===== FLUJO: ACTUALIZACIÓN =====
Prop --> CmdActualizar
CmdActualizar --> AggIdentif : "load()"
AggIdentif --> PolLocking : "check version"
PolLocking --> AggIdentif : "update allowed fields"
AggIdentif --> EvtActualizado : "emit"
EvtActualizado --> AggHistorial : "append with version anterior"
AggHistorial --> KIZUSHI : "seal"
KIZUSHI --> OMOTE : "update public profile"

' ===== FLUJO: CONSULTA HISTORIAL =====
Coord --> CmdHistorial
CmdHistorial --> AggHistorial : "query with filters"
AggHistorial --> RMHistorial : "return"
RMHistorial --> Coord : "display"

' ===== READ MODELS =====
AggIdentif --> RMLista : "update"
AggIdentif --> RMEstado : "update"
AggIdentif --> RMAlertas : "update"

note right of Hot1
  **Hotspot 1:**
  Fallback graceful con flag
  pending_verification
  Circuit breaker pattern
end note

note right of Hot2
  **Hotspot 2:**
  Triggers de BD
  Append-only enforcement
  KIZUSHI WORM storage
end note

note right of Hot3
  **Hotspot 3:**
  Batch processing
  Distributed scheduler
  Retry logic
end note

note right of Hot4
  **Hotspot 4:**
  Validación de único ID verificado
  Justificación obligatoria (mín 50 chars)
  Soft delete (no hard delete)
end note

@enduml

```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **IdentificadorVinculado** | Identificador | Vincular Identificador | KIZUSHI, NOTIFY, OMOTE, UMA-05 |
| **IdentificadorVerificado** | Identificador | Verificar Identificador | KIZUSHI, NOTIFY |
| **IdentificadorActualizado** | Identificador | Actualizar Identificador | KIZUSHI, NOTIFY, OMOTE |
| **IdentificadorDesvinculado** | Identificador | Desvincular Identificador | KIZUSHI, NOTIFY, OMOTE, SENASA, Stud Book, FEI |
| **IdentificadorReVerificado** | Identificador | Trigger Re-verificación Periódica | KIZUSHI, NOTIFY |
| **ReVerificacionFallida** | Identificador | Trigger Re-verificación Periódica | NOTIFY |
| **DuplicadoFuzzyDetectado** | Identificador | Vincular Identificador | UMA-05, Review System |
| **OrganismoNoDisponible** | Identificador | Verificar Identificador | Fallback System |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **Hot1: APIs Regulatorias Caen** | SENASA/Stud Book/FEI pueden fallar o tener latencia alta | Circuit breaker + fallback graceful + flag pending_verification |
| **Hot2: Append-Only del Historial** | El historial debe ser inmutable para compliance | Triggers de BD + KIZUSHI WORM storage |
| **Hot3: Re-verificación Masiva** | Job scheduler debe procesar miles de identificadores | Batch processing + distributed scheduler + retry logic |
| **Hot4: Desvinculación Accidental** | Evitar desvinculaciones accidentales del único ID verificado | Validación estricta + justificación obligatoria + soft delete |
| **Hot5: Race Conditions** | Múltiples coordinadores pueden gestionar el mismo identificador | Optimistic locking con campo version |
| **Hot6: Duplicados Fuzzy** | Detección de duplicados con score 0.80-0.95 requiere revisión manual | Flag for review + 24h timeout + manual process |

---

## 9. User Journey Map

### 9.1. Journey del Coordinador de Santuario

```plantuml
@startuml UC04_Journey_Coordinador
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map - Coordinador de Santuario

rectangle "Awareness\n(Inmediato)" as F1 {
  card "Actividades:\nRecibe alerta de re-verificacion vencida" as A1
  card "Pensamientos:\nEste equino necesita re-verificacion" as P1
  card "Emociones:\nPreocupado por el deadline" as E1
  card "Pain Points:\nAlertas de re-verificacion" as N1
  card "Oportunidades:\nAlertas automaticas" as O1
  card "Touchpoints:\nEmail / Push" as T1
}

rectangle "Consideration\n(1-2 dias)" as F2 {
  card "Actividades:\nEvalua opciones, reúne microchip y UELN" as A2
  card "Pensamientos:\nTengo toda la documentacion?" as P2
  card "Emociones:\nPensativo" as E2
  card "Pain Points:\nFalta de documentacion" as N2
  card "Oportunidades:\nChecklist de documentacion" as O2
  card "Touchpoints:\nOficina" as T2
}

rectangle "Decision\n(1 hora)" as F3 {
  card "Actividades:\nDecide usar HAYATE" as A3
  card "Pensamientos:\nHAYATE me ayudara rapido" as P3
  card "Emociones:\nDecidido" as E3
  card "Pain Points:\nCurva de aprendizaje" as N3
  card "Oportunidades:\nTutorial interactivo" as O3
  card "Touchpoints:\nWeb Browser" as T3
}

rectangle "Action\n(5-10 min)" as F4 {
  card "Actividades:\nGestiona en WebForm (CRUD)" as A4
  card "Pensamientos:\nEspero validacion rapida" as P4
  card "Emociones:\nTranquilo" as E4
  card "Pain Points:\nValidacion regulatoria lenta" as N4
  card "Oportunidades:\nCircuit breakers + fallbacks" as O4
  card "Touchpoints:\nWebForm" as T4
}

rectangle "Post-Action\n(Inmediato)" as F5 {
  card "Actividades:\nRecibe confirmacion y consulta historial" as A5
  card "Pensamientos:\nHistorial completo!" as P5
  card "Emociones:\nSatisfecho" as E5
  card "Pain Points:\nConsultar historial" as N5
  card "Oportunidades:\nExportacion JSON / PDF" as O5
  card "Touchpoints:\nEmail / SMS" as T5
}

F1 -right-> F2
F2 -right-> F3
F3 -right-> F4
F4 -right-> F5

@enduml

```

### 9.2. Journey del Veterinario

```plantuml
@startuml UC04_Journey_Veterinario
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map - Veterinario

rectangle "Awareness\n(Inmediato)" as F1 {
  card "Actividades:\nAtiende equino e identifica necesidad de vincular ID" as A1
  card "Pensamientos:\nEste equino necesita un nuevo ID clinico" as P1
  card "Emociones:\nUrgente" as E1
  card "Pain Points:\nTiempo limitado en clinica" as N1
  card "Oportunidades:\nModo clinico con vinculacion rapida" as O1
  card "Touchpoints:\nClinica veterinaria" as T1
}

rectangle "Consideration\n(30 seg)" as F2 {
  card "Actividades:\nEvalua condicion y reúne datos clinicos" as A2
  card "Pensamientos:\nTengo microchip/UELN y datos?" as P2
  card "Emociones:\nDecisivo" as E2
  card "Pain Points:\nFalta de datos clinicos" as N2
  card "Oportunidades:\nValidaciones minimas" as O2
  card "Touchpoints:\nClinica" as T2
}

rectangle "Decision\n(10 seg)" as F3 {
  card "Actividades:\nDecide vincular durante la atencion" as A3
  card "Pensamientos:\nHAYATE ayudara a vincular rapido" as P3
  card "Emociones:\nEnfocado" as E3
  card "Pain Points:\nNecesita vinculacion rapida" as N3
  card "Oportunidades:\nVinculacion en 2 pasos" as O3
  card "Touchpoints:\nTablet / Web" as T3
}

rectangle "Action\n(2-3 min)" as F4 {
  card "Actividades:\nIngresa microchip/UELN y valida con SENASA/Stud Book" as A4
  card "Pensamientos:\nEspero validacion rapida con SENASA" as P4
  card "Emociones:\nTenso" as E4
  card "Pain Points:\nValidacion regulatoria lenta" as N4
  card "Oportunidades:\nCircuit breakers + fallbacks" as O4
  card "Touchpoints:\nWebForm" as T4
}

rectangle "Post-Action\n(Automatico)" as F5 {
  card "Actividades:\nRecibe confirmacion y actualiza historia clinica" as A5
  card "Pensamientos:\nIdentificador vinculado!" as P5
  card "Emociones:\nAliviado" as E5
  card "Pain Points:\nSeguimiento post-vinculacion" as N5
  card "Oportunidades:\nActualizacion automatica de historia" as O5
  card "Touchpoints:\nTablet / Web" as T5
}

F1 -right-> F2
F2 -right-> F3
F3 -right-> F4
F4 -right-> F5

@enduml
```

### 9.3. Journey del Propietario Verificado

```plantuml
@startuml UC04_Journey_Propietario
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map - Propietario Verificado

rectangle "Awareness\n(Inmediato)" as F1 {
  card "Actividades:\nRecibe notificacion para actualizar datos de identificador" as A1
  card "Pensamientos:\nNecesito actualizar el organismo certificador" as P1
  card "Emociones:\nPreocupado" as E1
  card "Pain Points:\nNotificaciones de actualizacion" as N1
  card "Oportunidades:\nAlertas automaticas" as O1
  card "Touchpoints:\nEmail / Push" as T1
}

rectangle "Consideration\n(1-2 dias)" as F2 {
  card "Actividades:\nEvalua opciones y reúne documentacion" as A2
  card "Pensamientos:\nTengo la documentacion necesaria?" as P2
  card "Emociones:\nPensativo" as E2
  card "Pain Points:\nFalta de documentacion" as N2
  card "Oportunidades:\nChecklist de documentacion" as O2
  card "Touchpoints:\nOficina" as T2
}

rectangle "Decision\n(1 hora)" as F3 {
  card "Actividades:\nDecide actualizar datos de identificador" as A3
  card "Pensamientos:\nHAYATE ayudara a actualizar facil" as P3
  card "Emociones:\nDecidido" as E3
  card "Pain Points:\nCurva de aprendizaje" as N3
  card "Oportunidades:\nTutorial interactivo" as O3
  card "Touchpoints:\nWeb Browser" as T3
}

rectangle "Action\n(5-10 min)" as F4 {
  card "Actividades:\nActualiza en Portal e ingresa justificacion" as A4
  card "Pensamientos:\nEspero que el proceso sea simple" as P4
  card "Emociones:\nTranquilo" as E4
  card "Pain Points:\nJustificacion obligatoria" as N4
  card "Oportunidades:\nValidacion en tiempo real" as O4
  card "Touchpoints:\nPortal" as T4
}

rectangle "Post-Action\n(Inmediato)" as F5 {
  card "Actividades:\nRecibe confirmacion y consulta historial" as A5
  card "Pensamientos:\nDatos actualizados e historial completo!" as P5
  card "Emociones:\nSatisfecho" as E5
  card "Pain Points:\nConsultar historial" as N5
  card "Oportunidades:\nExportacion JSON / PDF" as O5
  card "Touchpoints:\nEmail / SMS" as T5
}

F1 -right-> F2
F2 -right-> F3
F3 -right-> F4
F4 -right-> F5

@enduml

```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Vinculación Exitosa con Microchip y UELN

```
**Actores:** Coordinador de Santuario, HAYATE System, SENASA, Stud Book

**Historia:**
1. Coordinador recibe alerta de que el equino identificado "Esperanza" necesita vincular microchip y UELN
2. Coordinador abre HAYATE WebForm
3. Coordinador selecciona equino "Esperanza"
4. Coordinador ingresa datos de vinculación: microchip "032123456789012" y UELN "ARG001234567890"
5. HAYATE valida existencia y estado Activo del equino
6. HAYATE valida que no hay Legal Hold activo
7. HAYATE valida formato de microchip (ISO 11784/11785, 15 dígitos, checksum Luhn)
8. HAYATE valida formato de UELN (15 caracteres alfanuméricos)
9. HAYATE verifica unicidad global de microchip y UELN
10. HAYATE integra con UMA-05 para detectar duplicados fuzzy
11. UMA-05 retorna que no hay duplicados
12. HAYATE valida microchip con SENASA API
13. SENASA retorna que el microchip es válido
14. HAYATE valida UELN con Stud Book API
15. Stud Book retorna que el UELN es válido
16. HAYATE crea registro de identificador en BD
17. HAYATE crea entrada en historial de identificadores (append-only)
18. HAYATE incrementa versión del equino (optimistic locking)
19. HAYATE persiste todos los cambios en transacción ACID
20. HAYATE emite eventos IdentificadorVinculado e IdentificadorVerificado
21. HAYATE sella eventos con PQC + LTV en KIZUSHI
22. HAYATE notifica a SENASA y Stud Book la vinculación
23. HAYATE actualiza perfil público en OMOTE
24. HAYATE retorna HTTP 201 Created con IdentificadorResponse
25. Coordinador recibe confirmación con identificador vinculado y verificado
```

### 10.2. Historia 2: Re-verificación Periódica Automática

```
**Actores:** Job Scheduler, HAYATE System, SENASA, Coordinador

**Historia:**
1. Job Scheduler ejecuta job de re-verificación cada 12 meses
2. HAYATE selecciona identificadores con última verificación > 12 meses
3. HAYATE encuentra 50 identificadores para re-verificar
4. Para cada identificador:
   a. HAYATE contacta SENASA API para re-validar microchip
   b. SENASA retorna resultado
   c. Si válido: HAYATE actualiza fecha_verificacion y programa próxima re-verificación (+12 meses)
   d. Si inválido: HAYATE marca como ReVerificacionFallida y alerta a coordinador
   e. Si SENASA no responde: HAYATE marca como PendienteReVerificacion y programa reintento en 24h
5. HAYATE emite eventos IdentificadorReVerificado o ReVerificacionFallida
6. HAYATE sella eventos con PQC + LTV en KIZUSHI
7. HAYATE notifica a coordinadores sobre fallos
8. Job Scheduler programa próxima ejecución en 12 meses
```

### 10.3. Historia 3: Desvinculación Segura con Justificación

```
**Actores:** Coordinador de Santuario, HAYATE System, SENASA

**Historia:**
1. Coordinador solicita desvincular microchip "032123456789012" del equino "Esperanza"
2. HAYATE valida que el equino tiene al menos otro identificador verificado
3. HAYATE valida que no es el único identificador verificado
4. HAYATE solicita justificación de la desvinculación
5. Coordinador ingresa justificación: "El microchip original fue reemplazado debido a migración del dispositivo. El nuevo microchip fue implantado por el veterinario certificado el día de hoy."
6. HAYATE valida que la justificación tiene al menos 50 caracteres
7. HAYATE marca identificador como "desvinculado" (soft delete)
8. HAYATE crea entrada en historial de identificadores con justificación (append-only)
9. HAYATE incrementa versión del identificador (optimistic locking)
10. HAYATE emite evento IdentificadorDesvinculado
11. HAYATE sella evento con PQC + LTV en KIZUSHI
12. HAYATE notifica a SENASA la desvinculación
13. HAYATE actualiza perfil público en OMOTE
14. HAYATE retorna HTTP 200 OK con IdentificadorResponse
15. Coordinador recibe confirmación con identificador desvinculado
```

### 10.4. Historia 4: Fallback Graceful cuando SENASA API está Caída

```
**Actores:** Coordinador de Santuario, HAYATE System, SENASA

**Historia:**
1. Coordinador intenta vincular microchip "076123456789012" al equino "Relámpago"
2. HAYATE valida formato de microchip (ISO 11784/11785)
3. HAYATE verifica unicidad global
4. HAYATE integra con UMA-05 para detectar duplicados fuzzy
5. HAYATE intenta validar microchip con SENASA API
6. SENASA API retorna timeout > 2000ms
7. HAYATE activa circuit breaker para SENASA
8. HAYATE continúa con validación local de formato
9. HAYATE marca microchip como "pending_senasa_verification"
10. HAYATE programa re-verificación automática en 24h
11. HAYATE loguea fallo de integración en KIZUSHI
12. HAYATE completa la vinculación exitosamente
13. HAYATE retorna HTTP 201 Created con advertencia de verificación pendiente
14. Coordinador recibe confirmación con identificador vinculado y advertencia
15. Job de reconciliación verifica microchip con SENASA posteriormente
16. Una vez verificado, HAYATE actualiza estado de verificación
```

### 10.5. Historia 5: Actualización de Datos con Versionado

```
**Actores:** Propietario Verificado, HAYATE System

**Historia:**
1. Propietario solicita actualizar organismo certificador del identificador "032123456789012"
2. HAYATE valida que el actor es propietario verificado
3. HAYATE valida que los campos a actualizar están en whitelist permitida (organismoCertificador, metadata, esPrincipal)
4. HAYATE solicita justificación de la actualización
5. Propietario ingresa justificación: "El organismo certificador cambió de nombre debido a reestructuración gubernamental."
6. HAYATE valida justificación (mínimo 50 caracteres)
7. HAYATE crea nueva versión del identificador
8. HAYATE preserva versión anterior en historial de identificadores (append-only)
9. HAYATE incrementa versión del identificador (optimistic locking)
10. HAYATE emite evento IdentificadorActualizado
11. HAYATE sella evento con PQC + LTV en KIZUSHI
12. HAYATE actualiza perfil público en OMOTE
13. HAYATE retorna HTTP 200 OK con IdentificadorResponse
14. Propietario recibe confirmación con nueva versión del identificador
```

### 10.6. Historia 6: Detección de Duplicados Fuzzy con UMA-05

```
**Actores:** Coordinador de Santuario, HAYATE System, UMA-05

**Historia:**
1. Coordinador intenta vincular microchip "032123456789012" al equino "Esperanza"
2. HAYATE valida formato de microchip
3. HAYATE verifica unicidad exacta (no hay duplicados exactos)
4. HAYATE integra con UMA-05 para detectar duplicados fuzzy
5. UMA-05 analiza microchip y retorna score de similitud 0.87
6. UMA-05 identifica equino existente "Trueno" con microchip similar "032123456789013"
7. HAYATE flaggea identificador para revisión manual
8. HAYATE notifica a revisor sobre duplicado probable
9. HAYATE programa revisión manual con timeout de 24 horas
10. Revisor analiza duplicado probable y determina que son microchips diferentes
11. Revisor aprueba vinculación
12. HAYATE continúa con flujo normal de vinculación
13. HAYATE completa vinculación exitosamente
```

---

## 11. Example Mapping

### 11.1. Regla: Formato de Microchip ISO 11784/11785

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

### 11.2. Regla: Formato de UELN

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

### 11.3. Regla: Desvinculación Segura

**Regla:** No se puede desvincular el único identificador verificado del equino. Se requiere justificación de al menos 50 caracteres.

| Ejemplo | Identificadores Verificados | Justificación | Resultado |
|---------|---------------------------|---------------|-----------|
| **Válido** | 2 (microchip + UELN) | "El microchip original fue reemplazado..." (70 chars) | ✅ Aceptado |
| **Inválido (único)** | 1 (solo microchip) | "El microchip original fue reemplazado..." | ❌ Rechazado: "No se puede desvincular el único ID verificado" |
| **Inválido (justificación corta)** | 2 | "Reemplazo" (9 chars) | ❌ Rechazado: "Justificación debe tener al menos 50 caracteres" |
| **Válido (sin verificados)** | 0 | "El identificador nunca fue verificado..." | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Qué pasa si el equino tiene 2 identificadores pero solo 1 verificado? → Se puede desvincular el no verificado
- ¿Se puede revertir una desvinculación? → No, pero se puede vincular nuevo identificador

---

### 11.4. Regla: Re-verificación Periódica Automática

**Regla:** Los identificadores verificados deben re-verificarse automáticamente cada 12 meses.

| Ejemplo | Última Verificación | Fecha Actual | Resultado |
|---------|--------------------|--------------|-----------|
| **Válido (dentro de 12 meses)** | 2026-06-15 | 2026-12-16 | ✅ No requiere re-verificación |
| **Válido (exactamente 12 meses)** | 2025-12-16 | 2026-12-16 | ✅ Requiere re-verificación |
| **Válido (más de 12 meses)** | 2025-06-15 | 2026-12-16 | ✅ Requiere re-verificación |
| **Inválido (fecha futura)** | 2027-06-15 | 2026-12-16 | ❌ Error: "Fecha de verificación no puede ser futura" |

**Preguntas abiertas:**
- ¿Qué pasa si la re-verificación falla? → Se marca como ReVerificacionFallida y se alerta al coordinador
- ¿Se puede solicitar re-verificación on-demand? → Sí, vía API

---

### 11.5. Regla: Fallback Graceful para APIs Regulatorias

**Regla:** Si SENASA/Stud Book/FEI no responde, continuar con validación local y flaggear como pending_verification.

| Ejemplo | SENASA | Stud Book | FEI | Resultado |
|---------|--------|-----------|-----|-----------|
| **Válido (todas OK)** | ✅ | ✅ | ✅ | ✅ Identificador verificado |
| **Válido (SENASA falla)** | ❌ timeout | ✅ | ✅ | ⚠️ Identificador vinculado con flag pending_senasa_verification |
| **Válido (Stud Book falla)** | ✅ | ❌ timeout | ✅ | ⚠️ Identificador vinculado con flag pending_studbook_verification |
| **Válido (todas fallan)** | ❌ timeout | ❌ timeout | ❌ timeout | ⚠️ Identificador vinculado con todos los flags pending |

**Preguntas abiertas:**
- ¿Cuándo se ejecuta el job de reconciliación? → Cada 24 horas
- ¿Qué pasa si el job de reconciliación también falla? → Se reintenta con exponential backoff

---

### 11.6. Regla: Historial Append-Only

**Regla:** El historial de identificadores debe ser inmutable. Solo se permiten INSERTs, no UPDATEs ni DELETEs.

| Ejemplo | Operación | Resultado |
|---------|-----------|-----------|
| **Válido (INSERT)** | Crear nueva entrada en historial | ✅ Aceptado |
| **Inválido (UPDATE)** | Modificar entrada existente | ❌ Rechazado: "No se permite modificar historial" |
| **Inválido (DELETE)** | Eliminar entrada existente | ❌ Rechazado: "No se permite eliminar historial" |
| **Válido (consulta)** | Consultar historial con filtros | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Cómo se corrigen errores en el historial? → Con nueva entrada correctiva, no modificando la original
- ¿Se puede exportar el historial? → Sí, en formato JSON o PDF

---

### 11.7. Regla: Optimistic Locking

**Regla:** Cada actualización de identificador debe verificar que la versión no haya cambiado desde la lectura.

| Ejemplo | Versión en BD | Versión en Request | Resultado |
|---------|--------------|-------------------|-----------|
| **Válido** | 1 | 1 | ✅ Actualización exitosa, versión → 2 |
| **Inválido (conflicto)** | 2 | 1 | ❌ Rechazado: "Optimistic locking conflict" |
| **Válido (después de retry)** | 2 | 2 | ✅ Actualización exitosa tras re-leer |

**Preguntas abiertas:**
- ¿Cuántos reintentos se permiten? → Máximo 3 con exponential backoff
- ¿Qué pasa si todos los reintentos fallan? → Se retorna HTTP 409 Conflict

---

### 11.8. Regla: Detección de Duplicados Fuzzy

**Regla:** Al vincular un nuevo identificador, se debe verificar que no existan duplicados fuzzy con score > 0.80.

| Ejemplo | Score de Similitud | Resultado |
|---------|-------------------|-----------|
| **Válido (sin duplicados)** | 0.45 | ✅ Vinculación exitosa |
| **Válido (duplicado probable)** | 0.87 | ⚠️ Flaggeado para revisión manual |
| **Inválido (duplicado exacto)** | 0.98 | ❌ Rechazado: "Duplicado exacto detectado" |
| **Válido (límite inferior)** | 0.80 | ⚠️ Flaggeado para revisión manual |

**Preguntas abiertas:**
- ¿Quién realiza la revisión manual? → Revisor designado
- ¿Cuánto tiempo tiene para revisar? → 24 horas antes de timeout

---

### 11.9. Regla: Notificación a Organismos Externos

**Regla:** Los cambios en identificadores deben notificarse a los organismos certificadores correspondientes.

| Ejemplo | Tipo de Identificador | Notificación | Resultado |
|---------|----------------------|--------------|-----------|
| **Válido (Microchip)** | Microchip | SENASA | ✅ Notificación enviada |
| **Válido (UELN)** | UELN | Stud Book | ✅ Notificación enviada |
| **Válido (Registro FEI)** | Registro FEI | FEI | ✅ Notificación enviada |
| **Válido (Múltiples)** | Microchip + UELN | SENASA + Stud Book | ✅ Ambas notificaciones enviadas |
| **Inválido (API caída)** | Microchip | SENASA | ⚠️ Notificación en DLQ, reintento programado |

**Preguntas abiertas:**
- ¿Qué pasa si la notificación falla? → Se reintenta con exponential backoff, luego va a DLQ
- ¿Se puede continuar sin notificación? → Sí, el cambio es válido localmente

---

### 11.10. Regla: Estados de Verificación del Identificador

**Regla:** Los identificadores pasan por 6 estados de verificación a lo largo de su ciclo de vida.

| Estado | Descripción | Transiciones Válidas |
|--------|-------------|---------------------|
| **Pendiente** | Vinculado pero no verificado | → Verificado, → VerificacionFallida |
| **Verificado** | Verificado por organismo | → PendienteReVerificacion, → Desvinculado |
| **VerificacionFallida** | Verificación falló | → Pendiente (re-intento) |
| **PendienteReVerificacion** | Requiere re-verificación | → Verificado, → ReVerificacionFallida |
| **ReVerificacionFallida** | Re-verificación falló | → PendienteReVerificacion (re-intento) |
| **Desvinculado** | Desvinculado (estado final) | — (no hay transiciones salientes) |

**Preguntas abiertas:**
- ¿Se puede saltar estados? → No, solo transiciones válidas
- ¿Qué pasa si un identificador está en estado Desvinculado? → Se preserva en historial pero no es activo

---

## 12. Impact Mapping

### 12.1. Impact Map del UC04

```plantuml
@startuml UC04_Impact_Mapping
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Impact Mapping — UC04: Gestionar Identificadores (疾風)

rectangle "🎯 Why: Objetivo de Negocio" as Why {
    rectangle "Mantener identidades equinas actualizadas,\nverificadas y compliant con organismos regulatorios\npara garantizar trazabilidad legal completa" as Goal
}

rectangle "👥 Who: Actores" as Who {
    rectangle "Coordinadores de Santuario" as Coordinadores
    rectangle "Veterinarios" as Veterinarios
    rectangle "Propietarios Verificados" as Propietarios
    rectangle "SENASA\n(regulador)" as SENASA
    rectangle "Stud Books\n(regulador)" as StudBooks
    rectangle "FEI\n(regulador)" as FEI
    rectangle "Auditores\n(compliance)" as Auditores
}

rectangle "💡 How: Impactos en Comportamiento" as How {
    rectangle "Vincular nuevos identificadores" as Impact1
    rectangle "Verificar identificadores con organismos" as Impact2
    rectangle "Actualizar datos de identificadores" as Impact3
    rectangle "Desvincular identificadores de forma segura" as Impact4
    rectangle "Re-verificar identificadores periódicamente" as Impact5
    rectangle "Consultar historial inmutable" as Impact6
    rectangle "Detectar duplicados fuzzy" as Impact7
    rectangle "Notificar cambios a organismos" as Impact8
}

rectangle "📦 What: Entregables" as What {
    rectangle "UC04: Gestionar Identificadores" as UC04
    rectangle "LinkingManager" as LinkMgr
    rectangle "VerifyingManager" as VerifyMgr
    rectangle "UpdatingManager" as UpdateMgr
    rectangle "UnlinkingManager" as UnlinkMgr
    rectangle "ReVerifyingManager" as ReVerifyMgr
    rectangle "HistoryManager" as HistMgr
    rectangle "FormatValidator" as FormatVal
    rectangle "SENASAValidator" as SENASAVal
    rectangle "StudBookValidator" as StudBookVal
    rectangle "FEIValidator" as FEIVal
    rectangle "DuplicateDetector" as DupDetect
    rectangle "StakeholderNotifier" as StakeholderNotif
    rectangle "Job Scheduler" as JobSched
}

Goal --> Coordinadores
Goal --> Veterinarios
Goal --> Propietarios
Goal --> SENASA
Goal --> StudBooks
Goal --> FEI
Goal --> Auditores

Coordinadores --> Impact1
Coordinadores --> Impact3
Coordinadores --> Impact4
Coordinadores --> Impact6
Veterinarios --> Impact1
Veterinarios --> Impact2
Propietarios --> Impact3
Propietarios --> Impact6
SENASA --> Impact8
StudBooks --> Impact8
FEI --> Impact8
Auditores --> Impact6

Impact1 --> LinkMgr
Impact2 --> VerifyMgr
Impact3 --> UpdateMgr
Impact4 --> UnlinkMgr
Impact5 --> ReVerifyMgr
Impact6 --> HistMgr
Impact7 --> DupDetect
Impact8 --> StakeholderNotif

LinkMgr --> UC04
VerifyMgr --> UC04
UpdateMgr --> UC04
UnlinkMgr --> UC04
ReVerifyMgr --> UC04
HistMgr --> UC04
DupDetect --> UC04
StakeholderNotif --> UC04

FormatVal --> LinkMgr
FormatVal --> VerifyMgr
SENASAVal --> VerifyMgr
SENASAVal --> ReVerifyMgr
StudBookVal --> VerifyMgr
StudBookVal --> ReVerifyMgr
FEIVal --> VerifyMgr
FEIVal --> ReVerifyMgr
JobSched --> ReVerifyMgr

note right of Goal
  **Métricas:**
  - 500,000 identificadores gestionados en 5 años
  - 95% identificadores verificados
  - 100% re-verificaciones periódicas
  - 0 duplicados exactos
  - 100% historial inmutable
  - 100% notificaciones a organismos
end note

@enduml
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Mantener identidades actualizadas** | Coordinador | Vincular nuevos identificadores | LinkingManager | 100% vinculación exitosa |
| **Verificar con organismos** | Veterinario | Verificar identificadores con organismos | VerifyingManager + SENASAValidator + StudBookValidator + FEIValidator | 95% verificación exitosa |
| **Actualizar datos** | Propietario | Actualizar datos de identificadores | UpdatingManager | 100% actualizaciones versionadas |
| **Desvincular de forma segura** | Coordinador | Desvincular identificadores con restricciones | UnlinkingManager + JustificationValidator | 0 desvinculaciones inseguras |
| **Re-verificar periódicamente** | Job Scheduler | Re-verificar identificadores cada 12 meses | ReVerifyingManager + Job Scheduler | 100% re-verificaciones ejecutadas |
| **Consultar historial** | Auditor | Consultar historial inmutable | HistoryManager | 100% historial append-only |
| **Detectar duplicados** | Coordinador | Detectar duplicados fuzzy | DuplicateDetector + UMA-05 | 0 duplicados exactos |
| **Notificar cambios** | SENASA/Stud Book/FEI | Notificar cambios a organismos | StakeholderNotifier | 100% notificaciones enviadas |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```plantuml
@startuml UC04_DFD_Level0
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Flow Diagram Level 0 — UC04 (疾風)

entity "Coordinador" as Coord
entity "Veterinario" as Vet
entity "Propietario" as Prop

process "HAYATE\nUMA + CRUD Managers + Regulatory Services" as HAYATE

entity "SENASA" as SENASA
entity "Stud Books" as StudBook
entity "FEI" as FEI
entity "UMA-05" as UMA05

Coord --> HAYATE : "Datos de gestión\n(identificadores, justificaciones)"
Vet --> HAYATE : "Datos clínicos\n(microchips, UELN)"
Prop --> HAYATE : "Datos de actualización\n(campos permitidos)"

HAYATE --> Coord : "Identificadores gestionados\n+ Confirmación + Historial"
HAYATE --> Vet : "Identificadores vinculados\n+ Confirmación"
HAYATE --> Prop : "Identificadores actualizados\n+ Confirmación"

HAYATE --> SENASA : "Validar microchip\nNotificar cambios"
SENASA --> HAYATE : "Resultado validación\nConfirmación notificación"

HAYATE --> StudBook : "Validar UELN\nNotificar cambios"
StudBook --> HAYATE : "Resultado validación\nConfirmación notificación"

HAYATE --> FEI : "Validar registro FEI\nNotificar cambios"
FEI --> HAYATE : "Resultado validación\nConfirmación notificación"

HAYATE --> UMA05 : "Detectar duplicados fuzzy"
UMA05 --> HAYATE : "Score de similitud\nDuplicados detectados"

@enduml
```

### 13.2. DFD Level 1 (Detailed)

```plantuml
@startuml UC04_DFD_Level1
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

skinparam rectangle {
    BackgroundColor<<Entity>> #EDF2F7
    BorderColor<<Entity>> #4A5568
    BackgroundColor<<Process>> #EBF8FF
    BorderColor<<Process>> #2B6CB0
    BackgroundColor<<DataStore>> #FEFCBF
    BorderColor<<DataStore>> #B7791F
}

title Data Flow Diagram Level 1 - UC04

rectangle "Coordinador" as Coord <<Entity>>

rectangle "1.0\nValidar Autenticación" as P1 <<Process>>
rectangle "2.0\nValidar Permisos" as P2 <<Process>>
rectangle "3.0\nValidar Propietario" as P3 <<Process>>
rectangle "4.0\nValidar Equino Activo" as P4 <<Process>>
rectangle "5.0\nValidar Legal Hold" as P5 <<Process>>
rectangle "6.0\nValidar Formato" as P6 <<Process>>
rectangle "7.0\nVerificar Unicidad" as P7 <<Process>>
rectangle "8.0\nDetectar Duplicados Fuzzy" as P8 <<Process>>
rectangle "9.0\nValidar Regulatoriamente" as P9 <<Process>>
rectangle "10.0\nGestionar CRUD" as P10 <<Process>>
rectangle "11.0\nPersistir Datos" as P11 <<Process>>
rectangle "12.0\nEmitir Eventos" as P12 <<Process>>
rectangle "13.0\nSellar Criptográficamente" as P13 <<Process>>
rectangle "14.0\nNotificar Stakeholders" as P14 <<Process>>
rectangle "15.0\nProgramar Re-verificación" as P15 <<Process>>

rectangle "D1:\nPostgreSQL" as D1 <<DataStore>>
rectangle "D2:\nRedis Cache" as D2 <<DataStore>>
rectangle "D3:\nKafka" as D3 <<DataStore>>
rectangle "D4:\nS3 WORM" as D4 <<DataStore>>
rectangle "D5:\nKIZUSHI" as D5 <<DataStore>>

rectangle "SENASA" as SENASA <<Entity>>
rectangle "StudBook" as StudBook <<Entity>>
rectangle "FEI" as FEI <<Entity>>
rectangle "UMA-05" as UMA05 <<Entity>>
rectangle "Job Scheduler" as Scheduler <<Entity>>

Coord --> P1 : "Token JWT"
P1 --> D2 : "Cache lookup"
D2 --> P1 : "Claims (cache hit)"
P1 --> P2 : "Claims válidos"

P2 --> P3 : "Permisos OK"
P3 --> P4 : "Propietario válido"
P4 --> P5 : "Equino Activo"
P5 --> P6 : "Legal Hold resuelto"
P6 --> P7 : "Formato válido"
P7 --> P8 : "Sin duplicados exactos"
P8 --> P9 : "Sin duplicados fuzzy"

P8 --> UMA05 : "Detectar duplicados"
UMA05 --> P8 : "Score de similitud"

P9 --> SENASA : "Validar microchip"
SENASA --> P9 : "Resultado validación"
P9 --> StudBook : "Validar UELN"
StudBook --> P9 : "Resultado validación"
P9 --> FEI : "Validar registro FEI"
FEI --> P9 : "Resultado validación"
P9 --> P10 : "Validación regulatoria OK"

P10 --> P11 : "Datos CRUD"
P11 --> D1 : "INSERT/UPDATE equinos, identificadores, historial, alertas, solicitudes"
D1 --> P11 : "Confirmación"

P11 --> P12 : "Datos persistidos"
P12 --> D3 : "Publish IdentificadorVinculado/Verificado/Actualizado/Desvinculado/ReVerificado"
D3 --> P13 : "Eventos"

P13 --> D5 : "Sellar con PQC + LTV"
D5 --> P13 : "ltv_archive_ref"
P13 --> D4 : "Store in WORM"
D4 --> P13 : "Confirmación"

P13 --> P14 : "Eventos sellados"
P14 --> SENASA : "Notificar cambios (si microchip)"
P14 --> StudBook : "Notificar cambios (si UELN)"
P14 --> FEI : "Notificar cambios (si registro FEI)"
SENASA --> P14 : "Confirmación"
StudBook --> P14 : "Confirmación"
FEI --> P14 : "Confirmación"

P14 --> Coord : "HTTP 201/200 + Response"

P15 --> Scheduler : "Programar re-verificación (+12 meses)"
Scheduler --> P15 : "Trigger cada 12 meses"

@enduml

```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen | Sensibilidad |
|-------|--------|---------|-------|------------|---------|--------------|
| **F01** | Coordinador/Vet/Prop | HAYATE | Datos de gestión (identificadores, justificaciones) | Por gestión | ~1KB | 🟠 Restringido |
| **F02** | HAYATE | SENASA | Validación microchip | Por vinculación/verificación | ~1KB | 🟠 Restringido |
| **F03** | HAYATE | Stud Book | Validación UELN | Por vinculación/verificación | ~1KB | 🟢 Público |
| **F04** | HAYATE | FEI | Validación registro FEI | Por vinculación/verificación | ~1KB | 🟢 Público |
| **F05** | HAYATE | UMA-05 | Detección de duplicados fuzzy | Por vinculación | ~500B | 🟠 Restringido |
| **F06** | HAYATE | PostgreSQL | Equino, Identificador, Historial, Alerta, Solicitud | Por gestión | ~5KB | 🟠 Restringido |
| **F07** | HAYATE | Kafka | Eventos IdentificadorVinculado/Verificado/Actualizado/Desvinculado/ReVerificado | Por gestión | ~3KB | 🟠 Restringido |
| **F08** | HAYATE | KIZUSHI | Sellado de eventos | Por gestión | ~10KB | 🔴 Crítico |
| **F09** | KIZUSHI | S3 WORM | LTV Archive + documentos | Por gestión | ~50KB | 🔴 Crítico |
| **F10** | HAYATE | SENASA | Notificación de cambios | Por gestión (si microchip) | ~1KB | 🟠 Restringido |
| **F11** | HAYATE | Stud Book | Notificación de cambios | Por gestión (si UELN) | ~1KB | 🟢 Público |
| **F12** | HAYATE | FEI | Notificación de cambios | Por gestión (si registro FEI) | ~1KB | 🟢 Público |
| **F13** | HAYATE | NOTIFY | Notificaciones a propietario/coordinador | Por gestión | ~500B | 🟡 Confidencial |
| **F14** | HAYATE | OMOTE | Actualización de perfil público | Por gestión | ~2KB | 🟢 Público |
| **F15** | Job Scheduler | HAYATE | Trigger de re-verificación | Cada 12 meses | ~100B | 🟢 Público |

### 13.4. Consideraciones de Privacidad en Flujos de Datos

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **F01** | Datos del identificador, actor | 🟠 Restringido | Encryption in transit, access control |
| **F02** | Microchip | 🟠 Restringido | Hash in logs, minimal disclosure |
| **F03** | UELN | 🟢 Público | Public data, no special controls |
| **F04** | Registro FEI | 🟢 Público | Public data, no special controls |
| **F05** | Datos para detección de duplicados | 🟠 Restringido | Encryption, access control |
| **F06** | Todos los datos del identificador | 🟠 Restringido | Encryption at rest, RLS, access control |
| **F07** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **F08** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **F09** | LTV Archive | 🔴 Crítico | PQC signatures, WORM storage |
| **F10** | Microchip + identificador_id | 🟠 Restringido | Encryption, minimal disclosure |
| **F11** | UELN + identificador_id | 🟢 Público | Public data, no special controls |
| **F12** | Registro FEI + identificador_id | 🟢 Público | Public data, no special controls |
| **F13** | Notificaciones | 🟡 Confidencial | Encryption, minimal disclosure |
| **F14** | Perfil público | 🟢 Público | Publication Firewall, PII masking |
| **F15** | Trigger de re-verificación | 🟢 Público | Public data, no special controls |

---

## 14. Matriz de Artefactos vs. Requisitos

### 14.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura |
|-----------|---------------|----------------|-------------|
| **C4 Context** | RF-001 a RF-073 | RNF-013 a RNF-026 | 100% |
| **C4 Containers** | RF-001 a RF-073 | RNF-001 a RNF-029 | 100% |
| **C4 Components** | RF-001 a RF-073 | RNF-001 a RNF-071 | 100% |
| **C4 Code** | RF-001 a RF-073 | RNF-052 a RNF-060 | 100% |
| **Event Storming** | RF-001 a RF-073 | RNF-018, RNF-019 | 100% |
| **User Journey (Coordinador)** | RF-001 a RF-073 | RNF-042 a RNF-051 | 50% |
| **User Journey (Veterinario)** | RF-001 a RF-073 | RNF-042 a RNF-051 | 50% |
| **User Journey (Propietario)** | RF-001 a RF-073 | RNF-042 a RNF-051 | 50% |
| **Domain Storytelling** | RF-001 a RF-073 | RNF-001 a RNF-071 | 100% |
| **Example Mapping** | RF-009 a RF-015, RF-025 a RF-030, RF-016, RF-071 a RF-073, RF-004, RF-005 | RNF-031, RNF-034, RNF-017, RNF-040, RNF-041 | 40% |
| **Impact Mapping** | RF-001 a RF-073 | RNF-001 a RNF-071 | 100% |
| **Data Flow** | RF-001 a RF-073 | RNF-030 a RNF-040 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ | ⚠️ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ❌ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey (Coordinador)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **User Journey (Veterinario)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **User Journey (Propietario)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **Domain Storytelling** | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ⚠️ | ✅ | ✅ |
| **Example Mapping** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ✅ |
| **Impact Mapping** | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ✅ | ⚠️ | ✅ | ✅ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |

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
| **C4 Context** | RF-001 a RF-073 | RNF-013 a RNF-026 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-073 | RNF-001 a RNF-029 | — | — | — | — |
| **C4 Components** | RF-001 a RF-073 | RNF-001 a RNF-071 | — | — | — | — |
| **C4 Code** | RF-001 a RF-073 | RNF-052 a RNF-060 | — | — | — | — |
| **Event Storming** | RF-001 a RF-073 | RNF-018, RNF-019 | — | — | IdentificadorVinculado, Verificado, Actualizado, Desvinculado, ReVerificado | UMA-04-T-I-* |
| **User Journey (Coordinador)** | RF-001 a RF-073 | RNF-042 a RNF-051 | — | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | — | UMA-04-T-E-01 |
| **User Journey (Veterinario)** | RF-001 a RF-073 | RNF-042 a RNF-051 | — | POST /v1/equinos/{id}/identificadores | — | UMA-04-T-E-02 |
| **User Journey (Propietario)** | RF-001 a RF-073 | RNF-042 a RNF-051 | — | PATCH /v1/equinos/{id}/identificadores/{id} | — | UMA-04-T-E-03 |
| **Domain Storytelling** | RF-001 a RF-073 | RNF-001 a RNF-071 | BR-UMA-019 a BR-055 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Todos | UMA-04-T-* |
| **Example Mapping** | RF-009 a RF-015, RF-025 a RF-030, RF-016, RF-071 a RF-073, RF-004, RF-005 | RNF-031, RNF-034, RNF-017, RNF-040, RNF-041 | BR-UMA-021 a BR-042 | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | — | UMA-04-T-U-* |
| **Impact Mapping** | RF-001 a RF-073 | RNF-001 a RNF-071 | — | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Todos | — |
| **Data Flow** | RF-001 a RF-073 | RNF-030 a RNF-040 | — | POST/PATCH/DELETE /v1/equinos/{id}/identificadores | Todos | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-UC04-001: C4 Model con CRUD Managers como Contenedores Separados

- **Estado**: ✅ Accepted
- **Contexto:** Los CRUD Managers (Linking, Verifying, Updating, Unlinking, ReVerifying) son componentes críticos que merecen visibilidad propia en la arquitectura.
- **Decisión:** Modelar CRUD Managers como contenedor separado en C4 Level 2, con sus propios componentes específicos.
- **Consecuencias:**
  - ✅ Claridad de responsabilidades CRUD
  - ✅ Fácil evolución independiente de cada Manager
  - ✅ Mejor comunicación con stakeholders
  - ⚠️ Requiere mantener sincronización entre contenedores
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Necesita documentación de interfaces CRUD

### 16.2. ADR-MA-UC04-002: Event Storming con Focus en CRUD Lifecycle

- **Estado**: ✅ Accepted
- **Contexto:** UC04 implica un ciclo de vida CRUD completo de identificadores, no solo creación.
- **Decisión:** Incluir eventos de todas las operaciones CRUD (Vinculado, Verificado, Actualizado, Desvinculado, ReVerificado) como parte central del Event Storming.
- **Consecuencias:**
  - ✅ Visibilidad completa del ciclo de vida CRUD
  - ✅ Identificación temprana de puntos de fallo
  - ✅ Mejor diseño de Unit of Work
  - ⚠️ Event Storming más complejo
  - ⚠️ Requiere expertise en transacciones distribuidas
  - ⚠️ Necesita validación con casos de rollback

### 16.3. ADR-MA-UC04-003: User Journey Maps con 3 Personas Distintas

- **Estado**: ✅ Accepted
- **Contexto:** Coordinador, Veterinario y Propietario tienen necesidades y contextos muy diferentes para gestionar identificadores.
- **Decisión:** Crear 3 User Journey Maps separados, uno por cada persona, con énfasis en sus pain points específicos.
- **Consecuencias:**
  - ✅ UX optimizada para cada persona
  - ✅ Identificación de pain points específicos
  - ✅ Mejor empatía con usuarios
  - ⚠️ Requiere 3x effort de research
  - ⚠️ Posible inconsistencia entre journeys
  - ⚠️ Necesita validación con usuarios reales de cada tipo

### 16.4. ADR-MA-UC04-004: Domain Storytelling con Focus en Regulatory Compliance

- **Estado**: ✅ Accepted
- **Contexto:** UC04 maneja validaciones regulatorias obligatorias (SENASA, Stud Book, FEI) que requieren compliance estricto.
- **Decisión:** Incluir consideraciones de compliance explícitas en cada historia de dominio, con énfasis en validaciones regulatorias, notificaciones y audit trail.
- **Consecuencias:**
  - ✅ Compliance integrado desde el diseño
  - ✅ Cumplimiento de ISO 11784/11785, UELN, SENASA, FEI
  - ✅ Mejor comunicación con Legal Counsel
  - ⚠️ Historias más largas y complejas
  - ⚠️ Requiere expertise en regulatory compliance
  - ⚠️ Necesita validación con auditores de compliance

### 16.5. ADR-MA-UC04-005: Example Mapping con Reglas CRUD Específicas

- **Estado**: ✅ Accepted
- **Contexto:** UC04 tiene reglas de negocio únicas (formato ISO 11784/11785, UELN, desvinculación segura, re-verificación periódica, fallback regulatorio, optimistic locking) que no existen en otros UCs.
- **Decisión:** Crear examples específicos para cada regla CRUD única de UC04, con énfasis en edge cases de compliance.
- **Consecuencias:**
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD específicos de UC04
  - ✅ Detección temprana de ambigüedades regulatorias
  - ⚠️ Requiere tiempo de workshop con Legal
  - ⚠️ Puede generar muchos examples
  - ⚠️ Necesita mantenimiento con cambios regulatorios

### 16.6. ADR-MA-UC04-006: Impact Mapping con Métricas de Compliance

- **Estado**: ✅ Accepted
- **Contexto:** UC04 tiene objetivos de compliance explícitos (95% identificadores verificados, 100% re-verificaciones periódicas, 0 duplicados exactos, 100% historial inmutable) que deben medirse.
- **Decisión:** Incluir métricas de compliance en el Impact Mapping, junto con métricas de negocio tradicionales.
- **Consecuencias:**
  - ✅ Alineación clara con objetivos de compliance
  - ✅ Métricas de éxito de compliance definidas
  - ✅ Priorización basada en impacto regulatorio
  - ⚠️ Requiere participación de Legal Counsel
  - ⚠️ Puede cambiar con cambios regulatorios
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-UC04-007: Data Flow Diagram con Clasificación de Sensibilidad Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** UC04 maneja datos con diferentes niveles de sensibilidad regulatoria (microchip = 🟠 Restringido, UELN = 🟢 Público, justificación de desvinculación = 🔴 Crítico).
- **Decisión:** Incluir clasificación de sensibilidad regulatoria en cada flujo de datos del DFD, con controles específicos por nivel.
- **Consecuencias:**
  - ✅ Visibilidad de flujos de datos regulatorios
  - ✅ Identificación de puntos de control de compliance
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios regulatorios
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con Legal Counsel y DPO

### 16.8. ADR-MA-UC04-008: Job Scheduler como Contenedor Separado

- **Estado**: ✅ Accepted
- **Contexto:** La re-verificación periódica cada 12 meses requiere un Job Scheduler confiable y distribuido.
- **Decisión:** Modelar Job Scheduler como contenedor separado en C4 Level 2, con su propia interfaz y componentes.
- **Consecuencias:**
  - ✅ Claridad de responsabilidades de scheduling
  - ✅ Fácil evolución independiente del scheduler
  - ✅ Mejor monitoring de jobs
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con ReVerifyingManager
  - ⚠️ Necesita alertas para fallos de jobs

### 16.9. ADR-MA-UC04-009: UMA-05 como Sistema Externo en C4 Context

- **Estado**: ✅ Accepted
- **Contexto:** La detección de duplicados fuzzy es crítica para la integridad de identificadores y se realiza mediante integración con UMA-05.
- **Decisión:** Modelar UMA-05 como sistema externo en C4 Level 1, con integración event-driven + REST.
- **Consecuencias:**
  - ✅ Visibilidad de integración con UMA-05
  - ✅ Claridad de responsabilidades de detección
  - ✅ Fácil evolución independiente de UMA-05
  - ⚠️ Requiere coordinación con equipo de UMA-05
  - ⚠️ Posible latencia adicional
  - ⚠️ Necesita threshold de confianza configurable

### 16.10. ADR-MA-UC04-010: Circuit Breakers Explícitos en C4 Components

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs regulatorias (SENASA, Stud Book, FEI) pueden fallar o tener latencia alta, requiriendo circuit breakers.
- **Decisión:** Modelar circuit breakers explícitos en cada validator regulatorio en C4 Level 3, con fallback graceful.
- **Consecuencias:**
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Gestión no bloqueada
  - ✅ Mejor experiencia de usuario
  - ⚠️ Complejidad adicional de implementación
  - ⚠️ Requiere monitoring de circuit breakers
  - ⚠️ Necesita job de reconciliación

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-MA-UC04-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Living documentation + CI/CD validation | Tech Lead |
| **RISK-MA-UC04-002** | Event Storming sin participación de Legal Counsel | 3 | 4 | 12 | Workshop obligatorio con Legal + domain experts | Product Owner |
| **RISK-MA-UC04-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research con coordinadores/veterinarios/propietarios + usability testing | UX Designer |
| **RISK-MA-UC04-004** | Example Mapping genera demasiados examples para reglas CRUD | 3 | 2 | 6 | Priorización de examples críticos + review con Legal | QA Lead |
| **RISK-MA-UC04-005** | Impact Mapping no incluye métricas de compliance | 2 | 4 | 8 | Incluir Legal Counsel en workshop de Impact Mapping | Product Owner |
| **RISK-MA-UC04-006** | Data Flow no considera flujos regulatorios | 3 | 4 | 12 | Incluir Regulatory Services en DFD + validación con Legal | Security Engineer |
| **RISK-MA-UC04-007** | C4 Model no refleja complejidad de CRUD Managers | 2 | 3 | 6 | Documentar CRUD Managers en C4 Components + validation con architects | Architect |
| **RISK-MA-UC04-008** | Domain Storytelling no cubre casos de fallback regulatorio | 2 | 4 | 8 | Incluir historia específica de fallback + validation con Legal Counsel | Business Analyst |
| **RISK-MA-UC04-009** | SENASA/Stud Book/FEI APIs cambian sin aviso | 3 | 4 | 12 | Versioned integration + monitoring + fallback graceful | Integration Lead |
| **RISK-MA-UC04-010** | Compliance requirements cambian frecuentemente | 3 | 3 | 9 | Regulatory monitoring + flexible architecture | Legal Counsel |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-04) | Requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-04) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-04) | Flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-04) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-04) | Máquina de estados |
| `06_Robustness_Diagram.md` (UMA-04) | Componentes BCE |
| `07_Sequence_Diagram.md` (UMA-04) | Interacciones |
| `08_Final_Class_Design.md` (UMA-04) | Diseño de clases |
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
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, FEI) |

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
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |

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

---

## 19. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, 3 User Journey Maps (Coordinador, Veterinario, Propietario), 6 Domain Stories, 10 Example Mappings, Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 10 ADRs y 10 riesgos |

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
- **Anexo O:** ISO 11784/11785 - Microchips de Animales
- **Anexo P:** UELN Standard (WAHO)
- **Anexo Q:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo R:** FEI Regulations
- **Anexo S:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo T:** GDPR - Protección de Datos

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio, compliance y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-04. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Domain Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>