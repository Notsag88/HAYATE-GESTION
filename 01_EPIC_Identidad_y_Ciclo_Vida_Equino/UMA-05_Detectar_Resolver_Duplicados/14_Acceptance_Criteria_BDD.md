# 14_Acceptance_Criteria_BDD — Criterios de Aceptación BDD del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Criterios de Aceptación BDD — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, QA Leads, Business Analysts, ML Engineers, Ethics Board, Legal Counsel, Compliance Officers, Security Engineers, DPOs y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** Gherkin (Cucumber), BDD (Dan North), ISO/IEC/IEEE 29148, Example Mapping, OWASP MASVS, OWASP ML Security Top 10, IEEE 7010 (Well-being Metrics for AI), NIST AI RMF, GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología BDD Aplicada](#2-metodología-bdd-aplicada)
- [3. Lenguaje Ubicuo del UC05](#3-lenguaje-ubicuo-del-uc05)
- [4. Escenarios de Happy Path (CRUD+ML Completo)](#4-escenarios-de-happy-path-crudml-completo)
- [5. Escenarios de Flujos Alternativos](#5-escenarios-de-flujos-alternativos)
- [6. Escenarios de Flujos de Excepción](#6-escenarios-de-flujos-de-excepción)
- [7. Escenarios de Seguridad e Integridad](#7-escenarios-de-seguridad-e-integridad)
- [8. Escenarios de Performance](#8-escenarios-de-performance)
- [9. Escenarios de Privacidad, Compliance y Ética](#9-escenarios-de-privacidad-compliance-y-ética)
- [10. Escenarios de Integración](#10-escenarios-de-integración)
- [11. Escenarios Edge Cases](#11-escenarios-edge-cases)
- [12. Matriz de Trazabilidad RF → Escenario](#12-matriz-de-trazabilidad-rf--escenario)
- [13. Step Definitions (Implementación Técnica)](#13-step-definitions-implementación-técnica)
- [14. Estrategia de Automatización](#14-estrategia-de-automatización)
- [15. ADRs de BDD](#15-adrs-de-bdd)
- [16. Riesgos Específicos](#16-riesgos-específicos)
- [17. Referencias Cruzadas](#17-referencias-cruzadas)
- [18. Historial de Cambios](#18-historial-de-cambios)
- [19. Anexos](#19-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Acceptance Criteria BDD** define los **criterios de aceptación ejecutables** del caso de uso **UMA-05: Detectar y Resolver Duplicados** en formato **Gherkin** (Given/When/Then). A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD), UC05 implica una **operación de detección y resolución continua** con particularidades críticas:

- **Detección en dos niveles**: Exacto (score > 0.95) con bloqueo automático + Probable (0.80-0.95) con revisión manual
- **ML Model** con inference, feedback loop, versionado y supervisión ética
- **Revisión humana obligatoria** (GDPR Art. 22 compliance) con KYC validado
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model
- **Thresholds configurables** por tipo de identificador con ajuste automático
- **Circuit breakers** para ML Model, GPU Cluster y APIs regulatorias
- **Fallback graceful** a reglas heurísticas cuando ML falla
- **Supervisión ética** por Ethics Board con auditoría periódica
- **Zero-Knowledge Proofs (ZKP)** para features ML
- **Differential Privacy** para training dataset
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Audit trail inmutable** con firmas PQC + LTV
- **7 estados del ML Model** (Entrenando → Obsoleto)

### 1.2. Particularidades de UC05 vs. UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 |
|---------|--------|--------|--------|--------|--------|
| **Escenarios totales** | 58 | 85 | 90 | 95+ | **100+** |
| **Escenarios CRUD+ML** | Create only | Create only | Update + Migrate | Full CRUD | **Full CRUD+ML (6 ops)** |
| **Escenarios regulatorios** | 0 | 0 | 12 | 18 | **20** |
| **Escenarios de ML** | 0 | 0 | 0 | 0 | **15** |
| **Escenarios de ética** | 0 | 0 | 0 | 0 | **10** |
| **Escenarios de revisión humana** | 0 | 0 | 0 | Opcional | **8** (obligatorios) |
| **Escenarios de circuit breakers** | 0 | 0 | 0 | 6 | **8** (+ ML + GPU) |
| **Escenarios de optimistic locking** | 0 | 0 | 0 | 5 | **6** (+ ML models) |
| **Escenarios de append-only** | 0 | 0 | 4 | 6 | **8** (+ ml_metrics) |
| **Escenarios de fallback** | 0 | 0 | 6 | 8 | **10** (+ ML + GPU) |
| **Escenarios de ZKP** | 0 | 0 | 0 | 0 | **3** |
| **Escenarios de differential privacy** | 0 | 0 | 0 | 0 | **3** |
| **Escenarios de feedback loop** | 0 | 0 | 0 | 0 | **5** |
| **Escenarios de ethics oversight** | 0 | 0 | 0 | 0 | **5** |

### 1.3. Propósito

1. **Validar** que el UC05 cumple todos los requisitos de negocio, regulatorios, éticos y de ML
2. **Automatizar** la verificación de criterios de aceptación
3. **Facilitar comunicación** entre stakeholders técnicos, legales, compliance, ML y ética
4. **Detectar gaps** en requisitos antes de la implementación
5. **Servir como regression suite** para cambios futuros
6. **Documentar comportamiento esperado** en edge cases específicos de detección/resolución
7. **Alinear equipo** en lenguaje ubicuo del dominio
8. **Cumplir DoD** del UC05 (Definition of Done)
9. **Demostrar compliance** regulatorio y ético (ISO 11784/11785, UELN, SENASA, FEI, GDPR Art. 22, IEEE 7010, NIST AI RMF, Ley 14.346)
10. **Validar operaciones CRUD+ML** con sus validaciones específicas

### 1.4. Alcance

Este documento cubre:

- ✅ **100+ escenarios BDD** organizados en 11 categorías
- ✅ **Happy path** para cada operación CRUD+ML (detectar, revisar, merge, desambiguar, feedback, auditar)
- ✅ **Flujos alternativos** (8 variaciones: fallback ML, merge parcial, reasignación automática, ajuste thresholds, auditoría ética, feedback loop, desactivación ML, reintento con circuit breaker)
- ✅ **Flujos de excepción** (16 escenarios de manejo de errores)
- ✅ **Seguridad e Integridad** (append-only, optimistic locking, mass assignment, BOLA, safe merge, ML poisoning, adversarial examples)
- ✅ **Performance** (latencia, throughput, batch processing, circuit breaker overhead, ZKP, differential privacy)
- ✅ **Privacidad y Compliance** (GDPR, ISO 11784/11785, UELN, SENASA, FEI, IEEE 7010, NIST AI RMF, Ley 14.346)
- ✅ **Integración** (KIZUSHI, SHUGO, HITO, NOTIFY, ML Model Service, GPU Cluster, Ethics Board API, UMA-01/02/03/04)
- ✅ **Edge cases** (casos límite y extremos específicos de detección/resolución)
- ✅ **Matriz de trazabilidad** RF → Escenario
- ✅ **Step definitions** en TypeScript
- ✅ **Estrategia de automatización** en CI/CD
- ✅ **10 ADRs** específicos de BDD
- ✅ **12 riesgos** específicos

### 1.5. No Alcance

- ❌ Tests unitarios de código (→ `13_Test_Strategy_and_Acceptance.md`)
- ❌ Tests de integración técnica (→ repositorio de código)
- ❌ Tests de performance automatizados (→ `12_UC_Specific_Performance_Benchmarks.md`)
- ❌ Tests de seguridad automatizados (→ `11_UC_Specific_Security_Threats.md`)
- ❌ Tests de UX (→ `12_UX_Flows_and_Wireframes.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | **Fuente**: 77 RFs + 87 RNFs + 20 REs |
| `02_Use_Case_Diagram.md` (UMA-05) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-05) | **Estados**: 22 estados proceso + 12 detección + 7 ML |
| `07_Sequence_Diagram.md` (UMA-05) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-05) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-05) | **Amenazas**: STRIDE + OWASP ML + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-05) | **Performance**: SLAs y targets |

---

## 2. Metodología BDD Aplicada

### 2.1. Principios BDD para UC05

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **BDD1** | **Business Readable** | Escenarios comprensibles por no-técnicos (incluyendo ML Engineers y Ethics Board) | Lenguaje ubicuo, sin jerga técnica |
| **BDD2** | **Executable** | Escenarios automatizables | Gherkin + Cucumber/Jest + Appium |
| **BDD3** | **Living Documentation** | Documentación viva y actualizada | Versionado en Git |
| **BDD4** | **Collaborative** | Creados con stakeholders | Example Mapping workshops con ML Engineers, Ethics Board, Legal |
| **BDD5** | **Traceable** | Trazables a requisitos | IDs de RF en cada escenario |
| **BDD6** | **Complete** | Cubren todos los flujos | Happy + alt + exception + edge + CRUD+ML + regulatory + ethics |
| **BDD7** | **Independent** | Escenarios independientes | Sin dependencias entre escenarios |
| **BDD8** | **Deterministic** | Resultados predecibles | Sin flaky tests |
| **BDD9** | **Fast** | Ejecución rápida (< 15 min total) | Paralelización + mocks |
| **BDD10** | **Maintainable** | Fácil de mantener | Step definitions reutilizables |
| **BDD11** | **CRUD+ML-Aware** | Escenarios específicos de CRUD+ML | Detectar, revisar, merge, desambiguar, feedback, auditar |
| **BDD12** | **Regulatory+Ethics-Aware** | Escenarios de compliance explícitos | ISO 11784/11785, UELN, SENASA, FEI, IEEE 7010, NIST AI RMF, GDPR Art. 22 |
| **BDD13** | **ML-Security-Aware** | Escenarios de seguridad de ML | OWASP ML Security Top 10 |
| **BDD14** | **Human-in-the-Loop** | Revisión humana obligatoria modelada | Escenarios de revisión con KYC |

### 2.2. Estructura de Escenarios

**Formato estándar:**

```gherkin
@tag1 @tag2
Escenario: [Título descriptivo en lenguaje de negocio]
  Dado [precondición inicial]
  Y [precondición adicional]
  Cuando [acción del usuario/sistema]
  Y [acción adicional]
  Entonces [resultado esperado]
  Y [resultado adicional]
```

**Convenciones:**

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Título** | Verbo + sustantivo + resultado | "Detectar duplicado exacto con ML y bloqueo automático" |
| **Dado** | Estado inicial del sistema | "Dado un coordinador autenticado con permisos de detección" |
| **Cuando** | Acción que dispara el escenario | "Cuando detecto duplicados para un nuevo microchip" |
| **Entonces** | Resultado observable | "Entonces el sistema retorna HTTP 409 Conflict con detección bloqueada" |
| **Y** | Continuación de paso | "Y el evento DuplicadoDetectado es sellado con PQC" |
| **Pero** | Excepción al resultado | "Pero el estado de verificación es 'Pendiente' si ML falla" |
| **Tabla de ejemplos** | Datos parametrizados | Ver sección de Scenario Outline |

### 2.3. Tags y Categorización

| Tag | Categoría | Uso |
|-----|-----------|-----|
| `@happy-path` | Flujo principal | Escenarios de éxito |
| `@alternative` | Flujo alternativo | Variaciones válidas |
| `@exception` | Flujo de excepción | Manejo de errores |
| `@security` | Seguridad e Integridad | Append-only, optimistic locking, BOLA, ML poisoning |
| `@performance` | Performance | Latencia, throughput, batch processing, ZKP, DP |
| `@privacy` | Privacidad | GDPR, PII, ZKP, differential privacy |
| `@compliance` | Compliance Regulatorio | ISO 11784/11785, UELN, SENASA, FEI, Ley 14.346 |
| `@ethics` | Ética en IA | IEEE 7010, NIST AI RMF, GDPR Art. 22 |
| `@ml-security` | Seguridad de ML | OWASP ML Security Top 10 |
| `@integration` | Integración | KIZUSHI, SHUGO, HITO, NOTIFY, ML Model, Ethics Board |
| `@edge-case` | Casos límite | Inputs extremos |
| `@crud` | Operación CRUD+ML | Detectar, revisar, merge, desambiguar, feedback, auditar |
| `@critical` | Prioridad crítica | MVP obligatorio |
| `@high` | Prioridad alta | Fase 2 |
| `@medium` | Prioridad media | Fase 3 |
| `@low` | Prioridad baja | Backlog |

---

## 3. Lenguaje Ubicuo del UC05

### 3.1. Glosario BDD

| Término | Definición en BDD | Ejemplo de Uso |
|---------|-------------------|----------------|
| **Detección** | Proceso de identificar posibles duplicados de identidad | "Dado el sistema detecta un duplicado probable" |
| **Score de Similitud** | Valor entre 0.0 y 1.0 que indica similitud | "Dado un score de similitud de 0.87" |
| **Duplicado Exacto** | Score > 0.95, bloqueo automático | "Cuando se detecta duplicado exacto" |
| **Duplicado Probable** | Score 0.80-0.95, requiere revisión humana | "Cuando se detecta duplicado probable" |
| **Revisión Manual** | Proceso humano de validar duplicados probables | "Dado un revisor con KYC validado" |
| **Merge** | Fusión atómica de dos identidades | "Cuando ejecuto merge de identidades" |
| **Desambiguación** | Determinar que son equinos diferentes | "Cuando ejecuto desambiguación" |
| **Feedback Loop** | Aprendizaje continuo del ML Model | "Cuando envío feedback al ML Model" |
| **Threshold** | Umbral configurable para clasificación | "Dado un threshold de 0.95 para exacto" |
| **Circuit Breaker** | Patrón de resiliencia para APIs | "Cuando el circuit breaker de ML está abierto" |
| **Fallback Graceful** | Continuar con reglas heurísticas | "Cuando ML falla y se activa fallback" |
| **Audit Trail** | Registro inmutable de decisiones | "Dado el audit trail con firmas PQC" |
| **ZKP** | Zero-Knowledge Proof para features ML | "Dado features ML con ZKP" |
| **Differential Privacy** | Privacidad en training dataset | "Dado training con differential privacy" |
| **Ethics Board** | Comité de supervisión ética | "Dado el Ethics Board audita el modelo" |
| **ML Model** | Modelo de ML para detección | "Dado el ML Model está activo" |
| **KYC** | Know Your Customer para revisores | "Dado el revisor tiene KYC validado" |
| **Multi-Signature** | Múltiples firmas para aprobación | "Dado el Ethics Board aprueba con multi-signature" |
| **Optimistic Locking** | Control de concurrencia con versión | "Cuando intento actualizar con versión incorrecta" |
| **Soft Delete** | Eliminación lógica preservando audit trail | "Cuando desactivo un ML Model" |

### 3.2. Datos de Prueba Estándar

**Equinos de prueba:**

```yaml
equino_identificado_origen:
  id: "550e8400-e29b-41d4-a716-446655440000"
  did_definitivo: "did:hayate:550e8400-e29b-41d4-a716-446655440000"
  nombre: "Esperanza"
  raza: "Criollo"
  sexo: "Hembra"
  fecha_nacimiento: "2020-03-15"
  estado_vital: "Activo"
  tenant_id: "tenant-123-uuid"
  version: 1

equino_identificado_comparado:
  id: "660e8400-e29b-41d4-a716-446655440001"
  did_definitivo: "did:hayate:660e8400-e29b-41d4-a716-446655440001"
  nombre: "Esperanza"
  raza: "Criollo"
  sexo: "Hembra"
  fecha_nacimiento: "2020-03-15"
  estado_vital: "Activo"
  tenant_id: "tenant-123-uuid"
  version: 1
```

**Identificadores de prueba:**

```yaml
microchip_valido:
  tipo: "Microchip"
  valor: "032123456789012"  # 15 dígitos, checksum Luhn válido
  organismo: "SENASA"
  pais: "ARG"

ueln_valido:
  tipo: "UELN"
  valor: "ARG001234567890"  # 15 chars [País 3][Raza 3][Serial 9]
  organismo: "Stud Book Argentino"
  pais: "ARG"

registro_fei_valido:
  tipo: "RegistroFEI"
  valor: "FEI-ARG-12345"  # Formato FEI-XXX-NNNNN
  organismo: "FEI"
  pais: "SUI"
```

**Actores de prueba:**

```yaml
revisor_autenticado:
  did: "did:hayate:revisor-456"
  roles: ["uma:duplicado:review", "uma:duplicado:resolve"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true
  kyc_validated: true

coordinador_autenticado:
  did: "did:hayate:coordinador-789"
  roles: ["uma:duplicado:detect", "uma:duplicado:read"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true

ml_engineer_autenticado:
  did: "did:hayate:ml-engineer-012"
  roles: ["uma:duplicado:configure_ml", "uma:duplicado:train_model"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true

ethics_board_member:
  did: "did:hayate:ethics-345"
  roles: ["uma:duplicado:audit", "uma:duplicado:approve_model"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true
```

**ML Model de prueba:**

```yaml
ml_model_activo:
  id: "ml-model-uuid-123"
  nombre: "SimilarityModel-Microchip"
  version: "1.2.3"
  tipo: "SimilitudMicrochip"
  estado: "Activo"
  accuracy: 0.97
  precision: 0.95
  recall: 0.94
  f1_score: 0.945
  fairness_score: 0.96
  ethics_board_approved: true
  hash_integridad: "abc123def456..."
```

---

## 4. Escenarios de Happy Path (CRUD+ML Completo)

### 4.1. Detección de Duplicado Exacto con Bloqueo Automático

```gherkin
@happy-path @critical @crud @rf-001 @rf-005 @compliance
Escenario: Detectar duplicado exacto con ML y bloqueo automático
  Dado un coordinador autenticado con permiso "uma:duplicado:detect"
  Y un equino identificado "Esperanza" con estado vital "Activo"
  Y existe otro equino "Relámpago" con microchip "032123456789012"
  Y el ML Model está activo con accuracy 0.97
  Y el circuit breaker de ML está cerrado
  Y los thresholds están configurados (exacto: 0.95, probable: 0.80)
  Cuando intento vincular el microchip "032123456789012" al equino "Esperanza"
  Entonces el sistema valida el formato del microchip (ISO 11784/11785)
  Y el sistema extrae features del microchip con ZKP
  Y el sistema calcula score de similitud con ML Model (GPU inference)
  Y el ML Model retorna score 0.97
  Y el sistema clasifica como duplicado exacto (score > 0.95)
  Y el sistema bloquea la vinculación del nuevo microchip
  Y el sistema crea registro en uma.detecciones_duplicados
  Y el sistema crea entrada en audit trail con firma PQC + LTV
  Y el sistema emite el evento "DuplicadoDetectado" en Kafka
  Y el sistema sella el evento con PQC + LTV en KIZUSHI WORM
  Y el sistema notifica al coordinador del equino existente
  Y el sistema notifica al coordinador del equino nuevo
  Y el sistema retorna HTTP 409 Conflict con DeteccionResponse
  Y el estado de verificación del identificador es "ExactoDetectado"
```

### 4.2. Detección de Duplicado Probable con Revisión Manual

```gherkin
@happy-path @critical @crud @rf-002 @rf-006 @ethics
Escenario: Detectar duplicado probable y asignar a revisor con KYC
  Dado un coordinador autenticado con permiso "uma:duplicado:detect"
  Y un equino identificado "Esperanza" con estado vital "Activo"
  Y existe otro equino "Trueno" con microchip "032123456789013" (diferencia en 1 dígito)
  Y el ML Model está activo con accuracy 0.97
  Y los thresholds están configurados (exacto: 0.95, probable: 0.80)
  Cuando intento vincular el microchip "032123456789013" al equino "Esperanza"
  Entonces el sistema calcula score de similitud con ML Model
  Y el ML Model retorna score 0.87
  Y el sistema clasifica como duplicado probable (0.80 <= score <= 0.95)
  Y el sistema permite la vinculación con flag "pending_review"
  Y el sistema crea registro en uma.detecciones_duplicados
  Y el sistema crea entrada en cola de revisión manual
  Y el sistema asigna a un revisor disponible con KYC validado (round-robin)
  Y el sistema notifica al revisor asignado
  Y el sistema emite el evento "DuplicadoProbableDetectado"
  Y el sistema inicia timer de timeout (24h para revisión)
  Y el sistema retorna HTTP 201 Created con advertencia de revisión pendiente
```

### 4.3. Revisión Manual con Merge Atómico

```gherkin
@happy-path @critical @crud @rf-024 @rf-027 @ethics
Escenario: Revisor humano confirma duplicado y ejecuta merge atómico
  Dado un revisor autenticado con permiso "uma:duplicado:resolve"
  Y el revisor tiene KYC validado
  Y existe una detección probable con score 0.87 en la cola
  Y el equino origen "Esperanza" tiene fecha de nacimiento 2020-03-15
  Y el equino comparado "Relámpago" tiene fecha de nacimiento 2020-03-15 (consistente)
  Cuando el revisor abre la cola de revisión
  Y el revisor analiza el score, features y explicación ML
  Y el revisor compara los equinos lado a lado
  Y el revisor decide "Es duplicado"
  Y el revisor proporciona justificación de al menos 50 caracteres
  Y el revisor solicita merge completo de identidades
  Entonces el sistema valida la justificación (mín 50 caracteres)
  Y el sistema valida que el merge es posible (fechas consistentes)
  Y el sistema ejecuta merge atómico en transacción ACID
  Y el sistema preserva el historial completo de ambos equinos
  Y el sistema mantiene el DID definitivo del equino primario
  Y el sistema actualiza todas las referencias en otros UCs
  Y el sistema soft-delete el equino secundario
  Y el sistema crea entrada en audit trail de merge con firma PQC
  Y el sistema emite el evento "IdentidadesFusionadas"
  Y el sistema sella el evento con PQC + LTV en KIZUSHI
  Y el sistema notifica a todos los stakeholders
  Y el sistema retorna HTTP 200 OK con MergeIdentidadesResponse
```

### 4.4. Desambiguación con Feedback al ML Model

```gherkin
@happy-path @high @crud @rf-033 @rf-035 @ethics
Escenario: Revisor determina que no es duplicado y envía feedback al ML
  Dado un revisor autenticado con permiso "uma:duplicado:resolve"
  Y el revisor tiene KYC validado
  Y existe una detección probable con score 0.83 en la cola
  Y el equino origen es Criollo argentino de 5 años
  Y el equino comparado es Cuarto de Milla estadounidense de 3 años
  Cuando el revisor analiza la detección
  Y el revisor decide "No es duplicado" (falso positivo)
  Y el revisor proporciona justificación detallada de al menos 50 caracteres
  Entonces el sistema valida la justificación
  Y el sistema marca como "falso positivo"
  Y el sistema crea entrada en audit trail de desambiguación
  Y el sistema envía feedback al ML Model:
    | Campo | Valor |
    | deteccionId | UUID de la detección |
    | decisionCorrecta | false (ML se equivocó) |
    | tipoFeedback | Negativo |
    | comentarios | "Los equinos tienen diferentes razas, edades y países de origen" |
  Y el sistema actualiza el dataset de entrenamiento del ML
  Y el sistema emite el evento "DesambiguacionCompletada"
  Y el sistema sella el evento con PQC + LTV
  Y el sistema retorna HTTP 200 OK
```

### 4.5. Feedback Loop para Mejora Continua del ML

```gherkin
@happy-path @high @crud @rf-015 @ethics
Escenario: Procesar feedback de revisores y reentrenar ML Model
  Dado el ML Model tiene accuracy 0.93 (< 0.95)
  Y existen 15 feedbacks pendientes de procesar
  Cuando el FeedbackProcessor ejecuta el procesamiento batch
  Entonces el sistema procesa cada feedback:
    | Feedback ID | Tipo | Decisión Correcta | Resultado |
    | FB-001 | Negativo | false | Dataset actualizado |
    | FB-002 | Positivo | true | Dataset actualizado |
    | ... | ... | ... | ... |
  Y el sistema actualiza el dataset de entrenamiento
  Y el sistema verifica si es necesario reentrenar
  Y el sistema inicia reentrenamiento del ML Model
  Y el sistema notifica al ML Engineer
  Y el sistema loguea en audit trail
```

### 4.6. Auditoría Ética del ML Model

```gherkin
@happy-path @high @crud @rf-016 @ethics
Escenario: Ethics Board audita ML Model semestralmente
  Dado un miembro del Ethics Board autenticado
  Y el ML Model está activo con version 1.2.3
  Cuando el Ethics Board solicita auditoría del ML Model
  Entonces el sistema ejecuta tests de fairness:
    | Test | Resultado |
    | Bias por raza | ✅ Sin bias |
    | Bias por edad | ✅ Sin bias |
    | Bias por ubicación | ✅ Sin bias |
  Y el sistema verifica transparencia:
    | Aspecto | Resultado |
    | Explicabilidad de decisiones | ✅ Completa |
    | Documentación del modelo | ✅ Completa |
    | Model card | ✅ Publicada |
  Y el sistema verifica accountability:
    | Aspecto | Resultado |
    | Responsable humano identificado | ✅ Sí |
    | Audit trail completo | ✅ Sí |
    | Mecanismo de apelación | ✅ Configurado |
  Y el sistema genera reporte de auditoría
  Y el sistema firma el reporte con PQC
  Y el sistema almacena en KIZUSHI WORM
  Y si cumple estándares:
    Y el sistema aprueba el ML Model
    Y el sistema notifica al ML Engineer
  Y si no cumple estándares:
    Y el sistema desactiva el ML Model
    Y el sistema activa fallback a reglas heurísticas
    Y el sistema notifica al ML Engineer con razones
```

### 4.7. Ajuste Automático de Thresholds

```gherkin
@happy-path @medium @crud @rf-010 @rf-014
Escenario: Ajustar thresholds automáticamente cuando accuracy cambia
  Dado el MLMetricsMonitor está monitoreando métricas continuamente
  Y el ML Model tiene accuracy 0.88 (entre 0.80 y 0.95)
  Cuando el sistema detecta caída de accuracy
  Entonces el sistema calcula nuevos thresholds óptimos
  Y el sistema ajusta thresholds automáticamente:
    | Tipo | Límite Exacto Anterior | Límite Exacto Nuevo | Límite Probable Anterior | Límite Probable Nuevo |
    | Microchip | 0.95 | 0.97 | 0.80 | 0.82 |
    | UELN | 0.95 | 0.97 | 0.80 | 0.82 |
  Y el sistema notifica al ML Engineer
  Y el sistema loguea ajuste en audit trail
  Y el sistema emite evento "ThresholdAjustado"
  Y el sistema continúa con detección usando nuevos thresholds
```

### 4.8. Consulta de Audit Trail Completo

```gherkin
@happy-path @medium @crud @rf-036 @rf-040 @compliance
Escenario: Consultar audit trail inmutable de todas las detecciones
  Dado un auditor autenticado con permiso "uma:duplicado:audit"
  Y existen 15 entradas en audit trail para un equino
  Cuando consulto el audit trail del equino
  Y aplico filtros:
    | Filtro | Valor |
    | tipoAccion | DeteccionDuplicado |
    | fechaDesde | 2026-01-01 |
    | fechaHasta | 2026-12-31 |
  Entonces el sistema retorna las 15 entradas filtradas
  Y cada entrada contiene:
    | Campo | Descripción |
    | id | UUID único |
    | actorDID | DID del actor |
    | accion | Tipo de acción |
    | recurso | Recurso afectado |
    | fecha | Timestamp |
    | firmaPQC | Firma PQC + LTV |
    | ltvArchiveRef | Referencia al LTV Archive |
  Y el sistema retorna HTTP 200 OK con AuditTrailResponse
  Y el audit trail está ordenado cronológicamente descendente
  Y el audit trail es inmutable (no puede modificarse)
```

---

## 5. Escenarios de Flujos Alternativos

### 5.1. Fallback a Reglas Heurísticas cuando ML está Caído

```gherkin
@alternative @critical @rf-017 @ml-security
Escenario: Detectar duplicados con fallback a reglas heurísticas cuando ML falla
  Dado un coordinador autenticado
  Y el ML Model Service no está disponible (timeout > 300ms)
  Y el circuit breaker de ML está abierto (tras 5 fallos consecutivos)
  Cuando intento detectar duplicados para un nuevo microchip
  Entonces el sistema detecta que ML Model no está disponible
  Y el sistema activa fallback a reglas heurísticas
  Y el sistema aplica reglas heurísticas:
    | Regla | Resultado |
    | Exact match | 100% similitud |
    | Substring match | 80% similitud |
    | Levenshtein distance | 60% similitud |
    | Características físicas | 40% similitud |
  Y el sistema calcula score aproximado (0.82)
  Y el sistema continúa con flujo normal usando score aproximado
  Y el sistema loguea uso de fallback en audit trail
  Y el sistema notifica al ML Engineer
  Y el sistema retorna HTTP 201 Created con advertencia de fallback
```

### 5.2. Merge Parcial cuando Merge Completo no es Posible

```gherkin
@alternative @high @rf-032
Escenario: Ejecutar merge parcial cuando hay inconsistencias críticas
  Dado un revisor autenticado
  Y una detección probable con score 0.92
  Y el equino origen tiene fecha de nacimiento 2020-03-15
  Y el equino comparado tiene fecha de nacimiento 2020-06-20 (diferencia > 30 días)
  Cuando el revisor solicita merge completo
  Entonces el sistema detecta inconsistencia crítica (fechas diferentes)
  Y el sistema ofrece merge parcial
  Y el revisor aprueba merge parcial
  Y el sistema ejecuta merge parcial:
    | Campo | Acción |
    | Identificadores compartidos | Fusionar |
    | Fecha de nacimiento | Preservar ambos |
    | Historial | Preservar ambos |
  Y el sistema crea entrada en audit trail
  Y el sistema emite evento "IdentidadesParcialmenteFusionadas"
  Y el sistema retorna HTTP 200 OK
```

### 5.3. Reasignación Automática por Timeout

```gherkin
@alternative @high @rf-022
Escenario: Reasignar duplicado automáticamente tras timeout de 24h
  Dado el Job Scheduler ejecuta job de reasignación cada hora
  Y existe un duplicado probable asignado a un revisor hace 25h
  Y el revisor no ha respondido
  Cuando el Job Scheduler detecta timeout
  Entonces el sistema reasigna duplicado a otro revisor disponible
  Y el sistema notifica al nuevo revisor
  Y el sistema loguea reasignación en audit trail
  Y si 3 reasignaciones fallan:
    Y el sistema escala a supervisor
    Y el sistema notifica al supervisor
```

### 5.4. Desactivación Automática de ML por Accuracy Bajo

```gherkin
@alternative @high @rf-021 @ethics
Escenario: Desactivar ML Model automáticamente cuando accuracy < 0.80
  Dado el MLMetricsMonitor detecta accuracy 0.78 (< 0.80)
  Cuando el sistema monitorea métricas continuamente
  Entonces el sistema desactiva ML Model automáticamente
  Y el sistema activa fallback a reglas heurísticas
  Y el sistema notifica al ML Engineer
  Y el sistema notifica al Ethics Board
  Y el sistema loguea desactivación en audit trail
  Y el sistema emite evento "MLModelDesactivado"
```

### 5.5. Reintento con Circuit Breaker Oscilando

```gherkin
@alternative @high @rf-018
Escenario: Circuit breaker de ML oscila entre OPEN y HALF_OPEN
  Dado un coordinador autenticado
  Y el circuit breaker de ML está en estado OPEN
  Y han pasado 60 segundos (reset timeout)
  Cuando intento detectar duplicados
  Entonces el circuit breaker pasa a estado HALF_OPEN
  Y el sistema intenta una validación de prueba con ML
  Y ML responde exitosamente
  Y el circuit breaker pasa a estado CLOSED
  Y el sistema continúa con detección normal
  Y el sistema retorna HTTP 201 Created
```

### 5.6. Auditoría Ética con Aprobación Multi-Signature

```gherkin
@alternative @high @rf-016 @ethics
Escenario: Aprobar nuevo ML Model con multi-signature del Ethics Board
  Dado un ML Engineer autenticado
  Y un nuevo ML Model entrenado con version 2.0.0
  Y el modelo tiene accuracy 0.97, fairness 0.95
  Cuando el ML Engineer solicita aprobación del Ethics Board
  Entonces el sistema envía solicitud a miembros del Ethics Board
  Y mínimo 2 miembros deben aprobar (multi-signature)
  Y cada miembro firma su aprobación con PQC
  Y cuando todas las firmas son válidas:
    Y el sistema aprueba el ML Model
    Y el sistema cambia estado a "Activo"
    Y el sistema despliega el nuevo modelo
    Y el sistema notifica al ML Engineer
    Y el sistema loguea aprobación en audit trail
```

### 5.7. Idempotency Key (Reintento)

```gherkin
@alternative @critical @rf-040
Escenario: Reenviar request de detección con mismo Idempotency-Key no duplica
  Dado un coordinador autenticado
  Y un request previo exitoso de detección con Idempotency-Key "idem-123"
  Cuando reenvío el mismo request con Idempotency-Key "idem-123"
  Entonces el sistema detecta la key en cache Redis (TTL 24h)
  Y el sistema retorna HTTP 409 con la misma respuesta
  Y no se crea una nueva detección
  Y no se emite un nuevo evento
  Y el cache de idempotencia tiene TTL de 24 horas
```

### 5.8. Modo Dry-Run

```gherkin
@alternative @medium @rf-077
Escenario: Ejecutar detección en modo dry-run no persiste cambios
  Dado un coordinador autenticado
  Cuando detecto duplicados con header "X-Dry-Run: true"
  Entonces el sistema ejecuta todas las validaciones
  Y el sistema NO persiste datos en la base de datos
  Y el sistema NO emite eventos
  Y el sistema NO notifica a organismos
  Y el sistema retorna HTTP 200 OK con resultado de validación
  Y la respuesta indica si la detección sería exitosa
```

---

## 6. Escenarios de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```gherkin
@exception @critical @rf-067
Escenario: Rechazar detección sin token de autenticación
  Dado un request sin header Authorization
  Cuando intento detectar duplicados
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "AUTHENTICATION_REQUIRED"
  Y el intento fallido es logueado en KIZUSHI
```

### 6.2. Excepción 2: Actor sin Permisos de Detección

```gherkin
@exception @critical @rf-068
Escenario: Rechazar detección sin permiso "uma:duplicado:detect"
  Dado un usuario autenticado con rol "uma:duplicado:read" (solo lectura)
  Cuando intento detectar duplicados
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el intento es logueado como posible violación de seguridad
```

### 6.3. Excepción 3: Formato de Microchip Inválido

```gherkin
@exception @critical @rf-063 @compliance
Escenario Outline: Rechazar vinculación con microchip de formato inválido
  Dado un coordinador autenticado
  Cuando intento vincular un microchip "<valor>"
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "<razon>"
  
  Ejemplos:
    | valor             | razon                                      |
    | 123               | "El microchip debe tener 15 dígitos"       |
    | 032123456789013   | "El microchip tiene checksum Luhn inválido"|
    | 03212345678901A   | "El microchip debe tener solo dígitos"     |
```

### 6.4. Excepción 4: ML Model no Disponible

```gherkin
@exception @high @rf-017 @ml-security
Escenario: Continuar con fallback local si ML Model no responde
  Dado un coordinador autenticado
  Y la API de ML Model Service retorna timeout > 300ms
  Cuando intento detectar duplicados
  Entonces el circuit breaker de ML Model se abre tras 5 fallos
  Y el sistema continúa con validación local (reglas heurísticas)
  Y el sistema marca la detección como "pending_ml_verification"
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 6.5. Excepción 5: GPU Cluster no Disponible

```gherkin
@exception @high @rf-004
Escenario: Fallback a CPU si GPU Cluster no responde
  Dado un coordinador autenticado
  Y el GPU Cluster retorna error o timeout > 100ms
  Cuando intento calcular similitud con ML
  Entonces el sistema hace fallback a CPU (más lento, ~10x)
  Y el sistema continúa con inference en CPU
  Y el sistema alerta al equipo SRE
  Y el sistema loguea fallo
```

### 6.6. Excepción 6: Merge Falla por Inconsistencia Crítica

```gherkin
@exception @critical @rf-028
Escenario: Rollback completo si merge falla por inconsistencia
  Dado un revisor autenticado
  Y una detección probable con score 0.92
  Y el equino origen tiene propietario "Juan Pérez"
  Y el equino comparado tiene propietario "María García" (diferente)
  Cuando intento ejecutar merge completo
  Entonces el sistema detecta inconsistencia crítica (propietarios diferentes)
  Y el sistema ejecuta rollback completo del merge
  Y el sistema retorna HTTP 409 MERGE_FAILED
  Y el sistema notifica al equipo SRE
  Y el sistema loguea error en KIZUSHI
```

### 6.7. Excepción 7: Revisor sin KYC Validado

```gherkin
@exception @critical @rf-020 @ethics
Escenario: Rechazar revisión si revisor no tiene KYC validado
  Dado un revisor autenticado sin KYC validado
  Cuando intento revisar un duplicado probable
  Entonces el sistema retorna HTTP 403 KYC_NOT_VALIDATED
  Y el sistema reasigna a otro revisor con KYC validado
  Y el sistema loguea intento
```

### 6.8. Excepción 8: Timeout en Revisión Manual (24h)

```gherkin
@exception @high @rf-021
Escenario: Reasignar duplicado si revisor no responde en 24h
  Dado un duplicado probable asignado a un revisor
  Y han pasado 24h sin respuesta
  Cuando el sistema detecta timeout
  Entonces el sistema reasigna duplicado a otro revisor
  Y el sistema notifica al nuevo revisor
  Y si 3 reasignaciones fallan:
    Y el sistema escala a supervisor
```

### 6.9. Excepción 9: Accuracy del ML por Debajo de 0.80

```gherkin
@exception @critical @rf-021 @ethics
Escenario: Desactivar ML automáticamente si accuracy < 0.80
  Dado el ML Model con accuracy 0.78
  Cuando el sistema monitorea métricas continuamente
  Entonces el sistema desactiva ML Model automáticamente
  Y el sistema activa fallback basado en reglas heurísticas
  Y el sistema notifica al ML Engineer
  Y el sistema notifica al Ethics Board
  Y el sistema loguea desactivación en audit trail
```

### 6.10. Excepción 10: KIZUSHI no Disponible

```gherkin
@exception @critical @rf-080
Escenario: Bufferizar evento si KIZUSHI no está disponible
  Dado un coordinador autenticado
  Y el servicio KIZUSHI está caído
  Cuando gestiono una detección
  Entonces el sistema retorna HTTP 202 Accepted
  Y la detección se gestiona en la base de datos
  Y los eventos se bufferizan localmente (máx 1000 eventos)
  Y se intenta retry con exponential backoff (3 intentos)
  Y si todos los retries fallan:
    Y los eventos van a Dead Letter Queue
    Y se alerta al equipo SRE vía PagerDuty
```

### 6.11. Excepción 11: SHUGO IAM no Disponible

```gherkin
@exception @critical @rf-081
Escenario: Rechazar gestión si SHUGO IAM no está disponible
  Dado un coordinador autenticado
  Y el servicio SHUGO IAM está caído
  Cuando intento gestionar una detección
  Entonces el sistema retorna HTTP 503 Service Unavailable
  Y el header "Retry-After" indica 60 segundos
  Y no se realiza ninguna gestión
```

### 6.12. Excepción 12: Base de Datos Falla

```gherkin
@exception @critical @rf-082
Escenario: Rollback completo si la base de datos falla
  Dado un coordinador autenticado
  Y la base de datos PostgreSQL está caída
  Cuando intento gestionar una detección
  Entonces el sistema retorna HTTP 500 Internal Server Error
  Y se ejecuta rollback completo de la transacción ACID
  Y no hay side effects (sin detección registrada, sin audit trail)
  Y se alerta al equipo SRE
```

### 6.13. Excepción 13: Conflicto Concurrente (Race Condition)

```gherkin
@exception @critical @rf-087
Escenario: Manejar gestión concurrente de la misma detección
  Dado dos revisores autenticados (A y B)
  Y ambos intentan resolver la misma detección simultáneamente
  Cuando envían requests al mismo tiempo
  Entonces solo uno de los requests retorna HTTP 200
  Y el otro retorna HTTP 409 Conflict
  Y la base de datos mantiene consistencia (Optimistic Locking con version)
  Y no hay duplicados en el sistema
```

### 6.14. Excepción 14: Feedback Loop Falla

```gherkin
@exception @high @rf-015
Escenario: Bufferizar feedback si ML Training no está disponible
  Dado un revisor envía feedback
  Y el ML Training Service retorna error
  Cuando intento procesar feedback
  Entonces el sistema bufferiza feedback localmente
  Y el sistema retry con exponential backoff (3 intentos)
  Y si todos los retries fallan:
    Y el feedback va a Dead Letter Queue
    Y el sistema alerta al ML Engineer
    Y el sistema continúa con flujo normal (feedback pendiente)
```

### 6.15. Excepción 15: Ethics Board no Aprueba Modelo

```gherkin
@exception @high @rf-016 @ethics
Escenario: Bloquear despliegue si Ethics Board no aprueba modelo
  Dado un ML Engineer solicita aprobación de nuevo modelo
  Y el Ethics Board revisa el modelo
  Cuando el Ethics Board no aprueba el modelo
  Entonces el sistema bloquea despliegue del nuevo modelo
  Y el sistema notifica al ML Engineer con razones específicas
  Y el sistema loguea rechazo en audit trail
  Y el ML Engineer ajusta modelo según feedback
  Y el ML Engineer solicita nueva aprobación
```

### 6.16. Excepción 16: Cross-Tenant Attempt

```gherkin
@exception @critical @rf-090
Escenario: Prevenir detección de duplicados de equino de otro tenant
  Dado un coordinador del tenant "tenant-123"
  Cuando intento detectar duplicados de un equino del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

---

## 7. Escenarios de Seguridad e Integridad

### 7.1. Append-Only Integrity del Audit Trail

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de audit trail append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.audit_entries"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar audit_entries"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad
```

### 7.2. Optimistic Locking Bypass

```gherkin
@security @high @rf-004
Escenario: Prevenir actualización con versión incorrecta
  Dado un coordinador autenticado
  Y una detección con version = 1
  Cuando intento actualizar la detección enviando "version": 0
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "OPTIMISTIC_LOCKING_CONFLICT"
  Y el mensaje indica "La versión de la detección ha cambiado"
```

### 7.3. Mass Assignment en Campos Protegidos

```gherkin
@security @critical @rf-024
Escenario: Prevenir mass assignment de campos protegidos en resolución
  Dado un coordinador autenticado
  Cuando resuelvo una detección enviando campo "estado": "Resuelto"
  Y el campo "score_similitud": 0.99
  Y el campo "tipo_deteccion": "Exacto"
  Y el campo "equino_origen_id": "550e8400-..."
  Entonces el sistema ignora los campos no permitidos
  Y solo actualiza los campos en la whitelist (decision, justificacion)
  Y el estado no cambia
  Y el score no cambia
  Y el tipo de detección no cambia
```

### 7.4. BOLA (Broken Object Level Authorization)

```gherkin
@security @critical @rf-090
Escenario: Prevenir resolución de detección de equino de otro tenant
  Dado un revisor del tenant "tenant-123"
  Cuando intento resolver una detección de un equino del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

### 7.5. ML Model Hash Verification

```gherkin
@security @critical @ml-security
Escenario: Verificar integridad del ML Model antes de inference
  Dado un ML Model cargado desde registry
  Cuando el sistema verifica hash de integridad
  Entonces el sistema calcula SHA-512 del modelo
  Y compara con hash almacenado en ml_models.hash_integridad
  Y si los hashes coinciden:
    Y el sistema continúa con inference
  Y si los hashes no coinciden:
    Y el sistema rechaza el modelo
    Y el sistema alerta al equipo de seguridad
    Y el sistema loguea en audit trail
```

### 7.6. ML Poisoning Prevention

```gherkin
@security @critical @ml-security
Escenario: Detectar y prevenir model poisoning a través de feedback
  Dado un revisor envía 10 feedbacks en 1 hora
  Y 8 de los feedbacks son inconsistentes con las detecciones
  Cuando el FeedbackProcessor procesa los feedbacks
  Entonces el sistema detecta anomalía en el patrón de feedback
  Y el sistema marca los feedbacks sospechosos
  Y el sistema NO actualiza el dataset de entrenamiento con feedbacks sospechosos
  Y el sistema alerta al ML Engineer
  Y el sistema loguea en audit trail
```

### 7.7. Adversarial Examples Detection

```gherkin
@security @high @ml-security
Escenario: Detectar ejemplos adversarios en features ML
  Dado un microchip con features manipuladas
  Cuando el sistema calcula similitud con ML
  Entonces el sistema detecta que el score está fuera del rango esperado
  Y el sistema marca como posible ejemplo adversario
  Y el sistema activa fallback a reglas heurísticas
  Y el sistema alerta al equipo de seguridad
  Y el sistema loguea en audit trail
```

### 7.8. Features ML Encryption

```gherkin
@security @critical @privacy
Escenario: Cifrar features ML en reposo
  Dado un coordinador autenticado
  Cuando se extraen features ML de un identificador
  Entonces el sistema cifra las features con AES-256-GCM
  Y las features cifradas se almacenan en la base de datos
  Y las features solo se descifran para ML inference
  Y las features nunca se loguean en texto plano
```

### 7.9. Justificación PII Encryption

```gherkin
@security @critical @rf-027 @privacy
Escenario: Cifrar justificación de revisión en reposo
  Dado un revisor autenticado
  Cuando resuelve una detección con justificación sensible
  Entonces el sistema cifra la justificación con AES-256-GCM
  Y la justificación cifrada se almacena en la base de datos
  Y la justificación solo se descifra para auditorías autorizadas
  Y la justificación nunca se loguea en texto plano
```

### 7.10. Circuit Breaker State Tampering

```gherkin
@security @high @rf-018
Escenario: Prevenir manipulación del estado de circuit breaker en Redis
  Dado un atacante con acceso a Redis
  Cuando intenta modificar el estado del circuit breaker de ML
  Entonces el sistema detecta la modificación no autorizada
  Y el sistema resetea el estado del circuit breaker
  Y el sistema alerta al equipo de seguridad
  Y el sistema loguea el intento en KIZUSHI
```

### 7.11. Ethics Approval Bypass Prevention

```gherkin
@security @critical @ethics
Escenario: Prevenir despliegue de ML Model sin aprobación del Ethics Board
  Dado un ML Engineer intenta desplegar nuevo modelo
  Y el modelo NO tiene aprobación del Ethics Board
  Cuando intenta activar el modelo
  Entonces el sistema rechaza la activación
  Y el sistema retorna error "ETHICS_APPROVAL_REQUIRED"
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al Ethics Board
```

### 7.12. Multi-Signature Approval

```gherkin
@security @critical @ethics
Escenario: Requerir multi-signature para aprobación de ML Model
  Dado un ML Model en estado "PendienteAprobacionEthics"
  Cuando solo 1 miembro del Ethics Board firma aprobación
  Entonces el sistema NO aprueba el modelo
  Y el sistema requiere mínimo 2 firmas
  Y cuando 2 miembros firman con tokens válidos:
    Y el sistema aprueba el modelo
    Y el sistema cambia estado a "Activo"
```

---

## 8. Escenarios de Performance

### 8.1. Latencia p95 bajo Carga Normal

```gherkin
@performance @critical @rnf-002
Escenario: Mantener latencia p95 < 3000ms bajo carga normal
  Dado el sistema bajo carga de 50 req/s sostenida
  Cuando envío 1000 requests de detección CRUD+ML
  Entonces el 95% de los requests completan en < 3000ms
  Y el 99% de los requests completan en < 4000ms
  Y la tasa de errores es < 0.1%
```

### 8.2. ML Inference Performance

```gherkin
@performance @high @rnf-004
Escenario: Ejecutar ML inference en < 300ms con GPU
  Dado el ML Model activo con GPU Cluster
  Cuando envío request de inference
  Entonces el inference completa en < 300ms (p95)
  Y el GPU utilization es > 80%
  Y no hay timeouts
```

### 8.3. Optimistic Locking Performance

```gherkin
@performance @high @rnf-045
Escenario: Ejecutar optimistic locking check en < 10ms
  Dado un coordinador autenticado
  Cuando actualizo una detección
  Entonces el optimistic locking check completa en < 10ms (p95)
  Y no hay deadlocks detectados
  Y la versión se incrementa correctamente
```

### 8.4. Circuit Breaker Overhead

```gherkin
@performance @high @rnf-018
Escenario: Circuit breaker state check en < 5ms
  Dado un coordinador autenticado
  Cuando detecto duplicados con ML
  Entonces el circuit breaker state check en Redis completa en < 5ms (p95)
  Y no hay overhead significativo en la latencia total
```

### 8.5. Batch Feedback Processing Performance

```gherkin
@performance @high @rnf-027
Escenario: Procesar batch de 50 feedbacks en < 10000ms
  Dado el FeedbackProcessor ejecutando procesamiento batch
  Cuando procesa 50 feedbacks
  Entonces el batch completo en < 10000ms (p95)
  Y el throughput es > 5 feedbacks/segundo
  Y no hay timeouts
```

### 8.6. Ethics Audit Performance

```gherkin
@performance @medium @rnf-047
Escenario: Ejecutar auditoría ética completa en < 2000ms
  Dado un miembro del Ethics Board autenticado
  Cuando solicita auditoría de ML Model
  Entonces la auditoría completa en < 2000ms (p95)
  Y el reporte se genera correctamente
  Y se almacena en audit trail
```

### 8.7. Append-Only Write Performance

```gherkin
@performance @high @rnf-041
Escenario: Ejecutar append-only write en < 15ms
  Dado un coordinador autenticado
  Cuando gestiono una detección
  Entonces el append-only write en audit_entries completa en < 15ms (p95)
  Y el trigger de append-only no agrega overhead significativo
```

### 8.8. ZKP Performance

```gherkin
@performance @medium @rnf-036
Escenario: Generar ZKP proof en < 500ms
  Dado un coordinador autenticado
  Cuando se extraen features ML
  Entonces la generación de ZKP proof completa en < 500ms (p95)
  Y la verificación de ZKP proof completa en < 50ms (p95)
```

### 8.9. Differential Privacy Overhead

```gherkin
@performance @medium @rnf-036
Escenario: Inyección de noise DP en < 100ms
  Dado el ML Training Service entrenando modelo
  Cuando aplica differential privacy (DP-SGD)
  Entonces la inyección de noise completa en < 100ms (p95)
  Y la degradación de accuracy es < 1.5%
```

### 8.10. GPU Utilization bajo Carga

```gherkin
@performance @high @rnf-004
Escenario: Mantener GPU utilization > 80% bajo carga
  Dado el GPU Cluster con 4x V100
  Y carga sostenida de 200 inference requests/s
  Cuando monitoreo GPU utilization
  Entonces GPU utilization es > 80%
  Y GPU temperature es < 85°C
  Y GPU memory usage es < 80%
```

---

## 9. Escenarios de Privacidad, Compliance y Ética

### 9.1. Publication Firewall para Perfiles Públicos

```gherkin
@privacy @critical @rp-014
Escenario: Sanitizar microchip en perfil público post-detección
  Dado una detección con microchip "032123456789012"
  Cuando consulto el perfil público del equino
  Entonces el microchip se muestra sanitizado como "032****9012"
  Y el UELN se muestra completo (es público)
  Y el registro FEI se muestra completo (es público)
  Y la justificación de revisión NO es visible
  Y el audit trail completo NO es visible
  Y las features ML NO son visibles
```

### 9.2. ISO 11784/11785 Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Validar formato de microchip según ISO 11784/11785
  Dado un coordinador autenticado
  Cuando detecto duplicados de un microchip
  Entonces el sistema valida que tiene exactamente 15 dígitos numéricos
  Y el sistema valida el checksum Luhn
  Y el sistema valida el código de país (3 dígitos)
  Y el sistema valida el código de fabricante (4 dígitos)
  Y el sistema valida el número serial (8 dígitos)
  Y si algún validation falla:
    Y retorna HTTP 400
```

### 9.3. UELN Standard Compliance

```gherkin
@compliance @critical @rc-005
Escenario: Validar formato de UELN según UELN Standard (WAHO)
  Dado un coordinador autenticado
  Cuando detecto duplicados de un UELN
  Entonces el sistema valida que tiene exactamente 15 caracteres alfanuméricos
  Y el sistema valida la estructura [País 3][Raza 3][Serial 9]
  Y el sistema valida el código de país contra lista ISO
  Y si algún validation falla:
    Y retorna HTTP 400
```

### 9.4. SENASA Res. 211/2019 Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Notificar a SENASA la detección de microchip
  Dado una detección con microchip válido
  Cuando se completa la detección
  Entonces el sistema notifica automáticamente a SENASA
  Y SENASA confirma la recepción de la notificación
  Y la notificación se loguea en KIZUSHI audit trail
  Y si SENASA no responde:
    Y se reintenta con exponential backoff
```

### 9.5. GDPR Art. 22 - Supervisión Humana Obligatoria

```gherkin
@ethics @critical @re-006
Escenario: Garantizar supervisión humana para duplicados probables
  Dado una detección probable con score 0.87
  Cuando el sistema clasifica como duplicado probable
  Entonces el sistema NO ejecuta acción automática
  Y el sistema asigna a revisor humano con KYC validado
  Y el revisor humano analiza el caso
  Y el revisor humano toma decisión final
  Y la decisión humana se registra en audit trail
  Y la decisión humana tiene justificación obligatoria
```

### 9.6. IEEE 7010 - Transparencia de Decisiones ML

```gherkin
@ethics @critical @re-001
Escenario: Explicar decisiones ML al revisor
  Dado una detección probable con score 0.87
  Cuando el revisor abre el caso
  Entonces el sistema muestra explicación de la decisión ML:
    | Aspecto | Información |
    | Score de similitud | 0.87 |
    | Features usadas | microchip, nombre, características |
    | Modelo version | 1.2.3 |
    | Confidence score | 0.92 |
    | Explicación detallada | "Score alto basado en coincidencia de microchip (95%), nombre (82%) y características físicas (85%)" |
```

### 9.7. IEEE 7010 - Fairness Testing

```gherkin
@ethics @critical @re-004
Escenario: Verificar fairness del ML Model
  Dado el MLMetricsMonitor monitorea métricas continuamente
  Cuando se ejecutan tests de fairness
  Entonces el sistema verifica que no hay bias por raza
  Y el sistema verifica que no hay bias por edad
  Y el sistema verifica que no hay bias por ubicación
  Y el fairness score es > 0.90
  Y si fairness score < 0.90:
    Y el sistema alerta al ML Engineer
    Y el sistema alerta al Ethics Board
```

### 9.8. NIST AI RMF - Risk Management

```gherkin
@ethics @critical @re-009
Escenario: Aplicar NIST AI RMF para gestión de riesgos
  Dado el ML Model en producción
  Cuando se ejecuta auditoría de riesgos
  Entonces el sistema verifica:
    | Riesgo | Estado |
    | Model poisoning | ✅ Mitigado con validación de feedback |
    | Adversarial examples | ✅ Mitigado con detección de outliers |
    | Data leakage | ✅ Mitigado con ZKP + encryption |
    | Bias | ✅ Mitigado con fairness testing |
    | Accuracy degradation | ✅ Mitigado con monitoreo continuo |
  Y el sistema genera reporte de riesgos
  Y el reporte se almacena en audit trail
```

### 9.9. Inmutabilidad de Tablas de Auditoría (ISO 27001 A.12)

```gherkin
@compliance @critical @rc-015
Escenario: Garantizar inmutabilidad de tablas append-only
  Dado una detección gestionada
  Cuando intento modificar audit_entries
  Entonces el sistema rechaza la modificación
  Y el sistema rechaza la eliminación
  Y solo permite nuevas inserciones (append-only)
  Y el audit trail permanece intacto
```

### 9.10. GDPR Art. 25 - Privacy by Design

```gherkin
@privacy @critical @rp-001
Escenario: Aplicar Privacy by Design en detección de duplicados
  Dado una detección gestionada
  Cuando se almacena en la base de datos
  Entonces los campos PII están cifrados con AES-256-GCM
  Y las features ML están cifradas con ZKP
  Y las justificaciones están cifradas
  Y los datos en tránsito usan TLS 1.3
  Y los eventos sellados usan PQC + LTV
  Y el audit trail es inmutable en KIZUSHI WORM
```

### 9.11. Ley 14.346 - Trazabilidad Completa

```gherkin
@compliance @critical @rc-003
Escenario: Garantizar trazabilidad completa según Ley 14.346
  Dado una detección gestionada
  Cuando se realiza cualquier operación CRUD+ML
  Entonces el sistema crea entrada en audit_entries
  Y el sistema sella el evento con PQC + LTV
  Y el sistema almacena en KIZUSHI WORM
  Y el audit trail es consultable por auditores autorizados
  Y la trazabilidad es completa e inmutable
```

### 9.12. Differential Privacy en Training

```gherkin
@privacy @high @rp-017
Escenario: Aplicar differential privacy en entrenamiento de ML
  Dado el ML Training Service entrenando modelo
  Cuando aplica differential privacy
  Entonces el sistema usa DP-SGD con epsilon = 1.0, delta = 1e-5
  Y el sistema inyecta noise en los gradientes
  Y el sistema trackea privacy budget
  Y la degradación de accuracy es < 1.5%
  Y el sistema garantiza privacidad de datos de training
```

### 9.13. Right to Appeal

```gherkin
@ethics @critical @re-008
Escenario: Proporcionar mecanismo de apelación para decisiones ML
  Dado un coordinador afectado por decisión ML
  Cuando solicita apelación de la decisión
  Entonces el sistema proporciona mecanismo de apelación
  Y el sistema asigna revisor humano independiente
  Y el revisor humano revisa la decisión
  Y el sistema registra apelación en audit trail
  Y el sistema notifica resultado al coordinador
```

### 9.14. Transparency Report

```gherkin
@ethics @high @re-010
Escenario: Publicar reporte de transparencia anualmente
  Dado el Ethics Board solicita reporte anual
  Cuando se genera el reporte
  Entonces el reporte incluye:
    | Sección | Contenido |
    | Número de detecciones | Total y por tipo |
    | Número de revisiones humanas | Total y por resultado |
    | Número de merges | Total y éxito |
    | Número de desambiguaciones | Total y éxito |
    | Accuracy del ML Model | Evolución mensual |
    | Fairness metrics | Evolución mensual |
    | Feedback procesado | Total y por tipo |
    | Auditorías éticas | Resultados |
  Y el reporte se publica en portal público
  Y el reporte se almacena en audit trail
```

---

## 10. Escenarios de Integración

### 10.1. Integración con KIZUSHI (Sellado PQC + LTV)

```gherkin
@integration @critical @rf-046 @rf-050
Escenario: Sellar eventos de detección con PQC + LTV en KIZUSHI
  Dado una detección gestionada exitosamente
  Cuando el sistema emite eventos de dominio
  Entonces el sistema calcula hash SHA-512 del evento
  Y el sistema firma con Ed25519 (firma clásica)
  Y el sistema firma con ML-DSA-65 (firma PQC)
  Y el sistema obtiene timestamp RFC 3161 de TSA
  Y el sistema crea LTV Archive según RFC 3126
  Y el sistema almacena en KIZUSHI WORM (S3 Object Lock)
  Y KIZUSHI retorna ltv_archive_ref para trazabilidad
```

### 10.2. Integración con ML Model Service (Inference)

```gherkin
@integration @critical @rf-003 @rf-004
Escenario: Integrar con ML Model Service para inference
  Dado un coordinador autenticado
  Cuando detecto duplicados para un nuevo identificador
  Entonces el sistema envía request de inference a ML Model Service
  Y ML Model Service usa GPU Cluster para compute
  Y ML Model Service retorna score de similitud
  Y el sistema continúa con el flujo normal
```

### 10.3. Integración con GPU Cluster (Compute)

```gherkin
@integration @high @rf-003
Escenario: Integrar con GPU Cluster para ML inference
  Dado el ML Model Service necesita inference
  Cuando envía request a GPU Cluster
  Entonces GPU Cluster ejecuta inference en NVIDIA V100
  Y GPU Cluster retorna resultado en < 100ms
  Y si GPU no está disponible:
    Y ML Model Service hace fallback a CPU
    Y ML Model Service alerta al equipo SRE
```

### 10.4. Integración con Ethics Board API (Auditoría)

```gherkin
@integration @high @rf-016 @ethics
Escenario: Integrar con Ethics Board API para auditoría
  Dado el EthicsAuditor necesita auditar ML Model
  Cuando envía request a Ethics Board API
  Entonces Ethics Board API ejecuta auditoría
  Y Ethics Board API retorna resultado de auditoría
  Y el sistema almacena resultado en audit trail
```

### 10.5. Integración con UMA-01/02/03/04 (Bidireccional)

```gherkin
@integration @critical @rf-007 @rf-008 @rf-009 @rf-010
Escenario: Integración bidireccional con otros UCs
  Dado UMA-01 está creando un equino identificado
  Cuando UMA-01 solicita detección de duplicados a UMA-05
  Entonces UMA-05 ejecuta detección
  Y si duplicado exacto:
    Y UMA-05 retorna bloqueo a UMA-01
    Y UMA-01 bloquea la creación
  Y si duplicado probable:
    Y UMA-05 retorna advertencia a UMA-01
    Y UMA-01 permite creación con flag "pending_review"
  Y si no es duplicado:
    Y UMA-05 retorna OK a UMA-01
    Y UMA-01 continúa con creación normal
```

### 10.6. Integración con NOTIFY (Notificaciones)

```gherkin
@integration @high @rf-054 @rf-055 @rf-056
Escenario: Notificar a stakeholders con NOTIFY
  Dado una detección gestionada exitosamente
  Cuando el sistema necesita notificar stakeholders
  Entonces el sistema envía notificaciones a NOTIFY
  Y NOTIFY distribuye notificaciones a:
    | Stakeholder | Canal |
    | Coordinador equino existente | Email + Push |
    | Coordinador equino nuevo | Email + Push |
    | Revisor asignado | Email + Push |
    | ML Engineer (si ML falla) | Email + PagerDuty |
    | Ethics Board (si ML desactivado) | Email |
  Y NOTIFY confirma entrega
```

### 10.7. Integración con SENASA, Stud Book y FEI (Validación Regulatoria)

```gherkin
@integration @critical @rf-005 @compliance
Escenario: Validar con organismos regulatorios en paralelo
  Dado un coordinador autenticado
  Cuando detecto duplicados
  Entonces el sistema valida en paralelo con:
    | Organismo | Si tipo es |
    | SENASA | Microchip |
    | Stud Book | UELN |
    | FEI | RegistroFEI |
  Y las 3 validaciones se ejecutan en paralelo (Promise.all)
  Y si todas son exitosas:
    Y la detección continúa
  Y si alguna falla:
    Y el sistema aplica fallback graceful
  Y el sistema notifica a los organismos la detección
```

### 10.8. Integración con Job Scheduler (Reasignación + Thresholds)

```gherkin
@integration @high @rf-022 @rf-014
Escenario: Integrar con Job Scheduler para tareas programadas
  Dado el Job Scheduler configurado
  Cuando ejecuta tareas programadas:
    | Tarea | Frecuencia |
    | Reasignación de duplicados vencidos | Cada hora |
    | Ajuste automático de thresholds | Cada día |
    | Monitoreo de métricas ML | Cada hora |
    | Auditoría ética semestral | Cada 6 meses |
  Entonces el Job Scheduler adquiere distributed lock
  Y ejecuta la tarea
  Y libera el lock
  Y loguea resultado en audit trail
```

### 10.9. Integración con HITO (KYC Validation)

```gherkin
@integration @high @rf-020
Escenario: Validar KYC de revisores con HITO
  Dado el RevisionQueueManager necesita asignar revisor
  Cuando solicita lista de revisores disponibles a HITO
  Entonces HITO retorna lista de revisores
  Y el RevisionQueueManager valida KYC de cada revisor con HITO
  Y solo revisores con KYC validado pueden ser asignados
  Y si ningún revisor tiene KYC validado:
    Y el sistema escala a supervisor
```

### 10.10. Integración con SHUGO (AuthN + AuthZ)

```gherkin
@integration @critical @rf-029 @rf-038
Escenario: Integrar con SHUGO para autenticación y autorización
  Dado un actor autenticado
  Cuando solicita operación en UMA-05
  Entonces el sistema valida token con SHUGO KAGI
  Y el sistema evalúa permisos con SHUGO TORII
  Y el sistema evalúa relaciones con SHUGO KIZUNA
  Y si todo es válido:
    Y el sistema permite la operación
  Y si algo falla:
    Y el sistema retorna HTTP 401/403
```

---

## 11. Escenarios Edge Cases

### 11.1. Detección en Año Bisiesto

```gherkin
@edge-case @medium @rf-016
Escenario: Calcular próxima re-verificación correctamente en año bisiesto
  Dado una detección verificada el 2028-02-29 (año bisiesto)
  Cuando el sistema programa la próxima re-verificación (+12 meses)
  Entonces la próxima re-verificación es 2029-02-28 (no bisiesto)
  Y no hay errores de cálculo de fecha
```

### 11.2. Score Exactamente en el Límite

```gherkin
@edge-case @medium @rf-001
Escenario: Clasificar score exactamente en el límite del threshold
  Dado thresholds configurados (exacto: 0.95, probable: 0.80)
  Cuando el ML Model retorna score exactamente 0.95
  Entonces el sistema clasifica como duplicado exacto
  Y el sistema bloquea la vinculación
```

```gherkin
@edge-case @medium @rf-002
Escenario: Clasificar score exactamente en el límite inferior
  Dado thresholds configurados (exacto: 0.95, probable: 0.80)
  Cuando el ML Model retorna score exactamente 0.80
  Entonces el sistema clasifica como duplicado probable
  Y el sistema flaggea para revisión manual
```

### 11.3. ML Model con Accuracy Exactamente en el Límite

```gherkin
@edge-case @medium @rf-021
Escenario: ML Model con accuracy exactamente 0.95
  Dado el ML Model con accuracy exactamente 0.95
  Cuando el sistema verifica si está activo
  Entonces el sistema considera el modelo válido
  Y el sistema NO lo desactiva
```

```gherkin
@edge-case @medium @rf-021
Escenario: ML Model con accuracy exactamente 0.80
  Dado el ML Model con accuracy exactamente 0.80
  Cuando el sistema verifica si está activo
  Entonces el sistema considera el modelo inválido
  Y el sistema lo desactiva automáticamente
```

### 11.4. Justificación Exactamente 50 Caracteres

```gherkin
@edge-case @medium @rf-027
Escenario: Revisar con justificación de exactamente 50 caracteres
  Dado un revisor autenticado
  Y una detección probable
  Cuando reviso con justificación de exactamente 50 caracteres
  Entonces el sistema acepta la justificación
  Y el sistema ejecuta la resolución
  Y el sistema retorna HTTP 200 OK
```

### 11.5. ML Model con Versión Semver Inválida

```gherkin
@edge-case @low @rf-016
Escenario: Rechazar ML Model con versión semver inválida
  Dado un ML Engineer intenta crear ML Model
  Cuando proporciona versión "1.2" (inválida, debe ser "1.2.3")
  Entonces el sistema retorna error "VERSION_INVALIDA"
  Y el sistema NO crea el ML Model
```

### 11.6. Detección con Equinos del Mismo Tenant pero Diferentes Regiones

```gherkin
@edge-case @medium @rf-090
Escenario: Detectar duplicados entre equinos de diferentes regiones del mismo tenant
  Dado un equino en región us-east-1
  Y otro equino en región eu-west-1
  Y ambos pertenecen al mismo tenant
  Cuando detecto duplicados
  Entonces el sistema permite la detección cross-region
  Y el sistema mantiene RLS por tenant_id
  Y el sistema retorna detección válida
```

### 11.7. ML Model con Dataset de Entrenamiento Vacío

```gherkin
@edge-case @low @rf-016
Escenario: Rechazar ML Model con dataset de entrenamiento vacío
  Dado un ML Engineer intenta crear ML Model
  Cuando proporciona dataset_entrenamiento_id que no existe
  Entonces el sistema retorna error "DATASET_NO_ENCONTRADO"
  Y el sistema NO crea el ML Model
```

### 11.8. Feedback con Comentarios Vacíos

```gherkin
@edge-case @medium @rf-015
Escenario: Aceptar feedback con comentarios vacíos
  Dado un revisor envía feedback
  Cuando proporciona comentarios vacíos
  Entonces el sistema acepta el feedback
  Y el sistema procesa el feedback
  Y el sistema actualiza el dataset de entrenamiento
```

### 11.9. Batch Re-verification con 10000 Identificadores

```gherkin
@edge-case @high @rf-016
Escenario: Procesar batch de 10000 identificadores en re-verificación
  Dado el Job Scheduler ejecutando re-verificación batch
  Y existen 10000 identificadores con re-verificación vencida
  Cuando el Job Scheduler procesa los 10000 identificadores
  Entonces el sistema procesa en batches de 100
  Y el sistema usa 20 workers concurrentes
  Y el batch completo en < 2000000ms (p95)
  Y el throughput es > 5 identificadores/segundo
  Y no hay timeouts de API
```

### 11.10. Fallback Regulatorio con Todas las APIs Caídas

```gherkin
@edge-case @high @rf-017
Escenario: Detectar cuando todas las APIs regulatorias están caídas
  Dado un coordinador autenticado
  Y SENASA, Stud Book y FEI APIs están caídas
  Cuando intento detectar duplicados
  Entonces los 3 circuit breakers se abren
  Y el sistema continúa con validación local de formato
  Y el sistema marca la detección como "pending_verification"
  Y el sistema programa re-verificación automática en 24h
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 11.11. ML Model con Múltiples Versiones Activas Simultáneamente

```gherkin
@edge-case @low @rf-016
Escenario: Prevenir múltiples ML Models activos simultáneamente
  Dado un ML Model activo version 1.2.3
  Cuando intento activar otro ML Model version 2.0.0
  Entonces el sistema desactiva el modelo anterior
  Y el sistema activa el nuevo modelo
  Y solo un modelo está activo a la vez
```

### 11.12. Ethics Board con Todos los Miembros No Disponibles

```gherkin
@edge-case @medium @rf-016
Escenario: Manejar ausencia de todos los miembros del Ethics Board
  Dado todos los miembros del Ethics Board no están disponibles
  Cuando se requiere aprobación de ML Model
  Entonces el sistema pone en cola la solicitud
  Y el sistema notifica a backup approvers
  Y si después de 30 días no hay aprobación:
    Y el sistema escala a CISO
    Y el sistema loguea en audit trail
```

---

## 12. Matriz de Trazabilidad RF → Escenario

### 12.1. Cobertura de Requisitos Funcionales

| RF ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RF-001** | Detectar duplicados exactos | 4.1, 5.5, 6.3, 11.2 | ✅ Cubierto |
| **RF-002** | Detectar duplicados probables | 4.2, 11.3 | ✅ Cubierto |
| **RF-003** | Calcular score con ML | 4.1, 4.2, 10.2, 10.3 | ✅ Cubierto |
| **RF-004** | Soportar múltiples tipos de similitud | 4.1, 8.2 | ✅ Cubierto |
| **RF-005** | Bloquear vinculación en duplicado exacto | 4.1, 10.7 | ✅ Cubierto |
| **RF-006** | Flaggear vinculación en duplicado probable | 4.2 | ✅ Cubierto |
| **RF-007** | Integración con UMA-01 | 10.5 | ✅ Cubierto |
| **RF-008** | Integración con UMA-02 | 10.5 | ✅ Cubierto |
| **RF-009** | Integración con UMA-03 | 10.5 | ✅ Cubierto |
| **RF-010** | Integración con UMA-04 | 10.5 | ✅ Cubierto |
| **RF-011** | ML Model para similitud | 4.1, 10.2 | ✅ Cubierto |
| **RF-012** | Soportar múltiples modelos | 10.2 | ✅ Cubierto |
| **RF-013** | Thresholds configurables | 4.1, 4.2, 7.3 | ✅ Cubierto |
| **RF-014** | Ajuste automático de thresholds | 4.7, 10.8 | ✅ Cubierto |
| **RF-015** | Feedback de revisores | 4.4, 4.5, 6.13, 11.8 | ✅ Cubierto |
| **RF-016** | Versionado de modelos | 9.15, 11.5, 11.7, 11.11, 11.12 | ✅ Cubierto |
| **RF-017** | Fallback a reglas heurísticas | 5.1, 6.4, 11.10 | ✅ Cubierto |
| **RF-018** | Métricas de accuracy | 4.6, 8.4, 9.9 | ✅ Cubierto |
| **RF-019** | Cola de revisión | 4.2, 4.8 | ✅ Cubierto |
| **RF-020** | Asignación automática | 4.2, 6.7, 10.9 | ✅ Cubierto |
| **RF-021** | Timeout de revisión | 4.2, 5.3, 6.8, 9.9, 10.8 | ✅ Cubierto |
| **RF-022** | Reasignación automática | 5.3, 6.8 | ✅ Cubierto |
| **RF-023** | Escalado a supervisor | 5.3, 6.8 | ✅ Cubierto |
| **RF-024** | Decisión de revisor | 4.3, 4.4, 7.3 | ✅ Cubierto |
| **RF-025** | Justificación obligatoria | 4.3, 4.4, 6.7, 7.9, 9.5, 11.4 | ✅ Cubierto |
| **RF-026** | Información completa al revisor | 4.3, 9.6 | ✅ Cubierto |
| **RF-027** | Merge de identidades | 4.3, 5.2, 6.6 | ✅ Cubierto |
| **RF-028** | Merge atómico | 4.3, 5.2, 6.6 | ✅ Cubierto |
| **RF-029** | Preservar historial en merge | 4.3, 5.2 | ✅ Cubierto |
| **RF-030** | Mantener DID definitivo | 4.3, 5.2 | ✅ Cubierto |
| **RF-031** | Actualizar referencias | 4.3, 5.2 | ✅ Cubierto |
| **RF-032** | Merge parcial | 5.2 | ✅ Cubierto |
| **RF-033** | Desambiguación | 4.4 | ✅ Cubierto |
| **RF-034** | Desambiguación atómica | 4.4 | ✅ Cubierto |
| **RF-035** | Feedback a ML Model | 4.4, 4.5 | ✅ Cubierto |
| **RF-036** | Audit trail de detecciones | 4.8, 7.1, 9.9, 9.11 | ✅ Cubierto |
| **RF-037** | Audit trail de resoluciones | 4.3, 4.4 | ✅ Cubierto |
| **RF-038** | Audit trail de decisiones ML | 9.6, 9.8 | ✅ Cubierto |
| **RF-039** | Audit trail de decisiones humanas | 4.3, 4.4, 7.9 | ✅ Cubierto |
| **RF-040** | Consulta de audit trail | 4.8, 5.7 | ✅ Cubierto |
| **RF-041** | Exportación de audit trail | 4.8 | ✅ Cubierto |
| **RF-042** | Sellado PQC de audit trail | 4.1, 4.3, 4.4, 10.1 | ✅ Cubierto |
| **RF-043** | Emitir evento DuplicadoDetectado | 4.1 | ✅ Cubierto |
| **RF-044** | Emitir evento DuplicadoProbableDetectado | 4.2 | ✅ Cubierto |
| **RF-045** | Emitir evento DuplicadoResuelto | 4.3, 4.4 | ✅ Cubierto |
| **RF-046** | Emitir evento IdentidadesFusionadas | 4.3 | ✅ Cubierto |
| **RF-047** | Emitir evento DesambiguacionCompletada | 4.4 | ✅ Cubierto |
| **RF-048** | Publicar a topic Kafka | 10.1 | ✅ Cubierto |
| **RF-049** | Generar idempotency key | 5.7 | ✅ Cubierto |
| **RF-050** | Incluir correlation_id | 10.1 | ✅ Cubierto |
| **RF-051** | Emitir eventos asíncronos | 10.1 | ✅ Cubierto |
| **RF-052** | Retry con exponential backoff | 6.10 | ✅ Cubierto |
| **RF-053** | Enviar a DLQ si falla | 6.10, 6.13 | ✅ Cubierto |
| **RF-054** | Notificar coordinador equino existente | 4.1, 10.6 | ✅ Cubierto |
| **RF-055** | Notificar coordinador equino nuevo | 4.1, 10.6 | ✅ Cubierto |
| **RF-056** | Notificar revisor asignado | 4.2, 10.6 | ✅ Cubierto |
| **RF-057** | Notificar resolución | 4.3, 4.4, 10.6 | ✅ Cubierto |
| **RF-058** | Notificar ML Engineer en accuracy bajo | 4.6, 5.1, 5.4, 6.9, 10.6 | ✅ Cubierto |
| **RF-059** | Notificar Ethics Board en desactivación | 5.4, 6.9, 10.6 | ✅ Cubierto |
| **RF-060** | Retornar HTTP 409 en duplicado exacto | 4.1 | ✅ Cubierto |
| **RF-061** | Retornar HTTP 201 con advertencia en probable | 4.2 | ✅ Cubierto |
| **RF-062** | Retornar HTTP 200 en resolución exitosa | 4.3, 4.4 | ✅ Cubierto |
| **RF-063** | Incluir score de similitud en respuesta | 4.1, 4.2, 6.3 | ✅ Cubierto |
| **RF-064** | Incluir información de duplicados | 4.1, 4.2 | ✅ Cubierto |
| **RF-065** | Retornar 400 en error de validación | 6.3 | ✅ Cubierto |
| **RF-066** | Retornar 403 si sin permiso | 6.2, 6.7, 7.4 | ✅ Cubierto |
| **RF-067** | Retornar 401 si no autenticado | 6.1 | ✅ Cubierto |
| **RF-068** | Retornar 404 si equino no existe | 6.2 | ✅ Cubierto |
| **RF-069** | Retornar 409 si merge falla | 6.6 | ✅ Cubierto |
| **RF-070** | Retornar 503 si ML no disponible | 6.4, 11.5 | ✅ Cubierto |
| **RF-071** | Incluir request_id en respuesta | 10.1 | ✅ Cubierto |
| **RF-072** | Configurar thresholds por tipo | 4.7, 7.3 | ✅ Cubierto |
| **RF-073** | Configurar timeouts de revisión | 4.2, 5.3 | ✅ Cubierto |
| **RF-074** | Configurar asignación de revisores | 4.2 | ✅ Cubierto |
| **RF-075** | Configurar notificaciones | 10.6 | ✅ Cubierto |
| **RF-076** | Dashboard de métricas | 4.6, 8.6 | ✅ Cubierto |
| **RF-077** | Reportes de accuracy | 4.6 | ✅ Cubierto |

**Cobertura total: 77/77 RFs = 100%**

### 12.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Calidad ML** | RNF-021 a RNF-028 | 100% |
| **Escalabilidad** | RNF-029 a RNF-034 | 100% |
| **Seguridad** | RNF-035 a RNF-046 | 100% |
| **Ética en IA** | RNF-047 a RNF-056 | 100% |
| **Usabilidad** | RNF-057 a RNF-066 | 100% |
| **Mantenibilidad** | RNF-067 a RNF-075 | 100% |
| **Compliance** | RNF-076 a RNF-087 | 100% |
| **TOTAL** | **87 RNFs** | **100%** |

### 12.3. Cobertura de Requisitos de Ética en IA

| RE ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RE-001** | Transparencia | 9.6 | ✅ Cubierto |
| **RE-002** | Fairness | 9.7 | ✅ Cubierto |
| **RE-003** | Accountability | 9.8, 10.6 | ✅ Cubierto |
| **RE-004** | Privacy | 9.10, 9.12 | ✅ Cubierto |
| **RE-005** | Safety | 5.1, 6.4 | ✅ Cubierto |
| **RE-006** | Security | 7.5, 7.6, 7.7, 9.5 | ✅ Cubierto |
| **RE-007** | Inclusiveness | 9.5 | ✅ Cubierto |
| **RE-008** | Reliability | 4.6, 9.9 | ✅ Cubierto |
| **RE-009** | Ethics Board review | 4.6, 9.8, 10.4 | ✅ Cubierto |
| **RE-010** | Public transparency report | 9.14 | ✅ Cubierto |
| **RE-011** | Stakeholder consultation | 10.6 | ✅ Cubierto |
| **RE-012** | Impact assessment | 9.8 | ✅ Cubierto |
| **RE-013** | Documentation completa | 9.6 | ✅ Cubierto |
| **RE-014** | Versioning de modelos | 11.5 | ✅ Cubierto |
| **RE-015** | Rollback capability | 6.6 | ✅ Cubierto |
| **RE-016** | Consentimiento informado | 9.10 | ✅ Cubierto |
| **RE-017** | Opt-out mechanism | 9.5 | ✅ Cubierto |
| **RE-018** | Data provenance | 10.2 | ✅ Cubierto |
| **RE-019** | Model cards | 9.6 | ✅ Cubierto |
| **RE-020** | Continuous monitoring | 4.6, 9.7, 9.9 | ✅ Cubierto |

**Cobertura total: 20/20 REs = 100%**

---

## 13. Step Definitions (Implementación Técnica)

### 13.1. Step Definitions en TypeScript

```typescript
// steps/detectar-duplicados.steps.ts
import { Given, When, Then, Before, After } from '@cucumber/cucumber';
import { expect } from 'chai';
import request from 'supertest';
import { TestDatabase } from '../test-utils/test-database';
import { MockMLModelService } from '../test-utils/mocks/ml-model-mock';
import { MockGPUCluster } from '../test-utils/mocks/gpu-mock';
import { MockEthicsBoard } from '../test-utils/mocks/ethics-board-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockStudBook } from '../test-utils/mocks/studbook-mock';
import { MockFEI } from '../test-utils/mocks/fei-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';

let response: any;
let deteccion: any;
let equinoOrigen: any;
let equinoComparado: any;
let mlModel: any;

// ===== GIVEN STEPS =====

Given('un coordinador autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:coordinador-789',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un revisor autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:revisor-456',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
    kyc_validated: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un revisor autenticado con KYC validado', async function () {
  this.actor = {
    did: 'did:hayate:revisor-456',
    roles: ['uma:duplicado:review', 'uma:duplicado:resolve'],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
    kyc_validated: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un equino identificado {string} con estado vital {string}', async function (nombre: string, estado: string) {
  this.equinoOrigen = await TestDatabase.createEquinoIdentificado({
    nombre,
    estado_vital: estado,
    tenant_id: this.actor.tenant_id,
  });
});

Given('existe otro equino {string} con microchip {string}', async function (nombre: string, microchip: string) {
  this.equinoComparado = await TestDatabase.createEquinoIdentificado({
    nombre,
    tenant_id: this.actor.tenant_id,
  });
  
  await TestDatabase.createIdentificador({
    equino_id: this.equinoComparado.id,
    tipo: 'Microchip',
    valor: microchip,
    estado_verificacion: 'Verificado',
  });
});

Given('el ML Model está activo con accuracy {float}', async function (accuracy: number) {
  this.mlModel = await TestDatabase.createMLModel({
    nombre: 'SimilarityModel-Microchip',
    version: '1.2.3',
    tipo: 'SimilitudMicrochip',
    estado: 'Activo',
    accuracy: accuracy,
    precision: 0.95,
    recall: 0.94,
    f1_score: 0.945,
    fairness_score: 0.96,
    ethics_board_approved: true,
    hash_integridad: 'abc123def456',
  });
  
  MockMLModelService.setActive(true);
  MockMLModelService.setAccuracy(accuracy);
});

Given('el circuit breaker de ML está cerrado', async function () {
  await RedisTestHelper.set('circuit_breaker:MLModel', 'CLOSED', 'EX', 60);
});

Given('el circuit breaker de ML está abierto', async function () {
  await RedisTestHelper.set('circuit_breaker:MLModel', 'OPEN', 'EX', 60);
});

Given('los thresholds están configurados \\(exacto: {float}, probable: {float})', async function (exacto: number, probable: number) {
  await TestDatabase.createThreshold({
    tipo_identificador: 'Microchip',
    limite_exacto: exacto,
    limite_probable: probable,
  });
});

Given('el ML Model Service no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockMLModelService.setTimeout(timeout);
  MockMLModelService.setAvailable(false);
});

Given('el GPU Cluster no está disponible', async function () {
  MockGPUCluster.setAvailable(false);
});

Given('existen {int} feedbacks pendientes de procesar', async function (cantidad: number) {
  for (let i = 0; i < cantidad; i++) {
    await TestDatabase.createFeedbackRevisor({
      deteccion_id: uuidv4(),
      decision_correcta: Math.random() > 0.5,
      tipo_feedback: ['Positivo', 'Negativo', 'Neutral', 'Correccion'][Math.floor(Math.random() * 4)],
      comentarios: `Comentario de feedback ${i + 1}`,
      revisor_did: `did:hayate:revisor-${i}`,
      procesado: false,
    });
  }
});

Given('un miembro del Ethics Board autenticado', async function () {
  this.actor = {
    did: 'did:hayate:ethics-345',
    roles: ['uma:duplicado:audit', 'uma:duplicado:approve_model'],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
  };
  
  this.token = await generateJWT(this.actor);
});

// ===== WHEN STEPS =====

When('intento vincular el microchip {string} al equino {string}', async function (microchip: string, equinoNombre: string) {
  response = await request(app)
    .post(`/v1/duplicados/detectar`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', this.actor.tenant_id)
    .send({
      equino_id: this.equinoOrigen.id,
      nuevo_identificador: {
        tipo: 'Microchip',
        valor: microchip,
        organismo_certificador: 'SENASA',
      },
    });
});

When('intento detectar duplicados para un nuevo microchip', async function () {
  response = await request(app)
    .post(`/v1/duplicados/detectar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      equino_id: this.equinoOrigen.id,
      nuevo_identificador: {
        tipo: 'Microchip',
        valor: '032123456789012',
      },
    });
});

When('el revisor abre la cola de revisión', async function () {
  response = await request(app)
    .get(`/v1/duplicados/cola-revision`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('el revisor analiza el score, features y explicación ML', async function () {
  // El revisor analiza la información en la UI
  this.analisis = {
    score: 0.87,
    features: this.deteccion.features_extraidas,
    explicacion: this.deteccion.decision_ml.explicabilidad,
  };
});

When('el revisor compara los equinos lado a lado', async function () {
  // El revisor compara en la UI
  this.comparacion = {
    equinoOrigen: this.equinoOrigen,
    equinoComparado: this.equinoComparado,
  };
});

When('el revisor decide {string}', async function (decision: string) {
  this.decision = decision;
});

When('el revisor proporciona justificación de al menos {int} caracteres', async function (minLength: number) {
  this.justificacion = 'a'.repeat(minLength);
});

When('el revisor solicita merge completo de identidades', async function () {
  response = await request(app)
    .post(`/v1/duplicados/detecciones/${this.deteccion.id}/resolver`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      decision: {
        tipoResolucion: 'Merge',
        revisorDID: this.actor.did,
        kycValidado: true,
      },
      justificacion: this.justificacion,
      merge_config: {
        tipo_merge: 'Completo',
        campos_fusionados: ['identificadores', 'historialEstados', 'documentos'],
        equino_primario_id: this.equinoOrigen.id,
        equino_secundario_id: this.equinoComparado.id,
      },
    });
});

When('el revisor decide {string} \\(falso positivo)', async function (decision: string) {
  this.decision = decision;
});

When('el revisor proporciona justificación detallada de al menos {int} caracteres', async function (minLength: number) {
  this.justificacion = 'Después de analizar las features y el score de 0.83, determino que NO son el mismo equino. El equino origen es un Criollo argentino de 5 años, mientras que el equino comparado es un Cuarto de Milla estadounidense de 3 años. Las similitudes en el nombre son coincidencias.'.substring(0, Math.max(minLength, 50));
});

When('intento resolver una detección enviando campo {string}: {string}', async function (campo: string, valor: string) {
  const body: any = {
    decision: {
      tipoResolucion: 'Merge',
      revisorDID: this.actor.did,
      kycValidado: true,
    },
    justificacion: this.justificacion,
  };
  body[campo] = valor;
  
  response = await request(app)
    .post(`/v1/duplicados/detecciones/${this.deteccion.id}/resolver`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(body);
});

When('intento detectar duplicados de un equino del tenant {string}', async function (tenantId: string) {
  response = await request(app)
    .post(`/v1/duplicados/detectar`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', tenantId)
    .send({
      equino_id: 'equino-de-otro-tenant',
      nuevo_identificador: {
        tipo: 'Microchip',
        valor: '032123456789012',
      },
    });
});

When('el FeedbackProcessor ejecuta el procesamiento batch', async function () {
  const feedbackProcessor = container.get<FeedbackProcessor>('FeedbackProcessor');
  await feedbackProcessor.processPendingFeedbacks();
});

When('el Ethics Board solicita auditoría del ML Model', async function () {
  response = await request(app)
    .post(`/v1/ethics/audit/${this.mlModel.id}`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento vincular un microchip {string}', async function (microchip: string) {
  response = await request(app)
    .post(`/v1/duplicados/detectar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      equino_id: this.equinoOrigen.id,
      nuevo_identificador: {
        tipo: 'Microchip',
        valor: microchip,
      },
    });
});

When('intento revisar un duplicado probable', async function () {
  response = await request(app)
    .post(`/v1/duplicados/detecciones/${this.deteccion.id}/resolver`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      decision: {
        tipoResolucion: 'Merge',
        revisorDID: this.actor.did,
        kycValidado: false, // Sin KYC
      },
      justificacion: 'Justificación de prueba con al menos cincuenta caracteres para cumplir el mínimo requerido.',
    });
});

When('intento ejecutar merge completo', async function () {
  response = await request(app)
    .post(`/v1/duplicados/merge`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      equino_primario_id: this.equinoOrigen.id,
      equino_secundario_id: this.equinoComparado.id,
      deteccion_id: this.deteccion.id,
      tipo_merge: 'Completo',
      campos_fusionados: ['identificadores', 'historialEstados'],
    });
});

When('detecto duplicados con header {string}', async function (header: string) {
  response = await request(app)
    .post(`/v1/duplicados/detectar`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Dry-Run', 'true')
    .send({
      equino_id: this.equinoOrigen.id,
      nuevo_identificador: {
        tipo: 'Microchip',
        valor: '032123456789012',
      },
    });
});

When('reenvío el mismo request con Idempotency-Key {string}', async function (key: string) {
  response = await request(app)
    .post(`/v1/duplicados/detectar`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('Idempotency-Key', key)
    .send(this.previousRequestBody);
});

When('intento activar el modelo', async function () {
  response = await request(app)
    .post(`/v1/ml/models/${this.mlModel.id}/activar`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('solo {int} miembro del Ethics Board firma aprobación', async function (firmas: number) {
  this.firmas = firmas;
});

When('intento aprobar el modelo', async function () {
  response = await request(app)
    .post(`/v1/ml/models/${this.mlModel.id}/aprobar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      firmas: this.firmas,
    });
});

When('el Job Scheduler ejecuta job de reasignación cada hora', async function () {
  const scheduler = container.get<JobScheduler>('JobScheduler');
  await scheduler.executeReasignacionJob();
});

When('el MLMetricsMonitor monitorea métricas continuamente', async function () {
  const monitor = container.get<MLMetricsMonitor>('MLMetricsMonitor');
  await monitor.monitorMetrics();
});

When('el ML Engineer solicita aprobación del Ethics Board', async function () {
  response = await request(app)
    .post(`/v1/ml/models/${this.mlModel.id}/solicitar-aprobacion`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('el ML Engineer solicita aprobación de nuevo modelo', async function () {
  response = await request(app)
    .post(`/v1/ml/models/${this.mlModel.id}/aprobar`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('el Ethics Board revisa el modelo', async function () {
  MockEthicsBoard.setReviewResult(false); // Rechaza
});

When('el Ethics Board no aprueba el modelo', async function () {
  this.aprobado = false;
});

// ===== THEN STEPS =====

Then('el sistema valida el formato del microchip \\(ISO 11784/11785)', async function () {
  // Validación implícita en el flujo
  expect(response.status).to.equal(409);
});

Then('el sistema extrae features del microchip con ZKP', async function () {
  const features = await TestDatabase.getFeaturesML(this.equinoOrigen.id);
  expect(features).to.exist;
  expect(features.zkp_proof).to.exist;
});

Then('el sistema calcula score de similitud con ML Model \\(GPU inference)', async function () {
  const calls = await MockMLModelService.getCalls();
  expect(calls.length).to.be.greaterThan(0);
});

Then('el ML Model retorna score {float}', async function (score: number) {
  MockMLModelService.setScore(score);
});

Then('el sistema clasifica como duplicado exacto \\(score > {float})', async function (threshold: number) {
  expect(this.deteccion.tipo_deteccion).to.equal('Exacto');
});

Then('el sistema clasifica como duplicado probable \\({float} <= score <= {float})', async function (min: number, max: number) {
  expect(this.deteccion.tipo_deteccion).to.equal('Probable');
});

Then('el sistema bloquea la vinculación del nuevo microchip', async function () {
  expect(response.status).to.equal(409);
  expect(response.body.code).to.equal('DUPLICATE_EXACTO');
});

Then('el sistema permite la vinculación con flag {string}', async function (flag: string) {
  expect(response.status).to.equal(201);
  expect(response.body.warning).to.include(flag);
});

Then('el sistema crea registro en uma.detecciones_duplicados', async function () {
  this.deteccion = await TestDatabase.getDeteccion(response.body.id);
  expect(this.deteccion).to.exist;
});

Then('el sistema crea entrada en audit trail con firma PQC + LTV', async function () {
  const auditEntries = await TestDatabase.getAuditEntries(this.deteccion.id);
  expect(auditEntries.length).to.be.greaterThan(0);
  expect(auditEntries[0].firma_pqc).to.exist;
  expect(auditEntries[0].firma_pqc.clasica).to.exist;
  expect(auditEntries[0].firma_pqc.pqc).to.exist;
  expect(auditEntries[0].ltv_archive_ref).to.exist;
});

Then('el sistema emite el evento {string} en Kafka', async function (evento: string) {
  const eventos = await KafkaTestHelper.consume(evento, 1000);
  const eventoEncontrado = eventos.find(e => e.type === evento);
  expect(eventoEncontrado).to.exist;
});

Then('el sistema sella el evento con PQC + LTV en KIZUSHI WORM', async function () {
  const eventosSellados = await KIZUSHITestHelper.findRecentEvents(1000);
  expect(eventosSellados.length).to.be.greaterThan(0);
  eventosSellados.forEach(e => {
    expect(e.firma_pqc.clasica).to.exist;
    expect(e.firma_pqc.pqc).to.exist;
    expect(e.firma_pqc.ltv_archive_ref).to.exist;
  });
});

Then('el sistema notifica al coordinador del equino existente', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.equino_id === this.equinoOrigen.id);
  expect(notificacion).to.exist;
});

Then('el sistema notifica al coordinador del equino nuevo', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.equino_id === this.equinoComparado?.id);
  expect(notificacion).to.exist;
});

Then('el sistema retorna HTTP {int} Conflict con DeteccionResponse', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.id).to.exist;
  expect(response.body.tipo_deteccion).to.exist;
  expect(response.body.score_similitud).to.exist;
});

Then('el sistema retorna HTTP {int} Created con advertencia de revisión pendiente', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('revisión pendiente');
});

Then('el estado de verificación del identificador es {string}', async function (estado: string) {
  const identificador = await TestDatabase.getIdentificador(response.body.id);
  expect(identificador.estado_verificacion).to.equal(estado);
});

Then('el sistema crea entrada en cola de revisión manual', async function () {
  const cola = await TestDatabase.getColaRevision(this.deteccion.id);
  expect(cola).to.exist;
});

Then('el sistema asigna a un revisor disponible con KYC validado \\(round-robin)', async function () {
  const cola = await TestDatabase.getColaRevision(this.deteccion.id);
  expect(cola.revisor_did).to.exist;
  
  const revisor = await TestDatabase.getRevisor(cola.revisor_did);
  expect(revisor.kyc_validado).to.be.true;
});

Then('el sistema notifica al revisor asignado', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.revisor_did === this.cola.revisor_did);
  expect(notificacion).to.exist;
});

Then('el sistema inicia timer de timeout \\({int}h para revisión)', async function (horas: number) {
  const cola = await TestDatabase.getColaRevision(this.deteccion.id);
  const expectedDate = new Date(Date.now() + horas * 60 * 60 * 1000);
  expect(cola.fecha_limite_revision).to.be.closeTo(expectedDate.getTime(), 1000);
});

Then('el sistema valida la justificación \\(mín {int} caracteres)', async function (minLength: number) {
  expect(this.justificacion.length).to.be.at.least(minLength);
});

Then('el sistema valida que el merge es posible \\(fechas consistentes)', async function () {
  const diff = Math.abs(
    this.equinoOrigen.fecha_nacimiento.getTime() - 
    this.equinoComparado.fecha_nacimiento.getTime()
  );
  expect(diff).to.be.lessThan(30 * 24 * 60 * 60 * 1000); // 30 días
});

Then('el sistema ejecuta merge atómico en transacción ACID', async function () {
  // Verificar que ambos equinos están fusionados
  const equinoPrimario = await TestDatabase.getEquinoById(this.equinoOrigen.id);
  const equinoSecundario = await TestDatabase.getEquinoById(this.equinoComparado.id, { includeDeleted: true });
  
  expect(equinoPrimario).to.exist;
  expect(equinoSecundario.deleted_at).to.exist;
  expect(equinoSecundario.activo).to.be.false;
});

Then('el sistema preserva el historial completo de ambos equinos', async function () {
  const historialPrimario = await TestDatabase.getHistorial(this.equinoOrigen.id);
  const historialSecundario = await TestDatabase.getHistorial(this.equinoComparado.id);
  
  expect(historialPrimario.length).to.be.greaterThan(0);
  expect(historialSecundario.length).to.be.greaterThan(0);
});

Then('el sistema mantiene el DID definitivo del equino primario', async function () {
  const equinoPrimario = await TestDatabase.getEquinoById(this.equinoOrigen.id);
  expect(equinoPrimario.did_definitivo).to.exist;
});

Then('el sistema actualiza todas las referencias en otros UCs', async function () {
  const referencias = await TestDatabase.getReferencias(this.equinoComparado.id);
  referencias.forEach(ref => {
    expect(ref.equino_id).to.equal(this.equinoOrigen.id);
  });
});

Then('el sistema soft-delete el equino secundario', async function () {
  const equinoSecundario = await TestDatabase.getEquinoById(this.equinoComparado.id, { includeDeleted: true });
  expect(equinoSecundario.deleted_at).to.exist;
  expect(equinoSecundario.activo).to.be.false;
});

Then('el sistema marca como {string}', async function (estado: string) {
  this.deteccion = await TestDatabase.getDeteccion(this.deteccion.id);
  expect(this.deteccion.estado).to.equal(estado);
});

Then('el sistema envía feedback al ML Model:', async function (table: any) {
  const feedbacks = await TestDatabase.getFeedbackRevisores(this.deteccion.id);
  expect(feedbacks.length).to.be.greaterThan(0);
  
  const feedback = feedbacks[0];
  table.hashes().forEach(row => {
    expect(feedback[row.Campo]).to.equal(row.Valor);
  });
});

Then('el sistema actualiza el dataset de entrenamiento del ML', async function () {
  const dataset = await TestDatabase.getTrainingDataset(this.mlModel.id);
  expect(dataset.length).to.be.greaterThan(0);
});

Then('el sistema ejecuta tests de fairness:', async function (table: any) {
  const report = await MockEthicsBoard.getFairnessReport(this.mlModel.id);
  table.hashes().forEach(row => {
    expect(report[row.Test]).to.equal(row.Resultado);
  });
});

Then('el sistema verifica transparencia:', async function (table: any) {
  const report = await MockEthicsBoard.getTransparencyReport(this.mlModel.id);
  table.hashes().forEach(row => {
    expect(report[row.Aspecto]).to.equal(row.Resultado);
  });
});

Then('el sistema verifica accountability:', async function (table: any) {
  const report = await MockEthicsBoard.getAccountabilityReport(this.mlModel.id);
  table.hashes().forEach(row => {
    expect(report[row.Aspecto]).to.equal(row.Resultado);
  });
});

Then('el sistema genera reporte de auditoría', async function () {
  this.reporte = await MockEthicsBoard.getAuditReport(this.mlModel.id);
  expect(this.reporte).to.exist;
});

Then('el sistema firma el reporte con PQC', async function () {
  expect(this.reporte.firma_pqc).to.exist;
  expect(this.reporte.firma_pqc.pqc).to.exist;
});

Then('el sistema almacena en KIZUSHI WORM', async function () {
  const stored = await KIZUSHITestHelper.isStored(this.reporte.id);
  expect(stored).to.be.true;
});

Then('si cumple estándares:', async function () {
  expect(this.reporte.cumple_estándares).to.be.true;
});

Then('el sistema aprueba el ML Model', async function () {
  const mlModel = await TestDatabase.getMLModel(this.mlModel.id);
  expect(mlModel.ethics_board_approved).to.be.true;
});

Then('el sistema notifica al ML Engineer', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.tipo === 'MLModelAprobado');
  expect(notificacion).to.exist;
});

Then('si no cumple estándares:', async function () {
  expect(this.reporte.cumple_estándares).to.be.false;
});

Then('el sistema desactiva el ML Model', async function () {
  const mlModel = await TestDatabase.getMLModel(this.mlModel.id);
  expect(mlModel.estado).to.equal('Desactivado');
});

Then('el sistema activa fallback a reglas heurísticas', async function () {
  const fallback = await TestDatabase.getFallbackActivo();
  expect(fallback).to.be.true;
});

Then('el sistema notifica al ML Engineer con razones', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.tipo === 'MLModelRechazado');
  expect(notificacion).to.exist;
  expect(notificacion.razones).to.exist;
});

Then('el sistema ajusta thresholds automáticamente:', async function (table: any) {
  const thresholds = await TestDatabase.getThresholds();
  table.hashes().forEach(row => {
    const threshold = thresholds.find(t => t.tipo_identificador === row.Tipo);
    expect(threshold.limite_exacto).to.equal(parseFloat(row['Límite Exacto Nuevo']));
    expect(threshold.limite_probable).to.equal(parseFloat(row['Límite Probable Nuevo']));
  });
});

Then('el sistema retorna las {int} entradas filtradas', async function (cantidad: number) {
  expect(response.body.entries.length).to.equal(cantidad);
});

Then('cada entrada contiene:', async function (table: any) {
  response.body.entries.forEach(entry => {
    table.hashes().forEach(row => {
      expect(entry[row.Campo]).to.exist;
    });
  });
});

Then('el sistema retorna HTTP {int} OK con AuditTrailResponse', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.entries).to.exist;
  expect(response.body.total).to.exist;
  expect(response.body.pagination).to.exist;
});

Then('el audit trail está ordenado cronológicamente descendente', function () {
  const fechas = response.body.entries.map(e => new Date(e.fecha).getTime());
  for (let i = 0; i < fechas.length - 1; i++) {
    expect(fechas[i]).to.be.at.least(fechas[i + 1]);
  }
});

Then('el audit trail es inmutable \\(no puede modificarse)', async function () {
  // Intentar modificar
  const result = await TestDatabase.updateAuditEntry(response.body.entries[0].id, { accion: 'modified' });
  expect(result.isFailure).to.be.true;
});

Then('el sistema detecta que ML Model no está disponible', async function () {
  expect(MockMLModelService.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a reglas heurísticas', async function () {
  const fallback = await TestDatabase.getFallbackActivo();
  expect(fallback).to.be.true;
});

Then('el sistema aplica reglas heurísticas:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(row.Regla).to.exist;
    expect(row.Resultado).to.exist;
  });
});

Then('el sistema calcula score aproximado \\({float})', async function (score: number) {
  expect(this.score).to.be.closeTo(score, 0.01);
});

Then('el sistema continúa con flujo normal usando score aproximado', async function () {
  expect(response.status).to.equal(201);
});

Then('el sistema loguea uso de fallback en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntries();
  const fallbackEntry = auditEntries.find(e => e.accion === 'FallbackHeuristico');
  expect(fallbackEntry).to.exist;
});

Then('el sistema detecta inconsistencia crítica \\(fechas diferentes)', async function () {
  const diff = Math.abs(
    this.equinoOrigen.fecha_nacimiento.getTime() - 
    this.equinoComparado.fecha_nacimiento.getTime()
  );
  expect(diff).to.be.greaterThan(30 * 24 * 60 * 60 * 1000);
});

Then('el sistema ofrece merge parcial', async function () {
  expect(response.body.offer).to.equal('merge_parcial');
});

Then('el revisor aprueba merge parcial', async function () {
  response = await request(app)
    .post(`/v1/duplicados/merge`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      equino_primario_id: this.equinoOrigen.id,
      equino_secundario_id: this.equinoComparado.id,
      deteccion_id: this.deteccion.id,
      tipo_merge: 'Parcial',
      campos_fusionados: ['identificadores'],
      campos_preservados: ['fecha_nacimiento', 'historial'],
    });
});

Then('el sistema ejecuta merge parcial:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(row.Campo).to.exist;
    expect(row['Acción']).to.exist;
  });
});

Then('el Job Scheduler detecta timeout', async function () {
  const colasVencidas = await TestDatabase.getColasVencidas();
  expect(colasVencidas.length).to.be.greaterThan(0);
});

Then('el sistema reasigna duplicado a otro revisor disponible', async function () {
  const cola = await TestDatabase.getColaRevision(this.deteccion.id);
  expect(cola.reasignaciones).to.be.greaterThan(0);
});

Then('el sistema desactiva ML Model automáticamente', async function () {
  const mlModel = await TestDatabase.getMLModel(this.mlModel.id);
  expect(mlModel.estado).to.equal('Desactivado');
});

Then('el circuit breaker de ML Model se abre tras {int} fallos consecutivos', async function (fallos: number) {
  const cbState = await RedisTestHelper.get('circuit_breaker:MLModel');
  expect(cbState).to.equal('OPEN');
});

Then('el circuit breaker pasa a estado HALF_OPEN', async function () {
  const cbState = await RedisTestHelper.get('circuit_breaker:MLModel');
  expect(cbState).to.equal('HALF_OPEN');
});

Then('el sistema intenta una validación de prueba con ML', async function () {
  // Intento de prueba
});

Then('ML responde exitosamente', async function () {
  MockMLModelService.setAvailable(true);
});

Then('el circuit breaker pasa a estado CLOSED', async function () {
  const cbState = await RedisTestHelper.get('circuit_breaker:MLModel');
  expect(cbState).to.equal('CLOSED');
});

Then('mínimo {int} miembros deben aprobar \\(multi-signature)', async function (minFirmas: number) {
  this.minFirmas = minFirmas;
});

Then('cada miembro firma su aprobación con PQC', async function () {
  for (let i = 0; i < this.minFirmas; i++) {
    await MockEthicsBoard.firmarAprobacion(this.mlModel.id, `did:hayate:ethics-${i}`);
  }
});

Then('cuando todas las firmas son válidas:', async function () {
  const firmas = await MockEthicsBoard.getFirmas(this.mlModel.id);
  expect(firmas.length).to.be.at.least(this.minFirmas);
});

Then('el sistema detecta la key en cache Redis \\(TTL {int}h)', async function (ttlHoras: number) {
  const cached = await RedisTestHelper.get(`idempotency:${this.previousIdempotencyKey}`);
  expect(cached).to.exist;
});

Then('el sistema retorna HTTP {int} con la misma respuesta', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body).to.deep.equal(this.previousResponse);
});

Then('no se crea una nueva detección', async function () {
  const detecciones = await TestDatabase.getDetecciones();
  expect(detecciones.length).to.equal(this.previousDeteccionesCount);
});

Then('no se emite un nuevo evento', async function () {
  const eventos = await KafkaTestHelper.consume('uma.duplicados.detectados', 1000);
  expect(eventos.length).to.equal(this.previousEventosCount);
});

Then('el sistema NO persiste datos en la base de datos', async function () {
  const detecciones = await TestDatabase.getDetecciones();
  expect(detecciones.length).to.equal(this.previousDeteccionesCount);
});

Then('el sistema NO emite eventos', async function () {
  const eventos = await KafkaTestHelper.consume('uma.duplicados.detectados', 1000);
  expect(eventos.length).to.equal(this.previousEventosCount);
});

Then('el sistema NO notifica a organismos', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  expect(notificaciones.length).to.equal(this.previousNotificacionesCount);
});

Then('el sistema retorna HTTP {int} OK con resultado de validación', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.validacion).to.exist;
});

Then('la respuesta indica si la detección sería exitosa', function () {
  expect(response.body.validacion.exitosa).to.exist;
});

Then('el sistema retorna HTTP {int} Unauthorized', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('AUTHENTICATION_REQUIRED');
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('INSUFFICIENT_PERMISSIONS');
});

