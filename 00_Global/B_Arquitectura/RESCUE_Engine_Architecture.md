# RESCUE Engine Architecture — Motor de Operaciones de Rescate

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** RESCUE — Rescate  
> **EPIC:** 03_EPIC_Rescate_e_Ingreso_Emergencia  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, rescatistas, veterinarios de emergencia, auditores técnicos y criptográficos  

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

### 1.1. ¿Qué es el Motor RESCUE?

**RESCUE** es el motor de **Operaciones de Rescate e Ingreso de Emergencia** de HAYATE. Es el **corazón operativo del proyecto** que gestiona todo el ciclo de rescate de equinos en situación de vulnerabilidad, desde la recepción del reporte hasta el cierre formal del caso, incorporando tecnologías de vanguardia como **Edge AI para detección de lesiones en campo**, **Computer Vision**, **offline-first con CRDTs**, **criptografía post-cuántica para cadena de custodia**, **Zero-Knowledge Proofs para anonimato de denunciantes** y **IoT para geolocalización y monitoreo**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Recepción de Reportes** | Validación y triaje inicial de reportes de hallazgo/SOS | 🔴 Crítica | ZKP para anonimato |
| **Activación de Operativos** | Asignación de equipo, recursos, vehículo, ETA | 🔴 Crítica | Real-time dispatch |
| **Rescate en Campo Offline-First** | Operación sin conectividad con Edge AI y CRDTs | 🔴 Crítica | Edge AI, CRDTs, GPS |
| **Seguridad del Rescatista** | Protocolo EPP, evaluación de riesgos, consentimiento | 🔴 Crítica | IoT wearables |
| **Decomiso Judicial** | Flujo separado con actas oficiales, peritos, plazos legales | 🔴 Crítica | PQC, Legal Hold |
| **Triage Veterinario de Emergencia** | Escala de 4 niveles (Rojo/Amarillo/Verde/Negro) | 🔴 Crítica | HGS, Computer Vision |
| **Ingreso y Estabilización** | Alta formal, primeros auxilios, aislamiento físico | 🔴 Crítica | IoT monitoring |
| **Código Único de Caso** | Expediente con ID propio independiente del ID del equino | 🔴 Crítica | Event Sourcing |
| **Vinculación de Actores** | Trazabilidad de rescatistas, testigos, denunciantes | 🔴 Crítica | ZKP, ReBAC |
| **Evidencia con Cadena de Custodia** | Fotos/videos con hash SHA-512, timestamp RFC 3161, metadata EXIF | 🔴 Crítica | PQC, WORM |
| **Actas y Testimonios** | Carga de actas policiales, testimonios firmados | 🔴 Crítica | Smart Contracts, PQC |
| **Notificaciones a Autoridades** | SENASA, policía, fiscalía, municipio | 🔴 Crítica | Automated reporting |
| **Transparencia Pública** | Publicación controlada protegiendo identidad y ubicación | 🔴 Crítica | Publication Firewall, ZKP |
| **Cuarentena y Aislamiento** | Período obligatorio 14-21 días, controles diarios | 🔴 Crítica | IoT sensors |
| **Evaluación Veterinaria Completa** | Examen físico, dental, locomotor, conductual, analíticas | 🔴 Crítica | FHIR, IA asistida |
| **Trazabilidad de Costos** | Registro de gastos para rendición a donantes | 🟡 Alta | ERP integration |
| **Rescates Masivos** | Coordinación logística de múltiples animales | 🔴 Crítica | Multi-agent coordination |
| **Cierre Formal de Caso** | Acta final con resultado, destino, lecciones aprendidas | 🔴 Crítica | PQC, WORM |

### 1.3. Principios de Diseño

1. **Offline-First Nativo**: Los rescatistas operan en campo sin conectividad; el sistema sincroniza al reconectar con CRDTs
2. **Edge AI en Campo**: Detección automática de lesiones, desnutrición y enfermedades mediante Computer Vision en el dispositivo móvil
3. **Cadena de Custodia Inmutable**: Toda evidencia se sella con hash SHA-512 encadenado y firma híbrida PQC (Ed25519 + ML-DSA)
4. **Anonimato del Denunciante**: Zero-Knowledge Proofs (zk-STARKs) protegen la identidad del denunciante
5. **Seguridad del Rescatista**: Protocolo EPP obligatorio, evaluación de riesgos del terreno, seguro del voluntario
6. **Triage Objetivo**: Escala de 4 niveles (Rojo/Amarillo/Verde/Negro) con Computer Vision asistido
7. **Validez Legal 20+ años**: Documentos de rescate firmados con criptografía post-cuántica
8. **Real-Time para Emergencias**: Latencia <100ms para alertas de seguridad y coordinación de operativos
9. **Publication Firewall**: Sanitización automática de datos sensibles (ubicación, identidad) antes de publicar

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor RESCUE

**RESCUE es dueño de:**
- Recepción y validación de reportes de hallazgo/SOS
- Activación y coordinación de operativos de rescate
- Operación en campo offline-first con Edge AI
- Seguridad del rescatista (EPP, evaluación de riesgos)
- Decomiso judicial (flujo separado)
- Triage veterinario de emergencia (escala 4 niveles)
- Ingreso y estabilización inicial (D+0)
- Código único de caso y expediente
- Vinculación de actores intervinientes
- Evidencia con cadena de custodia criptográfica
- Actas, testimonios y denuncias formales
- Notificaciones obligatorias a autoridades
- Transparencia pública con Publication Firewall
- Cuarentena y aislamiento sanitario (operativo)
- Evaluación veterinaria completa post-estabilización
- Trazabilidad de costos del rescate
- Rescates masivos y operaciones complejas
- Cierre formal de caso con acta final

