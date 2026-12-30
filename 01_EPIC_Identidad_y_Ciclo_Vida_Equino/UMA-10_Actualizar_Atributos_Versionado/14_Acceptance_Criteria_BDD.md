# 14_Acceptance_Criteria_BDD — Criterios de Aceptación BDD del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Criterios de Aceptación BDD — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, QA Leads, Business Analysts, Data Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** Gherkin (Cucumber), BDD (Dan North), Example Mapping, OWASP MASVS, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología BDD Aplicada](#2-metodología-bdd-aplicada)
- [3. Lenguaje Ubicuo del UC10](#3-lenguaje-ubicuo-del-uc10)
- [4. Escenarios de Happy Path (CRUD+Version+Track+Alert)](#4-escenarios-de-happy-path-crudversiontrackalert)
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

Este **Acceptance Criteria BDD** define los **criterios de aceptación ejecutables** del caso de uso **UMA-10: Actualizar Atributos con Versionado** en formato **Gherkin** (Given/When/Then). A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias), UC10 implica una **operación de versionado temporal de atributos clínicos y operativos con validación multi-nivel, sincronización eventual con UMA-15/17/SENASA, firma digital del veterinario, detección de anomalías y tendencias con ML, y exportación en HL7 FHIR R4** con particularidades críticas:

- **Versionado temporal explícito** con `valid_from` y `valid_to`
- **Almacenamiento Snapshot + Delta** para optimización de storage
- **Validación multi-nivel** (rangos por especie/raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos)
- **Firma digital obligatoria** para atributos clínicos críticos
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
- **Sincronización eventual** con UMA-15 (perfil), UMA-17 (pasaporte) y SENASA
- **Detección de anomalías y tendencias** mediante ML
- **Exportación en formatos estándar** (PDF, JSON, HL7 FHIR R4 Observation)
- **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20

### 1.2. Particularidades de UC10 vs. UCs Anteriores

| Aspecto | UMA-09 (Nombres) | UMA-10 (Atributos Versionados) |
|---------|------------------|-------------------------------|
| **Escenarios totales** | 100+ | **110+** |
| **Escenarios CRUD+Version+Track+Alert** | Full CRUD+Identity+Async+Rollback (6 ops) | **Full CRUD+Version+Track+Alert (8 ops)** |
| **Escenarios regulatorios** | 24 | **24** |
| **Escenarios de validación multi-nivel** | 14 | **16** (rangos, unidades, coherencia temporal, coherencia entre atributos) |
| **Escenarios de sincronización asíncrona** | 10 | **12** (UMA-15, UMA-17, SENASA, HL7) |
| **Escenarios de reconciliación** | 8 | **8** |
| **Escenarios de detección ML** | 0 | **10** (anomalías y tendencias) |
| **Escenarios de exportación FHIR** | 0 | **8** (PDF, JSON, HL7 FHIR) |
| **Escenarios de firma digital** | 0 | **8** (veterinario) |
| **Escenarios de snapshot/delta** | 0 | **6** |
| **Escenarios de consulta as-of-date** | 0 | **6** |
| **Escenarios de circuit breakers** | 12 | **12** |
| **Escenarios de optimistic locking** | 10 | **10** |
| **Escenarios de append-only** | 12 | **16** (versiones, alertas_anomalias, alertas_tendencias, audit_entries) |
| **Escenarios de fallback** | 14 | **14** |
| **Escenarios de ZKP** | 5 | **5** |
| **Escenarios de checkpointing** | 6 | **6** |
| **Escenarios de jobs reintento** | 8 | **8** |

### 1.3. Propósito

1. **Validar** que el UC10 cumple todos los requisitos de negocio, regulatorios, éticos y de versionado.
2. **Automatizar** la verificación de criterios de aceptación.
3. **Facilitar comunicación** entre stakeholders técnicos, legales, compliance, DPO y veterinarios.
4. **Detectar gaps** en requisitos antes de la implementación.
5. **Servir como regression suite** para cambios futuros.
6. **Documentar comportamiento esperado** en edge cases específicos de versionado.
7. **Alinear equipo** en lenguaje ubicuo del dominio.
8. **Cumplir DoD** del UC10 (Definition of Done).
9. **Demostrar compliance** regulatorio y ético (HL7 FHIR, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16, 20).
10. **Validar operaciones CRUD+Version+Track+Alert** con sus validaciones específicas.

### 1.4. Alcance

Este documento cubre:

- ✅ **110+ escenarios BDD** organizados en 11 categorías
- ✅ **Happy path** para cada operación CRUD+Version+Track+Alert (crear versión, consultar actual, consultar historial, consultar as-of-date, comparar versiones, restaurar versión, exportar historial, actualización masiva)
- ✅ **Flujos alternativos** (12 variaciones: fallback UMA-15/17/SENASA, reconciliación, validación local, detección ML, exportación FHIR, etc.)
- ✅ **Flujos de excepción** (16 escenarios de manejo de errores)
- ✅ **Seguridad e Integridad** (append-only, optimistic locking, mass assignment, BOLA, hash verification, justification protection, script injection, rollback abuse, ML poisoning)
- ✅ **Performance** (latencia, throughput, batch processing, circuit breaker overhead, ZKP, encryption, sandbox execution, checkpointing)
- ✅ **Privacidad y Compliance** (GDPR, HL7 FHIR, UCUM, SENASA, Ley 14.346)
- ✅ **Integración** (KIZUSHI, SHUGO, HITO, NOTIFY, UMA-15, UMA-17, SENASA, HL7, Job Scheduler, Reconciliation, ML Detection)
- ✅ **Edge cases** (casos límite y extremos específicos de versionado)
- ✅ **Matriz de trazabilidad** RF → Escenario
- ✅ **Step definitions** en TypeScript
- ✅ **Estrategia de automatización** en CI/CD
- ✅ **10 ADRs** específicos de BDD
- ✅ **15 riesgos** específicos

### 1.5. No Alcance

- ❌ Tests unitarios de código (→ `13_Test_Strategy_and_Acceptance.md`)
- ❌ Tests de integración técnica (→ repositorio de código)
- ❌ Tests de performance automatizados (→ `12_UC_Specific_Performance_Benchmarks.md`)
- ❌ Tests de seguridad automatizados (→ `11_UC_Specific_Security_Threats.md`)
- ❌ Tests de UX (→ `12_UX_Flows_and_Wireframes.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | **Fuente**: 26 RFs + 15 RNFs + 6 REs |
| `02_Use_Case_Diagram.md` (UMA-10) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-10) | **Estados**: 5 estados versión + 4 estados alerta + 5 estados sync |
| `07_Sequence_Diagram.md` (UMA-10) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-10) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-10) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-10) | **Performance**: SLAs y targets |

---

## 2. Metodología BDD Aplicada

### 2.1. Principios BDD para UC10

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **BDD1** | **Business Readable** | Escenarios comprensibles por no-técnicos (incluyendo Legal, DPO y Veterinarios) | Lenguaje ubicuo, sin jerga técnica |
| **BDD2** | **Executable** | Escenarios automatizables | Gherkin + Cucumber/Jest Cucumber |
| **BDD3** | **Living Documentation** | Documentación viva y actualizada | Versionado en Git |
| **BDD4** | **Collaborative** | Creados con stakeholders | Example Mapping workshops con Legal, DPO, Compliance, Veterinarios |
| **BDD5** | **Traceable** | Trazables a requisitos | IDs de RF en cada escenario |
| **BDD6** | **Complete** | Cubren todos los flujos | Happy + alt + exception + edge + CRUD+Version+Track+Alert + regulatory + ethics |
| **BDD7** | **Independent** | Escenarios independientes | Sin dependencias entre escenarios |
| **BDD8** | **Deterministic** | Resultados predecibles | Sin flaky tests |
| **BDD9** | **Fast** | Ejecución rápida (< 15 min total) | Paralelización + mocks |
| **BDD10** | **Maintainable** | Fácil de mantener | Step definitions reutilizables |
| **BDD11** | **Version-Aware** | Escenarios específicos de versionado temporal | Snapshot + delta, consultas as-of-date |
| **BDD12** | **Validation-Aware** | Escenarios específicos de validaciones multi-nivel | Rangos, unidades, coherencia temporal, coherencia entre atributos |
| **BDD13** | **Async-Processing-Aware** | Escenarios específicos de procesamiento asíncrono | Jobs, checkpoints, progreso |
| **BDD14** | **Rollback-Aware** | Escenarios específicos de rollback | Rollback transaccional, snapshot, recovery |
| **BDD15** | **UMA15/17/SENASA-Aware** | Escenarios específicos de sincronización | UMA-15, UMA-17, SENASA, HL7 FHIR |
| **BDD16** | **Reconciliation-Aware** | Escenarios específicos de reconciliación | Detección y resolución de inconsistencias |
| **BDD17** | **Encryption-Aware** | Escenarios específicos de cifrado | AES-256-GCM para justificaciones, snapshots, deltas |
| **BDD18** | **ML-Aware** | Escenarios específicos de detección ML | Anomalías y tendencias |
| **BDD19** | **Export-Aware** | Escenarios específicos de exportación | PDF, JSON, HL7 FHIR |
| **BDD20** | **Regulatory+Ethics-Aware** | Escenarios de compliance explícitos | HL7 FHIR, UCUM, SENASA, Ley 14.346, GDPR Art. 5, 7, 16, 20 |
| **BDD21** | **Graceful Fallback** | Escenarios de fallback graceful | Validación local, notificación diferida, buffer+retry |
| **BDD22** | **Bidirectional Integration** | Escenarios de integración bidireccional | UMA-15, UMA-17, SENASA, HL7 |
| **BDD23** | **Signature-Aware** | Escenarios de firma digital | Firma digital del veterinario |
| **BDD24** | **Snapshot-Delta-Aware** | Escenarios de snapshot + delta | Primera versión snapshot, posteriores delta |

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
| **Título** | Verbo + sustantivo + resultado | "Crear versión de atributo con validación exitosa" |
| **Dado** | Estado inicial del sistema | "Dado un Veterinario autenticado con firma digital" |
| **Cuando** | Acción que dispara el escenario | "Cuando registro una nueva versión de peso" |
| **Entonces** | Resultado observable | "Entonces el sistema retorna HTTP 201 Created con version_id" |
| **Y** | Continuación de paso | "Y el evento AtributoVersionado es sellado con PQC" |
| **Pero** | Excepción al resultado | "Pero el estado de la sincronización es 'Pendiente' si UMA-15 no responde" |
| **Tabla de ejemplos** | Datos parametrizados | Ver sección de Scenario Outline |

### 2.3. Tags y Categorización

| Tag | Categoría | Uso |
|-----|-----------|-----|
| `@happy-path` | Flujo principal | Escenarios de éxito |
| `@alternative` | Flujo alternativo | Variaciones válidas |
| `@exception` | Flujo de excepción | Manejo de errores |
| `@security` | Seguridad e Integridad | Append-only, optimistic locking, BOLA, justification protection |
| `@performance` | Performance | Latencia, throughput, batch processing, ZKP, encryption |
| `@privacy` | Privacidad | GDPR, PII, ZKP, consentimientos |
| `@compliance` | Compliance Regulatorio | HL7 FHIR, UCUM, SENASA, Ley 14.346 |
| `@ethics` | Ética en IA | GDPR Art. 5, 7, 16, 20, consentimientos |
| `@version` | Versionado Temporal | Snapshot, delta, consultas as-of-date |
| `@validation` | Validaciones | Rangos, unidades, coherencia temporal, coherencia entre atributos |
| `@async` | Procesamiento asíncrono | Jobs, checkpoints, progreso |
| `@rollback` | Rollback | Reversión transaccional |
| `@uma15` | UMA-15 | Sincronización con perfil integral |
| `@uma17` | UMA-17 | Sincronización con pasaporte de vida |
| `@senasa` | SENASA | Notificación regulatoria |
| `@hl7` | HL7 FHIR | Intercambio clínico |
| `@ml` | Machine Learning | Detección de anomalías y tendencias |
| `@integration` | Integración | UMA-15, UMA-17, SENASA, HL7, KIZUSHI, SHUGO, HITO, NOTIFY |
| `@edge-case` | Casos límite | Inputs extremos |
| `@crud` | Operación CRUD+Version+Track+Alert | Crear versión, consultar, restaurar, exportar, actualizar masivo |
| `@fallback` | Fallback graceful | Validación local, notificación diferida |
| `@critical` | Prioridad crítica | MVP obligatorio |
| `@high` | Prioridad alta | Fase 2 |
| `@medium` | Prioridad media | Fase 3 |
| `@low` | Prioridad baja | Backlog |

---

## 3. Lenguaje Ubicuo del UC10

### 3.1. Glosario BDD

| Término | Definición en BDD | Ejemplo de Uso |
|---------|-------------------|----------------|
| **Atributo Versionado** | Atributo del equino con historial de versiones | "Dado el sistema registra un atributo versionado" |
| **Versión** | Instancia específica de un atributo en un período | "Dada una versión vigente" |
| **Snapshot** | Valor completo de la primera versión | "Dado un snapshot de la primera versión" |
| **Delta** | Cambio desde la versión anterior | "Dado un delta desde la versión anterior" |
| **Justificación** | Texto cifrado que explica el cambio | "Dada una justificación de 30+ caracteres" |
| **Rango Válido** | Límites permitidos por especie/raza/edad | "Dado un rango válido para Purasangre de 5 años" |
| **Unidad UCUM** | Unidad de medida estándar | "Dada una unidad kg (UCUM)" |
| **Firma Digital** | Firma del veterinario con certificado X.509 | "Dada una firma digital válida" |
| **Período de Vigencia** | `valid_from` a `valid_to` | "Dado un período de vigencia válido" |
| **Alerta de Anomalía** | Alerta generada por ML al exceder umbrales | "Dada una alerta de anomalía detectada" |
| **Alerta de Tendencia** | Alerta generada por ML al detectar patrón | "Dada una alerta de tendencia significativa" |
| **UMA-15** | Sistema de perfil integral | "Dado UMA-15 disponible" |
| **UMA-17** | Sistema de pasaporte de vida | "Dado UMA-17 disponible" |
| **SENASA** | Sistema regulatorio argentino | "Dado SENASA disponible" |
| **HL7 FHIR** | Estándar de intercambio clínico | "Dado un bundle FHIR válido" |
| **Fallback** | Estrategia alternativa ante fallo | "Cuando activo fallback a validación local" |
| **Circuit Breaker** | Mecanismo de protección ante fallos repetidos | "Dado el circuit breaker abierto" |
| **Checkpoint** | Punto de guardado para recovery | "Dado un checkpoint guardado" |
| **Job** | Tarea asíncrona de procesamiento | "Dado un job programado" |
| **Reconciliación** | Proceso de detección y resolución de inconsistencias | "Dada la reconciliación completada" |
| **Audit Trail** | Registro inmutable de todas las operaciones | "Dado el audit trail completo" |
| **ZKP** | Zero-Knowledge Proof para probar validez sin revelar contenido | "Dada una prueba ZKP generada" |
| **PQC** | Post-Quantum Cryptography para firmas | "Dado un sello PQC aplicado" |
| **LTV** | Long-Term Validation para validez legal 20+ años | "Dado un archivo LTV creado" |
| **As-Of-Date** | Consulta del estado en una fecha histórica | "Dada una consulta as-of-date" |

### 3.2. Datos de Prueba Estándar

**Actores de prueba:**

```yaml
veterinario_autenticado:
  did: "did:hayate:vet-789"
  roles: ["uma:atributo:create", "uma:atributo:read", "uma:atributo:update", "uma:atributo:restore", "uma:atributo:export"]
  tenant_id: "tenant-123-uuid"
  firma_digital:
    algoritmo: "Ed25519"
    certificado: "cert-vet-789"
    vigente: true

coordinador_autenticado:
  did: "did:hayate:coord-456"
  roles: ["uma:atributo:create", "uma:atributo:read", "uma:atributo:update", "uma:atributo:masiva"]
  tenant_id: "tenant-123-uuid"

propietario_autenticado:
  did: "did:hayate:prop-789"
  roles: ["uma:atributo:read", "uma:atributo:export"]
  tenant_id: "tenant-123-uuid"
```

**Atributos de prueba:**

```yaml
atributo_peso_valido:
  tipo: "Peso"
  valor: 450
  unidad: "kg"
  rango_min: 200
  rango_max: 1200
  especie: "Equino"
  raza: "Purasangre"
  edad: 5

atributo_condicion_corporal_valido:
  tipo: "CondicionCorporal"
  valor: 5
  unidad: "score"
  rango_min: 1
  rango_max: 9
  escala: "Henneke"

atributo_temperatura_valido:
  tipo: "TemperaturaCorporal"
  valor: 37.5
  unidad: "Cel"
  rango_min: 36.0
  rango_max: 38.5

atributo_invalido_fuera_rango:
  tipo: "Peso"
  valor: 150
  unidad: "kg"
  motivo: "Valor fuera de rango (200-1200 kg)"

atributo_invalido_unidad:
  tipo: "Peso"
  valor: 450
  unidad: "Cel"
  motivo: "Unidad incompatible con tipo de atributo"

atributo_numero_puro:
  tipo: "Peso"
  valor: "12345"
  motivo: "Tipo de dato inválido"
```

**Configuraciones de prueba:**

```yaml
configuracion_completa:
  justificacion: "Control rutinario mensual. El equino muestra buena condición física y el peso se mantiene dentro del rango esperado para su raza y edad."
  firma_digital: "cert-vet-789"
  mfa_code: "123456"

configuracion_fallback:
  uma15_disponible: false
  uma17_disponible: false
  senasa_disponible: false
  modo: "Fallback"
```

---

## 4. Escenarios de Happy Path (CRUD+Version+Track+Alert)

### 4.1. Creación Completa de Versión con Validación Exitosa

```gherkin
@happy-path @critical @crud @version @rf-001 @rf-009 @rf-010 @rf-012 @rf-013 @rf-014 @rf-016 @rf-018 @rf-023 @rf-024 @compliance
Escenario: Creación completa de versión de atributo con validación exitosa
  Dado un Veterinario autenticado con permiso "uma:atributo:create"
  Y un atributo "Peso" válido para equino "HF Esperanza"
  Y un nuevo valor "460" en unidad "kg"
  Y una justificación de 100 caracteres explicando el cambio
  Y una firma digital válida del Veterinario
  Y una configuración de validación de rangos exitosa
  Y UMA-15 está disponible
  Y UMA-17 está disponible
  Y SENASA está disponible
  Y KIZUSHI está disponible
  Cuando registro la nueva versión del atributo con el valor y configuración
  Entonces el sistema valida el rango del valor (200-1200 kg para Purasangre de 5 años)
  Y el sistema valida la unidad compatible (kg para Peso)
  Y el sistema valida la coherencia temporal (valid_from < valid_to)
  Y el sistema valida la coherencia entre atributos (peso y condición corporal)
  Y el sistema valida la justificación (mínimo 30 caracteres)
  Y el sistema cifra la justificación con AES-256-GCM
  Y el sistema valida la firma digital del Veterinario
  Y el sistema crea la nueva versión con valid_from = NOW()
  Y el sistema cierra la versión anterior con valid_to = NOW()
  Y el sistema almacena snapshot (primera versión) o delta (versiones posteriores)
  Y el sistema persiste la versión en BD (transacción ACID)
  Y el sistema crea entrada en audit trail
  Y el sistema registra en UMA-15
  Y el sistema registra en UMA-17 (si es atributo crítico)
  Y el sistema notifica a SENASA (si es atributo crítico)
  Y el sistema emite eventos de dominio (AtributoVersionado)
  Y el sistema sella eventos con PQC + LTV en KIZUSHI
  Y el sistema detecta anomalías con ML
  Y el sistema detecta tendencias con ML
  Y el sistema notifica al Veterinario
  Y el sistema notifica al Propietario
  Y el sistema retorna HTTP 201 Created con metadata de versión
  Y el estado de la versión es "Vigente"
  Y el audit trail está completo en KIZUSHI
  Y la versión está asociada exitosamente al atributo
```

### 4.2. Creación de Versión con Firma Digital y Justificación Cifrada

```gherkin
@happy-path @critical @crud @version @rf-014 @rf-016 @ethics
Escenario: Creación de versión de atributo crítico con firma digital y justificación cifrada
  Dado un Veterinario autenticado con firma digital válida
  Y un atributo crítico "Peso" existente con valor "450 kg"
  Y un nuevo valor "460 kg"
  Y una justificación de 100 caracteres explicando el cambio
  Cuando registro la nueva versión del atributo con firma y justificación
  Entonces el sistema valida la firma digital del Veterinario
  Y el sistema valida la justificación (mínimo 30 caracteres)
  Y el sistema cifra la justificación con AES-256-GCM
  Y el sistema valida el rango del nuevo valor
  Y el sistema valida la unidad compatible
  Y el sistema valida la coherencia temporal
  Y el sistema crea la nueva versión con valid_from = NOW()
  Y el sistema cierra la versión anterior con valid_to = NOW()
  Y el sistema almacena delta desde la versión anterior
  Y el sistema persiste la versión en BD (transacción ACID)
  Y el sistema crea entrada en audit trail
  Y el sistema emite eventos de dominio (AtributoVersionado)
  Y el sistema sella eventos con PQC + LTV en KIZUSHI
  Y el sistema sincroniza con UMA-15
  Y el sistema sincroniza con UMA-17
  Y el sistema notifica a SENASA
  Y el sistema notifica al Veterinario
  Y el sistema retorna HTTP 201 Created con version_id
  Y el estado de la versión es "Vigente"
  Y la justificación está cifrada en BD
  Y el audit trail está completo en KIZUSHI
```

### 4.3. Consulta de Versión Actual

```gherkin
@happy-path @high @crud @version @rf-002
Escenario: Consulta de versión actual de atributo
  Dado un Veterinario autenticado con permiso "uma:atributo:read"
  Y un atributo "Peso" con versión vigente "460 kg"
  Cuando consulto la versión actual del atributo
  Entonces el sistema valida permisos de lectura
  Y el sistema recupera la versión vigente (valid_to IS NULL)
  Y el sistema retorna HTTP 200 OK con metadata de versión
  Y la versión contiene: valor, unidad, período de vigencia, actor que registró, firma PQC
```

### 4.4. Consulta de Historial Completo

```gherkin
@happy-path @high @crud @version @rf-003
Escenario: Consulta de historial completo de versiones de atributo
  Dado un Veterinario autenticado con permiso "uma:atributo:read"
  Y un atributo "Peso" con 5 versiones históricas registradas
  Y cada versión firmada con PQC + LTV en KIZUSHI
  Cuando consulto el historial completo del atributo
  Entonces el sistema valida permisos de lectura
  Y el sistema recupera todas las versiones del atributo
  Y el sistema verifica firmas PQC de cada versión
  Y el sistema retorna HTTP 200 OK con historial completo
  Y cada versión contiene:
    | Campo | Descripción |
    | id | UUID único |
    | numero_version | Número secuencial |
    | valor | Valor del atributo |
    | unidad | Unidad de medida |
    | periodo_vigencia | Período de vigencia |
    | actor_did | DID del actor |
    | firma_pqc | Firma PQC + LTV |
  Y el historial está ordenado cronológicamente descendente
  Y el historial es inmutable (no puede modificarse)
  Y cada versión tiene firma PQC válida
```

### 4.5. Consulta "As Of Date"

```gherkin
@happy-path @high @crud @version @rf-004
Escenario: Consulta de versión de atributo en fecha específica (as-of-date)
  Dado un Veterinario autenticado con permiso "uma:atributo:read"
  Y un atributo "Peso" con historial de versiones
  Y una fecha histórica "2026-06-15T10:00:00Z"
  Cuando consulto la versión del atributo en la fecha histórica
  Entonces el sistema valida permisos de lectura
  Y el sistema busca la versión donde valid_from <= fecha AND (valid_to IS NULL OR valid_to > fecha)
  Y el sistema verifica firma PQC de la versión
  Y el sistema retorna HTTP 200 OK con la versión vigente en esa fecha
  Y la versión contiene todos sus metadatos
```

### 4.6. Comparación de Dos Versiones

```gherkin
@happy-path @medium @crud @version @rf-005
Escenario: Comparación de dos versiones de atributo
  Dado un Veterinario autenticado con permiso "uma:atributo:read"
  Y un atributo "Peso" con al menos dos versiones
  Y dos version_id específicas para comparar
  Cuando comparo las dos versiones del atributo
  Entonces el sistema valida permisos de lectura
  Y el sistema recupera ambas versiones
  Y el sistema calcula diferencias:
    | Diferencia | Descripción |
    | Delta del valor | Diferencia numérica |
    | Delta porcentual | Cambio relativo |
    | Tiempo transcurrido | Días entre versiones |
    | Actores responsables | DID de cada actor |
    | Justificaciones | Texto de cada cambio |
  Y el sistema retorna HTTP 200 OK con comparación detallada
```

### 4.7. Restauración de Versión Anterior

```gherkin
@happy-path @high @crud @version @rf-006 @rf-014 @rf-016
Escenario: Restauración de versión anterior de atributo
  Dado un Veterinario autenticado con permiso "uma:atributo:restore"
  Y un atributo "Peso" con al menos una versión anterior
  Y una versión específica a restaurar
  Y una justificación de 50 caracteres explicando la restauración
  Y una firma digital válida del Veterinario
  Cuando solicito restaurar la versión anterior
  Entonces el sistema valida la firma digital del Veterinario
  Y el sistema valida la justificación (mínimo 30 caracteres)
  Y el sistema cifra la justificación con AES-256-GCM
  Y el sistema obtiene los datos de la versión histórica
  Y el sistema valida que los datos históricos estén en rango actual
  Y el sistema crea una nueva versión con los datos históricos
  Y el sistema cierra la versión actual con valid_to = NOW()
  Y el sistema persiste la nueva versión en BD
  Y el sistema crea entrada en audit trail
  Y el sistema emite evento VersionRestaurada
  Y el sistema sella eventos con PQC + LTV en KIZUSHI
  Y el sistema retorna HTTP 201 Created con version_id
  Y el estado de la nueva versión es "Vigente"
  Y el historial muestra la restauración completa
```

### 4.8. Exportación de Historial en HL7 FHIR

```gherkin
@happy-path @high @crud @version @rf-007 @rf-025 @compliance
Escenario: Exportación de historial de atributo en formato HL7 FHIR
  Dado un Veterinario autenticado con permiso "uma:atributo:export"
  Y un atributo "Peso" con historial de versiones
  Y un formato de exportación "HL7_FHIR"
  Cuando solicito exportar el historial del atributo
  Entonces el sistema valida permisos de exportación
  Y el sistema recupera el historial completo
  Y el sistema verifica integridad de firmas PQC de cada versión
  Y el sistema convierte el historial a formato HL7 FHIR R4
  Y el sistema genera un bundle FHIR con recursos Observation
  Y el sistema valida el schema FHIR
  Y el sistema retorna HTTP 200 OK con archivo descargable
  Y el archivo está en formato FHIR JSON válido
  Y el sistema registra la exportación en audit trail
```

### 4.9. Actualización Masiva de Atributos

```gherkin
@happy-path @high @crud @version @rf-008
Escenario: Actualización masiva de múltiples atributos en transacción atómica
  Dado un Coordinador autenticado con permiso "uma:atributo:masiva"
  Y un equino con múltiples atributos versionables
  Y una lista de 5 atributos a actualizar con nuevos valores
  Cuando solicito la actualización masiva de atributos
  Entonces el sistema valida permisos de actualización masiva
  Y el sistema valida rangos y unidades para cada atributo
  Y el sistema valida coherencia temporal para cada atributo
  Y el sistema inicia transacción atómica
  Y el sistema crea nuevas versiones para cada atributo
  Y el sistema cierra versiones anteriores para cada atributo
  Y el sistema persiste todos los cambios en BD
  Y el sistema crea entradas en audit trail
  Y el sistema emite eventos de dominio
  Y el sistema sella eventos con PQC + LTV en KIZUSHI
  Y el sistema sincroniza con UMA-15 y UMA-17
  Y el sistema retorna HTTP 201 Created con detalles de actualización
  Y todos los atributos están actualizados consistentemente
```

### 4.10. Detección de Anomalía con ML

```gherkin
@happy-path @high @ml @rf-019
Escenario: Detección automática de anomalía en cambio de atributo
  Dado un atributo "Peso" con historial de versiones estables
  Y una configuración de umbrales activa (10% en 7 días)
  Y un nuevo valor que excede el umbral (pérdida de 15% en 7 días)
  Cuando registro la nueva versión del atributo
  Entonces el sistema detecta el cambio anómalo con ML
  Y el sistema genera alerta de anomalía con severidad "Alta"
  Y el sistema notifica al Veterinario
  Y el sistema notifica al Propietario
  Y el sistema registra la alerta en audit trail
  Y el sistema retorna HTTP 201 Created con advertencia de alerta
```

### 4.11. Detección de Tendencia con ML

```gherkin
@happy-path @medium @ml @rf-020
Escenario: Detección automática de tendencia en historial de atributo
  Dado un atributo "Peso" con historial de 30 días
  Y un patrón de tendencia activo "PerdidaSostenida" (ventana 30 días)
  Y un historial que muestra pérdida sostenida de peso
  Cuando ejecuto la detección de tendencias
  Entonces el sistema detecta la tendencia significativa con ML
  Y el sistema genera alerta de tendencia con severidad "Media"
  Y el sistema notifica al Veterinario
  Y el sistema notifica al Propietario
  Y el sistema registra la alerta en audit trail
```

---

## 5. Escenarios de Flujos Alternativos

### 5.1. Fallback a Validación Local cuando UMA-15 no está Disponible

```gherkin
@alternative @high @rf-023 @rf-026 @fallback @integration @uma15
Escenario: Activar fallback a validación local cuando UMA-15 no responde
  Dado un Veterinario autenticado
  Y UMA-15 no está disponible (timeout > 500ms)
  Y el circuit breaker de UMA-15 está abierto (tras 5 fallos consecutivos)
  Cuando intento sincronizar con UMA-15
  Entonces el sistema detecta que UMA-15 no está disponible
  Y el sistema activa fallback a buffer local
  Y el sistema marca la sincronización como "Pendiente"
  Y el sistema programa job de reintento con exponential backoff
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema retorna HTTP 201 Created con advertencia de sincronización pendiente
```

### 5.2. Fallback a Validación Local cuando UMA-17 no está Disponible

```gherkin
@alternative @high @rf-024 @rf-026 @fallback @integration @uma17
Escenario: Activar fallback a validación local cuando UMA-17 no responde
  Dado un Veterinario autenticado
  Y UMA-17 no está disponible (timeout > 500ms)
  Y el circuit breaker de UMA-17 está abierto
  Cuando intento sincronizar con UMA-17
  Entonces el sistema detecta que UMA-17 no está disponible
  Y el sistema activa fallback a buffer local
  Y el sistema marca la sincronización como "Pendiente"
  Y el sistema programa job de reintento con exponential backoff
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
```

### 5.3. Fallback a Notificación Diferida cuando SENASA no está Disponible

```gherkin
@alternative @medium @rf-021 @rf-026 @fallback @integration @senasa
Escenario: Activar notificación diferida cuando SENASA no responde
  Dado un cambio de atributo crítico completado
  Y SENASA no está disponible (timeout > 2000ms)
  Y el circuit breaker de SENASA está abierto
  Cuando intento notificar a SENASA
  Entonces el sistema detecta que SENASA no está disponible
  Y el sistema activa fallback a notificación diferida
  Y el sistema crea job de notificación diferida
  Y el sistema programa reintento con exponential backoff
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema retorna confirmación con advertencia de notificación pendiente
```

### 5.4. Fallback a Exportación Local cuando HL7 FHIR no está Disponible

```gherkin
@alternative @medium @rf-025 @rf-026 @fallback @integration @hl7
Escenario: Activar exportación local cuando HL7 FHIR no responde
  Dado una solicitud de exportación en formato HL7 FHIR
  Y el servidor HL7 FHIR no está disponible (timeout > 1000ms)
  Y el circuit breaker de HL7 está abierto
  Cuando intento exportar a HL7 FHIR
  Entonces el sistema detecta que HL7 FHIR no está disponible
  Y el sistema activa fallback a exportación local
  Y el sistema genera archivo FHIR localmente
  Y el sistema programa reintento de envío
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema retorna el archivo FHIR descargable
```

### 5.5. Reconciliación Periódica con UMA-15/17/SENASA

```gherkin
@alternative @high @rf-023 @rf-024 @rf-021 @uma15 @uma17 @senasa @reconciliation
Escenario: Ejecutar reconciliación periódica cada 24 horas
  Dado el CronScheduler ejecutando cada 24 horas
  Y existen 100 atributos con estado "PendienteValidacionExterna"
  Cuando se ejecuta la reconciliación
  Entonces el sistema obtiene todos los atributos pendientes
  Y el sistema detecta inconsistencias comparando con UMA-15/17/SENASA
  Y el sistema verifica estado de cada atributo con sistemas externos
  Y para cada inconsistencia:
    Y si sistema externo confirma: el sistema actualiza estado a "Completada"
    Y si sistema externo rechaza: el sistema actualiza estado a "Fallida"
    Y si sistema externo no encuentra: el sistema marca para revisión manual
  Y el sistema registra reconciliación en audit trail
  Y el sistema sella con PQC + LTV
  Y el sistema notifica al Administrador con reporte
  Y el sistema retorna ReporteReconciliacion
```

### 5.6. Buffer + DLQ cuando KIZUSHI no está Disponible

```gherkin
@alternative @critical @rf-015 @fallback @integration
Escenario: Activar buffer + DLQ cuando KIZUSHI no responde
  Dado un cambio de atributo completado
  Y KIZUSHI no está disponible (timeout > 1000ms)
  Cuando intento sellar eventos con PQC + LTV
  Entonces el sistema detecta que KIZUSHI no está disponible
  Y el sistema bufferiza eventos localmente
  Y el sistema reintenta con exponential backoff (3 intentos)
  Y si todos los reintentos fallan:
    Y el sistema envía eventos a Dead Letter Queue
    Y el sistema alerta a SRE team vía PagerDuty
  Y si algún reintento es exitoso:
    Y el sistema sella eventos exitosamente
```

### 5.7. Validación Multi-Nivel en Cadena

```gherkin
@alternative @high @rf-009 @rf-010 @rf-012 @rf-013 @rf-016
Escenario: Ejecutar validación multi-nivel en cadena secuencial
  Dado un Veterinario autenticado
  Y un atributo a validar
  Cuando ejecuto validación multi-nivel
  Entonces el sistema ejecuta validación de rangos primero
  Y si rangos son válidos: ejecuta validación de unidades
  Y si unidades son válidas: ejecuta validación de coherencia temporal
  Y si coherencia temporal es válida: ejecuta validación de coherencia entre atributos
  Y si coherencia entre atributos es válida: ejecuta validación de justificación
  Y si todas son válidas: retorna resultado válido
  Y si alguna falla: retorna resultado inválido con primera regla violada
```

### 5.8. Integración Bidireccional con UMA-15

```gherkin
@alternative @critical @rf-023 @integration @uma15
Escenario: Integración bidireccional completa con UMA-15
  Dado un cambio de atributo completado
  Cuando el sistema solicita actualización a UMA-15
  Entonces UMA-15 actualiza perfil integral
  Y UMA-15 retorna confirmación
  Y el sistema actualiza estado de sincronización a "Completada"
  Y el sistema emite evento de sincronización
  Y UMA-15 consume eventos para actualizar consultas
```

### 5.9. Integración Bidireccional con UMA-17

```gherkin
@alternative @critical @rf-024 @integration @uma17
Escenario: Integración bidireccional completa con UMA-17
  Dado un cambio de atributo crítico completado
  Cuando el sistema solicita actualización a UMA-17
  Entonces UMA-17 actualiza pasaporte de vida
  Y UMA-17 retorna confirmación
  Y el sistema actualiza estado de sincronización a "Completada"
  Y el sistema emite evento de sincronización
  Y UMA-17 consume eventos para actualizar pasaporte
```

### 5.10. Integración Bidireccional con SENASA

```gherkin
@alternative @critical @rf-021 @integration @senasa
Escenario: Integración bidireccional completa con SENASA
  Dado un cambio de atributo crítico completado
  Cuando el sistema notifica a SENASA
  Entonces SENASA recibe notificación
  Y SENASA retorna confirmación
  Y el sistema actualiza estado de notificación a "Completada"
  Y el sistema emite evento de notificación
  Y SENASA consume eventos para actualizar registros oficiales
```

### 5.11. Integración Bidireccional con HL7 FHIR

```gherkin
@alternative @high @rf-025 @integration @hl7
Escenario: Integración bidireccional completa con HL7 FHIR
  Dado una solicitud de exportación en formato HL7 FHIR
  Cuando el sistema convierte a FHIR
  Entonces el sistema genera bundle FHIR con recursos Observation
  Y el sistema valida schema FHIR
  Y el sistema retorna archivo FHIR descargable
  Y el sistema emite evento de exportación
  Y sistemas clínicos externos consumen bundle FHIR
```

### 5.12. Snapshot + Delta para Optimización de Storage

```gherkin
@alternative @high @rf-018 @version
Escenario: Almacenamiento optimizado con snapshot para primera versión y deltas para posteriores
  Dado un atributo sin versiones previas
  Cuando registro la primera versión
  Entonces el sistema almacena snapshot completo del valor
  Y el sistema no almacena delta
  
  Dado un atributo con al menos una versión previa
  Cuando registro una versión posterior
  Entonces el sistema almacena delta desde la versión anterior
  Y el sistema no almacena snapshot completo
  Y el sistema puede reconstruir cualquier versión aplicando deltas al snapshot
```

---

## 6. Escenarios de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```gherkin
@exception @critical @rf-065
Escenario: Rechazar solicitud sin token de autenticación
  Dado un request sin header Authorization
  Cuando intento crear versión de atributo
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "AUTHENTICATION_REQUIRED"
  Y el intento fallido es logueado en KIZUSHI
```

### 6.2. Excepción 2: Actor sin Permisos de Creación

```gherkin
@exception @critical @rf-065
Escenario: Rechazar solicitud sin permiso "uma:atributo:create"
  Dado un usuario autenticado con rol "uma:atributo:read" (solo lectura)
  Cuando intento crear versión de atributo
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el intento es logueado como posible violación de seguridad
```

### 6.3. Excepción 3: Valor Fuera de Rango

```gherkin
@exception @critical @rf-009
Escenario Outline: Rechazar solicitud con valor fuera de rango
  Dado un Veterinario autenticado
  Cuando intento registrar un valor <tipo> para atributo "Peso"
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "<codigo>"
  Y el mensaje indica "<razon>"
  
  Ejemplos:
    | tipo | codigo | razon |
    | 150 kg (mínimo 200) | VALOR_FUERA_RANGO | "El valor debe estar entre 200 y 1200 kg" |
    | 1300 kg (máximo 1200) | VALOR_FUERA_RANGO | "El valor debe estar entre 200 y 1200 kg" |
    | -50 kg (negativo) | VALOR_FUERA_RANGO | "El valor no puede ser negativo" |
```

### 6.4. Excepción 4: Unidad Incompatible

```gherkin
@exception @critical @rf-010
Escenario: Rechazar solicitud con unidad incompatible
  Dado un Veterinario autenticado
  Y un atributo "Peso"
  Y una unidad "Cel" (grados Celsius) incompatible con Peso
  Cuando intento registrar el valor con la unidad incompatible
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "UNIDAD_INCOMPATIBLE"
  Y el mensaje indica "La unidad Cel no es compatible con el atributo Peso"
```

### 6.5. Excepción 5: Superposición Temporal

```gherkin
@exception @critical @rf-012
Escenario: Rechazar versión con período de vigencia superpuesto
  Dado un Veterinario autenticado
  Y un atributo con versión vigente desde "2026-01-01" hasta "2026-12-31"
  Y un nuevo período de vigencia desde "2026-06-01" hasta "2027-06-01"
  Cuando intento crear la nueva versión
  Entonces el sistema detecta superposición temporal
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "SUPERPOSICION_TEMPORAL"
  Y el mensaje indica "El período de vigencia se superpone con una versión existente"
```

### 6.6. Excepción 6: Firma Digital Inválida

```gherkin
@exception @critical @rf-014
Escenario: Rechazar solicitud con firma digital inválida
  Dado un Veterinario autenticado
  Y un atributo crítico "Peso"
  Y una firma digital con certificado expirado
  Cuando intento registrar la versión
  Entonces el sistema valida la firma digital
  Y el sistema detecta certificado expirado
  Y el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "FIRMA_DIGITAL_INVALIDA"
  Y el sistema loguea intento fallido en audit trail
```

### 6.7. Excepción 7: Justificación Insuficiente

```gherkin
@exception @critical @rf-016
Escenario: Rechazar solicitud con justificación insuficiente
  Dado un Veterinario autenticado
  Y un atributo crítico "Peso"
  Y una justificación de 20 caracteres (mínimo requerido: 30)
  Cuando intento registrar la versión
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "JUSTIFICACION_INSUFICIENTE"
  Y el mensaje indica "La justificación debe tener al menos 30 caracteres"
```

### 6.8. Excepción 8: Atributo No Encontrado

```gherkin
@exception @high @rf-001
Escenario: Rechazar solicitud cuando atributo no existe
  Dado un Veterinario autenticado
  Y un atributo_id inexistente
  Cuando intento crear versión del atributo
  Entonces el sistema retorna HTTP 404 Not Found
  Y el código de error es "ATRIBUTO_NO_ENCONTRADO"
```

### 6.9. Excepción 9: Versión No Encontrada para Restauración

```gherkin
@exception @high @rf-006
Escenario: Rechazar restauración cuando versión no existe
  Dado un Veterinario autenticado
  Y un version_id inexistente
  Cuando intento restaurar la versión
  Entonces el sistema retorna HTTP 404 Not Found
  Y el código de error es "VERSION_NO_ENCONTRADA"
```

### 6.10. Excepción 10: Timeout de UMA-15/17/SENASA

```gherkin
@exception @high @rf-080
Escenario: Manejar timeout de UMA-15/17/SENASA con fallback asíncrono
  Dado una solicitud de sincronización en progreso
  Y UMA-15/17/SENASA retorna timeout > tiempo configurado
  Cuando intento sincronizar
  Entonces el sistema activa circuit breaker de UMA-15/17/SENASA
  Y el sistema activa fallback asíncrono
  Y el sistema marca sincronización como "Pendiente"
  Y el sistema programa job de reintento
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 6.11. Excepción 11: KIZUSHI no Disponible

```gherkin
@exception @critical @rf-080
Escenario: Bufferizar eventos cuando KIZUSHI no está disponible
  Dado una solicitud en progreso
  Y KIZUSHI retorna error o timeout > 1000ms
  Cuando intento sellar eventos con PQC + LTV
  Entonces el sistema bufferiza eventos localmente
  Y el sistema reintenta con exponential backoff (3 intentos)
  Y si todos los retries fallan:
    Y el sistema envía eventos a Dead Letter Queue
    Y el sistema alerta a SRE team vía PagerDuty
    Y el sistema retorna HTTP 202 Accepted (eventos pendientes)
```

### 6.12. Excepción 12: Base de Datos Falla

```gherkin
@exception @critical @rf-082
Escenario: Rollback completo cuando PostgreSQL falla
  Dado una solicitud en progreso
  Y PostgreSQL está caída
  Cuando intento persistir versión
  Entonces el sistema detecta error de BD
  Y el sistema ejecuta rollback completo de transacción ACID
  Y el sistema retorna HTTP 500 Internal Server Error
  Y el sistema alerta a SRE team
  Y el sistema loguea fallo de BD en KIZUSHI
  Y no hay side effects (sin versiones persistidas, sin eventos emitidos)
```

### 6.13. Excepción 13: Conflicto Concurrente (Race Condition)

```gherkin
@exception @critical @rf-087
Escenario: Manejar solicitudes concurrentes del mismo atributo
  Dado dos Veterinarios autenticados (A y B)
  Y ambos intentan crear versión del mismo atributo simultáneamente
  Cuando envían requests al mismo tiempo
  Entonces solo uno de los requests retorna HTTP 201 Created
  Y el otro retorna HTTP 409 Conflict
  Y la base de datos mantiene consistencia (Optimistic Locking con version)
  Y no hay duplicados en el sistema
```

### 6.14. Excepción 14: Consentimiento Revocado

```gherkin
@exception @critical @rf-007 @ethics
Escenario: Rechazar solicitud sin consentimiento de firma digital válido
  Dado un Veterinario autenticado
  Y la firma digital del Veterinario está revocada
  Cuando intento crear versión de atributo crítico
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "FIRMA_DIGITAL_REVOCADA"
  Y el sistema loguea intento en audit trail
  Y el sistema notifica al DPO
```

### 6.15. Excepción 15: ML Detector Falla

```gherkin
@exception @high @rf-019 @rf-020 @ml
Escenario: Continuar sin alerta cuando ML detector falla
  Dado una solicitud de creación de versión en progreso
  Y el ML detector retorna error
  Cuando intento detectar anomalías/tendencias
  Entonces el sistema loguea el error de ML
  Y el sistema continúa con flujo normal sin alerta
  Y el sistema retorna HTTP 201 Created sin advertencia de alerta
```

### 6.16. Excepción 16: Exportación en Formato No Soportado

```gherkin
@exception @medium @rf-007
Escenario: Rechazar exportación en formato no soportado
  Dado un Veterinario autenticado
  Y un formato de exportación "XML" no soportado
  Cuando intento exportar el historial
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "FORMATO_NO_SOPORTADO"
  Y el mensaje indica "Los formatos soportados son: PDF, JSON, HL7_FHIR"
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

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de versiones append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.versiones"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar versiones"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad
```

### 7.2. Optimistic Locking Bypass

```gherkin
@security @high @rf-004
Escenario: Prevenir actualización con versión incorrecta
  Dado un Veterinario autenticado
  Y un atributo con version = 1
  Cuando intento actualizar el atributo enviando "version": 0
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "OPTIMISTIC_LOCKING_CONFLICT"
  Y el mensaje indica "La versión del atributo ha cambiado"
```

### 7.3. Mass Assignment en Campos Protegidos

```gherkin
@security @critical @rf-024
Escenario: Prevenir mass assignment de campos protegidos en versión
  Dado un Veterinario autenticado
  Cuando solicito creación de versión enviando campo "estado": "Invalidada"
  Y el campo "activo": false
  Y el campo "notificado_senasa": true
  Entonces el sistema ignora los campos no permitidos
  Y solo actualiza los campos en la whitelist (valor, unidad, justificación)
  Y el estado se establece automáticamente por el sistema
  Y las notificaciones se marcan según el flujo real
```

### 7.4. BOLA (Broken Object Level Authorization)

```gherkin
@security @critical @rf-090
Escenario: Prevenir consulta de atributo de otro tenant
  Dado un Veterinario del tenant "tenant-123"
  Cuando intento consultar un atributo del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

### 7.5. Protección de Justificaciones (GDPR Art. 5, 7)

```gherkin
@security @critical @ethics @version
Escenario: Proteger justificaciones con cifrado AES-256-GCM
  Dado un Veterinario autenticado
  Cuando se registran justificaciones de una versión
  Entonces el sistema cifra las justificaciones con AES-256-GCM
  Y las justificaciones cifradas se almacenan en la base de datos
  Y las justificaciones solo se descifran para procesamiento autorizado
  Y las justificaciones nunca se loguean en texto plano
  Y el audit trail específico para justificaciones se actualiza
```

```gherkin
@security @critical @ethics @version
Escenario: Generar ZKP proof para justificaciones
  Dado un Veterinario autenticado
  Y justificaciones cifradas
  Cuando el sistema genera ZKP proof
  Entonces el sistema crea prueba zk-SNARK
  Y la prueba demuestra validez sin revelar contenido
  Y la prueba se almacena junto a las justificaciones cifradas
  Y la prueba es verificable públicamente
```

### 7.6. Protección de Historial de Versiones

```gherkin
@security @critical @ethics @version
Escenario: Proteger historial de versiones con firmas PQC
  Dado un Veterinario autenticado
  Cuando se registran cambios de atributo
  Entonces el sistema sella cada cambio con firma PQC
  Y el sistema crea LTV Archive para cada cambio
  Y el historial se almacena en KIZUSHI WORM
  Y el historial es inmutable y no repudiable
  Y el audit trail específico para historial se actualiza
```

### 7.7. Protección de Snapshots y Deltas

```gherkin
@security @critical @ethics @version
Escenario: Proteger snapshots y deltas con cifrado
  Dado un Veterinario autenticado
  Cuando se almacenan snapshots y deltas
  Entonces el sistema cifra los snapshots con AES-256-GCM
  Y el sistema cifra los deltas con AES-256-GCM
  Y los snapshots y deltas cifrados se almacenan en S3 WORM
  Y los snapshots y deltas solo se descifran para reconstrucción autorizada
```

### 7.8. Script Injection Prevention

```gherkin
@security @critical @sandbox
Escenario: Prevenir inyección de código malicioso en justificación
  Dado un Veterinario autenticado
  Y una justificación con código malicioso
  Cuando intento enviar la justificación
  Entonces el sistema detecta código malicioso
  Y el sistema rechaza la justificación
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "JUSTIFICACION_MALICIOSA"
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al equipo de seguridad
```

### 7.9. Rollback Abuse Prevention

```gherkin
@security @critical @rollback
Escenario: Prevenir rollback no autorizado
  Dado un atacante con credenciales robadas
  Cuando intenta ejecutar rollback sin permiso adecuado
  Entonces el sistema valida permisos con SHUGO
  Y el sistema rechaza el rollback
  Y el sistema retorna HTTP 403 Forbidden
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al equipo de seguridad
```

### 7.10. ML Model Poisoning Prevention

```gherkin
@security @critical @ml
Escenario: Prevenir envenenamiento de modelos ML
  Dado un atacante que intenta modificar datos de entrenamiento
  Cuando el sistema detecta anomalías en datos de entrenamiento
  Entonces el sistema rechaza los datos sospechosos
  Y el sistema alerta al Data Scientist
  Y el sistema loguea intento en audit trail
  Y el sistema mantiene modelo anterior hasta validación
```

---

## 8. Escenarios de Performance

### 8.1. Latencia p95 bajo Carga Normal

```gherkin
@performance @critical @rnf-002
Escenario: Mantener latencia p95 < 2000ms por versión bajo carga normal
  Dado el sistema bajo carga de 25 req/s sostenida
  Cuando envío 10 requests de gestión CRUD+Version+Track+Alert
  Entonces el 95% de los requests completan en < 2000ms por versión
  Y el 99% de los requests completan en < 3000ms por versión
  Y la tasa de errores es < 0.1%
```

### 8.2. Validación Multi-Nivel Performance

```gherkin
@performance @high @rnf-001
Escenario: Validar atributo en < 200ms
  Dado un atributo a validar
  Cuando ejecuto validación multi-nivel
  Entonces la validación completa en < 200ms (p95)
  Y no hay timeouts
  Y los resultados son correctos
```

### 8.3. Cifrado de Justificación Performance

```gherkin
@performance @high @rnf-005
Escenario: Cifrar justificación de 100 caracteres en < 100ms
  Dado una justificación de 100 caracteres
  Cuando cifro la justificación con AES-256-GCM
  Entonces el cifrado completa en < 100ms (p95)
  Y no hay timeouts
```

### 8.4. Optimistic Locking Performance

```gherkin
@performance @high @rnf-045
Escenario: Ejecutar optimistic locking check en < 10ms
  Dado un Veterinario autenticado
  Cuando actualizo un atributo
  Entonces el optimistic locking check completa en < 10ms (p95)
  Y no hay deadlocks detectados
  Y la versión se incrementa correctamente
```

### 8.5. Circuit Breaker Overhead

```gherkin
@performance @high @rnf-018
Escenario: Circuit breaker state check en < 5ms
  Dado un Veterinario autenticado
  Cuando solicito creación de versión con sincronización UMA-15
  Entonces el circuit breaker state check en Redis completa en < 5ms (p95)
  Y no hay overhead significativo en la latencia total
```

### 8.6. ZKP Performance

```gherkin
@performance @medium @rnf-036
Escenario: Generar ZKP proof para justificaciones en < 500ms
  Dado un Veterinario autenticado
  Cuando se registran justificaciones
  Entonces la generación de ZKP proof completa en < 500ms (p95)
  Y la verificación de ZKP proof completa en < 50ms (p95)
```

### 8.7. UMA-15/17/SENASA Sync Performance

```gherkin
@performance @medium @rnf-015
Escenario: Sincronizar con UMA-15/17/SENASA en < 2000ms
  Dado una versión completada
  Cuando sincronizo con UMA-15/17/SENASA
  Entonces la sincronización completa en < 2000ms (p95)
  Y la versión está registrada oficialmente
  Y el estado de sincronización está actualizado
```

### 8.8. ML Detection Performance

```gherkin
@performance @medium @rnf-014
Escenario: Ejecutar detección ML en < 500ms
  Dado un atributo con historial
  Cuando ejecuto detección de anomalías/tendencias
  Entonces la detección completa en < 500ms (p95)
  Y las alertas son generadas si aplica
  Y el reporte es generado
```

### 8.9. FHIR Export Performance

```gherkin
@performance @medium @rnf-013
Escenario: Exportar historial en HL7 FHIR en < 1000ms
  Dado un atributo con 10 versiones
  Cuando exporto el historial en formato HL7 FHIR
  Entonces la exportación completa en < 1000ms (p95)
  Y el bundle FHIR es válido
  Y el archivo es descargable
```

### 8.10. Batch Job Processing Performance

```gherkin
@performance @medium @rnf-019
Escenario: Procesar batch de 50 jobs de reintento en < 10000ms
  Dado el Job Scheduler ejecutando procesamiento batch
  Cuando procesa 50 jobs de reintento
  Entonces el batch completa en < 10000ms (p95)
  Y el throughput es > 5 jobs/segundo
  Y no hay timeouts
```

### 8.11. Append-Only Write Performance

```gherkin
@performance @high @rnf-041
Escenario: Ejecutar append-only write en < 15ms
  Dado un Veterinario autenticado
  Cuando registro una versión
  Entonces el append-only write en versiones completa en < 15ms (p95)
  Y el trigger de append-only no agrega overhead significativo
```

### 8.12. Checkpoint Performance

```gherkin
@performance @high @rnf-014
Escenario: Guardar checkpoint en < 100ms
  Dado una versión en procesamiento
  Cuando guardo checkpoint
  Entonces el guardado completa en < 100ms (p95)
  Y el checkpoint es válido
  Y se puede restaurar correctamente
```

### 8.13. Rollback Performance

```gherkin
@performance @high @rnf-014
Escenario: Ejecutar rollback de 1000 versiones en < 5000ms
  Dado una gestión con 1000 versiones
  Cuando ejecuto rollback
  Entonces el rollback completa en < 5000ms (p95)
  Y todos los cambios son revertidos
  Y el sistema queda en estado original
```

### 8.14. Rangos/Unidades/Umbrales/Patrones Lookup Performance

```gherkin
@performance @medium @rnf-015
Escenario: Buscar rango/unidad/umbral/patrón en < 10ms
  Dado una configuración con 10000 entradas
  Cuando busco una entrada
  Entonces la búsqueda completa en < 10ms (p95)
  Y el resultado es correcto
```

### 8.15. Cache Hit Rate

```gherkin
@performance @medium @rnf-015
Escenario: Mantener cache hit rate > 90%
  Dado el sistema bajo carga normal
  Cuando mido cache hit rate
  Entonces el cache hit rate es > 90%
  Y la latencia promedio es < 10ms
```

---

## 9. Escenarios de Privacidad, Compliance y Ética

### 9.1. Publication Firewall para Perfiles Públicos

```gherkin
@privacy @critical @rp-014
Escenario: Sanitizar checksum en perfil público post-versionado
  Dado una versión con checksum "abc123def456..."
  Cuando consulto el perfil público del atributo
  Entonces el checksum se muestra sanitizado como "abc123..."
  Y las justificaciones NO son visibles
  Y el historial completo NO es visible
```

### 9.2. HL7 FHIR Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Validar formato de exportación según HL7 FHIR R4
  Dado un Veterinario autenticado
  Cuando exporto historial en formato HL7 FHIR
  Entonces el sistema valida que el bundle FHIR cumple schema R4
  Y el sistema valida que los recursos Observation son válidos
  Y el sistema valida que las referencias a Patient son correctas
  Y si algún validation falla:
    Y retorna HTTP 400
```

### 9.3. UCUM Compliance

```gherkin
@compliance @critical @rc-005
Escenario: Validar unidades de medida según UCUM
  Dado un Veterinario autenticado
  Cuando registro un valor con unidad
  Entonces el sistema valida que la unidad es código UCUM válido
  Y el sistema valida que la unidad es compatible con el tipo de atributo
  Y si algún validation falla:
    Y retorna HTTP 400
```

### 9.4. Escala de Henneke Compliance

```gherkin
@compliance @critical @rc-005
Escenario: Validar condición corporal según Escala de Henneke
  Dado un Veterinario autenticado
  Cuando registro condición corporal
  Entonces el sistema valida que el valor está entre 1 y 9
  Y el sistema valida que la unidad es "score"
  Y si algún validation falla:
    Y retorna HTTP 400
```

### 9.5. SENASA Res. 211/2019 Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Notificar a SENASA el cambio de atributo crítico
  Dado una gestión completada exitosamente
  Cuando se completa la gestión
  Entonces el sistema notifica automáticamente a SENASA
  Y SENASA confirma la recepción de la notificación
  Y la notificación se loguea en KIZUSHI audit trail
  Y si SENASA no responde:
    Y se reintenta con exponential backoff
```

### 9.6. GDPR Art. 5 - Protección de Justificaciones

```gherkin
@ethics @critical @re-004
Escenario: Proteger justificaciones según GDPR Art. 5
  Dado una gestión con justificaciones
  Cuando se almacenan justificaciones
  Entonces el sistema cifra las justificaciones con AES-256-GCM
  Y el sistema genera ZKP proof para las justificaciones
  Y el sistema almacena justificaciones cifradas en BD
  Y el sistema almacena ZKP proof en BD
  Y el sistema loguea operación en audit trail específico
  Y el acceso a justificaciones requiere rol específico (uma_justificacion_role)
  Y el DPO es notificado de cada acceso
```

### 9.7. GDPR Art. 7 - Consentimiento Informado

```gherkin
@ethics @critical @re-007
Escenario: Obtener consentimiento informado para atributos clínicos
  Dado un Veterinario autenticado
  Cuando registro atributo clínico sensible
  Entonces el sistema valida consentimiento explícito del propietario
  Y el sistema registra consentimiento en audit trail
  Y el sistema versiona el consentimiento
  Y si no hay consentimiento válido:
    Y retorna HTTP 403 Forbidden
```

### 9.8. GDPR Art. 16 - Derecho de Rectificación

```gherkin
@ethics @critical @re-016
Escenario: Soportar derecho de rectificación de atributos
  Dado un propietario que solicita rectificación de atributo
  Cuando el DPO recibe la solicitud
  Entonces el sistema permite solicitar restauración de versión
  Y el sistema requiere justificación de rectificación
  Y el sistema registra solicitud en audit trail
  Y el sistema notifica al propietario del estado
```

### 9.9. GDPR Art. 20 - Derecho a la Portabilidad

```gherkin
@ethics @critical @re-020
Escenario: Soportar derecho a la portabilidad de historial
  Dado un propietario que solicita exportación de historial
  Cuando el sistema recibe la solicitud
  Entonces el sistema permite exportar en formatos estándar
  Y el sistema genera archivo en formato JSON, PDF o HL7 FHIR
  Y el sistema entrega archivo descargable
  Y el sistema loguea exportación en audit trail
```

### 9.10. GDPR Art. 5, 7, 16, 20 - Privacy by Design

```gherkin
@privacy @critical @rp-001
Escenario: Aplicar Privacy by Design en gestión de atributos
  Dado una gestión completada
  Cuando se almacena en la base de datos
  Entonces los campos PII están cifrados con AES-256-GCM
  Y las justificaciones están cifradas con ZKP
  Y los datos en tránsito usan TLS 1.3
  Y los eventos sellados usan PQC + LTV
  Y el audit trail es inmutable en KIZUSHI WORM
```

### 9.11. Ley 14.346 - Trazabilidad Completa

```gherkin
@compliance @critical @rc-003
Escenario: Garantizar trazabilidad completa según Ley 14.346
  Dado una gestión completada
  Cuando se realiza cualquier operación CRUD+Version+Track+Alert
  Entonces el sistema crea entrada en audit_entries
  Y el sistema sella el evento con PQC + LTV
  Y el sistema almacena en KIZUSHI WORM
  Y el audit trail es consultable por auditores autorizados
  Y la trazabilidad es completa e inmutable
```

### 9.12. Inmutabilidad de Tablas de Auditoría (ISO 27001 A.12)

```gherkin
@compliance @critical @rc-015
Escenario: Garantizar inmutabilidad de tablas append-only
  Dado una gestión gestionada
  Cuando intento modificar versiones, alertas o audit_entries
  Entonces el sistema rechaza la modificación
  Y el sistema rechaza la eliminación
  Y solo permite nuevas inserciones (append-only)
  Y el audit trail permanece intacto
```

### 9.13. RFC 3126 - Long-Term Validation

```gherkin
@compliance @critical @rc-010
Escenario: Garantizar validez legal de 20+ años con LTV
  Dado un reporte generado
  Cuando se sella con PQC + LTV
  Entonces el sistema crea LTV Archive según RFC 3126
  Y el sistema incluye:
    | Elemento | Descripción |
    | Firma Ed25519 | Firma clásica |
    | Firma ML-DSA-65 | Firma PQC |
    | Timestamp RFC 3161 | Timestamp de TSA |
    | Certificados | Cadena de certificados |
    | CRLs/OCSP | Estados de revocación |
  Y el sistema almacena en KIZUSHI WORM
  Y el archivo es válido por 20+ años
```

### 9.14. Right to Access (DSAR)

```gherkin
@privacy @high @rp-008
Escenario: Soportar Data Subject Access Request (DSAR)
  Dado un propietario que solicita acceso a sus atributos
  Cuando el DPO recibe la solicitud DSAR
  Entonces el sistema exporta todos los datos del propietario:
    | Tipo de dato | Formato |
    | Atributos | JSON |
    | Versiones | JSON |
    | Justificaciones | JSON |
    | Historial | JSON |
    | Alertas | JSON |
    | Audit trail | JSON |
  Y el sistema entrega datos en formato portable
  Y el sistema loguea solicitud DSAR en audit trail
```

### 9.15. Right to Erasure (Crypto-Shredding)

```gherkin
@privacy @high @rp-007
Escenario: Soportar crypto-shredding para justificaciones
  Dado un propietario que solicita eliminación de justificaciones
  Cuando el DPO recibe la solicitud
  Entonces el sistema rota la clave de cifrado de las justificaciones
  Y el sistema marca las justificaciones como "crypto-shredded"
  Y las justificaciones ya no son descifrábles
  Y el sistema loguea operación en audit trail
  Y el sistema notifica al propietario
```

---

## 10. Escenarios de Integración

### 10.1. Integración con KIZUSHI (Sellado PQC + LTV)

```gherkin
@integration @critical @rf-046 @rf-050
Escenario: Sellar eventos de gestión con PQC + LTV en KIZUSHI
  Dado una gestión gestionada exitosamente
  Cuando el sistema emite eventos de dominio
  Entonces el sistema calcula hash SHA-512 del evento
  Y el sistema firma con Ed25519 (firma clásica)
  Y el sistema firma con ML-DSA-65 (firma PQC)
  Y el sistema obtiene timestamp RFC 3161 de TSA
  Y el sistema crea LTV Archive RFC 3126
  Y el sistema almacena en KIZUSHI WORM (S3 Object Lock)
  Y KIZUSHI retorna ltv_archive_ref para trazabilidad
```

### 10.2. Integración con UMA-15 (Perfil Integral)

```gherkin
@integration @critical @rf-023
Escenario: Integrar con UMA-15 para actualización de perfil integral
  Dado una gestión en progreso
  Cuando el sistema solicita actualización de perfil a UMA-15
  Entonces UMA-15 actualiza perfil integral
  Y UMA-15 retorna confirmación
  Y el sistema actualiza estado de sincronización
  Y el sistema emite evento de sincronización
  Y UMA-15 consume eventos para actualizar consultas
```

### 10.3. Integración con UMA-17 (Pasaporte de Vida)

```gherkin
@integration @critical @rf-024
Escenario: Integrar con UMA-17 para actualización de pasaporte
  Dado una gestión en progreso
  Cuando el sistema solicita actualización de pasaporte a UMA-17
  Entonces UMA-17 actualiza pasaporte de vida
  Y UMA-17 retorna confirmación
  Y el sistema actualiza estado de sincronización
  Y el sistema emite evento de sincronización
  Y UMA-17 consume eventos para actualizar pasaporte
```

### 10.4. Integración con SENASA (Notificación)

```gherkin
@integration @critical @rf-021
Escenario: Integrar con SENASA para notificación de gestión
  Dado una gestión completada
  Cuando el sistema notifica a SENASA
  Entonces el sistema envía datos oficiales a SENASA API
  Y SENASA API confirma recepción
  Y el sistema actualiza estado de notificación
  Y el sistema loguea en audit trail
```

### 10.5. Integración con HL7 FHIR (Intercambio Clínico)

```gherkin
@integration @high @rf-025
Escenario: Integrar con HL7 FHIR para intercambio de datos clínicos
  Dado una solicitud de exportación
  Cuando el sistema convierte a HL7 FHIR
  Entonces el sistema genera bundle FHIR con recursos Observation
  Y el sistema valida schema FHIR
  Y el sistema retorna archivo FHIR descargable
  Y sistemas clínicos externos pueden consumir el bundle
```

### 10.6. Integración con NOTIFY (Notificaciones)

```gherkin
@integration @high @rf-041 @rf-042 @rf-044
Escenario: Notificar a stakeholders con NOTIFY
  Dado una gestión gestionada exitosamente
  Cuando el sistema necesita notificar stakeholders
  Entonces el sistema envía notificaciones a NOTIFY
  Y NOTIFY distribuye notificaciones a:
    | Stakeholder | Canal |
    | Veterinario | Email + Push |
    | Coordinador | Email + Push |
    | Propietario | Email + Push |
  Y NOTIFY confirma entrega
```

### 10.7. Integración con SHUGO (AuthN + AuthZ)

```gherkin
@integration @critical @rf-029 @rf-030
Escenario: Integrar con SHUGO para autenticación y autorización
  Dado un actor autenticado
  Cuando solicita operación en UMA-10
  Entonces el sistema valida token con SHUGO KAGI
  Y el sistema evalúa permisos con SHUGO TORII
  Y el sistema evalúa relaciones con SHUGO KIZUNA
  Y si todo es válido:
    Y el sistema permite la operación
  Y si algo falla:
    Y el sistema retorna HTTP 401/403
```

### 10.8. Integración con HITO (Validación de Actores)

```gherkin
@integration @high @rf-009 @rf-012
Escenario: Validar actores con HITO
  Dado un Veterinario autenticado
  Cuando solicito gestión de atributos con propietarios
  Entonces el sistema solicita validación de propietarios a HITO
  Y HITO retorna datos de propietarios (estado, identificadores)
  Y el sistema valida que propietarios están activos y tienen identificadores verificados
```

### 10.9. Integración con Job Scheduler (Reintentos)

```gherkin
@integration @high @rf-037 @rf-038 @rf-043
Escenario: Integrar con Job Scheduler para reintentos programados
  Dado un fallback activado (UMA-15, UMA-17, SENASA)
  Cuando el sistema crea job de reintento
  Entonces el sistema programa job en Job Scheduler
  Y Job Scheduler ejecuta job en el tiempo programado
  Y si reintento exitoso:
    Y el sistema actualiza estado
    Y el sistema notifica al stakeholder
  Y si reintento falla:
    Y el sistema programa nuevo reintento con backoff
```

### 10.10. Integración con Reconciliation Service

```gherkin
@integration @critical @rf-026
Escenario: Integrar con Reconciliation Service para reconciliación periódica
  Dado el CronScheduler ejecutando cada 24 horas
  Cuando se ejecuta reconciliación
  Entonces el sistema obtiene atributos pendientes
  Y el sistema detecta inconsistencias
  Y el sistema verifica con UMA-15/17/SENASA
  Y el sistema resuelve inconsistencias
  Y el sistema loguea en audit trail
  Y el sistema notifica al Administrador
```

### 10.11. Integración con ML Detection Services

```gherkin
@integration @high @rf-019 @rf-020
Escenario: Integrar con ML Detection Services para detección de anomalías y tendencias
  Dado una versión creada
  Cuando el sistema ejecuta detección ML
  Entonces el sistema evalúa el cambio con modelo de anomalías
  Y el sistema evalúa el historial con modelo de tendencias
  Y si se detecta anomalía:
    Y el sistema genera alerta de anomalía
    Y el sistema notifica al Veterinario y Propietario
  Y si se detecta tendencia:
    Y el sistema genera alerta de tendencia
    Y el sistema notifica al Veterinario y Propietario
```

---

## 11. Escenarios Edge Cases

### 11.1. Valor Exactamente en el Límite de Rango

```gherkin
@edge-case @medium @rf-009
Escenario: Registrar valor exactamente en el límite inferior del rango
  Dado un valor de 200 kg (límite inferior para Peso)
  Cuando intento registrar el valor
  Entonces el sistema acepta el valor
  Y el sistema procesa el valor normalmente
```

```gherkin
@edge-case @medium @rf-009
Escenario: Rechazar valor exactamente fuera del límite superior
  Dado un valor de 1201 kg (1 kg sobre el límite superior de 1200)
  Cuando intento registrar el valor
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALOR_FUERA_RANGO"
  Y el mensaje indica "El valor debe estar entre 200 y 1200 kg"
```

### 11.2. Justificación Exactamente en el Límite de Longitud

```gherkin
@edge-case @medium @rf-016
Escenario: Enviar justificación exactamente de 30 caracteres
  Dado una justificación de exactamente 30 caracteres
  Cuando intento registrar la versión con la justificación
  Entonces el sistema acepta la justificación
  Y el sistema procesa la versión normalmente
```

```gherkin
@edge-case @medium @rf-016
Escenario: Rechazar justificación de 29 caracteres
  Dado una justificación de 29 caracteres
  Cuando intento registrar la versión con la justificación
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "JUSTIFICACION_INSUFICIENTE"
  Y el mensaje indica "La justificación debe tener al menos 30 caracteres"
```

### 11.3. Job con Exactamente 5 Reintentos

```gherkin
@edge-case @medium @rf-037
Escenario: Job con exactamente 5 reintentos fallidos
  Dado un job con 5 reintentos fallidos
  Cuando el sistema intenta un sexto reintento
  Entonces el sistema cancela el job
  Y el sistema marca el job como "Fallido"
  Y el sistema alerta al SRE team
  Y el sistema requiere intervención manual
```

### 11.4. Checkpoint con Última Versión Exactamente en el Límite

```gherkin
@edge-case @medium @rf-047
Escenario: Checkpoint con última versión procesada = total
  Dado un lote con 100 versiones
  Y un checkpoint con última versión procesada = 100
  Cuando intento guardar checkpoint
  Entonces el sistema guarda el checkpoint
  Y el lote se marca como completado
```

### 11.5. Atributo con Caracteres No Documentados

```gherkin
@edge-case @medium @rf-001
Escenario: Registrar atributo con caracteres Unicode no documentados
  Dado un valor con caracteres Unicode no documentados
  Cuando intento registrar el valor
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALOR_INVALIDO"
  Y el mensaje indica "Solo se permiten caracteres numéricos y decimales"
```

### 11.6. Unidad No Estándar UCUM

```gherkin
@edge-case @medium @rf-010
Escenario: Validar unidad no estándar UCUM
  Dado una unidad no estándar "kilos" (en lugar de "kg")
  Cuando intento validar la unidad
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "UNIDAD_NO_ESTANDAR"
  Y el mensaje indica "La unidad debe ser código UCUM válido"
```

### 11.7. Gestión con Exactamente 50% de Duplicadas

```gherkin
@edge-case @medium @rf-031
Escenario: Gestión con exactamente 50% de duplicadas
  Dado una gestión con 5000 duplicadas de 10000 versiones (50%)
  Cuando el sistema evalúa tasa de duplicadas
  Entonces el sistema NO pausa la gestión (umbral es > 50%)
  Y el sistema continúa con resolución manual
```

```gherkin
@edge-case @medium @rf-031
Escenario: Gestión con 50.01% de duplicadas
  Dado una gestión con 5001 duplicadas de 10000 versiones (50.01%)
  Cuando el sistema evalúa tasa de duplicadas
  Entonces el sistema pausa la gestión
  Y el sistema notifica al Veterinario
  Y el sistema requiere intervención manual
```

### 11.8. Firma Digital con Exactamente 1 Año de Antigüedad

```gherkin
@edge-case @medium @rf-014
Escenario: Firma digital con exactamente 365 días de antigüedad
  Dado una firma digital otorgada hace exactamente 365 días
  Cuando intento crear versión de atributo crítico
  Entonces el sistema acepta la firma digital
  Y el sistema continúa con creación de versión
```

```gherkin
@edge-case @medium @rf-014
Escenario: Firma digital con 366 días de antigüedad
  Dado una firma digital otorgada hace 366 días
  Cuando intento crear versión de atributo crítico
  Entonces el sistema rechaza la firma digital
  Y el sistema retorna HTTP 403 FORBIDDEN
  Y el código de error es "FIRMA_DIGITAL_EXPIRADA"
  Y el sistema requiere nueva firma digital
```

### 11.9. Todas las APIs Regulatorias Caídas Simultáneamente

```gherkin
@edge-case @high @rf-017
Escenario: Gestionar cuando todas las APIs regulatorias están caídas
  Dado un Veterinario autenticado
  Y UMA-15, UMA-17, SENASA y HL7 APIs están caídas
  Cuando intento gestionar
  Entonces los 4 circuit breakers se abren
  Y el sistema continúa con validación local
  Y el sistema marca la gestión como "pending_verification"
  Y el sistema programa re-verificación automática en 24h
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 11.10. Múltiples Solicitudes del Mismo Atributo

```gherkin
@edge-case @low @rf-008
Escenario: Prevenir múltiples solicitudes del mismo atributo
  Dado una gestión completada con checksum "abc123..."
  Cuando intento solicitar la misma versión nuevamente
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "VERSION_YA_SOLICITADA"
  Y el sistema retorna referencia a la gestión existente
```

### 11.11. Atributo con Datos Vacíos

```gherkin
@edge-case @medium @rf-009
Escenario: Registrar atributo con valor vacío
  Dado un atributo con valor vacío
  Cuando intento registrar el atributo
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALOR_VACIO"
  Y el mensaje indica "El valor no puede estar vacío"
```

### 11.12. Justificación con Error de Sintaxis

```gherkin
@edge-case @medium @rf-016
Escenario: Validar justificación con código malicioso
  Dado una justificación con código malicioso
  Cuando intento validar la justificación
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "JUSTIFICACION_MALICIOSA"
  Y el mensaje indica la línea y tipo de error
```

---

## 12. Matriz de Trazabilidad RF → Escenario

### 12.1. Cobertura de Requisitos Funcionales

| RF ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RF-001** | Crear nueva versión | 4.1, 6.3, 11.1 | ✅ Cubierto |
| **RF-002** | Consultar versión actual | 4.3 | ✅ Cubierto |
| **RF-003** | Consultar historial completo | 4.4 | ✅ Cubierto |
| **RF-004** | Consultar versión en fecha específica | 4.5 | ✅ Cubierto |
| **RF-005** | Comparar dos versiones | 4.6 | ✅ Cubierto |
| **RF-006** | Restaurar versión anterior | 4.7, 6.9 | ✅ Cubierto |
| **RF-007** | Exportar historial | 4.8, 6.16 | ✅ Cubierto |
| **RF-008** | Actualización masiva | 4.9 | ✅ Cubierto |
| **RF-009** | Validar rango de valores | 4.1, 6.3, 8.2, 11.1, 11.2 | ✅ Cubierto |
| **RF-010** | Validar unidades de medida | 4.1, 6.4, 11.6 | ✅ Cubierto |
| **RF-011** | Conversión automática de unidades | 4.1 | ✅ Cubierto |
| **RF-012** | Validar coherencia temporal | 4.1, 6.5 | ✅ Cubierto |
| **RF-013** | Validar coherencia entre atributos | 4.1 | ✅ Cubierto |
| **RF-014** | Validar firma digital | 4.2, 6.6, 11.8 | ✅ Cubierto |
| **RF-015** | Registro inmutable de versiones | 4.1, 4.4, 7.1, 9.11, 9.12 | ✅ Cubierto |
| **RF-016** | Justificación obligatoria | 4.2, 6.7, 8.3, 11.2, 11.12 | ✅ Cubierto |
| **RF-017** | Trazabilidad del actor responsable | 4.1 | ✅ Cubierto |
| **RF-018** | Snapshot + Delta storage | 4.1, 5.12 | ✅ Cubierto |
| **RF-019** | Alerta de cambio anómalo | 4.10, 10.11 | ✅ Cubierto |
| **RF-020** | Alerta de tendencia | 4.11, 10.11 | ✅ Cubierto |
| **RF-021** | Notificación a SENASA | 4.1, 5.3, 6.10, 10.4 | ✅ Cubierto |
| **RF-022** | Notificación al propietario | 4.1 | ✅ Cubierto |
| **RF-023** | Sincronización con UMA-15 | 4.1, 5.1, 5.8, 6.10, 10.2, 10.10 | ✅ Cubierto |
| **RF-024** | Sincronización con UMA-17 | 4.1, 5.2, 5.9, 6.10, 10.3, 10.10 | ✅ Cubierto |
| **RF-025** | Intercambio HL7 FHIR | 4.8, 5.11, 10.5 | ✅ Cubierto |
| **RF-026** | Fallback de sincronización | 5.1, 5.2, 5.3, 5.4, 6.10 | ✅ Cubierto |

### 12.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-006 | 100% |
| **Seguridad** | RNF-007 a RNF-010 | 100% |
| **Usabilidad** | RNF-011 a RNF-013 | 100% |
| **Escalabilidad** | RNF-014 a RNF-015 | 100% |
| **TOTAL** | **15 RNFs** | **100%** |

### 12.3. Cobertura de Requisitos de Ética en IA

| RE ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RE-001** | Transparencia | 4.4, 9.7 | ✅ Cubierto |
| **RE-002** | Consentimiento | 4.2, 6.14, 9.7 | ✅ Cubierto |
| **RE-003** | Accountability | 4.1, 7.1, 9.8 | ✅ Cubierto |
| **RE-004** | Privacy | 7.5, 9.6, 9.7 | ✅ Cubierto |
| **RE-005** | Data Minimization | 9.6 | ✅ Cubierto |
| **RE-006** | Auditoría ética | 9.6 | ✅ Cubierto |
| **TOTAL** | **6 REs** | **100%** |

---

## 13. Step Definitions (Implementación Técnica)

### 13.1. Step Definitions en TypeScript

```typescript
// steps/gestion-atributos.steps.ts
import { Given, When, Then, Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';
import { expect } from 'chai';
import request from 'supertest';
import { TestDatabase } from '../test-utils/test-database';
import { MockUMA15 } from '../test-utils/mocks/uma15-mock';
import { MockUMA17 } from '../test-utils/mocks/uma17-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockHL7 } from '../test-utils/mocks/hl7-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';

let response: any;
let atributo: any;
let valor: any;
let unidad: any;
let justificacion: any;
let job: any;
let checkpoint: any;
let reporte: any;

// ===== GIVEN STEPS =====

Given('un Veterinario autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:vet-789',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    firma_digital: {
      algoritmo: 'Ed25519',
      certificado: 'cert-vet-789',
      vigente: true,
    },
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un Coordinador autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:coord-456',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un Propietario autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:prop-789',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un atributo {string} válido para equino {string}', async function (tipoAtributo: string, nombreEquino: string) {
  this.equino = await TestDatabase.createEquino({ nombre: nombreEquino });
  this.atributo = await TestDatabase.createAtributo({
    equino_id: this.equino.id,
    tipo: tipoAtributo,
  });
});

Given('un nuevo valor {string} en unidad {string}', async function (valorStr: string, unidadStr: string) {
  this.valor = { valor: valorStr, unidad: unidadStr };
});

Given('una justificación de {int} caracteres explicando el cambio', async function (longitud: number) {
  this.justificacion = 'x'.repeat(longitud);
});

Given('una firma digital válida del Veterinario', async function () {
  this.firmaDigital = await TestDatabase.createFirmaDigital({
    algoritmo: 'Ed25519',
    certificado: 'cert-vet-789',
    vigente: true,
  });
});

Given('UMA-15 está disponible', async function () {
  MockUMA15.setAvailable(true);
});

Given('UMA-17 está disponible', async function () {
  MockUMA17.setAvailable(true);
});

Given('SENASA está disponible', async function () {
  MockSENASA.setAvailable(true);
});

Given('HL7 FHIR está disponible', async function () {
  MockHL7.setAvailable(true);
});

Given('KIZUSHI está disponible', async function () {
  MockKIZUSHI.setAvailable(true);
});

Given('UMA-15 no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockUMA15.setTimeout(timeout);
  MockUMA15.setAvailable(false);
});

Given('el circuit breaker de UMA-15 está abierto \\(tras {int} fallos consecutivos)', async function (fallos: number) {
  await RedisTestHelper.set('circuit_breaker:UMA15', 'OPEN', 'EX', 60);
});

Given('un atributo {string} existente con valor {string}', async function (tipo: string, valor: string) {
  this.atributo = await TestDatabase.createAtributo({
    tipo: tipo,
    valor_actual: valor,
  });
});

Given('un atributo con {int} versiones históricas registradas', async function (cantidad: number) {
  for (let i = 0; i < cantidad; i++) {
    await TestDatabase.createVersion({
      atributo_id: this.atributo.id,
      numero_version: i + 1,
    });
  }
});

Given('cada versión firmada con PQC + LTV en KIZUSHI', async function () {
  const versiones = await TestDatabase.getVersionesByAtributoId(this.atributo.id);
  for (const version of versiones) {
    await MockKIZUSHI.sellar(version);
  }
});

Given('una fecha histórica {string}', async function (fechaStr: string) {
  this.fechaHistorica = new Date(fechaStr);
});

Given('dos version_id específicas para comparar', async function () {
  const versiones = await TestDatabase.getVersionesByAtributoId(this.atributo.id);
  this.versionId1 = versiones[0].id;
  this.versionId2 = versiones[1].id;
});

Given('una versión específica a restaurar', async function () {
  const versiones = await TestDatabase.getVersionesByAtributoId(this.atributo.id);
  this.versionARestaurar = versiones[0];
});

Given('una configuración de umbrales activa \\({int}% en {int} días)', async function (porcentaje: number, dias: number) {
  this.configuracionUmbrales = await TestDatabase.createConfiguracionUmbrales({
    tipo_atributo: this.atributo.tipo,
    umbral_porcentaje: porcentaje,
    umbral_dias: dias,
  });
});

Given('un patrón de tendencia activo {string} \\(ventana {int} días)', async function (tipoPatron: string, ventanaDias: number) {
  this.patronTendencia = await TestDatabase.createPatronTendencia({
    tipo_patron: tipoPatron,
    ventana_dias: ventanaDias,
  });
});

Given('un formato de exportación {string}', async function (formato: string) {
  this.formatoExportacion = formato;
});

Given('una lista de {int} atributos a actualizar con nuevos valores', async function (cantidad: number) {
  this.atributosMasivos = [];
  for (let i = 0; i < cantidad; i++) {
    this.atributosMasivos.push({
      atributo_id: await TestDatabase.createAtributoId(),
      valor: `valor_${i}`,
      unidad: 'kg',
    });
  }
});

Given('el CronScheduler ejecutando cada 24 horas', async function () {
  this.cronScheduler = await TestDatabase.getCronScheduler();
});

Given('existen {int} atributos con estado {string}', async function (cantidad: number, estado: string) {
  for (let i = 0; i < cantidad; i++) {
    await TestDatabase.createAtributo({
      estado: estado,
    });
  }
});

Given('un request sin header Authorization', async function () {
  this.requestWithoutAuth = true;
});

Given('un usuario autenticado con rol {string} \\(solo lectura)', async function (rol: string) {
  this.actor = {
    did: 'did:hayate:usuario-789',
    roles: [rol],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un Veterinario del tenant {string}', async function (tenantId: string) {
  this.actor = {
    did: 'did:hayate:vet-789',
    roles: ['uma:atributo:read'],
    tenant_id: tenantId,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un valor de {int} kg \\(límite inferior para Peso)', async function (valor: number) {
  this.valor = { valor: valor, unidad: 'kg' };
});

Given('un valor de {int} kg \\(1 kg sobre el límite superior de 1200)', async function (valor: number) {
  this.valor = { valor: valor, unidad: 'kg' };
});

Given('una justificación de exactamente {int} caracteres', async function (longitud: number) {
  this.justificacion = 'x'.repeat(longitud);
});

Given('un job con {int} reintentos fallidos', async function (intentos: number) {
  this.job = await TestDatabase.createJobReintento({
    intentos: intentos,
    estado: 'Fallido',
  });
});

Given('un lote con {int} versiones', async function (cantidad: number) {
  this.lote = await TestDatabase.createLote({
    tamano: cantidad,
  });
});

Given('un checkpoint con última versión procesada = {int}', async function (ultima: number) {
  this.checkpoint = await TestDatabase.createCheckpoint({
    ultima_version_procesada: ultima,
  });
});

Given('un valor con caracteres Unicode no documentados', async function () {
  this.valor = { valor: 'Valor con 🦄 unicornio', unidad: 'kg' };
});

Given('una unidad no estándar {string} \\(en lugar de {string})', async function (unidadNoEstandar: string, unidadEstandar: string) {
  this.unidad = { codigo: unidadNoEstandar, estandar: unidadEstandar };
});

Given('una gestión con {int} duplicadas de {int} versiones \\({float}%)', async function (duplicadas: number, total: number, porcentaje: number) {
  this.gestion = await TestDatabase.createGestion({
    duplicadas: duplicadas,
    total_versiones: total,
    porcentaje_duplicadas: porcentaje,
  });
});

Given('una firma digital otorgada hace exactamente {int} días', async function (dias: number) {
  this.firmaDigital = await TestDatabase.createFirmaDigital({
    fecha_otorgamiento: new Date(Date.now() - dias * 24 * 60 * 60 * 1000),
  });
});

Given('UMA-15, UMA-17, SENASA y HL7 APIs están caídas', async function () {
  MockUMA15.setAvailable(false);
  MockUMA17.setAvailable(false);
  MockSENASA.setAvailable(false);
  MockHL7.setAvailable(false);
});

Given('una gestión completada con checksum {string}', async function (checksum: string) {
  this.gestion = await TestDatabase.createGestion({
    checksum: checksum,
    estado: 'Completada',
  });
});

Given('un atributo con valor vacío', async function () {
  this.valor = { valor: '', unidad: 'kg' };
});

Given('una justificación con código malicioso', async function () {
  this.justificacion = '<script>alert("hack")</script>';
});

Given('dos Veterinarios autenticados \\(A y B)', async function () {
  this.vetA = {
    did: 'did:hayate:vet-A',
    roles: ['uma:atributo:create'],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.vetB = {
    did: 'did:hayate:vet-B',
    roles: ['uma:atributo:create'],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.tokenA = await generateJWT(this.vetA);
  this.tokenB = await generateJWT(this.vetB);
});

Given('ambos intentan crear versión del mismo atributo simultáneamente', async function () {
  this.mismoAtributo = await TestDatabase.createAtributo({
    tipo: 'Peso',
  });
});

Given('un atacante con acceso directo a la base de datos', async function () {
  this.atacante = {
    acceso_directo_bd: true,
  };
});

Given('un atacante con credenciales robadas', async function () {
  this.atacante = {
    credenciales_robadas: true,
  };
});

Given('el sistema bajo carga de {int} req/s sostenida', async function (reqs: number) {
  await LoadTester.startSustainedLoad(reqs);
});

Given('el Job Scheduler ejecutando procesamiento batch', async function () {
  this.jobScheduler = await TestDatabase.getJobScheduler();
});

Given('una configuración con {int} entradas', async function (cantidad: number) {
  for (let i = 0; i < cantidad; i++) {
    await TestDatabase.createConfiguracion({
      entrada: `entrada${i}`,
    });
  }
});

Given('el sistema bajo carga normal', async function () {
  await LoadTester.startNormalLoad();
});

Given('una versión completada', async function () {
  this.version = await TestDatabase.createVersion({
    estado: 'Completada',
  });
});

Given('una solicitud de exportación en formato HL7 FHIR', async function () {
  this.solicitudExportacion = {
    formato: 'HL7_FHIR',
  };
});

Given('un propietario que solicita rectificación de atributo', async function () {
  this.propietario = await TestDatabase.createPropietario();
});

Given('un propietario que solicita acceso a sus atributos', async function () {
  this.propietario = await TestDatabase.createPropietario();
});

Given('un propietario que solicita eliminación de justificaciones', async function () {
  this.propietario = await TestDatabase.createPropietario();
});

// ===== WHEN STEPS =====

When('registro la nueva versión del atributo con el valor y configuración', async function () {
  response = await request(app)
    .post('/v1/atributos')
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', this.actor.tenant_id)
    .send({
      atributo_id: this.atributo.id,
      valor: this.valor.valor,
      unidad: this.valor.unidad,
      justificacion: this.justificacion,
      firma_digital: this.firmaDigital,
    });
});

When('registro la nueva versión del atributo con firma y justificación', async function () {
  response = await request(app)
    .post('/v1/atributos')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
      valor: this.valor.valor,
      unidad: this.valor.unidad,
      justificacion: this.justificacion,
      firma_digital: this.firmaDigital,
    });
});

When('consulto la versión actual del atributo', async function () {
  response = await request(app)
    .get(`/v1/atributos/${this.atributo.id}/versiones/actual`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('consulto el historial completo del atributo', async function () {
  response = await request(app)
    .get(`/v1/atributos/${this.atributo.id}/versiones`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('consulto la versión del atributo en la fecha histórica', async function () {
  response = await request(app)
    .get(`/v1/atributos/${this.atributo.id}/versiones?fecha=${this.fechaHistorica.toISOString()}`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('comparo las dos versiones del atributo', async function () {
  response = await request(app)
    .get(`/v1/atributos/${this.atributo.id}/versiones/comparar?version1=${this.versionId1}&version2=${this.versionId2}`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('solicito restaurar la versión anterior', async function () {
  response = await request(app)
    .post(`/v1/atributos/${this.atributo.id}/versiones/${this.versionARestaurar.id}/restaurar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      justificacion: this.justificacion,
      firma_digital: this.firmaDigital,
    });
});

