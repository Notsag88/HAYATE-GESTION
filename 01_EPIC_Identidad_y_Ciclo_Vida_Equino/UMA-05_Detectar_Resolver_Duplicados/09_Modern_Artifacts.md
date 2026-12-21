# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Product Owners, Business Analysts, UX Designers, ML Engineers, Ethics Board, Legal Counsel, Compliance Officers y auditores de arquitectura  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC05](#8-event-storming-del-uc05)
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

Este **Modern Artifacts** documento complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-05: Detectar y Resolver Duplicados**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema, con énfasis en las particularidades únicas de este UC:

- **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
- **ML Model** con inference, feedback loop, versionado, circuit breakers
- **Revisión humana obligatoria** (GDPR Art. 22 compliance) con KYC validado
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Thresholds configurables** por tipo de identificador con ajuste automático
- **Circuit breakers** para ML Model y GPU Cluster
- **Fallback graceful** a reglas heurísticas cuando ML falla
- **Supervisión ética** por Ethics Board con auditoría periódica
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Audit trail inmutable** con firmas PQC + LTV
- **ML lifecycle** completo (training → validation → deployment → monitoring → feedback → retraining)

### 1.2. Propósito

1. **Visualizar arquitectura** a múltiples niveles de abstracción (C4 Model)
2. **Descubrir eventos de dominio** y flujos de negocio (Event Storming)
3. **Mapear experiencia de usuario** para 3 personas (User Journey)
4. **Contar historias de dominio** con lenguaje ubicuo (Domain Storytelling)
5. **Ejemplificar reglas de negocio** con casos concretos (Example Mapping)
6. **Alinear objetivos de negocio** con entregables (Impact Mapping)
7. **Documentar flujo de datos** con clasificación de sensibilidad (Data Flow)
8. **Facilitar comunicación** entre negocio, desarrollo, ML engineering, legal, compliance y ética
9. **Servir como herramienta** de descubrimiento y validación
10. **Complementar diagramas UML** tradicionales con perspectivas modernas
11. **Garantizar compliance ético** (IEEE 7010, NIST AI RMF, GDPR Art. 22)
12. **Modelar ML lifecycle** completo con feedback loop

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code)
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots regulatorios/éticos
- ✅ **User Journey Map** con 3 personas (Revisor, Coordinador, ML Engineer)
- ✅ **Domain Storytelling** con 6 historias de dominio específicas de UC05
- ✅ **Example Mapping** con 10 reglas de negocio regulatorias, éticas y CRUD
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
| `01_Requirements_Specification.md` (UMA-05) | **Fuente**: 77 RFs + 87 RNFs + 20 REs |
| `02_Use_Case_Diagram.md` (UMA-05) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-05) | **Complementa**: modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-05) | **Complementa**: máquina de estados |
| `06_Robustness_Diagram.md` (UMA-05) | **Complementa**: componentes BCE |
| `07_Sequence_Diagram.md` (UMA-05) | **Complementa**: interacciones |
| `08_Final_Class_Design.md` (UMA-05) | **Complementa**: diseño de clases |
| `10_UC_Specific_Data_Model.md` | **Evoluciona**: modelo de datos específico |
| `10_AI_Ethics_Standards.md` | **Rige**: ética en IA |

---

## 2. Metodologías y Estándares Aplicados

### 2.1. C4 Model (Simon Brown)

**Niveles de abstracción:**

| Nivel | Nombre | Audiencia | Propósito |
|-------|--------|-----------|-----------|
| **Level 1** | System Context | Todos los stakeholders | Visión general del sistema y actores externos regulatorios |
| **Level 2** | Container | Arquitectos, DevOps | Tecnologías y contenedores (incluyendo servicios ML y de gobernanza) |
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
| **External System** | Rosa | Sistema externo (SENASA, Stud Book, FEI, ML Model) |
| **Hotspot** | Rojo | Problema o pregunta abierta |
| **Actor** | Stick figure | Quien ejecuta el command |

### 2.3. User Journey Mapping

**Fases:**

1. **Awareness**: Usuario toma conciencia de la necesidad de detectar duplicados
2. **Consideration**: Usuario evalúa opciones y reúne documentación
3. **Decision**: Usuario decide usar HAYATE para detección/resolución
4. **Action**: Usuario ejecuta la acción (detectar, revisar, resolver)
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

### 3.1. Los 14 Principios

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
| **MA12** | **Ethics by Design** | Ética en IA integrada desde el diseño | IEEE 7010, NIST AI RMF, GDPR Art. 22 |
| **MA13** | **ML Lifecycle** | Ciclo de vida completo de ML modelado | Event Storming, Domain Storytelling |
| **MA14** | **Human-in-the-Loop** | Revisión humana obligatoria modelada | User Journey, Example Mapping |

### 3.2. Comparación: UML Tradicional vs. Artefactos Modernos

| Aspecto | UML Tradicional | Artefactos Modernos |
|---------|----------------|---------------------|
| **Audiencia** | Desarrolladores | Todos los stakeholders (incluyendo Legal, Compliance, Ethics Board) |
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
| **Ethics** | No considerado | Ethics by Design explícito |
| **ML Lifecycle** | No modelado | ML lifecycle completo modelado |
| **Human Review** | No modelado | Revisión humana obligatoria modelada |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```plantuml
@startuml UC05_C4_Context
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title C4 Level 1 - System Context - UC05 (HAYATE)

Person(revisor, "Revisor de Duplicados", "Revisa duplicados probables y decide merge o desambiguación")
Person(coordinador, "Coordinador de Santuario", "Dispara detección y recibe notificaciones")
Person(mlEngineer, "ML Engineer", "Ajusta thresholds y entrena ML Model")
Person(ethicsBoard, "Ethics Board", "Audita decisiones ML y aprueba cambios")

System_Ext(senasa, "SENASA", "Validación oficial de microchips")
System_Ext(studbook, "Stud Books", "Validación oficial de UELN")
System_Ext(fei, "FEI", "Validación oficial de registros FEI")
System_Ext(uma01_04, "UMA-01/02/03/04", "UCs que disparan detección")

System(hayate, "HAYATE\n(Incluye motor UMA + ML Services + Ethics Oversight)", "Sistema de Gestión Equina Premium con detección y resolución de duplicados")

Rel(revisor, hayate, "Revisa duplicados probables / Resuelve duplicados")
Rel(coordinador, hayate, "Dispara detección / Recibe notificaciones")
Rel(mlEngineer, hayate, "Ajusta thresholds / Entrena ML Model")
Rel(ethicsBoard, hayate, "Audita decisiones ML / Aprueba cambios")

Rel(hayate, senasa, "Valida microchip")
Rel(hayate, studbook, "Valida UELN")
Rel(hayate, fei, "Valida registro FEI")
Rel(hayate, uma01_04, "Bloquea/Permite vinculación")

SHOW_LEGEND()
@enduml

```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Revisor de Duplicados** | Person | Usuario primario que revisa duplicados probables | Decidir merge o desambiguación con justificación |
| **Coordinador de Santuario** | Person | Usuario primario que dispara detección | Recibir notificaciones de duplicados detectados |
| **ML Engineer** | Person | Usuario primario que gestiona ML Model | Ajustar thresholds, entrenar modelo, monitorear métricas |
| **Ethics Board** | Person | Comité de ética que audita decisiones ML | Aprobar/rechazar modelos, auditar fairness |
| **SENASA** | External System | Servicio Nacional de Sanidad y Calidad Agroalimentaria | Validar microchips |
| **Stud Books** | External System | Registros genealógicos oficiales | Validar UELN |
| **FEI** | External System | Fédération Équestre Internationale | Validar registros FEI |
| **UMA-01/02/03/04** | External System | UCs que integran con UMA-05 | Disparar detección, recibir bloqueos |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium con motor UMA + ML Services + Ethics Oversight | Detectar y resolver duplicados |

### 4.3. Relaciones y Flujos

| Origen | Destino | Relación | Frecuencia | Protocolo |
|--------|---------|----------|------------|-----------|
| **Revisor** | HAYATE | Revisa duplicados probables | Alta (diaria) | HTTPS + Web |
| **Coordinador** | HAYATE | Dispara detección | Alta (por operación) | HTTPS + Web |
| **ML Engineer** | HAYATE | Ajusta thresholds | Media (mensual) | HTTPS + Web |
| **Ethics Board** | HAYATE | Audita decisiones ML | Baja (semestral) | HTTPS + Web |
| **HAYATE** | SENASA | Valida microchip | Por detección | REST API |
| **HAYATE** | Stud Books | Valida UELN | Por detección | REST API |
| **HAYATE** | FEI | Valida registro FEI | Por detección | REST API |
| **HAYATE** | UMA-01/02/03/04 | Bloquea/Permite vinculación | Por detección | Event-driven + REST |

### 4.4. Límites del Sistema

**Incluido en HAYATE (Motor UMA + ML Services + Ethics Oversight):**
- Detección en dos niveles (exacto/probable)
- ML Model con inference, feedback loop, versionado
- Revisión humana obligatoria con KYC validado
- Merge atómico con preservación de historial
- Desambiguación con feedback al ML
- Thresholds configurables con ajuste automático
- Circuit breakers para ML y GPU
- Fallback graceful a reglas heurísticas
- Supervisión ética por Ethics Board
- Audit trail inmutable con PQC + LTV
- Integración bidireccional con UMA-01/02/03/04

**Excluido de HAYATE (otros motores/sistemas):**
- Creación de equino identificado (→ **UMA-01**)
- Creación de equino NN (→ **UMA-02**)
- Regularización de identidad (→ **UMA-03**)
- Gestión de identificadores (→ **UMA-04**)
- Gestión de genealogía (→ **UMA-11**)
- Pasaporte de Vida (→ **UMA-17**)
- Transiciones de estado vital (→ **UMA-18**)
- Legal Hold management (→ **UMA-20**)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```plantuml
@startuml UC05_C4_Containers
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title C4 Level 2 - Containers - UC05 (HAYATE)

Person(revisor, "Revisor")
Person(coordinador, "Coordinador")
Person(mlEngineer, "ML Engineer")
Person(ethicsBoard, "Ethics Board")

System_Boundary(hayate, "HAYATE System") {
    Container(webapp, "Web Application", "React, TypeScript", "Interfaz web para revisión de duplicados")
    Container(api, "API Gateway", "NestJS, TypeScript", "REST API para detección/resolución")
    Container(uma, "UMA Engine", "Node.js, TypeScript", "Motor de identidad equina con foco en detección/resolución")
    Container(ml, "ML Services", "Python, TensorFlow", "Inference, training, metrics monitoring")
    Container(ethics, "Ethics Oversight", "Node.js, TypeScript", "Auditoría ética y supervisión de ML")
    Container(shugo, "SHUGO IAM", "Go, OAuth 2.0", "Autenticación y autorización")
    Container(kizushi, "KIZUSHI", "Rust, gRPC", "Audit trail con PQC + LTV")
    Container(hito, "HITO", "Node.js, TypeScript", "Gestión de actores humanos y KYC")
    Container(notify, "NOTIFY", "Node.js, TypeScript", "Notificaciones y alertas")
    Container(scheduler, "Job Scheduler", "Node.js, Bull", "Reasignación automática y ajuste de thresholds")
    ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+", "Base de datos principal con RLS + append-only")
    ContainerDb(redis, "Redis", "Redis 7+", "Cache, circuit breakers, distributed locks")
    ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+", "Event streaming")
    ContainerDb(s3, "S3 WORM", "AWS S3", "Almacenamiento inmutable de LTV Archives")
    Container(gpu, "GPU Cluster", "NVIDIA GPUs", "Inference de ML Model")
}

System_Ext(senasa, "SENASA API")
System_Ext(studbook, "Stud Book API")
System_Ext(fei, "FEI API")
System_Ext(uma01_04, "UMA-01/02/03/04")

Rel(revisor, webapp, "HTTPS")
Rel(coordinador, webapp, "HTTPS")
Rel(mlEngineer, webapp, "HTTPS")
Rel(ethicsBoard, webapp, "HTTPS")
Rel(webapp, api, "HTTPS")
Rel(api, uma, "gRPC")
Rel(uma, ml, "gRPC")
Rel(uma, ethics, "gRPC")
Rel(uma, shugo, "HTTPS")
Rel(uma, kizushi, "gRPC")
Rel(uma, hito, "HTTPS")
Rel(uma, notify, "Kafka")
Rel(uma, scheduler, "REST")
Rel(ml, gpu, "CUDA")
Rel(ml, senasa, "HTTPS")
Rel(ml, studbook, "HTTPS")
Rel(ml, fei, "HTTPS")
Rel(uma, uma01_04, "Event-driven")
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
| **Web Application** | React, TypeScript, Next.js | Interfaz web para revisión de duplicados | 99.9% uptime |
| **API Gateway** | NestJS, TypeScript, Kong | REST API para detección/resolución | 99.99% uptime |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de detección/resolución | 99.99% uptime |
| **ML Services** | Python, TensorFlow, PyTorch | Inference, training, metrics monitoring | 99.9% uptime |
| **Ethics Oversight** | Node.js, TypeScript | Auditoría ética y supervisión de ML | 99.5% uptime |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable, sellado criptográfico | 99.99% uptime |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos y KYC | 99.9% uptime |
| **NOTIFY** | Node.js, TypeScript | Notificaciones y alertas | 99.5% uptime |
| **Job Scheduler** | Node.js, Bull | Reasignación automática y ajuste de thresholds | 99.9% uptime |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID con RLS + append-only | 99.99% uptime |
| **Redis** | Redis 7+ | Cache, circuit breakers, distributed locks | 99.9% uptime |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de LTV Archives | 99.999999999% durability |
| **GPU Cluster** | NVIDIA GPUs | Inference de ML Model | 99.5% uptime |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos |
|--------|---------|-----------|------------|-------|
| **Web App** | API Gateway | HTTPS | Por request | JSON |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf |
| **UMA Engine** | ML Services | gRPC | Por detección | Protobuf |
| **UMA Engine** | Ethics Oversight | gRPC | Por auditoría | Protobuf |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf |
| **UMA Engine** | HITO | HTTPS | Por request | JSON |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents |
| **UMA Engine** | Job Scheduler | REST | Por programación | JSON |
| **ML Services** | GPU Cluster | CUDA | Por inference | Tensors |
| **ML Services** | SENASA API | HTTPS | Por validación | JSON |
| **ML Services** | Stud Book API | HTTPS | Por validación | JSON |
| **ML Services** | FEI API | HTTPS | Por validación | JSON |
| **UMA Engine** | UMA-01/02/03/04 | Event-driven | Por detección | CloudEvents |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON |
| **UMA Engine** | S3 WORM | HTTPS | Por documento | Binary |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine

```plantuml
@startuml UC05_C4_Components
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 3 - Components - UMA Engine + ML Services + Ethics Oversight