**RESCUE NO es dueño de:**
- Identidad del equino (→ UMA)
- Historial clínico longitudinal (→ VITA, asume desde D+1)
- Plan de rehabilitación (→ KAIFUKU)
- Plan de transición y retiro (→ SHŪTEN)
- Proceso de adopción (→ MATCH)
- Fallecimiento y necropsia (→ MEMORIA)
- Ubicación física y cuarentena operativa (→ TENPO)
- Identidad de actores humanos (→ HITO)
- Expediente judicial (→ HOUSHI)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Triage de emergencia vs. evaluación clínica completa** | VITA (VIT-02) | **RESCUE ejecuta** triage inicial de emergencia (D+0, escala 4 niveles); **VITA asume** evaluación clínica completa desde D+1 con formato SOAP/FHIR. |
| **Evidencia de rescate vs. expediente judicial** | HOUSHI (HOU-07) | **RESCUE recolecta y preserva** evidencia con cadena de custodia PQC; **HOUSHI la consolida** en expediente judicial formal. |
| **Fallecimiento durante rescate (primeras 24h)** | MEMORIA (MEM-03) | **RESCUE estabiliza o declara** deceso en campo; **MEMORIA ejecuta** protocolo formal de fallecimiento con necropsia si aplica. |
| **Cuarentena operativa vs. protocolo sanitario** | TENPO (TEN-05), VITA (VITA-18) | **RESCUE/TENPO ejecutan** aislamiento físico; **VITA define** protocolo sanitario (duración, tests, criterios de alta). |
| **Evaluación veterinaria post-rescate vs. historia clínica** | VITA (VIT-01) | **RESCUE realiza** evaluación inicial completa; **VITA integra** resultados en historia clínica longitudinal. |
| **Costos de rescate vs. contabilidad general** | TENPO (TENPO-16), OMOTE (OMOTE-12) | **RESCUE registra** costos específicos del operativo; **TENPO/OMOTE consolidan** en contabilidad general y reportes a donantes. |
| **Decomiso judicial vs. medidas cautelares** | HOUSHI (HOU-04) | **HOUSHI emite** orden judicial de decomiso; **RESCUE ejecuta** operativo físico con cadena de custodia. |
| **Transparencia pública vs. privacidad del denunciante** | OMOTE (OMOTE-01) | **RESCUE genera** contenido con Publication Firewall; **OMOTE publica** en portal público sanitizando datos sensibles. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml RESCUE_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor RESCUE — HAYATE (疾風) v2.0

package "Motor RESCUE (Límites del Motor)" {
    rectangle "Recepción de Reportes\n(ZKP anonimato)" as Reportes
    rectangle "Activación de Operativos\n(Real-time dispatch)" as Activacion
    rectangle "Rescate en Campo\n(Offline-first + Edge AI)" as Campo
    rectangle "Seguridad del Rescatista\n(EPP + IoT wearables)" as Seguridad
    rectangle "Decomiso Judicial\n(Actas oficiales PQC)" as Decomiso
    rectangle "Triage de Emergencia\n(Escala 4 niveles + CV)" as Triage
    rectangle "Ingreso y Estabilización\n(D+0 primeros auxilios)" as Ingreso
    rectangle "Código Único de Caso\n(Expediente independiente)" as Expediente
    rectangle "Evidencia con Cadena de Custodia\n(SHA-512 + ML-DSA)" as Evidencia
    rectangle "Notificaciones a Autoridades\n(Automated reporting)" as Notificaciones
    rectangle "Transparencia Pública\n(Publication Firewall)" as Transparencia
    rectangle "Cuarentena Operativa\n(14-21 días)" as Cuarentena
    rectangle "Evaluación Veterinaria\n(Examen completo D+1)" as Evaluacion
    rectangle "Trazabilidad de Costos\n(Rendición a donantes)" as Costos
    rectangle "Rescates Masivos\n(Multi-agent coordination)" as Masivos
    rectangle "Cierre Formal de Caso\n(Acta final PQC)" as Cierre
}

package "Motores Externos (Fuera de RESCUE)" {
    rectangle "UMA\n(Identidad + DID)" as UMA
    rectangle "VITA\n(Historia Clínica + FHIR)" as VITA
    rectangle "KAIFUKU\n(Rehabilitación)" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro)" as SHUTEN
    rectangle "MATCH\n(Adopción)" as MATCH
    rectangle "MEMORIA\n(Fallecimiento)" as MEMORIA
    rectangle "TENPO\n(Instalaciones + IoT)" as TENPO
    rectangle "HITO\n(Actores + Consentimiento)" as HITO
    rectangle "HOUSHI\n(Legal + Expedientes)" as HOUSHI
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "KIZUSHI\n(Auditoría PQC)" as KIZUSHI
    rectangle "AI Platform\n(Computer Vision, Edge AI)" as AI
}

' Relaciones de dependencia
UMA --> RESCUE : "Crea identidad provisional\n(NN) post-rescate"
RESCUE --> VITA : "Entrega equino post-triage\n(D+1 asume VITA)"
RESCUE --> KAIFUKU : "Equino estabilizado\npara rehabilitación"
SHUTEN --> RESCUE : "Consulta historial\nde rescate"
MATCH --> RESCUE : "Consulta origen\ndel equino"
MEMORIA --> RESCUE : "Fallecimiento en campo\n(primeras 24h)"
TENPO --> RESCUE : "Proporciona instalaciones\nde cuarentena"
HITO --> RESCUE : "Gestiona identidad\nde rescatistas"
HOUSHI --> RESCUE : "Emite orden de decomiso\njudicial"
RESCUE --> HOUSHI : "Entrega evidencia\ncon cadena de custodia"
OMOTE --> RESCUE : "Publica historias\ncon Publication Firewall"
KIZUSHI --> RESCUE : "Sella eventos\ncon firma PQC"
AI --> RESCUE : "Edge AI para detección\nde lesiones en campo"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml RESCUE_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor RESCUE (Operaciones de Rescate) v2.0

entity "ReporteHallazgo" as Reporte {
    * id: UUID
    --
    fecha_reporte: datetime
    ubicacion: GeoJSON
    descripcion: text
    denunciante_did: string (ZKP anonimato)
    canal: enum(Telefono, Web, App, Presencial)
    validado: boolean
    nivel_urgencia: enum(Critico, Alto, Medio, Bajo)
    tenant_id: UUID
}

entity "OperativoRescate" as Operativo {
    * id: UUID
    --
    reporte_id: UUID
    codigo_caso: string (ej: RES-2026-00142)
    fecha_activacion: datetime
    lider_id: UUID
    equipo: JSONB (rescatistas asignados)
    vehiculo: string
    eta: datetime
    estado: enum(Activado, EnCamino, EnCampo, Completado, Cancelado)
    evaluacion_riesgos: JSONB
    epp_requerido: JSONB
    tenant_id: UUID
}

entity "RescateCampo" as Campo {
    * id: UUID
    --
    operativo_id: UUID
    fecha_rescate: datetime
    ubicacion_gps: GeoJSON
    condiciones_terreno: text
    rescatista_lider: UUID
    edge_ai_detecciones: JSONB (lesiones, desnutrición)
    fotos_hash: string[] (SHA-512)
    videos_hash: string[] (SHA-512)
    sincronizado: boolean
    crdt_state: JSONB
    tenant_id: UUID
}

entity "TriageEmergencia" as Triage {
    * id: UUID
    --
    campo_id: UUID
    equino_id: UUID
    nivel: enum(Rojo, Amarillo, Verde, Negro)
    constantes_vitales: JSONB
    score_dolor_hgs: integer (0-12)
    computer_vision_analysis: JSONB
    veterinario_id: UUID
    fecha: datetime
    firma_pqc: JSONB (Ed25519 + ML-DSA)
}

