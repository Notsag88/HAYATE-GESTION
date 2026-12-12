# VAL Engine Architecture — Motor de Vida Activa y Rendimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** VAL — Vida Activa y Rendimiento  
> **EPIC:** 02_EPIC_Vida_Activa_y_Rendimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, directores deportivos, veterinarios de competición, auditores de antidoping y criptográficos  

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

### 1.1. ¿Qué es el Motor VAL?

**VAL** es el motor de **Vida Activa y Rendimiento** de HAYATE. Es el **guardián del desempeño deportivo, laboral y reproductivo** del equino, gestionando todo el ciclo de su vida activa: desde el registro en competiciones (FEI, hípicas locales), el control estricto de antidoping y tiempos de retiro (withdrawal times), hasta la gestión de derechos reproductivos (Stud Books) y el monitoreo de carga física mediante Digital Twin y wearables. VAL incorpora tecnologías de vanguardia como **ML Predictivo para detección de fatiga y prevención de lesiones**, **Zero-Knowledge Proofs (ZKP) para privacidad en controles de antidoping**, **Smart Contracts para derechos de monta y premios**, **criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV)** para certificados de rendimiento y genealogía, **integración FHIR con VITA** para historial clínico-deportivo, y **IoT en tiempo real** para telemetría durante competiciones.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Registro de Competencias y Rendimiento** | Historial de competiciones, resultados, rankings y récords | 🔴 Crítica | FHIR, ML, Digital Twin |
| **Control de Antidoping y Tiempos de Retiro** | Bloqueo automático de competición según fármacos administrados | 🔴 Crítica | VITA integration, FEI DB, Smart Contracts |
| **Gestión de Derechos Reproductivos** | Montas, registros en Stud Book, derechos de propiedad genética | 🔴 Crítica | Smart Contracts, Blockchain, PQC |
| **Monitoreo de Carga Física y Fatiga** | Análisis de datos de wearables para prevenir sobreentrenamiento | 🔴 Crítica | IoT, Time Series DB, ML Predictivo |
| **Certificados de Rendimiento y Genealogía** | Emisión de documentos oficiales con validez legal internacional | 🔴 Crítica | W3C VC, PQC, LTV |
| **Gestión de Premios y Recompensas** | Tracking de premios económicos y trofeos, conciliación | 🟡 Alta | ERP integration, Smart Contracts |
| **Evaluación de Aptitud Deportiva** | Certificación de aptitud para competir (sanitaria y física) | 🔴 Crítica | VITA integration, PQC |
| **Transición a Retiro (Trigger)** | Detección de declive de rendimiento para activar protocolo SHŪTEN | 🔴 Crítica | ML, Digital Twin |
| **Privacidad de Datos Médicos Deportivos** | Protección de historiales clínicos sensibles ante federaciones | 🔴 Crítica | ZKP, Confidential Computing |
| **Integración con Federaciones (FEI, Stud Books)** | Sincronización bidireccional de registros oficiales | 🔴 Crítica | TSUNAGU, APIs oficiales |

### 1.3. Principios de Diseño

1. **Integridad Deportiva Absoluta**: El antidoping y los tiempos de retiro son innegociables; un error puede costar medallas, rankings y la salud del equino.
2. **Privacidad Médica con ZKP**: Los federaciones pueden verificar que un equino está "limpio" sin acceder a su historial clínico completo.
3. **Prevención sobre Reacción**: El ML y el Digital Twin detectan fatiga y riesgo de lesión antes de que ocurran.
4. **Validez Legal Internacional**: Los certificados de rendimiento y genealogía deben ser verificables globalmente (W3C VC + PQC + LTV).
5. **Trazabilidad Reproductiva Inmutable**: Los derechos de monta y la genealogía se registran con inmutabilidad criptográfica.
6. **Interoperabilidad Sanitaria**: Integración nativa con FHIR para unificar historial clínico (VITA) y deportivo (VAL).

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor VAL

**VAL es dueño de:**
- Registro de competiciones, resultados y rankings.
- Control de antidoping y gestión de tiempos de retiro (withdrawal times).
- Gestión de derechos reproductivos y registros de Stud Book.
- Monitoreo de carga física, fatiga y prevención de lesiones (ML).
- Emisión de certificados de rendimiento y genealogía (VCs).
- Gestión de premios y recompensas deportivas.
- Evaluación de aptitud deportiva (trigger de retiro).
- Integración con APIs de federaciones (FEI, Stud Books).

