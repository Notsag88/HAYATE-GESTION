# Offline First Strategy — Estrategia de Operación Offline-First y Resiliencia en Campo

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** D_Operaciones  
> **Motor Transversal:** KIDŌ (稼働)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estrategia Operacional — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, SREs, ingenieros de movilidad y auditores de resiliencia  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Diseño Offline-First](#2-principios-de-diseño-offline-first)
- [3. Arquitectura de Sincronización](#3-arquitectura-de-sincronización)
- [4. CRDTs y Resolución de Conflictos](#4-crdts-y-resolución-de-conflictos)
- [5. Almacenamiento Local Seguro](#5-almacenamiento-local-seguro)
- [6. Edge AI e Inferencia Offline](#6-edge-ai-e-inferencia-offline)
- [7. Modo Emergencia y Comunicación Alternativa](#7-modo-emergencia-y-comunicación-alternativa)
- [8. Optimización de Recursos](#8-optimización-de-recursos)
- [9. Seguridad en Dispositivos Edge](#9-seguridad-en-dispositivos-edge)
- [10. Estrategia de Sincronización Delta](#10-estrategia-de-sincronización-delta)
- [11. Monitoreo y Observabilidad Offline](#11-monitoreo-y-observabilidad-offline)
- [12. ADRs de Offline-First](#12-adrs-de-offline-first)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es esta estrategia?

Esta **Offline First Strategy** define cómo HAYATE garantiza la **operación continua en entornos sin conectividad** o con conectividad intermitente, particularmente crítico para operaciones de rescate en zonas rurales, montañas, o durante desastres naturales donde la infraestructura de comunicación puede estar comprometida.

### 1.2. Alcance

Esta estrategia cubre:

- ✅ **Operación 100% offline** sin degradación funcional
- ✅ **Sincronización inteligente** cuando la conectividad se restaura
- ✅ **Resolución automática de conflictos** con CRDTs
- ✅ **Edge AI** para inferencia en dispositivo sin cloud
- ✅ **Modo emergencia** con comunicación alternativa (BLE, LoRa, satellite)
- ✅ **Seguridad criptográfica** en dispositivos potencialmente comprometidos
- ✅ **Optimización de recursos** (batería, almacenamiento, datos)
- ✅ **Resiliencia ante fallos** de infraestructura central

### 1.3. Casos de Uso Críticos

| Caso de Uso | Contexto | Requisitos Offline | Impacto si Falla |
|-------------|----------|-------------------|------------------|
| **Rescate en zona rural** | Sin cobertura celular | 100% funcional | Vida animal en riesgo |
| **Veterinaria de emergencia** | Campo sin internet | HC completa + diagnósticos | Sufrimiento animal |
| **Operativo durante desastre** | Infraestructura caída | Comunicación alternativa | Coordinación imposible |
| **Transporte de equinos** | Zonas remotas | Tracking + documentación | Pérdida de trazabilidad |
| **Inspección de instalaciones** | Áreas sin WiFi | Checklists + fotos | Compliance regulatorio |

---

## 2. Principios de Diseño Offline-First

### 2.1. Los 10 Principios de Offline-First

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **OF1** | **Local-First Architecture** | El dispositivo opera independientemente del cloud | SQLCipher + CRDTs |
| **OF2** | **Sync is a Feature, Not a Requirement** | La sincronización mejora la experiencia pero no es obligatoria | Delta sync con vector clocks |
| **OF3** | **Conflict Resolution by Design** | Los conflictos se resuelven automáticamente, no manualmente | CRDTs (Yjs, Automerge) |
| **OF4** | **Security at the Edge** | Los datos en dispositivo están tan protegidos como en el cloud | TEE + SQLCipher + PQC |
| **OF5** | **Resource Consciousness** | Batería, almacenamiento y datos son limitados; optimizar siempre | Batch processing, compression |
| **OF6** | **Graceful Degradation** | Si algo falla, degradar funcionalidad, no colapsar | Circuit breakers, fallbacks |
| **OF7** | **Eventual Consistency** | Aceptar que la consistencia es eventual, no inmediata | CRDTs, vector clocks |
| **OF8** | **User Experience Continuity** | El usuario no debe percibir la diferencia entre online/offline | UI unificada, indicadores sutiles |
| **OF9** | **Data Sovereignty** | El usuario controla sus datos locales; puede exportar/eliminar | Portabilidad, crypto-shredding |
| **OF10** | **Resilience by Default** | El sistema asume que la red fallará; diseña para ello | Multi-path sync, retry logic |

### 2.2. Comparación: Online-First vs. Offline-First

| Aspecto | Online-First Tradicional | Offline-First (HAYATE) |
|---------|-------------------------|------------------------|
| **Arquitectura** | Cloud-centric | Edge-centric |
| **Datos** | Servidor es fuente de verdad | Dispositivo es fuente de verdad local |
| **Sincronización** | Opcional, para backup | Obligatoria, para colaboración |
| **Conflictos** | Last-write-wins o manual | CRDTs automáticos |
| **Seguridad** | Perímetro de red | Zero-trust en dispositivo |
| **UX** | Spinner de "cargando..." | Funcionalidad inmediata |
| **Resiliencia** | Depende de uptime del servidor | Independiente de infraestructura |
| **Costo** | Alto (siempre conectado) | Bajo (solo sync cuando necesario) |

---

## 3. Arquitectura de Sincronización

### 3.1. Diagrama de Arquitectura Offline-First

```plantuml
@startuml Offline_First_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura Offline-First — HAYATE (疾風)

package "📱 Dispositivo Edge (Mobile/Tablet)" {
    rectangle "UI Layer\n(React Native / Flutter)" as UI
    rectangle "Business Logic\n(Domain Models)" as Logic
    rectangle "Local Database\n(SQLCipher + CRDTs)" as LocalDB
    rectangle "Sync Queue\n(Pending Changes)" as SyncQueue
    rectangle "Edge AI Engine\n(TensorFlow Lite)" as EdgeAI
    rectangle "Secure Enclave\n(TEE / Keychain)" as TEE
}

package "🔄 Sync Layer" {
    rectangle "Delta Sync Engine\n(Protobuf + Compression)" as DeltaSync
    rectangle "Conflict Resolver\n(CRDT Merge)" as ConflictResolver
    rectangle "Retry Manager\n(Exponential Backoff)" as Retry
    rectangle "Connectivity Monitor\n(Network State)" as Connectivity
}

package "☁️ Cloud Backend" {
    rectangle "API Gateway\n(Kong + Rate Limiting)" as APIGW
    rectangle "Sync Service\n(KIDŌ Engine)" as SyncService
    rectangle "Event Store\n(KIZUSHI + WORM)" as EventStore
    rectangle "Conflict Resolution\n(Server-side CRDT)" as ServerCRDT
}

UI --> Logic : "User actions"
Logic --> LocalDB : "Read/Write local"
LocalDB --> SyncQueue : "Queue changes"
SyncQueue --> DeltaSync : "Prepare sync"
DeltaSync --> Connectivity : "Check network"
Connectivity --> Retry : "If offline, retry later"
Retry --> DeltaSync : "When online"
DeltaSync --> APIGW : "Send delta"
APIGW --> SyncService : "Process sync"
SyncService --> EventStore : "Persist events"
SyncService --> ServerCRDT : "Resolve conflicts"
ServerCRDT --> SyncService : "Resolved state"
SyncService --> DeltaSync : "Send server changes"
DeltaSync --> LocalDB : "Apply remote changes"
LocalDB --> ConflictResolver : "Merge CRDTs"
ConflictResolver --> LocalDB : "Merged state"

Logic --> EdgeAI : "Inference requests"
EdgeAI --> TEE : "Secure model storage"
LocalDB --> TEE : "Encrypted keys"

note right of LocalDB
  **Fuente de verdad local**
  SQLCipher + AES-256-GCM
  CRDTs para merge
end note

note right of SyncQueue
  **Cola de cambios pendientes**
  Vector clocks
  Priorización por criticidad
end note

note right of EdgeAI
  **Inferencia offline**
  Detección de lesiones
  Sin dependencia de cloud
end note

@enduml
```

### 3.2. Componentes Clave

| Componente | Tecnología | Responsabilidad |
|------------|------------|-----------------|
| **Local Database** | SQLCipher + SQLite | Almacenamiento cifrado de datos locales |
| **CRDT Engine** | Yjs / Automerge | Resolución automática de conflictos |
| **Sync Queue** | Custom (FIFO + priority) | Cola de cambios pendientes de sync |
| **Delta Sync** | Protobuf + gzip | Compresión y envío solo de cambios |
| **Vector Clocks** | Custom implementation | Tracking de causalidad de cambios |
| **Edge AI** | TensorFlow Lite / ONNX Runtime | Inferencia de modelos ML offline |
| **Secure Enclave** | iOS Secure Enclave / Android Keystore | Almacenamiento seguro de claves |
| **Connectivity Monitor** | NetworkInfo API | Detección de estado de red |
| **Retry Manager** | Exponential backoff + jitter | Reintentos inteligentes de sync |

---

## 4. CRDTs y Resolución de Conflictos

### 4.1. Tipos de CRDTs Utilizados

| Tipo de CRDT | Uso en HAYATE | Ejemplo | Operación de Merge |
|--------------|---------------|---------|-------------------|
| **LWW-Register** (Last-Writer-Wins) | Campos simples (nombre, estado) | Nombre del equino | Timestamp más reciente gana |
| **OR-Set** (Observed-Remove Set) | Colecciones (tags, fotos) | Lista de fotos del equino | Unión de adds, remoción de deletes |
| **PN-Counter** (Positive-Negative Counter) | Contadores (visitas, dosis) | Número de visitas veterinarias | Suma de incrementos y decrementos |
| **Yjs Text** | Texto rico (notas clínicas) | Notas de evolución clínica | Merge caracter por caracter |
| **Automerge Map** | Objetos complejos | Perfil completo del equino | Merge recursivo de propiedades |

### 4.2. Ejemplo de Resolución de Conflictos

**Escenario: Dos veterinarios editan la misma historia clínica offline**

```plantuml
@startuml CRDT_Conflict_Resolution
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Resolución de Conflictos con CRDTs — HAYATE (疾風)

participant "Veterinario A\n(Offline)" as VetA
participant "Dispositivo A\n(Local DB + CRDT)" as DeviceA
participant "Cloud Backend\n(KIDŌ Sync Service)" as Cloud
participant "Dispositivo B\n(Local DB + CRDT)" as DeviceB
participant "Veterinario B\n(Offline)" as VetB

VetA -> DeviceA : "1. Edita diagnóstico:\n'Fractura de tibia'"
DeviceA -> DeviceA : "2. Aplica cambio local\n(LWW-Register + vector clock)"

VetB -> DeviceB : "3. Edita mismo diagnóstico:\n'Fractura de fémur'"
DeviceB -> DeviceB : "4. Aplica cambio local\n(LWW-Register + vector clock)"

DeviceA -> Cloud : "5. Sync cuando online\n(envía cambio + vector clock)"
Cloud -> Cloud : "6. Aplica cambio\n(estado: 'Fractura de tibia')"

DeviceB -> Cloud : "7. Sync cuando online\n(envía cambio + vector clock)"
Cloud -> Cloud : "8. Detecta conflicto\n(mismo campo, diferentes valores)"
Cloud -> Cloud : "9. Resuelve con LWW\n(timestamp más reciente gana)"
Cloud -> Cloud : "10. Estado final:\n'Fractura de fémur' (VetB más reciente)"

Cloud -> DeviceA : "11. Sync de vuelta\n(envía estado resuelto)"
DeviceA -> DeviceA : "12. Aplica estado remoto\n(actualiza local)"
DeviceA -> VetA : "13. Notifica conflicto resuelto\n(muestra historial de cambios)"

Cloud -> DeviceB : "14. Sync de vuelta\n(confirma aplicación)"
DeviceB -> DeviceB : "15. Estado consistente"

note right of Cloud
  **Regla de resolución:**
  Timestamp más reciente gana
  (LWW-Register)
  
  **Alternativa:**
  Merge automático
  (Yjs Text para notas)
end note

@enduml
```

### 4.3. Vector Clocks para Causalidad

**Estructura de Vector Clock:**

```typescript
interface VectorClock {
  [deviceId: string]: number; // Counter por dispositivo
}

// Ejemplo:
const vectorClock = {
  "device-A": 5,  // 5 cambios desde device-A
  "device-B": 3,  // 3 cambios desde device-B
  "device-C": 7   // 7 cambios desde device-C
};
```

**Algoritmo de comparación:**

```typescript
function compareVectorClocks(vc1: VectorClock, vc2: VectorClock): 'before' | 'after' | 'concurrent' {
  let vc1Greater = false;
  let vc2Greater = false;
  
  const allDevices = new Set([...Object.keys(vc1), ...Object.keys(vc2)]);
  
  for (const device of allDevices) {
    const count1 = vc1[device] || 0;
    const count2 = vc2[device] || 0;
    
    if (count1 > count2) vc1Greater = true;
    if (count2 > count1) vc2Greater = true;
  }
  
  if (vc1Greater && !vc2Greater) return 'before';
  if (vc2Greater && !vc1Greater) return 'after';
  return 'concurrent'; // Conflicto real
}
```

---

## 5. Almacenamiento Local Seguro

### 5.1. Arquitectura de Seguridad Local

```plantuml
@startuml Local_Security_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura de Seguridad Local — HAYATE (疾風)

package "📱 Dispositivo Móvil" {
    rectangle "Application Layer\n(React Native / Flutter)" as App
    rectangle "SQLCipher Database\n(AES-256-GCM encrypted)" as DB
    rectangle "Secure Enclave / TEE\n(Hardware-backed keys)" as TEE
    rectangle "Keychain / Keystore\n(OS-level secure storage)" as Keychain
    rectangle "File System\n(Encrypted files)" as Files
}

package "🔐 Cryptographic Operations" {
    rectangle "Key Derivation\n(Argon2id + PBKDF2)" as KeyDerivation
    rectangle "Encryption/Decryption\n(AES-256-GCM)" as Encryption
    rectangle "Hashing\n(SHA-512)" as Hashing
    rectangle "Digital Signatures\n(Ed25519 + ML-DSA)" as Signatures
}

App --> DB : "Read/Write data"
DB --> KeyDerivation : "Derive encryption key"
KeyDerivation --> TEE : "Store master key"
TEE --> Keychain : "Backup key (optional)"
DB --> Encryption : "Encrypt/Decrypt pages"
Encryption --> TEE : "Use hardware key"
App --> Files : "Store large files"
Files --> Encryption : "Encrypt file content"
App --> Signatures : "Sign local data"
Signatures --> TEE : "Use signing key"

note right of TEE
  **Secure Enclave (iOS)**
  **TrustZone (Android)**
  
  - Claves nunca salen del hardware
  - Operaciones criptográficas aisladas
  - Resistente a jailbreak/root
end note

note right of DB
  **SQLCipher**
  
  - Transparent Encryption
  - AES-256-GCM
  - Key derivation: PBKDF2
  - Page-level encryption
end note

@enduml
```

### 5.2. Esquema de Cifrado

| Dato | Algoritmo de Cifrado | Clave | Almacenamiento de Clave |
|------|---------------------|-------|------------------------|
| **Base de datos local** | AES-256-GCM (SQLCipher) | Derivada de password + salt | Secure Enclave / TEE |
| **Archivos multimedia** | AES-256-GCM | Clave aleatoria por archivo | Keychain / Keystore |
| **Claves criptográficas** | No cifradas (ya son claves) | — | Secure Enclave / TEE |
| **Tokens de sesión** | AES-256-GCM | Clave de aplicación | Keychain / Keystore |
| **Modelos Edge AI** | No cifrados (integridad con hash) | — | File system + hash verification |
| **Backups locales** | AES-256-GCM | Clave derivada de password | External storage (encrypted) |

### 5.3. Gestión de Claves

**Jerarquía de claves:**

```
Master Key (Secure Enclave)
├── Database Key (derived with Argon2id)
│   └── SQLCipher encryption key
├── File Encryption Key (random, per file)
│   └── Encrypted with Master Key
├── Signing Key (Ed25519 + ML-DSA)
│   └── Stored in Secure Enclave
└── Session Token Key (AES-256)
    └── Encrypted with Master Key
```

**Rotación de claves:**

| Tipo de Clave | Frecuencia de Rotación | Método |
|---------------|----------------------|--------|
| **Database Key** | Anual o tras compromiso | Re-encrypt database |
| **File Encryption Keys** | Por archivo (inmutable) | No rotation (WORM) |
| **Signing Keys** | Cada 2 años | New key pair, revoke old |
| **Session Token Keys** | Cada sesión | New key per login |
| **Master Key** | Nunca (hardware-bound) | Device replacement if compromised |

---

## 6. Edge AI e Inferencia Offline

### 6.1. Arquitectura de Edge AI

```plantuml
@startuml Edge_AI_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura de Edge AI — HAYATE (疾風)

package "☁️ Cloud Training" {
    rectangle "Training Data\n(Anonymized from all devices)" as TrainingData
    rectangle "Model Training\n(TensorFlow / PyTorch)" as Training
    rectangle "Model Validation\n(Testing + Benchmarking)" as Validation
    rectangle "Model Registry\n(Versioned models)" as Registry
}

package "📲 Model Distribution" {
    rectangle "Model Compression\n(Quantization + Pruning)" as Compression
    rectangle "Model Signing\n(Digital signature)" as Signing
    rectangle "OTA Updates\n(Over-the-air delivery)" as OTA
}

package "📱 Device Inference" {
    rectangle "Model Storage\n(Encrypted + Verified)" as ModelStorage
    rectangle "Inference Engine\n(TFLite / ONNX Runtime)" as Inference
    rectangle "Pre-processing\n(Image normalization)" as Preprocessing
    rectangle "Post-processing\n(Confidence threshold)" as Postprocessing
    rectangle "Result Caching\n(Local results)" as Caching
}

TrainingData --> Training : "Train models"
Training --> Validation : "Validate accuracy"
Validation --> Registry : "Store validated model"
Registry --> Compression : "Compress for mobile"
Compression --> Signing : "Sign model"
Signing --> OTA : "Distribute to devices"
OTA --> ModelStorage : "Download + verify"
ModelStorage --> Inference : "Load model"
Inference --> Preprocessing : "Input data"
Preprocessing --> Inference : "Normalized input"
Inference --> Postprocessing : "Raw predictions"
Postprocessing --> Caching : "Final results"
Caching --> SyncQueue : "Queue for sync"

note right of Compression
  **Quantization:**
  FP32 → INT8 (75% smaller)
  
  **Pruning:**
  Remove 30% of weights
  
  **Result:**
  < 50MB per model
end note

note right of Inference
  **Latencia objetivo:**
  < 500ms por inferencia
  
  **Modelos soportados:**
  - Detección de lesiones
  - Clasificación de enfermedades
  - Análisis de comportamiento
end note

@enduml
```

### 6.2. Modelos Edge AI Implementados

| Modelo | Tipo | Tamaño (INT8) | Latencia | Precisión | Uso |
|--------|------|---------------|----------|-----------|-----|
| **Lesion Detection** | Computer Vision (YOLOv8) | 45 MB | 300ms | 92% mAP | Detección de heridas en campo |
| **Disease Classification** | Image Classification (MobileNetV3) | 28 MB | 200ms | 89% accuracy | Clasificación de enfermedades de piel |
| **Behavior Analysis** | Video Analysis (SlowFast) | 52 MB | 500ms | 85% accuracy | Detección de comportamiento anormal |
| **Body Condition Score** | Regression (EfficientNet) | 35 MB | 250ms | 0.82 R² | Evaluación de condición corporal |
| **Pain Assessment (HGS)** | Facial Analysis (ResNet50) | 42 MB | 280ms | 88% accuracy | Horse Grimace Scale automático |

### 6.3. Proceso de Inferencia Offline

```typescript
interface EdgeInferenceRequest {
  modelId: string;
  input: Uint8Array | string; // Imagen, texto, etc.
  confidenceThreshold: number; // Mínimo 0.7
  timeout: number; // Máximo 1000ms
}

interface EdgeInferenceResult {
  modelId: string;
  predictions: Array<{
    label: string;
    confidence: number;
    boundingBox?: { x, y, width, height }; // Para detección
  }>;
  inferenceTime: number; // ms
  modelVersion: string;
  timestamp: Date;
}

async function runEdgeInference(request: EdgeInferenceRequest): Promise<EdgeInferenceResult> {
  // 1. Verificar integridad del modelo
  const modelHash = await calculateSHA512(request.modelId);
  if (modelHash !== expectedHash) {
    throw new Error('Model integrity check failed');
  }
  
  // 2. Cargar modelo desde almacenamiento seguro
  const model = await loadModel(request.modelId);
  
  // 3. Pre-procesar input
  const preprocessed = await preprocessInput(request.input, model.inputShape);
  
  // 4. Ejecutar inferencia
  const startTime = Date.now();
  const predictions = await model.predict(preprocessed);
  const inferenceTime = Date.now() - startTime;
  
  // 5. Post-procesar resultados
  const filteredPredictions = predictions
    .filter(p => p.confidence >= request.confidenceThreshold)
    .sort((a, b) => b.confidence - a.confidence);
  
  // 6. Cachear resultado localmente
  await cacheResult(request.modelId, request.input, filteredPredictions);
  
  return {
    modelId: request.modelId,
    predictions: filteredPredictions,
    inferenceTime,
    modelVersion: model.version,
    timestamp: new Date()
  };
}
```

---

## 7. Modo Emergencia y Comunicación Alternativa

### 7.1. Jerarquía de Comunicación en Emergencia

```plantuml
@startuml Emergency_Communication_Hierarchy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Jerarquía de Comunicación en Emergencia — HAYATE (疾風)

rectangle "🛰️ Satellite Communication\n(Global coverage, high latency)" as Satellite {
  rectangle "Iridium / Inmarsat" as Sat1
  rectangle "Starlink (future)" as Sat2
}

rectangle "📡 LoRa WAN\n(Regional coverage, low bandwidth)" as LoRa {
  rectangle "LoRa Gateway 1" as LoRa1
  rectangle "LoRa Gateway 2" as LoRa2
  rectangle "Range: 15-20 km" as LoRaRange
}

rectangle "📶 BLE Mesh\n(Local coverage, very low bandwidth)" as BLE {
  rectangle "Device A" as BLE1
  rectangle "Device B" as BLE2
  rectangle "Device C" as BLE3
  rectangle "Range: 100m per hop" as BLERange
}

rectangle "📱 Cellular / WiFi\n(Normal operation)" as Cellular {
  rectangle "4G/5G" as Cell1
  rectangle "WiFi" as WiFi1
}

Satellite --> LoRa : "Fallback 1"
LoRa --> BLE : "Fallback 2"
BLE --> Cellular : "Normal operation"

note right of Satellite
  **Use case:**
  - Desastres naturales
  - Zonas extremadamente remotas
  - Coordinación nacional
  
  **Bandwidth:**
  - 2.4 kbps (Iridium)
  - 100+ Mbps (Starlink)
  
  **Latency:**
  - 500-700ms (Iridium)
  - 20-40ms (Starlink)
end note

note right of LoRa
  **Use case:**
  - Coordinación regional
  - Santuarios rurales
  - Rescates en montaña
  
  **Bandwidth:**
  - 0.3-50 kbps
  
  **Range:**
  - 15-20 km (rural)
  - 2-5 km (urban)
end note

note right of BLE
  **Use case:**
  - Comunicación local entre rescatistas
  - Coordinación de equipo en campo
  - Transferencia de datos crítica
  
  **Bandwidth:**
  - 1-2 Mbps (BLE 5.0)
  
  **Range:**
  - 100m per hop
  - Multi-hop mesh
end note

@enduml
```

### 7.2. Protocolos de Comunicación de Emergencia

| Protocolo | Alcance | Ancho de Banda | Latencia | Uso en HAYATE |
|-----------|---------|----------------|----------|---------------|
| **BLE Mesh** | 100m por hop | 1-2 Mbps | 10-50ms | Coordinación de equipo local |
| **LoRa WAN** | 15-20 km | 0.3-50 kbps | 1-10s | Reportes de campo a base |
| **Satellite (Iridium)** | Global | 2.4 kbps | 500-700ms | Emergencias críticas, SOS |
| **Satellite (Starlink)** | Global (parcial) | 100+ Mbps | 20-40ms | Futuro: video streaming en campo |
| **Cellular (4G/5G)** | Urbano/suburbano | 10-1000 Mbps | 10-50ms | Operación normal |
| **WiFi** | Local (edificio) | 100-1000 Mbps | 1-10ms | Operación normal en sede |

### 7.3. Mensajes de Emergencia Priorizados

**Estructura de mensaje de emergencia:**

```typescript
interface EmergencyMessage {
  priority: 'CRITICAL' | 'HIGH' | 'MEDIUM' | 'LOW';
  type: 'SOS' | 'RESCUE_REQUEST' | 'MEDICAL_ALERT' | 'COORDINATION' | 'STATUS_UPDATE';
  sender: {
    deviceId: string;
    location: { lat: number; lng: number; accuracy: number };
    timestamp: Date;
  };
  payload: {
    subject?: string; // Equino ID o descripción
    description: string; // Texto conciso
    attachments?: string[]; // Hashes de fotos/videos (no enviados por baja bandwidth)
    requestedAction?: string; // Qué se necesita
  };
  routing: {
    maxHops: number; // Para BLE mesh
    targetDevices?: string[]; // Para directed messages
    broadcast?: boolean; // Para broadcast a todos
  };
  signature: string; // Ed25519 signature para autenticidad
}
```

**Priorización de mensajes:**

| Prioridad | Tipo | Ejemplo | Acción |
|-----------|------|---------|--------|
| **CRITICAL** | SOS | "Rescatista herido, necesito evacuación" | Envío inmediato por todos los canales |
| **HIGH** | MEDICAL_ALERT | "Equino en paro cardíaco, necesito veterinario" | Envío por canal más rápido disponible |
| **MEDIUM** | RESCUE_REQUEST | "Necesito transporte para 3 equinos" | Envío cuando hay bandwidth |
| **LOW** | STATUS_UPDATE | "Operativo completado, 5 equinos rescatados" | Envío en batch cuando hay conectividad |

---

## 8. Optimización de Recursos

### 8.1. Estrategias de Optimización

| Recurso | Estrategia | Implementación | Ahorro Estimado |
|---------|------------|----------------|-----------------|
| **Batería** | Batch processing | Acumular cambios y sync cada 30 min | 40% menos consumo |
| **Batería** | Adaptive sampling | Reducir frecuencia de GPS cuando estático | 30% menos consumo |
| **Batería** | Edge AI optimization | Modelos INT8 quantized | 50% menos consumo vs. cloud |
| **Datos móviles** | Delta sync | Solo enviar cambios, no datos completos | 80% menos datos |
| **Datos móviles** | Compression | Protobuf + gzip | 60% menos datos |
| **Datos móviles** | WiFi-only sync | Sync grande solo en WiFi | 100% ahorro en datos móviles |
| **Almacenamiento** | TTL policies | Auto-delete de datos antiguos no críticos | 50% menos storage |
| **Almacenamiento** | Compression | Imágenes en WebP, videos en H.265 | 70% menos storage |
| **Almacenamiento** | Offload to cloud | Mover datos antiguos a cloud cuando hay WiFi | 80% menos storage local |

### 8.2. Monitoreo de Recursos

```typescript
interface DeviceResources {
  battery: {
    level: number; // 0-100%
    charging: boolean;
    estimatedTimeRemaining: number; // minutes
  };
  storage: {
    total: number; // bytes
    used: number; // bytes
    available: number; // bytes
    hayateUsage: number; // bytes usados por HAYATE
  };
  network: {
    type: '5G' | '4G' | '3G' | '2G' | 'WiFi' | 'Offline';
    signalStrength: number; // 0-100%
    uploadSpeed: number; // Mbps
    downloadSpeed: number; // Mbps
  };
  memory: {
    total: number; // bytes
    used: number; // bytes
    available: number; // bytes
  };
  cpu: {
    usage: number; // 0-100%
    temperature: number; // Celsius
  };
}

function optimizeForResourceConstraints(resources: DeviceResources): SyncStrategy {
  // Batería baja (< 20%)
  if (resources.battery.level < 20 && !resources.battery.charging) {
    return {
      syncInterval: 3600000, // 1 hora
      aiInference: false, // Desactivar Edge AI
      gpsSampling: 300000, // 5 minutos
      imageCompression: 'high' // Máxima compresión
    };
  }
  
  // Datos limitados (2G/3G)
  if (resources.network.type === '2G' || resources.network.type === '3G') {
    return {
      syncInterval: 1800000, // 30 minutos
      deltaSyncOnly: true, // Solo cambios
      imageCompression: 'high',
      videoUpload: false // No subir videos
    };
  }
  
  // Almacenamiento bajo (< 10% libre)
  if (resources.storage.available / resources.storage.total < 0.1) {
    return {
      cleanupOldData: true, // Borrar datos > 30 días
      offloadToCloud: true, // Subir a cloud si hay WiFi
      imageQuality: 'medium'
    };
  }
  
  // Operación normal
  return {
    syncInterval: 300000, // 5 minutos
    aiInference: true,
    gpsSampling: 60000, // 1 minuto
    imageCompression: 'medium'
  };
}
```

### 8.3. Políticas de Sincronización Adaptativa

| Condición | Frecuencia de Sync | Tamaño de Batch | Prioridad |
|-----------|-------------------|-----------------|-----------|
| **WiFi + Batería > 50%** | Cada 5 minutos | Ilimitado | Normal |
| **4G/5G + Batería > 50%** | Cada 15 minutos | < 10 MB | Normal |
| **4G/5G + Batería < 50%** | Cada 30 minutos | < 5 MB | Reducida |
| **3G + Batería > 50%** | Cada 30 minutos | < 2 MB | Reducida |
| **3G + Batería < 50%** | Cada 60 minutos | < 1 MB | Mínima |
| **2G/Edge** | Cada 2 horas | < 500 KB | Solo texto |
| **Offline** | N/A | N/A | Acumular local |
| **Batería < 20%** | Cada 2 horas | < 1 MB | Crítica (solo esencial) |

---

## 9. Seguridad en Dispositivos Edge

### 9.1. Threat Model de Dispositivos Edge

| Amenaza | Probabilidad | Impacto | Mitigación |
|---------|--------------|---------|------------|
| **Robo de dispositivo** | Media | Alto | Remote wipe + TEE + cifrado |
| **Jailbreak/Root** | Media | Alto | Detección + bloqueo de app |
| **Man-in-the-middle en sync** | Baja | Alto | mTLS + PQC signatures |
| **Extracción de datos forense** | Baja | Crítico | SQLCipher + TEE + crypto-shredding |
| **Model poisoning en Edge AI** | Baja | Alto | Model signing + integrity checks |
| **Ataque de sincronización** | Baja | Alto | Vector clocks + conflict resolution |
| **Exposición de datos en pantalla** | Media | Medio | Auto-lock + biometric auth |
| **Ataque de side-channel** | Baja | Alto | TEE + constant-time algorithms |

### 9.2. Controles de Seguridad

**Preventivos:**
- Cifrado de base de datos con SQLCipher (AES-256-GCM)
- Almacenamiento de claves en Secure Enclave / TEE
- Detección de jailbreak/root con bloqueo de app
- Biometric authentication (Face ID, Touch ID, fingerprint)
- Auto-lock después de 2 minutos de inactividad
- Certificate pinning para APIs
- Model signing para Edge AI

**Detectivos:**
- Monitoreo de integridad de la app (code signing)
- Detección de anomalías en patrones de acceso
- Logging de eventos de seguridad locales
- Alertas de intentos de extracción de datos

**Correctivos:**
- Remote wipe en caso de robo (vía MDM o API)
- Crypto-shredding (destrucción de claves)
- Revocación de certificados de dispositivo
- Blacklisting de dispositivos comprometidos

### 9.3. Procedimiento de Remote Wipe

```plantuml
@startuml Remote_Wipe_Procedure
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Procedimiento de Remote Wipe — HAYATE (疾風)

actor "Administrador\n(SHUGO IAM)" as Admin
participant "HAYATE Backend\n(KIDŌ Service)" as Backend
participant "Push Notification\n(FCM / APNS)" as Push
participant "Dispositivo\n(Mobile App)" as Device
participant "Secure Enclave\n(TEE)" as TEE

Admin -> Backend : "1. Solicitar remote wipe\n(device_id, reason)"
Backend -> Backend : "2. Verificar permisos\n(admin role + MFA)"
Backend -> Push : "3. Enviar push notification\n(wipe command)"
Push -> Device : "4. Notificación recibida\n(aunque app no esté activa)"
Device -> Device : "5. Validar comando\n(signature verification)"
Device -> TEE : "6. Destruir claves maestras\n(crypto-shredding)"
TEE -> TEE : "7. Claves eliminadas\n(irreversible)"
Device -> Device : "8. Borrar base de datos\n(SQLCipher drop)"
Device -> Device : "9. Borrar archivos locales\n(secure delete)"
Device -> Device : "10. Borrar caché y logs\n(complete cleanup)"
Device -> Backend : "11. Confirmar wipe\n(last message before death)"
Backend -> Admin : "12. Notificar completado\n(device wiped successfully)"

note right of TEE
  **Crypto-shredding:**
  Destrucción de claves
  hace los datos
  irrecuperables incluso
  si el storage físico
  es extraído
end note

note right of Device
  **Secure delete:**
  Overwrite múltiple
  de datos sensibles
  antes de eliminar
end note

@enduml
```

---

## 10. Estrategia de Sincronización Delta

### 10.1. Protocolo de Sincronización

```plantuml
@startuml Delta_Sync_Protocol
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Protocolo de Sincronización Delta — HAYATE (疾風)

participant "Dispositivo A\n(Offline por 2 horas)" as DeviceA
participant "API Gateway\n(Kong)" as APIGW
participant "Sync Service\n(KIDŌ Engine)" as SyncService
participant "Event Store\n(KIZUSHI)" as EventStore
participant "Dispositivo B\n(Online)" as DeviceB

DeviceA -> DeviceA : "1. Acumula cambios locales\n(45 operaciones en cola)"
DeviceA -> APIGW : "2. POST /sync/delta\n(vector_clock + changes)"
APIGW -> APIGW : "3. Rate limiting + auth\n(JWT validation)"
APIGW -> SyncService : "4. Forward sync request"
SyncService -> EventStore : "5. Query events since\nvector_clock[DeviceA]"
EventStore --> SyncService : "6. Return 120 events\n(server changes)"
SyncService -> SyncService : "7. Merge changes\n(CRDT resolution)"
SyncService --> DeviceA : "8. Response: 120 server events\n+ ack of 45 client events"
DeviceA -> DeviceA : "9. Apply server changes\n(update local DB)"
DeviceA -> DeviceA : "10. Update vector clock\n(DeviceA: 45, Server: 120)"

SyncService -> DeviceB : "11. Push notification\n(new changes available)"
DeviceB -> SyncService : "12. GET /sync/delta\n(vector_clock: DeviceB: 30)"
SyncService --> DeviceB : "13. Return 90 new events\n(120 - 30 = 90)"
DeviceB -> DeviceB : "14. Apply changes\n(update local DB)"

note right of SyncService
  **Delta Sync:**
  Solo se envían cambios
  desde el último vector clock
  conocido, no todos los datos
  
  **Compresión:**
  Protobuf + gzip
  ~60% reducción
end note

@enduml
```

### 10.2. Formato de Mensaje de Sync

**Request (Device → Server):**

```json
{
  "device_id": "device-A-uuid",
  "vector_clock": {
    "device-A": 45,
    "server": 120
  },
  "changes": [
    {
      "aggregate_id": "equino-123",
      "aggregate_type": "Equino",
      "operation": "UPDATE",
      "field": "estado_vital",
      "old_value": "Activo",
      "new_value": "En_Rescate",
      "timestamp": "2026-12-10T14:30:00Z",
      "signature": "Ed25519_signature_base64"
    }
  ],
  "compression": "protobuf+gzip",
  "client_version": "2.0.0"
}
```

**Response (Server → Device):**

```json
{
  "server_vector_clock": {
    "device-A": 45,
    "server": 240
  },
  "new_events": [
    {
      "event_id": "event-uuid",
      "aggregate_id": "equino-456",
      "event_type": "HistoriaClinicaActualizada",
      "payload": { ... },
      "timestamp": "2026-12-10T15:00:00Z",
      "signature": "ML-DSA_signature_base64"
    }
  ],
  "conflicts_resolved": [
    {
      "aggregate_id": "equino-789",
      "field": "peso",
      "resolution": "server_wins",
      "reason": "timestamp_more_recent"
    }
  ],
  "acknowledged_changes": 45,
  "compression": "protobuf+gzip"
}
```

### 10.3. Estrategia de Reintentos

```typescript
interface RetryStrategy {
  maxAttempts: number;
  initialDelay: number; // ms
  maxDelay: number; // ms
  backoffMultiplier: number;
  jitter: boolean;
  retryableErrors: string[];
}

const syncRetryStrategy: RetryStrategy = {
  maxAttempts: 5,
  initialDelay: 1000, // 1 segundo
  maxDelay: 60000, // 1 minuto
  backoffMultiplier: 2,
  jitter: true, // Evitar thundering herd
  retryableErrors: [
    'NETWORK_ERROR',
    'TIMEOUT',
    'SERVER_5XX',
    'RATE_LIMITED'
  ]
};

async function syncWithRetry(changes: Change[]): Promise<SyncResult> {
  let attempt = 0;
  let delay = syncRetryStrategy.initialDelay;
  
  while (attempt < syncRetryStrategy.maxAttempts) {
    try {
      const result = await performSync(changes);
      return result; // Éxito
    } catch (error) {
      attempt++;
      
      if (!syncRetryStrategy.retryableErrors.includes(error.code)) {
        throw error; // Error no retryable
      }
      
      if (attempt === syncRetryStrategy.maxAttempts) {
        // Mover a dead letter queue
        await moveToDLQ(changes, error);
        throw new Error('Sync failed after max attempts');
      }
      
      // Exponential backoff con jitter
      const jitter = syncRetryStrategy.jitter 
        ? Math.random() * delay * 0.2 
        : 0;
      
      await sleep(delay + jitter);
      delay = Math.min(delay * syncRetryStrategy.backoffMultiplier, syncRetryStrategy.maxDelay);
    }
  }
}
```

---

## 11. Monitoreo y Observabilidad Offline

### 11.1. Métricas de Dispositivo Edge

| Métrica | Descripción | Frecuencia de Reporte | Umbral de Alerta |
|---------|-------------|----------------------|------------------|
| **sync_queue_size** | Número de cambios pendientes de sync | Cada sync | > 1000 cambios |
| **sync_success_rate** | % de syncs exitosos | Cada sync | < 95% |
| **sync_latency_p95** | Latencia p95 de sync | Cada sync | > 5 segundos |
| **offline_duration** | Tiempo continuo offline | Cada reconnect | > 24 horas |
| **battery_level** | Nivel de batería | Cada 5 minutos | < 20% |
| **storage_used** | Almacenamiento usado por HAYATE | Cada hora | > 90% |
| **edge_ai_inferences** | Número de inferencias Edge AI | Cada inferencia | — |
| **edge_ai_latency_p95** | Latencia p95 de inferencia | Cada hora | > 1 segundo |
| **conflict_resolution_count** | Conflictos resueltos por CRDTs | Cada sync | > 10% de cambios |
| **data_integrity_hash** | Hash de integridad de DB local | Cada hora | Mismatch detectado |

### 11.2. Dashboard de Monitoreo Offline

**Métricas agregadas por flota de dispositivos:**

```typescript
interface OfflineFleetMetrics {
  total_devices: number;
  online_devices: number;
  offline_devices: number;
  devices_with_pending_sync: number;
  average_offline_duration: number; // horas
  total_pending_changes: number;
  sync_success_rate_24h: number; // porcentaje
  edge_ai_models_deployed: {
    [modelId: string]: {
      devices_with_model: number;
      average_inferences_per_day: number;
      average_latency: number; // ms
    };
  };
  storage_distribution: {
    '< 1GB': number;
    '1-5GB': number;
    '5-10GB': number;
    '> 10GB': number;
  };
  battery_distribution: {
    '> 80%': number;
    '50-80%': number;
    '20-50%': number;
    '< 20%': number;
  };
}
```

### 11.3. Alertas de Sistema Offline

| Alerta | Condición | Severidad | Acción Automática |
|--------|-----------|-----------|-------------------|
| **Dispositivo offline prolongado** | > 24 horas sin sync | P2 | Notificar a administrador |
| **Cola de sync creciendo** | > 1000 cambios pendientes | P2 | Forzar sync cuando online |
| **Alta tasa de conflictos** | > 10% de cambios con conflicto | P3 | Revisar estrategia de CRDT |
| **Batería crítica** | < 10% | P1 | Desactivar Edge AI, reducir sync |
| **Almacenamiento lleno** | > 95% usado | P1 | Cleanup automático de datos antiguos |
| **Integridad de DB comprometida** | Hash mismatch | P0 | Remote wipe + re-sync from cloud |
| **Edge AI model corrupted** | Signature verification failed | P1 | Download modelo fresco |
| **Sync fallido repetidamente** | 5 intentos fallidos | P2 | Mover a DLQ, notificar |

---

## 12. ADRs de Offline-First

### 12.1. ADR-OFFLINE-001: CRDTs para Resolución Automática de Conflictos

- **Estado**: Aceptado
- **Contexto**: Múltiples dispositivos pueden modificar los mismos datos offline; la resolución manual de conflictos no escala.
- **Decisión**: Implementar CRDTs (Yjs para texto, Automerge para objetos, LWW-Register para valores simples) para convergencia automática sin intervención humana.
- **Consecuencias**:
  - ✅ Resolución de conflictos sin intervención manual
  - ✅ Convergencia garantizada independientemente del orden de sync
  - ✅ Experiencia de usuario fluida
  - ⚠️ Overhead de metadata de CRDT (~20% más storage)
  - ⚠️ Complejidad de implementación de CRDTs personalizados
  - ⚠️ No todos los tipos de datos son CRDT-friendly

### 12.2. ADR-OFFLINE-002: SQLCipher para Cifrado de Base de Datos Local

- **Estado**: Aceptado
- **Contexto**: Los dispositivos pueden ser robados o comprometidos; los datos locales deben estar protegidos.
- **Decisión**: Usar SQLCipher (SQLite + AES-256-GCM) para cifrado transparente de la base de datos local, con claves almacenadas en Secure Enclave/TEE.
- **Consecuencias**:
  - ✅ Datos ilegibles si el dispositivo es robado
  - ✅ Cifrado transparente (sin cambios en queries)
  - ✅ Cumplimiento de GDPR para datos en reposo
  - ⚠️ Overhead de performance (~10-15% más lento que SQLite plano)
  - ⚠️ Dependencia de hardware TEE (no todos los dispositivos lo soportan)
  - ⚠️ Complejidad de backup y restore cifrado

### 12.3. ADR-OFFLINE-003: Edge AI con Modelos Quantized para Inferencia Offline

- **Estado**: Aceptado
- **Contexto**: Los rescatistas necesitan detección de lesiones y diagnósticos sin dependencia de cloud.
- **Decisión**: Implementar modelos de ML quantized (INT8) con TensorFlow Lite para inferencia offline con latencia < 500ms.
- **Consecuencias**:
  - ✅ Inferencia instantánea sin conectividad
  - ✅ Privacidad de datos (no se envían al cloud)
  - ✅ Reducción de costos de cloud inference
  - ⚠️ Modelos más grandes que cloud (aunque quantized)
  - ⚠️ Precisión ligeramente menor que modelos cloud (trade-off)
  - ⚠️ Requiere actualización periódica de modelos

### 12.4. ADR-OFFLINE-004: Sincronización Delta con Protobuf para Eficiencia

- **Estado**: Aceptado
- **Contexto**: La sincronización de datos completos es costosa en bandwidth y batería; se necesita eficiencia.
- **Decisión**: Implementar delta sync con Protobuf (serialización binaria) + gzip compression para minimizar tamaño de payloads.
- **Consecuencias**:
  - ✅ 60-80% reducción en tamaño de datos vs. JSON
  - ✅ Menor consumo de batería en transmisión
  - ✅ Sync más rápido en conexiones lentas
  - ⚠️ Complejidad de implementación de Protobuf schemas
  - ⚠️ Requiere code generation para cada plataforma
  - ⚠️ Debugging más difícil (binario vs. texto)

### 12.5. ADR-OFFLINE-005: Modo Emergencia con BLE Mesh para Comunicación Local

- **Estado**: Aceptado
- **Contexto**: En desastres naturales o zonas remotas, la infraestructura de comunicación puede estar caída; se necesita comunicación local.
- **Decisión**: Implementar BLE Mesh para comunicación peer-to-peer entre dispositivos en un radio de 100m por hop, con mensajes priorizados.
- **Consecuencias**:
  - ✅ Comunicación sin infraestructura central
  - ✅ Coordinación de equipo en campo
  - ✅ Resiliencia ante caídas de red
  - ⚠️ Alcance limitado (100m por hop)
  - ⚠️ Ancho de banda muy bajo (1-2 Mbps)
  - ⚠️ Requiere dispositivos con BLE 5.0+

### 12.6. ADR-OFFLINE-006: Vector Clocks para Tracking de Causalidad

- **Estado**: Aceptado
- **Contexto**: Para resolver conflictos correctamente, se necesita saber el orden causal de los cambios, no solo el timestamp.
- **Decisión**: Implementar vector clocks para tracking de causalidad de cambios en cada dispositivo.
- **Consecuencias**:
  - ✅ Resolución correcta de conflictos (no solo LWW)
  - ✅ Detección de cambios concurrentes
  - ✅ Consistencia eventual garantizada
  - ⚠️ Overhead de metadata (vector clock por cambio)
  - ⚠️ Complejidad de implementación
  - ⚠️ Crecimiento de vector clock con muchos dispositivos

### 12.7. ADR-OFFLINE-007: Remote Wipe con Crypto-Shredding para Dispositivos Comprometidos

- **Estado**: Aceptado
- **Contexto**: Si un dispositivo es robado o comprometido, los datos locales deben ser irrecuperables incluso si el atacante extrae el storage físico.
- **Decisión**: Implementar remote wipe que destruye las claves maestras en TEE (crypto-shredding), haciendo los datos cifrados irrecuperables.
- **Consecuencias**:
  - ✅ Protección de datos incluso si el dispositivo es comprometido
  - ✅ Cumplimiento de GDPR (derecho al olvido)
  - ✅ Disuasión de robo de dispositivos
  - ⚠️ Pérdida de datos locales no sincronizados
  - ⚠️ Requiere conectividad para recibir comando de wipe
  - ⚠️ Falsos positivos pueden borrar datos legítimos

---

## 13. Referencias Cruzadas

### 13.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **KIDŌ Engine Architecture** | `00_Global/B_Arquitectura/KIDO_Engine_Architecture.md` | Motor de offline-first |
| **Disaster Recovery Plan** | `00_Global/D_Operaciones/Disaster_Recovery_Plan.md` | Recuperación ante desastres |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Amenazas a dispositivos edge |
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD para Edge AI models |
| **Crisis Management Protocol** | `00_Global/D_Operaciones/Crisis_Management_Protocol.md` | Gestión de incidentes offline |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC para firmas |

### 13.2. Estándares y Tecnologías Externas

| Estándar/Tecnología | Organización | URL | Aplicación |
|---------------------|--------------|-----|------------|
| **CRDTs** | Research community | https://crdt.tech/ | Resolución de conflictos |
| **Yjs** | Yjs Team | https://github.com/yjs/yjs | CRDT para texto rico |
| **Automerge** | Automerge Team | https://automerge.org/ | CRDT para objetos |
| **SQLCipher** | Zetetic | https://www.zetetic.net/sqlcipher/ | Cifrado de base de datos |
| **TensorFlow Lite** | Google | https://www.tensorflow.org/lite | Edge AI inference |
| **ONNX Runtime** | Microsoft | https://onnxruntime.ai/ | Edge AI inference |
| **Protobuf** | Google | https://developers.google.com/protocol-buffers | Serialización eficiente |
| **BLE Mesh** | Bluetooth SIG | https://www.bluetooth.com/ | Comunicación local |
| **LoRa WAN** | LoRa Alliance | https://lora-alliance.org/ | Comunicación regional |
| **Secure Enclave** | Apple | https://developer.apple.com/ | Almacenamiento seguro de claves |
| **TrustZone** | ARM | https://www.arm.com/ | Almacenamiento seguro de claves |

### 13.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Local Database** | SQLCipher, Realm, WatermelonDB | Almacenamiento cifrado |
| **CRDT Library** | Yjs, Automerge, Conflict-free | Resolución de conflictos |
| **Edge AI** | TensorFlow Lite, ONNX Runtime, Core ML | Inferencia offline |
| **Serialization** | Protobuf, FlatBuffers | Compresión de datos |
| **Sync Framework** | RxDB, PouchDB, Custom | Sincronización bidireccional |
| **Device Management** | Microsoft Intune, VMware Workspace ONE | Remote wipe, MDM |
| **Monitoring** | Firebase Crashlytics, Sentry | Error tracking offline |
| **Analytics** | Firebase Analytics, Amplitude | User behavior offline |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de la estrategia offline-first con CRDTs, Edge AI, modo emergencia, seguridad en dispositivos, sync delta y optimización de recursos |

---

## 📎 Anexos

- **Anexo A:** Guía de implementación de CRDTs (`00_Global/D_Operaciones/CRDT_Implementation_Guide.md`)
- **Anexo B:** Modelos Edge AI disponibles (`00_Global/D_Operaciones/Edge_AI_Models.md`)
- **Anexo C:** Procedimiento de remote wipe (`00_Global/D_Operaciones/Remote_Wipe_Procedure.md`)
- **Anexo D:** Configuración de BLE Mesh (`00_Global/D_Operaciones/BLE_Mesh_Configuration.md`)
- **Anexo E:** Optimización de modelos TFLite (`00_Global/D_Operaciones/TFLite_Optimization.md`)
- **Anexo F:** SQLCipher setup guide (`00_Global/D_Operaciones/SQLCipher_Setup.md`)
- **Anexo G:** Protocolo de sync delta (`00_Global/D_Operaciones/Delta_Sync_Protocol.md`)
- **Anexo H:** Yjs Documentation (`https://docs.yjs.dev/`)
- **Anexo I:** TensorFlow Lite Guide (`https://www.tensorflow.org/lite/guide`)

---

<div align="center">
<i>稼働 — "Operación / Funcionamiento" — La resiliencia offline como pilar de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚠️ Este documento contiene información sensible de arquitectura offline. Acceso restringido.</i>
</div>