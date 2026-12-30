# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, UX Designers, Business Analysts, Domain Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping, Mermaid 11.x, ISO/IEC/IEEE 29148, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
> **Mermaid Version:** 11.x (flowchart, classDiagram, stateDiagram-v2, erDiagram nativos)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC10](#8-event-storming-del-uc10)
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

Este documento **Modern Artifacts** complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-10: Actualizar Atributos con Versionado**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema, con énfasis en las particularidades únicas de este UC:

- **Versionado temporal explícito** con `valid_from` y `valid_to`.
- **Almacenamiento Snapshot + Delta** para optimización de storage.
- **Validación multi-nivel** (rangos por especie/raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos).
- **Firma digital obligatoria** para atributos clínicos críticos.
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI.
- **Sincronización eventual** con UMA-15 (perfil), UMA-17 (pasaporte) y SENASA.
- **Detección de anomalías y tendencias** mediante ML.
- **Exportación en formatos estándar** (PDF, JSON, HL7 FHIR R4 Observation).
- **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20.

### 1.2. Propósito

1. **Visualizar arquitectura** a múltiples niveles de abstracción (C4 Model).
2. **Descubrir eventos de dominio** y flujos de negocio (Event Storming).
3. **Mapear experiencia de usuario** para 2 personas (Veterinario, Coordinador/Propietario).
4. **Contar historias de dominio** con lenguaje ubicuo (Domain Storytelling).
5. **Ejemplificar reglas de negocio** con casos concretos (Example Mapping).
6. **Alinear objetivos de negocio** con entregables (Impact Mapping).
7. **Documentar flujo de datos** con clasificación de sensibilidad (Data Flow).
8. **Facilitar comunicación** entre negocio, desarrollo, legal, compliance y ética.
9. **Servir como herramienta** de descubrimiento y validación.
10. **Complementar diagramas UML** tradicionales con perspectivas modernas.
11. **Garantizar compliance regulatorio y ético** (HL7 FHIR, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16, 20).
12. **Modelar versionado temporal** como eje central de la gestión de atributos.

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code).
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots regulatorios.
- ✅ **User Journey Map** con 2 personas (Veterinario, Coordinador/Propietario).
- ✅ **Domain Storytelling** con 6 historias de dominio específicas de UC10.
- ✅ **Example Mapping** con 10 reglas de negocio regulatorias y de privacidad.
- ✅ **Impact Mapping** con objetivos, actores, impactos y entregables.
- ✅ **Data Flow Diagram** con flujos de datos críticos incluyendo protección de justificaciones.
- ✅ **Matriz de artefactos** vs. requisitos.
- ✅ **Trazabilidad completa** hacia atrás y adelante.
- ✅ **10 ADRs** específicos de artefactos modernos.
- ✅ **15 riesgos** específicos.

### 1.4. No Alcance

- ❌ Diagramas UML tradicionales (→ documentos 02-08).
- ❌ Implementación de código (→ repositorio).
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`).
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | **Fuente**: requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-10) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-10) | **Complementa**: modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-10) | **Complementa**: máquina de estados |
| `06_Robustness_Diagram.md` (UMA-10) | **Complementa**: componentes BCE |
| `07_Sequence_Diagram.md` (UMA-10) | **Complementa**: interacciones |
| `08_Final_Class_Design.md` (UMA-10) | **Complementa**: diseño de clases |
| `12_UX_Flows_and_Wireframes.md` | **Complementa**: flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | **Complementa**: tests basados en ejemplos |
| `14_Traceability_Matrix.md` | **Complementa**: trazabilidad |

---

## 2. Metodologías y Estándares Aplicados

### 2.1. C4 Model (Simon Brown)

**Niveles de abstracción:**

| Nivel | Nombre | Audiencia | Propósito |
|-------|--------|-----------|-----------|
| **Level 1** | System Context | Todos los stakeholders | Visión general del sistema y actores externos regulatorios |
| **Level 2** | Container | Arquitectos, DevOps | Tecnologías y contenedores (incluyendo servicios de validación y jobs) |
| **Level 3** | Component | Desarrolladores | Componentes internos del UMA Engine y Version Managers |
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
| **External System** | Rosa | Sistema externo (UMA-15, UMA-17, SENASA) |
| **Hotspot** | Rojo | Problema o pregunta abierta |
| **Actor** | Stick figure | Quien ejecuta el command |

### 2.3. User Journey Mapping

**Fases:**

1. **Awareness**: Usuario toma conciencia de la necesidad de actualizar atributos.
2. **Consideration**: Usuario evalúa opciones y reúne documentación clínica.
3. **Decision**: Usuario decide usar HAYATE para gestión de atributos.
4. **Action**: Usuario ejecuta la acción (crear versión, consultar historial, exportar).
5. **Post-Action**: Usuario recibe confirmación y next steps.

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
| **External Entity** | Rectángulo | Fuente/destino externo (UMA-15, SENASA) |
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
| **MA12** | **Clinical-Aware** | Procesos clínicos modelados explícitamente | Event Storming, Domain Storytelling |
| **MA13** | **Temporal-Aware** | Versionado y consultas "as of date" modelados | C4 Components, Data Flow |
| **MA14** | **Validation-Aware** | Validaciones multi-nivel modeladas | C4 Components, Data Flow |
| **MA15** | **Privacy-Aware** | Protección de justificaciones (GDPR Art. 5, 7, 16, 20) | Data Flow, Example Mapping |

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
| **Privacy** | No considerado | GDPR Art. 5, 7, 16, 20 explícito |
| **Clinical** | No modelada | Clinical como eje central |
| **Temporal** | No modelada | Versionado temporal modelado |
| **Validation** | No modelada | Multi-nivel modelada |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Personas["Personas"]
        Vet["Veterinario<br/>Registra atributos<br/>clinicos con firma"]
        Coord["Coordinador<br/>Gestiona atributos<br/>operativos"]
        Prop["Propietario<br/>Consulta y exporta<br/>historial"]
    end

    subgraph ExternalSystems["Sistemas Externos"]
        UMA15["UMA-15<br/>Perfil Integral"]
        UMA17["UMA-17<br/>Pasaporte de Vida"]
        SENASA["SENASA<br/>Regulador"]
        HL7["HL7 FHIR<br/>Sistema Clinico"]
        UMA01["UMA-01<br/>Creacion ID"]
        UMA02["UMA-02<br/>Creacion NN"]
        UMA04["UMA-04<br/>Gestion IDs"]
        UMA06["UMA-06<br/>Registro Nacimiento"]
        UMA08["UMA-08<br/>Resena Grafica"]
        UMA09["UMA-09<br/>Gestion Nombres"]
    end

    HAYATE["HAYATE<br/>Sistema de Gestion<br/>Equina Premium<br/>Incluye motor UMA<br/>+ Validation Services<br/>+ Sync Services<br/>+ ML Detection"]

    Vet --> HAYATE
    Coord --> HAYATE
    Prop --> HAYATE

    HAYATE --> UMA15
    HAYATE --> UMA17
    HAYATE --> SENASA
    HAYATE --> HL7
    HAYATE --> UMA01
    HAYATE --> UMA02
    HAYATE --> UMA04
    HAYATE --> UMA06
    HAYATE --> UMA08
    HAYATE --> UMA09

    classDef person fill:#3498db,stroke:#2980b9,color:#fff
    classDef system fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff

    class Vet,Coord,Prop person
    class HAYATE system
    class UMA15,UMA17,SENASA,HL7,UMA01,UMA02,UMA04,UMA06,UMA08,UMA09 external
```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Veterinario** | Person | Usuario primario que registra atributos clínicos | Registrar atributos clínicos con firma digital, validar rangos y unidades, solicitar restauraciones, exportar historial clínico |
| **Coordinador** | Person | Usuario primario que gestiona atributos operativos | Gestionar atributos operativos, solicitar actualizaciones masivas, consultar historiales para decisiones operativas |
| **Propietario** | Person | Usuario primario que consulta y exporta | Consultar historial de atributos, solicitar correcciones (GDPR Art. 16), recibir alertas de tendencia, exportar historial clínico (GDPR Art. 20) |
| **UMA-15** | External System | Sistema de perfil integral | Recibir actualizaciones de atributos para mantener el perfil integral del equino |
| **UMA-17** | External System | Sistema de pasaporte de vida | Recibir actualizaciones de atributos críticos para el pasaporte |
| **SENASA** | External System | Sistema regulatorio externo | Recibir notificaciones de cambios en atributos críticos (peso, condición corporal) |
| **HL7 FHIR** | External System | Sistema clínico externo | Intercambiar datos de atributos clínicos en formato estándar |
| **UMA-01/02/04/06/08/09** | External System | UCs de creación y gestión | Proveer modelo de equino, identificadores, nacimiento, multimedia, nombres |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium con motor UMA + servicios de validación + ML detection | Gestionar atributos con versionado temporal, integridad, trazabilidad y compliance |

### 4.3. Límites del Sistema

**Incluido en HAYATE (Motor UMA + Servicios de Validación + ML Detection):**
- Versionado temporal explícito con `valid_from` y `valid_to`
- Almacenamiento Snapshot + Delta para optimización
- Validación multi-nivel (rangos, unidades UCUM, coherencia temporal, coherencia entre atributos)
- Firma digital obligatoria para atributos clínicos críticos
- Registro histórico inmutable con firmas PQC + LTV
- Sincronización eventual con UMA-15, UMA-17 y SENASA
- Detección de anomalías y tendencias mediante ML
- Exportación en formatos estándar (PDF, JSON, HL7 FHIR R4)

**Excluido de HAYATE (otros motores/sistemas):**
- Creación de equino identificado (→ **UMA-01**)
- Creación de equino NN (→ **UMA-02**)
- Gestión de identificadores (→ **UMA-04**)
- Registro de nacimiento (→ **UMA-06**)
- Gestión multimedia (→ **UMA-08**)
- Gestión de nombres (→ **UMA-09**)
- Gestión de genealogía completa (→ **UMA-11**)
- Gestión de propiedad (→ **UMA-12**)
- Gestión de ubicación (→ **UMA-13**)
- Gestión de salud (→ **UMA-14**)
- Gestión de rendimiento (→ **UMA-16**)
- Transiciones de estado vital (→ **UMA-18**)
- Legal Hold management (→ **UMA-20**)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Personas["Personas"]
        Vet["Veterinario"]
        Coord["Coordinador"]
        Prop["Propietario"]
    end

    subgraph HAYATE["Sistema HAYATE"]
        WebApp["Web Application<br/>React + TypeScript<br/>Interfaz web para gestion<br/>de atributos"]
        API["API Gateway<br/>NestJS + TypeScript<br/>REST API para gestion<br/>de atributos"]
        UMA["UMA Engine<br/>Node.js + TypeScript<br/>Motor de gestion de<br/>atributos versionados"]
        Validation["Validation Services<br/>Node.js + TypeScript<br/>Validacion multi-nivel"]
        ML["ML Detection Services<br/>Python + TensorFlow<br/>Deteccion de anomalias<br/>y tendencias"]
        Jobs["Job Services<br/>Node.js + Bull<br/>Procesamiento asincrono"]
        Reconciliation["Reconciliation Service<br/>Node.js + Cron<br/>Reconciliacion con<br/>sistemas externos"]
        SHUGO["SHUGO IAM<br/>Go + OAuth 2.0<br/>Autenticacion y<br/>autorizacion"]
        KIZUSHI["KIZUSHI<br/>Rust + gRPC<br/>Audit trail con<br/>PQC + LTV"]
        HITO["HITO<br/>Node.js + TypeScript<br/>Gestion de actores<br/>humanos"]
        NOTIFY["NOTIFY<br/>Node.js + TypeScript<br/>Notificaciones<br/>y alertas"]
        
        subgraph DataLayer["Capa de Datos"]
            PG["PostgreSQL<br/>PostgreSQL 15+<br/>BD principal con RLS<br/>+ append-only"]
            Redis["Redis<br/>Redis 7+<br/>Cache + Circuit Breakers<br/>+ Locks + Checkpoints"]
            Kafka["Apache Kafka<br/>Kafka 3.5+<br/>Event streaming"]
            S3["S3 WORM<br/>AWS S3<br/>Almacenamiento<br/>inmutable"]
        end
    end

    subgraph External["Servicios Externos"]
        UMA15["UMA-15 API"]
        UMA17["UMA-17 API"]
        SENASA["SENASA API"]
        HL7["HL7 FHIR Server"]
        UMA01["UMA-01"]
        UMA02["UMA-02"]
        UMA04["UMA-04"]
        UMA06["UMA-06"]
        UMA08["UMA-08"]
        UMA09["UMA-09"]
    end

    Vet --> WebApp
    Coord --> WebApp
    Prop --> WebApp
    WebApp --> API
    API --> UMA
    UMA --> Validation
    UMA --> ML
    UMA --> Jobs
    UMA --> Reconciliation
    UMA --> SHUGO
    UMA --> KIZUSHI
    UMA --> HITO
    UMA --> NOTIFY
    Validation --> Validation
    ML --> ML
    Jobs --> Redis
    Reconciliation --> UMA15
    Reconciliation --> UMA17
    Reconciliation --> SENASA
    UMA --> UMA15
    UMA --> UMA17
    UMA --> SENASA
    UMA --> HL7
    UMA --> UMA01
    UMA --> UMA02
    UMA --> UMA04
    UMA --> UMA06
    UMA --> UMA08
    UMA --> UMA09
    UMA --> PG
    UMA --> Redis
    UMA --> Kafka
    UMA --> S3

    classDef person fill:#3498db,stroke:#2980b9,color:#fff
    classDef container fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef database fill:#f39c12,stroke:#d35400,color:#fff
    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff

    class Vet,Coord,Prop person
    class WebApp,API,UMA,Validation,ML,Jobs,Reconciliation,SHUGO,KIZUSHI,HITO,NOTIFY container
    class PG,Redis,Kafka,S3 database
    class UMA15,UMA17,SENASA,HL7,UMA01,UMA02,UMA04,UMA06,UMA08,UMA09 external
