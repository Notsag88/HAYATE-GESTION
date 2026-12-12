# MEMORIA Engine Architecture — Motor de Fallecimiento y Post-Mortem

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** MEMORIA — Memoria y Post-Mortem  
> **EPIC:** 08_EPIC_Fallecimiento_y_Post_Mortem  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, veterinarios forenses, auditores técnicos, criptográficos y legales  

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

### 1.1. ¿Qué es el Motor MEMORIA?

**MEMORIA** es el motor de **Fallecimiento y Post-Mortem** de HAYATE. Es el **cierre digno, legal e inmutable** del ciclo de vida del equino, gestionando todo el proceso desde la certificación de la muerte hasta el sellado del expediente, la disposición final del cadáver con trazabilidad ambiental, la baja oficial en registros (SENASA/Stud Book), la gestión de reclamos de seguros, la comunicación sensible a actores y la creación de memoriales digitales. MEMORIA incorpora tecnologías de vanguardia como **criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA)** para validez legal de 20+ años, **Long-Term Validation (LTV RFC 3126)**, **WORM Storage** para inmutabilidad absoluta, **Zero-Knowledge Proofs** para anonimato en memoriales públicos, **Smart Contracts** para ejecución automática de pólizas de seguro, **IA de QoL** para fundamentar decisiones de eutanasia ética, **Confidential Computing** para datos forenses sensibles y **trazabilidad ambiental certificada** para disposición final del cadáver.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Certificación de Fallecimiento Natural** | Registro con certificado veterinario, hora, causa, testigos | 🔴 Crítica | PQC, LTV, WORM |
| **Protocolo de Eutanasia Ética y Regulada** | Consentimiento firmado, sustancia controlada, testigo, disposición segura | 🔴 Crítica | PQC, Libro Legal, IA QoL |
| **Gestión de Fallecimiento Sospechoso** | Bandera de investigación, bloqueo de disposición, necropsia obligatoria | 🔴 Crítica | Legal Hold, Cadena de Custodia PQC |
| **Necropsia con Cadena de Custodia** | Solicitud a patólogo, trazabilidad de muestra, reporte oficial | 🔴 Crítica | PQC, WORM, LTV |
| **Reclamo de Seguro de Vida** | Recopilación de evidencia, tracking de pago, conciliación | 🔴 Crítica | Smart Contracts, APIs aseguradoras |
| **Disposición Final con Trazabilidad Ambiental** | Incineración/renderización/entierro autorizado, certificado final | 🔴 Crítica | Certificados PQC, APIs ambientales |
| **Baja Oficial en Registros** | Notificación a SENASA/Stud Book/FEI del fallecimiento | 🔴 Crítica | APIs oficiales, DIDs |
| **Cierre de Responsabilidades Legales del Tutor** | Documentación exonerativa post-mortem | 🔴 Crítica | Smart Contracts, PQC |
| **Conciliación Financiera del Expediente** | Verificación de facturas saldadas antes del archivo | 🟡 Alta | ERP integration |
| **Protocolo de Notificación Sensible** | Comunicación empática y escalonada a actores | 🔴 Crítica | Templates, ZKP para privacidad |
| **Memorial Digital con Controles de Privacidad** | Espacio público/privado para honrar al animal | 🟡 Alta | Publication Firewall, ZKP |
| **Sellado Inmutable del Expediente** | Comando final a KIZUSHI para sellar HC como solo-lectura | 🔴 Crítica | WORM, PQC, LTV |
| **Integración con HOUSHI para Casos Legales** | Transferencia de evidencia a expediente judicial si aplica | 🔴 Crítica | Legal Hold, PQC |
| **Gestión de Restos y Cenizas** | Trazabilidad de cenizas o restos para familias | 🟡 Alta | RFID, QR codes |

### 1.3. Principios de Diseño

1. **Dignidad y Respeto**: Todo el proceso trata al equino y a los actores involucrados con máxima sensibilidad.
2. **Inmutabilidad Legal Absoluta**: Una vez sellado, el expediente es inmutable salvo orden judicial.
3. **Validez Criptográfica 20+ años**: Documentos firmados con PQC resisten ataques cuánticos futuros.
4. **Trazabilidad Ambiental**: La disposición del cadáver cumple normativas ambientales con certificación.
5. **Privacidad del Duelo**: Los memoriales y notificaciones respetan el proceso emocional de los actores.
6. **IA Asistida, Humano Decide**: La IA de QoL fundamenta decisiones de eutanasia, pero el veterinario y tutor deciden.
7. **Prevención de Fraude**: La baja oficial en registros previene reutilización fraudulenta de identidad equina.
8. **Confidencialidad Forense**: Los datos de necropsias y casos sospechosos se procesan en Confidential Computing.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor MEMORIA

**MEMORIA es dueño de:**
- Certificación de fallecimiento (natural, eutanasia, sospechoso)
- Protocolo completo de eutanasia ética (consentimiento, sustancia controlada, testigo)
- Gestión de fallecimientos sospechosos (investigación, necropsia)
- Cadena de custodia de evidencia post-mortem
- Reclamos de seguros de vida
- Disposición final del cadáver con trazabilidad ambiental
- Baja oficial en registros (SENASA, Stud Book, FEI)
- Cierre de responsabilidades legales del tutor
- Conciliación financiera del expediente
- Protocolo de notificación sensible a actores
- Memoriales digitales con controles de privacidad
- Sellado inmutable del expediente clínico
- Gestión de restos y cenizas

**MEMORIA NO es dueño de:**
- Identidad y estado vital del equino (→ UMA, aunque MEMORIA es el único autorizado para ordenar el cambio a "Fallecido")
- Historia clínica longitudinal (→ VITA, MEMORIA solo sella la existente)
- Propuesta de eutanasia por calidad de vida (→ KAIFUKU/VITA proponen, MEMORIA ejecuta)
- Operaciones de rescate en campo (→ RESCUE, si el equino fallece en campo, MEMORIA asume el protocolo post-mortem)
- Expediente judicial formal (→ HOUSHI, MEMORIA entrega evidencia)
- Disposición física del cadáver (→ TENPO ejecuta, MEMORIA certifica)
- Identidad de actores humanos (→ HITO)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Propuesta de eutanasia vs. ejecución** | KAIFUKU (KAI-10), VITA (VIT-17) | **KAIFUKU/VITA evalúan** QoL y proponen eutanasia con IA; **MEMORIA ejecuta** el protocolo formal con consentimiento, sustancia controlada y disposición. Contrato: `EutanasiaPropuesta` → `EutanasiaEjecutada`. |
| **Fallecimiento en campo (primeras 24h)** | RESCUE (RES-06) | **RESCUE estabiliza o declara** deceso en campo con certificación básica; **MEMORIA asume** protocolo completo post-mortem (necropsia, disposición, baja). |
| **Cambio de estado a "Fallecido"** | UMA (UMA-18) | **MEMORIA es el ÚNICO motor autorizado** para enviar el comando de transición a UMA. UMA valida que el evento venga firmado por MEMORIA con PQC. |
| **Expediente judicial por fallecimiento sospechoso** | HOUSHI (HOU-03) | **MEMORIA detecta y dispara** bandera de investigación; **HOUSHI gestiona** el expediente judicial formal con la evidencia sellada. |
| **Disposición física del cadáver** | TENPO (TEN-06) | **MEMORIA certifica** el método y emite certificado ambiental; **TENPO ejecuta** físicamente la incineración/renderización/entierro. |
| **Memorial público vs. portal público** | OMOTE (OMO-04) | **MEMORIA gestiona** el memorial con controles de privacidad; **OMOTE publica** en portal aplicando Publication Firewall. |
| **Reclamo de seguro** | OMOTE (OMOTE-07), TSUNAGU (TSU-05) | **MEMORIA gestiona** el reclamo con evidencia; **OMOTE/TSUNAGU integran** con APIs de aseguradoras para pago. |
| **HC sellada vs. historia clínica activa** | VITA (VIT-01) | **VITA es dueño** de la HC activa; **MEMORIA ejecuta** el sellado inmutable vía KIZUSHI, convirtiendo la HC en solo-lectura. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml MEMORIA_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor MEMORIA — HAYATE (疾風) v2.0