**VAL NO es dueño de:**
- Historial clínico y prescripciones (→ VITA, VAL solo consume datos de fármacos para antidoping).
- Identidad y estado vital del equino (→ UMA).
- Plan de rehabilitación post-lesión (→ KAIFUKU).
- Proceso de retiro formal (→ SHŪTEN, VAL solo dispara el trigger).
- Logística de transporte a competiciones (→ TENPO).
- Identidad de jinetes/entrenadores (→ HITO).

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Antidoping vs. Prescripción Clínica** | VITA (VIT-09, VIT-10) | **VITA prescribe** y registra el fármaco; **VAL calcula** el tiempo de retiro y **bloquea automáticamente** la inscripción a competiciones hasta que expire. Contrato: `PrescripcionEmitida` → `BloqueoCompetencia`. |
| **Lesión deportiva vs. Rehabilitación** | KAIFUKU (KAI-03) | **VAL detecta** riesgo de lesión vía ML/wearables y detiene la carga; **KAIFUKU ejecuta** el plan de rehabilitación física. |
| **Declive de rendimiento vs. Retiro** | SHŪTEN (SHU-01) | **VAL monitorea** métricas de rendimiento y edad; cuando caen bajo umbral, **dispara evento** `SugerenciaRetiro`; **SHŪTEN ejecuta** la evaluación geriátrica y transición. |
| **Derechos reproductivos vs. Identidad** | UMA (UMA-11) | **UMA gestiona** la genealogía base (padre/madre); **VAL gestiona** los derechos comerciales de monta, contratos de servicio y registros en Stud Books externos. |
| **Certificados de rendimiento vs. Trazabilidad** | KIZUSHI (KIZ-06) | **VAL genera** el certificado de rendimiento; **KIZUSHI lo sella** con firma PQC + LTV para validez legal 20+ años. |
| **Transporte a competición vs. Logística** | TENPO (TEN-11) | **VAL programa** el calendario de competiciones; **TENPO ejecuta** la logística de traslado con documentación sanitaria. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml VAL_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor VAL — HAYATE (疾風) v2.0

package "Motor VAL (Límites del Motor)" {
    rectangle "Registro de Competencias\n(Resultados, Rankings)" as Competencias
    rectangle "Control Antidoping\n(Tiempos de Retiro + Bloqueos)" as Antidoping
    rectangle "Derechos Reproductivos\n(Stud Book + Smart Contracts)" as Reproductivo
    rectangle "Monitoreo de Carga\n(Wearables + ML Fatiga)" as Carga
    rectangle "Certificados de Rendimiento\n(VC + PQC + LTV)" as Certificados
    rectangle "Gestión de Premios\n(Conciliación financiera)" as Premios
    rectangle "Aptitud Deportiva\n(Certificación sanitaria)" as Aptitud
    rectangle "Trigger de Retiro\n(ML + Digital Twin)" as Retiro
    rectangle "Integración Federaciones\n(FEI, Stud Books APIs)" as Federaciones
}

package "Motores Externos (Fuera de VAL)" {
    rectangle "VITA\n(Clínica + Fármacos)" as VITA
    rectangle "UMA\n(Identidad + Digital Twin)" as UMA
    rectangle "KAIFUKU\n(Rehabilitación)" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro Geriátrico)" as SHUTEN
    rectangle "TENPO\n(Traslados)" as TENPO
    rectangle "HITO\n(Jinetes/Entrenadores)" as HITO
    rectangle "KIZUSHI\n(Sellado de Certificados)" as KIZUSHI
    rectangle "TSUNAGU\n(APIs FEI/Stud Book)" as TSUNAGU
    rectangle "AI Platform\n(ML Predictivo)" as AI
}

' Relaciones
VITA --> VAL : "Envía prescripciones\npara cálculo de retiro"
VAL --> VITA : "Bloquea competiciones\nhasta fin de retiro"
UMA --> VAL : "Proporciona identidad\ny Digital Twin"
VAL --> UMA : "Actualiza historial\nde rendimiento"
KAIFUKU --> VAL : "Confirma alta deportiva\npost-rehabilitación"
VAL --> KAIFUKU : "Solicita rehab\npor lesión/fatiga"
SHUTEN --> VAL : "Consulta historial\ndeportivo"
VAL --> SHUTEN : "Dispara sugerencia\nde retiro (ML)"
TENPO --> VAL : "Confirma traslado\na competición"
VAL --> TENPO : "Solicita logística\nde competición"
HITO --> VAL : "Proporciona identidad\nde jinetes/entrenadores"
KIZUSHI --> VAL : "Sella certificados\ncon PQC + LTV"
TSUNAGU --> VAL : "Sincroniza rankings\ny resultados FEI"
VAL --> TSUNAGU : "Envía registros\na Stud Books"
AI --> VAL : "Predice fatiga\ny riesgo de lesión"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml VAL_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor VAL (Vida Activa y Rendimiento) v2.0

entity "RegistroCompetitivo" as Competencia {
    * id: UUID
    --
    equino_id: UUID
    jinete_id: UUID
    tipo_competencia: enum(Salto, Doma, ConcursoCompleto, Carreras, Polo, Endurance)
    nivel: enum(Nacional, Internacional, FEI, Local)
    fecha: date
    lugar: string
    resultado: JSONB (posicion, tiempo, penalizaciones)
    ranking_points: integer
    estado: enum(Programada, EnCurso, Completada, Cancelada, Descalificada)
    firma_pqc: JSONB (Ed25519 + ML-DSA + LTV)
}

entity "ControlAntidoping" as Antidoping {
    * id: UUID
    --
    equino_id: UUID
    sustancia: string (SNOMED-CT / WADA code)
    fecha_administracion: datetime
    tiempo_retiro_horas: integer
    fecha_habilitacion: datetime
    bloqueado: boolean
    organismo_control: enum(FEI, SENASA, Nacional)
    muestra_id: UUID (si aplica control)
    resultado_muestra: enum(Negativo, Positivo, EnAnalisis)
    firma_pqc: JSONB
}

