# SHŪTEN Engine Architecture — Motor de Transición y Retiro Equino

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** SHŪTEN (終点) — Punto Final / Destino  
> **EPIC:** 05_EPIC_Transicion_y_Retiro_Equino  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, veterinarios geriatras, auditores técnicos y criptográficos  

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

### 1.1. ¿Qué es el Motor SHŪTEN?

**SHŪTEN (終点)** es el motor de **Transición y Retiro Equino** de HAYATE. Es el **puente hacia el destino final** que gestiona la transición de un equino desde su vida activa o rehabilitación hacia su destino definitivo (adopción, santuario permanente, trabajo ligero o retiro geriátrico), incorporando tecnologías de vanguardia como **evaluación geriátrica predictiva con ML**, **Digital Twin de envejecimiento**, **período de adaptación monitoreado con IoT**, **Smart Contracts para transferencia de responsabilidad legal**, **criptografía post-cuántica** para certificados de retiro y **reversibilidad del retiro** con reevaluación dinámica.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Evaluación Geriátrica Integral** | Evaluación completa: física, dental, locomotora, visual, auditiva, cognitiva | 🔴 Crítica | ML Predictivo, Digital Twin |
| **Evaluación de Compatibilidad con Destino** | Determinación de destino óptimo (adopción, santuario, trabajo ligero) | 🔴 Crítica | ML Matching, Smart Contracts |
| **Evaluación de Compatibilidad con Otros Equinos** | Análisis de dinámica social para convivencia | 🟡 Alta | Behavioral AI, Video Analysis |
| **Documentación de Decisión de Retiro** | Acta formal con justificación, fecha efectiva, destino elegido | 🔴 Crítica | PQC, W3C VC |
| **Plan de Transición Personalizado** | Plan estructurado con hitos, responsables, cronograma, contingencias | 🔴 Crítica | Domain-Driven Design |
| **Plan Nutricional Geriátrico** | Nutrición específica para caballos retirados | 🟡 Alta | Integración TENPO |
| **Evaluación de Instalaciones Destino** | Inspección previa del lugar receptor | 🔴 Crítica | IoT, Computer Vision |
| **Período de Preparación Pre-Transición** | 2-4 semanas de preparación física y logística | 🟡 Alta | IoT monitoring |
| **Ejecución de Traslado** | Logística del traslado con documentación sanitaria | 🔴 Crítica | GPS tracking, PQC |
| **Período de Adaptación** | 30-90 días de monitoreo post-traslado | 🔴 Crítica | IoT, ML de adaptación |
| **Transferencia de Responsabilidad Legal** | Acta de transferencia con Smart Contract | 🔴 Crítica | Smart Contracts, PQC |
| **Certificado de Retiro Formal** | Documento oficial con firma híbrida PQC | 🔴 Crítica | W3C VC, Ed25519 + ML-DSA |
| **Seguimiento Post-Transición** | Visitas programadas (30, 90, 180, 365 días) | 🔴 Crítica | IoT, Automated reporting |
| **Reevaluación de Reversibilidad** | Evaluación para revertir retiro si el equino mejora | 🟡 Alta | ML Predictivo |
| **Cierre Formal del Proceso** | Acta de cierre con resultado y lecciones aprendidas | 🔴 Crítica | PQC, WORM |

### 1.3. Principios de Diseño

1. **Transición Supervisada**: Ningún equino se transfiere sin período de adaptación monitoreado.
2. **Evaluación Geriátrica Objetiva**: ML asiste la evaluación, pero el veterinario geriatra decide.
3. **Reversibilidad del Retiro**: Si el equino mejora, puede volver a vida activa tras reevaluación.
4. **Transferencia Legal Trazable**: Smart Contracts garantizan transferencia de responsabilidad inmutable.
5. **Privacidad en Transferencias**: ZKP protege datos sensibles durante transferencias entre organizaciones.
6. **Validez Legal 20+ años**: Certificados de retiro firmados con criptografía post-cuántica.
7. **Bienestar Continuo**: IoT monitorea adaptación durante 90 días post-traslado.
8. **Documentación Completa**: Cada decisión de retiro tiene justificación trazable y auditada.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor SHŪTEN

**SHŪTEN es dueño de:**
- Evaluación geriátrica integral (física, dental, locomotora, visual, auditiva, cognitiva)
- Evaluación de compatibilidad con destino (adopción, santuario, trabajo ligero)
- Evaluación de compatibilidad con otros equinos (dinámica social)
- Documentación de decisión de retiro (acta formal)
- Plan de transición personalizado (hitos, responsables, cronograma)
- Plan nutricional geriátrico (diferente de dietas clínicas de VITA)
- Evaluación de instalaciones destino (inspección previa)
- Período de preparación pre-transición (2-4 semanas)
- Ejecución de traslado (logística + documentación sanitaria)
- Período de adaptación (30-90 días con monitoreo IoT)
- Transferencia de responsabilidad legal (Smart Contracts)
- Certificado de retiro formal (Verifiable Credential con PQC)
- Seguimiento post-transición (visitas programadas)
- Reevaluación de reversibilidad (si el equino mejora)
- Cierre formal del proceso (acta final)

**SHŪTEN NO es dueño de:**
- Identidad y estado vital del equino (→ UMA)
- Tratamiento clínico geriátrico (→ VITA)
- Rehabilitación física/conductual (→ KAIFUKU)
- Proceso de adopción y matching algorítmico (→ MATCH)
- Ubicación física y gestión de instalaciones (→ TENPO)
- Fallecimiento y necropsia (→ MEMORIA)
- Identidad de actores humanos (→ HITO)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Evaluación geriátrica vs. evaluación clínica** | VITA (VIT-02) | **SHŪTEN evalúa** aptitud para retiro y destino; **VITA gestiona** tratamientos clínicos geriátricos específicos. Contrato: `EvaluacionGeriátrica` → `PlanTratamientoGeriátrico`. |
| **Plan nutricional geriátrico vs. dieta clínica** | VITA (VIT-07), KAIFUKU (KAI-07) | **VITA prescribe** dietas para patologías agudas; **KAIFUKU diseña** nutrición de rehabilitación; **SHŪTEN diseña** nutrición de mantenimiento geriátrico. |
| **Período de adaptación vs. cuarentena** | TENPO (TEN-05), RESCUE (RES-14) | **TENPO/RESCUE ejecutan** cuarentena sanitaria; **SHŪTEN monitorea** adaptación conductual y física post-traslado. |
| **Transferencia de responsabilidad vs. adopción** | MATCH (MAT-10) | **SHŪTEN gestiona** transferencia legal de responsabilidad; **MATCH gestiona** proceso completo de adopción (postulación, matching, contrato). |
| **Reversibilidad del retiro vs. rehabilitación** | KAIFUKU (KAI-09) | **SHŪTEN detecta** mejora y propone reversibilidad; **KAIFUKU ejecuta** rehabilitación si aplica. |
| **Fallecimiento durante transición** | MEMORIA (MEM-01) | **SHŪTEN detecta** fallecimiento durante período de adaptación; **MEMORIA ejecuta** protocolo formal de fallecimiento. |
| **Evaluación de instalaciones vs. gestión de instalaciones** | TENPO (TEN-01) | **SHŪTEN evalúa** aptitud de instalaciones para equino específico; **TENPO gestiona** mantenimiento y operación de instalaciones. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml SHUTEN_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor SHŪTEN — HAYATE (疾風) v2.0

