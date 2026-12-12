# 11_Privacy_Retention_and_Consent_Framework — Marco de Privacidad, Retención y Consentimiento HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** G_Gobierno_Documental  
> **Motor Transversal:** HITO, KIZUSHI, OMOTE  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estándares Técnicos Críticos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por DPOs, CISOs, Legal Counsel, auditores de privacidad (GDPR, LGPD, CCPA) y reguladores  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Privacidad](#2-principios-de-privacidad)
- [3. Marco Regulatorio Multi-Jurisdicción](#3-marco-regulatorio-multi-jurisdicción)
- [4. Clasificación de Datos](#4-clasificación-de-datos)
- [5. Ciclo de Vida de los Datos](#5-ciclo-de-vida-de-los-datos)
- [6. Consentimiento Granular](#6-consentimiento-granular)
- [7. Derechos de los Titulares (ARCO+)](#7-derechos-de-los-titulares-arco)
- [8. Políticas de Retención](#8-políticas-de-retención)
- [9. Privacy-Enhancing Technologies (PETs)](#9-privacy-enhancing-technologies-pets)
- [10. Data Protection Impact Assessment (DPIA)](#10-data-protection-impact-assessment-dpia)
- [11. Data Breach Response](#11-data-breach-response)
- [12. Transferencias Internacionales de Datos](#12-transferencias-internacionales-de-datos)
- [13. Gobernanza de Privacidad (DPO)](#13-gobernanza-de-privacidad-dpo)
- [14. Implementación por Motor](#14-implementación-por-motor)
- [15. Métricas y Monitoreo](#15-métricas-y-monitoreo)
- [16. ADRs de Privacidad](#16-adrs-de-privacidad)
- [17. Referencias Cruzadas](#17-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Privacy, Retention and Consent Framework** establece el **marco técnico y legal** para el tratamiento de datos personales en todo el ecosistema HAYATE. Define cómo se recopilan, procesan, almacenan, comparten y eliminan los datos personales de usuarios humanos (adoptantes, donantes, rescatistas, veterinarios, denunciantes), garantizando cumplimiento con **GDPR, Ley 25.326 (Argentina), LGPD (Brasil), CCPA/CPRA (California)** y principios de **Privacy by Design**.

### 1.2. Alcance

Este framework cubre:

- ✅ **Datos personales de usuarios humanos** (PII, datos sensibles, biométricos)
- ✅ **Consentimiento granular** con ZKP y versionado
- ✅ **Políticas de retención** por tipo de dato y jurisdicción
- ✅ **Derechos ARCO+** (acceso, rectificación, cancelación, oposición, portabilidad, olvido)
- ✅ **Privacy-Enhancing Technologies (PETs)**: ZKP, Differential Privacy, Federated Learning, Crypto-shredding
- ✅ **DPIA/PIA** para nuevos tratamientos de datos
- ✅ **Data Breach Response** con notificación regulatoria
- ✅ **Transferencias internacionales** de datos
- ✅ **Gobernanza de privacidad** con DPO

### 1.3. No Alcance

- ❌ Datos de equinos (no son sujetos de derechos de privacidad, pero sí de bienestar)
- ❌ Cifrado y algoritmos criptográficos (ver `09_Cryptographic_Standards.md`)
- ❌ Ética en IA (ver `10_AI_Ethics_Standards.md`)
- ❌ Seguridad de infraestructura (ver `Security_Threat_Model.md`)

### 1.4. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | **Complementario**: este define privacidad; aquel define cifrado |
| `10_AI_Ethics_Standards.md` | **Complementario**: este define datos; aquel define modelos |
| `Ethical_Framework.md` (Categoría F) | **Subordinado**: este implementa principios éticos de privacidad |
| `Data_Strategy.md` (Categoría C) | **Complementario**: este define políticas; aquel define arquitectura |
| `HITO_Engine_Architecture.md` | **Implementación**: HITO ejecuta gestión de consentimiento |
| `KIZUSHI_Engine_Architecture.md` | **Implementación**: KIZUSHI ejecuta retención WORM |

---

## 2. Principios de Privacidad

### 2.1. Los 10 Principios de Privacidad HAYATE

| # | Principio | Descripción | Implementación Técnica |
|---|-----------|-------------|------------------------|
| **PR1** | **Lawfulness, Fairness, Transparency** | Tratamiento lícito, justo y transparente | Consentimiento explícito, Privacy Notices claros |
| **PR2** | **Purpose Limitation** | Datos solo para fines declarados | Consentimiento granular por propósito |
| **PR3** | **Data Minimization** | Solo datos estrictamente necesarios | Field-level validation, no over-collection |
| **PR4** | **Accuracy** | Datos exactos y actualizados | Validación en ingesta, derecho de rectificación |
| **PR5** | **Storage Limitation** | Retención limitada al propósito | Políticas de retención automáticas |
| **PR6** | **Integrity & Confidentiality** | Seguridad técnica y organizativa | PQC, ZKP, TEE, Confidential Computing |
| **PR7** | **Accountability** | Demostrar cumplimiento | Audit trails en KIZUSHI, DPIAs documentados |
| **PR8** | **Privacy by Design** | Privacidad desde la arquitectura | PETs nativas, no parches posteriores |
| **PR9** | **Privacy by Default** | Máxima privacidad por defecto | Opt-in, no opt-out |
| **PR10** | **User Empowerment** | Usuarios controlan sus datos | Preference center, portabilidad, olvido |

### 2.2. Comparación: Privacidad Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Consentimiento** | Checkbox genérico | Granular por propósito + ZKP |
| **Retención** | "Hasta que se necesite" | Políticas automáticas con Legal Hold |
| **Derecho al olvido** | Eliminación manual | Crypto-shredding automático |
| **Portabilidad** | CSV básico | JSON + FHIR + Verifiable Credentials |
| **Transparencia** | Privacy Policy larga | Dashboard de uso de datos |
| **PETs** | No se usan | ZKP, Differential Privacy, Federated Learning |
| **Breach notification** | 30-90 días | < 72 horas (GDPR) |
| **DPO** | Opcional | Obligatorio y reportando al Board |

---

## 3. Marco Regulatorio Multi-Jurisdicción

### 3.1. Regulaciones Aplicables

```plantuml
@startuml Regulatory_Landscape_Privacy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Marco Regulatorio de Privacidad — HAYATE (疾風)

package "🇦🇷 Argentina (Fase 1)" {
    rectangle "Ley 25.326\n(Datos Personales)" as Ley25
    rectangle "Ley 14.346\n(Bienestar Animal)" as Ley14
    rectangle "Resoluciones AAIP" as AAIP
}

package "🇪🇺 Unión Europea (Fase 3)" {
    rectangle "GDPR\n(2016/679)" as GDPR
    rectangle "AI Act\n(2024)" as AIAct
    rectangle "ePrivacy Directive" as ePrivacy
    rectangle "Data Act (2024)" as DataAct
}

package "🇧🇷 Brasil (Fase 2)" {
    rectangle "LGPD\n(Lei 13.709/2018)" as LGPD
    rectangle "Marco Civil da Internet" as MarcoCivil
}

package "🇺🇸 Estados Unidos (Fase 3)" {
    rectangle "CCPA/CPRA\n(California)" as CCPA
    rectangle "COPPA\n(Menores)" as COPPA
    rectangle "HIPAA\n(Analogía salud)" as HIPAA
}

package "🌐 Estándares Internacionales" {
    rectangle "ISO 27701\n(Privacy ISMS)" as ISO27701
    rectangle "ISO 27001\n(Security ISMS)" as ISO27001
    rectangle "NIST Privacy Framework" as NIST
    rectangle "OECD Privacy Guidelines" as OECD
}

@enduml
```

### 3.2. Matriz de Cumplimiento por Jurisdicción

| Requisito | GDPR (UE) | Ley 25.326 (AR) | LGPD (BR) | CCPA (CA) | Implementación HAYATE |
|-----------|-----------|-----------------|-----------|-----------|----------------------|
| **Consentimiento explícito** | ✅ Art. 6 | ✅ Art. 5 | ✅ Art. 7 | ✅ Opt-out | Consentimiento granular + ZKP |
| **Derecho de acceso** | ✅ Art. 15 | ✅ Art. 14 | ✅ Art. 18 | ✅ Sec. 1798.100 | API `/users/{id}/data-export` |
| **Derecho al olvido** | ✅ Art. 17 | ✅ Art. 16 | ✅ Art. 18 | ✅ Sec. 1798.105 | Crypto-shredding + anonymization |
| **Portabilidad** | ✅ Art. 20 | ⚠️ Parcial | ✅ Art. 18 | ✅ Sec. 1798.100 | JSON + FHIR + VC exports |
| **Breach notification** | 72 horas | "Inmediato" | "Razoável" | "Sin plazo fijo" | < 72h con PQC-signed report |
| **DPO obligatorio** | ✅ Art. 37 | ⚠️ Recomendado | ✅ Art. 41 | ❌ No | DPO designado |
| **DPIA obligatorio** | ✅ Art. 35 | ⚠️ Recomendado | ✅ RIPA | ❌ No | DPIA para High-Risk processing |
| **Data Protection by Design** | ✅ Art. 25 | ⚠️ Implícito | ✅ Art. 46 | ❌ No | PETs nativas |
| **Transferencias internacionales** | ✅ SCCs, BCs | ✅ Standard clauses | ✅ Standard clauses | ❌ No aplica | SCCs + Encryption |
| **Multas máximas** | 4% revenue global | ARS 5.000.000 | 2% revenue BR | USD 7.500/violation | Compliance first |

---

## 4. Clasificación de Datos

### 4.1. Niveles de Sensibilidad

| Nivel | Descripción | Ejemplos en HAYATE | Tratamiento |
|-------|-------------|-------------------|-------------|
| **🔴 Público** | Datos destinados a publicación | Perfiles de equinos (sanitizados), estadísticas agregadas | Publication Firewall |
| **🟠 Interno** | Datos operacionales no sensibles | Métricas de sistema, logs técnicos | Access control básico |
| **🟡 Confidencial** | PII estándar | Emails, teléfonos, nombres de adoptantes | Cifrado AES-256-GCM |
| **🔴 Restringido** | Datos sensibles (GDPR Art. 9) | Historias clínicas, datos biométricos, denuncias | PQC + ZKP + Confidential Computing |
| **⚫ Crítico** | Datos con riesgo vital | Identidad de denunciantes, claves criptográficas | ZKP + TEE + WORM + Legal Hold |

### 4.2. Categorías de Datos Personales

| Categoría | Ejemplos | Base Legal | Retención |
|-----------|----------|------------|-----------|
| **Identificación** | Nombre, email, teléfono, DNI | Consentimiento | Duración relación + 7 años |
| **Biométricos** | Huella dactilar, reconocimiento facial | Consentimiento explícito | Duración relación + 5 años |
| **Salud (humanos)** | Condiciones médicas de adoptantes | Consentimiento explícito | Duración relación + 10 años |
| **Financieros** | Tarjetas, historial de donaciones | Contrato + Consentimiento | 10 años (fiscal) |
| **Ubicación** | GPS de dispositivos, dirección | Consentimiento | 2 años |
| **Comportamiento** | Historial de navegación, preferencias | Consentimiento | 3 años |
| **Denuncias** | Identidad de denunciantes | Interés público + Consentimiento | Permanente (anonimizado) |
| **Laborales** | Datos de empleados y voluntarios | Contrato laboral | Duración relación + 10 años |

---

## 5. Ciclo de Vida de los Datos

### 5.1. Fases del Ciclo de Vida

```plantuml
@startuml Data_Lifecycle_Privacy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Ciclo de Vida de Datos Personales — HAYATE (疾風)

[*] --> Captura : "Consentimiento obtenido\nMetadata registrada"

Captura --> Almacenamiento : "Cifrado + clasificación"

Almacenamiento --> Uso : "Procesamiento con\npropósito limitado"

Uso --> Compartir : "Solo con consentimiento\no base legal"

Compartir --> Archivado : "Datos inactivos\na storage frío"

Archivado --> Eliminacion : "Fin de retención\no derecho al olvido"

Eliminacion --> [*] : "Crypto-shredding\nCertificado"

note right of Captura
  **Consentimiento:**
  - Granular por propósito
  - Versionado
  - ZKP proof
  - Revocable
end note

note right of Eliminacion
  **Crypto-shredding:**
  - Destrucción de claves
  - Datos se vuelven
  - irrecuperables
  - Audit trail en KIZUSHI
end note

@enduml
```

### 5.2. Políticas por Fase

| Fase | Política | Responsable | Automatización |
|------|----------|-------------|----------------|
| **Captura** | Validación de consentimiento, minimización | Motor origen | API validation, consent management |
| **Almacenamiento** | Cifrado, clasificación, metadata | KIZUSHI, motor dueño | Automated tagging, encryption at rest |
| **Uso** | Access control, purpose limitation | SHUGO IAM, motor consumidor | RBAC/ABAC/ReBAC, audit trail |
| **Compartir** | Consentimiento, anonimización, contratos | DPO, Motor dueño | ZKP, PETs, data sharing agreements |
| **Archivado** | Retention policies, tiering, compression | KIZUSHI | Automated archival, S3 Glacier |
| **Eliminación** | Secure deletion, certification, audit | DPO, CISO | Crypto-shredding, certificates |

---

## 6. Consentimiento Granular

### 6.1. Modelo de Consentimiento

**Estructura del Consentimiento:**

```typescript
interface ConsentRecord {
  consentId: string; // UUID
  userId: string; // UUID (HITO actor)
  purposes: ConsentPurpose[];
  granted: boolean;
  grantedAt: Date;
  expiresAt: Date; // 2 años desde grantedAt
  version: string; // Versión del privacy policy
  zkpProof: string; // Zero-Knowledge Proof
  pqcSignature: {
    classical: string; // Ed25519
    postQuantum: string; // ML-DSA-65
    timestamp: string; // RFC 3161
    ltvArchiveRef: string;
  };
  dataProcessingDetails: {
    dataTypes: string[];
    processingActivities: string[];
    thirdParties: string[];
    retentionPeriod: string;
    internationalTransfers: boolean;
  };
  withdrawalMethod: 'api' | 'portal' | 'email' | 'phone';
  withdrawnAt?: Date;
  withdrawalReason?: string;
}

interface ConsentPurpose {
  type: 'marketing' | 'data_processing' | 'analytics' | 'third_party' | 'ai_training';
  description: string;
  mandatory: boolean; // Solo para fines esenciales
  granular: boolean; // Puede revocarse independientemente
}
```

### 6.2. Tipos de Consentimiento

| Tipo | Descripción | Ejemplo en HAYATE | Revocable |
|------|-------------|-------------------|-----------|
| **Explícito** | Afirmativo, específico, informado | Donaciones recurrentes, datos de salud | ✅ Sí |
| **Implícito** | Inferido de la acción | Uso básico de la plataforma | ✅ Sí (opt-out) |
| **Granular** | Por propósito específico | Marketing vs. analytics vs. AI training | ✅ Sí, por propósito |
| **Verificado con ZKP** | Prueba sin revelar datos | "Soy mayor de edad" sin revelar fecha de nacimiento | ✅ Sí |
| **Parental** | Para menores de 16 años (GDPR) | Adoptantes menores de edad | ✅ Sí (por padre/tutor) |

### 6.3. Preference Center (UX)

**Implementación en HITO/OMOTE:**

```typescript
// preference-center.ts
interface UserPreferences {
  userId: string;
  communications: {
    email: boolean;
    sms: boolean;
    push: boolean;
    whatsapp: boolean;
    frequency: 'immediate' | 'daily' | 'weekly' | 'monthly' | 'never';
  };
  dataProcessing: {
    analytics: boolean;
    aiTraining: boolean;
    thirdPartySharing: boolean;
    personalizedAds: boolean;
  };
  privacy: {
    profileVisibility: 'public' | 'friends' | 'private';
    locationSharing: boolean;
    dataRetention: 'standard' | 'extended' | 'minimal';
  };
  lastUpdated: Date;
  consentVersion: string;
}

// API endpoint
@Patch('/users/{userId}/preferences')
async function updatePreferences(
  userId: string,
  preferences: UserPreferences,
  zkpProof?: string
): Promise<Result<UserPreferences, PrivacyError>> {
  // Verify ZKP if provided
  if (zkpProof) {
    const zkpValid = await verifyZKP(zkpProof, { userId });
    if (!zkpValid) {
      return Result.fail(new ZKPVerificationFailedError());
    }
  }
  
  // Update preferences
  const updated = await preferenceRepository.update(userId, preferences);
  
  // Log in KIZUSHI with PQC signature
  await kizushi.logEvent({
    type: 'PreferencesUpdated',
    userId,
    changes: preferences,
    zkpProof,
    timestamp: new Date()
  });
  
  // Notify affected services
  await eventPublisher.publish(new PreferencesUpdatedEvent(userId, preferences));
  
  return Result.ok(updated);
}
```

---

## 7. Derechos de los Titulares (ARCO+)

### 7.1. Matriz de Derechos

| Derecho | GDPR | Ley 25.326 | LGPD | CCPA | Implementación HAYATE | Plazo |
|---------|------|------------|------|------|----------------------|-------|
| **Acceso** | Art. 15 | Art. 14 | Art. 18 | Sec. 1798.100 | API + portal de autoservicio | 30 días |
| **Rectificación** | Art. 16 | Art. 14 | Art. 18 | Sec. 1798.100 | API de actualización | 30 días |
| **Cancelación (Olvido)** | Art. 17 | Art. 16 | Art. 18 | Sec. 1798.105 | Crypto-shredding | 30 días |
| **Oposición** | Art. 21 | Art. 14 | Art. 18 | Sec. 1798.120 | Preference center | Inmediato |
| **Portabilidad** | Art. 20 | ⚠️ Parcial | Art. 18 | Sec. 1798.100 | JSON + FHIR + VC | 30 días |
| **Limitación** | Art. 18 | ⚠️ Parcial | Art. 18 | ❌ No | Flag en registro | 30 días |
| **No profiling** | Art. 22 | ❌ No | ❌ No | ❌ No | Opt-out de ML | Inmediato |
| **Human review** | Art. 22 | ❌ No | ❌ No | ❌ No | AI Ethics Board | Según caso |

### 7.2. Workflow de DSAR (Data Subject Access Request)

```plantuml
@startuml DSAR_Workflow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Workflow de DSAR — HAYATE (疾風)

actor "Titular de Datos" as Titular
participant "Portal de Privacidad" as Portal
participant "HITO Engine" as HITO
participant "Todos los Motores" as Motores
participant "KIZUSHI" as KIZUSHI
participant "DPO" as DPO

Titular -> Portal : "1. Solicita acceso a sus datos"
Portal -> HITO : "2. Verifica identidad (MFA + ZKP)"
HITO -> HITO : "3. Valida consentimiento vigente"
HITO -> Motores : "4. Solicita datos de todos los motores"
Motores --> HITO : "5. Retorna datos (cifrados)"
HITO -> KIZUSHI : "6. Registra solicitud (audit trail)"
HITO -> DPO : "7. Notifica al DPO"
DPO -> DPO : "8. Revisa y aprueba (si es sensible)"
DPO --> HITO : "9. Aprueba exportación"
HITO -> Portal : "10. Genera export (JSON + FHIR + VC)"
Portal -> Titular : "11. Entrega datos (descarga segura)"

note right of KIZUSHI
  **Audit trail:**
  - Solicitud registrada
  - Con firma PQC + LTV
  - En WORM storage
end note

@enduml
```

### 7.3. Implementación Técnica de Crypto-Shredding

```typescript
// crypto-shredding.ts
import { KeyManagementService } from '@hayate/kms';
import { KIZUSHI } from '@hayate/kizushi';

async function executeRightToBeForgotten(userId: string): Promise<Result<void, PrivacyError>> {
  // 1. Verify identity and consent
  const identity = await hitoService.verifyIdentity(userId);
  if (identity.isFailure) {
    return Result.fail(new IdentityVerificationFailedError());
  }
  
  // 2. Check for Legal Hold
  const legalHold = await kizushi.checkLegalHold(userId);
  if (legalHold.isActive) {
    return Result.fail(new LegalHoldActiveError('Cannot delete data under legal hold'));
  }
  
  // 3. Destroy encryption keys (crypto-shredding)
  const kms = new KeyManagementService();
  const userKeys = await kms.getUserKeys(userId);
  
  for (const key of userKeys) {
    await kms.destroyKey(key.id);
  }
  
  // 4. Anonymize remaining data (for audit trails)
  await anonymizeUserData(userId);
  
  // 5. Log in KIZUSHI with PQC signature
  await kizushi.logEvent({
    type: 'RightToBeForgottenExecuted',
    userId,
    timestamp: new Date(),
    keysDestroyed: userKeys.length,
    pqcSignature: await signWithPQC(userId)
  });
  
  // 6. Notify user
  await notifyService.send(userId, {
    type: 'data_deletion_confirmation',
    template: 'right_to_be_forgotten_executed'
  });
  
  return Result.ok(undefined);
}

async function anonymizeUserData(userId: string): Promise<void> {
  // Replace PII with anonymized values
  await hitoRepository.update(userId, {
    name: `User_${generateRandomId()}`,
    email: `deleted_${generateRandomId()}@anonymized.hayate.io`,
    phone: null,
    address: null,
    // Keep non-PII data for analytics
    anonymizedAt: new Date(),
    anonymizationMethod: 'crypto-shredding + pseudonymization'
  });
}
```

---

## 8. Políticas de Retención

### 8.1. Tabla de Retención por Tipo de Dato

| Tipo de Dato | Retención Activa | Archivado en Frío | Eliminación | Base Legal |
|--------------|------------------|-------------------|-------------|------------|
| **Eventos de dominio** | 1 año | Permanente | Nunca (WORM) | Legal Hold, auditoría |
| **Expedientes judiciales** | 5 años | Permanente | Nunca (WORM) | Ley procesal |
| **Historias clínicas (equinos)** | 5 años | 20 años post-fallecimiento | Auto | Ley sanitaria |
| **Datos de denunciantes** | 2 años | Permanente (anonimizados) | Nunca | Protección testigos |
| **Consentimientos** | 2 años post-revocación | Permanente + 7 años | Auto | GDPR Art. 7 |
| **Datos financieros** | 2 años | 10 años | Auto | Ley fiscal |
| **Datos de pagos (PCI)** | Mínimo necesario | N/A | Inmediato post-proceso | PCI-DSS |
| **Logs de auditoría** | 1 año | 7 años | Auto | ISO 27001, SOC 2 |
| **Datos de marketing** | Hasta revocación + 2 años | 1 año | Auto | GDPR Art. 7 |
| **Datos de menores** | Hasta mayoría + 5 años | 2 años | Auto | GDPR Art. 8, COPPA |
| **Métricas de IA** | 1 año | 5 años | Auto | AI Act, accountability |
| **Datos de competiciones** | 3 años | 10 años | Auto | FEI Regulations |
| **Genealogía** | Permanente | Permanente | Nunca | Stud Book rules |
| **Datos de IoT** | 6 meses | 2 años | Auto | Operational needs |
| **Backups** | Según dato origen | N/A | Auto | DR policy |

### 8.2. Legal Hold

**Definición**: Suspensión temporal de la eliminación de datos debido a litigios, investigaciones o requerimientos regulatorios.

**Implementación:**

```typescript
// legal-hold.ts
interface LegalHold {
  holdId: string;
  caseId: string;
  reason: string;
  requestedBy: string; // Legal Counsel
  approvedBy: string; // DPO + CISO
  startDate: Date;
  endDate?: Date; // null = indefinite
  affectedDataTypes: string[];
  affectedUsers: string[];
  pqcSignature: HybridSignature;
  status: 'active' | 'released' | 'expired';
}

async function activateLegalHold(hold: LegalHold): Promise<void> {
  // 1. Register in KIZUSHI with PQC + LTV
  await kizushi.logEvent({
    type: 'LegalHoldActivated',
    holdId: hold.holdId,
    caseId: hold.caseId,
    timestamp: new Date(),
    pqcSignature: hold.pqcSignature,
    ltvEnabled: true
  });
  
  // 2. Suspend deletion policies for affected data
  for (const dataType of hold.affectedDataTypes) {
    await retentionPolicy.suspendDeletion(dataType, hold.holdId);
  }
  
  // 3. Notify data owners
  for (const userId of hold.affectedUsers) {
    await notifyService.send(userId, {
      type: 'legal_hold_activated',
      holdId: hold.holdId
    });
  }
  
  // 4. Block right to be forgotten requests
  await hitoService.blockDeletionRequests(hold.affectedUsers, hold.holdId);
}

async function releaseLegalHold(holdId: string): Promise<void> {
  const hold = await kizushi.getLegalHold(holdId);
  
  // 1. Update status
  hold.status = 'released';
  hold.endDate = new Date();
  
  // 2. Resume deletion policies
  for (const dataType of hold.affectedDataTypes) {
    await retentionPolicy.resumeDeletion(dataType, holdId);
  }
  
  // 3. Unblock deletion requests
  await hitoService.unblockDeletionRequests(hold.affectedUsers, holdId);
  
  // 4. Log release
  await kizushi.logEvent({
    type: 'LegalHoldReleased',
    holdId,
    timestamp: new Date(),
    pqcSignature: await signWithPQC(holdId)
  });
}
```

### 8.3. Automated Retention Enforcement

```yaml
# retention-policy.yaml
policies:
  - name: "marketing_data"
    data_type: "user_preferences"
    active_retention: "until_revocation + 2 years"
    cold_storage: "1 year"
    deletion: "automatic"
    exceptions:
      - "legal_hold"
      - "ongoing_investigation"
  
  - name: "financial_transactions"
    data_type: "donations"
    active_retention: "2 years"
    cold_storage: "10 years"
    deletion: "automatic"
    exceptions:
      - "legal_hold"
      - "tax_audit"
  
  - name: "clinical_records_equine"
    data_type: "veterinary_records"
    active_retention: "5 years"
    cold_storage: "20 years post-death"
    deletion: "automatic"
    exceptions:
      - "legal_hold"
      - "research_consent"
  
  - name: "denunciant_identity"
    data_type: "whistleblower_data"
    active_retention: "2 years"
    cold_storage: "permanent (anonymized)"
    deletion: "never"
    exceptions:
      - "court_order"
```

---

## 9. Privacy-Enhancing Technologies (PETs)

### 9.1. Catálogo de PETs

| PET | Descripción | Uso en HAYATE | Madurez |
|-----|-------------|---------------|---------|
| **Zero-Knowledge Proofs (ZKP)** | Probar afirmaciones sin revelar datos | Consentimiento, antidoping, inhabilitados | ✅ Producción |
| **Differential Privacy** | Agregar ruido matemático para proteger individuos | Métricas públicas, analytics | ✅ Producción |
| **Federated Learning** | Entrenar modelos sin centralizar datos | Modelos clínicos entre santuarios | ✅ Producción |
| **Homomorphic Encryption** | Computar sobre datos cifrados | Casos de uso específicos (Fase 3) | 🟡 Piloto |
| **Secure Multi-Party Computation** | Joint computation sin revelar inputs | Analytics entre santuarios | 🟡 Piloto |
| **Confidential Computing** | Procesamiento en enclaves seguros | Datos ultra-sensibles (denunciantes) | ✅ Producción |
| **Crypto-Shredding** | Destruir claves para hacer datos ilegibles | Derecho al olvido | ✅ Producción |
| **Pseudonymization** | Reemplazar identificadores con seudónimos | Analytics, research | ✅ Producción |
| **Tokenization** | Reemplazar datos sensibles con tokens | Pagos (PCI-DSS) | ✅ Producción |
| **Data Masking** | Ocultar datos en entornos no productivos | Testing, development | ✅ Producción |

### 9.2. Implementación de Differential Privacy

```typescript
// differential-privacy.ts
import { BoundedSum, BoundedMean } from '@opendp/smartnoise';

class PrivacyPreservingAnalytics {
  private epsilon: number; // Privacy budget (lower = more privacy)
  private delta: number; // Failure probability
  
  constructor(epsilon: number = 0.5, delta: number = 1e-5) {
    this.epsilon = epsilon;
    this.delta = delta;
  }
  
  async getAverageQoLScore(sanctuaryId: string): Promise<number> {
    // Get raw data
    const qolScores = await kaifukuRepository.getQoLScores(sanctuaryId);
    
    // Apply differential privacy
    const boundedMean = new BoundedMean(
      qolScores,
      lowerBound: 0,
      upperBound: 10,
      epsilon: this.epsilon,
      delta: this.delta
    );
    
    const privateMean = await boundedMean.compute();
    
    return privateMean;
  }
  
  async getDonationStatistics(region: string): Promise<{
    totalDonations: number;
    averageDonation: number;
    donorCount: number;
  }> {
    const donations = await omoteRepository.getDonations(region);
    
    // Apply differential privacy to each metric
    const privateTotal = await this.addNoise(donations.length * 100, 0, 1000000);
    const privateAverage = await this.addNoise(500, 0, 10000);
    const privateCount = await this.addNoise(donations.length, 0, 10000);
    
    return {
      totalDonations: privateTotal,
      averageDonation: privateAverage,
      donorCount: privateCount
    };
  }
  
  private async addNoise(value: number, sensitivity: number, range: number): Promise<number> {
    // Laplace mechanism
    const noise = this.laplaceNoise(sensitivity / this.epsilon);
    const noisyValue = value + noise;
    
    // Clamp to valid range
    return Math.max(0, Math.min(range, noisyValue));
  }
  
  private laplaceNoise(scale: number): number {
    const u = Math.random() - 0.5;
    return -scale * Math.sign(u) * Math.log(1 - 2 * Math.abs(u));
  }
}
```

### 9.3. ZKP para Consentimiento

**Caso de uso: Verificar consentimiento sin revelar detalles**

```typescript
// zkp-consent-verification.ts
import { StarkProver, StarkVerifier } from '@hayate/zkp-stark';

async function proveConsentForPurpose(
  userId: string,
  purpose: 'marketing' | 'analytics' | 'ai_training',
  consentRecord: ConsentRecord
): Promise<ConsentProof> {
  const prover = new StarkProver();
  
  // Private inputs (never revealed)
  const privateInputs = {
    userId: userId,
    consentSignature: consentRecord.pqcSignature,
    consentTimestamp: consentRecord.grantedAt,
    consentVersion: consentRecord.version,
    allPurposes: consentRecord.purposes // All purposes, not just the one being proved
  };
  
  // Public inputs (revealed for verification)
  const publicInputs = {
    userIdHash: hashUserId(userId),
    purpose: purpose,
    timestamp: consentRecord.grantedAt.toISOString(),
    version: consentRecord.version
  };
  
  // Statement to prove
  const statement = `User ${publicInputs.userIdHash} has valid consent for ${purpose} at ${publicInputs.timestamp}`;
  
  // Generate proof
  const proof = await prover.prove(
    'consent_for_purpose_circuit',
    privateInputs,
    publicInputs
  );
  
  return {
    proof: proof.toString('base64'),
    publicInputs,
    statement
  };
}

async function verifyConsentForPurpose(proof: ConsentProof): Promise<boolean> {
  const verifier = new StarkVerifier();
  const proofBuffer = Buffer.from(proof.proof, 'base64');
  
  return verifier.verify(
    'consent_for_purpose_circuit',
    proofBuffer,
    proof.publicInputs
  );
}
```

---

## 10. Data Protection Impact Assessment (DPIA)

### 10.1. Cuándo se Requiere DPIA

**Obligatorio cuando:**

1. ✅ Evaluación sistemática y exhaustiva de aspectos personales (profiling)
2. ✅ Tratamiento a gran escala de datos sensibles (salud, biométricos)
3. ✅ Observación sistemática a gran escala de zonas de acceso público
4. ✅ Uso de nuevas tecnologías (IA, ZKP, Federated Learning)
5. ✅ Decisiones automatizadas con efectos legales o significativos

**Ejemplos en HAYATE:**

| Tratamiento | Requiere DPIA | Razón |
|-------------|---------------|-------|
| **QoL Assessment con IA** | ✅ Sí | Decisión automatizada + datos sensibles |
| **Adoption Matching Algorithm** | ✅ Sí | Profiling + decisión significativa |
| **ZKP para consentimiento** | ✅ Sí | Nueva tecnología + datos sensibles |
| **Federated Learning clínico** | ✅ Sí | Datos de salud a gran escala |
| **Publication Firewall** | ✅ Sí | Nueva tecnología + PII |
| **Analytics básico** | ❌ No | Bajo riesgo, datos anonimizados |

### 10.2. Template de DPIA

```markdown
# Data Protection Impact Assessment

## 1. Descripción del Tratamiento
- **Nombre**: [Nombre del tratamiento]
- **Motor responsable**: [Motor]
- **DPO**: [Nombre del DPO]
- **Fecha**: [YYYY-MM-DD]

## 2. Necesidad y Proporcionalidad
- **Propósito**: [¿Por qué se necesitan los datos?]
- **Base legal**: [Consentimiento, contrato, interés legítimo]
- **Necesidad**: [¿Se pueden lograr los fines con menos datos?]

## 3. Evaluación de Riesgos
- **Riesgos para los titulares**: [Lista de riesgos]
- **Probabilidad**: [Baja/Media/Alta]
- **Impacto**: [Bajo/Medio/Alto]
- **Riesgo residual**: [Bajo/Medio/Alto]

## 4. Medidas de Mitigación
- **Técnicas**: [PETs, cifrado, anonimización]
- **Organizativas**: [Políticas, capacitación, auditorías]
- **Riesgo residual post-mitigación**: [Bajo/Medio/Alto]

## 5. Consulta al DPO
- **Opinión del DPO**: [Aprobado/Rechazado/Condicional]
- **Recomendaciones**: [Lista de recomendaciones]

## 6. Aprobación
- **Aprobado por**: [Chief Architect + DPO + Legal]
- **Fecha de aprobación**: [YYYY-MM-DD]
- **Revisión programada**: [YYYY-MM-DD]
```

---

## 11. Data Breach Response

### 11.1. Clasificación de Brechas

| Severidad | Descripción | Plazo de Notificación | Ejemplo |
|-----------|-------------|----------------------|---------|
| **🔴 Crítica** | Datos sensibles comprometidos (salud, biométricos, denunciantes) | < 24 horas | Brecha de identidad de denunciantes |
| **🟠 Alta** | PII estándar comprometida (emails, teléfonos) | < 72 horas | Brecha de base de datos de adoptantes |
| **🟡 Media** | Datos internos comprometidos (logs, métricas) | < 7 días | Acceso no autorizado a logs |
| **🟢 Baja** | Datos públicos comprometidos | < 30 días | Scraping de perfiles públicos |

### 11.2. Procedimiento de Respuesta

```plantuml
@startuml Data_Breach_Response
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Procedimiento de Respuesta a Brechas de Datos — HAYATE (疾風)

start

:Detección de brecha\n(monitoreo, reporte);

:Clasificación de severidad\n(Crítica, Alta, Media, Baja);

if (¿Severidad Crítica o Alta?) then (Sí)
    :Activar equipo de crisis\n(CISO, DPO, Legal);
    :Notificar a autoridades\n(GDPR 72h, AAIP, ANPD);
else (No)
    :Asignar a equipo de seguridad;
endif

:Contención de la brecha\n(aislar sistemas afectados);

:Análisis forense\n(preservar evidencia con PQC);

:Notificación a titulares\n(si hay riesgo alto);

:Remediación\n(eliminar vulnerabilidad);

:Post-mortem\n(análisis de causa raíz);

:Mejora de controles\n(actualizar políticas);

stop

@enduml
```

### 11.3. Notificación Regulatoria

**Template de notificación a autoridades (GDPR Art. 33):**

```markdown
# Notificación de Brecha de Datos Personales

**Fecha de detección**: [YYYY-MM-DD HH:MM UTC]
**Fecha de notificación**: [YYYY-MM-DD HH:MM UTC]
**Severidad**: [Crítica/Alta/Media/Baja]

## 1. Descripción de la Brecha
- **Tipo de brecha**: [Acceso no autorizado, pérdida, alteración]
- **Sistemas afectados**: [Lista de sistemas]
- **Datos comprometidos**: [Tipos de datos personales]

## 2. Alcance Estimado
- **Número de titulares afectados**: [Número]
- **Categorías de titulares**: [Adoptantes, donantes, empleados]
- **Período de exposición**: [Desde-hasta]

## 3. Consecuencias Probables
- **Riesgo para titulares**: [Descripción]
- **Impacto potencial**: [Financiero, reputacional, legal]

## 4. Medidas Tomadas
- **Contención**: [Descripción]
- **Remediación**: [Descripción]
- **Notificación a titulares**: [Sí/No, cuándo]

## 5. Medidas Propuestas
- **Prevención de recurrencia**: [Descripción]
- **Mejora de controles**: [Descripción]

## 6. Punto de Contacto
- **DPO**: [Nombre, email, teléfono]
- **Legal Counsel**: [Nombre, email, teléfono]
```

---

## 12. Transferencias Internacionales de Datos

### 12.1. Mecanismos de Transferencia

| Mecanismo | Jurisdicción | Uso en HAYATE |
|-----------|--------------|---------------|
| **Adecuación** | UE → países adecuados | Automática (Argentina tiene adecuación parcial) |
| **Standard Contractual Clauses (SCCs)** | UE → terceros países | Principal mecanismo para transferencias |
| **Binding Corporate Rules (BCRs)** | Intra-grupo | Para entidades del grupo HAYATE |
| **Consentimiento explícito** | Global | Para transferencias específicas |
| **Cifrado fuerte** | Global | Datos cifrados en tránsito y reposo |

### 12.2. Mapa de Transferencias

| Origen | Destino | Tipo de Datos | Mecanismo |
|--------|---------|---------------|-----------|
| **Argentina** | UE (cloud providers) | Datos operacionales | SCCs + Encryption |
| **UE** | Argentina | Datos de santuarios europeos | Adecuación + SCCs |
| **Brasil** | Global | Datos de santuarios brasileños | LGPD compliance |
| **Global** | Cloud providers (AWS, GCP) | Todos los datos | SCCs + Encryption + PQC |

---

## 13. Gobernanza de Privacidad (DPO)

### 13.1. Estructura de Gobernanza

```plantuml
@startuml Privacy_Governance
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Gobernanza de Privacidad — HAYATE (疾風)

rectangle "👔 Board of Directors" as Board

rectangle "🔒 DPO (Data Protection Officer)" as DPO

rectangle "🛡️ Privacy Team" as PrivacyTeam {
    rectangle "Privacy Engineers" as Engineers
    rectangle "Privacy Analysts" as Analysts
    rectangle "Consent Managers" as Consent
}

rectangle "⚖️ Legal Counsel" as Legal
rectangle "🔐 CISO" as CISO
rectangle "🏗️ Motor Owners" as Owners

Board --> DPO : "Reporta directamente"
DPO --> PrivacyTeam : "Dirige"
DPO --> Legal : "Consulta"
DPO --> CISO : "Coordina"
PrivacyTeam --> Owners : "Asesora"

note right of DPO
  **Independencia:**
  - Reporta al Board
  - No recibe instrucciones
  - Presupuesto propio
  - No puede ser despedido
  - por ejercer sus funciones
end note

@enduml
```

### 13.2. Responsabilidades del DPO

1. **Informar y asesorar** al responsable del tratamiento y a los empleados
2. **Supervisar el cumplimiento** del GDPR y regulaciones locales
3. **Asesorar sobre DPIAs** y supervisar su realización
4. **Cooperar con autoridades** de control (AAIP, AEPD, ANPD)
5. **Actuar como punto de contacto** para titulares de datos
6. **Mantener registro** de actividades de tratamiento
7. **Gestionar brechas** de datos y notificaciones
8. **Capacitar** a empleados en privacidad

### 13.3. Registro de Actividades de Tratamiento (ROPA)

```typescript
interface ROPARecord {
  processingId: string;
  controller: string; // HAYATE
  processor?: string; // Third-party (AWS, SendGrid, etc.)
  purposes: string[];
  legalBasis: 'consent' | 'contract' | 'legal_obligation' | 'vital_interest' | 'public_interest' | 'legitimate_interest';
  categoriesOfDataSubjects: string[];
  categoriesOfPersonalData: string[];
  recipients: string[];
  internationalTransfers: {
    country: string;
    mechanism: string;
  }[];
  retentionPeriod: string;
  securityMeasures: string[];
  dpiRequired: boolean;
  lastReview: Date;
  nextReview: Date;
}
```

---

## 14. Implementación por Motor

### 14.1. Matriz de Responsabilidades de Privacidad

| Motor | Responsabilidad de Privacidad | PETs Implementadas |
|-------|-------------------------------|-------------------|
| **HITO** | Gestión de consentimiento, preferencias, DSAR | ZKP, crypto-shredding |
| **KIZUSHI** | Audit trail, retención, Legal Hold, WORM | PQC signatures, LTV |
| **OMOTE** | Publication Firewall, transparencia, donaciones | ZKP, differential privacy |
| **RESCUE** | Anonimato de denunciantes, evidencia | ZKP, confidential computing |
| **VITA** | Historias clínicas, datos de salud | Encryption, access control |
| **MATCH** | Datos de adoptantes, matching | ZKP, pseudonymization |
| **HOUSHI** | Expedientes legales, denuncias | ZKP, confidential computing |
| **KIDŌ** | Datos locales en dispositivos | SQLCipher, TEE, crypto-shredding |
| **UMA** | Identidad de equinos (no PII humana) | DIDs, VCs |
| **VAL** | Datos de competiciones | Pseudonymization |
| **KAIFUKU** | Datos de rehabilitación | Encryption |
| **SHŪTEN** | Datos de retiro | Encryption |
| **MEMORIA** | Datos de fallecimiento | Encryption, LTV |
| **TENPO** | Datos de instalaciones | Encryption |
| **TSUNAGU** | Integraciones externas | Tokenization, encryption |
| **KIZUNA** | Relaciones ReBAC | ZKP para privacidad de relaciones |
| **NOTIFY** | Comunicaciones | Consent management |

### 14.2. Publication Firewall (OMOTE)

**Implementación de sanitización de PII:**

```typescript
// publication-firewall.ts
import { PII_Detector, Sanitizer } from '@hayate/privacy';

class PublicationFirewall {
  private piiDetector: PII_Detector;
  private sanitizer: Sanitizer;
  
  constructor() {
    this.piiDetector = new PII_Detector();
    this.sanitizer = new Sanitizer();
  }
  
  async sanitizeForPublication(content: PublicationContent): Promise<SanitizedContent> {
    // 1. Detect PII
    const piiFound = await this.piiDetector.detect(content.text);
    
    // 2. Apply sanitization rules
    const sanitized = await this.sanitizer.apply(content, piiFound, {
      // Remove exact locations
      location: 'generalize', // Buenos Aires, Argentina (not exact coords)
      // Remove denunciante identity
      denunciante: 'remove',
      // Remove medical details
      medicalDetails: 'summarize',
      // Keep general story
      story: 'keep'
    });
    
    // 3. Verify no PII remains
    const verification = await this.piiDetector.verify(sanitized.text);
    if (!verification.isClean) {
      throw new PublicationFirewallError('PII still detected after sanitization');
    }
    
    // 4. Log in KIZUSHI
    await kizushi.logEvent({
      type: 'ContentSanitized',
      contentId: content.id,
      piiRemoved: piiFound.length,
      timestamp: new Date()
    });
    
    return sanitized;
  }
}
```

---

## 15. Métricas y Monitoreo

### 15.1. KPIs de Privacidad

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Consentimiento granular** | > 95% usuarios | HITO consent records | Mensual |
| **DSAR fulfillment rate** | 100% within 30 days | DSAR tracking | Mensual |
| **Data breaches** | 0 críticos | Incident tracking | Continuo |
| **DPIA completion** | 100% for high-risk | DPIA registry | Trimestral |
| **Retention policy compliance** | 100% | Automated audit | Trimestral |
| **Crypto-shredding success** | 100% | Key destruction logs | Por solicitud |
| **ZKP verification success** | > 99% | Verification logs | Continuo |
| **Privacy training completion** | 100% employees | LMS tracking | Anual |
| **Third-party compliance** | 100% | Vendor assessments | Anual |
| **User trust score** | > 8/10 | Surveys | Semestral |

### 15.2. Dashboard de Privacidad

```typescript
// privacy-dashboard.ts
interface PrivacyDashboard {
  consent: {
    totalUsers: number;
    granularConsentRate: number; // percentage
    revokedConsentCount: number;
    zkpVerifiedCount: number;
  };
  dsar: {
    totalRequests: number;
    fulfilledOnTime: number;
    averageFulfillmentTime: number; // days
    pendingRequests: number;
  };
  breaches: {
    totalIncidents: number;
    criticalIncidents: number;
    averageResponseTime: number; // hours
    notificationsSent: number;
  };
  retention: {
    totalRecords: number;
    recordsArchived: number;
    recordsDeleted: number;
    legalHoldsActive: number;
  };
  compliance: {
    gdprCompliance: number; // percentage
    ley25326Compliance: number;
    lgpdCompliance: number;
    ccpaCompliance: number;
  };
  lastUpdated: Date;
}
```

---

## 16. ADRs de Privacidad

### 16.1. ADR-PRIV-001: Consentimiento Granular con ZKP

- **Estado**: Aceptado
- **Contexto**: Los usuarios necesitan probar consentimiento sin revelar detalles sensibles (ej: "soy mayor de edad" sin revelar fecha de nacimiento).
- **Decisión**: Implementar consentimiento granular con ZKP (zk-STARKs) para verificación sin revelación.
- **Consecuencias**:
  - ✅ Privacidad máxima de usuarios
  - ✅ Cumplimiento de GDPR Art. 7
  - ✅ Verificación criptográfica
  - ⚠️ Complejidad de implementación de ZKP
  - ⚠️ Overhead computacional
  - ⚠️ Requiere educación de usuarios

### 16.2. ADR-PRIV-002: Crypto-Shredding para Derecho al Olvido

- **Estado**: Aceptado
- **Contexto**: GDPR Art. 17 requiere derecho al olvido, pero datos en WORM no pueden eliminarse físicamente.
- **Decisión**: Implementar crypto-shredding (destrucción de claves) para hacer datos inaccesibles sin eliminarlos físicamente.
- **Consecuencias**:
  - ✅ Cumplimiento de derecho al olvido
  - ✅ Compatibilidad con WORM storage
  - ✅ Audit trail de eliminación
  - ⚠️ Datos técnicamente existen pero inaccesibles
  - ⚠️ Requiere gestión cuidadosa de claves
  - ⚠️ No aplicable a datos con Legal Hold

### 16.3. ADR-PRIV-003: Differential Privacy para Métricas Públicas

- **Estado**: Aceptado
- **Contexto**: El dashboard de transparencia (OMOTE) muestra métricas de impacto, pero puede revelar datos de santuarios pequeños.
- **Decisión**: Aplicar Differential Privacy (epsilon < 1.0) a todas las métricas públicas derivadas de datos personales.
- **Consecuencias**:
  - ✅ Privacidad de santuarios pequeños protegida
  - ✅ Transparencia pública mantenida
  - ✅ Cumplimiento de GDPR y CCPA
  - ⚠️ Pérdida de precisión en métricas (ruido agregado)
  - ⚠️ Complejidad de calibrar epsilon
  - ⚠️ Requiere validación de utilidad de datos

### 16.4. ADR-PRIV-004: Federated Learning para Datos Clínicos

- **Estado**: Aceptado
- **Contexto**: Los santuarios no pueden compartir datos clínicos crudos por privacidad y competencia.
- **Decisión**: Usar Federated Learning para entrenar modelos de diagnóstico sin centralizar datos.
- **Consecuencias**:
  - ✅ Privacidad preservada (datos nunca salen del santuario)
  - ✅ Modelos más robustos (entrenados con datos diversos)
  - ✅ Cumplimiento de GDPR y regulaciones locales
  - ⚠️ Complejidad de infraestructura (orquestación de nodos)
  - ⚠️ Overhead de comunicación (gradient updates)
  - ⚠️ Requiere estandarización de features entre santuarios

### 16.5. ADR-PRIV-005: Legal Hold con PQC + LTV

- **Estado**: Aceptado
- **Contexto**: Los datos bajo Legal Hold deben mantenerse inmutables y verificables por 20+ años.
- **Decisión**: Implementar Legal Hold con firmas PQC + LTV en KIZUSHI WORM.
- **Consecuencias**:
  - ✅ Validez legal 20+ años garantizada
  - ✅ Inmutabilidad criptográfica
  - ✅ Cumplimiento de regulaciones de retención
  - ⚠️ Costo de almacenamiento WORM
  - ⚠️ Complejidad de gestión de Legal Hold
  - ⚠️ Requiere coordinación con Legal Counsel

### 16.6. ADR-PRIV-006: DPO Independiente con Reporte al Board

- **Estado**: Aceptado
- **Contexto**: GDPR y otras regulaciones requieren un DPO independiente con autoridad para tomar decisiones de privacidad.
- **Decisión**: Designar DPO con reporte directo al Board, independencia operativa y presupuesto propio.
- **Consecuencias**:
  - ✅ Cumplimiento de requisitos regulatorios
  - ✅ Independencia en decisiones de privacidad
  - ✅ Autoridad para detener tratamientos de datos
  - ⚠️ Costo de posición senior
  - ⚠️ Posibles conflictos con objetivos de negocio
  - ⚠️ Requiere capacitación continua en regulaciones

### 16.7. ADR-PRIV-007: Privacy by Design con PETs Nativas

- **Estado**: Aceptado
- **Contexto**: La privacidad no puede depender solo de controles organizativos; se necesitan tecnologías que la garanticen.
- **Decisión**: Adoptar PETs (ZKP, Confidential Computing, Federated Learning, Differential Privacy) como estándar para datos sensibles.
- **Consecuencias**:
  - ✅ Privacidad garantizada criptográficamente
  - ✅ Cumplimiento de privacy by design
  - ✅ Diferenciador competitivo
  - ⚠️ Complejidad criptográfica muy alta
  - ⚠️ Overhead computacional
  - ⚠️ Requiere expertise especializado

---

## 17. Referencias Cruzadas

### 17.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **09_Cryptographic_Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | PQC, ZKP, LTV para privacidad |
| **10_AI_Ethics_Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Privacidad en IA |
| **Ethical_Framework** | `00_Global/F_Negocio_Etica/Ethical_Framework.md` | Principios éticos de privacidad |
| **Security_Threat_Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Amenazas a privacidad |
| **Data_Strategy** | `00_Global/C_Seguridad_Datos/Data_Strategy.md` | Arquitectura de datos |
| **HITO_Engine_Architecture** | `00_Global/B_Arquitectura/HITO_Engine_Architecture.md` | Gestión de consentimiento |
| **KIZUSHI_Engine_Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | Retención y WORM |
| **OMOTE_Engine_Architecture** | `00_Global/B_Arquitectura/OMOTE_Engine_Architecture.md` | Publication Firewall |

### 17.2. Estándares y Regulaciones Externas

| Estándar/Regulación | Organización | URL | Aplicación |
|---------------------|--------------|-----|------------|
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos UE |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos AR |
| **LGPD** | Brasil | http://www.planalto.gov.br/ | Protección de datos BR |
| **CCPA/CPRA** | California | https://oag.ca.gov/privacy/ccpa | Privacidad consumidores CA |
| **ISO 27701** | ISO | https://www.iso.org/ | Privacy Information Management |
| **NIST Privacy Framework** | NIST | https://www.nist.gov/privacy-framework | Privacy risk management |
| **OECD Privacy Guidelines** | OECD | https://www.oecd.org/ | Global privacy principles |
| **ePrivacy Directive** | UE | https://eur-lex.europa.eu/ | Electronic communications privacy |
| **COPPA** | FTC (US) | https://www.ftc.gov/ | Children's online privacy |
| **PIPEDA** | Canadá | https://www.priv.gc.ca/ | Canadian privacy law |

### 17.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Consent Management** | OneTrust, TrustArc, Cookiebot | Consent tracking |
| **Privacy Management** | OneTrust Privacy, BigID | DSAR, ROPA, DPIA |
| **Data Discovery** | BigID, Varonis, OneTrust | PII discovery and classification |
| **Data Masking** | Delphix, Informatica, Imperva | Test data management |
| **Differential Privacy** | Google DP Library, OpenDP, SmartNoise | Privacy-preserving analytics |
| **Federated Learning** | TensorFlow Federated, PySyft, Flower | Distributed ML |
| **ZKP Libraries** | Circom, SnarkJS, StarkWare | Zero-knowledge proofs |
| **Key Management** | AWS KMS, HashiCorp Vault, Thales HSM | Crypto-shredding |
| **Breach Notification** | OneTrust Breach, RSA NetWitness | Incident response |
| **Privacy Training** | KnowBe4, SANS | Employee awareness |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Privacy, Retention and Consent Framework con 10 principios, marco regulatorio multi-jurisdicción, clasificación de datos, ciclo de vida, consentimiento granular con ZKP, derechos ARCO+, políticas de retención, Legal Hold, PETs, DPIA, data breach response, transferencias internacionales, gobernanza DPO, implementación por motor, métricas y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** DPIA Template (`00_Global/G_Gobierno_Documental/Templates/DPIA_Template.md`)
- **Anexo B:** ROPA Template (`00_Global/G_Gobierno_Documental/Templates/ROPA_Template.md`)
- **Anexo C:** Data Breach Notification Template (`00_Global/G_Gobierno_Documental/Templates/Breach_Notification_Template.md`)
- **Anexo D:** Consent Record Schema (`00_Global/G_Gobierno_Documental/Schemas/Consent_Record_Schema.json`)
- **Anexo E:** Privacy Policy Template (`00_Global/G_Gobierno_Documental/Templates/Privacy_Policy_Template.md`)
- **Anexo F:** Data Processing Agreement Template (`00_Global/G_Gobierno_Documental/Templates/DPA_Template.md`)
- **Anexo G:** SCCs Template (`00_Global/G_Gobierno_Documental/Templates/SCCs_Template.md`)
- **Anexo H:** GDPR Full Text (`https://gdpr.eu/`)
- **Anexo I:** Ley 25.326 Full Text (`http://www.sai.gob.ar/`)
- **Anexo J:** LGPD Full Text (`http://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm`)
- **Anexo K:** CCPA/CPRA Full Text (`https://oag.ca.gov/privacy/ccpa`)
- **Anexo L:** ISO 27701 Standard (`https://www.iso.org/standard/71670.html`)
- **Anexo M:** NIST Privacy Framework (`https://www.nist.gov/privacy-framework`)
- **Anexo N:** OpenDP Documentation (`https://docs.opendp.org/`)
- **Anexo O:** TensorFlow Federated (`https://www.tensorflow.org/federated`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Privacidad como derecho fundamental en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔒 Este documento contiene el marco de privacidad, retención y consentimiento. Acceso obligatorio para DPO, Legal, CISO y equipos de desarrollo.</i>
</div>