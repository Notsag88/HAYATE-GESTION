# 08_MVP_Roadmap_and_Release_Plan — Plan de Roadmap MVP y Releases HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** G_Gobierno_Documental  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Planificación Estratégica — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CEO, CTO, CFO, Board of Directors, inversores y Product Owners  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios del Roadmap](#2-principios-del-roadmap)
- [3. Visión del MVP](#3-visión-del-mvp)
- [4. Fases del MVP](#4-fases-del-mvp)
- [5. Cronograma Visual](#5-cronograma-visual)
- [6. Hitos y Entregables por Fase](#6-hitos-y-entregables-por-fase)
- [7. Dependencias Críticas](#7-dependencias-críticas)
- [8. Estrategia de Lanzamiento (Go-to-Market)](#8-estrategia-de-lanzamiento-go-to-market)
- [9. Riesgos y Mitigaciones](#9-riesgos-y-mitigaciones)
- [10. Métricas de Éxito](#10-métricas-de-éxito)
- [11. Gobernanza del Roadmap](#11-gobernanza-del-roadmap)
- [12. Plan de Releases](#12-plan-de-releases)
- [13. ADRs de Roadmap](#13-adrs-de-roadmap)
- [14. Referencias Cruzadas](#14-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **MVP Roadmap and Release Plan** establece el **plan estratégico de ejecución** para llevar HAYATE desde la fase de documentación arquitectónica hasta un producto MVP en producción, y posteriormente a su expansión global. Define las **4 fases de desarrollo** (18 meses), los **hitos críticos**, las **dependencias entre EPICs**, la **estrategia de lanzamiento** y los **mecanismos de gobernanza** que garantizan una ejecución predecible y de alta calidad.

### 1.2. Alcance

Este plan cubre:

- ✅ **Fase 1: Fundación** (Meses 1-4) — Infraestructura, identidad, core rescate
- ✅ **Fase 2: Core** (Meses 5-9) — Veterinaria, rehabilitación, adopción
- ✅ **Fase 3: Expansión** (Meses 10-14) — Portal público, legal, integraciones
- ✅ **Fase 4: Escala** (Meses 15-18) — IA avanzada, multi-región, marketplace
- ✅ **Hitos y entregables** medibles por fase
- ✅ **Dependencias críticas** entre motores y EPICs
- ✅ **Estrategia Go-to-Market** con land-and-expand
- ✅ **Riesgos y mitigaciones** con planes de contingencia
- ✅ **Métricas de éxito** cuantitativas y cualitativas
- ✅ **Gobernanza** con ceremonies y decision-making
- ✅ **Plan de releases** con versionado semántico

### 1.3. No Alcance

- ❌ Detalles técnicos de implementación (ver `[MOTOR]_Engine_Architecture.md`)
- ❌ Estimaciones de esfuerzo por story point (ver backlog de cada equipo)
- ❌ Plan de hiring detallado (ver People Strategy)
- ❌ Presupuesto detallado por línea (ver `FinOps_and_Cloud_Cost_Model.md`)

### 1.4. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `Product_Vision.md` (A_Fundacionales) | **Fuente de visión**: este plan ejecuta la visión |
| `Business_Model_Canvas.md` (F_Negocio_Etica) | **Modelo de negocio**: este plan lo hace realidad |
| `FinOps_and_Cloud_Cost_Model.md` (D_Operaciones) | **Costos**: este plan se ejecuta dentro del presupuesto |
| `04_Master_UC_Registry.md` (G_Gobierno) | **Alcance funcional**: 162 UCs del MVP |
| `05_Cross_EPIC_Dependency_Map.md` (G_Gobierno) | **Dependencias**: este plan las respeta |
| `09_Cryptographic_Standards.md` (G_Gobierno) | **Estándares técnicos**: este plan los implementa |

---

## 2. Principios del Roadmap

### 2.1. Los 10 Principios de Ejecución HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **RM1** | **Value-First** | Entregar valor real desde el día 1, no features | MVP resuelve problema real de santuarios |
| **RM2** | **Incremental Delivery** | Releases pequeños y frecuentes, no big bang | Sprints de 2 semanas, releases mensuales |
| **RM3** | **Risk-Driven** | Abordar riesgos técnicos primero | PQC, ZKP, CRDTs en Fase 1 |
| **RM4** | **User-Centric** | Validar con usuarios reales cada fase | 10 santuarios beta en Fase 1 |
| **RM5** | **Quality-Over-Speed** | No sacrificar calidad por velocidad | DoD estricto, 0 bugs críticos en prod |
| **RM6** | **Transparency** | Roadmap visible y actualizado públicamente | Dashboard de progreso para stakeholders |
| **RM7** | **Adaptability** | Ajustar según feedback y mercado | Revisión trimestral del roadmap |
| **RM8** | **Sustainability** | Crecimiento financiero sostenible | Break-even en mes 30 |
| **RM9** | **Compliance-First** | Cumplimiento regulatorio desde el inicio | GDPR, PQC, AI Act desde día 1 |
| **RM10** | **Team Health** | Equipos sostenibles, no burnout | Velocity realista, vacaciones obligatorias |

### 2.2. Comparación: Roadmap Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Horizonte** | 3-5 años (inciertos) | 18 meses (MVP) + 36 meses (visión) |
| **Granularidad** | Trimestral | Mensual con sprints de 2 semanas |
| **Flexibilidad** | Rígido | Adaptable cada trimestre |
| **Validación** | Post-launch | Continua con usuarios beta |
| **Riesgos** | No gestionados | Mitigaciones explícitas |
| **Métricas** | Revenue-only | Value + Quality + Compliance |
| **Transparency** | Interna | Pública para stakeholders clave |

---

## 3. Visión del MVP

### 3.1. Definición de MVP

**MVP (Minimum Viable Product)** de HAYATE es la **versión mínima del sistema que resuelve el problema central** de los santuarios de rescate: **gestionar el ciclo de vida completo de un equino rescatado** desde el ingreso hasta la adopción, con trazabilidad legal, bienestar animal verificable y transparencia para donantes.

### 3.2. Problema que Resuelve el MVP

> *"Los santuarios de rescate operan con hojas de cálculo, papel y procesos manuales. No tienen trazabilidad legal de los equinos, no pueden demostrar el bienestar animal a donantes, y pierden adopciones por falta de profesionalización. Esto limita su capacidad de rescate y sostenibilidad financiera."*

### 3.3. Propuesta de Valor del MVP

**Para Santuarios:**
- Digitalización completa de operaciones en 90 días
- Trazabilidad legal inmutable (PQC + LTV)
- Reducción de 60% en tiempo administrativo
- Aumento de 35% en adopciones exitosas

**Para Adoptantes:**
- Proceso de adopción transparente y guiado
- Historia completa y verificada del equino
- Seguimiento post-adopción con soporte

**Para Donantes:**
- Transparencia verificable del uso de fondos (ZKP)
- Dashboard de impacto en tiempo real
- Certificados fiscales con validez legal

### 3.4. Alcance del MVP (162 UCs)

**Incluye (64.5% de los 251 UCs):**

| EPIC | UCs MVP | % del EPIC |
|------|---------|-----------|
| **01 - UMA** | 12 | 60% |
| **02 - VAL** | 8 | 67% |
| **03 - RESCUE** | 14 | 78% |
| **04 - KAIFUKU** | 10 | 67% |
| **05 - SHŪTEN** | 10 | 67% |
| **06 - MATCH** | 14 | 70% |
| **07 - VITA** | 16 | 67% |
| **08 - MEMORIA** | 8 | 67% |
| **09 - TENPO** | 10 | 67% |
| **10 - HITO** | 10 | 67% |
| **11 - HOUSHI** | 10 | 67% |
| **12 - KIZUSHI** | 12 | 80% |
| **13 - OMOTE** | 16 | 64% |
| **14 - TSUNAGU** | 12 | 67% |
| **15 - KIDŌ** | 10 | 83% |
| **TOTAL** | **162** | **64.5%** |

**Excluye del MVP (89 UCs - Fase 2 y 3):**
- Funcionalidades avanzadas de IA (Federated Learning, modelos complejos)
- Integraciones con federaciones internacionales (FEI, Stud Books)
- Marketplace de servicios ecuestres
- Funcionalidades de gamificación y comunidad
- Analytics avanzados y BI

---

## 4. Fases del MVP

### 4.1. Diagrama de Fases

```plantuml
@startuml MVP_Phases
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Fases del MVP — HAYATE (疾風) — 18 Meses

rectangle "🏗️ FASE 1: FUNDACIÓN\n(Meses 1-4)" as Fase1 {
    rectangle "Infraestructura cloud\n(Multi-región, PQC)" as F1_1
    rectangle "SHUGO IAM + HITO\n(Identidad y auth)" as F1_2
    rectangle "UMA + KIZUSHI\n(Identidad equina + audit)" as F1_3
    rectangle "RESCUE + KIDŌ\n(Rescate offline-first)" as F1_4
    rectangle "10 santuarios beta" as F1_5
}

rectangle "⚙️ FASE 2: CORE\n(Meses 5-9)" as Fase2 {
    rectangle "VITA + KAIFUKU\n(Veterinaria + Rehab)" as F2_1
    rectangle "MATCH + SHŪTEN\n(Adopción + Retiro)" as F2_2
    rectangle "MEMORIA + TENPO\n(Fallecimiento + Instalaciones)" as F2_3
    rectangle "HOUSHI (Legal básico)" as F2_4
    rectangle "50 santuarios activos" as F2_5
}

rectangle "🚀 FASE 3: EXPANSIÓN\n(Meses 10-14)" as Fase3 {
    rectangle "OMOTE (Portal público)" as F3_1
    rectangle "TSUNAGU (Integraciones)" as F3_2
    rectangle "NOTIFY + KIZUNA\n(Notificaciones + ReBAC)" as F3_3
    rectangle "VAL (Vida activa)" as F3_4
    rectangle "200 santuarios, 5K donantes" as F3_5
}

rectangle "📈 FASE 4: ESCALA\n(Meses 15-18)" as Fase4 {
    rectangle "AI Platform avanzada" as F4_1
    rectangle "Multi-región global" as F4_2
    rectangle "Marketplace beta" as F4_3
    rectangle "Certificaciones (ISO, B-Corp)" as F4_4
    rectangle "500 santuarios, break-even" as F4_5
}

Fase1 --> Fase2 : "Foundation validated"
Fase2 --> Fase3 : "Core operations stable"
Fase3 --> Fase4 : "Growth metrics achieved"

note right of Fase1
  **Objetivo:**
  Validar product-market fit
  con 10 santuarios reales
  
  **Inversión:**
  USD 2.5M (Pre-Seed + Seed)
end note

note right of Fase2
  **Objetivo:**
  Operaciones completas
  de ciclo de vida
  
  **Inversión:**
  USD 5M (Seed extension)
end note

note right of Fase3
  **Objetivo:**
  Crecimiento y revenue
  
  **Inversión:**
  USD 10M (Serie A)
end note

note right of Fase4
  **Objetivo:**
  Escala global y sostenibilidad
  
  **Inversión:**
  USD 25M (Serie A extension)
end note

@enduml
```

### 4.2. Objetivos por Fase

| Fase | Duración | Objetivo Principal | Métrica Clave | Inversión |
|------|----------|-------------------|---------------|-----------|
| **1 - Fundación** | Meses 1-4 | Validar product-market fit | 10 santuarios activos, NPS > 40 | USD 2.5M |
| **2 - Core** | Meses 5-9 | Ciclo de vida completo | 50 santuarios, 500 equinos | USD 5M |
| **3 - Expansión** | Meses 10-14 | Crecimiento y revenue | 200 santuarios, USD 50K MRR | USD 10M |
| **4 - Escala** | Meses 15-18 | Escala global | 500 santuarios, break-even | USD 25M |

---

## 5. Cronograma Visual

### 5.1. Gantt Chart de Alto Nivel

```plantuml
@startgantt
title Cronograma MVP — HAYATE (疾風) — 18 Meses

project starts 2026-01-01

[Fase 1: Fundación] starts 2026-01-01
[Fase 1: Fundación] lasts 120 days

[Fase 2: Core] starts 2026-05-01
[Fase 2: Core] lasts 153 days

[Fase 3: Expansión] starts 2026-10-01
[Fase 3: Expansión] lasts 151 days

[Fase 4: Escala] starts 2027-03-01
[Fase 4: Escala] lasts 122 days

[Infraestructura] starts 2026-01-01
[Infraestructura] lasts 181 days

[SHUGO + HITO] starts 2026-01-01
[SHUGO + HITO] lasts 120 days

[UMA + KIZUSHI] starts 2026-02-01
[UMA + KIZUSHI] lasts 120 days

[RESCUE + KIDŌ] starts 2026-02-01
[RESCUE + KIDŌ] lasts 150 days

[VITA] starts 2026-05-01
[VITA] lasts 123 days

[KAIFUKU] starts 2026-06-01
[KAIFUKU] lasts 122 days

[MATCH] starts 2026-07-01
[MATCH] lasts 123 days

[OMOTE] starts 2026-10-01
[OMOTE] lasts 92 days

[TSUNAGU] starts 2026-11-01
[TSUNAGU] lasts 120 days

[AI Platform] starts 2027-02-01
[AI Platform] lasts 149 days

[Hito 1: 10 santuarios beta] happens on 2026-04-30
[Hito 2: 50 santuarios] happens on 2026-09-30
[Hito 3: 200 santuarios] happens on 2027-02-28
[Hito 4: 500 santuarios] happens on 2027-06-30

@endgantt
```

### 5.2. Hitos Clave (Milestones)

| Hito | Mes | Descripción | Criterio de Éxito |
|------|-----|-------------|-------------------|
| **M0: Kickoff** | 0 | Inicio del proyecto | Equipo completo, infraestructura lista |
| **M1: Alpha Release** | 4 | MVP funcional con 10 santuarios | 10 santuarios activos, NPS > 40 |
| **M2: Beta Release** | 9 | Ciclo de vida completo | 50 santuarios, 500 equinos gestionados |
| **M3: GA Release** | 14 | Producto general disponible | 200 santuarios, USD 50K MRR |
| **M4: Scale Release** | 18 | Escala global | 500 santuarios, break-even operativo |
| **M5: Series B Ready** | 24 | Preparado para Serie B | 2,000 santuarios, USD 300K MRR |

---

## 6. Hitos y Entregables por Fase

### 6.1. Fase 1: Fundación (Meses 1-4)

**Objetivo:** Validar product-market fit con 10 santuarios beta.

**Entregables Técnicos:**

| EPIC | Entregable | UCs | Prioridad |
|------|-----------|-----|-----------|
| **Infraestructura** | Multi-región us-east-1 + eu-west-1 | — | 🔴 |
| **SHUGO IAM** | Autenticación OIDC + MFA | 8 UCs | 🔴 |
| **HITO** | Gestión de actores y consentimientos | 10 UCs | 🔴 |
| **UMA** | Identidad equina con DIDs y VCs | 12 UCs | 🔴 |
| **KIZUSHI** | Event sourcing + WORM + PQC | 12 UCs | 🔴 |
| **RESCUE** | Operativo de rescate offline-first | 14 UCs | 🔴 |
| **KIDŌ** | App móvil con SQLCipher + CRDTs | 10 UCs | 🔴 |

**Entregables de Negocio:**

- ✅ 10 santuarios beta onboarded
- ✅ 100 equinos registrados
- ✅ 5 rescates completados
- ✅ NPS > 40
- ✅ 3 adopciones exitosas

**Criterios de Salida de Fase 1:**

1. ✅ 10 santuarios activos usando el sistema diariamente
2. ✅ 0 bugs críticos en producción
3. ✅ 99.9% uptime en los últimos 30 días
4. ✅ NPS > 40 de santuarios beta
5. ✅ 3 historias de éxito documentadas

### 6.2. Fase 2: Core (Meses 5-9)

**Objetivo:** Ciclo de vida completo del equino.

**Entregables Técnicos:**

| EPIC | Entregable | UCs | Prioridad |
|------|-----------|-----|-----------|
| **VITA** | Historia clínica FHIR + SNOMED-CT | 16 UCs | 🔴 |
| **KAIFUKU** | Rehabilitación con HGS + QoL | 10 UCs | 🔴 |
| **MATCH** | Algoritmo de matching + contratos | 14 UCs | 🔴 |
| **SHŪTEN** | Evaluación geriátrica + retiro | 10 UCs | 🟡 |
| **MEMORIA** | Fallecimiento + memoriales | 8 UCs | 🟡 |
| **TENPO** | Instalaciones + cuarentena | 10 UCs | 🟡 |
| **HOUSHI** | Legal básico + denuncias | 10 UCs | 🟡 |
| **VAL** | Antidoping + competiciones | 8 UCs | 🟢 |

**Entregables de Negocio:**

- ✅ 50 santuarios activos
- ✅ 500 equinos gestionados
- ✅ 50 adopciones exitosas
- ✅ 20 donantes recurrentes
- ✅ USD 10K MRR

**Criterios de Salida de Fase 2:**

1. ✅ Ciclo de vida completo validado (rescate → adopción)
2. ✅ 50 santuarios con uso diario
3. ✅ 99.9% uptime
4. ✅ 0 incidentes de seguridad críticos
5. ✅ USD 10K MRR

### 6.3. Fase 3: Expansión (Meses 10-14)

**Objetivo:** Crecimiento y revenue.

**Entregables Técnicos:**

| EPIC | Entregable | UCs | Prioridad |
|------|-----------|-----|-----------|
| **OMOTE** | Portal público + donaciones PCI-DSS | 16 UCs | 🔴 |
| **TSUNAGU** | Integraciones SENASA + FEI | 12 UCs | 🔴 |
| **NOTIFY** | Notificaciones multi-canal | 10 UCs | 🟡 |
| **KIZUNA** | ReBAC + relaciones | 8 UCs | 🟡 |
| **HOUSHI** | Legal completo + inhabilitados | 5 UCs (restantes) | 🟡 |
| **Fase 2 UCs** | UCs de Fase 2 no completados | ~20 UCs | 🟢 |

**Entregables de Negocio:**

- ✅ 200 santuarios activos
- ✅ 5,000 equinos gestionados
- ✅ 500 adopciones exitosas
- ✅ 5,000 donantes recurrentes
- ✅ USD 50K MRR
- ✅ Certificación ISO 27001

**Criterios de Salida de Fase 3:**

1. ✅ 200 santuarios en 3 países (AR, BR, CL)
2. ✅ USD 50K MRR
3. ✅ 99.95% uptime
4. ✅ ISO 27001 certified
5. ✅ Serie A cerrada (USD 10M)

### 6.4. Fase 4: Escala (Meses 15-18)

**Objetivo:** Escala global y sostenibilidad.

**Entregables Técnicos:**

| EPIC | Entregable | UCs | Prioridad |
|------|-----------|-----|-----------|
| **AI Platform** | Federated Learning + modelos avanzados | 15 UCs | 🔴 |
| **Multi-región** | ap-southeast-1 + failover automático | — | 🔴 |
| **Marketplace** | Beta de servicios ecuestres | 10 UCs | 🟡 |
| **Fase 3 UCs** | UCs restantes de Fase 3 | ~30 UCs | 🟢 |

**Entregables de Negocio:**

- ✅ 500 santuarios activos
- ✅ 50,000 equinos gestionados
- ✅ 5,000 adopciones exitosas
- ✅ 50,000 donantes recurrentes
- ✅ USD 150K MRR
- ✅ Break-even operativo
- ✅ Certificación B-Corp

**Criterios de Salida de Fase 4:**

1. ✅ 500 santuarios en 10 países
2. ✅ Break-even operativo (426 santuarios)
3. ✅ 99.99% uptime
4. ✅ B-Corp certified
5. ✅ Preparado para Serie B

---

## 7. Dependencias Críticas

### 7.1. Matriz de Dependencias por Fase

| Fase | Depende de | Bloquea si falla | Mitigación |
|------|-----------|------------------|------------|
| **Fase 1** | Infraestructura cloud, SHUGO IAM | Todo el proyecto | Multi-cloud strategy, fallback auth |
| **Fase 2** | Fase 1 estable, VITA FHIR | Ciclo de vida completo | Parallel development con mocks |
| **Fase 3** | Fase 2 estable, OMOTE | Crecimiento y revenue | Gradual rollout, feature flags |
| **Fase 4** | Fase 3 estable, AI Platform | Escala global | Phased rollout por región |

### 7.2. Dependencias Técnicas Críticas

```plantuml
@startuml Critical_Dependencies
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Dependencias Técnicas Críticas — HAYATE (疾風)

rectangle "🔴 Bloqueantes (Must Have)" as Blockers {
    rectangle "PQC Libraries (ML-DSA, ML-KEM)" as PQC
    rectangle "ZKP Framework (zk-STARKs)" as ZKP
    rectangle "CRDTs Library (Yjs/Automerge)" as CRDT
    rectangle "FHIR Server (HAPI FHIR)" as FHIR
    rectangle "PostgreSQL 15+" as Postgres
    rectangle "Kubernetes 1.28+" as K8s
}

rectangle "🟡 Importantes (Should Have)" as Important {
    rectangle "Redis 7+" as Redis
    rectangle "Kafka 3.5+" as Kafka
    rectangle "Elasticsearch 8+" as Elastic
    rectangle "Neo4j 5+" as Neo4j
}

rectangle "🟢 Deseables (Nice to Have)" as Nice {
    rectangle "GraphQL Federation" as GraphQL
    rectangle "TensorFlow Federated" as TFF
    rectangle "Apache Spark" as Spark
}

Blockers --> Important : "Required for"
Important --> Nice : "Enhances"

note right of PQC
  **Riesgo:**
  Librerías PQC aún en
  estandarización NIST
  
  **Mitigación:**
  Crypto agility framework
  para migración rápida
end note

note right of ZKP
  **Riesgo:**
  zk-STARKs tienen overhead
  computacional alto
  
  **Mitigación:**
  Off-chain generation,
  batch verification
end note

@enduml
```

### 7.3. Dependencias de Terceros

| Proveedor | Servicio | Criticidad | Riesgo | Mitigación |
|-----------|----------|------------|--------|------------|
| **AWS** | Cloud infrastructure | 🔴 Crítica | Vendor lock-in | Multi-cloud strategy |
| **GitHub** | Code repository + CI/CD | 🔴 Crítica | Service outage | GitLab backup |
| **SendGrid** | Email delivery | 🟡 Alta | Deliverability issues | AWS SES fallback |
| **Twilio** | SMS/WhatsApp | 🟡 Alta | Cost spikes | Multi-provider strategy |
| **Stripe** | Payment processing | 🔴 Crítica | Service outage | MercadoPago fallback |
| **SENASA** | Official API | 🟡 Alta | API changes | Versioned integration |
| **FEI** | Equestrian federation | 🟢 Media | Access restrictions | Manual fallback |

---

## 8. Estrategia de Lanzamiento (Go-to-Market)

### 8.1. Land-and-Expand Strategy

```plantuml
@startuml Go_to_Market_Strategy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Estrategia Go-to-Market — HAYATE (疾風)

rectangle "🎯 Fase 1: Land (Meses 1-4)" as Land {
    rectangle "10 santuarios beta en Argentina" as L1
    rectangle "Freemium para validación" as L2
    rectangle "Customer success dedicado" as L3
    rectangle "NPS > 40 target" as L4
}

rectangle "📈 Fase 2: Expand LATAM (Meses 5-9)" as Expand {
    rectangle "50 santuarios en AR, BR, CL" as E1
    rectangle "Partnerships con federaciones locales" as E2
    rectangle "Content marketing ecuestre" as E3
    rectangle "USD 10K MRR target" as E4
}

rectangle "🚀 Fase 3: Scale Global (Meses 10-14)" as Scale {
    rectangle "200 santuarios en 10 países" as S1
    rectangle "API economy para terceros" as S2
    rectangle "Certificaciones (ISO, B-Corp)" as S3
    rectangle "USD 50K MRR target" as S4
}

rectangle "🌍 Fase 4: Platform (Meses 15-18)" as Platform {
    rectangle "500 santuarios global" as P1
    rectangle "Marketplace de servicios" as P2
    rectangle "Data licensing (anonymized)" as P3
    rectangle "Break-even operational" as P4
}

Land --> Expand : "Product-market fit validated"
Expand --> Scale : "Unit economics positive"
Scale --> Platform : "Growth metrics achieved"

@enduml
```

### 8.2. Canales de Adquisición

| Canal | Costo de Adquisición (CAC) | Conversión | Escalabilidad | Fase |
|-------|---------------------------|------------|---------------|------|
| **Partnerships (FEI, SENASA)** | USD 1,000 | 10% | Alta | Fase 2+ |
| **Content Marketing** | USD 1,000 | 5% | Alta | Fase 1+ |
| **Referral Program** | USD 200 | 15% | Media | Fase 2+ |
| **Conferencias Ecuestres** | USD 2,500 | 8% | Baja | Fase 3+ |
| **Paid Ads (LinkedIn, Google)** | USD 5,000 | 3% | Media | Fase 3+ |

### 8.3. Pricing Strategy

| Tier | Precio (USD/mes) | Target | Fase de Lanzamiento |
|------|------------------|--------|---------------------|
| **Free** | USD 0 | Santuarios < 10 equinos | Fase 1 |
| **Basic** | USD 150 | Santuarios 10-50 equinos | Fase 2 |
| **Professional** | USD 300 | Santuarios 50-200 equinos | Fase 2 |
| **Enterprise** | USD 500-1,000 | Santuarios 200+ equinos | Fase 3 |
| **Clínica Veterinaria** | USD 100-300 | Clínicas ecuestres | Fase 3 |
| **Federación** | USD 1,000-5,000 | Federaciones nacionales | Fase 4 |

---

## 9. Riesgos y Mitigaciones

### 9.1. Matriz de Riesgos

| Riesgo | Probabilidad | Impacto | Nivel | Mitigación | Owner |
|--------|--------------|---------|-------|------------|-------|
| **PQC libraries inmaduras** | Media | Alto | 🔴 Alto | Crypto agility framework, fallback a clásico | CISO |
| **Baja adopción de santuarios** | Media | Alto | 🔴 Alto | Freemium, customer success dedicado | Product |
| **Brecha de seguridad** | Baja | Crítico | 🟠 Alto | PQC, ZKP, audits trimestrales | CISO |
| **Regulación AI Act restrictiva** | Media | Medio | 🟡 Medio | Compliance by design, AI Ethics Board | Legal |
| **Competidor entra al mercado** | Alta | Medio | 🟡 Medio | Moats (crypto, data, network, regulatory) | CEO |
| **Funding shortfall** | Media | Alto | 🟠 Alto | Diversified revenue, milestone-based funding | CFO |
| **Key person dependency** | Media | Alto | 🟠 Alto | Documentation, cross-training, bus factor > 3 | CTO |
| **Integración SENASA/FEI falla** | Media | Medio | 🟡 Medio | Manual fallback, versioned APIs | TSUNAGU Owner |
| **Performance degradation** | Media | Medio | 🟡 Medio | Load testing, auto-scaling, CDN | SRE |
| **Data breach de denunciantes** | Baja | Crítico | 🔴 Alto | ZKP, confidential computing, legal | CISO + Legal |

### 9.2. Plan de Contingencia por Fase

**Fase 1 Contingency:**
- Si no se logra NPS > 40 en mes 4 → Extender Fase 1 por 2 meses
- Si infraestructura falla → Fallback a single-region temporalmente
- Si PQC libraries no están listas → Usar classical crypto con migration plan

**Fase 2 Contingency:**
- Si VITA FHIR no está listo → Usar schema custom con migration path
- Si MATCH algorithm tiene bias → Human review 100% hasta fix
- Si 50 santuarios no se alcanzan → Focus en quality over quantity

**Fase 3 Contingency:**
- Si USD 50K MRR no se alcanza → Extend runway, cut non-essential features
- Si ISO 27001 falla → Postponer a mes 16, focus en SOC 2 primero
- Si Serie A no cierra → Bootstrap con revenue, slower growth

**Fase 4 Contingency:**
- Si break-even no se alcanza → Extend runway 6 meses, cut costs 20%
- Si B-Corp falla → Postponer, focus en ISO 14001 primero
- Si AI Platform tiene issues → Manual processes, slower AI rollout

---

## 10. Métricas de Éxito

### 10.1. North Star Metric

**"Número de equinos rescatados que completan exitosamente el ciclo de vida (rescate → rehabilitación → adopción) con trazabilidad verificable."**

### 10.2. Métricas por Fase

| Métrica | Fase 1 | Fase 2 | Fase 3 | Fase 4 |
|---------|--------|--------|--------|--------|
| **Santuarios activos** | 10 | 50 | 200 | 500 |
| **Equinos gestionados** | 100 | 500 | 5,000 | 50,000 |
| **Adopciones exitosas** | 3 | 50 | 500 | 5,000 |
| **Donantes recurrentes** | 20 | 200 | 5,000 | 50,000 |
| **MRR (USD)** | 0 | 10,000 | 50,000 | 150,000 |
| **NPS** | > 40 | > 50 | > 60 | > 65 |
| **Uptime** | 99.9% | 99.9% | 99.95% | 99.99% |
| **SLO compliance** | 95% | 97% | 99% | 99.5% |
| **Security incidents** | 0 critical | 0 critical | 0 critical | 0 critical |
| **Privacy breaches** | 0 | 0 | 0 | 0 |

### 10.3. Métricas de Calidad Técnica

| Métrica | Target | Medición |
|---------|--------|----------|
| **Code coverage** | > 85% | CI/CD |
| **Bug escape rate** | < 5% | Production incidents |
| **Deployment frequency** | Weekly | CI/CD |
| **Lead time for changes** | < 1 week | CI/CD |
| **Mean time to recovery** | < 1 hour | Incident tracking |
| **Change failure rate** | < 5% | CI/CD |

---

## 11. Gobernanza del Roadmap

### 11.1. Ceremonies

| Ceremony | Frecuencia | Participantes | Objetivo |
|----------|-----------|---------------|----------|
| **Sprint Planning** | Cada 2 semanas | Equipos de desarrollo | Planificar sprint |
| **Sprint Review** | Cada 2 semanas | Equipos + stakeholders | Demostrar progreso |
| **Sprint Retrospective** | Cada 2 semanas | Equipos de desarrollo | Mejorar procesos |
| **Roadmap Review** | Trimestral | CTO, Product, CEO | Ajustar roadmap |
| **Board Update** | Trimestral | CEO, Board | Reportar progreso |
| **Risk Review** | Mensual | CTO, CISO, Legal | Revisar riesgos |
| **Metrics Review** | Mensual | Product, Data | Revisar métricas |

### 11.2. Decision-Making Framework

**RACI para decisiones de roadmap:**

| Decisión | CEO | CTO | Product | Engineering | Board |
|----------|-----|-----|---------|-------------|-------|
| **Change phase timeline** | A | R | C | C | I |
| **Add/remove feature** | I | C | A | R | I |
| **Change pricing** | A | C | R | C | I |
| **Enter new market** | A | C | R | C | I |
| **Technical architecture change** | I | A | C | R | I |
| **Security incident response** | I | A | C | R | I |
| **Budget reallocation** | A | C | C | C | I |

**RACI Legend**: R = Responsible, A = Accountable, C = Consulted, I = Informed

### 11.3. Escalation Path

```
Team Lead → Engineering Manager → CTO → CEO → Board
     ↓              ↓               ↓       ↓       ↓
   24h            48h             1w      2w      1m
```

**Escalation triggers:**
- Bloqueante técnico > 48h sin resolución
- Riesgo de no cumplir milestone > 2 semanas
- Incidente de seguridad crítico
- Cambio regulatorio significativo
- Pérdida de cliente clave

---

## 12. Plan de Releases

### 12.1. Versioning Strategy

**Semantic Versioning:** `MAJOR.MINOR.PATCH`

| Componente | MAJOR | MINOR | PATCH |
|------------|-------|-------|-------|
| **Breaking change** | ✅ | — | — |
| **New feature (backward compatible)** | — | ✅ | — |
| **Bug fix** | — | — | ✅ |

**Ejemplo:**
- `v1.0.0`: MVP launch (Fase 1 completada)
- `v1.1.0`: Fase 2 features
- `v1.2.0`: Fase 3 features
- `v2.0.0`: Fase 4, breaking changes en API

### 12.2. Release Cadence

| Tipo de Release | Frecuencia | Contenido | Approval |
|-----------------|-----------|-----------|----------|
| **Patch** | Semanal | Bug fixes, security patches | Tech Lead |
| **Minor** | Mensual | New features, improvements | Product Owner |
| **Major** | Por fase (trimestral) | Breaking changes, new phases | CTO + Board |
| **Hotfix** | Según necesidad | Critical bugs, security | CISO + CTO |

### 12.3. Release Process

```plantuml
@startuml Release_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Release — HAYATE (疾風)

start

:Features completadas\nen sprint;

:Code review + DoD validation;

:CI/CD pipeline\n(tests, security, performance);

if (¿Todos los checks\npasan?) then (Sí)
    :Deploy a staging;
    :QA validation + UAT;
    
    if (¿QA aprueba?) then (Sí)
        :Deploy a production\n(canary 10%);
        :Monitoreo 24h;
        
        if (¿Métricas estables?) then (Sí)
            :Full rollout 100%;
            :Release notes publicadas;
            :Notificación a usuarios;
        else (No)
            :Rollback automático;
            :Investigar y fix;
        endif
    else (No)
        :Return to development;
    endif
else (No)
    :Fix failures;
    :Re-run pipeline;
endif

stop

@enduml
```

### 12.4. Release Notes Template

```markdown
# HAYATE v1.2.0 Release Notes

**Release Date**: 2027-06-15
**Phase**: Fase 3 - Expansión

## 🎉 New Features
- **OMOTE Portal**: Public dashboard with ZKP-verified metrics
- **TSUNAGU Integrations**: SENASA and FEI official APIs
- **NOTIFY Multi-channel**: WhatsApp, SMS, Push notifications

## 🚀 Improvements
- **Performance**: 40% faster API response times
- **UX**: Redesigned adoption flow with 30% fewer steps
- **Security**: Enhanced PQC signature verification

## 🐛 Bug Fixes
- Fixed CRDT merge conflict in offline mode (KIDŌ-042)
- Resolved memory leak in event sourcing (KIZUSHI-017)
- Fixed timezone issues in scheduling (TENPO-023)

## ⚠️ Breaking Changes
- API v1 deprecated, migrate to v2 by 2027-12-31
- Removed legacy authentication method

## 📊 Metrics
- **Uptime**: 99.95%
- **Performance**: p95 < 150ms
- **Security**: 0 vulnerabilities

## 🔜 Coming Next
- AI Platform with Federated Learning (Fase 4)
- Marketplace beta launch
- Multi-region failover automation

## 📞 Support
- Documentation: https://docs.hayate.io/v1.2.0
- Support: support@hayate.io
- Status: https://status.hayate.io
```

---

## 13. ADRs de Roadmap

### 13.1. ADR-RM-001: 4 Fases de 4-5 Meses Cada Una

- **Estado**: Aceptado
- **Contexto**: Necesidad de balancear velocidad de entrega con calidad y validación de mercado.
- **Decisión**: Dividir el MVP en 4 fases de 4-5 meses, cada una con objetivos claros y criterios de salida.
- **Consecuencias**:
  - ✅ Hitos medibles y alcanzables
  - ✅ Validación continua con usuarios
  - ✅ Flexibilidad para ajustar según feedback
  - ⚠️ Requiere disciplina de no scope creep
  - ⚠️ Dependencias entre fases deben gestionarse cuidadosamente
  - ⚠️ Riesgo de delay en cascada si una fase se atrasa

### 13.2. ADR-RM-002: Land-and-Expand con Freemium Inicial

- **Estado**: Aceptado
- **Contexto**: Santuarios pequeños tienen presupuesto limitado; necesitan ver valor antes de pagar.
- **Decisión**: Ofrecer tier gratuito para santuarios < 10 equinos, con upsell a paid tiers.
- **Consecuencias**:
  - ✅ Mayor adopción inicial
  - ✅ Network effects más fuertes
  - ✅ Pipeline de conversión a paid
  - ⚠️ Costo de soporte para usuarios gratuitos
  - ⚠️ Requiere conversión eficiente a paid
  - ⚠️ Posible dilución de valor percibido

### 13.3. ADR-RM-003: Risk-Driven Development (PQC/ZKP Primero)

- **Estado**: Aceptado
- **Contexto**: Las tecnologías de vanguardia (PQC, ZKP, CRDTs) son críticas y tienen mayor riesgo técnico.
- **Decisión**: Implementar estas tecnologías en Fase 1 para validar viabilidad antes de construir sobre ellas.
- **Consecuencias**:
  - ✅ Riesgos técnicos mitigados temprano
  - ✅ Foundation sólida para fases posteriores
  - ✅ Learning curve del equipo al inicio
  - ⚠️ Fase 1 más lenta que alternativas
  - ⚠️ Requiere expertise especializado desde día 1
  - ⚠️ Posible over-engineering si no se valida con usuarios

### 13.4. ADR-RM-004: Multi-Region desde Fase 1

- **Estado**: Aceptado
- **Contexto**: HAYATE opera en múltiples jurisdicciones con requisitos de data residency y disponibilidad crítica.
- **Decisión**: Implementar multi-región (us-east-1 + eu-west-1) desde Fase 1, no como afterthought.
- **Consecuencias**:
  - ✅ Resiliencia ante caídas de región
  - ✅ Compliance con data residency
  - ✅ Menor latencia para usuarios globales
  - ⚠️ Costo 2.5x vs. single-region
  - ⚠️ Complejidad de replicación y failover
  - ⚠️ Requiere expertise en distributed systems

### 13.5. ADR-RM-005: Milestone-Based Funding

- **Estado**: Aceptado
- **Contexto**: Inversores quieren ver progreso antes de comprometer más capital; equipo necesita runway suficiente.
- **Decisión**: Estructurar funding en hitos (Pre-Seed, Seed, Serie A, Serie B) alineados con fases del roadmap.
- **Consecuencias**:
  - ✅ Alineación de incentivos inversor-equipo
  - ✅ Validación de progreso antes de más inversión
  - ✅ Flexibilidad para pivotar si es necesario
  - ⚠️ Riesgo de no alcanzar milestone y quedar sin funding
  - ⚠️ Requiere métricas claras y objetivas
  - ⚠️ Posible presión por entregar rápido vs. calidad

### 13.6. ADR-RM-006: Quarterly Roadmap Reviews con Adaptabilidad

- **Estado**: Aceptado
- **Contexto**: El mercado y la tecnología cambian rápidamente; roadmap rígido puede quedar obsoleto.
- **Decisión**: Revisar y ajustar roadmap trimestralmente, con flexibilidad para cambiar prioridades.
- **Consecuencias**:
  - ✅ Adaptabilidad a cambios de mercado
  - ✅ Incorporación de feedback de usuarios
  - ✅ Respuesta rápida a nuevas oportunidades
  - ⚠️ Posible confusión si cambios son muy frecuentes
  - ⚠️ Requiere comunicación clara a stakeholders
  - ⚠️ Riesgo de scope creep sin disciplina

### 13.7. ADR-RM-007: Break-Even en Mes 30 con 426 Santuarios

- **Estado**: Aceptado
- **Contexto**: Sostenibilidad financiera es crítica; no se puede depender de funding indefinidamente.
- **Decisión**: Alcanzar break-even operativo en mes 30 con 426 santuarios pagando promedio USD 300/mes.
- **Consecuencias**:
  - ✅ Sostenibilidad financiera a largo plazo
  - ✅ Menor dependencia de inversores
  - ✅ Mayor control estratégico
  - ⚠️ Requiere ejecución flawless de go-to-market
  - ⚠️ Riesgo si CAC es mayor al esperado
  - ⚠️ Necesita pricing que mercado acepte

---

## 14. Referencias Cruzadas

### 14.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Product Vision** | `00_Global/A_Fundacionales/Product_Vision.md` | Visión estratégica que este plan ejecuta |
| **Business Model Canvas** | `00_Global/F_Negocio_Etica/Business_Model_Canvas.md` | Modelo de negocio y unit economics |
| **FinOps and Cloud Cost Model** | `00_Global/D_Operaciones/FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |
| **04_Master_UC_Registry** | `00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md` | 162 UCs del MVP |
| **05_Cross_EPIC_Dependency_Map** | `00_Global/G_Gobierno_Documental/05_Cross_EPIC_Dependency_Map.md` | Dependencias entre EPICs |
| **09_Cryptographic_Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares técnicos a implementar |
| **10_AI_Ethics_Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Ética en IA a implementar |
| **11_Privacy_Framework** | `00_Global/G_Gobierno_Documental/11_Privacy_Retention_and_Consent_Framework.md` | Privacidad a implementar |

### 14.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **Semantic Versioning** | SemVer | https://semver.org/ | Versionado de releases |
| **Scrum Guide** | Scrum.org | https://www.scrumguides.org/ | Agile ceremonies |
| **SAFe** | Scaled Agile | https://www.scaledagileframework.com/ | Scaling agile |
| **OKR Framework** | Intel/Google | https://www.whatmatters.com/ | Goal setting |
| **Lean Startup** | Eric Ries | https://theleanstartup.com/ | MVP validation |
| **Product-Market Fit** | Marc Andreessen | https://pmarchive.com/ | Market validation |

### 14.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Roadmap Planning** | Productboard, Aha!, Jira Product Discovery | Roadmap visualization |
| **Project Management** | Jira, Linear, Asana | Sprint planning, tracking |
| **Release Management** | GitHub Releases, GitLab Releases | Version management |
| **CI/CD** | GitHub Actions, GitLab CI, Jenkins | Automated deployments |
| **Monitoring** | Datadog, Grafana, PagerDuty | Release monitoring |
| **Analytics** | Mixpanel, Amplitude, Metabase | User behavior tracking |
| **Communication** | Slack, Notion, Confluence | Team coordination |
| **Documentation** | Notion, Confluence, GitBook | Release notes, docs |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del MVP Roadmap and Release Plan con 4 fases (18 meses), hitos, dependencias, go-to-market, riesgos, métricas, gobernanza, plan de releases y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Detailed Gantt Chart (`00_Global/G_Gobierno_Documental/Roadmap/Gantt_Chart.xlsx`)
- **Anexo B:** Sprint Templates (`00_Global/G_Gobierno_Documental/Roadmap/Sprint_Templates/`)
- **Anexo C:** Release Notes Archive (`00_Global/G_Gobierno_Documental/Roadmap/Release_Notes/`)
- **Anexo D:** Risk Register (`00_Global/G_Gobierno_Documental/Roadmap/Risk_Register.xlsx`)
- **Anexo E:** Metrics Dashboard (`00_Global/G_Gobierno_Documental/Roadmap/Metrics_Dashboard.md`)
- **Anexo F:** Go-to-Market Playbook (`00_Global/G_Gobierno_Documental/Roadmap/GTM_Playbook.md`)
- **Anexo G:** Funding Milestones (`00_Global/G_Gobierno_Documental/Roadmap/Funding_Milestones.md`)
- **Anexo H:** Semantic Versioning Specification (`https://semver.org/`)
- **Anexo I:** Scrum Guide (`https://www.scrumguides.org/`)
- **Anexo J:** Lean Startup Methodology (`https://theleanstartup.com/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Roadmap claro y ejecutable hacia el MVP y más allá</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🚀 Este documento contiene el plan de roadmap MVP. Acceso para CEO, CTO, CFO, Board y Product Owners.</i>
</div>