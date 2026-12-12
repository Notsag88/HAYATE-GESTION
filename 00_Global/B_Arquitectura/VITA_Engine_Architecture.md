# VITA Engine Architecture — Motor de Gestión Veterinaria Integral

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** VITA (生命) — Vida  
> **EPIC:** 07_EPIC_Gestion_Veterinaria_Integral  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, veterinarios clínicos, auditores técnicos y criptográficos  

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

### 1.1. ¿Qué es el Motor VITA?

**VITA (生命)** es el motor de **Gestión Veterinaria Integral** de HAYATE. Es el **guardián clínico del equino** a lo largo de toda su vida, gestionando desde la historia clínica longitudinal hasta intervenciones críticas como cirugías, emergencias y cuidados paliativos, incorporando tecnologías de vanguardia como **FHIR Veterinary**, **Inteligencia Artificial asistida**, **Federated Learning**, **Confidential Computing** y **criptografía post-cuántica** para validez legal de certificados clínicos.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Historia Clínica Longitudinal** | Expediente clínico único con formato SOAP, lista de problemas activos/resueltos | 🔴 Crítica | FHIR Veterinary, Event Sourcing |
| **Anamnesis y Examen Físico** | Registro estructurado de constantes vitales, score de dolor, condición corporal | 🔴 Crítica | HGS, BCS, IoT wearables |
| **Diagnósticos Normalizados** | Codificación con terminologías internacionales (SNOMED-CT, VeNom) | 🔴 Crítica | NLP, ML |
| **Certificados Sanitarios** | Emisión de certificados con firma híbrida PQC (Coggins, aptitud) | 🔴 Crítica | W3C VC, Ed25519 + ML-DSA |
| **Laboratorio e Imagen** | Gestión de órdenes, muestras, resultados con alertas de valores críticos | 🔴 Crítica | LOINC, DICOM, PACS |
| **Odontología y Podología** | Diagrama dental, procedimientos, herraje terapéutico | 🟡 Alta | Computer Vision |
| **Prescripción y Administración** | e-Prescribing con cálculo de dosis por peso, MAR | 🔴 Crítica | Drug interaction DB |
| **Tiempos de Retiro y Antidoping** | Cálculo automático de withdrawal por fármaco/disciplina | 🔴 Crítica | FEI database integration |
| **Sustancias Controladas** | Libro legal con trazabilidad de miligramos, doble firma | 🔴 Crítica | Blockchain-like audit trail |
| **Vacunación y Farmacovigilancia** | Calendario, lotes, fabricantes, eventos adversos | 🔴 Crítica | Batch tracking |
| **Desparasitación con FEC/FECRT** | Manejo basado en evidencia, rotación de principios activos | 🔴 Crítica | ML resistance detection |
| **Consentimiento Informado** | Firma digital de tutor/responsable legal | 🔴 Crítica | Smart Contracts, PQC |
| **Cirugía y Anestesia** | Checklist quirúrgico, monitoreo intraoperatorio, recovery | 🔴 Crítica | Real-time monitoring |
| **Emergencias 24/7 (Cólico)** | Protocolo con cronómetro de ventana crítica | 🔴 Crítica | Real-time alerts |
| **Cuidados Paliativos** | Escala de Calidad de Vida (QoL) objetiva | 🔴 Crítica | IA de QoL, Digital Twin |
| **Bioseguridad y Cuarentena** | Protocolos sanitarios, mapa de contactos | 🔴 Crítica | Contact tracing |
| **Brotes y Denuncia Obligatoria** | AIE, muermo, encefalomielitis, rabia → notificación + bloqueo | 🔴 Crítica | Automated reporting |
| **Zoonosis y Salud del Personal** | Protección de voluntarios/staff, profilaxis | 🟡 Alta | One Health integration |
| **Early Warning Score + IoT** | Detección de deterioro clínico temprano | 🔴 Crítica | ML Predictivo, wearables |
| **Telemedicina e Interconsultas** | Acceso JIT de especialistas externos | 🟡 Alta | Confidential Computing |
| **Costos y Facturación** | Transparencia por animal/caso | 🟡 Alta | ERP integration |
| **Evidencia Clínica Forense** | Integridad, sellado y formato pericial | 🔴 Crítica | PQC, Legal Hold |

### 1.3. Principios de Diseño

1. **Historia Clínica Inmutable**: El expediente clínico es patrimonio del equino, nunca se altera, solo se enmienda con trazabilidad completa
2. **FHIR-First**: Todos los datos clínicos siguen el estándar FHIR Veterinary para interoperabilidad global
3. **IA Asistida con Supervisión Humana**: La IA sugiere diagnósticos y tratamientos, pero el veterinario siempre decide
4. **Confidential Computing para Datos Ultra-Sensibles**: Historias clínicas se procesan en enclaves seguros (AWS Nitro, Intel TDX)
5. **Federated Learning sin Compartir Datos**: Modelos de IA se entrenan colaborativamente entre santuarios sin exponer datos clínicos
6. **One Health Integration**: Integración con salud humana para detección temprana de zoonosis
7. **Validez Legal 20+ años**: Certificados clínicos firmados con criptografía híbrida post-cuántica
8. **Real-Time para Emergencias**: Latencia <100ms para alertas de valores críticos y protocolos de cólico

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor VITA

**VITA es dueño de:**
- Historia clínica longitudinal (formato SOAP, FHIR)
- Episodios de atención (consultas, cirugías, hospitalizaciones)
- Diagnósticos codificados (SNOMED-CT, VeNom)
- Prescripciones y administraciones de medicamentos
- Calendario de vacunación y desparasitación
- Resultados de laboratorio e imagen (DICOM)
- Odontología y podología clínica
- Protocolos de bioseguridad y cuarentena (criterio sanitario)
- Certificados sanitarios (Coggins, aptitud)
- Evidencia clínica forense
- Modelo de IA para detección temprana de enfermedades