Container_Boundary(uma, "UMA Engine") {
    Component(dupdetcoord, "Duplicate\nDetection\nCoordinator", "TypeScript", "Orquesta todas las operaciones de detección/resolución")
    Component(authval, "Authentication\nValidator", "TypeScript", "Valida tokens JWT con SHUGO")
    Component(authzval, "Authorization\nValidator", "TypeScript", "Valida permisos RBAC/ABAC/ReBAC")
    Component(ownerval, "Owner\nValidator", "TypeScript", "Valida propiedad del equino con HITO")
    Component(equinoval, "Equino\nValidator", "TypeScript", "Valida existencia y estado")
    Component(featureext, "Feature\nExtractor", "TypeScript", "Extrae features de identificadores")
    Component(mlinference, "ML Inference\nService", "TypeScript", "Ejecuta inference de ML Model")
    Component(simcalc, "Similarity\nCalculator", "TypeScript", "Calcula score de similitud")
    Component(mldecision, "ML Decision\nMaker", "TypeScript", "Toma decisiones basadas en ML")
    Component(threshmgr, "Threshold\nManager", "TypeScript", "Gestiona thresholds configurables")
    Component(cbml, "Circuit\nBreaker ML", "TypeScript", "Circuit breaker para ML Model")
    Component(heuristicsvc, "Heuristic\nRules Service", "TypeScript", "Fallback a reglas heurísticas")
    Component(revqueuemgr, "Revision Queue\nManager", "TypeScript", "Gestiona cola de revisión")
    Component(revcoord, "Revision\nCoordinator", "TypeScript", "Coordina revisión manual")
    Component(kycval, "KYC\nValidator", "TypeScript", "Valida KYC de revisores")
    Component(mergecoord, "Merge\nCoordinator", "TypeScript", "Coordina merge atómico")
    Component(desambcoord, "Desambiguacion\nCoordinator", "TypeScript", "Coordina desambiguación")
    Component(feedproc, "Feedback\nProcessor", "TypeScript", "Procesa feedback de revisores")
    Component(auditmgr, "Audit Trail\nManager", "TypeScript", "Gestiona audit trail inmutable")
    Component(persistmgr, "Persistence\nManager", "TypeScript", "Persiste datos en PostgreSQL")
    Component(eventpub, "Event\nPublisher", "TypeScript", "Publica eventos en Kafka")
    Component(sealmgr, "Sealing\nManager", "TypeScript", "Sella eventos con PQC + LTV")
    Component(stakeholdernotif, "Stakeholder\nNotifier", "TypeScript", "Notifica a stakeholders")
    Component(resolsvc, "Resolution\nService", "TypeScript", "Servicio de resolución de duplicados")

    Component(equino, "Equino\nAggregate", "TypeScript", "Aggregate Root del dominio")
    Component(deteccion, "Deteccion\nDuplicado\nEntity", "TypeScript", "Entity de detección")
    Component(cola, "Cola Revision\nEntity", "TypeScript", "Entity de cola")
    Component(revision, "Revision\nManual Entity", "TypeScript", "Entity de revisión")
    Component(merge, "Merge\nIdentidades Entity", "TypeScript", "Entity de merge")
    Component(desamb, "Desambiguacion\nEntity", "TypeScript", "Entity de desambiguación")
    Component(mlmodel, "MLModel\nEntity", "TypeScript", "Entity de ML Model")
    Component(mlmetric, "MLMetric\nEntity", "TypeScript", "Entity de métricas ML")

    Component(score, "ScoreSimilitud\nVO", "TypeScript", "VO score de similitud")
    Component(features, "Features\nVO", "TypeScript", "VO features")
    Component(decisionml, "DecisionML\nVO", "TypeScript", "VO decisión ML")
    Component(decisionhumana, "DecisionHumana\nVO", "TypeScript", "VO decisión humana")
    Component(threshold, "Threshold\nVO", "TypeScript", "VO threshold")
    Component(feedback, "FeedbackRevisor\nVO", "TypeScript", "VO feedback")
    Component(auditentry, "AuditEntry\nVO", "TypeScript", "VO audit entry")
}

Container_Boundary(ml, "ML Services") {
    Component(mltrainingsvc, "ML Training\nService", "Python", "Reentrena ML Model")
    Component(mlmetricsmon, "ML Metrics\nMonitor", "Python", "Monitorea métricas de ML")
}

Container_Boundary(ethics, "Ethics Oversight") {
    Component(ethicsauditor, "Ethics\nAuditor", "TypeScript", "Audita decisiones ML")
}

Container(api, "API Gateway", "NestJS")
Container(shugo, "SHUGO IAM", "Go")
Container(kizushi, "KIZUSHI", "Rust")
Container(hito, "HITO", "Node.js")
Container(notify, "NOTIFY", "Node.js")
Container(scheduler, "Job Scheduler", "Node.js")
Container(mlmodelservice, "ML Model Service", "Python")
Container(gpu, "GPU Cluster", "NVIDIA")
Container(ethicsapi, "Ethics Board API", "Node.js")
ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+")
ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+")
ContainerDb(s3, "S3 WORM", "AWS S3")
System_Ext(senasa, "SENASA API")
System_Ext(studbook, "Stud Book API")
System_Ext(fei, "FEI API")
System_Ext(uma01_04, "UMA-01/02/03/04")

Rel(api, dupdetcoord, "CRUD operations")
Rel(dupdetcoord, authval, "validateToken()")
Rel(dupdetcoord, authzval, "checkPermission()")
Rel(dupdetcoord, ownerval, "validateOwner()")
Rel(dupdetcoord, equinoval, "validateEquino()")
Rel(dupdetcoord, featureext, "extractFeatures()")
Rel(dupdetcoord, mlinference, "calculateSimilarity()")
Rel(dupdetcoord, simcalc, "calculateScore()")
Rel(dupdetcoord, mldecision, "makeDecision()")
Rel(dupdetcoord, threshmgr, "loadThresholds()")
Rel(dupdetcoord, cbml, "checkCircuitBreaker()")
Rel(dupdetcoord, revqueuemgr, "assignReviewer()")
Rel(dupdetcoord, revcoord, "coordinateReview()")
Rel(dupdetcoord, mergecoord, "executeMerge()")
Rel(dupdetcoord, desambcoord, "executeDesambiguacion()")
Rel(dupdetcoord, feedproc, "processFeedback()")
Rel(dupdetcoord, auditmgr, "logAuditEntry()")
Rel(dupdetcoord, persistmgr, "persistData()")
Rel(dupdetcoord, eventpub, "publishEvents()")
Rel(dupdetcoord, sealmgr, "sealEvents()")
Rel(dupdetcoord, stakeholdernotif, "notifyStakeholders()")
Rel(dupdetcoord, resolsvc, "resolveDuplicate()")

Rel(featureext, senasa, "validateMicrochip()")
Rel(featureext, studbook, "validateUELN()")
Rel(featureext, fei, "validateRegistroFEI()")

Rel(mlinference, mlmodelservice, "inference()")
Rel(mlinference, gpu, "compute()")
Rel(mlinference, cbml, "checkCircuitBreaker()")
Rel(mlinference, heuristicsvc, "fallback()")

Rel(revcoord, kycval, "validateKYC()")
Rel(kycval, hito, "validateKYC()")

Rel(mergecoord, persistmgr, "executeAtomicMerge()")
Rel(desambcoord, feedproc, "sendFeedback()")
Rel(feedproc, mltrainingsvc, "updateTrainingDataset()")
Rel(mltrainingsvc, mlmodelservice, "retrainModel()")
Rel(mlmetricsmon, threshmgr, "adjustThresholds()")

Rel(ethicsauditor, mlmodel, "audit()")
Rel(ethicsauditor, mlmetric, "audit()")
Rel(ethicsauditor, ethicsapi, "requestApproval()")

Rel(persistmgr, postgres, "INSERT/UPDATE")
Rel(eventpub, kafka, "publish(topic, event)")
Rel(sealmgr, kizushi, "sealEvent()")
Rel(sealmgr, s3, "storeInWORM()")
Rel(stakeholdernotif, notify, "notifyStakeholders()")
Rel(stakeholdernotif, uma01_04, "notifyBlocking/Flagging/Merge")

SHOW_LEGEND()
@enduml

```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA |
|------------|-----------------|--------------|-----|
| **DuplicateDetectionCoordinator** | Orquestar todas las operaciones de detección y resolución | Todos los demás componentes | < 2500ms total |
| **AuthenticationValidator** | Validar autenticación con SHUGO | SHUGO IAM | < 50ms |
| **AuthorizationValidator** | Validar permisos RBAC/ABAC/ReBAC | SHUGO IAM | < 50ms |
| **OwnerValidator** | Validar propiedad del equino con HITO | HITO | < 100ms |
| **EquinoValidator** | Validar existencia y estado del equino | PostgreSQL | < 30ms |
| **FeatureExtractor** | Extraer features de identificadores | SENASA, Stud Book, FEI | < 50ms |
| **MLInferenceService** | Ejecutar inference de ML Model | ML Model Service, GPU Cluster, CircuitBreakerML, HeuristicRulesService | < 300ms |
| **SimilarityCalculator** | Calcular score de similitud | — | < 300ms |
| **MLDecisionMaker** | Tomar decisiones basadas en ML | ThresholdManager | < 100ms |
| **ThresholdManager** | Gestionar thresholds configurables | Redis | < 100ms |
| **CircuitBreakerML** | Circuit breaker para ML Model | Redis | < 10ms |
| **HeuristicRulesService** | Fallback a reglas heurísticas | — | < 100ms |
| **RevisionQueueManager** | Gestionar cola de revisión | HITO, KYCValidator | < 200ms |
| **RevisionCoordinator** | Coordinar revisión manual | KYCValidator | < 100ms |
| **KYCValidator** | Validar KYC de revisores | HITO | < 100ms |
| **MergeCoordinator** | Coordinar merge atómico | PersistenceManager | < 2000ms |
| **DesambiguacionCoordinator** | Coordinar desambiguación | FeedbackProcessor | < 1000ms |
| **FeedbackProcessor** | Procesar feedback de revisores | MLTrainingService | < 500ms |
| **AuditTrailManager** | Gestionar audit trail inmutable | KIZUSHI | < 200ms |
| **PersistenceManager** | Persistir datos en PostgreSQL con ACID | PostgreSQL | < 80ms |
| **EventPublisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms |
| **SealingManager** | Sellar eventos con PQC + LTV en KIZUSHI | KIZUSHI, S3 | < 500ms |
| **StakeholderNotifier** | Notificar a stakeholders | NOTIFY, SENASA, Stud Book, FEI, UMA-01/02/03/04 | < 500ms |
| **ResolutionService** | Servicio de resolución de duplicados | MergeCoordinator, DesambiguacionCoordinator | < 2000ms |
| **MLTrainingService** | Reentrenar ML Model | ML Model Service | Variable |
| **MLMetricsMonitor** | Monitorear métricas de ML | Redis | < 100ms |
| **EthicsAuditor** | Auditar decisiones ML | Ethics Board API, MLModel, MLMetric | < 2000ms |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **Equino Aggregate** | Aggregate Root | Controlar todas las operaciones de detección y resolución | 25 invariantes |
| **DeteccionDuplicado Entity** | Entity | Representar detección de duplicado | 6 invariantes |
| **ColaRevisionDuplicados Entity** | Entity | Representar cola de revisión | 4 invariantes |
| **RevisionManual Entity** | Entity | Representar revisión manual | 4 invariantes |
| **MergeIdentidades Entity** | Entity | Representar merge de identidades | 5 invariantes |
| **Desambiguacion Entity** | Entity | Representar desambiguación | 4 invariantes |
| **MLModel Entity** | Entity | Representar modelo de ML | 6 invariantes |
| **MLMetric Entity** | Entity | Representar métricas de ML | 3 invariantes |
| **ScoreSimilitud VO** | Value Object | Representar score de similitud | Rango 0.0-1.0 |
| **Features VO** | Value Object | Representar features extraídas | JSON válido |
| **DecisionML VO** | Value Object | Representar decisión ML | Explicabilidad obligatoria |
| **DecisionHumana VO** | Value Object | Representar decisión humana | Justificación mín 50 chars |
| **Threshold VO** | Value Object | Representar threshold configurable | limiteExacto > limiteProbable |
| **FeedbackRevisor VO** | Value Object | Representar feedback de revisor | Tipo de feedback válido |
| **AuditEntry VO** | Value Object | Representar entrada de audit trail | Firma PQC obligatoria |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del DuplicateDetectionCoordinator

```plantuml
@startuml UC05_C4_Code
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 4: Code — DuplicateDetectionCoordinatorService (疾風)

