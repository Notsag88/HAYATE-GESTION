# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs, Ethics Board y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP API Security Top 10, NIST SP 800-30, ISO 27005, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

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
- [9. Seguridad del Multimedia Lifecycle](#9-seguridad-del-multimedia-lifecycle)
- [10. Seguridad del Async Processing Lifecycle](#10-seguridad-del-async-processing-lifecycle)
- [11. Seguridad del Rollback Lifecycle](#11-seguridad-del-rollback-lifecycle)
- [12. Seguridad de CDN y S3 WORM](#12-seguridad-de-cdn-y-s3-worm)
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

Este **UC-Specific Security Threats** presenta el análisis exhaustivo de amenazas para el caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva), UC08 implica una **operación de gestión multimedia con procesamiento asíncrono, cifrado de datos sensibles, versionado y eliminación con cuarentena** con particularidades críticas desde el punto de vista de seguridad y privacidad:

- **Subida masiva** de fotos e imágenes de equinos (JPEG, PNG, HEIC, WebP, TIFF)
- **Validación multi-formato** con verificación de integridad y autenticidad
- **Cifrado automático** de fotos con AES-256-GCM al reposo
- **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
- **Geolocalización opcional** con consentimiento explícito del propietario
- **Generación automática de miniaturas** para visualización eficiente
- **Asociación con equinos** específicos con validación de pertenencia
- **Múltiples fotos por equino** con ordenamiento y etiquetado
- **Visibilidad configurable** por foto (pública, privada, restringida)
- **Eliminación segura** con audit trail inmutable y cuarentena de 30 días
- **Versionado de fotos** (reemplazo manteniendo historial)
- **Detección de fotos duplicadas** por hash perceptual (pHash, dHash)
- **Integración bidireccional** con UMA-15 (perfil integral) y UMA-16 (visibilidad)
- **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
- **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos de la gestión multimedia y procesamiento asíncrono
2. **Evaluar riesgos** de integridad del audit trail, miniaturas, versiones y fotos
3. **Definir controles técnicos** para APIs regulatorias, circuit breakers y append-only enforcement
4. **Garantizar compliance** con ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25
5. **Servir como input** para el Threat Model global y equipos de Legal/Compliance/DPO
6. **Documentar estrategias** de fallback graceful y reconciliación
7. **Proteger fotos** contra accesos no autorizados (GDPR Art. 25)
8. **Proteger GPS** contra filtraciones de ubicación
9. **Proteger procesamiento masivo** contra ataques de denegación de servicio
10. **Proteger miniaturas** contra manipulación en CDN
11. **Proteger versionado** contra ejecución no autorizada
12. **Proteger integración** con UMA-15/16

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque de multimedia** (archivo, metadata, miniaturas, versionado, eliminación)
- ✅ **Límites de confianza transaccionales** (Unit of Work, ACID boundaries, optimistic locking)
- ✅ **Análisis STRIDE** completo (35 amenazas específicas de UC08)
- ✅ **Análisis OWASP API Security Top 10** (14 amenazas específicas de API)
- ✅ **Análisis LINDDUN** para privacidad de fotos, GPS y consentimientos
- ✅ **Matriz DREAD** para priorización de riesgos
- ✅ **Controles de mitigación** (mTLS, Append-Only triggers, Optimistic Locking, Circuit Breakers, ZKP, AES-256-GCM, PQC, CDN invalidation)
- ✅ **Estrategia de Pentesting** (OWASP API Security Top 10 + multimedia + async + rollback)
- ✅ **Playbooks de incidentes** regulatorios, legales, éticos y de CDN/S3
- ✅ **10 ADRs de seguridad** y **15 riesgos residuales**

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad e Integridad CRUD+Multimedia+Async+Rollback)

| Amenaza | Descripción | Ejemplo en UC08 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de APIs regulatorias, CDN o S3 | Atacante intercepta y falsifica respuesta de CDN o S3. |
| **T**ampering | Alteración del audit trail, miniaturas, versiones o fotos | Modificar `audit_entries` para ocultar una operación, o alterar `foto_miniaturas` en CDN. |
| **R**epudiation | Negación de una subida, versionado o eliminación | El Coordinador niega haber subido una foto; el Admin niega haber ejecutado rollback. |
| **I**nformation Disclosure | Fuga de fotos, GPS, metadata EXIF o versiones | Revelar públicamente fotos privadas, o filtrar GPS sin consentimiento. |
| **D**enial of Service (DoS) | Bloqueo de la gestión multimedia, generación de miniaturas o versionado | Flood de requests para agotar locks de optimistic locking, o saturar job scheduler. |
| **E**levation of Privilege | Bypass de validaciones de archivo, metadata, versión o eliminación | Forzar la ejecución de una subida sin validación de formato. |

### 2.2. OWASP API Security Top 10 (Amenazas Específicas de API)

| # | Amenaza API | Descripción | Ejemplo en UC08 |
|---|-------------|-------------|-----------------|
| **API1** | **Broken Object Level Authorization (BOLA)** | Acceso a fotos de otro tenant | Atacante consulta foto de otro santuario. |
| **API2** | **Broken Authentication** | Robo de tokens o sesiones | Atacante usa token expirado para subir foto. |
| **API3** | **Broken Object Property Level Authorization** | Mass assignment en campos protegidos | Inyectar `estado: 'Eliminada'` en request de subida. |
| **API4** | **Unrestricted Resource Consumption** | Agotamiento de recursos por archivos grandes | Flood de archivos de 50MB para agotar storage. |
| **API5** | **Broken Function Level Authorization** | Acceso a funciones de rollback sin permisos | Coordinador ejecuta rollback sin rol adecuado. |
| **API6** | **Unrestricted Access to Sensitive Business Flows** | Automatización de subidas masivas | Bot ejecuta miles de subidas falsas. |
| **API7** | **Server Side Request Forgery (SSRF)** | Inyección de URLs maliciosas en callbacks | Inyectar URL interna en `cdn_url` de miniatura. |
| **API8** | **Security Misconfiguration** | Configuración incorrecta de CDN/S3 | CDN sin invalidación rápida configurada. |
| **API9** | **Improper Inventory Management** | Uso de APIs deprecadas | Usar versión antigua de API SENASA. |
| **API10** | **Unsafe Consumption of APIs** | Consumo inseguro de APIs de CDN/S3 | No validar schema de respuesta de CDN. |

### 2.3. LINDDUN (Privacidad de Fotos, GPS y Consentimientos)

| Amenaza | Descripción | Ejemplo en UC08 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de fotos con equinos específicos | Cruzar fotos para identificar equinos en diferentes santuarios. |
| **I**dentifiability | Identificación del Coordinador que subió la foto | Actor DID en `audit_entries`. |
| **N**on-repudiation | Imposibilidad de negar (Privacidad) | Obligar al Coordinador a revelar su identidad para subir foto. |
| **D**etectability | Detección de patrones de subida | Monitorizar la cola de subidas para inferir operativos masivos. |
| **D**isclosure | Revelación de fotos, GPS o metadata | Exponer el contenido completo de fotos privadas. |
| **U**nawareness | Falta de conciencia | El Coordinador no sabe que sus fotos fueron procesadas. |
| **N**on-compliance | Incumplimiento de retención del audit trail | Eliminar entradas de `audit_entries` violando append-only. |

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Cliente["Zona de Cliente (No Confiable)"]
        Attacker["Actor Malicioso<br/>(Coordinador/Admin/Propietario)"]
        App["WebForm / MobileApp"]
    end

    subgraph DMZ["Zona Semi-Confiable (API Gateway / DMZ)"]
        Gateway["API Gateway<br/>(WAF, Rate Limiting)"]
    end

    subgraph Internal["Zona Confiable (Red Interna / VPC)"]
        UMA["UMA Engine<br/>(Gestion Multimedia)"]
        Multimedia["Multimedia Services<br/>(Parseo + Transformacion + Miniaturas)"]
        Jobs["Job Services<br/>(Async Processing)"]
        Checkpoint["Checkpoint Services<br/>(Recovery)"]
        DB["PostgreSQL<br/>(ACID, Append-Only, Optimistic Locking)"]
        Redis["Redis<br/>(Cache, Circuit Breakers, Locks, Checkpoints)"]
    end

    subgraph External["Zona de Integraciones Regulatorias (Extranet/Internet)"]
        SENASA["SENASA API"]
        StudBook["Stud Book APIs"]
        UMA15["UMA-15"]
        UMA16["UMA-16"]
        CDN["CDN Provider"]
        S3["S3 WORM"]
    end

    subgraph Crypto["Zona Criptografica (KIZUSHI + S3 WORM)"]
        KIZUSHI["KIZUSHI<br/>(PQC + LTV)"]
        S3WORM["S3 WORM<br/>(Fotos + Miniaturas + LTV)"]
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
    Multimedia --> CDN
    Multimedia --> S3
    Jobs --> Redis
    Checkpoint --> Redis
    UMA --> UMA15
    UMA --> UMA16
    UMA --> SENASA
    UMA --> StudBook
    UMA --> KIZUSHI
    KIZUSHI --> S3WORM
```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **Tabla `audit_entries`** | Integridad | 🔴 Crítica | Pérdida de audit trail legal, incumplimiento ISO 27001/SOC 2. |
| **Tabla `archivos_foto`** | Privacidad | 🔴 Crítica | Fuga de fotos, violación de GDPR Art. 25. |
| **Tabla `ubicaciones_gps`** | Privacidad | 🔴 Crítica | Fuga de ubicación de equinos/propietarios. |
| **Tabla `consentimientos_geolocalizacion`** | Integridad | 🔴 Crítica | Manipulación de consentimientos, violación GDPR Art. 25. |
| **Tabla `fotos`** | Integridad | 🟠 Alta | Registros falsos de fotos. |
| **Tabla `foto_versiones`** | Integridad | 🟠 Alta | Versiones alteradas, pérdida de historial. |
| **Tabla `foto_miniaturas`** | Integridad | 🟠 Alta | Miniaturas manipuladas en CDN. |
| **Credenciales APIs CDN/S3** | Acceso | 🔴 Crítica | Falsificación de almacenamiento/distribución. |
| **Claves de Firma PQC (KIZUSHI)** | Criptografía | 🔴 Crítica | Falsificación de eventos de gestión, invalidez legal. |
| **Claves de Cifrado de Fotos** | Criptografía | 🔴 Crítica | Acceso a fotos sin autorización. |
| **Claves de Cifrado de GPS** | Criptografía | 🔴 Crítica | Acceso a ubicación sin autorización. |
| **LTV Archives en S3 WORM** | Integridad | 🔴 Crítica | Pérdida de validez legal de reportes. |
| **Circuit Breaker State** | Resiliencia | 🟠 Alta | Cascading failures, degradación de servicio. |
| **Distributed Locks** | Concurrencia | 🟠 Alta | Ejecución duplicada de jobs, race conditions. |
| **CDN Cache** | Integridad | 🟠 Alta | Miniaturas obsoletas o manipuladas. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC08

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-----------|---------|---------------------|------------------|---------|------|-------|--------|
| **T-UC08-001** | **Spoofing** | Suplantación de respuesta de CDN | CDNManager | DNS Spoofing / MitM en API CDN | Alto | Baja | **8.5** | Mitigado |
| **T-UC08-002** | **Spoofing** | Suplantación de respuesta de S3 | S3Manager | DNS Spoofing / MitM en API S3 | Alto | Baja | **8.5** | Mitigado |
| **T-UC08-003** | **Spoofing** | Suplantación de respuesta de UMA-15 | UMA15Integration | DNS Spoofing / MitM en API UMA-15 | Alto | Baja | **8.5** | Mitigado |
| **T-UC08-004** | **Tampering** | Modificación de `audit_entries` (borrar registro) | PostgreSQL | Acceso directo a BD o inyección SQL | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC08-005** | **Tampering** | Alteración del campo `version` para bypass de optimistic locking | Foto Entity | Inyección en el proceso de versionado | Alto | Baja | **8.0** | Mitigado |
| **T-UC08-006** | **Tampering** | Modificación de `foto_miniaturas` en CDN | CDN | Acceso no autorizado a CDN | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC08-007** | **Tampering** | Alteración de `archivos_foto.datos_cifrados` | ArchivoFoto Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC08-008** | **Tampering** | Modificación de `foto_versiones` | FotoVersion Entity | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC08-009** | **Tampering** | Alteración del estado de circuit breaker en Redis | CircuitBreaker | Acceso no autorizado a Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC08-010** | **Tampering** | Manipulación de jobs en Redis | Job Scheduler | Acceso no autorizado a Redis | Alto | Media | **8.5** | Mitigado |
| **T-UC08-011** | **Tampering** | Modificación de `visibilidades_foto` para alterar acceso | VisibilidadFoto Entity | Inyección SQL o manipulación de API | Alto | Baja | **8.0** | Mitigado |
| **T-UC08-012** | **Repudiation** | Negación de la subida de foto por parte del Coordinador | Foto Entity | Falta de firma PQC en el registro | Medio | Media | **7.0** | Mitigado |
| **T-UC08-013** | **Repudiation** | Negación de la ejecución de versionado | FotoVersion Entity | Falta de firma del Coordinador | Alto | Baja | **8.0** | Mitigado |
| **T-UC08-014** | **Repudiation** | Negación del rollback por parte del Admin | DeletionManager | Falta de firma del Admin | Crítico | Baja | **9.0** | Mitigado |
| **T-UC08-015** | **Info Disclosure** | Fuga del valor completo del checksum en perfil público | OMOTE / Publication Firewall | Query no autorizada a vista pública | Alto | Media | **8.0** | Mitigado |
| **T-UC08-016** | **Info Disclosure** | Fuga de fotos cifradas | ArchivoFoto Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC08-017** | **Info Disclosure** | Revelación de metadata EXIF en logs | MetadataEXIF Entity | Logs no sanitizados en errores de API | Alto | Media | **8.0** | Mitigado |
| **T-UC08-018** | **Info Disclosure** | Fuga de ubicaciones GPS | UbicacionGPS Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC08-019** | **Info Disclosure** | Fuga de contenido de versiones | FotoVersion Entity | Acceso no autorizado a storage | Alto | Media | **8.0** | Mitigado |
| **T-UC08-020** | **DoS** | Agotamiento de storage por archivos grandes | ArchivoFoto | Flood de archivos de 50MB | Alto | Media | **7.5** | Mitigado |
| **T-UC08-021** | **DoS** | Agotamiento de locks de BD por requests concurrentes | PostgreSQL | Flood de requests al mismo `foto_id` | Medio | Media | **7.5** | Mitigado |
| **T-UC08-022** | **DoS** | Saturación de job scheduler | JobSchedulerService | Flood de jobs | Medio | Baja | **6.0** | Mitigado |
| **T-UC08-023** | **Elevation of Privilege** | Bypass de validación de archivo | FileValidator | Manipulación de payload o cache poisoning | Crítico | Baja | **9.0** | Mitigado |
| **T-UC08-024** | **Elevation of Privilege** | Forzar ejecución de miniatura maliciosa | ThumbnailGenerator | Inyección de código en generación | Crítico | Baja | **9.0** | Mitigado |
| **T-UC08-025** | **Elevation of Privilege** | Forzar rollback sin permisos | DeletionManager | Bypass de validación de permisos | Crítico | Baja | **9.0** | Mitigado |
| **T-UC08-026** | **Elevation of Privilege** | Forzar transición de estado inválida en foto | EstadoFoto | Manipulación de parámetros en API | Alto | Baja | **8.5** | Mitigado |
| **T-UC08-027** | **Elevation of Privilege** | Cancelar alertas de re-verificación de otro tenant | AlertCanceller | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **T-UC08-028** | **Elevation of Privilege** | Inyección de mass assignment en `SubirFotoCommand` | API Endpoint | Envío de campos no permitidos (ej: `estado: 'Eliminada'`) | Alto | Media | **8.5** | Mitigado |
| **T-UC08-029** | **Spoofing** | Suplantación de identidad del Coordinador | FotoCoordinator | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC08-030** | **Spoofing** | Suplantación de identidad del Admin | DeletionManager | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC08-031** | **Spoofing** | Suplantación de identidad del Propietario | ConsentValidator | Robo de token JWT o sesión | Crítico | Baja | **9.0** | Mitigado |
| **T-UC08-032** | **Tampering** | Modificación de `foto_miniaturas.cdn_url` | FotoMiniatura Entity | Acceso a storage | Alto | Baja | **8.0** | Mitigado |
| **T-UC08-033** | **Tampering** | Alteración de `jobs_reintento` | Job Entity | Acceso no autorizado a Redis/BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC08-034** | **Tampering** | Modificación de metadatos de LTV Archive en S3 | S3 WORM | Compromiso de credenciales de AWS | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC08-035** | **Info Disclosure** | Fuga de datos en respuesta de error (stack trace) | API Gateway | Configuración incorrecta de manejo de errores | Medio | Alta | **7.5** | Mitigado |

### 4.2. Controles Específicos para Amenazas STRIDE

| Amenaza | Control de Mitigación | Implementación |
|---------|----------------------|----------------|
| **T-UC08-001 a T-UC08-003** | mTLS + Payload Signing + Certificate Pinning | CDNClient, S3Client, UMA15Client |
| **T-UC08-004** | Append-Only Triggers + PQC Signatures | AuditTrailManager con KIZUSHI WORM |
| **T-UC08-005** | Optimistic Locking con campo `version` | Foto, FotoVersion entities |
| **T-UC08-006** | CDN Integrity Verification + Hash Checking | CDNManager con validación de miniaturas |
| **T-UC08-007** | AES-256-GCM Encryption | PhotoEncryptor |
| **T-UC08-008** | Database Constraints + Audit Trail | FotoVersion entity con triggers |
| **T-UC08-009** | Redis Access Control + State Verification | CircuitBreaker con signed state |
| **T-UC08-010** | Redis Access Control + Audit Trail | JobSchedulerService con audit |
| **T-UC08-011** | Database Constraints + Audit Trail | VisibilidadFoto entity con triggers |
| **T-UC08-012 a T-UC08-014** | PQC Signatures + Digital Signatures | AuditEntry con firmas PQC |
| **T-UC08-015** | Publication Firewall + Data Masking | Vistas SQL con masking |
| **T-UC08-016 a T-UC08-019** | AES-256-GCM Encryption + Access Control | PhotoEncryptor, GPSEncryptor |
| **T-UC08-020 a T-UC08-022** | Rate Limiting + Circuit Breakers | API Gateway + Resilience4j |
| **T-UC08-023 a T-UC08-028** | Input Validation + DTOs Estrictos + Triggers | Validators + Database Constraints |
| **T-UC08-029 a T-UC08-031** | OAuth 2.0 + MFA + KYC | SHUGO IAM + HITO |
| **T-UC08-032** | AES-256-GCM Encryption | FotoMiniatura encryption |
| **T-UC08-033** | Redis Access Control + Audit Trail | JobSchedulerService con audit |
| **T-UC08-034** | AWS KMS + S3 Object Lock | SealingManager con WORM |
| **T-UC08-035** | Error Sanitization + Generic Messages | API Gateway error handling |

---

## 5. Análisis de Amenazas OWASP API Security Top 10

### 5.1. Catálogo de Amenazas API para UC08

| ID | Categoría OWASP API | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|---------------------|---------|---------------------|------------------|---------|------|-------|--------|
| **API-UC08-001** | **API1: BOLA** | Acceso a foto de otro tenant | FotoController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC08-002** | **API1: BOLA** | Acceso a archivo de foto de otro tenant | ArchivoFotoController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC08-003** | **API1: BOLA** | Acceso a GPS de otro tenant | UbicacionGPSController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC08-004** | **API2: Broken Auth** | Uso de token expirado | API Gateway | Falta de validación de expiración | Alto | Media | **8.0** | Mitigado |
| **API-UC08-005** | **API2: Broken Auth** | Robo de token JWT | SHUGO IAM | Falta de MFA | Crítico | Baja | **9.0** | Mitigado |
| **API-UC08-006** | **API3: Mass Assignment** | Inyección de `estado: 'Eliminada'` | FotoController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC08-007** | **API3: Mass Assignment** | Inyección de `activo: false` | FotoController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC08-008** | **API4: Unrestricted Resource** | Agotamiento de storage con archivos grandes | FileValidator | Flood de archivos de 50MB | Alto | Media | **7.5** | Mitigado |
| **API-UC08-009** | **API5: Broken Function Level** | Ejecución de rollback sin rol | DeletionController | Fallo en RBAC | Crítico | Baja | **9.0** | Mitigado |
| **API-UC08-010** | **API6: Unrestricted Sensitive Flow** | Subida masiva automatizada | FotoController | Falta de rate limiting | Alto | Media | **7.5** | Mitigado |
| **API-UC08-011** | **API7: SSRF** | Inyección de URL maliciosa en `cdn_url` | CDNManager | Falta de validación de URL | Alto | Baja | **8.0** | Mitigado |
| **API-UC08-012** | **API8: Security Misconfiguration** | CDN sin invalidación rápida | CDNManager | Falta de configuración | Alto | Media | **8.0** | Mitigado |
| **API-UC08-013** | **API9: Improper Inventory** | Uso de API CDN deprecada | CDNManager | Falta de versionado | Medio | Media | **6.5** | Mitigado |
| **API-UC08-014** | **API10: Unsafe Consumption** | No validar schema de respuesta de CDN | CDNValidator | Falta de validación | Alto | Media | **8.0** | Mitigado |

### 5.2. Controles Específicos para Amenazas API

| Amenaza API | Control de Mitigación | Implementación |
|-------------|----------------------|----------------|
| **API1: BOLA** | RLS + Tenant Isolation | PostgreSQL policies + `tenant_id` validation |
| **API2: Broken Auth** | OAuth 2.0 + MFA + Token Validation | SHUGO IAM + JWT introspection |
| **API3: Mass Assignment** | DTOs Estrictos + @JsonIgnore | NestJS DTOs + class-validator |
| **API4: Unrestricted Resource** | Rate Limiting + Distributed Locks | API Gateway + Redis locks |
| **API5: Broken Function Level** | RBAC + ABAC + ReBAC | SHUGO TORII + OPA policies |
| **API6: Unrestricted Sensitive Flow** | Rate Limiting + Anomaly Detection | API Gateway + ML-based detection |
| **API7: SSRF** | URL Validation + Allowlist | CDNManager + allowlist |
| **API8: Security Misconfiguration** | Configuration Management + Monitoring | Helm charts + Prometheus alerts |
| **API9: Improper Inventory** | API Versioning + Deprecation Policy | OpenAPI versioning + sunset headers |
| **API10: Unsafe Consumption** | Schema Validation + Response Sanitization | CDNValidator + JSON Schema |

---

## 6. Análisis de Privacidad LINDDUN

### 6.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC08-001** | **Linkability** | Vinculación de fotos con equinos específicos | `archivos_foto`, `fotos` | Separación de contextos, acceso restringido a tabla `archivos_foto`. |
| **P-UC08-002** | **Identifiability** | Identificación del Coordinador que subió la foto | Actor DID en `audit_entries` | Uso de ZKP para justificaciones sensibles, nunca almacenar DID del Coordinador en texto plano en logs. |
| **P-UC08-003** | **Detectability** | Detección de patrones de subida para inferir operativos masivos | Timestamps de subida, Tenant ID | Minimización de logs, randomización de tiempos de notificación. |
| **P-UC08-004** | **Disclosure** | Revelación del valor completo del checksum en el perfil público | Checksum en `archivos_foto_public_profile` | Publication Firewall con masking (mostrar solo primeros 8 caracteres). |
| **P-UC08-005** | **Unawareness** | Subida de foto sin notificación explícita al propietario | Foto, PII del propietario | Validación de foto vía HITO antes de permitir la subida. |
| **P-UC08-006** | **Non-compliance** | Eliminación o modificación del audit trail (violación de append-only) | `audit_entries` | Triggers append-only en BD, WORM storage en KIZUSHI. |
| **P-UC08-007** | **Linkability** | Vinculación de versiones con Coordinadores específicos | `foto_versiones` | Cifrado AES-256-GCM, access control estricto. |
| **P-UC08-008** | **Disclosure** | Revelación de contenido de versiones en respuesta de error | `foto_versiones.archivo` | Sanitización de respuestas de error, nunca incluir contenido completo. |
| **P-UC08-009** | **Identifiability** | Identificación del Admin que ejecutó rollback | `audit_entries.actor_did` | Uso de DID pseudónimo, nunca almacenar DID real en logs. |
| **P-UC08-010** | **Disclosure** | Revelación de datos de checkpoints en logs | `checkpoints_importacion` | Sanitización de logs, PII masking. |
| **P-UC08-011** | **Unawareness** | Procesamiento de fotos sin consentimiento explícito | Fotos, Consentimiento | Consent tracking versionado, validación antes de procesamiento. |
| **P-UC08-012** | **Non-compliance** | Retención de fotos más allá del período permitido | `archivos_foto` | Retention policies automáticas, purga programada. |

### 6.2. Controles de Privacidad para Fotos y GPS (GDPR Art. 25)

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | ConsentValidator con versioning | `consentimientos_geolocalizacion` |
| **Cifrado AES-256-GCM** | PhotoEncryptor con triggers automáticos | `archivos_foto.datos_cifrados` |
| **Cifrado GPS** | GPSEncryptor con triggers automáticos | `ubicaciones_gps.datos_cifrados` |
| **Access Control Estricto** | RLS + roles específicos (uma_foto_role, uma_dpo_role) | `archivos_foto`, `ubicaciones_gps`, `consentimientos_geolocalizacion` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `audit_entries` con tipo "Foto" |
| **Data Minimization** | Solo datos necesarios para gestión | Todos los campos opcionales |
| **Purpose Limitation** | Solo para documentación equina | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `archivos_foto` |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para fotos | PhotoEncryptor con key rotation |
| **Right to Portability** | JSON export de fotos | ArchivoFoto con export |
| **Breach Notification** | Notificación a DPO en 72h | Security incident response plan |

---

## 7. Matriz de Riesgos DREAD

### 7.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Detección) | **Score** | **Prioridad** |
|------------|----------|----------------------|---------------------|------------------------|--------------------|-----------|---------------|
| **T-UC08-004 (Audit Trail Tampering)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por BD) |
| **T-UC08-023 (File Validation Bypass)** | 10 | 4 | 5 | 1 | 4 | **7.6** | 🟠 Alta |
| **T-UC08-001 (CDN Spoofing)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |
| **T-UC08-015 (Checksum Leak)** | 8 | 6 | 5 | 10 | 6 | **7.0** | 🟠 Alta |
| **T-UC08-016 (Photo Theft)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC08-028 (Mass Assignment)** | 8 | 8 | 7 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC08-027 (Cross-Tenant Alert Cancel)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC08-026 (Invalid State Transition)** | 9 | 6 | 6 | 10 | 6 | **7.4** | 🟠 Alta |
| **T-UC08-024 (Thumbnail Execution Bypass)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por sandbox) |
| **T-UC08-025 (Rollback Bypass)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |

### 7.2. Mapa de Calor de Riesgos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Critico["Crítico (8.0 - 10.0)"]
        T28["T-UC08-028: Mass Assignment (8.2)"]
        T4["T-UC08-004: Audit Trail Tampering (9.5 Impact)"]
        T6["T-UC08-006: CDN Tampering (9.5 Impact)"]
        T7["T-UC08-007: Photo Tampering (9.0 Impact)"]
        T34["T-UC08-034: LTV Archive Tampering (9.5 Impact)"]
    end

    subgraph Alto["Alto (7.0 - 7.9)"]
        T23["T-UC08-023: File Validation Bypass (7.6)"]
        T26["T-UC08-026: Invalid State Transition (7.4)"]
        T1["T-UC08-001: CDN Spoofing (7.0)"]
        T15["T-UC08-015: Checksum Leak (7.0)"]
        T16["T-UC08-016: Photo Theft (7.0)"]
        T25["T-UC08-025: Rollback Bypass (7.0)"]
        T27["T-UC08-027: Cross-Tenant Alert Cancel (6.8)"]
    end

    subgraph Medio["Medio (5.0 - 6.9)"]
        T20["T-UC08-020: Storage Exhaustion (7.5)"]
        T11["T-UC08-011: Visibility Tampering (7.0)"]
        T35["T-UC08-035: Stack Trace Leak (7.5)"]
        T5["T-UC08-005: Version Tampering (5.8)"]
        T24["T-UC08-024: Thumbnail Execution Bypass (5.6)"]
    end

    subgraph Bajo["Bajo (1.0 - 4.9)"]
        T22["T-UC08-022: Job Scheduler Saturation (6.0)"]
        T12["T-UC08-012: Repudiation (7.0)"]
    end

    classDef critical fill:#D94A4A,stroke:#A03030,color:#fff
    classDef high fill:#E8A838,stroke:#B27A1E,color:#fff
    classDef medium fill:#F5D547,stroke:#B29A1E,color:#000
    classDef low fill:#68B25B,stroke:#3D7A35,color:#fff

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
| **API Gateway** | Strict Input Validation (Mass Assignment) | T-UC08-028 | DTOs inmutables, `@JsonIgnore` en campos sensibles |
| **API Gateway** | Rate Limiting por Tenant y Endpoint | T-UC08-020, T-UC08-021 | Token bucket algorithm, Redis |
| **Aplicación (UMA)** | Optimistic Locking (`version` field) | T-UC08-005, Race Conditions | Check `version` en UPDATE, rollback si mismatch |
| **Aplicación (UMA)** | State Machine Validation | T-UC08-026 | `EstadoFoto.esTransicionValida()` antes de actualizar |
| **Aplicación (UMA)** | Unit of Work Pattern | T-UC08-004, T-UC08-018 | Transacción ACID, rollback atómico |
| **Aplicación (Multimedia)** | Hash Verification de Respuestas | T-UC08-001 | SHA-512 hash en cada respuesta |
| **Aplicación (Multimedia)** | AES-256-GCM Encryption | T-UC08-007, T-UC08-016 | PhotoEncryptor con triggers automáticos |
| **Aplicación (Multimedia)** | CDN Integrity Verification | T-UC08-006 | CDNManager con validación de miniaturas |
| **Aplicación (Multimedia)** | GPS Encryption | T-UC08-018 | GPSEncryptor con triggers automáticos |
| **Base de Datos** | Append-Only Triggers | T-UC08-004, T-UC08-007 | Triggers `prevent_update/delete` en `audit_entries`, `consentimientos_geolocalizacion`, `archivos_foto` |
| **Base de Datos** | Row Level Security (RLS) | T-UC08-027, BOLA | `tenant_id = current_setting('app.current_tenant_id')` |
| **Base de Datos** | State Transition Triggers | T-UC08-026 | Triggers que validan transiciones permitidas |
| **Base de Datos** | Encryption Triggers | T-UC08-007, T-UC08-016 | Triggers `cifrar_foto`, `cifrar_gps` |
| **Base de Datos** | Column-Level Encryption | T-UC08-007, T-UC08-016 | AES-256-GCM para fotos y GPS |
| **Integraciones** | Mutual TLS (mTLS) | T-UC08-001, T-UC08-002, T-UC08-003 | Certificados X.509 rotados para CDN/S3/UMA-15/UMA-16 |
| **Integraciones** | Payload Signing & Nonce | T-UC08-001, T-UC08-002, Replay Attacks | Firma HMAC de requests, timestamps de validez |
| **Integraciones** | Circuit Breakers | T-UC08-022, DoS | Resilience4j, fallback a validación local + flag |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC08-012, T-UC08-013, T-UC08-034 | KIZUSHI WORM, LTV Archives |
| **Criptografía** | Zero-Knowledge Proofs (ZKP) | P-UC08-001, P-UC08-002 | zk-SNARKs para fotos |
| **Criptografía** | Distributed Locks | T-UC08-020, T-UC08-021 | Redis lock para versionado y eliminación |
| **Privacidad** | Publication Firewall | P-UC08-004, P-UC08-008 | Vistas SQL con masking, nunca exponer checksum completo |
| **Privacidad** | Metadata Sanitization | P-UC08-010, P-UC08-017 | Nunca incluir contenido completo de metadata en respuestas de error |
| **Scheduler** | Job Authentication | T-UC08-033 | JWT + mTLS para Job Scheduler |
| **CDN** | CDN Invalidation | T-UC08-006 | Invalidación rápida (< 100ms) al cambiar visibilidad |
| **S3** | S3 Object Lock | T-UC08-034 | WORM storage para fotos y LTV Archives |
| **S3** | Bucket Policies | T-UC08-016 | Restricción de acceso por rol |

### 8.2. Ejemplo de Implementación: Prevención de Unsafe Thumbnail Execution

**Nivel Base de Datos (PostgreSQL Constraint + Trigger):**

```sql
-- Trigger para prevenir ejecución de miniatura sin validación
CREATE OR REPLACE FUNCTION uma.check_miniatura_before_generation()
RETURNS TRIGGER AS $$
DECLARE
    v_foto RECORD;
BEGIN
    -- Solo aplicar si la miniatura está siendo generada
    IF NEW.estado = 'Generando' AND OLD.estado = 'Pendiente' THEN
        -- Verificar que existe foto asociada
        SELECT * INTO v_foto
        FROM uma.fotos
        WHERE id = NEW.foto_id
        AND estado IN ('Activa', 'Versionada');
        
        IF v_foto IS NULL THEN
            RAISE EXCEPTION 'No se puede generar miniatura sin foto activa';
        END IF;
        
        -- Verificar que la foto no ha sido modificada desde la última validación
        IF NEW.foto_version <> v_foto.version THEN
            RAISE EXCEPTION 'Foto modificada desde la última validación';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER foto_miniaturas_check_before_generation
    BEFORE UPDATE OF estado ON uma.foto_miniaturas
    FOR EACH ROW
    EXECUTE FUNCTION uma.check_miniatura_before_generation();
```

**Nivel Aplicación (ThumbnailGenerator):**

```typescript
// application/services/thumbnail-generator.service.ts
export class ThumbnailGenerator {
  async generateThumbnails(
    fotoId: UUID,
    actor: ActorContext
  ): Promise<Result<FotoMiniatura[], Error>> {
    // 1. Validar que la foto existe
    const foto = await this.fotoRepo.findById(fotoId);
    if (foto.isFailure) {
      return Result.fail(new FotoNoEncontradaError(fotoId));
    }
    
    // 2. Validar permisos del actor
    const authzResult = await this.authzVal.checkPermission(
      actor.claims,
      'uma:foto:generate_thumbnails'
    );
    if (authzResult.isFailure) {
      return Result.fail(authzResult.error);
    }
    
    // 3. Validar estado de la foto
    if (!['Activa', 'Versionada'].includes(foto.value.estado)) {
      return Result.fail(new EstadoFotoInvalidoError(foto.value.estado));
    }
    
    // 4. Validar integridad de la foto
    const integrityResult = await this.validatePhotoIntegrity(foto.value);
    if (integrityResult.isFailure) {
      return Result.fail(integrityResult.error);
    }
    
    // 5. Generar miniaturas en sandbox
    const miniaturas = await Promise.all([
      this.generateSmall(foto.value),
      this.generateMedium(foto.value),
      this.generateLarge(foto.value),
    ]);
    
    // 6. Validar miniaturas generadas
    for (const miniatura of miniaturas) {
      if (miniatura.isFailure) {
        return Result.fail(miniatura.error);
      }
    }
    
    // 7. Loggear en audit trail
    await this.auditLogger.log({
      type: 'MiniaturasGeneradas',
      fotoId,
      actorDID: actor.did,
      timestamp: new Date(),
    });
    
    return Result.ok(miniaturas.map(m => m.value));
  }
  
  private async validatePhotoIntegrity(foto: Foto): Promise<Result<void, Error>> {
    // Validar checksum
    const checksumValid = await this.checksumCalculator.validate(foto.archivo);
    if (!checksumValid) {
      return Result.fail(new ChecksumInvalidoError());
    }
    
    // Validar cifrado
    if (!foto.archivo.esCifrado()) {
      return Result.fail(new FotoNoCifradaError());
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 9. Seguridad del Multimedia Lifecycle

### 9.1. Seguridad por Fase del Multimedia Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Subida de Archivo** | Archivo corrupto, tamaño excesivo, formato no soportado | Validación de formato, tamaño, checksum |
| **Parseo** | Error de parsing, datos malformados | Parser específico por formato, validación de estructura |
| **Extracción Metadata** | Metadata corrupta, datos sensibles | Validación de metadata, sanitización automática |
| **Cifrado** | Error de cifrado, clave comprometida | AES-256-GCM, KMS, key rotation |
| **Almacenamiento** | Acceso no autorizado, pérdida de datos | S3 WORM, RLS, access control |
| **Generación Miniaturas** | Ejecución maliciosa, escape de sandbox | Sandbox isolation, validación |
| **Distribución CDN** | Manipulación de miniaturas, cache stale | CDN integrity verification, invalidación rápida |
| **Cálculo Hash** | Error de cálculo, falsificación | Hash Perceptual Service, validación |
| **Detección Duplicadas** | Falsificación de resultados | Hash verification, mTLS |
| **Asociación con Equino** | Asociación no autorizada | ReBAC, validación de relación |
| **Aplicación Visibilidad** | Cambio no autorizado | Optimistic locking, validación de permisos |
| **Persistencia** | Error de BD, violación de constraints | Transacción ACID, rollback automático |
| **Notificación** | Spoofing de APIs regulatorias | mTLS, payload signing |

### 9.2. Matriz de Controles por Fase

| Control | Subida | Parseo | Metadata | Cifrado | Almacenamiento | Miniaturas | CDN | Hash | Duplicadas | Asociación | Visibilidad | Persistencia | Notificación |
|---------|:------:|:------:|:--------:|:-------:|:--------------:|:----------:|:---:|:----:|:----------:|:----------:|:-----------:|:------------:|:------------:|
| **Autenticación (OAuth 2.0 + MFA)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Autorización (RBAC + ABAC)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Hash Verification** | ✅ | — | — | — | — | ✅ | — | ✅ | ✅ | — | — | — | ✅ |
| **mTLS** | — | — | — | — | — | — | ✅ | — | ✅ | — | — | — | ✅ |
| **Payload Signing** | — | — | — | — | — | — | ✅ | — | ✅ | — | — | — | ✅ |
| **Sandbox Isolation** | — | — | — | — | — | ✅ | — | — | — | — | — | — | — |
| **Optimistic Locking** | — | — | ✅ | — | — | — | — | — | — | — | ✅ | — | — |
| **State Transition Validation** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — | — |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RLS** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Event Sourcing** | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | ✅ | — | ✅ |

### 9.3. Seguridad del File Parser

```typescript
// infrastructure/adapters/file-parser.adapter.ts
import { CircuitBreaker } from 'cockatiel';

export class FileParserAdapter implements IFileParser {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly parsers: Map<FormatoFotoEnum, IFormatParser>,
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
    archivo: ArchivoFoto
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
          maxSize: 50 * 1024 * 1024, // 50MB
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
      required: ['archivos', 'formato'],
      properties: {
        archivos: { type: 'array' },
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
      case 'reintentar-sincronizacion-cdn':
        await this.retryCDNSynchronization(job.data);
        break;
      case 'reintentar-sincronizacion-uma15':
        await this.retryUMA15Synchronization(job.data);
        break;
      case 'reintentar-sincronizacion-uma16':
        await this.retryUMA16Synchronization(job.data);
        break;
      case 'reintentar-almacenamiento-s3':
        await this.retryS3Storage(job.data);
        break;
      case 'eliminar-foto-definitivamente':
        await this.deletePhotoPermanently(job.data);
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
    fotoId: UUID,
    actor: ActorContext,
    justificacion: string
  ): Promise<Result<void, Error>> {
    // 1. Validar permisos del actor
    const authzResult = await this.authzVal.checkPermission(
      actor.claims,
      'uma:foto:rollback'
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
      `rollback-${fotoId}`,
      { ttl: 3600000 } // 1 hora
    );
    
    if (!lockAcquired) {
      await this.auditLogger.log({
        type: 'RollbackLockContention',
        fotoId,
        actorDID: actor.did,
        timestamp: new Date()
      });
      return Result.fail(new RollbackLockError());
    }
    
    try {
      // 4. Cargar foto
      const fotoResult = await this.fotoRepo.findById(fotoId);
      if (fotoResult.isFailure) {
        return Result.fail(fotoResult.error);
      }
      
      const foto = fotoResult.value;
      
      // 5. Validar estado de la foto
      if (!['Activa', 'Versionada', 'EnCuarentena'].includes(foto.estado)) {
        return Result.fail(new EstadoFotoInvalidoError(foto.estado));
      }
      
      // 6. Crear snapshot de estado
      const snapshot = await this.createSnapshot(foto);
      
      // 7. Ejecutar rollback en transacción ACID
      return this.persistMgr.uow.execute(async (tx) => {
        try {
          // 7.1. Rollback de miniaturas
          for (const miniatura of foto.miniaturas) {
            await this.miniaturaRepo.softDelete(miniatura.id, tx);
          }
          
          // 7.2. Rollback de versiones
          for (const version of foto.versiones) {
            await this.versionRepo.softDelete(version.id, tx);
          }
          
          // 7.3. Rollback de tags
          for (const tag of foto.tags) {
            await this.tagRepo.softDelete(tag.id, tx);
          }
          
          // 7.4. Mover foto a cuarentena
          foto.eliminar();
          await this.fotoRepo.save(foto, tx);
          
          // 7.5. Crear registro de foto eliminada
          const eliminada = FotoEliminada.crear(foto.id);
          if (eliminada.isFailure) return Result.fail(eliminada.error);
          await this.eliminadaRepo.save(eliminada.value, tx);
          
          // 7.6. Loggear rollback en audit trail
          await this.auditLogger.log({
            type: 'RollbackEjecutado',
            fotoId,
            actorDID: actor.did,
            justificacion,
            snapshot,
            timestamp: new Date()
          }, tx);
          
          // 7.7. Commit transacción
          await tx.commit();
          
          // 7.8. Notificar a stakeholders
          await this.notificationService.notifyRollback(foto, actor);
          
          return Result.ok(undefined);
          
        } catch (error) {
          // 7.9. Rollback en caso de error
          await tx.rollback();
          return Result.fail(error);
        }
      });
      
    } finally {
      // 8. Liberar lock
      await this.distributedLock.release(`rollback-${fotoId}`);
    }
  }
  
  private async createSnapshot(foto: Foto): Promise<JSONB> {
    return {
      estado: foto.estado,
      totalMiniaturas: foto.miniaturas.length,
      totalVersiones: foto.versiones.length,
      totalTags: foto.tags.length,
      visibilidad: foto.visibilidad.tipo,
      timestamp: new Date(),
    };
  }
}
```

---

## 12. Seguridad de CDN y S3 WORM

### 12.1. Seguridad de CDN

| Aspecto | Control | Implementación |
|---------|---------|----------------|
| **Autenticación** | API Key + mTLS | CDNClient con credenciales rotadas |
| **Integridad** | Hash verification | SHA-512 hash en cada respuesta |
| **Confidencialidad** | TLS 1.3 | Cifrado en tránsito |
| **Invalidación** | Rapid invalidation (< 100ms) | CDNManager con purge API |
| **Circuit Breaker** | Resilience4j | Abrir tras 5 fallos consecutivos |
| **Fallback** | S3 directo | FallbackManager con job de sincronización |
| **Cache Control** | TTL configurable | CDNClient con cache headers |
| **Geo-restriction** | Country-based access | CDN policies |

### 12.2. Seguridad de S3 WORM

| Aspecto | Control | Implementación |
|---------|---------|----------------|
| **Autenticación** | AWS IAM + mTLS | S3Client con credenciales rotadas |
| **Integridad** | Object Lock (WORM) | S3 bucket policies |
| **Confidencialidad** | SSE-S3 + AES-256-GCM | Server-side encryption |
| **Retention** | 20+ años | Object Lock retention |
| **Circuit Breaker** | Resilience4j | Abrir tras 5 fallos consecutivos |
| **Fallback** | Queue local | FallbackManager con job de reintento |
| **Access Control** | Bucket policies | S3 bucket policies |
| **Audit** | CloudTrail + KIZUSHI | S3 access logs + audit trail |

### 12.3. Manejo de Fallos de CDN/S3 (Resiliencia como Seguridad)

```typescript
// infrastructure/adapters/cdn-regulatory.validator.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class CDNRegulatoryValidator implements IRegulatoryValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly cdnClient: CDNHttpClient,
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

  public async storeThumbnails(
    miniaturas: FotoMiniatura[]
  ): Promise<Result<NotificacionResponse, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:CDN`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackGraceful(miniaturas, 'Circuit breaker abierto');
    }
    
    try {
      // 2. Intentar almacenamiento con CDN
      const response = await this.circuitBreaker.execute(() => 
        this.cdnClient.storeThumbnails(miniaturas, {
          timeout: 2000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(miniaturas),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );

      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero almacenamiento falló
        await this.redisClient.set(`circuit_breaker:CDN`, 'CLOSED', 'EX', 60);
        return Result.fail(new CDNValidationError(response.status));
      }

      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:CDN`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 3. Fallback graceful: Marcar como pendiente de verificación
      return this.fallbackGraceful(miniaturas, error.message);
    }
  }
  
  private async fallbackGraceful(
    miniaturas: FotoMiniatura[],
    reason: string
  ): Promise<Result<NotificacionResponse, Error>> {
    // Loggear el fallo para auditoría
    await this.auditLogger.log({
      type: 'CDNFallback',
      miniaturas: miniaturas.map(m => m.id),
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

## 13. Seguridad en Integraciones Regulatorias

### 13.1. Matriz de Seguridad de Integraciones

| Integración | Protocolo | Autenticación | Cifrado | Controles Adicionales |
|-------------|-----------|---------------|---------|----------------------|
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **Stud Books** | HTTPS REST | API Key + mTLS | TLS 1.3 | Payload signing, Hash verification, Circuit breaker, Fallback graceful |
| **UMA-15** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-16** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **KIZUSHI** | gRPC + REST | mTLS + JWT | TLS 1.3 | PQC signatures, LTV Archive, WORM storage |
| **Job Scheduler** | REST interno | JWT + mTLS | TLS 1.3 | Distributed locks, Authentication, Audit trail |
| **CDN** | HTTPS REST | API Key + mTLS | TLS 1.3 | Hash verification, Rapid invalidation, Circuit breaker |
| **S3 WORM** | HTTPS REST | AWS IAM + mTLS | TLS 1.3 | Object Lock, Retention, Circuit breaker |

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

  public async notifyFoto(
    foto: Foto
  ): Promise<Result<NotificacionResponse, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:SENASA`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackGraceful(foto, 'Circuit breaker abierto');
    }
    
    try {
      // 2. Intentar notificación con SENASA
      const response = await this.circuitBreaker.execute(() => 
        this.senasaClient.notifyFoto(foto, {
          timeout: 2000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(foto),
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
      return this.fallbackGraceful(foto, error.message);
    }
  }
  
  private async fallbackGraceful(
    foto: Foto,
    reason: string
  ): Promise<Result<NotificacionResponse, Error>> {
    // Loggear el fallo para auditoría
    await this.auditLogger.log({
      type: 'SENASAFallback',
      fotoId: foto.id,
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

### 14.2. Casos de Prueba Específicos para UC08 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC08 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar consultar foto de equino de otro tenant. | 403 Forbidden (RLS). |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para actualizar foto. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `estado: 'Eliminada'` en el body de subida. | Campo ignorado (DTO estricto). |
| **API4** | Unrestricted Resource Consumption | Flood de requests de subida al mismo `foto_id`. | 429 Too Many Requests (Rate Limit). |
| **API5** | Broken Function Level Authorization | Intentar ejecutar rollback con rol `uma:foto:read`. | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar subidas para evadir validaciones. | Bloqueado por validación de archivo + rate limiting. |
| **API7** | Server Side Request Forgery (SSRF) | Inyectar URL maliciosa en `cdn_url` de miniatura. | Validación de allowlist de dominios. |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check con detalles de BD. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada para gestionar fotos. | 410 Gone. |
| **API10** | Unsafe Consumption of APIs | CDN comprometida devuelve payload malicioso. | Validación de schema + firma de payload. |

### 14.3. Casos de Prueba Específicos de Seguridad de Multimedia

| ID | Categoría | Caso de Prueba UC08 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **MUL1** | Integridad de Archivo | Intentar modificar archivo de foto después de subida. | 409 Conflict (Optimistic Locking). |
| **MUL2** | Validación de Metadata | CDN no responde por 5 intentos consecutivos. | Circuit breaker abre, fallback a S3 directo. |
| **MUL3** | Compatibilidad de Miniatura | Intentar generar miniatura con dimensiones inválidas. | 400 Bad Request (Sandbox rejection). |
| **MUL4** | Unicidad de Versión | Intentar crear dos versiones para la misma foto simultáneamente. | 409 Conflict (Unicidad validada). |
| **MUL5** | Secuencia de Jobs | Flood de requests para agotar cola de jobs. | Rate limiting + distributed lock. |
| **MUL6** | Validación Manual | Validador humano intenta aprobar miniatura inválida. | 403 Forbidden (Validación de miniatura). |

### 14.4. Casos de Prueba Específicos de Seguridad de CDN/S3

| ID | Categoría | Caso de Prueba UC08 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **CDN1** | CDN Integrity | Intentar modificar miniatura en CDN. | 403 Forbidden (Hash verification). |
| **CDN2** | CDN Invalidation | Cambiar visibilidad de foto y verificar invalidación. | Invalidación completa en < 100ms. |
| **CDN3** | CDN Fallback | Simular caída de CDN y verificar fallback. | Fallback a S3 directo activado. |
| **S3-1** | S3 WORM Integrity | Intentar modificar foto en S3 WORM. | 403 Forbidden (Object Lock). |
| **S3-2** | S3 Retention | Intentar eliminar foto antes de 20 años. | 403 Forbidden (Retention policy). |
| **S3-3** | S3 Fallback | Simular caída de S3 y verificar fallback. | Fallback a queue local activado. |

### 14.5. Casos de Prueba Específicos de Seguridad de Rollback

| ID | Categoría | Caso de Prueba UC08 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **RB1** | Autorización de Rollback | Intentar ejecutar rollback sin permiso `uma:foto:rollback`. | 403 Forbidden. |
| **RB2** | Justificación Obligatoria | Ejecutar rollback sin justificación. | 400 Bad Request (Justificación requerida). |
| **RB3** | Estado de Foto | Intentar rollback de foto ya eliminada. | 400 Bad Request (Estado inválido). |
| **RB4** | Rollback Duplicado | Ejecutar rollback dos veces en paralelo. | 409 Conflict (Distributed lock). |
| **RB5** | Rollback Parcial | Intentar rollback de solo algunas miniaturas. | 400 Bad Request (Rollback debe ser completo). |
| **RB6** | Rollback sin Snapshot | Ejecutar rollback sin crear snapshot. | 500 Internal Error (Snapshot requerido). |

---

## 15. Gestión de Incidentes y Respuesta

### 15.1. Playbook de Incidentes para UC08

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Fuga de fotos** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `archivos_foto`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Fuga de GPS** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `ubicaciones_gps`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Ejecución de miniatura maliciosa** | 🔴 Crítica | < 1 hora | 1. Detener ejecución de miniatura. 2. Auditoría de miniaturas. 3. Notificar a Legal. 4. Investigar vector de ataque. | CISO + Legal |
| **Manipulación de audit trail** | 🔴 Crítica | < 1 hora | 1. Aislar instancia de BD. 2. Restaurar desde backup inmutable. 3. Investigar vector de ataque. 4. Notificar a autoridades regulatorias si aplica. | DBA Lead + CISO |
| **Manipulación de versión** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `foto_versiones`. 2. Auditoría de versiones. 3. Restaurar desde backup. 4. Investigar vector de ataque. | SRE Lead + Security |
| **Compromiso de credenciales de CDN** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de CDN. 2. Revocar accesos. 3. Auditar miniaturas recientes. 4. Notificar a CDN provider. | Integration Lead + Security |
| **Compromiso de credenciales de S3** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de S3. 2. Revocar accesos. 3. Auditar fotos recientes. 4. Notificar a AWS. | Integration Lead + Security |
| **Circuit breaker de CDN permanentemente abierto** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Reset manual del circuit breaker. 3. Ejecutar job de reconciliación. 4. Notificar a Integration Lead. | Integration Lead + SRE |
| **Circuit breaker de S3 permanentemente abierto** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Reset manual del circuit breaker. 3. Ejecutar job de reconciliación. 4. Notificar a Integration Lead. | Integration Lead + SRE |
| **Job scheduler no ejecuta reintentos** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Ejecutar job manualmente. 3. Verificar distributed locks. 4. Notificar a SRE. | SRE Lead |
| **Agotamiento de storage por archivos grandes** | 🟠 Alta | < 30 min | 1. Investigar causa raíz. 2. Reset de storage. 3. Notificar a DBA Lead. 4. Auditoría de archivos subidos. | DBA Lead + SRE |
| **Ataque DDoS a endpoint de subida** | 🟠 Alta | < 15 min | 1. Activar WAF rules. 2. Escalar rate limiting. 3. Habilitar CAPTCHA si aplica. | SRE Lead |
| **Manipulación de visibilidad** | 🟠 Alta | < 1 hora | 1. Revertir cambios no autorizados. 2. Auditoría de visibilidades. 3. Notificar a propietarios. 4. Investigar vector de ataque. | CISO + Data Architect |
| **Fuga de metadata EXIF** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `metadata_exif`. 2. Notificar a DPO. 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Manipulación de consentimiento** | 🔴 Crítica | < 1 hora | 1. Revocar accesos a tabla `consentimientos_geolocalizacion`. 2. Notificar a DPO. 3. Auditoría de consentimientos. 4. Investigar vector de ataque. | DPO + Security |

### 15.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Intentos de bypass de validación de archivo** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Fallos de validación regulatoria (CDN/S3/SENASA/StudBook/UMA-15/UMA-16)** | > 20% en 5 min | Slack #security-alerts | Activar Circuit Breaker |
| **Modificaciones a tablas append-only** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de transacción + alerta DBA |
| **Optimistic Locking failures** | > 10 / min por foto | Slack #security-alerts | Rate limiting agresivo |
| **Accesos no autorizados a `archivos_foto`** | > 50 / min | PagerDuty (P2) | Bloqueo de IP + rotación de tokens |
| **Intentos de ejecución de miniatura sin validación** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Job Scheduler ejecuciones fuera de horario** | > 0 (cualquier detección) | PagerDuty (P1) | Detener job + auditoría |
| **Circuit breakers abiertos persistentes** | > 1 hora | Slack #ops-alerts | Notificar a Integration Lead |
| **Fugas de fotos en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Fugas de GPS en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Re-verificaciones masivas no programadas** | > 1000 / hora | PagerDuty (P1) | Detener job + investigación |
| **Transiciones de estado inválidas** | > 0 (cualquier detección) | PagerDuty (P2) | Bloqueo + auditoría |
| **Manipulación de versiones** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + auditoría |
| **Consentimientos expirados procesados** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de procesamiento + notificar a DPO |
| **Fotos accedidas sin autorización** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + notificar a DPO |

---

## 16. ADRs de Seguridad

### 16.1. ADR-SEC-UC08-001: Append-Only Enforcement a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** El audit trail de decisiones de multimedia, miniaturas y consentimientos es crítico para compliance legal y regulatorio. Un atacante con acceso de escritura a la BD podría alterar el historial.
- **Decisión**: Implementar triggers de base de datos que prevengan explícitamente operaciones UPDATE y DELETE en tablas de auditoría (`audit_entries`, `consentimientos_geolocalizacion`, `archivos_foto`).
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de storage.
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 25.
  - ⚠️ Imposibilidad de corregir errores de datos sin proceso formal de enmienda (insertar nueva fila correctiva).
  - ⚠️ Requiere permisos de DBA elevados para mantenimiento.

### 16.2. ADR-SEC-UC08-002: Optimistic Locking para Prevención de Race Conditions en CRUD+Multimedia

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores (Coordinador, Admin, Propietario) podrían intentar modificar la misma foto, versión o visibilidad simultáneamente.
- **Decisión**: Implementar optimistic locking usando el campo `version` en las entidades `Foto`, `FotoVersion`, `VisibilidadFoto`. Rechazar la transacción si la versión ha cambiado desde la lectura.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones (Lost Update Problem).
  - ✅ Mejor performance que pessimistic locking (sin bloqueos de BD).
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 16.3. ADR-SEC-UC08-003: Mutual TLS (mTLS) para Todas las Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de CDN, S3, SENASA, Stud Books, UMA-15 y UMA-16 manejan datos sensibles y decisiones legales/éticas. La autenticación solo por API Key es insuficiente.
- **Decisión**: Requerir mTLS (certificados X.509 mutuos) para todas las comunicaciones con sistemas regulatorios externos.
- **Consecuencias**:
  - ✅ Autenticación fuerte de ambos extremos.
  - ✅ Cifrado de datos en tránsito de extremo a extremo.
  - ✅ Prevención de ataques MitM y spoofing de APIs.
  - ⚠️ Complejidad de gestión de ciclo de vida de certificados.
  - ⚠️ Requiere coordinación con entidades externas para intercambio de certificados.

### 16.4. ADR-SEC-UC08-004: Fail-Closed para Ejecución de Miniaturas, Fail-Open con Flag para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** Si la validación de miniatura falla, no se puede permitir la ejecución (riesgo de seguridad). Si CDN o S3 no responden, se puede permitir la gestión pero marcándola como "pendiente de verificación" (riesgo operativo).
- **Decisión**: Implementar política de seguridad diferenciada: Fail-Closed para ejecución de miniaturas, Fail-Open con flagging para validación regulatoria.
- **Consecuencias**:
  - ✅ Protección de integridad máxima (no se ejecutan miniaturas sin validación).
  - ✅ Continuidad operativa (no se bloquea la gestión por caída de APIs externas).
  - ⚠️ Requiere job de reconciliación para fotos "pending_verification".
  - ⚠️ Complejidad de estados intermedios en el dominio.

### 16.5. ADR-SEC-UC08-005: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de CDN, S3, SENASA, Stud Books, UMA-15 y UMA-16 pueden fallar repetidamente, causando cascading failures en el sistema.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para CDN, S3, SENASA, Stud Books, UMA-15 y UMA-16.
- **Consecuencias**:
  - ✅ Prevención de cascading failures.
  - ✅ Estado compartido entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de estado si Redis cae.
  - ⚠️ Necesita fallback a estado por defecto.

### 16.6. ADR-SEC-UC08-006: Zero-Knowledge Proofs (ZKP) para Fotos

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos contienen información sensible de los equinos que no debe revelarse ni siquiera durante el procesamiento.
- **Decisión**: Implementar ZKP (zk-SNARKs) para probar que las fotos son válidas sin revelar su contenido.
- **Consecuencias**:
  - ✅ Privacidad de fotos garantizada.
  - ✅ Cumplimiento de GDPR Art. 25.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de implementación de ZKP.
  - ⚠️ Overhead de performance en generación/verificación de pruebas.
  - ⚠️ Requiere expertise en criptografía.

### 16.7. ADR-SEC-UC08-007: Cifrado de Miniaturas

- **Estado**: ✅ Accepted
- **Contexto:** Las miniaturas pueden contener información propietaria que requiere protección especial.
- **Decisión**: Implementar cifrado AES-256-GCM para miniaturas en reposo.
- **Consecuencias**:
  - ✅ Protección de miniaturas.
  - ✅ Cumplimiento de seguridad.
  - ✅ Audit trail específico.
  - ⚠️ Complejidad de cifrado.
  - ⚠️ Overhead de performance.
  - ⚠️ Requiere key management.

### 16.8. ADR-SEC-UC08-008: Distributed Locks para Versionado y Eliminación

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de versionado y eliminación deben ser únicas globalmente, incluso en entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para versionado y 1h para eliminación.
- **Consecuencias**:
  - ✅ Prevención de colisiones de versionado/eliminación.
  - ✅ Coordinación entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de lock si Redis cae.
  - ⚠️ Necesita monitoring de locks.

### 16.9. ADR-SEC-UC08-009: CDN Invalidation Rápida

- **Estado**: ✅ Accepted
- **Contexto:** Al cambiar visibilidad de una foto, la CDN debe invalidar cache rápidamente para evitar servir miniaturas obsoletas.
- **Decisión**: Implementar invalidación rápida (< 100ms) en CDNManager con purge API.
- **Consecuencias**:
  - ✅ Performance global.
  - ✅ Mejor experiencia de usuario.
  - ✅ Reducción de carga en S3.
  - ⚠️ Costo adicional de CDN.
  - ⚠️ Complejidad de invalidación.
  - ⚠️ Posible cache stale si invalidación falla.

### 16.10. ADR-SEC-UC08-010: Publication Firewall con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de fotos no deben revelar PII sensible ni detalles de auditoría.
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
| **RR-UC08-001** | **Compromiso de Credenciales de CDN** | Un atacante obtiene las credenciales del CDN y falsifica miniaturas. | Baja | Crítico | **8.0** | Rotación inmediata de credenciales. Auditoría de miniaturas recientes. Notificación a CDN provider. | Integration Lead + Security |
| **RR-UC08-002** | **Fallo en Triggers Append-Only** | Un bug en PostgreSQL o un admin con privilegios elevados desactiva los triggers de inmutabilidad. | Muy Baja | Crítico | **7.5** | Monitoring de cambios en schema de BD. Alertas de actividad de superusuarios. Backups inmutables en S3 WORM. | DBA Lead + SRE |
| **RR-UC08-003** | **Race Condition en Optimistic Locking** | Múltiples actores modifican la misma foto simultáneamente causando conflictos frecuentes. | Media | Medio | **6.0** | Rate limiting por foto. Retry automático con backoff. Notificación al usuario. | Architect |
| **RR-UC08-004** | **Fuga de Fotos por Error de Configuración** | Un error de configuración expone fotos sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC08-005** | **Fuga de GPS por Error de Configuración** | Un error de configuración expone GPS sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC08-006** | **Secuencia de Versiones Manipulada** | Un atacante con acceso a Redis manipula la secuencia de versiones para generar colisiones. | Muy Baja | Alto | **7.0** | Monitoring de secuencias. Alertas de cambios no autorizados. Backup de secuencias. | SRE Lead + Security |
| **RR-UC08-007** | **Job de Reintento No Ejecutado** | El job scheduler no ejecuta el reintento de notificación, dejando al usuario sin notificación válida. | Media | Medio | **6.0** | Monitoring de jobs. Alertas de jobs no ejecutados. Fallback manual. | SRE Lead |
| **RR-UC08-008** | **Miniatura Maliciosa Ejecutada** | Un Coordinador sube una miniatura maliciosa que escapa del sandbox. | Muy Baja | Crítico | **7.5** | Sandbox isolation estricto. Validación de sintaxis y seguridad. Auditoría de miniaturas ejecutadas. | Security Lead + Data Architect |
| **RR-UC08-009** | **CDN API Cambia Sin Aviso** | El CDN cambia su API sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC08-010** | **S3 API Cambia Sin Aviso** | AWS cambia su API de S3 sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC08-011** | **ZKP Implementation Bug** | Un bug en la implementación de ZKP permite revelar fotos. | Muy Baja | Crítico | **7.0** | Auditoría de código ZKP. Testing exhaustivo. Fallback a encryption tradicional. | Crypto Lead + Security |
| **RR-UC08-012** | **Manipulación de Visibilidad por Actor Malicioso** | Un actor malicioso modifica la visibilidad de fotos para alterar el acceso. | Baja | Alto | **7.5** | Audit trail inmutable. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |
| **RR-UC08-013** | **Fuga de Miniaturas** | Un atacante accede a miniaturas cifradas y las descifra. | Baja | Medio | **6.5** | Cifrado fuerte (AES-256-GCM). Access control estricto. Auditoría de accesos. | Security Lead |
| **RR-UC08-014** | **Rollback Ejecutado Sin Autorización** | Un actor ejecuta rollback sin los permisos adecuados. | Baja | Crítico | **7.5** | Validación estricta de permisos. Justificación obligatoria. Audit trail completo. | Security Lead + Legal |
| **RR-UC08-015** | **Snapshot Corrupto Tras Fallo** | Un snapshot se corrompe durante un fallo, imposibilitando el recovery. | Muy Baja | Alto | **6.0** | Validación de integridad de snapshots. Backup de snapshots. Recovery manual. | SRE Lead + DBA |

---

## 18. Referencias Cruzadas

### 18.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | Requisitos de seguridad (RS-UMA-08-XXX) |
| `06_API_Contract_OpenAPI.md` (UMA-08) | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` (UMA-08) | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` (UMA-08) | Append-only tables, RLS, triggers, optimistic locking, cifrado fotos, circuit breakers |

### 18.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | **Crítico**: GDPR Art. 25, Foto protection |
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
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

---

## 19. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (35 amenazas), OWASP API Security Top 10 (14 amenazas), LINDDUN (12 amenazas), DREAD (scoring), controles de mitigación (Append-Only, Optimistic Locking, mTLS, Circuit Breakers, ZKP, AES-256-GCM, PQC, CDN Invalidation), estrategia de pentesting API + multimedia + CDN/S3 + rollback, gestión de incidentes de multimedia/CDN/S3/rollback, 10 ADRs de seguridad y 15 riesgos residuales |

---

## 20. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** OWASP API Security Top 10 Analysis
- **Anexo D:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo E:** DREAD Scoring Matrix
- **Anexo F:** OWASP API Security Checklist for UC08
- **Anexo G:** Multimedia Security Checklist
- **Anexo H:** CDN/S3 Security Checklist
- **Anexo I:** Rollback Security Checklist
- **Anexo J:** Incident Response Playbook (PDF)
- **Anexo K:** Append-Only Triggers SQL Scripts
- **Anexo L:** Optimistic Locking Implementation Guide
- **Anexo M:** mTLS Configuration Guide for Regulatory APIs
- **Anexo N:** Circuit Breaker Configuration Guide
- **Anexo O:** ZKP Implementation Guide for Photos
- **Anexo P:** AES-256-GCM Encryption Guide
- **Anexo Q:** GPS Encryption Guide
- **Anexo R:** CDN Invalidation Guide
- **Anexo S:** S3 WORM Configuration Guide
- **Anexo T:** Distributed Locks Implementation Guide
- **Anexo U:** Publication Firewall SQL Views
- **Anexo V:** Metadata Sanitization Guide
- **Anexo W:** STRIDE Methodology Guide (Microsoft)
- **Anexo X:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo Y:** OWASP API Security Top 10 Documentation
- **Anexo Z:** ISO 11784/11785 - Microchips de Animales
- **Anexo AA:** UELN Standard (WAHO)
- **Anexo AB:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo AC:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AD:** GDPR Art. 25 - Privacy by Design Guidelines
- **Anexo AE:** W3C DID Core Security Considerations
- **Anexo AF:** EXIF 3.0 Security Considerations
- **Anexo AG:** Lista de Stud Books Oficiales
- **Anexo AH:** Lista de Formatos de Foto Soportados
- **Anexo AI:** Lista de Algoritmos de Hash Perceptual
- **Anexo AJ:** Lista de Configuraciones de CDN
- **Anexo AK:** Procedimiento de Rotación de Claves de Cifrado
- **Anexo AL:** Procedimiento de Auditoría de Miniaturas
- **Anexo AM:** Procedimiento de Recovery de Snapshots
- **Anexo AN:** Procedimiento de Notificación de Breach de Fotos
- **Anexo AO:** Procedimiento de Notificación de Breach de GPS

---

<div align="center">
<i>馬 — "Caballo" — Seguridad, integridad de multimedia, protección de fotos y compliance ético como pilares del procesamiento multimedia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-08. Acceso obligatorio para CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>