package "Motor SHŪTEN (Límites del Motor)" {
    rectangle "Evaluación Geriátrica\n(ML Predictivo + Digital Twin)" as Geriatrica
    rectangle "Evaluación de Compatibilidad\n(Destino + Equinos)" as Compatibilidad
    rectangle "Decisión de Retiro\n(Acta Formal PQC)" as Decision
    rectangle "Plan de Transición\n(SMART + Cronograma)" as Plan
    rectangle "Plan Nutricional Geriátrico\n(Diferente de VITA/KAIFUKU)" as Nutricion
    rectangle "Evaluación de Instalaciones\n(IoT + CV)" as Instalaciones
    rectangle "Período de Preparación\n(2-4 semanas)" as Preparacion
    rectangle "Ejecución de Traslado\n(GPS + Documentación)" as Traslado
    rectangle "Período de Adaptación\n(30-90 días IoT)" as Adaptacion
    rectangle "Transferencia Legal\n(Smart Contracts)" as Transferencia
    rectangle "Certificado de Retiro\n(VC + PQC)" as Certificado
    rectangle "Seguimiento Post-Transición\n(30/90/180/365 días)" as Seguimiento
    rectangle "Reversibilidad del Retiro\n(Reevaluación ML)" as Reversibilidad
    rectangle "Cierre Formal\n(Acta Final PQC)" as Cierre
}

package "Motores Externos (Fuera de SHŪTEN)" {
    rectangle "UMA\n(Identidad + Estado Vital)" as UMA
    rectangle "VITA\n(Clínica Geriátrica + FHIR)" as VITA
    rectangle "KAIFUKU\n(Rehabilitación)" as KAIFUKU
    rectangle "MATCH\n(Adopción + Algoritmo)" as MATCH
    rectangle "TENPO\n(Instalaciones + IoT)" as TENPO
    rectangle "MEMORIA\n(Fallecimiento)" as MEMORIA
    rectangle "HITO\n(Actores + Consentimiento)" as HITO
    rectangle "KIZUSHI\n(Auditoría PQC)" as KIZUSHI
    rectangle "AI Platform\n(ML Predictivo)" as AI
}

' Relaciones
UMA --> SHUTEN : "Proporciona identidad\ny estado 'Activo'"
SHUTEN --> UMA : "Solicita cambio a 'Retirado'"
VITA --> SHUTEN : "Entrega evaluación\nclínica geriátrica"
SHUTEN --> VITA : "Solicita plan tratamiento\ngeriátrico"
KAIFUKU --> SHUTEN : "Entrega equino rehabilitado\n(score de aptitud)"
SHUTEN --> KAIFUKU : "Propone reversibilidad\n(si mejora)"
MATCH --> SHUTEN : "Consulta compatibilidad\ncon adoptante"
SHUTEN --> MATCH : "Emite VC de aptitud\npara adopción"
TENPO --> SHUTEN : "Proporciona instalaciones\npara evaluación"
SHUTEN --> TENPO : "Asigna equino a\ninstalación específica"
MEMORIA --> SHUTEN : "Notifica fallecimiento\ndurante transición"
HITO --> SHUTEN : "Proporciona consentimiento\nde adoptante/tutor"
KIZUSHI --> SHUTEN : "Sella eventos\ncon firma PQC"
AI --> SHUTEN : "Predice envejecimiento\ny adaptación"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml SHUTEN_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor SHŪTEN (Transición y Retiro) v2.0

entity "EvaluacionGeriátrica" as Geriatrica {
    * id: UUID
    --
    equino_id: UUID
    fecha: datetime
    evaluacion_fisica: JSONB (FHIR)
    evaluacion_dental: JSONB
    evaluacion_locomotora: JSONB
    evaluacion_visual: JSONB
    evaluacion_auditiva: JSONB
    evaluacion_cognitiva: JSONB
    score_global: integer (0-100)
    prediccion_envejecimiento: JSONB (Digital Twin)
    veterinario_geriatra: UUID
    firma_pqc: JSONB (Ed25519 + ML-DSA)
}

entity "EvaluacionCompatibilidad" as Compatibilidad {
    * id: UUID
    --
    equino_id: UUID
    tipo: enum(Destino, OtrosEquinos)
    destino_recomendado: enum(Adopcion, Santuario, TrabajoLigero, NoApto)
    score_compatibilidad: integer (0-100)
    factores: JSONB (experiencia_adoptante, instalaciones, clima, etc.)
    dinamica_social: JSONB (dominancia, sumisión, agresividad)
    ml_model_version: string
    fecha: datetime
}

entity "DecisionRetiro" as Decision {
    * id: UUID
    --
    equino_id: UUID
    fecha_decision: datetime
    justificacion: text
    destino_elegido: enum(Adopcion, Santuario, TrabajoLigero)
    adoptante_id: UUID (si aplica)
    santuario_id: UUID (si aplica)
    fecha_efectiva: date
    acta_firmantes: JSONB (con firmas PQC)
    vc_id: UUID (Verifiable Credential)
}

entity "PlanTransicion" as Plan {
    * id: UUID
    --
    decision_id: UUID
    fecha_inicio: date
    fecha_fin_estimada: date
    hitos: JSONB (array de SMART objectives)
    responsables: JSONB (veterinario, etólogo, coordinador)
    cronograma: JSONB
    contingencias: JSONB
    estado: enum(Activo, Pausado, Completado, Fallido)
}

entity "PlanNutricionalGeriátrico" as Nutricion {
    * id: UUID
    --
    plan_id: UUID
    tipo_alimento: string
    cantidad_kg: decimal
    suplementos: JSONB (glucosamina, omega-3, etc.)
    frecuencia: string
    ajustes_segun_bcs: JSONB
    fecha_inicio: date
    fecha_revision: date
}

