# KIZUSHI Engine Architecture — Motor de Trazabilidad, Auditoría y Cumplimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** KIZUSHI (記録士) — Archivista / Maestro del Registro  
> **EPIC:** 12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, CISO, auditores de compliance, forenses digitales y reguladores  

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

### 1.1. ¿Qué es el Motor KIZUSHI?

**KIZUSHI (記録士)** es el motor de **Trazabilidad, Auditoría y Cumplimiento** de HAYATE. Es el **sistema nervioso central** que registra, sella y correlaciona todos los eventos críticos que ocurren en los otros 14 EPICs, garantizando inmutabilidad criptográfica, compliance normativo y capacidad forense. KIZUSHI incorpora tecnologías de vanguardia como **Event Sourcing con hash SHA-512 encadenado**, **firmas híbridas post-cuánticas (Ed25519 + ML-DSA) con Long-Term Validation (LTV RFC 3126)**, **WORM Storage para inmutabilidad absoluta**, **AIOps para detección de anomalías en tiempo real**, **replay de eventos para reconstrucción de estado**, **correlación multi-EPIC para visión 360°**, **archivado inteligente en frío**, **compliance automatizado (GDPR, ISO 27001, SOC 2, NIST PQC)**, **access reviews transversales**, **portabilidad de datos con Pasaporte de Vida como Verifiable Credential** y **detection de patrones sospechosos con ML**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Registro de Eventos con Sellado Criptográfico** | Cada evento crítico se sella con hash SHA-512 encadenado y firma híbrida PQC | 🔴 Crítica | SHA-512, Ed25519 + ML-DSA, LTV |
| **Timeline Inmutable de Eventos** | Vista cronológica con verificación criptográfica de integridad | 🔴 Crítica | Event Sourcing, WORM |
| **Replay de Eventos y Reconstrucción de Estado** | Capacidad de reconstruir estado en cualquier punto del tiempo | 🔴 Crítica | Event Sourcing, CQRS |
| **Retención y Archivado de Logs (WORM Storage)** | Políticas de archivado en frío con inmutabilidad garantizada | 🔴 Crítica | WORM, S3 Object Lock |
| **Consolidación de Historial 360° del Equino** | Vista unificada de toda la vida del equino | 🔴 Crítica | Correlación multi-EPIC |
| **Generación de Pasaporte de Vida Certificado** | Documento oficial con firma digital verificable por terceros | 🔴 Crítica | W3C VC, PQC, LTV |
| **Gestión de Data Lineage** | Trazabilidad del origen de cada dato | 🔴 Crítica | Graph DB, metadata |
| **Trazado de Cambios en Datos Sensibles** | Quién cambió qué, cuándo, desde dónde y con qué justificación | 🔴 Crítica | Audit trail, PQC |
| **Reportes de Auditoría para Organismos de Control** | Reportes pre-armados para SENASA, jueces, donantes | 🔴 Crítica | Automated reporting |
| **Cumplimiento Normativo Automatizado** | Checklists de cumplimiento, alertas de vencimientos | 🔴 Crítica | Compliance engine |
| **Access Reviews Transversales del Sistema** | Revisión periódica de accesos en todo el sistema | 🔴 Crítica | Workflows automatizados |
| **Exportación de Historial (Portabilidad de Datos)** | Exportación en formatos estándar (PDF firmado, JSON, FHIR) | 🔴 Crítica | W3C VC, FHIR |
| **Detección de Anomalías y Patrones Sospechosos** | ML detecta comportamientos anómalos en logs | 🔴 Crítica | AIOps, ML Anomaly Detection |
| **Alertas de Integridad del Sistema** | Alertas cuando se detecta inconsistencia en hashes o eventos faltantes | 🔴 Crítica | Real-time monitoring |
| **Correlación de Eventos Multi-EPIC y Multi-Sistema** | Vista unificada de HAYATE + SHUGO | 🔴 Crítica | Event correlation engine |

### 1.3. Principios de Diseño

1. **Inmutabilidad Absoluta**: Una vez sellado, ningún evento puede ser alterado, ni siquiera por administradores.
2. **Validez Legal 20+ años**: Firmas híbridas PQC con LTV garantizan validez criptográfica a largo plazo.
3. **Transparencia con Privacidad**: Auditores pueden verificar integridad sin acceder a datos sensibles (ZKP).
4. **Detección Proactiva**: AIOps detecta anomalías antes de que se conviertan en incidentes.
5. **Correlación Inteligente**: Eventos de múltiples EPICs se correlacionan para visión 360°.
6. **Compliance Nativo**: GDPR, ISO 27001, SOC 2, NIST PQC integrados desde el diseño.
7. **Replay Forense**: Capacidad de reconstruir estado histórico para investigaciones.
8. **Performance sin Compromisos**: Sellado criptográfico en <50ms sin afectar operación.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor KIZUSHI

**KIZUSHI es dueño de:**
- Event Store central con hash SHA-512 encadenado
- Sellado criptográfico de eventos críticos (firma híbrida PQC + LTV)
- Timeline inmutable de eventos con verificación de integridad
- Replay de eventos y reconstrucción de estado histórico
- Políticas de retención y archivado en frío (WORM Storage)
- Consolidación de historial 360° del equino (correlación multi-EPIC)
- Generación de Pasaporte de Vida como Verifiable Credential
- Data Lineage (origen de cada dato)
- Trazado de cambios en datos sensibles con justificación
- Reportes de auditoría para organismos de control
- Motor de compliance normativo automatizado
- Access reviews transversales del sistema
- Exportación de historial con portabilidad de datos
- Detección de anomalías con AIOps y ML
- Alertas de integridad del sistema (hashes inconsistentes, eventos faltantes)
- Correlación de eventos multi-EPIC y multi-sistema (HAYATE + SHUGO)