package "application/services" {
    class DuplicateDetectionCoordinatorService {
        - equinoRepo: EquinoRepository
        - deteccionRepo: DeteccionDuplicadoRepository
        - mlModelRepo: MLModelRepository
        - colaRepo: ColaRevisionRepository
        - authVal: AuthenticationValidator
        - authzVal: AuthorizationValidator
        - ownerVal: OwnerValidator
        - equinoVal: EquinoValidator
        - featureExt: FeatureExtractor
        - mlInference: MLInferenceService
        - simCalc: SimilarityCalculator
        - mlDecision: MLDecisionMaker
        - threshMgr: ThresholdManager
        - cbml: CircuitBreakerML
        - revQueueMgr: RevisionQueueManager
        - revCoord: RevisionCoordinator
        - mergeCoord: MergeCoordinator
        - desambCoord: DesambiguacionCoordinator
        - feedProc: FeedbackProcessor
        - auditMgr: AuditTrailManager
        - persistMgr: PersistenceManager
        - eventPub: EventPublisher
        - sealmgr: SealingManager
        - stakeholderNotif: StakeholderNotifier
        - uow: UnitOfWork
        + detectarDuplicados(equinoId: UUID, command: DetectarDuplicadosCommand, actor: ActorContext): Promise<Result<DeteccionResponse, Error>>
        + resolverDuplicado(deteccionId: UUID, command: ResolverDuplicadoCommand, actor: ActorContext): Promise<Result<void, Error>>
        + ejecutarMerge(equinoPrimarioId: UUID, equinoSecundarioId: UUID, deteccionId: UUID, config: MergeConfig, actor: ActorContext): Promise<Result<MergeIdentidades, Error>>
        + ejecutarDesambiguacion(deteccionId: UUID, justificacion: string, actor: ActorContext): Promise<Result<Desambiguacion, Error>>
        + enviarFeedbackML(deteccionId: UUID, feedback: FeedbackRevisor, actor: ActorContext): Promise<Result<void, Error>>
        + ajustarThresholds(tipo: TipoIdentificador, limiteExacto: number, limiteProbable: number, actor: ActorContext): Promise<Result<void, Error>>
        + auditarDecisionesML(mlModelId: UUID, actor: ActorContext): Promise<Result<AuditReport, Error>>
    }
}

package "application/services" {
    class MLInferenceService {
        - mlModelClient: MLModelServiceClient
        - gpuClient: GPUClient
        - circuitBreaker: CircuitBreaker
        - heuristicSvc: HeuristicRulesService
        + calculateSimilarity(features1: Features, features2: Features, mlModelId: UUID): Promise<Result<ScoreSimilitud, Error>>
        + loadMLModel(mlModelId: UUID): Promise<Result<MLModel, Error>>
        + checkCircuitBreaker(): Promise<Result<boolean, Error>>
        + fallbackToHeuristics(features1: Features, features2: Features): Promise<Result<ScoreSimilitud, Error>>
    }
    
    class MergeCoordinatorService {
        - mergeRepo: MergeIdentidadesRepository
        - persistMgr: PersistenceManager
        + executeMerge(equinoPrimario: Equino, equinoSecundario: Equino, deteccionId: UUID, config: MergeConfig): Promise<Result<MergeIdentidades, Error>>
        + validateMergePossible(equinoPrimario: Equino, equinoSecundario: Equino): Result<void, Error>
        - executeAtomicMerge(equinoPrimario: Equino, equinoSecundario: Equino, config: MergeConfig): Promise<Result<MergeIdentidades, Error>>
    }
    
    class EthicsAuditorService {
        - ethicsClient: EthicsBoardClient
        - mlModelRepo: MLModelRepository
        - mlMetricRepo: MLMetricRepository
        + auditMLModel(mlModelId: UUID, actor: ActorContext): Promise<Result<AuditReport, Error>>
        + verifyFairness(mlModelId: UUID): Promise<Result<FairnessReport, Error>>
        + verifyTransparency(mlModelId: UUID): Promise<Result<TransparencyReport, Error>>
        + verifyAccountability(mlModelId: UUID): Promise<Result<AccountabilityReport, Error>>
    }
}

package "domain/entities" {
    class Equino {
        - id: UUID
        - didDefinitivo: DIDDefinitivo
        - estadoVital: EstadoVital
        - version: number
        + static load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>>
        + detectarDuplicados(nuevoIdentificador: Identificador): Result<DeteccionDuplicado[], Error>
        + resolverDuplicado(deteccionId: UUID, decision: DecisionHumana): Result<void, Error>
        + ejecutarMerge(equinoSecundarioId: UUID, config: MergeConfig): Result<MergeIdentidades, Error>
        + ejecutarDesambiguacion(deteccionId: UUID, justificacion: string): Result<Desambiguacion, Error>
    }
    
    class DeteccionDuplicado {
        - id: UUID
        - scoreSimilitud: ScoreSimilitud
        - decisionML: DecisionML
        - decisionHumana: DecisionHumana?
        - estado: EstadoRevisionEnum
        + static crear(equinoOrigen: Equino, equinoComparado: Equino, score: ScoreSimilitud, decision: DecisionML): Result<DeteccionDuplicado, Error>
        + esDuplicadoExacto(): boolean
        + esDuplicadoProbable(): boolean
    }
    
    class MLModel {
        - id: UUID
        - version: string
        - accuracy: number
        - fairnessScore: number
        - ethicsBoardApproved: boolean
        + activar(): Result<void, Error>
        + desactivar(razon: string): Result<void, Error>
        + esAccuracyValido(): boolean
        + esFairnessValido(): boolean
    }
}

package "domain/value-objects" {
    class ScoreSimilitud {
        - valor: number
        - tipoSimilitud: TipoSimilitudEnum
        + static crear(valor: number, tipo: TipoSimilitudEnum): Result<ScoreSimilitud, Error>
        + esDuplicadoExacto(): boolean
        + esDuplicadoProbable(): boolean
    }
    
    class DecisionML {
        - tipoDeteccion: TipoDeteccionEnum
        - scoreConfianza: ScoreConfianza
        - explicabilidad: string
        + static crear(tipo: TipoDeteccionEnum, score: ScoreConfianza, explicabilidad: string): Result<DecisionML, Error>
        + esExplicable(): boolean
    }
    
    class DecisionHumana {
        - tipoResolucion: TipoResolucionEnum
        - justificacion: string
        - kycValidado: boolean
        + static crear(tipo: TipoResolucionEnum, justificacion: string, kycValidado: boolean): Result<DecisionHumana, Error>
        + tieneJustificacionSuficiente(): boolean
    }
}

package "domain/events" {
    class DuplicadoDetectado {
        + deteccionId: UUID
        + tipoDeteccion: TipoDeteccionEnum
        + scoreSimilitud: ScoreSimilitud
        + toCloudEvent(): CloudEvent
    }
    
    class IdentidadesFusionadas {
        + mergeId: UUID
        + equinoPrimarioId: UUID
        + equinoSecundarioId: UUID
        + toCloudEvent(): CloudEvent
    }
    
    class MLModelDesactivado {
        + mlModelId: UUID
        + razon: string
        + accuracyAnterior: number
        + toCloudEvent(): CloudEvent
    }
}

DuplicateDetectionCoordinatorService --> Equino : "loads & updates"
DuplicateDetectionCoordinatorService --> MLInferenceService : "uses"
DuplicateDetectionCoordinatorService --> MergeCoordinatorService : "uses"
DuplicateDetectionCoordinatorService --> EthicsAuditorService : "uses"

Equino --> DeteccionDuplicado : "has 0..*"
Equino --> MLModel : "uses"
DeteccionDuplicado --> ScoreSimilitud : "has"
DeteccionDuplicado --> DecisionML : "has"
DeteccionDuplicado --> DecisionHumana : "has"
MLModel --> DuplicadoDetectado : "emits"
MLModel --> MLModelDesactivado : "emits"

MLInferenceService --> mlModelClient : "uses"
MLInferenceService --> gpuClient : "uses"
MLInferenceService --> circuitBreaker : "uses"
MLInferenceService --> heuristicSvc : "fallback"

MergeCoordinatorService --> persistMgr : "uses"

EthicsAuditorService --> ethicsClient : "uses"
EthicsAuditorService --> mlModelRepo : "uses"

@enduml
```

### 7.2. Estructura de Código

```
src/
├── domain/
│   ├── entities/
│   │   ├── equino.entity.ts
│   │   ├── deteccion-duplicado.entity.ts
│   │   ├── cola-revision-duplicados.entity.ts
│   │   ├── revision-manual.entity.ts
│   │   ├── merge-identidades.entity.ts
│   │   ├── desambiguacion.entity.ts
│   │   ├── ml-model.entity.ts
│   │   └── ml-metric.entity.ts
│   ├── value-objects/
│   │   ├── score-similitud.vo.ts
│   │   ├── features.vo.ts
│   │   ├── decision-ml.vo.ts
│   │   ├── decision-humana.vo.ts
│   │   ├── threshold.vo.ts
│   │   ├── ml-metric-value.vo.ts
│   │   ├── score-confianza.vo.ts
│   │   ├── feedback-revisor.vo.ts
│   │   ├── audit-entry.vo.ts
│   │   ├── ml-event.vo.ts
│   │   ├── firma-hibrida.vo.ts
│   │   └── tipo-deteccion.vo.ts
│   ├── events/
│   │   ├── duplicado-detectado.event.ts
│   │   ├── duplicado-probable-detectado.event.ts
│   │   ├── duplicado-resuelto.event.ts
│   │   ├── identidades-fusionadas.event.ts
│   │   ├── desambiguacion-completada.event.ts
│   │   ├── ml-model-desactivado.event.ts
│   │   └── threshold-ajustado.event.ts
│   ├── ports/
│   │   ├── deteccion-duplicado-repository.port.ts
│   │   ├── ml-model-repository.port.ts
│   │   ├── cola-revision-repository.port.ts
│   │   ├── revision-manual-repository.port.ts
│   │   ├── ml-inference-service.port.ts
│   │   └── ethics-audit-service.port.ts
│   └── base/
│       ├── aggregate-root.ts
│       ├── entity.ts
│       ├── value-object.ts
│       ├── domain-event.ts
│       └── result.ts
├── application/
│   ├── services/
│   │   ├── duplicate-detection-coordinator.service.ts
│   │   ├── authentication-validator.service.ts
│   │   ├── authorization-validator.service.ts
│   │   ├── owner-validator.service.ts
│   │   ├── equino-validator.service.ts
│   │   ├── ml-inference.service.ts
│   │   ├── feature-extractor.service.ts
│   │   ├── similarity-calculator.service.ts
│   │   ├── ml-decision-maker.service.ts
│   │   ├── confidence-calculator.service.ts
│   │   ├── threshold-manager.service.ts
│   │   ├── heuristic-rules.service.ts
│   │   ├── circuit-breaker-ml.service.ts
│   │   ├── revision-queue-manager.service.ts
│   │   ├── revision-coordinator.service.ts
│   │   ├── kyc-validator.service.ts
│   │   ├── merge-coordinator.service.ts
│   │   ├── desambiguacion-coordinator.service.ts
│   │   ├── feedback-processor.service.ts
│   │   ├── ml-training.service.ts
│   │   ├── ml-metrics-monitor.service.ts
│   │   ├── ethics-auditor.service.ts
│   │   ├── audit-trail-manager.service.ts
│   │   ├── persistence-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   ├── sealing-manager.service.ts
│   │   ├── stakeholder-notifier.service.ts
│   │   └── resolution.service.ts
│   ├── dtos/
│   │   ├── detectar-duplicados.command.ts
│   │   ├── resolver-duplicado.command.ts
│   │   ├── merge-config.dto.ts
│   │   └── deteccion-response.dto.ts
│   ├── factories/
│   │   ├── deteccion-factory.ts
│   │   ├── merge-factory.ts
│   │   └── ml-model-factory.ts
│   └── specifications/
│       ├── duplicado-exacto.specification.ts
│       ├── duplicado-probable.specification.ts
│       ├── merge-posible.specification.ts
│       ├── ethics-compliant.specification.ts
│       └── ml-accuracy-valido.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   ├── postgresql-deteccion.repository.ts
│   │   ├── postgresql-ml-model.repository.ts
│   │   ├── postgresql-cola-revision.repository.ts
│   │   └── postgresql-revision-manual.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   ├── adapters/
│   │   ├── ml-model-service.adapter.ts
│   │   ├── gpu-cluster.adapter.ts
│   │   ├── ethics-board.adapter.ts
│   │   ├── kizushi-sealing.manager.ts
│   │   └── uma05-integration.adapter.ts
│   ├── clients/
│   │   ├── ml-model-service.client.ts
│   │   ├── gpu.client.ts
│   │   ├── ethics-board.client.ts
│   │   ├── senasa.client.ts
│   │   ├── studbook.client.ts
│   │   ├── fei.client.ts
│   │   └── uma0104.client.ts
│   └── schedulers/
│       ├── reasignacion-timeout.scheduler.ts
│       └── ajuste-thresholds.scheduler.ts
└── interface/
    ├── controllers/
    │   └── duplicado.controller.ts
    └── adapters/
        ├── webform-revision.adapter.ts
        └── ethics-board.adapter.ts
```

---

## 8. Event Storming del UC05

### 8.1. Diagrama de Event Storming

```plantuml
@startuml UC05_Event_Storming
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

title Event Storming - UC05: Detectar y Resolver Duplicados

' ===== ACTORES =====
actor "Revisor" as Revisor
actor "Coordinador" as Coord
actor "ML Engineer" as MLEngineer
actor "Ethics Board" as Ethics

' ===== COMMANDS =====
rectangle "Detectar Duplicados" as CmdDetectar <<Command>>
rectangle "Revisar Duplicado Probable" as CmdRevisar <<Command>>
rectangle "Resolver Duplicado" as CmdResolver <<Command>>
rectangle "Ejecutar Merge" as CmdMerge <<Command>>
rectangle "Ejecutar Desambiguación" as CmdDesambiguar <<Command>>
rectangle "Enviar Feedback" as CmdFeedback <<Command>>
rectangle "Ajustar Thresholds" as CmdThresholds <<Command>>
rectangle "Auditar ML Model" as CmdAuditar <<Command>>
rectangle "Reentrenar ML Model" as CmdRetraining <<Command>>

' ===== EVENTS =====
rectangle "DuplicadoDetectado" as EvtDetectado <<Event>>
rectangle "DuplicadoProbableDetectado" as EvtProbable <<Event>>
rectangle "DuplicadoResuelto" as EvtResuelto <<Event>>
rectangle "IdentidadesFusionadas" as EvtFusionadas <<Event>>
rectangle "DesambiguacionCompletada" as EvtDesambiguada <<Event>>
rectangle "MLModelDesactivado" as EvtMLDesactivado <<Event>>
rectangle "ThresholdAjustado" as EvtThreshold <<Event>>
rectangle "FeedbackProcesado" as EvtFeedback <<Event>>
rectangle "MLModelRetrenado" as EvtMLRetrenado <<Event>>
rectangle "EthicsAuditCompletado" as EvtAudit <<Event>>