```

### 5.2. Descripción de Contenedores

| Contenedor | Tecnología | Responsabilidad | SLA |
|------------|-----------|-----------------|-----|
| **Web Application** | React, TypeScript, Next.js | Interfaz web para gestión de atributos versionados | 99.9% uptime |
| **API Gateway** | NestJS, TypeScript, Kong | REST API para gestión de atributos | 99.99% uptime |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de gestión de atributos versionados | 99.99% uptime |
| **Validation Services** | Node.js, TypeScript | Validación multi-nivel (rangos, unidades, coherencia) | 99.9% uptime |
| **ML Detection Services** | Python, TensorFlow | Detección de anomalías y tendencias | 99.9% uptime |
| **Job Services** | Node.js, Bull | Procesamiento asíncrono con jobs | 99.9% uptime |
| **Reconciliation Service** | Node.js, Cron | Reconciliación periódica con sistemas externos | 99.9% uptime |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable, sellado criptográfico | 99.99% uptime |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos | 99.9% uptime |
| **NOTIFY** | Node.js, TypeScript | Notificaciones y alertas | 99.5% uptime |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID con RLS + append-only | 99.99% uptime |
| **Redis** | Redis 7+ | Cache, circuit breakers, distributed locks | 99.9% uptime |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de justificaciones cifradas y LTV Archives | 99.999999999% durability |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos |
|--------|---------|-----------|------------|-------|
| **Web App** | API Gateway | HTTPS | Por request | JSON |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf |
| **UMA Engine** | Validation Services | gRPC | Por atributo | Protobuf |
| **UMA Engine** | ML Detection Services | gRPC | Por cambio | Protobuf |
| **UMA Engine** | Job Services | REST | Por solicitud | JSON |
| **UMA Engine** | Reconciliation Service | REST | Cada 24h | JSON |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf |
| **UMA Engine** | HITO | HTTPS | Por request | JSON |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents |
| **Validation Services** | UCUM API | HTTPS | Por validación | JSON |
| **ML Detection Services** | ML Models | Internal | Por detección | Tensors |
| **Job Services** | Redis | Redis Protocol | Por job | Binary |
| **Reconciliation Service** | UMA-15 API | HTTPS | Cada 24h | JSON |
| **Reconciliation Service** | UMA-17 API | HTTPS | Cada 24h | JSON |
| **Reconciliation Service** | SENASA API | HTTPS | Cada 24h | JSON |
| **UMA Engine** | UMA-15 API | HTTPS | Por cambio | JSON |
| **UMA Engine** | UMA-17 API | HTTPS | Por cambio crítico | JSON |
| **UMA Engine** | SENASA API | HTTPS | Por cambio crítico | JSON |
| **UMA Engine** | HL7 FHIR Server | HTTPS | Por exportación | FHIR JSON |
| **UMA Engine** | UMA-01/02/04/06/08/09 | Event-driven | Por evento | CloudEvents |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON |
| **UMA Engine** | S3 WORM | HTTPS | Por justificación | Binary |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine + Validation Services + ML Detection + Job Services

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph UMAEngine["UMA Engine"]
        AtributoCoord["AtributoCoordinator<br/>Orquesta todas las operaciones<br/>de gestion de atributos"]
        ValAtributos["ValidadorAtributos<br/>Valida rangos, unidades,<br/>coherencia temporal"]
        GestorVer["GestorVersiones<br/>Gestiona ciclo de vida<br/>de versiones"]
        GestorSnap["GestorSnapshots<br/>Gestiona snapshots<br/>de primera version"]
        GestorDelta["GestorDeltas<br/>Gestiona deltas de<br/>versiones posteriores"]
        GestorAlert["GestorAlertas<br/>Gestiona alertas clinicas"]
        DetAnom["DetectorAnomalias<br/>Detecta cambios anomalous<br/>con ML"]
        DetTend["DetectorTendencias<br/>Detecta tendencias<br/>significativas con ML"]
        SyncUMA15["SincronizadorUMA15<br/>Sincroniza con perfil<br/>integral"]
        SyncUMA17["SincronizadorUMA17<br/>Sincroniza con pasaporte<br/>de vida"]
        NotifSENASA["NotificadorSENASA<br/>Notifica cambios criticos<br/>a SENASA"]
        AuditMgr["AuditTrailManager<br/>Gestiona audit trail"]
        EventPub["EventPublisher<br/>Publica eventos Kafka"]
        SealMgr["SealingManager<br/>Sella con PQC + LTV"]
        FirmaVal["FirmaDigitalValidator<br/>Valida firma digital<br/>del veterinario"]
        ExportHist["ExportadorHistorial<br/>Exporta en PDF, JSON,<br/>HL7 FHIR"]
        FallbackMgr["FallbackManager<br/>Gestiona fallbacks"]
        JobSched["JobScheduler<br/>Programa jobs"]
        Reconciliation["ReconciliationService<br/>Reconcilia con sistemas<br/>externos"]
        FHIRConv["FHIRConverter<br/>Convierte a HL7 FHIR<br/>R4 Observation"]
        GestorJust["GestorJustificaciones<br/>Gestiona justificaciones<br/>cifradas"]
    end

    subgraph DomainEntities["Entidades de Dominio"]
        Atributo["AtributoVersionado<br/>Aggregate Root"]
        Version["Version"]
        Snapshot["Snapshot"]
        Delta["Delta"]
        AlertaAnom["AlertaAnomalia"]
        AlertaTend["AlertaTendencia"]
    end

    AtributoCoord --> ValAtributos
    AtributoCoord --> GestorVer
    AtributoCoord --> GestorSnap
    AtributoCoord --> GestorDelta
    AtributoCoord --> GestorAlert
    AtributoCoord --> DetAnom
    AtributoCoord --> DetTend
    AtributoCoord --> SyncUMA15
    AtributoCoord --> SyncUMA17
    AtributoCoord --> NotifSENASA
    AtributoCoord --> AuditMgr
    AtributoCoord --> EventPub
    AtributoCoord --> SealMgr
    AtributoCoord --> FirmaVal
    AtributoCoord --> ExportHist
    AtributoCoord --> FallbackMgr
    AtributoCoord --> JobSched
    AtributoCoord --> Reconciliation
    AtributoCoord --> FHIRConv
    AtributoCoord --> GestorJust

    GestorVer --> GestorSnap
    GestorVer --> GestorDelta
    GestorAlert --> DetAnom
    GestorAlert --> DetTend
    SyncUMA15 --> FallbackMgr
    SyncUMA17 --> FallbackMgr
    NotifSENASA --> FallbackMgr
    FallbackMgr --> JobSched
    Reconciliation --> SyncUMA15
    Reconciliation --> SyncUMA17
    Reconciliation --> NotifSENASA
    ExportHist --> FHIRConv

    GestorVer --> Atributo
    GestorVer --> Version
    GestorSnap --> Snapshot
    GestorDelta --> Delta
    GestorAlert --> AlertaAnom
    GestorAlert --> AlertaTend

    Atributo --> Version
    Atributo --> AlertaAnom
    Atributo --> AlertaTend
    Version --> Snapshot
    Version --> Delta

    classDef coordinator fill:#e67e22,stroke:#d35400,color:#fff
    classDef validator fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef manager fill:#3498db,stroke:#2980b9,color:#fff
    classDef entity fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef aggregate fill:#e74c3c,stroke:#c0392b,color:#fff

    class AtributoCoord coordinator
    class ValAtributos,FirmaVal,GestorJust validator
    class GestorVer,GestorSnap,GestorDelta,GestorAlert,DetAnom,DetTend,SyncUMA15,SyncUMA17,NotifSENASA,AuditMgr,EventPub,SealMgr,FallbackMgr,JobSched,Reconciliation,FHIRConv manager
    class Version,Snapshot,Delta,AlertaAnom,AlertaTend entity
    class Atributo aggregate
```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA |
|------------|-----------------|--------------|-----|
| **AtributoCoordinator** | Orquestar todas las operaciones de gestión de atributos | Todos los demás componentes | < 2000ms total |
| **ValidadorAtributos** | Validar rangos, unidades UCUM, coherencia temporal y entre atributos | RangoValido, UnidadMedida, PeriodoVigencia | < 200ms |
| **GestorVersiones** | Gestionar ciclo de vida de versiones | VersionRepository, GestorSnapshots, GestorDeltas | < 300ms |
| **GestorSnapshots** | Gestionar snapshots de primera versión | SnapshotRepository | < 100ms |
| **GestorDeltas** | Gestionar deltas de versiones posteriores | DeltaRepository | < 100ms |
| **GestorAlertas** | Gestionar alertas clínicas | AlertaRepository, DetectorAnomalias, DetectorTendencias | < 200ms |
| **DetectorAnomalias** | Detectar cambios anómalos con ML | MLClient, ConfiguracionUmbrales | < 500ms |
| **DetectorTendencias** | Detectar tendencias significativas con ML | MLClient, PatronTendencia | < 500ms |
| **SincronizadorUMA15** | Sincronizar con perfil integral | UMA15Client, FallbackManager | < 500ms |
| **SincronizadorUMA17** | Sincronizar con pasaporte de vida | UMA17Client, FallbackManager | < 500ms |
| **NotificadorSENASA** | Notificar cambios críticos a SENASA | SENASAClient, FallbackManager | < 2000ms |
| **AuditTrailManager** | Gestionar audit trail inmutable | KIZUSHI | < 500ms |
| **EventPublisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms |
| **SealingManager** | Sellar eventos con PQC + LTV en KIZUSHI | KIZUSHI, S3 | < 500ms |
| **FirmaDigitalValidator** | Validar firma digital del veterinario | SHUGO IAM | < 200ms |
| **ExportadorHistorial** | Exportar historial en formatos estándar | FHIRConverter, VersionRepository | < 1000ms |
| **FallbackManager** | Gestionar fallbacks graceful | JobSchedulerService, UMA15Client, UMA17Client, SENASAClient | < 100ms |
| **JobScheduler** | Programar jobs de reintento | Redis | < 100ms |
| **ReconciliationService** | Reconciliar datos con sistemas externos | UMA15Client, UMA17Client, SENASAClient, AtributoRepository | < 5000ms |
| **FHIRConverter** | Convertir datos a formato HL7 FHIR | HL7Client | < 500ms |
| **GestorJustificaciones** | Gestionar justificaciones cifradas | KMS | < 200ms |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **AtributoVersionado** | Aggregate Root | Controlar todas las operaciones de gestión de atributos versionados | 18 invariantes |
| **Version** | Entity | Representar una versión individual de un atributo | 7 invariantes |
| **Snapshot** | Entity | Representar el snapshot completo de la primera versión | 2 invariantes |
| **Delta** | Entity | Representar el delta (cambio) desde la versión anterior | 2 invariantes |
| **AlertaAnomalia** | Entity | Representar una alerta de cambio anómalo | 3 invariantes |
| **AlertaTendencia** | Entity | Representar una alerta de tendencia significativa | 3 invariantes |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del AtributoCoordinator

