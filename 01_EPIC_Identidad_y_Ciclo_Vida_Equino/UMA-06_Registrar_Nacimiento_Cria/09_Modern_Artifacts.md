# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Product Owners, Business Analysts, UX Designers, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC06](#8-event-storming-del-uc06)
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

Este **Modern Artifacts** documento complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-06: Registrar Nacimiento**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema, con énfasis en las particularidades únicas de este UC:

- **Registro de nacimiento** con información genealógica completa
- **Vinculación con padres** (madre y padre verificados)
- **Asignación de identificadores provisionales** (UELN provisional, código de caso)
- **Validación de información genealógica** con stud books oficiales
- **Verificación de parentesco mediante DNA** (opcional pero recomendado)
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración bidireccional** con UMA-05 (detección duplicados) y UMA-11 (genealogía)
- **Fallback graceful** a validación manual, notificación diferida y certificado temporal
- **Protección especial** para datos DNA (GDPR Art. 9) con ZKP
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
11. **Garantizar compliance regulatorio** (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9)
12. **Modelar genealogía** como eje central del registro

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code)
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots regulatorios
- ✅ **User Journey Map** con 3 personas (Coordinador, Veterinario, Propietario)
- ✅ **Domain Storytelling** con 6 historias de dominio específicas de UC06
- ✅ **Example Mapping** con 10 reglas de negocio regulatorias y de privacidad
- ✅ **Impact Mapping** con objetivos, actores, impactos y entregables
- ✅ **Data Flow Diagram** con flujos de datos críticos incluyendo protección DNA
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
| `01_Requirements_Specification.md` (UMA-06) | **Fuente**: 70 RFs + 65 RNFs |
| `02_Use_Case_Diagram.md` (UMA-06) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-06) | **Complementa**: modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-06) | **Complementa**: máquina de estados |
| `06_Robustness_Diagram.md` (UMA-06) | **Complementa**: componentes BCE |
| `07_Sequence_Diagram.md` (UMA-06) | **Complementa**: interacciones |
| `08_Final_Class_Design.md` (UMA-06) | **Complementa**: diseño de clases |
| `10_UC_Specific_Data_Model.md` | **Evoluciona**: modelo de datos específico |

---

## 2. Metodologías y Estándares Aplicados

### 2.1. C4 Model (Simon Brown)

**Niveles de abstracción:**

| Nivel | Nombre | Audiencia | Propósito |
|-------|--------|-----------|-----------|
| **Level 1** | System Context | Todos los stakeholders | Visión general del sistema y actores externos regulatorios |
| **Level 2** | Container | Arquitectos, DevOps | Tecnologías y contenedores (incluyendo servicios de stud books y DNA) |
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

1. **Awareness**: Usuario toma conciencia de la necesidad de registrar un nacimiento
2. **Consideration**: Usuario evalúa opciones y reúne documentación
3. **Decision**: Usuario decide usar HAYATE para registro
4. **Action**: Usuario ejecuta la acción (registrar, validar, certificar)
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
| **MA12** | **Genealogy-Aware** | Gestión genealógica integrada | Event Storming, Domain Storytelling |
| **MA13** | **Certification-Aware** | Certificación con validez legal modelada | User Journey, Example Mapping |
| **MA14** | **Privacy-Aware** | Protección de datos DNA (GDPR Art. 9) | Data Flow, Example Mapping |
| **MA15** | **Graceful Fallback** | Fallbacks graceful modelados | Event Storming, Domain Storytelling |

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
| **Privacy** | No considerado | GDPR Art. 9 explícito |
| **Genealogía** | No modelada | Genealogía como eje central |
| **Certificación** | No modelada | Certificación con validez legal |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```plantuml
@startuml UC06_C4_Context
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title C4 Level 1 - System Context - UC06 (HAYATE)

Person(coordinador, "Coordinador de Santuario", "Registra nacimientos con información genealógica completa")
Person(veterinario, "Veterinario DNA", "Verifica parentesco mediante análisis DNA")
Person(propietario, "Propietario", "Solicita certificado de nacimiento con validez legal")

System_Ext(senasa, "SENASA", "Notificación oficial de nacimientos")
System_Ext(studbook, "Stud Books", "Validación oficial de genealogía")
System_Ext(dnalab, "Laboratorio DNA", "Verificación de parentesco mediante DNA")
System_Ext(uma05, "UMA-05", "Detección de duplicados en nacimientos")
System_Ext(uma11, "UMA-11", "Gestión de genealogía")

System(hayate, "HAYATE\n(Incluye motor UMA + Stud Book Services + DNA Services + Certification Services)", "Sistema de Gestión Equina Premium con registro genealógico de nacimientos")

Rel(coordinador, hayate, "Registra nacimiento / Vincula padres / Solicita certificado")
Rel(veterinario, hayate, "Verifica DNA (emite resultado)")
Rel(propietario, hayate, "Solicita certificado / Consulta genealogía")

Rel(hayate, senasa, "Notifica nacimiento")
Rel(hayate, studbook, "Valida genealogía")
Rel(hayate, dnalab, "Verifica parentesco")
Rel(hayate, uma05, "Detecta duplicados")
Rel(hayate, uma11, "Registra genealogía")

SHOW_LEGEND()
@enduml

```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Coordinador de Santuario** | Person | Usuario primario que registra nacimientos | Registrar información genealógica, vincular padres, solicitar certificados |
| **Veterinario DNA** | Person | Usuario primario que verifica parentesco | Realizar verificación DNA, emitir resultados |
| **Propietario** | Person | Usuario primario que solicita certificados | Solicitar certificados, consultar genealogía |
| **SENASA** | External System | Servicio Nacional de Sanidad y Calidad Agroalimentaria | Recibir notificación de nacimientos |
| **Stud Books** | External System | Registros genealógicos oficiales | Validar pureza de raza y líneas de sangre |
| **Laboratorio DNA** | External System | Laboratorio certificado de análisis DNA | Verificar parentesco biológico |
| **UMA-05** | External System | UC de detección de duplicados | Detectar duplicados en nacimientos |
| **UMA-11** | External System | UC de gestión de genealogía | Registrar relaciones genealógicas |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium con motor UMA + servicios especializados | Registrar nacimientos con genealogía completa |

### 4.3. Relaciones y Flujos

| Origen | Destino | Relación | Frecuencia | Protocolo |
|--------|---------|----------|------------|-----------|
| **Coordinador** | HAYATE | Registra nacimiento | Alta (diaria) | HTTPS + Web |
| **Veterinario** | HAYATE | Verifica DNA | Media (semanal) | HTTPS + Web |
| **Propietario** | HAYATE | Solicita certificado | Baja (por nacimiento) | HTTPS + Web |
| **HAYATE** | SENASA | Notifica nacimiento | Por registro | REST API |
| **HAYATE** | Stud Books | Valida genealogía | Por registro | REST API |
| **HAYATE** | Laboratorio DNA | Verifica parentesco | Por registro (opcional) | REST API |
| **HAYATE** | UMA-05 | Detecta duplicados | Por registro | Event-driven + REST |
| **HAYATE** | UMA-11 | Registra genealogía | Por registro | Event-driven + REST |

### 4.4. Límites del Sistema

**Incluido en HAYATE (Motor UMA + Servicios Especializados):**
- Registro de nacimiento con información genealógica completa
- Vinculación con padres verificados
- Asignación de identificadores provisionales (UELN, código de caso)
- Validación de información genealógica con stud books
- Verificación de parentesco mediante DNA (opcional)
- Emisión de certificado de nacimiento con validez legal
- Notificación a organismos regulatorios (SENASA, stud books)
- Integración bidireccional con UMA-05 y UMA-11
- Fallback graceful (validación manual, notificación diferida, certificado temporal)
- Protección especial de datos DNA (GDPR Art. 9)
- Audit trail inmutable con firmas PQC + LTV

**Excluido de HAYATE (otros motores/sistemas):**
- Creación de equino identificado (→ **UMA-01**)
- Creación de equino NN (→ **UMA-02**)
- Regularización de identidad (→ **UMA-03**)
- Gestión de identificadores (→ **UMA-04**)
- Detección de duplicados (→ **UMA-05**)
- Gestión de genealogía completa (→ **UMA-11**)
- Pasaporte de Vida (→ **UMA-17**)
- Transiciones de estado vital (→ **UMA-18**)
- Legal Hold management (→ **UMA-20**)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```plantuml
@startuml UC06_C4_Containers
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title C4 Level 2 - Containers - UC06 (HAYATE)

Person(coordinador, "Coordinador")
Person(veterinario, "Veterinario")
Person(propietario, "Propietario")

System_Boundary(hayate, "HAYATE System") {
    Container(webapp, "Web Application", "React, TypeScript", "Interfaz web para registro de nacimientos")
    Container(api, "API Gateway", "NestJS, TypeScript", "REST API para registro/certificación")
    Container(uma, "UMA Engine", "Node.js, TypeScript", "Motor de identidad equina con foco en registro genealógico")
    Container(studbook, "Stud Book Services", "Node.js, TypeScript", "Validación con stud books oficiales")
    Container(dna, "DNA Services", "Node.js, TypeScript", "Verificación DNA con GDPR Art. 9")
    Container(cert, "Certification Services", "Node.js, TypeScript", "Emisión de certificados con validez legal")
    Container(shugo, "SHUGO IAM", "Go, OAuth 2.0", "Autenticación y autorización")
    Container(kizushi, "KIZUSHI", "Rust, gRPC", "Audit trail con PQC + LTV")
    Container(hito, "HITO", "Node.js, TypeScript", "Gestión de actores humanos")
    Container(notify, "NOTIFY", "Node.js, TypeScript", "Notificaciones y alertas")
    Container(scheduler, "Job Scheduler", "Node.js, Bull", "Reintentos programados")
    ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+", "Base de datos principal con RLS + append-only")
    ContainerDb(redis, "Redis", "Redis 7+", "Cache, circuit breakers, distributed locks")
    ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+", "Event streaming")
    ContainerDb(s3, "S3 WORM", "AWS S3", "Almacenamiento inmutable de LTV Archives")
}

System_Ext(senasa, "SENASA API")
System_Ext(studbook_ext, "Stud Book APIs")
System_Ext(dnalab, "DNA Lab API")
System_Ext(uma05, "UMA-05")
System_Ext(uma11, "UMA-11")

Rel(coordinador, webapp, "HTTPS")
Rel(veterinario, webapp, "HTTPS")
Rel(propietario, webapp, "HTTPS")
Rel(webapp, api, "HTTPS")
Rel(api, uma, "gRPC")
Rel(uma, studbook, "gRPC")
Rel(uma, dna, "gRPC")
Rel(uma, cert, "gRPC")
Rel(uma, shugo, "HTTPS")
Rel(uma, kizushi, "gRPC")
Rel(uma, hito, "HTTPS")
Rel(uma, notify, "Kafka")
Rel(uma, scheduler, "REST")
Rel(studbook, studbook_ext, "HTTPS")
Rel(studbook, senasa, "HTTPS")
Rel(dna, dnalab, "HTTPS")
Rel(uma, uma05, "Event-driven")
Rel(uma, uma11, "Event-driven")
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
| **Web Application** | React, TypeScript, Next.js | Interfaz web para registro de nacimientos | 99.9% uptime |
| **API Gateway** | NestJS, TypeScript, Kong | REST API para registro/certificación | 99.99% uptime |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de registro genealógico | 99.99% uptime |
| **Stud Book Services** | Node.js, TypeScript | Validación con stud books oficiales | 99.9% uptime |
| **DNA Services** | Node.js, TypeScript | Verificación DNA con GDPR Art. 9 | 99.9% uptime |
| **Certification Services** | Node.js, TypeScript | Emisión de certificados con validez legal | 99.9% uptime |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable, sellado criptográfico | 99.99% uptime |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos | 99.9% uptime |
| **NOTIFY** | Node.js, TypeScript | Notificaciones y alertas | 99.5% uptime |
| **Job Scheduler** | Node.js, Bull | Reintentos programados | 99.9% uptime |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID con RLS + append-only | 99.99% uptime |
| **Redis** | Redis 7+ | Cache, circuit breakers, distributed locks | 99.9% uptime |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de LTV Archives | 99.999999999% durability |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos |
|--------|---------|-----------|------------|-------|
| **Web App** | API Gateway | HTTPS | Por request | JSON |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf |
| **UMA Engine** | Stud Book Services | gRPC | Por registro | Protobuf |
| **UMA Engine** | DNA Services | gRPC | Por registro (opcional) | Protobuf |
| **UMA Engine** | Certification Services | gRPC | Por registro | Protobuf |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf |
| **UMA Engine** | HITO | HTTPS | Por request | JSON |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents |
| **UMA Engine** | Job Scheduler | REST | Por programación | JSON |
| **Stud Book Services** | Stud Book APIs | HTTPS | Por validación | JSON |
| **Stud Book Services** | SENASA API | HTTPS | Por notificación | JSON |
| **DNA Services** | DNA Lab API | HTTPS | Por verificación | JSON |
| **UMA Engine** | UMA-05 | Event-driven | Por registro | CloudEvents |
| **UMA Engine** | UMA-11 | Event-driven | Por registro | CloudEvents |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON |
| **UMA Engine** | S3 WORM | HTTPS | Por documento | Binary |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine

```plantuml
@startuml UC06_C4_Components
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 3 - Components - UMA Engine + Stud Book + DNA + Certification

