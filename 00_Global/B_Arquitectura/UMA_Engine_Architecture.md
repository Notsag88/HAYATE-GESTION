# UMA Engine Architecture — Motor de Identidad y Ciclo de Vida Equino

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** UMA (馬) — Caballo  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, product owners, auditores técnicos y criptográficos  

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

### 1.1. ¿Qué es el Motor UMA?

**UMA (馬)** es el motor de **Identidad y Ciclo de Vida Equino** de HAYATE. Es el **corazón del sistema** que gestiona la identidad digital única de cada équido a lo largo de toda su vida, desde el nacimiento o rescate hasta el fallecimiento, incorporando tecnologías de vanguardia como **Digital Twin**, **Verifiable Credentials (W3C)**, **DIDs descentralizados** y **criptografía post-cuántica**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Registro de Identidad** | Creación de identidad digital única con identificadores oficiales (microchip, UELN, DNA, DID) | 🔴 Crítica | W3C DIDs, ISO 11784/11785 |
| **Gestión de Atributos** | Mantenimiento de datos biográficos, físicos, genealógicos y de estado vital | 🔴 Crítica | Versionado inmutable |
| **Ciclo de Vida** | Gestión de transiciones de estado (Activo → En Rescate → En Rehabilitación → Retirado → Fallecido) | 🔴 Crítica | Event Sourcing + PQC |
| **Identidad Provisional** | Gestión de equinos NN (no identificados) y su regularización posterior | 🔴 Crítica | CRDTs para offline |
| **Deduplicación** | Detección y fusión de registros duplicados preservando historial | 🔴 Crítica | Algoritmos de matching |
| **Genealogía** | Gestión de relaciones padre/madre/crías con verificación DNA | 🟡 Alta | Graph DB (opcional) |
| **Reseña Gráfica** | Registro de señas particulares (marcas, remolinos, cicatrices) | 🟡 Alta | Computer Vision |
| **Digital Twin** | Gemelo digital con simulación predictiva de salud y rendimiento | 🔴 Crítica | ML, IoT, Time Series |
| **Certificación** | Generación de Pasaporte de Vida como Verifiable Credential con firma híbrida PQC | 🔴 Crítica | W3C VC, Ed25519 + ML-DSA |
| **Privacidad** | Gestión de visibilidad y anonimización de datos sensibles | 🔴 Crítica | ZKP, Publication Firewall |

### 1.3. Principios de Diseño

1. **Inmutabilidad del Historial**: El equino nunca se purga; solo se archiva o anonimiza (BR-UMA-001)
2. **Identidad Única Global**: Un equino = una identidad, sin duplicados, verificable descentralizadamente
3. **Trazabilidad Completa**: Cada cambio de atributo o estado queda registrado con actor, timestamp y firma PQC
4. **Offline-First**: Los rescatistas pueden registrar equinos en campo sin conectividad (Edge AI)
5. **Integridad Referencial**: Las relaciones genealógicas y de propiedad deben ser consistentes
6. **Validez Legal 20+ años**: Documentos firmados con criptografía híbrida post-cuántica
7. **Soberanía de Identidad**: DIDs permiten al equino tener identidad verificable sin depender de HAYATE

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor UMA

**UMA es dueño de:**
- Identidad digital del equino (ID único, microchip, UELN, DID)
- Atributos biográficos (nombre, raza, sexo, fecha de nacimiento, capa)
- Estado vital (Activo, En Rescate, En Rehabilitación, Retirado, Fallecido)
- Genealogía (padre, madre, crías)
- Reseña gráfica (señas particulares)
- Documentación visual (fotos, videos generales)
- Pasaporte de Vida (Verifiable Credential con firma PQC)
- Digital Twin (modelo predictivo de salud y rendimiento)

**UMA NO es dueño de:**
- Historial clínico (→ VITA)
- Historial competitivo (→ VAL)
- Operaciones de rescate (→ RESCUE)
- Plan de rehabilitación (→ KAIFUKU)
- Plan de transición (→ SHŪTEN)
- Proceso de adopción (→ MATCH)
- Fallecimiento y necropsia (→ MEMORIA)
- Ubicación física actual (→ TENPO)
- Modelos de IA (→ AI Platform)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Estado vital del equino** | Todos los motores de dominio | **UMA es el único dueño** de la máquina de estados. Otros motores solicitan transiciones vía eventos, UMA valida guardas y ejecuta con firma PQC. |
| **Evaluación de aptitud post-rehabilitación** | KAIFUKU (KAI-12) | **KAIFUKU evalúa** aptitud clínica y conductual con IA; **UMA recibe** el resultado y actualiza estado si aplica. |
| **Evaluación geriátrica** | SHŪTEN (SHU-01) | **SHŪTEN evalúa** condición geriátrica; **UMA recibe** recomendación de retiro. |
| **Fallecimiento** | MEMORIA (MEM-01, MEM-02, MEM-03) | **MEMORIA certifica** fallecimiento; **UMA es el único autorizado** para cambiar estado a "Fallecido" tras recibir evento firmado con PQC. |
| **Multimedia general** | VITA (imágenes clínicas DICOM) | **UMA gestiona** fotos/documentos generales; **VITA gestiona** imágenes médicas DICOM. |
| **Ubicación actual** | TENPO (asignación de instalaciones) | **TENPO gestiona** ubicación física; **UMA consulta** ubicación para perfil 360° y Digital Twin. |
| **Detección de lesiones** | RESCUE (Computer Vision) | **RESCUE detecta** lesiones en campo con Edge AI; **UMA registra** hallazgos en el Digital Twin. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml UMA_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor UMA — HAYATE (疾風) v2.0