package "Motor MEMORIA (Límites del Motor)" {
    rectangle "Certificación de Fallecimiento\n(Natural, Eutanasia, Sospechoso)" as Certificacion
    rectangle "Protocolo de Eutanasia Ética\n(Consentimiento + Sustancia Controlada)" as Eutanasia
    rectangle "Fallecimiento Sospechoso\n(Investigación + Necropsia)" as Sospechoso
    rectangle "Cadena de Custodia Post-Mortem\n(PQC + WORM)" as Custodia
    rectangle "Reclamo de Seguro de Vida\n(Smart Contracts)" as Seguro
    rectangle "Disposición Final Ambiental\n(Incineración/Renderización)" as Disposicion
    rectangle "Baja Oficial en Registros\n(SENASA/Stud Book/FEI)" as Baja
    rectangle "Cierre Legal del Tutor\n(Documentación exonerativa)" as CierreLegal
    rectangle "Conciliación Financiera" as Conciliacion
    rectangle "Notificación Sensible\n(Comunicación empática)" as Notificacion
    rectangle "Memorial Digital\n(ZKP + Publication Firewall)" as Memorial
    rectangle "Sellado Inmutable del Expediente\n(WORM + LTV)" as Sellado
    rectangle "Gestión de Restos y Cenizas\n(RFID/QR)" as Restos
}

package "Motores Externos (Fuera de MEMORIA)" {
    rectangle "UMA\n(Identidad + Estado Vital)" as UMA
    rectangle "VITA\n(HC + QoL + FHIR)" as VITA
    rectangle "KAIFUKU\n(Rehabilitación + QoL)" as KAIFUKU
    rectangle "RESCUE\n(Rescate en Campo)" as RESCUE
    rectangle "HOUSHI\n(Legal + Expedientes)" as HOUSHI
    rectangle "TENPO\n(Instalaciones + Disposición)" as TENPO
    rectangle "HITO\n(Actores + Consentimiento)" as HITO
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "KIZUSHI\n(Auditoría + WORM)" as KIZUSHI
    rectangle "TSUNAGU\n(APIs Aseguradoras)" as TSUNAGU
    rectangle "AI Platform\n(QoL Predictivo)" as AI
}

' Relaciones
VITA --> MEMORIA : "Propone eutanasia\n(QoL < 4)"
KAIFUKU --> MEMORIA : "Propone eutanasia\n(QoL persistente bajo)"
RESCUE --> MEMORIA : "Fallecimiento en campo\n(primeras 24h)"
MEMORIA --> UMA : "Ordena cambio de estado\na 'Fallecido' (ÚNICO autorizado)"
MEMORIA --> VITA : "Sella HC como\nsolo-lectura (WORM)"
MEMORIA --> HOUSHI : "Entrega evidencia\nsi es sospechoso"
MEMORIA --> TENPO : "Certifica disposición\nfinal del cadáver"
MEMORIA --> HITO : "Notifica a actores\ncon protocolo sensible"
MEMORIA --> OMOTE : "Publica memorial\ncon Publication Firewall"
MEMORIA --> KIZUSHI : "Sella expediente\ncon firma PQC + LTV"
MEMORIA --> TSUNAGU : "Reclama seguro\nvía APIs aseguradoras"
AI --> MEMORIA : "Predice QoL\npara fundamentar eutanasia"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml MEMORIA_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor MEMORIA (Fallecimiento y Post-Mortem) v2.0

entity "CertificadoDefuncion" as Certificado {
    * id: UUID
    --
    equino_id: UUID
    tipo: enum(Natural, Eutanasia, Sospechoso, Campo)
    fecha_hora: datetime
    causa: string (SNOMED-CT)
    descripcion: text
    veterinario_certificante: UUID
    testigos: JSONB (array de UUIDs)
    ubicacion: GeoJSON
    firma_pqc: JSONB (Ed25519 + ML-DSA)
    ltv_enabled: boolean
    vc_id: UUID (Verifiable Credential)
}

entity "ProtocoloEutanasia" as Eutanasia {
    * id: UUID
    --
    certificado_id: UUID
    qol_score_previo: integer (0-10)
    qol_ia_evaluacion: JSONB
    consentimiento_tutor: JSONB (firma PQC)
    sustancia_controlada: JSONB (nombre, mg, lote, doble_firma)
    libro_legal_entry: UUID
    testigo_presente: boolean
    testigo_id: UUID
    metodo: string
    disposicion_segura_cadaver: string
    firma_veterinario: JSONB (PQC)
}

entity "InvestigacionSospechosa" as Investigacion {
    * id: UUID
    --
    certificado_id: UUID
    bandera_investigacion: boolean
    bloqueo_disposicion: boolean
    motivo_sospecha: text
    perito_asignado: UUID
    fecha_apertura: datetime
    fecha_cierre: datetime
    estado: enum(EnInvestigacion, Cerrada, DerivadaJudicial)
    expediente_houshi_ref: UUID
}

entity "Necropsia" as Necropsia {
    * id: UUID
    --
    certificado_id: UUID
    solicitada_por: UUID
    laboratorio_patologico: UUID
    fecha_solicitud: datetime
    fecha_recepcion_muestra: datetime
    cadena_custodia: JSONB (hash encadenado PQC)
    muestra_tipo: enum(Completa, Parcial, Biopsias)
    reporte_url: string
    reporte_hash_sha512: string
    causa_muerte: string (SNOMED-CT)
    hallazgos: JSONB
    fecha_reporte: datetime
    firma_patologo: JSONB (PQC)
}

entity "DisposicionFinal" as Disposicion {
    * id: UUID
    --
    certificado_id: UUID
    metodo: enum(Incineracion, Renderizacion, EntierroAutorizado)
    empresa_prestataria: UUID
    fecha_ejecucion: datetime
    ubicacion: GeoJSON
    certificado_ambiental_url: string
    certificado_ambiental_hash: string
    trazabilidad_cenizas: JSONB (RFID/QR para familias)
    firma_pqc: JSONB
}

entity "BajaRegistro" as Baja {
    * id: UUID
    --
    certificado_id: UUID
    organismo: enum(SENASA, StudBook, FEI, UELN)
    fecha_solicitud: datetime
    tracking_id: string
    fecha_completada: datetime
    respuesta_organismo: JSONB
    estado: enum(Solicitada, EnProceso, Completada, Fallida, Rechazada)
}

entity "ReclamoSeguro" as Seguro {
    * id: UUID
    --
    certificado_id: UUID
    poliza_id: string
    aseguradora: UUID
    monto_reclamado: decimal
    moneda: string
    evidencia_adjunta: JSONB (certificado, necropsia, fotos)
    smart_contract_address: string
    estado: enum(Iniciado, EnRevision, Aprobado, Rechazado, Pagado)
    fecha_pago: datetime
}

entity "CierreLegalTutor" as CierreLegal {
    * id: UUID
    --
    certificado_id: UUID
    tutor_id: UUID
    documento_exonerativo_url: string
    documento_hash: string
    firma_tutor: JSONB (PQC)
    firma_santuario: JSONB (PQC)
    fecha_firma: datetime
}

