# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-05: Detectar y Resolver Duplicados

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-05 — Detectar y Resolver Duplicados  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, ML Security Engineers, Ethics Board, Legal Counsel, Compliance Officers, DPOs y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP API Security Top 10, OWASP ML Security Top 10, NIST SP 800-30, NIST AI RMF, ISO 27005, IEEE 7010 (Well-being Metrics for AI), GDPR Art. 22, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, FEI Regulations, Ley 14.346  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías de Análisis de Amenazas](#2-metodologías-de-análisis-de-amenazas)
- [3. Superficie de Ataque y Límites de Confianza](#3-superficie-de-ataque-y-límites-de-confianza)
- [4. Análisis de Amenazas STRIDE](#4-análisis-de-amenazas-stride)
- [5. Análisis de Amenazas ML-Specific (OWASP ML Security Top 10)](#5-análisis-de-amenazas-ml-specific-owasp-ml-security-top-10)
- [6. Análisis de Privacidad LINDDUN](#6-análisis-de-privacidad-linddun)
- [7. Matriz de Riesgos DREAD](#7-matriz-de-riesgos-dread)
- [8. Controles de Seguridad y Mitigaciones](#8-controles-de-seguridad-y-mitigaciones)
- [9. Seguridad del ML Lifecycle](#9-seguridad-del-ml-lifecycle)
- [10. Seguridad del Feedback Loop](#10-seguridad-del-feedback-loop)
- [11. Seguridad del Ethics Oversight](#11-seguridad-del-ethics-oversight)
- [12. Seguridad en Integraciones Regulatorias](#12-seguridad-en-integraciones-regulatorias)
- [13. Estrategia de Pruebas de Penetración (Pentesting)](#13-estrategia-de-pruebas-de-penetración-pentesting)
- [14. Gestión de Incidentes y Respuesta](#14-gestión-de-incidentes-y-respuesta)
- [15. ADRs de Seguridad](#15-adrs-de-seguridad)
- [16. Riesgos Residuales Específicos](#16-riesgos-residuales-específicos)
- [17. Referencias Cruzadas](#17-referencias-cruzadas)
- [18. Historial de Cambios](#18-historial-de-cambios)
- [19. Anexos](#19-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Security Threats** presenta el análisis exhaustivo de amenazas para el caso de uso **UMA-05: Detectar y Resolver Duplicados**. A diferencia de los UCs anteriores (UMA-01/02/03/04), UC05 implica una **operación de detección y resolución continua** sobre identificadores existentes, con particularidades críticas desde el punto de vista de seguridad, ML security y ética:

- **Detección en dos niveles** (exacto/probable) con ML Model como componente crítico
- **Revisión humana obligatoria** (GDPR Art. 22 compliance) con KYC validado
- **Merge atómico** de identidades con preservación de historial
- **Desambiguación** con feedback al ML Model (ataque vector: feedback poisoning)
- **Thresholds configurables** con ajuste automático (ataque vector: threshold manipulation)
- **Circuit breakers** para ML Model y GPU Cluster (ataque vector: circuit breaker manipulation)
- **Fallback graceful** a reglas heurísticas cuando ML falla
- **Supervisión ética** por Ethics Board (ataque vector: ethics approval bypass)
- **Integración bidireccional** con UMA-01, 02, 03, 04
- **Audit trail inmutable** con firmas PQC + LTV
- **6 estados de verificación** del identificador a lo largo de su ciclo de vida
- **7 estados del ML Model** (Entrenando → Obsoleto)
- **ML poisoning** como amenaza específica
- **Adversarial examples** como amenaza específica
- **Model inversion/extraction** como amenazas específicas

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos del ML lifecycle y detección/resolución de duplicados
2. **Evaluar riesgos** de integridad del audit trail, ML Model, feedback loop y supervisión ética
3. **Definir controles técnicos** para APIs regulatorias, circuit breakers, y append-only enforcement
4. **Garantizar compliance** con ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations, GDPR Art. 22, IEEE 7010, NIST AI RMF, Ley 14.346
5. **Servir como input** para el Threat Model global y equipos de Legal/Compliance/Ethics
6. **Documentar estrategias** de fallback graceful y reconciliación
7. **Proteger ML artifacts** contra poisoning, inversion y extraction
8. **Proteger feedback loop** contra manipulación por revisores maliciosos
9. **Proteger supervisión ética** contra bypass de aprobaciones

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque ML** (inference, training, feedback, thresholds, circuit breakers)
- ✅ **Límites de confianza transaccionales** (Unit of Work, ACID boundaries, optimistic locking)
- ✅ **Análisis STRIDE** completo (35 amenazas específicas de UC05)
- ✅ **Análisis OWASP ML Security Top 10** (10 amenazas específicas de ML)
- ✅ **Análisis LINDDUN** para privacidad de identificadores y features ML
- ✅ **Matriz DREAD** para priorización de riesgos
- ✅ **Controles de mitigación** (mTLS, Append-Only triggers, Optimistic Locking, Circuit Breakers, ZKP, PQC)
- ✅ **Estrategia de Pentesting** (OWASP API Security Top 10 + OWASP ML Security Top 10)
- ✅ **Playbooks de incidentes** regulatorios, legales, éticos y de ML
- ✅ **10 ADRs de seguridad** y **12 riesgos residuales**

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad e Integridad CRUD + ML)

| Amenaza | Descripción | Ejemplo en UC05 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de APIs regulatorias, ML Model o Job Scheduler | Atacante intercepta y falsifica respuesta de ML inference o respuesta de SENASA. |
| **T**ampering | Alteración del audit trail, ML Model artifacts, feedback loop o thresholds | Modificar `audit_entries` para ocultar una decisión, o alterar `ml_models.hash_integridad`. |
| **R**epudiation | Negación de una detección, revisión, merge o desambiguación | El revisor niega haber desambiguado un duplicado; el ML Engineer niega haber ajustado thresholds. |
| **I**nformation Disclosure | Fuga del valor de identificadores, features ML o justificaciones | Revelar públicamente el microchip completo en el perfil público, o filtrar features ML cifradas. |
| **D**enial of Service (DoS) | Bloqueo del CRUD o re-verificación periódica | Flood de requests para agotar locks de optimistic locking, o saturar GPU Cluster. |
| **E**levation of Privilege | Bypass de validaciones de revisión humana o ética | Forzar la aprobación de un ML Model sin Ethics Board oversight. |

### 2.2. OWASP ML Security Top 10 (Amenazas Específicas de ML)

| # | Amenaza ML | Descripción | Ejemplo en UC05 |
|---|-----------|-------------|-----------------|
| **ML01** | **Model Poisoning** | Inyección de datos maliciosos en el training dataset | Revisor malicioso envía feedback incorrecto para degradar accuracy del ML Model. |
| **ML02** | **Adversarial Examples** | Inputs manipulados para evadir detección | Microchip con features ligeramente modificadas para reducir score de similitud. |
| **ML03** | **Model Inversion** | Reconstruir training data desde el modelo | Atacante reconstruye features ML de equinos desde el modelo publicado. |
| **ML04** | **Model Extraction** | Robar el modelo ML completo | Atacante replica ML Model haciendo queries sistemáticas. |
| **ML05** | **Membership Inference** | Determinar si un equino fue usado en training | Atacante determina si un equino específico fue usado para entrenar el modelo. |
| **ML06** | **Feedback Loop Manipulation** | Manipular el feedback para degradar el modelo | Múltiples revisores coordinados envían feedback sesgado. |
| **ML07** | **Threshold Manipulation** | Alterar thresholds para bloquear/desbloquear detecciones | ML Engineer malicioso ajusta thresholds para permitir duplicados. |
| **ML08** | **Circuit Breaker Manipulation** | Forzar estado del circuit breaker | Atacante fuerza circuit breaker a OPEN para desactivar ML. |
| **ML09** | **Ethics Approval Bypass** | Saltar la aprobación del Ethics Board | ML Engineer despliega modelo sin aprobación ética. |
| **ML10** | **Audit Trail Tampering** | Modificar el audit trail de decisiones ML | Atacante con acceso a BD modifica audit_entries. |

### 2.3. LINDDUN (Privacidad de Identificadores y Features ML)

| Amenaza | Descripción | Ejemplo en UC05 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de identificadores entre equinos | Cruzar features ML para identificar el mismo equino en diferentes santuarios. |
| **I**dentifiability | Identificación del actor que desambiguó | Revelar el DID del revisor que ejecutó una desambiguación sensible. |
| **N**on-repudiation | Imposibilidad de negar (Privacidad) | Obligar al propietario a revelar su identidad para revisar un duplicado. |
| **D**etectability | Detección de patrones de revisión | Monitorizar la cola de revisión para inferir operativos de salud masivos. |
| **D**isclosure | Revelación de justificaciones de revisión | Exponer el texto completo de justificaciones de desambiguación. |
| **U**nawareness | Falta de conciencia | El propietario no sabe que su equino fue usado en feedback de ML. |
| **N**on-compliance | Incumplimiento de retención del audit trail | Eliminar entradas del `audit_entries` violando append-only. |

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```plantuml
@startuml UC05_Trust_Boundaries
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Limites de Confianza y Superficie de Ataque - UC05

rectangle "🖥️ Zona de Cliente (No Confiable)" as Client {
    actor "Actor Malicioso\n(Revisor/Coordinador/ML Engineer)" as Attacker
    rectangle "WebForm / MobileApp" as App
}

rectangle "🛡️ Zona Semi-Confiable (API Gateway / DMZ)" as DMZ {
    rectangle "API Gateway\n(WAF, Rate Limiting)" as Gateway
}

rectangle "🔒 Zona Confiable (Red Interna / VPC)" as Internal {
    rectangle "UMA Engine\n(Detection + Resolution)" as UMA
    rectangle "ML Services\n(Inference + Training)" as ML
    rectangle "Ethics Oversight\n(Audit + Approval)" as Ethics
    rectangle "PostgreSQL\n(ACID, Append-Only, Optimistic Locking)" as DB
    rectangle "Redis\n(Cache, Circuit Breakers, Locks)" as Redis
    rectangle "Job Scheduler\n(Reasignación + Thresholds)" as Scheduler
}

rectangle "🌐 Zona de Integraciones Regulatorias (Extranet/Internet)" as External {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "FEI API" as FEI
}

rectangle "🤖 Zona ML Externa (GPU/Model Registry)" as MLExternal {
    rectangle "ML Model Service" as MLService
    rectangle "GPU Cluster" as GPU
    rectangle "Model Registry" as Registry
}

rectangle "⚖️ Zona Ética Externa" as EthicsExternal {
    rectangle "Ethics Board API" as EthicsAPI
}

' Trust Boundaries
Client ..> DMZ : "🚧 1: TLS 1.3 + JWT"
DMZ ..> Internal : "🚧 2: mTLS + Internal Auth"
Internal ..> External : "🚧 3: mTLS + Payload Signing"
Internal ..> MLExternal : "🚧 4: mTLS + Hash Verification"
Internal ..> EthicsExternal : "🚧 5: mTLS + Approval Tokens"

Attacker --> App : "1. ML Poisoning\n2. Feedback Manipulation\n3. Threshold Tampering\n4. Circuit Breaker Manipulation\n5. Ethics Approval Bypass\n6. Audit Trail Tampering"
App --> Gateway : "HTTPS Request"
Gateway --> UMA : "Validated Command"
UMA --> DB : "SQL (Unit of Work + Optimistic Locking)"
UMA --> Redis : "Circuit Breaker State\nOptimistic Lock Check\nDistributed Locks"
UMA --> Scheduler : "Schedule reassignment/threshold adjustment"

ML --> MLService : "6. Model Extraction\n7. Adversarial Examples"
ML --> GPU : "8. GPU Cluster DoS"
ML --> Registry : "9. Model Poisoning"
Ethics --> EthicsAPI : "10. Ethics Approval Bypass"

UMA --> SENASA : "3. API Spoofing\n4. Replay Attack"
UMA --> StudBook : "3. API Spoofing"
UMA --> FEI : "3. API Spoofing"

note right of External
  **Controles Regulatorios:**
  - mTLS obligatorio
  - Firma de payloads
  - Nonce para Replay
  - Circuit Breakers
  - Fallback graceful
end note

note right of MLExternal
  **Controles ML:**
  - Hash verification
  - Model signature
  - Adversarial testing
  - Differential privacy
end note

note right of EthicsExternal
  **Controles Éticos:**
  - Approval tokens
  - Multi-signature
  - Audit trail
  - Transparency reports
end note

note right of DB
  **Integridad CRUD + ML:**
  - Append-only triggers
  - Optimistic locking
  - State transition validation
  - Soft delete (no hard delete)
end note

@enduml

```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **Tabla `audit_entries`** | Integridad | 🔴 Crítica | Pérdida de audit trail legal/ético, incumplimiento ISO 27001/SOC 2/IEEE 7010. |
| **ML Model artifacts** | ML | 🔴 Crítica | Model poisoning, model extraction, pérdida de accuracy/fairness. |
| **Features ML (tabla `features_ml`)** | Privacidad | 🔴 Crítica | Fuga de PII de equinos, violación de GDPR Art. 25. |
| **Training Dataset** | ML | 🔴 Crítica | Model poisoning, pérdida de integridad del ML Model. |
| **Feedback de revisores** | ML | 🟠 Alta | Feedback loop manipulation, degradación de accuracy. |
| **Thresholds configurables** | Integridad | 🟠 Alta | Threshold manipulation, bloqueos/desbloqueos indebidos. |
| **Circuit Breaker State** | Resiliencia | 🟠 Alta | Cascading failures, degradación de servicio. |
| **Ethics Board approvals** | Ética | 🔴 Crítica | Ethics approval bypass, despliegue de modelos no éticos. |
| **Justificaciones de revisión** | Privacidad | 🔴 Crítica | Revelación de motivos sensibles, incumplimiento GDPR. |
| **Credenciales APIs Regulatorias** | Acceso | 🔴 Crítica | Falsificación de validaciones de microchip/UELN/FEI. |
| **Claves de Firma PQC (KIZUSHI)** | Criptografía | 🔴 Crítica | Falsificación de eventos CRUD, invalidez legal. |
| **ML Metrics** | ML | 🟠 Alta | Manipulación de métricas, ocultamiento de degradación. |
| **Distributed Locks** | Concurrencia | 🟠 Alta | Ejecución duplicada de jobs, race conditions. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC05

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-----------|---------|---------------------|------------------|---------|------|-------|--------|
| **T-UC05-001** | **Spoofing** | Suplantación de respuesta de ML Model Service | MLInferenceService | DNS Spoofing / MitM en API ML | Alto | Baja | **8.5** | Mitigado |
| **T-UC05-002** | **Spoofing** | Suplantación de respuesta de SENASA/Stud Book/FEI | FeatureExtractor | DNS Spoofing / MitM en API externa | Alto | Baja | **8.5** | Mitigado |
| **T-UC05-003** | **Tampering** | Modificación de `audit_entries` (borrar decisión) | PostgreSQL | Acceso directo a BD o inyección SQL | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC05-004** | **Tampering** | Alteración del campo `version` para bypass de optimistic locking | DeteccionDuplicado Entity | Inyección en el proceso de versionado | Alto | Baja | **8.0** | Mitigado |
| **T-UC05-005** | **Tampering** | Modificación de `ml_models.hash_integridad` | MLModel Entity | Acceso a BD o manipulación de artifact | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC05-006** | **Tampering** | Alteración de la justificación de revisión | RevisionManual Entity | Manipulación de payload antes de persistencia | Medio | Baja | **7.0** | Mitigado |
| **T-UC05-007** | **Tampering** | Modificación de features ML en reposo | Features ML Entity | Acceso a BD o storage | Alto | Baja | **8.5** | Mitigado |
| **T-UC05-008** | **Tampering** | Alteración del estado de circuit breaker en Redis | CircuitBreakerML | Acceso no autorizado a Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC05-009** | **Tampering** | Modificación de thresholds sin aprobación | ThresholdManager | Inyección en API de configuración | Alto | Media | **8.5** | Mitigado |
| **T-UC05-010** | **Repudiation** | Negación de la decisión de revisión por parte del revisor | RevisionManual | Falta de firma PQC en la decisión | Medio | Media | **7.0** | Mitigado |
| **T-UC05-011** | **Repudiation** | Negación de la aprobación del Ethics Board | EthicsAuditor | Falta de multi-signature en approval | Alto | Baja | **8.0** | Mitigado |
| **T-UC05-012** | **Info Disclosure** | Fuga del valor completo del microchip en perfil público | OMOTE / Publication Firewall | Query no autorizada a vista pública | Alto | Media | **8.0** | Mitigado |
| **T-UC05-013** | **Info Disclosure** | Fuga de features ML cifradas | Features ML Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC05-014** | **Info Disclosure** | Revelación de justificaciones de revisión en logs | UMA Engine | Logs no sanitizados en errores de API | Alto | Media | **8.0** | Mitigado |
| **T-UC05-015** | **Info Disclosure** | Fuga de ML Model artifacts | Model Registry | Acceso no autorizado al registry | Alto | Media | **8.0** | Mitigado |
| **T-UC05-016** | **DoS** | Agotamiento de GPU Cluster | GPU Client | Flood de requests de inference | Alto | Media | **7.5** | Mitigado |
| **T-UC05-017** | **DoS** | Agotamiento de locks de BD por requests concurrentes | PostgreSQL | Flood de requests al mismo `deteccion_id` | Medio | Media | **7.5** | Mitigado |
| **T-UC05-018** | **DoS** | Saturación de cola de revisión | RevisionQueueManager | Flood de detecciones probables | Medio | Baja | **6.0** | Mitigado |
| **T-UC05-019** | **Elevation of Privilege** | Bypass de validación de KYC para revisores | KYCValidator | Manipulación de payload o cache poisoning | Crítico | Baja | **9.0** | Mitigado |
| **T-UC05-020** | **Elevation of Privilege** | Forzar merge sin validación de consistencia | MergeCoordinator | Manipulación de payload o bypass de triggers | Crítico | Baja | **9.0** | Mitigado |
| **T-UC05-021** | **Elevation of Privilege** | Desactivar ML Model sin aprobación del Ethics Board | MLTrainingService | Bypass de validación de approval | Crítico | Baja | **9.0** | Mitigado |
| **T-UC05-022** | **Elevation of Privilege** | Forzar transición de estado inválida en ML Model | EstadoMLModel | Manipulación de parámetros en API | Alto | Baja | **8.5** | Mitigado |
| **T-UC05-023** | **Elevation of Privilege** | Cancelar alertas de re-verificación de otro tenant | AlertCanceller | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **T-UC05-024** | **Elevation of Privilege** | Inyección de mass assignment en `ResolverDuplicadoCommand` | API Endpoint | Envío de campos no permitidos (ej: `estado: Resuelto`) | Alto | Media | **8.5** | Mitigado |
| **T-UC05-025** | **Spoofing** | Suplantación de identidad del revisor | RevisionCoordinator | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC05-026** | **Spoofing** | Suplantación de identidad del ML Engineer | MLTrainingService | Robo de credenciales de ML Engineer | Alto | Media | **8.0** | Mitigado |
| **T-UC05-027** | **Spoofing** | Suplantación de identidad del Ethics Board | EthicsAuditor | Robo de credenciales de Ethics Board | Crítico | Muy Baja | **9.0** | Mitigado |
| **T-UC05-028** | **Tampering** | Modificación de feedback de revisores | FeedbackProcessor | Manipulación de payload antes de procesamiento | Alto | Media | **8.0** | Mitigado |
| **T-UC05-029** | **Tampering** | Alteración de ML Metrics | MLMetricsMonitor | Acceso no autorizado a métricas | Alto | Baja | **8.0** | Mitigado |
| **T-UC05-030** | **Tampering** | Modificación de metadatos de LTV Archive en S3 | S3 WORM | Compromiso de credenciales de AWS | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC05-031** | **Info Disclosure** | Fuga de datos en respuesta de error (stack trace) | API Gateway | Configuración incorrecta de manejo de errores | Medio | Alta | **7.5** | Mitigado |
| **T-UC05-032** | **Elevation of Privilege** | Acceso a funciones de gestión sin rol adecuado | AuthorizationValidator | Fallo en evaluación de políticas OPA | Alto | Media | **8.0** | Mitigado |
| **T-UC05-033** | **Repudiation** | Negación de la notificación regulatoria a SENASA | StakeholderNotifier | Falta de acks de SENASA/Stud Book/FEI | Bajo | Media | **5.0** | Mitigado |
| **T-UC05-034** | **DoS** | Rate limiting bypass en endpoints CRUD | API Gateway | Distribución de requests desde múltiples IPs | Medio | Media | **7.0** | Mitigado |
| **T-UC05-035** | **Info Disclosure** | Fuga de datos de cache Redis | Redis Cache | Acceso no autorizado a instancia Redis | Alto | Baja | **8.0** | Mitigado |

---

## 5. Análisis de Amenazas ML-Specific (OWASP ML Security Top 10)

### 5.1. Catálogo de Amenazas ML-Specific para UC05

| ID | Categoría OWASP ML | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-------------------|---------|---------------------|------------------|---------|------|-------|--------|
| **ML-UC05-001** | **ML01: Model Poisoning** | Inyección de datos maliciosos en training dataset | MLTrainingService | Revisor malicioso envía feedback incorrecto | Crítico | Media | **9.0** | Mitigado |
| **ML-UC05-002** | **ML02: Adversarial Examples** | Inputs manipulados para evadir detección | FeatureExtractor | Microchip con features ligeramente modificadas | Alto | Media | **8.0** | Mitigado |
| **ML-UC05-003** | **ML03: Model Inversion** | Reconstruir training data desde el modelo | MLModelService | Queries sistemáticas al modelo | Alto | Baja | **7.5** | Mitigado |
| **ML-UC05-004** | **ML04: Model Extraction** | Robar el modelo ML completo | MLModelService | Replicar modelo haciendo queries | Crítico | Baja | **8.5** | Mitigado |
| **ML-UC05-005** | **ML05: Membership Inference** | Determinar si un equino fue usado en training | MLModelService | Análisis de outputs del modelo | Medio | Baja | **6.5** | Mitigado |
| **ML-UC05-006** | **ML06: Feedback Loop Manipulation** | Manipular el feedback para degradar el modelo | FeedbackProcessor | Múltiples revisores coordinados envían feedback sesgado | Crítico | Media | **9.0** | Mitigado |
| **ML-UC05-007** | **ML07: Threshold Manipulation** | Alterar thresholds para bloquear/desbloquear detecciones | ThresholdManager | ML Engineer malicioso ajusta thresholds | Alto | Media | **8.5** | Mitigado |
| **ML-UC05-008** | **ML08: Circuit Breaker Manipulation** | Forzar estado del circuit breaker | CircuitBreakerML | Atacante fuerza circuit breaker a OPEN | Alto | Baja | **7.5** | Mitigado |
| **ML-UC05-009** | **ML09: Ethics Approval Bypass** | Saltar la aprobación del Ethics Board | EthicsAuditor | ML Engineer despliega modelo sin aprobación | Crítico | Muy Baja | **9.5** | Mitigado |
| **ML-UC05-010** | **ML10: Audit Trail Tampering** | Modificar el audit trail de decisiones ML | AuditTrailManager | Atacante con acceso a BD modifica audit_entries | Crítico | Muy Baja | **9.5** | Mitigado |

### 5.2. Controles Específicos para Amenazas ML

| Amenaza ML | Control de Mitigación | Implementación |
|------------|----------------------|----------------|
| **ML01: Model Poisoning** | Validación de feedback + detección de anomalías | FeedbackProcessor con validación de consistencia |
| **ML02: Adversarial Examples** | Adversarial training + input validation | FeatureExtractor con detección de outliers |
| **ML03: Model Inversion** | Differential privacy + output sanitization | MLModelService con noise injection |
| **ML04: Model Extraction** | Rate limiting + output obfuscation | MLModelService con query throttling |
| **ML05: Membership Inference** | Differential privacy + training data protection | MLTrainingService con DP-SGD |
| **ML06: Feedback Loop Manipulation** | Multi-reviewer validation + anomaly detection | FeedbackProcessor con consensus mechanism |
| **ML07: Threshold Manipulation** | Multi-signature approval + audit trail | ThresholdManager con Ethics Board approval |
| **ML08: Circuit Breaker Manipulation** | Redis access control + state verification | CircuitBreakerML con signed state |
| **ML09: Ethics Approval Bypass** | Multi-signature approval + audit trail | EthicsAuditor con approval tokens |
| **ML10: Audit Trail Tampering** | Append-only triggers + PQC signatures | AuditTrailManager con WORM storage |

---

## 6. Análisis de Privacidad LINDDUN

### 6.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC05-001** | **Linkability** | Vinculación del identificador con el historial completo de cambios | `audit_entries`, `detecciones_duplicados` | Separación de contextos, acceso restringido a tabla `audit_entries`. |
| **P-UC05-002** | **Identifiability** | Identificación del actor que desambiguó un identificador crítico | Actor DID en `audit_entries` | Uso de ZKP para justificaciones sensibles, nunca almacenar DID del actor en texto plano en logs. |
| **P-UC05-003** | **Detectability** | Detección de patrones de revisión para inferir operativos de salud | Timestamps de revisión, Tenant ID | Minimización de logs, randomización de tiempos de notificación. |
| **P-UC05-004** | **Disclosure** | Revelación del valor completo del microchip en el perfil público | Microchip en `detecciones_public_profile` | Publication Firewall con masking (mostrar solo primeros 3 y últimos 3 dígitos). |
| **P-UC05-005** | **Unawareness** | Actualización de identificador sin consentimiento explícito del propietario | Consentimiento, PII del propietario | Validación de propiedad vía HITO antes de permitir la actualización. |
| **P-UC05-006** | **Non-compliance** | Eliminación o modificación del audit trail (violación de append-only) | `audit_entries` | Triggers append-only en BD, WORM storage en KIZUSHI. |
| **P-UC05-007** | **Linkability** | Vinculación de features ML con equinos específicos | `features_ml` | ZKP para features ML, encryption at rest. |
| **P-UC05-008** | **Disclosure** | Revelación de justificación de revisión en respuesta de error | `justificacion` en `revisiones_manuales` | Sanitización de respuestas de error, nunca incluir justificación completa. |
| **P-UC05-009** | **Identifiability** | Identificación del ML Engineer que ajustó thresholds | `thresholds.actualizado_por` | Uso de DID pseudónimo, nunca almacenar DID real en logs. |
| **P-UC05-010** | **Disclosure** | Revelación de feedback de revisores en logs | `feedback_revisores.comentarios` | Sanitización de logs, PII masking. |

---

## 7. Matriz de Riesgos DREAD

### 7.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (ExExploitabilidad) | A (Usuarioss) | D (Descubrimiento) | **Score** | **Prioridad** |
|------------|----------|----------------------|----------------------|---------------|--------------------|-----------|---------------|
| **T-UC05-003 (Audit Trail Tampering)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por BD) |
| **T-UC05-019 (KYC Bypass)** | 10 | 4 | 5 | 1 | 4 | **7.6** | 🟠 Alta |
| **T-UC05-001 (ML Spoofing)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |
| **T-UC05-012 (Microchip Leak)** | 8 | 6 | 5 | 10 | 6 | **7.0** | 🟠 Alta |
| **ML-UC05-001 (Model Poisoning)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC05-024 (Mass Assignment)** | 8 | 8 | 7 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC05-023 (Cross-Tenant Alert Cancel)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC05-022 (Invalid State Transition)** | 9 | 6 | 6 | 10 | 6 | **7.4** | 🟠 Alta |
| **ML-UC05-009 (Ethics Approval Bypass)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por multi-signature) |
| **ML-UC05-006 (Feedback Manipulation)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |

### 7.2. Mapa de Calor de Riesgos

```plantuml
@startuml UC05_Risk_Heatmap
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Calor de Riesgos (DREAD Score) — UC05 (疾風)

rectangle "🔴 Crítico (8.0 - 10.0)" as Critical {
    rectangle "T-UC05-024: Mass Assignment (8.2)" as T24
    rectangle "T-UC05-003: Audit Trail Tampering (9.5 Impact)" as T3
    rectangle "T-UC05-005: ML Model Hash Tampering (9.5 Impact)" as T5
    rectangle "T-UC05-030: LTV Archive Tampering (9.5 Impact)" as T30
    rectangle "ML-UC05-009: Ethics Approval Bypass (9.5 Impact)" as ML9
}

rectangle "🟠 Alto (7.0 - 7.9)" as High {
    rectangle "T-UC05-019: KYC Bypass (7.6)" as T19
    rectangle "T-UC05-022: Invalid State Transition (7.4)" as T22
    rectangle "T-UC05-001: ML Spoofing (7.0)" as T1
    rectangle "T-UC05-012: Microchip Leak (7.0)" as T12
    rectangle "ML-UC05-001: Model Poisoning (7.0)" as ML1
    rectangle "ML-UC05-006: Feedback Manipulation (7.0)" as ML6
    rectangle "T-UC05-023: Cross-Tenant Alert Cancel (6.8)" as T23
}

rectangle "🟡 Medio (5.0 - 6.9)" as Medium {
    rectangle "T-UC05-017: DB Lock Exhaustion (7.5)" as T17
    rectangle "T-UC05-006: Justification Tampering (7.0)" as T6
    rectangle "T-UC05-031: Stack Trace Leak (7.5)" as T31
    rectangle "T-UC05-004: Version Tampering (5.8)" as T4
    rectangle "ML-UC05-003: Model Inversion (7.5)" as ML3
    rectangle "ML-UC05-004: Model Extraction (8.5 Impact)" as ML4
    rectangle "ML-UC05-008: Circuit Breaker Manipulation (7.5)" as ML8
}

rectangle "🟢 Bajo (1.0 - 4.9)" as Low {
    rectangle "ML-UC05-005: Membership Inference (6.5)" as ML5
    rectangle "T-UC05-033: SENASA Repudiation (5.0)" as T33
}

@enduml
```

---

## 8. Controles de Seguridad y Mitigaciones

### 8.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **API Gateway** | Strict Input Validation (Mass Assignment) | T-UC05-024 | DTOs inmutables, `@JsonIgnore` en campos sensibles |
| **API Gateway** | Rate Limiting por Tenant y Endpoint | T-UC05-017, T-UC05-034 | Token bucket algorithm, Redis |
| **Aplicación (UMA)** | Optimistic Locking (`version` field) | T-UC05-004, Race Conditions | Check `version` en UPDATE, rollback si mismatch |
| **Aplicación (UMA)** | State Machine Validation | T-UC05-022 | `EstadoRevision.esTransicionValida()` antes de actualizar |
| **Aplicación (UMA)** | Unit of Work Pattern | T-UC05-003, T-UC05-018 | Transacción ACID, rollback atómico |
| **Aplicación (ML)** | Hash Verification de ML Models | ML-UC05-004, T-UC05-005 | SHA-512 hash en cada carga |
| **Aplicación (ML)** | Adversarial Testing | ML-UC05-002 | Input validation + outlier detection |
| **Aplicación (ML)** | Differential Privacy | ML-UC05-003, ML-UC05-005 | DP-SGD en training, noise injection en inference |
| **Aplicación (Ethics)** | Multi-Signature Approval | ML-UC05-009 | Mínimo 2 miembros del Ethics Board |
| **Base de Datos** | Append-Only Triggers | T-UC05-003, ML-UC05-010 | Triggers `prevent_update/delete` en `audit_entries` |
| **Base de Datos** | Row Level Security (RLS) | T-UC05-023, BOLA | `tenant_id = current_setting('app.current_tenant_id')` |
| **Base de Datos** | State Transition Triggers | T-UC05-022 | Triggers que validan transiciones permitidas |
| **Base de Datos** | Column-Level Encryption | T-UC05-007, T-UC05-013 | AES-256-GCM para features ML y justificaciones |
| **Integraciones** | Mutual TLS (mTLS) | T-UC05-001, T-UC05-002, T-UC05-027 | Certificados X.509 rotados para ML/SENASA/Stud Book/FEI/Ethics |
| **Integraciones** | Payload Signing & Nonce | T-UC05-001, T-UC05-002, Replay Attacks | Firma HMAC de requests, timestamps de validez |
| **Integraciones** | Circuit Breakers | T-UC05-016, DoS | Resilience4j, fallback a validación local + flag |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC05-010, T-UC05-011, T-UC05-030 | KIZUSHI WORM, LTV Archives |
| **Criptografía** | Zero-Knowledge Proofs (ZKP) | P-UC05-002, P-UC05-007 | zk-SNARKs para features ML y justificaciones |
| **Criptografía** | Distributed Locks | T-UC05-018 | Redis lock para Job Scheduler |
| **Privacidad** | Publication Firewall | P-UC05-004, P-UC05-008 | Vistas SQL con masking, nunca exponer microchip completo |
| **Privacidad** | Justificación Sanitization | P-UC05-008, P-UC05-010 | Nunca incluir justificación completa en respuestas de error |
| **Scheduler** | Job Authentication | T-UC05-026 | JWT + mTLS para Job Scheduler |
| **ML** | Feedback Validation | ML-UC05-001, ML-UC05-006 | Consensus mechanism entre múltiples revisores |
| **ML** | Model Registry Access Control | ML-UC05-004, T-UC05-015 | RBAC + audit trail para acceso a modelos |
| **Ethics** | Approval Token Verification | ML-UC05-009 | Tokens firmados por Ethics Board |

### 8.2. Ejemplo de Implementación: Prevención de Unsafe Merge

**Nivel Base de Datos (PostgreSQL Constraint + Trigger):**

```sql
-- Trigger para prevenir merge sin validación de consistencia
CREATE OR REPLACE FUNCTION uma.check_merge_consistency_before_merge()
RETURNS TRIGGER AS $$
DECLARE
    v_fecha_nac_primario DATE;
    v_fecha_nac_secundario DATE;
    v_diff_dias INTEGER;
BEGIN
    -- Solo aplicar si el merge está siendo ejecutado
    IF NEW.estado = 'Ejecutando' AND OLD.estado = 'Pendiente' THEN
        -- Obtener fechas de nacimiento
        SELECT fecha_nacimiento INTO v_fecha_nac_primario
        FROM uma.equinos WHERE id = NEW.equino_primario_id;
        
        SELECT fecha_nacimiento INTO v_fecha_nac_secundario
        FROM uma.equinos WHERE id = NEW.equino_secundario_id;
        
        -- Si ambas fechas existen, validar consistencia
        IF v_fecha_nac_primario IS NOT NULL AND v_fecha_nac_secundario IS NOT NULL THEN
            v_diff_dias := ABS(v_fecha_nac_primario - v_fecha_nac_secundario);
            
            -- Si diferencia > 30 días, bloquear merge completo
            IF v_diff_dias > 30 AND NEW.tipo_merge = 'Completo' THEN
                RAISE EXCEPTION 'No se puede ejecutar merge completo: fechas de nacimiento inconsistentes (diferencia de % días). Considere merge parcial.', v_diff_dias;
            END IF;
        END IF;
        
        -- Validar que revisor tiene KYC
        IF NOT EXISTS (
            SELECT 1 FROM uma.revisiones_manuales 
            WHERE deteccion_id = NEW.deteccion_id 
            AND kyc_validado = TRUE
        ) THEN
            RAISE EXCEPTION 'No se puede ejecutar merge sin revisión KYC validada';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER merges_check_consistency
    BEFORE UPDATE OF estado ON uma.merges_identidades
    FOR EACH ROW
    EXECUTE FUNCTION uma.check_merge_consistency_before_merge();
```

**Nivel Aplicación (MergeCoordinator):**

```typescript
// application/services/merge-coordinator.service.ts
export class MergeCoordinator {
  async executeMerge(
    equinoPrimarioId: UUID,
    equinoSecundarioId: UUID,
    deteccionId: UUID,
    config: MergeConfig,
    actor: ActorContext
  ): Promise<Result<MergeIdentidades, Error>> {
    // 1. Validar que la revisión tenga KYC validado
    const revisionResult = await this.revisionRepo.findByDeteccionId(deteccionId);
    if (revisionResult.isFailure) {
      return Result.fail(new RevisionNoEncontradaError(deteccionId));
    }
    
    if (!revisionResult.value.kycValidado) {
      return Result.fail(new KYCNoValidadoError(revisionResult.value.revisorDID));
    }
    
    // 2. Validar consistencia entre equinos
    const consistencyCheck = await this.validateConsistency(
      equinoPrimarioId,
      equinoSecundarioId,
      config.tipoMerge
    );
    if (consistencyCheck.isFailure) {
      return Result.fail(consistencyCheck.error);
    }
    
    // 3. Validar que el ML Model esté activo y aprobado por Ethics Board
    const mlModelResult = await this.mlModelRepo.findActivo();
    if (mlModelResult.isFailure) {
      return Result.fail(mlModelResult.error);
    }
    
    if (!mlModelResult.value.ethicsBoardApproved) {
      return Result.fail(new EthicsApprovalPendienteError(mlModelResult.value.id));
    }
    
    // 4. Optimistic locking check
    const deteccion = await this.deteccionRepo.findById(deteccionId);
    const versionCheck = await this.versionManager.checkVersion(
      deteccion.value,
      await this.deteccionRepo.getVersion(deteccionId)
    );
    if (versionCheck.isFailure) {
      return Result.fail(versionCheck.error);
    }
    
    // 5. Ejecutar merge en transacción ACID
    return this.uow.execute(async (tx) => {
      // Crear merge
      const merge = MergeIdentidades.crear(
        equinoPrimarioId,
        equinoSecundarioId,
        deteccionId,
        config
      );
      
      // Preservar historial
      await this.preserveHistory(equinoPrimarioId, equinoSecundarioId, tx);
      
      // Mantener DID definitivo
      await this.maintainDIDDefinitivo(equinoPrimarioId, tx);
      
      // Actualizar referencias
      const referenciasActualizadas = await this.updateReferences(
        equinoPrimarioId,
        equinoSecundarioId,
        tx
      );
      
      // Soft delete del equino secundario
      await this.equinoRepo.softDelete(equinoSecundarioId, tx);
      
      // Guardar merge
      await this.mergeRepo.save(merge.value, tx);
      
      // Emitir evento
      this.eventPublisher.publish(new IdentidadesFusionadas({
        mergeId: merge.value.id,
        equinoPrimarioId,
        equinoSecundarioId,
        tipoMerge: config.tipoMerge,
        camposFusionados: config.camposFusionados,
        timestamp: new Date(),
      }));
      
      return Result.ok(merge.value);
    });
  }
  
  private async validateConsistency(
    equinoPrimarioId: UUID,
    equinoSecundarioId: UUID,
    tipoMerge: TipoMergeEnum
  ): Promise<Result<void, Error>> {
    const primario = await this.equinoRepo.findById(equinoPrimarioId);
    const secundario = await this.equinoRepo.findById(equinoSecundarioId);
    
    if (primario.isFailure || secundario.isFailure) {
      return Result.fail(new EquinoNoEncontradoError());
    }
    
    // Validar fechas de nacimiento
    if (primario.value.fechaNacimiento && secundario.value.fechaNacimiento) {
      const diff = Math.abs(
        primario.value.fechaNacimiento.getTime() - 
        secundario.value.fechaNacimiento.getTime()
      );
      
      if (diff > 30 * 24 * 60 * 60 * 1000 && tipoMerge === 'Completo') {
        return Result.fail(new InconsistenciaFechasError(
          'Diferencia de fechas de nacimiento > 30 días'
        ));
      }
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 9. Seguridad del ML Lifecycle

### 9.1. Seguridad por Fase del ML Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Training** | Model poisoning, data leakage, bias injection | Differential privacy, data validation, bias testing |
| **Validation** | Metric manipulation, fairness bypass | Multi-metric validation, Ethics Board review |
| **Deployment** | Model extraction, unauthorized deployment | Hash verification, Ethics approval, multi-signature |
| **Inference** | Adversarial examples, model inversion | Input validation, output sanitization, rate limiting |
| **Monitoring** | Metric tampering, accuracy hiding | Immutable metrics (append-only), alerting |
| **Feedback** | Feedback manipulation, consensus bypass | Multi-reviewer validation, anomaly detection |
| **Retraining** | Poisoned feedback incorporation | Feedback validation, rollback capability |
| **Decommissioning** | Model artifact leakage | Secure deletion, audit trail |

### 9.2. Matriz de Controles por Fase

| Control | Training | Validation | Deployment | Inference | Monitoring | Feedback | Retraining | Decommissioning |
|---------|:--------:|:----------:|:----------:|:---------:|:----------:|:--------:|:----------:|:---------------:|
| **Autenticación (OAuth 2.0 + MFA)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Autorización (RBAC + ABAC)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Hash Verification** | — | ✅ | ✅ | ✅ | — | — | — | ✅ |
| **Differential Privacy** | ✅ | — | — | ✅ | — | — | ✅ | — |
| **Adversarial Testing** | ✅ | ✅ | — | ✅ | — | — | — | — |
| **Bias Testing** | ✅ | ✅ | — | — | ✅ | — | ✅ | — |
| **Ethics Board Approval** | — | ✅ | ✅ | — | — | — | — | — |
| **Multi-Signature** | — | — | ✅ | — | — | — | — | ✅ |
| **Append-Only Metrics** | — | — | — | — | ✅ | — | — | — |
| **Feedback Validation** | — | — | — | — | — | ✅ | ✅ | — |
| **Consensus Mechanism** | — | — | — | — | — | ✅ | — | — |
| **Audit Trail** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Secure Deletion** | — | — | — | — | — | — | — | ✅ |

### 9.3. Seguridad del ML Model Service

```typescript
// infrastructure/adapters/ml-model-service.adapter.ts
import { CircuitBreaker } from 'cockatiel';

export class MLModelServiceAdapter implements IMLInferenceService {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly mlModelClient: MLModelServiceClient,
    private readonly redisClient: RedisClient,
    private readonly auditLogger: AuditLogger,
    private readonly heuristicSvc: HeuristicRulesService
  ) {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5,  // 50% fallos
        samplingDuration: 10000
      });
  }

  public async calculateSimilarity(
    features1: Features,
    features2: Features,
    mlModelId: UUID
  ): Promise<Result<ScoreSimilitud, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:MLModel`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackGraceful(features1, features2, 'Circuit breaker abierto');
    }
    
    // 2. Validar integridad del ML Model
    const mlModel = await this.mlModelClient.getModel(mlModelId);
    if (mlModel.isFailure) {
      return Result.fail(mlModel.error);
    }
    
    const hashValid = await this.verifyModelHash(mlModel.value);
    if (!hashValid) {
      await this.auditLogger.log({
        type: 'MLModelHashMismatch',
        mlModelId,
        expectedHash: mlModel.value.hashIntegridad,
        timestamp: new Date()
      });
      return Result.fail(new MLModelCorruptoError(mlModelId));
    }
    
    // 3. Validar que el ML Model esté aprobado por Ethics Board
    if (!mlModel.value.ethicsBoardApproved) {
      return Result.fail(new EthicsApprovalPendienteError(mlModelId));
    }
    
    // 4. Aplicar differential privacy (noise injection)
    const features1WithNoise = this.applyDifferentialPrivacy(features1);
    const features2WithNoise = this.applyDifferentialPrivacy(features2);
    
    try {
      // 5. Intentar inference con ML Model
      const response = await this.circuitBreaker.execute(() => 
        this.mlModelClient.inference(features1WithNoise, features2WithNoise, mlModelId, {
          timeout: 300,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(features1WithNoise, features2WithNoise),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );

      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero inference falló
        await this.redisClient.set(`circuit_breaker:MLModel`, 'CLOSED', 'EX', 60);
        return Result.fail(new MLInferenceError(response.status));
      }

      // 6. Validar output (adversarial detection)
      const scoreValid = this.validateOutput(response.data);
      if (!scoreValid) {
        await this.auditLogger.log({
          type: 'AdversarialExampleDetected',
          features1Hash: features1.hash(),
          features2Hash: features2.hash(),
          score: response.data.valor,
          timestamp: new Date()
        });
        return Result.fail(new AdversarialExampleError());
      }

      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:MLModel`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 7. Fallback graceful
      return this.fallbackGraceful(features1, features2, error.message);
    }
  }
  
  private async verifyModelHash(mlModel: MLModel): Promise<boolean> {
    const currentHash = await this.mlModelClient.calculateHash(mlModel.id);
    return currentHash === mlModel.hashIntegridad;
  }
  
  private applyDifferentialPrivacy(features: Features): Features {
    // Aplicar noise injection para differential privacy
    // Epsilon = 1.0, Delta = 1e-5
    const epsilon = 1.0;
    const delta = 1e-5;
    
    return features.addNoise(epsilon, delta);
  }
  
  private validateOutput(score: ScoreSimilitud): boolean {
    // Detectar adversarial examples
    // Si el score es exactamente 0.0 o 1.0, es sospechoso
    if (score.valor === 0.0 || score.valor === 1.0) {
      return false;
    }
    
    // Si el score está fuera del rango esperado, es sospechoso
    if (score.valor < 0.0 || score.valor > 1.0) {
      return false;
    }
    
    return true;
  }
  
  private async fallbackGraceful(
    features1: Features,
    features2: Features,
    reason: string
  ): Promise<Result<ScoreSimilitud, Error>> {
    // Loggear el fallo para auditoría
    await this.auditLogger.log({
      type: 'MLModelFallback',
      features1Hash: features1.hash(),
      features2Hash: features2.hash(),
      reason,
      timestamp: new Date()
    });
    
    // Usar reglas heurísticas
    return this.heuristicSvc.fallbackToHeuristics(features1, features2);
  }
}
```

### 9.4. Seguridad del Feedback Loop

```typescript
// application/services/feedback-processor.service.ts
export class FeedbackProcessor {
  private readonly MAX_FEEDBACKS_PER_REVIEWER_PER_HOUR = 10;
  private readonly ANOMALY_THRESHOLD = 0.3; // 30% de feedbacks anómalos
  
  constructor(
    private readonly feedbackRepo: FeedbackRevisorRepository,
    private readonly mlTraining: MLTrainingService,
    private readonly auditLogger: AuditLogger,
    private readonly redisClient: RedisClient
  ) {}
  
  public async processFeedback(
    deteccionId: UUID,
    feedback: FeedbackRevisor,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    // 1. Validar rate limiting por revisor
    const rateLimitKey = `feedback_rate_limit:${feedback.revisorDID}`;
    const currentCount = await this.redisClient.incr(rateLimitKey);
    if (currentCount === 1) {
      await this.redisClient.expire(rateLimitKey, 3600); // 1 hora
    }
    
    if (currentCount > this.MAX_FEEDBACKS_PER_REVIEWER_PER_HOUR) {
      await this.auditLogger.log({
        type: 'FeedbackRateLimitExceeded',
        revisorDID: feedback.revisorDID,
        count: currentCount,
        timestamp: new Date()
      });
      return Result.fail(new FeedbackRateLimitError(feedback.revisorDID));
    }
    
    // 2. Validar consistencia del feedback
    const consistencyCheck = await this.validateFeedbackConsistency(feedback);
    if (consistencyCheck.isFailure) {
      await this.auditLogger.log({
        type: 'FeedbackConsistencyCheckFailed',
        feedbackId: feedback.id,
        reason: consistencyCheck.error.message,
        timestamp: new Date()
      });
      return Result.fail(consistencyCheck.error);
    }
    
    // 3. Detectar anomalías en el feedback
    const anomalyScore = await this.detectAnomalies(feedback);
    if (anomalyScore > this.ANOMALY_THRESHOLD) {
      await this.auditLogger.log({
        type: 'FeedbackAnomalyDetected',
        feedbackId: feedback.id,
        anomalyScore,
        timestamp: new Date()
      });
      
      // Marcar feedback para revisión manual
      feedback.requiereRevisionManual = true;
    }
    
    // 4. Verificar consenso con otros revisores (si aplica)
    const consensusCheck = await this.verifyConsensus(feedback);
    if (consensusCheck.isFailure) {
      // No hay consenso, requerir revisión adicional
      feedback.requiereRevisionAdicional = true;
    }
    
    // 5. Guardar feedback
    await this.feedbackRepo.save(feedback);
    
    // 6. Actualizar dataset de entrenamiento (si feedback es válido)
    if (!feedback.requiereRevisionManual && !feedback.requiereRevisionAdicional) {
      await this.mlTraining.updateTrainingDataset(feedback);
    }
    
    return Result.ok(undefined);
  }
  
  private async validateFeedbackConsistency(
    feedback: FeedbackRevisor
  ): Promise<Result<void, Error>> {
    // Verificar que el feedback sea consistente con la detección
    const deteccion = await this.deteccionRepo.findById(feedback.deteccionId);
    if (deteccion.isFailure) {
      return Result.fail(deteccion.error);
    }
    
    // Si el feedback dice que la decisión ML fue correcta, pero el score es muy bajo,
    // es inconsistente
    if (feedback.decisionCorrecta && deteccion.value.scoreSimilitud.valor < 0.5) {
      return Result.fail(new FeedbackInconsistenteError(
        'Feedback indica decisión correcta pero score es bajo'
      ));
    }
    
    // Si el feedback dice que la decisión ML fue incorrecta, pero el score es muy alto,
    // es inconsistente
    if (!feedback.decisionCorrecta && deteccion.value.scoreSimilitud.valor > 0.95) {
      return Result.fail(new FeedbackInconsistenteError(
        'Feedback indica decisión incorrecta pero score es alto'
      ));
    }
    
    return Result.ok(undefined);
  }
  
  private async detectAnomalies(feedback: FeedbackRevisor): Promise<number> {
    // Implementar detección de anomalías usando ML
    // Retorna un score entre 0.0 y 1.0
    // Score alto indica feedback anómalo
    
    // Por ahora, usar heurísticas simples
    let anomalyScore = 0.0;
    
    // Feedback muy corto es sospechoso
    if (feedback.comentarios.length < 20) {
      anomalyScore += 0.2;
    }
    
    // Feedback con lenguaje agresivo es sospechoso
    const aggressiveWords = ['estúpido', 'idiota', 'basura', 'inútil'];
    if (aggressiveWords.some(word => feedback.comentarios.toLowerCase().includes(word))) {
      anomalyScore += 0.3;
    }
    
    // Feedback que contradice múltiples detecciones recientes del mismo revisor
    const recentFeedbacks = await this.feedbackRepo.findByRevisorDID(
      feedback.revisorDID,
      { limit: 10 }
    );
    
    const contradictingCount = recentFeedbacks.value.filter(f => 
      f.decisionCorrecta !== feedback.decisionCorrecta
    ).length;
    
    if (contradictingCount > recentFeedbacks.value.length * 0.5) {
      anomalyScore += 0.3;
    }
    
    return Math.min(anomalyScore, 1.0);
  }
  
  private async verifyConsensus(feedback: FeedbackRevisor): Promise<Result<void, Error>> {
    // Verificar que haya consenso entre revisores
    const deteccion = await this.deteccionRepo.findById(feedback.deteccionId);
    if (deteccion.isFailure) {
      return Result.fail(deteccion.error);
    }
    
    const otherFeedbacks = await this.feedbackRepo.findByDeteccionId(
      feedback.deteccionId,
      { excludeRevisorDID: feedback.revisorDID }
    );
    
    if (otherFeedbacks.value.length === 0) {
      // No hay otros feedbacks, no se puede verificar consenso
      return Result.ok(undefined);
    }
    
    // Verificar que al menos 50% de los otros feedbacks coincidan
    const matchingCount = otherFeedbacks.value.filter(f => 
      f.decisionCorrecta === feedback.decisionCorrecta
    ).length;
    
    const consensusRatio = matchingCount / otherFeedbacks.value.length;
    
    if (consensusRatio < 0.5) {
      return Result.fail(new ConsensoInsuficienteError(
        `Consenso ${consensusRatio * 100}% < 50%`
      ));
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 10. Seguridad del Feedback Loop

### 10.1. Amenazas Específicas del Feedback Loop

| ID | Amenaza | Descripción | Impacto | Prob | Score | Mitigación |
|----|---------|-------------|---------|------|-------|------------|
| **FB-001** | Feedback poisoning | Revisor malicioso envía feedback incorrecto para degradar el modelo | Crítico | Media | **9.0** | Consensus mechanism + anomaly detection |
| **FB-002** | Feedback flooding | Múltiples feedbacks en corto tiempo para saturar el sistema | Alto | Media | **7.5** | Rate limiting por revisor |
| **FB-003** | Feedback inconsistency | Feedback contradictorio con la detección | Alto | Media | **7.0** | Consistency validation |
| **FB-004** | Feedback manipulation | Alteración del feedback en tránsito | Crítico | Baja | **8.0** | mTLS + payload signing |
| **FB-005** | Feedback repudiation | Revisor niega haber enviado feedback | Medio | Media | **6.5** | PQC signature + audit trail |
| **FB-006** | Feedback bias | Feedback sistemáticamente sesgado | Alto | Media | **7.5** | Bias detection + Ethics Board review |

### 10.2. Controles de Seguridad del Feedback Loop

```typescript
// application/services/feedback-security.service.ts
export class FeedbackSecurityService {
  constructor(
    private readonly feedbackRepo: FeedbackRevisorRepository,
    private readonly auditLogger: AuditLogger,
    private readonly ethicsAuditor: EthicsAuditor
  ) {}
  
  public async validateFeedbackSecurity(
    feedback: FeedbackRevisor
  ): Promise<Result<void, Error>> {
    // 1. Validar firma PQC del feedback
    const signatureValid = await this.verifyPQCSignature(feedback);
    if (!signatureValid) {
      return Result.fail(new FeedbackSignatureInvalidError());
    }
    
    // 2. Validar que el revisor tenga KYC
    const kycValid = await this.verifyKYC(feedback.revisorDID);
    if (!kycValid) {
      return Result.fail(new KYCNoValidadoError(feedback.revisorDID));
    }
    
    // 3. Validar que el feedback no haya sido modificado
    const integrityValid = await this.verifyIntegrity(feedback);
    if (!integrityValid) {
      return Result.fail(new FeedbackIntegrityError());
    }
    
    // 4. Validar timestamp del feedback
    const timestampValid = this.verifyTimestamp(feedback);
    if (!timestampValid) {
      return Result.fail(new FeedbackTimestampError());
    }
    
    return Result.ok(undefined);
  }
  
  public async detectFeedbackBias(
    revisorDID: DID,
    windowDays: number = 30
  ): Promise<Result<BiasReport, Error>> {
    const feedbacks = await this.feedbackRepo.findByRevisorDID(
      revisorDID,
      { days: windowDays }
    );
    
    if (feedbacks.value.length < 10) {
      return Result.ok({
        revisorDID,
        biasDetected: false,
        reason: 'Muestra insuficiente',
        sampleSize: feedbacks.value.length,
      });
    }
    
    // Analizar distribución de feedbacks
    const positivos = feedbacks.value.filter(f => f.tipoFeedback === 'Positivo').length;
    const negativos = feedbacks.value.filter(f => f.tipoFeedback === 'Negativo').length;
    const neutrales = feedbacks.value.filter(f => f.tipoFeedback === 'Neutral').length;
    const correcciones = feedbacks.value.filter(f => f.tipoFeedback === 'Correccion').length;
    
    const total = feedbacks.value.length;
    
    // Detectar sesgo si una categoría domina (> 70%)
    const biasThreshold = 0.7;
    let biasDetected = false;
    let biasReason = '';
    
    if (positivos / total > biasThreshold) {
      biasDetected = true;
      biasReason = `Sesgo positivo: ${(positivos / total * 100).toFixed(1)}% positivos`;
    } else if (negativos / total > biasThreshold) {
      biasDetected = true;
      biasReason = `Sesgo negativo: ${(negativos / total * 100).toFixed(1)}% negativos`;
    } else if (correcciones / total > biasThreshold) {
      biasDetected = true;
      biasReason = `Sesgo de corrección: ${(correcciones / total * 100).toFixed(1)}% correcciones`;
    }
    
    const report: BiasReport = {
      revisorDID,
      biasDetected,
      reason: biasReason,
      sampleSize: total,
      distribution: {
        positivos,
        negativos,
        neutrales,
        correcciones,
      },
      windowDays,
      timestamp: new Date(),
    };
    
    if (biasDetected) {
      // Notificar a Ethics Board
      await this.ethicsAuditor.notifyBiasDetection(report);
      
      // Loggear en audit trail
      await this.auditLogger.log({
        type: 'FeedbackBiasDetected',
        report,
        timestamp: new Date(),
      });
    }
    
    return Result.ok(report);
  }
}
```

---

## 11. Seguridad del Ethics Oversight

### 11.1. Amenazas Específicas del Ethics Oversight

| ID | Amenaza | Descripción | Impacto | Prob | Score | Mitigación |
|----|---------|-------------|---------|------|-------|------------|
| **ETH-001** | Ethics approval bypass | ML Engineer despliega modelo sin aprobación | Crítico | Muy Baja | **9.5** | Multi-signature + approval tokens |
| **ETH-002** | Ethics Board impersonation | Atacante se hace pasar por miembro del Ethics Board | Crítico | Baja | **9.0** | MFA + KYC + approval tokens |
| **ETH-003** | Audit report tampering | Modificación de reportes de auditoría | Crítico | Muy Baja | **9.5** | Append-only + PQC signatures |
| **ETH-004** | Fairness metric manipulation | Alteración de métricas de fairness | Alto | Media | **8.0** | Immutable metrics + alerting |
| **ETH-005** | Transparency report suppression | Ocultar reportes de transparencia | Alto | Baja | **7.5** | Public transparency reports |
| **ETH-006** | Accountability evasion | Evadir responsabilidad por decisiones ML | Medio | Media | **6.5** | Audit trail + DID tracking |

### 11.2. Controles de Seguridad del Ethics Oversight

```typescript
// application/services/ethics-security.service.ts
export class EthicsSecurityService {
  constructor(
    private readonly ethicsAuditor: EthicsAuditor,
    private readonly ethicsBoardClient: EthicsBoardClient,
    private readonly auditLogger: AuditLogger,
    private readonly mlModelRepo: MLModelRepository
  ) {}
  
  public async validateEthicsApproval(
    mlModelId: UUID,
    approvalToken: string
  ): Promise<Result<void, Error>> {
    // 1. Validar token de aprobación
    const tokenValid = await this.ethicsBoardClient.verifyApprovalToken(approvalToken);
    if (!tokenValid) {
      return Result.fail(new EthicsApprovalTokenInvalidError());
    }
    
    // 2. Validar multi-signature (mínimo 2 miembros del Ethics Board)
    const signatures = await this.ethicsBoardClient.getApprovalSignatures(mlModelId);
    if (signatures.value.length < 2) {
      return Result.fail(new EthicsApprovalInsufficientSignaturesError(
        signatures.value.length
      ));
    }
    
    // 3. Validar que las firmas sean de miembros activos del Ethics Board
    const membersValid = await this.validateEthicsBoardMembers(signatures.value);
    if (!membersValid) {
      return Result.fail(new EthicsBoardMembersInvalidError());
    }
    
    // 4. Validar timestamp de aprobación
    const timestampValid = this.validateApprovalTimestamp(signatures.value);
    if (!timestampValid) {
      return Result.fail(new EthicsApprovalTimestampError());
    }
    
    // 5. Loggear aprobación en audit trail
    await this.auditLogger.log({
      type: 'EthicsApprovalValidated',
      mlModelId,
      signatures: signatures.value.length,
      timestamp: new Date(),
    });
    
    return Result.ok(undefined);
  }
  
  public async conductEthicsAudit(
    mlModelId: UUID,
    auditorDID: DID
  ): Promise<Result<AuditReport, Error>> {
    // 1. Validar que el auditor sea miembro del Ethics Board
    const auditorValid = await this.validateEthicsBoardMember(auditorDID);
    if (!auditorValid) {
      return Result.fail(new EthicsAuditorNotAuthorizedError(auditorDID));
    }
    
    // 2. Cargar ML Model
    const mlModelResult = await this.mlModelRepo.findById(mlModelId);
    if (mlModelResult.isFailure) {
      return Result.fail(mlModelResult.error);
    }
    const mlModel = mlModelResult.value;
    
    // 3. Ejecutar auditoría de fairness
    const fairnessResult = await this.ethicsAuditor.verifyFairness(mlModelId);
    if (fairnessResult.isFailure) {
      return Result.fail(fairnessResult.error);
    }
    
    // 4. Ejecutar auditoría de transparencia
    const transparencyResult = await this.ethicsAuditor.verifyTransparency(mlModelId);
    if (transparencyResult.isFailure) {
      return Result.fail(transparencyResult.error);
    }
    
    // 5. Ejecutar auditoría de accountability
    const accountabilityResult = await this.ethicsAuditor.verifyAccountability(mlModelId);
    if (accountabilityResult.isFailure) {
      return Result.fail(accountabilityResult.error);
    }
    
    // 6. Generar reporte de auditoría
    const report: AuditReport = {
      mlModelId,
      auditorDID,
      fairness: fairnessResult.value,
      transparency: transparencyResult.value,
      accountability: accountabilityResult.value,
      timestamp: new Date(),
      signature: await this.generatePQCSignature(report),
    };
    
    // 7. Almacenar reporte en audit trail inmutable
    await this.auditLogger.log({
      type: 'EthicsAuditCompleted',
      report,
      timestamp: new Date(),
    });
    
    // 8. Publicar reporte de transparencia
    await this.publishTransparencyReport(report);
    
    return Result.ok(report);
  }
}
```

---

## 12. Seguridad en Integraciones Regulatorias

### 12.1. Matriz de Seguridad de Integraciones

| Integración | Protocolo | Autenticación | Cifrado | Controles Adicionales |
|-------------|-----------|---------------|---------|----------------------|
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **Stud Books** | HTTPS REST | API Key + mTLS | TLS 1.3 | Payload signing, Rate limiting, Circuit breaker |
| **FEI** | HTTPS REST | API Key + OAuth 2.0 | TLS 1.3 | Payload signing, Circuit breaker |
| **ML Model Service** | gRPC | mTLS + JWT | TLS 1.3 | Hash verification, Model signature, Adversarial testing |
| **GPU Cluster** | CUDA/gRPC | mTLS | TLS 1.3 | Rate limiting, Resource quota |
| **Ethics Board API** | HTTPS REST | mTLS + Approval Tokens | TLS 1.3 | Multi-signature, Audit trail |
| **UMA-05** | Event-driven + REST | mTLS + JWT | TLS 1.3 | ML model integrity check, threshold configurable |
| **Job Scheduler** | REST interno | JWT + mTLS | TLS 1.3 | Distributed locks, authentication, audit trail |

### 12.2. Manejo de Fallos de Integración (Resiliencia como Seguridad)

```typescript
// infrastructure/adapters/senasa-regulatory.validator.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class SENASARegulatoryValidator implements IRegulatoryValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly senasaClient: SENASAHttpClient,
    private readonly redisClient: RedisClient,
    private readonly auditLogger: AuditLogger
  ) {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5,  // 50% fallos
        samplingDuration: 10000
      });
  }

  public async validateMicrochip(microchip: Microchip): Promise<Result<VerificacionResponse, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:SENASA`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackGraceful(microchip, 'Circuit breaker abierto');
    }
    
    try {
      // 2. Intentar validación con SENASA
      const response = await this.circuitBreaker.execute(() => 
        this.senasaClient.validateMicrochip(microchip.valor, {
          timeout: 2000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(microchip.valor),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );

      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero microchip inválido
        await this.redisClient.set(`circuit_breaker:SENASA`, 'CLOSED', 'EX', 60);
        return Result.fail(new SENASAValidationError(response.status));
      }

      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:SENASA`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 3. Fallback graceful: Marcar como pendiente de verificación
      return this.fallbackGraceful(microchip, error.message);
    }
  }
  
  private async fallbackGraceful(
    microchip: Microchip,
    reason: string
  ): Promise<Result<VerificacionResponse, Error>> {
    // Loggear el fallo para auditoría
    await this.auditLogger.log({
      type: 'SENASAFallback',
      microchip: microchip.valor,
      reason,
      timestamp: new Date()
    });
    
    // Retornar respuesta con flag pending_verification
    return Result.ok({
      valido: true, // Formato válido localmente
      verificado: false, // No verificado oficialmente
      pendiente: true,
      motivo: reason,
      fallbackActivado: true,
      proximaVerificacion: new Date(Date.now() + 24 * 60 * 60 * 1000) // 24h
    });
  }
}
```

### 12.3. Seguridad del Job Scheduler

```typescript
// infrastructure/schedulers/re-verificacion.scheduler.ts
export class ReVerificacionScheduler {
  constructor(
    private readonly distributedLock: DistributedLock,
    private readonly reVerifyManager: ReVerifyingManager,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async executePeriodicReVerification(): Promise<void> {
    // 1. Adquirir distributed lock para evitar ejecución duplicada
    const lockAcquired = await this.distributedLock.acquire(
      're-verificacion-job-lock',
      { ttl: 3600000 } // 1 hora
    );
    
    if (!lockAcquired) {
      await this.auditLogger.log({
        type: 'ReVerificacionJobSkipped',
        reason: 'Lock already held by another instance',
        timestamp: new Date()
      });
      return;
    }
    
    try {
      // 2. Autenticar el job (service account)
      const serviceAccountToken = await this.getServiceAccountToken();
      
      // 3. Ejecutar re-verificación
      const result = await this.reVerifyManager.executePeriodicReVerification({
        serviceAccountToken,
        batchSize: 100, // Procesar en batches para no saturar APIs
        maxConcurrent: 10 // Máximo 10 re-verificaciones en paralelo
      });
      
      // 4. Loggear resultado
      await this.auditLogger.log({
        type: 'ReVerificacionJobCompleted',
        total: result.total,
        exitosos: result.exitosos,
        fallidos: result.fallidos,
        pendientes: result.pendientes,
        timestamp: new Date()
      });
      
    } finally {
      // 5. Liberar lock
      await this.distributedLock.release('re-verificacion-job-lock');
    }
  }
}
```

---

## 13. Estrategia de Pruebas de Penetración (Pentesting)

### 13.1. Enfoque de Testing

| Fase | Descripción | Herramientas | Frecuencia |
|------|-------------|--------------|------------|
| **SAST** | Análisis estático de código | SonarQube, Semgrep | Cada PR |
| **DAST API** | Análisis dinámico de API | OWASP ZAP, Burp Suite | Cada deploy a staging |
| **SCA** | Análisis de dependencias | Snyk, Dependabot | Cada PR + semanal |
| **ML Security Testing** | Análisis específico de ML | Adversarial Robustness Toolbox, CleverHans | Mensual |
| **Pentesting Manual** | Pruebas de penetración manuales | Custom scripts, Burp Pro | Anual + post-cambios críticos |
| **Chaos Engineering** | Pruebas de resiliencia regulatoria | Gremlin, Chaos Monkey | Trimestral |
| **Red Team ML** | Red teaming específico de ML | Custom adversarial attacks | Semestral |

### 13.2. Casos de Prueba Específicos para UC05 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC05 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar resolver duplicado de equino de otro tenant. | 403 Forbidden (RLS). |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para actualizar identificador. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `estado: "Resuelto"` en el body de revisión. | Campo ignorado (DTO estricto). |
| **API4** | Unrestricted Resource Consumption | Flood de requests de re-verificación al mismo identificador. | 429 Too Many Requests (Rate Limit). |
| **API5** | Broken Function Level Authorization | Intentar merge con rol `uma:duplicado:read`. | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar revisiones para evadir justificaciones. | Bloqueado por validación de justificación + rate limiting. |
| **API7** | Server Side Request Forgery (SSRF) | Inyectar URL maliciosa en `organismo_certificador.api_endpoint`. | Validación de allowlist de dominios. |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check con detalles de BD. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada para gestionar identificadores. | 410 Gone. |
| **API10** | Unsafe Consumption of APIs | SENASA API comprometida devuelve payload malicioso. | Validación de schema + firma de payload. |

### 13.3. Casos de Prueba Específicos de ML Security

| ID | Categoría ML Security | Caso de Prueba UC05 | Resultado Esperado |
|----|----------------------|---------------------|--------------------|
| **ML1** | Model Poisoning | Enviar feedback malicioso para degradar accuracy. | Feedback rechazado por anomaly detection. |
| **ML2** | Adversarial Examples | Enviar microchip con features manipuladas. | Score fuera de rango detectado, fallback activado. |
| **ML3** | Model Inversion | Hacer queries sistemáticas para reconstruir training data. | Rate limiting + differential privacy. |
| **ML4** | Model Extraction | Replicar ML Model haciendo queries. | Output obfuscation + rate limiting. |
| **ML5** | Membership Inference | Determinar si equino específico fue usado en training. | Differential privacy + output noise. |
| **ML6** | Feedback Loop Manipulation | Múltiples revisores coordinados envían feedback sesgado. | Consensus mechanism + bias detection. |
| **ML7** | Threshold Manipulation | ML Engineer ajusta thresholds sin aprobación. | Multi-signature approval + audit trail. |
| **ML8** | Circuit Breaker Manipulation | Forzar circuit breaker a OPEN. | Redis access control + state verification. |
| **ML9** | Ethics Approval Bypass | Desplegar modelo sin aprobación del Ethics Board. | Multi-signature + approval tokens. |
| **ML10** | Audit Trail Tampering | Modificar audit_entries directamente en BD. | Append-only triggers + PQC signatures. |

### 13.4. Casos de Prueba Específicos CRUD

| Operación | Caso de Prueba | Resultado Esperado |
|-----------|----------------|-------------------|
| **Detectar** | Intentar detectar con microchip de checksum Luhn inválido. | 400 Bad Request (Formato inválido). |
| **Detectar** | Intentar detectar con ML Model no aprobado por Ethics Board. | 503 Service Unavailable (ML Model no disponible). |
| **Detectar** | Intentar detectar con SENASA caído (timeout > 2s). | 201 Created con flag `pending_verification`. |
| **Revisar** | Intentar revisar sin KYC validado. | 403 Forbidden (KYC no validado). |
| **Revisar** | Intentar revisar con justificación < 50 caracteres. | 400 Bad Request (Justificación insuficiente). |
| **Merge** | Intentar merge de equinos con fechas de nacimiento inconsistentes. | 409 Conflict (Inconsistencia detectada). |
| **Merge** | Intentar merge sin revisión KYC validada. | 403 Forbidden (Revisión KYC requerida). |
| **Desambiguar** | Intentar desambiguar sin enviar feedback al ML. | 400 Bad Request (Feedback obligatorio). |
| **Feedback** | Intentar enviar más de 10 feedbacks por hora. | 429 Too Many Requests (Rate limit). |
| **Thresholds** | Intentar ajustar thresholds sin aprobación del Ethics Board. | 403 Forbidden (Aprobación requerida). |
| **Auditar** | Intentar auditar ML Model sin ser miembro del Ethics Board. | 403 Forbidden (No autorizado). |

---

## 14. Gestión de Incidentes y Respuesta

### 14.1. Playbook de Incidentes para UC05

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **ML Model poisoning detectado** | 🔴 Crítica | < 1 hora | 1. Desactivar ML Model inmediatamente. 2. Activar fallback a reglas heurísticas. 3. Notificar a ML Engineer + Ethics Board. 4. Auditoría forense del training dataset. 5. Reentrenar modelo con dataset limpio. | ML Engineer + CISO + Ethics Board |
| **Compromiso de credenciales de ML Engineer** | 🔴 Crítica | < 1 hora | 1. Rotar todas las credenciales de ML Engineer. 2. Revocar accesos. 3. Auditar cambios recientes a ML Models. 4. Notificar a Ethics Board. | Security Engineer + ML Engineer |
| **Modificación de `audit_entries`** | 🔴 Crítica | < 1 hora | 1. Aislar instancia de BD. 2. Restaurar desde backup inmutable. 3. Investigar vector de ataque. 4. Notificar a Legal Counsel. 5. Notificar a autoridades regulatorias si aplica. | DBA Lead + CISO + Legal |
| **Fuga de features ML** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla features_ml. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Fuga de justificaciones de revisión** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla revisiones_manuales. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Circuit breaker de ML permanentemente abierto** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Reset manual del circuit breaker. 3. Ejecutar job de reconciliación. 4. Notificar a ML Engineer. | Integration Lead + SRE |
| **ML Model accuracy cae por debajo de 0.80** | 🟠 Alta | < 30 min | 1. Desactivar ML Model automáticamente. 2. Activar fallback a reglas heurísticas. 3. Notificar a ML Engineer + Ethics Board. 4. Investigar causa raíz. | ML Engineer + Ethics Board |
| **Feedback loop comprometido** | 🔴 Crítica | < 1 hora | 1. Desactivar procesamiento de feedback. 2. Auditar feedbacks recientes. 3. Identificar revisores maliciosos. 4. Notificar a Ethics Board. 5. Revertir cambios al ML Model. | ML Engineer + Security + Ethics Board |
| **Ethics approval bypass detectado** | 🔴 Crítica | < 1 hora | 1. Desactivar ML Model inmediatamente. 2. Notificar a Ethics Board + Legal. 3. Auditoría forense. 4. Investigar vector de ataque. | CISO + Ethics Board + Legal |
| **Ataque DDoS a endpoint de detección** | 🟠 Alta | < 15 min | 1. Activar WAF rules. 2. Escalar rate limiting. 3. Habilitar CAPTCHA si aplica. | SRE Lead |
| **Job Scheduler comprometido** | 🔴 Crítica | < 30 min | 1. Detener job inmediatamente. 2. Rotar credenciales del scheduler. 3. Auditar ejecuciones recientes. | Security Engineer |
| **Threshold ajustado sin autorización** | 🟠 Alta | < 1 hora | 1. Revertir threshold a valor anterior. 2. Notificar a ML Engineer + Ethics Board. 3. Investigar vector de ataque. | ML Engineer + Ethics Board |

### 14.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Intentos de bypass de KYC** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Fallos de validación regulatoria (SENASA/Stud Book/FEI)** | > 20% en 5 min | Slack #security-alerts | Activar Circuit Breaker |
| **Modificaciones a tablas append-only** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de transacción + alerta DBA |
| **Optimistic Locking failures** | > 10 / min por detección | Slack #security-alerts | Rate limiting agresivo |
| **Accesos no autorizados a `audit_entries`** | > 50 / min | PagerDuty (P2) | Bloqueo de IP + rotación de tokens |
| **Job Scheduler ejecuciones fuera de horario** | > 0 (cualquier detección) | PagerDuty (P1) | Detener job + auditoría |
| **Circuit breakers abiertos persistentes** | > 1 hora | Slack #ops-alerts | Notificar a Integration Lead |
| **Fugas de justificaciones en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Re-verificaciones masivas no programadas** | > 1000 / hora | PagerDuty (P1) | Detener job + investigación |
| **Transiciones de estado inválidas** | > 0 (cualquier detección) | PagerDuty (P2) | Bloqueo + auditoría |
| **ML Model accuracy < 0.80** | < 0.80 continuo | PagerDuty (P1) | Desactivar ML + activar fallback |
| **Feedback anomalies detectadas** | > 30% de feedbacks anómalos | Slack #ml-alerts | Marcar feedbacks para revisión manual |
| **Bias detectado en feedback de revisor** | > 70% en una categoría | Slack #ethics-alerts | Notificar a Ethics Board |
| **Threshold adjustments sin aprobación** | > 0 (cualquier detección) | PagerDuty (P1) | Revertir threshold + auditoría |
| **Ethics approval bypass attempts** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de ML Model + auditoría |

---

## 15. ADRs de Seguridad

### 15.1. ADR-SEC-UC05-001: Append-Only Enforcement a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** El audit trail de decisiones ML y éticas es crítico para compliance legal y regulatorio. Un atacante con acceso de escritura a la BD podría alterar el historial.
- **Decisión**: Implementar triggers de base de datos que prevengan explícitamente operaciones UPDATE y DELETE en tablas de auditoría (`audit_entries`, `ml_metrics`).
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de storage.
  - ✅ Compliance con ISO 27001 A.12.4, SOC 2, IEEE 7010.
  - ⚠️ Imposibilidad de corregir errores de datos sin proceso formal de enmienda (insertar nueva fila correctiva).
  - ⚠️ Requiere permisos de DBA elevados para mantenimiento.

### 15.2. ADR-SEC-UC05-002: Optimistic Locking para Prevención de Race Conditions en CRUD

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores (Revisores, ML Engineer, Ethics Board) podrían intentar modificar la misma detección o ML Model simultáneamente.
- **Decisión**: Implementar optimistic locking usando el campo `version` en las entidades `DeteccionDuplicado` y `MLModel`. Rechazar la transacción si la versión ha cambiado desde la lectura.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones (Lost Update Problem).
  - ✅ Mejor performance que pessimistic locking (sin bloqueos de BD).
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 15.3. ADR-SEC-UC05-003: Mutual TLS (mTLS) para Todas las Integraciones de ML y Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de ML Model Service, SENASA, Stud Book, FEI y Ethics Board manejan datos sensibles y decisiones legales/éticas. La autenticación solo por API Key es insuficiente.
- **Decisión**: Requerir mTLS (certificados X.509 mutuos) para todas las comunicaciones con sistemas de ML y regulatorios externos.
- **Consecuencias**:
  - ✅ Autenticación fuerte de ambos extremos.
  - ✅ Cifrado de datos en tránsito de extremo a extremo.
  - ✅ Prevención de ataques MitM y spoofing de APIs.
  - ⚠️ Complejidad de gestión de ciclo de vida de certificados.
  - ⚠️ Requiere coordinación con entidades externas para intercambio de certificados.

### 15.4. ADR-SEC-UC05-004: Fail-Closed para Merge, Fail-Open con Flag para Validación Regulatoria y ML

- **Estado**: ✅ Accepted
- **Contexto:** Si la validación de merge falla, no se puede permitir la operación (riesgo de integridad). Si ML Model o APIs regulatorias no responden, se puede permitir la detección pero marcándola como "pendiente de verificación" (riesgo operativo).
- **Decisión**: Implementar política de seguridad diferenciada: Fail-Closed para merge, Fail-Open con flagging para validación regulatoria y ML.
- **Consecuencias**:
  - ✅ Protección de integridad máxima (no se hace merge sin validación completa).
  - ✅ Continuidad operativa (no se bloquea la detección por caída de APIs externas).
  - ⚠️ Requiere job de reconciliación para detecciones "pending_verification".
  - ⚠️ Complejidad de estados intermedios en el dominio.

### 15.5. ADR-SEC-UC05-005: Circuit Breakers en Redis para APIs de ML y Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de ML Model Service, SENASA, Stud Book y FEI pueden fallar repetidamente, causando cascading failures en el sistema.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para ML Model Service, SENASA, Stud Book y FEI.
- **Consecuencias**:
  - ✅ Prevención de cascading failures.
  - ✅ Estado compartido entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de estado si Redis cae.
  - ⚠️ Necesita fallback a estado por defecto.

### 15.6. ADR-SEC-UC05-006: Zero-Knowledge Proofs (ZKP) para Features ML

- **Estado**: ✅ Accepted
- **Contexto:** Las features ML contienen información sensible de los equinos que no debe revelarse ni siquiera al ML Model Service.
- **Decisión**: Implementar ZKP (zk-SNARKs) para probar que las features son válidas sin revelar su contenido.
- **Consecuencias**:
  - ✅ Privacidad de features ML garantizada.
  - ✅ Cumplimiento de GDPR Art. 25.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de implementación de ZKP.
  - ⚠️ Overhead de performance en generación/verificación de pruebas.
  - ⚠️ Requiere expertise en criptografía.

### 15.7. ADR-SEC-UC05-007: Multi-Signature Approval para Ethics Board

- **Estado**: ✅ Accepted
- **Contexto:** La aprobación de ML Models por el Ethics Board es crítica y no debe depender de una sola persona.
- **Decisión**: Implementar multi-signature approval con mínimo 2 miembros del Ethics Board para aprobar ML Models.
- **Consecuencias**:
  - ✅ Prevención de aprobación unilateral.
  - ✅ Mayor legitimidad de las decisiones éticas.
  - ✅ Audit trail completo de aprobaciones.
  - ⚠️ Requiere coordinación entre miembros del Ethics Board.
  - ⚠️ Posible retraso en aprobaciones.
  - ⚠️ Necesita mecanismo de recuperación si un miembro no está disponible.

### 15.8. ADR-SEC-UC05-008: Differential Privacy para ML Training

- **Estado**: ✅ Accepted
- **Contexto:** El training dataset contiene información sensible de equinos que no debe ser memorizada por el ML Model.
- **Decisión**: Implementar differential privacy (DP-SGD) durante el entrenamiento del ML Model con epsilon = 1.0 y delta = 1e-5.
- **Consecuencias**:
  - ✅ Privacidad de datos de training garantizada.
  - ✅ Prevención de model inversion y membership inference.
  - ✅ Cumplimiento de GDPR Art. 25.
  - ⚠️ Degradación de accuracy del ML Model (típicamente 1-3%).
  - ⚠️ Overhead de performance en training.
  - ⚠️ Requiere expertise en differential privacy.

### 15.9. ADR-SEC-UC05-009: Distributed Locks para Job Scheduler

- **Estado**: ✅ Accepted
- **Contexto:** El Job Scheduler de reasignación y ajuste de thresholds podría ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 1 hora para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de ejecución duplicada.
  - ✅ Coordinación entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de lock si Redis cae.
  - ⚠️ Necesita monitoring de locks.

### 15.10. ADR-SEC-UC05-010: Justificación Sanitization en Respuestas de Error

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones de revisión y desambiguación pueden contener información sensible que no debe exponerse en respuestas de error.
- **Decisión**: Nunca incluir el texto completo de la justificación en respuestas de error. Solo retornar códigos de error genéricos.
- **Consecuencias**:
  - ✅ Privacidad de justificaciones.
  - ✅ Cumplimiento de GDPR Art. 25.
  - ✅ Prevención de fuga de información.
  - ⚠️ Menos información para debugging.
  - ⚠️ Requiere documentación clara de códigos de error.
  - ⚠️ Necesita logging interno seguro.

---

## 16. Riesgos Residuales Específicos

### 16.1. Registro de Riesgos Residuales

| ID | Riesgo Residual | Descripción | Probabilidad | Impacto | Score | Plan de Contingencia | Owner |
|----|-----------------|-------------|--------------|---------|-------|----------------------|-------|
| **RR-UC05-001** | **Compromiso de Credenciales de ML Engineer** | Un atacante obtiene las credenciales del ML Engineer y despliega modelos maliciosos. | Baja | Crítico | **8.0** | Rotación inmediata de credenciales. Auditoría de modelos recientes. Notificación a Ethics Board. | CISO + ML Engineer |
| **RR-UC05-002** | **Fallo en Triggers Append-Only** | Un bug en PostgreSQL o un admin con privilegios elevados desactiva los triggers de inmutabilidad. | Muy Baja | Crítico | **7.5** | Monitoring de cambios en schema de BD. Alertas de actividad de superusuarios. Backups inmutables en S3 WORM. | DBA Lead + SRE |
| **RR-UC05-003** | **Race Condition en Optimistic Locking** | Múltiples actores modifican la misma detección o ML Model simultáneamente causando conflictos frecuentes. | Media | Medio | **6.0** | Rate limiting per detección. Retry automático con backoff. Notificación al usuario. | Architect |
| **RR-UC05-004** | **ML Model Comprometido por Poisoning** | Un atacante inyecta datos maliciosos en el training dataset a través de feedback de revisores. | Baja | Crítico | **8.0** | Validación de feedback. Detección de anomalías. Rollback a versión anterior del modelo. | ML Engineer + Security |
| **RR-UC05-005** | **Adversarial Examples Evaden Detección** | Un atacante crea microchips con features manipuladas para evadir la detección de duplicados. | Media | Alto | **7.5** | Adversarial training. Input validation. Detección de outliers. | ML Engineer + Security |
| **RR-UC05-006** | **Feedback Loop Manipulado por Revisores Coordinados** | Múltiples revisores maliciosos coordinan feedback sesgado para degradar el ML Model. | Baja | Crítico | **8.0** | Consensus mechanism. Bias detection. Rotación de revisores. | ML Engineer + Ethics Board |
| **RR-UC05-007** | **Thresholds Manipulados sin Aprobación Ética** | ML Engineer ajusta thresholds sin aprobación del Ethics Board para permitir duplicados. | Baja | Alto | **7.0** | Multi-signature approval. Audit trail. Alertas de ajustes. | ML Engineer + Ethics Board |
| **RR-UC05-008** | **Circuit Breaker Permanentemente Abierto** | El circuit breaker de ML Model Service queda abierto indefinidamente por fallos persistentes. | Media | Medio | **6.0** | Monitoring de estado de circuit breakers. Reset manual. Job de reconciliación. | Integration Lead |
| **RR-UC05-009** | **Ethics Board Approval Bypass** | ML Engineer despliega modelo sin aprobación del Ethics Board. | Muy Baja | Crítico | **7.5** | Multi-signature approval. Approval tokens. Audit trail. | Ethics Board + CISO |
| **RR-UC05-010** | **ZKP Implementation Bug** | Un bug en la implementación de ZKP permite revelar features ML. | Muy Baja | Crítico | **7.0** | Auditoría de código. Testing exhaustivo. Fallback a encryption tradicional. | Crypto Lead + Security |
| **RR-UC05-011** | **Differential Privacy Degrada Accuracy** | La implementación de differential privacy degrada la accuracy del ML Model por debajo de 0.95. | Media | Medio | **6.0** | Ajuste de parámetros epsilon/delta. Retraining con más datos. Fallback a modelo sin DP. | ML Engineer |
| **RR-UC05-012** | **Model Extraction por Queries Sistemáticas** | Un atacante replica el ML Model haciendo queries sistemáticas. | Baja | Alto | **7.0** | Rate limiting. Output obfuscation. Watermarking del modelo. | ML Engineer + Security |

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos de seguridad (RS-UMA-05-XXX) |
| `06_API_Contract_OpenAPI.md` | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` | Append-only tables, RLS, triggers, optimistic locking |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP |
| `10_AI_Ethics_Standards.md` | **Crítico**: IEEE 7010, NIST AI RMF |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Compliance_Framework.md` | ISO 11784/11785, UELN, SENASA, FEI, GDPR, Ley 14.346 |

### 17.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **STRIDE** | Microsoft | https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats | Análisis de amenazas |
| **LINDDUN** | KU Leuven | https://linddun.org/ | Análisis de privacidad |
| **DREAD** | Microsoft | https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc163292(v=msdn.10) | Priorización de riesgos |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **OWASP ML Security Top 10** | OWASP | https://owasp.org/www-project-machine-learning-security-top-10/ | Vulnerabilidades de ML |
| **NIST SP 800-30** | NIST | https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final | Risk Assessment |
| **NIST AI RMF** | NIST | https://www.nist.gov/artificial-intelligence-risk-management-framework | AI Risk Management |
| **ISO 27005** | ISO | https://www.iso.org/standard/75281.html | Information Security Risk Management |
| **IEEE 7010** | IEEE | https://standards.ieee.org/standard/7010-2021.html | Well-being Metrics for AI |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 22** | UE | https://gdpr.eu/article-22-right-not-to-be-subject-to-automated-decision-making/ | Automated decisions |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25-data-protection-by-design-and-by-default/ | Privacy by Design |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Seguridad de identidad descentralizada |

---

## 18. Historial de Cambios

| Versión | Fecha | | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (35 amenazas), OWASP ML Security Top 10 (10 amenazas), LINDDUN (10 amenazas), DREAD (scoring), controles de mitigación (Append-Only, Optimistic Locking, mTLS, Circuit Breakers, ZKP, Differential Privacy, Multi-Signature, Publication Firewall, Distributed Locks, Justification Sanitization), estrategia de pentesting API + ML, gestión de incidentes CRUD + ML + Ethics, 10 ADRs de seguridad y 12 riesgos residuales |

---

## 19. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** OWASP ML Security Top 10 Analysis
- **Anexo D:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo E:** DREAD Scoring Matrix
- **Anexo F:** OWASP API Security Checklist for UC05
- **Anexo G:** OWASP ML Security Checklist for UC05
- **Anexo H:** Incident Response Playbook (PDF)
- **Anexo I:** Append-Only Triggers SQL Scripts
- **Anexo J:** Optimistic Locking Implementation Guide
- **Anexo K:** mTLS Configuration Guide for ML and Regulatory APIs
- **Anexo L:** Circuit Breaker Configuration Guide
- **Anexo M:** ZKP Implementation Guide for Features ML
- **Anexo N:** Differential Privacy Configuration Guide
- **Anexo O:** Multi-Signature Approval Workflow
- **Anexo P:** Publication Firewall SQL Views
- **Anexo Q:** Distributed Locks Implementation Guide
- **Anexo R:** STRIDE Methodology Guide (Microsoft)
- **Anexo S:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo T:** OWASP API Security Top 10 Documentation
- **Anexo U:** OWASP ML Security Top 10 Documentation
- **Anexo V:** NIST AI RMF Documentation
- **Anexo W:** IEEE 7010 Standard
- **Anexo X:** ISO 11784/11785 - Microchips de Animales
- **Anexo Y:** UELN Standard (WAHO)
- **Anexo Z:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo AA:** FEI Regulations
- **Anexo AB:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AC:** GDPR Art. 22 - Automated Decision-Making Guidelines
- **Anexo AD:** GDPR Art. 25 - Privacy by Design Guidelines
- **Anexo AE:** W3C DID Core Security Considerations
- **Anexo AF:** ML Model Security Checklist
- **Anexo AG:** Feedback Loop Security Checklist
- **Anexo AH:** Ethics Oversight Security Checklist

---

<div align="center">
<i>馬 — "Caballo" — Seguridad, integridad CRUD, ML security y compliance ético como pilares de la detección y resolución de duplicados en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-05 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-05. Acceso obligatorio para CISO, Security Architects, ML Security Engineers, Ethics Board, Legal Counsel, Compliance Officers y DPOs.</i>
</div>