entity "Evidencia" as Evidencia {
    * id: UUID
    --
    caso_id: UUID
    tipo: enum(Foto, Video, Audio, Documento, Testimonio)
    url: string
    hash_sha512: string
    timestamp_rfc3161: string
    metadata_exif: JSONB
    cadena_custodia: JSONB (hash encadenado)
    firma_pqc: JSONB (Ed25519 + ML-DSA)
    recolectado_por: UUID
    fecha_recoleccion: datetime
}

entity "ActaFormal" as Acta {
    * id: UUID
    --
    caso_id: UUID
    tipo: enum(Policial, Judicial, Testimonio, Decomiso)
    contenido: text
    firmantes: JSONB (con firmas PQC)
    fecha: datetime
    vc_id: UUID (Verifiable Credential)
}

entity "NotificacionAutoridad" as Notificacion {
    * id: UUID
    --
    caso_id: UUID
    autoridad: enum(SENASA, Policia, Fiscalia, Municipio)
    tipo_notificacion: string
    fecha_envio: datetime
    respuesta: JSONB
    tracking_id: string
}

entity "Cuarentena" as Cuarentena {
    * id: UUID
    --
    caso_id: UUID
    equino_id: UUID
    fecha_inicio: datetime
    fecha_fin_estimada: datetime
    ubicacion: string (box/paddock)
    controles_diarios: JSONB
    protocolo_sanitario: string
    criteria_alta: JSONB
}

entity "EvaluacionVeterinaria" as Evaluacion {
    * id: UUID
    --
    caso_id: UUID
    equino_id: UUID
    fecha: datetime
    examen_fisico: JSONB (FHIR)
    examen_dental: JSONB
    examen_locomotor: JSONB
    examen_conductual: JSONB
    analiticas: JSONB (LOINC)
    diagnostico_inicial: string (SNOMED-CT)
    plan_tratamiento: JSONB
    veterinario_id: UUID
    firma_pqc: JSONB
}

entity "CostoRescate" as Costo {
    * id: UUID
    --
    caso_id: UUID
    concepto: string
    monto: decimal
    moneda: string
    fecha: datetime
    proveedor: string
    comprobante_url: string
    tenant_id: UUID
}

entity "CierreCaso" as Cierre {
    * id: UUID
    --
    caso_id: UUID
    resultado: enum(Exitoso, Parcial, Fallido, EquinoFallecido)
    destino_equino: string (KAIFUKU, MEMORIA, TENPO)
    lecciones_aprendidas: text
    fecha_cierre: datetime
    firma_pqc: JSONB
    acta_final_vc: UUID
}

