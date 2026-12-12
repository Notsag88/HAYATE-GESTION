# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Product Owners, Business Analysts y auditores de arquitectura  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC01](#8-event-storming-del-uc01)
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

Este **Modern Artifacts** documento complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-01: Registrar Equino Identificado**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema.

### 1.2. Propósito

1. **Visualizar arquitectura** a múltiples niveles de abstracción (C4 Model)
2. **Descubrir eventos de dominio** y flujos de negocio (Event Storming)
3. **Mapear experiencia de usuario** completa (User Journey)
4. **Contar historias de dominio** con lenguaje ubicuo (Domain Storytelling)
5. **Ejemplificar reglas de negocio** con casos concretos (Example Mapping)
6. **Alinear objetivos de negocio** con funcionalidades (Impact Mapping)
7. **Documentar flujo de datos** entre componentes (Data Flow)
8. **Facilitar comunicación** entre stakeholders técnicos y no técnicos
9. **Servir como herramienta** de descubrimiento y validación
10. **Complementar diagramas UML** tradicionales con perspectivas modernas

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code)
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots
- ✅ **User Journey Map** con 3 personas y sus flujos completos
- ✅ **Domain Storytelling** con 5 historias de dominio
- ✅ **Example Mapping** con 10 ejemplos de reglas de negocio
- ✅ **Impact Mapping** con objetivos, actores, impactos y entregables
- ✅ **Data Flow Diagram** con flujos de datos críticos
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
| `02_Use_Case_Diagram.md` | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` | **Complementa**: modelo de dominio |
| `06_Robustness_Diagram.md` | **Complementa**: componentes BCE |
| `07_Sequence_Diagram.md` | **Complementa**: interacciones |
| `08_Final_Class_Design.md` | **Complementa**: diseño de clases |

---

## 2. Metodologías y Estándares Aplicados

### 2.1. C4 Model (Simon Brown)

**Niveles de abstracción:**

| Nivel | Nombre | Audiencia | Propósito |
|-------|--------|-----------|-----------|
| **Level 1** | System Context | Todos los stakeholders | Visión general del sistema |
| **Level 2** | Container | Arquitectos, DevOps | Tecnologías y contenedores |
| **Level 3** | Component | Desarrolladores | Componentes internos |
| **Level 4** | Code | Desarrolladores | Código fuente (opcional) |

**Elementos:**

| Elemento | Símbolo | Descripción |
|----------|---------|-------------|
| **Person** | Stick figure | Usuario humano |
| **Software System** | Rectángulo redondeado | Sistema de software |
| **Container** | Rectángulo | Aplicación, base de datos, etc. |
| **Component** | Rectángulo con esquinas | Módulo dentro de contenedor |
| **Relationship** | Línea con flecha | Relación entre elementos |

### 2.2. Event Storming (Alberto Brandolini)

**Elementos:**

| Elemento | Color | Descripción |
|----------|-------|-------------|
| **Command** | Azul | Acción iniciada por usuario/sistema |
| **Domain Event** | Naranja | Algo que ocurrió en el dominio |
| **Aggregate** | Amarillo | Grupo de entidades relacionadas |
| **Policy** | Lila | Regla de negocio que responde a eventos |
| **Read Model** | Verde | Vista de datos para tomar decisiones |
| **External System** | Rosa | Sistema externo |
| **Hotspot** | Rojo | Problema o pregunta abierta |
| **Actor** | Stick figure | Quien ejecuta el command |

### 2.3. User Journey Mapping

**Fases:**

1. **Awareness**: Usuario toma conciencia de la necesidad
2. **Consideration**: Usuario evalúa opciones
3. **Decision**: Usuario decide usar el sistema
4. **Action**: Usuario ejecuta la acción principal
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

1. **Why**: Objetivo de negocio
2. **Who**: Actores que pueden ayudar/obstaculizar
3. **How**: Impactos en comportamiento de actores
4. **What**: Entregables que generan esos impactos

### 2.7. Data Flow Diagram (DFD)

**Elementos:**

| Elemento | Símbolo | Descripción |
|----------|---------|-------------|
| **Process** | Círculo | Transformación de datos |
| **Data Store** | Rectángulo abierto | Almacenamiento de datos |
| **External Entity** | Rectángulo | Fuente/destino externo |
| **Data Flow** | Flecha | Movimiento de datos |

---

## 3. Principios de Artefactos Modernos

### 3.1. Los 10 Principios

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

### 3.2. Comparación: UML Tradicional vs. Artefactos Modernos

| Aspecto | UML Tradicional | Artefactos Modernos |
|---------|----------------|---------------------|
| **Audiencia** | Desarrolladores | Todos los stakeholders |
| **Nivel de abstracción** | Fijo (clases, secuencia) | Múltiple (C4 4 levels) |
| **Descubrimiento** | Análisis previo | Colaborativo (Event Storming) |
| **Lenguaje** | Técnico | Ubicuo (Domain Storytelling) |
| **Ejemplos** | Casos de uso abstractos | Ejemplos concretos (Example Mapping) |
| **Negocio** | Implícito | Explícito (Impact Mapping) |
| **Usuario** | Actor genérico | Journey completo (User Journey) |
| **Datos** | Modelo relacional | Flujo de datos (DFD) |
| **Mantenimiento** | Manual | Living documentation |
| **Colaboración** | Individual | Workshop grupal |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```plantuml
@startuml UC01_C4_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam shadowing false

title C4 Level 1: System Context — UC01 (疾風)

actor "Coordinador de Santuario\n[Registra equinos identificados]" as coordinador <<Person>>
actor "Rescatista\n[Registra equinos en campo]" as rescatista <<Person>>
actor "Veterinario\n[Registra equinos en clínica]" as veterinario <<Person>>

rectangle "SENASA\n[Registro oficial de microchips en Argentina]" as senasa <<External System>> #E0E0E0
rectangle "Stud Books\n[Registros genealógicos oficiales]" as studbook <<External System>> #E0E0E0
rectangle "FEI\n[Federación Ecuestre Internacional]" as fei <<External System>> #E0E0E0

rectangle "HAYATE\n[Sistema de Gestión Equina Premium\nIncluye motor UMA]" as hayate <<System>> #BBDEFB

coordinador --> hayate : "Registra equinos identificados"
rescatista --> hayate : "Registra equinos en campo"
veterinario --> hayate : "Registra equinos en clínica"

hayate --> senasa : "Verifica microchips"
hayate --> studbook : "Verifica UELN y genealogía"
hayate --> fei : "Consulta identificaciones FEI"

note right of hayate
  **Motor UMA:**
  - Identidad equina
  - Ciclo de vida
  - Trazabilidad legal
  - PQC + LTV
end note

