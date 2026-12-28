# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Product Owners, Business Analysts, UX Designers, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de diseño  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping, Mermaid 11.x, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC08](#8-event-storming-del-uc08)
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

Este documento **Modern Artifacts** complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema, con énfasis en las particularidades únicas de este UC:

- **Subida masiva** de fotos e imágenes de equinos (JPEG, PNG, HEIC, WebP, TIFF)
- **Validación multi-formato** con verificación de integridad y autenticidad
- **Cifrado automático** de fotos con AES-256-GCM al reposo
- **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
- **Geolocalización opcional** con consentimiento explícito del propietario
- **Generación automática de miniaturas** para visualización eficiente
- **Asociación con equinos** específicos con validación de pertenencia
- **Múltiples fotos por equino** con ordenamiento y etiquetado
- **Visibilidad configurable** por foto (pública, privada, restringida)
- **Eliminación segura** con audit trail inmutable
- **Versionado de fotos** (reemplazo manteniendo historial)
- **Detección de fotos duplicadas** por hash perceptual
- **Integración bidireccional** con UMA-15 (perfil integral) y UMA-16 (visibilidad)
- **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
- **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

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
11. **Garantizar compliance regulatorio y ético** (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25)
12. **Modelar procesamiento multimedia** como eje central de la gestión de fotos

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code)
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots regulatorios
- ✅ **User Journey Map** con 3 personas (Coordinador, Veterinario, Propietario)
- ✅ **Domain Storytelling** con 6 historias de dominio específicas de UC08
- ✅ **Example Mapping** con 10 reglas de negocio regulatorias y de privacidad
- ✅ **Impact Mapping** con objetivos, actores, impactos y entregables
- ✅ **Data Flow Diagram** con flujos de datos críticos incluyendo protección de fotos/GPS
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
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-08) | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-08) | **Complementa**: modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-08) | **Complementa**: máquina de estados |
| `06_Robustness_Diagram.md` (UMA-08) | **Complementa**: componentes BCE |
| `07_Sequence_Diagram.md` (UMA-08) | **Complementa**: interacciones |
| `08_Final_Class_Design.md` (UMA-08) | **Complementa**: diseño de clases |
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
| **Level 2** | Container | Arquitectos, DevOps | Tecnologías y contenedores (incluyendo servicios multimedia y jobs) |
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

1. **Awareness**: Usuario toma conciencia de la necesidad de subir fotos
2. **Consideration**: Usuario evalúa opciones y reúne documentación
3. **Decision**: Usuario decide usar HAYATE para gestión de fotos
4. **Action**: Usuario ejecuta la acción (subir foto, configurar visibilidad, versionar)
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
| **MA12** | **Multimedia-Aware** | Procesos multimedia modelados explícitamente | Event Storming, Domain Storytelling |
| **MA13** | **Bulk-Operation-Aware** | Operaciones masivas modeladas con batch processing | C4 Components, Data Flow |
| **MA14** | **Async-Processing-Aware** | Procesamiento asíncrono con generación de miniaturas | C4 Containers, User Journey |
| **MA15** | **Privacy-Aware** | Protección de fotos y GPS (GDPR Art. 25) | Data Flow, Example Mapping |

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
| **Multimedia** | No modelada | Multimedia como eje central |
| **Bulk Operations** | No modeladas | Batch processing modelado |
| **Async Processing** | No modelado | Jobs + dashboard modelados |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Personas["Personas"]
        DMS["Coordinador<br/>Sube fotos<br/>Gestiona visibilidad"]
        Vet["Veterinario<br/>Sube fotos clinicas<br/>Gestiona visibilidad"]
        Owner["Propietario<br/>Sube fotos personales<br/>Gestiona visibilidad"]
        Validator["Validador Humano<br/>Resuelve duplicadas<br/>Corrige inconsistencias"]
    end

    subgraph ExternalSystems["Sistemas Externos"]
        SENASA["SENASA<br/>Notificacion oficial"]
        StudBook["Stud Books<br/>Registros genealogicos"]
        UMA03["UMA-03<br/>Regularizacion"]
        UMA04["UMA-04<br/>Gestion IDs"]
        UMA05["UMA-05<br/>Deteccion duplicadas"]
        Legacy["Sistemas Legacy<br/>Fuente de fotos"]
    end

    HAYATE["HAYATE<br/>Sistema de Gestion<br/>Equina Premium<br/>Incluye motor UMA<br/>+ Multimedia Services<br/>+ Job Services"]

    DMS --> HAYATE
    Vet --> HAYATE
    Owner --> HAYATE
    Validator --> HAYATE
    Legacy --> HAYATE

    HAYATE --> SENASA
    HAYATE --> StudBook
    HAYATE --> UMA03
    HAYATE --> UMA04
    HAYATE --> UMA05

    classDef person fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef system fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef external fill:#B25B68,stroke:#7A3D45,color:#fff

    class DMS,Vet,Owner,Validator person
    class HAYATE system
    class SENASA,StudBook,UMA03,UMA04,UMA05,Legacy external
```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Coordinador** | Person | Usuario primario que ejecuta la gestión multimedia | Subir fotos, configurar visibilidad, etiquetar, ordenar |
| **Veterinario** | Person | Usuario primario que sube fotos clínicas | Subir fotos de evolución clínica, tratamientos |
| **Propietario** | Person | Usuario primario que sube fotos personales | Subir fotos personales del equino |
| **Validador Humano** | Person | Usuario primario que resuelve inconsistencias | Resolver duplicadas, corregir inconsistencias |
| **SENASA** | External System | Servicio Nacional de Sanidad y Calidad Agroalimentaria | Recibir notificación de fotos oficiales |
| **Stud Books** | External System | Registros genealógicos oficiales | Recibir notificación de fotos genealógicas |
| **UMA-03** | External System | UC de regularización posterior | Recibir equinos importados para regularización |
| **UMA-04** | External System | UC de gestión de IDs | Asignar identificadores a equinos |
| **UMA-05** | External System | UC de detección de duplicados | Detectar duplicados durante gestión |
| **Sistemas Legacy** | External System | Fuentes de fotos a migrar | Proveer archivos legacy en múltiples formatos |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium con motor UMA + servicios multimedia | Gestionar fotos de equinos con integridad, trazabilidad y compliance |

### 4.3. Límites del Sistema

**Incluido en HAYATE (Motor UMA + Servicios Multimedia):**
- Subida multi-formato de fotos (JPEG, PNG, HEIC, WebP, TIFF)
- Validación de integridad con checksum SHA-256
- Cifrado automático con AES-256-GCM
- Extracción de metadata EXIF
- Generación de miniaturas (3 tamaños)
- Detección de duplicadas por hash perceptual
- Gestión de visibilidad configurable
- Versionado con preservación de historial
- Eliminación segura con cuarentena
- Consentimiento de geolocalización
- Audit trail inmutable con firmas PQC + LTV

**Excluido de HAYATE (otros motores/sistemas):**
- Creación de equino identificado (→ **UMA-01**)
- Creación de equino NN (→ **UMA-02**)
- Regularización de identidad (→ **UMA-03**)
- Gestión de identificadores (→ **UMA-04**)
- Detección de duplicados (→ **UMA-05**)
- Registro de nacimiento (→ **UMA-06**)
- Importación masiva (→ **UMA-07**)
- Gestión de genealogía completa (→ **UMA-11**)
- Perfil integral (→ **UMA-15**)
- Visibilidad (→ **UMA-16**)
- Pasaporte de Vida (→ **UMA-17**)
- Transiciones de estado vital (→ **UMA-18**)
- Legal Hold management (→ **UMA-20**)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Personas["Personas"]
        DMS["Coordinador"]
        Vet["Veterinario"]
        Owner["Propietario"]
    end

    subgraph HAYATE["Sistema HAYATE"]
        WebApp["Web Application<br/>React + TypeScript<br/>Interfaz web para gestion multimedia"]
        API["API Gateway<br/>NestJS + TypeScript<br/>REST API para gestion de fotos"]
        UMA["UMA Engine<br/>Node.js + TypeScript<br/>Motor de gestion multimedia"]
        Multimedia["Multimedia Services<br/>Node.js + TypeScript<br/>Parseo + Transformacion + Miniaturas"]
        Jobs["Job Services<br/>Node.js + Bull<br/>Procesamiento asincrono"]
        SHUGO["SHUGO IAM<br/>Go + OAuth 2.0<br/>Autenticacion y autorizacion"]
        KIZUSHI["KIZUSHI<br/>Rust + gRPC<br/>Audit trail con PQC + LTV"]
        HITO["HITO<br/>Node.js + TypeScript<br/>Gestion de actores humanos"]
        NOTIFY["NOTIFY<br/>Node.js + TypeScript<br/>Notificaciones y alertas"]
        
        subgraph DataLayer["Capa de Datos"]
            PG["PostgreSQL<br/>PostgreSQL 15+<br/>BD principal con RLS + append-only"]
            Redis["Redis<br/>Redis 7+<br/>Cache + Circuit Breakers + Locks"]
            Kafka["Apache Kafka<br/>Kafka 3.5+<br/>Event streaming"]
            S3["S3 WORM<br/>AWS S3<br/>Almacenamiento inmutable"]
        end
    end

    subgraph External["Servicios Externos"]
        SENASA["SENASA API"]
        StudBook["Stud Book APIs"]
        UMA03["UMA-03"]
        UMA04["UMA-04"]
        UMA05["UMA-05"]
        CDN["CDN Provider"]
    end

    DMS --> WebApp
    Vet --> WebApp
    Owner --> WebApp
    WebApp --> API
    API --> UMA
    UMA --> Multimedia
    UMA --> Jobs
    UMA --> SHUGO
    UMA --> KIZUSHI
    UMA --> HITO
    UMA --> NOTIFY
    Multimedia --> Legacy
    Jobs --> Redis
    UMA --> UMA03
    UMA --> UMA04
    UMA --> UMA05
    UMA --> PG
    UMA --> Redis
    UMA --> Kafka
    UMA --> S3
    UMA --> SENASA
    UMA --> StudBook
    Multimedia --> CDN

    classDef person fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef container fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef database fill:#B2945B,stroke:#7A653D,color:#fff
    classDef external fill:#B25B68,stroke:#7A3D45,color:#fff

    class DMS,Vet,Owner person
    class WebApp,API,UMA,Multimedia,Jobs,SHUGO,KIZUSHI,HITO,NOTIFY container
    class PG,Redis,Kafka,S3 database
    class SENASA,StudBook,UMA03,UMA04,UMA05,CDN external
```

### 5.2. Descripción de Contenedores

