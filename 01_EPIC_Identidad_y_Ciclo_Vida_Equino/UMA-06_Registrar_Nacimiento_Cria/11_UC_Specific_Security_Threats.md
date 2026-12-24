# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs, Ethics Board y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP API Security Top 10, NIST SP 800-30, ISO 27005, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9  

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
- [9. Seguridad del Genealogía Lifecycle](#9-seguridad-del-genealogía-lifecycle)
- [10. Seguridad del DNA Lifecycle](#10-seguridad-del-dna-lifecycle)
- [11. Seguridad del Certificado Lifecycle](#11-seguridad-del-certificado-lifecycle)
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

Este **UC-Specific Security Threats** presenta el análisis exhaustivo de amenazas para el caso de uso **UMA-06: Registrar Nacimiento**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados), UC06 implica una **operación de registro genealógico con certificación legal** con particularidades críticas desde el punto de vista de seguridad y privacidad:

- **Registro de nacimiento** con información genealógica completa
- **Vinculación con padres** (madre y padre verificados)
- **Asignación de identificadores provisionales** (UELN provisional, código de caso)
- **Validación de información genealógica** con stud books oficiales
- **Verificación de parentesco mediante DNA** (opcional pero recomendado)
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración bidireccional** con UMA-05 (detección duplicados) y UMA-11 (genealogía)
- **Fallback graceful** a validación manual, notificación diferida y certificado temporal
- **Protección especial** para datos DNA (GDPR Art. 9) con ZKP
- **Consentimientos versionados** para datos DNA
- **Secuencias únicas** para UELN y código de caso
- **Jobs de reintento** con exponential backoff
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos del registro genealógico y certificación legal
2. **Evaluar riesgos** de integridad del audit trail, certificados, datos DNA y genealogía
3. **Definir controles técnicos** para APIs regulatorias, circuit breakers y append-only enforcement
4. **Garantizar compliance** con ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9
5. **Servir como input** para el Threat Model global y equipos de Legal/Compliance/DPO
6. **Documentar estrategias** de fallback graceful y reconciliación
7. **Proteger datos DNA** contra accesos no autorizados (GDPR Art. 9)
8. **Proteger certificados** contra falsificación
9. **Proteger genealogía** contra manipulación
10. **Proteger consentimientos** contra revocación no autorizada

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque genealógica** (registro, validación, certificación, DNA, notificaciones)
- ✅ **Límites de confianza transaccionales** (Unit of Work, ACID boundaries, optimistic locking)
- ✅ **Análisis STRIDE** completo (35 amenazas específicas de UC06)
- ✅ **Análisis OWASP API Security Top 10** (10 amenazas específicas de API)
- ✅ **Análisis LINDDUN** para privacidad de DNA, genealogía y consentimientos
- ✅ **Matriz DREAD** para priorización de riesgos
- ✅ **Controles de mitigación** (mTLS, Append-Only triggers, Optimistic Locking, Circuit Breakers, ZKP, AES-256-GCM, PQC)
- ✅ **Estrategia de Pentesting** (OWASP API Security Top 10 + genealogía/certificación)
- ✅ **Playbooks de incidentes** regulatorios, legales, éticos y de DNA
- ✅ **10 ADRs de seguridad** y **12 riesgos residuales**

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad e Integridad CRUD+Genealogía+Certificación)

| Amenaza | Descripción | Ejemplo en UC06 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de APIs regulatorias, stud books o laboratorios DNA | Atacante intercepta y falsifica respuesta de stud book o SENASA. |
| **T**ampering | Alteración del audit trail, certificados, genealogía o datos DNA | Modificar `audit_entries` para ocultar una validación, o alterar `certificados_nacimiento.firma_pqc`. |
| **R**epudiation | Negación de un registro, validación, certificación o verificación DNA | El coordinador niega haber registrado un nacimiento; el veterinario niega haber verificado DNA. |
| **I**nformation Disclosure | Fuga de datos DNA, fotos, genealogía o consentimientos | Revelar públicamente datos DNA sin consentimiento, o filtrar fotos cifradas. |
| **D**enial of Service (DoS) | Bloqueo del registro, validación o certificación | Flood de requests para agotar locks de optimistic locking, o saturar stud book API. |
| **E**levation of Privilege | Bypass de validaciones de padres, compatibilidad de razas o consentimientos | Forzar la emisión de un certificado sin validación genealógica completa. |

### 2.2. OWASP API Security Top 10 (Amenazas Específicas de API)

| # | Amenaza API | Descripción | Ejemplo en UC06 |
|---|-------------|-------------|-----------------|
| **API1** | **Broken Object Level Authorization (BOLA)** | Acceso a nacimientos/certificados de otro tenant | Atacante consulta nacimiento de otro santuario. |
| **API2** | **Broken Authentication** | Robo de tokens o sesiones | Atacante usa token expirado para registrar nacimiento. |
| **API3** | **Broken Object Property Level Authorization** | Mass assignment en campos protegidos | Inyectar `notificado_senasa: true` en request. |
| **API4** | **Unrestricted Resource Consumption** | Agotamiento de secuencias UELN/código caso | Flood de requests para agotar secuencia UELN. |
| **API5** | **Broken Function Level Authorization** | Acceso a funciones de certificación sin permisos | Coordinador emite certificado sin rol adecuado. |
| **API6** | **Unrestricted Access to Sensitive Business Flows** | Automatización de registros masivos | Bot registra 1000 nacimientos falsos. |
| **API7** | **Server Side Request Forgery (SSRF)** | Inyección de URLs maliciosas en stud book callback | Inyectar URL interna en `stud_book_callback_url`. |
| **API8** | **Security Misconfiguration** | Configuración incorrecta de circuit breakers | Circuit breaker deshabilitado para stud book. |
| **API9** | **Improper Inventory Management** | Uso de APIs deprecadas | Usar versión antigua de API SENASA. |
| **API10** | **Unsafe Consumption of APIs** | Consumo inseguro de APIs de stud books/SENASA | No validar schema de respuesta de stud book. |

### 2.3. LINDDUN (Privacidad de DNA, Genealogía y Consentimientos)

| Amenaza | Descripción | Ejemplo en UC06 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de datos DNA con equinos específicos | Cruzar datos DNA para identificar equinos en diferentes santuarios. |
| **I**dentifiability | Identificación del veterinario que verificó DNA | Revelar el DID del veterinario en logs públicos. |
| **N**on-repudiation | Imposibilidad de negar (Privacidad) | Obligar al propietario a revelar su identidad para verificar DNA. |
| **D**etectability | Detección de patrones de registro | Monitorizar la cola de registros para inferir operativos de cría masivos. |
| **D**isclosure | Revelación de datos DNA o consentimientos | Exponer el texto completo de consentimientos DNA. |
| **U**nawareness | Falta de conciencia | El propietario no sabe que sus datos DNA fueron procesados. |
| **N**on-compliance | Incumplimiento de retención del audit trail | Eliminar entradas de `audit_entries` violando append-only. |

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```plantuml
@startuml UC06_Trust_Boundaries
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Limites de Confianza y Superficie de Ataque - UC06

rectangle "🖥️ Zona de Cliente (No Confiable)" as Client {
    actor "Actor Malicioso\n(Coordinador/Veterinario/Propietario)" as Attacker
    rectangle "WebForm / MobileApp" as App
}

rectangle "🛡️ Zona Semi-Confiable (API Gateway / DMZ)" as DMZ {
    rectangle "API Gateway\n(WAF, Rate Limiting)" as Gateway
}

rectangle "🔒 Zona Confiable (Red Interna / VPC)" as Internal {
    rectangle "UMA Engine\n(Registro + Certificación)" as UMA
    rectangle "Stud Book Services\n(Validación Genealógica)" as StudBook
    rectangle "DNA Services\n(Verificación DNA + GDPR Art. 9)" as DNA
    rectangle "Certification Services\n(Emisión Certificados)" as Cert
    rectangle "PostgreSQL\n(ACID, Append-Only, Optimistic Locking)" as DB
    rectangle "Redis\n(Cache, Circuit Breakers, Locks, Secuencias)" as Redis
    rectangle "Job Scheduler\n(Reintentos)" as Scheduler
}

rectangle "🌐 Zona de Integraciones Regulatorias (Extranet/Internet)" as External {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book APIs" as StudBooks
    rectangle "DNA Lab API" as DNALab
}

rectangle "🔐 Zona Criptográfica (KIZUSHI + S3 WORM)" as Crypto {
    rectangle "KIZUSHI\n(PQC + LTV)" as KIZUSHI
    rectangle "S3 WORM\n(Certificados + DNA cifrado)" as S3
}

' Trust Boundaries
Client ..> DMZ : "🚧 1: TLS 1.3 + JWT"
DMZ ..> Internal : "🚧 2: mTLS + Internal Auth"
Internal ..> External : "🚧 3: mTLS + Payload Signing"
Internal ..> Crypto : "🚧 4: mTLS + PQC Signatures"

Attacker --> App : "1. Mass Assignment\n2. BOLA\n3. DNA Data Theft\n4. Certificate Forgery\n5. Genealogy Manipulation\n6. Consent Bypass"
App --> Gateway : "HTTPS Request"
Gateway --> UMA : "Validated Command"
UMA --> DB : "SQL (Unit of Work + Optimistic Locking)"
UMA --> Redis : "Circuit Breaker State\nOptimistic Lock Check\nDistributed Locks\nSecuencias UELN/Código"

StudBook --> StudBooks : "5. API Spoofing\n6. Replay Attack"
DNA --> DNALab : "7. DNA Data Theft\n8. Result Manipulation"
Cert --> KIZUSHI : "9. Certificate Forgery\n10. LTV Tampering"
UMA --> SENASA : "11. Notification Spoofing"

note right of External
  **Controles Regulatorios:**
  - mTLS obligatorio
  - Firma de payloads
  - Nonce para Replay
  - Circuit Breakers
  - Fallback graceful
end note

note right of Crypto
  **Controles Criptográficos:**
  - PQC signatures (ML-DSA-65)
  - LTV Archive
  - WORM storage
  - Certificate pinning
end note

note right of DB
  **Integridad CRUD+Genealogía:**
  - Append-only triggers
  - Optimistic locking
  - State transition validation
  - Soft delete (no hard delete)
  - DNA encryption triggers
end note

@enduml

```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **Tabla `audit_entries`** | Integridad | 🔴 Crítica | Pérdida de audit trail legal, incumplimiento ISO 27001/SOC 2. |
| **Tabla `certificados_nacimiento`** | Integridad | 🔴 Crítica | Falsificación de certificados con validez legal. |
| **Tabla `verificaciones_dna`** | Privacidad | 🔴 Crítica | Fuga de datos DNA, violación de GDPR Art. 9. |
| **Tabla `consentimientos_dna`** | Integridad | 🔴 Crítica | Manipulación de consentimientos, violación GDPR Art. 7. |
| **Tabla `genealogias`** | Integridad | 🟠 Alta | Manipulación de relaciones padre-madre-hijo. |
| **Tabla `nacimientos`** | Integridad | 🟠 Alta | Registros falsos de nacimientos. |
| **Tabla `ueln_sequence`** | Integridad | 🟠 Alta | Colisión de UELN provisionales. |
| **Tabla `codigo_caso_sequence`** | Integridad | 🟠 Alta | Colisión de códigos de caso. |
| **Tabla `validaciones_genealogicas`** | Integridad | 🟠 Alta | Validaciones genealógicas falsas. |
| **Credenciales APIs Regulatorias** | Acceso | 🔴 Crítica | Falsificación de validaciones de stud books/SENASA. |
| **Claves de Firma PQC (KIZUSHI)** | Criptografía | 🔴 Crítica | Falsificación de eventos de registro, invalidez legal. |
| **Claves de Cifrado DNA** | Criptografía | 🔴 Crítica | Acceso a datos DNA sin consentimiento. |
| **LTV Archives en S3 WORM** | Integridad | 🔴 Crítica | Pérdida de validez legal de certificados. |
| **Circuit Breaker State** | Resiliencia | 🟠 Alta | Cascading failures, degradación de servicio. |
| **Distributed Locks** | Concurrencia | 🟠 Alta | Ejecución duplicada de jobs, race conditions. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC06

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-----------|---------|---------------------|------------------|---------|------|-------|--------|
| **T-UC06-001** | **Spoofing** | Suplantación de respuesta de Stud Book API | StudBookValidator | DNS Spoofing / MitM en API stud book | Alto | Baja | **8.5** | Mitigado |
| **T-UC06-002** | **Spoofing** | Suplantación de respuesta de SENASA API | NotificationService | DNS Spoofing / MitM en API SENASA | Alto | Baja | **8.5** | Mitigado |
| **T-UC06-003** | **Spoofing** | Suplantación de respuesta de DNA Lab API | DNAVerificationService | DNS Spoofing / MitM en API DNA lab | Alto | Baja | **8.5** | Mitigado |
| **T-UC06-004** | **Tampering** | Modificación de `audit_entries` (borrar registro) | PostgreSQL | Acceso directo a BD o inyección SQL | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC06-005** | **Tampering** | Alteración del campo `version` para bypass de optimistic locking | Nacimiento Entity | Inyección en el proceso de versionado | Alto | Baja | **8.0** | Mitigado |
| **T-UC06-006** | **Tampering** | Modificación de `certificados_nacimiento.firma_pqc` | CertificadoNacimiento Entity | Acceso a BD o manipulación de artifact | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC06-007** | **Tampering** | Alteración de `verificaciones_dna.datos_cifrados` | VerificacionDNA Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC06-008** | **Tampering** | Modificación de `consentimientos_dna` | Consentimiento Entity | Acceso a BD | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC06-009** | **Tampering** | Alteración del estado de circuit breaker en Redis | CircuitBreaker | Acceso no autorizado a Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC06-010** | **Tampering** | Manipulación de secuencia UELN en Redis | UELN Sequence | Acceso no autorizado a Redis | Alto | Media | **8.5** | Mitigado |
| **T-UC06-011** | **Tampering** | Modificación de `genealogias` para alterar relaciones padre-madre-hijo | Genealogia Entity | Inyección SQL o manipulación de API | Alto | Baja | **8.0** | Mitigado |
| **T-UC06-012** | **Repudiation** | Negación del registro de nacimiento por parte del coordinador | Nacimiento Entity | Falta de firma PQC en el registro | Medio | Media | **7.0** | Mitigado |
| **T-UC06-013** | **Repudiation** | Negación de la verificación DNA por parte del veterinario | VerificacionDNA Entity | Falta de firma del veterinario | Alto | Baja | **8.0** | Mitigado |
| **T-UC06-014** | **Repudiation** | Negación del consentimiento DNA por parte del propietario | Consentimiento Entity | Falta de firma digital del propietario | Crítico | Baja | **9.0** | Mitigado |
| **T-UC06-015** | **Info Disclosure** | Fuga del valor completo del UELN en perfil público | OMOTE / Publication Firewall | Query no autorizada a vista pública | Alto | Media | **8.0** | Mitigado |
| **T-UC06-016** | **Info Disclosure** | Fuga de datos DNA cifrados | VerificacionDNA Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC06-017** | **Info Disclosure** | Revelación de consentimientos DNA en logs | Consentimiento Entity | Logs no sanitizados en errores de API | Alto | Media | **8.0** | Mitigado |
| **T-UC06-018** | **Info Disclosure** | Fuga de fotos cifradas | Fotos Entity | Acceso no autorizado a storage | Alto | Media | **8.0** | Mitigado |
| **T-UC06-019** | **Info Disclosure** | Fuga de contenido de certificados | CertificadoNacimiento Entity | Acceso no autorizado a S3 WORM | Alto | Media | **8.0** | Mitigado |
| **T-UC06-020** | **DoS** | Agotamiento de secuencia UELN | UELN Sequence | Flood de requests de registro | Alto | Media | **7.5** | Mitigado |
| **T-UC06-021** | **DoS** | Agotamiento de locks de BD por requests concurrentes | PostgreSQL | Flood de requests al mismo `nacimiento_id` | Medio | Media | **7.5** | Mitigado |
| **T-UC06-022** | **DoS** | Saturación de stud book API | StudBookValidator | Flood de requests de validación | Medio | Baja | **6.0** | Mitigado |
| **T-UC06-023** | **Elevation of Privilege** | Bypass de validación de padres | ParentValidator | Manipulación de payload o cache poisoning | Crítico | Baja | **9.0** | Mitigado |
| **T-UC06-024** | **Elevation of Privilege** | Forzar emisión de certificado sin validación genealógica | CertificateIssuer | Manipulación de payload o bypass de triggers | Crítico | Baja | **9.0** | Mitigado |
| **T-UC06-025** | **Elevation of Privilege** | Forzar verificación DNA sin consentimiento | DNAVerificationService | Bypass de ConsentValidator | Crítico | Baja | **9.0** | Mitigado |
| **T-UC06-026** | **Elevation of Privilege** | Forzar transición de estado inválida en nacimiento | EstadoNacimiento | Manipulación de parámetros en API | Alto | Baja | **8.5** | Mitigado |
| **T-UC06-027** | **Elevation of Privilege** | Cancelar alertas de re-verificación de otro tenant | AlertCanceller | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **T-UC06-028** | **Elevation of Privilege** | Inyección de mass assignment en `RegistrarNacimientoCommand` | API Endpoint | Envío de campos no permitidos (ej: `notificado_senasa: true`) | Alto | Media | **8.5** | Mitigado |
| **T-UC06-029** | **Spoofing** | Suplantación de identidad del veterinario | DNAVerificationService | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC06-030** | **Spoofing** | Suplantación de identidad del coordinador | NacimientoRegistrationCoordinator | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC06-031** | **Spoofing** | Suplantación de identidad del propietario | ConsentValidator | Robo de token JWT o sesión | Crítico | Baja | **9.0** | Mitigado |
| **T-UC06-032** | **Tampering** | Modificación de `fotos_nacimiento.datos_cifrados` | Foto Entity | Acceso a storage | Alto | Baja | **8.0** | Mitigado |
| **T-UC06-033** | **Tampering** | Alteración de `jobs_reintento` | Job Entity | Acceso no autorizado a Redis/BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC06-034** | **Tampering** | Modificación de metadatos de LTV Archive en S3 | S3 WORM | Compromiso de credenciales de AWS | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC06-035** | **Info Disclosure** | Fuga de datos en respuesta de error (stack trace) | API Gateway | Configuración incorrecta de manejo de errores | Medio | Alta | **7.5** | Mitigado |

### 4.2. Controles Específicos para Amenazas STRIDE

| Amenaza | Control de Mitigación | Implementación |
|---------|----------------------|----------------|
| **T-UC06-001 a T-UC06-003** | mTLS + Payload Signing + Certificate Pinning | StudBookClient, SENASAClient, DNALabClient |
| **T-UC06-004** | Append-Only Triggers + PQC Signatures | AuditTrailManager con KIZUSHI WORM |
| **T-UC06-005** | Optimistic Locking con campo `version` | Nacimiento, Certificado, Validación entities |
| **T-UC06-006** | Hash Verification + PQC Signatures | CertificateIssuer con KIZUSHI |
| **T-UC06-007** | AES-256-GCM Encryption + ZKP | DNADataEncryption + ZKPGenerator |
| **T-UC06-008** | Append-Only Triggers + Digital Signatures | ConsentValidator con firmas digitales |
| **T-UC06-009** | Redis Access Control + State Verification | CircuitBreaker con signed state |
| **T-UC06-010** | Redis Access Control + Distributed Locks | UELNGenerator con locks distribuidos |
| **T-UC06-011** | Database Constraints + Audit Trail | Genealogia entity con triggers |
| **T-UC06-012 a T-UC06-014** | PQC Signatures + Digital Signatures | AuditEntry con firmas PQC |
| **T-UC06-015** | Publication Firewall + Data Masking | Vistas SQL con masking |
| **T-UC06-016 a T-UC06-019** | AES-256-GCM Encryption + Access Control | DNADataEncryption, PhotoEncryptionService |
| **T-UC06-020 a T-UC06-022** | Rate Limiting + Circuit Breakers | API Gateway + Resilience4j |
| **T-UC06-023 a T-UC06-028** | Input Validation + DTOs Estrictos + Triggers | Validators + Database Constraints |
| **T-UC06-029 a T-UC06-031** | OAuth 2.0 + MFA + KYC | SHUGO IAM + HITO |
| **T-UC06-032** | AES-256-GCM Encryption | PhotoEncryptionService |
| **T-UC06-033** | Redis Access Control + Audit Trail | JobSchedulerService con audit |
| **T-UC06-034** | AWS KMS + S3 Object Lock | SealingManager con WORM |
| **T-UC06-035** | Error Sanitization + Generic Messages | API Gateway error handling |

---

## 5. Análisis de Amenazas OWASP API Security Top 10

### 5.1. Catálogo de Amenazas API para UC06

| ID | Categoría OWASP API | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|---------------------|---------|---------------------|------------------|---------|------|-------|--------|
| **API-UC06-001** | **API1: BOLA** | Acceso a nacimiento de otro tenant | NacimientoController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC06-002** | **API1: BOLA** | Acceso a certificado de otro tenant | CertificadoController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC06-003** | **API1: BOLA** | Acceso a verificación DNA de otro tenant | DNAController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC06-004** | **API2: Broken Auth** | Uso de token expirado | API Gateway | Falta de validación de expiración | Alto | Media | **8.0** | Mitigado |
| **API-UC06-005** | **API2: Broken Auth** | Robo de token JWT | SHUGO IAM | Falta de MFA | Crítico | Baja | **9.0** | Mitigado |
| **API-UC06-006** | **API3: Mass Assignment** | Inyección de `notificado_senasa: true` | NacimientoController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC06-007** | **API3: Mass Assignment** | Inyección de `estado: 'Validado'` | NacimientoController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC06-008** | **API4: Unrestricted Resource** | Agotamiento de secuencia UELN | UELNGenerator | Flood de requests | Alto | Media | **7.5** | Mitigado |
| **API-UC06-009** | **API5: Broken Function Level** | Emisión de certificado sin rol | CertificadoController | Fallo en RBAC | Crítico | Baja | **9.0** | Mitigado |
| **API-UC06-010** | **API6: Unrestricted Sensitive Flow** | Registro masivo de nacimientos falsos | NacimientoController | Falta de rate limiting | Alto | Media | **7.5** | Mitigado |
| **API-UC06-011** | **API7: SSRF** | Inyección de URL maliciosa en stud book callback | StudBookValidator | Falta de validación de URL | Alto | Baja | **8.0** | Mitigado |
| **API-UC06-012** | **API8: Security Misconfiguration** | Circuit breaker deshabilitado | StudBookValidator | Falta de configuración | Alto | Media | **8.0** | Mitigado |
| **API-UC06-013** | **API9: Improper Inventory** | Uso de API SENASA deprecada | SENASANotifier | Falta de versionado | Medio | Media | **6.5** | Mitigado |
| **API-UC06-014** | **API10: Unsafe Consumption** | No validar schema de respuesta de stud book | StudBookValidator | Falta de validación | Alto | Media | **8.0** | Mitigado |

### 5.2. Controles Específicos para Amenazas API

| Amenaza API | Control de Mitigación | Implementación |
|-------------|----------------------|----------------|
| **API1: BOLA** | RLS + Tenant Isolation | PostgreSQL policies + `tenant_id` validation |
| **API2: Broken Auth** | OAuth 2.0 + MFA + Token Validation | SHUGO IAM + JWT introspection |
| **API3: Mass Assignment** | DTOs Estrictos + @JsonIgnore | NestJS DTOs + class-validator |
| **API4: Unrestricted Resource** | Rate Limiting + Distributed Locks | API Gateway + Redis locks |
| **API5: Broken Function Level** | RBAC + ABAC + ReBAC | SHUGO TORII + OPA policies |
| **API6: Unrestricted Sensitive Flow** | Rate Limiting + Anomaly Detection | API Gateway + ML-based detection |
| **API7: SSRF** | URL Validation + Allowlist | StudBookValidator + allowlist |
| **API8: Security Misconfiguration** | Configuration Management + Monitoring | Helm charts + Prometheus alerts |
| **API9: Improper Inventory** | API Versioning + Deprecation Policy | OpenAPI versioning + sunset headers |
| **API10: Unsafe Consumption** | Schema Validation + Response Sanitization | StudBookValidator + JSON Schema |

---

## 6. Análisis de Privacidad LINDDUN

### 6.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC06-001** | **Linkability** | Vinculación de datos DNA con equinos específicos | `verificaciones_dna`, `consentimientos_dna` | Separación de contextos, acceso restringido a tabla `verificaciones_dna`. |
| **P-UC06-002** | **Identifiability** | Identificación del veterinario que verificó DNA | Actor DID en `audit_entries` | Uso de ZKP para justificaciones sensibles, nunca almacenar DID del veterinario en texto plano en logs. |
| **P-UC06-003** | **Detectability** | Detección de patrones de registro para inferir operativos de cría masivos | Timestamps de registro, Tenant ID | Minimización de logs, randomización de tiempos de notificación. |
| **P-UC06-004** | **Disclosure** | Revelación del valor completo del UELN en el perfil público | UELN en `nacimientos_public_profile` | Publication Firewall con masking (mostrar solo primeros 3 y últimos 3 dígitos). |
| **P-UC06-005** | **Unawareness** | Actualización de consentimiento DNA sin notificación explícita | Consentimiento, PII del propietario | Validación de consentimiento vía HITO antes de permitir la verificación DNA. |
| **P-UC06-006** | **Non-compliance** | Eliminación o modificación del audit trail (violación de append-only) | `audit_entries` | Triggers append-only en BD, WORM storage en KIZUSHI. |
| **P-UC06-007** | **Linkability** | Vinculación de fotos con equinos específicos | `fotos_nacimiento` | Cifrado AES-256-GCM, access control estricto. |
| **P-UC06-008** | **Disclosure** | Revelación de contenido de certificados en respuesta de error | `certificados_nacimiento.contenido` | Sanitización de respuestas de error, nunca incluir contenido completo. |
| **P-UC06-009** | **Identifiability** | Identificación del coordinador que registró nacimiento | `nacimientos.actor_did` | Uso de DID pseudónimo, nunca almacenar DID real en logs. |
| **P-UC06-010** | **Disclosure** | Revelación de datos genealógicos en logs | `genealogias.lineas_sangre` | Sanitización de logs, PII masking. |
| **P-UC06-011** | **Unawareness** | Procesamiento de datos DNA sin consentimiento explícito | Datos DNA, Consentimiento | Consent tracking versionado, validación antes de procesamiento. |
| **P-UC06-012** | **Non-compliance** | Retención de datos DNA más allá del período permitido | `verificaciones_dna` | Retention policies automáticas, purga programada. |

### 6.2. Controles de Privacidad para DNA (GDPR Art. 9)

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | ConsentValidator con versionado | `consentimientos_dna` |
| **Cifrado AES-256-GCM** | DNADataEncryption con triggers automáticos | `verificaciones_dna.datos_cifrados` |
| **ZKP para Datos DNA** | ZKPGenerator con circom/snarkjs | `verificaciones_dna.zkp_proof` |
| **Access Control Estricto** | RLS + roles específicos (uma_dna_role, uma_dpo_role) | `verificaciones_dna` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `audit_entries` con tipo "DNA" |
| **Data Minimization** | Solo datos necesarios para verificación | Todos los campos opcionales |
| **Purpose Limitation** | Solo para verificación de parentesco | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `verificaciones_dna` |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para datos DNA | DNADataEncryption con key rotation |
| **Right to Portability** | JSON export de datos DNA | DNAVerificationService con export |
| **Breach Notification** | Notificación a DPO en 72h | Security incident response plan |

---

## 7. Matriz de Riesgos DREAD

### 7.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Descubrimiento) | **Score** | **Prioridad** |
|------------|----------|----------------------|---------------------|------------------------|--------------------|-----------|---------------|
| **T-UC06-004 (Audit Trail Tampering)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por BD) |
| **T-UC06-023 (Parent Validation Bypass)** | 10 | 4 | 5 | 1 | 4 | **7.6** | 🟠 Alta |
| **T-UC06-001 (Stud Book Spoofing)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |
| **T-UC06-015 (UELN Leak)** | 8 | 6 | 5 | 10 | 6 | **7.0** | 🟠 Alta |
| **T-UC06-016 (DNA Data Theft)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC06-028 (Mass Assignment)** | 8 | 8 | 7 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC06-027 (Cross-Tenant Alert Cancel)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC06-026 (Invalid State Transition)** | 9 | 6 | 6 | 10 | 6 | **7.4** | 🟠 Alta |
| **T-UC06-024 (Certificate Issuance Bypass)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por triggers) |
| **T-UC06-025 (DNA Verification Bypass)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |

