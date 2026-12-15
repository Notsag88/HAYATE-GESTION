# 09_Modern_Artifacts — Artefactos Modernos de Diseño del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Artefactos Modernos de Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Tech Leads, Product Owners, Business Analysts, UX Designers y auditores de arquitectura  
> **Estándar de Referencia:** C4 Model (Simon Brown), Event Storming (Alberto Brandolini), User Journey Mapping, Domain Storytelling, Example Mapping, Impact Mapping, ISO/IEC/IEEE 29148  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías y Estándares Aplicados](#2-metodologías-y-estándares-aplicados)
- [3. Principios de Artefactos Modernos](#3-principios-de-artefactos-modernos)
- [4. C4 Model — Diagrama de Contexto (Level 1)](#4-c4-model--diagrama-de-contexto-level-1)
- [5. C4 Model — Diagrama de Contenedores (Level 2)](#5-c4-model--diagrama-de-contenedores-level-2)
- [6. C4 Model — Diagrama de Componentes (Level 3)](#6-c4-model--diagrama-de-componentes-level-3)
- [7. C4 Model — Diagrama de Código (Level 4)](#7-c4-model--diagrama-de-código-level-4)
- [8. Event Storming del UC02](#8-event-storming-del-uc02)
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

Este **Modern Artifacts** documento complementa el diseño tradicional UML con **artefactos modernos de diseño de software** para el caso de uso **UMA-02: Registrar Equino No Identificado (NN)**. Incluye **C4 Model** (4 niveles de abstracción), **Event Storming**, **User Journey Mapping**, **Domain Storytelling**, **Example Mapping**, **Impact Mapping** y **Data Flow Diagrams** para proporcionar una visión holística y multidisciplinaria del sistema, con énfasis en las particularidades únicas de este UC:

- **Offline-first** con KIDŌ para rescatistas en campo
- **Foto obligatoria** con EXIF sanitization automática
- **Ubicación generalizada** (nunca coordenadas exactas)
- **DID provisional** con prefijo "nn"
- **Código de caso NN** secuencial por año
- **Deadline de regularización** de 90 días con 4 alertas escalonadas
- **Vinculación opcional con denuncias** y Legal Hold automático
- **Condición del equino** (Buena/Regular/Mala/Crítica) con alertas de emergencia

### 1.2. Propósito

1. **Visualizar arquitectura** a múltiples niveles de abstracción (C4 Model)
2. **Descubrir eventos de dominio** y flujos de negocio (Event Storming)
3. **Mapear experiencia de usuario** completa para 3 personas (User Journey)
4. **Contar historias de dominio** con lenguaje ubicuo (Domain Storytelling)
5. **Ejemplificar reglas de negocio** específicas de UC02 con casos concretos (Example Mapping)
6. **Alinear objetivos de negocio** con funcionalidades (Impact Mapping)
7. **Documentar flujo de datos** incluyendo datos sensibles y offline (Data Flow)
8. **Facilitar comunicación** entre stakeholders técnicos y no técnicos
9. **Servir como herramienta** de descubrimiento y validación
10. **Complementar diagramas UML** tradicionales con perspectivas modernas
11. **Documentar consideraciones de privacidad** (GDPR Art. 25, EXIF, ubicación)
12. **Modelar resiliencia offline** con KIDŌ, CRDTs y SQLCipher

### 1.3. Alcance

Este documento cubre:

- ✅ **C4 Model completo** (4 niveles: Context, Container, Component, Code)
- ✅ **Event Storming** con comandos, eventos, agregados, políticas, read models, hotspots
- ✅ **User Journey Map** con 3 personas (Rescatista, Coordinador, Veterinario) y sus flujos completos
- ✅ **Domain Storytelling** con 6 historias de dominio específicas de UC02
- ✅ **Example Mapping** con 8 ejemplos de reglas de negocio específicas
- ✅ **Impact Mapping** con objetivos, actores, impactos y entregables
- ✅ **Data Flow Diagram** con flujos de datos críticos incluyendo offline
- ✅ **Matriz de artefactos** vs. requisitos
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **12 ADRs** específicos de artefactos modernos
- ✅ **10 riesgos** específicos
- ✅ **Referencias cruzadas** completas

### 1.4. No Alcance

- ❌ Diagramas UML tradicionales (→ documentos 02-08)
- ❌ Implementación de código (→ repositorio)
- ❌ Configuración de infraestructura (→ `Integration_Guide.md`)
- ❌ Tests detallados (→ `13_Test_Strategy_and_Acceptance.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente**: 80 RFs + 71 RNFs |
| `02_Use_Case_Diagram.md` | **Complementa**: actores y casos de uso |
| `03_Activity_Diagram.md` | **Complementa**: flujos de actividad |
| `04_Initial_Domain_Model.md` | **Complementa**: modelo de dominio |
| `05_State_Machine_Diagram.md` | **Complementa**: máquina de estados |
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
| **MA11** | **Privacy by Design** | Privacidad integrada desde el diseño | EXIF sanitization, location generalization |
| **MA12** | **Offline-First Awareness** | Operación sin conectividad modelada | KIDŌ, CRDTs, SQLCipher |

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
| **Privacidad** | No considerada | Privacy by Design explícito |
| **Offline** | No modelado | Offline-first explícito |

---

## 4. C4 Model — Diagrama de Contexto (Level 1)

### 4.1. Diagrama de Contexto

```plantuml
@startuml UC02_C4_Context
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam shadowing false

title C4 Level 1: System Context — UC02 (疾風)

actor "Rescatista\n[Registra equinos NN en campo, incluso offline]" as rescatista <<Person>>
actor "Coordinador de Santuario\n[Registra equinos NN desde oficina]" as coordinador <<Person>>
actor "Veterinario de Guardia\n[Registra equinos NN en emergencias]" as veterinario <<Person>>
actor "Denunciante Anónimo\n[Reporta maltrato animal con identidad protegida]" as denunciante <<Person>>

rectangle "SENASA\n[Registro oficial y regularización de equinos]" as senasa <<External System>> #E0E0E0
rectangle "Stud Books\n[Registros genealógicos oficiales]" as studbook <<External System>> #E0E0E0
rectangle "HOUSHI\n[Sistema de denuncias y expedientes judiciales]" as houshi <<External System>> #E0E0E0
rectangle "RESCUE\n[Sistema de operativos de rescate]" as rescue <<External System>> #E0E0E0

rectangle "HAYATE\n(Incluye motor UMA + KIDŌ)\n[Sistema de Gestión Equina Premium con offline-first]" as hayate <<System>> #BBDEFB

rescatista --> hayate : "Registra equinos NN\n(offline-first con KIDŌ)"
coordinador --> hayate : "Registra equinos NN\n(desde oficina)"
veterinario --> hayate : "Registra equinos NN\n(en emergencias)"
denunciante --> houshi : "Reporta maltrato"
houshi --> hayate : "Vincula denuncia\n(opcional con Legal Hold)"

hayate --> senasa : "Notifica equinos NN\nno regularizados"
hayate --> studbook : "Consulta UELN"
hayate --> houshi : "Vincula denuncias"
hayate --> rescue : "Crea tickets de emergencia\n(si condición crítica)"

note right of hayate
  **Motor UMA + KIDŌ:**
  - Identidad provisional (DID nn)
  - Foto obligatoria con EXIF sanitizado
  - Ubicación generalizada (privacy)
  - Deadline 90 días + 4 alertas
  - Offline-first con CRDTs
  - Legal Hold automático
end note

@enduml
```

### 4.2. Descripción de Elementos

| Elemento | Tipo | Descripción | Responsabilidades |
|----------|------|-------------|-------------------|
| **Rescatista** | Person | Operador de campo que encuentra equinos sin identificación | Registrar equinos NN rápidamente, incluso sin conectividad |
| **Coordinador de Santuario** | Person | Responsable de la operación diaria del santuario | Registrar equinos NN que ingresan al santuario |
| **Veterinario de Guardia** | Person | Profesional clínico que atiende equinos en emergencias | Registrar equinos NN en estado crítico |
| **Denunciante Anónimo** | Person | Persona que reporta maltrato animal | Proveer información de denuncia con identidad protegida |
| **SENASA** | External System | Servicio Nacional de Sanidad y Calidad Agroalimentaria | Notificación de equinos NN no regularizados tras 90 días |
| **Stud Books** | External System | Registros genealógicos oficiales | Validación de UELN (opcional para NN) |
| **HOUSHI** | External System | Sistema de denuncias y expedientes judiciales | Vinculación de denuncias con Legal Hold automático |
| **RESCUE** | External System | Sistema de operativos de rescate | Creación de tickets de emergencia para condición crítica |
| **HAYATE** | Software System | Sistema de Gestión Equina Premium con motor UMA + KIDŌ | Gestionar identidad provisional, foto, ubicación generalizada, deadline, alertas, Legal Hold |

### 4.3. Relaciones y Flujos

| Origen | Destino | Relación | Frecuencia | Protocolo |
|--------|---------|----------|------------|-----------|
| **Rescatista** | HAYATE | Registra equinos NN | Diaria | HTTPS + Mobile (KIDŌ offline) |
| **Coordinador** | HAYATE | Registra equinos NN | Semanal | HTTPS + Web |
| **Veterinario** | HAYATE | Registra equinos NN en emergencias | Baja | HTTPS + Tablet |
| **Denunciante** | HOUSHI | Reporta maltrato | Variable | HTTPS + Web |
| **HOUSHI** | HAYATE | Vincula denuncia | Variable | REST API |
| **HAYATE** | SENASA | Notifica equinos NN no regularizados | Cada 90 días | REST API |
| **HAYATE** | Stud Books | Consulta UELN | Por registro | REST API |
| **HAYATE** | RESCUE | Crea ticket de emergencia | Si condición crítica | Event-driven |

### 4.4. Límites del Sistema

**Incluido en HAYATE (Motor UMA + KIDŌ):**
- Registro de equinos NN con foto obligatoria
- Generación de DID provisional (`did:hayate:nn:{uuid}`)
- Generación de código de caso NN (`NN-YYYY-NNNNN`)
- Sanitización automática de EXIF
- Generalización automática de ubicación
- Cálculo de deadline de regularización (90 días)
- Programación de 4 alertas escalonadas
- Vinculación opcional con denuncias
- Activación automática de Legal Hold
- Operación offline-first con KIDŌ
- Sync con CRDTs cuando hay conectividad
- Sellado criptográfico con PQC + LTV

**Excluido de HAYATE (otros motores/sistemas):**
- Regularización de NN a identificado (→ **UMA-03**)
- Historia clínica veterinaria (→ **VITA**)
- Operativos de rescate completos (→ **RESCUE**)
- Planes de rehabilitación (→ **KAIFUKU**)
- Proceso de adopción (→ **MATCH**)
- Certificación de fallecimiento (→ **MEMORIA**)
- Gestión de denuncias (→ **HOUSHI**)

---

## 5. C4 Model — Diagrama de Contenedores (Level 2)

### 5.1. Diagrama de Contenedores

```plantuml
@startuml UC02_C4_Containers
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title C4 Level 2: Containers — UC02 (疾風)

actor "Rescatista" as rescatista <<Person>>
actor "Coordinador de Santuario" as coordinador <<Person>>
actor "Veterinario de Guardia" as veterinario <<Person>>

rectangle "HAYATE System" as hayate <<System Boundary>> #F8FAFC {
    rectangle "Mobile App\n(KIDŌ Offline)\n[React Native + KIDŌ Engine]\nApp offline-first para rescatistas con SQLCipher y CRDTs" as mobileapp <<Container>> #BBDEFB
    rectangle "Web Application\n[React, TypeScript]\nInterfaz web para coordinadores y veterinarios" as webapp <<Container>> #BBDEFB
    rectangle "API Gateway\n[NestJS, TypeScript]\nREST API para registro de equinos NN" as api <<Container>> #BBDEFB
    rectangle "UMA Engine\n[Node.js, TypeScript]\nMotor de identidad equina con foco en NN" as uma <<Container>> #90CAF9
    rectangle "KIDŌ Engine\n[TypeScript, CRDTs]\nMotor offline-first con sync diferido" as kido <<Container>> #BBDEFB
    rectangle "SHUGO IAM\n[Go, OAuth 2.0]\nAutenticación y autorización" as shugo <<Container>> #BBDEFB
    rectangle "KIZUSHI\n[Rust, gRPC]\nAudit trail con PQC + LTV" as kizushi <<Container>> #BBDEFB
    rectangle "HITO\n[Node.js, TypeScript]\nGestión de actores humanos y equipos" as hito <<Container>> #BBDEFB
    rectangle "NOTIFY\n[Node.js, TypeScript]\nNotificaciones y alertas escalonadas" as notify <<Container>> #BBDEFB
    rectangle "HOUSHI\n[Node.js, TypeScript]\nGestión de denuncias y Legal Hold" as houshi <<Container>> #BBDEFB
    rectangle "RESCUE\n[Node.js, TypeScript]\nGestión de operativos de rescate" as rescue <<Container>> #BBDEFB
    database "PostgreSQL\n[PostgreSQL 15+]\nBase de datos principal con RLS" as postgres <<Database>> #E3F2FD
    database "Redis\n[Redis 7+]\nCache y sesiones" as redis <<Database>> #E3F2FD
    database "Apache Kafka\n[Kafka 3.5+]\nEvent streaming" as kafka <<Database>> #E3F2FD
    database "S3 WORM\n[AWS S3]\nAlmacenamiento inmutable de fotos y documentos" as s3 <<Database>> #E3F2FD
    database "SQLCipher Local\n[SQLite + AES-256]\nAlmacenamiento local cifrado en dispositivo" as sqlcipher <<Database>> #E3F2FD
}

rectangle "SENASA API" as senasa <<External System>> #E0E0E0
rectangle "Stud Book API" as studbook <<External System>> #E0E0E0

rescatista --> mobileapp : "HTTPS + BLE"
coordinador --> webapp : "HTTPS"
veterinario --> webapp : "HTTPS"
mobileapp --> api : "HTTPS (online)"
mobileapp --> kido : "Local (offline)"
webapp --> api : "HTTPS"
api --> uma : "gRPC"
uma --> kido : "Sync data"
uma --> shugo : "HTTPS"
uma --> kizushi : "gRPC"
uma --> hito : "HTTPS"
uma --> notify : "Kafka"
uma --> houshi : "HTTPS"
uma --> rescue : "Kafka"
uma --> postgres : "SQL"
uma --> redis : "Redis Protocol"
uma --> kafka : "Kafka Protocol"
uma --> s3 : "HTTPS"
uma --> senasa : "HTTPS"
uma --> studbook : "HTTPS"
kido --> sqlcipher : "Local I/O"

note right of mobileapp
  **KIDŌ Offline:**
  - SQLCipher encryption
  - CRDTs (Yjs/Automerge)
  - Sync queue (FIFO)
  - Device certificate
  - Max 500MB local
end note

note right of uma
  **UMA Engine:**
  - RegistrationCoordinator
  - PhotoValidator
  - EXIFSanitizer
  - LocationGeneralizer
  - DeadlineCalculator
  - AlertScheduler
end note

@enduml
```

### 5.2. Descripción de Contenedores

| Contenedor | Tecnología | Responsabilidad | SLA | Offline |
|------------|-----------|-----------------|-----|---------|
| **Mobile App (KIDŌ)** | React Native + KIDŌ Engine | App offline-first para rescatistas | 99.5% uptime | ✅ Sí |
| **Web Application** | React, TypeScript, Next.js | Interfaz web para coordinadores y veterinarios | 99.9% uptime | ❌ No |
| **API Gateway** | NestJS, TypeScript, Kong | REST API, rate limiting, auth | 99.99% uptime | ❌ No |
| **UMA Engine** | Node.js, TypeScript, DDD | Lógica de negocio de identidad NN | 99.99% uptime | ❌ No |
| **KIDŌ Engine** | TypeScript, CRDTs (Yjs/Automerge) | Motor offline-first con sync diferido | 99.9% uptime | ✅ Sí |
| **SHUGO IAM** | Go, OAuth 2.0, OIDC | Autenticación y autorización | 99.99% uptime | ❌ No |
| **KIZUSHI** | Rust, gRPC, PQC | Audit trail inmutable con sellado criptográfico | 99.99% uptime | ❌ No |
| **HITO** | Node.js, TypeScript | Gestión de actores humanos, equipos de rescate | 99.9% uptime | ❌ No |
| **NOTIFY** | Node.js, TypeScript | Notificaciones y alertas escalonadas (4 alertas) | 99.5% uptime | ❌ No |
| **HOUSHI** | Node.js, TypeScript | Gestión de denuncias y Legal Hold | 99.5% uptime | ❌ No |
| **RESCUE** | Node.js, TypeScript | Gestión de operativos de rescate, tickets de emergencia | 99.5% uptime | ❌ No |
| **PostgreSQL** | PostgreSQL 15+ | Base de datos principal ACID con RLS | 99.99% uptime | ❌ No |
| **Redis** | Redis 7+ | Cache, sesiones, rate limiting | 99.9% uptime | ❌ No |
| **Apache Kafka** | Kafka 3.5+ | Event streaming, at-least-once delivery | 99.99% uptime | ❌ No |
| **S3 WORM** | AWS S3 Object Lock | Almacenamiento inmutable de fotos y documentos | 99.999999999% durability | ❌ No |
| **SQLCipher Local** | SQLite + AES-256 | Almacenamiento local cifrado en dispositivo | Device-dependent | ✅ Sí |

### 5.3. Relaciones entre Contenedores

| Origen | Destino | Protocolo | Frecuencia | Datos | Offline |
|--------|---------|-----------|------------|-------|---------|
| **Mobile App** | API Gateway | HTTPS | Por sync | JSON + binary | ❌ |
| **Mobile App** | KIDŌ Engine | Local IPC | Continua | Encrypted data | ✅ |
| **Web App** | API Gateway | HTTPS | Por request | JSON | ❌ |
| **API Gateway** | UMA Engine | gRPC | Por request | Protobuf | ❌ |
| **UMA Engine** | KIDŌ Engine | gRPC | Por sync | Sync data | ❌ |
| **UMA Engine** | SHUGO IAM | HTTPS | Por request | JWT, OIDC | ❌ |
| **UMA Engine** | KIZUSHI | gRPC | Por evento | Protobuf | ❌ |
| **UMA Engine** | HITO | HTTPS | Por request | JSON | ❌ |
| **UMA Engine** | NOTIFY | Kafka | Por evento | CloudEvents | ❌ |
| **UMA Engine** | HOUSHI | HTTPS | Por denuncia | JSON | ❌ |
| **UMA Engine** | RESCUE | Kafka | Por emergencia | CloudEvents | ❌ |
| **UMA Engine** | PostgreSQL | SQL | Por transacción | SQL | ❌ |
| **UMA Engine** | Redis | Redis Protocol | Por cache | Binary | ❌ |
| **UMA Engine** | Kafka | Kafka Protocol | Por evento | Avro/JSON | ❌ |
| **UMA Engine** | S3 WORM | HTTPS | Por foto/documento | Binary | ❌ |
| **UMA Engine** | SENASA | HTTPS | Por notificación | JSON | ❌ |
| **UMA Engine** | Stud Book | HTTPS | Por validación | JSON | ❌ |
| **KIDŌ Engine** | SQLCipher | Local I/O | Por operación | Encrypted | ✅ |

---

## 6. C4 Model — Diagrama de Componentes (Level 3)

### 6.1. Diagrama de Componentes del UMA Engine

```plantuml
@startuml UC02_C4_Components
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam shadowing false

title C4 Level 3: Components — UMA Engine + KIDŌ (疾風)

rectangle "UMA Engine" as uma <<Container Boundary>> #F8FAFC {
    component "Registration\nCoordinator\n[TypeScript]\nOrquesta el flujo de registro NN" as regcoord <<Component>> #BBDEFB
    component "Authentication\nValidator\n[TypeScript]\nValida tokens JWT con SHUGO" as authval <<Component>> #BBDEFB
    component "Authorization\nValidator\n[TypeScript]\nValida permisos RBAC/ABAC/ReBAC" as authzval <<Component>> #BBDEFB
    component "Photo\nValidator\n[TypeScript]\nValida formato y tamaño de foto" as photoval <<Component>> #BBDEFB
    component "EXIF\nSanitizer\n[TypeScript]\nElimina metadatos EXIF sensibles" as exifsan <<Component>> #BBDEFB
    component "Location\nGeneralizer\n[TypeScript]\nConvierte coords a ciudad/región" as locgen <<Component>> #BBDEFB
    component "Descripcion\nValidator\n[TypeScript]\nValida descripción física" as descval <<Component>> #BBDEFB
    component "Equipo\nValidator\n[TypeScript]\nValida equipo de rescate con HITO" as equipoval <<Component>> #BBDEFB
    component "Condicion\nValidator\n[TypeScript]\nValida condición del equino" as condval <<Component>> #BBDEFB
    component "DID\nGenerator\n[TypeScript]\nGenera DID provisional" as didgen <<Component>> #BBDEFB
    component "CodigoCaso\nGenerator\n[TypeScript]\nGenera código NN-YYYY-NNNNN" as codigogen <<Component>> #BBDEFB
    component "Deadline\nCalculator\n[TypeScript]\nCalcula deadline + 4 alertas" as deadlinecalc <<Component>> #BBDEFB
    component "Alert\nScheduler\n[TypeScript]\nPrograma alertas escalonadas" as alertsched <<Component>> #BBDEFB
    component "Persistence\nManager\n[TypeScript]\nPersiste datos en PostgreSQL" as persistmgr <<Component>> #BBDEFB
    component "Event\nPublisher\n[TypeScript]\nPublica eventos en Kafka" as eventpub <<Component>> #BBDEFB
    component "Sealing\nManager\n[TypeScript]\nSella eventos con PQC + LTV" as sealmgr <<Component>> #BBDEFB
    component "Sync\nManager\n[TypeScript]\nSincroniza datos offline" as syncmgr <<Component>> #BBDEFB
    component "Denuncia\nLinker\n[TypeScript]\nVincula denuncia + Legal Hold" as denuncialink <<Component>> #BBDEFB

    component "EquinoNN\nAggregate\n[TypeScript]\nAggregate Root del dominio" as equinonn <<Component>> #C8E6C9
    component "FotoReseña\nEntity\n[TypeScript]\nEntity de fotos" as foto <<Component>> #C8E6C9
    component "Ubicacion\nGeneralizada\n[TypeScript]\nEntity de ubicación" as ubicacion <<Component>> #C8E6C9
    component "EquipoRescate\nEntity\n[TypeScript]\nEntity de equipos" as equipo <<Component>> #C8E6C9
    component "DenunciaAsociada\nEntity\n[TypeScript]\nEntity de denuncias" as denuncia <<Component>> #C8E6C9

    component "DIDProvisional\nVO\n[TypeScript]\nVO DID provisional" as didprov <<Component>> #FFF9C4
    component "CodigoCasoNN\nVO\n[TypeScript]\nVO código de caso" as codigo <<Component>> #FFF9C4
    component "CondicionEquino\nVO\n[TypeScript]\nVO condición" as condicion <<Component>> #FFF9C4
    component "EdadAproximada\nVO\n[TypeScript]\nVO edad aproximada" as edad <<Component>> #FFF9C4
    component "DeadlineRegularizacion\nVO\n[TypeScript]\nVO deadline 90 días" as deadline <<Component>> #FFF9C4
    component "AlertaRegularizacion\nVO\n[TypeScript]\nVO alertas escalonadas" as alerta <<Component>> #FFF9C4
    component "FirmaHibrida\nVO\n[TypeScript]\nVO firma PQC" as firma <<Component>> #FFF9C4
    component "OfflineSyncStatus\nVO\n[TypeScript]\nVO estado de sync" as syncstatus <<Component>> #FFF9C4
}

rectangle "KIDŌ Engine" as kido <<Container Boundary>> #F8FAFC {
    component "KIDŌ Core\n[TypeScript]\nMotor offline-first" as kidoengine <<Component>> #E1BEE7
    component "SQLCipher\n[C + AES-256]\nAlmacenamiento local cifrado" as sqlcipher <<Component>> #E1BEE7
    component "CRDTs\n[Yjs/Automerge]\nResolución de conflictos" as crdts <<Component>> #E1BEE7
    component "Sync Queue\n[TypeScript]\nCola FIFO de eventos pending" as syncqueue <<Component>> #E1BEE7
    component "Device Certificate\n[X.509]\nAutenticación de dispositivo" as devicecert <<Component>> #E1BEE7
}

rectangle "API Gateway\n[NestJS]" as api <<Container>> #E3F2FD
rectangle "SHUGO IAM\n[Go]" as shugo <<Container>> #E3F2FD
rectangle "KIZUSHI\n[Rust]" as kizushi <<Container>> #E3F2FD
rectangle "HITO\n[Node.js]" as hito <<Container>> #E3F2FD
rectangle "NOTIFY\n[Node.js]" as notify <<Container>> #E3F2FD
rectangle "HOUSHI\n[Node.js]" as houshi <<Container>> #E3F2FD
rectangle "RESCUE\n[Node.js]" as rescue <<Container>> #E3F2FD
database "PostgreSQL\n[PostgreSQL 15+]" as postgres <<Database>> #E3F2FD
database "Apache Kafka\n[Kafka 3.5+]" as kafka <<Database>> #E3F2FD
database "S3 WORM\n[AWS S3]" as s3 <<Database>> #E3F2FD
rectangle "SENASA API" as senasa <<External System>> #E0E0E0
rectangle "Stud Book API" as studbook <<External System>> #E0E0E0

api --> regcoord : "registerEquinoNN(command)"
regcoord --> authval : "validateToken(token)"
regcoord --> authzval : "checkPermission(claims)"
regcoord --> photoval : "validatePhoto(photo)"
photoval --> exifsan : "sanitizeEXIF(photo)"
regcoord --> locgen : "generalizeLocation(coords)"
regcoord --> descval : "validateDescripcion(desc)"
regcoord --> equipoval : "validateEquipo(equipoId)"
regcoord --> condval : "validateCondicion(condicion)"
regcoord --> didgen : "generateDIDProvisional()"
regcoord --> codigogen : "generateCodigoCaso()"
regcoord --> deadlinecalc : "calculateDeadline(fechaRegistro)"
deadlinecalc --> alertsched : "scheduleAlerts(alertas)"
regcoord --> persistmgr : "persistEquinoNN(equinoNN)"
regcoord --> eventpub : "publishEvent(event)"
regcoord --> sealmgr : "sealEvent(event)"
regcoord --> syncmgr : "syncOffline(data)"
regcoord --> denuncialink : "linkDenuncia(equinoNN, denuncia)"

authval --> shugo : "introspectToken(token)"
authzval --> shugo : "evaluatePolicies(claims)"
equipoval --> hito : "validateEquipo(equipoId)"
didgen --> kizushi : "publishDIDDocument(did)"
persistmgr --> postgres : "INSERT/UPDATE"
eventpub --> kafka : "publish(topic, event)"
sealmgr --> kizushi : "sealEvent(event)"
sealmgr --> s3 : "storeInWORM(archive)"
alertsched --> notify : "sendAlerts(alertas)"
denuncialink --> houshi : "validateDenuncia(numero)"
condval --> rescue : "createEmergencyTicket(equinoNNId)"
locgen --> senasa : "validateLocation(city)"
locgen --> studbook : "validateLocation(region)"

syncmgr --> kidoengine : "syncPendingData()"
kidoengine --> sqlcipher : "saveLocal(data)"
kidoengine --> crdts : "resolveConflicts(local, remote)"
kidoengine --> syncqueue : "enqueueForSync(data)"
syncqueue --> regcoord : "submitSyncData(data)"
kidoengine --> devicecert : "authenticateDevice()"

@enduml
```

### 6.2. Descripción de Componentes

| Componente | Responsabilidad | Dependencias | SLA | Offline |
|------------|-----------------|--------------|-----|---------|
| **Registration Coordinator** | Orquestar flujo completo de registro NN | Todos los demás componentes | < 1500ms total | ❌ |
| **Authentication Validator** | Validar autenticación con SHUGO | SHUGO IAM | < 50ms | ❌ |
| **Authorization Validator** | Validar permisos RBAC/ABAC/ReBAC | SHUGO IAM | < 50ms | ❌ |
| **Photo Validator** | Validar formato y tamaño de foto | — | < 50ms | ✅ |
| **EXIF Sanitizer** | Eliminar metadatos EXIF sensibles | — | < 100ms | ✅ |
| **Location Generalizer** | Convertir coordenadas a ciudad/región | SENASA, Stud Book | < 50ms | ✅ |
| **Descripcion Validator** | Validar descripción física | — | < 10ms | ✅ |
| **Equipo Validator** | Validar equipo de rescate con HITO | HITO | < 100ms | ❌ |
| **Condicion Validator** | Validar condición del equino | — | < 5ms | ✅ |
| **DID Generator** | Generar DID provisional soberano | KIZUSHI | < 150ms | ✅ |
| **CodigoCaso Generator** | Generar código único NN-YYYY-NNNNN | PostgreSQL | < 10ms | ✅ |
| **Deadline Calculator** | Calcular deadline de 90 días + 4 alertas | — | < 50ms | ✅ |
| **Alert Scheduler** | Programar alertas escalonadas | NOTIFY | < 200ms | ❌ |
| **Persistence Manager** | Persistir datos en PostgreSQL con ACID | PostgreSQL | < 50ms | ❌ |
| **Event Publisher** | Publicar eventos de dominio en Kafka | Kafka | < 20ms | ❌ |
| **Sealing Manager** | Sellar eventos con PQC + LTV | KIZUSHI, S3 | < 500ms | ❌ |
| **Sync Manager** | Sincronizar datos offline con servidor | KIDŌ Engine | Variable | ✅ |
| **Denuncia Linker** | Vincular denuncia opcional con Legal Hold | HOUSHI | < 2000ms | ❌ |
| **KIDŌ Core** | Motor offline-first | SQLCipher, CRDTs, Sync Queue | < 300ms local | ✅ |
| **SQLCipher** | Almacenamiento local cifrado | — | < 10ms | ✅ |
| **CRDTs** | Resolución de conflictos de sync | — | < 50ms | ✅ |
| **Sync Queue** | Cola FIFO de eventos pending | — | < 5ms | ✅ |
| **Device Certificate** | Autenticación de dispositivo | — | < 10ms | ✅ |

### 6.3. Componentes de Dominio

| Componente | Tipo | Responsabilidad | Invariantes |
|------------|------|-----------------|-------------|
| **EquinoNN Aggregate** | Aggregate Root | Controlar todas las transacciones sobre equino NN | 18 invariantes |
| **FotoReseña Entity** | Entity | Representar foto de reseña gráfica | 6 invariantes |
| **UbicacionGeneralizada Entity** | Entity | Representar ubicación generalizada | 5 invariantes |
| **EquipoRescate Entity** | Entity | Representar equipo de rescate asignado | 3 invariantes |
| **DenunciaAsociada Entity** | Entity | Representar denuncia vinculada | 4 invariantes |
| **DIDProvisional VO** | Value Object | Identificador descentralizado provisional | Formato did:hayate:nn:{uuid} |
| **CodigoCasoNN VO** | Value Object | Código único de caso | Formato NN-YYYY-NNNNN |
| **CondicionEquino VO** | Value Object | Condición del equino | 4 valores válidos |
| **EdadAproximada VO** | Value Object | Edad estimada en rangos | 7 rangos predefinidos |
| **SenasParticulares VO** | Value Object | Señas particulares | 1-500 chars |
| **DeadlineRegularizacion VO** | Value Object | Deadline de 90 días + alertas | 4 alertas programadas |
| **AlertaRegularizacion VO** | Value Object | Alerta individual | 5 tipos |
| **CoordenadasGPS VO** | Value Object | Coordenadas (NO almacenadas) | Rango válido |
| **DescripcionFisica VO** | Value Object | Descripción física estimada | Sexo + edad + capa |
| **FirmaHibrida VO** | Value Object | Firma criptográfica PQC | Ed25519 + ML-DSA-65 |
| **OfflineSyncStatus VO** | Value Object | Estado de sync offline | 4 estados |
| **MiembroEquipo VO** | Value Object | Miembro de equipo de rescate | actorDID + nombre + rol |

---

## 7. C4 Model — Diagrama de Código (Level 4)

### 7.1. Diagrama de Código del RegistrationCoordinator

```plantuml
@startuml UC02_C4_Code
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title C4 Level 4: Code — RegistrationCoordinatorService (疾風)

package "application/services" {
    class RegistrationCoordinatorService {
        - authValidator: AuthenticationValidator
        - authzValidator: AuthorizationValidator
        - photoValidator: PhotoValidator
        - exifSanitizer: EXIFSanitizer
        - locationGeneralizer: LocationGeneralizer
        - descValidator: DescripcionValidator
        - equipoValidator: EquipoValidator
        - condicionValidator: CondicionValidator
        - didGenerator: DIDGenerator
        - codigoGenerator: CodigoCasoGenerator
        - deadlineCalculator: DeadlineCalculator
        - alertScheduler: AlertScheduler
        - persistenceManager: PersistenceManager
        - eventPublisher: EventPublisher
        - sealingManager: SealingManager
        - syncManager: SyncManager
        - denunciaLinker: DenunciaLinker
        + registerEquinoNN(command: CrearEquinoNNCommand, actor: ActorContext): Promise<Result<EquinoNNResponse, Error>>
        - validateAuthentication(token: string): Promise<Result<Claims, Error>>
        - validateAuthorization(claims: Claims, action: string): Promise<Result<boolean, Error>>
        - validateAndSanitizePhoto(photo: ImageFile): Promise<Result<SanitizedPhoto, Error>>
        - generalizeLocation(input: LocationInput): Promise<Result<UbicacionGeneralizada, Error>>
        - validateDescripcion(desc: DescripcionFisica): Result<void, Error>
        - validateEquipo(equipoId: UUID): Promise<Result<void, Error>>
        - validateCondicion(condicion: CondicionEquino): Result<void, Error>
        - generateIdentity(): Promise<Result<{did: DIDProvisional, codigo: CodigoCasoNN}, Error>>
        - calculateDeadlineAndAlerts(fechaRegistro: Date): Promise<Result<{deadline: DeadlineRegularizacion, alertas: AlertaRegularizacion[]}, Error>>
        - persistData(equinoNN: EquinoNN): Promise<Result<void, Error>>
        - publishAndSealEvent(equinoNN: EquinoNN): Promise<Result<void, Error>>
        - scheduleAlerts(alertas: AlertaRegularizacion[]): Promise<Result<void, Error>>
        - linkDenunciaIfPresent(equinoNN: EquinoNN, denuncia?: DenunciaAsociada): Promise<Result<void, Error>>
        - handleCriticalCondition(equinoNN: EquinoNN): Promise<void>
        - syncOfflineIfNeeded(data: EquinoNNData): Promise<Result<void, Error>>
    }
}

package "application/dtos" {
    class CrearEquinoNNCommand {
        + descripcionFisica: DescripcionFisicaDTO
        + condicion: CondicionEquinoEnum
        + ubicacion: UbicacionInputDTO
        + equipoRescateId: string
        + foto: ImageFileDTO
        + fotosAdicionales?: ImageFileDTO[]
        + denunciaAsociada?: DenunciaDTO
        + tenantId: string
        + actorDID: string
    }
    
    class ActorContext {
        + token: string
        + tenantId: string
        + ip: string
        + userAgent: string
        + isOffline: boolean
    }
    
    class EquinoNNResponse {
        + id: string
        + didProvisional: string
        + codigoCaso: string
        + nombre?: string
        + descripcionFisica: DescripcionFisicaDTO
        + condicion: string
        + estadoVital: string
        + ubicacion: UbicacionGeneralizadaDTO
        + equipoRescate: EquipoRescateDTO
        + deadlineRegularizacion: string
        + alertasProgramadas: AlertaDTO[]
        + fotos: FotoReseñaDTO[]
        + denunciaAsociada?: DenunciaDTO
        + legalHoldActivo: boolean
        + offlineSyncStatus: string
    }
}

package "domain/entities" {
    class EquinoNN {
        - id: UUID
        - didProvisional: DIDProvisional
        - codigoCaso: CodigoCasoNN
        - descripcionFisica: DescripcionFisica
        - condicion: CondicionEquino
        - estadoVital: EstadoVital
        - version: number
        + static create(command: CrearEquinoNNCommand): Result<EquinoNN, Error>
        + agregarFotoReseña(foto: FotoReseña): Result<void, Error>
        + asignarUbicacion(ubicacion: UbicacionGeneralizada): Result<void, Error>
        + asignarEquipoRescate(equipo: EquipoRescate): Result<void, Error>
        + vincularDenuncia(denuncia: DenunciaAsociada): Result<void, Error>
        + activarLegalHold(): Result<void, Error>
        + regularizar(did: DID, identificadores: Identificador[]): Result<void, Error>
        + marcarSyncPendiente(): void
        + marcarSyncCompletado(): void
    }
}

package "domain/value-objects" {
    class DIDProvisional {
        - method: string
        - prefix: string
        - identifier: string
        + static crear(): Result<DIDProvisional, Error>
        + convertirADIDDefinitivo(): DID
    }
    
    class CodigoCasoNN {
        - prefijo: string
        - anio: integer
        - numeroSecuencial: integer
        + static generar(anio: integer, secuencia: integer): Result<CodigoCasoNN, Error>
    }
    
    class CondicionEquino {
        - valor: CondicionEquinoEnum
        + esCritica(): boolean
        + requiereAtencionInmediata(): boolean
    }
    
    class DeadlineRegularizacion {
        - fechaRegistro: DateTime
        - diasPlazo: integer
        - fechaDeadline: DateTime
        - alertasProgramadas: AlertaRegularizacion[]
        + estaVencido(): boolean
        + diasRestantes(): integer
    }
}

package "domain/events" {
    class EquinoNNCreado {
        + equinoNNId: UUID
        + didProvisional: DIDProvisional
        + codigoCaso: CodigoCasoNN
        + condicion: CondicionEquino
        + deadline: DeadlineRegularizacion
        + toCloudEvent(): CloudEvent
    }
    
    class FotoReseñaAdjuntada {
        + equinoNNId: UUID
        + fotoId: UUID
        + hashSHA512: string
    }
    
    class DenunciaVinculada {
        + equinoNNId: UUID
        + denunciaId: UUID
        + legalHoldActivado: boolean
    }
    
    class SyncCompletado {
        + equinoNNId: UUID
        + syncTimestamp: DateTime
        + datosSincronizados: string[]
    }
}

RegistrationCoordinatorService --> CrearEquinoNNCommand : "uses"
RegistrationCoordinatorService --> ActorContext : "uses"
RegistrationCoordinatorService --> EquinoNNResponse : "returns"
RegistrationCoordinatorService --> EquinoNN : "creates"
EquinoNN --> DIDProvisional : "has"
EquinoNN --> CodigoCasoNN : "has"
EquinoNN --> CondicionEquino : "has"
EquinoNN --> DeadlineRegularizacion : "has"
EquinoNN --> EquinoNNCreado : "emits"
EquinoNN --> FotoReseñaAdjuntada : "emits"
EquinoNN --> DenunciaVinculada : "emits"
EquinoNN --> SyncCompletado : "emits"

@enduml
```

### 7.2. Estructura de Código

```
src/
├── domain/
│   ├── entities/
│   │   ├── equino-nn.entity.ts
│   │   ├── foto-reseña.entity.ts
│   │   ├── ubicacion-generalizada.entity.ts
│   │   ├── equipo-rescate.entity.ts
│   │   ├── denuncia-asociada.entity.ts
│   │   ├── identificador.entity.ts
│   │   └── propietario.entity.ts
│   ├── value-objects/
│   │   ├── did-provisional.vo.ts
│   │   ├── codigo-caso-nn.vo.ts
│   │   ├── condicion-equino.vo.ts
│   │   ├── edad-aproximada.vo.ts
│   │   ├── senas-particulares.vo.ts
│   │   ├── deadline-regularizacion.vo.ts
│   │   ├── alerta-regularizacion.vo.ts
│   │   ├── coordenadas-gps.vo.ts
│   │   ├── descripcion-fisica.vo.ts
│   │   ├── firma-hibrida.vo.ts
│   │   ├── offline-sync-status.vo.ts
│   │   └── miembro-equipo.vo.ts
│   ├── events/
│   │   ├── equino-nn-creado.event.ts
│   │   ├── foto-reseña-adjuntada.event.ts
│   │   ├── denuncia-vinculada.event.ts
│   │   ├── alerta-regularizacion-programada.event.ts
│   │   └── sync-completado.event.ts
│   ├── ports/
│   │   └── equino-nn-repository.port.ts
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
│   │   ├── photo-validator.service.ts
│   │   ├── exif-sanitizer.service.ts
│   │   ├── location-generalizer.service.ts
│   │   ├── descripcion-validator.service.ts
│   │   ├── equipo-validator.service.ts
│   │   ├── condicion-validator.service.ts
│   │   ├── did-generator.service.ts
│   │   ├── codigo-caso-generator.service.ts
│   │   ├── deadline-calculator.service.ts
│   │   ├── alert-scheduler.service.ts
│   │   ├── persistence-manager.service.ts
│   │   ├── event-publisher.service.ts
│   │   ├── sealing-manager.service.ts
│   │   ├── sync-manager.service.ts
│   │   └── denuncia-linker.service.ts
│   ├── dtos/
│   │   ├── crear-equino-nn.command.ts
│   │   ├── equino-nn-response.dto.ts
│   │   ├── foto-reseña.dto.ts
│   │   └── ubicacion-generalizada.dto.ts
│   ├── factories/
│   │   ├── equino-nn.factory.ts
│   │   └── foto-reseña.factory.ts
│   └── specifications/
│       ├── unicidad-did-provisional.specification.ts
│       ├── unicidad-codigo-caso.specification.ts
│       ├── foto-obligatoria.specification.ts
│       ├── deadline-valido.specification.ts
│       └── ubicacion-generalizada.specification.ts
├── infrastructure/
│   ├── repositories/
│   │   └── postgresql-equino-nn.repository.ts
│   ├── publishers/
│   │   └── kafka-event.publisher.ts
│   ├── engines/
│   │   └── kido.engine.ts
│   ├── encryption/
│   │   └── sql-cipher.ts
│   ├── sync/
│   │   └── crdts.ts
│   └── clients/
│       ├── shugo.client.ts
│       ├── kizushi.client.ts
│       ├── hito.client.ts
│       ├── notify.client.ts
│       ├── houshi.client.ts
│       ├── rescue.client.ts
│       ├── senasa.client.ts
│       └── studbook.client.ts
└── interface/
    ├── controllers/
    │   └── equino-nn.controller.ts
    └── adapters/
        ├── mobileapp.adapter.ts
        └── webform.adapter.ts
```

---

## 8. Event Storming del UC02

### 8.1. Diagrama de Event Storming

```plantuml
@startuml UC02_Event_Storming
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Event Storming — UC02: Registrar Equino NN (疾風)

|Rescatista|
start

:Iniciar registro NN\n(online u offline);

|MobileApp / KIDŌ|
:Detectar modo\n(online/offline);

if (¿Offline?) then (Sí)
    :KIDŌ activa modo offline;
    :Guardar datos en SQLCipher;
    :Generar DID provisional local;
    :Generar código caso local;
    :Encolar para sync;
    :Mostrar confirmación offline;
else (No)
    |API Gateway|
    :POST /v1/equinos/nn;
endif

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
:Evaluar políticas\nRBAC/ABAC/ReBAC;

|SHUGO IAM|
:Retornar decisión allow/deny;

if (Permisos OK?) then (Sí)
    |PhotoValidator|
    :Validar formato de foto;
    
    note right
        **Command:**
        validate(photo)
    end note
    
    |EXIFSanitizer|
    :Sanitizar metadatos EXIF;
    
    note right
        **Command:**
        sanitizeEXIF(photo)
        Elimina GPS, device, datetime
    end note
    
    |LocationGeneralizer|
    :Generalizar ubicación;
    
    note right
        **Command:**
        generalize(coords)
        Nunca almacenar coords exactas
    end note
    
    |DescripcionValidator|
    :Validar descripción física;
    
    |EquipoValidator|
    :Validar equipo de rescate;
    
    |HITO|
    :Retornar equipo válido;
    
    |CondicionValidator|
    :Validar condición del equino;
    
    |DIDGenerator|
    :Generar DID provisional;
    
    note right
        **Domain Event:**
        DIDProvisionalGenerado
    end note
    
    |KIZUSHI|
    :Publicar DID provisional;
    
    |CodigoCasoGenerator|
    :Generar código NN-YYYY-NNNNN;
    
    |DeadlineCalculator|
    :Calcular deadline (90 días);
    
    |AlertScheduler|
    :Programar 4 alertas escalonadas;
    
    note right
        **Domain Events:**
        AlertaProgramada (x4)
        - 30 días antes
        - 7 días antes
        - En deadline
        - 7 días después
    end note
    
    |NOTIFY|
    :Confirmar programación;
    
    |EquinoNN Aggregate|
    :create(command);
    
    note right
        **Aggregate:**
        EquinoNN
    end note
    
    |EquinoNN Aggregate|
    :validateInvariants();
    
    |EquinoNN Aggregate|
    :agregarFotoReseña();
    
    note right
        **Domain Event:**
        FotoReseñaAdjuntada
    end note
    
    |EquinoNN Aggregate|
    :asignarUbicacion();
    
    |EquinoNN Aggregate|
    :asignarEquipoRescate();
    
    if (Hay denuncia asociada?) then (Sí)
        |DenunciaLinker|
        :Vincular denuncia;
        
        |HOUSHI|
        :Validar denuncia;
        
        |EquinoNN Aggregate|
        :activarLegalHold();
        
        note right
            **Domain Event:**
            DenunciaVinculada
            Legal Hold automático
        end note
    endif
    
    if (Condición es Crítica?) then (Sí)
        |CondicionValidator|
        :Detectar condición crítica;
        
        |RESCUE|
        :Crear ticket de emergencia;
        
        |NOTIFY|
        :Enviar alertas críticas;
    endif
    
    |PersistenceManager|
    :Iniciar transacción ACID;
    
    |PostgreSQL|
    :INSERT equinos_nn;
    
    |PostgreSQL|
    :INSERT fotos_reseña;
    
    |PostgreSQL|
    :INSERT ubicaciones_nn;
    
    |PostgreSQL|
    :INSERT equipos_rescate;
    
    |PersistenceManager|
    :Commit transacción;
    
    |EventPublisher|
    :Crear CloudEvent;
    
    |Kafka|
    :Publish uma.equinos.nn;
    
    note right
        **Domain Event:**
        EquinoNNCreado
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
    :Construir EquinoNNResponse;
    
    |API Gateway|
    :Retornar HTTP 201;
    
    |NOTIFY|
    :Enviar notificación de éxito;
    
    |KIZUSHI|
    :Loguear audit trail;
    
    |MobileApp / WebForm|
    :Mostrar confirmación;
    
    |Rescatista|
    :Ver DID provisional y código caso;
    
else (No - sin permisos)
    |API Gateway|
    :Retornar HTTP 403;
    
    |Rescatista|
    :Ver error de permisos;
endif

stop

@enduml
```

### 8.2. Tabla de Eventos de Dominio

| Evento | Aggregate | Command que lo genera | Consumers |
|--------|-----------|----------------------|-----------|
| **EquinoNNCreado** | EquinoNN | registerEquinoNN | KIZUSHI, NOTIFY, RESCUE, HOUSHI |
| **FotoReseñaAdjuntada** | EquinoNN | agregarFotoReseña | KIZUSHI, OMOTE |
| **DenunciaVinculada** | EquinoNN | vincularDenuncia | KIZUSHI, HOUSHI |
| **AlertaRegularizacionProgramada** | EquinoNN | scheduleAlerts | NOTIFY, HITO |
| **SyncCompletado** | EquinoNN | syncPendingData | KIZUSHI, NOTIFY |
| **DIDProvisionalGenerado** | EquinoNN | generateDIDProvisional | KIZUSHI, DID Resolver |
| **EventSealed** | KIZUSHI | sealEvent | Audit systems |
| **LegalHoldActivado** | EquinoNN | activarLegalHold | KIZUSHI, HOUSHI |
| **CondicionCriticaDetectada** | EquinoNN | validateCondicion | RESCUE, NOTIFY |

### 8.3. Hotspots Identificados

| Hotspot | Descripción | Acción |
|---------|-------------|--------|
| **EXIF sanitization** | Metadatos pueden filtrar ubicación exacta | Doble validación + testing exhaustivo |
| **Location generalization** | Algoritmo puede ser demasiado agresivo o permisivo | Algoritmo configurable + review manual |
| **Offline sync conflicts** | CRDTs pueden no resolver todos los conflictos | Testing exhaustivo + fallback a manual |
| **Deadline alerts** | Scheduler puede fallar y no enviar alertas | Testing de scheduler + monitoring |
| **Legal Hold activation** | Activación automática puede bloquear operaciones legítimas | Review manual + SLA de resolución |
| **Critical condition detection** | Falsos positivos pueden generar alertas innecesarias | Validación veterinaria obligatoria |
| **PQC performance** | ML-DSA-65 es lento y puede bloquear respuesta | Async sealing + buffer |
| **KIZUSHI availability** | Sellado criptográfico es crítico | Buffer + retry + DLQ |
| **SENASA notification** | Notificación tras 90 días puede fallar | Retry + escalation manual |
| **Denunciante anonymity** | ZKP proof puede fallar y exponer identidad | Fallback a anonimización manual |

---

## 9. User Journey Map

### 9.1. Journey del Rescatista (Offline-First)

```plantuml
@startuml UC02_Journey_Rescatista
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map — Rescatista Offline-First (疾風)

left to right direction

map "1. Awareness" as F1 {
  Actividades => Encuentra caballo abandonado en zona rural sin señal
  Pensamientos => "Necesito registrar este caballo urgentemente"
  Emociones => Preocupado
  Pain Points => Sin conectividad, caballo en estado crítico
  Oportunidades => Auto-detectar modo offline
  Touchpoints => Campo rural
  Duración => Inmediato
}

map "2. Consideration" as F2 {
  Actividades => Evalúa opciones de registro offline
  Pensamientos => ¿Puedo hacerlo sin internet?
  Emociones => Dudoso
  Pain Points => App puede fallar offline
  Oportunidades => Tutorial rápido de KIDŌ
  Touchpoints => Campo rural
  Duración => 1 minuto
}

map "3. Decision" as F3 {
  Actividades => Decide usar app HAYATE con KIDŌ
  Pensamientos => KIDŌ permite offline-first
  Emociones => Decidido
  Pain Points => Formulario complejo en campo
  Oportunidades => Formulario simplificado de 4 pasos
  Touchpoints => Mobile App (KIDŌ)
  Duración => 30 segundos
}

map "4. Action" as F4 {
  Actividades => Registra equino NN offline con foto, descripción, ubicación generalizada
  Pensamientos => Espero que la foto se capture bien
  Emociones => Concentrado
  Pain Points => Foto puede no capturarse bien
  Oportunidades => Guía de encuadre + fallback textual
  Touchpoints => Mobile App (KIDŌ)
  Duración => 3-5 minutos
}

map "5. Post-Action" as F5 {
  Actividades => Recibe confirmación local; sync automático cuando hay conexión
  Pensamientos => ¡Perfecto, ya está registrado y se synceará solo!
  Emociones => Aliviado
  Pain Points => Sync puede fallar después
  Oportunidades => Notificación de sync exitoso
  Touchpoints => Mobile App (KIDŌ)
  Duración => Automático
}

F1 --> F2
F2 --> F3
F3 --> F4
F4 --> F5

@enduml
```

### 9.2. Journey del Coordinador de Santuario (Online)

```plantuml
@startuml UC02_Journey_Coordinador
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map — Coordinador de Santuario Online (疾風)

left to right direction

map "1. Awareness" as F1 {
  Actividades => Recibe caballo rescatado por policía sin documentación
  Pensamientos => "Necesito registrar este caballo para cumplir con SENASA"
  Emociones => Preocupado
  Pain Points => Sin papel de registro, presión de autoridades
  Oportunidades => Integración con SENASA
  Touchpoints => Oficina del santuario
  Duración => Inmediato
}

map "2. Consideration" as F2 {
  Actividades => Evalúa opciones de registro en sistema
  Pensamientos => ¿Qué sistema uso para NN?
  Emociones => Pensativo
  Pain Points => Múltiples sistemas posibles
  Oportunidades => Single source of truth
  Touchpoints => Oficina
  Duración => 1 día
}

map "3. Decision" as F3 {
  Actividades => Decide usar HAYATE WebForm
  Pensamientos => HAYATE tiene trazabilidad legal
  Emociones => Decidido
  Pain Points => Curva de aprendizaje
  Oportunidades => Wizard de 4 pasos
  Touchpoints => Web Browser
  Duración => 1 hora
}

map "4. Action" as F4 {
  Actividades => Registra equino NN con foto desde galería, descripción, ubicación, equipo
  Pensamientos => Espero que sea rápido y completo
  Emociones => Tranquilo
  Pain Points => Formulario largo con muchos campos
  Oportunidades => Foto desde galería + EXIF auto-sanitizado
  Touchpoints => WebForm
  Duración => 5-10 minutos
}

map "5. Post-Action" as F5 {
  Actividades => Recibe confirmación con DID provisional, código caso, deadline de 90 días
  Pensamientos => ¡Genial, tiene identidad digital y alertas automáticas!
  Emociones => Satisfecho
  Pain Points => Necesita descargar VC provisional
  Oportunidades => QR code para compartir, alertas automáticas
  Touchpoints => Email/SMS
  Duración => Inmediato
}

F1 --> F2
F2 --> F3
F3 --> F4
F4 --> F5

@enduml
```

### 9.3. Journey del Veterinario de Guardia (Emergencia)

```plantuml
@startuml UC02_Journey_Veterinario
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title User Journey Map — Veterinario de Guardia (疾風)

left to right direction

map "1. Awareness" as F1 {
  Actividades => Atiende caballo en estado crítico traído por rescatistas sin documentación
  Pensamientos => "Este caballo necesita atención inmediata"
  Emociones => Urgente
  Pain Points => Tiempo limitado, caballo en estado crítico
  Oportunidades => Modo emergencia con bypass
  Touchpoints => Clínica veterinaria
  Duración => Inmediato
}

map "2. Consideration" as F2 {
  Actividades => Evalúa condición y opciones de registro
  Pensamientos => ¿Puedo registrarlo rápido?
  Emociones => Decisivo
  Pain Points => Sistema puede ser lento
  Oportunidades => Validaciones mínimas
  Touchpoints => Clínica
  Duración => 30 segundos
}

map "3. Decision" as F3 {
  Actividades => Decide usar HAYATE con prioridad de emergencia
  Pensamientos => HAYATE tiene modo emergencia
  Emociones => Enfocado
  Pain Points => Necesita bypass de validaciones
  Oportunidades => Registro rápido de 2 pasos
  Touchpoints => Tablet/Web
  Duración => 10 segundos
}

map "4. Action" as F4 {
  Actividades => Registra equino NN con condición "Crítica", foto, descripción rápida
  Pensamientos => Espero que el sistema dispare las alertas
  Emociones => Tenso
  Pain Points => Alertas pueden no dispararse
  Oportunidades => Alertas automáticas a RESCUE
  Touchpoints => WebForm
  Duración => 2-3 minutos
}

map "5. Post-Action" as F5 {
  Actividades => Sistema dispara alertas de emergencia a RESCUE y NOTIFY automáticamente
  Pensamientos => ¡Excelente, el equipo de emergencia ya fue notificado!
  Emociones => Aliviado
  Pain Points => Seguimiento post-emergencia
  Oportunidades => Ticket de emergencia creado
  Touchpoints => Tablet/Web
  Duración => Automático
}

F1 --> F2
F2 --> F3
F3 --> F4
F4 --> F5

@enduml
```

---

## 10. Domain Storytelling

### 10.1. Historia 1: Registro Offline de Rescatista en Campo

```
**Actores:** Rescatista, HAYATE Mobile App, KIDŌ Engine, SQLCipher

**Historia:**
1. Rescatista encuentra caballo abandonado en zona rural sin señal celular
2. Rescatista abre HAYATE Mobile App en modo offline
3. KIDŌ Engine detecta ausencia de conectividad y activa modo offline
4. Rescatista captura foto del caballo con la cámara del dispositivo
5. KIDŌ Engine valida formato de foto (JPG/PNG, < 10MB)
6. KIDŌ Engine sanitiza metadatos EXIF automáticamente (elimina GPS, dispositivo, fecha exacta)
7. Rescatista ingresa descripción física estimada: sexo "Desconocido", edad "3-5 años", capa "Tordillo"
8. Rescatista ingresa ubicación manualmente: ciudad "Buenos Aires", región "Buenos Aires", país "Argentina"
9. Rescatista selecciona equipo de rescate "Equipo Alpha - Zona Norte" (desde cache local)
10. Rescatista indica condición del equino: "Regular"
11. KIDŌ Engine genera DID provisional local: "did:hayate:nn:550e8400-..."
12. KIDŌ Engine genera código de caso local: "NN-2026-00142"
13. KIDŌ Engine calcula deadline de regularización: 90 días desde hoy
14. KIDŌ Engine programa 4 alertas escalonadas (30d, 7d, 0d, +7d)
15. KIDŌ Engine almacena todos los datos en SQLCipher (AES-256 encryption)
16. KIDŌ Engine encola evento para sync cuando haya conectividad
17. Rescatista recibe confirmación local con DID provisional y código de caso
18. Rescatista vuelve al santuario y se conecta a WiFi
19. KIDŌ Engine detecta conectividad restaurada
20. KIDŌ Engine inicia sync con servidor UMA
21. UMA Engine valida unicidad de DID y código de caso
22. UMA Engine completa registro en PostgreSQL
23. UMA Engine emite evento EquinoNNCreado en Kafka
24. UMA Engine sella evento con PQC + LTV en KIZUSHI
25. KIDŌ Engine marca sync como completado
26. Rescatista recibe notificación "Sync exitoso"
```

### 10.2. Historia 2: Registro con Denuncia Asociada y Legal Hold

```
**Actores:** Coordinador de Santuario, HAYATE WebForm, HOUSHI, KIZUSHI

**Historia:**
1. Coordinador recibe caballo rescatado por policía con denuncia de maltrato asociada
2. Coordinador abre HAYATE WebForm en su tablet
3. Coordinador ingresa datos del equino NN: descripción física, condición "Mala"
4. Coordinador sube foto desde galería del dispositivo
5. Sistema sanitiza EXIF automáticamente (elimina metadatos sensibles)
6. Sistema generaliza ubicación a "Córdoba, Córdoba, Argentina" (nunca coordenadas exactas)
7. Coordinador selecciona equipo de rescate "Equipo Beta - Córdoba"
8. Coordinador marca checkbox "Hay denuncia asociada"
9. Coordinador ingresa número de denuncia HOUSHI: "HOUSHI-2026-00789"
10. Sistema valida denuncia con HOUSHI API
11. Sistema crea entidad DenunciaAsociada
12. Sistema protege identidad del denunciante con ZKP proof
13. Sistema vincula denuncia al equino NN
14. Sistema activa Legal Hold automáticamente sobre el equino
15. Sistema notifica a HOUSHI del nuevo equino vinculado
16. Sistema genera DID provisional: "did:hayate:nn:550e8401-..."
17. Sistema genera código de caso: "NN-2026-00143"
18. Sistema calcula deadline de regularización: 90 días
19. Sistema programa 4 alertas escalonadas
20. Sistema persiste equino NN en PostgreSQL con Legal Hold activo
21. Sistema emite evento EquinoNNCreado + DenunciaVinculada
22. Sistema sella eventos con PQC + LTV en KIZUSHI
23. Sistema retorna HTTP 201 con confirmación
24. Coordinador recibe confirmación con DID provisional, código caso, y aviso de Legal Hold activo
```

### 10.3. Historia 3: Registro con Condición Crítica y Alertas de Emergencia

```
**Actores:** Veterinario de Guardia, HAYATE WebForm, RESCUE, NOTIFY

**Historia:**
1. Veterinario atiende caballo en estado crítico traído por rescatistas
2. Veterinario abre HAYATE WebForm en modo emergencia
3. Veterinario ingresa descripción física rápida: sexo "Macho", edad "6-10 años"
4. Veterinario sube foto del caballo desde cámara del dispositivo
5. Sistema sanitiza EXIF automáticamente
6. Veterinario indica ubicación: "Rosario, Santa Fe, Argentina"
7. Veterinario selecciona equipo de rescate "Equipo Gamma - Rosario"
8. Veterinario indica condición: "Crítica"
9. Sistema detecta condición crítica inmediatamente
10. Sistema dispara alerta prioritaria a veterinario jefe
11. Sistema crea ticket de emergencia en RESCUE automáticamente
12. Sistema notifica inmediatamente a coordinador y equipo de rescate
13. Sistema prioriza registro (bypass de validaciones no críticas)
14. Sistema omite validaciones de raza y capa (no esenciales en emergencia)
15. Sistema genera DID provisional y código de caso
16. Sistema calcula deadline de regularización
17. Sistema programa 4 alertas escalonadas
18. Sistema persiste equino NN en PostgreSQL
19. Sistema emite evento EquinoNNCreado + CondicionCriticaDetectada
20. Sistema sella eventos con PQC + LTV en KIZUSHI
21. Sistema retorna HTTP 201 con confirmación de emergencia
22. Veterinario recibe confirmación con aviso de ticket de emergencia creado
23. Equipo de emergencia recibe notificación push con ubicación generalizada
```

### 10.4. Historia 4: Sync Offline con Resolución de Conflictos CRDTs

```
**Actores:** KIDŌ Engine, CRDTs (Yjs/Automerge), UMA Engine, PostgreSQL

**Historia:**
1. Rescatista registra equino NN offline con DID provisional local "did:hayate:nn:local-123"
2. KIDŌ Engine almacena datos en SQLCipher
3. KIDŌ Engine genera código de caso local "NN-2026-00144"
4. Rescatista se conecta a WiFi en el santuario
5. KIDŌ Engine detecta conectividad restaurada
6. KIDŌ Engine inicia sync con servidor UMA
7. UMA Engine recibe datos sync
8. UMA Engine verifica unicidad de DID provisional
9. UMA Engine detecta que DID "did:hayate:nn:local-123" ya existe (colisión)
10. UMA Engine aplica estrategia "Server wins" para DID
11. UMA Engine genera nuevo DID definitivo "did:hayate:nn:550e8402-..."
12. UMA Engine verifica unicidad de código de caso
13. UMA Engine detecta que código "NN-2026-00144" ya existe (colisión)
14. UMA Engine aplica estrategia "Server wins" para código
15. UMA Engine genera nuevo código "NN-2026-00145"
16. CRDTs resuelven conflictos de datos (descripción, ubicación, equipo)
17. UMA Engine completa registro en PostgreSQL con datos resueltos
18. UMA Engine emite evento EquinoNNCreado
19. UMA Engine sella evento con PQC + LTV en KIZUSHI
20. KIDŌ Engine recibe confirmación de sync exitoso
21. KIDŌ Engine actualiza estado local a "Synced"
22. KIDŌ Engine notifica a rescatista "Sync completado con DID actualizado"
23. Rescatista ve nuevo DID provisional y código de caso en su dispositivo
```

### 10.5. Historia 5: Deadline de Regularización y Escalamiento a SENASA

```
**Actores:** DeadlineCalculator, AlertScheduler, NOTIFY, SENASA API

**Historia:**
1. Equino NN registrado el 2026-12-10 con deadline 2027-03-10 (90 días)
2. DeadlineCalculator calcula 4 alertas escalonadas
3. AlertScheduler programa alerta "A_30_DIAS" para 2027-02-08
4. AlertScheduler programa alerta "A_7_DIAS" para 2027-03-03
5. AlertScheduler programa alerta "EN_DEADLINE" para 2027-03-10
6. AlertScheduler programa alerta "POST_DEADLINE_7_DIAS" para 2027-03-17
7. 2027-02-08: NOTIFY envía alerta "30 días para regularizar" a coordinador
8. Coordinador recibe email y push notification
9. 2027-03-03: NOTIFY envía alerta "7 días para regularizar" a coordinador
10. Coordinador recibe email, push y SMS
11. 2027-03-10: NOTIFY envía alerta "Deadline vencido hoy" a coordinador
12. Coordinador recibe email, push, SMS y llamada automática
13. Coordinador no regulariza el equino (sin microchip/UELN disponible)
14. 2027-03-17: NOTIFY envía alerta "7 días post-deadline" a coordinador
15. Sistema marca equino NN como "no regularizado"
16. Sistema escala notificación a SENASA API
17. SENASA recibe notificación de equino NN no regularizado
18. SENASA inicia proceso de inspección y regularización forzosa
19. Sistema loguea escalamiento en KIZUSHI audit trail
20. Sistema notifica a coordinador que SENASA fue notificado
```

### 10.6. Historia 6: Vinculación de Denuncia con Protección ZKP del Denunciante

```
**Actores:** Denunciante Anónimo, HOUSHI, DenunciaLinker, KIZUSHI

**Historia:**
1. Denunciante anónimo reporta maltrato animal a HOUSHI
2. HOUSHI crea denuncia con número "HOUSHI-2026-00790"
3. HOUSHI protege identidad del denunciante con hash criptográfico
4. Rescatista encuentra caballo maltratado vinculado a la denuncia
5. Rescatista registra equino NN en HAYATE
6. Rescatista marca checkbox "Hay denuncia asociada"
7. Rescatista ingresa número de denuncia "HOUSHI-2026-00790"
8. DenunciaLinker valida denuncia con HOUSHI API
9. HOUSHI retorna denuncia válida
10. DenunciaLinker crea entidad DenunciaAsociada
11. DenunciaLinker protege identidad del denunciante con ZKP proof
12. ZKP proof permite verificar que el denunciante es válido sin revelar su identidad
13. DenunciaLinker vincula denuncia al equino NN
14. DenunciaLinker activa Legal Hold automáticamente
15. Legal Hold bloquea eliminación y modificación del equino NN
16. KIZUSHI loguea activación de Legal Hold con PQC + LTV
17. HOUSHI recibe notificación de vinculación
18. Sistema retorna confirmación con aviso de Legal Hold activo
19. Denunciante recibe notificación anónima de que su denuncia fue vinculada
20. Identidad del denunciante permanece protegida con ZKP en todo momento
```

---

## 11. Example Mapping

### 11.1. Regla: Foto de Reseña Obligatoria

**Regla:** Todo equino NN debe tener al menos una foto de reseña gráfica para ser registrado.

| Ejemplo | Foto | Resultado |
|---------|------|-----------|
| **Válido** | JPG, 2MB, sin EXIF sensible | ✅ Aceptado |
| **Inválido (sin foto)** | null | ❌ Rechazado: "La foto de reseña gráfica es obligatoria" |
| **Inválido (formato)** | BMP, 5MB | ❌ Rechazado: "Foto debe ser JPG/PNG" |
| **Inválido (tamaño)** | JPG, 15MB | ❌ Rechazado: "Foto debe ser menor a 10MB" |
| **Válido (múltiples)** | 1 principal + 4 adicionales JPG | ✅ Aceptado (máx 5) |
| **Inválido (demasiadas)** | 6 fotos | ❌ Rechazado: "Máximo 5 fotos permitidas" |

**Preguntas abiertas:**
- ¿Qué pasa si la cámara del dispositivo está dañada? → Fallback a descripción textual + foto posterior
- ¿Se puede subir foto desde galería? → Sí, con misma validación de EXIF
- ¿Qué pasa con fotos de baja calidad? → Se aceptan pero se flaggean para revisión

---

### 11.2. Regla: Ubicación Nunca con Coordenadas Exactas

**Regla:** La ubicación del hallazgo NUNCA debe almacenar coordenadas GPS exactas, solo ciudad/región/país generalizados.

| Ejemplo | Input | Output | Resultado |
|---------|-------|--------|-----------|
| **Válido (generalizado)** | ciudad: "Buenos Aires", región: "Buenos Aires", país: "Argentina" | UbicacionGeneralizada | ✅ Aceptado |
| **Inválido (coords exactas)** | lat: -34.603722, lon: -58.381592 | Generalizado automáticamente | ✅ Aceptado (tras generalización) |
| **Inválido (coords en ciudad)** | ciudad: "-34.603722, -58.381592" | Rechazado | ❌ Rechazado: "Formato inválido" |
| **Válido (input manual)** | ciudad: "Córdoba", región: "Córdoba", país: "Argentina" | UbicacionGeneralizada | ✅ Aceptado |
| **Inválido (país faltante)** | ciudad: "Rosario", región: "Santa Fe", país: null | Rechazado | ❌ Rechazado: "País obligatorio" |

**Preguntas abiertas:**
- ¿Qué precisión tiene la generalización? → Ciudad + Región + País (3 niveles)
- ¿Se puede recuperar la ubicación exacta después? → No, es irreversible por privacidad
- ¿Qué pasa si el rescatista no conoce la ciudad? → Input manual con validación de catálogo

---

### 11.3. Regla: DID Provisional con Prefijo "nn"

**Regla:** Todo equino NN debe tener un DID provisional en formato `did:hayate:nn:{uuid-v4}` que se convierte en DID definitivo al regularizar.

| Ejemplo | DID | Resultado |
|---------|-----|-----------|
| **Válido** | `did:hayate:nn:550e8400-e29b-41d4-a716-446655440000` | ✅ Aceptado |
| **Inválido (sin prefijo nn)** | `did:hayate:550e8400-e29b-41d4-a716-446655440000` | ❌ Rechazado: "Debe tener prefijo nn" |
| **Inválido (formato UUID)** | `did:hayate:nn:invalid-uuid` | ❌ Rechazado: "UUID inválido" |
| **Válido (conversión)** | `did:hayate:nn:550e8400-...` → `did:hayate:550e8400-...` | ✅ Aceptado (tras regularización) |
| **Inválido (duplicado)** | Mismo DID que otro equino | ❌ Rechazado: "DID ya existe" |

**Preguntas abiertas:**
- ¿Qué pasa si hay colisión de UUID? → Reintentar con nuevo UUID (máx 3 veces)
- ¿Se puede cambiar el DID provisional después? → No, es inmutable
- ¿Cómo se convierte a DID definitivo? → Via UC03 (Regularizar Identidad)

---

### 11.4. Regla: Código de Caso NN Secuencial por Año

**Regla:** Cada equino NN debe tener un código único en formato `NN-YYYY-NNNNN` con número secuencial por año.

| Ejemplo | Código | Resultado |
|---------|--------|-----------|
| **Válido** | `NN-2026-00142` | ✅ Aceptado |
| **Inválido (sin prefijo)** | `2026-00142` | ❌ Rechazado: "Debe tener prefijo NN" |
| **Inválido (año inválido)** | `NN-1999-00142` | ❌ Rechazado: "Año debe ser 2020-2100" |
| **Inválido (secuencia)** | `NN-2026-00000` | ❌ Rechazado: "Secuencia debe ser 1-99999" |
| **Inválido (duplicado)** | `NN-2026-00142` (ya existe) | ❌ Rechazado: "Código ya existe" |
| **Válido (reset anual)** | `NN-2027-00001` (1ro de 2027) | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Qué pasa si hay colisión en multi-region? → Secuencia distribuida con validación
- ¿Se resetea la secuencia cada año? → Sí, automáticamente el 1 de enero
- ¿Quién genera la secuencia? → Database sequence generator + fallback local offline

---

### 11.5. Regla: Deadline de Regularización de 90 Días

**Regla:** Todo equino NN debe tener un deadline de regularización de exactamente 90 días desde el registro, con 4 alertas escalonadas programadas.

| Ejemplo | Fecha Registro | Deadline | Alertas | Resultado |
|---------|---------------|----------|---------|-----------|
| **Válido** | 2026-12-10 | 2027-03-10 | 30d, 7d, 0d, +7d | ✅ Aceptado |
| **Inválido (plazo incorrecto)** | 2026-12-10 | 2027-06-10 (180 días) | — | ❌ Rechazado: "Plazo debe ser 90 días" |
| **Válido (alertas programadas)** | 2026-12-10 | 2027-03-10 | 2027-02-08, 2027-03-03, 2027-03-10, 2027-03-17 | ✅ Aceptado |
| **Inválido (alertas faltantes)** | 2026-12-10 | 2027-03-10 | Solo 2 alertas | ❌ Rechazado: "Deben ser 4 alertas" |
| **Válido (escalamiento SENASA)** | 2026-12-10 | 2027-03-10 | +7d: Escalamiento a SENASA | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Qué pasa si el deadline cae en fin de semana? → Se mantiene la fecha exacta
- ¿Se puede extender el deadline? → Solo con autorización legal (Legal Hold)
- ¿Qué pasa si SENASA no responde al escalamiento? → Retry + escalation manual

---

### 11.6. Regla: Condición del Equino con Alertas de Emergencia

**Regla:** La condición del equino NN debe ser uno de 4 valores (Buena/Regular/Mala/Crítica). Si es "Crítica", se disparan alertas de emergencia automáticamente.

| Ejemplo | Condición | Alertas de Emergencia | Resultado |
|---------|-----------|----------------------|-----------|
| **Válido** | Buena | Ninguna | ✅ Aceptado |
| **Válido** | Regular | Ninguna | ✅ Aceptado |
| **Válido** | Mala | Notificación a coordinador | ✅ Aceptado |
| **Válido** | Crítica | Ticket RESCUE + Alertas NOTIFY | ✅ Aceptado |
| **Inválido** | "Muy Crítica" | — | ❌ Rechazado: "Valor no válido" |
| **Inválido** | null | — | ❌ Rechazado: "Condición obligatoria" |

**Preguntas abiertas:**
- ¿Quién define la condición? → Rescatista/Coordinador/Veterinario
- ¿Se puede cambiar después? → Sí, via UC10 (Actualizar Atributos)
- ¿Qué pasa si es "Crítica" pero no hay veterinario disponible? → Alerta a coordinador + fallback

---

### 11.7. Regla: Legal Hold Automático con Denuncia

**Regla:** Si se vincula una denuncia al equino NN, el Legal Hold se activa automáticamente y bloquea eliminación/modificación.

| Ejemplo | Denuncia | Legal Hold | Resultado |
|---------|----------|------------|-----------|
| **Válido** | HOUSHI-2026-00789 | Activado automáticamente | ✅ Aceptado |
| **Inválido** | null | No activado | ✅ Aceptado (denuncia opcional) |
| **Inválido** | Denuncia no existe en HOUSHI | No activado | ❌ Rechazado: "Denuncia no válida" |
| **Válido** | Denuncia vinculada | Bloquea eliminación | ✅ Aceptado |
| **Válido** | Denuncia vinculada | Bloquea modificación | ✅ Aceptado |

**Preguntas abiertas:**
- ¿Quién puede desactivar Legal Hold? → Solo Legal Counsel con autorización
- ¿Qué pasa si la denuncia es falsa? → Proceso de revisión manual
- ¿Se puede registrar equino NN con denuncia pero sin Legal Hold? → No, es automático

---

### 11.8. Regla: EXIF Sanitization Obligatoria

**Regla:** Todos los metadatos EXIF de las fotos deben ser eliminados automáticamente antes de almacenar, incluyendo GPS, dispositivo, fecha exacta.

| Ejemplo | EXIF Original | EXIF Sanitizado | Resultado |
|---------|---------------|-----------------|-----------|
| **Válido** | GPS + Device + DateTime | Eliminado | ✅ Aceptado |
| **Válido** | Solo Device | Eliminado | ✅ Aceptado |
| **Válido** | Sin EXIF | Sin cambios | ✅ Aceptado |
| **Inválido** | EXIF no sanitizado | — | ❌ Rechazado: "EXIF debe sanitizarse" |
| **Válido** | GPS eliminado, otros metadatos conservados | Parcial | ✅ Aceptado (solo sensibles) |

**Preguntas abiertas:**
- ¿Qué metadatos se eliminan exactamente? → GPS, Device, DateTime, Camera model
- ¿Qué metadatos se conservan? → Dimensiones, formato, orientación
- ¿Se puede recuperar EXIF después? → No, es irreversible por privacidad

---

## 12. Impact Mapping

### 12.1. Impact Map del UC02

```plantuml
@startuml UC02_Impact_Mapping
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Impact Mapping — UC02: Registrar Equino NN (疾風)

rectangle "🎯 Why: Objetivo de Negocio" as Why {
    rectangle "Digitalizar identidad de equinos rescatados\nsin documentación para trazabilidad legal\ny cumplimiento de Ley 14.346" as Goal
}

rectangle "👥 Who: Actores" as Who {
    rectangle "Rescatistas\n(campo, offline)" as Rescatistas
    rectangle "Coordinadores de Santuario" as Coordinadores
    rectangle "Veterinarios de Guardia" as Veterinarios
    rectangle "Denunciantes Anónimos" as Denunciantes
    rectangle "SENASA\n(regulador)" as SENASA
    rectangle "HOUSHI\n(legal)" as HOUSHI
    rectangle "Adoptantes" as Adoptantes
    rectangle "Donantes" as Donantes
}

rectangle "💡 How: Impactos en Comportamiento" as How {
    rectangle "Registrar equinos NN con foto obligatoria" as Impact1
    rectangle "Sanitizar EXIF automáticamente" as Impact2
    rectangle "Generalizar ubicación (privacy)" as Impact3
    rectangle "Operar offline-first con KIDŌ" as Impact4
    rectangle "Programar alertas de regularización" as Impact5
    rectangle "Vincular denuncias con Legal Hold" as Impact6
    rectangle "Disparar alertas de emergencia" as Impact7
    rectangle "Notificar SENASA tras 90 días" as Impact8
}

rectangle "📦 What: Entregables" as What {
    rectangle "UC02: Registrar Equino NN" as UC02
    rectangle "KIDŌ Offline Engine" as KIDO
    rectangle "EXIF Sanitizer" as EXIF
    rectangle "Location Generalizer" as LOC
    rectangle "Deadline + Alert Scheduler" as DEADLINE
    rectangle "Denuncia Linker + Legal Hold" as DENUNCIA
    rectangle "Emergency Alert System" as EMERGENCY
    rectangle "SENASA Notification Service" as SENASA_NOTIF
}

Goal --> Rescatistas
Goal --> Coordinadores
Goal --> Veterinarios
Goal --> Denunciantes
Goal --> SENASA
Goal --> HOUSHI
Goal --> Adoptantes
Goal --> Donantes

Rescatistas --> Impact1
Rescatistas --> Impact4
Coordinadores --> Impact1
Coordinadores --> Impact5
Veterinarios --> Impact1
Veterinarios --> Impact7
Denunciantes --> Impact6
SENASA --> Impact8
HOUSHI --> Impact6
Adoptantes --> Impact2
Adoptantes --> Impact3
Donantes --> Impact2
Donantes --> Impact3

Impact1 --> UC02
Impact2 --> EXIF
Impact3 --> LOC
Impact4 --> KIDO
Impact5 --> DEADLINE
Impact6 --> DENUNCIA
Impact7 --> EMERGENCY
Impact8 --> SENASA_NOTIF

note right of Goal
  **Métricas:**
  - 200,000 equinos NN en 5 años
  - 95% con foto obligatoria
  - 100% con EXIF sanitizado
  - 100% con ubicación generalizada
  - 90% regularizados en 90 días
  - 0 fugas de ubicación exacta
end note

@enduml
```

### 12.2. Matriz de Impacto

| Objetivo | Actor | Impacto | Entregable | Métrica |
|----------|-------|---------|------------|---------|
| **Digitalizar identidad NN** | Rescatista | Registrar equinos NN con foto | UC02 | 200K equinos NN en 5 años |
| **Proteger privacidad** | Adoptante/Donante | Sanitizar EXIF automáticamente | EXIF Sanitizer | 100% fotos sin EXIF sensible |
| **Proteger ubicación** | Adoptante/Donante | Generalizar ubicación | Location Generalizer | 0 fugas de coords exactas |
| **Operar offline** | Rescatista | Operar sin conectividad | KIDŌ Engine | 95% registros offline exitosos |
| **Cumplir Ley 14.346** | Coordinador | Programar alertas de regularización | Deadline + Alert Scheduler | 90% regularizados en 90 días |
| **Proteger denunciantes** | Denunciante | Vincular denuncias con Legal Hold | Denuncia Linker | 100% denunciantes anónimos |
| **Atender emergencias** | Veterinario | Disparar alertas de emergencia | Emergency Alert System | < 5 min respuesta a críticos |
| **Notificar regulador** | SENASA | Notificar equinos no regularizados | SENASA Notification | 100% notificaciones en 90 días |

---

## 13. Data Flow Diagram

### 13.1. DFD Level 0 (Context Diagram)

```plantuml
@startuml UC02_DFD_Level0
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Data Flow Diagram Level 0 — UC02 (疾風)

entity "Rescatista" as Resc
entity "Coordinador" as Coord
entity "Veterinario" as Vet
entity "Denunciante" as Denunc

process "HAYATE\nUMA + KIDŌ" as HAYATE

entity "SENASA" as SENASA
entity "Stud Books" as StudBook
entity "HOUSHI" as HOUSHI
entity "RESCUE" as RESCUE

Resc --> HAYATE : "Datos equino NN\n(foto, descripción, ubicación)"
Coord --> HAYATE : "Datos equino NN\n(desde oficina)"
Vet --> HAYATE : "Datos equino NN\n(emergencia)"
Denunc --> HOUSHI : "Reporte de maltrato"

HAYATE --> Resc : "DID provisional + Código caso\n+ Deadline + QR"
HAYATE --> Coord : "Confirmación + Alertas programadas"
HAYATE --> Vet : "Confirmación + Ticket emergencia"

HAYATE --> SENASA : "Notificación equinos NN\nno regularizados (90d)"
SENASA --> HAYATE : "Validación ubicación"

HAYATE --> StudBook : "Validación UELN"
StudBook --> HAYATE : "Resultado validación"

HOUSHI --> HAYATE : "Datos denuncia"
HAYATE --> HOUSHI : "Vinculación denuncia\n+ Legal Hold"

HAYATE --> RESCUE : "Ticket emergencia\n(condición crítica)"
RESCUE --> HAYATE : "Confirmación ticket"

@enduml
```

### 13.2. DFD Level 1 (Detailed)

```plantuml
@startuml UC02_DFD_Level1
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title Data Flow Diagram Level 1 — UC02 (疾風)

entity "Rescatista" as Resc

usecase "1.0\nValidar Autenticación" as P1
usecase "2.0\nValidar Permisos" as P2
usecase "3.0\nCapturar y Validar Foto" as P3
usecase "4.0\nSanitizar EXIF" as P4
usecase "5.0\nGeneralizar Ubicación" as P5
usecase "6.0\nValidar Descripción" as P6
usecase "7.0\nValidar Equipo" as P7
usecase "8.0\nValidar Condición" as P8
usecase "9.0\nGenerar Identidad" as P9
usecase "10.0\nCalcular Deadline + Alertas" as P10
usecase "11.0\nPersistir Datos" as P11
usecase "12.0\nEmitir Eventos" as P12
usecase "13.0\nSellar Criptográficamente" as P13
usecase "14.0\nVincular Denuncia (opcional)" as P14
usecase "15.0\nSincronizar Offline" as P15

database "D1:\nPostgreSQL" as D1
database "D2:\nSQLCipher Local" as D2
database "D3:\nRedis Cache" as D3
database "D4:\nKafka" as D4
database "D5:\nS3 WORM" as D5
database "D6:\nKIZUSHI" as D6
database "D7:\nCRDTs Sync Queue" as D7

entity "SENASA" as SENASA
entity "StudBook" as StudBook
entity "HOUSHI" as HOUSHI
entity "RESCUE" as RESCUE

Resc --> P1 : "Token JWT"
P1 --> D3 : "Cache lookup"
D3 --> P1 : "Claims (cache hit)"
P1 --> P2 : "Claims válidos"

P2 --> P3 : "Permisos OK"
P3 --> P4 : "Foto capturada"
P4 --> P5 : "Foto sanitizada"
P5 --> SENASA : "Validar ciudad"
SENASA --> P5 : "Resultado"
P5 --> StudBook : "Validar región"
StudBook --> P5 : "Resultado"
P5 --> P6 : "Ubicación generalizada"

P6 --> P7 : "Descripción válida"
P7 --> P8 : "Equipo válido"
P8 --> P9 : "Condición válida"

P9 --> D6 : "Publicar DID provisional"
D6 --> P9 : "Confirmación"

P9 --> P10 : "Identidad generada"
P10 --> P11 : "Deadline + alertas"

P11 --> D1 : "INSERT equinos_nn, fotos, ubicacion, equipo"
D1 --> P11 : "Confirmación"

P11 --> P12 : "Datos persistidos"
P12 --> D4 : "Publish EquinoNNCreado"
D4 --> P13 : "Evento"

P13 --> D6 : "Sellar con PQC + LTV"
D6 --> P13 : "ltv_archive_ref"
P13 --> D5 : "Store in WORM"
D5 --> P13 : "Confirmación"

P13 --> P14 : "Evento sellado"

' Bifurcación: Denuncia asociada
P14 --> HOUSHI : "[Hay denuncia] Validar denuncia"
HOUSHI --> P14 : "Denuncia válida"
P14 --> D1 : "[Hay denuncia] INSERT denuncia_asociada"
P14 --> P15 : "[Hay denuncia] Legal Hold activado\n[Sin denuncia] Continuar"

' Condición crítica
P15 --> RESCUE : "[Condición Crítica] Crear ticket emergencia"
RESCUE --> P15 : "Ticket creado"

' Modo Offline vs Online
P15 --> D2 : "[Modo Offline] Guardar en SQLCipher"
D2 --> D7 : "Encolar para sync"
D7 --> P15 : "Cuando hay conexión"
P15 --> D1 : "[Modo Offline] Sync completado"
P15 --> Resc : "[Modo Online] HTTP 201 + EquinoNNResponse"

@enduml
```

### 13.3. Flujos de Datos Críticos

| Flujo | Origen | Destino | Datos | Frecuencia | Volumen | Sensibilidad |
|-------|--------|---------|-------|------------|---------|--------------|
| **F01** | Rescatista | HAYATE | Foto + descripción + ubicación | Por registro | ~15MB | 🔴 Alta (EXIF) |
| **F02** | HAYATE | SQLCipher | Datos cifrados localmente | Por registro offline | ~15MB | 🔴 Alta |
| **F03** | HAYATE | PostgreSQL | EquinoNN + fotos + ubicación | Por registro | ~5KB | 🟠 Media |
| **F04** | HAYATE | Kafka | CloudEvent EquinoNNCreado | Por registro | ~3KB | 🟠 Media |
| **F05** | HAYATE | KIZUSHI | Event sealing request | Por registro | ~10KB | 🔴 Alta |
| **F06** | KIZUSHI | S3 WORM | LTV Archive + foto | Por registro | ~15MB | 🔴 Alta |
| **F07** | HAYATE | SENASA | Validación ubicación | Por registro | ~1KB | 🟡 Baja |
| **F08** | HAYATE | HOUSHI | Vinculación denuncia | Por denuncia | ~2KB | 🔴 Alta (ZKP) |
| **F09** | HAYATE | RESCUE | Ticket emergencia | Por condición crítica | ~1KB | 🟠 Media |
| **F10** | HAYATE | NOTIFY | 4 alertas escalonadas | Por registro + programadas | ~500B | 🟡 Baja |
| **F11** | HAYATE | SENASA | Notificación no regularizados | Cada 90 días | ~1KB | 🟡 Baja |
| **F12** | CRDTs | HAYATE | Sync data | Por conectividad | ~15MB | 🔴 Alta |

### 13.4. Consideraciones de Privacidad en Flujos de Datos

| Flujo | Datos Personales | Nivel | Controles |
|-------|------------------|-------|-----------|
| **F01** | Foto con EXIF, ubicación GPS | 🔴 Crítico | EXIF sanitization, location generalization |
| **F02** | Todos los datos del equino NN | 🔴 Crítico | SQLCipher AES-256, device certificate |
| **F03** | Datos del equino NN | 🟠 Restringido | RLS, encryption at rest |
| **F04** | Evento EquinoNNCreado | 🟠 Restringido | PII masking in logs |
| **F05** | Evento sellado | 🔴 Crítico | PQC signatures, WORM storage |
| **F06** | Foto + LTV Archive | 🔴 Crítico | S3 Object Lock, encryption |
| **F08** | Identidad de denunciante | 🔴 Crítico | ZKP proof, anonimización |
| **F12** | Datos sync | 🔴 Crítico | CRDTs merge, encryption |

---

## 14. Matriz de Artefactos vs. Requisitos

### 14.1. Cobertura de Requisitos por Artefacto

| Artefacto | RFs Cubiertos | RNFs Cubiertos | % Cobertura |
|-----------|---------------|----------------|-------------|
| **C4 Context** | RF-001 a RF-080 | RNF-013 a RNF-022 | 100% |
| **C4 Containers** | RF-001 a RF-080 | RNF-001 a RNF-028 | 100% |
| **C4 Components** | RF-001 a RF-080 | RNF-001 a RNF-071 | 100% |
| **C4 Code** | RF-001 a RF-080 | RNF-053 a RNF-061 | 100% |
| **Event Storming** | RF-042 a RF-056 | RNF-018, RNF-019 | 60% |
| **User Journey (Rescatista)** | RF-001 a RF-015 | RNF-004, RNF-005, RNF-021, RNF-022 | 40% |
| **User Journey (Coordinador)** | RF-001 a RF-080 | RNF-042 a RNF-052 | 50% |
| **User Journey (Veterinario)** | RF-013, RF-075 | RNF-019 | 20% |
| **Domain Storytelling** | RF-001 a RF-080 | RNF-001 a RNF-071 | 100% |
| **Example Mapping** | RF-001 a RF-017 | RNF-040, RNF-041 | 30% |
| **Impact Mapping** | RF-001 a RF-080 | RNF-001 a RNF-071 | 100% |
| **Data Flow** | RF-001 a RF-080 | RNF-027 a RNF-041 | 100% |

### 14.2. Matriz de Artefactos vs. Stakeholders

| Artefacto | Product Owner | Tech Lead | Developer | QA Lead | UX Designer | Business Analyst | Security Engineer | DPO |
|-----------|:-------------:|:---------:|:---------:|:-------:|:-----------:|:----------------:|:-----------------:|:---:|
| **C4 Context** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ |
| **C4 Containers** | ⚠️ | ✅ | ✅ | ⚠️ | ❌ | ✅ | ✅ | ⚠️ |
| **C4 Components** | ❌ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ | ⚠️ |
| **C4 Code** | ❌ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ❌ |
| **Event Storming** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **User Journey (Rescatista)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ⚠️ |
| **User Journey (Coordinador)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ⚠️ |
| **User Journey (Veterinario)** | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ | ❌ | ⚠️ |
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
| **C4 Context** | RF-001 a RF-080 | RNF-013 a RNF-022 | — | — | — | — |
| **C4 Containers** | RF-001 a RF-080 | RNF-001 a RNF-028 | — | — | — | — |
| **C4 Components** | RF-001 a RF-080 | RNF-001 a RNF-071 | — | — | — | — |
| **C4 Code** | RF-001 a RF-080 | RNF-053 a RNF-061 | — | — | — | — |
| **Event Storming** | RF-042 a RF-056 | RNF-018, RNF-019 | — | — | EquinoNNCreado | UMA-02-T-I-04 |
| **User Journey (Rescatista)** | RF-001 a RF-015 | RNF-004, RNF-005, RNF-021, RNF-022 | — | POST /v1/equinos/nn | — | UMA-02-T-E-01 |
| **User Journey (Coordinador)** | RF-001 a RF-080 | RNF-042 a RNF-052 | — | POST /v1/equinos/nn | — | UMA-02-T-E-02 |
| **User Journey (Veterinario)** | RF-013, RF-075 | RNF-019 | — | POST /v1/equinos/nn | — | UMA-02-T-E-03 |
| **Domain Storytelling** | RF-001 a RF-080 | RNF-001 a RNF-071 | BR-UC02-001 a BR-015 | POST /v1/equinos/nn | EquinoNNCreado | UMA-02-T-* |
| **Example Mapping** | RF-001 a RF-017 | RNF-040, RNF-041 | BR-UC02-001, BR-002, BR-003, BR-004, BR-005, BR-006, BR-007, BR-008 | POST /v1/equinos/nn | — | UMA-02-T-U-01 a 10 |
| **Impact Mapping** | RF-001 a RF-080 | RNF-001 a RNF-071 | — | POST /v1/equinos/nn | EquinoNNCreado | — |
| **Data Flow** | RF-001 a RF-080 | RNF-027 a RNF-041 | — | POST /v1/equinos/nn | EquinoNNCreado | — |

---

## 16. ADRs de Artefactos Modernos

### 16.1. ADR-MA-UC02-001: C4 Model con KIDŌ como Contenedor Separado

- **Estado**: ✅ Accepted
- **Contexto:** KIDŌ Engine es un componente crítico para offline-first que merece visibilidad propia en la arquitectura.
- **Decisión:** Modelar KIDŌ como contenedor separado en C4 Level 2, con sus propios componentes (SQLCipher, CRDTs, Sync Queue, Device Certificate).
- **Consecuencias:**
  - ✅ Claridad de responsabilidades offline
  - ✅ Fácil evolución independiente de KIDŌ
  - ✅ Mejor comunicación con stakeholders no técnicos
  - ⚠️ Requiere mantener sincronización entre contenedores
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Necesita documentación de interfaces KIDŌ ↔ UMA

### 16.2. ADR-MA-UC02-002: Event Storming con Focus en Offline Sync

- **Estado**: ✅ Accepted
- **Contexto:** El offline-first introduce eventos adicionales (SyncPending, SyncCompleted, ConflictResolved) que no existen en UC01.
- **Decisión:** Incluir eventos de sync como parte del Event Storming, con énfasis en CRDTs conflict resolution.
- **Consecuencias:**
  - ✅ Visibilidad completa del flujo offline
  - ✅ Identificación temprana de conflictos de sync
  - ✅ Mejor diseño de CRDTs
  - ⚠️ Event Storming más complejo
  - ⚠️ Requiere expertise en CRDTs
  - ⚠️ Necesita validación con casos reales de offline

### 16.3. ADR-MA-UC02-003: User Journey Maps con 3 Personas Distintas

- **Estado**: ✅ Accepted
- **Contexto:** Rescatista, Coordinador y Veterinario tienen necesidades y contextos muy diferentes para registrar equinos NN.
- **Decisión:** Crear 3 User Journey Maps separados, uno por cada persona, con énfasis en sus pain points específicos.
- **Consecuencias:**
  - ✅ UX optimizada para cada persona
  - ✅ Identificación de pain points específicos
  - ✅ Mejor empatía con usuarios
  - ⚠️ Requiere 3x effort de research
  - ⚠️ Posible inconsistencia entre journeys
  - ⚠️ Necesita validación con usuarios reales de cada tipo

### 16.4. ADR-MA-UC02-004: Domain Storytelling con Focus en Privacidad

- **Estado**: ✅ Accepted
- **Contexto:** UC02 maneja datos sensibles (foto con EXIF, ubicación GPS, identidad de denunciante) que requieren privacidad by design.
- **Decisión:** Incluir consideraciones de privacidad explícitas en cada historia de dominio, con énfasis en EXIF sanitization, location generalization y ZKP para denunciantes.
- **Consecuencias:**
  - ✅ Privacidad integrada desde el diseño
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Mejor comunicación con DPO
  - ⚠️ Historias más largas y complejas
  - ⚠️ Requiere expertise en privacidad
  - ⚠️ Necesita validación con auditores de privacidad

### 16.5. ADR-MA-UC02-005: Example Mapping con Reglas Específicas de UC02

- **Estado**: ✅ Accepted
- **Contexto:** UC02 tiene reglas de negocio únicas (foto obligatoria, EXIF sanitization, location generalization, deadline 90 días, Legal Hold automático) que no existen en UC01.
- **Decisión:** Crear examples específicos para cada regla única de UC02, con énfasis en edge cases de privacidad y offline.
- **Consecuencias:**
  - ✅ Reglas de negocio tangibles y verificables
  - ✅ Base para tests BDD específicos de UC02
  - ✅ Detección temprana de ambigüedades
  - ⚠️ Requiere tiempo de workshop
  - ⚠️ Puede generar muchos examples
  - ⚠️ Necesita mantenimiento con cambios de reglas

### 16.6. ADR-MA-UC02-006: Impact Mapping con Métricas de Privacidad

- **Estado**: ✅ Accepted
- **Contexto:** UC02 tiene objetivos de privacidad explícitos (0 fugas de ubicación exacta, 100% EXIF sanitizado) que deben medirse.
- **Decisión:** Incluir métricas de privacidad en el Impact Mapping, junto con métricas de negocio tradicionales.
- **Consecuencias:**
  - ✅ Alineación clara con objetivos de privacidad
  - ✅ Métricas de éxito de privacidad definidas
  - ✅ Priorización basada en impacto de privacidad
  - ⚠️ Requiere participación de DPO
  - ⚠️ Puede cambiar con cambios regulatorios
  - ⚠️ Necesita revisión periódica

### 16.7. ADR-MA-UC02-007: Data Flow Diagram con Clasificación de Sensibilidad

- **Estado**: ✅ Accepted
- **Contexto:** UC02 maneja datos con diferentes niveles de sensibilidad (foto con EXIF = 🔴 Crítico, ubicación generalizada = 🟢 Público).
- **Decisión:** Incluir clasificación de sensibilidad en cada flujo de datos del DFD, con controles específicos por nivel.
- **Consecuencias:**
  - ✅ Visibilidad de flujos de datos sensibles
  - ✅ Identificación de puntos de control de privacidad
  - ✅ Base para DPIA (Data Protection Impact Assessment)
  - ⚠️ Requiere actualización con cambios de arquitectura
  - ⚠️ Puede volverse complejo con muchos flujos
  - ⚠️ Necesita validación con security team

### 16.8. ADR-MA-UC02-008: Offline-First como Artefacto Primario

- **Estado**: ✅ Accepted
- **Contexto:** El 40% de los registros NN ocurren en zonas sin conectividad; offline-first no es opcional.
- **Decisión:** Modelar offline-first como artefacto primario en todos los diagrams (C4, Event Storming, User Journey, Domain Storytelling, DFD).
- **Consecuencias:**
  - ✅ Offline-first visible en todos los niveles
  - ✅ Mejor diseño de KIDŌ Engine
  - ✅ UX optimizada para campo
  - ⚠️ Complejidad de todos los artefactos aumenta
  - ⚠️ Requiere expertise en offline-first
  - ⚠️ Necesita testing exhaustivo de sync

### 16.9. ADR-MA-UC02-009: Legal Hold como Flujo Transversal

- **Estado**: ✅ Accepted
- **Contexto:** Legal Hold puede activarse en cualquier momento si se vincula una denuncia, afectando múltiples componentes.
- **Decisión:** Modelar Legal Hold como flujo transversal en Event Storming y DFD, no como componente aislado.
- **Consecuencias:**
  - ✅ Visibilidad de impacto de Legal Hold
  - ✅ Mejor diseño de activación automática
  - ✅ Trazabilidad de denuncias a equinos
  - ⚠️ Complejidad de diagramas aumenta
  - ⚠️ Requiere coordinación con HOUSHI
  - ⚠️ Necesita documentación clara de triggers

### 16.10. ADR-MA-UC02-010: Deadline Alerts como Componente Dedicado

- **Estado**: ✅ Accepted
- **Contexto:** Las 4 alertas escalonadas (30d, 7d, 0d, +7d) son críticas para cumplimiento regulatorio.
- **Decisión:** Modelar DeadlineCalculator y AlertScheduler como componentes dedicados en C4, con eventos propios en Event Storming.
- **Consecuencias:**
  - ✅ Visibilidad clara de alertas
  - ✅ Fácil evolución de estrategia de alertas
  - ✅ Mejor monitoring de alertas enviadas
  - ⚠️ Complejidad de scheduler
  - ⚠️ Requiere monitoreo de alertas fallidas
  - ⚠️ Necesita escalamiento a SENASA

### 16.11. ADR-MA-UC02-011: EXIF Sanitization como Paso Obligatorio

- **Estado**: ✅ Accepted
- **Contexto:** Los metadatos EXIF pueden contener ubicación exacta y otros datos sensibles; no es opcional.
- **Decisión:** Modelar EXIF Sanitization como paso obligatorio en Event Storming y DFD, con evento propio (FotoReseñaAdjuntada).
- **Consecuencias:**
  - ✅ Privacidad máxima de fotos
  - ✅ Cumplimiento de GDPR Art. 25
  - ✅ Prevención de Information Disclosure
  - ⚠️ Overhead de procesamiento (~100ms)
  - ⚠️ Requiere librería de EXIF processing
  - ⚠️ Posible pérdida de información útil (fecha exacta)

### 16.12. ADR-MA-UC02-012: Location Generalization como Paso Obligatorio

- **Estado**: ✅ Accepted
- **Contexto:** Las coordenadas exactas del hallazgo pueden poner en riesgo al equino (cazadores, traficantes) y al denunciante.
- **Decisión:** Modelar Location Generalization como paso obligatorio en Event Storming y DFD, con evento propio y algoritmo de generalización.
- **Consecuencias:**
  - ✅ Seguridad del equino protegida
  - ✅ Privacidad del denunciante protegida
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Menor precisión para investigaciones
  - ⚠️ Requiere algoritmo de generalización robusto
  - ⚠️ Posible frustración de rescatistas

---

## 17. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-MA-UC02-001** | Artefactos desactualizados vs. código | 4 | 3 | 12 | Living documentation + CI/CD validation | Tech Lead |
| **RISK-MA-UC02-002** | Event Storming sin participación de rescatistas reales | 3 | 4 | 12 | Workshop obligatorio con rescatistas + domain experts | Product Owner |
| **RISK-MA-UC02-003** | User Journey basado en supuestos no validados | 3 | 3 | 9 | User research con rescatistas en campo + usability testing | UX Designer |
| **RISK-MA-UC02-004** | Example Mapping genera demasiados examples para reglas de privacidad | 3 | 2 | 6 | Priorización de examples críticos + review con DPO | QA Lead |
| **RISK-MA-UC02-005** | Impact Mapping no incluye métricas de privacidad | 2 | 4 | 8 | Incluir DPO en workshop de Impact Mapping | Product Owner |
| **RISK-MA-UC02-006** | Data Flow no considera flujos offline | 3 | 4 | 12 | Incluir KIDŌ Engine en DFD + validación con security team | Security Engineer |
| **RISK-MA-UC02-007** | C4 Model no refleja complejidad de CRDTs | 2 | 3 | 6 | Documentar CRDTs en C4 Components + validation con architects | Architect |
| **RISK-MA-UC02-008** | Domain Storytelling no cubre casos de Legal Hold | 2 | 4 | 8 | Incluir historia específica de Legal Hold + validación con Legal Counsel | Business Analyst |
| **RISK-MA-UC02-009** | Offline-first no se prueba en condiciones reales de campo | 4 | 4 | 16 | Field testing con rescatistas en zonas sin conectividad | QA Lead |
| **RISK-MA-UC02-010** | EXIF sanitization no elimina todos los metadatos sensibles | 2 | 5 | 10 | Doble validación + testing exhaustivo + audit de privacidad | Security Engineer |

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
| `10_AI_Ethics_Standards.md` | ML en DuplicateDetector |
| `11_Privacy_Framework.md` | Privacidad en Data Flow |
| `Security_Threat_Model.md` | Amenazas STRIDE |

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
| **GDPR Art. 25** | UE | https://gdpr.eu/ | Privacy by design |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **CRDTs** | Various | https://crdt.tech/ | Conflict resolution |
| **Yjs** | Yjs | https://yjs.dev/ | CRDTs implementation |
| **Automerge** | Automerge | https://automerge.org/ | CRDTs implementation |
| **SQLCipher** | Zetetic | https://www.zetetic.net/sqlcipher/ | Local encryption |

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
| **EXIF Processing** | exifr, sharp | Metadata stripping |
| **Geocoding** | Google Maps API, OpenStreetMap | Location generalization |
| **CRDTs** | Yjs, Automerge | Conflict resolution |
| **Encryption** | SQLCipher, libsodium | Local data protection |

---

## 19. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Modern Artifacts con C4 Model (4 niveles), Event Storming, 3 User Journey Maps (Rescatista, Coordinador, Veterinario), 6 Domain Stories, 8 Example Mappings, Impact Mapping, Data Flow Diagrams (2 niveles), matrices de trazabilidad, 12 ADRs y 10 riesgos |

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
- **Anexo O:** GDPR Art. 25 - Privacy by Design (https://gdpr.eu/)
- **Anexo P:** CRDTs Specification (https://crdt.tech/)
- **Anexo Q:** Yjs Documentation (https://yjs.dev/)
- **Anexo R:** Automerge Documentation (https://automerge.org/)
- **Anexo S:** SQLCipher Documentation (https://www.zetetic.net/sqlcipher/)
- **Anexo T:** EXIF Specification (https://www.exif.org/)
- **Anexo U:** Geocoding APIs Documentation (Google Maps, OpenStreetMap)

---

<div align="center">
<i>馬 — "Caballo" — Artefactos modernos como puente entre negocio, privacidad y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los artefactos modernos de diseño del UC UMA-02. Acceso obligatorio para Product Owners, UX Designers, Business Analysts, Domain Architects, Security Engineers y DPOs.</i>
</div>