| Contenedor | Tecnología | Responsabilidad | SLA |
|------------|-----------|-----------------|-----|
| **Web Application** | React, TypeScript, Next.js | Interfaz web para gestión multimedia | 99.9% uptime |
| **API Gateway** | NestJS, TypeScript, Kong | REST API para gestión de fotos | 99.99% uptime |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de gestión multimedia | 99.99% uptime |
| **Multimedia Services** | Node.js, TypeScript | Parseo multi-formato, transformación, miniaturas | 99.9% uptime |
| **Job Services** | Node.js, Bull | Procesamiento asíncrono con jobs | 99.9% uptime |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable, sellado criptográfico | 99.99% uptime |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos | 99.9% uptime |
| **NOTIFY** | Node.js, TypeScript | Notificaciones y alertas | 99.5% uptime |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID con RLS + append-only | 99.99% uptime |
| **Redis** | Redis 7+ | Cache, circuit breakers, distributed locks | 99.9% uptime |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de fotos cifradas | 99.999999999% durability |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos |
|--------|---------|-----------|------------|-------|
| **Web App** | API Gateway | HTTPS | Por request | JSON |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf |
| **UMA Engine** | Multimedia Services | gRPC | Por foto | Protobuf |
| **UMA Engine** | Job Services | REST | Por foto | JSON |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf |
| **UMA Engine** | HITO | HTTPS | Por request | JSON |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents |
| **Multimedia Services** | Sistemas Legacy | File upload | Por foto | Multi-format |
| **Job Services** | Redis | Redis Protocol | Por job | Binary |
| **UMA Engine** | UMA-03 | Event-driven | Por foto | CloudEvents |
| **UMA Engine** | UMA-04 | Event-driven | Por foto | CloudEvents |
| **UMA Engine** | UMA-05 | Event-driven | Por foto | CloudEvents |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON |
| **UMA Engine** | S3 WORM | HTTPS | Por foto | Binary |
| **UMA Engine** | SENASA | HTTPS | Por foto | JSON |
| **UMA Engine** | Stud Book | HTTPS | Por foto | JSON |
| **Multimedia Services** | CDN | HTTPS | Por miniatura | Binary |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine + Multimedia Services + Job Services

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph UMAEngine["UMA Engine"]
        FotoCoord["FotoCoordinator<br/>Orquesta todas las operaciones<br/>de gestion multimedia"]
        AuthVal["AuthenticationValidator<br/>Valida tokens JWT"]
        AuthzVal["AuthorizationValidator<br/>Valida permisos RBAC/ABAC"]
        FileVal["FileValidator<br/>Valida formato y tamano"]
        MetaVal["MetadataValidator<br/>Valida metadata EXIF"]
        EXIFExt["EXIFExtractor<br/>Extrae metadata EXIF"]
        MetaSan["MetadataSanitizer<br/>Sanitiza metadata sensible"]
        PhotoEnc["PhotoEncryptor<br/>Cifra fotos AES-256-GCM"]
        GPSEnc["GPSEncryptor<br/>Cifra GPS AES-256-GCM"]
        ConsVal["ConsentValidator<br/>Valida consentimiento GPS"]
        ThumbGen["ThumbnailGenerator<br/>Genera miniaturas 3 tamanos"]
        HashCalc["HashCalculator<br/>Calcula hash perceptual"]
        DupDet["DuplicateDetector<br/>Detecta fotos similares"]
        PhotoAssoc["PhotoAssociator<br/>Asocia foto con equino"]
        VisApp["VisibilityApplier<br/>Aplica visibilidad"]
        PersistMgr["PersistenceManager<br/>Persiste datos ACID"]
        AuditMgr["AuditTrailManager<br/>Gestiona audit trail"]
        EventPub["EventPublisher<br/>Publica eventos Kafka"]
        SealMgr["SealingManager<br/>Sella con PQC + LTV"]
        CDNMgr["CDNManager<br/>Gestiona CDN"]
        S3Mgr["S3Manager<br/>Gestiona S3 WORM"]
        NotifSvc["NotificationService<br/>Notifica stakeholders"]
        UMA15Int["UMA15Integration<br/>Integra con UMA-15"]
        UMA16Int["UMA16Integration<br/>Integra con UMA-16"]
        VerMgr["VersioningManager<br/>Gestiona versionado"]
        DelMgr["DeletionManager<br/>Gestiona eliminacion"]
        FallbackMgr["FallbackManager<br/>Gestiona fallbacks"]
        StatsCalc["StatisticsCalculator<br/>Calcula estadisticas"]
    end

    subgraph DomainEntities["Entidades de Dominio"]
        Foto["Foto<br/>Aggregate Root"]
        FotoVer["FotoVersion"]
        FotoMin["FotoMiniatura"]
        FotoTag["FotoTag"]
        Consent["ConsentimientoGeolocalizacion"]
        FotoElim["FotoEliminada"]
    end

    FotoCoord --> AuthVal
    FotoCoord --> AuthzVal
    FotoCoord --> FileVal
    FotoCoord --> MetaVal
    FotoCoord --> EXIFExt
    FotoCoord --> MetaSan
    FotoCoord --> PhotoEnc
    FotoCoord --> GPSEnc
    FotoCoord --> ConsVal
    FotoCoord --> ThumbGen
    FotoCoord --> HashCalc
    FotoCoord --> DupDet
    FotoCoord --> PhotoAssoc
    FotoCoord --> VisApp
    FotoCoord --> PersistMgr
    FotoCoord --> AuditMgr
    FotoCoord --> EventPub
    FotoCoord --> SealMgr
    FotoCoord --> CDNMgr
    FotoCoord --> S3Mgr
    FotoCoord --> NotifSvc
    FotoCoord --> UMA15Int
    FotoCoord --> UMA16Int
    FotoCoord --> VerMgr
    FotoCoord --> DelMgr
    FotoCoord --> FallbackMgr
    FotoCoord --> StatsCalc

    PersistMgr --> Foto
    PersistMgr --> FotoVer
    PersistMgr --> FotoMin
    PersistMgr --> FotoTag
    PersistMgr --> Consent
    PersistMgr --> FotoElim

    Foto --> FotoVer
    Foto --> FotoMin
    Foto --> FotoTag
    Foto --> Consent
    Foto --> FotoElim

    classDef coordinator fill:#E8A838,stroke:#B27A1E,color:#fff
    classDef validator fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef manager fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef entity fill:#B25B68,stroke:#7A3D45,color:#fff
    classDef aggregate fill:#D94A4A,stroke:#A03030,color:#fff

    class FotoCoord coordinator
    class AuthVal,AuthzVal,FileVal,MetaVal,EXIFExt,MetaSan,PhotoEnc,GPSEnc,ConsVal,VisApp validator
    class ThumbGen,HashCalc,DupDet,PhotoAssoc,PersistMgr,AuditMgr,EventPub,SealMgr,CDNMgr,S3Mgr,NotifSvc,UMA15Int,UMA16Int,VerMgr,DelMgr,FallbackMgr,StatsCalc manager
    class FotoVer,FotoMin,FotoTag,Consent,FotoElim entity
    class Foto aggregate