entity "DerechoReproductivo" as Reproductivo {
    * id: UUID
    --
    equino_id: UUID (Semental/Yegua)
    tipo: enum(MontaNatural, Inseminacion, TransferenciaEmbrionaria)
    propietario_derecho: UUID
    contrato_smart_contract: string (address)
    montas_disponibles: integer
    montas_usadas: integer
    fee_por_monta: decimal
    estado: enum(Activo, Agotado, Suspendido)
}

entity "MetricaCarga" as Carga {
    * id: UUID
    --
    equino_id: UUID
    fecha: datetime
    fuente: enum(Wearable, Manual, ML_Prediccion)
    distancia_km: decimal
    intensidad: enum(Baja, Media, Alta, Maxima)
    score_fatiga_ml: float (0-100)
    riesgo_lesion_ml: float (0-100)
    recomendacion: enum(Entrenar, Descansar, EvaluarVet)
}

entity "CertificadoRendimiento" as Certificado {
    * id: UUID
    --
    equino_id: UUID
    tipo: enum(AptitudCompetir, RankingAnual, GenealogiaDeportiva)
    periodo: string (ej: "2026")
    vc_id: UUID (W3C Verifiable Credential)
    firma_clasica: string (Ed25519)
    firma_pqc: string (ML-DSA)
    ltv_archive_ref: string
    fecha_emision: date
}

entity "Premio" as Premio {
    * id: UUID
    --
    competencia_id: UUID
    tipo: enum(Economico, Trofeo, Puntos)
    monto: decimal (si aplica)
    moneda: string
    estado: enum(Pendiente, Pagado, Reclamado, Disputado)
    smart_contract_ref: string
}

