# HITO Engine Architecture — Motor de Actores Humanos y Vinculación con SHUGO

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** HITO (人) — Persona / Ser Humano  
> **EPIC:** 10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, CISO, DPO, auditores de compliance y de identidad  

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

### 1.1. ¿Qué es el Motor HITO?

**HITO (人)** es el motor de **Gestión de Actores Humanos y Vinculación con SHUGO** de HAYATE. Es el **puente crítico entre la identidad técnica (SHUGO IAM) y las personas reales** que hacen que el sistema funcione: staff, voluntarios, veterinarios, adoptantes, donantes, padrinos, autoridades y expertos externos. HITO gestiona el ciclo de vida completo del actor humano, sus consentimientos legales, sus competencias verificadas, sus accesos temporales y su trazabilidad inmutable, incorporando tecnologías de vanguardia como **Zero-Knowledge Proofs para privacidad de consentimientos**, **acceso Just-in-Time (JIT) con workflows de aprobación**, **break-glass con auditoría reforzada**, **access reviews periódicos automatizados**, **KYC/KYB con verificación de antecedentes**, **detección de riesgo en cuentas con ML**, **criptografía post-cuántica** para documentos legales de consentimiento y **Confidential Computing** para datos sensibles de actores.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Provisioning y Vinculación con SHUGO** | Creación de identidad SHUGO y mapeo a HITO | 🔴 Crítica | OIDC, SCIM, hybrid KEM |
| **Ciclo de Vida del Actor** | Candidato → Activo → Suspendido → Alumni | 🔴 Crítica | Event Sourcing, PQC |
| **Gestión de Consentimientos** | Registro inmutable de consentimientos con ZKP | 🔴 Crítica | ZKP, PQC, WORM |
| **Asignación de Roles y Permisos Granulares** | RBAC + ABAC + ReBAC | 🔴 Crítica | SHUGO IAM, KIZUNA |
| **Solicitudes de Acceso JIT** | Acceso temporal con aprobación workflow | 🔴 Crítica | Workflows, expiración automática |
| **Break-Glass Access** | Acceso de emergencia con auditoría reforzada | 🔴 Crítica | PQC, alertas automáticas |
| **Revocación Inmediata y Offboarding** | Kill switch transaccional | 🔴 Crítica | Transacciones atómicas |
| **Detección de Riesgo en Cuentas** | ML para comportamientos anómalos | 🔴 Crítica | ML Anomaly Detection |
| **Gestión de Competencias y Certificaciones** | Habilidades verificadas con vencimiento | 🔴 Crítica | OCR, verificación automática |
| **Verificación de Antecedentes (KYC/KYB)** | Validación de identidad y antecedentes | 🔴 Crítica | APIs externas, ML |
| **Disponibilidad y Asignación de Turnos** | Calendario de disponibilidad | 🟡 Alta | Integración RESCUE |
| **Perfil de Donantes con Tiering** | Segmentación y comunicación | 🟡 Alta | CRM integration |
| **Workflow de Verificación de Adoptantes** | Estado de verificación consumible por MATCH | 🔴 Crítica | Integración MATCH |
| **Acceso Temporal de Expertos Externos** | Cuentas efímeras para peritos, jueces | 🔴 Crítica | JIT, expiración automática |
| **Access Reviews Periódicos** | Revisión de accesos cada X meses | 🔴 Crítica | Workflows automatizados |
| **Auditoría Inmutable de Acciones** | Trazabilidad completa con KIZUSHI | 🔴 Crítica | KIZUSHI, PQC, WORM |

### 1.3. Principios de Diseño

1. **Separación de Identidad y Dominio**: SHUGO gestiona "quién eres"; HITO gestiona "qué puedes hacer aquí, con qué competencias, bajo qué consentimientos".
2. **Consentimiento Inmutable y Revocable**: Todo consentimiento se registra con ZKP y puede revocarse en cualquier momento.
3. **Mínimo Privilegio Dinámico**: Los accesos se otorgan por tiempo limitado y se revisan periódicamente.
4. **Kill Switch Transaccional**: El offboarding de emergencia revoca todos los accesos en una sola transacción atómica.
5. **Auditoría Reforzada para Break-Glass**: Todo acceso de emergencia se audita con firma PQC y revisión obligatoria en 24h.
6. **Privacidad por Diseño**: Los datos personales se cifran con PQC y se procesan en Confidential Computing cuando es necesario.
7. **IA Responsable en Detección de Riesgo**: ML detecta anomalías pero no toma decisiones automáticas de bloqueo sin revisión humana.
8. **Cumplimiento Normativo Nativo**: GDPR, Ley 25.326, LGPD, CCPA integrados desde el diseño.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor HITO

**HITO es dueño de:**
- Ciclo de vida del actor humano (Candidato → Activo → Suspendido → Alumni)
- Consentimientos legales (comunicaciones, uso de imagen, tratamiento de datos)
- Competencias y certificaciones verificadas
- Solicitudes de acceso JIT y break-glass
- Access reviews periódicos
- Detección de riesgo en cuentas (anomalías)
- Verificación de antecedentes (KYC/KYB)
- Disponibilidad y turnos de staff/voluntarios
- Perfiles de donantes con tiering
- Workflow de verificación de adoptantes
- Acceso temporal de expertos externos
- Auditoría inmutable de acciones humanas

