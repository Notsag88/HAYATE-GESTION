# Security Threat Model — Modelo de Amenazas de Seguridad HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** C_Seguridad_Datos  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Amenazas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISOs, equipos de Red Team, auditores de seguridad y reguladores  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología de Análisis](#2-metodología-de-análisis)
- [3. Arquitectura de Confianza (Trust Boundaries)](#3-arquitectura-de-confianza-trust-boundaries)
- [4. Catálogo de Amenazas por Motor](#4-catálogo-de-amenazas-por-motor)
- [5. Análisis de Riesgos (Probabilidad × Impacto)](#5-análisis-de-riesgos-probabilidad--impacto)
- [6. Controles y Mitigaciones](#6-controles-y-mitigaciones)
- [7. Plan de Respuesta a Incidentes](#7-plan-de-respuesta-a-incidentes)
- [8. ADRs de Seguridad](#8-adrs-de-seguridad)
- [9. Referencias Cruzadas](#9-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Modelo de Amenazas de Seguridad** identifica, analiza y prioriza todas las amenazas potenciales contra el sistema HAYATE, considerando su arquitectura distribuida, las tecnologías de vanguardia utilizadas (PQC, ZKP, CRDTs, Edge AI, Digital Twin, Smart Contracts) y los marcos regulatorios aplicables (GDPR, AI Act, ISO 27001, SOC 2, NIST PQC).

### 1.2. Propósito del Documento

1. **Identificar amenazas**: Catálogo exhaustivo de vectores de ataque contra cada componente.
2. **Evaluar riesgos**: Análisis cuantitativo de probabilidad × impacto.
3. **Definir controles**: Mitigaciones técnicas y organizativas.
4. **Cumplir compliance**: Alinear con ISO 27001, SOC 2, GDPR, AI Act, NIST PQC.
5. **Guiar el diseño**: Principios de security-by-design y privacy-by-design.
6. **Preparar respuesta**: Plan de incidentes y recuperación.

### 1.3. Principios del Modelo

1. **Defense in Depth**: Múltiples capas de seguridad, ninguna única punto de fallo.
2. **Zero Trust Architecture**: Nunca confiar, siempre verificar.
3. **Privacy by Design**: Privacidad integrada desde el inicio, no como parche.
4. **Security by Default**: Configuraciones seguras por defecto.
5. **Least Privilege**: Mínimo privilegio necesario para cada operación.
6. **Fail Secure**: Ante fallos, el sistema debe fallar de forma segura.
7. **Continuous Monitoring**: Detección y respuesta en tiempo real.
8. **Resilience by Design**: Capacidad de recuperación ante ataques exitosos.

---

## 2. Metodología de Análisis

### 2.1. Marcos Metodológicos Utilizados

| Marco | Autor/Organización | Aplicación en HAYATE |
|-------|-------------------|---------------------|
| **STRIDE** | Microsoft | Modelado de amenazas por categoría (Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege) |
| **LINDDUN** | KU Leuven | Amenazas a la privacidad (Linkability, Identifiability, Non-repudiation, Detectability, Disclosure, Unawareness, Non-compliance) |
| **PASTA** | RiskCentric | Análisis de riesgos orientado a amenazas (7 etapas) |
| **DREAD** | Microsoft | Clasificación de riesgos (Damage, Reproducibility, Exploitability, Affected users, Discoverability) |
| **MITRE ATT&CK** | MITRE | Tácticas y técnicas de adversarios reales |
| **NIST SP 800-30** | NIST | Guía de evaluación de riesgos |
| **ISO 27005** | ISO | Gestión de riesgos de seguridad de la información |

### 2.2. Proceso de Análisis

```plantuml
@startuml Threat_Modeling_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Proceso de Modelado de Amenazas — HAYATE (疾風)

start

:1. Definir arquitectura\ndel sistema;

:2. Identificar trust\nboundaries;

:3. Descomponer\naplicación;

:4. Identificar amenazas\n(STRIDE + LINDDUN);

:5. Documentar amenazas\n(catálogo);

:6. Clasificar riesgos\n(DREAD scoring);

:7. Definir controles\ny mitigaciones;

:8. Validar controles\n(pen testing);

:9. Monitorear y\nactualizar continuamente;

stop

@enduml
```

### 2.3. Criterios de Clasificación de Riesgos (DREAD)

| Criterio | Escala | Descripción |
|----------|--------|-------------|
| **Damage Potential** | 1-10 | Daño potencial si la amenaza se materializa |
| **Reproducibility** | 1-10 | Facilidad de reproducir el ataque |
| **Exploitability** | 1-10 | Facilidad de explotar la vulnerabilidad |
| **Affected Users** | 1-10 | Número de usuarios afectados |
| **Discoverability** | 1-10 | Facilidad de descubrir la vulnerabilidad |

**Score total**: Promedio de los 5 criterios (1-10)
- **Crítico**: 8.0 - 10.0
- **Alto**: 6.0 - 7.9
- **Medio**: 4.0 - 5.9
- **Bajo**: 1.0 - 3.9

---

## 3. Arquitectura de Confianza (Trust Boundaries)

### 3.1. Diagrama de Trust Boundaries

```plantuml
@startuml Trust_Boundaries
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Trust Boundaries — Arquitectura de Confianza HAYATE (疾風)

cloud "Internet (Untrusted)" as Internet {
    actor "Usuario Externo" as UserExt
    actor "Atacante" as Attacker
}

frame "Perímetro (WAF + API Gateway)" as Perimeter {
    rectangle "API Gateway\n(Kong + WAF)" as APIGW
}

cloud "Red Interna (Semi-Trusted)" as Internal {
    package "HAYATE Motores" {
        rectangle "UMA" as UMA
        rectangle "VITA" as VITA
        rectangle "RESCUE" as RESCUE
        rectangle "KIZUSHI" as KIZUSHI
        rectangle "HITO" as HITO
        rectangle "KIDŌ" as KIDO
    }
    
    package "SHUGO IAM" {
        rectangle "KAGI" as KAGI
        rectangle "TORII" as TORII
        rectangle "KIZUNA" as KIZUNA_S
    }
    
    package "AI Platform" {
        rectangle "ML Models" as ML
        rectangle "Federated Learning" as FL
    }
}

database "Data Layer (Highly Trusted)" as DataLayer {
    rectangle "PostgreSQL\n(Event Store + WORM)" as DB
    rectangle "Redis\n(Cache)" as Cache
    rectangle "S3\n(File Storage)" as S3
    rectangle "Neo4j\n(Graph DB)" as GraphDB
}

cloud "Dispositivos Edge (Untrusted)" as Edge {
    rectangle "Mobile App\n(SQLCipher + TEE)" as Mobile
    rectangle "IoT Sensors" as IoT
    rectangle "Wearables" as Wearables
}

Attacker --> APIGW : "Ataques externos"
Internet --> Perimeter : "Tráfico filtrado"
Perimeter --> Internal : "Tráfico autenticado"
Internal --> DataLayer : "Queries cifradas"
Internal --> Edge : "Comandos + modelos"
Edge --> Internal : "Datos sincronizados"

note right of Perimeter
  Primera línea de defensa
  WAF, rate limiting,
  DDoS protection
end note

note right of DataLayer
  Última línea de defensa
  Cifrado en reposo
  WORM para audit logs
end note

note right of Edge
  Zona de mayor riesgo
  Dispositivos físicos
  pueden ser comprometidos
end note

@enduml
```

### 3.2. Trust Boundaries Identificadas

| Boundary | De | A | Controles |
|----------|----|---|-----------|
| **Internet → Perímetro** | Externo no confiable | API Gateway | WAF, DDoS protection, rate limiting, TLS 1.3 |
| **Perímetro → Red Interna** | API Gateway | Motores HAYATE | OAuth 2.0, JWT validation, mTLS |
| **Red Interna → Data Layer** | Motores | Bases de datos | Cifrado en tránsito, least privilege, audit logs |
| **Red Interna → Dispositivos Edge** | Motores | Mobile/IoT | Device certificates, OTA updates, remote wipe |
| **Dispositivos Edge → Red Interna** | Mobile/IoT | Motores | Mutual TLS, device attestation, data validation |
| **Entre Motores** | Motor A | Motor B | mTLS, service mesh (Istio), zero trust |
| **HAYATE → SHUGO IAM** | HAYATE | SHUGO | OIDC, OAuth 2.0, mTLS, PQC signatures |
| **HAYATE → Externos** | HAYATE | SENASA, FEI, etc. | API keys, OAuth 2.0, circuit breakers |

---

## 4. Catálogo de Amenazas por Motor

### 4.1. Amenazas Transversales (Todos los Motores)

| ID | Amenaza | Categoría STRIDE | DREAD Score | Motor Afectado |
|----|---------|------------------|-------------|----------------|
| **T-001** | **Ataque cuántico a firmas digitales clásicas** (Shor's algorithm rompe Ed25519/RSA) | Tampering, Repudiation | 9.0 | Todos |
| **T-002** | **Compromiso de claves criptográficas** (robo de private keys) | Information Disclosure, Tampering | 9.5 | Todos |
| **T-003** | **Ataque de supply chain** (dependencias comprometidas) | Tampering, Elevation of Privilege | 8.5 | Todos |
| **T-004** | **Insider threat** (empleados maliciosos) | Information Disclosure, Tampering | 8.0 | Todos |
| **T-005** | **Ataque de denegación de servicio** (DDoS) | Denial of Service | 7.5 | Todos |
| **T-006** | **Man-in-the-middle** (interceptación de comunicaciones) | Information Disclosure, Tampering | 8.0 | Todos |
| **T-007** | **Ataque de replay** (reutilización de tokens/requests) | Spoofing, Tampering | 7.0 | Todos |
| **T-008** | **Exfiltración de datos** (data breach) | Information Disclosure | 9.0 | Todos |

### 4.2. Amenazas Específicas por Motor

#### UMA (Identidad Equina)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **UMA-001** | **Fraude de identidad equina** (suplantación de microchip) | Spoofing | 8.5 | DIDs + VCs + DNA verification |
| **UMA-002** | **Duplicación de registros** (mismo equino, múltiples IDs) | Tampering | 7.0 | Deduplication ML + blockchain-like audit |
| **UMA-003** | **Modificación no autorizada de genealogía** | Tampering | 8.0 | PQC signatures + WORM storage |
| **UMA-004** | **Robo de identidad digital** (DID compromise) | Spoofing | 9.0 | TEE/Secure Enclave + MFA |

#### VITA (Veterinaria)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **VIT-001** | **Falsificación de certificados sanitarios** | Tampering, Repudiation | 9.5 | PQC + LTV + WORM |
| **VIT-002** | **Manipulación de historial clínico** | Tampering | 9.0 | Event sourcing + hash chaining |
| **VIT-003** | **Acceso no autorizado a datos clínicos sensibles** | Information Disclosure | 8.5 | Confidential Computing + ZKP |
| **VIT-004** | **Desvío de sustancias controladas** | Tampering, Fraud | 9.0 | Double signature + blockchain audit |
| **VIT-005** | **Model poisoning en IA de diagnóstico** | Tampering | 8.0 | Federated Learning + model validation |

#### RESCUE (Rescate)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **RES-001** | **Falsificación de evidencia de rescate** | Tampering, Repudiation | 9.0 | PQC signatures + EXIF validation |
| **RES-002** | **Exposición de ubicación de equinos rescatados** | Information Disclosure | 9.5 | Publication Firewall + ZKP |
| **RES-003** | **Identificación de denunciantes** | Information Disclosure | 10.0 | ZKP (zk-STARKs) + Confidential Computing |
| **RES-004** | **Compromiso de dispositivo en campo** | Spoofing, Tampering | 8.5 | TEE + remote wipe + offline-first |
| **RES-005** | **Ataque a cadena de custodia** | Tampering | 9.0 | Hash chaining + PQC + WORM |

#### KIZUSHI (Trazabilidad)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **KIZ-001** | **Corrupción de hash chain** | Tampering | 10.0 | WORM + multi-signature + LTV |
| **KIZ-002** | **Ataque de reorganización de eventos** | Tampering | 9.5 | Vector clocks + CRDTs |
| **KIZ-003** | **Eliminación de audit logs** | Repudiation | 9.0 | WORM storage + distributed replicas |
| **KIZ-004** | **Falsificación de firmas PQC** | Spoofing, Tampering | 9.5 | Multi-algorithm signatures + HSM |

#### HITO (Actores Humanos)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **HIT-001** | **Suplantación de identidad de actor** | Spoofing | 9.0 | MFA + biometrics + device attestation |
| **HIT-002** | **Escalada de privilegios** | Elevation of Privilege | 9.0 | RBAC + ReBAC + ABAC + SoD |
| **HIT-003** | **Fuga de consentimientos** | Information Disclosure | 8.5 | ZKP + encryption at rest |
| **HIT-004** | **Abuso de break-glass access** | Elevation of Privilege | 8.0 | Mandatory review + audit trail |
| **HIT-005** | **Ataque a kill switch** (offboarding bypass) | Elevation of Privilege | 9.5 | Multi-sig + distributed revocation |

#### HOUSHI (Legal)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **HOU-001** | **Manipulación de expedientes judiciales** | Tampering | 10.0 | PQC + LTV + WORM + Legal Hold |
| **HOU-002** | **Exposición de identidad de denunciante** | Information Disclosure | 10.0 | ZKP + Confidential Computing |
| **HOU-003** | **Falsificación de sentencias** | Tampering, Repudiation | 10.0 | Multi-party signatures + LTV |
| **HOU-004** | **Ataque a registro de inhabilitados** | Tampering | 9.0 | Distributed ledger + PQC |

#### MATCH (Adopción)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **MAT-001** | **Fraude en adopción** (adoptante inhabilitado) | Fraud, Spoofing | 9.0 | KYC/KYB + ZKP + HITO integration |
| **MAT-002** | **Scraping de perfiles de equinos** | Information Disclosure | 7.5 | Anti-scraping + rate limiting + honeypots |
| **MAT-003** | **Manipulación de algoritmo de matching** | Tampering | 8.0 | Model validation + explainability |
| **MAT-004** | **Ataque a Smart Contracts de adopción** | Tampering, Fraud | 9.0 | Formal verification + audit |

#### OMOTE (Portal Público)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **OMO-001** | **Fraude en donaciones** (lavado de dinero) | Fraud | 8.5 | AML/KYB + transaction monitoring |
| **OMO-002** | **Ataque a pasarelas de pago** | Fraud, Information Disclosure | 9.0 | PCI-DSS + tokenization + idempotency |
| **OMO-003** | **Exposición de datos de donantes** | Information Disclosure | 8.5 | ZKP + encryption + minimal disclosure |
| **OMO-004** | **Ataque de pico viral** (DDoS orgánico) | Denial of Service | 7.0 | CDN + graceful degradation + auto-scaling |

#### KIDŌ (Offline-First)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **KID-001** | **Robo de dispositivo con datos locales** | Information Disclosure | 9.0 | SQLCipher + TEE + remote wipe |
| **KID-002** | **Ataque a CRDTs** (poisoning de estado) | Tampering | 8.5 | Signature validation + conflict resolution |
| **KID-003** | **Model poisoning en Edge AI** | Tampering | 8.0 | Model signing + integrity checks |
| **KID-004** | **Ataque a sincronización** (MITM en sync) | Tampering, Information Disclosure | 8.5 | mTLS + PQC signatures |
| **KID-005** | **Compromiso de TEE/Secure Enclave** | Information Disclosure | 9.5 | Hardware attestation + fallback encryption |

#### TSUNAGU (Integraciones)

| ID | Amenaza | Categoría | DREAD | Mitigación |
|----|---------|-----------|-------|------------|
| **TSU-001** | **Compromiso de API de terceros** | Information Disclosure, Tampering | 8.5 | Circuit breakers + input validation |
| **TSU-002** | **Ataque a webhooks** (spoofing) | Spoofing, Tampering | 8.0 | PQC signatures + timestamp validation |
| **TSU-003** | **Exposición de credenciales de integración** | Information Disclosure | 9.0 | Secrets management + rotation |
| **TSU-004** | **Ataque a IoT devices** | Spoofing, Tampering | 8.5 | Device certificates + firmware signing |

### 4.3. Amenazas Emergentes (Tecnologías de Vanguardia)

| ID | Amenaza | Tecnología Afectada | DREAD | Mitigación |
|----|---------|---------------------|-------|------------|
| **EM-001** | **Ataque a algoritmos PQC** (nueva vulnerabilidad matemática) | PQC (ML-DSA, ML-KEM) | 9.5 | Crypto agility + hybrid signatures + monitoring |
| **EM-002** | **Ataque a ZKP** (proof forgery) | zk-STARKs | 9.0 | Multi-proof verification + formal methods |
| **EM-003** | **Ataque adversarial a modelos de IA** | ML/Edge AI | 8.0 | Adversarial training + input validation |
| **EM-004** | **Ataque a Federated Learning** (model poisoning) | Federated Learning | 8.5 | Gradient validation + Byzantine fault tolerance |
| **EM-005** | **Ataque a Smart Contracts** (reentrancy, overflow) | Blockchain/Polygon | 9.0 | Formal verification + audits + bug bounties |
| **EM-006** | **Ataque a Digital Twin** (data poisoning) | Digital Twin | 8.0 | Data validation + anomaly detection |
| **EM-007** | **Ataque cuántico a TLS** (harvest now, decrypt later) | TLS 1.3 | 9.0 | Hybrid KEM (X25519 + ML-KEM) |

---

## 5. Análisis de Riesgos (Probabilidad × Impacto)

### 5.1. Matriz de Riesgos

```plantuml
@startuml Risk_Matrix
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Matriz de Riesgos — Probabilidad × Impacto

' Ejes (representados como etiquetas válidas en PlantUML)
rectangle "▲\nProbabilidad\n(Alta ↑ / Baja ↓)" as EjeY #F5F5F5
rectangle "Impacto (Bajo ← / Alto →) ▶" as EjeX #F5F5F5

' Cuadrantes y amenazas por nivel de riesgo
rectangle "RIESGO MEDIO\n(Mitigar — Alta Prob. / Bajo Impacto)" as Medium #FFF9C4 {
    circle "T-005: DDoS" as DDoS #FFB300
    circle "MAT-002: Scraping" as Scrap #FFB300
    circle "OMO-004: Pico Viral" as Viral #FFB300
    circle "TSU-003: Credenciales" as Cred #FFB300
}

rectangle "RIESGO CRÍTICO\n(Acción inmediata — Alta Prob. / Alto Impacto)" as Critical #FFCDD2 {
    circle "T-003: Supply Chain" as SC #D32F2F
    circle "RES-003: Identificación Denunciante" as Den #D32F2F
    circle "HOU-002: Exposición Denunciante" as Den2 #D32F2F
    circle "VIT-004: Desvío Sustancias" as Sust #D32F2F
    circle "KID-001: Robo Dispositivo" as Robo #D32F2F
}

rectangle "RIESGO BAJO\n(Monitorear — Baja Prob. / Bajo Impacto)" as Low #C8E6C9 {
    circle "T-007: Replay Attack" as Replay #66BB6A
    circle "UMA-002: Duplicación" as Dup #66BB6A
}

rectangle "RIESGO ALTO\n(Mitigar urgentemente — Baja Prob. / Alto Impacto)" as High #FFE0B2 {
    circle "T-001: Ataque Cuántico" as Quant #F57C00
    circle "T-008: Exfiltración Datos" as Exfil #F57C00
    circle "VIT-003: Acceso Clínico" as Clin #F57C00
    circle "HIT-002: Escalada Privilegios" as Esc #F57C00
    circle "EM-001: Ataque PQC" as PQC #F57C00
}

' Disposición en matriz 2x2
Medium -[hidden]right-> Critical
Low -[hidden]right-> High
Medium -[hidden]down-> Low
Critical -[hidden]down-> High

EjeY -[hidden]right-> Medium
Low -[hidden]down-> EjeX

@enduml
```

### 5.2. Top 10 Riesgos Críticos

| Rank | ID | Amenaza | DREAD | Probabilidad | Impacto | Riesgo Total | Prioridad |
|------|----|---------|-------|--------------|---------|--------------|-----------|
| 1 | **HOU-002** | Exposición de identidad de denunciante | 10.0 | Media | Crítico | **Crítico** | 🔴 P0 |
| 2 | **RES-003** | Identificación de denunciantes | 10.0 | Media | Crítico | **Crítico** | 🔴 P0 |
| 3 | **HOU-001** | Manipulación de expedientes judiciales | 10.0 | Baja | Crítico | **Alto** | 🔴 P1 |
| 4 | **VIT-004** | Desvío de sustancias controladas | 9.0 | Media | Crítico | **Crítico** | 🔴 P0 |
| 5 | **T-002** | Compromiso de claves criptográficas | 9.5 | Baja | Crítico | **Alto** | 🔴 P1 |
| 6 | **KID-001** | Robo de dispositivo con datos locales | 9.0 | Media | Alto | **Alto** | 🔴 P1 |
| 7 | **T-008** | Exfiltración de datos (data breach) | 9.0 | Media | Crítico | **Crítico** | 🔴 P0 |
| 8 | **HIT-005** | Ataque a kill switch (offboarding bypass) | 9.5 | Baja | Crítico | **Alto** | 🔴 P1 |
| 9 | **VIT-001** | Falsificación de certificados sanitarios | 9.5 | Baja | Crítico | **Alto** | 🔴 P1 |
| 10 | **EM-001** | Ataque a algoritmos PQC | 9.5 | Muy Baja | Crítico | **Medio-Alto** | 🟡 P2 |

---

## 6. Controles y Mitigaciones

### 6.1. Controles Técnicos

| Control | Descripción | Amenazas Mitigadas | Implementación |
|---------|-------------|-------------------|----------------|
| **Cifrado PQC híbrido** | Firmas Ed25519 + ML-DSA para resistencia cuántica | T-001, EM-001, EM-007 | Todos los motores |
| **WORM Storage** | Almacenamiento inmutable para audit logs | KIZ-003, HOU-001 | KIZUSHI, HOUSHI |
| **Confidential Computing** | Enclaves seguros (AWS Nitro, Intel TDX) | VIT-003, RES-003, HOU-002 | VITA, RESCUE, HOUSHI |
| **Zero-Knowledge Proofs** | zk-STARKs para privacidad sin revelar datos | RES-003, HOU-002, HIT-003 | RESCUE, HOUSHI, HITO |
| **TEE/Secure Enclave** | Almacenamiento seguro de claves en dispositivo | KID-001, UMA-004 | KIDŌ, Mobile App |
| **Remote Wipe** | Borrado remoto de dispositivos comprometidos | KID-001, RES-004 | KIDŌ, HITO |
| **Multi-Factor Authentication** | MFA + biometría + hardware tokens | HIT-001, T-004 | SHUGO KAGI |
| **Circuit Breakers** | Aislamiento de fallos en integraciones | TSU-001, T-005 | TSUNAGU |
| **Input Validation** | Validación estricta de todos los inputs | T-003, MAT-003 | Todos los motores |
| **Rate Limiting** | Control de volumen de requests | OMO-004, MAT-002, T-005 | API Gateway |
| **Model Signing** | Firmas criptográficas de modelos ML | VIT-005, KID-003 | AI Platform, KIDŌ |
| **Formal Verification** | Verificación formal de Smart Contracts | MAT-004, EM-005 | MATCH, TSUNAGU |
| **Hash Chaining** | Cadenas de hash SHA-512 para inmutabilidad | KIZ-001, KIZ-002 | KIZUSHI |
| **Distributed Replicas** | Réplicas distribuidas de datos críticos | KIZ-003, T-008 | KIZUSHI, todos |
| **Adversarial Training** | Entrenamiento robusto contra ataques adversariales | EM-003 | AI Platform |
| **Byzantine Fault Tolerance** | Tolerancia a fallos bizantinos en Federated Learning | EM-004 | AI Platform |

### 6.2. Controles Organizativos

| Control | Descripción | Amenazas Mitigadas | Implementación |
|---------|-------------|-------------------|----------------|
| **Security Training** | Capacitación continua en seguridad | T-004, HIT-001 | Todos los empleados |
| **Background Checks** | Verificación de antecedentes para roles sensibles | T-004, HIT-001 | HITO, HOUSHI |
| **Segregation of Duties** | Separación de funciones críticas | HIT-002, VIT-004 | Todos los motores |
| **Access Reviews** | Revisión periódica de accesos | HIT-002, T-004 | HITO, KIZUNA |
| **Incident Response Plan** | Plan de respuesta a incidentes documentado | Todos | Equipo de seguridad |
| **Penetration Testing** | Tests de penetración anuales por terceros | Todos | Equipo de seguridad |
| **Bug Bounty Program** | Programa de recompensas por vulnerabilidades | Todos | Equipo de seguridad |
| **Security Audits** | Auditorías de seguridad trimestrales | Todos | Auditores externos |
| **Compliance Monitoring** | Monitoreo continuo de compliance | Todos | Equipo de compliance |
| **Change Management** | Gestión de cambios con aprobación de seguridad | T-003 | Todos los motores |

### 6.3. Controles de Privacidad

| Control | Descripción | Amenazas Mitigadas | Implementación |
|---------|-------------|-------------------|----------------|
| **Data Minimization** | Solo recopilar datos necesarios | T-008, RES-002 | Todos los motores |
| **Purpose Limitation** | Usar datos solo para fines declarados | T-008, OMO-003 | HITO, OMOTE |
| **Consent Management** | Gestión granular de consentimientos | HIT-003, RES-003 | HITO |
| **Right to be Forgotten** | Capacidad de eliminar datos personales | T-008, HIT-003 | HITO, KIZUSHI |
| **Data Portability** | Exportación de datos en formatos estándar | T-008 | HITO, UMA |
| **Privacy Impact Assessments** | Evaluaciones de impacto en privacidad | Todos | Equipo de privacidad |
| **Data Protection Officer** | DPO designado para supervisar privacidad | Todos | Organización |

---

## 7. Plan de Respuesta a Incidentes

### 7.1. Clasificación de Incidentes

| Nivel | Descripción | Tiempo de Respuesta | Ejemplos |
|-------|-------------|---------------------|----------|
| **Crítico (P0)** | Brecha de datos sensibles, compromiso de claves PQC, exposición de denunciantes | < 1 hora | RES-003, HOU-002, T-002 |
| **Alto (P1)** | Acceso no autorizado a datos clínicos, manipulación de expedientes | < 4 horas | VIT-003, HOU-001 |
| **Medio (P2)** | Ataques de fuerza bruta, intentos de escalada de privilegios | < 24 horas | HIT-002, T-007 |
| **Bajo (P3)** | Scanning de puertos, intentos de scraping | < 72 horas | MAT-002, OMO-004 |

### 7.2. Proceso de Respuesta a Incidentes

```plantuml
@startuml Incident_Response_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Proceso de Respuesta a Incidentes — HAYATE (疾風)

start

:Detección de incidente\n(monitoring, alertas, reportes);

:Clasificación del incidente\n(P0, P1, P2, P3);

if (Nivel Crítico P0?) then (Sí)
    :Activar equipo de crisis\n(CISO, Legal, PR);
    :Notificar a autoridades\n(GDPR 72h, SENASA, etc.);
else (No)
    :Asignar a equipo de seguridad\nsegún nivel;
endif

:Contención del incidente\n(aislar sistemas afectados);

:Análisis forense\n(preservar evidencia con PQC);

:Erradicación de la amenaza\n(eliminar acceso del atacante);

:Recuperación de sistemas\n(restaurar desde backups WORM);

:Lecciones aprendidas\n(documentar y mejorar controles);

:Reporte final\n(auditoría y compliance);

stop

@enduml
```

### 7.3. Roles y Responsabilidades

| Rol | Responsabilidades | Contacto |
|-----|-------------------|----------|
| **CISO** | Liderazgo de respuesta a incidentes, coordinación con legal y PR | ciso@hayate.io |
| **Security Operations** | Detección, contención, análisis forense | soc@hayate.io |
| **Legal Counsel** | Notificaciones regulatorias, gestión de litigios | legal@hayate.io |
| **PR/Communications** | Comunicación externa, gestión de reputación | pr@hayate.io |
| **DPO** | Notificaciones de brechas de datos (GDPR 72h) | dpo@hayate.io |
| **Motor Owners** | Recuperación de sistemas específicos de dominio | Por motor |

### 7.4. Notificaciones Regulatorias

| Regulación | Plazo de Notificación | Autoridad | Tipo de Incidente |
|------------|----------------------|-----------|-------------------|
| **GDPR** | 72 horas | Autoridad de protección de datos | Brecha de datos personales |
| **AI Act** | Según severidad | Autoridad nacional de IA | Incidentes de IA de alto riesgo |
| **Ley 25.326 (Argentina)** | 72 horas | AAIP | Brecha de datos personales |
| **LGPD (Brasil)** | Plazo razonable | ANPD | Brecha de datos personales |
| **CCPA (California)** | Sin plazo específico | Attorney General | Brecha de datos de consumidores |
| **PCI-DSS** | Inmediato | Adquirente/Payment brand | Brecha de datos de tarjetas |
| **SENASA** | Inmediato | SENASA | Brecha de datos sanitarios |

---

## 8. ADRs de Seguridad

### 8.1. ADR-SEC-001: Criptografía Post-Cuántica Híbrida desde Día 1

- **Estado**: Aceptado
- **Contexto**: Los algoritmos criptográficos clásicos (RSA, ECDSA) serán vulnerables a computación cuántica en 2030-2035
- **Decisión**: Implementar firmas híbridas (Ed25519 + ML-DSA) y key exchange híbrido (X25519 + ML-KEM) desde el inicio
- **Consecuencias**:
  - ✅ Validez legal 20+ años garantizada
  - ✅ Resistencia a ataques cuánticos presentes y futuros
  - ✅ Cumplimiento de NIST PQC standards (FIPS 203, 204, 205)
  - ⚠️ Firmas más grandes (~2.4KB Dilithium3)
  - ⚠️ Overhead computacional de doble firma
  - ⚠️ Requiere librerías PQC en todos los clientes

### 8.2. ADR-SEC-002: Zero-Knowledge Proofs para Protección de Denunciantes

- **Estado**: Aceptado
- **Contexto**: Los denunciantes de maltrato animal enfrentan riesgo real de represalias; la exposición de su identidad puede ser fatal
- **Decisión**: Implementar zk-STARKs para anonimato técnico (no solo declarativo) de denunciantes
- **Consecuencias**:
  - ✅ Protección real y verificable de denunciantes
  - ✅ Cumplimiento de principios éticos y legales
  - ✅ Mayor disposición a reportar casos de maltrato
  - ⚠️ Complejidad criptográfica muy alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 8.3. ADR-SEC-003: Confidential Computing para Datos Ultra-Sensibles

- **Estado**: Aceptado
- **Contexto**: Historiales clínicos, datos de denunciantes y expedientes legales requieren protección máxima incluso del cloud provider
- **Decisión**: Procesar datos ultra-sensibles en enclaves seguros (AWS Nitro, Intel TDX)
- **Consecuencias**:
  - ✅ Protección contra accesos no autorizados (incluido cloud provider)
  - ✅ Cumplimiento de regulaciones estrictas (GDPR, AI Act)
  - ✅ Confianza de usuarios y autoridades
  - ⚠️ Costo adicional de infraestructura de enclaves
  - ⚠️ Complejidad de desarrollo en enclaves
  - ⚠️ Limitaciones de rendimiento en enclaves

### 8.4. ADR-SEC-004: WORM Storage para Inmutabilidad de Audit Logs

- **Estado**: Aceptado
- **Contexto**: Los logs de auditoría deben ser inmutables para garantizar integridad legal y forense
- **Decisión**: Almacenar logs críticos en WORM (Write Once, Read Many) storage con bloqueo de modificación/eliminación
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de almacenamiento
  - ✅ Cumplimiento de normativas de retención legal
  - ✅ Prevención de alteración fraudulenta de logs
  - ⚠️ No se pueden corregir errores (solo agregar enmiendas)
  - ⚠️ Costo de almacenamiento WORM (más alto que estándar)
  - ⚠️ Requiere proceso de retención bien definido

### 8.5. ADR-SEC-005: TEE/Secure Enclave para Claves en Dispositivos Edge

- **Estado**: Aceptado
- **Contexto**: Los dispositivos móviles en campo pueden ser robados o comprometidos; las claves criptográficas deben estar protegidas incluso si el OS es comprometido
- **Decisión**: Almacenar claves en TEE/Secure Enclave (Apple Secure Enclave, ARM TrustZone, AWS Nitro)
- **Consecuencias**:
  - ✅ Claves protegidas incluso si el dispositivo es robado
  - ✅ Remote wipe efectivo (destrucción de claves en TEE)
  - ✅ Cumplimiento de GDPR para datos en reposo
  - ⚠️ Dependencia de hardware específico
  - ⚠️ Complejidad de desarrollo multi-plataforma
  - ⚠️ Limitaciones de almacenamiento en TEE

### 8.6. ADR-SEC-006: Circuit Breakers y Fallbacks para Resiliencia

- **Estado**: Aceptado
- **Contexto**: Las integraciones externas (SENASA, FEI, pasarelas de pago) pueden fallar; no podemos permitir cascada de fallos
- **Decisión**: Implementar circuit breakers con fallbacks graceful en todas las integraciones externas
- **Consecuencias**:
  - ✅ Aislamiento de fallos en integraciones externas
  - ✅ Fallback automático a modos degradados
  - ✅ Prevención de cascada de fallos
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere monitoreo constante de salud
  - ⚠️ Fallbacks pueden tener funcionalidad limitada

### 8.7. ADR-SEC-007: Formal Verification para Smart Contracts Críticos

- **Estado**: Aceptado
- **Contexto**: Los Smart Contracts gestionan derechos reproductivos, adopciones y medidas cautelares; bugs pueden ser catastróficos e irreversibles
- **Decisión**: Implementar formal verification y auditorías de seguridad para todos los Smart Contracts críticos
- **Consecuencias**:
  - ✅ Prevención de bugs catastróficos (reentrancy, overflow)
  - ✅ Confianza de usuarios y reguladores
  - ✅ Cumplimiento de mejores prácticas de blockchain
  - ⚠️ Costo alto de formal verification
  - ⚠️ Requiere expertise especializado
  - ⚠️ Tiempo adicional de desarrollo

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **HAYATE-SHUGO Integration Contract** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **Privacy and Consent Framework** | `00_Global/G_Gobierno_Documental/10_Privacy_and_Consent_Framework.md` | Marco de privacidad |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | Marco de compliance |
| **Data Strategy** | `00_Global/C_Seguridad_Datos/Data_Strategy.md` | Estrategia de datos |
| **System Architecture Overview** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |
| **Motor Architectures** | `00_Global/B_Arquitectura/[MOTOR]_Engine_Architecture.md` | Arquitectura de cada motor |

### 9.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | Aplicación en HAYATE |
|--------------------|--------------|---------------------|
| **ISO 27001** | ISO | Gestión de seguridad de la información |
| **ISO 27002** | ISO | Controles de seguridad |
| **ISO 27005** | ISO | Gestión de riesgos de seguridad |
| **SOC 2 Type II** | AICPA | Controles de seguridad, disponibilidad, confidencialidad |
| **NIST Cybersecurity Framework** | NIST | Marco de ciberseguridad |
| **NIST SP 800-30** | NIST | Guía de evaluación de riesgos |
| **NIST PQC Standards (FIPS 203, 204, 205)** | NIST | Criptografía post-cuántica |
| **GDPR** | UE | Protección de datos personales |
| **AI Act** | UE | Regulación de inteligencia artificial |
| **Ley 25.326** | Argentina | Protección de datos personales |
| **LGPD** | Brasil | Protección de datos personales |
| **CCPA** | California | Privacidad de consumidores |
| **PCI-DSS** | PCI Security Standards Council | Seguridad de datos de tarjetas |
| **OWASP Top 10** | OWASP | Vulnerabilidades web más críticas |
| **MITRE ATT&CK** | MITRE | Tácticas y técnicas de adversarios |
| **STRIDE** | Microsoft | Modelado de amenazas |
| **LINDDUN** | KU Leuven | Modelado de amenazas a privacidad |
| **PASTA** | RiskCentric | Análisis de riesgos orientado a amenazas |

### 9.3. Herramientas de Seguridad Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **SAST** | SonarQube, Semgrep | Análisis estático de código |
| **DAST** | OWASP ZAP, Burp Suite | Análisis dinámico de aplicaciones |
| **SCA** | Snyk, Dependabot | Análisis de dependencias |
| **Container Security** | Trivy, Snyk Container | Seguridad de contenedores |
| **Secrets Management** | HashiCorp Vault, AWS Secrets Manager | Gestión de secretos |
| **SIEM** | Splunk, Elastic Security | Monitoreo de seguridad |
| **SOAR** | Palo Alto Cortex XSOAR | Orquestación de respuesta |
| **Pen Testing** | Metasploit, Burp Suite Pro | Tests de penetración |
| **Chaos Engineering** | Chaos Toolkit, Gremlin | Pruebas de resiliencia |
| **Formal Verification** | Certora, Trail of Bits | Verificación de Smart Contracts |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del modelo de amenazas de seguridad |

---

## 📎 Anexos

- **Anexo A:** Catálogo completo de amenazas (spreadsheet) — `00_Global/C_Seguridad_Datos/Threat_Catalog.xlsx`
- **Anexo B:** Plan de respuesta a incidentes detallado — `00_Global/C_Seguridad_Datos/Incident_Response_Plan.md`
- **Anexo C:** Guía de hardening por motor — `00_Global/C_Seguridad_Datos/Hardening_Guides/`
- **Anexo D:** Reportes de penetration testing — `00_Global/C_Seguridad_Datos/Pen_Test_Reports/`
- **Anexo E:** STRIDE por componente — `00_Global/C_Seguridad_Datos/STRIDE_Analysis/`
- **Anexo F:** LINDDUN por flujo de datos — `00_Global/C_Seguridad_Datos/LINDDUN_Analysis/`
- **Anexo G:** OWASP Top 10 mapping — `00_Global/C_Seguridad_Datos/OWASP_Mapping.md`
- **Anexo H:** MITRE ATT&CK mapping — `00_Global/C_Seguridad_Datos/MITRE_Mapping.md`

---

<div align="center">
<i>疾風 — "Viento veloz" — La seguridad como pilar fundamental de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚠️ Este documento contiene información sensible de seguridad. Acceso restringido.</i>
</div>