entity "EvaluacionInstalaciones" as Instalaciones {
    * id: UUID
    --
    plan_id: UUID
    ubicacion: GeoJSON
    tipo_instalacion: enum(Box, Paddock, Pradera, Santuario)
    capacidad: integer
    condiciones: JSONB (cercas, agua, sombra, refugio)
    score_aptitud: integer (0-100)
    fotos_cv_analysis: JSONB
    inspector_id: UUID
    fecha: datetime
    firma_pqc: JSONB
}

entity "PeriodoAdaptacion" as Adaptacion {
    * id: UUID
    --
    plan_id: UUID
    fecha_inicio: datetime
    fecha_fin_estimada: datetime
    duracion_dias: integer (30-90)
    metricas_iot: JSONB (actividad, sueño, alimentación)
    evaluaciones_conductuales: JSONB
    alertas: JSONB
    score_adaptacion: integer (0-100)
    estado: enum(EnCurso, Completado, ProblemasDetectados)
}

entity "TransferenciaLegal" as Transferencia {
    * id: UUID
    --
    plan_id: UUID
    tipo: enum(Adopcion, Santuario, TrabajoLigero)
    responsable_anterior: UUID
    responsable_nuevo: UUID
    condiciones: JSONB (cláusulas del Smart Contract)
    smart_contract_address: string
    fecha_transferencia: datetime
    firma_pqc: JSONB
}

entity "CertificadoRetiro" as Certificado {
    * id: UUID
    --
    plan_id: UUID
    equino_id: UUID
    tipo: enum(RetiroGeriátrico, AdopcionExitosa, SantuarioPermanente)
    vc_id: UUID (W3C Verifiable Credential)
    firma_clasica: string (Ed25519)
    firma_pqc: string (ML-DSA)
    fecha_emision: date
    validez_hasta: date
    profesional_firmante: UUID
}

entity "SeguimientoPostTransicion" as Seguimiento {
    * id: UUID
    --
    certificado_id: UUID
    hito: enum(Dia30, Dia90, Dia180, Dia365)
    fecha_programada: date
    fecha_realizada: date
    evaluacion: JSONB (salud, adaptación, bienestar)
    fotos: string[]
    recomendaciones: text
    responsable: UUID
    firma_pqc: JSONB
}

entity "ReevaluacionReversibilidad" as Reversibilidad {
    * id: UUID
    --
    certificado_id: UUID
    motivo: string
    evaluacion_ml: JSONB (predicción de mejora)
    evaluacion_veterinaria: JSONB
    decision: enum(Reversible, NoReversible)
    plan_rehabilitacion: UUID (si es reversible, KAIFUKU asume)
    fecha: datetime
    firma_pqc: JSONB
}

' Relaciones
Geriatrica ||--o| Compatibilidad : "informa"
Compatibilidad ||--o| Decision : "determina"
Decision ||--o| Plan : "genera"
Plan ||--o| Nutricion : "incluye"
Plan ||--o| Instalaciones : "evalúa"
Plan ||--o| Adaptacion : "monitorea"
Plan ||--o| Transferencia : "ejecuta"
Transferencia ||--o| Certificado : "emite"
Certificado ||--o{ Seguimiento : "programa"
Certificado ||--o| Reversibilidad : "reevalúa"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **ScoreGeriátrico** | score (0-100), componentes (físico, dental, locomotor, visual, auditivo, cognitivo) | Score calculado según protocolo geriátrico validado |
| **ScoreCompatibilidad** | score (0-100), factores (experiencia, instalaciones, clima, dinámica social) | Score > 70 para adopción aprobada |
| **ScoreAdaptación** | score (0-100), métricas_iot (actividad, sueño, alimentación), evaluaciones_conductuales | Score < 50 activa alertas de problemas |
| **HitoSMART** | descripcion, especifico, medible, alcanzable, relevante, temporal, estado | Debe cumplir las 5 condiciones SMART |
| **FirmaHibridaPQC** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161) | Ambas firmas válidas |
| **GeoJSON** | type (Point/Polygon), coordinates (lat, lng), accuracy (meters) | Coordenadas válidas, precisión < 10m |
| **DigitalTwinPrediccion** | envejecimiento_acelerado (boolean), esperanza_vida (años), riesgos_salud (JSONB) | Predicción basada en datos históricos validados |

### 3.3. Agregados

**Aggregate Root: PlanTransicion**
- Controla el ciclo de vida completo de la transición de un equino.
- Valida que todas las evaluaciones y períodos se completen antes de cerrar.
- Emite eventos de dominio firmados con PQC.
- Coordina con Digital Twin para predecir éxito de adaptación.

**Invariantes del Aggregate:**
1. Un plan no puede cerrarse sin certificado de retiro emitido.
2. El período de adaptación debe durar mínimo 30 días.
3. La transferencia legal requiere firmas de ambos responsables (anterior y nuevo).
4. Si el score de adaptación es < 50 por > 14 días, se debe disparar alerta de problemas.
5. Todo certificado de retiro debe tener firma híbrida PQC.
6. La reversibilidad del retiro requiere reevaluación veterinaria + ML.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: SHŪTEN Engine API
  description: Motor de Transición y Retiro con ML Geriátrico, Smart Contracts y PQC
  version: 2.0.0

