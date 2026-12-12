# FinOps and Cloud Cost Model — Modelo de Gestión de Costos Cloud y FinOps

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** D_Operaciones  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Operaciones y Finanzas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CFOs, CTOs, FinOps Practitioners, auditores de costos y Board of Directors  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de FinOps en HAYATE](#2-principios-de-finops-en-hayate)
- [3. Arquitectura de Costos Multi-Región](#3-arquitectura-de-costos-multi-región)
- [4. Modelo de Costos por Motor](#4-modelo-de-costos-por-motor)
- [5. Unit Economics](#5-unit-economics)
- [6. Distribución de Costos Cloud](#6-distribución-de-costos-cloud)
- [7. Estrategias de Optimización](#7-estrategias-de-optimización)
- [8. Showback y Chargeback](#8-showback-y-chargeback)
- [9. Gobernanza y Presupuesto](#9-gobernanza-y-presupuesto)
- [10. Herramientas y Automatización](#10-herramientas-y-automatización)
- [11. ADRs de FinOps](#11-adrs-de-finops)
- [12. Referencias Cruzadas](#12-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **FinOps and Cloud Cost Model** define la estrategia completa de gestión de costos cloud para HAYATE, estableciendo cómo se miden, optimizan y atribuyen los costos de infraestructura a los 17 motores de dominio y 2 motores transversales. Es el documento que garantiza que la excelencia técnica (PQC, ZKP, CRDTs, Edge AI, multi-región) sea **financieramente sostenible** a lo largo del crecimiento del producto.

### 1.2. Alcance

Este documento cubre:

- ✅ **Modelo de costos multi-región** (us-east-1, eu-west-1, ap-southeast-1)
- ✅ **Unit economics** por equino, transacción, usuario y motor
- ✅ **Atribución de costos** a motores y equipos (showback/chargeback)
- ✅ **Estrategias de optimización** (Reserved Instances, Spot, right-sizing)
- ✅ **Presupuesto y forecasting** con alertas de desviación
- ✅ **Gobernanza FinOps** con roles y responsabilidades
- ✅ **Herramientas y automatización** para gestión continua
- ✅ **Impacto de tecnologías de vanguardia** (PQC, WORM, ZKP) en costos

### 1.3. Principios del Modelo

1. **Transparencia total**: Cada peso gastado tiene owner y justificación.
2. **Optimización continua**: No es un evento anual; es un proceso diario.
3. **Unit economics primero**: Medimos costo por valor entregado, no solo costo total.
4. **Arquitectura costo-consciente**: Las decisiones técnicas consideran impacto financiero.
5. **Cultura FinOps**: Todos los equipos son responsables de sus costos.
6. **Sostenibilidad a 20 años**: Los costos de PQC, WORM y LTV están presupuestados a largo plazo.

---

## 2. Principios de FinOps en HAYATE

### 2.1. Los 8 Principios de FinOps

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **F1** | **Everyone Owns Cloud Costs** | No es solo responsabilidad de Finanzas; Engineering, Product y Business participan | Showback por motor, chargeback por tenant |
| **F2** | **A Centralized Team Drives FinOps** | Equipo centralizado coordina, pero no decide solo | FinOps Guild con representantes de cada motor |
| **F3** | **Everyone Takes Action** | Cada equipo optimiza sus propios recursos | Budget alerts por equipo, KPIs de eficiencia |
| **F4** | **Reports Should Be Accessible and Timely** | Dashboards en tiempo real, no reportes mensuales tardíos | Grafana + Metabase con datos diarios |
| **F5** | **Decisions Are Driven by Business Value** | No optimizar por optimizar; maximizar ROI | Unit economics: cost per equino, cost per adoption |
| **F6** | **Understand the Unit Economics** | Saber cuánto cuesta servir a cada usuario/equino | Métricas de unit economics definidas |
| **F7** | **Take Advantage of the Variable Cost Model** | Usar Spot, Serverless, auto-scaling | 30% de workloads no críticos en Spot |
| **F8** | **Measure Long-Term Value** | Inversiones en PQC, WORM, LTV tienen ROI a 20 años | NPV de inversiones criptográficas |

### 2.2. FinOps vs. Cost Cutting Tradicional

| Aspecto | Cost Cutting Tradicional | FinOps (HAYATE) |
|---------|-------------------------|-----------------|
| **Enfoque** | Reducir costos a cualquier precio | Optimizar costo vs. valor |
| **Frecuencia** | Anual o trimestral | Continuo (diario) |
| **Responsable** | Solo Finanzas | Todos los equipos |
| **Métrica** | Costo total | Unit economics |
| **Impacto en calidad** | A menudo negativo | Neutro o positivo |
| **Cultura** | Punitiva ("gastaste de más") | Colaborativa ("cómo optimizamos") |

---

## 3. Arquitectura de Costos Multi-Región

### 3.1. Diagrama de Costos por Región

```plantuml
@startuml Multi_Region_Costs
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura de Costos Multi-Región — HAYATE (疾風)

cloud "🌎 us-east-1 (Primary)\n90% del tráfico" as Primary {
    rectangle "EKS Cluster\n(Active)" as EKS1
    rectangle "RDS Primary\n(Multi-AZ)" as RDS1
    rectangle "ElastiCache\n(Redis Cluster)" as Redis1
    rectangle "S3 WORM\n(KIZUSHI)" as S31
    rectangle "OpenSearch" as OS1
}

cloud "🌍 eu-west-1 (Secondary)\n10% del tráfico" as Secondary {
    rectangle "EKS Cluster\n(Standby)" as EKS2
    rectangle "RDS Replica" as RDS2
    rectangle "ElastiCache\n(Replica)" as Redis2
    rectangle "S3 CRR" as S32
    rectangle "OpenSearch\n(Replica)" as OS2
}

cloud "🌏 ap-southeast-1 (Tertiary)\nCold Standby" as Tertiary {
    rectangle "EKS Cluster\n(Cold)" as EKS3
    rectangle "RDS Snapshots" as RDS3
    rectangle "S3 CRR" as S33
}

note right of Primary
  **Costo mensual estimado:**
  - EKS: USD 8,000
  - RDS: USD 6,000
  - Redis: USD 2,500
  - S3 WORM: USD 4,000
  - OpenSearch: USD 3,000
  - **Total: ~USD 23,500/mes**
end note

note right of Secondary
  **Costo mensual estimado:**
  - EKS: USD 4,000 (50% capacity)
  - RDS Replica: USD 3,000
  - Redis Replica: USD 1,250
  - S3 CRR: USD 2,000
  - OpenSearch Replica: USD 1,500
  - **Total: ~USD 11,750/mes**
end note

note right of Tertiary
  **Costo mensual estimado:**
  - EKS: USD 0 (cold)
  - RDS Snapshots: USD 500
  - S3 CRR: USD 1,000
  - **Total: ~USD 1,500/mes**
end note

@enduml
```

### 3.2. Costos por Región y Componente

| Componente | us-east-1 (Primary) | eu-west-1 (Secondary) | ap-southeast-1 (Tertiary) | Total Mensual |
|------------|---------------------|----------------------|--------------------------|---------------|
| **EKS (Compute)** | USD 8,000 | USD 4,000 | USD 0 | USD 12,000 |
| **RDS PostgreSQL** | USD 6,000 | USD 3,000 | USD 500 (snapshots) | USD 9,500 |
| **ElastiCache Redis** | USD 2,500 | USD 1,250 | USD 0 | USD 3,750 |
| **S3 Standard + WORM** | USD 4,000 | USD 2,000 | USD 1,000 | USD 7,000 |
| **S3 Glacier (archival)** | USD 500 | USD 250 | USD 125 | USD 875 |
| **OpenSearch** | USD 3,000 | USD 1,500 | USD 0 | USD 4,500 |
| **CloudFront (CDN)** | USD 1,500 | USD 750 | USD 375 | USD 2,625 |
| **Route 53 + WAF** | USD 500 | USD 250 | USD 125 | USD 875 |
| **Kafka/MSK** | USD 2,000 | USD 1,000 | USD 0 | USD 3,000 |
| **Lambda (serverless)** | USD 800 | USD 400 | USD 200 | USD 1,400 |
| **Secrets Manager + KMS** | USD 300 | USD 150 | USD 75 | USD 525 |
| **Datadog/Observability** | USD 2,500 | USD 1,250 | USD 625 | USD 4,375 |
| **Otros (NAT, ELB, etc.)** | USD 1,200 | USD 600 | USD 300 | USD 2,100 |
| **TOTAL POR REGIÓN** | **USD 32,800** | **USD 16,400** | **USD 3,325** | **USD 52,525** |

### 3.3. Costos de Tecnologías de Vanguardia

| Tecnología | Costo Adicional Mensual | Justificación | ROI Esperado |
|------------|------------------------|---------------|--------------|
| **PQC (ML-DSA signatures)** | USD 500 | Overhead computacional de firmas híbridas | Validez legal 20+ años |
| **WORM Storage (S3 Object Lock)** | USD 1,200 | 20% más caro que S3 estándar | Compliance legal, inmutabilidad |
| **LTV Archives (RFC 3126)** | USD 800 | Almacenamiento separado con redundancia | Validez criptográfica a largo plazo |
| **Confidential Computing (Nitro Enclaves)** | USD 2,000 | Instancias con enclave seguro | Protección de datos ultra-sensibles |
| **ZKP (zk-STARKs computation)** | USD 1,500 | Overhead de generación/verificación | Privacidad verificable sin revelar datos |
| **Edge AI (model distribution)** | USD 300 | OTA updates de modelos a dispositivos | Inferencia offline, reducción de costos cloud |
| **CRDTs (Yjs/Automerge)** | USD 200 | Overhead de metadata en sync | Resolución automática de conflictos |
| **Smart Contracts (Polygon)** | USD 400 | Gas fees en Layer 2 | Automatización de contratos legales |
| **Federated Learning** | USD 1,000 | Coordinación de entrenamiento distribuido | Privacidad de datos clínicos |
| **TOTAL Vanguardia** | **USD 7,900/mes** | | **Diferenciador competitivo** |

---

## 4. Modelo de Costos por Motor

### 4.1. Atribución de Costos por Motor

```plantuml
@startuml Cost_Allocation_by_Motor
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Atribución de Costos por Motor — HAYATE (疾風)

rectangle "💰 Costo Total: USD 60,425/mes" as Total

package "🔴 Motores Críticos (60% del costo)" {
    rectangle "KIZUSHI\n(Audit + WORM)\nUSD 8,500" as KIZUSHI
    rectangle "VITA\n(Veterinaria + FHIR)\nUSD 6,200" as VITA
    rectangle "RESCUE\n(Offline + Edge AI)\nUSD 5,800" as RESCUE
    rectangle "HITO + SHUGO\n(IAM + Auth)\nUSD 5,500" as HITO
    rectangle "OMOTE\n(Portal + Payments)\nUSD 5,200" as OMOTE
    rectangle "UMA\n(Identidad + VCs)\nUSD 4,800" as UMA
}

package "🟡 Motores Importantes (30% del costo)" {
    rectangle "MATCH\n(Adopción + ML)\nUSD 3,500" as MATCH
    rectangle "TENPO\n(IoT + Instalaciones)\nUSD 3,200" as TENPO
    rectangle "TSUNAGU\n(Integraciones)\nUSD 2,800" as TSUNAGU
    rectangle "KIDŌ\n(Offline + CRDTs)\nUSD 2,500" as KIDO
    rectangle "HOUSHI\n(Legal + ZKP)\nUSD 2,200" as HOUSHI
    rectangle "NOTIFY\n(Notificaciones)\nUSD 2,000" as NOTIFY
}

package "🟢 Motores Secundarios (10% del costo)" {
    rectangle "KAIFUKU\n(Rehabilitación)\nUSD 1,200" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro)\nUSD 1,000" as SHUTEN
    rectangle "MEMORIA\n(Fallecimiento)\nUSD 900" as MEMORIA
    rectangle "VAL\n(Vida Activa)\nUSD 800" as VAL
    rectangle "KIZUNA\n(ReBAC)\nUSD 700" as KIZUNA
    rectangle "AI Platform\n(ML Training)\nUSD 600" as AI
}

Total --> KIZUSHI
Total --> VITA
Total --> RESCUE
Total --> HITO
Total --> OMOTE
Total --> UMA
Total --> MATCH
Total --> TENPO
Total --> TSUNAGU
Total --> KIDO
Total --> HOUSHI
Total --> NOTIFY
Total --> KAIFUKU
Total --> SHUTEN
Total --> MEMORIA
Total --> VAL
Total --> KIZUNA
Total --> AI

@enduml
```

### 4.2. Tabla Maestra de Costos por Motor

| Motor | Costo Mensual | % del Total | Costo por Equino (50K equinos) | Costo por Transacción | Justificación |
|-------|---------------|-------------|-------------------------------|----------------------|---------------|
| **KIZUSHI** | USD 8,500 | 14.1% | USD 0.17 | USD 0.0085 | WORM + PQC + LTV + triple replicación |
| **VITA** | USD 6,200 | 10.3% | USD 0.12 | USD 0.0062 | FHIR + Confidential Computing |
| **RESCUE** | USD 5,800 | 9.6% | USD 0.12 | USD 0.0058 | Edge AI + offline-first + CRDTs |
| **HITO + SHUGO** | USD 5,500 | 9.1% | USD 0.11 | USD 0.0055 | IAM multi-tenant + ZKP |
| **OMOTE** | USD 5,200 | 8.6% | USD 0.10 | USD 0.0052 | CDN + payments + anti-scraping |
| **UMA** | USD 4,800 | 7.9% | USD 0.10 | USD 0.0048 | VCs + DIDs + PQC signatures |
| **MATCH** | USD 3,500 | 5.8% | USD 0.07 | USD 0.0035 | ML matching + Smart Contracts |
| **TENPO** | USD 3,200 | 5.3% | USD 0.06 | USD 0.0032 | IoT + Digital Twin infra |
| **TSUNAGU** | USD 2,800 | 4.6% | USD 0.06 | USD 0.0028 | API Gateway + integraciones |
| **KIDŌ** | USD 2,500 | 4.1% | USD 0.05 | USD 0.0025 | Offline sync + device mgmt |
| **HOUSHI** | USD 2,200 | 3.6% | USD 0.04 | USD 0.0022 | ZKP + Confidential Computing |
| **NOTIFY** | USD 2,000 | 3.3% | USD 0.04 | USD 0.0020 | Multi-channel + AIOps |
| **KAIFUKU** | USD 1,200 | 2.0% | USD 0.02 | USD 0.0012 | Digital Twin + ML |
| **SHŪTEN** | USD 1,000 | 1.7% | USD 0.02 | USD 0.0010 | Smart Contracts + IoT |
| **MEMORIA** | USD 900 | 1.5% | USD 0.02 | USD 0.0009 | WORM + LTV + PQC |
| **VAL** | USD 800 | 1.3% | USD 0.02 | USD 0.0008 | ML predictivo + wearables |
| **KIZUNA** | USD 700 | 1.2% | USD 0.01 | USD 0.0007 | Graph DB + policy engine |
| **AI Platform** | USD 600 | 1.0% | USD 0.01 | USD 0.0006 | Federated Learning + training |
| **Shared Infra** | USD 3,025 | 5.0% | USD 0.06 | USD 0.0030 | DNS, WAF, monitoring, etc. |
| **TOTAL** | **USD 60,425** | **100%** | **USD 1.21** | **USD 0.0604** | |

---

## 5. Unit Economics

### 5.1. Métricas de Unit Economics

| Métrica | Año 1 (50 santuarios) | Año 3 (500 santuarios) | Año 5 (2,000 santuarios) | Objetivo |
|---------|----------------------|------------------------|--------------------------|----------|
| **Cost per Equino** | USD 24.00 | USD 6.00 | USD 1.21 | < USD 5.00 |
| **Cost per Transaction** | USD 0.50 | USD 0.15 | USD 0.06 | < USD 0.10 |
| **Cost per Active User** | USD 120.00 | USD 30.00 | USD 12.00 | < USD 20.00 |
| **Cost per Adoption** | USD 500.00 | USD 120.00 | USD 50.00 | < USD 100.00 |
| **Cost per Rescue** | USD 800.00 | USD 200.00 | USD 80.00 | < USD 150.00 |
| **Infrastructure Cost / MRR** | 333% | 67% | 13% | < 20% |
| **Gross Margin** | -233% | 33% | 87% | > 80% |

### 5.2. Break-Even Analysis

**Supuestos:**
- MRR por santuario: USD 300/mes (promedio)
- Costo de adquisición (CAC): USD 1,500
- Costo de servicio (COGS): USD 1.21/equino/mes
- Equinos por santuario: 40 (promedio)

**Cálculo de break-even:**

```
COGS por santuario = 40 equinos × USD 1.21 = USD 48.40/mes
Gross Profit por santuario = USD 300 - USD 48.40 = USD 251.60/mes
Gross Margin = 251.60 / 300 = 83.9%

Fixed Costs (equipo, oficinas, etc.) = USD 80,000/mes
Break-even santuarios = 80,000 / 251.60 = 318 santuarios
```

**Conclusión**: HAYATE alcanza break-even operativo con ~320 santuarios activos (Año 3 proyectado: 500 santuarios).

### 5.3. Proyección de Costos a 5 Años

| Año | Santuarios | Equinos | Infraestructura/mes | Infraestructura/año | Cost per Equino |
|-----|------------|---------|---------------------|---------------------|-----------------|
| **1** | 50 | 2,000 | USD 18,000 | USD 216,000 | USD 9.00 |
| **2** | 200 | 10,000 | USD 35,000 | USD 420,000 | USD 3.50 |
| **3** | 500 | 50,000 | USD 52,000 | USD 624,000 | USD 1.04 |
| **4** | 1,200 | 150,000 | USD 58,000 | USD 696,000 | USD 0.39 |
| **5** | 2,000 | 500,000 | USD 60,425 | USD 725,100 | USD 0.12 |

**Nota**: El costo por equino disminuye drásticamente por economías de escala; la infraestructura crece sub-linealmente.

---

## 6. Distribución de Costos Cloud

### 6.1. Por Categoría de Servicio

```plantuml
@startuml Cost_Distribution
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Distribución de Costos Cloud — HAYATE (疾風)

rectangle "Costos Mensuales Totales\nUSD 60,425 (100%)" as Total #E3F2FD

package "Infraestructura Core (72.2%)" {
    rectangle "Compute (EKS, EC2, Lambda)\nUSD 22,000 — 36.4%" as Compute #BBDEFB
    rectangle "Database (RDS, ElastiCache)\nUSD 13,250 — 21.9%" as Database #C8E6C9
    rectangle "Storage (S3, EBS, Glacier)\nUSD 8,375 — 13.9%" as Storage #FFF9C4
}

package "Operación y Plataforma (22.2%)" {
    rectangle "Observability (Datadog, OpenSearch)\nUSD 4,375 — 7.2%" as Observability #FFE0B2
    rectangle "Network (CloudFront, Route53, NAT)\nUSD 3,500 — 5.8%" as Network #E1BEE7
    rectangle "Integration (Kafka, API Gateway)\nUSD 3,000 — 5.0%" as Integration #D7CCC8
    rectangle "Security (WAF, KMS, Secrets)\nUSD 2,525 — 4.2%" as Security #FFCDD2
}

package "Innovación y Compliance (5.6%)" {
    rectangle "Vanguardia (PQC, WORM, LTV, ZKP)\nUSD 2,800 — 4.6%" as Vanguardia #F8BBD0
    rectangle "AI/ML (SageMaker, GPU)\nUSD 600 — 1.0%" as AIML #B2EBF2
}

Total --> Compute
Total --> Database
Total --> Storage
Total --> Observability
Total --> Network
Total --> Integration
Total --> Security
Total --> Vanguardia
Total --> AIML

@enduml
```

### 6.2. Tabla de Distribución Detallada

| Categoría | Costo Mensual | % del Total | Estrategia de Optimización |
|-----------|---------------|-------------|---------------------------|
| **Compute** | USD 22,000 | 36.4% | Reserved Instances (70%), Spot (20%), On-Demand (10%) |
| **Database** | USD 13,250 | 21.9% | Multi-AZ solo para críticos, read replicas bajo demanda |
| **Storage** | USD 8,375 | 13.9% | Lifecycle policies (hot → warm → cold → archive) |
| **Network** | USD 3,500 | 5.8% | CDN caching agresivo, compression |
| **Security** | USD 2,525 | 4.2% | Key rotation automatizada, shared KMS |
| **Observability** | USD 4,375 | 7.2% | Sampling de traces (10%), retención de logs 90 días |
| **Integration** | USD 3,000 | 5.0% | Right-sizing de Kafka clusters |
| **AI/ML** | USD 600 | 1.0% | Spot instances para training, serverless para inference |
| **Vanguardia** | USD 2,800 | 4.6% | No optimizable (requisito de compliance) |

---

## 7. Estrategias de Optimización

### 7.1. Matriz de Optimización por Estrategia

| Estrategia | Ahorro Estimado | Complejidad | Riesgo | Prioridad |
|------------|-----------------|-------------|--------|-----------|
| **Reserved Instances (1 año)** | 30-40% en compute | Baja | Bajo (compromiso 1 año) | 🔴 Alta |
| **Reserved Instances (3 años)** | 50-60% en compute | Baja | Medio (compromiso 3 años) | 🟡 Media |
| **Spot Instances** | 60-70% en workloads tolerantes a fallos | Media | Medio (interrupciones) | 🔴 Alta |
| **Right-sizing** | 20-30% en recursos sobre-provisionados | Media | Bajo | 🔴 Alta |
| **Auto-scaling** | 30-50% en workloads variables | Media | Bajo | 🔴 Alta |
| **S3 Lifecycle Policies** | 50-70% en storage de datos fríos | Baja | Bajo | 🔴 Alta |
| **Data Compression** | 40-60% en storage y transfer | Media | Bajo | 🟡 Media |
| **Caching agresivo** | 20-40% en database y API calls | Media | Medio (stale data) | 🟡 Media |
| **Serverless (Lambda)** | 50-70% en workloads esporádicos | Media | Bajo | 🟡 Media |
| **Multi-architecture (ARM/Graviton)** | 20-30% en compute | Media | Bajo | 🟢 Baja |
| **Savings Plans** | 15-20% en uso flexible | Baja | Bajo | 🟡 Media |

### 7.2. Plan de Optimización a 12 Meses

| Mes | Acción | Ahorro Estimado | Inversión | ROI |
|-----|--------|-----------------|-----------|-----|
| **1-2** | Right-sizing de instancias sobre-provisionadas | USD 5,000/mes | USD 2,000 (tiempo) | 2.5x |
| **3-4** | Comprar Reserved Instances para workloads estables | USD 8,000/mes | USD 50,000 (upfront) | 18 meses payback |
| **5-6** | Migrar workloads batch a Spot Instances | USD 3,000/mes | USD 5,000 (refactor) | 2 meses payback |
| **7-8** | Implementar S3 Lifecycle Policies | USD 2,000/mes | USD 1,000 (config) | 2 semanas payback |
| **9-10** | Migrar a Graviton (ARM) donde sea posible | USD 4,000/mes | USD 10,000 (refactor) | 3 meses payback |
| **11-12** | Optimizar observability (sampling, retención) | USD 1,500/mes | USD 3,000 (config) | 2 meses payback |
| **TOTAL** | | **USD 23,500/mes** | **USD 71,000** | **3 meses payback promedio** |

### 7.3. Optimizaciones Específicas para Tecnologías de Vanguardia

| Tecnología | Costo Actual | Optimización Posible | Ahorro |
|------------|--------------|---------------------|--------|
| **PQC Signatures** | USD 500/mes | Batch signing + caching de firmas | USD 150/mes (30%) |
| **WORM Storage** | USD 1,200/mes | Lifecycle: hot 90d → WORM después | USD 400/mes (33%) |
| **LTV Archives** | USD 800/mes | Compression + deduplication | USD 200/mes (25%) |
| **Confidential Computing** | USD 2,000/mes | Solo para datos ultra-sensibles (no todo) | USD 800/mes (40%) |
| **ZKP Generation** | USD 1,500/mes | Client-side generation (offload) | USD 600/mes (40%) |
| **Edge AI Models** | USD 300/mes | OTA updates incrementales (no full download) | USD 100/mes (33%) |
| **Smart Contracts** | USD 400/mes | Batch transactions en Polygon | USD 150/mes (37%) |

---

## 8. Showback y Chargeback

### 8.1. Modelo de Atribución

```plantuml
@startuml Showback_Chargeback_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Showback y Chargeback — HAYATE (疾風)

rectangle "☁️ Cloud Bill\n(USD 60,425/mes)" as Bill

Bill --> Shared : "Costos compartidos\n(30% = USD 18,127)"
Bill --> Direct : "Costos directos\n(70% = USD 42,298)"

Shared --> KIZUSHI : "USD 3,000\n(KIZUSHI usa más WORM)"
Shared --> VITA : "USD 2,500\n(VITA usa más DB)"
Shared --> RESCUE : "USD 2,000\n(RESCUE usa más sync)"
Shared --> OMOTE : "USD 2,500\n(OMOTE usa más CDN)"
Shared --> Otros : "USD 8,127\n(distribuido por uso)"

Direct --> UMA : "USD 4,800\n(identidad equina)"
Direct --> MATCH : "USD 3,500\n(adopción)"
Direct --> TENPO : "USD 3,200\n(instalaciones)"
Direct --> HITO : "USD 5,500\n(IAM + auth)"
Direct --> Otros : "USD 22,298\n(resto de motores)"

KIZUSHI --> TeamKIZUSHI : "Chargeback al equipo"
VITA --> TeamVITA : "Chargeback al equipo"
RESCUE --> TeamRESCUE : "Chargeback al equipo"
OMOTE --> TeamOMOTE : "Chargeback al equipo"
UMA --> TeamUMA : "Chargeback al equipo"

note right of Shared
  **Shared costs:**
  - Multi-region DR
  - Security (WAF, KMS)
  - Observability
  - Networking
  
  **Distribución:**
  Por uso medido
  (no por headcount)
end note

note right of Direct
  **Direct costs:**
  - Compute por motor
  - Storage por motor
  - Database por motor
  
  **Atribución:**
  Tags obligatorios
  en cada recurso
end note

@enduml
```

### 8.2. Tagging Strategy

**Tags obligatorios en cada recurso AWS/GCP:**

| Tag Key | Tag Value | Ejemplo | Requerido |
|---------|-----------|---------|-----------|
| `hayate:motor` | Nombre del motor | `uma`, `vita`, `rescue` | ✅ Sí |
| `hayate:ambiente` | Ambiente | `production`, `staging`, `dev` | ✅ Sí |
| `hayate:team` | Equipo responsable | `platform`, `clinical`, `rescue` | ✅ Sí |
| `hayate:cost-center` | Centro de costos | `CC-001`, `CC-002` | ✅ Sí |
| `hayate:criticality` | Criticalidad | `P0`, `P1`, `P2`, `P3` | ✅ Sí |
| `hayate:data-classification` | Clasificación de datos | `critical`, `high`, `medium`, `low` | ✅ Sí |
| `hayate:compliance` | Regulaciones aplicables | `gdpr`, `pci-dss`, `iso27001` | ✅ Sí |
| `hayate:retention` | Política de retención | `permanent`, `7y`, `1y`, `90d` | ✅ Sí |

### 8.3. Dashboards de Showback

**Métricas por equipo (dashboard mensual):**

| Métrica | Equipo UMA | Equipo VITA | Equipo RESCUE | Equipo OMOTE | Total |
|---------|-----------|-------------|---------------|--------------|-------|
| **Costo directo** | USD 4,800 | USD 6,200 | USD 5,800 | USD 5,200 | USD 42,298 |
| **Costo compartido** | USD 1,200 | USD 2,500 | USD 2,000 | USD 2,500 | USD 18,127 |
| **Costo total** | USD 6,000 | USD 8,700 | USD 7,800 | USD 7,700 | USD 60,425 |
| **% del total** | 9.9% | 14.4% | 12.9% | 12.7% | 100% |
| **Costo por equino** | USD 0.12 | USD 0.17 | USD 0.16 | USD 0.15 | USD 1.21 |
| **Costo por transacción** | USD 0.006 | USD 0.009 | USD 0.008 | USD 0.008 | USD 0.06 |
| **Trend vs. mes anterior** | +2% | +5% | -3% | +8% | +2% |
| **Budget asignado** | USD 6,500 | USD 9,000 | USD 8,000 | USD 8,000 | USD 65,000 |
| **% de budget usado** | 92% | 97% | 98% | 96% | 93% |

---

## 9. Gobernanza y Presupuesto

### 9.1. Organización FinOps

```plantuml
@startuml FinOps_Organization
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Organización FinOps — HAYATE (疾風)

rectangle "FinOps Council\n(CFO + CTO + VP Engineering)" as Council

rectangle "FinOps Lead\n(FinOps Practitioner Certified)" as Lead

rectangle "Cloud Cost Analyst" as Analyst
rectangle "Motor Owners\n(17 motores)" as Owners
rectangle "Engineering Teams" as Teams
rectangle "Finance Team" as Finance

Council --> Lead : "Define estrategia"
Lead --> Analyst : "Coordina análisis"
Lead --> Owners : "Establece budgets"
Owners --> Teams : "Implementa optimizaciones"
Analyst --> Finance : "Reporta costos"
Teams --> Analyst : "Reporta métricas de uso"

note right of Council
  **Reunión mensual**
  - Revisión de budgets
  - Aprobación de inversiones
  - Decisiones estratégicas
end note

note right of Lead
  **Responsabilidades:**
  - Dashboards de costos
  - Alertas de desviación
  - Recomendaciones de optimización
  - Reportes al Council
end note

note right of Owners
  **Cada motor tiene:**
  - Budget asignado
  - KPIs de eficiencia
  - Responsable de optimización
end note

@enduml
```

### 9.2. Ciclo de Gobernanza FinOps

| Fase | Frecuencia | Actividades | Participantes |
|------|------------|-------------|---------------|
| **Inform** | Diario | Dashboards automáticos, alertas de anomalías | FinOps Lead, Analyst |
| **Optimize** | Semanal | Identificación de oportunidades, right-sizing | Motor Owners, Teams |
| **Operate** | Mensual | Revisión de budgets, forecasting | Council, Lead, Owners |
| **Plan** | Trimestral | Plan de inversiones, Reserved Instances | Council, CFO, CTO |
| **Review** | Anual | Estrategia de largo plazo, NPV de inversiones | Board, Council |

### 9.3. Presupuesto Anual Proyectado

| Concepto | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|----------|-------|-------|-------|-------|-------|
| **Infraestructura cloud** | USD 216,000 | USD 420,000 | USD 624,000 | USD 696,000 | USD 725,100 |
| **Licencias de software** | USD 60,000 | USD 120,000 | USD 180,000 | USD 240,000 | USD 300,000 |
| **Herramientas de observabilidad** | USD 36,000 | USD 72,000 | USD 108,000 | USD 144,000 | USD 180,000 |
| **Seguridad y compliance** | USD 48,000 | USD 96,000 | USD 144,000 | USD 192,000 | USD 240,000 |
| **Soporte y SLA** | USD 24,000 | USD 48,000 | USD 72,000 | USD 96,000 | USD 120,000 |
| **Capacitación y certificaciones** | USD 12,000 | USD 24,000 | USD 36,000 | USD 48,000 | USD 60,000 |
| **TOTAL** | **USD 396,000** | **USD 780,000** | **USD 1,164,000** | **USD 1,416,000** | **USD 1,625,100** |
| **% de MRR proyectado** | 220% | 81% | 32% | 15% | 9% |

---

## 10. Herramientas y Automatización

### 10.1. Stack de Herramientas FinOps

| Categoría | Herramienta | Uso | Costo Mensual |
|-----------|-------------|-----|---------------|
| **Cloud Cost Management** | AWS Cost Explorer + AWS Budgets | Análisis nativo de costos | Incluido en AWS |
| **Multi-Cloud Cost** | CloudHealth by VMware | Vista unificada multi-cloud | USD 500 |
| **Kubernetes Cost** | Kubecost | Cost allocation por pod/namespace | USD 800 |
| **IaC Cost Estimation** | Infracost | Estimar costos en PRs de Terraform | USD 200 |
| **Reserved Instance Management** | Spot.io (NetApp) | Recomendaciones de RI y Spot | USD 400 |
| **Tagging Compliance** | AWS Config Rules | Validar tags obligatorios | USD 100 |
| **Anomaly Detection** | AWS Cost Anomaly Detection | Alertas de spending inusual | USD 50 |
| **Dashboards** | Grafana + Metabase | Visualización personalizada | USD 300 |
| **Alerting** | PagerDuty + Slack | Notificaciones de budget alerts | USD 200 |
| **TOTAL** | | | **USD 2,550/mes** |

### 10.2. Automatizaciones Clave

**1. Alertas de Budget (AWS Budgets):**

```yaml
# aws-budgets.yaml
Budgets:
  - BudgetName: "hayate-monthly-budget"
    BudgetLimit:
      Amount: 65000
      Unit: USD
    TimeUnit: MONTHLY
    BudgetType: COST
    Notifications:
      - NotificationType: ACTUAL
        ComparisonOperator: GREATER_THAN
        Threshold: 80
        ThresholdType: PERCENTAGE
        Subscribers:
          - SubscriptionType: EMAIL
            Address: finops@hayate.io
          - SubscriptionType: SNS
            Address: arn:aws:sns:us-east-1:123456789:finops-alerts
      - NotificationType: ACTUAL
        ComparisonOperator: GREATER_THAN
        Threshold: 100
        ThresholdType: PERCENTAGE
        Subscribers:
          - SubscriptionType: EMAIL
            Address: cto@hayate.io
          - SubscriptionType: SMS
            Address: +54-11-XXXX-XXXX
```

**2. Right-Sizing Automation (AWS Compute Optimizer):**

```python
# right_sizing_recommendations.py
import boto3

client = boto3.client('compute-optimizer')

def get_underutilized_instances():
    response = client.get_ec2_instance_recommendations(
        filters=[{'name': 'finding', 'values': ['Overprovisioned']}]
    )
    
    for instance in response['instanceRecommendations']:
        current = instance['currentInstanceType']
        recommended = instance['recommendationOptions'][0]['instanceType']
        savings = instance['recommendationOptions'][0]['estimatedMonthlySavings']
        
        print(f"Instance {instance['instanceArn']}:")
        print(f"  Current: {current}")
        print(f"  Recommended: {recommended}")
        print(f"  Monthly savings: USD {savings:.2f}")
        print("---")
```

**3. S3 Lifecycle Automation:**

```python
# s3_lifecycle_policy.json
{
  "Rules": [
    {
      "ID": "MoveToInfrequentAccess",
      "Filter": {"Prefix": "logs/"},
      "Status": "Enabled",
      "Transitions": [
        {"Days": 30, "StorageClass": "STANDARD_IA"},
        {"Days": 90, "StorageClass": "GLACIER"},
        {"Days": 365, "StorageClass": "DEEP_ARCHIVE"}
      ]
    },
    {
      "ID": "WORMRetention",
      "Filter": {"Prefix": "kizushi-worm/"},
      "Status": "Enabled",
      "NoncurrentVersionTransitions": [
        {"NoncurrentDays": 365, "StorageClass": "GLACIER"}
      ],
      "NoncurrentVersionExpiration": {"NoncurrentDays": 2555}
    }
  ]
}
```

---

## 11. ADRs de FinOps

### 11.1. ADR-FIN-001: Multi-Región con Active-Standby (Costo 2.5x)

- **Estado**: Aceptado
- **Contexto**: HAYATE requiere 99.99% uptime para operaciones críticas (rescate, veterinaria de emergencia). Single-region no es opción.
- **Decisión**: Implementar arquitectura multi-región active-standby con 90% tráfico en primary, 10% en secondary (canary), y cold standby en tertiary.
- **Consecuencias**:
  - ✅ RTO < 1 hora, RPO < 15 minutos
  - ✅ Resiliencia ante caídas de región completa
  - ✅ Costo 2.5x vs. single-region (USD 60K vs. USD 24K/mes)
  - ⚠️ Requiere justificación ante Board (ROI en confianza y compliance)
  - ⚠️ Complejidad de replicación y failover testing
  - ⚠️ Costo de DR drills semestrales (USD 10K/año)

### 11.2. ADR-FIN-002: Reserved Instances con Compromiso de 1 Año

- **Estado**: Aceptado
- **Contexto**: 70% de la carga de trabajo es predecible y estable (motores de dominio, databases).
- **Decisión**: Comprar Reserved Instances por 1 año para workloads estables, manteniendo flexibilidad para cambios arquitectónicos.
- **Consecuencias**:
  - ✅ Ahorro de 30-40% vs. On-Demand (USD 8,000/mes)
  - ✅ Predecibilidad de costos para forecasting
  - ✅ Payback en 6-8 meses
  - ⚠️ Compromiso de 1 año (riesgo si arquitectura cambia)
  - ⚠️ Requiere análisis cuidadoso de utilization antes de comprar
  - ⚠️ No aplicable a workloads experimentales o nuevos motores

### 11.3. ADR-FIN-003: Spot Instances para Workloads No Críticos

- **Estado**: Aceptado
- **Contexto**: 20% de la carga (batch processing, ML training, CI/CD) tolera interrupciones.
- **Decisión**: Usar Spot Instances para workloads no críticos, con checkpointing y retry logic.
- **Consecuencias**:
  - ✅ Ahorro de 60-70% en workloads elegibles (USD 3,000/mes)
  - ✅ Mayor capacidad de cómputo para mismo presupuesto
  - ✅ Ideal para ML training y batch processing
  - ⚠️ Interrupciones con 2 min de aviso (requiere graceful shutdown)
  - ⚠️ No aplicable a workloads stateful o críticos
  - ⚠️ Complejidad de implementación de checkpointing

### 11.4. ADR-FIN-004: Showback por Motor con Chargeback en Año 2

- **Estado**: Aceptado
- **Contexto**: Sin atribución de costos, los equipos no tienen incentivo para optimizar.
- **Decisión**: Implementar showback desde mes 1 (visibilidad sin consecuencia financiera) y chargeback desde año 2 (impacto en budget de equipos).
- **Consecuencias**:
  - ✅ Transparencia de costos por motor
  - ✅ Incentivo para optimización desde día 1
  - ✅ Accountability de Motor Owners
  - ⚠️ Requiere tagging estricto desde el inicio
  - ⚠️ Posible resistencia cultural al chargeback
  - ⚠️ Complejidad de atribución de costos compartidos

### 11.5. ADR-FIN-005: Inversión en Tecnologías de Vanguardia con ROI a 20 Años

- **Estado**: Aceptado
- **Contexto**: PQC, WORM, LTV, ZKP tienen costos iniciales altos pero protegen el valor del producto a largo plazo.
- **Decisión**: Presupuestar USD 7,900/mes (13% del total) para tecnologías de vanguardia, con NPV positivo a 20 años.
- **Consecuencias**:
  - ✅ Validez legal 20+ años de documentos críticos
  - ✅ Diferenciador competitivo en el mercado
  - ✅ Compliance proactivo con regulaciones futuras
  - ⚠️ Costo inicial 3x vs. soluciones tradicionales
  - ⚠️ Requiere educación del Board sobre valor a largo plazo
  - ⚠️ ROI difícil de cuantificar en el corto plazo

### 11.6. ADR-FIN-006: Observabilidad con Sampling para Control de Costos

- **Estado**: Aceptado
- **Contexto**: La observabilidad completa (100% de traces) es prohibitivamente cara a escala.
- **Decisión**: Implementar sampling adaptativo (10% de traces en producción, 100% en errores) con retención de 90 días para logs hot y 7 años para logs cold.
- **Consecuencias**:
  - ✅ Reducción de 70% en costos de observabilidad
  - ✅ Retención de traces críticos (errores, P0 incidents)
  - ✅ Compliance con retención legal de logs
  - ⚠️ Posible pérdida de traces para debugging de problemas intermitentes
  - ⚠️ Requiere tuning cuidadoso de sampling rates
  - ⚠️ Complejidad de correlación con traces muestreados

### 11.7. ADR-FIN-007: FinOps Guild con Representantes de Cada Motor

- **Estado**: Aceptado
- **Contexto**: La optimización de costos no puede ser responsabilidad de un solo equipo; requiere participación de todos.
- **Decisión**: Crear FinOps Guild con representantes de cada motor, reunión mensual, KPIs de eficiencia y presupuesto de optimización.
- **Consecuencias**:
  - ✅ Cultura de costo-consciencia en toda la organización
  - ✅ Optimización continua desde todos los ángulos
  - ✅ Ownership de costos por Motor Owners
  - ⚠️ Requiere tiempo de equipos (4 horas/mes por representante)
  - ⚠️ Posibles conflictos entre optimización y velocidad
  - ⚠️ Necesita liderazgo fuerte de FinOps Lead

---

## 12. Referencias Cruzadas

### 12.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD, GitOps, IaC |
| **Disaster Recovery Plan** | `00_Global/D_Operaciones/Disaster_Recovery_Plan.md` | Multi-región, backups |
| **Crisis Management Protocol** | `00_Global/D_Operaciones/Crisis_Management_Protocol.md` | Incidentes y costos de crisis |
| **Offline First Strategy** | `00_Global/D_Operaciones/Offline_First_Strategy.md` | Costos de dispositivos edge |
| **Product Vision** | `00_Global/A_Fundacionales/Product_Vision.md` | Unit economics y proyecciones |
| **System Architecture Overview** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura multi-región |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | Requisitos regulatorios de retención |
| **Data Strategy** | `00_Global/C_Seguridad_Datos/Data_Strategy.md` | Retención y archivado de datos |
| **KIZUSHI Engine Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | WORM storage costs |
| **KIDŌ Engine Architecture** | `00_Global/B_Arquitectura/KIDO_Engine_Architecture.md` | Edge device costs |

### 12.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **FinOps Framework** | FinOps Foundation | https://www.finops.org/ | Marco de gestión de costos cloud |
| **FinOps Certified Practitioner** | FinOps Foundation | https://training.finops.org/ | Certificación del equipo |
| **AWS Well-Architected (Cost Optimization)** | AWS | https://aws.amazon.com/architecture/well-architected/ | Pillar de optimización de costos |
| **Azure Well-Architected (Cost)** | Microsoft | https://learn.microsoft.com/ | Pillar de costos en Azure |
| **Google Cloud FinOps** | Google | https://cloud.google.com/finops | Framework de Google |
| **TCO Calculator** | AWS | https://aws.amazon.com/tco-calculator/ | Comparación on-prem vs. cloud |
| **Pricing Calculator** | AWS/GCP | https://calculator.aws/ | Estimación de costos |
| **Reserved Instance Reporting** | AWS | https://aws.amazon.com/aws-cost-management/ | Gestión de RIs |

### 12.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso | Costo Mensual |
|-----------|-------------|-----|---------------|
| **Cloud Cost Management** | CloudHealth, Cloudability | Vista unificada multi-cloud | USD 500 |
| **Kubernetes Cost** | Kubecost, OpenCost | Cost allocation por pod | USD 800 |
| **IaC Cost Estimation** | Infracost | Estimar costos en PRs | USD 200 |
| **RI Management** | Spot.io, ProsperOps | Recomendaciones de RI | USD 400 |
| **Tagging Compliance** | AWS Config, Cloud Custodian | Validar tags | USD 100 |
| **Anomaly Detection** | AWS Cost Anomaly Detection | Alertas de spending | USD 50 |
| **Dashboards** | Grafana, Metabase | Visualización | USD 300 |
| **Alerting** | PagerDuty, Opsgenie | Budget alerts | USD 200 |
| **TOTAL** | | | **USD 2,550** |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del modelo FinOps con arquitectura multi-región, costos por motor, unit economics, estrategias de optimización, showback/chargeback, gobernanza y 7 ADRs financieros |

---

## 📎 Anexos

- **Anexo A:** Dashboard de costos en tiempo real (`00_Global/D_Operaciones/FinOps_Dashboards/`)
- **Anexo B:** Reportes mensuales de costos (`00_Global/D_Operaciones/FinOps_Reports/`)
- **Anexo C:** Presupuesto anual detallado (`00_Global/D_Operaciones/Annual_Budget.xlsx`)
- **Anexo D:** Tagging policy (`00_Global/D_Operaciones/Tagging_Policy.md`)
- **Anexo E:** Runbooks de optimización (`00_Global/D_Operaciones/Optimization_Runbooks/`)
- **Anexo F:** Reserved Instance strategy (`00_Global/D_Operaciones/RI_Strategy.md`)
- **Anexo G:** Spot Instance playbook (`00_Global/D_Operaciones/Spot_Playbook.md`)
- **Anexo H:** FinOps Framework documentation (`https://www.finops.org/framework/`)
- **Anexo I:** AWS Well-Architected Cost Optimization Pillar (`https://aws.amazon.com/architecture/well-architected/`)
- **Anexo J:** Kubecost documentation (`https://docs.kubecost.com/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — La eficiencia financiera como pilar de sostenibilidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>💰 Este documento contiene información financiera sensible. Acceso restringido a C-level y FinOps Guild.</i>
</div>