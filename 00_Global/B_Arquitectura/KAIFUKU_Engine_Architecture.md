# KAIFUKU Engine Architecture — Motor de Rehabilitación y Bienestar Equino

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** KAIFUKU (回復) — Recuperación  
> **EPIC:** 04_EPIC_Rehabilitacion_y_Bienestar_Equino  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, etólogos, veterinarios rehabilitadores, auditores técnicos y criptográficos  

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

### 1.1. ¿Qué es el Motor KAIFUKU?

**KAIFUKU (回復)** es el motor de **Rehabilitación y Bienestar Equino** de HAYATE. Es el **puente terapéutico** que transforma un equino rescatado o en crisis en un animal apto para su destino final (adopción, santuario permanente o vida activa). KAIFUKU gestiona la recuperación física, conductual y nutricional, incorporando tecnologías de vanguardia como **Digital Twin para simulación de recuperación**, **Computer Vision para evaluación automatizada del dolor (HGS)**, **IoT para monitoreo continuo**, **Federated Learning para protocolos de rehabilitación** y **criptografía post-cuántica** para la validez legal de certificados de aptitud.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Evaluación Baseline (Línea Base)** | Evaluación profunda D+3 a D+7 post-rescate | 🔴 Crítica | FHIR, IoT, Digital Twin |
| **Planes de Rehabilitación SMART** | Objetivos específicos, medibles, alcanzables, relevantes y temporales | 🔴 Crítica | Domain-Driven Design |
| **Rehabilitación Física** | Fisioterapia, hidroterapia, ejercicios progresivos | 🔴 Crítica | IoT wearables, CV |
| **Rehabilitación Conductual (Etología)** | Desensibilización, contracondicionamiento, socialización | 🔴 Crítica | Video analysis, ML |
| **Gestión del Dolor (HGS)** | Escala Horse Grimace Scale automatizada | 🔴 Crítica | Computer Vision, ML |
| **Planes Nutricionales de Recuperación** | Dietas específicas para rehabilitación (no clínicas) | 🟡 Alta | Integración TENPO |
| **Registro de Sesiones y Métricas** | Trazabilidad completa del progreso diario | 🔴 Crítica | Event Sourcing |
| **Gestión de Recaídas** | Ajuste dinámico de planes ante retrocesos | 🔴 Crítica | ML Predictivo |
| **Evaluación de Calidad de Vida (QoL)** | Soporte para decisiones de eutanasia ética | 🔴 Crítica | IA de QoL, Digital Twin |
| **Evaluación de Aptitud Post-Rehab** | Determinación de destino (adopción, retiro, etc.) | 🔴 Crítica | ML Matching |
| **Sesiones de Bonding Pre-Adopción** | Evaluación de compatibilidad con adoptantes | 🟡 Alta | Smart Contracts |
| **Certificación de Rehabilitación** | Emisión de VC de aptitud con firma PQC | 🔴 Crítica | W3C VC, Ed25519 + ML-DSA |

### 1.3. Principios de Diseño

1. **Recuperación Basada en Evidencia**: Todo plan de rehabilitación se fundamenta en datos clínicos y etológicos verificables.
2. **IA Asistida, Humano Decisor**: La IA sugiere ajustes de plan y detecta recaídas, pero el etólogo/veterinario decide.
3. **Monitoreo Continuo e Invisible**: IoT y Computer Vision recogen datos sin estresar al animal.
4. **Privacidad Colaborativa**: Federated Learning permite mejorar protocolos de rehabilitación entre santuarios sin compartir datos sensibles.
5. **Bienestar Integral**: La rehabilitación no es solo física; incluye salud mental, socialización y confianza.
6. **Trazabilidad Inmutable**: Cada sesión, cada cambio de plan, cada evaluación de dolor queda registrada con firma PQC.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor KAIFUKU

**KAIFUKU es dueño de:**
- Evaluación baseline post-rescate (D+3 a D+7)
- Planes de rehabilitación (física, conductual, nutricional)
- Registro y seguimiento de sesiones de rehabilitación
- Evaluación del dolor (HGS) y calidad de vida (QoL)
- Gestión de recaídas y ajustes de planes
- Evaluación de aptitud post-rehabilitación
- Sesiones de bonding pre-adopción
- Certificados de rehabilitación completada (Verifiable Credentials)
- Modelos de IA para predicción de recuperación