Container_Boundary(uma, "UMA Engine") {
    Component(nacregcoord, "Nacimiento\nRegistration\nCoordinator", "TypeScript", "Orquesta todas las operaciones de registro de nacimiento")
    Component(authval, "Authentication\nValidator", "TypeScript", "Valida tokens JWT con SHUGO")
    Component(authzval, "Authorization\nValidator", "TypeScript", "Valida permisos RBAC/ABAC/ReBAC")
    Component(parentval, "Parent\nValidator", "TypeScript", "Valida existencia y estado de padres")
    Component(compval, "Compatibility\nValidator", "TypeScript", "Valida compatibilidad de razas")
    Component(uelngen, "UELN\nGenerator", "TypeScript", "Genera UELN provisional único")
    Component(codigogen, "CodigoCaso\nGenerator", "TypeScript", "Genera código de caso único")
    Component(studbookval, "StudBook\nValidator", "TypeScript", "Valida genealogía con stud books")
    Component(dnaverif, "DNA Verification\nService", "TypeScript", "Gestiona verificación DNA")
    Component(dnaresultval, "DNA Result\nValidator", "TypeScript", "Valida resultados DNA")
    Component(certissuer, "Certificate\nIssuer", "TypeScript", "Emite certificados de nacimiento")
    Component(genealogysvc, "Genealogy\nService", "TypeScript", "Gestiona relaciones genealógicas")
    Component(uma05int, "UMA-05\nIntegration", "TypeScript", "Integra con UMA-05 para detección de duplicados")
    Component(uma11int, "UMA-11\nIntegration", "TypeScript", "Integra con UMA-11 para gestión de genealogía")
    Component(fallbackmgr, "Fallback\nManager", "TypeScript", "Gestiona fallbacks graceful")
    Component(notifsvc, "Notification\nService", "TypeScript", "Gestiona notificaciones a organismos")
    Component(auditmgr, "Audit Trail\nManager", "TypeScript", "Gestiona audit trail inmutable")
    Component(persistmgr, "Persistence\nManager", "TypeScript", "Persiste datos en PostgreSQL")
    Component(eventpub, "Event\nPublisher", "TypeScript", "Publica eventos en Kafka")
    Component(sealmgr, "Sealing\nManager", "TypeScript", "Sella eventos con PQC + LTV")
    Component(stakenotif, "Stakeholder\nNotifier", "TypeScript", "Notifica a stakeholders")
    Component(photoenc, "Photo Encryption\nService", "TypeScript", "Cifra fotos del potro")
    Component(dnaenc, "DNA Data\nEncryption", "TypeScript", "Cifra datos DNA")
    Component(jobscheduler, "Job Scheduler\nService", "TypeScript", "Gestiona jobs de reintento")
    Component(consentval, "Consent\nValidator", "TypeScript", "Valida consentimiento para DNA")
    Component(zkpgen, "ZKP\nGenerator", "TypeScript", "Genera Zero-Knowledge Proofs")

    Component(equino, "Equino\nAggregate", "TypeScript", "Aggregate Root del dominio")
    Component(nacimiento, "Nacimiento\nEntity", "TypeScript", "Entity de nacimiento")
    Component(certificado, "Certificado\nEntity", "TypeScript", "Entity de certificado")
    Component(valgen, "Validacion\nGenealogica Entity", "TypeScript", "Entity de validación")
    Component(verifdna, "Verificacion\nDNA Entity", "TypeScript", "Entity de verificación DNA")
    Component(genealogia, "Genealogia\nEntity", "TypeScript", "Entity de genealogía")

    Component(ueln, "UELNProvisional\nVO", "TypeScript", "VO UELN provisional")
    Component(codigo, "CodigoCaso\nVO", "TypeScript", "VO código de caso")
    Component(fecha, "FechaNacimiento\nVO", "TypeScript", "VO fecha de nacimiento")
    Component(lugar, "LugarNacimiento\nVO", "TypeScript", "VO lugar de nacimiento")
    Component(sexo, "Sexo\nVO", "TypeScript", "VO sexo")
    Component(raza, "Raza\nVO", "TypeScript", "VO raza")
    Component(color, "ColorCapa\nVO", "TypeScript", "VO color/capa")
    Component(caract, "Caracteristicas\nVO", "TypeScript", "VO características")
    Component(foto, "Foto\nVO", "TypeScript", "VO foto")
    Component(resultdna, "ResultadoDNA\nVO", "TypeScript", "VO resultado DNA")
}

Container_Boundary(studbook, "Stud Book Services") {
    Component(studbookclient, "StudBook\nClient", "TypeScript", "Cliente de stud books")
}

Container_Boundary(dna, "DNA Services") {
    Component(dnalabclient, "DNA Lab\nClient", "TypeScript", "Cliente de laboratorio DNA")
}

Container_Boundary(cert, "Certification Services") {
    Component(kizushiclient, "KIZUSHI\nClient", "TypeScript", "Cliente de KIZUSHI")
}

Container(api, "API Gateway", "NestJS")
Container(shugo, "SHUGO IAM", "Go")
Container(kizushi, "KIZUSHI", "Rust")
Container(hito, "HITO", "Node.js")
Container(notify, "NOTIFY", "Node.js")
Container(scheduler, "Job Scheduler", "Node.js")
Container(senasa, "SENASA API", "External")
Container(studbook_ext, "Stud Book APIs", "External")
Container(dnalab, "DNA Lab API", "External")
Container(uma05, "UMA-05", "Node.js")
Container(uma11, "UMA-11", "Node.js")
ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+")
ContainerDb(kafka, "Apache Kafka", "Kafka 3.5+")
ContainerDb(s3, "S3 WORM", "AWS S3")

Rel(api, nacregcoord, "CRUD operations")
Rel(nacregcoord, authval, "validateToken()")
Rel(nacregcoord, authzval, "checkPermission()")
Rel(nacregcoord, parentval, "validateParents()")
Rel(nacregcoord, compval, "validateCompatibility()")
Rel(nacregcoord, uelngen, "generateUELN()")
Rel(nacregcoord, codigogen, "generateCodigoCaso()")
Rel(nacregcoord, studbookval, "validateWithStudBook()")
Rel(nacregcoord, dnaverif, "verifyDNA()")
Rel(nacregcoord, certissuer, "issueCertificate()")
Rel(nacregcoord, genealogysvc, "registerGenealogy()")
Rel(nacregcoord, uma05int, "detectDuplicates()")
Rel(nacregcoord, uma11int, "registerInUMA11()")
Rel(nacregcoord, fallbackmgr, "handleFallbacks()")
Rel(nacregcoord, auditmgr, "logAuditEntry()")
Rel(nacregcoord, persistmgr, "persistData()")
Rel(nacregcoord, eventpub, "publishEvents()")
Rel(nacregcoord, sealmgr, "sealEvents()")
Rel(nacregcoord, stakenotif, "notifyStakeholders()")

Rel(studbookval, studbookclient, "validateGenealogy()")
Rel(studbookclient, studbook_ext, "REST call")

Rel(dnaverif, dnalabclient, "verifyParentage()")
Rel(dnalabclient, dnalab, "REST call")
Rel(dnaverif, dnaenc, "encryptDNAData()")
Rel(dnaverif, zkpgen, "generateZKPProof()")
Rel(dnaverif, consentval, "validateConsent()")
Rel(dnaverif, dnaresultval, "validateResult()")

Rel(certissuer, kizushiclient, "sealCertificate()")
Rel(kizushiclient, kizushi, "gRPC call")

Rel(genealogysvc, uma11, "registerGenealogy()")
Rel(uma05int, uma05, "detectDuplicates()")
Rel(uma11int, uma11, "registerGenealogy()")

Rel(fallbackmgr, jobscheduler, "scheduleRetryJob()")
Rel(notifsvc, senasa, "notifyBirth()")
Rel(notifsvc, studbook_ext, "notifyRegistration()")
Rel(stakenotif, notify, "notifyStakeholders()")

Rel(persistmgr, postgres, "INSERT/UPDATE")
Rel(eventpub, kafka, "publish(topic, event)")
Rel(sealmgr, kizushi, "sealEvent()")
Rel(sealmgr, s3, "storeInWORM()")

SHOW_LEGEND()
@enduml

```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA |
|------------|-----------------|--------------|-----|
| **NacimientoRegistrationCoordinator** | Orquestar todas las operaciones de registro de nacimiento | Todos los demás componentes | < 3500ms total |
| **AuthenticationValidator** | Validar autenticación con SHUGO | SHUGO IAM | < 50ms |
| **AuthorizationValidator** | Validar permisos RBAC/ABAC/ReBAC | SHUGO IAM | < 50ms |
| **ParentValidator** | Validar existencia y estado de padres | HITO | < 100ms |
| **CompatibilityValidator** | Validar compatibilidad de razas | — | < 50ms |
| **UELNGenerator** | Generar UELN provisional único | Redis | < 50ms |
| **CodigoCasoGenerator** | Generar código de caso único | Redis | < 50ms |
| **StudBookValidator** | Validar genealogía con stud books | Stud Book Client, FallbackManager | < 2000ms |
| **DNAVerificationService** | Gestionar verificación DNA | DNA Lab Client, DNADataEncryption, ZKPGenerator | Variable |
| **DNAResultValidator** | Validar resultados DNA | — | < 100ms |
| **CertificateIssuer** | Emitir certificado de nacimiento | SealingManager, FallbackManager | < 1000ms |
| **GenealogyService** | Gestionar relaciones genealógicas | UMA-11 Integration | < 500ms |
| **UMA05Integration** | Integrar con UMA-05 para detección de duplicados | UMA-05 | < 1000ms |
| **UMA11Integration** | Integrar con UMA-11 para gestión de genealogía | UMA-11 | < 500ms |
| **FallbackManager** | Gestionar fallbacks graceful | JobSchedulerService | < 100ms |
| **NotificationService** | Gestionar notificaciones a organismos | SENASA Client, Stud Book Client | < 2000ms |
| **AuditTrailManager** | Gestionar audit trail inmutable | KIZUSHI | < 200ms |
| **PersistenceManager** | Persistir datos en PostgreSQL con ACID | PostgreSQL | < 80ms |
| **EventPublisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms |
| **SealingManager** | Sellar eventos con PQC + LTV en KIZUSHI | KIZUSHI, S3 | < 500ms |
| **StakeholderNotifier** | Notificar a stakeholders | NOTIFY, SENASA, Stud Books | < 500ms |
| **PhotoEncryptionService** | Cifrar fotos del potro | — | < 100ms |
| **DNADataEncryption** | Cifrar datos DNA | — | < 100ms |
| **JobSchedulerService** | Gestionar jobs de reintento | Bull | < 100ms |
| **ConsentValidator** | Validar consentimiento para DNA | — | < 50ms |
| **ZKPGenerator** | Generar Zero-Knowledge Proofs | circom, snarkjs | < 500ms |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **Equino Aggregate** | Aggregate Root | Controlar todas las operaciones de registro de nacimiento | 22 invariantes |
| **Nacimiento Entity** | Entity | Representar registro de nacimiento | 6 invariantes |
| **CertificadoNacimiento Entity** | Entity | Representar certificado de nacimiento | 5 invariantes |
| **ValidacionGenealogica Entity** | Entity | Representar validación de genealogía | 4 invariantes |
| **VerificacionDNA Entity** | Entity | Representar verificación DNA | 6 invariantes |
| **Genealogia Entity** | Entity | Representar relación genealógica | 3 invariantes |
| **UELNProvisional VO** | Value Object | Representar UELN provisional | Formato estándar |
| **CodigoCaso VO** | Value Object | Representar código de caso | Formato estándar |
| **FechaNacimiento VO** | Value Object | Representar fecha de nacimiento | No futura, no < 1950 |
| **LugarNacimiento VO** | Value Object | Representar lugar de nacimiento | 1-255 chars |
| **Sexo VO** | Value Object | Representar sexo | Macho/Hembra/Capon |
| **Raza VO** | Value Object | Representar raza | Catálogo de razas |
| **ColorCapa VO** | Value Object | Representar color/capa | Catálogo de colores |
| **CaracteristicasDistintivas VO** | Value Object | Representar características | Texto libre |
| **Foto VO** | Value Object | Representar foto | Cifrada |
| **ResultadoDNA VO** | Value Object | Representar resultado DNA | Probabilidad 0.0-1.0 |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del NacimientoRegistrationCoordinator

```plantuml
@startuml UC06_C4_Code
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 4: Code — NacimientoRegistrationCoordinatorService (疾風)

