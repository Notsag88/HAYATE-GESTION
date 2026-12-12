# HOUSHI Engine Architecture — Motor Legal y de Expedientes Judiciales

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** HOUSHI (法司) — Jurista / Maestro de la Ley  
> **EPIC:** 11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, abogados, fiscales, auditores técnicos, criptográficos y de compliance legal  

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

### 1.1. ¿Qué es el Motor HOUSHI?

**HOUSHI (法司)** es el motor de **Marco Legal, Denuncias y Expedientes Judiciales** de HAYATE. Es el **guardián legal del sistema** que gestiona todo el ciclo de vida de las denuncias por maltrato animal, expedientes judiciales, medidas cautelares, peritajes forenses, sanciones y registro de inhabilitados para tenencia. HOUSHI incorpora tecnologías de vanguardia como **Zero-Knowledge Proofs (zk-STARKs) para anonimato absoluto de denunciantes**, **Confidential Computing para expedientes sensibles**, **criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV)** para validez legal de 20+ años, **WORM Storage para inmutabilidad de expedientes**, **Smart Contracts para medidas cautelares automatizadas**, **Machine Learning para detección de patrones de maltrato**, **Legal Hold automático** para casos activos, **Publication Firewall para estadísticas públicas** y **integración con APIs judiciales y SENASA**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Radicación de Denuncias Formales** | Denuncias administrativas, penales, civiles con carátula y organismo | 🔴 Crítica | ZKP, PQC, WORM |
| **Gestión de Expedientes Judiciales** | Estado procesal completo (instrucción → juicio → sentencia) | 🔴 Crítica | Event Sourcing, Legal Hold |
| **Denuncias Múltiples ante Diferentes Organismos** | Coordinación sin duplicación (SENASA, justicia, municipio) | 🔴 Crítica | Workflow engine |
| **Medidas Cautelares y Restrictivas** | Secuestro, prohibición de enajenar, perímetros de exclusión | 🔴 Crítica | Smart Contracts, PQC |
| **Audiencias, Notificaciones y Actuaciones** | Agenda, plazos procesales, alertas de vencimiento | 🔴 Crítica | Automated workflows |
| **Representación Legal y Poderes** | Abogado asignado, honorarios, poderes otorgados | 🟡 Alta | Document management |
| **Consolidación de Pruebas y Peritajes** | Cadena de custodia judicial, índice de pruebas | 🔴 Crítica | PQC, WORM, LTV |
| **Reparación del Daño e Indemnizaciones** | Daños y perjuicios, gastos veterinarios, daño moral | 🔴 Crítica | Smart Contracts |
| **Sanciones Administrativas y Multas** | Multas, inhabilitaciones, clausuras | 🔴 Crítica | PQC, Legal Hold |
| **Cumplimiento de Sentencias y Prohibiciones** | Seguimiento de penas, trabajo comunitario | 🔴 Crítica | Automated monitoring |
| **Canal Seguro de Denuncias (Whistleblower)** | Anonimato técnico con ZKP, protección contra represalias | 🔴 Crítica | zk-STARKs, Confidential Computing |
| **Mediación y Acuerdos Extrajudiciales** | Mediación obligatoria, conciliación | 🟡 Alta | Smart Contracts |
| **Registro de Inhabilitados para Tenencia** | Personas condenadas que no pueden tener animales | 🔴 Crítica | PQC, APIs HITO |
| **Archivo Histórico y Jurisprudencia Interna** | Casos cerrados como referencia, patrones | 🟡 Alta | ML pattern detection |
| **Reportes para Políticas Públicas** | Estadísticas agregadas, tipología de casos, zonas críticas | 🟡 Alta | Publication Firewall, ZKP |
| **Integración con APIs Judiciales** | Consulta de expedientes, notificaciones electrónicas | 🔴 Crítica | APIs oficiales |

### 1.3. Principios de Diseño

1. **Protección Absoluta del Denunciante**: Anonimato técnico con ZKP, nunca se revela identidad salvo orden judicial firme.
2. **Inmutabilidad Legal**: Expedientes sellados con PQC + LTV, inmutables salvo orden judicial.
3. **Cadena de Custodia Judicial**: Toda evidencia con hash SHA-512 encadenado y firma híbrida PQC.
4. **Confidencialidad de Expedientes Sensibles**: Procesamiento en Confidential Computing enclaves.
5. **Legal Hold Automático**: Suspensión de destrucción de documentos en casos activos.
6. **IA Responsable para Detección de Patrones**: ML detecta patrones de maltrato pero no decide; humano valida.
7. **Transparencia Pública con Privacidad**: Estadísticas agregadas con Publication Firewall, sin datos sensibles.
8. **Cumplimiento Normativo Multi-jurisdicción**: Adaptación a normativas de Argentina, UE, EE.UU., LATAM.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor HOUSHI

**HOUSHI es dueño de:**
- Radicación formal de denuncias (administrativas, penales, civiles)
- Gestión de expedientes judiciales con estado procesal
- Denuncias múltiples ante diferentes organismos
- Medidas cautelares y restrictivas
- Audiencias, notificaciones y actuaciones procesales
- Representación legal y poderes
- Consolidación de pruebas, peritajes y cadena de custodia judicial
- Reparación del daño e indemnizaciones
- Sanciones administrativas y multas
- Cumplimiento de sentencias y prohibiciones
- Canal seguro de denuncias (whistleblower) con ZKP
- Mediación y acuerdos extrajudiciales
- Registro de inhabilitados para tenencia
- Archivo histórico y jurisprudencia interna
- Reportes para políticas públicas y estadísticas
- Integración con APIs judiciales y SENASA

**HOUSHI NO es dueño de:**
- Evidencia recolectada en campo (→ RESCUE, HOUSHI la consolida)
- Peritajes veterinarios forenses (→ VITA, HOUSHI los integra como prueba)
- Fallecimiento sospechoso (→ MEMORIA detecta, HOUSHI gestiona expediente)
- Verificación de antecedentes de adoptantes (→ HITO, HOUSHI mantiene registro de inhabilitados)
- Cuarentena física (→ TENPO ejecuta, HOUSHI emite orden judicial)
- Denuncia inicial de rescatista (→ RESCUE toma, HOUSHI formaliza)
- Publicación de estadísticas (→ OMOTE publica, HOUSHI genera)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Evidencia de rescate vs. evidencia judicial** | RESCUE (RES-10) | **RESCUE recolecta y preserva** evidencia con cadena de custodia PQC; **HOUSHI la consolida** en expediente judicial formal con índice de pruebas. Contrato: `EvidenciaCargada` → `PruebaIncorporada`. |
| **Peritaje veterinario forense vs. prueba pericial** | VITA (VIT-24) | **VITA produce** el peritaje clínico-forense; **HOUSHI lo integra** al expediente como prueba formal y gestiona ratificación en audiencia. |
| **Fallecimiento sospechoso vs. investigación** | MEMORIA (MEM-03) | **MEMORIA detecta y dispara** bandera de investigación; **HOUSHI gestiona** el expediente judicial resultante. |
| **Verificación de antecedentes vs. registro de inhabilitados** | HITO (HIT-09) | **HITO verifica** antecedentes al onboardear actor; **HOUSHI mantiene** el registro oficial de personas inhabilitadas para tenencia (que HITO consulta). |
| **Cuarentena física vs. secuestro judicial** | TENPO (TEN-05) | **TENPO ejecuta** el aislamiento físico; **HOUSHI gestiona** la orden judicial de secuestro que lo habilita. |
| **Denuncia inicial vs. denuncia formal** | RESCUE (RES-11) | **RESCUE toma** la denuncia inicial del rescatista; **HOUSHI la formaliza** como denuncia administrativa o judicial con carátula y estado procesal. |
| **Estadísticas públicas vs. reportes legales** | OMOTE (OMO-15) | **HOUSHI genera** reportes específicos del dominio legal (tipología, zonas críticas); **OMOTE publica** estadísticas agregadas con Publication Firewall. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml HOUSHI_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor HOUSHI — HAYATE (疾風) v2.0