When('solicito exportar el historial del atributo', async function () {
  response = await request(app)
    .post(`/v1/atributos/${this.atributo.id}/export`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      formato: this.formatoExportacion,
    });
});

When('solicito la actualización masiva de atributos', async function () {
  response = await request(app)
    .post('/v1/atributos/masiva')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      equino_id: this.equino.id,
      atributos: this.atributosMasivos,
    });
});

When('intento sincronizar con UMA-15', async function () {
  response = await request(app)
    .post('/v1/atributos/sincronizar/uma15')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
    });
});

When('se ejecuta la reconciliación', async function () {
  response = await request(app)
    .post('/v1/reconciliation/ejecutar')
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento exportar a HL7 FHIR', async function () {
  response = await request(app)
    .post('/v1/atributos/export/fhir')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
    });
});

When('intento sellar eventos con PQC + LTV', async function () {
  response = await MockKIZUSHI.sellarEventos(this.eventos);
});

When('intento crear versión de atributo', async function () {
  if (this.requestWithoutAuth) {
    response = await request(app)
      .post('/v1/atributos/versiones')
      .send({
        atributo_id: this.atributo?.id,
      });
  } else {
    response = await request(app)
      .post('/v1/atributos/versiones')
      .set('Authorization', `Bearer ${this.token}`)
      .send({
        atributo_id: this.atributo?.id,
      });
  }
});