### 7.2. Mapa de Calor de Riesgos

```plantuml
@startuml UC06_Risk_Heatmap
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Calor de Riesgos (DREAD Score) — UC06 (疾風)

rectangle "🔴 Crítico (8.0 - 10.0)" as Critical {
    rectangle "T-UC06-028: Mass Assignment (8.2)" as T28
    rectangle "T-UC06-004: Audit Trail Tampering (9.5 Impact)" as T4
    rectangle "T-UC06-006: Certificate Forgery (9.5 Impact)" as T6
    rectangle "T-UC06-008: Consentimiento Tampering (9.5 Impact)" as T8
    rectangle "T-UC06-034: LTV Archive Tampering (9.5 Impact)" as T34
}

rectangle "🟠 Alto (7.0 - 7.9)" as High {
    rectangle "T-UC06-023: Parent Validation Bypass (7.6)" as T23
    rectangle "T-UC06-026: Invalid State Transition (7.4)" as T26
    rectangle "T-UC06-001: Stud Book Spoofing (7.0)" as T1
    rectangle "T-UC06-015: UELN Leak (7.0)" as T15
    rectangle "T-UC06-016: DNA Data Theft (7.0)" as T16
    rectangle "T-UC06-025: DNA Verification Bypass (7.0)" as T25
    rectangle "T-UC06-027: Cross-Tenant Alert Cancel (6.8)" as T27
}

rectangle "🟡 Medio (5.0 - 6.9)" as Medium {
    rectangle "T-UC06-020: UELN Sequence Exhaustion (7.5)" as T20
    rectangle "T-UC06-011: Genealogy Tampering (7.0)" as T11
    rectangle "T-UC06-035: Stack Trace Leak (7.5)" as T35
    rectangle "T-UC06-005: Version Tampering (5.8)" as T5
    rectangle "T-UC06-024: Certificate Issuance Bypass (5.6)" as T24
}

rectangle "🟢 Bajo (1.0 - 4.9)" as Low {
    rectangle "T-UC06-022: Stud Book API Saturation (6.0)" as T22
    rectangle "T-UC06-012: Repudiation (7.0)" as T12
}

@enduml
```