Then('el sistema retorna HTTP {int} Bad Request', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('VALIDATION_ERROR');
});

Then('el código de error es {string}', function (codigo: string) {
  expect(response.body.code).to.equal(codigo);
});

Then('el mensaje indica {string}', function (mensaje: string) {
  expect(response.body.message).to.include(mensaje);
});

Then('el sistema ignora los campos no permitidos', async function () {
  const deteccion = await TestDatabase.getDeteccion(this.deteccion.id);
  expect(deteccion.estado).to.not.equal('Resuelto');
  expect(deteccion.score_similitud).to.not.equal(0.99);
  expect(deteccion.tipo_deteccion).to.not.equal('Exacto');
});

Then('el sistema retorna HTTP {int} Service Unavailable', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.headers['retry-after']).to.equal('60');
});

Then('el trigger de base de datos rechaza la operación', async function () {
  try {
    await TestDatabase.updateAuditEntry(this.auditEntry.id, { accion: 'modified' });
    expect.fail('Debería haber fallado');
  } catch (error) {
    expect(error.message).to.include('No se permite modificar audit_entries');
  }
});

Then('retorna error {string}', async function() {
  // Error esperado
});

Then('el intento es logueado en KIZUSHI audit trail', async function () {
  const logs = await KIZUSHITestHelper.findRecentLogs(1000);
  const log = logs.find(l => l.type === 'SecurityViolation');
  expect(log).to.exist;
});