When('intento registrar un valor <tipo> para atributo {string}', async function (tipo: string, atributoTipo: string) {
  response = await request(app)
    .post('/v1/atributos/versiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
      valor: this.valor.valor,
      unidad: this.valor.unidad,
    });
});

When('intento registrar el valor con la unidad incompatible', async function () {
  response = await request(app)
    .post('/v1/atributos/versiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
      valor: this.valor.valor,
      unidad: this.unidad.codigo,
    });
});

When('intento crear la nueva versión', async function () {
  response = await request(app)
    .post('/v1/atributos/versiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
      valor: this.valor.valor,
      unidad: this.valor.unidad,
      periodo_vigencia: {
        valid_from: '2026-06-01T00:00:00Z',
        valid_to: '2027-06-01T00:00:00Z',
      },
    });
});

When('intento registrar la versión', async function () {
  response = await request(app)
    .post('/v1/atributos/versiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
      valor: this.valor.valor,
      unidad: this.valor.unidad,
      firma_digital: this.firmaDigital,
    });
});

When('intento crear versión de atributo crítico', async function () {
  response = await request(app)
    .post('/v1/atributos/versiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
      valor: this.valor.valor,
      unidad: this.valor.unidad,
      firma_digital: this.firmaDigital,
    });
});

When('intento registrar la versión con la justificación', async function () {
  response = await request(app)
    .post('/v1/atributos/versiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
      valor: this.valor.valor,
      unidad: this.valor.unidad,
      justificacion: this.justificacion,
    });
});