```mermaid
%%{init: {'theme': 'dark'}}%%
classDiagram
    class AtributoCoordinatorService {
        -atributoRepo: AtributoVersionadoRepository
        -versionRepo: VersionRepository
        -alertaRepo: AlertaRepository
        -authVal: AuthenticationValidator
        -authzVal: AuthorizationValidator
        -valAtributos: ValidadorAtributos
        -gestorVer: GestorVersiones
        -gestorSnap: GestorSnapshots
        -gestorDelta: GestorDeltas
        -gestorAlert: GestorAlertas
        -detAnom: DetectorAnomalias
        -detTend: DetectorTendencias
        -syncUMA15: SincronizadorUMA15
        -syncUMA17: SincronizadorUMA17
        -notifSENASA: NotificadorSENASA
        -auditMgr: AuditTrailManager
        -eventPub: EventPublisher
        -sealMgr: SealingManager
        -firmaVal: FirmaDigitalValidator
        -exportHist: ExportadorHistorial
        -fallbackMgr: FallbackManager
        -jobSched: JobScheduler
        -reconciliation: ReconciliationService
        -fhirConv: FHIRConverter
        -gestorJust: GestorJustificaciones
        -uow: UnitOfWork
        +crearVersion(command, actor) Promise~Result~
        +consultarVersionActual(atributoId, actor) Promise~Result~
        +consultarHistorial(atributoId, actor) Promise~Result~
        +consultarAsOfDate(atributoId, fecha, actor) Promise~Result~
        +compararVersiones(atributoId, versionId1, versionId2, actor) Promise~Result~
        +restaurarVersion(command, actor) Promise~Result~
        +exportarHistorial(command, actor) Promise~Result~
        +actualizarMasivo(command, actor) Promise~Result~
    }

    class AtributoVersionado {
        -id: UUID
        -equinoId: UUID
        -tipoAtributo: TipoAtributoEnum
        -nombreAtributo: string
        -valorActual: ValorAtributo
        -unidadMedida: UnidadMedida
        -rangoValido: RangoValido
        -periodoVigencia: PeriodoVigencia
        -estado: EstadoAtributoEnum
        -tenantId: UUID
        -version: integer
        -versiones: Version[]
        -alertasAnomalias: AlertaAnomalia[]
        -alertasTendencias: AlertaTendencia[]
        -domainEvents: DomainEvent[]
        +load(id, repo) Promise~Result~
        +crearVersion(valor, unidad, validFrom, actor, firma, justificacion) Result~Version~
        +restaurarVersion(versionId, actor, firma, justificacion) Result~Version~
        +consultarVersion(fecha) Result~Version~
        +consultarHistorial() Result~Version[]~
        +compararVersiones(versionId1, versionId2) Result~Comparacion~
        +generarAlertaAnomalia(valor, umbrales) Result~AlertaAnomalia~
        +generarAlertaTendencia(historial, patron) Result~AlertaTendencia~
        +exportarHistorial(formato, rangoFechas) Result~ExportFile~
        +sincronizarConUMA15() Result~void~
        +sincronizarConUMA17() Result~void~
        +notificarSENASA() Result~void~
        +getEvents() DomainEvent[]
        +clearEvents() void
    }

    class Version {
        -id: UUID
        -atributoId: UUID
        -numeroVersion: integer
        -snapshot: Snapshot
        -delta: Delta
        -firmaDigital: FirmaDigital
        -justificacion: Justificacion
        -auditEntry: AuditEntry
        -validFrom: DateTime
        -validTo: DateTime
        -estado: EstadoVersionEnum
        -actorDID: DID
        -tenantId: UUID
        +crear(atributoId, numero, snapshot, delta, firma, justificacion, validFrom, actorDID) Result~Version~
        +cerrar(validTo) Result~void~
        +esVigente() boolean
        +obtenerValor() Result~ValorAtributo~
    }

    class Snapshot {
        -id: UUID
        -valorCompleto: JSONB
        -unidadMedida: UnidadMedida
        -fechaSnapshot: DateTime
        -tenantId: UUID
        +crear(valorCompleto, unidadMedida, fechaSnapshot) Result~Snapshot~
    }

    class Delta {
        -id: UUID
        -cambios: JSONB
        -tipoCambio: TipoCambioEnum
        -fechaDelta: DateTime
        -tenantId: UUID
        +crear(cambios, tipoCambio, fechaDelta) Result~Delta~
        +aplicarA(snapshot) Result~ValorAtributo~
    }

    class ValorAtributo {
        -valor: JSONB
        -tipoDato: TipoDatoEnum
        +crear(valor, tipoDato) Result~ValorAtributo~
        +estaEnRango(rango) boolean
        +convertirA(unidad) Result~ValorAtributo~
    }

    class UnidadMedida {
        -codigoUCUM: string
        -nombre: string
        -simbolo: string
        +crear(codigoUCUM, nombre, simbolo) Result~UnidadMedida~
        +esCompatible(tipoAtributo) boolean
        +convertirDeA(valor, unidadDestino) Result~ValorAtributo~
    }

    class FirmaDigital {
        -algoritmo: string
        -valorFirma: string
        -certificado: string
        -fechaFirma: DateTime
        -actorDID: DID
        +crear(algoritmo, valor, certificado, fecha, actorDID) Result~FirmaDigital~
        +esValida() boolean
        +verificar(datos) boolean
    }

    class Justificacion {
        -textoCifrado: string
        -longitud: integer
        -checksum: string
        +crear(texto) Promise~Result~
        +validarLongitud() boolean
        +descifrar(clave) Promise~Result~
    }

    class AtributoVersionadoEvent {
        +atributoId: UUID
        +equinoId: UUID
        +valor: ValorAtributo
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    class VersionRestauradaEvent {
        +versionId: UUID
        +atributoId: UUID
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    class AlertaAnomalaGeneradaEvent {
        +alertaId: UUID
        +atributoId: UUID
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    class AlertaTendenciaGeneradaEvent {
        +alertaId: UUID
        +atributoId: UUID
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    class SincronizacionCompletadaEvent {
        +atributoId: UUID
        +tipo: TipoSincronizacionEnum
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    class HistorialExportadoEvent {
        +atributoId: UUID
        +formato: FormatoExportacionEnum
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    AtributoCoordinatorService --> AtributoVersionado : loads/updates
    AtributoCoordinatorService --> Version : creates
    AtributoVersionado --> Version : has 0..*
    AtributoVersionado --> AlertaAnomalia : has 0..*
    AtributoVersionado --> AlertaTendencia : has 0..*
    Version --> Snapshot : has 0..1
    Version --> Delta : has 0..1
    Version --> FirmaDigital : has 0..1
    Version --> Justificacion : has 0..1
    AtributoVersionado --> ValorAtributo : has
    AtributoVersionado --> UnidadMedida : has
    AtributoVersionado --> AtributoVersionadoEvent : emits
    AtributoVersionado --> VersionRestauradaEvent : emits
    AtributoVersionado --> AlertaAnomalaGeneradaEvent : emits
    AtributoVersionado --> AlertaTendenciaGeneradaEvent : emits
    AtributoVersionado --> SincronizacionCompletadaEvent : emits
    AtributoVersionado --> HistorialExportadoEvent : emits
```

### 7.2. Estructura de Código

```
src/
├── domain/
│   ├── entities/
│   │   ├── atributo-versionado.entity.ts
│   │   ├── version.entity.ts
│   │   ├── snapshot.entity.ts
│   │   ├── delta.entity.ts
│   │   ├── alerta-anomalia.entity.ts
│   │   └── alerta-tendencia.entity.ts
│   ├── value-objects/
│   │   ├── valor-atributo.vo.ts
│   │   ├── unidad-medida.vo.ts
│   │   ├── rango-valido.vo.ts
│   │   ├── periodo-vigencia.vo.ts
│   │   ├── firma-digital.vo.ts
│   │   ├── justificacion.vo.ts
│   │   ├── audit-entry.vo.ts
│   │   ├── firma-hibrida.vo.ts
│   │   ├── configuracion-umbrales.vo.ts
│   │   ├── patron-tendencia.vo.ts
│   │   ├── fhir-bundle.vo.ts
│   │   └── export-format.vo.ts
│   ├── events/
│   │   ├── atributo-versionado.event.ts
│   │   ├── version-restaurada.event.ts
│   │   ├── alerta-anomala-generada.event.ts
│   │   ├── alerta-tendencia-generada.event.ts
│   │   ├── sincronizacion-completada.event.ts
│   │   └── historial-exportado.event.ts
│   ├── ports/
│   │   ├── atributo-versionado-repository.port.ts
│   │   ├── version-repository.port.ts
│   │   └── alerta-repository.port.ts
│   └── base/
│       ├── aggregate-root.ts
│       ├── entity.ts
│       ├── value-object.ts
│       ├── domain-event.ts
│       └── result.ts
├── application/
│   ├── services/
│   │   ├── atributo-coordinator.service.ts
│   │   ├── authentication-validator.service.ts
│   │   ├── authorization-validator.service.ts
│   │   ├── validador-atributos.service.ts
│   │   ├── gestor-versiones.service.ts
│   │   ├── gestor-snapshots.service.ts
│   │   ├── gestor-deltas.service.ts
│   │   ├── gestor-alertas.service.ts
│   │   ├── detector-anomalias.service.ts
│   │   ├── detector-tendencias.service.ts
│   │   ├── sincronizador-uma15.service.ts
│   │   ├── sincronizador-uma17.service.ts
│   │   ├── notificador-senasa.service.ts
│   │   ├── audit-trail-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   ├── sealing-manager.service.ts
│   │   ├── firma-digital-validator.service.ts
│   │   ├── exportador-historial.service.ts
│   │   ├── fallback-manager.service.ts
│   │   ├── job-scheduler.service.ts
│   │   ├── reconciliation.service.ts
│   │   ├── fhir-converter.service.ts
│   │   └── gestor-justificaciones.service.ts
│   ├── dtos/
│   │   ├── crear-version.command.ts
│   │   ├── version-response.dto.ts
│   │   ├── historial-response.dto.ts
│   │   ├── comparacion-response.dto.ts
│   │   ├── export-file.dto.ts
│   │   └── actualizacion-masiva.command.ts
│   ├── factories/
│   │   ├── atributo-versionado-factory.ts
│   │   ├── version-factory.ts
│   │   └── alerta-factory.ts
│   └── specifications/
│       ├── valor-en-rango.specification.ts
│       ├── unidad-compatible.specification.ts
│       ├── coherencia-temporal.specification.ts
│       └── coherencia-entre-atributos.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   ├── postgresql-atributo-versionado.repository.ts
│   │   ├── postgresql-version.repository.ts
│   │   └── postgresql-alerta.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   ├── adapters/
│   │   ├── uma15-regulatory.adapter.ts
│   │   ├── uma17-regulatory.adapter.ts
│   │   ├── senasa-regulatory.adapter.ts
│   │   ├── hl7-fhir.adapter.ts
│   │   └── kizushi-sealing.manager.ts
│   ├── clients/
│   │   ├── uma15.client.ts
│   │   ├── uma17.client.ts
│   │   ├── senasa.client.ts
│   │   ├── hl7.client.ts
│   │   ├── uma01.client.ts
│   │   ├── uma02.client.ts
│   │   ├── uma04.client.ts
│   │   ├── uma06.client.ts
│   │   ├── uma08.client.ts
│   │   └── uma09.client.ts
│   ├── validators/
│   │   ├── rango-validator.ts
│   │   ├── unidad-validator.ts
│   │   ├── coherencia-temporal-validator.ts
│   │   └── coherencia-atributos-validator.ts
│   ├── ml/
│   │   ├── anomaly-detector.ts
│   │   └── trend-detector.ts
│   ├── encryptors/
│   │   └── justificacion-encryptor.ts
│   ├── converters/
│   │   └── fhir-converter.ts
│   └── reconcilers/
│       └── external-reconciler.ts
└── interface/
    ├── controllers/
    │   └── atributo.controller.ts
    └── adapters/
        └── webform-atributos.adapter.ts
```

---

## 8. Event Storming del UC10