' ===== AGGREGATES =====
rectangle "Equino" as AggEquino <<Aggregate>>
rectangle "DeteccionDuplicado" as AggDeteccion <<Aggregate>>
rectangle "ColaRevision" as AggCola <<Aggregate>>
rectangle "RevisionManual" as AggRevision <<Aggregate>>
rectangle "MergeIdentidades" as AggMerge <<Aggregate>>
rectangle "Desambiguacion" as AggDesamb <<Aggregate>>
rectangle "MLModel" as AggMLModel <<Aggregate>>

' ===== POLICIES =====
rectangle "Validar Formato ISO 11784/11785" as PolFormato <<Policy>>
rectangle "Calcular Score de Similitud" as PolScore <<Policy>>
rectangle "Clasificar Duplicado (Exacto/Probable)" as PolClasificar <<Policy>>
rectangle "Bloquear Vinculación (Exacto)" as PolBloquear <<Policy>>
rectangle "Flaggear para Revisión (Probable)" as PolFlaggear <<Policy>>
rectangle "Asignar Revisor con KYC" as PolAsignar <<Policy>>
rectangle "Ejecutar Merge Atómico" as PolMerge <<Policy>>
rectangle "Ejecutar Desambiguación" as PolDesambiguar <<Policy>>
rectangle "Enviar Feedback al ML" as PolFeedback <<Policy>>
rectangle "Ajustar Thresholds Automáticamente" as PolAjustar <<Policy>>
rectangle "Desactivar ML si Accuracy < 0.80" as PolDesactivar <<Policy>>
rectangle "Auditar Decisiones ML" as PolAuditar <<Policy>>
rectangle "Reentrenar ML con Feedback" as PolRetraining <<Policy>>

' ===== READ MODELS =====
rectangle "Lista de Duplicados Detectados" as RMDuplicados <<ReadModel>>
rectangle "Cola de Revisión" as RMCola <<ReadModel>>
rectangle "Métricas de ML Model" as RMMetricas <<ReadModel>>
rectangle "Audit Trail Completo" as RMAudit <<ReadModel>>
rectangle "Reporte de Fairness" as RMFairness <<ReadModel>>

' ===== EXTERNAL SYSTEMS =====
rectangle "ML Model Service" as MLService <<System>>
rectangle "GPU Cluster" as GPU <<System>>
rectangle "Ethics Board API" as EthicsAPI <<System>>
rectangle "SENASA" as SENASA <<System>>
rectangle "Stud Book" as StudBook <<System>>
rectangle "FEI" as FEI <<System>>
rectangle "UMA-01/02/03/04" as UMA_Others <<System>>

' ===== HOTSPOTS =====
rectangle "¿Qué pasa si ML Model falla?" as Hot1 <<Hotspot>>
rectangle "¿Cómo garantizar revisión humana GDPR Art. 22?" as Hot2 <<Hotspot>>
rectangle "¿Cómo manejar merge atómico?" as Hot3 <<Hotspot>>
rectangle "¿Cómo asegurar fairness del ML?" as Hot4 <<Hotspot>>
rectangle "¿Cómo gestionar feedback loop?" as Hot5 <<Hotspot>>

' ===== FLUJO PRINCIPAL: DETECCIÓN =====
Coord --> CmdDetectar
CmdDetectar --> AggEquino : "load()"
AggEquino --> PolFormato : "validate()"
PolFormato --> SENASA : "validateMicrochip()"
PolFormato --> StudBook : "validateUELN()"
PolFormato --> FEI : "validateRegistroFEI()"
SENASA --> PolFormato : "validation result"
StudBook --> PolFormato : "validation result"
FEI --> PolFormato : "validation result"
PolFormato --> AggDeteccion : "create()"
AggDeteccion --> PolScore : "calculate()"
PolScore --> MLService : "inference()"
MLService --> GPU : "compute()"
GPU --> MLService : "score"
MLService --> PolScore : "ScoreSimilitud"
PolScore --> PolClasificar : "classify()"
PolClasificar --> EvtDetectado : "if score > 0.95"
PolClasificar --> EvtProbable : "if 0.80 <= score <= 0.95"
EvtDetectado --> PolBloquear : "block linking"
EvtProbable --> PolFlaggear : "flag for review"
PolBloquear --> UMA_Others : "notify blocking"
PolFlaggear --> AggCola : "create()"
AggCola --> PolAsignar : "assign reviewer"
PolAsignar --> EvtProbable : "notify reviewer"

' ===== FLUJO: REVISIÓN MANUAL =====
Revisor --> CmdRevisar
CmdRevisar --> AggRevision : "create()"
AggRevision --> CmdResolver
CmdResolver --> AggDeteccion : "resolve()"
AggDeteccion --> EvtResuelto

' ===== FLUJO: MERGE =====
EvtResuelto --> CmdMerge : "if decision = merge"
CmdMerge --> AggMerge : "create()"
AggMerge --> PolMerge : "execute atomic merge"
PolMerge --> EvtFusionadas
EvtFusionadas --> UMA_Others : "notify merge"
EvtFusionadas --> RMAudit : "record in audit trail"

' ===== FLUJO: DESAMBIGUACIÓN =====
EvtResuelto --> CmdDesambiguar : "if decision = disambiguate"
CmdDesambiguar --> AggDesamb : "create()"
AggDesamb --> PolDesambiguar : "execute disambiguation"
PolDesambiguar --> EvtDesambiguada
EvtDesambiguada --> CmdFeedback
CmdFeedback --> PolFeedback : "send feedback to ML"
PolFeedback --> AggMLModel : "update training dataset"
EvtDesambiguada --> RMAudit : "record in audit trail"

' ===== FLUJO: FEEDBACK LOOP =====
AggMLModel --> CmdRetraining : "if accuracy < threshold"
CmdRetraining --> PolRetraining : "retrain ML Model"
PolRetraining --> EvtMLRetrenado
EvtMLRetrenado --> AggMLModel : "deploy new version"

' ===== FLUJO: AJUSTE DE THRESHOLDS =====
MLEngineer --> CmdThresholds
CmdThresholds --> PolAjustar : "adjust thresholds"
PolAjustar --> EvtThreshold
EvtThreshold --> RMMetricas : "update metrics"

' ===== FLUJO: AUDITORÍA ÉTICA =====
Ethics --> CmdAuditar
CmdAuditar --> PolAuditar : "audit ML Model"
PolAuditar --> EthicsAPI : "request approval"
EthicsAPI --> PolAuditar : "approval result"
PolAuditar --> EvtAudit
EvtAudit --> RMAudit : "record audit"
EvtAudit --> RMFairness : "update fairness report"

' ===== FLUJO: DESACTIVACIÓN AUTOMÁTICA =====
RMMetricas --> PolDesactivar : "monitor accuracy"
PolDesactivar --> EvtMLDesactivado : "if accuracy < 0.80"
EvtMLDesactivado --> MLEngineer : "notify ML Engineer"
EvtMLDesactivado --> Ethics : "notify Ethics Board"

' ===== READ MODELS =====
AggDeteccion --> RMDuplicados : "update"
AggCola --> RMCola : "update"
AggMLModel --> RMMetricas : "update"
RMAudit --> RMAudit : "append-only"

note right of Hot1
  **Hotspot 1:**
  Fallback graceful a reglas
  heurísticas cuando ML falla
  Circuit breaker pattern
end note

note right of Hot2
  **Hotspot 2:**
  Revisión humana obligatoria
  para duplicados probables
  KYC validado para revisores
  GDPR Art. 22 compliance
end note

note right of Hot3
  **Hotspot 3:**
  Merge atómico con
  transacción ACID
  Preservación de historial
  Mantenimiento de DID
end note

note right of Hot4
  **Hotspot 4:**
  Fairness testing continuo
  Ethics Board oversight
  IEEE 7010 compliance
  NIST AI RMF compliance
end note

note right of Hot5
  **Hotspot 5:**
  Feedback de revisores
  alimenta ML training
  Retraining automático
  Versionado de modelos
end note

@enduml

```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **DuplicadoDetectado** | DeteccionDuplicado | Detectar Duplicados | KIZUSHI, NOTIFY, UMA-01/02/03/04 |
| **DuplicadoProbableDetectado** | DeteccionDuplicado | Detectar Duplicados | KIZUSHI, NOTIFY, Revisores |
| **DuplicadoResuelto** | DeteccionDuplicado | Resolver Duplicado | KIZUSHI, NOTIFY |
| **IdentidadesFusionadas** | MergeIdentidades | Ejecutar Merge | KIZUSHI, NOTIFY, UMA-01/02/03/04 |
| **DesambiguacionCompletada** | Desambiguacion | Ejecutar Desambiguación | KIZUSHI, NOTIFY, ML Model |
| **MLModelDesactivado** | MLModel | Desactivar ML Model | KIZUSHI, NOTIFY, ML Engineer, Ethics Board |
| **ThresholdAjustado** | Threshold | Ajustar Thresholds | KIZUSHI, ML Engineer |
| **FeedbackProcesado** | FeedbackRevisor | Enviar Feedback | ML Model |
| **MLModelRetrenado** | MLModel | Reentrenar ML Model | KIZUSHI, ML Engineer, Ethics Board |
| **EthicsAuditCompletado** | EthicsAudit | Auditar ML Model | KIZUSHI, Ethics Board |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **Hot1: ML Model falla** | ML Model puede fallar o tener latencia alta | Circuit breaker + fallback a reglas heurísticas |
| **Hot2: Revisión humana GDPR Art. 22** | Duplicados probables requieren revisión humana obligatoria | KYC validado + justificación obligatoria + audit trail |
| **Hot3: Merge atómico** | Merge debe ser atómico para mantener integridad | Transacción ACID + rollback automático |
| **Hot4: Fairness del ML** | ML Model puede tener bias | Fairness testing + Ethics Board oversight |
| **Hot5: Feedback loop** | Feedback de revisores debe mejorar ML Model | FeedbackProcessor + MLTrainingService + versionado |
| **Hot6: Accuracy monitoring** | Accuracy del ML debe monitorearse continuamente | MLMetricsMonitor + alertas + desactivación automática |
| **Hot7: Thresholds dinámicos** | Thresholds deben ajustarse automáticamente | ThresholdManager + ajuste basado en métricas |
| **Hot8: Audit trail inmutable** | Todas las decisiones deben ser auditables | AuditTrailManager + PQC + LTV + WORM |

---

## 9. User Journey Map

### 9.1. Journey del Revisor de Duplicados

```plantuml
@startuml UC05_Journey_Revisor
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map - Revisor de Duplicados

rectangle "Awareness\n(Inmediato)" as F1 {
  card "Actividades:\nRecibe notificacion de duplicado probable asignado" as A1
  card "Pensamientos:\nTengo un nuevo caso para revisar" as P1
  card "Emociones:\nNeutral" as E1
  card "Pain Points:\nVolumen de casos" as N1
  card "Oportunidades:\nPriorizacion inteligente" as O1
  card "Touchpoints:\nEmail / Push" as T1
}

rectangle "Consideration\n(5-10 min)" as F2 {
  card "Actividades:\nEvalua score, features y explicacion ML" as A2
  card "Pensamientos:\nEl score 0.87 es correcto?" as P2
  card "Emociones:\nPensativo" as E2
  card "Pain Points:\nExplicabilidad de decisiones ML" as N2
  card "Oportunidades:\nVisualizacion mejorada de features" as O2
  card "Touchpoints:\nWebForm" as T2
}

rectangle "Decision\n(1 min)" as F3 {
  card "Actividades:\nDecide revisar el caso en detalle" as A3
  card "Pensamientos:\nVoy a analizar este caso a fondo" as P3
  card "Emociones:\nDecidido" as E3
  card "Pain Points:\nTiempo limitado" as N3
  card "Oportunidades:\nTemplates de justificacion" as O3
  card "Touchpoints:\nWebForm" as T3
}

rectangle "Action\n(10-30 min)" as F4 {
  card "Actividades:\nCompara equinos, decide merge/desambiguar y justifica" as A4
  card "Pensamientos:\nMismo equino o diferentes?" as P4
  card "Emociones:\nConcentrado" as E4
  card "Pain Points:\nComplejidad de casos ambiguos" as N4
  card "Oportunidades:\nComparacion lado a lado" as O4
  card "Touchpoints:\nWebForm" as T4
}

rectangle "Post-Action\n(Inmediato)" as F5 {
  card "Actividades:\nRecibe confirmacion, cierra caso y envia feedback" as A5
  card "Pensamientos:\nCaso resuelto y feedback util!" as P5
  card "Emociones:\nSatisfecho" as E5
  card "Pain Points:\nVer impacto de su feedback" as N5
  card "Oportunidades:\nDashboard de impacto del feedback" as O5
  card "Touchpoints:\nEmail / Dashboard" as T5
}

F1 -right-> F2
F2 -right-> F3
F3 -right-> F4
F4 -right-> F5

@enduml

```

### 9.2. Journey del Coordinador de Santuario

```plantuml
@startuml UC05_Journey_Coordinador
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map - Coordinador de Santuario

rectangle "Awareness\n(Inmediato)" as F1 {
  card "Actividades:\nRecibe notificacion de duplicado detectado" as A1
  card "Pensamientos:\nSe detecto un duplicado" as P1
  card "Emociones:\nPreocupado" as E1
  card "Pain Points:\nNotificaciones inesperadas" as N1
  card "Oportunidades:\nNotificaciones proactivas" as O1
  card "Touchpoints:\nEmail / Push" as T1
}

rectangle "Consideration\n(5-10 min)" as F2 {
  card "Actividades:\nEvalua impacto en operacion del santuario" as A2
  card "Pensamientos:\nEsto afecta mis operaciones?" as P2
  card "Emociones:\nPensativo" as E2
  card "Pain Points:\nFalta de claridad en impacto" as N2
  card "Oportunidades:\nDashboard de impacto" as O2
  card "Touchpoints:\nWeb Dashboard" as T2
}

rectangle "Decision\n(1 min)" as F3 {
  card "Actividades:\nDecide continuar o esperar resolucion" as A3
  card "Pensamientos:\nVoy a continuar con la operacion" as P3
  card "Emociones:\nDecidido" as E3
  card "Pain Points:\nNecesita continuar operaciones" as N3
  card "Oportunidades:\nFlujos guiados" as O3
  card "Touchpoints:\nWeb Dashboard" as T3
}