' Relaciones
Competencia ||--o{ Antidoping : "requiere control"
Competencia ||--o{ Premio : "otorga"
Competencia ||--o| Certificado : "genera"
Equino ||--o{ Competencia : "participa"
Equino ||--o{ DerechoReproductivo : "posee"
Equino ||--o{ MetricaCarga : "genera"
Equino ||--o{ Certificado : "recibe"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **TiempoRetiro** | sustancia (string), horas (integer), disciplina (enum), fecha_calculo (datetime) | Horas > 0, disciplina válida según FEI/SENASA |
| **ScoreFatiga** | valor (float 0-100), modelo_version (string), factores (JSONB) | Valor en rango, modelo vigente |
| **ResultadoCompetencia** | posicion (integer), tiempo (string), penalizaciones (integer), dsq (boolean) | Posición > 0 si no DSQ |
| **DerechoMonta** | tipo (enum), fee (decimal), montas_restantes (integer) | Fee >= 0, montas >= 0 |
| **FirmaHibridaPQC_LTV** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161), ltv_archive_ref | Validez 20+ años garantizada |
| **ZKP_AntidopingProof** | proof (string), statement (string), public_inputs (JSONB) | Prueba válida de "limpio" sin revelar historial |
| **WearableDataPoint** | timestamp (datetime), heart_rate (integer), speed (decimal), stride (decimal) | Valores fisiológicos posibles |

### 3.3. Agregados

**Aggregate Root: RegistroCompetitivo**
- Controla el ciclo de vida de una competición específica para un equino.
- Valida que no haya bloqueos de antidoping activos antes de permitir la inscripción.
- Valida que el equino tenga aptitud deportiva vigente (certificado de VITA).
- Emite eventos de dominio firmados con PQC.
- Coordina con KIZUSHI para el sellado de certificados de rendimiento.

**Invariantes del Aggregate:**
1. Un equino no puede competir si tiene un `ControlAntidoping` con `bloqueado = true`.
2. Un equino no puede competir si su certificado de aptitud deportiva está vencido.
3. Los resultados de una competición completada no pueden ser modificados, solo enmendados con trazabilidad.
4. Los derechos reproductivos no pueden exceder el número de montas contratadas.
5. El score de fatiga ML > 80 obliga a descanso preventivo (bloqueo de carga alta).

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: VAL Engine API
  description: Motor de Vida Activa y Rendimiento con Antidoping, ZKP y PQC
  version: 2.0.0

paths:
  /api/v2/competiciones:
    post:
      summary: Registrar resultado de competición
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
          description: Competencia registrada

  /api/v2/antidoping/verificar:
    post:
      summary: Verificar estado de antidoping (con ZKP para privacidad)
      operationId: verificarAntidoping
      tags: [Antidoping]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/VerificarAntidopingDTO'
      responses:
        '200':
          description: Estado de habilitación (con ZKP proof si es sensible)

  /api/v2/antidoping/bloquear:
    post:
      summary: Bloquear competición por tiempo de retiro
      operationId: bloquearCompetencia
      tags: [Antidoping]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BloquearAntidopingDTO'
      responses:
        '200':
          description: Equino bloqueado para competición

  /api/v2/derechos-reproductivos:
    post:
      summary: Registrar derecho de monta con Smart Contract
      operationId: registrarDerecho
      tags: [Reproductivo]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarDerechoDTO'
      responses:
        '201':
          description: Derecho registrado en blockchain

  /api/v2/certificados/rendimiento:
    post:
      summary: Emitir certificado de rendimiento como Verifiable Credential
      operationId: emitirCertificado
      tags: [Certificados]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EmitirCertificadoDTO'
      responses:
        '201':
          description: Certificado emitido con firma PQC + LTV

components:
  schemas:
    RegistrarCompetenciaDTO:
      type: object
      required: [equino_id, jinete_id, tipo_competencia, fecha, resultado]
      properties:
        equino_id:
          type: string
          format: uuid
        jinete_id:
          type: string
          format: uuid
        tipo_competencia:
          type: string
        fecha:
          type: string
          format: date
        resultado:
          type: object

    VerificarAntidopingDTO:
      type: object
      required: [equino_id, competencia_id]
      properties:
        equino_id:
          type: string
          format: uuid
        competencia_id:
          type: string
          format: uuid
        solicitar_zkp:
          type: boolean
          description: "Si es true, retorna ZKP proof en lugar de datos clínicos"

    BloquearAntidopingDTO:
      type: object
      required: [equino_id, sustancia, tiempo_retiro_horas]
      properties:
        equino_id:
          type: string
          format: uuid
        sustancia:
          type: string
        tiempo_retiro_horas:
          type: integer
        organismo_control:
          type: string

    RegistrarDerechoDTO:
      type: object
      required: [equino_id, propietario_derecho, montas_disponibles, fee_por_monta]
      properties:
        equino_id:
          type: string
          format: uuid
        propietario_derecho:
          type: string
          format: uuid
        montas_disponibles:
          type: integer
        fee_por_monta:
          type: number
        tipo:
          type: string
          enum: [MontaNatural, Inseminacion, TransferenciaEmbrionaria]

    EmitirCertificadoDTO:
      type: object
      required: [equino_id, tipo, periodo]
      properties:
        equino_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [AptitudCompetir, RankingAnual, GenealogiaDeportiva]
        periodo:
          type: string
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **CompetenciaRegistrada** | `{competencia_id, equino_id, resultado, ranking_points}` | Resultado oficial registrado | KIZUSHI, UMA (actualiza historial), OMOTE (portal público) | SHA-512 + ML-DSA |
| **AntidopingBloqueado** | `{equino_id, sustancia, fecha_habilitacion}` | Fármaco administrado, bloqueo activado | KIZUSHI, MATCH (bloquea adopción si aplica), TENPO (bloquea traslado) | SHA-512 + ML-DSA |
| **AntidopingHabilitado** | `{equino_id, sustancia, fecha_habilitacion}` | Tiempo de retiro cumplido | KIZUSHI, NOTIFY (alerta a entrenador) | SHA-512 + ML-DSA |
| **DerechoReproductivoRegistrado** | `{derecho_id, equino_id, smart_contract_address}` | Derecho de monta registrado | KIZUSHI, TSUNAGU (Stud Book) | SHA-512 + ML-DSA + LTV |
| **FatigaCriticaDetectada** | `{equino_id, score_fatiga, recomendacion}` | ML detecta score > 80 | KIZUSHI, VITA (alerta veterinaria), HITO (notifica entrenador) | SHA-512 + ML-DSA |
| **CertificadoRendimientoEmitido** | `{certificado_id, equino_id, vc_id, firma_pqc}` | Certificado generado | KIZUSHI, NOTIFY (envío a propietario) | SHA-512 + ML-DSA + LTV |
| **SugerenciaRetiroDisparada** | `{equino_id, motivo_ml, metricas_declive}` | Rendimiento cae bajo umbral | KIZUSHI, SHŪTEN (inicia evaluación geriátrica) | SHA-512 + ML-DSA |
| **PremioPagado** | `{premio_id, competencia_id, monto, smart_contract_tx}` | Premio económico transferido | KIZUSHI, OMOTE (contabilidad) | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml VAL_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor VAL v2.0 (Antidoping y Competencia)

actor Entrenador
participant "VAL Service" as VAL
participant "VITA Service\n(Fármacos)" as VITA
participant "AI Platform\n(ML Antidoping)" as AI
participant "ZKP Module\n(Privacidad)" as ZKP
participant "Crypto Module\n(PQC + LTV)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ

Entrenador -> VAL : 1. Inscribir equino\nen competición
VAL -> VITA : 2. Consulta fármacos\nactivos
VITA --> VAL : 3. Lista de fármacos\ny tiempos de retiro
VAL -> AI : 4. Calcula estado\nantidoping
AI --> VAL : 5. Equino HABILITADO\n(o BLOQUEADO)

alt Equino Bloqueado
    VAL --> Entrenador : 6a. Error 403\n(Bloqueo antidoping activo)
else Equino Habilitado
    VAL -> VAL : 6b. Registra inscripción
    VAL -> KIZUSHI : 7. Persiste evento\n(CompetenciaInscrita)
    KIZUSHI -> KIZUSHI : 8. Sella con hash\n(SHA-512 + WORM)
    VAL --> Entrenador : 9. Response 201\n(Inscripción exitosa)
end

note right of VAL
  Si es control oficial,\nVAL genera ZKP proof\npara la federación sin\nexponer historial clínico.
end note

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados de una Competición

```plantuml
@startuml VAL_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Competición (VAL) v2.0

[*] --> Programada : "Inscripción confirmada\n(Antidoping OK)"

Programada --> EnCurso : "Competición iniciada\n(telemetría activa)"
Programada --> Cancelada : "Cancelación por clima\no lesión pre-competencia"

EnCurso --> Completada : "Competición finalizada\n(resultados oficiales)"
EnCurso --> Descalificada : "Fallo antidoping\no violación de reglas"
EnCurso --> Cancelada : "Interrupción por emergencia\n(accidente, clima)"

Completada --> ResultadosOficiales : "Resultados validados\npor jueces/FEI"
ResultadosOficiales --> Certificada : "Certificado de rendimiento\nemitido (VC + PQC)"

Certificada --> [*] : "Ranking actualizado\npremios distribuidos"
Cancelada --> [*] : "Registro archivado\n(sin impacto en ranking)"
Descalificada --> [*] : "Sanción registrada\n(KIZUSHI + HOUSHI)"

note right of Programada
  Validación antidoping
  automática. Si hay
  fármacos activos,
  no se permite inscribir.
end note

note right of EnCurso
  Wearables activos
  ML monitorea fatiga
  en tiempo real
end note

note right of Certificada
  Verifiable Credential
  Firma híbrida PQC
  Long-Term Validation
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **Programada** | EnCurso | CompetenciaIniciada | Antidoping OK, aptitud vigente, telemetría conectada | Ed25519 + ML-DSA |
| **Programada** | Cancelada | CompetenciaCancelada | Clima, lesión pre-competencia, fuerza mayor | Ed25519 + ML-DSA |
| **EnCurso** | Completada | CompetenciaFinalizada | Jueces validan resultados, telemetría completa | Ed25519 + ML-DSA |
| **EnCurso** | Descalificada | FalloAntidoping | Muestra positiva o violación de reglas FEI | Ed25519 + ML-DSA + LTV |
| **EnCurso** | Cancelada | EmergenciaCompetencia | Accidente grave, clima extremo | Ed25519 + ML-DSA |
| **Completada** | ResultadosOficiales | ValidacionJueces | Resultados firmados por jueces oficiales | Ed25519 + ML-DSA |
| **ResultadosOficiales** | Certificada | CertificadoEmitido | VC generado, firma PQC + LTV aplicada | Ed25519 + ML-DSA + LTV |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición Programada -> EnCurso con validación de Antidoping
interface TransicionEnCursoContext {
  competencia: {
    id: UUID;
    equino_id: UUID;
    tipo: string;
    nivel: 'Nacional' | 'Internacional' | 'FEI';
  };
  antidoping: {
    bloqueado: boolean;
    sustancias_activas: Array<{
      nombre: string;
      tiempo_retiro_restante_horas: number;
    }>;
    certificado_aptitud_vigente: boolean;
  };
  telemetria: {
    wearable_conectado: boolean;
    bateria_suficiente: boolean;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
  };
}

function puedeIniciarCompetencia(competencia: Competencia, contexto: TransicionEnCursoContext): boolean {
  // Guarda 1: No debe haber bloqueo de antidoping activo
  if (contexto.antidoping.bloqueado) {
    return false;
  }
  
  // Guarda 2: No debe haber sustancias con tiempo de retiro pendiente
  if (contexto.antidoping.sustancias_activas.length > 0) {
    return false;
  }
  
  // Guarda 3: Certificado de aptitud deportiva debe estar vigente
  if (!contexto.antidoping.certificado_aptitud_vigente) {
    return false;
  }
  
  // Guarda 4: Para competiciones FEI, telemetría debe estar activa
  if (competencia.nivel === 'FEI' && !contexto.telemetria.wearable_conectado) {
    return false;
  }
  
  // Guarda 5: Batería del wearable debe ser suficiente (>20%)
  if (competencia.nivel === 'FEI' && !contexto.telemetria.bateria_suficiente) {
    return false;
  }
  
  // Guarda 6: Firma PQC válida requerida para inicio de competición oficial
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
@startuml VAL_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración VAL ↔ SHUGO IAM v2.0

package "HAYATE - VAL Engine" {
    rectangle "VAL Service" as VAL
    rectangle "Competencia Aggregate" as Competencia
    rectangle "ZKP Module\n(Antidoping Privacy)" as ZKP
    rectangle "Crypto Module\n(PQC + LTV)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
VAL --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> VAL : "2. Token válido + claims"

' Flujo de autorización
VAL --> TORII : "3. Evalúa permiso\n(ej: 'competencia:registrar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: entrenador → equino)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> VAL : "6. Decisión de acceso"

' Flujo de ZKP para antidoping
VAL --> ZKP : "7. Genera ZKP\nde estado antidoping"
ZKP --> ZKP : "8. Prueba 'limpio'\nsin revelar fármacos"
ZKP --> VAL : "9. ZKP válido\n(para federación)"

' Flujo de firma PQC + LTV
VAL --> Crypto : "10. Solicita firma\npara certificado"
Crypto --> Crypto : "11. Firma con\nEd25519 + ML-DSA\n+ LTV archive"
Crypto --> VAL : "12. Firma híbrida con LTV"

' Registro de eventos
VAL --> KIZUSHI : "13. Log de competición\n(resultados + firma PQC)"

@enduml
```

### 6.2. Roles y Permisos en VAL

| Rol SHUGO | Permisos en VAL | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Director_Deportivo** | CRUD completo de competiciones, rankings, premios | Tenant propio | OIDC + ReBAC |
| **Entrenador** | Registro de métricas de carga, consulta de antidoping | Equinos asignados | OIDC + ABAC |
| **Veterinario_Deportivo** | Validación de aptitud, gestión de antidoping | Tenant propio | OIDC + FHIR |
| **Jinete** | Consulta de calendario, resultados propios | Solo propios | OIDC + ZKP |
| **Propietario** | Consulta de resultados, derechos reproductivos, premios | Solo equinos propios | OIDC + Smart Contracts |
| **Auditor_FEI** | Lectura de registros de antidoping y resultados | Global (regulatorio) | OIDC + ZKP + WORM |
| **StudBook_Official** | Registro de genealogía y derechos reproductivos | Global (regulatorio) | OIDC + Blockchain |
| **Auditor_Externo** | Lectura de logs de competiciones y certificados | Tenant asignado | OIDC + WORM |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.competencia:leer`, `hayate.competencia:escribir`, `hayate.antidoping:verificar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `entrenador:tipo:id → equino:tipo:id` con relación `puede_entrenar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_equino == 'Activo'`

**ZKP para Antidoping:**
- Protocolo: zk-STARKs (sin trusted setup)
- Uso: Federaciones verifican que el equino está "limpio" sin acceder al historial clínico completo.
- Implementación: StarkWare / Circom
- Auditabilidad: ZKP válido registrado en KIZUSHI con firma PQC + LTV

**Smart Contracts para Derechos Reproductivos:**
- Plataforma: Polygon (Layer 2 para bajo costo)
- Funciones: Registro de montas, transferencia de derechos, distribución automática de fees.
- Audit: Todo contrato se registra en KIZUSHI con firma PQC.

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas de rankings, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **IoT Ingestion** | Time Series DB + Streaming | InfluxDB para métricas de wearables, Apache Kafka para streaming |
| **ML Predictivo** | Model serving escalable | TensorFlow Serving para predicción de fatiga y lesiones |
| **ZKP Generation** | Off-chain computation | Generación de ZKP en cliente/servidor dedicado, verificación en API |
| **Smart Contracts** | Blockchain Layer 2 | Polygon para derechos reproductivos y premios |
| **Caché** | Multi-layer caching | Redis para rankings frecuentes y estados de antidoping |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (consulta antidoping)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (registro de competición)** | < 200ms | Application metrics |
| **Latencia p95 (firma PQC + LTV)** | < 100ms | Application metrics |
| **Latencia p95 (ZKP generation)** | < 2s | ZKP metrics |
| **Throughput (IoT wearables)** | 10,000 data points/s | Streaming metrics |
| **Throughput (competiciones)** | 500 registros/minuto | Application metrics |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **ML Fatiga prediction** | < 500ms por equino | AI metrics |
| **Emisión de Certificado VC** | < 5s (PDF firmado PQC + LTV) | Application metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Competiciones activas** | 500 | 25,000 | Capacidad de gestión |
| **Equinos en ranking** | 10,000 | 500,000 | Capacidad de cálculo de ranking |
| **Controles antidoping/año** | 5,000 | 250,000 | Costo de laboratorios y ZKP |
| **Derechos reproductivos activos** | 1,000 | 50,000 | Smart contracts en blockchain |
| **Métricas IoT por equino/día** | 100,000 | 5,000,000 | Almacenamiento en Time Series DB |
| **Certificados emitidos/día** | 1,000 | 50,000 | Costo de firma PQC + LTV |
| **Consultas API por minuto** | 10,000 | 500,000 | Rate limiting por tenant |
| **ZKP generations por hora** | 1,000 | 50,000 | Costo computacional |

---

## 8. ADRs del Motor

### 8.1. ADR-VAL-001: ML Predictivo para Detección de Fatiga y Prevención de Lesiones

- **Estado**: Aceptado
- **Contexto**: Las lesiones por sobreentrenamiento son la principal causa de baja deportiva; se necesita detección temprana basada en datos de wearables e historial.
- **Decisión**: Implementar modelos de ML que analicen datos de wearables (frecuencia cardíaca, velocidad, zancada) junto con historial de carga para predecir fatiga y riesgo de lesión.
- **Consecuencias**:
  - ✅ Reducción significativa de lesiones deportivas
  - ✅ Optimización del rendimiento del equino
  - ✅ Prolongación de la vida deportiva activa
  - ⚠️ Requiere dataset extenso de wearables y lesiones
  - ⚠️ Falsos positivos pueden limitar entrenamientos innecesariamente
  - ⚠️ Privacidad de datos biométricos (mitigado con cifrado y ZKP)

### 8.2. ADR-VAL-002: Zero-Knowledge Proofs para Privacidad en Antidoping

- **Estado**: Aceptado
- **Contexto**: Las federaciones (FEI) requieren verificar que un equino está "limpio" antes de competir, pero el historial clínico completo es privado y sensible.
- **Decisión**: Implementar ZKP (zk-STARKs) para que el sistema pruebe criptográficamente que "no hay fármacos activos que violen el tiempo de retiro" sin revelar qué fármacos se administraron ni cuándo.
- **Consecuencias**:
  - ✅ Privacidad absoluta del historial clínico del equino
  - ✅ Cumplimiento de regulaciones de antidoping sin comprometer datos
  - ✅ Diferenciador único en el mercado ecuestre
  - ⚠️ Complejidad criptográfica muy alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere adopción por parte de federaciones (FEI, Stud Books)

### 8.3. ADR-VAL-003: Smart Contracts para Derechos Reproductivos y Montas

- **Estado**: Aceptado
- **Contexto**: La gestión de derechos de monta, propiedad genética y distribución de fees es compleja, propensa a disputas y requiere trazabilidad inmutable.
- **Decisión**: Implementar Smart Contracts en blockchain (Polygon) para registrar derechos reproductivos, automatizar la distribución de fees y garantizar la inmutabilidad del registro de montas.
- **Consecuencias**:
  - ✅ Trazabilidad inmutable de derechos reproductivos
  - ✅ Automatización de pagos y distribución de fees
  - ✅ Reducción de disputas legales sobre propiedad genética
  - ⚠️ Complejidad de implementación de Smart Contracts
  - ⚠️ Costo de transacciones blockchain (mitigado con Layer 2)
  - ⚠️ Requiere educación de propietarios sobre blockchain

### 8.4. ADR-VAL-004: Integración FHIR y FEI para Antidoping y Tiempos de Retiro

- **Estado**: Aceptado
- **Contexto**: Los tiempos de retiro varían según el fármaco, la dosis y la disciplina deportiva; el cálculo manual es propenso a errores graves.
- **Decisión**: Integrar con la base de datos de la FEI y usar estándares FHIR para unificar el registro de fármacos (VITA) y el cálculo automático de tiempos de retiro (VAL).
- **Consecuencias**:
  - ✅ Cálculo automático y preciso de tiempos de retiro
  - ✅ Bloqueo automático de competiciones hasta que expire el retiro
  - ✅ Cumplimiento normativo FEI/SENASA nativo
  - ⚠️ Dependencia de APIs externas (FEI, base de datos de fármacos)
  - ⚠️ Actualización constante de la base de datos de tiempos de retiro
  - ⚠️ Complejidad de integración FHIR con sistemas legacy de federaciones

### 8.5. ADR-VAL-005: Certificados de Rendimiento como Verifiable Credentials con PQC + LTV

- **Estado**: Aceptado
- **Contexto**: Los certificados de rendimiento y genealogía deben ser verificables globalmente por federaciones, compradores y Stud Books, manteniendo validez legal por 20+ años.
- **Decisión**: Emitir certificados como W3C Verifiable Credentials con firma híbrida PQC (Ed25519 + ML-DSA) y Long-Term Validation (LTV RFC 3126).
- **Consecuencias**:
  - ✅ Verificación criptográfica por terceros sin contactar a HAYATE
  - ✅ Integridad del documento garantizada por 20+ años
  - ✅ Interoperabilidad global (estándar W3C)
  - ⚠️ Requiere gestión de DIDs y VC issuance
  - ⚠️ Firmas más grandes (~2.4KB Dilithium3)
  - ⚠️ Dependencia de autoridades de certificación PQC

### 8.6. ADR-VAL-006: Trigger Automático de Retiro basado en ML y Digital Twin

- **Estado**: Aceptado
- **Contexto**: La transición a retiro debe ser oportuna; ni demasiado pronto (desperdicio de potencial) ni demasiado tarde (riesgo de lesión o sufrimiento).
- **Decisión**: Implementar un sistema de ML que analice el declive de rendimiento, la edad, la carga física acumulada y los datos del Digital Twin para disparar automáticamente una `SugerenciaRetiro` al motor SHŪTEN.
- **Consecuencias**:
  - ✅ Transición a retiro basada en datos objetivos, no solo en emoción
  - ✅ Prevención de lesiones por sobreexigencia en equinos en declive
  - ✅ Trazabilidad completa del proceso de decisión
  - ⚠️ Requiere calibración cuidadosa de los umbrales de ML
  - ⚠️ La decisión final siempre debe ser humana (propietario + veterinario)
  - ⚠️ Sensibilidad emocional en la comunicación del resultado

### 8.7. ADR-VAL-007: Telemetría en Tiempo Real durante Competiciones FEI

- **Estado**: Aceptado
- **Contexto**: Las competiciones de alto nivel (FEI) requieren monitoreo en tiempo real de las constantes vitales del equino para garantizar su bienestar durante el esfuerzo.
- **Decisión**: Integrar wearables IoT que transmitan datos (frecuencia cardíaca, temperatura, velocidad) en tiempo real durante la competición, con alertas automáticas si se superan umbrales seguros.
- **Consecuencias**:
  - ✅ Monitoreo continuo del bienestar del equino en competición
  - ✅ Alertas tempranas de estrés térmico o sobreesfuerzo
  - ✅ Datos objetivos para jueces y veterinarios de competición
  - ⚠️ Requiere hardware wearable robusto y resistente
  - ⚠️ Dependencia de conectividad en campo (mitigado con Edge Computing de KIDŌ)
  - ⚠️ Privacidad de datos de rendimiento en tiempo real

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 02 README** | `02_EPIC_Vida_Activa_y_Rendimiento/00_README.md` | Índice del EPIC |
| **Domain Model** | `02_EPIC_Vida_Activa_y_Rendimiento/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Performance and Anti-Doping Model** | `02_EPIC_Vida_Activa_y_Rendimiento/02_VAL_Performance_and_AntiDoping_Model.md` | Modelo de rendimiento y antidoping |
| **Business Rules** | `02_EPIC_Vida_Activa_y_Rendimiento/03_Business_Rules_Catalog.md` | Reglas BR-VAL-XXX |
| **Competition and Stud Book Standards** | `02_EPIC_Vida_Activa_y_Rendimiento/04_Competition_and_StudBook_Standards.md` | Estándares de competición y Stud Book |
| **Data Dictionary** | `02_EPIC_Vida_Activa_y_Rendimiento/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `02_EPIC_Vida_Activa_y_Rendimiento/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor VAL

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **VAL-01** | Registrar Competencias y Resultados Oficiales | 🔴 Sí | FHIR, PQC |
| **VAL-02** | Gestionar Control de Antidoping y Tiempos de Retiro | 🔴 Sí | VITA integration, FEI DB, ZKP |
| **VAL-03** | Gestionar Derechos Reproductivos y Stud Book | 🔴 Sí | Smart Contracts, Blockchain, PQC |
| **VAL-04** | Monitorear Carga Física y Fatiga con Wearables | 🔴 Sí | IoT, Time Series DB, ML Predictivo |
| **VAL-05** | Emitir Certificados de Rendimiento y Genealogía | 🔴 Sí | W3C VC, PQC, LTV |
| **VAL-06** | Gestionar Premios y Recompensas Deportivas | 🟡 Fase 2 | ERP integration, Smart Contracts |
| **VAL-07** | Evaluar Aptitud Deportiva para Competición | 🔴 Sí | VITA integration, PQC |
| **VAL-08** | Disparar Transición a Retiro por Declive de Rendimiento | 🔴 Sí | ML, Digital Twin, SHŪTEN integration |
| **VAL-09** | Proteger Datos Médicos Deportivos con ZKP | 🔴 Sí | zk-STARKs, Confidential Computing |
| **VAL-10** | Integrar con Federaciones (FEI, Stud Books) | 🔴 Sí | TSUNAGU, APIs oficiales, FHIR |
| **VAL-11** | Gestionar Rankings y Clasificaciones | 🟡 Fase 2 | ML, Real-time updates |
| **VAL-12** | Telemetría en Tiempo Real durante Competiciones | 🟢 Fase 3 | IoT, Edge Computing, Alerting |

### 9.3. Motores Relacionados

| Motor | Relación con VAL | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **UMA** | Proporciona identidad y Digital Twin del equino | API REST (GET /equinos/{id}) | DIDs, Digital Twin |
| **VITA** | Envía prescripciones de fármacos para cálculo de retiro | Event (PrescripcionEmitida → AntidopingBloqueado) | FHIR, SNOMED-CT |
| **KAIFUKU** | Confirma alta deportiva post-rehabilitación | Event (RehabilitacionCompletada) | ML, IoT |
| **SHŪTEN** | Recibe sugerencia de retiro por declive de rendimiento | Event (SugerenciaRetiroDisparada) | ML, Digital Twin |
| **MATCH** | Consulta aptitud deportiva para adopción | API REST (GET /equinos/{id}/aptitud) | Smart Contracts |
| **TENPO** | Solicita logística de traslado a competiciones | API REST (POST /traslados) | GPS tracking |
| **HITO** | Proporciona identidad de jinetes y entrenadores | SHUGO IAM (OIDC) | ReBAC |
| **KIZUSHI** | Sella certificados de rendimiento y eventos de antidoping | Event Sourcing (hash encadenado + LTV) | SHA-512, ML-DSA, LTV |
| **TSUNAGU** | Integra con APIs de FEI y Stud Books | API REST (FEI, Stud Book) | OAuth 2.0, FHIR |
| **OMOTE** | Publica resultados y rankings en portal público | API REST (GET /competiciones) | Publication Firewall |
| **AI Platform** | Predice fatiga, riesgo de lesión y declive de rendimiento | gRPC / Event-driven | ML Predictivo, Time Series |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor VAL |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de ML Predictivo para detección de fatiga y prevención de lesiones, Zero-Knowledge Proofs (zk-STARKs) para privacidad en controles de antidoping, Smart Contracts para derechos reproductivos y premios en blockchain (Polygon), criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV) para certificados de rendimiento, integración FHIR con VITA para unificación de historial clínico-deportivo, IoT en tiempo real para telemetría durante competiciones FEI, trigger automático de retiro basado en Digital Twin y ML, Certificados de Rendimiento como Verifiable Credentials (W3C). Actualización de API a v2, nuevos eventos de dominio (8 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`02_EPIC_Vida_Activa_y_Rendimiento/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`02_EPIC_Vida_Activa_y_Rendimiento/03_Business_Rules_Catalog.md`)
- **Anexo C:** Modelo de rendimiento y antidoping (`02_EPIC_Vida_Activa_y_Rendimiento/02_VAL_Performance_and_AntiDoping_Model.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos y LTV (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estándares de competición y Stud Book (`02_EPIC_Vida_Activa_y_Rendimiento/04_Competition_and_StudBook_Standards.md`)
- **Anexo H:** FEI Anti-Doping and Controlled Medication Regulations (`https://inside.fei.org/fei/your-role/veterinarians/medication`)
- **Anexo I:** W3C Verifiable Credentials Data Model (`https://www.w3.org/TR/vc-data-model-2.0/`)

---

<div align="center">
<i>VAL — "Vida Activa y Rendimiento" — El guardián del desempeño deportivo y reproductivo en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>