entity "ConciliacionFinanciera" as Conciliacion {
    * id: UUID
    --
    certificado_id: UUID
    facturas_pendientes: JSONB
    facturas_saldadas: JSONB
    monto_total: decimal
    moneda: string
    estado: enum(Pendiente, Parcial, Saldada)
    fecha_cierre: datetime
}

entity "NotificacionSensible" as Notificacion {
    * id: UUID
    --
    certificado_id: UUID
    actor_id: UUID
    tipo_actor: enum(Tutor, Padrino, Donante, Equipo, AdoptanteAnterior)
    canal: enum(Llamada, Email, CartaFisica, VideoLlamada)
    programada_para: datetime
    ejecutada_por: UUID
    ejecutada_en: datetime
    respuesta_actor: JSONB
    plantilla_usada: string
}

entity "MemorialDigital" as Memorial {
    * id: UUID
    --
    certificado_id: UUID
    equino_id: UUID
    titulo: string
    historia_publica: text (Publication Firewall aplicada)
    fotos_publicas: string[] (sanitizadas)
    videos: string[]
    mensajes_duelo: JSONB (moderados)
    visibilidad: enum(Publico, Privado, SoloFamilia)
    zkp_consentimientos: JSONB
    fecha_creacion: datetime
    url_publica: string
}

entity "RestosCenizas" as Restos {
    * id: UUID
    --
    disposicion_id: UUID
    tipo: enum(Cenizas, Restos)
    identificador_rfif: string
    codigo_qr: string
    destinatario_familia: UUID
    ubicacion_actual: GeoJSON
    fecha_entrega: datetime
    firma_recibo: JSONB (PQC)
}