package "application/services" {
    class NacimientoRegistrationCoordinatorService {
        - equinoRepo: EquinoRepository
        - nacimientoRepo: NacimientoRepository
        - certificadoRepo: CertificadoRepository
        - validacionRepo: ValidacionGenealogicaRepository
        - verificacionDNARepo: VerificacionDNARepository
        - authVal: AuthenticationValidator
        - authzVal: AuthorizationValidator
        - parentVal: ParentValidator
        - compatVal: CompatibilityValidator
        - uelnGen: UELNGenerator
        - codigoGen: CodigoCasoGenerator
        - studBookVal: StudBookValidator
        - dnaVerif: DNAVerificationService
        - certIssuer: CertificateIssuer
        - genealogySvc: GenealogyService
        - uma05Int: UMA05Integration
        - uma11Int: UMA11Integration
        - fallbackMgr: FallbackManager
        - auditMgr: AuditTrailManager
        - persistMgr: PersistenceManager
        - eventPub: EventPublisher
        - sealMgr: SealingManager
        - stakeholderNotif: StakeholderNotifier
        - uow: UnitOfWork
        + registrarNacimiento(command: RegistrarNacimientoCommand, actor: ActorContext): Promise<Result<NacimientoResponse, Error>>
        + emitirCertificado(nacimientoId: UUID, command: EmitirCertificadoCommand, actor: ActorContext): Promise<Result<CertificadoResponse, Error>>
        + validarGenealogia(nacimientoId: UUID, actor: ActorContext): Promise<Result<ValidacionResponse, Error>>
        + verificarDNA(nacimientoId: UUID, command: VerificarDNACommand, actor: ActorContext): Promise<Result<VerificacionResponse, Error>>
        + consultarNacimiento(nacimientoId: UUID, actor: ActorContext): Promise<Result<NacimientoResponse, Error>>
        + listarNacimientos(filtros: FiltrosNacimiento, actor: ActorContext): Promise<Result<Nacimiento[], Error>>
        + consultarAuditTrail(nacimientoId: UUID, actor: ActorContext): Promise<Result<AuditEntry[], Error>>
    }
}