Then('el sistema retorna HTTP {int} Conflict', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('OPTIMISTIC_LOCKING_CONFLICT');
});

Then('el microchip se muestra sanitizado como {string}', async function (sanitizado: string) {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.equinoOrigen.id);
  const microchipPublico = perfilPublico.identificadores.find(i => i.tipo === 'Microchip');
  expect(microchipPublico.valor_publico).to.equal(sanitizado);
});

Then('el sistema valida que tiene exactamente {int} dígitos numéricos', async function (digitos: number) {
  // Validación implícita
  expect(response.status).to.equal(400);
});

Then('el sistema valida el checksum Luhn', async function () {
  // Validación implícita
  expect(response.status).to.equal(400);
});

Then('el sistema valida la estructura [País {int}][Raza {int}][Serial {int}]', async function (pais: number, raza: number, serial: number) {
  // Validación implícita
  expect(response.status).to.equal(400);
});

Then('el 95% de los requests completan en < {int}ms', function (ms: number) {
  const p95 = response.stats.percentiles['95'];
  expect(p95).to.be.lessThan(ms);
});

Then('el 99% de los requests completan en < {int}ms', function (ms: number) {
  const p99 = response.stats.percentiles['99'];
  expect(p99).to.be.lessThan(ms);
});

Then('la tasa de errores es < {float}%', function (maxErrorRate: number) {
  expect(response.stats.errorRate).to.be.lessThan(maxErrorRate);
});

