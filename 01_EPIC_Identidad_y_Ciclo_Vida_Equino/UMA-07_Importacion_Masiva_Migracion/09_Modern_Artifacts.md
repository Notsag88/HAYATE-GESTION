# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Product Owners, Business Analysts, UX Designers, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC07](#8-event-storming-del-uc07)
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

Este **Modern Artifacts** documento complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-07: Importación Masiva de Equinos Legacy**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema, con énfasis en las particularidades únicas de este UC:

- **Importación masiva** de miles/millones de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Mapeo configurable** de campos legacy al esquema HAYATE
- **Transformación de datos** legacy con validación masiva
- **Detección de duplicados en bulk** con integración UMA-05
- **Asignación automática de IDs** en bulk con integración UMA-04
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración bidireccional** con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados)
- **Fallback graceful** a validación manual, notificación diferida y certificado temporal
- **Procesamiento asíncrono** con jobs en cola y dashboard de progreso
- **Rollback transaccional** completo en caso de errores críticos
- **Modo dry-run** para validación previa sin persistir cambios
- **Transformación custom** con scripts configurables en sandbox
- **Resolución asistida** de datos inconsistentes
- **Checkpointing** para recovery ante fallos
- **Protección especial** para datos legacy (GDPR Art. 25) con cifrado AES-256-GCM
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Visualizar arquitectura** a múltiples niveles de abstracción (C4 Model)
2. **Descubrir eventos de dominio** y flujos de negocio (Event Storming)
3. **Mapear experiencia de usuario** para 3 personas (User Journey)
4. **Contar historias de dominio** con lenguaje ubicuo (Domain Storytelling)
5. **Ejemplificar reglas de negocio** con casos concretos (Example Mapping)
6. **Alinear objetivos de negocio** con entregables (Impact Mapping)
7. **Documentar flujo de datos** con clasificación de sensibilidad (Data Flow)
8. **Facilitar comunicación** entre negocio, desarrollo, legal, compliance y ética
9. **Servir como herramienta** de descubrimiento y validación
10. **Complementar diagramas UML** tradicionales con perspectivas modernas
11. **Garantizar compliance regulatorio** (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25)
12. **Modelar procesamiento masivo** como eje central de la migración

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code)
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots regulatorios
- ✅ **User Journey Map** con 3 personas (Data Migration Specialist, Administrador, Validador Humano)
- ✅ **Domain Storytelling** con 6 historias de dominio específicas de UC07
- ✅ **Example Mapping** con 10 reglas de negocio regulatorias y de privacidad
- ✅ **Impact Mapping** con objetivos, actores, impactos y entregables
- ✅ **Data Flow Diagram** con flujos de datos críticos incluyendo protección legacy
- ✅ **Matriz de artefactos** vs. requisitos
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos de artefactos modernos
- ✅ **15 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagramas UML tradicionales (→ documentos 02-08)
- ❌ Implementación de código (→ repositorio)
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`)
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | **Fuente**: 91 RFs + 65 RNFs |
| `02_Use_Case_Diagram.md` (UMA-07) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-07) | **Complementa**: modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-07) | **Complementa**: máquina de estados |
| `06_Robustness_Diagram.md` (UMA-07) | **Complementa**: componentes BCE |
| `07_Sequence_Diagram.md` (UMA-07) | **Complementa**: interacciones |
| `08_Final_Class_Design.md` (UMA-07) | **Complementa**: diseño de clases |
| `10_UC_Specific_Data_Model.md` | **Evoluciona**: modelo de datos específico |

---

## 2. Metodologías y Estándares Aplicados

### 2.1. C4 Model (Simon Brown)

**Niveles de abstracción:**

| Nivel | Nombre | Audiencia | Propósito |
|-------|--------|-----------|-----------|
| **Level 1** | System Context | Todos los stakeholders | Visión general del sistema y actores externos regulatorios |
| **Level 2** | Container | Arquitectos, DevOps | Tecnologías y contenedores (incluyendo servicios de migración y jobs) |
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
| **External System** | Rosa | Sistema externo (SENASA, Stud Book, DNA Lab) |
| **Hotspot** | Rojo | Problema o pregunta abierta |
| **Actor** | Stick figure | Quien ejecuta el command |

### 2.3. User Journey Mapping

**Fases:**

1. **Awareness**: Usuario toma conciencia de la necesidad de migrar datos legacy
2. **Consideration**: Usuario evalúa opciones y reúne documentación
3. **Decision**: Usuario decide usar HAYATE para migración
4. **Action**: Usuario ejecuta la acción (subir archivo, configurar mapeo, aprobar importación)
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

### 3.1. Los 15 Principios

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
| **MA12** | **Migration-Aware** | Procesos de migración legacy modelados explícitamente | Event Storming, Domain Storytelling |
| **MA13** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing | C4 Components, Data Flow |
| **MA14** | **Async-Processing-Aware** | Procesamiento asíncrono con jobs y dashboard | C4 Containers, User Journey |
| **MA15** | **Privacy-Aware** | Protección de datos legacy (GDPR Art. 25) | Data Flow, Example Mapping |

### 3.2. Comparación: UML Tradicional vs. Artefactos Modernos

| Aspecto | UML Tradicional | Artefactos Modernos |
|---------|----------------|---------------------|
| **Audiencia** | Desarrolladores | Todos los stakeholders (incluyendo Legal, Compliance) |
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
| **Privacy** | No considerado | GDPR Art. 25 explícito |
| **Migration** | No modelada | Migración como eje central |
| **Bulk Operations** | No modeladas | Batch processing modelado |
| **Async Processing** | No modelado | Jobs + dashboard modelados |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```plantuml
@startuml UC07_C4_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title C4 Level 1: System Context — UC07 (疾風)

Person(dms, "Data Migration\nSpecialist", "Sube archivos legacy\nConfigura mapeo\nAprueba importación\nMonitorea progreso")
Person(admin, "Administrador", "Supervisa importación\nAprueba rollback\nConsulta reportes")
Person(validador, "Validador Humano", "Resuelve duplicados\nCorrige inconsistencias")

System_Ext(senasa, "SENASA", "Notificación oficial de importaciones")
System_Ext(studbook, "Stud Books", "Notificación oficial de importaciones")
System_Ext(uma03, "UMA-03", "Regularización posterior")
System_Ext(uma04, "UMA-04", "Asignación de IDs")
System_Ext(uma05, "UMA-05", "Detección de duplicados")
System_Ext(legacy, "Sistemas Legacy", "Fuente de datos a migrar")

System(hayate, "HAYATE\n(Incluye motor UMA + Migration Services + Job Services + Checkpoint Services)", "Sistema de Gestión Equina Premium con migración masiva de datos legacy")

dms --> hayate : "Sube archivos legacy\nConfigura mapeo\nAprueba importación\nMonitorea progreso"
admin --> hayate : "Supervisa importación\nAprueba rollback\nConsulta reportes"
validador --> hayate : "Resuelve duplicados\nCorrige inconsistencias"
legacy --> hayate : "Provee datos legacy"

hayate --> senasa : "Notifica importación"
hayate --> studbook : "Notifica importación"
hayate --> uma03 : "Dispara regularización"
hayate --> uma04 : "Dispara asignación de IDs"
hayate --> uma05 : "Detecta duplicados"

note right of hayate
  **Motor UMA + Migration Services + Job Services + Checkpoint Services:**
  - Importación masiva multi-formato
  - Mapeo configurable de campos
  - Transformación de datos legacy
  - Detección de duplicados en bulk
  - Asignación automática de IDs
  - Procesamiento asíncrono con jobs
  - Dashboard de progreso en tiempo real
  - Rollback transaccional completo
  - Modo dry-run para validación
  - Transformación custom con sandbox
  - Resolución asistida de inconsistencias
  - Checkpointing para recovery
  - Protección especial de datos legacy
end note

@enduml
```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Data Migration Specialist** | Person | Usuario primario que ejecuta la migración | Subir archivos legacy, configurar mapeo, aprobar importación, monitorear progreso |
| **Administrador** | Person | Usuario primario que supervisa la migración | Aprobar rollbacks, consultar reportes, supervisar importaciones |
| **Validador Humano** | Person | Usuario primario que resuelve inconsistencias | Resolver duplicados, corregir inconsistencias |
| **SENASA** | External System | Servicio Nacional de Sanidad y Calidad Agroalimentaria | Recibir notificación de importaciones |
| **Stud Books** | External System | Registros genealógicos oficiales | Recibir notificación de importaciones |
| **UMA-03** | External System | UC de regularización posterior | Recibir equinos importados para regularización |
| **UMA-04** | External System | UC de gestión de IDs | Asignar identificadores a equinos importados |
| **UMA-05** | External System | UC de detección de duplicados | Detectar duplicados durante importación |
| **Sistemas Legacy** | External System | Fuentes de datos a migrar | Proveer archivos legacy en múltiples formatos |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium con motor UMA + servicios especializados | Importar masivamente equinos desde sistemas legacy |

### 4.3. Relaciones y Flujos

| Origen | Destino | Relación | Frecuencia | Protocolo |
|--------|---------|----------|------------|-----------|
| **DMS** | HAYATE | Sube archivo legacy | Baja (por migración) | HTTPS + Web |
| **Admin** | HAYATE | Supervisa importación | Media (monitoreo) | HTTPS + Web |
| **Validador** | HAYATE | Resuelve duplicados | Baja (por importación) | HTTPS + Web |
| **HAYATE** | SENASA | Notifica importación | Por importación | REST API |
| **HAYATE** | Stud Books | Notifica importación | Por importación | REST API |
| **HAYATE** | UMA-03 | Dispara regularización | Por importación | Event-driven + REST |
| **HAYATE** | UMA-04 | Dispara asignación de IDs | Por importación | Event-driven + REST |
| **HAYATE** | UMA-05 | Detecta duplicados | Por importación | Event-driven + REST |
| **Legacy** | HAYATE | Provee datos legacy | Por migración | File upload |

### 4.4. Límites del Sistema

**Incluido en HAYATE (Motor UMA + Servicios Especializados):**
- Importación masiva multi-formato (CSV, Excel, JSON, XML, legacy)
- Mapeo configurable de campos
- Transformación de datos legacy
- Detección de duplicados en bulk
- Asignación automática de IDs
- Procesamiento asíncrono con jobs
- Dashboard de progreso en tiempo real
- Rollback transaccional completo
- Modo dry-run
- Transformación custom con sandbox
- Resolución asistida de inconsistencias
- Checkpointing para recovery
- Protección especial de datos legacy
- Audit trail inmutable con firmas PQC + LTV

**Excluido de HAYATE (otros motores/sistemas):**
- Creación de equino identificado (→ **UMA-01**)
- Creación de equino NN (→ **UMA-02**)
- Regularización de identidad (→ **UMA-03**)
- Gestión de identificadores (→ **UMA-04**)
- Detección de duplicados (→ **UMA-05**)
- Registro de nacimiento (→ **UMA-06**)
- Gestión de genealogía completa (→ **UMA-11**)
- Pasaporte de Vida (→ **UMA-17**)
- Transiciones de estado vital (→ **UMA-18**)
- Legal Hold management (→ **UMA-20**)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```plantuml
@startuml UC07_C4_Containers
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title C4 Level 2: Containers — UC07 (疾風)

Person(dms, "DMS")
Person(admin, "Admin")
Person(validador, "Validador")

System_Boundary(hayate, "HAYATE System") {
    Container(webapp, "Web Application", "React, TypeScript", "Interfaz web para migración legacy")
    Container(api, "API Gateway", "NestJS, TypeScript", "REST API para importación masiva")
    Container(uma, "UMA Engine", "Node.js, TypeScript", "Motor de identidad equina con foco en migración")
    Container(migration, "Migration Services", "Node.js, TypeScript", "Servicios de migración legacy")
    Container(job, "Job Services", "Node.js, Bull", "Procesamiento asíncrono con jobs")
    Container(checkpoint, "Checkpoint Services", "Node.js, TypeScript", "Checkpointing para recovery")
    Container(shugo, "SHUGO IAM", "Go, OAuth 2.0", "Autenticación y autorización")
    Container(kizushi, "KIZUSHI", "Rust, gRPC", "Audit trail con PQC + LTV")
    Container(hito, "HITO", "Node.js, TypeScript", "Gestión de actores humanos")
    Container(notify, "NOTIFY", "Node.js, TypeScript", "Notificaciones y alertas")
    ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+", "Base de datos principal con RLS + append-only")
    ContainerDb(redis, "Redis", "Redis 7+", "Cache, circuit breakers, distributed locks, checkpoints")
    ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+", "Event streaming")
    ContainerDb(s3, "S3 WORM", "AWS S3", "Almacenamiento inmutable de LTV Archives")
}

System_Ext(senasa, "SENASA API")
System_Ext(studbook_ext, "Stud Book APIs")
System_Ext(uma03, "UMA-03")
System_Ext(uma04, "UMA-04")
System_Ext(uma05, "UMA-05")
System_Ext(legacy, "Sistemas Legacy")

dms --> webapp : "HTTPS"
admin --> webapp : "HTTPS"
validador --> webapp : "HTTPS"
legacy --> webapp : "File upload"
webapp --> api : "HTTPS"
api --> uma : "gRPC"
uma --> migration : "gRPC"
uma --> job : "REST"
uma --> checkpoint : "REST"
uma --> shugo : "HTTPS"
uma --> kizushi : "gRPC"
uma --> hito : "HTTPS"
uma --> notify : "Kafka"
migration --> legacy : "Parse multi-format"
job --> redis : "Queue management"
checkpoint --> redis : "Checkpoint storage"
uma --> uma03 : "Event-driven"
uma --> uma04 : "Event-driven"
uma --> uma05 : "Event-driven"
uma --> postgres : "SQL"
uma --> redis : "Redis Protocol"
uma --> kafka : "Kafka Protocol"
uma --> s3 : "HTTPS"
uma --> senasa : "HTTPS"
uma --> studbook_ext : "HTTPS"

note right of uma
  **UMA Engine:**
  - ImportacionCoordinator
  - Orchestrates migration
end note

note right of migration
  **Migration Services:**
  - FileParser (multi-format)
  - DataTransformer
  - LegacyDataParser
  - ScriptValidator (sandbox)
end note

note right of job
  **Job Services:**
  - BatchProcessor
  - JobSchedulerService
  - Async processing
  - Retry with backoff
end note

note right of checkpoint
  **Checkpoint Services:**
  - CheckpointManager
  - Recovery points
  - Progress tracking
end note