---

## 8. Controles de Seguridad y Mitigaciones

### 8.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **API Gateway** | Strict Input Validation (Mass Assignment) | T-UC06-028 | DTOs inmutables, `@JsonIgnore` en campos sensibles |
| **API Gateway** | Rate Limiting por Tenant y Endpoint | T-UC06-020, T-UC06-021 | Token bucket algorithm, Redis |
| **Aplicación (UMA)** | Optimistic Locking (`version` field) | T-UC06-005, Race Conditions | Check `version` en UPDATE, rollback si mismatch |
| **Aplicación (UMA)** | State Machine Validation | T-UC06-026 | `EstadoNacimiento.esTransicionValida()` antes de actualizar |
| **Aplicación (UMA)** | Unit of Work Pattern | T-UC06-004, T-UC06-018 | Transacción ACID, rollback atómico |
| **Aplicación (Stud Book)** | Hash Verification de Respuestas | T-UC06-001 | SHA-512 hash en cada respuesta |
| **Aplicación (DNA)** | AES-256-GCM Encryption | T-UC06-007, T-UC06-016 | DNADataEncryption con triggers automáticos |
| **Aplicación (DNA)** | ZKP para Datos DNA | P-UC06-001, P-UC06-002 | ZKPGenerator con circom/snarkjs |
| **Aplicación (Cert)** | PQC Signatures (ML-DSA-65) | T-UC06-006, T-UC06-034 | SealingManager con KIZUSHI |
| **Aplicación (Consent)** | Digital Signatures + Versioning | T-UC06-008, T-UC06-014 | ConsentValidator con firmas digitales |
| **Base de Datos** | Append-Only Triggers | T-UC06-004, T-UC06-008 | Triggers `prevent_update/delete` en `audit_entries`, `consentimientos_dna` |
| **Base de Datos** | Row Level Security (RLS) | T-UC06-027, BOLA | `tenant_id = current_setting('app.current_tenant_id')` |
| **Base de Datos** | State Transition Triggers | T-UC06-026 | Triggers que validan transiciones permitidas |
| **Base de Datos** | Encryption Triggers | T-UC06-007, T-UC06-032 | Triggers `cifrar_datos_dna`, `cifrar_fotos` |
| **Base de Datos** | Column-Level Encryption | T-UC06-007, T-UC06-016 | AES-256-GCM para datos DNA y fotos |
| **Integraciones** | Mutual TLS (mTLS) | T-UC06-001, T-UC06-002, T-UC06-003 | Certificados X.509 rotados para stud books/SENASA/DNA |
| **Integraciones** | Payload Signing & Nonce | T-UC06-001, T-UC06-002, Replay Attacks | Firma HMAC de requests, timestamps de validez |
| **Integraciones** | Circuit Breakers | T-UC06-022, DoS | Resilience4j, fallback a validación local + flag |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC06-012, T-UC06-013, T-UC06-034 | KIZUSHI WORM, LTV Archives |
| **Criptografía** | Zero-Knowledge Proofs (ZKP) | P-UC06-001, P-UC06-002 | zk-SNARKs para datos DNA |
| **Criptografía** | Distributed Locks | T-UC06-020, T-UC06-021 | Redis lock para UELN sequence y jobs |
| **Privacidad** | Publication Firewall | P-UC06-004, P-UC06-008 | Vistas SQL con masking, nunca exponer UELN completo |
| **Privacidad** | Consent Sanitization | P-UC06-010, P-UC06-017 | Nunca incluir consentimiento completo en respuestas de error |
| **Scheduler** | Job Authentication | T-UC06-033 | JWT + mTLS para Job Scheduler |
| **DNA** | Consent Validation | T-UC06-025, P-UC06-005 | ConsentValidator con versioning |
| **DNA** | Data Minimization | P-UC06-011 | Solo datos necesarios para verificación |
| **DNA** | Purpose Limitation | P-UC06-011 | Consentimiento específico para verificación DNA |
| **DNA** | Storage Limitation | P-UC06-012 | Retención de 2 años + purga automática |

