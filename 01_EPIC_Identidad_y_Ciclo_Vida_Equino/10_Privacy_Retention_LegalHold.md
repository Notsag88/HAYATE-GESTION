# 10_Privacy_Retention_LegalHold — Políticas de Privacidad, Retención y Legal Hold del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Privacidad y Retención — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por DPO, CISO, Legal Counsel, auditores de privacidad (GDPR, Ley 25.326, LGPD) y reguladores  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Privacidad en UMA](#2-principios-de-privacidad-en-uma)
- [3. Clasificación de Datos del Motor UMA](#3-clasificación-de-datos-del-motor-uma)
- [4. Políticas de Retención por Tipo de Dato](#4-políticas-de-retención-por-tipo-de-dato)
- [5. Legal Hold y Casos Especiales](#5-legal-hold-y-casos-especiales)
- [6. Consentimiento Granular](#6-consentimiento-granular)
- [7. Derechos ARCO+ para Titulares](#7-derechos-arco-para-titulares)
- [8. Publication Firewall para Perfiles de Equinos](#8-publication-firewall-para-perfiles-de-equinos)
- [9. Crypto-Shredding y Derecho al Olvido](#9-crypto-shredding-y-derecho-al-olvido)
- [10. Integración con HITO y KIZUSHI](#10-integración-con-hito-y-kizushi)
- [11. Casos Especiales de Privacidad](#11-casos-especiales-de-privacidad)
- [12. Audit Trail de Privacidad](#12-audit-trail-de-privacidad)
- [13. Métricas y Monitoreo](#13-métricas-y-monitoreo)
- [14. ADRs de Privacidad](#14-adrs-de-privacidad)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Privacy, Retention and Legal Hold** define las **políticas específicas de privacidad, retención de datos y Legal Hold** para el motor UMA (馬) en el ecosistema HAYATE. Establece cómo se clasifican, protegen, retienen y eliminan los datos de identidad equina, propietarios, genealogía y documentos, garantizando cumplimiento con **GDPR, Ley 25.326 (Argentina), LGPD (Brasil), CCPA/CPRA (California)** y principios de **Privacy by Design**.

### 1.2. Propósito

1. **Clasificar datos** del motor UMA por nivel de sensibilidad
2. **Definir políticas de retención** específicas por tipo de dato
3. **Establecer procedimientos de Legal Hold** para casos judiciales
4. **Implementar consentimiento granular** para tratamiento de datos
5. **Garantizar derechos ARCO+** de titulares (propietarios, adoptantes, denunciantes)
6. **Proteger privacidad** mediante Publication Firewall y ZKP
7. **Habilitar crypto-shredding** para derecho al olvido
8. **Integrar con HITO** para gestión de consentimiento
9. **Integrar con KIZUSHI** para audit trail inmutable
10. **Manejar casos especiales** (denunciantes, menores, datos sensibles)

### 1.3. Alcance

Este documento cubre:

- ✅ **Clasificación de datos** específicos de UMA (DID, microchip, UELN, genealogía, propiedad, documentos)
- ✅ **Políticas de retención** por tipo de dato con plazos específicos
- ✅ **Legal Hold** para casos judiciales (maltrato, denuncias, investigaciones)
- ✅ **Consentimiento granular** con ZKP proofs
- ✅ **Derechos ARCO+** (acceso, rectificación, cancelación, oposición, portabilidad, olvido, limitación)
- ✅ **Publication Firewall** para perfiles públicos de equinos
- ✅ **Crypto-shredding** para eliminación segura
- ✅ **Integración con HITO** (gestión de consentimiento)
- ✅ **Integración con KIZUSHI** (audit trail con PQC + LTV)
- ✅ **Casos especiales** (denunciantes anónimos, menores de edad, datos sensibles)
- ✅ **Audit trail** de todas las operaciones de privacidad
- ✅ **Métricas y monitoreo** de cumplimiento

### 1.4. No Alcance

- ❌ Privacidad de datos clínicos (→ **VITA**)
- ❌ Privacidad de operativos de rescate (→ **RESCUE**)
- ❌ Privacidad de adopciones (→ **MATCH**)
- ❌ Privacidad de actores humanos (→ **HITO**)
- ❌ Framework global de privacidad (→ `11_Privacy_Framework.md` de 00_Global)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `11_Privacy_Framework.md` (00_Global) | **Regido por**: sigue el framework global |
| `08_SHUGO_Authorization_Matrix.md` | **Protege**: control de acceso a datos |
| `05_Data_Dictionary.md` | **Clasifica**: datos según diccionario |
| `04_Identifier_Standards.md` | **Protege**: identificadores sensibles |
| `HITO_Engine_Architecture.md` | **Integra**: gestión de consentimiento |
| `KIZUSHI_Engine_Architecture.md` | **Audita**: trail inmutable |

---

## 2. Principios de Privacidad en UMA

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **PRIV1** | **Privacy by Design** | Privacidad integrada desde la arquitectura | ZKP, encryption, minimization |
| **PRIV2** | **Privacy by Default** | Máxima privacidad por defecto | Opt-in, no opt-out |
| **PRIV3** | **Data Minimization** | Solo datos estrictamente necesarios | Field-level validation |
| **PRIV4** | **Purpose Limitation** | Datos solo para fines declarados | Consentimiento granular |
| **PRIV5** | **Storage Limitation** | Retención limitada al propósito | Políticas automáticas |
| **PRIV6** | **Accuracy** | Datos exactos y actualizados | Validación en ingesta |
| **PRIV7** | **Integrity & Confidentiality** | Seguridad técnica y organizativa | PQC, TEE, WORM |
| **PRIV8** | **Accountability** | Demostrar cumplimiento | Audit trails en KIZUSHI |
| **PRIV9** | **User Empowerment** | Usuarios controlan sus datos | Preference center, portability |
| **PRIV10** | **Transparency** | Procesos de datos visibles | Privacy notices claros |

### 2.2. Comparación: Privacidad Tradicional vs. HAYATE/UMA

| Aspecto | Tradicional | HAYATE/UMA |
|---------|-------------|------------|
| **Clasificación** | Básica (público/privado) | 5 niveles con tratamiento específico |
| **Retención** | "Hasta que se necesite" | Políticas automáticas con Legal Hold |
| **Consentimiento** | Checkbox genérico | Granular por propósito + ZKP |
| **Derecho al olvido** | Eliminación manual | Crypto-shredding automático |
| **Portabilidad** | CSV básico | JSON + FHIR + Verifiable Credentials |
| **Audit** | Logs básicos | KIZUSHI WORM + PQC + LTV |
| **Publicación** | Todo o nada | Publication Firewall granular |
| **Casos especiales** | No considerados | Denunciantes, menores, sensibles |

---

## 3. Clasificación de Datos del Motor UMA

### 3.1. Niveles de Sensibilidad

| Nivel | Emoji | Descripción | Ejemplos en UMA | Tratamiento |
|-------|-------|-------------|-----------------|-------------|
| **Público** | 🟢 | Datos destinados a publicación | Nombre del equino, raza, sexo, foto de perfil | Publication Firewall |
| **Interno** | 🔵 | Datos operacionales no sensibles | ID interno, version, timestamps | Access control básico |
| **Confidencial** | 🟡 | PII estándar | Email de propietario, teléfono, dirección | Cifrado AES-256-GCM |
| **Restringido** | 🟠 | Datos sensibles (GDPR Art. 9) | Microchip completo, UELN, genealogía DNA, documentos legales | PQC + ZKP + Confidential Computing |
| **Crítico** | 🔴 | Datos con riesgo vital o legal | Identidad de denunciantes, Legal Hold, claves criptográficas | ZKP + TEE + WORM + Legal Hold |

### 3.2. Matriz de Clasificación por Entidad

| Entidad | Atributo | Nivel | Base Legal | Retención |
|---------|----------|-------|------------|-----------|
| **Equino** | `did` | 🟢 Público | Consentimiento | Permanente |
| **Equino** | `nombre` | 🟢 Público | Consentimiento | Permanente |
| **Equino** | `raza` | 🟢 Público | Consentimiento | Permanente |
| **Equino** | `sexo` | 🟢 Público | Consentimiento | Permanente |
| **Equino** | `fecha_nacimiento` | 🟢 Público | Consentimiento | Permanente |
| **Equino** | `capa` | 🟢 Público | Consentimiento | Permanente |
| **Equino** | `estado_vital` | 🟢 Público | Consentimiento | Permanente |
| **Equino** | `tenant_id` | 🔵 Interno | Contrato | Duración relación + 7 años |
| **Identificador** | `tipo` | 🟢 Público | Consentimiento | Permanente |
| **Identificador** | `valor` (microchip) | 🟠 Restringido | GDPR Art. 9 | Permanente |
| **Identificador** | `valor` (UELN) | 🟢 Público | Consentimiento | Permanente |
| **Identificador** | `organismo_certificador` | 🟡 Confidencial | Contrato | 10 años |
| **Identificador** | `fecha_verificacion` | 🔵 Interno | Operacional | 10 años |
| **Propietario** | `actor_did` | 🟠 Restringido | GDPR Art. 9 | Duración relación + 7 años |
| **Propietario** | `tipo` | 🟡 Confidencial | Contrato | Duración relación + 7 años |
| **Propietario** | `fecha_adquisicion` | 🟡 Confidencial | Contrato | Duración relación + 7 años |
| **Propietario** | `documento_transferencia` | 🔴 Crítico | Legal | Permanente + Legal Hold |
| **Genealogía** | `padre_did`, `madre_did` | 🟢 Público | Consentimiento | Permanente |
| **Genealogía** | `certificado_dna` | 🟠 Restringido | GDPR Art. 9 | Permanente |
| **Genealogía** | `coeficiente_consanguinidad` | 🟡 Confidencial | Contrato | Permanente |
| **Documento** | `url` | 🟠 Restringido | Contrato | Según tipo |
| **Documento** | `hash_sha512` | 🔵 Interno | Operacional | Permanente |
| **Documento** | `firma_pqc` | 🔴 Crítico | Legal | Permanente + LTV |
| **Documento** | `ltv_archive_ref` | 🔴 Crítico | Legal | Permanente + LTV |

### 3.3. Diagrama de Flujo de Clasificación

```plantuml
@startuml Data_Classification_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Clasificación de Datos — UMA (疾風)

start

:Dato ingresa al sistema;

:Clasificar según matriz;

if (¿Nivel Público?) then (Sí)
    :Aplicar Publication Firewall;
    :Permitir acceso sin auth;
else (No)
    if (¿Nivel Interno?) then (Sí)
        :Access control básico;
        :Log en KIZUSHI;
    else (No)
        if (¿Nivel Confidencial?) then (Sí)
            :Cifrar con AES-256-GCM;
            :Access control RBAC;
            :Log en KIZUSHI;
        else (No)
            if (¿Nivel Restringido?) then (Sí)
                :Cifrar con PQC;
                :ZKP para verificación;
                :Access control ABAC + ReBAC;
                :Log en KIZUSHI con PQC;
            else (No - Crítico)
                :Cifrar con PQC + TEE;
                :Legal Hold automático;
                :WORM storage;
                :Log en KIZUSHI con PQC + LTV;
            endif
        endif
    endif
endif

stop

@enduml
```

---

## 4. Políticas de Retención por Tipo de Dato

### 4.1. Tabla de Retención

| Tipo de Dato | Retención Activa | Archivado en Frío | Eliminación | Base Legal |
|--------------|------------------|-------------------|-------------|------------|
| **DID de equino** | Permanente | N/A | Nunca | Identidad soberana |
| **Microchip** | Permanente | N/A | Nunca | ISO 11784/11785 |
| **UELN** | Permanente | N/A | Nunca | WAHO standard |
| **Nombre del equino** | Permanente | N/A | Nunca | Identidad |
| **Datos de propietario (PII)** | Duración relación + 7 años | 7 años | Auto | GDPR Art. 5, Ley 25.326 |
| **Documentos legales (contratos)** | Permanente | N/A | Nunca | Código Civil, Legal Hold |
| **Certificados con PQC + LTV** | Permanente | N/A | Nunca | RFC 3126, eIDAS 2.0 |
| **Genealogía y DNA** | Permanente | N/A | Nunca | Stud Books, FEI |
| **Fotos y multimedia** | 10 años | 20 años | Auto | Consentimiento |
| **Logs de auditoría** | 1 año | 7 años | Auto | ISO 27001, SOC 2 |
| **Datos de denunciantes** | Permanente (anonimizados) | N/A | Nunca | Ley 14.346, protección testigos |
| **Legal Hold data** | Indefinida | N/A | Nunca | Orden judicial |
| **Consentimientos** | Permanente + 7 años post-revocación | 7 años | Auto | GDPR Art. 7 |
| **Datos de menores** | Hasta mayoría + 5 años | 5 años | Auto | GDPR Art. 8, COPPA |

### 4.2. Implementación de Políticas de Retención

```typescript
// retention-policy.ts
interface RetentionPolicy {
  dataType: string;
  activeRetention: number; // years
  coldStorageRetention: number; // years
  deletion: 'automatic' | 'manual' | 'never';
  legalHoldOverride: boolean;
  baseLegal: string;
}

const RETENTION_POLICIES: RetentionPolicy[] = [
  {
    dataType: 'equino_did',
    activeRetention: 999, // Permanente
    coldStorageRetention: 0,
    deletion: 'never',
    legalHoldOverride: false,
    baseLegal: 'Identidad soberana'
  },
  {
    dataType: 'propietario_pii',
    activeRetention: 7,
    coldStorageRetention: 7,
    deletion: 'automatic',
    legalHoldOverride: true,
    baseLegal: 'GDPR Art. 5, Ley 25.326'
  },
  {
    dataType: 'documento_legal',
    activeRetention: 999,
    coldStorageRetention: 0,
    deletion: 'never',
    legalHoldOverride: true,
    baseLegal: 'Código Civil, Legal Hold'
  },
  {
    dataType: 'certificado_pqc_ltv',
    activeRetention: 999,
    coldStorageRetention: 0,
    deletion: 'never',
    legalHoldOverride: true,
    baseLegal: 'RFC 3126, eIDAS 2.0'
  },
  {
    dataType: 'foto_multimedia',
    activeRetention: 10,
    coldStorageRetention: 20,
    deletion: 'automatic',
    legalHoldOverride: true,
    baseLegal: 'Consentimiento'
  },
  {
    dataType: 'audit_log',
    activeRetention: 1,
    coldStorageRetention: 7,
    deletion: 'automatic',
    legalHoldOverride: true,
    baseLegal: 'ISO 27001, SOC 2'
  },
  {
    dataType: 'denunciante_data',
    activeRetention: 999,
    coldStorageRetention: 0,
    deletion: 'never',
    legalHoldOverride: true,
    baseLegal: 'Ley 14.346, protección testigos'
  },
  {
    dataType: 'consentimiento',
    activeRetention: 999,
    coldStorageRetention: 7,
    deletion: 'automatic',
    legalHoldOverride: true,
    baseLegal: 'GDPR Art. 7'
  },
  {
    dataType: 'menor_data',
    activeRetention: 5, // Después de mayoría de edad
    coldStorageRetention: 5,
    deletion: 'automatic',
    legalHoldOverride: true,
    baseLegal: 'GDPR Art. 8, COPPA'
  }
];

class RetentionService {
  public async applyRetentionPolicy(dataType: string, recordId: string): Promise<void> {
    const policy = RETENTION_POLICIES.find(p => p.dataType === dataType);
    
    if (!policy) {
      throw new Error(`No retention policy for data type: ${dataType}`);
    }
    
    // Check if Legal Hold is active
    const legalHold = await legalHoldService.isActive(recordId);
    if (legalHold) {
      console.log(`Record ${recordId} under Legal Hold, skipping retention`);
      return;
    }
    
    const record = await this.getRecord(dataType, recordId);
    const ageInYears = this.calculateAge(record.created_at);
    
    if (ageInYears >= policy.activeRetention + policy.coldStorageRetention) {
      if (policy.deletion === 'automatic') {
        await this.deleteRecord(dataType, recordId);
        await kizushi.logEvent({
          type: 'RecordDeletedByRetention',
          dataType,
          recordId,
          policy,
          timestamp: new Date()
        });
      } else if (policy.deletion === 'manual') {
        await this.flagForManualDeletion(dataType, recordId);
      }
      // 'never' = no action
    } else if (ageInYears >= policy.activeRetention) {
      // Move to cold storage
      await this.moveToColdStorage(dataType, recordId);
    }
  }
  
  private async deleteRecord(dataType: string, recordId: string): Promise<void> {
    // Crypto-shredding: destroy encryption keys
    await kms.destroyKey(`data:${dataType}:${recordId}`);
    
    // Mark as deleted (soft delete)
    await database.update(dataType, recordId, {
      deleted_at: new Date(),
      deletion_reason: 'retention_policy'
    });
  }
  
  private async moveToColdStorage(dataType: string, recordId: string): Promise<void> {
    // Move to S3 Glacier or equivalent
    const record = await database.get(dataType, recordId);
    await s3Glacier.put(`cold/${dataType}/${recordId}`, record);
    
    // Remove from active storage
    await database.delete(dataType, recordId);
  }
}
```

### 4.3. Automated Retention Enforcement

**Cron job diario:**

```typescript
// retention-cron.ts
import { CronJob } from 'cron';

const retentionJob = new CronJob('0 2 * * *', async () => {
  // Ejecutar a las 2 AM todos los días
  
  const dataTypes = RETENTION_POLICIES.map(p => p.dataType);
  
  for (const dataType of dataTypes) {
    const records = await database.getRecordsOlderThan(
      dataType,
      new Date(Date.now() - 365 * 24 * 60 * 60 * 1000) // 1 año
    );
    
    for (const record of records) {
      try {
        await retentionService.applyRetentionPolicy(dataType, record.id);
      } catch (error) {
        logger.error('Retention policy failed', {
          dataType,
          recordId: record.id,
          error
        });
      }
    }
  }
  
  logger.info('Retention policy enforcement completed');
});

retentionJob.start();
```

---

## 5. Legal Hold y Casos Especiales

### 5.1. Legal Hold Protocol

**Definición:** Suspensión temporal o permanente de la eliminación de datos debido a litigios, investigaciones o requerimientos regulatorios.

**Activación:**

```typescript
// legal-hold.ts
interface LegalHold {
  holdId: string;
  caseId: string;
  reason: string;
  requestedBy: string; // Legal Counsel DID
  approvedBy: string; // DPO + CISO DIDs
  startDate: Date;
  endDate?: Date; // null = indefinido
  affectedDataTypes: string[];
  affectedRecords: string[];
  pqcSignature: FirmaHibrida;
  status: 'active' | 'released' | 'expired';
}

class LegalHoldService {
  public async activate(hold: LegalHold): Promise<void> {
    // 1. Validar aprobación dual (Legal + DPO)
    if (!hold.approvedBy.includes('dpo@hayate.io')) {
      throw new Error('Legal Hold requires DPO approval');
    }
    
    // 2. Registrar en KIZUSHI con PQC + LTV
    await kizushi.logEvent({
      type: 'LegalHoldActivated',
      holdId: hold.holdId,
      caseId: hold.caseId,
      reason: hold.reason,
      requestedBy: hold.requestedBy,
      approvedBy: hold.approvedBy,
      startDate: hold.startDate,
      pqcSignature: hold.pqcSignature,
      ltvEnabled: true,
      timestamp: new Date()
    });
    
    // 3. Suspender políticas de retención para datos afectados
    for (const recordId of hold.affectedRecords) {
      await retentionService.suspendDeletion(recordId, hold.holdId);
    }
    
    // 4. Notificar a data owners
    for (const dataType of hold.affectedDataTypes) {
      await notifyService.send({
        recipient: `${dataType}-owner@hayate.io`,
        type: 'legal_hold_activated',
        holdId: hold.holdId,
        reason: hold.reason
      });
    }
    
    // 5. Bloquear solicitudes de derecho al olvido
    for (const recordId of hold.affectedRecords) {
      await hitoService.blockDeletionRequests(recordId, hold.holdId);
    }
  }
  
  public async release(holdId: string): Promise<void> {
    const hold = await kizushi.getLegalHold(holdId);
    
    if (hold.status !== 'active') {
      throw new Error(`Legal Hold ${holdId} is not active`);
    }
    
    // 1. Actualizar estado
    hold.status = 'released';
    hold.endDate = new Date();
    
    // 2. Reanudar políticas de retención
    for (const recordId of hold.affectedRecords) {
      await retentionService.resumeDeletion(recordId, holdId);
    }
    
    // 3. Desbloquear solicitudes de derecho al olvido
    for (const recordId of hold.affectedRecords) {
      await hitoService.unblockDeletionRequests(recordId, holdId);
    }
    
    // 4. Log en KIZUSHI
    await kizushi.logEvent({
      type: 'LegalHoldReleased',
      holdId,
      endDate: hold.endDate,
      pqcSignature: await signWithPQC(holdId),
      timestamp: new Date()
    });
  }
  
  public async isActive(recordId: string): Promise<boolean> {
    const holds = await kizushi.getActiveLegalHolds();
    return holds.some(h => h.affectedRecords.includes(recordId));
  }
}
```

### 5.2. Casos Especiales de Legal Hold

| Caso | Duración | Datos Afectados | Aprobación Requerida |
|------|----------|-----------------|---------------------|
| **Denuncia de maltrato** | Indefinida (hasta resolución judicial) | Equino, propietario, denunciante, evidencia | Legal Counsel + DPO + CISO |
| **Investigación SENASA** | 5 años o hasta resolución | Equino, certificados sanitarios, veterinario | Legal Counsel + DPO |
| **Litigio de propiedad** | Indefinida (hasta sentencia) | Equino, propietarios, documentos de transferencia | Legal Counsel + DPO |
| **Auditoría regulatoria** | 7 años | Todos los datos del tenant auditado | DPO + CISO |
| **Solicitud judicial** | Según orden judicial | Datos específicos solicitados | Legal Counsel + DPO + Juez |

### 5.3. Notificación de Legal Hold

```typescript
// legal-hold-notification.ts
class LegalHoldNotification {
  public async notifyAffectedParties(hold: LegalHold): Promise<void> {
    const template = `
      Estimado/a,
      
      Le informamos que se ha activado una retención legal (Legal Hold) sobre los datos relacionados con el caso ${hold.caseId}.
      
      **Motivo:** ${hold.reason}
      
      **Datos afectados:**
      ${hold.affectedDataTypes.join(', ')}
      
      **Duración:** ${hold.endDate ? `Hasta ${hold.endDate.toISOString()}` : 'Indefinida'}
      
      Durante este período, los datos no pueden ser modificados ni eliminados, incluso si usted ejerce su derecho al olvido.
      
      Si tiene preguntas, contacte a nuestro DPO: dpo@hayate.io
      
      Atentamente,
      Equipo Legal HAYATE
    `;
    
    // Notificar a propietarios afectados
    for (const recordId of hold.affectedRecords) {
      const equino = await equinoRepository.findById(recordId);
      if (equino?.propietario_activo) {
        await notifyService.send({
          recipient: equino.propietario_activo.actor_did,
          subject: 'Notificación de Retención Legal',
          body: template,
          priority: 'high'
        });
      }
    }
  }
}
```

---

## 6. Consentimiento Granular

### 6.1. Modelo de Consentimiento para UMA

**Estructura:**

```typescript
interface UMAConsentRecord {
  consentId: string;
  actorDID: string; // DID del propietario o representante legal
  equinoDID: string; // DID del equino (si aplica)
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
  type: 'identity_management' | 'genealogy' | 'publication' | 'research' | 'third_party_sharing';
  description: string;
  mandatory: boolean; // Solo para fines esenciales
  granular: boolean; // Puede revocarse independientemente
}
```

### 6.2. Tipos de Consentimiento en UMA

| Tipo | Descripción | Ejemplo | Revocable |
|------|-------------|---------|-----------|
| **Identidad** | Gestión de DID, microchip, UELN | Registro inicial | ❌ No (esencial) |
| **Genealogía** | Registro de ascendencia y DNA | Stud Book | ✅ Sí |
| **Publicación** | Perfil público en OMOTE | Catálogo de adopción | ✅ Sí |
| **Investigación** | Uso de datos anonimizados para research | Estudios de bienestar animal | ✅ Sí |
| **Third-party** | Compartir con terceros (SENASA, FEI) | Validación de microchip | ✅ Sí |

### 6.3. Preference Center para Propietarios

```typescript
// preference-center.ts
interface UMAUserPreferences {
  actorDID: string;
  equinoPreferences: {
    [equinoDID: string]: {
      publication: {
        profileVisible: boolean;
        showGenealogy: boolean;
        showDocuments: boolean;
        showOwner: boolean;
      };
      research: {
        allowAnonymizedData: boolean;
        allowHealthData: boolean;
      };
      thirdParty: {
        allowSENASA: boolean;
        allowFEI: boolean;
        allowStudBooks: boolean;
        allowInsurance: boolean;
      };
    };
  };
  lastUpdated: Date;
  consentVersion: string;
}

// API endpoint
@Patch('/users/{actorDID}/preferences')
async function updatePreferences(
  actorDID: string,
  preferences: UMAUserPreferences,
  zkpProof?: string
): Promise<Result<UMAUserPreferences, PrivacyError>> {
  // Verificar identidad
  const identity = await hitoService.verifyIdentity(actorDID);
  if (identity.isFailure) {
    return Result.fail(new IdentityVerificationFailedError());
  }
  
  // Verificar ZKP si se proporciona
  if (zkpProof) {
    const zkpValid = await verifyZKP(zkpProof, { actorDID });
    if (!zkpValid) {
      return Result.fail(new ZKPVerificationFailedError());
    }
  }
  
  // Actualizar preferencias
  const updated = await preferenceRepository.update(actorDID, preferences);
  
  // Log en KIZUSHI
  await kizushi.logEvent({
    type: 'PreferencesUpdated',
    actorDID,
    changes: preferences,
    zkpProof,
    timestamp: new Date()
  });
  
  // Notificar a motores afectados
  await eventPublisher.publish(new PreferencesUpdatedEvent(actorDID, preferences));
  
  return Result.ok(updated);
}
```

### 6.4. Consentimiento para Menores de Edad

**Requisitos especiales (GDPR Art. 8, COPPA):**

1. **Verificación de edad**: Solicitar fecha de nacimiento del propietario
2. **Consentimiento parental**: Si es menor de 16 años (GDPR) o 13 años (COPPA), requerir consentimiento verificable de padre/tutor
3. **Lenguaje claro**: Explicar en términos comprensibles para menores
4. **Derecho al olvido reforzado**: Eliminación completa al cumplir mayoría de edad si se solicita

```typescript
// minor-consent.ts
class MinorConsentService {
  private static readonly GDPR_AGE = 16;
  private static readonly COPPA_AGE = 13;
  
  public async verifyParentalConsent(
    actorDID: string,
    birthDate: Date,
    jurisdiction: 'EU' | 'US' | 'AR' | 'BR'
  ): Promise<Result<boolean, Error>> {
    const age = this.calculateAge(birthDate);
    const requiredAge = jurisdiction === 'US' ? MinorConsentService.COPPA_AGE : MinorConsentService.GDPR_AGE;
    
    if (age >= requiredAge) {
      return Result.ok(true); // No requiere consentimiento parental
    }
    
    // Solicitar consentimiento parental verificable
    const parentalConsent = await this.requestParentalConsent(actorDID, jurisdiction);
    
    if (parentalConsent.isFailure) {
      return Result.fail(parentalConsent.error);
    }
    
    return Result.ok(true);
  }
  
  private async requestParentalConsent(
    actorDID: string,
    jurisdiction: string
  ): Promise<Result<boolean, Error>> {
    // Implementar flujo de consentimiento parental verificable
    // (email verification, ID verification, etc.)
    return Result.ok(true); // Placeholder
  }
  
  private calculateAge(birthDate: Date): number {
    const today = new Date();
    let age = today.getFullYear() - birthDate.getFullYear();
    const monthDiff = today.getMonth() - birthDate.getMonth();
    if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())) {
      age--;
    }
    return age;
  }
}
```

---

## 7. Derechos ARCO+ para Titulares

### 7.1. Matriz de Derechos

| Derecho | GDPR | Ley 25.326 | LGPD | CCPA | Implementación en UMA | Plazo |
|---------|------|------------|------|------|----------------------|-------|
| **Acceso** | Art. 15 | Art. 14 | Art. 18 | Sec. 1798.100 | API `/users/{id}/data-export` | 30 días |
| **Rectificación** | Art. 16 | Art. 14 | Art. 18 | Sec. 1798.100 | API de actualización | 30 días |
| **Cancelación (Olvido)** | Art. 17 | Art. 16 | Art. 18 | Sec. 1798.105 | Crypto-shredding | 30 días |
| **Oposición** | Art. 21 | Art. 14 | Art. 18 | Sec. 1798.120 | Preference center | Inmediato |
| **Portabilidad** | Art. 20 | ⚠️ Parcial | Art. 18 | Sec. 1798.100 | JSON + FHIR + VC | 30 días |
| **Limitación** | Art. 18 | ⚠️ Parcial | Art. 18 | ❌ No | Flag en registro | 30 días |
| **No profiling** | Art. 22 | ❌ No | ❌ No | ❌ No | Opt-out de ML | Inmediato |
| **Human review** | Art. 22 | ❌ No | ❌ No | ❌ No | AI Ethics Board | Según caso |

### 7.2. Workflow de DSAR (Data Subject Access Request)

```plantuml
@startuml DSAR_Workflow_UMA
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Workflow de DSAR — UMA (疾風)

actor "Propietario" as Owner
participant "Portal de Privacidad" as Portal
participant "HITO" as HITO
participant "UMA" as UMA
participant "KIZUSHI" as KIZUSHI
participant "DPO" as DPO

Owner -> Portal : "1. Solicita acceso a sus datos"
Portal -> HITO : "2. Verifica identidad (MFA + ZKP)"
HITO -> HITO : "3. Valida consentimiento vigente"
HITO -> UMA : "4. Solicita datos de equinos asociados"
UMA -> UMA : "5. Recopila datos (equinos, identificadores, propietarios, genealogía, documentos)"
UMA --> HITO : "6. Retorna datos (cifrados)"
HITO -> KIZUSHI : "7. Registra solicitud (audit trail)"
HITO -> DPO : "8. Notifica al DPO"
DPO -> DPO : "9. Revisa y aprueba (si es sensible)"
DPO --> HITO : "10. Aprueba exportación"
HITO -> Portal : "11. Genera export (JSON + FHIR + VC)"
Portal -> Owner : "12. Entrega datos (descarga segura)"

note right of KIZUSHI
  **Audit trail:**
  - Solicitud registrada
  - Con firma PQC + LTV
  - En WORM storage
end note

note right of DPO
  **Revisión DPO:**
  - Required for sensitive data
  - 30 day deadline
  - Can request additional verification
end note

@enduml
```

### 7.3. Implementación de Derecho al Olvido

```typescript
// right-to-be-forgotten.ts
async function executeRightToBeForgotten(
  actorDID: string,
  equinoDIDs: string[]
): Promise<Result<void, PrivacyError>> {
  // 1. Verificar identidad
  const identity = await hitoService.verifyIdentity(actorDID);
  if (identity.isFailure) {
    return Result.fail(new IdentityVerificationFailedError());
  }
  
  // 2. Verificar que no hay Legal Hold activo
  for (const equinoDID of equinoDIDs) {
    const legalHold = await kizushi.checkLegalHold(equinoDID);
    if (legalHold.isActive) {
      return Result.fail(new LegalHoldActiveError(
        `Cannot delete data under legal hold: ${legalHold.holdId}`
      ));
    }
  }
  
  // 3. Verificar que no hay obligaciones legales pendientes
  const obligacionesPendientes = await verificarObligacionesLegales(actorDID, equinoDIDs);
  if (obligacionesPendientes.length > 0) {
    return Result.fail(new LegalObligationsPendingError(obligacionesPendientes));
  }
  
  // 4. Destruir claves de cifrado (crypto-shredding)
  const kms = new KeyManagementService();
  for (const equinoDID of equinoDIDs) {
    const userKeys = await kms.getUserKeys(`equino:${equinoDID}`);
    for (const key of userKeys) {
      await kms.destroyKey(key.id);
    }
  }
  
  // 5. Anonimizar datos restantes (para audit trails)
  for (const equinoDID of equinoDIDs) {
    await anonymizeEquinoData(equinoDID);
  }
  
  // 6. Log en KIZUSHI con PQC signature
  await kizushi.logEvent({
    type: 'RightToBeForgottenExecuted',
    actorDID,
    equinoDIDs,
    timestamp: new Date(),
    keysDestroyed: userKeys.length,
    pqcSignature: await signWithPQC(actorDID)
  });
  
  // 7. Notificar al usuario
  await notifyService.send(actorDID, {
    type: 'data_deletion_confirmation',
    template: 'right_to_be_forgotten_executed',
    equinoDIDs
  });
  
  return Result.ok(undefined);
}

async function anonymizeEquinoData(equinoDID: string): Promise<void> {
  // Reemplazar PII con valores anonimizados
  await equinoRepository.update(equinoDID, {
    nombre: `Equino_${generateRandomId()}`,
    propietario_activo: null,
    identificadores: [],
    documentos: [],
    genealogia: null,
    anonymizedAt: new Date(),
    anonymizationMethod: 'crypto-shredding + pseudonymization'
  });
  
  // Mantener datos no-PII para analytics
  // (estado_vital, fecha_registro, tenant_id anonimizado)
}
```

---

## 8. Publication Firewall para Perfiles de Equinos

### 8.1. Reglas de Sanitización

**Datos que NUNCA se publican:**

| Dato | Razón | Alternativa Pública |
|------|-------|---------------------|
| **Microchip completo** | Puede usarse para rastreo | `032****012` (solo primeros 3 y últimos 3) |
| **UELN completo** | Identificador único | `ARG****890` |
| **DID completo** | Identidad soberana | `did:hayate:****0000` |
| **Propietario DID** | PII del propietario | No se muestra |
| **Ubicación exacta** | Seguridad del equino | Región general (ej: "Buenos Aires, Argentina") |
| **Documentos legales** | Confidencialidad | Solo tipo de documento (ej: "Certificado de nacimiento") |
| **Historial médico detallado** | Privacidad clínica | Resumen general (ej: "En buen estado de salud") |
| **Fecha de nacimiento exacta** | Puede usarse para identificar | Año de nacimiento (ej: "2020") |
| **Genealogía completa** | Puede revelar criadores | Solo padres (opcional) |
| **Fotos con EXIF** | Metadata de ubicación | Fotos sanitizadas (sin EXIF) |

**Datos que SÍ se publican:**

| Dato | Razón |
|------|-------|
| **Nombre del equino** | Identificación pública |
| **Raza** | Información general |
| **Sexo** | Información general |
| **Capa (color)** | Identificación visual |
| **Estado vital** | Disponibilidad para adopción |
| **Foto de perfil** | Identificación visual (sin EXIF) |
| **Historia resumida** | Contexto para adopción |
| **Región general** | Ubicación aproximada |

### 8.2. Implementación de Publication Firewall

```typescript
// publication-firewall.ts
class PublicationFirewall {
  private piiDetector: PII_Detector;
  private sanitizer: Sanitizer;
  
  constructor() {
    this.piiDetector = new PII_Detector();
    this.sanitizer = new Sanitizer();
  }
  
  public async sanitizeEquinoProfile(
    equino: Equino,
    visibility: Visibilidad
  ): Promise<PublicEquinoProfile> {
    // 1. Aplicar reglas de sanitización según nivel de visibilidad
    const profile: PublicEquinoProfile = {
      did: this.sanitizeDID(equino.did, visibility),
      nombre: equino.nombre,
      raza: equino.raza,
      sexo: equino.sexo,
      fecha_nacimiento: this.sanitizeDate(equino.fecha_nacimiento, visibility),
      capa: equino.capa,
      estado_vital: equino.estado_vital,
      foto_perfil: await this.sanitizeImage(equino.foto_perfil, visibility),
      region_general: this.sanitizeLocation(equino.ubicacion, visibility),
      historia_resumen: this.sanitizeText(equino.historia, visibility),
      genealogia: this.sanitizeGenealogy(equino.genealogia, visibility),
      documentos: this.sanitizeDocuments(equino.documentos, visibility)
    };
    
    // 2. Detectar PII residual
    const piiFound = await this.piiDetector.detect(JSON.stringify(profile));
    if (piiFound.length > 0) {
      throw new PublicationFirewallError(`PII detected after sanitization: ${piiFound.join(', ')}`);
    }
    
    // 3. Log en KIZUSHI
    await kizushi.logEvent({
      type: 'ProfileSanitized',
      equinoDID: equino.did,
      visibilityLevel: visibility.nivel,
      fieldsRemoved: piiFound.length,
      timestamp: new Date()
    });
    
    return profile;
  }
  
  private sanitizeDID(did: string, visibility: Visibilidad): string {
    if (visibility.nivel === 'Publico') {
      // Mostrar solo últimos 4 caracteres
      return `did:hayate:****${did.slice(-4)}`;
    }
    return did;
  }
  
  private sanitizeDate(date: Date, visibility: Visibilidad): string {
    if (visibility.nivel === 'Publico') {
      // Mostrar solo año
      return date.getFullYear().toString();
    }
    return date.toISOString();
  }
  
  private sanitizeLocation(ubicacion: Ubicacion, visibility: Visibilidad): string {
    if (visibility.nivel === 'Publico') {
      // Mostrar solo región general
      return `${ubicacion.provincia}, ${ubicacion.pais}`;
    }
    return `${ubicacion.latitud}, ${ubicacion.longitud}`;
  }
  
  private async sanitizeImage(imageUrl: string, visibility: Visibilidad): Promise<string> {
    if (visibility.nivel === 'Publico') {
      // Remover metadata EXIF
      return await this.sanitizer.removeEXIF(imageUrl);
    }
    return imageUrl;
  }
  
  private sanitizeGenealogy(genealogia: Genealogia, visibility: Visibilidad): GenealogiaPublica | null {
    if (visibility.nivel === 'Publico' && !visibility.campos_ocultos.includes('genealogia')) {
      return {
        padre: genealogia.padre_did ? `****${genealogia.padre_did.slice(-4)}` : null,
        madre: genealogia.madre_did ? `****${genealogia.madre_did.slice(-4)}` : null
      };
    }
    return null;
  }
  
  private sanitizeDocuments(documentos: DocumentoEquino[], visibility: Visibilidad): DocumentoPublico[] {
    return documentos
      .filter(doc => !visibility.campos_ocultos.includes('documentos'))
      .map(doc => ({
        tipo: doc.tipo,
        fecha_emision: doc.fecha_emision,
        organismo_emisor: doc.organismo_emisor,
        // No incluir URL ni hash
      }));
  }
}
```

### 8.3. API de Perfil Público

```typescript
// public-profile-api.ts
@Get('/v1/equinos/{equinoId}/perfil-publico')
async function getPublicProfile(
  equinoId: string
): Promise<Result<PublicEquinoProfile, Error>> {
  // 1. Obtener equino
  const equino = await equinoRepository.findById(equinoId);
  if (!equino) {
    return Result.fail(new EquinoNotFoundError(equinoId));
  }
  
  // 2. Obtener configuración de visibilidad
  const visibility = await visibilityRepository.findByEquino(equinoId);
  
  // 3. Aplicar Publication Firewall
  const firewall = new PublicationFirewall();
  const publicProfile = await firewall.sanitizeEquinoProfile(equino, visibility);
  
  return Result.ok(publicProfile);
}
```

---

## 9. Crypto-Shredding y Derecho al Olvido

### 9.1. Arquitectura de Crypto-Shredding

```plantuml
@startuml Crypto_Shredding_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura de Crypto-Shredding — UMA (疾風)

package "📊 Datos Cifrados" {
    rectangle "PostgreSQL\n(AES-256-GCM)" as DB
    rectangle "S3 WORM\n(Documentos)" as S3
    rectangle "Redis\n(Cache)" as Redis
}

package "🔐 Key Management" {
    rectangle "KMS\n(Key Management Service)" as KMS
    rectangle "HSM\n(Hardware Security Module)" as HSM
    rectangle "Secure Enclave\n(TEE)" as TEE
}

package "🗑️ Crypto-Shredding" {
    rectangle "Key Destruction" as Destroy
    rectangle "Data Anonymization" as Anonymize
    rectangle "Audit Trail" as Audit
}

DB --> KMS : "Usa claves para cifrar"
S3 --> KMS : "Usa claves para cifrar"
Redis --> KMS : "Usa claves para cifrar"

KMS --> HSM : "Almacena master keys"
KMS --> TEE : "Operaciones criptográficas"

Destroy --> KMS : "Destruye claves"
KMS --> DB : "Datos se vuelven ilegibles"
KMS --> S3 : "Datos se vuelven ilegibles"
KMS --> Redis : "Datos se vuelven ilegibles"

Anonymize --> DB : "Reemplaza PII"
Anonymize --> Audit : "Log de anonimización"

Audit --> KIZUSHI : "Audit trail inmutable"

note right of Destroy
  **Key Destruction:**
  - Irreversible
  - Datos no recuperables
  - Audit trail en KIZUSHI
end note

note right of Anonymize
  **Data Anonymization:**
  - PII replaced with pseudonyms
  - Non-PII data retained for analytics
  - Compliant with GDPR Art. 17
end note

@enduml
```

### 9.2. Proceso de Crypto-Shredding

**Pasos:**

1. **Verificar identidad** del solicitante (MFA + ZKP)
2. **Verificar que no hay Legal Hold** activo
3. **Verificar que no hay obligaciones legales** pendientes
4. **Destruir claves de cifrado** asociadas a los datos
5. **Anonimizar datos restantes** (para audit trails)
6. **Log en KIZUSHI** con firma PQC + LTV
7. **Notificar al solicitante** confirmación de eliminación

**Implementación:**

```typescript
// crypto-shredding.ts
class CryptoShreddingService {
  private kms: KeyManagementService;
  private database: Database;
  private kizushi: KizushiService;
  
  constructor() {
    this.kms = new KeyManagementService();
    this.database = new Database();
    this.kizushi = new KizushiService();
  }
  
  public async shredEquinoData(
    equinoDID: string,
    actorDID: string
  ): Promise<Result<void, Error>> {
    // 1. Verificar identidad
    const identity = await this.verifyIdentity(actorDID);
    if (identity.isFailure) {
      return Result.fail(identity.error);
    }
    
    // 2. Verificar Legal Hold
    const legalHold = await this.kizushi.checkLegalHold(equinoDID);
    if (legalHold.isActive) {
      return Result.fail(new LegalHoldActiveError(legalHold.holdId));
    }
    
    // 3. Destruir claves de cifrado
    const keys = await this.kms.getKeys(`equino:${equinoDID}`);
    for (const key of keys) {
      await this.kms.destroyKey(key.id);
    }
    
    // 4. Anonimizar datos en base de datos
    await this.database.update('equinos', equinoDID, {
      nombre: `Equino_${this.generateRandomId()}`,
      propietario_activo: null,
      identificadores: [],
      documentos: [],
      genealogia: null,
      anonymizedAt: new Date(),
      anonymizationMethod: 'crypto-shredding'
    });
    
    // 5. Anonimizar datos en S3 (documentos)
    await this.anonymizeS3Data(equinoDID);
    
    // 6. Limpiar cache
    await this.clearCache(equinoDID);
    
    // 7. Log en KIZUSHI
    await this.kizushi.logEvent({
      type: 'CryptoShreddingExecuted',
      equinoDID,
      actorDID,
      keysDestroyed: keys.length,
      timestamp: new Date(),
      pqcSignature: await signWithPQC(equinoDID)
    });
    
    return Result.ok(undefined);
  }
  
  private async anonymizeS3Data(equinoDID: string): Promise<void> {
    const documents = await s3.listObjects(`equinos/${equinoDID}`);
    for (const doc of documents) {
      // Reemplazar con datos anonimizados
      await s3.putObject(`equinos/${equinoDID}/${doc.key}`, {
        anonymized: true,
        originalKey: doc.key,
        anonymizedAt: new Date()
      });
    }
  }
  
  private async clearCache(equinoDID: string): Promise<void> {
    await redis.del(`equino:${equinoDID}`);
    await redis.del(`equino:${equinoDID}:profile`);
    await redis.del(`equino:${equinoDID}:genealogy`);
  }
  
  private generateRandomId(): string {
    return Math.random().toString(36).substring(2, 15);
  }
}
```

### 9.3. Excepciones al Derecho al Olvido

**Casos donde NO se puede eliminar datos:**

1. **Legal Hold activo**: Datos bajo investigación judicial
2. **Obligaciones legales**: Datos requeridos por ley (ej: registros de propiedad)
3. **Interés público**: Datos de interés histórico o científico
4. **Ejercicio de derechos**: Datos necesarios para reclamos legales
5. **Consentimiento explícito**: Usuario consintió retención a largo plazo

**Implementación:**

```typescript
// deletion-exceptions.ts
class DeletionExceptions {
  public async canDelete(equinoDID: string): Promise<Result<boolean, Error>> {
    // 1. Check Legal Hold
    const legalHold = await kizushi.checkLegalHold(equinoDID);
    if (legalHold.isActive) {
      return Result.fail(new LegalHoldActiveError(legalHold.holdId));
    }
    
    // 2. Check legal obligations
    const obligaciones = await this.checkLegalObligations(equinoDID);
    if (obligaciones.length > 0) {
      return Result.fail(new LegalObligationsPendingError(obligaciones));
    }
    
    // 3. Check public interest
    const publicInterest = await this.checkPublicInterest(equinoDID);
    if (publicInterest) {
      return Result.fail(new PublicInterestError('Data retained for public interest'));
    }
    
    // 4. Check explicit consent for retention
    const consent = await consentRepository.findByEquino(equinoDID);
    if (consent?.longTermRetention) {
      return Result.fail(new LongTermConsentError('User consented to long-term retention'));
    }
    
    return Result.ok(true);
  }
  
  private async checkLegalObligations(equinoDID: string): Promise<string[]> {
    const obligaciones: string[] = [];
    
    // Check SENASA requirements
    const senasaRecord = await senasaAPI.checkRecord(equinoDID);
    if (senasaRecord.requiresRetention) {
      obligaciones.push('SENASA retention requirement');
    }
    
    // Check Stud Book requirements
    const studBookRecord = await studBookAPI.checkRecord(equinoDID);
    if (studBookRecord.requiresRetention) {
      obligaciones.push('Stud Book retention requirement');
    }
    
    // Check FEI requirements
    const feiRecord = await feiAPI.checkRecord(equinoDID);
    if (feiRecord.requiresRetention) {
      obligaciones.push('FEI retention requirement');
    }
    
    return obligaciones;
  }
  
  private async checkPublicInterest(equinoDID: string): Promise<boolean> {
    // Check if equino is part of historical record
    const historicalRecord = await historicalRepository.findByEquino(equinoDID);
    return historicalRecord !== null;
  }
}
```

---

## 10. Integración con HITO y KIZUSHI

### 10.1. Integración con HITO (Gestión de Consentimiento)

**Flujo:**

```plantuml
@startuml HITO_Integration
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración con HITO — Gestión de Consentimiento (疾風)

participant "UMA" as UMA
participant "HITO" as HITO
participant "Consent Repository" as ConsentRepo
participant "KIZUSHI" as KIZUSHI

UMA -> HITO : "1. Solicitar consentimiento\n(actorDID, purpose)"
HITO -> ConsentRepo : "2. Consultar consentimiento vigente"
ConsentRepo --> HITO : "3. Retorna consentimiento"

alt Consentimiento vigente
    HITO --> UMA : "4. Consentimiento válido"
    UMA -> UMA : "5. Procesar solicitud"
else Consentimiento expirado o revocado
    HITO -> HITO : "6. Solicitar nuevo consentimiento"
    HITO -> UMA : "7. Redirect a preference center"
    UMA -> HITO : "8. Usuario otorga consentimiento"
    HITO -> ConsentRepo : "9. Guardar consentimiento con ZKP"
    ConsentRepo -> KIZUSHI : "10. Log en audit trail"
    HITO --> UMA : "11. Consentimiento válido"
    UMA -> UMA : "12. Procesar solicitud"
end

note right of ConsentRepo
  **Consent Repository:**
  - ZKP proofs
  - PQC signatures
  - Version tracking
  - Expiration dates
end note

@enduml
```

**Implementación:**

```typescript
// hito-integration.ts
class HitoIntegration {
  public async checkConsent(
    actorDID: string,
    purpose: ConsentPurpose,
    equinoDID?: string
  ): Promise<Result<ConsentRecord, Error>> {
    // 1. Query HITO for consent
    const consent = await hitoAPI.getConsent({
      actorDID,
      purpose,
      equinoDID
    });
    
    if (!consent) {
      return Result.fail(new ConsentNotFoundError(purpose));
    }
    
    // 2. Check expiration
    if (consent.expiresAt < new Date()) {
      return Result.fail(new ConsentExpiredError(consent.consentId));
    }
    
    // 3. Check revocation
    if (consent.withdrawnAt) {
      return Result.fail(new ConsentRevokedError(consent.consentId));
    }
    
    // 4. Verify ZKP proof
    const zkpValid = await verifyZKP(consent.zkpProof, {
      actorDID,
      purpose,
      grantedAt: consent.grantedAt
    });
    
    if (!zkpValid) {
      return Result.fail(new ZKPVerificationFailedError());
    }
    
    return Result.ok(consent);
  }
  
  public async requestConsent(
    actorDID: string,
    purpose: ConsentPurpose,
    equinoDID?: string
  ): Promise<Result<ConsentRecord, Error>> {
    // 1. Generate consent request
    const request = {
      actorDID,
      purpose,
      equinoDID,
      timestamp: new Date()
    };
    
    // 2. Send to HITO
    const consent = await hitoAPI.requestConsent(request);
    
    return Result.ok(consent);
  }
}
```

### 10.2. Integración con KIZUSHI (Audit Trail)

**Eventos de privacidad logueados:**

| Evento | Descripción | Datos Logueados | Retención |
|--------|-------------|-----------------|-----------|
| **ConsentGranted** | Consentimiento otorgado | actorDID, purpose, zkpProof, timestamp | Permanente + LTV |
| **ConsentRevoked** | Consentimiento revocado | actorDID, purpose, reason, timestamp | Permanente + LTV |
| **DataAccessed** | Datos accedidos | actorDID, equinoDID, dataType, timestamp | 7 años |
| **DataModified** | Datos modificados | actorDID, equinoDID, changes, timestamp | 7 años |
| **DataDeleted** | Datos eliminados | actorDID, equinoDID, method, timestamp | Permanente + LTV |
| **LegalHoldActivated** | Legal Hold activado | holdId, caseId, reason, approvedBy | Permanente + LTV |
| **LegalHoldReleased** | Legal Hold liberado | holdId, endDate, releasedBy | Permanente + LTV |
| **RightToBeForgottenExecuted** | Derecho al olvido ejecutado | actorDID, equinoDIDs, keysDestroyed | Permanente + LTV |
| **ProfileSanitized** | Perfil sanitizado | equinoDID, visibilityLevel, fieldsRemoved | 7 años |
| **DSARProcessed** | DSAR procesado | actorDID, requestType, dataExported | 7 años |

**Implementación:**

```typescript
// kizushi-integration.ts
class KizushiPrivacyIntegration {
  public async logPrivacyEvent(event: PrivacyEvent): Promise<void> {
    // 1. Calculate hash
    const hash = await calculateSHA512(JSON.stringify(event));
    
    // 2. Sign with PQC
    const signature = await signWithPQC(hash);
    
    // 3. Create LTV archive
    const ltv = await ltvService.createArchive({
      documentHash: hash,
      signature
    });
    
    // 4. Store in KIZUSHI WORM
    await kizushi.store({
      type: event.type,
      data: event,
      hash,
      signature,
      ltvArchiveRef: ltv.id,
      immutable: true,
      retention: event.retention || 'permanent'
    });
  }
}

interface PrivacyEvent {
  type: string;
  actorDID: string;
  equinoDID?: string;
  dataType?: string;
  timestamp: Date;
  metadata?: Record<string, any>;
  retention?: 'permanent' | '7_years' | '1_year';
}
```

---

## 11. Casos Especiales de Privacidad

### 11.1. Denunciantes de Maltrato

**Protección especial:**

1. **Anonimato técnico**: Identidad protegida con ZKP (zk-STARKs)
2. **Confidential Computing**: Datos procesados en TEE/Secure Enclave
3. **Legal Hold automático**: Datos bajo Legal Hold indefinido
4. **Acceso restringido**: Solo Legal Counsel y autoridades judiciales
5. **Notificación prohibida**: No se notifica al denunciado sobre la denuncia

**Implementación:**

```typescript
// whistleblower-protection.ts
class WhistleblowerProtection {
  public async fileComplaint(
    complaint: Complaint,
    whistleblowerDID: string
  ): Promise<Result<ComplaintId, Error>> {
    // 1. Generate ZKP proof of identity (without revealing identity)
    const zkpProof = await generateZKP({
      statement: 'I am a valid whistleblower',
      privateInput: whistleblowerDID,
      publicInput: hash(whistleblowerDID)
    });
    
    // 2. Store complaint in Confidential Computing enclave
    const encryptedComplaint = await tee.encrypt(complaint);
    const complaintId = await kizushi.store({
      type: 'WhistleblowerComplaint',
      data: encryptedComplaint,
      zkpProof,
      immutable: true,
      retention: 'permanent'
    });
    
    // 3. Activate Legal Hold automatically
    await legalHoldService.activate({
      caseId: complaintId,
      reason: 'Whistleblower complaint - animal abuse investigation',
      requestedBy: 'system',
      approvedBy: ['legal@hayate.io', 'dpo@hayate.io'],
      startDate: new Date(),
      affectedRecords: [complaint.equinoDID],
      indefinite: true
    });
    
    // 4. DO NOT notify the accused party
    // (This is critical for whistleblower protection)
    
    return Result.ok(complaintId);
  }
}
```

### 11.2. Menores de Edad

**Protección especial (GDPR Art. 8, COPPA):**

1. **Verificación de edad**: Solicitar fecha de nacimiento
2. **Consentimiento parental**: Requerido para menores de 16 (GDPR) o 13 (COPPA)
3. **Lenguaje claro**: Explicar en términos comprensibles
4. **Derecho al olvido reforzado**: Eliminación completa al cumplir mayoría
5. **No profiling**: Prohibido usar datos para profiling o marketing

**Implementación:** Ver sección 6.4 (Consentimiento para Menores)

### 11.3. Datos de Salud (Historial Clínico)

**Protección especial (GDPR Art. 9, HIPAA analogía):**

1. **Cifrado reforzado**: AES-256-GCM + PQC
2. **Access control estricto**: Solo veterinarios autorizados
3. **Audit trail completo**: Todo acceso se loguea
4. **Consentimiento explícito**: Requerido para cada uso
5. **Minimización**: Solo datos necesarios para el propósito

**Nota:** Los datos clínicos son gestionados por VITA, pero UMA almacena referencias que también requieren protección.

---

## 12. Audit Trail de Privacidad

### 12.1. Eventos de Privacidad

**Todos los eventos de privacidad se loguean en KIZUSHI con:**

1. **Hash SHA-512** del evento
2. **Firma PQC** (Ed25519 + ML-DSA-65)
3. **Timestamp RFC 3161** de TSA confiable
4. **LTV Archive** para validez 20+ años
5. **WORM Storage** para inmutabilidad

### 12.2. Consulta de Audit Trail

```typescript
// privacy-audit-query.ts
class PrivacyAuditQuery {
  public async getPrivacyEvents(
    equinoDID: string,
    dateRange?: { start: Date; end: Date }
  ): Promise<PrivacyEvent[]> {
    const query: KizushiQuery = {
      type: 'PrivacyEvent',
      filters: {
        equinoDID
      }
    };
    
    if (dateRange) {
      query.filters.timestamp = {
        gte: dateRange.start,
        lte: dateRange.end
      };
    }
    
    const events = await kizushi.query(query);
    
    // Verify integrity of each event
    for (const event of events) {
      const hashValid = await verifyHash(event.data, event.hash);
      const signatureValid = await verifyPQCSignature(event.data, event.signature);
      
      if (!hashValid || !signatureValid) {
        throw new AuditIntegrityError(event.id);
      }
    }
    
    return events;
  }
}
```

### 12.3. Reportes de Privacidad

**Reportes automáticos:**

| Reporte | Frecuencia | Audiencia | Contenido |
|---------|-----------|-----------|-----------|
| **Privacy Compliance Report** | Trimestral | DPO, CISO, Board | Cumplimiento de GDPR, Ley 25.326, LGPD |
| **Data Retention Report** | Mensual | Data Owners | Datos próximos a eliminación |
| **Legal Hold Report** | Mensual | Legal Counsel | Legal Holds activos |
| **Consent Report** | Mensual | DPO | Consentimientos otorgados/revocados |
| **DSAR Report** | Mensual | DPO | Solicitudes de derechos ARCO+ |
| **Privacy Incident Report** | Según incidente | CISO, DPO, Board | Brechas de privacidad |

---

## 13. Métricas y Monitoreo

### 13.1. KPIs de Privacidad

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Consentimiento granular** | > 95% usuarios | HITO consent records | Mensual |
| **DSAR fulfillment rate** | 100% within 30 days | DSAR tracking | Mensual |
| **Data breaches** | 0 críticos | Incident tracking | Continuo |
| **Legal Hold compliance** | 100% | Legal Hold audits | Trimestral |
| **Crypto-shredding success** | 100% | Key destruction logs | Por solicitud |
| **Publication Firewall compliance** | 100% | Automated scans | Diario |
| **Privacy training completion** | 100% employees | LMS tracking | Anual |
| **User trust score** | > 8/10 | Surveys | Semestral |

### 13.2. Dashboard de Privacidad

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

### 13.3. Alertas de Privacidad

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **Consentimiento expirado** | Consentimiento > 2 años | 🟡 Media | Notificar a usuario para renovación |
| **DSAR overdue** | DSAR > 30 días sin resolver | 🔴 Crítica | Escalar a DPO |
| **Legal Hold violation** | Datos eliminados bajo Legal Hold | 🔴 Crítica | Investigación inmediata |
| **Publication Firewall breach** | PII detectada en perfil público | 🔴 Crítica | Remover inmediatamente |
| **Crypto-shredding failure** | Claves no destruidas | 🟠 Alta | Reintentar + investigar |
| **Unauthorized access** | Acceso sin autorización | 🔴 Crítica | Bloquear + investigar |
| **Data breach** | Brecha de datos confirmada | 🔴 Crítica | Activar incident response |

---

## 14. ADRs de Privacidad

### 14.1. ADR-PRIV-UMA-001: Publication Firewall Granular para Perfiles de Equinos

- **Estado**: Aceptado
- **Contexto:** Los perfiles públicos de equinos pueden revelar PII de propietarios y ubicaciones exactas.
- **Decisión:** Implementar Publication Firewall con sanitización automática de datos sensibles.
- **Consecuencias:**
  - ✅ Privacidad de propietarios protegida
  - ✅ Seguridad de equinos (no ubicación exacta)
  - ✅ Cumplimiento de GDPR Art. 25
  - ⚠️ Complejidad de reglas de sanitización
  - ⚠️ Posible over-sanitization (pérdida de información útil)
  - ⚠️ Requiere mantenimiento de reglas

### 14.2. ADR-PRIV-UMA-002: Crypto-Shredding para Derecho al Olvido

- **Estado**: Aceptado
- **Contexto:** GDPR Art. 17 requiere derecho al olvido, pero datos en WORM no pueden eliminarse físicamente.
- **Decisión:** Implementar crypto-shredding (destrucción de claves) para hacer datos inaccesibles sin eliminarlos físicamente.
- **Consecuencias:**
  - ✅ Cumplimiento de derecho al olvido
  - ✅ Compatibilidad con WORM storage
  - ✅ Audit trail de eliminación
  - ⚠️ Datos técnicamente existen pero inaccesibles
  - ⚠️ Requiere gestión cuidadosa de claves
  - ⚠️ No aplicable a datos con Legal Hold

### 14.3. ADR-PRIV-UMA-003: ZKP para Consentimiento sin Revelar Identidad

- **Estado**: Aceptado
- **Contexto:** Los propietarios necesitan probar consentimiento sin revelar identidad completa.
- **Decisión:** Implementar ZKP (zk-STARKs) para verificación de consentimiento sin revelación.
- **Consecuencias:**
  - ✅ Privacidad máxima de propietarios
  - ✅ Cumplimiento de GDPR Art. 7
  - ✅ Verificación criptográfica
  - ⚠️ Complejidad de implementación de ZKP
  - ⚠️ Overhead computacional
  - ⚠️ Requiere educación de usuarios

### 14.4. ADR-PRIV-UMA-004: Legal Hold Automático para Denuncias de Maltrato

- **Estado**: Aceptado
- **Contexto:** Las denuncias de maltrato requieren preservación de evidencia para investigaciones judiciales.
- **Decisión:** Activar Legal Hold automáticamente al radicarse una denuncia.
- **Consecuencias:**
  - ✅ Preservación de evidencia crítica
  - ✅ Cumplimiento de obligaciones legales
  - ✅ Prevención de destrucción de evidencia
  - ⚠️ Datos no pueden eliminarse incluso si se solicita
  - ⚠️ Requiere coordinación con Legal Counsel
  - ⚠️ Puede afectar operaciones normales

### 14.5. ADR-PRIV-UMA-005: Consentimiento Parental para Menores

- **Estado**: Aceptado
- **Contexto:** GDPR Art. 8 y COPPA requieren consentimiento parental para menores.
- **Decisión:** Implementar verificación de edad y consentimiento parental verificable.
- **Consecuencias:**
  - ✅ Cumplimiento de GDPR y COPPA
  - ✅ Protección de menores
  - ✅ Lenguaje claro y comprensible
  - ⚠️ Fricción en onboarding de menores
  - ⚠️ Requiere verificación de identidad de padres
  - ⚠️ Complejidad de implementación

### 14.6. ADR-PRIV-UMA-006: Audit Trail de Privacidad con PQC + LTV

- **Estado**: Aceptado
- **Contexto:** Las operaciones de privacidad deben ser auditables e inmutables.
- **Decisión:** Loguear todos los eventos de privacidad en KIZUSHI con PQC + LTV.
- **Consecuencias:**
  - ✅ Audit trail inmutable
  - ✅ Validez legal 20+ años
  - ✅ Compliance con ISO 27001, SOC 2
  - ⚠️ Costo de almacenamiento WORM
  - ⚠️ Overhead de firma PQC
  - ⚠️ Requiere gestión de LTV archives

### 14.7. ADR-PRIV-UMA-007: Integración con HITO para Consentimiento Centralizado

- **Estado**: Aceptado
- **Contexto:** El consentimiento debe gestionarse de forma centralizada para evitar inconsistencias.
- **Decisión:** Integrar con HITO para gestión de consentimiento con ZKP proofs.
- **Consecuencias:**
  - ✅ Consentimiento centralizado y consistente
  - ✅ ZKP proofs para verificación sin revelación
  - ✅ Preference center unificado
  - ⚠️ Dependencia de HITO
  - ⚠️ Latencia adicional de verificación
  - ⚠️ Requiere sincronización de estados

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `05_Data_Dictionary.md` | Clasificación de datos |
| `08_SHUGO_Authorization_Matrix.md` | Control de acceso |
| `11_Import_Migration_Strategy.md` | Migración de datos sensibles |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `11_Privacy_Framework.md` | Framework global de privacidad |
| `09_Cryptographic_Standards.md` | PQC, ZKP, LTV |
| `10_AI_Ethics_Standards.md` | Ética en uso de datos |
| `HITO_Engine_Architecture.md` | Gestión de consentimiento |
| `KIZUSHI_Engine_Architecture.md` | Audit trail |

### 15.3. Estándares y Regulaciones Externas

| Estándar/Regulación | Organización | URL | Aplicación |
|---------------------|--------------|-----|------------|
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos UE |
| **Ley 25.326** | Argentina | http://www.sai.gob.ar/ | Protección de datos AR |
| **LGPD** | Brasil | http://www.planalto.gov.br/ | Protección de datos BR |
| **CCPA/CPRA** | California | https://oag.ca.gov/privacy/ccpa | Privacidad consumidores CA |
| **COPPA** | FTC (US) | https://www.ftc.gov/ | Children's online privacy |
| **ISO 27701** | ISO | https://www.iso.org/ | Privacy Information Management |
| **NIST Privacy Framework** | NIST | https://www.nist.gov/privacy-framework | Privacy risk management |
| **OECD Privacy Guidelines** | OECD | https://www.oecd.org/ | Global privacy principles |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Consent Management** | OneTrust, TrustArc | Consent tracking |
| **Privacy Management** | OneTrust Privacy, BigID | DSAR, ROPA, DPIA |
| **Data Discovery** | BigID, Varonis | PII discovery and classification |
| **Data Masking** | Delphix, Informatica | Test data management |
| **Differential Privacy** | Google DP Library, OpenDP | Privacy-preserving analytics |
| **ZKP Libraries** | Circom, SnarkJS, StarkWare | Zero-knowledge proofs |
| **Key Management** | AWS KMS, HashiCorp Vault | Crypto-shredding |
| **Breach Notification** | OneTrust Breach, RSA NetWitness | Incident response |
| **Privacy Training** | KnowBe4, SANS | Employee awareness |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Privacy, Retention and Legal Hold con 10 principios, clasificación de datos, políticas de retención, Legal Hold, consentimiento granular, derechos ARCO+, Publication Firewall, crypto-shredding, integración HITO/KIZUSHI, casos especiales, audit trail, métricas y 7 ADRs |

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
<i>馬 — "Caballo" — Privacidad como derecho fundamental en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔒 Este documento contiene las políticas de privacidad, retención y Legal Hold del motor UMA. Acceso obligatorio para DPO, Legal, CISO y equipos de desarrollo.</i>
</div>