### 8.1. Diagrama de Event Storming

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Commands["Comandos (Azul)"]
        C1["Crear Nueva Version<br/>de Atributo"]
        C2["Consultar Version<br/>Actual"]
        C3["Consultar Historial<br/>Completo"]
        C4["Consultar Version<br/>en Fecha Especifica"]
        C5["Comparar Dos<br/>Versiones"]
        C6["Restaurar Version<br/>Anterior"]
        C7["Exportar Historial"]
        C8["Actualizacion Masiva<br/>de Atributos"]
    end

    subgraph Events["Eventos de Dominio (Naranja)"]
        E1["AtributoVersionado"]
        E2["VersionRestaurada"]
        E3["AlertaAnomala<br/>Generada"]
        E4["AlertaTendencia<br/>Generada"]
        E5["Sincronizacion<br/>Completada"]
        E6["HistorialExportado"]
    end

    subgraph Aggregates["Agregados (Amarillo)"]
        A1["AtributoVersionado"]
        A2["Version"]
        A3["Snapshot"]
        A4["Delta"]
        A5["AlertaAnomalia"]
        A6["AlertaTendencia"]
    end

    subgraph Policies["Politicas (Lila)"]
        P1["Validar Rangos<br/>y Unidades"]
        P2["Validar Coherencia<br/>Temporal"]
        P3["Validar Coherencia<br/>entre Atributos"]
        P4["Validar Firma<br/>Digital"]
        P5["Validar Justificacion"]
        P6["Cifrar Justificacion"]
        P7["Crear Snapshot<br/>o Delta"]
        P8["Sincronizar con<br/>UMA-15"]
        P9["Sincronizar con<br/>UMA-17"]
        P10["Notificar a<br/>SENASA"]
        P11["Detectar Anomalia<br/>con ML"]
        P12["Detectar Tendencia<br/>con ML"]
        P13["Registrar en<br/>Audit Trail"]
        P14["Sellar con<br/>PQC + LTV"]
        P15["Reconciliar<br/>Periodicamente"]
        P16["Exportar en<br/>HL7 FHIR"]
    end

    subgraph ReadModels["Read Models (Verde)"]
        R1["Lista de Atributos<br/>Activos"]
        R2["Lista de Atributos<br/>Desactivados"]
        R3["Historial Completo<br/>de Versiones"]
        R4["Estadisticas de<br/>Cambios"]
        R5["Lista de Alertas<br/>Activas"]
        R6["Lista de Versiones<br/>Pendientes"]
        R7["Reporte de<br/>Reconciliacion"]
        R8["Lista de Atributos<br/>Criticos"]
        R9["Audit Trail<br/>Completo"]
        R10["Reporte de<br/>Validaciones"]
    end

    subgraph ExternalSystems["Sistemas Externos (Rosa)"]
        X1["UMA-15<br/>Perfil Integral"]
        X2["UMA-17<br/>Pasaporte de Vida"]
        X3["SENASA<br/>Regulador"]
        X4["HL7 FHIR<br/>Clinico Externo"]
        X5["UMA-01"]
        X6["UMA-02"]
        X7["UMA-04"]
        X8["UMA-06"]
        X9["UMA-08"]
        X10["UMA-09"]
        X11["KIZUSHI"]
    end

    subgraph Hotspots["Hotspots (Rojo)"]
        H1["Que pasa si UMA-15/17<br/>no responden?"]
        H2["Como garantizar integridad<br/>de justificacion?"]
        H3["Como manejar rollback<br/>de version?"]
        H4["Como validar rangos<br/>por raza/edad?"]
        H5["Como gestionar reintentos<br/>de sincronizacion?"]
        H6["Como reconciliar datos<br/>locales con externos?"]
        H7["Como detectar anomalias<br/>con ML?"]
        H8["Como prevenir fraude<br/>con manipulacion<br/>de historial?"]
    end

    C1 --> A1
    C2 --> A1
    C3 --> A1
    C4 --> A1
    C5 --> A1
    C6 --> A1
    C7 --> A1
    C8 --> A1

    A1 --> E1
    A1 --> E2
    A1 --> E3
    A1 --> E4
    A1 --> E5
    A1 --> E6
    A2 --> E1
    A2 --> E2
    A5 --> E3
    A6 --> E4

    E1 --> P1
    E1 --> P2
    E1 --> P3
    E1 --> P4
    E1 --> P5
    E1 --> P6
    E1 --> P7
    E1 --> P8
    E1 --> P9
    E1 --> P10
    E1 --> P11
    E1 --> P12
    E1 --> P13
    E1 --> P14
    E2 --> P1
    E2 --> P4
    E2 --> P5
    E2 --> P13
    E2 --> P14
    E3 --> P11
    E3 --> P13
    E4 --> P12
    E4 --> P13
    E5 --> P8
    E5 --> P9
    E5 --> P10
    E6 --> P16

    E1 --> R1
    E1 --> R4
    E2 --> R3
    E3 --> R5
    E4 --> R5
    E5 --> R7
    E6 --> R3
    E1 --> R9

    P8 --> X1
    P9 --> X2
    P10 --> X3
    P16 --> X4
    P13 --> X11
    P14 --> X11

    classDef command fill:#3498db,stroke:#2980b9,color:#fff
    classDef event fill:#e67e22,stroke:#d35400,color:#fff
    classDef aggregate fill:#f1c40f,stroke:#f39c12,color:#000
    classDef policy fill:#9b59b6,stroke:#8e44ad,color:#fff
    classDef readmodel fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef hotspot fill:#c0392b,stroke:#922b21,color:#fff

    class C1,C2,C3,C4,C5,C6,C7,C8 command
    class E1,E2,E3,E4,E5,E6 event
    class A1,A2,A3,A4,A5,A6 aggregate
    class P1,P2,P3,P4,P5,P6,P7,P8,P9,P10,P11,P12,P13,P14,P15,P16 policy
    class R1,R2,R3,R4,R5,R6,R7,R8,R9,R10 readmodel
    class X1,X2,X3,X4,X5,X6,X7,X8,X9,X10,X11 external
    class H1,H2,H3,H4,H5,H6,H7,H8 hotspot
```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **AtributoVersionado** | AtributoVersionado | Crear Nueva Version de Atributo | UMA-15, UMA-17, SENASA, HL7 FHIR, KIZUSHI, NOTIFY |
| **VersionRestaurada** | Version | Restaurar Version Anterior | KIZUSHI, NOTIFY |
| **AlertaAnomalaGenerada** | AlertaAnomalia | Detectar Anomalia con ML | NOTIFY, Veterinario, Propietario |
| **AlertaTendenciaGenerada** | AlertaTendencia | Detectar Tendencia con ML | NOTIFY, Veterinario, Propietario |
| **SincronizacionCompletada** | AtributoVersionado | Sincronizar con UMA-15/17/SENASA | KIZUSHI, NOTIFY |
| **HistorialExportado** | AtributoVersionado | Exportar Historial | KIZUSHI, NOTIFY |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **Hot1: UMA-15/17 no responden** | APIs de UMA-15/17 pueden ser lentas o estar inactivas | Fallback asíncrono con job de reintento |
| **Hot2: Integridad de justificacion** | Justificaciones contienen datos personales sensibles | Cifrado AES-256-GCM + audit trail específico |
| **Hot3: Rollback de version** | Rollback de version requiere transacción ACID | Unit of Work pattern + savepoints |
| **Hot4: Validacion de rangos** | Validacion de rangos por raza/edad debe ser configurable | RangoValido VO con configuración externa |
| **Hot5: Gestion de reintentos** | Gestion de reintentos con exponential backoff | Job Scheduler Service + distributed locks |
| **Hot6: Reconciliacion con externos** | Reconciliacion periodica para detectar inconsistencias | ReconciliationService con job cada 24h |
| **Hot7: Deteccion de anomalias** | Deteccion de anomalias con ML requiere umbrales configurables | ConfiguracionUmbrales VO con actualización periódica |
| **Hot8: Prevencion de fraude** | Prevencion de fraude con manipulacion de historial | MFA obligatorio + audit inmutable + firmas PQC |

---

## 9. User Journey Map

### 9.1. Journey del Veterinario

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Awareness["Fase 1: Awareness"]
        A1["Recibe notificacion de<br/>cambio en atributo"]
        A2["Identifica necesidad de<br/>actualizar atributo"]
    end

    subgraph Consideration["Fase 2: Consideration"]
        C1["Evalua rangos validos<br/>por especie/raza/edad"]
        C2["Prepara justificacion<br/>clinica"]
        C3["Verifica firma digital<br/>vigente"]
    end

    subgraph Decision["Fase 3: Decision"]
        D1["Decide usar HAYATE<br/>para actualizar atributo"]
    end

    subgraph Action["Fase 4: Action"]
        AC1["Registra nueva version<br/>de atributo"]
        AC2["Proporciona justificacion<br/>clinica"]
        AC3["Firma digitalmente"]
        AC4["Monitorea estado de<br/>sincronizacion"]
    end

    subgraph PostAction["Fase 5: Post-Action"]
        PA1["Recibe confirmacion"]
        PA2["Consulta historial"]
        PA3["Verifica sincronizacion<br/>con UMA-15/17/SENASA"]
        PA4["Exporta historial<br/>clinico"]
    end

    A1 --> A2 --> C1 --> C2 --> C3 --> D1 --> AC1 --> AC2 --> AC3 --> AC4 --> PA1 --> PA2 --> PA3 --> PA4

    classDef phase fill:#3498db,stroke:#2980b9,color:#fff
    class Awareness,Consideration,Decision,Action,PostAction phase
```

**Tabla de Journey del Veterinario:**

| Fase | Actividades | Pensamientos | Emociones | Pain Points | Oportunidades | Touchpoints | Duración |
|------|-------------|--------------|-----------|-------------|---------------|-------------|----------|
| **Awareness** | Recibe notificación, identifica necesidad | "Necesito actualizar el peso del equino" | 😊 Motivado | Necesita entender rangos válidos | Documentación guiada | Email/Documentación | Inmediato |
| **Consideration** | Evalúa rangos, prepara justificación, verifica firma | "¿El valor está en rango? ¿La justificación es suficiente?" | 🤔 Pensativo | Rangos complejos, justificación larga | Templates de justificación, validador en tiempo real | WebForm | 15-30 minutos |
| **Decision** | Decide usar HAYATE | "Voy a usar HAYATE para la actualización" | ✅ Decidido | Necesita validar antes de ejecutar | Modo dry-run para validación | WebForm | 1 minuto |
| **Action** | Registra versión, proporciona justificación, firma digitalmente, monitorea | "¿El sistema procesará correctamente? ¿Habrá errores?" | 😰 Tenso | Firma digital puede ser compleja, espera de sincronización | Dashboard de progreso en tiempo real | WebForm | Minutos a horas |
| **Post-Action** | Recibe confirmación, consulta historial, verifica sincronización, exporta | "¡Actualización completada! Historial disponible" | 😊 Satisfecho | Necesita saber estado final | Historial completo con firmas PQC | Email/Dashboard | Inmediato |

### 9.2. Journey del Coordinador/Propietario

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Awareness["Fase 1: Awareness"]
        A1["Recibe alerta de<br/>anomalia o tendencia"]
        A2["Identifica necesidad de<br/>consultar atributo"]
    end

    subgraph Consideration["Fase 2: Consideration"]
        C1["Evalua historial de<br/>versiones"]
        C2["Consulta version en<br/>fecha especifica"]
        C3["Compara dos versiones"]
    end

    subgraph Decision["Fase 3: Decision"]
        D1["Decide usar HAYATE<br/>para gestion"]
    end

    subgraph Action["Fase 4: Action"]
        AC1["Consulta version actual"]
        AC2["Consulta historial completo"]
        AC3["Consulta version as-of-date"]
        AC4["Compara versiones"]
        AC5["Exporta historial"]
    end

    subgraph PostAction["Fase 5: Post-Action"]
        PA1["Recibe confirmacion"]
        PA2["Descarga archivo<br/>exportado"]
        PA3["Comparte con sistemas<br/>clinicos externos"]
    end

    A1 --> A2 --> C1 --> C2 --> C3 --> D1 --> AC1 --> AC2 --> AC3 --> AC4 --> AC5 --> PA1 --> PA2 --> PA3

    classDef phase fill:#2ecc71,stroke:#27ae60,color:#fff
    class Awareness,Consideration,Decision,Action,PostAction phase
```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Creación Completa de Versión con Validación Exitosa

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor1["Veterinario"] --> Act1["Inicia proceso de<br/>creacion de version"]
    Act1 --> System["HAYATE System"]
    System --> Act2["Valida autenticacion<br/>con firma digital"]
    Act2 --> Actor1
    Actor1 --> Act3["Proporciona nuevo valor,<br/>unidades y justificacion"]
    Act3 --> System
    System --> Act4["Valida rangos y<br/>unidades UCUM"]
    Act4 --> System
    System --> Act5["Valida coherencia<br/>temporal"]
    Act5 --> System
    System --> Act6["Valida coherencia<br/>entre atributos"]
    Act6 --> System
    System --> Act7["Cifra justificacion<br/>con AES-256-GCM"]
    Act7 --> System
    System --> Act8["Crea nueva version<br/>con snapshot/delta"]
    Act8 --> System
    System --> Act9["Cierra version<br/>anterior"]
    Act9 --> System
    System --> Act10["Registra en audit trail<br/>con PQC + LTV"]
    Act10 --> System3["KIZUSHI"]
    System3 --> Act11["Sella con firma PQC"]
    Act11 --> System
    System --> Act12["Emite eventos<br/>de dominio"]
    Act12 --> System
    System --> Act13["Sincroniza con<br/>UMA-15/17/SENASA"]
    Act13 --> System2["UMA-15/17/SENASA"]
    System2 --> Act14["Confirma<br/>sincronizacion"]
    Act14 --> System
    System --> Act15["Detecta anomalias<br/>y tendencias con ML"]
    Act15 --> System4["Detector ML"]
    System4 --> Act16["Genera alertas<br/>si aplica"]
    Act16 --> System
    System --> Act17["Notifica a<br/>stakeholders"]
    Act17 --> Actor1
    Actor1 --> Act18["Recibe confirmacion"]

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef system fill:#f39c12,stroke:#d35400,color:#fff

    class Actor1 actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9,Act10,Act11,Act12,Act13,Act14,Act15,Act16,Act17,Act18 activity
    class System,System2,System3,System4 system
```