@enduml
```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Coordinador de Santuario** | Person | Usuario primario que gestiona operaciones diarias del santuario | Registrar equinos, gestionar adopciones, reportar a autoridades |
| **Rescatista** | Person | Operador de campo que realiza operativos de rescate | Registrar equinos NN, subir evidencia, coordinar traslados |
| **Veterinario** | Person | Profesional clínico que atiende equinos | Registrar historiales clínicos, emitir certificados, proponer eutanasia |
| **SENASA** | External System | Servicio Nacional de Sanidad y Calidad Agroalimentaria (Argentina) | Validar microchips, emitir certificados sanitarios, regular bienestar animal |
| **Stud Books** | External System | Registros genealógicos oficiales (FAI, SRA, etc.) | Validar UELN, certificar genealogía, emitir pedigríes |
| **FEI** | External System | Fédération Équestre Internationale | Regular competiciones internacionales, validar identificaciones |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium | Gestionar identidad, ciclo de vida, bienestar, adopciones, trazabilidad legal |

### 4.3. Relaciones y Flujos

| Origen | Destino | Relación | Frecuencia | Protocolo |
|--------|---------|----------|------------|-----------|
| **Coordinador** | HAYATE | Registra equinos | Diaria | HTTPS + Web |
| **Rescatista** | HAYATE | Registra equinos en campo | Semanal | HTTPS + Mobile |
| **Veterinario** | HAYATE | Registra equinos en clínica | Semanal | HTTPS + Web |
| **HAYATE** | SENASA | Verifica microchips | Por registro | REST API |
| **HAYATE** | Stud Books | Verifica UELN | Por registro | REST API |
| **HAYATE** | FEI | Consulta identificaciones | Opcional | REST API |

### 4.4. Límites del Sistema

**Incluido en HAYATE (Motor UMA):**
- Registro de equinos identificados
- Generación de DID soberano
- Validación de unicidad
- Emisión de Verifiable Credentials
- Sellado criptográfico PQC + LTV
- Audit trail inmutable

**Excluido de HAYATE (otros motores/sistemas):**
- Historia clínica veterinaria (→ VITA)
- Operativos de rescate (→ RESCUE)
- Planes de rehabilitación (→ KAIFUKU)
- Proceso de adopción (→ MATCH)
- Certificación de fallecimiento (→ MEMORIA)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```plantuml
@startuml UC01_C4_Containers
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title C4 Level 2: Containers — UC01 (疾風)

actor "Coordinador de Santuario" as coordinador <<Person>>

rectangle "HAYATE System" as hayate <<System Boundary>> #F8FAFC {
    rectangle "Web Application\n[React, TypeScript]\nInterfaz web para registro de equinos" as webapp <<Container>> #BBDEFB
    rectangle "Mobile Application\n[React Native, KIDŌ]\nApp offline-first para rescatistas" as mobileapp <<Container>> #BBDEFB
    rectangle "API Gateway\n[NestJS, TypeScript]\nREST API para registro de equinos" as api <<Container>> #BBDEFB
    rectangle "UMA Engine\n[Node.js, TypeScript]\nMotor de identidad equina" as uma <<Container>> #90CAF9
    rectangle "SHUGO IAM\n[Go, OAuth 2.0]\nAutenticación y autorización" as shugo <<Container>> #BBDEFB
    rectangle "KIZUSHI\n[Rust, gRPC]\nAudit trail con PQC + LTV" as kizushi <<Container>> #BBDEFB
    rectangle "HITO\n[Node.js, TypeScript]\nGestión de actores humanos" as hito <<Container>> #BBDEFB
    rectangle "NOTIFY\n[Node.js, TypeScript]\nNotificaciones multi-canal" as notify <<Container>> #BBDEFB
    database "PostgreSQL\n[PostgreSQL 15+]\nBase de datos principal" as postgres <<Database>> #E3F2FD
    database "Redis\n[Redis 7+]\nCache y sesiones" as redis <<Database>> #E3F2FD
    database "Apache Kafka\n[Kafka 3.5+]\nEvent streaming" as kafka <<Database>> #E3F2FD
    database "S3 WORM\n[AWS S3]\nAlmacenamiento inmutable de documentos" as s3 <<Database>> #E3F2FD
}

rectangle "SENASA API" as senasa <<External System>> #E0E0E0
rectangle "Stud Book API" as studbook <<External System>> #E0E0E0

coordinador --> webapp : "HTTPS"
coordinador --> api : "HTTPS"
webapp --> api : "HTTPS"
api --> uma : "gRPC"
uma --> shugo : "HTTPS"
uma --> kizushi : "gRPC"
uma --> hito : "HTTPS"
uma --> notify : "Kafka"
uma --> postgres : "SQL"
uma --> redis : "Redis Protocol"
uma --> kafka : "Kafka Protocol"
uma --> s3 : "HTTPS"
uma --> senasa : "HTTPS"
uma --> studbook : "HTTPS"

note right of uma
  **UMA Engine:**
  - RegistrationCoordinator
  - Validators
  - Managers
  - Domain Model
end note

@enduml
```

### 5.2. Descripción de Contenedores

| Contenedor | Tecnología | Responsabilidad | SLA |
|------------|-----------|-----------------|-----|
| **Web Application** | React, TypeScript, Next.js | Interfaz web para coordinadores | 99.9% uptime |
| **Mobile Application** | React Native, KIDŌ Engine | App offline-first para rescatistas | 99.5% uptime |
| **API Gateway** | NestJS, TypeScript, Kong | REST API, rate limiting, auth | 99.99% uptime |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de identidad equina | 99.99% uptime |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable con sellado criptográfico | 99.99% uptime |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos y consentimientos | 99.9% uptime |
| **NOTIFY** | Node.js, TypeScript | Notificaciones multi-canal (email, SMS, push) | 99.5% uptime |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID | 99.99% uptime |
| **Redis** | Redis 7+ | Cache, sesiones, rate limiting | 99.9% uptime |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de documentos | 99.999999999% durability |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos |
|--------|---------|-----------|------------|-------|
| **Web App** | API Gateway | HTTPS | Por request | JSON |
| **Mobile App** | API Gateway | HTTPS | Por sync | JSON + binary |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf |
| **UMA Engine** | HITO | HTTPS | Por request | JSON |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON |
| **UMA Engine** | S3 WORM | HTTPS | Por documento | Binary |
| **UMA Engine** | SENASA | HTTPS | Por validación | JSON |
| **UMA Engine** | Stud Book | HTTPS | Por validación | JSON |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine

```plantuml
@startuml UC01_C4_Components
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam shadowing false

title C4 Level 3: Components — UMA Engine (疾風)