package "Motor HOUSHI (Límites del Motor)" {
    rectangle "Radicación de Denuncias\n(Administrativa/Penal/Civil)" as Denuncias
    rectangle "Expedientes Judiciales\n(Estado Procesal Completo)" as Expedientes
    rectangle "Denuncias Múltiples\n(Coordinación sin duplicación)" as Multiples
    rectangle "Medidas Cautelares\n(Smart Contracts + PQC)" as Cautelares
    rectangle "Audiencias y Notificaciones\n(Plazos procesales)" as Audiencias
    rectangle "Representación Legal\n(Poderes y honorarios)" as Representacion
    rectangle "Consolidación de Pruebas\n(Cadena de custodia judicial)" as Pruebas
    rectangle "Reparación del Daño\n(Indemnizaciones)" as Reparacion
    rectangle "Sanciones y Multas\n(Inhabilitaciones)" as Sanciones
    rectangle "Cumplimiento de Sentencias\n(Seguimiento)" as Cumplimiento
    rectangle "Canal Seguro Whistleblower\n(ZKP + Confidential Computing)" as Whistleblower
    rectangle "Mediación Extrajudicial\n(Conciliación)" as Mediacion
    rectangle "Registro de Inhabilitados\n(Consulta HITO)" as Inhabilitados
    rectangle "Archivo Histórico\n(Jurisprudencia interna)" as Archivo
    rectangle "Reportes Políticas Públicas\n(Publication Firewall)" as Reportes
}

package "Motores Externos (Fuera de HOUSHI)" {
    rectangle "RESCUE\n(Evidencia de Campo)" as RESCUE
    rectangle "VITA\n(Peritajes Forenses)" as VITA
    rectangle "MEMORIA\n(Fallecimiento Sospechoso)" as MEMORIA
    rectangle "HITO\n(Verificación Antecedentes)" as HITO
    rectangle "TENPO\n(Cuarentena Física)" as TENPO
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "UMA\n(Identidad del Equino)" as UMA
    rectangle "KIZUSHI\n(Auditoría PQC)" as KIZUSHI
    rectangle "AI Platform\n(ML Pattern Detection)" as AI
    rectangle "APIs Judiciales\n(SENASA, Poder Judicial)" as APIs
}

' Relaciones
RESCUE --> HOUSHI : "Entrega evidencia\ncon cadena de custodia"
HOUSHI --> RESCUE : "Solicita ampliación\nde evidencia"
VITA --> HOUSHI : "Entrega peritaje\nveterinario forense"
HOUSHI --> VITA : "Solicita ratificación\nen audiencia"
MEMORIA --> HOUSHI : "Dispara investigación\npor fallecimiento sospechoso"
HOUSHI --> MEMORIA : "Solicita necropsia\njudicial"
HITO --> HOUSHI : "Consulta registro\nde inhabilitados"
HOUSHI --> HITO : "Actualiza registro\ntras condena firme"
TENPO --> HOUSHI : "Ejecuta secuestro\njudicial de equino"
HOUSHI --> TENPO : "Emite orden de secuestro\ncon Smart Contract"
OMOTE --> HOUSHI : "Publica estadísticas\nagregadas"
HOUSHI --> OMOTE : "Genera reportes\ncon Publication Firewall"
UMA --> HOUSHI : "Proporciona identidad\ndel equino afectado"
KIZUSHI --> HOUSHI : "Sella expedientes\ncon firma PQC + LTV"
AI --> HOUSHI : "Detecta patrones\nde maltrato"
HOUSHI --> APIs : "Consulta expedientes\njudiciales externos"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml HOUSHI_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor HOUSHI (Legal y Expedientes Judiciales) v2.0

entity "Denuncia" as Denuncia {
    * id: UUID
    --
    tipo: enum(Administrativa, Penal, Civil, Faltas)
    organismo: enum(SENASA, Justicia, Municipio, FEI)
    caratula: string
    numero_expediente: string
    fecha_radicacion: datetime
    denunciante_did: string (ZKP anonimato)
    equino_id: UUID
    descripcion: text
    estado: enum(Radicada, EnInstruccion, ElevadaAJuicio, JuicioOral, Sentencia, Archivada)
    firma_pqc: JSONB (Ed25519 + ML-DSA + LTV)
}

entity "ExpedienteJudicial" as Expediente {
    * id: UUID
    --
    denuncia_id: UUID
    juzgado: string
    secretaria: string
    fiscal: string
    abogado_defensor: UUID
    fecha_apertura: datetime
    fecha_cierre: datetime
    estado_procesal: enum(Instruccion, Elevacion, JuicioOral, Sentencia, Recurso, Firme)
    medidas_cautelares: JSONB
    actuaciones: JSONB (array de UUIDs)
    firma_pqc: JSONB
}

entity "MedidaCautelar" as Cautelar {
    * id: UUID
    --
    expediente_id: UUID
    tipo: enum(Secuestro, ProhibicionEnajenar, PerimetroExclusion, ProhibicionAcercamiento)
    fecha_dictada: datetime
    fecha_vencimiento: datetime
    smart_contract_address: string
    estado: enum(Vigente, Vencida, Levantada)
    firma_juez: JSONB (PQC)
}

entity "ActuacionProcesal" as Actuacion {
    * id: UUID
    --
    expediente_id: UUID
    tipo: enum(Audiencia, Notificacion, Escrito, Peritaje, Testimonio)
    fecha: datetime
    descripcion: text
    responsable: UUID
    documento_url: string
    documento_hash: string (SHA-512)
    firma_pqc: JSONB
}

entity "Prueba" as Prueba {
    * id: UUID
    --
    expediente_id: UUID
    tipo: enum(Documental, Testimonial, Pericial, Material, Digital)
    descripcion: text
    origen: string (RESCUE, VITA, MEMORIA)
    cadena_custodia: JSONB (hash encadenado PQC)
    hash_sha512: string
    fecha_incorporacion: datetime
    firma_pqc: JSONB
}