@enduml
```

### 5.2. Descripción de Contenedores

| Contenedor | Tecnología | Responsabilidad | SLA |
|------------|-----------|-----------------|-----|
| **Web Application** | React, TypeScript, Next.js | Interfaz web para migración legacy | 99.9% uptime |
| **API Gateway** | NestJS, TypeScript, Kong | REST API para importación masiva | 99.99% uptime |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de migración masiva | 99.99% uptime |
| **Migration Services** | Node.js, TypeScript | Parseo multi-formato, transformación, validación | 99.9% uptime |
| **Job Services** | Node.js, Bull | Procesamiento asíncrono con jobs | 99.9% uptime |
| **Checkpoint Services** | Node.js, TypeScript | Checkpointing para recovery | 99.9% uptime |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable, sellado criptográfico | 99.99% uptime |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos | 99.9% uptime |
| **NOTIFY** | Node.js, TypeScript | Notificaciones y alertas | 99.5% uptime |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID con RLS + append-only | 99.99% uptime |
| **Redis** | Redis 7+ | Cache, circuit breakers, distributed locks, checkpoints | 99.9% uptime |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de LTV Archives | 99.999999999% durability |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos |
|--------|---------|-----------|------------|-------|
| **Web App** | API Gateway | HTTPS | Por request | JSON |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf |
| **UMA Engine** | Migration Services | gRPC | Por importación | Protobuf |
| **UMA Engine** | Job Services | REST | Por importación | JSON |
| **UMA Engine** | Checkpoint Services | REST | Por lote | JSON |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf |
| **UMA Engine** | HITO | HTTPS | Por request | JSON |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents |
| **Migration Services** | Sistemas Legacy | File upload | Por migración | Multi-format |
| **Job Services** | Redis | Redis Protocol | Por job | Binary |
| **Checkpoint Services** | Redis | Redis Protocol | Por checkpoint | Binary |
| **UMA Engine** | UMA-03 | Event-driven | Por importación | CloudEvents |
| **UMA Engine** | UMA-04 | Event-driven | Por importación | CloudEvents |
| **UMA Engine** | UMA-05 | Event-driven | Por importación | CloudEvents |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON |
| **UMA Engine** | S3 WORM | HTTPS | Por documento | Binary |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine + Migration Services + Job Services + Checkpoint Services

```plantuml
@startuml UC07_C4_Components
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 3: Components — UMA Engine + Migration + Job + Checkpoint (疾風)

Container_Boundary(uma, "UMA Engine") {
    Component(impcoord, "Importacion\nCoordinator", "TypeScript", "Orquesta todas las operaciones de importación masiva")
    Component(authval, "Authentication\nValidator", "TypeScript", "Valida tokens JWT con SHUGO")
    Component(authzval, "Authorization\nValidator", "TypeScript", "Valida permisos RBAC/ABAC/ReBAC")
    Component(fileval, "File\nValidator", "TypeScript", "Valida formato, tamaño e integridad de archivo")
    Component(mapconfig, "Mapping\nConfigurator", "TypeScript", "Configura y valida mapeo de campos")
    Component(dataval, "Data\nValidator", "TypeScript", "Valida datos transformados")
    Component(dupdet, "Duplicate\nDetector", "TypeScript", "Detecta duplicados con UMA-05")
    Component(idassign, "ID\nAssigner", "TypeScript", "Asigna identificadores con UMA-04")
    Component(batchproc, "Batch\nProcessor", "TypeScript", "Procesa lotes de registros")
    Component(progtrack, "Progress\nTracker", "TypeScript", "Rastrea progreso de importación")
    Component(rollbackmgr, "Rollback\nManager", "TypeScript", "Gestiona rollback transaccional")
    Component(repgen, "Report\nGenerator", "TypeScript", "Genera reportes estadísticos")
    Component(fallbackmgr, "Fallback\nManager", "TypeScript", "Gestiona fallbacks graceful")
    Component(notifsvc, "Notification\nService", "TypeScript", "Gestiona notificaciones a organismos")
    Component(auditmgr, "Audit Trail\nManager", "TypeScript", "Gestiona audit trail inmutable")
    Component(persistmgr, "Persistence\nManager", "TypeScript", "Persiste datos en PostgreSQL")
    Component(eventpub, "Event\nPublisher", "TypeScript", "Publica eventos en Kafka")
    Component(sealmgr, "Sealing\nManager", "TypeScript", "Sella eventos con PQC + LTV")
    Component(checkmgr, "Checkpoint\nManager", "TypeScript", "Gestiona checkpoints para recovery")
    Component(scriptval, "Script\nValidator", "TypeScript", "Valida scripts custom en sandbox")
    Component(resassist, "Resolution\nAssistant", "TypeScript", "Asiste en resolución de duplicados")
    Component(errormgr, "Error\nManager", "TypeScript", "Gestiona errores detectados")
    Component(statscalc, "Statistics\nCalculator", "TypeScript", "Calcula estadísticas de importación")
    Component(legacyparser, "Legacy Data\nParser", "TypeScript", "Parsea datos legacy")
    Component(jobscheduler, "Job Scheduler\nService", "TypeScript", "Gestiona jobs de reintento")
    Component(uma03int, "UMA-03\nIntegration", "TypeScript", "Integra con UMA-03")
    Component(uma04int, "UMA-04\nIntegration", "TypeScript", "Integra con UMA-04")
    Component(uma05int, "UMA-05\nIntegration", "TypeScript", "Integra con UMA-05")
    
    Component(importacion, "Importacion\nAggregate", "TypeScript", "Aggregate Root del dominio")
    Component(batch, "ImportacionBatch\nEntity", "TypeScript", "Entity de lote")
    Component(registro, "ImportacionRegistro\nEntity", "TypeScript", "Entity de registro")
    Component(error, "ImportacionError\nEntity", "TypeScript", "Entity de error")
    Component(log, "ImportacionLog\nEntity", "TypeScript", "Entity de log")
    Component(reporte, "ImportacionReporte\nEntity", "TypeScript", "Entity de reporte")
    Component(mapeo, "MapeoCampos\nEntity", "TypeScript", "Entity de mapeo")
    Component(transform, "TransformacionCustom\nEntity", "TypeScript", "Entity de transformación")
    Component(equinoimp, "EquinoImportado\nEntity", "TypeScript", "Entity de equino importado")
}

Container_Boundary(migration, "Migration Services") {
    Component(fileparser, "File\nParser", "TypeScript", "Parser multi-formato")
    Component(datatransformer, "Data\nTransformer", "TypeScript", "Transformador de datos legacy")
    Component(legacydataparser, "Legacy Data\nParser", "TypeScript", "Parser de datos legacy")
}

Container_Boundary(job, "Job Services") {
    Component(batchprocessor, "Batch\nProcessor", "TypeScript", "Procesador de lotes")
    Component(jobschedulersvc, "Job Scheduler\nService", "TypeScript", "Programador de jobs")
}

Container_Boundary(checkpoint, "Checkpoint Services") {
    Component(checkpointmgr, "Checkpoint\nManager", "TypeScript", "Gestor de checkpoints")
}

Container(api, "API Gateway", "NestJS")
Container(shugo, "SHUGO IAM", "Go")
Container(kizushi, "KIZUSHI", "Rust")
Container(hito, "HITO", "Node.js")
Container(notify, "NOTIFY", "Node.js")
Container(senasa, "SENASA API", "External")
Container(studbook_ext, "Stud Book APIs", "External")
Container(uma03, "UMA-03", "Node.js")
Container(uma04, "UMA-04", "Node.js")
Container(uma05, "UMA-05", "Node.js")
Container(legacy, "Sistemas Legacy", "External")
ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+")
ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+")
ContainerDb(s3, "S3 WORM", "AWS S3")

api --> impcoord : "CRUD operations"
impcoord --> authval : "validateToken()"
impcoord --> authzval : "checkPermission()"
impcoord --> fileval : "validateFile()"
impcoord --> mapconfig : "configureMapping()"
impcoord --> dataval : "validateData()"
impcoord --> dupdet : "detectDuplicates()"
impcoord --> idassign : "assignIDs()"
impcoord --> batchproc : "processBatches()"
impcoord --> progtrack : "trackProgress()"
impcoord --> rollbackmgr : "executeRollback()"
impcoord --> repgen : "generateReport()"
impcoord --> fallbackmgr : "handleFallbacks()"
impcoord --> auditmgr : "logAuditEntry()"
impcoord --> persistmgr : "persistData()"
impcoord --> eventpub : "publishEvents()"
impcoord --> sealmgr : "sealEvents()"
impcoord --> checkmgr : "manageCheckpoints()"
impcoord --> scriptval : "validateScript()"
impcoord --> resassist : "assistResolution()"
impcoord --> errormgr : "manageErrors()"
impcoord --> statscalc : "calculateStatistics()"
impcoord --> legacyparser : "parseLegacyData()"
impcoord --> jobscheduler : "scheduleJobs()"
impcoord --> uma03int : "integrateUMA03()"
impcoord --> uma04int : "integrateUMA04()"
impcoord --> uma05int : "integrateUMA05()"

fileval --> fileparser : "parseFile()"
mapconfig --> datatransformer : "applyMapping()"
datatransformer --> legacydataparser : "parseLegacy()"
dupdet --> uma05int : "detectDuplicates()"
dupdet --> fallbackmgr : "fallbackIfFails()"
idassign --> uma04int : "assignIDs()"
idassign --> fallbackmgr : "fallbackIfFails()"
batchproc --> batchprocessor : "processBatch()"
batchproc --> checkpointmgr : "saveCheckpoint()"
rollbackmgr --> persistmgr : "rollbackTransaction()"
notifsvc --> senasa : "notifySENASA()"
notifsvc --> studbook_ext : "notifyStudBooks()"
notifsvc --> notify : "notifyStakeholders()"
auditmgr --> kizushi : "logAudit()"
sealmgr --> kizushi : "sealEvent()"
sealmgr --> s3 : "storeInWORM()"
uma03int --> uma03 : "regularize()"
uma04int --> uma04 : "assignIDs()"
uma05int --> uma05 : "detectDuplicates()"

persistmgr --> postgres : "INSERT/UPDATE"
eventpub --> kafka : "publish(topic, event)"
jobscheduler --> kafka : "schedule(job)"
checkpointmgr --> redis : "storeCheckpoint()"

note right of impcoord
  **Orchestrator Principal:**
  Coordina todas las operaciones
  de importación masiva
  con información legacy
end note

note right of fileparser
  **Parser Multi-formato:**
  - CSV
  - Excel (.xlsx, .xls)
  - JSON
  - XML
  - Archivos legacy propietarios
end note

note right of datatransformer
  **Transformación de Datos:**
  - Mapeo configurable
  - Transformación custom
  - Validación masiva
end note

note right of batchprocessor
  **Procesamiento por Lotes:**
  - Divide importación en lotes
  - Procesa lotes en paralelo
  - Checkpointing para recovery
end note

note right of rollbackmgr
  **Rollback Transaccional:**
  - Unit of Work pattern
  - Savepoints de BD
  - Reversión completa
end note

note right of fallbackmgr
  **Fallback Manager:**
  - Asignación local de IDs
  - Detección local de duplicados
  - Notificación diferida
end note

@enduml
```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA |
|------------|-----------------|--------------|-----|
| **ImportacionCoordinator** | Orquestar todas las operaciones de importación masiva | Todos los demás componentes | < 3500ms total |
| **AuthenticationValidator** | Validar autenticación con SHUGO | SHUGO IAM | < 50ms |
| **AuthorizationValidator** | Validar permisos RBAC/ABAC/ReBAC | SHUGO IAM | < 50ms |
| **FileValidator** | Validar formato, tamaño e integridad de archivo | FileParser | < 100ms |
| **MappingConfigurator** | Configurar y validar mapeo de campos | DataTransformer | < 100ms |
| **DataValidator** | Validar datos transformados | — | < 200ms/1000 |
| **DuplicateDetector** | Detectar duplicados con UMA-05 | UMA-05 Integration, FallbackManager | < 100ms/registro |
| **IDAssigner** | Asignar identificadores con UMA-04 | UMA-04 Integration, FallbackManager | < 50ms/registro |
| **BatchProcessor** | Procesar lotes de registros | CheckpointManager, PersistenceManager | Variable |
| **ProgressTracker** | Rastrear progreso de importación | — | < 50ms |
| **RollbackManager** | Gestionar rollback transaccional | PersistenceManager, AuditTrailManager, CheckpointManager | < 5000ms |
| **ReportGenerator** | Generar reportes estadísticos | StatisticsCalculator | < 1000ms |
| **FallbackManager** | Gestionar fallbacks graceful | JobSchedulerService | < 100ms |
| **NotificationService** | Gestionar notificaciones a organismos | SENASA Client, Stud Book Client | < 2000ms |
| **AuditTrailManager** | Gestionar audit trail inmutable | KIZUSHI | < 200ms |
| **PersistenceManager** | Persistir datos en PostgreSQL con ACID | PostgreSQL | < 80ms/lote |
| **EventPublisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms |
| **SealingManager** | Sellar eventos con PQC + LTV en KIZUSHI | KIZUSHI, S3 | < 500ms |
| **CheckpointManager** | Gestionar checkpoints para recovery | Redis | < 100ms |
| **ScriptValidator** | Validar scripts custom en sandbox | — | < 500ms |
| **ResolutionAssistant** | Asistir en resolución de duplicados | DuplicateDetector | Variable |
| **ErrorManager** | Gestionar errores detectados | — | < 100ms |
| **StatisticsCalculator** | Calcular estadísticas de importación | — | < 500ms |
| **LegacyDataParser** | Parsear datos legacy | FileParser | < 500ms/MB |
| **JobSchedulerService** | Gestionar jobs de reintento | Bull | < 100ms |
| **UMA03Integration** | Integrar con UMA-03 para regularización | UMA-03 | < 500ms |
| **UMA04Integration** | Integrar con UMA-04 para asignación de IDs | UMA-04 | < 500ms |
| **UMA05Integration** | Integrar con UMA-05 para detección de duplicados | UMA-05 | < 1000ms |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **Importacion Aggregate** | Aggregate Root | Controlar todas las operaciones de importación masiva | 20 invariantes |
| **ImportacionBatch Entity** | Entity | Representar un lote de procesamiento | 4 invariantes |
| **ImportacionRegistro Entity** | Entity | Representar un registro individual procesado | 6 invariantes |
| **ImportacionError Entity** | Entity | Representar un error detectado | 3 invariantes |
| **ImportacionLog Entity** | Entity | Representar una entrada de audit trail inmutable | 3 invariantes |
| **ImportacionReporte Entity** | Entity | Representar un reporte estadístico | 3 invariantes |
| **MapeoCampos Entity** | Entity | Representar configuración de mapeo de campos | 3 invariantes |
| **TransformacionCustom Entity** | Entity | Representar script custom de transformación | 4 invariantes |
| **EquinoImportado Entity** | Entity | Representar un equino creado desde datos legacy | 3 invariantes |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del ImportacionCoordinator

```plantuml
@startuml UC07_C4_Code
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 4: Code — ImportacionCoordinatorService (疾風)