rectangle "UMA Engine" as uma <<Container Boundary>> #F8FAFC {
    component "Registration Coordinator\n[TypeScript]\nOrquesta el flujo de registro" as regcoord <<Component>> #BBDEFB
    component "Authentication Validator\n[TypeScript]\nValida tokens JWT con SHUGO" as authval <<Component>> #BBDEFB
    component "Authorization Validator\n[TypeScript]\nValida permisos RBAC/ABAC/ReBAC" as authzval <<Component>> #BBDEFB
    component "Input Validator\n[TypeScript]\nValida formato de datos" as inputval <<Component>> #BBDEFB
    component "Uniqueness Checker\n[TypeScript]\nVerifica unicidad de identificadores" as uniqcheck <<Component>> #BBDEFB
    component "Duplicate Detector\n[TypeScript, ML]\nDetecta duplicados con ML" as dupdetect <<Component>> #BBDEFB
    component "DID Generator\n[TypeScript]\nGenera DID soberano y DID Document" as didgen <<Component>> #BBDEFB
    component "Persistence Manager\n[TypeScript]\nPersiste datos en PostgreSQL" as persistmgr <<Component>> #BBDEFB
    component "Event Publisher\n[TypeScript]\nPublica eventos en Kafka" as eventpub <<Component>> #BBDEFB
    component "Sealing Manager\n[TypeScript]\nSella eventos con PQC + LTV" as sealmgr <<Component>> #BBDEFB

    component "Equino Aggregate\n[TypeScript]\nAggregate Root del dominio" as equino <<Component>> #C8E6C9
    component "Identificador Entity\n[TypeScript]\nEntity de identificadores" as identif <<Component>> #C8E6C9
    component "Propietario Entity\n[TypeScript]\nEntity de propietarios" as propiet <<Component>> #C8E6C9
    component "Genealogia Entity\n[TypeScript]\nEntity de genealogía" as geneal <<Component>> #C8E6C9
    component "Documento Entity\n[TypeScript]\nEntity de documentos" as doc <<Component>> #C8E6C9

    component "DID VO\n[TypeScript]\nValue Object DID" as did <<Component>> #FFF9C4
    component "Microchip VO\n[TypeScript]\nValue Object Microchip" as micro <<Component>> #FFF9C4
    component "UELN VO\n[TypeScript]\nValue Object UELN" as ueln <<Component>> #FFF9C4
    component "EstadoVital VO\n[TypeScript]\nValue Object Estado Vital" as estado <<Component>> #FFF9C4
    component "Visibilidad VO\n[TypeScript]\nValue Object Visibilidad" as visib <<Component>> #FFF9C4
    component "FirmaHibrida VO\n[TypeScript]\nValue Object Firma PQC" as firma <<Component>> #FFF9C4
}

rectangle "API Gateway\n[NestJS]" as api <<Container>> #E3F2FD
rectangle "SHUGO IAM\n[Go]" as shugo <<Container>> #E3F2FD
rectangle "KIZUSHI\n[Rust]" as kizushi <<Container>> #E3F2FD
rectangle "HITO\n[Node.js]" as hito <<Container>> #E3F2FD
rectangle "NOTIFY\n[Node.js]" as notify <<Container>> #E3F2FD
database "PostgreSQL\n[PostgreSQL 15+]" as postgres <<Database>> #E3F2FD
database "Apache Kafka\n[Kafka 3.5+]" as kafka <<Database>> #E3F2FD
database "S3 WORM\n[AWS S3]" as s3 <<Database>> #E3F2FD
rectangle "SENASA API" as senasa <<External System>> #E0E0E0
rectangle "Stud Book API" as studbook <<External System>> #E0E0E0

api --> regcoord : "registerEquino(command)"
regcoord --> authval : "validateToken(token)"
regcoord --> authzval : "checkPermission(claims)"
regcoord --> inputval : "validate(command)"
regcoord --> uniqcheck : "checkUniqueness(identifiers)"
regcoord --> dupdetect : "detectDuplicates(data)"
regcoord --> didgen : "generateDID()"
regcoord --> persistmgr : "persistEquino(equino)"
regcoord --> eventpub : "publishEvent(event)"
regcoord --> sealmgr : "sealEvent(event)"

authval --> shugo : "introspectToken(token)"
authzval --> shugo : "evaluatePolicies(claims)"
uniqcheck --> senasa : "verifyMicrochip(microchip)"
uniqcheck --> studbook : "verifyUELN(ueln)"
didgen --> kizushi : "publishDIDDocument(did)"
persistmgr --> postgres : "INSERT/UPDATE"
eventpub --> kafka : "publish(topic, event)"
sealmgr --> kizushi : "sealEvent(event)"
sealmgr --> s3 : "storeInWORM(archive)"
regcoord --> hito : "validateOwner(actorDID)"
regcoord --> notify : "sendNotification(notification)"

@enduml
```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA |
|------------|-----------------|--------------|-----|
| **Registration Coordinator** | Orquestar flujo completo de registro | Todos los demás componentes | < 1000ms total |
| **Authentication Validator** | Validar autenticación con SHUGO | SHUGO IAM | < 50ms |
| **Authorization Validator** | Validar permisos RBAC/ABAC/ReBAC | SHUGO IAM | < 50ms |
| **Input Validator** | Validar formato de datos de entrada | Value Objects | < 5ms |
| **Uniqueness Checker** | Verificar unicidad global de identificadores | PostgreSQL, SENASA, Stud Book | < 20ms |
| **Duplicate Detector** | Detectar duplicados probables con ML | ML Service | < 100ms |
| **DID Generator** | Generar DID soberano y DID Document | KIZUSHI | < 150ms |
| **Persistence Manager** | Persistir datos en PostgreSQL con ACID | PostgreSQL | < 50ms |
| **Event Publisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms |
| **Sealing Manager** | Sellar eventos con PQC + LTV | KIZUSHI, S3 | < 500ms |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **Equino Aggregate** | Aggregate Root | Controlar todas las transacciones sobre equino | 15 invariantes |
| **Identificador Entity** | Entity | Representar identificador único | 3 invariantes |
| **Propietario Entity** | Entity | Representar relación de propiedad | 3 invariantes |
| **Genealogia Entity** | Entity | Representar árbol genealógico | 3 invariantes |
| **Documento Entity** | Entity | Representar documento asociado | 3 invariantes |
| **DID VO** | Value Object | Identificador descentralizado | Formato W3C |
| **Microchip VO** | Value Object | Identificador físico ISO 11784/11785 | 15 dígitos + checksum |
| **UELN VO** | Value Object | Número de vida universal | 15 chars alfanuméricos |
| **EstadoVital VO** | Value Object | Estado en ciclo de vida | 7 estados válidos |
| **Visibilidad VO** | Value Object | Control de visibilidad | 4 niveles |
| **FirmaHibrida VO** | Value Object | Firma criptográfica PQC | Ed25519 + ML-DSA-65 |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del RegistrationCoordinator

```plantuml
@startuml UC01_C4_Code
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 4: Code — RegistrationCoordinatorService (疾風)

package "application/services" {
    class RegistrationCoordinatorService {
        - authValidator: AuthenticationValidator
        - authzValidator: AuthorizationValidator
        - inputValidator: InputValidator
        - uniquenessChecker: UniquenessChecker
        - duplicateDetector: DuplicateDetector
        - didGenerator: DIDGenerator
        - persistenceManager: PersistenceManager
        - eventPublisher: EventPublisher
        - sealingManager: SealingManager
        + registerEquino(command: CrearEquinoCommand, actor: ActorContext): Promise<Result<EquinoResponse, Error>>
        - validateAuthentication(token: string): Promise<Result<Claims, Error>>
        - validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>
        - validateInput(command: CrearEquinoCommand): Result<void, ValidationError[]>
        - checkUniqueness(identifiers: IdentifierDTO[]): Promise<Result<void, Error>>
        - detectDuplicates(data: EquinoData): Promise<Result<DuplicateDetection, Error>>
        - generateIdentity(): Promise<Result<DID, Error>>
        - persistData(equino: Equino): Promise<Result<void, Error>>
        - publishEvent(equino: Equino): Promise<Result<void, Error>>
        - sealEvent(event: DomainEvent): Promise<Result<LTVArchive, Error>>
    }
}