**VITA NO es dueño de:**
- Identidad del equino (→ UMA)
- Operaciones de rescate (→ RESCUE)
- Plan de rehabilitación física/conductual (→ KAIFUKU)
- Plan de transición y retiro (→ SHŪTEN)
- Proceso de adopción (→ MATCH)
- Fallecimiento y necropsia (→ MEMORIA)
- Ubicación física y cuarentena operativa (→ TENPO)
- Identidad de actores humanos (→ HITO)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Evaluación de dolor HGS** | KAIFUKU (KAI-06) | **KAIFUKU mide** la escala HGS durante rehabilitación; **VITA prescribe** analgesia basada en ese score. Contrato de eventos: `DolorEvaluado` → `AnalgesiaPrescrita`. |
| **Nutrición para recuperación** | KAIFUKU (KAI-07) | **VITA prescribe** dietas terapéuticas (renal, hepática, laminitis); **KAIFUKU ejecuta** plan de condición corporal. |
| **Herraje rutinario vs. terapéutico** | KAIFUKU (KAI-08) | **KAIFUKU registra** cuidado rutinario; **VITA trata** laminitis, navicular, herraje terapéutico. |
| **Cuarentena logística vs. sanitaria** | RESCUE (RES-14), TENPO (TEN-05) | **VITA define** el protocolo sanitario (duración, tests, criterios de alta); **RESCUE/TENPO ejecutan** el aislamiento físico. |
| **Multimedia general vs. clínica** | UMA (UMA-12) | **UMA gestiona** fotos/documentos generales; **VITA gestiona** imágenes médicas DICOM con visor especializado. |
| **Fallecimiento vs. certificación clínica** | MEMORIA (MEM-01, MEM-02) | **VITA entrega** la HC sellada y certificado de defunción; **MEMORIA ejecuta** necropsia y disposición. |
| **Stock de farmacia vs. prescripción** | TENPO (TEN-09) | **TENPO gestiona** inventario físico y cadena de frío; **VITA valida** clínicamente el dispensado y prescribe. |
| **Peritaje forense vs. expediente judicial** | HOUSHI (HOU-07) | **VITA produce** el peritaje clínico-forense; **HOUSHI lo integra** al expediente judicial como prueba formal. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml VITA_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor VITA — HAYATE (疾風) v2.0

package "Motor VITA (Límites del Motor)" {
    rectangle "Historia Clínica\n(SOAP + FHIR)" as HC
    rectangle "Episodios de Atención\n(Consultas, Cirugías)" as Episodios
    rectangle "Diagnósticos\n(SNOMED-CT, VeNom)" as Diagnosticos
    rectangle "Prescripciones y MAR\n(e-Prescribing)" as Prescripciones
    rectangle "Laboratorio e Imagen\n(LOINC, DICOM, PACS)" as LabImagen
    rectangle "Odontología y Podología\n(Dental Chart)" as OdontoPodo
    rectangle "Vacunación y Farmacovigilancia\n(Lotes, Fabricantes)" as Vacunacion
    rectangle "Certificados Sanitarios\n(Coggins, Aptitud + PQC)" as Certificados
    rectangle "Bioseguridad y Cuarentena\n(Protocolos sanitarios)" as Bioseguridad
    rectangle "IA Clínica\n(Detección temprana, QoL)" as IA
    rectangle "Evidencia Forense\n(Integridad PQC)" as Forense
}

package "Motores Externos (Fuera de VITA)" {
    rectangle "UMA\n(Identidad + Digital Twin)" as UMA
    rectangle "RESCUE\n(Rescate + Triage)" as RESCUE
    rectangle "KAIFUKU\n(Rehabilitación + HGS)" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro + Geriátrico)" as SHUTEN
    rectangle "MATCH\n(Adopción + Aptitud)" as MATCH
    rectangle "MEMORIA\n(Fallecimiento + Necropsia)" as MEMORIA
    rectangle "TENPO\n(Instalaciones + Farmacia)" as TENPO
    rectangle "HITO\n(Actores + Consentimiento)" as HITO
    rectangle "HOUSHI\n(Legal + Peritajes)" as HOUSHI
    rectangle "AI Platform\n(Federated Learning)" as AI
}

' Relaciones de dependencia
UMA --> VITA : "Proporciona identidad\ndel equino"
RESCUE --> VITA : "Entrega equino post-triage\n(D+1 asume VITA)"
KAIFUKU --> VITA : "Solicita analgesia\nbasada en HGS"
VITA --> KAIFUKU : "Prescribe dieta\nterapéutica"
SHUTEN --> VITA : "Consulta historial\nclínico geriátrico"
MATCH --> VITA : "Consulta aptitud\nsanitaria para adopción"
MEMORIA --> VITA : "Solicita HC sellada\npara necropsia"
TENPO --> VITA : "Consulta stock\nde farmacia"
VITA --> TENPO : "Valida clínicamente\ndispensado"
HITO --> VITA : "Proporciona consentimiento\ndel tutor"
HOUSHI --> VITA : "Solicita peritaje\nclínico-forense"
AI --> VITA : "Entrena modelos con\nFederated Learning"
VITA --> AI : "Comparte gradientes\n(sin datos)"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml VITA_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor VITA (Gestión Veterinaria) v2.0

entity "HistoriaClinica" as HC {
    * id: UUID
    --
    equino_id: UUID
    problemas_activos: JSONB (FHIR Condition)
    problemas_resueltos: JSONB
    alergias: JSONB
    antecedentes: JSONB
    tenant_id: UUID
    created_at: datetime
    updated_at: datetime
}

entity "EpisodioAtencion" as Episodio {
    * id: UUID
    --
    hc_id: UUID
    tipo: enum(Consulta, Cirugia, Hospitalizacion, Emergencia, Paliativo)
    fecha_inicio: datetime
    fecha_fin: datetime
    motivo: string
    soap: JSONB (Subjective, Objective, Assessment, Plan)
    diagnostico_principal: string (SNOMED-CT)
    diagnosticos_secundarios: JSONB
    veterinario_id: UUID
    firma_pqc: JSONB (Ed25519 + ML-DSA)
}

entity "Prescripcion" as Prescripcion {
    * id: UUID
    --
    episodio_id: UUID
    medicamento: string
    dosis: decimal
    unidad: string
    via: enum(Oral, Intravenosa, Intramuscular, Subcutanea, Topica)
    frecuencia: string
    duracion: string
    tiempo_retiro: integer (horas)
    disciplina_deportiva: string
    veterinario_id: UUID
    doble_firma: boolean (sustancias controladas)
}

entity "Administracion" as Administracion {
    * id: UUID
    --
    prescripcion_id: UUID
    fecha_hora: datetime
    lote: string
    fabricante: string
    fecha_vencimiento: date
    administrado_por: UUID
    omitido: boolean
    motivo_omision: string
}

entity "ResultadoLaboratorio" as Lab {
    * id: UUID
    --
    episodio_id: UUID
    prueba: string (LOINC)
    valor: decimal
    unidad: string
    valor_referencia_min: decimal
    valor_referencia_max: decimal
    es_critico: boolean (Panic Value)
    laboratorio_id: UUID
    fecha: datetime
}