' Relaciones
Reporte ||--o| Operativo : "genera"
Operativo ||--o| Campo : "ejecuta"
Campo ||--o| Triage : "realiza"
Operativo ||--o{ Evidencia : "recolecta"
Operativo ||--o{ Acta : "genera"
Operativo ||--o{ Notificacion : "envía"
Campo ||--o| Cuarentena : "inicia"
Cuarentena ||--o| Evaluacion : "completa"
Operativo ||--o{ Costo : "registra"
Operativo ||--o| Cierre : "finaliza"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **GeoJSON** | type (Point/Polygon), coordinates (lat, lng), accuracy (meters) | Coordenadas válidas, precisión < 10m para evidencia |
| **HashSHA512** | algoritmo (SHA-512), valor (string[128]) | Longitud 128 caracteres hexadecimales |
| **TimestampRFC3161** | timestamp (datetime), tsa_url (string), signature (string) | Timestamp certificado por TSA confiable |
| **MetadataEXIF** | camera (string), gps (GeoJSON), datetime (datetime), software (string) | GPS válido, datetime no futuro |
| **FirmaHibridaPQC** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161) | Ambas firmas válidas, timestamp certificado |
| **NivelTriage** | nivel (Rojo/Amarillo/Verde/Negro), criterios (JSONB) | Nivel válido según protocolo |
| **EPPRequerido** | casco (boolean), guantes (boolean), botas (boolean), chaleco (boolean) | Todos obligatorios para campo |
| **EvaluacionRiesgos** | terreno (enum), clima (enum), animales_presentes (integer), nivel_riesgo (enum) | Nivel de riesgo calculado automáticamente |
| **CRDTState** | vector_clock (JSONB), operations (array), last_sync (datetime) | Vector clock consistente |

### 3.3. Agregados

**Aggregate Root: OperativoRescate**
- Controla acceso a todas las entidades relacionadas con el operativo
- Valida invariantes de negocio (ej: no cerrar caso sin evidencia sellada)
- Emite eventos de dominio firmados con PQC
- Garantiza consistencia transaccional
- Coordina sincronización offline-first con CRDTs

**Invariantes del Aggregate:**
1. Todo operativo debe tener un reporte de hallazgo validado
2. La evidencia debe tener cadena de custodia completa con hash encadenado
3. El triage debe realizarse dentro de los primeros 30 minutos post-rescate
4. Las notificaciones a autoridades deben enviarse dentro de las 24h
5. El cierre de caso requiere acta final firmada con PQC
6. Los datos del denunciante deben protegerse con ZKP
7. La seguridad del rescatista es prioritaria (EPP obligatorio)

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: RESCUE Engine API
  description: Motor de Operaciones de Rescate con Edge AI, Offline-First y PQC
  version: 2.0.0

paths:
  /api/v2/reportes:
    post:
      summary: Recibir reporte de hallazgo/SOS (con anonimato ZKP)
      operationId: recibirReporte
      tags: [Reportes]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ReporteDTO'
      responses:
        '201':
          description: Reporte recibido y validado
        '400':
          description: Datos insuficientes

  /api/v2/operativos:
    post:
      summary: Activar operativo de rescate con asignación de equipo
      operationId: activarOperativo
      tags: [Operativos]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ActivarOperativoDTO'
      responses:
        '201':
          description: Operativo activado

  /api/v2/operativos/{id}/campo:
    post:
      summary: Registrar datos de rescate en campo (offline-first)
      operationId: registrarCampo
      tags: [Campo]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CampoDTO'
      responses:
        '201':
          description: Datos registrados (sincronizará cuando haya conexión)

  /api/v2/operativos/{id}/triage:
    post:
      summary: Ejecutar triage veterinario de emergencia (escala 4 niveles)
      operationId: ejecutarTriage
      tags: [Triage]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/TriageDTO'
      responses:
        '201':
          description: Triage completado con firma PQC

  /api/v2/operativos/{id}/evidencia:
    post:
      summary: Cargar evidencia con cadena de custodia criptográfica
      operationId: cargarEvidencia
      tags: [Evidencia]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EvidenciaDTO'
      responses:
        '201':
          description: Evidencia cargada y sellada con PQC

  /api/v2/operativos/{id}/cierre:
    post:
      summary: Cerrar formalmente caso de rescate con acta final
      operationId: cerrarCaso
      tags: [Cierre]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CierreDTO'
      responses:
        '200':
          description: Caso cerrado con acta final firmada PQC

components:
  schemas:
    ReporteDTO:
      type: object
      required: [ubicacion, descripcion, canal]
      properties:
        ubicacion:
          type: object
          properties:
            lat:
              type: number
            lng:
              type: number
        descripcion:
          type: string
          maxLength: 2000
        canal:
          type: string
          enum: [Telefono, Web, App, Presencial]
        denunciante_zkp:
          type: string
          description: "Zero-Knowledge Proof de identidad (opcional para anonimato)"
        fotos:
          type: array
          items:
            type: string
            format: uri

    ActivarOperativoDTO:
      type: object
      required: [reporte_id, lider_id, equipo, vehiculo]
      properties:
        reporte_id:
          type: string
          format: uuid
        lider_id:
          type: string
          format: uuid
        equipo:
          type: array
          items:
            type: string
            format: uuid
        vehiculo:
          type: string
        epp_requerido:
          type: object
          properties:
            casco:
              type: boolean
            guantes:
              type: boolean
            botas:
              type: boolean
            chaleco:
              type: boolean

    CampoDTO:
      type: object
      required: [operativo_id, ubicacion_gps, rescatista_lider]
      properties:
        operativo_id:
          type: string
          format: uuid
        ubicacion_gps:
          type: object
        condiciones_terreno:
          type: string
        rescatista_lider:
          type: string
          format: uuid
        edge_ai_detecciones:
          type: object
          description: "Detecciones de Computer Vision (lesiones, desnutrición)"
        fotos:
          type: array
          items:
            type: object
            properties:
              url:
                type: string
              hash_sha512:
                type: string
        crdt_state:
          type: object
          description: "Estado CRDT para sincronización offline"

    TriageDTO:
      type: object
      required: [campo_id, equino_id, nivel, constantes_vitales, veterinario_id]
      properties:
        campo_id:
          type: string
          format: uuid
        equino_id:
          type: string
          format: uuid
        nivel:
          type: string
          enum: [Rojo, Amarillo, Verde, Negro]
        constantes_vitales:
          type: object
        score_dolor_hgs:
          type: integer
          minimum: 0
          maximum: 12
        computer_vision_analysis:
          type: object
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

    EvidenciaDTO:
      type: object
      required: [caso_id, tipo, url, hash_sha512, timestamp_rfc3161, recolectado_por]
      properties:
        caso_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Foto, Video, Audio, Documento, Testimonio]
        url:
          type: string
        hash_sha512:
          type: string
        timestamp_rfc3161:
          type: string
        metadata_exif:
          type: object
        cadena_custodia:
          type: object
          description: "Hash del evento anterior para encadenamiento"
        firma_pqc:
          type: object
        recolectado_por:
          type: string
          format: uuid

    CierreDTO:
      type: object
      required: [caso_id, resultado, destino_equino, lecciones_aprendidas]
      properties:
        caso_id:
          type: string
          format: uuid
        resultado:
          type: string
          enum: [Exitoso, Parcial, Fallido, EquinoFallecido]
        destino_equino:
          type: string
          description: "KAIFUKU, MEMORIA, TENPO"
        lecciones_aprendidas:
          type: string
        firma_pqc:
          type: object
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **ReporteRecibido** | `{reporte_id, ubicacion, nivel_urgencia, denunciante_zkp}` | Recepción de reporte | KIZUSHI, NOTIFY (alerta a coordinador) | SHA-512 + ML-DSA |
| **OperativoActivado** | `{operativo_id, codigo_caso, lider_id, equipo[], vehiculo}` | Activación de operativo | KIZUSHI, NOTIFY (equipo), TENPO (preparar instalaciones) | SHA-512 + ML-DSA |
| **RescateEnCampo** | `{campo_id, operativo_id, ubicacion_gps, edge_ai_detecciones}` | Inicio de operación en campo | KIZUSHI, AI Platform (actualiza detecciones) | SHA-512 + ML-DSA |
| **TriageCompletado** | `{triage_id, equino_id, nivel, score_dolor_hgs, cv_analysis}` | Triage veterinario finalizado | KIZUSHI, VITA (prepara recepción D+1), NOTIFY | SHA-512 + ML-DSA |
| **EvidenciaCargada** | `{evidencia_id, tipo, hash_sha512, cadena_custodia, firma_pqc}` | Evidencia sellada criptográficamente | KIZUSHI (WORM), HOUSHI (expediente judicial) | SHA-512 + ML-DSA |
| **NotificacionEnviada** | `{notificacion_id, autoridad, tipo, tracking_id}` | Notificación a autoridad enviada | KIZUSHI, NOTIFY (confirmación) | SHA-512 + ML-DSA |
| **CuarentenaIniciada** | `{cuarentena_id, equino_id, fecha_inicio, protocolo_sanitario}` | Inicio de cuarentena | KIZUSHI, TENPO (asigna ubicación), VITA (monitoreo) | SHA-512 + ML-DSA |
| **EvaluacionCompletada** | `{evaluacion_id, equino_id, diagnostico_inicial, plan_tratamiento}` | Evaluación veterinaria completa | KIZUSHI, VITA (integra en HC), KAIFUKU (prepara rehabilitación) | SHA-512 + ML-DSA |
| **CostoRegistrado** | `{costo_id, concepto, monto, moneda, proveedor}` | Registro de gasto | KIZUSHI, OMOTE (rendición a donantes), TENPO (contabilidad) | SHA-512 + ML-DSA |
| **CasoCerrado** | `{cierre_id, caso_id, resultado, destino_equino, lecciones_aprendidas}` | Cierre formal de caso | KIZUSHI (archivo inmutable), NOTIFY (equipo), OMOTE (transparencia) | SHA-512 + ML-DSA |
| **DecomisoJudicialEjecutado** | `{operativo_id, orden_judicial_id, acta_decomiso_vc}` | Decomiso con orden judicial | KIZUSHI, HOUSHI (expediente), NOTIFY | SHA-512 + ML-DSA |
| **RescateMasivoCoordinado** | `{operativo_id, equinos_rescatados[], equipo_multi_agente}` | Coordinación de rescate masivo | KIZUSHI, TENPO (prepara múltiples instalaciones), NOTIFY | SHA-512 + ML-DSA |
| **AlertaSeguridadRescatista** | `{operativo_id, rescatista_id, tipo_alerta, ubicacion}` | Alerta de seguridad en campo | NOTIFY (emergencia), HITO (seguro del voluntario) | SHA-512 + ML-DSA |
| **SincronizacionOfflineCompletada** | `{campo_id, crdt_state, operaciones_sincronizadas}` | Sincronización post-offline | KIZUSHI, AI Platform (actualiza modelos Edge AI) | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml RESCUE_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor RESCUE v2.0

actor Denunciante
actor Rescatista
participant "RESCUE Service" as RESCUE
participant "ZKP Module" as ZKP
participant "Edge AI\n(Computer Vision)" as EdgeAI
participant "Crypto Module\n(Agile + PQC)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY
participant "VITA Service" as VITA
participant "HOUSHI Service" as HOUSHI

Denunciante -> RESCUE : 1. POST /reportes\n(ReporteDTO + ZKP anonimato)
RESCUE -> ZKP : 2. Valida ZKP\n(sin revelar identidad)
ZKP --> RESCUE : 3. Identidad verificada\n(anónima)
RESCUE -> RESCUE : 4. Valida reporte\n(nivel urgencia)
RESCUE -> MQ : 5. Publica evento\n(ReporteRecibido)
MQ -> NOTIFY : 6. Alerta a coordinador\n"Nuevo reporte urgente"
RESCUE --> Denunciante : 7. Response 201\n(Reporte recibido)

Rescatista -> RESCUE : 8. POST /operativos/{id}/campo\n(CampoDTO offline)
RESCUE -> EdgeAI : 9. Analiza fotos\n(Computer Vision local)
EdgeAI --> RESCUE : 10. Detecciones\n(lesiones, desnutrición)
RESCUE -> Crypto : 11. Firma evidencias\n(Ed25519 + ML-DSA)
Crypto --> RESCUE : 12. Firmas híbridas PQC
RESCUE -> RESCUE : 13. Almacena en CRDT\n(offline-first)
note right of RESCUE
  Cuando haya conexión:
  sincroniza con KIZUSHI
end note

Rescatista -> RESCUE : 14. POST /operativos/{id}/triage\n(TriageDTO)
RESCUE -> Crypto : 15. Firma triage\n(PQC)
Crypto --> RESCUE : 16. Firma válida
RESCUE -> KIZUSHI : 17. Persiste evento\n(TriageCompletado)
KIZUSHI -> KIZUSHI : 18. Sella con hash\n(SHA-512 encadenado)
RESCUE -> MQ : 19. Publica evento
MQ -> VITA : 20. Prepara recepción\n(D+1 asume VITA)
MQ -> NOTIFY : 21. Notifica equipo\n"Triage completado"
RESCUE --> Rescatista : 22. Response 201\n(Triage registrado)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Operativo de Rescate

```plantuml
@startuml RESCUE_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Operativo de Rescate (RESCUE) v2.0

[*] --> ReporteRecibido : "Denunciante envía reporte\n(con ZKP anonimato)"

ReporteRecibido --> Validando : "Coordinador valida\n(nivel urgencia)"
Validando --> Rechazado : "Datos insuficientes\no falso positivo"
Validando --> OperativoActivado : "Equipo asignado\n(vehículo, EPP, ETA)"

OperativoActivado --> EnCamino : "Equipo en tránsito\n(GPS tracking)"
EnCamino --> EnCampo : "Llegada al lugar\n(EPP verificado)"
EnCampo --> RescateMasivo : "Múltiples equinos\n(coordinación especial)"
EnCampo --> DecomisoJudicial : "Orden judicial presente\n(actas oficiales)"

RescateMasivo --> EnCampo : "Coordinación completada"
DecomisoJudicial --> EnCampo : "Actas firmadas PQC"

EnCampo --> TriageCompletado : "Triage 4 niveles\n(Edge AI + HGS)"
TriageCompletado --> IngresoEstabilizacion : "Equino estable\n(transporte a sede)"
TriageCompletado --> FallecidoCampo : "Equino fallece\n(primeras 24h)"

IngresoEstabilizacion --> CuarentenaIniciada : "Aislamiento 14-21 días\n(protocolo sanitario)"
CuarentenaIniciada --> EvaluacionCompletada : "Examen veterinario\ncompleto D+1"

EvaluacionCompletada --> DerivadoRehabilitacion : "Apto para rehab\n(KAIFUKU)"
EvaluacionCompletada --> DerivadoFallecimiento : "Pronóstico reservado\n(MEMORIA)"

FallecidoCampo --> DerivadoFallecimiento : "Protocolo necropsia\n(MEMORIA)"

DerivadoRehabilitacion --> CasoCerrado : "Acta final firmada\n(PQC + lecciones)"
DerivadoFallecimiento --> CasoCerrado : "Acta final firmada\n(PQC + necropsia)"
Rechazado --> [*] : "Reporte archivado"
CasoCerrado --> [*] : "Expediente sellado\n(KIZUSHI WORM)"

note right of OperativoActivado
  Código único asignado
  (ej: RES-2026-00142)
  Equipo notificado
  EPP obligatorio
end note

note right of EnCampo
  Edge AI detecta lesiones
  Computer Vision analiza
  Fotos con hash SHA-512
  GPS tracking activo
end note

note right of TriageCompletado
  Escala 4 niveles:
  Rojo (crítico inmediato)
  Amarillo (urgente)
  Verde (estable)
  Negro (fallecido/eutanasia)
end note

note right of CasoCerrado
  Acta final con firma PQC
  Lecciones aprendidas
  Expediente en WORM
  Validez legal 20+ años
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **ReporteRecibido** | Validando | CoordinadorAsignado | Reporte con datos mínimos válidos | Ed25519 + ML-DSA |
| **Validando** | OperativoActivado | ReporteValidado | Nivel urgencia ≥ Medio, equipo disponible | Ed25519 + ML-DSA |
| **Validando** | Rechazado | ReporteRechazado | Datos insuficientes o falso positivo | Ed25519 + ML-DSA |
| **OperativoActivado** | EnCamino | EquipoEnTransito | GPS activo, ETA calculado | Ed25519 + ML-DSA |
| **EnCamino** | EnCampo | LlegadaAlLugar | GPS en ubicación, EPP verificado | Ed25519 + ML-DSA |
| **EnCampo** | TriageCompletado | TriageEjecutado | Veterinario presente, escala 4 niveles aplicada | Ed25519 + ML-DSA |
| **TriageCompletado** | IngresoEstabilizacion | EquinoEstable | Constantes vitales estables, transporte disponible | Ed25519 + ML-DSA |
| **TriageCompletado** | FallecidoCampo | EquinoFallece | Certificado defunción en campo | Ed25519 + ML-DSA |
| **IngresoEstabilizacion** | CuarentenaIniciada | AislamientoIniciado | Instalación disponible, protocolo sanitario definido | Ed25519 + ML-DSA |
| **CuarentenaIniciada** | EvaluacionCompletada | ExamenCompleto | D+1, veterinario realiza examen completo | Ed25519 + ML-DSA |
| **EvaluacionCompletada** | DerivadoRehabilitacion | AptoRehabilitacion | Diagnóstico favorable, plan de rehab definido | Ed25519 + ML-DSA |
| **EvaluacionCompletada** | DerivadoFallecimiento | PronosticoReservado | QoL < 4, eutanasia recomendada | Ed25519 + ML-DSA |
| **DerivadoRehabilitacion** | CasoCerrado | ActaFinalFirmada | KAIFUKU acepta equino, lecciones documentadas | Ed25519 + ML-DSA |
| **DerivadoFallecimiento** | CasoCerrado | ActaFinalFirmada | MEMORIA acepta caso, necropsia programada | Ed25519 + ML-DSA |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición EnCampo → TriageCompletado con Edge AI
interface TransicionTriageContext {
  veterinario: {
    id: UUID;
    matricula: string;
    presente: boolean;
  };
  edgeAiDetecciones: {
    lesiones: Array<{
      tipo: string;
      severidad: number; // 0-10
      confianza: number; // 0-1
    }>;
    desnutricion: {
      score: number; // 0-9 (BCS)
      confianza: number;
    };
  };
  triage: {
    nivel: 'Rojo' | 'Amarillo' | 'Verde' | 'Negro';
    constantes_vitales: {
      frecuencia_cardiaca: number;
      frecuencia_respiratoria: number;
      temperatura: number;
      hidratacion: string;
    };
    score_dolor_hgs: number; // 0-12
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
  };
}

function puedeCompletarTriage(equino: Equino, contexto: TransicionTriageContext): boolean {
  // Guarda 1: Veterinario debe estar presente y matriculado
  if (!contexto.veterinario.presente || !contexto.veterinario.matricula) {
    return false;
  }
  
  // Guarda 2: Triage debe tener nivel válido (Rojo/Amarillo/Verde/Negro)
  const nivelesValidos = ['Rojo', 'Amarillo', 'Verde', 'Negro'];
  if (!nivelesValidos.includes(contexto.triage.nivel)) {
    return false;
  }
  
  // Guarda 3: HGS debe estar en rango 0-12
  if (contexto.triage.score_dolor_hgs < 0 || contexto.triage.score_dolor_hgs > 12) {
    return false;
  }
  
  // Guarda 4: Constantes vitales deben estar completas
  const { frecuencia_cardiaca, frecuencia_respiratoria, temperatura } = contexto.triage.constantes_vitales;
  if (!frecuencia_cardiaca || !frecuencia_respiratoria || !temperatura) {
    return false;
  }
  
  // Guarda 5: Edge AI debe haber analizado las fotos (confianza > 0.7)
  if (contexto.edgeAiDetecciones.lesiones.length > 0) {
    const promedioConfianza = contexto.edgeAiDetecciones.lesiones.reduce(
      (sum, l) => sum + l.confianza, 0
    ) / contexto.edgeAiDetecciones.lesiones.length;
    
    if (promedioConfianza < 0.7) {
      return false; // Requiere validación manual
    }
  }
  
  // Guarda 6: Debe existir firma PQC válida (hybrid)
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
@startuml RESCUE_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración RESCUE ↔ SHUGO IAM v2.0

package "HAYATE - RESCUE Engine" {
    rectangle "RESCUE Service" as RESCUE
    rectangle "Operativo Aggregate" as Operativo
    rectangle "Edge AI Module\n(Computer Vision)" as EdgeAI
    rectangle "ZKP Module\n(Anonimato denunciante)" as ZKP
    rectangle "Crypto Module\n(Agile + PQC)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
RESCUE --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> RESCUE : "2. Token válido + claims"

' Flujo de autorización
RESCUE --> TORII : "3. Evalúa permiso\n(ej: 'rescate:ejecutar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: rescatista → operativo)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> RESCUE : "6. Decisión de acceso"

' Flujo de anonimato ZKP
RESCUE --> ZKP : "7. Genera ZKP\ndel denunciante"
ZKP --> ZKP : "8. Prueba identidad\nsin revelarla"
ZKP --> RESCUE : "9. ZKP válido\n(anonimato preservado)"

' Flujo de firma PQC
RESCUE --> Crypto : "10. Solicita firma\nhíbrida PQC"
Crypto --> Crypto : "11. Firma con\nEd25519 + ML-DSA"
Crypto --> RESCUE : "12. Firma híbrida"

' Registro de eventos de auditoría
RESCUE --> KIZUSHI : "13. Log de acción\n(rescatista + operativo\nevidencia + firma PQC)"

@enduml
```

### 6.2. Roles y Permisos en RESCUE

| Rol SHUGO | Permisos en RESCUE | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Coordinador_Rescate** | CRUD completo de operativos, asignación de equipo, cierre de casos | Tenant propio | OIDC + ReBAC |
| **Rescatista** | Ejecución de operativos en campo, carga de evidencia, triage | Tenant propio | OIDC + Edge AI + Offline |
| **Veterinario_Emergencia** | Triage de emergencia, evaluación veterinaria, certificados | Tenant propio | OIDC + FHIR + PQC |
| **Denunciante** | Envío de reportes con anonimato ZKP | Público | OIDC + ZKP |
| **Lider_Operativo** | Coordinación de equipo en campo, decisiones operativas | Operativo asignado | OIDC + ReBAC |
| **Auditor_Externo** | Lectura completa de expedientes y evidencia | Tenant asignado | OIDC + WORM |
| **SENASA** | Lectura de notificaciones y certificados | Todos los tenants (regulatorio) | OIDC + ABAC |
| **Poder_Judicial** | Lectura de evidencia con cadena de custodia | Casos asignados | OIDC + Legal Hold |
| **Staff_Apoyo** | Logística, transporte, preparación de instalaciones | Tenant propio | OIDC + ABAC |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Endpoint: `https://shugo.hayate.io/oauth2/authorize`
- Token format: JWT (RS256 + ML-DSA para future-proof)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.rescate:leer`, `hayate.rescate:ejecutar`, `hayate.evidencia:cargar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `rescatista:tipo:id → operativo:tipo:id` con relación `puede_ejecutar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_operativo != 'Cerrado' OR rol == 'Auditor'`

**Anonimato ZKP:**
- Protocolo: zk-STARKs (sin trusted setup)
- Uso: Denunciantes prueben identidad sin revelarla
- Implementación: StarkWare / Circom
- Auditabilidad: ZKP válido registrado en KIZUSHI

**Offline-First:**
- Sincronización: CRDTs (Conflict-free Replicated Data Types)
- Almacenamiento local: SQLCipher (cifrado AES-256)
- Resolución de conflictos: Last-Write-Wins con vector clocks
- Edge AI: Modelos TFLite en dispositivo para detección de lesiones

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **Offline Sync** | CRDTs + Delta Sync | Sincronización incremental al reconectar, sin conflictos |
| **Edge AI** | Model serving en dispositivo | TensorFlow Lite en móviles, modelos < 50MB |
| **Caché** | Multi-layer caching | Redis para sesiones y read models frecuentes |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |
| **Async Processing** | Message queues | RabbitMQ para eventos de dominio, procesamiento asíncrono |
| **File Storage** | Object storage | AWS S3 / MinIO para fotos, videos, evidencias |
| **Real-Time** | WebSockets + GPS | Monitoreo en tiempo real de operativos en campo |
| **Computer Vision** | Edge + Cloud hybrid | Detección en dispositivo, análisis profundo en cloud |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura operativo)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (escritura evidencia)** | < 200ms | Prometheus + Grafana |
| **Latencia p95 (firma PQC)** | < 50ms | Application metrics |
| **Latencia Edge AI (inferencia)** | < 500ms en dispositivo | Mobile metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **Tiempo de sincronización offline** | < 30s por 100 operaciones | Sync metrics |
| **Detección de lesiones (CV)** | < 2s por foto (cloud), < 500ms (edge) | AI metrics |
| **Generación de acta final VC** | < 5s (PDF firmado PQC) | Application metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Operativos activos** | 100 | 5,000 | Capacidad de coordinación |
| **Evidencias por operativo** | 500 | — | Almacenamiento en S3 |
| **Fotos por operativo** | 1,000 | — | Almacenamiento en S3 |
| **Videos por operativo** | 50 | — | Almacenamiento en S3 |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |
| **Sincronizaciones offline/hora** | 100 | 5,000 | Prevención de sobrecarga |
| **Detecciones Edge AI/minuto** | 60 | 3,000 | Límite de dispositivo móvil |
| **Notificaciones a autoridades/día** | 50 | 2,000 | Prevención de spam |

---

## 8. ADRs del Motor

### 8.1. ADR-RESCUE-001: Offline-First Nativo con CRDTs para Operaciones en Campo

- **Estado**: Aceptado
- **Contexto**: Los rescatistas operan en zonas rurales sin conectividad; no pueden depender de conexión constante
- **Decisión**: Implementar arquitectura offline-first con CRDTs (Conflict-free Replicated Data Types) para sincronización sin conflictos
- **Consecuencias**:
  - ✅ Operación continua sin conectividad
  - ✅ Sincronización automática al reconectar
  - ✅ Sin pérdida de datos en campo
  - ⚠️ Complejidad de implementación de CRDTs
  - ⚠️ Almacenamiento local limitado en dispositivos
  - ⚠️ Resolución de conflictos requiere lógica cuidadosa

### 8.2. ADR-RESCUE-002: Edge AI con Computer Vision para Detección de Lesiones

- **Estado**: Aceptado
- **Contexto**: Los rescatistas necesitan detectar lesiones, desnutrición y enfermedades en campo sin esperar análisis en cloud
- **Decisión**: Implementar modelos de Computer Vision en dispositivo móvil (TensorFlow Lite) para detección en tiempo real
- **Consecuencias**:
  - ✅ Detección inmediata en campo
  - ✅ Funciona sin conectividad
  - ✅ Asistencia objetiva para rescatistas no veterinarios
  - ⚠️ Modelos limitados por capacidad de dispositivo
  - ⚠️ Requiere actualización periódica de modelos
  - ⚠️ Falsos positivos/negativos requieren validación humana

### 8.3. ADR-RESCUE-003: Cadena de Custodia Criptográfica con PQC

- **Estado**: Aceptado
- **Contexto**: La evidencia de rescate debe ser admisible en juicio y mantener validez legal por 20+ años
- **Decisión**: Implementar cadena de custodia con hash SHA-512 encadenado y firma híbrida PQC (Ed25519 + ML-DSA) para cada evidencia
- **Consecuencias**:
  - ✅ Evidencia admisible en juicio
  - ✅ Validez legal 20+ años (resistente a computación cuántica)
  - ✅ Trazabilidad completa e inmutable
  - ⚠️ Firmas más grandes (~2.4KB Dilithium3)
  - ⚠️ Complejidad de gestión de claves
  - ⚠️ Requiere timestamping RFC 3161 certificado

### 8.4. ADR-RESCUE-004: Anonimato de Denunciantes con Zero-Knowledge Proofs

- **Estado**: Aceptado
- **Contexto**: Los denunciantes de maltrato animal enfrentan riesgo de represalias; necesitan anonimato garantizado
- **Decisión**: Implementar zk-STARKs para que denunciantes prueben identidad sin revelarla, con anonimato técnico (no solo declarativo)
- **Consecuencias**:
  - ✅ Protección real del denunciante
  - ✅ Cumplimiento de principios éticos
  - ✅ Mayor disposición a denunciar
  - ⚠️ Complejidad criptográfica alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 8.5. ADR-RESCUE-005: Triage de Emergencia con Escala de 4 Niveles y Computer Vision

- **Estado**: Aceptado
- **Contexto**: El triaje de emergencia debe ser objetivo y rápido; los rescatistas no siempre son veterinarios
- **Decisión**: Implementar escala de 4 niveles (Rojo/Amarillo/Verde/Negro) asistida por Computer Vision para detección de severidad
- **Consecuencias**:
  - ✅ Triage objetivo y estandarizado
  - ✅ Asistencia de IA para no expertos
  - ✅ Priorización correcta de recursos
  - ⚠️ Requiere validación veterinaria para niveles Rojo/Negro
  - ⚠️ Modelos de CV deben entrenarse con datos diversos
  - ⚠️ Falsos negativos pueden ser fatales

### 8.6. ADR-RESCUE-006: Publication Firewall para Transparencia con Privacidad

- **Estado**: Aceptado
- **Contexto**: El portal público debe mostrar historias de rescate sin exponer ubicación exacta ni identidad de denunciantes
- **Decisión**: Implementar Publication Firewall que sanitiza automáticamente datos sensibles antes de publicar
- **Consecuencias**:
  - ✅ Transparencia pública manteniendo privacidad
  - ✅ Protección de denunciantes y equinos
  - ✅ Cumplimiento GDPR/Ley 25.326
  - ⚠️ Complejidad de detección de datos sensibles
  - ⚠️ Requiere revisión manual para casos complejos
  - ⚠️ Balance delicado entre transparencia y privacidad

### 8.7. ADR-RESCUE-007: Protocolo de Cólico y Emergencias 24/7 con Cronómetro de Ventana Crítica

- **Estado**: Aceptado
- **Contexto**: Las emergencias veterinarias (cólico, trauma) tienen ventanas críticas de intervención; cada minuto cuenta
- **Decisión**: Implementar protocolo de emergencia con cronómetro de ventana crítica, alertas en tiempo real y escalado automático
- **Consecuencias**:
  - ✅ Respuesta rápida y coordinada
  - ✅ Reducción de mortalidad en emergencias
  - ✅ Trazabilidad completa del protocolo
  - ⚠️ Requiere monitoreo 24/7
  - ⚠️ Fatiga de alertas si no se calibra bien
  - ⚠️ Integración con sistemas de emergencia externos

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 03 README** | `03_EPIC_Rescate_e_Ingreso_Emergencia/00_README.md` | Índice del EPIC |
| **Domain Model** | `03_EPIC_Rescate_e_Ingreso_Emergencia/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Emergency Triage Protocol** | `03_EPIC_Rescate_e_Ingreso_Emergencia/02_RES_Emergency_Triage_Protocol.md` | Protocolo de triaje |
| **Business Rules** | `03_EPIC_Rescate_e_Ingreso_Emergencia/03_Business_Rules_Catalog.md` | Reglas BR-RES-XXX |
| **Chain of Custody Standards** | `03_EPIC_Rescate_e_Ingreso_Emergencia/04_Chain_of_Custody_Standards.md` | Estándares de evidencia |
| **Data Dictionary** | `03_EPIC_Rescate_e_Ingreso_Emergencia/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `03_EPIC_Rescate_e_Ingreso_Emergencia/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Offline-First Strategy** | `03_EPIC_Rescate_e_Ingreso_Emergencia/11_Offline_First_Strategy.md` | Estrategia offline |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor RESCUE

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **RES-01** | Recibir y Validar Reporte de Hallazgo/SOS | 🔴 Sí | ZKP anonimato |
| **RES-02** | Activar Operativo de Rescate con Asignación de Equipo | 🔴 Sí | Real-time dispatch |
| **RES-03** | Ejecutar Rescate en Campo con Soporte Offline-First | 🔴 Sí | Edge AI, CRDTs, GPS |
| **RES-04** | Gestionar Seguridad del Rescatista y EPP | 🔴 Sí | IoT wearables |
| **RES-05** | Gestionar Rescate con Decomiso Judicial | 🔴 Sí | PQC, Legal Hold |
| **RES-06** | Ejecutar Triage Veterinario de Emergencia (Escala de 4 Niveles) | 🔴 Sí | HGS, Computer Vision |
| **RES-07** | Ejecutar Ingreso de Emergencia y Estabilización Inicial | 🔴 Sí | IoT monitoring |
| **RES-08** | Asignar Código Único de Caso y Expediente | 🔴 Sí | Event Sourcing |
| **RES-09** | Vincular Actores Intervinientes (Rescatistas, Testigos, Denunciantes) | 🔴 Sí | ZKP, ReBAC |
| **RES-10** | Documentar Evidencia con Cadena de Custodia Certificada | 🔴 Sí | SHA-512, PQC, WORM |
| **RES-11** | Gestionar Actas, Testimonios y Denuncias Formales | 🔴 Sí | Smart Contracts, PQC |
| **RES-12** | Gestionar Notificaciones Obligatorias a Autoridades | 🔴 Sí | Automated reporting |
| **RES-13** | Gestionar Transparencia Pública y Comunicación del Rescate | 🔴 Sí | Publication Firewall |
| **RES-14** | Gestionar Cuarentena y Aislamiento Sanitario | 🔴 Sí | IoT sensors |
| **RES-15** | Ejecutar Evaluación Veterinaria y Conductual Completa | 🔴 Sí | FHIR, IA asistida |
| **RES-16** | Gestionar Trazabilidad de Costos del Rescate | 🟡 Fase 2 | ERP integration |
| **RES-17** | Gestionar Rescates Masivos y Operaciones Complejas | 🔴 Sí | Multi-agent coordination |
| **RES-18** | Cerrar Formalmente el Caso de Rescate con Acta Final | 🔴 Sí | PQC, WORM |

### 9.3. Motores Relacionados

| Motor | Relación con RESCUE | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **UMA** | Crea identidad provisional (NN) post-rescate | API REST (POST /equinos) | DIDs, CRDTs |
| **VITA** | Recibe equino post-triage (D+1 asume VITA) | Event (TriageCompletado) | FHIR, IoT |
| **KAIFUKU** | Recibe equino estabilizado para rehabilitación | Event (EvaluacionCompletada) | Digital Twin |
| **SHŪTEN** | Consulta historial de rescate | API REST (GET /equinos/{id}/rescate) | ML de envejecimiento |
| **MATCH** | Consulta origen del equino | API REST (GET /equinos/{id}/origen) | Smart Contracts |
| **MEMORIA** | Fallecimiento en campo (primeras 24h) | Event (FallecidoCampo) | PQC, LTV |
| **TENPO** | Proporciona instalaciones de cuarentena | API REST (POST /instalaciones/reservar) | IoT |
| **HITO** | Gestiona identidad de rescatistas | SHUGO IAM (OIDC) | ZKP |
| **HOUSHI** | Recibe evidencia con cadena de custodia | API REST (POST /evidencia) | PQC, Legal Hold |
| **OMOTE** | Publica historias con Publication Firewall | API REST (POST /historias) | ZKP |
| **KIZUSHI** | Sella todos los eventos de RESCUE | Event Sourcing (hash encadenado) | SHA-512, ML-DSA |
| **AI Platform** | Edge AI para detección de lesiones | gRPC / Event-driven | Computer Vision, TFLite |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor RESCUE |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Edge AI con Computer Vision para detección de lesiones en campo, offline-first nativo con CRDTs, Zero-Knowledge Proofs para anonimato de denunciantes, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA) para cadena de custodia, Publication Firewall para transparencia con privacidad, protocolo de triaje de 4 niveles asistido por IA, IoT wearables para seguridad del rescatista, decomiso judicial con actas oficiales PQC, rescates masivos con coordinación multi-agente. Actualización de API a v2, nuevos eventos de dominio (14 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`03_EPIC_Rescate_e_Ingreso_Emergencia/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`03_EPIC_Rescate_e_Ingreso_Emergencia/03_Business_Rules_Catalog.md`)
- **Anexo C:** Estándares de cadena de custodia (`03_EPIC_Rescate_e_Ingreso_Emergencia/04_Chain_of_Custody_Standards.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estrategia Offline-First (`03_EPIC_Rescate_e_Ingreso_Emergencia/11_Offline_First_Strategy.md`)
- **Anexo H:** Protocolo de Triage de Emergencia (`03_EPIC_Rescate_e_Ingreso_Emergencia/02_RES_Emergency_Triage_Protocol.md`)
- **Anexo I:** Especificación CRDTs para sincronización (`https://crdt.tech/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — La velocidad del rescate en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>