package "application/dtos" {
    class CrearEquinoCommand {
        + nombre: string
        + sexo: Sexo
        + raza?: string
        + fechaNacimiento?: Date
        + capa?: string
        + microchip?: string
        + ueln?: string
        + tenantId: string
        + identifiers: IdentifierDTO[]
        + actorDID: string
    }
    
    class ActorContext {
        + token: string
        + tenantId: string
        + ip: string
        + userAgent: string
    }
    
    class EquinoResponse {
        + id: string
        + did: string
        + nombre: string
        + estadoVital: string
        + identificadores: IdentificadorDTO[]
        + propietarioActivo?: PropietarioDTO
    }
}

package "domain/entities" {
    class Equino {
        - id: UUID
        - did: DID
        - nombre: string
        - estadoVital: EstadoVital
        - version: number
        + static create(command: CrearEquinoCommand): Result<Equino, Error>
        + agregarIdentificador(id: Identificador): Result<void, Error>
        + asignarPropietario(prop: Propietario): Result<void, Error>
    }
}

package "domain/value-objects" {
    class DID {
        - method: string
        - identifier: string
        + static create(): Result<DID, Error>
        + toString(): string
    }
    
    class Microchip {
        - numero: string
        + static create(numero: string): Result<Microchip, Error>
        + validar(): boolean
    }
}

package "domain/events" {
    class EquinoRegistrado {
        + equinoId: UUID
        + did: DID
        + nombre: string
        + timestamp: DateTime
        + toCloudEvent(): CloudEvent
    }
}

RegistrationCoordinatorService --> CrearEquinoCommand : "uses"
RegistrationCoordinatorService --> ActorContext : "uses"
RegistrationCoordinatorService --> EquinoResponse : "returns"
RegistrationCoordinatorService --> Equino : "creates"
Equino --> DID : "has"
Equino --> Microchip : "has"
Equino --> EquinoRegistrado : "emits"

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
│   │   └── documento-equino.entity.ts
│   ├── value-objects/
│   │   ├── did.vo.ts
│   │   ├── microchip.vo.ts
│   │   ├── ueln.vo.ts
│   │   ├── estado-vital.vo.ts
│   │   ├── visibilidad.vo.ts
│   │   └── firma-hibrida.vo.ts
│   ├── events/
│   │   ├── equino-registrado.event.ts
│   │   ├── identificador-vinculado.event.ts
│   │   └── propietario-asignado.event.ts
│   ├── ports/
│   │   └── equino-repository.port.ts
│   └── base/
│       ├── aggregate-root.ts
│       ├── entity.ts
│       ├── value-object.ts
│       ├── domain-event.ts
│       └── result.ts
├── application/
│   ├── services/
│   │   ├── registration-coordinator.service.ts
│   │   ├── authentication-validator.service.ts
│   │   ├── authorization-validator.service.ts
│   │   ├── input-validator.service.ts
│   │   ├── uniqueness-checker.service.ts
│   │   ├── duplicate-detector.service.ts
│   │   ├── did-generator.service.ts
│   │   ├── persistence-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   └── sealing-manager.service.ts
│   ├── dtos/
│   │   ├── crear-equino.command.ts
│   │   ├── equino-response.dto.ts
│   │   └── actor-context.dto.ts
│   ├── factories/
│   │   ├── equino.factory.ts
│   │   └── identificador.factory.ts
│   └── specifications/
│       ├── uniqueness.specification.ts
│       └── consanguinity.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   └── postgresql-equino.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   └── clients/
│       ├── shugo.client.ts
│       ├── kizushi.client.ts
│       ├── senasa.client.ts
│       └── studbook.client.ts
└── interface/
    ├── controllers/
    │   └── equino.controller.ts
    └── adapters/
        ├── webform.adapter.ts
        └── mobileapp.adapter.ts
```

---

## 8. Event Storming del UC01

### 8.1. Diagrama de Event Storming

```plantuml
@startuml UC01_Event_Storming
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Event Storming — UC01: Registrar Equino Identificado (疾風)

|Coordinador|
start

:Iniciar registro de equino;

|WebForm|
:Submit datos del equino;

|API Gateway|
:POST /v1/equinos;

|RegistrationCoordinator|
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
:Evaluar politicas de acceso;

|SHUGO IAM|
:Retornar decision allow o deny;

if (Permisos OK?) then (si)
    |InputValidator|
    :Validar formato de datos;
    
    note right
        **Command:**
        validate(command)
    end note
    
    |UniquenessChecker|
    :Verificar unicidad de microchip;
    
    |PostgreSQL|
    :Query identificadores;
    
    |UniquenessChecker|
    :Verificar unicidad de UELN;
    
    |SENASA|
    :Verificar microchip (opcional);
    
    |StudBook|
    :Verificar UELN (opcional);
    
    |DuplicateDetector|
    :Detectar duplicados con ML;
    
    |ML Service|
    :Retornar score de similitud;
    
    if (Sin duplicados?) then (si)
        |DIDGenerator|
        :Generar UUID v4;
        
        |DIDGenerator|
        :Crear DID Document W3C;
        
        |DIDGenerator|
        :Generar claves Ed25519 + ML-DSA-65;
        
        |KIZUSHI|
        :Publicar DID Document;
        
        note right
            **Domain Event:**
            DIDGenerado
        end note
        
        |Equino Aggregate|
        :create(command);
        
        note right
            **Aggregate:**
            Equino
        end note
        
        |Equino Aggregate|
        :validateInvariants();
        
        |Equino Aggregate|
        :agregarIdentificador();
        
        |Equino Aggregate|
        :asignarPropietario();
        
        note right
            **Domain Event:**
            EquinoRegistrado
        end note
        
        |PersistenceManager|
        :Iniciar transaccion ACID;
        
        |PostgreSQL|
        :INSERT equinos;
        
        |PostgreSQL|
        :INSERT identificadores;
        
        |PostgreSQL|
        :INSERT propietarios;
        
        |PersistenceManager|
        :Commit transaccion;
        
        |EventPublisher|
        :Crear CloudEvent;
        
        |Kafka|
        :Publish uma.equinos;
        
        note right
            **Domain Event:**
            EquinoRegistrado
            (CloudEvents 1.0)
        end note
        
        |SealingManager|
        :Calcular hash SHA-512;
        
        |SealingManager|
        :Firmar con Ed25519;
        
        |SealingManager|
        :Firmar con ML-DSA-65;
        
        |KIZUSHI|
        :Obtener timestamp RFC 3161;
        
        |SealingManager|
        :Crear LTV Archive;
        
        |S3 WORM|
        :Almacenar en WORM;
        
        note right
            **Domain Event:**
            EventSealed
        end note
        
        |API Gateway|
        :Construir EquinoResponse;
        
        |API Gateway|
        :Retornar HTTP 201;
        
        |NOTIFY|
        :Enviar notificacion de exito;
        
        |KIZUSHI|
        :Loguear audit trail;
        
        |WebForm|
        :Mostrar confirmacion;
        
        |Coordinador|
        :Ver DID y descargar VC;
        
    else (no - duplicado detectado)
        |API Gateway|
        :Retornar HTTP 409;
        
        |Coordinador|
        :Ver error de duplicado;
    endif
    
else (no - sin permisos)
    |API Gateway|
    :Retornar HTTP 403;
    
    |Coordinador|
    :Ver error de permisos;
endif

|Coordinador|
stop

