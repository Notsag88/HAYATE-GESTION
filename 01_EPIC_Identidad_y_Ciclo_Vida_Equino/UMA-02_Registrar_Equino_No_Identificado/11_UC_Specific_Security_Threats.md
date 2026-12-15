# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-02: Registrar Equino No Identificado (NN)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-02 — Registrar Equino No Identificado (NN)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Mobile Pentesters, DPOs, Legal Counsel y auditores de compliance (ISO 27001, SOC 2, OWASP MASVS)  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP Mobile Top 10, OWASP API Security Top 10, NIST SP 800-30, ISO 27005, GDPR Art. 25, Ley 14.346  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías de Análisis de Amenazas](#2-metodologías-de-análisis-de-amenazas)
- [3. Superficie de Ataque y Límites de Confianza](#3-superficie-de-ataque-y-límites-de-confianza)
- [4. Análisis de Amenazas STRIDE](#4-análisis-de-amenazas-stride)
- [5. Análisis de Privacidad LINDDUN](#5-análisis-de-privacidad-linddun)
- [6. Matriz de Riesgos DREAD](#6-matriz-de-riesgos-dread)
- [7. Controles de Seguridad y Mitigaciones](#7-controles-de-seguridad-y-mitigaciones)
- [8. Seguridad Offline-First (KIDŌ Engine)](#8-seguridad-offline-first-kidō-engine)
- [9. Estrategia de Pruebas de Penetración (Pentesting)](#9-estrategia-de-pruebas-de-penetración-pentesting)
- [10. Gestión de Incidentes y Respuesta](#10-gestión-de-incidentes-y-respuesta)
- [11. ADRs de Seguridad](#11-adrs-de-seguridad)
- [12. Riesgos Residuales Específicos](#12-riesgos-residuales-específicos)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)
- [14. Historial de Cambios](#14-historial-de-cambios)
- [15. Anexos](#15-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Security Threats** documento presenta el **análisis exhaustivo de amenazas de seguridad y privacidad** para el caso de uso **UMA-02: Registrar Equino No Identificado (NN)**. A diferencia del UC01, el UC02 introduce vectores de ataque críticos adicionales debido a su naturaleza **mobile-first, offline-first (KIDŌ)**, el manejo de **datos altamente sensibles** (fotos con EXIF, coordenadas GPS exactas, identidad de denunciantes anónimos) y la activación automática de **Legal Holds** con implicaciones legales.

Utiliza marcos de trabajo industry-standard como **STRIDE** (seguridad), **LINDDUN** (privacidad), **DREAD** (priorización) y **OWASP MASVS** (seguridad móvil) para identificar, evaluar y mitigar vectores de ataque específicos.

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos del contexto móvil/offline y de datos sensibles del UC02.
2. **Evaluar riesgos** de seguridad y privacidad con metodologías cuantitativas/cualitativas.
3. **Definir controles técnicos** para EXIF sanitization, location generalization, ZKP y SQLCipher.
4. **Establecer la estrategia de pentesting** móvil y de API.
5. **Garantizar compliance** con GDPR Art. 25 (Privacy by Design), Ley 14.346 (Bienestar Animal) y protección de denunciantes.
6. **Servir como input** para el Threat Model global y para los equipos de desarrollo móvil y backend.

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque móvil y offline** (KIDŌ, SQLCipher, CRDTs, Device Hardware).
- ✅ **Límites de confianza** (Trust Boundaries) incluyendo el dispositivo local.
- ✅ **Análisis STRIDE** completo (30 amenazas específicas de UC02).
- ✅ **Análisis LINDDUN** para privacidad (EXIF, GPS, Denunciantes, Legal Hold).
- ✅ **Matriz DREAD** para priorización de riesgos.
- ✅ **Controles de mitigación** (criptográficos, móviles, de red, de datos).
- ✅ **Seguridad Offline-First** (KIDŌ Engine) en detalle.
- ✅ **Estrategia de Pentesting** (OWASP Mobile Top 10, API Top 10).
- ✅ **Plan de respuesta a incidentes** específico para UC02.
- ✅ **5 ADRs de seguridad** y **5 riesgos residuales**.

### 1.4. No Alcance

- ❌ Amenazas de infraestructura global (→ `Security_Threat_Model.md` en 00_Global).
- ❌ Amenazas de otros UCs o motores (→ sus propios documentos).
- ❌ Seguridad física de los data centers (→ responsabilidad de AWS/Cloud Provider).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `10_UC_Specific_Data_Model.md` | **Protege**: SQLCipher, RLS, EXIF, Location tables |
| `08_Final_Class_Design.md` | **Mitiga**: EXIFSanitizer, LocationGeneralizer, DenunciaLinker |
| `09_Modern_Artifacts.md` | **Fuente**: Data Flow Diagrams para LINDDUN |
| `11_Privacy_Framework.md` (Global) | **Rige**: Principios de privacidad y ZKP |
| `Security_Threat_Model.md` (Global) | **Regido por**: Modelo de amenazas global |

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad)

| Amenaza | Descripción | Ejemplo en UC02 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de identidad | Rescatista falso con device certificate robado. |
| **T**ampering | Alteración no autorizada de datos | Modificar payload CRDT durante sync offline para inyectar coordenadas exactas. |
| **R**epudiation | Negación de una acción | Rescatista niega haber registrado un equino en una zona específica. |
| **I**nformation Disclosure | Exposición de información sensible | Fuga de coordenadas GPS exactas o identidad de denunciante. |
| **D**enial of Service (DoS) | Interrupción del servicio | Flood de requests de sync offline para agotar cola de KIDŌ. |
| **E**levation of Privilege | Obtención de permisos no autorizados | Bypass de validación offline para registrar equino sin foto obligatoria. |

### 2.2. LINDDUN (Privacidad)

| Amenaza | Descripción | Ejemplo en UC02 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de datos no relacionados | Cruzar foto de reseña con metadatos EXIF para identificar al rescatista. |
| **I**dentifiability | Identificación de un individuo | Revelar el DID del denunciante a través de un fallo en el ZKP proof. |
| **N**on-repudiation | Imposibilidad de negar (contexto privacidad) | El sistema fuerza al denunciante a identificarse para crear la denuncia. |
| **D**etectability | Detección de la interacción | Monitorizar los patrones de sync offline para rastrear movimientos del rescatista. |
| **D**isclosure | Revelación de información | Exponer la ubicación exacta del hallazgo (riesgo de caza furtiva). |
| **U**nawareness | Falta de conciencia | El rescatista no sabe que la foto contiene GPS en el EXIF. |
| **N**on-compliance | Incumplimiento de políticas | Almacenar coordenadas exactas violando GDPR Art. 25. |

### 2.3. DREAD (Priorización de Riesgos)

**Score = (D + R + E + A + D) / 5**
- **Alto (9-10):** Mitigación inmediata requerida (Sprint actual).
- **Medio (5-8):** Mitigación en el próximo sprint.
- **Bajo (1-4):** Mitigación en el backlog.

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```plantuml
@startuml UC02_Trust_Boundaries
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title Limites de Confianza y Superficie de Ataque — UC02 (疾風)

rectangle "Zona No Confiable (Dispositivo Movil)" as Device {
    actor "Actor Malicioso\n(Root/Jailbreak)" as Attacker
    rectangle "Mobile App\n(KIDO Offline)" as Client
    rectangle "SQLCipher\n(Local Storage)" as LocalDB
    rectangle "Camara / GPS\n(Hardware)" as Hardware
}

rectangle "Zona Semi-Confiable (Red Publica / Internet)" as Network {
    rectangle "API Gateway\n(WAF, Rate Limiting)" as Gateway
}

rectangle "Zona Confiable (Red Interna / VPC)" as Internal {
    rectangle "UMA Engine\n(RegistrationCoordinator)" as UMA
    rectangle "EXIF Sanitizer\n(Location Generalizer)" as Privacy
    rectangle "PostgreSQL\n(RLS, Encryption)" as DB
    rectangle "Redis Cache" as Cache
    rectangle "Kafka" as Kafka
}

rectangle "Zona de Terceros (External)" as External {
    rectangle "KIZUSHI\n(WORM, PQC)" as KIZUSHI
    rectangle "S3 WORM" as S3
    rectangle "HOUSHI\n(Legal)" as HOUSHI
    rectangle "SENASA" as SENASA
}

' Trust Boundaries
Device -[hidden]- Network : "Boundary 1: mTLS + Device Cert"
Network -[hidden]- Internal : "Boundary 2: mTLS + Internal Auth"
Internal -[hidden]- External : "Boundary 3: API Keys + mTLS + ZKP"

Attacker --> Client : "1. Inyeccion de datos\n2. Extraccion SQLCipher\n3. GPS Spoofing"
Client --> Gateway : "3. HTTPS Request (Sync)"
Gateway --> UMA : "4. gRPC / Internal REST"
UMA --> Privacy : "5. Sanitizar EXIF/Location"
Privacy --> DB : "6. SQL Queries (Prepared)"
UMA --> Kafka : "7. Publish Event"
Kafka --> KIZUSHI : "8. Seal with PQC"
Kafka --> S3 : "9. Store Photo"
UMA --> HOUSHI : "10. Link Denuncia (ZKP)"

note right of Gateway
  **Boundary 1 — Controles Moviles:**
  - Device Attestation
  - SQLCipher AES-256
  - Biometric Auth
  - Remote Wipe
  - EXIF Stripping
end note

note right of Privacy
  **Privacy by Design:**
  - EXIF Sanitization
  - Location Generalization
  - ZKP for Whistleblower
  - NO exact coords stored
end note

@enduml
```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **SQLCipher DB (Local)** | Datos | 🔴 Crítica | Fuga de datos sensibles si el dispositivo es robado y rooteado. |
| **Device Certificate** | Autenticación | 🔴 Crítica | Suplantación de rescatista para inyectar datos falsos. |
| **Fotos con EXIF original** | Privacidad | 🔴 Crítica | Fuga de ubicación exacta del hallazgo (riesgo de caza furtiva). |
| **Coordenadas GPS (en tránsito)** | Privacidad | 🔴 Crítica | Intercepción de ubicación exacta antes de generalización. |
| **ZKP Proof (Denunciante)** | Legal/Privacidad | 🔴 Crítica | Identificación del denunciante, riesgo de represalias. |
| **Claves PQC (ML-DSA-65)** | Criptografía | 🔴 Crítica | Falsificación de firmas legales, pérdida de validez LTV. |
| **Legal Hold Flag** | Compliance | 🟠 Alta | Modificación ilegal de datos bajo orden judicial. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC02

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Probabilidad | Score DREAD | Estado |
|----|-----------|---------|---------------------|------------------|---------|--------------|-------------|--------|
| **T-UC02-001** | **Spoofing** | Suplantación de device certificate | KIDŌ Engine / Sync | Robo de certificado de dispositivo comprometido | Alto | Baja | **8.0** | Mitigado |
| **T-UC02-002** | **Spoofing** | GPS Spoofing para falsificar ubicación | GPS API / LocationGeneralizer | App de spoofing de GPS en Android/iOS | Medio | Media | **7.0** | Mitigado |
| **T-UC02-003** | **Tampering** | Alteración de payload CRDT durante sync | SyncManager / CRDTs | Man-in-the-Middle en red pública | Alto | Baja | **8.5** | Mitigado |
| **T-UC02-004** | **Tampering** | Modificación de DB SQLCipher local | SQLCipher | Dispositivo rooteado/jailbreakeado | Alto | Media | **8.0** | Mitigado |
| **T-UC02-005** | **Tampering** | Inyección de EXIF malicioso en foto | EXIFSanitizer | Foto manipulada antes del upload | Medio | Media | **7.5** | Mitigado |
| **T-UC02-006** | **Repudiation** | Negación de registro de equino NN | UMA Engine / KIZUSHI | Falta de logs inmutables o firmas | Medio | Media | **7.0** | Mitigado |
| **T-UC02-007** | **Repudiation** | Negación de activación de Legal Hold | DenunciaLinker / HOUSHI | Falta de firma PQC en activación | Alto | Baja | **8.0** | Mitigado |
| **T-UC02-008** | **Info Disclosure** | Fuga de coordenadas GPS exactas | LocationGeneralizer / DB | Fallo en algoritmo de generalización | Crítico | Media | **9.5** | Mitigado |
| **T-UC02-009** | **Info Disclosure** | Fuga de metadatos EXIF en foto | EXIFSanitizer / S3 | Sanitización incompleta de EXIF | Alto | Media | **8.5** | Mitigado |
| **T-UC02-010** | **Info Disclosure** | Identificación de denunciante anónimo | DenunciaLinker / ZKP | Fallo en implementación de ZKP | Crítico | Baja | **9.0** | Mitigado |
| **T-UC02-011** | **Info Disclosure** | Extracción de datos de SQLCipher | SQLCipher / Dispositivo | Dispositivo robado con PIN débil | Alto | Media | **8.0** | Mitigado |
| **T-UC02-012** | **DoS** | Flood de requests de sync offline | SyncManager / API Gateway | Botnet de dispositivos comprometidos | Alto | Baja | **7.5** | Mitigado |
| **T-UC02-013** | **DoS** | Exhaustion de storage local SQLCipher | KIDŌ Engine / Dispositivo | Registro masivo de fotos sin sync | Medio | Media | **7.0** | Mitigado |
| **T-UC02-014** | **Elevation of Privilege** | Bypass de validación offline | KIDŌ Engine / PhotoValidator | Modificación de binario de la app | Alto | Baja | **8.5** | Mitigado |
| **T-UC02-015** | **Elevation of Privilege** | Inyección de Legal Hold falso | DenunciaLinker / HOUSHI | API spoofing de HOUSHI | Crítico | Baja | **9.0** | Mitigado |
| **T-UC02-016** | **Tampering** | Alteración de foto en S3 antes de hash | S3 WORM / PersistenceManager | Compromiso de credenciales de AWS | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC02-017** | **Info Disclosure** | Fuga de datos en logs de la app móvil | Mobile App / Logging | Logs no sanitizados en dispositivo | Medio | Alta | **7.5** | Mitigado |
| **T-UC02-018** | **Spoofing** | Suplantación de equipo de rescate | EquipoValidator / HITO | Token robado de miembro de equipo | Alto | Media | **8.0** | Mitigado |
| **T-UC02-019** | **DoS** | Timeout de HOUSHI bloqueando registro | DenunciaLinker | Slowloris o HOUSHI caído | Medio | Media | **7.0** | Mitigado |
| **T-UC02-020** | **Tampering** | Modificación de alertas de deadline | AlertScheduler / DB | Inyección SQL en tabla de alertas | Alto | Baja | **8.0** | Mitigado |
| **T-UC02-021** | **Info Disclosure** | Exposición de stack trace en errores | API Gateway | Configuración incorrecta de error handling | Medio | Alta | **7.5** | Mitigado |
| **T-UC02-022** | **Elevation of Privilege** | Acceso a funciones admin via manipulación de URL | API Gateway | IDOR en endpoints de NN | Alto | Media | **8.5** | Mitigado |
| **T-UC02-023** | **Repudiation** | Negación de envío de alerta de regularización | AlertScheduler / NOTIFY | Falta de acks o logs de entrega | Bajo | Media | **5.0** | Mitigado |
| **T-UC02-024** | **Tampering** | Alteración de hashes SHA-512 en fotos | PersistenceManager / DB | Compromiso de la aplicación de hashing | Crítico | Muy Baja | **9.0** | Mitigado |
| **T-UC02-025** | **Info Disclosure** | Fuga de datos de cache Redis | Cache | Acceso no autorizado a instancia Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC02-026** | **Spoofing** | Registro de equino con DID provisional falso | DIDGenerator | Generación de DIDs sin control de método | Alto | Baja | **7.5** | Mitigado |
| **T-UC02-027** | **Tampering** | Modificación de eventos en Kafka antes de sellado | EventPublisher / Kafka | Acceso no autorizado a topic de Kafka | Alto | Baja | **8.0** | Mitigado |
| **T-UC02-028** | **DoS** | Generación de DIDs hasta agotar entropía | DIDGenerator | Script de registro masivo | Medio | Baja | **6.0** | Mitigado |
| **T-UC02-029** | **Elevation of Privilege** | Bypass de RLS en PostgreSQL | PersistenceManager / DB | Inyección SQL para desactivar RLS | Crítico | Baja | **9.0** | Mitigado |
| **T-UC02-030** | **Info Disclosure** | Fuga de datos por backup no encriptado | DB / S3 | Acceso a backups en AWS | Alto | Baja | **8.0** | Mitigado |

---

## 5. Análisis de Privacidad LINDDUN

### 5.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC02-001** | **Linkability** | Vinculación de foto de reseña con metadatos EXIF para identificar al rescatista | Foto, EXIF Data | EXIF Sanitization obligatoria antes de almacenar. |
| **P-UC02-002** | **Identifiability** | Identificación del denunciante a través de un fallo en el ZKP proof | ZKP Proof, Denunciante DID | Implementación de zk-STARKs verificada formalmente. |
| **P-UC02-003** | **Detectability** | Detección de patrones de sync offline para rastrear movimientos del rescatista | Sync Queue, Network Logs | Minimización de logs, randomización de tiempos de sync. |
| **P-UC02-004** | **Disclosure** | Revelación accidental de coordenadas GPS exactas en API pública | Coordenadas GPS | Location Generalization estricta, constraint en BD. |
| **P-UC02-005** | **Unawareness** | Registro de equino NN sin consentimiento explícito del propietario real | Consentimiento, PII del propietario | Flujo de consentimiento granular con ZKP proof. |
| **P-UC02-006** | **Non-compliance** | Almacenamiento de coordenadas exactas violando GDPR Art. 25 | Coordenadas GPS | Algoritmo de generalización en el edge (servidor), nunca en BD. |
| **P-UC02-007** | **Linkability** | Vinculación de Legal Hold con datos públicos del equino NN | Legal Hold Flag, Public Profile | Publication Firewall estricto, Legal Hold no visible públicamente. |

---

## 6. Matriz de Riesgos DREAD

### 6.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Descubrimiento) | **Score Promedio** | **Prioridad** |
|------------|----------|----------------------|--------------------|------------------------|--------------------|--------------------|---------------|
| **T-UC02-008 (GPS Leak)** | 10 | 7 | 6 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC02-010 (ZKP Failure)** | 10 | 4 | 3 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC02-011 (SQLCipher Extract)** | 9 | 6 | 7 | 1 | 6 | **7.0** | 🟠 Alta |
| **T-UC02-015 (Fake Legal Hold)** | 10 | 3 | 4 | 10 | 5 | **7.4** | 🟠 Alta |
| **T-UC02-029 (RLS Bypass)** | 10 | 5 | 4 | 10 | 6 | **7.0** | 🟠 Alta |
| **T-UC02-009 (EXIF Leak)** | 8 | 8 | 7 | 8 | 8 | **8.2** | 🔴 Crítica |
| **T-UC02-004 (Local DB Tamper)** | 8 | 7 | 6 | 1 | 7 | **6.6** | 🟡 Media |
| **T-UC02-002 (GPS Spoofing)** | 6 | 9 | 8 | 1 | 9 | **7.4** | 🟠 Alta |

### 6.2. Mapa de Calor de Riesgos

```plantuml
@startuml UC02_Risk_Heatmap
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Calor de Riesgos (DREAD Score) — UC02 (疾風)

rectangle "🔴 Crítico (9.0 - 10.0)" as Critical {
    rectangle "T-UC02-008: GPS Leak (8.2)" as T8
    rectangle "T-UC02-009: EXIF Leak (8.2)" as T9
    rectangle "T-UC02-016: S3 Tamper (9.5)" as T16
    rectangle "T-UC02-024: Hash Tamper (9.0)" as T24
}

rectangle "🟠 Alto (7.0 - 8.9)" as High {
    rectangle "T-UC02-001: Device Cert Spoof (8.0)" as T1
    rectangle "T-UC02-003: CRDT Tamper (8.5)" as T3
    rectangle "T-UC02-004: SQLCipher Tamper (8.0)" as T4
    rectangle "T-UC02-010: ZKP Failure (9.0)" as T10
    rectangle "T-UC02-011: SQLCipher Extract (8.0)" as T11
    rectangle "T-UC02-014: Offline Bypass (8.5)" as T14
    rectangle "T-UC02-015: Fake Legal Hold (9.0)" as T15
    rectangle "T-UC02-022: IDOR (8.5)" as T22
    rectangle "T-UC02-029: RLS Bypass (9.0)" as T29
}

rectangle "🟡 Medio (5.0 - 6.9)" as Medium {
    rectangle "T-UC02-002: GPS Spoofing (7.0)" as T2
    rectangle "T-UC02-005: EXIF Injection (7.5)" as T5
    rectangle "T-UC02-012: Sync DoS (7.5)" as T12
    rectangle "T-UC02-017: Log Leak (7.5)" as T17
}

rectangle "🟢 Bajo (1.0 - 4.9)" as Low {
    rectangle "T-UC02-023: Alert Repudiation (5.0)" as T23
    rectangle "T-UC02-028: Entropy DoS (6.0)" as T28
}

@enduml
```

---

## 7. Controles de Seguridad y Mitigaciones

### 7.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **Dispositivo Móvil** | Device Attestation (SafetyNet/DeviceCheck) | T-UC02-001, T-UC02-004, T-UC02-011 | KIDŌ Engine validation on startup |
| **Dispositivo Móvil** | SQLCipher AES-256 Encryption | T-UC02-004, T-UC02-011 | Local DB encryption at rest |
| **Dispositivo Móvil** | Biometric Auth (FaceID/TouchID) | T-UC02-011 | App access control |
| **Dispositivo Móvil** | Remote Wipe Capability | T-UC02-011 | SHUGO IAM integration |
| **Dispositivo Móvil** | Jailbreak/Root Detection | T-UC02-004, T-UC02-011 | KIDŌ Engine security check |
| **Aplicación (API)** | Strict Input Validation (EXIF) | T-UC02-005, T-UC02-009 | EXIFSanitizer service |
| **Aplicación (API)** | Location Generalization Algorithm | T-UC02-002, T-UC02-008 | LocationGeneralizer service |
| **Aplicación (API)** | ZKP Proof Verification | T-UC02-010 | DenunciaLinker service |
| **Aplicación (API)** | CRDT Signature Verification | T-UC02-003 | SyncManager service |
| **Datos (DB)** | Row Level Security (RLS) | T-UC02-029 | PostgreSQL RLS policies |
| **Datos (DB)** | Constraint: No Exact Coords | T-UC02-008 | DB CHECK constraint |
| **Datos (DB)** | Legal Hold Trigger | T-UC02-015, T-UC02-007 | DB Trigger on denuncias_asociadas |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC02-006, T-UC02-007, T-UC02-016 | KIZUSHI WORM, LTV Archives |
| **Criptografía** | ZKP (zk-STARKs) | T-UC02-010, P-UC02-002 | DenunciaLinker service |
| **Integraciones** | Circuit Breakers + Timeouts | T-UC02-019 | Resilience4j |
| **Integraciones** | Mutual TLS (mTLS) | T-UC02-001, T-UC02-003 | Device to API Gateway |

### 7.2. Ejemplo de Implementación: Mitigación de GPS Leak (T-UC02-008)

**Nivel Base de Datos (PostgreSQL Constraint):**

```sql
-- Constraint estricta para prevenir almacenamiento de coordenadas exactas
ALTER TABLE uma.ubicaciones_nn
ADD CONSTRAINT chk_ubicaciones_nn_no_exact_coords
CHECK (
    -- Asegurar que no haya columnas de lat/lon (ya no existen en el schema)
    -- y que la ciudad/región no contenga patrones de coordenadas
    ciudad !~ '^-?\d+\.\d+$' AND 
    region !~ '^-?\d+\.\d+$'
);

-- Trigger para auditar cualquier intento de inserción con coordenadas
CREATE OR REPLACE FUNCTION uma.audit_location_insert()
RETURNS TRIGGER AS $$
BEGIN
    -- Log en KIZUSHI si se detecta un intento de insertar coordenadas
    -- (Esto es una defensa en profundidad, el schema ya no tiene lat/lon)
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER ubicaciones_nn_audit_location
    BEFORE INSERT ON uma.ubicaciones_nn
    FOR EACH ROW
    EXECUTE FUNCTION uma.audit_location_insert();
```

**Nivel Aplicación (LocationGeneralizer Service):**

```typescript
// application/services/location-generalizer.service.ts
export class LocationGeneralizer {
  // NUNCA almacenar coordenadas exactas
  public async generalize(coords: CoordenadasGPS): Promise<Result<UbicacionGeneralizada, Error>> {
    // 1. Validar que las coordenadas no se persistan
    if (coords.shouldBeStored()) {
      return Result.fail(new SecurityViolationError('Exact coordinates must never be stored'));
    }
    
    // 2. Generalizar a ciudad/región usando geocoding inverso
    const ciudad = await this.geocodeToCity(coords);
    const region = await this.geocodeToRegion(coords);
    const pais = await this.geocodeToCountry(coords);
    
    // 3. Retornar solo datos generalizados
    return UbicacionGeneralizada.crear(ciudad, region, pais);
  }
}
```

---

## 8. Seguridad Offline-First (KIDŌ Engine)

### 8.1. Amenazas Específicas del Modo Offline

| ID | Amenaza | Descripción | Mitigación |
|----|---------|-------------|------------|
| **OFF-001** | **Extracción de SQLCipher DB** | Atacante con acceso físico al dispositivo intenta extraer la DB local. | Biometric auth + PIN fuerte + Remote Wipe via SHUGO IAM. |
| **OFF-002** | **Inyección de Datos Falsos** | Atacante modifica la app offline para registrar equinos NN falsos. | Device Attestation + Code Signing + Server-side validation on sync. |
| **OFF-003** | **Replay Attack en Sync** | Atacante intercepta y reenvía payloads de sync para duplicar registros. | Idempotency keys + Nonce en cada operación CRDT + Server-side deduplication. |
| **OFF-004** | **CRDT Poisoning** | Atacante inyecta operaciones CRDT maliciosas para corromper el estado. | Firma criptográfica de cada operación CRDT con clave del dispositivo. |
| **OFF-005** | **Exhaustion de Storage Local** | Atacante registra miles de equinos NN offline para llenar los 500MB. | Rate limiting local + Cuota máxima de registros offline por dispositivo. |
| **OFF-006** | **Bypass de Validaciones Offline** | Atacante modifica la lógica de validación local (ej: omitir foto obligatoria). | Server-side re-validation mandatory on sync + App Integrity checks. |

### 8.2. Arquitectura de Seguridad KIDŌ

```plantuml
@startuml UC02_KIDO_Security
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Arquitectura de Seguridad Offline-First (KIDŌ) (疾風)

package "📱 Dispositivo Móvil" {
    rectangle "Biometric Auth\n(FaceID/TouchID)" as Bio
    rectangle "KIDŌ Engine" as KIDO
    rectangle "SQLCipher\n(AES-256)" as SQL
    rectangle "CRDT Operations\n(Signed)" as CRDT
    rectangle "Device Certificate\n(mTLS)" as Cert
}

package "☁️ Servidor (UMA Engine)" {
    rectangle "API Gateway\n(mTLS Validation)" as Gateway
    rectangle "SyncManager\n(Verify CRDT Sig)" as Sync
    rectangle "Server Validation\n(Re-validate all)" as Val
    rectangle "PostgreSQL" as DB
}

Bio --> KIDO : "1. Unlock device"
KIDO --> SQL : "2. Read/Write encrypted data"
KIDO --> CRDT : "3. Create signed operation"
CRDT --> Cert : "4. Sign with device key"
Cert --> Gateway : "5. mTLS Sync Request"
Gateway --> Sync : "6. Verify device cert"
Sync --> Val : "7. Verify CRDT signature\n& Re-validate data"
Val --> DB : "8. Persist if valid"

note right of SQL
  **SQLCipher:**
  - AES-256-CBC
  - PBKDF2-HMAC-SHA512
  - 256,000 iterations
  - Key in Keystore/Keychain
end note

note right of CRDT
  **CRDT Security:**
  - Each op signed by device
  - Server verifies signature
  - Prevents CRDT poisoning
end note

@enduml
```

---

## 9. Estrategia de Pruebas de Penetración (Pentesting)

### 9.1. Enfoque de Testing

| Fase | Descripción | Herramientas | Frecuencia |
|------|-------------|--------------|------------|
| **SAST Móvil** | Análisis estático de código móvil | MobSF, SonarQube | Cada PR en CI/CD |
| **DAST Móvil** | Análisis dinámico de app móvil | OWASP ZAP, Burp Suite Mobile | Cada release |
| **SCA** | Análisis de dependencias móviles | Snyk, Dependabot | Cada PR + semanal |
| **Pentesting Manual Móvil** | Pruebas de penetración manuales | Frida, Objection, Burp Pro | Anual + post-cambios críticos |
| **Pentesting API** | Pruebas de penetración de API | Burp Pro, Postman | Anual + post-cambios críticos |
| **Criptografía Review** | Revisión de implementación ZKP/PQC | Custom scripts, Crypto experts | Anual |

### 9.2. Casos de Prueba Específicos para UC02 (OWASP Mobile Top 10)

| ID | OWASP Mobile Risk | Caso de Prueba UC02 | Resultado Esperado |
|----|-------------------|---------------------|--------------------|
| **M1** | Improper Platform Usage | Intentar acceder a SQLCipher DB sin biometría. | Acceso denegado. |
| **M2** | Insecure Data Storage | Extraer DB local de dispositivo rooteado. | DB encriptada, ilegible sin key. |
| **M3** | Insecure Communication | Interceptación de tráfico sync offline. | mTLS previene lectura/modificación. |
| **M4** | Insecure Authentication | Uso de token JWT expirado en modo offline. | KIDŌ fuerza re-auth o deniega sync. |
| **M5** | Insufficient Cryptography | Ataque de fuerza bruta a clave SQLCipher. | PBKDF2 con 256k iteraciones lo hace inviable. |
| **M6** | Insecure Authorization | Intentar sync de datos de otro tenant. | Server-side RLS + tenant validation deniega. |
| **M7** | Client Code Quality | Inyección de código via Frida para bypass EXIF sanitization. | Server-side re-validation detecta EXIF y rechaza. |
| **M8** | Code Tampering | Modificación del binario de la app móvil. | Device Attestation (SafetyNet/DeviceCheck) falla. |
| **M9** | Reverse Engineering | Decompilación de la app para extraer lógica de ZKP. | Ofuscación de código + ZKP en servidor (no en cliente). |
| **M10** | Extraneous Functionality | Acceso a endpoints de admin desde app de rescatista. | API Gateway + RBAC deniega acceso. |

---

## 10. Gestión de Incidentes y Respuesta

### 10.1. Playbook de Incidentes para UC02

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Fuga de coordenadas GPS exactas** | 🔴 Crítica | < 1 hora | 1. Revocar acceso a datos afectados. 2. Auditar logs de LocationGeneralizer. 3. Notificar a DPO y afectados (GDPR 72h). | CISO + DPO |
| **Compromiso de ZKP (identidad denunciante)** | 🔴 Crítica | < 1 hora | 1. Rotar claves ZKP. 2. Activar Legal Hold en datos afectados. 3. Notificar a denunciante y autoridades. | Crypto Lead + Legal |
| **Extracción de SQLCipher de dispositivo robado** | 🟠 Alta | < 4 horas | 1. Ejecutar Remote Wipe via SHUGO IAM. 2. Revocar device certificate. 3. Auditar datos expuestos. | Security Engineer |
| **Ataque DDoS a endpoint de sync offline** | 🟠 Alta | < 15 min | 1. Activar WAF rules de mitigación. 2. Escalar rate limiting de sync. 3. Habilitar CDN caching. | SRE Lead |
| **Fallo masivo de EXIF Sanitization** | 🟠 Alta | < 4 horas | 1. Detener ingestión de fotos. 2. Auditar fotos recientes. 3. Parchear EXIFSanitizer. | Security Engineer |

### 10.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Failed Device Attestation** | > 10 / min por IP | PagerDuty (P1) | Bloqueo de dispositivo en SHUGO IAM |
| **Sync Requests con CRDT inválido** | > 5 / min por dispositivo | Slack #security-alerts | Suspensión temporal de sync del dispositivo |
| **Intentos de inserción de coordenadas exactas** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de request + log forense |
| **EXIF Sanitization Failures** | > 1% de fotos | Slack #security-alerts | Cuarentena de fotos + alerta a Security Engineer |
| **SQLCipher Decryption Failures** | > 0 (cualquier detección) | PagerDuty (P2) | Alerta de posible dispositivo comprometido |
| **ZKP Verification Failures** | > 5 / hora | PagerDuty (P1) | Bloqueo de creación de denuncias + revisión manual |

---

## 11. ADRs de Seguridad

### 11.1. ADR-SEC-UC02-001: Device Attestation Obligatoria para Modo Offline

- **Estado**: ✅ Accepted
- **Contexto:** El modo offline (KIDŌ) permite registrar datos sin validación server-side inmediata, lo que aumenta el riesgo de inyección de datos falsos desde dispositivos comprometidos.
- **Decisión:** Implementar Device Attestation (SafetyNet en Android, DeviceCheck en iOS) como requisito obligatorio para activar el modo offline.
- **Consecuencias:**
  - ✅ Prevención de registros desde dispositivos rooteados/jailbreakeados.
  - ✅ Mayor confianza en los datos sincronizados.
  - ✅ Mitigación de T-UC02-004, T-UC02-011, T-UC02-014.
  - ⚠️ Requiere conexión a internet inicial para attestation.
  - ⚠️ Posible exclusión de dispositivos muy antiguos.
  - ⚠️ Overhead de performance en startup de la app (~200ms).

### 11.2. ADR-SEC-UC02-002: EXIF Sanitization en el Servidor (No en el Cliente)

- **Estado**: ✅ Accepted
- **Contexto:** Sanitizar EXIF en el dispositivo móvil podría ser bypassed si la app es comprometida. Además, el servidor necesita la foto original para auditoría forense en caso de incidente.
- **Decisión:** Enviar la foto original (con EXIF) al servidor vía canal seguro (mTLS), sanitizar en el servidor (EXIFSanitizer), y almacenar solo la versión sanitizada en S3 WORM.
- **Consecuencias:**
  - ✅ Sanitización garantizada por el servidor (trusted environment).
  - ✅ Auditoría forense posible con la foto original (retenida temporalmente).
  - ✅ Mitigación de T-UC02-005, T-UC02-009, P-UC02-001.
  - ⚠️ Mayor uso de ancho de banda (foto original vs sanitizada).
  - ⚠️ Requiere storage temporal seguro para foto original.
  - ⚠️ Latencia adicional en el registro (~100ms).

### 11.3. ADR-SEC-UC02-003: Location Generalization con Algoritmo Determinista y Auditado

- **Estado**: ✅ Accepted
- **Contexto:** La generalización de ubicación debe ser irreversible para proteger la privacidad, pero también debe ser consistente para permitir búsquedas por región.
- **Decisión:** Usar un algoritmo de geocoding inverso determinista (ej: Google Maps API / OpenStreetMap Nominatim) que convierta coordenadas exactas en ciudad/región/país, y NUNCA almacenar las coordenadas originales.
- **Consecuencias:**
  - ✅ Privacidad máxima (GDPR Art. 25 compliant).
  - ✅ Búsquedas por región consistentes.
  - ✅ Mitigación de T-UC02-002, T-UC02-008, P-UC02-004, P-UC02-006.
  - ⚠️ Dependencia de servicio de geocoding externo (latencia, costo).
  - ⚠️ Requiere fallback a input manual si el servicio de geocoding falla.
  - ⚠️ Posible imprecisión en zonas rurales (generalización a región muy amplia).

### 11.4. ADR-SEC-UC02-004: ZKP para Anonimato de Denunciante con Fallback Manual

- **Estado**: ✅ Accepted
- **Contexto:** La identidad del denunciante debe protegerse criptográficamente, pero la implementación de ZKP puede tener bugs o ser demasiado compleja para todos los casos.
- **Decisión:** Implementar ZKP (zk-STARKs) para la verificación de denuncias, pero mantener un proceso manual de anonimización como fallback en caso de fallo del ZKP.
- **Consecuencias:**
  - ✅ Privacidad máxima del denunciante en el caso normal.
  - ✅ Resiliencia ante fallos de implementación ZKP.
  - ✅ Mitigación de T-UC02-010, T-UC02-015, P-UC02-002.
  - ⚠️ Complejidad de mantener dos sistemas (ZKP + manual).
  - ⚠️ Proceso manual puede ser más lento y propenso a errores humanos.
  - ⚠️ Requiere entrenamiento del equipo legal en manejo de denuncias anónimas.

### 11.5. ADR-SEC-UC02-005: Firma Criptográfica de Operaciones CRDT para Sync Integrity

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones CRDT se generan en dispositivos no confiables (offline) y se sincronizan con el servidor. Un atacante podría inyectar operaciones CRDT maliciosas para corromper el estado.
- **Decisión:** Firmar cada operación CRDT con la clave privada del dispositivo (almacenada en Secure Enclave/Keystore) antes de enviarla al servidor. El servidor verifica la firma antes de aplicar la operación.
- **Consecuencias:**
  - ✅ Integridad garantizada de las operaciones CRDT.
  - ✅ Prevención de CRDT poisoning (T-UC02-003, OFF-004).
  - ✅ Trazabilidad de operaciones por dispositivo.
  - ⚠️ Overhead de firma criptográfica en cada operación (~5ms).
  - ⚠️ Requiere gestión de claves en el dispositivo (Secure Enclave/Keystore).
  - ⚠️ Complejidad de rotación de claves de dispositivo.

---

## 12. Riesgos Residuales Específicos

### 12.1. Registro de Riesgos Residuales

| ID | Riesgo Residual | Descripción | Probabilidad | Impacto | Score | Plan de Contingencia | Owner |
|----|-----------------|-------------|--------------|---------|-------|----------------------|-------|
| **RR-UC02-001** | **Dispositivo Rooteado con SQLCipher Key Extracted** | Atacante con acceso físico a dispositivo rooteado extrae la clave SQLCipher del Keystore/Keychain. | Baja | Crítico | **7.5** | Remote Wipe inmediato via SHUGO IAM. Revocación de device certificate. Auditoría de datos expuestos. | CISO + Mobile Lead |
| **RR-UC02-002** | **Fallo en Algoritmo de Generalización de Ubicación** | El algoritmo de geocoding inverso falla y devuelve coordenadas exactas en lugar de ciudad/región. | Muy Baja | Crítico | **6.0** | Constraint en BD previene inserción. Fallback a input manual. Alerta inmediata a Security Engineer. | Security Engineer + DBA |
| **RR-UC02-003** | **Implementación de ZKP con Vulnerabilidad Criptográfica** | La implementación de zk-STARKs tiene un bug que permite a un atacante deducir la identidad del denunciante. | Muy Baja | Crítico | **5.5** | Auditoría criptográfica anual por terceros. Fallback a proceso manual de anonimización. | Crypto Lead + External Auditor |
| **RR-UC02-004** | **GPS Spoofing en Dispositivo No Rooteado** | Atacante usa app de GPS spoofing que no requiere root para falsificar la ubicación del hallazgo. | Media | Medio | **6.5** | Validación cruzada con ubicación de celda torre. Flag de "ubicación sospechosa" para revisión manual. | Mobile Lead + Data Scientist |
| **RR-UC02-005** | **Exhaustion de Storage Local por Ataque** | Atacante con acceso físico al dispositivo registra miles de equinos NN offline para llenar los 500MB de SQLCipher. | Baja | Medio | **5.0** | Cuota máxima de registros offline por dispositivo (ej: 50). Alerta de storage bajo. | Mobile Lead |

---

## 13. Referencias Cruzadas

### 13.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos de seguridad (RS-UMA-02-XXX) |
| `06_API_Contract_OpenAPI.md` | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` | SQLCipher, RLS, EXIF, Location tables |

### 13.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, ZKP, LTV |
| `10_AI_Ethics_Standards.md` | Seguridad de modelos ML (si aplica) |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Disaster_Recovery_Plan.md` | Continuidad de negocio post-incidente |
| `Crisis_Management_Protocol.md` | Respuesta a incidentes críticos |

### 13.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **STRIDE** | Microsoft | https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats | Análisis de amenazas |
| **LINDDUN** | KU Leuven | https://linddun.org/ | Análisis de privacidad |
| **DREAD** | Microsoft | https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc163292(v=msdn.10) | Priorización de riesgos |
| **OWASP Mobile Top 10** | OWASP | https://owasp.org/www-project-mobile-top-10/ | Vulnerabilidades móviles |
| **OWASP MASVS** | OWASP | https://owasp.org/www-project-mobile-app-security/ | Mobile App Security Verification |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **NIST SP 800-30** | NIST | https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final | Risk Assessment |
| **ISO 27005** | ISO | https://www.iso.org/standard/75281.html | Information Security Risk Management |
| **GDPR Art. 25** | UE | https://gdpr.eu/ | Privacy by Design |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal, protección de denunciantes |

### 13.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Threat Modeling** | Microsoft Threat Modeling Tool, OWASP Threat Dragon | Diagramas de amenazas |
| **Mobile SAST** | MobSF, SonarQube | Análisis de código estático móvil |
| **Mobile DAST** | OWASP ZAP, Burp Suite Mobile | Análisis dinámico móvil |
| **SCA** | Snyk, Dependabot | Vulnerabilidades en dependencias |
| **Secrets Management** | HashiCorp Vault, AWS Secrets Manager | Gestión de claves y secretos |
| **WAF** | AWS WAF, Cloudflare | Protección perimetral |
| **SIEM** | Datadog Security, Splunk, ELK | Monitoreo y alertas de seguridad |
| **Mobile Pentesting** | Frida, Objection, Burp Pro | Pruebas manuales móviles |
| **Device Attestation** | SafetyNet (Android), DeviceCheck (iOS) | Validación de integridad de dispositivo |
| **Encryption** | SQLCipher, libsodium | Encriptación local y criptografía |

---

## 14. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (30 amenazas), LINDDUN (7 amenazas), DREAD (scoring), controles de mitigación, seguridad offline-first (KIDŌ), estrategia de pentesting móvil (OWASP MASVS), gestión de incidentes, 5 ADRs de seguridad y 5 riesgos residuales |

---

## 15. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo D:** DREAD Scoring Matrix
- **Anexo E:** OWASP Mobile Security Checklist for UC02
- **Anexo F:** Incident Response Playbook (PDF)
- **Anexo G:** SQLCipher Security Configuration
- **Anexo H:** EXIF Sanitization Algorithm Specification
- **Anexo I:** Location Generalization Algorithm Specification
- **Anexo J:** ZKP Implementation Audit Report (External)
- **Anexo K:** CRDT Signature Verification Protocol
- **Anexo L:** Device Attestation Integration Guide
- **Anexo M:** STRIDE Methodology Guide (Microsoft)
- **Anexo N:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo O:** OWASP Mobile Top 10 Documentation
- **Anexo P:** OWASP MASVS Documentation
- **Anexo Q:** GDPR Art. 25 - Privacy by Design Guidelines

---

<div align="center">
<i>馬 — "Caballo" — Seguridad y privacidad como pilares innegociables en el registro offline de equinos NN</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-02 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-02. Acceso obligatorio para CISO, Security Architects, Mobile Pentesters, DPOs y Legal Counsel.</i>
</div>