**HITO NO es dueño de:**
- Identidad técnica base (→ SHUGO IAM)
- Control de acceso lógico (→ SHUGO IAM, TORII + KIZUNA)
- Control de acceso físico (→ TENPO)
- Historial clínico del actor (→ VITA, si es veterinario)
- Expedientes judiciales del actor (→ HOUSHI)
- Donaciones y transacciones financieras (→ OMOTE)
- Trazabilidad de eventos del sistema (→ KIZUSHI)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Identidad técnica vs. dominio humano** | SHUGO IAM | **SHUGO gestiona** identidad base (autenticación, tokens, MFA); **HITO gestiona** dominio (roles HAYATE, competencias, consentimientos). Contrato: `ActorProvisionado` → `IdentidadSHUGOCreada`. |
| **Verificación de adoptante vs. proceso de adopción** | MATCH (MAT-05) | **HITO gestiona** la infraestructura de KYC, carga de documentos y cambio de estado a "Verificado"; **MATCH consume** ese estado para permitir postulaciones. |
| **Acceso físico a zonas vs. roles lógicos** | TENPO (TEN-14) | **HITO gestiona** el rol y el permiso lógico en SHUGO; **TENPO mapea** ese rol de SHUGO a la cerradura electrónica o protocolo de la zona física. |
| **Acceso clínico de vet. externo vs. historia clínica** | VITA (VIT-22) | **HITO gestiona** el flujo de solicitud, aprobación y expiración del acceso JIT; **VITA define** qué datos clínicos son visibles bajo ese acceso. |
| **Detección de riesgo en cuentas vs. anomalías del sistema** | KIZUSHI (KIZ-13) | **HITO detecta** anomalías en **cuentas de usuario** (logins sospechosos, cambios de permisos); **KIZUSHI detecta** anomalías en **eventos del sistema** (cambios en expedientes cerrados). |
| **Consentimiento de donante vs. donación** | OMOTE (OMO-18) | **HITO gestiona** el consentimiento legal (qué puede hacer OMOTE con los datos); **OMOTE ejecuta** las comunicaciones según consentimiento. |
| **Competencias de rescatista vs. operativo de rescate** | RESCUE (RES-02) | **HITO gestiona** las competencias verificadas; **RESCUE consulta** para asignar operativos según habilidades requeridas. |
| **Access reviews vs. auditoría del sistema** | KIZUSHI (KIZ-11) | **HITO ejecuta** access reviews (quién tiene acceso a qué); **KIZUSHI audita** las acciones realizadas con esos accesos. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml HITO_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor HITO — HAYATE (疾風) v2.0

package "Motor HITO (Límites del Motor)" {
    rectangle "Ciclo de Vida del Actor\n(Candidato → Activo → Suspendido → Alumni)" as CicloVida
    rectangle "Consentimientos Legales\n(ZKP + PQC + WORM)" as Consentimientos
    rectangle "Competencias y Certificaciones\n(Verificación automática)" as Competencias
    rectangle "Acceso JIT\n(Workflows + Expiración)" as JIT
    rectangle "Break-Glass Access\n(Auditoría reforzada)" as BreakGlass
    rectangle "Offboarding de Emergencia\n(Kill Switch transaccional)" as Offboarding
    rectangle "Detección de Riesgo\n(ML Anomaly Detection)" as Riesgo
    rectangle "KYC/KYB\n(Verificación de antecedentes)" as KYC
    rectangle "Access Reviews\n(Periódicos automatizados)" as AccessReviews
    rectangle "Auditoría Inmutable\n(KIZUSHI + PQC)" as Auditoria
}

package "Motores Externos (Fuera de HITO)" {
    rectangle "SHUGO IAM\n(Identidad técnica)" as SHUGO
    rectangle "UMA\n(Identidad del Equino)" as UMA
    rectangle "VITA\n(Historia Clínica)" as VITA
    rectangle "RESCUE\n(Operativos)" as RESCUE
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "TENPO\n(Instalaciones)" as TENPO
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "HOUSHI\n(Legal)" as HOUSHI
    rectangle "KIZUSHI\n(Auditoría)" as KIZUSHI
    rectangle "AI Platform\n(ML Risk Detection)" as AI
}

' Relaciones
SHUGO --> HITO : "Proporciona identidad\ntécnica base"
HITO --> SHUGO : "Solicita provisioning\nde identidad"
UMA --> HITO : "Consulta propietario\ndel equino"
HITO --> UMA : "Notifica cambio\nde propietario"
VITA --> HITO : "Solicita acceso JIT\npara vet. externo"
HITO --> VITA : "Otorga acceso temporal\ncon expiración"
RESCUE --> HITO : "Consulta competencias\nde rescatistas"
HITO --> RESCUE : "Confirma habilidades\nverificadas"
MATCH --> HITO : "Consulta estado\nde adoptante verificado"
HITO --> MATCH : "Confirma verificación\nKYC/KYB completada"
TENPO --> HITO : "Solicita mapeo de rol\na acceso físico"
HITO --> TENPO : "Proporciona rol SHUGO\npara control de acceso"
OMOTE --> HITO : "Consulta consentimiento\nde donante"
HITO --> OMOTE : "Confirma consentimiento\nválido para comunicación"
HOUSHI --> HITO : "Solicita acceso JIT\npara perito/juez"
HITO --> HOUSHI : "Otorga acceso temporal\na expediente legal"
KIZUSHI --> HITO : "Sella eventos\ncon firma PQC"
AI --> HITO : "Detecta anomalías\nen cuentas de usuario"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml HITO_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor HITO (Actores Humanos) v2.0

entity "ActorHumano" as Actor {
    * id: UUID
    * shugo_identity_id: string (DID)
    --
    tipo: enum(Staff, Voluntario, Veterinario, Adoptante, Donante, Padrino, Autoridad, ExpertoExterno)
    estado: enum(Candidato, Activo, Suspendido, Alumni)
    nombre: string
    email: string
    telefono: string
    fecha_alta: datetime
    fecha_baja: datetime
    tenant_id: UUID
    firma_pqc: JSONB
}

entity "Consentimiento" as Consentimiento {
    * id: UUID
    --
    actor_id: UUID
    tipo: enum(Comunicaciones, UsoImagen, TratamientoDatos, EntrenamientoIA, Terceros)
    version_documento: string
    contenido: text
    otorgado: boolean
    fecha_otorgamiento: datetime
    fecha_revocacion: datetime
    zkp_proof: string (Zero-Knowledge Proof)
    firma_pqc: JSONB (Ed25519 + ML-DSA)
    ltv_enabled: boolean
}

entity "Competencia" as Competencia {
    * id: UUID
    --
    actor_id: UUID
    tipo: enum(Habilidad, Certificacion, Idioma, Especialidad)
    nombre: string
    nivel: integer (1-5)
    fecha_obtencion: date
    fecha_vencimiento: date
    documento_verificado: string (URL con hash)
    organismo_emisor: string
    verificado: boolean
    verificado_por: UUID
    fecha_verificacion: datetime
}

entity "SolicitudJIT" as SolicitudJIT {
    * id: UUID
    --
    actor_id: UUID
    recurso_solicitado: string (tipo:id)
    permisos_solicitados: JSONB
    motivo: text
    duracion_horas: integer
    aprobador_id: UUID
    estado: enum(Pendiente, Aprobado, Rechazado, Expirado, Revocado)
    fecha_solicitud: datetime
    fecha_aprobacion: datetime
    fecha_expiracion: datetime
    firma_pqc: JSONB
}