@enduml
```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **EquinoRegistrado** | Equino | registerEquino | KIZUSHI, NOTIFY, OMOTE, VITA |
| **IdentificadorVinculado** | Equino | agregarIdentificador | KIZUSHI, TSUNAGU |
| **PropietarioAsignado** | Equino | asignarPropietario | KIZUSHI, HITO |
| **GenealogiaRegistrada** | Equino | agregarGenealogia | KIZUSHI, VAL |
| **DocumentoAdjuntado** | Equino | agregarDocumento | KIZUSHI, OMOTE |
| **DIDGenerado** | Equino | generateDID | KIZUSHI, DID Resolver |
| **EventSealed** | KIZUSHI | sealEvent | Audit systems |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **Duplicados fuzzy** | ML model puede tener falsos positivos | Manual review queue |
| **SENASA/Stud Book timeouts** | APIs externas pueden fallar | Circuit breaker + fallback |
| **KIZUSHI availability** | Sellado criptográfico es crítico | Buffer + retry + DLQ |
| **PQC performance** | ML-DSA-65 es lento | Async sealing |
| **Race conditions** | Doble registro simultáneo | Database constraints + idempotency |

---

## 9. User Journey Map

### 9.1. Journey del Coordinador de Santuario

```plantuml
@startsalt UC01_Journey_Coordinador
{
  **User Journey Map — Coordinador de Santuario (疾風)**
  {#
    **Fase** | **Awareness** | **Consideration** | **Decision** | **Action** | **Post-Action**
    **Actividades** | Recibe caballo rescatado con microchip | Evalúa opciones de registro | Decide usar HAYATE | Registra equino en web form | Recibe confirmación con DID
    **Pensamientos** | "Necesito registrar este caballo" | ¿Qué sistema uso? | HAYATE tiene trazabilidad legal | Espero que sea rápido | ¡Genial, tiene identidad digital!
    **Emociones** | Preocupado | Pensativo | Decidido | Tranquilo | Satisfecho
    **Pain Points** | Sin papel de registro | Múltiples sistemas | Curva de aprendizaje | Formulario largo | Necesita descargar VC
    **Oportunidades** | Auto-detectar microchip | Integración con SENASA | Tutorial interactivo | Wizard de 4 pasos | QR code para compartir
    **Touchpoints** | Campo | Oficina | Web | WebForm | Email/SMS
    **Duración** | Inmediato | 1 día | 1 hora | 5 minutos | Inmediato
  }
}
@endsalt
```

### 9.2. Journey del Rescatista

```plantuml
@startsalt UC01_Journey_Rescatista
{
  **User Journey Map — Rescatista (疾風)**
  {#
    **Fase** | **Awareness** | **Consideration** | **Decision** | **Action** | **Post-Action**
    **Actividades** | Encuentra caballo en campo sin señal | Evalúa opciones offline | Decide usar app móvil | Registra equino offline | Sync cuando hay conexión
    **Pensamientos** | "No hay señal aquí" | ¿Puedo registrar offline? | KIDŌ permite offline | Espero que sync después | ¡Perfecto, ya está registrado!
    **Emociones** | Estresado | Dudoso | Decidido | Concentrado | Aliviado
    **Pain Points** | Sin conectividad | App puede fallar | Formulario complejo | Datos pueden perderse | Sync puede fallar
    **Oportunidades** | Offline-first | Auto-guardado local | Formulario simplificado | CRDTs para sync | Notificación de sync
    **Touchpoints** | Campo | Campo | Mobile App | Mobile App | Mobile App
    **Duración** | Inmediato | 5 minutos | 1 minuto | 3 minutos | Automático
  }
}
@endsalt
```

### 9.3. Journey del Veterinario

```plantuml
@startsalt UC01_Journey_Veterinario
{
  **User Journey Map — Veterinario (疾風)**
  {#
    **Fase** | **Awareness** | **Consideration** | **Decision** | **Action** | **Post-Action**
    **Actividades** | Atiende caballo con microchip | Evalúa sistema de registro | Decide usar HAYATE | Registra equino desde clínica | Accede a historial completo
    **Pensamientos** | "Necesito historial de este caballo" | ¿Qué sistema tiene más datos? | HAYATE tiene trazabilidad | Espero que integre con mi sistema | ¡Excelente, todo integrado!
    **Emociones** | Curioso | Evaluando | Decidido | Eficiente | Satisfecho
    **Pain Points** | Sistemas fragmentados | Falta de interoperabilidad | Curva de aprendizaje | Datos duplicados | Acceso limitado
    **Oportunidades** | FHIR integration | Single source of truth | API documentation | Data portability | Access control granular
    **Touchpoints** | Clínica | Clínica | Web/Tablet | Web/Tablet | Web/Tablet
    **Duración** | Inmediato | 1 semana | 1 día | 5 minutos | Continuo
  }
}
@endsalt
```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Registro de Equino Rescatado

```
**Actores:** Coordinador de Santuario, HAYATE System

**Historia:**
1. Coordinador recibe caballo rescatado con microchip ya implantado
2. Coordinador abre HAYATE WebForm
3. Coordinador ingresa datos básicos: nombre "Relámpago", sexo "Macho", raza "Criollo"
4. Coordinador ingresa microchip: "032123456789012"
5. HAYATE valida formato de microchip (15 dígitos + checksum Luhn)
6. HAYATE verifica unicidad de microchip en base de datos
7. HAYATE verifica microchip con SENASA (opcional)
8. HAYATE genera DID soberano: "did:hayate:550e8400-e29b-41d4-a716-446655440000"
9. HAYATE crea registro de equino con estado "Activo"
10. HAYATE emite evento "EquinoRegistrado"
11. HAYATE sella evento con PQC + LTV en KIZUSHI
12. HAYATE retorna confirmación con DID
13. Coordinador descarga Verifiable Credential (Pasaporte de Vida)
```

### 10.2. Historia 2: Registro Offline de Rescatista

```
**Actores:** Rescatista, HAYATE Mobile App, KIDŌ Engine

**Historia:**
1. Rescatista encuentra caballo abandonado en zona rural sin señal
2. Rescatista abre HAYATE Mobile App
3. Rescatista ingresa datos básicos: nombre "Esperanza", sexo "Hembra"
4. Rescatista lee microchip con lector Bluetooth: "076123456789012"
5. KIDŌ Engine guarda datos localmente con SQLCipher
6. KIDŌ Engine genera DID provisional offline
7. Rescatista sincroniza cuando llega al santuario con WiFi
8. KIDŌ Engine envía datos a UMA Engine
9. UMA Engine verifica unicidad de microchip
10. UMA Engine confirma DID y emite evento "EquinoRegistrado"
11. Rescatista recibe notificación de sync exitoso
```

### 10.3. Historia 3: Validación con SENASA

```
**Actores:** HAYATE System, SENASA API

**Historia:**
1. HAYATE recibe request de registro con microchip "032123456789012"
2. HAYATE envía request a SENASA API: POST /v1/microchips/verificar
3. SENASA valida microchip en base de datos oficial
4. SENASA retorna respuesta: {valido: true, propietario: "Juan Pérez"}
5. HAYATE marca microchip como verificado
6. HAYATE continúa con registro
7. Si SENASA falla (timeout), HAYATE flaggea para verificación posterior
8. Job de reconciliación verifica microchip cada 24 horas
```

### 10.4. Historia 4: Detección de Duplicado

```
**Actores:** HAYATE System, ML Service, Coordinador