package "application/services" {
    class StudBookValidatorService {
        - studBookClient: StudBookClient
        - circuitBreaker: CircuitBreaker
        - fallbackMgr: FallbackManager
        + validarGenealogia(nacimiento: Nacimiento): Promise<Result<ValidacionGenealogica, Error>>
        + checkPurezaRaza(madre: Equino, padre: Equino, potro: Equino): Promise<Result<boolean, Error>>
        + checkLineasSangre(madre: Equino, padre: Equino): Promise<Result<JSONB, Error>>
        + createManualValidationTicket(nacimiento: Nacimiento, reason: string): Promise<Result<UUID, Error>>
    }
    
    class DNAVerificationServiceService {
        - dnaLabClient: DNALabClient
        - dnaEnc: DNADataEncryption
        - zkpGen: ZKPGenerator
        - consentVal: ConsentValidator
        - dnaResultVal: DNAResultValidator
        + requestVerification(nacimiento: Nacimiento, veterinarioDID: DID, consentimiento: Consentimiento): Promise<Result<VerificacionDNA, Error>>
        + processResult(verificacionId: UUID, resultado: ResultadoDNA): Promise<Result<void, Error>>
    }
    
    class CertificateIssuerService {
        - sealMgr: SealingManager
        - fallbackMgr: FallbackManager
        + issueCertificate(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>
        + issueTemporaryCertificate(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>
    }
    
    class FallbackManagerService {
        - jobSvc: JobSchedulerService
        - studBookVal: StudBookValidator
        - notifSvc: NotificationService
        - certIssuer: CertificateIssuer
        + handleStudBookFallback(nacimiento: Nacimiento): Promise<Result<ValidacionGenealogica, Error>>
        + handleSENASAFallback(nacimiento: Nacimiento): Promise<Result<void, Error>>
        + handleKIZUSHIFallback(nacimiento: Nacimiento): Promise<Result<CertificadoNacimiento, Error>>
    }
}

package "domain/entities" {
    class Equino {
        - id: UUID
        - didDefinitivo: DIDDefinitivo
        - estadoVital: EstadoVital
        - version: number
        + static load(id: UUID, repo: EquinoRepository): Promise<Result<Equino, Error>>
        + registrarNacimiento(datos: DatosNacimiento): Result<Nacimiento, Error>
        + emitirCertificado(nacimientoId: UUID): Result<CertificadoNacimiento, Error>
        + validarGenealogia(nacimientoId: UUID): Result<ValidacionGenealogica, Error>
        + verificarDNA(nacimientoId: UUID, resultado: ResultadoDNA): Result<VerificacionDNA, Error>
        + registrarGenealogia(nacimientoId: UUID): Result<Genealogia, Error>
    }
    
    class Nacimiento {
        - id: UUID
        - equinoId: UUID
        - madreId: UUID
        - padreId: UUID
        - uelnProvisional: UELNProvisional
        - codigoCaso: CodigoCaso
        - estado: EstadoNacimiento
        + static crear(equinoId: UUID, madreId: UUID, padreId: UUID, datos: DatosNacimiento): Result<Nacimiento, Error>
        + esValido(): boolean
        + tienePadresVerificados(): boolean
    }
    
    class CertificadoNacimiento {
        - id: UUID
        - nacimientoId: UUID
        - tipo: EstadoCertificado
        - firmaPQC: FirmaHibrida
        + esTemporal(): boolean
        + esPermanente(): boolean
        + estaVigente(): boolean
    }
    
    class ValidacionGenealogica {
        - id: UUID
        - nacimientoId: UUID
        - studBookId: UUID?
        - estado: EstadoValidacionGenealogica
        - purezaRaza: boolean?
        + validarConStudBook(studBook: StudBook): Result<void, Error>
        + marcarPendienteManual(): Result<void, Error>
        + esValida(): boolean
    }
    
    class VerificacionDNA {
        - id: UUID
        - nacimientoId: UUID
        - estado: EstadoDNA
        - resultadoDNA: ResultadoDNA?
        - datosCifrados: JSONB
        - zkpProof: JSONB?
        + registrarResultado(resultado: ResultadoDNA): Result<void, Error>
        + esVerificado(): boolean
        + esInconsistente(): boolean
    }
    
    class Genealogia {
        - id: UUID
        - nacimientoId: UUID
        - equinoId: UUID
        - madreId: UUID
        - padreId: UUID
        - validadaPorUMA11: boolean
        + registrarEnUMA11(): Result<void, Error>
        + esCompleta(): boolean
    }
}

package "domain/value-objects" {
    class UELNProvisional {
        - codigo: string
        - pais: string
        - anio: number
        - secuencia: number
        + static crear(pais: string, anio: number, secuencia: number): Result<UELNProvisional, Error>
        + validar(): boolean
        + convertirADefinitivo(studBook: StudBook): Result<UELN, Error>
    }
    
    class ResultadoDNA {
        - probabilidadParentesco: number
        - madreCompatible: boolean
        - padreCompatible: boolean
        - laboratorioCertificado: boolean
        + static crear(prob: number, madre: boolean, padre: boolean, lab: boolean): Result<ResultadoDNA, Error>
        + esVerificado(): boolean
        + esInconsistente(): boolean
    }
}

package "domain/events" {
    class NacimientoRegistrado {
        + nacimientoId: UUID
        + equinoId: UUID
        + uelnProvisional: UELNProvisional
        + toCloudEvent(): CloudEvent
    }
    
    class CertificadoEmitido {
        + certificadoId: UUID
        + nacimientoId: UUID
        + tipo: EstadoCertificado
        + toCloudEvent(): CloudEvent
    }
    
    class GenealogiaValidada {
        + validacionId: UUID
        + nacimientoId: UUID
        + studBookId: UUID?
        + toCloudEvent(): CloudEvent
    }
    
    class DNAVerificado {
        + verificacionId: UUID
        + nacimientoId: UUID
        + resultado: ResultadoDNA
        + toCloudEvent(): CloudEvent
    }
}

NacimientoRegistrationCoordinatorService --> Equino : "loads & updates"
NacimientoRegistrationCoordinatorService --> StudBookValidatorService : "uses"
NacimientoRegistrationCoordinatorService --> DNAVerificationServiceService : "uses"
NacimientoRegistrationCoordinatorService --> CertificateIssuerService : "uses"
NacimientoRegistrationCoordinatorService --> FallbackManagerService : "uses"

Equino --> Nacimiento : "has 0..*"
Equino --> CertificadoNacimiento : "has 0..*"
Equino --> ValidacionGenealogica : "has 0..*"
Equino --> VerificacionDNA : "has 0..*"
Equino --> Genealogia : "has 0..*"

Nacimiento --> UELNProvisional : "has"
VerificacionDNA --> ResultadoDNA : "has 0..1"

Equino ..> NacimientoRegistrado : "emits"
Equino ..> CertificadoEmitido : "emits"
Equino ..> GenealogiaValidada : "emits"
Equino ..> DNAVerificado : "emits"

StudBookValidatorService --> studBookClient : "uses"
StudBookValidatorService --> circuitBreaker : "uses"
StudBookValidatorService --> fallbackMgr : "fallback"

DNAVerificationServiceService --> dnaLabClient : "uses"
DNAVerificationServiceService --> dnaEnc : "uses"
DNAVerificationServiceService --> zkpGen : "uses"

CertificateIssuerService --> sealMgr : "uses"
CertificateIssuerService --> fallbackMgr : "fallback"

FallbackManagerService --> jobSvc : "uses"

@enduml
```

### 7.2. Estructura de Código

```
src/
├── domain/
│   ├── entities/
│   │   ├── equino.entity.ts
│   │   ├── nacimiento.entity.ts
│   │   ├── certificado-nacimiento.entity.ts
│   │   ├── validacion-genealogica.entity.ts
│   │   ├── verificacion-dna.entity.ts
│   │   └── genealogia.entity.ts
│   ├── value-objects/
│   │   ├── ueln-provisional.vo.ts
│   │   ├── codigo-caso.vo.ts
│   │   ├── fecha-nacimiento.vo.ts
│   │   ├── lugar-nacimiento.vo.ts
│   │   ├── sexo.vo.ts
│   │   ├── raza.vo.ts
│   │   ├── color-capa.vo.ts
│   │   ├── caracteristicas-distintivas.vo.ts
│   │   ├── foto.vo.ts
│   │   └── resultado-dna.vo.ts
│   ├── events/
│   │   ├── nacimiento-registrado.event.ts
│   │   ├── certificado-emitido.event.ts
│   │   ├── genealogia-validada.event.ts
│   │   ├── dna-verificado.event.ts
│   │   ├── validacion-manual-requerida.event.ts
│   │   └── certificado-temporal-emitido.event.ts
│   ├── ports/
│   │   ├── nacimiento-repository.port.ts
│   │   ├── certificado-repository.port.ts
│   │   ├── validacion-genealogica-repository.port.ts
│   │   ├── verificacion-dna-repository.port.ts
│   │   ├── stud-book-validator.port.ts
│   │   └── dna-verification-service.port.ts
│   └── base/
│       ├── aggregate-root.ts
│       ├── entity.ts
│       ├── value-object.ts
│       ├── domain-event.ts
│       └── result.ts
├── application/
│   ├── services/
│   │   ├── nacimiento-registration-coordinator.service.ts
│   │   ├── authentication-validator.service.ts
│   │   ├── authorization-validator.service.ts
│   │   ├── parent-validator.service.ts
│   │   ├── compatibility-validator.service.ts
│   │   ├── ueln-generator.service.ts
│   │   ├── codigo-caso-generator.service.ts
│   │   ├── stud-book-validator.service.ts
│   │   ├── dna-verification.service.ts
│   │   ├── dna-result-validator.service.ts
│   │   ├── certificate-issuer.service.ts
│   │   ├── genealogy-service.service.ts
│   │   ├── uma05-integration.service.ts
│   │   ├── uma11-integration.service.ts
│   │   ├── fallback-manager.service.ts
│   │   ├── notification-service.service.ts
│   │   ├── audit-trail-manager.service.ts
│   │   ├── persistence-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   ├── sealing-manager.service.ts
│   │   ├── stakeholder-notifier.service.ts
│   │   ├── photo-encryption.service.ts
│   │   ├── dna-data-encryption.service.ts
│   │   ├── job-scheduler.service.ts
│   │   ├── consent-validator.service.ts
│   │   └── zkp-generator.service.ts
│   ├── dtos/
│   │   ├── registrar-nacimiento.command.ts
│   │   ├── emitir-certificado.command.ts
│   │   ├── verificar-dna.command.ts
│   │   └── nacimiento-response.dto.ts
│   ├── factories/
│   │   ├── nacimiento-factory.ts
│   │   └── certificado-factory.ts
│   └── specifications/
│       ├── nacimiento-valido.specification.ts
│       ├── padres-compatibles.specification.ts
│       ├── genealogia-consistente.specification.ts
│       └── dna-certificado.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   ├── postgresql-nacimiento.repository.ts
│   │   ├── postgresql-certificado.repository.ts
│   │   ├── postgresql-validacion-genealogica.repository.ts
│   │   └── postgresql-verificacion-dna.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   ├── adapters/
│   │   ├── stud-book.adapter.ts
│   │   ├── senasa.adapter.ts
│   │   ├── dna-lab.adapter.ts
│   │   ├── uma05-integration.adapter.ts
│   │   ├── uma11-integration.adapter.ts
│   │   └── kizushi-sealing.manager.ts
│   ├── clients/
│   │   ├── stud-book.client.ts
│   │   ├── senasa.client.ts
│   │   ├── dna-lab.client.ts
│   │   ├── uma05.client.ts
│   │   └── uma11.client.ts
│   └── schedulers/
│       ├── reintento-certificado.scheduler.ts
│       ├── reintento-notificacion-senasa.scheduler.ts
│       └── reintento-registro-genealogia.scheduler.ts
└── interface/
    ├── controllers/
    │   └── nacimiento.controller.ts
    └── adapters/
        └── webform-registro.adapter.ts
```

---

## 8. Event Storming del UC06

### 8.1. Diagrama de Event Storming

```plantuml
@startuml UC06_Event_Storming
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

title Event Storming - UC06: Registrar Nacimiento

' ===== ACTORES =====
actor "Coordinador" as Coord
actor "Veterinario" as Vet
actor "Propietario" as Prop

' ===== COMMANDS =====
rectangle "Registrar Nacimiento" as CmdRegistrar <<Command>>
rectangle "Validar Genealogía" as CmdValidar <<Command>>
rectangle "Verificar DNA" as CmdDNA <<Command>>
rectangle "Emitir Certificado" as CmdCertificado <<Command>>
rectangle "Notificar a SENASA" as CmdNotifSENASA <<Command>>
rectangle "Notificar a Stud Books" as CmdNotifStudBooks <<Command>>
rectangle "Crear Ticket Validación Manual" as CmdTicket <<Command>>
rectangle "Programar Reintento" as CmdReintento <<Command>>

' ===== EVENTS =====
rectangle "NacimientoRegistrado" as EvtRegistrado <<Event>>
rectangle "GenealogiaValidada" as EvtGenealogia <<Event>>
rectangle "DNAVerificado" as EvtDNA <<Event>>
rectangle "CertificadoEmitido" as EvtCertificado <<Event>>
rectangle "ValidacionManualRequerida" as EvtManual <<Event>>
rectangle "CertificadoTemporalEmitido" as EvtTemporal <<Event>>
rectangle "NotificacionSENASAPendiente" as EvtNotifPendiente <<Event>>
rectangle "ReintentoProgramado" as EvtReintento <<Event>>

' ===== AGGREGATES =====
rectangle "Equino" as AggEquino <<Aggregate>>
rectangle "Nacimiento" as AggNacimiento <<Aggregate>>
rectangle "CertificadoNacimiento" as AggCertificado <<Aggregate>>
rectangle "ValidacionGenealogica" as AggValidacion <<Aggregate>>
rectangle "VerificacionDNA" as AggDNA <<Aggregate>>
rectangle "Genealogia" as AggGenealogia <<Aggregate>>

' ===== POLICIES =====
rectangle "Validar Formato ISO 11784/11785" as PolFormato <<Policy>>
rectangle "Validar Compatibilidad de Razas" as PolCompat <<Policy>>
rectangle "Detectar Duplicados (UMA-05)" as PolDuplicados <<Policy>>
rectangle "Asignar UELN Provisional" as PolUELN <<Policy>>
rectangle "Asignar Código de Caso" as PolCodigo <<Policy>>
rectangle "Registrar en UMA-11" as PolUMA11 <<Policy>>
rectangle "Validar con Stud Book" as PolStudBook <<Policy>>
rectangle "Fallback a Validación Manual" as PolFallbackManual <<Policy>>
rectangle "Verificar DNA (opcional)" as PolDNA <<Policy>>
rectangle "Emitir Certificado con Validez Legal" as PolCertificado <<Policy>>
rectangle "Fallback a Certificado Temporal" as PolFallbackCert <<Policy>>
rectangle "Notificar a SENASA" as PolNotifSENASA <<Policy>>
rectangle "Fallback a Notificación Diferida" as PolFallbackNotif <<Policy>>
rectangle "Notificar a Stud Books" as PolNotifStudBooks <<Policy>>
rectangle "Proteger Datos DNA (GDPR Art. 9)" as PolProtegerDNA <<Policy>>

' ===== READ MODELS =====
rectangle "Lista de Nacimientos Registrados" as RMNacimientos <<ReadModel>>
rectangle "Lista de Certificados Emitidos" as RMCertificados <<ReadModel>>
rectangle "Lista de Validaciones Genealógicas" as RMValidaciones <<ReadModel>>
rectangle "Lista de Verificaciones DNA" as RMDNA <<ReadModel>>
rectangle "Audit Trail Completo" as RMAudit <<ReadModel>>

' ===== EXTERNAL SYSTEMS =====
rectangle "Stud Book API" as StudBookAPI <<System>>
rectangle "SENASA API" as SENASAAPI <<System>>
rectangle "DNA Lab API" as DNALabAPI <<System>>
rectangle "UMA-05" as UMA05 <<System>>
rectangle "UMA-11" as UMA11 <<System>>

' ===== HOTSPOTS =====
rectangle "¿Qué pasa si stud book no responde?" as Hot1 <<Hotspot>>
rectangle "¿Cómo garantizar protección de datos DNA?" as Hot2 <<Hotspot>>
rectangle "¿Cómo manejar certificado temporal?" as Hot3 <<Hotspot>>
rectangle "¿Cómo asegurar compatibilidad de razas?" as Hot4 <<Hotspot>>
rectangle "¿Cómo gestionar reintentos?" as Hot5 <<Hotspot>>

' ===== FLUJO PRINCIPAL: REGISTRO =====
Coord --> CmdRegistrar
CmdRegistrar --> AggEquino : "load()"
AggEquino --> PolFormato : "validate()"
PolFormato --> AggNacimiento : "create()"
AggNacimiento --> PolCompat : "check()"
PolCompat --> AggNacimiento : "validate()"
AggNacimiento --> PolDuplicados : "check()"
PolDuplicados --> UMA05 : "detect()"
UMA05 --> PolDuplicados : "result"
PolDuplicados --> AggNacimiento : "ok"
AggNacimiento --> PolUELN : "assign()"
PolUELN --> AggNacimiento : "ueln"
AggNacimiento --> PolCodigo : "assign()"
PolCodigo --> AggNacimiento : "codigo"
AggNacimiento --> EvtRegistrado : "emit"
EvtRegistrado --> RMAudit : "record"

' ===== FLUJO: VALIDACIÓN GENEALÓGICA =====
EvtRegistrado --> PolStudBook : "trigger"
PolStudBook --> AggValidacion : "create()"
AggValidacion --> StudBookAPI : "validate()"
StudBookAPI --> AggValidacion : "result / error"
AggValidacion --> EvtGenealogia : "[Stud Book disponible] emit"
AggValidacion --> PolFallbackManual : "[Stud Book no disponible] fallback"
PolFallbackManual --> CmdTicket : "create"
CmdTicket --> EvtManual : "emit"
EvtGenealogia --> RMAudit : "record"

' ===== FLUJO: REGISTRO EN UMA-11 =====
EvtRegistrado --> PolUMA11 : "trigger"
PolUMA11 --> AggGenealogia : "create()"
AggGenealogia --> UMA11 : "register()"
UMA11 --> AggGenealogia : "ok"

' ===== FLUJO: VERIFICACIÓN DNA (OPCIONAL) =====
Vet --> CmdDNA
CmdDNA --> AggDNA : "create()"
AggDNA --> PolProtegerDNA : "protect()"
PolProtegerDNA --> AggDNA : "encrypted"
AggDNA --> DNALabAPI : "verify()"
DNALabAPI --> AggDNA : "result"
AggDNA --> EvtDNA : "emit"
EvtDNA --> RMAudit : "record"

' ===== FLUJO: EMISIÓN DE CERTIFICADO =====
EvtGenealogia --> PolCertificado : "trigger"
PolCertificado --> AggCertificado : "create()"
AggCertificado --> EvtCertificado : "emit"
EvtCertificado --> RMAudit : "record"
EvtCertificado --> RMCertificados : "update"

' ===== FLUJO: NOTIFICACIÓN A SENASA =====
EvtRegistrado --> PolNotifSENASA : "trigger"
PolNotifSENASA --> SENASAAPI : "notify()"
SENASAAPI --> PolNotifSENASA : "ok / error"
PolNotifSENASA --> PolFallbackNotif : "[SENASA no disponible] fallback"
PolFallbackNotif --> CmdReintento : "schedule"
CmdReintento --> EvtNotifPendiente : "emit"
EvtNotifPendiente --> EvtReintento : "trigger"

' ===== FLUJO: NOTIFICACIÓN A STUD BOOKS =====
EvtRegistrado --> PolNotifStudBooks : "trigger"
PolNotifStudBooks --> StudBookAPI : "notify()"
StudBookAPI --> PolNotifStudBooks : "ok"

' ===== FLUJO: CERTIFICADO TEMPORAL =====
PolCertificado --> AggCertificado : "issue()"
AggCertificado --> EvtCertificado : "[KIZUSHI disponible] permanent"
AggCertificado --> PolFallbackCert : "[KIZUSHI no disponible] fallback"
PolFallbackCert --> EvtTemporal : "emit"
EvtTemporal --> CmdReintento : "schedule"
CmdReintento --> EvtReintento : "trigger"

' ===== READ MODELS =====
AggNacimiento --> RMNacimientos : "update"
AggValidacion --> RMValidaciones : "update"
AggDNA --> RMDNA : "update"
AggCertificado --> RMCertificados : "update"

note right of Hot1
  **Hotspot 1:**
  Fallback graceful a validación
  manual cuando stud book falla
  Circuit breaker pattern
end note

note right of Hot2
  **Hotspot 2:**
  Protección especial de datos DNA
  GDPR Art. 9 compliance
  Cifrado AES-256-GCM + ZKP
end note

note right of Hot3
  **Hotspot 3:**
  Certificado temporal con validez
  de 30 días si KIZUSHI falla
  Job de reintento programado
end note

note right of Hot4
  **Hotspot 4:**
  Validación de compatibilidad
  de razas entre madre y padre
  Catálogo de razas
end note

note right of Hot5
  **Hotspot 5:**
  Gestión de reintentos con
  exponential backoff
  Job Scheduler Service
end note

@enduml

```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **NacimientoRegistrado** | Nacimiento | Registrar Nacimiento | KIZUSHI, NOTIFY, UMA-11 |
| **GenealogiaValidada** | ValidacionGenealogica | Validar Genealogía | KIZUSHI, UMA-11 |
| **DNAVerificado** | VerificacionDNA | Verificar DNA | KIZUSHI, UMA-11 |
| **CertificadoEmitido** | CertificadoNacimiento | Emitir Certificado | KIZUSHI, NOTIFY |
| **ValidacionManualRequerida** | ValidacionGenealogica | Crear Ticket Validación Manual | KIZUSHI, NOTIFY |
| **CertificadoTemporalEmitido** | CertificadoNacimiento | Fallback a Certificado Temporal | KIZUSHI, NOTIFY |
| **NotificacionSENASAPendiente** | Nacimiento | Fallback a Notificación Diferida | KIZUSHI, Job Scheduler |
| **ReintentoProgramado** | Job | Programar Reintento | Job Scheduler |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **Hot1: Stud book no responde** | Stud book API puede fallar o tener latencia alta | Circuit breaker + fallback a validación manual |
| **Hot2: Protección de datos DNA** | Datos DNA son altamente sensibles (GDPR Art. 9) | Cifrado AES-256-GCM + ZKP + audit trail específico |
| **Hot3: Certificado temporal** | KIZUSHI puede fallar al emitir certificado permanente | Certificado temporal con validez de 30 días + job de reintento |
| **Hot4: Compatibilidad de razas** | Madre y padre pueden ser de razas incompatibles | Catálogo de compatibilidad de razas + validación |
| **Hot5: Gestión de reintentos** | Múltiples reintentos pueden saturar el sistema | Exponential backoff + distributed locks |
| **Hot6: Validación manual** | Validación manual puede tardar días | SLA de 24h + escalado automático |
| **Hot7: Notificación diferida** | SENASA puede no responder | Job de reintento con exponential backoff |
| **Hot8: UELN único** | Dos nacimientos pueden recibir el mismo UELN | Sequence generator + validación de unicidad |

---

## 9. User Journey Map

### 9.1. Journey del Coordinador de Santuario

```plantuml
@startuml UC06_Journey_Coordinador
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map - Coordinador de Santuario

rectangle "Awareness\n(Inmediato)" as F1 {
  card "Actividades:\nRecibe notificacion de nacimiento de potro" as A1
  card "Pensamientos:\nNacio un nuevo potro en el santuario" as P1
  card "Emociones:\nFeliz" as E1
  card "Pain Points:\nReunir informacion completa" as N1
  card "Oportunidades:\nFormulario guiado" as O1
  card "Touchpoints:\nEmail / Notificacion" as T1
}

rectangle "Consideration\n(5-10 min)" as F2 {
  card "Actividades:\nEvalua genealogia y compatibilidad de razas" as A2
  card "Pensamientos:\nPadres compatibles? Validara stud book?" as P2
  card "Emociones:\nPensativo" as E2
  card "Pain Points:\nCompatibilidad no siempre clara" as N2
  card "Oportunidades:\nCatalogo de compatibilidad" as O2
  card "Touchpoints:\nWebForm" as T2
}

rectangle "Decision\n(1 min)" as F3 {
  card "Actividades:\nDecide registrar nacimiento en HAYATE" as A3
  card "Pensamientos:\nVoy a registrar el nacimiento" as P3
  card "Emociones:\nDecidido" as E3
  card "Pain Points:\nValidar con stud book" as N3
  card "Oportunidades:\nValidacion automatica" as O3
  card "Touchpoints:\nWebForm" as T3
}

rectangle "Action\n(10-30 min)" as F4 {
  card "Actividades:\nIngresa datos, selecciona padres, valida y emite" as A4
  card "Pensamientos:\nValidara bien? Responderá el stud book?" as P4
  card "Emociones:\nTenso" as E4
  card "Pain Points:\nStud book puede no responder" as N4
  card "Oportunidades:\nFallback a validacion manual" as O4
  card "Touchpoints:\nWebForm" as T4
}

rectangle "Post-Action\n(Inmediato)" as F5 {
  card "Actividades:\nRecibe confirmacion, descarga y notificaciones" as A5
  card "Pensamientos:\nNacimiento registrado y certificado emitido!" as P5
  card "Emociones:\nSatisfecho" as E5
  card "Pain Points:\nSaber estado de validacion" as N5
  card "Oportunidades:\nDashboard de estado" as O5
  card "Touchpoints:\nEmail / Dashboard" as T5
}

F1 -right-> F2
F2 -right-> F3
F3 -right-> F4
F4 -right-> F5

@enduml

```

### 9.2. Journey del Veterinario DNA

```plantuml
@startuml UC06_Journey_Veterinario
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map - Veterinario DNA

rectangle "Awareness\n(Inmediato)" as F1 {
  card "Actividades:\nRecibe solicitud de verificacion DNA" as A1
  card "Pensamientos:\nSolicitan verificacion DNA de potro" as P1
  card "Emociones:\nNeutral" as E1
  card "Pain Points:\nCoordinar con propietario" as N1
  card "Oportunidades:\nSolicitud automatizada" as O1
  card "Touchpoints:\nEmail / Notificacion" as T1
}

rectangle "Consideration\n(5-10 min)" as F2 {
  card "Actividades:\nEvalua si es necesario verificar" as A2
  card "Pensamientos:\nEs necesario? Hay consentimiento?" as P2
  card "Emociones:\nPensativo" as E2
  card "Pain Points:\nConsentimiento GDPR Art. 9" as N2
  card "Oportunidades:\nConsentimiento digital" as O2
  card "Touchpoints:\nWebForm" as T2
}

rectangle "Decision\n(1 min)" as F3 {
  card "Actividades:\nDecide realizar verificacion DNA" as A3
  card "Pensamientos:\nVoy a realizar la verificacion" as P3
  card "Emociones:\nDecidido" as E3
  card "Pain Points:\nLaboratorio certificado" as N3
  card "Oportunidades:\nLista de laboratorios certificados" as O3
  card "Touchpoints:\nWebForm" as T3
}

rectangle "Action\n(Dias/semanas)" as F4 {
  card "Actividades:\nToma muestras, envia a lab, carga resultados" as A4
  card "Pensamientos:\nProcesara rapido? Resultados claros?" as P4
  card "Emociones:\nTenso" as E4
  card "Pain Points:\nTiempos de procesamiento largos" as N4
  card "Oportunidades:\nTracking de progreso" as O4
  card "Touchpoints:\nWebForm + Mobile" as T4
}

rectangle "Post-Action\n(Inmediato)" as F5 {
  card "Actividades:\nRecibe confirmacion y resultados registrados" as A5
  card "Pensamientos:\nVerificacion completada, parentesco confirmado" as P5
  card "Emociones:\nSatisfecho" as E5
  card "Pain Points:\nSaber estado de verificacion" as N5
  card "Oportunidades:\nDashboard de resultados" as O5
  card "Touchpoints:\nEmail / Dashboard" as T5
}

F1 -right-> F2
F2 -right-> F3
F3 -right-> F4
F4 -right-> F5

@enduml

```

### 9.3. Journey del Propietario

```plantuml
@startuml UC06_Journey_Propietario
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map - Propietario

rectangle "Awareness\n(Inmediato)" as F1 {
  card "Actividades:\nRecibe notificacion de nacimiento de su equino" as A1
  card "Pensamientos:\nMi equino tuvo un potro" as P1
  card "Emociones:\nFeliz" as E1
  card "Pain Points:\nSaber detalles del nacimiento" as N1
  card "Oportunidades:\nNotificacion proactiva" as O1
  card "Touchpoints:\nEmail / Notificacion" as T1
}

rectangle "Consideration\n(5-10 min)" as F2 {
  card "Actividades:\nEvalua si necesita certificado de nacimiento" as A2
  card "Pensamientos:\nNecesito certificado para tramites?" as P2
  card "Emociones:\nPensativo" as E2
  card "Pain Points:\nEntender requisitos legales" as N2
  card "Oportunidades:\nGuia de requisitos legales" as O2
  card "Touchpoints:\nWeb Portal" as T2
}

rectangle "Decision\n(1 min)" as F3 {
  card "Actividades:\nDecide solicitar certificado" as A3
  card "Pensamientos:\nVoy a solicitar el certificado" as P3
  card "Emociones:\nDecidido" as E3
  card "Pain Points:\nPortal facil de usar" as N3
  card "Oportunidades:\nPortal intuitivo" as O3
  card "Touchpoints:\nWeb Portal" as T3
}

rectangle "Action\n(5-10 min)" as F4 {
  card "Actividades:\nSolicita certificado a traves del portal" as A4
  card "Pensamientos:\nLo emitira correctamente?" as P4
  card "Emociones:\nTenso" as E4
  card "Pain Points:\nCertificado con validez legal" as N4
  card "Oportunidades:\nCertificado con firma PQC" as O4
  card "Touchpoints:\nWeb Portal" as T4
}

rectangle "Post-Action\n(Inmediato)" as F5 {
  card "Actividades:\nRecibe certificado con validez legal y descarga" as A5
  card "Pensamientos:\nCertificado recibido! Listo para tramites" as P5
  card "Emociones:\nSatisfecho" as E5
  card "Pain Points:\nDescargar certificado" as N5
  card "Oportunidades:\nDescarga en PDF" as O5
  card "Touchpoints:\nEmail / Download" as T5
}

F1 -right-> F2
F2 -right-> F3
F3 -right-> F4
F4 -right-> F5

@enduml

```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Registro Completo de Nacimiento con Validación de Stud Book

```
**Actores:** Coordinador de Santuario, HAYATE System, Stud Book API, SENASA, UMA-05, UMA-11

**Historia:**
1. Coordinador inicia proceso de registro de nacimiento de potro "Esperanza"
2. HAYATE valida autenticación y permisos del Coordinador
3. Coordinador ingresa información básica: fecha (2026-03-15), lugar (Refugio Los Aromos), sexo (Hembra), raza (Criollo), color (Colorado)
4. Coordinador selecciona madre "Relámpago" (Criollo, Activo, con identificadores verificados)
5. Coordinador selecciona padre "Trueno" (Criollo, Activo, con identificadores verificados)
6. HAYATE valida compatibilidad de razas (Criollo + Criollo = compatible)
7. HAYATE solicita detección de duplicados a UMA-05
8. UMA-05 analiza datos y retorna "sin duplicados"
9. HAYATE genera UELN provisional "ARG-2026-000123"
10. HAYATE genera código de caso "NAC-2026-000456"
11. HAYATE crea registro de nacimiento en base de datos
12. HAYATE registra genealogía en UMA-11
13. HAYATE solicita validación de genealogía a Stud Book API
14. Stud Book API valida pureza de raza y líneas de sangre
15. Stud Book API retorna "validación exitosa"
16. HAYATE emite certificado de nacimiento con validez legal
17. HAYATE sella certificado con PQC + LTV en KIZUSHI WORM
18. HAYATE emite eventos de dominio (NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada)
19. HAYATE notifica a SENASA el nacimiento
20. SENASA confirma recepción
21. HAYATE notifica a Stud Book el registro
22. Stud Book confirma recepción
23. HAYATE notifica al propietario
24. HAYATE notifica al coordinador
25. HAYATE retorna HTTP 201 Created con certificado
26. Coordinador recibe confirmación con certificado disponible para descarga
```

### 10.2. Historia 2: Fallback a Validación Manual cuando Stud Book no está Disponible

```
**Actores:** Coordinador, HAYATE System, Stud Book API, Fallback Manager

**Historia:**
1. Coordinador solicita registro de nacimiento
2. HAYATE valida información y padres
3. HAYATE solicita validación de genealogía a Stud Book API
4. Stud Book API no responde (timeout > 2000ms)
5. Circuit breaker de Stud Book se abre (tras 5 fallos consecutivos)
6. HAYATE detecta que Stud Book no está disponible
7. HAYATE activa fallback a validación manual
8. HAYATE marca validación como "pendiente manual"
9. HAYATE crea ticket de validación manual
10. HAYATE asigna ticket a validador humano
11. HAYATE notifica al coordinador sobre validación pendiente
12. HAYATE continúa con flujo normal (registro creado, certificado emitido)
13. Validador humano revisa ticket en 24h
14. Validador humano aprueba genealogía
15. HAYATE actualiza validación como "exitosa"
16. HAYATE emite evento GenealogiaValidada
```

### 10.3. Historia 3: Verificación DNA Opcional con Protección GDPR Art. 9

```
**Actores:** Veterinario, HAYATE System, DNA Lab API, Laboratorio DNA

**Historia:**
1. Veterinario decide realizar verificación DNA de potro "Esperanza"
2. Veterinario solicita verificación DNA a HAYATE
3. HAYATE valida consentimiento del propietario (GDPR Art. 9)
4. Propietario da consentimiento explícito
5. HAYATE cifra datos DNA con AES-256-GCM
6. HAYATE genera ZKP proof para datos DNA
7. Veterinario toma muestras de DNA (potro, madre, padre)
8. Veterinario envía muestras a laboratorio DNA certificado
9. Laboratorio DNA procesa muestras (días/semanas)
10. Laboratorio DNA retorna resultado: probabilidad de parentesco 99.9%, madre compatible, padre compatible
11. HAYATE valida resultado DNA
12. HAYATE actualiza registro con verificación DNA confirmada
13. HAYATE emite evento DNAVerificado
14. HAYATE notifica a veterinario
15. HAYATE loguea en audit trail con protección especial
```

### 10.4. Historia 4: Certificado Temporal cuando KIZUSHI no está Disponible

```
**Actores:** Coordinador, HAYATE System, KIZUSHI, Fallback Manager, Job Scheduler

**Historia:**
1. Coordinador solicita emisión de certificado
2. HAYATE intenta emitir certificado permanente
3. HAYATE intenta sellar certificado con KIZUSHI
4. KIZUSHI no responde (timeout > 1000ms)
5. HAYATE detecta que KIZUSHI no está disponible
6. HAYATE activa fallback a certificado temporal
7. HAYATE emite certificado temporal con validez de 30 días
8. HAYATE crea job de reintento para emisión permanente
9. HAYATE bufferiza evento para sellado posterior
10. HAYATE notifica al coordinador sobre certificado temporal
11. Job de reintento se ejecuta cada hora
12. En tercer reintento, KIZUSHI está disponible
13. HAYATE emite certificado permanente
14. HAYATE sella certificado con PQC + LTV
15. HAYATE notifica al coordinador sobre certificado permanente
16. Certificado temporal es reemplazado por permanente
```

### 10.5. Historia 5: Notificación Diferida cuando SENASA no está Disponible

```
**Actores:** Coordinador, HAYATE System, SENASA API, Fallback Manager, Job Scheduler

**Historia:**
1. HAYATE intenta notificar nacimiento a SENASA
2. SENASA API no responde (timeout > 2000ms)
3. Circuit breaker de SENASA se abre (tras 5 fallos consecutivos)
4. HAYATE detecta que SENASA no está disponible
5. HAYATE activa fallback a notificación diferida
6. HAYATE crea job de reintento con exponential backoff:
   - 1er reintento: 1 minuto
   - 2do reintento: 5 minutos
   - 3er reintento: 15 minutos
   - 4to reintento: 1 hora
   - 5to reintento: 6 horas
7. HAYATE notifica al coordinador sobre notificación pendiente
8. En segundo reintento (5 minutos), SENASA API está disponible
9. HAYATE notifica nacimiento a SENASA
10. SENASA confirma recepción
11. HAYATE actualiza estado de notificación como "completada"
12. HAYATE emite evento NotificacionSENASACompletada
```

### 10.6. Historia 6: Integración Bidireccional con UMA-05 y UMA-11

```
**Actores:** Coordinador, HAYATE System, UMA-05, UMA-11

**Historia:**
1. Coordinador solicita registro de nacimiento
2. HAYATE solicita detección de duplicados a UMA-05
3. UMA-05 analiza datos y retorna "sin duplicados"
4. HAYATE continúa con registro
5. HAYATE crea registro de nacimiento
6. HAYATE solicita registro de genealogía a UMA-11
7. UMA-11 registra relación padre-madre-hijo
8. UMA-11 retorna confirmación
9. HAYATE continúa con validación y certificación
10. HAYATE emite eventos de dominio
11. UMA-05 consume eventos para actualizar índices de duplicados
12. UMA-11 consume eventos para actualizar consultas genealógicas
```

---

## 11. Example Mapping

### 11.1. Regla: Formato de UELN Provisional

**Regla:** El UELN provisional debe seguir el formato estándar PAÍS-AÑO-SECUENCIA.

| Ejemplo | UELN | Resultado |
|---------|------|-----------|
| **Válido** | ARG-2026-000123 | ✅ Aceptado |
| **Válido (límite inferior)** | ARG-1950-000001 | ✅ Aceptado |
| **Válido (límite superior)** | ARG-2026-999999 | ✅ Aceptado |
| **Inválido (país incorrecto)** | USA-2026-000123 | ❌ Rechazado: "País debe ser código ISO de 3 letras" |
| **Inválido (año futuro)** | ARG-2027-000123 | ❌ Rechazado: "Año no puede ser futuro" |
| **Inválido (año antiguo)** | ARG-1949-000123 | ❌ Rechazado: "Año no puede ser < 1950" |
| **Inválido (secuencia cero)** | ARG-2026-000000 | ❌ Rechazado: "Secuencia debe ser > 0" |

**Preguntas abiertas:**
- ¿Qué pasa si stud book asigna diferente UELN? → Proceso de conversión
- ¿Se puede reutilizar UELN de nacimiento cancelado? → No, UELN es único permanente

---

### 11.2. Regla: Compatibilidad de Razas

**Regla:** Las razas de madre y padre deben ser compatibles para cruza.

| Ejemplo | Madre | Padre | Resultado |
|---------|-------|-------|-----------|
| **Compatible** | Criollo | Criollo | ✅ Aceptado |
| **Compatible** | Cuarto de Milla | Paint | ✅ Aceptado |
| **Compatible** | Appaloosa | Cuarto de Milla | ✅ Aceptado |
| **Incompatible** | Pura Sangre | Criollo | ❌ Rechazado: "Razas incompatibles para cruza" |
| **Incompatible** | Árabe | Cuarto de Milla | ❌ Rechazado: "Razas incompatibles para cruza" |
| **Incompatible** | Pura Sangre | Árabe | ❌ Rechazado: "Razas incompatibles para cruza" |

**Preguntas abiertas:**
- ¿Quién mantiene el catálogo de compatibilidad? → Domain Expert + Stud Books
- ¿Se puede actualizar el catálogo? → Sí, con versionado

---

### 11.3. Regla: Validación con Stud Books

**Regla:** La genealogía debe validarse con stud books oficiales para garantizar pureza de raza.

| Ejemplo | Stud Book | Resultado | Acción |
|---------|-----------|-----------|--------|
| **Validación exitosa** | Stud Book Argentino | ✅ Pureza confirmada | Continuar con certificado |
| **Validación rechazada** | Stud Book Argentino | ❌ Pureza rechazada | Notificar a coordinador |
| **Stud book no disponible** | Stud Book Argentino | ⚠️ Timeout | Fallback a validación manual |
| **Stud book responde pero no valida** | Stud Book Brasileño | ⚠️ Pendiente | Crear ticket de validación |
| **Validación manual aprobada** | — | ✅ Aprobada por validador | Continuar con certificado |
| **Validación manual rechazada** | — | ❌ Rechazada por validador | Notificar a coordinador |

**Preguntas abiertas:**
- ¿Cuántos stud books soporta el sistema? → Todos los oficiales de países donde opera HAYATE
- ¿Qué pasa si stud book cambia su API? → Versionado de API + adapter pattern

---

### 11.4. Regla: Verificación DNA Opcional

**Regla:** La verificación DNA es opcional pero recomendada para confirmar parentesco biológico.

| Ejemplo | DNA Solicitado | Resultado | Acción |
|---------|----------------|-----------|--------|
| **DNA solicitado y verificado** | Sí | ✅ Parentesco confirmado | Marcar como "verificado por DNA" |
| **DNA solicitado pero inconsistente** | Sí | ❌ Parentesco no confirmado | Marcar como "DNA inconsistente" |
| **DNA solicitado pero fallido** | Sí | ⚠️ Laboratorio no puede procesar | Marcar como "DNA fallido" |
| **DNA no solicitado** | No | ✅ Registro sin verificación DNA | Continuar con flujo normal |
| **DNA con consentimiento inválido** | Sí | ❌ Consentimiento no válido | Rechazar verificación |

**Preguntas abiertas:**
- ¿Quién paga el costo de verificación DNA? → Propietario
- ¿Cuánto tiempo tarda el laboratorio? → Días a semanas

---

### 11.5. Regla: Consentimiento para Datos DNA (GDPR Art. 9)

**Regla:** La verificación DNA requiere consentimiento explícito del propietario (GDPR Art. 9).

| Ejemplo | Consentimiento | Resultado |
|---------|----------------|-----------|
| **Consentimiento válido** | Explícito + versionado | ✅ Aceptado |
| **Consentimiento revocado** | Propietario revoca | ❌ Rechazado |
| **Consentimiento desactualizado** | Versión anterior | ❌ Rechazado |
| **Consentimiento implícito** | No explícito | ❌ Rechazado |
| **Consentimiento para otro propósito** | Diferente a DNA | ❌ Rechazado |

**Preguntas abiertas:**
- ¿Cómo se almacena el consentimiento? → Consent tracking con versionado
- ¿Se puede exportar el consentimiento? → Sí, para DSAR

---

### 11.6. Regla: Emisión de Certificado con Validez Legal

**Regla:** El certificado de nacimiento debe tener validez legal con firma PQC + LTV.

| Ejemplo | Tipo de Certificado | Resultado |
|---------|---------------------|-----------|
| **Certificado permanente** | KIZUSHI disponible | ✅ Validez 20+ años |
| **Certificado temporal** | KIZUSHI no disponible | ⚠️ Validez 30 días |
| **Certificado temporal convertido** | Job de reintento exitoso | ✅ Validez 20+ años |
| **Certificado temporal expirado** | 30 días pasan sin reintento | ❌ Expirado |
| **Certificado revocado** | Autorización de revocación | ❌ Revocado |

**Preguntas abiertas:**
- ¿Qué pasa si certificado temporal expira antes de reintento? → Job de reintento cada hora
- ¿Se puede renovar certificado? → No, se emite nuevo certificado

---

### 11.7. Regla: Notificación a SENASA

**Regla:** Todo nacimiento debe notificarse a SENASA según Res. 211/2019.

| Ejemplo | SENASA | Resultado | Acción |
|---------|--------|-----------|--------|
| **Notificación exitosa** | Disponible | ✅ Notificado | Continuar |
| **Notificación fallida** | No disponible | ⚠️ Pendiente | Job de reintento |
| **Notificación diferida ejecutada** | Disponible en reintento | ✅ Notificado | Continuar |
| **Notificación diferida fallida** | No disponible tras 5 reintentos | ❌ Fallida | Alertar a coordinador |

**Preguntas abiertas:**
- ¿Qué pasa si SENASA cambia su API? → Versionado de API + adapter pattern
- ¿Se puede omitir la notificación? → No, es obligatoria por ley

---

### 11.8. Regla: Notificación a Stud Books

**Regla:** Todo nacimiento debe notificarse a stud books oficiales.

| Ejemplo | Stud Book | Resultado | Acción |
|---------|-----------|-----------|--------|
| **Notificación exitosa** | Disponible | ✅ Notificado | Continuar |
| **Notificación fallida** | No disponible | ⚠️ Pendiente | Job de reintento |
| **Notificación diferida ejecutada** | Disponible en reintento | ✅ Notificado | Continuar |
| **Notificación diferida fallida** | No disponible tras 5 reintentos | ❌ Fallida | Alertar a coordinador |

**Preguntas abiertas:**
- ¿Qué pasa si stud book cambia su API? → Versionado de API + adapter pattern
- ¿Se puede omitir la notificación? → No, es obligatoria para pureza de raza

---

### 11.9. Regla: Protección Especial de Datos DNA

**Regla:** Los datos DNA deben protegerse con cifrado AES-256-GCM y ZKP (GDPR Art. 9).

| Ejemplo | Protección | Resultado |
|---------|------------|-----------|
| **Datos cifrados** | AES-256-GCM | ✅ Protegidos |
| **ZKP proof generado** | zk-SNARKs | ✅ Privacidad garantizada |
| **Datos en texto plano** | Sin cifrado | ❌ Violación GDPR Art. 9 |
| **ZKP proof inválido** | Proof incorrecto | ❌ Rechazado |
| **Claves de cifrado rotadas** | Key rotation anual | ✅ Cumplimiento |

**Preguntas abiertas:**
- ¿Quién tiene acceso a las claves de cifrado? → Solo sistemas autorizados
- ¿Cómo se maneja la rotación de claves? → KMS + HSM

---

### 11.10. Regla: Integración Bidireccional con UMA-05

**Regla:** UC06 debe integrarse con UMA-05 para detectar duplicados en nacimientos.

| Ejemplo | UMA-05 | Resultado | Acción |
|---------|--------|-----------|--------|
| **Sin duplicados** | Detecta | ✅ Continuar | Registrar nacimiento |
| **Duplicado exacto** | Detecta | ❌ Bloquear | Notificar a coordinador |
| **UMA-05 no disponible** | No responde | ⚠️ Fallback | Detección local básica |
| **Detección local sin duplicados** | — | ✅ Continuar | Registrar nacimiento |
| **Detección local con duplicado** | — | ❌ Bloquear | Notificar a coordinador |

**Preguntas abiertas:**
- ¿Qué pasa si UMA-05 tiene alta latencia? → Timeout + fallback
- ¿Se puede desactivar la integración? → No, es crítica para integridad

---

## 12. Impact Mapping

### 12.1. Impact Map del UC06

```plantuml
@startuml UC06_Impact_Mapping
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Impact Mapping — UC06: Registrar Nacimiento (疾風)

rectangle "🎯 Why: Objetivo de Negocio" as Why {
    rectangle "Registrar nacimientos con información\ngenealógica completa y válida para\ngarantizar trazabilidad legal y pureza de raza" as Goal
}

rectangle "👥 Who: Actores" as Who {
    rectangle "Coordinadores de Santuario" as Coordinadores
    rectangle "Veterinarios DNA" as Veterinarios
    rectangle "Propietarios" as Propietarios
    rectangle "SENASA\n(regulador)" as SENASA
    rectangle "Stud Books\n(regulador)" as StudBooks
    rectangle "Laboratorios DNA\n(certificación)" as LabsDNA
    rectangle "Auditores\n(compliance)" as Auditores
}

rectangle "💡 How: Impactos en Comportamiento" as How {
    rectangle "Registrar información de nacimiento" as Impact1
    rectangle "Vincular con padres verificados" as Impact2
    rectangle "Validar genealogía con stud books" as Impact3
    rectangle "Verificar parentesco mediante DNA" as Impact4
    rectangle "Emitir certificado con validez legal" as Impact5
    rectangle "Notificar a organismos regulatorios" as Impact6
    rectangle "Detectar duplicados en nacimientos" as Impact7
    rectangle "Gestionar genealogía" as Impact8
    rectangle "Proteger datos DNA (GDPR Art. 9)" as Impact9
}

rectangle "📦 What: Entregables" as What {
    rectangle "UC06: Registrar Nacimiento" as UC06
    rectangle "NacimientoRegistrationCoordinator" as NacRegCoord
    rectangle "ParentValidator" as ParentVal
    rectangle "CompatibilityValidator" as CompatVal
    rectangle "UELNGenerator" as UELNGen
    rectangle "CodigoCasoGenerator" as CodigoGen
    rectangle "StudBookValidator" as StudBookVal
    rectangle "DNAVerificationService" as DNAVerif
    rectangle "CertificateIssuer" as CertIssuer
    rectangle "GenealogyService" as GenealogySvc
    rectangle "UMA05Integration" as UMA05Int
    rectangle "UMA11Integration" as UMA11Int
    rectangle "FallbackManager" as FallbackMgr
    rectangle "NotificationService" as NotifSvc
    rectangle "DNADataEncryption" as DNAEnc
    rectangle "ZKPGenerator" as ZKPGen
    rectangle "ConsentValidator" as ConsentVal
}

Goal --> Coordinadores
Goal --> Veterinarios
Goal --> Propietarios
Goal --> SENASA
Goal --> StudBooks
Goal --> LabsDNA
Goal --> Auditores

Coordinadores --> Impact1
Coordinadores --> Impact2
Coordinadores --> Impact5
Veterinarios --> Impact4
Propietarios --> Impact5
SENASA --> Impact6
StudBooks --> Impact3
LabsDNA --> Impact4
Auditores --> Impact9

Impact1 --> NacRegCoord
Impact2 --> ParentVal
Impact2 --> CompatVal
Impact3 --> StudBookVal
Impact4 --> DNAVerif
Impact5 --> CertIssuer
Impact6 --> NotifSvc
Impact7 --> UMA05Int
Impact8 --> GenealogySvc
Impact8 --> UMA11Int
Impact9 --> DNAEnc
Impact9 --> ZKPGen
Impact9 --> ConsentVal

NacRegCoord --> UC06
ParentVal --> UC06
CompatVal --> UC06
StudBookVal --> UC06
DNAVerif --> UC06
CertIssuer --> UC06
GenealogySvc --> UC06
UMA05Int --> UC06
UMA11Int --> UC06
FallbackMgr --> UC06
NotifSvc --> UC06
DNAEnc --> UC06
ZKPGen --> UC06
ConsentVal --> UC06
UELNGen --> UC06
CodigoGen --> UC06

note right of Goal
  **Métricas:**
  - 500 nacimientos/año en Fase 1
  - 5000 nacimientos/año en Fase 3
  - 95% validación con stud books
  - 30% verificación DNA
  - 100% certificados emitidos
  - 100% notificaciones a SENASA
  - 100% notificaciones a stud books
  - 100% audit trail inmutable
  - 100% protección de datos DNA
end note

@enduml
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Registrar nacimientos** | Coordinador | Registrar información de nacimiento | NacimientoRegistrationCoordinator | 100% de nacimientos registrados |
| **Vincular con padres** | Coordinador | Vincular con padres verificados | ParentValidator + CompatibilityValidator | 100% de padres verificados |
| **Validar genealogía** | Stud Books | Validar con stud books oficiales | StudBookValidator | 95% de validaciones exitosas |
| **Verificar DNA** | Veterinario | Verificar parentesco mediante DNA | DNAVerificationService | 30% de nacimientos con DNA |
| **Emitir certificado** | Propietario | Emitir certificado con validez legal | CertificateIssuer | 100% de certificados emitidos |
| **Notificar a SENASA** | SENASA | Notificar nacimiento a SENASA | NotificationService | 100% de notificaciones |
| **Notificar a stud books** | Stud Books | Notificar registro a stud books | NotificationService | 100% de notificaciones |
| **Detectar duplicados** | Auditores | Detectar duplicados en nacimientos | UMA05Integration | 100% de detecciones |
| **Gestionar genealogía** | Auditores | Gestionar relaciones genealógicas | GenealogyService + UMA11Integration | 100% de genealogías registradas |
| **Proteger datos DNA** | Auditores | Proteger datos DNA (GDPR Art. 9) | DNADataEncryption + ZKPGenerator + ConsentValidator | 100% de datos DNA protegidos |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```plantuml
@startuml UC06_DFD_Level0
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Flow Diagram Level 0 — UC06 (疾風)

entity "Coordinador" as Coord
entity "Veterinario" as Vet
entity "Propietario" as Prop

process "HAYATE\nUMA + Stud Book Services + DNA Services + Certification Services" as HAYATE

entity "SENASA" as SENASA
entity "Stud Books" as StudBook
entity "Laboratorio DNA" as DNALab
entity "UMA-05" as UMA05
entity "UMA-11" as UMA11

Coord --> HAYATE : "Datos de gestión\nSolicitudes de registro\nSolicitudes de certificado"
Vet --> HAYATE : "Resultados DNA\nSolicitudes de verificación"
Prop --> HAYATE : "Solicitudes de certificado\nConsultas de genealogía\nConsentimientos DNA"

HAYATE --> Coord : "Confirmaciones de registro\nCertificados\nNotificaciones"
HAYATE --> Vet : "Confirmaciones de verificación\nResultados DNA"
HAYATE --> Prop : "Certificados\nConfirmaciones de registro"

HAYATE --> SENASA : "Notificaciones de nacimiento"
SENASA --> HAYATE : "Confirmaciones de notificación"

HAYATE --> StudBook : "Validaciones de genealogía\nNotificaciones de registro"
StudBook --> HAYATE : "Resultados de validación\nConfirmaciones de notificación"

HAYATE --> DNALab : "Solicitudes de verificación\nMuestras DNA"
DNALab --> HAYATE : "Resultados DNA"

HAYATE --> UMA05 : "Solicitudes de detección de duplicados"
UMA05 --> HAYATE : "Resultados de detección"

HAYATE --> UMA11 : "Solicitudes de registro de genealogía"
UMA11 --> HAYATE : "Confirmaciones de registro"

@enduml
```

### 13.2. DFD Level 1 (Detailed)

```plantuml
@startuml UC06_DFD_Level1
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

title Data Flow Diagram Level 1 - UC06

rectangle "Coordinador" as Coord <<Entity>>
rectangle "Veterinario" as Vet <<Entity>>
rectangle "Propietario" as Prop <<Entity>>

rectangle "1.0\nValidar Autenticación" as P1 <<Process>>
rectangle "2.0\nValidar Permisos" as P2 <<Process>>
rectangle "3.0\nValidar Padres" as P3 <<Process>>
rectangle "4.0\nValidar Compatibilidad" as P4 <<Process>>
rectangle "5.0\nDetectar Duplicados" as P5 <<Process>>
rectangle "6.0\nGenerar Identificadores" as P6 <<Process>>
rectangle "7.0\nCrear Registro" as P7 <<Process>>
rectangle "8.0\nRegistrar Genealogía" as P8 <<Process>>
rectangle "9.0\nValidar con Stud Book" as P9 <<Process>>
rectangle "10.0\nVerificar DNA (opcional)" as P10 <<Process>>
rectangle "11.0\nEmitir Certificado" as P11 <<Process>>
rectangle "12.0\nPersistir Datos" as P12 <<Process>>
rectangle "13.0\nEmitir Eventos" as P13 <<Process>>
rectangle "14.0\nSellar Criptográficamente" as P14 <<Process>>
rectangle "15.0\nNotificar Stakeholders" as P15 <<Process>>
rectangle "16.0\nNotificar SENASA" as P16 <<Process>>
rectangle "17.0\nNotificar Stud Books" as P17 <<Process>>

rectangle "D1:\nPostgreSQL" as D1 <<DataStore>>
rectangle "D2:\nRedis Cache" as D2 <<DataStore>>
rectangle "D3:\nKafka" as D3 <<DataStore>>
rectangle "D4:\nS3 WORM" as D4 <<DataStore>>
rectangle "D5:\nKIZUSHI" as D5 <<DataStore>>

rectangle "SENASA" as SENASA <<Entity>>
rectangle "Stud Book" as StudBook <<Entity>>
rectangle "DNA Lab" as DNALab <<Entity>>
rectangle "UMA-05" as UMA05 <<Entity>>
rectangle "UMA-11" as UMA11 <<Entity>>

Coord --> P1 : "Token JWT"
Vet --> P1 : "Token JWT"
Prop --> P1 : "Token JWT"

P1 --> D2 : "Cache lookup"
D2 --> P1 : "Claims (cache hit)"
P1 --> P2 : "Claims válidos"

P2 --> P3 : "Permisos OK"
P3 --> P4 : "Padres válidos"
P4 --> P5 : "Compatibles"
P5 --> UMA05 : "Detectar duplicados"
UMA05 --> P5 : "Resultado"
P5 --> P6 : "Sin duplicados"

P6 --> P7 : "Identificadores generados"
P7 --> D1 : "INSERT nacimiento"
D1 --> P7 : "Confirmación"

P7 --> P8 : "Nacimiento creado"
P8 --> UMA11 : "Registrar genealogía"
UMA11 --> P8 : "Confirmación"

P8 --> P9 : "Genealogía registrada"
P9 --> StudBook : "Validar genealogía"
StudBook --> P9 : "Resultado validación"

P9 --> P10 : "Validación exitosa"
Vet --> P10 : "Resultado DNA"
P10 --> DNALab : "Verificar parentesco"
DNALab --> P10 : "Resultado DNA"

P10 --> P11 : "DNA verificado (o no solicitado)"
P11 --> D5 : "Sellar certificado"
D5 --> P11 : "ltv_archive_ref"

P11 --> P12 : "Certificado emitido"
P12 --> D1 : "INSERT certificado"
D1 --> P12 : "Confirmación"

P12 --> P13 : "Datos persistidos"
P13 --> D3 : "Publish events"
D3 --> P13 : "Ack"

P13 --> P14 : "Eventos"
P14 --> D5 : "Sellar con PQC + LTV"
D5 --> P14 : "ltv_archive_ref"
P14 --> D4 : "Store in WORM"
D4 --> P14 : "Confirmación"

P14 --> P15 : "Eventos sellados"
P15 --> Coord : "Notificación"
P15 --> Vet : "Notificación"
P15 --> Prop : "Notificación"

P15 --> P16 : "Notificar SENASA"
P16 --> SENASA : "Notificación nacimiento"
SENASA --> P16 : "Confirmación"

P16 --> P17 : "SENASA notificado"
P17 --> StudBook : "Notificación registro"
StudBook --> P17 : "Confirmación"

@enduml

```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen | Sensibilidad |
|-------|--------|---------|-------|------------|---------|--------------|
| **F01** | Coordinador/Veterinario/Propietario | HAYATE | Datos de gestión, solicitudes | Por gestión | ~1KB | 🟠 Restringido |
| **F02** | HAYATE | SENASA | Notificaciones de nacimiento | Por registro | ~1KB | 🟠 Restringido |
| **F03** | HAYATE | Stud Book | Validaciones de genealogía | Por registro | ~1KB | 🟢 Público |
| **F04** | HAYATE | DNA Lab | Solicitudes de verificación | Por verificación | ~5KB | 🔴 Crítico |
| **F05** | DNA Lab | HAYATE | Resultados DNA | Por verificación | ~100B | 🔴 Crítico |
| **F06** | HAYATE | PostgreSQL | Nacimientos, certificados, validaciones, DNA, genealogías | Por gestión | ~10KB | 🟠 Restringido |
| **F07** | HAYATE | Kafka | Eventos de dominio | Por gestión | ~3KB | 🟠 Restringido |
| **F08** | HAYATE | KIZUSHI | Sellado de eventos | Por gestión | ~10KB | 🔴 Crítico |
| **F09** | KIZUSHI | S3 WORM | LTV Archive + documentos | Por gestión | ~50KB | 🔴 Crítico |
| **F10** | HAYATE | UMA-05 | Solicitudes de detección de duplicados | Por registro | ~500B | 🟠 Restringido |
| **F11** | HAYATE | UMA-11 | Solicitudes de registro de genealogía | Por registro | ~1KB | 🟠 Restringido |
| **F12** | Veterinario | HAYATE | Resultados DNA | Por verificación | ~2KB | 🔴 Crítico |
| **F13** | HAYATE | NOTIFY | Notificaciones a stakeholders | Por gestión | ~500B | 🟡 Confidencial |

### 13.4. Consideraciones de Privacidad en Flujos de Datos

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **F01** | Datos del coordinador/veterinario/propietario | 🟠 Restringido | Encryption in transit, access control |
| **F02** | Datos de nacimiento | 🟠 Restringido | Hash in logs, minimal disclosure |
| **F03** | Datos genealógicos | 🟢 Público | Public data, no special controls |
| **F04** | Muestras DNA | 🔴 Crítico | ZKP, encryption at rest |
| **F05** | Resultados DNA | 🔴 Crítico | Hash in logs, encryption |
| **F06** | Todos los datos de gestión | 🟠 Restringido | Encryption at rest, RLS, access control |
| **F07** | Eventos de dominio | 🟠 Restringido | PII masking in logs |
| **F08** | Eventos sellados | 🔴 Crítico | PQC signatures, WORM storage |
| **F09** | LTV Archive | 🔴 Crítico | PQC signatures, WORM storage |
| **F10** | Datos de detección | 🟠 Restringido | Encryption, minimal disclosure |
| **F11** | Datos genealógicos | 🟠 Restringido | Encryption, minimal disclosure |
| **F12** | Resultados DNA | 🔴 Crítico | Encryption at rest |
| **F13** | Notificaciones | 🟡 Confidencial | Encryption, minimal disclosure |

---

## 14. Matriz de Artefactos vs. Requisitos

### 14.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura Total |
|-----------|---------------|----------------|-------------------|
| **C4 Context** | RF-001 a RF-070 | RNF-013 a RNF-034 | 100% |
| **C4 Containers** | RF-001 a RF-070 | RNF-001 a RNF-034 | 100% |
| **C4 Components** | RF-001 a RF-070 | RNF-001 a RNF-065 | 100% |
| **C4 Code** | RF-001 a RF-070 | RNF-047 a RNF-054 | 100% |
| **Event Storming** | RF-001 a RF-070 | RNF-017 a RNF-019, RNF-051 | 100% |
| **User Journey (Coordinador)** | RF-001 a RF-008, RF-031 a RF-038 | RNF-037 a RNF-046 | 35% |
| **User Journey (Veterinario)** | RF-026 a RF-030 | RNF-036 | 10% |
| **User Journey (Propietario)** | RF-031 a RF-038 | RNF-037 a RNF-046 | 20% |
| **Domain Storytelling** | RF-001 a RF-070 | RNF-001 a RNF-065 | 100% |
| **Example Mapping** | RF-017 a RF-020, RF-021 a RF-025, RF-026 a RF-030, RF-031 a RF-038, RF-039 a RF-044, RF-045 a RF-048 | RNF-004, RNF-017 a RNF-019, RNF-036 | 80% |
| **Impact Mapping** | RF-001 a RF-070 | RNF-001 a RNF-065 | 100% |
| **Data Flow** | RF-001 a RF-070 | RNF-030 a RNF-046 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ | ⚠️ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ❌ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey (Coordinador)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **User Journey (Veterinario)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ |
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
| **C4 Context** | RF-001 a RF-070 | RNF-013 a RNF-034 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-070 | RNF-001 a RNF-034 | — | — | — | — |
| **C4 Components** | RF-001 a RF-070 | RNF-001 a RNF-065 | — | — | — | — |
| **C4 Code** | RF-001 a RF-070 | RNF-047 a RNF-054 | — | — | — | — |
| **Event Storming** | RF-001 a RF-070 | RNF-017 a RNF-019, RNF-051 | BR-UMA-101 a BR-UMA-153 | — | 8 eventos | UMA-06-T-I-* |
| **User Journey (Coordinador)** | RF-001 a RF-008, RF-031 a RF-038 | RNF-037 a RNF-046 | BR-UMA-101 a BR-UMA-108, BR-131 a BR-138 | POST /v1/nacimientos/* | — | UMA-06-T-E-02 |
| **User Journey (Veterinario)** | RF-026 a RF-030 | RNF-036 | BR-UMA-126 a BR-UMA-130 | POST /v1/nacimientos/{id}/dna | — | UMA-06-T-E-03 |
| **User Journey (Propietario)** | RF-031 a RF-038 | RNF-037 a RNF-046 | BR-UMA-131 a BR-UMA-138 | POST /v1/nacimientos/{id}/certificado | — | UMA-06-T-E-01 |
| **Domain Storytelling** | RF-001 a RF-070 | RNF-001 a RNF-065 | BR-UMA-101 a BR-UMA-153 | POST/GET/PATCH/DELETE /v1/nacimientos/* | Todos | UMA-06-T-* |
| **Example Mapping** | RF-017 a RF-020, RF-021 a RF-025, RF-026 a RF-030, RF-031 a RF-038, RF-039 a RF-044, RF-045 a RF-048 | RNF-004, RNF-017 a RNF-019, RNF-036 | BR-UMA-117 a BR-120, BR-121 a BR-125, BR-126 a BR-130, BR-131 a BR-138, BR-139 a BR-144, BR-145 a BR-148 | POST/GET/PATCH/DELETE /v1/nacimientos/* | — | UMA-06-T-U-* |
| **Impact Mapping** | RF-001 a RF-070 | RNF-001 a RNF-065 | — | POST/GET/PATCH/DELETE /v1/nacimientos/* | Todos | — |
| **Data Flow** | RF-001 a RF-070 | RNF-030 a RNF-046 | — | POST/GET/PATCH/DELETE /v1/nacimientos/* | Todos | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-UC06-001: C4 Model con Stud Book Services y DNA Services como Contenedores Separados

- **Estado**: ✅ Accepted
- **Contexto:** Los Stud Book Services y DNA Services son componentes críticos que merecen visibilidad propia en la arquitectura.
- **Decisión**: Modelar Stud Book Services y DNA Services como contenedores separados en C4 Level 2, con sus propios componentes específicos.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de validación genealógica y verificación DNA
  - ✅ Fácil evolución independiente de cada servicio
  - ✅ Mejor comunicación con stakeholders
  - ⚠️ Requiere mantener sincronización entre contenedores
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Necesita documentación de interfaces de stud books y DNA

### 16.2. ADR-MA-UC06-002: Event Storming con Focus en Genealogía y Certificación

- **Estado**: ✅ Accepted
- **Contexto:** UC06 implica un proceso completo de registro genealógico con validación, certificación y notificaciones regulatorias.
- **Decisión**: Incluir eventos de genealogía y certificación (NacimientoRegistrado, GenealogiaValidada, CertificadoEmitido, DNAVerificado, ValidacionManualRequerida, CertificadoTemporalEmitido) como parte central del Event Storming.
- **Consecuencias**:
  - ✅ Visibilidad completa del proceso genealógico
  - ✅ Identificación temprana de puntos de fallo regulatorio
  - ✅ Mejor diseño de fallbacks
  - ⚠️ Event Storming más complejo
  - ⚠️ Requiere expertise en genealogía y certificación
  - ⚠️ Necesita validación con Legal y Compliance

### 16.3. ADR-MA-UC06-003: User Journey Maps con 3 Personas Distintas

- **Estado**: ✅ Accepted
- **Contexto:** Coordinador, Veterinario y Propietario tienen necesidades y contextos muy diferentes para registrar nacimientos.
- **Decisión**: Crear 3 User Journey Maps separados, uno por cada persona, con énfasis en sus pain points específicos.
- **Consecuencias**:
  - ✅ UX optimizada para cada persona
  - ✅ Identificación de pain points específicos
  - ✅ Mejor empatía con usuarios
  - ⚠️ Requiere 3x effort de research
  - ⚠️ Posible inconsistencia entre journeys
  - ⚠️ Necesita validación con usuarios reales de cada tipo

### 16.4. ADR-MA-UC06-004: Domain Storytelling con Focus en Genealogía y Certificación

- **Estado**: ✅ Accepted
- **Contexto:** UC06 maneja procesos genealógicos complejos con validación de stud books, verificación DNA y emisión de certificados con validez legal.
- **Decisión**: Incluir consideraciones de genealogía y certificación explícitas en cada historia de dominio, con énfasis en validación con stud books, verificación DNA opcional y emisión de certificados.
- **Consecuencias**:
  - ✅ Genealogía y certificación integradas desde el diseño
  - ✅ Cumplimiento de ISO 11784/11785, UELN, SENASA, Ley 14.346
  - ✅ Mejor comunicación con Legal y Compliance
  - ⚠️ Historias más largas y complejas
  - ⚠️ Requiere expertise en genealogía y certificación
  - ⚠️ Necesita validación con Legal y Compliance

### 16.5. ADR-MA-UC06-005: Example Mapping con Reglas de Genealogía y Certificación Específicas

- **Estado**: ✅ Accepted
- **Contexto:** UC06 tiene reglas de negocio únicas (formato de UELN, compatibilidad de razas, validación con stud books, verificación DNA opcional, emisión de certificado con validez legal, notificaciones a SENASA y stud books) que no existen en otros UCs.
- **Decisión**: Crear examples específicos para cada regla de genealogía y certificación única de UC06, con énfasis en edge cases de compliance.
- **Consecuencias**:
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD específicos de UC06
  - ✅ Detección temprana de ambigüedades regulatorias
  - ⚠️ Requiere tiempo de workshop con Legal y Compliance
  - ⚠️ Puede generar muchos examples
  - ⚠️ Necesita mantenimiento con cambios regulatorios

### 16.6. ADR-MA-UC06-006: Impact Mapping con Métricas de Genealogía y Certificación

- **Estado**: ✅ Accepted
- **Contexto:** UC06 tiene objetivos de genealogía y certificación explícitos (100% nacimientos registrados, 95% validación con stud books, 30% verificación DNA, 100% certificados emitidos, 100% notificaciones a SENASA y stud books) que deben medirse.
- **Decisión**: Incluir métricas de genealogía y certificación en el Impact Mapping, junto con métricas de negocio tradicionales.
- **Consecuencias**:
  - ✅ Alineación clara con objetivos de genealogía y certificación
  - ✅ Métricas de éxito de genealogía y certificación definidas
  - ✅ Priorización basada en impacto regulatorio
  - ⚠️ Requiere participación de Legal y Compliance
  - ⚠️ Puede cambiar con cambios regulatorios
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-UC06-007: Data Flow Diagram con Clasificación de Sensibilidad DNA

- **Estado**: ✅ Accepted
- **Contexto:** UC06 maneja datos con diferentes niveles de sensibilidad DNA (muestras DNA = 🔴 Crítico, resultados DNA = 🔴 Crítico, datos genealógicos = 🟠 Restringido, certificados = 🟢 Público).
- **Decisión**: Incluir clasificación de sensibilidad DNA en cada flujo de datos del DFD, con controles específicos por nivel.
- **Consecuencias**:
  - ✅ Visibilidad de flujos de datos DNA
  - ✅ Identificación de puntos de control de compliance DNA
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios regulatorios
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con Legal y DPO

### 16.8. ADR-MA-UC06-008: Circuit Breakers Explícitos en C4 Components

- **Estado**: ✅ Accepted
- **Contexto:** Los Stud Book APIs, SENASA API y DNA Lab API pueden fallar o tener latencia alta, requiriendo circuit breakers.
- **Decisión**: Modelar circuit breakers explícitos en StudBookValidator, SENASANotifier y DNAVerificationService en C4 Level 3, con fallback a validación manual, notificación diferida y registro sin DNA respectivamente.
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de APIs externas
  - ✅ Gestión no bloqueada
  - ✅ Mejor experiencia de usuario
  - ⚠️ Complejidad adicional de implementación
  - ⚠️ Requiere monitoring de circuit breakers
  - ⚠️ Necesita job de reconciliación

### 16.9. ADR-MA-UC06-009: Fallback Manager como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** UC06 tiene 3 fallbacks específicos: validación manual (stud books), notificación diferida (SENASA), certificado temporal (KIZUSHI).
- **Decisión**: Modelar FallbackManager como componente dedicado con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de fallback
  - ✅ Fácil evolución independiente de los fallbacks
  - ✅ Mejor monitoring de uso de fallbacks
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con otros componentes
  - ⚠️ Necesita alertas para fallos de fallbacks

### 16.10. ADR-MA-UC06-010: Bidirectional Integration como Componentes Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** UC06 debe integrarse bidireccionalmente con UMA-05 (detección de duplicados) y UMA-11 (gestión de genealogía).
- **Decisión**: Modelar UMA05Integration y UMA11Integration como componentes dedicados con sus propias interfaces.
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
| **RISK-MA-UC06-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Living documentation + CI/CD validation | Tech Lead |
| **RISK-MA-UC06-002** | Event Storming sin participación de Legal y Compliance | 3 | 4 | 12 | Workshop obligatorio con Legal + Compliance + domain experts | Product Owner |
| **RISK-MA-UC06-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research con coordinadores/veterinarios/propietarios + usability testing | UX Designer |
| **RISK-MA-UC06-004** | Example Mapping genera demasiados examples para reglas de genealogía y certificación | 3 | 2 | 6 | Priorización de examples críticos + review con Legal y Compliance | QA Lead |
| **RISK-MA-UC06-005** | Impact Mapping no incluye métricas de genealogía y certificación | 2 | 4 | 8 | Incluir Legal y Compliance en workshop de Impact Mapping | Product Owner |
| **RISK-MA-UC06-006** | Data Flow no considera flujos DNA | 3 | 4 | 12 | Incluir DNA Services en DFD + validación con Legal y DPO | Security Engineer |
| **RISK-MA-UC06-007** | C4 Model no refleja complejidad de Stud Book Services y DNA Services | 2 | 3 | 6 | Documentar Stud Book Services y DNA Services en C4 Components + validation con architects | Architect |
| **RISK-MA-UC06-008** | Domain Storytelling no cubre casos de fallback y certificación | 2 | 4 | 8 | Incluir historias específicas de fallback y certificación + validation con Legal y Compliance | Business Analyst |
| **RISK-MA-UC06-009** | Stud Book APIs cambian sin aviso | 3 | 4 | 12 | Versioned integration + monitoring + fallback graceful | Integration Lead |
| **RISK-MA-UC06-010** | SENASA requirements cambian frecuentemente | 3 | 3 | 9 | Regulatory monitoring + flexible architecture | Legal Counsel |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | Requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-06) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | Flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-06) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-06) | Máquina de estados |
| `06_Robustness_Diagram.md` (UMA-06) | Componentes BCE |
| `07_Sequence_Diagram.md` (UMA-06) | Interacciones |
| `08_Final_Class_Design.md` (UMA-06) | Diseño de clases |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Tests basados en ejemplos |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Product_Vision.md` | Objetivos de negocio para Impact Mapping |
| `Stakeholder_Map.md` | Actores para User Journey |
| `09_Cryptographic_Standards.md` | PQC + LTV en Event Storming |
| `11_Privacy_Framework.md` | Privacidad en Data Flow (GDPR Art. 9) |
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
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |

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
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, 3 User Journey Maps (Coordinador, Veterinario, Propietario), 6 Domain Stories, 10 Example Mappings, Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 10 ADRs y 10 riesgos |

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
- **Anexo S:** GDPR Art. 9 - Special Categories of Data (DNA)
- **Anexo T:** Lista de Stud Books Oficiales
- **Anexo U:** Lista de Laboratorios DNA Certificados
- **Anexo V:** Catálogo de Razas Equinas
- **Anexo W:** Catálogo de Compatibilidad de Razas
- **Anexo X:** Catálogo de Colores/Capas
- **Anexo Y:** Formato de UELN Provisional
- **Anexo Z:** Formato de Código de Caso
- **Anexo AA:** Template de Certificado de Nacimiento
- **Anexo AB:** Proceso de Validación Manual de Stud Books
- **Anexo AC:** Proceso de Notificación Diferida a SENASA
- **Anexo AD:** Proceso de Reintento de Certificado Permanente

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio, legal, compliance y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-06. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Domain Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>