# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs, Ethics Board y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP API Security Top 10, NIST SP 800-30, ISO 27005, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16, WAHO Naming Rules  
> **Mermaid Version:** 11.x (flowchart con subgraphs)  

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
- [9. Seguridad del Identity Lifecycle](#9-seguridad-del-identity-lifecycle)
- [10. Seguridad del Async Processing Lifecycle](#10-seguridad-del-async-processing-lifecycle)
- [11. Seguridad en Integraciones Regulatorias](#11-seguridad-en-integraciones-regulatorias)
- [12. Estrategia de Pruebas de Penetración (Pentesting)](#12-estrategia-de-pruebas-de-penetración-pentesting)
- [13. Gestión de Incidentes y Respuesta](#13-gestión-de-incidentes-y-respuesta)
- [14. ADRs de Seguridad](#14-adrs-de-seguridad)
- [15. Riesgos Residuales Específicos](#15-riesgos-residuales-específicos)
- [16. Referencias Cruzadas](#16-referencias-cruzadas)
- [17. Historial de Cambios](#17-historial-de-cambios)
- [18. Anexos](#18-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Security Threats** presenta el análisis exhaustivo de amenazas para el caso de uso **UMA-09: Gestionar Nombres y Alias**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia), UC09 implica una **operación de gestión de identidad nominal con validación multi-nivel, sincronización asíncrona con Stud Books, justificación cifrada, autenticación fuerte con MFA y auditoría criptográfica** con particularidades críticas desde el punto de vista de seguridad y privacidad:

- **Gestión dinámica** de nombres registrados, nombres de establo, alias y apodos
- **Validación multi-nivel** con reglas de nomenclatura de Stud Books (WAHO)
- **Verificación externa** de unicidad con APIs de Stud Books
- **Justificación obligatoria** para cambios de nombre oficial (mínimo 50 caracteres, cifrada con AES-256-GCM)
- **Autenticación fuerte** con MFA para cambios críticos
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
- **Fallback asíncrono** cuando APIs externas no responden
- **Integración bidireccional** con Stud Books oficiales
- **Prevención de fraude** mediante auditoría criptográfica
- **Cumplimiento de estándares** WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos de la gestión de identidad nominal y sincronización con Stud Books
2. **Evaluar riesgos** de integridad del audit trail, justificaciones cifradas y nombres
3. **Definir controles técnicos** para APIs regulatorias, circuit breakers y append-only enforcement
4. **Garantizar compliance** con WAHO, ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5 y 16
5. **Servir como input** para el Threat Model global y equipos de Legal/Compliance/DPO
6. **Documentar estrategias** de fallback graceful y reconciliación
7. **Proteger justificaciones** contra accesos no autorizados (GDPR Art. 5 y 16)
8. **Proteger historial inmutable** contra manipulación
9. **Proteger procesamiento masivo** contra ataques de denegación de servicio
10. **Proteger lista negra** contra manipulación
11. **Proteger sincronización** contra ejecución no autorizada
12. **Proteger integración** con Stud Books

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque de identidad nominal** (nombre, alias, historial, solicitud, justificación)
- ✅ **Límites de confianza transaccionales** (Unit of Work, ACID boundaries, optimistic locking)
- ✅ **Análisis STRIDE** completo (35 amenazas específicas de UC09)
- ✅ **Análisis OWASP API Security Top 10** (14 amenazas específicas de API)
- ✅ **Análisis LINDDUN** para privacidad de justificaciones, nombres e historial
- ✅ **Matriz DREAD** para priorización de riesgos
- ✅ **Controles de mitigación** (mTLS, Append-Only triggers, Optimistic Locking, Circuit Breakers, ZKP, AES-256-GCM, PQC, Stud Book invalidation)
- ✅ **Estrategia de Pentesting** (OWASP API Security Top 10 + identidad + sincronización + reconciliación)
- ✅ **Playbooks de incidentes** regulatorios, legales, éticos y de Stud Book
- ✅ **10 ADRs de seguridad** y **15 riesgos residuales**

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad e Integridad CRUD+Identity+Async+Rollback)

| Amenaza | Descripción | Ejemplo en UC09 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de APIs regulatorias, Stud Book o WAHO | Atacante intercepta y falsifica respuesta de Stud Book API. |
| **T**ampering | Alteración del audit trail, historial, nombres o justificaciones | Modificar `audit_entries` para ocultar un cambio de nombre, o alterar `historial_nombres`. |
| **R**epudiation | Negación de una solicitud de cambio, registro de alias o desactivación | El Propietario niega haber solicitado un cambio de nombre; el Coordinador niega haber registrado un alias. |
| **I**nformation Disclosure | Fuga de justificaciones, nombres privados o historial | Revelar públicamente justificaciones privadas, o filtrar historial de cambios. |
| **D**enial of Service (DoS) | Bloqueo de la gestión de nombres, sincronización o reconciliación | Flood de requests para agotar locks de optimistic locking, o saturar job scheduler. |
| **E**levation of Privilege | Bypass de validaciones de nombre, lista negra o justificación | Forzar la ejecución de un cambio de nombre sin validación de formato. |

### 2.2. OWASP API Security Top 10 (Amenazas Específicas de API)

| # | Amenaza API | Descripción | Ejemplo en UC09 |
|---|-------------|-------------|-----------------|
| **API1** | **Broken Object Level Authorization (BOLA)** | Acceso a nombres de otro tenant | Atacante consulta nombre de otro santuario. |
| **API2** | **Broken Authentication** | Robo de tokens o sesiones | Atacante usa token expirado para solicitar cambio de nombre. |
| **API3** | **Broken Object Property Level Authorization** | Mass assignment en campos protegidos | Inyectar `estado: 'Desactivado'` en request de solicitud. |
| **API4** | **Unrestricted Resource Consumption** | Agotamiento de recursos por justificaciones largas | Flood de justificaciones de 1000 caracteres para agotar storage. |
| **API5** | **Broken Function Level Authorization** | Acceso a funciones de rollback sin permisos | Coordinador ejecuta rollback sin rol adecuado. |
| **API6** | **Unrestricted Access to Sensitive Business Flows** | Automatización de solicitudes masivas | Bot ejecuta miles de solicitudes falsas. |
| **API7** | **Server Side Request Forgery (SSRF)** | Inyección de URLs maliciosas en callbacks | Inyectar URL interna en `stud_book_ref`. |
| **API8** | **Security Misconfiguration** | Configuración incorrecta de Stud Book | Stud Book sin invalidación rápida configurada. |
| **API9** | **Improper Inventory Management** | Uso de APIs deprecadas | Usar versión antigua de API WAHO. |
| **API10** | **Unsafe Consumption of APIs** | Consumo inseguro de APIs de Stud Book | No validar schema de respuesta de Stud Book. |

### 2.3. LINDDUN (Privacidad de Justificaciones, Nombres e Historial)

| Amenaza | Descripción | Ejemplo en UC09 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de nombres con equinos específicos | Cruzar nombres para identificar equinos en diferentes santuarios. |
| **I**dentifiability | Identificación del Propietario que solicitó el cambio | Actor DID en `audit_entries`. |
| **N**on-repudiation | Imposibilidad de negar (Privacidad) | Obligar al Propietario a revelar su identidad para solicitar cambio. |
| **D**etectability | Detección de patrones de solicitud | Monitorizar la cola de solicitudes para inferir operativos masivos. |
| **D**isclosure | Revelación de justificaciones, nombres o historial | Exponer el contenido completo de justificaciones privadas. |
| **U**nawareness | Falta de conciencia | El Propietario no sabe que sus solicitudes fueron procesadas. |
| **N**on-compliance | Incumplimiento de retención del audit trail | Eliminar entradas de `audit_entries` violando append-only. |

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Cliente["Zona de Cliente (No Confiable)"]
        Attacker["Actor Malicioso<br/>(Propietario/Coordinador)"]
        App["WebForm / MobileApp"]
    end

    subgraph DMZ["Zona Semi-Confiable (API Gateway / DMZ)"]
        Gateway["API Gateway<br/>(WAF, Rate Limiting)"]
    end

    subgraph Internal["Zona Confiable (Red Interna / VPC)"]
        UMA["UMA Engine<br/>(Gestion Identidad Nominal)"]
        Validation["Validation Services<br/>(Multi-nivel)"]
        Jobs["Job Services<br/>(Async Processing)"]
        Checkpoint["Checkpoint Services<br/>(Recovery)"]
        DB["PostgreSQL<br/>(ACID, Append-Only, Optimistic Locking)"]
        Redis["Redis<br/>(Cache, Circuit Breakers, Locks, Checkpoints)"]
    end

    subgraph External["Zona de Integraciones Regulatorias (Extranet/Internet)"]
        WAHO["WAHO API"]
        StudBook["Stud Book APIs"]
        SENASA["SENASA API"]
        UMA01["UMA-01"]
        UMA02["UMA-02"]
        UMA03["UMA-03"]
        UMA04["UMA-04"]
    end

    subgraph Crypto["Zona Criptografica (KIZUSHI + S3 WORM)"]
        KIZUSHI["KIZUSHI<br/>(PQC + LTV)"]
        S3WORM["S3 WORM<br/>(Justificaciones + LTV)"]
    end

    Cliente -->|1: TLS 1.3 + JWT| DMZ
    DMZ -->|2: mTLS + Internal Auth| Internal
    Internal -->|3: mTLS + Payload Signing| External
    Internal -->|4: mTLS + PQC Signatures| Crypto

    Attacker --> App
    App --> Gateway
    Gateway --> UMA
    UMA --> DB
    UMA --> Redis
    Validation --> WAHO
    UMA --> StudBook
    UMA --> SENASA
    UMA --> UMA01
    UMA --> UMA02
    UMA --> UMA03
    UMA --> UMA04
    UMA --> KIZUSHI
    KIZUSHI --> S3WORM

    classDef untrusted fill:#c0392b,stroke:#922b21,color:#fff
    classDef semi fill:#f39c12,stroke:#d35400,color:#fff
    classDef trusted fill:#27ae60,stroke:#1e8449,color:#fff
    classDef crypto fill:#8e44ad,stroke:#6c3483,color:#fff

    class Cliente untrusted
    class DMZ semi
    class Internal trusted
    class External trusted
    class Crypto crypto
```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **Tabla `audit_entries`** | Integridad | 🔴 Crítica | Pérdida de audit trail legal, incumplimiento ISO 27001/SOC 2. |
| **Tabla `historial_nombres`** | Integridad | 🔴 Crítica | Pérdida de trazabilidad de cambios, violación WAHO. |
| **Tabla `justificaciones`** | Privacidad | 🔴 Crítica | Fuga de datos personales, violación de GDPR Art. 5 y 16. |
| **Tabla `nombres`** | Integridad | 🟠 Alta | Registros falsos de nombres. |
| **Tabla `solicitudes_cambio`** | Integridad | 🟠 Alta | Solicitudes alteradas, pérdida de trazabilidad. |
| **Tabla `lista_negra`** | Integridad | 🟠 Alta | Lista negra manipulada, nombres ofensivos permitidos. |
| **Credenciales APIs Stud Book/WAHO** | Acceso | 🔴 Crítica | Falsificación de validaciones externas. |
| **Claves de Firma PQC (KIZUSHI)** | Criptografía | 🔴 Crítica | Falsificación de eventos de gestión, invalidez legal. |
| **Claves de Cifrado de Justificaciones** | Criptografía | 🔴 Crítica | Acceso a justificaciones sin autorización. |
| **LTV Archives en S3 WORM** | Integridad | 🔴 Crítica | Pérdida de validez legal de reportes. |
| **Circuit Breaker State** | Resiliencia | 🟠 Alta | Cascading failures, degradación de servicio. |
| **Distributed Locks** | Concurrencia | 🟠 Alta | Ejecución duplicada de jobs, race conditions. |
| **Stud Book Cache** | Integridad | 🟠 Alta | Validaciones obsoletas o manipuladas. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC09

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-----------|---------|---------------------|------------------|---------|------|-------|--------|
| **T-UC09-001** | **Spoofing** | Suplantación de respuesta de Stud Book | StudBookIntegration | DNS Spoofing / MitM en API Stud Book | Alto | Baja | **8.5** | Mitigado |
| **T-UC09-002** | **Spoofing** | Suplantación de respuesta de WAHO | WAHORulesAdapter | DNS Spoofing / MitM en API WAHO | Alto | Baja | **8.5** | Mitigado |
| **T-UC09-003** | **Spoofing** | Suplantación de respuesta de SENASA | SENASANotifier | DNS Spoofing / MitM en API SENASA | Alto | Baja | **8.5** | Mitigado |
| **T-UC09-004** | **Tampering** | Modificación de `audit_entries` (borrar registro) | PostgreSQL | Acceso directo a BD o inyección SQL | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC09-005** | **Tampering** | Alteración del campo `version` para bypass de optimistic locking | Nombre Entity | Inyección en el proceso de versionado | Alto | Baja | **8.0** | Mitigado |
| **T-UC09-006** | **Tampering** | Modificación de `historial_nombres` | HistorialNombre Entity | Acceso no autorizado a BD | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC09-007** | **Tampering** | Alteración de `justificaciones.texto_cifrado` | Justificacion Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC09-008** | **Tampering** | Modificación de `lista_negra` | ListaNegra Entity | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC09-009** | **Tampering** | Alteración del estado de circuit breaker en Redis | CircuitBreaker | Acceso no autorizado a Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC09-010** | **Tampering** | Manipulación de jobs en Redis | Job Scheduler | Acceso no autorizado a Redis | Alto | Media | **8.5** | Mitigado |
| **T-UC09-011** | **Tampering** | Modificación de `solicitudes_cambio` para alterar estado | SolicitudCambioNombre Entity | Inyección SQL o manipulación de API | Alto | Baja | **8.0** | Mitigado |
| **T-UC09-012** | **Repudiation** | Negación de la solicitud de cambio por parte del Propietario | SolicitudCambioNombre Entity | Falta de firma PQC en el registro | Medio | Media | **7.0** | Mitigado |
| **T-UC09-013** | **Repudiation** | Negación de la ejecución de reconciliación | ReconciliationService | Falta de firma del Coordinador | Alto | Baja | **8.0** | Mitigado |
| **T-UC09-014** | **Repudiation** | Negación del rollback por parte del Administrador | RollbackManager | Falta de firma del Admin | Crítico | Baja | **9.0** | Mitigado |
| **T-UC09-015** | **Info Disclosure** | Fuga del valor completo del checksum en perfil público | OMOTE / Publication Firewall | Query no autorizada a vista pública | Alto | Media | **8.0** | Mitigado |
| **T-UC09-016** | **Info Disclosure** | Fuga de justificaciones cifradas | Justificacion Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC09-017** | **Info Disclosure** | Revelación de nombres privados en logs | Nombre Entity | Logs no sanitizados en errores de API | Alto | Media | **8.0** | Mitigado |
| **T-UC09-018** | **Info Disclosure** | Fuga de historial de cambios | HistorialNombre Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC09-019** | **Info Disclosure** | Fuga de contenido de solicitudes | SolicitudCambioNombre Entity | Acceso no autorizado a storage | Alto | Media | **8.0** | Mitigado |
| **T-UC09-020** | **DoS** | Agotamiento de storage por justificaciones largas | Justificacion | Flood de justificaciones de 1000 caracteres | Alto | Media | **7.5** | Mitigado |
| **T-UC09-021** | **DoS** | Agotamiento de locks de BD por requests concurrentes | PostgreSQL | Flood de requests al mismo `nombre_id` | Medio | Media | **7.5** | Mitigado |
| **T-UC09-022** | **DoS** | Saturación de job scheduler | JobSchedulerService | Flood de jobs | Medio | Baja | **6.0** | Mitigado |
| **T-UC09-023** | **Elevation of Privilege** | Bypass de validación de nombre | ValidadorNombres | Manipulación de payload o cache poisoning | Crítico | Baja | **9.0** | Mitigado |
| **T-UC09-024** | **Elevation of Privilege** | Forzar ejecución de solicitud maliciosa | GestorSolicitudes | Inyección de código en solicitud | Crítico | Baja | **9.0** | Mitigado |
| **T-UC09-025** | **Elevation of Privilege** | Forzar rollback sin permisos | RollbackManager | Bypass de validación de permisos | Crítico | Baja | **9.0** | Mitigado |
| **T-UC09-026** | **Elevation of Privilege** | Forzar transición de estado inválida en nombre | EstadoNombre | Manipulación de parámetros en API | Alto | Baja | **8.5** | Mitigado |
| **T-UC09-027** | **Elevation of Privilege** | Cancelar alertas de re-verificación de otro tenant | AlertCanceller | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **T-UC09-028** | **Elevation of Privilege** | Inyección de mass assignment en `SolicitudCambioCommand` | API Endpoint | Envío de campos no permitidos (ej: `estado: 'Desactivado'`) | Alto | Media | **8.5** | Mitigado |
| **T-UC09-029** | **Spoofing** | Suplantación de identidad del Propietario | GestorSolicitudes | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC09-030** | **Spoofing** | Suplantación de identidad del Coordinador | GestorAlias | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC09-031** | **Spoofing** | Suplantación de identidad del Administrador | RollbackManager | Robo de token JWT o sesión | Crítico | Baja | **9.0** | Mitigado |
| **T-UC09-032** | **Tampering** | Modificación de `stud_book_refs` | StudBookRef Entity | Acceso a storage | Alto | Baja | **8.0** | Mitigado |
| **T-UC09-033** | **Tampering** | Alteración de `jobs_reintento` | Job Entity | Acceso no autorizado a Redis/BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC09-034** | **Tampering** | Modificación de metadatos de LTV Archive en S3 | S3 WORM | Compromiso de credenciales de AWS | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC09-035** | **Info Disclosure** | Fuga de datos en respuesta de error (stack trace) | API Gateway | Configuración incorrecta de manejo de errores | Medio | Alta | **7.5** | Mitigado |

### 4.2. Controles Específicos para Amenazas STRIDE

| Amenaza | Control de Mitigación | Implementación |
|---------|----------------------|----------------|
| **T-UC09-001 a T-UC09-003** | mTLS + Payload Signing + Certificate Pinning | StudBookClient, WAHOClient, SENASAClient |
| **T-UC09-004** | Append-Only Triggers + PQC Signatures | AuditTrailManager con KIZUSHI WORM |
| **T-UC09-005** | Optimistic Locking con campo `version` | Nombre, SolicitudCambioNombre entities |
| **T-UC09-006** | Append-Only Triggers + PQC Signatures | HistorialNombre con KIZUSHI WORM |
| **T-UC09-007** | AES-256-GCM Encryption | GestorJustificaciones |
| **T-UC09-008** | Database Constraints + Audit Trail | ListaNegra entity con triggers |
| **T-UC09-009** | Redis Access Control + State Verification | CircuitBreaker con signed state |
| **T-UC09-010** | Redis Access Control + Audit Trail | JobSchedulerService con audit |
| **T-UC09-011** | Database Constraints + Audit Trail | SolicitudCambioNombre entity con triggers |
| **T-UC09-012 a T-UC09-014** | PQC Signatures + Digital Signatures | AuditEntry con firmas PQC |
| **T-UC09-015** | Publication Firewall + Data Masking | Vistas SQL con masking |
| **T-UC09-016 a T-UC09-019** | AES-256-GCM Encryption + Access Control | GestorJustificaciones |
| **T-UC09-020 a T-UC09-022** | Rate Limiting + Circuit Breakers | API Gateway + Resilience4j |
| **T-UC09-023 a T-UC09-028** | Input Validation + DTOs Estrictos + Triggers | Validators + Database Constraints |
| **T-UC09-029 a T-UC09-031** | OAuth 2.0 + MFA + KYC | SHUGO IAM + HITO |
| **T-UC09-032** | AES-256-GCM Encryption | StudBookRef encryption |
| **T-UC09-033** | Redis Access Control + Audit Trail | JobSchedulerService con audit |
| **T-UC09-034** | AWS KMS + S3 Object Lock | SealingManager con WORM |
| **T-UC09-035** | Error Sanitization + Generic Messages | API Gateway error handling |

---

## 5. Análisis de Amenazas OWASP API Security Top 10

### 5.1. Catálogo de Amenazas API para UC09

| ID | Categoría OWASP API | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|---------------------|---------|---------------------|------------------|---------|------|-------|--------|
| **API-UC09-001** | **API1: BOLA** | Acceso a nombre de otro tenant | NombreController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC09-002** | **API1: BOLA** | Acceso a justificación de otro tenant | JustificacionController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC09-003** | **API1: BOLA** | Acceso a historial de otro tenant | HistorialController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC09-004** | **API2: Broken Auth** | Uso de token expirado | API Gateway | Falta de validación de expiración | Alto | Media | **8.0** | Mitigado |
| **API-UC09-005** | **API2: Broken Auth** | Robo de token JWT | SHUGO IAM | Falta de MFA | Crítico | Baja | **9.0** | Mitigado |
| **API-UC09-006** | **API3: Mass Assignment** | Inyección de `estado: 'Desactivado'` | NombreController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC09-007** | **API3: Mass Assignment** | Inyección de `activo: false` | NombreController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC09-008** | **API4: Unrestricted Resource** | Agotamiento de storage con justificaciones largas | GestorJustificaciones | Flood de justificaciones de 1000 caracteres | Alto | Media | **7.5** | Mitigado |
| **API-UC09-009** | **API5: Broken Function Level** | Ejecución de rollback sin rol | RollbackController | Fallo en RBAC | Crítico | Baja | **9.0** | Mitigado |
| **API-UC09-010** | **API6: Unrestricted Sensitive Flow** | Solicitud masiva automatizada | NombreController | Falta de rate limiting | Alto | Media | **7.5** | Mitigado |
| **API-UC09-011** | **API7: SSRF** | Inyección de URL maliciosa en `stud_book_ref` | StudBookManager | Falta de validación de URL | Alto | Baja | **8.0** | Mitigado |
| **API-UC09-012** | **API8: Security Misconfiguration** | Stud Book sin invalidación rápida | StudBookManager | Falta de configuración | Alto | Media | **8.0** | Mitigado |
| **API-UC09-013** | **API9: Improper Inventory** | Uso de API Stud Book deprecada | StudBookManager | Falta de versionado | Medio | Media | **6.5** | Mitigado |
| **API-UC09-014** | **API10: Unsafe Consumption** | No validar schema de respuesta de Stud Book | StudBookValidator | Falta de validación | Alto | Media | **8.0** | Mitigado |

### 5.2. Controles Específicos para Amenazas API

| Amenaza API | Control de Mitigación | Implementación |
|-------------|----------------------|----------------|
| **API1: BOLA** | RLS + Tenant Isolation | PostgreSQL policies + `tenant_id` validation |
| **API2: Broken Auth** | OAuth 2.0 + MFA + Token Validation | SHUGO IAM + JWT introspection |
| **API3: Mass Assignment** | DTOs Estrictos + @JsonIgnore | NestJS DTOs + class-validator |
| **API4: Unrestricted Resource** | Rate Limiting + Distributed Locks | API Gateway + Redis locks |
| **API5: Broken Function Level** | RBAC + ABAC + ReBAC | SHUGO TORII + OPA policies |
| **API6: Unrestricted Sensitive Flow** | Rate Limiting + Anomaly Detection | API Gateway + ML-based detection |
| **API7: SSRF** | URL Validation + Allowlist | StudBookManager + allowlist |
| **API8: Security Misconfiguration** | Configuration Management + Monitoring | Helm charts + Prometheus alerts |
| **API9: Improper Inventory** | API Versioning + Deprecation Policy | OpenAPI versioning + sunset headers |
| **API10: Unsafe Consumption** | Schema Validation + Response Sanitization | StudBookValidator + JSON Schema |

---

## 6. Análisis de Privacidad LINDDUN

### 6.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC09-001** | **Linkability** | Vinculación de nombres con equinos específicos | `textos_nombre`, `nombres` | Separación de contextos, acceso restringido a tabla `textos_nombre`. |
| **P-UC09-002** | **Identifiability** | Identificación del Propietario que solicitó el cambio | Actor DID en `audit_entries` | Uso de ZKP para justificaciones sensibles, nunca almacenar DID del Propietario en texto plano en logs. |
| **P-UC09-003** | **Detectability** | Detección de patrones de solicitud para inferir operativos masivos | Timestamps de solicitud, Tenant ID | Minimización de logs, randomización de tiempos de notificación. |
| **P-UC09-004** | **Disclosure** | Revelación del valor completo del checksum en el perfil público | Checksum en `nombres_public_profile` | Publication Firewall con masking (mostrar solo primeros 8 caracteres). |
| **P-UC09-005** | **Unawareness** | Solicitud de cambio sin notificación explícita al propietario | Nombre, PII del propietario | Validación de nombre vía HITO antes de permitir la solicitud. |
| **P-UC09-006** | **Non-compliance** | Eliminación o modificación del audit trail (violación de append-only) | `audit_entries` | Triggers append-only en BD, WORM storage en KIZUSHI. |
| **P-UC09-007** | **Linkability** | Vinculación de solicitudes con Propietarios específicos | `solicitudes_cambio` | Cifrado AES-256-GCM, access control estricto. |
| **P-UC09-008** | **Disclosure** | Revelación de contenido de solicitudes en respuesta de error | `solicitudes_cambio.justificacion` | Sanitización de respuestas de error, nunca incluir contenido completo. |
| **P-UC09-009** | **Identifiability** | Identificación del Coordinador que registró alias | `audit_entries.actor_did` | Uso de DID pseudónimo, nunca almacenar DID real en logs. |
| **P-UC09-010** | **Disclosure** | Revelación de datos de checkpoints en logs | `checkpoints_sincronizacion` | Sanitización de logs, PII masking. |
| **P-UC09-011** | **Unawareness** | Procesamiento de nombres sin consentimiento explícito | Nombres, Consentimiento | Consent tracking versionado, validación antes de procesamiento. |
| **P-UC09-012** | **Non-compliance** | Retención de justificaciones más allá del período permitido | `justificaciones` | Retention policies automáticas, purga programada. |

### 6.2. Controles de Privacidad para Justificaciones y Nombres (GDPR Art. 5 y 16)

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | MFAValidator con versioning | `solicitudes_cambio` |
| **Cifrado AES-256-GCM** | GestorJustificaciones con triggers automáticos | `justificaciones.texto_cifrado` |
| **Access Control Estricto** | RLS + roles específicos (uma_app_role, uma_dpo_role) | `justificaciones`, `historial_nombres`, `audit_entries` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `audit_entries` con tipo "Nombre" |
| **Data Minimization** | Solo datos necesarios para gestión | Todos los campos opcionales |
| **Purpose Limitation** | Solo para identificación equina | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `justificaciones` |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para justificaciones | GestorJustificaciones con key rotation |
| **Right to Portability** | JSON export de nombres | Nombre con export |
| **Breach Notification** | Notificación a DPO en 72h | Security incident response plan |

---

## 7. Matriz de Riesgos DREAD

### 7.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Detección) | **Score** | **Prioridad** |
|------------|----------|----------------------|---------------------|------------------------|--------------------|-----------|---------------|
| **T-UC09-004 (Audit Trail Tampering)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por BD) |
| **T-UC09-023 (Name Validation Bypass)** | 10 | 4 | 5 | 1 | 4 | **7.6** | 🟠 Alta |
| **T-UC09-001 (Stud Book Spoofing)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |
| **T-UC09-015 (Checksum Leak)** | 8 | 6 | 5 | 10 | 6 | **7.0** | 🟠 Alta |
| **T-UC09-016 (Justification Theft)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC09-028 (Mass Assignment)** | 8 | 8 | 7 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC09-027 (Cross-Tenant Alert Cancel)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC09-026 (Invalid State Transition)** | 9 | 6 | 6 | 10 | 6 | **7.4** | 🟠 Alta |
| **T-UC09-024 (Malicious Request Execution)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por sandbox) |
| **T-UC09-025 (Rollback Bypass)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |

### 7.2. Mapa de Calor de Riesgos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Critico["Crítico (8.0 - 10.0)"]
        T28["T-UC09-028: Mass Assignment (8.2)"]
        T4["T-UC09-004: Audit Trail Tampering (9.5 Impact)"]
        T6["T-UC09-006: Historial Tampering (9.5 Impact)"]
        T7["T-UC09-007: Justification Tampering (9.0 Impact)"]
        T34["T-UC09-034: LTV Archive Tampering (9.5 Impact)"]
    end

    subgraph Alto["Alto (7.0 - 7.9)"]
        T23["T-UC09-023: Name Validation Bypass (7.6)"]
        T26["T-UC09-026: Invalid State Transition (7.4)"]
        T1["T-UC09-001: Stud Book Spoofing (7.0)"]
        T15["T-UC09-015: Checksum Leak (7.0)"]
        T16["T-UC09-016: Justification Theft (7.0)"]
        T25["T-UC09-025: Rollback Bypass (7.0)"]
        T27["T-UC09-027: Cross-Tenant Alert Cancel (6.8)"]
    end

    subgraph Medio["Medio (5.0 - 6.9)"]
        T20["T-UC09-020: Storage Exhaustion (7.5)"]
        T11["T-UC09-011: Solicitud Tampering (7.0)"]
        T35["T-UC09-035: Stack Trace Leak (7.5)"]
        T5["T-UC09-005: Version Tampering (5.8)"]
        T24["T-UC09-024: Malicious Request Execution (5.6)"]
    end

    subgraph Bajo["Bajo (1.0 - 4.9)"]
        T22["T-UC09-022: Job Scheduler Saturation (6.0)"]
        T12["T-UC09-012: Repudiation (7.0)"]
    end

    classDef critical fill:#c0392b,stroke:#922b21,color:#fff
    classDef high fill:#e67e22,stroke:#d35400,color:#fff
    classDef medium fill:#f39c12,stroke:#d35400,color:#000
    classDef low fill:#27ae60,stroke:#1e8449,color:#fff

    class T28,T4,T6,T7,T34 critical
    class T23,T26,T1,T15,T16,T25,T27 high
    class T20,T11,T35,T5,T24 medium
    class T22,T12 low
```

---

## 8. Controles de Seguridad y Mitigaciones

### 8.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **API Gateway** | Strict Input Validation (Mass Assignment) | T-UC09-028 | DTOs inmutables, `@JsonIgnore` en campos sensibles |
| **API Gateway** | Rate Limiting por Tenant y Endpoint | T-UC09-020, T-UC09-021 | Token bucket algorithm, Redis |
| **Aplicación (UMA)** | Optimistic Locking (`version` field) | T-UC09-005, Race Conditions | Check `version` en UPDATE, rollback si mismatch |
| **Aplicación (UMA)** | State Machine Validation | T-UC09-026 | `EstadoNombre.esTransicionValida()` antes de actualizar |
| **Aplicación (UMA)** | Unit of Work Pattern | T-UC09-004, T-UC09-018 | Transacción ACID, rollback atómico |
| **Aplicación (Validation)** | Hash Verification de Respuestas | T-UC09-001 | SHA-512 hash en cada respuesta |
| **Aplicación (Validation)** | AES-256-GCM Encryption | T-UC09-007, T-UC09-016 | GestorJustificaciones con triggers automáticos |
| **Aplicación (Validation)** | Stud Book Integrity Verification | T-UC09-001 | StudBookManager con validación de respuestas |
| **Base de Datos** | Append-Only Triggers | T-UC09-004, T-UC09-006 | Triggers `prevent_update/delete` en `audit_entries`, `historial_nombres` |
| **Base de Datos** | Row Level Security (RLS) | T-UC09-027, BOLA | `tenant_id = current_setting('app.current_tenant_id')` |
| **Base de Datos** | State Transition Triggers | T-UC09-026 | Triggers que validan transiciones permitidas |
| **Base de Datos** | Encryption Triggers | T-UC09-007, T-UC09-016 | Triggers `cifrar_justificacion` |
| **Base de Datos** | Column-Level Encryption | T-UC09-007, T-UC09-016 | AES-256-GCM para justificaciones |
| **Integraciones** | Mutual TLS (mTLS) | T-UC09-001, T-UC09-002, T-UC09-003 | Certificados X.509 rotados para Stud Book/WAHO/SENASA |
| **Integraciones** | Payload Signing & Nonce | T-UC09-001, T-UC09-002, Replay Attacks | Firma HMAC de requests, timestamps de validez |
| **Integraciones** | Circuit Breakers | T-UC09-022, DoS | Resilience4j, fallback a validación local + flag |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC09-012, T-UC09-013, T-UC09-034 | KIZUSHI WORM, LTV Archives |
| **Criptografía** | Zero-Knowledge Proofs (ZKP) | P-UC09-001, P-UC09-002 | zk-SNARKs para justificaciones |
| **Criptografía** | Distributed Locks | T-UC09-020, T-UC09-021 | Redis lock para solicitudes y reconciliación |
| **Privacidad** | Publication Firewall | P-UC09-004, P-UC09-008 | Vistas SQL con masking, nunca exponer checksum completo |
| **Privacidad** | Metadata Sanitization | P-UC09-010, P-UC09-017 | Nunca incluir contenido completo de justificaciones en respuestas de error |
| **Scheduler** | Job Authentication | T-UC09-033 | JWT + mTLS para Job Scheduler |
| **Stud Book** | Stud Book Invalidation | T-UC09-001 | Invalidación rápida (< 100ms) al cambiar nombre |
| **S3** | S3 Object Lock | T-UC09-034 | WORM storage para justificaciones y LTV Archives |
| **S3** | Bucket Policies | T-UC09-016 | Restricción de acceso por rol |

### 8.2. Ejemplo de Implementación: Prevención de Unsafe Request Execution

**Nivel Base de Datos (PostgreSQL Constraint + Trigger):**

```sql
-- Trigger para prevenir ejecución de solicitud sin validación
CREATE OR REPLACE FUNCTION uma.check_solicitud_before_execution()
RETURNS TRIGGER AS $$
DECLARE
    v_nombre RECORD;
BEGIN
    -- Solo aplicar si la solicitud está siendo ejecutada
    IF NEW.estado = 'Aprobado' AND OLD.estado = 'Pendiente' THEN
        -- Verificar que existe nombre asociado
        SELECT * INTO v_nombre
        FROM uma.nombres
        WHERE id = NEW.nombre_id
        AND estado IN ('Activo', 'PendienteValidacion');
        
        IF v_nombre IS NULL THEN
            RAISE EXCEPTION 'No se puede aprobar solicitud sin nombre activo';
        END IF;
        
        -- Verificar que el nombre no ha sido modificado desde la última validación
        IF NEW.version <> v_nombre.version THEN
            RAISE EXCEPTION 'Nombre modificado desde la última validación';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER solicitudes_check_before_execution
    BEFORE UPDATE OF estado ON uma.solicitudes_cambio
    FOR EACH ROW
    EXECUTE FUNCTION uma.check_solicitud_before_execution();
```

**Nivel Aplicación (GestorSolicitudes):**

```typescript
// application/services/gestor-solicitudes.service.ts
export class GestorSolicitudes {
  async aprobarSolicitud(
    solicitudId: UUID,
    actor: ActorContext
  ): Promise<Result<void, Error>> {
    // 1. Validar que la solicitud existe
    const solicitud = await this.solicitudRepo.findById(solicitudId);
    if (solicitud.isFailure) {
      return Result.fail(new SolicitudNoEncontradaError(solicitudId));
    }
    
    // 2. Validar permisos del actor
    const authzResult = await this.authzVal.checkPermission(
      actor.claims,
      'uma:nombre:approve'
    );
    if (authzResult.isFailure) {
      return Result.fail(authzResult.error);
    }
    
    // 3. Validar estado de la solicitud
    if (solicitud.value.estado !== EstadoSolicitudEnum.Pendiente) {
      return Result.fail(new EstadoSolicitudInvalidoError(solicitud.value.estado));
    }
    
    // 4. Validar integridad de la solicitud
    const integrityResult = await this.validateSolicitudIntegrity(solicitud.value);
    if (integrityResult.isFailure) {
      return Result.fail(integrityResult.error);
    }
    
    // 5. Aprobar solicitud en sandbox
    const resultado = await this.approveSolicitud(solicitud.value);
    
    // 6. Validar solicitud aprobada
    if (resultado.isFailure) {
      return Result.fail(resultado.error);
    }
    
    // 7. Loggear en audit trail
    await this.auditLogger.log({
      type: 'SolicitudAprobada',
      solicitudId,
      actorDID: actor.did,
      timestamp: new Date(),
    });
    
    return Result.ok(undefined);
  }
  
  private async validateSolicitudIntegrity(solicitud: SolicitudCambioNombre): Promise<Result<void, Error>> {
    // Validar checksum
    const checksumValid = await this.checksumCalculator.validate(solicitud.justificacion);
    if (!checksumValid) {
      return Result.fail(new ChecksumInvalidoError());
    }
    
    // Validar cifrado
    if (!solicitud.justificacion.esCifrada()) {
      return Result.fail(new JustificacionNoCifradaError());
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 9. Seguridad del Identity Lifecycle

### 9.1. Seguridad por Fase del Identity Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Registro de Nombre** | Nombre inválido, formato incorrecto | Validación de formato, tamaño, checksum |
| **Validación Multi-Nivel** | Error de validación, datos malformados | Validación de estructura, tipos, rangos |
| **Cifrado de Justificación** | Error de cifrado, clave comprometida | AES-256-GCM, KMS, key rotation |
| **Almacenamiento** | Acceso no autorizado, pérdida de datos | S3 WORM, RLS, access control |
| **Sincronización con Stud Book** | Spoofing de Stud Book, manipulación de respuesta | mTLS, payload signing, hash verification |
| **Reconciliación** | Inconsistencias no detectadas, manipulación | ReconciliationService con validación |
| **Aplicación de Cambio** | Ejecución maliciosa, escape de sandbox | Sandbox isolation, validación |
| **Distribución** | Manipulación de nombres, cache stale | Stud Book integrity verification, invalidación rápida |
| **Cálculo de Validación** | Error de cálculo, falsificación | ValidadorNombres, validación multi-nivel |
| **Detección de Duplicados** | Falsificación de resultados | Hash verification, mTLS |
| **Asociación con Equino** | Asociación no autorizada | ReBAC, validación de relación |
| **Aplicación de Visibilidad** | Cambio no autorizado | Optimistic locking, validación de permisos |
| **Persistencia** | Error de BD, violación de constraints | Transacción ACID, rollback automático |
| **Notificación** | Spoofing de APIs regulatorias | mTLS, payload signing |

### 9.2. Matriz de Controles por Fase

| Control | Registro | Validación | Cifrado | Almacenamiento | Sincronización | Reconciliación | Aplicación | Distribución | Validación | Detección | Asociación | Visibilidad | Persistencia | Notificación |
|---------|:--------:|:----------:|:-------:|:--------------:|:--------------:|:--------------:|:----------:|:------------:|:----------:|:---------:|:----------:|:-----------:|:------------:|:------------:|
| **Autenticación (OAuth 2.0 + MFA)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Autorización (RBAC + ABAC)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Hash Verification** | ✅ | — | — | — | ✅ | — | ✅ | — | ✅ | ✅ | — | — | — | ✅ |
| **mTLS** | — | — | — | — | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | — | — | ✅ |
| **Payload Signing** | — | — | — | — | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | — | — | ✅ |
| **Sandbox Isolation** | — | — | — | — | — | — | ✅ | — | — | — | — | — | — | — |
| **Optimistic Locking** | — | — | ✅ | — | — | — | — | — | — | — | — | ✅ | — | — |
| **State Transition Validation** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — | — |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RLS** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Event Sourcing** | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | ✅ | — | ✅ |

### 9.3. Seguridad del Validador de Nombres

```typescript
// infrastructure/adapters/validador-nombres.adapter.ts
import { CircuitBreaker } from 'cockatiel';

export class ValidadorNombresAdapter implements IValidadorNombres {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly validators: Map<TipoValidacionEnum, IValidador>,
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

  public async validar(
    texto: TextoNombre
  ): Promise<Result<ValidacionResultado, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:ValidadorNombres`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return Result.fail(new ValidadorNombresUnavailableError());
    }
    
    try {
      // 2. Intentar validación con el validador específico
      const validator = this.validators.get(texto.tipoValidacion);
      if (!validator) {
        return Result.fail(new TipoValidacionNoSoportadoError(texto.tipoValidacion));
      }
      
      const response = await this.circuitBreaker.execute(() =>
        validator.validar(texto, {
          timeout: 5000,
          maxSize: 1000,
        })
      );
      
      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero validación falló
        await this.redisClient.set(`circuit_breaker:ValidadorNombres`, 'CLOSED', 'EX', 60);
        return Result.fail(new ValidadorNombresError(response.status));
      }
      
      // 3. Validar integridad de la respuesta
      const hashValid = this.validateResponseHash(response);
      if (!hashValid) {
        await this.auditLogger.log({
          type: 'ValidadorNombresResponseHashMismatch',
          textoId: texto.id,
          timestamp: new Date()
        });
        return Result.fail(new ValidadorNombresResponseIntegrityError());
      }
      
      // 4. Validar schema de la respuesta
      const schemaValid = this.validateResponseSchema(response.data);
      if (!schemaValid) {
        await this.auditLogger.log({
          type: 'ValidadorNombresResponseSchemaInvalid',
          textoId: texto.id,
          timestamp: new Date()
        });
        return Result.fail(new ValidadorNombresResponseSchemaError());
      }
      
      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:ValidadorNombres`, 'CLOSED', 'EX', 60);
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
      required: ['resultado', 'tipo_validacion', 'fuente_validacion'],
      properties: {
        resultado: { type: 'string' },
        tipo_validacion: { type: 'string' },
        fuente_validacion: { type: 'string' },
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
  ): Promise<Result<JobSincronizacion, Error>> {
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
      const jobResult = JobSincronizacion.crear(jobType);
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
  
  private async executeJobLogic(job: JobSincronizacion): Promise<void> {
    // Lógica específica por tipo de job
    switch (job.tipo) {
      case 'reintentar-notificacion-senasa':
        await this.retrySENASANotification(job.data);
        break;
      case 'reintentar-sincronizacion-studbook':
        await this.retryStudBookSynchronization(job.data);
        break;
      case 'reintentar-reconciliacion':
        await this.retryReconciliation(job.data);
        break;
      case 'reintentar-sincronizacion-uma15':
        await this.retryUMA15Synchronization(job.data);
        break;
      case 'reintentar-sincronizacion-uma16':
        await this.retryUMA16Synchronization(job.data);
        break;
      case 'reintentar-validacion-waho':
        await this.retryWAHOValidation(job.data);
        break;
      default:
        throw new JobTypeNoSoportadoError(job.tipo);
    }
  }
}
```

---

## 11. Seguridad en Integraciones Regulatorias

### 11.1. Matriz de Seguridad de Integraciones

| Integración | Protocolo | Autenticación | Cifrado | Controles Adicionales |
|-------------|-----------|---------------|---------|----------------------|
| **WAHO** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **Stud Books** | HTTPS REST | API Key + mTLS | TLS 1.3 | Payload signing, Hash verification, Circuit breaker, Fallback graceful |
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **UMA-01** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-02** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-03** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-04** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **KIZUSHI** | gRPC + REST | mTLS + JWT | TLS 1.3 | PQC signatures, LTV Archive, WORM storage |
| **Job Scheduler** | REST interno | JWT + mTLS | TLS 1.3 | Distributed locks, Authentication, Audit trail |
| **Reconciliation** | REST interno | JWT + mTLS | TLS 1.3 | Periodic execution, Validation, Audit trail |

### 11.2. Manejo de Fallos de Integración (Resiliencia como Seguridad)

```typescript
// infrastructure/adapters/studbook-regulatory.validator.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class StudBookRegulatoryValidator implements IRegulatoryValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly studBookClient: StudBookHttpClient,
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

  public async sincronizarCambio(
    solicitud: SolicitudCambioNombre
  ): Promise<Result<NotificacionResponse, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:StudBook`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackGraceful(solicitud, 'Circuit breaker abierto');
    }
    
    try {
      // 2. Intentar sincronización con Stud Book
      const response = await this.circuitBreaker.execute(() => 
        this.studBookClient.sincronizarCambio(solicitud, {
          timeout: 2000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(solicitud),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );

      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero sincronización falló
        await this.redisClient.set(`circuit_breaker:StudBook`, 'CLOSED', 'EX', 60);
        return Result.fail(new StudBookValidationError(response.status));
      }

      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:StudBook`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 3. Fallback graceful: Marcar como pendiente de verificación
      return this.fallbackGraceful(solicitud, error.message);
    }
  }
  
  private async fallbackGraceful(
    solicitud: SolicitudCambioNombre,
    reason: string
  ): Promise<Result<NotificacionResponse, Error>> {
    // Loggear el fallo para auditoría
    await this.auditLogger.log({
      type: 'StudBookFallback',
      solicitudId: solicitud.id,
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

## 12. Estrategia de Pruebas de Penetración (Pentesting)

### 12.1. Enfoque de Testing

| Fase | Descripción | Herramientas | Frecuencia |
|------|-------------|--------------|------------|
| **SAST** | Análisis estático de código | SonarQube, Semgrep | Cada PR |
| **DAST API** | Análisis dinámico de API | OWASP ZAP, Burp Suite | Cada deploy a staging |
| **SCA** | Análisis de dependencias | Snyk, Dependabot | Cada PR + semanal |
| **Pentesting Manual** | Pruebas de penetración manuales | Custom scripts, Burp Pro | Anual + post-cambios críticos |
| **Chaos Engineering** | Pruebas de resiliencia regulatoria | Gremlin, Chaos Monkey | Trimestral |

### 12.2. Casos de Prueba Específicos para UC09 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC09 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar consultar nombre de equino de otro tenant. | 403 Forbidden (RLS). |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para solicitar cambio de nombre. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `estado: 'Desactivado'` en el body de solicitud. | Campo ignorado (DTO estricto). |
| **API4** | Unrestricted Resource Consumption | Flood de requests de solicitud al mismo `nombre_id`. | 429 Too Many Requests (Rate Limit). |
| **API5** | Broken Function Level Authorization | Intentar ejecutar rollback con rol `uma:nombre:read`. | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar solicitudes para evadir validaciones. | Bloqueado por validación de nombre + rate limiting. |
| **API7** | Server Side Request Forgery (SSRF) | Inyectar URL maliciosa en `stud_book_ref`. | Validación de allowlist de dominios. |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check con detalles de BD. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada para gestionar nombres. | 410 Gone. |
| **API10** | Unsafe Consumption of APIs | Stud Book comprometida devuelve payload malicioso. | Validación de schema + firma de payload. |

### 12.3. Casos de Prueba Específicos de Seguridad de Identidad

| ID | Categoría | Caso de Prueba UC09 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **ID1** | Integridad de Nombre | Intentar modificar nombre después de solicitud. | 409 Conflict (Optimistic Locking). |
| **ID2** | Validación de Lista Negra | Lista negra no responde por 5 intentos consecutivos. | Circuit breaker abre, fallback a validación local. |
| **ID3** | Compatibilidad de Justificación | Intentar ejecutar justificación con dimensiones inválidas. | 400 Bad Request (Sandbox rejection). |
| **ID4** | Unicidad de Solicitud | Intentar crear dos solicitudes para el mismo nombre simultáneamente. | 409 Conflict (Unicidad validada). |
| **ID5** | Secuencia de Jobs | Flood de requests para agotar cola de jobs. | Rate limiting + distributed lock. |
| **ID6** | Validación Manual | Validador humano intenta aprobar solicitud inválida. | 403 Forbidden (Validación de solicitud). |

### 12.4. Casos de Prueba Específicos de Seguridad de Stud Book

| ID | Categoría | Caso de Prueba UC09 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **SB1** | Stud Book Integrity | Intentar modificar respuesta de Stud Book. | 403 Forbidden (Hash verification). |
| **SB2** | Stud Book Invalidation | Cambiar nombre y verificar invalidación. | Invalidación completa en < 100ms. |
| **SB3** | Stud Book Fallback | Simular caída de Stud Book y verificar fallback. | Fallback a validación local activado. |
| **S3-1** | S3 WORM Integrity | Intentar modificar justificación en S3 WORM. | 403 Forbidden (Object Lock). |
| **S3-2** | S3 Retention | Intentar eliminar justificación antes de 20 años. | 403 Forbidden (Retention policy). |
| **S3-3** | S3 Fallback | Simular caída de S3 y verificar fallback. | Fallback a queue local activado. |

### 12.5. Casos de Prueba Específicos de Seguridad de Rollback

| ID | Categoría | Caso de Prueba UC09 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **RB1** | Autorización de Rollback | Intentar ejecutar rollback sin permiso `uma:nombre:rollback`. | 403 Forbidden. |
| **RB2** | Justificación Obligatoria | Ejecutar rollback sin justificación. | 400 Bad Request (Justificación requerida). |
| **RB3** | Estado de Solicitud | Intentar rollback de solicitud ya completada. | 400 Bad Request (Estado inválido). |
| **RB4** | Rollback Duplicado | Ejecutar rollback dos veces en paralelo. | 409 Conflict (Distributed lock). |
| **RB5** | Rollback Parcial | Intentar rollback de solo algunas solicitudes. | 400 Bad Request (Rollback debe ser completo). |
| **RB6** | Rollback sin Snapshot | Ejecutar rollback sin crear snapshot. | 500 Internal Error (Snapshot requerido). |

---

## 13. Gestión de Incidentes y Respuesta

### 13.1. Playbook de Incidentes para UC09

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Fuga de justificaciones** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `justificaciones`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Fuga de historial** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `historial_nombres`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Ejecución de solicitud maliciosa** | 🔴 Crítica | < 1 hora | 1. Detener ejecución de solicitud. 2. Auditoría de solicitudes. 3. Notificar a Legal. 4. Investigar vector de ataque. | CISO + Legal |
| **Manipulación de audit trail** | 🔴 Crítica | < 1 hora | 1. Aislar instancia de BD. 2. Restaurar desde backup inmutable. 3. Investigar vector de ataque. 4. Notificar a autoridades regulatorias si aplica. | DBA Lead + CISO |
| **Manipulación de solicitud** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `solicitudes_cambio`. 2. Auditoría de solicitudes. 3. Restaurar desde backup. 4. Investigar vector de ataque. | SRE Lead + Security |
| **Compromiso de credenciales de Stud Book** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de Stud Book. 2. Revocar accesos. 3. Auditar solicitudes recientes. 4. Notificar a Stud Book provider. | Integration Lead + Security |
| **Compromiso de credenciales de S3** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de S3. 2. Revocar accesos. 3. Auditar justificaciones recientes. 4. Notificar a AWS. | Integration Lead + Security |
| **Circuit breaker de Stud Book permanentemente abierto** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Reset manual del circuit breaker. 3. Ejecutar job de reconciliación. 4. Notificar a Integration Lead. | Integration Lead + SRE |
| **Job scheduler no ejecuta reintentos** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Ejecutar job manualmente. 3. Verificar distributed locks. 4. Notificar a SRE. | SRE Lead |
| **Agotamiento de storage por justificaciones largas** | 🟠 Alta | < 30 min | 1. Investigar causa raíz. 2. Reset de storage. 3. Notificar a DBA Lead. 4. Auditoría de justificaciones subidas. | DBA Lead + SRE |
| **Ataque DDoS a endpoint de solicitud** | 🟠 Alta | < 15 min | 1. Activar WAF rules. 2. Escalar rate limiting. 3. Habilitar CAPTCHA si aplica. | SRE Lead |
| **Manipulación de lista negra** | 🟠 Alta | < 1 hora | 1. Revertir cambios no autorizados. 2. Auditoría de lista negra. 3. Notificar a propietarios. 4. Investigar vector de ataque. | CISO + Data Architect |
| **Fuga de metadata de nombres** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `textos_nombre`. 2. Notificar a DPO. 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Manipulación de consentimiento** | 🔴 Crítica | < 1 hora | 1. Revocar accesos a tabla `solicitudes_cambio`. 2. Notificar a DPO. 3. Auditoría de consentimientos. 4. Investigar vector de ataque. | DPO + Security |

### 13.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Intentos de bypass de validación de nombre** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Fallos de validación regulatoria (Stud Book/WAHO/SENASA/UMA-15/16)** | > 20% en 5 min | Slack #security-alerts | Activar Circuit Breaker |
| **Modificaciones a tablas append-only** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de transacción + alerta DBA |
| **Optimistic Locking failures** | > 10 / min por nombre | Slack #security-alerts | Rate limiting agresivo |
| **Accesos no autorizados a `justificaciones`** | > 50 / min | PagerDuty (P2) | Bloqueo de IP + rotación de tokens |
| **Intentos de ejecución de solicitud sin validación** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Job Scheduler ejecuciones fuera de horario** | > 0 (cualquier detección) | PagerDuty (P1) | Detener job + auditoría |
| **Circuit breakers abiertos persistentes** | > 1 hora | Slack #ops-alerts | Notificar a Integration Lead |
| **Fugas de justificaciones en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Fugas de historial en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Re-verificaciones masivas no programadas** | > 1000 / hora | PagerDuty (P1) | Detener job + investigación |
| **Transiciones de estado inválidas** | > 0 (cualquier detección) | PagerDuty (P2) | Bloqueo + auditoría |
| **Manipulación de solicitudes** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + auditoría |
| **Consentimientos expirados procesados** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de procesamiento + notificar a DPO |
| **Nombres accedidos sin autorización** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + notificar a DPO |

---

## 14. ADRs de Seguridad

### 14.1. ADR-SEC-UC09-001: Append-Only Enforcement a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** El audit trail de decisiones de identidad nominal, solicitudes y consentimientos es crítico para compliance legal y regulatorio. Un atacante con acceso de escritura a la BD podría alterar el historial.
- **Decisión**: Implementar triggers de base de datos que prevengan explícitamente operaciones UPDATE y DELETE en tablas de auditoría (`audit_entries`, `historial_nombres`).
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de storage.
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 5 y 16.
  - ⚠️ Imposibilidad de corregir errores de datos sin proceso formal de enmienda (insertar nueva fila correctiva).
  - ⚠️ Requiere permisos de DBA elevados para mantenimiento.

### 14.2. ADR-SEC-UC09-002: Optimistic Locking para Prevención de Race Conditions en CRUD+Identity+Async+Rollback

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores (Propietario, Coordinador, Administrador) podrían intentar modificar el mismo nombre, solicitud o visibilidad simultáneamente.
- **Decisión**: Implementar optimistic locking usando el campo `version` en las entidades `Nombre`, `SolicitudCambioNombre`, `VisibilidadNombre`.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones (Lost Update Problem).
  - ✅ Mejor performance que pessimistic locking (sin bloqueos de BD).
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 14.3. ADR-SEC-UC09-003: Mutual TLS (mTLS) para Todas las Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de Stud Book, WAHO, SENASA y UMA-15/16 manejan datos sensibles y decisiones legales/éticas. La autenticación solo por API Key es insuficiente.
- **Decisión**: Requerir mTLS (certificados X.509 mutuos) para todas las comunicaciones con sistemas regulatorios externos.
- **Consecuencias**:
  - ✅ Autenticación fuerte de ambos extremos.
  - ✅ Cifrado de datos en tránsito de extremo a extremo.
  - ✅ Prevención de ataques MitM y spoofing de APIs.
  - ⚠️ Complejidad de gestión de ciclo de vida de certificados.
  - ⚠️ Requiere coordinación con entidades externas para intercambio de certificados.

### 14.4. ADR-SEC-UC09-004: Fail-Closed para Ejecución de Solicitudes, Fail-Open con Flag para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** Si la validación de solicitud falla, no se puede permitir la ejecución (riesgo de seguridad). Si Stud Book o WAHO no responden, se puede permitir la gestión pero marcándola como "pendiente de verificación" (riesgo operativo).
- **Decisión**: Implementar política de seguridad diferenciada: Fail-Closed para ejecución de solicitudes, Fail-Open con flagging para validación regulatoria.
- **Consecuencias**:
  - ✅ Protección de integridad máxima (no se ejecutan solicitudes sin validación).
  - ✅ Continuidad operativa (no se bloquea la gestión por caída de APIs externas).
  - ⚠️ Requiere job de reconciliación para solicitudes "pending_verification".
  - ⚠️ Complejidad de estados intermedios en el dominio.

### 14.5. ADR-SEC-UC09-005: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de Stud Book, WAHO, SENASA y UMA-15/16 pueden fallar repetidamente, causando cascading failures en el sistema.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para Stud Book, WAHO, SENASA, UMA-15 y UMA-16.
- **Consecuencias**:
  - ✅ Prevención de cascading failures.
  - ✅ Estado compartido entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de estado si Redis cae.
  - ⚠️ Necesita fallback a estado por defecto.

### 14.6. ADR-SEC-UC09-006: Zero-Knowledge Proofs (ZKP) para Justificaciones

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones contienen información sensible de los propietarios que no debe revelarse ni siquiera durante el procesamiento.
- **Decisión**: Implementar ZKP (zk-SNARKs) para probar que las justificaciones son válidas sin revelar su contenido.
- **Consecuencias**:
  - ✅ Privacidad de justificaciones garantizada.
  - ✅ Cumplimiento de GDPR Art. 5 y 16.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de implementación de ZKP.
  - ⚠️ Overhead de performance en generación/verificación de pruebas.
  - ⚠️ Requiere expertise en criptografía.

### 14.7. ADR-SEC-UC09-007: Cifrado de Solicitudes

- **Estado**: ✅ Accepted
- **Contexto:** Las solicitudes pueden contener información propietaria que requiere protección especial.
- **Decisión**: Implementar cifrado AES-256-GCM para solicitudes en reposo.
- **Consecuencias**:
  - ✅ Protección de solicitudes.
  - ✅ Cumplimiento de seguridad.
  - ✅ Audit trail específico.
  - ⚠️ Complejidad de cifrado.
  - ⚠️ Overhead de performance.
  - ⚠️ Requiere key management.

### 14.8. ADR-SEC-UC09-008: Distributed Locks para Solicitudes y Reconciliación

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de solicitud y reconciliación deben ser únicas globalmente, incluso en entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para solicitudes y 1h para reconciliación.
- **Consecuencias**:
  - ✅ Prevención de colisiones de solicitud/reconciliación.
  - ✅ Coordinación entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de lock si Redis cae.
  - ⚠️ Necesita monitoring de locks.

### 14.9. ADR-SEC-UC09-009: Stud Book Invalidation Rápida

- **Estado**: ✅ Accepted
- **Contexto:** Al cambiar nombre de un equino, el Stud Book debe invalidar cache rápidamente para evitar servir respuestas obsoletas.
- **Decisión**: Implementar invalidación rápida (< 100ms) en StudBookManager con purge API.
- **Consecuencias**:
  - ✅ Performance global.
  - ✅ Mejor experiencia de usuario.
  - ✅ Reducción de carga en Stud Book.
  - ⚠️ Costo adicional de Stud Book.
  - ⚠️ Complejidad de invalidación.
  - ⚠️ Posible cache stale si invalidación falla.

### 14.10. ADR-SEC-UC09-010: Publication Firewall con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de nombres no deben revelar PII sensible ni detalles de auditoría.
- **Decisión**: Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias**:
  - ✅ Privacidad de datos sensibles.
  - ✅ Cumplimiento de GDPR Art. 5 y 16.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de mantenimiento de vistas.
  - ⚠️ Requiere documentación clara de masking.
  - ⚠️ Necesita testing de vistas.

---

## 15. Riesgos Residuales Específicos

### 15.1. Registro de Riesgos Residuales

| ID | Riesgo Residual | Descripción | Probabilidad | Impacto | Score | Plan de Contingencia | Owner |
|----|-----------------|-------------|--------------|---------|-------|----------------------|-------|
| **RR-UC09-001** | **Compromiso de Credenciales de Stud Book** | Un atacante obtiene las credenciales del Stud Book y falsifica validaciones. | Baja | Crítico | **8.0** | Rotación inmediata de credenciales. Auditoría de validaciones recientes. Notificación a Stud Book provider. | Integration Lead + Security |
| **RR-UC09-002** | **Fallo en Triggers Append-Only** | Un bug en PostgreSQL o un admin con privilegios elevados desactiva los triggers de inmutabilidad. | Muy Baja | Crítico | **7.5** | Monitoring de cambios en schema de BD. Alertas de actividad de superusuarios. Backups inmutables en S3 WORM. | DBA Lead + SRE |
| **RR-UC09-003** | **Race Condition en Optimistic Locking** | Múltiples actores modifican el mismo nombre simultáneamente causando conflictos frecuentes. | Media | Medio | **6.0** | Rate limiting por nombre. Retry automático con backoff. Notificación al usuario. | Architect |
| **RR-UC09-004** | **Fuga de Justificaciones por Error de Configuración** | Un error de configuración expone justificaciones sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC09-005** | **Fuga de Historial por Error de Configuración** | Un error de configuración expone historial sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC09-006** | **Secuencia de Solicitudes Manipulada** | Un atacante con acceso a Redis manipula la secuencia de solicitudes para generar colisiones. | Muy Baja | Alto | **7.0** | Monitoring de secuencias. Alertas de cambios no autorizados. Backup de secuencias. | SRE Lead + Security |
| **RR-UC09-007** | **Job de Reintento No Ejecutado** | El job scheduler no ejecuta el reintento de notificación, dejando al usuario sin notificación válida. | Media | Medio | **6.0** | Monitoring de jobs. Alertas de jobs no ejecutados. Fallback manual. | SRE Lead |
| **RR-UC09-008** | **Solicitud Maliciosa Ejecutada** | Un Propietario sube una solicitud maliciosa que escapa del sandbox. | Muy Baja | Crítico | **7.5** | Sandbox isolation estricto. Validación de sintaxis y seguridad. Auditoría de solicitudes ejecutadas. | Security Lead + Data Architect |
| **RR-UC09-009** | **Stud Book API Cambia Sin Aviso** | El Stud Book cambia su API sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC09-010** | **WAHO API Cambia Sin Aviso** | WAHO cambia su API sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC09-011** | **ZKP Implementation Bug** | Un bug en la implementación de ZKP permite revelar justificaciones. | Muy Baja | Crítico | **7.0** | Auditoría de código ZKP. Testing exhaustivo. Fallback a encryption tradicional. | Crypto Lead + Security |
| **RR-UC09-012** | **Manipulación de Visibilidad por Actor Malicioso** | Un actor malicioso modifica la visibilidad de nombres para alterar el acceso. | Baja | Alto | **7.5** | Audit trail inmutable. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |
| **RR-UC09-013** | **Fuga de Solicitudes** | Un atacante accede a solicitudes cifradas y las descifra. | Baja | Medio | **6.5** | Cifrado fuerte (AES-256-GCM). Access control estricto. Auditoría de accesos. | Security Lead |
| **RR-UC09-014** | **Rollback Ejecutado Sin Autorización** | Un actor ejecuta rollback sin los permisos adecuados. | Baja | Crítico | **7.5** | Validación estricta de permisos. Justificación obligatoria. Audit trail completo. | Security Lead + Legal |
| **RR-UC09-015** | **Snapshot Corrupto Tras Fallo** | Un snapshot se corrompe durante un fallo, imposibilitando el recovery. | Muy Baja | Alto | **6.0** | Validación de integridad de snapshots. Backup de snapshots. Recovery manual. | SRE Lead + DBA |

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | Requisitos de seguridad (RS-UC09-XXX) |
| `06_API_Contract_OpenAPI.md` (UMA-09) | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` (UMA-09) | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` (UMA-09) | Append-only tables, RLS, triggers, optimistic locking, cifrado justificaciones, circuit breakers |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | **Crítico**: GDPR Art. 5 y 16, Justification protection |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Compliance_Framework.md` | WAHO, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR |

### 16.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **STRIDE** | Microsoft | https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats | Análisis de amenazas |
| **LINDDUN** | KU Leuven | https://linddun.org/ | Análisis de privacidad |
| **DREAD** | Microsoft | https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc163292(v=msdn.10) | Priorización de riesgos |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **NIST SP 800-30** | NIST | https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final | Risk Assessment |
| **ISO 27005** | ISO | https://www.iso.org/standard/75281.html | Information Security Risk Management |
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de nomenclatura |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Seguridad de identidad descentralizada |

---

## 17. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (35 amenazas), OWASP API Security Top 10 (14 amenazas), LINDDUN (12 amenazas), DREAD (scoring), controles de mitigación (Append-Only, Optimistic Locking, mTLS, Circuit Breakers, ZKP, AES-256-GCM, PQC, Stud Book Invalidation), estrategia de pentesting API + identidad + Stud Book + rollback, gestión de incidentes de identidad/Stud Book/rollback, 10 ADRs de seguridad y 15 riesgos residuales |

---

## 18. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** OWASP API Security Top 10 Analysis
- **Anexo D:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo E:** DREAD Scoring Matrix
- **Anexo F:** OWASP API Security Checklist for UC09
- **Anexo G:** Identity Security Checklist
- **Anexo H:** Stud Book Security Checklist
- **Anexo I:** Rollback Security Checklist
- **Anexo J:** Incident Response Playbook (PDF)
- **Anexo K:** Append-Only Triggers SQL Scripts
- **Anexo L:** Optimistic Locking Implementation Guide
- **Anexo M:** mTLS Configuration Guide for Regulatory APIs
- **Anexo N:** Circuit Breaker Configuration Guide
- **Anexo O:** ZKP Implementation Guide for Justifications
- **Anexo P:** AES-256-GCM Encryption Guide
- **Anexo Q:** Stud Book Invalidation Guide
- **Anexo R:** S3 WORM Configuration Guide
- **Anexo S:** Distributed Locks Implementation Guide
- **Anexo T:** Publication Firewall SQL Views
- **Anexo U:** Metadata Sanitization Guide
- **Anexo V:** STRIDE Methodology Guide (Microsoft)
- **Anexo W:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo X:** OWASP API Security Top 10 Documentation
- **Anexo Y:** WAHO Naming Rules
- **Anexo Z:** ISO 11784/11785 - Vinculación nombre-microchip
- **Anexo AA:** UELN Standard (WAHO)
- **Anexo AB:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo AC:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AD:** GDPR Art. 5 - Minimización de Datos
- **Anexo AE:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo AF:** W3C DID Core Security Considerations
- **Anexo AG:** Lista de Stud Books Oficiales
- **Anexo AH:** Lista de Palabras Prohibidas (Lista Negra)
- **Anexo AI:** Lista de Reglas de Nomenclatura
- **Anexo AJ:** Lista de Configuraciones de Stud Book
- **Anexo AK:** Procedimiento de Rotación de Claves de Cifrado
- **Anexo AL:** Procedimiento de Auditoría de Solicitudes
- **Anexo AM:** Procedimiento de Recovery de Snapshots
- **Anexo AN:** Procedimiento de Notificación de Breach de Justificaciones
- **Anexo AO:** Procedimiento de Notificación de Breach de Historial

---

<div align="center">
<i>馬 — "Caballo" — Seguridad, integridad de identidad, protección de justificaciones y compliance ético como pilares del procesamiento de gestión nominal en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-09. Acceso obligatorio para CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>