entity "ImagenMedica" as Imagen {
    * id: UUID
    --
    episodio_id: UUID
    tipo: enum(Radiografia, Ecografia, Resonancia, Endoscopia)
    dicom_url: string
    informe: text
    radiologo_id: UUID
    fecha: datetime
}

entity "Vacunacion" as Vacuna {
    * id: UUID
    --
    equino_id: UUID
    vacuna: string
    lote: string
    fabricante: string
    fecha_aplicacion: date
    proximo_refuerzo: date
    evento_adverso: boolean
    notificado: boolean
}

entity "Desparasitacion" as Desparasitacion {
    * id: UUID
    --
    equino_id: UUID
    principio_activo: string
    fec_pre: integer (huevos/gramo)
    fec_post: integer
    fecrt: float (% reducción)
    resistencia_detectada: boolean
    fecha: date
}

entity "CertificadoSanitario" as Certificado {
    * id: UUID
    --
    equino_id: UUID
    tipo: enum(Coggins, AptitudTraslado, AptitudCompetencia, SaludGeneral)
    vc_id: UUID (W3C Verifiable Credential)
    firma_clasica: string (Ed25519)
    firma_pqc: string (ML-DSA)
    fecha_emision: date
    validez_hasta: date
    veterinario_id: UUID
}

entity "ProtocoloBioseguridad" as Bioseguridad {
    * id: UUID
    --
    nombre: string
    tipo: enum(Cuarentena, Aislamiento, Desinfeccion)
    duracion_dias: integer
    criterios_alta: JSONB
    enfermedades_cubiertas: JSONB
}

entity "AlertaTemprana" as Alerta {
    * id: UUID
    --
    equino_id: UUID
    tipo: enum(DeterioroClinico, ValorCritico, Brote, Zoonosis)
    severidad: enum(Bajo, Medio, Alto, Critico)
    descripcion: string
    accion_requerida: string
    fecha: datetime
    resuelta: boolean
}