**KIZUSHI NO es dueño de:**
- Generación de eventos de dominio (→ cada motor de dominio genera sus propios eventos)
- Identidad técnica de usuarios (→ SHUGO IAM)
- Logs de autenticación y autorización (→ SHUGO IAM, KIZUSHI solo los correlaciona)
- Datos operativos de los EPICs (→ cada motor es dueño de sus datos)
- Decisiones de negocio basadas en auditoría (→ cada motor decide, KIZUSHI solo registra)
- Almacenamiento de archivos multimedia (→ TENPO/OMOTE, KIZUSHI solo almacena hashes)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Logs de auditoría vs. logs de SHUGO** | SHUGO IAM | **SHUGO registra** logs de identidad (login, token, MFA); **KIZUSHI correlaciona** con eventos de dominio HAYATE para visión unificada. Contrato: `LogSHUGO` → `EventoCorrelacionado`. |
| **Pasaporte de Vida vs. perfil del equino** | UMA (UMA-15) | **UMA es dueño** del estado actual del equino; **KIZUSHI construye** el Pasaporte de Vida leyendo eventos de UMA+VITA+RESCUE+etc. |
| **Exportar historial vs. portabilidad de datos personales** | SHUGO (UC-46) | **SHUGO UC-46 gestiona** portabilidad de datos personales del **usuario humano**; **KIZUSHI gestiona** portabilidad del expediente del **equino**. |
| **Reportes de auditoría vs. reportes de políticas públicas** | HOUSHI (HOU-15) | **HOUSHI genera** reportes específicos del dominio legal (tipología de casos, zonas críticas); **KIZUSHI genera** reportes transversales de auditoría del sistema (quién hizo qué, cuándo). |
| **Alertas de anomalías vs. alertas de riesgo en cuentas** | HITO (HIT-07) | **HITO detecta** anomalías en **cuentas de usuario** (logins sospechosos); **KIZUSHI detecta** anomalías en **eventos del sistema** (cambios en expedientes cerrados, borrado masivo). |
| **Access reviews vs. gestión de accesos** | HITO (HIT-14) | **HITO ejecuta** access reviews de **roles y permisos**; **KIZUSHI audita** las **acciones realizadas** con esos accesos. |
| **Data Lineage vs. modelo de dominio** | Todos los motores | **Cada motor es dueño** de sus entidades; **KIZUSHI rastrea** el origen y transformaciones de cada dato a través de los motores. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml KIZUSHI_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor KIZUSHI — HAYATE (疾風) v2.0

package "Motor KIZUSHI (Límites del Motor)" {
    rectangle "Event Store Central\n(SHA-512 encadenado + WORM)" as EventStore
    rectangle "Sellado Criptográfico\n(Ed25519 + ML-DSA + LTV)" as Sellado
    rectangle "Timeline Inmutable\n(Verificación de integridad)" as Timeline
    rectangle "Replay de Eventos\n(Reconstrucción de estado)" as Replay
    rectangle "Archivado en Frío\n(Políticas de retención)" as Archivado
    rectangle "Historial 360° del Equino\n(Correlación multi-EPIC)" as Historial360
    rectangle "Pasaporte de Vida\n(Verifiable Credential)" as Pasaporte
    rectangle "Data Lineage\n(Origen de cada dato)" as Lineage
    rectangle "Trazado de Cambios\n(Audit trail con justificación)" as Cambios
    rectangle "Reportes de Auditoría\n(Automated reporting)" as Reportes
    rectangle "Compliance Engine\n(GDPR, ISO, SOC2, NIST)" as Compliance
    rectangle "Access Reviews\n(Transversales)" as AccessReviews
    rectangle "Portabilidad de Datos\n(Exportación estándar)" as Portabilidad
    rectangle "Detección de Anomalías\n(AIOps + ML)" as Anomalias
    rectangle "Alertas de Integridad\n(Hashes inconsistentes)" as Alertas
    rectangle "Correlación Multi-EPIC\n(HAYATE + SHUGO)" as Correlacion
}

package "Motores Externos (Fuera de KIZUSHI)" {
    rectangle "UMA\n(Identidad del Equino)" as UMA
    rectangle "VITA\n(Veterinaria)" as VITA
    rectangle "RESCUE\n(Rescate)" as RESCUE
    rectangle "KAIFUKU\n(Rehabilitación)" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro)" as SHUTEN
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "MEMORIA\n(Fallecimiento)" as MEMORIA
    rectangle "TENPO\n(Instalaciones)" as TENPO
    rectangle "HITO\n(Actores Humanos)" as HITO
    rectangle "HOUSHI\n(Legal)" as HOUSHI
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "TSUNAGU\n(Integraciones)" as TSUNAGU
    rectangle "KIDŌ\n(Offline-First)" as KIDO
    rectangle "SHUGO IAM\n(Identidad Técnica)" as SHUGO
    rectangle "AI Platform\n(AIOps + ML)" as AI
}

' Todos los motores envían eventos a KIZUSHI
UMA --> KIZUSHI : "Eventos de identidad\nequino"
VITA --> KIZUSHI : "Eventos clínicos"
RESCUE --> KIZUSHI : "Eventos de rescate"
KAIFUKU --> KIZUSHI : "Eventos de rehabilitación"
SHUTEN --> KIZUSHI : "Eventos de transición"
MATCH --> KIZUSHI : "Eventos de adopción"
MEMORIA --> KIZUSHI : "Eventos de fallecimiento"
TENPO --> KIZUSHI : "Eventos de instalaciones"
HITO --> KIZUSHI : "Eventos de actores humanos"
HOUSHI --> KIZUSHI : "Eventos legales"
OMOTE --> KIZUSHI : "Eventos de portal público"
TSUNAGU --> KIZUSHI : "Eventos de integraciones"
KIDO --> KIZUSHI : "Eventos offline sincronizados"
SHUGO --> KIZUSHI : "Logs de identidad y auth"

' KIZUSHI proporciona servicios a todos los motores
KIZUSHI --> UMA : "Historial 360°\ndel equino"
KIZUSHI --> VITA : "Audit trail\nde cambios clínicos"
KIZUSHI --> RESCUE : "Cadena de custodia\nde evidencia"
KIZUSHI --> MATCH : "Verificación de\nintegridad de adopción"
KIZUSHI --> MEMORIA : "Sellado inmutable\nde expediente"
KIZUSHI --> HOUSHI : "Evidencia forense\ncon validez legal"
KIZUSHI --> OMOTE : "Reportes de\ntransparencia pública"
KIZUSHI --> HITO : "Access reviews\ntransversales"
KIZUSHI --> SHUGO : "Correlación de logs\nde identidad"
KIZUSHI --> AI : "Datos para entrenamiento\nde modelos AIOps"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml KIZUSHI_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor KIZUSHI (Trazabilidad y Auditoría) v2.0

entity "EventoDominio" as Evento {
    * id: UUID
    --
    tipo: string (ej: EquinoRegistrado, PrescripcionEmitida)
    aggregate_id: UUID (equino_id, actor_id, etc.)
    aggregate_type: string (Equino, HistoriaClinica, etc.)
    epic_origen: string (UMA, VITA, RESCUE, etc.)
    payload: JSONB (datos del evento)
    timestamp: datetime (RFC 3339)
    actor_id: UUID (quién generó el evento)
    actor_tipo: string (Veterinario, Rescatista, etc.)
    tenant_id: UUID
    hash_anterior: string (SHA-512 del evento anterior)
    hash_actual: string (SHA-512 del evento actual)
    firma_clasica: string (Ed25519)
    firma_pqc: string (ML-DSA)
    timestamp_rfc3161: string (certificado)
    ltv_archive_ref: string (referencia al archivo LTV)
    version: integer (para replay)
}

