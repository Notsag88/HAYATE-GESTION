# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-04: Vincular, Validar y Gestionar Identificadores

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-04 — Vincular, Validar y Gestionar Identificadores  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-16  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs y auditores de integración regulatoria  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP API Security Top 10, NIST SP 800-30, ISO 27005, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, FEI Regulations, GDPR Art. 25, Ley 14.346  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías de Análisis de Amenazas](#2-metodologías-de-análisis-de-amenazas)
- [3. Superficie de Ataque y Límites de Confianza](#3-superficie-de-ataque-y-límites-de-confianza)
- [4. Análisis de Amenazas STRIDE](#4-análisis-de-amenazas-stride)
- [5. Análisis de Privacidad LINDDUN](#5-análisis-de-privacidad-linddun)
- [6. Matriz de Riesgos DREAD](#6-matriz-de-riesgos-dread)
- [7. Controles de Seguridad y Mitigaciones](#7-controles-de-seguridad-y-mitigaciones)
- [8. Seguridad del CRUD Lifecycle](#8-seguridad-del-crud-lifecycle)
- [9. Seguridad en Integraciones Regulatorias](#9-seguridad-en-integraciones-regulatorias)
- [10. Estrategia de Pruebas de Penetración (Pentesting)](#10-estrategia-de-pruebas-de-penetración-pentesting)
- [11. Gestión de Incidentes y Respuesta](#11-gestión-de-incidentes-y-respuesta)
- [12. ADRs de Seguridad](#12-adrs-de-seguridad)
- [13. Riesgos Residuales Específicos](#13-riesgos-residuales-específicos)
- [14. Referencias Cruzadas](#14-referencias-cruzadas)
- [15. Historial de Cambios](#15-historial-de-cambios)
- [16. Anexos](#16-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Security Threats** presenta el análisis exhaustivo de amenazas para el caso de uso **UMA-04: Vincular, Validar y Gestionar Identificadores**. A diferencia de los UCs de creación (UMA-01/02) y regularización (UMA-03), UC04 implica una **operación CRUD continua** sobre identificadores ya existentes, con particularidades críticas desde el punto de vista de seguridad:

- **CRUD completo** sobre identificadores (vincular, verificar, actualizar, desvincular, re-verificar)
- **Validación regulatoria multi-organismo** (SENASA, Stud Book, FEI) con circuit breakers
- **Re-verificación periódica** automática cada 12 meses con Job Scheduler
- **Desvinculación segura** con justificación obligatoria y soft delete
- **Historial inmutable** (append-only) de todos los cambios con firmas PQC
- **Optimistic locking** con campo `version` para prevenir race conditions
- **Integración con UMA-05** para detección de duplicados fuzzy con ML
- **6 estados de verificación** del identificador a lo largo de su ciclo de vida

El foco de seguridad en UC04 se desplaza desde la protección de la migración de identidad (UC03) hacia la **integridad del CRUD lifecycle**, la **confianza en APIs regulatorias externas continuas**, la **inmutabilidad del historial de cambios** y la **prevención de desvinculaciones no autorizadas**.

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos del CRUD de identificadores.
2. **Evaluar riesgos** de integridad del historial, optimistic locking y desvinculación.
3. **Definir controles técnicos** para APIs regulatorias, circuit breakers, y append-only enforcement.
4. **Garantizar compliance** con ISO 11784/11785, UELN, SENASA Res. 211/2019, FEI Regulations, GDPR y Ley 14.346.
5. **Servir como input** para el Threat Model global y equipos de Legal/Compliance.
6. **Documentar estrategias** de fallback graceful y reconciliación.

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque CRUD** (vincular, verificar, actualizar, desvincular, re-verificar, consultar historial).
- ✅ **Límites de confianza transaccionales** (Unit of Work, ACID boundaries, optimistic locking).
- ✅ **Análisis STRIDE** completo (30 amenazas específicas de UC04).
- ✅ **Análisis LINDDUN** para privacidad de identificadores y justificaciones.
- ✅ **Matriz DREAD** para priorización de riesgos.
- ✅ **Controles de mitigación** (mTLS, Append-Only triggers, Optimistic Locking, Circuit Breakers).
- ✅ **Estrategia de Pentesting** (OWASP API Security Top 10 aplicada a CRUD).
- ✅ **Playbooks de incidentes** regulatorios y legales.
- ✅ **8 ADRs de seguridad** y **10 riesgos residuales**.

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad e Integridad CRUD)

| Amenaza | Descripción | Ejemplo en UC04 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de APIs regulatorias o Job Scheduler | Atacante intercepta y falsifica respuesta de validación de SENASA. |
| **T**ampering | Alteración del historial de cambios o estado de verificación | Modificar `historial_identificadores` para ocultar una desvinculación. |
| **R**epudiation | Negación de una vinculación, actualización o desvinculación | El actor niega haber desvinculado un identificador crítico. |
| **I**nformation Disclosure | Fuga del valor de identificadores o justificaciones | Revelar públicamente el microchip completo en el perfil público. |
| **D**enial of Service (DoS) | Bloqueo del CRUD o re-verificación periódica | Flood de requests para agotar locks de optimistic locking. |
| **E**levation of Privilege | Bypass de validaciones de desvinculación segura | Forzar la desvinculación del único identificador verificado. |

### 2.2. LINDDUN (Privacidad de Identificadores)

| Amenaza | Descripción | Ejemplo en UC04 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de identificadores entre equinos | Cruzar microchips para identificar el mismo equino en diferentes santuarios. |
| **I**dentifiability | Identificación del actor que desvinculó | Revelar el DID del actor que realizó una desvinculación sensible. |
| **N**on-repudiation | Imposibilidad de negar (Privacidad) | Obligar al propietario a revelar su identidad para actualizar datos. |
| **D**etectability | Detección de patrones de re-verificación | Monitorizar el Job Scheduler para inferir operativos de salud masivos. |
| **D**isclosure | Revelación de justificaciones de desvinculación | Exponer el texto completo de justificaciones sensibles. |
| **U**nawareness | Falta de conciencia | El propietario no sabe que re-verificar su equino notifica a SENASA. |
| **N**on-compliance | Incumplimiento de retención del historial | Eliminar entradas del `historial_identificadores` violando append-only. |

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```plantuml
@startuml UC04_Trust_Boundaries
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Limites de Confianza y Superficie de Ataque - UC04

rectangle "🖥️ Zona de Cliente (No Confiable)" as Client {
    actor "Actor Malicioso\n(Coordinador/Vet/Propietario)" as Attacker
    rectangle "WebForm / MobileApp" as App
}

rectangle "🛡️ Zona Semi-Confiable (API Gateway / DMZ)" as DMZ {
    rectangle "API Gateway\n(WAF, Rate Limiting)" as Gateway
}

rectangle "🔒 Zona Confiable (Red Interna / VPC)" as Internal {
    rectangle "UMA Engine\n(CRUD Managers)" as UMA
    rectangle "PostgreSQL\n(ACID, Append-Only, Optimistic Locking)" as DB
    rectangle "Redis\n(Cache, Circuit Breakers, Locks)" as Redis
    rectangle "Job Scheduler\n(Re-verificación periódica)" as Scheduler
}

rectangle "🌐 Zona de Integraciones Regulatorias (Extranet/Internet)" as External {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "FEI API" as FEI
    rectangle "UMA-05\n(Detección Duplicados)" as UMA05
}

' Trust Boundaries
Client ..> DMZ : "🚧 Boundary 1: TLS 1.3 + JWT"
DMZ ..> Internal : "🚧 Boundary 2: mTLS + Internal Auth"
Internal ..> External : "🚧 Boundary 3: mTLS + Payload Signing + Circuit Breakers"

Attacker --> App : "1. Mass Assignment\n2. BOLA (Tenant ID)\n3. Unsafe Unlink\n4. Version Tampering"
App --> Gateway : "HTTPS Request"
Gateway --> UMA : "Validated Command"
UMA --> DB : "SQL (Unit of Work + Optimistic Locking)"
UMA --> Redis : "Circuit Breaker State\nOptimistic Lock Check"
UMA --> Scheduler : "Schedule Re-verification"

UMA --> SENASA : "3. API Spoofing\n4. Replay Attack"
UMA --> StudBook : "3. API Spoofing"
UMA --> FEI : "3. API Spoofing"
UMA --> UMA05 : "5. ML Model Poisoning"

note right of External
  **Controles Regulatorios:**
  - mTLS obligatorio
  - Firma de payloads
  - Nonce para Replay
  - Circuit Breakers
  - Fallback graceful
end note

note right of DB
  **Integridad CRUD:**
  - Append-only triggers
  - Optimistic locking
  - State transition validation
  - Soft delete (no hard delete)
end note

note right of Scheduler
  **Job Security:**
  - Distributed locks
  - Authentication
  - Audit trail
end note

@enduml

```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **Tabla `historial_identificadores`** | Integridad | 🔴 Crítica | Pérdida de audit trail legal, incumplimiento ISO 27001/SOC 2. |
| **Campo `version` (Optimistic Locking)** | Concurrencia | 🔴 Crítica | Race conditions, pérdida de actualizaciones, corrupción de datos. |
| **Justificaciones de desvinculación** | Privacidad | 🔴 Crítica | Revelación de motivos sensibles, incumplimiento GDPR. |
| **Credenciales APIs Regulatorias** | Acceso | 🔴 Crítica | Falsificación de validaciones de microchip/UELN/FEI. |
| **Estado de Circuit Breakers** | Resiliencia | 🟠 Alta | Cascading failures, degradación de servicio. |
| **Estado de Verificación** | Integridad | 🔴 Crítica | Identificadores falsamente marcados como verificados. |
| **Claves de Firma PQC (KIZUSHI)** | Criptografía | 🔴 Crítica | Falsificación de eventos CRUD, invalidez legal. |
| **Job Scheduler Credentials** | Acceso | 🟠 Alta | Ejecución no autorizada de re-verificaciones masivas. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC04

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-----------|---------|---------------------|------------------|---------|------|-------|--------|
| **T-UC04-001** | **Spoofing** | Suplantación de respuesta de SENASA/Stud Book/FEI | RegulatoryValidator | DNS Spoofing / MitM en API externa | Alto | Baja | **8.5** | Mitigado |
| **T-UC04-002** | **Tampering** | Modificación de `historial_identificadores` (borrar desvinculación) | PostgreSQL | Acceso directo a BD o inyección SQL | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC04-003** | **Elevation of Privilege** | Bypass de validación de desvinculación segura | UnlinkingManager | Manipulación de payload o cache poisoning | Crítico | Baja | **9.0** | Mitigado |
| **T-UC04-004** | **Tampering** | Alteración del campo `version` para bypass de optimistic locking | Identificador Entity | Inyección en el proceso de versionado | Alto | Baja | **8.0** | Mitigado |
| **T-UC04-005** | **Repudiation** | Negación de la desvinculación por parte del actor | UMA Engine | Falta de firma PQC en el evento IdentificadorDesvinculado | Medio | Media | **7.0** | Mitigado |
| **T-UC04-006** | **Info Disclosure** | Fuga del valor completo del microchip en perfil público | OMOTE / Publication Firewall | Query no autorizada a vista pública | Alto | Media | **8.0** | Mitigado |
| **T-UC04-007** | **DoS** | Agotamiento de locks de BD por requests concurrentes | PostgreSQL | Flood de requests al mismo `identificador_id` | Medio | Media | **7.5** | Mitigado |
| **T-UC04-008** | **Elevation of Privilege** | Forzar transición de estado inválida (ej: Desvinculado → Verificado) | EstadoVerificacion VO | Manipulación de parámetros en API | Alto | Baja | **8.5** | Mitigado |
| **T-UC04-009** | **Spoofing** | Suplantación de identidad del propietario | OwnerValidator | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC04-010** | **Tampering** | Alteración de la justificación de desvinculación | HistorialIdentificadores | Manipulación de payload antes de persistencia | Medio | Baja | **7.0** | Mitigado |
| **T-UC04-011** | **Info Disclosure** | Revelación de identidad del actor que desvinculó en logs | UMA Engine | Logs no sanitizados en errores de API | Alto | Media | **8.0** | Mitigado |
| **T-UC04-012** | **Repudiation** | Negación de la notificación regulatoria a SENASA | StakeholderNotifier | Falta de acks de SENASA/Stud Book/FEI | Medio | Media | **6.5** | Mitigado |
| **T-UC04-013** | **Tampering** | Modificación de identificadores vinculados post-desvinculación | Identificador Entity | BOLA o Inyección SQL | Alto | Baja | **8.5** | Mitigado |
| **T-UC04-014** | **Elevation of Privilege** | Cancelación de alertas de re-verificación de otro tenant | AlertCanceller | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **T-UC04-015** | **DoS** | Exhaustion de memoria por Job Scheduler masivo | ReVerifyingManager | Programar miles de re-verificaciones simultáneas | Medio | Baja | **6.0** | Mitigado |
| **T-UC04-016** | **Spoofing** | Falsificación de detección de duplicados de UMA-05 | DuplicateDetector | Ataque al modelo ML de UMA-05 | Crítico | Muy Baja | **9.0** | Mitigado |
| **T-UC04-017** | **Tampering** | Alteración del estado de circuit breaker en Redis | Circuit Breaker | Acceso no autorizado a Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC04-018** | **Info Disclosure** | Fuga de datos en respuesta de error (stack trace) | API Gateway | Configuración incorrecta de manejo de errores | Medio | Alta | **7.5** | Mitigado |
| **T-UC04-019** | **Elevation of Privilege** | Acceso a funciones de gestión sin rol adecuado | AuthorizationValidator | Fallo en evaluación de políticas OPA | Alto | Media | **8.0** | Mitigado |
| **T-UC04-020** | **Repudiation** | Negación de la recepción de notificación por SENASA | SENASA Integration | Falta de mecanismo de entrega garantizada | Bajo | Media | **5.0** | Mitigado |
| **T-UC04-021** | **Tampering** | Modificación de metadatos de LTV Archive en S3 | S3 WORM | Compromiso de credenciales de AWS | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC04-022** | **Spoofing** | Suplantación del Job Scheduler | Scheduler | Compromiso de credenciales del scheduler | Alto | Baja | **8.0** | Mitigado |
| **T-UC04-023** | **DoS** | Rate limiting bypass en endpoints CRUD | API Gateway | Distribución de requests desde múltiples IPs | Medio | Media | **7.0** | Mitigado |
| **T-UC04-024** | **Elevation of Privilege** | Inyección de mass assignment en `ActualizarIdentificadorCommand` | API Endpoint | Envío de campos no permitidos (ej: `estado_verificacion: Verificado`) | Alto | Media | **8.5** | Mitigado |
| **T-UC04-025** | **Info Disclosure** | Fuga de datos de cache Redis | Redis Cache | Acceso no autorizado a instancia Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC04-026** | **Tampering** | Alteración de eventos en Kafka antes de sellado | EventPublisher | Acceso no autorizado a topic `uma.identificadores.*` | Alto | Baja | **8.0** | Mitigado |
| **T-UC04-027** | **Repudiation** | Negación de la actualización de un identificador | UpdatingManager | Falta de idempotency en actualización | Bajo | Media | **5.5** | Mitigado |
| **T-UC04-028** | **Spoofing** | Suplantación de identidad en notificaciones a propietarios | NOTIFY | Compromiso de canal de notificación (email/SMS) | Medio | Baja | **7.0** | Mitigado |
| **T-UC04-029** | **Tampering** | Modificación del flag `pending_verification` en metadata | Identificador Entity | Inyección en campo metadata JSONB | Alto | Baja | **8.0** | Mitigado |
| **T-UC04-030** | **Elevation of Privilege** | Forzar re-verificación de identificador de otro tenant | ReVerifyingManager | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |

---

## 5. Análisis de Privacidad LINDDUN

### 5.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC04-001** | **Linkability** | Vinculación del identificador con el historial completo de cambios | `historial_identificadores`, `identificadores` | Separación de contextos, acceso restringido a tabla `historial_identificadores`. |
| **P-UC04-002** | **Identifiability** | Identificación del actor que desvinculó un identificador crítico | Actor DID en `historial_identificadores` | Uso de ZKP para justificaciones sensibles, nunca almacenar DID del actor en texto plano en logs. |
| **P-UC04-003** | **Detectability** | Detección de patrones de re-verificación para inferir operativos de salud | Timestamps de re-verificación, Tenant ID | Minimización de logs, randomización de tiempos de notificación. |
| **P-UC04-004** | **Disclosure** | Revelación del valor completo del microchip en el perfil público | Microchip en `identificadores_public_profile` | Publication Firewall con masking (mostrar solo primeros 3 y últimos 3 dígitos). |
| **P-UC04-005** | **Unawareness** | Actualización de identificador sin consentimiento explícito del propietario | Consentimiento, PII del propietario | Validación de propiedad vía HITO antes de permitir la actualización. |
| **P-UC04-006** | **Non-compliance** | Eliminación o modificación del historial de identificadores (violación de append-only) | `historial_identificadores` | Triggers append-only en BD, WORM storage en KIZUSHI. |
| **P-UC04-007** | **Linkability** | Vinculación de datos de salud (VITA) con el identificador recién verificado | Historia Clínica, Identificador | Control de acceso granular (ABAC/ReBAC) post-verificación. |
| **P-UC04-008** | **Disclosure** | Revelación de justificación de desvinculación en respuesta de error | `justificacion` en `historial_identificadores` | Sanitización de respuestas de error, nunca incluir justificación completa. |

---

## 6. Matriz de Riesgos DREAD

### 6.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Descubrimiento) | **Score** | **Prioridad** |
|------------|----------|----------------------|--------------------|------------------------|--------------------|-----------|---------------|
| **T-UC04-002 (History Tampering)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por BD) |
| **T-UC04-003 (Unlink Bypass)** | 10 | 4 | 5 | 1 | 4 | **7.6** | 🟠 Alta |
| **T-UC04-001 (Regulatory Spoofing)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |
| **T-UC04-006 (Microchip Leak)** | 8 | 6 | 5 | 10 | 6 | **7.0** | 🟠 Alta |
| **T-UC04-016 (UMA-05 ML Poisoning)** | 10 | 1 | 2 | 1 | 2 | **3.4** | 🟢 Baja (Mitigado por Crypto) |
| **T-UC04-024 (Mass Assignment)** | 8 | 8 | 7 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC04-014 (Cross-Tenant Alert Cancel)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC04-008 (Invalid State Transition)** | 9 | 6 | 6 | 10 | 6 | **7.4** | 🟠 Alta |
| **T-UC04-030 (Cross-Tenant Re-verify)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC04-004 (Version Tampering)** | 8 | 3 | 4 | 10 | 4 | **5.8** | 🟡 Media |

### 6.2. Mapa de Calor de Riesgos

```plantuml
@startuml UC04_Risk_Heatmap
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Calor de Riesgos (DREAD Score) — UC04 (疾風)

rectangle "🔴 Crítico (8.0 - 10.0)" as Critical {
    rectangle "T-UC04-024: Mass Assignment (8.2)" as T24
    rectangle "T-UC04-002: History Tampering (9.5 Impact)" as T2
    rectangle "T-UC04-021: LTV Archive Tamper (9.5 Impact)" as T21
}

rectangle "🟠 Alto (7.0 - 7.9)" as High {
    rectangle "T-UC04-003: Unlink Bypass (7.6)" as T3
    rectangle "T-UC04-008: Invalid State Transition (7.4)" as T8
    rectangle "T-UC04-001: Regulatory Spoofing (7.0)" as T1
    rectangle "T-UC04-006: Microchip Leak (7.0)" as T6
    rectangle "T-UC04-014: Cross-Tenant Alert Cancel (6.8)" as T14
    rectangle "T-UC04-030: Cross-Tenant Re-verify (6.8)" as T30
}

rectangle "🟡 Medio (5.0 - 6.9)" as Medium {
    rectangle "T-UC04-007: DB Lock Exhaustion (7.5)" as T7
    rectangle "T-UC04-010: Justification Tampering (7.0)" as T10
    rectangle "T-UC04-018: Stack Trace Leak (7.5)" as T18
    rectangle "T-UC04-004: Version Tampering (5.8)" as T4
}

rectangle "🟢 Bajo (1.0 - 4.9)" as Low {
    rectangle "T-UC04-016: UMA-05 ML Poisoning (3.4)" as T16
    rectangle "T-UC04-020: SENASA Repudiation (5.0)" as T20
}

@enduml
```

---

## 7. Controles de Seguridad y Mitigaciones

### 7.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **API Gateway** | Strict Input Validation (Mass Assignment) | T-UC04-024 | DTOs inmutables, `@JsonIgnore` en campos sensibles |
| **API Gateway** | Rate Limiting por Tenant y Endpoint | T-UC04-007, T-UC04-023 | Token bucket algorithm, Redis |
| **Aplicación (UMA)** | Optimistic Locking (`version` field) | T-UC04-004, Race Conditions | Check `version` en UPDATE, rollback si mismatch |
| **Aplicación (UMA)** | State Machine Validation | T-UC04-008 | `EstadoVerificacion.esTransicionValida()` antes de actualizar |
| **Aplicación (UMA)** | Unit of Work Pattern | T-UC04-002, T-UC04-015 | Transacción ACID, rollback atómico |
| **Base de Datos** | Append-Only Triggers | T-UC04-002 | Triggers `prevent_update/delete` en `historial_identificadores` |
| **Base de Datos** | Row Level Security (RLS) | T-UC04-014, T-UC04-030, BOLA | `tenant_id = current_setting('app.current_tenant_id')` |
| **Base de Datos** | State Transition Triggers | T-UC04-008 | Triggers que validan transiciones permitidas |
| **Integraciones** | Mutual TLS (mTLS) | T-UC04-001, T-UC04-022 | Certificados X.509 rotados para SENASA/Stud Book/FEI |
| **Integraciones** | Payload Signing & Nonce | T-UC04-001, Replay Attacks | Firma HMAC de requests, timestamps de validez |
| **Integraciones** | Circuit Breakers | T-UC04-007, DoS | Resilience4j, fallback a validación local + flag |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC04-005, T-UC04-021 | KIZUSHI WORM, LTV Archives |
| **Criptografía** | Distributed Locks | T-UC04-015 | Redis lock para Job Scheduler |
| **Privacidad** | Publication Firewall | P-UC04-004, P-UC04-008 | Vistas SQL con masking, nunca exponer microchip completo |
| **Privacidad** | Justificación Sanitization | P-UC04-002, P-UC04-008 | Nunca incluir justificación completa en respuestas de error |
| **Scheduler** | Job Authentication | T-UC04-022 | JWT + mTLS para Job Scheduler |

### 7.2. Ejemplo de Implementación: Prevención de Unsafe Unlink

**Nivel Base de Datos (PostgreSQL Constraint + Trigger):**

```sql
-- Trigger para prevenir desvinculación del único identificador verificado
CREATE OR REPLACE FUNCTION uma.check_safe_unlink_before_desvinculacion()
RETURNS TRIGGER AS $$
DECLARE
    v_verified_count INTEGER;
BEGIN
    -- Solo aplicar si el identificador está siendo desvinculado
    IF NEW.deleted_at IS NOT NULL AND OLD.deleted_at IS NULL THEN
        -- Contar identificadores verificados del equino (excluyendo el actual)
        SELECT COUNT(*) INTO v_verified_count
        FROM uma.identificadores
        WHERE equino_id = NEW.equino_id
          AND id != NEW.id
          AND estado_verificacion = 'Verificado'
          AND deleted_at IS NULL;
        
        -- Si no hay otros identificadores verificados, bloquear
        IF v_verified_count = 0 AND OLD.estado_verificacion = 'Verificado' THEN
            RAISE EXCEPTION 'No se puede desvincular el único identificador verificado del equino. Vincule otro identificador primero.';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER identificadores_safe_unlink_check
    BEFORE UPDATE OF deleted_at ON uma.identificadores
    FOR EACH ROW
    EXECUTE FUNCTION uma.check_safe_unlink_before_desvinculacion();
```

**Nivel Aplicación (UnlinkingManager):**

```typescript
// application/services/unlinking-manager.service.ts
export class UnlinkingManager {
  async unlinkIdentifier(
    equinoId: UUID,
    identificadorId: UUID,
    justificacion: JustificacionDesvinculacion,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    // 1. Validar que la justificación tenga al menos 50 caracteres
    if (!justificacion.tieneLongitudMinima()) {
      return Result.fail(new JustificacionInsuficienteError(justificacion.texto.length));
    }
    
    // 2. Cargar identificador
    const identificadorResult = await this.identificadorRepo.findById(identificadorId);
    if (identificadorResult.isFailure) {
      return Result.fail(identificadorResult.error);
    }
    const identificador = identificadorResult.value;
    
    // 3. Validar safe unlink (no es el único verificado)
    const safeCheck = await this.validateSafeUnlink(equinoId, identificador);
    if (safeCheck.isFailure) {
      return Result.fail(safeCheck.error);
    }
    
    // 4. Optimistic locking check
    const versionCheck = await this.versionManager.checkVersion(
      identificador,
      await this.identificadorRepo.getVersion(identificadorId)
    );
    if (versionCheck.isFailure) {
      return Result.fail(versionCheck.error);
    }
    
    // 5. Ejecutar soft delete en transacción ACID
    return this.uow.execute(async (tx) => {
      // Marcar como desvinculado
      identificador.desvincular(justificacion);
      
      // Registrar en historial (append-only)
      const historial = HistorialIdentificadores.crear(
        'Desvinculacion',
        identificador.toJSON(),
        { deletedAt: new Date(), activo: false },
        justificacion.texto,
        actor.did,
        equinoId,
        identificadorId
      );
      
      await this.identificadorRepo.save(identificador, tx);
      await this.historialRepo.save(historial, tx);
      
      // Emitir evento
      this.eventPublisher.publish(new IdentificadorDesvinculado({
        equinoId,
        identificadorId,
        tipo: identificador.tipo,
        valor: identificador.valor,
        justificacion: justificacion,
        actorDID: actor.did,
        timestamp: new Date(),
      }));
      
      return Result.ok(undefined);
    });
  }
  
  private async validateSafeUnlink(
    equinoId: UUID,
    identificador: Identificador
  ): Promise<Result<void, Error>> {
    // Verificar que no sea el único identificador verificado
    const verificados = await this.identificadorRepo.findVerificadosByEquinoId(equinoId);
    
    if (verificados.length === 1 && verificados[0].id === identificador.id) {
      return Result.fail(new UnsafeUnlinkError(
        'No se puede desvincular el único identificador verificado del equino'
      ));
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 8. Seguridad del CRUD Lifecycle

### 8.1. Seguridad por Operación CRUD

| Operación | Amenazas Principales | Controles Específicos |
|-----------|---------------------|----------------------|
| **Vincular (Create)** | Duplicados, formato inválido, suplantación regulatoria | Validación de formato, unicidad global, integración UMA-05, mTLS con SENASA/Stud Book/FEI |
| **Verificar (Update estado)** | Suplantación de organismo, falsificación de verificación | mTLS, payload signing, circuit breakers, validación de respuesta |
| **Actualizar (Update datos)** | Mass assignment, modificación no autorizada | DTOs estrictos, validación de campos permitidos, optimistic locking |
| **Desvincular (Soft Delete)** | Unsafe unlink, justificación insuficiente, repudiación | Validación de único ID verificado, justificación mín 50 chars, firma PQC en evento |
| **Re-verificar (Update periódico)** | Job scheduler comprometido, re-verificación no ejecutada | Distributed locks, autenticación del scheduler, alertas de fallo |
| **Consultar Historial (Read)** | Fuga de justificaciones, acceso no autorizado | Publication firewall, RLS, masking de PII |

### 8.2. Matriz de Controles por Operación

| Control | Vincular | Verificar | Actualizar | Desvincular | Re-verificar | Consultar |
|---------|:--------:|:---------:|:----------:|:-----------:|:------------:|:---------:|
| **Autenticación (OAuth 2.0 + MFA)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Autorización (RBAC + ABAC)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Validación de Propiedad (HITO)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Validación de Formato** | ✅ | ✅ | ✅ | — | ✅ | — |
| **Verificación de Unicidad** | ✅ | — | — | — | — | — |
| **Detección de Duplicados (UMA-05)** | ✅ | — | — | — | — | — |
| **Validación Regulatoria (SENASA/Stud Book/FEI)** | ✅ | ✅ | — | — | ✅ | — |
| **Optimistic Locking** | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **State Machine Validation** | — | ✅ | — | — | ✅ | — |
| **Safe Unlink Validation** | — | — | — | ✅ | — | — |
| **Justificación Obligatoria** | — | — | ✅ | ✅ | — | — |
| **Append-Only History** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Firma PQC del Evento** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Notificación a Organismos** | ✅ | — | — | ✅ | — | — |
| **Publication Firewall** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RLS (Multi-tenancy)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Circuit Breaker** | ✅ | ✅ | — | — | ✅ | — |
| **Fallback Graceful** | ✅ | ✅ | — | — | ✅ | — |

---

## 9. Seguridad en Integraciones Regulatorias

### 9.1. Matriz de Seguridad de Integraciones

| Integración | Protocolo | Autenticación | Cifrado | Controles Adicionales |
|-------------|-----------|---------------|---------|----------------------|
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **Stud Books** | HTTPS REST | API Key + mTLS | TLS 1.3 | Payload signing, Rate limiting, Circuit breaker |
| **FEI** | HTTPS REST | API Key + OAuth 2.0 | TLS 1.3 | Payload signing, Circuit breaker |
| **UMA-05** | Event-driven + REST | mTLS + JWT | TLS 1.3 | ML model integrity check, threshold configurable |
| **Job Scheduler** | REST interno | JWT + mTLS | TLS 1.3 | Distributed locks, authentication, audit trail |

### 9.2. Manejo de Fallos de Integración (Resiliencia como Seguridad)

```typescript
// infrastructure/adapters/senasa-regulatory.validator.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class SENASARegulatoryValidator implements IRegulatoryValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly senasaClient: SENASAHttpClient,
    private readonly redisClient: RedisClient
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

### 9.3. Seguridad del Job Scheduler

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

## 10. Estrategia de Pruebas de Penetración (Pentesting)

### 10.1. Enfoque de Testing

| Fase | Descripción | Herramientas | Frecuencia |
|------|-------------|--------------|------------|
| **SAST** | Análisis estático de código | SonarQube, Semgrep | Cada PR |
| **DAST API** | Análisis dinámico de API | OWASP ZAP, Burp Suite | Cada deploy a staging |
| **SCA** | Análisis de dependencias | Snyk, Dependabot | Cada PR + semanal |
| **Pentesting Manual** | Pruebas de penetración manuales | Custom scripts, Burp Pro | Anual + post-cambios críticos |
| **Chaos Engineering** | Pruebas de resiliencia regulatoria | Gremlin, Chaos Monkey | Trimestral |

### 10.2. Casos de Prueba Específicos para UC04 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC04 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar desvincular identificador de equino de otro tenant. | 403 Forbidden (RLS). |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para actualizar identificador. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `estado_verificacion: "Verificado"` en el body de actualización. | Campo ignorado (DTO estricto). |
| **API4** | Unrestricted Resource Consumption | Flood de requests de re-verificación al mismo identificador. | 429 Too Many Requests (Rate Limit). |
| **API5** | Broken Function Level Authorization | Intentar desvincular con rol `uma:identificador:read`. | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar desvinculaciones para evadir justificaciones. | Bloqueado por validación de justificación + rate limiting. |
| **API7** | Server Side Request Forgery (SSRF) | Inyectar URL maliciosa en `organismo_certificador.api_endpoint`. | Validación de allowlist de dominios. |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check con detalles de BD. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada para gestionar identificadores. | 410 Gone. |
| **API10** | Unsafe Consumption of APIs | SENASA API comprometida devuelve payload malicioso. | Validación de schema + firma de payload. |

### 10.3. Casos de Prueba Específicos CRUD

| Operación | Caso de Prueba | Resultado Esperado |
|-----------|----------------|-------------------|
| **Vincular** | Intentar vincular microchip con checksum Luhn inválido. | 400 Bad Request (Formato inválido). |
| **Vincular** | Intentar vincular identificador duplicado (mismo tipo+valor). | 409 Conflict (Duplicado). |
| **Vincular** | Intentar vincular con SENASA caído (timeout > 2s). | 201 Created con flag `pending_verification`. |
| **Verificar** | Intentar verificar con organismo no válido. | 400 Bad Request (Organismo inválido). |
| **Actualizar** | Intentar actualizar campo no permitido (ej: `tipo`). | 400 Bad Request (Campo no permitido). |
| **Actualizar** | Intentar actualizar con versión incorrecta (optimistic locking). | 409 Conflict (Optimistic locking). |
| **Desvincular** | Intentar desvincular el único identificador verificado. | 422 Unprocessable Entity (Unsafe unlink). |
| **Desvincular** | Intentar desvincular con justificación < 50 caracteres. | 400 Bad Request (Justificación insuficiente). |
| **Desvincular** | Intentar modificar `historial_identificadores` directamente. | ERROR SQL (Append-only trigger). |
| **Re-verificar** | Intentar re-verificar identificador no verificado. | 400 Bad Request (No verificado). |
| **Consultar** | Intentar consultar historial de equino de otro tenant. | 403 Forbidden (RLS). |

---

## 11. Gestión de Incidentes y Respuesta

### 11.1. Playbook de Incidentes para UC04

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Bypass de validación de desvinculación detectado** | 🔴 Crítica | < 1 hora | 1. Revertir transacción (si es posible). 2. Bloquear identificador. 3. Notificar a Legal Counsel. 4. Auditoría forense. | CISO + Legal |
| **Compromiso de credenciales de SENASA/Stud Book/FEI** | 🔴 Crítica | < 1 hora | 1. Rotar API Keys y certificados mTLS. 2. Revocar accesos. 3. Auditar verificaciones recientes. | Security Engineer |
| **Modificación de `historial_identificadores`** | 🔴 Crítica | < 1 hora | 1. Aislar instancia de BD. 2. Restaurar desde backup inmutable. 3. Investigar vector de ataque. | DBA Lead + CISO |
| **Fuga de justificaciones de desvinculación** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla de historial. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. | DPO + Security |
| **Fuga de valores completos de microchips en perfil público** | 🟠 Alta | < 4 horas | 1. Corregir vista pública inmediatamente. 2. Notificar a propietarios afectados. 3. Auditoría de accesos. | DPO + Security |
| **Ataque DDoS a endpoint de re-verificación** | 🟠 Alta | < 15 min | 1. Activar WAF rules. 2. Escalar rate limiting. 3. Habilitar CAPTCHA si aplica. | SRE Lead |
| **Job Scheduler comprometido ejecuta re-verificaciones masivas** | 🔴 Crítica | < 30 min | 1. Detener job inmediatamente. 2. Rotar credenciales del scheduler. 3. Auditar re-verificaciones ejecutadas. | Security Engineer |
| **Circuit breaker de SENASA permanentemente abierto** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Reset manual del circuit breaker. 3. Ejecutar job de reconciliación. | Integration Lead |
| **Optimistic locking failures masivos** | 🟡 Media | < 1 hora | 1. Investigar causa (¿ataque o bug?). 2. Ajustar timeouts. 3. Notificar a usuarios afectados. | Architect |
| **Estado de verificación modificado sin evento correspondiente** | 🟠 Alta | < 2 horas | 1. Auditar tabla `historial_identificadores`. 2. Corregir estado si es necesario. 3. Investigar vector de ataque. | Security Engineer |

### 11.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Intentos de bypass de desvinculación segura** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Fallos de validación regulatoria (SENASA/Stud Book/FEI)** | > 20% en 5 min | Slack #security-alerts | Activar Circuit Breaker |
| **Modificaciones a tablas append-only** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de transacción + alerta DBA |
| **Optimistic Locking failures** | > 10 / min por identificador | Slack #security-alerts | Rate limiting agresivo |
| **Accesos no autorizados a `historial_identificadores`** | > 50 / min | PagerDuty (P2) | Bloqueo de IP + rotación de tokens |
| **Job Scheduler ejecuciones fuera de horario** | > 0 (cualquier detección) | PagerDuty (P1) | Detener job + auditoría |
| **Circuit breaker abiertos persistentes** | > 1 hora | Slack #ops-alerts | Notificar a Integration Lead |
| **Fugas de justificaciones en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Re-verificaciones masivas no programadas** | > 1000 / hora | PagerDuty (P1) | Detener job + investigación |
| **Transiciones de estado inválidas** | > 0 (cualquier detección) | PagerDuty (P2) | Bloqueo + auditoría |

---

## 12. ADRs de Seguridad

### 12.1. ADR-SEC-UC04-001: Append-Only Enforcement a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** El historial de identificadores es crítico para el audit trail legal. Un atacante con acceso de escritura a la BD podría alterar el historial.
- **Decisión:** Implementar triggers de base de datos que prevengan explícitamente operaciones UPDATE y DELETE en tablas de auditoría (`historial_identificadores`).
- **Consecuencias:**
  - ✅ Inmutabilidad garantizada a nivel de storage.
  - ✅ Compliance con ISO 27001 A.12.4 y SOC 2.
  - ⚠️ Imposibilidad de corregir errores de datos sin proceso formal de enmienda (insertar nueva fila correctiva).
  - ⚠️ Requiere permisos de DBA elevados para mantenimiento.

### 12.2. ADR-SEC-UC04-002: Optimistic Locking para Prevención de Race Conditions en CRUD

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores (Coordinador, Veterinario, Sistema automático) podrían intentar modificar el mismo identificador simultáneamente.
- **Decisión:** Implementar optimistic locking usando el campo `version` en el entity `Identificador`. Rechazar la transacción si la versión ha cambiado desde la lectura.
- **Consecuencias:**
  - ✅ Prevención de pérdida de actualizaciones (Lost Update Problem).
  - ✅ Mejor performance que pessimistic locking (sin bloqueos de BD).
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 12.3. ADR-SEC-UC04-003: Mutual TLS (mTLS) para Todas las Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Book y FEI manejan datos sensibles y decisiones legales. La autenticación solo por API Key es insuficiente.
- **Decisión:** Requerir mTLS (certificados X.509 mutuos) para todas las comunicaciones con sistemas regulatorios externos.
- **Consecuencias:**
  - ✅ Autenticación fuerte de ambos extremos.
  - ✅ Cifrado de datos en tránsito de extremo a extremo.
  - ✅ Prevención de ataques MitM y spoofing de APIs.
  - ⚠️ Complejidad de gestión de ciclo de vida de certificados.
  - ⚠️ Requiere coordinación con entidades externas para intercambio de certificados.

### 12.4. ADR-SEC-UC04-004: Fail-Closed para Desvinculación, Fail-Open con Flag para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** Si la validación de desvinculación segura falla, no se puede permitir la operación (riesgo de integridad). Si SENASA/Stud Book/FEI no responden, se puede permitir la vinculación pero marcándola como "pendiente de verificación" (riesgo operativo).
- **Decisión:** Implementar política de seguridad diferenciada: Fail-Closed para desvinculación, Fail-Open con flagging para validación regulatoria.
- **Consecuencias:**
  - ✅ Protección de integridad máxima (no se desvincula sin validación completa).
  - ✅ Continuidad operativa (no se bloquea la vinculación por caída de APIs externas).
  - ⚠️ Requiere job de reconciliación para vinculaciones "pending_verification".
  - ⚠️ Complejidad de estados intermedios en el dominio.

### 12.5. ADR-SEC-UC04-005: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs regulatorias pueden fallar repetidamente, causando cascading failures en el sistema.
- **Decisión:** Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para SENASA, Stud Book y FEI.
- **Consecuencias:**
  - ✅ Prevención de cascading failures.
  - ✅ Estado compartido entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de estado si Redis cae.
  - ⚠️ Necesita fallback a estado por defecto.

### 12.6. ADR-SEC-UC04-006: Publication Firewall con Data Masking para Perfiles Públicos

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de identificadores no deben revelar valores completos de microchips ni detalles de auditoría.
- **Decisión:** Crear vistas SQL con data masking para perfiles públicos, con grants específicos.
- **Consecuencias:**
  - ✅ Privacidad de datos sensibles.
  - ✅ Cumplimiento de GDPR Art. 25.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de mantenimiento de vistas.
  - ⚠️ Requiere documentación clara de masking.
  - ⚠️ Necesita testing de vistas.

### 12.7. ADR-SEC-UC04-007: Distributed Locks para Job Scheduler

- **Estado**: ✅ Accepted
- **Contexto:** El Job Scheduler de re-verificación periódica podría ejecutarse múltiples veces simultáneamente en un entorno distribuido.
- **Decisión:** Implementar distributed locks en Redis con TTL de 1 hora para prevenir ejecución duplicada.
- **Consecuencias:**
  - ✅ Prevención de ejecución duplicada.
  - ✅ Coordinación entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de lock si Redis cae.
  - ⚠️ Necesita monitoring de locks.

### 12.8. ADR-SEC-UC04-008: Justificación Sanitization en Respuestas de Error

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones de desvinculación pueden contener información sensible que no debe exponerse en respuestas de error.
- **Decisión:** Nunca incluir el texto completo de la justificación en respuestas de error. Solo retornar códigos de error genéricos.
- **Consecuencias:**
  - ✅ Privacidad de justificaciones.
  - ✅ Cumplimiento de GDPR Art. 25.
  - ✅ Prevención de fuga de información.
  - ⚠️ Menos información para debugging.
  - ⚠️ Requiere documentación clara de códigos de error.
  - ⚠️ Necesita logging interno seguro.

---

## 13. Riesgos Residuales Específicos

### 13.1. Registro de Riesgos Residuales

| ID | Riesgo Residual | Descripción | Probabilidad | Impacto | Score | Plan de Contingencia | Owner |
|----|-----------------|-------------|--------------|---------|-------|----------------------|-------|
| **RR-UC04-001** | **Compromiso de Credenciales Regulatorias** | Un atacante obtiene las API Keys o certificados mTLS de SENASA/Stud Book/FEI. | Baja | Crítico | **8.0** | Rotación inmediata de credenciales. Auditoría de todas las verificaciones recientes. Notificación a entidades externas. | CISO |
| **RR-UC04-002** | **Fallo en Triggers Append-Only** | Un bug en PostgreSQL o un admin con privilegios elevados desactiva los triggers de inmutabilidad. | Muy Baja | Crítico | **7.5** | Monitoreo de cambios en schema de BD. Alertas de actividad de superusuarios. Backups inmutables en S3 WORM. | DBA Lead + SRE |
| **RR-UC04-003** | **Race Condition en Optimistic Locking** | Múltiples actores modifican el mismo identificador simultáneamente causando conflictos frecuentes. | Media | Medio | **6.0** | Rate limiting per identificador. Retry automático con backoff. Notificación al usuario. | Architect |
| **RR-UC04-004** | **Job Scheduler Comprometido** | Un atacante obtiene acceso al Job Scheduler y ejecuta re-verificaciones masivas no autorizadas. | Baja | Alto | **7.0** | Distributed locks. Autenticación del scheduler. Auditoría de ejecuciones. | Security Engineer |
| **RR-UC04-005** | **Ataque al Modelo ML de UMA-05** | Un atacante envenena el modelo de detección de duplicados de UMA-05 para generar falsos positivos/negativos. | Muy Baja | Crítico | **6.0** | Validación de integridad del modelo. Threshold configurable. Revisión manual de casos críticos. | ML Engineer + Security |
| **RR-UC04-006** | **Fuga de Justificaciones en Logs** | Las justificaciones de desvinculación se filtran en logs no sanitizados. | Media | Alto | **7.5** | Sanitización automática de logs. Auditoría de accesos a logs. Rotación de claves de cifrado. | Security Engineer + DPO |
| **RR-UC04-007** | **Circuit Breaker Permanentemente Abierto** | El circuit breaker de SENASA/Stud Book/FEI queda abierto indefinidamente por fallos persistentes. | Media | Medio | **6.0** | Monitoring de estado de circuit breakers. Reset manual. Job de reconciliación. | Integration Lead |
| **RR-UC04-008** | **Desvinculación Accidental por Bug** | Un bug en el código permite desvincular identificadores sin validación de seguridad. | Baja | Crítico | **7.0** | Testing exhaustivo. Code review. Validación a nivel de BD (triggers). | QA Lead + Architect |

---

## 14. Referencias Cruzadas

### 14.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos de seguridad (RS-UMA-04-XXX) |
| `06_API_Contract_OpenAPI.md` | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` | Append-only tables, RLS, triggers, optimistic locking |

### 14.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Compliance_Framework.md` | ISO 11784/11785, UELN, SENASA, FEI, GDPR, Ley 14.346 |

### 14.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **STRIDE** | Microsoft | https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats | Análisis de amenazas |
| **LINDDUN** | KU Leuven | https://linddun.org/ | Análisis de privacidad |
| **DREAD** | Microsoft | https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc163292(v=msdn.10) | Priorización de riesgos |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **NIST SP 800-30** | NIST | https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final | Risk Assessment |
| **ISO 27005** | ISO | https://www.iso.org/standard/75281.html | Information Security Risk Management |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **FEI Regulations** | FEI | https://inside.fei.org/ | Competiciones ecuestres |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/ | Privacy by Design |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Seguridad de identidad descentralizada |

---

## 15. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-16 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (30 amenazas), LINDDUN (8 amenazas), DREAD (scoring), controles de mitigación (Append-Only, Optimistic Locking, mTLS, Circuit Breakers, Publication Firewall, Distributed Locks), estrategia de pentesting API, gestión de incidentes CRUD, 8 ADRs de seguridad y 8 riesgos residuales |

---

## 16. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo D:** DREAD Scoring Matrix
- **Anexo E:** OWASP API Security Checklist for UC04
- **Anexo F:** Incident Response Playbook (PDF)
- **Anexo G:** Append-Only Triggers SQL Scripts
- **Anexo H:** Optimistic Locking Implementation Guide
- **Anexo I:** mTLS Configuration Guide for Regulatory APIs
- **Anexo J:** Circuit Breaker Configuration Guide
- **Anexo K:** Publication Firewall SQL Views
- **Anexo L:** Distributed Locks Implementation Guide
- **Anexo M:** STRIDE Methodology Guide (Microsoft)
- **Anexo N:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo O:** OWASP API Security Top 10 Documentation
- **Anexo P:** ISO 11784/11785 - Microchips de Animales
- **Anexo Q:** UELN Standard (WAHO)
- **Anexo R:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo S:** FEI Regulations
- **Anexo T:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo U:** GDPR Art. 25 - Privacy by Design Guidelines
- **Anexo V:** W3C DID Core Security Considerations

---

<div align="center">
<i>馬 — "Caballo" — Seguridad, integridad CRUD y compliance regulatorio como pilares de la gestión de identificadores en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-04 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-04. Acceso obligatorio para CISO, Security Architects, Legal Counsel, Compliance Officers y DPOs.</i>
</div>