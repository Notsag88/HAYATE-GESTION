# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs, Ethics Board y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP API Security Top 10, NIST SP 800-30, ISO 27005, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías de Análisis de Amenazas](#2-metodologías-de-análisis-de-amenazas)
- [3. Superficie de Ataque y Límites de Confianza](#3-superficie-de-ataque-y-límites-de-confianza)
- [4. Análisis de Amenazas STRIDE](#4-análisis-de-amenazas-stride)
- [5. Análisis de Amenazas OWASP API Security Top 10](#5-análisis-de-amenazas-owasp-api-security-top-10)
- [6. Análisis de Privacidad LINDDUN](#6-análisis-de-privacidad-linddun)
- [7. Matriz de Riesgos DREAD](#7-matriz-de-riesgos-dread)
- [8. Controles de Seguridad y Mitigaciones](#8-controles-de-seguridad-y-mitigaciones)
- [9. Seguridad del Migration Lifecycle](#9-seguridad-del-migration-lifecycle)
- [10. Seguridad del Async Processing Lifecycle](#10-seguridad-del-async-processing-lifecycle)
- [11. Seguridad del Rollback Lifecycle](#11-seguridad-del-rollback-lifecycle)
- [12. Seguridad de Scripts Custom](#12-seguridad-de-scripts-custom)
- [13. Seguridad en Integraciones Regulatorias](#13-seguridad-en-integraciones-regulatorias)
- [14. Estrategia de Pruebas de Penetración (Pentesting)](#14-estrategia-de-pruebas-de-penetración-pentesting)
- [15. Gestión de Incidentes y Respuesta](#15-gestión-de-incidentes-y-respuesta)
- [16. ADRs de Seguridad](#16-adrs-de-seguridad)
- [17. Riesgos Residuales Específicos](#17-riesgos-residuales-específicos)
- [18. Referencias Cruzadas](#18-referencias-cruzadas)
- [19. Historial de Cambios](#19-historial-de-cambios)
- [20. Anexos](#20-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Security Threats** presenta el análisis exhaustivo de amenazas para el caso de uso **UMA-07: Importación Masiva de Equinos Legacy**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento), UC07 implica una **operación de migración masiva con certificación legal** con particularidades críticas desde el punto de vista de seguridad y privacidad:

- **Importación masiva** de miles/millones de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Mapeo configurable** de campos legacy al esquema HAYATE
- **Transformación de datos** legacy con validación masiva
- **Detección de duplicados en bulk** con integración UMA-05
- **Asignación automática de IDs** en bulk con integración UMA-04
- **Procesamiento asíncrono** con jobs en cola y dashboard de progreso
- **Rollback transaccional** completo en caso de errores críticos
- **Modo dry-run** para validación previa sin persistir cambios
- **Transformación custom** con scripts configurables en sandbox
- **Resolución asistida** de datos inconsistentes
- **Checkpointing** para recovery ante fallos
- **Protección especial** para datos legacy (GDPR Art. 25) con cifrado AES-256-GCM
- **Integración bidireccional** con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados)
- **Fallback graceful** a validación manual, notificación diferida y certificado temporal
- **Notificaciones a organismos regulatorios** (SENASA, stud books)
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos de la migración masiva y procesamiento asíncrono
2. **Evaluar riesgos** de integridad del audit trail, scripts custom, archivos legacy y datos transformados
3. **Definir controles técnicos** para APIs regulatorias, circuit breakers y append-only enforcement
4. **Garantizar compliance** con ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25
5. **Servir como input** para el Threat Model global y equipos de Legal/Compliance/DPO
6. **Documentar estrategias** de fallback graceful y reconciliación
7. **Proteger datos legacy** contra accesos no autorizados (GDPR Art. 25)
8. **Proteger scripts custom** contra ejecución maliciosa
9. **Proteger procesamiento masivo** contra ataques de denegación de servicio
10. **Proteger checkpoints** contra manipulación
11. **Proteger rollback** contra ejecución no autorizada
12. **Proteger integración** con UMA-03/04/05

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque de migración** (archivo, mapeo, transformación, validación, procesamiento, rollback)
- ✅ **Límites de confianza transaccionales** (Unit of Work, ACID boundaries, optimistic locking)
- ✅ **Análisis STRIDE** completo (35 amenazas específicas de UC07)
- ✅ **Análisis OWASP API Security Top 10** (14 amenazas específicas de API)
- ✅ **Análisis LINDDUN** para privacidad de datos legacy, scripts y consentimientos
- ✅ **Matriz DREAD** para priorización de riesgos
- ✅ **Controles de mitigación** (mTLS, Append-Only triggers, Optimistic Locking, Circuit Breakers, ZKP, AES-256-GCM, PQC, Sandbox)
- ✅ **Estrategia de Pentesting** (OWASP API Security Top 10 + migración + async + rollback)
- ✅ **Playbooks de incidentes** regulatorios, legales, éticos y de scripts custom
- ✅ **10 ADRs de seguridad** y **15 riesgos residuales**

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad e Integridad CRUD+Migration+Async+Rollback)

| Amenaza | Descripción | Ejemplo en UC07 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de APIs regulatorias, stud books o laboratorios DNA | Atacante intercepta y falsifica respuesta de stud book o SENASA. |
| **T**ampering | Alteración del audit trail, scripts custom, checkpoints o datos legacy | Modificar `importacion_logs` para ocultar una transformación, o alterar `transformaciones_custom.script`. |
| **R**epudiation | Negación de una importación, transformación o rollback | El DMS niega haber subido un archivo; el Admin niega haber aprobado un rollback. |
| **I**nformation Disclosure | Fuga de datos legacy, scripts custom, checkpoints o datos transformados | Revelar públicamente datos legacy sin consentimiento, o filtrar scripts custom. |
| **D**enial of Service (DoS) | Bloqueo de la migración, procesamiento asíncrono o rollback | Flood de requests para agotar locks de optimistic locking, o saturar job scheduler. |
| **E**levation of Privilege | Bypass de validaciones de archivo, mapeo, transformación o rollback | Forzar la ejecución de una importación sin validación de archivo. |

### 2.2. OWASP API Security Top 10 (Amenazas Específicas de API)

| # | Amenaza API | Descripción | Ejemplo en UC07 |
|---|-------------|-------------|-----------------|
| **API1** | **Broken Object Level Authorization (BOLA)** | Acceso a importaciones de otro tenant | Atacante consulta importación de otro santuario. |
| **API2** | **Broken Authentication** | Robo de tokens o sesiones | Atacante usa token expirado para iniciar importación. |
| **API3** | **Broken Object Property Level Authorization** | Mass assignment en campos protegidos | Inyectar `estado: 'Completada'` en request de importación. |
| **API4** | **Unrestricted Resource Consumption** | Agotamiento de recursos por archivos grandes | Flood de archivos de 10GB para agotar storage. |
| **API5** | **Broken Function Level Authorization** | Acceso a funciones de rollback sin permisos | Coordinador ejecuta rollback sin rol adecuado. |
| **API6** | **Unrestricted Access to Sensitive Business Flows** | Automatización de importaciones masivas | Bot ejecuta miles de importaciones falsas. |
| **API7** | **Server Side Request Forgery (SSRF)** | Inyección de URLs maliciosas en callbacks | Inyectar URL interna en `callback_url` de SENASA. |
| **API8** | **Security Misconfiguration** | Configuración incorrecta de sandbox | Sandbox deshabilitado para scripts custom. |
| **API9** | **Improper Inventory Management** | Uso de APIs deprecadas | Usar versión antigua de API SENASA. |
| **API10** | **Unsafe Consumption of APIs** | Consumo inseguro de APIs de stud books/SENASA | No validar schema de respuesta de stud book. |

### 2.3. LINDDUN (Privacidad de Datos Legacy, Scripts y Consentimientos)

| Amenaza | Descripción | Ejemplo en UC07 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de datos legacy con equinos específicos | Cruzar datos legacy para identificar equinos en diferentes santuarios. |
| **I**dentifiability | Identificación del DMS que ejecutó la importación | Actor DID en `audit_entries`. |
| **N**on-repudiation | Imposibilidad de negar (Privacidad) | Obligar al DMS a revelar su identidad para ejecutar importación. |
| **D**etectability | Detección de patrones de migración | Monitorizar la cola de importaciones para inferir operativos masivos. |
| **D**isclosure | Revelación de datos legacy o scripts custom | Exponer el texto completo de scripts custom. |
| **U**nawareness | Falta de conciencia | El DMS no sabe que sus datos legacy fueron procesados. |
| **N**on-compliance | Incumplimiento de retención del audit trail | Eliminar entradas de `importacion_logs` violando append-only. |

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```plantuml
@startuml UC07_Trust_Boundaries
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Límites de Confianza y Superficie de Ataque — UC07 (疾風)

rectangle "🖥️ Zona de Cliente (No Confiable)" as Client {
    actor "Actor Malicioso\n(DMS/Admin/Validador)" as Attacker
    rectangle "WebForm / MobileApp" as App
}

rectangle "🛡️ Zona Semi-Confiable (API Gateway / DMZ)" as DMZ {
    rectangle "API Gateway\n(WAF, Rate Limiting)" as Gateway
}

rectangle "🔒 Zona Confiable (Red Interna / VPC)" as Internal {
    rectangle "UMA Engine\n(Importación + Transformación + Validación)" as UMA
    rectangle "Migration Services\n(Parseo + Transformación)" as Migration
    rectangle "Job Services\n(Async Processing)" as Jobs
    rectangle "Checkpoint Services\n(Recovery)" as Checkpoint
    rectangle "PostgreSQL\n(ACID, Append-Only, Optimistic Locking)" as DB
    rectangle "Redis\n(Cache, Circuit Breakers, Locks, Checkpoints)" as Redis
    rectangle "Sandbox\n(Scripts Custom)" as Sandbox
}

rectangle "🌐 Zona de Integraciones Regulatorias (Extranet/Internet)" as External {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book APIs" as StudBooks
    rectangle "UMA-03" as UMA03
    rectangle "UMA-04" as UMA04
    rectangle "UMA-05" as UMA05
}

rectangle "🔐 Zona Criptográfica (KIZUSHI + S3 WORM)" as Crypto {
    rectangle "KIZUSHI\n(PQC + LTV)" as KIZUSHI
    rectangle "S3 WORM\n(Archivos Legacy + Scripts + LTV)" as S3
}

' Trust Boundaries
Client -[hidden]- DMZ : "🚧 1: TLS 1.3 + JWT"
DMZ -[hidden]- Internal : "🚧 2: mTLS + Internal Auth"
Internal -[hidden]- External : "🚧 3: mTLS + Payload Signing"
Internal -[hidden]- Crypto : "🚧 4: mTLS + PQC Signatures"

Attacker --> App : "1. Mass Assignment\n2. BOLA\n3. Legacy Data Theft\n4. Script Injection\n5. Checkpoint Manipulation\n6. Rollback Abuse"
App --> Gateway : "HTTPS Request"
Gateway --> UMA : "Validated Command"
UMA --> DB : "SQL (Unit of Work + Optimistic Locking)"
UMA --> Redis : "Circuit Breaker State\nOptimistic Lock Check\nDistributed Locks\nCheckpoints"

Migration --> Sandbox : "5. Script Execution"
Sandbox --> Migration : "Transformed Data"

Jobs --> Redis : "Queue Management"
Checkpoint --> Redis : "Checkpoint Storage"

UMA --> UMA03 : "7. Regularization Spoofing"
UMA --> UMA04 : "8. ID Assignment Spoofing"
UMA --> UMA05 : "9. Duplicate Detection Spoofing"
UMA --> SENASA : "10. Notification Spoofing"
UMA --> StudBooks : "11. Notification Spoofing"
UMA --> KIZUSHI : "12. Audit Tampering\n13. LTV Manipulation"

note right of Boundary 3
  **Controles Regulatorios:**
  - mTLS obligatorio
  - Firma de payloads
  - Nonce para Replay
  - Circuit Breakers
  - Fallback graceful
end note

note right of Boundary 4
  **Controles Criptográficos:**
  - PQC signatures (ML-DSA-65)
  - LTV Archive
  - WORM storage
  - Certificate pinning
end note

note right of DB
  **Integridad CRUD+Migration+Async+Rollback:**
  - Append-only triggers
  - Optimistic locking
  - State transition validation
  - Soft delete (no hard delete)
  - Legacy encryption triggers
  - Script encryption triggers
end note

note right of Sandbox
  **Seguridad de Scripts Custom:**
  - Aislamiento de ejecución
  - Validación de sintaxis
  - Timeouts estrictos
  - Memory limits
  - Allowed modules
end note

@enduml
```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **Tabla `importacion_logs`** | Integridad | 🔴 Crítica | Pérdida de audit trail legal, incumplimiento ISO 27001/SOC 2. |
| **Tabla `archivos_legacy`** | Privacidad | 🔴 Crítica | Fuga de datos legacy, violación de GDPR Art. 25. |
| **Tabla `transformaciones_custom`** | Integridad | 🔴 Crítica | Ejecución de scripts maliciosos, compromiso de datos. |
| **Tabla `checkpoints_importacion`** | Integridad | 🟠 Alta | Manipulación de recovery points, pérdida de progreso. |
| **Tabla `importaciones`** | Integridad | 🟠 Alta | Registros falsos de importaciones. |
| **Tabla `mapeo_campos`** | Integridad | 🟠 Alta | Mapeos incorrectos, transformación errónea. |
| **Tabla `equinos_importados`** | Integridad | 🟠 Alta | Equinos importados falsos. |
| **Credenciales APIs Regulatorias** | Acceso | 🔴 Crítica | Falsificación de validaciones de stud books/SENASA. |
| **Claves de Firma PQC (KIZUSHI)** | Criptografía | 🔴 Crítica | Falsificación de eventos de importación, invalidez legal. |
| **Claves de Cifrado Legacy** | Criptografía | 🔴 Crítica | Acceso a datos legacy sin consentimiento. |
| **Claves de Cifrado Scripts** | Criptografía | 🔴 Crítica | Acceso a scripts custom sin autorización. |
| **LTV Archives en S3 WORM** | Integridad | 🔴 Crítica | Pérdida de validez legal de reportes. |
| **Circuit Breaker State** | Resiliencia | 🟠 Alta | Cascading failures, degradación de servicio. |
| **Distributed Locks** | Concurrencia | 🟠 Alta | Ejecución duplicada de jobs, race conditions. |
| **Sandbox Environment** | Seguridad | 🔴 Crítica | Ejecución de código malicioso, escape de sandbox. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC07

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-----------|---------|---------------------|------------------|---------|------|-------|--------|
| **T-UC07-001** | **Spoofing** | Suplantación de respuesta de Stud Book API | UMA05Integration | DNS Spoofing / MitM en API stud book | Alto | Baja | **8.5** | Mitigado |
| **T-UC07-002** | **Spoofing** | Suplantación de respuesta de SENASA API | NotificationService | DNS Spoofing / MitM en API SENASA | Alto | Baja | **8.5** | Mitigado |
| **T-UC07-003** | **Spoofing** | Suplantación de respuesta de UMA-04 | UMA04Integration | DNS Spoofing / MitM en API UMA-04 | Alto | Baja | **8.5** | Mitigado |
| **T-UC07-004** | **Tampering** | Modificación de `importacion_logs` (borrar registro) | PostgreSQL | Acceso directo a BD o inyección SQL | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC07-005** | **Tampering** | Alteración del campo `version` para bypass de optimistic locking | Importacion Entity | Inyección en el proceso de versionado | Alto | Baja | **8.0** | Mitigado |
| **T-UC07-006** | **Tampering** | Modificación de `transformaciones_custom.script` | TransformacionCustom Entity | Acceso a BD o manipulación de artifact | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC07-007** | **Tampering** | Alteración de `archivos_legacy.datos_cifrados` | ArchivoImportacion Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC07-008** | **Tampering** | Modificación de `checkpoints_importacion` | CheckpointImportacion Entity | Acceso a Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC07-009** | **Tampering** | Alteración del estado de circuit breaker en Redis | CircuitBreaker | Acceso no autorizado a Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC07-010** | **Tampering** | Manipulación de jobs en Redis | Job Scheduler | Acceso no autorizado a Redis | Alto | Media | **8.5** | Mitigado |
| **T-UC07-011** | **Tampering** | Modificación de `mapeo_campos` para alterar transformación | MapeoCampos Entity | Inyección SQL o manipulación de API | Alto | Baja | **8.0** | Mitigado |
| **T-UC07-012** | **Repudiation** | Negación de la importación por parte del DMS | Importacion Entity | Falta de firma PQC en el registro | Medio | Media | **7.0** | Mitigado |
| **T-UC07-013** | **Repudiation** | Negación de la ejecución de script custom | TransformacionCustom Entity | Falta de firma del DMS | Alto | Baja | **8.0** | Mitigado |
| **T-UC07-014** | **Repudiation** | Negación del rollback por parte del Admin | RollbackManager | Falta de firma del Admin | Crítico | Baja | **9.0** | Mitigado |
| **T-UC07-015** | **Info Disclosure** | Fuga del valor completo del checksum en perfil público | OMOTE / Publication Firewall | Query no autorizada a vista pública | Alto | Media | **8.0** | Mitigado |
| **T-UC07-016** | **Info Disclosure** | Fuga de datos legacy cifrados | ArchivoImportacion Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC07-017** | **Info Disclosure** | Revelación de scripts custom en logs | TransformacionCustom Entity | Logs no sanitizados en errores de API | Alto | Media | **8.0** | Mitigado |
| **T-UC07-018** | **Info Disclosure** | Fuga de checkpoints | CheckpointImportacion Entity | Acceso no autorizado a Redis | Alto | Media | **8.0** | Mitigado |
| **T-UC07-019** | **Info Disclosure** | Fuga de contenido de reportes | ImportacionReporte Entity | Acceso no autorizado a S3 WORM | Alto | Media | **8.0** | Mitigado |
| **T-UC07-020** | **DoS** | Agotamiento de storage por archivos grandes | ArchivoImportacion | Flood de archivos de 10GB | Alto | Media | **7.5** | Mitigado |
| **T-UC07-021** | **DoS** | Agotamiento de locks de BD por requests concurrentes | PostgreSQL | Flood de requests al mismo `importacion_id` | Medio | Media | **7.5** | Mitigado |
| **T-UC07-022** | **DoS** | Saturación de job scheduler | JobSchedulerService | Flood de jobs | Medio | Baja | **6.0** | Mitigado |
| **T-UC07-023** | **Elevation of Privilege** | Bypass de validación de archivo | FileValidator | Manipulación de payload o cache poisoning | Crítico | Baja | **9.0** | Mitigado |
| **T-UC07-024** | **Elevation of Privilege** | Forzar ejecución de script malicioso | ScriptValidator | Inyección de código en script custom | Crítico | Baja | **9.0** | Mitigado |
| **T-UC07-025** | **Elevation of Privilege** | Forzar rollback sin permisos | RollbackManager | Bypass de validación de permisos | Crítico | Baja | **9.0** | Mitigado |
| **T-UC07-026** | **Elevation of Privilege** | Forzar transición de estado inválida en importación | EstadoImportacion | Manipulación de parámetros en API | Alto | Baja | **8.5** | Mitigado |
| **T-UC07-027** | **Elevation of Privilege** | Cancelar alertas de re-verificación de otro tenant | AlertCanceller | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **T-UC07-028** | **Elevation of Privilege** | Inyección de mass assignment en `IniciarImportacionCommand` | API Endpoint | Envío de campos no permitidos (ej: `estado: 'Completada'`) | Alto | Media | **8.5** | Mitigado |
| **T-UC07-029** | **Spoofing** | Suplantación de identidad del DMS | ImportacionCoordinator | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC07-030** | **Spoofing** | Suplantación de identidad del Admin | RollbackManager | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC07-031** | **Spoofing** | Suplantación de identidad del Validador | ResolutionAssistant | Robo de token JWT o sesión | Crítico | Baja | **9.0** | Mitigado |
| **T-UC07-032** | **Tampering** | Modificación de `equinos_importados.identificadores_asignados` | EquinoImportado Entity | Acceso a storage | Alto | Baja | **8.0** | Mitigado |
| **T-UC07-033** | **Tampering** | Alteración de `jobs_reintento` | Job Entity | Acceso no autorizado a Redis/BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC07-034** | **Tampering** | Modificación de metadatos de LTV Archive en S3 | S3 WORM | Compromiso de credenciales de AWS | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC07-035** | **Info Disclosure** | Fuga de datos en respuesta de error (stack trace) | API Gateway | Configuración incorrecta de manejo de errores | Medio | Alta | **7.5** | Mitigado |

### 4.2. Controles Específicos para Amenazas STRIDE

| Amenaza | Control de Mitigación | Implementación |
|---------|----------------------|----------------|
| **T-UC07-001 a T-UC07-003** | mTLS + Payload Signing + Certificate Pinning | StudBookClient, SENASAClient, UMA04Client |
| **T-UC07-004** | Append-Only Triggers + PQC Signatures | AuditTrailManager con KIZUSHI WORM |
| **T-UC07-005** | Optimistic Locking con campo `version` | Importacion, MapeoCampos, TransformacionCustom entities |
| **T-UC07-006** | Hash Verification + PQC Signatures | ScriptValidator con KIZUSHI |
| **T-UC07-007** | AES-256-GCM Encryption | LegacyDataEncryption |
| **T-UC07-008** | Redis Access Control + Distributed Locks | CheckpointManager con locks distribuidos |
| **T-UC07-009** | Redis Access Control + State Verification | CircuitBreaker con signed state |
| **T-UC07-010** | Redis Access Control + Audit Trail | JobSchedulerService con audit |
| **T-UC07-011** | Database Constraints + Audit Trail | MapeoCampos entity con triggers |
| **T-UC07-012 a T-UC07-014** | PQC Signatures + Digital Signatures | AuditEntry con firmas PQC |
| **T-UC07-015** | Publication Firewall + Data Masking | Vistas SQL con masking |
| **T-UC07-016 a T-UC07-019** | AES-256-GCM Encryption + Access Control | LegacyDataEncryption, ScriptEncryption |
| **T-UC07-020 a T-UC07-022** | Rate Limiting + Circuit Breakers | API Gateway + Resilience4j |
| **T-UC07-023 a T-UC07-028** | Input Validation + DTOs Estrictos + Triggers | Validators + Database Constraints |
| **T-UC07-029 a T-UC07-031** | OAuth 2.0 + MFA + KYC | SHUGO IAM + HITO |
| **T-UC07-032** | AES-256-GCM Encryption | EquinoImportado encryption |
| **T-UC07-033** | Redis Access Control + Audit Trail | JobSchedulerService con audit |
| **T-UC07-034** | AWS KMS + S3 Object Lock | SealingManager con WORM |
| **T-UC07-035** | Error Sanitization + Generic Messages | API Gateway error handling |

---

## 5. Análisis de Amenazas OWASP API Security Top 10

### 5.1. Catálogo de Amenazas API para UC07

| ID | Categoría OWASP API | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|---------------------|---------|---------------------|------------------|---------|------|-------|--------|
| **API-UC07-001** | **API1: BOLA** | Acceso a importación de otro tenant | ImportacionController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC07-002** | **API1: BOLA** | Acceso a archivo legacy de otro tenant | ArchivoLegacyController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC07-003** | **API1: BOLA** | Acceso a script custom de otro tenant | TransformacionCustomController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC07-004** | **API2: Broken Auth** | Uso de token expirado | API Gateway | Falta de validación de expiración | Alto | Media | **8.0** | Mitigado |
| **API-UC07-005** | **API2: Broken Auth** | Robo de token JWT | SHUGO IAM | Falta de MFA | Crítico | Baja | **9.0** | Mitigado |
| **API-UC07-006** | **API3: Mass Assignment** | Inyección de `estado: 'Completada'` | ImportacionController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC07-007** | **API3: Mass Assignment** | Inyección de `activo: false` | ImportacionController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC07-008** | **API4: Unrestricted Resource** | Agotamiento de storage con archivos grandes | FileValidator | Flood de archivos de 10GB | Alto | Media | **7.5** | Mitigado |
| **API-UC07-009** | **API5: Broken Function Level** | Ejecución de rollback sin rol | RollbackController | Fallo en RBAC | Crítico | Baja | **9.0** | Mitigado |
| **API-UC07-010** | **API6: Unrestricted Sensitive Flow** | Importación masiva automatizada | ImportacionController | Falta de rate limiting | Alto | Media | **7.5** | Mitigado |
| **API-UC07-011** | **API7: SSRF** | Inyección de URL maliciosa en callback | SENASANotifier | Falta de validación de URL | Alto | Baja | **8.0** | Mitigado |
| **API-UC07-012** | **API8: Security Misconfiguration** | Sandbox deshabilitado | ScriptValidator | Falta de configuración | Alto | Media | **8.0** | Mitigado |
| **API-UC07-013** | **API9: Improper Inventory** | Uso de API SENASA deprecada | SENASANotifier | Falta de versionado | Medio | Media | **6.5** | Mitigado |
| **API-UC07-014** | **API10: Unsafe Consumption** | No validar schema de respuesta de stud book | StudBookValidator | Falta de validación | Alto | Media | **8.0** | Mitigado |

### 5.2. Controles Específicos para Amenazas API

| Amenaza API | Control de Mitigación | Implementación |
|-------------|----------------------|----------------|
| **API1: BOLA** | RLS + Tenant Isolation | PostgreSQL policies + `tenant_id` validation |
| **API2: Broken Auth** | OAuth 2.0 + MFA + Token Validation | SHUGO IAM + JWT introspection |
| **API3: Mass Assignment** | DTOs Estrictos + @JsonIgnore | NestJS DTOs + class-validator |
| **API4: Unrestricted Resource** | Rate Limiting + Distributed Locks | API Gateway + Redis locks |
| **API5: Broken Function Level** | RBAC + ABAC + ReBAC | SHUGO TORII + OPA policies |
| **API6: Unrestricted Sensitive Flow** | Rate Limiting + Anomaly Detection | API Gateway + ML-based detection |
| **API7: SSRF** | URL Validation + Allowlist | SENASANotifier + allowlist |
| **API8: Security Misconfiguration** | Configuration Management + Monitoring | Helm charts + Prometheus alerts |
| **API9: Improper Inventory** | API Versioning + Deprecation Policy | OpenAPI versioning + sunset headers |
| **API10: Unsafe Consumption** | Schema Validation + Response Sanitization | StudBookValidator + JSON Schema |

---

## 6. Análisis de Privacidad LINDDUN

### 6.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC07-001** | **Linkability** | Vinculación de datos legacy con equinos específicos | `archivos_legacy`, `equinos_importados` | Separación de contextos, acceso restringido a tabla `archivos_legacy`. |
| **P-UC07-002** | **Identifiability** | Identificación del DMS que ejecutó la importación | Actor DID en `importacion_logs` | Uso de ZKP para justificaciones sensibles, nunca almacenar DID del DMS en texto plano en logs. |
| **P-UC07-003** | **Detectability** | Detección de patrones de migración para inferir operativos masivos | Timestamps de importación, Tenant ID | Minimización de logs, randomización de tiempos de notificación. |
| **P-UC07-004** | **Disclosure** | Revelación del valor completo del checksum en el perfil público | Checksum en `archivos_legacy_public_profile` | Publication Firewall con masking (mostrar solo primeros 8 caracteres). |
| **P-UC07-005** | **Unawareness** | Actualización de script custom sin notificación explícita | Script, PII del DMS | Validación de script vía HITO antes de permitir la ejecución. |
| **P-UC07-006** | **Non-compliance** | Eliminación o modificación del audit trail (violación de append-only) | `importacion_logs` | Triggers append-only en BD, WORM storage en KIZUSHI. |
| **P-UC07-007** | **Linkability** | Vinculación de scripts custom con DMS específicos | `transformaciones_custom` | Cifrado AES-256-GCM, access control estricto. |
| **P-UC07-008** | **Disclosure** | Revelación de contenido de scripts custom en respuesta de error | `transformaciones_custom.script` | Sanitización de respuestas de error, nunca incluir contenido completo. |
| **P-UC07-009** | **Identifiability** | Identificación del Admin que ejecutó rollback | `importacion_logs.actor_did` | Uso de DID pseudónimo, nunca almacenar DID real en logs. |
| **P-UC07-010** | **Disclosure** | Revelación de datos de checkpoints en logs | `checkpoints_importacion` | Sanitización de logs, PII masking. |
| **P-UC07-011** | **Unawareness** | Procesamiento de datos legacy sin consentimiento explícito | Datos legacy, Consentimiento | Consent tracking versionado, validación antes de procesamiento. |
| **P-UC07-012** | **Non-compliance** | Retención de datos legacy más allá del período permitido | `archivos_legacy` | Retention policies automáticas, purga programada. |

### 6.2. Controles de Privacidad para Datos Legacy (GDPR Art. 25)

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | ConsentValidator con versioning | `archivos_legacy` |
| **Cifrado AES-256-GCM** | LegacyDataEncryption con triggers automáticos | `archivos_legacy.datos_cifrados` |
| **Cifrado de Scripts** | ScriptEncryption con triggers automáticos | `transformaciones_custom.script` |
| **Access Control Estricto** | RLS + roles específicos (uma_legacy_role, uma_dpo_role) | `archivos_legacy`, `transformaciones_custom` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `importacion_logs` con tipo "Legacy" |
| **Data Minimization** | Solo datos necesarios para migración | Todos los campos opcionales |
| **Purpose Limitation** | Solo para migración de datos legacy | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `archivos_legacy` |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para datos legacy | LegacyDataEncryption con key rotation |
| **Right to Portability** | JSON export de datos legacy | ArchivoImportacion con export |
| **Breach Notification** | Notificación a DPO en 72h | Security incident response plan |

---

## 7. Matriz de Riesgos DREAD

### 7.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Descetcción) | **Score** | **Prioridad** |
|------------|----------|----------------------|---------------------|------------------------|--------------------|-----------|---------------|
| **T-UC07-004 (Audit Trail Tampering)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por BD) |
| **T-UC07-023 (File Validation Bypass)** | 10 | 4 | 5 | 1 | 4 | **7.6** | 🟠 Alta |
| **T-UC07-001 (Stud Book Spoofing)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |
| **T-UC07-015 (Checksum Leak)** | 8 | 6 | 5 | 10 | 6 | **7.0** | 🟠 Alta |
| **T-UC07-016 (Legacy Data Theft)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC07-028 (Mass Assignment)** | 8 | 8 | 7 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC07-027 (Cross-Tenant Alert Cancel)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC07-026 (Invalid State Transition)** | 9 | 6 | 6 | 10 | 6 | **7.4** | 🟠 Alta |
| **T-UC07-024 (Script Execution Bypass)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por sandbox) |
| **T-UC07-025 (Rollback Bypass)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |

### 7.2. Mapa de Calor de Riesgos

```plantuml
@startuml UC07_Risk_Heatmap
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Calor de Riesgos (DREAD Score) — UC07 (疾風)

rectangle "🔴 Crítico (8.0 - 10.0)" as Critical {
    rectangle "T-UC07-028: Mass Assignment (8.2)" as T28
    rectangle "T-UC07-004: Audit Trail Tampering (9.5 Impact)" as T4
    rectangle "T-UC07-006: Script Tampering (9.5 Impact)" as T6
    rectangle "T-UC07-007: Legacy Data Tampering (9.0 Impact)" as T7
    rectangle "T-UC07-034: LTV Archive Tampering (9.5 Impact)" as T34
}

rectangle "🟠 Alto (7.0 - 7.9)" as High {
    rectangle "T-UC07-023: File Validation Bypass (7.6)" as T23
    rectangle "T-UC07-026: Invalid State Transition (7.4)" as T26
    rectangle "T-UC07-001: Stud Book Spoofing (7.0)" as T1
    rectangle "T-UC07-015: Checksum Leak (7.0)" as T15
    rectangle "T-UC07-016: Legacy Data Theft (7.0)" as T16
    rectangle "T-UC07-025: Rollback Bypass (7.0)" as T25
    rectangle "T-UC07-027: Cross-Tenant Alert Cancel (6.8)" as T27
}

rectangle "🟡 Medio (5.0 - 6.9)" as Medium {
    rectangle "T-UC07-020: Storage Exhaustion (7.5)" as T20
    rectangle "T-UC07-011: Mapeo Tampering (7.0)" as T11
    rectangle "T-UC07-035: Stack Trace Leak (7.5)" as T35
    rectangle "T-UC07-005: Version Tampering (5.8)" as T5
    rectangle "T-UC07-024: Script Execution Bypass (5.6)" as T24
}

rectangle "🟢 Bajo (1.0 - 4.9)" as Low {
    rectangle "T-UC07-022: Job Scheduler Saturation (6.0)" as T22
    rectangle "T-UC07-012: Repudiation (7.0)" as T12
}

@enduml
```

---

## 8. Controles de Seguridad y Mitigaciones

### 8.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **API Gateway** | Strict Input Validation (Mass Assignment) | T-UC07-028 | DTOs inmutables, `@JsonIgnore` en campos sensibles |
| **API Gateway** | Rate Limiting por Tenant y Endpoint | T-UC07-020, T-UC07-021 | Token bucket algorithm, Redis |
| **Aplicación (UMA)** | Optimistic Locking (`version` field) | T-UC07-005, Race Conditions | Check `version` en UPDATE, rollback si mismatch |
| **Aplicación (UMA)** | State Machine Validation | T-UC07-026 | `EstadoImportacion.esTransicionValida()` antes de actualizar |
| **Aplicación (UMA)** | Unit of Work Pattern | T-UC07-004, T-UC07-018 | Transacción ACID, rollback atómico |
| **Aplicación (Migration)** | Hash Verification de Respuestas | T-UC07-001 | SHA-512 hash en cada respuesta |
| **Aplicación (Migration)** | AES-256-GCM Encryption | T-UC07-007, T-UC07-016 | LegacyDataEncryption con triggers automáticos |
| **Aplicación (Migration)** | Script Validation en Sandbox | T-UC07-024 | ScriptValidator con sandbox aislado |
| **Aplicación (Migration)** | PQC Signatures (ML-DSA-65) | T-UC07-006, T-UC07-034 | SealingManager con KIZUSHI |
| **Aplicación (Migration)** | Digital Signatures + Versioning | T-UC07-013 | TransformacionCustom con firmas digitales |
| **Base de Datos** | Append-Only Triggers | T-UC07-004, T-UC07-007 | Triggers `prevent_update/delete` en `importacion_logs`, `archivos_legacy` |
| **Base de Datos** | Row Level Security (RLS) | T-UC07-027, BOLA | `tenant_id = current_setting('app.current_tenant_id')` |
| **Base de Datos** | State Transition Triggers | T-UC07-026 | Triggers que validan transiciones permitidas |
| **Base de Datos** | Encryption Triggers | T-UC07-007, T-UC07-016 | Triggers `cifrar_datos_legacy`, `cifrar_scripts` |
| **Base de Datos** | Column-Level Encryption | T-UC07-007, T-UC07-016 | AES-256-GCM para datos legacy y scripts |
| **Integraciones** | Mutual TLS (mTLS) | T-UC07-001, T-UC07-002, T-UC07-003 | Certificados X.509 rotados para stud books/SENASA/UMA-03/04/05 |
| **Integraciones** | Payload Signing & Nonce | T-UC07-001, T-UC07-002, Replay Attacks | Firma HMAC de requests, timestamps de validez |
| **Integraciones** | Circuit Breakers | T-UC07-022, DoS | Resilience4j, fallback a validación local + flag |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC07-012, T-UC07-013, T-UC07-034 | KIZUSHI WORM, LTV Archives |
| **Criptografía** | Zero-Knowledge Proofs (ZKP) | P-UC07-001, P-UC07-002 | zk-SNARKs para datos legacy |
| **Criptografía** | Distributed Locks | T-UC07-020, T-UC07-021 | Redis lock para checkpoints y jobs |
| **Privacidad** | Publication Firewall | P-UC07-004, P-UC07-008 | Vistas SQL con masking, nunca exponer checksum completo |
| **Privacidad** | Script Sanitization | P-UC07-010, P-UC07-017 | Nunca incluir contenido completo de scripts en respuestas de error |
| **Scheduler** | Job Authentication | T-UC07-033 | JWT + mTLS para Job Scheduler |
| **Sandbox** | Script Validation | T-UC07-024, P-UC07-005 | ScriptValidator con versioning |
| **Sandbox** | Data Minimization | P-UC07-011 | Solo datos necesarios para migración |
| **Sandbox** | Purpose Limitation | P-UC07-011 | Consentimiento específico para migración |
| **Sandbox** | Storage Limitation | P-UC07-012 | Retención de 2 años + purga automática |

### 8.2. Ejemplo de Implementación: Prevención de Unsafe Script Execution

**Nivel Base de Datos (PostgreSQL Constraint + Trigger):**

```sql
-- Trigger para prevenir ejecución de script sin validación
CREATE OR REPLACE FUNCTION uma.check_script_before_execution()
RETURNS TRIGGER AS $$
DECLARE
    v_transformacion RECORD;
BEGIN
    -- Solo aplicar si el script está siendo ejecutado
    IF NEW.validado = TRUE AND OLD.validado = FALSE THEN
        -- Verificar que existe validación en sandbox
        SELECT * INTO v_transformacion
        FROM uma.transformaciones_custom
        WHERE id = NEW.id
        AND validado = TRUE
        AND fecha_validacion IS NOT NULL;
        
        IF v_transformacion IS NULL THEN
            RAISE EXCEPTION 'No se puede ejecutar script sin validación en sandbox';
        END IF;
        
        -- Verificar que el script no ha sido modificado desde la validación
        IF NEW.script != v_transformacion.script THEN
            RAISE EXCEPTION 'Script modificado desde la última validación';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER transformaciones_check_script_before_execution
    BEFORE UPDATE OF validado ON uma.transformaciones_custom
    FOR EACH ROW
    EXECUTE FUNCTION uma.check_script_before_execution();
```

**Nivel Aplicación (ScriptValidator):**

```typescript
// application/services/script-validator.service.ts
export class ScriptValidator {
  async validateScript(
    transformacionId: UUID,
    actor: ActorContext
  ): Promise<Result<TransformacionCustom, Error>> {
    // 1. Validar que la transformación existe
    const transformacion = await this.transformRepo.findById(transformacionId);
    if (transformacion.isFailure) {
      return Result.fail(new TransformacionNoEncontradaError(transformacionId));
    }
    
    // 2. Validar permisos del actor
    const authzResult = await this.authzVal.checkPermission(
      actor.claims,
      'uma:importacion:validate_script'
    );
    if (authzResult.isFailure) {
      return Result.fail(authzResult.error);
    }
    
    // 3. Validar sintaxis del script
    const syntaxResult = this.validateSyntax(transformacion.value.script, transformacion.value.lenguaje);
    if (syntaxResult.isFailure) {
      return Result.fail(syntaxResult.error);
    }
    
    // 4. Validar seguridad del script
    const securityResult = await this.checkScriptSecurity(transformacion.value.script);
    if (securityResult.isFailure) {
      return Result.fail(securityResult.error);
    }
    
    // 5. Validar en sandbox
    const sandboxResult = await this.executeInSandbox(
      transformacion.value.script,
      transformacion.value.lenguaje,
      transformacion.value.sandboxConfig
    );
    if (sandboxResult.isFailure) {
      return Result.fail(sandboxResult.error);
    }
    
    // 6. Marcar como validado
    transformacion.value.validarEnSandbox();
    await this.transformRepo.save(transformacion.value);
    
    // 7. Loggear en audit trail
    await this.auditLogger.log({
      type: 'ScriptValidado',
      transformacionId,
      actorDID: actor.did,
      timestamp: new Date(),
    });
    
    return Result.ok(transformacion.value);
  }
  
  private validateSyntax(script: string, language: string): Result<void, Error> {
    // Validación de sintaxis específica por lenguaje
    if (language === 'JavaScript') {
      try {
        new Function(script);
        return Result.ok(undefined);
      } catch (error) {
        return Result.fail(new ScriptSyntaxError(error.message));
      }
    } else if (language === 'Python') {
      try {
        python.parse(script);
        return Result.ok(undefined);
      } catch (error) {
        return Result.fail(new ScriptSyntaxError(error.message));
      }
    }
    
    return Result.fail(new LenguajeNoSoportadoError(language));
  }
  
  private async checkScriptSecurity(script: string): Promise<Result<void, Error>> {
    // Lista de patrones peligrosos
    const dangerousPatterns = [
      /eval\s*\(/,
      /Function\s*\(/,
      /import\s+os/,
      /import\s+sys/,
      /subprocess/,
      /exec\s*\(/,
      /__import__/,
      /open\s*\(/,
      /file\s*\(/,
    ];
    
    for (const pattern of dangerousPatterns) {
      if (pattern.test(script)) {
        return Result.fail(new ScriptSecurityError(`Patrón peligroso detectado: ${pattern}`));
      }
    }
    
    return Result.ok(undefined);
  }
  
  private async executeInSandbox(
    script: string,
    language: string,
    config: JSONB
  ): Promise<Result<void, Error>> {
    // Crear sandbox aislado
    const sandbox = await this.createSandbox(config);
    
    try {
      // Ejecutar script en sandbox con timeout
      await Promise.race([
        sandbox.execute(script, language),
        new Promise((_, reject) => 
          setTimeout(() => reject(new ScriptTimeoutError()), config.timeoutMs)
        ),
      ]);
      
      return Result.ok(undefined);
    } catch (error) {
      return Result.fail(error);
    } finally {
      // Destruir sandbox
      await sandbox.destroy();
    }
  }
}
```

---

## 9. Seguridad del Migration Lifecycle

### 9.1. Seguridad por Fase del Migration Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Subida de Archivo** | Archivo corrupto, tamaño excesivo, formato no soportado | Validación de formato, tamaño, checksum |
| **Parseo** | Error de parsing, datos malformados | Parser específico por formato, validación de estructura |
| **Mapeo** | Mapeo incorrecto, campos obligatorios no mapeados | Validación de mapeo, preview |
| **Transformación** | Error de transformación, script malicioso | Sandbox, validación de script |
| **Validación** | Datos inválidos, reglas de negocio violadas | Validación exhaustiva |
| **Detección de Duplicados** | Falsificación de resultados | Hash verification, mTLS |
| **Asignación de IDs** | Colisión de IDs | Optimistic locking, distributed locks |
| **Procesamiento por Lotes** | Pérdida de progreso, ejecución duplicada | Checkpointing, distributed locks |
| **Persistencia** | Error de BD, violación de constraints | Transacción ACID, rollback automático |
| **Notificación** | Spoofing de APIs regulatorias | mTLS, payload signing |

### 9.2. Matriz de Controles por Fase

| Control | Subida | Parseo | Mapeo | Transformación | Validación | Detección | Asignación | Procesamiento | Persistencia | Notificación |
|---------|:------:|:------:|:-----:|:--------------:|:----------:|:---------:|:----------:|:-------------:|:------------:|:------------:|
| **Autenticación (OAuth 2.0 + MFA)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Autorización (RBAC + ABAC)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Hash Verification** | ✅ | — | — | — | — | ✅ | — | — | — | ✅ |
| **mTLS** | — | — | — | — | — | ✅ | — | — | — | ✅ |
| **Payload Signing** | — | — | — | — | — | ✅ | — | — | — | ✅ |
| **Sandbox Isolation** | — | — | — | ✅ | — | — | — | — | — | — |
| **Optimistic Locking** | — | — | ✅ | — | — | — | ✅ | — | — | — |
| **State Transition Validation** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RLS** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Event Sourcing** | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | ✅ |

### 9.3. Seguridad del File Parser

```typescript
// infrastructure/adapters/file-parser.adapter.ts
import { CircuitBreaker } from 'cockatiel';

export class FileParserAdapter implements IFileParser {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly parsers: Map<FormatoArchivoEnum, IFormatParser>,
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

  public async parse(
    archivo: ArchivoImportacion
  ): Promise<Result<DatosParseados, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:FileParser`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return Result.fail(new FileParserUnavailableError());
    }
    
    try {
      // 2. Intentar parseo con el parser específico
      const parser = this.parsers.get(archivo.formato);
      if (!parser) {
        return Result.fail(new FormatoNoSoportadoError(archivo.formato));
      }
      
      const response = await this.circuitBreaker.execute(() =>
        parser.parse(archivo, {
          timeout: 5000,
          maxSize: 10 * 1024 * 1024 * 1024, // 10GB
        })
      );
      
      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero parseo falló
        await this.redisClient.set(`circuit_breaker:FileParser`, 'CLOSED', 'EX', 60);
        return Result.fail(new FileParserError(response.status));
      }
      
      // 3. Validar integridad de la respuesta
      const hashValid = this.validateResponseHash(response);
      if (!hashValid) {
        await this.auditLogger.log({
          type: 'FileParserResponseHashMismatch',
          archivoId: archivo.id,
          timestamp: new Date()
        });
        return Result.fail(new FileParserResponseIntegrityError());
      }
      
      // 4. Validar schema de la respuesta
      const schemaValid = this.validateResponseSchema(response.data);
      if (!schemaValid) {
        await this.auditLogger.log({
          type: 'FileParserResponseSchemaInvalid',
          archivoId: archivo.id,
          timestamp: new Date()
        });
        return Result.fail(new FileParserResponseSchemaError());
      }
      
      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:FileParser`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 5. Fallback graceful
      return Result.fail(error);
    }
  }
  
  private validateResponseHash(response: Response): boolean {
    const expectedHash = response.headers.get('X-Response-Hash');
    const actualHash = crypto.createHash('sha512').update(response.body).digest('hex');
    return expectedHash === actualHash;
  }
  
  private validateResponseSchema(data: any): boolean {
    const schema = {
      type: 'object',
      required: ['registros', 'formato'],
      properties: {
        registros: { type: 'array' },
        formato: { type: 'string' },
      }
    };
    
    return validate(schema, data);
  }
}
```

---

## 10. Seguridad del Async Processing Lifecycle

### 10.1. Seguridad por Fase del Async Processing Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Programación de Job** | Job duplicado, programación incorrecta | Distributed locks, idempotency keys |
| **Ejecución de Job** | Ejecución duplicada, timeout | Checkpointing, timeouts estrictos |
| **Reintento** | Reintentos infinitos, backoff incorrecto | Max reintentos, exponential backoff |
| **Completación** | Estado incorrecto, pérdida de progreso | State machine validation, audit trail |
| **Fallo** | Pérdida de estado, notificación incorrecta | Checkpoint restoration, notification |

### 10.2. Matriz de Controles por Fase

| Control | Programación | Ejecución | Reintento | Completación | Fallo |
|---------|:------------:|:---------:|:---------:|:------------:|:-----:|
| **Distributed Locks** | ✅ | ✅ | — | — | — |
| **Idempotency Keys** | ✅ | — | — | — | — |
| **Checkpointing** | — | ✅ | ✅ | — | ✅ |
| **Timeouts** | — | ✅ | ✅ | — | — |
| **Max Reintentos** | — | — | ✅ | — | — |
| **Exponential Backoff** | — | — | ✅ | — | — |
| **State Machine Validation** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Notification** | — | — | — | ✅ | ✅ |

### 10.3. Seguridad del Job Scheduler

```typescript
// infrastructure/schedulers/job-scheduler.service.ts
export class JobSchedulerService {
  constructor(
    private readonly distributedLock: DistributedLock,
    private readonly jobRepo: JobRepository,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async scheduleRetryJob(
    jobType: string,
    data: JSONB,
    delay: number
  ): Promise<Result<JobImportacion, Error>> {
    // 1. Adquirir distributed lock para evitar ejecución duplicada
    const lockAcquired = await this.distributedLock.acquire(
      `job-scheduler-${jobType}-${JSON.stringify(data)}`,
      { ttl: 30000 } // 30 segundos
    );
    
    if (!lockAcquired) {
      await this.auditLogger.log({
        type: 'JobSchedulerLockContention',
        jobType,
        data,
        timestamp: new Date()
      });
      return Result.fail(new JobSchedulerLockError());
    }
    
    try {
      // 2. Validar idempotency key
      const idempotencyKey = this.generateIdempotencyKey(jobType, data);
      const existingJob = await this.jobRepo.findByIdempotencyKey(idempotencyKey);
      
      if (existingJob.isSuccess) {
        return Result.ok(existingJob.value);
      }
      
      // 3. Crear job
      const jobResult = JobImportacion.crear(jobType);
      if (jobResult.isFailure) {
        return Result.fail(jobResult.error);
      }
      
      const job = jobResult.value;
      job.idempotencyKey = idempotencyKey;
      job.data = data;
      job.delay = delay;
      job.proximoReintento = new Date(Date.now() + delay);
      
      // 4. Guardar job
      await this.jobRepo.save(job);
      
      // 5. Loggear en audit trail
      await this.auditLogger.log({
        type: 'JobScheduled',
        jobId: job.id,
        jobType,
        delay,
        timestamp: new Date()
      });
      
      return Result.ok(job);
      
    } finally {
      // 6. Liberar lock
      await this.distributedLock.release(`job-scheduler-${jobType}-${JSON.stringify(data)}`);
    }
  }
  
  public async executeJob(jobId: UUID): Promise<Result<void, Error>> {
    // 1. Adquirir distributed lock para evitar ejecución duplicada
    const lockAcquired = await this.distributedLock.acquire(
      `job-execution-${jobId}`,
      { ttl: 3600000 } // 1 hora
    );
    
    if (!lockAcquired) {
      await this.auditLogger.log({
        type: 'JobExecutionLockContention',
        jobId,
        timestamp: new Date()
      });
      return Result.fail(new JobExecutionLockError());
    }
    
    try {
      // 2. Cargar job
      const jobResult = await this.jobRepo.findById(jobId);
      if (jobResult.isFailure) {
        return Result.fail(jobResult.error);
      }
      
      const job = jobResult.value;
      
      // 3. Validar estado del job
      if (job.estado !== EstadoJob.Pendiente) {
        return Result.fail(new JobEstadoInvalidoError(job.estado));
      }
      
      // 4. Ejecutar job
      job.iniciar();
      await this.jobRepo.save(job);
      
      try {
        // 5. Ejecutar lógica del job
        await this.executeJobLogic(job);
        
        // 6. Marcar como completado
        job.completar();
        await this.jobRepo.save(job);
        
        // 7. Loggear en audit trail
        await this.auditLogger.log({
          type: 'JobCompleted',
          jobId,
          timestamp: new Date()
        });
        
        return Result.ok(undefined);
        
      } catch (error) {
        // 8. Marcar como fallido
        job.fallar();
        
        if (job.reintentos < job.maxReintentos) {
          // 9. Programar reintento con exponential backoff
          const delay = Math.pow(2, job.reintentos) * 60000; // 1min, 2min, 4min, 8min, 16min
          job.reintentar();
          job.proximoReintento = new Date(Date.now() + delay);
        }
        
        await this.jobRepo.save(job);
        
        // 10. Loggear en audit trail
        await this.auditLogger.log({
          type: 'JobFailed',
          jobId,
          error: error.message,
          reintentos: job.reintentos,
          timestamp: new Date()
        });
        
        return Result.fail(error);
      }
      
    } finally {
      // 11. Liberar lock
      await this.distributedLock.release(`job-execution-${jobId}`);
    }
  }
  
  private generateIdempotencyKey(jobType: string, data: JSONB): string {
    return crypto
      .createHash('sha256')
      .update(`${jobType}-${JSON.stringify(data)}`)
      .digest('hex');
  }
  
  private async executeJobLogic(job: JobImportacion): Promise<void> {
    // Lógica específica por tipo de job
    switch (job.tipo) {
      case 'reintentar-notificacion-senasa':
        await this.retrySENASANotification(job.data);
        break;
      case 'reintentar-notificacion-studbook':
        await this.retryStudBookNotification(job.data);
        break;
      case 'reintentar-sincronizacion-uma04':
        await this.retryUMA04Synchronization(job.data);
        break;
      case 'reintentar-regularizacion-uma03':
        await this.retryUMA03Regularization(job.data);
        break;
      case 'reintentar-procesamiento-lote':
        await this.retryBatchProcessing(job.data);
        break;
      case 'reintentar-asignacion-ids':
        await this.retryIDAssignment(job.data);
        break;
      default:
        throw new JobTypeNoSoportadoError(job.tipo);
    }
  }
}
```

---

## 11. Seguridad del Rollback Lifecycle

### 11.1. Seguridad por Fase del Rollback Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Solicitud de Rollback** | Solicitud no autorizada, rollback innecesario | Validación de permisos, justificación obligatoria |
| **Preparación de Rollback** | Estado inconsistente, pérdida de datos | Snapshot de estado, validación de integridad |
| **Ejecución de Rollback** | Rollback parcial, ejecución duplicada | Transacción ACID, distributed locks |
| **Finalización de Rollback** | Estado final incorrecto, notificación incorrecta | State machine validation, audit trail |

### 11.2. Matriz de Controles por Fase

| Control | Solicitud | Preparación | Ejecución | Finalización |
|---------|:---------:|:-----------:|:---------:|:------------:|
| **Autenticación (OAuth 2.0 + MFA)** | ✅ | ✅ | ✅ | ✅ |
| **Autorización (RBAC + ABAC)** | ✅ | ✅ | ✅ | ✅ |
| **Justificación Obligatoria** | ✅ | — | — | — |
| **Snapshot de Estado** | — | ✅ | — | — |
| **Validación de Integridad** | — | ✅ | — | — |
| **Transacción ACID** | — | — | ✅ | — |
| **Distributed Locks** | — | — | ✅ | — |
| **State Machine Validation** | — | — | ✅ | ✅ |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ |
| **Notification** | — | — | — | ✅ |

### 11.3. Seguridad del Rollback Manager

```typescript
// application/services/rollback-manager.service.ts
export class RollbackManager {
  constructor(
    private readonly distributedLock: DistributedLock,
    private readonly persistMgr: PersistenceManager,
    private readonly auditLogger: AuditLogger,
    private readonly notificationService: NotificationService
  ) {}
  
  public async executeRollback(
    importacionId: UUID,
    actor: ActorContext,
    justificacion: string
  ): Promise<Result<void, Error>> {
    // 1. Validar permisos del actor
    const authzResult = await this.authzVal.checkPermission(
      actor.claims,
      'uma:importacion:rollback'
    );
    if (authzResult.isFailure) {
      return Result.fail(authzResult.error);
    }
    
    // 2. Validar justificación
    if (justificacion.length < 50) {
      return Result.fail(new JustificacionCortaError(justificacion.length));
    }
    
    // 3. Adquirir distributed lock para evitar ejecución duplicada
    const lockAcquired = await this.distributedLock.acquire(
      `rollback-${importacionId}`,
      { ttl: 3600000 } // 1 hora
    );
    
    if (!lockAcquired) {
      await this.auditLogger.log({
        type: 'RollbackLockContention',
        importacionId,
        actorDID: actor.did,
        timestamp: new Date()
      });
      return Result.fail(new RollbackLockError());
    }
    
    try {
      // 4. Cargar importación
      const importacionResult = await this.importacionRepo.findById(importacionId);
      if (importacionResult.isFailure) {
        return Result.fail(importacionResult.error);
      }
      
      const importacion = importacionResult.value;
      
      // 5. Validar estado de la importación
      if (!['EnProgreso', 'Pausada'].includes(importacion.estado)) {
        return Result.fail(new EstadoImportacionInvalidoError(importacion.estado));
      }
      
      // 6. Crear snapshot de estado
      const snapshot = await this.createSnapshot(importacion);
      
      // 7. Ejecutar rollback en transacción ACID
      return this.persistMgr.uow.execute(async (tx) => {
        try {
          // 7.1. Rollback de equinos importados
          for (const equino of importacion.equinosImportados) {
            await this.equinoRepo.softDelete(equino.equinoId, tx);
          }
          
          // 7.2. Rollback de registros
          for (const registro of importacion.registros) {
            registro.estado = EstadoRegistro.Omitido;
            await this.registroRepo.save(registro, tx);
          }
          
          // 7.3. Rollback de lotes
          for (const batch of importacion.batches) {
            batch.estado = EstadoBatch.Fallido;
            await this.batchRepo.save(batch, tx);
          }
          
          // 7.4. Actualizar estado de importación
          importacion.ejecutarRollback(justificacion);
          await this.importacionRepo.save(importacion, tx);
          
          // 7.5. Loggear rollback en audit trail
          await this.auditLogger.log({
            type: 'RollbackEjecutado',
            importacionId,
            actorDID: actor.did,
            justificacion,
            snapshot,
            timestamp: new Date()
          }, tx);
          
          // 7.6. Commit transacción
          await tx.commit();
          
          // 7.7. Notificar a stakeholders
          await this.notificationService.notifyRollback(importacion, actor);
          
          return Result.ok(undefined);
          
        } catch (error) {
          // 7.8. Rollback en caso de error
          await tx.rollback();
          return Result.fail(error);
        }
      });
      
    } finally {
      // 8. Liberar lock
      await this.distributedLock.release(`rollback-${importacionId}`);
    }
  }
  
  private async createSnapshot(importacion: Importacion): Promise<JSONB> {
    return {
      estado: importacion.estado,
      totalRegistros: importacion.progreso.totalRegistros,
      registrosProcesados: importacion.progreso.registrosProcesados,
      registrosExitosos: importacion.estadisticas.registrosExitosos,
      registrosFallidos: importacion.estadisticas.registrosFallidos,
      registrosDuplicados: importacion.estadisticas.registrosDuplicados,
      batches: importacion.batches.map(b => ({
        id: b.id,
        estado: b.estado,
        numeroLote: b.numeroLote,
      })),
      timestamp: new Date(),
    };
  }
}
```

---

## 12. Seguridad de Scripts Custom

### 12.1. Seguridad por Fase del Script Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Creación de Script** | Script malicioso, código peligroso | Validación de sintaxis, check de patrones peligrosos |
| **Validación en Sandbox** | Escape de sandbox, ejecución de código malicioso | Sandbox aislado, timeouts estrictos, memory limits |
| **Ejecución de Script** | Ejecución no autorizada, modificación de datos | Validación de permisos, audit trail |
| **Actualización de Script** | Modificación no autorizada, pérdida de validación | Versionado, revalidación obligatoria |
| **Eliminación de Script** | Eliminación no autorizada, pérdida de trazabilidad | Soft delete, audit trail |

### 12.2. Matriz de Controles por Fase

| Control | Creación | Validación | Ejecución | Actualización | Eliminación |
|---------|:--------:|:----------:|:---------:|:-------------:|:-----------:|
| **Validación de Sintaxis** | ✅ | — | — | ✅ | — |
| **Check de Patrones Peligrosos** | ✅ | — | — | ✅ | — |
| **Sandbox Isolation** | — | ✅ | ✅ | — | — |
| **Timeouts Estrictos** | — | ✅ | ✅ | — | — |
| **Memory Limits** | — | ✅ | ✅ | — | — |
| **Allowed Modules** | — | ✅ | ✅ | — | — |
| **Autenticación (OAuth 2.0 + MFA)** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Autorización (RBAC + ABAC)** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Versionado** | — | — | — | ✅ | — |
| **Revalidación Obligatoria** | — | — | — | ✅ | — |
| **Soft Delete** | — | — | — | — | ✅ |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ |

### 12.3. Seguridad del Sandbox

```typescript
// infrastructure/sandboxes/javascript-sandbox.ts
import { VM } from 'vm2';

export class JavaScriptSandbox {
  private readonly DEFAULT_TIMEOUT = 5000; // 5 segundos
  private readonly DEFAULT_MEMORY_LIMIT = 100 * 1024 * 1024; // 100MB
  private readonly ALLOWED_MODULES = ['lodash', 'moment', 'date-fns'];
  
  constructor(
    private readonly config: SandboxConfig = {
      timeout: this.DEFAULT_TIMEOUT,
      memoryLimit: this.DEFAULT_MEMORY_LIMIT,
      allowedModules: this.ALLOWED_MODULES,
    }
  ) {}
  
  public async execute(
    script: string,
    data: JSONB
  ): Promise<Result<JSONB, Error>> {
    // 1. Crear VM aislado
    const vm = new VM({
      timeout: this.config.timeout,
      sandbox: {
        data,
        console: {
          log: () => {}, // Deshabilitar console.log
          error: () => {}, // Deshabilitar console.error
        },
        process: undefined, // Deshabilitar process
        require: (module: string) => {
          if (!this.config.allowedModules.includes(module)) {
            throw new Error(`Módulo no permitido: ${module}`);
          }
          return require(module);
        },
      },
    });
    
    try {
      // 2. Ejecutar script en VM
      const result = vm.run(script);
      
      // 3. Validar resultado
      if (typeof result !== 'object' || result === null) {
        return Result.fail(new ScriptResultadoInvalidoError());
      }
      
      return Result.ok(result);
      
    } catch (error) {
      // 4. Manejar errores
      if (error.message.includes('Script execution timed out')) {
        return Result.fail(new ScriptTimeoutError());
      }
      
      if (error.message.includes('Out of memory')) {
        return Result.fail(new ScriptMemoryLimitError());
      }
      
      return Result.fail(error);
      
    } finally {
      // 5. Destruir VM
      // vm2 no tiene método destroy explícito, pero el GC lo limpiará
    }
  }
}

// infrastructure/sandboxes/python-sandbox.ts
import { spawn } from 'child_process';

export class PythonSandbox {
  private readonly DEFAULT_TIMEOUT = 5000; // 5 segundos
  private readonly DEFAULT_MEMORY_LIMIT = 100 * 1024 * 1024; // 100MB
  private readonly ALLOWED_MODULES = ['json', 'datetime', 'math'];
  
  constructor(
    private readonly config: SandboxConfig = {
      timeout: this.DEFAULT_TIMEOUT,
      memoryLimit: this.DEFAULT_MEMORY_LIMIT,
      allowedModules: this.ALLOWED_MODULES,
    }
  ) {}
  
  public async execute(
    script: string,
    data: JSONB
  ): Promise<Result<JSONB, Error>> {
    return new Promise((resolve) => {
      // 1. Crear proceso Python aislado
      const python = spawn('python3', ['-c', script], {
        stdio: ['pipe', 'pipe', 'pipe'],
        env: {
          ...process.env,
          PYTHONPATH: '', // Limpiar PYTHONPATH
          DATA: JSON.stringify(data),
        },
      });
      
      let stdout = '';
      let stderr = '';
      
      // 2. Capturar salida
      python.stdout.on('data', (data) => {
        stdout += data.toString();
      });
      
      python.stderr.on('data', (data) => {
        stderr += data.toString();
      });
      
      // 3. Timeout
      const timeout = setTimeout(() => {
        python.kill('SIGKILL');
        resolve(Result.fail(new ScriptTimeoutError()));
      }, this.config.timeout);
      
      // 4. Manejar finalización
      python.on('close', (code) => {
        clearTimeout(timeout);
        
        if (code !== 0) {
          resolve(Result.fail(new ScriptExecutionError(stderr)));
          return;
        }
        
        try {
          // 5. Parsear resultado
          const result = JSON.parse(stdout);
          
          if (typeof result !== 'object' || result === null) {
            resolve(Result.fail(new ScriptResultadoInvalidoError()));
            return;
          }
          
          resolve(Result.ok(result));
          
        } catch (error) {
          resolve(Result.fail(new ScriptResultadoParseError(error.message)));
        }
      });
      
      // 6. Enviar datos al stdin
      python.stdin.write(JSON.stringify(data));
      python.stdin.end();
    });
  }
}
```

---

## 13. Seguridad en Integraciones Regulatorias

### 13.1. Matriz de Seguridad de Integraciones

| Integración | Protocolo | Autenticación | Cifrado | Controles Adicionales |
|-------------|-----------|---------------|---------|----------------------|
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **Stud Books** | HTTPS REST | API Key + mTLS | TLS 1.3 | Payload signing, Hash verification, Circuit breaker, Fallback graceful |
| **UMA-03** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-04** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking, Distributed locks |
| **UMA-05** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking, Distributed locks |
| **KIZUSHI** | gRPC + REST | mTLS + JWT | TLS 1.3 | PQC signatures, LTV Archive, WORM storage |
| **Job Scheduler** | REST interno | JWT + mTLS | TLS 1.3 | Distributed locks, Authentication, Audit trail |

### 13.2. Manejo de Fallos de Integración (Resiliencia como Seguridad)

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

  public async notifyImportacion(importacion: Importacion): Promise<Result<NotificacionResponse, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:SENASA`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackGraceful(importacion, 'Circuit breaker abierto');
    }
    
    try {
      // 2. Intentar notificación con SENASA
      const response = await this.circuitBreaker.execute(() => 
        this.senasaClient.notifyImportacion(importacion, {
          timeout: 2000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(importacion),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );

      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero notificación falló
        await this.redisClient.set(`circuit_breaker:SENASA`, 'CLOSED', 'EX', 60);
        return Result.fail(new SENASAValidationError(response.status));
      }

      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:SENASA`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 3. Fallback graceful: Marcar como pendiente de verificación
      return this.fallbackGraceful(importacion, error.message);
    }
  }
  
  private async fallbackGraceful(
    importacion: Importacion,
    reason: string
  ): Promise<Result<NotificacionResponse, Error>> {
    // Loggear el fallo para auditoría
    await this.auditLogger.log({
      type: 'SENASAFallback',
      importacionId: importacion.id,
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

---

## 14. Estrategia de Pruebas de Penetración (Pentesting)

### 14.1. Enfoque de Testing

| Fase | Descripción | Herramientas | Frecuencia |
|------|-------------|--------------|------------|
| **SAST** | Análisis estático de código | SonarQube, Semgrep | Cada PR |
| **DAST API** | Análisis dinámico de API | OWASP ZAP, Burp Suite | Cada deploy a staging |
| **SCA** | Análisis de dependencias | Snyk, Dependabot | Cada PR + semanal |
| **Pentesting Manual** | Pruebas de penetración manuales | Custom scripts, Burp Pro | Anual + post-cambios críticos |
| **Chaos Engineering** | Pruebas de resiliencia regulatoria | Gremlin, Chaos Monkey | Trimestral |

### 14.2. Casos de Prueba Específicos para UC07 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC07 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar consultar importación de equino de otro tenant. | 403 Forbidden (RLS). |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para actualizar identificador. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `estado: 'Completada'` en el body de registro. | Campo ignorado (DTO estricto). |
| **API4** | Unrestricted Resource Consumption | Flood de requests de registro al mismo `importacion_id`. | 429 Too Many Requests (Rate Limit). |
| **API5** | Broken Function Level Authorization | Intentar ejecutar rollback con rol `uma:importacion:read`. | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar registros para evadir validaciones. | Bloqueado por validación de archivo + rate limiting. |
| **API7** | Server Side Request Forgery (SSRF) | Inyectar URL maliciosa en `callback_url` de SENASA. | Validación de allowlist de dominios. |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check con detalles de BD. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada para gestionar importaciones. | 410 Gone. |
| **API10** | Unsafe Consumption of APIs | Stud Book API comprometida devuelve payload malicioso. | Validación de schema + firma de payload. |

### 14.3. Casos de Prueba Específicos de Seguridad de Migración

| ID | Categoría | Caso de Prueba UC07 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **MIG1** | Integridad de Archivo | Intentar modificar archivo legacy después de subida. | 409 Conflict (Optimistic Locking). |
| **MIG2** | Validación de Mapeo | Stud Book no responde por 5 intentos consecutivos. | Circuit breaker abre, fallback a validación manual. |
| **MIG3** | Compatibilidad de Script | Intentar ejecutar script con módulos no permitidos. | 400 Bad Request (Sandbox rejection). |
| **MIG4** | Unicidad de Checkpoint | Intentar crear dos checkpoints para el mismo batch. | 409 Conflict (Unicidad validada). |
| **MIG5** | Secuencia de Jobs | Flood de requests para agotar cola de jobs. | Rate limiting + distributed lock. |
| **MIG6** | Validación Manual | Validador humano intenta aprobar script inválido. | 403 Forbidden (Validación de script). |

### 14.4. Casos de Prueba Específicos de Seguridad de Scripts Custom

| ID | Categoría | Caso de Prueba UC07 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **SCR1** | Sandbox Escape | Intentar ejecutar `require('fs')` en script. | 403 Forbidden (Allowed modules check). |
| **SCR2** | Timeout | Script con loop infinito. | 408 Request Timeout (Sandbox timeout). |
| **SCR3** | Memory Limit | Script que consume > 100MB. | 413 Payload Too Large (Memory limit). |
| **SCR4** | Código Peligroso | Script con `eval()` o `Function()`. | 400 Bad Request (Pattern check). |
| **SCR5** | Acceso a Datos | Script intenta acceder a datos de otro tenant. | 403 Forbidden (RLS). |
| **SCR6** | Modificación de Estado | Script intenta modificar estado de importación. | 400 Bad Request (Read-only sandbox). |

### 14.5. Casos de Prueba Específicos de Seguridad de Rollback

| ID | Categoría | Caso de Prueba UC07 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **RB1** | Autorización de Rollback | Intentar ejecutar rollback sin permiso `uma:importacion:rollback`. | 403 Forbidden. |
| **RB2** | Justificación Obligatoria | Ejecutar rollback sin justificación. | 400 Bad Request (Justificación requerida). |
| **RB3** | Estado de Importación | Intentar rollback de importación completada. | 400 Bad Request (Estado inválido). |
| **RB4** | Rollback Duplicado | Ejecutar rollback dos veces en paralelo. | 409 Conflict (Distributed lock). |
| **RB5** | Rollback Parcial | Intentar rollback de solo algunos lotes. | 400 Bad Request (Rollback debe ser completo). |
| **RB6** | Rollback sin Snapshot | Ejecutar rollback sin crear snapshot. | 500 Internal Error (Snapshot requerido). |

---

## 15. Gestión de Incidentes y Respuesta

### 15.1. Playbook de Incidentes para UC07

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Fuga de datos legacy** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `archivos_legacy`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Ejecución de script malicioso** | 🔴 Crítica | < 1 hora | 1. Detener ejecución del script. 2. Auditoría de scripts custom. 3. Notificar a Legal. 4. Investigar vector de ataque. | CISO + Legal |
| **Manipulación de audit trail** | 🔴 Crítica | < 1 hora | 1. Aislar instancia de BD. 2. Restaurar desde backup inmutable. 3. Investigar vector de ataque. 4. Notificar a autoridades regulatorias si aplica. | DBA Lead + CISO |
| **Manipulación de checkpoint** | 🟠 Alta | < 4 horas | 1. Revocar accesos a Redis. 2. Auditoría de checkpoints. 3. Restaurar desde backup. 4. Investigar vector de ataque. | SRE Lead + Security |
| **Compromiso de credenciales de stud book** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de stud book. 2. Revocar accesos. 3. Auditar validaciones recientes. 4. Notificar a stud book. | Integration Lead + Security |
| **Compromiso de credenciales de SENASA** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de SENASA. 2. Revocar accesos. 3. Auditar notificaciones recientes. 4. Notificar a SENASA. | Integration Lead + Security |
| **Circuit breaker de stud book permanentemente abierto** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Reset manual del circuit breaker. 3. Ejecutar job de reconciliación. 4. Notificar a Integration Lead. | Integration Lead + SRE |
| **Job scheduler no ejecuta reintentos** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Ejecutar job manualmente. 3. Verificar distributed locks. 4. Notificar a SRE. | SRE Lead |
| **Agotamiento de storage por archivos grandes** | 🟠 Alta | < 30 min | 1. Investigar causa raíz. 2. Reset de storage. 3. Notificar a DBA Lead. 4. Auditoría de archivos subidos. | DBA Lead + SRE |
| **Ataque DDoS a endpoint de registro** | 🟠 Alta | < 15 min | 1. Activar WAF rules. 2. Escalar rate limiting. 3. Habilitar CAPTCHA si aplica. | SRE Lead |
| **Manipulación de mapeo de campos** | 🟠 Alta | < 1 hora | 1. Revertir cambios no autorizados. 2. Auditoría de mapeos. 3. Notificar a DMS. 4. Investigar vector de ataque. | CISO + Data Architect |
| **Fuga de scripts custom** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `transformaciones_custom`. 2. Notificar a DPO. 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |

### 15.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Intentos de bypass de validación de archivo** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Fallos de validación regulatoria (Stud Book/SENASA/UMA-03/04/05)** | > 20% en 5 min | Slack #security-alerts | Activar Circuit Breaker |
| **Modificaciones a tablas append-only** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de transacción + alerta DBA |
| **Optimistic Locking failures** | > 10 / min por importación | Slack #security-alerts | Rate limiting agresivo |
| **Accesos no autorizados a `archivos_legacy`** | > 50 / min | PagerDuty (P2) | Bloqueo de IP + rotación de tokens |
| **Intentos de ejecución de script sin validación** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Job Scheduler ejecuciones fuera de horario** | > 0 (cualquier detección) | PagerDuty (P1) | Detener job + auditoría |
| **Circuit breakers abiertos persistentes** | > 1 hora | Slack #ops-alerts | Notificar a Integration Lead |
| **Fugas de datos legacy en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Re-verificaciones masivas no programadas** | > 1000 / hora | PagerDuty (P1) | Detener job + investigación |
| **Transiciones de estado inválidas** | > 0 (cualquier detección) | PagerDuty (P2) | Bloqueo + auditoría |
| **Manipulación de checkpoints** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + auditoría |
| **Reportes temporales no renovados** | > 100 reportes | Slack #ops-alerts | Notificar a SRE + Job de reintento |
| **Consentimientos legacy expirados procesados** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de procesamiento + notificar a DPO |
| **Scripts custom accedidos sin autorización** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + notificar a DPO |

---

## 16. ADRs de Seguridad

### 16.1. ADR-SEC-UC07-001: Append-Only Enforcement a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** El audit trail de decisiones de migración, scripts custom y archivos legacy es crítico para compliance legal y regulatorio. Un atacante con acceso de escritura a la BD podría alterar el historial.
- **Decisión**: Implementar triggers de base de datos que prevengan explícitamente operaciones UPDATE y DELETE en tablas de auditoría (`importacion_logs`, `archivos_legacy`).
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de storage.
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 25.
  - ⚠️ Imposibilidad de corregir errores de datos sin proceso formal de enmienda (insertar nueva fila correctiva).
  - ⚠️ Requiere permisos de DBA elevados para mantenimiento.

### 16.2. ADR-SEC-UC07-002: Optimistic Locking para Prevención de Race Conditions en CRUD+Migration

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores (DMS, Admin, Validadores) podrían intentar modificar la misma importación, mapeo o transformación simultáneamente.
- **Decisión**: Implementar optimistic locking usando el campo `version` en las entidades `Importacion`, `MapeoCampos`, `TransformacionCustom`. Rechazar la transacción si la versión ha cambiado desde la lectura.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones (Lost Update Problem).
  - ✅ Mejor performance que pessimistic locking (sin bloqueos de BD).
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 16.3. ADR-SEC-UC07-003: Mutual TLS (mTLS) para Todas las Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de stud books, SENASA, UMA-03, UMA-04 y UMA-05 manejan datos sensibles y decisiones legales/éticas. La autenticación solo por API Key es insuficiente.
- **Decisión**: Requerir mTLS (certificados X.509 mutuos) para todas las comunicaciones con sistemas regulatorios externos.
- **Consecuencias**:
  - ✅ Autenticación fuerte de ambos extremos.
  - ✅ Cifrado de datos en tránsito de extremo a extremo.
  - ✅ Prevención de ataques MitM y spoofing de APIs.
  - ⚠️ Complejidad de gestión de ciclo de vida de certificados.
  - ⚠️ Requiere coordinación con entidades externas para intercambio de certificados.

### 16.4. ADR-SEC-UC07-004: Fail-Closed para Ejecución de Scripts, Fail-Open con Flag para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** Si la validación de script falla, no se puede permitir la ejecución (riesgo de seguridad). Si stud books o SENASA no responden, se puede permitir la importación pero marcándola como "pendiente de verificación" (riesgo operativo).
- **Decisión**: Implementar política de seguridad diferenciada: Fail-Closed para ejecución de scripts, Fail-Open con flagging para validación regulatoria.
- **Consecuencias**:
  - ✅ Protección de integridad máxima (no se ejecutan scripts sin validación).
  - ✅ Continuidad operativa (no se bloquea la importación por caída de APIs externas).
  - ⚠️ Requiere job de reconciliación para importaciones "pending_verification".
  - ⚠️ Complejidad de estados intermedios en el dominio.

### 16.5. ADR-SEC-UC07-005: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de stud books, SENASA, UMA-03, UMA-04 y UMA-05 pueden fallar repetidamente, causando cascading failures en el sistema.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para Stud Book, SENASA, UMA-03, UMA-04 y UMA-05.
- **Consecuencias**:
  - ✅ Prevención de cascading failures.
  - ✅ Estado compartido entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de estado si Redis cae.
  - ⚠️ Necesita fallback a estado por defecto.

### 16.6. ADR-SEC-UC07-006: Zero-Knowledge Proofs (ZKP) para Datos Legacy

- **Estado**: ✅ Accepted
- **Contexto:** Los datos legacy contienen información sensible de los equinos que no debe revelarse ni siquiera durante el procesamiento.
- **Decisión**: Implementar ZKP (zk-SNARKs) para probar que los datos legacy son válidos sin revelar su contenido.
- **Consecuencias**:
  - ✅ Privacidad de datos legacy garantizada.
  - ✅ Cumplimiento de GDPR Art. 25.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de implementación de ZKP.
  - ⚠️ Overhead de performance en generación/verificación de pruebas.
  - ⚠️ Requiere expertise en criptografía.

### 16.7. ADR-SEC-UC07-007: Cifrado de Scripts Custom

- **Estado**: ✅ Accepted
- **Contexto:** Los scripts custom pueden contener lógica propietaria que requiere protección especial.
- **Decisión**: Implementar cifrado AES-256-GCM para scripts custom en reposo.
- **Consecuencias**:
  - ✅ Protección de scripts custom.
  - ✅ Cumplimiento de seguridad.
  - ✅ Audit trail específico.
  - ⚠️ Complejidad de cifrado.
  - ⚠️ Overhead de performance.
  - ⚠️ Requiere key management.

### 16.8. ADR-SEC-UC07-008: Distributed Locks para Checkpoints y Jobs

- **Estado**: ✅ Accepted
- **Contexto:** Los checkpoints y jobs deben ser únicos globalmente, incluso en entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para checkpoints y 1h para jobs.
- **Consecuencias**:
  - ✅ Prevención de colisiones de checkpoints/jobs.
  - ✅ Coordinación entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de lock si Redis cae.
  - ⚠️ Necesita monitoring de locks.

### 16.9. ADR-SEC-UC07-009: Sandbox Isolation para Scripts Custom

- **Estado**: ✅ Accepted
- **Contexto:** Los scripts custom deben ejecutarse en un entorno aislado para prevenir escapes y ejecución de código malicioso.
- **Decisión**: Implementar sandbox isolation usando VM2 para JavaScript y procesos aislados para Python.
- **Consecuencias**:
  - ✅ Aislamiento de ejecución.
  - ✅ Prevención de escapes de sandbox.
  - ✅ Control de recursos (timeout, memory).
  - ⚠️ Overhead de performance.
  - ⚠️ Complejidad de configuración.
  - ⚠️ Necesita monitoring de sandbox.

### 16.10. ADR-SEC-UC07-010: Publication Firewall con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de importaciones no deben revelar PII sensible ni detalles de auditoría.
- **Decisión**: Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias**:
  - ✅ Privacidad de datos sensibles.
  - ✅ Cumplimiento de GDPR Art. 25.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de mantenimiento de vistas.
  - ⚠️ Requiere documentación clara de masking.
  - ⚠️ Necesita testing de vistas.

---

## 17. Riesgos Residuales Específicos

### 17.1. Registro de Riesgos Residuales

| ID | Riesgo Residual | Descripción | Probabilidad | Impacto | Score | Plan de Contingencia | Owner |
|----|-----------------|-------------|--------------|---------|-------|----------------------|-------|
| **RR-UC07-001** | **Compromiso de Credenciales de Stud Book** | Un atacante obtiene las credenciales del stud book y falsifica validaciones. | Baja | Crítico | **8.0** | Rotación inmediata de credenciales. Auditoría de validaciones recientes. Notificación a stud book. | Integration Lead + Security |
| **RR-UC07-002** | **Fallo en Triggers Append-Only** | Un bug en PostgreSQL o un admin con privilegios elevados desactiva los triggers de inmutabilidad. | Muy Baja | Crítico | **7.5** | Monitoring de cambios en schema de BD. Alertas de actividad de superusuarios. Backups inmutables en S3 WORM. | DBA Lead + SRE |
| **RR-UC07-003** | **Race Condition en Optimistic Locking** | Múltiples actores modifican la misma importación simultáneamente causando conflictos frecuentes. | Media | Medio | **6.0** | Rate limiting per importación. Retry automático con backoff. Notificación al usuario. | Architect |
| **RR-UC07-004** | **Fuga de Datos Legacy por Error de Configuración** | Un error de configuración expone datos legacy sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC07-005** | **Secuencia de Checkpoints Manipulada** | Un atacante con acceso a Redis manipula la secuencia de checkpoints para generar colisiones. | Muy Baja | Alto | **7.0** | Monitoring de secuencias. Alertas de cambios no autorizados. Backup de secuencias. | SRE Lead + Security |
| **RR-UC07-006** | **Job de Reintento No Ejecutado** | El job scheduler no ejecuta el reintento de notificación, dejando al usuario sin notificación válida. | Media | Medio | **6.0** | Monitoring de jobs. Alertas de jobs no ejecutados. Fallback manual. | SRE Lead |
| **RR-UC07-007** | **Script Custom Malicioso Ejecutado** | Un DMS sube un script custom malicioso que escapa del sandbox. | Muy Baja | Crítico | **7.5** | Sandbox isolation estricto. Validación de sintaxis y seguridad. Auditoría de scripts ejecutados. | Security Lead + Data Architect |
| **RR-UC07-008** | **Estudio Book API Cambia Sin Aviso** | El stud book cambia su API sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC07-009** | **SENASA Requirements Cambian Frecuentemente** | SENASA cambia sus requisitos de notificación frecuentemente, causando trabajo adicional. | Alta | Medio | **7.0** | Regulatory monitoring. Flexible architecture. Partnership con SENASA. | Legal Counsel + Integration Lead |
| **RR-UC07-010** | **ZKP Implementation Bug** | Un bug en la implementación de ZKP permite revelar datos legacy. | Muy Baja | Crítico | **7.0** | Auditoría de código ZKP. Testing exhaustivo. Fallback a encryption tradicional. | Crypto Lead + Security |
| **RR-UC07-011** | **Manipulación de Mapeo por Actor Malicioso** | Un actor malicioso modifica el mapeo de campos para alterar la transformación. | Baja | Alto | **7.5** | Audit trail inmutable. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |
| **RR-UC07-012** | **Fuga de Scripts Custom** | Un atacante accede a scripts custom cifrados y los descifra. | Baja | Medio | **6.5** | Cifrado fuerte (AES-256-GCM). Access control estricto. Auditoría de accesos. | Security Lead |
| **RR-UC07-013** | **Rollback Ejecutado Sin Autorización** | Un actor ejecuta rollback sin los permisos adecuados. | Baja | Crítico | **7.5** | Validación estricta de permisos. Justificación obligatoria. Audit trail completo. | Security Lead + Legal |
| **RR-UC07-014** | **Checkpoint Corrupto Tras Fallo** | Un checkpoint se corrompe durante un fallo, imposibilitando el recovery. | Muy Baja | Alto | **6.0** | Validación de integridad de checkpoints. Backup de checkpoints. Recovery manual. | SRE Lead + DBA |
| **RR-UC07-015** | **Pérdida de Progreso en Importación** | El progreso de una importación se pierde debido a un fallo del sistema. | Media | Alto | **8.0** | Checkpointing frecuente. Recovery automático. Notificación al usuario. | SRE Lead |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | Requisitos de seguridad (RS-UMA-07-XXX) |
| `06_API_Contract_OpenAPI.md` (UMA-07) | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` (UMA-07) | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` (UMA-07) | Append-only tables, RLS, triggers, optimistic locking, cifrado legacy, circuit breakers |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | **Crítico**: GDPR Art. 25, Legacy data protection |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Compliance_Framework.md` | ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR |

### 18.3. Estándares y Frameworks Externos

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
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25-data-protection-by-design-and-by-default/ | Privacy by Design |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Seguridad de identidad descentralizada |

---

## 19. Historial de Cambios

| Versión | Fecha | Autor Author | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (35 amenazas), OWASP API Security Top 10 (14 amenazas), LINDDUN (12 amenazas), DREAD (scoring), controles de mitigación (Append-Only, Optimistic Locking, mTLS, Circuit Breakers, ZKP, AES-256-GCM, PQC, Sandbox), estrategia de pentesting API + migración + async + rollback + scripts custom, gestión de incidentes de migración/scripts/rollback, 10 ADRs de seguridad y 15 riesgos residuales |

---

## 20. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** OWASP API Security Top 10 Analysis
- **Anexo D:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo E:** DREAD Scoring Matrix
- **Anexo F:** OWASP API Security Checklist for UC07
- **Anexo G:** Migration Security Checklist
- **Anexo H:** Async Processing Security Checklist
- **Anexo I:** Rollback Security Checklist
- **Anexo J:** Script Custom Security Checklist
- **Anexo K:** Incident Response Playbook (PDF)
- **Anexo L:** Append-Only Triggers SQL Scripts
- **Anexo M:** Optimistic Locking Implementation Guide
- **Anexo N:** mTLS Configuration Guide for Regulatory APIs
- **Anexo O:** Circuit Breaker Configuration Guide
- **Anexo P:** ZKP Implementation Guide for Legacy Data
- **Anexo Q:** AES-256-GCM Encryption Guide
- **Anexo R:** Script Encryption Guide
- **Anexo S:** Sandbox Configuration Guide
- **Anexo T:** Distributed Locks Implementation Guide
- **Anexo U:** Publication Firewall SQL Views
- **Anexo V:** Script Sanitization Guide
- **Anexo W:** STRIDE Methodology Guide (Microsoft)
- **Anexo X:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo Y:** OWASP API Security Top 10 Documentation
- **Anexo Z:** ISO 11784/11785 - Microchips de Animales
- **Anexo AA:** UELN Standard (WAHO)
- **Anexo AB:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo AC:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AD:** GDPR Art. 25 - Privacy by Design Guidelines
- **Anexo AE:** W3C DID Core Security Considerations
- **Anexo AF:** Lista de Stud Books Oficiales
- **Anexo AG:** Lista de Formatos Legacy Soportados
- **Anexo AH:** Lista de Lenguajes de Script Soportados
- **Anexo AI:** Lista de Módulos Permitidos en Sandbox
- **Anexo AJ:** Procedimiento de Rotación de Claves de Cifrado
- **Anexo AK:** Procedimiento de Auditoría de Scripts Custom
- **Anexo AL:** Procedimiento de Recovery de Checkpoints
- **Anexo AM:** Procedimiento de Notificación de Breach de Datos Legacy

---

<div align="center">
<i>馬 — "Caballo" — Seguridad, integridad de migración, protección de datos legacy y compliance ético como pilares del procesamiento masivo en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-07. Acceso obligatorio para CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>