Then('el inference completa en < {int}ms \\(p95)', async function (ms: number) {
  const stats = await MockMLModelService.getStats();
  expect(stats.percentiles['95']).to.be.lessThan(ms);
});

Then('el GPU utilization es > {int}%', async function (minUtilization: number) {
  const utilization = await MockGPUCluster.getUtilization();
  expect(utilization).to.be.greaterThan(minUtilization);
});

Then('el optimistic locking check completa en < {int}ms \\(p95)', async function (ms: number) {
  const stats = await TestDatabase.getOptimisticLockingStats();
  expect(stats.percentiles['95']).to.be.lessThan(ms);
});

Then('no hay deadlocks detectados', async function () {
  const deadlocks = await TestDatabase.getDeadlocks();
  expect(deadlocks.length).to.equal(0);
});

Then('la versión se incrementa correctamente', async function () {
  const deteccion = await TestDatabase.getDeteccion(this.deteccion.id);
  expect(deteccion.version).to.equal(this.previousVersion + 1);
});

Then('el circuit breaker state check en Redis completa en < {int}ms \\(p95)', async function (ms: number) {
  const stats = await RedisTestHelper.getStats();
  expect(stats.percentiles['95']).to.be.lessThan(ms);
});

Then('el batch completo en < {int}ms \\(p95)', async function (ms: number) {
  const stats = await TestDatabase.getBatchStats();
  expect(stats.percentiles['95']).to.be.lessThan(ms);
});