**Narrativa:**
1. Veterinario inicia proceso de creación de versión
2. HAYATE valida autenticación con firma digital
3. Veterinario proporciona nuevo valor, unidades y justificación
4. HAYATE valida rangos y unidades UCUM
5. HAYATE valida coherencia temporal
6. HAYATE valida coherencia entre atributos
7. HAYATE cifra justificación con AES-256-GCM
8. HAYATE crea nueva versión con snapshot/delta
9. HAYATE cierra versión anterior
10. HAYATE registra en audit trail con PQC + LTV
11. KIZUSHI sella con firma PQC
12. HAYATE emite eventos de dominio
13. HAYATE sincroniza con UMA-15/17/SENASA
14. UMA-15/17/SENASA confirma sincronización
15. HAYATE detecta anomalías y tendencias con ML
16. Detector ML genera alertas si aplica
17. HAYATE notifica a stakeholders
18. Veterinario recibe confirmación

### 10.2. Historia 2: Fallback a Sincronización Local cuando UMA-15 no está Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    System1["HAYATE System"] --> Act1["Solicita sincronizacion<br/>con UMA-15"]
    Act1 --> System2["UMA-15 API"]
    System2 --> Act2["No responde"]
    Act2 --> System1
    System1 --> Act3["Detecta que UMA-15<br/>no esta disponible"]
    Act3 --> System1
    System1 --> Act4["Activa fallback a<br/>buffer local"]
    Act4 --> System1
    System1 --> Act5["Marca sincronizacion<br/>como Pendiente"]
    Act5 --> System1
    System1 --> Act6["Programa job de reintento<br/>con backoff exponencial"]
    Act6 --> System1
    System1 --> Act7["Notifica al Veterinario"]
    Act7 --> Actor["Veterinario"]
    Actor --> Act8["Recibe notificacion"]

    classDef system fill:#f39c12,stroke:#d35400,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef actor fill:#3498db,stroke:#2980b9,color:#fff

    class System1,System2 system
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8 activity
    class Actor actor
```

### 10.3. Historia 3: Reconciliación Periódica con Sistemas Externos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Cron["CronScheduler<br/>(cada 24h)"] --> Act1["Inicia reconciliacion"]
    Act1 --> System1["ReconciliationService"]
    System1 --> Act2["Obtiene atributos<br/>pendientes"]
    Act2 --> System1
    System1 --> Act3["Detecta inconsistencias"]
    Act3 --> System1
    System1 --> Act4["Verifica estado con<br/>UMA-15/17/SENASA"]
    Act4 --> System2["UMA-15/17/SENASA"]
    System2 --> Act5["Retorna estado"]
    Act5 --> System1
    System1 --> Act6["Resuelve inconsistencias"]
    Act6 --> System1
    System1 --> Act7["Registra en audit trail"]
    Act7 --> System3["KIZUSHI"]
    System3 --> Act8["Sella con PQC + LTV"]
    Act8 --> System1
    System1 --> Act9["Notifica al Administrador"]
    Act9 --> Actor["Administrador"]
    Actor --> Act10["Recibe reporte"]

    classDef system fill:#f39c12,stroke:#d35400,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef actor fill:#3498db,stroke:#2980b9,color:#fff

    class Cron,System1,System2,System3 system
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9,Act10 activity
    class Actor actor
```

### 10.4. Historia 4: Consulta "As Of Date"

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor["Veterinario"] --> Act1["Selecciona atributo<br/>y fecha historica"]
    Act1 --> System1["HAYATE System"]
    System1 --> Act2["Solicita consultar version<br/>en fecha especifica"]
    Act2 --> System1
    System1 --> Act3["Valida permisos<br/>de lectura"]
    Act3 --> System1
    System1 --> Act4["Busca version donde<br/>valid_from <= fecha AND<br/>(valid_to IS NULL OR<br/>valid_to > fecha)"]
    Act4 --> System1
    System1 --> Act5["Verifica firmas PQC<br/>de la version"]
    Act5 --> System2["KIZUSHI"]
    System2 --> Act6["Confirma validez<br/>de firmas"]
    Act6 --> System1
    System1 --> Act7["Muestra version<br/>vigente en fecha"]
    Act7 --> Actor
    Actor --> Act8["Visualiza version<br/>historica"]

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef system fill:#f39c12,stroke:#d35400,color:#fff

    class Actor actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8 activity
    class System1,System2 system
```

### 10.5. Historia 5: Restauración de Versión Anterior

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor["Veterinario"] --> Act1["Selecciona version<br/>a restaurar"]
    Act1 --> System1["HAYATE System"]
    System1 --> Act2["Solicita restaurar<br/>version anterior"]
    Act2 --> System1
    System1 --> Act3["Valida firma digital<br/>del veterinario"]
    Act3 --> System1
    System1 --> Act4["Valida justificacion<br/>de restauracion"]
    Act4 --> System1
    System1 --> Act5["Crea nueva version<br/>con datos historicos"]
    Act5 --> System1
    System1 --> Act6["Cierra version actual"]
    Act6 --> System1
    System1 --> Act7["Registra en audit trail"]
    Act7 --> System2["KIZUSHI"]
    System2 --> Act8["Sella con PQC + LTV"]
    Act8 --> System1
    System1 --> Act9["Notifica al Veterinario"]
    Act9 --> Actor
    Actor --> Act10["Recibe confirmacion"]

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef system fill:#f39c12,stroke:#d35400,color:#fff

    class Actor actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9,Act10 activity
    class System1,System2 system
```

### 10.6. Historia 6: Exportación de Historial en HL7 FHIR

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor["Veterinario"] --> Act1["Selecciona atributo<br/>y formato HL7 FHIR"]
    Act1 --> System1["HAYATE System"]
    System1 --> Act2["Solicita exportar<br/>historial"]
    Act2 --> System1
    System1 --> Act3["Recupera historial<br/>completo"]
    Act3 --> System1
    System1 --> Act4["Verifica integridad<br/>de firmas PQC"]
    Act4 --> System2["KIZUSHI"]
    System2 --> Act5["Confirma validez<br/>de firmas"]
    Act5 --> System1
    System1 --> Act6["Convierte a HL7 FHIR<br/>R4 Observation"]
    Act6 --> System1
    System1 --> Act7["Genera bundle FHIR"]
    Act7 --> System1
    System1 --> Act8["Retorna archivo<br/>descargable"]
    Act8 --> Actor
    Actor --> Act9["Descarga archivo<br/>FHIR"]

    classDef actor fill:#3498db,stroke:#2980b9,color:#fff
    classDef activity fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef system fill:#f39c12,stroke:#d35400,color:#fff

    class Actor actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9 activity
    class System1,System2 system