rectangle "Action\n(5-10 min)" as F4 {
  card "Actividades:\nRegistra equino/ID, recibe bloqueo o advertencia" as A4
  card "Pensamientos:\nEspero bloqueo o permiso claro" as P4
  card "Emociones:\nTenso" as E4
  card "Pain Points:\nBloqueos inesperados" as N4
  card "Oportunidades:\nMensajes claros de bloqueo" as O4
  card "Touchpoints:\nWeb / Mobile" as T4
}

rectangle "Post-Action\n(Inmediato)" as F5 {
  card "Actividades:\nRecibe confirmacion o notificacion de resolucion" as A5
  card "Pensamientos:\nDuplicado resuelto!" as P5
  card "Emociones:\nAliviado" as E5
  card "Pain Points:\nSaber estado de resolucion" as N5
  card "Oportunidades:\nNotificaciones de resolucion" as O5
  card "Touchpoints:\nEmail / Push" as T5
}

F1 -right-> F2
F2 -right-> F3
F3 -right-> F4
F4 -right-> F5

@enduml

```

### 9.3. Journey del ML Engineer

```plantuml
@startuml UC05_Journey_MLEngineer
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map - ML Engineer

rectangle "Awareness\n(Inmediato)" as F1 {
  card "Actividades:\nRecibe alerta de accuracy bajo o ML desactivado" as A1
  card "Pensamientos:\nEl ML Model tiene accuracy bajo" as P1
  card "Emociones:\nPreocupado" as E1
  card "Pain Points:\nAlertas inesperadas" as N1
  card "Oportunidades:\nAlertas proactivas con causas" as O1
  card "Touchpoints:\nEmail / PagerDuty" as T1
}

rectangle "Consideration\n(30-60 min)" as F2 {
  card "Actividades:\nAnaliza metricas y revisa feedback de revisores" as A2
  card "Pensamientos:\nQue causo la degradacion? Feedback representativo?" as P2
  card "Emociones:\nAnalitico" as E2
  card "Pain Points:\nFalta de visibilidad de causas" as N2
  card "Oportunidades:\nDashboard de metricas detallado" as O2
  card "Touchpoints:\nML Dashboard" as T2
}

rectangle "Decision\n(5 min)" as F3 {
  card "Actividades:\nDecide reentrenar modelo o ajustar thresholds" as A3
  card "Pensamientos:\nVoy a reentrenar el modelo" as P3
  card "Emociones:\nDecidido" as E3
  card "Pain Points:\nTiempo de reentrenamiento" as N3
  card "Oportunidades:\nAutomatizacion de reentrenamiento" as O3
  card "Touchpoints:\nML Dashboard" as T3
}

rectangle "Action\n(2-4 horas)" as F4 {
  card "Actividades:\nReentrena, ajusta thresholds y pide aprobacion Ethics" as A4
  card "Pensamientos:\nQue hiperparametros ajustar? Mas datos?" as P4
  card "Emociones:\nConcentrado" as E4
  card "Pain Points:\nComplejidad de ajustes" as N4
  card "Oportunidades:\nTemplates de ajustes" as O4
  card "Touchpoints:\nML Dashboard + Ethics Board API" as T4
}

rectangle "Post-Action\n(30 min)" as F5 {
  card "Actividades:\nRecibe aprobacion, despliega modelo y monitorea" as A5
  card "Pensamientos:\nNuevo modelo desplegado! Accuracy mejoro" as P5
  card "Emociones:\nSatisfecho" as E5
  card "Pain Points:\nNecesita aprobacion de Ethics Board" as N5
  card "Oportunidades:\nWorkflow de aprobacion agil" as O5
  card "Touchpoints:\nML Dashboard + Email" as T5
}

F1 -right-> F2
F2 -right-> F3
F3 -right-> F4
F4 -right-> F5

@enduml

```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Detección de Duplicado Exacto con Bloqueo Automático

```
**Actores:** Coordinador de Santuario, HAYATE System, ML Model Service, SENASA, UMA-04

**Historia:**
1. Coordinador intenta vincular nuevo microchip "032123456789012" al equino "Esperanza" vía UMA-04
2. UMA-04 dispara detección de duplicados en HAYATE
3. HAYATE valida autenticación y permisos del Coordinador
4. HAYATE valida existencia y estado Activo del equino
5. HAYATE verifica circuit breaker de ML Model (cerrado)
6. HAYATE extrae features del nuevo microchip
7. HAYATE valida formato de microchip con SENASA (ISO 11784/11785)
8. SENASA retorna que el microchip es válido
9. HAYATE busca microchips similares en base de datos
10. HAYATE encuentra 5 candidatos
11. HAYATE solicita inference al ML Model Service
12. ML Model Service usa GPU Cluster para calcular similitudes
13. ML Model Service retorna scores: 0.97, 0.45, 0.32, 0.28, 0.15
14. HAYATE consolida scores en score final (0.97)
15. HAYATE carga thresholds configurados (exacto: 0.95, probable: 0.80)
16. HAYATE clasifica como duplicado exacto (0.97 > 0.95)
17. HAYATE bloquea vinculación del nuevo microchip
18. HAYATE crea registro en detecciones_duplicados
19. HAYATE crea entrada en audit trail con firma PQC
20. HAYATE emite evento DuplicadoDetectado en Kafka
21. HAYATE sella evento con PQC + LTV en KIZUSHI WORM
22. HAYATE notifica al Coordinador del equino existente
23. HAYATE notifica al Coordinador del nuevo equino
24. HAYATE notifica a UMA-04 del bloqueo
25. HAYATE retorna HTTP 409 Conflict a UMA-04
26. Coordinador recibe error "Duplicado exacto detectado, vinculación bloqueada"
```

### 10.2. Historia 2: Detección de Duplicado Probable con Revisión Manual

```
**Actores:** Coordinador, HAYATE System, ML Model Service, Revisor, HITO, NOTIFY

**Historia:**
1. Coordinador intenta vincular nuevo microchip "032123456789013" al equino "Relámpago"
2. HAYATE dispara detección de duplicados
3. HAYATE extrae features y busca similares
4. ML Model Service retorna score 0.87
5. HAYATE clasifica como duplicado probable (0.80 <= 0.87 <= 0.95)
6. HAYATE permite vinculación con flag "pending_review"
7. HAYATE crea registro en detecciones_duplicados
8. HAYATE crea entrada en cola de revisión
9. HAYATE busca revisores disponibles con KYC validado
10. HITO retorna lista de revisores
11. HAYATE valida KYC del revisor seleccionado
12. HAYATE asigna duplicado al revisor (round-robin)
13. HAYATE notifica al revisor vía NOTIFY
14. HAYATE emite evento DuplicadoProbableDetectado
15. HAYATE inicia timer de timeout (24h)
16. HAYATE retorna HTTP 201 Created con advertencia
17. Revisor recibe notificación
18. Revisor abre cola de revisión
19. Revisor carga duplicado probable con score 0.87
20. Revisor analiza score, features y explicación ML
21. Revisor compara equinos lado a lado
22. Revisor decide "Es duplicado"
23. Revisor proporciona justificación de 120 caracteres
24. HAYATE valida justificación (>= 50 chars)
25. HAYATE ejecuta merge atómico
26. HAYATE preserva historial completo
27. HAYATE mantiene DID definitivo
28. HAYATE actualiza referencias en todos los UCs
29. HAYATE emite evento IdentidadesFusionadas
30. HAYATE sella evento con PQC + LTV
31. HAYATE notifica a stakeholders
32. HAYATE envía feedback al ML Model
```

### 10.3. Historia 3: Desambiguación con Feedback al ML Model

```
**Actores:** Revisor, HAYATE System, ML Model Service, MLTrainingService

**Historia:**
1. Revisor abre caso de duplicado probable con score 0.83
2. Revisor analiza score, features y explicación ML
3. Revisor compara equinos lado a lado
4. Revisor determina que NO son el mismo equino (falso positivo)
5. Revisor decide "No es duplicado" (desambiguación)
6. Revisor proporciona justificación detallada de 250 caracteres
7. HAYATE valida justificación
8. HAYATE ejecuta desambiguación
9. HAYATE registra justificación en audit trail
10. HAYATE envía feedback al ML Model:
    - deteccionId
    - decisionCorrecta: false (ML se equivocó)
    - tipoFeedback: Negativo
    - comentarios: "Los equinos tienen diferentes razas, edades y países de origen"
11. HAYATE actualiza dataset de entrenamiento del ML Model
12. HAYATE emite evento DesambiguacionCompletada
13. HAYATE sella evento con PQC + LTV
14. MLTrainingService procesa feedback
15. MLTrainingService verifica si es necesario reentrenar
16. Si accuracy cayó, MLTrainingService inicia reentrenamiento
17. MLTrainingService notifica a ML Engineer
```

### 10.4. Historia 4: Fallback a Reglas Heurísticas cuando ML está Caído

```
**Actores:** Coordinador, HAYATE System, HeuristicRulesService, ML Engineer, NOTIFY

**Historia:**
1. Coordinador solicita detección de duplicados
2. HAYATE intenta cargar ML Model
3. ML Model Service retorna timeout > 300ms
4. Circuit breaker de ML Model se abre (tras 5 fallos consecutivos)
5. HAYATE detecta circuit breaker abierto
6. HAYATE activa fallback a reglas heurísticas
7. HAYATE aplica reglas heurísticas:
   - Exact match de microchip
   - Substring match de nombre
   - Levenshtein distance de nombre
   - Características físicas
8. HAYATE calcula score aproximado (0.82)
9. HAYATE continúa con flujo normal usando score aproximado
10. HAYATE loguea uso de fallback en KIZUSHI audit trail
11. HAYATE notifica a ML Engineer vía NOTIFY
12. ML Engineer investiga causa raíz
13. ML Engineer reinicia ML Model Service
14. Circuit breaker se resetea
15. HAYATE vuelve a usar ML Model para detecciones futuras
```

### 10.5. Historia 5: Ajuste Automático de Thresholds por Accuracy Bajo

```
**Actores:** MLMetricsMonitor, HAYATE System, ML Engineer, Ethics Board

**Historia:**
1. MLMetricsMonitor monitorea métricas de ML continuamente
2. MLMetricsMonitor detecta caída de accuracy a 0.88 (< 0.90)
3. MLMetricsMonitor calcula nuevos thresholds óptimos
4. MLMetricsMonitor ajusta thresholds automáticamente:
   - Exacto: 0.95 → 0.97 (más estricto)
   - Probable: 0.80 → 0.82 (más estricto)
5. MLMetricsMonitor notifica a ML Engineer
6. MLMetricsMonitor loguea ajuste en audit trail
7. MLMetricsMonitor emite evento ThresholdAjustado
8. HAYATE continúa con detección usando nuevos thresholds
9. Si accuracy cae a < 0.80:
   - MLMetricsMonitor desactiva ML Model automáticamente
   - MLMetricsMonitor activa fallback a reglas heurísticas
   - MLMetricsMonitor notifica a ML Engineer
   - MLMetricsMonitor notifica a Ethics Board
   - MLMetricsMonitor emite evento MLModelDesactivado
10. ML Engineer investiga causa raíz
11. ML Engineer reentrena modelo
12. ML Engineer valida accuracy > 0.95
13. ML Engineer solicita reactivación a Ethics Board
14. Ethics Board aprueba reactivación
15. HAYATE reactiva ML Model
```

### 10.6. Historia 6: Auditoría Ética del ML Model

```
**Actores:** Ethics Board, HAYATE System, EthicsAuditor, ML Engineer

**Historia:**
1. Ethics Board programa auditoría semestral
2. Ethics Board solicita auditoría de ML Model vía API
3. EthicsAuditor carga ML Model
4. EthicsAuditor ejecuta tests de fairness:
   - Verifica que no hay bias por raza
   - Verifica que no hay bias por edad
   - Verifica que no hay bias por ubicación
5. EthicsAuditor verifica transparencia:
   - Revisa explicabilidad de decisiones ML
   - Verifica documentación del modelo
   - Revisa model card
6. EthicsAuditor verifica accountability:
   - Confirma responsable humano identificado
   - Revisa audit trail de decisiones
   - Verifica mecanismos de apelación
7. EthicsAuditor genera reporte de auditoría
8. EthicsAuditor firma reporte con PQC
9. EthicsAuditor almacena reporte en KIZUSHI WORM
10. Si cumple estándares:
    - EthicsAuditor solicita aprobación de ML Model
    - Ethics Board aprueba modelo
    - HAYATE notifica a ML Engineer
11. Si no cumple estándares:
    - EthicsAuditor desactiva ML Model
    - EthicsAuditor notifica a ML Engineer con razones
    - ML Engineer ajusta modelo
    - ML Engineer solicita nueva aprobación