' Relaciones
HC ||--o{ Episodio : "contiene"
Episodio ||--o{ Prescripcion : "genera"
Prescripcion ||--o{ Administracion : "se administra"
Episodio ||--o{ Lab : "solicita"
Episodio ||--o{ Imagen : "solicita"
HC ||--o{ Vacuna : "registra"
HC ||--o{ Desparasitacion : "registra"
HC ||--o{ Certificado : "emite"
HC ||--o{ Alerta : "genera"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **SNOMED-CT Code** | code (string[18]), description (string) | Código válido de terminología SNOMED-CT Veterinary |
| **LOINC Code** | code (string[8]), name (string) | Código válido de terminología LOINC |
| **Dosis** | cantidad (decimal), unidad (mg, mL, UI), peso_animal (kg) | Dosis dentro de rango terapéutico |
| **TiempoRetiro** | horas (integer), disciplina (FEI, hípica, etc.) | Cumple normativa FEI/organismo |
| **ValorLaboratorio** | valor (decimal), unidad, referencia_min, referencia_max, es_critico | Alerta automática si fuera de rango o crítico |
| **FirmaHibridaPQC** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161) | Ambas firmas válidas, timestamp certificado |
| **QoL Score** | score (0-10), componentes (dolor, movilidad, apetito, hidratación) | Score <4 activa protocolo de eutanasia |
| **FEC Count** | huevos_gramo (integer), metodo (McMaster, etc.) | Valor dentro de rango esperado |

### 3.3. Agregados

**Aggregate Root: HistoriaClinica**
- Controla acceso a todos los episodios de atención
- Valida invariantes de negocio (ej: no prescribir sin episodio activo)
- Emite eventos de dominio firmados con PQC
- Garantiza consistencia transaccional
- Mantiene lista de problemas activos/resueltos

**Invariantes del Aggregate:**
1. Toda prescripción debe estar asociada a un episodio de atención activo
2. Las sustancias controladas requieren doble firma veterinaria
3. Los tiempos de retiro deben calcularse automáticamente según fármaco y disciplina
4. Los valores críticos de laboratorio deben disparar alertas inmediatas
5. Los certificados sanitarios deben tener firma híbrida PQC
6. Las enmiendas a la HC deben preservar el original con trazabilidad completa
7. Los datos clínicos ultra-sensibles se procesan en Confidential Computing enclaves

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: VITA Engine API
  description: Motor de Gestión Veterinaria Integral con FHIR, IA y PQC
  version: 2.0.0

paths:
  /api/v2/historias-clinicas:
    post:
      summary: Crear historia clínica para equino
      operationId: crearHistoriaClinica
      tags: [HistoriaClinica]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearHCDTO'
      responses:
        '201':
          description: Historia clínica creada
        '409':
          description: Ya existe HC para este equino

  /api/v2/historias-clinicas/{id}:
    get:
      summary: Consultar historia clínica completa (FHIR)
      operationId: consultarHC
      tags: [HistoriaClinica]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Historia clínica en formato FHIR
        '404':
          description: HC no encontrada

  /api/v2/episodios:
    post:
      summary: Abrir episodio de atención
      operationId: abrirEpisodio
      tags: [Episodio]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AbrirEpisodioDTO'
      responses:
        '201':
          description: Episodio abierto

  /api/v2/episodios/{id}/soap:
    patch:
      summary: Registrar nota SOAP
      operationId: registrarSOAP
      tags: [Episodio]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SOAPDTO'
      responses:
        '200':
          description: SOAP registrado

  /api/v2/prescripciones:
    post:
      summary: Prescribir medicamento (con cálculo de tiempo de retiro)
      operationId: prescribir
      tags: [Prescripcion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PrescribirDTO'
      responses:
        '201':
          description: Prescripción creada con tiempo de retiro calculado
        '400':
          description: Dosis fuera de rango o interacción detectada

  /api/v2/administraciones:
    post:
      summary: Registrar administración de medicamento (MAR)
      operationId: administrar
      tags: [Administracion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AdministrarDTO'
      responses:
        '201':
          description: Administración registrada

  /api/v2/laboratorio/resultados:
    post:
      summary: Cargar resultado de laboratorio (con alerta de valor crítico)
      operationId: cargarResultadoLab
      tags: [Laboratorio]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ResultadoLabDTO'
      responses:
        '201':
          description: Resultado cargado
        '202':
          description: Resultado cargado con alerta de valor crítico

  /api/v2/certificados/coggins:
    post:
      summary: Emitir certificado Coggins como Verifiable Credential
      operationId: emitirCoggins
      tags: [Certificados]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EmitirCogginsDTO'
      responses:
        '201':
          description: Certificado emitido con firma híbrida PQC

  /api/v2/alertas-tempranas:
    get:
      summary: Consultar alertas de deterioro clínico (IA + IoT)
      operationId: consultarAlertas
      tags: [Alertas]
      responses:
        '200':
          description: Lista de alertas activas

components:
  schemas:
    CrearHCDTO:
      type: object
      required: [equino_id]
      properties:
        equino_id:
          type: string
          format: uuid
        alergias:
          type: array
          items:
            type: string
        antecedentes:
          type: string

    AbrirEpisodioDTO:
      type: object
      required: [hc_id, tipo, motivo, veterinario_id]
      properties:
        hc_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Consulta, Cirugia, Hospitalizacion, Emergencia, Paliativo]
        motivo:
          type: string
        veterinario_id:
          type: string
          format: uuid

    SOAPDTO:
      type: object
      required: [subjetivo, objetivo, evaluacion, plan]
      properties:
        subjetivo:
          type: string
        objetivo:
          type: object
          properties:
            constantes_vitales:
              type: object
            peso:
              type: number
            condicion_corporal:
              type: integer
            score_dolor_hgs:
              type: integer
        evaluacion:
          type: string
        plan:
          type: string

    PrescribirDTO:
      type: object
      required: [episodio_id, medicamento, dosis, unidad, via, frecuencia, duracion]
      properties:
        episodio_id:
          type: string
          format: uuid
        medicamento:
          type: string
        dosis:
          type: number
        unidad:
          type: string
        via:
          type: string
          enum: [Oral, Intravenosa, Intramuscular, Subcutanea, Topica]
        frecuencia:
          type: string
        duracion:
          type: string
        disciplina_deportiva:
          type: string
          description: "Para cálculo de tiempo de retiro"
        es_controlada:
          type: boolean
          description: "Requiere doble firma"

    AdministrarDTO:
      type: object
      required: [prescripcion_id, lote, fabricante, fecha_vencimiento, administrado_por]
      properties:
        prescripcion_id:
          type: string
          format: uuid
        lote:
          type: string
        fabricante:
          type: string
        fecha_vencimiento:
          type: string
          format: date
        administrado_por:
          type: string
          format: uuid
        omitido:
          type: boolean
        motivo_omision:
          type: string

    ResultadoLabDTO:
      type: object
      required: [episodio_id, prueba, valor, unidad]
      properties:
        episodio_id:
          type: string
          format: uuid
        prueba:
          type: string
          description: "Código LOINC"
        valor:
          type: number
        unidad:
          type: string
        laboratorio_id:
          type: string
          format: uuid

    EmitirCogginsDTO:
      type: object
      required: [equino_id, resultado, veterinario_id, firma_pqc]
      properties:
        equino_id:
          type: string
          format: uuid
        resultado:
          type: string
          enum: [Negativo, Positivo, Sospechoso]
        veterinario_id:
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
| **HistoriaClinicaCreada** | `{hc_id, equino_id, tenant_id}` | Creación de HC | KIZUSHI, UMA (actualiza Digital Twin) | SHA-512 + ML-DSA |
| **EpisodioAbierto** | `{episodio_id, hc_id, tipo, veterinario_id}` | Apertura de episodio | KIZUSHI, NOTIFY | SHA-512 + ML-DSA |
| **DiagnosticoRegistrado** | `{episodio_id, snomed_code, descripcion}` | Registro de diagnóstico | KIZUSHI, AI Platform (entrenamiento) | SHA-512 + ML-DSA |
| **PrescripcionEmitida** | `{prescripcion_id, medicamento, dosis, tiempo_retiro}` | Emisión de prescripción | KIZUSHI, TENPO (descuenta stock), VAL (bloquea competición) | SHA-512 + ML-DSA |
| **AdministracionRegistrada** | `{administracion_id, lote, fabricante, administrado_por}` | Administración de medicamento | KIZUSHI, Farmacovigilancia | SHA-512 + ML-DSA |
| **ValorCriticoDetectado** | `{lab_id, prueba, valor, referencia, equino_id}` | Resultado de laboratorio fuera de rango | KIZUSHI, NOTIFY (alerta inmediata), Veterinario responsable | SHA-512 + ML-DSA |
| **TiempoRetiroVencido** | `{prescripcion_id, equino_id, disciplina}` | Vencimiento de tiempo de retiro | KIZUSHI, VAL (desbloquea competición), NOTIFY | SHA-512 + ML-DSA |
| **ControladoDispensado** | `{administracion_id, medicamento, miligramos, doble_firma}` | Dispensado de sustancia controlada | KIZUSHI, HOUSHI (libro legal), NOTIFY | SHA-512 + ML-DSA |
| **VacunaAplicada** | `{vacunacion_id, vacuna, lote, fabricante, proximo_refuerzo}` | Aplicación de vacuna | KIZUSHI, NOTIFY (recordatorio de refuerzo) | SHA-512 + ML-DSA |
| **EventoAdversoNotificado** | `{vacunacion_id, descripcion, gravedad}` | Evento adverso post-vacunación | KIZUSHI, Autoridades sanitarias, Farmacovigilancia | SHA-512 + ML-DSA |
| **ResistenciaAntihelminticaDetectada** | `{desparasitacion_id, fecrt, principio_activo}` | FECRT < 95% | KIZUSHI, AI Platform (modelo de resistencia) | SHA-512 + ML-DSA |
| **CertificadoEmitido** | `{certificado_id, tipo, vc_id, firma_pqc}` | Emisión de certificado sanitario | KIZUSHI, NOTIFY (envío a propietario), SENASA (si aplica) | SHA-512 + ML-DSA |
| **BroteDetectado** | `{alerta_id, enfermedad, equinos_afectados[], zona}` | Detección de brote | KIZUSHI, SENASA (notificación obligatoria), NOTIFY | SHA-512 + ML-DSA |
| **DeterioroClinicoDetectado** | `{alerta_id, equino_id, qol_score, predicciones}` | IA detecta deterioro | KIZUSHI, NOTIFY (alerta a veterinario), KAIFUKU (ajusta rehabilitación) | SHA-512 + ML-DSA |
| **EutanasiaPropuesta** | `{equino_id, qol_score, justificacion, veterinario_id}` | QoL < 4 | KIZUSHI, MEMORIA (inicia protocolo), HITO (notifica a tutor) | SHA-512 + ML-DSA |
| **HCSELLADA** | `{hc_id, equino_id, motivo, firma_pqc}` | Fallecimiento del equino | KIZUSHI (archivo inmutable), MEMORIA | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml VITA_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor VITA v2.0

actor Veterinario
participant "VITA Service" as VITA
participant "FHIR Adapter" as FHIR
participant "IA Platform\n(Federated Learning)" as IA
participant "Crypto Module\n(Agile + PQC)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY
participant "TENPO\n(Farmacia)" as TENPO
participant "VAL\n(Antidoping)" as VAL

Veterinario -> VITA : 1. POST /prescripciones\n(PrescribirDTO)
VITA -> VITA : 2. Valida dosis\n(rango terapéutico)
VITA -> IA : 3. Consulta interacciones\n(ML asistido)
IA --> VITA : 4. Sin interacciones\n(explicabilidad)
VITA -> VITA : 5. Calcula tiempo de retiro\n(FEI database)
VITA -> Crypto : 6. Firma prescripción\n(Ed25519 + ML-DSA)
Crypto --> VITA : 7. Firma híbrida PQC
VITA -> FHIR : 8. Transforma a FHIR\n(Prescription resource)
FHIR --> VITA : 9. FHIR validado
VITA -> KIZUSHI : 10. Persiste evento\n(PrescripcionEmitida)\ncon firma PQC
KIZUSHI -> KIZUSHI : 11. Sella con hash\n(SHA-512 encadenado)
VITA -> MQ : 12. Publica evento
MQ -> TENPO : 13. Descuenta stock\nde farmacia
MQ -> VAL : 14. Bloquea competición\nhasta vencimiento retiro
MQ -> NOTIFY : 15. Notifica a staff\n"Prescripción emitida"
VITA --> Veterinario : 16. Response 201\n(PrescripcionDTO + tiempo_retiro)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Episodio de Atención

```plantuml
@startuml VITA_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Episodio de Atención Veterinaria (VITA) v2.0

[*] --> Abierto : "Veterinario abre episodio\n(con firma PQC)"

Abierto --> EnDiagnostico : "Registra anamnesis\ny examen físico"
EnDiagnostico --> EnTratamiento : "Emite prescripción\n(IA asiste)"
EnDiagnostico --> EnCirugia : "Requiere cirugía\n(checklist pre-op)"
EnDiagnostico --> EnEmergencia : "Cólico o trauma\n(protocolo urgente)"
EnDiagnostico --> Paliativo : "QoL < 4\n(IA de Calidad de Vida)"

EnTratamiento --> EnSeguimiento : "Tratamiento iniciado\n(MAR activo)"
EnCirugia --> EnRecuperacion : "Cirugía completada\n(monitoreo post-op)"
EnEmergencia --> EnTratamiento : "Estabilizado\n(protocolo cólico)"
EnEmergencia --> Fallecido : "No responde a tratamiento\n(eutanasia de emergencia)"

EnSeguimiento --> Resuelto : "Problema resuelto\n(episodio cerrado)"
EnSeguimiento --> EnDiagnostico : "Recaída o complicación\n(nuevo diagnóstico)"
EnRecuperacion --> EnSeguimiento : "Recuperación estable\n(continúa tratamiento)"
EnRecuperacion --> EnEmergencia : "Complicación post-op\n(re-ingreso a emergencia)"

Paliativo --> Fallecido : "Eutanasia ejecutada\n(consentimiento + protocolo)"
Paliativo --> EnSeguimiento : "Mejoría inesperada\n(QoL > 4)"

Fallecido --> [*] : "HC sellada\n(MEMORIA + KIZUSHI\nfirma PQC)"
Resuelto --> [*] : "Episodio archivado\n(con trazabilidad)"

note right of Abierto
  Episodio abierto
  Veterinario asignado
  Consentimiento obtenido
end note

note right of EnEmergencia
  Protocolo de cólico
  Cronómetro de ventana crítica
  Monitoreo continuo
end note

note right of Paliativo
  QoL Score < 4
  IA de Calidad de Vida
  Consentimiento de tutor
end note

note right of Fallecido
  HC sellada
  Certificado defunción
  Firma híbrida PQC
  Validez 20+ años
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **Abierto** | EnDiagnostico | AnamnesisRegistrada | Examen físico completado | Ed25519 + ML-DSA |
| **EnDiagnostico** | EnTratamiento | PrescripcionEmitida | Diagnóstico codificado (SNOMED-CT) | Ed25519 + ML-DSA |
| **EnDiagnostico** | EnCirugia | CirugiaProgramada | Checklist pre-op completado, consentimiento firmado | Ed25519 + ML-DSA |
| **EnDiagnostico** | EnEmergencia | EmergenciaDeclarada | Cólico/trauma detectado, protocolo activado | Ed25519 + ML-DSA |
| **EnDiagnostico** | Paliativo | QoLEvaluado | QoL Score < 4, consentimiento de tutor | Ed25519 + ML-DSA |
| **EnTratamiento** | EnSeguimiento | TratamientoIniciado | MAR activo, primera administración registrada | Ed25519 + ML-DSA |
| **EnCirugia** | EnRecuperacion | CirugiaCompletada | Checklist post-op, monitoreo iniciado | Ed25519 + ML-DSA |
| **EnEmergencia** | EnTratamiento | Estabilizado | Constantes vitales estables, protocolo cólico completado | Ed25519 + ML-DSA |
| **EnEmergencia** | Fallecido | NoResponde | Eutanasia de emergencia, certificado defunción | Ed25519 + ML-DSA |
| **EnSeguimiento** | Resuelto | ProblemaResuelto | Criterios de resolución cumplidos | Ed25519 + ML-DSA |
| **EnSeguimiento** | EnDiagnostico | RecaidaDetectada | Nuevos síntomas, IA detecta deterioro | Ed25519 + ML-DSA |
| **EnRecuperacion** | EnSeguimiento | RecuperacionEstable | Constantes estables, herida quirúrgica evolucionando bien | Ed25519 + ML-DSA |
| **EnRecuperacion** | EnEmergencia | ComplicacionPostOp | Hemorragia, infección, dehiscencia | Ed25519 + ML-DSA |
| **Paliativo** | Fallecido | EutanasiaEjecutada | Consentimiento firmado, protocolo ético, sustancia controlada registrada | Ed25519 + ML-DSA |
| **Paliativo** | EnSeguimiento | MejoriaInesperada | QoL Score > 4, reevaluación favorable | Ed25519 + ML-DSA |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición EnDiagnostico → Paliativo con IA de QoL
interface TransicionPaliativoContext {
  qolScore: {
    score: number; // 0-10
    componentes: {
      dolor: number; // 0-2 (HGS)
      movilidad: number; // 0-2
      apetito: number; // 0-2
      hidratacion: number; // 0-2
      interaccion_social: number; // 0-2
    };
    evaluado_por: 'IA' | 'Veterinario' | 'Ambos';
    fecha_evaluacion: datetime;
  };
  consentimiento: {
    tutor_id: UUID;
    firmado: boolean;
    fecha: datetime;
    firma_pqc?: {
      clasica: string;
      pqc: string;
    };
  };
  veterinario: {
    id: UUID;
    matricula: string;
    rol: string;
  };
}

function puedeIniciarPaliativos(equino: Equino, contexto: TransicionPaliativoContext): boolean {
  // Guarda 1: QoL Score debe ser < 4
  if (contexto.qolScore.score >= 4) {
    return false;
  }
  
  // Guarda 2: QoL debe ser evaluado por IA + Veterinario (doble validación)
  if (contexto.qolScore.evaluado_por !== 'Ambos') {
    return false;
  }
  
  // Guarda 3: Consentimiento del tutor debe estar firmado con PQC
  if (!contexto.consentimiento.firmado) {
    return false;
  }
  
  if (!contexto.consentimiento.firma_pqc?.clasica || 
      !contexto.consentimiento.firma_pqc?.pqc) {
    return false;
  }
  
  // Guarda 4: Veterinario debe estar matriculado
  if (!contexto.veterinario.matricula) {
    return false;
  }
  
  // Guarda 5: No debe haber tratamientos curativos activos
  if (equino.tratamientos_activos.length > 0) {
    return false;
  }
  
  return true;
}
```

---

## 6. Integración con SHUGO IAM

### 6.1. Modelo de Integración

```plantuml
@startuml VITA_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración VITA ↔ SHUGO IAM v2.0

package "HAYATE - VITA Engine" {
    rectangle "VITA Service" as VITA
    rectangle "HC Aggregate" as HC
    rectangle "Confidential Computing\n(AWS Nitro Enclave)" as Enclave
    rectangle "Crypto Module\n(Agile + PQC)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
VITA --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> VITA : "2. Token válido + claims"

' Flujo de autorización
VITA --> TORII : "3. Evalúa permiso\n(ej: 'hc:editar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: veterinario → equino)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> VITA : "6. Decisión de acceso"

' Flujo de acceso JIT (especialista externo)
VITA --> TORII : "7. Solicita acceso JIT\n(especialista externo)"
TORII --> KIZUNA : "8. Evalúa aprobación\n(workflow)"
KIZUNA --> TORII : "9. Aprobado (temporal)"
TORII --> VITA : "10. Acceso JIT otorgado\n(expira en 24h)"

' Flujo de break-glass (emergencia)
VITA --> TORII : "11. Break-glass\n(emergencia 24/7)"
TORII --> VITA : "12. Acceso inmediato\n(auditoría reforzada)"
VITA --> KIZUSHI : "13. Log de break-glass\n(firma PQC)"

' Flujo de firma PQC en enclave seguro
VITA --> Enclave : "14. Procesa datos clínicos\n(confidential computing)"
Enclave --> Crypto : "15. Firma certificado\n(Ed25519 + ML-DSA)"
Crypto --> VITA : "16. Certificado firmado"

@enduml
```

### 6.2. Roles y Permisos en VITA

| Rol SHUGO | Permisos en VITA | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Veterinario_Clinico** | CRUD completo de HC, prescripciones, certificados | Tenant propio | OIDC + ReBAC |
| **Veterinario_Emergencia** | Acceso 24/7 con break-glass, protocolos de cólico | Tenant propio | OIDC + Break-Glass |
| **Veterinario_Externo** | Acceso JIT a HC específica (24h), solo lectura | HC asignada | OIDC + JIT + Confidential Computing |
| **Etólogo** | Lectura de HC, edición de atributos conductuales | Tenant propio | OIDC + ABAC |
| **Staff_Cuidados** | Registro de administraciones (MAR), observaciones | Tenant propio | OIDC + ABAC |
| **Adoptante** | Lectura de HC resumida (datos sensibles ocultos) | Solo equinos adoptados | OIDC + ZKP |
| **Auditor_Veterinario** | Lectura completa de HC y logs de auditoría | Tenant asignado | OIDC + WORM |
| **SENASA** | Lectura de certificados sanitarios, reportes de brotes | Todos los tenants (regulatorio) | OIDC + ABAC |
| **Laboratorio** | Carga de resultados de laboratorio | Tenant propio | OIDC + API Key |
| **Farmacéutico** | Gestión de stock de farmacia, validación de dispensado | Tenant propio | OIDC + ReBAC |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Endpoint: `https://shugo.hayate.io/oauth2/authorize`
- Token format: JWT (RS256 + ML-DSA para future-proof)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.hc:read`, `hayate.hc:write`, `hayate.certificados:emit`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `veterinario:tipo:id → equino:tipo:id` con relación `puede_atender`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_vital != 'Fallecido' OR rol == 'Auditor'`

**Acceso JIT:**
- Workflow: Solicitud → Aprobación (Coordinador Clínico) → Acceso temporal (24h) → Expiración automática
- Audit: Todo acceso JIT se registra en KIZUSHI con firma PQC

**Break-Glass:**
- Trigger: Emergencia 24/7 (cólico, trauma)
- Acceso: Inmediato, sin aprobación previa
- Audit: Auditoría reforzada post-emergencia (revisión en 24h)

**Confidential Computing:**
- Enclave: AWS Nitro Enclaves o Intel TDX
- Datos: Historias clínicas ultra-sensibles, datos de denunciantes
- Acceso: Solo VITA Service puede acceder al enclave

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **Caché** | Multi-layer caching | Redis para sesiones y read models frecuentes, CDN para imágenes DICOM |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |
| **Async Processing** | Message queues | RabbitMQ para eventos de dominio, procesamiento asíncrono |
| **DICOM Storage** | Object storage | AWS S3 / MinIO para imágenes médicas |
| **IA/ML** | Model serving escalable | TensorFlow Serving, Federated Learning para entrenamiento distribuido |
| **Confidential Computing** | Enclaves seguros | AWS Nitro Enclaves para datos ultra-sensibles |
| **Real-Time** | WebSockets + IoT | Monitoreo continuo de constantes vitales, alertas inmediatas |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura HC)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (escritura episodio)** | < 200ms | Prometheus + Grafana |
| **Latencia p95 (firma PQC)** | < 50ms | Application metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **Tiempo de búsqueda** | < 300ms (full-text) | Elasticsearch metrics |
| **Emisión de certificado VC** | < 5s (PDF firmado PQC) | Application metrics |
| **Alerta de valor crítico** | < 10s (detección → notificación) | Real-time monitoring |
| **Federated Learning round** | < 1h (entrenamiento distribuido) | ML Platform metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Episodios activos** | 1,000 | 50,000 | Capacidad operativa de veterinarios |
| **Prescripciones por episodio** | 50 | — | Límite clínico razonable |
| **Imágenes DICOM por episodio** | 100 | — | Almacenamiento en S3 |
| **Certificados emitidos por día** | 100 | 5,000 | Costo de firma PQC |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |
| **Alertas de valor crítico por día** | 50 | 2,000 | Prevención de fatiga de alertas |
| **Modelos IA por tenant** | 10 | 100 | GPU resources |
| **Accesos JIT activos** | 20 | 500 | Seguridad de datos clínicos |

---

## 8. ADRs del Motor

### 8.1. ADR-VITA-001: FHIR Veterinary como Estándar de Interoperabilidad

- **Estado**: Aceptado
- **Contexto**: Necesidad de interoperabilidad con clínicas, laboratorios y organismos sanitarios globales
- **Decisión**: Adoptar FHIR Veterinary (HL7) como estándar para todos los datos clínicos
- **Consecuencias**:
  - ✅ Interoperabilidad global con sistemas de salud veterinaria
  - ✅ Integración con One Health (salud humana-animal-ambiental)
  - ✅ Compatibilidad con SENASA, USDA, EFSA
  - ⚠️ Complejidad de implementación (FHIR es extenso)
  - ⚠️ Curva de aprendizaje para desarrolladores

### 8.2. ADR-VITA-002: Federated Learning para Modelos Clínicos

- **Estado**: Aceptado
- **Contexto**: Necesidad de entrenar modelos de IA con datos de múltiples santuarios sin compartir datos clínicos sensibles
- **Decisión**: Implementar Federated Learning donde cada santuario entrena localmente y solo comparte gradientes
- **Consecuencias**:
  - ✅ Privacidad de datos clínicos preservada
  - ✅ Modelos más robustos con datos diversos
  - ✅ Cumplimiento GDPR/LGPD
  - ⚠️ Complejidad de infraestructura de FL
  - ⚠️ Latencia de rondas de entrenamiento

### 8.3. ADR-VITA-003: Confidential Computing para Datos Ultra-Sensibles

- **Estado**: Aceptado
- **Contexto**: Historias clínicas y datos de denunciantes requieren protección máxima incluso del cloud provider
- **Decisión**: Procesar datos ultra-sensibles en enclaves seguros (AWS Nitro, Intel TDX)
- **Consecuencias**:
  - ✅ Protección contra accesos no autorizados (incluido cloud provider)
  - ✅ Cumplimiento de regulaciones estrictas (GDPR, AI Act)
  - ✅ Confianza de usuarios y autoridades
  - ⚠️ Costo adicional de infraestructura
  - ⚠️ Complejidad de desarrollo en enclaves

### 8.4. ADR-VITA-004: IA Asistida con Supervisión Humana Obligatoria

- **Estado**: Aceptado
- **Contexto**: Decisiones clínicas críticas (diagnósticos, tratamientos, eutanasia) requieren juicio humano
- **Decisión**: IA sugiere pero nunca decide; veterinario siempre valida; explicabilidad obligatoria
- **Consecuencias**:
  - ✅ Cumplimiento AI Act (UE)
  - ✅ Responsabilidad clínica clara
  - ✅ Confianza de veterinarios y usuarios
  - ⚠️ Latencia adicional por validación humana
  - ⚠️ Costo de entrenamiento en explicabilidad

### 8.5. ADR-VITA-005: Tiempos de Retiro Automáticos con Base de Datos FEI

- **Estado**: Aceptado
- **Contexto**: Caballos de competición no pueden competir hasta pasar el tiempo de retiro de cada fármaco
- **Decisión**: Integrar con base de datos FEI para cálculo automático de withdrawal times por fármaco y disciplina
- **Consecuencias**:
  - ✅ Prevención de positivos por dopaje
  - ✅ Cumplimiento normativo FEI
  - ✅ Automatización de bloqueos/desbloqueos
  - ⚠️ Dependencia de API externa (FEI)
  - ⚠️ Actualización constante de base de datos

### 8.6. ADR-VITA-006: Libro Legal de Sustancias Controladas con Trazabilidad de Miligramos

- **Estado**: Aceptado
- **Contexto**: Ketamina, opioides y barbitúricos requieren trazabilidad exacta de miligramos por ley
- **Decisión**: Implementar libro legal con doble firma, arqueos periódicos y trazabilidad completa de miligramos
- **Consecuencias**:
  - ✅ Cumplimiento legal estricto
  - ✅ Prevención de desvíos de sustancias controladas
  - ✅ Auditoría fiscalizable
  - ⚠️ Complejidad de implementación
  - ⚠️ Overhead operativo (doble firma, arqueos)

### 8.7. ADR-VITA-007: Protocolo de Cólico con Cronómetro de Ventana Crítica

- **Estado**: Aceptado
- **Contexto**: El cólico es la primera causa de muerte en equinos; la ventana de intervención es crítica
- **Decisión**: Implementar protocolo de cólico con cronómetro de ventana crítica, alertas en tiempo real y escalado automático
- **Consecuencias**:
  - ✅ Reducción de mortalidad por cólico
  - ✅ Respuesta rápida y coordinada
  - ✅ Trazabilidad completa del protocolo
  - ⚠️ Requiere monitoreo 24/7
  - ⚠️ Fatiga de alertas si no se calibra bien

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 07 README** | `07_EPIC_Gestion_Veterinaria_Integral/00_README.md` | Índice del EPIC |
| **Domain Model** | `07_EPIC_Gestion_Veterinaria_Integral/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Clinical Record Model** | `07_EPIC_Gestion_Veterinaria_Integral/02_VIT_Clinical_Record_and_Workflow_Model.md` | Modelo de HC y flujo |
| **Business Rules** | `07_EPIC_Gestion_Veterinaria_Integral/03_Business_Rules_Catalog.md` | Reglas BR-VIT-XXX |
| **Veterinary Standards** | `07_EPIC_Gestion_Veterinaria_Integral/04_Veterinary_Standards_and_Terminologies.md` | SNOMED-CT, LOINC, DICOM |
| **Data Dictionary** | `07_EPIC_Gestion_Veterinaria_Integral/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `07_EPIC_Gestion_Veterinaria_Integral/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Medication Safety** | `07_EPIC_Gestion_Veterinaria_Integral/11_Medication_Safety_and_Controlled_Substances.md` | Seguridad de medicación |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor VITA

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **VIT-01** | Gestionar Historia Clínica Única Longitudinal (SOAP + Lista de Problemas) | 🔴 Sí | FHIR, Event Sourcing, PQC |
| **VIT-02** | Registrar Anamnesis y Examen Físico Estructurado | 🔴 Sí | HGS, BCS, IoT wearables |
| **VIT-03** | Gestionar Diagnósticos con Terminología Normalizada | 🔴 Sí | SNOMED-CT, NLP |
| **VIT-04** | Emitir Certificados Sanitarios y de Aptitud | 🔴 Sí | W3C VC, PQC |
| **VIT-05** | Gestionar Órdenes y Muestras de Laboratorio | 🔴 Sí | LOINC, valores críticos |
| **VIT-06** | Gestionar Estudios de Imagen (DICOM/PACS) | 🟡 Fase 2 | DICOM, PACS |
| **VIT-07** | Gestionar Odontología Equina (Dental Chart) | 🟢 Fase 3 | Computer Vision |
| **VIT-08** | Gestionar Podología Clínica y Herraje Terapéutico | 🟢 Fase 3 | Imagenología |
| **VIT-09** | Prescribir y Administrar Medicación (e-Prescribing + MAR) | 🔴 Sí | Drug interaction DB |
| **VIT-10** | Gestionar Tiempos de Retiro y Antidoping | 🔴 Sí | FEI database, VAL integration |
| **VIT-11** | Gestionar Sustancias Controladas y Libro Legal | 🔴 Sí | Doble firma, trazabilidad mg |
| **VIT-12** | Gestionar Vacunación, Lotes y Farmacovigilancia | 🔴 Sí | Batch tracking, notificación |
| **VIT-13** | Gestionar Desparasitación con Control de Resistencia (FEC/FECRT) | 🔴 Sí | ML resistance detection |
| **VIT-14** | Gestionar Consentimiento Informado de Procedimientos | 🔴 Sí | Smart Contracts, PQC |
| **VIT-15** | Gestionar Cirugía y Anestesia (Checklist + Registro Anestésico) | 🟡 Fase 2 | Real-time monitoring |
| **VIT-16** | Gestionar Emergencias y Guardia 24/7 (Protocolo de Cólico) | 🔴 Sí | Cronómetro, alertas real-time |
| **VIT-17** | Gestionar Cuidados Paliativos y Escala de Calidad de Vida | 🔴 Sí | IA QoL, Digital Twin |
| **VIT-18** | Definir y Controlar Protocolos de Bioseguridad y Cuarentena | 🔴 Sí | Contact tracing |
| **VIT-19** | Gestionar Brotes y Enfermedades de Denuncia Obligatoria | 🔴 Sí | Automated reporting |
| **VIT-20** | Gestionar Zoonosis y Salud del Personal Expuesto | 🟡 Fase 2 | One Health |
| **VIT-21** | Detectar Deterioro Clínico Temprano (Early Warning Score + IoT) | 🔴 Sí | ML Predictivo, wearables |
| **VIT-22** | Gestionar Telemedicina e Interconsultas con Acceso Temporal SHUGO | 🟡 Fase 2 | JIT, Confidential Computing |
| **VIT-23** | Gestionar Costos, Presupuestos y Facturación Veterinaria | 🟡 Fase 2 | ERP integration |
| **VIT-24** | Gestionar Evidencia Clínica Forense y Peritajes | 🔴 Sí | PQC, Legal Hold |

### 9.3. Motores Relacionados

| Motor | Relación con VITA | Tipo de Integración | Tecnologías |
|-------|-------------------|---------------------|-------------|
| **UMA** | Proporciona identidad del equino | API REST (GET /equinos/{id}) | DIDs, Digital Twin |
| **RESCUE** | Entrega equino post-triage (D+1 asume VITA) | Event (RescateCompletado) | Edge AI |
| **KAIFUKU** | Solicita analgesia basada en HGS | Event (DolorEvaluado → AnalgesiaPrescrita) | IA QoL |
| **SHŪTEN** | Consulta historial clínico geriátrico | API REST (GET /equinos/{id}/hc) | ML de envejecimiento |
| **MATCH** | Consulta aptitud sanitaria para adopción | API REST (GET /equinos/{id}/aptitud) | Smart Contracts |
| **MEMORIA** | Solicita HC sellada para necropsia | Event (FallecimientoRegistrado → HCSellada) | PQC, LTV |
| **TENPO** | Consulta stock de farmacia | API REST (GET /farmacia/stock) | IoT |
| **HITO** | Proporciona consentimiento del tutor | SHUGO IAM (OIDC) | Smart Contracts |
| **HOUSHI** | Solicita peritaje clínico-forense | API REST (POST /peritajes) | PQC, Legal Hold |
| **KIZUSHI** | Recibe todos los eventos de VITA | Event Sourcing (hash encadenado) | SHA-512, ML-DSA |
| **AI Platform** | Entrena modelos con Federated Learning | gRPC / Event-driven | Federated Learning |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor VITA |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de FHIR Veterinary, Federated Learning, IA asistida (Computer Vision, NLP, ML Predictivo), Confidential Computing, One Health, W3C Verifiable Credentials para certificados, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA), Digital Twin para simulación de salud, Early Warning Score + IoT, protocolo de cólico con cronómetro, libro legal de sustancias controladas, tiempos de retiro automáticos con FEI. Actualización de API a v2, nuevos eventos de dominio, nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`07_EPIC_Gestion_Veterinaria_Integral/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`07_EPIC_Gestion_Veterinaria_Integral/03_Business_Rules_Catalog.md`)
- **Anexo C:** Estándares veterinarios y terminologías (`07_EPIC_Gestion_Veterinaria_Integral/04_Veterinary_Standards_and_Terminologies.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Especificación FHIR Veterinary (`http://hl7.org/fhir/`)
- **Anexo H:** Especificación W3C Verifiable Credentials (`https://www.w3.org/TR/vc-data-model-2.0/`)
- **Anexo I:** Base de datos de tiempos de retiro FEI (`https://inside.fei.org/fei/your-role/veterinarians/medication`)

---

<div align="center">
<i>生命 — "Vida" — El guardián clínico del equino en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>