### 8.2. Ejemplo de Implementación: Prevención de Unsafe Certificate Issuance

**Nivel Base de Datos (PostgreSQL Constraint + Trigger):**

```sql
-- Trigger para prevenir emisión de certificado sin validación genealógica
CREATE OR REPLACE FUNCTION uma.check_certificado_before_issuance()
RETURNS TRIGGER AS $$
DECLARE
    v_validacion RECORD;
BEGIN
    -- Solo aplicar si el certificado está siendo emitido
    IF NEW.tipo IN ('Temporal', 'Permanente') AND OLD.tipo = 'Pendiente' THEN
        -- Verificar que existe validación genealógica exitosa
        SELECT * INTO v_validacion
        FROM uma.validaciones_genealogicas
        WHERE nacimiento_id = NEW.nacimiento_id
        AND estado = 'Validada'
        AND pureza_raza = TRUE;
        
        IF v_validacion IS NULL THEN
            RAISE EXCEPTION 'No se puede emitir certificado sin validación genealógica exitosa';
        END IF;
        
        -- Verificar que el nacimiento está en estado válido
        IF NOT EXISTS (
            SELECT 1 FROM uma.nacimientos
            WHERE id = NEW.nacimiento_id
            AND estado IN ('Validado', 'ConDNA', 'SinDNA')
        ) THEN
            RAISE EXCEPTION 'No se puede emitir certificado para nacimiento en estado inválido';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER certificados_check_before_issuance
    BEFORE UPDATE OF tipo ON uma.certificados_nacimiento
    FOR EACH ROW
    EXECUTE FUNCTION uma.check_certificado_before_issuance();
```

**Nivel Aplicación (CertificateIssuer):**

```typescript
// application/services/certificate-issuer.service.ts
export class CertificateIssuer {
  async issueCertificate(
    nacimientoId: UUID,
    actor: ActorContext
  ): Promise<Result<CertificadoNacimiento, Error>> {
    // 1. Validar que el nacimiento existe y está en estado válido
    const nacimiento = await this.nacimientoRepo.findById(nacimientoId);
    if (nacimiento.isFailure) {
      return Result.fail(new NacimientoNoEncontradoError(nacimientoId));
    }
    
    if (!['Validado', 'ConDNA', 'SinDNA'].includes(nacimiento.value.estado)) {
      return Result.fail(new EstadoNacimientoInvalidoError(nacimiento.value.estado));
    }
    
    // 2. Validar que existe validación genealógica exitosa
    const validacion = await this.validacionRepo.findByNacimientoId(nacimientoId);
    if (validacion.isFailure) {
      return Result.fail(new ValidacionGenealogicaNoEncontradaError(nacimientoId));
    }
    
    if (validacion.value.estado !== 'Validada' || !validacion.value.purezaRaza) {
      return Result.fail(new ValidacionGenealogicaNoExitosaError(nacimientoId));
    }
    
    // 3. Validar permisos del actor
    const authzResult = await this.authzVal.checkPermission(
      actor.claims,
      'uma:nacimiento:emitir_certificado'
    );
    if (authzResult.isFailure) {
      return Result.fail(authzResult.error);
    }
    
    // 4. Validar optimistic locking
    const versionCheck = await this.versionManager.checkVersion(
      nacimiento.value,
      await this.nacimientoRepo.getVersion(nacimientoId)
    );
    if (versionCheck.isFailure) {
      return Result.fail(versionCheck.error);
    }
    
    // 5. Emitir certificado en transacción ACID
    return this.uow.execute(async (tx) => {
      const certificado = CertificadoNacimiento.crear(
        nacimientoId,
        nacimiento.value.equinoId,
        EstadoCertificado.Permanente
      );
      
      // Firmar con PQC + LTV
      const firma = await this.sealMgr.signWithPQC(certificado.value.contenido);
      const ltvRef = await this.sealMgr.storeInWORM(firma.value);
      
      await certificado.value.sellar(firma.value, ltvRef);
      
      // Actualizar estado del nacimiento
      nacimiento.value.estado = 'Certificado';
      await this.nacimientoRepo.save(nacimiento.value, tx);
      
      // Guardar certificado
      await this.certificadoRepo.save(certificado.value, tx);
      
      // Emitir evento
      this.eventPublisher.publish(new CertificadoEmitido({
        certificadoId: certificado.value.id,
        nacimientoId: nacimientoId,
        tipo: EstadoCertificado.Permanente,
        fechaEmision: new Date(),
        timestamp: new Date(),
      }));
      
      return Result.ok(certificado.value);
    });
  }
}
```

---

## 9. Seguridad del Genealogía Lifecycle

### 9.1. Seguridad por Fase del Genealogía Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Registro** | Falsificación de relaciones padre-madre-hijo | Validación de padres activos + identificadores verificados |
| **Validación con Stud Book** | Manipulación de resultados de validación | mTLS + Payload Signing + Hash Verification |
| **Validación Manual** | Falsificación de tickets de validación | Digital signatures + audit trail |
| **Integración con UMA-11** | Manipulación de genealogía en UMA-11 | Event-driven + mTLS + audit trail |
| **Consultas Genealógicas** | Acceso no autorizado a genealogía | RLS + access control + audit trail |
| **Actualización** | Modificación de genealogía existente | Optimistic locking + state transition validation |

### 9.2. Matriz de Controles por Fase

| Control | Registro | Validación Stud Book | Validación Manual | UMA-11 | Consultas | Actualización |
|---------|:--------:|:--------------------:|:-----------------:|:------:|:---------:|:-------------:|
| **Autenticación (OAuth 2.0 + MFA)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Autorización (RBAC + ABAC)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Hash Verification** | — | ✅ | — | — | — | — |
| **mTLS** | — | ✅ | — | ✅ | — | — |
| **Payload Signing** | — | ✅ | — | — | — | — |
| **Digital Signatures** | — | — | ✅ | — | — | — |
| **Optimistic Locking** | — | — | — | — | — | ✅ |
| **State Transition Validation** | ✅ | ✅ | ✅ | — | — | ✅ |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RLS** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Event Sourcing** | ✅ | ✅ | ✅ | ✅ | — | ✅ |

### 9.3. Seguridad del Stud Book Validator