```

---

## 11. Example Mapping

### 11.1. Regla: Rango Válido por Especie/Raza/Edad

**Regla:** El valor del atributo debe estar dentro del rango permitido para la especie, raza y edad del equino.

| Ejemplo | Valor | Especie | Raza | Edad | Resultado |
|---------|-------|---------|------|------|-----------|
| **Válido** | 450 kg | Equino | Purasangre | 5 años | ✅ Aceptado |
| **Válido** | 200 kg | Equino | Purasangre | 1 año | ✅ Aceptado (límite inferior) |
| **Válido** | 1200 kg | Equino | Clydesdale | 10 años | ✅ Aceptado (límite superior) |
| **Inválido** | 150 kg | Equino | Purasangre | 5 años | ❌ Rechazado: "Valor fuera de rango" |
| **Inválido** | 1300 kg | Equino | Clydesdale | 10 años | ❌ Rechazado: "Valor fuera de rango" |

**Preguntas abiertas:**
- ¿Qué pasa si no hay rango configurado para la raza? → Usar rango por especie como fallback
- ¿Se pueden tener rangos personalizados por equino? → Sí, con override explícito

---

### 11.2. Regla: Unidades Compatibles (UCUM)

**Regla:** Las unidades de medida deben ser compatibles con el tipo de atributo según estándar UCUM.

| Ejemplo | Atributo | Unidad | Resultado |
|---------|----------|--------|-----------|
| **Válido** | Peso | kg | ✅ Aceptado |
| **Válido** | Peso | lb (libras) | ✅ Aceptado (convertible) |
| **Válido** | Altura | cm | ✅ Aceptado |
| **Válido** | Altura | in (pulgadas) | ✅ Aceptado (convertible) |
| **Inválido** | Peso | °C (grados Celsius) | ❌ Rechazado: "Unidad incompatible" |
| **Inválido** | Temperatura | kg (kilogramos) | ❌ Rechazado: "Unidad incompatible" |

**Preguntas abiertas:**
- ¿Se pueden usar unidades no estándar? → No, solo UCUM
- ¿Cómo se manejan conversiones? → Librería UCUM validada

---

### 11.3. Regla: Coherencia Temporal

**Regla:** No pueden existir dos versiones del mismo atributo con períodos de vigencia superpuestos.

| Ejemplo | Version 1 | Version 2 | Resultado |
|---------|-----------|-----------|-----------|
| **Válido** | 2026-01-01 a 2026-06-01 | 2026-06-01 a 2026-12-01 | ✅ Aceptado (sin superposición) |
| **Válido** | 2026-01-01 a 2026-06-01 | 2026-07-01 a NULL | ✅ Aceptado (sin superposición) |
| **Inválido** | 2026-01-01 a 2026-06-01 | 2026-03-01 a 2026-09-01 | ❌ Rechazado: "Superposición temporal" |
| **Inválido** | 2026-01-01 a NULL | 2026-06-01 a NULL | ❌ Rechazado: "Dos versiones vigentes" |

**Preguntas abiertas:**
- ¿Qué pasa si hay un gap entre versiones? → Permitido, pero se alerta
- ¿Se puede tener múltiples versiones vigentes? → No, constraint UNIQUE

---

### 11.4. Regla: Firma Digital para Atributos Críticos

**Regla:** Los cambios en atributos clínicos críticos requieren firma digital válida del veterinario.

| Ejemplo | Atributo | Firma Digital | Resultado |
|---------|----------|---------------|-----------|
| **Válido** | Peso | Firma Ed25519 válida | ✅ Aceptado |
| **Válido** | Condición Corporal | Firma ML-DSA-65 válida | ✅ Aceptado |
| **Inválido** | Peso | Sin firma digital | ❌ Rechazado: "Firma obligatoria para atributo crítico" |
| **Inválido** | Tratamiento Activo | Firma expirada | ❌ Rechazado: "Firma digital expirada" |

**Preguntas abstractas:**
- ¿Qué atributos son críticos? → Peso, Condición Corporal, Tratamiento Activo
- ¿Cómo se renueva la firma? → Proceso automático con alertas de expiración

---

### 11.5. Regla: Justificación Obligatoria

**Regla:** Los cambios en atributos clínicos críticos requieren justificación escrita de al menos 30 caracteres.

| Ejemplo | Longitud | Resultado |
|---------|----------|-----------|
| **Válido** | 30 caracteres | ✅ Aceptado (límite) |
| **Válido** | 500 caracteres | ✅ Aceptado |
| **Válido** | 1000 caracteres | ✅ Aceptado (límite) |
| **Inválido** | 29 caracteres | ❌ Rechazado: "Justificación debe tener al menos 30 caracteres" |
| **Inválido** | 1001 caracteres | ❌ Rechazado: "Justificación no puede exceder 1000 caracteres" |

**Preguntas abstractas:**
- ¿Qué pasa si la justificación es muy larga? → Limitar a 1000 caracteres
- ¿Cómo se protege la justificación? → Cifrado AES-256-GCM

---

### 11.6. Regla: Snapshot + Delta para Optimización

**Regla:** La primera versión de un atributo almacena snapshot completo; versiones posteriores almacenan delta.

| Ejemplo | Versión | Storage | Resultado |
|---------|---------|---------|-----------|
| **Válido** | Versión 1 | Snapshot completo | ✅ Aceptado |
| **Válido** | Versión 2 | Delta desde versión 1 | ✅ Aceptado |
| **Válido** | Versión 3 | Delta desde versión 2 | ✅ Aceptado |
| **Inválido** | Versión 1 | Delta (sin snapshot previo) | ❌ Rechazado: "Primera versión requiere snapshot" |
| **Inválido** | Versión 2 | Snapshot (sin delta) | ❌ Rechazado: "Versiones posteriores requieren delta" |

**Preguntas abstractas:**
- ¿Cómo se reconstruye una versión histórica? | Aplicar deltas secuencialmente al snapshot
- ¿Qué pasa si un delta está corrupto? → Alerta de integridad + restauración desde backup

---

### 11.7. Regla: Detección de Anomalías con ML

**Regla:** El sistema debe alertar cuando un cambio excede umbrales configurables (ej: pérdida de >10% de peso en 7 días).

| Ejemplo | Cambio | Período | Umbral | Resultado |
|---------|--------|---------|--------|-----------|
| **Válido** | -5% peso | 7 días | 10% | ✅ Sin alerta |
| **Anómalo** | -15% peso | 7 días | 10% | ⚠️ Alerta generada |
| **Anómalo** | +20% peso | 3 días | 10% | ⚠️ Alerta generada |
| **Válido** | -8% peso | 30 días | 10% | ✅ Sin alerta |

**Preguntas abstractas:**
- ¿Quién configura los umbrales? → Veterinario + Data Scientist
- ¿Se pueden ajustar umbrales por raza/edad? → Sí, configuración granular

---

### 11.8. Regla: Detección de Tendencias con ML

**Regla:** El sistema debe detectar y alertar tendencias significativas (ej: pérdida de peso sostenida por 30 días).

| Ejemplo | Patrón | Período | Resultado |
|---------|--------|---------|-----------|
| **Tendencia** | Pérdida sostenida | 30 días | ⚠️ Alerta generada |
| **Tendencia** | Ganancia sostenida | 60 días | ⚠️ Alerta generada |
| **Sin Tendencia** | Oscilación normal | 30 días | ✅ Sin alerta |
| **Tendencia** | Pérdida acelerada | 14 días | ⚠️ Alerta crítica generada |

**Preguntas abstractas:**
- ¿Cómo se entrena el modelo ML? → Datos históricos + feedback veterinario
- ¿Qué pasa con falsos positivos? → Ajuste de umbrales + validación veterinaria

---

### 11.9. Regla: Protección de Justificaciones (GDPR Art. 5, 7)

**Regla:** Las justificaciones deben protegerse con cifrado AES-256-GCM y audit trail específico.

| Ejemplo | Protección | Resultado |
|---------|-----------|-----------|
| **Válido** | Justificación cifrada con AES-256-GCM | ✅ Protegida |
| **Válido** | Audit trail específico | ✅ Trazabilidad completa |
| **Inválido** | Justificación en texto plano | ❌ Violación GDPR Art. 5 |
| **Inválido** | Audit trail incompleto | ❌ Violación GDPR Art. 7 |

**Preguntas abstractas:**
- ¿Quién tiene acceso a las claves de cifrado? → Solo sistemas autorizados
- ¿Cómo se maneja la rotación de claves? → KMS + HSM

---

### 11.10. Regla: Exportación en HL7 FHIR R4

**Regla:** El historial de atributos debe exportarse en formato HL7 FHIR R4 Observation para interoperabilidad clínica.

| Ejemplo | Formato | Resultado |
|---------|---------|-----------|
| **Válido** | Bundle FHIR con recursos Observation | ✅ Exportado |
| **Válido** | Validación de schema FHIR | ✅ Cumple estándar |
| **Inválido** | Formato no FHIR | ❌ Rechazado: "Formato no soportado" |
| **Inválido** | Schema FHIR inválido | ❌ Rechazado: "Schema no válido" |

**Preguntas abstractas:**
- ¿Qué recursos FHIR se generan? → Observation, Bundle, Patient (referencia)
- ¿Se requiere certificación HL7? → Sí, para interoperabilidad completa

---

## 12. Impact Mapping

### 12.1. Impact Map del UC10

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Why["Objetivo de Negocio"]
        Goal["Gestionar atributos<br/>versionados del equino<br/>con integridad, trazabilidad<br/>y compliance regulatorio"]
    end

    subgraph Who["Actores"]
        Vet["Veterinarios"]
        Coord["Coordinadores"]
        Prop["Propietarios"]
        UMA15["UMA-15<br/>Perfil Integral"]
        UMA17["UMA-17<br/>Pasaporte de Vida"]
        SENASA["SENASA<br/>Regulador"]
        HL7["HL7 FHIR<br/>Clinico Externo"]
        Auditor["Auditores<br/>Compliance"]
    end

    subgraph How["Impactos en Comportamiento"]
        H1["Registrar nuevas versiones<br/>de atributos"]
        H2["Consultar historial<br/>completo"]
        H3["Restaurar versiones<br/>anteriores"]
        H4["Exportar historial<br/>clinico"]
        H5["Recibir alertas de<br/>anomalias y tendencias"]
        H6["Sincronizar con sistemas<br/>externos"]
        H7["Notificar cambios<br/>criticos"]
        H8["Reconciliar datos<br/>periodicamente"]
        H9["Proteger justificaciones<br/>clinicas"]
        H10["Cumplir con HL7 FHIR<br/>y UCUM"]
    end

    subgraph What["Entregables"]
        UC10["UC10: Gestion de<br/>Atributos Versionados"]
        AtributoCoord["AtributoCoordinator"]
        ValAtributos["ValidadorAtributos"]
        GestorVer["GestorVersiones"]
        GestorSnap["GestorSnapshots"]
        GestorDelta["GestorDeltas"]
        GestorAlert["GestorAlertas"]
        DetAnom["DetectorAnomalias"]
        DetTend["DetectorTendencias"]
        SyncUMA15["SincronizadorUMA15"]
        SyncUMA17["SincronizadorUMA17"]
        NotifSENASA["NotificadorSENASA"]
        AuditMgr["AuditTrailManager"]
        SealMgr["SealingManager"]
        FirmaVal["FirmaDigitalValidator"]
        ExportHist["ExportadorHistorial"]
        FallbackMgr["FallbackManager"]
        Reconciliation["ReconciliationService"]
        FHIRConv["FHIRConverter"]
    end

    Goal --> Vet
    Goal --> Coord
    Goal --> Prop
    Goal --> UMA15
    Goal --> UMA17
    Goal --> SENASA
    Goal --> HL7
    Goal --> Auditor

    Vet --> H1
    Vet --> H3
    Vet --> H4
    Vet --> H5
    Coord --> H1
    Coord --> H2
    Coord --> H6
    Prop --> H2
    Prop --> H4
    UMA15 --> H6
    UMA17 --> H6
    SENASA --> H7
    HL7 --> H4
    Auditor --> H9
    Auditor --> H10

    H1 --> UC10
    H2 --> UC10
    H3 --> UC10
    H4 --> UC10
    H5 --> UC10
    H6 --> UC10
    H7 --> UC10
    H8 --> UC10
    H9 --> UC10
    H10 --> UC10

    UC10 --> AtributoCoord
    UC10 --> ValAtributos
    UC10 --> GestorVer
    UC10 --> GestorSnap
    UC10 --> GestorDelta
    UC10 --> GestorAlert
    UC10 --> DetAnom
    UC10 --> DetTend
    UC10 --> SyncUMA15
    UC10 --> SyncUMA17
    UC10 --> NotifSENASA
    UC10 --> AuditMgr
    UC10 --> SealMgr
    UC10 --> FirmaVal
    UC10 --> ExportHist
    UC10 --> FallbackMgr
    UC10 --> Reconciliation
    UC10 --> FHIRConv

    classDef goal fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef who fill:#3498db,stroke:#2980b9,color:#fff
    classDef how fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef what fill:#f39c12,stroke:#d35400,color:#fff

    class Goal goal
    class Vet,Coord,Prop,UMA15,UMA17,SENASA,HL7,Auditor who
    class H1,H2,H3,H4,H5,H6,H7,H8,H9,H10 how
    class UC10,AtributoCoord,ValAtributos,GestorVer,GestorSnap,GestorDelta,GestorAlert,DetAnom,DetTend,SyncUMA15,SyncUMA17,NotifSENASA,AuditMgr,SealMgr,FirmaVal,ExportHist,FallbackMgr,Reconciliation,FHIRConv what
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Gestionar atributos** | Veterinario | Registrar nuevas versiones | AtributoCoordinator, GestorVersiones | 100% de versiones registradas |
| **Consultar historial** | Veterinario, Coordinador, Propietario | Consultar historial completo | GestorVersiones | 100% de historiales consultables |
| **Restaurar versiones** | Veterinario | Restaurar versiones anteriores | GestorVersiones | 100% de restauraciones auditadas |
| **Exportar historial** | Veterinario, Coordinador, Propietario | Exportar historial clínico | ExportadorHistorial, FHIRConverter | 100% de exportaciones en formatos estándar |
| **Recibir alertas** | Veterinario, Propietario | Recibir alertas de anomalías y tendencias | DetectorAnomalias, DetectorTendencias | 95% de anomalías detectadas |
| **Sincronizar con externos** | UMA-15, UMA-17, SENASA | Sincronizar con sistemas externos | SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA | 99% de sincronizaciones exitosas |
| **Notificar cambios críticos** | SENASA | Notificar cambios críticos | NotificadorSENASA | 100% de notificaciones enviadas |
| **Reconciliar datos** | Sistema | Reconciliar datos periódicamente | ReconciliationService | 100% de inconsistencias resueltas |
| **Proteger justificaciones** | Auditor | Proteger justificaciones clínicas | GestorJustificaciones | 100% de justificaciones cifradas |
| **Cumplir HL7 FHIR y UCUM** | Auditor | Cumplir con estándares clínicos | FHIRConverter, ValidadorAtributos | 100% de compliance |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph External["Entidades Externas"]
        Vet["Veterinario"]
        Coord["Coordinador"]
        Prop["Propietario"]
        Auditor["Auditor"]
        UMA15["UMA-15"]
        UMA17["UMA-17"]
        SENASA["SENASA"]
        HL7["HL7 FHIR"]
        UMA01["UMA-01"]
        UMA02["UMA-02"]
        UMA04["UMA-04"]
        UMA06["UMA-06"]
        UMA08["UMA-08"]
        UMA09["UMA-09"]
    end

    subgraph HAYATE["HAYATE<br/>UMA + Validation Services + ML Detection + Job Services + Reconciliation"]
        Process["Proceso de Gestion<br/>de Atributos Versionados"]
    end

    Vet -->|"Datos de gestion<br/>Firmas digitales<br/>Justificaciones"| Process
    Coord -->|"Datos de gestion<br/>Solicitudes masivas<br/>Validaciones"| Process
    Prop -->|"Solicitudes de consulta<br/>Solicitudes de exportacion<br/>Solicitudes DSAR"| Process
    Auditor -->|"Solicitudes de reportes<br/>Consultas de audit"| Process
    UMA15 -->|"Confirmaciones de<br/>sincronizacion"| Process
    UMA17 -->|"Confirmaciones de<br/>sincronizacion"| Process
    SENASA -->|"Confirmaciones de<br/>notificacion"| Process
    HL7 -->|"Confirmaciones de<br/>intercambio"| Process

    Process -->|"Confirmaciones de gestion<br/>Reportes<br/>Notificaciones<br/>Alertas"| Vet
    Process -->|"Confirmaciones de gestion<br/>Reportes<br/>Alertas"| Coord
    Process -->|"Confirmaciones de consulta<br/>Archivos exportados<br/>Alertas de tendencia"| Prop
    Process -->|"Reportes de auditoria<br/>Audit trail"| Auditor

    Process -->|"Solicitudes de sincronizacion<br/>Datos de atributos"| UMA15
    UMA15 -->|"Confirmaciones de sincronizacion"| Process

    Process -->|"Solicitudes de sincronizacion<br/>Datos de atributos criticos"| UMA17
    UMA17 -->|"Confirmaciones de sincronizacion"| Process

    Process -->|"Notificaciones de cambios<br/>criticos"| SENASA
    SENASA -->|"Confirmaciones de notificacion"| Process

    Process -->|"Solicitudes de intercambio<br/>Datos clinicos"| HL7
    HL7 -->|"Confirmaciones de intercambio"| Process

    Process -->|"Solicitudes de actualizacion"| UMA01
    UMA01 -->|"Confirmaciones de actualizacion"| Process

    Process -->|"Solicitudes de actualizacion"| UMA02
    UMA02 -->|"Confirmaciones de actualizacion"| Process

    Process -->|"Solicitudes de actualizacion de IDs"| UMA04
    UMA04 -->|"Confirmaciones de actualizacion"| Process

    Process -->|"Solicitudes de datos de nacimiento"| UMA06
    UMA06 -->|"Confirmaciones de datos"| Process

    Process -->|"Solicitudes de datos multimedia"| UMA08
    UMA08 -->|"Confirmaciones de datos"| Process

    Process -->|"Solicitudes de datos de nombres"| UMA09
    UMA09 -->|"Confirmaciones de datos"| Process

    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff

    class Vet,Coord,Prop,Auditor,UMA15,UMA17,SENASA,HL7,UMA01,UMA02,UMA04,UMA06,UMA08,UMA09 external
    class Process process
```

