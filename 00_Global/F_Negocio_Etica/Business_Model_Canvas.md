# Business Model Canvas — Modelo de Negocio HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** F_Negocio_Etica  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Negocio — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CEOs, CFOs, Board of Directors, inversores de impacto y auditores financieros  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Business Model Canvas](#2-business-model-canvas)
- [3. Value Propositions por Segmento](#3-value-propositions-por-segmento)
- [4. Customer Segments](#4-customer-segments)
- [5. Revenue Streams](#5-revenue-streams)
- [6. Cost Structure](#6-cost-structure)
- [7. Key Activities, Resources y Partnerships](#7-key-activities-resources-y-partnerships)
- [8. Unit Economics](#8-unit-economics)
- [9. Proyecciones Financieras](#9-proyecciones-financieras)
- [10. Análisis de Moats y Ventajas Competitivas](#10-análisis-de-moats-y-ventajas-competitivas)
- [11. Estrategia de Pricing](#11-estrategia-de-pricing)
- [12. Estrategia Go-to-Market](#12-estrategia-go-to-market)
- [13. ADRs de Modelo de Negocio](#13-adrs-de-modelo-de-negocio)
- [14. Referencias Cruzadas](#14-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Business Model Canvas** define el modelo de negocio completo de HAYATE, estableciendo cómo el sistema genera, entrega y captura valor para todos los stakeholders: equinos, santuarios, adoptantes, donantes, autoridades y la sociedad en general. Es el documento de referencia para CEO, CFO, Board of Directors e inversores.

### 1.2. Alcance

Este documento cubre:

- ✅ **Business Model Canvas** completo con 9 bloques estratégicos
- ✅ **Value Propositions** detalladas por segmento de cliente
- ✅ **Customer Segments** con TAM, SAM, SOM
- ✅ **Revenue Streams** diversificados (SaaS, marketplace, API economy, data)
- ✅ **Cost Structure** con breakdown por categoría
- ✅ **Key Activities, Resources y Partnerships** estratégicos
- ✅ **Unit Economics** con LTV, CAC, payback period
- ✅ **Proyecciones financieras** a 5 años
- ✅ **Análisis de Moats** y ventajas competitivas sostenibles
- ✅ **Estrategia de Pricing** con modelos B2B, B2C, B2B2C
- ✅ **Go-to-Market Strategy** con land-and-expand
- ✅ **ADRs de negocio** con justificación estratégica

### 1.3. Principios del Modelo de Negocio

1. **Impacto sobre Profit**: El bienestar animal precede al lucro, pero la sostenibilidad financiera permite escalar el impacto.
2. **Transparencia Radical**: Todas las métricas financieras y de impacto son verificables criptográficamente.
3. **Inclusión Digital**: Modelo freemium que permite a santuarios pequeños acceder a tecnología de elite.
4. **Sostenibilidad a Largo Plazo**: Decisiones que benefician a las próximas generaciones de equinos.
5. **Stakeholder Capitalism**: Valor para todos los stakeholders, no solo shareholders.
6. **Data-Driven**: Decisiones basadas en datos verificables, no en intuición.
7. **Network Effects**: Cada nuevo usuario hace el producto más valioso para todos.
8. **Platform Strategy**: Evolución de SaaS vertical a ecosistema de plataforma.

---

## 2. Business Model Canvas

### 2.1. Canvas Visual

```plantuml
@startuml Business_Model_Canvas
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Business Model Canvas — HAYATE (疾風)

rectangle "🤝 Key Partnerships" as Partners {
    rectangle "SENASA, USDA, EFSA" as P1
    rectangle "FEI, Stud Books" as P2
    rectangle "Aseguradoras ecuestres" as P3
    rectangle "AWS, Google Cloud" as P4
    rectangle "Universidades" as P5
    rectangle "ONGs bienestar animal" as P6
    rectangle "NIST, ENISA (PQC)" as P7
}

rectangle "🔑 Key Activities" as Activities {
    rectangle "Desarrollo de plataforma" as A1
    rectangle "ML/AI model training" as A2
    rectangle "Compliance y certificaciones" as A3
    rectangle "Customer success" as A4
    rectangle "Partnerships estratégicos" as A5
    rectangle "Research y desarrollo" as A6
}

rectangle "🏗️ Key Resources" as Resources {
    rectangle "Plataforma tecnológica" as R1
    rectangle "Datos de equinos (500K+)" as R2
    rectangle "Modelos de IA propietarios" as R3
    rectangle "Equipo de ingeniería" as R4
    rectangle "Marca y reputación" as R5
    rectangle "Certificaciones (ISO, SOC2)" as R6
}

rectangle "💎 Value Propositions" as Value {
    rectangle "Trazabilidad legal inmutable" as V1
    rectangle "IA predictiva para bienestar" as V2
    rectangle "Transparencia verificable" as V3
    rectangle "Reducción de reincidencia" as V4
    rectangle "Interoperabilidad global" as V5
    rectangle "Validez legal 20+ años" as V6
}

rectangle "📊 Customer Relationships" as Relationships {
    rectangle "Customer success dedicado" as CR1
    rectangle "Portal de autoservicio" as CR2
    rectangle "Comunidad de santuarios" as CR3
    rectangle "Transparencia radical" as CR4
    rectangle "Soporte 24/7 para emergencias" as CR5
}

rectangle "📢 Channels" as Channels {
    rectangle "Portal web y mobile" as C1
    rectangle "APIs para integraciones" as C2
    rectangle "Partnerships con federaciones" as C3
    rectangle "Conferencias y eventos" as C4
    rectangle "Content marketing" as C5
    rectangle "Referral program" as C6
}

rectangle "👥 Customer Segments" as Segments {
    rectangle "Santuarios y refugios" as S1
    rectangle "Clínicas veterinarias" as S2
    rectangle "Adoptantes y padrinos" as S3
    rectangle "Donantes individuales" as S4
    rectangle "Autoridades sanitarias" as S5
    rectangle "Aseguradoras ecuestres" as S6
    rectangle "Federaciones (FEI)" as S7
}

rectangle "💰 Cost Structure" as Costs {
    rectangle "Infraestructura cloud" as CO1
    rectangle "Equipo de ingeniería" as CO2
    rectangle "Customer success" as CO3
    rectangle "Marketing y ventas" as CO4
    rectangle "Compliance y certificaciones" as CO5
    rectangle "Research y desarrollo" as CO6
}

rectangle "💵 Revenue Streams" as Revenue {
    rectangle "SaaS subscriptions" as RE1
    rectangle "API monetization" as RE2
    rectangle "Marketplace commissions" as RE3
    rectangle "Data licensing" as RE4
    rectangle "Certification fees" as RE5
    rectangle "Premium features" as RE6
}

@enduml
```

### 2.2. Tabla Maestra del Canvas

| Bloque | Elementos Clave | Prioridad | Impacto en Revenue |
|--------|-----------------|-----------|-------------------|
| **Key Partnerships** | SENASA, FEI, AWS, Aseguradoras, Universidades | 🔴 Alta | Indirecto (habilita revenue) |
| **Key Activities** | Desarrollo plataforma, ML/AI, Compliance, Customer Success | 🔴 Alta | Directo (genera valor) |
| **Key Resources** | Plataforma, datos (500K+ equinos), modelos IA, equipo | 🔴 Alta | Directo (activos estratégicos) |
| **Value Propositions** | Trazabilidad legal, IA predictiva, transparencia, interoperabilidad | 🔴 Alta | Directo (diferenciador) |
| **Customer Relationships** | Customer success, autoservicio, comunidad, transparencia | 🟡 Media | Indirecto (retención) |
| **Channels** | Portal web/mobile, APIs, partnerships, content marketing | 🟡 Media | Directo (adquisición) |
| **Customer Segments** | Santuarios, clínicas, adoptantes, donantes, autoridades | 🔴 Alta | Directo (target market) |
| **Cost Structure** | Cloud, ingeniería, customer success, marketing, compliance | 🔴 Alta | Directo (margen) |
| **Revenue Streams** | SaaS, APIs, marketplace, data, certificaciones | 🔴 Alta | Directo (ingresos) |

---

## 3. Value Propositions por Segmento

### 3.1. Matriz de Value Propositions

| Segmento | Value Proposition Principal | Value Proposition Secundaria | Diferenciador Único |
|----------|----------------------------|------------------------------|---------------------|
| **Santuarios y Refugios** | "De caos operativo a gestión premium en 90 días" | Trazabilidad legal inmutable | IA predictiva + PQC + VCs |
| **Clínicas Veterinarias** | "Historial clínico completo con IA asistida" | Interoperabilidad FHIR global | Federated Learning + Confidential Computing |
| **Adoptantes y Padrinos** | "Adoptá con confianza, acompañá con transparencia" | Seguimiento post-adopción 365 días | Smart Contracts + ZKP + VC |
| **Donantes Individuales** | "Cada peso tiene un destino verificable" | Dashboard de impacto en tiempo real | ZKP transparency + SROI auditado |
| **Autoridades Sanitarias** | "Evidencia auditables, decisiones informadas" | Reportes automáticos de enfermedades | PQC + Legal Hold + Automated reporting |
| **Aseguradoras Ecuestres** | "Underwriting basado en datos reales" | Claims automatizados con Smart Contracts | API de fraud detection + ML |
| **Federaciones (FEI)** | "Validación de identidades y genealogía" | Antidoping con ZKP | DIDs + VCs + PQC |
| **Sociedad Global** | "Bienestar animal con estándares de seguridad bancaria" | Reducción de reincidencias de maltrato | Network effects + Data moat |

### 3.2. Value Proposition Canvas por Segmento

**Santuarios y Refugios:**

```plantuml
@startuml Value_Proposition_Santuarios
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Value Proposition Canvas — Santuarios y Refugios

rectangle "🎯 Customer Profile" {
    rectangle "Customer Jobs" as Jobs {
        rectangle "Gestionar operaciones diarias" as J1
        rectangle "Mantener trazabilidad legal" as J2
        rectangle "Facilitar adopciones exitosas" as J3
        rectangle "Reportar a autoridades" as J4
        rectangle "Captar fondos de donantes" as J5
    }
    
    rectangle "Pains" as Pains {
        rectangle "Caos operativo y administrativo" as P1
        rectangle "Falta de trazabilidad legal" as P2
        rectangle "Adopciones fallidas y reincidencias" as P3
        rectangle "Reportes manuales a SENASA" as P4
        rectangle "Desconfianza de donantes" as P5
    }
    
    rectangle "Gains" as Gains {
        rectangle "Reducción de tiempo administrativo" as G1
        rectangle "Cumplimiento legal garantizado" as G2
        rectangle "Aumento de adopciones exitosas" as G3
        rectangle "Reportes automáticos" as G4
        rectangle "Transparencia verificable" as G5
    }
}

rectangle "💎 Value Map" {
    rectangle "Products & Services" as Products {
        rectangle "Plataforma SaaS HAYATE" as Pr1
        rectangle "IA predictiva para bienestar" as Pr2
        rectangle "VCs y firmas PQC" as Pr3
        rectangle "Portal de transparencia" as Pr4
        rectangle "APIs de integración" as Pr5
    }
    
    rectangle "Pain Relievers" as Relievers {
        rectangle "Automatización de procesos" as R1
        rectangle "Trazabilidad legal inmutable" as R2
        rectangle "ML matching para adopciones" as R3
        rectangle "Reportes automáticos a SENASA" as R4
        rectangle "ZKP para transparencia" as R5
    }
    
    rectangle "Gain Creators" as Creators {
        rectangle "Reducción 60% tiempo administrativo" as C1
        rectangle "Validez legal 20+ años" as C2
        rectangle "+35% adopciones exitosas" as C3
        rectangle "Compliance automático" as C4
        rectangle "Dashboard de impacto verificable" as C5
    }
}

Jobs --> Products : "Satisface"
Pains --> Relievers : "Alivia"
Gains --> Creators : "Crea"

@enduml
```

---

## 4. Customer Segments

### 4.1. Segmentos de Clientes

| Segmento | Tamaño Global (TAM) | SAM (LATAM+UE+NA) | SOM (Año 5) | WTP (USD/mes) | Prioridad |
|----------|---------------------|-------------------|-------------|---------------|-----------|
| **Santuarios de rescate** (10-100 equinos) | 5,000 orgs | 2,000 orgs | 500 orgs | 150-500 | 🔴 P0 |
| **Refugios municipales** | 2,000 orgs | 800 orgs | 200 orgs | 200-600 | 🔴 P0 |
| **Clínicas veterinarias ecuestres** | 10,000+ clínicas | 4,000 clínicas | 1,000 clínicas | 100-300 | 🟡 P1 |
| **Haras y centros ecuestres** | 3,000 orgs | 1,200 orgs | 300 orgs | 300-800 | 🟡 P1 |
| **Federaciones ecuestres nacionales** | 100+ orgs | 50 orgs | 20 orgs | 1,000-5,000 | 🟢 P2 |
| **Aseguradoras ecuestres** | 200+ compañías | 100 compañías | 30 compañías | 500-2,000 | 🟢 P2 |

### 4.2. Segmentos de Usuarios (B2C)

| Segmento | Tamaño Global | Necesidad Principal | Monetización Indirecta |
|----------|---------------|---------------------|----------------------|
| **Adoptantes potenciales** | 500,000+ personas/año | Información verificada, proceso transparente | Conversión a donantes |
| **Donantes individuales** | 1,000,000+ personas/año | Transparencia, impacto medible | Donaciones recurrentes |
| **Voluntarios** | 200,000+ personas/año | Gestión de turnos, capacitación | Retención de santuarios |
| **Padrinos** | 300,000+ personas/año | Seguimiento del equino apadrinado | Aportes recurrentes |
| **Veterinarios independientes** | 50,000+ profesionales | Acceso a historiales clínicos verificados | Suscripción clínica |

### 4.3. Persona Types

**Persona 1: María, Coordinadora de Santuario**

- **Edad**: 35-50 años
- **Contexto**: Gestiona santuario con 30-80 equinos rescatados
- **Pains**: Caos administrativo, falta de trazabilidad legal, dificultad para captar fondos
- **Gains**: Reducción de tiempo administrativo, cumplimiento legal, aumento de donaciones
- **WTP**: USD 300-500/mes
- **Decision Driver**: ROI en tiempo y cumplimiento legal

**Persona 2: Dr. Carlos, Veterinario Ecuestre**

- **Edad**: 30-55 años
- **Contexto**: Clínica veterinaria con 50-200 equinos clientes
- **Pains**: Historiales clínicos fragmentados, falta de interoperabilidad, tiempo en paperwork
- **Gains**: Historia clínica longitudinal, IA asistida, interoperabilidad FHIR
- **WTP**: USD 100-300/mes
- **Decision Driver**: Eficiencia clínica y precisión diagnóstica

**Persona 3: Ana, Adoptante Potencial**

- **Edad**: 25-45 años
- **Contexto**: Busca adoptar equino rescatado, quiere transparencia
- **Pains**: Desconfianza en procesos de adopción, falta de información verificada
- **Gains**: Perfil 360° del equino, proceso transparente, seguimiento post-adopción
- **WTP**: USD 0 (usuario gratuito, monetización vía santuario)
- **Decision Driver**: Confianza y transparencia

**Persona 4: Juan, Donante Recurrente**

- **Edad**: 35-65 años
- **Contexto**: Donante de USD 50-500/mes a santuarios
- **Pains**: Falta de transparencia en uso de fondos, no sabe impacto real
- **Gains**: Dashboard de impacto verificable, certificados fiscales, SROI auditado
- **WTP**: USD 50-500/mes en donaciones
- **Decision Driver**: Transparencia y impacto medible

---

## 5. Revenue Streams

### 5.1. Matriz de Revenue Streams

| Revenue Stream | Tipo | Año 1 | Año 3 | Año 5 | Margen | Prioridad |
|----------------|------|-------|-------|-------|--------|-----------|
| **SaaS Subscriptions** (santuarios, clínicas, haras) | Recurrente | 70% | 60% | 50% | 80% | 🔴 P0 |
| **API Monetization** (aseguradoras, investigadores) | Usage-based | 0% | 10% | 15% | 90% | 🟡 P1 |
| **Marketplace Commissions** (vets, seguros, transporte) | Transaccional | 5% | 15% | 20% | 60% | 🟡 P1 |
| **Certification Fees** (Pasaporte, adopción) | Transaccional | 10% | 8% | 5% | 95% | 🟢 P2 |
| **Data Licensing** (datos anonimizados) | Licencia | 0% | 5% | 8% | 85% | 🟢 P2 |
| **Premium Features** (IA avanzada, analytics) | Add-on | 15% | 2% | 2% | 90% | 🟢 P2 |

### 5.2. SaaS Pricing Tiers

**Tier 1: Basic (Santuarios pequeños, < 20 equinos)**

- **Precio**: USD 150/mes
- **Incluye**:
  - Hasta 20 equinos gestionados
  - Historia clínica básica
  - Gestión de adopciones
  - Portal de transparencia básico
  - Soporte por email
- **Target**: 60% de santuarios pequeños

**Tier 2: Professional (Santuarios medianos, 20-100 equinos)**

- **Precio**: USD 300/mes
- **Incluye**:
  - Hasta 100 equinos gestionados
  - IA predictiva para bienestar
  - VCs y firmas PQC
  - Portal de transparencia avanzado
  - Integración con SENASA
  - Soporte prioritario
- **Target**: 30% de santuarios medianos

**Tier 3: Enterprise (Santuarios grandes, 100+ equinos)**

- **Precio**: USD 500-1,000/mes
- **Incluye**:
  - Equinos ilimitados
  - Todas las features de Professional
  - Multi-sede management
  - API access completo
  - Customer success dedicado
  - SLA 99.9%
  - Soporte 24/7
- **Target**: 10% de santuarios grandes

**Tier 4: Clínica Veterinaria**

- **Precio**: USD 100-300/mes
- **Incluye**:
  - Historia clínica FHIR
  - IA asistida para diagnóstico
  - Integración con laboratorios
  - Prescripción digital
  - Soporte técnico
- **Target**: Clínicas veterinarias ecuestres

**Tier 5: Federación/Aseguradora**

- **Precio**: USD 1,000-5,000/mes
- **Incluye**:
  - API access completo
  - Data licensing
  - Custom integrations
  - Dedicated support
  - SLA 99.99%
- **Target**: Federaciones ecuestres, aseguradoras

### 5.3. Revenue Projections

| Año | Santuarios | Clínicas | Federaciones | MRR Total | ARR Total |
|-----|------------|----------|--------------|-----------|-----------|
| **1** | 50 × USD 300 = USD 15,000 | 10 × USD 200 = USD 2,000 | 2 × USD 2,000 = USD 4,000 | USD 21,000 | USD 252,000 |
| **2** | 200 × USD 300 = USD 60,000 | 50 × USD 200 = USD 10,000 | 5 × USD 2,000 = USD 10,000 | USD 80,000 | USD 960,000 |
| **3** | 600 × USD 300 = USD 180,000 | 200 × USD 200 = USD 40,000 | 10 × USD 2,000 = USD 20,000 | USD 240,000 | USD 2,880,000 |
| **4** | 1,200 × USD 300 = USD 360,000 | 500 × USD 200 = USD 100,000 | 15 × USD 2,000 = USD 30,000 | USD 490,000 | USD 5,880,000 |
| **5** | 2,000 × USD 300 = USD 600,000 | 1,000 × USD 200 = USD 200,000 | 20 × USD 2,000 = USD 40,000 | USD 840,000 | USD 10,080,000 |

**Nota**: Proyecciones conservadoras basadas en conversión del 10% del SAM en Año 5.

---

## 6. Cost Structure

### 6.1. Breakdown de Costos

| Categoría | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 | % de Revenue (Año 5) |
|-----------|-------|-------|-------|-------|-------|---------------------|
| **Infraestructura Cloud** | USD 216,000 | USD 420,000 | USD 624,000 | USD 696,000 | USD 725,100 | 7.2% |
| **Equipo de Ingeniería** | USD 600,000 | USD 1,200,000 | USD 1,800,000 | USD 2,400,000 | USD 3,000,000 | 29.8% |
| **Customer Success** | USD 120,000 | USD 240,000 | USD 360,000 | USD 480,000 | USD 600,000 | 6.0% |
| **Marketing y Ventas** | USD 180,000 | USD 360,000 | USD 540,000 | USD 720,000 | USD 900,000 | 8.9% |
| **Compliance y Certificaciones** | USD 150,000 | USD 200,000 | USD 250,000 | USD 300,000 | USD 350,000 | 3.5% |
| **Research y Desarrollo** | USD 200,000 | USD 400,000 | USD 600,000 | USD 800,000 | USD 1,000,000 | 9.9% |
| **Operaciones y Admin** | USD 100,000 | USD 200,000 | USD 300,000 | USD 400,000 | USD 500,000 | 5.0% |
| **TOTAL COSTOS** | **USD 1,566,000** | **USD 3,020,000** | **USD 4,474,000** | **USD 5,796,000** | **USD 7,075,100** | **70.2%** |

### 6.2. Gross Margin Analysis

| Año | Revenue | COGS | Gross Profit | Gross Margin |
|-----|---------|------|--------------|--------------|
| **1** | USD 252,000 | USD 216,000 | USD 36,000 | 14.3% |
| **2** | USD 960,000 | USD 420,000 | USD 540,000 | 56.3% |
| **3** | USD 2,880,000 | USD 624,000 | USD 2,256,000 | 78.3% |
| **4** | USD 5,880,000 | USD 696,000 | USD 5,184,000 | 88.2% |
| **5** | USD 10,080,000 | USD 725,100 | USD 9,354,900 | 92.8% |

**Nota**: COGS incluye principalmente infraestructura cloud y soporte directo. Gross margin mejora significativamente con escala.

### 6.3. Break-Even Analysis

**Supuestos:**
- Fixed costs (equipo, operaciones, marketing): USD 1,350,000/año (Año 1)
- Variable costs (cloud, soporte): USD 216,000/año (Año 1)
- Average revenue per customer: USD 3,600/año (USD 300/mes)
- Average variable cost per customer: USD 432/año (USD 36/mes)

**Cálculo de break-even:**

```
Contribution margin per customer = USD 3,600 - USD 432 = USD 3,168
Break-even customers = Fixed costs / Contribution margin
Break-even customers = USD 1,350,000 / USD 3,168 = 426 santuarios
```

**Conclusión**: HAYATE alcanza break-even operativo con ~426 santuarios activos (proyectado para mediados de Año 3).

---

## 7. Key Activities, Resources y Partnerships

### 7.1. Key Activities

| Actividad | Descripción | Impacto en Revenue | Frecuencia |
|-----------|-------------|-------------------|------------|
| **Desarrollo de plataforma** | Construcción y mejora continua de HAYATE | Alto (core product) | Continua |
| **ML/AI model training** | Entrenamiento de modelos predictivos | Alto (diferenciador) | Trimestral |
| **Compliance y certificaciones** | ISO 27001, SOC 2, B-Corp, GDPR | Alto (trust & compliance) | Anual |
| **Customer success** | Onboarding, soporte, retención | Alto (retención) | Diaria |
| **Partnerships estratégicos** | SENASA, FEI, aseguradoras, universidades | Medio (expansión) | Trimestral |
| **Research y desarrollo** | PQC, ZKP, Digital Twin, Federated Learning | Alto (innovación) | Continua |
| **Marketing y ventas** | Adquisición de clientes, brand building | Alto (crecimiento) | Continua |

### 7.2. Key Resources

| Recurso | Tipo | Valor Estratégico | Inversión Requerida |
|---------|------|-------------------|---------------------|
| **Plataforma tecnológica** | Intangible | Alto (core asset) | USD 2M+ en desarrollo |
| **Datos de equinos (500K+)** | Intangible | Muy Alto (data moat) | Acumulación orgánica |
| **Modelos de IA propietarios** | Intangible | Alto (ML moat) | USD 500K+ en training |
| **Equipo de ingeniería** | Humano | Alto (execution) | USD 3M/año en salarios |
| **Marca y reputación** | Intangible | Medio (trust) | USD 500K/año en marketing |
| **Certificaciones (ISO, SOC2)** | Intangible | Alto (compliance) | USD 100K/año |
| **Partnerships estratégicos** | Relacional | Alto (distribution) | USD 200K/año en BD |

### 7.3. Key Partnerships

| Partner | Tipo de Partnership | Valor para HAYATE | Valor para Partner |
|---------|---------------------|-------------------|-------------------|
| **SENASA / USDA / EFSA** | Regulatory | Compliance, distribución | Modernización regulatoria |
| **FEI / Stud Books** | Industry | Validación, distribución | Digital transformation |
| **Aseguradoras ecuestres** | Commercial | Revenue share, data | Underwriting preciso |
| **AWS / Google Cloud** | Technology | Infraestructura, créditos | Case study, revenue |
| **Universidades** | Research | ML models, research papers | Data access, funding |
| **ONGs bienestar animal** | Mission | Credibilidad, distribución | Tecnología, impacto |
| **NIST / ENISA** | Standards | PQC validation, compliance | Adoption of standards |

---

## 8. Unit Economics

### 8.1. Métricas de Unit Economics

| Métrica | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 | Target |
|---------|-------|-------|-------|-------|-------|--------|
| **ARPU (USD/mes)** | USD 300 | USD 320 | USD 350 | USD 380 | USD 400 | USD 500 |
| **CAC (USD)** | USD 1,500 | USD 1,200 | USD 1,000 | USD 800 | USD 600 | USD 500 |
| **LTV (USD)** | USD 10,800 | USD 11,520 | USD 12,600 | USD 13,680 | USD 14,400 | USD 18,000 |
| **LTV/CAC** | 7.2x | 9.6x | 12.6x | 17.1x | 24.0x | > 10x |
| **Payback Period** | 5 meses | 3.75 meses | 2.86 meses | 2.11 meses | 1.5 meses | < 12 meses |
| **Gross Margin** | 14.3% | 56.3% | 78.3% | 88.2% | 92.8% | > 80% |
| **Net Revenue Retention** | 110% | 115% | 120% | 125% | 130% | > 120% |
| **Churn Rate (mensual)** | 5% | 4% | 3% | 2.5% | 2% | < 3% |

### 8.2. CAC Breakdown

| Canal de Adquisición | % de CAC | Costo por Lead | Conversión | CAC por Canal |
|----------------------|----------|----------------|------------|---------------|
| **Content Marketing** | 25% | USD 50 | 5% | USD 1,000 |
| **Partnerships (FEI, SENASA)** | 30% | USD 100 | 10% | USD 1,000 |
| **Referral Program** | 20% | USD 30 | 15% | USD 200 |
| **Conferencias y Eventos** | 15% | USD 200 | 8% | USD 2,500 |
| **Paid Ads (LinkedIn, Google)** | 10% | USD 150 | 3% | USD 5,000 |
| **Promedio Ponderado** | 100% | — | — | USD 1,500 |

### 8.3. LTV Calculation

**Fórmula:**

```
LTV = ARPU × Gross Margin × (1 / Churn Rate)

Ejemplo Año 5:
LTV = USD 400 × 92.8% × (1 / 0.02)
LTV = USD 400 × 0.928 × 50
LTV = USD 18,560
```

**Componentes de LTV:**

| Componente | Año 1 | Año 3 | Año 5 |
|------------|-------|-------|-------|
| **ARPU** | USD 300 | USD 350 | USD 400 |
| **Gross Margin** | 14.3% | 78.3% | 92.8% |
| **Churn Rate** | 5% | 3% | 2% |
| **Customer Lifetime (meses)** | 20 | 33 | 50 |
| **LTV** | USD 857 | USD 9,100 | USD 18,560 |

---

## 9. Proyecciones Financieras

### 9.1. Income Statement Projections

| Concepto | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|----------|-------|-------|-------|-------|-------|
| **Revenue** | USD 252,000 | USD 960,000 | USD 2,880,000 | USD 5,880,000 | USD 10,080,000 |
| **COGS** | USD 216,000 | USD 420,000 | USD 624,000 | USD 696,000 | USD 725,100 |
| **Gross Profit** | USD 36,000 | USD 540,000 | USD 2,256,000 | USD 5,184,000 | USD 9,354,900 |
| **Operating Expenses** | USD 1,350,000 | USD 2,600,000 | USD 3,850,000 | USD 5,100,000 | USD 6,350,000 |
| **EBITDA** | (USD 1,314,000) | (USD 2,060,000) | (USD 1,594,000) | USD 84,000 | USD 3,004,900 |
| **EBITDA Margin** | -521% | -215% | -55% | 1.4% | 29.8% |
| **Net Income** | (USD 1,500,000) | (USD 2,300,000) | (USD 1,800,000) | USD 50,000 | USD 2,500,000 |
| **Net Margin** | -595% | -240% | -62.5% | 0.8% | 24.8% |

### 9.2. Cash Flow Projections

| Concepto | Año 1 | Año 2 | Año 3 | Año 4 | Año 5 |
|----------|-------|-------|-------|-------|-------|
| **Cash from Operations** | (USD 1,200,000) | (USD 1,800,000) | (USD 1,000,000) | USD 500,000 | USD 3,500,000 |
| **Cash from Investing** | (USD 500,000) | (USD 300,000) | (USD 400,000) | (USD 500,000) | (USD 600,000) |
| **Cash from Financing** | USD 2,500,000 | USD 3,000,000 | USD 5,000,000 | USD 0 | USD 0 |
| **Net Cash Flow** | USD 800,000 | USD 900,000 | USD 3,600,000 | USD 0 | USD 2,900,000 |
| **Cash Balance (End of Year)** | USD 800,000 | USD 1,700,000 | USD 5,300,000 | USD 5,300,000 | USD 8,200,000 |

### 9.3. Funding Requirements

| Ronda | Monto (USD) | Valuation Pre (USD) | Uso de Fondos | Timeline |
|-------|-------------|---------------------|---------------|----------|
| **Pre-Seed** | 500,000 | 3M | MVP, primeros 10 santuarios | Mes 0-6 |
| **Seed** | 2,000,000 | 10M | Expansión LATAM, IA básica | Mes 6-18 |
| **Serie A** | 10,000,000 | 50M | Expansión global, marketplace | Mes 18-36 |
| **Serie B** | 30,000,000 | 150M | Ecosistema, M&A estratégico | Mes 36-60 |

**Inversores objetivo:**

- **Pre-Seed/Seed**: Angel investors, family offices de impacto, aceleradoras (Y Combinator, Techstars)
- **Serie A**: VCs especializados en SaaS vertical (Bessemer, Insight Partners), fondos de impacto (Acumen, Omidyar)
- **Serie B**: Growth equity firms, strategic investors (empresas ecuestres, aseguradoras)

---

## 10. Análisis de Moats y Ventajas Competitivas

### 10.1. Los 4 Moats de HAYATE

```plantuml
@startuml Moats_Analysis
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Análisis de Moats — HAYATE (疾風)

rectangle "🔐 Moat Criptográfico\n(PQC + Agile Crypto + VCs)" as Moat1 #FFCDD2
rectangle "📊 Moat de Datos\n(500K equinos + IA + Federated Learning)" as Moat2 #C8E6C9
rectangle "🌐 Moat de Red\n(Network effects: santuarios ↔ adoptantes ↔ vets)" as Moat3 #BBDEFB
rectangle "⚖️ Moat Regulatorio\n(Estándar ante SENASA, FEI, gobiernos)" as Moat4 #FFE0B2

Moat1 --> Moat2 : "Datos inmutables\nalimentan IA"
Moat2 --> Moat3 : "Mejor matching\nmás adopciones"
Moat3 --> Moat4 : "Red grande\n= estándar de facto"
Moat4 --> Moat1 : "Regulación exige\nPQC y VCs"

note right of Moat1
  **Durabilidad**: 10-15 años
  **Dificultad de replicación**: Muy alta
  **Inversión requerida**: USD 5M+
  **Tiempo de construcción**: 3-5 años
end note

note right of Moat2
  **Durabilidad**: 5-10 años
  **Dificultad de replicación**: Altísima
  **Inversión requerida**: USD 10M+
  **Tiempo de construcción**: 5-7 años
end note

note right of Moat3
  **Durabilidad**: Permanente
  **Dificultad de replicación**: Extrema
  **Inversión requerida**: USD 20M+
  **Tiempo de construcción**: 7-10 años
end note

note right of Moat4
  **Durabilidad**: 10+ años
  **Dificultad de replicación**: Muy alta
  **Inversión requerida**: USD 15M+
  **Tiempo de construcción**: 5-8 años
end note

@enduml
```

### 10.2. Análisis Detallado de Moats

| Moat | Descripción | Durabilidad | Dificultad de Replicación | Inversión Requerida | Tiempo de Construcción |
|------|-------------|-------------|--------------------------|---------------------|----------------------|
| **Criptográfico** | PQC + Agile Crypto + VCs W3C + ZKP | 10-15 años | Muy alta | USD 5M+ | 3-5 años |
| **De Datos** | 500K+ equinos, historiales clínicos, IA entrenada | 5-10 años | Altísima | USD 10M+ | 5-7 años |
| **De Red** | Network effects entre santuarios, adoptantes, vets, donantes | Permanente | Extrema | USD 20M+ | 7-10 años |
| **Regulatorio** | Estándar ante SENASA, FEI, gobiernos | 10+ años | Muy alta | USD 15M+ | 5-8 años |

### 10.3. Competitive Landscape

| Competidor | Fortaleza | Debilidad | Diferenciación HAYATE |
|------------|-----------|-----------|----------------------|
| **ShelterLuv** (EE.UU.) | Base instalada grande | Solo mascotas, sin equinos, sin PQC | Especialización equina + PQC + VCs |
| **HippoManager** (Europa) | Fuerte en haras | Sin rescate, sin adopción | Ciclo de vida completo + IA |
| **EquiRatings** | Analytics de competición | Solo deporte, sin bienestar | Bienestar integral + regulatorio |
| **StableManager** | Gestión de establos | On-premise, sin cloud | Cloud-native + offline-first + global |
| **Soluciones locales** | Conocimiento regional | Sin escalabilidad, sin seguridad | Plataforma global con localización |

---

## 11. Estrategia de Pricing

### 11.1. Pricing Philosophy

1. **Value-Based Pricing**: Precio basado en valor entregado, no en costos.
2. **Freemium para Impacto**: Santuarios pequeños acceden gratis para maximizar impacto social.
3. **Transparencia Radical**: Precios públicos, sin sorpresas.
4. **Escalabilidad con Crecimiento**: Precios escalan con tamaño del santuario.
5. **Descuentos por Impacto**: Santuarios con alto impacto social reciben descuentos.

### 11.2. Pricing Matrix

| Segmento | Tier | Precio (USD/mes) | Equinos Incluidos | Features |
|----------|------|------------------|-------------------|----------|
| **Santuarios** | Basic | 150 | < 20 | Core features |
| **Santuarios** | Professional | 300 | < 100 | + IA, VCs, PQC |
| **Santuarios** | Enterprise | 500-1,000 | Ilimitado | + Multi-sede, API, SLA |
| **Clínicas** | Standard | 100-300 | Ilimitado | FHIR, IA asistida |
| **Haras** | Premium | 300-800 | Ilimitado | Genealogía, competiciones |
| **Federaciones** | Enterprise | 1,000-5,000 | Ilimitado | API completo, custom |
| **Aseguradoras** | API Access | 500-2,000 | N/A | API monetization |
| **Adoptantes** | Free | 0 | N/A | Portal público |
| **Donantes** | Free | 0 | N/A | Portal de transparencia |

### 11.3. Pricing Experiments

**A/B Testing de Pricing:**

| Experimento | Hipótesis | Métrica de Éxito | Duración |
|-------------|-----------|------------------|----------|
| **Discount por pago anual** | 20% descuento aumenta conversión 15% | Conversion rate | 3 meses |
| **Freemium tier** | Tier gratuito aumenta adopción 30% | Sign-up rate | 6 meses |
| **Value-based pricing** | Precio por equino aumenta ARPU 25% | ARPU | 3 meses |
| **Bundle con IA** | IA avanzada aumenta retención 20% | Retention rate | 6 meses |

---

## 12. Estrategia Go-to-Market

### 12.1. Land-and-Expand Strategy

**Fase 1: Land (Meses 1-12)**

- **Target**: 50 santuarios en Argentina
- **Strategy**: Freemium + customer success dedicado
- **Goal**: Product-market fit, NPS > 50
- **Investment**: USD 500K (Pre-Seed)

**Fase 2: Expand LATAM (Meses 13-24)**

- **Target**: 200 santuarios en Argentina, Uruguay, Chile, Brasil, México
- **Strategy**: Partnerships con federaciones locales, content marketing
- **Goal**: USD 80K MRR, break-even unit economics
- **Investment**: USD 2M (Seed)

**Fase 3: Expand Global (Meses 25-48)**

- **Target**: 600 santuarios en 20 países
- **Strategy**: Partnerships con FEI, SENASA, USDA, EFSA
- **Goal**: USD 300K MRR, Serie A
- **Investment**: USD 10M (Serie A)

**Fase 4: Platform (Meses 49-60)**

- **Target**: 2,000 santuarios, marketplace activo
- **Strategy**: API economy, data licensing, M&A estratégico
- **Goal**: USD 1.5M MRR, Serie B
- **Investment**: USD 30M (Serie B)

### 12.2. Customer Acquisition Strategy

| Canal | CAC | Conversión | Escalabilidad | Prioridad |
|-------|-----|------------|---------------|-----------|
| **Partnerships (FEI, SENASA)** | USD 1,000 | 10% | Alta | 🔴 P0 |
| **Content Marketing** | USD 1,000 | 5% | Alta | 🔴 P0 |
| **Referral Program** | USD 200 | 15% | Media | 🟡 P1 |
| **Conferencias y Eventos** | USD 2,500 | 8% | Baja | 🟡 P1 |
| **Paid Ads** | USD 5,000 | 3% | Media | 🟢 P2 |

### 12.3. Retention Strategy

| Estrategia | Impacto en Churn | Costo | Implementación |
|------------|------------------|-------|----------------|
| **Customer Success dedicado** | -40% churn | Alto | Mes 1 |
| **Onboarding guiado** | -30% churn | Medio | Mes 1 |
| **QBRs trimestrales** | -20% churn | Medio | Mes 3 |
| **Community building** | -15% churn | Bajo | Mes 6 |
| **Product-led growth** | -25% churn | Alto | Mes 12 |

---

## 13. ADRs de Modelo de Negocio

### 13.1. ADR-BM-001: Modelo B2B2C con Subsidios Cruzados

- **Estado**: Aceptado
- **Contexto**: Santuarios pequeños no pueden pagar tecnología premium, pero son críticos para el impacto social.
- **Decisión**: Implementar modelo B2B2C donde santuarios grandes subsidian acceso de santuarios pequeños mediante pricing tiered.
- **Consecuencias**:
  - ✅ Inclusión digital de santuarios pequeños
  - ✅ Mayor impacto social y adopción de plataforma
  - ✅ Network effects más fuertes
  - ⚠️ Complejidad de pricing y billing
  - ⚠️ Requiere subsidio cruzado sostenible
  - ⚠️ Posible resistencia de santuarios grandes

### 13.2. ADR-BM-002: Freemium para Maximizar Impacto Social

- **Estado**: Aceptado
- **Contexto**: Barrera de entrada para santuarios pequeños puede limitar adopción y impacto.
- **Decisión**: Ofrecer tier gratuito con features básicas para santuarios < 10 equinos.
- **Consecuencias**:
  - ✅ Mayor adopción y base de usuarios
  - ✅ Impacto social maximizado
  - ✅ Pipeline de conversión a paid tiers
  - ⚠️ Costo de soporte para usuarios gratuitos
  - ⚠️ Requiere conversión eficiente a paid
  - ⚠️ Posible dilución de valor percibido

### 13.3. ADR-BM-003: API Economy para Monetización de Ecosistema

- **Estado**: Aceptado
- **Contexto**: HAYATE tiene datos y capacidades valiosas para terceros (aseguradoras, investigadores).
- **Decisión**: Monetizar APIs para terceros con pricing usage-based.
- **Consecuencias**:
  - ✅ Revenue stream diversificado
  - ✅ Ecosistema de partners más fuerte
  - ✅ Network effects adicionales
  - ⚠️ Complejidad de billing y support
  - ⚠️ Requiere documentación y developer experience
  - ⚠️ Posible competencia con partners

### 13.4. ADR-BM-004: Data Licensing con Privacidad Garantizada

- **Estado**: Aceptado
- **Contexto**: Datos anonimizados de HAYATE tienen valor para investigación y industria.
- **Decisión**: Licenciar datos anonimizados con ZKP para privacidad, revenue sharing 50% con santuarios.
- **Consecuencias**:
  - ✅ Revenue stream de alto margen
  - ✅ Incentivo para santuarios de aportar datos
  - ✅ Contribución a investigación científica
  - ⚠️ Riesgo reputacional si no se gestiona bien
  - ⚠️ Requiere gobernanza ética robusta
  - ⚠️ Complejidad legal multi-jurisdiccional

### 13.5. ADR-BM-005: Platform Strategy sobre SaaS Vertical

- **Estado**: Aceptado
- **Contexto**: SaaS vertical tiene techo de crecimiento; plataforma permite escalar sin límite.
- **Decisión**: Evolucionar de SaaS vertical a plataforma con marketplace, API economy y data licensing.
- **Consecuencias**:
  - ✅ Mayor TAM y escalabilidad
  - ✅ Network effects más fuertes
  - ✅ Múltiples revenue streams
  - ⚠️ Complejidad de gestión de plataforma
  - ⚠️ Requiere inversión significativa en infraestructura
  - ⚠️ Posible cannibalización de revenue SaaS

### 13.6. ADR-BM-006: Land-and-Expand con Focus en LATAM

- **Estado**: Aceptado
- **Contexto**: LATAM tiene alta necesidad de tecnología para bienestar animal y menor competencia.
- **Decisión**: Empezar en Argentina, expandir a LATAM, luego global.
- **Consecuencias**:
  - ✅ Menor competencia inicial
  - ✅ Mayor necesidad de mercado
  - ✅ Costos de operación más bajos
  - ⚠️ Menor WTP que EE.UU./Europa
  - ⚠️ Complejidad regulatoria multi-país
  - ⚠️ Requiere localización profunda

### 13.7. ADR-BM-007: B-Corp Certification para Diferenciación

- **Estado**: Aceptado
- **Contexto**: Inversores de impacto y clientes valoran certificación B-Corp.
- **Decisión**: Obtener certificación B-Corp en Año 3 para diferenciación y acceso a capital de impacto.
- **Consecuencias**:
  - ✅ Diferenciación en mercado
  - ✅ Acceso a capital de impacto
  - ✅ Atracción de talento con propósito
  - ⚠️ Costo de certificación y auditoría
  - ⚠️ Requisitos de reporting adicionales
  - ⚠️ Posible limitación en decisiones de negocio

---

## 14. Referencias Cruzadas

### 14.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Product Vision** | `00_Global/A_Fundacionales/Product_Vision.md` | Visión estratégica |
| **Stakeholder Map** | `00_Global/A_Fundacionales/Stakeholder_Map.md` | Stakeholders y necesidades |
| **Ethical Framework** | `00_Global/F_Negocio_Etica/Ethical_Framework.md` | Principios éticos |
| **Impact Metrics Framework** | `00_Global/F_Negocio_Etica/Impact_Metrics_Framework.md` | Métricas de impacto |
| **FinOps and Cloud Cost Model** | `00_Global/D_Operaciones/FinOps_and_Cloud_Cost_Model.md` | Costos de infraestructura |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | Requisitos regulatorios |
| **Data Strategy** | `00_Global/C_Seguridad_Datos/Data_Strategy.md` | Monetización de datos |

### 14.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **Business Model Canvas** | Strategyzer | https://www.strategyzer.com/ | Modelo de negocio |
| **Lean Startup** | Eric Ries | https://theleanstartup.com/ | Validación de modelo |
| **Unit Economics** | Various | https://www.forentrepreneurs.com/ | Métricas de negocio |
| **B-Corp Certification** | B Lab | https://www.bcorporation.net/ | Certificación de impacto |
| **ESG Reporting** | GRI, SASB | https://www.globalreporting.org/ | Reportes de sostenibilidad |
| **SROI Methodology** | Social Value UK | https://socialvalueuk.org/ | Retorno social de inversión |
| **Platform Strategy** | Parker, Van Alstyne | https://www.platformedbooks.com/ | Estrategia de plataforma |
| **Network Effects** | Network Effects Bible | https://www.networkeffects.bible/ | Efectos de red |

### 14.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Financial Modeling** | Excel, Google Sheets, Causal | Proyecciones financieras |
| **Unit Economics** | Baremetrics, ChartMogul | Métricas de SaaS |
| **Customer Analytics** | Mixpanel, Amplitude, Heap | Comportamiento de usuarios |
| **Revenue Analytics** | Stripe Analytics, Chargebee | Revenue y churn |
| **Impact Measurement** | Sopact, Impact Management Project | Métricas de impacto |
| **B-Corp Assessment** | B Impact Assessment | Evaluación de impacto |
| **Business Model Design** | Strategyzer, Miro | Canvas y diseño |
| **Competitive Intelligence** | Crunchbase, PitchBook | Análisis de competencia |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Business Model Canvas con 9 bloques estratégicos, value propositions por segmento, customer segments, revenue streams, cost structure, unit economics, proyecciones financieras a 5 años, análisis de moats, estrategia de pricing, go-to-market strategy y 7 ADRs de negocio |

---

## 📎 Anexos

- **Anexo A:** Financial model detallado (Excel) (`00_Global/F_Negocio_Etica/Financial_Model.xlsx`)
- **Anexo B:** Pricing strategy document (`00_Global/F_Negocio_Etica/Pricing_Strategy.md`)
- **Anexo C:** Go-to-market plan (`00_Global/F_Negocio_Etica/GTM_Plan.md`)
- **Anexo D:** Competitive analysis (`00_Global/F_Negocio_Etica/Competitive_Analysis.md`)
- **Anexo E:** Customer personas (`00_Global/F_Negocio_Etica/Customer_Personas.md`)
- **Anexo F:** Unit economics calculator (`00_Global/F_Negocio_Etica/Unit_Economics_Calculator.xlsx`)
- **Anexo G:** SROI methodology (`00_Global/F_Negocio_Etica/SROI_Methodology.md`)
- **Anexo H:** Business Model Canvas Template (`https://www.strategyzer.com/canvas/business-model-canvas`)
- **Anexo I:** Lean Startup Methodology (`https://theleanstartup.com/principles`)
- **Anexo J:** B-Corp Certification Process (`https://www.bcorporation.net/en-us/certification/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Negocio sostenible e impacto social como pilares de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>💼 Este documento contiene el modelo de negocio. Acceso para CEO, CFO, Board e inversores.</i>
</div>