**Historia:**
1. Coordinador intenta registrar equino con microchip "032123456789012"
2. HAYATE verifica unicidad exacta en base de datos
3. HAYATE detecta que microchip ya existe
4. HAYATE retorna HTTP 409 con existing_equino_id
5. Coordinador ve error: "Microchip ya registrado"
6. Coordinador consulta equino existente: "Relámpago"
7. Coordinador decide no registrar duplicado
```

### 10.5. Historia 5: Sellado Criptográfico

```
**Actores:** HAYATE System, KIZUSHI, S3 WORM

**Historia:**
1. HAYATE emite evento "EquinoRegistrado" en Kafka
2. SealingManager recibe evento
3. SealingManager calcula hash SHA-512 del evento
4. SealingManager firma hash con Ed25519 (clásica)
5. SealingManager firma hash con ML-DSA-65 (PQC)
6. SealingManager obtiene timestamp RFC 3161 de TSA
7. SealingManager crea LTV Archive según RFC 3126
8. SealingManager almacena en S3 WORM con Object Lock
9. KIZUSHI retorna ltv_archive_ref
10. Evento sellado es inmutable y verificable por 20+ años
```

---

## 11. Example Mapping

### 11.1. Regla: Formato de Microchip

**Regla:** El microchip debe tener exactamente 15 dígitos numéricos según ISO 11784/11785.

| Ejemplo | Microchip | Resultado |
|---------|-----------|-----------|
| **Válido** | `032123456789012` | ✅ Aceptado |
| **Inválido (corto)** | `03212345678901` | ❌ Rechazado: "Debe tener 15 dígitos" |
| **Inválido (largo)** | `0321234567890123` | ❌ Rechazado: "Debe tener 15 dígitos" |
| **Inválido (letras)** | `0321234567890AB` | ❌ Rechazado: "Solo dígitos numéricos" |
| **Inválido (checksum)** | `032123456789013` | ❌ Rechazado: "Checksum inválido" |

**Preguntas abiertas:**
- ¿Qué pasa si el microchip tiene leading zeros? → Se mantienen como string
- ¿Se valida el código de país? → Sí, contra lista de países ISO

---

### 11.2. Regla: Unicidad de Microchip

**Regla:** No puede existir más de un equino con el mismo microchip en el sistema.

| Ejemplo | Microchip | Contexto | Resultado |
|---------|-----------|----------|-----------|
| **Primera vez** | `032123456789012` | Sin registros previos | ✅ Aceptado |
| **Duplicado exacto** | `032123456789012` | Ya registrado para "Relámpago" | ❌ Rechazado: "Microchip ya registrado" |
| **Diferente equino** | `032123456789013` | Registrado para "Tormenta" | ✅ Aceptado |
| **Mismo tenant** | `032123456789012` | Mismo tenant, ya registrado | ❌ Rechazado |
| **Diferente tenant** | `032123456789012` | Diferente tenant, ya registrado | ❌ Rechazado (global uniqueness) |

**Preguntas abiertas:**
- ¿Qué pasa si hay un error de concurrencia? → Database constraint UNIQUE + retry
- ¿Se puede transferir microchip entre equinos? → No, requiere proceso de desvinculación

---

### 11.3. Regla: Formato de UELN

**Regla:** UELN debe tener 15 caracteres: 3 letras (país) + 3 alfanuméricos (raza) + 9 dígitos (serial).

| Ejemplo | UELN | Resultado |
|---------|------|-----------|
| **Válido** | `ARG001234567890` | ✅ Aceptado |
| **Inválido (corto)** | `ARG00123456789` | ❌ Rechazado: "Debe tener 15 caracteres" |
| **Inválido (país)** | `XX001234567890` | ❌ Rechazado: "Código de país inválido" |
| **Inválido (raza)** | `ARG00123456789A` | ❌ Rechazado: "Parte numérica debe ser dígitos" |
| **Válido (Brasil)** | `BRA002345678901` | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Se valida contra catálogo de razas? → Sí, si está disponible
- ¿Qué pasa si el país no está en la lista? → Se acepta pero se flaggea para revisión

---

### 11.4. Regla: Estado Vital Inicial

**Regla:** Todo equino registrado con identificadores completos debe tener estado vital "Activo".

| Ejemplo | Identificadores | Estado Inicial | Resultado |
|---------|-----------------|----------------|-----------|
| **Con microchip** | Microchip válido | Activo | ✅ Aceptado |
| **Con UELN** | UELN válido | Activo | ✅ Aceptado |
| **Con ambos** | Microchip + UELN | Activo | ✅ Aceptado |
| **Sin identificadores** | Ninguno | NN | ❌ No aplica a UC01 (es UC02) |
| **Solo microchip** | Microchip válido | Activo | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Se puede registrar con estado "NN" en UC01? → No, eso es UC02
- ¿Qué pasa si el equino está fallecido al registro? → Se registra como "Fallecido" con certificado

---

### 11.5. Regla: Generación de DID

**Regla:** Todo equino registrado debe tener un DID soberano único en formato `did:hayate:{uuid-v4}`.

| Ejemplo | UUID Generado | DID Resultante | Resultado |
|---------|---------------|----------------|-----------|
| **Primera vez** | `550e8400-e29b-41d4-a716-446655440000` | `did:hayate:550e8400-e29b-41d4-a716-446655440000` | ✅ Aceptado |
| **Colisión (extremadamente rara)** | Mismo UUID | Retry con nuevo UUID | ✅ Aceptado tras retry |
| **Formato inválido** | `invalid-uuid` | Error de validación | ❌ Rechazado |

**Preguntas abiertas:**
- ¿Qué pasa si el DID resolver está caído? → Se genera DID offline y se publica después
- ¿Se puede cambiar el DID después? → No, es inmutable

---

## 12. Impact Mapping

### 12.1. Impact Map del UC01

```plantuml
@startuml UC01_Impact_Mapping
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Impact Mapping — UC01: Registrar Equino Identificado (疾風)

rectangle "🎯 Why: Objetivo de Negocio" as Why {
    rectangle "Digitalizar identidad equina\npara trazabilidad legal y bienestar animal" as Goal
}

rectangle "👥 Who: Actores" as Who {
    rectangle "Coordinadores de Santuario" as Coordinadores
    rectangle "Rescatistas" as Rescatistas
    rectangle "Veterinarios" as Veterinarios
    rectangle "Adoptantes" as Adoptantes
    rectangle "Donantes" as Donantes
    rectangle "Autoridades (SENASA)" as Autoridades
}

rectangle "💡 How: Impactos en Comportamiento" as How {
    rectangle "Registrar equinos con identidad verificable" as Impact1
    rectangle "Validar microchips con SENASA" as Impact2
    rectangle "Emitir Pasaportes de Vida con PQC" as Impact3
    rectangle "Compartir perfiles públicos con Publication Firewall" as Impact4
    rectangle "Auditar trazabilidad con KIZUSHI" as Impact5
}

rectangle "📦 What: Entregables" as What {
    rectangle "UC01: Registrar Equino Identificado" as UC01
    rectangle "Integración SENASA API" as SENASA
    rectangle "Generación de VCs con PQC" as VCs
    rectangle "Publication Firewall" as Firewall
    rectangle "Audit Trail en KIZUSHI" as Audit
}