entity "Peritaje" as Peritaje {
    * id: UUID
    --
    prueba_id: UUID
    perito_id: UUID
    tipo: enum(Veterinario, Etologico, Ambiental, Forense)
    objeto: string
    conclusiones: text
    fecha: datetime
    firma_perito: JSONB (PQC)
}

entity "Sentencia" as Sentencia {
    * id: UUID
    --
    expediente_id: UUID
    tipo: enum(Absolutoria, Condenatoria, Sobreseimiento)
    fundamentos: text
    pena: JSONB (prision, multa, inhabilitacion)
    fecha: datetime
    firme: boolean
    firma_juez: JSONB (PQC + LTV)
}

entity "Sancion" as Sancion {
    * id: UUID
    --
    sentencia_id: UUID
    tipo: enum(Multa, Inhabilitacion, Clausura, TrabajoComunitario)
    monto: decimal (si aplica)
    duracion_anios: integer (si aplica)
    fecha_inicio: datetime
    fecha_fin: datetime
    estado: enum(Vigente, Cumplida, Vencida)
}

entity "ReparacionDano" as Reparacion {
    * id: UUID
    --
    expediente_id: UUID
    tipo: enum(DanioMaterial, DanioMoral, GastosVeterinarios)
    monto: decimal
    moneda: string
    beneficiario: UUID
    estado: enum(Pendiente, ParcialmentePagada, Pagada)
    smart_contract_address: string
}

entity "Inhabilitado" as Inhabilitado {
    * id: UUID
    --
    actor_id: UUID
    sentencia_id: UUID
    tipo: enum(Tenencia, Adopcion, Comercial)
    fecha_inicio: datetime
    fecha_fin: datetime
    alcance_geografico: string
    estado: enum(Vigente, Levantada, Vencida)
    firma_pqc: JSONB
}

entity "DenunciaWhistleblower" as Whistleblower {
    * id: UUID
    --
    denuncia_id: UUID
    zkp_proof: string (Zero-Knowledge Proof)
    canal: enum(Web, App, Telefonico, Presencial)
    anonimato_garantizado: boolean
    proteccion_represalias: boolean
    fecha: datetime
}

entity "Mediacion" as Mediacion {
    * id: UUID
    --
    expediente_id: UUID
    tipo: enum(Obligatoria, Voluntaria)
    mediador_id: UUID
    fecha_inicio: datetime
    fecha_fin: datetime
    acuerdo_alcanzado: boolean
    acuerdo_documento: string (URL con hash)
    firma_partes: JSONB (PQC)
}