paths:
  /api/v2/evaluaciones-geriatricas:
    post:
      summary: Ejecutar evaluación geriátrica integral con ML predictivo
      operationId: evaluarGeriátrico
      tags: [Geriatrica]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EvaluarGeriátricoDTO'
      responses:
        '201':
          description: Evaluación completada con predicción de envejecimiento

  /api/v2/evaluaciones-compatibilidad:
    post:
      summary: Evaluar compatibilidad con destino y otros equinos
      operationId: evaluarCompatibilidad
      tags: [Compatibilidad]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EvaluarCompatibilidadDTO'
      responses:
        '201':
          description: Evaluación completada con score de compatibilidad

  /api/v2/decisiones-retiro:
    post:
      summary: Documentar decisión de retiro con acta formal
      operationId: documentarDecision
      tags: [Decision]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DocumentarDecisionDTO'
      responses:
        '201':
          description: Decisión documentada con VC emitido

  /api/v2/planes-transicion:
    post:
      summary: Crear plan de transición personalizado
      operationId: crearPlan
      tags: [Plan]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearPlanDTO'
      responses:
        '201':
          description: Plan creado con Digital Twin inicializado

  /api/v2/periodos-adaptacion/{id}/metricas:
    post:
      summary: Registrar métricas IoT de período de adaptación
      operationId: registrarMetricas
      tags: [Adaptacion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarMetricasDTO'
      responses:
        '201':
          description: Métricas registradas

  /api/v2/transferencias-legales:
    post:
      summary: Ejecutar transferencia de responsabilidad legal con Smart Contract
      operationId: ejecutarTransferencia
      tags: [Transferencia]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EjecutarTransferenciaDTO'
      responses:
        '201':
          description: Transferencia ejecutada con Smart Contract

  /api/v2/certificados-retiro:
    post:
      summary: Emitir Certificado de Retiro como Verifiable Credential
      operationId: emitirCertificado
      tags: [Certificacion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EmitirCertificadoDTO'
      responses:
        '201':
          description: Certificado emitido con firma híbrida PQC

components:
  schemas:
    EvaluarGeriátricoDTO:
      type: object
      required: [equino_id, evaluacion_fisica, veterinario_geriatra]
      properties:
        equino_id:
          type: string
          format: uuid
        evaluacion_fisica:
          type: object
          description: "Datos FHIR de evaluación física"
        evaluacion_dental:
          type: object
        evaluacion_locomotora:
          type: object
        evaluacion_visual:
          type: object
        evaluacion_auditiva:
          type: object
        evaluacion_cognitiva:
          type: object
        veterinario_geriatra:
          type: string
          format: uuid

    EvaluarCompatibilidadDTO:
      type: object
      required: [equino_id, tipo, factores]
      properties:
        equino_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Destino, OtrosEquinos]
        factores:
          type: object
          description: "Factores de compatibilidad (experiencia, instalaciones, clima, dinámica social)"

    DocumentarDecisionDTO:
      type: object
      required: [equino_id, justificacion, destino_elegido, fecha_efectiva, acta_firmantes]
      properties:
        equino_id:
          type: string
          format: uuid
        justificacion:
          type: string
        destino_elegido:
          type: string
          enum: [Adopcion, Santuario, TrabajoLigero]
        fecha_efectiva:
          type: string
          format: date
        acta_firmantes:
          type: array
          items:
            type: object
            properties:
              actor_id:
                type: string
                format: uuid
              firma_pqc:
                type: object

    CrearPlanDTO:
      type: object
      required: [decision_id, hitos, responsables, cronograma]
      properties:
        decision_id:
          type: string
          format: uuid
        hitos:
          type: array
          items:
            $ref: '#/components/schemas/HitoSMARTDTO'
        responsables:
          type: object
        cronograma:
          type: object
        contingencias:
          type: object

    HitoSMARTDTO:
      type: object
      required: [descripcion, especifico, medible, alcanzable, relevante, temporal]
      properties:
        descripcion:
          type: string
        especifico:
          type: string
        medible:
          type: string
        alcanzable:
          type: boolean
        relevante:
          type: boolean
        temporal:
          type: string
          format: date

    RegistrarMetricasDTO:
      type: object
      required: [adaptacion_id, metricas_iot, evaluaciones_conductuales]
      properties:
        adaptacion_id:
          type: string
          format: uuid
        metricas_iot:
          type: object
          description: "Datos de wearables y sensores"
        evaluaciones_conductuales:
          type: object

    EjecutarTransferenciaDTO:
      type: object
      required: [plan_id, tipo, responsable_anterior, responsable_nuevo, condiciones]
      properties:
        plan_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Adopcion, Santuario, TrabajoLigero]
        responsable_anterior:
          type: string
          format: uuid
        responsable_nuevo:
          type: string
          format: uuid
        condiciones:
          type: object
          description: "Cláusulas del Smart Contract"

    EmitirCertificadoDTO:
      type: object
      required: [plan_id, tipo, profesional_firmante, firma_pqc]
      properties:
        plan_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [RetiroGeriátrico, AdopcionExitosa, SantuarioPermanente]
        profesional_firmante:
          type: string
          format: uuid
        firma_pqc:
          type: object
          properties:
            clasica:
              type: string
            pqc:
              type: string
            timestamp:
              type: string
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **EvaluacionGeriátricaCompletada** | `{evaluacion_id, equino_id, score_global, prediccion_envejecimiento}` | Evaluación geriátrica finalizada | KIZUSHI, AI Platform (actualiza modelo), VITA (plan tratamiento) | SHA-512 + ML-DSA |
| **CompatibilidadEvaluada** | `{evaluacion_id, equino_id, tipo, score_compatibilidad, destino_recomendado}` | Evaluación de compatibilidad completada | KIZUSHI, MATCH (input para algoritmo) | SHA-512 + ML-DSA |
| **DecisionRetiroDocumentada** | `{decision_id, equino_id, destino_elegido, fecha_efectiva}` | Decisión de retiro formalizada | KIZUSHI, NOTIFY (actores involucrados), UMA (cambio de estado) | SHA-512 + ML-DSA |
| **PlanTransicionCreado** | `{plan_id, decision_id, hitos, responsables}` | Plan de transición inicializado | KIZUSHI, Digital Twin (inicializa simulación) | SHA-512 + ML-DSA |
| **InstalacionesEvaluadas** | `{evaluacion_id, plan_id, score_aptitud, condiciones}` | Evaluación de instalaciones completada | KIZUSHI, TENPO (prepara instalaciones) | SHA-512 + ML-DSA |
| **AdaptacionIniciada** | `{adaptacion_id, plan_id, duracion_dias, metricas_iot_iniciales}` | Inicio de período de adaptación | KIZUSHI, NOTIFY (monitoreo iniciado) | SHA-512 + ML-DSA |
| **AlertaAdaptacion** | `{adaptacion_id, tipo_alerta, score_adaptacion, recomendaciones}` | Score de adaptación < 50 | KIZUSHI, NOTIFY (alerta a equipo), VITA (evaluación clínica) | SHA-512 + ML-DSA |
| **TransferenciaEjecutada** | `{transferencia_id, plan_id, responsable_anterior, responsable_nuevo, smart_contract_address}` | Transferencia legal completada | KIZUSHI, HITO (actualiza permisos), NOTIFY | SHA-512 + ML-DSA |
| **CertificadoRetiroEmitido** | `{certificado_id, plan_id, vc_id, tipo, firma_pqc}` | Certificado de retiro emitido | KIZUSHI, NOTIFY (envío a actores), MATCH (si es adopción) | SHA-512 + ML-DSA |
| **SeguimientoCompletado** | `{seguimiento_id, certificado_id, hito, evaluacion, recomendaciones}` | Visita de seguimiento completada | KIZUSHI, NOTIFY (recordatorio próximo hito) | SHA-512 + ML-DSA |
| **ReversibilidadEvaluada** | `{reevaluacion_id, certificado_id, decision, plan_rehabilitacion}` | Reevaluación de reversibilidad completada | KIZUSHI, KAIFUKU (si es reversible), NOTIFY | SHA-512 + ML-DSA |
| **ProcesoCerrado** | `{cierre_id, plan_id, resultado, lecciones_aprendidas}` | Cierre formal del proceso de transición | KIZUSHI (archivo inmutable), NOTIFY | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml SHUTEN_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor SHŪTEN v2.0