Goal --> Coordinadores
Goal --> Rescatistas
Goal --> Veterinarios
Goal --> Adoptantes
Goal --> Donantes
Goal --> Autoridades

Coordinadores --> Impact1
Rescatistas --> Impact1
Veterinarios --> Impact1
Autoridades --> Impact2
Adoptantes --> Impact3
Donantes --> Impact4
Coordinadores --> Impact5

Impact1 --> UC01
Impact2 --> SENASA
Impact3 --> VCs
Impact4 --> Firewall
Impact5 --> Audit

note right of Goal
  **Metric:**
  - 500K equinos registrados en 5 años
  - 0 duplicados
  - 100% con DID soberano
  - 95% con microchip verificado
end note

@enduml
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Digitalizar identidad** | Coordinador | Registrar equinos con DID | UC01 | 500K equinos en 5 años |
| **Validar oficialmente** | Autoridad | Verificar microchips con SENASA | SENASA Integration | 95% verificados |
| **Emitir credenciales** | Adoptante | Recibir Pasaporte de Vida | VC Generation | 100% con VC |
| **Compartir públicamente** | Donante | Ver perfiles sanitizados | Publication Firewall | 80% perfiles públicos |
| **Auditar trazabilidad** | Coordinador | Consultar audit trail | KIZUSHI Audit | 100% eventos sellados |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```plantuml
@startuml UC01_DFD_Level0
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Flow Diagram Level 0 — UC01 (疾風)

entity "Coordinador" as Coord
entity "Rescatista" as Resc
entity "Veterinario" as Vet

process "HAYATE\nUMA Engine" as HAYATE

entity "SENASA" as SENASA
entity "Stud Books" as StudBook
entity "FEI" as FEI

Coord --> HAYATE : "Datos de equino"
Resc --> HAYATE : "Datos de equino (offline)"
Vet --> HAYATE : "Datos de equino"

HAYATE --> Coord : "DID + VC"
HAYATE --> Resc : "Confirmación de sync"
HAYATE --> Vet : "Historial completo"

HAYATE --> SENASA : "Verificación de microchip"
SENASA --> HAYATE : "Resultado de verificación"

HAYATE --> StudBook : "Verificación de UELN"
StudBook --> HAYATE : "Resultado de verificación"

HAYATE --> FEI : "Consulta de identificación"
FEI --> HAYATE : "Datos de competición"

@enduml
```

### 13.2. DFD Level 1 (Detailed)

```plantuml
@startuml UC01_DFD_Level1
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title Data Flow Diagram Level 1 — UC01 (疾風)

entity "Coordinador" as Coord

rectangle "1.0\nValidar Autenticación" as P1
rectangle "2.0\nValidar Input" as P2
rectangle "3.0\nVerificar Unicidad" as P3
rectangle "4.0\nGenerar Identidad" as P4
rectangle "5.0\nPersistir Datos" as P5
rectangle "6.0\nEmitir Eventos" as P6
rectangle "7.0\nSellar Criptográficamente" as P7

database "D1:\nPostgreSQL" as D1
database "D2:\nRedis Cache" as D2
queue "D3:\nKafka" as D3
database "D4:\nS3 WORM" as D4
database "D5:\nKIZUSHI" as D5

entity "SENASA" as SENASA
entity "StudBook" as StudBook

Coord --> P1 : "Token JWT"
P1 --> D2 : "Cache lookup"
D2 --> P1 : "Claims (cache hit)"
P1 --> P2 : "Claims válidos"

P2 --> P3 : "Datos validados"
P3 --> D1 : "Query unicidad"
D1 --> P3 : "Resultado"
P3 --> SENASA : "Verificar microchip"
SENASA --> P3 : "Resultado"
P3 --> StudBook : "Verificar UELN"
StudBook --> P3 : "Resultado"

P3 --> P4 : "Sin duplicados"
P4 --> D5 : "Publicar DID Document"
D5 --> P4 : "Confirmación"

P4 --> P5 : "DID generado"
P5 --> D1 : "INSERT equino, identificadores, propietario"
D1 --> P5 : "Confirmación"

P5 --> P6 : "Datos persistidos"
P6 --> D3 : "Publish EquinoRegistrado"
D3 --> P7 : "Evento"

P7 --> D5 : "Sellar con PQC + LTV"
D5 --> P7 : "ltv_archive_ref"
P7 --> D4 : "Store in WORM"
D4 --> P7 : "Confirmación"

P7 --> Coord : "HTTP 201 + EquinoResponse"

@enduml
```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen |
|-------|--------|---------|-------|------------|---------|
| **F01** | Coordinador | HAYATE | CrearEquinoCommand | Por registro | ~2KB |
| **F02** | HAYATE | PostgreSQL | INSERT statements | Por registro | ~5KB |
| **F03** | HAYATE | Kafka | CloudEvent EquinoRegistrado | Por registro | ~3KB |
| **F04** | HAYATE | KIZUSHI | Event sealing request | Por registro | ~10KB |
| **F05** | KIZUSHI | S3 WORM | LTV Archive | Por registro | ~50KB |
| **F06** | HAYATE | SENASA | Microchip verification | Por registro | ~1KB |
| **F07** | SENASA | HAYATE | Verification result | Por registro | ~2KB |
| **F08** | HAYATE | Coordinador | EquinoResponse | Por registro | ~5KB |

---

## 14. Matriz de Artefactos vs. Requisitos

### 14.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura |
|-----------|---------------|----------------|-------------|
| **C4 Context** | RF-001 a RF-078 | RNF-013 a RNF-020 | 100% |
| **C4 Containers** | RF-001 a RF-078 | RNF-001 a RNF-026 | 100% |
| **C4 Components** | RF-001 a RF-078 | RNF-001 a RNF-064 | 100% |
| **C4 Code** | RF-001 a RF-078 | RNF-048 a RNF-056 | 100% |
| **Event Storming** | RF-033 a RF-047 | RNF-018, RNF-019 | 60% |
| **User Journey** | RF-048 a RF-059 | RNF-038 a RNF-047 | 40% |
| **Domain Storytelling** | RF-001 a RF-078 | RNF-001 a RNF-064 | 100% |
| **Example Mapping** | RF-001 a RF-017 | RNF-031 | 30% |
| **Impact Mapping** | RF-001 a RF-078 | RNF-001 a RNF-064 | 100% |
| **Data Flow** | RF-001 a RF-078 | RNF-027 a RNF-037 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ |
| **Domain Storytelling** | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ |
| **Example Mapping** | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| **Impact Mapping** | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ✅ |
| **Data Flow** | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ |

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
| **Data Flow** | `05_Data_Dictionary.md` (estructura de datos) |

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
| **Data Flow** | `10_Privacy_Retention_LegalHold.md` (privacidad de datos) |

### 15.3. Matriz de Trazabilidad Completa

