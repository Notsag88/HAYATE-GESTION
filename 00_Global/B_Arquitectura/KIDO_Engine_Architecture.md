# KIDŌ Engine Architecture — Motor de Offline-First y Resiliencia

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** KIDŌ (稼働) — Operación / Funcionamiento  
> **EPIC:** 15_EPIC_Movilidad_Offline_First_y_Resiliencia  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, ingenieros de movilidad, CISO, auditores de resiliencia y de seguridad de dispositivos  

---

## 📋 Tabla de Contenidos

- [1. Propósito del Motor](#1-propósito-del-motor)
- [2. Fronteras y Solapamientos Resueltos](#2-fronteras-y-solapamientos-resueltos)
- [3. Modelo de Dominio](#3-modelo-de-dominio)
- [4. APIs y Eventos Públicos](#4-apis-y-eventos-públicos)
- [5. Máquina de Estados](#5-máquina-de-estados)
- [6. Integración con SHUGO IAM](#6-integración-con-shugo-iam)
- [7. Consideraciones de Escalabilidad](#7-consideraciones-de-escalabilidad)
- [8. ADRs del Motor](#8-adrs-del-motor)
- [9. Referencias Cruzadas](#9-referencias-cruzadas)

---

## 1. Propósito del Motor

### 1.1. ¿Qué es el Motor KIDŌ?

**KIDŌ (稼働)** es el motor de **Movilidad, Offline-First y Resiliencia** de HAYATE. Es el **guardián de la operación en campo** que garantiza que los rescatistas, veterinarios y staff puedan trabajar sin conectividad en zonas rurales, montañas o durante emergencias, y que el sistema sobreviva a caídas de infraestructura, desastres naturales o ataques. KIDŌ incorpora tecnologías de vanguardia como **CRDTs (Conflict-free Replicated Data Types) para sincronización sin conflictos**, **SQLCipher con AES-256-GCM para almacenamiento local cifrado**, **Edge AI con TensorFlow Lite para inferencia offline**, **Trusted Execution Environments (TEE) para protección de datos sensibles en dispositivo**, **Chaos Engineering para pruebas de resiliencia**, **Multi-region failover con conmutación automática**, **Delta Sync con vector clocks**, **Differential Privacy para datos agregados**, **Quantum-Safe Encryption para datos en reposo de larga duración**, **Secure Enclave para claves criptográficas** y **Migración de esquema con versionado**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Almacenamiento Local Encriptado** | Base de datos local cifrada con SQLCipher + AES-256-GCM | 🔴 Crítica | SQLCipher, Secure Enclave, TEE |
| **Sincronización Delta Bidireccional** | Envío solo de cambios (no datos completos) con compresión | 🔴 Crítica | Delta Sync, Protobuf, Vector Clocks |
| **Resolución de Conflictos con CRDTs** | Fusión automática de datos sin intervención manual | 🔴 Crítica | Yjs, Automerge, LWW-Register |
| **Cola de Sincronización con Reintentos** | Backoff exponencial + Dead Letter Queue | 🔴 Crítica | Exponential backoff, DLQ |
| **Estado de Conectividad con Feedback Visual** | Indicadores claros de sincronización al usuario | 🔴 Crítica | Real-time UI, WebSocket |
| **Captura de Multimedia Offline** | Fotos/videos en cola con compresión inteligente | 🔴 Crítica | Image compression, background upload |
| **Optimización de Recursos (Batería, GPS, Datos)** | Consumo mínimo en campo sin sacrificar operación | 🔴 Crítica | Batch processing, adaptive sampling |
| **Backups Automatizados con Verificación** | Backups locales cifrados + verificación de integridad | 🔴 Crítica | SHA-512, LTV, WORM |
| **Failover Multi-Región** | Conmutación automática ante caída de región | 🔴 Crítica | Active-passive, health checks |
| **Simulacros de Recuperación (DR Drills)** | Pruebas periódicas de recuperación ante desastres | 🔴 Crítica | Chaos Engineering, GameDays |
| **Modo Emergencia con Broadcast** | Comunicación masiva a clientes sin conectividad central | 🔴 Crítica | BLE mesh, LoRa, satellite fallback |
| **Migración de Esquema Local** | Versionado de base de datos local sin pérdida de datos | 🔴 Crítica | Schema versioning, migrations |
| **Edge AI para Inferencia Offline** | Modelos ML en dispositivo para detección de lesiones | 🔴 Crítica | TensorFlow Lite, ONNX Runtime |
| **Quantum-Safe Encryption para Datos en Reposo** | Cifrado resistente a computación cuántica | 🟡 Fase 3 | ML-KEM, ML-DSA, hybrid encryption |

### 1.3. Principios de Diseño

1. **Offline-First no es Opcional**: El sistema debe funcionar al 100% sin conectividad; la sincronización es un bonus, no un requisito.
2. **Cero Pérdida de Datos**: Ningún dato capturado en campo puede perderse, incluso si el dispositivo se pierde o daña.
3. **Resolución de Conflictos Automática**: CRDTs permiten fusión sin intervención humana; los conflictos se resuelven por diseño, no por excepción.
4. **Seguridad en Dispositivo**: Los datos sensibles se almacenan cifrados en TEE/Secure Enclave; las claves nunca tocan el sistema operativo.
5. **Resiliencia por Diseño**: El sistema debe sobrevivir a caídas de región, desastres naturales y ataques; no solo recuperarse.
6. **Chaos Engineering Continuo**: Se inyectan fallos controlados en producción para probar resiliencia antes de que ocurran.
7. **Optimización de Recursos**: La batería y el ancho de banda en campo son limitados; cada operación debe justificar su costo.
8. **Validez Legal 20+ años**: Los datos capturados en campo deben mantener integridad criptográfica a largo plazo (LTV + PQC).

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor KIDŌ

**KIDŌ es dueño de:**
- Almacenamiento local cifrado en dispositivos móviles (SQLCipher + TEE)
- Sincronización delta bidireccional con vector clocks
- Resolución de conflictos con CRDTs (Yjs, Automerge)
- Cola de sincronización con reintentos y backoff exponencial
- Estado de conectividad y feedback visual al usuario
- Captura y cola de multimedia en modo offline
- Optimización de consumo de batería, GPS y datos móviles
- Backups automatizados locales con verificación de integridad
- Failover multi-región y conmutación automática ante errores
- Simulacros de recuperación ante desastres (DR drills)
- Modo emergencia con broadcast a clientes (BLE mesh, LoRa)
- Migración de esquema de base de datos local
- Edge AI para inferencia offline en dispositivo
- Quantum-Safe Encryption para datos en reposo (Fase 3)

**KIDŌ NO es dueño de:**
- Lógica de negocio de los motores de dominio (cada motor define su dominio)
- Identidad técnica del usuario (→ SHUGO IAM)
- Generación de eventos de dominio (→ cada motor, KIDŌ solo los sincroniza)
- Sellado criptográfico de eventos (→ KIZUSHI, KIDŌ solo transporta)
- Gestión de consentimientos legales (→ HITO)
- Configuración de pasarelas de pago (→ TSUNAGU)
- Datos de sensores IoT en tiempo real (→ TSUNAGU ingesta, KIDŌ almacena offline)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **CRDTs vs. Event Sourcing** | KIZUSHI (KIZ-01) | **KIZUSHI es dueño** del Event Store central con hash encadenado; **KIDŌ usa CRDTs** para sincronización local sin conflictos. Al reconectar, los CRDTs generan eventos que KIZUSHI sella. Contrato: `CRDTMerged` → `EventoSellado`. |
| **Edge AI vs. AI Platform** | AI Platform | **AI Platform entrena** modelos en cloud con Federated Learning; **KIDŌ ejecuta** modelos en dispositivo (TensorFlow Lite) para inferencia offline. Contrato: `ModeloActualizado` → `ModeloDescargado`. |
| **Backups locales vs. WORM Storage** | KIZUSHI (KIZ-04) | **KIDŌ gestiona** backups locales cifrados en dispositivo; **KIZUSHI gestiona** WORM Storage central. Los backups locales son efímeros (30 días), los de KIZUSHI son permanentes. |
| **Failover vs. Observabilidad** | TSUNAGU (TSU-17) | **TSUNAGU monitorea** salud de integraciones con circuit breakers; **KIDŌ ejecuta** failover multi-región y conmutación automática ante caída. |
| **Modo Emergencia vs. Notificaciones** | NOTIFY | **KIDŌ detecta** caída de conectividad central y activa modo emergencia; **NOTIFY gestiona** el envío de alertas cuando hay conectividad. En modo emergencia, KIDŌ usa BLE mesh/LoRa como fallback. |
| **Migración de esquema vs. Modelo de dominio** | Todos los motores | **Cada motor define** su modelo de dominio; **KIDŌ ejecuta** migraciones de esquema local cuando el modelo central cambia, preservando datos offline. |
| **Quantum-Safe Encryption vs. PQC** | KIZUSHI (KIZ-02) | **KIZUSHI usa** firmas híbridas PQC para sellado de eventos; **KIDŌ usa** cifrado híbrido (AES-256-GCM + ML-KEM) para datos en reposo en dispositivo. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml KIDO_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor KIDŌ — HAYATE (疾風) v2.0

package "Motor KIDŌ (Límites del Motor)" {
    rectangle "Almacenamiento Local\n(SQLCipher + TEE + Secure Enclave)" as Storage
    rectangle "Sincronización Delta\n(Vector Clocks + Protobuf)" as DeltaSync
    rectangle "CRDTs\n(Yjs + Automerge + LWW)" as CRDTs
    rectangle "Cola de Sincronización\n(Backoff + DLQ)" as Cola
    rectangle "Estado Conectividad\n(Real-time UI feedback)" as Conectividad
    rectangle "Captura Multimedia\nOffline (compresión)" as Multimedia
    rectangle "Optimización Recursos\n(Batería + GPS + Datos)" as Recursos
    rectangle "Backups Locales\n(SHA-512 + verificación)" as Backups
    rectangle "Failover Multi-Región\n(Health checks + conmutación)" as Failover
    rectangle "DR Drills\n(Chaos Engineering)" as DR
    rectangle "Modo Emergencia\n(BLE mesh + LoRa + satellite)" as Emergencia
    rectangle "Migración Esquema\n(versionado + sin pérdida)" as Migracion
    rectangle "Edge AI\n(TensorFlow Lite + ONNX)" as EdgeAI
    rectangle "Quantum-Safe Encryption\n(ML-KEM + ML-DSA)" as QSE
}

package "Motores Externos (Fuera de KIDŌ)" {
    rectangle "KIZUSHI\n(Event Store + WORM)" as KIZUSHI
    rectangle "AI Platform\n(Training + Federated Learning)" as AI
    rectangle "TSUNAGU\n(Integraciones + Observabilidad)" as TSUNAGU
    rectangle "NOTIFY\n(Notificaciones)" as NOTIFY
    rectangle "HITO\n(Identidad + Consentimientos)" as HITO
    rectangle "SHUGO IAM\n(Auth + PQC)" as SHUGO
    rectangle "Todos los Motores\n(UMA, VITA, RESCUE, etc.)" as Motores
}

' Relaciones
KIDŌ --> KIZUSHI : "Envía eventos\nsincronizados para sellado"
KIZUSHI --> KIDŌ : "Confirma sellado\n(hash + firma PQC)"
AI --> KIDŌ : "Envía modelos\nactualizados para Edge AI"
KIDŌ --> AI : "Reporta métricas\nde inferencia offline"
TSUNAGU --> KIDŌ : "Notifica caída\nde integraciones (trigger failover)"
KIDŌ --> TSUNAGU : "Confirma failover\nejecutado"
NOTIFY --> KIDŌ : "Solicita broadcast\nen modo emergencia"
KIDŌ --> NOTIFY : "Confirma entrega\nBLE/LoRa/satellite"
HITO --> KIDŌ : "Proporciona identidad\npara cifrado local"
SHUGO --> KIDŌ : "Proporciona claves\nTEE/Secure Enclave"
Motores --> KIDŌ : "Definen modelos\nde dominio para migración"
KIDŌ --> Motores : "Aplican migraciones\nlocal sin pérdida"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml KIDO_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor KIDŌ (Offline-First y Resiliencia) v2.0

entity "Dispositivo" as Dispositivo {
    * id: UUID
    --
    serial_number: string
    modelo: string
    sistema_operativo: string
    usuario_id: UUID
    tenant_id: UUID
    estado: enum(Activo, Perdido, Robado, Retirado)
    ultima_sincronizacion: datetime
    version_esquema: integer
    almacenamiento_usado_mb: integer
    almacenamiento_total_mb: integer
    fecha_registro: datetime
}

entity "ColaSincronizacion" as Cola {
    * id: UUID
    --
    dispositivo_id: UUID
    evento_id: UUID
    tipo_evento: string
    payload: JSONB (cifrado AES-256-GCM)
    timestamp_original: datetime
    timestamp_intento: datetime
    intentos: integer
    max_intentos: integer
    proximo_intento: datetime
    estado: enum(Pendiente, Procesando, Exitoso, Fallido, EnDLQ)
    vector_clock: JSONB
    crdt_state: JSONB
}

entity "CRDTDocument" as CRDT {
    * id: UUID
    --
    aggregate_id: UUID
    aggregate_type: string
    tipo_crdt: enum(LWW_Register, OR_Set, PN_Count, Yjs, Automerge)
    contenido: JSONB (estado CRDT)
    vector_clock: JSONB
    version: integer
    dispositivo_id: UUID
    fecha_creacion: datetime
    fecha_actualizacion: datetime
}

entity "EstadoConectividad" as Conectividad {
    * id: UUID
    --
    dispositivo_id: UUID
    tipo: enum(WiFi, 4G, 5G, Offline, BLE_Mesh, LoRa, Satellite)
    intensidad: integer (0-100)
    latencia_ms: integer
    ancho_banda_kbps: integer
    timestamp: datetime
    modo_emergencia: boolean
}

entity "BackupLocal" as Backup {
    * id: UUID
    --
    dispositivo_id: UUID
    tipo: enum(Completo, Incremental)
    fecha: datetime
    tamano_mb: integer
    hash_sha512: string
    firma_pqc: JSONB (Ed25519 + ML-DSA)
    cifrado: boolean (AES-256-GCM)
    retention_dias: integer
    verificado: boolean
    fecha_verificacion: datetime
}

entity "MigracionEsquema" as Migracion {
    * id: UUID
    --
    dispositivo_id: UUID
    version_anterior: integer
    version_nueva: integer
    script_migration: text
    fecha_ejecucion: datetime
    estado: enum(Pendiente, EnCurso, Exitosa, Fallida, Rollback)
    datos_preservados: boolean
    duracion_ms: integer
}

entity "EdgeAIModel" as Modelo {
    * id: UUID
    --
    nombre: string
    tipo: enum(ComputerVision, NLP, Predictivo)
    version: string
    framework: enum(TFLite, ONNX, CoreML)
    tamano_mb: integer
    dispositivo_id: UUID
    fecha_descarga: datetime
    precision: float
    latencia_inferencia_ms: integer
    estado: enum(Activo, Obsoleto, Error)
}

entity "FailoverEvent" as Failover {
    * id: UUID
    --
    dispositivo_id: UUID
    tipo: enum(CaidaRegion, CaidaIntegracion, CaidaDispositivo)
    fecha_deteccion: datetime
    fecha_conmutacion: datetime
    region_anterior: string
    region_nueva: string
    duracion_ms: integer
    datos_perdidos: boolean
    resuelto: boolean
}

entity "DRDrill" as Drill {
    * id: UUID
    --
    tipo: enum(Failover, Recovery, BackupRestore, Chaos)
    fecha_programada: datetime
    fecha_ejecucion: datetime
    responsable: UUID
    resultado: enum(Exitoso, Fallido, Parcial)
    rto_realizado_min: integer
    rpo_realizado_min: integer
    observaciones: text
    lecciones_aprendidas: text
}

entity "ModoEmergencia" as Emergencia {
    * id: UUID
    --
    dispositivo_id: UUID
    tipo: enum(BLE_Mesh, LoRa, Satellite)
    fecha_activacion: datetime
    fecha_desactivacion: datetime
    mensajes_enviados: integer
    dispositivos_alcanzados: integer
    estado: enum(Activo, Inactivo, Degradado)
}

' Relaciones
Dispositivo ||--o{ Cola : "mantiene"
Dispositivo ||--o{ CRDT : "contiene"
Dispositivo ||--o| Conectividad : "reporta"
Dispositivo ||--o{ Backup : "genera"
Dispositivo ||--o{ Migracion : "ejecuta"
Dispositivo ||--o{ Modelo : "instala"
Dispositivo ||--o{ Failover : "registra"
Dispositivo ||--o{ Emergencia : "activa"
DRDrill ||--o| Failover : "prueba"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **VectorClock** | nodos (map<string, integer>), timestamp (RFC 3339) | Cada nodo tiene counter monotónico |
| **CRDTState** | tipo (enum), contenido (JSONB), version (integer), causality (JSONB) | Estado convergente tras merge |
| **BackoffPolicy** | base_delay_ms (integer), multiplier (float), max_delay_ms (integer), jitter (boolean) | max_delay > base_delay, multiplier > 1.0 |
| **DeltaSyncPayload** | changes (array), version_anterior (integer), version_nueva (integer), compression (enum) | Solo cambios desde última sync |
| **BatteryOptimization** | modo (enum: Normal, Ahorro, Crítico), sampling_rate (integer), background_sync (boolean) | Modo Crítico reduce sampling 90% |
| **BackupIntegrity** | hash_sha512 (string), firma_pqc (JSONB), verificado (boolean), fecha_verificacion (datetime) | Hash coincide con contenido |
| **FailoverDecision** | trigger (enum), region_destino (string), tiempo_conmutacion_ms (integer), datos_perdidos (boolean) | Conmutación < 5min, datos_perdidos = false |
| **EdgeAIInference** | modelo_id (UUID), input_hash (SHA-512), resultado (JSONB), latencia_ms (integer), confianza (float) | Confianza > 0.7 para acción automática |
| **DRDrillResult** | rto_realizado (min), rpo_realizado (min), exito (boolean), lecciones (array) | RTO/RPO dentro de SLA |

### 3.3. Agregados

**Aggregate Root: Dispositivo**
- Controla todo el estado local del dispositivo: cola de sincronización, CRDTs, backups, migraciones.
- Valida que los datos almacenados estén cifrados (SQLCipher + TEE).
- Emite eventos de dominio firmados con PQC al sincronizar.
- Coordina con KIZUSHI para el sellado de eventos sincronizados.
- Garantiza que las migraciones de esquema no pierdan datos.

**Invariantes del Aggregate:**
1. Todo dato almacenado localmente debe estar cifrado con AES-256-GCM en SQLCipher.
2. Las claves de cifrado deben residir en TEE/Secure Enclave, nunca en el sistema operativo.
3. Los CRDTs deben converger al mismo estado tras merge, independientemente del orden.
4. La cola de sincronización debe aplicar backoff exponencial con jitter tras fallos.
5. Los backups deben verificar integridad con SHA-512 antes de considerarse válidos.
6. Las migraciones de esquema deben ser reversibles (rollback disponible).
7. En modo emergencia, el dispositivo debe poder comunicar vía BLE mesh/LoRa sin conectividad central.
8. Edge AI debe funcionar offline con modelos < 50MB y latencia < 500ms.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública (y Local)

```yaml
openapi: 3.0.3
info:
  title: KIDŌ Engine API
  description: Motor de Offline-First y Resiliencia con CRDTs, Edge AI y Chaos Engineering
  version: 2.0.0

paths:
  /api/v2/dispositivos:
    post:
      summary: Registrar nuevo dispositivo con almacenamiento cifrado
      operationId: registrarDispositivo
      tags: [Dispositivo]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarDispositivoDTO'
      responses:
        '201':
          description: Dispositivo registrado con TEE inicializado

  /api/v2/sincronizacion/delta:
    post:
      summary: Sincronizar cambios delta con vector clocks
      operationId: sincronizarDelta
      tags: [Sincronizacion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SincronizarDeltaDTO'
      responses:
        '200':
          description: Sincronización completada con conflictos resueltos por CRDT

  /api/v2/crdt/{aggregate_id}:
    get:
      summary: Consultar estado CRDT de un agregado
      operationId: consultarCRDT
      tags: [CRDT]
      parameters:
        - name: aggregate_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Estado CRDT con vector clock

  /api/v2/backups:
    post:
      summary: Generar backup local cifrado con verificación de integridad
      operationId: generarBackup
      tags: [Backups]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GenerarBackupDTO'
      responses:
        '201':
          description: Backup generado con hash SHA-512 y firma PQC

  /api/v2/failover/evaluar:
    post:
      summary: Evaluar necesidad de failover multi-región
      operationId: evaluarFailover
      tags: [Failover]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EvaluarFailoverDTO'
      responses:
        '200':
          description: Decisión de failover con región destino

  /api/v2/dr-drills:
    post:
      summary: Ejecutar simulacro de recuperación ante desastres
      operationId: ejecutarDRDrill
      tags: [DR]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EjecutarDRDrillDTO'
      responses:
        '201':
          description: DR Drill ejecutado con RTO/RPO medidos

  /api/v2/edge-ai/models/{id}/infer:
    post:
      summary: Ejecutar inferencia Edge AI offline
      operationId: inferirEdgeAI
      tags: [EdgeAI]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/InferirDTO'
      responses:
        '200':
          description: Inferencia completada offline con resultado y confianza

  /api/v2/modo-emergencia/activar:
    post:
      summary: Activar modo emergencia con broadcast BLE/LoRa
      operationId: activarEmergencia
      tags: [Emergencia]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ActivarEmergenciaDTO'
      responses:
        '201':
          description: Modo emergencia activado con canal seleccionado

components:
  schemas:
    RegistrarDispositivoDTO:
      type: object
      required: [serial_number, modelo, sistema_operativo, usuario_id, tenant_id]
      properties:
        serial_number:
          type: string
        modelo:
          type: string
        sistema_operativo:
          type: string
        usuario_id:
          type: string
          format: uuid
        tenant_id:
          type: string
          format: uuid
        tipo_tee:
          type: string
          enum: [SecureEnclave, TrustZone, NitroEnclave]

    SincronizarDeltaDTO:
      type: object
      required: [dispositivo_id, cambios, vector_clock_local]
      properties:
        dispositivo_id:
          type: string
          format: uuid
        cambios:
          type: array
          items:
            type: object
            properties:
              aggregate_id:
                type: string
                format: uuid
              aggregate_type:
                type: string
              operacion:
                type: string
                enum: [Create, Update, Delete]
              payload:
                type: object
              timestamp:
                type: string
                format: date-time
        vector_clock_local:
          type: object
        crdt_states:
          type: array
          items:
            type: object

    GenerarBackupDTO:
      type: object
      required: [dispositivo_id, tipo]
      properties:
        dispositivo_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Completo, Incremental]
        incluir_multimedia:
          type: boolean
        cifrado:
          type: boolean
          default: true

    EvaluarFailoverDTO:
      type: object
      required: [dispositivo_id, region_actual, metricas_salud]
      properties:
        dispositivo_id:
          type: string
          format: uuid
        region_actual:
          type: string
        metricas_salud:
          type: object
          properties:
            latencia_ms:
              type: integer
            error_rate:
              type: number
            disponibilidad:
              type: number
        trigger:
          type: string
          enum: [CaidaRegion, CaidaIntegracion, Degradacion]

    EjecutarDRDrillDTO:
      type: object
      required: [tipo, responsable_id]
      properties:
        tipo:
          type: string
          enum: [Failover, Recovery, BackupRestore, Chaos]
        responsable_id:
          type: string
          format: uuid
        escenario:
          type: object
          properties:
            region_afectada:
              type: string
            duracion_esperada_min:
              type: integer
            datos_a_recuperar:
              type: array
              items:
                type: string

    InferirDTO:
      type: object
      required: [input, tipo_inferencia]
      properties:
        input:
          type: object
          description: "Imagen, texto o datos según tipo"
        tipo_inferencia:
          type: string
          enum: [DeteccionLesiones, Desnutricion, Comportamiento]
        confianza_minima:
          type: number
          default: 0.7

    ActivarEmergenciaDTO:
      type: object
      required: [dispositivo_id, tipo_canal, mensaje]
      properties:
        dispositivo_id:
          type: string
          format: uuid
        tipo_canal:
          type: string
          enum: [BLE_Mesh, LoRa, Satellite]
        mensaje:
          type: string
        radio_km:
          type: integer
        dispositivos_destino:
          type: array
          items:
            type: string
            format: uuid
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **DispositivoRegistrado** | `{dispositivo_id, usuario_id, tipo_tee, version_esquema}` | Nuevo dispositivo registrado | KIZUSHI, HITO (vincula identidad) | SHA-512 + ML-DSA |
| **CRDTMerged** | `{crdt_id, aggregate_id, vector_clock, cambios_aplicados}` | Fusión de CRDTs completada | KIZUSHI (sellado), todos los motores | SHA-512 + ML-DSA |
| **ConflictosResueltos** | `{dispositivo_id, conflictos_count, estrategia_usada}` | Conflictos resueltos por CRDT | KIZUSHI, AI Platform (entrenamiento) | SHA-512 + ML-DSA |
| **SincronizacionDeltaCompletada** | `{dispositivo_id, cambios_sincronizados, duracion_ms}` | Delta sync exitoso | KIZUSHI, TSUNAGU (observabilidad) | SHA-512 + ML-DSA |
| **ColaSincronizacionCreciendo** | `{dispositivo_id, cola_size, edad_maxima_ms}` | Cola supera umbral (riesgo) | NOTIFY (alerta al usuario) | SHA-512 + ML-DSA |
| **ModoOfflineActivado** | `{dispositivo_id, tipo_conectividad, fecha_activacion}` | Pérdida de conectividad | NOTIFY, todos los motores | SHA-512 + ML-DSA |
| **ModoOfflineDesactivado** | `{dispositivo_id, duracion_offline_min, datos_capturados}` | Conectividad recuperada | KIZUSHI (sincronización) | SHA-512 + ML-DSA |
| **BackupGenerado** | `{backup_id, dispositivo_id, hash_sha512, tamano_mb}` | Backup local completado | KIZUSHI, NOTIFY (confirmación) | SHA-512 + ML-DSA + LTV |
| **FailoverEjecutado** | `{failover_id, dispositivo_id, region_anterior, region_nueva, duracion_ms}` | Conmutación multi-región | TSUNAGU, NOTIFY (alerta) | SHA-512 + ML-DSA |
| **DRDrillCompletado** | `{drill_id, tipo, rto_realizado, rpo_realizado, exito}` | Simulacro de recuperación | KIZUSHI, NOTIFY (reporte) | SHA-512 + ML-DSA |
| **EdgeAIInferenciaRealizada** | `{modelo_id, dispositivo_id, resultado, confianza, latencia_ms}` | Inferencia offline completada | RESCUE, VITA (uso del resultado) | SHA-512 + ML-DSA |
| **ModoEmergenciaActivado** | `{emergencia_id, dispositivo_id, tipo_canal, dispositivos_alcanzados}` | Broadcast de emergencia | NOTIFY, todos los dispositivos | SHA-512 + ML-DSA |
| **MigracionEsquemaEjecutada** | `{migracion_id, dispositivo_id, version_anterior, version_nueva, datos_preservados}` | Migración de esquema local | KIZUSHI, todos los motores | SHA-512 + ML-DSA |
| **QuantumSafeMigrationCompletada** | `{dispositivo_id, algoritmo_anterior, algoritmo_nuevo}` | Migración a cifrado PQC | KIZUSHI, SHUGO | SHA-512 + ML-DSA + LTV |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml KIDO_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor KIDŌ v2.0

actor Rescatista
participant "KIDŌ Service\n(Dispositivo)" as KIDO
participant "CRDT Engine\n(Yjs/Automerge)" as CRDT
participant "SQLCipher\n(AES-256-GCM)" as DB
participant "Edge AI\n(TensorFlow Lite)" as EdgeAI
participant "Crypto Module\n(PQC + LTV)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY

Rescatista -> KIDO : 1. Captura datos en campo\n(sin conectividad)
KIDO -> DB : 2. Almacena cifrado\n(SQLCipher + TEE)
DB --> KIDO : 3. Datos protegidos
KIDO -> CRDT : 4. Actualiza estado CRDT\n(con vector clock)
CRDT --> KIDO : 5. CRDT state actualizado
KIDO -> EdgeAI : 6. Ejecuta inferencia\n(detección de lesiones)
EdgeAI --> KIDO : 7. Resultado offline\n(confianza: 0.89)
KIDO --> Rescatista : 8. Feedback inmediato\n(sin esperar cloud)

note right of KIDO
  El dispositivo funciona al 100%\noffline. Los datos se acumulan\nen la cola de sincronización.
end note

Rescatista -> KIDO : 9. Conectividad recuperada
KIDO -> KIDO : 10. Evalúa cola\n(142 eventos pendientes)
KIDO -> CRDT : 11. Merge con estado\ncentral (CRDT resolve)
CRDT --> KIDO : 12. Conflictos resueltos\n(0 intervención manual)
KIDO -> Crypto : 13. Firma eventos\n(Ed25519 + ML-DSA)
Crypto --> KIDO : 14. Firmas híbridas PQC
KIDO -> KIZUSHI : 15. Envía eventos\npara sellado
KIZUSHI -> KIZUSHI : 16. Sella con hash\n(SHA-512 + WORM + LTV)
KIZUSHI --> KIDO : 17. Confirmación\n(eventos sellados)
KIDO -> MQ : 18. Publica evento\n(SincronizacionDeltaCompletada)
MQ -> NOTIFY : 19. Notifica al usuario\n"Sincronización completa"
KIDO --> Rescatista : 20. Feedback visual\n"✓ 142 eventos sincronizados"

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Dispositivo y Sincronización

```plantuml
@startuml KIDO_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Dispositivo y Sincronización (KIDŌ) v2.0

[*] --> Registrado : "Dispositivo registrado\ncon TEE inicializado"

Registrado --> Conectado : "Conectividad establecida\n(sync inicial)"
Conectado --> Offline : "Pérdida de conectividad\n(detección automática)"
Offline --> Conectado : "Conectividad recuperada\n(sync delta)"

Offline --> ModoEmergencia : "Conectividad > 24h\no caída de región"
ModoEmergencia --> Offline : "Conectividad parcial\n(BLE/LoRa disponible)"
ModoEmergencia --> Conectado : "Conectividad restablecida"

Conectado --> Sincronizando : "Cola de eventos\npara sincronizar"
Sincronizando --> Conectado : "Sync exitoso\n(CRDTs merged)"
Sincronizando --> ConflictosDetectados : "Conflictos CRDT\nrequieren revisión"
ConflictosDetectados --> Sincronizando : "Conflictos resueltos\n(automático o manual)"

Offline --> BackupsLocales : "Generación de backups\nperiódicos"
BackupsLocales --> Offline : "Backup verificado\n(hash SHA-512)"

Conectado --> FailoverEnCurso : "Caida de región\ndetectada"
FailoverEnCurso --> Conectado : "Conmutación exitosa\n(nueva región)"
FailoverEnCurso --> ModoEmergencia : "Failover falló\n(activar emergencia)"

Offline --> MigracionEsquema : "Nueva versión\nde esquema"
MigracionEsquema --> Offline : "Migración exitosa\n(datos preservados)"
MigracionEsquema --> Rollback : "Migración falló\n(rollback automático)"
Rollback --> Offline : "Rollback completado"

Registrado --> Perdido : "Reporte de pérdida\n(o robo)"
Perdido --> [*] : "Dispositivo retirado\n(wipe remoto + log)"

note right of Offline
  Funcionamiento al 100%\nsin conectividad.
  Datos en SQLCipher + TEE.
  Edge AI operativo.
end note

note right of ModoEmergencia
  Broadcast BLE/LoRa/Satellite.
  Solo datos críticos.
  Optimización batería.
end note

note right of Sincronizando
  Delta sync con vector clocks.
  CRDTs resuelven conflictos.
  Cola con backoff exponencial.
end note

note right of FailoverEnCurso
  Conmutación multi-región.
  Health checks + circuit breakers.
  RTO < 5 min.
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **Registrado** | Conectado | ConectividadEstablecida | Sync inicial exitoso, TEE verificado | Ed25519 + ML-DSA |
| **Conectado** | Offline | ConectividadPerdida | 3 fallos consecutivos de health check | Ed25519 + ML-DSA |
| **Offline** | Conectado | ConectividadRecuperada | Health check exitoso, cola pendiente | Ed25519 + ML-DSA |
| **Offline** | ModoEmergencia | ConectividadLarga | Offline > 24h o caída de región reportada | Ed25519 + ML-DSA |
| **ModoEmergencia** | Offline | ConectividadParcial | BLE/LoRa disponible, no cloud | Ed25519 + ML-DSA |
| **Conectado** | Sincronizando | ColaConEventos | Cola > 0 eventos pendientes | Ed25519 + ML-DSA |
| **Sincronizando** | Conectado | SyncExitoso | Todos los eventos sincronizados, CRDTs merged | Ed25519 + ML-DSA |
| **Sincronizando** | ConflictosDetectados | ConflictosCRDT | Conflictos no resueltos automáticamente | Ed25519 + ML-DSA |
| **ConflictosDetectados** | Sincronizando | ConflictosResueltos | Revisión manual o estrategia LWW aplicada | Ed25519 + ML-DSA |
| **Conectado** | FailoverEnCurso | CaidaRegionDetectada | Error rate > 50% en región actual | Ed25519 + ML-DSA |
| **FailoverEnCurso** | Conectado | ConmutacionExitosa | Nueva región saludable, datos preservados | Ed25519 + ML-DSA |
| **FailoverEnCurso** | ModoEmergencia | FailoverFallo | Todas las regiones alternativas caídas | Ed25519 + ML-DSA |
| **Offline** | MigracionEsquema | NuevaVersionEsquema | Versión > actual, script disponible | Ed25519 + ML-DSA |
| **MigracionEsquema** | Offline | MigracionExitosa | Datos preservados, hash verificado | Ed25519 + ML-DSA |
| **MigracionEsquema** | Rollback | MigracionFallo | Error durante migración, datos corruptos | Ed25519 + ML-DSA |
| **Rollback** | Offline | RollbackCompletado | Versión anterior restaurada, datos intactos | Ed25519 + ML-DSA |
| **Registrado** | Perdido | ReportePerdido | Usuario o admin reporta pérdida/robo | Ed25519 + ML-DSA |
| **Perdido** | [*] | DispositivoRetirado | Wipe remoto ejecutado, log en KIZUSHI | Ed25519 + ML-DSA + LTV |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición Sincronizando -> Conectado con CRDTs
interface TransicionSyncExitosoContext {
  dispositivo: {
    id: UUID;
    version_esquema: integer;
    estado_tee: 'Verificado' | 'Comprometido';
  };
  cola: {
    eventos_pendientes: number;
    eventos_sincronizados: number;
    eventos_fallidos: number;
    edad_maxima_ms: number;
  };
  crdt: {
    conflictos_detectados: number;
    conflictos_resueltos: number;
    vector_clock_consistente: boolean;
    estado_convergente: boolean;
  };
  kizushi: {
    eventos_sellados: number;
    hash_chain_valida: boolean;
    firma_pqc_valida: boolean;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
  };
}

function puedeConfirmarSyncExitoso(dispositivo: Dispositivo, contexto: TransicionSyncExitosoContext): boolean {
  // Guarda 1: TEE debe estar verificado (integridad del dispositivo)
  if (contexto.dispositivo.estado_tee !== 'Verificado') {
    return false;
  }
  
  // Guarda 2: Todos los eventos de la cola deben estar sincronizados
  if (contexto.cola.eventos_pendientes > 0) {
    return false;
  }
  
  // Guarda 3: No debe haber eventos fallidos
  if (contexto.cola.eventos_fallidos > 0) {
    return false; // Requiere resolución de DLQ
  }
  
  // Guarda 4: CRDTs deben estar en estado convergente
  if (!contexto.crdt.estado_convergente) {
    return false;
  }
  
  // Guarda 5: Vector clock debe ser consistente
  if (!contexto.crdt.vector_clock_consistente) {
    return false;
  }
  
  // Guarda 6: Todos los conflictos deben estar resueltos
  if (contexto.crdt.conflictos_detectados !== contexto.crdt.conflictos_resueltos) {
    return false;
  }
  
  // Guarda 7: KIZUSHI debe haber sellado todos los eventos
  if (contexto.kizushi.eventos_sellados !== contexto.cola.eventos_sincronizados) {
    return false;
  }
  
  // Guarda 8: Hash chain de KIZUSHI debe ser válida
  if (!contexto.kizushi.hash_chain_valida) {
    return false;
  }
  
  // Guarda 9: Firma PQC válida requerida
  if (!contexto.firmaPQC?.clasica || !contexto.firmaPQC?.pqc) {
    return false;
  }
  
  return true;
}
```

---

## 6. Integración con SHUGO IAM

### 6.1. Modelo de Integración

```plantuml
@startuml KIDO_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración KIDŌ ↔ SHUGO IAM v2.0

package "HAYATE - KIDŌ Engine (Dispositivo)" {
    rectangle "KIDŌ Service" as KIDO
    rectangle "Dispositivo Aggregate" as Dispositivo
    rectangle "TEE / Secure Enclave\n(Claves de cifrado)" as TEE
    rectangle "SQLCipher\n(AES-256-GCM)" as SQLCipher
    rectangle "Crypto Module\n(PQC + LTV)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación del dispositivo
KIDO --> KAGI : "1. Autentica dispositivo\n(Mutual TLS + device cert)"
KAGI --> KIDO : "2. Token válido + claims\ndel usuario"

' Flujo de autorización
KIDO --> TORII : "3. Evalúa permiso\n(ej: 'dispositivo:sincronizar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: usuario → dispositivo)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> KIDO : "6. Decisión de acceso"

' Flujo de claves TEE
KIDO --> TEE : "7. Solicita clave\npara SQLCipher"
TEE --> TEE : "8. Genera clave\nen enclave seguro"
TEE --> KIDO : "9. Clave derivada\n(nunca expuesta)"
KIDO --> SQLCipher : "10. Cifra datos locales\n(AES-256-GCM)"

' Flujo de firma PQC + LTV
KIDO --> Crypto : "11. Solicita firma\npara eventos sincronizados"
Crypto --> Crypto : "12. Firma con\nEd25519 + ML-DSA\n+ LTV archive"
Crypto --> KIDO : "13. Firma híbrida con LTV"

' Flujo de wipe remoto (dispositivo perdido)
SHUGO --> KIDO : "14. Orden de wipe remoto\n(dispositivo perdido)"
KIDO --> SQLCipher : "15. Destruye claves\nen TEE"
KIDO --> KIZUSHI : "16. Log de wipe\n(firma PQC + LTV)"

@enduml
```

### 6.2. Roles y Permisos en KIDŌ

| Rol SHUGO | Permisos en KIDŌ | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Admin_Movilidad** | CRUD completo de dispositivos, políticas de sincronización | Global | OIDC + ReBAC |
| **Usuario_Dispositivo** | Sincronización, backups locales, modo emergencia | Solo su dispositivo | OIDC + TEE |
| **Oficial_Seguridad** | Wipe remoto, gestión de TEE, auditoría de dispositivos | Global | OIDC + ABAC |
| **Auditor_Externo** | Lectura de logs de sincronización y backups | Global | OIDC + WORM |
| **Sistema_KIZUSHI** | Recibir eventos sincronizados para sellado | Service Account | OIDC + Service Account |
| **Sistema_AI** | Enviar modelos Edge AI actualizados | Service Account | OIDC + Service Account |
| **DevOps_Engineer** | Configuración de failover, DR drills, Chaos Engineering | Global | OIDC + ABAC |
| **Regulador** | Lectura de logs de resiliencia y DR drills | Global (regulatorio) | OIDC + ABAC |

### 6.3. Contratos de Integración

**Autenticación de Dispositivo:**
- Protocolo: Mutual TLS 1.3 + device certificate (X.509)
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.dispositivo:gestionar`, `hayate.sincronizacion:ejecutar`, `hayate.backup:generar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `usuario:tipo:id → dispositivo:tipo:id` con relación `puede_usar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_dispositivo != 'Perdido' OR rol == 'Oficial_Seguridad'`

**TEE / Secure Enclave:**
- Tipos: Apple Secure Enclave, ARM TrustZone, AWS Nitro Enclaves
- Uso: Almacenamiento de claves de cifrado, derivación de claves, firma PQC
- Nunca expone claves al sistema operativo o aplicaciones
- Verificación de integridad del enclave en cada arranque

**Wipe Remoto:**
- Trigger: Reporte de pérdida/robo o expiración de credenciales
- Acción: Destrucción de claves en TEE (los datos cifrados se vuelven ilegibles)
- Audit: Log inmutable en KIZUSHI con firma PQC + LTV
- Confirmación: El dispositivo debe confirmar wipe (si está online) o se marca como "wipe pendiente"

**Sincronización con Firma PQC:**
- Protocolo: TLS 1.3 + firma híbrida (Ed25519 + ML-DSA) en cada lote
- Vector clocks: Incluidos en payload para resolución de conflictos
- Idempotency: Cada evento tiene ID único para prevenir duplicados

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Dispositivos** | Horizontal scaling + sharding | Shard por tenant, auto-scaling de API |
| **CRDTs** | Optimización de estado + snapshots | Periodic compaction, snapshot de estado |
| **Cola de Sincronización** | Batch processing + compresión | Protobuf, gzip, batch de 100 eventos |
| **Edge AI** | Model quantization + pruning | TFLite int8, modelos < 50MB |
| **Backups** | Incremental + deduplication | Solo cambios, hash-based dedup |
| **Failover** | Multi-region active-passive | 3+ regiones, health checks cada 30s |
| **DR Drills** | Automated + scheduled | Semestral, automatizado con Chaos Toolkit |
| **Modo Emergencia** | BLE mesh + LoRa + satellite | Hierarchical: BLE (local) → LoRa (regional) → Satellite (global) |
| **Migración de Esquema** | Blue-green + rollback | Doble esquema durante migración |
| **Quantum-Safe** | Hybrid encryption + gradual migration | AES-256-GCM + ML-KEM, migración por lotes |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (registro offline)** | < 100ms | Device metrics |
| **Latencia p95 (sincronización delta)** | < 2s por 100 eventos | Sync metrics |
| **Latencia p95 (CRDT merge)** | < 500ms por documento | CRDT metrics |
| **Latencia p95 (Edge AI inferencia)** | < 500ms (offline) | AI metrics |
| **Latencia p95 (backup incremental)** | < 5s | Backup metrics |
| **Latencia p95 (failover conmutación)** | < 5min (RTO) | Failover metrics |
| **Throughput (dispositivos sincronizando)** | 10,000 dispositivos/min | Sync metrics |
| **Throughput (mensajes IoT offline)** | 1,000 mensajes/s por dispositivo | Device metrics |
| **Disponibilidad offline** | 100% (funciona sin cloud) | Device metrics |
| **Disponibilidad sincronización** | 99.9% uptime | Sync metrics |
| **RTO (Recovery Time Objective)** | < 5 min | DR metrics |
| **RPO (Recovery Point Objective)** | < 15 min | DR metrics |
| **Batería (modo offline)** | > 8h operación continua | Battery metrics |
| **Almacenamiento offline** | > 30 días sin sincronizar | Storage metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Dispositivo | Límite por Tenant | Justificación |
|---------|------------------------|-------------------|---------------|
| **Cola de sincronización** | 10,000 eventos | — | Capacidad de almacenamiento local |
| **CRDTs activos** | 1,000 documentos | — | Memoria del dispositivo |
| **Backups locales** | 30 días | — | Storage en dispositivo |
| **Edge AI models** | 10 modelos | — | Almacenamiento y memoria |
| **Multimedia offline** | 500 archivos | — | Storage en dispositivo |
| **Migraciones de esquema** | 5 pendientes | — | Integridad de datos |
| **Dispositivos por usuario** | 3 | — | Seguridad |
| **Dispositivos por tenant** | 1,000 | 50,000 | Capacidad de gestión |
| **Sincronizaciones por hora** | 60 | 3,600 | Rate limiting |
| **BLE mesh hops** | 10 | — | Alcance de red |
| **LoRa range** | 15 km | — | Cobertura rural |

---

## 8. ADRs del Motor

### 8.1. ADR-KID-001: CRDTs para Sincronización sin Conflictos

- **Estado**: Aceptado
- **Contexto**: Los rescatistas en campo pueden modificar los mismos datos desde múltiples dispositivos sin conectividad; la resolución de conflictos manual es inviable
- **Decisión**: Implementar CRDTs (Yjs para texto, Automerge para estructuras, LWW-Register para valores simples) para garantizar convergencia sin intervención humana
- **Consecuencias**:
  - ✅ Resolución automática de conflictos por diseño
  - ✅ Convergencia garantizada independientemente del orden
  - ✅ Operación multi-dispositivo sin coordinación
  - ⚠️ Overhead de almacenamiento (metadata de CRDT)
  - ⚠️ Complejidad de implementación de CRDTs personalizados
  - ⚠️ No todos los tipos de datos son CRDT-friendly (requiere diseño)

### 8.2. ADR-KID-002: SQLCipher + TEE para Seguridad en Dispositivo

- **Estado**: Aceptado
- **Contexto**: Los dispositivos en campo pueden perderse o ser robados; los datos deben estar protegidos incluso si el dispositivo cae en manos equivocadas
- **Decisión**: Usar SQLCipher (AES-256-GCM) para cifrado de base de datos local + TEE/Secure Enclave para almacenamiento de claves (nunca expuestas al OS)
- **Consecuencias**:
  - ✅ Datos ilegibles si el dispositivo es robado (claves destruidas en wipe)
  - ✅ Cumplimiento de GDPR/CCPA para datos en reposo
  - ✅ Protección contra malware en el dispositivo
  - ⚠️ Rendimiento ligeramente reducido por cifrado/descifrado
  - ⚠️ Dependencia de hardware TEE (no todos los dispositivos lo soportan)
  - ⚠️ Wipe remoto requiere conectividad (si no, datos permanecen cifrados pero inaccesibles)

### 8.3. ADR-KID-003: Edge AI con TensorFlow Lite para Inferencia Offline

- **Estado**: Aceptado
- **Contexto**: Los rescatistas necesitan detección de lesiones y evaluación inicial sin esperar conectividad para análisis en cloud
- **Decisión**: Implementar modelos de Computer Vision en dispositivo (TensorFlow Lite, int8 quantized, < 50MB) para inferencia offline con latencia < 500ms
- **Consecuencias**:
  - ✅ Detección inmediata de lesiones en campo
  - ✅ Asistencia a rescatistas no expertos
  - ✅ Funcionamiento sin conectividad
  - ⚠️ Modelos menos precisos que en cloud (trade-off tamaño vs. precisión)
  - ⚠️ Requiere actualización periódica de modelos
  - ⚠️ Consumo de batería en inferencia intensiva

### 8.4. ADR-KID-004: Chaos Engineering para Resiliencia Proactiva

- **Estado**: Aceptado
- **Contexto**: La resiliencia no puede probarse solo en producción; se necesitan fallos controlados para identificar debilidades antes de que ocurran
- **Decisión**: Implementar Chaos Engineering con Chaos Toolkit/Gremlin, inyectando fallos controlados (caída de región, latencia, pérdida de paquetes) en entornos de pre-producción y producción
- **Consecuencias**:
  - ✅ Identificación proactiva de puntos de fallo
  - ✅ Validación de failover y DR drills
  - ✅ Cultura de resiliencia en el equipo
  - ⚠️ Riesgo de impacto en producción si no se controla bien
  - ⚠️ Requiere madurez operativa
  - ⚠️ Costo de herramientas y tiempo de ingeniería

### 8.5. ADR-KID-005: Multi-Region Failover con RTO < 5min

- **Estado**: Aceptado
- **Contexto**: La caída de una región cloud no puede detener operaciones de rescate; se necesita conmutación automática
- **Decisión**: Implementar arquitectura multi-región (3+ regiones) con health checks cada 30s, conmutación automática y RTO < 5 min, RPO < 15 min
- **Consecuencias**:
  - ✅ Continuidad operativa ante caídas de región
  - ✅ Cumplimiento de SLAs de disponibilidad
  - ✅ Protección de datos (réplicas geográficas)
  - ⚠️ Costo de infraestructura multi-región (3x)
  - ⚠️ Complejidad de replicación de datos
  - ⚠️ Latencia en sincronización entre regiones

### 8.6. ADR-KID-006: Modo Emergencia con BLE Mesh + LoRa + Satellite

- **Estado**: Aceptado
- **Contexto**: En desastres naturales o zonas remotas, la conectividad central puede caer; se necesita comunicación de emergencia
- **Decisión**: Implementar modo emergencia con broadcast vía BLE mesh (local, ~100m), LoRa (regional, ~15km) y satellite fallback (global) para comunicación crítica
- **Consecuencias**:
  - ✅ Comunicación durante caídas totales de red
  - ✅ Alcance en zonas rurales y de desastre
  - ✅ Cumplimiento de protocolos de emergencia
  - ⚠️ Hardware adicional (LoRa, satellite)
  - ⚠️ Costo de conectividad satellite
  - ⚠️ Complejidad de gestión de múltiples canales

### 8.7. ADR-KID-007: Quantum-Safe Encryption Gradual para Datos en Reposo

- **Estado**: Aceptado (Fase 3)
- **Contexto**: Los datos almacenados en dispositivos pueden ser capturados hoy y descifrados en el futuro con computación cuántica (harvest now, decrypt later)
- **Decisión**: Implementar cifrado híbrido (AES-256-GCM + ML-KEM) con migración gradual por lotes, preservando compatibilidad con dispositivos antiguos
- **Consecuencias**:
  - ✅ Protección contra ataques "harvest now, decrypt later"
  - ✅ Validez de datos a 20+ años
  - ✅ Migración sin downtime
  - ⚠️ Overhead de cifrado híbrido (tamaño de claves y ciphertext)
  - ⚠️ Complejidad de migración por lotes
  - ⚠️ Dependencia de soporte de librerías PQC en dispositivos móviles

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 15 README** | `15_EPIC_Movilidad_Offline_First_y_Resiliencia/00_README.md` | Índice del EPIC |
| **Domain Model** | `15_EPIC_Movilidad_Offline_First_y_Resiliencia/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Offline-First and Sync Architecture** | `15_EPIC_Movilidad_Offline_First_y_Resiliencia/02_KIDO_Offline_First_and_Sync_Architecture.md` | Arquitectura offline |
| **Business Rules** | `15_EPIC_Movilidad_Offline_First_y_Resiliencia/03_Business_Rules_Catalog.md` | Reglas BR-KID-XXX |
| **Local Security and Encryption Standards** | `15_EPIC_Movilidad_Offline_First_y_Resiliencia/04_Local_Security_and_Encryption_Standards.md` | Estándares de seguridad local |
| **Data Dictionary** | `15_EPIC_Movilidad_Offline_First_y_Resiliencia/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `15_EPIC_Movilidad_Offline_First_y_Resiliencia/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Disaster Recovery and Backup Strategy** | `15_EPIC_Movilidad_Offline_First_y_Resiliencia/11_Disaster_Recovery_and_Backup_Strategy.md` | Estrategia de DR |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor KIDŌ

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **KID-01** | Gestionar Almacenamiento Local Encriptado (SQLCipher) | 🔴 Sí | SQLCipher, TEE, AES-256-GCM |
| **KID-02** | Ejecutar Sincronización Delta Bidireccional | 🔴 Sí | Delta Sync, Protobuf, Vector Clocks |
| **KID-03** | Resolver Conflictos de Datos (CRDTs + Fusión Manual) | 🔴 Sí | Yjs, Automerge, LWW-Register |
| **KID-04** | Gestionar Cola de Sincronización (Reintentos + Backoff) | 🔴 Sí | Exponential backoff, DLQ |
| **KID-05** | Gestionar Estado de Conectividad (Feedback Visual) | 🔴 Sí | Real-time UI, WebSocket |
| **KID-06** | Gestionar Captura y Cola de Multimedia (Modo Offline) | 🔴 Sí | Image compression, background upload |
| **KID-07** | Optimizar Consumo de Recursos (Batería, GPS, Datos) | 🔴 Sí | Batch processing, adaptive sampling |
| **KID-08** | Ejecutar Backups Automatizados con Verificación de Integridad | 🔴 Sí | SHA-512, LTV, incremental |
| **KID-09** | Gestionar Failover Multi-Región con Conmutación de Error | 🔴 Sí | Active-passive, health checks |
| **KID-10** | Ejecutar Simulacros de Recuperación (DR Drills) | 🔴 Sí | Chaos Engineering, GameDays |
| **KID-11** | Activar Modo Emergencia con Broadcast a Clientes | 🔴 Sí | BLE mesh, LoRa, satellite |
| **KID-12** | Gestionar Migración de Esquema de Base de Datos Local | 🔴 Sí | Schema versioning, rollback |
| **KID-13** | Ejecutar Inferencia Edge AI Offline (Detección de Lesiones) | 🔴 Sí | TensorFlow Lite, ONNX Runtime |
| **KID-14** | Gestionar Wipe Remoto de Dispositivo Perdido/Robado | 🔴 Sí | TEE destruction, audit log |
| **KID-15** | Migrar a Quantum-Safe Encryption (Fase 3) | 🟢 Fase 3 | ML-KEM, hybrid encryption |

### 9.3. Motores Relacionados

| Motor | Relación con KIDŌ | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **KIZUSHI** | Recibe eventos sincronizados para sellado | Event (CRDTMerged → EventoRegistrado) | PQC, LTV, WORM |
| **AI Platform** | Recibe modelos Edge AI, reporta métricas de inferencia | API REST (GET /modelos, POST /metricas) | TFLite, Federated Learning |
| **TSUNAGU** | Notifica caídas de integraciones (trigger failover) | Event (ConectorDegradado → FailoverEvaluado) | Circuit breakers |
| **NOTIFY** | Solicita broadcast en modo emergencia | API REST (POST /emergencia/broadcast) | BLE, LoRa, satellite |
| **HITO** | Proporciona identidad para cifrado local | SHUGO IAM (OIDC) | TEE, Secure Enclave |
| **SHUGO IAM** | Proporciona claves TEE y autenticación de dispositivo | OIDC, Mutual TLS | Device certificates |
| **RESCUE** | Usa Edge AI para detección de lesiones offline | gRPC / Event-driven | TFLite, CV |
| **VITA** | Recibe resultados de Edge AI para historial clínico | Event (EdgeAIInferenciaRealizada) | FHIR |
| **TENPO** | Recibe datos IoT sincronizados offline | Event (SincronizacionDeltaCompletada) | MQTT, Time Series |
| **MATCH** | Sincroniza contratos de adopción offline | Event (CRDTMerged) | CRDTs, PQC |
| **MEMORIA** | Sincroniza certificados de defunción offline | Event (CRDTMerged) | CRDTs, LTV |
| **HOUSHI** | Sincroniza expedientes legales offline | Event (CRDTMerged) | CRDTs, Confidential Computing |
| **OMOTE** | Sincroniza donaciones y comunicaciones offline | Event (SincronizacionDeltaCompletada) | Idempotency, PQC |
| **UMA** | Sincroniza datos de identidad del equino offline | Event (CRDTMerged) | CRDTs, DIDs |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor KIDŌ |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de CRDTs (Yjs, Automerge, LWW-Register) para sincronización sin conflictos, SQLCipher + TEE/Secure Enclave para seguridad en dispositivo, Edge AI con TensorFlow Lite para inferencia offline, Chaos Engineering para resiliencia proactiva, Multi-Region Failover con RTO < 5min, Modo Emergencia con BLE mesh + LoRa + Satellite, Delta Sync con vector clocks y Protobuf, Backups con verificación SHA-512 + LTV, Migración de esquema con rollback, Quantum-Safe Encryption gradual (ML-KEM + ML-DSA), Wipe remoto con destrucción de claves en TEE. Actualización de API a v2, nuevos eventos de dominio (14 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`15_EPIC_Movilidad_Offline_First_y_Resiliencia/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`15_EPIC_Movilidad_Offline_First_y_Resiliencia/03_Business_Rules_Catalog.md`)
- **Anexo C:** Arquitectura Offline-First y Sincronización (`15_EPIC_Movilidad_Offline_First_y_Resiliencia/02_KIDO_Offline_First_and_Sync_Architecture.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos y PQC (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estándares de seguridad local y cifrado (`15_EPIC_Movilidad_Offline_First_y_Resiliencia/04_Local_Security_and_Encryption_Standards.md`)
- **Anexo H:** Estrategia de Disaster Recovery y Backups (`15_EPIC_Movilidad_Offline_First_y_Resiliencia/11_Disaster_Recovery_and_Backup_Strategy.md`)
- **Anexo I:** CRDTs - Conflict-free Replicated Data Types (`https://crdt.tech/`)
- **Anexo J:** Yjs Framework (`https://github.com/yjs/yjs`)
- **Anexo K:** Automerge (`https://automerge.org/`)
- **Anexo L:** TensorFlow Lite (`https://www.tensorflow.org/lite`)
- **Anexo M:** Chaos Toolkit (`https://chaostoolkit.org/`)
- **Anexo N:** NIST PQC Standards (FIPS 203, 204, 205) (`https://csrc.nist.gov/projects/post-quantum-cryptography`)

---

<div align="center">
<i>稼働 — "Operación / Funcionamiento" — El guardián de la operación en campo de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>