entity "TimelineEquino" as Timeline {
    * id: UUID
    --
    equino_id: UUID
    eventos: JSONB (array ordenado de UUIDs de Evento)
    fecha_nacimiento: date
    fecha_fallecimiento: date
    estado_actual: string
    ultima_actualizacion: datetime
}

entity "PasaporteVida" as Pasaporte {
    * id: UUID
    --
    equino_id: UUID
    timeline_id: UUID
    vc_id: UUID (Verifiable Credential)
    firma_clasica: string (Ed25519)
    firma_pqc: string (ML-DSA)
    timestamp_rfc3161: string
    ltv_archive_ref: string
    fecha_emision: date
    validez_hasta: date
    url_publica: string
    hash_documento: string (SHA-512)
}

entity "DataLineage" as Lineage {
    * id: UUID
    --
    dato_id: UUID (identificador del dato)
    dato_tipo: string (Equino, HistoriaClinica, etc.)
    origen_epic: string (motor que creó el dato)
    origen_evento_id: UUID (evento que generó el dato)
    transformaciones: JSONB (array de transformaciones aplicadas)
    destino_epics: JSONB (motores que consumen el dato)
    fecha_creacion: datetime
    fecha_ultima_modificacion: datetime
}

entity "CambioDatoSensible" as Cambio {
    * id: UUID
    --
    dato_id: UUID
    dato_tipo: string
    campo_modificado: string
    valor_anterior: JSONB (cifrado)
    valor_nuevo: JSONB (cifrado)
    actor_id: UUID
    justificacion: text
    fecha_cambio: datetime
    firma_pqc: JSONB
    evento_relacionado_id: UUID
}

entity "ReporteAuditoria" as Reporte {
    * id: UUID
    --
    tipo: enum(Regulatorio, Interno, Donante, Judicial)
    periodo_inicio: date
    periodo_fin: date
    filtros: JSONB (tenant_id, epic_origen, etc.)
    datos_agregados: JSONB
    firma_pqc: JSONB
    fecha_generacion: datetime
    url_publica: string (si aplica)
}

entity "ComplianceCheck" as Compliance {
    * id: UUID
    --
    framework: enum(GDPR, ISO27001, SOC2, NIST_PQC, Ley25326)
    control_id: string
    descripcion: string
    estado: enum(Cumplido, NoCumplido, Parcial, NoAplica)
    evidencia: JSONB (eventos que demuestran cumplimiento)
    fecha_evaluacion: datetime
    proxima_evaluacion: date
    responsable: UUID
}

entity "AccessReview" as AccessReview {
    * id: UUID
    --
    actor_id: UUID
    revisor_id: UUID
    accesos_revisados: JSONB (array de permisos)
    decision: enum(Mantener, Modificar, Revocar)
    justificacion: text
    fecha_review: datetime
    firma_pqc: JSONB
    proximo_review: date
}

entity "AnomaliaDetectada" as Anomalia {
    * id: UUID
    --
    tipo: enum(HashInconsistente, EventoFaltante, PatronSospechoso, AccesoAnómalo)
    severidad: enum(Bajo, Medio, Alto, Critico)
    descripcion: text
    eventos_relacionados: JSONB (array de UUIDs)
    ml_score: float (0-1)
    fecha_deteccion: datetime
    investigada: boolean
    investigada_por: UUID
    fecha_investigacion: datetime
    resuelta: boolean
    accion_tomada: text
}

entity "PoliticaRetencion" as Retencion {
    * id: UUID
    --
    tipo_evento: string
    periodo_retencion_anios: integer
    archivado_frio: boolean
    eliminacion_automatica: boolean
    excepciones: JSONB (casos con legal hold)
    fecha_creacion: datetime
    fecha_ultima_revision: datetime
}

entity "ArchivoFrio" as Archivo {
    * id: UUID
    --
    eventos_ids: JSONB (array de UUIDs de eventos archivados)
    fecha_archivado: datetime
    ubicacion_storage: string (S3 Glacier, etc.)
    hash_manifest: string (SHA-512 del manifiesto)
    politica_retencion_id: UUID
    fecha_eliminacion_programada: date
}

