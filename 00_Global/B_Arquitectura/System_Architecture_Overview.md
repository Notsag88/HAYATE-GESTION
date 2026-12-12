# System Architecture Overview — Arquitectura General del Sistema HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico Transversal — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, CTOs, auditores técnicos y stakeholders técnicos  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios Arquitectónicos Fundamentales](#2-principios-arquitectónicos-fundamentales)
- [3. Patrones de Diseño Arquitectónico](#3-patrones-de-diseño-arquitectónico)
- [4. Diagrama C4 Nivel 1: Contexto del Sistema](#4-diagrama-c4-nivel-1-contexto-del-sistema)
- [5. Diagrama C4 Nivel 2: Contenedores](#5-diagrama-c4-nivel-2-contenedores)
- [6. Diagrama C4 Nivel 3: Componentes (Motor UMA Ejemplo)](#6-diagrama-c4-nivel-3-componentes-motor-uma-ejemplo)
- [7. Arquitectura de Motores de Dominio](#7-arquitectura-de-motores-de-dominio)
- [8. Integración con SHUGO IAM](#8-integración-con-shugo-iam)
- [9. Arquitectura de Datos](#9-arquitectura-de-datos)
- [10. Arquitectura de Seguridad y Criptografía](#10-arquitectura-de-seguridad-y-criptografía)
- [11. Arquitectura de Inteligencia Artificial](#11-arquitectura-de-inteligencia-artificial)
- [12. Arquitectura de Integraciones](#12-arquitectura-de-integraciones)
- [13. Consideraciones de Escalabilidad y Rendimiento](#13-consideraciones-de-escalabilidad-y-rendimiento)
- [14. Consideraciones de Disponibilidad y Resiliencia](#14-consideraciones-de-disponibilidad-y-resiliencia)
- [15. Stack Tecnológico Recomendado](#15-stack-tecnológico-recomendado)
- [16. Decisiones Arquitectónicas Clave (ADRs)](#16-decisiones-arquitectónicas-clave-adrs)
- [17. Referencias Cruzadas](#17-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este documento define la **arquitectura general del sistema HAYATE**, estableciendo los principios, patrones, componentes y relaciones que guiarán el desarrollo de los ~3.800 archivos distribuidos en 15 EPICs y 251 casos de uso.

Es el **documento arquitectónico maestro** que:

- Define los **patrones de diseño** que todos los motores deben seguir
- Establece las **fronteras y contratos** entre componentes
- Documenta la **integración con SHUGO IAM** como sistema de identidad
- Proporciona **diagramas C4** (Context, Container, Component) para visualización
- Establece los **principios no negociables** de la arquitectura
- Incorpora **tecnologías de vanguardia**: IA responsable, criptografía post-cuántica, Digital Twin, Federated Learning, API Economy

### 1.2. Alcance

Este documento cubre:

- ✅ Arquitectura de alto nivel (sistema y contenedores)
- ✅ Arquitectura de motores de dominio (15 motores + 2 transversales)
- ✅ Integración con SHUGO IAM (Identity Provider)
- ✅ Patrones de diseño (Hexagonal, Event Sourcing, CQRS)
- ✅ Arquitectura de datos (persistencia, eventos, caché, data mesh)
- ✅ Arquitectura de seguridad (autenticación, autorización, cifrado PQC)
- ✅ Arquitectura de IA (ML, Computer Vision, NLP, Federated Learning, Edge AI)
- ✅ Arquitectura de integraciones (APIs externas, webhooks, IoT, FHIR)
- ✅ Consideraciones de escalabilidad, disponibilidad y resiliencia
- ✅ API Economy y Marketplace de servicios

### 1.3. Audiencia

- **Arquitectos de software**: Diseño y validación de decisiones técnicas
- **Desarrolladores senior**: Implementación de motores y UCs
- **CTOs / Tech Leads**: Evaluación de viabilidad técnica
- **Auditores técnicos**: Validación de compliance y seguridad
- **Stakeholders técnicos**: Comprensión de capacidades y limitaciones
- **Inversores técnicos**: Evaluación de moats tecnológicos

### 1.4. Evolución de la Versión 2.0

La versión 2.0 incorpora las siguientes tecnologías y decisiones estratégicas:

| Tecnología | Justificación | EPICs Impactados |
|------------|---------------|------------------|
| **Criptografía Post-Cuántica** | Validez legal 20+ años | 01, 08, 12 |
| **Agile Cryptography** | Rotación de algoritmos sin tocar lógica | 00, 12 |
| **Inteligencia Artificial Responsable** | Detección temprana, matching, diagnóstico | 03, 06, 07 |
| **Digital Twin del Equino** | Simulación predictiva de salud | 01, 04, 07 |
| **Federated Learning** | Colaboración sin compartir datos | 07, 12 |
| **Edge AI** | IA en campo offline | 03, 15 |
| **Zero-Knowledge Proofs** | Anonimato de denunciantes | 11, 13 |
| **W3C Verifiable Credentials** | Identidad descentralizada | 01, 06 |
| **FHIR Veterinary** | Interoperabilidad sanitaria | 07, 14 |
| **API Economy** | Monetización de capacidades | 13, 14 |
| **Marketplace de Servicios** | Ecosistema multi-sided | 13 |
| **Confidential Computing** | Procesamiento seguro en cloud | 07, 11 |
| **AIOps** | Observabilidad inteligente | 12, 15 |

---

## 2. Principios Arquitectónicos Fundamentales

### 2.1. Principios No Negociables

| # | Principio | Descripción | Justificación |
|---|-----------|-------------|---------------|
| **P1** | **Inmutabilidad Criptográfica Post-Cuántica** | Todo evento de dominio crítico se sella con hash SHA-512 y firma híbrida (Ed25519 + ML-DSA) | Trazabilidad legal y auditoría forense con validez 20+ años |
| **P2** | **Agile Cryptography** | Arquitectura criptográfica agnóstica que permite rotar algoritmos sin reescribir código de negocio | Preparación para ruptura de algoritmos clásicos |
| **P3** | **Event Sourcing como Patrón Base** | El estado del sistema se reconstruye a partir de eventos inmutables | Replay, debugging, auditoría temporal |
| **P4** | **Offline-First Nativo con Edge AI** | Los rescatistas operan sin conectividad con IA local y sincronizan después | Operación en campo real |
| **P5** | **Multi-Tenancy con Aislamiento Criptográfico** | Cada santuario tiene sus datos aislados y cifrados | Privacidad y compliance |
| **P6** | **API-First con API Economy** | Todas las funcionalidades expuestas vía API RESTful documentada y monetizable | Integración, automatización, extensibilidad |
| **P7** | **Privacy by Design con Soberanía de Datos** | Privacidad integrada desde el diseño con Federated Learning y ZKP | GDPR, AI Act, Ley 25.326, LGPD compliance |
| **P8** | **IA Responsable con Supervisión Humana** | La IA asiste pero nunca decide en decisiones críticas | Ética, fairness, explicabilidad |
| **P9** | **Separación de SHUGO (Identidad) y HAYATE (Dominio)** | SHUGO gestiona "quién eres"; HAYATE gestiona "qué puedes hacer aquí" | Reutilización, especialización, compliance |

### 2.2. Principios de Diseño

| # | Principio | Descripción |
|---|-----------|-------------|
| **D1** | **Domain-Driven Design (DDD)** | Modelado centrado en el dominio equino, bounded contexts claros |
| **D2** | **Hexagonal Architecture (Ports & Adapters)** | Aislamiento de lógica de dominio de infraestructura externa |
| **D3** | **CQRS (Command Query Responsibility Segregation)** | Separación de operaciones de lectura y escritura |
| **D4** | **Microservicios por Motor de Dominio** | Cada motor (UMA, VITA, RESCUE, etc.) es un bounded context independiente |
| **D5** | **Observabilidad Integral con AIOps** | Logs estructurados, métricas (Prometheus), traces distribuidos (OpenTelemetry), detección automática de anomalías |
| **D6** | **Graceful Degradation** | El sistema degrada funcionalidad, no colapsa, ante fallos |
| **D7** | **Testability First** | Arquitectura diseñada para testeo automatizado (unit, integration, E2E) |
| **D8** | **Data Mesh** | Gobernanza distribuida de datos donde cada dominio es dueño de sus datos |
| **D9** | **Interoperabilidad Abierta** | Estándares abiertos (W3C VCs, DIDs, FHIR, OpenAPI) sobre formatos propietarios |

---

## 3. Patrones de Diseño Arquitectónico

### 3.1. Hexagonal Architecture (Ports & Adapters)

Cada motor de dominio implementa **Hexagonal Architecture**:

```plantuml
@startuml Hexagonal_Architecture_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Arquitectura Hexagonal — Motor de Dominio (Ej: UMA con IA y PQC)

package "Dominio (Core)" {
    rectangle "Entity\n(Equino)" as Entity
    rectangle "Value Object\n(Microchip, DID)" as VO
    rectangle "Domain Event\n(EquinoRegistrado)" as DE
    rectangle "Domain Service\n(IdentidadService)" as DS
    rectangle "Digital Twin\n(Simulación)" as DT
}

package "Application Layer" {
    rectangle "Use Case\n(RegistrarEquino)" as UC
    rectangle "Application Service\n(IdentidadAppService)" as AS
    rectangle "DTO\n(EquinoDTO)" as DTO
    rectangle "IA Service\n(DetecciónLesiones)" as IA
}

package "Ports (Interfaces)" {
    rectangle "Input Port\n(IdentidadUseCase)" as IP
    rectangle "Output Port\n(EventRepository)" as OP
    rectangle "Output Port\n(CryptoPort)" as CryptoPort
}

package "Adapters (Infrastructure)" {
    rectangle "REST Controller\n(IdentidadController)" as REST
    rectangle "Event Store Adapter\n(PostgresEventStore)" as ES
    rectangle "Crypto Adapter\n(HybridSignature: Ed25519+ML-DSA)" as Crypto
    rectangle "SHUGO Client\n(ShugoIdentityClient)" as SC
    rectangle "AI Adapter\n(TensorFlow/PyTorch)" as AI
}

' Relaciones
REST --> IP : "invoca"
IP --> UC : "ejecuta"
UC --> AS : "coordina"
AS --> Entity : "manipula"
AS --> DE : "emite"
AS --> DT : "actualiza gemelo"
AS --> OP : "persiste"
OP --> ES : "implementa"
AS --> CryptoPort : "firma"
CryptoPort --> Crypto : "implementa\n(hybrid PQC)"
AS --> IA : "asiste"
IA --> AI : "implementa"
AS --> SC : "sincroniza identidad"

@enduml
```

**Beneficios:**
- **Testabilidad**: El dominio se prueba sin infraestructura
- **Flexibilidad**: Cambiar base de datos, algoritmo criptográfico o modelo de IA no afecta el dominio
- **Claridad**: Separación explícita de responsabilidades
- **Agile Crypto**: Rotación de algoritmos criptográficos sin tocar lógica de negocio

### 3.2. Event Sourcing + CQRS

```plantuml
@startuml Event_Sourcing_CQRS_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Event Sourcing + CQRS — Flujo de Comando y Consulta con PQC

' Command Side
rectangle "Command Side" as CommandSide {
    rectangle "API REST\n(POST /equinos)" as CommandAPI
    rectangle "Command Handler\n(RegistrarEquinoHandler)" as CommandHandler
    rectangle "Aggregate\n(Equino)" as Aggregate
    rectangle "Event Store\n(Eventos Inmutables\nSHA-512 + ML-DSA)" as EventStore
}

' Query Side
rectangle "Query Side" as QuerySide {
    rectangle "API REST\n(GET /equinos/{id})" as QueryAPI
    rectangle "Query Handler\n(ConsultarEquinoHandler)" as QueryHandler
    rectangle "Read Model\n(EquinoView)" as ReadModel
    rectangle "Read Database\n(PostgreSQL / Elasticsearch)" as ReadDB
}

' Proyección
rectangle "Projection" as Projection {
    rectangle "Event Projector\n(EquinoProjector)" as Projector
}

' AI Side
rectangle "AI Side" as AISide {
    rectangle "ML Model\n(DetecciónLesiones)" as MLModel
    rectangle "Federated Learning\n(Entrenamiento colaborativo)" as FL
}

' Flujo
CommandAPI --> CommandHandler : "1. Ejecuta comando"
CommandHandler --> Aggregate : "2. Aplica al aggregate"
Aggregate --> EventStore : "3. Persiste evento\n(EquinoRegistrado)\ncon firma híbrida PQC"
EventStore --> Projector : "4. Dispara proyección"
Projector --> ReadModel : "5. Actualiza read model"
ReadModel --> ReadDB : "6. Persiste vista"

QueryAPI --> QueryHandler : "7. Consulta"
QueryHandler --> ReadDB : "8. Lee de read model"
ReadDB --> QueryAPI : "9. Retorna DTO"

MLModel --> Aggregate : "10. Asiste decisión\n(explicabilidad)"
FL --> MLModel : "11. Entrena sin\ncompartir datos"

@enduml
```

**Beneficios:**
- **Auditabilidad completa**: Cada cambio es un evento inmutable con firma PQC
- **Replay temporal**: Reconstruir estado en cualquier punto del tiempo
- **Escalabilidad de lectura**: Read models optimizados para consultas
- **Desacoplamiento**: Command y Query evolucionan independientemente
- **IA integrada**: Modelos de ML asisten decisiones con explicabilidad

### 3.3. Multi-Tenancy

```plantuml
@startuml Multi_Tenancy_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Multi-Tenancy — Aislamiento de Datos por Santuario con Confidential Computing

package "Tenant A (Santuario 'El Refugio')" {
    database "Schema A\n(Cifrado AES-256-GCM)" as SchemaA {
        collections "equinos" as EqA
        collections "historial_clinico\n(Confidential Computing)" as HcA
    }
}

package "Tenant B (Santuario 'Los Andes')" {
    database "Schema B\n(Cifrado AES-256-GCM)" as SchemaB {
        collections "equinos" as EqB
        collections "historial_clinico\n(Confidential Computing)" as HcB
    }
}

package "Shared Services" {
    rectangle "SHUGO IAM\n(Identidad Multi-Tenant)" as SHUGO
    rectangle "KIZUSHI\n(Event Store Global\ncon tenant_id)" as KIZUSHI
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "AI Platform\n(Federated Learning)" as AI
}

' Relaciones
SHUGO --> SchemaA : "Autentica usuarios\nTenant A"
SHUGO --> SchemaB : "Autentica usuarios\nTenant B"
SchemaA --> KIZUSHI : "Emite eventos\n(tenant_id=A,\nfirma PQC)"
SchemaB --> KIZUSHI : "Emite eventos\n(tenant_id=B,\nfirma PQC)"
OMOTE --> SchemaA : "Publica datos\n(anonimizados,\nZKP)"
OMOTE --> SchemaB : "Publica datos\n(anonimizados,\nZKP)"
SchemaA --> AI : "Entrena modelos\n(Federated Learning)"
SchemaB --> AI : "Entrena modelos\n(Federated Learning)"

@enduml
```

**Estrategia**: **Schema-per-Tenant** para aislamiento máximo, con event store global para trazabilidad transversal y Federated Learning para colaboración sin compartir datos.

---

## 4. Diagrama C4 Nivel 1: Contexto del Sistema

```plantuml
@startuml C4_Context_v2
!include <C4/C4_Context>

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title C4 Nivel 1: Contexto del Sistema — HAYATE (疾風) v2.0

Person(rescatista, "Rescatista", "Opera en campo con Edge AI, rescata equinos en riesgo")
Person(veterinario, "Veterinario", "Gestiona salud clínica con IA asistida y FHIR")
Person(adoptante, "Adoptante", "Adopta equinos rescatados con VC verificable")
Person(donante, "Donante", "Financia operaciones con transparencia ZKP")
Person(admin, "Administrador de Santuario", "Gestiona operaciones del santuario")
Person(investigador, "Investigador IA", "Consume datos anonimizados para research")

System(hayate, "HAYATE", "Plataforma de Gestión Equina Premium\ncon IA, PQC, Digital Twin y API Economy")

System_Ext(senasa, "SENASA / USDA / EFSA", "Organismos sanitarios\nReportes y certificados")
System_Ext(shugo, "SHUGO IAM", "Sistema de Gestión de Identidades\nAutenticación y autorización PQC")
System_Ext(fei, "FEI / Stud Books", "Federaciones ecuestres\nRegistros genealógicos con DIDs")
System_Ext(pasarela, "Pasarelas de Pago", "MercadoPago, Stripe, PayPal\nProcesamiento PCI DSS")
System_Ext(erp, "ERP / Contabilidad", "SAP, Xero, QuickBooks\nGestión financiera")
System_Ext(aseguradora, "Aseguradoras Ecuestres", "Underwriting con API\nClaims automatizados")
System_Ext(ai_act, "Autoridades de IA", "AI Act UE, FTC\nRegulación de IA responsable")
System_Ext(nist, "NIST / ENISA", "Autoridades PQC\nValidación de algoritmos")

rescatista --> hayate : "Rescata equinos\n(Edge AI, offline)"
veterinario --> hayate : "Gestiona salud clínica\n(IA asistida, FHIR)"
adoptante --> hayate : "Adopta equinos\n(portal público, VC)"
donante --> hayate : "Dona fondos\n(transparencia ZKP)"
admin --> hayate : "Gestiona operaciones"
investigador --> hayate : "Consume datos\nanonimizados"

hayate --> senasa : "Reporta enfermedades\n(certificados FHIR)"
hayate --> shugo : "Autentica usuarios\n(OIDC/OAuth 2.0\nhybrid KEM)"
hayate --> fei : "Valida genealogía\n(DIDs, APIs oficiales)"
hayate --> pasarela : "Procesa donaciones\n(PCI DSS)"
hayate --> erp : "Sincroniza finanzas\n(conciliación)"
hayate --> aseguradora : "API de underwriting\ny fraud detection"
hayate --> ai_act : "Compliance de IA\n(explicabilidad, fairness)"
hayate --> nist : "Validación PQC\n(FIPS 203, 204, 205)"

@enduml
```

---

## 5. Diagrama C4 Nivel 2: Contenedores

```plantuml
@startuml C4_Container_v2
!include <C4/C4_Container>

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title C4 Nivel 2: Contenedores — HAYATE (疾風) v2.0

Person(admin, "Administrador", "Gestiona santuario")
Person(rescatista, "Rescatista", "Opera en campo")
Person(adoptante, "Adoptante", "Adopta equinos")
Person(veterinario, "Veterinario", "Atiende clínicamente")

System_Boundary(hayate, "HAYATE") {
    Container(web_app, "Web Application", "React / Next.js", "Portal administrativo y público con IA")
    Container(mobile_app, "Mobile App", "React Native / Flutter", "App offline-first con Edge AI")
    Container(api_gateway, "API Gateway", "Kong / AWS API Gateway", "Rate limiting, auth, routing, monetization")
    
    Container(uma_service, "UMA Service", "Node.js / NestJS", "Motor de identidad equina + Digital Twin")
    Container(vita_service, "VITA Service", "Node.js / NestJS", "Motor veterinario con FHIR + IA")
    Container(rescue_service, "RESCUE Service", "Node.js / NestJS", "Motor de rescate con Edge AI")
    Container(match_service, "MATCH Service", "Node.js / NestJS", "Motor de adopción con ML + Smart Contracts")
    Container(omote_service, "OMOTE Service", "Node.js / NestJS", "Motor de portal público + Marketplace")
    Container(ai_platform, "AI Platform", "Python / TensorFlow", "Modelos ML, Federated Learning, AIOps")
    
    Container(event_store, "Event Store", "PostgreSQL + Event Sourcing", "Store de eventos inmutables (KIZUSHI)\nSHA-512 + firma híbrida PQC")
    Container(read_db, "Read Database", "PostgreSQL / Elasticsearch", "Read models para consultas")
    Container(cache, "Cache", "Redis", "Sesiones, read models frecuentes")
    Container(data_lake, "Data Lake", "AWS S3 + Glue", "Datos anonimizados para ML y research")
    
    Container(message_queue, "Message Queue", "RabbitMQ / AWS SQS", "Eventos asíncronos entre servicios")
    Container(file_storage, "File Storage", "AWS S3 / MinIO", "Imágenes, documentos, DICOM")
    Container(vc_issuer, "VC Issuer", "W3C Verifiable Credentials", "Emisión de Pasaportes y certificados")
}

System_Ext(shugo, "SHUGO IAM", "Identity Provider\n(OIDC/OAuth 2.0\nhybrid KEM PQC)")
System_Ext(senasa, "SENASA", "APIs oficiales FHIR")
System_Ext(fei, "FEI / Stud Books", "APIs genealógicas")
System_Ext(aseguradora, "Aseguradoras", "API de underwriting")

admin --> web_app : "HTTPS"
rescatista --> mobile_app : "HTTPS / Offline + Edge AI"
adoptante --> web_app : "HTTPS"
veterinario --> web_app : "HTTPS + FHIR"

web_app --> api_gateway : "HTTPS"
mobile_app --> api_gateway : "HTTPS"

api_gateway --> uma_service : "REST"
api_gateway --> vita_service : "REST"
api_gateway --> rescue_service : "REST"
api_gateway --> match_service : "REST"
api_gateway --> omote_service : "REST"
api_gateway --> ai_platform : "REST / gRPC"

uma_service --> event_store : "Eventos con firma PQC"
vita_service --> event_store : "Eventos con firma PQC"
rescue_service --> event_store : "Eventos con firma PQC"
match_service --> event_store : "Eventos con firma PQC"
omote_service --> event_store : "Eventos con firma PQC"

event_store --> message_queue : "Publica eventos"
message_queue --> read_db : "Proyecta read models"
message_queue --> ai_platform : "Entrena modelos (FL)"

uma_service --> cache : "Lee/escribe"
vita_service --> cache : "Lee/escribe"

uma_service --> file_storage : "Sube documentos"
vita_service --> file_storage : "Sube DICOM"
vita_service --> data_lake : "Datos anonimizados"

api_gateway --> shugo : "Valida tokens\n(OIDC hybrid KEM)"
uma_service --> vc_issuer : "Emite VCs"
match_service --> vc_issuer : "Emite VC de adopción"

uma_service --> senasa : "API FHIR"
uma_service --> fei : "API genealógica"
omote_service --> aseguradora : "API de underwriting"

@enduml
```

---

## 6. Diagrama C4 Nivel 3: Componentes (Motor UMA Ejemplo)

```plantuml
@startuml C4_Component_UMA_v2
!include <C4/C4_Component>

skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title C4 Nivel 3: Componentes — Motor UMA (Identidad Equina) v2.0

Container(api_gateway, "API Gateway", "Kong", "Routing, auth, monetization")
Container(uma_service, "UMA Service", "NestJS", "Motor de identidad equina")
Container(event_store, "Event Store", "PostgreSQL", "Eventos inmutables PQC")
Container(read_db, "Read Database", "PostgreSQL / Elasticsearch", "Read models para consultas")
Container(ai_platform, "AI Platform", "TensorFlow", "Modelos ML")
Container(vc_issuer, "VC Issuer", "W3C", "Emisión de credenciales")

Boundary(uma_boundary, "UMA Service") {
    Component(uma_controller, "UMA Controller", "REST Controller", "POST /equinos, GET /equinos/{id}")
    Component(uma_app_service, "IdentidadAppService", "Application Service", "Coordina use cases")
    Component(registrar_equino_uc, "RegistrarEquinoUseCase", "Use Case", "Lógica de registro")
    Component(equino_aggregate, "Equino Aggregate", "Domain Aggregate", "Entidad raíz + invariants")
    Component(digital_twin, "DigitalTwinService", "Domain Service", "Simulación predictiva")
    Component(equino_projector, "EquinoProjector", "Event Projector", "Proyecta eventos a read model")
    Component(crypto_module, "CryptoModule", "Agile Crypto", "Hybrid signatures: Ed25519 + ML-DSA")
    Component(shugo_client, "ShugoClient", "External Service Client", "Sincroniza con SHUGO IAM")
    Component(vc_client, "VcClient", "W3C VC Client", "Emite Verifiable Credentials")
    Component(ai_client, "AiClient", "AI Service Client", "Detección de lesiones")
}

api_gateway --> uma_controller : "REST"
uma_controller --> uma_app_service : "invoca"
uma_app_service --> registrar_equino_uc : "ejecuta"
registrar_equino_uc --> equino_aggregate : "crea"
equino_aggregate --> digital_twin : "actualiza gemelo"
equino_aggregate --> event_store : "persiste evento\n(EquinoRegistrado)\ncon firma PQC"
event_store --> equino_projector : "dispara"
equino_projector --> read_db : "actualiza read model"
uma_app_service --> crypto_module : "firma documento"
crypto_module --> event_store : "SHA-512 + ML-DSA"
uma_app_service --> shugo_client : "sincroniza identidad"
uma_app_service --> vc_client : "emite VC"
vc_client --> vc_issuer : "firma credencial"
uma_app_service --> ai_client : "detecta lesiones"
ai_client --> ai_platform : "inference"

@enduml
```

---

## 7. Arquitectura de Motores de Dominio

### 7.1. Tabla Maestra de Motores

| # | Motor | Kanji | Significado | EPIC | Prefijo UC | Responsabilidad Principal | Tecnologías Clave |
|---|-------|-------|-------------|------|------------|--------------------------|-------------------|
| 1 | **UMA** | 馬 | Caballo | 01 | UMA | Identidad y ciclo de vida equino | Digital Twin, VCs, DIDs, PQC |
| 2 | **VAL** | — | Vida Activa | 02 | VAL | Historial competitivo y rendimiento | ML Predictivo, Antidoping |
| 3 | **RESCUE** | — | Rescate | 03 | RES | Operaciones de rescate y emergencia | Edge AI, Computer Vision, Offline |
| 4 | **KAIFUKU** | 回復 | Recuperación | 04 | KAI | Rehabilitación y bienestar | Digital Twin, IA de QoL |
| 5 | **SHŪTEN** | 終点 | Punto final | 05 | SHU | Transición y retiro | ML de envejecimiento |
| 6 | **MATCH** | — | Matching | 06 | MAT | Adopción y apadrinamiento | ML Matching, Smart Contracts, VCs |
| 7 | **VITA** | 生命 | Vida | 07 | VIT | Gestión veterinaria integral | FHIR, Federated Learning, NLP |
| 8 | **MEMORIA** | — | Memoria | 08 | MEM | Fallecimiento y post-mortem | PQC, LTV, ZKP |
| 9 | **TENPO** | 店舗 | Local/Establecimiento | 09 | TEN | Instalaciones y logística | IoT, trazabilidad de lotes |
| 10 | **HITO** | 人 | Persona | 10 | HIT | Actores humanos y SHUGO | OIDC, ReBAC, JIT, Break-Glass |
| 11 | **HOUSHI** | 法司 | Jurista | 11 | HOU | Marco legal y expedientes | ZKP, Confidential Computing |
| 12 | **KIZUSHI** | 記録士 | Archivista | 12 | KIZ | Trazabilidad y auditoría | Event Sourcing, SHA-512, AIOps |
| 13 | **OMOTE** | 表 | Superficie/Cara pública | 13 | OMO | Portal público y financiación | API Economy, Marketplace, ZKP |
| 14 | **TSUNAGU** | 繋ぐ | Conectar | 14 | TSU | Integraciones e IoT | FHIR, APIs oficiales, Webhooks |
| 15 | **KIDŌ** | 稼働 | Operación | 15 | KID | Offline-first y resiliencia | CRDTs, Edge AI, Chaos Engineering |
| T1 | **KIZUNA** | 絆 | Vínculo | Transversal | — | Motor ReBAC (relaciones) | ReBAC, tuples |
| T2 | **NOTIFY** | — | Notificación | Transversal | — | Motor de notificaciones | Multi-canal, templates |

### 7.2. Fronteras y Contratos entre Motores

```plantuml
@startuml Motor_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Fronteras y Contratos entre Motores de Dominio — HAYATE v2.0

package "Dominio Equino" {
    rectangle "UMA\n(Identidad + Digital Twin)" as UMA
    rectangle "VAL\n(Vida Activa + ML)" as VAL
    rectangle "RESCUE\n(Rescate + Edge AI)" as RESCUE
    rectangle "KAIFUKU\n(Rehabilitación + IA QoL)" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro)" as SHUTEN
    rectangle "MATCH\n(Adopción + Smart Contract)" as MATCH
    rectangle "VITA\n(Veterinaria + FHIR + FL)" as VITA
    rectangle "MEMORIA\n(Fallecimiento + PQC)" as MEMORIA
}

package "Dominio Operativo" {
    rectangle "TENPO\n(Instalaciones + IoT)" as TENPO
    rectangle "HITO\n(Actores + SHUGO)" as HITO
    rectangle "HOUSHI\n(Legal + ZKP)" as HOUSHI
}

package "Dominio Transversal" {
    rectangle "KIZUSHI\n(Auditoría + AIOps)" as KIZUSHI
    rectangle "OMOTE\n(Portal + Marketplace)" as OMOTE
    rectangle "TSUNAGU\n(Integraciones + FHIR)" as TSUNAGU
    rectangle "KIDŌ\n(Offline + Edge AI)" as KIDO
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "NOTIFY\n(Notificaciones)" as NOTIFY
    rectangle "AI PLATFORM\n(ML + Federated Learning)" as AI
}

' Relaciones de dominio
UMA --> VAL : "Historial de vida"
UMA --> RESCUE : "Identidad del equino"
RESCUE --> KAIFUKU : "Equino rescatado"
KAIFUKU --> SHUTEN : "Equino rehabilitado"
SHUTEN --> MATCH : "Equino apto para adopción"
VITA --> KAIFUKU : "Plan terapéutico"
VITA --> MEMORIA : "Certificación de fallecimiento"
MATCH --> OMOTE : "Perfil público de adopción"
TENPO --> RESCUE : "Instalaciones de cuarentena"
HITO --> MATCH : "Adoptante verificado"
HOUSHI --> MEMORIA : "Expediente judicial"

' Relaciones transversales
UMA --> KIZUSHI : "Eventos de identidad\n(firma PQC)"
VAL --> KIZUSHI : "Eventos de rendimiento"
RESCUE --> KIZUSHI : "Eventos de rescate"
VITA --> KIZUSHI : "Eventos clínicos"
MATCH --> KIZUSHI : "Eventos de adopción"
KIZUSHI --> OMOTE : "Métricas de transparencia"
TSUNAGU --> SENASA : "APIs FHIR oficiales"
KIDO --> RESCUE : "Offline-first + Edge AI"
KIZUNA --> HITO : "Relaciones ReBAC"
NOTIFY --> HITO : "Notificaciones a actores"
AI --> VITA : "Federated Learning"
AI --> MATCH : "ML Matching"
AI --> RESCUE : "Computer Vision"

@enduml
```

---

## 8. Integración con SHUGO IAM

### 8.1. Arquitectura de Integración

```plantuml
@startuml SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Integración HAYATE ↔ SHUGO IAM v2.0

package "HAYATE" {
    rectangle "HITO Engine\n(Actores Humanos)" as HITO
    rectangle "API Gateway\n(hybrid KEM)" as APIGW
    rectangle "KIZUSHI\n(Auditoría PQC)" as KIZUSHI
}

package "SHUGO IAM" {
    rectangle "Identity Provider\n(OIDC/OAuth 2.0\nhybrid KEM: X25519+ML-KEM)" as IdP
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
    rectangle "KAGI\n(Authentication PQC)" as KAGI
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA_SHUGO
    rectangle "TORII\n(Authorization)" as TORII
}

' Flujo de autenticación
HITO --> IdP : "1. Redirige a login\n(OIDC Authorization Code)"
IdP --> KAGI : "2. Autentica credenciales"
KAGI --> IdP : "3. Retorna tokens\n(ID + Access + Refresh)"
IdP --> HITO : "4. Tokens JWT"

' Flujo de autorización
APIGW --> TORII : "5. Valida permisos\n(Access Token)"
TORII --> KIZUNA_SHUGO : "6. Evalúa relaciones\n(ReBAC)"
KIZUNA_SHUGO --> TORII : "7. Permite/Deniega"
TORII --> APIGW : "8. Forward o 403"

' Sincronización de identidad
HITO --> KAGAMI : "9. Crea/actualiza identidad\n(SCIM)"
KAGAMI --> HITO : "10. Confirma provisioning"

' Auditoría
HITO --> KIZUSHI : "11. Log de acciones\n(actor + acción + recurso)"
KIZUSHI --> KIZUSHI : "12. Sella con hash\n(SHA-512 + ML-DSA)"

@enduml
```

### 8.2. Contrato de Integración

| Aspecto | Detalle |
|---------|---------|
| **Protocolo** | OIDC 1.0 / OAuth 2.0 |
| **Cifrado de transporte** | TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber) |
| **Endpoints** | `/authorize`, `/token`, `/userinfo`, `/logout`, `/.well-known/openid-configuration` |
| **Token Format** | JWT (RS256 + ML-DSA para future-proof) |
| **Token Lifetime** | Access Token: 15 min, Refresh Token: 7 días |
| **Scopes** | `openid`, `profile`, `email`, `hayate.roles`, `hayate.tenant`, `hayate.equinos:read`, `hayate.equinos:write` |
| **Provisioning** | SCIM 2.0 (`/Users`, `/Groups`) |
| **ReBAC** | KIZUNA de SHUGO evalúa relaciones `sujeto:tipo:id → objeto:tipo:id` |
| **Multi-Tenancy** | Header `X-Tenant-ID` en todas las requests |
| **Break-Glass** | SHUGO PAM para acceso de emergencia con auditoría reforzada |
| **JIT Access** | Aprobación workflow con expiración automática |
| **DIDs** | Soporte futuro para identidad descentralizada |

---

## 9. Arquitectura de Datos

### 9.1. Estrategia de Persistencia

| Tipo de Dato | Tecnología | Justificación |
|--------------|------------|---------------|
| **Event Store** (KIZUSHI) | PostgreSQL + Tablas inmutables | ACID, hash SHA-512 encadenado, WORM, firma híbrida PQC |
| **Read Models** | PostgreSQL + Elasticsearch | Consultas complejas, full-text search |
| **Cache** | Redis | Sesiones, read models frecuentes, rate limiting |
| **File Storage** | AWS S3 / MinIO | Imágenes, documentos, DICOM, videos |
| **Search** | Elasticsearch | Búsqueda de equinos, adoptantes, expedientes |
| **Time Series** | InfluxDB / TimescaleDB | Métricas IoT (wearables, sensores) |
| **Graph** | Neo4j (opcional) | Relaciones complejas (genealogía, ReBAC) |
| **Data Lake** | AWS S3 + Glue + Athena | Datos anonimizados para ML y research |
| **Vector DB** | Pinecone / Weaviate | Embeddings para NLP y recomendaciones |

### 9.2. Modelo de Datos de Alto Nivel

```plantuml
@startuml Data_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Datos de Alto Nivel — HAYATE (疾風) v2.0

entity "Equino" as Equino {
    * id: UUID
    * did: string (W3C DID)
    --
    microchip: string
    ueln: string
    nombre: string
    especie: string
    raza: string
    sexo: string
    fecha_nacimiento: date
    estado_vital: enum
    digital_twin_id: UUID
    tenant_id: UUID
}

entity "DigitalTwin" as DT {
    * id: UUID
    --
    equino_id: UUID
    modelo_salud: JSONB
    modelo_rendimiento: JSONB
    modelo_envejecimiento: JSONB
    prediccion_enfermedad: float
    prediccion_lesion: float
    qol_score: float
}

entity "ActorHumano" as Actor {
    * id: UUID
    * did: string (W3C DID)
    --
    shugo_identity_id: string
    tipo: enum
    email: string
    consentimientos: JSONB
    tenant_id: UUID
}

entity "EventoDominio" as Evento {
    * id: UUID
    --
    tipo: string
    aggregate_id: UUID
    aggregate_type: string
    payload: JSONB
    timestamp: datetime
    actor_id: UUID
    hash_anterior: string (SHA-512)
    hash_actual: string (SHA-512)
    firma_clasica: string (Ed25519)
    firma_pqc: string (ML-DSA)
    tenant_id: UUID
}

entity "ModeloIA" as ModeloIA {
    * id: UUID
    --
    tipo: enum (CV, NLP, ML, Matching)
    version: string
    accuracy: float
    fairness_score: float
    training_data_ref: string
    federated: boolean
}

entity "VerifiableCredential" as VC {
    * id: UUID
    --
    tipo: enum (Pasaporte, Adopcion, Veterinario)
    subject_did: string
    issuer_did: string
    claims: JSONB
    proof: JSONB (firma híbrida PQC)
    expiration: datetime
}

' Relaciones
Equino ||--o| DT : "tiene gemelo"
Equino ||--o{ Evento : "genera"
Equino ||--o{ VC : "tiene"
Actor ||--o{ Evento : "genera"
Actor ||--o{ Equino : "gestiona"
ModeloIA ||--o{ Equino : "predice sobre"

@enduml
```

---

## 10. Arquitectura de Seguridad y Criptografía

### 10.1. Capas de Seguridad

| Capa | Mecanismo | Implementación |
|------|-----------|----------------|
| **Perímetro** | WAF, Rate Limiting | AWS WAF, Kong Rate Limiting |
| **Autenticación** | OIDC/OAuth 2.0, MFA, Passwordless | SHUGO IAM (KAGI) con hybrid KEM |
| **Autorización** | RBAC + ABAC + ReBAC | SHUGO IAM (TORII + KIZUNA) |
| **Aplicación** | Input validation, sanitization | Zod, Helmet, CORS |
| **Datos en tránsito** | TLS 1.3 con hybrid KEM | HTTPS, mTLS entre servicios |
| **Datos en reposo** | AES-256-GCM | PostgreSQL TDE, S3 SSE |
| **Secrets** | Vault | AWS Secrets Manager, HashiCorp Vault |
| **Auditoría** | Event Sourcing + WORM | KIZUSHI (SHA-512 + ML-DSA encadenado) |
| **Privacidad** | Consent management, ZKP, Federated Learning | HITO Engine, GDPR compliance |
| **Confidential Computing** | Enclaves seguros | AWS Nitro Enclaves, Intel TDX |
| **IA** | Explicabilidad, fairness, supervisión humana | AI Ethics Board, auditorías trimestrales |

### 10.2. Estrategia de Agile Cryptography

```plantuml
@startuml Agile_Crypto
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Agile Cryptography — Rotación de Algoritmos sin tocar lógica de negocio

package "Business Logic" {
    rectangle "RegistrarEquinoUseCase" as UC
    rectangle "GenerarPasaporteUseCase" as UC2
}

package "Crypto Module (Abstract)" {
    rectangle "ICryptoService" as ICrypto
    rectangle "IHashService" as IHash
    rectangle "ISignatureService" as ISig
}

package "Implementaciones" {
    rectangle "SHA512HashService" as SHA512
    rectangle "SHA3_512HashService" as SHA3
    rectangle "HybridSignatureService\n(Ed25519 + ML-DSA)" as Hybrid
    rectangle "ML_DSASignatureService" as MLDSA
    rectangle "SLH_DSASignatureService" as SLHDSA
}

UC --> ICrypto : "usa"
UC2 --> ISig : "firma"
ICrypto --> IHash : "hash"
ICrypto --> ISig : "firma"
IHash --> SHA512 : "implementa"
IHash --> SHA3 : "implementa (futuro)"
ISig --> Hybrid : "implementa (actual)"
ISig --> MLDSA : "implementa (futuro)"
ISig --> SLHDSA : "implementa (backup)"

note right of Hybrid
  Si Ed25519 se rompe en 2035,
  ML-DSA sigue siendo válido.
  Sistema puede rotar a
  solo ML-DSA sin invalidar
  documentos históricos.
end note

@enduml
```

### 10.3. Flujo de Autenticación y Autorización

```plantuml
@startuml Auth_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Autenticación y Autorización con PQC

actor Usuario
participant "Frontend\n(Web/Mobile)" as Frontend
participant "API Gateway\n(hybrid KEM)" as GW
participant "SHUGO IAM\n(IdP PQC)" as SHUGO
participant "HAYATE\n(Application)" as HAYATE
participant "KIZUSHI\n(Auditoría PQC)" as KIZUSHI
participant "AI Platform" as AI

Usuario -> Frontend : 1. Intenta acceder
Frontend -> SHUGO : 2. Redirige a /authorize\n(TLS 1.3 hybrid KEM)
SHUGO -> Usuario : 3. Login + MFA + Passwordless
Usuario -> SHUGO : 4. Credenciales
SHUGO -> Frontend : 5. Authorization Code
Frontend -> SHUGO : 6. POST /token (code)
SHUGO -> Frontend : 7. Access + ID + Refresh Tokens\n(JWT con ML-DSA)
Frontend -> GW : 8. GET /equinos (Bearer Token)
GW -> SHUGO : 9. Valida token (introspection)
SHUGO -> GW : 10. Token válido + claims
GW -> HAYATE : 11. Forward request + tenant_id
HAYATE -> HAYATE : 12. Evalúa permisos\n(RBAC/ABAC/ReBAC)
HAYATE -> AI : 13. IA asiste decisión\n(explicabilidad)
AI --> HAYATE : 14. Sugerencia + explicación
HAYATE -> KIZUSHI : 15. Log de acceso\n(SHA-512 + ML-DSA)
KIZUSHI -> KIZUSHI : 16. Sella evento\n(hash encadenado)
HAYATE -> GW : 17. Response (200 OK)
GW -> Frontend : 18. JSON data
Frontend -> Usuario : 19. Renderiza

@enduml
```

---

## 11. Arquitectura de Inteligencia Artificial

### 11.1. Plataforma de IA

```plantuml
@startuml AI_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Arquitectura de IA — HAYATE (疾風)

package "AI Platform" {
    rectangle "Model Registry\n(Versionado de modelos)" as Registry
    rectangle "Training Pipeline\n(Federated Learning)" as Training
    rectangle "Inference Engine\n(Serving)" as Inference
    rectangle "Monitoring\n(Drift, Fairness)" as Monitoring
    rectangle "Explainability\n(XAI)" as XAI
}

package "Modelos en Producción" {
    rectangle "Computer Vision\n(Detección de lesiones)" as CV
    rectangle "NLP\n(Extracción de HC)" as NLP
    rectangle "ML Predictivo\n(Detección temprana)" as MLPred
    rectangle "ML Matching\n(Compatibilidad)" as MLMatch
    rectangle "Fraud Detection\n(Donaciones)" as Fraud
    rectangle "Generative AI\n(Reportes)" as GenAI
}

package "Edge AI" {
    rectangle "Mobile Model\n(Detección en campo)" as Edge
}

package "Data Sources" {
    rectangle "Data Lake\n(Anonimizado)" as Lake
    rectangle "Federated Gradients\n(Sin compartir datos)" as FL
}

Registry --> Training : "versiona"
Training --> Inference : "despliega"
Inference --> CV : "sirve"
Inference --> NLP : "sirve"
Inference --> MLPred : "sirve"
Inference --> MLMatch : "sirve"
Inference --> Fraud : "sirve"
Inference --> GenAI : "sirve"
Inference --> Edge : "exporta (TFLite)"

Monitoring --> Inference : "monitorea"
XAI --> Inference : "explica"

Lake --> Training : "entrena"
FL --> Training : "gradientes\n(sin datos)"

@enduml
```

### 11.2. Principios de IA Responsable

| Principio | Implementación |
|-----------|----------------|
| **Explicabilidad** | Todo modelo crítico debe explicar sus decisiones (SHAP, LIME) |
| **Fairness** | Auditoría trimestral de sesgos (disparate impact < 5%) |
| **Privacidad** | Federated Learning para entrenar sin compartir datos sensibles |
| **Supervisión humana** | IA asiste, nunca decide en decisiones críticas (eutanasia, adopción) |
| **Transparencia** | Usuarios saben cuándo interactúan con IA |
| **Derecho a opt-out** | Usuarios pueden excluir sus datos del entrenamiento |
| **Robustez** | Testing adversarial, monitoring de drift |

---

## 12. Arquitectura de Integraciones

### 12.1. Tipos de Integraciones

| Tipo | Tecnología | Ejemplos |
|------|------------|----------|
| **APIs REST Oficiales** | HTTP/REST + OAuth 2.0 | SENASA (FHIR), FEI, Stud Books |
| **Webhooks** | HTTP POST + HMAC | Pasarelas de pago, notificaciones |
| **IoT / Wearables** | MQTT, HTTP | Monitores cardíacos, GPS, sensores |
| **ERP / Contabilidad** | REST, SOAP | SAP, Xero, QuickBooks |
| **Email / SMS** | SMTP, APIs | SendGrid, Twilio, AWS SES |
| **Firma Electrónica** | REST APIs | DocuSign, Adobe Sign |
| **Geolocalización** | REST APIs | Google Maps, OpenStreetMap |
| **Redes Sociales** | OAuth 2.0 + APIs | Facebook, Instagram, Twitter |
| **FHIR Veterinary** | HL7 FHIR | Historiales clínicos, laboratorios |

### 12.2. Patrón de Integración (TSUNAGU Engine)

```plantuml
@startuml Integration_Pattern_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Patrón de Integración — TSUNAGU Engine v2.0

package "HAYATE" {
    rectangle "Motor de Dominio\n(Ej: VITA)" as VITA
    rectangle "TSUNAGU Engine\n(Integration Layer)" as TSUNAGU
    rectangle "Message Queue" as MQ
}

package "External Systems" {
    rectangle "SENASA API\n(FHIR)" as SENASA
    rectangle "Laboratorio API" as LAB
    rectangle "ERP API" as ERP
    rectangle "Aseguradora API" as AS
}

VITA --> TSUNAGU : "1. Solicita integración\n(ej: enviar certificado FHIR)"
TSUNAGU --> TSUNAGU : "2. Aplica transformaciones\n(mapping, validation)"
TSUNAGU --> MQ : "3. Encola request\n(async)"
MQ --> TSUNAGU : "4. Procesa cola"
TSUNAGU --> SENASA : "5. HTTP POST\n(con retry + circuit breaker)"
SENASA --> TSUNAGU : "6. Response (200/4xx/5xx)"
TSUNAGU --> MQ : "7. Encola response"
MQ --> TSUNAGU : "8. Procesa response"
TSUNAGU --> VITA : "9. Notifica resultado\n(evento: CertificadoEnviado)"

@enduml
```

**Patrones implementados:**
- **Circuit Breaker**: Evita cascada de fallos
- **Retry with Exponential Backoff**: Reintentos inteligentes
- **Dead Letter Queue**: Manejo de fallos permanentes
- **Idempotency Keys**: Evita duplicados en reintentos
- **Rate Limiting**: Respeta límites de APIs externas

---

## 13. Consideraciones de Escalabilidad y Rendimiento

### 13.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Horizontal** | Auto-scaling de servicios | Kubernetes HPA, AWS Auto Scaling |
| **Vertical** | Upgrade de instancias | RDS, EC2 instance types |
| **Database** | Read replicas, sharding | PostgreSQL read replicas, Elasticsearch sharding |
| **Cache** | Multi-layer caching | Redis cluster, CDN (CloudFront) |
| **CDN** | Distribución de contenido estático | AWS CloudFront, Cloudflare |
| **Async Processing** | Colas de mensajes | RabbitMQ, AWS SQS |
| **Edge Computing** | Procesamiento en campo | Edge AI en móviles, IoT gateways |

### 13.2. Objetivos de Rendimiento (SLAs)

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (API)** | < 200ms | Prometheus + Grafana |
| **Latencia p99 (API)** | < 500ms | Prometheus + Grafana |
| **Throughput** | 1000 req/s por servicio | Load testing (k6, JMeter) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **Time to First Byte (TTFB)** | < 100ms | Real User Monitoring |
| **Core Web Vitals** | LCP < 2.5s, FID < 100ms, CLS < 0.1 | Lighthouse, Web Vitals |
| **Inference IA** | < 500ms (cloud), < 100ms (edge) | Model monitoring |
| **Generación de Pasaporte VC** | < 5s (PDF firmado PQC) | Application metrics |

---

## 14. Consideraciones de Disponibilidad y Resiliencia

### 14.1. Estrategia de Disaster Recovery

| Componente | RTO | RPO | Estrategia |
|------------|-----|-----|------------|
| **API Services** | < 1 hora | 0 (stateless) | Multi-AZ deployment |
| **PostgreSQL (Event Store)** | < 1 hora | < 15 min | Multi-AZ + backups diarios |
| **Redis (Cache)** | < 30 min | 0 (rebuildable) | Redis Cluster |
| **S3 (File Storage)** | < 1 hora | 0 | Cross-region replication |
| **Message Queue** | < 30 min | 0 (at-least-once) | Cluster mode |
| **AI Platform** | < 2 horas | 0 (retrainable) | Model registry + rollback |

### 14.2. Patrones de Resiliencia

- **Circuit Breaker**: Evita cascada de fallos en integraciones
- **Bulkhead**: Aislamiento de fallos entre servicios
- **Retry with Backoff**: Reintentos inteligentes
- **Fallback**: Respuestas degradadas cuando servicios externos fallan
- **Health Checks**: Monitoreo continuo de salud de servicios
- **Graceful Shutdown**: Cierre ordenado de servicios
- **Chaos Engineering**: Inyección de fallos controlados para probar resiliencia
- **AIOps**: Detección automática de anomalías en infraestructura

---

## 15. Stack Tecnológico Recomendado

### 15.1. Backend

| Capa | Tecnología | Justificación |
|------|------------|---------------|
| **Language** | TypeScript / Node.js | Tipado fuerte, ecosistema rico, async nativo |
| **Framework** | NestJS | Arquitectura modular, DDD-friendly, testing |
| **ORM** | TypeORM / Prisma | Type-safe, migrations, multi-db |
| **Event Store** | PostgreSQL + custom | ACID, SHA-512 encadenado, WORM, firma PQC |
| **Message Queue** | RabbitMQ / AWS SQS | Reliable, scalable, dead letter queues |
| **Cache** | Redis | Fast, data structures, pub/sub |
| **AI/ML** | Python / TensorFlow / PyTorch | Ecosistema maduro, Federated Learning |

### 15.2. Frontend

| Capa | Tecnología | Justificación |
|------|------------|---------------|
| **Web** | React / Next.js | SSR, SEO, ecosystem |
| **Mobile** | React Native / Flutter | Cross-platform, offline-first, Edge AI |
| **State Management** | Redux Toolkit / Zustand | Predictable, testable |
| **API Client** | Axios / React Query | Caching, retries, optimistic updates |
| **Forms** | React Hook Form + Zod | Performance, validation |
| **Charts** | Recharts / Chart.js | Visualización de métricas |

### 15.3. Infraestructura

| Capa | Tecnología | Justificación |
|------|------------|---------------|
| **Cloud** | AWS / GCP | Global, scalable, compliance, confidential computing |
| **Containers** | Docker + Kubernetes | Orchestration, scaling |
| **CI/CD** | GitHub Actions / GitLab CI | Automation, testing |
| **Monitoring** | Prometheus + Grafana | Metrics, alerts |
| **Logging** | ELK Stack / Datadog | Centralized logging |
| **Tracing** | OpenTelemetry + Jaeger | Distributed tracing |
| **AIOps** | Datadog AI / custom | Anomaly detection, root cause |
| **Secrets** | AWS Secrets Manager | Encrypted, rotated |
| **Confidential Computing** | AWS Nitro Enclaves | Datos ultra-sensibles |

### 15.4. Base de Datos

| Tipo | Tecnología | Uso |
|------|------------|-----|
| **Relational** | PostgreSQL | Event store, read models, transactions |
| **Document** | MongoDB (opcional) | Documentos flexibles (expedientes) |
| **Search** | Elasticsearch | Full-text search, analytics |
| **Graph** | Neo4j (opcional) | Genealogía, relaciones complejas |
| **Time Series** | InfluxDB / TimescaleDB | IoT, métricas |
| **Vector** | Pinecone / Weaviate | Embeddings para NLP y recomendaciones |
| **Cache** | Redis | Sesiones, read models frecuentes |

---

## 16. Decisiones Arquitectónicas Clave (ADRs)

### 16.1. ADR-001: Event Sourcing como Patrón Base

- **Estado**: Aceptado
- **Contexto**: Necesidad de trazabilidad inmutable para auditoría legal y forense
- **Decisión**: Usar Event Sourcing para todos los eventos de dominio críticos
- **Consecuencias**:
  - ✅ Auditabilidad completa
  - ✅ Replay temporal
  - ⚠️ Complejidad de implementación
  - ⚠️ Curva de aprendizaje para desarrolladores

### 16.2. ADR-002: Separación de SHUGO (Identidad) y HAYATE (Dominio)

- **Estado**: Aceptado
- **Contexto**: SHUGO es un IAM enterprise reutilizable; HAYATE es dominio equino
- **Decisión**: SHUGO gestiona identidad (quién eres); HAYATE gestiona dominio (qué puedes hacer)
- **Consecuencias**:
  - ✅ Reutilización de SHUGO en otros proyectos
  - ✅ Especialización de cada sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencia de SHUGO para autenticación

### 16.3. ADR-003: Offline-First Nativo con Edge AI para Rescatistas

- **Estado**: Aceptado
- **Contexto**: Rescatistas operan en campo sin conectividad
- **Decisión**: Mobile app con almacenamiento local (SQLCipher) + Edge AI + sincronización delta con CRDTs
- **Consecuencias**:
  - ✅ Operación en campo real con IA
  - ✅ Sincronización sin conflictos
  - ⚠️ Complejidad de sincronización
  - ⚠️ Storage local limitado

### 16.4. ADR-004: Multi-Tenancy con Schema-per-Tenant

- **Estado**: Aceptado
- **Contexto**: Aislamiento de datos entre santuarios es crítico
- **Decisión**: Schema-per-tenant en PostgreSQL para aislamiento máximo
- **Consecuencias**:
  - ✅ Aislamiento de datos garantizado
  - ✅ Compliance con privacidad
  - ⚠️ Complejidad de migrations
  - ⚠️ Costo de infraestructura

### 16.5. ADR-005: Criptografía Post-Cuántica desde Día 1

- **Estado**: Aceptado
- **Contexto**: Documentos legales deben tener validez 20+ años
- **Decisión**: Firmas híbridas (Ed25519 + ML-DSA) y hash SHA-512 desde el inicio
- **Consecuencias**:
  - ✅ Validez legal a largo plazo
  - ✅ Preparación para ruptura de algoritmos clásicos
  - ⚠️ Firmas más grandes (~2.4KB Dilithium3)
  - ⚠️ Complejidad de implementación

### 16.6. ADR-006: IA Responsable con Supervisión Humana

- **Estado**: Aceptado
- **Contexto**: Decisiones críticas (eutanasia, adopción) requieren juicio humano
- **Decisión**: IA asiste pero nunca decide; explicabilidad obligatoria; fairness audits trimestrales
- **Consecuencias**:
  - ✅ Cumplimiento AI Act
  - ✅ Confianza de usuarios
  - ⚠️ Latencia adicional por explicabilidad
  - ⚠️ Costo de auditorías

### 16.7. ADR-007: API Economy y Marketplace

- **Estado**: Aceptado
- **Contexto**: Monetización de capacidades del ecosistema
- **Decisión**: APIs monetizables para terceros (aseguradoras, investigadores) + marketplace de servicios
- **Consecuencias**:
  - ✅ Diversificación de ingresos
  - ✅ Network effects
  - ⚠️ Complejidad de billing
  - ⚠️ Gestión de proveedores

---

## 17. Referencias Cruzadas

### 17.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Product Vision** | `00_Global/A_Fundacionales/Product_Vision.md` | Define principios rectores y visión tecnológica |
| **Domain Analysis** | `00_Global/A_Fundacionales/Domain_Analysis.md` | Define dominio y reglas |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Define amenazas |
| **HAYATE-SHUGO Integration Contract** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Define integración |
| **Motor Architectures** | `00_Global/B_Arquitectura/[MOTOR]_Engine_Architecture.md` | Detalla cada motor |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |

### 17.2. EPICs Relacionados

| EPIC | Motor | Relación con Arquitectura |
|------|-------|--------------------------|
| **01_Identidad** | UMA | Implementa arquitectura hexagonal con Digital Twin y VCs |
| **03_Rescate** | RESCUE | Edge AI, offline-first, Computer Vision |
| **06_Adopción** | MATCH | ML Matching, Smart Contracts, VCs |
| **07_Veterinaria** | VITA | FHIR, Federated Learning, IA asistida |
| **10_Actores Humanos** | HITO | Integra con SHUGO IAM, ReBAC, JIT |
| **11_Legal** | HOUSHI | ZKP, Confidential Computing |
| **12_Trazabilidad** | KIZUSHI | Event Sourcing, SHA-512, firma híbrida PQC, AIOps |
| **13_Portal Público** | OMOTE | API Economy, Marketplace, ZKP |
| **14_Integraciones** | TSUNAGU | FHIR, APIs oficiales, webhooks |
| **15_Offline-First** | KIDŌ | CRDTs, Edge AI, Chaos Engineering |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura general |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de IA responsable, PQC, Digital Twin, Federated Learning, Edge AI, API Economy, Marketplace, Confidential Computing, AIOps, FHIR Veterinary, W3C VCs/DIDs, Agile Cryptography. Actualización de todos los diagramas C4. Nuevos ADRs (005, 006, 007). |

---

## 📎 Anexos

- **Anexo A:** Arquitectura de motores individuales (`00_Global/B_Arquitectura/[MOTOR]_Engine_Architecture.md`)
- **Anexo B:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo C:** Modelo de amenazas de seguridad (`00_Global/C_Seguridad_Datos/Security_Threat_Model.md`)
- **Anexo D:** Guía de integraciones externas (`00_Global/D_Operaciones/Integration_Guide.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`) — **por crear**
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`) — **por crear**

---

<div align="center">
<i>疾風 — "Viento veloz" — La esencia del caballo en movimiento</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>