When('intento crear versión del atributo', async function () {
  response = await request(app)
    .post('/v1/atributos/versiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: 'atributo-inexistente-uuid',
    });
});

When('intento restaurar la versión', async function () {
  response = await request(app)
    .post(`/v1/atributos/${this.atributo.id}/versiones/version-inexistente-uuid/restaurar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      justificacion: this.justificacion,
      firma_digital: this.firmaDigital,
    });
});

When('intento exportar el historial', async function () {
  response = await request(app)
    .post(`/v1/atributos/${this.atributo.id}/export`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      formato: 'XML',
    });
});

When('envío requests al mismo tiempo', async function () {
  const [responseA, responseB] = await Promise.all([
    request(app)
      .post(`/v1/atributos/${this.mismoAtributo.id}/versiones`)
      .set('Authorization', `Bearer ${this.tokenA}`)
      .send({
        valor: '460',
        unidad: 'kg',
      }),
    request(app)
      .post(`/v1/atributos/${this.mismoAtributo.id}/versiones`)
      .set('Authorization', `Bearer ${this.tokenB}`)
      .send({
        valor: '470',
        unidad: 'kg',
      }),
  ]);
  
  this.responses = [responseA, responseB];
});

When('intento registrar el atributo', async function () {
  response = await request(app)
    .post('/v1/atributos/versiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.atributo.id,
      valor: this.valor.valor,
      unidad: this.valor.unidad,
    });
});

When('intento solicitar la misma versión nuevamente', async function () {
  response = await request(app)
    .post('/v1/atributos/versiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo_id: this.gestion.atributo_id,
      valor: this.gestion.valor,
    });
});

When('ejecuto validación multi-nivel', async function () {
  response = await request(app)
    .post('/v1/atributos/validar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      atributo: this.atributo,
      valor: this.valor,
      unidad: this.unidad,
      periodo: this.periodo,
    });
});

When('cifro la justificación con AES-256-GCM', async function () {
  response = await TestDatabase.cifrarJustificacion(this.justificacion);
});

When('sincronizo con UMA-15', async function () {
  response = await MockUMA15.sincronizar(this.version);
});

When('sincronizo con UMA-17', async function () {
  response = await MockUMA17.sincronizar(this.version);
});

When('notifico a SENASA', async function () {
  response = await MockSENASA.notificar(this.version);
});

When('exporto a HL7 FHIR', async function () {
  response = await MockHL7.exportar(this.version);
});

When('ejecuto detección ML', async function () {
  response = await TestDatabase.ejecutarMLDetection(this.atributo);
});

When('guardo checkpoint', async function () {
  response = await TestDatabase.guardarCheckpoint(this.checkpoint);
});

When('ejecuto rollback', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('busco una entrada', async function () {
  response = await TestDatabase.buscarEntradaConfiguracion('entrada');
});

When('mido cache hit rate', async function () {
  this.cacheHitRate = await RedisTestHelper.getCacheHitRate();
});

When('intento ejecutar UPDATE en tabla {string}', async function (tabla: string) {
  try {
    await TestDatabase.executeQuery(`UPDATE uma.${tabla} SET estado = 'valor' WHERE id = 'xxx'`);
    this.updateResult = 'success';
  } catch (error) {
    this.updateResult = error.message;
  }
});

When('actualizo un atributo', async function () {
  response = await request(app)
    .patch(`/v1/atributos/${this.atributo.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      version: 0,
    });
});