' Relaciones
Evento ||--o| Timeline : "alimenta"
Timeline ||--o| Pasaporte : "genera"
Evento ||--o| Lineage : "rastrea"
Evento ||--o| Cambio : "registra"
Evento ||--o| Reporte : "incluye en"
Evento ||--o| Compliance : "evidencia"
Evento ||--o| Anomalia : "detecta"
AccessReview ||--o| Evento : "audita"
Retencion ||--o{ Archivo : "archiva"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **HashSHA512** | algoritmo (SHA-512), valor (string[128]) | Longitud 128 caracteres hexadecimales |
| **FirmaHibridaPQC_LTV** | clasica (Ed25519), pqc (ML-DSA), timestamp_rfc3161 (string), ltv_archive_ref (string) | Ambas firmas válidas, LTV activado |
| **EventoTipo** | nombre (string), epic_origen (string), aggregate_type (string) | Tipo registrado en catálogo de eventos |
| **TimestampRFC3339** | datetime (ISO 8601), timezone (UTC) | Formato válido, timezone UTC |
| **DataLineage_Origen** | epic (string), evento_id (UUID), timestamp (datetime) | Origen verificable en Event Store |
| **Compliance_Framework** | nombre (enum), version (string), controles (array) | Framework válido y vigente |
| **Anomalia_MLScore** | score (float 0-1), modelo_version (string), factores (JSONB) | Score calculado por modelo validado |
| **Retencion_Periodo** | anios (integer), archivado_frio (boolean), eliminacion_automatica (boolean) | Período según normativa aplicable |
| **ArchivoFrio_Manifest** | eventos_ids (array UUID), hash_manifest (SHA-512), ubicacion (string) | Hash verificable, ubicación válida |

### 3.3. Agregados

**Aggregate Root: EventoDominio**
- Representa un evento inmutable sellado criptográficamente.
- Valida que el hash anterior coincida con el hash del evento previo (cadena inmutable).
- Emite eventos de dominio firmados con PQC + LTV.
- Garantiza que una vez persistido, no puede ser modificado ni eliminado.
- Coordina con WORM Storage para inmutabilidad física.

**Invariantes del Aggregate:**
1. Todo evento debe tener hash SHA-512 válido calculado sobre payload + metadata.
2. El hash_anterior debe coincidir con el hash_actual del evento previo en la secuencia.
3. La firma híbrida PQC (Ed25519 + ML-DSA) debe ser válida y verificable.
4. El timestamp RFC 3161 debe estar certificado por TSA confiable.
5. LTV archive ref debe apuntar a archivo de validación a largo plazo.
6. Una vez persistido en WORM, el evento no puede ser modificado ni eliminado.
7. Los eventos de datos sensibles deben tener payload cifrado con AES-256-GCM.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: KIZUSHI Engine API
  description: Motor de Trazabilidad, Auditoría y Cumplimiento con Event Sourcing, PQC y AIOps
  version: 2.0.0

paths:
  /api/v2/eventos:
    post:
      summary: Registrar evento de dominio con sellado criptográfico
      operationId: registrarEvento
      tags: [Eventos]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarEventoDTO'
      responses:
        '201':
          description: Evento registrado con hash encadenado y firma PQC + LTV

  /api/v2/timelines/equinos/{equino_id}:
    get:
      summary: Consultar timeline inmutable de eventos del equino
      operationId: consultarTimeline
      tags: [Timeline]
      parameters:
        - name: equino_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: desde
          in: query
          schema:
            type: string
            format: date-time
        - name: hasta
          in: query
          schema:
            type: string
            format: date-time
      responses:
        '200':
          description: Timeline con verificación de integridad criptográfica

  /api/v2/replay:
    post:
      summary: Reconstruir estado histórico a partir de eventos
      operationId: replayEventos
      tags: [Replay]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ReplayDTO'
      responses:
        '200':
          description: Estado reconstruido en el punto temporal solicitado

  /api/v2/pasaportes-vida:
    post:
      summary: Generar Pasaporte de Vida como Verifiable Credential
      operationId: generarPasaporte
      tags: [Pasaporte]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GenerarPasaporteDTO'
      responses:
        '201':
          description: Pasaporte generado con firma PQC + LTV

  /api/v2/data-lineage/{dato_id}:
    get:
      summary: Consultar origen y transformaciones de un dato
      operationId: consultarLineage
      tags: [Lineage]
      parameters:
        - name: dato_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Data Lineage completo con trazabilidad

  /api/v2/reportes-auditoria:
    post:
      summary: Generar reporte de auditoría para organismo de control
      operationId: generarReporte
      tags: [Reportes]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GenerarReporteDTO'
      responses:
        '201':
          description: Reporte generado con datos agregados y firma PQC

  /api/v2/compliance/evaluar:
    post:
      summary: Evaluar cumplimiento normativo automatizado
      operationId: evaluarCompliance
      tags: [Compliance]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EvaluarComplianceDTO'
      responses:
        '200':
          description: Evaluación de cumplimiento con evidencias

  /api/v2/anomalias/detectar:
    post:
      summary: Ejecutar detección de anomalías con AIOps
      operationId: detectarAnomalias
      tags: [Anomalias]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DetectarAnomaliasDTO'
      responses:
        '200':
          description: Anomalías detectadas con ML score

components:
  schemas:
    RegistrarEventoDTO:
      type: object
      required: [tipo, aggregate_id, aggregate_type, epic_origen, payload, actor_id, tenant_id]
      properties:
        tipo:
          type: string
        aggregate_id:
          type: string
          format: uuid
        aggregate_type:
          type: string
        epic_origen:
          type: string
        payload:
          type: object
        actor_id:
          type: string
          format: uuid
        actor_tipo:
          type: string
        tenant_id:
          type: string
          format: uuid
        timestamp:
          type: string
          format: date-time

    ReplayDTO:
      type: object
      required: [aggregate_id, aggregate_type, fecha_objetivo]
      properties:
        aggregate_id:
          type: string
          format: uuid
        aggregate_type:
          type: string
        fecha_objetivo:
          type: string
          format: date-time

    GenerarPasaporteDTO:
      type: object
      required: [equino_id]
      properties:
        equino_id:
          type: string
          format: uuid
        incluir_historial_clinico:
          type: boolean
        incluir_rescates:
          type: boolean
        incluir_adopciones:
          type: boolean

    GenerarReporteDTO:
      type: object
      required: [tipo, periodo_inicio, periodo_fin]
      properties:
        tipo:
          type: string
          enum: [Regulatorio, Interno, Donante, Judicial]
        periodo_inicio:
          type: string
          format: date
        periodo_fin:
          type: string
          format: date
        filtros:
          type: object
          properties:
            tenant_id:
              type: string
              format: uuid
            epic_origen:
              type: string

    EvaluarComplianceDTO:
      type: object
      required: [framework, tenant_id]
      properties:
        framework:
          type: string
          enum: [GDPR, ISO27001, SOC2, NIST_PQC, Ley25326]
        tenant_id:
          type: string
          format: uuid

    DetectarAnomaliasDTO:
      type: object
      required: [periodo_analisis, tenant_id]
      properties:
        periodo_analisis:
          type: object
          properties:
            desde:
              type: string
              format: date-time
            hasta:
              type: string
              format: date-time
        tenant_id:
          type: string
          format: uuid
        tipos_anomalia:
          type: array
          items:
            type: string
            enum: [HashInconsistente, EventoFaltante, PatronSospechoso, AccesoAnómalo]
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **EventoRegistrado** | `{evento_id, tipo, aggregate_id, epic_origen, hash_actual}` | Evento de dominio sellado | Todos los motores (confirmación), AI Platform (entrenamiento) | SHA-512 + ML-DSA + LTV |
| **TimelineActualizado** | `{timeline_id, equino_id, nuevos_eventos_count}` | Timeline de equino actualizado | UMA (perfil 360°), OMOTE (transparencia) | SHA-512 + ML-DSA |
| **PasaporteEmitido** | `{pasaporte_id, equino_id, vc_id, url_publica}` | Pasaporte de Vida generado | NOTIFY (envío a propietario), OMOTE (publicación) | SHA-512 + ML-DSA + LTV |
| **AnomaliaDetectada** | `{anomalia_id, tipo, severidad, ml_score, eventos_relacionados}` | AIOps detecta anomalía | NOTIFY (alerta inmediata), HITO (si es cuenta), HOUSHI (si es legal) | SHA-512 + ML-DSA |
| **ComplianceEvaluado** | `{compliance_id, framework, control_id, estado, evidencia}` | Control de compliance evaluado | NOTIFY (alertas de no cumplimiento), Auditores | SHA-512 + ML-DSA |
| **AccessReviewCompletado** | `{review_id, actor_id, decision, accesos_modificados}` | Access review completado | HITO (ajustar permisos), SHUGO (revocar accesos) | SHA-512 + ML-DSA |
| **ArchivoFrioCreado** | `{archivo_id, eventos_count, ubicacion_storage, hash_manifest}` | Eventos archivados en frío | KIZUSHI (metadatos), Storage (recuperación) | SHA-512 + ML-DSA |
| **IntegridadVerificada** | `{verificacion_id, eventos_verificados, inconsistencias}` | Verificación de integridad completada | NOTIFY (si hay inconsistencias), Auditores | SHA-512 + ML-DSA |
| **PatronSospechosoDetectado** | `{patron_id, tipo_patron, eventos_relacionados, ml_score}` | ML detecta patrón sospechoso | HOUSHI (si es legal), HITO (si es cuenta), NOTIFY | SHA-512 + ML-DSA |
| **ReporteAuditoriaGenerado** | `{reporte_id, tipo, periodo, datos_agregados}` | Reporte de auditoría generado | OMOTE (publicación), Organismos de control | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml KIZUSHI_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor KIZUSHI v2.0

actor "Motor de Dominio\n(ej: VITA)" as Motor
participant "KIZUSHI Service" as KIZUSHI
participant "Hash Chain\n(SHA-512)" as Hash
participant "Crypto Module\n(Ed25519 + ML-DSA + LTV)" as Crypto
participant "WORM Storage" as WORM
participant "AI Platform\n(AIOps)" as AI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY

Motor -> KIZUSHI : 1. POST /eventos\n(RegistrarEventoDTO)
KIZUSHI -> Hash : 2. Calcula hash SHA-512\n(payload + metadata)
Hash --> KIZUSHI : 3. hash_actual generado
KIZUSHI -> KIZUSHI : 4. Valida hash_anterior\n(cadena inmutable)
KIZUSHI -> Crypto : 5. Firma evento\n(Ed25519 + ML-DSA + LTV)
Crypto --> KIZUSHI : 6. Firma híbrida PQC\ncon LTV activado
KIZUSHI -> WORM : 7. Persiste evento\n(inmutable permanente)
WORM --> KIZUSHI : 8. Confirmación WORM
KIZUSHI -> AI : 9. Analiza evento\n(detección de anomalías)
AI --> KIZUSHI : 10. Sin anomalías\n(o alerta si detecta)
KIZUSHI -> MQ : 11. Publica evento\n(EventoRegistrado)
MQ -> NOTIFY : 12. Notifica confirmación\nal motor origen
MQ -> AI : 13. Entrena modelos\ncon nuevo evento
KIZUSHI --> Motor : 14. Response 201\n(evento_id + hash + firma)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Evento de Dominio

```plantuml
@startuml KIZUSHI_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Ciclo de Vida del Evento (KIZUSHI) v2.0

[*] --> Recibido : "Evento recibido\nde motor de dominio"

Recibido --> Validando : "Validación de schema\ny hash anterior"
Validando --> Rechazado : "Schema inválido\no hash inconsistente"
Validando --> Firmado : "Hash SHA-512 calculado\nfirma PQC + LTV aplicada"

Firmado --> PersistidoWORM : "Evento almacenado\nen WORM Storage"
PersistidoWORM --> Correlacionado : "Correlación con eventos\nrelacionados completada"

Correlacionado --> Analizado : "AIOps analiza evento\n(detección de anomalías)"
Analizado --> ArchivadoFrio : "Política de retención\nejecutada (archivado)"
Analizado --> Activo : "Evento disponible\npara consultas y replay"

Activo --> Verificado : "Verificación periódica\nde integridad"
Verificado --> Activo : "Integridad confirmada\n(hash válido)"
Verificado --> AlertaIntegridad : "Inconsistencia detectada\n(hash no coincide)"

AlertaIntegridad --> Investigando : "Investigación forense\niniciada"
Investigando --> Resuelto : "Causa identificada\ny documentada"
Investigando --> Escalado : "Escalado a equipo\nde seguridad"

ArchivadoFrio --> Recuperado : "Solicitud de recuperación\n(evento necesario)"
Recuperado --> Activo : "Evento restaurado\na storage caliente"

Rechazado --> [*] : "Evento descartado\n(log de rechazo)"
Resuelto --> [*] : "Incidente cerrado\n(documentación)"
Escalado --> [*] : "Escalado a externo\n(forenses, legal)"

note right of Firmado
  Firma híbrida PQC
  Ed25519 + ML-DSA
  Long-Term Validation
  RFC 3126
end note

note right of PersistidoWORM
  Write Once, Read Many
  Inmutable permanente
  Ni admins pueden modificar
end note

note right of Analizado
  AIOps detecta anomalías
  ML identifica patrones
  Alertas automáticas
end note

note right of ArchivadoFrio
  Políticas de retención
  S3 Glacier / Azure Archive
  Eliminación automática
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **Recibido** | Validando | EventoRecibido | Schema válido, campos obligatorios presentes | — |
| **Validando** | Firmado | ValidacionExitosa | Hash anterior coincide, payload válido | Ed25519 + ML-DSA + LTV |
| **Validando** | Rechazado | ValidacionFallida | Hash inconsistente o schema inválido | — |
| **Firmado** | PersistidoWORM | FirmaExitosa | Firma PQC válida, LTV archive ref generado | Ed25519 + ML-DSA + LTV |
| **PersistidoWORM** | Correlacionado | PersistenciaConfirmada | WORM confirmation received | — |
| **Correlacionado** | Analizado | CorrelacionExitosa | Eventos relacionados identificados | — |
| **Analizado** | ArchivadoFrio | PoliticaRetencionAplica | Evento fuera de período caliente | — |
| **Analizado** | Activo | EventoDisponible | Evento en período caliente, accesible | — |
| **Activo** | Verificado | VerificacionPeriodica | Verificación de integridad programada | — |
| **Verificado** | Activo | IntegridadConfirmada | Hash coincide, cadena válida | — |
| **Verificado** | AlertaIntegridad | InconsistenciaDetectada | Hash no coincide o evento faltante | — |
| **AlertaIntegridad** | Investigando | AlertaConfirmada | Anomalía validada por AIOps | — |
| **Investigando** | Resuelto | CausaIdentificada | Investigación completada, causa documentada | — |
| **Investigando** | Escalado | EscalamientoRequerido | Complejidad forense o legal | — |
| **ArchivadoFrio** | Recuperado | SolicitudRecuperacion | Evento necesario para consulta o replay | — |
| **Recuperado** | Activo | RecuperacionExitosa | Evento restaurado a storage caliente | — |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición Validando -> Firmado con validación de cadena de hash
interface TransicionFirmadoContext {
  evento: {
    id: UUID;
    tipo: string;
    aggregate_id: UUID;
    aggregate_type: string;
    epic_origen: string;
    payload: JSONB;
    timestamp: datetime;
    actor_id: UUID;
    tenant_id: UUID;
  };
  hash_anterior: {
    evento_id: UUID;
    hash: string; // SHA-512
  };
  hash_actual_calculado: string; // SHA-512
  firma_pqc?: {
    clasica: string; // Ed25519
    pqc: string; // ML-DSA
    timestamp_rfc3161: string;
    ltv_archive_ref: string;
  };
}

function puedeFirmarEvento(evento: Evento, contexto: TransicionFirmadoContext): boolean {
  // Guarda 1: Hash anterior debe existir (excepto para primer evento)
  if (!contexto.hash_anterior?.hash && contexto.hash_anterior?.evento_id) {
    return false;
  }
  
  // Guarda 2: Hash actual debe coincidir con el calculado
  if (contexto.hash_actual_calculado !== calcularSHA512(evento)) {
    return false;
  }
  
  // Guarda 3: Firma PQC debe estar completa con LTV
  if (!contexto.firma_pqc?.clasica || !contexto.firma_pqc?.pqc) {
    return false;
  }
  
  if (!contexto.firma_pqc?.timestamp_rfc3161) {
    return false; // Timestamp certificado obligatorio
  }
  
  if (!contexto.firma_pqc?.ltv_archive_ref) {
    return false; // LTV archive ref obligatorio para validez 20+ años
  }
  
  // Guarda 4: Payload debe ser válido según schema del tipo de evento
  if (!validarSchema(evento.tipo, evento.payload)) {
    return false;
  }
  
  // Guarda 5: Actor debe tener permisos para generar este tipo de evento
  if (!verificarPermisosActor(evento.actor_id, evento.tipo)) {
    return false;
  }
  
  return true;
}
```

---

## 6. Integración con SHUGO IAM

### 6.1. Modelo de Integración

```plantuml
@startuml KIZUSHI_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración KIZUSHI ↔ SHUGO IAM v2.0

package "HAYATE - KIZUSHI Engine" {
    rectangle "KIZUSHI Service" as KIZUSHI
    rectangle "Evento Aggregate" as Evento
    rectangle "AIOps Module\n(Detección de Anomalías)" as AIOps
    rectangle "Crypto Module\n(Ed25519 + ML-DSA + LTV)" as Crypto
    rectangle "WORM Storage" as WORM
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
KIZUSHI --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> KIZUSHI : "2. Token válido + claims"

' Flujo de autorización (altamente restringido)
KIZUSHI --> TORII : "3. Evalúa permiso\n(ej: 'evento:leer', 'evento:escribir')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: auditor → tenant)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> KIZUSHI : "6. Decisión de acceso"

' Flujo de correlación de logs de identidad
SHUGO --> KIZUSHI : "7. Envía logs de identidad\n(login, token, MFA)"
KIZUSHI --> KIZUSHI : "8. Correlaciona con eventos\nde dominio HAYATE"

' Flujo de firma PQC + LTV
KIZUSHI --> Crypto : "9. Solicita firma\nhíbrida PQC + LTV"
Crypto --> Crypto : "10. Firma con\nEd25519 + ML-DSA\n+ LTV archive"
Crypto --> KIZUSHI : "11. Firma híbrida con LTV"

' Flujo de persistencia WORM
KIZUSHI --> WORM : "12. Persiste evento\n(inmutable permanente)"
WORM --> KIZUSHI : "13. Confirmación WORM"

' Flujo de AIOps
KIZUSHI --> AIOps : "14. Analiza evento\n(detección de anomalías)"
AIOps --> KIZUSHI : "15. Anomalía detectada\n(o sin anomalías)"

@enduml
```

### 6.2. Roles y Permisos en KIZUSHI

| Rol SHUGO | Permisos en KIZUSHI | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Auditor_Sistema** | Lectura completa de eventos, timelines, reportes | Global | OIDC + ReBAC |
| **Auditor_Externo** | Lectura de eventos de tenant asignado | Tenant asignado | OIDC + JIT + WORM |
| **Admin_Sistema** | Lectura de eventos, gestión de políticas de retención | Tenant propio | OIDC + ABAC |
| **Oficial_Compliance** | Evaluación de compliance, generación de reportes | Global | OIDC + ABAC |
| **Forense_Digital** | Lectura completa, replay de eventos, análisis de anomalías | Global | OIDC + Confidential Computing |
| **Regulador (SENASA, etc.)** | Lectura de reportes regulatorios | Global (regulatorio) | OIDC + ABAC |
| **AI_Platform** | Lectura de eventos para entrenamiento de modelos | Global | OIDC + Service Account |
| **Motor_Dominio** | Escritura de eventos, lectura de eventos propios | Tenant propio | OIDC + Service Account |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.eventos:leer`, `hayate.eventos:escribir`, `hayate.reportes:generar`, `hayate.compliance:evaluar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `auditor:tipo:id → tenant:tipo:id` con relación `puede_auditar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `rol == 'Auditor_Sistema' OR rol == 'Admin_Sistema'`

**Correlación de Logs de Identidad:**
- SHUGO envía logs de autenticación y autorización a KIZUSHI
- KIZUSHI correlaciona logs de identidad con eventos de dominio
- Ejemplo: `login(veterinario_X) → prescribe(medicamento_Y) → administra(enfermero_Z)`

**WORM Storage:**
- Tecnología: AWS S3 Object Lock o Azure Immutable Storage
- Política: Retención permanente para eventos críticos, retención configurable para eventos operativos
- Acceso: Solo lectura después de persistencia, ni admins pueden modificar

**LTV (Long-Term Validation):**
- Estándar: RFC 3126
- Implementación: Archivos de validación almacenados en infraestructura separada con redundancia geográfica
- Período: 20+ años de validez criptográfica garantizada
- Actualización: Renovación periódica de certificados de validación

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Escritura de Eventos** | Partitioning por tenant + shard | PostgreSQL partitioned tables, sharding horizontal |
| **Lectura de Timelines** | Read models materializados | Elasticsearch para búsquedas, PostgreSQL para queries específicas |
| **WORM Storage** | Object storage inmutable | AWS S3 Object Lock, Azure Immutable Storage |
| **Archivado en Frío** | Tiered storage | S3 Glacier, Azure Archive Storage |
| **AIOps** | Model serving escalable | TensorFlow Serving, streaming analytics |
| **Correlación de Eventos** | Event streaming | Apache Kafka, event correlation engine |
| **Caché** | Multi-layer caching | Redis para timelines frecuentes, CDN para pasaportes |
| **Replay de Eventos** | CQRS con read models separados | Command side optimizado para escritura, Query side para replay |
| **Compliance Engine** | Rule engine escalable | Drools, custom rule engine |
| **ZKP Generation** | Off-chain computation | Generación de ZKP en cliente, verificación en servidor |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (registro de evento)** | < 50ms (con sellado criptográfico) | Prometheus + Grafana |
| **Latencia p95 (consulta de timeline)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (firma PQC + LTV)** | < 100ms | Application metrics |
| **Latencia p95 (verificación de integridad)** | < 200ms | Application metrics |
| **Throughput de eventos** | 10,000 eventos/segundo | Load testing (k6) |
| **Disponibilidad** | 99.99% uptime (crítico para auditoría) | Uptime monitoring |
| **WORM write latency** | < 500ms | Storage metrics |
| **LTV archive retrieval** | < 5s | Archive metrics |
| **AIOps detection latency** | < 1s por evento | AI metrics |
| **Replay de eventos (1 año)** | < 30s | Application metrics |
| **Generación de Pasaporte VC** | < 5s (PDF firmado PQC + LTV) | Application metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Eventos por segundo** | 1,000 | 50,000 | Capacidad de ingestión |
| **Eventos almacenados (caliente)** | 100M | 5B | Storage caliente (1 año) |
| **Eventos archivados (frío)** | Ilimitado | Ilimitado | S3 Glacier / Azure Archive |
| **Timelines de equinos** | 100,000 | 5M | Capacidad de consulta |
| **Pasaportes de Vida emitidos** | 10,000 | 500,000 | Costo de firma PQC + LTV |
| **Reportes de auditoría/mes** | 100 | 5,000 | Capacidad de generación |
| **Access reviews/mes** | 1,000 | 50,000 | Capacidad de gestión |
| **Anomalías detectadas/día** | 10,000 | 500,000 | Capacidad de AIOps |
| **Consultas API por minuto** | 10,000 | 500,000 | Rate limiting por tenant |
| **WORM storage por tenant** | 100 TB | 5 PB | Almacenamiento inmutable |

---

## 8. ADRs del Motor

### 8.1. ADR-KIZ-001: Event Sourcing con Hash SHA-512 Encadenado

- **Estado**: Aceptado
- **Contexto**: Necesidad de trazabilidad inmutable para auditoría legal y forense, resistente a ataques cuánticos
- **Decisión**: Usar Event Sourcing con hash SHA-512 encadenado (cada evento incluye hash del evento anterior) en lugar de SHA-256
- **Consecuencias**:
  - ✅ Auditabilidad completa con cadena inmutable
  - ✅ Resistencia a Grover's algorithm (SHA-512 mantiene 256-bit security post-quantum)
  - ✅ Replay temporal para reconstrucción de estado
  - ⚠️ Hashes más grandes (512-bit vs 256-bit)
  - ⚠️ Complejidad de implementación de cadena de hash
  - ⚠️ Validación de integridad requiere recorrer cadena completa

### 8.2. ADR-KIZ-002: Firmas Híbridas PQC con Long-Term Validation (LTV)

- **Estado**: Aceptado
- **Contexto**: Documentos legales deben mantener validez criptográfica por 20+ años, más allá de la vida útil de algoritmos actuales
- **Decisión**: Implementar firmas híbridas (Ed25519 + ML-DSA) con LTV (RFC 3126) y archivos de validación a largo plazo
- **Consecuencias**:
  - ✅ Validez legal garantizada por 20+ años
  - ✅ Resistencia a ruptura de algoritmos clásicos (Ed25519) y cuánticos (ML-DSA)
  - ✅ Cumplimiento de normativas de documentos legales a largo plazo
  - ⚠️ Firmas más grandes (~2.4KB Dilithium3 + ~256B Ed25519)
  - ⚠️ Costo adicional de almacenamiento LTV
  - ⚠️ Complejidad de gestión de archivos de validación

### 8.3. ADR-KIZ-003: WORM Storage para Inmutabilidad Absoluta

- **Estado**: Aceptado
- **Contexto**: Los eventos de auditoría deben ser inmutables para garantizar integridad legal y forense
- **Decisión**: Almacenar eventos en WORM (Write Once, Read Many) storage con bloqueo de modificación/eliminación
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de almacenamiento
  - ✅ Cumplimiento de normativas de retención legal
  - ✅ Prevención de alteración fraudulenta de eventos
  - ⚠️ No se pueden corregir errores (solo agregar eventos de enmienda)
  - ⚠️ Costo de almacenamiento WORM (más alto que storage estándar)
  - ⚠️ Requiere proceso de retención bien definido

### 8.4. ADR-KIZ-004: AIOps para Detección Proactiva de Anomalías

- **Estado**: Aceptado
- **Contexto**: La detección reactiva de anomalías es insuficiente para prevenir incidentes de seguridad y compliance
- **Decisión**: Implementar AIOps con ML para detección proactiva de anomalías en eventos (hashes inconsistentes, patrones sospechosos, accesos anómalos)
- **Consecuencias**:
  - ✅ Detección temprana de incidentes de seguridad
  - ✅ Prevención proactiva de violaciones de compliance
  - ✅ Reducción de tiempo de investigación forense
  - ⚠️ Requiere dataset de eventos normales/anómalos para entrenamiento
  - ⚠️ Falsos positivos pueden generar fatiga de alertas
  - ⚠️ Complejidad de modelos ML para diferentes tipos de anomalías

### 8.5. ADR-KIZ-005: Correlación de Eventos Multi-EPIC y Multi-Sistema

- **Estado**: Aceptado
- **Contexto**: Los eventos de dominio HAYATE y los logs de identidad SHUGO están dispersos en diferentes sistemas
- **Decisión**: Implementar motor de correlación que unifica eventos de todos los EPICs y logs de SHUGO para visión 360°
- **Consecuencias**:
  - ✅ Visión unificada de actividades de usuarios y equinos
  - ✅ Detección de patrones complejos (ej: login sospechoso + cambio de estado de equino)
  - ✅ Investigaciones forenses más eficientes
  - ⚠️ Complejidad de correlación en tiempo real
  - ⚠️ Volumen de datos a correlacionar (requiere streaming)
  - ⚠️ Privacidad de datos (mitigado con ZKP y cifrado)

### 8.6. ADR-KIZ-006: Archivado Inteligente en Frío con Políticas de Retención

- **Estado**: Aceptado
- **Contexto**: No todos los eventos necesitan estar en storage caliente; algunos pueden archivarse en frío según políticas de retención
- **Decisión**: Implementar archivado automático en frío (S3 Glacier, Azure Archive) basado en políticas de retención configurables por tipo de evento
- **Consecuencias**:
  - ✅ Reducción de costos de almacenamiento
  - ✅ Cumplimiento de normativas de retención (GDPR, Ley 25.326)
  - ✅ Recuperación bajo demanda cuando sea necesario
  - ⚠️ Latencia de recuperación de eventos archivados (minutos a horas)
  - ⚠️ Complejidad de gestión de políticas de retención
  - ⚠️ Legal Hold debe prevenir archivado/eliminación de eventos en casos activos

### 8.7. ADR-KIZ-007: Pasaporte de Vida como Verifiable Credential con PQC + LTV

- **Estado**: Aceptado
- **Contexto**: El Pasaporte de Vida debe ser verificable por terceros (SENASA, jueces, adoptantes) y mantener validez legal por 20+ años
- **Decisión**: Emitir Pasaporte de Vida como W3C Verifiable Credential con firma híbrida PQC (Ed25519 + ML-DSA) y LTV (RFC 3126)
- **Consecuencias**:
  - ✅ Verificación criptográfica por terceros sin contactar a HAYATE
  - ✅ Integridad del documento garantizada por 20+ años
  - ✅ Interoperabilidad global (estándar W3C)
  - ⚠️ Requiere gestión de DIDs y VC issuance
  - ⚠️ Firmas más grandes (~2.4KB Dilithium3)
  - ⚠️ Dependencia de autoridades de certificación PQC

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 12 README** | `12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/00_README.md` | Índice del EPIC |
| **Domain Model** | `12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Event Sourcing and Immutability Model** | `12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/02_KIZ_Event_Sourcing_and_Immutability_Model.md` | Modelo de Event Sourcing |
| **Business Rules** | `12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/03_Business_Rules_Catalog.md` | Reglas BR-KIZ-XXX |
| **Cryptographic Sealing Standards** | `12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/04_Cryptographic_Sealing_Standards.md` | Estándares de sellado criptográfico |
| **Data Dictionary** | `12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Anomaly Detection Strategy** | `12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/11_Anomaly_Detection_Strategy.md` | Estrategia de detección de anomalías |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor KIZUSHI

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **KIZ-01** | Registrar Eventos de Dominio con Sellado Criptográfico | 🔴 Sí | SHA-512, Ed25519 + ML-DSA, LTV, WORM |
| **KIZ-02** | Consultar Timeline Inmutable de Eventos | 🔴 Sí | Event Sourcing, verificación de integridad |
| **KIZ-03** | Replay de Eventos y Reconstrucción de Estado | 🔴 Sí | CQRS, read models |
| **KIZ-04** | Gestionar Retención y Archivado de Logs (WORM Storage) | 🔴 Sí | S3 Glacier, políticas de retención |
| **KIZ-05** | Consolidar Historial Completo del Equino (Timeline 360°) | 🔴 Sí | Correlación multi-EPIC |
| **KIZ-06** | Generar Pasaporte de Vida Certificado con Firma Digital | 🔴 Sí | W3C VC, PQC, LTV |
| **KIZ-07** | Gestionar Data Lineage (Origen de cada Dato) | 🔴 Sí | Graph DB, metadata |
| **KIZ-08** | Trazar Cambios en Datos Sensibles con Justificación | 🔴 Sí | Audit trail, cifrado |
| **KIZ-09** | Generar Reportes de Auditoría para Organismos de Control | 🔴 Sí | Automated reporting |
| **KIZ-10** | Gestionar Cumplimiento Normativo Automatizado | 🔴 Sí | Compliance engine |
| **KIZ-11** | Ejecutar Access Reviews Transversales del Sistema | 🔴 Sí | Workflows automatizados |
| **KIZ-12** | Exportar Historial del Equino (Portabilidad de Datos) | 🔴 Sí | W3C VC, FHIR |
| **KIZ-13** | Detectar Anomalías y Patrones Sospechosos en Logs | 🔴 Sí | AIOps, ML Anomaly Detection |
| **KIZ-14** | Gestionar Alertas de Integridad del Sistema | 🔴 Sí | Real-time monitoring |
| **KIZ-15** | Correlacionar Eventos Multi-EPIC y Multi-Sistema | 🔴 Sí | Event correlation engine |

### 9.3. Motores Relacionados

| Motor | Relación con KIZUSHI | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **UMA** | Envía eventos de identidad del equino | Event (EquinoRegistrado, EstadoVitalCambiado) | PQC, LTV |
| **VITA** | Envía eventos clínicos | Event (PrescripcionEmitida, CertificadoEmitido) | PQC, LTV |
| **RESCUE** | Envía eventos de rescate | Event (RescateEnCampo, EvidenciaCargada) | PQC, LTV |
| **KAIFUKU** | Envía eventos de rehabilitación | Event (PlanCreado, CertificadoEmitido) | PQC, LTV |
| **SHŪTEN** | Envía eventos de transición | Event (PlanTransicionCreado, CertificadoRetiroEmitido) | PQC, LTV |
| **MATCH** | Envía eventos de adopción | Event (ContratoFirmado, AdopcionExitosa) | PQC, LTV |
| **MEMORIA** | Envía eventos de fallecimiento | Event (CertificadoDefuncionRegistrado, ExpedienteSellado) | PQC, LTV |
| **TENPO** | Envía eventos de instalaciones | Event (TrasladoIniciado, MantenimientoPredictivo) | PQC |
| **HITO** | Envía eventos de actores humanos | Event (ActorProvisionado, ConsentimientoRegistrado) | PQC, LTV |
| **HOUSHI** | Envía eventos legales | Event (DenunciaRadicada, SentenciaRegistrada) | PQC, LTV |
| **OMOTE** | Envía eventos de portal público | Event (DonacionRecibida, PerfilPublicado) | PQC |
| **TSUNAGU** | Envía eventos de integraciones | Event (IntegracionEjecutada) | PQC |
| **KIDŌ** | Envía eventos offline sincronizados | Event (SincronizacionOfflineCompletada) | PQC |
| **SHUGO IAM** | Envía logs de identidad y auth | Event (LoginExitoso, TokenGenerado) | PQC |
| **AI Platform** | Recibe eventos para entrenamiento de modelos AIOps | Event streaming | ML |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor KIZUSHI |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de hash SHA-512 encadenado (en lugar de SHA-256) para resistencia a Grover's algorithm, firmas híbridas PQC (Ed25519 + ML-DSA) con Long-Term Validation (LTV RFC 3126) para validez legal 20+ años, WORM Storage para inmutabilidad absoluta, AIOps para detección proactiva de anomalías, correlación de eventos multi-EPIC y multi-sistema (HAYATE + SHUGO), archivado inteligente en frío con políticas de retención, Pasaporte de Vida como Verifiable Credential con PQC + LTV, compliance automatizado (GDPR, ISO 27001, SOC 2, NIST PQC), access reviews transversales, portabilidad de datos con exportación estándar, replay de eventos para reconstrucción de estado histórico, Data Lineage para trazabilidad del origen de cada dato. Actualización de API a v2, nuevos eventos de dominio (10 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/03_Business_Rules_Catalog.md`)
- **Anexo C:** Modelo de Event Sourcing e Inmutabilidad (`12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/02_KIZ_Event_Sourcing_and_Immutability_Model.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos y LTV (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estrategia de detección de anomalías (`12_EPIC_Trazabilidad_Auditoria_y_Cumplimiento/11_Anomaly_Detection_Strategy.md`)
- **Anexo H:** RFC 3126 - Long-Term Validation (`https://tools.ietf.org/html/rfc3126`)
- **Anexo I:** W3C Verifiable Credentials Data Model (`https://www.w3.org/TR/vc-data-model-2.0/`)

---

<div align="center">
<i>記録士 — "Archivista / Maestro del Registro" — El sistema nervioso central de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>