entity "AccesoBreakGlass" as BreakGlass {
    * id: UUID
    --
    actor_id: UUID
    recurso_accedido: string
    motivo_emergencia: text
    fecha_acceso: datetime
    duracion_minutos: integer
    revision_obligatoria: boolean
    revision_completada: boolean
    revisor_id: UUID
    fecha_revision: datetime
    firma_pqc: JSONB
}

entity "AccessReview" as AccessReview {
    * id: UUID
    --
    actor_id: UUID
    revisor_id: UUID
    fecha_programada: date
    fecha_realizada: date
    accesos_revisados: JSONB
    decision: enum(Mantener, Modificar, Revocar)
    justificacion: text
    firma_pqc: JSONB
}

entity "VerificacionKYC" as KYC {
    * id: UUID
    --
    actor_id: UUID
    tipo: enum(KYC, KYB)
    documento_identidad: string (URL con hash)
    verificacion_automatica: boolean
    verificacion_manual: boolean
    resultado: enum(Aprobado, Rechazado, Pendiente)
    motivo_rechazo: text
    verificado_por: UUID
    fecha_verificacion: datetime
    firma_pqc: JSONB
}

entity "AlertaRiesgo" as Alerta {
    * id: UUID
    --
    actor_id: UUID
    tipo: enum(LoginSospechoso, CambioPermisosMasivo, AccesoFueraHorario, PatternAnómalo)
    severidad: enum(Bajo, Medio, Alto, Critico)
    descripcion: text
    ml_score: float
    fecha_deteccion: datetime
    accion_tomada: string
    resuelta: boolean
    resuelta_por: UUID
}

entity "Disponibilidad" as Disponibilidad {
    * id: UUID
    --
    actor_id: UUID
    fecha: date
    horario_inicio: time
    horario_fin: time
    zona_asignada: UUID
    tipo_servicio: enum(Rescate, Cuidado, Veterinario, Administrativo)
}

entity "TierDonante" as Tier {
    * id: UUID
    --
    actor_id: UUID
    nivel: enum(Bronce, Plata, Oro, Platino)
    monto_total_aportado: decimal
    moneda: string
    fecha_ultimo_aporte: datetime
    beneficios: JSONB
}