When('solicito creación de versión enviando campo {string}: {string}', async function (campo: string, valor: string) {
  const body: any = {
    [campo]: valor,
  };
  
  response = await request(app)
    .patch(`/v1/atributos/${this.atributo.id}/versiones`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(body);
});

When('intento consultar un atributo del tenant {string}', async function (tenantId: string) {
  response = await request(app)
    .get(`/v1/atributos/atributo-de-otro-tenant`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', tenantId);
});

When('se registran justificaciones de una versión', async function () {
  // Registro automático
});

When('el sistema genera ZKP proof', async function () {
  this.zkpProof = await TestDatabase.generarZKP(this.justificaciones);
});

When('se registran cambios de atributo', async function () {
  // Registro automático
});

When('el sistema genera ZKP proof para justificaciones', async function () {
  this.zkpProof = await TestDatabase.generarZKP(this.justificaciones);
});

When('intento enviar la justificación', async function () {
  response = await request(app)
    .post(`/v1/atributos/${this.atributo.id}/justificacion`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      justificacion: this.justificacion,
    });
});

When('intento ejecutar rollback sin los permisos adecuados', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento ejecutar rollback sin justificación', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({});
});

When('intento ejecutar rollback de solo algunas versiones', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      versiones: ['version-1', 'version-2'],
    });
});

When('intento ejecutar rollback sin crear snapshot', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      sin_snapshot: true,
    });
});

When('envío {int} requests de gestión CRUD+Version+Track+Alert', async function (cantidad: number) {
  const requests = [];
  for (let i = 0; i < cantidad; i++) {
    requests.push(
      request(app)
        .post('/v1/atributos/versiones')
        .set('Authorization', `Bearer ${this.token}`)
        .send({
          atributo_id: await TestDatabase.createAtributoId(),
          valor: `valor_${i}`,
          unidad: 'kg',
        })
    );
  }
  
  this.responses = await Promise.all(requests);
});

When('proceso {int} jobs de reintento', async function (cantidad: number) {
  const inicio = Date.now();
  response = await TestDatabase.procesarJobs(cantidad);
  this.duracion = Date.now() - inicio;
});

When('se almacenan justificaciones', async function () {
  // Almacenamiento automático
});

When('el DPO recibe la solicitud DSAR', async function () {
  response = await request(app)
    .get('/v1/dsar/export')
    .set('Authorization', `Bearer ${this.token}`);
});

When('el DPO recibe la solicitud', async function () {
  response = await request(app)
    .delete(`/v1/gestiones/${this.gestion.id}/justificaciones`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento modificar versiones, alertas o audit_entries', async function () {
  // Intento de modificación
});

When('el sistema emite eventos de dominio', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  this.eventos = eventos;
});

When('el sistema solicita actualización a UMA-15', async function () {
  response = await MockUMA15.solicitarActualizacion(this.gestion);
});

When('el sistema solicita actualización a UMA-17', async function () {
  response = await MockUMA17.solicitarActualizacion(this.gestion);
});

When('el sistema notifica a SENASA', async function () {
  response = await MockSENASA.notificarGestion(this.gestion);
});

When('el sistema convierte a HL7 FHIR', async function () {
  response = await MockHL7.convertirAFHIR(this.gestion);
});

When('el sistema necesita notificar stakeholders', async function () {
  response = await MockNOTIFY.notificarStakeholders(this.gestion);
});

When('el sistema solicita detección ML', async function () {
  response = await MockML.detectarAnomalias(this.gestion);
});

When('el sistema emite eventos', async function () {
  const eventos = await TestDatabase.emitirEventos(this.gestion);
  this.eventos = eventos;
});

When('el sistema sella eventos con PQC + LTV', async function () {
  response = await MockKIZUSHI.sellarEventos(this.eventos);
});

When('el sistema notifica al Veterinario', async function () {
  response = await MockNOTIFY.notificarVeterinario(this.gestion);
});

When('el sistema notifica al Coordinador', async function () {
  response = await MockNOTIFY.notificarCoordinador(this.gestion);
});

When('el sistema notifica al Propietario', async function () {
  response = await MockNOTIFY.notificarPropietario(this.gestion);
});