```

---

## 11. Example Mapping

### 11.1. Regla: Score de Similitud entre 0.0 y 1.0

**Regla:** El score de similitud calculado por ML Model debe estar en el rango [0.0, 1.0].

| Ejemplo | Score | Resultado |
|---------|-------|-----------|
| **Válido** | 0.87 | ✅ Aceptado |
| **Válido (límite inferior)** | 0.0 | ✅ Aceptado |
| **Válido (límite superior)** | 1.0 | ✅ Aceptado |
| **Inválido (negativo)** | -0.5 | ❌ Rechazado: "Score debe ser >= 0.0" |
| **Inválido (mayor a 1.0)** | 1.5 | ❌ Rechazado: "Score debe ser <= 1.0" |

**Preguntas abiertas:**
- ¿Qué pasa si ML Model retorna score fuera de rango? → Validación en MLInferenceService
- ¿Se normaliza el score antes de retornar? → Sí, en SimilarityCalculator

---

### 11.2. Regla: Detección en Dos Niveles (Exacto vs. Probable)

**Regla:** Los duplicados se clasifican en dos niveles según score y thresholds configurados.

| Ejemplo | Score | Threshold Exacto | Threshold Probable | Resultado |
|---------|-------|------------------|-------------------|-----------|
| **Duplicado Exacto** | 0.97 | 0.95 | 0.80 | ✅ Bloqueo automático |
| **Duplicado Probable** | 0.87 | 0.95 | 0.80 | ⚠️ Revisión manual |
| **No Duplicado** | 0.65 | 0.95 | 0.80 | ✅ Vinculación permitida |
| **Límite Exacto** | 0.95 | 0.95 | 0.80 | ✅ Bloqueo automático |
| **Límite Probable** | 0.80 | 0.95 | 0.80 | ⚠️ Revisión manual |
| **Justo debajo de Probable** | 0.79 | 0.95 | 0.80 | ✅ Vinculación permitida |

**Preguntas abiertas:**
- ¿Los thresholds son globales o por tipo de identificador? → Por tipo
- ¿Se pueden ajustar en runtime? → Sí, con aprobación de ML Engineer

---

### 11.3. Regla: Revisión Humana Obligatoria para Duplicados Probables

**Regla:** Los duplicados probables (score 0.80-0.95) requieren revisión humana obligatoria (GDPR Art. 22).

| Ejemplo | Score | Revisión Humana | Resultado |
|---------|-------|-----------------|-----------|
| **Duplicado Exacto** | 0.97 | No requerida | ✅ Bloqueo automático |
| **Duplicado Probable** | 0.87 | Requerida | ⚠️ Asignado a revisor |
| **Revisor con KYC** | — | ✅ Validado | ✅ Puede revisar |
| **Revisor sin KYC** | — | ❌ No validado | ❌ No puede revisar |
| **Timeout 24h** | — | Revisor no responde | ⚠️ Reasignación automática |
| **3 reasignaciones fallan** | — | — | ⚠️ Escalado a supervisor |

**Preguntas abiertas:**
- ¿Qué pasa si no hay revisores disponibles? → Escalado a supervisor
- ¿Se puede configurar el timeout? → Sí, por administrador

---

### 11.4. Regla: Justificación Obligatoria para Decisiones Humanas

**Regla:** Toda decisión humana (merge o desambiguación) debe tener justificación de al menos 50 caracteres.

| Ejemplo | Justificación | Resultado |
|---------|---------------|-----------|
| **Válida (50 chars)** | "Los equinos tienen el mismo microchip implantado por error del veterinario en 2023." | ✅ Aceptada |
| **Válida (larga)** | "Después de analizar las features y el score de 0.97, confirmo que son el mismo equino..." (250 chars) | ✅ Aceptada |
| **Inválida (corta)** | "Es duplicado" (12 chars) | ❌ Rechazada: "Mínimo 50 caracteres" |
| **Inválida (vacía)** | "" | ❌ Rechazada: "Justificación obligatoria" |
| **Inválida (49 chars)** | "Los equinos tienen el mismo microchip implantado por error del veterinario en 202" | ❌ Rechazada: "Mínimo 50 caracteres" |

**Preguntas abiertas:**
- ¿La justificación se almacena cifrada? → Sí, con AES-256-GCM
- ¿Se puede exportar para auditoría? → Sí, con autorización

---

### 11.5. Regla: Merge Atómico con Preservación de Historial

**Regla:** El merge de identidades debe ser atómico y preservar el historial completo de ambos equinos.

| Ejemplo | Escenario | Resultado |
|---------|-----------|-----------|
| **Merge exitoso** | Todos los datos consistentes | ✅ Merge completado, historial preservado |
| **Merge con inconsistencia** | Diferentes fechas de nacimiento | ⚠️ Merge parcial ofrecido |
| **Merge falla** | Error de BD durante transacción | ❌ Rollback automático |
| **Merge con DID** | Ambos equinos tienen DID | ✅ DID del primario preservado |
| **Merge con referencias** | Múltiples UCs referencian equinos | ✅ Referencias actualizadas |
| **Merge con historial** | Ambos equinos tienen historial extenso | ✅ Historial completo preservado |

**Preguntas abiertas:**
- ¿Qué pasa con los eventos emitidos si el merge falla? → Rollback de eventos también
- ¿Se puede revertir un merge? → No, pero se puede crear nuevo equino

---

### 11.6. Regla: Feedback Loop para Mejora Continua del ML Model

**Regla:** Las decisiones de revisores deben alimentar el entrenamiento del ML Model para mejora continua.

| Ejemplo | Decisión del Revisor | Tipo de Feedback | Resultado |
|---------|---------------------|------------------|-----------|
| **Merge correcto** | "Es duplicado" (ML acertó) | Positivo | ✅ Dataset actualizado |
| **Desambiguación correcta** | "No es duplicado" (ML acertó) | Positivo | ✅ Dataset actualizado |
| **Merge incorrecto** | "Es duplicado" (ML se equivocó) | Negativo | ✅ Dataset actualizado + retraining |
| **Desambiguación incorrecta** | "No es duplicado" (ML se equivocó) | Negativo | ✅ Dataset actualizado + retraining |
| **Caso ambiguo** | "Requiere escalado" | Neutral | ✅ Dataset actualizado |
| **Corrección específica** | "No es duplicado porque..." | Corrección | ✅ Dataset actualizado + comentarios |

**Preguntas abiertas:**
- ¿Cada cuánto se reentrena el modelo? → Cuando accuracy cae o cada 3 meses
- ¿Quién valida el feedback? → ML Engineer + Ethics Board

---

### 11.7. Regla: Circuit Breaker para ML Model

**Regla:** Si ML Model falla repetidamente, se activa circuit breaker y se usa fallback a reglas heurísticas.

| Ejemplo | Fallos Consecutivos | Estado Circuit Breaker | Resultado |
|---------|---------------------|------------------------|-----------|
| **0 fallos** | 0 | CLOSED | ✅ ML Model usado |
| **4 fallos** | 4 | CLOSED | ✅ ML Model usado |
| **5 fallos** | 5 | OPEN | ⚠️ Fallback activado |
| **Circuit breaker abierto** | — | OPEN | ⚠️ Reglas heurísticas |
| **Después de 60s** | — | HALF_OPEN | ⚠️ Prueba con ML |
| **Prueba exitosa** | — | CLOSED | ✅ ML Model restaurado |
| **Prueba fallida** | — | OPEN | ⚠️ Fallback continúa |

**Preguntas abiertas:**
- ¿El estado del circuit breaker se comparte entre instancias? → Sí, en Redis
- ¿Qué pasa si Redis cae? → Fallback a estado por defecto (CLOSED)

---

### 11.8. Regla: Accuracy Mínimo para ML Model Activo

**Regla:** El ML Model debe mantener accuracy > 0.95 para permanecer activo.

| Ejemplo | Accuracy | Estado ML Model | Acción |
|---------|----------|-----------------|--------|
| **Accuracy excelente** | 0.98 | Activo | ✅ Operación normal |
| **Accuracy bueno** | 0.96 | Activo | ✅ Operación normal |
| **Accuracy límite** | 0.95 | Activo | ✅ Operación normal |
| **Accuracy bajo (alerta)** | 0.92 | Activo | ⚠️ Ajustar thresholds |
| **Accuracy crítico** | 0.85 | Activo | ⚠️ Notificar ML Engineer |
| **Accuracy muy crítico** | 0.78 | Desactivado | ❌ Fallback a reglas heurísticas |

**Preguntas abiertas:**
- ¿Se puede configurar el threshold de accuracy? → Sí, por ML Engineer
- ¿Quién aprueba la reactivación? → Ethics Board

---

### 11.9. Regla: Supervisión Ética por Ethics Board

**Regla:** El ML Model debe ser auditado por Ethics Board cada 6 meses y aprobado antes de su activación.

| Ejemplo | Auditoría | Aprobación | Resultado |
|---------|-----------|------------|-----------|
| **Nueva versión de modelo** | Requerida | Requerida | ✅ Despliegue tras aprobación |
| **Auditoría semestral** | Requerida | No requerida | ✅ Continúa si pasa |
| **Fairness test falla** | Requerida | Rechazada | ❌ Modelo bloqueado |
| **Transparencia incompleta** | Requerida | Rechazada | ❌ Modelo bloqueado |
| **Accountability no identificada** | Requerida | Rechazada | ❌ Modelo bloqueado |
| **Todo cumple** | Requerida | Aprobada | ✅ Modelo activo |

**Preguntas abiertas:**
- ¿Qué pasa si Ethics Board no responde en 30 días? → Escalado automático
- ¿Se puede apelar una decisión del Ethics Board? → Sí, con nuevo comité

---

### 11.10. Regla: Audit Trail Inmutable con PQC + LTV

**Regla:** Todas las decisiones de detección y resolución deben registrarse en audit trail inmutable con firmas PQC + LTV.

| Ejemplo | Decisión | Audit Trail | Resultado |
|---------|----------|-------------|-----------|
| **Detección de duplicado** | Exacto/Probable | ✅ Registrado con PQC | ✅ Inmutable |
| **Decisión ML** | Score + explicación | ✅ Registrado con PQC | ✅ Inmutable |
| **Decisión humana** | Merge/Desambiguación + justificación | ✅ Registrado con PQC | ✅ Inmutable |
| **Merge ejecutado** | Datos fusionados | ✅ Registrado con PQC | ✅ Inmutable |
| **Feedback al ML** | Corrección de revisor | ✅ Registrado con PQC | ✅ Inmutable |
| **Ajuste de thresholds** | Nuevos valores | ✅ Registrado con PQC | ✅ Inmutable |
| **Desactivación de ML** | Razón + accuracy | ✅ Registrado con PQC | ✅ Inmutable |
| **Auditoría ética** | Reporte completo | ✅ Registrado con PQC | ✅ Inmutable |

**Preguntas abiertas:**
- ¿Se puede modificar el audit trail? → No, solo agregar nuevas entradas
- ¿Cuánto tiempo se preserva? → 20 años mínimo (LTV)

---

## 12. Impact Mapping

### 12.1. Impact Map del UC05

```plantuml
@startuml UC05_Impact_Mapping
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Impact Mapping — UC05: Detectar y Resolver Duplicados (疾風)

rectangle "🎯 Why: Objetivo de Negocio" as Why {
    rectangle "Mantener integridad de identidad equina\ndetectando y resolviendo duplicados\npara garantizar trazabilidad legal completa" as Goal
}

rectangle "👥 Who: Actores" as Who {
    rectangle "Revisores de Duplicados" as Revisores
    rectangle "Coordinadores de Santuario" as Coordinadores
    rectangle "ML Engineers" as MLEngineers
    rectangle "Ethics Board" as EthicsBoard
    rectangle "SENASA\n(regulador)" as SENASA
    rectangle "Stud Books\n(regulador)" as StudBooks
    rectangle "FEI\n(regulador)" as FEI
    rectangle "Auditores\n(compliance)" as Auditores
}

rectangle "💡 How: Impactos en Comportamiento" as How {
    rectangle "Detectar duplicados exactos" as Impact1
    rectangle "Detectar duplicados probables" as Impact2
    rectangle "Revisar duplicados manualmente" as Impact3
    rectangle "Resolver duplicados (merge/desambiguación)" as Impact4
    rectangle "Mejorar ML Model continuamente" as Impact5
    rectangle "Asegurar fairness del ML" as Impact6
    rectangle "Mantener audit trail inmutable" as Impact7
    rectangle "Notificar a stakeholders" as Impact8
    rectangle "Integrar con otros UCs" as Impact9
}

rectangle "📦 What: Entregables" as What {
    rectangle "UC05: Detectar y Resolver Duplicados" as UC05
    rectangle "DuplicateDetectionCoordinator" as DupDetCoord
    rectangle "MLInferenceService" as MLInf
    rectangle "RevisionQueueManager" as RevQM
    rectangle "RevisionCoordinator" as RevCoord
    rectangle "MergeCoordinator" as MergeCoord
    rectangle "DesambiguacionCoordinator" as DesambCoord
    rectangle "FeedbackProcessor" as FeedProc
    rectangle "MLTrainingService" as MLTrain
    rectangle "MLMetricsMonitor" as MLMetricsMon
    rectangle "EthicsAuditor" as EthicsAud
    rectangle "AuditTrailManager" as AuditMgr
    rectangle "ThresholdManager" as ThreshMgr
    rectangle "CircuitBreakerML" as CBML
    rectangle "HeuristicRulesService" as HeurSvc
    rectangle "StakeholderNotifier" as StakeNotif
}

Goal --> Revisores
Goal --> Coordinadores
Goal --> MLEngineers
Goal --> EthicsBoard
Goal --> SENASA
Goal --> StudBooks
Goal --> FEI
Goal --> Auditores

Revisores --> Impact3
Revisores --> Impact4
Coordinadores --> Impact1
Coordinadores --> Impact2
Coordinadores --> Impact8
MLEngineers --> Impact5
MLEngineers --> Impact6
EthicsBoard --> Impact6
EthicsBoard --> Impact7
SENASA --> Impact9
StudBooks --> Impact9
FEI --> Impact9
Auditores --> Impact7

Impact1 --> DupDetCoord
Impact2 --> DupDetCoord
Impact3 --> RevQM
Impact3 --> RevCoord
Impact4 --> MergeCoord
Impact4 --> DesambCoord
Impact5 --> FeedProc
Impact5 --> MLTrain
Impact6 --> MLMetricsMon
Impact6 --> EthicsAud
Impact7 --> AuditMgr
Impact8 --> StakeNotif
Impact9 --> UC05

DupDetCoord --> UC05
MLInf --> UC05
RevQM --> UC05
RevCoord --> UC05
MergeCoord --> UC05
DesambCoord --> UC05
FeedProc --> UC05
MLTrain --> UC05
MLMetricsMon --> UC05
EthicsAud --> UC05
AuditMgr --> UC05
ThreshMgr --> UC05
CBML --> UC05
HeurSvc --> UC05
StakeNotif --> UC05

MLInf --> MLTrain : "feedback"
MLMetricsMon --> ThreshMgr : "adjust"
MLMetricsMon --> CBML : "monitor"
CBML --> HeurSvc : "fallback"

note right of Goal
  **Métricas:**
  - 500,000 detecciones/año en Fase 1
  - 95% accuracy del ML Model
  - 100% revisión humana de probables
  - 0 duplicados exactos no detectados
  - 100% audit trail inmutable
  - 100% fairness testing
  - 100% ethics oversight
end note