```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA |
|------------|-----------------|--------------|-----|
| **FotoCoordinator** | Orquestar todas las operaciones de gestión multimedia | Todos los demás componentes | < 3500ms total |
| **AuthenticationValidator** | Validar autenticación con SHUGO | SHUGO IAM | < 50ms |
| **AuthorizationValidator** | Validar permisos RBAC/ABAC/ReBAC | SHUGO IAM | < 50ms |
| **FileValidator** | Validar formato, tamaño e integridad de foto | FileParser | < 100ms |
| **MetadataValidator** | Validar metadata EXIF | — | < 100ms |
| **EXIFExtractor** | Extraer metadata EXIF | EXIF Parser | < 100ms |
| **MetadataSanitizer** | Sanitizar metadata sensible | — | < 50ms |
| **PhotoEncryptor** | Cifrar fotos con AES-256-GCM | KMS | < 100ms/10MB |
| **GPSEncryptor** | Cifrar GPS con AES-256-GCM | KMS | < 100ms |
| **ConsentValidator** | Validar consentimiento de geolocalización | ConsentimientoRepository | < 50ms |
| **ThumbnailGenerator** | Generar miniaturas (small, medium, large) | Image Processor | < 500ms |
| **HashCalculator** | Calcular hash perceptual | Hash Perceptual Service | < 300ms |
| **DuplicateDetector** | Detectar fotos similares | HashCalculator, FallbackManager | < 500ms |
| **PhotoAssociator** | Asociar foto con equino | HITO | < 50ms |
| **VisibilityApplier** | Aplicar visibilidad por defecto | — | < 50ms |
| **PersistenceManager** | Persistir datos en PostgreSQL con ACID | PostgreSQL | < 80ms |
| **AuditTrailManager** | Gestionar audit trail inmutable | KIZUSHI | < 200ms |
| **EventPublisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms |
| **SealingManager** | Sellar eventos con PQC + LTV en KIZUSHI | KIZUSHI, S3 | < 500ms |
| **CDNManager** | Gestionar almacenamiento y invalidación de CDN | CDN, FallbackManager | < 500ms |
| **S3Manager** | Gestionar almacenamiento en S3 WORM | S3, FallbackManager | < 2000ms |
| **NotificationService** | Gestionar notificaciones a stakeholders | NOTIFY, SENASA, Stud Books | < 500ms |
| **UMA15Integration** | Integrar con UMA-15 para perfil integral | UMA-15 | < 500ms |
| **UMA16Integration** | Integrar con UMA-16 para control de visibilidad | UMA-16 | < 500ms |
| **VersioningManager** | Gestionar versionado de fotos | PersistenceManager, AuditTrailManager | < 2000ms |
| **DeletionManager** | Gestionar eliminación segura con cuarentena | CDNManager, S3Manager, PersistenceManager | < 1000ms |
| **FallbackManager** | Gestionar fallbacks graceful | JobSchedulerService, S3Manager, CDNManager | < 100ms |
| **StatisticsCalculator** | Calcular estadísticas de gestión multimedia | — | < 500ms |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **Foto** | Aggregate Root | Controlar todas las operaciones de gestión multimedia | 18 invariantes |
| **FotoVersion** | Entity | Representar una versión histórica de una foto | 4 invariantes |
| **FotoMiniatura** | Entity | Representar una miniatura generada de una foto | 4 invariantes |
| **FotoTag** | Entity | Representar una etiqueta asociada a una foto | 3 invariantes |
| **ConsentimientoGeolocalizacion** | Entity | Representar el consentimiento explícito para almacenar GPS | 7 invariantes |
| **FotoEliminada** | Entity | Representar una foto eliminada en cuarentena | 4 invariantes |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del FotoCoordinator

```mermaid
%%{init: {'theme': 'dark'}}%%
classDiagram
    class FotoCoordinatorService {
        -fotoRepo: FotoRepository
        -consentRepo: ConsentimientoRepository
        -authVal: AuthenticationValidator
        -authzVal: AuthorizationValidator
        -fileVal: FileValidator
        -metaVal: MetadataValidator
        -sizeVal: SizeValidator
        -checkCalc: ChecksumCalculator
        -exifExt: EXIFExtractor
        -metaSan: MetadataSanitizer
        -photoEnc: PhotoEncryptor
        -gpsEnc: GPSEncryptor
        -consVal: ConsentValidator
        -thumbGen: ThumbnailGenerator
        -hashCalc: HashCalculator
        -dupDet: DuplicateDetector
        -photoAssoc: PhotoAssociator
        -visApp: VisibilityApplier
        -persistMgr: PersistenceManager
        -auditMgr: AuditTrailManager
        -eventPub: EventPublisher
        -sealMgr: SealingManager
        -cdnMgr: CDNManager
        -s3Mgr: S3Manager
        -notifSvc: NotificationService
        -uma15Int: UMA15Integration
        -uma16Int: UMA16Integration
        -verMgr: VersioningManager
        -delMgr: DeletionManager
        -fallbackMgr: FallbackManager
        -statsCalc: StatisticsCalculator
        -uow: UnitOfWork
        +subirFoto(command, actor) Promise~Result~
        +consultarFoto(fotoId, actor) Promise~Result~
        +listarFotos(equinoId, filtros, actor) Promise~Result~
        +cambiarVisibilidad(fotoId, visibilidad, actor) Promise~Result~
        +eliminarFoto(fotoId, actor) Promise~Result~
        +versionarFoto(fotoId, nuevaFoto, actor) Promise~Result~
        +agregarTag(fotoId, etiqueta, actor) Promise~Result~
        +ordenarFotos(equinoId, orden, actor) Promise~Result~
        +consultarAuditTrail(fotoId, actor) Promise~Result~
        +subirFotosMasivo(archivos, equinoId, actor) Promise~Result~
    }

    class Foto {
        -id: UUID
        -equinoId: UUID
        -archivo: ArchivoFoto
        -metadata: MetadataEXIF
        -ubicacion: UbicacionGPS
        -hashPerceptual: HashPerceptual
        -checksum: ChecksumFoto
        -visibilidad: VisibilidadFoto
        -estado: EstadoFotoEnum
        -tenantId: UUID
        -version: integer
        -versiones: FotoVersion[]
        -miniaturas: FotoMiniatura[]
        -tags: FotoTag[]
        -consentimiento: ConsentimientoGeolocalizacion
        -domainEvents: DomainEvent[]
        +load(id, repo) Promise~Result~
        +subirFoto(archivo) Result~void~
        +cambiarVisibilidad(visibilidad) Result~void~
        +versionar(nuevaFoto) Result~void~
        +eliminar() Result~void~
        +agregarTag(etiqueta) Result~void~
        +getEvents() DomainEvent[]
        +clearEvents() void
    }

    class FotoVersion {
        -id: UUID
        -fotoId: UUID
        -numeroVersion: integer
        -archivo: ArchivoFoto
        -checksum: ChecksumFoto
        -metadata: MetadataEXIF
        -fechaVersion: DateTime
        -tenantId: UUID
        +crear(fotoId, numero, archivo) Result~FotoVersion~
        +restaurar() Result~void~
    }

    class ArchivoFoto {
        -nombre: string
        -formato: FormatoFotoEnum
        -tamano: integer
        -ancho: integer
        -alto: integer
        -checksum: string
        -fechaSubida: DateTime
        -cifrado: boolean
        +crear(nombre, formato, tamano, ancho, alto, checksum) Result~ArchivoFoto~
        +validar() boolean
        +esCifrado() boolean
    }

    class MetadataEXIF {
        -camaraMarca: string
        -camaraModelo: string
        -fechaToma: DateTime
        -autor: string
        -sanitizada: boolean
        +crear(camaraMarca, camaraModelo, fechaToma, autor) Result~MetadataEXIF~
        +sanitizar() Result~MetadataEXIF~
        +tieneGPS() boolean
    }

    class UbicacionGPS {
        -latitud: decimal
        -longitud: decimal
        -precision: decimal
        -cifrado: boolean
        +crear(latitud, longitud, precision) Result~UbicacionGPS~
        +validar() boolean
        +esCifrado() boolean
    }

    class HashPerceptual {
        -valor: string
        -algoritmo: string
        +crear(valor, algoritmo) Result~HashPerceptual~
        +comparar(otro) decimal
        +esSimilar(otro, umbral) boolean
    }

    class VisibilidadFoto {
        -tipo: VisibilidadFotoEnum
        -rolesPermitidos: string[]
        +crear(tipo) Result~VisibilidadFoto~
        +esPublica() boolean
        +esPrivada() boolean
        +esRestringida() boolean
    }

    class FotoSubida {
        +fotoId: UUID
        +equinoId: UUID
        +archivo: ArchivoFoto
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    class FotoEliminadaEvent {
        +fotoId: UUID
        +fechaEliminacion: DateTime
        +fechaEliminacionDefinitiva: DateTime
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    class VisibilidadCambiada {
        +fotoId: UUID
        +visibilidadAnterior: VisibilidadFoto
        +visibilidadNueva: VisibilidadFoto
        +timestamp: DateTime
        +toCloudEvent() CloudEvent
    }

    FotoCoordinatorService --> Foto : loads/updates
    FotoCoordinatorService --> FotoVersion : creates
    Foto --> FotoVersion : has 0..*
    Foto --> ArchivoFoto : has
    Foto --> MetadataEXIF : has
    Foto --> UbicacionGPS : has 0..1
    Foto --> HashPerceptual : has
    Foto --> VisibilidadFoto : has
    Foto --> FotoSubida : emits
    Foto --> FotoEliminadaEvent : emits
    Foto --> VisibilidadCambiada : emits
```

### 7.2. Estructura de Código

```
src/
├── domain/
│   ├── entities/
│   │   ├── foto.entity.ts
│   │   ├── foto-version.entity.ts
│   │   ├── foto-miniatura.entity.ts
│   │   ├── foto-tag.entity.ts
│   │   ├── consentimiento-geolocalizacion.entity.ts
│   │   └── foto-eliminada.entity.ts
│   ├── value-objects/
│   │   ├── archivo-foto.vo.ts
│   │   ├── formato-foto.vo.ts
│   │   ├── metadata-exif.vo.ts
│   │   ├── ubicacion-gps.vo.ts
│   │   ├── hash-perceptual.vo.ts
│   │   ├── visibilidad-foto.vo.ts
│   │   ├── dimensiones-foto.vo.ts
│   │   ├── checksum-foto.vo.ts
│   │   ├── miniatura-config.vo.ts
│   │   ├── etiqueta.vo.ts
│   │   └── audit-entry.vo.ts
│   ├── events/
│   │   ├── foto-subida.event.ts
│   │   ├── foto-eliminada.event.ts
│   │   ├── visibilidad-cambiada.event.ts
│   │   ├── foto-versionada.event.ts
│   │   ├── duplicada-detectada.event.ts
│   │   └── geolocalizacion-consentida.event.ts
│   ├── ports/
│   │   ├── foto-repository.port.ts
│   │   └── consentimiento-repository.port.ts
│   └── base/
│       ├── aggregate-root.ts
│       ├── entity.ts
│       ├── value-object.ts
│       ├── domain-event.ts
│       └── result.ts
├── application/
│   ├── services/
│   │   ├── foto-coordinator.service.ts
│   │   ├── authentication-validator.service.ts
│   │   ├── authorization-validator.service.ts
│   │   ├── file-validator.service.ts
│   │   ├── metadata-validator.service.ts
│   │   ├── size-validator.service.ts
│   │   ├── checksum-calculator.service.ts
│   │   ├── exif-extractor.service.ts
│   │   ├── metadata-sanitizer.service.ts
│   │   ├── photo-encryptor.service.ts
│   │   ├── gps-encryptor.service.ts
│   │   ├── consent-validator.service.ts
│   │   ├── thumbnail-generator.service.ts
│   │   ├── hash-calculator.service.ts
│   │   ├── duplicate-detector.service.ts
│   │   ├── photo-associator.service.ts
│   │   ├── visibility-applier.service.ts
│   │   ├── persistence-manager.service.ts
│   │   ├── audit-trail-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   ├── sealing-manager.service.ts
│   │   ├── cdn-manager.service.ts
│   │   ├── s3-manager.service.ts
│   │   ├── notification-service.service.ts
│   │   ├── uma15-integration.service.ts
│   │   ├── uma16-integration.service.ts
│   │   ├── versioning-manager.service.ts
│   │   ├── deletion-manager.service.ts
│   │   ├── fallback-manager.service.ts
│   │   └── statistics-calculator.service.ts
│   ├── dtos/
│   │   ├── subir-foto.command.ts
│   │   ├── cambiar-visibilidad.command.ts
│   │   ├── versionar-foto.command.ts
│   │   ├── foto-response.dto.ts
│   │   ├── foto-list-response.dto.ts
│   │   └── audit-trail-response.dto.ts
│   ├── factories/
│   │   ├── foto-factory.ts
│   │   └── consentimiento-factory.ts
│   └── specifications/
│       ├── foto-valida.specification.ts
│       ├── metadata-sanitizada.specification.ts
│       └── visibilidad-aplicable.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   ├── postgresql-foto.repository.ts
│   │   └── postgresql-consentimiento.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   ├── adapters/
│   │   ├── senasa-regulatory.adapter.ts
│   │   ├── studbook-regulatory.adapter.ts
│   │   ├── uma03-integration.adapter.ts
│   │   ├── uma04-integration.adapter.ts
│   │   ├── uma05-integration.adapter.ts
│   │   └── kizushi-sealing.manager.ts
│   ├── clients/
│   │   ├── stud-book.client.ts
│   │   ├── senasa.client.ts
│   │   ├── uma03.client.ts
│   │   ├── uma04.client.ts
│   │   └── uma05.client.ts
│   ├── parsers/
│   │   ├── jpeg-parser.ts
│   │   ├── png-parser.ts
│   │   ├── heic-parser.ts
│   │   ├── webp-parser.ts
│   │   └── tiff-parser.ts
│   ├── generators/
│   │   ├── thumbnail-generator.ts
│   │   └── hash-perceptual-generator.ts
│   ├── encryptors/
│   │   ├── photo-encryptor.ts
│   │   └── gps-encryptor.ts
│   └── sandboxes/
│       └── exif-sandbox.ts
└── interface/
    ├── controllers/
    │   └── foto.controller.ts
    └── adapters/
        └── webform-galeria.adapter.ts
```

---

## 8. Event Storming del UC08

### 8.1. Diagrama de Event Storming

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Commands["Comandos (Azul)"]
        C1["Subir Foto"]
        C2["Cambiar Visibilidad"]
        C3["Versionar Foto"]
        C4["Eliminar Foto"]
        C5["Agregar Tag"]
        C6["Ordenar Fotos"]
        C7["Consultar Progreso"]
        C8["Consultar Audit Trail"]
        C9["Solicitar Consentimiento GPS"]
        C10["Revocar Consentimiento GPS"]
    end

    subgraph Events["Eventos de Dominio (Naranja)"]
        E1["FotoSubida"]
        E2["FotoEliminada"]
        E3["VisibilidadCambiada"]
        E4["FotoVersionada"]
        E5["DuplicadaDetectada"]
        E6["GeolocalizacionConsentida"]
        E7["ConsentimientoOtorgado"]
        E8["ConsentimientoRevocado"]
        E9["MiniaturaGenerada"]
        E10["HashCalculado"]
    end

    subgraph Aggregates["Agregados (Amarillo)"]
        A1["Foto"]
        A2["FotoVersion"]
        A3["FotoMiniatura"]
        A4["FotoTag"]
        A5["ConsentimientoGeolocalizacion"]
        A6["FotoEliminada"]
    end

    subgraph Policies["Politicas (Lila)"]
        P1["Validar Formato"]
        P2["Validar Tamano"]
        P3["Validar Integridad"]
        P4["Cifrar Foto"]
        P5["Cifrar GPS"]
        P6["Sanitizar Metadata"]
        P7["Generar Miniaturas"]
        P8["Calcular Hash"]
        P9["Detectar Duplicadas"]
        P10["Asociar con Equino"]
        P11["Aplicar Visibilidad"]
        P12["Invalidar Cache CDN"]
        P13["Mover a Cuarentena"]
        P14["Notificar UMA-15"]
        P15["Notificar UMA-16"]
    end

    subgraph ReadModels["Read Models (Verde)"]
        R1["Lista de Fotos Activas"]
        R2["Lista de Fotos Eliminadas"]
        R3["Progreso en Tiempo Real"]
        R4["Estadisticas de Gestion"]
        R5["Lista de Duplicadas Detectadas"]
        R6["Lista de Consentimientos"]
        R7["Lista de Versiones"]
        R8["Reporte Estadistico"]
        R9["Audit Trail Completo"]
        R10["Mapa de Fotos Geolocalizadas"]
    end

    subgraph ExternalSystems["Sistemas Externos (Rosa)"]
        X1["Sistemas Legacy"]
        X2["SENASA API"]
        X3["Stud Book APIs"]
        X4["UMA-15"]
        X5["UMA-16"]
        X6["KIZUSHI"]
    end

    subgraph Hotspots["Hotspots (Rojo)"]
        H1["Que pasa si archivo legacy es muy grande?"]
        H2["Como garantizar proteccion de fotos?"]
        H3["Como manejar rollback de millones de fotos?"]
        H4["Como asegurar integridad de mapeo configurable?"]
        H5["Como gestionar reintentos de jobs?"]
        H6["Como validar scripts custom de forma segura?"]
        H7["Como detectar duplicadas en bulk eficientemente?"]
        H8["Como asignar IDs unicos en bulk?"]
    end

    C1 --> A1
    C2 --> A1
    C3 --> A2
    C4 --> A6
    C5 --> A4
    C6 --> A1
    C7 --> R3
    C8 --> R9
    C9 --> A5
    C10 --> A5

    A1 --> E1
    A1 --> E2
    A1 --> E3
    A1 --> E4
    A1 --> E5
    A1 --> E6
    A2 --> E4
    A5 --> E7
    A5 --> E8
    A3 --> E9
    A1 --> E10

    E1 --> P1
    E1 --> P2
    E1 --> P3
    E1 --> P4
    E1 --> P7
    E1 --> P8
    E1 --> P9
    E1 --> P10
    E1 --> P11
    E1 --> P14
    E1 --> P15
    E2 --> P12
    E2 --> P13
    E3 --> P12
    E6 --> P5

    E1 --> R1
    E1 --> R3
    E1 --> R4
    E2 --> R2
    E5 --> R5
    E7 --> R6
    E4 --> R7
    E1 --> R8
    E1 --> R9
    E6 --> R10

    P1 --> X1
    P14 --> X4
    P15 --> X5
    P4 --> X6
    P11 --> X2
    P11 --> X3

    classDef command fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef event fill:#E8A838,stroke:#B27A1E,color:#fff
    classDef aggregate fill:#F5D547,stroke:#B29A1E,color:#000
    classDef policy fill:#B25BB2,stroke:#7A3D7A,color:#fff
    classDef readmodel fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef external fill:#B25B68,stroke:#7A3D45,color:#fff
    classDef hotspot fill:#D94A4A,stroke:#A03030,color:#fff

    class C1,C2,C3,C4,C5,C6,C7,C8,C9,C10 command
    class E1,E2,E3,E4,E5,E6,E7,E8,E9,E10 event
    class A1,A2,A3,A4,A5,A6 aggregate
    class P1,P2,P3,P4,P5,P6,P7,P8,P9,P10,P11,P12,P13,P14,P15 policy
    class R1,R2,R3,R4,R5,R6,R7,R8,R9,R10 readmodel
    class X1,X2,X3,X4,X5,X6 external
    class H1,H2,H3,H4,H5,H6,H7,H8 hotspot
```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **FotoSubida** | Foto | Subir Foto | KIZUSHI, NOTIFY, UMA-15, UMA-16 |
| **FotoEliminada** | Foto | Eliminar Foto | KIZUSHI, NOTIFY, UMA-15, UMA-16, CDN |
| **VisibilidadCambiada** | Foto | Cambiar Visibilidad | KIZUSHI, UMA-16, CDN |
| **FotoVersionada** | Foto | Versionar Foto | KIZUSHI, UMA-15 |
| **DuplicadaDetectada** | Foto | Subir Foto | KIZUSHI, NOTIFY |
| **GeolocalizacionConsentida** | Foto | Solicitar Consentimiento GPS | KIZUSHI |
| **ConsentimientoOtorgado** | ConsentimientoGeolocalizacion | Solicitar Consentimiento GPS | KIZUSHI |
| **ConsentimientoRevocado** | ConsentimientoGeolocalizacion | Revocar Consentimiento GPS | KIZUSHI |
| **MiniaturaGenerada** | FotoMiniatura | Subir Foto | KIZUSHI, CDN |
| **HashCalculado** | Foto | Subir Foto | KIZUSHI |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **Hot1: Archivo legacy muy grande** | Archivos legacy pueden ser muy grandes (hasta 50MB) | Streaming + chunking + batch processing |
| **Hot2: Protección de fotos** | Fotos contienen información sensible (GDPR Art. 25) | Cifrado AES-256-GCM + audit trail específico |
| **Hot3: Rollback de millones de fotos** | Rollback de millones de fotos requiere transacción ACID | Unit of Work pattern + savepoints |
| **Hot4: Integridad de mapeo configurable** | Mapeo configurable debe validarse exhaustivamente | Validación en sandbox + preview |
| **Hot5: Gestión de reintentos** | Gestión de reintentos con exponential backoff | Job Scheduler Service + distributed locks |
| **Hot6: Validación de scripts custom** | Validación de scripts custom en sandbox seguro | ScriptValidator + sandbox isolation |
| **Hot7: Detección de duplicadas en bulk** | Detección de duplicadas en bulk con Hash Perceptual Service | Batch processing + fallback a detección local |
| **Hot8: Asignación de IDs en bulk** | Asignación de IDs únicos en bulk con UMA-04 | Batch processing + fallback a asignación local |

---

## 9. User Journey Map

### 9.1. Journey del Coordinador

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Awareness["Fase 1: Awareness"]
        A1["Recibe solicitud de documentacion visual"]
        A2["Identifica fotos a subir"]
    end

    subgraph Consideration["Fase 2: Consideration"]
        C1["Evalua formatos de foto"]
        C2["Configura mapeo de campos"]
        C3["Valida con dry-run"]
    end

    subgraph Decision["Fase 3: Decision"]
        D1["Decide usar HAYATE para gestion"]
    end

    subgraph Action["Fase 4: Action"]
        AC1["Sube fotos"]
        AC2["Configura visibilidad"]
        AC3["Aprueba gestion"]
        AC4["Monitorea progreso"]
    end

    subgraph PostAction["Fase 5: Post-Action"]
        PA1["Recibe confirmacion"]
        PA2["Consulta reporte"]
        PA3["Exporta resultados"]
    end

    A1 --> A2 --> C1 --> C2 --> C3 --> D1 --> AC1 --> AC2 --> AC3 --> AC4 --> PA1 --> PA2 --> PA3

    classDef phase fill:#4A90E2,stroke:#2E5C8A,color:#fff
    class Awareness,Consideration,Decision,Action,PostAction phase
```

**Tabla de Journey del Coordinador:**

| Fase | Actividades | Pensamientos | Emociones | Pain Points | Oportunidades | Touchpoints | Duración |
|------|-------------|--------------|-----------|-------------|---------------|-------------|----------|
| **Awareness** | Recibe solicitud, identifica fotos | "Necesito documentar visualmente a los equinos" | 😊 Motivado | Necesita reunir todas las fotos | Documentación guiada | Email/Documentación | Inmediato |
| **Consideration** | Evalúa formatos, configura mapeo, valida con dry-run | "¿Los formatos son compatibles? ¿El mapeo es correcto?" | 🤔 Pensativo | Formatos heterogéneos, mapeo complejo | Templates de mapeo predefinidos | WebForm | 30-60 minutos |
| **Decision** | Decide usar HAYATE | "Voy a usar HAYATE para gestionar las fotos" | ✅ Decidido | Necesita validar antes de ejecutar | Modo dry-run para validación | WebForm | 1 minuto |
| **Action** | Sube fotos, configura visibilidad, aprueba, monitorea | "¿El sistema procesará correctamente? ¿Habrá errores?" | 😰 Tenso | Archivos grandes, posibles errores | Dashboard de progreso en tiempo real | WebForm | Horas (depende del volumen) |
| **Post-Action** | Recibe confirmación, consulta reporte, exporta | "¡Gestión completada! Reporte disponible" | 😊 Satisfecho | Necesita saber estado final | Reporte estadístico exportable | Email/Dashboard | Inmediato |

### 9.2. Journey del Veterinario

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Awareness["Fase 1: Awareness"]
        A1["Recibe solicitud de documentacion clinica"]
        A2["Identifica fotos clinicas a subir"]
    end

    subgraph Consideration["Fase 2: Consideration"]
        C1["Evalua formatos de foto"]
        C2["Configura metadata clinica"]
        C3["Valida con dry-run"]
    end

    subgraph Decision["Fase 3: Decision"]
        D1["Decide usar HAYATE para gestion"]
    end

    subgraph Action["Fase 4: Action"]
        AC1["Sube fotos clinicas"]
        AC2["Configura visibilidad restringida"]
        AC3["Etiqueta con metadata clinica"]
        AC4["Monitorea progreso"]
    end

    subgraph PostAction["Fase 5: Post-Action"]
        PA1["Recibe confirmacion"]
        PA2["Consulta reporte clinico"]
        PA3["Exporta resultados"]
    end

    A1 --> A2 --> C1 --> C2 --> C3 --> D1 --> AC1 --> AC2 --> AC3 --> AC4 --> PA1 --> PA2 --> PA3

    classDef phase fill:#68B25B,stroke:#3D7A35,color:#fff
    class Awareness,Consideration,Decision,Action,PostPostAction phase
```

### 9.3. Journey del Propietario

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Awareness["Fase 1: Awareness"]
        A1["Recibe notificacion de solicitud de fotos"]
        A2["Identifica fotos personales a subir"]
    end

    subgraph Consideration["Fase 2: Consideration"]
        C1["Evalua privacidad de fotos"]
        C2["Decide nivel de visibilidad"]
        C3["Otorga consentimiento GPS"]
    end

    subgraph Decision["Fase 3: Decision"]
        D1["Decide usar HAYATE para gestion"]
    end

    subgraph Action["Fase 4: Action"]
        AC1["Sube fotos personales"]
        AC2["Configura visibilidad privada"]
        AC3["Aprueba gestion"]
    end

    subgraph PostAction["Fase 5: Post-Action"]
        PA1["Recibe confirmacion"]
        PA2["Consulta fotos subidas"]
        PA3["Gestiona visibilidad"]
    end

    A1 --> A2 --> C1 --> C2 --> C3 --> D1 --> AC1 --> AC2 --> AC3 --> PA1 --> PA2 --> PA3

    classDef phase fill:#E8A838,stroke:#B27A1E,color:#fff
    class Awareness,Consideration,Decision,Action,PostAction phase
```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Gestión Completa de Foto con Validación de Stud Book

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor1["Coordinador"] --> Act1["Inicia proceso de gestion de foto"]
    Act1 --> System["HAYATE System"]
    System --> Act2["Valida autenticacion y permisos"]
    Act2 --> Actor2["Coordinador"]
    Actor2 --> Act3["Sube foto desde dispositivo"]
    Act3 --> System
    System --> Act4["Valida formato y tamano"]
    Act4 --> System
    System --> Act5["Parsea foto y extrae metadata EXIF"]
    Act5 --> System
    System --> Act6["Sanitiza metadata sensible"]
    Act6 --> System
    System --> Act7["Cifra foto con AES-256-GCM"]
    Act7 --> System
    System --> Act8["Almacena en S3 WORM"]
    Act8 --> System
    System --> Act9["Genera miniaturas"]
    Act9 --> System
    System --> Act10["Almacena miniaturas en CDN"]
    Act10 --> System
    System --> Act11["Calcula hash perceptual"]
    Act11 --> System
    System --> Act12["Detecta duplicadas"]
    Act12 --> System
    System --> Act13["Asocia foto con equino"]
    Act13 --> System
    System --> Act14["Aplica visibilidad por defecto"]
    Act14 --> System
    System --> Act15["Persiste en BD"]
    Act15 --> System
    System --> Act16["Crea audit entry"]
    Act16 --> System
    System --> Act17["Sella con PQC + LTV"]
    Act17 --> System
    System --> Act18["Emite eventos"]
    Act18 --> System
    System --> Act19["Notifica a stakeholders"]
    Act19 --> Actor3["Coordinador"]
    Actor3 --> Act20["Recibe confirmacion"]

    classDef actor fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef activity fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef system fill:#B2945B,stroke:#7A653D,color:#fff

    class Actor1,Actor2,Actor3 actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9,Act10,Act11,Act12,Act13,Act14,Act15,Act16,Act17,Act18,Act19,Act20 activity
    class System system
```

**Narrativa:**
1. Coordinador inicia proceso de gestión de foto
2. HAYATE valida autenticación y permisos
3. Coordinador sube foto desde dispositivo
4. HAYATE valida formato y tamaño
5. HAYATE parsea foto y extrae metadata EXIF
6. HAYATE sanitiza metadata sensible
7. HAYATE cifra foto con AES-256-GCM
8. HAYATE almacena en S3 WORM
9. HAYATE genera miniaturas
10. HAYATE almacena miniaturas en CDN
11. HAYATE calcula hash perceptual
12. HAYATE detecta duplicadas
13. HAYATE asocia foto con equino
14. HAYATE aplica visibilidad por defecto
15. HAYATE persiste en BD
16. HAYATE crea audit entry
17. HAYATE sella con PQC + LTV
18. HAYATE emite eventos
19. HAYATE notifica a stakeholders
20. Coordinador recibe confirmación

### 10.2. Historia 2: Fallback a Asignación Local cuando UMA-04 no está Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    System1["HAYATE System"] --> Act1["Solicita asignacion de IDs a UMA-04"]
    Act1 --> System2["UMA-04"]
    System2 --> Act2["No responde"]
    Act2 --> System1
    System1 --> Act3["Detecta que UMA-04 no esta disponible"]
    Act3 --> System1
    System1 --> Act4["Activa fallback a asignacion local"]
    Act4 --> System1
    System1 --> Act5["Asigna IDs localmente"]
    Act5 --> System1
    System1 --> Act6["Marca para sincronizacion posterior"]
    Act6 --> System1
    System1 --> Act7["Crea job de sincronizacion diferida"]
    Act7 --> System1
    System1 --> Act8["Notifica al Coordinador"]
    Act8 --> Actor["Coordinador"]
    Actor --> Act9["Recibe notificacion"]

    classDef system fill:#B2945B,stroke:#7A653D,color:#fff
    classDef activity fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef actor fill:#4A90E2,stroke:#2E5C8A,color:#fff

    class System1,System2 system
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9 activity
    class Actor actor
```

### 10.3. Historia 3: Rollback Completo cuando BD Falla

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    System1["HAYATE System"] --> Act1["Procesa lote de fotos"]
    Act1 --> System1
    System1 --> Act2["Intenta persistir en PostgreSQL"]
    Act2 --> System2["PostgreSQL"]
    System2 --> Act3["Falla"]
    Act3 --> System1
    System1 --> Act4["Detecta error critico"]
    Act4 --> System1
    System1 --> Act5["Ejecuta rollback completo"]
    Act5 --> System1
    System1 --> Act6["Revierte todos los cambios"]
    Act6 --> System1
    System1 --> Act7["Retorna HTTP 500"]
    Act7 --> Actor1["Administrador"]
    Actor1 --> Act8["Recibe error"]
    Actor1 --> Act9["Revisa logs"]
    Act9 --> System1
    System1 --> Act10["Loguea error en KIZUSHI"]
    Act10 --> System1
    System1 --> Act11["Sistema queda en estado original"]

    classDef system fill:#B2945B,stroke:#7A653D,color:#fff
    classDef activity fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef actor fill:#4A90E2,stroke:#2E5C8A,color:#fff

    class System1,System2 system
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9,Act10,Act11 activity
    class Actor1 actor
```

### 10.4. Historia 4: Transformación Custom con Script en Sandbox

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor["Coordinador"] --> Act1["Configura script custom de transformacion"]
    Act1 --> System1["HAYATE System"]
    System1 --> Act2["Valida script en sandbox seguro"]
    Act2 --> System1
    System1 --> Act3["Script es valido"]
    Act3 --> System1
    System1 --> Act4["Aplica transformacion custom durante procesamiento"]
    Act4 --> System1
    System1 --> Act5["Ejecuta script por cada lote"]
    Act5 --> System1
    System1 --> Act6["Valida resultados de transformacion"]
    Act6 --> System1
    System1 --> Act7["Continua con flujo normal"]

    classDef actor fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef activity fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef system fill:#B2945B,stroke:#7A653D,color:#fff

    class Actor actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7 activity
    class System1 system
```

### 10.5. Historia 5: Notificación Diferida cuando SENASA no está Disponible

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    System1["HAYATE System"] --> Act1["Intenta notificar a SENASA"]
    Act1 --> System2["SENASA API"]
    System2 --> Act2["No responde"]
    Act2 --> System1
    System1 --> Act3["Detecta que SENASA no esta disponible"]
    Act3 --> System1
    System1 --> Act4["Activa fallback a notificacion diferida"]
    Act4 --> System1
    System1 --> Act5["Crea job de notificacion diferida"]
    Act5 --> System1
    System1 --> Act6["Bufferiza notificacion en cola persistente"]
    Act6 --> System1
    System1 --> Act7["Programa reintentos"]
    Act7 --> System1
    System1 --> Act8["Loguea fallo"]
    Act8 --> System1
    System1 --> Act9["Continua con flujo normal"]

    classDef system fill:#B2945B,stroke:#7A653D,color:#fff
    classDef activity fill:#68B25B,stroke:#3D7A35,color:#fff

    class System1,System2 system
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9 activity
```

### 10.6. Historia 6: Integración Bidireccional con UMA-15 y UMA-16

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    Actor["Coordinador"] --> Act1["Solicita gestion de foto"]
    Act1 --> System1["HAYATE System"]
    System1 --> Act2["Solicita actualizacion de perfil a UMA-15"]
    Act2 --> System2["UMA-15"]
    System2 --> Act3["Actualiza perfil integral"]
    Act3 --> System1
    System1 --> Act4["Solicita aplicacion de visibilidad a UMA-16"]
    Act4 --> System3["UMA-16"]
    System3 --> Act5["Aplica politicas de visibilidad"]
    Act5 --> System1
    System1 --> Act6["Emite eventos de dominio"]
    Act6 --> System1
    System1 --> Act7["UMA-15 consume eventos"]
    Act7 --> System2
    System1 --> Act8["UMA-16 consume eventos"]
    Act8 --> System3
    System1 --> Act9["Retorna confirmacion"]
    Act9 --> Actor

    classDef actor fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef activity fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef system fill:#B2945B,stroke:#7A653D,color:#fff

    class Actor actor
    class Act1,Act2,Act3,Act4,Act5,Act6,Act7,Act8,Act9 activity
    class System1,System2,System3 system
```

---

## 11. Example Mapping

### 11.1. Regla: Formato de Foto Soportado

**Regla:** El sistema debe aceptar fotos en formatos JPEG, PNG, HEIC, WebP y TIFF.

| Ejemplo | Formato | Resultado |
|---------|---------|-----------|
| **Válido** | JPEG | ✅ Aceptado |
| **Válido** | PNG | ✅ Aceptado |
| **Válido** | HEIC | ✅ Aceptado |
| **Válido** | WebP | ✅ Aceptado |
| **Válido** | TIFF | ✅ Aceptado |
| **Inválido** | BMP | ❌ Rechazado: "Formato no soportado" |
| **Inválido** | GIF | ❌ Rechazado: "Formato no soportado" |
| **Inválido** | SVG | ❌ Rechazado: "Formato no soportado" |

**Preguntas abiertas:**
- ¿Qué pasa si el formato legacy no está documentado? → Ingeniería inversa + parser custom
- ¿Se puede agregar soporte para nuevos formatos? → Sí, con Strategy pattern

---

### 11.2. Regla: Tamaño Máximo de Foto

**Regla:** El tamaño máximo de foto es 50MB.

| Ejemplo | Tamaño | Resultado |
|---------|--------|-----------|
| **Válido** | 1MB | ✅ Aceptado |
| **Válido** | 10MB | ✅ Aceptado |
| **Válido** | 50MB | ✅ Aceptado (límite) |
| **Inválido** | 50.1MB | ❌ Rechazado: "Tamaño excede el límite de 50MB" |
| **Inválido** | 100MB | ❌ Rechazado: "Tamaño excede el límite de 50MB" |

**Preguntas abiertas:**
- ¿Qué pasa si la foto es muy grande? → Streaming + chunking + batch processing
- ¿Se puede aumentar el límite? → Sí, con configuración

---

### 11.3. Regla: Metadata EXIF Sanitizada

**Regla:** La metadata EXIF debe sanitizarse antes de almacenamiento para proteger privacidad.

| Ejemplo | Metadata | Resultado |
|---------|----------|-----------|
| **Válido** | Metadata sin GPS | ✅ Aceptada |
| **Válido** | Metadata con GPS + consentimiento | ✅ Aceptada con GPS cifrado |
| **Inválido** | Metadata con GPS sin consentimiento | ❌ GPS eliminado automáticamente |
| **Inválido** | Metadata con datos sensibles | ❌ Datos sensibles eliminados |

**Preguntas abiertas:**
- ¿Quién mantiene las reglas de sanitización? → Domain Expert + Data Architect
- ¿Se puede actualizar la sanitización? → Sí, con versionado

---

### 11.4. Regla: Detección de Duplicadas en Bulk

**Regla:** La detección de duplicadas debe ejecutarse sobre miles de fotos simultáneamente.

| Ejemplo | Duplicadas | Resultado |
|---------|-----------|-----------|
| **Válido** | 0 duplicadas | ✅ Continuar |
| **Válido** | 10 duplicadas (0.1%) | ✅ Continuar con resolución |
| **Válido** | 500 duplicadas (5%) | ✅ Pausar + resolución manual |
| **Inválido** | 5000 duplicadas (50%) | ❌ Pausar + intervención manual |
| **Inválido** | 6000 duplicadas (60%) | ❌ Pausar + intervención manual |

**Preguntas abiertas:**
- ¿Qué pasa si Hash Perceptual Service no está disponible? → Fallback a detección local
- ¿Cuánto tiempo tarda la detección en bulk? → < 500ms por foto

---

### 11.5. Regla: Procesamiento Asíncrono con Jobs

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

### 11.6. Regla: Rollback Transaccional Completo

**Regla:** El rollback debe revertir todos los cambios en caso de error crítico.

| Ejemplo | Rollback | Resultado |
|---------|----------|-----------|
| **Válido** | Rollback de fotos subidas | ✅ Revertido |
| **Válido** | Rollback de miniaturas | ✅ Revertido |
| **Válido** | Rollback de versiones | ✅ Revertido |
| **Válido** | Rollback de foto | ✅ Revertido |
| **Inválido** | Rollback parcial | ❌ Rechazado: "Rollback debe ser completo" |
| **Inválido** | Rollback falla | ❌ Alertar a SRE |

**Preguntas abstractas:**
- ¿Qué pasa si el rollback falla? → Alertar a SRE + intervención manual
- ¿Cuánto tiempo tarda el rollback? → < 5000ms

---

### 11.7. Regla: Modo Dry-Run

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

### 11.8. Regla: Transformación Custom con Scripts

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

### 11.9. Regla: Protección Especial de Fotos (GDPR Art. 25)

**Regla:** Las fotos deben protegerse con cifrado AES-256-GCM y audit trail específico.

| Ejemplo | Protección | Resultado |
|---------|-----------|-----------|
| **Válido** | Fotos cifradas con AES-256-GCM | ✅ Protegidas |
| **Válido** | Audit trail específico | ✅ Trazabilidad completa |
| **Inválido** | Fotos en texto plano | ❌ Violación GDPR Art. 25 |
| **Inválido** | Audit trail incompleto | ❌ Violación GDPR Art. 25 |

**Preguntas abstractas:**
- ¿Quién tiene acceso a las claves de cifrado? → Solo sistemas autorizados
- ¿Cómo se maneja la rotación de claves? → KMS + HSM

---

### 11.10. Regla: Versionado de Fotos con Preservación de Historial

**Regla:** El versionado debe preservar el historial completo de cambios.

| Ejemplo | Versionado | Resultado |
|---------|-----------|-----------|
| **Válido** | Versión anterior preservada | ✅ Historial completo |
| **Válido** | Snapshot de versión | ✅ Restauración posible |
| **Inválido** | Versión anterior eliminada | ❌ Rechazado: "Historial debe preservarse" |
| **Inválido** | Sin snapshot | ❌ Rechazado: "Snapshot obligatorio" |

**Preguntas abstractas:**
- ¿Cuántas versiones se preservan? → Todas (ilimitado)
- ¿Se pueden restaurar versiones anteriores? → Sí, con permisos adecuados

---

## 12. Impact Mapping

### 12.1. Impact Map del UC08

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Why["Objetivo de Negocio"]
        Goal["Gestionar fotos de equinos<br/>con integridad, trazabilidad<br/>y compliance regulatorio"]
    end

    subgraph Who["Actores"]
        DMS["Coordinadores"]
        Vet["Veterinarios"]
        Owner["Propietarios"]
        SENASA["SENASA<br/>(regulador)"]
        StudBook["Stud Books<br/>(regulador)"]
        Auditor["Auditores<br/>(compliance)"]
    end

    subgraph How["Impactos en Comportamiento"]
        H1["Subir fotos"]
        H2["Configurar visibilidad"]
        H3["Validar datos transformados"]
        H4["Detectar duplicadas en bulk"]
        H5["Resolver duplicadas manualmente"]
        H6["Versionar fotos"]
        H7["Procesar asincronamente"]
        H8["Monitorear progreso en tiempo real"]
        H9["Ejecutar rollback si es necesario"]
        H10["Notificar a organismos regulatorios"]
        H11["Generar reportes estadisticos"]
        H12["Proteger fotos (GDPR Art. 25)"]
    end

    subgraph What["Entregables"]
        UC08["UC08: Gestion Multimedia"]
        Coord["FotoCoordinator"]
        FileVal["FileValidator"]
        MetaVal["MetadataValidator"]
        PhotoEnc["PhotoEncryptor"]
        GPSEnc["GPSEncryptor"]
        ThumbGen["ThumbnailGenerator"]
        HashCalc["HashCalculator"]
        DupDet["DuplicateDetector"]
        VerMgr["VersioningManager"]
        DelMgr["DeletionManager"]
        FallbackMgr["FallbackManager"]
        PhotoEnc2["PhotoEncryption"]
    end

    Goal --> DMS
    Goal --> Vet
    Goal --> Owner
    Goal --> SENASA
    Goal --> StudBook
    Goal --> Auditor

    DMS --> H1
    DMS --> H2
    DMS --> H5
    Vet --> H1
    Vet --> H3
    Owner --> H1
    Owner --> H12
    SENASA --> H10
    StudBook --> H10
    Auditor --> H11
    Auditor --> H12

    H1 --> UC08
    H2 --> UC08
    H3 --> UC08
    H4 --> UC08
    H5 --> UC08
    H6 --> UC08
    H7 --> UC08
    H8 --> UC08
    H9 --> UC08
    H10 --> UC08
    H11 --> UC08
    H12 --> UC08

    UC08 --> Coord
    UC08 --> FileVal
    UC08 --> MetaVal
    UC08 --> PhotoEnc
    UC08 --> GPSEnc
    UC08 --> ThumbGen
    UC08 --> HashCalc
    UC08 --> DupDet
    UC08 --> VerMgr
    UC08 --> DelMgr
    UC08 --> FallbackMgr
    UC08 --> PhotoEnc2

    classDef goal fill:#D94A4A,stroke:#A03030,color:#fff
    classDef who fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef how fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef what fill:#B2945B,stroke:#7A653D,color:#fff

    class Goal goal
    class DMS,Vet,Owner,SENASA,StudBook,Auditor who
    class H1,H2,H3,H4,H5,H6,H7,H8,H9,H10,H11,H12 how
    class UC08,Coord,FileVal,MetaVal,PhotoEnc,GPSEnc,ThumbGen,HashCalc,DupDet,VerMgr,DelMgr,FallbackMgr,PhotoEnc2 what
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Gestionar fotos** | Coordinador | Subir fotos | FileValidator, PhotoEncryptor | 100% de fotos gestionadas |
| **Configurar visibilidad** | Coordinador | Configurar visibilidad | VisibilityApplier | 100% de visibilidades configuradas |
| **Validar datos** | Veterinario | Validar datos transformados | MetadataValidator | 100% de datos validados |
| **Detectar duplicadas** | Coordinador | Detectar duplicadas en bulk | DuplicateDetector | 95% de duplicadas detectadas |
| **Resolver duplicadas** | Validador | Resolver duplicadas manualmente | ResolutionAssistant | 100% de duplicadas resueltas |
| **Versionar fotos** | Coordinador | Versionar fotos | VersioningManager | 100% de versiones preservadas |
| **Procesar asíncronamente** | Administrador | Procesar asíncronamente | ThumbnailGenerator, JobSchedulerService | 100% de jobs procesados |
| **Monitorear progreso** | Administrador | Monitorear progreso en tiempo real | ProgressTracker | 100% de progreso visible |
| **Ejecutar rollback** | Administrador | Ejecutar rollback si es necesario | RollbackManager | 100% de rollbacks exitosos |
| **Notificar organismos** | SENASA, Stud Books | Notificar a organismos regulatorios | NotificationService | 100% de notificaciones |
| **Generar reportes** | Auditores | Generar reportes estadísticos | ReportGenerator | 100% de reportes generados |
| **Proteger fotos** | Auditores | Proteger fotos (GDPR Art. 25) | PhotoEncryption | 100% de fotos protegidas |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph External["Entidades Externas"]
        DMS["Coordinador"]
        Admin["Administrador"]
        Validator["Validador"]
        SENASA["SENASA"]
        StudBook["Stud Book"]
        UMA03["UMA-03"]
        UMA04["UMA-04"]
        UMA05["UMA-05"]
        Legacy["Sistemas Legacy"]
    end

    subgraph HAYATE["HAYATE<br/>UMA + Multimedia Services + Job Services + Checkpoint Services"]
        Process["Proceso de Gestion Multimedia"]
    end

    DMS -->|"Datos de gestion<br/>Solicitudes de fotos<br/>Solicitudes de rollback"| Process
    Admin -->|"Solicitudes de supervision<br/>Aprobaciones de rollback<br/>Consultas de reportes"| Process
    Validator -->|"Resoluciones de duplicadas<br/>Correcciones de inconsistencias"| Process
    Legacy -->|"Archivos legacy<br/>(multi-formato)"| Process

    Process -->|"Confirmaciones de gestion<br/>Reportes<br/>Notificaciones"| DMS
    Process -->|"Confirmaciones de rollback<br/>Reportes<br/>Audit trail"| Admin
    Process -->|"Confirmaciones de resolucion<br/>Sugerencias"| Validator

    Process -->|"Notificaciones de gestion"| SENASA
    SENASA -->|"Confirmaciones de notificacion"| Process

    Process -->|"Notificaciones de gestion"| StudBook
    StudBook -->|"Confirmaciones de notificacion"| Process

    Process -->|"Solicitudes de regularizacion"| UMA03
    UMA03 -->|"Confirmaciones de regularizacion"| Process

    Process -->|"Solicitudes de asignacion de IDs"| UMA04
    UMA04 -->|"IDs asignados"| Process

    Process -->|"Solicitudes de deteccion de duplicadas"| UMA05
    UMA05 -->|"Resultados de deteccion"| Process

    classDef external fill:#B25B68,stroke:#7A3D45,color:#fff
    classDef process fill:#68B25B,stroke:#3D7A35,color:#fff

    class DMS,Admin,Validator,SENASA,StudBook,UMA03,UMA04,UMA05,Legacy external
    class Process process
```

### 13.2. DFD Level 1 (Detailed)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph External["Entidades Externas"]
        DMS["Coordinador"]
        Admin["Administrador"]
        Validator["Validador"]
        SENASA["SENASA"]
        StudBook["Stud Book"]
        UMA03["UMA-03"]
        UMA04["UMA-04"]
        UMA05["UMA-05"]
        Legacy["Sistemas Legacy"]
    end

    subgraph Processes["Procesos"]
        P1["1.0<br/>Validar Autenticacion"]
        P2["2.0<br/>Validar Permisos"]
        P3["3.0<br/>Validar Foto"]
        P4["4.0<br/>Parsear Foto"]
        P5["5.0<br/>Configurar Mapeo"]
        P6["6.0<br/>Transformar Datos"]
        P7["7.0<br/>Validar Datos"]
        P8["8.0<br/>Detectar Duplicadas"]
        P9["9.0<br/>Resolver Duplicadas"]
        P10["10.0<br/>Asignar IDs"]
        P11["11.0<br/>Procesar Lotes"]
        P12["12.0<br/>Persistir Datos"]
        P13["13.0<br/>Registrar Genealogia"]
        P14["14.0<br/>Marcar Regularizacion"]
        P15["15.0<br/>Emitir Eventos"]
        P16["16.0<br/>Sellar Criptograficamente"]
        P17["17.0<br/>Notificar Stakeholders"]
        P18["18.0<br/>Notificar SENASA"]
        P19["19.0<br/>Notificar Stud Books"]
        P20["20.0<br/>Generar Reporte"]
    end

    subgraph DataStores["Almacenes de Datos"]
        D1[("D1:<br/>PostgreSQL")]
        D2[("D2:<br/>Redis Cache")]
        D3[("D3:<br/>Kafka")]
        D4[("D4:<br/>S3 WORM")]
        D5[("D5:<br/>KIZUSHI")]
    end

    DMS -->|"Token JWT"| P1
    Admin -->|"Token JWT"| P1
    Validator -->|"Token JWT"| P1

    P1 --> D2
    D2 --> P1
    P1 --> P2

    P2 --> P3
    P3 --> Legacy
    Legacy --> P3
    P3 --> P4

    P4 --> P4
    P4 --> P5

    DMS -->|"Configurar mapeo"| P5
    P5 --> P6

    P6 --> P6
    P6 --> P7

    P7 --> P7
    P7 --> P8

    P8 --> UMA05
    UMA05 --> P8

    P8 --> P9
    P9 --> Validator
    Validator --> P9

    P9 --> P10
    P10 --> UMA04
    UMA04 --> P10

    P10 --> P11
    P11 --> P11
    P11 --> P12

    P12 --> D1
    D1 --> P12

    P12 --> P13
    P13 --> UMA03
    UMA03 --> P13

    P13 --> P14
    P14 --> UMA03
    UMA03 --> P14

    P14 --> P15
    P15 --> D3
    D3 --> P15

    P15 --> P16
    P16 --> D5
    D5 --> P16
    P16 --> D4
    D4 --> P16

    P16 --> P17
    P17 --> DMS
    P17 --> Admin
    P17 --> Validator

    P17 --> P18
    P18 --> SENASA
    SENASA --> P18

    P18 --> P19
    P19 --> StudBook
    StudBook --> P19

    P19 --> P20
    P20 --> DMS
    P20 --> Admin

    classDef external fill:#B25B68,stroke:#7A3D45,color:#fff
    classDef process fill:#68B25B,stroke:#3D7A35,color:#fff
    classDef datastore fill:#B2945B,stroke:#7A653D,color:#fff

    class DMS,Admin,Validator,SENASA,StudBook,UMA03,UMA04,UMA05,Legacy external
    class P1,P2,P3,P4,P5,P6,P7,P8,P9,P10,P11,P12,P13,P14,P15,P16,P17,P18,P19,P20 process
    class D1,D2,D3,D4,D5 datastore
```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen | Sensibilidad |
|-------|--------|---------|-------|------------|---------|--------------|
| **F01** | DMS/Admin/Validator | HAYATE | Datos de gestión, solicitudes de fotos | Por gestión | ~1KB | 🟠 Restringido |
| **F02** | HAYATE | SENASA | Notificaciones de gestión | Por foto | ~1KB | 🟠 Restringido |
| **F03** | HAYATE | Stud Book | Notificaciones de gestión | Por foto | ~1KB | 🟢 Público |
| **F04** | HAYATE | UMA-03 | Solicitudes de regularización | Por foto | ~500B | 🟠 Restringido |
| **F05** | HAYATE | UMA-04 | Solicitudes de asignación de IDs | Por foto | ~1KB | 🟠 Restringido |
| **F06** | HAYATE | UMA-05 | Solicitudes de detección de duplicadas | Por foto | ~500B | 🟠 Restringido |
| **F07** | HAYATE | PostgreSQL | Fotos, versiones, miniaturas, tags, consentimientos, eliminadas | Por gestión | ~10KB | 🟠 Restringido |
| **F08** | HAYATE | Kafka | Eventos de dominio | Por gestión | ~3KB | 🟠 Restringido |
| **F09** | HAYATE | KIZUSHI | Sellado de eventos | Por gestión | ~10KB | 🔴 Crítico |
| **F10** | KIZUSHI | S3 WORM | LTV Archive + documentos | Por gestión | ~50KB | 🔴 Crítico |
| **F11** | Sistemas Legacy | HAYATE | Archivos legacy (multi-formato) | Por gestión | ~100MB-50MB | 🔴 Crítico |
| **F12** | HAYATE | Redis | Cache, circuit breakers, locks, checkpoints, secuencias | Por gestión | ~1KB | 🟡 Confidencial |

### 13.4. Consideraciones de Privacidad en Flujos de Datos

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **F01** | Datos del DMS/Admin/Validator | 🟠 Restringido | Encryption in transit, access control |
| **F02** | Datos de gestión | 🟠 Restringido | Hash in logs, minimal disclosure |
| **F03** | Datos de gestión | 🟢 Público | Public data, no special controls |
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
| **C4 Context** | RF-001 a RF-077 | RNF-013 a RNF-034 | 100% |
| **C4 Containers** | RF-001 a RF-077 | RNF-001 a RNF-034 | 100% |
| **C4 Components** | RF-001 a RF-077 | RNF-001 a RNF-068 | 100% |
| **C4 Code** | RF-001 a RF-077 | RNF-047 a RNF-057 | 100% |
| **Event Storming** | RF-001 a RF-077 | RNF-017 a RNF-019, RNF-051 | 100% |
| **User Journey (Coordinador)** | RF-001 a RF-008, RF-018, RF-019, RF-041 a RF-046 | RNF-038 a RNF-049 | 30% |
| **User Journey (Veterinario)** | RF-010 a RF-015, RF-020 | RNF-038 a RNF-049 | 10% |
| **User Journey (Propietario)** | RF-035 a RF-038 | RNF-038 a RNF-049 | 5% |
| **Domain Storytelling** | RF-001 a RF-077 | RNF-001 a RNF-068 | 100% |
| **Example Mapping** | RF-001 a RF-008, RF-016 a RF-021, RF-025 a RF-031, RF-032 a RF-038, RF-039 a RF-046, RF-047 a RF-051, RF-056 a RF-060 | RNF-004, RNF-017 a RNF-019, RNF-036 | 80% |
| **Impact Mapping** | RF-001 a RF-077 | RNF-001 a RNF-068 | 100% |
| **Data Flow** | RF-001 a RF-077 | RNF-030 a RNF-046 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Data Architect | Legal Counsel | Compliance Officer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:--------------:|:-------------:|:------------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ | ⚠️ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ | ⚠️ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ❌ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey (Coordinador)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **User Journey (Veterinario)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ❌ | ⚠️ |
| **User Journey (Propietario)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ |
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
| **C4 Context** | RF-001 a RF-077 | RNF-013 a RNF-034 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-077 | RNF-001 a RNF-034 | — | — | — | — |
| **C4 Components** | RF-001 a RF-077 | RNF-001 a RNF-068 | — | — | — | — |
| **C4 Code** | RF-001 a RF-077 | RNF-047 a RNF-057 | — | — | — | — |
| **Event Storming** | RF-001 a RF-077 | RNF-017 a RNF-019, RNF-051 | BR-UMA-226 a BR-UMA-281 | — | 10 eventos | UMA-08-T-I-* |
| **User Journey (Coordinador)** | RF-001 a RF-008, RF-018, RF-019, RF-041 a RF-046 | RNF-038 a RNF-049 | BR-UMA-226 a BR-UMA-244, BR-UMA-265 a BR-UMA-269 | POST /v1/fotos/* | — | UMA-08-T-E-02 |
| **User Journey (Veterinario)** | RF-010 a RF-015, RF-020 | RNF-038 a RNF-049 | BR-UMA-235 a BR-UMA-240 | POST /v1/fotos/* | — | UMA-08-T-E-03 |
| **User Journey (Propietario)** | RF-035 a RF-038 | RNF-038 a RNF-049 | BR-UMA-260 a BR-UMA-264 | POST /v1/fotos/* | — | UMA-08-T-E-04 |
| **Domain Storytelling** | RF-001 a RF-077 | RNF-001 a RNF-068 | BR-UMA-226 a BR-UMA-281 | POST/GET/PATCH/DELETE /v1/fotos/* | Todos | UMA-08-T-* |
| **Example Mapping** | RF-001 a RF-008, RF-016 a RF-021, RF-025 a RF-031, RF-032 a RF-038, RF-039 a RF-046, RF-047 a RF-051, RF-056 a RF-060 | RNF-004, RNF-017 a RNF-019, RNF-036 | BR-UMA-226 a BR-UMA-233, BR-UMA-241 a BR-UMA-246, BR-UMA-254 a BR-UMA-264, BR-UMA-265 a BR-UMA-270 | POST/GET/PATCH/DELETE /v1/fotos/* | — | UMA-08-T-U-* |
| **Impact Mapping** | RF-001 a RF-077 | RNF-001 a RNF-068 | — | POST/GET/PATCH/DELETE /v1/fotos/* | Todos | — |
| **Data Flow** | RF-001 a RF-077 | RNF-030 a RNF-046 | — | POST/GET/PATCH/DELETE /v1/fotos/* | Todos | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-UC08-001: C4 Model con Multimedia Services y Job Services como Contenedores Separados

- **Estado**: ✅ Accepted
- **Contexto:** Los Multimedia Services y Job Services son componentes críticos que merecen visibilidad propia en la arquitectura.
- **Decisión**: Modelar Multimedia Services y Job Services como contenedores separados en C4 Level 2, con sus propios componentes específicos.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de multimedia y procesamiento asíncrono
  - ✅ Fácil evolución independiente de cada servicio
  - ✅ Mejor comunicación con stakeholders
  - ⚠️ Requiere mantener sincronización entre contenedores
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Necesita documentación de interfaces de multimedia y jobs

### 16.2. ADR-MA-UC08-002: Event Storming con Focus en Multimedia y Procesamiento Asíncrono

- **Estado**: ✅ Accepted
- **Contexto:** UC08 implica un proceso completo de gestión multimedia con validación, transformación, detección de duplicadas, asignación de IDs, procesamiento asíncrono y notificaciones regulatorias.
- **Decisión**: Incluir eventos de multimedia y procesamiento asíncrono (FotoSubida, FotoEliminada, VisibilidadCambiada, ArchivoValidado, MapeoConfigurado, DatosParseados, DatosTransformados, DatosValidados, DuplicadaDetectada, DuplicadaResuelta, IdentificadorAsignado, LoteProcesado, CheckpointGuardado, ProgresoActualizado, ReporteGenerado, NotificacionSENASAEnviada, NotificacionStudBookEnviada, FallbackActivado, ErrorDetectado, RollbackEjecutado, DryRunCompletado, ScriptValidado) como parte central del Event Storming.
- **Consecuencias**:
  - ✅ Visibilidad completa del proceso de gestión multimedia
  - ✅ Identificación temprana de puntos de fallo regulatorio
  - ✅ Mejor diseño de fallbacks
  - ⚠️ Event Storming más complejo
  - ⚠️ Requiere expertise en multimedia y procesamiento asíncrono
  - ⚠️ Necesita validación con Legal y Compliance

### 16.3. ADR-MA-UC08-003: User Journey Maps con 3 Personas Distintas

- **Estado**: ✅ Accepted
- **Contexto:** Coordinador, Veterinario y Propietario tienen necesidades y contextos muy diferentes para gestionar fotos de equinos.
- **Decisión**: Crear 3 User Journey Maps separados, uno por cada persona, con énfasis en sus pain points específicos.
- **Consecuencias**:
  - ✅ UX optimizada para cada persona
  - ✅ Identificación de pain points específicos
  - ✅ Mejor empatía con usuarios
  - ⚠️ Requiere 3x effort de research
  - ⚠️ Posible inconsistencia entre journeys
  - ⚠️ Necesita validación con usuarios reales de cada tipo

### 16.4. ADR-MA-UC08-004: Domain Storytelling con Focus en Multimedia y Procesamiento Asíncrono

- **Estado**: ✅ Accepted
- **Contexto:** UC08 maneja procesos complejos de gestión multimedia con validación, transformación, detección de duplicadas, asignación de IDs, procesamiento asíncrono y notificaciones regulatorias.
- **Decisión**: Incluir consideraciones de multimedia y procesamiento asíncrono explícitas en cada historia de dominio, con énfasis en validación con stud books, verificación DNA opcional y emisión de certificados.
- **Consecuencias**:
  - ✅ Multimedia y procesamiento asíncrono integrados desde el diseño
  - ✅ Cumplimiento de ISO 11784/11785, UELN, SENASA, Ley 14.346
  - ✅ Mejor comunicación con Legal y Compliance
  - ⚠️ Historias más largas y complejas
  - ⚠️ Requiere expertise en multimedia y procesamiento asíncrono
  - ⚠️ Necesita validación con Legal y Compliance

### 16.5. ADR-MA-UC08-005: Example Mapping con Reglas de Multimedia y Procesamiento Asíncrono Específicas

- **Estado**: ✅ Accepted
- **Contexto:** UC08 tiene reglas de negocio únicas (formato de foto, tamaño máximo, mapeo configurable, detección de duplicadas en bulk, asignación de IDs en bulk, procesamiento asíncrono, rollback transaccional, modo dry-run, transformación custom, resolución asistida, protección de fotos) que no existen en otros UCs.
- **Decisión**: Crear examples específicos para cada regla de multimedia y procesamiento asíncrono única de UC08, con énfasis en edge cases de compliance.
- **Consecuencias**:
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD específicos de UC08
  - ✅ Detección temprana de ambigüedades regulatorias
  - ⚠️ Requiere tiempo de workshop con Legal y Compliance
  - ⚠️ Puede generar muchos examples
  - ⚠️ Necesita mantenimiento con cambios regulatorios

### 16.6. ADR-MA-UC08-006: Impact Mapping con Métricas de Multimedia y Procesamiento Asíncrono

- **Estado**: ✅ Accepted
- **Contexto:** UC08 tiene objetivos de multimedia y procesamiento asíncrono explícitos (100% fotos gestionadas, 95% validación con stud books, 100% notificaciones a SENASA y stud books, 100% audit trail inmutable, 100% protección de fotos) que deben medirse.
- **Decisión**: Incluir métricas de multimedia y procesamiento asíncrono en el Impact Mapping, junto con métricas de negocio tradicionales.
- **Consecuencias**:
  - ✅ Alineación clara con objetivos de multimedia y procesamiento asíncrono
  - ✅ Métricas de éxito de multimedia y procesamiento asíncrono definidas
  - ✅ Priorización basada en impacto regulatorio
  - ⚠️ Requiere participación de Legal y Compliance
  - ⚠️ Puede cambiar con cambios regulatorios
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-UC08-007: Data Flow Diagram con Clasificación de Sensibilidad de Fotos

- **Estado**: ✅ Accepted
- **Contexto:** UC08 maneja datos con diferentes niveles de sensibilidad (archivos legacy = 🔴 Crítico, datos transformados = 🟠 Restringido, eventos sellados = 🔴 Crítico, LTV Archives = 🔴 Crítico).
- **Decisión**: Incluir clasificación de sensibilidad de fotos en cada flujo de datos del DFD, con controles específicos por nivel.
- **Consecuencias**:
  - ✅ Visibilidad de flujos de datos de fotos
  - ✅ Identificación de puntos de control de compliance de fotos
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios regulatorios
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con Legal y DPO

### 16.8. ADR-MA-UC08-008: Circuit Breakers Explícitos en C4 Components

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

### 16.9. ADR-MA-UC08-009: Fallback Manager como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** UC08 tiene 3 fallbacks específicos: asignación local (UMA-04), detección local (UMA-05), notificación diferida (SENASA).
- **Decisión**: Modelar FallbackManager como componente dedicado con sus propias interfaces.
- **Consecuencias**:
  - ✅ Claridad de responsabilidades de fallback
  - ✅ Fácil evolución independiente de los fallbacks
  - ✅ Mejor monitoring de uso de fallbacks
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Complejidad de sincronización con otros componentes
  - ⚠️ Necesita alertas para fallos de fallbacks

### 16.10. ADR-MA-UC08-010: Bidirectional Integration como Componentes Dedicados

- **Estado**: ✅ Accepted
- **Contexto:** UC08 debe integrarse bidireccionalmente con UMA-15 (perfil integral), UMA-16 (visibilidad).
- **Decisión**: Modelar UMA15Integration y UMA16Integration como componentes dedicados con sus propias interfaces.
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
| **RISK-MA-UC08-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Living documentation + CI/CD validation | Tech Lead |
| **RISK-MA-UC08-002** | Event Storming sin participación de Legal y Compliance | 3 | 4 | 12 | Workshop obligatorio con Legal + Compliance + domain experts | Product Owner |
| **RISK-MA-UC08-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research con Coordinador/Veterinario/Propietario + usability testing | UX Designer |
| **RISK-MA-UC08-004** | Example Mapping genera demasiados examples para reglas de multimedia y procesamiento asíncrono | 3 | 2 | 6 | Priorización de examples críticos + review con Legal y Compliance | QA Lead |
| **RISK-MA-UC08-005** | Impact Mapping no incluye métricas de multimedia y procesamiento asíncrono | 2 | 4 | 8 | Incluir Legal y Compliance en workshop de Impact Mapping | Product Owner |
| **RISK-MA-UC08-006** | Data Flow no considera flujos de fotos | 3 | 4 | 12 | Incluir Multimedia Services en DFD + validación con Legal y DPO | Security Engineer |
| **RISK-MA-UC08-007** | C4 Model no refleja complejidad de Multimedia Services y Job Services | 2 | 3 | 6 | Documentar Multimedia Services y Job Services en C4 Components + validation con architects | Architect |
| **RISK-MA-UC08-008** | Domain Storytelling no cubre casos de fallback y procesamiento asíncrono | 2 | 4 | 8 | Incluir historias específicas de fallback y procesamiento asíncrono + validation con Legal y Compliance | Business Analyst |
| **RISK-MA-UC08-009** | Stud Book APIs cambian sin aviso | 3 | 4 | 12 | Versioned integration + monitoring + fallback graceful | Integration Lead |
| **RISK-MA-UC08-010** | SENASA requirements cambian frecuentemente | 3 | 3 | 9 | Regulatory monitoring + flexible architecture | Legal Counsel |
| **RISK-MA-UC08-011** | Volumen de fotos mayor al esperado | 3 | 4 | 12 | Capacity planning + auto-scaling + batch processing | SRE Lead |
| **RISK-MA-UC08-012** | Fotos inconsistentes | 4 | 3 | 12 | Validación exhaustiva + resolución asistida | QA Lead |
| **RISK-MA-UC08-013** | Rollback falla y deja sistema inconsistente | 1 | 5 | 5 | Testing exhaustivo de rollback + monitoring | DBA Lead |
| **RISK-MA-UC08-014** | Pérdida de progreso en gestión | 2 | 4 | 8 | Checkpointing + recovery + audit trail | SRE Lead |
| **RISK-MA-UC08-015** | Scripts custom maliciosos | 2 | 4 | 8 | Sandbox seguro + validación de scripts | Security Lead |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | Requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` (UMA-08) | Actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | Flujos de actividad |
| `04_Initial_Domain_Model.md` (UMA-08) | Modelo de dominio |
| `05_State_Machine_Diagram.md` (UMA-08) | Máquina de estados |
| `06_Robustness_Diagram.md` (UMA-08) | Componentes BCE |
| `07_Sequence_Diagram.md` (UMA-08) | Interacciones |
| `08_Final_Class_Design.md` (UMA-08) | Diseño de clases |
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
| **Mermaid** | Mermaid.js | https://mermaid.js.org/ | Diagramas modernos |
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25-data-protection-by-design-and-by-default/ | Privacy by Design |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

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
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, 3 User Journey Maps (Coordinador, Veterinario, Propietario), 6 Domain Stories, 10 Example Mappings, Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 10 ADRs y 15 riesgos |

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
- **Anexo O:** ISO 11784/11785 - Microchips de Animales
- **Anexo P:** UELN Standard (WAHO)
- **Anexo Q:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo R:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo S:** GDPR Art. 25 - Privacy by Design Guidelines
- **Anexo T:** EXIF 3.0 Specification
- **Anexo U:** Lista de Formatos de Foto Soportados
- **Anexo V:** Templates de Mapeo de Campos Predefinidos
- **Anexo W:** Ejemplos de Transformación Custom
- **Anexo X:** Procedimiento de Resolución Asistida de Duplicadas
- **Anexo Y:** Procedimiento de Rollback Transaccional
- **Anexo Z:** Procedimiento de Recuperación ante Fallos
- **Anexo AA:** Procedimiento de Notificación Diferida
- **Anexo AB:** Procedimiento de Dry-Run
- **Anexo AC:** Procedimiento de Gestión Incremental
- **Anexo AD:** Procedimiento de Validación de Fotos
- **Anexo AE:** Procedimiento de Auditoría de Gestión

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio, legal, compliance y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-08. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Domain Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>