package "Motor UMA (Límites del Motor)" {
    rectangle "Identidad Digital\n(ID, Microchip, UELN, DID)" as Identidad
    rectangle "Atributos Biográficos\n(Nombre, Raza, Sexo, Nacimiento)" as Atributos
    rectangle "Estado Vital\n(Activo, Rescate, Rehab, Retiro, Fallecido)" as Estado
    rectangle "Genealogía\n(Padre, Madre, Crías)" as Genealogia
    rectangle "Reseña Gráfica\n(Marcas, Remolinos, Cicatrices)" as Reseña
    rectangle "Documentación Visual\n(Fotos, Videos Generales)" as Multimedia
    rectangle "Pasaporte de Vida\n(Verifiable Credential + PQC)" as Pasaporte
    rectangle "Digital Twin\n(Simulación predictiva)" as DigitalTwin
}

package "Motores Externos (Fuera de UMA)" {
    rectangle "VITA\n(Historial Clínico + FHIR)" as VITA
    rectangle "VAL\n(Historial Competitivo)" as VAL
    rectangle "RESCUE\n(Rescate + Edge AI)" as RESCUE
    rectangle "KAIFUKU\n(Rehabilitación + IA QoL)" as KAIFUKU
    rectangle "SHŪTEN\n(Transición/Retiro)" as SHUTEN
    rectangle "MATCH\n(Adopción + Smart Contract)" as MATCH
    rectangle "MEMORIA\n(Fallecimiento + PQC)" as MEMORIA
    rectangle "TENPO\n(Instalaciones + IoT)" as TENPO
    rectangle "AI Platform\n(ML, Federated Learning)" as AI
}

' Relaciones de dependencia
VITA --> UMA : "Consulta identidad\npara historial clínico FHIR"
VAL --> UMA : "Consulta identidad\npara historial competitivo"
RESCUE --> UMA : "Crea identidad provisional\n(NN) + Edge AI"
KAIFUKU --> UMA : "Solicita cambio de estado\n(En Rehabilitación)"
SHUTEN --> UMA : "Solicita cambio de estado\n(Retirado)"
MATCH --> UMA : "Consulta identidad\npara perfil de adopción + VC"
MEMORIA --> UMA : "Solicita cambio de estado\n(Fallecido) - ÚNICO AUTORIZADO\n(firma PQC)"
TENPO --> UMA : "Consulta identidad\npara ubicación actual + IoT"
AI --> UMA : "Actualiza Digital Twin\ncon predicciones ML"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml UMA_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor UMA (Identidad Equina) v2.0

entity "Equino" as Equino {
    * id: UUID
    * did: string (W3C DID)
    --
    microchip: string(15)
    ueln: string
    nombre: string
    especie: string
    raza: string
    sexo: enum(Macho, Hembra, Capón)
    fecha_nacimiento: date
    fecha_estimada: boolean
    capa: string
    alzada: decimal
    peso: decimal
    estado_vital: enum
    digital_twin_id: UUID
    tenant_id: UUID
    created_at: datetime
    updated_at: datetime
}

entity "Identificador" as Identificador {
    * id: UUID
    --
    tipo: enum(Microchip, UELN, DNA, Marca, DID)
    valor: string
    organismo_emisor: string
    fecha_emision: date
    fecha_verificacion: date
    verificado: boolean
    equino_id: UUID
}

entity "ReseñaGrafica" as Reseña {
    * id: UUID
    --
    marcas_blancas: text
    remolinos: text
    cicatrices: text
    otras_senas: text
    diagrama_corporal: jsonb
    computer_vision_hash: string
    equino_id: UUID
}

entity "Genealogia" as Genealogia {
    * id: UUID
    --
    padre_id: UUID
    madre_id: UUID
    verificacion_dna: boolean
    fecha_verificacion: date
    stud_book_registro: string
    equino_id: UUID
}

entity "DigitalTwin" as DigitalTwin {
    * id: UUID
    --
    equino_id: UUID
    modelo_salud: jsonb
    modelo_rendimiento: jsonb
    modelo_envejecimiento: jsonb
    prediccion_enfermedad: float
    prediccion_lesion: float
    qol_score: float
    ultima_actualizacion: datetime
    iot_data_ref: string
}

entity "PropietarioHistorico" as Propietario {
    * id: UUID
    --
    actor_id: UUID
    fecha_inicio: date
    fecha_fin: date
    tipo_tenencia: enum(Propietario, Tutor, Custodio)
    documento_transferencia: string
    equino_id: UUID
}

entity "DocumentoVisual" as Documento {
    * id: UUID
    --
    tipo: enum(Foto, Video, Documento)
    url: string
    descripcion: text
    fecha_carga: datetime
    actor_id: UUID
    hash_sha512: string
    metadata_exif: jsonb
    equino_id: UUID
}