| Artefacto | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-----------|-----|------|--------|------|---------|-------|
| **C4 Context** | RF-001 a RF-078 | RNF-013 a RNF-020 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-078 | RNF-001 a RNF-026 | — | — | — | — |
| **C4 Components** | RF-001 a RF-078 | RNF-001 a RNF-064 | — | — | — | — |
| **C4 Code** | RF-001 a RF-078 | RNF-048 a RNF-056 | — | — | — | — |
| **Event Storming** | RF-033 a RF-047 | RNF-018, RNF-019 | — | — | EquinoRegistrado | UMA-01-T-I-08 |
| **User Journey** | RF-048 a RF-059 | RNF-038 a RNF-047 | — | POST /v1/equinos | — | UMA-01-T-E-01 |
| **Domain Storytelling** | RF-001 a RF-078 | RNF-001 a RNF-064 | BR-UMA-001 a BR-UMA-035 | POST /v1/equinos | EquinoRegistrado | UMA-01-T-* |
| **Example Mapping** | RF-001 a RF-017 | RNF-031 | BR-UMA-001 a BR-UMA-010 | POST /v1/equinos | — | UMA-01-T-U-01 a 10 |
| **Impact Mapping** | RF-001 a RF-078 | RNF-001 a RNF-064 | — | POST /v1/equinos | EquinoRegistrado | — |
| **Data Flow** | RF-001 a RF-078 | RNF-027 a RNF-037 | — | POST /v1/equinos | EquinoRegistrado | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-001: C4 Model sobre UML Deployment Diagram

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de visualizar arquitectura a múltiples niveles de abstracción para diferentes audiencias.
- **Decisión:** Usar C4 Model (4 niveles) en lugar de UML Deployment Diagram único.
- **Consecuencias:**
  - ✅ Múltiples perspectivas para diferentes stakeholders
  - ✅ Progressive disclosure de complejidad
  - ✅ Herramientas maduras (Structurizr, PlantUML)
  - ⚠️ Requiere mantener 4 diagramas sincronizados
  - ⚠️ Curva de aprendizaje para equipo
  - ⚠️ Posible inconsistencia entre niveles

### 16.2. ADR-MA-002: Event Storming para Descubrimiento de Eventos

- **Estado**: ✅ Accepted
- **Contexto:** Los eventos de dominio son críticos para event sourcing y audit trail, pero difíciles de identificar solo con análisis de requisitos.
- **Decisión:** Usar Event Storming workshop para descubrir eventos, comandos, agregados y políticas.
- **Consecuencias:**
  - ✅ Descubrimiento colaborativo de eventos
  - ✅ Identificación de hotspots y problemas
  - ✅ Alineación entre negocio y tech
  - ⚠️ Requiere tiempo de workshop (4-8 horas)
  - ⚠️ Necesita facilitador experto
  - ⚠️ Resultados pueden ser subjetivos

### 16.3. ADR-MA-003: User Journey Map para UX

- **Estado**: ✅ Accepted
- **Contexto:** Los wireframes no capturan la experiencia emocional del usuario a lo largo del tiempo.
- **Decisión:** Crear User Journey Maps para cada persona (Coordinador, Rescatista, Veterinario).
- **Consecuencias:**
  - ✅ Visión holística de la experiencia
  - ✅ Identificación de pain points y oportunidades
  - ✅ Empathy con usuarios
  - ⚠️ Requiere research con usuarios reales
  - ⚠️ Puede ser subjetivo sin datos
  - ⚠️ Necesita actualización constante

### 16.4. ADR-MA-004: Domain Storytelling para Lenguaje Ubicuo

- **Estado**: ✅ Accepted
- **Contexto:** El lenguaje técnico y de negocio suelen divergir, causando malentendidos.
- **Decisión:** Usar Domain Storytelling para crear historias de dominio con lenguaje ubicuo.
- **Consecuencias:**
  - ✅ Lenguaje común entre negocio y tech
  - ✅ Historias comprensibles para no-técnicos
  - ✅ Validación de modelo de dominio
  - ⚠️ Requiere colaboración con domain experts
  - ⚠️ Tiempo para crear historias
  - ⚠️ Puede ser redundante con casos de uso

### 16.5. ADR-MA-005: Example Mapping para Reglas de Negocio

- **Estado**: ✅ Accepted
- **Contexto:** Las reglas de negocio abstractas son difíciles de implementar y testear sin ejemplos concretos.
- **Decisión:** Usar Example Mapping para crear ejemplos concretos de cada regla de negocio.
- **Consecuencias:**
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD
  - ✅ Detección temprana de ambigüedades
  - ⚠️ Requiere tiempo de workshop
  - ⚠️ Puede generar muchos ejemplos
  - ⚠️ Necesita mantenimiento con cambios de reglas

### 16.6. ADR-MA-006: Impact Mapping para Alineación con Negocio

- **Estado**: ✅ Accepted
- **Contexto:** Las funcionalidades técnicas deben estar alineadas con objetivos de negocio medibles.
- **Decisión:** Usar Impact Mapping para conectar UC01 con objetivos de negocio y métricas.
- **Consecuencias:**
  - ✅ Alineación clara con objetivos de negocio
  - ✅ Métricas de éxito definidas
  - ✅ Priorización basada en impacto
  - ⚠️ Requiere participación de business stakeholders
  - ⚠️ Puede cambiar con pivots de negocio
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-007: Data Flow Diagram para Privacidad

- **Estado**: ✅ Accepted
- **Contexto:** La privacidad y seguridad requieren entender cómo fluyen los datos entre componentes.
- **Decisión:** Usar Data Flow Diagrams para documentar flujos de datos críticos y puntos de control.
- **Consecuencias:**
  - ✅ Visibilidad de flujos de datos sensibles
  - ✅ Identificación de puntos de control de privacidad
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios de arquitectura
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con security team

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-MA-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Living documentation + CI/CD validation | Tech Lead |
| **RISK-MA-002** | Event Storming sin participación de negocio | 3 | 4 | 12 | Workshop obligatorio con PO + domain experts | Product Owner |
| **RISK-MA-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research + usability testing | UX Designer |
| **RISK-MA-004** | Example Mapping genera demasiados ejemplos | 3 | 2 | 6 | Priorización de ejemplos críticos | QA Lead |
| **RISK-MA-005** | Impact Mapping no se revisa periódicamente | 2 | 3 | 6 | Review trimestral con stakeholders | Product Owner |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos que los artefactos visualizan |
| `02_Use_Case_Diagram.md` | Actores y casos de uso |
| `03_Activity_Diagram.md` | Flujos de actividad |
| `04_Initial_Domain_Model.md` | Modelo de dominio |
| `05_State_Machine_Diagram.md` | Máquina de estados |
| `06_Robustness_Diagram.md` | Componentes BCE |
| `07_Sequence_Diagram.md` | Interacciones |
| `08_Final_Class_Design.md` | Diseño de clases |
| `12_UX_Flows_and_Wireframes.md` | Flujos UX |
| `13_Test_Strategy_and_Acceptance.md` | Tests basados en ejemplos |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Product_Vision.md` | Objetivos de negocio para Impact Mapping |
| `Stakeholder_Map.md` | Actores para User Journey |
| `09_Cryptographic_Standards.md` | PQC + LTV en Event Storming |
| `10_AI_Ethics_Standards.md` | ML en Event Storming |
| `11_Privacy_Framework.md` | Privacidad en Data Flow |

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

---

## 19. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, User Journey Maps (3 personas), Domain Storytelling (5 historias), Example Mapping (5 reglas), Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 7 ADRs y 5 riesgos |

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

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-01. Acceso obligatorio para Product Owners, UX Designers, Business Analysts y Domain Architects.</i>
</div>