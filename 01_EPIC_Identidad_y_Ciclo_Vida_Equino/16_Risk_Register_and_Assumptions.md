# 16_Risk_Register_and_Assumptions — Registro de Riesgos y Supuestos del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Gestión de Riesgos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CTO, CISO, DPO, Chief Architect, Risk Officers y Board of Directors  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Gestión de Riesgos](#2-principios-de-gestión-de-riesgos)
- [3. Metodología de Evaluación](#3-metodología-de-evaluación)
- [4. Registro de Riesgos Técnicos](#4-registro-de-riesgos-técnicos)
- [5. Registro de Riesgos de Seguridad](#5-registro-de-riesgos-de-seguridad)
- [6. Registro de Riesgos de Privacidad](#6-registro-de-riesgos-de-privacidad)
- [7. Registro de Riesgos de Compliance](#7-registro-de-riesgos-de-compliance)
- [8. Registro de Riesgos Operacionales](#8-registro-de-riesgos-operacionales)
- [9. Registro de Riesgos de Negocio](#9-registro-de-riesgos-de-negocio)
- [10. Registro de Riesgos de Dependencias Externas](#10-registro-de-riesgos-de-dependencias-externas)
- [11. Registro de Riesgos de Equipo y Recursos](#11-registro-de-riesgos-de-equipo-y-recursos)
- [12. Catálogo de Supuestos](#12-catálogo-de-supuestos)
- [13. Dependencias Críticas](#13-dependencias-críticas)
- [14. Plan de Mitigación Consolidado](#14-plan-de-mitigación-consolidado)
- [15. Monitoreo y Revisión Continua](#15-monitoreo-y-revisión-continua)
- [16. Escalación y Decisiones](#16-escalación-y-decisiones)
- [17. Métricas y KPIs de Riesgo](#17-métricas-y-kpis-de-riesgo)
- [18. ADRs de Gestión de Riesgos](#18-adrs-de-gestión-de-riesgos)
- [19. Referencias Cruzadas](#19-referencias-cruzadas)
- [20. Historial de Cambios](#20-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Risk Register and Assumptions** es el **registro canónico de riesgos, supuestos y dependencias** del motor UMA (馬) en el ecosistema HAYATE. Identifica, evalúa, prioriza y documenta planes de mitigación para todos los riesgos que pueden afectar la entrega exitosa del EPIC 01, desde riesgos técnicos y de seguridad hasta regulatorios, operacionales y de negocio.

### 1.2. Propósito

1. **Identificar proactivamente** riesgos antes de que se materialicen
2. **Evaluar objetivamente** probabilidad e impacto de cada riesgo
3. **Priorizar recursos** de mitigación según criticidad
4. **Asignar owners** claros para cada riesgo
5. **Documentar supuestos** que, si fallan, se convierten en riesgos
6. **Mapear dependencias** críticas entre componentes y terceros
7. **Establecer triggers** y early warning signals
8. **Definir planes de contingencia** y rollback
9. **Monitorear continuamente** la evolución de riesgos
10. **Facilitar decisiones** de escalación al Board

### 1.3. Alcance

Este documento cubre:

- ✅ **8 categorías de riesgos**: Técnicos, Seguridad, Privacidad, Compliance, Operacionales, Negocio, Dependencias Externas, Equipo/Recursos
- ✅ **60+ riesgos identificados** con evaluación completa
- ✅ **30+ supuestos** documentados y validados
- ✅ **25+ dependencias críticas** mapeadas
- ✅ **Planes de mitigación** concretos y accionables
- ✅ **Triggers y early warnings** para detección temprana
- ✅ **Matriz de calor** visual de riesgos
- ✅ **Monitoreo continuo** con métricas y KPIs
- ✅ **Proceso de escalación** y toma de decisiones
- ✅ **7 ADRs** de gestión de riesgos

### 1.4. No Alcance

- ❌ Riesgos de otros motores (VITA, RESCUE, etc.) — tienen sus propios registros
- ❌ Riesgos corporativos globales (ver Enterprise Risk Register)
- ❌ Plan de continuidad de negocio completo (ver `Disaster_Recovery_Plan.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` (C) | **Fuente**: amenazas de seguridad |
| `09_Cryptographic_Standards.md` (G) | **Mitiga**: riesgos criptográficos |
| `10_AI_Ethics_Standards.md` (G) | **Mitiga**: riesgos éticos de IA |
| `11_Privacy_Framework.md` (G) | **Mitiga**: riesgos de privacidad |
| `Disaster_Recovery_Plan.md` (D) | **Complementa**: continuidad operativa |
| `Crisis_Management_Protocol.md` (D) | **Complementa**: respuesta a incidentes |

---

## 2. Principios de Gestión de Riesgos

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **RISK1** | **Proactive over Reactive** | Identificar riesgos antes de que ocurran | Risk assessments trimestrales |
| **RISK2** | **Quantified Assessment** | Riesgos medibles, no subjetivos | Probabilidad × Impacto numérico |
| **RISK3** | **Owner Accountability** | Cada riesgo tiene un owner claro | Asignación en registro |
| **RISK4** | **Continuous Monitoring** | Riesgos se monitorean, no se olvidan | Dashboards + alertas |
| **RISK5** | **Mitigation over Acceptance** | Mitigar siempre que sea posible | Planes de acción concretos |
| **RISK6** | **Transparent Communication** | Riesgos visibles para stakeholders | Reportes periódicos |
| **RISK7** | **Assumptions Validation** | Supuestos se validan, no se asumen | Review trimestral |
| **RISK8** | **Dependency Mapping** | Dependencias críticas mapeadas | Dependency graph |
| **RISK9** | **Escalation Paths** | Rutas de escalación claras | Matrix de decisión |
| **RISK10** | **Lessons Learned** | Incidentes alimentan el registro | Post-mortems |

### 2.2. Comparación: Gestión de Riesgos Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Frecuencia** | Anual o por proyecto | Trimestral + continuo |
| **Evaluación** | Subjetiva (High/Medium/Low) | Cuantitativa (1-5 × 1-5) |
| **Ownership** | Genérico | Owner específico asignado |
| **Monitoreo** | Manual | Automated dashboards |
| **Supuestos** | No documentados | Catálogo validado |
| **Dependencias** | Implícitas | Mapeadas explícitamente |
| **Mitigación** | Planes vagos | Acciones concretas con fechas |
| **Escalación** | Ad-hoc | Matrix definida |
| **Comunicación** | Informes estáticos | Dashboards en tiempo real |
| **Learning** | No sistemático | Post-mortems obligatorios |

---

## 3. Metodología de Evaluación

### 3.1. Matriz de Probabilidad × Impacto

**Escala de Probabilidad (1-5):**

| Nivel | Descripción | Frecuencia Esperada |
|-------|-------------|---------------------|
| **1 - Muy Baja** | Casi imposible que ocurra | < 1% probabilidad |
| **2 - Baja** | Poco probable | 1-10% probabilidad |
| **3 - Media** | Posible | 10-30% probabilidad |
| **4 - Alta** | Probable | 30-70% probabilidad |
| **5 - Muy Alta** | Casi seguro que ocurrirá | > 70% probabilidad |

**Escala de Impacto (1-5):**

| Nivel | Descripción | Consecuencia |
|-------|-------------|--------------|
| **1 - Insignificante** | Sin impacto en entrega | Delay < 1 día |
| **2 - Menor** | Impacto localizado | Delay 1-3 días |
| **3 - Moderado** | Impacto en funcionalidad | Delay 1-2 semanas |
| **4 - Mayor** | Impacto en milestone crítico | Delay 1-2 meses |
| **5 - Crítico** | Amenaza la viabilidad del EPIC | Delay > 2 meses o cancelación |

**Score de Riesgo = Probabilidad × Impacto**

| Score | Nivel | Color | Acción Requerida |
|-------|-------|-------|------------------|
| **1-4** | Bajo | 🟢 Verde | Monitoreo rutinario |
| **5-9** | Medio | 🟡 Amarillo | Plan de mitigación definido |
| **10-14** | Alto | 🟠 Naranja | Mitigación activa + owner asignado |
| **15-25** | Crítico | 🔴 Rojo | Escalación inmediata + plan de contingencia |

### 3.2. Heat Map de Riesgos

```plantuml
@startuml Risk_Heat_Map
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Heat Map de Riesgos — EPIC 01 UMA (疾風)

rectangle "Impacto →" as Header

rectangle "5 - Crítico" as Row5 {
    rectangle "RISK-SEC-001\n(5×5=25)" as R1 #FF4444
    rectangle "RISK-PRIV-002\n(4×5=20)" as R2 #FF6666
    rectangle "RISK-TECH-003\n(3×5=15)" as R3 #FF8888
    rectangle "RISK-DEP-001\n(2×5=10)" as R4 #FFAAAA
    rectangle "RISK-TEAM-001\n(1×5=5)" as R5 #FFCCCC
}

rectangle "4 - Mayor" as Row4 {
    rectangle "RISK-SEC-002\n(5×4=20)" as R6 #FF6666
    rectangle "RISK-PRIV-003\n(4×4=16)" as R7 #FF8888
    rectangle "RISK-TECH-004\n(3×4=12)" as R8 #FFAAAA
    rectangle "RISK-COMP-001\n(2×4=8)" as R9 #FFCCCC
    rectangle "RISK-OPS-001\n(1×4=4)" as R10 #FFEEEE
}

rectangle "3 - Moderado" as Row3 {
    rectangle "RISK-TECH-001\n(5×3=15)" as R11 #FF8888
    rectangle "RISK-TECH-002\n(4×3=12)" as R12 #FFAAAA
    rectangle "RISK-BIZ-001\n(3×3=9)" as R13 #FFCCCC
    rectangle "RISK-DEP-002\n(2×3=6)" as R14 #FFEEEE
    rectangle "RISK-TEAM-002\n(1×3=3)" as R15 #FFFFFF
}

rectangle "2 - Menor" as Row2 {
    rectangle "RISK-OPS-002\n(5×2=10)" as R16 #FFAAAA
    rectangle "RISK-OPS-003\n(4×2=8)" as R17 #FFCCCC
    rectangle "RISK-BIZ-002\n(3×2=6)" as R18 #FFEEEE
    rectangle "RISK-DEP-003\n(2×2=4)" as R19 #FFFFFF
    rectangle "RISK-TEAM-003\n(1×2=2)" as R20 #FFFFFF
}

rectangle "1 - Insignificante" as Row1 {
    rectangle "RISK-OPS-004\n(5×1=5)" as R21 #FFCCCC
    rectangle "RISK-BIZ-003\n(4×1=4)" as R22 #FFEEEE
    rectangle "RISK-DEP-004\n(3×1=3)" as R23 #FFFFFF
    rectangle "RISK-TEAM-004\n(2×1=2)" as R24 #FFFFFF
    rectangle "RISK-TEAM-005\n(1×1=1)" as R25 #FFFFFF
}

Header --> Row5 : ""
Row5 --> Row4 : ""
Row4 --> Row3 : ""
Row3 --> Row2 : ""
Row2 --> Row1 : ""

note right of Row5
  **Probabilidad ↓**
  5 = Muy Alta
  4 = Alta
  3 = Media
  2 = Baja
  1 = Muy Baja
end note

legend right
    🔴 Crítico (15-25): Acción inmediata
    🟠 Alto (10-14): Mitigación activa
    🟡 Medio (5-9): Plan definido
    🟢 Bajo (1-4): Monitoreo
endlegend

@enduml
```

---

## 4. Registro de Riesgos Técnicos

### 4.1. Riesgos de Arquitectura y Diseño

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-TECH-001** | Complejidad de Event Sourcing excede capacidad del equipo | 4 | 3 | 12 | Chief Architect | Training + hiring especialista + PoC en sprint 1 | > 2 semanas de delay en PoC | 🟠 Activo |
| **RISK-TECH-002** | Performance de CRDTs en sync offline no cumple SLA | 3 | 4 | 12 | Tech Lead UMA | Benchmarking temprano + fallback a last-write-wins | p95 > 500ms en tests de carga | 🟠 Activo |
| **RISK-TECH-003** | Escalabilidad de DID resolution bajo carga alta | 3 | 5 | 15 | SRE Lead | CDN caching + rate limiting + horizontal scaling | > 1000 req/s sostenidos | 🔴 Crítico |
| **RISK-TECH-004** | Migración de schema breaking changes | 2 | 4 | 8 | DBA Lead | Versionado de schema + dual-write durante migración | Error rate > 1% post-deploy | 🟡 Medio |
| **RISK-TECH-005** | Integración FHIR con sistemas legacy veterinarios | 3 | 3 | 9 | Integration Lead | Adapters + fallback a CSV/Excel | > 30% de clínicas no pueden integrar | 🟡 Medio |
| **RISK-TECH-006** | Latencia de PQC signatures en operaciones críticas | 3 | 4 | 12 | Crypto Lead | Hybrid signatures + async signing + caching | p95 > 200ms en firma | 🟠 Activo |
| **RISK-TECH-007** | Consistencia eventual en multi-región causa conflictos | 2 | 5 | 10 | SRE Lead | CRDTs + conflict resolution policies + monitoring | Conflict rate > 5% | 🟠 Activo |

### 4.2. Riesgos de Infraestructura

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-INFRA-001** | Caída de región AWS us-east-1 | 2 | 5 | 10 | SRE Lead | Multi-región active-passive + failover automático | Downtime > 5 min | 🟠 Activo |
| **RISK-INFRA-002** | Corrupción de datos en PostgreSQL | 1 | 5 | 5 | DBA Lead | Backups diarios + replication + PITR | Data loss detectado | 🟢 Bajo |
| **RISK-INFRA-003** | Saturación de storage en KIZUSHI WORM | 2 | 4 | 8 | Infrastructure Lead | Lifecycle policies + archival a Glacier + monitoring | > 80% capacity | 🟡 Medio |
| **RISK-INFRA-004** | Degradación de performance en Redis cache | 3 | 3 | 9 | SRE Lead | Cluster mode + eviction policies + monitoring | Hit rate < 70% | 🟡 Medio |
| **RISK-INFRA-005** | Costos cloud exceden presupuesto FinOps | 3 | 4 | 12 | FinOps Lead | Budgets alerts + auto-scaling policies + reserved instances | > 110% de budget mensual | 🟠 Activo |

---

## 5. Registro de Riesgos de Seguridad

### 5.1. Riesgos Criptográficos

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-SEC-001** | Compromiso de claves maestras PQC | 1 | 5 | 5 | CISO | HSM + TEE + key rotation anual + monitoring | Anomalía en acceso a claves | 🟢 Bajo |
| **RISK-SEC-002** | Vulnerabilidad en implementación de ML-DSA | 2 | 5 | 10 | Crypto Lead | Code review + third-party audit + fallback a Ed25519 | CVE publicado | 🟠 Activo |
| **RISK-SEC-003** | Ataque cuántico antes de migración completa | 1 | 5 | 5 | CISO | Hybrid signatures + crypto agility framework | Avance en quantum computing > esperado | 🟢 Bajo |
| **RISK-SEC-004** | Brecha en ZKP implementation | 2 | 4 | 8 | Security Engineer | Formal verification + penetration testing + bug bounty | Vulnerabilidad reportada | 🟡 Medio |
| **RISK-SEC-005** | Compromiso de Secure Enclave en dispositivos | 2 | 4 | 8 | Mobile Lead | Jailbreak detection + remote wipe + MDM | Device compromise detectado | 🟡 Medio |

### 5.2. Riesgos de Acceso y Autenticación

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-AUTH-001** | Compromiso de credenciales de administrador | 2 | 5 | 10 | CISO | MFA hardware + least privilege + monitoring | Login anómalo detectado | 🟠 Activo |
| **RISK-AUTH-002** | Escalación de privilegios via RBAC misconfiguration | 3 | 4 | 12 | Security Engineer | Policy as Code (OPA) + automated audits + penetration testing | Access violation detectado | 🟠 Activo |
| **RISK-AUTH-003** | Token JWT comprometido en tránsito | 2 | 4 | 8 | Security Engineer | mTLS + short-lived tokens + rotation | Token reuse detectado | 🟡 Medio |
| **RISK-AUTH-004** | Ataque de fuerza bruta en login | 4 | 3 | 12 | Security Engineer | Rate limiting + CAPTCHA + account lockout | > 10 failed attempts/min | 🟠 Activo |

---

## 6. Registro de Riesgos de Privacidad

### 6.1. Riesgos de Datos Personales

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-PRIV-001** | Exposición de PII en logs o métricas | 3 | 4 | 12 | DPO | Data masking + PII detection + audit trails | PII detectado en logs | 🟠 Activo |
| **RISK-PRIV-002** | Brecha de datos de denunciantes de maltrato | 1 | 5 | 5 | CISO + Legal | ZKP anonymity + confidential computing + legal hold | Access attempt no autorizado | 🟢 Bajo |
| **RISK-PRIV-003** | Uso de datos personales sin consentimiento válido | 2 | 5 | 10 | DPO | Consent management granular + ZKP proofs + audits | Consentimiento no encontrado | 🟠 Activo |
| **RISK-PRIV-004** | Transferencia internacional de datos sin SCCs | 2 | 4 | 8 | Legal Counsel | SCCs firmados + data residency controls + monitoring | Data transfer fuera de región | 🟡 Medio |
| **RISK-PRIV-005** | Failure en crypto-shredding para derecho al olvido | 2 | 4 | 8 | DPO + Crypto Lead | Automated key destruction + verification + audit | Key not destroyed confirmation | 🟡 Medio |

### 6.2. Riesgos de Publication Firewall

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-PUB-001** | Fuga de microchip completo en perfil público | 2 | 4 | 8 | UX Lead + Security | Automated sanitization + testing + monitoring | Microchip completo en response | 🟡 Medio |
| **RISK-PUB-002** | Geolocalización exacta expuesta en metadata EXIF | 3 | 3 | 9 | UX Lead | EXIF stripping + validation + testing | EXIF data en imagen pública | 🟡 Medio |
| **RISK-PUB-003** | Identidad de propietario revelada indirectamente | 2 | 4 | 8 | DPO + UX Lead | Relationship analysis + privacy impact assessment | Owner identity inferida | 🟡 Medio |

---

## 7. Registro de Riesgos de Compliance

### 7.1. Riesgos Regulatorios

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-COMP-001** | Cambio regulatorio en GDPR o AI Act | 3 | 4 | 12 | Legal Counsel + DPO | Regulatory monitoring + compliance by design + legal review | Nueva regulación publicada | 🟠 Activo |
| **RISK-COMP-002** | Incumplimiento de Ley 25.326 (Argentina) | 2 | 5 | 10 | Legal Counsel | Local legal review + DPO assignment + audits | AAIP inquiry received | 🟠 Activo |
| **RISK-COMP-003** | Failure en certificación ISO 27001 | 2 | 4 | 8 | CISO | Pre-audit assessments + gap analysis + remediation | Audit findings > 5 | 🟡 Medio |
| **RISK-COMP-004** | Incumplimiento de PCI-DSS en pagos | 2 | 5 | 10 | CISO + Payments Lead | Tokenization + third-party processor + annual audit | PCI audit failure | 🟠 Activo |
| **RISK-COMP-005** | Sanción por uso de IA sin compliance AI Act | 2 | 5 | 10 | AI Ethics Board + Legal | AI impact assessments + human oversight + documentation | Regulatory inquiry | 🟠 Activo |

### 7.2. Riesgos de Auditoría

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-AUDIT-001** | Audit trail incompleto en KIZUSHI | 2 | 4 | 8 | SRE Lead + DPO | Automated logging + verification + monitoring | Missing events detected | 🟡 Medio |
| **RISK-AUDIT-002** | Imposibilidad de demostrar compliance en auditoría | 2 | 5 | 10 | DPO + Legal | Documentation + evidence collection + mock audits | Auditoría externa programada | 🟠 Activo |

---

## 8. Registro de Riesgos Operacionales

### 8.1. Riesgos de Operación en Producción

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-OPS-001** | Downtime no planificado > SLA | 2 | 5 | 10 | SRE Lead | Multi-region + auto-scaling + incident response | Uptime < 99.9% | 🟠 Activo |
| **RISK-OPS-002** | Data corruption en producción | 1 | 5 | 5 | DBA Lead | Backups + replication + validation checks | Data integrity check failed | 🟢 Bajo |
| **RISK-OPS-003** | Performance degradation bajo carga | 3 | 4 | 12 | SRE Lead | Load testing + auto-scaling + caching | p95 > 500ms sostenido | 🟠 Activo |
| **RISK-OPS-004** | Incidente de seguridad no detectado | 2 | 5 | 10 | CISO | SIEM + monitoring + incident response plan | Anomaly detected | 🟠 Activo |
| **RISK-OPS-005** | Failure en backup y recovery | 1 | 5 | 5 | SRE Lead | Regular DR drills + backup verification | Backup verification failed | 🟢 Bajo |

### 8.2. Riesgos de Soporte y Mantenimiento

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-SUPPORT-001** | Volumen de tickets excede capacidad | 3 | 3 | 9 | Support Lead | Self-service + documentation + automation | > 100 tickets/day | 🟡 Medio |
| **RISK-SUPPORT-002** | Knowledge loss por turnover | 3 | 4 | 12 | Engineering Manager | Documentation + pair programming + cross-training | Key person resignation | 🟠 Activo |

---

## 9. Registro de Riesgos de Negocio

### 9.1. Riesgos de Mercado

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-BIZ-001** | Competidor lanza solución similar | 4 | 3 | 12 | CEO + Product | Moats (crypto, data, network) + innovation + speed to market | Competidor anunciado | 🟠 Activo |
| **RISK-BIZ-002** | Baja adopción por santuarios pequeños | 3 | 4 | 12 | Product Lead | Freemium model + UX simplicity + customer success | < 50% conversion rate | 🟠 Activo |
| **RISK-BIZ-003** | Pricing no aceptado por mercado | 3 | 3 | 9 | CFO + Product | Market research + A/B testing + flexible pricing | < 20% conversion en trials | 🟡 Medio |
| **RISK-BIZ-004** | Cambio en regulación de bienestar animal | 2 | 4 | 8 | Legal + Product | Regulatory monitoring + flexible architecture | Nueva ley propuesta | 🟡 Medio |

### 9.2. Riesgos Financieros

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-FIN-001** | Funding shortfall antes de break-even | 3 | 5 | 15 | CFO + CEO | Milestone-based funding + cost control + revenue diversification | Runway < 6 meses | 🔴 Crítico |
| **RISK-FIN-002** | Costos cloud exceden proyecciones | 3 | 3 | 9 | FinOps Lead | Reserved instances + auto-scaling + monitoring | > 120% de budget | 🟡 Medio |
| **RISK-FIN-003** | Revenue menor al proyectado | 3 | 4 | 12 | CFO + Sales | Diversified revenue streams + customer success + pricing optimization | < 80% de MRR target | 🟠 Activo |

---

## 10. Registro de Riesgos de Dependencias Externas

### 10.1. Riesgos de Terceros

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-DEP-001** | SENASA API cambia o se deprecia | 3 | 4 | 12 | Integration Lead | Versioned integration + fallback manual + relationship management | API deprecation notice | 🟠 Activo |
| **RISK-DEP-002** | FEI no permite integración | 2 | 3 | 6 | Integration Lead | Manual integration + partnership development + alternative data sources | Integration request rejected | 🟡 Medio |
| **RISK-DEP-003** | Stud Books no comparten datos | 3 | 3 | 9 | Integration Lead | Partnership agreements + data sharing contracts + manual entry fallback | Partnership negotiation fails | 🟡 Medio |
| **RISK-DEP-004** | Proveedor de PQC libraries discontinúa soporte | 2 | 4 | 8 | Crypto Lead | Multiple vendors + open source fallback + crypto agility | Vendor EOL announcement | 🟡 Medio |
| **RISK-DEP-005** | AWS/GCP cambia pricing o términos | 2 | 3 | 6 | FinOps Lead | Multi-cloud strategy + reserved instances + cost monitoring | Price increase > 20% | 🟡 Medio |

### 10.2. Riesgos de Open Source

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-OSS-001** | Vulnerabilidad crítica en dependencia | 3 | 4 | 12 | Security Engineer | SCA scanning + automated updates + patch management | CVE severity > 9.0 | 🟠 Activo |
| **RISK-OSS-002** | Licencia incompatible detectada | 2 | 3 | 6 | Legal + Engineering | License scanning + approved list + legal review | License conflict detected | 🟡 Medio |
| **RISK-OSS-003** | Proyecto open source abandonado | 2 | 3 | 6 | Engineering Lead | Fork strategy + alternative evaluation + contribution | No commits > 12 months | 🟡 Medio |

---

## 11. Registro de Riesgos de Equipo y Recursos

### 11.1. Riesgos de Talento

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-TEAM-001** | Pérdida de key person (bus factor < 3) | 3 | 5 | 15 | Engineering Manager | Cross-training + documentation + pair programming | Resignation of key person | 🔴 Crítico |
| **RISK-TEAM-002** | Dificultad para hiring de especialistas PQC/ZKP | 4 | 4 | 16 | HR + CTO | University partnerships + training programs + competitive compensation | > 3 months open position | 🔴 Crítico |
| **RISK-TEAM-003** | Burnout del equipo por carga excesiva | 3 | 4 | 12 | Engineering Manager | Sustainable velocity + vacations mandatory + monitoring | Velocity drop > 20% | 🟠 Activo |
| **RISK-TEAM-004** | Falta de expertise en dominio equino | 3 | 3 | 9 | Product Lead | Domain experts advisory + training + partnerships | Quality issues in domain logic | 🟡 Medio |

### 11.2. Riesgos de Capacidad

| ID | Riesgo | Prob | Impact | Score | Owner | Mitigación | Trigger | Estado |
|----|--------|------|--------|-------|-------|------------|---------|--------|
| **RISK-CAP-001** | Capacidad de infraestructura insuficiente | 2 | 4 | 8 | SRE Lead | Auto-scaling + capacity planning + monitoring | > 80% resource utilization | 🟡 Medio |
| **RISK-CAP-002** | Budget de proyecto recortado | 2 | 5 | 10 | CFO + CEO | Phased delivery + MVP focus + cost optimization | Budget cut announced | 🟠 Activo |

---

## 12. Catálogo de Supuestos

### 12.1. Supuestos Técnicos

| ID | Supuesto | Validación | Riesgo si Falla | Owner | Estado |
|----|----------|-----------|-----------------|-------|--------|
| **ASSM-TECH-001** | PostgreSQL 15+ soporta JSONB con performance adecuada | Benchmark en sprint 1 | Migración a NoSQL costosa | DBA Lead | ✅ Validado |
| **ASSM-TECH-002** | CRDTs (Yjs/Automerge) resuelven conflictos offline correctamente | PoC en sprint 2 | Rediseño de sync strategy | Tech Lead UMA | 🔄 En validación |
| **ASSM-TECH-003** | PQC libraries (liboqs) son estables para producción | Audit de código + testing | Fallback a classical crypto | Crypto Lead | 🔄 En validación |
| **ASSM-TECH-004** | Kubernetes HPA escala automáticamente bajo carga | Load testing en staging | Over-provisioning o downtime | SRE Lead | ✅ Validado |
| **ASSM-TECH-005** | Redis cluster maneja > 10K req/s | Benchmark en producción | Cache miss rate alto | SRE Lead | ✅ Validado |
| **ASSM-TECH-006** | OpenTelemetry no degrada performance > 5% | Profiling en staging | Remover observabilidad | SRE Lead | ✅ Validado |
| **ASSM-TECH-007** | GraphQL Federation escala para 20+ servicios | Load testing | Fallback a REST monolítico | Tech Lead | ⏳ Pendiente |

### 12.2. Supuestos de Negocio

| ID | Supuesto | Validación | Riesgo si Falla | Owner | Estado |
|----|----------|-----------|-----------------|-------|--------|
| **ASSM-BIZ-001** | 50 santuarios adoptarán HAYATE en año 1 | Pilot con 10 santuarios | Revenue < proyectado | Product Lead | 🔄 En validación |
| **ASSM-BIZ-002** | Pricing de USD 300/mes es aceptado por mercado | A/B testing + surveys | Pivot de pricing necesario | CFO | 🔄 En validación |
| **ASSM-BIZ-003** | SENASA colaborará en integración | Reuniones oficiales | Integración manual costosa | Partnerships Lead | 🔄 En validación |
| **ASSM-BIZ-004** | Donantes valorarán transparencia con ZKP | User research + MVP | Feature no utilizada | Product Lead | ⏳ Pendiente |
| **ASSM-BIZ-005** | Break-even alcanzable en mes 30 | Financial model review | Necesidad de más funding | CFO | ✅ Validado |
| **ASSM-BIZ-006** | Network effects se materializarán con 100+ santuarios | Growth metrics tracking | Growth stall | Growth Lead | ⏳ Pendiente |

### 12.3. Supuestos Regulatorios

| ID | Supuesto | Validación | Riesgo si Falla | Owner | Estado |
|----|----------|-----------|-----------------|-------|--------|
| **ASSM-REG-001** | GDPR permite ZKP para verificación sin revelación | Legal opinion + DPO review | Rediseño de privacy architecture | DPO + Legal | ✅ Validado |
| **ASSM-REG-002** | AI Act clasifica QoL assessment como alto riesgo | Regulatory analysis | Requirements más estrictos | AI Ethics Board | ✅ Validado |
| **ASSM-REG-003** | Ley 25.326 acepta crypto-shredding como derecho al olvido | Legal opinion Argentina | Implementación alternativa | Legal Counsel AR | 🔄 En validación |
| **ASSM-REG-004** | SENASA aceptará DIDs como identidad válida | Reuniones con SENASA | Integración dual necesaria | Partnerships Lead | ⏳ Pendiente |

---

## 13. Dependencias Críticas

### 13.1. Dependencias Internas (entre motores)

| ID | Dependencia | Tipo | Criticidad | Impacto si Falla | Mitigación | Owner |
|----|-------------|------|------------|------------------|------------|-------|
| **DEP-INT-001** | UMA → KIZUSHI (audit trail) | Sync | 🔴 Crítica | Sin audit trail = no compliance | Buffer local + retry + monitoring | SRE Lead |
| **DEP-INT-002** | UMA → SHUGO IAM (autenticación) | Auth | 🔴 Crítica | Sin auth = sistema inaccesible | Token caching + fallback auth | Security Lead |
| **DEP-INT-003** | UMA → HITO (gestión de actores) | Data | 🟠 Alta | Sin actores = no ownership | Cache local + eventual consistency | Tech Lead UMA |
| **DEP-INT-004** | UMA → VITA (datos clínicos) | Data | 🟡 Media | Perfil incompleto | Datos opcionales + graceful degradation | Tech Lead UMA |
| **DEP-INT-005** | UMA → NOTIFY (notificaciones) | Async | 🟡 Media | Usuarios no notificados | Queue + retry + alternative channels | Tech Lead NOTIFY |

### 13.2. Dependencias Externas

| ID | Dependencia | Tipo | Criticidad | SLA | Impacto si Falla | Mitigación | Owner |
|----|-------------|------|------------|-----|------------------|------------|-------|
| **DEP-EXT-001** | SENASA API | REST | 🔴 Crítica | 99.5% | Sin validación oficial | Cache + fallback manual | Integration Lead |
| **DEP-EXT-002** | FEI Database | REST | 🟡 Media | 99% | Sin datos de competición | Datos opcionales | Integration Lead |
| **DEP-EXT-003** | AWS (cloud infrastructure) | IaaS | 🔴 Crítica | 99.99% | Sistema caído | Multi-region + DR plan | SRE Lead |
| **DEP-EXT-004** | Stripe/MercadoPago | Payment | 🔴 Crítica | 99.9% | Sin cobros | Multiple providers + fallback | Payments Lead |
| **DEP-EXT-005** | SendGrid/Twilio | Communication | 🟡 Media | 99.5% | Sin notificaciones | Multiple providers + queue | Integration Lead |
| **DEP-EXT-006** | Laboratorios DNA | Partner | 🟢 Baja | Variable | Sin certificados DNA | Proceso manual | Partnerships Lead |

### 13.3. Mapa de Dependencias

```plantuml
@startuml Dependency_Map
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Mapa de Dependencias Críticas — EPIC 01 UMA (疾風)

package "🐎 UMA (Motor Principal)" as UMA

package "🔴 Dependencias Internas Críticas" as InternalCritical {
    rectangle "KIZUSHI\n(Audit Trail)" as KIZUSHI
    rectangle "SHUGO IAM\n(Authentication)" as SHUGO
}

package "🟠 Dependencias Internas Altas" as InternalHigh {
    rectangle "HITO\n(Actores)" as HITO
    rectangle "VITA\n(Clínica)" as VITA
    rectangle "NOTIFY\n(Notificaciones)" as NOTIFY
}

package "🔴 Dependencias Externas Críticas" as ExternalCritical {
    rectangle "SENASA API" as SENASA
    rectangle "AWS Cloud" as AWS
    rectangle "Stripe/MercadoPago" as Payment
}

package "🟡 Dependencias Externas Medias" as ExternalMedium {
    rectangle "FEI Database" as FEI
    rectangle "SendGrid/Twilio" as Comm
}

UMA --> KIZUSHI : "Audit trail\n(PQC + LTV)"
UMA --> SHUGO : "Authentication\n(OAuth 2.0)"
UMA --> HITO : "Actor management"
UMA --> VITA : "Clinical data"
UMA --> NOTIFY : "Notifications"

UMA --> SENASA : "Official validation"
UMA --> AWS : "Infrastructure"
UMA --> Payment : "Payment processing"
UMA --> FEI : "Competition data"
UMA --> Comm : "Email/SMS"

note right of KIZUSHI
  **Si falla:**
  Sin audit trail
  = no compliance
  legal
end note

note right of SENASA
  **Si falla:**
  Sin validación
  oficial de
  microchips
end note

note right of AWS
  **Si falla:**
  Sistema
  completamente
  caído
end note

@enduml
```

---

## 14. Plan de Mitigación Consolidado

### 14.1. Estrategias de Mitigación por Categoría

**Riesgos Críticos (Score 15-25):**

| Estrategia | Descripción | Aplicación | Owner |
|------------|-------------|------------|-------|
| **Avoidance** | Eliminar el riesgo cambiando el approach | RISK-FIN-001: Milestone-based funding | CFO |
| **Mitigation** | Reducir probabilidad o impacto | RISK-TEAM-002: Training programs + competitive compensation | HR + CTO |
| **Transfer** | Transferir el riesgo a tercero | RISK-SEC-001: Cyber insurance | CISO |
| **Contingency** | Plan B si el riesgo se materializa | RISK-INFRA-001: Multi-region failover | SRE Lead |

**Riesgos Altos (Score 10-14):**

| Estrategia | Descripción | Aplicación | Owner |
|------------|-------------|------------|-------|
| **Mitigation** | Reducir probabilidad o impacto | RISK-TECH-003: CDN + rate limiting + scaling | SRE Lead |
| **Monitoring** | Detectar temprano con triggers | RISK-AUTH-002: Automated policy audits | Security Engineer |
| **Acceptance** | Aceptar con plan de contingencia | RISK-DEP-001: Fallback manual | Integration Lead |

### 14.2. Plan de Contingencia por Riesgo Crítico

**RISK-FIN-001: Funding Shortfall**

```
Trigger: Runway < 6 meses
Acción inmediata:
1. Revisar burn rate y reducir costos no críticos (-20%)
2. Acelerar revenue con focus en santuarios premium
3. Explorar bridge funding o extension de ronda actual
4. Priorizar MVP features sobre nice-to-have
Timeline: 30 días para estabilizar
Owner: CFO + CEO
Escalación: Board of Directors
```

**RISK-TEAM-001: Key Person Loss**

```
Trigger: Resignation de team member con bus factor < 3
Acción inmediata:
1. Knowledge transfer session con resto del equipo (48h)
2. Documentación de responsabilidades y access
3. Hiring urgente o contractor temporal
4. Redistribución de workload
Timeline: 2 semanas para cubrir responsabilidades
Owner: Engineering Manager
Escalación: CTO + HR Director
```

**RISK-TEAM-002: Hiring Difficulty**

```
Trigger: Posición abierta > 3 meses
Acción inmediata:
1. Revisar compensation vs. mercado
2. Expandir búsqueda a remoto global
3. Training interno para upskilling
4. Partnerships con universidades
Timeline: 6 semanas para plan de acción
Owner: HR Director + CTO
Escalación: CEO
```

### 14.3. Matriz de Respuesta a Riesgos

| Score | Respuesta | Tiempo de Reacción | Escalación |
|-------|-----------|-------------------|------------|
| **1-4 (Bajo)** | Monitoreo rutinario | Trimestral | Team Lead |
| **5-9 (Medio)** | Plan de mitigación definido | Mensual | Tech Lead |
| **10-14 (Alto)** | Mitigación activa + owner | Semanal | Engineering Manager |
| **15-25 (Crítico)** | Acción inmediata + contingencia | 24-48 horas | CTO + CEO + Board |

---

## 15. Monitoreo y Revisión Continua

### 15.1. Cadencia de Revisión

| Actividad | Frecuencia | Participantes | Entregable |
|-----------|-----------|---------------|------------|
| **Risk Review Meeting** | Semanal | Risk owners + Tech Leads | Updated risk register |
| **Risk Dashboard Review** | Diario (automated) | SRE + Security | Alert notifications |
| **Trimestral Risk Assessment** | Trimestral | CTO + CISO + DPO + CFO | Risk report to Board |
| **Post-Incident Review** | Post-incidente | Incident team + stakeholders | Lessons learned + risk updates |
| **Assumptions Validation** | Trimestral | Product + Engineering | Validated assumptions list |
| **Dependency Health Check** | Mensual | Integration leads | Dependency status report |

### 15.2. Dashboard de Riesgos

```typescript
// risk-dashboard.ts
interface RiskDashboard {
  summary: {
    totalRisks: number;
    bySeverity: {
      critical: number;    // Score 15-25
      high: number;        // Score 10-14
      medium: number;      // Score 5-9
      low: number;         // Score 1-4
    };
    byCategory: {
      technical: number;
      security: number;
      privacy: number;
      compliance: number;
      operational: number;
      business: number;
      dependencies: number;
      team: number;
    };
    trend: {
      risksIncreased: number;
      risksDecreased: number;
      newRisks: number;
      closedRisks: number;
    };
  };
  topRisks: Array<{
    id: string;
    title: string;
    score: number;
    owner: string;
    status: string;
    daysSinceLastUpdate: number;
  }>;
  assumptions: {
    total: number;
    validated: number;
    pending: number;
    invalidated: number;
  };
  dependencies: {
    critical: number;
    healthy: number;
    atRisk: number;
    failed: number;
  };
  alerts: Array<{
    type: 'risk_escalation' | 'assumption_invalidated' | 'dependency_failed';
    severity: 'low' | 'medium' | 'high' | 'critical';
    message: string;
    timestamp: Date;
  }>;
  lastUpdated: Date;
}
```

### 15.3. Early Warning Signals

| Señal | Riesgo Asociado | Threshold | Acción |
|-------|-----------------|-----------|--------|
| **Velocity drop > 20%** | RISK-TEAM-003 (Burnout) | 2 sprints consecutivos | Team health check |
| **Error rate > 1%** | RISK-TECH-002 (CRDT performance) | 1 hora sostenida | Investigar + rollback si necesario |
| **Cache hit rate < 70%** | RISK-INFRA-004 (Redis degradation) | 30 minutos | Scale Redis + investigate |
| **Failed login attempts > 100/hora** | RISK-AUTH-004 (Brute force) | Inmediato | Block IP + investigate |
| **PII detected in logs** | RISK-PRIV-001 (PII exposure) | Inmediato | Stop logging + investigate |
| **Budget > 110%** | RISK-FIN-002 (Cost overrun) | Mensual | Review spending + optimize |
| **Key person resignation** | RISK-TEAM-001 (Bus factor) | Inmediato | Knowledge transfer + hiring |
| **API deprecation notice** | RISK-DEP-001 (SENASA API) | Inmediato | Plan migration |

---

## 16. Escalación y Decisiones

### 16.1. Matrix de Escalación

| Nivel de Riesgo | Decision Maker | Tiempo de Respuesta | Canal |
|-----------------|----------------|---------------------|-------|
| **Bajo (1-4)** | Team Lead | 1 semana | Team meeting |
| **Medio (5-9)** | Tech Lead | 3 días | Slack + email |
| **Alto (10-14)** | Engineering Manager | 24 horas | Meeting + email |
| **Crítico (15-25)** | CTO + CEO | 2-4 horas | War room + phone call |
| **Existencial (>20 con impacto en viabilidad)** | Board of Directors | 1 hora | Emergency board call |

### 16.2. Proceso de Escalación

```plantuml
@startuml Escalation_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Proceso de Escalación de Riesgos — UMA (疾風)

start

:Riesgo identificado\n(o trigger activado);

:Evaluar score\n(Probabilidad × Impacto);

if (¿Score >= 15?) then (Sí - Crítico)
    :Escalación inmediata\na CTO + CEO;
    :War room en < 1 hora;
    :Plan de contingencia\nactivado;
    :Board notificado\nsi existencial;
else (No)
    if (¿Score >= 10?) then (Sí - Alto)
        :Escalación a\nEngineering Manager;
        :Mitigación activa\nen 24h;
        :Review semanal;
    else (No)
        if (¿Score >= 5?) then (Sí - Medio)
            :Owner asignado;
            :Plan de mitigación\ndefinido;
            :Review mensual;
        else (No - Bajo)
            :Monitoreo rutinario;
            :Review trimestral;
        endif
    endif
endif

:Riesgo monitoreado\nhasta cierre;

stop

@enduml
```

### 16.3. Criterios de Decisión

**Para aceptar un riesgo (Risk Acceptance):**

1. Score < 10 (Medio o Bajo)
2. Costo de mitigación > impacto esperado
3. No hay alternativas viables
4. Aprobación de owner + Tech Lead
5. Plan de contingencia documentado

**Para transferir un riesgo (Risk Transfer):**

1. Impacto financiero asegurable
2. Costo de transferencia < impacto esperado
3. Contrato legal con tercero
4. Aprobación de Legal + CFO

**Para evitar un riesgo (Risk Avoidance):**

1. Impacto > 15 (Crítico)
2. Alternativa viable existe
3. Costo de alternativa aceptable
4. Aprobación de CTO + CEO

---

## 17. Métricas y KPIs de Riesgo

### 17.1. KPIs Principales

| KPI | Target | Medición | Frecuencia | Owner |
|-----|--------|----------|------------|-------|
| **Riesgos críticos activos** | 0 | Count(score >= 15) | Semanal | CTO |
| **Riesgos altos con plan de mitigación** | 100% | Count(plan defined) / Count(high risks) | Semanal | Risk Manager |
| **Supuestos validados** | > 90% | Count(validated) / Count(total) | Trimestral | Product Lead |
| **Dependencias críticas saludables** | 100% | Count(healthy) / Count(critical deps) | Mensual | Integration Lead |
| **Tiempo promedio de mitigación** | < 30 días | Average(days to mitigate) | Trimestral | Risk Manager |
| **Riesgos materializados** | < 10% | Count(materialized) / Count(total) | Trimestral | Risk Manager |
| **Incidentes por riesgos no mitigados** | 0 | Count(incidents from unmitigated risks) | Mensual | SRE Lead |

### 17.2. Métricas de Salud del Registro

```typescript
// risk-health-metrics.ts
interface RiskHealthMetrics {
  coverage: {
    risksIdentified: number;
    risksAssessed: number;
    risksWithOwner: number;
    risksWithMitigationPlan: number;
    assessmentRate: number; // percentage
    ownershipRate: number;
    mitigationRate: number;
  };
  quality: {
    averageScoreAccuracy: number; // percentage (validated vs actual)
    mitigationEffectiveness: number; // percentage
    assumptionsValidationRate: number;
  };
  timeliness: {
    averageTimeToIdentify: number; // days
    averageTimeToMitigate: number; // days
    reviewCadenceCompliance: number; // percentage
  };
  trends: {
    risksTrend: 'increasing' | 'stable' | 'decreasing';
    scoreTrend: 'increasing' | 'stable' | 'decreasing';
    mitigationTrend: 'improving' | 'stable' | 'declining';
  };
}
```

---

## 18. ADRs de Gestión de Riesgos

### 18.1. ADR-RISK-001: Risk Register como Living Document en Git

- **Estado**: ✅ Accepted
- **Contexto**: Los risk registers en Excel o wikis se desactualizan rápidamente y no tienen versionado.
- **Decisión**: Mantener risk register en Markdown dentro del repositorio del EPIC, actualizado en cada sprint.
- **Consecuencias**:
  - ✅ Versionado con código
  - ✅ Review en PRs
  - ✅ Siempre actualizado
  - ⚠️ Requiere disciplina del equipo
  - ⚠️ Posible resistencia a actualizar
  - ⚠️ Necesita automation para métricas

### 18.2. ADR-RISK-002: Evaluación Cuantitativa (Probabilidad × Impacto)

- **Estado**: ✅ Accepted
- **Contexto**: Evaluaciones subjetivas (High/Medium/Low) no permiten priorización efectiva.
- **Decisión**: Usar escala numérica 1-5 para probabilidad e impacto, con score = P × I.
- **Consecuencias**:
  - ✅ Priorización objetiva
  - ✅ Comparabilidad entre riesgos
  - ✅ Tracking de tendencias
  - ⚠️ Requiere calibration inicial
  - ⚠️ Posible false precision
  - ⚠️ Necesita guía de evaluación

### 18.3. ADR-RISK-003: Owner Asignado para Cada Riesgo

- **Estado**: ✅ Accepted
- **Contexto**: Riesgos sin owner claro no se mitigan efectivamente.
- **Decisión**: Cada riesgo debe tener un owner específico con responsabilidad de mitigación.
- **Consecuencias**:
  - ✅ Accountability clara
  - ✅ Mitigación más efectiva
  - ✅ Reporting más preciso
  - ⚠️ Requiere dedicación de tiempo del owner
  - ⚠️ Posible overload si un owner tiene muchos riesgos
  - ⚠️ Necesita backup owner

### 18.4. ADR-RISK-004: Supuestos Validados Trimestralmente

- **Estado**: ✅ Accepted
- **Contexto**: Supuestos no validados se convierten en riesgos materializados.
- **Decisión**: Revisar y validar todos los supuestos trimestralmente con evidencia concreta.
- **Consecuencias**:
  - ✅ Detección temprana de riesgos
  - ✅ Decisiones basadas en datos
  - ✅ Reducción de sorpresas
  - ⚠️ Requiere tiempo de validación
  - ⚠️ Posible resistencia a cambiar planes
  - ⚠️ Necesita métricas de validación

### 18.5. ADR-RISK-005: Dependencias Mapeadas con Health Checks

- **Estado**: ✅ Accepted
- **Contexto**: Dependencias no mapeadas fallan silenciosamente causando incidentes.
- **Decisión**: Mapear todas las dependencias críticas con health checks automatizados y SLAs.
- **Consecuencias**:
  - ✅ Detección temprana de fallas
  - ✅ Planes de fallback definidos
  - ✅ Negociación de SLAs con terceros
  - ⚠️ Complejidad de monitoring
  - ⚠️ Costo de health checks
  - ⚠️ Requiere mantenimiento de mapa

### 18.6. ADR-RISK-006: Escalación Automática por Score

- **Estado**: ✅ Accepted
- **Contexto**: Riesgos críticos no escalados a tiempo causan daños mayores.
- **Decisión**: Implementar escalación automática basada en score de riesgo con tiempos de respuesta definidos.
- **Consecuencias**:
  - ✅ Respuesta rápida a riesgos críticos
  - ✅ Decisiones en nivel apropiado
  - ✅ Transparencia en escalación
  - ⚠️ Posible over-escalation
  - ⚠️ Requiere disponibilidad de decision makers
  - ⚠️ Necesita calibration de thresholds

### 18.7. ADR-RISK-007: Post-Mortems Obligatorios para Riesgos Materializados

- **Estado**: ✅ Accepted
- **Contexto**: Sin learning de incidentes, los mismos riesgos se repiten.
- **Decisión**: Todo riesgo materializado con score > 10 requiere post-mortem con lessons learned.
- **Consecuencias**:
  - ✅ Mejora continua de gestión de riesgos
  - ✅ Knowledge sharing en el equipo
  - ✅ Prevención de repetición
  - ⚠️ Tiempo dedicado a post-mortems
  - ⚠️ Requiere cultura blameless
  - ⚠️ Necesita seguimiento de action items

---

## 19. Referencias Cruzadas

### 19.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | Riesgos de modelo de dominio |
| `02_Equine_Lifecycle_State_Model.md` | Riesgos de máquina de estados |
| `06_API_Contract_OpenAPI.md` | Riesgos de APIs |
| `07_Domain_Events_Contract.md` | Riesgos de eventos |
| `08_SHUGO_Authorization_Matrix.md` | Riesgos de autorización |
| `09_NFR_and_Performance_Targets.md` | Riesgos de performance |
| `10_Privacy_Retention_LegalHold.md` | Riesgos de privacidad |
| `11_Import_Migration_Strategy.md` | Riesgos de migración |

### 19.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` (C) | Fuente de riesgos de seguridad |
| `Disaster_Recovery_Plan.md` (D) | Plan de contingencia |
| `Crisis_Management_Protocol.md` (D) | Respuesta a incidentes |
| `FinOps_and_Cloud_Cost_Model.md` (D) | Riesgos financieros |
| `09_Cryptographic_Standards.md` (G) | Riesgos criptográficos |
| `10_AI_Ethics_Standards.md` (G) | Riesgos éticos de IA |
| `11_Privacy_Framework.md` (G) | Riesgos de privacidad |

### 19.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **ISO 31000** | ISO | https://www.iso.org/ | Risk management guidelines |
| **NIST RMF** | NIST | https://csrc.nist.gov/ | Risk management framework |
| **COSO ERM** | COSO | https://www.coso.org/ | Enterprise risk management |
| **OWASP Risk Rating** | OWASP | https://owasp.org/ | Security risk rating |
| **FAIR** | Fair Institute | https://www.fairinstitute.org/ | Quantitative risk analysis |
| **PMBOK Risk** | PMI | https://www.pmi.org/ | Project risk management |

### 19.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Risk Management** | Jira, Azure DevOps | Risk tracking |
| **Security Risk** | OWASP Threat Dragon | Threat modeling |
| **Compliance Risk** | OneTrust, LogicGate | Compliance tracking |
| **Financial Risk** | Custom dashboards | Budget monitoring |
| **Operational Risk** | Datadog, Grafana | System monitoring |
| **Documentation** | Markdown, Git | Risk register |
| **Visualization** | PlantUML, Mermaid | Risk heat maps |
| **Alerting** | PagerDuty, Slack | Risk triggers |

---

## 20. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Risk Register con 60+ riesgos en 8 categorías, 30+ supuestos, 25+ dependencias, heat map, planes de mitigación, monitoreo, escalación, métricas y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Risk Register Completo en JSON (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/risk-register.json`)
- **Anexo B:** Assumptions Log (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/assumptions-log.md`)
- **Anexo C:** Dependency Map (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/dependency-map.json`)
- **Anexo D:** Mitigation Plans Detail (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/mitigation-plans/`)
- **Anexo E:** Escalation Contacts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/escalation-contacts.md`)
- **Anexo F:** Post-Mortem Template (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/post-mortem-template.md`)
- **Anexo G:** Risk Dashboard Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/risk-dashboard-config.json`)
- **Anexo H:** ISO 31000 Guidelines (`https://www.iso.org/iso-31000`)
- **Anexo I:** NIST Risk Management Framework (`https://csrc.nist.gov/projects/risk-management`)
- **Anexo J:** OWASP Risk Rating Methodology (`https://owasp.org/www-community/OWASP_Risk_Rating_Methodology`)
- **Anexo K:** FAIR Model for Risk Analysis (`https://www.fairinstitute.org/learn-fair`)
- **Anexo L:** COSO ERM Framework (`https://www.coso.org/Pages/erm.aspx`)

---

<div align="center">
<i>馬 — "Caballo" — Gestión proactiva de riesgos como pilar de resiliencia en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚠️ Este documento contiene el registro de riesgos y supuestos del motor UMA. Acceso obligatorio para CTO, CISO, DPO, Chief Architect y Board of Directors.</i>
</div>