entity "VerifiableCredential" as VC {
    * id: UUID
    --
    tipo: enum(Pasaporte, Adopcion, Genealogia)
    subject_did: string
    issuer_did: string
    claims: jsonb
    proof_clasica: string (Ed25519)
    proof_pqc: string (ML-DSA)
    expiration: datetime
    equino_id: UUID
}

' Relaciones
Equino ||--o{ Identificador : "tiene"
Equino ||--o| Reseña : "tiene"
Equino ||--o| Genealogia : "tiene"
Equino ||--o| DigitalTwin : "tiene gemelo"
Equino ||--o{ Propietario : "historial de"
Equino ||--o{ Documento : "tiene"
Equino ||--o{ VC : "tiene credenciales"
Genealogia }o--|| Equino : "padre"
Genealogia }o--|| Equino : "madre"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **Microchip** | numero (string[15]), estandar (ISO 11784/11785) | 15 dígitos numéricos, checksum válido |
| **UELN** | codigo (string), pais (string[2]), raza (string[3]), numero (string[8]) | Formato: [País][Raza][Número] |
| **DID** | method (string), id (string) | Formato W3C: `did:method:id` |
| **FechaNacimiento** | fecha (date), estimada (boolean) | Si estimada=true, rango de error máximo 6 meses |
| **Capa** | color (string), patron (string) | Valores de catálogo estandarizado |
| **EstadoVital** | estado (enum), fecha_cambio (datetime), motivo (string), actor_id (UUID) | Transiciones válidas según máquina de estados |
| **HashCriptografico** | algoritmo (enum: SHA-512, SHA3-512), valor (string[128]) | Longitud válida según algoritmo |
| **FirmaHibrida** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161) | Ambas firmas válidas |

### 3.3. Agregados

**Aggregate Root: Equino**
- Controla acceso a todas las entidades relacionadas
- Valida invariantes de negocio
- Emite eventos de dominio firmados con PQC
- Garantiza consistencia transaccional
- Actualiza Digital Twin en cada cambio significativo

**Invariantes del Aggregate:**
1. Un equino debe tener al menos un identificador (microchip, UELN o DID)
2. El estado vital solo puede cambiar mediante transiciones válidas con firma PQC
3. La genealogía debe ser acíclica (no puede ser su propio ancestro)
4. Los propietarios históricos no pueden superponerse en fechas
5. El Digital Twin debe mantenerse sincronizado con el estado real
6. Todo VC emitido debe tener firma híbrida (Ed25519 + ML-DSA)

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: UMA Engine API
  description: Motor de Identidad y Ciclo de Vida Equino con PQC, VCs y Digital Twin
  version: 2.0.0

paths:
  /api/v2/equinos:
    post:
      summary: Registrar equino identificado
      operationId: registrarEquino
      tags: [Equino]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarEquinoDTO'
      responses:
        '201':
          description: Equino registrado con VC emitido
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoDTO'
        '409':
          description: Conflicto (microchip/DID duplicado)
    
    get:
      summary: Listar equinos (con filtros)
      operationId: listarEquinos
      tags: [Equino]
      parameters:
        - name: estado_vital
          in: query
          schema:
            type: string
            enum: [Activo, En_Rescate, En_Rehabilitacion, Retirado, Fallecido]
        - name: tenant_id
          in: query
          schema:
            type: string
      responses:
        '200':
          description: Lista de equinos

  /api/v2/equinos/{id}:
    get:
      summary: Consultar perfil integral 360° con Digital Twin
      operationId: consultarEquino
      tags: [Equino]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Perfil completo con Digital Twin
        '404':
          description: Equino no encontrado

  /api/v2/equinos/{id}/estado:
    patch:
      summary: Solicitar transición de estado (requiere firma PQC)
      operationId: solicitarTransicionEstado
      tags: [Equino]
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
              $ref: '#/components/schemas/SolicitarTransicionDTO'
      responses:
        '200':
          description: Transición ejecutada con firma PQC
        '409':
          description: Transición no válida

  /api/v2/equinos/{id}/identificadores:
    post:
      summary: Vincular nuevo identificador (incluye DID)
      operationId: vincularIdentificador
      tags: [Identificador]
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
              $ref: '#/components/schemas/VincularIdentificadorDTO'
      responses:
        '201':
          description: Identificador vinculado

  /api/v2/equinos/{id}/digital-twin:
    get:
      summary: Consultar Digital Twin con predicciones
      operationId: consultarDigitalTwin
      tags: [DigitalTwin]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Digital Twin con predicciones ML

  /api/v2/equinos/{id}/pasaporte:
    get:
      summary: Generar Pasaporte de Vida como Verifiable Credential
      operationId: generarPasaporte
      tags: [Certificacion]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: VC generado con firma híbrida PQC

  /api/v2/equinos/{id}/deduplicar:
    post:
      summary: Fusionar equinos duplicados preservando historial
      operationId: fusionarDuplicados
      tags: [Deduplicacion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/FusionarDuplicadosDTO'
      responses:
        '200':
          description: Duplicados fusionados

components:
  schemas:
    RegistrarEquinoDTO:
      type: object
      required: [microchip, nombre, especie, raza, sexo]
      properties:
        microchip:
          type: string
          pattern: '^[0-9]{15}$'
        ueln:
          type: string
        did:
          type: string
          description: "W3C DID (opcional, se genera si no se provee)"
        nombre:
          type: string
          maxLength: 100
        especie:
          type: string
          enum: [Equus_caballus, Equus_asinus]
        raza:
          type: string
        sexo:
          type: string
          enum: [Macho, Hembra, Capón]
        fecha_nacimiento:
          type: string
          format: date
        fecha_estimada:
          type: boolean
        capa:
          type: string
        tenant_id:
          type: string
          format: uuid

    EquinoDTO:
      type: object
      properties:
        id:
          type: string
          format: uuid
        did:
          type: string
        microchip:
          type: string
        ueln:
          type: string
        nombre:
          type: string
        especie:
          type: string
        raza:
          type: string
        sexo:
          type: string
        fecha_nacimiento:
          type: string
          format: date
        estado_vital:
          type: string
        digital_twin_id:
          type: string
          format: uuid
        tenant_id:
          type: string
          format: uuid
        created_at:
          type: string
          format: date-time
        updated_at:
          type: string
          format: date-time

    SolicitarTransicionDTO:
      type: object
      required: [nuevo_estado, motivo, actor_id, firma_pqc]
      properties:
        nuevo_estado:
          type: string
          enum: [Activo, En_Rescate, En_Rehabilitacion, Retirado, Fallecido]
        motivo:
          type: string
          maxLength: 500
        actor_id:
          type: string
          format: uuid
        documento_soporte:
          type: string
          description: URL del documento que justifica la transición
        firma_pqc:
          type: object
          properties:
            clasica:
              type: string
              description: "Firma Ed25519"
            pqc:
              type: string
              description: "Firma ML-DSA"
            timestamp:
              type: string
              description: "RFC 3161 timestamp"

    VincularIdentificadorDTO:
      type: object
      required: [tipo, valor]
      properties:
        tipo:
          type: string
          enum: [Microchip, UELN, DNA, Marca, DID]
        valor:
          type: string
        organismo_emisor:
          type: string
        fecha_emision:
          type: string
          format: date

    FusionarDuplicadosDTO:
      type: object
      required: [equino_principal_id, equinos_a_fusionar, actor_id]
      properties:
        equino_principal_id:
          type: string
          format: uuid
        equinos_a_fusionar:
          type: array
          items:
            type: string
            format: uuid
        actor_id:
          type: string
          format: uuid
        justificacion:
          type: string
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **EquinoRegistrado** | `{equino_id, did, microchip, nombre, tenant_id, actor_id}` | Alta exitosa de equino | KIZUSHI (auditoría), NOTIFY, AI Platform (inicializa Digital Twin) | SHA-512 + ML-DSA |
| **IdentificadorVinculado** | `{equino_id, tipo, valor, verificado}` | Vinculación de microchip/UELN/DID | KIZUSHI, VAL (verificación genealógica) | SHA-512 + ML-DSA |
| **EstadoVitalCambiado** | `{equino_id, estado_anterior, estado_nuevo, motivo, actor_id, firma_pqc}` | Transición de estado ejecutada | KIZUSHI, todos los motores de dominio | SHA-512 + ML-DSA |
| **DigitalTwinActualizado** | `{equino_id, predicciones, qol_score, iot_data}` | Actualización del gemelo digital | AI Platform, VITA, KAIFUKU | SHA-512 + ML-DSA |
| **GenealogiaActualizada** | `{equino_id, padre_id, madre_id, verificacion_dna}` | Actualización de parentesco | VAL (historial competitivo), KIZUSHI | SHA-512 + ML-DSA |
| **EquinoArchivado** | `{equino_id, motivo, actor_id}` | Archivado de registro (baja lógica) | KIZUSHI, NOTIFY | SHA-512 + ML-DSA |
| **DuplicadosFusionados** | `{equino_principal_id, equinos_fusionados[], actor_id}` | Fusión de registros duplicados | KIZUSHI, todos los motores | SHA-512 + ML-DSA |
| **PasaporteEmitido** | `{equino_id, vc_id, url_documento, hash_documento, firma_pqc}` | Generación de Pasaporte de Vida | NOTIFY (envío a propietario), KIZUSHI | SHA-512 + ML-DSA |
| **IdentidadProvisionalRegularizada** | `{equino_nn_id, equino_definitivo_id, actor_id}` | Regularización de NN a identidad oficial | KIZUSHI, todos los motores | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml UMA_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor UMA v2.0

actor Rescatista
participant "UMA Service" as UMA
participant "Crypto Module\n(Agile + PQC)" as Crypto
participant "VC Issuer" as VC
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "AI Platform" as AI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY
participant "Read Model\n(Elasticsearch)" as ReadModel

Rescatista -> UMA : 1. POST /equinos\n(RegistrarEquinoDTO)
UMA -> UMA : 2. Valida invariantes\n(microchip único, tenant válido)
UMA -> UMA : 3. Crea Aggregate Equino\n+ inicializa Digital Twin
UMA -> Crypto : 4. Genera DID\n+ firma híbrida PQC
Crypto --> UMA : 5. DID + firmas\n(Ed25519 + ML-DSA)
UMA -> VC : 6. Emite Verifiable Credential\n(Pasaporte inicial)
VC --> UMA : 7. VC firmado
UMA -> KIZUSHI : 8. Persiste evento\n(EquinoRegistrado)\ncon firma PQC
KIZUSHI -> KIZUSHI : 9. Sella con hash\n(SHA-512 encadenado)
UMA -> MQ : 10. Publica evento\n(EquinoRegistrado)
MQ -> AI : 11. Inicializa Digital Twin\n(modelo base)
MQ -> NOTIFY : 12. Dispara notificación\n("Nuevo equino registrado")
MQ -> ReadModel : 13. Proyecta read model\n(EquinoView)
UMA --> Rescatista : 14. Response 201\n(EquinoDTO + VC + DID)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados Vitales del Equino

```plantuml
@startuml UMA_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Ciclo de Vida Equino (UMA) v2.0

[*] --> Nacido : "Registro inicial\n(con DID + VC)"
Nacido --> Activo : "Alta en sistema\n(firma PQC)"

Activo --> En_Rescate : "Reporte de hallazgo\n(RESCUE + Edge AI)"
Activo --> Retirado : "Evaluación geriátrica\n(SHŪTEN + ML)"
Activo --> Fallecido : "Muerte natural\n(MEMORIA + PQC)"

En_Rescate --> En_Rehabilitacion : "Triage completado\n(KAIFUKU + IA)"
En_Rescate --> Fallecido : "Fallecimiento en campo\n(MEMORIA)"

En_Rehabilitacion --> Activo : "Rehabilitación completada\n(KAIFUKU + ML)"
En_Rehabilitacion --> Retirado : "Apto solo para retiro\n(KAIFUKU + SHŪTEN)"
En_Rehabilitacion --> Fallecido : "Eutanasia por pronóstico\n(MEMORIA + IA QoL)"

Retirado --> Fallecido : "Muerte natural geriátrica\n(MEMORIA)"
Retirado --> Activo : "Reevaluación favorable\n(SHŪTEN)"

Fallecido --> [*] : "Expediente sellado\n(MEMORIA + KIZUSHI\nfirma PQC)"

note right of Activo
  Estado predeterminado
  Equino en vida activa
  (competición, trabajo, cría)
  Digital Twin activo
end note

note right of En_Rescate
  Equino rescatado
  En evaluación inicial
  (triage + Computer Vision)
  Edge AI en campo
end note

note right of En_Rehabilitacion
  En proceso de
  rehabilitación física
  y/o conductual
  IA de QoL activa
end note

note right of Retirado
  Jubilado de actividad
  En santuario o adopción
  para compañía
  Digital Twin de envejecimiento
end note

note right of Fallecido
  Estado terminal
  Solo lectura
  Expediente sellado
  con firma PQC
  Validez 20+ años
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Motor Responsable | Guarda | Firma Requerida |
|---------------|----------------|-------------------|-------------------|--------|-----------------|
| **Nacido** | Activo | EquinoRegistrado | UMA | Microchip/DID válido, tenant activo | Ed25519 + ML-DSA |
| **Activo** | En_Rescate | RescateIniciado | RESCUE | Reporte de hallazgo validado + Edge AI | Ed25519 + ML-DSA |
| **Activo** | Retirado | RetiroSolicitado | SHŪTEN | Evaluación geriátrica aprobada + ML | Ed25519 + ML-DSA |
| **Activo** | Fallecido | FallecimientoRegistrado | MEMORIA | Certificado veterinario con firma PQC | Ed25519 + ML-DSA |
| **En_Rescate** | En_Rehabilitacion | RehabilitacionIniciada | KAIFUKU | Triage completado, estable, IA QoL | Ed25519 + ML-DSA |
| **En_Rescate** | Fallecido | FallecimientoEnCampo | MEMORIA | Certificación en campo | Ed25519 + ML-DSA |
| **En_Rehabilitacion** | Activo | RehabilitacionCompletada | KAIFUKU | Evaluación de aptitud aprobada + ML | Ed25519 + ML-DSA |
| **En_Rehabilitacion** | Retirado | RetiroRecomendado | KAIFUKU + SHŪTEN | Apto solo para compañía | Ed25519 + ML-DSA |
| **En_Rehabilitacion** | Fallecido | EutanasiaEjecutada | MEMORIA | Consentimiento + protocolo ético + IA QoL | Ed25519 + ML-DSA |
| **Retirado** | Fallecido | FallecimientoGeriátrico | MEMORIA | Certificado veterinario | Ed25519 + ML-DSA |
| **Retirado** | Activo | ReevaluacionFavorable | SHŪTEN | Evaluación geriátrica favorable | Ed25519 + ML-DSA |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición Activo → En_Rescate con PQC
interface TransicionContext {
  reporteHallazgo?: {
    validado: boolean;
    computerVisionHash?: string;
    edgeAiDeteccion?: string;
  };
  actor: {
    roles: string[];
    tenant_id: string;
  };
  rescatesActivos: number;
  firmaPQC?: {
    clasica: string; // Ed25519
    pqc: string;     // ML-DSA
    timestamp: string; // RFC 3161
  };
}

function puedeIniciarRescate(equino: Equino, contexto: TransicionContext): boolean {
  // Guarda 1: El equino debe estar en estado Activo
  if (equino.estadoVital !== 'Activo') {
    return false;
  }
  
  // Guarda 2: Debe existir reporte de hallazgo validado con Edge AI
  if (!contexto.reporteHallazgo?.validado) {
    return false;
  }
  
  // Guarda 3: El actor debe tener rol de Rescatista o Admin
  if (!contexto.actor.roles.includes('Rescatista') && 
      !contexto.actor.roles.includes('Admin')) {
    return false;
  }
  
  // Guarda 4: No puede haber un rescate activo para este equino
  if (contexto.rescatesActivos > 0) {
    return false;
  }
  
  // Guarda 5: Debe existir firma PQC válida (hybrid)
  if (!contexto.firmaPQC?.clasica || !contexto.firmaPQC?.pqc) {
    return false;
  }
  
  // Guarda 6: El tenant del actor debe coincidir con el del equino
  if (contexto.actor.tenant_id !== equino.tenant_id) {
    return false;
  }
  
  return true;
}
```

---

## 6. Integración con SHUGO IAM

### 6.1. Modelo de Integración

```plantuml
@startuml UMA_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración UMA ↔ SHUGO IAM v2.0

package "HAYATE - UMA Engine" {
    rectangle "UMA Service" as UMA
    rectangle "Equino Aggregate" as Equino
    rectangle "Actor Context" as ActorContext
    rectangle "Crypto Module\n(Agile + PQC)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
UMA --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> UMA : "2. Token válido + claims"

' Flujo de autorización
UMA --> TORII : "3. Evalúa permiso\n(ej: 'equino:editar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: actor → equino)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> UMA : "6. Decisión de acceso"

' Flujo de provisioning
UMA --> KAGAMI : "7. Consulta datos actor\n(SCIM /userinfo)"
KAGAMI --> UMA : "8. Perfil del actor"

' Flujo de firma PQC
UMA --> Crypto : "9. Solicita firma\nhíbrida PQC"
Crypto --> Crypto : "10. Firma con\nEd25519 + ML-DSA"
Crypto --> UMA : "11. Firma híbrida"

' Registro de eventos de auditoría
UMA --> KIZUSHI : "12. Log de acción\n(actor + acción + recurso\n+ firma PQC)"

@enduml
```

### 6.2. Roles y Permisos en UMA

| Rol SHUGO | Permisos en UMA | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Admin_Santuario** | CRUD completo de equinos, emisión de VCs, gestión de Digital Twin | Tenant propio | OIDC + ReBAC |
| **Veterinario** | Lectura completa, edición de atributos clínicos, firma de certificados | Tenant propio | OIDC + ABAC |
| **Rescatista** | Crear equinos (identidad provisional con Edge AI), edición limitada | Tenant propio | OIDC + Edge AI |
| **Etólogo** | Lectura de atributos conductuales, edición de reseña | Tenant propio | OIDC |
| **Coordinador_Adopciones** | Lectura completa, edición de estado vital (solo a Retirado), emisión de VC de adopción | Tenant propio | OIDC + Smart Contract |
| **Adoptante** | Lectura de perfil público (datos sensibles ocultos con ZKP) | Solo equinos en proceso de adopción | OIDC + ZKP |
| **Auditor_Externo** | Lectura completa (solo logs de auditoría con firma PQC) | Tenant asignado | OIDC + WORM |
| **SENASA** | Lectura de identificadores y estado vital | Todos los tenants (regulatorio) | OIDC + ABAC |
| **FEI / Stud Book** | Lectura de genealogía y competiciones | Todos los tenants (regulatorio) | OIDC + DIDs |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Endpoint: `https://shugo.hayate.io/oauth2/authorize`
- Token format: JWT (RS256 + ML-DSA para future-proof)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.equinos:read`, `hayate.equinos:write`, `hayate.vc:emit`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `actor:tipo:id → equino:tipo:id` con relación `puede_gestionar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_vital != 'Fallecido' OR rol == 'Auditor'`

**Provisioning:**
- Protocolo: SCIM 2.0
- Endpoint: `https://shugo.hayate.io/scim/v2/Users`
- Sync frequency: Event-driven (webhooks)

**Identidad Descentralizada:**
- DID Method: `did:hayate:{equino_id}` (compatible con W3C)
- VC Format: W3C Verifiable Credentials Data Model 2.0
- Signature Suite: `Ed25519Signature2020` + `DilithiumSignature2024` (hybrid)

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **Caché** | Multi-layer caching | Redis para sesiones y read models frecuentes, CDN para imágenes |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |
| **Async Processing** | Message queues | RabbitMQ para eventos de dominio, procesamiento asíncrono |
| **CDN** | Distribución de multimedia | AWS CloudFront para fotos/videos de equinos |
| **Digital Twin** | Time Series DB | InfluxDB para datos de IoT y predicciones |
| **IA/ML** | Model serving escalable | TensorFlow Serving, edge models en móviles |
| **VC Issuance** | Batch processing | Emisión asíncrona de Verifiable Credentials |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (escritura)** | < 200ms | Prometheus + Grafana |
| **Latencia p95 (firma PQC)** | < 50ms | Application metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **Tiempo de búsqueda** | < 300ms (full-text) | Elasticsearch metrics |
| **Generación de Pasaporte VC** | < 5s (PDF firmado PQC) | Application metrics |
| **Actualización de Digital Twin** | < 1s (IoT data) | Time Series metrics |
| **Emisión de VC** | < 2s (firma híbrida) | Application metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Equinos activos** | 10,000 | 500,000 | Capacidad operativa de santuarios |
| **Identificadores por equino** | 10 | — | Microchip + UELN + DNA + DID + marcas |
| **Documentos visuales por equino** | 100 | — | Almacenamiento en S3 |
| **Transiciones de estado por día** | 100 | — | Prevención de abuso |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |
| **VCs emitidos por día** | 500 | 10,000 | Costo de firma PQC |
| **Digital Twin updates por hora** | 1,000 | 50,000 | IoT data ingestion |
| **Modelos IA por tenant** | 10 | 100 | GPU resources |

---

## 8. ADRs del Motor

### 8.1. ADR-UMA-001: Identidad Provisional para Equinos NN

- **Estado**: Aceptado
- **Contexto**: El 80% de los rescates llegan sin identificación oficial
- **Decisión**: Crear identidad provisional con código NN (ej: `NN-2026-00142`) y DID temporal, permitiendo regularización posterior
- **Consecuencias**:
  - ✅ Permite operar inmediatamente con equinos no identificados
  - ✅ Trazabilidad completa desde el rescate
  - ✅ Edge AI puede detectar lesiones incluso sin identidad oficial
  - ⚠️ Requiere proceso de regularización (UMA-03)
  - ⚠️ Posibles duplicados si se regulariza con microchip ya existente

### 8.2. ADR-UMA-002: Inmutabilidad del Historial de Propiedad

- **Estado**: Aceptado
- **Contexto**: La cadena de propiedad es crítica para trazabilidad legal y sanitaria
- **Decisión**: Los registros de propietarios históricos son inmutables; solo se pueden agregar nuevos, nunca modificar o eliminar existentes
- **Consecuencias**:
  - ✅ Trazabilidad legal completa
  - ✅ Cumplimiento con normativas de tenencia responsable
  - ⚠️ No se pueden corregir errores (solo agregar anotaciones)
  - ⚠️ Almacenamiento creciente (mitigado con archivado en frío)

### 8.3. ADR-UMA-003: Fusión de Duplicados con Preservación de Historial

- **Estado**: Aceptado
- **Contexto**: El mismo equino puede ser registrado múltiples veces (por rescate, por santuario, por dueño anterior)
- **Decisión**: Al fusionar duplicados, se preserva el historial completo de ambos registros en el equino principal, con evento `DuplicadosFusionados` firmado con PQC
- **Consecuencias**:
  - ✅ Integridad de datos garantizada
  - ✅ Trazabilidad completa de fusiones
  - ⚠️ Complejidad de implementación (CRDTs para merge)
  - ⚠️ Requiere revisión manual en casos complejos

### 8.4. ADR-UMA-004: Pasaporte de Vida como Verifiable Credential con Firma Híbrida PQC

- **Estado**: Aceptado
- **Contexto**: El Pasaporte de Vida debe ser verificable por terceros (SENASA, jueces, adoptantes) y mantener validez legal por 20+ años
- **Decisión**: Emitir el Pasaporte como W3C Verifiable Credential con firma híbrida (Ed25519 + ML-DSA Dilithium) y DID del equino como subject
- **Consecuencias**:
  - ✅ Verificación criptográfica por terceros sin contactar a HAYATE
  - ✅ Integridad del documento garantizada por 20+ años
  - ✅ Interoperabilidad global (estándar W3C)
  - ⚠️ Requiere gestión de DIDs y VC issuance
  - ⚠️ Firmas más grandes (~2.4KB Dilithium3)
  - ⚠️ Dependencia de autoridades de certificación PQC

### 8.5. ADR-UMA-005: Digital Twin con Simulación Predictiva

- **Estado**: Aceptado
- **Contexto**: Necesidad de predecir salud, rendimiento y envejecimiento del equino para decisiones proactivas
- **Decisión**: Crear un Digital Twin por equino con modelos de ML entrenados con Federated Learning, actualizado con datos IoT en tiempo real
- **Consecuencias**:
  - ✅ Detección temprana de enfermedades y lesiones
  - ✅ Decisiones de eutanasia basadas en QoL Score objetivo
  - ✅ Personalización de planes de rehabilitación
  - ⚠️ Requiere infraestructura de ML y Time Series DB
  - ⚠️ Privacidad de datos de salud (mitigado con Federated Learning)
  - ⚠️ Costo computacional de simulaciones

### 8.6. ADR-UMA-006: Agile Cryptography Module

- **Estado**: Aceptado
- **Contexto**: Los algoritmos criptográficos pueden volverse obsoletos (ej: ruptura de Ed25519 por computación cuántica)
- **Decisión**: Implementar módulo criptográfico abstracto que permita rotar algoritmos sin tocar la lógica de negocio, con metadata de algoritmo en cada firma
- **Consecuencias**:
  - ✅ Rotación de algoritmos en <30 días
  - ✅ Dual verification durante transiciones
  - ✅ Auditoría criptográfica anual
  - ⚠️ Complejidad de implementación inicial
  - ⚠️ Overhead de metadata en cada firma

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 01 README** | `01_EPIC_Identidad_y_Ciclo_Vida_Equino/00_README.md` | Índice del EPIC |
| **Domain Model** | `01_EPIC_Identidad_y_Ciclo_Vida_Equino/01_EPIC_Domain_Model.md` | Modelo detallado |
| **State Model** | `01_EPIC_Identidad_y_Ciclo_Vida_Equino/02_Equine_Lifecycle_State_Model.md` | Máquina de estados completa |
| **Business Rules** | `01_EPIC_Identidad_y_Ciclo_Vida_Equino/03_Business_Rules_Catalog.md` | Reglas BR-UMA-XXX |
| **Identifier Standards** | `01_EPIC_Identidad_y_Ciclo_Vida_Equino/04_Identifier_Standards.md` | Estándares ISO 11784/11785, UELN, DIDs |
| **Data Dictionary** | `01_EPIC_Identidad_y_Ciclo_Vida_Equino/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `01_EPIC_Identidad_y_Ciclo_Vida_Equino/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor UMA

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **UMA-01** | Registrar Equino Identificado | 🔴 Sí | DID, VC, PQC |
| **UMA-02** | Registrar Equino No Identificado (NN) | 🔴 Sí | Edge AI, CRDTs |
| **UMA-03** | Regularizar Identidad Provisional | 🔴 Sí | Fusionado de DIDs |
| **UMA-04** | Vincular, Validar y Gestionar Identificadores | 🔴 Sí | ISO 11784, DIDs |
| **UMA-05** | Detectar y Resolver Duplicados | 🟡 Fase 2 | ML Matching, CRDTs |
| **UMA-06** | Registrar Nacimiento / Cría | 🟡 Fase 2 | Genealogía, DNA |
| **UMA-07** | Importación Masiva y Migración | 🟡 Fase 2 | Batch processing |
| **UMA-08** | Gestionar Reseña Gráfica | 🟢 Fase 3 | Computer Vision |
| **UMA-09** | Gestionar Nombres y Alias Históricos | 🟢 Fase 3 | NLP |
| **UMA-10** | Actualizar Atributos con Versionado | 🔴 Sí | Event Sourcing, PQC |
| **UMA-11** | Gestionar Genealogía y Verificación DNA | 🟡 Fase 2 | Graph DB, DNA |
| **UMA-12** | Gestionar Multimedia y Documentos | 🟢 Fase 3 | S3, EXIF, SHA-512 |
| **UMA-13** | Gestionar Documentos de Propiedad | 🟡 Fase 2 | Smart Contracts |
| **UMA-14** | Buscar y Listar Equinos | 🔴 Sí | Elasticsearch |
| **UMA-15** | Consultar Perfil Integral 360° | 🔴 Sí | Digital Twin |
| **UMA-16** | Gestionar Visibilidad y Privacidad | 🔴 Sí | ZKP, Publication Firewall |
| **UMA-17** | Generar Pasaporte de Vida Certificado | 🟡 Fase 2 | W3C VC, PQC |
| **UMA-18** | Gestionar Transiciones del Ciclo de Vida | 🔴 Sí | Event Sourcing, PQC |
| **UMA-19** | Archivar y Restaurar Registro | 🟢 Fase 3 | Legal Hold |
| **UMA-20** | Gestionar Retención, Legal Hold y Anonimización | 🔴 Sí | WORM, ZKP |

### 9.3. Motores Relacionados

| Motor | Relación con UMA | Tipo de Integración | Tecnologías |
|-------|------------------|---------------------|-------------|
| **VITA** | Consulta identidad para historial clínico | API REST (GET /equinos/{id}) | FHIR Veterinary |
| **VAL** | Consulta identidad para historial competitivo | API REST (GET /equinos/{id}) | REST |
| **RESCUE** | Crea identidad provisional (NN) | API REST (POST /equinos) | Edge AI, CRDTs |
| **KAIFUKU** | Solicita cambio de estado (En Rehabilitación) | Event (EstadoVitalCambiado) | IA QoL |
| **SHŪTEN** | Solicita cambio de estado (Retirado) | Event (EstadoVitalCambiado) | ML de envejecimiento |
| **MATCH** | Consulta identidad para perfil de adopción | API REST (GET /equinos/{id}) | Smart Contracts, VCs |
| **MEMORIA** | Solicita cambio de estado (Fallecido) - ÚNICO AUTORIZADO | Event (EstadoVitalCambiado) | PQC, LTV |
| **TENPO** | Consulta identidad para ubicación actual | API REST (GET /equinos/{id}) | IoT |
| **KIZUSHI** | Recibe todos los eventos de UMA | Event Sourcing (hash encadenado) | SHA-512, ML-DSA |
| **HITO** | Consulta actor para validación de permisos | SHUGO IAM (OIDC) | hybrid KEM |
| **AI Platform** | Actualiza Digital Twin con predicciones | gRPC / Event-driven | Federated Learning |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor UMA |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Digital Twin, W3C Verifiable Credentials, DIDs, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA), Agile Cryptography Module, Edge AI para rescatistas, Computer Vision para reseña gráfica, IA de QoL para eutanasia, Federated Learning para Digital Twin. Actualización de API a v2, nuevos eventos de dominio, nuevos ADRs (004, 005, 006). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/03_Business_Rules_Catalog.md`)
- **Anexo C:** Estándares de identificación (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/04_Identifier_Standards.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Especificación W3C Verifiable Credentials (`https://www.w3.org/TR/vc-data-model-2.0/`)
- **Anexo H:** Especificación W3C DID Core (`https://www.w3.org/TR/did-core/`)

---

<div align="center">
<i>馬 — "Caballo" — El corazón de la identidad equina en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>