actor VeterinarioGeriatra
participant "SHŪTEN Service" as SHUTEN
participant "Digital Twin\n(Envejecimiento)" as DT
participant "ML Platform\n(Predictivo)" as ML
participant "Smart Contract\n(Transferencia Legal)" as SC
participant "Crypto Module\n(Agile + PQC)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY

VeterinarioGeriatra -> SHUTEN : 1. POST /evaluaciones-geriatricas\n(EvaluarGeriátricoDTO)
SHUTEN -> ML : 2. Predice envejecimiento\n(Digital Twin)
ML --> SHUTEN : 3. Predicción: 5 años\nesperanza de vida
SHUTEN -> Crypto : 4. Firma evaluación\n(Ed25519 + ML-DSA)
Crypto --> SHUTEN : 5. Firma híbrida PQC
SHUTEN -> KIZUSHI : 6. Persiste evento\n(EvaluacionGeriátricaCompletada)
KIZUSHI -> KIZUSHI : 7. Sella con hash\n(SHA-512 encadenado)
SHUTEN -> MQ : 8. Publica evento
MQ -> NOTIFY : 9. Notifica a equipo\n"Evaluación completada"
SHUTEN --> VeterinarioGeriatra : 10. Response 201\n(Evaluación registrada)

VeterinarioGeriatra -> SHUTEN : 11. POST /transferencias-legales\n(EjecutarTransferenciaDTO)
SHUTEN -> SC : 12. Ejecuta Smart Contract\n(transferencia responsabilidad)
SC --> SHUTEN : 13. Transferencia confirmada\n(blockchain tx)
SHUTEN -> Crypto : 14. Firma transferencia\n(PQC)
Crypto --> SHUTEN : 15. Firma válida
SHUTEN -> KIZUSHI : 16. Persiste evento\n(TransferenciaEjecutada)
SHUTEN -> MQ : 17. Publica evento
MQ -> HITO : 18. Actualiza permisos\n(nuevo responsable)
MQ -> NOTIFY : 19. Notifica a actores\n"Transferencia completada"
SHUTEN --> VeterinarioGeriatra : 20. Response 201\n(Transferencia ejecutada)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Plan de Transición