**KAIFUKU NO es dueño de:**
- Tratamiento clínico agudo (→ VITA)
- Identidad y estado vital del equino (→ UMA)
- Logística de instalaciones y paddocks (→ TENPO)
- Proceso formal de adopción y matching algorítmico (→ MATCH)
- Plan de transición a retiro geriátrico (→ SHŪTEN)
- Fallecimiento y necropsia (→ MEMORIA)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Dolor y analgesia** | VITA (VIT-09) | **KAIFUKU mide** el dolor (HGS) y evalúa el impacto en la rehabilitación; **VITA prescribe y administra** la analgesia. Contrato: `DolorEvaluado` → `AnalgesiaAjustada`. |
| **Nutrición de recuperación vs. clínica** | VITA (VIT-07) | **VITA prescribe** dietas para patologías agudas (renal, hepática); **KAIFUKU diseña** planes nutricionales para ganancia de peso, condición corporal y energía de rehabilitación. |
| **Herraje rutinario vs. terapéutico** | TENPO (TEN-08) | **TENPO registra** el mantenimiento rutinario; **KAIFUKU prescribe** herraje terapéutico específico para rehabilitación de lesiones locomotoras. |
| **Aptitud para adopción vs. Matching** | MATCH (MAT-08) | **KAIFUKU evalúa** la aptitud clínica, conductual y física (score de aptitud); **MATCH utiliza** ese score como input para el algoritmo de compatibilidad con adoptantes. |
| **Retiro por lesión vs. Retiro geriátrico** | SHŪTEN (SHU-01) | **KAIFUKU determina** si el equino no puede rehabilitarse para vida activa; **SHŪTEN ejecuta** el proceso formal de transición a retiro/santuario. |
| **Eutanasia por calidad de vida** | MEMORIA (MEM-02), VITA (VIT-17) | **KAIFUKU detecta** QoL < 4 de forma persistente y propone eutanasia; **VITA valida** clínicamente; **MEMORIA ejecuta** el protocolo formal. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml KAIFUKU_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor KAIFUKU — HAYATE (疾風) v2.0

package "Motor KAIFUKU (Límites del Motor)" {
    rectangle "Evaluación Baseline\n(D+3 a D+7)" as Baseline
    rectangle "Planes de Rehabilitación\n(SMART + Digital Twin)" as Planes
    rectangle "Sesiones de Rehabilitación\n(Física y Conductual)" as Sesiones
    rectangle "Evaluación del Dolor\n(HGS + Computer Vision)" as Dolor
    rectangle "Gestión de Recaídas\n(ML Predictivo)" as Recaidas
    rectangle "Calidad de Vida (QoL)\n(Soporte Eutanasia Ética)" as QoL
    rectangle "Evaluación de Aptitud\n(Post-Rehab)" as Aptitud
    rectangle "Bonding Pre-Adopción\n(Compatibilidad)" as Bonding
    rectangle "Certificación de Rehabilitación\n(VC + PQC)" as Certificacion
}

package "Motores Externos (Fuera de KAIFUKU)" {
    rectangle "VITA\n(Clínica Aguda + FHIR)" as VITA
    rectangle "UMA\n(Identidad + Estado Vital)" as UMA
    rectangle "TENPO\n(Instalaciones + Paddocks)" as TENPO
    rectangle "MATCH\n(Adopción + Algoritmo)" as MATCH
    rectangle "SHŪTEN\n(Retiro Geriátrico)" as SHUTEN
    rectangle "MEMORIA\n(Fallecimiento + Eutanasia)" as MEMORIA
    rectangle "AI Platform\n(Federated Learning)" as AI
}

' Relaciones
VITA --> KAIFUKU : "Entrega equino estabilizado\n(D+3 asume KAIFUKU)"
KAIFUKU --> VITA : "Solicita ajuste de analgesia\nbasado en HGS"
UMA --> KAIFUKU : "Proporciona identidad\ny estado 'En Rehabilitación'"
KAIFUKU --> UMA : "Solicita cambio a 'Activo'\no 'Retirado'"
TENPO --> KAIFUKU : "Asigna paddock/box\npara rehabilitación"
KAIFUKU --> TENPO : "Requiere instalaciones\nespecíficas (ej: hidroterapia)"
MATCH --> KAIFUKU : "Consulta score de aptitud\npara matching"
KAIFUKU --> MATCH : "Emite VC de aptitud\npara adopción"
SHUTEN --> KAIFUKU : "Consulta historial\nde rehabilitación"
MEMORIA --> KAIFUKU : "Solicita evaluación QoL\npara eutanasia ética"
AI --> KAIFUKU : "Entrena modelos de rehab\n(Federated Learning)"
KAIFUKU --> AI : "Comparte gradientes\n(sin datos sensibles)"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml KAIFUKU_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor KAIFUKU (Rehabilitación) v2.0

entity "PlanRehabilitacion" as Plan {
    * id: UUID
    --
    equino_id: UUID
    tipo: enum(Fisica, Conductual, Nutricional, Mixto)
    fecha_inicio: date
    fecha_fin_estimada: date
    estado: enum(Activo, Pausado, Completado, Recaida)
    baseline_dto: JSONB (FHIR)
    objetivos_smart: JSONB
    digital_twin_ref: UUID
    veterinario_responsable: UUID
    etologo_responsable: UUID
    firma_pqc: JSONB
}

entity "ObjetivoSMART" as SMART {
    * id: UUID
    --
    plan_id: UUID
    descripcion: string
    especifico: string
    medible: string
    alcanzable: boolean
    relevante: boolean
    temporal: date
    estado: enum(Pendiente, EnProgreso, Logrado, Fallido)
}

entity "SesionRehabilitacion" as Sesion {
    * id: UUID
    --
    plan_id: UUID
    fecha: datetime
    tipo: enum(Fisioterapia, Hidroterapia, Ejercicio, Desensibilizacion, Socializacion)
    duracion_minutos: integer
    intensidad: enum(Baja, Media, Alta)
    respuestas_equino: JSONB (IoT, CV)
    incidencias: text
    profesional_a_cargo: UUID
    firma_pqc: JSONB
}