package "application/services" {
    class ImportacionCoordinatorService {
        - importacionRepo: ImportacionRepository
        - mapeoRepo: MapeoCamposRepository
        - transformRepo: TransformacionCustomRepository
        - authVal: AuthenticationValidator
        - authzVal: AuthorizationValidator
        - fileVal: FileValidator
        - mapConfig: MappingConfigurator
        - dataVal: DataValidator
        - dupDet: DuplicateDetector
        - idAssign: IDAssigner
        - batchProc: BatchProcessor
        - progTrack: ProgressTracker
        - rollbackMgr: RollbackManager
        - repGen: ReportGenerator
        - fallbackMgr: FallbackManager
        - auditMgr: AuditTrailManager
        - persistMgr: PersistenceManager
        - eventPub: EventPublisher
        - sealMgr: SealingManager
        - checkMgr: CheckpointManager
        - scriptVal: ScriptValidator
        - resAssist: ResolutionAssistant
        - errorMgr: ErrorManager
        - statsCalc: StatisticsCalculator
        - legacyParser: LegacyDataParser
        - jobSvc: JobSchedulerService
        - uma03Int: UMA03Integration
        - uma04Int: UMA04Integration
        - uma05Int: UMA05Integration
        - uow: UnitOfWork
        + iniciarImportacion(command: IniciarImportacionCommand, actor: ActorContext): Promise<Result<ImportacionResponse, Error>>
        + pausarImportacion(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + reanudarImportacion(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + cancelarImportacion(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + ejecutarRollback(importacionId: UUID, actor: ActorContext): Promise<Result<void, Error>>
        + consultarProgreso(importacionId: UUID, actor: ActorContext): Promise<Result<ProgresoResponse, Error>>
        + consultarLogs(importacionId: UUID, filtros: LogFiltros, actor: ActorContext): Promise<Result<LogResponse, Error>>
        + consultarReporte(importacionId: UUID, actor: ActorContext): Promise<Result<ReporteResponse, Error>>
        + exportarReporte(importacionId: UUID, formato: 'JSON' | 'PDF', actor: ActorContext): Promise<Result<ExportedReport, Error>>
        + consultarAuditTrail(importacionId: UUID, actor: ActorContext): Promise<Result<AuditEntry[], Error>>
        + configurarMapeo(command: ConfigurarMapeoCommand, actor: ActorContext): Promise<Result<MapeoResponse, Error>>
        + subirArchivo(archivo: File, actor: ActorContext): Promise<Result<ArchivoResponse, Error>>
        + ejecutarDryRun(command: DryRunCommand, actor: ActorContext): Promise<Result<DryRunResponse, Error>>
    }
}

package "application/services" {
    class FileValidatorService {
        - fileParser: FileParser
        + validateFile(archivo: File): Promise<Result<ArchivoImportacion, Error>>
        + validateFormato(archivo: File): Result<boolean, Error>
        + validateTamaño(archivo: File): Result<boolean, Error>
        + calcularChecksum(archivo: File): Result<string, Error>
    }
    
    class MappingConfiguratorService {
        - mapeoRepo: MapeoCamposRepository
        + configureMapping(command: ConfigurarMapeoCommand): Promise<Result<MapeoCampos, Error>>
        + validateMapping(mapeo: MapeoCampos): Result<void, Error>
        + getTemplates(): Result<MapeoCampos[], Error>
    }
    
    class DataTransformerService {
        - scriptVal: ScriptValidator
        + transformData(datos: DatosParseados, mapeo: MapeoCampos, transformacion?: TransformacionCustom): Promise<Result<DatosTransformados, Error>>
        + applyBaseTransformation(datos: DatosParseados, mapeo: MapeoCampos): Result<DatosTransformados, Error>
        + applyCustomTransformation(datos: DatosParseados, transformacion: TransformacionCustom): Result<DatosTransformados, Error>
    }
    
    class DuplicateDetectorService {
        - uma05Int: UMA05Integration
        - fallbackMgr: FallbackManager
        + detectDuplicates(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>
        + detectDuplicatesBulk(datos: DatosTransformados[]): Promise<Result<DuplicadoDetectado[][], Error>>
        + pauseIfHighDuplicateRate(duplicados: DuplicadoDetectado[], total: number): Promise<Result<boolean, Error>>
    }
    
    class IDAssignerService {
        - uma04Int: UMA04Integration
        - fallbackMgr: FallbackManager
        + assignIDs(datos: DatosTransformados): Promise<Result<EquinoImportado, Error>>
        + assignIDsBulk(datos: DatosTransformados[]): Promise<Result<EquinoImportado[], Error>>
    }
    
    class BatchProcessorService {
        - checkMgr: CheckpointManager
        - persistMgr: PersistenceManager
        + processBatches(datos: DatosTransformados[]): Promise<Result<void, Error>>
        + processBatch(batch: ImportacionBatch): Promise<Result<void, Error>>
        + pauseBatch(batchId: UUID): Promise<Result<void, Error>>
        + resumeBatch(batchId: UUID): Promise<Result<void, Error>>
        + cancelBatch(batchId: UUID): Promise<Result<void, Error>>
    }
    
    class RollbackManagerService {
        - persistMgr: PersistenceManager
        - auditMgr: AuditTrailManager
        - checkMgr: CheckpointManager
        + executeRollback(importacionId: UUID): Promise<Result<void, Error>>
        + executeSelectiveRollback(importacionId: UUID, batches: UUID[]): Promise<Result<void, Error>>
    }
    
    class FallbackManagerService {
        - jobSvc: JobSchedulerService
        - dupDet: DuplicateDetector
        - idAssign: IDAssigner
        - notifSvc: NotificationService
        + handleDuplicateDetectionFallback(datos: DatosTransformados): Promise<Result<DuplicadoDetectado[], Error>>
        + handleIDAssignmentFallback(datos: DatosTransformados): Promise<Result<EquinoImportado, Error>>
        + handleSENASAFallback(importacion: Importacion): Promise<Result<void, Error>>
        + handleStudBookFallback(importacion: Importacion): Promise<Result<void, Error>>
    }
}

package "domain/entities" {
    class Importacion {
        - id: UUID
        - archivo: ArchivoImportacion
        - mapeo: MapeoCampos
        - transformacion: TransformacionCustom?
        - configuracion: ConfiguracionImportacion
        - estado: EstadoImportacion
        - progreso: ProgresoImportacion
        - estadisticas: EstadisticasImportacion
        - version: number
        + static load(id: UUID, repo: ImportacionRepository): Promise<Result<Importacion, Error>>
        + iniciarImportacion(): Result<void, Error>
        + procesarLote(batch: ImportacionBatch): Result<void, Error>
        + pausarImportacion(): Result<void, Error>
        + reanudarImportacion(): Result<void, Error>
        + cancelarImportacion(): Result<void, Error>
        + ejecutarRollback(): Result<void, Error>
        + generarReporte(): Result<ImportacionReporte, Error>
    }
    
    class ImportacionBatch {
        - id: UUID
        - importacionId: UUID
        - numeroLote: number
        - tamañoLote: number
        - estado: EstadoBatch
        - checkpoint: CheckpointImportacion?
        + iniciarProcesamiento(): Result<void, Error>
        + completarProcesamiento(): Result<void, Error>
        + fallarProcesamiento(error: string): Result<void, Error>
        + guardarCheckpoint(checkpoint: CheckpointImportacion): Result<void, Error>
    }
    
    class ImportacionRegistro {
        - id: UUID
        - importacionId: UUID
        - batchId: UUID
        - numeroRegistro: number
        - datosLegacy: RegistroLegacy
        - datosTransformados: RegistroTransformado?
        - resultadoValidacion: ResultadoValidacion?
        - estado: EstadoRegistro
        - duplicadoDetectado: DuplicadoDetectado?
        - resolucionDuplicado: ResolucionDuplicado?
        - equinoImportadoId: UUID?
        + transformarDatos(datos: RegistroTransformado): Result<void, Error>
        + validarDatos(resultado: ResultadoValidacion): Result<void, Error>
        + marcarDuplicado(duplicado: DuplicadoDetectado): Result<void, Error>
        + resolverDuplicado(resolucion: ResolucionDuplicado): Result<void, Error>
        + completarImportacion(equinoId: UUID): Result<void, Error>
        + marcarError(error: string): Result<void, Error>
    }
}

package "domain/value-objects" {
    class ArchivoImportacion {
        - nombre: string
        - formato: FormatoArchivoEnum
        - tamaño: number
        - checksum: string
        - cifrado: boolean
        + static crear(nombre: string, formato: FormatoArchivoEnum, tamaño: number, checksum: string): Result<ArchivoImportacion, Error>
        + validar(): boolean
        + esCifrado(): boolean
    }
    
    class ProgresoImportacion {
        - totalRegistros: number
        - registrosProcesados: number
        - registrosExitosos: number
        - registrosFallidos: number
        - registrosDuplicados: number
        - porcentaje: number
        + static crear(total: number): Result<ProgresoImportacion, Error>
        + actualizar(procesados: number, exitosos: number, fallidos: number, duplicados: number): Result<ProgresoImportacion, Error>
        + completar(): boolean
    }
    
    class CheckpointImportacion {
        - batchId: UUID
        - ultimoRegistroProcesado: number
        - estado: JSONB
        - fechaCreacion: DateTime
        + static crear(batchId: UUID, ultimoRegistro: number, estado: JSONB): Result<CheckpointImportacion, Error>
        + restaurar(): Result<void, Error>
    }
}

package "domain/events" {
    class ImportacionIniciada {
        + importacionId: UUID
        + archivo: ArchivoImportacion
        + modo: ModoImportacion
        + toCloudEvent(): CloudEvent
    }
    
    class ImportacionCompletada {
        + importacionId: UUID
        + estadisticas: EstadisticasImportacion
        + toCloudEvent(): CloudEvent
    }
    
    class ImportacionFallida {
        + importacionId: UUID
        + error: string
        + toCloudEvent(): CloudEvent
    }
    
    class ImportacionRollback {
        + importacionId: UUID
        + razon: string
        + toCloudEvent(): CloudEvent
    }
    
    class DuplicadoDetectadoEvent {
        + importacionId: UUID
        + registroId: UUID
        + duplicado: DuplicadoDetectado
        + toCloudEvent(): CloudEvent
    }
    
    class IdentificadorAsignado {
        + importacionId: UUID
        + equinoImportadoId: UUID
        + identificadores: JSONB
        + toCloudEvent(): CloudEvent
    }
    
    class ProgresoActualizado {
        + importacionId: UUID
        + progreso: ProgresoImportacion
        + toCloudEvent(): CloudEvent
    }
    
    class LoteProcesado {
        + importacionId: UUID
        + batchId: UUID
        + estadisticas: JSONB
        + toCloudEvent(): CloudEvent
    }
    
    class ErrorDetectado {
        + importacionId: UUID
        + errorId: UUID
        + tipoError: TipoError
        + prioridad: PrioridadError
        + toCloudEvent(): CloudEvent
    }
}

ImportacionCoordinatorService --> Importacion : "loads & updates"
ImportacionCoordinatorService --> FileValidatorService : "uses"
ImportacionCoordinatorService --> MappingConfiguratorService : "uses"
ImportacionCoordinatorService --> DataTransformerService : "uses"
ImportacionCoordinatorService --> DuplicateDetectorService : "uses"
ImportacionCoordinatorService --> IDAssignerService : "uses"
ImportacionCoordinatorService --> BatchProcessorService : "uses"
ImportacionCoordinatorService --> RollbackManagerService : "uses"
ImportacionCoordinatorService --> FallbackManagerService : "uses"

Importacion --> ImportacionBatch : "has 0..*"
Importacion --> ImportacionRegistro : "has 0..*"
Importacion --> ImportacionError : "has 0..*"
Importacion --> ImportacionLog : "has 0..*"
Importacion --> ImportacionReporte : "has 0..*"
Importacion --> EquinoImportado : "has 0..*"

Importacion --> ArchivoImportacion : "has"
Importacion --> ProgresoImportacion : "has"
ImportacionBatch --> CheckpointImportacion : "has 0..1"

Importacion ..> ImportacionIniciada : "emits"
Importacion ..> ImportacionCompletada : "emits"
Importacion ..> ImportacionFallida : "emits"
Importacion ..> ImportacionRollback : "emits"
Importacion ..> DuplicadoDetectadoEvent : "emits"
Importacion ..> IdentificadorAsignado : "emits"
Importacion ..> ProgresoActualizado : "emits"
Importacion ..> LoteProcesado : "emits"
Importacion ..> ErrorDetectado : "emits"

FileValidatorService --> fileparser : "uses"
MappingConfiguratorService --> datatransformer : "uses"
DataTransformerService --> scriptval : "uses"
DuplicateDetectorService --> uma05int : "uses"
DuplicateDetectorService --> fallbackmgr : "fallback"
IDAssignerService --> uma04int : "uses"
IDAssignerService --> fallbackmgr : "fallback"
BatchProcessorService --> checkpointmgr : "uses"
RollbackManagerService --> persistmgr : "uses"
FallbackManagerService --> jobscheduler : "uses"

@enduml
```

### 7.2. Estructura de Código

```
src/
├── domain/
│   ├── entities/
│   │   ├── importacion.entity.ts
│   │   ├── importacion-batch.entity.ts
│   │   ├── importacion-registro.entity.ts
│   │   ├── importacion-error.entity.ts
│   │   ├── importacion-log.entity.ts
│   │   ├── importacion-reporte.entity.ts
│   │   ├── mapeo-campos.entity.ts
│   │   ├── transformacion-custom.entity.ts
│   │   └── equino-importado.entity.ts
│   ├── value-objects/
│   │   ├── archivo-importacion.vo.ts
│   │   ├── formato-archivo.vo.ts
│   │   ├── progreso-importacion.vo.ts
│   │   ├── estadisticas-importacion.vo.ts
│   │   ├── configuracion-importacion.vo.ts
│   │   ├── resultado-validacion.vo.ts
│   │   ├── registro-legacy.vo.ts
│   │   ├── registro-transformado.vo.ts
│   │   ├── duplicado-detectado.vo.ts
│   │   ├── resolucion-duplicado.vo.ts
│   │   ├── job-importacion.vo.ts
│   │   └── checkpoint-importacion.vo.ts
│   ├── events/
│   │   ├── importacion-iniciada.event.ts
│   │   ├── importacion-completada.event.ts
│   │   ├── importacion-fallida.event.ts
│   │   ├── importacion-pausada.event.ts
│   │   ├── importacion-reanudada.event.ts
│   │   ├── importacion-cancelada.event.ts
│   │   ├── importacion-rollback.event.ts
│   │   ├── duplicado-detectado.event.ts
│   │   ├── identificador-asignado.event.ts
│   │   ├── progreso-actualizado.event.ts
│   │   ├── lote-procesado.event.ts
│   │   └── error-detectado.event.ts
│   ├── ports/
│   │   ├── importacion-repository.port.ts
│   │   ├── mapeo-campos-repository.port.ts
│   │   └── transformacion-custom-repository.port.ts
│   └── base/
│       ├── aggregate-root.ts
│       ├── entity.ts
│       ├── value-object.ts
│       ├── domain-event.ts
│       └── result.ts
├── application/
│   ├── services/
│   │   ├── importacion-coordinator.service.ts
│   │   ├── authentication-validator.service.ts
│   │   ├── authorization-validator.service.ts
│   │   ├── file-validator.service.ts
│   │   ├── mapping-configurator.service.ts
│   │   ├── data-validator.service.ts
│   │   ├── duplicate-detector.service.ts
│   │   ├── id-assigner.service.ts
│   │   ├── batch-processor.service.ts
│   │   ├── progress-tracker.service.ts
│   │   ├── rollback-manager.service.ts
│   │   ├── report-generator.service.ts
│   │   ├── fallback-manager.service.ts
│   │   ├── notification-service.service.ts
│   │   ├── audit-trail-manager.service.ts
│   │   ├── persistence-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   ├── sealing-manager.service.ts
│   │   ├── checkpoint-manager.service.ts
│   │   ├── script-validator.service.ts
│   │   ├── resolution-assistant.service.ts
│   │   ├── error-manager.service.ts
│   │   ├── statistics-calculator.service.ts
│   │   ├── legacy-data-parser.service.ts
│   │   ├── job-scheduler.service.ts
│   │   ├── uma03-integration.service.ts
│   │   ├── uma04-integration.service.ts
│   │   └── uma05-integration.service.ts
│   ├── dtos/
│   │   ├── iniciar-importacion.command.ts
│   │   ├── dry-run.command.ts
│   │   ├── configurar-mapeo.command.ts
│   │   ├── importacion-response.dto.ts
│   │   ├── progreso-response.dto.ts
│   │   └── reporte-response.dto.ts
│   ├── factories/
│   │   ├── importacion-factory.ts
│   │   ├── mapeo-campos-factory.ts
│   │   └── transformacion-custom-factory.ts
│   └── specifications/
│       ├── archivo-valido.specification.ts
│       ├── mapeo-completo.specification.ts
│       ├── datos-transformados.specification.ts
│       └── duplicados-resueltos.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   ├── postgresql-importacion.repository.ts
│   │   ├── postgresql-mapeo-campos.repository.ts
│   │   └── postgresql-transformacion-custom.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   ├── adapters/
│   │   ├── stud-book.adapter.ts
│   │   ├── senasa.adapter.ts
│   │   ├── dna-lab.adapter.ts
│   │   ├── uma03-integration.adapter.ts
│   │   ├── uma04-integration.adapter.ts
│   │   ├── uma05-integration.adapter.ts
│   │   └── kizushi-sealing.manager.ts
│   ├── clients/
│   │   ├── stud-book.client.ts
│   │   ├── senasa.client.ts
│   │   ├── dna-lab.client.ts
│   │   ├── uma03.client.ts
│   │   ├── uma04.client.ts
│   │   └── uma05.client.ts
│   ├── parsers/
│   │   ├── csv-parser.ts
│   │   ├── excel-parser.ts
│   │   ├── json-parser.ts
│   │   ├── xml-parser.ts
│   │   └── legacy-parser.ts
│   ├── transformers/
│   │   ├── base-transformer.ts
│   │   └── custom-transformer.ts
│   ├── schedulers/
│   │   ├── reintento-certificado.scheduler.ts
│   │   ├── reintento-notificacion-senasa.scheduler.ts
│   │   └── reintento-notificacion-studbook.scheduler.ts
│   └── sandboxes/
│       ├── javascript-sandbox.ts
│       └── python-sandbox.ts
└── interface/
    ├── controllers/
    │   └── importacion.controller.ts
    └── adapters/
        └── webform-importacion.adapter.ts
```

---

## 8. Event Storming del UC07

### 8.1. Diagrama de Event Storming

```plantuml
@startuml UC07_Event_Storming
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Event Storming — UC07: Importación Masiva de Equinos Legacy (疾風)

' ===== ACTORES =====
actor "DMS" as DMS
actor "Admin" as Admin
actor "Validador" as Validador

' ===== COMMANDS =====
command "Iniciar Importación" as CmdIniciar
command "Pausar Importación" as CmdPausar
command "Reanudar Importación" as CmdReanudar
command "Cancelar Importación" as CmdCancelar
command "Ejecutar Rollback" as CmdRollback
command "Configurar Mapeo" as CmdMapeo
command "Subir Archivo" as CmdArchivo
command "Ejecutar Dry-Run" as CmdDryRun
command "Resolver Duplicado" as CmdResolverDup
command "Validar Script Custom" as CmdValidarScript
command "Asistir Resolución" as CmdAsistirRes
command "Consultar Progreso" as CmdConsultarProg
command "Consultar Reporte" as CmdConsultarRep

' ===== EVENTS =====
event "ImportacionIniciada" as EvtIniciada
event "ImportacionCompletada" as EvtCompletada
event "ImportacionFallida" as EvtFallida
event "ImportacionPausada" as EvtPausada
event "ImportacionReanudada" as EvtReanudada
event "ImportacionCancelada" as EvtCancelada
event "ImportacionRollback" as EvtRollback
event "ArchivoValidado" as EvtArchivoVal
event "MapeoConfigurado" as EvtMapeoConf
event "DatosParseados" as EvtDatosParse
event "DatosTransformados" as EvtDatosTrans
event "DatosValidados" as EvtDatosVal
event "DuplicadoDetectado" as EvtDupDetectado
event "DuplicadoResuelto" as EvtDupResuelto
event "IdentificadorAsignado" as EvtIDAsignado
event "LoteProcesado" as EvtLoteProc
event "CheckpointGuardado" as EvtCheckpoint
event "ProgresoActualizado" as EvtProgreso
event "ReporteGenerado" as EvtReporte
event "NotificacionSENASAEnviada" as EvtNotifSENASA
event "NotificacionStudBookEnviada" as EvtNotifStudBook
event "FallbackActivado" as EvtFallback
event "ErrorDetectado" as EvtError
event "RollbackEjecutado" as EvtRollbackEjec
event "DryRunCompletado" as EvtDryRun
event "ScriptValidado" as EvtScriptVal

' ===== AGGREGATES =====
aggregate "Importacion" as AggImportacion
aggregate "ImportacionBatch" as AggBatch
aggregate "ImportacionRegistro" as AggRegistro
aggregate "ImportacionError" as AggError
aggregate "ImportacionLog" as AggLog
aggregate "ImportacionReporte" as AggReporte
aggregate "MapeoCampos" as AggMapeo
aggregate "TransformacionCustom" as AggTransform
aggregate "EquinoImportado" as AggEquinoImp

' ===== POLICIES =====
policy "Validar Formato Archivo" as PolFormato
policy "Validar Tamaño Archivo" as PolTamaño
policy "Validar Integridad Archivo" as PolIntegridad
policy "Parsear según Formato" as PolParsear
policy "Aplicar Mapeo Configurable" as PolMapeo
policy "Transformar Datos Legacy" as PolTransformar
policy "Validar Datos Transformados" as PolValidar
policy "Detectar Duplicados en Bulk" as PolDetectar
policy "Pausar si > 50% Duplicados" as PolPausar
policy "Asignar IDs en Bulk" as PolAsignar
policy "Procesar por Lotes" as PolProcesar
policy "Guardar Checkpoint" as PolCheckpoint
policy "Persistir en BD" as PolPersistir
policy "Registrar Genealogía" as PolGenealogia
policy "Marcar para Regularización" as PolRegularizar
policy "Emitir Eventos" as PolEmitir
policy "Sellar con PQC + LTV" as PolSellar
policy "Notificar a SENASA" as PolNotifSENASA
policy "Notificar a Stud Books" as PolNotifStudBook
policy "Fallback a Asignación Local" as PolFallbackID
policy "Fallback a Detección Local" as PolFallbackDup
policy "Fallback a Notificación Diferida" as PolFallbackNotif
policy "Ejecutar Rollback" as PolRollback
policy "Generar Reporte Estadístico" as PolReporte
policy "Asistir Resolución de Duplicados" as PolAsistir
policy "Validar Script Custom" as PolScript

' ===== READ MODELS =====
readmodel "Lista de Importaciones Activas" as RMActivas
readmodel "Lista de Importaciones Completadas" as RMCompletadas
readmodel "Progreso en Tiempo Real" as RMProgreso
readmodel "Estadísticas de Importación" as RMEstadisticas
readmodel "Lista de Duplicados Detectados" as RMDuplicados
readmodel "Lista de Errores Detectados" as RMErrores
readmodel "Lista de Checkpoints" as RMCheckpoints
readmodel "Reporte Estadístico" as RMReporte
readmodel "Audit Trail Completo" as RMAudit

' ===== EXTERNAL SYSTEMS =====
system "Sistemas Legacy" as LegacyAPI
system "SENASA API" as SENASAAPI
system "Stud Book APIs" as StudBookAPIs
system "UMA-03" as UMA03
system "UMA-04" as UMA04
system "UMA-05" as UMA05
system "KIZUSHI" as KIZUSHI

' ===== HOTSPOTS =====
hotspot "¿Qué pasa si archivo legacy es muy grande?" as Hot1
hotspot "¿Cómo garantizar protección de datos legacy?" as Hot2
hotspot "¿Cómo manejar rollback de millones de registros?" as Hot3
hotspot "¿Cómo asegurar integridad de mapeo configurable?" as Hot4
hotspot "¿Cómo gestionar reintentos de jobs?" as Hot5
hotspot "¿Cómo validar scripts custom de forma segura?" as Hot6
hotspot "¿Cómo detectar duplicados en bulk eficientemente?" as Hot7
hotspot "¿Cómo asignar IDs únicos en bulk?" as Hot8

' ===== FLUJO PRINCIPAL: INICIO DE IMPORTACIÓN =====
DMS --> CmdArchivo
CmdArchivo --> AggImportacion : "subir"
AggImportacion --> PolFormato : "validate()"
PolFormato --> AggImportacion : "validate"
AggImportacion --> PolTamaño : "validate()"
PolTamaño --> AggImportacion : "validate"
AggImportacion --> PolIntegridad : "validate()"
PolIntegridad --> AggImportacion : "validate"
AggImportacion --> EvtArchivoVal : "emit"
EvtArchivoVal --> RMAudit : "record"

DMS --> CmdMapeo
CmdMapeo --> AggMapeo : "configure"
AggMapeo --> EvtMapeoConf : "emit"
EvtMapeoConf --> RMAudit : "record"

DMS --> CmdIniciar
CmdIniciar --> AggImportacion : "iniciar"
AggImportacion --> PolParsear : "parse"
PolParsear --> LegacyAPI : "read"
LegacyAPI --> PolParsear : "data"
PolParsear --> AggImportacion : "parsed"
AggImportacion --> EvtDatosParse : "emit"
EvtDatosParse --> RMAudit : "record"

AggImportacion --> PolMapeo : "apply"
PolMapeo --> AggMapeo : "mapping"
AggMapeo --> PolMapeo : "config"
PolMapeo --> AggImportacion : "mapped"

AggImportacion --> PolTransformar : "transform"
PolTransformar --> AggTransform : "script"
AggTransform --> PolTransformar : "transformed"
PolTransformar --> AggImportacion : "transformed"
AggImportacion --> EvtDatosTrans : "emit"
EvtDatosTrans --> RMAudit : "record"

AggImportacion --> PolValidar : "validate"
PolValidar --> AggImportacion : "validated"
AggImportacion --> EvtDatosVal : "emit"
EvtDatosVal --> RMAudit : "record"

' ===== FLUJO: DETECCIÓN DE DUPLICADOS =====
EvtDatosVal --> PolDetectar : "trigger"
PolDetectar --> AggRegistro : "create"
AggRegistro --> UMA05 : "detect"
UMA05 --> AggRegistro : "result"
AggRegistro --> EvtDupDetectado : "emit"
EvtDupDetectado --> RMDuplicados : "update"
EvtDupDetectado --> RMAudit : "record"

' ===== FLUJO: PAUSA SI > 50% DUPLICADOS =====
EvtDupDetectado --> PolPausar : "check"
PolPausar --> AggImportacion : "pause"
AggImportacion --> EvtPausada : "emit"
EvtPausada --> RMAudit : "record"

' ===== FLUJO: RESOLUCIÓN DE DUPLICADOS =====
Validador --> CmdResolverDup
CmdResolverDup --> AggRegistro : "resolve"
AggRegistro --> PolAsistir : "assist"
PolAsistir --> AggRegistro : "suggestion"
AggRegistro --> EvtDupResuelto : "emit"
EvtDupResuelto --> RMAudit : "record"

' ===== FLUJO: ASIGNACIÓN DE IDs =====
EvtDupResuelto --> PolAsignar : "trigger"
PolAsignar --> AggEquinoImp : "create"
AggEquinoImp --> UMA04 : "assign"
alt [UMA-04 disponible]
    UMA04 --> AggEquinoImp : "IDs"
    AggEquinoImp --> EvtIDAsignado : "emit"
else [UMA-04 no disponible]
    UMA04 --> AggEquinoImp : "error"
    AggEquinoImp --> PolFallbackID : "fallback"
    PolFallbackID --> AggEquinoImp : "local IDs"
    AggEquinoImp --> EvtIDAsignado : "emit"
    AggEquinoImp --> EvtFallback : "emit"
end
EvtIDAsignado --> RMAudit : "record"

' ===== FLUJO: PROCESAMIENTO POR LOTES =====
EvtIDAsignado --> PolProcesar : "trigger"
PolProcesar --> AggBatch : "create"
AggBatch --> PolCheckpoint : "save"
PolCheckpoint --> AggBatch : "checkpoint"
AggBatch --> EvtCheckpoint : "emit"
EvtCheckpoint --> RMCheckpoints : "update"

AggBatch --> PolPersistir : "persist"
PolPersistir --> AggRegistro : "save"
AggRegistro --> EvtLoteProc : "emit"
EvtLoteProc --> RMProgreso : "update"
EvtLoteProc --> RMAudit : "record"

' ===== FLUJO: INTEGRACIÓN CON OTROS UCs =====
EvtLoteProc --> PolGenealogia : "trigger"
PolGenealogia --> UMA03 : "register"
UMA03 --> PolGenealogia : "ok"

EvtLoteProc --> PolRegularizar : "trigger"
PolRegularizar --> UMA03 : "mark"
UMA03 --> PolRegularizar : "ok"

' ===== FLUJO: EMISIÓN DE EVENTOS =====
EvtLoteProc --> PolEmitir : "trigger"
PolEmitir --> AggImportacion : "emit"
AggImportacion --> EvtIniciada : "emit"
AggImportacion --> EvtCompletada : "emit"
AggImportacion --> EvtFallida : "emit"
AggImportacion --> EvtPausada : "emit"
AggImportacion --> EvtReanudada : "emit"
AggImportacion --> EvtCancelada : "emit"
AggImportacion --> EvtRollback : "emit"

' ===== FLUJO: SELLADO CON PQC + LTV =====
EvtIniciada --> PolSellar : "trigger"
PolSellar --> KIZUSHI : "seal"
KIZUSHI --> PolSellar : "ltv_ref"

' ===== FLUJO: NOTIFICACIONES =====
EvtCompletada --> PolNotifSENASA : "trigger"
PolNotifSENASA --> SENASAAPI : "notify"
alt [SENASA disponible]
    SENASAAPI --> PolNotifSENASA : "ok"
    PolNotifSENASA --> EvtNotifSENASA : "emit"
else [SENASA no disponible]
    SENASAAPI --> PolNotifSENASA : "error"
    PolNotifSENASA --> PolFallbackNotif : "fallback"
    PolFallbackNotif --> EvtFallback : "emit"
end
EvtNotifSENASA --> RMAudit : "record"

EvtCompletada --> PolNotifStudBook : "trigger"
PolNotifStudBook --> StudBookAPIs : "notify"
alt [Stud Book disponible]
    StudBookAPIs --> PolNotifStudBook : "ok"
    PolNotifStudBook --> EvtNotifStudBook : "emit"
else [Stud Book no disponible]
    StudBookAPIs --> PolNotifStudBook : "error"
    PolNotifStudBook --> PolFallbackNotif : "fallback"
    PolFallbackNotif --> EvtFallback : "emit"
end
EvtNotifStudBook --> RMAudit : "record"

' ===== FLUJO: GENERACIÓN DE REPORTE =====
EvtCompletada --> PolReporte : "trigger"
PolReporte --> AggReporte : "create"
AggReporte --> EvtReporte : "emit"
EvtReporte --> RMReporte : "update"
EvtReporte --> RMEstadisticas : "update"
EvtReporte --> RMAudit : "record"

' ===== FLUJO: ROLLBACK =====
Admin --> CmdRollback
CmdRollback --> AggImportacion : "rollback"
AggImportacion --> PolRollback : "execute"
PolRollback --> AggBatch : "rollback"
PolRollback --> AggRegistro : "rollback"
PolRollback --> AggEquinoImp : "rollback"
AggImportacion --> EvtRollbackEjec : "emit"
EvtRollbackEjec --> RMAudit : "record"

' ===== FLUJO: DRY-RUN =====
DMS --> CmdDryRun
CmdDryRun --> AggImportacion : "dry-run"
AggImportacion --> PolParsear : "parse"
AggImportacion --> PolMapeo : "apply"
AggImportacion --> PolTransformar : "transform"
AggImportacion --> PolValidar : "validate"
AggImportacion --> PolDetectar : "detect"
AggImportacion --> EvtDryRun : "emit"
EvtDryRun --> RMReporte : "update"

' ===== FLUJO: VALIDACIÓN DE SCRIPT CUSTOM =====
DMS --> CmdValidarScript
CmdValidarScript --> AggTransform : "validate"
AggTransform --> PolScript : "validate"
PolScript --> AggTransform : "validated"
AggTransform --> EvtScriptVal : "emit"
EvtScriptVal --> RMAudit : "record"

' ===== FLUJO: CONSULTA DE PROGRESO =====
Admin --> CmdConsultarProg
CmdConsultarProg --> AggImportacion : "query"
AggImportacion --> RMProgreso : "read"

' ===== FLUJO: CONSULTA DE REPORTE =====
Admin --> CmdConsultarRep
CmdConsultarRep --> AggReporte : "query"
AggReporte --> RMReporte : "read"

note right of Hot1
  **Hotspot 1:**
  Archivos legacy pueden ser
  muy grandes (hasta 10GB)
  Requiere streaming + chunking
end note

note right of Hot2
  **Hotspot 2:**
  Protección especial de datos
  legacy (GDPR Art. 25)
  Cifrado AES-256-GCM
end note

note right of Hot3
  **Hotspot 3:**
  Rollback de millones de
  registros requiere transacción
  ACID + Unit of Work
end note

note right of Hot4
  **Hotspot 4:**
  Mapeo configurable debe
  validarse exhaustivamente
  antes de aplicar
end note

note right of Hot5
  **Hotspot 5:**
  Gestión de reintentos con
  exponential backoff
  Job Scheduler Service
end note

note right of Hot6
  **Hotspot 6:**
  Validación de scripts custom
  en sandbox seguro
  ScriptValidator
end note

note right of Hot7
  **Hotspot 7:**
  Detección de duplicados en
  bulk con UMA-05
  Fallback a detección local
end note

note right of Hot8
  **Hotspot 8:**
  Asignación de IDs únicos
  en bulk con UMA-04
  Fallback a asignación local
end note

@enduml
```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **ImportacionIniciada** | Importacion | Iniciar Importación | KIZUSHI, NOTIFY |
| **ImportacionCompletada** | Importacion | Completar Importación | KIZUSHI, NOTIFY, UMA-03, UMA-04, UMA-05 |
| **ImportacionFallida** | Importacion | Fallar Importación | KIZUSHI, NOTIFY |
| **ImportacionPausada** | Importacion | Pausar Importación | KIZUSHI, NOTIFY |
| **ImportacionReanudada** | Importacion | Reanudar Importación | KIZUSHI, NOTIFY |
| **ImportacionCancelada** | Importacion | Cancelar Importación | KIZUSHI, NOTIFY |
| **ImportacionRollback** | Importacion | Ejecutar Rollback | KIZUSHI, NOTIFY |
| **ArchivoValidado** | Importacion | Subir Archivo | KIZUSHI |
| **MapeoConfigurado** | MapeoCampos | Configurar Mapeo | KIZUSHI |
| **DatosParseados** | Importacion | Parsear Archivo | KIZUSHI |
| **DatosTransformados** | Importacion | Transformar Datos | KIZUSHI |
| **DatosValidados** | Importacion | Validar Datos | KIZUSHI |
| **DuplicadoDetectado** | ImportacionRegistro | Detectar Duplicados | KIZUSHI, UMA-05 |
| **DuplicadoResuelto** | ImportacionRegistro | Resolver Duplicado | KIZUSHI |
| **IdentificadorAsignado** | EquinoImportado | Asignar IDs | KIZUSHI, UMA-04 |
| **LoteProcesado** | ImportacionBatch | Procesar Lote | KIZUSHI |
| **CheckpointGuardado** | ImportacionBatch | Guardar Checkpoint | KIZUSHI |
| **ProgresoActualizado** | Importacion | Actualizar Progreso | NOTIFY |
| **ReporteGenerado** | ImportacionReporte | Generar Reporte | KIZUSHI |
| **NotificacionSENASAEnviada** | Importacion | Notificar SENASA | KIZUSHI |
| **NotificacionStudBookEnviada** | Importacion | Notificar Stud Book | KIZUSHI |
| **FallbackActivado** | Importacion | Activar Fallback | KIZUSHI, NOTIFY |
| **ErrorDetectado** | ImportacionError | Detectar Error | KIZUSHI |
| **RollbackEjecutado** | Importacion | Ejecutar Rollback | KIZUSHI |
| **DryRunCompletado** | Importacion | Completar Dry-Run | KIZUSHI |
| **ScriptValidado** | TransformacionCustom | Validar Script | KIZUSHI |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **Hot1: Archivo legacy muy grande** | Archivos legacy pueden ser muy grandes (hasta 10GB) | Streaming + chunking + batch processing |
| **Hot2: Protección de datos legacy** | Datos legacy contienen información sensible (GDPR Art. 25) | Cifrado AES-256-GCM + audit trail específico |
| **Hot3: Rollback de millones de registros** | Rollback de millones de registros requiere transacción ACID | Unit of Work pattern + savepoints |
| **Hot4: Integridad de mapeo configurable** | Mapeo configurable debe validarse exhaustivamente | Validación en sandbox + preview |
| **Hot5: Gestión de reintentos** | Gestión de reintentos con exponential backoff | Job Scheduler Service + distributed locks |
| **Hot6: Validación de scripts custom** | Validación de scripts custom en sandbox seguro | ScriptValidator + sandbox isolation |
| **Hot7: Detección de duplicados en bulk** | Detección de duplicados en bulk con UMA-05 | Batch processing + fallback a detección local |
| **Hot8: Asignación de IDs en bulk** | Asignación de IDs únicos en bulk con UMA-04 | Batch processing + fallback a asignación local |

---

## 9. User Journey Map

### 9.1. Journey del Data Migration Specialist

```plantuml
@startuml UC07_Journey_DMS
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title User Journey Map — Data Migration Specialist (疾風)

|Fase|Awareness|Consideration|Decision|Action|Post-Action|
|---|---|---|---|---|---|
|**Actividades**|Recibe solicitud de migración de datos legacy|Evalúa formatos legacy, configura mapeo, valida con dry-run|Decide usar HAYATE para migración|Sube archivo, configura mapeo, aprueba importación, monitorea progreso|Recibe confirmación, consulta reporte, exporta resultados|
|**Pensamientos**|"Necesito migrar 50,000 equinos desde el sistema legacy"|¿Los formatos legacy son compatibles? ¿El mapeo es correcto?|"Voy a usar HAYATE para migrar los datos"|¿El sistema procesará correctamente? ¿Habrá errores?|"¡Migración completada! Reporte disponible"|
|**Emociones**|😊 Motivado|🤔 Pensativo|✅ Decidido|😰 Tenso|😊 Satisfecho|
|**Pain Points**|Necesita reunir toda la documentación legacy|Formatos legacy heterogéneos, mapeo complejo|Necesita validar antes de ejecutar|Archivos grandes, posibles errores de transformación|Necesita saber estado final de migración|
|**Oportunidades**|Documentación guiada|Templates de mapeo predefinidos|Modo dry-run para validación|Dashboard de progreso en tiempo real|Reporte estadístico exportable|
|**Touchpoints**|Email/Documentación|WebForm|WebForm|WebForm|Email/Dashboard|
|**Duración**|Inmediato|30-60 minutos|1 minuto|Horas (depende del volumen)|Inmediato|

@enduml
```

### 9.2. Journey del Administrador

```plantuml
@startuml UC07_Journey_Admin
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title User Journey Map — Administrador (疾風)

|Fase|Awareness|Consideration|Decision|Action|Post-Action|
|---|---|---|---|---|---|
|**Actividades**|Recibe notificación de importación en progreso|Monitorea dashboard de progreso, revisa logs|Decide si aprobar rollback o continuar|Aprueba rollback, pausa/reanuda/cancela importación|Recibe confirmación, consulta audit trail|
|**Pensamientos**|"Hay una importación en progreso"|¿Todo va bien? ¿Hay errores? ¿Necesito intervenir?|"Voy a aprobar el rollback"|¿El rollback se ejecutará correctamente?|"Rollback completado, audit trail preservado"|
|**Emociones**|😐 Neutral|🤔 Preocupado|✅ Decidido|😰 Tenso|😊 Aliviado|
|**Pain Points**|Necesita saber estado de importación|Posibles errores críticos|Necesita aprobar rollback rápidamente|Necesita saber resultado del rollback|Necesita audit trail completo|
|**Oportunidades**|Dashboard en tiempo real|Alertas automáticas|Aprobación rápida de rollback|Rollback transaccional completo|Audit trail inmutable|
|**Touchpoints**|Dashboard|Dashboard|WebForm|WebForm|Dashboard/Audit Trail|
|**Duración**|Inmediato|Continuo|1 minuto|Minutos (rollback)|Inmediato|

@enduml
```

### 9.3. Journey del Validador Humano

```plantuml
@startuml UC07_Journey_Validador
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title User Journey Map — Validador Humano (疾風)

|Fase|Awareness|Consideration|Decision|Action|Post-Action|
|---|---|---|---|---|---|
|**Actividades**|Recibe notificación de duplicados detectados|Revisa lista de duplicados, evalúa sugerencias|Decide cómo resolver cada duplicado|Resuelve duplicados manualmente, aprueba continuación|Recibe confirmación de resolución|
|**Pensamientos**|"Hay duplicados que necesitan resolución manual"|¿Las sugerencias del sistema son correctas?|"Voy a resolver estos duplicados"|¿Mi resolución es correcta? ¿El sistema la aceptará?|"Duplicados resueltos, importación continúa"|
|**Emociones**|😐 Neutral|🤔 Analítico|✅ Decidido|😰 Tenso|😊 Satisfecho|
|**Pain Points**|Necesita revisar muchos duplicados|Sugerencias pueden ser incorrectas|Necesita justificar cada resolución|Necesita saber si resolución fue aceptada|Necesita saber estado final|
|**Oportunidades**|Lista priorizada de duplicados|Sugerencias asistidas por el sistema|Justificación guiada|Validación en tiempo real|Confirmación inmediata|
|**Touchpoints**|Email/Notificación|WebForm|WebForm|WebForm|Email/Dashboard|
|**Duración**|Inmediato|Variable (depende del volumen)|Variable|Variable|Inmediato|

@enduml
```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Importación Completa con Validación de Stud Book

```
**Actores:** Data Migration Specialist, HAYATE System, Stud Book API, SENASA, UMA-05, UMA-04, UMA-03

**Historia:**
1. DMS inicia proceso de importación masiva de 50,000 equinos desde archivo Excel legacy
2. HAYATE valida autenticación y permisos del DMS
3. DMS sube archivo Excel con 50,000 equinos
4. HAYATE valida formato (Excel), tamaño (500MB) e integridad (checksum SHA-256)
5. HAYATE parsea archivo y extrae 50,000 registros estructurados
6. DMS configura mapeo de campos (legacy → HAYATE)
7. HAYATE valida mapeo configurado
8. HAYATE transforma datos legacy al esquema HAYATE
9. HAYATE valida datos transformados (estructura, tipos, rangos, unicidad)
10. HAYATE solicita detección de duplicados a UMA-05
11. UMA-05 analiza 50,000 registros y detecta 500 duplicados (1%)
12. HAYATE marca los 500 duplicados
13. Validador Humano revisa los 500 duplicados
14. Validador Humano resuelve los 500 duplicados manualmente
15. HAYATE solicita asignación de IDs a UMA-04
16. UMA-04 asigna UELN, DID y código de caso a 50,000 equinos
17. HAYATE crea job de importación asíncrona
18. HAYATE divide 50,000 registros en 50 lotes de 1,000 registros cada uno
19. HAYATE procesa cada lote en paralelo:
    - Guarda checkpoint
    - Persiste registros en BD (transacción ACID)
    - Actualiza progreso en dashboard
    - Crea entrada en audit trail
20. Admin monitorea progreso en dashboard
21. HAYATE registra genealogía en UMA-03
22. HAYATE marca equinos para regularización posterior en UMA-03
23. HAYATE emite eventos de dominio (ImportacionIniciada, ImportacionCompletada, DuplicadoDetectado, IdentificadorAsignado, LoteProcesado)
24. HAYATE sella eventos con PQC + LTV en KIZUSHI
25. HAYATE notifica a SENASA la importación
26. SENASA confirma recepción
27. HAYATE notifica a stud books la importación
28. Stud Book confirma recepción
29. HAYATE notifica al DMS
30. HAYATE notifica al Admin
31. HAYATE genera reporte estadístico
32. HAYATE retorna HTTP 200 OK con reporte
33. DMS recibe confirmación con reporte
34. Admin consulta reporte estadístico
```

### 10.2. Historia 2: Fallback a Asignación Local cuando UMA-04 no está Disponible

```
**Actores:** Data Migration Specialist, HAYATE System, UMA-04, Fallback Manager

**Historia:**
1. DMS solicita asignación de IDs a UMA-04
2. HAYATE intenta asignar IDs con UMA-04
3. UMA-04 no responde (timeout > 500ms)
4. Circuit breaker de UMA-04 se abre (tras 5 fallos consecutivos)
5. HAYATE detecta que UMA-04 no está disponible
6. HAYATE activa fallback a asignación local
7. HAYATE asigna IDs localmente:
   - UELN provisional
   - DID provisional
   - Código de caso
8. HAYATE marca equinos para sincronización posterior con UMA-04
9. HAYATE crea job de sincronización diferida
10. HAYATE notifica al DMS sobre asignación local
11. HAYATE loguea en audit trail
12. Job de sincronización se ejecuta cada hora
13. En tercer reintento, UMA-04 está disponible
14. HAYATE sincroniza IDs locales con UMA-04
15. HAYATE actualiza estado de sincronización
16. HAYATE notifica al DMS sobre sincronización completada
```

### 10.3. Historia 3: Rollback Completo cuando BD Falla

```
**Actores:** Administrador, HAYATE System, PostgreSQL, Rollback Manager

**Historia:**
1. HAYATE está procesando lote de 1,000 registros
2. HAYATE intenta persistir lote en PostgreSQL
3. PostgreSQL falla (error de BD)
4. HAYATE detecta error crítico
5. HAYATE ejecuta rollback completo:
   - Revierte equinos importados
   - Revierte registros
   - Revierte lotes
   - Revierte importación
6. HAYATE retorna HTTP 500 Internal Server Error
7. HAYATE alerta a SRE team
8. HAYATE loguea error en KIZUSHI
9. Admin revisa logs y decide reintentar
10. Admin solicita rollback explícito
11. HAYATE ejecuta rollback transaccional con Unit of Work
12. HAYATE loguea rollback en audit trail
13. HAYATE notifica al Admin sobre rollback completado
14. Sistema queda en estado original, sin cambios persistidos
```

### 10.4. Historia 4: Transformación Custom con Script en Sandbox

```
**Actores:** Data Migration Specialist, HAYATE System, Script Validator, Sandbox

**Historia:**
1. DMS configura script custom de transformación
2. HAYATE valida script en sandbox seguro:
   - Verifica sintaxis
   - Verifica seguridad
   - Ejecuta en entorno aislado
3. Script es válido
4. HAYATE aplica transformación custom durante procesamiento:
   - Ejecuta script por cada lote de registros
   - Valida resultados de transformación
5. HAYATE continúa con flujo normal
6. Importación completada con transformación custom aplicada
```

### 10.5. Historia 5: Notificación Diferida cuando SENASA no está Disponible

```
**Actores:** HAYATE System, SENASA API, Fallback Manager, Job Scheduler

**Historia:**
1. HAYATE intenta notificar importación a SENASA
2. SENASA API no responde (timeout > 2000ms)
3. Circuit breaker de SENASA se abre (tras 5 fallos consecutivos)
4. HAYATE detecta que SENASA no está disponible
5. HAYATE activa fallback a notificación diferida
6. HAYATE crea job de notificación diferida con exponential backoff:
   - 1er reintento: 1 minuto
   - 2do reintento: 5 minutos
   - 3er reintento: 15 minutos
   - 4to reintento: 1 hora
   - 5to reintento: 6 horas
7. HAYATE bufferiza notificación en cola persistente
8. HAYATE marca notificación como "pendiente"
9. HAYATE notifica al DMS sobre notificación pendiente
10. HAYATE loguea en audit trail
11. HAYATE continúa con flujo normal
12. Job de reintento se ejecuta en segundo intento (5 minutos)
13. SENASA API está disponible
14. HAYATE notifica importación a SENASA
15. SENASA confirma recepción
16. HAYATE actualiza estado de notificación como "completada"
17. HAYATE emite evento NotificacionSENASACompletada
```

### 10.6. Historia 6: Integración Bidireccional con UMA-03, UMA-04, UMA-05

```
**Actores:** HAYATE System, UMA-03, UMA-04, UMA-05

**Historia:**
1. DMS solicita registro de importación
2. HAYATE solicita detección de duplicados a UMA-05
3. UMA-05 analiza 50,000 registros
4. UMA-05 retorna "sin duplicados" (o lista de duplicados)
5. HAYATE continúa con registro
6. HAYATE crea registro de importación
7. HAYATE solicita asignación de IDs a UMA-04
8. UMA-04 asigna UELN, DID, código de caso
9. UMA-04 retorna confirmación
10. HAYATE continúa con validación y certificación
11. HAYATE emite eventos de dominio
12. UMA-05 consume eventos para actualizar índices de duplicados
13. UMA-04 consume eventos para actualizar índices de IDs
14. HAYATE solicita regularización a UMA-03
15. UMA-03 marca equinos para regularización posterior
16. UMA-03 retorna confirmación
17. HAYATE actualiza estado de regularización
```

---

## 11. Example Mapping

### 11.1. Regla: Formato de Archivo Soportado

**Regla:** El sistema debe aceptar archivos en formatos CSV, Excel, JSON, XML y legacy propietarios.

| Ejemplo | Formato | Resultado |
|---------|---------|-----------|
| **Válido** | CSV | ✅ Aceptado |
| **Válido** | Excel (.xlsx) | ✅ Aceptado |
| **Válido** | Excel (.xls) | ✅ Aceptado |
| **Válido** | JSON | ✅ Aceptado |
| **Válido** | XML | ✅ Aceptado |
| **Válido** | Legacy propietario | ✅ Aceptado |
| **Inválido** | PDF | ❌ Rechazado: "Formato no soportado" |
| **Inválido** | Word (.docx) | ❌ Rechazado: "Formato no soportado" |
| **Inválido** | Imagen (.jpg) | ❌ Rechazado: "Formato no soportado" |

**Preguntas abiertas:**
- ¿Qué pasa si el formato legacy no está documentado? → Ingeniería inversa + parser custom
- ¿Se puede agregar soporte para nuevos formatos? → Sí, con Strategy pattern

---

### 11.2. Regla: Tamaño Máximo de Archivo

**Regla:** El tamaño máximo de archivo es 10GB.

| Ejemplo | Tamaño | Resultado |
|---------|--------|-----------|
| **Válido** | 1MB | ✅ Aceptado |
| **Válido** | 100MB | ✅ Aceptado |
| **Válido** | 1GB | ✅ Aceptado |
| **Válido** | 10GB | ✅ Aceptado (límite) |
| **Inválido** | 10.1GB | ❌ Rechazado: "Tamaño excede el límite de 10GB" |
| **Inválido** | 100GB | ❌ Rechazado: "Tamaño excede el límite de 10GB" |

**Preguntas abiertas:**
- ¿Qué pasa si el archivo es muy grande? → Streaming + chunking + batch processing
- ¿Se puede aumentar el límite? → Sí, con configuración

---

### 11.3. Regla: Mapeo de Campos Configurable

**Regla:** El mapeo de campos debe ser configurable por el usuario.

| Ejemplo | Mapeo | Resultado |
|---------|-------|-----------|
| **Válido** | nombre → name, fecha → birth_date | ✅ Aceptado |
| **Válido** | Template predefinido CSV | ✅ Aceptado |
| **Válido** | Template predefinido Excel | ✅ Aceptado |
| **Inválido** | Mapeo incompleto (falta campo obligatorio) | ❌ Rechazado: "Mapeo incompleto" |
| **Inválido** | Mapeo con tipos incompatibles | ❌ Rechazado: "Tipos incompatibles" |
| **Inválido** | Mapeo duplicado | ❌ Rechazado: "Mapeo duplicado" |

**Preguntas abiertas:**
- ¿Quién mantiene los templates predefinidos? → Domain Expert + Data Architect
- ¿Se puede actualizar el mapeo? → Sí, con versionado

---

### 11.4. Regla: Detección de Duplicados en Bulk

**Regla:** La detección de duplicados debe ejecutarse sobre miles de registros simultáneamente.

| Ejemplo | Duplicados | Resultado |
|---------|-----------|-----------|
| **Válido** | 0 duplicados | ✅ Continuar |
| **Válido** | 100 duplicados (0.2%) | ✅ Continuar con resolución |
| **Válido** | 5,000 duplicados (10%) | ✅ Pausar + resolución manual |
| **Inválido** | 25,000 duplicados (50%) | ❌ Pausar + intervención manual |
| **Inválido** | 30,000 duplicados (60%) | ❌ Pausar + intervención manual |

**Preguntas abiertas:**
- ¿Qué pasa si UMA-05 no está disponible? → Fallback a detección local
- ¿Cuánto tiempo tarda la detección en bulk? → < 100ms por registro

---

### 11.5. Regla: Asignación de IDs en Bulk

**Regla:** La asignación de IDs debe ejecutarse sobre miles de registros simultáneamente.

| Ejemplo | IDs | Resultado |
|---------|-----|-----------|
| **Válido** | 50,000 UELN únicos | ✅ Aceptado |
| **Válido** | 50,000 DID únicos | ✅ Aceptado |
| **Válido** | 50,000 códigos de caso únicos | ✅ Aceptado |
| **Inválido** | UELN duplicado | ❌ Rechazado: "UELN duplicado" |
| **Inválido** | DID duplicado | ❌ Rechazado: "DID duplicado" |
| **Inválido** | Código de caso duplicado | ❌ Rechazado: "Código de caso duplicado" |

**Preguntas abstractas:**
- ¿Qué pasa si UMA-04 no está disponible? → Fallback a asignación local
- ¿Cuánto tiempo tarda la asignación en bulk? → < 50ms por registro

---

### 11.6. Regla: Procesamiento Asíncrono con Jobs

**Regla:** El procesamiento debe ser asíncrono con jobs en cola.

| Ejemplo | Job | Resultado |
|---------|-----|-----------|
| **Válido** | Job programado | ✅ Aceptado |
| **Válido** | Job ejecutándose | ✅ En progreso |
| **Válido** | Job completado | ✅ Completado |
| **Inválido** | Job fallido (1er intento) | ⚠️ Reintentar |
| **Inválido** | Job fallido (5 intentos) | ❌ Cancelar + alertar |
| **Inválido** | Job cancelado | ❌ Cancelado |

**Preguntas abiertas:**
- ¿Qué pasa si el job scheduler no está disponible? → Fallback a procesamiento síncrono (limitado)
- ¿Cuánto tiempo tarda un job? → Variable (depende del volumen)

---

### 11.7. Regla: Rollback Transaccional Completo

**Regla:** El rollback debe revertir todos los cambios en caso de error crítico.

| Ejemplo | Rollback | Resultado |
|---------|----------|-----------|
| **Válido** | Rollback de equinos importados | ✅ Revertido |
| **Válido** | Rollback de registros | ✅ Revertido |
| **Válido** | Rollback de lotes | ✅ Revertido |
| **Válido** | Rollback de importación | ✅ Revertido |
| **Inválido** | Rollback parcial | ❌ Rechazado: "Rollback debe ser completo" |
| **Inválido** | Rollback falla | ❌ Alertar a SRE |

**Preguntas abstractas:**
- ¿Qué pasa si el rollback falla? → Alertar a SRE + intervención manual
- ¿Cuánto tiempo tarda el rollback? → < 5000ms

---

### 11.8. Regla: Modo Dry-Run

**Regla:** El modo dry-run debe ejecutar toda la lógica sin persistir cambios.

| Ejemplo | Dry-Run | Resultado |
|---------|---------|-----------|
| **Válido** | Dry-run exitoso | ✅ Reporte de simulación |
| **Válido** | Dry-run con errores | ⚠️ Reporte con errores |
| **Inválido** | Dry-run persiste cambios | ❌ Rechazado: "Dry-run no debe persistir" |

**Preguntas abiertas:**
- ¿Qué pasa si el dry-run detecta errores? → Reporte con errores + sugerencias de corrección
- ¿Cuánto tiempo tarda el dry-run? → Similar al procesamiento real

---

### 11.9. Regla: Transformación Custom con Scripts

**Regla:** La transformación custom debe ejecutarse en sandbox seguro.

| Ejemplo | Script | Resultado |
|---------|--------|-----------|
| **Válido** | Script JavaScript válido | ✅ Aceptado |
| **Válido** | Script Python válido | ✅ Aceptado |
| **Inválido** | Script malicioso | ❌ Rechazado: "Script malicioso detectado" |
| **Inválido** | Script con errores de sintaxis | ❌ Rechazado: "Error de sintaxis" |
| **Inválido** | Script con timeout | ❌ Rechazado: "Timeout excedido" |

**Preguntas abstractas:**
- ¿Qué lenguajes se soportan? → JavaScript, Python
- ¿Cómo se valida la seguridad? → Sandbox isolation + validación de sintaxis

---

### 11.10. Regla: Protección Especial de Datos Legacy (GDPR Art. 25)

**Regla:** Los datos legacy deben protegerse con cifrado AES-256-GCM y audit trail específico.

| Ejemplo | Protección | Resultado |
|---------|-----------|-----------|
| **Válido** | Datos cifrados con AES-256-GCM | ✅ Protegidos |
| **Válido** | Audit trail específico | ✅ Trazabilidad completa |
| **Inválido** | Datos en texto plano | ❌ Violación GDPR Art. 25 |
| **Inválido** | Audit trail incompleto | ❌ Violación GDPR Art. 25 |

**Preguntas abstractas:**
- ¿Quién tiene acceso a las claves de cifrado? → Solo sistemas autorizados
- ¿Cómo se maneja la rotación de claves? → KMS + HSM

---

## 12. Impact Mapping

### 12.1. Impact Map del UC07

```plantuml
@startuml UC07_Impact_Mapping
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Impact Mapping — UC07: Importación Masiva de Equinos Legacy (疾風)

rectangle "🎯 Why: Objetivo de Negocio" as Why {
    rectangle "Migrar datos legacy de equinos\nal sistema HAYATE con integridad,\ntrazabilidad y compliance regulatorio" as Goal
}

rectangle "👥 Who: Actores" as Who {
    rectangle "Data Migration\nSpecialists" as DMS
    rectangle "Administradores" as Admin
    rectangle "Validadores Humanos" as Validador
    rectangle "SENASA\n(regulador)" as SENASA
    rectangle "Stud Books\n(regulador)" as StudBooks
    rectangle "Auditores\n(compliance)" as Auditores
}

rectangle "💡 How: Impactos en Comportamiento" as How {
    rectangle "Subir archivos legacy" as Impact1
    rectangle "Configurar mapeo de campos" as Impact2
    rectangle "Validar datos transformados" as Impact3
    rectangle "Detectar duplicados en bulk" as Impact4
    rectangle "Resolver duplicados manualmente" as Impact5
    rectangle "Asignar IDs en bulk" as Impact6
    rectangle "Procesar asíncronamente" as Impact7
    rectangle "Monitorear progreso en tiempo real" as Impact8
    rectangle "Ejecutar rollback si es necesario" as Impact9
    rectangle "Notificar a organismos regulatorios" as Impact10
    rectangle "Generar reportes estadísticos" as Impact11
    rectangle "Proteger datos legacy (GDPR Art. 25)" as Impact12
}

rectangle "📦 What: Entregables" as What {
    rectangle "UC07: Importación Masiva Legacy" as UC07
    rectangle "ImportacionCoordinator" as Coord
    rectangle "FileValidator" as FileVal
    rectangle "MappingConfigurator" as MapConfig
    rectangle "DataTransformer" as DataTrans
    rectangle "DataValidator" as DataVal
    rectangle "DuplicateDetector" as DupDet
    rectangle "ResolutionAssistant" as ResAssist
    rectangle "IDAssigner" as IDAssign
    rectangle "BatchProcessor" as BatchProc
    rectangle "ProgressTracker" as ProgTrack
    rectangle "RollbackManager" as RollbackMgr
    rectangle "NotificationService" as NotifSvc
    rectangle "ReportGenerator" as RepGen
    rectangle "LegacyDataEncryption" as LegacyEnc
    rectangle "CheckpointManager" as CheckMgr
    rectangle "JobSchedulerService" as JobSvc
    rectangle "FallbackManager" as FallbackMgr
}

Goal --> DMS
Goal --> Admin
Goal --> Validador
Goal --> SENASA
Goal --> StudBooks
Goal --> Auditores

DMS --> Impact1
DMS --> Impact2
DMS --> Impact5
Admin --> Impact7
Admin --> Impact8
Admin --> Impact9
Validador --> Impact5
SENASA --> Impact10
StudBooks --> Impact10
Auditores --> Impact11
Auditores --> Impact12

Impact1 --> UC07
Impact2 --> UC07
Impact3 --> UC07
Impact4 --> UC07
Impact5 --> UC07
Impact6 --> UC07
Impact7 --> UC07
Impact8 --> UC07
Impact9 --> UC07
Impact10 --> UC07
Impact11 --> UC07
Impact12 --> UC07

UC07 --> Coord
UC07 --> FileVal
UC07 --> MapConfig
UC07 --> DataTrans
UC07 --> DataVal
UC07 --> DupDet
UC07 --> ResAssist
UC07 --> IDAssign
UC07 --> BatchProc
UC07 --> ProgTrack
UC07 --> RollbackMgr
UC07 --> NotifSvc
UC07 --> RepGen
UC07 --> LegacyEnc
UC07 --> CheckMgr
UC07 --> JobSvc
UC07 --> FallbackMgr

note right of Goal
  **Métricas:**
  - 50,000 equinos/migración en Fase 1
  - 500,000 equinos/migración en Fase 3
  - 95% validación con stud books
  - 100% notificaciones a SENASA
  - 100% notificaciones a stud books
  - 100% audit trail inmutable
  - 100% protección de datos legacy
end note

@enduml
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Migrar datos legacy** | DMS | Subir archivos legacy | FileValidator, LegacyDataParser | 100% de archivos migrados |
| **Configurar mapeo** | DMS | Configurar mapeo de campos | MappingConfigurator | 100% de mapeos configurados |
| **Validar datos** | DMS | Validar datos transformados | DataValidator | 100% de datos validados |
| **Detectar duplicados** | DMS | Detectar duplicados en bulk | DuplicateDetector | 95% de duplicados detectados |
| **Resolver duplicados** | Validador | Resolver duplicados manualmente | ResolutionAssistant | 100% de duplicados resueltos |
| **Asignar IDs** | DMS | Asignar IDs en bulk | IDAssigner | 100% de IDs asignados |
| **Procesar asíncronamente** | Admin | Procesar asíncronamente | BatchProcessor, JobSchedulerService | 100% de jobs procesados |
| **Monitorear progreso** | Admin | Monitorear progreso en tiempo real | ProgressTracker | 100% de progreso visible |
| **Ejecutar rollback** | Admin | Ejecutar rollback si es necesario | RollbackManager | 100% de rollbacks exitosos |
| **Notificar organismos** | SENASA, Stud Books | Notificar a organismos regulatorios | NotificationService | 100% de notificaciones |
| **Generar reportes** | Auditores | Generar reportes estadísticos | ReportGenerator | 100% de reportes generados |
| **Proteger datos legacy** | Auditores | Proteger datos legacy (GDPR Art. 25) | LegacyDataEncryption | 100% de datos protegidos |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```plantuml
@startuml UC07_DFD_Level0
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Flow Diagram Level 0 — UC07 (疾風)

entity "DMS" as DMS
entity "Admin" as Admin
entity "Validador" as Validador

process "HAYATE\nUMA + Migration Services + Job Services + Checkpoint Services" as HAYATE

entity "SENASA" as SENASA
entity "Stud Book" as StudBook
entity "UMA-03" as UMA03
entity "UMA-04" as UMA04
entity "UMA-05" as UMA05
entity "Sistemas Legacy" as Legacy

DMS --> HAYATE : "Datos de gestión\nSolicitudes de importación\nSolicitudes de rollback"
Admin --> HAYATE : "Solicitudes de supervisión\nAprobaciones de rollback\nConsultas de reportes"
Validador --> HAYATE : "Resoluciones de duplicados\nCorrecciones de inconsistencias"
Legacy --> HAYATE : "Archivos legacy\n(multi-formato)"

HAYATE --> DMS : "Confirmaciones de importación\nReportes\nNotificaciones"
HAYATE --> Admin : "Confirmaciones de rollback\nReportes\nAudit trail"
HAYATE --> Validador : "Confirmaciones de resolución\nSugerencias"

HAYATE --> SENASA : "Notificaciones de importación"
SENASA --> HAYATE : "Confirmaciones de notificación"

HAYATE --> StudBook : "Notificaciones de importación"
StudBook --> HAYATE : "Confirmaciones de notificación"

HAYATE --> UMA03 : "Solicitudes de regularización"
UMA03 --> HAYATE : "Confirmaciones de regularización"

HAYATE --> UMA04 : "Solicitudes de asignación de IDs"
UMA04 --> HAYATE : "IDs asignados"

HAYATE --> UMA05 : "Solicitudes de detección de duplicados"
UMA05 --> HAYATE : "Resultados de detección"

@enduml
```

### 13.2. DFD Level 1 (Detailed)

```plantuml
@startuml UC07_DFD_Level1
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Data Flow Diagram Level 1 — UC07 (疾風)

entity "DMS" as DMS
entity "Admin" as Admin
entity "Validador" as Validador

process "1.0\nValidar Autenticación" as P1
process "2.0\nValidar Permisos" as P2
process "3.0\nValidar Archivo" as P3
process "4.0\nParsear Archivo" as P4
process "5.0\nConfigurar Mapeo" as P5
process "6.0\nTransformar Datos" as P6
process "7.0\nValidar Datos" as P7
process "8.0\nDetectar Duplicados" as P8
process "9.0\nResolver Duplicados" as P9
process "10.0\nAsignar IDs" as P10
process "11.0\nProcesar Lotes" as P11
process "12.0\nPersistir Datos" as P12
process "13.0\nRegistrar Genealogía" as P13
process "14.0\nMarcar Regularización" as P14
process "15.0\nEmitir Eventos" as P15
process "16.0\nSellar Criptográficamente" as P16
process "17.0\nNotificar Stakeholders" as P17
process "18.0\nNotificar SENASA" as P18
process "19.0\nNotificar Stud Books" as P19
process "20.0\nGenerar Reporte" as P20

datastore "D1:\nPostgreSQL" as D1
datastore "D2:\nRedis Cache" as D2
datastore "D3:\nKafka" as D3
datastore "D4:\nS3 WORM" as D4
datastore "D5:\nKIZUSHI" as D5

entity "SENASA" as SENASA
entity "Stud Book" as StudBook
entity "UMA-03" as UMA03
entity "UMA-04" as UMA04
entity "UMA-05" as UMA05
entity "Sistemas Legacy" as Legacy

DMS --> P1 : "Token JWT"
Admin --> P1 : "Token JWT"
Validador --> P1 : "Token JWT"

P1 --> D2 : "Cache lookup"
D2 --> P1 : "Claims (cache hit)"
P1 --> P2 : "Claims válidos"

P2 --> P3 : "Permisos OK"
P3 --> Legacy : "Leer archivo"
Legacy --> P3 : "Archivo legacy"
P3 --> P4 : "Archivo validado"

P4 --> P4 : "Parsear según formato"
P4 --> P5 : "Datos parseados"

P5 --> DMS : "Configurar mapeo"
DMS --> P5 : "Mapeo configurado"
P5 --> P6 : "Mapeo validado"

P6 --> P6 : "Transformar datos legacy"
P6 --> P7 : "Datos transformados"

P7 --> P7 : "Validar datos"
P7 --> P8 : "Datos validados"

P8 --> UMA05 : "Detectar duplicados"
UMA05 --> P8 : "Resultado"

P8 --> P9 : "Duplicados detectados"
P9 --> Validador : "Resolver duplicados"
Validador --> P9 : "Duplicados resueltos"

P9 --> P10 : "Sin duplicados"
P10 --> UMA04 : "Asignar IDs"
UMA04 --> P10 : "IDs asignados"

P10 --> P11 : "IDs asignados"
P11 --> P11 : "Procesar por lotes"
P11 --> P12 : "Lotes procesados"

P12 --> D1 : "INSERT/UPDATE"
D1 --> P12 : "Confirmación"

P12 --> P13 : "Datos persistidos"
P13 --> UMA03 : "Registrar genealogía"
UMA03 --> P13 : "Confirmación"

P13 --> P14 : "Genealogía registrada"
P14 --> UMA03 : "Marcar regularización"
UMA03 --> P14 : "Confirmación"

P14 --> P15 : "Regularización marcada"
P15 --> D3 : "Publish events"
D3 --> P15 : "Ack"

P15 --> P16 : "Eventos"
P16 --> D5 : "Sellar con PQC + LTV"
D5 --> P16 : "ltv_archive_ref"
P16 --> D4 : "Store in WORM"
D4 --> P16 : "Confirmación"

P16 --> P17 : "Eventos sellados"
P17 --> DMS : "Notificación"
P17 --> Admin : "Notificación"
P17 --> Validador : "Notificación"

P17 --> P18 : "Notificar SENASA"
P18 --> SENASA : "Notificación importación"
SENASA --> P18 : "Confirmación"

P18 --> P19 : "SENASA notificado"
P19 --> StudBook : "Notificación importación"
StudBook --> P19 : "Confirmación"

P19 --> P20 : "Stud Books notificados"
P20 --> DMS : "Reporte"
P20 --> Admin : "Reporte"

@enduml
```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen | Sensibilidad |
|-------|--------|---------|-------|------------|---------|--------------|
| **F01** | DMS/Admin/Validador | HAYATE | Datos de gestión, solicitudes | Por gestión | ~1KB | 🟠 Restringido |
| **F02** | HAYATE | SENASA | Notificaciones de importación | Por importación | ~1KB | 🟠 Restringido |
| **F03** | HAYATE | Stud Book | Notificaciones de importación | Por importación | ~1KB | 🟢 Público |
| **F04** | HAYATE | UMA-03 | Solicitudes de regularización | Por importación | ~500B | 🟠 Restringido |
| **F05** | HAYATE | UMA-04 | Solicitudes de asignación de IDs | Por importación | ~1KB | 🟠 Restringido |
| **F06** | HAYATE | UMA-05 | Solicitudes de detección de duplicados | Por importación | ~500B | 🟠 Restringido |
| **F07** | HAYATE | PostgreSQL | Importaciones, lotes, registros, errores, logs, reportes, mapeos, transformaciones, equinos importados | Por gestión | ~10KB | 🟠 Restringido |
| **F08** | HAYATE | Kafka | Eventos de dominio | Por gestión | ~3KB | 🟠 Restringido |
| **F09** | HAYATE | KIZUSHI | Sellado de eventos | Por gestión | ~10KB | 🔴 Crítico |
| **F10** | KIZUSHI | S3 WORM | LTV Archive + documentos | Por gestión | ~50KB | 🔴 Crítico |
| **F11** | Sistemas Legacy | HAYATE | Archivos legacy (multi-formato) | Por migración | ~100MB-10GB | 🔴 Crítico |
| **F12** | HAYATE | Redis | Cache, circuit breakers, locks, checkpoints, secuencias | Por gestión | ~1KB | 🟡 Confidencial |

### 13.4. Consideraciones de Privacidad en Flujos de Datos

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **F01** | Datos del DMS/Admin/Validador | 🟠 Restringido | Encryption in transit, access control |
| **F02** | Datos de importación | 🟠 Restringido | Hash in logs, minimal disclosure |
| **F03** | Datos de importación | 🟢 Público | Public data, no special controls |
| **F04** | Datos de regularización | 🟠 Restringido | Encryption, minimal disclosure |
| **F05** | Datos de IDs | 🟠 Restringido | Encryption, minimal disclosure |
| **F06** | Datos de detección | 🟠 Restringido | Encryption, minimal disclosure |
| **F07** | Todos los datos de gestión | 🟠 Restringido | Encryption at rest, RLS, access control |
| **F08** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **F09** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **F10** | LTV Archive | 🔴 Crítico | PQC signatures, WORM storage |
| **F11** | Archivos legacy | 🔴 Crítico | Cifrado AES-256-GCM, access control |
| **F12** | Cache data | 🟡 Confidencial | Encryption, access control |

---

## 14. Matriz de Artefactos vs. Requisitos

### 14.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura Total |
|-----------|---------------|----------------|-------------------|
| **C4 Context** | RF-001 a RF-091 | RNF-013 a RNF-034 | 100% |
| **C4 Containers** | RF-001 a RF-091 | RNF-001 a RNF-034 | 100% |
| **C4 Components** | RF-001 a RF-091 | RNF-001 a RNF-065 | 100% |
| **C4 Code** | RF-001 a RF-091 | RNF-047 a RNF-054 | 100% |
| **Event Storming** | RF-001 a RF-091 | RNF-017 a RNF-019, RNF-051 | 100% |
| **User Journey (DMS)** | RF-001 a RF-008, RF-018, RF-019, RF-041 a RF-046 | RNF-037 a RNF-046 | 30% |
| **User Journey (Admin)** | RF-044 a RF-046, RF-047 a RF-051 | RNF-037 a RNF-046 | 15% |
| **User Journey (Validador)** | RF-029, RF-030 | RNF-036 | 5% |
| **Domain Storytelling** | RF-001 a RF-091 | RNF-001 a RNF-065 | 100% |
| **Example Mapping** | RF-001 a RF-008, RF-017 a RF-020, RF-025 a RF-031, RF-032 a RF-038, RF-039 a RF-046, RF-047 a RF-051, RF-056 a RF-060 | RNF-004, RNF-017 a RNF-019, RNF-036 | 80% |
| **Impact Mapping** | RF-001 a RF-091 | RNF-001 a RNF-065 | 100% |
| **Data Flow** | RF-001 a RF-091 | RNF-030 a RNF-046 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Data Architect | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:--------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ | ⚠️ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ❌ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey (DMS)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **User Journey (Admin)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **User Journey (Validador)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ |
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
| **C4 Context** | RF-001 a RF-091 | RNF-013 a RNF-034 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-091 | RNF-001 a RNF-034 | — | — | — | — |
| **C4 Components** | RF-001 a RF-091 | RNF-001 a RNF-065 | — | — | — | — |
| **C4 Code** | RF-001 a RF-091 | RNF-047 a RNF-054 | — | — | — | — |
| **Event Storming** | RF-001 a RF-091 | RNF-017 a RNF-019, RNF-051 | BR-UMA-154 a BR-UMA-225 | — | 26 eventos | UMA-07-T-I-* |
| **User Journey (DMS)** | RF-001 a RF-008, RF-018, RF-019, RF-041 a RF-046 | RNF-037 a RNF-046 | BR-UMA-154 a BR-UMA-173, BR-UMA-195 a BR-UMA-199 | POST /v1/importaciones/* | — | UMA-07-T-E-02 |
| **User Journey (Admin)** | RF-044 a RF-046, RF-047 a RF-051 | RNF-037 a RNF-046 | BR-UMA-197 a BR-UMA-204 | POST /v1/importaciones/{id}/rollback | — | UMA-07-T-E-03 |
| **User Journey (Validador)** | RF-029, RF-030 | RNF-036 | BR-UMA-182, BR-UMA-183 | POST /v1/importaciones/{id}/duplicados/resolver | — | UMA-07-T-E-04 |
| **Domain Storytelling** | RF-001 a RF-091 | RNF-001 a RNF-065 | BR-UMA-154 a BR-UMA-225 | POST/GET/PATCH/DELETE /v1/importaciones/* | Todos | UMA-07-T-* |
| **Example Mapping** | RF-001 a RF-008, RF-017 a RF-020, RF-025 a RF-031, RF-032 a RF-038, RF-039 a RF-046, RF-047 a RF-051, RF-056 a RF-060 | RNF-004, RNF-017 a RNF-019, RNF-036 | BR-UMA-154 a BR-UMA-161, BR-UMA-170 a BR-UMA-173, BR-UMA-178 a BR-UMA-184, BR-UMA-185 a BR-UMA-191, BR-UMA-192 a BR-UMA-199, BR-UMA-200 a BR-UMA-204, BR-UMA-209 a BR-UMA-213 | POST/GET/PATCH/DELETE /v1/importaciones/* | — | UMA-07-T-U-* |
| **Impact Mapping** | RF-001 a RF-091 | RNF-001 a RNF-065 | — | POST/GET/PATCH/DELETE /v1/importaciones/* | Todos | — |
| **Data Flow** | RF-001 a RF-091 | RNF-030 a RNF-046 | — | POST/GET/PATCH/DELETE /v1/importaciones/* | Todos | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-UC07-001: C4 Model con Migration Services y Job Services como Contenedores Separados

- **Estado**: ✅ Accepted
- **Contexto:** Los Migration Services y Job Services son componentes críticos que merecen visibilidad propia en la arquitectura.
- **Decisión**: Modelar Migration Services y Job Services como contenedores separados en C4 Level 2, con sus propios componentes específicos.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de migración y procesamiento asíncrono
  - ✅ Fácil evolución independiente de cada servicio
  - ✅ Mejor comunicación con stakeholders
  - ⚠️ Requiere mantener sincronización entre contenedores
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Necesita documentación de interfaces de migración y jobs

### 16.2. ADR-MA-UC07-002: Event Storming con Focus en Migración y Procesamiento Asíncrono

- **Estado**: ✅ Accepted
- **Contexto:** UC07 implica un proceso completo de migración masiva con validación, transformación, detección de duplicados, asignación de IDs, procesamiento asíncrono y notificaciones regulatorias.
- **Decisión**: Incluir eventos de migración y procesamiento asíncrono (ImportacionIniciada, ImportacionCompletada, ArchivoValidado, MapeoConfigurado, DatosParseados, DatosTransformados, DatosValidados, DuplicadoDetectado, DuplicadoResuelto, IdentificadorAsignado, LoteProcesado, CheckpointGuardado, ProgresoActualizado, ReporteGenerado, NotificacionSENASAEnviada, NotificacionStudBookEnviada, FallbackActivado, ErrorDetectado, RollbackEjecutado, DryRunCompletado, ScriptValidado) como parte central del Event Storming.
- **Consecuencias**:
  - ✅ Visibilidad completa del proceso de migración
  - ✅ Identificación temprana de puntos de fallo regulatorio
  - ✅ Mejor diseño de fallbacks
  - ⚠️ Event Storming más complejo
  - ⚠️ Requiere expertise en migración y procesamiento asíncrono
  - ⚠️ Necesita validación con Legal y Compliance

### 16.3. ADR-MA-UC07-003: User Journey Maps con 3 Personas Distintas

- **Estado**: ✅ Accepted
- **Contexto:** DMS, Admin y Validador tienen necesidades y contextos muy diferentes para migrar datos legacy.
- **Decisión**: Crear 3 User Journey Maps separados, uno por cada persona, con énfasis en sus pain points específicos.
- **Consecuencias**:
  - ✅ UX optimizada para cada persona
  - ✅ Identificación de pain points específicos
  - ✅ Mejor empatía con usuarios
  - ⚠️ Requiere 3x effort de research
  - ⚠️ Posible inconsistencia entre journeys
  - ⚠️ Necesita validación con usuarios reales de cada tipo

### 16.4. ADR-MA-UC07-004: Domain Storytelling con Focus en Migración y Procesamiento Asíncrono

- **Estado**: ✅ Accepted
- **Contexto:** UC07 maneja procesos complejos de migración masiva con validación, transformación, detección de duplicados, asignación de IDs, procesamiento asíncrono y notificaciones regulatorias.
- **Decisión**: Incluir consideraciones de migración y procesamiento asíncrono explícitas en cada historia de dominio, con énfasis en validación con stud books, verificación DNA opcional y emisión de certificados.
- **Consecuencias**:
  - ✅ Migración y procesamiento asíncrono integrados desde el diseño
  - ✅ Cumplimiento de ISO 11784/11785, UELN, SENASA, Ley 14.346
  - ✅ Mejor comunicación con Legal y Compliance
  - ⚠️ Historias más largas y complejas
  - ⚠️ Requiere expertise en migración y procesamiento asíncrono
  - ⚠️ Necesita validación con Legal y Compliance

### 16.5. ADR-MA-UC07-005: Example Mapping con Reglas de Migración y Procesamiento Asíncrono Específicas

- **Estado**: ✅ Accepted
- **Contexto:** UC07 tiene reglas de negocio únicas (formato de archivo, tamaño máximo, mapeo configurable, detección de duplicados en bulk, asignación de IDs en bulk, procesamiento asíncrono, rollback transaccional, modo dry-run, transformación custom, resolución asistida, protección de datos legacy) que no existen en otros UCs.
- **Decisión**: Crear examples específicos para cada regla de migración y procesamiento asíncrono única de UC07, con énfasis en edge cases de compliance.
- **Consecuencias**:
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD específicos de UC07
  - ✅ Detección temprana de ambigüedades regulatorias
  - ⚠️ Requiere tiempo de workshop con Legal y Compliance
  - ⚠️ Puede generar muchos examples
  - ⚠️ Necesita mantenimiento con cambios regulatorios

### 16.6. ADR-MA-UC07-006: Impact Mapping con Métricas de Migración y Procesamiento Asíncrono

- **Estado**: ✅ Accepted
- **Contexto:** UC07 tiene objetivos de migración y procesamiento asíncrono explícitos (100% archivos migrados, 95% validación con stud books, 100% notificaciones a SENASA y stud books, 100% audit trail inmutable, 100% protección de datos legacy) que deben medirse.
- **Decisión**: Incluir métricas de migración y procesamiento asíncrono en el Impact Mapping, junto con métricas de negocio tradicionales.
- **Consecuencias**:
  - ✅ Alineación clara con objetivos de migración y procesamiento asíncrono
  - ✅ Métricas de éxito de migración y procesamiento asíncrono definidas
  - ✅ Priorización basada en impacto regulatorio
  - ⚠️ Requiere participación de Legal y Compliance
  - ⚠️ Puede cambiar con cambios regulatorios
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-UC07-007: Data Flow Diagram con Clasificación de Sensibilidad Legacy

- **Estado**: ✅ Accepted
- **Contexto:** UC07 maneja datos con diferentes niveles de sensibilidad legacy (archivos legacy = 🔴 Crítico, datos transformados = 🟠 Restringido, eventos sellados = 🔴 Crítico, LTV Archives = 🔴 Crítico).
- **Decisión**: Incluir clasificación de sensibilidad legacy en cada flujo de datos del DFD, con controles específicos por nivel.
- **Consecuencias**:
  - ✅ Visibilidad de flujos de datos legacy
  - ✅ Identificación de puntos de control de compliance legacy
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios regulatorios
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con Legal y DPO

### 16.8. ADR-MA-UC07-008: Circuit Breakers Explícitos en C4 Components

- **Estado**: ✅ Accepted
- **Contexto:** Los Stud Book APIs, SENASA API, DNA Lab API, UMA-04 y UMA-05 pueden fallar o tener latencia alta, requiriendo circuit breakers.
- **Decisión**: Modelar circuit breakers explícitos en UMA05Integration, UMA04Integration, SENASANotifier y StudBooksNotifier en C4 Level 3, con fallback a detección local, asignación local, notificación diferida y validación manual respectivamente.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Gestión no bloqueada
  - ✅ Mejor experiencia de usuario
  - ⚠️ Complejidad adicional de implementación
  - ⚠️ Requiere monitoring de circuit breakers
  - ⚠️ Necesita job de reconciliación

### 16.9. ADR-MA-UC07-009: Fallback Manager como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** UC07 tiene 3 fallbacks específicos: asignación local (UMA-04), detección local (UMA-05), notificación diferida (SENASA).
- **Decisión**: Modelar FallbackManager como componente dedicado con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de fallback
  - ✅ Fácil evolución independiente de los fallbacks
  - ✅ Mejor monitoring de uso de fallbacks
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con otros componentes
  - ⚠️ Necesita alertas para fallos de fallbacks

### 16.10. ADR-MA-UC07-010: Bidirectional Integration como Componentes Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** UC07 debe integrarse bidireccionalmente con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados).
- **Decisión**: Modelar UMA03Integration, UMA04Integration y UMA05Integration como componentes dedicados con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de integración
  - ✅ Fácil evolución independiente de las integraciones
  - ✅ Mejor monitoring de integraciones
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con otros UCs
  - ⚠️ Necesita alertas para fallos de integraciones

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-MA-UC07-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Living documentation + CI/CD validation | Tech Lead |
| **RISK-MA-UC07-002** | Event Storming sin participación de Legal y Compliance | 3 | 4 | 12 | Workshop obligatorio con Legal + Compliance + domain experts | Product Owner |
| **RISK-MA-UC07-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research con DMS/Admin/Validador + usability testing | UX Designer |
| **RISK-MA-UC07-004** | Example Mapping genera demasiados examples para reglas de migración y procesamiento asíncrono | 3 | 2 | 6 | Priorización de examples críticos + review con Legal y Compliance | QA Lead |
| **RISK-MA-UC07-005** | Impact Mapping no incluye métricas de migración y procesamiento asíncrono | 2 | 4 | 8 | Incluir Legal y Compliance en workshop de Impact Mapping | Product Owner |
| **RISK-MA-UC07-006** | Data Flow no considera flujos legacy | 3 | 4 | 12 | Incluir Migration Services en DFD + validación con Legal y DPO | Security Engineer |
| **RISK-MA-UC07-007** | C4 Model no refleja complejidad de Migration Services y Job Services | 2 | 3 | 6 | Documentar Migration Services y Job Services en C4 Components + validation con architects | Architect |
| **RISK-MA-UC07-008** | Domain Storytelling no cubre casos de fallback y procesamiento asíncrono | 2 | 4 | 8 | Incluir historias específicas de fallback y procesamiento asíncrono + validation con Legal y Compliance | Business Analyst |
| **RISK-MA-UC07-009** | Stud Book APIs cambian sin aviso | 3 | 4 | 12 | Versioned integration + monitoring + fallback graceful | Integration Lead |
| **RISK-MA-UC07-010** | SENASA requirements cambian frecuentemente | 3 | 3 | 9 | Regulatory monitoring + flexible architecture | Legal Counsel |
| **RISK-MA-UC07-011** | Volumen de datos legacy mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + batch processing | SRE Lead |
| **RISK-MA-UC07-012** | Datos legacy inconsistentes | 4 | 3 | 12 | Validación exhaustiva + resolución asistida | QA Lead |
| **RISK-MA-UC07-013** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-MA-UC07-014** | Pérdida de progreso en importación | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-MA-UC07-015** | Scripts custom maliciosos | 2 | 4 | 8 | Sandbox seguro + validación de scripts | Security Lead |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | Requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-07) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | Flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-07) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-07) | Máquina de estados |
| `06_Robustness_Diagram.md` (UMA-07) | Componentes BCE |
| `07_Sequence_Diagram.md` (UMA-07) | Interacciones |
| `08_Final_Class_Design.md` (UMA-07) | Diseño de clases |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Tests basados en ejemplos |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Product_Vision.md` | Objetivos de negocio para Impact Mapping |
| `Stakeholder_Map.md` | Actores para User Journey |
| `09_Cryptographic_Standards.md` | PQC + LTV en Event Storming |
| `10_Privacy_Framework.md` | Privacidad en Data Flow (GDPR Art. 25) |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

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
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25-data-protection-by-design-and-by-default/ | Privacy by Design |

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
| **Legal Review** | Custom tools, Legal counsel | Validación regulatoria |
| **Compliance Auditing** | Custom tools, Compliance officers | Validación de compliance |

---

## 19. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, 3 User Journey Maps (DMS, Admin, Validador), 6 Domain Stories, 10 Example Mappings, Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 10 ADRs y 15 riesgos |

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
- **Anexo R:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo S:** GDPR Art. 25 - Privacy by Design Guidelines
- **Anexo T:** Lista de Formatos Legacy Soportados
- **Anexo U:** Templates de Mapeo de Campos Predefinidos
- **Anexo V:** Ejemplos de Transformación Custom
- **Anexo W:** Procedimiento de Resolución Asistida de Duplicados
- **Anexo X:** Procedimiento de Rollback Transaccional
- **Anexo Y:** Procedimiento de Recuperación ante Fallos
- **Anexo Z:** Procedimiento de Notificación Diferida
- **Anexo AA:** Procedimiento de Dry-Run
- **Anexo AB:** Procedimiento de Importación Incremental
- **Anexo AC:** Procedimiento de Validación de Datos Legacy
- **Anexo AD:** Procedimiento de Auditoría de Importación

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio, legal, compliance y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-07. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Domain Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>