```plantuml
@startuml SHUTEN_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Plan de Transición (SHŪTEN) v2.0

[*] --> EvaluacionGeriátrica : "Equino ingresa post-rehab\no vida activa"

EvaluacionGeriátrica --> EvaluacionCompatibilidad : "Evaluación completada\n(score geriátrico)"
EvaluacionGeriátrica --> DerivadoVITA : "Requiere tratamiento\nclínico geriátrico"

EvaluacionCompatibilidad --> DecisionDocumentada : "Compatibilidad evaluada\n(destino determinado)"
EvaluacionCompatibilidad --> ReevaluacionNecesaria : "Score < 70\n(requiere más datos)"

ReevaluacionNecesaria --> EvaluacionCompatibilidad : "Nuevos datos\ndisponibles"

DecisionDocumentada --> PlanCreado : "Decisión formalizada\n(plan SMART definido)"

PlanCreado --> PreparacionIniciada : "Período de preparación\n(2-4 semanas)"
PreparacionIniciada --> TrasladoEjecutado : "Preparación completada\n(traslado ejecutado)"

TrasladoEjecutado --> AdaptacionIniciada : "Llegada a destino\n(período 30-90 días)"
AdaptacionIniciada --> AdaptacionConProblemas : "Score adaptación < 50\n(alertas activas)"
AdaptacionIniciada --> AdaptacionCompletada : "Score adaptación > 70\n(30-90 días)"

AdaptacionConProblemas --> IntervencionRequerida : "VITA/KAIFUKU intervienen\n(ajuste plan)"
IntervencionRequerida --> AdaptacionIniciada : "Problemas resueltos\n(continúa adaptación)"
IntervencionRequerida --> ReversibilidadEvaluada : "Sin mejora\n(reversibilidad)"

AdaptacionCompletada --> TransferenciaEjecutada : "Smart Contract ejecutado\n(responsabilidad transferida)"

TransferenciaEjecutada --> CertificadoEmitido : "Certificado de retiro\nemitido (VC + PQC)"

CertificadoEmitido --> SeguimientoIniciado : "Seguimiento post-transición\n(30/90/180/365 días)"
SeguimientoIniciado --> ReversibilidadEvaluada : "Equino mejora\n(reevaluación ML)"
SeguimientoIniciado --> ProcesoCerrado : "Todos los hitos\ncompletados"

ReversibilidadEvaluada --> DerivadoKAIFUKU : "Reversible\n(KAIFUKU asume)"
ReversibilidadEvaluada --> SeguimientoIniciado : "No reversible\n(continúa seguimiento)"

DerivadoVITA --> [*] : "VITA resuelve y\nre-ingresa a SHŪTEN"
DerivadoKAIFUKU --> [*] : "KAIFUKU ejecuta\nrehabilitación"
ProcesoCerrado --> [*] : "Expediente sellado\n(KIZUSHI WORM)"

note right of EvaluacionGeriátrica
  ML Predictivo + Digital Twin
  Evaluación completa:
  física, dental, locomotora,
  visual, auditiva, cognitiva
end note

note right of AdaptacionIniciada
  IoT monitorea:
  actividad, sueño, alimentación
  Score adaptación calculado
end note

note right of TransferenciaEjecutada
  Smart Contract ejecutado
  Responsabilidad transferida
  Inmutable en blockchain
end note

note right of CertificadoEmitido
  Verifiable Credential
  Firma híbrida PQC
  Validez legal 20+ años
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **EvaluacionGeriátrica** | EvaluacionCompatibilidad | GeriatricaCompletada | Score geriátrico calculado, Digital Twin inicializado | Ed25519 + ML-DSA |
| **EvaluacionGeriátrica** | DerivadoVITA | RequiereTratamiento | Condición clínica inestable requiere intervención | Ed25519 + ML-DSA |
| **EvaluacionCompatibilidad** | DecisionDocumentada | CompatibilidadEvaluada | Score compatibilidad > 70, destino determinado | Ed25519 + ML-DSA |
| **EvaluacionCompatibilidad** | ReevaluacionNecesaria | ScoreInsuficiente | Score < 70, requiere más datos | Ed25519 + ML-DSA |
| **DecisionDocumentada** | PlanCreado | PlanInicializado | Hitos SMART definidos, responsables asignados | Ed25519 + ML-DSA |
| **PlanCreado** | PreparacionIniciada | PreparacionComenzada | Instalaciones evaluadas, equipo notificado | Ed25519 + ML-DSA |
| **PreparacionIniciada** | TrasladoEjecutado | TrasladoCompletado | Documentación sanitaria completa, GPS activo | Ed25519 + ML-DSA |
| **TrasladoEjecutado** | AdaptacionIniciada | LlegadaADestino | Equino en instalación, IoT configurado | Ed25519 + ML-DSA |
| **AdaptacionIniciada** | AdaptacionConProblemas | ScoreBajoDetectado | Score adaptación < 50 por > 7 días | Ed25519 + ML-DSA |
| **AdaptacionIniciada** | AdaptacionCompletada | PeriodoCompletado | 30-90 días completados, score > 70 | Ed25519 + ML-DSA |
| **AdaptacionConProblemas** | IntervencionRequerida | IntervencionIniciada | VITA/KAIFUKU notificados, plan de intervención definido | Ed25519 + ML-DSA |
| **IntervencionRequerida** | AdaptacionIniciada | ProblemasResueltos | Score adaptación > 50, problemas resueltos | Ed25519 + ML-DSA |
| **IntervencionRequerida** | ReversibilidadEvaluada | SinMejora | Score < 50 por > 30 días sin mejora | Ed25519 + ML-DSA |
| **AdaptacionCompletada** | TransferenciaEjecutada | SmartContractEjecutado | Transferencia legal completada, blockchain tx confirmada | Ed25519 + ML-DSA |
| **TransferenciaEjecutada** | CertificadoEmitido | VCEmitido | Certificado generado con firma híbrida PQC | Ed25519 + ML-DSA |
| **CertificadoEmitido** | SeguimientoIniciado | PrimerHitoProgramado | Visita de 30 días programada | Ed25519 + ML-DSA |
| **SeguimientoIniciado** | ReversibilidadEvaluada | EquinoMejora | ML predice mejora significativa, veterinario confirma | Ed25519 + ML-DSA |
| **SeguimientoIniciado** | ProcesoCerrado | TodosHitosCompletados | Visitas 30/90/180/365 completadas, lecciones documentadas | Ed25519 + ML-DSA |
| **ReversibilidadEvaluada** | DerivadoKAIFUKU | ReversibleConfirmado | KAIFUKU acepta equino, plan de rehabilitación definido | Ed25519 + ML-DSA |
| **ReversibilidadEvaluada** | SeguimientoIniciado | NoReversible | Reevaluación confirma no reversibilidad | Ed25519 + ML-DSA |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición AdaptacionIniciada -> AdaptacionConProblemas con ML
interface TransicionProblemasAdaptacionContext {
  metricasHistoricas: Array<{
    fecha: datetime;
    actividad: number; // 0-100
    sueño_horas: number;
    alimentacion_kg: number;
    score_conductual: number; // 0-100
  }>;
  prediccionML: {
    probabilidad_problemas: number; // 0-1
    factores_riesgo: string[];
    modelo_version: string;
  };
  evaluacionHumana: {
    veterinario_id: UUID;
    etologo_id: UUID;
    confirma_problemas: boolean;
    observaciones: string;
  };
  duracion_dias: number;
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
  };
}

function puedeDeclararProblemasAdaptacion(plan: PlanTransicion, contexto: TransicionProblemasAdaptacionContext): boolean {
  // Guarda 1: ML debe predecir probabilidad de problemas > 60%
  if (contexto.prediccionML.probabilidad_problemas < 0.6) {
    return false;
  }
  
  // Guarda 2: Debe haber al menos 7 días de datos históricos
  if (contexto.duracion_dias < 7) {
    return false;
  }
  
  // Guarda 3: Debe haber al menos 7 puntos de datos históricos
  if (contexto.metricasHistoricas.length < 7) {
    return false;
  }
  
  // Guarda 4: Evaluación humana debe confirmar los problemas (IA no decide sola)
  if (!contexto.evaluacionHumana.confirma_problemas) {
    return false;
  }
  
  // Guarda 5: Tanto veterinario como etólogo deben estar involucrados
  if (!contexto.evaluacionHumana.veterinario_id || !contexto.evaluacionHumana.etologo_id) {
    return false;
  }
  
  // Guarda 6: Firma PQC válida requerida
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
@startuml SHUTEN_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración SHŪTEN ↔ SHUGO IAM v2.0

package "HAYATE - SHŪTEN Engine" {
    rectangle "SHŪTEN Service" as SHUTEN
    rectangle "Plan Aggregate" as Plan
    rectangle "Smart Contract\n(Transferencia Legal)" as SC
    rectangle "Crypto Module\n(Agile + PQC)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
SHUTEN --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> SHUTEN : "2. Token válido + claims"

' Flujo de autorización
SHUTEN --> TORII : "3. Evalúa permiso\n(ej: 'retiro:ejecutar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: veterinario → equino)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> SHUTEN : "6. Decisión de acceso"

' Flujo de transferencia legal
SHUTEN --> SC : "7. Ejecuta Smart Contract\n(transferencia responsabilidad)"
SC --> SHUTEN : "8. Transferencia confirmada\n(blockchain tx)"

' Flujo de firma PQC
SHUTEN --> Crypto : "9. Solicita firma\nhíbrida PQC"
Crypto --> Crypto : "10. Firma con\nEd25519 + ML-DSA"
Crypto --> SHUTEN : "11. Firma híbrida"

' Registro de eventos de auditoría
SHUTEN --> KIZUSHI : "12. Log de acción\n(veterinario + equino\n+ transferencia + firma PQC)"

@enduml
```

### 6.2. Roles y Permisos en SHŪTEN