@enduml
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Mantener integridad de identidad** | Coordinador | Detectar duplicados exactos | DuplicateDetectionCoordinator + MLInferenceService | 100% detección exacta |
| **Detectar duplicados probables** | Coordinador | Detectar duplicados probables | DuplicateDetectionCoordinator + MLInferenceService | 95% detección probable |
| **Revisar manualmente** | Revisor | Revisar duplicados probables | RevisionQueueManager + RevisionCoordinator | 100% revisión humana |
| **Resolver duplicados** | Revisor | Merge o desambiguación | MergeCoordinator + DesambiguacionCoordinator | 100% resolución |
| **Mejorar ML continuamente** | ML Engineer | Feedback loop | FeedbackProcessor + MLTrainingService | Accuracy > 0.95 |
| **Asegurar fairness** | Ethics Board | Auditoría ética | EthicsAuditor + MLMetricsMonitor | Fairness > 0.90 |
| **Mantener audit trail** | Auditor | Registro inmutable | AuditTrailManager + KIZUSHI | 100% inmutable |
| **Notificar stakeholders** | Coordinador/Revisor | Notificaciones | StakeholderNotifier + NOTIFY | 100% notificaciones |
| **Integrar con otros UCs** | Todos | Integración bidireccional | UMA-01/02/03/04 integration | 100% integración |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```plantuml
@startuml UC05_DFD_Level0
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Flow Diagram Level 0 — UC05 (疾風)

entity "Revisor" as Revisor
entity "Coordinador" as Coord
entity "ML Engineer" as MLEngineer
entity "Ethics Board" as Ethics

process "HAYATE\nUMA + ML Services + Ethics Oversight" as HAYATE

entity "SENASA" as SENASA
entity "Stud Books" as StudBook
entity "FEI" as FEI
entity "UMA-01/02/03/04" as UMA_Others

Revisor --> HAYATE : "Decisiones de revisión\nJustificaciones\nFeedback"
Coord --> HAYATE : "Datos de gestión\nSolicitudes de detección"
MLEngineer --> HAYATE : "Ajustes de thresholds\nFeedback de entrenamiento"
Ethics --> HAYATE : "Aprobaciones éticas\nAuditorías"

HAYATE --> Revisor : "Duplicados para revisar\nResultados de resolución"
HAYATE --> Coord : "Notificaciones de detección\nResultados de bloqueo"
HAYATE --> MLEngineer : "Métricas de ML\nAlertas de accuracy"
HAYATE --> Ethics : "Reportes de auditoría\nSolicitudes de aprobación"

HAYATE --> SENASA : "Validar microchip\nNotificar cambios"
SENASA --> HAYATE : "Resultado validación\nConfirmación notificación"

HAYATE --> StudBook : "Validar UELN\nNotificar cambios"
StudBook --> HAYATE : "Resultado validación\nConfirmación notificación"

HAYATE --> FEI : "Validar registro FEI\nNotificar cambios"
FEI --> HAYATE : "Resultado validación\nConfirmación notificación"

HAYATE --> UMA_Others : "Bloqueos/Permisos de vinculación\nNotificaciones de merge"
UMA_Others --> HAYATE : "Solicitudes de detección\nConfirmaciones"

@enduml
```

### 13.2. DFD Level 1 (Detailed)

```plantuml
@startuml UC05_DFD_Level1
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

title Data Flow Diagram Level 1 - UC05

rectangle "Revisor" as Revisor <<Entity>>
rectangle "Coordinador" as Coord <<Entity>>
rectangle "ML Engineer" as MLEngineer <<Entity>>
rectangle "Ethics Board" as Ethics <<Entity>>

rectangle "1.0\nValidar Autenticación" as P1 <<Process>>
rectangle "2.0\nValidar Permisos" as P2 <<Process>>
rectangle "3.0\nValidar Propietario" as P3 <<Process>>
rectangle "4.0\nValidar Equino" as P4 <<Process>>
rectangle "5.0\nVerificar Circuit Breaker" as P5 <<Process>>
rectangle "6.0\nExtraer Features" as P6 <<Process>>
rectangle "7.0\nBuscar Similares" as P7 <<Process>>
rectangle "8.0\nCalcular Similitud ML" as P8 <<Process>>
rectangle "9.0\nCalcular Score" as P9 <<Process>>
rectangle "10.0\nClasificar Duplicado" as P10 <<Process>>
rectangle "11.0\nBloquear/Flaggear" as P11 <<Process>>
rectangle "12.0\nAsignar Revisor" as P12 <<Process>>
rectangle "13.0\nRevisar Manualmente" as P13 <<Process>>
rectangle "14.0\nResolver (Merge/Desambiguar)" as P14 <<Process>>
rectangle "15.0\nEnviar Feedback ML" as P15 <<Process>>
rectangle "16.0\nPersistir Datos" as P16 <<Process>>
rectangle "17.0\nEmitir Eventos" as P17 <<Process>>
rectangle "18.0\nSellar Criptográficamente" as P18 <<Process>>
rectangle "19.0\nNotificar Stakeholders" as P19 <<Process>>
rectangle "20.0\nAjustar Thresholds" as P20 <<Process>>
rectangle "21.0\nAuditar Éticamente" as P21 <<Process>>

rectangle "D1:\nPostgreSQL" as D1 <<DataStore>>
rectangle "D2:\nRedis Cache" as D2 <<DataStore>>
rectangle "D3:\nKafka" as D3 <<DataStore>>
rectangle "D4:\nS3 WORM" as D4 <<DataStore>>
rectangle "D5:\nKIZUSHI" as D5 <<DataStore>>
rectangle "D6:\nML Model Registry" as D6 <<DataStore>>
rectangle "D7:\nTraining Dataset" as D7 <<DataStore>>

rectangle "SENASA" as SENASA <<Entity>>
rectangle "Stud Book" as StudBook <<Entity>>
rectangle "FEI" as FEI <<Entity>>
rectangle "ML Model Service" as MLService <<Entity>>
rectangle "GPU Cluster" as GPU <<Entity>>
rectangle "Ethics Board API" as EthicsAPI <<Entity>>
rectangle "UMA-01/02/03/04" as UMA_Others <<Entity>>

Coord --> P1 : "Token JWT"
Revisor --> P1 : "Token JWT"
MLEngineer --> P1 : "Token JWT"
Ethics --> P1 : "Token JWT"

P1 --> D2 : "Cache lookup"
D2 --> P1 : "Claims (cache hit)"
P1 --> P2 : "Claims válidos"

P2 --> P3 : "Permisos OK"
P3 --> P4 : "Propietario válido"
P4 --> P5 : "Equino válido"
P5 --> P6 : "Circuit breaker OK"

P6 --> SENASA : "Validate microchip"
SENASA --> P6 : "Validation result"
P6 --> StudBook : "Validate UELN"
StudBook --> P6 : "Validation result"
P6 --> FEI : "Validate FEI registry"
FEI --> P6 : "Validation result"

P6 --> P7 : "Features extraídas"
P7 --> D1 : "Buscar similares"
D1 --> P7 : "Candidatos"
P7 --> P8 : "Candidatos + features"

P8 --> MLService : "Inference request"
MLService --> GPU : "Compute"
GPU --> MLService : "Score"
MLService --> P8 : "ScoreSimilitud"

P8 --> P9 : "Score consolidado"
P9 --> P10 : "Score final"

P10 --> D2 : "Load thresholds"
D2 --> P10 : "Thresholds"
P10 --> P11 : "Clasificación"

P11 --> UMA_Others : "Bloquear/Permitir"
UMA_Others --> P11 : "Confirmación"

P11 --> P12 : "Duplicado probable"
P12 --> D1 : "Asignar revisor"
D1 --> P12 : "Revisor asignado"
P12 --> P13 : "Notificar revisor"

Revisor --> P13 : "Decisión + justificación"
P13 --> P14 : "Decisión"

P14 --> D1 : "Persistir merge/desambiguación"
D1 --> P14 : "Confirmación"

P14 --> P15 : "Feedback"
P15 --> D7 : "Update training dataset"
D7 --> P15 : "Confirmación"
P15 --> D6 : "Retraining trigger"
D6 --> P15 : "Confirmación"

P14 --> P16 : "Datos persistidos"
P16 --> D1 : "INSERT/UPDATE"
D1 --> P16 : "Confirmación"

P16 --> P17 : "Emitir eventos"
P17 --> D3 : "Publish events"
D3 --> P17 : "Ack"

P17 --> P18 : "Eventos"
P18 --> D5 : "Sellar con PQC + LTV"
D5 --> P18 : "ltv_archive_ref"
P18 --> D4 : "Store in WORM"
D4 --> P18 : "Confirmación"

P18 --> P19 : "Eventos sellados"
P19 --> SENASA : "Notify changes"
P19 --> StudBook : "Notify changes"
P19 --> FEI : "Notify changes"
P19 --> UMA_Others : "Notify merge/blocking"
SENASA --> P19 : "Confirmación"
StudBook --> P19 : "Confirmación"
FEI --> P19 : "Confirmación"
UMA_Others --> P19 : "Confirmación"

P20 --> D2 : "Adjust thresholds"
D2 --> P20 : "Confirmación"
MLEngineer --> P20 : "Manual adjustment"

P21 --> D6 : "Audit ML Model"
D6 --> P21 : "Model data"
P21 --> D7 : "Audit metrics"
D7 --> P21 : "Metrics data"
P21 --> EthicsAPI : "Submit audit report"
EthicsAPI --> P21 : "Approval result"
Ethics --> P21 : "Audit request"

P19 --> Revisor : "Confirmación"
P19 --> Coord : "Notificación"
P19 --> MLEngineer : "Alerta"
P19 --> Ethics : "Reporte"

@enduml

```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen | Sensibilidad |
|-------|--------|---------|-------|------------|---------|--------------|
| **F01** | Revisor/Coordinador/ML Engineer/Ethics | HAYATE | Datos de gestión, decisiones, justificaciones | Por gestión | ~1KB | 🟠 Restringido |
| **F02** | HAYATE | SENASA | Validación microchip | Por detección | ~1KB | 🟠 Restringido |
| **F03** | HAYATE | Stud Book | Validación UELN | Por detección | ~1KB | 🟢 Público |
| **F04** | HAYATE | FEI | Validación registro FEI | Por detección | ~1KB | 🟢 Público |
| **F05** | HAYATE | ML Model Service | Features para inference | Por detección | ~5KB | 🔴 Crítico |
| **F06** | ML Model Service | HAYATE | Score de similitud | Por detección | ~100B | 🟠 Restringido |
| **F07** | HAYATE | PostgreSQL | Detecciones, cola, revisiones, merges, ML models, ML metrics | Por gestión | ~10KB | 🟠 Restringido |
| **F08** | HAYATE | Kafka | Eventos de dominio | Por gestión | ~3KB | 🟠 Restringido |
| **F09** | HAYATE | KIZUSHI | Sellado de eventos | Por gestión | ~10KB | 🔴 Crítico |
| **F10** | KIZUSHI | S3 WORM | LTV Archive + documentos | Por gestión | ~50KB | 🔴 Crítico |
| **F11** | HAYATE | UMA-01/02/03/04 | Bloqueos/permisos de vinculación | Por detección | ~500B | 🟠 Restringido |
| **F12** | Revisor | HAYATE | Feedback al ML Model | Por resolución | ~2KB | 🟠 Restringido |
| **F13** | HAYATE | Training Dataset | Actualización de dataset | Por feedback | ~5KB | 🔴 Crítico |
| **F14** | HAYATE | Ethics Board API | Reporte de auditoría | Por auditoría | ~20KB | 🔴 Crítico |
| **F15** | HAYATE | NOTIFY | Notificaciones a stakeholders | Por gestión | ~500B | 🟡 Confidencial |

### 13.4. Consideraciones de Privacidad en Flujos de Datos

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **F01** | Datos del revisor, decisiones, justificaciones | 🟠 Restringido | Encryption in transit, access control |
| **F02** | Microchip | 🟠 Restringido | Hash in logs, minimal disclosure |
| **F03** | UELN | 🟢 Público | Public data, no special controls |
| **F04** | Registro FEI | 🟢 Público | Public data, no special controls |
| **F05** | Features ML | 🔴 Crítico | ZKP, encryption at rest |
| **F06** | Score de similitud | 🟠 Restringido | Hash in logs |
| **F07** | Todos los datos de gestión | 🟠 Restringido | Encryption at rest, RLS, access control |
| **F08** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **F09** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **F10** | LTV Archive | 🔴 Crítico | PQC signatures, WORM storage |
| **F11** | Bloqueos/permisos | 🟠 Restringido | Encryption, minimal disclosure |
| **F12** | Feedback de revisores | 🟠 Restringido | Encryption at rest |
| **F13** | Training dataset | 🔴 Crítico | ZKP, encryption at rest |
| **F14** | Reporte de auditoría | 🔴 Crítico | Access control, audit trail |
| **F15** | Notificaciones | 🟡 Confidencial | Encryption, minimal disclosure |

---

## 14. Matriz de Artefactos vs. Requisitos

### 14.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | REs Cubiertos | % Cobertura Total |
|-----------|---------------|----------------|---------------|-------------------|
| **C4 Context** | RF-001 a RF-077 | RNF-013 a RNF-034 | RE-001 a RE-020 | 100% |
| **C4 Containers** | RF-001 a RF-077 | RNF-001 a RNF-034 | RE-001 a RE-020 | 100% |
| **C4 Components** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | 100% |
| **C4 Code** | RF-001 a RF-077 | RNF-067 a RNF-075 | RE-001 a RE-020 | 100% |
| **Event Storming** | RF-001 a RF-077 | RNF-018, RNF-019, RNF-051 | RE-001 a RE-020 | 100% |
| **User Journey (Revisor)** | RF-019 a RF-026 | RNF-057 a RNF-066 | RE-006, RE-007 | 40% |
| **User Journey (Coordinador)** | RF-001 a RF-006, RF-054 a RF-059 | RNF-001 a RNF-003, RNF-019 | — | 30% |
| **User Journey (ML Engineer)** | RF-010 a RF-018 | RNF-021 a RNF-028 | RE-001 a RE-020 | 50% |
| **Domain Storytelling** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | 100% |
| **Example Mapping** | RF-001 a RF-026, RF-015 a RF-018, RF-036 a RF-042 | RNF-001, RNF-008, RNF-021 a RNF-028, RNF-041, RNF-047 a RNF-056 | RE-001 a RE-020 | 70% |
| **Impact Mapping** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | 100% |
| **Data Flow** | RF-001 a RF-077 | RNF-030 a RNF-046 | RE-004, RE-009 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | ML Engineer | Ethics Board | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:-----------:|:------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ✅ | ⚠️ | ⚠️ | ❌ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey (Revisor)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ⚠️ |
| **User Journey (Coordinador)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ⚠️ |
| **User Journey (ML Engineer)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ✅ | ⚠️ | ❌ | ❌ | ⚠️ |
| **Domain Storytelling** | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ |
| **Example Mapping** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Impact Mapping** | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ✅ | ⚠️ | ✅ | ⚠️ | ✅ | ✅ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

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