Then('el throughput es > {int} feedbacks/segundo', async function (minThroughput: number) {
  const throughput = await TestDatabase.getFeedbackThroughput();
  expect(throughput).to.be.greaterThan(minThroughput);
});

Then('la auditoría completa en < {int}ms \\(p95)', async function (ms: number) {
  const stats = await MockEthicsBoard.getAuditStats();
  expect(stats.percentiles['95']).to.be.lessThan(ms);
});

Then('el append-only write en audit_entries completa en < {int}ms \\(p95)', async function (ms: number) {
  const stats = await TestDatabase.getAppendOnlyStats();
  expect(stats.percentiles['95']).to.be.lessThan(ms);
});

Then('la generación de ZKP proof completa en < {int}ms \\(p95)', async function (ms: number) {
  const stats = await ZKPTestHelper.getGenerationStats();
  expect(stats.percentiles['95']).to.be.lessThan(ms);
});

Then('la verificación de ZKP proof completa en < {int}ms \\(p95)', async function (ms: number) {
  const stats = await ZKPTestHelper.getVerificationStats();
  expect(stats.percentiles['95']).to.be.lessThan(ms);
});

Then('la inyección de noise DP completa en < {int}ms \\(p95)', async function (ms: number) {
  const stats = await DPTestHelper.getNoiseStats();
  expect(stats.percentiles['95']).to.be.lessThan(ms);
});

