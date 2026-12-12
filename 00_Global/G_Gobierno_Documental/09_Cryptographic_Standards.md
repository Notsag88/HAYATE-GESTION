# 09_Cryptographic_Standards — Estándares Criptográficos HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** G_Gobierno_Documental  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estándares Criptográficos — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISOs, Cryptographic Engineers, auditores de seguridad y reguladores  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios Criptográficos](#2-principios-criptográficos)
- [3. Post-Quantum Cryptography (PQC)](#3-post-quantum-cryptography-pqc)
- [4. Zero-Knowledge Proofs (ZKP)](#4-zero-knowledge-proofs-zkp)
- [5. Long-Term Validation (LTV)](#5-long-term-validation-ltv)
- [6. WORM Storage](#6-worm-storage)
- [7. Agile Cryptography](#7-agile-cryptography)
- [8. Hash Encadenado](#8-hash-encadenado)
- [9. Key Management](#9-key-management)
- [10. Compliance Criptográfico](#10-compliance-criptográfico)
- [11. Implementación por Motor](#11-implementación-por-motor)
- [12. Métricas y Monitoreo](#12-métricas-y-monitoreo)
- [13. Herramientas y Librerías](#13-herramientas-y-librerías)
- [14. ADRs Criptográficos](#14-adrs-criptográficos)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Cryptographic Standards** establece los **estándares criptográficos obligatorios** para todo el ecosistema HAYATE. Define los algoritmos, protocolos, parámetros y prácticas que garantizan la **seguridad, integridad, confidencialidad y validez legal a largo plazo** de los datos, documentos y comunicaciones del sistema, incluso ante amenazas de computación cuántica.

### 1.2. Alcance

Este estándar cubre:

- ✅ **Post-Quantum Cryptography (PQC)**: Algoritmos resistentes a computación cuántica (ML-DSA, ML-KEM, SLH-DSA)
- ✅ **Zero-Knowledge Proofs (ZKP)**: Protocolos de verificación sin revelación (zk-STARKs)
- ✅ **Long-Term Validation (LTV)**: Validez criptográfica a 20+ años (RFC 3126)
- ✅ **WORM Storage**: Almacenamiento inmutable para audit trails
- ✅ **Agile Cryptography**: Estrategia de migración y actualización de algoritmos
- ✅ **Hash Encadenado**: Cadenas de integridad con SHA-512
- ✅ **Key Management**: Jerarquía, generación, almacenamiento y rotación de claves
- ✅ **Compliance**: NIST PQC, ISO 27001, GDPR, AI Act, regulaciones sectoriales

### 1.3. No Alcance

Este estándar **NO** cubre:

- ❌ Implementación específica de algoritmos (ver librerías criptográficas)
- ❌ Protocolos de comunicación segura (ver `Integration_Guide.md`)
- ❌ Gestión de identidades digitales (ver `HITO_Engine_Architecture.md`)
- ❌ Cifrado de datos en reposo específico por motor (ver arquitecturas de motor)

### 1.4. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Documentation_Standards.md` | **Regido por**: sigue estándares de documentación |
| `10_AI_Ethics_Standards.md` | **Complementario**: ética en uso de criptografía |
| `11_Privacy_Framework.md` | **Complementario**: privacidad con soporte criptográfico |
| `[MOTOR]_Engine_Architecture.md` | **Referenciado**: cada motor implementa estos estándares |
| `Security_Threat_Model.md` | **Validado por**: amenazas criptográficas mitigadas |

---

## 2. Principios Criptográficos

### 2.1. Los 10 Principios Criptográficos HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CS1** | **Quantum-Safe by Default** | Todos los algoritmos deben ser resistentes a computación cuántica | PQC (ML-DSA, ML-KEM) |
| **CS2** | **Defense in Depth** | Múltiples capas de protección criptográfica | Hybrid signatures, layered encryption |
| **CS3** | **Long-Term Validity** | Validez criptográfica garantizada por 20+ años | LTV (RFC 3126) |
| **CS4** | **Agile Cryptography** | Capacidad de migrar algoritmos sin downtime | Crypto agility framework |
| **CS5** | **Key Separation** | Claves separadas por propósito y contexto | Key hierarchy, HSM/TEE |
| **CS6** | **Minimal Exposure** | Claves privadas nunca expuestas en texto plano | TEE, Secure Enclave |
| **CS7** | **Auditability** | Todas las operaciones criptográficas son auditables | KIZUSHI WORM + logs |
| **CS8** | **Compliance First** | Cumplimiento con estándares internacionales | NIST, ISO, RFC |
| **CS9** | **Performance Balanced** | Seguridad sin comprometer performance excesivamente | Benchmarking obligatorio |
| **CS10** | **Privacy Preserving** | Criptografía que protege privacidad (ZKP, HE) | zk-STARKs, differential privacy |

### 2.2. Comparación: Criptografía Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Algoritmos** | RSA, ECDSA, AES-256 | ML-DSA, ML-KEM, AES-256-GCM + PQC |
| **Validez temporal** | 5-10 años | 20+ años con LTV |
| **Quantum resistance** | No | Sí (PQC nativo) |
| **Key management** | Software-based | HSM + TEE + Secure Enclave |
| **Privacy** | Encryption only | ZKP + HE + Confidential Computing |
| **Audit trail** | Logs básicos | WORM + hash chain + PQC signatures |
| **Agility** | Manual, lento | Automated, crypto-agile framework |
| **Compliance** | Reactive | Proactive (NIST PQC ready) |

---

## 3. Post-Quantum Cryptography (PQC)

### 3.1. Algoritmos PQC Seleccionados

**Basados en NIST PQC Standards (FIPS 203, 204, 205):**

| Algoritmo | Tipo | Seguridad | Tamaño Clave | Tamaño Firma/Ciphertext | Uso en HAYATE |
|-----------|------|-----------|--------------|------------------------|---------------|
| **ML-DSA-65** | Digital Signature | NIST Level 3 | PK: 1,952B, SK: 2,528B | Firma: 2,420B | Firmas de documentos legales, VCs, eventos |
| **ML-KEM-1024** | Key Encapsulation | NIST Level 5 | PK: 1,568B, SK: 1,632B | Ciphertext: 1,568B | Key exchange, cifrado de claves simétricas |
| **SLH-DSA-SHA2-128s** | Digital Signature | NIST Level 1 | PK: 32B, SK: 64B | Firma: 17,088B | Firmas de bajo volumen, backup signatures |
| **AES-256-GCM** | Symmetric Encryption | 256-bit | 32B | N/A | Cifrado de datos en reposo y tránsito |
| **SHA-512** | Hash Function | 512-bit | N/A | 64B | Hash encadenado, integridad de datos |

### 3.2. Firmas Híbridas (Classical + PQC)

**Estrategia de transición:**

```typescript
// hybrid-signature.ts
interface HybridSignature {
  classical: {
    algorithm: 'Ed25519' | 'RSA-4096';
    signature: string; // Base64 encoded
    publicKey: string;
  };
  pqc: {
    algorithm: 'ML-DSA-65' | 'SLH-DSA-SHA2-128s';
    signature: string; // Base64 encoded
    publicKey: string;
  };
  timestamp: string; // RFC 3339
  ltvArchiveRef?: string; // Reference to LTV archive
}

async function createHybridSignature(
  document: Buffer,
  classicalKeyPair: ClassicalKeyPair,
  pqcKeyPair: PQCKeyPair
): Promise<HybridSignature> {
  // Classical signature (Ed25519)
  const classicalSignature = await signWithEd25519(
    document,
    classicalKeyPair.privateKey
  );
  
  // PQC signature (ML-DSA-65)
  const pqcSignature = await signWithMLDSA65(
    document,
    pqcKeyPair.privateKey
  );
  
  return {
    classical: {
      algorithm: 'Ed25519',
      signature: classicalSignature.toString('base64'),
      publicKey: classicalKeyPair.publicKey.toString('base64')
    },
    pqc: {
      algorithm: 'ML-DSA-65',
      signature: pqcSignature.toString('base64'),
      publicKey: pqcKeyPair.publicKey.toString('base64')
    },
    timestamp: new Date().toISOString()
  };
}

async function verifyHybridSignature(
  document: Buffer,
  signature: HybridSignature
): Promise<boolean> {
  // Verify classical signature
  const classicalValid = await verifyWithEd25519(
    document,
    Buffer.from(signature.classical.signature, 'base64'),
    Buffer.from(signature.classical.publicKey, 'base64')
  );
  
  // Verify PQC signature
  const pqcValid = await verifyWithMLDSA65(
    document,
    Buffer.from(signature.pqc.signature, 'base64'),
    Buffer.from(signature.pqc.publicKey, 'base64')
  );
  
  // Both must be valid
  return classicalValid && pqcValid;
}
```

### 3.3. Casos de Uso de PQC por Motor

| Motor | Uso de PQC | Algoritmo | Frecuencia |
|-------|-----------|-----------|------------|
| **UMA** | Firmas de VCs de identidad | ML-DSA-65 | Por cada VC emitido |
| **VITA** | Firmas de certificados sanitarios | ML-DSA-65 + LTV | Por cada certificado |
| **RESCUE** | Firmas de evidencia con cadena de custodia | ML-DSA-65 | Por cada evidencia |
| **MATCH** | Firmas de contratos de adopción | ML-DSA-65 + LTV | Por cada adopción |
| **MEMORIA** | Firmas de certificados de defunción | ML-DSA-65 + LTV | Por cada fallecimiento |
| **HOUSHI** | Firmas de expedientes judiciales | ML-DSA-65 + LTV | Por cada documento legal |
| **KIZUSHI** | Sellado de eventos con hash chain | ML-DSA-65 | Por cada evento |
| **HITO** | Firmas de consentimientos | ML-DSA-65 + LTV | Por cada consentimiento |
| **OMOTE** | Firmas de certificados fiscales | ML-DSA-65 + LTV | Por cada certificado |
| **Todos** | Key exchange para comunicaciones | ML-KEM-1024 | Por cada sesión |

---

## 4. Zero-Knowledge Proofs (ZKP)

### 4.1. Protocolo ZKP Seleccionado

**zk-STARKs (Scalable Transparent Arguments of Knowledge):**

| Característica | zk-STARKs | zk-SNARKs | Bulletproofs |
|----------------|-----------|-----------|--------------|
| **Trusted setup** | ❌ No requerido | ✅ Requerido | ❌ No requerido |
| **Proof size** | ~10-100 KB | ~200 bytes | ~1-2 KB |
| **Verification time** | ~5-50 ms | ~2-10 ms | ~20-100 ms |
| **Quantum resistant** | ✅ Sí | ❌ No | ❌ No |
| **Scalability** | ✅ Alta | ⚠️ Media | ⚠️ Media |
| **Selección HAYATE** | ✅ **Seleccionado** | ❌ | ❌ |

**Justificación de zk-STARKs:**
1. **Quantum resistant**: Crítico para validez a 20+ años
2. **No trusted setup**: Elimina riesgo de compromiso de ceremony
3. **Transparency**: Verificación pública sin secretos
4. **Scalability**: Adecuado para alto volumen de verificaciones

### 4.2. Casos de Uso de ZKP en HAYATE

| Caso de Uso | Statement | Prover | Verifier | Privacidad Protegida |
|-------------|-----------|--------|----------|---------------------|
| **Consentimiento verificado** | "Usuario otorgó consentimiento para propósito X" | HITO | OMOTE, MATCH | Identidad del usuario |
| **Antidoping limpio** | "Equino no tiene sustancias prohibidas activas" | VITA | VAL, FEI | Historial clínico completo |
| **Inhabilitación verificada** | "Adoptante NO está en registro de inhabilitados" | HOUSHI | MATCH | Lista completa de inhabilitados |
| **Fondos usados correctamente** | "90% de donaciones fueron a rescate" | OMOTE | Donantes, auditores | Transacciones individuales |
| **Identidad sin revelar** | "Soy propietario del equino X" | UMA | Terceros | Identidad del propietario |
| **QoL score verificado** | "QoL del equino es < 4 (eutanasia ética)" | KAIFUKU | MEMORIA, HITO | Detalles clínicos completos |

### 4.3. Implementación de ZKP

```typescript
// zkp-consent-verification.ts
import { StarkProver, StarkVerifier } from '@hayate/zkp-stark';

interface ConsentProof {
  proof: string; // ZKP proof (base64)
  publicInputs: {
    userId: string; // Hashed, not plain
    consentType: string; // 'marketing' | 'data_processing' | etc.
    timestamp: string;
    version: string;
  };
  statement: string; // Human-readable statement
}

async function generateConsentProof(
  userId: string,
  consentType: string,
  consentRecord: ConsentRecord
): Promise<ConsentProof> {
  const prover = new StarkProver();
  
  // Private inputs (never revealed)
  const privateInputs = {
    userId: userId,
    consentSignature: consentRecord.pqcSignature,
    consentTimestamp: consentRecord.grantedAt,
    consentVersion: consentRecord.version
  };
  
  // Public inputs (revealed for verification)
  const publicInputs = {
    userId: hashUserId(userId), // Hashed for privacy
    consentType: consentType,
    timestamp: consentRecord.grantedAt.toISOString(),
    version: consentRecord.version
  };
  
  // Statement to prove
  const statement = `User ${publicInputs.userId} granted ${consentType} consent at ${publicInputs.timestamp} with version ${publicInputs.version}`;
  
  // Generate proof
  const proof = await prover.prove(
    'consent_verification_circuit',
    privateInputs,
    publicInputs
  );
  
  return {
    proof: proof.toString('base64'),
    publicInputs,
    statement
  };
}

async function verifyConsentProof(
  proof: ConsentProof
): Promise<boolean> {
  const verifier = new StarkVerifier();
  
  const proofBuffer = Buffer.from(proof.proof, 'base64');
  
  return verifier.verify(
    'consent_verification_circuit',
    proofBuffer,
    proof.publicInputs
  );
}

// Usage example
const consentProof = await generateConsentProof(
  'user-123',
  'marketing',
  consentRecord
);

const isValid = await verifyConsentProof(consentProof);
console.log('Consent proof valid:', isValid);
```

### 4.4. Performance de ZKP

| Operación | Tiempo | Tamaño | Uso en HAYATE |
|-----------|--------|--------|---------------|
| **Proof generation** | 2-5 segundos | ~50 KB | Client-side o servidor dedicado |
| **Proof verification** | 5-50 ms | ~50 KB | Server-side, por cada verificación |
| **Circuit compilation** | 10-30 segundos | ~1 MB | One-time por circuito |
| **Storage por proof** | — | ~50 KB | KIZUSHI WORM + LTV |

**Optimizaciones:**
- **Batch verification**: Verificar múltiples proofs en lote (10x faster)
- **Proof aggregation**: Combinar múltiples proofs en uno solo
- **Caching**: Cache de verificaciones frecuentes (TTL 1 hora)
- **Async generation**: Generación en background, no bloqueante

---

## 5. Long-Term Validation (LTV)

### 5.1. Arquitectura LTV (RFC 3126)

```plantuml
@startuml LTV_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura Long-Term Validation — HAYATE (疾風)

package "📄 Documento Original" {
    rectangle "Documento + Firma PQC" as Doc
}

package "🔐 LTV Archive" {
    rectangle "Validation Data" as VD {
        rectangle "Certificate chain" as CC
        rectangle "Revocation data (CRL/OCSP)" as CRL
        rectangle "Timestamp (RFC 3161)" as TS
        rectangle "Proof of existence" as PE
    }
    rectangle "Archive timestamp" as AT
}

package "📊 Verification Process" {
    rectangle "Verify signature" as VS
    rectangle "Verify certificates" as VC
    rectangle "Verify timestamps" as VT
    rectangle "Verify archive" as VA
}

Doc --> VD : "Includes"
VD --> AT : "Protected by"
AT --> VS : "Validated by"
AT --> VC : "Validated by"
AT --> VT : "Validated by"
AT --> VA : "Validated by"

note right of AT
  **Archive Timestamp:**
  - Firma PQC del archive completo
  - Validez 20+ años
  - Renovación periódica
end note

note right of VD
  **Validation Data:**
  - Todo necesario para verificar
  - en el futuro sin dependencias
  - externas
end note

@enduml
```

### 5.2. Componentes de LTV

| Componente | Descripción | Formato | Retención |
|------------|-------------|---------|-----------|
| **Documento original** | Documento firmado | PDF/A, JSON | Permanente |
| **Firma PQC** | Firma híbrida (Ed25519 + ML-DSA) | Base64 | Permanente |
| **Certificate chain** | Cadena de certificados completa | X.509 PEM | Permanente |
| **Revocation data** | CRL/OCSP responses en momento de firma | Base64 | Permanente |
| **Timestamp** | RFC 3161 timestamp de TSA confiable | Base64 | Permanente |
| **Archive timestamp** | Timestamp del archive LTV completo | Base64 | Permanente |
| **Renewal timestamps** | Timestamps de renovaciones periódicas | Base64 | Permanente |

### 5.3. Proceso de Creación de LTV Archive

```typescript
// ltv-archive-creation.ts
interface LTVArchive {
  documentHash: string; // SHA-512
  signature: HybridSignature;
  validationData: {
    certificateChain: string[]; // PEM encoded
    revocationData: string[]; // CRL/OCSP responses
    timestamp: RFCTimestamp; // RFC 3161
  };
  archiveTimestamp: RFCTimestamp;
  renewalTimestamps: RFCTimestamp[];
  metadata: {
    createdAt: Date;
    expiresAt: Date; // 20 years from creation
    renewalInterval: number; // months
    algorithm: string; // 'ML-DSA-65'
    ltvVersion: string; // '1.0'
  };
}

async function createLTVArchive(
  document: Buffer,
  signature: HybridSignature,
  tsaClient: TSAClient
): Promise<LTVArchive> {
  // 1. Calculate document hash
  const documentHash = await calculateSHA512(document);
  
  // 2. Gather validation data
  const certificateChain = await getCertificateChain(signature);
  const revocationData = await getRevocationData(signature);
  const timestamp = await tsaClient.timestamp(documentHash);
  
  // 3. Create initial archive
  const archive: LTVArchive = {
    documentHash,
    signature,
    validationData: {
      certificateChain,
      revocationData,
      timestamp
    },
    archiveTimestamp: await tsaClient.timestamp(
      calculateSHA512(JSON.stringify({
        documentHash,
        signature,
        validationData
      }))
    ),
    renewalTimestamps: [],
    metadata: {
      createdAt: new Date(),
      expiresAt: new Date(Date.now() + 20 * 365 * 24 * 60 * 60 * 1000),
      renewalInterval: 60, // Renew every 5 years
      algorithm: 'ML-DSA-65',
      ltvVersion: '1.0'
    }
  };
  
  // 4. Store in WORM
  await wormStorage.store('ltv-archives', archive);
  
  return archive;
}

async function renewLTVArchive(
  archiveId: string,
  tsaClient: TSAClient
): Promise<void> {
  const archive = await wormStorage.get('ltv-archives', archiveId);
  
  // Create renewal timestamp
  const renewalTimestamp = await tsaClient.timestamp(
    calculateSHA512(JSON.stringify(archive))
  );
  
  archive.renewalTimestamps.push(renewalTimestamp);
  archive.metadata.expiresAt = new Date(
    Date.now() + 20 * 365 * 24 * 60 * 60 * 1000
  );
  
  // Store renewed archive
  await wormStorage.store('ltv-archives', archive);
}
```

### 5.4. Schedule de Renovación LTV

| Evento | Frecuencia | Acción | Responsable |
|--------|-----------|--------|-------------|
| **Creación de archive** | Por documento | Crear LTV archive completo | Motor responsable |
| **Primera renovación** | 5 años después | Renewal timestamp + validation data update | KIZUSHI (automated) |
| **Renovaciones posteriores** | Cada 5 años | Renewal timestamp + validation data update | KIZUSHI (automated) |
| **Verificación de integridad** | Anual | Verify all hashes and signatures | KIZUSHI (automated) |
| **Migración de algoritmos** | Según NIST | Update to new PQC algorithms if needed | Chief Cryptographer |

---

## 6. WORM Storage

### 6.1. Arquitectura WORM

**Write Once, Read Many (WORM):**

```plantuml
@startuml WORM_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura WORM Storage — HAYATE (疾風)

package "📝 Write Path" {
    rectangle "Application" as App
    rectangle "WORM Gateway" as Gateway
    rectangle "Validation" as Validation
    rectangle "S3 Object Lock" as S3
}

package "📖 Read Path" {
    rectangle "Application" as AppRead
    rectangle "WORM Gateway" as GatewayRead
    rectangle "S3 Object Lock" as S3Read
}

package "🔐 Security" {
    rectangle "Immutable policy" as Policy
    rectangle "Compliance mode" as Compliance
    rectangle "Retention period" as Retention
}

App --> Gateway : "Write request"
Gateway --> Validation : "Validate + hash"
Validation --> S3 : "Store with Object Lock"
S3 --> Policy : "Enforce immutability"
Policy --> Compliance : "Compliance mode"
Compliance --> Retention : "Retention period"

AppRead --> GatewayRead : "Read request"
GatewayRead --> S3Read : "Retrieve"
S3Read --> AppRead : "Return data"

note right of S3
  **S3 Object Lock:**
  - Compliance mode (no bypass)
  - Retention period (years)
  - Legal hold (indefinite)
end note

note right of Policy
  **Immutable Policy:**
  - No delete
  - No modify
  - No overwrite
  - Only append (new versions)
end note

@enduml
```

### 6.2. Tipos de Datos en WORM

| Tipo de Dato | Retención | Modo | Ejemplo |
|--------------|-----------|------|---------|
| **Eventos de dominio** | Permanente | Compliance | `EquinoRegistrado`, `AdopcionCompletada` |
| **Audit logs** | 7 años | Compliance | Login attempts, access logs |
| **Documentos legales** | Permanente | Compliance + Legal Hold | Contratos, sentencias, certificados |
| **Consentimientos** | Permanente + 7 años post-revocación | Compliance | Consent records with ZKP |
| **Firmas PQC** | Permanente | Compliance | Hybrid signatures |
| **LTV Archives** | Permanente | Compliance | Long-term validation archives |
| **Backups críticos** | Según política | Governance | Database backups |
| **Métricas de impacto** | Permanente | Compliance | SROI calculations, impact reports |

### 6.3. Implementación de WORM

```typescript
// worm-storage.ts
import { S3Client, PutObjectCommand, GetObjectCommand } from '@aws-sdk/client-s3';

interface WORMStorageConfig {
  bucketName: string;
  retentionYears: number;
  complianceMode: boolean;
  legalHold?: boolean;
}

class WORMStorage {
  private s3Client: S3Client;
  private config: WORMStorageConfig;
  
  constructor(config: WORMStorageConfig) {
    this.s3Client = new S3Client({ region: 'us-east-1' });
    this.config = config;
  }
  
  async store(
    key: string,
    data: Buffer,
    metadata: Record<string, string> = {}
  ): Promise<void> {
    const retentionDate = new Date();
    retentionDate.setFullYear(
      retentionDate.getFullYear() + this.config.retentionYears
    );
    
    const command = new PutObjectCommand({
      Bucket: this.config.bucketName,
      Key: key,
      Body: data,
      Metadata: {
        ...metadata,
        'worm-retention-date': retentionDate.toISOString(),
        'worm-compliance-mode': this.config.complianceMode.toString(),
        'worm-created-at': new Date().toISOString()
      },
      ObjectLockMode: this.config.complianceMode ? 'COMPLIANCE' : 'GOVERNANCE',
      ObjectLockRetainUntilDate: retentionDate,
      ObjectLockLegalHoldStatus: this.config.legalHold ? 'ON' : 'OFF'
    });
    
    await this.s3Client.send(command);
  }
  
  async retrieve(key: string): Promise<Buffer> {
    const command = new GetObjectCommand({
      Bucket: this.config.bucketName,
      Key: key
    });
    
    const response = await this.s3Client.send(command);
    const stream = response.Body;
    
    return new Promise((resolve, reject) => {
      const chunks: Buffer[] = [];
      stream.on('data', (chunk) => chunks.push(chunk));
      stream.on('end', () => resolve(Buffer.concat(chunks)));
      stream.on('error', reject);
    });
  }
  
  async verifyIntegrity(key: string, expectedHash: string): Promise<boolean> {
    const data = await this.retrieve(key);
    const actualHash = await calculateSHA512(data);
    return actualHash === expectedHash;
  }
}

// Usage
const wormStorage = new WORMStorage({
  bucketName: 'hayate-worm-archives',
  retentionYears: 20,
  complianceMode: true,
  legalHold: false
});

await wormStorage.store(
  'events/2026/12/10/equino-registrado-123.json',
  Buffer.from(JSON.stringify(eventData)),
  {
    'event-type': 'EquinoRegistrado',
    'equino-id': '550e8400-e29b-41d4-a716-446655440000',
    'tenant-id': 'tenant-123'
  }
);
```

---

## 7. Agile Cryptography

### 7.1. Framework de Crypto Agility

**Principios:**

1. **Algorithm abstraction**: Código no depende de algoritmos específicos
2. **Configuration-driven**: Algoritmos configurables sin redeploy
3. **Versioned algorithms**: Múltiples versiones de algoritmos coexisten
4. **Graceful migration**: Migración sin downtime ni pérdida de datos
5. **Backward compatibility**: Datos antiguos siguen siendo verificables

### 7.2. Arquitectura Crypto-Agile

```typescript
// crypto-agile-framework.ts
interface CryptoAlgorithm {
  name: string;
  version: string;
  type: 'signature' | 'encryption' | 'hash' | 'key-exchange';
  securityLevel: number; // NIST level 1-5
  quantumResistant: boolean;
  deprecated: boolean;
  deprecationDate?: Date;
}

interface CryptoService {
  sign(data: Buffer, keyId: string): Promise<Signature>;
  verify(data: Buffer, signature: Signature, publicKey: string): Promise<boolean>;
  encrypt(data: Buffer, publicKey: string): Promise<Buffer>;
  decrypt(data: Buffer, privateKey: string): Promise<Buffer>;
  hash(data: Buffer): Promise<string>;
  generateKeyPair(algorithm: CryptoAlgorithm): Promise<KeyPair>;
}

class AgileCryptoService implements CryptoService {
  private algorithms: Map<string, CryptoAlgorithm>;
  private currentAlgorithms: Map<string, string>; // type -> algorithm name
  
  constructor() {
    this.algorithms = new Map();
    this.currentAlgorithms = new Map();
    this.registerAlgorithms();
  }
  
  private registerAlgorithms(): void {
    // Register all supported algorithms
    this.algorithms.set('ML-DSA-65', {
      name: 'ML-DSA-65',
      version: '1.0',
      type: 'signature',
      securityLevel: 3,
      quantumResistant: true,
      deprecated: false
    });
    
    this.algorithms.set('Ed25519', {
      name: 'Ed25519',
      version: '1.0',
      type: 'signature',
      securityLevel: 1,
      quantumResistant: false,
      deprecated: false // Keep for hybrid signatures
    });
    
    this.algorithms.set('ML-KEM-1024', {
      name: 'ML-KEM-1024',
      version: '1.0',
      type: 'key-exchange',
      securityLevel: 5,
      quantumResistant: true,
      deprecated: false
    });
    
    this.algorithms.set('AES-256-GCM', {
      name: 'AES-256-GCM',
      version: '1.0',
      type: 'encryption',
      securityLevel: 5,
      quantumResistant: true, // Symmetric, quantum-safe with 256-bit
      deprecated: false
    });
    
    this.algorithms.set('SHA-512', {
      name: 'SHA-512',
      version: '1.0',
      type: 'hash',
      securityLevel: 3,
      quantumResistant: true, // 512-bit hash, quantum-safe
      deprecated: false
    });
    
    // Set current algorithms
    this.currentAlgorithms.set('signature', 'ML-DSA-65');
    this.currentAlgorithms.set('key-exchange', 'ML-KEM-1024');
    this.currentAlgorithms.set('encryption', 'AES-256-GCM');
    this.currentAlgorithms.set('hash', 'SHA-512');
  }
  
  async sign(data: Buffer, keyId: string): Promise<Signature> {
    const algorithmName = this.currentAlgorithms.get('signature')!;
    const algorithm = this.algorithms.get(algorithmName)!;
    
    // Delegate to algorithm-specific implementation
    return this.getSigner(algorithm).sign(data, keyId);
  }
  
  async migrateAlgorithm(type: string, newAlgorithm: string): Promise<void> {
    const oldAlgorithm = this.currentAlgorithms.get(type)!;
    
    // Validate new algorithm
    if (!this.algorithms.has(newAlgorithm)) {
      throw new Error(`Algorithm ${newAlgorithm} not registered`);
    }
    
    // Update current algorithm
    this.currentAlgorithms.set(type, newAlgorithm);
    
    // Mark old algorithm as deprecated
    const oldAlgo = this.algorithms.get(oldAlgorithm)!;
    oldAlgo.deprecated = true;
    oldAlgo.deprecationDate = new Date();
    
    console.log(`Migrated ${type} from ${oldAlgorithm} to ${newAlgorithm}`);
  }
  
  private getSigner(algorithm: CryptoAlgorithm): Signer {
    // Factory method to get algorithm-specific signer
    switch (algorithm.name) {
      case 'ML-DSA-65':
        return new MLDSASigner();
      case 'Ed25519':
        return new Ed25519Signer();
      default:
        throw new Error(`Unknown signature algorithm: ${algorithm.name}`);
    }
  }
}
```

### 7.3. Plan de Migración de Algoritmos

| Fase | Duración | Acción | Riesgo |
|------|----------|--------|--------|
| **Fase 1: Evaluación** | 3 meses | Evaluar nuevos algoritmos PQC | Bajo |
| **Fase 2: Testing** | 3 meses | Test en staging con datos reales | Medio |
| **Fase 3: Dual Operation** | 6 meses | Ambos algoritmos operativos | Bajo |
| **Fase 4: Migration** | 3 meses | Migrar datos antiguos al nuevo algoritmo | Medio |
| **Fase 5: Deprecation** | 3 meses | Deprecar algoritmo antiguo | Bajo |
| **Total** | **18 meses** | | |

---

## 8. Hash Encadenado

### 8.1. Estructura de Hash Chain

```typescript
// hash-chain.ts
interface HashChainLink {
  index: number;
  data: any;
  dataHash: string; // SHA-512 of data
  previousHash: string; // SHA-512 of previous link
  currentHash: string; // SHA-512 of (previousHash + dataHash + metadata)
  metadata: {
    timestamp: string;
    actorId: string;
    motorId: string;
    eventType: string;
  };
  signature: HybridSignature; // PQC signature of currentHash
}

class HashChain {
  private links: HashChainLink[] = [];
  
  async addLink(
    data: any,
    metadata: HashChainLink['metadata'],
    signer: Signer
  ): Promise<HashChainLink> {
    const index = this.links.length;
    const dataHash = await calculateSHA512(JSON.stringify(data));
    const previousHash = index > 0 
      ? this.links[index - 1].currentHash 
      : '0'.repeat(128); // Genesis block
    
    const currentHashInput = previousHash + dataHash + JSON.stringify(metadata);
    const currentHash = await calculateSHA512(currentHashInput);
    
    const signature = await signer.sign(Buffer.from(currentHash));
    
    const link: HashChainLink = {
      index,
      data,
      dataHash,
      previousHash,
      currentHash,
      metadata,
      signature
    };
    
    this.links.push(link);
    return link;
  }
  
  async verifyChain(): Promise<boolean> {
    for (let i = 0; i < this.links.length; i++) {
      const link = this.links[i];
      
      // Verify previous hash linkage
      if (i > 0) {
        const previousLink = this.links[i - 1];
        if (link.previousHash !== previousLink.currentHash) {
          console.error(`Hash chain broken at index ${i}`);
          return false;
        }
      }
      
      // Verify data hash
      const calculatedDataHash = await calculateSHA512(JSON.stringify(link.data));
      if (calculatedDataHash !== link.dataHash) {
        console.error(`Data hash mismatch at index ${i}`);
        return false;
      }
      
      // Verify current hash
      const currentHashInput = link.previousHash + link.dataHash + JSON.stringify(link.metadata);
      const calculatedCurrentHash = await calculateSHA512(currentHashInput);
      if (calculatedCurrentHash !== link.currentHash) {
        console.error(`Current hash mismatch at index ${i}`);
        return false;
      }
      
      // Verify signature
      const signatureValid = await verifyHybridSignature(
        Buffer.from(link.currentHash),
        link.signature
      );
      if (!signatureValid) {
        console.error(`Signature invalid at index ${i}`);
        return false;
      }
    }
    
    return true;
  }
}
```

### 8.2. Casos de Uso de Hash Chain

| Caso de Uso | Motor | Datos Encadenados | Frecuencia |
|-------------|-------|-------------------|------------|
| **Event Sourcing** | KIZUSHI | Todos los eventos de dominio | Por cada evento |
| **Audit Trail** | Todos | Logs de auditoría | Por cada acción crítica |
| **Chain of Custody** | RESCUE, HOUSHI | Evidencia legal | Por cada transferencia |
| **Consent Records** | HITO | Consentimientos y revocaciones | Por cada cambio |
| **Financial Transactions** | OMOTE | Donaciones y pagos | Por cada transacción |
| **Medical Records** | VITA | Cambios en historia clínica | Por cada actualización |

---

## 9. Key Management

### 9.1. Jerarquía de Claves

```plantuml
@startuml Key_Hierarchy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Jerarquía de Claves Criptográficas — HAYATE (疾風)

rectangle "🔐 Master Key (HSM/TEE)" as MasterKey {
    rectangle "Root CA Key" as RootCA
    rectangle "Key Encryption Key (KEK)" as KEK
}

rectangle "🔑 Intermediate Keys" as Intermediate {
    rectangle "Signing Key (ML-DSA-65)" as SigningKey
    rectangle "Encryption Key (ML-KEM-1024)" as EncryptionKey
    rectangle "Hash Key (SHA-512)" as HashKey
}

rectangle "📄 Data Keys" as DataKeys {
    rectangle "Document Signing Key" as DocKey
    rectangle "Database Encryption Key" as DBKey
    rectangle "File Encryption Key" as FileKey
    rectangle "Session Key" as SessionKey
}

MasterKey --> Intermediate : "Encrypts/Decrypts"
Intermediate --> DataKeys : "Encrypts/Decrypts"
DataKeys --> Data : "Encrypts/Decrypts"

note right of MasterKey
  **Storage:**
  - HSM (Hardware Security Module)
  - TEE (Trusted Execution Environment)
  - Secure Enclave (iOS/Android)
  
  **Access:**
  - MFA required
  - Audit logged
  - Rotation: 1 year
end note

note right of DataKeys
  **Usage:**
  - Per-document or per-session
  - Short-lived (sessions)
  - Long-lived (documents)
  
  **Storage:**
  - Encrypted by Intermediate Keys
  - Never in plaintext
end note

@enduml
```

### 9.2. Key Lifecycle Management

| Fase | Acción | Frecuencia | Responsable |
|------|--------|-----------|-------------|
| **Generation** | Generar par de claves con entropía suficiente | Por necesidad | Crypto Service |
| **Distribution** | Distribuir claves públicas, proteger privadas | Por necesidad | Key Management Service |
| **Usage** | Usar claves para operaciones criptográficas | Continua | Applications |
| **Rotation** | Rotar claves según política | Anual (master), mensual (session) | Key Management Service |
| **Backup** | Backup de claves en HSM secundario | Automático | Key Management Service |
| **Recovery** | Recuperar claves de backup | Por incidente | Crypto Team |
| **Destruction** | Destruir claves comprometidas o expiradas | Por necesidad | Key Management Service |
| **Audit** | Auditar uso de claves | Trimestral | Security Team |

### 9.3. Key Storage por Contexto

| Contexto | Storage | Protección | Acceso |
|----------|---------|------------|--------|
| **Server-side (cloud)** | AWS KMS, HashiCorp Vault | HSM, encryption at rest | IAM roles, MFA |
| **Server-side (on-premise)** | Thales HSM, YubiHSM | Hardware security module | Physical + logical access |
| **Mobile (iOS)** | Secure Enclave | Hardware isolation | Biometric + passcode |
| **Mobile (Android)** | TrustZone / Keystore | Hardware isolation | Biometric + PIN |
| **Edge devices (IoT)** | Secure Element (SE) | Hardware isolation | Device certificate |
| **Backup** | Encrypted backup vault | AES-256-GCM + PQC | Multi-sig, MFA |

---

## 10. Compliance Criptográfico

### 10.1. Estándares y Regulaciones

| Estándar/Regulación | Requisito Criptográfico | Implementación HAYATE | Compliance Status |
|---------------------|------------------------|----------------------|-------------------|
| **NIST PQC (FIPS 203, 204, 205)** | Algoritmos post-cuánticos | ML-DSA, ML-KEM, SLH-DSA | ✅ Compliant |
| **RFC 3126 (LTV)** | Validación a largo plazo | LTV archives con renovaciones | ✅ Compliant |
| **RFC 3161 (Timestamp)** | Timestamps confiables | TSA integration | ✅ Compliant |
| **ISO 27001** | Gestión de claves criptográficas | Key hierarchy + HSM | ✅ Compliant |
| **ISO 27002** | Controles criptográficos | Encryption at rest + in transit | ✅ Compliant |
| **GDPR Art. 32** | Cifrado de datos personales | AES-256-GCM + PQC | ✅ Compliant |
| **AI Act Art. 15** | Robustez y seguridad de IA | Model signing + integrity checks | ✅ Compliant |
| **PCI-DSS Req. 3** | Cifrado de datos de tarjetas | Tokenization + AES-256 | ✅ Compliant |
| **eIDAS 2.0** | Firmas electrónicas avanzadas | PQC signatures + LTV | ✅ Compliant |
| **SOC 2 CC6.1** | Controles de cifrado | Encryption everywhere | ✅ Compliant |

### 10.2. Audit Criptográfico

**Frecuencia:**

| Tipo de Audit | Frecuencia | Alcance | Auditor |
|---------------|-----------|---------|---------|
| **Internal crypto audit** | Trimestral | Algoritmos, claves, configuraciones | Security Team |
| **External crypto audit** | Anual | Compliance con estándares | Third-party firm |
| **Penetration testing** | Anual | Vulnerabilidades criptográficas | Security researchers |
| **Key rotation audit** | Por rotación | Proceso de rotación de claves | Security Team |
| **Incident response** | Por incidente | Compromiso de claves | Security Team + Legal |

**Checklist de Audit:**

```markdown
## Cryptographic Audit Checklist

### Algorithms
- [ ] All algorithms are NIST-approved or equivalent
- [ ] PQC algorithms are implemented correctly
- [ ] Deprecated algorithms are not in use
- [ ] Algorithm versions are documented

### Keys
- [ ] Key hierarchy is properly implemented
- [ ] Master keys are stored in HSM/TEE
- [ ] Key rotation is performed on schedule
- [ ] Key backup and recovery procedures are tested
- [ ] Compromised keys are revoked immediately

### Signatures
- [ ] Hybrid signatures (classical + PQC) are used
- [ ] LTV archives are created for legal documents
- [ ] Signature verification is implemented correctly
- [ ] Timestamp services are reliable and audited

### Encryption
- [ ] Data at rest is encrypted (AES-256-GCM)
- [ ] Data in transit is encrypted (TLS 1.3 + PQC)
- [ ] Key exchange uses PQC (ML-KEM)
- [ ] Encryption keys are properly managed

### Compliance
- [ ] NIST PQC standards are followed
- [ ] RFC 3126 (LTV) is implemented
- [ ] GDPR Article 32 requirements are met
- [ ] ISO 27001 controls are in place
- [ ] Regular audits are performed and documented
```

---

## 11. Implementación por Motor

### 11.1. Matriz de Implementación Criptográfica

| Motor | PQC Signatures | ZKP | LTV | WORM | Hash Chain | Key Storage |
|-------|---------------|-----|-----|------|------------|-------------|
| **UMA** | ✅ VCs, certificados | ✅ Identity verification | ✅ Certificados | ✅ Event store | ✅ Identity events | HSM + TEE |
| **VAL** | ✅ Certificados deportivos | ✅ Antidoping verification | ✅ Certificados | ✅ Event store | ✅ Competition events | HSM |
| **RESCUE** | ✅ Evidencia legal | ✅ Denunciante anonymity | ✅ Legal documents | ✅ Evidence storage | ✅ Chain of custody | TEE + HSM |
| **KAIFUKU** | ✅ Certificados de rehab | ✅ QoL verification | ✅ Certificados | ✅ Event store | ✅ Rehab events | HSM |
| **SHŪTEN** | ✅ Contratos de retiro | ✅ — | ✅ Contratos | ✅ Event store | ✅ Transition events | HSM |
| **MATCH** | ✅ Contratos de adopción | ✅ Adoptante verification | ✅ Contratos | ✅ Event store | ✅ Adoption events | HSM |
| **VITA** | ✅ Certificados sanitarios | ✅ — | ✅ Certificados | ✅ Event store | ✅ Clinical events | HSM + TEE |
| **MEMORIA** | ✅ Certificados de defunción | ✅ — | ✅ Certificados | ✅ Event store | ✅ Death events | HSM |
| **TENPO** | ✅ — | ✅ — | ✅ — | ✅ Event store | ✅ Facility events | HSM |
| **HITO** | ✅ Consentimientos | ✅ Consent verification | ✅ Consentimientos | ✅ Event store | ✅ Actor events | HSM + TEE |
| **HOUSHI** | ✅ Documentos legales | ✅ Denunciante anonymity | ✅ Legal documents | ✅ Event store | ✅ Legal events | HSM |
| **KIZUSHI** | ✅ All events | ✅ — | ✅ All archives | ✅ Primary storage | ✅ Primary chain | HSM |
| **OMOTE** | ✅ Certificados fiscales | ✅ Transparency proofs | ✅ Certificados | ✅ Event store | ✅ Portal events | HSM |
| **TSUNAGU** | ✅ Webhook signatures | ✅ — | ✅ — | ✅ Event store | ✅ Integration events | HSM |
| **KIDŌ** | ✅ Local signatures | ✅ — | ✅ — | ✅ Local storage | ✅ Local chain | TEE/Secure Enclave |
| **KIZUNA** | ✅ Relation signatures | ✅ Relation privacy | ✅ Legal relations | ✅ Event store | ✅ Relation events | HSM |
| **NOTIFY** | ✅ Legal notifications | ✅ Privacy proofs | ✅ Legal notifications | ✅ Event store | ✅ Notification events | HSM |

### 11.2. Configuración por Motor

**Ejemplo: Configuración de UMA**

```yaml
# uma-crypto-config.yaml
crypto:
  signatures:
    algorithm: 'ML-DSA-65'
    hybrid: true
    classicalAlgorithm: 'Ed25519'
    ltvEnabled: true
    ltvRetentionYears: 20
  
  encryption:
    algorithm: 'AES-256-GCM'
    keyExchange: 'ML-KEM-1024'
    tlsVersion: '1.3'
  
  hashing:
    algorithm: 'SHA-512'
    chainEnabled: true
  
  keyManagement:
    masterKeyStorage: 'HSM'
    intermediateKeyStorage: 'Vault'
    dataKeyStorage: 'Encrypted DB'
    rotationPeriod: '365d'
  
  zkp:
    enabled: true
    protocol: 'zk-STARKs'
    circuit: 'identity_verification'
  
  worm:
    enabled: true
    bucket: 'hayate-uma-worm'
    retentionYears: 20
    complianceMode: true
```

---

## 12. Métricas y Monitoreo

### 12.1. Métricas Criptográficas

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **PQC signature generation time** | < 100ms | APM | Continua |
| **PQC signature verification time** | < 50ms | APM | Continua |
| **ZKP proof generation time** | < 5s | APM | Por operación |
| **ZKP proof verification time** | < 50ms | APM | Por verificación |
| **Hash calculation time (SHA-512)** | < 10ms | APM | Por operación |
| **Key rotation compliance** | 100% | Audit | Anual |
| **LTV archive creation success** | 100% | Monitoring | Por documento |
| **WORM storage integrity** | 100% | Verification | Trimestral |
| **Crypto algorithm compliance** | 100% | Audit | Trimestral |
| **Key compromise incidents** | 0 | Incident tracking | Continua |

### 12.2. Alertas Criptográficas

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **Key compromise detected** | Clave comprometida | 🔴 Critical | Revoke immediately, rotate, incident response |
| **Algorithm deprecated** | Algoritmo deprecado por NIST | 🟠 High | Plan migration, update crypto-agile config |
| **LTV renewal due** | Renovación LTV pendiente | 🟡 Medium | Schedule renewal, notify responsible |
| **WORM integrity check failed** | Hash mismatch en WORM | 🔴 Critical | Investigate, restore from backup, incident response |
| **Certificate expiration** | Certificado por expirar | 🟡 Medium | Renew certificate, update chain |
| **ZKP verification failure** | Verificación ZKP fallida | 🟠 High | Investigate, re-generate proof if needed |
| **Crypto performance degradation** | Latencia > threshold | 🟡 Medium | Investigate, scale resources if needed |

---

## 13. Herramientas y Librerías

### 13.1. Librerías Criptográficas

| Librería | Lenguaje | Uso | Versión | License |
|----------|----------|-----|---------|---------|
| **liboqs** | C/C++ | PQC algorithms (ML-DSA, ML-KEM) | 0.8.0 | MIT |
| **pqclean** | C | Clean implementations of PQC | Latest | Public Domain |
| **circom** | TypeScript/Zig | ZKP circuit compiler | 2.1.0 | Apache 2.0 |
| **snarkjs** | JavaScript | ZKP proof generation/verification | 0.7.0 | GPL-3.0 |
| **starkware** | Cairo | zk-STARKs implementation | Latest | Proprietary |
| **OpenSSL 3.x** | C | Classical crypto + PQC integration | 3.2.0 | Apache 2.0 |
| **AWS KMS** | Cloud | Key management service | Latest | Proprietary |
| **HashiCorp Vault** | Go | Secrets management | 1.15.0 | BSL 1.1 |
| **WebCrypto API** | Browser | Browser-based crypto | Native | W3C |
| **Sodium** | Multi | High-level crypto (libsodium) | 0.19.0 | ISC |

### 13.2. Herramientas de Testing

| Herramienta | Uso | Integración |
|-------------|-----|-------------|
| **NIST CAVP** | Cryptographic Algorithm Validation Program | CI/CD |
| **Crypto++** | C++ crypto library for testing | Unit tests |
| **Bouncy Castle** | Java/C# crypto for testing | Integration tests |
| **OpenSSL test vectors** | Test vectors for algorithms | Unit tests |
| **ZKP test suites** | Test suites for ZKP circuits | Unit tests |

### 13.3. HSM y TEE

| Proveedor | Producto | Uso | Certificación |
|-----------|----------|-----|---------------|
| **AWS** | CloudHSM | Server-side key storage | FIPS 140-2 Level 3 |
| **Azure** | Dedicated HSM | Server-side key storage | FIPS 140-2 Level 3 |
| **Google** | Cloud HSM | Server-side key storage | FIPS 140-2 Level 3 |
| **Thales** | Luna HSM | On-premise key storage | FIPS 140-2 Level 3 |
| **Yubico** | YubiHSM 2 | On-premise key storage | FIPS 140-2 Level 2 |
| **Apple** | Secure Enclave | Mobile key storage | Hardware isolation |
| **ARM** | TrustZone | Mobile key storage | Hardware isolation |
| **Intel** | SGX/TDX | Server-side TEE | Hardware isolation |

---

## 14. ADRs Criptográficos

### 14.1. ADR-CRYPTO-001: Hybrid Signatures (Classical + PQC)

- **Estado**: Aceptado
- **Contexto**: Necesidad de validez legal inmediata (classical) y resistencia cuántica futura (PQC).
- **Decisión**: Implementar firmas híbridas Ed25519 + ML-DSA-65 para todos los documentos legales.
- **Consecuencias**:
  - ✅ Validez legal inmediata con Ed25519
  - ✅ Resistencia cuántica con ML-DSA-65
  - ✅ Backwards compatibility
  - ⚠️ Firmas más grandes (~2.4KB + ~64B)
  - ⚠️ Overhead de doble verificación
  - ⚠️ Complejidad de implementación

### 14.2. ADR-CRYPTO-002: zk-STARKs sobre zk-SNARKs para ZKP

- **Estado**: Aceptado
- **Contexto**: Necesidad de ZKP quantum-resistant sin trusted setup.
- **Decisión**: Usar zk-STARKs en lugar de zk-SNARKs para todos los casos de uso de ZKP.
- **Consecuencias**:
  - ✅ Quantum resistant
  - ✅ No trusted setup required
  - ✅ Transparent verification
  - ⚠️ Proof sizes más grandes (~50KB vs ~200B)
  - ⚠️ Verification time más lento (~50ms vs ~5ms)
  - ⚠️ Menor madurez de tooling

### 14.3. ADR-CRYPTO-003: LTV con Renovación cada 5 Años

- **Estado**: Aceptado
- **Contexto**: Documentos legales deben mantener validez por 20+ años, pero certificados y algoritmos evolucionan.
- **Decisión**: Implementar LTV archives con renovaciones cada 5 años para mantener validez.
- **Consecuencias**:
  - ✅ Validez legal 20+ años garantizada
  - ✅ Adaptación a evolución de algoritmos
  - ✅ Compliance con RFC 3126
  - ⚠️ Costo de almacenamiento de renovaciones
  - ⚠️ Complejidad de gestión de renovaciones
  - ⚠️ Dependencia de TSA confiable a largo plazo

### 14.4. ADR-CRYPTO-004: WORM Storage con Compliance Mode

- **Estado**: Aceptado
- **Contexto**: Audit trails y documentos legales deben ser inmutables incluso ante administradores.
- **Decisión**: Usar S3 Object Lock en Compliance Mode para todos los datos críticos.
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de storage
  - ✅ Compliance con regulaciones de retención
  - ✅ Prevención de alteración fraudulenta
  - ⚠️ No se pueden corregir errores (solo agregar enmiendas)
  - ⚠️ Costo de WORM storage (más alto que estándar)
  - ⚠️ Requiere proceso de retención bien definido

### 14.5. ADR-CRYPTO-005: Crypto Agility Framework

- **Estado**: Aceptado
- **Contexto**: Algoritmos criptográficos evolucionan; el sistema debe poder migrar sin downtime.
- **Decisión**: Implementar crypto-agile framework con abstracción de algoritmos y migración gradual.
- **Consecuencias**:
  - ✅ Migración sin downtime
  - ✅ Adaptación a nuevos estándares
  - ✅ Backwards compatibility
  - ⚠️ Complejidad de implementación
  - ⚠️ Overhead de abstracción
  - ⚠️ Requiere testing exhaustivo de migraciones

### 14.6. ADR-CRYPTO-006: SHA-512 para Hash Chains (sobre SHA-256)

- **Estado**: Aceptado
- **Contexto**: Hash chains deben ser resistentes a ataques cuánticos (Grover's algorithm).
- **Decisión**: Usar SHA-512 en lugar de SHA-256 para todas las hash chains.
- **Consecuencias**:
  - ✅ 256-bit security against quantum attacks
  - ✅ Mayor resistencia a colisiones
  - ✅ Future-proof para 20+ años
  - ⚠️ Hashes más grandes (64B vs 32B)
  - ⚠️ Slightly slower computation
  - ⚠️ Más storage para hash chains

### 14.7. ADR-CRYPTO-007: HSM + TEE para Key Storage

- **Estado**: Aceptado
- **Contexto**: Claves maestras deben estar protegidas incluso ante compromiso del sistema operativo.
- **Decisión**: Usar HSM para server-side keys y TEE/Secure Enclave para mobile/edge keys.
- **Consecuencias**:
  - ✅ Protección hardware de claves
  - ✅ Aislamiento de claves del OS
  - ✅ Compliance con mejores prácticas
  - ⚠️ Costo de HSM (USD 10K-50K)
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencia de proveedores específicos

---

## 15. Referencias Cruzadas

### 15.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **10_AI_Ethics_Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Ética en uso de criptografía |
| **11_Privacy_Framework** | `00_Global/G_Gobierno_Documental/11_Privacy_Retention_and_Consent_Framework.md` | Privacidad con soporte criptográfico |
| **Security_Threat_Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Amenazas criptográficas |
| **KIZUSHI_Engine_Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | Implementación de hash chain y WORM |
| **HITO_Engine_Architecture** | `00_Global/B_Arquitectura/HITO_Engine_Architecture.md` | Implementación de ZKP para consentimientos |

### 15.2. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **FIPS 203 (ML-KEM)** | NIST | https://csrc.nist.gov/pqc | Key encapsulation |
| **FIPS 204 (ML-DSA)** | NIST | https://csrc.nist.gov/pqc | Digital signatures |
| **FIPS 205 (SLH-DSA)** | NIST | https://csrc.nist.gov/pqc | Stateless hash-based signatures |
| **RFC 3126 (LTV)** | IETF | https://tools.ietf.org/html/rfc3126 | Long-term validation |
| **RFC 3161 (Timestamp)** | IETF | https://tools.ietf.org/html/rfc3161 | Trusted timestamps |
| **RFC 8017 (PKCS#1)** | IETF | https://tools.ietf.org/html/rfc8017 | RSA cryptography |
| **ISO 27001** | ISO | https://www.iso.org/ | Information security |
| **ISO 27002** | ISO | https://www.iso.org/ | Security controls |
| **GDPR Art. 32** | EU | https://gdpr.eu/ | Security of processing |
| **eIDAS 2.0** | EU | https://digital-strategy.ec.europa.eu/ | Electronic signatures |

### 15.3. Herramientas y Librerías

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **PQC Libraries** | liboqs, pqclean | Post-quantum algorithms |
| **ZKP Frameworks** | Circom, snarkjs, StarkWare | Zero-knowledge proofs |
| **Key Management** | AWS KMS, HashiCorp Vault | Key storage and management |
| **HSM** | Thales Luna, YubiHSM | Hardware key storage |
| **TEE** | Intel SGX/TDX, ARM TrustZone | Trusted execution |
| **Hash Functions** | OpenSSL, libsodium | SHA-512, hashing |
| **Digital Signatures** | OpenSSL, WebCrypto | Ed25519, RSA, PQC |
| **Encryption** | OpenSSL, libsodium | AES-256-GCM, ML-KEM |
| **Testing** | NIST CAVP, Crypto++ | Cryptographic validation |
| **Monitoring** | Custom metrics, APM | Crypto performance |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Cryptographic Standards con PQC (ML-DSA, ML-KEM), ZKP (zk-STARKs), LTV (RFC 3126), WORM, Agile Crypto, Hash Chains, Key Management, compliance, implementación por motor, métricas, herramientas y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** NIST PQC Standards (FIPS 203, 204, 205) (`https://csrc.nist.gov/pqc`)
- **Anexo B:** RFC 3126 - Long-Term Validation (`https://tools.ietf.org/html/rfc3126`)
- **Anexo C:** RFC 3161 - Timestamp Protocol (`https://tools.ietf.org/html/rfc3161`)
- **Anexo D:** liboqs Documentation (`https://github.com/open-quantum-safe/liboqs`)
- **Anexo E:** Circom Documentation (`https://docs.circom.io/`)
- **Anexo F:** AWS KMS Documentation (`https://docs.aws.amazon.com/kms/`)
- **Anexo G:** HashiCorp Vault Documentation (`https://www.vaultproject.io/docs`)
- **Anexo H:** ISO 27001 Cryptographic Controls (`https://www.iso.org/standard/27001`)
- **Anexo I:** GDPR Article 32 - Security of Processing (`https://gdpr.eu/article-32-security-of-processing/`)
- **Anexo J:** eIDAS 2.0 Regulation (`https://digital-strategy.ec.europa.eu/en/policies/eidas-regulation`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Criptografía de vanguardia como pilar de seguridad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔐 Este documento contiene estándares criptográficos críticos. Acceso restringido a equipos de seguridad y arquitectura.</i>
</div>