' Relaciones
Denuncia ||--o| Expediente : "genera"
Expediente ||--o{ Cautelar : "dicta"
Expediente ||--o{ Actuacion : "contiene"
Expediente ||--o{ Prueba : "incorpora"
Prueba ||--o| Peritaje : "incluye"
Expediente ||--o| Sentencia : "emite"
Sentencia ||--o{ Sancion : "impone"
Sentencia ||--o{ Reparacion : "ordena"
Sentencia ||--o{ Inhabilitado : "registra"
Denuncia ||--o| Whistleblower : "protege"
Expediente ||--o| Mediacion : "deriva"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **CaratulaJudicial** | numero (string), año (integer), juzgado (string), tipo (enum) | Formato válido según jurisdicción |
| **EstadoProcesal** | estado (enum), fecha (datetime), responsable (UUID) | Transiciones válidas según código procesal |
| **MedidaCautelar_Tipo** | tipo (enum), fundamento (text), duracion (integer), smart_contract (string) | Tipo válido, duración > 0 |
| **CadenaCustodiaHash** | hash_anterior (SHA-512), hash_actual (SHA-512), timestamp (RFC 3161), actor_id | Encadenamiento inmutable |
| **FirmaHibridaPQC_LTV** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161), ltv_archive_ref | Validez 20+ años garantizada |
| **ZKP_Denunciante** | proof (string), statement (string), timestamp | Prueba válida sin revelar identidad |
| **Sancion_Monto** | monto (decimal), moneda (string), fecha_vencimiento (date) | Monto > 0, moneda válida |
| **Inhabilitacion_Alcance** | tipo (enum), duracion_anios (integer), alcance_geografico (string) | Duración según normativa |
| **Reparacion_Tipo** | tipo (enum), monto (decimal), beneficiario (UUID) | Tipo válido, monto > 0 |

### 3.3. Agregados

**Aggregate Root: ExpedienteJudicial**
- Controla el ciclo de vida completo del expediente judicial.
- Valida que todas las actuaciones, pruebas y medidas cautelares estén correctamente registradas.
- Emite eventos de dominio firmados con PQC + LTV.
- Garantiza Legal Hold automático mientras el expediente esté activo.
- Coordina con KIZUSHI para sellado inmutable en WORM.

**Invariantes del Aggregate:**
1. Un expediente no puede cerrarse sin sentencia firme o archivo definitivo.
2. Toda prueba debe tener cadena de custodia completa con hash encadenado.
3. Las medidas cautelares deben tener fecha de vencimiento o ser levantadas expresamente.
4. El registro de inhabilitados solo se actualiza con sentencia firme.
5. Los datos del denunciante whistleblower deben protegerse con ZKP.
6. Todo expediente activo tiene Legal Hold automático (no se puede eliminar).
7. Las sentencias deben tener firma híbrida PQC con LTV para validez 20+ años.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: HOUSHI Engine API
  description: Motor Legal con ZKP, Confidential Computing, PQC y Smart Contracts
  version: 2.0.0

paths:
  /api/v2/denuncias:
    post:
      summary: Radicar denuncia formal con anonimato ZKP
      operationId: radicarDenuncia
      tags: [Denuncia]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RadicarDenunciaDTO'
      responses:
        '201':
          description: Denuncia radicada con ZKP y firma PQC

  /api/v2/expedientes:
    post:
      summary: Abrir expediente judicial con estado procesal
      operationId: abrirExpediente
      tags: [Expediente]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AbrirExpedienteDTO'
      responses:
        '201':
          description: Expediente abierto con Legal Hold automático

  /api/v2/expedientes/{id}/medidas-cautelares:
    post:
      summary: Dictar medida cautelar con Smart Contract
      operationId: dictarMedidaCautelar
      tags: [Cautelar]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DictarMedidaDTO'
      responses:
        '201':
          description: Medida cautelar dictada con Smart Contract

  /api/v2/expedientes/{id}/pruebas:
    post:
      summary: Incorporar prueba con cadena de custodia judicial
      operationId: incorporarPrueba
      tags: [Prueba]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/IncorporarPruebaDTO'
      responses:
        '201':
          description: Prueba incorporada con cadena de custodia PQC

  /api/v2/expedientes/{id}/sentencia:
    post:
      summary: Registrar sentencia con firma PQC + LTV
      operationId: registrarSentencia
      tags: [Sentencia]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarSentenciaDTO'
      responses:
        '201':
          description: Sentencia registrada con validez legal 20+ años

  /api/v2/inhabilitados:
    get:
      summary: Consultar registro de inhabilitados para tenencia
      operationId: consultarInhabilitados
      tags: [Inhabilitados]
      parameters:
        - name: actor_id
          in: query
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Estado de inhabilitación

  /api/v2/whistleblower:
    post:
      summary: Enviar denuncia anónima con ZKP
      operationId: enviarWhistleblower
      tags: [Whistleblower]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/WhistleblowerDTO'
      responses:
        '201':
          description: Denuncia anónima recibida con protección ZKP

  /api/v2/reportes-estadisticos:
    get:
      summary: Generar reportes para políticas públicas con Publication Firewall
      operationId: generarReportes
      tags: [Reportes]
      parameters:
        - name: periodo
          in: query
          schema:
            type: string
        - name: jurisdiccion
          in: query
          schema:
            type: string
      responses:
        '200':
          description: Reporte generado con datos agregados

components:
  schemas:
    RadicarDenunciaDTO:
      type: object
      required: [tipo, organismo, equino_id, descripcion, zkp_proof]
      properties:
        tipo:
          type: string
          enum: [Administrativa, Penal, Civil, Faltas]
        organismo:
          type: string
          enum: [SENASA, Justicia, Municipio, FEI]
        equino_id:
          type: string
          format: uuid
        descripcion:
          type: string
        zkp_proof:
          type: string
          description: "Zero-Knowledge Proof del denunciante"
        firma_pqc:
          type: object

    AbrirExpedienteDTO:
      type: object
      required: [denuncia_id, juzgado, fiscal]
      properties:
        denuncia_id:
          type: string
          format: uuid
        juzgado:
          type: string
        secretaria:
          type: string
        fiscal:
          type: string
        abogado_defensor:
          type: string
          format: uuid

    DictarMedidaDTO:
      type: object
      required: [tipo, fundamento, duracion_dias]
      properties:
        tipo:
          type: string
          enum: [Secuestro, ProhibicionEnajenar, PerimetroExclusion, ProhibicionAcercamiento]
        fundamento:
          type: string
        duracion_dias:
          type: integer
        smart_contract_clausulas:
          type: object

    IncorporarPruebaDTO:
      type: object
      required: [tipo, descripcion, origen, cadena_custodia]
      properties:
        tipo:
          type: string
          enum: [Documental, Testimonial, Pericial, Material, Digital]
        descripcion:
          type: string
        origen:
          type: string
        cadena_custodia:
          type: object
          properties:
            hash_anterior:
              type: string
            hash_actual:
              type: string
            timestamp:
              type: string

    RegistrarSentenciaDTO:
      type: object
      required: [tipo, fundamentos, pena, firma_juez]
      properties:
        tipo:
          type: string
          enum: [Absolutoria, Condenatoria, Sobreseimiento]
        fundamentos:
          type: string
        pena:
          type: object
        firma_juez:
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

    WhistleblowerDTO:
      type: object
      required: [denuncia_descripcion, zkp_proof, canal]
      properties:
        denuncia_descripcion:
          type: string
        zkp_proof:
          type: string
        canal:
          type: string
          enum: [Web, App, Telefonico, Presencial]
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **DenunciaRadicada** | `{denuncia_id, tipo, organismo, equino_id, zkp_proof}` | Denuncia formal radicada | KIZUSHI, NOTIFY, RESCUE (si aplica) | SHA-512 + ML-DSA + LTV |
| **ExpedienteIniciado** | `{expediente_id, denuncia_id, juzgado, fiscal}` | Expediente judicial abierto | KIZUSHI, Legal Hold activado | SHA-512 + ML-DSA + LTV |
| **MedidaCautelarDictada** | `{medida_id, tipo, expediente_id, smart_contract_address}` | Medida cautelar dictada | KIZUSHI, TENPO (ejecución física), NOTIFY | SHA-512 + ML-DSA + LTV |
| **PruebaIncorporada** | `{prueba_id, tipo, origen, cadena_custodia}` | Prueba incorporada al expediente | KIZUSHI, VITA/RESCUE/MEMORIA (origen) | SHA-512 + ML-DSA + LTV |
| **PeritajeRegistrado** | `{peritaje_id, tipo, perito_id, conclusiones}` | Peritaje forense registrado | KIZUSHI, VITA (ratificación) | SHA-512 + ML-DSA + LTV |
| **SentenciaRegistrada** | `{sentencia_id, tipo, pena, firma_juez}` | Sentencia registrada | KIZUSHI, HITO (inhabilitados), NOTIFY | SHA-512 + ML-DSA + LTV |
| **SancionImpuesta** | `{sancion_id, tipo, monto, duracion}` | Sanción impuesta | KIZUSHI, NOTIFY (afectado) | SHA-512 + ML-DSA + LTV |
| **InhabilitacionRegistrada** | `{inhabilitado_id, actor_id, tipo, duracion}` | Inhabilitación registrada | KIZUSHI, HITO (consulta adoptantes) | SHA-512 + ML-DSA + LTV |
| **ReparacionOrdenada** | `{reparacion_id, tipo, monto, beneficiario}` | Reparación del daño ordenada | KIZUSHI, Smart Contract (pago) | SHA-512 + ML-DSA + LTV |
| **MediacionIniciada** | `{mediacion_id, expediente_id, mediador_id}` | Mediación iniciada | KIZUSHI, NOTIFY (partes) | SHA-512 + ML-DSA |
| **AcuerdoExtrajudicial** | `{mediacion_id, acuerdo_documento, firma_partes}` | Acuerdo alcanzado | KIZUSHI, Expediente (cierre) | SHA-512 + ML-DSA + LTV |
| **ExpedienteCerrado** | `{expediente_id, motivo, fecha_cierre}` | Expediente cerrado | KIZUSHI (archivo), Legal Hold liberado | SHA-512 + ML-DSA + LTV |
| **PatronMaltratoDetectado** | `{patron_id, zonas_afectadas, casos_similares}` | ML detecta patrón | KIZUSHI, NOTIFY (autoridades), OMOTE (estadísticas) | SHA-512 + ML-DSA |
| **ReportePublicoGenerado** | `{reporte_id, periodo, jurisdiccion, datos_agregados}` | Reporte para políticas públicas | OMOTE (publicación), KIZUSHI | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml HOUSHI_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor HOUSHI v2.0

actor Denunciante
actor Fiscal
participant "HOUSHI Service" as HOUSHI
participant "ZKP Module\n(Anonimato)" as ZKP
participant "Confidential Computing\n(Expedientes Sensibles)" as Enclave
participant "Smart Contract\n(Medidas Cautelares)" as SC
participant "Crypto Module\n(Agile + PQC + LTV)" as Crypto
participant "Event Store\n(KIZUSHI WORM)" as KIZUSHI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY

Denunciante -> HOUSHI : 1. POST /whistleblower\n(WhistleblowerDTO + ZKP)
HOUSHI -> ZKP : 2. Valida ZKP proof\n(sin revelar identidad)
ZKP --> HOUSHI : 3. Identidad verificada\n(anónima)
HOUSHI -> Enclave : 4. Almacena denuncia\n(confidential computing)
HOUSHI -> Crypto : 5. Firma denuncia\n(Ed25519 + ML-DSA + LTV)
Crypto --> HOUSHI : 6. Firma híbrida PQC
HOUSHI -> KIZUSHI : 7. Persiste evento\n(DenunciaRadicada)
KIZUSHI -> KIZUSHI : 8. Sella con hash\n(SHA-512 + WORM + LTV)
HOUSHI -> MQ : 9. Publica evento
MQ -> NOTIFY : 10. Notifica a fiscal\n"Nueva denuncia anónima"
HOUSHI --> Denunciante : 11. Response 201\n(Denuncia recibida, ID: XXX)

Fiscal -> HOUSHI : 12. POST /expedientes/{id}/medidas-cautelares\n(DictarMedidaDTO)
HOUSHI -> SC : 13. Despliega Smart Contract\n(medida cautelar)
SC --> HOUSHI : 14. Contrato desplegado\n(address: 0x...)
HOUSHI -> Crypto : 15. Firma medida\n(PQC + LTV)
Crypto --> HOUSHI : 16. Firma válida
HOUSHI -> KIZUSHI : 17. Persiste evento\n(MedidaCautelarDictada)
HOUSHI -> MQ : 18. Publica evento
MQ -> TENPO : 19. Ejecuta secuestro\nfísico de equino
MQ -> NOTIFY : 20. Notifica a partes\n"Medida cautelar dictada"
HOUSHI --> Fiscal : 21. Response 201\n(Medida dictada)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Expediente Judicial

```plantuml
@startuml HOUSHI_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Expediente Judicial (HOUSHI) v2.0

[*] --> DenunciaRadicada : "Denuncia formal\n(con ZKP anonimato)"

DenunciaRadicada --> ExpedienteIniciado : "Fiscal abre expediente\n(Legal Hold activado)"
DenunciaRadicada --> Archivada : "Denuncia desestimada\n(fundamentos)"

ExpedienteIniciado --> EnInstruccion : "Instrucción iniciada\n(recolección de pruebas)"
EnInstruccion --> ElevadaAJuicio : "Instrucción completada\n(elevación a juicio)"
EnInstruccion --> MediacionIniciada : "Derivación a mediación\n(obligatoria/voluntaria)"

MediacionIniciada --> AcuerdoExtrajudicial : "Acuerdo alcanzado\n(firma partes)"
MediacionIniciada --> EnInstruccion : "Mediación sin acuerdo\n(continúa instrucción)"

AcuerdoExtrajudicial --> ExpedienteCerrado : "Acuerdo homologado\n(expediente cerrado)"

ElevadaAJuicio --> JuicioOral : "Juicio oral iniciado\n(audiencias)"
JuicioOral --> SentenciaRegistrada : "Sentencia dictada\n(firma juez PQC)"

SentenciaRegistrada --> RecursoInterpuesto : "Recurso apelación\n(plazo 10 días)"
SentenciaRegistrada --> SentenciaFirme : "Sentencia firme\n(sin recursos)"

RecursoInterpuesto --> SentenciaFirme : "Recurso resuelto\n(sentencia confirmada/revocada)"

SentenciaFirme --> SancionImpuesta : "Sanción ejecutada\n(multa/inhabilitación)"
SentenciaFirme --> ReparacionOrdenada : "Reparación ordenada\n(Smart Contract)"
SentenciaFirme --> InhabilitacionRegistrada : "Inhabilitación registrada\n(consulta HITO)"

SancionImpuesta --> CumplimientoVerificado : "Sanción cumplida\n(verificación)"
ReparacionOrdenada --> ReparacionPagada : "Reparación pagada\n(Smart Contract)"
InhabilitacionRegistrada --> InhabilitacionVigente : "Inhabilitación activa\n(consulta adoptantes)"

CumplimientoVerificado --> ExpedienteCerrado : "Todo cumplido\n(expediente cerrado)"
ReparacionPagada --> ExpedienteCerrado : "Reparación completa"
InhabilitacionVigente --> InhabilitacionLevantada : "Inhabilitación levantada\n(tiempo cumplido)"

ExpedienteCerrado --> [*] : "Expediente archivado\n(KIZUSHI WORM)"
InhabilitacionLevantada --> [*] : "Actor habilitado\n(HITO actualiza)"
Archivada --> [*] : "Denuncia archivada\n(sin expediente)"

note right of DenunciaRadicada
  ZKP protege identidad
  Confidential Computing
  almacena datos sensibles
end note

note right of EnInstruccion
  Recolección de pruebas
  Cadena de custodia PQC
  Peritajes forenses
end note

note right of SentenciaRegistrada
  Firma híbrida PQC
  Long-Term Validation
  Validez 20+ años
end note

note right of ExpedienteCerrado
  Legal Hold liberado
  Archivo inmutable WORM
  Solo lectura permanente
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **DenunciaRadicada** | ExpedienteIniciado | FiscalAbreExpediente | Denuncia con elementos suficientes, fiscal asignado | Ed25519 + ML-DSA + LTV |
| **DenunciaRadicada** | Archivada | DenunciaDesestimada | Falta de elementos, prescripción, desistimiento | Ed25519 + ML-DSA |
| **ExpedienteIniciado** | EnInstruccion | InstruccionIniciada | Equipo fiscal asignado, plan de investigación | Ed25519 + ML-DSA |
| **EnInstruccion** | ElevadaAJuicio | InstruccionCompletada | Pruebas suficientes, peritajes completados | Ed25519 + ML-DSA + LTV |
| **EnInstruccion** | MediacionIniciada | DerivacionMediacion | Caso derivable a mediación, partes aceptan | Ed25519 + ML-DSA |
| **MediacionIniciada** | AcuerdoExtrajudicial | AcuerdoAlcanzado | Partes firman acuerdo, mediador valida | Ed25519 + ML-DSA + LTV |
| **MediacionIniciada** | EnInstruccion | MediacionSinAcuerdo | Plazo de mediación vencido sin acuerdo | Ed25519 + ML-DSA |
| **AcuerdoExtrajudicial** | ExpedienteCerrado | AcuerdoHomologado | Juez homologa acuerdo, Smart Contract ejecutado | Ed25519 + ML-DSA + LTV |
| **ElevadaAJuicio** | JuicioOral | JuicioIniciado | Audiencia de debate programada | Ed25519 + ML-DSA |
| **JuicioOral** | SentenciaRegistrada | SentenciaDictada | Juez firma sentencia con PQC + LTV | Ed25519 + ML-DSA + LTV |
| **SentenciaRegistrada** | RecursoInterpuesto | RecursoPresentado | Apelación dentro de plazo (10 días) | Ed25519 + ML-DSA |
| **SentenciaRegistrada** | SentenciaFirme | PlazoVencido | Sin recursos en plazo, sentencia firme | Ed25519 + ML-DSA + LTV |
| **RecursoInterpuesto** | SentenciaFirme | RecursoResuelto | Cámara resuelve recurso, confirma/revoca | Ed25519 + ML-DSA + LTV |
| **SentenciaFirme** | SancionImpuesta | SancionEjecutada | Tipo de sanción determinada | Ed25519 + ML-DSA + LTV |
| **SentenciaFirme** | ReparacionOrdenada | ReparacionCalculada | Monto de reparación determinado | Ed25519 + ML-DSA + LTV |
| **SentenciaFirme** | InhabilitacionRegistrada | InhabilitacionRegistrada | Condena con inhabilitación | Ed25519 + ML-DSA + LTV |
| **SancionImpuesta** | CumplimientoVerificado | SancionCumplida | Sanción ejecutada completamente | Ed25519 + ML-DSA |
| **ReparacionOrdenada** | ReparacionPagada | PagoCompletado | Smart Contract ejecuta pago | Ed25519 + ML-DSA + LTV |
| **InhabilitacionRegistrada** | InhabilitacionVigente | InhabilitacionActiva | Registro actualizado en HITO | Ed25519 + ML-DSA + LTV |
| **InhabilitacionVigente** | InhabilitacionLevantada | TiempoCumplido | Duración de inhabilitación completada | Ed25519 + ML-DSA |
| **CumplimientoVerificado** | ExpedienteCerrado | TodoCumplido | Todas las sanciones y reparaciones cumplidas | Ed25519 + ML-DSA + LTV |
| **ReparacionPagada** | ExpedienteCerrado | ReparacionCompleta | Reparación pagada completamente | Ed25519 + ML-DSA + LTV |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición SentenciaRegistrada -> SentenciaFirme con PQC + LTV
interface TransicionSentenciaFirmeContext {
  sentencia: {
    id: UUID;
    tipo: 'Absolutoria' | 'Condenatoria' | 'Sobreseimiento';
    fundamentos: string;
    pena: {
      tipo: string;
      duracion_anios?: number;
      monto?: number;
    };
    fecha: datetime;
    firma_juez: {
      clasica: string;
      pqc: string;
      timestamp: string;
      ltv_enabled: boolean;
    };
  };
  recursos: Array<{
    tipo: string;
    fecha_presentacion: datetime;
    estado: 'Pendiente' | 'Resuelto' | 'Desistido';
  }>;
  plazo_recurso: {
    dias: number;
    fecha_vencimiento: datetime;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
    ltv_enabled: boolean;
  };
}

function puedeDeclararSentenciaFirme(sentencia: Sentencia, contexto: TransicionSentenciaFirmeContext): boolean {
  // Guarda 1: Sentencia debe tener firma PQC con LTV
  if (!contexto.sentencia.firma_juez?.clasica || !contexto.sentencia.firma_juez?.pqc) {
    return false;
  }
  
  if (!contexto.sentencia.firma_juez?.ltv_enabled) {
    return false; // LTV obligatorio para sentencias
  }
  
  // Guarda 2: Plazo de recursos debe estar vencido
  if (contexto.plazo_recurso.fecha_vencimiento > new Date()) {
    return false;
  }
  
  // Guarda 3: No debe haber recursos pendientes
  const recursosPendientes = contexto.recursos.filter(r => r.estado === 'Pendiente');
  if (recursosPendientes.length > 0) {
    return false;
  }
  
  // Guarda 4: Todos los recursos deben estar resueltos o desistidos
  const recursosNoResueltos = contexto.recursos.filter(
    r => r.estado !== 'Resuelto' && r.estado !== 'Desistido'
  );
  if (recursosNoResueltos.length > 0) {
    return false;
  }
  
  // Guarda 5: Firma PQC válida con LTV requerida para transición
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
@startuml HOUSHI_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración HOUSHI ↔ SHUGO IAM v2.0

package "HAYATE - HOUSHI Engine" {
    rectangle "HOUSHI Service" as HOUSHI
    rectangle "Expediente Aggregate" as Expediente
    rectangle "ZKP Module\n(Anonimato Denunciante)" as ZKP
    rectangle "Confidential Computing\n(Expedientes Sensibles)" as Enclave
    rectangle "Crypto Module\n(Agile + PQC + LTV)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
HOUSHI --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> HOUSHI : "2. Token válido + claims"

' Flujo de autorización (altamente restringido)
HOUSHI --> TORII : "3. Evalúa permiso\n(ej: 'expediente:leer')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: fiscal → expediente)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> HOUSHI : "6. Decisión de acceso"

' Flujo de anonimato ZKP
HOUSHI --> ZKP : "7. Genera ZKP\ndel denunciante"
ZKP --> ZKP : "8. Prueba identidad\nsin revelarla"
ZKP --> HOUSHI : "9. ZKP válido\n(anonimato preservado)"

' Flujo de acceso JIT para perito/juez
HOUSHI --> TORII : "10. Solicita acceso JIT\n(perito/juez externo)"
TORII --> KIZUNA : "11. Evalúa aprobación\n(Fiscal/Coordinador)"
KIZUNA --> TORII : "12. Aprobado (temporal)"
TORII --> HOUSHI : "13. Acceso JIT otorgado\n(expira en 24h)"

' Flujo de firma PQC + LTV
HOUSHI --> Crypto : "14. Solicita firma\nhíbrida PQC + LTV"
Crypto --> Crypto : "15. Firma con\nEd25519 + ML-DSA\n+ LTV archive"
Crypto --> HOUSHI : "16. Firma híbrida con LTV"

' Registro de eventos de auditoría (WORM)
HOUSHI --> KIZUSHI : "17. Log de acción\n(fiscal + expediente\n+ sentencia + firma PQC + LTV)"
KIZUSHI --> KIZUSHI : "18. Almacena en WORM\n(inmutable permanente)"

@enduml
```

### 6.2. Roles y Permisos en HOUSHI

| Rol SHUGO | Permisos en HOUSHI | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Fiscal** | CRUD completo de expedientes asignados, dictar medidas cautelares, solicitar peritajes | Expedientes asignados | OIDC + ReBAC |
| **Juez** | Lectura completa, dictar sentencias, homologar acuerdos | Expedientes asignados | OIDC + ReBAC + PQC |
| **Abogado_Defensor** | Lectura de expedientes, presentar escritos, solicitar actuaciones | Expedientes asignados | OIDC + JIT |
| **Perito_Forense** | Lectura limitada, cargar peritajes, ratificar en audiencia | Expedientes asignados | OIDC + JIT + Confidential Computing |
| **Coordinador_Legal** | Gestión de expedientes, asignación de fiscales, reportes | Tenant propio | OIDC + ABAC |
| **Denunciante** | Consulta de estado de denuncia (sin ver expediente completo) | Solo denuncias propias | OIDC + ZKP |
| **Auditor_Externo** | Lectura completa de expedientes cerrados (logs de auditoría) | Global | OIDC + WORM |
| **SENASA** | Lectura de denuncias administrativas y sanciones | Todos los tenants (regulatorio) | OIDC + ABAC |
| **Poder_Judicial** | Consulta de expedientes judiciales | Expedientes asignados | OIDC + APIs Judiciales |
| **OMOTE_Publicador** | Lectura de estadísticas agregadas para publicación | Global | OIDC + Publication Firewall |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.expedientes:leer`, `hayate.expedientes:escribir`, `hayate.sentencias:dictar`, `hayate.inhabilitados:consultar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `fiscal:tipo:id → expediente:tipo:id` con relación `puede_instruir`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_expediente != 'Cerrado' OR rol == 'Auditor'`

**Anonimato ZKP:**
- Protocolo: zk-STARKs (sin trusted setup)
- Uso: Denunciantes prueben identidad sin revelarla
- Implementación: StarkWare / Circom
- Auditabilidad: ZKP válido registrado en KIZUSHI con firma PQC + LTV

**Confidential Computing:**
- Enclave: AWS Nitro Enclaves o Intel TDX
- Datos: Expedientes sensibles, denuncias de maltrato, datos de denunciantes
- Acceso: Solo HOUSHI Service y fiscales/jueces autorizados pueden acceder al enclave

**Legal Hold:**
- Activación: Automática al iniciar expediente judicial
- Duración: Hasta cierre definitivo del expediente
- Efecto: Suspensión de destrucción de documentos relacionados
- Audit: Registro en KIZUSHI con firma PQC

**Acceso JIT para Peritos/Jueces:**
- Workflow: Solicitud → Aprobación (Fiscal/Coordinador) → Acceso temporal (24h) → Expiración automática
- Audit: Todo acceso JIT se registra en KIZUSHI con firma PQC + LTV

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas de expedientes, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **WORM Storage** | Almacenamiento inmutable | AWS S3 Object Lock, Azure Immutable Storage |
| **LTV Archives** | Archivos de validación a largo plazo | Almacenamiento separado con redundancia geográfica |
| **Confidential Computing** | Enclaves seguros | AWS Nitro Enclaves, Intel TDX para expedientes sensibles |
| **ZKP Generation** | Off-chain computation | Generación de ZKP en cliente, verificación en servidor |
| **Smart Contracts** | Blockchain Layer 2 | Polygon para medidas cautelares y reparaciones (bajo costo) |
| **ML Pattern Detection** | Model serving escalable | TensorFlow Serving para detección de patrones de maltrato |
| **Caché** | Multi-layer caching | Redis para sesiones y read models frecuentes |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura expediente)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (radicación denuncia)** | < 500ms (con ZKP) | Application metrics |
| **Latencia p95 (firma PQC + LTV)** | < 100ms | Application metrics |
| **Latencia Smart Contract** | < 30s (confirmación blockchain) | Blockchain metrics |
| **Latencia ZKP generation** | < 5s (cliente) | Client metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **Legal Hold activation** | < 1s desde apertura de expediente | Application metrics |
| **ML pattern detection** | < 2s por análisis | AI metrics |
| **WORM write latency** | < 500ms | Storage metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Expedientes activos** | 1,000 | 50,000 | Capacidad de gestión legal |
| **Denuncias por año** | 5,000 | 250,000 | Volumen operativo |
| **Medidas cautelares activas** | 500 | 25,000 | Seguimiento judicial |
| **Smart Contracts desplegados/año** | 200 | 10,000 | Costo de transacciones blockchain |
| **Peritajes por expediente** | 50 | — | Límite razonable |
| **Accesos JIT activos** | 100 | 5,000 | Seguridad de expedientes |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |
| **ZKP generations por hora** | 500 | 25,000 | Costo computacional |
| **WORM storage por tenant** | 50 TB | 2.5 PB | Almacenamiento inmutable |

---

## 8. ADRs del Motor

### 8.1. ADR-HOU-001: Zero-Knowledge Proofs para Anonimato Absoluto de Denunciantes

- **Estado**: Aceptado
- **Contexto**: Los denunciantes de maltrato animal enfrentan riesgo real de represalias; necesitan anonimato técnico garantizado, no solo declarativo
- **Decisión**: Implementar zk-STARKs para que denunciantes prueben identidad sin revelarla, con almacenamiento en Confidential Computing enclaves
- **Consecuencias**:
  - ✅ Protección real del denunciante (no solo promesa)
  - ✅ Mayor disposición a denunciar casos de maltrato
  - ✅ Cumplimiento de principios éticos y legales
  - ⚠️ Complejidad criptográfica alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 8.2. ADR-HOU-002: Confidential Computing para Expedientes Sensibles

- **Estado**: Aceptado
- **Contexto**: Los expedientes de maltrato animal contienen datos extremadamente sensibles (denunciantes, víctimas, evidencia forense)
- **Decisión**: Procesar expedientes sensibles en enclaves seguros (AWS Nitro, Intel TDX) donde ni el cloud provider puede acceder
- **Consecuencias**:
  - ✅ Protección máxima de datos sensibles
  - ✅ Integridad de investigaciones
  - ✅ Cumplimiento de normativas de protección de datos
  - ⚠️ Costo adicional de infraestructura de enclaves
  - ⚠️ Complejidad de desarrollo en enclaves
  - ⚠️ Limitaciones de rendimiento en enclaves

### 8.3. ADR-HOU-003: Long-Term Validation (LTV) para Validez Legal 20+ Años

- **Estado**: Aceptado
- **Contexto**: Las sentencias y documentos legales deben mantener validez criptográfica por al menos 20 años
- **Decisión**: Implementar LTV (RFC 3126) con archivos de validación a largo plazo almacenados en infraestructura separada con redundancia geográfica
- **Consecuencias**:
  - ✅ Validez legal garantizada por 20+ años
  - ✅ Resistencia a ruptura de algoritmos criptográficos
  - ✅ Cumplimiento de normativas de documentos legales a largo plazo
  - ⚠️ Costo adicional de almacenamiento LTV
  - ⚠️ Complejidad de gestión de archivos de validación
  - ⚠️ Requiere renovación periódica de certificados de validación

### 8.4. ADR-HOU-004: Smart Contracts para Medidas Cautelares Automatizadas

- **Estado**: Aceptado
- **Contexto**: Las medidas cautelares (secuestro, prohibición de enajenar) requieren ejecución inmediata y trazabilidad inmutable
- **Decisión**: Implementar Smart Contracts en blockchain (Polygon) para gestionar medidas cautelares con ejecución automática y verificación criptográfica
- **Consecuencias**:
  - ✅ Ejecución automática de medidas cautelares
  - ✅ Trazabilidad inmutable de cumplimiento
  - ✅ Transparencia total para todas las partes
  - ⚠️ Complejidad de implementación de Smart Contracts
  - ⚠️ Costo de transacciones blockchain (mitigado con Layer 2)
  - ⚠️ Requiere integración con sistemas de ejecución física (TENPO)

### 8.5. ADR-HOU-005: Machine Learning para Detección de Patrones de Maltrato

- **Estado**: Aceptado
- **Contexto**: Los patrones de maltrato animal suelen repetirse en zonas geográficas específicas o con ciertos perfiles de agresores
- **Decisión**: Implementar ML para detectar patrones de maltrato en expedientes cerrados, con alertas automáticas a autoridades y generación de estadísticas para políticas públicas
- **Consecuencias**:
  - ✅ Detección temprana de patrones de maltrato
  - ✅ Prevención proactiva de futuros casos
  - ✅ Datos para políticas públicas basadas en evidencia
  - ⚠️ Requiere dataset extenso de expedientes cerrados
  - ⚠️ Privacidad de datos (mitigado con Publication Firewall)
  - ⚠️ Falsos positivos requieren validación humana

### 8.6. ADR-HOU-006: Legal Hold Automático para Expedientes Activos

- **Estado**: Aceptado
- **Contexto**: Los expedientes judiciales activos requieren suspensión automática de destrucción de documentos relacionados
- **Decisión**: Implementar Legal Hold automático que se activa al abrir expediente y se libera al cerrar definitivamente, con registro inmutable en KIZUSHI
- **Consecuencias**:
  - ✅ Cumplimiento automático de obligaciones legales
  - ✅ Prevención de destrucción accidental de evidencia
  - ✅ Trazabilidad completa de Legal Hold
  - ⚠️ Requiere integración con sistemas de gestión documental
  - ⚠️ Costo de almacenamiento adicional
  - ⚠️ Complejidad de liberación de Legal Hold

### 8.7. ADR-HOU-007: Registro de Inhabilitados con Consulta en Tiempo Real

- **Estado**: Aceptado
- **Contexto**: Las personas condenadas por maltrato animal no pueden adoptar ni tener animales bajo tenencia
- **Decisión**: Implementar registro de inhabilitados con consulta en tiempo real por HITO al onboardear adoptantes, con actualización automática tras sentencia firme
- **Consecuencias**:
  - ✅ Prevención de reincidencia en maltrato
  - ✅ Protección de equinos en proceso de adopción
  - ✅ Cumplimiento de sentencias judiciales
  - ⚠️ Requiere sincronización en tiempo real con HITO
  - ⚠️ Privacidad de inhabilitados (mitigado con ZKP)
  - ⚠️ Complejidad de levantamiento de inhabilitaciones

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 11 README** | `11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/00_README.md` | Índice del EPIC |
| **Domain Model** | `11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Legal Proceedings Model** | `11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/02_HOU_Legal_Proceedings_Model.md` | Modelo de expedientes judiciales |
| **Business Rules** | `11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/03_Business_Rules_Catalog.md` | Reglas BR-HOU-XXX |
| **Judicial Procedures Standards** | `11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/04_Judicial_Procedures_Standards.md` | Estándares procesales |
| **Data Dictionary** | `11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Whistleblower Protection Strategy** | `11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/11_Whistleblower_Protection_Strategy.md` | Estrategia de protección al denunciante |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor HOUSHI

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **HOU-01** | Radicar Denuncia Administrativa o Judicial Formal | 🔴 Sí | ZKP, PQC, WORM |
| **HOU-02** | Gestionar Expediente Judicial con Estado Procesal Completo | 🔴 Sí | Event Sourcing, Legal Hold |
| **HOU-03** | Gestionar Denuncias Múltiples ante Diferentes Organismos | 🔴 Sí | Workflow engine |
| **HOU-04** | Gestionar Medidas Cautelares y Restrictivas | 🔴 Crítica | Smart Contracts, PQC |
| **HOU-05** | Gestionar Audiencias, Notificaciones y Actuaciones Procesales | 🔴 Sí | Automated workflows |
| **HOU-06** | Gestionar Representación Legal y Poderes | 🟡 Fase 2 | Document management |
| **HOU-07** | Consolidar Pruebas, Peritajes y Cadena de Custodia Judicial | 🔴 Sí | PQC, WORM, LTV |
| **HOU-08** | Gestionar Reparación del Daño e Indemnizaciones | 🔴 Sí | Smart Contracts |
| **HOU-09** | Gestionar Sanciones Administrativas y Multas | 🔴 Sí | PQC, Legal Hold |
| **HOU-10** | Gestionar Cumplimiento de Sentencias y Prohibiciones | 🔴 Sí | Automated monitoring |
| **HOU-11** | Gestionar Canal Seguro de Denuncias y Protección al Denunciante | 🔴 Sí | zk-STARKs, Confidential Computing |
| **HOU-12** | Gestionar Mediación y Acuerdos Extrajudiciales | 🟡 Fase 2 | Smart Contracts |
| **HOU-13** | Gestionar Registro de Inhabilitados para Tenencia de Animales | 🔴 Sí | PQC, APIs HITO |
| **HOU-14** | Gestionar Archivo Histórico y Jurisprudencia Interna | 🟡 Fase 2 | ML pattern detection |
| **HOU-15** | Generar Reportes para Políticas Públicas y Estadísticas | 🟡 Fase 2 | Publication Firewall, ZKP |

### 9.3. Motores Relacionados

| Motor | Relación con HOUSHI | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **RESCUE** | Entrega evidencia con cadena de custodia | API REST (POST /evidencia) | PQC, WORM |
| **VITA** | Entrega peritajes veterinarios forenses | API REST (POST /peritajes) | FHIR, PQC |
| **MEMORIA** | Notifica fallecimientos sospechosos | Event (FallecimientoSospechosoDeclarado) | PQC, LTV |
| **HITO** | Consulta registro de inhabilitados | API REST (GET /inhabilitados/{actor_id}) | ZKP |
| **TENPO** | Ejecuta secuestro judicial de equinos | API REST (POST /secuestros) | Smart Contracts |
| **OMOTE** | Publica estadísticas agregadas | API REST (GET /reportes-estadisticos) | Publication Firewall |
| **UMA** | Proporciona identidad del equino afectado | API REST (GET /equinos/{id}) | DIDs |
| **KIZUSHI** | Sella todos los eventos de HOUSHI | Event Sourcing (hash encadenado + LTV) | SHA-512, ML-DSA, LTV |
| **AI Platform** | Detecta patrones de maltrato | gRPC / Event-driven | ML Pattern Detection |
| **APIs Judiciales** | Consulta expedientes externos | REST APIs | OAuth 2.0 |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor HOUSHI |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Zero-Knowledge Proofs (zk-STARKs) para anonimato absoluto de denunciantes, Confidential Computing para expedientes sensibles, Long-Term Validation (LTV RFC 3126) para validez legal 20+ años, Smart Contracts para medidas cautelares automatizadas, Machine Learning para detección de patrones de maltrato, Legal Hold automático para expedientes activos, registro de inhabilitados con consulta en tiempo real, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV) para sentencias y documentos legales, Publication Firewall para estadísticas públicas, integración con APIs judiciales y SENASA. Actualización de API a v2, nuevos eventos de dominio (14 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/03_Business_Rules_Catalog.md`)
- **Anexo C:** Modelo de expedientes judiciales (`11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/02_HOU_Legal_Proceedings_Model.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos y LTV (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estrategia de protección al denunciante (`11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/11_Whistleblower_Protection_Strategy.md`)
- **Anexo H:** Estándares de procedimientos judiciales (`11_EPIC_Marco_Legal_Denuncias_y_Expedientes_Judiciales/04_Judicial_Procedures_Standards.md`)
- **Anexo I:** RFC 3126 - Long-Term Validation (`https://tools.ietf.org/html/rfc3126`)

---

<div align="center">
<i>法司 — "Jurista / Maestro de la Ley" — El guardián legal de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>