### 13.2. DFD Level 1 (Detailed)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph External["Entidades Externas"]
        Vet["Veterinario"]
        Coord["Coordinador"]
        Prop["Propietario"]
        Auditor["Auditor"]
        UMA15["UMA-15"]
        UMA17["UMA-17"]
        SENASA["SENASA"]
        HL7["HL7 FHIR"]
        UMA01["UMA-01"]
        UMA02["UMA-02"]
        UMA04["UMA-04"]
        UMA06["UMA-06"]
        UMA08["UMA-08"]
        UMA09["UMA-09"]
    end

    subgraph Processes["Procesos"]
        P1["1.0<br/>Validar Autenticacion<br/>y Firma Digital"]
        P2["2.0<br/>Validar Permisos"]
        P3["3.0<br/>Validar Rangos y<br/>Unidades UCUM"]
        P4["4.0<br/>Validar Coherencia<br/>Temporal"]
        P5["5.0<br/>Validar Coherencia<br/>entre Atributos"]
        P6["6.0<br/>Validar Justificacion"]
        P7["7.0<br/>Cifrar Justificacion"]
        P8["8.0<br/>Crear Nueva Version"]
        P9["9.0<br/>Cerrar Version<br/>Anterior"]
        P10["10.0<br/>Almacenar<br/>Snapshot/Delta"]
        P11["11.0<br/>Registrar en<br/>Audit Trail"]
        P12["12.0<br/>Sellar con<br/>PQC + LTV"]
        P13["13.0<br/>Emitir Eventos"]
        P14["14.0<br/>Sincronizar con<br/>UMA-15"]
        P15["15.0<br/>Sincronizar con<br/>UMA-17"]
        P16["16.0<br/>Notificar a<br/>SENASA"]
        P17["17.0<br/>Detectar Anomalias<br/>con ML"]
        P18["18.0<br/>Detectar Tendencias<br/>con ML"]
        P19["19.0<br/>Exportar Historial<br/>en HL7 FHIR"]
        P20["20.0<br/>Reconciliar con<br/>Sistemas Externos"]
        P21["21.0<br/>Gestionar Fallbacks"]
        P22["22.0<br/>Programar Jobs<br/>de Reintento"]
    end

    subgraph DataStores["Almacenes de Datos"]
        D1[("D1:<br/>PostgreSQL")]
        D2[("D2:<br/>Redis Cache")]
        D3[("D3:<br/>Kafka")]
        D4[("D4:<br/>S3 WORM")]
        D5[("D5:<br/>KIZUSHI")]
        D6[("D6:<br/>Rangos Validos")]
        D7[("D7:<br/>Configuracion<br/>Umbrales")]
        D8[("D8:<br/>Patrones<br/>Tendencia")]
    end

    Vet -->|"Token JWT + Firma Digital"| P1
    Coord -->|"Token JWT"| P1
    Prop -->|"Token JWT"| P1
    Auditor -->|"Token JWT"| P1

    P1 --> D2
    D2 --> P1
    P1 --> P2

    P2 --> P3
    P3 --> D6
    D6 --> P3
    P3 --> P4

    P4 --> P5
    P5 --> P6
    P6 --> P7

    P7 --> P8
    P8 --> P9
    P9 --> P10

    P10 --> P11
    P11 --> D5
    D5 --> P11
    P11 --> P12

    P12 --> D4
    D4 --> P12
    P12 --> P13

    P13 --> D3
    D3 --> P13

    P13 --> P14
    P14 --> UMA15
    UMA15 --> P14

    P13 --> P15
    P15 --> UMA17
    UMA17 --> P15

    P13 --> P16
    P16 --> SENASA
    SENASA --> P16

    P13 --> P17
    P17 --> D7
    D7 --> P17

    P13 --> P18
    P18 --> D8
    D8 --> P18

    P19 --> HL7
    HL7 --> P19

    P20 --> UMA15
    UMA15 --> P20
    P20 --> UMA17
    UMA17 --> P20
    P20 --> SENASA
    SENASA --> P20

    P21 --> P22
    P22 --> D2
    D2 --> P22

    P14 --> P21
    P15 --> P21
    P16 --> P21

    P17 --> Vet
    P17 --> Prop
    P18 --> Vet
    P18 --> Prop

    P19 --> Prop
    P19 --> Coord
    P19 --> Vet

    P20 --> Auditor

    P8 --> D1
    D1 --> P8
    P9 --> D1
    D1 --> P9
    P10 --> D1
    D1 --> P10
    P11 --> D1
    D1 --> P11

    classDef external fill:#e74c3c,stroke:#c0392b,color:#fff
    classDef process fill:#2ecc71,stroke:#27ae60,color:#fff
    classDef datastore fill:#f39c12,stroke:#d35400,color:#fff

    class Vet,Coord,Prop,Auditor,UMA15,UMA17,SENASA,HL7,UMA01,UMA02,UMA04,UMA06,UMA08,UMA09 external
    class P1,P2,P3,P4,P5,P6,P7,P8,P9,P10,P11,P12,P13,P14,P15,P16,P17,P18,P19,P20,P21,P22 process
    class D1,D2,D3,D4,D5,D6,D7,D8 datastore