entity "EvaluacionDolor" as Dolor {
    * id: UUID
    --
    sesion_id: UUID
    equino_id: UUID
    hgs_score: integer (0-12)
    hgs_componentes: JSONB (Orejas, Ojos, Hocico, etc.)
    metodo: enum(Manual, ComputerVision, Hibrido)
    cv_confianza: float
    timestamp: datetime
    firma_pqc: JSONB
}

entity "RegistroNutricional" as Nutricion {
    * id: UUID
    --
    plan_id: UUID
    fecha: date
    tipo_alimento: string
    cantidad_kg: decimal
    suplementos: JSONB
    consumo_real: decimal
    condicion_corporal_bcs: integer (1-9)
}

entity "EvaluacionConductual" as Conducta {
    * id: UUID
    --
    equino_id: UUID
    fecha: datetime
    estimulo: string
    respuesta: enum(Neutra, Miedo, Agresion, Curiosidad, Evitacion)
    intensidad: integer (1-5)
    video_ref: string
    etologo_id: UUID
}

entity "CertificadoRehabilitacion" as Certificado {
    * id: UUID
    --
    plan_id: UUID
    equino_id: UUID
    aptitud: enum(Adopcion, TrabajoLigero, SantuarioPermanente, NoApto)
    score_aptitud: integer (0-100)
    vc_id: UUID (W3C Verifiable Credential)
    firma_clasica: string (Ed25519)
    firma_pqc: string (ML-DSA)
    fecha_emision: date
    profesional_firmante: UUID
}