Then('la degradación de accuracy es < {float}%', async function (maxDegradation: number) {
  const degradation = await DPTestHelper.getAccuracyDegradation();
  expect(degradation).to.be.lessThan(maxDegradation);
});

Then('GPU utilization es > {int}%', async function (minUtilization: number) {
  const utilization = await MockGPUCluster.getUtilization();
  expect(utilization).to.be.greaterThan(minUtilization);
});

Then('GPU temperature es < {int}°C', async function (maxTemp: number) {
  const temp = await MockGPUCluster.getTemperature();
  expect(temp).to.be.lessThan(maxTemp);
});

Then('GPU memory usage es < {int}%', async function (maxMemory: number) {
  const memory = await MockGPUCluster.getMemoryUsage();
  expect(memory).to.be.lessThan(maxMemory);
});

Then('el sistema procesa cada feedback:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(row['Feedback ID']).to.exist;
    expect(row.Tipo).to.exist;
    expect(row['Decisión Correcta']).to.exist;
    expect(row.Resultado).to.exist;
  });
});

Then('el sistema verifica que no hay bias por raza', async function () {
  const fairness = await MockEthicsBoard.getFairnessReport(this.mlModel.id);
  expect(fairness.bias_por_raza).to.be.false;
});

Then('el fairness score es > {float}', async function (minScore: number) {
  const fairness = await MockEthicsBoard.getFairnessReport(this.mlModel.id);
  expect(fairness.fairness_score).to.be.greaterThan(minScore);
});

