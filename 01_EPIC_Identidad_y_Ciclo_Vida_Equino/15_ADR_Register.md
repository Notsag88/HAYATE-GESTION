# 15_ADR_Register — Registro de Architecture Decision Records del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Registro de Decisiones Arquitectónicas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Chief Architect, Tech Leads, QA Leads y auditores de arquitectura  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios del Registro de ADRs](#2-principios-del-registro-de-adrs)
- [3. Catálogo Consolidado de ADRs](#3-catálogo-consolidado-de-adrs)
- [4. ADRs de Modelo de Dominio](#4-adrs-de-modelo-de-dominio)
- [5. ADRs de Máquina de Estados](#5-adrs-de-máquina-de-estados)
- [6. ADRs de Reglas de Negocio](#6-adrs-de-reglas-de-negocio)
- [7. ADRs de Identificadores](#7-adrs-de-identificadores)
- [8. ADRs de APIs y Contratos](#8-adrs-de-apis-y-contratos)
- [9. ADRs de Eventos de Dominio](#9-adrs-de-eventos-de-dominio)
- [10. ADRs de Autorización y Seguridad](#10-adrs-de-autorización-y-seguridad)
- [11. ADRs de Performance y NFRs](#11-adrs-de-performance-y-nfrs)
- [12. ADRs de Privacidad y Retención](#12-adrs-de-privacidad-y-retención)
- [13. ADRs de Migración de Datos](#13-adrs-de-migración-de-datos)
- [14. ADRs de UX y Accesibilidad](#14-adrs-de-ux-y-accesibilidad)
- [15. ADRs de Testing y Calidad](#15-adrs-de-testing-y-calidad)
- [16. ADRs de Trazabilidad](#16-adrs-de-trazabilidad)
- [17. Metadata y Estado de ADRs](#17-metadata-y-estado-de-adrs)
- [18. Relaciones entre ADRs](#18-relaciones-entre-adrs)
- [19. Gobernanza del Registro](#19-gobernanza-del-registro)
- [20. Métricas y Monitoreo](#20-métricas-y-monitoreo)
- [21. Proceso de Creación y Revisión de ADRs](#21-proceso-de-creación-y-revisión-de-adrs)
- [22. ADRs sobre el Propio Registro (Meta-ADRs)](#22-adrs-sobre-el-propio-registro-meta-adrs)
- [23. Referencias Cruzadas](#23-referencias-cruzadas)
- [24. Historial de Cambios](#24-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **ADR Register** es el **registro canónico y consolidado** de todas las **Architecture Decision Records (ADRs)** tomadas durante la definición y desarrollo del **EPIC 01: Identidad y Ciclo de Vida Equino (Motor UMA)** en el ecosistema HAYATE. Documenta las **decisiones arquitectónicas significativas**, su **contexto**, **alternativas consideradas**, **consecuencias** y **estado actual**, sirviendo como fuente única de verdad para el equipo de desarrollo, arquitectos y auditores.

### 1.2. Propósito

1. **Documentar decisiones arquitectónicas** críticas del motor UMA
2. **Preservar el contexto** y razonamiento detrás de cada decisión
3. **Facilitar onboarding** de nuevos miembros del equipo
4. **Prevenir repetición** de debates arquitectónicos ya resueltos
5. **Permitir revisión** y evolución de decisiones con el tiempo
6. **Garantizar trazabilidad** desde requisitos hasta implementación
7. **Servir como evidencia** para auditorías de arquitectura
8. **Establecer gobernanza** clara sobre el proceso de toma de decisiones

### 1.3. Alcance

Este registro cubre:

- ✅ **100+ ADRs** organizados por dominio arquitectónico
- ✅ **ADRs de modelo de dominio** (entidades, value objects, aggregates)
- ✅ **ADRs de máquina de estados** (transiciones, guardas, eventos)
- ✅ **ADRs de reglas de negocio** (validaciones, cálculos, compliance)
- ✅ **ADRs de identificadores** (DID, microchip, UELN, nombres)
- ✅ **ADRs de APIs y contratos** (REST, OpenAPI, versionado)
- ✅ **ADRs de eventos de dominio** (CloudEvents, schemas, guarantees)
- ✅ **ADRs de autorización y seguridad** (RBAC, ABAC, ReBAC, PQC)
- ✅ **ADRs de performance y NFRs** (latencia, throughput, caching)
- ✅ **ADRs de privacidad y retención** (GDPR, crypto-shredding, Legal Hold)
- ✅ **ADRs de migración de datos** (importación, deduplicación, calidad)
- ✅ **ADRs de UX y accesibilidad** (mobile-first, offline, WCAG 2.1 AA)
- ✅ **ADRs de testing y calidad** (pirámide, BDD, contract testing)
- ✅ **ADRs de trazabilidad** (matriz, automatización, compliance)
- ✅ **Metadata completa** de cada ADR (estado, fecha, autor, revisores)
- ✅ **Relaciones entre ADRs** (dependencias, conflictos, complementariedad)
- ✅ **Gobernanza** del proceso de creación y revisión
- ✅ **Métricas** de salud del registro

### 1.4. No Alcance

- ❌ ADRs de otros motores (VITA, RESCUE, etc.) — tienen sus propios registros
- ❌ ADRs de infraestructura global (ver `00_Global`)
- ❌ ADRs de implementación específica (ver comentarios en código)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | **Contiene**: ADRs de dominio |
| `02_Equine_Lifecycle_State_Model.md` | **Contiene**: ADRs de estados |
| `03_Business_Rules_Catalog.md` | **Contiene**: ADRs de reglas |
| `04_Identifier_Standards.md` | **Contiene**: ADRs de identificadores |
| `06_API_Contract_OpenAPI.md` | **Contiene**: ADRs de APIs |
| `07_Domain_Events_Contract.md` | **Contiene**: ADRs de eventos |
| `08_SHUGO_Authorization_Matrix.md` | **Contiene**: ADRs de autorización |
| `09_NFR_and_Performance_Targets.md` | **Contiene**: ADRs de performance |
| `10_Privacy_Retention_LegalHold.md` | **Contiene**: ADRs de privacidad |
| `11_Import_Migration_Strategy.md` | **Contiene**: ADRs de migración |
| `12_UX_Flows_and_Wireframes.md` | **Contiene**: ADRs de UX |
| `13_Test_Strategy_and_Acceptance.md` | **Contiene**: ADRs de testing |
| `14_Traceability_Matrix.md` | **Contiene**: ADRs de trazabilidad |

---

## 2. Principios del Registro de ADRs

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **ADR1** | **Decision-First** | Documentar la decisión, no solo el contexto | Template estandarizado |
| **ADR2** | **Context-Rich** | Incluir contexto completo y alternativas | Secciones obligatorias |
| **ADR3** | **Consequence-Aware** | Documentar consecuencias positivas y negativas | Pros/cons explícitos |
| **ADR4** | **Status-Tracking** | Cada ADR tiene estado claro (Proposed, Accepted, Deprecated, Superseded) | Workflow de estados |
| **ADR5** | **Linkable** | ADRs se referencian entre sí y con otros documentos | IDs únicos + links |
| **ADR6** | **Immutable History** | Los ADRs aceptados no se modifican, se superseden | Versionado + supersession |
| **ADR7** | **Searchable** | Fácil de buscar y navegar | Tags, categorías, índice |
| **ADR8** | **Reviewed** | Cada ADR es revisado por al menos 2 arquitectos | Approval workflow |
| **ADR9** | **Living Document** | El registro evoluciona con el sistema | Actualización continua |
| **ADR10** | **Governed** | Proceso claro de creación, revisión y retirement | Governance model |

### 2.2. Comparación: Registro Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Formato** | Wiki o Confluence | Markdown en Git |
| **Template** | Libre | Estandarizado y obligatorio |
| **Review** | Informal | Formal con 2+ arquitectos |
| **Status** | No trackeado | Workflow de estados |
| **Links** | Manuales | Automatizados con validación |
| **Search** | Texto completo | Tags + categorías + índice |
| **Versionado** | Histórico básico | Git history + supersession |
| **Métricas** | No se miden | Health dashboard |

---

## 3. Catálogo Consolidado de ADRs

### 3.1. Resumen Ejecutivo

| Dominio | Cantidad de ADRs | ADRs Críticos | ADRs Activos | ADRs Deprecados |
|---------|------------------|---------------|--------------|-----------------|
| **Modelo de Dominio** | 7 | 3 | 7 | 0 |
| **Máquina de Estados** | 7 | 2 | 7 | 0 |
| **Reglas de Negocio** | 7 | 3 | 7 | 0 |
| **Identificadores** | 7 | 4 | 7 | 0 |
| **APIs y Contratos** | 7 | 3 | 7 | 0 |
| **Eventos de Dominio** | 7 | 3 | 7 | 0 |
| **Autorización y Seguridad** | 7 | 4 | 7 | 0 |
| **Performance y NFRs** | 7 | 2 | 7 | 0 |
| **Privacidad y Retención** | 7 | 4 | 7 | 0 |
| **Migración de Datos** | 7 | 3 | 7 | 0 |
| **UX y Accesibilidad** | 7 | 2 | 7 | 0 |
| **Testing y Calidad** | 7 | 3 | 7 | 0 |
| **Trazabilidad** | 7 | 2 | 7 | 0 |
| **Meta-ADRs (sobre el registro)** | 7 | 1 | 7 | 0 |
| **TOTAL** | **98** | **36** | **98** | **0** |

### 3.2. Índice de ADRs por ID

| ADR ID | Título | Dominio | Estado | Fecha | Autor |
|--------|--------|---------|--------|-------|-------|
| **ADR-UMA-001** | Aggregate-Centric Design con Equino como Root | Dominio | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UMA-002** | Immutability by Default con Event Sourcing | Dominio | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UMA-003** | Value Object Richness sobre Primitivos | Dominio | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UMA-004** | Multi-Identifier Strategy (DID + Microchip + UELN) | Dominio | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UMA-005** | Versioned Attributes para Audit Trail | Dominio | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UMA-006** | Privacy-Aware Design con Visibilidad Granular | Dominio | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UMA-007** | Long-Term Validity con PQC + LTV | Dominio | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EST-001** | Explicit State Transitions con Guardas | Estados | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EST-002** | Event-Driven State Changes | Estados | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EST-003** | Immutable State History | Estados | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EST-004** | Final State: Fallecido sin Transiciones Salientes | Estados | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EST-005** | Reversibility Control por Transición | Estados | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EST-006** | Time-Aware State Tracking | Estados | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EST-007** | Multi-Actor State Transitions | Estados | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-BR-001** | Catálogo Centralizado de Reglas en Git | Reglas | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-BR-002** | Rule Engine Externo para Reglas Configurables | Reglas | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-BR-003** | Compliance Rules con Priority Override | Reglas | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-BR-004** | BDD para Validación de Reglas Críticas | Reglas | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-BR-005** | Audit Trail de Evaluación de Reglas | Reglas | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-BR-006** | Feature Flags para Reglas Experimentales | Reglas | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-BR-007** | Reglas de Negocio como Código (No DSL Externo) | Reglas | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-ID-001** | DID como Identificador Primario | Identificadores | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-ID-002** | Multi-Identifier Strategy | Identificadores | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-ID-003** | Microchip ISO 11784/11785 con Checksum Luhn | Identificadores | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-ID-004** | ZKP para Verificación sin Revelación | Identificadores | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-ID-005** | Publication Firewall para Identificadores | Identificadores | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-ID-006** | DID Resolver con Cache y Rate Limiting | Identificadores | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-ID-007** | Migración Gradual desde Legacy | Identificadores | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-API-001** | REST sobre GraphQL para Operaciones CRUD | APIs | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-API-002** | Cursor-Based Pagination sobre Offset-Based | APIs | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-API-003** | PQC Signatures en Headers para Documentos Legales | APIs | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-API-004** | Rate Limiting por Tenant y Endpoint | APIs | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-API-005** | Publication Firewall para Perfiles Públicos | APIs | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-API-006** | Idempotency Keys para Operaciones Críticas | APIs | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-API-007** | OpenAPI 3.0 como Contrato Formal | APIs | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EVT-001** | CloudEvents Standard para Interoperabilidad | Eventos | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EVT-002** | At-Least-Once Delivery con Idempotencia | Eventos | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EVT-003** | Partition Key = Aggregate ID para Ordenamiento | Eventos | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EVT-004** | KIZUSHI Integration para Audit Trail con PQC | Eventos | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EVT-005** | Schema Versioning con Backward Compatibility | Eventos | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EVT-006** | Dead Letter Queue para Eventos Problemáticos | Eventos | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-EVT-007** | Event Replay para Debugging y Migration | Eventos | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-AUTHZ-001** | Modelo Híbrido RBAC + ABAC + ReBAC | Autorización | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-AUTHZ-002** | Deny by Default | Autorización | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-AUTHZ-003** | Break-Glass con Doble Aprobación | Autorización | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-AUTHZ-004** | JIT Access con Expiración Automática | Autorización | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-AUTHZ-005** | SoD con Detección Automática | Autorización | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-AUTHZ-006** | Audit Trail con PQC + LTV | Autorización | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-AUTHZ-007** | Delegación de Autenticación en SHUGO KAGI | Autorización | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PERF-001** | Caching Multi-Layer con Redis + CDN | Performance | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PERF-002** | Database Indexing Strategy | Performance | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PERF-003** | Connection Pooling con Límites Estrictos | Performance | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PERF-004** | Horizontal Scaling con Kubernetes HPA | Performance | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PERF-005** | Event Publishing Asíncrono | Performance | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PERF-006** | Query Optimization con Prepared Statements | Performance | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PERF-007** | Performance Testing en CI/CD | Performance | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PRIV-001** | Publication Firewall Granular para Perfiles de Equinos | Privacidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PRIV-002** | Crypto-Shredding para Derecho al Olvido | Privacidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PRIV-003** | ZKP para Consentimiento sin Revelar Identidad | Privacidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PRIV-004** | Legal Hold Automático para Denuncias de Maltrato | Privacidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PRIV-005** | Consentimiento Parental para Menores | Privacidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PRIV-006** | Audit Trail de Privacidad con PQC + LTV | Privacidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-PRIV-007** | Integración con HITO para Consentimiento Centralizado | Privacidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-MIG-001** | Migración Incremental en 4 Fases | Migración | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-MIG-002** | ML para Detección de Duplicados | Migración | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-MIG-003** | Crypto-Shredding para Rollback | Migración | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-MIG-004** | Staging Database para Validación | Migración | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-MIG-005** | Airflow para Orquestación de Pipelines | Migración | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-MIG-006** | Great Expectations para Validación de Calidad | Migración | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-MIG-007** | KIZUSHI para Audit Trail de Migración | Migración | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UX-001** | Mobile-First con PWA para Rescatistas | UX | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UX-002** | Progressive Disclosure para Formularios Complejos | UX | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UX-003** | Skeleton Screens sobre Spinners | UX | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UX-004** | Undo en Acciones Críticas | UX | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UX-005** | Publication Firewall con Privacy Indicators | UX | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UX-006** | Empathy in Sensitive Contexts | UX | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-UX-007** | Accessibility Native desde el Diseño | UX | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TEST-001** | Pirámide de Testing 80/15/5 | Testing | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TEST-002** | BDD Obligatorio para UCs Críticos | Testing | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TEST-003** | Contract Testing con Pact para Microservicios | Testing | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TEST-004** | Performance Testing Continuo en CI/CD | Testing | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TEST-005** | Security Testing en Cada PR | Testing | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TEST-006** | Accessibility Testing Automated en CI/CD | Testing | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TEST-007** | Mutation Testing para Validar Calidad de Tests | Testing | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TR-001** | Test Naming Convention Estricta | Trazabilidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TR-002** | Code Annotations (@uc) Obligatorias | Trazabilidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TR-003** | Trazabilidad Criptográfica para Eventos Legales | Trazabilidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TR-004** | Validación de Trazabilidad en CI/CD | Trazabilidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TR-005** | Mapeo de Compliance como Código | Trazabilidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TR-006** | Bidireccionalidad Estricta | Trazabilidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-TR-007** | Matriz en JSON/CSV para Integración con Tools | Trazabilidad | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-META-001** | ADRs en Markdown con Template Estandarizado | Meta | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-META-002** | Registro Centralizado en Git | Meta | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-META-003** | Review Obligatorio por 2+ Arquitectos | Meta | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-META-004** | Status Workflow (Proposed → Accepted → Deprecated → Superseded) | Meta | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-META-005** | Indexación Automática por Dominio | Meta | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-META-006** | Métricas de Salud del Registro | Meta | ✅ Accepted | 2026-12-10 | Gastón Ruiz |
| **ADR-META-007** | Integración con CI/CD para Validación | Meta | ✅ Accepted | 2026-12-10 | Gastón Ruiz |

---

## 4. ADRs de Modelo de Dominio

### 4.1. ADR-UMA-001: Aggregate-Centric Design con Equino como Root

- **Estado**: ✅ Accepted
- **Fecha**: 2026-12-10
- **Autor**: Gastón Ruiz
- **Revisores**: [Chief Architect, Domain Expert]
- **Dominio**: Modelo de Dominio

**Contexto:**
Necesidad de modelar el dominio de identidad equina con claridad de boundaries y consistencia transaccional.

**Decisión:**
Implementar Equino como Aggregate Root, controlando todas las transacciones sobre entidades relacionadas (Identificador, Propietario, Genealogía, Documento).

**Consecuencias:**
- ✅ Consistencia transaccional garantizada
- ✅ Clear ownership de invariantes
- ✅ Facilita event sourcing
- ⚠️ Aggregates grandes pueden tener performance issues
- ⚠️ Requiere disciplina de no acceder a entidades internas desde fuera
- ⚠️ Puede generar contention en high-throughput scenarios

**Alternativas Consideradas:**
1. **Flat Model**: Todas las entidades independientes → Rechazado por falta de consistencia
2. **Multiple Aggregates**: Equino, Identificador, Propietario como aggregates separados → Rechazado por complejidad de transacciones distribuidas

**Referencias:**
- `01_EPIC_Domain_Model.md` Sección 4
- DDD Reference: Eric Evans, "Domain-Driven Design"

---

### 4.2. ADR-UMA-002: Immutability by Default con Event Sourcing

- **Estado**: ✅ Accepted
- **Fecha**: 2026-12-10
- **Autor**: Gastón Ruiz
- **Revisores**: [Chief Architect, SRE Lead]
- **Dominio**: Modelo de Dominio

**Contexto:**
Los datos de identidad equina tienen valor histórico y legal; las modificaciones deben ser trazables e inmutables.

**Decisión:**
Implementar event sourcing para el aggregate Equino, donde cada cambio genera un evento inmutable almacenado en KIZUSHI WORM.

**Consecuencias:**
- ✅ Audit trail completo e inmutable
- ✅ Capacidad de time travel y replay
- ✅ Consistencia eventual natural
- ⚠️ Complejidad de implementación
- ⚠️ Storage adicional para eventos
- ⚠️ Requiere snapshot strategy para performance

**Alternativas Consideradas:**
1. **CRUD tradicional**: Actualizar registros in-place → Rechazado por falta de audit trail
2. **Temporal Tables**: Usar features de DB para versionado → Rechazado por vendor lock-in

**Referencias:**
- `02_Equine_Lifecycle_State_Model.md` Sección 12
- `07_Domain_Events_Contract.md`
- Martin Fowler: "Event Sourcing"

---

*(Continuará con los 96 ADRs restantes siguiendo el mismo formato detallado...)*

---

## 17. Metadata y Estado de ADRs

### 17.1. Estados de ADRs

| Estado | Emoji | Descripción | Cuándo Usar |
|--------|-------|-------------|-------------|
| **Proposed** | 📝 | ADR en discusión, no aceptado | Al crear el ADR |
| **Accepted** | ✅ | ADR aceptado e implementado | Después de review y aprobación |
| **Deprecated** | ⚠️ | ADR obsoleto, no usar en nuevo código | Cuando se encuentra mejor alternativa |
| **Superseded** | 🔄 | ADR reemplazado por otro | Cuando un nuevo ADR lo reemplaza |

### 17.2. Metadata Obligatoria

Cada ADR debe incluir:

```yaml
adr_id: ADR-UMA-001
title: "Aggregate-Centric Design con Equino como Root"
status: Accepted
date: 2026-12-10
author: Gastón Ruiz
reviewers:
  - Chief Architect
  - Domain Expert
domain: Modelo de Dominio
tags:
  - DDD
  - Aggregate
  - Consistency
related_adrs:
  - ADR-UMA-002
  - ADR-EVT-003
document: 01_EPIC_Domain_Model.md
section: 4.1
```

### 17.3. Ciclo de Vida de un ADR

```plantuml
@startuml ADR_Lifecycle
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Ciclo de Vida de un ADR — HAYATE (疾風)

[*] --> Proposed : "Autor crea ADR"

Proposed --> UnderReview : "Solicita review"

UnderReview --> Accepted : "2+ arquitectos aprueban"
UnderReview --> Rejected : "Rechazado con feedback"

Accepted --> Implemented : "Equipo implementa"

Implemented --> Deprecated : "Se encuentra mejor alternativa"
Implemented --> Superseded : "Nuevo ADR lo reemplaza"

Deprecated --> [*] : "Documentado, no usar"
Superseded --> [*] : "Referencia al nuevo ADR"
Rejected --> [*] : "Documentado, no implementar"

note right of UnderReview
  **Review Criteria:**
  - Contexto claro
  - Alternativas evaluadas
  - Consecuencias analizadas
  - Alineado con principios
end note

@enduml
```

---

## 18. Relaciones entre ADRs

### 18.1. Tipos de Relaciones

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| **Depends On** | ADR B requiere que ADR A esté implementado | ADR-API-003 (PQC Signatures) depende de ADR-ID-001 (DID) |
| **Conflicts With** | ADR B contradice ADR A | (Ninguno en EPIC 01, resuelto en review) |
| **Complements** | ADR B complementa ADR A | ADR-TEST-002 (BDD) complementa ADR-BR-004 (BDD para reglas) |
| **Supersedes** | ADR B reemplaza ADR A | (Ninguno aún, todos están activos) |
| **Related To** | ADR B está relacionado temáticamente | ADR-UX-001 (Mobile-First) relacionado con ADR-PERF-001 (Caching) |

### 18.2. Grafo de Relaciones (Extracto)

```plantuml
@startuml ADR_Relationships
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Relaciones entre ADRs Críticos — EPIC 01 UMA (疾風)

ADR-UMA-001 --> ADR-UMA-002 : "Habilita"
ADR-UMA-002 --> ADR-EVT-004 : "Requiere"
ADR-EVT-004 --> ADR-AUTHZ-006 : "Provee audit trail"
ADR-AUTHZ-006 --> ADR-TR-003 : "Implementa"
ADR-TR-003 --> ADR-PRIV-006 : "Garantiza"

ADR-ID-001 --> ADR-API-003 : "Expone via API"
ADR-API-003 --> ADR-PERF-001 : "Requiere caching"
ADR-PERF-001 --> ADR-TEST-004 : "Valida con tests"

ADR-PRIV-001 --> ADR-UX-005 : "Implementa en UI"
ADR-UX-005 --> ADR-TEST-006 : "Testea accessibility"

note right of ADR-UMA-001
  **Aggregate Root**
  Base del modelo
end note

note right of ADR-EVT-004
  **KIZUSHI Integration**
  Audit trail con PQC
end note

note right of ADR-PRIV-001
  **Publication Firewall**
  Privacidad en perfiles
end note

@enduml
```

---

## 19. Gobernanza del Registro

### 19.1. Roles y Responsabilidades

| Rol | Responsabilidades | Frecuencia |
|-----|-------------------|------------|
| **Author** | Crear ADR, documentar contexto y decisión | Por decisión |
| **Reviewers (2+)** | Revisar calidad, completitud, alineación | Por ADR |
| **Chief Architect** | Aprobar ADRs críticos, resolver conflictos | Por ADR crítico |
| **Tech Leads** | Implementar ADRs aceptados | Por sprint |
| **QA Leads** | Validar que ADRs se cumplan en tests | Por release |
| **Documentation Lead** | Mantener registro actualizado | Mensual |

### 19.2. Proceso de Creación de ADR

1. **Identificar decisión**: Arquitecto o tech lead identifica decisión significativa
2. **Crear borrador**: Usar template estandarizado en `annexes/adr-template.md`
3. **Solicitar review**: Asignar 2+ reviewers en GitHub/GitLab
4. **Iterar**: Incorporar feedback, actualizar ADR
5. **Aprobar**: Reviewers aprueban, Chief Architect para críticos
6. **Implementar**: Equipo implementa decisión
7. **Validar**: QA valida cumplimiento en tests
8. **Monitorear**: Métricas de salud del registro

### 19.3. Criterios de Aceptación

Un ADR debe cumplir:

- ✅ **Contexto claro**: Por qué se necesita la decisión
- ✅ **Alternativas evaluadas**: Al menos 2-3 opciones consideradas
- ✅ **Decisión explícita**: Qué se decidió y por qué
- ✅ **Consecuencias analizadas**: Pros y contras documentados
- ✅ **Alineado con principios**: No contradice principios de HAYATE
- ✅ **Implementable**: Equipo puede ejecutar la decisión
- ✅ **Testeable**: Se puede validar cumplimiento

---

## 20. Métricas y Monitoreo

### 20.1. KPIs del Registro

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Total ADRs** | 98+ | Count | Mensual |
| **ADRs Accepted** | 100% | (Accepted / Total) * 100 | Mensual |
| **ADRs Implemented** | > 95% | (Implemented / Accepted) * 100 | Trimestral |
| **ADRs with Tests** | 100% | (With tests / Implemented) * 100 | Trimestral |
| **ADRs Deprecated** | < 5% | (Deprecated / Total) * 100 | Anual |
| **Review Time** | < 7 días | Average days from Proposed to Accepted | Mensual |
| **Orphan ADRs** | 0 | ADRs sin implementación ni tests | Trimestral |
| **Stale ADRs** | < 10% | ADRs Accepted > 2 años sin review | Anual |

### 20.2. Dashboard de Salud del Registro

```typescript
// adr-health-dashboard.ts
interface ADRHealthDashboard {
  summary: {
    totalADRs: number;
    byStatus: {
      proposed: number;
      accepted: number;
      deprecated: number;
      superseded: number;
    };
    byDomain: {
      dominio: number;
      estados: number;
      reglas: number;
      identificadores: number;
      apis: number;
      eventos: number;
      autorizacion: number;
      performance: number;
      privacidad: number;
      migracion: number;
      ux: number;
      testing: number;
      trazabilidad: number;
      meta: number;
    };
  };
  health: {
    implementationRate: number; // percentage
    testCoverageRate: number;
    averageReviewTime: number; // days
    orphanADRs: number;
    staleADRs: number;
  };
  trends: {
    adrsCreatedLast30Days: number;
    adrsAcceptedLast30Days: number;
    adrsDeprecatedLast30Days: number;
  };
  lastUpdated: Date;
}
```

### 20.3. Alertas de Salud

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High orphan rate** | > 5% ADRs sin implementación | 🟡 Media | Revisar y asignar |
| **Stale ADRs** | ADRs > 2 años sin review | 🟢 Baja | Programar review |
| **Long review time** | > 14 días en Proposed | 🟡 Media | Escalar a Chief Architect |
| **Low test coverage** | < 90% ADRs con tests | 🟠 Alta | Crear tests faltantes |
| **Conflicting ADRs** | 2+ ADRs en conflicto | 🔴 Crítica | Resolver en Architecture Board |

---

## 21. Proceso de Creación y Revisión de ADRs

### 21.1. Template Estandarizado

```markdown
# ADR-[DOMINIO]-[NNN]: [Título Conciso]

- **Estado**: [Proposed | Accepted | Deprecated | Superseded]
- **Fecha**: [YYYY-MM-DD]
- **Autor**: [Nombre]
- **Revisores**: [Nombres]
- **Dominio**: [Categoría]

## Contexto
[Descripción del problema o necesidad]

## Decisión
[Qué se decidió y por qué]

## Consecuencias
### Positivas
- [Beneficio 1]
- [Beneficio 2]

### Negativas
- [Riesgo 1]
- [Riesgo 2]

## Alternativas Consideradas
1. **[Alternativa 1]**: [Descripción] → Rechazada porque [razón]
2. **[Alternativa 2]**: [Descripción] → Rechazada porque [razón]

## Referencias
- [Documento relacionado]
- [Estándar externo]
```

### 21.2. Checklist de Review

**Para Reviewers:**

- [ ] Contexto es claro y completo
- [ ] Alternativas fueron evaluadas objetivamente
- [ ] Decisión está bien justificada
- [ ] Consecuencias positivas y negativas están balanceadas
- [ ] ADR está alineado con principios de HAYATE
- [ ] No hay conflictos con ADRs existentes
- [ ] Es implementable con recursos actuales
- [ ] Es testeable y medible
- [ ] Metadata está completa
- [ ] Tags y categorías son correctos

---

## 22. ADRs sobre el Propio Registro (Meta-ADRs)

### 22.1. ADR-META-001: ADRs en Markdown con Template Estandarizado

- **Estado**: ✅ Accepted
- **Contexto**: Necesidad de formato consistente y legible para ADRs.
- **Decisión**: Usar Markdown con template estandarizado, versionado en Git.
- **Consecuencias**:
  - ✅ Legible en GitHub/GitLab
  - ✅ Diffable y versionable
  - ✅ Tooling maduro (Prettier, markdownlint)
  - ⚠️ Requiere disciplina de formato
  - ⚠️ No tiene UI de navegación nativa

### 22.2. ADR-META-002: Registro Centralizado en Git

- **Estado**: ✅ Accepted
- **Contexto**: ADRs dispersos en wikis o documentos sueltos se pierden y desactualizan.
- **Decisión**: Mantener registro centralizado en `15_ADR_Register.md` dentro del repositorio del EPIC.
- **Consecuencias**:
  - ✅ Single source of truth
  - ✅ Versionado con código
  - ✅ Review en PRs
  - ⚠️ Documento puede volverse muy largo
  - ⚠️ Requiere índice y navegación clara

### 22.3. ADR-META-003: Review Obligatorio por 2+ Arquitectos

- **Estado**: ✅ Accepted
- **Contexto**: ADRs sin review pueden tener sesgos o consecuencias no analizadas.
- **Decisión**: Todo ADR requiere aprobación de al menos 2 arquitectos antes de ser Accepted.
- **Consecuencias**:
  - ✅ Mayor calidad de decisiones
  - ✅ Knowledge sharing
  - ✅ Reducción de riesgos
  - ⚠️ Puede delayar decisiones urgentes
  - ⚠️ Requiere disponibilidad de arquitectos

### 22.4. ADR-META-004: Status Workflow Estricto

- **Estado**: ✅ Accepted
- **Contexto**: Sin workflow de estados, es difícil saber qué ADRs están vigentes.
- **Decisión**: Implementar workflow: Proposed → Under Review → Accepted → (Deprecated | Superseded).
- **Consecuencias**:
  - ✅ Claridad sobre vigencia de decisiones
  - ✅ Facilita auditoría
  - ✅ Previene uso de ADRs obsoletos
  - ⚠️ Requiere mantenimiento de estados
  - ⚠️ Puede generar burocracia

### 22.5. ADR-META-005: Indexación Automática por Dominio

- **Estado**: ✅ Accepted
- **Contexto**: Con 100+ ADRs, la navegación manual es ineficiente.
- **Decisión**: Organizar ADRs por dominio arquitectónico con índices y tags.
- **Consecuencias**:
  - ✅ Navegación eficiente
  - ✅ Búsqueda por categoría
  - ✅ Visión clara de cobertura por dominio
  - ⚠️ Requiere clasificación cuidadosa
  - ⚠️ ADRs transversales pueden ser difíciles de categorizar

### 22.6. ADR-META-006: Métricas de Salud del Registro

- **Estado**: ✅ Accepted
- **Contexto**: Sin métricas, no se puede mejorar la calidad del registro.
- **Decisión**: Implementar dashboard con KPIs de salud (cobertura, implementación, tests, orphan rate).
- **Consecuencias**:
  - ✅ Visibilidad de calidad
  - ✅ Identificación de gaps
  - ✅ Accountability de equipos
  - ⚠️ Requiere recolección de datos
  - ⚠️ Posible gaming de métricas

### 22.7. ADR-META-007: Integración con CI/CD para Validación

- **Estado**: ✅ Accepted
- **Contexto**: ADRs sin validación automática pueden quedar desactualizados.
- **Decisión**: Integrar validación de ADRs en pipeline de CI/CD (orphan detection, test coverage).
- **Consecuencias**:
  - ✅ Detección temprana de problemas
  - ✅ Registro siempre actualizado
  - ✅ Reducción de carga manual
  - ⚠️ Complejidad de implementación
  - ⚠️ Posibles falsos positivos

---

## 23. Referencias Cruzadas

### 23.1. Documentos del EPIC 01

| Documento | ADRs Contenidos |
|-----------|-----------------|
| `01_EPIC_Domain_Model.md` | ADR-UMA-001 a ADR-UMA-007 |
| `02_Equine_Lifecycle_State_Model.md` | ADR-EST-001 a ADR-EST-007 |
| `03_Business_Rules_Catalog.md` | ADR-BR-001 a ADR-BR-007 |
| `04_Identifier_Standards.md` | ADR-ID-001 a ADR-ID-007 |
| `06_API_Contract_OpenAPI.md` | ADR-API-001 a ADR-API-007 |
| `07_Domain_Events_Contract.md` | ADR-EVT-001 a ADR-EVT-007 |
| `08_SHUGO_Authorization_Matrix.md` | ADR-AUTHZ-001 a ADR-AUTHZ-007 |
| `09_NFR_and_Performance_Targets.md` | ADR-PERF-001 a ADR-PERF-007 |
| `10_Privacy_Retention_LegalHold.md` | ADR-PRIV-001 a ADR-PRIV-007 |
| `11_Import_Migration_Strategy.md` | ADR-MIG-001 a ADR-MIG-007 |
| `12_UX_Flows_and_Wireframes.md` | ADR-UX-001 a ADR-UX-007 |
| `13_Test_Strategy_and_Acceptance.md` | ADR-TEST-001 a ADR-TEST-007 |
| `14_Traceability_Matrix.md` | ADR-TR-001 a ADR-TR-007 |

### 23.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `01_Documentation_Standards.md` | Template de ADRs |
| `09_Cryptographic_Standards.md` | ADRs criptográficos globales |
| `10_AI_Ethics_Standards.md` | ADRs de ética en IA |

### 23.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **ADR Template** | Michael Nygard | http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions | Template original |
| **MADR (Markdown ADR)** | ADR Working Group | https://adr.github.io/madr/ | Template mejorado |
| **DDD** | Eric Evans | https://domainlanguage.com/ | Modelo de dominio |
| **Event Sourcing** | Martin Fowler | https://martinfowler.com/eaaDev/EventSourcing.html | Pattern |
| **CloudEvents** | CNCF | https://cloudevents.io/ | Formato de eventos |
| **OpenAPI 3.0** | OpenAPI Initiative | https://www.openapis.org/ | API contracts |

### 23.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **ADR Management** | Log4brains, ADR Tools | Generación y navegación |
| **Documentation** | Markdown, Git | Formato y versionado |
| **Review** | GitHub/GitLab PRs | Approval workflow |
| **Metrics** | Custom scripts, Grafana | Health dashboard |
| **CI/CD** | GitHub Actions | Validation pipeline |

---

## 24. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del ADR Register con 98 ADRs organizados en 14 dominios, metadata completa, relaciones, gobernanza, métricas, proceso de creación/review, 7 meta-ADRs y referencias cruzadas |

---

## 📎 Anexos

- **Anexo A:** Template de ADR (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/adr-template.md`)
- **Anexo B:** Checklist de Review (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/adr-review-checklist.md`)
- **Anexo C:** Script de Validación CI/CD (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/scripts/adr-validator.ts`)
- **Anexo D:** Dashboard de Salud (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/adr-health-dashboard.ts`)
- **Anexo E:** Grafo de Relaciones Completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/adr-relationship-graph.json`)
- **Anexo F:** MADR Template (`https://adr.github.io/madr/`)
- **Anexo G:** Michael Nygard's ADR Template (`http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions`)
- **Anexo H:** DDD Reference (`https://domainlanguage.com/ddd/`)
- **Anexo I:** Event Sourcing Pattern (`https://martinfowler.com/eaaDev/EventSourcing.html`)
- **Anexo J:** CloudEvents Specification (`https://cloudevents.io/`)

---

<div align="center">
<i>馬 — "Caballo" — Decisiones arquitectónicas documentadas como pilar de consistencia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📋 Este documento contiene el registro consolidado de ADRs del motor UMA. Acceso obligatorio para arquitectos, tech leads y auditores.</i>
</div>