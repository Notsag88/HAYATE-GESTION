# Stakeholder Map — Mapa de Actores Interesados HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Fundacional Transversal — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CEO, CTO, CFO, board, inversores, organismos reguladores y auditores de compliance  
> **Alcance:** Global (multi-jurisdicción, multi-cultura, multi-tecnología, multi-stakeholder)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Análisis](#2-metodología-de-análisis)
- [3. Categorización de Stakeholders](#3-categorización-de-stakeholders)
- [4. Matriz Power/Interest](#4-matriz-powerinterest)
- [5. Análisis Profundo por Stakeholder](#5-análisis-profundo-por-stakeholder)
- [6. Modelo de Salience (Poder/Legitimidad/Urgencia)](#6-modelo-de-salience-poderlegitimidadurgencia)
- [7. Mapa de Relaciones entre Stakeholders](#7-mapa-de-relaciones-entre-stakeholders)
- [8. Estrategias de Engagement](#8-estrategias-de-engagement)
- [9. Consideraciones Globales y Culturales](#9-consideraciones-globales-y-culturales)
- [10. Riesgos Asociados a Stakeholders](#10-riesgos-asociados-a-stakeholders)
- [11. Métricas de Gestión de Stakeholders](#11-métricas-de-gestión-de-stakeholders)
- [12. Referencias Cruzadas con EPICs](#12-referencias-cruzadas-con-epics)
- [13. Proceso de Actualización](#13-proceso-de-actualización)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

El **Stakeholder Map** es el documento que identifica, analiza y prioriza a **todas las personas, organizaciones, instituciones y sistemas** que tienen interés, influencia o son afectados por el proyecto HAYATE. Es una herramienta estratégica fundamental para:

- **Diseño de producto**: entender necesidades reales de cada actor
- **Gestión de riesgos**: anticipar resistencias y conflictos
- **Comunicación**: adaptar mensajes y canales por audiencia
- **Compliance**: cumplir obligaciones regulatorias y éticas
- **Sostenibilidad financiera**: alinear modelo de negocio con expectativas
- **Estrategia de plataforma**: diseñar network effects y ecosystem strategy

### 1.2. ¿Por qué es crítico en HAYATE?

HAYATE opera en un **ecosistema extremadamente complejo** donde convergen:

- **Seres vivos** (equinos) con necesidades biológicas y éticas
- **Seres humanos** con dimensiones emocionales, legales y financieras
- **Organizaciones** con estructuras de poder y procesos burocráticos
- **Autoridades** con marcos regulatorios vinculantes
- **Sistemas de IA** con implicaciones éticas y de fairness
- **Infraestructura criptográfica** con requisitos de validez a 20+ años
- **Comunidades** con valores culturales y expectativas sociales

Un error en la gestión de stakeholders puede derivar en:
- **Fracaso de adopción** (adoptantes insatisfechos, equinos retornados)
- **Sanciones regulatorias** (incumplimiento SENASA, GDPR, AI Act)
- **Crisis reputacional** (denuncias públicas, campañas negativas)
- **Fallo financiero** (donantes que retiran apoyo, santuarios que cancelan suscripción)
- **Riesgo legal** (demandas por negligencia, mal uso de datos, sesgo de IA)
- **Ruptura criptográfica** (documentos legales invalidados)

### 1.3. Evolución de la Versión 2.0

La versión 2.0 incorpora **8 nuevos stakeholders críticos** identificados en el análisis estratégico de Product_Vision v1.2:

| Stakeholder | Categoría | Justificación |
|-------------|-----------|---------------|
| **Aseguradoras ecuestres** | Primario (B2B) | Nuevo segmento de ingresos (API de underwriting, fraud detection) |
| **Proveedores de servicios** (vets, transporte, herreros) | Táctico | Marketplace de servicios (20% de ingresos Año 5) |
| **Investigadores de IA/ML** | Operativo | Consumen datos anonimizados para entrenar modelos |
| **Autoridades de IA** (AI Act UE) | Estratégico | Regulación de IA responsable |
| **Partners de Confidential Computing** (AWS Nitro, Intel) | Táctico | Infraestructura para datos ultra-sensibles |
| **Autoridades de certificación PQC** (NIST, ENISA) | Estratégico | Validación de algoritmos post-cuánticos |
| **Comunidad open source** | Operativo | Open core strategy |
| **Family offices de impacto** | Estratégico | Inversores ESG/B-Corp |

### 1.4. Principios de este Documento

1. **Exhaustividad**: Ningún actor relevante queda fuera del análisis.
2. **Dinamismo**: Los stakeholders evolucionan; el documento se actualiza trimestralmente.
3. **Contextualización global**: Considera diferencias culturales, regulatorias y tecnológicas.
4. **Acción**: Cada análisis deriva en estrategias de engagement concretas.
5. **Trazabilidad**: Cada stakeholder se vincula a EPICs, UCs y requisitos específicos.
6. **Cuantificación**: Métricas de poder, interés, legitimidad y urgencia.

---

## 2. Metodología de Análisis

### 2.1. Marcos Teóricos Utilizados

| Marco | Autor | Aplicación en HAYATE |
|-------|-------|---------------------|
| **Power/Interest Grid** | Mendelow (1991) | Priorización de stakeholders por poder e interés |
| **Salience Model** | Mitchell, Agle & Wood (1997) | Análisis de poder, legitimidad y urgencia |
| **Stakeholder Theory** | Freeman (1984) | Visión ética y estratégica de relaciones |
| **Materiality Assessment** | GRI Standards | Identificación de temas materiales para reportes de sostenibilidad |
| **RACI Matrix** | Project Management Institute | Clarificación de roles en procesos críticos |
| **Network Effects Analysis** | Parker, Van Alstyne (2016) | Diseño de efectos de red en plataforma |
| **Moat Analysis** | Buffett, Morningstar | Identificación de ventajas competitivas sostenibles |

### 2.2. Criterios de Inclusión

Un actor se considera **stakeholder de HAYATE** si cumple **al menos uno** de estos criterios:

1. **Afectado directa o indirectamente** por las operaciones de HAYATE
2. **Puede afectar** el éxito o fracaso del proyecto
3. **Tiene interés legítimo** en los resultados del proyecto
4. **Posee recursos críticos** (financieros, regulatorios, técnicos, datos)
5. **Tiene relación contractual** con HAYATE (clientes, proveedores, partners)
6. **Está sujeto a obligaciones regulatorias** vinculadas al dominio equino
7. **Contribuye al entrenamiento de modelos de IA** (datos, validación)
8. **Valida algoritmos criptográficos** (PQC, estándares)

### 2.3. Niveles de Análisis

| Nivel | Descripción | Profundidad |
|-------|-------------|-------------|
| **🔴 Estratégico** | Stakeholders que pueden determinar el éxito/fracaso del proyecto | Análisis exhaustivo con plan de engagement dedicado |
| **🟡 Táctico** | Stakeholders que afectan operaciones específicas | Análisis detallado con estrategias por categoría |
| **🟢 Operativo** | Stakeholders con interacción transaccional | Análisis estándar con protocolos de atención |
| **🔵 Ecosistémico** | Stakeholders que habilitan network effects | Análisis de plataforma y efectos de red |

---

## 3. Categorización de Stakeholders

### 3.1. Categorías Principales

```plantuml
@startuml Categorias_Stakeholders_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Categorización de Stakeholders — HAYATE (疾風) v2.0

package "🔴 Stakeholders Estratégicos" {
    rectangle "Santuarios y Refugios\n(Cliente Pagador B2B)" as Santuarios
    rectangle "Autoridades Sanitarias\n(SENASA, USDA, EFSA)" as Autoridades
    rectangle "Inversores y Accionistas\n(VC, Impact, Family Offices)" as Inversores
    rectangle "Organismos de Bienestar Animal\n(RSPCA, ASPCA, etc.)" as Bienestar
    rectangle "Autoridades de IA\n(AI Act UE)" as AutoridadesIA
    rectangle "Autoridades PQC\n(NIST, ENISA)" as AutoridadesPQC
}

package "🟡 Stakeholders Tácticos" {
    rectangle "Adoptantes y Padrinos" as Adoptantes
    rectangle "Donantes Recurrentes" as Donantes
    rectangle "Veterinarios y Etólogos" as Veterinarios
    rectangle "Poder Judicial y Fiscales" as Judicial
    rectangle "Federaciones Ecuestres (FEI)" as FEI
    rectangle "Stud Books Nacionales" as StudBooks
    rectangle "Aseguradoras Ecuestres" as Aseguradoras
    rectangle "Proveedores de Servicios\n(Vets, Transporte, Herreros)" as Proveedores
    rectangle "Partners Tecnológicos\n(AWS, Intel, Pasarelas)" as PartnersTech
    rectangle "Proveedores Críticos\n(ERP, IoT, Cloud)" as ProveedoresCriticos
}

package "🟢 Stakeholders Operativos" {
    rectangle "Voluntarios y Staff" as Voluntarios
    rectangle "Comunidad de Usuarios" as Comunidad
    rectangle "Medios de Comunicación" as Medios
    rectangle "Universidades e Investigación" as Universidades
    rectangle "Investigadores de IA/ML" as InvestigadoresIA
    rectangle "Comunidad Open Source" as OpenSource
    rectangle "Competidores Indirectos" as Competidores
    rectangle "Sociedad en General" as Sociedad
}

Santuarios --> Autoridades : "Reportes obligatorios"
Santuarios --> Adoptantes : "Proceso de adopción"
Santuarios --> Donantes : "Transparencia financiera"
Santuarios --> Veterinarios : "Servicios clínicos"
Santuarios --> Aseguradoras : "Pólizas y claims"
Santuarios --> Proveedores : "Marketplace de servicios"
Autoridades --> Judicial : "Denuncias y peritajes"
FEI --> StudBooks : "Registros genealógicos"
Veterinarios --> Autoridades : "Notificaciones sanitarias"
Veterinarios --> InvestigadoresIA : "Datos anonimizados"
Adoptantes --> Sociedad : "Tenencia responsable"
Bienestar --> Autoridades : "Incidencia regulatoria"
Bienestar --> AutoridadesIA : "Ética de IA"
Inversores --> Santuarios : "Financiamiento"
Inversores --> AutoridadesPQC : "Compliance criptográfico"
AutoridadesIA --> Veterinarios : "Regulación de IA clínica"
AutoridadesPQC --> PartnersTech : "Validación de algoritmos"
PartnersTech --> Santuarios : "Infraestructura cloud"
Proveedores --> Santuarios : "Servicios verificados"
InvestigadoresIA --> Universidades : "Publicaciones científicas"
OpenSource --> Comunidad : "Contribuciones"

@enduml
```

### 3.2. Taxonomía Detallada

| Categoría | Subcategoría | Cantidad Estimada (Año 1) | Cantidad Estimada (Año 5) | Modelo de Relación |
|-----------|--------------|---------------------------|---------------------------|-------------------|
| **Clientes B2B** | Santuarios, Refugios, Haras, Clínicas | 50 organizaciones | 2,000 organizaciones | Suscripción SaaS |
| **Clientes B2B (Aseguradoras)** | Compañías de seguros ecuestres | 5 compañías | 50 compañías | API monetization |
| **Usuarios B2C** | Adoptantes, Padrinos, Donantes | 130,000+ personas | 1,000,000+ personas | Gratuito con valor agregado |
| **Autoridades Sanitarias** | SENASA, USDA, EFSA | 10 organismos | 50 organismos | Compliance obligatorio |
| **Autoridades de IA** | AI Act UE, FTC | 5 organismos | 20 organismos | Regulación de IA |
| **Autoridades PQC** | NIST, ENISA, ANSSI | 3 organismos | 10 organismos | Validación criptográfica |
| **Reguladores** | Poder Judicial, Fiscales | 500+ juzgados | 5,000+ juzgados | Colaboración legal |
| **Partners Tecnológicos** | AWS, Intel, Google Cloud | 5 proveedores | 15 proveedores | Contratos enterprise |
| **Partners de Servicios** | Pasarelas, ERP, IoT | 15 proveedores | 50 proveedores | Contratos comerciales |
| **Partners Estratégicos** | FEI, Stud Books, ONGs | 20 organizaciones | 100 organizaciones | Convenios de colaboración |
| **Proveedores de Marketplace** | Vets, transporte, herreros | 100 proveedores | 1,000 proveedores | Comisión por transacción |
| **Comunidad** | Voluntarios, Embajadores | 20,000+ personas | 200,000+ personas | Programa de engagement |
| **Investigadores** | Universidades, centros de IA | 50 instituciones | 500 instituciones | Data licensing |
| **Inversores** | VC, Ángeles, Family Offices, Subsidios | 5-10 entidades | 20-30 entidades | Gobierno corporativo |
| **Comunidad Open Source** | Contribuidores externos | 100 desarrolladores | 1,000 desarrolladores | Open core strategy |

---

## 4. Matriz Power/Interest

### 4.1. Visualización de la Matriz

```plantuml
@startuml Matriz_Power_Interest_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz Power/Interest — Stakeholders HAYATE v2.0

' Ejes (representados como etiquetas válidas en PlantUML)
rectangle "▲\nPoder\n(Alto ↑ / Bajo ↓)" as EjeY #F5F5F5
rectangle "Interés (Bajo ← / Alto →) ▶" as EjeX #F5F5F5

' Cuadrantes y posicionamiento de stakeholders
rectangle "MANTENER SATISFECHOS\n(Prioridad — Alto Poder / Bajo Interés)" as Cuadrante3 #C8E6C9 {
    circle "FEI" as FEI #F57C00
    circle "Stud Books" as StudBooks #F57C00
    circle "Organismos Bienestar" as Bienestar #F57C00
    circle "Veterinarios Clave" as VetClave #F57C00
    circle "Aseguradoras" as Aseguradoras #F57C00
    circle "Partners Tech (AWS)" as PartnersTech #F57C00
}

rectangle "GESTIONAR ACTIVAMENTE\n(Clave — Alto Poder / Alto Interés)" as Cuadrante2 #FFCDD2 {
    circle "SENASA" as SENASA #D32F2F
    circle "Inversores" as Inversores #D32F2F
    circle "Santuarios (Cliente)" as Santuarios #D32F2F
    circle "Poder Judicial" as Judicial #D32F2F
    circle "Autoridades IA" as AutoridadesIA #D32F2F
    circle "Autoridades PQC" as AutoridadesPQC #D32F2F
}

rectangle "MONITOREAR MÍNIMO\n(Bajo impacto — Bajo Poder / Bajo Interés)" as Cuadrante4 #E1BEE7 {
    circle "Comunidad General" as Comunidad #7B1FA2
    circle "Universidades" as Universidades #7B1FA2
    circle "Competidores" as Competidores #7B1FA2
    circle "Sociedad" as Sociedad #7B1FA2
    circle "Open Source" as OpenSource #7B1FA2
    circle "Investigadores IA" as InvestigadoresIA #7B1FA2
}

rectangle "MANTENER INFORMADOS\n(Monitorear — Bajo Poder / Alto Interés)" as Cuadrante1 #FFF9C4 {
    circle "Adoptantes" as Adoptantes #1976D2
    circle "Donantes Recurrentes" as Donantes #1976D2
    circle "Voluntarios" as Voluntarios #1976D2
    circle "Medios" as Medios #1976D2
    circle "Proveedores Servicios" as Proveedores #1976D2
}

' Disposición en matriz 2x2
Cuadrante3 -[hidden]right-> Cuadrante2
Cuadrante4 -[hidden]right-> Cuadrante1
Cuadrante3 -[hidden]down-> Cuadrante4
Cuadrante2 -[hidden]down-> Cuadrante1

EjeY -[hidden]right-> Cuadrante3
Cuadrante4 -[hidden]down-> EjeX

@enduml
```

### 4.2. Clasificación por Cuadrante

| Cuadrante | Estrategia | Stakeholders |
|-----------|------------|--------------|
| **Alto Poder / Alto Interés** | **Gestionar Activamente** (relación cercana, comunicación frecuente, involucramiento en decisiones) | SENASA, Inversores, Santuarios (cliente pagador), Poder Judicial, Autoridades de IA, Autoridades PQC |
| **Alto Poder / Bajo Interés** | **Mantener Satisfechos** (cumplir expectativas, evitar sorpresas, reportes periódicos) | FEI, Stud Books, Organismos de Bienestar Animal, Veterinarios clave, Aseguradoras, Partners Tecnológicos |
| **Bajo Poder / Alto Interés** | **Mantener Informados** (comunicación constante, canales de feedback, transparencia) | Adoptantes, Donantes recurrentes, Voluntarios, Medios de comunicación, Proveedores de servicios |
| **Bajo Poder / Bajo Interés** | **Monitorear Mínimo** (observación pasiva, respuesta reactiva) | Comunidad general, Universidades, Competidores, Sociedad, Open Source, Investigadores de IA |

---

## 5. Análisis Profundo por Stakeholder

### 5.1. Stakeholders Estratégicos (Alto Poder / Alto Interés)

#### 5.1.1. Santuarios y Refugios (Cliente Pagador B2B)

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Organizaciones que albergan equinos rescatados y pagan suscripción SaaS |
| **Tamaño estimado** | 50 organizaciones (Año 1), 2,000 (Año 5) |
| **Poder** | 🔴 Alto — Deciden la compra, renovación y expansión del contrato |
| **Interés** | 🔴 Alto — Su operación diaria depende de HAYATE |
| **Legitimidad** | 🔴 Alta — Relación contractual formal |
| **Urgencia** | 🔴 Alta — Necesidades operativas inmediatas |
| **Expectativas clave** | Reducción de carga administrativa, trazabilidad legal, aumento de adopciones, transparencia para donantes, IA predictiva para salud |
| **Riesgos** | Churn por mala UX, resistencia al cambio, expectativas no alineadas |
| **Estrategia** | Customer Success dedicado, onboarding guiado, QBRs trimestrales, roadmap co-creado |
| **EPICs relacionados** | Todos (especialmente 01, 03, 04, 06, 07, 09, 13) |
| **KPIs de satisfacción** | NPS > 50, Churn < 3% mensual, Time-to-Value < 90 días, LTV/CAC > 12x |

#### 5.1.2. Autoridades Sanitarias (SENASA, USDA, EFSA)

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Organismos gubernamentales de sanidad animal |
| **Poder** | 🔴 Alto — Pueden clausurar operaciones, imponer multas, exigir cambios |
| **Interés** | 🟡 Medio-Alto — Les interesa el cumplimiento, no la operación diaria |
| **Legitimidad** | 🔴 Alta — Mandato legal |
| **Urgencia** | 🟡 Variable — Alta en crisis sanitarias |
| **Expectativas clave** | Reportes automáticos, trazabilidad de traslados, notificación de enfermedades de denuncia, interoperabilidad FHIR |
| **Riesgos** | Cambios regulatorios, inspecciones sorpresa, sanciones por incumplimiento |
| **Estrategia** | Integración API oficial, reportes pre-formatados, canal de comunicación dedicado, compliance proactivo |
| **EPICs relacionados** | 01, 03, 07, 08, 11, 14 |
| **KPIs de compliance** | 100% de reportes en tiempo y forma, 0 sanciones, tiempo de respuesta < 24h |

#### 5.1.3. Inversores y Accionistas

| Atributo | Detalle |
|----------|---------|
| **Descripción** | VC, business angels, family offices de impacto, subsidios gubernamentales |
| **Poder** | 🔴 Alto — Controlan financiamiento y dirección estratégica |
| **Interés** | 🔴 Alto — Retorno financiero + impacto social medible (SROI) |
| **Legitimidad** | 🔴 Alta — Propiedad o contrato de inversión |
| **Urgencia** | 🟡 Medio — Ciclos de reporting trimestrales |
| **Expectativas clave** | Crecimiento de MRR, métricas de impacto social, roadmap claro, gobierno corporativo, ESG/B-Corp, moats sostenibles |
| **Riesgos** | Cambio de estrategia, presión por rentabilidad vs. impacto, dilución |
| **Estrategia** | Board meetings trimestrales, dashboards en tiempo real, transparencia radical, SROI auditado |
| **EPICs relacionados** | 00, 13 (métricas de impacto) |
| **KPIs de satisfacción** | Cumplimiento de milestones, IRR objetivo, SROI > 8:1, certificación B-Corp |

#### 5.1.4. Poder Judicial y Fiscales

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Jueces, fiscales, peritos que intervienen en casos de maltrato animal |
| **Poder** | 🔴 Alto — Pueden ordenar decomisos, inhabilitaciones, sanciones penales |
| **Interés** | 🟡 Medio — Solo en casos activos |
| **Legitimidad** | 🔴 Alta — Mandato constitucional |
| **Urgencia** | 🔴 Alta en casos activos |
| **Expectativas clave** | Evidencia inmutable con PQC, cadena de custodia, peritajes veterinarios, expedientes completos, ZKP para denunciantes |
| **Riesgos** | Rechazo de evidencia digital, solicitudes de información urgentes, litigios prolongados |
| **Estrategia** | Módulo legal robusto (HOUSHI), formación a funcionarios, canal de respuesta rápida, firmas híbridas PQC |
| **EPICs relacionados** | 03, 07, 08, 11, 12 |
| **KPIs de satisfacción** | 100% de evidencias admitidas, tiempo de respuesta < 24h, validez legal 20+ años |

#### 5.1.5. Autoridades de IA (AI Act UE)

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Organismos que regulan el uso de inteligencia artificial (UE, FTC, etc.) |
| **Poder** | 🔴 Alto — Pueden prohibir modelos de IA, imponer multas, exigir auditorías |
| **Interés** | 🟡 Medio — Les interesa el compliance, no la operación diaria |
| **Legitimidad** | 🔴 Alta — Mandato legal (AI Act 2024) |
| **Urgencia** | 🟡 Medio — Plazos de compliance 2025-2026 |
| **Expectativas clave** | Explicabilidad de IA, fairness, supervisión humana, registro de modelos de alto riesgo |
| **Riesgos** | Sanciones por sesgo de IA, prohibición de modelos, multas hasta 7% de revenue global |
| **Estrategia** | IA responsable desde día 1, auditorías trimestrales de fairness, documentación de explicabilidad |
| **EPICs relacionados** | 06, 07, 12 |
| **KPIs de compliance** | 100% de modelos auditados, <5% disparate impact, 0 sanciones |

#### 5.1.6. Autoridades de Certificación PQC (NIST, ENISA)

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Organismos que validan algoritmos criptográficos post-cuánticos |
| **Poder** | 🔴 Alto — Definen estándares que HAYATE debe cumplir |
| **Interés** | 🟡 Medio — Les interesa la adopción de estándares PQC |
| **Legitimidad** | 🔴 Alta — Autoridad técnica internacional |
| **Urgencia** | 🟡 Medio — Migración 2025-2030 |
| **Expectativas clave** | Implementación de FIPS 203, 204, 205, agile cryptography, LTV |
| **Riesgos** | Algoritmos no certificados, ruptura criptográfica, invalidación de documentos |
| **Estrategia** | Hybrid signatures desde día 1, agile crypto module, auditorías anuales |
| **EPICs relacionados** | 01, 08, 12 |
| **KPIs de compliance** | 100% de documentos con firma híbrida PQC, tiempo de rotación < 30 días |

### 5.2. Stakeholders Tácticos (Alto Poder / Bajo Interés o Viceversa)

#### 5.2.1. Adoptantes y Padrinos

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Personas que adoptan o apadrinan equinos rescatados |
| **Tamaño estimado** | 50,000+ (Año 1), 500,000+ (Año 5) |
| **Poder** | 🟡 Medio — Individualmente bajo, colectivamente alto (reputación) |
| **Interés** | 🔴 Alto — Conexión emocional con el equino |
| **Legitimidad** | 🔴 Alta — Relación contractual (adopción) o moral (padrinazgo) |
| **Urgencia** | 🟡 Medio — Necesidades de información y soporte |
| **Expectativas clave** | Transparencia, seguimiento post-adopción, canal de comunicación directo, certificado VC, smart contract |
| **Riesgos** | Reincidencia (retorno del equino), denuncias públicas, abandono post-adopción |
| **Estrategia** | Portal de autoservicio, seguimiento estructurado, comunidad de adoptantes, VCs verificables |
| **EPICs relacionados** | 04, 05, 06, 13 |
| **KPIs de satisfacción** | Tasa de reincidencia < 5%, NPS > 60, engagement en portal |

#### 5.2.2. Donantes Recurrentes

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Personas que aportan financieramente de forma periódica |
| **Tamaño estimado** | 100,000+ (Año 1), 1,000,000+ (Año 5) |
| **Poder** | 🟡 Medio — Colectivamente sostienen la operación |
| **Interés** | 🔴 Alto — Quieren ver impacto de su aporte |
| **Legitimidad** | 🔴 Alta — Relación financiera y moral |
| **Urgencia** | 🟡 Medio — Expectativas de reporting |
| **Expectativas clave** | Transparencia con ZKP, impacto medible, certificados fiscales, SROI |
| **Riesgos** | Cancelación de suscripción, donaciones fraudulentas, crisis de confianza |
| **Estrategia** | Dashboard de transparencia, tiering con beneficios, comunicación personalizada, ZKP |
| **EPICs relacionados** | 13 (OMOTE) |
| **KPIs de satisfacción** | Tasa de retención > 85%, LTV creciente, NPS > 50 |

#### 5.2.3. Veterinarios y Etólogos

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Profesionales que brindan servicios clínicos y conductuales |
| **Poder** | 🟡 Medio-Alto — Validación clínica y científica |
| **Interés** | 🔴 Alto — Herramientas para su práctica profesional |
| **Legitimidad** | 🔴 Alta — Matriculación profesional |
| **Urgencia** | 🔴 Alta en emergencias clínicas |
| **Expectativas clave** | Historial clínico completo con FHIR, IA asistida, integración con laboratorios, prescripción digital |
| **Riesgos** | Resistencia a adopción tecnológica, errores clínicos por mala UX, responsabilidad legal |
| **Estrategia** | UX clínica optimizada, formación continua, soporte técnico prioritario, IA explicativa |
| **EPICs relacionados** | 04, 07, 10 |
| **KPIs de satisfacción** | Adopción de módulos clínicos > 80%, tiempo de registro < 5 min/consulta |

#### 5.2.4. Federaciones Ecuestres (FEI) y Stud Books

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Organismos que regulan competiciones y registros genealógicos |
| **Poder** | 🟡 Alto — Validación oficial de competiciones y genealogía |
| **Interés** | 🟡 Medio — Les interesa la integridad del deporte y la raza |
| **Legitimidad** | 🔴 Alta — Autoridad internacional/nacional |
| **Urgencia** | 🟢 Bajo-Medio — Ciclos de competición y registro |
| **Expectativas clave** | Verificación de identidad con DIDs, antidoping, genealogía certificada, integridad competitiva |
| **Riesgos** | Rechazo de registros digitales, cambios de estándares, sanciones |
| **Estrategia** | Integración API oficial, cumplimiento de estándares internacionales, VCs |
| **EPICs relacionados** | 01, 02, 07, 14 |
| **KPIs de satisfacción** | 100% de registros aceptados, 0 rechazos por formato |

#### 5.2.5. Aseguradoras Ecuestres

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Compañías de seguros que ofrecen pólizas para equinos |
| **Poder** | 🟡 Alto — Acceso a datos para underwriting y claims |
| **Interés** | 🔴 Alto — Reducción de fraude, pricing preciso |
| **Legitimidad** | 🔴 Alta — Relación contractual B2B |
| **Urgencia** | 🟡 Medio — Ciclos de póliza anual |
| **Expectativas clave** | API de underwriting con datos reales, fraud detection con IA, smart contracts para claims |
| **Riesgos** | Rechazo de datos digitales, disputas de claims |
| **Estrategia** | API monetization, datos anonimizados, IA de detección de fraude |
| **EPICs relacionados** | 01, 07, 08, 13, 14 |
| **KPIs de satisfacción** | Reducción de fraude > 30%, tiempo de claim < 48h |

#### 5.2.6. Partners Tecnológicos (AWS, Intel, Google Cloud)

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Proveedores de infraestructura cloud y confidential computing |
| **Poder** | 🟡 Alto — Infraestructura crítica para operación |
| **Interés** | 🟡 Medio — Revenue de HAYATE |
| **Legitimidad** | 🔴 Alta — Contratos enterprise |
| **Urgencia** | 🟢 Bajo — SLAs contractuales |
| **Expectativas clave** | Consumo creciente, casos de éxito, referencias |
| **Riesgos** | Vendor lock-in, cambios de pricing, outages |
| **Estrategia** | Multi-cloud strategy, contratos a largo plazo, casos de éxito conjuntos |
| **EPICs relacionados** | 00, 07, 11, 15 |
| **KPIs de satisfacción** | 99.9% uptime, costos optimizados, soporte enterprise |

### 5.3. Stakeholders Operativos (Bajo Poder / Alto Interés)

#### 5.3.1. Voluntarios y Staff

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Personas que trabajan en santuarios (remuneradas o no) |
| **Tamaño estimado** | 20,000+ (Año 1), 200,000+ (Año 5) |
| **Poder** | 🟢 Bajo individualmente, 🟡 Medio colectivamente |
| **Interés** | 🔴 Alto — Dedicación emocional y operativa |
| **Legitimidad** | 🔴 Alta — Relación laboral o voluntaria |
| **Urgencia** | 🔴 Alta en operaciones diarias |
| **Expectativas clave** | Herramientas fáciles de usar, capacitación, reconocimiento, seguridad, Edge AI |
| **Riesgos** | Burnout, rotación alta, errores operativos, accidentes |
| **Estrategia** | UX mobile-first, offline-first, programa de capacitación, gamificación |
| **EPICs relacionados** | 03, 09, 10, 15 |
| **KPIs de satisfacción** | Retención de voluntarios > 70%, adopción de herramientas > 85% |

#### 5.3.2. Medios de Comunicación

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Prensa, redes sociales, influencers de bienestar animal |
| **Poder** | 🟡 Medio-Alto — Pueden generar crisis o viralizar éxitos |
| **Interés** | 🟡 Variable — Historias emotivas, denuncias, logros |
| **Legitimidad** | 🟡 Media — Libertad de prensa |
| **Urgencia** | 🔴 Alta en crisis, 🟢 Baja en operación normal |
| **Expectativas clave** | Acceso a información, historias verificadas, respuestas rápidas |
| **Riesgos** | Cobertura negativa, desinformación, exposición de datos sensibles |
| **Estrategia** | Sala de prensa, protocolo de crisis, vocero entrenado |
| **EPICs relacionados** | 13 (OMOTE) |
| **KPIs de satisfacción** | Sentimiento de marca > 70% positivo, tiempo de respuesta < 2h en crisis |

#### 5.3.3. Investigadores de IA/ML

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Académicos y científicos de datos que consumen datos anonimizados |
| **Tamaño estimado** | 50 instituciones (Año 1), 500 (Año 5) |
| **Poder** | 🟢 Bajo — No afectan operación directa |
| **Interés** | 🔴 Alto — Datos para investigación |
| **Legitimidad** | 🟡 Media — Acuerdos de data licensing |
| **Urgencia** | 🟢 Bajo — Ciclos de investigación |
| **Expectativas clave** | Datos anonimizados de calidad, APIs de acceso, publicaciones conjuntas |
| **Riesgos** | Mal uso de datos, violación de privacidad |
| **Estrategia** | Data marketplace con gobernanza, consentimientos explícitos, revenue sharing |
| **EPICs relacionados** | 07, 12, 13 |
| **KPIs de satisfacción** | Calidad de datasets, número de publicaciones conjuntas |

#### 5.3.4. Comunidad Open Source

| Atributo | Detalle |
|----------|---------|
| **Descripción** | Desarrolladores que contribuyen al core open source de HAYATE |
| **Tamaño estimado** | 100 desarrolladores (Año 1), 1,000 (Año 5) |
| **Poder** | 🟢 Bajo individualmente, 🟡 Medio colectivamente |
| **Interés** | 🔴 Alto — Contribución técnica y reputación |
| **Legitimidad** | 🟡 Media — Licencias open source |
| **Urgencia** | 🟢 Bajo — Ciclos de desarrollo |
| **Expectativas clave** | Código limpio, documentación, reconocimiento, comunidad activa |
| **Riesgos** | Forks, contribuciones maliciosas, abandono |
| **Estrategia** | Open core strategy, programa de contribuidores, code of conduct |
| **EPICs relacionados** | 00, 14 |
| **KPIs de satisfacción** | Número de contribuidores activos, PRs mergeados, estrellas en GitHub |

---

## 6. Modelo de Salience (Poder/Legitimidad/Urgencia)

### 6.1. Diagrama de Venn

```plantuml
@startuml Modelo_Salience_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Modelo de Salience — Stakeholders HAYATE v2.0

' Atributos del Modelo de Salience
circle "PODER" as Poder #FFCDD2
circle "LEGITIMIDAD" as Legitimidad #C8E6C9
circle "URGENCIA" as Urgencia #BBDEFB

' Intersecciones / Categorías de Salience
rectangle "Definitivos\n(Poder + Legitimidad + Urgencia)" as Definitivos #FFEBEE {
    circle "SENASA" as SENASA #D32F2F
    circle "Poder Judicial" as Judicial #D32F2F
    circle "Santuarios (Cliente)" as Santuarios #D32F2F
    circle "Autoridades IA" as AutoridadesIA #D32F2F
    circle "Autoridades PQC" as AutoridadesPQC #D32F2F
}

rectangle "Dominantes\n(Poder + Legitimidad)" as Dominantes #FFF3E0 {
    circle "FEI" as FEI #F57C00
    circle "Stud Books" as StudBooks #F57C00
    circle "Inversores" as Inversores #F57C00
    circle "Aseguradoras" as Aseguradoras #F57C00
}

rectangle "Peligrosos\n(Poder + Urgencia)" as Peligrosos #FFF8E1 {
    circle "Medios en Crisis" as Medios #FF9800
}

rectangle "Dependientes\n(Legitimidad + Urgencia)" as Dependientes #E3F2FD {
    circle "Adoptantes" as Adoptantes #1976D2
    circle "Donantes" as Donantes #1976D2
    circle "Voluntarios" as Voluntarios #1976D2
    circle "Veterinarios" as Veterinarios #1976D2
}

rectangle "Latentes\n(Un solo atributo)" as Latentes #F5F5F5 {
    circle "Comunidad General" as Comunidad #9E9E9E
    circle "Competidores" as Competidores #9E9E9E
    circle "Open Source" as OpenSource #9E9E9E
    circle "Investigadores IA" as InvestigadoresIA #9E9E9E
}

' Relaciones atributo -> categoría de Salience
Poder --> Definitivos
Legitimidad --> Definitivos
Urgencia --> Definitivos

Poder --> Dominantes
Legitimidad --> Dominantes

Poder --> Peligrosos
Urgencia --> Peligrosos

Legitimidad --> Dependientes
Urgencia --> Dependientes

Poder ..> Latentes : "o Legitimidad / Urgencia"

@enduml
```

### 6.2. Clasificación por Tipo de Salience

| Tipo | Atributos | Stakeholders | Estrategia |
|------|-----------|--------------|------------|
| **Definitivos** | Poder + Legitimidad + Urgencia | SENASA, Poder Judicial, Santuarios (cliente), Autoridades de IA, Autoridades PQC | Gestión activa inmediata, dedicación de recursos prioritarios |
| **Dominantes** | Poder + Legitimidad | FEI, Stud Books, Inversores, Aseguradoras | Mantener satisfechos, comunicación proactiva |
| **Peligrosos** | Poder + Urgencia (sin legitimidad formal) | Medios en crisis, activistas radicales | Gestión de crisis, contención, respuesta rápida |
| **Dependientes** | Legitimidad + Urgencia (sin poder) | Adoptantes, Donantes, Voluntarios, Veterinarios | Mantener informados, empoderar, escuchar |
| **Latentes** | Un solo atributo | Comunidad general, Competidores, Open Source, Investigadores | Monitoreo pasivo, respuesta reactiva |

---

## 7. Mapa de Relaciones entre Stakeholders

### 7.1. Diagrama de Relaciones

```plantuml
@startuml Mapa_Relaciones_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam arrow {
    Color #424242
    Thickness 1
}

title Mapa de Relaciones entre Stakeholders — HAYATE (疾風) v2.0

entity "Santuarios" as S
entity "Equinos" as E
entity "Adoptantes" as A
entity "Donantes" as D
entity "Voluntarios" as V
entity "Veterinarios" as Vet
entity "SENASA" as SEN
entity "Poder Judicial" as PJ
entity "FEI / Stud Books" as FEI
entity "Inversores" as I
entity "Medios" as M
entity "Comunidad" as C
entity "Aseguradoras" as AS
entity "Proveedores Servicios" as PS
entity "Investigadores IA" as IA
entity "Autoridades IA" as AIA
entity "Autoridades PQC" as APQC

S --> E : "Cuida"
S --> A : "Entrega en adopción"
S --> D : "Recibe donaciones"
S --> V : "Coordina"
S --> Vet : "Contrata"
S --> SEN : "Reporta"
S --> PJ : "Colabora en casos"
S --> I : "Rinde cuentas"
S --> AS : "Contrata seguros"
S --> PS : "Contrata servicios"

A --> E : "Adopta / Apadrina"
A --> D : "Se convierte en donante"
A --> C : "Difunde"

D --> S : "Financia"
D --> E : "Apadrina"

V --> S : "Trabaja"
V --> E : "Cuida"

Vet --> E : "Atiende clínicamente"
Vet --> SEN : "Notifica enfermedades"
Vet --> IA : "Comparte datos anonimizados"

SEN --> PJ : "Deriva casos"
SEN --> FEI : "Coordina estándares"

PJ --> A : "Inhabilita adoptantes"

M --> S : "Cubre (positivo/negativo)"
M --> C : "Informa"

C --> D : "Se convierte en donante"
C --> V : "Se convierte en voluntario"
C --> A : "Se convierte en adoptante"

AS --> E : "Asegura"
AS --> S : "Paga claims"
AS --> IA : "API de underwriting"

PS --> S : "Provee servicios"
PS --> A : "Servicios post-adopción"

IA --> E : "Investiga"
IA --> Vet : "Publica hallazgos"

AIA --> Vet : "Regula IA clínica"
AIA --> IA : "Regula investigación"

APQC --> S : "Valida criptografía"
APQC --> I : "Certifica compliance"

@enduml
```

### 7.2. Tipos de Relaciones

| Relación | Tipo | Criticalidad | Gestión |
|----------|------|--------------|---------|
| Santuario ↔ Equino | **Custodia** | 🔴 Crítica | Trazabilidad completa en HAYATE |
| Santuario ↔ Adoptante | **Contractual** | 🔴 Crítica | Contrato digital con smart contract, seguimiento post-adopción |
| Santuario ↔ Donante | **Financiera** | 🔴 Crítica | Transparencia con ZKP, certificados fiscales |
| Santuario ↔ SENASA | **Regulatoria** | 🔴 Crítica | Reportes automáticos, compliance |
| Santuario ↔ Aseguradora | **Contractual** | 🟡 Alta | API de underwriting, claims automatizados |
| Santuario ↔ Proveedor Servicios | **Marketplace** | 🟡 Alta | Verificación de calidad, comisiones |
| Adoptante ↔ Equino | **Tenencia** | 🔴 Crítica | Seguimiento, soporte, prevención de reincidencia |
| Donante ↔ Santuario | **Financiera** | 🟡 Alta | Reporting de impacto, retención |
| Veterinario ↔ Equino | **Clínica** | 🔴 Crítica | Historia clínica FHIR, IA asistida |
| Veterinario ↔ Investigador IA | **Datos** | 🟡 Alta | Federated Learning, anonimización |
| Poder Judicial ↔ Santuario | **Legal** | 🔴 Crítica | Evidencia PQC, expedientes, medidas cautelares |
| Autoridad IA ↔ Veterinario | **Regulatoria** | 🔴 Crítica | Compliance de IA clínica |
| Autoridad PQC ↔ Santuario | **Criptográfica** | 🔴 Crítica | Validación de algoritmos |

---

## 8. Estrategias de Engagement

### 8.1. Matriz de Estrategias por Categoría

| Categoría | Estrategia Principal | Frecuencia | Canal | Responsable |
|-----------|---------------------|------------|-------|-------------|
| **Santuarios (Cliente)** | Customer Success dedicado | Semanal (operativo), Trimestral (estratégico) | Email, videollamada, onsite | Customer Success Manager |
| **SENASA / Autoridades** | Compliance proactivo | Mensual (reportes), Anual (auditorías) | API, portal oficial, reuniones | Compliance Officer |
| **Inversores** | Gobierno corporativo transparente | Trimestral (board), Mensual (reportes) | Dashboard, board meetings | CEO / CFO |
| **Poder Judicial** | Respuesta rápida y evidencia sólida | Según caso (SLA < 24h) | Portal legal, email certificado | Legal Counsel |
| **Autoridades de IA** | Compliance de IA responsable | Trimestral (auditorías), Anual (reportes) | Documentación, reuniones | CTO + Ethics Board |
| **Autoridades PQC** | Validación criptográfica | Anual (auditorías), Según actualizaciones NIST | Documentación técnica | CTO + CISO |
| **Adoptantes** | Acompañamiento post-adopción | Hitos programados (7, 30, 90, 180, 365 días) | Portal, email, WhatsApp | Coordinador de Adopciones |
| **Donantes** | Transparencia y reconocimiento | Mensual (newsletter), Anual (informe) | Email, portal, redes | Marketing / Fundraising |
| **Voluntarios** | Capacitación y reconocimiento | Semanal (operativo), Trimestral (formación) | App móvil, reuniones | Coordinador de Voluntarios |
| **Veterinarios** | Soporte clínico y formación | Según necesidad, Trimestral (webinars) | Portal clínico, email | Medical Lead |
| **Aseguradoras** | API de underwriting y claims | Trimestral (review), Según claims | API, portal | Partnerships Manager |
| **Proveedores de Servicios** | Gestión de marketplace | Mensual (performance), Trimestral (review) | Portal, email | Marketplace Manager |
| **FEI / Stud Books** | Integración técnica y compliance | Trimestral (revisión), Anual (auditoría) | API, reuniones técnicas | Integration Lead |
| **Medios** | Relaciones públicas proactivas | Según necesidad, Trimestral (press release) | Sala de prensa, email | PR Manager |
| **Investigadores de IA** | Data licensing y colaboración | Según proyectos, Anual (convenios) | Portal de datos, email | Data Partnerships |
| **Comunidad Open Source** | Contribución y reconocimiento | Continuo (GitHub), Trimestral (meetups) | GitHub, Discord | Developer Relations |

### 8.2. Plan de Comunicación por Stakeholder

| Stakeholder | Canal Primario | Canal Secundario | Frecuencia | Contenido |
|-------------|----------------|------------------|------------|-----------|
| Santuarios | Portal web + Email | Videollamada | Diario + Trimestral | Reportes operativos, roadmap, QBR |
| SENASA | API oficial | Email certificado | Automático + Mensual | Reportes sanitarios, notificaciones |
| Inversores | Dashboard + Board | Email ejecutivo | Trimestral + Mensual | KPIs financieros, impacto, riesgos |
| Adoptantes | Portal + WhatsApp | Email | Hitos programados | Seguimiento, fotos, consejos |
| Donantes | Email + Portal | Redes sociales | Mensual | Impacto, historias, certificados |
| Voluntarios | App móvil + Email | Reuniones | Semanal | Turnos, capacitación, reconocimientos |
| Veterinarios | Portal clínico + Email | Webinars | Según necesidad + Trimestral | Casos clínicos, formación, soporte |
| Aseguradoras | API + Portal | Email | Trimestral + Según claims | Underwriting, claims, fraud detection |
| Medios | Sala de prensa + Email | Redes sociales | Según necesidad | Press releases, respuestas |
| Investigadores IA | Portal de datos + Email | Conferencias | Según proyectos | Datasets, APIs, publicaciones |
| Open Source | GitHub + Discord | Meetups | Continuo + Trimestral | Código, issues, contribuciones |

---

## 9. Consideraciones Globales y Culturales

### 9.1. Diferencias Culturales por Región

| Región | Características Culturales | Implicaciones para HAYATE |
|--------|---------------------------|--------------------------|
| **Argentina / LATAM** | Relacional, jerárquico, importancia del contacto personal | Customer Success presencial, WhatsApp como canal clave, flexibilidad en pagos |
| **Europa (UE)** | Formal, regulatorio, privacidad como valor central | GDPR estricto, AI Act compliance, comunicación formal, reportes detallados |
| **EE.UU.** | Transaccional, orientado a resultados, litigioso | Contratos detallados, seguros robustos, transparencia financiera |
| **Brasil** | Relacional, burocrático, diversidad regional | LGPD compliance, soporte en portugués, adaptación regional |
| **Asia** | Colectivista, jerárquico, tecnología avanzada | Mobile-first, gamificación, respeto a jerarquías |

### 9.2. Consideraciones de Idioma y Comunicación

| Idioma | Stakeholders Principales | Consideraciones |
|--------|-------------------------|----------------|
| **Español** | Santuarios LATAM, Adoptantes, Donantes, SENASA | Variantes regionales (Argentina vs. México vs. España) |
| **Inglés** | FEI, Stud Books, Inversores, Veterinarios internacionales, Aseguradoras | Lenguaje técnico estandarizado |
| **Portugués** | Santuarios y Adoptantes de Brasil | Adaptación cultural, no solo traducción |
| **Francés** | FEI (sede en Suiza), Stud Books europeos | Formalidad, precisión técnica |
| **Alemán** | Stud Books, Donantes europeos | Precisión, detalle técnico |

### 9.3. Sensibilidades Éticas y Culturales

| Tema | Sensibilidad | Manejo en HAYATE |
|------|--------------|-----------------|
| **Eutanasia** | Alta sensibilidad cultural y religiosa | Protocolo ético claro, consentimiento informado, respeto a creencias, IA de QoL |
| **Maltrato animal** | Alta sensibilidad emocional | Lenguaje cuidadoso, protección de denunciantes con ZKP, evidencia sólida |
| **Donaciones** | Transparencia financiera exigida | Dashboard público, auditorías externas, certificados fiscales, ZKP |
| **Adopción internacional** | Regulaciones sanitarias complejas | Asesoría legal, cumplimiento de requisitos por país, VCs |
| **Datos personales** | Privacidad como derecho fundamental | GDPR/LGPD compliance, consentimiento explícito, cifrado PQC |
| **IA en decisiones clínicas** | Preocupación por sesgos y autonomía | IA responsable, explicabilidad, supervisión humana, fairness audits |
| **Criptografía post-cuántica** | Complejidad técnica para no-expertos | Documentación clara, agile crypto, hybrid signatures |

---

## 10. Riesgos Asociados a Stakeholders

### 10.1. Matriz de Riesgos

| Riesgo | Stakeholder Involucrado | Probabilidad | Impacto | Mitigación |
|--------|------------------------|--------------|---------|------------|
| **Churn de cliente clave** | Santuarios (cliente pagador) | Media | 🔴 Alto | Customer Success proactivo, contratos anuales, switching costs |
| **Cambio regulatorio abrupto** | SENASA / Autoridades | Media | 🔴 Alto | Monitoreo legislativo, consultoría legal, arquitectura flexible |
| **Crisis reputacional en redes** | Medios / Activistas | Baja | 🔴 Alto | Protocolo de crisis, vocero entrenado, monitoreo de sentimiento |
| **Fraude de donantes** | Donantes | Media | 🟡 Medio | AML/KYC screening, límites de transacción, monitoreo |
| **Reincidencia de adoptantes** | Adoptantes | Media | 🟡 Medio | Screening riguroso, seguimiento post-adopción, smart contracts |
| **Fuga de voluntarios clave** | Voluntarios | Media | 🟡 Medio | Programa de reconocimiento, capacitación, comunidad |
| **Demanda legal** | Poder Judicial / Adoptantes | Baja | 🔴 Alto | Compliance legal, seguros, evidencia inmutable PQC |
| **Fallo de proveedor crítico** | Proveedores (pasarelas, cloud) | Baja | 🔴 Alto | Multi-proveedor, SLAs contractuales, DR plan |
| **Campaña negativa de competidores** | Competidores | Baja | 🟡 Medio | Diferenciación clara, comunidad leal, transparencia |
| **Sanción por incumplimiento GDPR** | Autoridades UE | Baja | 🔴 Alto | DPO dedicado, auditorías, privacy by design |
| **Sanción por incumplimiento AI Act** | Autoridades de IA | Media | 🔴 Alto | IA responsable desde día 1, fairness audits, explicabilidad |
| **Ruptura criptográfica** | Autoridades PQC | Baja (corto plazo), Alta (largo plazo) | 🔴 Alto | Agile crypto, hybrid signatures, monitoreo NIST |
| **Sesgo en modelos de IA** | Veterinarios, Adoptantes | Media | 🟡 Medio | Fairness audits trimestrales, diversidad en training data |
| **Vendor lock-in de cloud** | Partners Tecnológicos | Media | 🟡 Medio | Multi-cloud strategy, containers, abstracción |
| **Fallo de marketplace** | Proveedores de Servicios | Media | 🟡 Medio | Verificación de calidad, sistema de reseñas, soporte |

### 10.2. Plan de Contingencia por Riesgo Crítico

| Riesgo | Trigger | Acción Inmediata | Acción a Mediano Plazo | Responsable |
|--------|---------|------------------|------------------------|-------------|
| **Churn de cliente clave** | NPS < 30, 2+ quejas en 30 días | Visita onsite, plan de recuperación | Rediseño de features, pricing review | Customer Success Manager |
| **Crisis reputacional** | Mención negativa viral (>10K interacciones) | Respuesta pública en 2h, contención | Investigación interna, cambios de proceso | PR Manager + CEO |
| **Sanción regulatoria** | Notificación oficial de SENASA | Respuesta legal en 24h, contención | Plan de remediation, auditoría externa | Legal Counsel + Compliance |
| **Fraude de donantes** | Alerta AML, chargeback spike | Bloqueo de cuentas, investigación | Refuerzo de screening, revisión de límites | Fraud Prevention Lead |
| **Sanción AI Act** | Auditoría de fairness negativa | Pausa de modelo afectado, investigación | Reentrenamiento con datos diversos, documentación | CTO + Ethics Board |
| **Ruptura criptográfica** | Publicación de ataque exitoso | Rotación a algoritmos seguros en <72h | Migración completa en <30 días | CTO + CISO |

---

## 11. Métricas de Gestión de Stakeholders

### 11.1. KPIs por Categoría

| Categoría | KPI | Meta Año 1 | Meta Año 3 | Meta Año 5 | Frecuencia de Medición |
|-----------|-----|------------|------------|------------|------------------------|
| **Santuarios (Cliente)** | NPS | > 50 | > 60 | > 70 | Trimestral |
| **Santuarios (Cliente)** | Churn Rate | < 5% mensual | < 3% mensual | < 2% mensual | Mensual |
| **Santuarios (Cliente)** | Time-to-Value | < 90 días | < 60 días | < 45 días | Por onboarding |
| **Santuarios (Cliente)** | LTV/CAC | > 10x | > 12x | > 15x | Anual |
| **Adoptantes** | Tasa de Reincidencia | < 10% | < 5% | < 3% | Anual |
| **Adoptantes** | NPS | > 55 | > 65 | > 75 | Post-adopción (90 días) |
| **Donantes** | Tasa de Retención | > 80% | > 85% | > 90% | Mensual |
| **Donantes** | LTV (Lifetime Value) | USD 500 | USD 800 | USD 1,200 | Anual |
| **Voluntarios** | Tasa de Retención | > 65% | > 75% | > 80% | Trimestral |
| **Voluntarios** | Horas aportadas | 50,000 h | 200,000 h | 500,000 h | Anual |
| **Autoridades** | Cumplimiento regulatorio | 100% | 100% | 100% | Continuo |
| **Inversores** | Cumplimiento de milestones | 100% | 100% | 100% | Trimestral |
| **Medios** | Sentimiento de marca | > 70% positivo | > 80% positivo | > 85% positivo | Mensual |
| **Aseguradoras** | Reducción de fraude | > 20% | > 30% | > 40% | Anual |
| **Veterinarios** | Adopción de módulos clínicos | > 70% | > 80% | > 90% | Trimestral |
| **Investigadores IA** | Publicaciones conjuntas | 5 | 20 | 50 | Anual |
| **Open Source** | Contribuidores activos | 50 | 200 | 500 | Trimestral |

### 11.2. Dashboard de Stakeholders

El dashboard de stakeholders incluye:

1. **Mapa de calor de satisfacción** por categoría
2. **Tendencias de NPS** por segmento
3. **Alertas tempranas** de churn o crisis
4. **Métricas de engagement** (apertura de emails, uso de portal, participación en comunidad)
5. **Indicadores de riesgo** (quejas, denuncias, menciones negativas)
6. **Métricas de compliance** (GDPR, AI Act, PQC)
7. **SROI** (Social Return on Investment) por segmento
8. **Network effects metrics** (viralidad, referidos, cross-selling)

---

## 12. Referencias Cruzadas con EPICs

### 12.1. Stakeholders por EPIC

| EPIC | Stakeholders Principales | Stakeholders Secundarios |
|------|-------------------------|-------------------------|
| **00_Global** | Inversores, Santuarios, Autoridades, Autoridades IA, Autoridades PQC | Todos los demás |
| **01_Identidad (UMA)** | Santuarios, SENASA, Stud Books, Autoridades PQC | Adoptantes, Veterinarios, Aseguradoras |
| **02_Vida Activa (VAL)** | Haras, Federaciones, Jinetes, Aseguradoras | Veterinarios, Adoptantes |
| **03_Rescate (RESCUE)** | Rescatistas, SENASA, Poder Judicial, Medios | Donantes, Voluntarios, Autoridades IA |
| **04_Rehabilitación (KAIFUKU)** | Veterinarios, Etólogos, Staff, Investigadores IA | Adoptantes, Donantes |
| **05_Transición (SHŪTEN)** | Santuarios, Adoptantes, Veterinarios | Donantes, Autoridades |
| **06_Adopción (MATCH)** | Adoptantes, Santuarios, Donantes, Aseguradoras | Poder Judicial, Medios |
| **07_Veterinaria (VITA)** | Veterinarios, SENASA, Laboratorios, Investigadores IA | Adoptantes, Inversores, Autoridades IA |
| **08_Fallecimiento (MEMORIA)** | Santuarios, Adoptantes, Poder Judicial, Autoridades PQC | Donantes, Medios, Aseguradoras |
| **09_Instalaciones (TENPO)** | Santuarios, Staff, Voluntarios, Proveedores | Autoridades |
| **10_Actores Humanos (HITO)** | Todos los actores humanos | SHUGO IAM |
| **11_Legal (HOUSHI)** | Poder Judicial, Fiscales, Abogados, Autoridades IA | SENASA, Adoptantes, Medios |
| **12_Trazabilidad (KIZUSHI)** | Auditores, Inversores, Autoridades, Autoridades PQC | Todos los stakeholders |
| **13_Portal Público (OMOTE)** | Adoptantes, Donantes, Medios, Sociedad, Aseguradoras | Santuarios, Inversores |
| **14_Integraciones (TSUNAGU)** | Proveedores, SENASA, FEI, Stud Books, Aseguradoras | Santuarios, Veterinarios |
| **15_Offline-First (KIDŌ)** | Rescatistas, Staff de campo | Santuarios, Veterinarios |

### 12.2. Stakeholders Transversales (múltiples EPICs)

| Stakeholder | EPICs donde participa | Rol predominante |
|-------------|----------------------|------------------|
| **Santuarios** | 00, 01, 03, 04, 05, 06, 07, 08, 09, 10, 13 | Cliente pagador, operador principal |
| **Adoptantes** | 01, 04, 05, 06, 08, 10, 13 | Usuario final, beneficiario |
| **Donantes** | 06, 10, 13 | Financiamiento, stakeholder moral |
| **Veterinarios** | 01, 04, 07, 08, 10 | Profesional clínico, validador |
| **SENASA** | 01, 03, 07, 08, 11, 14 | Autoridad regulatoria |
| **Poder Judicial** | 03, 08, 11, 12 | Autoridad legal |
| **Voluntarios** | 03, 09, 10, 15 | Fuerza operativa |
| **Aseguradoras** | 01, 07, 08, 13, 14 | Cliente B2B, consumer de APIs |
| **Autoridades de IA** | 06, 07, 12 | Regulador de IA responsable |
| **Autoridades PQC** | 01, 08, 12 | Validador criptográfico |
| **Investigadores IA** | 07, 12, 13 | Consumer de datos anonimizados |

---

## 13. Proceso de Actualización

### 13.1. Frecuencia de Revisión

| Tipo de Revisión | Frecuencia | Responsable | Alcance |
|------------------|------------|-------------|---------|
| **Revisión operativa** | Mensual | Product Manager | Actualización de métricas y alertas |
| **Revisión táctica** | Trimestral | Head of Product | Revisión de estrategias de engagement |
| **Revisión estratégica** | Anual | CEO + Board | Revisión de categorización y prioridades |
| **Revisión excepcional** | Según evento | Responsable de área | Crisis, cambios regulatorios, nuevos stakeholders |

### 13.2. Trigger de Actualización

El documento se actualiza fuera del ciclo regular cuando:

1. **Nuevo stakeholder crítico** identificado (ej. nuevo organismo regulatorio, nueva tecnología)
2. **Cambio regulatorio** que afecta relaciones existentes (GDPR, AI Act, NIST PQC)
3. **Crisis reputacional** que revela stakeholders no mapeados
4. **Expansión geográfica** a nueva jurisdicción
5. **Cambio de modelo de negocio** que altera relaciones (marketplace, API economy)
6. **Feedback de stakeholders** que revela necesidades no cubiertas
7. **Evolución tecnológica** que crea nuevos actores (ej. autoridades de IA, PQC)
8. **Lanzamiento de nuevo EPIC** que involucra stakeholders no considerados

### 13.3. Control de Versiones

| Versión | Fecha | Autor | Cambios |
|---------|-------|-------|---------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial con ~25 stakeholders mapeados |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: +8 stakeholders críticos (aseguradoras, proveedores servicios, investigadores IA, autoridades IA, autoridades PQC, partners tech, open source, family offices). Actualización de matrices Power/Interest y Salience. Incorporación de riesgos de IA y PQC. Nuevas métricas de engagement y SROI. |

### 13.4. Métricas de Calidad del Documento

| Métrica | Meta v1.0 | Meta v2.0 | Actual v2.0 |
|---------|-----------|-----------|-------------|
| **Stakeholders mapeados** | 25 | 33+ | ~33 ✅ |
| **Categorías** | 3 | 4 (incluye ecosistémico) | 4 ✅ |
| **Cobertura de EPICs** | 100% | 100% | 100% ✅ |
| **Estrategias de engagement definidas** | 100% | 100% | 100% ✅ |
| **Actualizaciones trimestrales** | 100% | 100% | 100% ✅ |
| **Satisfacción de stakeholders clave** | N/A (baseline) | NPS > 50 | En progreso |
| **Cobertura de tecnologías vanguardistas** | 0% | 100% | 100% ✅ |

### 13.5. Próximas Incorporaciones Previstas

| Stakeholder | Categoría | Timeline | Justificación |
|-------------|-----------|----------|---------------|
| **Reguladores de DIDs/VCs** | Estratégico | Fase 3 | Cuando W3C VCs sean estándar masivo |
| **Autoridades de Carbono** | Estratégico | Fase 3 | Para certificación carbono neutral |
| **Plataformas de DeFi** | Táctico | Evaluación | Si se implementan tokens de impacto |
| **Gobiernos locales** | Táctico | Fase 2 | Para subsidios y partnerships municipales |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del Stakeholder Map |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de 8 nuevos stakeholders críticos (aseguradoras, proveedores de servicios, investigadores de IA, autoridades de IA, autoridades PQC, partners tecnológicos, comunidad open source, family offices de impacto). Actualización de matrices Power/Interest y Salience. Incorporación de riesgos de IA y PQC. Nuevas métricas de engagement, SROI y network effects. |

---

## 📎 Anexos

- **Anexo A:** Visión del producto (`00_Global/A_Fundacionales/Product_Vision.md`)
- **Anexo B:** Análisis de dominio (`00_Global/A_Fundacionales/Domain_Analysis.md`)
- **Anexo C:** Glosario unificado (`00_Global/A_Fundacionales/Glossary.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Matriz de autorización SHUGO (por EPIC, documento `08_SHUGO_Authorization_Matrix.md`)
- **Anexo F:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`) — **por crear**
- **Anexo G:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`) — **por crear**

---

<div align="center">
<i>疾風 — "Viento veloz" — La esencia del caballo en movimiento</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>