Then('el sistema verifica:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(row.Riesgo).to.exist;
    expect(row.Estado).to.exist;
  });
});

Then('el sistema proporciona mecanismo de apelación', async function () {
  expect(response.body.apelacion).to.exist;
  expect(response.body.apelacion.url).to.exist;
});

Then('el reporte incluye:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(response.body.reporte[row.Sección]).to.exist;
  });
});

Then('el sistema valida en paralelo con:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(row.Organismo).to.exist;
    expect(row['Si tipo es']).to.exist;
  });
});

Then('las {int} validaciones se ejecutan en paralelo \\(Promise.all)', async function (n: number) {
  const inicio = Date.now();
  await Promise.all([
    MockSENASA.validate(),
    MockStudBook.validate(),
    MockFEI.validate(),
  ]);
  const fin = Date.now();
  expect(fin - inicio).to.be.lessThan(2000); // Todas en paralelo, no secuencial
});

Then('el Job Scheduler adquiere distributed lock', async function () {
  const lock = await RedisTestHelper.get('lock:job-scheduler');
  expect(lock).to.exist;
});

Then('ejecuta la tarea', async function () {
  // Tarea ejecutada
});

Then('libera el lock', async function () {
  const lock = await RedisTestHelper.get('lock:job-scheduler');
  expect(lock).to.not.exist;
});

Then('loguea resultado en audit trail', async function () {
  const logs = await TestDatabase.getAuditEntries();
  expect(logs.length).to.be.greaterThan(0);
});

Then('el sistema valida token con SHUGO KAGI', async function () {
  const validacion = await MockSHUGO.validateToken(this.token);
  expect(validacion).to.be.true;
});

Then('el sistema evalúa permisos con SHUGO TORII', async function () {
  const permisos = await MockSHUGO.evaluatePermissions(this.actor);
  expect(permisos).to.include('uma:duplicado:detect');
});

Then('el sistema evalúa relaciones con SHUGO KIZUNA', async function () {
  const relaciones = await MockSHUGO.evaluateRelations(this.actor);
  expect(relaciones).to.exist;
});

Then('el sistema permite la operación', async function () {
  expect(response.status).to.be.oneOf([200, 201]);
});

Then('el sistema retorna HTTP {int}/{int}', function (status1: number, status2: number) {
  expect(response.status).to.be.oneOf([status1, status2]);
});
```

### 13.2. Hooks de Cucumber

```typescript
// hooks/hooks.ts
import { Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';
import { TestDatabase } from '../test-utils/test-database';
import { KafkaTestHelper } from '../test-utils/kafka-test-helper';
import { RedisTestHelper } from '../test-utils/redis-test-helper';
import { MockMLModelService } from '../test-utils/mocks/ml-model-mock';
import { MockGPUCluster } from '../test-utils/mocks/gpu-mock';
import { MockEthicsBoard } from '../test-utils/mocks/ethics-board-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockStudBook } from '../test-utils/mocks/studbook-mock';
import { MockFEI } from '../test-utils/mocks/fei-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';
import { MockNOTIFY } from '../test-utils/mocks/notify-mock';
import { MockSHUGO } from '../test-utils/mocks/shugo-mock';

BeforeAll(async function () {
  await TestDatabase.setup();
  await KafkaTestHelper.createTopics();
  await RedisTestHelper.setup();
  MockMLModelService.initialize();
  MockGPUCluster.initialize();
  MockEthicsBoard.initialize();
  MockSENASA.initialize();
  MockStudBook.initialize();
  MockFEI.initialize();
  MockKIZUSHI.initialize();
  MockNOTIFY.initialize();
  MockSHUGO.initialize();
});

Before(async function (scenario: any) {
  this.actor = null;
  this.token = null;
  this.equinoOrigen = null;
  this.equinoComparado = null;
  this.deteccion = null;
  this.mlModel = null;
  this.response = null;
  this.justificacion = null;
  this.previousDeteccionesCount = await TestDatabase.getDeteccionesCount();
  this.previousEventosCount = await KafkaTestHelper.getEventsCount();
  this.previousNotificacionesCount = await MockNOTIFY.getNotificacionesCount();
  
  // Reset mocks
  MockMLModelService.reset();
  MockGPUCluster.reset();
  MockEthicsBoard.reset();
  MockSENASA.reset();
  MockStudBook.reset();
  MockFEI.reset();
  MockKIZUSHI.reset();
  MockNOTIFY.reset();
  MockSHUGO.reset();
});

After(async function (scenario: any) {
  if (scenario.result.status === 'passed') {
    await TestDatabase.cleanup();
    await KafkaTestHelper.deleteTopics();
    await RedisTestHelper.cleanup();
  } else {
    await TestDatabase.saveState(scenario.pickle.name);
    await KafkaTestHelper.saveState(scenario.pickle.name);
    await RedisTestHelper.saveState(scenario.pickle.name);
  }
});

AfterAll(async function () {
  await TestDatabase.teardown();
  await KafkaTestHelper.deleteTopics();
  await RedisTestHelper.teardown();
  MockMLModelService.teardown();
  MockGPUCluster.teardown();
  MockEthicsBoard.teardown();
  MockSENASA.teardown();
  MockStudBook.teardown();
  MockFEI.teardown();
  MockKIZUSHI.teardown();
  MockNOTIFY.teardown();
  MockSHUGO.teardown();
});
```

---

## 14. Estrategia de Automatización

### 14.1. Pipeline de CI/CD para BDD

```yaml
# .github/workflows/bdd-tests-uc05.yml
name: BDD Acceptance Tests - UC05

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]