' Relaciones
Actor ||--o{ Consentimiento : "otorga"
Actor ||--o{ Competencia : "posee"
Actor ||--o{ SolicitudJIT : "solicita"
Actor ||--o{ AccesoBreakGlass : "ejecuta"
Actor ||--o{ AccessReview : "somete a"
Actor ||--o| VerificacionKYC : "completa"
Actor ||--o{ AlertaRiesgo : "genera"
Actor ||--o{ Disponibilidad : "registra"
Actor ||--o| TierDonante : "alcanza"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **DID** | method (string), id (string) | Formato W3C: `did:method:id` |
| **ZKP_Consentimiento** | proof (string), statement (string), timestamp (datetime) | Prueba válida sin revelar datos personales |
| **FirmaHibridaPQC_LTV** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161), ltv_archive_ref | Validez 20+ años garantizada |
| **Competencia_Vencimiento** | fecha_obtencion, fecha_vencimiento, dias_restantes | fecha_vencimiento > fecha_obtencion |
| **JIT_Duracion** | horas_solicitadas, fecha_inicio, fecha_expiracion | duracion_maxima <= 72h (política) |
| **BreakGlass_Revision** | fecha_acceso, fecha_revision_obligatoria, revisor_id | revision dentro de 24h |
| **KYC_Resultado** | resultado (enum), motivo_rechazo, verificado_por | Rechazo requiere motivo documentado |
| **Riesgo_MLScore** | score (0-1), factores (JSONB), modelo_version | Score > 0.8 activa alerta crítica |
| **Tier_Nivel** | nivel (enum), monto_total, beneficios | Monto umbral por nivel configurado |

### 3.3. Agregados

**Aggregate Root: ActorHumano**
- Controla el ciclo de vida completo del actor humano.
- Valida que todos los consentimientos estén vigentes antes de otorgar accesos.
- Emite eventos de dominio firmados con PQC.
- Coordina con SHUGO IAM para provisioning y revocación de identidad técnica.
- Garantiza que el offboarding de emergencia sea transaccional (kill switch).

**Invariantes del Aggregate:**
1. Un actor no puede estar en estado "Activo" sin identidad SHUGO válida.
2. Todo consentimiento debe tener ZKP proof y firma PQC con LTV.
3. Las competencias vencidas no habilitan permisos asociados.
4. Los accesos JIT deben expirar automáticamente según duración solicitada.
5. Todo break-glass access requiere revisión obligatoria en 24h.
6. Los access reviews deben completarse cada 90 días para roles privilegiados.
7. El offboarding de emergencia debe revocar todos los accesos en una transacción atómica.
8. Las alertas de riesgo críticas requieren revisión humana antes de bloqueo automático.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: HITO Engine API
  description: Motor de Actores Humanos con ZKP, JIT, Break-Glass y PQC
  version: 2.0.0

paths:
  /api/v2/actores:
    post:
      summary: Provisionar nuevo actor humano con vinculación SHUGO
      operationId: provisionarActor
      tags: [Actor]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProvisionarActorDTO'
      responses:
        '201':
          description: Actor provisionado con identidad SHUGO creada

  /api/v2/actores/{id}/consentimientos:
    post:
      summary: Registrar consentimiento con ZKP y firma PQC
      operationId: registrarConsentimiento
      tags: [Consentimiento]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarConsentimientoDTO'
      responses:
        '201':
          description: Consentimiento registrado con ZKP proof

  /api/v2/actores/{id}/competencias:
    post:
      summary: Registrar competencia verificada
      operationId: registrarCompetencia
      tags: [Competencia]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarCompetenciaDTO'
      responses:
        '201':
          description: Competencia registrada y verificada

  /api/v2/accesos-jit:
    post:
      summary: Solicitar acceso Just-in-Time con workflow de aprobación
      operationId: solicitarAccesoJIT
      tags: [JIT]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SolicitarJITDTO'
      responses:
        '201':
          description: Solicitud JIT creada, pendiente de aprobación

  /api/v2/break-glass:
    post:
      summary: Ejecutar acceso break-glass de emergencia
      operationId: ejecutarBreakGlass
      tags: [BreakGlass]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EjecutarBreakGlassDTO'
      responses:
        '201':
          description: Acceso break-glass ejecutado con auditoría reforzada

  /api/v2/offboarding-emergencia:
    post:
      summary: Ejecutar offboarding de emergencia (kill switch)
      operationId: offboardingEmergencia
      tags: [Offboarding]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/OffboardingEmergenciaDTO'
      responses:
        '200':
          description: Offboarding completado, todos los accesos revocados

  /api/v2/access-reviews:
    post:
      summary: Iniciar access review periódico
      operationId: iniciarAccessReview
      tags: [AccessReview]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/IniciarAccessReviewDTO'
      responses:
        '201':
          description: Access review iniciado

  /api/v2/verificacion-kyc:
    post:
      summary: Iniciar verificación KYC/KYB
      operationId: iniciarKYC
      tags: [KYC]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/IniciarKYCDTO'
      responses:
        '201':
          description: Verificación KYC iniciada

components:
  schemas:
    ProvisionarActorDTO:
      type: object
      required: [tipo, nombre, email, tenant_id]
      properties:
        tipo:
          type: string
          enum: [Staff, Voluntario, Veterinario, Adoptante, Donante, Padrino, Autoridad, ExpertoExterno]
        nombre:
          type: string
        email:
          type: string
          format: email
        telefono:
          type: string
        tenant_id:
          type: string
          format: uuid

    RegistrarConsentimientoDTO:
      type: object
      required: [actor_id, tipo, version_documento, contenido, zkp_proof, firma_pqc]
      properties:
        actor_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Comunicaciones, UsoImagen, TratamientoDatos, EntrenamientoIA, Terceros]
        version_documento:
          type: string
        contenido:
          type: string
        zkp_proof:
          type: string
          description: "Zero-Knowledge Proof del consentimiento"
        firma_pqc:
          type: object
          properties:
            clasica:
              type: string
            pqc:
              type: string
            timestamp:
              type: string
            ltv_enabled:
              type: boolean

    RegistrarCompetenciaDTO:
      type: object
      required: [actor_id, tipo, nombre, nivel, documento_verificado]
      properties:
        actor_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Habilidad, Certificacion, Idioma, Especialidad]
        nombre:
          type: string
        nivel:
          type: integer
          minimum: 1
          maximum: 5
        fecha_obtencion:
          type: string
          format: date
        fecha_vencimiento:
          type: string
          format: date
        documento_verificado:
          type: string
          description: "URL del documento con hash SHA-512"

    SolicitarJITDTO:
      type: object
      required: [actor_id, recurso_solicitado, permisos_solicitados, motivo, duracion_horas]
      properties:
        actor_id:
          type: string
          format: uuid
        recurso_solicitado:
          type: string
          description: "Formato tipo:id (ej: equino:123)"
        permisos_solicitados:
          type: array
          items:
            type: string
        motivo:
          type: string
        duracion_horas:
          type: integer
          maximum: 72

    EjecutarBreakGlassDTO:
      type: object
      required: [actor_id, recurso_accedido, motivo_emergencia]
      properties:
        actor_id:
          type: string
          format: uuid
        recurso_accedido:
          type: string
        motivo_emergencia:
          type: string
        firma_pqc:
          type: object

    OffboardingEmergenciaDTO:
      type: object
      required: [actor_id, motivo, ejecutado_por]
      properties:
        actor_id:
          type: string
          format: uuid
        motivo:
          type: string
        ejecutado_por:
          type: string
          format: uuid
        firma_pqc:
          type: object

    IniciarAccessReviewDTO:
      type: object
      required: [actor_id, revisor_id, accesos_revisados]
      properties:
        actor_id:
          type: string
          format: uuid
        revisor_id:
          type: string
          format: uuid
        accesos_revisados:
          type: array
          items:
            type: object
        decision:
          type: string
          enum: [Mantener, Modificar, Revocar]
        justificacion:
          type: string

    IniciarKYCDTO:
      type: object
      required: [actor_id, tipo, documento_identidad]
      properties:
        actor_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [KYC, KYB]
        documento_identidad:
          type: string
          description: "URL del documento con hash SHA-512"
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **ActorProvisionado** | `{actor_id, shugo_identity_id, tipo, tenant_id}` | Creación de actor con identidad SHUGO | KIZUSHI, SHUGO (confirmación) | SHA-512 + ML-DSA + LTV |
| **ConsentimientoRegistrado** | `{consentimiento_id, actor_id, tipo, zkp_proof}` | Consentimiento otorgado con ZKP | KIZUSHI, OMOTE (para comunicaciones) | SHA-512 + ML-DSA + LTV |
| **ConsentimientoRevocado** | `{consentimiento_id, actor_id, fecha_revocacion}` | Consentimiento revocado | KIZUSHI, OMOTE (detener comunicaciones) | SHA-512 + ML-DSA + LTV |
| **CompetenciaVerificada** | `{competencia_id, actor_id, tipo, nivel, fecha_vencimiento}` | Competencia verificada | KIZUSHI, RESCUE (para asignación) | SHA-512 + ML-DSA |
| **AccesoJITAprobado** | `{solicitud_id, actor_id, recurso, permisos, fecha_expiracion}` | Acceso JIT aprobado | KIZUSHI, SHUGO (activar permisos), VITA/HOUSHI (recurso) | SHA-512 + ML-DSA |
| **AccesoJITExpirado** | `{solicitud_id, actor_id, recurso}` | Acceso JIT expirado automáticamente | KIZUSHI, SHUGO (revocar permisos) | SHA-512 + ML-DSA |
| **BreakGlassEjecutado** | `{breakglass_id, actor_id, recurso, motivo, fecha_acceso}` | Acceso break-glass ejecutado | KIZUSHI, NOTIFY (alerta a supervisores), SHUGO | SHA-512 + ML-DSA + LTV |
| **BreakGlassRevisado** | `{breakglass_id, revisor_id, decision, justificacion}` | Revisión de break-glass completada | KIZUSHI, NOTIFY | SHA-512 + ML-DSA |
| **ActorSuspendido** | `{actor_id, motivo, suspendido_por}` | Actor suspendido | KIZUSHI, SHUGO (revocar accesos), NOTIFY | SHA-512 + ML-DSA |
| **OffboardingCompletado** | `{actor_id, motivo, ejecutado_por, accesos_revocados}` | Offboarding de emergencia ejecutado | KIZUSHI, SHUGO (eliminar identidad), TENPO (acceso físico), NOTIFY | SHA-512 + ML-DSA + LTV |
| **AlertaRiesgoDetectada** | `{alerta_id, actor_id, tipo, severidad, ml_score}` | ML detecta anomalía en cuenta | KIZUSHI, NOTIFY (alerta a seguridad), HITO (revisión) | SHA-512 + ML-DSA |
| **AccessReviewCompletado** | `{review_id, actor_id, decision, accesos_modificados}` | Access review completado | KIZUSHI, SHUGO (ajustar permisos) | SHA-512 + ML-DSA |
| **KYCAprobado** | `{kyc_id, actor_id, tipo, verificado_por}` | KYC/KYB aprobado | KIZUSHI, MATCH (habilitar postulación) | SHA-512 + ML-DSA |
| **KYCRechazado** | `{kyc_id, actor_id, motivo_rechazo}` | KYC/KYB rechazado | KIZUSHI, MATCH (bloquear postulación), NOTIFY | SHA-512 + ML-DSA |
| **TierDonanteActualizado** | `{tier_id, actor_id, nuevo_nivel, monto_total}` | Donante asciende de tier | KIZUSHI, OMOTE (beneficios) | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml HITO_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor HITO v2.0

actor Administrador
actor Actor
participant "HITO Service" as HITO
participant "ZKP Module" as ZKP
participant "SHUGO IAM" as SHUGO
participant "AI Platform\n(Risk Detection)" as AI
participant "Crypto Module\n(Agile + PQC + LTV)" as Crypto
participant "Event Store\n(KIZUSHI WORM)" as KIZUSHI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY

Administrador -> HITO : 1. POST /actores\n(ProvisionarActorDTO)
HITO -> SHUGO : 2. Solicita creación\nidentidad SHUGO
SHUGO --> HITO : 3. shugo_identity_id\n(DID creado)
HITO -> Crypto : 4. Firma provisioning\n(Ed25519 + ML-DSA + LTV)
Crypto --> HITO : 5. Firma híbrida PQC
HITO -> KIZUSHI : 6. Persiste evento\n(ActorProvisionado)
KIZUSHI -> KIZUSHI : 7. Sella con hash\n(SHA-512 + WORM + LTV)
HITO -> MQ : 8. Publica evento
MQ -> NOTIFY : 9. Notifica a actor\n"Bienvenido a HAYATE"
HITO --> Administrador : 10. Response 201\n(Actor provisionado)

Actor -> HITO : 11. POST /consentimientos\n(RegistrarConsentimientoDTO + ZKP)
HITO -> ZKP : 12. Valida ZKP proof\n(sin revelar datos)
ZKP --> HITO : 13. ZKP válido
HITO -> Crypto : 14. Firma consentimiento\n(PQC + LTV)
Crypto --> HITO : 15. Firma válida
HITO -> KIZUSHI : 16. Persiste evento\n(ConsentimientoRegistrado)
HITO -> MQ : 17. Publica evento
MQ -> OMOTE : 18. Actualiza preferencias\ncomunicación
HITO --> Actor : 19. Response 201\n(Consentimiento registrado)

AI -> HITO : 20. Detecta anomalía\n(login sospechoso)
HITO -> HITO : 21. Evalúa severidad\n(ML score > 0.8)
HITO -> Crypto : 22. Firma alerta\n(PQC)
Crypto --> HITO : 23. Firma válida
HITO -> KIZUSHI : 24. Persiste evento\n(AlertaRiesgoDetectada)
HITO -> MQ : 25. Publica alerta
MQ -> NOTIFY : 26. Alerta a seguridad\n"Anomalía detectada"
MQ -> HITO : 27. Requiere revisión\nhumana antes de bloqueo

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Ciclo de Vida del Actor

```plantuml
@startuml HITO_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Ciclo de Vida del Actor (HITO) v2.0

[*] --> Candidato : "Actor registrado\n(KYC pendiente)"

Candidato --> Activo : "KYC aprobado\n(consentimientos firmados)"
Candidato --> Rechazado : "KYC rechazado\n(motivo documentado)"

Activo --> Suspendido : "Alerta de riesgo crítica\no violación de políticas"
Activo --> Alumni : "Offboarding voluntario\no fin de relación"

Suspendido --> Activo : "Investigación completada\n(sin hallazgos)"
Suspendido --> Alumni : "Offboarding forzado\n(violación confirmada)"

Alumni --> [*] : "Datos anonimizados\n(consentimiento revocado)"
Rechazado --> [*] : "Datos eliminados\n(derecho al olvido)"

note right of Candidato
  KYC/KYB en proceso
  Consentimientos pendientes
  Sin accesos activos
end note

note right of Activo
  Todos los consentimientos vigentes
  Competencias verificadas
  Access reviews al día
end note

note right of Suspendido
  Todos los accesos revocados
  Investigación en curso
  Auditoría reforzada
end note

note right of Alumni
  Identidad SHUGO eliminada
  Datos anonimizados
  Solo logs de auditoría
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **Candidato** | Activo | KYCAprobado | KYC verificado, consentimientos firmados, competencias válidas | Ed25519 + ML-DSA + LTV |
| **Candidato** | Rechazado | KYCRechazado | Motivo documentado, notificación enviada | Ed25519 + ML-DSA |
| **Activo** | Suspendido | AlertaCriticaDetectada | ML score > 0.9 o violación de políticas confirmada | Ed25519 + ML-DSA |
| **Activo** | Alumni | OffboardingVoluntario | Consentimientos revocados, accesos revocados, datos anonimizados | Ed25519 + ML-DSA + LTV |
| **Suspendido** | Activo | InvestigacionCompletada | Sin hallazgos, accesos restaurados, access review completado | Ed25519 + ML-DSA |
| **Suspendido** | Alumni | OffboardingForzado | Violación confirmada, todos los accesos revocados, datos anonimizados | Ed25519 + ML-DSA + LTV |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición Candidato -> Activo con KYC y Consentimientos
interface TransicionActivoContext {
  kyc: {
    estado: 'Aprobado' | 'Rechazado' | 'Pendiente';
    verificado_por: UUID;
    fecha_verificacion: datetime;
    firma_pqc: {
      clasica: string;
      pqc: string;
      timestamp: string;
      ltv_enabled: boolean;
    };
  };
  consentimientos: Array<{
    tipo: string;
    otorgado: boolean;
    zkp_proof: string;
    firma_pqc: {
      clasica: string;
      pqc: string;
    };
  }>;
  competencias: Array<{
    tipo: string;
    nivel: number;
    fecha_vencimiento: date;
    verificado: boolean;
  }>;
  shugo_identity: {
    did: string;
    estado: 'Activo' | 'Suspendido' | 'Eliminado';
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
    ltv_enabled: boolean;
  };
}

function puedeActivarActor(actor: ActorHumano, contexto: TransicionActivoContext): boolean {
  // Guarda 1: KYC debe estar aprobado
  if (contexto.kyc.estado !== 'Aprobado') {
    return false;
  }
  
  // Guarda 2: KYC debe tener firma PQC con LTV
  if (!contexto.kyc.firma_pqc?.clasica || !contexto.kyc.firma_pqc?.pqc) {
    return false;
  }
  
  if (!contexto.kyc.firma_pqc?.ltv_enabled) {
    return false; // LTV obligatorio para documentos legales
  }
  
  // Guarda 3: Todos los consentimientos requeridos deben estar otorgados
  const consentimientosRequeridos = ['TratamientoDatos', 'Comunicaciones'];
  for (const tipo of consentimientosRequeridos) {
    const consentimiento = contexto.consentimientos.find(c => c.tipo === tipo);
    if (!consentimiento || !consentimiento.otorgado) {
      return false;
    }
    if (!consentimiento.zkp_proof) {
      return false; // ZKP obligatorio para consentimiento
    }
  }
  
  // Guarda 4: Competencias requeridas deben estar verificadas y vigentes
  const competenciasRequeridas = obtenerCompetenciasRequeridas(actor.tipo);
  for (const comp of competenciasRequeridas) {
    const competencia = contexto.competencias.find(c => c.tipo === comp);
    if (!competencia || !competencia.verificado) {
      return false;
    }
    if (competencia.fecha_vencimiento < new Date()) {
      return false; // Competencia vencida
    }
  }
  
  // Guarda 5: Identidad SHUGO debe estar activa
  if (contexto.shugo_identity.estado !== 'Activo') {
    return false;
  }
  
  // Guarda 6: Firma PQC válida con LTV requerida
  if (!contexto.firmaPQC?.clasica || !contexto.firmaPQC?.pqc) {
    return false;
  }
  
  if (!contexto.firmaPQC?.ltv_enabled) {
    return false;
  }
  
  return true;
}
```

---

## 6. Integración con SHUGO IAM

### 6.1. Modelo de Integración

```plantuml
@startuml HITO_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración HITO ↔ SHUGO IAM v2.0

package "HAYATE - HITO Engine" {
    rectangle "HITO Service" as HITO
    rectangle "Actor Aggregate" as Actor
    rectangle "ZKP Module\n(Consentimientos)" as ZKP
    rectangle "Confidential Computing\n(Datos Sensibles)" as Enclave
    rectangle "Crypto Module\n(Agile + PQC + LTV)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de provisioning
HITO --> KAGAMI : "1. Solicita creación\nidentidad SHUGO"
KAGAMI --> HITO : "2. shugo_identity_id\n(DID creado)"

' Flujo de autenticación
HITO --> KAGI : "3. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> HITO : "4. Token válido + claims"

' Flujo de autorización
HITO --> TORII : "5. Evalúa permiso\n(ej: 'actor:editar')"
TORII --> KIZUNA : "6. Evalúa relación\n(ReBAC: admin → actor)"
KIZUNA --> TORII : "7. Permite/Deniega"
TORII --> HITO : "8. Decisión de acceso"

' Flujo de consentimiento ZKP
HITO --> ZKP : "9. Genera ZKP\nde consentimiento"
ZKP --> ZKP : "10. Prueba identidad\nsin revelar datos"
ZKP --> HITO : "11. ZKP válido"

' Flujo de break-glass
HITO --> TORII : "12. Solicita break-glass\n(emergencia)"
TORII --> HITO : "13. Acceso inmediato\n(auditoría reforzada)"
HITO --> KIZUSHI : "14. Log de break-glass\n(firma PQC + LTV)"

' Flujo de offboarding
HITO --> KAGAMI : "15. Solicita eliminación\nidentidad SHUGO"
KAGAMI --> HITO : "16. Identidad eliminada"
HITO --> KIZUSHI : "17. Log de offboarding\n(firma PQC + LTV)"

@enduml
```

### 6.2. Roles y Permisos en HITO

| Rol SHUGO | Permisos en HITO | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Administrador_Sistema** | CRUD completo de actores, consentimientos, competencias | Tenant propio | OIDC + ReBAC |
| **Coordinador_RRHH** | Gestión de ciclo de vida, access reviews, offboarding | Tenant propio | OIDC + ABAC |
| **Oficial_Seguridad** | Gestión de alertas de riesgo, break-glass reviews, suspensiones | Tenant propio | OIDC + ABAC |
| **Supervisor_Area** | Aprobación de solicitudes JIT para su equipo | Área asignada | OIDC + JIT Workflows |
| **Actor_Propio** | Gestión de propios consentimientos, competencias, disponibilidad | Solo datos propios | OIDC + ZKP |
| **Auditor_Externo** | Lectura completa de logs de auditoría y access reviews | Tenant asignado | OIDC + WORM |
| **DPO** (Data Protection Officer) | Gestión de derechos GDPR (olvido, portabilidad, rectificación) | Global | OIDC + GDPR Workflows |
| **Legal_Counsel** | Gestión de consentimientos legales, KYC/KYB | Global | OIDC + PQC |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.actores:leer`, `hayate.actores:escribir`, `hayate.consentimientos:gestionar`, `hayate.accesos-jit:aprobar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `administrador:tipo:id → actor:tipo:id` con relación `puede_gestionar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_actor != 'Alumni' OR rol == 'Auditor'`

**Consentimientos ZKP:**
- Protocolo: zk-STARKs (sin trusted setup)
- Uso: Actores prueben consentimiento sin revelar datos personales
- Implementación: StarkWare / Circom
- Auditabilidad: ZKP válido registrado en KIZUSHI con firma PQC + LTV

**Access Reviews:**
- Frecuencia: Cada 90 días para roles privilegiados, 180 días para roles estándar
- Workflow: Notificación automática → Revisión → Decisión → Ajuste de permisos
- Audit: Todo access review se registra en KIZUSHI con firma PQC

**Break-Glass:**
- Trigger: Emergencia crítica (cólico, rescate, fallo de sistema)
- Acceso: Inmediato, sin aprobación previa
- Audit: Revisión obligatoria en 24h con firma PQC + LTV
- Alert: Notificación automática a supervisores y oficial de seguridad

**Offboarding de Emergencia (Kill Switch):**
- Trigger: Violación de seguridad, terminación laboral, riesgo crítico
- Acción: Revocación transaccional de todos los accesos (SHUGO, TENPO, VITA, etc.)
- Audit: Log inmutable en KIZUSHI con firma PQC + LTV
- Anonimización: Datos personales anonimizados según consentimiento

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas de actores, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **ZKP Generation** | Off-chain computation | Generación de ZKP en cliente, verificación en servidor |
| **ML Risk Detection** | Model serving escalable | TensorFlow Serving para detección de anomalías |
| **Confidential Computing** | Enclaves seguros | AWS Nitro Enclaves para datos sensibles de actores |
| **Caché** | Multi-layer caching | Redis para sesiones y read models frecuentes |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |
| **Access Reviews** | Automated workflows | Cron jobs + notificaciones automáticas |
| **KYC/KYB** | API integration | Integración con proveedores externos (Veriff, Jumio) |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura actor)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (provisioning)** | < 2s (con SHUGO) | Application metrics |
| **Latencia p95 (firma PQC + LTV)** | < 100ms | Application metrics |
| **Latencia ZKP generation** | < 5s (cliente) | Client metrics |
| **Latencia ML risk detection** | < 500ms por evaluación | AI metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **Access review completion** | 100% en 90 días | Workflow metrics |
| **Break-glass review** | < 24h desde acceso | Audit metrics |
| **Offboarding completion** | < 5min (kill switch) | Application metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Actores activos** | 10,000 | 500,000 | Capacidad de gestión |
| **Consentimientos por actor** | 20 | — | Límite razonable |
| **Competencias por actor** | 50 | — | Límite razonable |
| **Solicitudes JIT activas** | 100 | 5,000 | Control de accesos temporales |
| **Access reviews pendientes** | 500 | 25,000 | Gestión de revisiones |
| **Alertas de riesgo/día** | 1,000 | 50,000 | Prevención de fatiga |
| **Break-glass accesses/día** | 10 | 500 | Uso excepcional |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |
| **ZKP generations por hora** | 1,000 | 50,000 | Costo computacional |

---

## 8. ADRs del Motor

### 8.1. ADR-HIT-001: Separación de Identidad Técnica (SHUGO) y Dominio Humano (HITO)

- **Estado**: Aceptado
- **Contexto**: SHUGO es un IAM enterprise reutilizable; HITO es específico del dominio HAYATE
- **Decisión**: SHUGO gestiona identidad técnica (autenticación, tokens, MFA); HITO gestiona dominio humano (roles HAYATE, competencias, consentimientos, ciclo de vida)
- **Consecuencias**:
  - ✅ Reutilización de SHUGO en otros proyectos
  - ✅ Especialización de cada sistema
  - ✅ Cumplimiento de principios de separación de responsabilidades
  - ⚠️ Complejidad de integración entre SHUGO y HITO
  - ⚠️ Dependencia de SHUGO para autenticación
  - ⚠️ Sincronización de estados entre ambos sistemas

### 8.2. ADR-HIT-002: Consentimientos Inmutables con ZKP y Firma PQC + LTV

- **Estado**: Aceptado
- **Contexto**: Los consentimientos legales deben ser inmutables, verificables y mantener validez por 20+ años
- **Decisión**: Registrar consentimientos con Zero-Knowledge Proofs (zk-STARKs) para privacidad, firma híbrida PQC (Ed25519 + ML-DSA) y Long-Term Validation (LTV RFC 3126)
- **Consecuencias**:
  - ✅ Privacidad real del actor (ZKP prueba consentimiento sin revelar datos)
  - ✅ Validez legal 20+ años (PQC + LTV)
  - ✅ Cumplimiento GDPR/Ley 25.326/LGPD nativo
  - ⚠️ Complejidad criptográfica alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 8.3. ADR-HIT-003: Acceso JIT con Workflows de Aprobación y Expiración Automática

- **Estado**: Aceptado
- **Contexto**: Expertos externos (veterinarios, peritos, jueces) necesitan acceso temporal a recursos específicos
- **Decisión**: Implementar solicitudes de acceso JIT con workflow de aprobación, duración máxima de 72h y expiración automática
- **Consecuencias**:
  - ✅ Principio de mínimo privilegio dinámico
  - ✅ Trazabilidad completa de accesos temporales
  - ✅ Reducción de superficie de ataque
  - ⚠️ Complejidad de workflows de aprobación
  - ⚠️ Requiere monitoreo de expiraciones
  - ⚠️ Posible fricción para usuarios que necesitan acceso frecuente

### 8.4. ADR-HIT-004: Break-Glass Access con Auditoría Reforzada

- **Estado**: Aceptado
- **Contexto**: Emergencias críticas (cólico, rescate, fallo de sistema) requieren acceso inmediato sin aprobación previa
- **Decisión**: Implementar break-glass access con acceso inmediato pero auditoría reforzada (firma PQC + LTV, revisión obligatoria en 24h, notificación automática a supervisores)
- **Consecuencias**:
  - ✅ Respuesta inmediata en emergencias
  - ✅ Auditoría completa post-emergencia
  - ✅ Disuasión de uso indebido
  - ⚠️ Requiere proceso de revisión en 24h
  - ⚠️ Posible abuso si no se monitorea
  - ⚠️ Complejidad de integración con sistemas de alertas

### 8.5. ADR-HIT-005: Offboarding de Emergencia Transaccional (Kill Switch)

- **Estado**: Aceptado
- **Contexto**: Violaciones de seguridad o terminaciones laborales requieren revocación inmediata de todos los accesos
- **Decisión**: Implementar offboarding de emergencia como transacción atómica que revoca accesos en SHUGO, TENPO, VITA, etc., con log inmutable en KIZUSHI
- **Consecuencias**:
  - ✅ Revocación inmediata y completa
  - ✅ Prevención de accesos no autorizados post-terminación
  - ✅ Trazabilidad legal del offboarding
  - ⚠️ Complejidad de transacción distribuida
  - ⚠️ Posible impacto en operaciones si se ejecuta por error
  - ⚠️ Requiere rollback plan en caso de falsos positivos

### 8.6. ADR-HIT-006: Detección de Riesgo en Cuentas con ML Responsable

- **Estado**: Aceptado
- **Contexto**: Comportamientos anómalos (logins sospechosos, cambios masivos de permisos) pueden indicar compromiso de cuenta
- **Decisión**: Implementar ML para detección de anomalías con supervisión humana obligatoria antes de bloqueos automáticos
- **Consecuencias**:
  - ✅ Detección temprana de compromisos
  - ✅ Prevención de accesos no autorizados
  - ✅ Cumplimiento de principios de IA responsable
  - ⚠️ Falsos positivos pueden generar fricción
  - ⚠️ Requiere dataset de comportamientos normales/anómalos
  - ⚠️ Privacidad de actores (mitigado con ZKP)

### 8.7. ADR-HIT-007: Access Reviews Periódicos Automatizados

- **Estado**: Aceptado
- **Contexto**: Los accesos deben revisarse periódicamente para garantizar que siguen siendo necesarios y apropiados
- **Decisión**: Implementar access reviews automatizados cada 90 días (roles privilegiados) o 180 días (roles estándar) con workflows de notificación y revisión
- **Consecuencias**:
  - ✅ Cumplimiento de normativas (ISO 27001, SOC 2)
  - ✅ Reducción de accesos obsoletos
  - ✅ Trazabilidad completa de revisiones
  - ⚠️ Overhead administrativo para revisores
  - ⚠️ Requiere integración con sistemas de notificación
  - ⚠️ Posible fatiga de revisiones si no se automatiza bien

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 10 README** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/00_README.md` | Índice del EPIC |
| **Domain Model** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Lifecycle and Provisioning Model** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/02_HITO_Lifecycle_and_Provisioning_Model.md` | Modelo de ciclo de vida |
| **Business Rules** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/03_Business_Rules_Catalog.md` | Reglas BR-HIT-XXX |
| **SHUGO Integration Standards** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/04_SHUGO_Integration_and_Mapping_Standards.md` | Estándares de integración |
| **Data Dictionary** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Authorization Matrix** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/08_Authorization_and_Access_Control_Matrix.md` | Matriz de autorización |
| **Privacy and Consent Framework** | `10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/10_Privacy_Retention_and_Consent_Framework.md` | Marco de privacidad |
| **SHUGO Integration Contract** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor HITO

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **HIT-01** | Provisionar y Vincular Identidad SHUGO a Actor HAYATE | 🔴 Sí | OIDC, SCIM, DIDs |
| **HIT-02** | Gestionar Ciclo de Vida del Actor (Onboarding a Offboarding) | 🔴 Sí | Event Sourcing, PQC |
| **HIT-03** | Gestionar Consentimientos y Preferencias de Privacidad | 🔴 Sí | ZKP, PQC, LTV, WORM |
| **HIT-04** | Gestionar Asignación de Roles y Permisos Granulares (RBAC/ABAC) | 🔴 Sí | SHUGO IAM, KIZUNA |
| **HIT-05** | Gestionar Solicitudes de Acceso Just-in-Time (JIT) y Break-Glass | 🔴 Sí | Workflows, expiración automática |
| **HIT-06** | Ejecutar Revocación Inmediata y Offboarding de Emergencia | 🔴 Sí | Kill switch transaccional, PQC |
| **HIT-07** | Detectar y Gestionar Alertas de Riesgo en Cuentas de Usuario | 🔴 Sí | ML Anomaly Detection |
| **HIT-08** | Gestionar Perfil de Competencias, Habilidades y Certificaciones | 🔴 Sí | OCR, verificación automática |
| **HIT-09** | Gestionar Verificación de Antecedentes y KYC/KYB de Actores | 🔴 Sí | APIs externas, ML |
| **HIT-10** | Gestionar Disponibilidad y Asignación de Turnos | 🟡 Fase 2 | Integración RESCUE |
| **HIT-11** | Gestionar Perfil, Tiering y Comunicación de Donantes/Padrinos | 🟡 Fase 2 | CRM integration |
| **HIT-12** | Gestionar Workflow de Verificación y Aprobación de Adoptantes | 🔴 Sí | Integración MATCH |
| **HIT-13** | Gestionar Acceso Temporal y Acotado de Expertos Externos | 🔴 Sí | JIT, expiración automática |
| **HIT-14** | Ejecutar Revisiones Periódicas de Acceso (Access Reviews) | 🔴 Sí | Workflows automatizados |
| **HIT-15** | Consultar Auditoría Inmutable de Acciones por Actor (Integración KIZUSHI) | 🔴 Sí | KIZUSHI, PQC, WORM |

### 9.3. Motores Relacionados

| Motor | Relación con HITO | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **SHUGO IAM** | Proporciona identidad técnica base | OIDC, SCIM, hybrid KEM | DIDs, JWT, MFA |
| **UMA** | Consulta propietario del equino | API REST (GET /actores/{id}) | DIDs |
| **VITA** | Solicita acceso JIT para vet. externo | Event (SolicitudJITAprobada) | JIT, expiración |
| **RESCUE** | Consulta competencias de rescatistas | API REST (GET /actores/{id}/competencias) | Verificación |
| **MATCH** | Consulta estado de adoptante verificado | Event (KYCAprobado) | KYC/KYB |
| **TENPO** | Solicita mapeo de rol a acceso físico | API REST (POST /control-acceso) | Biometría, RFID |
| **OMOTE** | Consulta consentimiento de donante | API REST (GET /actores/{id}/consentimientos) | ZKP |
| **HOUSHI** | Solicita acceso JIT para perito/juez | Event (SolicitudJITAprobada) | JIT, expiración |
| **KIZUSHI** | Sella todos los eventos de HITO | Event Sourcing (hash encadenado + LTV) | SHA-512, ML-DSA, LTV |
| **AI Platform** | Detecta anomalías en cuentas de usuario | gRPC / Event-driven | ML Anomaly Detection |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor HITO |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Zero-Knowledge Proofs para privacidad de consentimientos, acceso Just-in-Time (JIT) con workflows de aprobación, break-glass access con auditoría reforzada, offboarding de emergencia transaccional (kill switch), detección de riesgo en cuentas con ML responsable, access reviews periódicos automatizados, KYC/KYB con verificación de antecedentes, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV) para documentos legales de consentimiento, Confidential Computing para datos sensibles de actores, integración profunda con SHUGO IAM (OIDC, SCIM, ReBAC). Actualización de API a v2, nuevos eventos de dominio (15 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/03_Business_Rules_Catalog.md`)
- **Anexo C:** Modelo de ciclo de vida y provisioning (`10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/02_HITO_Lifecycle_and_Provisioning_Model.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos y LTV (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Marco de privacidad, retención y consentimiento (`10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/10_Privacy_Retention_and_Consent_Framework.md`)
- **Anexo H:** Matriz de autorización y control de acceso (`10_EPIC_Gestion_Actores_Humanos_y_Vinculacion_SHUGO/08_Authorization_and_Access_Control_Matrix.md`)

---

<div align="center">
<i>人 — "Persona" — El puente entre identidad técnica y dominio humano en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>