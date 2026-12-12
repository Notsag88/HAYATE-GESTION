# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Penetration Testers, DPOs y auditores de compliance (ISO 27001, SOC 2)  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, PASTA, OWASP Top 10, OWASP API Security Top 10, NIST SP 800-30, ISO 27005  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías de Análisis de Amenazas](#2-metodologías-de-análisis-de-amenazas)
- [3. Superficie de Ataque y Límites de Confianza](#3-superficie-de-ataque-y-límites-de-confianza)
- [4. Análisis de Amenazas STRIDE](#4-análisis-de-amenazas-stride)
- [5. Análisis de Privacidad LINDDUN](#5-análisis-de-privacidad-linddun)
- [6. Matriz de Riesgos DREAD](#6-matriz-de-riesgos-dread)
- [7. Controles de Seguridad y Mitigaciones](#7-controles-de-seguridad-y-mitigaciones)
- [8. Estrategia de Pruebas de Penetración (Pentesting)](#8-estrategia-de-pruebas-de-penetración-pentesting)
- [9. Seguridad en Integraciones Externas](#9-seguridad-en-integraciones-externas)
- [10. Gestión de Incidentes y Respuesta](#10-gestión-de-incidentes-y-respuesta)
- [11. ADRs de Seguridad](#11-adrs-de-seguridad)
- [12. Riesgos Residuales Específicos](#12-riesgos-residuales-específicos)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)
- [14. Historial de Cambios](#14-historial-de-cambios)
- [15. Anexos](#15-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Security Threats** documento presenta el **análisis exhaustivo de amenazas de seguridad y privacidad** para el caso de uso **UMA-01: Registrar Equino Identificado**. Utiliza marcos de trabajo industry-standard como **STRIDE** (para amenazas de seguridad), **LINDDUN** (para amenazas de privacidad) y **DREAD** (para priorización de riesgos) para identificar, evaluar y mitigar vectores de ataque específicos contra los componentes, flujos de datos y activos críticos de este UC.

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos contra el flujo de registro de equinos.
2. **Evaluar riesgos** de seguridad y privacidad con metodologías cuantitativas/cualitativas.
3. **Definir controles técnicos y organizativos** para mitigar amenazas.
4. **Establecer la estrategia de pentesting** para validar la efectividad de los controles.
5. **Garantizar compliance** con ISO 27001, SOC 2, GDPR, y Ley 25.326.
6. **Servir como input** para el Threat Model global de HAYATE y para los equipos de desarrollo y operaciones.

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque** del UC01 (APIs, UI, integraciones externas).
- ✅ **Límites de confianza** (Trust Boundaries) y flujos de datos.
- ✅ **Análisis STRIDE** completo (24 amenazas identificadas).
- ✅ **Análisis LINDDUN** para privacidad de datos personales y equinos.
- ✅ **Matriz DREAD** para priorización de riesgos.
- ✅ **Controles de mitigación** (criptográficos, de red, de aplicación, de datos).
- ✅ **Estrategia de Pentesting** (OWASP Top 10, API Security Top 10).
- ✅ **Seguridad en integraciones** (SENASA, Stud Books, SHUGO, KIZUSHI).
- ✅ **Plan de respuesta a incidentes** específico para UC01.
- ✅ **5 ADRs de seguridad** y **5 riesgos residuales**.

### 1.4. No Alcance

- ❌ Amenazas de infraestructura global (→ `Security_Threat_Model.md` en 00_Global).
- ❌ Amenazas de otros UCs o motores (→ sus propios documentos).
- ❌ Seguridad física de los data centers (→ responsabilidad de AWS/Cloud Provider).

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `08_SHUGO_Authorization_Matrix.md` | **Mitiga**: Elevation of Privilege, Spoofing |
| `09_Cryptographic_Standards.md` | **Mitiga**: Tampering, Repudiation, Info Disclosure |
| `10_UC_Specific_Data_Model.md` | **Protege**: Datos en reposo, RLS, Encriptación |
| `Security_Threat_Model.md` (Global) | **Regido por**: Modelo de amenazas global |
| `11_Privacy_Framework.md` (Global) | **Alineado con**: Principios de privacidad |

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad)

Modelo de Microsoft para clasificar amenazas de seguridad:

| Amenaza | Descripción | Ejemplo en UC01 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de identidad | Atacante usa JWT robado para registrar equino. |
| **T**ampering | Alteración no autorizada de datos | Modificar el valor del microchip en tránsito. |
| **R**epudiation | Negación de una acción realizada | Usuario niega haber registrado un equino. |
| **I**nformation Disclosure | Exposición de información sensible | Fuga de PII del propietario en perfil público. |
| **D**enial of Service (DoS) | Interrupción del servicio | Flood de requests a POST /v1/equinos. |
| **E**levation of Privilege | Obtención de permisos no autorizados | Tenant A accede a datos de Tenant B (BOLA). |

### 2.2. LINDDUN (Privacidad)

Modelo para amenazas de privacidad (extensión de STRIDE):

| Amenaza | Descripción | Ejemplo en UC01 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de datos no relacionados | Cruzar microchip con datos de ubicación para rastrear al propietario. |
| **I**dentifiability | Identificación de un individuo | Revelar el DID del propietario en un perfil público. |
| **N**on-repudiation | Imposibilidad de negar una acción (en contexto de privacidad, a veces indeseada) | El sistema fuerza al denunciante a identificarse. |
| **D**etectability | Detección de la interacción de un usuario | Monitorizar qué equinos consulta un usuario específico. |
| **D**isclosure | Revelación de información sobre un individuo | Exponer el historial médico del propietario. |
| **U**nawareness | Falta de conciencia sobre el tratamiento de datos | Registrar un equino sin consentimiento explícito del propietario. |
| **N**on-compliance | Incumplimiento de políticas de privacidad | Retener datos de un equino más tiempo del permitido por GDPR. |

### 2.3. DREAD (Priorización de Riesgos)

Modelo para cuantificar el riesgo (escala 1-10):

| Criterio | Descripción |
|----------|-------------|
| **D**amage Potential | Daño potencial si la amenaza se materializa. |
| **R**eproducibility | Facilidad para reproducir el ataque. |
| **E**xploitability | Facilidad para explotar la vulnerabilidad. |
| **A**ffected Users | Número de usuarios afectados. |
| **D**iscoverability | Facilidad para descubrir la vulnerabilidad. |

**Score = (D + R + E + A + D) / 5**
- **Alto (9-10):** Mitigación inmediata requerida.
- **Medio (5-8):** Mitigación en el próximo sprint.
- **Bajo (1-4):** Mitigación en el backlog.

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```plantuml
@startuml UC01_Trust_Boundaries
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9
skinparam shadowing false

title Limites de Confianza y Superficie de Ataque — UC01 (疾風)

rectangle "Zona No Confiable (Internet)" as Internet {
    actor "Actor Malicioso" as Attacker
    rectangle "WebForm / MobileApp" as Client
}

rectangle "Zona Semi-Confiable (DMZ / API Gateway)" as DMZ {
    rectangle "API Gateway\n(WAF, Rate Limiting)" as Gateway
    rectangle "SHUGO IAM\n(AuthN/AuthZ)" as SHUGO
}

rectangle "Zona Confiable (Red Interna / VPC)" as Internal {
    rectangle "UMA Engine\n(RegistrationCoordinator)" as UMA
    rectangle "PostgreSQL\n(RLS, Encryption)" as DB
    rectangle "Redis Cache" as Cache
    rectangle "Kafka" as Kafka
}

rectangle "Zona de Terceros (External)" as External {
    rectangle "SENASA API" as SENASA
    rectangle "Stud Book API" as StudBook
    rectangle "KIZUSHI\n(WORM, PQC)" as KIZUSHI
    rectangle "S3 WORM" as S3
}

' Trust Boundaries
Internet -[hidden]- DMZ : "Boundary 1: TLS 1.3 + mTLS"
DMZ -[hidden]- Internal : "Boundary 2: mTLS + Internal Auth"
Internal -[hidden]- External : "Boundary 3: API Keys + mTLS + ZKP"

Attacker --> Client : "1. Inyeccion de datos"
Attacker --> Gateway : "2. DDoS / BOLA / Auth Bypass"
Client --> Gateway : "3. HTTPS Request"
Gateway --> SHUGO : "4. Token Introspection"
Gateway --> UMA : "5. gRPC / Internal REST"
UMA --> DB : "6. SQL Queries (Prepared)"
UMA --> Cache : "7. Redis Protocol"
UMA --> Kafka : "8. Publish Event"
UMA --> SENASA : "9. REST API (mTLS)"
UMA --> KIZUSHI : "10. gRPC (PQC Seal)"
Kafka --> S3 : "11. Store Document"

note right of Gateway
  **Boundary 1 — Controles:**
  - WAF (Web Application Firewall)
  - Rate Limiting
  - TLS 1.3
  - JWT Validation
end note

note right of UMA
  **Boundary 2 — Controles:**
  - mTLS (Mutual TLS)
  - Service Mesh (Istio)
  - Internal RBAC
  - Network Policies
end note

note right of External
  **Boundary 3 — Controles:**
  - API Keys / OAuth 2.0
  - Circuit Breakers
  - Data Masking
  - ZKP Verification
end note

@enduml
```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **Credenciales de Actor (JWT)** | Autenticación | 🔴 Crítica | Acceso no autorizado al sistema. |
| **Claves PQC (ML-DSA-65)** | Criptografía | 🔴 Crítica | Falsificación de firmas legales, pérdida de validez LTV. |
| **Datos de Equinos (PII + DID)** | Datos de Negocio | 🔴 Crítica | Fraude, robo de identidad, pérdida de confianza. |
| **Audit Trail (KIZUSHI WORM)** | Compliance | 🔴 Crítica | Imposibilidad de auditar, sanciones regulatorias. |
| **Microchips / UELN** | Identificadores | 🟠 Alta | Duplicación de identidad, mercado negro de equinos. |
| **Configuración de RLS** | Base de Datos | 🟠 Alta | Fuga de datos entre tenants (multi-tenancy breach). |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC01

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Probabilidad | Score DREAD | Estado |
|----|-----------|---------|---------------------|------------------|---------|--------------|-------------|--------|
| **T-001** | **Spoofing** | Suplantación de identidad de actor | API Gateway / SHUGO | Robo de JWT, Phishing, Session Hijacking | Alto | Media | **9.0** | Mitigado |
| **T-002** | **Spoofing** | Suplantación de SENASA/Stud Book | UMA Engine | Man-in-the-Middle (MitM), DNS Spoofing | Alto | Baja | **8.0** | Mitigado |
| **T-003** | **Tampering** | Alteración de datos de microchip en tránsito | API Gateway -> UMA | MitM en canal no cifrado | Alto | Baja | **8.5** | Mitigado |
| **T-004** | **Tampering** | Modificación de DID Document en KIZUSHI | KIZUSHI Interface | Compromiso de claves de KIZUSHI | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-005** | **Repudiation** | Negación de registro de equino | UMA Engine / KIZUSHI | Falta de logs inmutables o firmas | Medio | Media | **7.0** | Mitigado |
| **T-006** | **Repudiation** | Negación de transferencia de propiedad | Persistence Manager | Falta de firma PQC en contratos | Alto | Media | **8.0** | Mitigado |
| **T-007** | **Info Disclosure** | Fuga de PII del propietario en logs | UMA Engine / Logging | Logs no sanitizados, debug mode en prod | Alto | Media | **8.5** | Mitigado |
| **T-008** | **Info Disclosure** | Exposición de microchip completo en API pública | API Gateway / OMOTE | Falta de Publication Firewall | Medio | Alta | **8.0** | Mitigado |
| **T-009** | **Info Disclosure** | BOLA (Broken Object Level Authorization) - Acceso a datos de otro tenant | Persistence Manager / DB | Fallo en RLS o queries sin filtro de tenant | Crítico | Media | **9.5** | Mitigado |
| **T-010** | **DoS** | Flood de requests a POST /v1/equinos | API Gateway | Botnets, scripts automatizados | Alto | Alta | **9.0** | Mitigado |
| **T-011** | **DoS** | Exhaustion de KIZUSHI WORM storage | KIZUSHI Interface | Envío masivo de documentos grandes | Alto | Baja | **7.5** | Mitigado |
| **T-012** | **Elevation of Privilege** | Escalada de permisos via inyección de roles en JWT | SHUGO IAM | JWT mal firmado o validación débil | Crítico | Baja | **9.0** | Mitigado |
| **T-013** | **Elevation of Privilege** | Inyección SQL para bypass de RLS | Persistence Manager / DB | SQL Injection en queries dinámicos | Crítico | Media | **9.5** | Mitigado |
| **T-014** | **Elevation of Privilege** | Mass Assignment para modificar campos protegidos (ej: estado_vital) | API Gateway / UMA | Envío de campos no permitidos en el body | Alto | Media | **8.5** | Mitigado |
| **T-015** | **Tampering** | Alteración de ML Model para evadir detección de duplicados | Duplicate Detector / ML | Data poisoning, model evasion | Medio | Baja | **6.5** | Mitigado |
| **T-016** | **Info Disclosure** | Fuga de datos de cache Redis | Cache | Acceso no autorizado a instancia Redis | Alto | Baja | **8.0** | Mitigado |
| **T-017** | **Repudiation** | Negación de envío de notificación | NOTIFY Interface | Falta de acks o logs de entrega | Bajo | Media | **5.0** | Mitigado |
| **T-018** | **DoS** | Timeout de SENASA bloqueando el hilo principal | Uniqueness Checker | Slowloris, SENASA caído | Medio | Media | **7.0** | Mitigado |
| **T-019** | **Spoofing** | Registro de equino con DID falso | DID Generator | Generación de DIDs sin control de método | Alto | Baja | **7.5** | Mitigado |
| **T-020** | **Tampering** | Modificación de eventos en Kafka antes de sellado | Event Publisher / Kafka | Acceso no autorizado a topic de Kafka | Alto | Baja | **8.0** | Mitigado |
| **T-021** | **Info Disclosure** | Exposición de stack trace en errores de API | API Gateway | Configuración incorrecta de error handling | Medio | Alta | **7.5** | Mitigado |
| **T-022** | **Elevation of Privilege** | Acceso a funciones admin via manipulación de URL | API Gateway | IDOR (Insecure Direct Object References) | Alto | Media | **8.5** | Mitigado |
| **T-023** | **DoS** | Generación de DIDs hasta agotar entropía del sistema | DID Generator | Script de registro masivo | Medio | Baja | **6.0** | Mitigado |
| **T-024** | **Tampering** | Alteración de hashes SHA-512 en documentos | Persistence Manager / DB | Compromiso de la aplicación de hashing | Crítico | Muy Baja | **9.0** | Mitigado |

### 4.2. Diagrama de Flujo de Ataque (Attack Tree) - BOLA (T-009)

```plantuml
@startuml UC01_Attack_Tree_BOLA
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Attack Tree: BOLA (Broken Object Level Authorization) — UC01 (疾風)

rectangle "Objetivo: Acceder a datos de equino de otro tenant" as Goal

rectangle "Vector 1: Manipulación de ID en URL" as V1 {
    rectangle "Cambiar UUID en GET /v1/equinos/{id}" as V1_1
    rectangle "Usar ID secuencial si aplica" as V1_2
}

rectangle "Vector 2: Fallo en RLS de PostgreSQL" as V2 {
    rectangle "Bypass de current_setting('app.current_tenant_id')" as V2_1
    rectangle "Inyección SQL para desactivar RLS" as V2_2
}

rectangle "Vector 3: Manipulación de JWT claims" as V3 {
    rectangle "Modificar tenant_id en payload" as V3_1
    rectangle "Usar JWT de otro tenant (robado)" as V3_2
}

Goal --> V1
Goal --> V2
Goal --> V3

V1 --> V1_1
V1 --> V1_2
V2 --> V2_1
V2 --> V2_2
V3 --> V3_1
V3 --> V3_2

note right of V2_1
  **Mitigación:**
  Validación estricta en
  Application Layer +
  RLS en Database Layer
end note

@enduml
```

---

## 5. Análisis de Privacidad LINDDUN

### 5.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-001** | **Linkability** | Vinculación de microchip con datos de ubicación GPS del propietario | Microchip, CoordenadasGPS | Separación de datos, ZKP para verificación sin revelar ubicación. |
| **P-002** | **Identifiability** | Identificación del propietario a través del DID en perfiles públicos | DID del propietario | Publication Firewall, no exponer DID en APIs públicas. |
| **P-003** | **Detectability** | Detección de patrones de consulta de un usuario específico (ej: qué equinos busca) | Logs de acceso, Query params | Minimización de logs, anonimización de IPs, retención limitada. |
| **P-004** | **Disclosure** | Revelación accidental de datos de salud del equino en API de registro | Historia clínica (si se incluye) | Estricta separación de contextos (UMA vs VITA), validación de schema. |
| **P-005** | **Unawareness** | Registro de equino sin consentimiento explícito del propietario real | Consentimiento, PII del propietario | Flujo de consentimiento granular con ZKP proof, validación de propiedad. |
| **P-006** | **Non-compliance** | Retención de datos de un equino fallecido más allá del período legal | Datos del equino, documentos | Políticas de retención automatizadas, Legal Hold overrides. |

---

## 6. Matriz de Riesgos DREAD

### 6.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Descubrimiento) | **Score Promedio** | **Prioridad** |
|------------|----------|----------------------|--------------------|------------------------|--------------------|--------------------|---------------|
| **T-009 (BOLA)** | 10 | 8 | 7 | 10 | 9 | **8.8** | 🔴 Crítica |
| **T-013 (SQLi/RLS)** | 10 | 6 | 5 | 10 | 8 | **7.8** | 🔴 Crítica |
| **T-001 (JWT Spoofing)** | 10 | 7 | 6 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-010 (DoS API)** | 8 | 10 | 9 | 10 | 10 | **9.4** | 🔴 Crítica |
| **T-004 (Tamper KIZUSHI)** | 10 | 2 | 2 | 10 | 2 | **5.2** | 🟡 Media |
| **T-008 (Microchip Leak)** | 7 | 9 | 8 | 8 | 9 | **8.2** | 🔴 Crítica |
| **T-014 (Mass Assignment)** | 8 | 8 | 7 | 8 | 7 | **7.6** | 🟠 Alta |
| **T-018 (DoS SENASA)** | 6 | 9 | 8 | 10 | 8 | **8.2** | 🔴 Crítica |

### 6.2. Mapa de Calor de Riesgos

```plantuml
@startuml UC01_Risk_Heatmap
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Mapa de Calor de Riesgos (DREAD Score) — UC01 (疾風)

rectangle "🔴 Crítico (9.0 - 10.0)" as Critical {
    rectangle "T-010: DoS API (9.4)" as T10
    rectangle "T-009: BOLA (8.8)" as T9
    rectangle "T-001: JWT Spoofing (8.2)" as T1
    rectangle "T-008: Microchip Leak (8.2)" as T8
    rectangle "T-018: DoS SENASA (8.2)" as T18
}

rectangle "🟠 Alto (7.0 - 8.9)" as High {
    rectangle "T-013: SQLi/RLS (7.8)" as T13
    rectangle "T-014: Mass Assignment (7.6)" as T14
    rectangle "T-004: Tamper KIZUSHI (5.2)" as T4
}

rectangle "🟡 Medio (5.0 - 6.9)" as Medium {
    rectangle "T-015: ML Poisoning (6.5)" as T15
    rectangle "T-023: Entropy DoS (6.0)" as T23
}

rectangle "🟢 Bajo (1.0 - 4.9)" as Low {
    rectangle "T-017: Notification Repudiation (5.0)" as T17
}

@enduml
```

---

## 7. Controles de Seguridad y Mitigaciones

### 7.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **Red / Perímetro** | WAF (Web Application Firewall) | T-010 (DoS), T-003 (MitM) | AWS WAF / Cloudflare, reglas OWASP Core Rule Set. |
| **Red / Perímetro** | Rate Limiting | T-010 (DoS), T-023 (Entropy DoS) | Token bucket algorithm, 100 req/min por tenant. |
| **Aplicación (API)** | Validación estricta de Schema | T-014 (Mass Assignment), T-003 (Tampering) | JSON Schema validation, whitelist de campos. |
| **Aplicación (API)** | Input Sanitization | T-013 (SQLi), T-021 (Stack Trace) | Parameterized queries, error handling genérico. |
| **Aplicación (Auth)** | JWT Validation + mTLS | T-001 (Spoofing), T-012 (EoP) | SHUGO IAM introspection, short-lived tokens (15min). |
| **Aplicación (AuthZ)** | RBAC + ABAC + ReBAC | T-009 (BOLA), T-022 (IDOR) | OPA/Rego policies, tenant_id enforcement. |
| **Datos (DB)** | Row Level Security (RLS) | T-009 (BOLA), T-013 (SQLi) | PostgreSQL RLS policies, `current_setting('app.tenant_id')`. |
| **Datos (DB)** | Encryption at Rest (TDE) | T-007 (Info Disclosure), T-016 (Cache Leak) | AES-256-GCM para columnas PII, Redis Auth + TLS. |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-005, T-006 (Repudiation), T-004 (Tampering) | KIZUSHI WORM, LTV Archives (RFC 3126). |
| **Criptografía** | ZKP (zk-STARKs) | P-001 (Linkability), P-002 (Identifiability) | Verificación de consentimiento/identidad sin revelar datos. |
| **Integraciones** | Circuit Breakers + Timeouts | T-018 (DoS SENASA), T-002 (Spoofing) | Resilience4j, timeouts estrictos (2s), fallback local. |
| **Integraciones** | Mutual TLS (mTLS) | T-002 (Spoofing), T-003 (Tampering) | Certificados X.509 rotados automáticamente para SENASA/StudBook. |

### 7.2. Ejemplo de Implementación: Mitigación de BOLA (T-009)

**Nivel Aplicación (Node.js/TypeScript):**

```typescript
// middleware/tenant-isolation.middleware.ts
import { Request, Response, NextFunction } from 'express';

export function enforceTenantIsolation(req: Request, res: Response, next: NextFunction) {
  const userTenantId = req.user.tenant_id; // Extraído del JWT validado
  const requestedTenantId = req.body.tenant_id || req.query.tenant_id;

  // Prevenir manipulación de tenant_id en el request
  if (requestedTenantId && requestedTenantId !== userTenantId) {
    // Log de intento de ataque BOLA
    logger.warn('BOLA attempt detected', {
      userId: req.user.sub,
      userTenantId,
      requestedTenantId,
      ip: req.ip,
      path: req.path
    });
    
    return res.status(403).json({
      error: {
        code: 'TENANT_MISMATCH',
        message: 'No tienes acceso a recursos de este tenant.'
      }
    });
  }

  // Forzar tenant_id en el contexto de la base de datos (para RLS)
  req.dbContext = { tenant_id: userTenantId };
  next();
}
```

**Nivel Base de Datos (PostgreSQL RLS):**

```sql
-- Política RLS estricta para uma.equinos
CREATE POLICY equinos_tenant_isolation ON uma.equinos
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Aplicar política a todas las operaciones (SELECT, INSERT, UPDATE, DELETE)
ALTER TABLE uma.equinos FORCE ROW LEVEL SECURITY;
```

---

## 8. Estrategia de Pruebas de Penetración (Pentesting)

### 8.1. Enfoque de Testing

| Fase | Descripción | Herramientas | Frecuencia |
|------|-------------|--------------|------------|
| **SAST** | Análisis estático de código fuente | SonarQube, Semgrep, Checkmarx | Cada PR en CI/CD |
| **DAST** | Análisis dinámico de aplicación en staging | OWASP ZAP, Burp Suite | Cada deploy a staging |
| **SCA** | Análisis de composición de software (dependencias) | Snyk, Dependabot | Cada PR + semanal |
| **Pentesting Manual** | Pruebas de penetración manuales por expertos externos | Custom scripts, Burp Pro | Anual + post-cambios críticos |
| **Chaos Engineering** | Pruebas de resiliencia y seguridad | Gremlin, Chaos Monkey | Trimestral |

### 8.2. Casos de Prueba Específicos para UC01 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC01 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar `GET /v1/equinos/{id}` de otro tenant con JWT válido. | 403 Forbidden. |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para `POST /v1/equinos`. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `estado_vital: 'Fallecido'` en `POST /v1/equinos` (Mass Assignment). | 400 Bad Request (campo ignorado/rechazado). |
| **API4** | Unrestricted Resource Consumption | Enviar 10,000 requests/min a `POST /v1/equinos`. | 429 Too Many Requests. |
| **API5** | Broken Function Level Authorization | Intentar acceder a `DELETE /v1/equinos/{id}` con rol `veterinario` (solo `admin`). | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar registro de 1,000 equinos NN para agotar recursos. | Rate limiting + CAPTCHA + ML fraud detection. |
| **API7** | Server Side Request Forgery (SSRF) | Intentar que `SENASA verification` acceda a `http://169.254.169.254` (AWS metadata). | 400 Bad Request (URL validation). |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check expuesto públicamente con detalles internos. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada `v0` para registrar equino. | 410 Gone + Link a `v1`. |
| **API10** | Unsafe Consumption of APIs | SENASA API comprometida devuelve payload malicioso. | Validation + Sanitization antes de procesar. |

---

## 9. Seguridad en Integraciones Externas

### 9.1. Matriz de Seguridad de Integraciones

| Integración | Protocolo | Autenticación | Cifrado | Controles Adicionales |
|-------------|-----------|---------------|---------|-----------------------|
| **SHUGO IAM** | HTTPS / gRPC | OAuth 2.0 + mTLS | TLS 1.3 | Token introspection, short-lived JWTs. |
| **KIZUSHI** | gRPC | mTLS + API Key | TLS 1.3 + PQC | WORM storage, LTV archives, hash verification. |
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 | TLS 1.3 | Circuit breaker, timeout 2s, response validation. |
| **Stud Books** | HTTPS REST | API Key | TLS 1.3 | Circuit breaker, timeout 2s, caching (1h). |
| **ML Service** | gRPC Internal | mTLS | TLS 1.3 | Model signing, input validation, bias auditing. |
| **Kafka** | Kafka Protocol | SASL/SCRAM + mTLS | TLS 1.3 | Topic encryption, ACLs por consumer group. |
| **Redis** | Redis Protocol | AUTH + ACLs | TLS 1.3 (in transit) | No PII en cache, TTL estricto. |
| **S3 WORM** | HTTPS REST | IAM Roles + KMS | SSE-S3 / SSE-KMS | Object Lock (Compliance Mode), bucket policies. |

### 9.2. Manejo de Fallos de Integración (Resiliencia como Seguridad)

```typescript
// services/senasa.client.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class SenasaClient {
  private circuitBreaker: CircuitBreaker;
  
  constructor() {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 10000, // 10 segundos abierto
        threshold: 0.5, // 50% fallos
        samplingDuration: 5000 // 5 segundos de muestreo
      });
  }

  public async verifyMicrochip(microchip: string): Promise<Result<SenasaResponse, Error>> {
    try {
      // Timeout estricto de 2 segundos
      const response = await this.circuitBreaker.execute(() => 
        fetch(`${SENASA_BASE_URL}/v1/microchips/verificar`, {
          method: 'POST',
          signal: AbortSignal.timeout(2000),
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({ microchip })
        })
      );

      if (!response.ok) {
        return Result.fail(new SenasaApiError(response.status));
      }

      return Result.ok(await response.json());
    } catch (error) {
      // Fallback: Marcar como pendiente de verificación
      logger.warn('SENASA verification failed, flagging for later', { microchip, error });
      return Result.ok({ valido: true, verificado: false, pendiente: true });
    }
  }
}
```

---

## 10. Gestión de Incidentes y Respuesta

### 10.1. Playbook de Incidentes para UC01

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Fuga de PII de propietarios** | 🔴 Crítica | < 1 hora | 1. Revocar accesos comprometidos. 2. Activar Legal Hold. 3. Notificar a DPO y autoridades (GDPR 72h). | CISO + DPO |
| **Compromiso de claves PQC** | 🔴 Crítica | < 1 hora | 1. Rotar claves maestras en KMS. 2. Re-sellar eventos afectados. 3. Auditoría forense. | Crypto Lead + CISO |
| **Ataque DDoS a API de registro** | 🟠 Alta | < 15 min | 1. Activar WAF rules de mitigación. 2. Escalar rate limiting. 3. Habilitar CDN caching. | SRE Lead |
| **BOLA detectado en producción** | 🟠 Alta | < 4 horas | 1. Parchear vulnerabilidad de RLS. 2. Auditar logs de acceso. 3. Notificar a tenants afectados. | Security Engineer |
| **Fallo masivo de KIZUSHI** | 🟡 Media | < 8 horas | 1. Activar buffer local. 2. Switch a KIZUSHI secondary region. 3. Reprocesar cola de eventos. | SRE Lead |

### 10.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Failed Auth Attempts** | > 50 / min por IP | PagerDuty (P1) | Bloqueo de IP en WAF |
| **BOLA Attempts (403s)** | > 10 / min por usuario | Slack #security-alerts | Suspensión temporal de cuenta |
| **SQL Injection Patterns** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de request + log forense |
| **KIZUSHI Seal Failures** | > 5% de eventos | PagerDuty (P2) | Fallback a buffer local + alerta SRE |
| **PII in Logs** | > 0 (cualquier detección) | Slack #security-alerts | Rotación de credenciales de logging |
| **Unusual Data Export** | > 1000 registros / hora | PagerDuty (P2) | Bloqueo de export + revisión manual |

---

## 11. ADRs de Seguridad

### 11.1. ADR-SEC-001: Zero Trust Architecture para Microservicios Internos

- **Estado**: ✅ Accepted
- **Contexto:** La red interna no debe ser considerada segura por defecto. Un compromiso de un servicio no debe permitir movimiento lateral.
- **Decisión:** Implementar mTLS (Mutual TLS) y Service Mesh (Istio/Linkerd) para todas las comunicaciones internas entre UMA, SHUGO, KIZUSHI, etc.
- **Consecuencias:**
  - ✅ Prevención de movimiento lateral (Lateral Movement).
  - ✅ Autenticación fuerte entre servicios.
  - ✅ Cifrado de datos en tránsito interno.
  - ⚠️ Overhead de performance por handshake TLS (mitigado con session resumption).
  - ⚠️ Complejidad de gestión de certificados (automatizado con cert-manager).
  - ⚠️ Requiere cultura DevSecOps madura.

### 11.2. ADR-SEC-002: Firmas PQC para No-Repudiation y Audit Trail

- **Estado**: ✅ Accepted
- **Contexto:** Las firmas digitales clásicas (RSA, ECDSA) serán vulnerables a computadoras cuánticas en el futuro, comprometiendo la validez legal a 20 años.
- **Decisión:** Usar firmas híbridas (Ed25519 + ML-DSA-65) para todos los eventos críticos y documentos legales en UC01.
- **Consecuencias:**
  - ✅ Validez legal a largo plazo (Post-Quantum safe).
  - ✅ No-repudiation fuerte para transferencias y registros.
  - ✅ Compliance con NIST PQC standards.
  - ⚠️ Tamaño de firma mayor (~2.4KB vs ~64B).
  - ⚠️ Latencia adicional en sellado (~100ms).
  - ⚠️ Requiere librerías criptográficas especializadas (liboqs).

### 11.3. ADR-SEC-003: Row Level Security (RLS) en lugar de Application-Level Isolation

- **Estado**: ✅ Accepted
- **Contexto:** Confiar únicamente en la aplicación para filtrar datos por tenant es riesgoso (bugs, BOLA).
- **Decisión:** Implementar RLS nativo de PostgreSQL como última línea de defensa para multi-tenancy.
- **Consecuencias:**
  - ✅ Defensa en profundidad (Defense in Depth).
  - ✅ Prevención de fugas de datos incluso si la app tiene bugs.
  - ✅ Compliance estricto con GDPR Art. 25 (Data Protection by Design).
  - ⚠️ Complejidad de debugging de queries.
  - ⚠️ Overhead de performance (~5-10% en queries complejas).
  - ⚠️ Requiere `SET LOCAL app.current_tenant_id` en cada transacción.

### 11.4. ADR-SEC-004: ZKP para Privacy-Preserving Verification

- **Estado**: ✅ Accepted
- **Contexto:** Verificar la identidad o el consentimiento de un usuario a menudo requiere exponer datos sensibles (PII).
- **Decisión:** Usar Zero-Knowledge Proofs (zk-STARKs) para verificar afirmaciones (ej: "Soy el propietario", "Tengo consentimiento") sin revelar los datos subyacentes.
- **Consecuencias:**
  - ✅ Privacidad máxima (Data Minimization).
  - ✅ Prevención de Linkability e Identifiability (LINDDUN).
  - ✅ Compliance con GDPR Art. 25 (Privacy by Design).
  - ⚠️ Overhead computacional alto para generar proofs (~2-5s en cliente).
  - ⚠️ Complejidad de implementación de circuitos ZKP.
  - ⚠️ Requiere educación de usuarios y stakeholders.

### 11.5. ADR-SEC-005: WORM Storage con Compliance Mode para Audit Trails

- **Estado**: ✅ Accepted
- **Contexto:** Los logs de auditoría y eventos de dominio deben ser inmutables para tener validez legal y prevenir tampering por administradores maliciosos.
- **Decisión:** Almacenar todos los audit trails en S3 con Object Lock en modo Compliance y retención legal.
- **Consecuencias:**
  - ✅ Inmutabilidad garantizada a nivel de storage (ni root user puede borrar).
  - ✅ Compliance con SEC Rule 17a-4, GDPR Art. 30, ISO 27001 A.12.4.
  - ✅ Validez legal en juicios o auditorías.
  - ⚠️ Costo de storage más alto que S3 estándar.
  - ⚠️ Imposibilidad de corregir errores de logging (solo se pueden agregar enmiendas).
  - ⚠️ Requiere proceso formal de Legal Hold para retenciones > 1 año.

---

## 12. Riesgos Residuales Específicos

### 12.1. Registro de Riesgos Residuales

| ID | Riesgo Residual | Descripción | Probabilidad | Impacto | Score | Plan de Contingencia | Owner |
|----|-----------------|-------------|--------------|---------|-------|----------------------|-------|
| **RR-001** | **Quantum Decryption Future** | Una computadora cuántica suficientemente potente rompe ML-DSA-65 antes de la migración a algoritmos post-cuánticos de siguiente generación. | Baja | Crítico | **8.0** | Agile Crypto Framework: Capacidad de rotar algoritmos en 30 días. Monitoreo de avances en NIST PQC. | CISO |
| **RR-002** | **Insider Threat (Admin DB)** | Un DBA con acceso privilegiado a PostgreSQL intenta extraer datos PII a pesar de RLS y encriptación. | Media | Alto | **7.5** | Just-in-Time (JIT) access para DBAs, session recording, split-knowledge para claves de encriptación (KMS + HSM). | CISO + DPO |
| **RR-003** | **Supply Chain Attack en Dependencias** | Una librería de código abierto (ej: liboqs, kafka-client) es comprometida con malware. | Media | Crítico | **8.5** | SBOM (Software Bill of Materials) obligatorio, SCA scanning en CI/CD, vendor risk assessment, pinning de versiones. | Security Engineer |
| **RR-004** | **Side-Channel Attack en PQC** | Ataque de canal lateral (timing, power analysis) extrae claves PQC del HSM/TEE. | Muy Baja | Crítico | **6.0** | Uso de HSMs certificados FIPS 140-2 Level 3, constant-time implementations, physical security controls. | Crypto Lead |
| **RR-005** | **Social Engineering a Coordinadores** | Atacante convence a un coordinador de santuario para compartir sus credenciales o aprobar un registro fraudulento. | Alta | Medio | **7.0** | MFA obligatorio (hardware tokens como YubiKey), security awareness training, anomaly detection en comportamiento de usuario. | CISO + HR |

---

## 13. Referencias Cruzadas

### 13.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | Requisitos de seguridad (RS-UMA-01-XXX) |
| `06_API_Contract_OpenAPI.md` | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` | RLS, Encryption at Rest, Data Masking |

### 13.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, ZKP, LTV |
| `10_AI_Ethics_Standards.md` | Seguridad de modelos ML (T-015) |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Disaster_Recovery_Plan.md` | Continuidad de negocio post-incidente |
| `Crisis_Management_Protocol.md` | Respuesta a incidentes críticos |

### 13.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **STRIDE** | Microsoft | https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats | Análisis de amenazas |
| **LINDDUN** | KU Leuven | https://linddun.org/ | Análisis de privacidad |
| **DREAD** | Microsoft | https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc163292(v=msdn.10) | Priorización de riesgos |
| **OWASP Top 10** | OWASP | https://owasp.org/www-project-top-ten/ | Vulnerabilidades web |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **NIST SP 800-30** | NIST | https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final | Risk Assessment |
| **ISO 27005** | ISO | https://www.iso.org/standard/75281.html | Information Security Risk Management |
| **NIST PQC** | NIST | https://csrc.nist.gov/projects/post-quantum-cryptography | Criptografía post-cuántica |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Controles de seguridad |

### 13.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Threat Modeling** | Microsoft Threat Modeling Tool, OWASP Threat Dragon | Diagramas de amenazas |
| **SAST** | SonarQube, Semgrep, Checkmarx | Análisis de código estático |
| **DAST** | OWASP ZAP, Burp Suite | Análisis dinámico |
| **SCA** | Snyk, Dependabot, WhiteSource | Vulnerabilidades en dependencias |
| **Secrets Management** | HashiCorp Vault, AWS Secrets Manager | Gestión de claves y secretos |
| **WAF** | AWS WAF, Cloudflare | Protección perimetral |
| **SIEM** | Datadog Security, Splunk, ELK | Monitoreo y alertas de seguridad |
| **Penetration Testing** | Custom scripts, Burp Pro, Metasploit | Pruebas manuales |

---

## 14. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (24 amenazas), LINDDUN (6 amenazas), DREAD (scoring), controles de mitigación, estrategia de pentesting (OWASP API Top 10), seguridad en integraciones, gestión de incidentes, 5 ADRs de seguridad y 5 riesgos residuales |

---

## 15. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo D:** DREAD Scoring Matrix
- **Anexo E:** OWASP API Security Checklist for UC01
- **Anexo F:** Incident Response Playbook (PDF)
- **Anexo G:** RLS Policies SQL Script
- **Anexo H:** WAF Rules Configuration (YAML)
- **Anexo I:** Penetration Test Report Template
- **Anexo J:** STRIDE Methodology Guide (Microsoft)
- **Anexo K:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo L:** OWASP API Security Top 10 Documentation
- **Anexo M:** NIST SP 800-30 Risk Assessment Guide
- **Anexo N:** ISO 27005 Information Security Risk Management

---

<div align="center">
<i>馬 — "Caballo" — Seguridad y privacidad como pilares innegociables en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-01. Acceso obligatorio para CISO, Security Architects, Penetration Testers y DPOs.</i>
</div>