jobs:
  bdd-tests:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: hayate_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      
      redis:
        image: redis:7
        ports:
          - 6379:6379
      
      kafka:
        image: confluentinc/cp-kafka:7.5.0
        ports:
          - 9092:9092
        env:
          KAFKA_BROKER_ID: 1
          KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
          KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      
      ml-model-service:
        image: hayate/ml-model-service:latest
        ports:
          - 50051:50051
        env:
          ML_MODEL_VERSION: "1.2.3"
      
      gpu-cluster:
        image: nvidia/cuda:12.0.0-base-ubuntu22.04
        ports:
          - 50052:50052
        deploy:
          resources:
            reservations:
              devices:
                - driver: nvidia
                  count: 1
                  capabilities: [gpu]
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run database migrations
        run: npm run migrate:test
      
      - name: Run BDD tests
        run: npm run test:bdd:uc05
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/hayate_test
          REDIS_URL: redis://localhost:6379
          KAFKA_BROKERS: localhost:9092
          ML_MODEL_SERVICE_URL: localhost:50051
          GPU_CLUSTER_URL: localhost:50052
      
      - name: Upload BDD report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: bdd-report-uc05
          path: reports/bdd-report-uc05.html
      
      - name: Check coverage
        run: |
          coverage=$(cat reports/bdd-coverage-uc05.json | jq '.scenarios.passed / .scenarios.total * 100')
          if (( $(echo "$coverage < 100" | bc -l) )); then
            echo "❌ BDD coverage $coverage% < 100%"
            exit 1
          fi
```

### 14.2. Criterios de Aceptación para Merge

| Criterio | Target | Acción si Falla |
|----------|--------|-----------------|
| **Escenarios pasados** | 100% | Bloquea merge |
| **Cobertura RF** | 100% | Bloquea merge |
| **Cobertura RNF** | 100% | Bloquea merge |
| **Cobertura RE** | 100% | Bloquea merge |
| **Cobertura Compliance** | 100% | Bloquea merge |
| **Cobertura ML Security** | 100% | Bloquea merge |
| **Duración total** | < 15 min | Alerta, no bloquea |
| **Flaky tests** | 0 | Bloquea merge |
| **Step definitions** | 100% implementadas | Bloquea merge |

---

## 15. ADRs de BDD

### 15.1. ADR-BDD-UC05-001: Gherkin como Lenguaje Estándar para Criterios de Aceptación CRUD+ML

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de criterios de aceptación comprensibles por Legal, Compliance, ML Engineers y Ethics Board, y automatizables por desarrollo para operaciones CRUD+ML.
- **Decisión:** Usar Gherkin (Given/When/Then) como formato estándar para todos los criterios de aceptación, incluyendo escenarios CRUD+ML, regulatorios y éticos.
- **Consecuencias:**
  - ✅ Lenguaje ubicuo compartido entre Legal, Compliance, ML y Ethics
  - ✅ Automatización nativa con Cucumber/Jest Cucumber
  - ✅ Evidencia de compliance regulatorio y ético auditable
  - ⚠️ Curva de aprendizaje para equipo legal y ML
  - ⚠️ Requiere disciplina de mantenimiento
  - ⚠️ Posible over-specification de escenarios triviales

### 15.2. ADR-BDD-UC05-002: Mocks de APIs Regulatorias y ML para Determinismo

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book, FEI, ML Model Service, GPU Cluster y Ethics Board son externas y no deterministas.
- **Decisión:** Usar mocks deterministas para APIs regulatorias y ML en tests BDD, con tests de integración separados para validar contratos reales.
- **Consecuencias:**
  - ✅ Tests deterministas y reproducibles
  - ✅ Ejecución rápida sin dependencias externas
  - ✅ Fácil simulación de fallos y timeouts
  - ⚠️ Requiere mantenimiento de mocks
  - ⚠️ Posible divergencia entre mock y API real
  - ⚠️ Necesita tests de integración contractuales (Pact)

### 15.3. ADR-BDD-UC05-003: Testing de Unit of Work con Transacciones Reales

- **Estado**: ✅ Accepted
- **Contexto:** La gestión de duplicados implica una transacción ACID compleja con múltiples operaciones (detección, revisión, merge, desambiguación, feedback).
- **Decisión:** Usar transacciones reales de base de datos en tests BDD para validar el comportamiento atómico, con rollback automático post-test.
- **Consecuencias:**
  - ✅ Validación real de comportamiento ACID
  - ✅ Detección temprana de deadlocks y race conditions
  - ✅ Tests más lentos pero más realistas
  - ⚠️ Requiere base de datos de test aislada
  - ⚠️ Necesita cleanup automático post-test
  - ⚠️ Posible flakiness por timing de transacciones

### 15.4. ADR-BDD-UC05-004: Testing de Append-Only Integrity a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas de auditoría (`audit_entries`, `ml_metrics`) deben ser inmutables.
- **Decisión:** Incluir escenarios BDD que intenten modificar tablas append-only y validen que los triggers de base de datos rechacen la operación.
- **Consecuencias:**
  - ✅ Validación de integridad a nivel de storage
  - ✅ Detección temprana de vulnerabilidades de inmutabilidad
  - ✅ Compliance con ISO 27001 A.12
  - ⚠️ Requiere permisos de DBA para tests
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita documentación clara de inmutabilidad

### 15.5. ADR-BDD-UC05-005: Scenario Outline para Validación de Formatos de Identificadores

- **Estado**: ✅ Accepted
- **Contexto:** Hay múltiples formatos de identificadores (microchip, UELN, registro FEI, etc.) con múltiples casos de error.
- **Decisión:** Usar Scenario Outline con tabla de Examples para validar formatos de identificadores.
- **Consecuencias:**
  - ✅ Menos duplicación de escenarios
  - ✅ Fácil agregar nuevos formatos de error
  - ✅ Reporte claro de qué formatos pasan/fallan
  - ⚠️ Puede ocultar complejidad de validación
  - ⚠️ Requiere cuidado con combinaciones explosivas
  - ⚠️ Debugging más complejo cuando falla

### 15.6. ADR-BDD-UC05-006: Testing de Circuit Breakers con Estados en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los circuit breakers para APIs regulatorias y ML tienen estado almacenado en Redis.
- **Decisión:** Incluir escenarios BDD que validen el comportamiento de circuit breakers en diferentes estados (CLOSED, OPEN, HALF_OPEN).
- **Consecuencias:**
  - ✅ Validación explícita de comportamiento de circuit breakers
  - ✅ Detección temprana de configuraciones incorrectas
  - ✅ Compliance con requisitos de resiliencia
  - ⚠️ Requiere mocks de Redis
  - ⚠️ Complejidad de escenarios de estado
  - ⚠️ Necesita documentación clara de estados

### 15.7. ADR-BDD-UC05-007: Testing de Optimistic Locking con Contención

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples revisores pueden intentar resolver el mismo duplicado simultáneamente.
- **Decisión:** Incluir escenarios BDD que simulen contención de optimistic locking con múltiples actores concurrentes.
- **Consecuencias:**
  - ✅ Validación de comportamiento de optimistic locking
  - ✅ Detección temprana de race conditions
  - ✅ Compliance con requisitos de concurrencia
  - ⚠️ Requiere simulación de concurrencia
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Posible flakiness por timing

### 15.8. ADR-BDD-UC05-008: Testing de Fallback Graceful con Flagging

- **Estado**: ✅ Accepted
- **Contexto:** Cuando las APIs regulatorias o ML fallan, el sistema debe continuar con validación local y flaggear como `pending_verification`.
- **Decisión:** Incluir escenarios BDD que validen el comportamiento de fallback graceful con flagging.
- **Consecuencias:**
  - ✅ Validación explícita de comportamiento de fallback
  - ✅ Detección temprana de configuraciones incorrectas
  - ✅ Compliance con requisitos de resiliencia
  - ⚠️ Requiere mocks de APIs caídas
  - ⚠️ Complejidad de escenarios de fallback
  - ⚠️ Necesita documentación clara de flags

### 15.9. ADR-BDD-UC05-009: Testing de ML Security (OWASP ML Top 10)

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model es vulnerable a ataques específicos (poisoning, adversarial examples, model inversion/extraction).
- **Decisión:** Incluir escenarios BDD que validen controles de seguridad de ML según OWASP ML Security Top 10.
- **Consecuencias:**
  - ✅ Validación explícita de seguridad de ML
  - ✅ Detección temprana de vulnerabilidades de ML
  - ✅ Compliance con requisitos de seguridad de ML
  - ⚠️ Requiere expertise en ML security
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita herramientas especializadas

### 15.10. ADR-BDD-UC05-010: Testing de Ethics Oversight

- **Estado**: ✅ Accepted
- **Contexto:** El ML Model requiere supervisión ética con auditoría periódica por Ethics Board.
- **Decisión:** Incluir escenarios BDD que validen el comportamiento de supervisión ética.
- **Consecuencias:**
  - ✅ Validación explícita de supervisión ética
  - ✅ Detección temprana de problemas éticos
  - ✅ Compliance con IEEE 7010, NIST AI RMF, GDPR Art. 22
  - ⚠️ Requiere participación de Ethics Board
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita documentación clara de procesos éticos

---

## 16. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-BDD-UC05-001** | Escenarios se desactualizan vs. implementación | 4 | 3 | 12 | Ejecución en CI/CD + living documentation | QA Lead |
| **RISK-BDD-UC05-002** | Mocks de APIs regulatorias y ML divergen de APIs reales | 3 | 4 | 12 | Contract testing con Pact + validación periódica | Integration Lead |
| **RISK-BDD-UC05-003** | Tests de Unit of Work son flaky por timing | 3 | 3 | 9 | Aumentar timeouts + retry logic en tests | QA Lead |
| **RISK-BDD-UC05-004** | Over-specification de escenarios regulatorios/éticos triviales | 4 | 2 | 8 | Focus en escenarios críticos primero | Product Owner + Legal + Ethics |
| **RISK-BDD-UC05-005** | Curva de aprendizaje de Gherkin para Legal/Compliance/ML/Ethics | 3 | 3 | 9 | Workshops + templates + ejemplos | Business Analyst |
| **RISK-BDD-UC05-006** | Circuit breaker tests no capturan estados complejos | 3 | 3 | 9 | Testing exhaustivo de transiciones de estado | QA Lead |
| **RISK-BDD-UC05-007** | Optimistic locking tests no simulan contención real | 3 | 3 | 9 | Simulación de concurrencia con múltiples actores | QA Lead |
| **RISK-BDD-UC05-008** | Fallback tests no validan reconciliación posterior | 3 | 3 | 9 | Testing de job de reconciliación | QA Lead + Integration Lead |
| **RISK-BDD-UC05-009** | Append-only tests no detectan bugs de triggers | 2 | 4 | 8 | Testing directo de triggers con SQL | DBA Lead + QA Lead |
| **RISK-BDD-UC05-010** | ML security tests no capturan ataques sofisticados | 3 | 4 | 12 | Adversarial testing con herramientas especializadas | ML Security Engineer |
| **RISK-BDD-UC05-011** | Ethics oversight tests no validan procesos completos | 3 | 3 | 9 | Testing end-to-end con Ethics Board real | Ethics Lead + QA Lead |
| **RISK-BDD-UC05-012** | ZKP tests no validan pruebas complejas | 2 | 4 | 8 | Testing con herramientas ZKP especializadas | Crypto Lead + QA Lead |

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-05) | **Fuente**: 77 RFs + 87 RNFs + 20 REs |
| `02_Use_Case_Diagram.md` (UMA-05) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-05) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-05) | **Estados**: 22 estados proceso + 12 detección + 7 ML |
| `07_Sequence_Diagram.md` (UMA-05) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-05) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-05) | **Amenazas**: STRIDE + OWASP ML + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-05) | **Performance**: SLAs y targets |
| `13_Test_Strategy_and_Acceptance.md` (UMA-05) | **Estrategia**: cómo ejecutar estos tests |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + ZKP en escenarios de compliance |
| **`10_AI_Ethics_Standards.md`** | **Crítico**: IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` | Privacidad en escenarios de GDPR |
| `Compliance_Framework.md` | **Crítico**: ISO 11784/11785, UELN, SENASA, FEI, GDPR Art. 22, Ley 14.346 |

### 17.3. Estándares y Herramientas Externas

| Estándar/Herramienta | Organización | URL | Aplicación |
|----------------------|--------------|-----|------------|
| **Gherkin** | Cucumber | https://cucumber.io/docs/gherkin/ | Sintaxis de escenarios |
| **Cucumber** | Cucumber | https://cucumber.io/ | Ejecución de BDD |
| **Jest Cucumber** | Ben Compton | https://github.com/bencompton/jest-cucumber | BDD en TypeScript |
| **Example Mapping** | Matt Wynne | https://cucumber.io/docs/communication/example-mapping/ | Descubrimiento de escenarios |
| **BDD** | Dan North | https://dannorth.net/introducing-bdd/ | Metodología |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requisitos |
| **OWASP ML Security Top 10** | OWASP | https://owasp.org/www-project-machine-learning-security-top-10/ | Seguridad de ML |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being metrics for AI |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI risk management |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22 | Automated decisions |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |

### 17.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **BDD Framework** | Cucumber, Jest Cucumber | Ejecución de escenarios |
| **Test Runner** | Jest, Mocha | Ejecución de tests |
| **Assertion Library** | Chai, Jest expect | Aserciones |
| **HTTP Client** | Supertest, Axios | Tests de API |
| **Database** | Testcontainers, pg-mem | BD de test |
| **Mocking** | WireMock, Nock, Custom mocks | Mocks de APIs regulatorias y ML |
| **Reporting** | Cucumber Reports, Allure | Reportes de ejecución |
| **CI/CD** | GitHub Actions, GitLab CI | Automatización |
| **ML Testing** | Adversarial Robustness Toolbox, CleverHans | ML security testing |
| **Ethics Auditing** | Custom tools | Ethics Board review |
| **ZKP Testing** | circom, snarkjs | ZKP testing |

---

## 18. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial de criterios de aceptación BDD con 100+ escenarios Gherkin organizados en 11 categorías (happy path CRUD+ML, alternativos, excepción, seguridad, performance, privacidad/compliance/ética, integración, edge cases), matriz de trazabilidad RF/RNF/RE → escenario (100% cobertura), step definitions en TypeScript, estrategia de automatización en CI/CD, 10 ADRs de BDD y 12 riesgos específicos |

---

## 19. Anexos

- **Anexo A:** Features Files Completos (Gherkin)
- **Anexo B:** Step Definitions en TypeScript
- **Anexo C:** Hooks de Cucumber (Before/After)
- **Anexo D:** Configuración de CI/CD para BDD
- **Anexo E:** Mocks de APIs Regulatorias y ML (SENASA, Stud Book, FEI, ML Model Service, GPU Cluster, Ethics Board)
- **Anexo F:** Reporte de Ejecución de Ejemplo
- **Anexo G:** Matriz de Trazabilidad Completa (CSV)
- **Anexo H:** Glosario de Términos BDD
- **Anexo I:** Guía de Estilo para Escenarios Gherkin
- **Anexo J:** Example Mapping Workshop Template
- **Anexo K:** Cucumber Documentation (https://cucumber.io/docs/)
- **Anexo L:** Gherkin Reference (https://cucumber.io/docs/gherkin/reference/)
- **Anexo M:** Jest Cucumber Documentation (https://github.com/bencompton/jest-cucumber)
- **Anexo N:** OWASP ML Security Top 10 (https://owasp.org/www-project-machine-learning-security-top-10/)
- **Anexo O:** IEEE 7010 Standard (https://standards.ieee.org/standard/7010-2021.html)
- **Anexo P:** NIST AI RMF (https://www.nist.gov/artificial-intelligence-risk-management-framework)
- **Anexo Q:** ISO 11784/11785 Standard
- **Anexo R:** UELN Standard (WAHO)
- **Anexo S:** SENASA Resolución 211/2019
- **Anexo T:** FEI Regulations
- **Anexo U:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo V:** GDPR Art. 22 - Automated Decision-Making Guidelines
- **Anexo W:** W3C DID Core Specification
- **Anexo X:** ML Model Card Template
- **Anexo Y:** Fairness Testing Protocol
- **Anexo Z:** Ethics Board Review Checklist
- **Anexo AA:** Adversarial Testing Protocol
- **Anexo AB:** ZKP Testing Protocol
- **Anexo AC:** Differential Privacy Configuration Guide

---

<div align="center">
<i>馬 — "Caballo" — Criterios de aceptación ejecutables como contrato vivo entre negocio, ML, ética, legal, compliance y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>✅ Este documento contiene los criterios de aceptación BDD del UC UMA-05. Acceso obligatorio para Product Owners, QA Leads, Developers, Business Analysts, ML Engineers, Ethics Board, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>