| Rol SHUGO | Permisos en SHŪTEN | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Veterinario_Geriatra** | CRUD completo de evaluaciones geriátricas, planes de transición, certificados | Tenant propio | OIDC + ReBAC |
| **Etologo** | Evaluaciones de compatibilidad con otros equinos, período de adaptación | Tenant propio | OIDC + ReBAC |
| **Coordinador_Transicion** | Gestión de planes de transición, traslados, seguimientos | Tenant propio | OIDC + ABAC |
| **Inspector_Instalaciones** | Evaluación de instalaciones destino | Tenant propio | OIDC + ABAC |
| **Adoptante** | Lectura limitada de plan de transición (solo equino asignado) | Equino específico | OIDC + JIT + ZKP |
| **Santuario_Receptor** | Lectura de plan de transición, registro de métricas de adaptación | Equinos recibidos | OIDC + ABAC |
| **Auditor_Externo** | Lectura completa de planes y transferencias (logs de auditoría) | Tenant asignado | OIDC + WORM |
| **Legal_Counsel** | Gestión de Smart Contracts de transferencia legal | Global | OIDC + Blockchain |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.retiro:leer`, `hayate.retiro:escribir`, `hayate.certificados:emit`, `hayate.transferencia:ejecutar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `veterinario_geriatra:tipo:id → equino:tipo:id` con relación `puede_evaluar_retiro`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_plan != 'Cerrado' OR rol == 'Auditor'`

**Smart Contracts:**
- Plataforma: Ethereum / Polygon (según jurisdicción)
- Función: Transferencia de responsabilidad legal inmutable
- Cláusulas: Condiciones de cuidado, seguimiento, devolución
- Audit: Todo contrato se registra en KIZUSHI con firma PQC

**Acceso JIT para Adoptantes:**
- Workflow: Solicitud → Aprobación (Coordinador Transición) → Acceso temporal (2h) → Expiración automática
- Audit: Todo acceso JIT se registra en KIZUSHI con firma PQC

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **IoT Ingestion** | Time Series DB + Streaming | InfluxDB para métricas de adaptación, Apache Kafka para streaming |
| **ML Predictivo** | Model serving escalable | TensorFlow Serving para evaluaciones geriátricas |
| **Smart Contracts** | Blockchain Layer 2 | Polygon para transferencias legales (bajo costo, alta velocidad) |
| **Caché** | Multi-layer caching | Redis para sesiones y read models frecuentes |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |
| **Digital Twin** | Simulation engine | Modelos de simulación ejecutándose en paralelo por equino |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura plan)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (evaluación geriátrica)** | < 500ms (con ML) | Prometheus + Grafana |
| **Latencia p95 (firma PQC)** | < 50ms | Application metrics |
| **Latencia Smart Contract** | < 30s (confirmación blockchain) | Blockchain metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **IoT data ingestion** | < 5s desde dispositivo a dashboard | Streaming metrics |
| **ML Predictivo (geriátrico)** | < 2s por evaluación | AI metrics |
| **Emisión de Certificado VC** | < 5s (PDF firmado PQC) | Application metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Planes de transición activos** | 200 | 10,000 | Capacidad de coordinadores |
| **Evaluaciones geriátricas por día** | 50 | 2,000 | Tiempo de evaluación completa |
| **Períodos de adaptación activos** | 100 | 5,000 | Capacidad de monitoreo IoT |
| **Métricas IoT por equino/hora** | 1,000 | 50,000 | Almacenamiento en Time Series DB |
| **Smart Contracts ejecutados por día** | 50 | 2,000 | Costo de transacciones blockchain |
| **Certificados emitidos por día** | 50 | 2,000 | Costo de firma PQC |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |
| **Modelos ML por tenant** | 5 | 200 | GPU resources |

---

## 8. ADRs del Motor

### 8.1. ADR-SHU-001: Digital Twin de Envejecimiento para Predicción Geriátrica

- **Estado**: Aceptado
- **Contexto**: Necesidad de predecir envejecimiento y deterioro geriátrico para planificar transición oportuna
- **Decisión**: Crear un Digital Twin de envejecimiento por equino que simule deterioro basándose en datos históricos, genética y condiciones de vida
- **Consecuencias**:
  - ✅ Predicción proactiva de necesidades geriátricas
  - ✅ Planificación de transición antes de crisis
  - ✅ Personalización de planes de retiro
  - ⚠️ Requiere infraestructura de simulación y datos históricos extensos
  - ⚠️ Complejidad de calibración de modelos por raza y condiciones

### 8.2. ADR-SHU-002: Smart Contracts para Transferencia de Responsabilidad Legal

- **Estado**: Aceptado
- **Contexto**: La transferencia de responsabilidad legal debe ser inmutable, verificable y ejecutable automáticamente
- **Decisión**: Implementar Smart Contracts en blockchain (Polygon) para gestionar transferencias de responsabilidad legal entre partes
- **Consecuencias**:
  - ✅ Transferencia legal inmutable y verificable
  - ✅ Ejecución automática de cláusulas (devolución, seguimiento)
  - ✅ Transparencia total para todas las partes
  - ⚠️ Complejidad de implementación de Smart Contracts
  - ⚠️ Costo de transacciones blockchain (mitigado con Layer 2)
  - ⚠️ Requiere educación legal sobre blockchain

### 8.3. ADR-SHU-003: Período de Adaptación Monitoreado con IoT (30-90 días)

- **Estado**: Aceptado
- **Contexto**: La adaptación a nuevo entorno es crítica; problemas no detectados temprano pueden llevar a reincidencia
- **Decisión**: Implementar período de adaptación de 30-90 días con monitoreo IoT continuo (actividad, sueño, alimentación) y alertas automáticas
- **Consecuencias**:
  - ✅ Detección temprana de problemas de adaptación
  - ✅ Intervención proactiva antes de crisis
  - ✅ Datos objetivos para evaluar éxito de transición
  - ⚠️ Requiere infraestructura IoT en instalaciones receptoras
  - ⚠️ Costo de dispositivos IoT y monitoreo
  - ⚠️ Privacidad de datos en instalaciones de terceros

### 8.4. ADR-SHU-004: Reversibilidad del Retiro con Reevaluación ML

- **Estado**: Aceptado
- **Contexto**: Algunos equinos retirados pueden mejorar y volver a vida activa; se necesita mecanismo objetivo de reevaluación
- **Decisión**: Implementar reevaluación de reversibilidad con ML predictivo + evaluación veterinaria; si el equino mejora significativamente, puede volver a vida activa tras rehabilitación
- **Consecuencias**:
  - ✅ Oportunidad de mejorar calidad de vida del equino
  - ✅ Decisiones basadas en datos objetivos, no solo emoción
  - ✅ Trazabilidad completa del proceso de reversibilidad
  - ⚠️ Requiere coordinación con KAIFUKU para rehabilitación
  - ⚠️ Riesgo de "ida y vuelta" si no se calibra bien
  - ⚠️ Complejidad de criterios de reversibilidad

### 8.5. ADR-SHU-005: Evaluación de Compatibilidad con Otros Equinos (Dinámica Social)

- **Estado**: Aceptado
- **Contexto**: La convivencia con otros equinos es crítica para bienestar; incompatibilidades pueden llevar a lesiones o estrés
- **Decisión**: Implementar evaluación de compatibilidad social con análisis de video (dominancia, sumisión, agresividad) y ML para predecir dinámica de grupo
- **Consecuencias**:
  - ✅ Prevención de conflictos sociales en grupo
  - ✅ Mejor bienestar para equinos en convivencia
  - ✅ Reducción de lesiones por incompatibilidad
  - ⚠️ Requiere dataset de comportamiento social equino
  - ⚠️ Complejidad de análisis de video en tiempo real
  - ⚠️ Dinámica social puede cambiar con el tiempo

### 8.6. ADR-SHU-006: Certificado de Retiro como Verifiable Credential con PQC

- **Estado**: Aceptado
- **Contexto**: El certificado de retiro debe ser verificable por terceros (adoptantes, santuarios, autoridades) y mantener validez legal por 20+ años
- **Decisión**: Emitir certificado de retiro como W3C Verifiable Credential con firma híbrida PQC (Ed25519 + ML-DSA)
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
| **EPIC 05 README** | `05_EPIC_Transicion_y_Retiro_Equino/00_README.md` | Índice del EPIC |
| **Domain Model** | `05_EPIC_Transicion_y_Retiro_Equino/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Transition Protocol** | `05_EPIC_Transicion_y_Retiro_Equino/02_SHU_Transition_Protocol.md` | Protocolo de transición |
| **Business Rules** | `05_EPIC_Transicion_y_Retiro_Equino/03_Business_Rules_Catalog.md` | Reglas BR-SHU-XXX |
| **Geriatric Assessment Standards** | `05_EPIC_Transicion_y_Retiro_Equino/04_Geriatric_Assessment_Standards.md` | Estándares de evaluación geriátrica |
| **Data Dictionary** | `05_EPIC_Transicion_y_Retiro_Equino/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `05_EPIC_Transicion_y_Retiro_Equino/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Adaptation Period Strategy** | `05_EPIC_Transicion_y_Retiro_Equino/11_Adaptation_Period_Strategy.md` | Estrategia de período de adaptación |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor SHŪTEN

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **SHU-01** | Ejecutar Evaluación Geriátrica Integral | 🔴 Sí | ML Predictivo, Digital Twin |
| **SHU-02** | Evaluar Compatibilidad con Destino (Santuario, Adopción, Trabajo Ligero) | 🔴 Sí | ML Matching, Smart Contracts |
| **SHU-03** | Evaluar Compatibilidad con Otros Equinos (Compañía) | 🟡 Fase 2 | Behavioral AI, Video Analysis |
| **SHU-04** | Documentar Decisión de Retiro (Acta Formal) | 🔴 Sí | PQC, W3C VC |
| **SHU-05** | Diseñar Plan de Transición Personalizado | 🔴 Sí | Domain-Driven Design |
| **SHU-06** | Diseñar Plan Nutricional Geriátrico | 🟡 Fase 2 | Integración TENPO |
| **SHU-07** | Evaluar Instalaciones Destino (Santuario o Adoptante) | 🔴 Sí | IoT, Computer Vision |
| **SHU-08** | Gestionar Período de Preparación Pre-Transición | 🟡 Fase 2 | IoT monitoring |
| **SHU-09** | Ejecutar Transición Física del Equino (Traslado) | 🔴 Sí | GPS tracking, PQC |
| **SHU-10** | Gestionar Período de Adaptación al Nuevo Entorno | 🔴 Sí | IoT, ML de adaptación |
| **SHU-11** | Gestionar Transferencia de Responsabilidad Legal | 🔴 Sí | Smart Contracts, PQC |
| **SHU-12** | Emitir Certificado de Retiro Formal | 🔴 Sí | W3C VC, PQC |
| **SHU-13** | Ejecutar Seguimiento Post-Transición | 🔴 Sí | IoT, Automated reporting |
| **SHU-14** | Gestionar Reevaluación (Si el Retiro es Reversible) | 🟡 Fase 2 | ML Predictivo |
| **SHU-15** | Cerrar Formalmente el Proceso de Transición | 🔴 Sí | PQC, WORM |

