# Compliance Framework — Marco de Cumplimiento Normativo HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** C_Seguridad_Datos  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Marco de Cumplimiento — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por DPOs, CISOs, auditores de compliance, abogados y reguladores  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Marco Regulatorio Global](#2-marco-regulatorio-global)
- [3. Dominios de Compliance](#3-dominios-de-compliance)
- [4. Matriz de Controles por Regulación](#4-matriz-de-controles-por-regulación)
- [5. Procesos de Auditoría y Evidencia](#5-procesos-de-auditoría-y-evidencia)
- [6. Roles y Responsabilidades](#6-roles-y-responsabilidades)
- [7. Gestión de Brechas y No-Conformidades](#7-gestión-de-brechas-y-no-conformidades)
- [8. ADRs de Compliance](#8-adrs-de-compliance)
- [9. Referencias Cruzadas](#9-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Marco de Cumplimiento Normativo** define el conjunto de regulaciones, estándares y controles que HAYATE debe cumplir para operar legal y éticamente en múltiples jurisdicciones (Argentina, UE, EE.UU., Brasil, LATAM), considerando las tecnologías de vanguardia implementadas (PQC, ZKP, CRDTs, Edge AI, Digital Twin, FHIR, Smart Contracts) y los datos sensibles que maneja (historiales clínicos, datos personales, evidencia legal, datos financieros, datos biométricos de equinos).

### 1.2. Propósito del Documento

1. **Mapear regulaciones**: Identificar todas las normativas aplicables por jurisdicción y dominio.
2. **Definir controles**: Establecer controles técnicos y organizativos para cada requisito.
3. **Asignar responsabilidades**: Clarificar roles (DPO, CISO, Compliance Officer, Motor Owners).
4. **Gestionar evidencias**: Definir procesos de auditoría y retención de evidencias.
5. **Mitigar riesgos**: Identificar y mitigar riesgos de no-conformidad.
6. **Facilitar certificaciones**: Preparar el camino para ISO 27001, SOC 2, B-Corp, etc.

### 1.3. Principios del Framework

1. **Compliance by Design**: Cumplimiento integrado desde el diseño, no como parche posterior.
2. **Privacy by Default**: Máxima privacidad por defecto, mínima exposición de datos.
3. **Accountability**: Trazabilidad completa de decisiones y acciones.
4. **Transparency**: Transparencia verificable (ZKP) sin comprometer privacidad.
5. **Proportionality**: Controles proporcionales al riesgo y sensibilidad de los datos.
6. **Continuous Compliance**: Monitoreo continuo, no solo auditorías periódicas.
7. **Global with Local Adaptation**: Estándar global con adaptaciones locales por jurisdicción.
8. **Evidence-Based**: Toda decisión de compliance respaldada por evidencia criptográfica (PQC + LTV).

---

## 2. Marco Regulatorio Global

### 2.1. Regulaciones por Jurisdicción

```plantuml
@startuml Regulatory_Landscape
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Panorama Regulatorio Global — HAYATE (疾風)

package "🌎 Argentina (Fase 1 - MVP)" {
    rectangle "Ley 25.326\n(Datos Personales)" as Ley25326
    rectangle "Ley 14.346\n(Bienestar Animal)" as Ley14346
    rectangle "Resoluciones SENASA\n(Sanidad Animal)" as SENASA
    rectangle "Código Civil y Comercial\n(Propiedad)" as CodigoCivil
    rectangle "Ley 27.592\n(Acceso Información)" as Ley27592
}

package "🇪🇺 Unión Europea (Fase 3 - Global)" {
    rectangle "GDPR\n(Datos Personales)" as GDPR
    rectangle "AI Act\n(Inteligencia Artificial)" as AIAct
    rectangle "Reglamento 2016/429\n(Sanidad Animal)" as Reg429
    rectangle "Reglamento 2015/262\n(Identificación Équidos)" as Reg262
    rectangle "Directiva 98/58/EC\n(Bienestar Animal)" as Dir9858
    rectangle "eIDAS 2.0\n(Identidad Digital)" as eIDAS
    rectangle "NIS2\n(Seguridad Redes)" as NIS2
    rectangle "DORA\n(Resiliencia Digital)" as DORA
}

package "🇺🇸 Estados Unidos (Fase 3 - Global)" {
    rectangle "Animal Welfare Act" as AWA
    rectangle "Horse Protection Act" as HPA
    rectangle "CCPA/CPRA\n(Privacidad California)" as CCPA
    rectangle "HIPAA (analogía)\n(Datos Salud)" as HIPAA
    rectangle "State Laws\n(Bienestar por estado)" as StateLaws
}

package "🇧🇷 Brasil (Fase 2 - LATAM)" {
    rectangle "LGPD\n(Datos Personales)" as LGPD
    rectangle "Lei 9.605/98\n(Crimes Ambientales)" as Lei9605
    rectangle "MAPA Regulations\n(Sanidad Animal)" as MAPA
}

package "🌐 Estándares Internacionales" {
    rectangle "ISO 27001\n(Seguridad Información)" as ISO27001
    rectangle "SOC 2 Type II\n(Controles Seguridad)" as SOC2
    rectangle "NIST PQC\n(Criptografía Post-Cuántica)" as NISTPQC
    rectangle "PCI-DSS\n(Seguridad Pagos)" as PCIDSS
    rectangle "FHIR R4\n(Interoperabilidad Salud)" as FHIR
    rectangle "W3C VC/DID\n(Credenciales Verificables)" as W3CVC
    rectangle "OIE Standards\n(Sanidad Animal)" as OIE
    rectangle "FEI Regulations\n(Ecuestre Internacional)" as FEI
}

@enduml
```

### 2.2. Tabla Maestra de Regulaciones

| Regulación | Jurisdicción | Dominio | Aplicación en HAYATE | Criticalidad | Fase |
|------------|--------------|---------|---------------------|--------------|------|
| **Ley 25.326** | Argentina | Datos personales | Protección de datos de usuarios, adoptantes, donantes | 🔴 Crítica | 1 |
| **Ley 14.346** | Argentina | Bienestar animal | Registro de maltrato, denuncias, inhabilitaciones | 🔴 Crítica | 1 |
| **Resoluciones SENASA** | Argentina | Sanidad animal | Certificados zoosanitarios, enfermedades de denuncia | 🔴 Crítica | 1 |
| **GDPR** | UE | Datos personales | Consentimiento, derecho al olvido, portabilidad, DPO | 🔴 Crítica | 3 |
| **AI Act** | UE | Inteligencia artificial | Explicabilidad, fairness, supervisión humana en IA | 🔴 Crítica | 3 |
| **Reglamento 2016/429** | UE | Sanidad animal | Identificación y registro de équidos | 🟡 Alta | 3 |
| **Reglamento 2015/262** | UE | Identificación équidos | Microchip, pasaporte, base de datos | 🟡 Alta | 3 |
| **eIDAS 2.0** | UE | Identidad digital | DIDs, Verifiable Credentials reconocidos | 🟡 Alta | 3 |
| **CCPA/CPRA** | California | Privacidad consumidores | Opt-out de venta de datos, disclosure | 🟡 Alta | 3 |
| **LGPD** | Brasil | Datos personales | Similar a GDPR, autoridad ANPD | 🟡 Alta | 2 |
| **ISO 27001** | Internacional | Seguridad información | SGSI, controles de seguridad | 🔴 Crítica | 2 |
| **SOC 2 Type II** | Internacional | Controles de seguridad | Seguridad, disponibilidad, confidencialidad | 🔴 Crítica | 2 |
| **NIST PQC (FIPS 203, 204, 205)** | Internacional | Criptografía | Algoritmos post-cuánticos | 🔴 Crítica | 1 |
| **PCI-DSS** | Internacional | Seguridad pagos | Procesamiento de donaciones y pagos | 🔴 Crítica | 1 |
| **FHIR R4** | Internacional | Interoperabilidad salud | Historiales clínicos veterinarios | 🔴 Crítica | 1 |
| **W3C VC/DID** | Internacional | Identidad digital | Pasaporte de Vida, certificados | 🔴 Crítica | 1 |
| **OIE Standards** | Internacional | Sanidad animal | Bienestar animal, enfermedades | 🟡 Alta | 2 |
| **FEI Regulations** | Internacional | Ecuestre | Antidoping, competiciones, rankings | 🟡 Alta | 2 |

### 2.3. Análisis de Impacto Regulatorio

| Regulación | Impacto en Arquitectura | Costo de Implementación | Plazo de Cumplimiento | Riesgo de No-Conformidad |
|------------|------------------------|------------------------|----------------------|-------------------------|
| **GDPR** | Alto (DPO, consentimientos, portabilidad) | USD 50,000 | 6 meses | Multas hasta 4% revenue global |
| **AI Act** | Alto (explicabilidad, fairness, registro) | USD 80,000 | 12 meses | Multas hasta 7% revenue global |
| **ISO 27001** | Medio (SGSI, controles) | USD 30,000 | 12 meses | Pérdida de certificaciones |
| **SOC 2** | Medio (controles de seguridad) | USD 50,000 | 12 meses | Pérdida de clientes enterprise |
| **PCI-DSS** | Medio (seguridad de pagos) | USD 20,000 | 6 meses | Multas, pérdida de capacidad de pago |
| **NIST PQC** | Alto (migración criptográfica) | USD 25,000 | 24 meses | Vulnerabilidad a ataques cuánticos |
| **Ley 25.326** | Bajo (adaptación local de GDPR) | USD 10,000 | 3 meses | Multas locales |
| **FEI Regulations** | Medio (integración APIs) | USD 15,000 | 6 meses | Inhabilitación de competiciones |

---

## 3. Dominios de Compliance

### 3.1. Mapa de Dominios

```plantuml
@startuml Compliance_Domains
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Dominios de Compliance — HAYATE (疾風)

rectangle "🔐 Seguridad de la Información" as Security {
    rectangle "ISO 27001" as ISO
    rectangle "SOC 2" as SOC
    rectangle "NIST CSF" as NIST
}

rectangle "👤 Privacidad y Datos Personales" as Privacy {
    rectangle "GDPR" as GDPR
    rectangle "Ley 25.326" as Ley25
    rectangle "LGPD" as LGPD
    rectangle "CCPA" as CCPA
}

rectangle "🤖 Inteligencia Artificial" as AI {
    rectangle "AI Act (UE)" as AIAct
    rectangle "NIST AI RMF" as NISTAI
    rectangle "IEEE 7000" as IEEE
}

rectangle "💳 Seguridad Financiera" as Financial {
    rectangle "PCI-DSS" as PCI
    rectangle "AML/KYB" as AML
    rectangle "SOX (si aplica)" as SOX
}

rectangle "🐎 Bienestar Animal" as Animal {
    rectangle "Ley 14.346" as Ley14
    rectangle "OIE Standards" as OIE
    rectangle "FEI Regulations" as FEI
}

rectangle "🏥 Interoperabilidad Sanitaria" as Health {
    rectangle "FHIR R4" as FHIR
    rectangle "SNOMED-CT" as SNOMED
    rectangle "LOINC" as LOINC
}

rectangle "🔗 Identidad Digital" as Identity {
    rectangle "W3C VC/DID" as W3C
    rectangle "eIDAS 2.0" as eIDAS
    rectangle "NIST PQC" as PQC
}

rectangle "⚖️ Legal y Judicial" as Legal {
    rectangle "Código Procesal" as Proc
    rectangle "Cadena de Custodia" as Chain
    rectangle "Legal Hold" as Hold
}

@enduml
```

### 3.2. Controles por Dominio

#### Dominio: Seguridad de la Información (ISO 27001 + SOC 2)

| Control ID | Control | Descripción | Implementación en HAYATE | Motor Responsable |
|------------|---------|-------------|-------------------------|-------------------|
| **SEC-001** | Política de Seguridad | Documento maestro de seguridad | `00_Global/C_Seguridad_Datos/Security_Policy.md` | CISO |
| **SEC-002** | Control de Acceso | RBAC + ReBAC + ABAC | SHUGO IAM (KAGI, TORII, KIZUNA) | HITO, KIZUNA |
| **SEC-003** | Cifrado en Tránsito | TLS 1.3 + hybrid KEM | TSUNAGU, todos los motores | TSUNAGU |
| **SEC-004** | Cifrado en Reposo | AES-256-GCM + TEE | KIDŌ, VITA (Confidential Computing) | KIDŌ, VITA |
| **SEC-005** | Gestión de Claves | HSM + rotación automática | SHUGO KAGI, KIZUSHI | SHUGO, KIZUSHI |
| **SEC-006** | Logging y Monitoreo | OpenTelemetry + SIEM | KIZUSHI, AIOps | KIZUSHI |
| **SEC-007** | Gestión de Vulnerabilidades | SAST + DAST + SCA | CI/CD pipeline | DevSecOps |
| **SEC-008** | Penetration Testing | Anual por terceros certificados | Equipo de seguridad | CISO |
| **SEC-009** | Business Continuity | DR plan + backups | KIDŌ (failover multi-región) | KIDŌ |
| **SEC-010** | Incident Response | Plan documentado y probado | `Security_Threat_Model.md` | CISO |

#### Dominio: Privacidad y Datos Personales (GDPR + Ley 25.326 + LGPD)

| Control ID | Control | Descripción | Implementación en HAYATE | Motor Responsable |
|------------|---------|-------------|-------------------------|-------------------|
| **PRIV-001** | Consentimiento Explícito | Opt-in granular y revocable | HITO (Consentimientos con ZKP) | HITO |
| **PRIV-002** | Derecho de Acceso | Exportación de datos personales | HITO, UMA (portabilidad) | HITO, UMA |
| **PRIV-003** | Derecho al Olvido | Anonimización/eliminación | HITO, KIZUSHI (con Legal Hold) | HITO, KIZUSHI |
| **PRIV-004** | Portabilidad de Datos | Formatos estándar (JSON, FHIR) | HITO, UMA, VITA | HITO, UMA, VITA |
| **PRIV-005** | Minimización de Datos | Solo datos necesarios | Publication Firewall (OMOTE) | OMOTE |
| **PRIV-006** | Limitación de Propósito | Uso solo para fines declarados | HITO (consentimientos) | HITO |
| **PRIV-007** | Exactitud de Datos | Actualización y corrección | HITO, UMA | HITO, UMA |
| **PRIV-008** | Integridad y Confidencialidad | Cifrado + controles de acceso | Todos los motores | Todos |
| **PRIV-009** | Accountability | Registro de actividades de tratamiento | KIZUSHI (audit trail) | KIZUSHI |
| **PRIV-010** | DPO (Data Protection Officer) | Responsable designado | Organización | DPO |
| **PRIV-011** | Privacy Impact Assessment | Evaluación de impacto | Antes de nuevos tratamientos | DPO |
| **PRIV-012** | Breach Notification | Notificación en 72h (GDPR) | NOTIFY, KIZUSHI | NOTIFY, KIZUSHI |

#### Dominio: Inteligencia Artificial (AI Act + NIST AI RMF)

| Control ID | Control | Descripción | Implementación en HAYATE | Motor Responsable |
|------------|---------|-------------|-------------------------|-------------------|
| **AI-001** | Clasificación de Riesgo | Alto/limitado/mínimo riesgo | AI Platform (registro de modelos) | AI Platform |
| **AI-002** | Transparencia y Explicabilidad | XAI para decisiones críticas | VITA, MATCH, KAIFUKU | VITA, MATCH, KAIFUKU |
| **AI-003** | Supervisión Humana | Humano en el loop para decisiones críticas | Todos los motores con IA | Todos |
| **AI-004** | Robustez y Seguridad | Testing adversarial, monitoring | AI Platform | AI Platform |
| **AI-005** | Accuracy y Performance | Métricas de calidad de modelos | AI Platform | AI Platform |
| **AI-006** | Cybersecurity | Protección de modelos y datos | AI Platform, KIDŌ | AI Platform, KIDŌ |
| **AI-007** | Quality Management | Sistema de gestión de calidad | AI Platform | AI Platform |
| **AI-008** | Record-Keeping | Documentación técnica | AI Platform | AI Platform |
| **AI-009** | Fairness y No-Discriminación | Auditoría de sesgos | MATCH, VITA | MATCH, VITA |
| **AI-010** | Registro de Modelos de Alto Riesgo | Base de datos de modelos | AI Platform | AI Platform |

#### Dominio: Seguridad Financiera (PCI-DSS + AML/KYB)

| Control ID | Control | Descripción | Implementación en HAYATE | Motor Responsable |
|------------|---------|-------------|-------------------------|-------------------|
| **FIN-001** | No Almacenamiento de PAN | Tokenización de tarjetas | TSUNAGU (pasarelas) | TSUNAGU |
| **FIN-002** | Cifrado de Datos de Pago | TLS 1.3 + PQC | TSUNAGU, OMOTE | TSUNAGU, OMOTE |
| **FIN-003** | Control de Acceso a Datos de Pago | Least privilege | SHUGO IAM | HITO |
| **FIN-004** | Monitoreo de Acceso a Redes | Logging y alertas | KIZUSHI, AIOps | KIZUSHI |
| **FIN-005** | Testing de Seguridad Regular | Vulnerability scanning | DevSecOps | CISO |
| **FIN-006** | Política de Seguridad de Información | Documentada y comunicada | CISO | CISO |
| **FIN-007** | AML Screening | Verificación contra listas de sanciones | OMOTE, HITO | OMOTE, HITO |
| **FIN-008** | KYB para Donantes Corporativos | Verificación de empresas | OMOTE, HITO | OMOTE, HITO |
| **FIN-009** | Transaction Monitoring | Detección de patrones sospechosos | OMOTE, AI Platform | OMOTE, AI |
| **FIN-010** | Reporting de Transacciones Sospechosas | A autoridades competentes | OMOTE, HOUSHI | OMOTE, HOUSHI |

#### Dominio: Bienestar Animal (Ley 14.346 + OIE + FEI)

| Control ID | Control | Descripción | Implementación en HAYATE | Motor Responsable |
|------------|---------|-------------|-------------------------|-------------------|
| **ANIM-001** | Registro de Maltrato | Denuncias y expedientes | HOUSHI | HOUSHI |
| **ANIM-002** | Inhabilitaciones | Registro de personas inhabilitadas | HOUSHI, HITO | HOUSHI, HITO |
| **ANIM-003** | Protocolos de Eutanasia | Ética y regulada | MEMORIA, VITA | MEMORIA, VITA |
| **ANIM-004** | Bienestar en Transporte | Normas de traslado | TENPO, RESCUE | TENPO, RESCUE |
| **ANIM-005** | Antidoping | Control de sustancias | VAL, VITA | VAL, VITA |
| **ANIM-006** | Tiempos de Retiro | Cálculo automático | VAL | VAL |
| **ANIM-007** | Registro de Competencias | Resultados y rankings | VAL | VAL |
| **ANIM-008** | Genealogía Certificada | Stud Books | UMA, VAL | UMA, VAL |

#### Dominio: Interoperabilidad Sanitaria (FHIR + SNOMED-CT + LOINC)

| Control ID | Control | Descripción | Implementación en HAYATE | Motor Responsable |
|------------|---------|-------------|-------------------------|-------------------|
| **HEALTH-001** | Recursos FHIR Válidos | Patient, Observation, Condition | VITA | VITA |
| **HEALTH-002** | Terminología Estándar | SNOMED-CT, LOINC | VITA | VITA |
| **HEALTH-003** | Intercambio Seguro | TLS 1.3 + autenticación | TSUNAGU, VITA | TSUNAGU, VITA |
| **HEALTH-004** | Consentimiento para Intercambio | Gestión de consentimientos | HITO | HITO |
| **HEALTH-005** | Auditoría de Accesos | Logs de acceso a HC | KIZUSHI | KIZUSHI |

#### Dominio: Identidad Digital (W3C VC/DID + eIDAS + NIST PQC)

| Control ID | Control | Descripción | Implementación en HAYATE | Motor Responsable |
|------------|---------|-------------|-------------------------|-------------------|
| **ID-001** | DIDs Válidos | Formato W3C compliant | UMA, HITO | UMA, HITO |
| **ID-002** | Verifiable Credentials | Firma PQC + LTV | UMA, MATCH, MEMORIA | UMA, MATCH, MEMORIA |
| **ID-003** | Criptografía Post-Cuántica | ML-DSA, ML-KEM | KIZUSHI, todos | KIZUSHI |
| **ID-004** | Long-Term Validation | RFC 3126 | KIZUSHI, MEMORIA | KIZUSHI, MEMORIA |
| **ID-005** | Reconocimiento eIDAS | Interoperabilidad UE | TSUNAGU | TSUNAGU |

#### Dominio: Legal y Judicial

| Control ID | Control | Descripción | Implementación en HAYATE | Motor Responsable |
|------------|---------|-------------|-------------------------|-------------------|
| **LEGAL-001** | Cadena de Custodia | Trazabilidad de evidencia | RESCUE, HOUSHI | RESCUE, HOUSHI |
| **LEGAL-002** | Legal Hold | Suspensión de destrucción | HOUSHI, KIZUSHI | HOUSHI, KIZUSHI |
| **LEGAL-003** | Validez Legal de Documentos | Firma PQC + LTV | MEMORIA, HOUSHI | MEMORIA, HOUSHI |
| **LEGAL-004** | Notificaciones Judiciales | Protocolos formales | HOUSHI, NOTIFY | HOUSHI, NOTIFY |
| **LEGAL-005** | Preservación de Evidencia | WORM storage | KIZUSHI | KIZUSHI |

---

## 4. Matriz de Controles por Regulación

### 4.1. Matriz de Mapeo

| Control ID | ISO 27001 | SOC 2 | GDPR | AI Act | PCI-DSS | Ley 25.326 | LGPD | CCPA | NIST PQC | FHIR | W3C VC | FEI |
|------------|-----------|-------|------|--------|---------|------------|------|------|----------|------|--------|-----|
| **SEC-001** | ✅ 5.1 | ✅ CC1.1 | — | — | ✅ 12.1 | ✅ | ✅ | ✅ | — | — | — | — |
| **SEC-002** | ✅ 9.1 | ✅ CC6.1 | ✅ 25 | ✅ 15 | ✅ 7.1 | ✅ | ✅ | ✅ | — | — | — | — |
| **SEC-003** | ✅ 10.1 | ✅ CC6.6 | ✅ 32 | — | ✅ 4.1 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **SEC-004** | ✅ 10.1 | ✅ CC6.6 | ✅ 32 | — | ✅ 3.4 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| **PRIV-001** | — | ✅ CC7.2 | ✅ 6,7 | — | — | ✅ | ✅ | ✅ | — | — | — | — |
| **PRIV-002** | — | ✅ CC7.2 | ✅ 15 | — | — | ✅ | ✅ | ✅ | — | — | — | — |
| **PRIV-003** | — | ✅ CC7.2 | ✅ 17 | — | — | ✅ | ✅ | ✅ | — | — | — | — |
| **PRIV-004** | — | ✅ CC7.2 | ✅ 20 | — | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | — |
| **AI-001** | — | ✅ CC9.9 | — | ✅ 6 | — | — | — | — | — | — | — | — |
| **AI-002** | — | ✅ CC9.9 | — | ✅ 13 | — | — | — | — | — | — | — | — |
| **AI-003** | — | ✅ CC9.9 | — | ✅ 14 | — | — | — | — | — | — | — | — |
| **FIN-001** | — | ✅ CC6.1 | — | — | ✅ 3.4 | — | — | — | — | — | — | — |
| **ID-002** | — | — | — | — | — | — | — | — | ✅ | — | ✅ | ✅ |
| **ID-003** | ✅ 10.1 | ✅ CC6.6 | ✅ 32 | — | ✅ 4.1 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |

### 4.2. Nivel de Cumplimiento por Regulación

| Regulación | Controles Totales | Controles Implementados | % Cumplimiento | Estado |
|------------|-------------------|------------------------|----------------|--------|
| **ISO 27001** | 114 | 95 | 83% | 🟡 En progreso |
| **SOC 2 Type II** | 68 | 55 | 81% | 🟡 En progreso |
| **GDPR** | 50 | 42 | 84% | 🟡 En progreso |
| **AI Act** | 30 | 18 | 60% | 🔴 Requiere atención |
| **PCI-DSS** | 350 | 280 | 80% | 🟡 En progreso |
| **Ley 25.326** | 25 | 22 | 88% | 🟢 Casi completo |
| **LGPD** | 30 | 20 | 67% | 🟡 En progreso |
| **CCPA** | 20 | 15 | 75% | 🟡 En progreso |
| **NIST PQC** | 15 | 12 | 80% | 🟡 En progreso |
| **FHIR R4** | 40 | 35 | 88% | 🟢 Casi completo |
| **W3C VC/DID** | 20 | 18 | 90% | 🟢 Casi completo |
| **FEI Regulations** | 25 | 15 | 60% | 🔴 Requiere atención |

---

## 5. Procesos de Auditoría y Evidencia

### 5.1. Calendario de Auditorías

| Tipo de Auditoría | Frecuencia | Responsable | Alcance | Evidencia Requerida |
|-------------------|------------|-------------|---------|---------------------|
| **Auditoría Interna de Seguridad** | Trimestral | CISO | Todos los controles SEC | Logs KIZUSHI, reportes |
| **Auditoría Interna de Privacidad** | Trimestral | DPO | Controles PRIV | Consentimientos, DSAR logs |
| **Auditoría de IA** | Semestral | AI Ethics Board | Controles AI | Model cards, fairness reports |
| **Auditoría Financiera** | Anual | CFO + Auditores externos | Controles FIN | Estados financieros, reconciliaciones |
| **Auditoría ISO 27001** | Anual | Organismo certificador | SGSI completo | Evidencias de 12 meses |
| **Auditoría SOC 2** | Anual | CPA firm | Controles SOC 2 | Evidencias de 12 meses |
| **Auditoría PCI-DSS** | Anual | QSA (Qualified Security Assessor) | Controles PCI | Evidencias de 12 meses |
| **Penetration Testing** | Anual | Third-party security firm | Todos los sistemas | Reporte de pentest |
| **Red Team Exercise** | Anual | Internal/external red team | Infraestructura crítica | Reporte de red team |
| **Compliance Review** | Trimestral | Compliance Officer | Todas las regulaciones | Matriz de cumplimiento |
| **Privacy Impact Assessment** | Según proyecto | DPO | Nuevos tratamientos | PIA document |
| **AI Impact Assessment** | Según modelo | AI Ethics Board | Nuevos modelos de IA | AIA document |

### 5.2. Gestión de Evidencias

**Principios de Gestión de Evidencias:**

1. **Inmutabilidad**: Evidencias selladas con PQC + LTV en KIZUSHI WORM.
2. **Trazabilidad**: Cada evidencia vinculada a control, regulación y período.
3. **Accesibilidad**: Evidencias disponibles para auditores en < 24h.
4. **Retención**: Períodos de retención según regulación (mínimo 7 años).
5. **Integridad**: Hash SHA-512 encadenado para detectar alteraciones.

**Tipos de Evidencia:**

| Tipo | Formato | Retención | Almacenamiento |
|------|---------|-----------|----------------|
| **Logs de autenticación** | JSON estructurado | 7 años | KIZUSHI WORM |
| **Logs de autorización** | JSON estructurado | 7 años | KIZUSHI WORM |
| **Consentimientos** | JSON + ZKP proof | Permanente (hasta revocación + 7 años) | KIZUSHI WORM |
| **Decisiones de IA** | JSON + model version + explanation | 7 años | KIZUSHI WORM |
| **Transacciones financieras** | JSON + firma PQC | 10 años | KIZUSHI WORM |
| **Expedientes legales** | JSON + firma PQC + LTV | Permanente | KIZUSHI WORM |
| **Certificados sanitarios** | VC (W3C) + firma PQC + LTV | 20 años | KIZUSHI WORM |
| **Evidencia forense** | JSON + hash chain + firma PQC | Permanente | KIZUSHI WORM |
| **Reportes de auditoría** | PDF + firma PQC | 10 años | KIZUSHI WORM |
| **Políticas y procedimientos** | Markdown + version control | Vigente + 7 años | Git + KIZUSHI |

### 5.3. Proceso de Auditoría

```plantuml
@startuml Audit_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Proceso de Auditoría — HAYATE (疾風)

start

:Planificación de auditoría\n(alcance, período, regulaciones);

:Notificación a stakeholders\n(equipos técnicos, legal, DPO);

:Recopilación de evidencias\n(KIZUSHI WORM + documentación);

:Revisión de evidencias\n(por auditores internos/externos);

if (¿No-conformidades?) then (Sí)
    :Clasificación\n(Crítica, Mayor, Menor, Observación);
    :Plan de acción correctiva\n(con responsables y plazos);
    :Implementación de correcciones;
    :Verificación de efectividad;
else (No)
    :Emisión de certificado\n(o renovación);
endif

:Reporte final de auditoría\n(firma PQC + LTV);

:Archivo en KIZUSHI WORM\n(retención según regulación);

stop

@enduml
```

---

## 6. Roles y Responsabilidades

### 6.1. Organigrama de Compliance

```plantuml
@startuml Compliance_Org_Chart
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Organigrama de Compliance — HAYATE (疾風)

rectangle "Board of Directors" as Board {
    rectangle "Compliance Committee" as CompCommittee
}

rectangle "CEO" as CEO

rectangle "CISO\n(Chief Information Security Officer)" as CISO
rectangle "DPO\n(Data Protection Officer)" as DPO
rectangle "Chief Compliance Officer" as CCO
rectangle "AI Ethics Board" as AIEthics

rectangle "Security Operations" as SecOps
rectangle "Privacy Team" as PrivacyTeam
rectangle "Compliance Analysts" as ComplianceAnalysts
rectangle "Motor Owners" as MotorOwners
rectangle "Legal Counsel" as Legal

Board --> CompCommittee
CompCommittee --> CEO
CEO --> CISO
CEO --> DPO
CEO --> CCO
CEO --> AIEthics

CISO --> SecOps
DPO --> PrivacyTeam
CCO --> ComplianceAnalysts
AIEthics --> MotorOwners
Legal --> CCO

note right of CISO
  Responsable de seguridad
  de la información, ISO 27001,
  SOC 2, NIST PQC
end note

note right of DPO
  Responsable de privacidad,
  GDPR, Ley 25.326, LGPD,
  CCPA
end note

note right of CCO
  Responsable de compliance
  general, PCI-DSS, AML/KYB,
  FEI Regulations
end note

note right of AIEthics
  Responsable de ética de IA,
  AI Act, fairness,
  explainability
end note

@enduml
```

### 6.2. Matriz RACI de Compliance

| Actividad | CEO | CISO | DPO | CCO | AIEthics | Motor Owners | Legal |
|-----------|-----|------|-----|-----|----------|--------------|-------|
| **Definir política de seguridad** | A | R | C | C | I | I | C |
| **Gestionar consentimiento** | I | C | R | C | I | A | C |
| **Auditoría de IA** | I | C | C | C | R | A | C |
| **Respuesta a incidentes** | A | R | C | C | I | C | C |
| **Notificación de brechas** | A | C | R | C | I | I | R |
| **Certificación ISO 27001** | A | R | C | C | I | C | C |
| **Certificación SOC 2** | A | R | C | C | I | C | C |
| **Certificación PCI-DSS** | A | C | I | R | I | C | C |
| **Compliance AI Act** | A | C | C | C | R | A | C |
| **Compliance GDPR** | A | C | R | C | I | C | C |
| **Compliance FEI** | I | C | I | R | I | A | C |
| **Gestión de evidencias** | I | A | A | A | I | R | I |
| **Capacitación en compliance** | I | C | C | R | C | A | I |

**RACI Legend**: R = Responsible, A = Accountable, C = Consulted, I = Informed

### 6.3. Requisitos de Competencia

| Rol | Requisitos Mínimos | Certificaciones Recomendadas | Experiencia |
|-----|-------------------|------------------------------|-------------|
| **CISO** | Máster en Ciberseguridad | CISSP, CISM, ISO 27001 LA | 10+ años en seguridad |
| **DPO** | Máster en Privacidad/Derecho | CIPP/E, CIPM, FIP | 7+ años en privacidad |
| **CCO** | Máster en Compliance/Derecho | CRCM, CCEP, CAMS | 7+ años en compliance |
| **AI Ethics Lead** | PhD en IA/Ética | AIGP, IEEE Certifications | 5+ años en IA ética |
| **Security Analyst** | Grado en Informática | Security+, CEH, OSCP | 3+ años en seguridad |
| **Privacy Analyst** | Grado en Derecho/Informática | CIPP, CIPM | 3+ años en privacidad |
| **Compliance Analyst** | Grado en Derecho/Administración | CRCM, CAMS | 3+ años en compliance |
| **Motor Owner** | Grado en Informática | Domain-specific certs | 5+ años en dominio |

---

## 7. Gestión de Brechas y No-Conformidades

### 7.1. Clasificación de No-Conformidades

| Nivel | Descripción | Plazo de Corrección | Ejemplos |
|-------|-------------|---------------------|----------|
| **Crítica** | Violación de regulación con impacto legal/financiero inmediato | 24 horas | Brecha de datos personales, exposición de denunciantes, fallo de PQC |
| **Mayor** | Incumplimiento significativo de controles | 30 días | Falta de consentimiento válido, logs incompletos, controles de acceso débiles |
| **Menor** | Desviación menor de procedimientos | 90 días | Documentación incompleta, capacitación pendiente, métricas faltantes |
| **Observación** | Oportunidad de mejora | 180 días | Mejores prácticas no implementadas, optimizaciones posibles |

### 7.2. Proceso de Gestión de No-Conformidades

```plantuml
@startuml NonConformity_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Proceso de Gestión de No-Conformidades — HAYATE (疾風)

start

:Detección de no-conformidad\n(auditoría, monitoreo, reporte);

:Registro en sistema\n(KIZUSHI con firma PQC);

:Clasificación\n(Crítica, Mayor, Menor, Observación);

if (Nivel Crítico?) then (Sí)
    :Activar equipo de crisis\n(CISO, DPO, Legal, CEO);
    :Notificar a autoridades\n(según regulación);
else (No)
    :Asignar a responsable\n(Motor Owner);
endif

:Análisis de causa raíz\n(5 Whys, Fishbone);

:Plan de acción correctiva\n(con responsable y plazo);

:Implementación de correcciones;

:Verificación de efectividad\n(auditoría de seguimiento);

:Cierre de no-conformidad\n(documentación en KIZUSHI);

:Lecciones aprendidas\n(actualización de controles);

stop

@enduml
```

### 7.3. Métricas de Compliance

| Métrica | Objetivo | Frecuencia de Medición | Responsable |
|---------|----------|------------------------|-------------|
| **% de controles implementados** | > 95% | Trimestral | CISO, DPO, CCO |
| **% de no-conformidades cerradas en plazo** | > 90% | Mensual | CCO |
| **Tiempo promedio de detección de brechas** | < 1 hora | Continuo | CISO |
| **Tiempo promedio de respuesta a incidentes** | < 4 horas | Por incidente | CISO |
| **% de empleados capacitados en compliance** | 100% | Anual | CCO |
| **Número de brechas de datos** | 0 | Continuo | DPO |
| **% de modelos de IA auditados** | 100% | Semestral | AIEthics |
| **Satisfacción de auditores externos** | > 4.5/5 | Por auditoría | CCO |
| **Costo de no-conformidad** | < 1% revenue | Anual | CFO, CCO |
| **Madurez de compliance (CMMI)** | Nivel 4 (Gestionado) | Anual | CCO |

---

## 8. ADRs de Compliance

### 8.1. ADR-COMP-001: Compliance by Design con Controles Automatizados

- **Estado**: Aceptado
- **Contexto**: El compliance manual es propenso a errores y no escala; se necesita automatización.
- **Decisión**: Implementar controles de compliance automatizados en el código (policy as code, automated testing, continuous compliance monitoring).
- **Consecuencias**:
  - ✅ Reducción de errores humanos
  - ✅ Escalabilidad del compliance
  - ✅ Evidencia automática para auditorías
  - ⚠️ Complejidad de implementación inicial
  - ⚠️ Requiere mantenimiento de reglas automatizadas
  - ⚠️ Posibles falsos positivos en detección

### 8.2. ADR-COMP-002: Evidencias Criptográficas con PQC + LTV para Validez Legal

- **Estado**: Aceptado
- **Contexto**: Las evidencias de compliance deben mantener validez legal por 20+ años para auditorías futuras y litigios.
- **Decisión**: Todas las evidencias críticas se sellan con firma híbrida PQC (Ed25519 + ML-DSA) y Long-Term Validation (LTV RFC 3126) en KIZUSHI WORM.
- **Consecuencias**:
  - ✅ Validez legal 20+ años garantizada
  - ✅ Resistencia a ataques cuánticos futuros
  - ✅ Cumplimiento de normativas de retención legal
  - ⚠️ Costo adicional de almacenamiento LTV
  - ⚠️ Complejidad de gestión de archivos de validación
  - ⚠️ Requiere renovación periódica de certificados

### 8.3. ADR-COMP-003: DPO Independiente con Reporte Directo al Board

- **Estado**: Aceptado
- **Contexto**: GDPR y otras regulaciones requieren un DPO independiente con autoridad para tomar decisiones de privacidad.
- **Decisión**: Designar DPO con reporte directo al Compliance Committee del Board, independencia operativa y presupuesto propio.
- **Consecuencias**:
  - ✅ Cumplimiento de requisitos regulatorios
  - ✅ Independencia en decisiones de privacidad
  - ✅ Autoridad para detener tratamientos de datos
  - ⚠️ Costo de posición senior
  - ⚠️ Posibles conflictos con objetivos de negocio
  - ⚠️ Requiere capacitación continua en regulaciones

### 8.4. ADR-COMP-004: AI Ethics Board para Supervisión de Modelos de IA

- **Estado**: Aceptado
- **Contexto**: AI Act requiere supervisión humana y evaluación de riesgos para sistemas de IA de alto riesgo.
- **Decisión**: Crear AI Ethics Board multidisciplinario (ética, legal, técnico, dominio) para revisar modelos de IA antes de deployment.
- **Consecuencias**:
  - ✅ Cumplimiento de AI Act
  - ✅ Evaluación ética de modelos
  - ✅ Detección de sesgos y riesgos
  - ⚠️ Tiempo adicional para deployment de modelos
  - ⚠️ Costo de board multidisciplinario
  - ⚠️ Requiere procesos de revisión documentados

### 8.5. ADR-COMP-005: Continuous Compliance Monitoring con AIOps

- **Estado**: Aceptado
- **Contexto**: El compliance puntual (auditorías anuales) no es suficiente; se necesita monitoreo continuo.
- **Decisión**: Implementar AIOps para monitoreo continuo de controles de compliance, con alertas automáticas ante desviaciones.
- **Consecuencias**:
  - ✅ Detección temprana de no-conformidades
  - ✅ Reducción de riesgo de auditorías fallidas
  - ✅ Evidencia continua para reguladores
  - ⚠️ Complejidad de implementación de AIOps
  - ⚠️ Posibles alertas excesivas (fatiga)
  - ⚠️ Requiere tuning continuo de modelos

### 8.6. ADR-COMP-006: Privacy-Enhancing Technologies (PETs) como Estándar

- **Estado**: Aceptado
- **Contexto**: La privacidad no puede depender solo de controles organizativos; se necesitan tecnologías que la garanticen.
- **Decisión**: Adoptar PETs (ZKP, Confidential Computing, Federated Learning, Differential Privacy) como estándar para datos sensibles.
- **Consecuencias**:
  - ✅ Privacidad garantizada criptográficamente
  - ✅ Cumplimiento de privacy by design
  - ✅ Diferenciador competitivo
  - ⚠️ Complejidad criptográfica alta
  - ⚠️ Overhead computacional
  - ⚠️ Requiere expertise especializado

### 8.7. ADR-COMP-007: Global Compliance Framework con Adaptaciones Locales

- **Estado**: Aceptado
- **Contexto**: HAYATE opera en múltiples jurisdicciones con regulaciones diferentes; se necesita un framework global con adaptaciones locales.
- **Decisión**: Implementar framework de compliance global (basado en GDPR como estándar más estricto) con módulos de adaptación local por jurisdicción.
- **Consecuencias**:
  - ✅ Consistencia global de compliance
  - ✅ Adaptación eficiente a regulaciones locales
  - ✅ Reducción de complejidad operativa
  - ⚠️ Requiere expertise legal multi-jurisdiccional
  - ⚠️ Costo de mantenimiento de adaptaciones locales
  - ⚠️ Posibles conflictos entre regulaciones

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Modelo de amenazas |
| **HAYATE-SHUGO Integration Contract** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Data Strategy** | `00_Global/C_Seguridad_Datos/Data_Strategy.md` | Estrategia de datos |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **Privacy and Consent Framework** | `00_Global/G_Gobierno_Documental/10_Privacy_Retention_and_Consent_Framework.md` | Marco de privacidad |
| **Product Vision** | `00_Global/A_Fundacionales/Product_Vision.md` | Visión del producto |
| **System Architecture Overview** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. Regulaciones y Estándares Externos

| Regulación/Estándar | Organización | URL | Versión |
|---------------------|--------------|-----|---------|
| **GDPR** | UE | https://gdpr.eu/ | 2016/679 |
| **AI Act** | UE | https://artificialintelligenceact.eu/ | 2024 |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | 2000 |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | 1954 |
| **LGPD** | Brasil | http://www.planalto.gov.br/ | 13.709/2018 |
| **CCPA/CPRA** | California | https://oag.ca.gov/privacy/ccpa | 2020 |
| **ISO 27001** | ISO | https://www.iso.org/iso-27001 | 2022 |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | 2017 |
| **NIST PQC** | NIST | https://csrc.nist.gov/pqc | FIPS 203, 204, 205 (2024) |
| **PCI-DSS** | PCI SSC | https://www.pcisecuritystandards.org/ | 4.0 |
| **FHIR R4** | HL7 | http://hl7.org/fhir/R4/ | 4.0 |
| **W3C VC** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | 2.0 |
| **W3C DID** | W3C | https://www.w3.org/TR/did-core/ | 1.0 |
| **eIDAS 2.0** | UE | https://digital-strategy.ec.europa.eu/ | 2024 |
| **FEI Regulations** | FEI | https://inside.fei.org/ | 2024 |
| **OIE Standards** | OIE | https://www.woah.org/ | 2024 |

### 9.3. Herramientas de Compliance Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **GRC Platform** | OneTrust, ServiceNow GRC | Gestión de riesgos y compliance |
| **Privacy Management** | OneTrust Privacy, BigID | Gestión de privacidad y DSAR |
| **Consent Management** | OneTrust Consent, Cookiebot | Gestión de consentimientos |
| **Data Discovery** | BigID, Varonis | Descubrimiento y clasificación de datos |
| **Policy Management** | ServiceNow, PolicyTech | Gestión de políticas |
| **Audit Management** | ServiceNow, AuditBoard | Gestión de auditorías |
| **Incident Management** | ServiceNow, Jira Service Management | Gestión de incidentes |
| **Compliance Monitoring** | Drata, Vanta, Secureframe | Monitoreo continuo de compliance |
| **AI Governance** | IBM AI Governance, Google Vertex AI | Gobernanza de modelos de IA |
| **Risk Assessment** | RiskLens, FAIR | Evaluación cuantitativa de riesgos |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del marco de cumplimiento normativo |

---

## 📎 Anexos

- **Anexo A:** Política de Seguridad de la Información (`00_Global/C_Seguridad_Datos/Security_Policy.md`)
- **Anexo B:** Política de Privacidad (`00_Global/C_Seguridad_Datos/Privacy_Policy.md`)
- **Anexo C:** Política de Uso de IA (`00_Global/C_Seguridad_Datos/AI_Policy.md`)
- **Anexo D:** Plan de Respuesta a Incidentes (`00_Global/C_Seguridad_Datos/Incident_Response_Plan.md`)
- **Anexo E:** Procedimiento de Gestión de Consentimientos (`00_Global/C_Seguridad_Datos/Consent_Management_Procedure.md`)
- **Anexo F:** Procedimiento de DSAR (Data Subject Access Request) (`00_Global/C_Seguridad_Datos/DSAR_Procedure.md`)
- **Anexo G:** Procedimiento de Breach Notification (`00_Global/C_Seguridad_Datos/Breach_Notification_Procedure.md`)
- **Anexo H:** Matriz de Riesgos de Compliance (`00_Global/C_Seguridad_Datos/Compliance_Risk_Matrix.xlsx`)
- **Anexo I:** Calendario de Auditorías (`00_Global/C_Seguridad_Datos/Audit_Calendar.xlsx`)
- **Anexo J:** Registro de No-Conformidades (`00_Global/C_Seguridad_Datos/NonConformity_Register.xlsx`)

---

<div align="center">
<i>疾風 — "Viento veloz" — El compliance como pilar de confianza en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚠️ Este documento contiene información sensible de compliance. Acceso restringido.</i>
</div>