' Relaciones
Plan ||--o{ SMART : "contiene"
Plan ||--o{ Sesion : "genera"
Sesion ||--o| Dolor : "evalúa"
Plan ||--o{ Nutricion : "registra"
Plan ||--o{ Conducta : "evalúa"
Plan ||--o| Certificado : "emite"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **HGS_Score** | score (0-12), componentes (JSONB), metodo (enum) | Score calculado según protocolo Dalla Costa et al. |
| **SMART_Objective** | especifico, medible, alcanzable, relevante, temporal | Debe cumplir las 5 condiciones para ser válido |
| **QoL_Score** | score (0-10), componentes (dolor, movilidad, apetito, social) | Score < 4 activa protocolo de eutanasia ética |
| **BCS_Score** | score (1-9), fecha_evaluacion | Escala Henneke estándar |
| **FirmaHibridaPQC** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161) | Ambas firmas válidas |
| **IoT_Metric** | tipo (frecuencia_cardiaca, movimiento, sueño), valor, unidad | Valor dentro de rango fisiológico equino |

### 3.3. Agregados

**Aggregate Root: PlanRehabilitacion**
- Controla el ciclo de vida completo de la rehabilitación de un equino.
- Valida que las sesiones y evaluaciones pertenezcan al plan activo.
- Emite eventos de dominio firmados con PQC.
- Coordina con el Digital Twin para predecir tiempos de recuperación.

**Invariantes del Aggregate:**
1. Un plan no puede tener sesiones futuras registradas.
2. El estado del plan solo puede cambiar mediante transiciones válidas (ej: no se puede cerrar sin evaluar aptitud).
3. Toda evaluación de dolor (HGS) debe tener un método definido (Manual, CV o Híbrido).
4. Los objetivos SMART deben ser evaluados periódicamente.
5. Si el QoL Score es < 4 por más de 7 días, se debe disparar evento de propuesta de eutanasia.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: KAIFUKU Engine API
  description: Motor de Rehabilitación y Bienestar con Digital Twin, IA y PQC
  version: 2.0.0

paths:
  /api/v2/planes-rehabilitacion:
    post:
      summary: Crear plan de rehabilitación con objetivos SMART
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

  /api/v2/planes/{id}/sesiones:
    post:
      summary: Registrar sesión de rehabilitación (con métricas IoT/CV)
      operationId: registrarSesion
      tags: [Sesion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarSesionDTO'
      responses:
        '201':
          description: Sesión registrada

  /api/v2/evaluaciones-dolor:
    post:
      summary: Evaluar dolor (HGS) manual o vía Computer Vision
      operationId: evaluarDolor
      tags: [Dolor]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EvaluarDolorDTO'
      responses:
        '201':
          description: Evaluación registrada

  /api/v2/planes/{id}/certificado:
    post:
      summary: Emitir Certificado de Rehabilitación como Verifiable Credential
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
    CrearPlanDTO:
      type: object
      required: [equino_id, tipo, objetivos_smart, baseline_dto]
      properties:
        equino_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Fisica, Conductual, Nutricional, Mixto]
        objetivos_smart:
          type: array
          items:
            $ref: '#/components/schemas/SMARTDTO'
        baseline_dto:
          type: object
          description: "Datos FHIR de la evaluación baseline"

    SMARTDTO:
      type: object
      required: [especifico, medible, alcanzable, relevante, temporal]
      properties:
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

    RegistrarSesionDTO:
      type: object
      required: [plan_id, tipo, duracion_minutos, intensidad]
      properties:
        plan_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Fisioterapia, Hidroterapia, Ejercicio, Desensibilizacion, Socializacion]
        duracion_minutos:
          type: integer
        intensidad:
          type: string
          enum: [Baja, Media, Alta]
        respuestas_equino:
          type: object
          description: "Métricas IoT y análisis CV de la sesión"

    EvaluarDolorDTO:
      type: object
      required: [equino_id, hgs_score, metodo]
      properties:
        equino_id:
          type: string
          format: uuid
        hgs_score:
          type: integer
          minimum: 0
          maximum: 12
        hgs_componentes:
          type: object
        metodo:
          type: string
          enum: [Manual, ComputerVision, Hibrido]
        cv_confianza:
          type: number
          format: float

    EmitirCertificadoDTO:
      type: object
      required: [plan_id, aptitud, score_aptitud, profesional_firmante, firma_pqc]
      properties:
        plan_id:
          type: string
          format: uuid
        aptitud:
          type: string
          enum: [Adopcion, TrabajoLigero, SantuarioPermanente, NoApto]
        score_aptitud:
          type: integer
          minimum: 0
          maximum: 100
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
| **PlanCreado** | `{plan_id, equino_id, tipo, objetivos_smart}` | Creación de plan de rehabilitación | KIZUSHI, Digital Twin (inicializa simulación) | SHA-512 + ML-DSA |
| **SesionRegistrada** | `{sesion_id, plan_id, tipo, duracion, metricas_iot}` | Registro de sesión de rehabilitación | KIZUSHI, AI Platform (ajuste de modelo) | SHA-512 + ML-DSA |
| **DolorEvaluado** | `{evaluacion_id, equino_id, hgs_score, metodo}` | Evaluación de dolor (HGS) | KIZUSHI, VITA (ajuste de analgesia), NOTIFY | SHA-512 + ML-DSA |
| **RecaidaDetectada** | `{plan_id, motivo, ajustes_requeridos}` | ML detecta retroceso en métricas | KIZUSHI, NOTIFY (alerta a equipo), VITA | SHA-512 + ML-DSA |
| **ObjetivoSMARTLogrado** | `{plan_id, objetivo_id, fecha_logro}` | Objetivo SMART cumplido | KIZUSHI, Digital Twin (actualiza predicción) | SHA-512 + ML-DSA |
| **QoLEvaluado** | `{equino_id, qol_score, componentes}` | Evaluación periódica de calidad de vida | KIZUSHI, MEMORIA (si QoL < 4) | SHA-512 + ML-DSA |
| **AptitudEvaluada** | `{equino_id, score_aptitud, aptitud_recomendada}` | Evaluación post-rehabilitación | KIZUSHI, MATCH (input para algoritmo) | SHA-512 + ML-DSA |
| **BondingIniciado** | `{equino_id, adoptante_id, fecha, resultado}` | Sesión de bonding pre-adopción | KIZUSHI, MATCH | SHA-512 + ML-DSA |
| **CertificadoEmitido** | `{certificado_id, equino_id, vc_id, aptitud}` | Emisión de certificado de rehabilitación | KIZUSHI, NOTIFY (envío a adoptante/santuario), MATCH | SHA-512 + ML-DSA |
| **EutanasiaPropuesta** | `{equino_id, qol_score, justificacion, plan_id}` | QoL < 4 persistente | KIZUSHI, MEMORIA (inicia protocolo), VITA | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml KAIFUKU_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor KAIFUKU v2.0

actor Etologo
participant "KAIFUKU Service" as KAIFUKU
participant "Digital Twin" as DT
participant "Computer Vision\n(HGS Automation)" as CV
participant "Crypto Module\n(Agile + PQC)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ
participant "VITA Service" as VITA

Etologo -> KAIFUKU : 1. POST /planes-rehabilitacion\n(CrearPlanDTO)
KAIFUKU -> DT : 2. Inicializa Digital Twin\n(simulación de recuperación)
DT --> KAIFUKU : 3. Predicción inicial\nde tiempos
KAIFUKU -> Crypto : 4. Firma plan\n(Ed25519 + ML-DSA)
Crypto --> KAIFUKU : 5. Firma híbrida PQC
KAIFUKU -> KIZUSHI : 6. Persiste evento\n(PlanCreado)
KIZUSHI -> KIZUSHI : 7. Sella con hash\n(SHA-512 encadenado)
KAIFUKU -> MQ : 8. Publica evento
MQ -> DT : 9. Actualiza modelo\npredictivo

Etologo -> KAIFUKU : 10. POST /evaluaciones-dolor\n(EvaluarDolorDTO + Foto)
KAIFUKU -> CV : 11. Analiza foto\n(Horse Grimace Scale)
CV --> KAIFUKU : 12. HGS Score: 6/12\n(Confianza: 92%)
KAIFUKU -> Crypto : 13. Firma evaluación\n(PQC)
Crypto --> KAIFUKU : 14. Firma válida
KAIFUKU -> KIZUSHI : 15. Persiste evento\n(DolorEvaluado)
KAIFUKU -> MQ : 16. Publica evento
MQ -> VITA : 17. Ajusta analgesia\n(según protocolo)
KAIFUKU --> Etologo : 18. Response 201\n(Evaluación registrada)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Plan de Rehabilitación

```plantuml
@startuml KAIFUKU_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Plan de Rehabilitación (KAIFUKU) v2.0

[*] --> EvaluacionBaseline : "Equino ingresa post-rescate\n(D+3 a D+7)"

EvaluacionBaseline --> PlanActivo : "Baseline completada\nPlan SMART definido"
EvaluacionBaseline --> DerivadoVITA : "Requiere tratamiento\nclínico agudo"

PlanActivo --> EnSesiones : "Sesiones iniciadas\n(IoT + CV activos)"
EnSesiones --> Recaida : "ML detecta retroceso\nen métricas"
EnSesiones --> EvaluacionFinal : "Objetivos SMART logrados\n(100%)"

Recaida --> PlanAjustado : "Plan reevaluado\ny modificado"
PlanAjustado --> EnSesiones : "Nuevas sesiones\niniciadas"
PlanAjustado --> DerivadoEutanasia : "QoL < 4 persistente\n(sin mejora)"

EvaluacionFinal --> CertificadoEmitido : "Aptitud evaluada\n(VC firmado PQC)"
CertificadoEmitido --> DerivadoMATCH : "Apto para adopción\n(MATCH asume)"
CertificadoEmitido --> DerivadoSHUTEN : "Apto solo para retiro\n(SHŪTEN asume)"
CertificadoEmitido --> DerivadoSantuario : "Santuario permanente\n(TENPO asume)"

DerivadoVITA --> [*] : "VITA resuelve y\nre-ingresa a KAIFUKU"
DerivadoEutanasia --> [*] : "MEMORIA ejecuta\nprotocolo ético"
DerivadoMATCH --> [*] : "MATCH inicia\nproceso de adopción"
DerivadoSHUTEN --> [*] : "SHŪTEN inicia\ntransición a retiro"
DerivadoSantuario --> [*] : "TENPO asigna\nubicación permanente"

note right of EvaluacionBaseline
  FHIR + IoT + Digital Twin
  Establece punto de partida
  objetivo y medible
end note

note right of EnSesiones
  Computer Vision monitorea
  HGS (dolor) en tiempo real
  IoT rastrea movimiento
end note

note right of Recaida
  ML Predictivo detecta
  patrones de retroceso
  antes de que sean críticos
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
| **EvaluacionBaseline** | PlanActivo | BaselineCompletada | Objetivos SMART definidos, Digital Twin inicializado | Ed25519 + ML-DSA |
| **EvaluacionBaseline** | DerivadoVITA | RequiereTratamientoAgudo | Condición clínica inestable | Ed25519 + ML-DSA |
| **PlanActivo** | EnSesiones | SesionesIniciadas | Instalaciones asignadas (TENPO), equipo disponible | Ed25519 + ML-DSA |
| **EnSesiones** | Recaida | RetrocesoDetectado | ML predice caída > 20% en métricas clave | Ed25519 + ML-DSA |
| **EnSesiones** | EvaluacionFinal | ObjetivosLogrados | 100% de objetivos SMART cumplidos | Ed25519 + ML-DSA |
| **Recaida** | PlanAjustado | PlanReevaluado | Nuevos objetivos SMART definidos | Ed25519 + ML-DSA |
| **Recaida** | DerivadoEutanasia | QoLPersistenteBajo | QoL < 4 por > 7 días sin mejora | Ed25519 + ML-DSA |
| **PlanAjustado** | EnSesiones | NuevasSesionesIniciadas | Equipo notificado, instalaciones listas | Ed25519 + ML-DSA |
| **EvaluacionFinal** | CertificadoEmitido | AptitudEvaluada | Score de aptitud calculado, VC generado | Ed25519 + ML-DSA |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición EnSesiones -> Recaida con ML Predictivo
interface TransicionRecaidaContext {
  metricasHistoricas: Array<{
    fecha: datetime;
    movilidad: number; // 0-100
    condicion_corporal: number; // 1-9
    hgs_promedio: number; // 0-12
  }>;
  prediccionML: {
    probabilidad_recaida: number; // 0-1
    factores_riesgo: string[];
    modelo_version: string;
  };
  evaluacionHumana: {
    veterinario_id: UUID;
    etologo_id: UUID;
    confirma_recaida: boolean;
    observaciones: string;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
  };
}

function puedeDeclararRecaida(plan: PlanRehabilitacion, contexto: TransicionRecaidaContext): boolean {
  // Guarda 1: ML debe predecir probabilidad de recaída > 70%
  if (contexto.prediccionML.probabilidad_recaida < 0.7) {
    return false;
  }
  
  // Guarda 2: Debe haber al menos 3 puntos de datos históricos
  if (contexto.metricasHistoricas.length < 3) {
    return false;
  }
  
  // Guarda 3: Evaluación humana debe confirmar la recaída (IA no decide sola)
  if (!contexto.evaluacionHumana.confirma_recaida) {
    return false;
  }
  
  // Guarda 4: Tanto veterinario como etólogo deben estar involucrados
  if (!contexto.evaluacionHumana.veterinario_id || !contexto.evaluacionHumana.etologo_id) {
    return false;
  }
  
  // Guarda 5: Firma PQC válida requerida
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
@startuml KAIFUKU_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración KAIFUKU ↔ SHUGO IAM v2.0

package "HAYATE - KAIFUKU Engine" {
    rectangle "KAIFUKU Service" as KAIFUKU
    rectangle "Plan Aggregate" as Plan
    rectangle "Confidential Computing\n(Datos Conductuales Sensibles)" as Enclave
    rectangle "Crypto Module\n(Agile + PQC)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
KAIFUKU --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> KAIFUKU : "2. Token válido + claims"

' Flujo de autorización
KAIFUKU --> TORII : "3. Evalúa permiso\n(ej: 'rehab:editar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: etologo → equino)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> KAIFUKU : "6. Decisión de acceso"

' Flujo de acceso para adoptante (Bonding)
KAIFUKU --> TORII : "7. Solicita acceso JIT\n(adoptante para bonding)"
TORII --> KIZUNA : "8. Evalúa aprobación\n(Coordinador Adopciones)"
KIZUNA --> TORII : "9. Aprobado (temporal)"
TORII --> KAIFUKU : "10. Acceso JIT otorgado\n(solo lectura, 2h)"

' Flujo de firma PQC en enclave seguro
KAIFUKU --> Enclave : "11. Procesa datos conductuales\n(confidential computing)"
Enclave --> Crypto : "12. Firma certificado\n(Ed25519 + ML-DSA)"
Crypto --> KAIFUKU : "13. Certificado firmado"

@enduml
```

### 6.2. Roles y Permisos en KAIFUKU

| Rol SHUGO | Permisos en KAIFUKU | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Veterinario_Rehabilitador** | CRUD completo de planes, evaluaciones médicas, QoL | Tenant propio | OIDC + ReBAC |
| **Etologo_Certificado** | CRUD de evaluaciones conductuales, planes conductuales, bonding | Tenant propio | OIDC + ReBAC |
| **Staff_Cuidados** | Registro de sesiones, métricas IoT, nutrición | Tenant propio | OIDC + ABAC |
| **Coordinador_Adopciones** | Lectura de certificados de aptitud, gestión de bonding | Tenant propio | OIDC + ABAC |
| **Adoptante_Potencial** | Lectura limitada durante sesión de bonding (solo equino asignado) | Equino específico | OIDC + JIT + ZKP |
| **Auditor_Externo** | Lectura completa de planes y sesiones (logs de auditoría) | Tenant asignado | OIDC + WORM |
| **Investigador_IA** | Acceso a datos anonimizados para Federated Learning | Global (consentimiento) | OIDC + FL Protocol |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.rehab:leer`, `hayate.rehab:escribir`, `hayate.certificados:emit`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `etologo:tipo:id → equino:tipo:id` con relación `puede_rehabilitar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_plan != 'Cerrado' OR rol == 'Auditor'`

**Acceso JIT para Bonding:**
- Workflow: Solicitud → Aprobación (Coordinador Adopciones) → Acceso temporal (2h) → Expiración automática
- Audit: Todo acceso JIT se registra en KIZUSHI con firma PQC

**Confidential Computing:**
- Enclave: AWS Nitro Enclaves o Intel TDX
- Datos: Evaluaciones conductuales sensibles (ej: historial de agresividad)
- Acceso: Solo KAIFUKU Service y Etólogos autorizados pueden acceder al enclave

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **IoT Ingestion** | Time Series DB + Streaming | InfluxDB para métricas de wearables, Apache Kafka para streaming |
| **Computer Vision** | Edge + Cloud hybrid | Detección HGS en dispositivo, análisis profundo en cloud |
| **Caché** | Multi-layer caching | Redis para sesiones y read models frecuentes |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |
| **Federated Learning** | Distributed training | Cada santuario entrena localmente, solo comparte gradientes |
| **Digital Twin** | Simulation engine | Modelos de simulación ejecutándose en paralelo por equino |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura plan)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (registro sesión)** | < 200ms | Prometheus + Grafana |
| **Latencia p95 (firma PQC)** | < 50ms | Application metrics |
| **Latencia HGS (Computer Vision)** | < 1s por foto (cloud), < 500ms (edge) | AI metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **IoT data ingestion** | < 5s desde dispositivo a dashboard | Streaming metrics |
| **Federated Learning round** | < 1h (entrenamiento distribuido) | ML Platform metrics |
| **Emisión de Certificado VC** | < 5s (PDF firmado PQC) | Application metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Planes activos** | 500 | 25,000 | Capacidad de staff de rehabilitación |
| **Sesiones por plan/día** | 5 | — | Límite fisiológico del equino |
| **Métricas IoT por equino/hora** | 1,000 | 50,000 | Almacenamiento en Time Series DB |
| **Fotos para HGS por día** | 100 | 5,000 | Costo de procesamiento CV |
| **Certificados emitidos por día** | 50 | 2,000 | Costo de firma PQC |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |
| **Modelos FL por tenant** | 5 | 200 | GPU resources |

---

## 8. ADRs del Motor

### 8.1. ADR-KAI-001: Digital Twin para Simulación de Recuperación

- **Estado**: Aceptado
- **Contexto**: Necesidad de predecir tiempos de recuperación y detectar recaídas antes de que sean evidentes clínicamente
- **Decisión**: Crear un Digital Twin por equino en rehabilitación que simule la recuperación basándose en datos históricos, IoT y modelos de ML
- **Consecuencias**:
  - ✅ Predicción proactiva de tiempos de rehabilitación
  - ✅ Detección temprana de recaídas
  - ✅ Personalización de planes de rehabilitación
  - ⚠️ Requiere infraestructura de simulación y Time Series DB
  - ⚠️ Complejidad de calibración de modelos por tipo de lesión

### 8.2. ADR-KAI-002: Computer Vision para Automatización de Horse Grimace Scale (HGS)

- **Estado**: Aceptado
- **Contexto**: La evaluación del dolor es subjetiva y requiere personal entrenado; se necesita objetividad y frecuencia
- **Decisión**: Implementar modelos de Computer Vision entrenados para analizar expresiones faciales equinas y calcular HGS automáticamente
- **Consecuencias**:
  - ✅ Evaluación objetiva y estandarizada del dolor
  - ✅ Monitoreo continuo sin estrés para el animal
  - ✅ Detección temprana de complicaciones
  - ⚠️ Requiere dataset diverso de expresiones faciales equinas
  - ⚠️ Falsos positivos/negativos requieren validación humana periódica
  - ⚠️ Dependencia de calidad de iluminación y ángulo de cámara

### 8.3. ADR-KAI-003: Federated Learning para Protocolos de Rehabilitación

- **Estado**: Aceptado
- **Contexto**: Los santuarios quieren beneficiarse de datos de rehabilitación de otros, pero no pueden compartir datos clínicos sensibles por privacidad
- **Decisión**: Implementar Federated Learning donde cada santuario entrena modelos de rehabilitación localmente y solo comparte gradientes (no datos)
- **Consecuencias**:
  - ✅ Mejora continua de protocolos sin comprometer privacidad
  - ✅ Modelos más robustos con datos diversos
  - ✅ Cumplimiento GDPR/LGPD nativo
  - ⚠️ Complejidad de infraestructura de FL
  - ⚠️ Latencia de rondas de entrenamiento
  - ⚠️ Requiere estandarización de métricas entre santuarios

### 8.4. ADR-KAI-004: Soporte a Decisiones de Eutanasia Ética con QoL Score

- **Estado**: Aceptado
- **Contexto**: La decisión de eutanasia es emocionalmente difícil y éticamente compleja; se necesita objetividad
- **Decisión**: Implementar QoL Score objetivo (0-10) basado en múltiples factores (dolor, movilidad, apetito, socialización) con IA asistida. Si QoL < 4 por > 7 días, se dispara protocolo de propuesta de eutanasia
- **Consecuencias**:
  - ✅ Decisiones basadas en datos objetivos, no solo emoción
  - ✅ Trazabilidad completa del proceso de decisión
  - ✅ Cumplimiento de protocolos éticos y legales
  - ⚠️ Requiere calibración cuidadosa de pesos de factores
  - ⚠️ La IA solo propone; la decisión final siempre es humana (veterinario + tutor)
  - ⚠️ Sensibilidad emocional en la comunicación del resultado

### 8.5. ADR-KAI-005: Objetivos SMART como First-Class Domain Objects

- **Estado**: Aceptado
- **Contexto**: Los planes de rehabilitación suelen ser vagos; se necesita estructura para medir progreso real
- **Decisión**: Modelar los objetivos SMART como entidades de dominio de primera clase, con estado propio (Pendiente, EnProgreso, Logrado, Fallido) y eventos de dominio asociados
- **Consecuencias**:
  - ✅ Planes de rehabilitación estructurados y medibles
  - ✅ Trazabilidad completa del progreso
  - ✅ Base para algoritmos de ML que predicen éxito de rehabilitación
  - ⚠️ Overhead administrativo para staff
  - ⚠️ Requiere capacitación en metodología SMART
  - ⚠️ Rigidez potencial si no se permiten ajustes ágiles

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 04 README** | `04_EPIC_Rehabilitacion_y_Bienestar_Equino/00_README.md` | Índice del EPIC |
| **Domain Model** | `04_EPIC_Rehabilitacion_y_Bienestar_Equino/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Rehabilitation Protocol** | `04_EPIC_Rehabilitacion_y_Bienestar_Equino/02_KAI_Rehabilitation_Protocol.md` | Protocolo de rehabilitación |
| **Business Rules** | `04_EPIC_Rehabilitacion_y_Bienestar_Equino/03_Business_Rules_Catalog.md` | Reglas BR-KAI-XXX |
| **Pain Assessment Standards** | `04_EPIC_Rehabilitacion_y_Bienestar_Equino/04_Pain_Assessment_Standards.md` | Estándares HGS y QoL |
| **Data Dictionary** | `04_EPIC_Rehabilitacion_y_Bienestar_Equino/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `04_EPIC_Rehabilitacion_y_Bienestar_Equino/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor KAIFUKU

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **KAI-01** | Ejecutar Evaluación de Línea Base (Baseline) Post-Rescate | 🔴 Sí | FHIR, IoT, Digital Twin |
| **KAI-02** | Diseñar Plan de Rehabilitación con Objetivos SMART | 🔴 Sí | Domain-Driven Design |
| **KAI-03** | Diseñar y Ejecutar Plan de Rehabilitación Física | 🔴 Sí | IoT wearables, CV |
| **KAI-04** | Diseñar y Ejecutar Plan de Rehabilitación Conductual (Etología) | 🔴 Sí | Video analysis, ML |
| **KAI-05** | Registrar Sesiones de Rehabilitación con Métricas | 🔴 Sí | Event Sourcing, IoT |
| **KAI-06** | Evaluar y Gestionar el Dolor con Escalas Objetivas (Horse Grimace Scale) | 🔴 Sí | Computer Vision, ML |
| **KAI-07** | Gestionar Plan Nutricional y Dietas Personalizadas para Recuperación | 🟡 Fase 2 | Integración TENPO |
| **KAI-08** | Registrar Cuidados Diarios (Grooming, Herraje, Podología) | 🟢 Fase 3 | IoT, CV |
| **KAI-09** | Gestionar Recaídas y Ajustes del Plan de Rehabilitación | 🔴 Sí | ML Predictivo, Digital Twin |
| **KAI-10** | Evaluar Pronóstico y Decisión de Eutanasia Ética | 🔴 Sí | IA de QoL, PQC |
| **KAI-11** | Gestionar Seguros del Equino durante Rehabilitación | 🟡 Fase 2 | Smart Contracts |
| **KAI-12** | Evaluar Aptitud Post-Rehabilitación (Matching con Destino) | 🔴 Sí | ML Matching |
| **KAI-13** | Facilitar Bonding Pre-Adopción con Adoptante Potencial | 🟡 Fase 2 | JIT Access, ZKP |
| **KAI-14** | Emitir Certificado de Rehabilitación Completada | 🔴 Sí | W3C VC, PQC |
| **KAI-15** | Cerrar Formalmente el Proceso de Rehabilitación | 🔴 Sí | Event Sourcing, PQC |

### 9.3. Motores Relacionados

| Motor | Relación con KAIFUKU | Tipo de Integración | Tecnologías |
|-------|----------------------|---------------------|-------------|
| **UMA** | Proporciona identidad y estado 'En Rehabilitación' | API REST (GET /equinos/{id}) | DIDs |
| **VITA** | Entrega equino estabilizado (D+3); recibe solicitudes de analgesia | Event (TriageCompletado → PlanCreado), API (ajuste analgesia) | FHIR, IoT |
| **TENPO** | Asigna instalaciones para rehabilitación | API REST (POST /instalaciones/reservar) | IoT |
| **MATCH** | Recibe score de aptitud para algoritmo de matching | Event (CertificadoEmitido) | Smart Contracts |
| **SHŪTEN** | Recibe equinos no aptos para adopción | Event (AptitudEvaluada → DerivadoSHUTEN) | ML de envejecimiento |
| **MEMORIA** | Recibe propuesta de eutanasia por QoL bajo | Event (EutanasiaPropuesta) | PQC, LTV |
| **HITO** | Gestiona identidad de etólogos y staff | SHUGO IAM (OIDC) | JIT Access |
| **KIZUSHI** | Sella todos los eventos de KAIFUKU | Event Sourcing (hash encadenado) | SHA-512, ML-DSA |
| **AI Platform** | Entrena modelos de rehabilitación y HGS | gRPC / Event-driven | Federated Learning, CV |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor KAIFUKU |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Digital Twin para simulación de recuperación, Computer Vision para automatización de Horse Grimace Scale (HGS), Federated Learning para protocolos de rehabilitación, IA de Calidad de Vida (QoL) para soporte de eutanasia ética, objetivos SMART como First-Class Domain Objects, W3C Verifiable Credentials para certificados de aptitud, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA), Confidential Computing para datos conductuales sensibles, IoT para monitoreo continuo. Actualización de API a v2, nuevos eventos de dominio (10 eventos), nuevos ADRs (001-005). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`04_EPIC_Rehabilitacion_y_Bienestar_Equino/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`04_EPIC_Rehabilitacion_y_Bienestar_Equino/03_Business_Rules_Catalog.md`)
- **Anexo C:** Estándares de evaluación del dolor (`04_EPIC_Rehabilitacion_y_Bienestar_Equino/04_Pain_Assessment_Standards.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Protocolo de Rehabilitación y Máquina de Estados (`04_EPIC_Rehabilitacion_y_Bienestar_Equino/02_KAI_Rehabilitation_Protocol.md`)
- **Anexo H:** Horse Grimace Scale (HGS) - Dalla Costa et al., 2014 (`https://www.mdpi.com/2076-2615/4/3/432`)

---

<div align="center">
<i>回復 — "Recuperación" — El puente hacia el bienestar en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>