' Relaciones
Certificado ||--o| Eutanasia : "ejecuta"
Certificado ||--o| Investigacion : "dispara"
Certificado ||--o| Necropsia : "solicita"
Certificado ||--o| Disposicion : "autoriza"
Certificado ||--o{ Baja : "notifica"
Certificado ||--o| Seguro : "inicia"
Certificado ||--o| CierreLegal : "documenta"
Certificado ||--o| Conciliacion : "concilia"
Certificado ||--o{ Notificacion : "envía"
Certificado ||--o| Memorial : "crea"
Disposicion ||--o| Restos : "genera"
Investigacion --> HOUSHI : "deriva si judicial"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **CausaMuerteSNOMED** | code (string[18]), description (string), verified (boolean) | Código válido de SNOMED-CT Veterinary |
| **QoL_Evaluacion** | score (0-10), componentes (dolor, movilidad, apetito, hidratación, social), metodo (IA/Veterinario/Ambos), fecha | Score < 4 activa protocolo de eutanasia |
| **SustanciaControlada** | nombre, mg_administrados, lote, fabricante, doble_firma (2 UUIDs), libro_legal_entry | Trazabilidad exacta de miligramos |
| **CadenaCustodiaHash** | hash_anterior (SHA-512), hash_actual (SHA-512), timestamp (RFC 3161), actor_id | Encadenamiento inmutable |
| **FirmaHibridaPQC_LTV** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161), ltv_archive_ref | Validez 20+ años garantizada |
| **CertificadoAmbiental** | metodo_disposicion, empresa_id, fecha, numero_certificado, hash_documento | Cumple normativa ambiental local |
| **GeoJSON** | type (Point/Polygon), coordinates (lat, lng), accuracy (meters) | Coordenadas válidas |
| **ZKP_ConsentimientoMemorial** | proof (string), statement (string), timestamp | Prueba válida sin revelar identidad |
| **RFIDRestos** | rfid_code (string[16]), qr_code (string), tipo (Cenizas/Restos) | Código único global |

### 3.3. Agregados

**Aggregate Root: CertificadoDefuncion**
- Controla el ciclo de vida completo del fallecimiento de un equino.
- Valida que todas las entidades relacionadas (eutanasia, necropsia, disposición, baja) se completen antes del sellado.
- Emite eventos de dominio firmados con PQC y LTV.
- Es el único autorizado para ordenar a UMA el cambio de estado a "Fallecido".
- Garantiza que el expediente se selle en WORM solo después de conciliación financiera completa.

**Invariantes del Aggregate:**
1. Un certificado de defunción debe tener causa de muerte codificada en SNOMED-CT.
2. La eutanasia requiere consentimiento firmado con PQC del tutor y registro en libro legal de sustancia controlada.
3. Los fallecimientos sospechosos bloquean automáticamente la disposición hasta necropsia completada.
4. La baja en registros oficiales (SENASA/Stud Book) debe completarse antes del sellado del expediente.
5. El sellado inmutable del expediente requiere conciliación financiera completa.
6. Todo memorial público debe aplicar Publication Firewall y obtener consentimiento ZKP de los actores.
7. La disposición final debe tener certificado ambiental válido según jurisdicción.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: MEMORIA Engine API
  description: Motor de Fallecimiento y Post-Mortem con PQC, LTV, WORM y ZKP
  version: 2.0.0

paths:
  /api/v2/certificados-defuncion:
    post:
      summary: Registrar certificado de defunción (natural, eutanasia o sospechoso)
      operationId: registrarCertificado
      tags: [Certificado]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarCertificadoDTO'
      responses:
        '201':
          description: Certificado registrado con firma PQC + LTV
        '409':
          description: Equino ya tiene certificado de defunción

  /api/v2/eutanasias:
    post:
      summary: Ejecutar protocolo de eutanasia ética con consentimiento PQC
      operationId: ejecutarEutanasia
      tags: [Eutanasia]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EjecutarEutanasiaDTO'
      responses:
        '201':
          description: Eutanasia ejecutada con registro de sustancia controlada

  /api/v2/necropsias:
    post:
      summary: Solicitar necropsia con cadena de custodia PQC
      operationId: solicitarNecropsia
      tags: [Necropsia]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SolicitarNecropsiaDTO'
      responses:
        '201':
          description: Necropsia solicitada con cadena de custodia iniciada

  /api/v2/disposiciones-finales:
    post:
      summary: Registrar disposición final con certificado ambiental
      operationId: registrarDisposicion
      tags: [Disposicion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarDisposicionDTO'
      responses:
        '201':
          description: Disposición registrada con trazabilidad ambiental

  /api/v2/bajas-registro:
    post:
      summary: Solicitar baja oficial en SENASA/Stud Book/FEI
      operationId: solicitarBaja
      tags: [Baja]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SolicitarBajaDTO'
      responses:
        '201':
          description: Baja solicitada en organismo oficial

  /api/v2/reclamos-seguro:
    post:
      summary: Iniciar reclamo de seguro de vida con Smart Contract
      operationId: iniciarReclamoSeguro
      tags: [Seguro]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/IniciarReclamoDTO'
      responses:
        '201':
          description: Reclamo iniciado con Smart Contract desplegado

  /api/v2/memoriales:
    post:
      summary: Crear memorial digital con Publication Firewall y ZKP
      operationId: crearMemorial
      tags: [Memorial]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearMemorialDTO'
      responses:
        '201':
          description: Memorial creado con datos sensibles sanitizados

  /api/v2/expedientes/{id}/sellado:
    post:
      summary: Sellar expediente como inmutable (WORM + LTV)
      operationId: sellarExpediente
      tags: [Sellado]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SellarExpedienteDTO'
      responses:
        '200':
          description: Expediente sellado inmutablemente (solo lectura)

components:
  schemas:
    RegistrarCertificadoDTO:
      type: object
      required: [equino_id, tipo, causa, fecha_hora, veterinario_certificante, firma_pqc]
      properties:
        equino_id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [Natural, Eutanasia, Sospechoso, Campo]
        causa:
          type: string
          description: "Código SNOMED-CT"
        descripcion:
          type: string
        fecha_hora:
          type: string
          format: date-time
        veterinario_certificante:
          type: string
          format: uuid
        testigos:
          type: array
          items:
            type: string
            format: uuid
        ubicacion:
          type: object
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

    EjecutarEutanasiaDTO:
      type: object
      required: [certificado_id, qol_score_previo, consentimiento_tutor, sustancia_controlada, firma_veterinario]
      properties:
        certificado_id:
          type: string
          format: uuid
        qol_score_previo:
          type: integer
          minimum: 0
          maximum: 10
        qol_ia_evaluacion:
          type: object
        consentimiento_tutor:
          type: object
          properties:
            tutor_id:
              type: string
              format: uuid
            firma_pqc:
              type: object
        sustancia_controlada:
          type: object
          properties:
            nombre:
              type: string
            mg_administrados:
              type: number
            lote:
              type: string
            fabricante:
              type: string
            doble_firma:
              type: array
              items:
                type: string
                format: uuid
        metodo:
          type: string
        disposicion_segura_cadaver:
          type: string

    SolicitarNecropsiaDTO:
      type: object
      required: [certificado_id, laboratorio_patologico, motivo]
      properties:
        certificado_id:
          type: string
          format: uuid
        laboratorio_patologico:
          type: string
          format: uuid
        motivo:
          type: string
        muestra_tipo:
          type: string
          enum: [Completa, Parcial, Biopsias]

    RegistrarDisposicionDTO:
      type: object
      required: [certificado_id, metodo, empresa_prestataria, certificado_ambiental]
      properties:
        certificado_id:
          type: string
          format: uuid
        metodo:
          type: string
          enum: [Incineracion, Renderizacion, EntierroAutorizado]
        empresa_prestataria:
          type: string
          format: uuid
        certificado_ambiental:
          type: object
          properties:
            url:
              type: string
            hash_sha512:
              type: string
        trazabilidad_cenizas:
          type: object
          description: "RFID/QR para familias"

    IniciarReclamoDTO:
      type: object
      required: [certificado_id, poliza_id, aseguradora, monto_reclamado]
      properties:
        certificado_id:
          type: string
          format: uuid
        poliza_id:
          type: string
        aseguradora:
          type: string
          format: uuid
        monto_reclamado:
          type: number
        moneda:
          type: string
        evidencia_adjunta:
          type: array
          items:
            type: string
            format: uri

    CrearMemorialDTO:
      type: object
      required: [certificado_id, titulo, historia_publica, visibilidad]
      properties:
        certificado_id:
          type: string
          format: uuid
        titulo:
          type: string
        historia_publica:
          type: string
        fotos_publicas:
          type: array
          items:
            type: string
            format: uri
        visibilidad:
          type: string
          enum: [Publico, Privado, SoloFamilia]
        zkp_consentimientos:
          type: array
          items:
            type: string
            description: "ZKP proofs de consentimiento de actores"

    SellarExpedienteDTO:
      type: object
      required: [certificado_id, conciliacion_completa, todas_bajas_completadas]
      properties:
        certificado_id:
          type: string
          format: uuid
        conciliacion_completa:
          type: boolean
        todas_bajas_completadas:
          type: boolean
        firma_administrador:
          type: object
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **CertificadoDefuncionRegistrado** | `{certificado_id, equino_id, tipo, causa, fecha_hora}` | Registro de certificado | KIZUSHI, UMA (prepara cambio de estado), NOTIFY | SHA-512 + ML-DSA + LTV |
| **EutanasiaEjecutada** | `{eutanasia_id, certificado_id, sustancia_controlada, consentimiento_tutor}` | Protocolo de eutanasia completado | KIZUSHI, VITA (libro legal), NOTIFY, TENPO (disposición) | SHA-512 + ML-DSA + LTV |
| **FallecimientoSospechosoDeclarado** | `{investigacion_id, certificado_id, motivo, bloqueo_disposicion}` | Sospecha detectada | KIZUSHI, HOUSHI (expediente judicial), NOTIFY | SHA-512 + ML-DSA + LTV |
| **NecropsiaSolicitada** | `{necropsia_id, certificado_id, laboratorio, cadena_custodia}` | Solicitud de necropsia | KIZUSHI, Laboratorio, NOTIFY | SHA-512 + ML-DSA + LTV |
| **NecropsiaCompletada** | `{necropsia_id, causa_muerte, hallazgos, firma_patologo}` | Reporte patológico recibido | KIZUSHI, HOUSHI (si sospechoso), NOTIFY | SHA-512 + ML-DSA + LTV |
| **DisposicionFinalRegistrada** | `{disposicion_id, metodo, certificado_ambiental, trazabilidad_cenizas}` | Disposición ejecutada | KIZUSHI, TENPO, NOTIFY, OMOTE (transparencia) | SHA-512 + ML-DSA + LTV |
| **BajaRegistroCompletada** | `{baja_id, organismo, tracking_id, respuesta}` | Baja oficial confirmada | KIZUSHI, UMA (ejecuta cambio de estado), NOTIFY | SHA-512 + ML-DSA + LTV |
| **ReclamoSeguroIniciado** | `{seguro_id, poliza_id, monto, smart_contract_address}` | Reclamo iniciado | KIZUSHI, TSUNAGU (API aseguradora), NOTIFY | SHA-512 + ML-DSA + LTV |
| **CierreLegalTutorDocumentado** | `{cierre_id, tutor_id, documento_exonerativo}` | Documentación exonerativa firmada | KIZUSHI, HITO (actualiza permisos), NOTIFY | SHA-512 + ML-DSA + LTV |
| **ConciliacionFinancieraCompletada** | `{conciliacion_id, monto_total, estado}` | Todas las facturas saldadas | KIZUSHI, OMOTE (contabilidad) | SHA-512 + ML-DSA + LTV |
| **NotificacionSensibleEnviada** | `{notificacion_id, actor_id, tipo_actor, canal}` | Notificación ejecutada | KIZUSHI, NOTIFY (seguimiento) | SHA-512 + ML-DSA + LTV |
| **MemorialDigitalCreado** | `{memorial_id, equino_id, visibilidad, zkp_consentimientos}` | Memorial publicado | KIZUSHI, OMOTE (publicación), NOTIFY | SHA-512 + ML-DSA + LTV |
| **ExpedienteSellado** | `{certificado_id, worm_ref, ltv_archive_ref, hash_final}` | Sellado inmutable ejecutado | KIZUSHI (archivo permanente), UMA (cambio de estado) | SHA-512 + ML-DSA + LTV |
| **EstadoVitalCambiadoAFallecido** | `{equino_id, certificado_id, fecha_cambio}` | UMA ejecuta cambio de estado | KIZUSHI, todos los motores de dominio | SHA-512 + ML-DSA + LTV |
| **RestosEntregadosFamilia** | `{restos_id, destinatario_familia, firma_recibo}` | Cenizas/restos entregados | KIZUSHI, NOTIFY | SHA-512 + ML-DSA + LTV |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml MEMORIA_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor MEMORIA v2.0

actor Veterinario
participant "MEMORIA Service" as MEMORIA
participant "AI Platform\n(QoL Predictivo)" as AI
participant "Confidential Computing\n(Datos Forenses)" as Enclave
participant "Crypto Module\n(Agile + PQC + LTV)" as Crypto
participant "Event Store\n(KIZUSHI WORM)" as KIZUSHI
participant "Smart Contract\n(Seguro)" as SC
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY
participant "UMA Service" as UMA

Veterinario -> MEMORIA : 1. POST /certificados-defuncion\n(RegistrarCertificadoDTO)
MEMORIA -> AI : 2. Consulta QoL histórico\n(para eutanasia)
AI --> MEMORIA : 3. QoL promedio: 3.2/10\n(Últimos 14 días)
MEMORIA -> Enclave : 4. Procesa datos forenses\n(confidential computing)
Enclave --> MEMORIA : 5. Datos procesados\n(sin exposición)
MEMORIA -> Crypto : 6. Firma certificado\n(Ed25519 + ML-DSA + LTV)
Crypto --> MEMORIA : 7. Firma híbrida PQC\ncon LTV activado
MEMORIA -> KIZUSHI : 8. Persiste evento\n(CertificadoDefuncionRegistrado)\ncon LTV
KIZUSHI -> KIZUSHI : 9. Sella con hash\n(SHA-512 encadenado + WORM)
MEMORIA -> MQ : 10. Publica evento
MQ -> NOTIFY : 11. Notificación sensible\na actores (protocolo empático)
MQ -> UMA : 12. Prepara cambio de estado\n(pendiente de sellado)
MEMORIA --> Veterinario : 13. Response 201\n(Certificado registrado)

Veterinario -> MEMORIA : 14. POST /eutanasias\n(EjecutarEutanasiaDTO)
MEMORIA -> MEMORIA : 15. Valida consentimiento PQC\ndel tutor
MEMORIA -> Crypto : 16. Firma eutanasia\n(PQC + LTV)
Crypto --> MEMORIA : 17. Firma válida
MEMORIA -> KIZUSHI : 18. Persiste evento\n(EutanasiaEjecutada)
MEMORIA -> MQ : 19. Publica evento
MQ -> SC : 20. Inicia reclamo seguro\n(Smart Contract)
MQ -> NOTIFY : 21. Notifica a familia\n(protocolo sensible)
MEMORIA --> Veterinario : 22. Response 201\n(Eutanasia registrada)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Certificado de Defunción

```plantuml
@startuml MEMORIA_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Certificado de Defunción (MEMORIA) v2.0

[*] --> CertificadoRegistrado : "Veterinario certifica fallecimiento\n(firma PQC + LTV)"

CertificadoRegistrado --> EvaluacionTipo : "Clasificación del tipo\n(Natural/Eutanasia/Sospechoso)"

EvaluacionTipo --> EutanasiaEjecutada : "Eutanasia ética\n(consentimiento + sustancia)"
EvaluacionTipo --> InvestigacionIniciada : "Sospechoso\n(bloqueo de disposición)"
EvaluacionTipo --> NecropsiaOpcional : "Natural\n(necropsia opcional)"

InvestigacionIniciada --> NecropsiaObligatoria : "Necropsia obligatoria\n(cadena de custodia PQC)"
NecropsiaObligatoria --> DerivadoJudicial : "Hallazgos sospechosos\n(HOUSHI asume)"
NecropsiaObligatoria --> DisposicionAutorizada : "Causa natural confirmada"

DerivadoJudicial --> [*] : "HOUSHI gestiona\nexpediente judicial"

EutanasiaEjecutada --> DisposicionAutorizada : "Sustancia controlada registrada\n(libro legal)"
NecropsiaOpcional --> DisposicionAutorizada : "Necropsia completada\n(o declinada por tutor)"

DisposicionAutorizada --> DisposicionEjecutada : "Incineración/Renderización/Entierro\n(certificado ambiental)"

DisposicionEjecutada --> BajasSolicitadas : "Bajas en SENASA/Stud Book/FEI\nsolicitadas"

BajasSolicitadas --> BajasCompletadas : "Todas las bajas\nconfirmadas"

BajasCompletadas --> ReclamoSeguroIniciado : "Reclamo de seguro\n(Smart Contract)"
BajasCompletadas --> CierreLegalTutor : "Documentación exonerativa\nfirmada por tutor"

ReclamoSeguroIniciado --> ConciliacionFinanciera : "Seguro pagado\n(o rechazado)"
CierreLegalTutor --> ConciliacionFinanciera : "Tutor exonerado"

ConciliacionFinanciera --> NotificacionesSensibles : "Comunicación empática\na todos los actores"

NotificacionesSensibles --> MemorialCreado : "Memorial digital\n(Publication Firewall + ZKP)"

MemorialCreado --> ExpedienteSellado : "Sellado inmutable\n(WORM + LTV + PQC)"

ExpedienteSellado --> EstadoFallecidoUMA : "UMA cambia estado\na 'Fallecido' (ÚNICO autorizado)"

EstadoFallecidoUMA --> [*] : "Expediente archivado\n(solo lectura permanente)"

note right of CertificadoRegistrado
  Firma híbrida PQC
  Long-Term Validation (LTV)
  RFC 3126
end note

note right of EutanasiaEjecutada
  Consentimiento tutor PQC
  Sustancia controlada
  Libro legal actualizado
  Testigo presente
end note

note right of InvestigacionIniciada
  Bloqueo automático
  de disposición
  hasta necropsia
end note

note right of DisposicionEjecutada
  Certificado ambiental
  Trazabilidad de cenizas
  RFID/QR para familias
end note

note right of ExpedienteSellado
  WORM Storage
  Inmutable salvo orden judicial
  Validez legal 20+ años
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **CertificadoRegistrado** | EvaluacionTipo | TipoClasificado | Causa de muerte codificada en SNOMED-CT | Ed25519 + ML-DSA + LTV |
| **EvaluacionTipo** | EutanasiaEjecutada | EutanasiaElegida | QoL < 4, consentimiento tutor firmado, sustancia disponible | Ed25519 + ML-DSA + LTV |
| **EvaluacionTipo** | InvestigacionIniciada | SospechaDetectada | Indicios de maltrato, enfermedad no natural, denuncia | Ed25519 + ML-DSA + LTV |
| **EvaluacionTipo** | NecropsiaOpcional | NaturalConfirmado | Causa natural clara, tutor acepta o declina necropsia | Ed25519 + ML-DSA + LTV |
| **InvestigacionIniciada** | NecropsiaObligatoria | NecropsiaProgramada | Perito asignado, laboratorio confirmado | Ed25519 + ML-DSA + LTV |
| **NecropsiaObligatoria** | DerivadoJudicial | HallazgosSospechosos | Patólogo detecta indicios de maltrato/enfermedad no natural | Ed25519 + ML-DSA + LTV |
| **NecropsiaObligatoria** | DisposicionAutorizada | CausaNaturalConfirmada | Reporte patológico confirma causa natural | Ed25519 + ML-DSA + LTV |
| **EutanasiaEjecutada** | DisposicionAutorizada | SustanciaRegistrada | Libro legal actualizado, doble firma verificada | Ed25519 + ML-DSA + LTV |
| **NecropsiaOpcional** | DisposicionAutorizada | NecropsiaCompletada | Reporte patológico recibido (o declinación documentada) | Ed25519 + ML-DSA + LTV |
| **DisposicionAutorizada** | DisposicionEjecutada | DisposicionCompletada | Certificado ambiental válido, método ejecutado | Ed25519 + ML-DSA + LTV |
| **DisposicionEjecutada** | BajasSolicitadas | BajasIniciadas | Solicitudes enviadas a SENASA/Stud Book/FEI | Ed25519 + ML-DSA + LTV |
| **BajasSolicitadas** | BajasCompletadas | TodasBajasConfirmadas | Respuestas positivas de todos los organismos | Ed25519 + ML-DSA + LTV |
| **BajasCompletadas** | ReclamoSeguroIniciado | PolizaActivaDetectada | Equino tenía póliza de seguro vigente | Ed25519 + ML-DSA + LTV |
| **BajasCompletadas** | CierreLegalTutor | TutorIdentificado | Tutor legal identificado y contactable | Ed25519 + ML-DSA + LTV |
| **ReclamoSeguroIniciado** | ConciliacionFinanciera | SeguroResuelto | Aseguradora aprueba/rechaza reclamo | Ed25519 + ML-DSA + LTV |
| **CierreLegalTutor** | ConciliacionFinanciera | TutorExonerado | Documento exonerativo firmado por tutor | Ed25519 + ML-DSA + LTV |
| **ConciliacionFinanciera** | NotificacionesSensibles | FinanzasSaldadas | Todas las facturas pagadas, conciliación completa | Ed25519 + ML-DSA + LTV |
| **NotificacionesSensibles** | MemorialCreado | ActoresNotificados | Todas las notificaciones ejecutadas según protocolo | Ed25519 + ML-DSA + LTV |
| **MemorialCreado** | ExpedienteSellado | MemorialPublicado | Publication Firewall aplicada, ZKP consentimientos válidos | Ed25519 + ML-DSA + LTV |
| **ExpedienteSellado** | EstadoFallecidoUMA | SelladoConfirmado | WORM confirmado, LTV archive ref generado | Ed25519 + ML-DSA + LTV |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición EvaluacionTipo -> EutanasiaEjecutada con IA QoL
interface TransicionEutanasiaContext {
  qolHistorico: Array<{
    fecha: datetime;
    score: number; // 0-10
    componentes: {
      dolor: number;
      movilidad: number;
      apetito: number;
      hidratacion: number;
      social: number;
    };
    evaluado_por: 'IA' | 'Veterinario' | 'Ambos';
  }>;
  consentimientoTutor: {
    tutor_id: UUID;
    firmado: boolean;
    fecha: datetime;
    firma_pqc: {
      clasica: string;
      pqc: string;
      timestamp: string;
      ltv_enabled: boolean;
    };
  };
  sustanciaControlada: {
    nombre: string;
    mg_disponibles: number;
    mg_requeridos: number;
    lote: string;
    doble_firma: [UUID, UUID];
    libro_legal_entry: UUID;
  };
  veterinario: {
    id: UUID;
    matricula: string;
    certificacion_eutanasia: boolean;
  };
  testigo: {
    presente: boolean;
    id: UUID;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
    ltv_enabled: boolean;
  };
}

function puedeEjecutarEutanasia(equino: Equino, contexto: TransicionEutanasiaContext): boolean {
  // Guarda 1: QoL promedio debe ser < 4 en últimos 14 días
  const qolPromedio = contexto.qolHistorico
    .filter(q => q.fecha >= Date.now() - 14 * 24 * 60 * 60 * 1000)
    .reduce((sum, q) => sum + q.score, 0) / contexto.qolHistorico.length;
  
  if (qolPromedio >= 4) {
    return false;
  }
  
  // Guarda 2: QoL debe ser evaluado por IA + Veterinario (doble validación)
  const evaluacionesAmbas = contexto.qolHistorico.filter(
    q => q.evaluado_por === 'Ambos'
  ).length;
  
  if (evaluacionesAmbas === 0) {
    return false;
  }
  
  // Guarda 3: Consentimiento del tutor debe estar firmado con PQC + LTV
  if (!contexto.consentimientoTutor.firmado) {
    return false;
  }
  
  if (!contexto.consentimientoTutor.firma_pqc?.clasica || 
      !contexto.consentimientoTutor.firma_pqc?.pqc) {
    return false;
  }
  
  if (!contexto.consentimientoTutor.firma_pqc?.ltv_enabled) {
    return false; // LTV obligatorio para documentos legales
  }
  
  // Guarda 4: Sustancia controlada debe estar disponible y registrada
  if (contexto.sustanciaControlada.mg_disponibles < contexto.sustanciaControlada.mg_requeridos) {
    return false;
  }
  
  if (!contexto.sustanciaControlada.doble_firma[0] || 
      !contexto.sustanciaControlada.doble_firma[1]) {
    return false;
  }
  
  // Guarda 5: Veterinario debe estar matriculado y certificado para eutanasia
  if (!contexto.veterinario.matricula || !contexto.veterinario.certificacion_eutanasia) {
    return false;
  }
  
  // Guarda 6: Testigo debe estar presente
  if (!contexto.testigo.presente) {
    return false;
  }
  
  // Guarda 7: Firma PQC válida con LTV requerida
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
@startuml MEMORIA_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración MEMORIA ↔ SHUGO IAM v2.0

package "HAYATE - MEMORIA Engine" {
    rectangle "MEMORIA Service" as MEMORIA
    rectangle "Certificado Aggregate" as Certificado
    rectangle "Confidential Computing\n(Datos Forenses Sensibles)" as Enclave
    rectangle "ZKP Module\n(Privacidad Memorial)" as ZKP
    rectangle "Crypto Module\n(Agile + PQC + LTV)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
MEMORIA --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> MEMORIA : "2. Token válido + claims"

' Flujo de autorización (altamente restringido)
MEMORIA --> TORII : "3. Evalúa permiso\n(ej: 'fallecimiento:certificar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: veterinario → equino)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> MEMORIA : "6. Decisión de acceso"

' Flujo de acceso para tutor (notificación sensible)
MEMORIA --> TORII : "7. Solicita acceso JIT\ntutor para notificación"
TORII --> KIZUNA : "8. Evalúa aprobación\n(Coordinador)"
KIZUNA --> TORII : "9. Aprobado (temporal)"
TORII --> MEMORIA : "10. Acceso JIT otorgado\n(2h para ver memorial)"

' Flujo de ZKP para memorial
MEMORIA --> ZKP : "11. Genera ZKP\nde consentimiento actores"
ZKP --> ZKP : "12. Prueba identidad\nsin revelar datos"
ZKP --> MEMORIA : "13. ZKP válido\n(privacidad preservada)"

' Flujo de firma PQC + LTV
MEMORIA --> Crypto : "14. Solicita firma\nhíbrida PQC + LTV"
Crypto --> Crypto : "15. Firma con\nEd25519 + ML-DSA\n+ LTV archive"
Crypto --> MEMORIA : "16. Firma híbrida con LTV"

' Registro de eventos de auditoría (WORM)
MEMORIA --> KIZUSHI : "17. Log de acción\n(veterinario + equino\n+ certificado + firma PQC + LTV)"
KIZUSHI --> KIZUSHI : "18. Almacena en WORM\n(inmutable permanente)"

@enduml
```

### 6.2. Roles y Permisos en MEMORIA

| Rol SHUGO | Permisos en MEMORIA | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Veterinario_Certificante** | Emitir certificados de defunción, ejecutar eutanasias, solicitar necropsias | Tenant propio | OIDC + ReBAC + PQC |
| **Patologo_Forense** | Realizar necropsias, emitir reportes patológicos | Casos asignados | OIDC + Confidential Computing |
| **Coordinador_Memoria** | Gestionar protocolo completo de fallecimiento, notificaciones, memoriales | Tenant propio | OIDC + ABAC |
| **Tutor_Legal** | Consentimiento de eutanasia, recepción de notificaciones, acceso a memorial | Solo equinos propios | OIDC + JIT + ZKP |
| **Familia_Afectada** | Acceso a memorial, recepción de cenizas/restos | Solo equinos relacionados | OIDC + JIT + ZKP |
| **Aseguradora** | Acceso a evidencia para reclamos de seguro | Casos con póliza activa | OIDC + Smart Contracts |
| **Auditor_Forense** | Lectura completa de expedientes sellados (logs de auditoría) | Global | OIDC + WORM |
| **SENASA** | Lectura de certificados de defunción y bajas | Todos los tenants (regulatorio) | OIDC + ABAC |
| **Poder_Judicial** | Acceso a expedientes de fallecimientos sospechosos | Casos asignados | OIDC + Legal Hold |
| **Staff_Apoyo** | Logística de disposición, entrega de cenizas | Tenant propio | OIDC + ABAC |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.fallecimiento:certificar`, `hayate.fallecimiento:eutanasia`, `hayate.memorial:crear`, `hayate.expediente:sellar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `veterinario:tipo:id → equino:tipo:id` con relación `puede_certificar_fallecimiento`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_expediente != 'Sellado' OR rol == 'Auditor_Forense'`

**Acceso JIT para Tutores:**
- Workflow: Solicitud → Aprobación (Coordinador Memoria) → Acceso temporal (2h) → Expiración automática
- Audit: Todo acceso JIT se registra en KIZUSHI con firma PQC + LTV

**Confidential Computing:**
- Enclave: AWS Nitro Enclaves o Intel TDX
- Datos: Reportes de necropsias, investigaciones sospechosas, datos forenses
- Acceso: Solo MEMORIA Service y patólogos autorizados pueden acceder al enclave

**Long-Term Validation (LTV):**
- Estándar: RFC 3126
- Implementación: Archivos de validación a largo plazo en almacenamiento separado
- Período: 20+ años de validez criptográfica garantizada
- Actualización: Renovación periódica de certificados de validación

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas de memoriales, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **WORM Storage** | Almacenamiento inmutable | AWS S3 Object Lock, Azure Immutable Storage |
| **LTV Archives** | Archivos de validación a largo plazo | Almacenamiento separado con redundancia geográfica |
| **Confidential Computing** | Enclaves seguros | AWS Nitro Enclaves, Intel TDX para datos forenses |
| **Caché** | Multi-layer caching | Redis para sesiones y read models frecuentes |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |
| **Smart Contracts** | Blockchain Layer 2 | Polygon para reclamos de seguro (bajo costo, alta velocidad) |
| **ZKP Generation** | Off-chain computation | Generación de ZKP en cliente para memoriales, verificación en servidor |
| **Notificaciones Sensibles** | Multi-canal con templates | Email, SMS, llamada telefónica, carta física |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura certificado)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (firma PQC + LTV)** | < 100ms | Application metrics |
| **Latencia Smart Contract (seguro)** | < 30s (confirmación blockchain) | Blockchain metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **WORM write latency** | < 500ms | Storage metrics |
| **LTV archive retrieval** | < 2s | Archive metrics |
| **Notificación sensible** | < 5min desde evento | NOTIFY metrics |
| **ZKP generation (cliente)** | < 5s | Client metrics |
| **Sellado de expediente** | < 10s (WORM + LTV) | Application metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Certificados de defunción/año** | 500 | 25,000 | Capacidad operativa |
| **Eutanasias/año** | 200 | 10,000 | Requiere protocolo ético completo |
| **Necropsias/año** | 100 | 5,000 | Costo de laboratorio patológico |
| **Memoriales activos** | 1,000 | 50,000 | Almacenamiento de fotos/videos |
| **Smart Contracts de seguro/año** | 100 | 5,000 | Costo de transacciones blockchain |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |
| **ZKP generations por hora** | 100 | 5,000 | Costo computacional |
| **Notificaciones sensibles/día** | 200 | 10,000 | Prevención de fatiga |
| **WORM storage por tenant** | 10 TB | 500 TB | Almacenamiento inmutable |

---

## 8. ADRs del Motor

### 8.1. ADR-MEM-001: Long-Term Validation (LTV) para Validez Legal 20+ Años

- **Estado**: Aceptado
- **Contexto**: Los certificados de defunción y documentos legales deben mantener validez criptográfica por al menos 20 años, más allá de la vida útil de los algoritmos actuales
- **Decisión**: Implementar LTV (RFC 3126) con archivos de validación a largo plazo almacenados en infraestructura separada con redundancia geográfica
- **Consecuencias**:
  - ✅ Validez legal garantizada por 20+ años
  - ✅ Resistencia a ruptura de algoritmos criptográficos
  - ✅ Cumplimiento de normativas de documentos legales a largo plazo
  - ⚠️ Costo adicional de almacenamiento LTV
  - ⚠️ Complejidad de gestión de archivos de validación
  - ⚠️ Requiere renovación periódica de certificados de validación

### 8.2. ADR-MEM-002: WORM Storage para Inmutabilidad Absoluta del Expediente

- **Estado**: Aceptado
- **Contexto**: Los expedientes de fallecimiento deben ser inmutables para garantizar integridad legal y forense
- **Decisión**: Almacenar expedientes sellados en WORM (Write Once, Read Many) storage con bloqueo de modificación/eliminación
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de almacenamiento
  - ✅ Cumplimiento de normativas de retención legal
  - ✅ Prevención de alteración fraudulenta de expedientes
  - ⚠️ No se pueden corregir errores (solo agregar anotaciones)
  - ⚠️ Costo de almacenamiento WORM (más alto que storage estándar)
  - ⚠️ Requiere proceso de retención bien definido

### 8.3. ADR-MEM-003: Confidential Computing para Datos Forenses Sensibles

- **Estado**: Aceptado
- **Contexto**: Los reportes de necropsias y datos de investigaciones sospechosas son extremadamente sensibles y pueden ser objetivo de manipulación
- **Decisión**: Procesar datos forenses en enclaves seguros (AWS Nitro, Intel TDX) donde ni el cloud provider puede acceder
- **Consecuencias**:
  - ✅ Protección máxima de datos forenses
  - ✅ Integridad de investigaciones sospechosas
  - ✅ Cumplimiento de normativas de evidencia legal
  - ⚠️ Costo adicional de infraestructura de enclaves
  - ⚠️ Complejidad de desarrollo en enclaves
  - ⚠️ Limitaciones de rendimiento en enclaves

### 8.4. ADR-MEM-004: ZKP para Privacidad en Memoriales Públicos

- **Estado**: Aceptado
- **Contexto**: Los memoriales públicos deben respetar la privacidad de los actores involucrados (tutores, denunciantes, familia)
- **Decisión**: Implementar Zero-Knowledge Proofs (zk-STARKs) para que los actores prueben consentimiento sin revelar identidad en memoriales públicos
- **Consecuencias**:
  - ✅ Privacidad real de actores en memoriales públicos
  - ✅ Cumplimiento GDPR/Ley 25.326 nativo
  - ✅ Respeto al proceso de duelo
  - ⚠️ Complejidad criptográfica alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 8.5. ADR-MEM-005: Smart Contracts para Reclamos de Seguro de Vida

- **Estado**: Aceptado
- **Contexto**: Los reclamos de seguro de vida equina suelen ser lentos y burocráticos; se necesita automatización
- **Decisión**: Implementar Smart Contracts en blockchain (Polygon) para gestionar reclamos de seguro con ejecución automática de pagos ante evidencia verificada
- **Consecuencias**:
  - ✅ Reclamos procesados en horas en lugar de semanas
  - ✅ Transparencia total del proceso de reclamo
  - ✅ Reducción de fraude en reclamos
  - ⚠️ Complejidad de implementación de Smart Contracts
  - ⚠️ Costo de transacciones blockchain (mitigado con Layer 2)
  - ⚠️ Requiere integración con APIs de aseguradoras

### 8.6. ADR-MEM-006: Trazabilidad Ambiental de Disposición Final con Certificación

- **Estado**: Aceptado
- **Contexto**: La disposición de cadáveres equinos está regulada ambientalmente; se necesita trazabilidad completa y certificación
- **Decisión**: Implementar trazabilidad de disposición final con certificado ambiental firmado con PQC, incluyendo trazabilidad de cenizas/restos con RFID/QR para familias
- **Consecuencias**:
  - ✅ Cumplimiento de normativas ambientales
  - ✅ Trazabilidad completa de cenizas para familias
  - ✅ Prevención de disposición ilegal
  - ⚠️ Requiere integración con empresas de disposición certificadas
  - ⚠️ Costo de certificación ambiental
  - ⚠️ Gestión de RFID/QR para trazabilidad de restos

### 8.7. ADR-MEM-007: Protocolo de Notificación Sensible con IA Empática

- **Estado**: Aceptado
- **Contexto**: La notificación de fallecimiento a tutores, padrinos y familia es emocionalmente delicada; requiere protocolo empático
- **Decisión**: Implementar protocolo de notificación sensible con templates empáticos, canales múltiples (llamada, email, carta física), timing cuidadoso y seguimiento de respuesta emocional
- **Consecuencias**:
  - ✅ Comunicación respetuosa y empática
  - ✅ Reducción de trauma en actores afectados
  - ✅ Seguimiento de bienestar emocional de actores
  - ⚠️ Requiere capacitación de staff en comunicación sensible
  - ⚠️ Complejidad de gestión de múltiples canales
  - ⚠️ Timing crítico (no notificar en horarios inapropiados)

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 08 README** | `08_EPIC_Fallecimiento_y_Post_Mortem/00_README.md` | Índice del EPIC |
| **Domain Model** | `08_EPIC_Fallecimiento_y_Post_Mortem/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Death and Euthanasia Protocol** | `08_EPIC_Fallecimiento_y_Post_Mortem/02_MEM_Death_and_Euthanasia_Protocol.md` | Protocolo de fallecimiento y eutanasia |
| **Business Rules** | `08_EPIC_Fallecimiento_y_Post_Mortem/03_Business_Rules_Catalog.md` | Reglas BR-MEM-XXX |
| **Legal and Environmental Disposal Standards** | `08_EPIC_Fallecimiento_y_Post_Mortem/04_Legal_and_Environmental_Disposal_Standards.md` | Estándares legales y ambientales |
| **Data Dictionary** | `08_EPIC_Fallecimiento_y_Post_Mortem/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `08_EPIC_Fallecimiento_y_Post_Mortem/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Insurance and Claims Workflow** | `08_EPIC_Fallecimiento_y_Post_Mortem/11_Insurance_and_Claims_Workflow.md` | Flujo de reclamos de seguros |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor MEMORIA

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **MEM-01** | Registrar Fallecimiento Natural con Certificación Veterinaria | 🔴 Sí | PQC, LTV, WORM, SNOMED-CT |
| **MEM-02** | Gestionar Protocolo de Eutanasia Ética y Regulado | 🔴 Sí | PQC, Libro Legal, IA QoL, Smart Contracts |
| **MEM-03** | Gestionar Fallecimiento Inesperado o Sospechoso | 🔴 Sí | Legal Hold, Cadena de Custodia PQC, Confidential Computing |
| **MEM-04** | Solicitar y Gestionar Necropsia con Cadena de Custodia | 🔴 Sí | PQC, WORM, LTV, Laboratorio API |
| **MEM-05** | Gestionar Reclamo de Seguro de Vida por Fallecimiento | 🔴 Sí | Smart Contracts, APIs Aseguradoras |
| **MEM-06** | Gestionar Disposición Final del Cadáver con Trazabilidad Ambiental | 🔴 Sí | Certificados Ambientales PQC, RFID/QR |
| **MEM-07** | Ejecutar Baja Oficial en Registros (SENASA / Stud Book) | 🔴 Sí | APIs Oficiales, DIDs |
| **MEM-08** | Gestionar Cierre de Responsabilidades Legales del Tutor | 🔴 Sí | Smart Contracts, PQC |
| **MEM-09** | Conciliar y Cerrar Aspectos Financieros del Expediente | 🟡 Fase 2 | ERP Integration |
| **MEM-10** | Ejecutar Protocolo de Notificación Sensible a Actores | 🔴 Sí | Multi-canal, Templates Empáticos, IA Empática |
| **MEM-11** | Crear y Gestionar Memorial Digital con Controles de Privacidad | 🟡 Fase 2 | Publication Firewall, ZKP |
| **MEM-12** | Preservar y Sellar Historia Clínica como Archivo Histórico Inmutable | 🔴 Sí | WORM, LTV, PQC |

### 9.3. Motores Relacionados

| Motor | Relación con MEMORIA | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **UMA** | Recibe orden de cambio de estado a "Fallecido" (ÚNICO autorizado) | Event (EstadoVitalCambiadoAFallecido) | DIDs |
| **VITA** | Entrega HC para sellado; recibe propuesta de eutanasia | Event (EutanasiaPropuesta → EutanasiaEjecutada) | FHIR, QoL |
| **KAIFUKU** | Propone eutanasia por QoL bajo persistente | Event (EutanasiaPropuesta) | IA QoL |
| **RESCUE** | Notifica fallecimiento en campo (primeras 24h) | Event (FallecimientoEnCampo) | Edge AI |
| **HOUSHI** | Recibe evidencia de fallecimientos sospechosos | API REST (POST /evidencia) | Legal Hold, PQC |
| **TENPO** | Ejecuta disposición física del cadáver | API REST (POST /disposiciones) | IoT, Certificados Ambientales |
| **HITO** | Gestiona identidad de tutores y actores para notificaciones | SHUGO IAM (OIDC) | JIT Access, ZKP |
| **OMOTE** | Publica memoriales con Publication Firewall | API REST (POST /memoriales) | ZKP |
| **KIZUSHI** | Sella todos los eventos de MEMORIA en WORM con LTV | Event Sourcing (hash encadenado + LTV) | SHA-512, ML-DSA, LTV |
| **TSUNAGU** | Integra con APIs de aseguradoras para reclamos | API REST (Aseguradoras) | Smart Contracts |
| **AI Platform** | Predice QoL para fundamentar decisiones de eutanasia | gRPC / Event-driven | ML Predictivo, QoL |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor MEMORIA |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Long-Term Validation (LTV RFC 3126) para validez legal 20+ años, WORM Storage para inmutabilidad absoluta, Confidential Computing para datos forenses sensibles, Zero-Knowledge Proofs para privacidad en memoriales, Smart Contracts para reclamos de seguro de vida, trazabilidad ambiental de disposición final con certificación PQC y RFID/QR para cenizas, IA de QoL para fundamentar decisiones de eutanasia ética, protocolo de notificación sensible con IA empática, integración con APIs de SENASA/Stud Book/FEI para baja oficial, gestión de restos y cenizas. Actualización de API a v2, nuevos eventos de dominio (15 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`08_EPIC_Fallecimiento_y_Post_Mortem/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`08_EPIC_Fallecimiento_y_Post_Mortem/03_Business_Rules_Catalog.md`)
- **Anexo C:** Protocolo de fallecimiento y eutanasia (`08_EPIC_Fallecimiento_y_Post_Mortem/02_MEM_Death_and_Euthanasia_Protocol.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos y LTV (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estándares legales y ambientales de disposición (`08_EPIC_Fallecimiento_y_Post_Mortem/04_Legal_and_Environmental_Disposal_Standards.md`)
- **Anexo H:** Flujo de reclamos de seguros (`08_EPIC_Fallecimiento_y_Post_Mortem/11_Insurance_and_Claims_Workflow.md`)
- **Anexo I:** RFC 3126 - Long-Term Validation (`https://tools.ietf.org/html/rfc3126`)

---

<div align="center">
<i>MEMORIA — "Memoria" — El cierre digno e inmutable del ciclo de vida en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>