```typescript
// infrastructure/adapters/stud-book-validator.adapter.ts
import { CircuitBreaker } from 'cockatiel';

export class StudBookValidatorAdapter implements IStudBookValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly studBookClient: StudBookClient,
    private readonly redisClient: RedisClient,
    private readonly auditLogger: AuditLogger,
    private readonly fallbackMgr: FallbackManager
  ) {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5,  // 50% fallos
        samplingDuration: 10000
      });
  }

  public async validarGenealogia(
    nacimiento: Nacimiento
  ): Promise<Result<ValidacionGenealogica, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:StudBook`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackMgr.handleStudBookFallback(nacimiento);
    }
    
    // 2. Validar integridad de la respuesta del stud book
    try {
      const response = await this.circuitBreaker.execute(() => 
        this.studBookClient.validarGenealogia(nacimiento, {
          timeout: 2000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(nacimiento),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );

      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero validación falló
        await this.redisClient.set(`circuit_breaker:StudBook`, 'CLOSED', 'EX', 60);
        return Result.fail(new StudBookValidationError(response.status));
      }

      // 3. Validar hash de la respuesta
      const hashValid = this.validateResponseHash(response);
      if (!hashValid) {
        await this.auditLogger.log({
          type: 'StudBookResponseHashMismatch',
          nacimientoId: nacimiento.id,
          timestamp: new Date()
        });
        return Result.fail(new StudBookResponseIntegrityError());
      }

      // 4. Validar schema de la respuesta
      const schemaValid = this.validateResponseSchema(response.data);
      if (!schemaValid) {
        await this.auditLogger.log({
          type: 'StudBookResponseSchemaInvalid',
          nacimientoId: nacimiento.id,
          timestamp: new Date()
        });
        return Result.fail(new StudBookResponseSchemaError());
      }

      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:StudBook`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 5. Fallback graceful
      return this.fallbackMgr.handleStudBookFallback(nacimiento);
    }
  }
  
  private signPayload(nacimiento: Nacimiento): string {
    const payload = JSON.stringify({
      nacimientoId: nacimiento.id,
      madreId: nacimiento.madreId,
      padreId: nacimiento.padreId,
      timestamp: new Date().toISOString()
    });
    
    return crypto.createHmac('sha256', this.getApiKey()).update(payload).digest('hex');
  }
  
  private validateResponseHash(response: Response): boolean {
    const expectedHash = response.headers.get('X-Response-Hash');
    const actualHash = crypto.createHash('sha512').update(response.body).digest('hex');
    return expectedHash === actualHash;
  }
  
  private validateResponseSchema(data: any): boolean {
    const schema = {
      type: 'object',
      required: ['purezaRaza', 'lineasSangre', 'studBookId'],
      properties: {
        purezaRaza: { type: 'boolean' },
        lineasSangre: { type: 'object' },
        studBookId: { type: 'string', format: 'uuid' }
      }
    };
    
    return validate(schema, data);
  }
}
```

---

## 10. Seguridad del DNA Lifecycle

### 10.1. Seguridad por Fase del DNA Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Solicitud** | Solicitud sin consentimiento válido | ConsentValidator con versioning |
| **Toma de Muestras** | Muestras contaminadas o intercambiadas | Chain of custody + digital signatures |
| **Envío a Laboratorio** | Interceptación de muestras en tránsito | mTLS + encrypted transport |
| **Procesamiento en Laboratorio** | Manipulación de resultados | Hash verification + audit trail |
| **Recepción de Resultados** | Resultados falsificados | Digital signatures + ZKP |
| **Almacenamiento** | Acceso no autorizado a datos DNA | AES-256-GCM + RLS + audit trail |
| **Verificación** | Bypass de verificación | ConsentValidator + DNAResultValidator |
| **Purga** | Eliminación antes del período de retención | Retention policies automáticas |

### 10.2. Matriz de Controles por Fase

| Control | Solicitud | Muestras | Envío | Laboratorio | Resultados | Almacenamiento | Verificación | Purga |
|---------|:---------:|:--------:|:-----:|:-----------:|:----------:|:--------------:|:------------:|:-----:|
| **Consent Validation** | ✅ | — | — | — | — | — | ✅ | — |
| **Chain of Custody** | — | ✅ | ✅ | ✅ | ✅ | — | — | — |
| **mTLS** | — | — | ✅ | ✅ | ✅ | — | — | — |
| **Digital Signatures** | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — |
| **Hash Verification** | — | — | ✅ | ✅ | ✅ | ✅ | — | — |
| **AES-256-GCM Encryption** | — | — | — | — | — | ✅ | — | — |
| **ZKP** | — | — | — | — | ✅ | ✅ | — | — |
| **RLS** | — | — | — | — | — | ✅ | ✅ | — |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Retention Policies** | — | — | — | — | — | — | — | ✅ |
| **GDPR Art. 9 Compliance** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

### 10.3. Seguridad del DNA Verification Service

```typescript
// application/services/dna-verification.service.ts
export class DNAVerificationService {
  private readonly MAX_CONSENT_AGE_DAYS = 365; // 1 año
  
  constructor(
    private readonly consentVal: ConsentValidator,
    private readonly dnaEnc: DNADataEncryption,
    private readonly zkpGen: ZKPGenerator,
    private readonly dnaLabClient: DNALabClient,
    private readonly dnaResultVal: DNAResultValidator,
    private readonly auditLogger: AuditLogger,
    private readonly redisClient: RedisClient
  ) {}
  
  public async requestVerification(
    nacimiento: Nacimiento,
    veterinarioDID: DID,
    consentimiento: Consentimiento
  ): Promise<Result<VerificacionDNA, Error>> {
    // 1. Validar consentimiento (GDPR Art. 9)
    const consentCheck = await this.validateConsent(consentimiento);
    if (consentCheck.isFailure) {
      await this.auditLogger.log({
        type: 'DNAConsentValidationFailed',
        nacimientoId: nacimiento.id,
        veterinarioDID,
        reason: consentCheck.error.message,
        timestamp: new Date()
      });
      return Result.fail(consentCheck.error);
    }
    
    // 2. Validar que el veterinario tiene DID válido
    const vetCheck = await this.validateVeterinarian(veterinarioDID);
    if (vetCheck.isFailure) {
      return Result.fail(vetCheck.error);
    }
    
    // 3. Validar que el laboratorio está certificado
    const labCheck = await this.validateLaboratorio(consentimiento.laboratorioId);
    if (labCheck.isFailure) {
      return Result.fail(labCheck.error);
    }
    
    // 4. Crear verificación DNA
    const verificacion = VerificacionDNA.crear(
      nacimiento.id,
      consentimiento.laboratorioId,
      veterinarioDID
    );
    if (verificacion.isFailure) {
      return Result.fail(verificacion.error);
    }
    
    // 5. Cifrar datos DNA con AES-256-GCM
    const encryptedData = await this.dnaEnc.encryptDNAData(verificacion.value.datosCifrados);
    if (encryptedData.isFailure) {
      return Result.fail(encryptedData.error);
    }
    verificacion.value.datosCifrados = encryptedData.value;
    
    // 6. Generar ZKP proof
    const zkpProof = await this.zkpGen.generateZKPProof(encryptedData.value);
    if (zkpProof.isFailure) {
      return Result.fail(zkpProof.error);
    }
    verificacion.value.zkpProof = zkpProof.value;
    
    // 7. Guardar verificación
    await this.verificacionDNARepo.save(verificacion.value);
    
    // 8. Loggear en audit trail
    await this.auditLogger.log({
      type: 'DNAVerificationRequested',
      verificacionId: verificacion.value.id,
      nacimientoId: nacimiento.id,
      veterinarioDID,
      consentimientoId: consentimiento.id,
      timestamp: new Date()
    });
    
    return Result.ok(verificacion.value);
  }
  
  public async processResult(
    verificacionId: UUID,
    resultado: ResultadoDNA
  ): Promise<Result<void, Error>> {
    // 1. Cargar verificación
    const verificacion = await this.verificacionDNARepo.findById(verificacionId);
    if (verificacion.isFailure) {
      return Result.fail(verificacion.error);
    }
    
    // 2. Validar resultado DNA
    const resultCheck = this.dnaResultVal.validateResult(resultado);
    if (resultCheck.isFailure) {
      await this.auditLogger.log({
        type: 'DNAResultValidationFailed',
        verificacionId,
        reason: resultCheck.error.message,
        timestamp: new Date()
      });
      return Result.fail(resultCheck.error);
    }
    
    // 3. Validar hash de respuesta del laboratorio
    const hashValid = this.validateLabResponseHash(resultado);
    if (!hashValid) {
      await this.auditLogger.log({
        type: 'DNALabResponseHashMismatch',
        verificacionId,
        timestamp: new Date()
      });
      return Result.fail(new DNALabResponseIntegrityError());
    }
    
    // 4. Registrar resultado
    verificacion.value.registrarResultado(resultado);
    
    // 5. Guardar verificación actualizada
    await this.verificacionDNARepo.save(verificacion.value);
    
    // 6. Loggear en audit trail
    await this.auditLogger.log({
      type: 'DNAVerificationCompleted',
      verificacionId,
      resultado: {
        probabilidadParentesco: resultado.probabilidadParentesco,
        madreCompatible: resultado.madreCompatible,
        padreCompatible: resultado.padreCompatible
      },
      timestamp: new Date()
    });
    
    return Result.ok(undefined);
  }
  
  private async validateConsent(consentimiento: Consentimiento): Promise<Result<void, Error>> {
    // 1. Validar que el consentimiento existe
    const consent = await this.consentVal.findByActorAndNacimiento(
      consentimiento.actorDID,
      consentimiento.nacimientoId
    );
    if (consent.isFailure) {
      return Result.fail(new ConsentimientoNoEncontradoError());
    }
    
    // 2. Validar que el consentimiento está vigente
    if (consent.value.estado !== 'Otorgado') {
      return Result.fail(new ConsentimientoNoVigenteError(consent.value.estado));
    }
    
    // 3. Validar que el consentimiento no ha expirado
    const ageDays = (Date.now() - consent.value.fechaOtorgamiento.getTime()) / (1000 * 60 * 60 * 24);
    if (ageDays > this.MAX_CONSENT_AGE_DAYS) {
      return Result.fail(new ConsentimientoExpiradoError(ageDays));
    }
    
    // 4. Validar que el consentimiento incluye los tipos requeridos
    const requiredTypes = ['verificacion_dna', 'procesamiento_datos_dna', 'almacenamiento_datos_dna'];
    const missingTypes = requiredTypes.filter(t => !consent.value.tipos.includes(t));
    if (missingTypes.length > 0) {
      return Result.fail(new ConsentimientoTiposFaltantesError(missingTypes));
    }
    
    // 5. Validar firma digital del consentimiento
    const signatureValid = this.consentVal.validateDigitalSignature(consent.value);
    if (!signatureValid) {
      return Result.fail(new ConsentimientoFirmaInvalidaError());
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 11. Seguridad del Certificado Lifecycle

### 11.1. Seguridad por Fase del Certificado Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Emisión** | Emisión sin validación genealógica | Triggers de BD + CertificateIssuer validation |
| **Firma PQC** | Falsificación de firma | ML-DSA-65 + KIZUSHI WORM |
| **Sellado LTV** | Manipulación de LTV Archive | RFC 3126 + S3 Object Lock |
| **Almacenamiento** | Acceso no autorizado a certificados | RLS + access control + audit trail |
| **Descarga** | Descarga no autorizada | Publication Firewall + access control |
| **Verificación** | Verificación de certificado falso | Hash verification + PQC signature validation |
| **Renovación** | Renovación sin validación | Optimistic locking + state transition validation |
| **Revocación** | Revocación no autorizada | Multi-signature approval + audit trail |

### 11.2. Matriz de Controles por Fase

| Control | Emisión | Firma PQC | Sellado LTV | Almacenamiento | Descarga | Verificación | Renovación | Revocación |
|---------|:-------:|:---------:|:-----------:|:--------------:|:--------:|:------------:|:----------:|:----------:|
| **Validación Genealógica** | ✅ | — | — | — | — | — | — | — |
| **PQC Signatures (ML-DSA-65)** | — | ✅ | — | — | — | ✅ | — | — |
| **LTV Archive** | — | — | ✅ | — | — | ✅ | — | — |
| **S3 Object Lock** | — | — | ✅ | ✅ | — | — | — | — |
| **RLS** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Access Control** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Optimistic Locking** | — | — | — | — | — | — | ✅ | — |
| **Multi-Signature** | — | — | — | — | — | — | — | ✅ |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Hash Verification** | — | — | ✅ | ✅ | ✅ | ✅ | — | — |

### 11.3. Seguridad del Certificate Issuer

```typescript
// application/services/certificate-issuer.service.ts
export class CertificateIssuer {
  constructor(
    private readonly sealMgr: SealingManager,
    private readonly fallbackMgr: FallbackManager,
    private readonly validacionRepo: ValidacionGenealogicaRepository,
    private readonly nacimientoRepo: NacimientoRepository,
    private readonly auditLogger: AuditLogger,
    private readonly redisClient: RedisClient
  ) {}
  
  public async issueCertificate(
    nacimientoId: UUID,
    actor: ActorContext
  ): Promise<Result<CertificadoNacimiento, Error>> {
    // 1. Validar que el nacimiento existe
    const nacimiento = await this.nacimientoRepo.findById(nacimientoId);
    if (nacimiento.isFailure) {
      return Result.fail(nacimiento.error);
    }
    
    // 2. Validar estado del nacimiento
    if (!['Validado', 'ConDNA', 'SinDNA'].includes(nacimiento.value.estado)) {
      return Result.fail(new EstadoNacimientoInvalidoError(nacimiento.value.estado));
    }
    
    // 3. Validar que existe validación genealógica exitosa
    const validacion = await this.validacionRepo.findByNacimientoId(nacimientoId);
    if (validacion.isFailure) {
      return Result.fail(new ValidacionGenealogicaNoEncontradaError(nacimientoId));
    }
    
    if (validacion.value.estado !== 'Validada' || !validacion.value.purezaRaza) {
      return Result.fail(new ValidacionGenealogicaNoExitosaError(nacimientoId));
    }
    
    // 4. Validar permisos del actor
    const authzResult = await this.authzVal.checkPermission(
      actor.claims,
      'uma:nacimiento:emitir_certificado'
    );
    if (authzResult.isFailure) {
      return Result.fail(authzResult.error);
    }
    
    // 5. Crear certificado
    const certificado = CertificadoNacimiento.crear(
      nacimientoId,
      nacimiento.value.equinoId,
      EstadoCertificado.Permanente
    );
    if (certificado.isFailure) {
      return Result.fail(certificado.error);
    }
    
    // 6. Generar contenido del certificado
    const content = await this.generateCertificateContent(nacimiento.value, validacion.value);
    certificado.value.contenido = content;
    
    // 7. Intentar sellar con PQC + LTV
    try {
      const firma = await this.sealMgr.signWithPQC(certificado.value.contenido);
      const ltvRef = await this.sealMgr.storeInWORM(firma.value);
      
      await certificado.value.sellar(firma.value, ltvRef);
      await this.certificadoRepo.save(certificado.value);
      
      // 8. Loggear en audit trail
      await this.auditLogger.log({
        type: 'CertificadoPermanenteEmitido',
        certificadoId: certificado.value.id,
        nacimientoId,
        actorDID: actor.did,
        timestamp: new Date()
      });
      
      return Result.ok(certificado.value);
      
    } catch (error) {
      // 9. Fallback a certificado temporal
      await this.auditLogger.log({
        type: 'CertificadoPermanenteFallido',
        nacimientoId,
        error: error.message,
        timestamp: new Date()
      });
      
      return this.fallbackMgr.handleKIZUSHIFallback(nacimiento.value);
    }
  }
  
  private async generateCertificateContent(
    nacimiento: Nacimiento,
    validacion: ValidacionGenealogica
  ): Promise<JSONB> {
    const madre = await this.equinoRepo.findById(nacimiento.madreId);
    const padre = await this.equinoRepo.findById(nacimiento.padreId);
    const equino = await this.equinoRepo.findById(nacimiento.equinoId);
    
    return {
      tipo: 'Certificado de Nacimiento',
      equino: {
        id: equino.value.id,
        nombre: equino.value.nombre,
        raza: nacimiento.raza,
        sexo: nacimiento.sexo.valor,
        fechaNacimiento: nacimiento.fechaNacimiento.fecha.toISOString(),
        lugarNacimiento: nacimiento.lugarNacimiento.descripcion,
        colorCapa: nacimiento.colorCapa?.nombre,
        caracteristicasDistintivas: nacimiento.caracteristicasDistintivas?.descripcion,
      },
      genealogía: {
        madre: {
          id: madre.value.id,
          nombre: madre.value.nombre,
          raza: madre.value.raza.nombre,
        },
        padre: {
          id: padre.value.id,
          nombre: padre.value.nombre,
          raza: padre.value.raza.nombre,
        },
      },
      validacion: {
        studBookId: validacion.studBookId,
        purezaRaza: validacion.purezaRaza,
        fechaValidacion: validacion.fechaValidacion?.toISOString(),
      },
      identificadores: {
        uelnProvisional: nacimiento.uelnProvisional.codigo,
        codigoCaso: nacimiento.codigoCaso.codigo,
      },
      fechaEmision: new Date().toISOString(),
      emisor: {
        nombre: 'HAYATE - Sistema de Gestión Equina',
        did: 'did:hayate:system',
      },
    };
  }
}
```

---

## 12. Seguridad en Integraciones Regulatorias

### 12.1. Matriz de Seguridad de Integraciones

| Integración | Protocolo | Autenticación | Cifrado | Controles Adicionales |
|-------------|-----------|---------------|---------|----------------------|
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **Stud Books** | HTTPS REST | API Key + mTLS | TLS 1.3 | Payload signing, Hash verification, Circuit breaker, Fallback graceful |
| **DNA Lab** | HTTPS REST | API Key + OAuth 2.0 | TLS 1.3 | Payload signing, Hash verification, ZKP, Consent validation |
| **UMA-05** | Event-driven + REST | mTLS + JWT | TLS 1.3 | ML model integrity check, Threshold configurable |
| **UMA-11** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **KIZUSHI** | gRPC + REST | mTLS + JWT | TLS 1.3 | PQC signatures, LTV Archive, WORM storage |
| **Job Scheduler** | REST interno | JWT + mTLS | TLS 1.3 | Distributed locks, Authentication, Audit trail |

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

  public async notifyNacimiento(nacimiento: Nacimiento): Promise<Result<NotificacionResponse, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:SENASA`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackGraceful(nacimiento, 'Circuit breaker abierto');
    }
    
    try {
      // 2. Intentar notificación con SENASA
      const response = await this.circuitBreaker.execute(() => 
        this.senasaClient.notifyNacimiento(nacimiento, {
          timeout: 2000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(nacimiento),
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
      return this.fallbackGraceful(nacimiento, error.message);
    }
  }
  
  private async fallbackGraceful(
    nacimiento: Nacimiento,
    reason: string
  ): Promise<Result<NotificacionResponse, Error>> {
    // Loggear el fallo para auditoría
    await this.auditLogger.log({
      type: 'SENASAFallback',
      nacimientoId: nacimiento.id,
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
// infrastructure/schedulers/reintento-certificado.scheduler.ts
export class ReintentoCertificadoScheduler {
  constructor(
    private readonly distributedLock: DistributedLock,
    private readonly certIssuer: CertificateIssuer,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async executeReintento(): Promise<void> {
    // 1. Adquirir distributed lock para evitar ejecución duplicada
    const lockAcquired = await this.distributedLock.acquire(
      'reintento-certificado-job-lock',
      { ttl: 3600000 } // 1 hora
    );
    
    if (!lockAcquired) {
      await this.auditLogger.log({
        type: 'ReintentoCertificadoJobSkipped',
        reason: 'Lock already held by another instance',
        timestamp: new Date()
      });
      return;
    }
    
    try {
      // 2. Autenticar el job (service account)
      const serviceAccountToken = await this.getServiceAccountToken();
      
      // 3. Cargar certificados temporales pendientes de reintento
      const certificados = await this.certificadoRepo.findTemporalesPendientes();
      
      // 4. Ejecutar reintento para cada certificado
      for (const certificado of certificados.value) {
        try {
          const result = await this.certIssuer.retryIssueCertificate(
            certificado.id,
            { token: serviceAccountToken }
          );
          
          if (result.isFailure) {
            await this.auditLogger.log({
              type: 'ReintentoCertificadoFallido',
              certificadoId: certificado.id,
              error: result.error.message,
              timestamp: new Date()
            });
          } else {
            await this.auditLogger.log({
              type: 'ReintentoCertificadoExitoso',
              certificadoId: certificado.id,
              timestamp: new Date()
            });
          }
        } catch (error) {
          await this.auditLogger.log({
            type: 'ReintentoCertificadoException',
            certificadoId: certificado.id,
            error: error.message,
            timestamp: new Date()
          });
        }
      }
      
    } finally {
      // 5. Liberar lock
      await this.distributedLock.release('reintento-certificado-job-lock');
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
| **Pentesting Manual** | Pruebas de penetración manuales | Custom scripts, Burp Pro | Anual + post-cambios críticos |
| **Chaos Engineering** | Pruebas de resiliencia regulatoria | Gremlin, Chaos Monkey | Trimestral |

### 13.2. Casos de Prueba Específicos para UC06 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC06 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar consultar nacimiento de equino de otro tenant. | 403 Forbidden (RLS). |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para actualizar identificador. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `notificado_senasa: true` en el body de registro. | Campo ignorado (DTO estricto). |
| **API4** | Unrestricted Resource Consumption | Flood de requests de registro al mismo nacimiento. | 429 Too Many Requests (Rate Limit). |
| **API5** | Broken Function Level Authorization | Intentar emitir certificado con rol `uma:nacimiento:read`. | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar registros para evadir validaciones. | Bloqueado por validación de padres + rate limiting. |
| **API7** | Server Side Request Forgery (SSRF) | Inyectar URL maliciosa en `stud_book_callback_url`. | Validación de allowlist de dominios. |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check con detalles de BD. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada para gestionar nacimientos. | 410 Gone. |
| **API10** | Unsafe Consumption of APIs | Stud Book API comprometida devuelve payload malicioso. | Validación de schema + firma de payload. |

### 13.3. Casos de Prueba Específicos de Seguridad Genealógica

| ID | Categoría | Caso de Prueba UC06 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **GEN1** | Integridad Genealógica | Intentar modificar relación padre-madre-hijo después de validación. | 409 Conflict (Optimistic Locking). |
| **GEN2** | Validación Stud Book | Stud Book no responde por 5 intentos consecutivos. | Circuit breaker abre, fallback a validación manual. |
| **GEN3** | Compatibilidad de Razas | Intentar registrar nacimiento con razas incompatibles. | 400 Bad Request (Compatibilidad validada). |
| **GEN4** | UELN Único | Intentar registrar dos nacimientos con mismo UELN. | 409 Conflict (Unicidad validada). |
| **GEN5** | Código de Caso Único | Intentar registrar dos nacimientos con mismo código de caso. | 409 Conflict (Unicidad validada). |
| **GEN6** | Secuencia UELN | Flood de requests para agotar secuencia UELN. | Rate limiting + distributed lock. |
| **GEN7** | Validación Manual | Validador humano intenta aprobar genealogía inválida. | 403 Forbidden (Validación de pureza de raza). |

### 13.4. Casos de Prueba Específicos de Seguridad DNA

| ID | Categoría | Caso de Prueba UC06 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **DNA1** | Consentimiento | Intentar verificar DNA sin consentimiento válido. | 403 Forbidden (ConsentValidator). |
| **DNA2** | Consentimiento Expirado | Usar consentimiento con más de 1 año de antigüedad. | 403 Forbidden (ConsentimientoExpiradoError). |
| **DNA3** | Tipos de Consentimiento | Consentimiento sin tipo `procesamiento_datos_dna`. | 403 Forbidden (ConsentimientoTiposFaltantesError). |
| **DNA4** | Cifrado DNA | Intentar acceder a datos DNA sin cifrar. | 403 Forbidden (RLS + Access Control). |
| **DNA5** | ZKP | Intentar verificar DNA sin ZKP proof. | 400 Bad Request (ZKP proof requerido). |
| **DNA6** | Veterinario DID | Usar DID de veterinario no válido. | 403 Forbidden (VeterinarioNoValidoError). |
| **DNA7** | Laboratorio Certificado | Usar laboratorio no certificado. | 403 Forbidden (LaboratorioNoCertificadoError). |
| **DNA8** | Resultado DNA | Resultado DNA con probabilidad fuera de rango [0, 1]. | 400 Bad Request (DNAResultValidator). |
| **DNA9** | Hash de Respuesta | Respuesta de laboratorio DNA con hash inválido. | 400 Bad Request (DNALabResponseIntegrityError). |
| **DNA10** | Retención DNA | Acceder a datos DNA después de 2 años. | 404 Not Found (Retention policy aplicada). |

### 13.5. Casos de Prueba Específicos de Seguridad de Certificados

| ID | Categoría | Caso de Prueba UC06 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **CERT1** | Emisión sin Validación | Intentar emitir certificado sin validación genealógica. | 400 Bad Request (ValidacionGenealogicaNoExitosaError). |
| **CERT2** | Emisión con Estado Inválido | Intentar emitir certificado con nacimiento en estado `PendienteValidacion`. | 400 Bad Request (EstadoNacimientoInvalidoError). |
| **CERT3** | Firma PQC | Intentar emitir certificado sin firma PQC. | 500 Internal Error (SealingManager falla). |
| **CERT4** | LTV Archive | Intentar emitir certificado sin LTV Archive. | 500 Internal Error (SealingManager falla). |
| **CERT5** | Certificado Temporal | Certificado temporal con validez > 30 días. | 400 Bad Request (Invariante violada). |
| **CERT6** | Certificado Permanente | Certificado permanente con fecha de expiración. | 400 Bad Request (Invariante violada). |
| **CERT7** | KIZUSHI No Disponible | KIZUSHI no responde al sellar certificado. | 202 Accepted + Certificado temporal emitido. |
| **CERT8** | Reintento de Certificado | Job de reintento ejecutado después de 30 días. | Certificado temporal expirado, job cancelado. |
| **CERT9** | Revocación de Certificado | Intentar revocar certificado sin multi-signature. | 403 Forbidden (Multi-signature requerido). |
| **CERT10** | Descarga de Certificado | Intentar descargar certificado de otro tenant. | 403 Forbidden (RLS). |

---

## 14. Gestión de Incidentes y Respuesta

### 14.1. Playbook de Incidentes para UC06

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Fuga de datos DNA** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `verificaciones_dna`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Falsificación de certificado** | 🔴 Crítica | < 1 hora | 1. Revocar certificado falsificado. 2. Auditoría de emisión de certificados. 3. Notificar a Legal. 4. Investigar vector de ataque. | CISO + Legal |
| **Manipulación de audit trail** | 🔴 Crítica | < 1 hora | 1. Aislar instancia de BD. 2. Restaurar desde backup inmutable. 3. Investigar vector de ataque. 4. Notificar a autoridades regulatorias si aplica. | DBA Lead + CISO |
| **Modificación de consentimiento DNA** | 🔴 Crítica | < 1 hora | 1. Revocar consentimiento modificado. 2. Notificar a propietario. 3. Auditoría de consentimientos. 4. Investigar vector de ataque. | DPO + Security |
| **Compromiso de credenciales de stud book** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de stud book. 2. Revocar accesos. 3. Auditar validaciones recientes. 4. Notificar a stud book. | Integration Lead + Security |
| **Compromiso de credenciales de SENASA** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de SENASA. 2. Revocar accesos. 3. Auditar notificaciones recientes. 4. Notificar a SENASA. | Integration Lead + Security |
| **Circuit breaker de stud book permanentemente abierto** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Reset manual del circuit breaker. 3. Ejecutar job de reconciliación. 4. Notificar a Integration Lead. | Integration Lead + SRE |
| **Job de reintento no ejecutado** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Ejecutar job manualmente. 3. Verificar distributed locks. 4. Notificar a SRE. | SRE Lead |
| **Secuencia UELN agotada** | 🟠 Alta | < 30 min | 1. Investigar causa raíz. 2. Reset de secuencia. 3. Notificar a DBA Lead. 4. Auditoría de UELNs emitidos. | DBA Lead + SRE |
| **Ataque DDoS a endpoint de registro** | 🟠 Alta | < 15 min | 1. Activar WAF rules. 2. Escalar rate limiting. 3. Habilitar CAPTCHA si aplica. | SRE Lead |
| **Manipulación de genealogía** | 🔴 Crítica | < 1 hora | 1. Revertir cambios no autorizados. 2. Auditoría de genealogías. 3. Notificar a UMA-11. 4. Investigar vector de ataque. | CISO + Genealogy Lead |
| **Fuga de fotos cifradas** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `fotos_nacimiento`. 2. Notificar a DPO. 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |

### 14.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Intentos de bypass de consentimiento DNA** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Fallos de validación regulatoria (Stud Book/SENASA/DNA Lab)** | > 20% en 5 min | Slack #security-alerts | Activar Circuit Breaker |
| **Modificaciones a tablas append-only** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de transacción + alerta DBA |
| **Optimistic Locking failures** | > 10 / min por nacimiento | Slack #security-alerts | Rate limiting agresivo |
| **Accesos no autorizados a `verificaciones_dna`** | > 50 / min | PagerDuty (P2) | Bloqueo de IP + rotación de tokens |
| **Intentos de emisión de certificado sin validación** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Job Scheduler ejecuciones fuera de horario** | > 0 (cualquier detección) | PagerDuty (P1) | Detener job + auditoría |
| **Circuit breakers abiertos persistentes** | > 1 hora | Slack #ops-alerts | Notificar a Integration Lead |
| **Fugas de datos DNA en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Re-verificaciones masivas no programadas** | > 1000 / hora | PagerDuty (P1) | Detener job + investigación |
| **Transiciones de estado inválidas** | > 0 (cualquier detección) | PagerDuty (P2) | Bloqueo + auditoría |
| **Secuencia UELN manipulada** | > 0 (cualquier detección) | PagerDuty (P1) | Reset de secuencia + auditoría |
| **Certificados temporales no renovados** | > 100 certificados | Slack #ops-alerts | Notificar a SRE + Job de reintento |
| **Consentimientos DNA expirados procesados** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de procesamiento + notificar a DPO |
| **Fotos DNA accedidas sin autorización** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + notificar a DPO |

---

## 15. ADRs de Seguridad

### 15.1. ADR-SEC-UC06-001: Append-Only Enforcement a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** El audit trail de decisiones genealógicas, certificados y consentimientos DNA es crítico para compliance legal y regulatorio. Un atacante con acceso de escritura a la BD podría alterar el historial.
- **Decisión**: Implementar triggers de base de datos que prevengan explícitamente operaciones UPDATE y DELETE en tablas de auditoría (`audit_entries`, `consentimientos_dna`, `notificaciones_senasa`).
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de storage.
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 9.
  - ⚠️ Imposibilidad de corregir errores de datos sin proceso formal de enmienda (insertar nueva fila correctiva).
  - ⚠️ Requiere permisos de DBA elevados para mantenimiento.

### 15.2. ADR-SEC-UC06-002: Optimistic Locking para Prevención de Race Conditions en CRUD

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores (coordinadores, veterinarios, validadores) podrían intentar modificar el mismo nacimiento, certificado o validación simultáneamente.
- **Decisión**: Implementar optimistic locking usando el campo `version` en las entidades `Nacimiento`, `CertificadoNacimiento`, `ValidacionGenealogica`, `VerificacionDNA`, `Genealogia`. Rechazar la transacción si la versión ha cambiado desde la lectura.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones (Lost Update Problem).
  - ✅ Mejor performance que pessimistic locking (sin bloqueos de BD).
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 15.3. ADR-SEC-UC06-003: Mutual TLS (mTLS) para Todas las Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de stud books, SENASA y laboratorios DNA manejan datos sensibles y decisiones legales/éticas. La autenticación solo por API Key es insuficiente.
- **Decisión**: Requerir mTLS (certificados X.509 mutuos) para todas las comunicaciones con sistemas regulatorios externos.
- **Consecuencias**:
  - ✅ Autenticación fuerte de ambos extremos.
  - ✅ Cifrado de datos en tránsito de extremo a extremo.
  - ✅ Prevención de ataques MitM y spoofing de APIs.
  - ⚠️ Complejidad de gestión de ciclo de vida de certificados.
  - ⚠️ Requiere coordinación con entidades externas para intercambio de certificados.

### 15.4. ADR-SEC-UC06-004: Fail-Closed para Emisión de Certificados, Fail-Open con Flag para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** Si la validación de certificado falla, no se puede permitir la emisión (riesgo de integridad legal). Si stud books o SENASA no responden, se puede permitir el registro pero marcándolo como "pendiente de verificación" (riesgo operativo).
- **Decisión**: Implementar política de seguridad diferenciada: Fail-Closed para emisión de certificados, Fail-Open con flagging para validación regulatoria.
- **Consecuencias**:
  - ✅ Protección de integridad máxima (no se emiten certificados sin validación completa).
  - ✅ Continuidad operativa (no se bloquea el registro por caída de APIs externas).
  - ⚠️ Requiere job de reconciliación para registros "pending_verification".
  - ⚠️ Complejidad de estados intermedios en el dominio.

### 15.5. ADR-SEC-UC06-005: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de stud books, SENASA y laboratorios DNA pueden fallar repetidamente, causando cascading failures en el sistema.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para Stud Book, SENASA y DNA Lab.
- **Consecuencias**:
  - ✅ Prevención de cascading failures.
  - ✅ Estado compartido entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de estado si Redis cae.
  - ⚠️ Necesita fallback a estado por defecto.

### 15.6. ADR-SEC-UC06-006: Zero-Knowledge Proofs (ZKP) para Datos DNA

- **Estado**: ✅ Accepted
- **Contexto:** Los datos DNA contienen información sensible de los equinos que no debe revelarse ni siquiera al laboratorio DNA.
- **Decisión**: Implementar ZKP (zk-SNARKs) para probar que los datos DNA son válidos sin revelar su contenido.
- **Consecuencias**:
  - ✅ Privacidad de datos DNA garantizada.
  - ✅ Cumplimiento de GDPR Art. 9.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de implementación de ZKP.
  - ⚠️ Overhead de performance en generación/verificación de pruebas.
  - ⚠️ Requiere expertise en criptografía.

### 15.7. ADR-SEC-UC06-007: Consentimientos Versionados para DNA

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos para procesamiento de datos DNA pueden cambiar con el tiempo y deben ser trazables.
- **Decisión**: Implementar consentimientos versionados con tabla append-only `consentimientos_dna` y campo `version`.
- **Consecuencias**:
  - ✅ Trazabilidad completa de consentimientos.
  - ✅ Cumplimiento de GDPR Art. 7.
  - ✅ Audit trail inmutable.
  - ⚠️ Storage adicional para versiones históricas.
  - ⚠️ Complejidad de gestión de versiones.
  - ⚠️ Necesita proceso de revocación formal.

### 15.8. ADR-SEC-UC06-008: Distributed Locks para Secuencias Únicas

- **Estado**: ✅ Accepted
- **Contexto:** Las secuencias de UELN y código de caso deben ser únicas globalmente, incluso en entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 10s para secuencias UELN y código de caso.
- **Consecuencias**:
  - ✅ Prevención de colisiones de secuencias.
  - ✅ Coordinación entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de lock si Redis cae.
  - ⚠️ Necesita monitoring de locks.

### 15.9. ADR-SEC-UC06-009: Publication Firewall con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de nacimientos no deben revelar PII sensible ni detalles de auditoría.
- **Decisión**: Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias**:
  - ✅ Privacidad de datos sensibles.
  - ✅ Cumplimiento de GDPR Art. 25.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de mantenimiento de vistas.
  - ⚠️ Requiere documentación clara de masking.
  - ⚠️ Necesita testing de vistas.

### 15.10. ADR-SEC-UC06-010: Consent Sanitization en Respuestas de Error

- **Estado**: ✅ Accepted
- **Contexto:** Las respuestas de error pueden contener información sensible de consentimientos DNA que no debe exponerse.
- **Decisión**: Nunca incluir el texto completo del consentimiento en respuestas de error. Solo retornar códigos de error genéricos.
- **Consecuencias**:
  - ✅ Privacidad de consentimientos.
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
| **RR-UC06-001** | **Compromiso de Credenciales de Stud Book** | Un atacante obtiene las credenciales del stud book y falsifica validaciones. | Baja | Crítico | **8.0** | Rotación inmediata de credenciales. Auditoría de validaciones recientes. Notificación a stud book. | Integration Lead + Security |
| **RR-UC06-002** | **Fallo en Triggers Append-Only** | Un bug en PostgreSQL o un admin con privilegios elevados desactiva los triggers de inmutabilidad. | Muy Baja | Crítico | **7.5** | Monitoring de cambios en schema de BD. Alertas de actividad de superusuarios. Backups inmutables en S3 WORM. | DBA Lead + SRE |
| **RR-UC06-003** | **Race Condition en Optimistic Locking** | Múltiples actores modifican el mismo nacimiento simultáneamente causando conflictos frecuentes. | Media | Medio | **6.0** | Rate limiting per nacimiento. Retry automático con backoff. Notificación al usuario. | Architect |
| **RR-UC06-004** | **Fuga de Datos DNA por Error de Configuración** | Un error de configuración expone datos DNA sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC06-005** | **Secuencia UELN Manipulada** | Un atacante con acceso a Redis manipula la secuencia UELN para generar colisiones. | Muy Baja | Alto | **7.0** | Monitoring de secuencias. Alertas de cambios no autorizados. Backup de secuencias. | SRE Lead + Security |
| **RR-UC06-006** | **Job de Reintento No Ejecutado** | El job scheduler no ejecuta el reintento de certificado temporal, dejando al usuario sin certificado válido. | Media | Medio | **6.0** | Monitoring de jobs. Alertas de jobs no ejecutados. Fallback manual. | SRE Lead |
| **RR-UC06-007** | **Consentimiento DNA Revocado Sin Notificación** | El propietario revoca el consentimiento DNA sin notificar al sistema, dejando datos DNA procesados ilegalmente. | Baja | Alto | **7.0** | Notification system para revocaciones. Auditoría de consentimientos. Proceso de purga automática. | DPO + Integration Lead |
| **RR-UC06-008** | **Falsificación de Certificado con PQC Comprometida** | Un atacante compromete las claves PQC y falsifica certificados. | Muy Baja | Crítico | **7.5** | Key rotation anual. HSM para claves críticas. Auditoría de certificados emitidos. | Crypto Lead + Security |
| **RR-UC06-009** | **Estudio Book API Cambia Sin Aviso** | El stud book cambia su API sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC06-010** | **ZKP Implementation Bug** | Un bug en la implementación de ZKP permite revelar datos DNA. | Muy Baja | Crítico | **7.0** | Auditoría de código ZKP. Testing exhaustivo. Fallback a encryption tradicional. | Crypto Lead + Security |
| **RR-UC06-011** | **Manipulación de Genealogía por Actor Malicioso** | Un actor malicioso modifica relaciones padre-madre-hijo para alterar genealogía. | Baja | Alto | **7.5** | Audit trail inmutable. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Genealogy Lead |
| **RR-UC06-012** | **Fuga de Fotos Cifradas** | Un atacante accede a fotos cifradas y las descifra. | Baja | Medio | **6.5** | Cifrado fuerte (AES-256-GCM). Access control estricto. Auditoría de accesos. | Security Lead |

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | Requisitos de seguridad (RS-UMA-06-XXX) |
| `06_API_Contract_OpenAPI.md` (UMA-06) | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` (UMA-06) | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` (UMA-06) | Append-only tables, RLS, triggers, optimistic locking, cifrado DNA |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | **Crítico**: GDPR Art. 9, DNA data protection |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Compliance_Framework.md` | ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR |

### 17.3. Estándares y Frameworks Externos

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
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9-processing-of-special-categories-of-personal-data/ | Special categories of data (DNA) |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25-data-protection-by-design-and-by-default/ | Privacy by Design |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Seguridad de identidad descentralizada |

---

## 18. Historial de Cambios

| Versión | Fecha | Fecha | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-22 | 2026-12-22 | Creación inicial del análisis de amenazas con STRIDE (35 amenazas), OWASP API Security Top 10 (14 amenazas), LINDDUN (12 amenazas), DREAD (scoring), controles de mitigación (Append-Only, Optimistic Locking, mTLS, Circuit Breakers, ZKP, AES-256-GCM, Consent Versioning, Distributed Locks, Publication Firewall, Consent Sanitization), estrategia de pentesting API + genealogía + DNA + certificados, gestión de incidentes genealógicos/DNA/certificados, 10 ADRs de seguridad y 12 riesgos residuales |

---

## 19. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** OWASP API Security Top 10 Analysis
- **Anexo D:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo E:** DREAD Scoring Matrix
- **Anexo F:** OWASP API Security Checklist for UC06
- **Anexo G:** Genealogía Security Checklist
- **Anexo H:** DNA Security Checklist
- **Anexo I:** Certificate Security Checklist
- **Anexo J:** Incident Response Playbook (PDF)
- **Anexo K:** Append-Only Triggers SQL Scripts
- **Anexo L:** Optimistic Locking Implementation Guide
- **Anexo M:** mTLS Configuration Guide for Regulatory APIs
- **Anexo N:** Circuit Breaker Configuration Guide
- **Anexo O:** ZKP Implementation Guide for DNA Data
- **Anexo P:** AES-256-GCM Encryption Guide
- **Anexo Q:** Consent Versioning Implementation Guide
- **Anexo R:** Distributed Locks Implementation Guide
- **Anexo S:** Publication Firewall SQL Views
- **Anexo T:** Consent Sanitization Guide
- **Anexo U:** STRIDE Methodology Guide (Microsoft)
- **Anexo V:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo W:** OWASP API Security Top 10 Documentation
- **Anexo X:** ISO 11784/11785 - Microchips de Animales
- **Anexo Y:** UELN Standard (WAHO)
- **Anexo Z:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo AA:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AB:** GDPR Art. 9 - Special Categories of Data Guidelines
- **Anexo AC:** GDPR Art. 25 - Privacy by Design Guidelines
- **Anexo AD:** W3C DID Core Security Considerations
- **Anexo AE:** Lista de Stud Books Oficiales
- **Anexo AF:** Lista de Laboratorios DNA Certificados
- **Anexo AG:** Genealogía Security Checklist
- **Anexo AH:** DNA Security Checklist
- **Anexo AI:** Certificate Security Checklist
- **Anexo AJ:** Consent Security Checklist

---

<div align="center">
<i>馬 — "Caballo" — Seguridad, integridad genealógica, protección DNA y compliance ético como pilares del registro de nacimientos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-06. Acceso obligatorio para CISO, Security Architects, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>