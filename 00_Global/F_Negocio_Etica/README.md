# F_Negocio_Etica — Modelo de Negocio, Marco Ético y Métricas de Impacto

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** F — Negocio y Ética  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** ✅ Completado  
> **Clasificación:** Documento Transversal de Negocio y Ética — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CEOs, CFOs, Chief Ethics Officers, inversores de impacto, organismos reguladores y auditores de ESG  

---

## 📋 Tabla de Contenidos

- [1. Propósito de esta Categoría](#1-propósito-de-esta-categoría)
- [2. Documentos en esta Categoría](#2-documentos-en-esta-categoría)
- [3. Mapa de Relaciones con Otras Categorías](#3-mapa-de-relaciones-con-otras-categorías)
- [4. Principios de Negocio y Ética](#4-principios-de-negocio-y-ética)
- [5. Orden de Lectura Recomendado](#5-orden-de-lectura-recomendado)
- [6. Criterios de Calidad Cumplidos](#6-criterios-de-calidad-cumplidos)
- [7. Proceso de Actualización](#7-proceso-de-actualización)
- [8. Métricas de Calidad de la Categoría](#8-métricas-de-calidad-de-la-categoría)
- [9. Próxima Categoría: G_Gobierno_Documental](#9-próxima-categoría-g_gobierno_documental)
- [10. Historial de Cambios](#10-historial-de-cambios)

---

## 1. Propósito de esta Categoría

La categoría **F_Negocio_Etica** contiene los documentos maestros que definen **cómo HAYATE genera valor sostenible** mientras mantiene los más altos estándares éticos en el tratamiento de datos, uso de IA, bienestar animal y transparencia financiera. Es el **marco estratégico** que garantiza que el crecimiento del negocio nunca comprometa los principios fundamentales del proyecto.

Esta categoría responde a las preguntas críticas de negocio y ética:

| Pregunta | Documento que la responde |
|----------|---------------------------|
| **¿Cómo genera valor HAYATE de forma sostenible?** | `Business_Model_Canvas.md` |
| **¿Qué principios éticos guían nuestras decisiones?** | `Ethical_Framework.md` |
| **¿Cómo medimos nuestro impacto social y ambiental?** | `Impact_Metrics_Framework.md` |

### 1.1. Principios Transversales de la Categoría

1. **Impacto sobre Profit**: El bienestar animal y el impacto social preceden al lucro.
2. **Transparencia Radical**: Todas las métricas de impacto son verificables y públicas.
3. **Ética por Diseño**: Los principios éticos se integran desde el diseño, no como parche.
4. **Sostenibilidad Financiera**: Modelo de negocio que permite escalar el impacto sin depender de subsidios.
5. **Accountability**: Cada decisión ética tiene trazabilidad y responsabilidad asignada.
6. **Inclusión y Equidad**: Tecnología accesible para santuarios pequeños y grandes.
7. **Privacy-First**: Los datos de denunciantes, adoptantes y equinos están protegidos criptográficamente.
8. **Long-Term Thinking**: Decisiones que benefician a las próximas generaciones de equinos.

---

## 2. Documentos en esta Categoría

| # | Documento | Propósito | Estado | Versión |
|---|-----------|-----------|--------|---------|
| 1 | [`README.md`](./README.md) | Índice, mapa de relaciones y guía de lectura de la categoría | ✅ Completado | 1.0 |
| 2 | [`Business_Model_Canvas.md`](./Business_Model_Canvas.md) | Modelo de negocio B2B2C, unit economics, revenue streams, cost structure, value propositions | ✅ Completado | 1.0 |
| 3 | [`Ethical_Framework.md`](./Ethical_Framework.md) | Principios éticos para IA, datos, bienestar animal, transparencia, accountability | ✅ Completado | 1.0 |
| 4 | [`Impact_Metrics_Framework.md`](./Impact_Metrics_Framework.md) | SROI, métricas de impacto social y ambiental, KPIs de bienestar animal | ✅ Completado | 1.0 |

---

## 3. Mapa de Relaciones con Otras Categorías

### 3.1. Diagrama de Relaciones Inter-Categorías

```plantuml
@startuml F_Negocio_Etica_Relaciones
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Relaciones de F_Negocio_Etica con Otras Categorías — HAYATE (疾風)

package "📋 Categoría A: Fundacionales" {
    rectangle "Product Vision" as Vision
    rectangle "Stakeholder Map" as Stakeholders
}

package "🏗️ Categoría B: Arquitectura" {
    rectangle "System Architecture" as SysArch
    rectangle "Motores de Dominio" as Motores
    rectangle "AI Platform" as AI
}

package "🛡️ Categoría C: Seguridad" {
    rectangle "Security Threat Model" as Threat
    rectangle "Compliance Framework" as Compliance
    rectangle "Data Strategy" as Data
}

package "⚙️ Categoría D: Operaciones" {
    rectangle "FinOps Model" as FinOps
    rectangle "Integration Guide" as Integration
}

package "🎯 Categoría E: Calidad" {
    rectangle "Testing Strategy" as Testing
    rectangle "UX/UI Guidelines" as UX
}

package "💼 Categoría F: Negocio y Ética" {
    rectangle "Business Model Canvas" as BMC
    rectangle "Ethical Framework" as Ethics
    rectangle "Impact Metrics" as Impact
}

' Relaciones con A
Vision --> BMC : "Define propuesta\nde valor"
Stakeholders --> Ethics : "Define principios\néticos"

' Relaciones con B
SysArch --> BMC : "Habilita modelo\nde negocio"
Motores --> Impact : "Genera métricas\nde impacto"
AI --> Ethics : "Requiere gobernanza\nética de IA"

' Relaciones con C
Threat --> Ethics : "Amenazas éticas\n(privacidad, sesgo)"
Compliance --> Ethics : "Requisitos legales\ny regulatorios"
Data --> Ethics : "Gobernanza ética\nde datos"

' Relaciones con D
FinOps --> BMC : "Modelo de costos\ny revenue"
Integration --> BMC : "Habilita integraciones\nmonetizables"

' Relaciones con E
Testing --> Ethics : "Testing de fairness\ny bias"
UX --> Ethics : "UX ética y accesible"

' Relaciones internas de F
BMC --> Impact : "Define KPIs\nde negocio"
Ethics --> Impact : "Define métricas\néticas"
Impact --> BMC : "Valida impacto\nvs. revenue"

@enduml
```

### 3.2. Dependencias Críticas

| Documento F_Negocio_Etica | Depende de | Alimentado por |
|---------------------------|------------|----------------|
| **Business_Model_Canvas** | Product Vision (A), FinOps (D) | Todos los motores (B), Stakeholders (A) |
| **Ethical_Framework** | Compliance Framework (C), AI Platform (B) | Threat Model (C), Data Strategy (C) |
| **Impact_Metrics_Framework** | Business Model Canvas (F), KPIs de motores (B) | OMOTE (B), KIZUSHI (B), todos los motores |

---

## 4. Principios de Negocio y Ética

### 4.1. Los 10 Principios de Negocio y Ética

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **NE1** | **Bienestar Animal Primero** | Toda decisión de negocio prioriza el bienestar de los equinos | KPIs de bienestar > KPIs financieros |
| **NE2** | **Transparencia Verificable** | Métricas de impacto verificables criptográficamente | ZKP + KIZUSHI WORM |
| **NE3** | **Ética en IA** | IA responsable, explicables, sin sesgos | AI Ethics Board, fairness audits |
| **NE4** | **Privacidad por Diseño** | Protección de datos desde la arquitectura | PQC, ZKP, Confidential Computing |
| **NE5** | **Inclusión Digital** | Tecnología accesible para santuarios pequeños | Freemium model, offline-first |
| **NE6** | **Sostenibilidad Financiera** | Modelo de negocio que escala sin subsidios | B2B2C, API Economy, Marketplace |
| **NE7** | **Accountability** | Responsabilidad clara en cada decisión | Audit trails, post-mortems |
| **NE8** | **Long-Term Value** | Decisiones que benefician a futuras generaciones | Validez legal 20+ años, PQC |
| **NE9** | **Stakeholder Capitalism** | Valor para todos los stakeholders, no solo shareholders | SROI, B-Corp certification |
| **NE10** | **Continuous Improvement** | Mejora continua basada en datos y feedback | Métricas de impacto, user research |

### 4.2. Comparación: Negocio Tradicional vs. HAYATE

| Aspecto | Negocio Tradicional | Negocio HAYATE |
|---------|---------------------|----------------|
| **Métrica principal** | Revenue, profit | SROI, bienestar animal |
| **Stakeholders** | Shareholders primero | Equinos, santuarios, sociedad |
| **Transparencia** | Reportes anuales | Dashboard en tiempo real con ZKP |
| **Ética de IA** | Compliance reactivo | Ética por diseño, AI Ethics Board |
| **Privacidad** | Legal minimum | Privacy-first, PQC, ZKP |
| **Impacto social** | CSR como marketing | Core business model |
| **Sostenibilidad** | Greenwashing | B-Corp, carbono neutral |
| **Inclusión** | Enterprise-first | Freemium, offline-first |
| **Largo plazo** | Quarterly results | 20+ años de validez legal |
| **Accountability** | Blame culture | Blameless post-mortems |

---

## 5. Orden de Lectura Recomendado

### 5.1. Para CEOs y Founders

1. **`Business_Model_Canvas.md`** (45 min) — Modelo de negocio, unit economics, revenue streams
2. **`Ethical_Framework.md`** (30 min) — Principios éticos, gobernanza de IA, accountability
3. **`Impact_Metrics_Framework.md`** (30 min) — SROI, métricas de impacto, KPIs

### 5.2. Para CFOs y Inversores

1. **`Business_Model_Canvas.md`** (completo, 60 min) — Unit economics, proyecciones financieras
2. **`Impact_Metrics_Framework.md`** (Secciones 3, 4) — SROI, métricas financieras de impacto
3. **`Ethical_Framework.md`** (Sección 5) — Riesgos éticos y mitigaciones

### 5.3. Para Chief Ethics Officers y DPOs

1. **`Ethical_Framework.md`** (completo, 60 min) — Principios éticos, gobernanza, compliance
2. **`Impact_Metrics_Framework.md`** (Sección 5) — Métricas éticas y de privacidad
3. **`Business_Model_Canvas.md`** (Sección 6) — Ética en modelo de negocio

### 5.4. Para Product Managers y Designers

1. **`Business_Model_Canvas.md`** (Secciones 2, 3) — Value propositions, customer segments
2. **`Ethical_Framework.md`** (Secciones 3, 4) — Ética en UX y diseño de IA
3. **`Impact_Metrics_Framework.md`** (Sección 2) — Métricas de producto e impacto

### 5.5. Para Desarrolladores y Arquitectos

1. **`Ethical_Framework.md`** (Secciones 4, 6) — Ética en IA y datos
2. **`Business_Model_Canvas.md`** (Sección 7) — Implicaciones técnicas del modelo de negocio
3. **`Impact_Metrics_Framework.md`** (Sección 6) — Métricas técnicas de impacto

---

## 6. Criterios de Calidad Cumplidos

| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| **Exhaustividad** | ✅ | 3 documentos maestros cubren negocio, ética e impacto |
| **Consistencia** | ✅ | Mismos principios (bienestar animal, transparencia, ética) aplicados transversalmente |
| **Trazabilidad** | ✅ | Cada principio ético mapeado a controles técnicos y métricas |
| **Tecnologías de vanguardia** | ✅ | ZKP para transparencia, PQC para validez legal, AI Ethics para IA responsable |
| **Multi-stakeholder** | ✅ | Considera equinos, santuarios, adoptantes, donantes, sociedad, inversores |
| **Auditabilidad** | ✅ | Métricas de impacto verificables criptográficamente |
| **Sostenibilidad** | ✅ | Modelo B2B2C con freemium para santuarios pequeños |
| **Diagramas ejecutables** | ✅ | 100% de diagramas en PlantUML (versionables en Git) |
| **ADRs documentados** | ✅ | 7 ADRs por documento = 21 ADRs de negocio y ética |

---

## 7. Proceso de Actualización

### 7.1. Frecuencia de Revisión

| Tipo de Revisión | Frecuencia | Responsable | Alcance |
|------------------|------------|-------------|---------|
| **Revisión de modelo de negocio** | Trimestral | CEO + CFO | Unit economics, revenue streams, pricing |
| **Revisión de principios éticos** | Anual | Chief Ethics Officer + Board | Principios, gobernanza, AI ethics |
| **Revisión de métricas de impacto** | Semestral | Impact Manager + Product | KPIs, SROI, métricas de bienestar |
| **Revisión excepcional** | Según evento | Responsable | Cambio regulatorio, incidente ético, pivot de negocio |

### 7.2. Triggers de Actualización Inmediata

1. **Incidente ético** (ej: sesgo de IA detectado, brecha de privacidad)
2. **Cambio regulatorio** (ej: nueva ley de bienestar animal, AI Act updates)
3. **Pivot de modelo de negocio** (ej: nuevo revenue stream, cambio de pricing)
4. **Feedback de stakeholders** (ej: quejas de santuarios, preocupaciones de donantes)
5. **Crisis reputacional** (ej: cobertura negativa en medios, campaña de activistas)
6. **Nueva tecnología** (ej: avances en PQC, nuevas capacidades de IA)

### 7.3. Control de Versiones

| Versión | Fecha | Autor | Cambios |
|---------|-------|-------|---------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de 3 documentos maestros con modelo de negocio, marco ético y métricas de impacto |

---

## 8. Métricas de Calidad de la Categoría

| Métrica | Meta v1.0 | Actual v1.0 |
|---------|-----------|-------------|
| **Documentos maestros** | 3 | 3 ✅ |
| **README de categoría** | 1 | 1 ✅ |
| **Principios de negocio y ética** | 10 | 10 ✅ |
| **KPIs de impacto definidos** | 20+ | 20+ ✅ |
| **ADRs de negocio y ética** | 21 | 21 ✅ |
| **Cobertura de stakeholders** | 100% | 100% ✅ |
| **Métricas verificables criptográficamente** | 100% | 100% ✅ |
| **Principios éticos mapeados a controles técnicos** | 100% | 100% ✅ |

---

## 9. Próxima Categoría: G_Gobierno_Documental

Una vez completada la categoría **F_Negocio_Etica**, el siguiente paso en el roadmap de documentación es la categoría **G_Gobierno_Documental**, que ya está completada y define:

- **Estándares de documentación y templates** (`01_Documentation_Standards_and_Templates.md`)
- **Convenciones de nombres e IDs** (`02_Naming_and_ID_Conventions.md`)
- **Registro canónico de motores** (`03_Motor_Registry.md`)
- **Registro maestro de UCs** (`04_Master_UC_Registry.md`)
- **Mapa de dependencias cross-EPIC** (`05_Cross_EPIC_Dependency_Map.md`)
- **Matriz de trazabilidad maestra** (`06_Master_Traceability_Matrix.md`)
- **Definition of Done de documentación** (`07_Documentation_Definition_of_Done.md`)
- **Roadmap MVP y plan de releases** (`08_MVP_Roadmap_and_Release_Plan.md`)
- **README** — Índice y guía de lectura

---

## 10. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del README de categoría F_Negocio_Etica, consolidando los 3 documentos maestros (Business Model Canvas, Ethical Framework, Impact Metrics) y estableciendo los 10 principios de negocio y ética. |

---

## 📎 Anexos

- **Anexo A:** Visión del producto (`00_Global/A_Fundacionales/Product_Vision.md`)
- **Anexo B:** Mapa de stakeholders (`00_Global/A_Fundacionales/Stakeholder_Map.md`)
- **Anexo C:** Estrategia de datos (`00_Global/C_Seguridad_Datos/Data_Strategy.md`)
- **Anexo D:** Framework de compliance (`00_Global/C_Seguridad_Datos/Compliance_Framework.md`)
- **Anexo E:** Modelo FinOps (`00_Global/D_Operaciones/FinOps_and_Cloud_Cost_Model.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`) — **por crear**
- **Anexo G:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`) — **por crear**

---

<div align="center">
<i>疾風 — "Viento veloz" — Negocio sostenible y ética como pilares de HAYATE</i>
</div>

<div align="center">
<i>Categoría perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>