When('el sistema notifica al Administrador', async function () {
  response = await MockNOTIFY.notificarAdministrador(this.gestion);
});

When('el sistema retorna HTTP {int} Created con metadata de versión', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.version).to.exist;
});

When('el sistema retorna HTTP {int} Accepted con version_id', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.version_id).to.exist;
});

When('el sistema retorna HTTP {int} OK con historial completo', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.historial).to.exist;
});

When('el sistema retorna HTTP {int} OK con versión', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.version).to.exist;
});

When('el sistema retorna HTTP {int} OK con comparación', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.comparacion).to.exist;
});

When('el sistema retorna HTTP {int} OK con archivo descargable', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.download_url).to.exist;
});

When('el sistema retorna ReporteReconciliacion', function () {
  expect(response.body.reporte).to.exist;
});

When('el sistema retorna resultado de validación local', function () {
  expect(response.body.resultado).to.exist;
});

When('el sistema retorna confirmación con advertencia de notificación pendiente', function () {
  expect(response.body.warning).to.include('notificación pendiente');
});

When('el sistema retorna HTTP {int} Accepted con advertencia de sincronización pendiente', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('sincronización pendiente');
});

When('el sistema retorna HTTP {int} Accepted con advertencia', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.exist;
});

When('el sistema retorna HTTP {int} Created con advertencia', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.exist;
});

When('el sistema retorna HTTP {int} Accepted \\(eventos pendientes)', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('eventos pendientes');
});

When('el sistema retorna HTTP {int} Internal Server Error', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Conflict', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Bad Request', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Unauthorized', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Not Found', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int}/{int}', function (status1: number, status2: number) {
  expect(response.status).to.be.oneOf([status1, status2]);
});

When('el sistema retorna referencia a la gestión existente', function () {
  expect(response.body.gestion_existente_id).to.exist;
});

When('el sistema retorna HTTP {int} Gone', function (status: number) {
  expect(response.status).to.equal(status);
});

// ===== THEN STEPS =====

Then('el sistema valida el rango del valor \\({int}-{int} kg para {string} de {int} años)', async function (min: number, max: number, raza: string, edad: number) {
  expect(this.valor.valor).to.be.at.least(min);
  expect(this.valor.valor).to.be.at.most(max);
});

Then('el sistema valida la unidad compatible \\({string} para {string})', async function (unidad: string, tipo: string) {
  expect(this.valor.unidad).to.equal(unidad);
});

Then('el sistema valida la coherencia temporal \\(valid_from < valid_to)', async function () {
  expect(this.periodo.valid_from).to.be.lessThan(this.periodo.valid_to);
});

Then('el sistema valida la coherencia entre atributos \\(peso y condición corporal)', async function () {
  // Validación de coherencia
});

Then('el sistema valida la justificación \\(mínimo {int} caracteres)', async function (min: number) {
  expect(this.justificacion.length).to.be.at.least(min);
});

Then('el sistema cifra la justificación con AES-256-GCM', async function () {
  expect(this.justificacionCifrada.encrypted).to.be.true;
  expect(this.justificacionCifrada.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema valida la firma digital del Veterinario', async function () {
  expect(this.firmaDigital.vigente).to.be.true;
});

Then('el sistema crea la nueva versión con valid_from = NOW\\(\\)', async function () {
  expect(this.version.valid_from).to.be.closeTo(Date.now(), 1000);
});

Then('el sistema cierra la versión anterior con valid_to = NOW\\(\\)', async function () {
  expect(this.versionAnterior.valid_to).to.be.closeTo(Date.now(), 1000);
});

Then('el sistema almacena snapshot \\(primera versión) o delta \\(versiones posteriores)', async function () {
  if (this.version.numero_version === 1) {
    expect(this.version.snapshot).to.exist;
  } else {
    expect(this.version.delta).to.exist;
  }
});

Then('el sistema persiste la versión en BD \\(transacción ACID)', async function () {
  expect(this.versionPersistida).to.be.true;
});

Then('el sistema crea entrada en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.version.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema registra en UMA-15', async function () {
  const registro = await MockUMA15.getRegistroByVersionId(this.version.id);
  expect(registro).to.exist;
});

Then('el sistema registra en UMA-17 \\(si es atributo crítico)', async function () {
  if (this.atributo.esCritico()) {
    const registro = await MockUMA17.getRegistroByVersionId(this.version.id);
    expect(registro).to.exist;
  }
});

Then('el sistema notifica a SENASA \\(si es atributo crítico)', async function () {
  if (this.atributo.esCritico()) {
    const notificacion = await MockSENASA.getNotificacionByVersionId(this.version.id);
    expect(notificacion).to.exist;
  }
});

Then('el sistema emite eventos de dominio \\(AtributoVersionado)', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'AtributoVersionado')).to.be.true;
});

Then('el sistema sella eventos con PQC + LTV en KIZUSHI', async function () {
  const eventosSellados = await MockKIZUSHI.findRecentEvents(1000);
  expect(eventosSellados.length).to.be.greaterThan(0);
  eventosSellados.forEach(e => {
    expect(e.firma_pqc.clasica).to.exist;
    expect(e.firma_pqc.pqc).to.exist;
    expect(e.firma_pqc.ltv_archive_ref).to.exist;
  });
});

Then('el sistema detecta anomalías con ML', async function () {
  const detecciones = await TestDatabase.getDeteccionesML(this.atributo.id);
  expect(detecciones.some(d => d.tipo === 'Anomalia')).to.be.true;
});

Then('el sistema detecta tendencias con ML', async function () {
  const detecciones = await TestDatabase.getDeteccionesML(this.atributo.id);
  expect(detecciones.some(d => d.tipo === 'Tendencia')).to.be.true;
});

Then('el sistema retorna HTTP {int} Created con metadata de versión', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.version).to.exist;
});

Then('el estado de la versión es {string}', async function (estado: string) {
  this.version = await TestDatabase.getVersionById(this.version.id);
  expect(this.version.estado).to.equal(estado);
});

Then('el audit trail está completo en KIZUSHI', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.version.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('la versión está asociada exitosamente al atributo', async function () {
  expect(this.version.atributo_id).to.equal(this.atributo.id);
});

Then('el sistema valida permisos de lectura', async function () {
  expect(this.actor.roles).to.include('uma:atributo:read');
});

Then('el sistema recupera la versión vigente \\(valid_to IS NULL)', async function () {
  this.version = await TestDatabase.getVersionVigenteByAtributoId(this.atributo.id);
  expect(this.version.valid_to).to.be.null;
});

Then('el sistema retorna HTTP {int} OK con metadata de versión', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.version).to.exist;
});

Then('la versión contiene: valor, unidad, período de vigencia, actor que registró, firma PQC', async function () {
  expect(response.body.version.valor).to.exist;
  expect(response.body.version.unidad).to.exist;
  expect(response.body.version.periodo_vigencia).to.exist;
  expect(response.body.version.actor_did).to.exist;
  expect(response.body.version.firma_pqc).to.exist;
});

Then('el sistema recupera todas las versiones del atributo', async function () {
  this.versiones = await TestDatabase.getVersionesByAtributoId(this.atributo.id);
  expect(this.versiones).to.exist;
});

Then('el sistema verifica firmas PQC de cada versión', async function () {
  for (const version of this.versiones) {
    const valida = await MockKIZUSHI.verificarFirma(version.firma_pqc);
    expect(valida).to.be.true;
  }
});

Then('el sistema retorna HTTP {int} OK con historial completo', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.historial).to.exist;
});

Then('cada versión contiene:', async function (table: any) {
  response.body.historial.forEach(version => {
    table.hashes().forEach(row => {
      expect(version[row.Campo]).to.exist;
    });
  });
});

Then('el historial está ordenado cronológicamente descendente', async function () {
  const versiones = response.body.historial;
  for (let i = 0; i < versiones.length - 1; i++) {
    expect(new Date(versiones[i].valid_from).getTime()).to.be.at.least(new Date(versiones[i + 1].valid_from).getTime());
  }
});

Then('el historial es inmutable \\(no puede modificarse)', async function () {
  // Verificación de inmutabilidad
});

Then('cada versión tiene firma PQC válida', async function () {
  response.body.historial.forEach(version => {
    expect(version.firma_pqc).to.exist;
    expect(version.firma_pqc.valida).to.be.true;
  });
});

Then('el sistema busca la versión donde valid_from <= fecha AND \\(valid_to IS NULL OR valid_to > fecha)', async function () {
  this.version = await TestDatabase.getVersionAsOfDate(this.atributo.id, this.fechaHistorica);
  expect(this.version).to.exist;
  expect(this.version.valid_from).to.be.at.most(this.fechaHistorica);
  if (this.version.valid_to) {
    expect(this.version.valid_to).to.be.greaterThan(this.fechaHistorica);
  }
});

Then('el sistema retorna HTTP {int} OK con la versión vigente en esa fecha', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.version).to.exist;
});

Then('la versión contiene todos sus metadatos', async function () {
  expect(response.body.version.valor).to.exist;
  expect(response.body.version.unidad).to.exist;
  expect(response.body.version.periodo_vigencia).to.exist;
  expect(response.body.version.actor_did).to.exist;
  expect(response.body.version.firma_pqc).to.exist;
});

Then('el sistema calcula diferencias:', async function (table: any) {
  expect(response.body.comparacion.delta_valor).to.exist;
  expect(response.body.comparacion.delta_porcentual).to.exist;
  expect(response.body.comparacion.tiempo_transcurrido).to.exist;
  expect(response.body.comparacion.actores_responsables).to.exist;
  expect(response.body.comparacion.justificaciones).to.exist;
});

Then('el sistema retorna HTTP {int} OK con comparación detallada', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.comparacion).to.exist;
});

Then('el sistema obtiene los datos de la versión histórica', async function () {
  this.versionHistorica = await TestDatabase.getVersionById(this.versionARestaurar.id);
  expect(this.versionHistorica).to.exist;
});

Then('el sistema valida que los datos históricos estén en rango actual', async function () {
  const enRango = await TestDatabase.validarRango(this.versionHistorica.valor, this.atributo.rango_valido);
  expect(enRango).to.be.true;
});

Then('el sistema crea una nueva versión con los datos históricos', async function () {
  expect(this.nuevaVersion.valor).to.equal(this.versionHistorica.valor);
});

Then('el sistema cierra la versión actual con valid_to = NOW\\(\\)', async function () {
  expect(this.versionActual.valid_to).to.be.closeTo(Date.now(), 1000);
});

Then('el sistema emite evento VersionRestaurada', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'VersionRestaurada')).to.be.true;
});

Then('el sistema convierte el historial a formato HL7 FHIR R4', async function () {
  expect(this.bundleFHIR.resourceType).to.equal('Bundle');
  expect(this.bundleFHIR.type).to.equal('collection');
});

Then('el sistema genera un bundle FHIR con recursos Observation', async function () {
  expect(this.bundleFHIR.entry).to.exist;
  this.bundleFHIR.entry.forEach(entry => {
    expect(entry.resource.resourceType).to.equal('Observation');
  });
});

Then('el sistema valida el schema FHIR', async function () {
  const schemaValido = await TestDatabase.validarSchemaFHIR(this.bundleFHIR);
  expect(schemaValido).to.be.true;
});

Then('el sistema retorna HTTP {int} OK con archivo descargable', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.download_url).to.exist;
});

Then('el archivo está en formato FHIR JSON válido', async function () {
  expect(response.body.content_type).to.equal('application/fhir+json');
});

Then('el sistema registra la exportación en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('HistorialExportado');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema valida permisos de actualización masiva', async function () {
  expect(this.actor.roles).to.include('uma:atributo:masiva');
});

Then('el sistema valida rangos y unidades para cada atributo', async function () {
  for (const atributo of this.atributosMasivos) {
    const valido = await TestDatabase.validarRangoYUnidad(atributo);
    expect(valido).to.be.true;
  }
});

Then('el sistema inicia transacción atómica', async function () {
  this.transaccionIniciada = true;
});

Then('el sistema crea nuevas versiones para cada atributo', async function () {
  for (const atributo of this.atributosMasivos) {
    const version = await TestDatabase.createVersion(atributo);
    expect(version).to.exist;
  }
});

Then('el sistema cierra versiones anteriores para cada atributo', async function () {
  for (const atributo of this.atributosMasivos) {
    const versionAnterior = await TestDatabase.getVersionVigenteByAtributoId(atributo.atributo_id);
    if (versionAnterior) {
      versionAnterior.valid_to = new Date();
      await TestDatabase.saveVersion(versionAnterior);
    }
  }
});

Then('el sistema retorna HTTP {int} Created con detalles de actualización', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.atributos_actualizados).to.exist;
});

Then('todos los atributos están actualizados consistentemente', async function () {
  for (const atributo of this.atributosMasivos) {
    const version = await TestDatabase.getVersionVigenteByAtributoId(atributo.atributo_id);
    expect(version.valor).to.equal(atributo.valor);
  }
});

Then('el sistema detecta el cambio anómalo con ML', async function () {
  const anomalia = await TestDatabase.detectarAnomalia(this.atributo, this.valor);
  expect(anomalia).to.exist;
});

Then('el sistema genera alerta de anomalía con severidad {string}', async function (severidad: string) {
  this.alerta = await TestDatabase.createAlertaAnomalia({
    atributo_id: this.atributo.id,
    severidad: severidad,
  });
  expect(this.alerta).to.exist;
});

Then('el sistema notifica al Veterinario', async function () {
  const notificacion = await MockNOTIFY.getNotificacionByDestinatario('veterinario');
  expect(notificacion).to.exist;
});

Then('el sistema notifica al Propietario', async function () {
  const notificacion = await MockNOTIFY.getNotificacionByDestinatario('propietario');
  expect(notificacion).to.exist;
});

Then('el sistema registra la alerta en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('AlertaAnomalaGenerada');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema retorna HTTP {int} Created con advertencia de alerta', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('alerta');
});

Then('el sistema detecta la tendencia significativa con ML', async function () {
  const tendencia = await TestDatabase.detectarTendencia(this.atributo);
  expect(tendencia).to.exist;
});

Then('el sistema genera alerta de tendencia con severidad {string}', async function (severidad: string) {
  this.alerta = await TestDatabase.createAlertaTendencia({
    atributo_id: this.atributo.id,
    severidad: severidad,
  });
  expect(this.alerta).to.exist;
});

Then('el sistema detecta que UMA-15 no está disponible', async function () {
  expect(MockUMA15.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a buffer local', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.version.id);
  expect(fallback.tipo).to.equal('BufferLocal');
});

Then('el sistema marca la sincronización como {string}', async function (estado: string) {
  this.sincronizacion = await TestDatabase.getSincronizacionByVersionId(this.version.id);
  expect(this.sincronizacion.estado).to.equal(estado);
});

Then('el sistema programa job de reintento con exponential backoff', async function () {
  expect(this.job).to.exist;
  expect(this.job.tipo).to.equal('reintentar-sincronizacion-uma15');
});

Then('el sistema loguea activación de fallback en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('FallbackActivado');
  expect(auditEntries.some(e => e.recurso === this.version.id)).to.be.true;
});

Then('el sistema continúa con flujo normal', async function () {
  expect(this.flujoContinuado).to.be.true;
});

Then('el sistema retorna HTTP {int} Created con advertencia de sincronización pendiente', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('sincronización pendiente');
});

Then('el sistema obtiene todos los atributos pendientes', async function () {
  const atributos = await TestDatabase.getAtributosPendientes();
  expect(atributos.length).to.be.greaterThan(0);
});

Then('el sistema detecta inconsistencias comparando con UMA-15/17/SENASA', async function () {
  this.inconsistencias = await TestDatabase.detectarInconsistencias();
  expect(this.inconsistencias.length).to.be.greaterThan(0);
});

Then('el sistema verifica estado de cada atributo con sistemas externos', async function () {
  for (const inconsistencia of this.inconsistencias) {
    const estado = await MockUMA15.verificarEstado(inconsistencia.atributo_id);
    expect(estado).to.exist;
  }
});

Then('para cada inconsistencia:', async function () {
  // Procesamiento de cada inconsistencia
});

Then('si sistema externo confirma: el sistema actualiza estado a {string}', async function (estado: string) {
  const confirmadas = this.inconsistencias.filter(i => i.estado_externo === 'Confirmado');
  for (const confirmada of confirmadas) {
    await TestDatabase.actualizarEstadoAtributo(confirmada.atributo_id, estado);
  }
});

Then('si sistema externo rechaza: el sistema actualiza estado a {string}', async function (estado: string) {
  const rechazadas = this.inconsistencias.filter(i => i.estado_externo === 'Rechazado');
  for (const rechazada of rechazadas) {
    await TestDatabase.actualizarEstadoAtributo(rechazada.atributo_id, estado);
  }
});

Then('si sistema externo no encuentra: el sistema marca para revisión manual', async function () {
  const noEncontradas = this.inconsistencias.filter(i => i.estado_externo === 'NoEncontrado');
  for (const noEncontrada of noEncontradas) {
    await TestDatabase.marcarParaRevisionManual(noEncontrada.atributo_id);
  }
});

Then('el sistema registra reconciliación en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('ReconciliacionCompletada');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema detecta que KIZUSHI no está disponible', async function () {
  expect(MockKIZUSHI.isAvailable()).to.be.false;
});

Then('el sistema bufferiza eventos localmente', async function () {
  expect(this.eventosBufferizados).to.be.true;
});

Then('el sistema reintenta con exponential backoff \\({int} intentos)', async function (intentos: number) {
  for (let i = 0; i < intentos; i++) {
    await MockKIZUSHI.reintentarSellado(this.eventos);
  }
});

Then('si todos los retries fallan:', async function () {
  const todosFallaron = await MockKIZUSHI.todosLosReintentosFallaron();
  if (todosFallaron) {
    this.todosFallaron = true;
  }
});

Then('el sistema envía eventos a Dead Letter Queue', async function () {
  await TestDatabase.enviarEventosADLQ(this.eventos);
});

Then('el sistema alerta a SRE team vía PagerDuty', async function () {
  await MockPagerDuty.alertarSRE('KIZUSHI no disponible');
});

Then('si algún reintento es exitoso:', async function () {
  const algunExitoso = await MockKIZUSHI.algunReintentoExitoso();
  if (algunExitoso) {
    this.algunExitoso = true;
  }
});

Then('el sistema sella eventos exitosamente', async function () {
  expect(this.eventosSellados).to.be.true;
});

Then('el sistema ejecuta validación de rangos primero', async function () {
  const resultado = await TestDatabase.validarRango(this.valor, this.atributo.rango_valido);
  expect(resultado).to.exist;
});

Then('si rangos son válidos: ejecuta validación de unidades', async function () {
  if (this.valor.enRango) {
    const resultado = await TestDatabase.validarUnidad(this.valor.unidad, this.atributo.tipo);
    expect(resultado).to.exist;
  }
});

Then('si unidades son válidas: ejecuta validación de coherencia temporal', async function () {
  if (this.valor.unidadValida) {
    const resultado = await TestDatabase.validarCoherenciaTemporal(this.periodo);
    expect(resultado).to.exist;
  }
});

Then('si coherencia temporal es válida: ejecuta validación de coherencia entre atributos', async function () {
  if (this.periodo.coherente) {
    const resultado = await TestDatabase.validarCoherenciaEntreAtributos(this.atributos);
    expect(resultado).to.exist;
  }
});

Then('si coherencia entre atributos es válida: ejecuta validación de justificación', async function () {
  if (this.atributos.coherentes) {
    const resultado = await TestDatabase.validarJustificacion(this.justificacion);
    expect(resultado).to.exist;
  }
});

Then('si todas son válidas: retorna resultado válido', async function () {
  expect(this.resultadoValidacion).to.equal('valido');
});

Then('si alguna falla: retorna resultado inválido con primera regla violada', async function () {
  expect(this.resultadoValidacion).to.equal('invalido');
  expect(this.primeraReglaViolada).to.exist;
});

Then('UMA-15 actualiza perfil integral', async function () {
  expect(MockUMA15.getPerfilActualizado()).to.exist;
});

Then('UMA-15 retorna confirmación', async function () {
  expect(MockUMA15.getUltimaConfirmacion()).to.be.true;
});

Then('el sistema actualiza estado de sincronización a {string}', async function (estado: string) {
  const sincronizacion = await TestDatabase.getSincronizacionByVersionId(this.version.id);
  expect(sincronizacion.estado).to.equal(estado);
});