```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen | Sensibilidad |
|-------|--------|---------|-------|------------|---------|--------------|
| **F01** | Veterinario/Coordinador/Propietario/Auditor | HAYATE | Datos de gestión, firmas digitales, justificaciones | Por solicitud | ~1KB | 🔴 Crítico |
| **F02** | HAYATE | UMA-15 | Solicitudes de sincronización, datos de atributos | Por cambio | ~1KB | 🟠 Restringido |
| **F03** | HAYATE | UMA-17 | Solicitudes de sincronización, datos de atributos críticos | Por cambio crítico | ~1KB | 🟠 Restringido |
| **F04** | HAYATE | SENASA | Notificaciones de cambios críticos | Por cambio crítico | ~1KB | 🔴 Crítico |
| **F05** | HAYATE | HL7 FHIR | Solicitudes de intercambio, datos clínicos | Por exportación | ~10KB | 🟠 Restringido |
| **F06** | HAYATE | UMA-01/02/04/06/08/09 | Solicitudes de actualización | Por evento | ~500B | 🟠 Restringido |
| **F07** | HAYATE | PostgreSQL | Atributos, versiones, snapshots, deltas, alertas | Por gestión | ~10KB | 🟠 Restringido |
| **F08** | HAYATE | Kafka | Eventos de dominio | Por gestión | ~3KB | 🟠 Restringido |
| **F09** | HAYATE | KIZUSHI | Sellado de eventos | Por gestión | ~10KB | 🔴 Crítico |
| **F10** | KIZUSHI | S3 WORM | LTV Archive + documentos | Por gestión | ~50KB | 🔴 Crítico |
| **F11** | HAYATE | Redis | Cache, circuit breakers, locks, checkpoints | Por gestión | ~1KB | 🟡 Confidencial |
| **F12** | HAYATE | Rangos Válidos | Rangos por especie/raza/edad | Por validación | ~5KB | 🟢 Público |
| **F13** | HAYATE | Configuracion Umbrales | Umbrales para detección de anomalías | Por detección | ~1KB | 🟡 Confidencial |
| **F14** | HAYATE | Patrones Tendencia | Patrones para detección de tendencias | Por detección | ~1KB | 🟡 Confidencial |

### 13.4. Consideraciones de Privacidad en Flujos de Datos

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **F01** | Datos del Veterinario/Coordinador/Propietario/Auditor | 🔴 Crítico | Encryption in transit, access control |
| **F02** | Datos de atributos | 🟠 Restringido | Hash in logs, minimal disclosure |
| **F03** | Datos de atributos críticos | 🔴 Crítico | Encryption, minimal disclosure |
| **F04** | Datos de cambios críticos | 🔴 Crítico | Encryption, access control |
| **F05** | Datos clínicos | 🟠 Restringido | HL7 FHIR security, PII masking |
| **F06** | Datos de actualización | 🟠 Restringido | Encryption, minimal disclosure |
| **F07** | Todos los datos de gestión | 🟠 Restringido | Encryption at rest, RLS, access control |
| **F08** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **F09** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **F10** | LTV Archive | 🔴 Crítico | PQC signatures, WORM storage |
| **F11** | Cache data | 🟡 Confidencial | Encryption, access control |
| **F12** | Rangos válidos | 🟢 Público | Access control |
| **F13** | Configuración de umbrales | 🟡 Confidencial | Access control |
| **F14** | Patrones de tendencia | 🟡 Confidencial | Access control |

---

## 14. Matriz de Artefactos vs. Requisitos

### 14.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura Total |
|-----------|---------------|----------------|-------------------|
| **C4 Context** | RF-001 a RF-026 | RNF-001 a RNF-006 | 100% |
| **C4 Containers** | RF-001 a RF-026 | RNF-001 a RNF-015 | 100% |
| **C4 Components** | RF-001 a RF-026 | RNF-001 a RNF-015 | 100% |
| **C4 Code** | RF-001 a RF-026 | RNF-001 a RNF-015 | 100% |
| **Event Storming** | RF-001 a RF-026 | RNF-004, RNF-007, RNF-008, RNF-010 | 100% |
| **User Journey (Veterinario)** | RF-001, RF-006, RF-014, RF-016, RF-019, RF-020 | RNF-009, RNF-011, RNF-012 | 23.1% |
| **User Journey (Coordinador/Propietario)** | RF-002, RF-003, RF-004, RF-005, RF-007 | RNF-011, RNF-012 | 19.2% |
| **Domain Storytelling** | RF-001 a RF-026 | RNF-001 a RNF-015 | 100% |
| **Example Mapping** | RF-009 a RF-016, RF-019, RF-020, RF-025 | RNF-005, RNF-007, RNF-009, RNF-013 | 53.8% |
| **Impact Mapping** | RF-001 a RF-026 | RNF-001 a RNF-015 | 100% |
| **Data Flow** | RF-001 a RF-026 | RNF-004 a RNF-008 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Veterinario | Data Architect | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:-----------:|:--------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ❌ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ❌ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey (Vet)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ✅ | ❌ | ❌ | ⚠️ | ⚠️ |
| **User Journey (Coord/Prop)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ❌ | ⚠️ | ⚠️ |
| **Domain Storytelling** | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ |
| **Example Mapping** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Impact Mapping** | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ✅ | ⚠️ | ⚠️ | ✅ | ✅ | ✅ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |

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
| **C4 Context** | RF-001 a RF-026 | RNF-001 a RNF-006 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-026 | RNF-001 a RNF-015 | — | — | — | — |
| **C4 Components** | RF-001 a RF-026 | RNF-001 a RNF-015 | — | — | — | — |
| **C4 Code** | RF-001 a RF-026 | RNF-001 a RNF-015 | — | — | — | — |
| **Event Storming** | RF-001 a RF-026 | RNF-004, RNF-007, RNF-008, RNF-010 | BR-UMA-10-001 a BR-UMA-10-015 | — | 6 eventos | UMA-10-T-I-* |
| **User Journey (Vet)** | RF-001, RF-006, RF-014, RF-016, RF-019, RF-020 | RNF-009, RNF-011, RNF-012 | BR-UMA-10-006, BR-UMA-10-007 | POST /v1/atributos/{id}/versiones | — | UMA-10-T-E-02 |
| **User Journey (Coord/Prop)** | RF-002, RF-003, RF-004, RF-005, RF-007 | RNF-011, RNF-012 | BR-UMA-10-012, BR-UMA-10-014 | GET /v1/atributos/{id} | — | UMA-10-T-E-03 |
| **Domain Storytelling** | RF-001 a RF-026 | RNF-001 a RNF-015 | BR-UMA-10-001 a BR-UMA-10-015 | POST/GET/PATCH/DELETE /v1/atributos/* | Todos | UMA-10-T-* |
| **Example Mapping** | RF-009 a RF-016, RF-019, RF-020, RF-025 | RNF-005, RNF-007, RNF-009, RNF-013 | BR-UMA-10-004 a BR-UMA-10-007, BR-UMA-10-011, BR-UMA-10-014 | POST/GET/PATCH/DELETE /v1/atributos/* | — | UMA-10-T-U-* |
| **Impact Mapping** | RF-001 a RF-026 | RNF-001 a RNF-015 | — | POST/GET/PATCH/DELETE /v1/atributos/* | Todos | — |
| **Data Flow** | RF-001 a RF-026 | RNF-004 a RNF-008 | — | POST/GET/PATCH/DELETE /v1/atributos/* | Todos | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-10-001: C4 Model con Validation Services, ML Detection y Job Services como Contenedores Separados

- **Estado**: ✅ Accepted
- **Contexto:** Los Validation Services, ML Detection Services y Job Services son componentes críticos que merecen visibilidad propia en la arquitectura.
- **Decisión**: Modelar Validation Services, ML Detection Services y Job Services como contenedores separados en C4 Level 2, con sus propios componentes específicos.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de validación, detección ML y procesamiento asíncrono
  - ✅ Fácil evolución independiente de cada servicio
  - ✅ Mejor comunicación con stakeholders
  - ⚠️ Requiere mantener sincronización entre contenedores
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Necesita documentación de interfaces de validación, ML y jobs

### 16.2. ADR-MA-10-002: Event Storming con Focus en Versionado Temporal y Sincronización Asíncrona

- **Estado**: ✅ Accepted
- **Contexto:** UC10 implica un proceso completo de gestión de atributos con versionado temporal, validación multi-nivel, sincronización con UMA-15/17/SENASA, firma digital, justificación obligatoria, detección ML y exportación HL7 FHIR.
- **Decisión**: Incluir eventos de versionado y sincronización asíncrona (AtributoVersionado, VersionRestaurada, AlertaAnomalaGenerada, AlertaTendenciaGenerada, SincronizacionCompletada, HistorialExportado) como parte central del Event Storming.
- **Consecuencias**:
  - ✅ Visibilidad completa del proceso de versionado
  - ✅ Identificación temprana de puntos de fallo regulatorio
  - ✅ Mejor diseño de fallbacks
  - ⚠️ Event Storming más complejo
  - ⚠️ Requiere expertise en versionado y sincronización
  - ⚠️ Necesita validación con Legal y Compliance

### 16.3. ADR-MA-10-003: User Journey Maps con 2 Personas Distintas

- **Estado**: ✅ Accepted
- **Contexto:** Veterinario y Coordinador/Propietario tienen necesidades y contextos muy diferentes para gestionar atributos de equinos.
- **Decisión**: Crear 2 User Journey Maps separados, uno por cada persona, con énfasis en sus pain points específicos.
- **Consecuencias**:
  - ✅ UX optimizada para cada persona
  - ✅ Identificación de pain points específicos
  - ✅ Mejor empatía con usuarios
  - ⚠️ Requiere 2x effort de research
  - ⚠️ Posible inconsistencia entre journeys
  - ⚠️ Necesita validación con usuarios reales de cada tipo

### 16.4. ADR-MA-10-004: Domain Storytelling con Focus en Versionado y Sincronización

- **Estado**: ✅ Accepted
- **Contexto:** UC10 maneja procesos complejos de versionado temporal y sincronización con sistemas externos.
- **Decisión**: Incluir consideraciones de versionado y sincronización explícitas en cada historia de dominio, con énfasis en validación con rangos/UCUM, verificación con UMA-15/17/SENASA y emisión de certificados.
- **Consecuencias**:
  - ✅ Versionado y sincronización integradas desde el diseño
  - ✅ Cumplimiento de HL7 FHIR, UCUM, SENASA, Ley 14.346
  - ✅ Mejor comunicación con Legal y Compliance
  - ⚠️ Historias más largas y complejas
  - ⚠️ Requiere expertise en versionado y sincronización
  - ⚠️ Necesita validación con Legal y Compliance

### 16.5. ADR-MA-10-005: Example Mapping con Reglas de Validación y Sincronización Específicas

- **Estado**: ✅ Accepted
- **Contexto:** UC10 tiene reglas de negocio únicas (rangos por especie/raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos, firma digital, justificación, snapshot+delta, detección ML, exportación FHIR) que no existen en otros UCs.
- **Decisión**: Crear examples específicos para cada regla de validación y sincronización única de UC10, con énfasis en edge cases de compliance.
- **Consecuencias**:
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD específicos de UC10
  - ✅ Detección temprana de ambigüedades regulatorias
  - ⚠️ Requiere tiempo de workshop con Legal y Compliance
  - ⚠️ Puede generar muchos examples
  - ⚠️ Necesita mantenimiento con cambios regulatorios

### 16.6. ADR-MA-10-006: Impact Mapping con Métricas de Versionado y Sincronización

- **Estado**: ✅ Accepted
- **Contexto:** UC10 tiene objetivos de versionado y sincronización explícitos (100% atributos versionados, 99% validación con rangos/UCUM, 100% notificaciones a UMA-15/17/SENASA, 100% audit trail inmutable, 100% protección de justificaciones) que deben medirse.
- **Decisión**: Incluir métricas de versionado y sincronización en el Impact Mapping, junto con métricas de negocio tradicionales.
- **Consecuencias**:
  - ✅ Alineación clara con objetivos de versionado y sincronización
  - ✅ Métricas de éxito de versionado y sincronización definidas
  - ✅ Priorización basada en impacto regulatorio
  - ⚠️ Requiere participación de Legal y Compliance
  - ⚠️ Puede cambiar con cambios regulatorios
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-10-007: Data Flow Diagram con Clasificación de Sensibilidad de Justificaciones

- **Estado**: ✅ Accepted
- **Contexto:** UC10 maneja datos con diferentes niveles de sensibilidad (justificaciones = 🔴 Crítico, atributos = 🟡 Confidencial, eventos sellados = 🔴 Crítico, LTV Archives = 🔴 Crítico).
- **Decisión**: Incluir clasificación de sensibilidad de justificaciones en cada flujo de datos del DFD, con controles específicos por nivel.
- **Consecuencias**:
  - ✅ Visibilidad de flujos de datos de justificaciones
  - ✅ Identificación de puntos de control de compliance de justificaciones
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios regulatorios
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con Legal y DPO

### 16.8. ADR-MA-10-008: Circuit Breakers Explícitos en C4 Components

- **Estado**: ✅ Accepted
- **Contexto:** Los UMA-15, UMA-17, SENASA APIs y HL7 FHIR pueden fallar o tener latencia alta, requiriendo circuit breakers.
- **Decisión**: Modelar circuit breakers explícitos en SincronizadorUMA15, SincronizadorUMA17, NotificadorSENASA y FHIRConverter en C4 Level 3, con fallback a validación local, notificación diferida, buffer+retry y reconciliación periódica respectivamente.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Gestión no bloqueada
  - ✅ Mejor experiencia de usuario
  - ⚠️ Complejidad adicional de implementación
  - ⚠️ Requiere monitoring de circuit breakers
  - ⚠️ Necesita job de reconciliación

### 16.9. ADR-MA-10-009: Fallback Manager como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** UC10 tiene 3 fallbacks específicos: UMA-15 asíncrono, UMA-17 asíncrono, SENASA asíncrono.
- **Decisión**: Modelar FallbackManager como componente dedicado con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de fallback
  - ✅ Fácil evolución independiente del fallback
  - ✅ Mejor monitoring de uso de fallback
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con otros componentes
  - ⚠️ Necesita alertas para fallos de fallback

### 16.10. ADR-MA-10-010: Reconciliation Service como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** UC10 requiere reconciliación periódica con UMA-15, UMA-17 y SENASA para detectar inconsistencias.
- **Decisión**: Modelar ReconciliationService como componente dedicado con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de reconciliación
  - ✅ Fácil evolución independiente de la reconciliación
  - ✅ Mejor monitoring de reconciliación
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con sistemas externos
  - ⚠️ Necesita alertas para inconsistencias

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-MA-10-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Ejecución en CI/CD + living documentation | Tech Lead |
| **RISK-MA-10-002** | Event Storming sin participación de Legal y Compliance | 3 | 4 | 12 | Workshop obligatorio con Legal + Compliance + domain experts | Product Owner |
| **RISK-MA-10-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research con Veterinario/Coordinador/Propietario + usability testing | UX Designer |
| **RISK-MA-10-004** | Example Mapping genera demasiados examples para reglas de validación y sincronización | 3 | 2 | 6 | Priorización de examples críticos + review con Legal y Compliance | QA Lead |
| **RISK-MA-10-005** | Impact Mapping no incluye métricas de versionado y sincronización | 2 | 4 | 8 | Incluir Legal y Compliance en workshop de Impact Mapping | Product Owner |
| **RISK-MA-10-006** | Data Flow no considera flujos de justificaciones | 3 | 4 | 12 | Incluir Validation Services en DFD + validación con Legal y DPO | Security Engineer |
| **RISK-MA-10-007** | C4 Model no refleja complejidad de Validation Services, ML Detection y Job Services | 2 | 3 | 6 | Documentar Validation Services, ML Detection y Job Services en C4 Components + validation con architects | Architect |
| **RISK-MA-10-008** | Domain Storytelling no cubre casos de fallback y reconciliación | 2 | 4 | 8 | Incluir historias específicas de fallback y reconciliación + validation con Legal y Compliance | Business Analyst |
| **RISK-MA-10-009** | UMA-15/17/SENASA APIs cambian sin aviso | 3 | 4 | 12 | Versioned integration + monitoring + fallback graceful | Integration Lead |
| **RISK-MA-10-010** | HL7 FHIR requirements cambian frecuentemente | 3 | 3 | 9 | Regulatory monitoring + flexible architecture | Legal Counsel |
| **RISK-MA-10-011** | Volumen de versiones mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + snapshot/delta optimization | SRE Lead |
| **RISK-MA-10-012** | Atributos inconsistentes | 4 | 3 | 12 | Validación exhaustiva + reconciliación periódica | QA Lead |
| **RISK-MA-10-013** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-MA-10-014** | Pérdida de progreso en gestión | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-MA-10-015** | Justificaciones con datos personales expuestas | 2 | 5 | 10 | Cifrado AES-256-GCM + control de acceso + audit trail | DPO + Security Lead |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | Requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-10) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | Flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-10) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-10) | Máquina de estados |
| `06_Robustness_Diagram.md` (UMA-10) | Componentes BCE |
| `07_Sequence_Diagram.md` (UMA-10) | Interacciones |
| `08_Final_Class_Design.md` (UMA-10) | Diseño de clases |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Tests basados en ejemplos |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Product_Vision.md` | Objetivos de negocio para Impact Mapping |
| `Stakeholder_Map.md` | Actores para User Journey |
| `09_Cryptographic_Standards.md` | PQC + LTV en Event Storming |
| `10_Privacy_Framework.md` | Privacidad en Data Flow (GDPR Art. 5, 7, 16, 20) |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (HL7 FHIR, UCUM, SENASA, Ley 14.346) |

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
| **Mermaid** | Mermaid.js | https://mermaid.js.org/ | Diagramas modernos |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Notificación de atributos críticos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |

### 18.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **C4 Model** | Structurizr, Mermaid, draw.io | Diagramas de arquitectura |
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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, 2 User Journey Maps (Veterinario, Coordinador/Propietario), 6 Domain Stories, 10 Example Mappings, Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 10 ADRs y 15 riesgos |

---

## 20. Anexos

- **Anexo A:** C4 Model Diagrams en Mermaid (source code)
- **Anexo B:** Event Storming Board en Miro (link)
- **Anexo C:** User Journey Maps en Figma (link)
- **Anexo D:** Domain Storytelling Diagrams en draw.io (source)
- **Anexo E:** Example Mapping Cards (PDF)
- **Anexo F:** Impact Mapping en Miro (link)
- **Anexo G:** Data Flow Diagrams en Mermaid (source code)
- **Anexo H:** C4 Model Specification (https://c4model.com/)
- **Anexo I:** Event Storming Guide (https://www.eventstorming.com/)
- **Anexo J:** User Journey Mapping Guide (https://www.nngroup.com/articles/customer-journey-mapping/)
- **Anexo K:** Domain Storytelling Book (https://domainstorytelling.org/)
- **Anexo L:** Example Mapping Guide (https://cucumber.io/docs/communication/example-mapping/)
- **Anexo M:** Impact Mapping Book (https://impactmapping.org/)
- **Anexo N:** Data Flow Diagrams Guide (https://en.wikipedia.org/wiki/Data-flow_diagram)
- **Anexo O:** HL7 FHIR R4 Specification
- **Anexo P:** UCUM Specification
- **Anexo Q:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo R:** ISO 11784/11785 Standard
- **Anexo S:** UELN Standard (WAHO)
- **Anexo T:** SENASA Resolución 211/2019
- **Anexo U:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo V:** GDPR Art. 5, 7, 16, 20
- **Anexo W:** Catálogo de Atributos Versionables con Rangos por Raza y Edad
- **Anexo X:** Especificación de Conversión de Unidades (UCUM)
- **Anexo Y:** Configuración de Firma Digital para Veterinarios
- **Anexo Z:** Procedimiento de Detección de Anomalías y Tendencias
- **Anexo AA:** Procedimiento de Exportación de Historial Clínico
- **Anexo AB:** Procedimiento de Sincronización con UMA-15/17
- **Anexo AC:** Procedimiento de Notificación a SENASA
- **Anexo AD:** Procedimiento de Fallback y Reconciliación
- **Anexo AE:** Procedimiento de Recuperación ante Fallos
- **Anexo AF:** Procedimiento de Auditoría de Cambios

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio, legal, compliance y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-10. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Domain Architects, Veterinarios, Legal Counsel, Compliance Officers y DPOs.</i>
</div>