### 9.3. Motores Relacionados

| Motor | Relación con SHŪTEN | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **UMA** | Proporciona identidad y estado 'Activo' | API REST (GET /equinos/{id}) | DIDs |
| **VITA** | Entrega evaluación clínica geriátrica; recibe solicitudes de tratamiento | Event (EvaluacionGeriátricaCompletada), API (plan tratamiento) | FHIR, IoT |
| **KAIFUKU** | Entrega equino rehabilitado; recibe propuesta de reversibilidad | Event (CertificadoEmitido → DerivadoKAIFUKU) | ML Predictivo |
| **MATCH** | Consulta compatibilidad con adoptante; recibe VC de aptitud | API REST (GET /equinos/{id}/compatibilidad) | Smart Contracts |
| **TENPO** | Proporciona instalaciones para evaluación; recibe asignación de equino | API REST (POST /instalaciones/evaluar) | IoT |
| **MEMORIA** | Notifica fallecimiento durante transición | Event (FallecimientoDuranteTransicion) | PQC, LTV |
| **HITO** | Gestiona identidad de adoptantes y santuarios receptores | SHUGO IAM (OIDC) | JIT Access, ZKP |
| **KIZUSHI** | Sella todos los eventos de SHŪTEN | Event Sourcing (hash encadenado) | SHA-512, ML-DSA |
| **AI Platform** | Entrena modelos geriátricos y de adaptación | gRPC / Event-driven | ML Predictivo, Digital Twin |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor SHŪTEN |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Digital Twin de envejecimiento para predicción geriátrica, Smart Contracts para transferencia de responsabilidad legal, período de adaptación monitoreado con IoT (30-90 días), reversibilidad del retiro con reevaluación ML, evaluación de compatibilidad con otros equinos (dinámica social), W3C Verifiable Credentials para certificados de retiro, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA), ML Predictivo para evaluaciones geriátricas y de adaptación. Actualización de API a v2, nuevos eventos de dominio (12 eventos), nuevos ADRs (001-006). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`05_EPIC_Transicion_y_Retiro_Equino/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`05_EPIC_Transicion_y_Retiro_Equino/03_Business_Rules_Catalog.md`)
- **Anexo C:** Estándares de evaluación geriátrica (`05_EPIC_Transicion_y_Retiro_Equino/04_Geriatric_Assessment_Standards.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Protocolo de Transición y Máquina de Estados (`05_EPIC_Transicion_y_Retiro_Equino/02_SHU_Transition_Protocol.md`)
- **Anexo H:** Estrategia de Período de Adaptación (`05_EPIC_Transicion_y_Retiro_Equino/11_Adaptation_Period_Strategy.md`)

---

<div align="center">
<i>終点 — "Punto Final / Destino" — El puente hacia el destino final en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>