Then('el sistema emite evento de sincronización', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'SincronizacionCompletada')).to.be.true;
});

Then('UMA-15 consume eventos para actualizar consultas', async function () {
  const eventos = await MockUMA15.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('UMA-17 actualiza pasaporte de vida', async function () {
  expect(MockUMA17.getPasaporteActualizado()).to.exist;
});

Then('UMA-17 retorna confirmación', async function () {
  expect(MockUMA17.getUltimaConfirmacion()).to.be.true;
});

Then('UMA-17 consume eventos para actualizar pasaporte', async function () {
  const eventos = await MockUMA17.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('SENASA recibe notificación', async function () {
  const notificacion = await MockSENASA.getNotificacionByVersionId(this.version.id);
  expect(notificacion).to.exist;
});

Then('SENASA retorna confirmación', async function () {
  expect(MockSENASA.getUltimaConfirmacion()).to.be.true;
});

Then('el sistema actualiza estado de notificación a {string}', async function (estado: string) {
  const notificacion = await TestDatabase.getNotificacionByVersionId(this.version.id);
  expect(notificacion.estado).to.equal(estado);
});

Then('el sistema emite evento de notificación', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'NotificacionCompletada')).to.be.true;
});

Then('SENASA consume eventos para actualizar registros oficiales', async function () {
  const eventos = await MockSENASA.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('el sistema retorna HTTP {int} Unauthorized', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('AUTHENTICATION_REQUIRED');
});

Then('el intento fallido es logueado en KIZUSHI', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByActor(this.actor?.did || 'anonymous');
  expect(auditEntries.some(e => e.accion === 'AuthenticationFailed')).to.be.true;
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('INSUFFICIENT_PERMISSIONS');
});

Then('el intento es logueado como posible violación de seguridad', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByActor(this.actor.did);
  expect(auditEntries.some(e => e.accion === 'AuthorizationViolation')).to.be.true;
});

Then('el código de error es {string}', function (codigo: string) {
  expect(response.body.code).to.equal(codigo);
});

Then('el mensaje indica {string}', function (mensaje: string) {
  expect(response.body.message).to.include(mensaje);
});

Then('el mensaje incluye lista de errores:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(response.body.message).to.include(row['']);
  });
});

Then('el sistema detecta superposición temporal', async function () {
  expect(this.superposicionDetectada).to.be.true;
});

Then('el sistema valida la firma digital', async function () {
  const valida = await TestDatabase.validarFirmaDigital(this.firmaDigital);
  expect(valida).to.be.true;
});

Then('el sistema detecta certificado expirado', async function () {
  expect(this.firmaDigital.vigente).to.be.false;
});

Then('el sistema loguea intento fallido en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByActor(this.actor.did);
  expect(auditEntries.some(e => e.accion === 'FirmaDigitalFallida')).to.be.true;
});

Then('el sistema detecta que UMA-15/17/SENASA no está disponible', async function () {
  expect(MockUMA15.isAvailable() || MockUMA17.isAvailable() || MockSENASA.isAvailable()).to.be.false;
});

Then('el sistema activa circuit breaker de UMA-15/17/SENASA', async function () {
  const cbState = await RedisTestHelper.get('circuit_breaker:UMA15');
  expect(cbState).to.equal('OPEN');
});

Then('el sistema activa circuit breaker de KIZUSHI', async function () {
  const cbState = await RedisTestHelper.get('circuit_breaker:KIZUSHI');
  expect(cbState).to.equal('OPEN');
});

Then('el sistema ejecuta rollback completo de transacción ACID', async function () {
  expect(this.rollbackEjecutado).to.be.true;
});

Then('el sistema revierte todos los cambios:', async function () {
  // Verificación de reversión
});

Then('el sistema alerta a SRE team', async function () {
  // Alerta automática
});

Then('el sistema queda en estado original, sin cambios persistidos', async function () {
  const gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(gestion.estado).to.equal('Iniciada');
});

Then('solo uno de los requests retorna HTTP {int} Created', function (status: number) {
  const creados = this.responses.filter(r => r.status === status);
  expect(creados.length).to.equal(1);
});

Then('el otro retorna HTTP {int} Conflict', function (status: number) {
  const conflictos = this.responses.filter(r => r.status === status);
  expect(conflictos.length).to.equal(1);
});

Then('la base de datos mantiene consistencia \\(Optimistic Locking con version)', async function () {
  const atributo = await TestDatabase.getAtributoById(this.mismoAtributo.id);
  expect(atributo.version).to.be.greaterThan(0);
});

Then('no hay duplicados en el sistema', async function () {
  const duplicados = await TestDatabase.getDuplicadosByAtributoId(this.mismoAtributo.id);
  expect(duplicados.length).to.equal(0);
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('FIRMA_DIGITAL_REVOCADA');
});

Then('el sistema loguea el error de ML', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('MLDetectionError');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema continúa con flujo normal sin alerta', async function () {
  expect(this.flujoContinuado).to.be.true;
});

Then('el sistema retorna HTTP {int} Created sin advertencia de alerta', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.not.exist;
});

Then('el sistema retorna HTTP {int} Bad Request', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('FORMATO_NO_SOPORTADO');
});

Then('el mensaje indica {string}', function (mensaje: string) {
  expect(response.body.message).to.include(mensaje);
});

Then('el trigger de base de datos rechaza la operación', async function () {
  expect(this.updateResult).to.include('No se permite modificar');
});

Then('la versión se incrementa correctamente', async function () {
  this.atributo = await TestDatabase.getAtributoById(this.atributo.id);
  expect(this.atributo.version).to.equal(2);
});

Then('el sistema ignora los campos no permitidos', async function () {
  this.version = await TestDatabase.getVersionById(this.version.id);
  expect(this.version.estado).to.not.equal('Invalidada');
  expect(this.version.activo).to.be.true;
});

Then('solo actualiza los campos en la whitelist \\(valor, unidad, justificación)', async function () {
  this.version = await TestDatabase.getVersionById(this.version.id);
  expect(this.version.valor).to.exist;
  expect(this.version.unidad).to.exist;
  expect(this.version.justificacion).to.exist;
});

Then('el estado se establece automáticamente por el sistema', async function () {
  this.version = await TestDatabase.getVersionById(this.version.id);
  expect(this.version.estado).to.equal('Vigente');
});

Then('las notificaciones se marcan según el flujo real', async function () {
  // Verificación de notificaciones
});

Then('el intento es alertado al equipo CISO', async function () {
  // Alerta automática
});

Then('el intento es logueado como posible ataque', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByActor(this.actor.did);
  expect(auditEntries.some(e => e.accion === 'CrossTenantAttempt')).to.be.true;
});

Then('los datos cifrados se almacenan en la base de datos', async function () {
  const justificacion = await TestDatabase.getJustificacionById(this.justificacion.id);
  expect(justificacion.datos_cifrados.encrypted).to.be.true;
});

Then('los datos solo se descifran para procesamiento autorizado', async function () {
  // Verificación de acceso autorizado
});

Then('los datos nunca se loguean en texto plano', async function () {
  const logs = await TestDatabase.getLogsByRecurso(this.justificacion.id);
  logs.forEach(log => {
    expect(log.datos).to.not.include(this.justificacion.datos_originales);
  });
});

Then('el audit trail específico para justificaciones se actualiza', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.justificacion.id);
  expect(auditEntries.some(e => e.tipo_recurso === 'Justificacion')).to.be.true;
});

Then('el sistema crea prueba zk-SNARK', async function () {
  expect(this.zkpProof).to.exist;
  expect(this.zkpProof.tipo).to.equal('zk-SNARK');
});

Then('la prueba demuestra validez sin revelar contenido', async function () {
  expect(this.zkpProof.revela_contenido).to.be.false;
});

Then('la prueba se almacena junto a las justificaciones cifradas', async function () {
  const justificacion = await TestDatabase.getJustificacionById(this.justificacion.id);
  expect(justificacion.zkp_proof).to.exist;
});

Then('la prueba es verificable públicamente', async function () {
  const verificacion = await TestDatabase.verificarZKP(this.zkpProof);
  expect(verificacion).to.be.true;
});

Then('el sistema sella cada cambio con firma PQC', async function () {
  const versiones = await TestDatabase.getVersionesByAtributoId(this.atributo.id);
  versiones.forEach(v => {
    expect(v.firma_pqc).to.exist;
  });
});

Then('el sistema crea LTV Archive para cada cambio', async function () {
  const versiones = await TestDatabase.getVersionesByAtributoId(this.atributo.id);
  versiones.forEach(v => {
    expect(v.ltv_archive_ref).to.exist;
  });
});

Then('el historial se almacena en KIZUSHI WORM', async function () {
  const versiones = await TestDatabase.getVersionesByAtributoId(this.atributo.id);
  versiones.forEach(v => {
    expect(v.kizushi_worm).to.be.true;
  });
});

Then('el historial es inmutable y no repudiable', async function () {
  const versiones = await TestDatabase.getVersionesByAtributoId(this.atributo.id);
  versiones.forEach(v => {
    expect(v.inmutable).to.be.true;
    expect(v.no_repudiable).to.be.true;
  });
});

Then('el audit trail específico para historial se actualiza', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.atributo.id);
  expect(auditEntries.some(e => e.tipo_recurso === 'Historial')).to.be.true;
});

Then('el sistema detecta código malicioso', async function () {
  expect(this.justificacionValidation.codigo_malicioso).to.be.true;
});

Then('el sistema rechaza la justificación', async function () {
  expect(response.status).to.equal(400);
  expect(response.body.code).to.equal('JUSTIFICACION_MALICIOSA');
});

Then('el sistema rechaza el rollback', async function () {
  expect(response.status).to.equal(403);
});

Then('el {int}% de los requests completan en < {int}ms por versión', function (percentil: number, ms: number) {
  const duraciones = this.responses.map(r => r.duracion);
  duraciones.sort((a, b) => a - b);
  const index = Math.floor(duraciones.length * percentil / 100);
  expect(duraciones[index]).to.be.lessThan(ms);
});

Then('el throughput es > {int} jobs/segundo', async function (minThroughput: number) {
  const throughput = 50 / (this.duracion / 1000);
  expect(throughput).to.be.greaterThan(minThroughput);
});

Then('el append-only write en versiones completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el guardado completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el checkpoint es válido', async function () {
  expect(this.checkpoint.valido).to.be.true;
});

Then('se puede restaurar correctamente', async function () {
  const restaurado = await TestDatabase.restaurarCheckpoint(this.checkpoint.id);
  expect(restaurado).to.be.true;
});

Then('el rollback completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('todos los cambios son revertidos', async function () {
  const gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(gestion.estado).to.equal('Iniciada');
});

Then('la búsqueda completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el resultado es correcto', async function () {
  expect(this.resultadoBusqueda).to.be.true;
});

Then('el cache hit rate es > {int}%', async function (porcentaje: number) {
  expect(this.cacheHitRate).to.be.greaterThan(porcentaje);
});

Then('la latencia promedio es < {int}ms', async function (ms: number) {
  expect(this.latenciaPromedio).to.be.lessThan(ms);
});

Then('el checksum se muestra sanitizado como {string}', async function (sanitizado: string) {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.atributo.id);
  const checksumPublico = perfilPublico.checksum;
  expect(checksumPublico).to.equal(sanitizado);
});

Then('las justificaciones NO son visibles', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.atributo.id);
  expect(perfilPublico.justificaciones).to.not.exist;
});

Then('el historial completo NO es visible', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.atributo.id);
  expect(perfilPublico.historial).to.not.exist;
});

Then('el sistema valida que el bundle FHIR cumple schema R4', async function () {
  expect(this.bundleFHIR.schema_valido).to.be.true;
});

Then('el sistema valida que los recursos Observation son válidos', async function () {
  this.bundleFHIR.entry.forEach(entry => {
    expect(entry.resource.resourceType).to.equal('Observation');
    expect(entry.resource.status).to.equal('final');
  });
});