| Artefacto | RFs | RNFs | REs | Reglas | APIs | Eventos | Tests |
|-----------|-----|------|-----|--------|------|---------|-------|
| **C4 Context** | RF-001 a RF-077 | RNF-013 a RNF-034 | RE-001 a RE-020 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-077 | RNF-001 a RNF-034 | RE-001 a RE-020 | — | — | — | — |
| **C4 Components** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | — | — | — | — |
| **C4 Code** | RF-001 a RF-077 | RNF-067 a RNF-075 | RE-001 a RE-020 | — | — | — | — |
| **Event Storming** | RF-001 a RF-077 | RNF-018, RNF-019, RNF-051 | RE-001 a RE-020 | BR-UMA-053 a BR-UMA-100 | — | 10 eventos | UMA-05-T-I-* |
| **User Journey (Revisor)** | RF-019 a RF-026 | RNF-057 a RNF-066 | RE-006, RE-007 | BR-UMA-066 a BR-073 | POST /v1/duplicados/detecciones/{id}/resolver | — | UMA-05-T-E-02 |
| **User Journey (Coordinador)** | RF-001 a RF-006, RF-054 a RF-059 | RNF-001 a RNF-003, RNF-019 | — | BR-UMA-053 a BR-056, BR-089 a BR-093 | POST /v1/duplicados/detectar | — | UMA-05-T-E-01 |
| **User Journey (ML Engineer)** | RF-010 a RF-018 | RNF-021 a RNF-028 | RE-001 a RE-020 | BR-UMA-060 a BR-065 | PUT /v1/duplicados/config/thresholds | ThresholdAjustado, MLModelDesactivado | UMA-05-T-E-03 |
| **Domain Storytelling** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | BR-UMA-053 a BR-UMA-100 | POST/GET/PATCH/DELETE /v1/duplicados/* | Todos | UMA-05-T-* |
| **Example Mapping** | RF-001 a RF-026, RF-015 a RF-018, RF-036 a RF-042 | RNF-001, RNF-008, RNF-021 a RNF-028, RNF-041, RNF-047 a RNF-056 | RE-001 a RE-020 | BR-UMA-053 a BR-088 | POST/GET/PATCH/DELETE /v1/duplicados/* | — | UMA-05-T-U-* |
| **Impact Mapping** | RF-001 a RF-077 | RNF-001 a RNF-087 | RE-001 a RE-020 | — | POST/GET/PATCH/DELETE /v1/duplicados/* | Todos | — |
| **Data Flow** | RF-001 a RF-077 | RNF-030 a RNF-046 | RE-004, RE-009 | — | POST/GET/PATCH/DELETE /v1/duplicados/* | Todos | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-UC05-001: C4 Model con ML Services y Ethics Oversight como Contenedores Separados

- **Estado**: ✅ Accepted
- **Contexto:** Los ML Services y Ethics Oversight son componentes críticos que merecen visibilidad propia en la arquitectura.
- **Decisión**: Modelar ML Services y Ethics Oversight como contenedores separados en C4 Level 2, con sus propios componentes específicos.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades ML y éticas
  - ✅ Fácil evolución independiente de cada servicio
  - ✅ Mejor comunicación con stakeholders
  - ⚠️ Requiere mantener sincronización entre contenedores
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Necesita documentación de interfaces ML y éticas

### 16.2. ADR-MA-UC05-002: Event Storming con Focus en ML Lifecycle y Ética

- **Estado**: ✅ Accepted
- **Contexto:** UC05 implica un ciclo de vida completo de ML (detección, inference, feedback, retraining) con supervisión ética.
- **Decisión**: Incluir eventos de ML lifecycle (MLModelDesactivado, ThresholdAjustado, FeedbackProcesado, MLModelRetrenado, EthicsAuditCompletado) como parte central del Event Storming.
- **Consecuencias**:
  - ✅ Visibilidad completa del ML lifecycle
  - ✅ Identificación temprana de puntos de fallo ético
  - ✅ Mejor diseño de feedback loop
  - ⚠️ Event Storming más complejo
  - ⚠️ Requiere expertise en ML y ética
  - ⚠️ Necesita validación con Ethics Board

### 16.3. ADR-MA-UC05-003: User Journey Maps con 3 Personas Distintas

- **Estado**: ✅ Accepted
- **Contexto:** Revisor, Coordinador y ML Engineer tienen necesidades y contextos muy diferentes para detectar y resolver duplicados.
- **Decisión**: Crear 3 User Journey Maps separados, uno por cada persona, con énfasis en sus pain points específicos.
- **Consecuencias**:
  - ✅ UX optimizada para cada persona
  - ✅ Identificación de pain points específicos
  - ✅ Mejor empatía con usuarios
  - ⚠️ Requiere 3x effort de research
  - ⚠️ Posible inconsistencia entre journeys
  - ⚠️ Necesita validación con usuarios reales de cada tipo

### 16.4. ADR-MA-UC05-004: Domain Storytelling con Focus en Ética y ML

- **Estado**: ✅ Accepted
- **Contexto:** UC05 maneja decisiones ML con implicaciones éticas que requieren supervisión del Ethics Board.
- **Decisión**: Incluir consideraciones éticas explícitas en cada historia de dominio, con énfasis en fairness, transparencia, accountability y supervisión humana.
- **Consecuencias**:
  - ✅ Ética integrada desde el diseño
  - ✅ Cumplimiento de IEEE 7010, NIST AI RMF, GDPR Art. 22
  - ✅ Mejor comunicación con Ethics Board
  - ⚠️ Historias más largas y complejas
  - ⚠️ Requiere expertise en ética de IA
  - ⚠️ Necesita validación con Ethics Board

### 16.5. ADR-MA-UC05-005: Example Mapping con Reglas ML y Éticas Específicas

- **Estado**: ✅ Accepted
- **Contexto:** UC05 tiene reglas de negocio únicas (score de similitud, dos niveles de detección, revisión humana obligatoria, merge atómico, feedback loop, thresholds configurables, circuit breakers, accuracy mínimo, supervisión ética, audit trail inmutable) que no existen en otros UCs.
- **Decisión**: Crear examples específicos para cada regla ML y ética única de UC05, con énfasis en edge cases de compliance.
- **Consecuencias**:
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD específicos de UC05
  - ✅ Detección temprana de ambigüedades regulatorias/éticas
  - ⚠️ Requiere tiempo de workshop con ML Engineers y Ethics Board
  - ⚠️ Puede generar muchos examples
  - ⚠️ Necesita mantenimiento con cambios regulatorios/éticos

### 16.6. ADR-MA-UC05-006: Impact Mapping con Métricas ML y Éticas

- **Estado**: ✅ Accepted
- **Contexto:** UC05 tiene objetivos de ML y ética explícitos (95% accuracy del ML, 100% revisión humana de probables, 0 duplicados exactos no detectados, 100% audit trail inmutable, 90% fairness) que deben medirse.
- **Decisión**: Incluir métricas de ML y ética en el Impact Mapping, junto con métricas de negocio tradicionales.
- **Consecuencias**:
  - ✅ Alineación clara con objetivos de ML y ética
  - ✅ Métricas de éxito de ML y ética definidas
  - ✅ Priorización basada en impacto regulatorio/ético
  - ⚠️ Requiere participación de ML Engineers y Ethics Board
  - ⚠️ Puede cambiar con cambios regulatorios/éticos
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-UC05-007: Data Flow Diagram con Clasificación de Sensibilidad ML

- **Estado**: ✅ Accepted
- **Contexto:** UC05 maneja datos con diferentes niveles de sensibilidad ML (features = 🔴 Crítico, score = 🟠 Restringido, training dataset = 🔴 Crítico, feedback = 🟠 Restringido, audit trail = 🔴 Crítico).
- **Decisión**: Incluir clasificación de sensibilidad ML en cada flujo de datos del DFD, con controles específicos por nivel.
- **Consecuencias**:
  - ✅ Visibilidad de flujos de datos ML
  - ✅ Identificación de puntos de control de compliance ML
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios regulatorios
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con ML Engineers y DPO

### 16.8. ADR-MA-UC05-008: Circuit Breakers Explícitos en C4 Components

- **Estado**: ✅ Accepted
- **Contexto:** Los ML Model Service y GPU Cluster pueden fallar o tener latencia alta, requiriendo circuit breakers.
- **Decisión**: Modelar circuit breakers explícitos en MLInferenceService en C4 Level 3, con fallback a HeuristicRulesService.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de ML
  - ✅ Gestión no bloqueada
  - ✅ Mejor experiencia de usuario
  - ⚠️ Complejidad adicional de implementación
  - ⚠️ Requiere monitoring de circuit breakers
  - ⚠️ Necesita job de reconciliación

### 16.9. ADR-MA-UC05-009: Feedback Loop como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** El feedback de revisores debe alimentar el entrenamiento del ML Model para mejora continua.
- **Decisión**: Modelar FeedbackProcessor y MLTrainingService como componentes dedicados con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de feedback
  - ✅ Fácil evolución independiente del feedback loop
  - ✅ Mejor monitoring de calidad del ML
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con ML Model
  - ⚠️ Necesita alertas para fallos de feedback

### 16.10. ADR-MA-UC05-010: Ethics Oversight como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** La supervisión ética del ML Model requiere auditoría periódica por Ethics Board.
- **Decisión**: Modelar EthicsAuditor y Ethics Board API como componentes dedicados con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades éticas
  - ✅ Fácil evolución independiente de la supervisión ética
  - ✅ Mejor compliance con IEEE 7010, NIST AI RMF, GDPR Art. 22
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de coordinación con Ethics Board
  - ⚠️ Necesita alertas para fallos de auditoría

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-MA-UC05-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Living documentation + CI/CD validation | Tech Lead |
| **RISK-MA-UC05-002** | Event Storming sin participación de ML Engineers y Ethics Board | 3 | 4 | 12 | Workshop obligatorio con ML + Ethics + domain experts | Product Owner |
| **RISK-MA-UC05-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research con revisores/coordinadores/ML Engineers + usability testing | UX Designer |
| **RISK-MA-UC05-004** | Example Mapping genera demasiados examples para reglas ML/éticas | 3 | 2 | 6 | Priorización de examples críticos + review con ML Engineers y Ethics Board | QA Lead |
| **RISK-MA-UC05-005** | Impact Mapping no incluye métricas ML/éticas | 2 | 4 | 8 | Incluir ML Engineers y Ethics Board en workshop de Impact Mapping | Product Owner |
| **RISK-MA-UC05-006** | Data Flow no considera flujos ML/éticos | 3 | 4 | 12 | Incluir ML Services y Ethics Oversight en DFD + validación con ML Engineers y Ethics Board | Security Engineer |
| **RISK-MA-UC05-007** | C4 Model no refleja complejidad de ML Services y Ethics Oversight | 2 | 3 | 6 | Documentar ML Services y Ethics Oversight en C4 Components + validation con architects | Architect |
| **RISK-MA-UC05-008** | Domain Storytelling no cubre casos de feedback loop y ética | 2 | 4 | 8 | Incluir historias específicas de feedback loop y ética + validation con ML Engineers y Ethics Board | Business Analyst |
| **RISK-MA-UC05-009** | ML Model Service APIs cambian sin aviso | 3 | 4 | 12 | Versioned integration + monitoring + fallback graceful | ML Engineer |
| **RISK-MA-UC05-010** | Ethics Board requirements cambian frecuentemente | 3 | 3 | 9 | Regulatory monitoring + flexible architecture | Ethics Lead |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | Requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-05) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | Flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-05) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-05) | Máquina de estados |
| `06_Robustness_Diagram.md` (UMA-05) | Componentes BCE |
| `07_Sequence_Diagram.md` (UMA-05) | Interacciones |
| `08_Final_Class_Design.md` (UMA-05) | Diseño de clases |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Tests basados en ejemplos |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Product_Vision.md` | Objetivos de negocio para Impact Mapping |
| `Stakeholder_Map.md` | Actores para User Journey |
| `09_Cryptographic_Standards.md` | PQC + LTV en Event Storming |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` | Privacidad en Data Flow |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, FEI, GDPR Art. 22) |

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
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22 | Automated decisions |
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
| **ML Testing** | TensorFlow, PyTorch | Fairness testing |
| **Ethics Auditing** | Custom tools | Ethics Board review |
| **Regulatory Compliance** | Custom scripts, Legal review | Validación de compliance |

---

## 19. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, 3 User Journey Maps (Revisor, Coordinador, ML Engineer), 6 Domain Stories, 10 Example Mappings, Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 10 ADRs y 10 riesgos |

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
- **Anexo O:** IEEE 7010 Standard (https://standards.ieee.org/standard/7010-2021.html)
- **Anexo P:** NIST AI RMF (https://www.nist.gov/artificial-intelligence-risk-management-framework)
- **Anexo Q:** GDPR Art. 22 - Automated Decision-Making (https://gdpr.eu/article-22)
- **Anexo R:** ISO 11784/11785 - Microchips de Animales
- **Anexo S:** UELN Standard (WAHO)
- **Anexo T:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo U:** FEI Regulations
- **Anexo V:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo W:** GDPR - Protección de Datos
- **Anexo X:** ML Model Card Template
- **Anexo Y:** Fairness Testing Protocol
- **Anexo Z:** Ethics Board Review Checklist
- **Anexo AA:** Feedback Loop Design
- **Anexo AB:** Circuit Breaker Configuration Guide

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio, ML, ética y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-05. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Domain Architects, ML Engineers, Ethics Board, Legal Counsel, Compliance Officers y DPOs.</i>
</div>