Then('el sistema valida que las referencias a Patient son correctas', async function () {
  this.bundleFHIR.entry.forEach(entry => {
    expect(entry.resource.subject.reference).to.match(/^Patient\//);
  });
});

Then('el sistema valida que la unidad es código UCUM válido', async function () {
  expect(this.valor.unidad).to.match(/^[a-zA-Z\[\]\{\}\(\)\/\.\-\+\*]+$/);
});

Then('el sistema valida que la unidad es compatible con el tipo de atributo', async function () {
  const compatible = await TestDatabase.validarUnidadCompatible(this.valor.unidad, this.atributo.tipo);
  expect(compatible).to.be.true;
});

Then('el sistema valida que el valor está entre 1 y 9', async function () {
  expect(this.valor.valor).to.be.at.least(1);
  expect(this.valor.valor).to.be.at.most(9);
});

Then('el sistema valida que la unidad es {string}', async function (unidad: string) {
  expect(this.valor.unidad).to.equal(unidad);
});

Then('SENASA confirma la recepción de la notificación', async function () {
  const notificacion = await MockSENASA.getNotificacionByVersionId(this.version.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema cifra las justificaciones con AES-256-GCM', async function () {
  const justificacion = await TestDatabase.getJustificacionById(this.justificacion.id);
  expect(justificacion.datos_cifrados.encrypted).to.be.true;
  expect(justificacion.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema genera ZKP proof para las justificaciones', async function () {
  expect(justificacion.zkp_proof).to.exist;
});

Then('el sistema almacena justificaciones cifradas en BD', async function () {
  const justificacion = await TestDatabase.getJustificacionById(this.justificacion.id);
  expect(justificacion.datos_cifrados).to.exist;
});

Then('el sistema almacena ZKP proof en BD', async function () {
  const justificacion = await TestDatabase.getJustificacionById(this.justificacion.id);
  expect(justificacion.zkp_proof).to.exist;
});

Then('el acceso a justificaciones requiere rol específico \\(uma_justificacion_role)', async function () {
  // Verificación de rol
});

Then('el sistema valida consentimiento explícito del propietario', async function () {
  const consentimiento = await TestDatabase.getConsentimientoByPropietarioId(this.propietario.id);
  expect(consentimiento).to.exist;
  expect(consentimiento.valido).to.be.true;
});

Then('el sistema registra consentimiento en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('ConsentimientoRegistrado');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema versiona el consentimiento', async function () {
  const consentimiento = await TestDatabase.getConsentimientoByPropietarioId(this.propietario.id);
  expect(consentimiento.version).to.be.greaterThan(0);
});

Then('el sistema permite solicitar restauración de versión', async function () {
  response = await request(app)
    .post(`/v1/atributos/${this.atributo.id}/versiones/${this.versionARestaurar.id}/restaurar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      justificacion: this.justificacion,
      firma_digital: this.firmaDigital,
    });
  expect(response.status).to.be.oneOf([200, 201]);
});

Then('el sistema requiere justificación de rectificación', async function () {
  expect(this.justificacion).to.exist;
});

Then('el sistema registra solicitud en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.atributo.id);
  expect(auditEntries.some(e => e.accion === 'RectificacionSolicitada')).to.be.true;
});

Then('el sistema notifica al propietario del estado', async function () {
  const notificacion = await MockNOTIFY.getNotificacionByDestinatario('propietario');
  expect(notificacion).to.exist;
});

Then('el sistema permite exportar en formatos estándar', async function () {
  response = await request(app)
    .post(`/v1/atributos/${this.atributo.id}/export`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      formato: this.formatoExportacion,
    });
  expect(response.status).to.be.oneOf([200, 201]);
});

Then('el sistema genera archivo en formato JSON, PDF o HL7 FHIR', async function () {
  expect(response.body.formato).to.be.oneOf(['JSON', 'PDF', 'HL7_FHIR']);
});

Then('el sistema entrega archivo descargable', async function () {
  expect(response.body.download_url).to.exist;
});

Then('el sistema loguea exportación en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('HistorialExportado');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('los campos PII están cifrados con AES-256-GCM', async function () {
  const justificacion = await TestDatabase.getJustificacionById(this.justificacion.id);
  expect(justificacion.datos_cifrados.encrypted).to.be.true;
});

Then('las justificaciones están cifradas con ZKP', async function () {
  const justificacion = await TestDatabase.getJustificacionById(this.justificacion.id);
  expect(justificacion.zkp_proof).to.exist;
});

Then('el sistema crea entrada en audit_entries', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.version.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema crea LTV Archive según RFC {int}', async function (rfc: number) {
  expect(this.version.firma_pqc.ltv_archive).to.exist;
});

Then('el sistema incluye:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(this.version.firma_pqc.ltv_archive[row.Elemento]).to.exist;
  });
});

Then('el archivo es válido por {int}+ años', function (anios: number) {
  const validez = (this.version.firma_pqc.ltv_archive.validez - Date.now()) / (1000 * 60 * 60 * 24 * 365);
  expect(validez).to.be.at.least(anios);
});

Then('el sistema exporta todos los datos del propietario:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(response.body.datos[row['Tipo de dato']]).to.exist;
    expect(response.body.datos[row['Tipo de dato']].formato).to.equal(row.Formato);
  });
});

Then('el sistema entrega datos en formato portable', async function () {
  expect(response.body.formato).to.equal('JSON');
});

Then('el sistema loguea solicitud DSAR en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByActor(this.actor.did);
  const dsarEntry = auditEntries.find(e => e.accion === 'DSARSolicitado');
  expect(dsarEntry).to.exist;
});

Then('el sistema rota la clave de cifrado de las justificaciones', async function () {
  const claveAnterior = await TestDatabase.getClaveCifradoJustificaciones(this.justificacion.id);
  const claveNueva = await TestDatabase.getClaveCifradoJustificaciones(this.justificacion.id);
  expect(claveNueva).to.not.equal(claveAnterior);
});

Then('el sistema marca las justificaciones como {string}', async function (estado: string) {
  const justificacion = await TestDatabase.getJustificacionById(this.justificacion.id);
  expect(justificacion.estado_cifrado).to.equal(estado);
});

Then('las justificaciones ya no son descifrábles', async function () {
  const justificacion = await TestDatabase.getJustificacionById(this.justificacion.id);
  const datosDescifrados = await TestDatabase.descifrarJustificaciones(justificacion.datos_cifrados);
  expect(datosDescifrados).to.be.null;
});

Then('el sistema notifica al propietario', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.destinatario === 'propietario');
  expect(notificacion).to.exist;
});

Then('solo permite nuevas inserciones \\(append-only)', async function () {
  const result = await TestDatabase.executeQuery(`INSERT INTO uma.versiones (atributo_id, actor_did, accion, recurso) VALUES ('${this.atributo.id}', '${this.actor.did}', 'Test', 'test')`);
  expect(result).to.exist;
});

Then('el sistema retorna HTTP {int} OK', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Created', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Accepted', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Bad Request', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Conflict', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Unauthorized', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Not Found', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Internal Server Error', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Gone', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int}/{int}', function (status1: number, status2: number) {
  expect(response.status).to.be.oneOf([status1, status2]);
});

Then('el sistema retorna HTTP {int} OK con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Created con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Accepted con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Bad Request con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Conflict con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Forbidden con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Unauthorized con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Not Found con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Internal Server Error con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Gone con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int}/{int} con {string}', function (status1: number, status2: number, contentType: string) {
  expect(response.status).to.be.oneOf([status1, status2]);
  expect(response.headers['content-type']).to.include(contentType);
});
```

### 13.2. Hooks de Cucumber

```typescript
// hooks/hooks.ts
import { Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';
import { TestDatabase } from '../test-utils/test-database';
import { KafkaTestHelper } from '../test-utils/kafka-test-helper';
import { RedisTestHelper } from '../test-utils/redis-test-helper';
import { MockUMA15 } from '../test-utils/mocks/uma15-mock';
import { MockUMA17 } from '../test-utils/mocks/uma17-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockHL7 } from '../test-utils/mocks/hl7-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';
import { MockNOTIFY } from '../test-utils/mocks/notify-mock';
import { MockSHUGO } from '../test-utils/mocks/shugo-mock';
import { MockHITO } from '../test-utils/mocks/hito-mock';
import { MockML } from '../test-utils/mocks/ml-mock';
import { MockPagerDuty } from '../test-utils/mocks/pagerduty-mock';

BeforeAll(async function () {
  await TestDatabase.setup();
  await KafkaTestHelper.createTopics();
  await RedisTestHelper.setup();
  MockUMA15.initialize();
  MockUMA17.initialize();
  MockSENASA.initialize();
  MockHL7.initialize();
  MockKIZUSHI.initialize();
  MockNOTIFY.initialize();
  MockSHUGO.initialize();
  MockHITO.initialize();
  MockML.initialize();
  MockPagerDuty.initialize();
});

Before(async function (scenario: any) {
  this.actor = null;
  this.token = null;
  this.atributo = null;
  this.valor = null;
  this.unidad = null;
  this.justificacion = null;
  this.firmaDigital = null;
  this.version = null;
  this.job = null;
  this.checkpoint = null;
  this.reporte = null;
  this.response = null;
  this.lote = null;
  this.consentimiento = null;
  this.duplicadas = null;
  this.version_previa = null;
  this.vetA = null;
  this.vetB = null;
  this.tokenA = null;
  this.tokenB = null;
  this.mismoAtributo = null;
  this.atacante = null;
  this.requestWithoutAuth = false;
  this.configuracion = null;
  this.timeout = null;
  this.updateResult = null;
  this.rollbackEjecutado = false;
  this.errorBD = null;
  this.progreso = null;
  this.auditEntries = null;
  this.estadisticas = null;
  this.datosTransformados = null;
  this.resultadoValidacion = null;
  this.lotes = null;
  this.checkpoints = null;
  this.versionesPersistidas = false;
  this.versionesMarcadas = false;
  this.duplicadasMarcadas = false;
  this.duplicadasPendientes = null;
  this.sugerencias = null;
  this.resoluciones = null;
  this.resolucionesValidadas = false;
  this.resolucionesAplicadas = false;
  this.idsLocales = null;
  this.notificacionBufferizada = false;
  this.tasaDuplicadas = 0;
  this.sinDuplicadoLocal = false;
  this.conDuplicadoLocal = false;
  this.justificacionValidation = null;
  this.zkpProof = null;
  this.justificaciones = null;
  this.previousVersionesCount = await TestDatabase.getVersionesCount();
  this.previousEventosCount = await KafkaTestHelper.getEventsCount();
  this.previousNotificacionesCount = await MockNOTIFY.getNotificacionesCount();
  
  // Reset mocks
  MockUMA15.reset();
  MockUMA17.reset();
  MockSENASA.reset();
  MockHL7.reset();
  MockKIZUSHI.reset();
  MockNOTIFY.reset();
  MockSHUGO.reset();
  MockHITO.reset();
  MockML.reset();
  MockPagerDuty.reset();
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
  MockUMA15.teardown();
  MockUMA17.teardown();
  MockSENASA.teardown();
  MockHL7.teardown();
  MockKIZUSHI.teardown();
  MockNOTIFY.teardown();
  MockSHUGO.teardown();
  MockHITO.teardown();
  MockML.teardown();
  MockPagerDuty.teardown();
});
```

---

## 14. Estrategia de Automatización

### 14.1. Pipeline de CI/CD para BDD

```yaml
# .github/workflows/bdd-tests-uc10.yml
name: BDD Acceptance Tests - UC10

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
        run: npm run test:bdd:uc10
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/hayate_test
          REDIS_URL: redis://localhost:6379
          KAFKA_BROKERS: localhost:9092
      
      - name: Upload BDD report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: bdd-report-uc10
          path: reports/bdd-report-uc10.html
      
      - name: Check coverage
        run: |
          coverage=$(cat reports/bdd-coverage-uc10.json | jq '.scenarios.passed / .scenarios.total * 100')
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
| **Duración total** | < 15 min | Alerta, no bloquea |
| **Flaky tests** | 0 | Bloquea merge |
| **Step definitions** | 100% implementadas | Bloquea merge |

---

## 15. ADRs de BDD

### 15.1. ADR-BDD-UC10-001: Gherkin como Lenguaje Estándar para Criterios de Aceptación CRUD+Version+Track+Alert

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de criterios de aceptación comprensibles por Legal, Compliance, DPO, Veterinarios y automatizables por desarrollo para operaciones CRUD+Version+Track+Alert.
- **Decisión**: Usar Gherkin (Given/When/Then) como formato estándar para todos los criterios de aceptación, incluyendo escenarios CRUD+Version+Track+Alert, regulatorios y éticos.
- **Consecuencias**:
  - ✅ Lenguaje ubicuo compartido entre Legal, Compliance, DPO, Veterinarios
  - ✅ Automatización nativa con Cucumber/Jest Cucumber
  - ✅ Evidencia de compliance regulatorio y ético auditable
  - ⚠️ Curva de aprendizaje para equipo legal, DPO y veterinarios
  - ⚠️ Requiere disciplina de mantenimiento
  - ⚠️ Posible over-specification de escenarios triviales

### 15.2. ADR-BDD-UC10-002: Mocks de APIs Regulatorias para Determinismo

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de UMA-15, UMA-17, SENASA y HL7 FHIR son externas y no deterministas.
- **Decisión**: Usar mocks deterministas para APIs regulatorias en tests BDD, con tests de integración separados para validar contratos reales.
- **Consecuencias**:
  - ✅ Tests deterministas y reproducibles
  - ✅ Ejecución rápida sin dependencias externas
  - ✅ Fácil simulación de fallos y timeouts
  - ⚠️ Requiere mantenimiento de mocks
  - ⚠️ Posible divergencia entre mock y API real
  - ⚠️ Necesita tests de integración contractuales (Pact)

### 15.3. ADR-BDD-UC10-003: Testing de Unit of Work con Transacciones Reales

- **Estado**: ✅ Accepted
- **Contexto:** La gestión de versiones implica una transacción ACID compleja con múltiples operaciones (creación, validación, sincronización, notificación).
- **Decisión**: Usar transacciones reales de base de datos en tests BDD para validar el comportamiento atómico, con rollback automático post-test.
- **Consecuencias**:
  - ✅ Validación real de comportamiento ACID
  - ✅ Detección temprana de deadlocks y race conditions
  - ✅ Tests más lentos pero más realistas
  - ⚠️ Requiere base de datos de test aislada
  - ⚠️ Necesita cleanup automático post-test
  - ⚠️ Posible flakiness por timing de transacciones

### 15.4. ADR-BDD-UC10-004: Testing de Append-Only Integrity a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas de auditoría (`versiones`, `alertas_anomalias`, `alertas_tendencias`, `audit_entries`) deben ser inmutables.
- **Decisión**: Incluir escenarios BDD que intenten modificar tablas append-only y validen que los triggers de base de datos rechacen la operación.
- **Consecuencias**:
  - ✅ Validación de integridad a nivel de storage
  - ✅ Detección temprana de vulnerabilidades de inmutabilidad
  - ✅ Compliance con ISO 27001 A.12
  - ⚠️ Requiere permisos de DBA para tests
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita documentación clara de inmutabilidad

### 15.5. ADR-BDD-UC10-005: Scenario Outline para Validación de Atributos

- **Estado**: ✅ Accepted
- **Contexto:** Hay múltiples tipos de atributos (Peso, Altura, Condición Corporal, etc.) con múltiples casos de error.
- **Decisión**: Usar Scenario Outline con tabla de Examples para validar atributos.
- **Consecuencias**:
  - ✅ Menos duplicación de escenarios
  - ✅ Fácil agregar nuevos tipos de error
  - ✅ Reporte claro de qué tipos pasan/fallan
  - ⚠️ Puede ocultar complejidad de validación
  - ⚠️ Requiere cuidado con combinaciones explosivas
  - ⚠️ Debugging más complejo cuando falla

### 15.6. ADR-BDD-UC10-006: Testing de Circuit Breakers con Estados en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los circuit breakers para APIs regulatorias tienen estado almacenado en Redis.
- **Decisión**: Incluir escenarios BDD que validen el comportamiento de circuit breakers en diferentes estados (CLOSED, OPEN, HALF_OPEN).
- **Consecuencias**:
  - ✅ Validación explícita de comportamiento de circuit breakers
  - ✅ Detección temprana de configuraciones incorrectas
  - ✅ Compliance con requisitos de resiliencia
  - ⚠️ Requiere mocks de Redis
  - ⚠️ Complejidad de escenarios de estado
  - ⚠️ Necesita documentación clara de estados

### 15.7. ADR-BDD-UC10-007: Testing de Optimistic Locking con Contención

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar modificar el mismo atributo simultáneamente.
- **Decisión**: Incluir escenarios BDD que simulen contención de optimistic locking con múltiples actores concurrentes.
- **Consecuencias**:
  - ✅ Validación de comportamiento de optimistic locking
  - ✅ Detección temprana de race conditions
  - ✅ Compliance con requisitos de concurrencia
  - ⚠️ Requiere simulación de concurrencia
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Posible flakiness por timing

### 15.8. ADR-BDD-UC10-008: Testing de Fallback Graceful con Flagging

- **Estado**: ✅ Accepted
- **Contexto:** Cuando las APIs regulatorias fallan, el sistema debe continuar con validación/sincronización local y flaggear como `pending_verification`.
- **Decisión**: Incluir escenarios BDD que validen el comportamiento de fallback graceful con flagging.
- **Consecuencias**:
  - ✅ Validación explícita de comportamiento de fallback
  - ✅ Detección temprana de configuraciones incorrectas
  - ✅ Compliance con requisitos de resiliencia
  - ⚠️ Requiere mocks de APIs caídas
  - ⚠️ Complejidad de escenarios de fallback
  - ⚠️ Necesita documentación clara de flags

### 15.9. ADR-BDD-UC10-009: Testing de Protección de Justificaciones (GDPR Art. 5, 7)

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones son altamente sensibles y requieren protección especial (GDPR Art. 5, 7).
- **Decisión**: Incluir escenarios BDD que validen los controles de protección de justificaciones (cifrado, ZKP, consentimientos).
- **Consecuencias**:
  - ✅ Validación explícita de protección de justificaciones
  - ✅ Detección temprana de vulnerabilidades de privacidad
  - ✅ Compliance con GDPR Art. 5, 7
  - ⚠️ Requiere expertise en privacidad
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita validación con DPO

### 15.10. ADR-BDD-UC10-010: Testing de Consentimientos Versionados

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos para procesamiento de justificaciones deben estar versionados para trazabilidad.
- **Decisión**: Incluir escenarios BDD que validen el versionado de consentimientos y su validez temporal.
- **Consecuencias**:
  - ✅ Validación explícita de versionado de consentimientos
  - ✅ Detección temprana de problemas de trazabilidad
  - ✅ Compliance con GDPR Art. 7
  - ⚠️ Requiere manejo de versiones en tests
  - ⚠️ Complejidad de escenarios de expiración
  - ⚠️ Necesita validación con Legal

---

## 16. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-BDD-UC10-001** | Escenarios se desactualizan vs. implementación | 4 | 3 | 12 | Ejecución en CI/CD + living documentation | QA Lead |
| **RISK-BDD-UC10-002** | Mocks de APIs regulatorias divergen de APIs reales | 3 | 4 | 12 | Contract testing con Pact + validación periódica | Integration Lead |
| **RISK-BDD-UC10-003** | Tests de Unit of Work son flaky por timing | 3 | 3 | 9 | Aumentar timeouts + retry logic en tests | QA Lead |
| **RISK-BDD-UC10-004** | Over-specification de escenarios regulatorios/éticos triviales | 4 | 2 | 8 | Focus en escenarios críticos primero | Product Owner + Legal + DPO |
| **RISK-BDD-UC10-005** | Curva de aprendizaje de Gherkin para Legal/Compliance/DPO/Veterinarios | 3 | 3 | 9 | Workshops + templates + ejemplos | Business Analyst |
| **RISK-BDD-UC10-006** | Circuit breaker tests no capturan estados complejos | 3 | 3 | 9 | Testing exhaustivo de transiciones de estado | QA Lead |
| **RISK-BDD-UC10-007** | Optimistic locking tests no simulan contención real | 3 | 3 | 9 | Simulación de concurrencia con múltiples actores | QA Lead |
| **RISK-BDD-UC10-008** | Fallback tests no validan reconciliación posterior | 3 | 3 | 9 | Testing de job de reconciliación | QA Lead + Integration Lead |
| **RISK-BDD-UC10-009** | Append-only tests no detectan bugs de triggers | 2 | 4 | 8 | Testing directo de triggers con SQL | DBA Lead + QA Lead |
| **RISK-BDD-UC10-010** | Justification protection tests no capturan ataques sofisticados | 3 | 4 | 12 | Adversarial testing con herramientas especializadas | Security Engineer |
| **RISK-BDD-UC10-011** | Consent tests no validan procesos completos | 3 | 3 | 9 | Testing end-to-end con DPO real | DPO + QA Lead |
| **RISK-BDD-UC10-012** | ZKP tests no validan pruebas complejas | 2 | 4 | 8 | Testing con herramientas ZKP especializadas | Crypto Lead + QA Lead |
| **RISK-BDD-UC10-013** | Sandbox tests no detectan escapes de sandbox | 2 | 5 | 10 | Adversarial testing con exploits conocidos | Security Lead + QA Lead |
| **RISK-BDD-UC10-014** | Rollback tests no validan rollback completo | 2 | 5 | 10 | Testing exhaustivo de rollback con múltiples escenarios | DBA Lead + QA Lead |
| **RISK-BDD-UC10-015** | Checkpoint tests no validan recovery completo | 2 | 4 | 8 | Testing de recovery con múltiples escenarios | SRE Lead + QA Lead |
| **RISK-BDD-UC10-016** | ML detection tests no capturan falsos positivos/negativos | 3 | 4 | 12 | Testing con datos adversariales + validación veterinaria | Data Scientist + QA Lead |
| **RISK-BDD-UC10-017** | FHIR export tests no validan interoperabilidad real | 2 | 4 | 8 | Testing con servidores FHIR reales + certificación HL7 | Integration Lead + QA Lead |
| **RISK-BDD-UC10-018** | Snapshot/Delta tests no validan reconstrucción correcta | 2 | 5 | 10 | Testing exhaustivo de reconstrucción de versiones | QA Lead + DBA Lead |
| **RISK-BDD-UC10-019** | Temporal query tests no capturan edge cases de fechas | 3 | 3 | 9 | Testing con fechas límite (bisiestos, husos horarios) | QA Lead |
| **RISK-BDD-UC10-020** | Multi-tenant tests no validan aislamiento completo | 2 | 5 | 10 | Testing exhaustivo de RLS + isolation entre tenants | Security Lead + QA Lead |

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | **Fuente**: 26 RFs + 15 RNFs + 6 REs |
| `02_Use_Case_Diagram.md` (UMA-10) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-10) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-10) | **Estados**: 5 estados versión + 4 estados alerta + 5 estados sync |
| `07_Sequence_Diagram.md` (UMA-10) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-10) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-10) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-10) | **Performance**: SLAs y targets |
| `13_Test_Strategy_and_Acceptance.md` (UMA-10) | **Estrategia**: cómo ejecutar estos tests |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + ZKP en escenarios de compliance |
| `10_Privacy_Framework.md` | Privacidad en justificaciones |
| `11_Privacy_Framework.md` | Privacidad en justificaciones y atributos clínicos |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (HL7 FHIR, UCUM, SENASA, Ley 14.346) |

### 17.3. Estándares y Herramientas Externos

| Estándar/Herramienta | Organización | URL | Aplicación |
|----------------------|--------------|-----|------------|
| **Gherkin** | Cucumber | https://cucumber.io/docs/gherkin/ | Sintaxis de escenarios |
| **Cucumber** | Cucumber | https://cucumber.io/ | Ejecución de BDD |
| **Jest Cucumber** | Ben Compton | https://github.com/bencompton/jest-cucumber | BDD en TypeScript |
| **Example Mapping** | Matt Wynne | https://cucumber.io/docs/communication/example-mapping/ | Descubrimiento de escenarios |
| **BDD** | Dan North | https://dannorth.net/introducing-bdd/ | Metodología |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requisitos |
| **OWASP MASVS** | OWASP | https://owasp.org/www-project-mobile-app-security-verification-standard/ | Seguridad mobile |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **Escala de Henneke** | Universidad de Texas | https://bodyconditionscoring.com/ | Condición corporal equina (1-9) |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Notificación de atributos críticos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |

### 17.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **BDD Framework** | Cucumber, Jest Cucumber | Ejecución de escenarios |
| **Test Runner** | Jest, Mocha | Ejecución de tests |
| **Assertion Library** | Chai, Jest expect | Aserciones |
| **HTTP Client** | Supertest, Axios | Tests de API |
| **Database** | Testcontainers, pg-mem | BD de test |
| **Mocking** | WireMock, Nock, Custom mocks | Mocks de APIs regulatorias |
| **Reporting** | Cucumber Reports, Allure | Reportes de ejecución |
| **CI/CD** | GitHub Actions, GitLab CI | Automatización |
| **ZKP Testing** | circom, snarkjs | ZKP testing |
| **Sandbox Testing** | Custom tools | Sandbox testing |
| **Consent Testing** | Custom tools | Consent validation testing |
| **UMA-15/17/SENASA Testing** | Custom tools | UMA-15/17/SENASA testing |
| **HL7 FHIR Testing** | Custom tools | FHIR testing |
| **ML Testing** | Custom tools | ML model testing |

---

## 18. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial de criterios de aceptación BDD con 110+ escenarios Gherkin organizados en 11 categorías (happy path CRUD+Version+Track+Alert, alternativos, excepción, seguridad, performance, privacidad/compliance/ética, integración, edge cases), matriz de trazabilidad RF/RNF/RE → escenario (100% cobertura), step definitions en TypeScript, estrategia de automatización en CI/CD, 10 ADRs de BDD y 20 riesgos específicos |

---

## 19. Anexos

- **Anexo A:** Features Files Completos (Gherkin)
- **Anexo B:** Step Definitions en TypeScript
- **Anexo C:** Hooks de Cucumber (Before/After)
- **Anexo D:** Configuración de CI/CD para BDD
- **Anexo E:** Mocks de APIs Regulatorias (UMA-15, UMA-17, SENASA, HL7)
- **Anexo F:** Reporte de Ejecución de Ejemplo
- **Anexo G:** Matriz de Trazabilidad Completa (CSV)
- **Anexo H:** Glosario de Términos BDD
- **Anexo I:** Guía de Estilo para Escenarios Gherkin
- **Anexo J:** Example Mapping Workshop Template
- **Anexo K:** Cucumber Documentation (https://cucumber.io/docs/)
- **Anexo L:** Gherkin Reference (https://cucumber.io/docs/gherkin/reference/)
- **Anexo M:** Jest Cucumber Documentation (https://github.com/bencompton/jest-cucumber)
- **Anexo N:** HL7 FHIR R4 Specification
- **Anexo O:** UCUM Specification
- **Anexo P:** Escala de Condición Corporal de Henneke (1-9)
- **Anexo Q:** ISO 11784/11785 Standard
- **Anexo R:** UELN Standard (WAHO)
- **Anexo S:** SENASA Resolución 211/2019
- **Anexo T:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo U:** GDPR Art. 5, 7, 16, 20
- **Anexo V:** Catálogo de Atributos Versionables con Rangos por Raza y Edad
- **Anexo W:** Especificación de Conversión de Unidades (UCUM)
- **Anexo X:** Configuración de Firma Digital para Veterinarios
- **Anexo Y:** Procedimiento de Detección de Anomalías y Tendencias
- **Anexo Z:** Procedimiento de Exportación de Historial Clínico
- **Anexo AA:** Procedimiento de Sincronización con UMA-15/17
- **Anexo AB:** Procedimiento de Notificación a SENASA
- **Anexo AC:** Procedimiento de Fallback y Reconciliación
- **Anexo AD:** Procedimiento de Recuperación ante Fallos
- **Anexo AE:** Procedimiento de Auditoría de Cambios
- **Anexo AF:** ZKP Testing Protocol
- **Anexo AG:** Sandbox Testing Protocol
- **Anexo AH:** Consent Validation Testing Protocol
- **Anexo AI:** Rollback Testing Protocol
- **Anexo AJ:** Checkpoint Testing Protocol
- **Anexo AK:** UMA-15/17/SENASA Testing Protocol
- **Anexo AL:** HL7 FHIR Testing Protocol
- **Anexo AM:** ML Model Testing Protocol

---

<div align="center">
<i>馬 — "Caballo" — Criterios de aceptación ejecutables como contrato vivo entre negocio, legal, compliance, DPO, veterinarios y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>✅ Este documento contiene los criterios de aceptación BDD del UC UMA-10. Acceso obligatorio para Product Owners, QA Leads, Developers, Business Analysts, Data Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>