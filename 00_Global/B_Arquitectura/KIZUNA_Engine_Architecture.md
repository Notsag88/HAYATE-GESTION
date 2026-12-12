# KIZUNA Engine Architecture — Motor ReBAC y Gestión de Relaciones

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** KIZUNA (絆) — Vínculo / Relación  
> **EPIC:** 00_Global (Motor Transversal)  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor Transversal — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, CISO, auditores de seguridad y de compliance de identidad  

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

### 1.1. ¿Qué es el Motor KIZUNA?

**KIZUNA (絆)** es el motor de **ReBAC (Relationship-Based Access Control) y Gestión de Relaciones** de HAYATE/SHUGO. Es el **corazón de la autorización basada en relaciones** que permite modelar y evaluar permisos complejos del tipo "¿puede el veterinario X acceder al expediente clínico del equino Y?" o "¿puede el adoptante Z ver el perfil del equino W?". KIZUNA gestiona relaciones dinámicas, temporales y contextuales entre actores y recursos, incorporando tecnologías de vanguardia como **Graph Database para modelado de relaciones**, **Zero-Knowledge Proofs para privacidad de relaciones sensibles**, **criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV)** para relaciones legales de largo plazo, **Policy Engine con evaluación en tiempo real**, **Temporal Relations para accesos con expiración**, **Contextual Authorization con ABAC integrado**, **Audit Trail inmutable de evaluaciones de acceso** y **Federated Authorization para relaciones multi-tenant**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Modelado de Relaciones ReBAC** | Creación y gestión de tuplas (sujeto → relación → objeto) | 🔴 Crítica | Graph DB, Datalog |
| **Evaluación de Permisos en Tiempo Real** | Decisión de acceso basada en relaciones + contexto | 🔴 Crítica | Policy Engine, ABAC |
| **Relaciones Temporales con Expiración** | Accesos JIT con duración limitada | 🔴 Crítica | Temporal relations, TTL |
| **Relaciones Contextuales (ABAC)** | Permisos basados en atributos (ubicación, horario, rol) | 🔴 Crítica | ABAC, context evaluation |
| **Privacidad de Relaciones con ZKP** | Probar relación sin revelar detalles | 🔴 Crítica | zk-STARKs |
| **Firma Criptográfica de Relaciones Críticas** | Relaciones legales con validez 20+ años | 🔴 Crítica | PQC, LTV, WORM |
| **Audit Trail de Evaluaciones de Acceso** | Registro inmutable de cada decisión | 🔴 Crítica | KIZUSHI, WORM |
| **Delegación de Relaciones** | Un actor puede delegar permisos a otro | 🟡 Alta | Delegation chains |
| **Herencia de Relaciones** | Relaciones jerárquicas (ej: admin → staff) | 🟡 Alta | Graph traversal |
| **Federated Authorization** | Relaciones multi-tenant con aislamiento | 🔴 Crítica | Multi-tenancy, sharding |
| **Policy as Code** | Políticas de acceso versionadas y testeables | 🟡 Alta | Rego (OPA), versioning |
| **Detección de Conflictos de Interés** | Prevención de SoD violations | 🔴 Crítica | Conflict detection, SoD |
| **Visualización de Grafo de Relaciones** | Dashboard de relaciones para auditores | 🟡 Alta | Graph visualization |
| **Migración de Relaciones** | Actualización de esquemas de relaciones | 🟡 Alta | Schema migrations |
| **Cache de Relaciones Frequentes** | Optimización de evaluaciones repetidas | 🔴 Crítica | Redis, LRU cache |
| **Quantum-Safe Relations** | Relaciones con cifrado PQC para largo plazo | 🟢 Fase 3 | ML-KEM, ML-DSA |

### 1.3. Principios de Diseño

1. **Relaciones como Ciudadanos de Primera Clase**: Las relaciones son entidades con ciclo de vida propio, no solo atributos.
2. **Evaluación en Tiempo Real**: Cada decisión de acceso se evalúa en < 50ms con contexto completo.
3. **Privacidad por Diseño**: ZKP permite probar relaciones sin exponer detalles sensibles.
4. **Inmutabilidad Legal**: Relaciones críticas (adopción, propiedad) se firman con PQC + LTV.
5. **Delegación Controlada**: Las relaciones pueden delegarse, pero con trazabilidad completa.
6. **Contexto es Rey**: La autorización considera ubicación, horario, dispositivo y más.
7. **Audit Trail Completo**: Cada evaluación de acceso queda registrada, incluso las negadas.
8. **Escalabilidad Horizontal**: El motor debe soportar millones de relaciones con latencia baja.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor KIZUNA

**KIZUNA es dueño de:**
- Modelado de relaciones ReBAC (tuplas sujeto-relación-objeto)
- Evaluación de permisos en tiempo real con contexto
- Relaciones temporales con expiración automática
- Relaciones contextuales (ABAC integrado)
- Privacidad de relaciones sensibles con ZKP
- Firma criptográfica de relaciones legales (PQC + LTV)
- Audit trail de evaluaciones de acceso
- Delegación y herencia de relaciones
- Federated authorization multi-tenant
- Policy as Code (OPA/Rego)
- Detección de conflictos de interés (SoD)
- Visualización de grafo de relaciones
- Cache de relaciones frecuentes
- Migración de esquemas de relaciones

**KIZUNA NO es dueño de:**
- Identidad técnica de usuarios (→ SHUGO IAM, KAGI)
- Gestión de roles y permisos base (→ SHUGO IAM, TORII)
- Identidad de actores humanos (→ HITO)
- Identidad de equinos (→ UMA)
- Registro de acciones realizadas (→ KIZUSHI)
- Autenticación y MFA (→ SHUGO IAM, KAGI)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Relaciones vs. Roles** | SHUGO IAM (TORII) | **TORII gestiona** roles y permisos base (RBAC); **KIZUNA gestiona** relaciones dinámicas (ReBAC). Evaluación: RBAC primero, luego ReBAC para relaciones específicas. |
| **Relaciones vs. Identidad de Actor** | HITO (HIT-01) | **HITO gestiona** el ciclo de vida del actor; **KIZUNA gestiona** las relaciones del actor con recursos. Contrato: `ActorProvisionado` → `RelacionesBaseCreadas`. |
| **Relaciones vs. Identidad de Equino** | UMA (UMA-01) | **UMA gestiona** identidad del equino; **KIZUNA gestiona** relaciones del equino con actores (propietario, veterinario, adoptante). |
| **Audit de relaciones vs. Audit de acciones** | KIZUSHI (KIZ-01) | **KIZUNA registra** evaluaciones de acceso (permit/deny); **KIZUSHI registra** acciones realizadas. Complementarios. |
| **Relaciones legales vs. Contratos** | MATCH (MAT-10), HOUSHI (HOU-08) | **MATCH/HOUSHI gestionan** contratos legales; **KIZUNA gestiona** las relaciones de acceso derivadas del contrato. |
| **Relaciones temporales vs. JIT Access** | HITO (HIT-05) | **HITO solicita** acceso JIT; **KIZUNA evalúa** y crea relación temporal con expiración. |
| **Relaciones multi-tenant vs. Aislamiento** | Todos los motores | **KIZUNA garantiza** aislamiento de relaciones por tenant; cada motor consulta solo sus relaciones. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml KIZUNA_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor KIZUNA — HAYATE (疾風) v2.0

package "Motor KIZUNA (Límites del Motor)" {
    rectangle "Modelado de Relaciones\n(Graph DB + Datalog)" as Modelado
    rectangle "Evaluación de Permisos\n(Policy Engine + ABAC)" as Evaluacion
    rectangle "Relaciones Temporales\n(TTL + Expiración)" as Temporales
    rectangle "Relaciones Contextuales\n(ABAC + Context)" as Contextuales
    rectangle "Privacidad de Relaciones\n(ZKP + zk-STARKs)" as Privacidad
    rectangle "Firma de Relaciones Críticas\n(PQC + LTV + WORM)" as Firma
    rectangle "Audit Trail de Accesos\n(KIZUSHI integration)" as Audit
    rectangle "Delegación y Herencia\n(Delegation chains)" as Delegacion
    rectangle "Federated Authorization\n(Multi-tenant isolation)" as Federated
    rectangle "Policy as Code\n(OPA + Rego)" as Policy
    rectangle "Detección de Conflictos\n(SoD violations)" as Conflictos
    rectangle "Visualización de Grafo\n(Graph visualization)" as Visualizacion
    rectangle "Cache de Relaciones\n(Redis + LRU)" as Cache
    rectangle "Migración de Esquemas\n(Schema versioning)" as Migracion
}

package "Motores Externos (Fuera de KIZUNA)" {
    rectangle "SHUGO IAM\n(Roles + Permisos RBAC)" as SHUGO
    rectangle "HITO\n(Identidad de Actores)" as HITO
    rectangle "UMA\n(Identidad de Equinos)" as UMA
    rectangle "KIZUSHI\n(Audit Trail)" as KIZUSHI
    rectangle "MATCH\n(Contratos de Adopción)" as MATCH
    rectangle "HOUSHI\n(Expedientes Legales)" as HOUSHI
    rectangle "VITA\n(Historia Clínica)" as VITA
    rectangle "TENPO\n(Instalaciones)" as TENPO
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "Todos los Motores\n(Consultas de autorización)" as Motores
}

' Relaciones
SHUGO --> KIZUNA : "Proporciona roles\ny permisos base (RBAC)"
KIZUNA --> SHUGO : "Complementa con\nrelaciones dinámicas (ReBAC)"
HITO --> KIZUNA : "Proporciona identidad\nde actores"
KIZUNA --> HITO : "Evalúa relaciones\nde actores con recursos"
UMA --> KIZUNA : "Proporciona identidad\nde equinos"
KIZUNA --> UMA : "Evalúa relaciones\nde equinos con actores"
KIZUSHI --> KIZUNA : "Registra evaluaciones\nde acceso (audit trail)"
KIZUNA --> KIZUSHI : "Envía logs de\nevaluaciones permit/deny"
MATCH --> KIZUNA : "Crea relaciones\nde adopción (PQC + LTV)"
KIZUNA --> MATCH : "Evalúa permisos\nde adoptantes"
HOUSHI --> KIZUNA : "Crea relaciones\nlegales (expedientes)"
KIZUNA --> HOUSHI : "Evalúa accesos\na expedientes"
VITA --> KIZUNA : "Crea relaciones\nclínicas (veterinario ↔ equino)"
KIZUNA --> VITA : "Evalúa accesos\na historia clínica"
TENPO --> KIZUNA : "Crea relaciones\nfísicas (actor ↔ instalación)"
KIZUNA --> TENPO : "Evalúa accesos\na zonas restringidas"
OMOTE --> KIZUNA : "Crea relaciones\npúblicas (donante ↔ campaña)"
KIZUNA --> OMOTE : "Evalúa permisos\nde publicación"
Motores --> KIZUNA : "Consultan autorización\npara cada acción"
KIZUNA --> Motores : "Retorna permit/deny\ncon contexto"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml KIZUNA_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor KIZUNA (ReBAC y Relaciones) v2.0

entity "Relacion" as Relacion {
    * id: UUID
    --
    sujeto_tipo: string (Actor, Equino, Instalacion, etc.)
    sujeto_id: UUID
    relacion_tipo: string (propiedad, acceso, custodia, etc.)
    objeto_tipo: string (Equino, Expediente, Instalacion, etc.)
    objeto_id: UUID
    contexto: JSONB (ABAC: ubicación, horario, dispositivo)
    fecha_creacion: datetime
    fecha_expiracion: datetime (null = permanente)
    estado: enum(Activa, Expirada, Revocada, Suspendida)
    delegada_de: UUID (null si no es delegada)
    firma_pqc: JSONB (Ed25519 + ML-DSA + LTV, null si no es crítica)
    tenant_id: UUID
    version: integer
}

entity "PoliticaAcceso" as Politica {
    * id: UUID
    --
    nombre: string
    descripcion: text
    lenguaje: enum(Rego, Datalog, Custom)
    codigo: text (policy as code)
    version: string
    estado: enum(Activa, Inactiva, Deprecated)
    fecha_creacion: datetime
    fecha_actualizacion: datetime
    autor: UUID
}

entity "EvaluacionAcceso" as Evaluacion {
    * id: UUID
    --
    sujeto_id: UUID
    recurso_id: UUID
    accion: string (leer, escribir, eliminar, etc.)
    contexto: JSONB (ABAC)
    resultado: enum(Permitido, Denegado, Condicional)
    relaciones_evaluadas: JSONB (array de UUIDs de Relacion)
    politicas_aplicadas: JSONB (array de UUIDs de Politica)
    duracion_ms: integer
    timestamp: datetime
    firma_pqc: JSONB (para audit trail)
}

entity "Delegacion" as Delegacion {
    * id: UUID
    --
    relacion_original_id: UUID
    delegante_id: UUID
    delegado_id: UUID
    permisos_delegados: JSONB (subset de permisos)
    fecha_inicio: datetime
    fecha_fin: datetime
    motivo: text
    estado: enum(Activa, Expirada, Revocada)
    firma_pqc: JSONB
}

entity "ConflictoInteres" as Conflicto {
    * id: UUID
    --
    tipo: enum(SoD, SegregacionFunciones, DobleRol)
    sujeto_id: UUID
    relaciones_conflictivas: JSONB (array de UUIDs)
    descripcion: text
    severidad: enum(Bajo, Medio, Alto, Critico)
    resuelto: boolean
    resuelto_por: UUID
    fecha_resolucion: datetime
}

entity "CacheRelacion" as Cache {
    * id: UUID
    --
    sujeto_id: UUID
    objeto_id: UUID
    accion: string
    resultado: enum(Permitido, Denegado)
    ttl_segundos: integer
    hits: integer
    ultima_evaluacion: datetime
}

entity "GrafoRelaciones" as Grafo {
    * id: UUID
    --
    tenant_id: UUID
    nodos: integer (count)
    aristas: integer (count)
    profundidad_maxima: integer
    fecha_snapshot: datetime
    version_esquema: integer
}

' Relaciones
Relacion ||--o{ Evaluacion : "se evalúa"
Relacion ||--o| Delegacion : "se delega"
Politica ||--o{ Evaluacion : "se aplica"
Evaluacion ||--o| Conflicto : "puede detectar"
Relacion ||--o| Cache : "se cachea"
Grafo ||--o{ Relacion : "contiene"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **TuplaRelacion** | sujeto_tipo, sujeto_id, relacion_tipo, objeto_tipo, objeto_id | Tipos válidos, IDs no nulos |
| **ContextoABAC** | ubicacion (GeoJSON), horario (time), dispositivo (string), ip (string) | Contexto completo para evaluación |
| **FirmaHibridaPQC_LTV** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161), ltv_archive_ref | Validez 20+ años garantizada |
| **PoliticaCodigo** | lenguaje (Rego/Datalog), codigo (text), version (string) | Código válido y testeable |
| **DelegacionPermisos** | permisos (array de string), nivel (enum: Total, Parcial) | Permisos subset de original |
| **ConflictoTipo** | tipo (SoD/Segregacion/DobleRol), reglas (array) | Tipo válido, reglas no vacías |
| **CacheEntry** | clave (string), valor (enum), ttl (integer), hits (integer) | TTL > 0, hits >= 0 |
| **GrafoSnapshot** | nodos (integer), aristas (integer), profundidad (integer) | Valores >= 0 |
| **ZKP_RelationProof** | proof (string), statement (string), public_inputs (JSONB) | Prueba válida sin revelar relación completa |

### 3.3. Agregados

**Aggregate Root: Relacion**
- Representa una relación entre sujeto y objeto con contexto y temporalidad.
- Valida que la relación no viole políticas de SoD o conflictos de interés.
- Emite eventos de dominio firmados con PQC (si es relación crítica).
- Coordina con Cache para optimización de evaluaciones frecuentes.
- Garantiza aislamiento multi-tenant (tenant_id en todas las relaciones).

**Invariantes del Aggregate:**
1. Toda relación debe tener sujeto y objeto válidos (tipo + ID).
2. Las relaciones temporales deben tener fecha_expiracion > fecha_creacion.
3. Las relaciones delegadas deben referenciar una relación original válida.
4. Las relaciones críticas (propiedad, adopción, legal) deben tener firma PQC + LTV.
5. No se permiten relaciones que violen políticas de SoD.
6. El tenant_id debe coincidir entre sujeto, objeto y relación.
7. Las relaciones expiradas o revocadas no deben evaluarse como activas.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: KIZUNA Engine API
  description: Motor ReBAC y Gestión de Relaciones con ZKP, PQC y Policy as Code
  version: 2.0.0

paths:
  /api/v2/relaciones:
    post:
      summary: Crear nueva relación entre sujeto y objeto
      operationId: crearRelacion
      tags: [Relaciones]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearRelacionDTO'
      responses:
        '201':
          description: Relación creada con firma PQC (si es crítica)

  /api/v2/relaciones/evaluar:
    post:
      summary: Evaluar permiso de acceso con contexto ABAC
      operationId: evaluarPermiso
      tags: [Evaluacion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EvaluarPermisoDTO'
      responses:
        '200':
          description: Resultado de evaluación (Permitido/Denegado/Condicional)

  /api/v2/relaciones/{id}/delegar:
    post:
      summary: Delegar relación a otro actor con permisos limitados
      operationId: delegarRelacion
      tags: [Delegacion]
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
              $ref: '#/components/schemas/DelegarRelacionDTO'
      responses:
        '201':
          description: Delegación creada con trazabilidad

  /api/v2/relaciones/{id}/revocar:
    post:
      summary: Revocar relación existente
      operationId: revocarRelacion
      tags: [Relaciones]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Relación revocada

  /api/v2/politicas:
    post:
      summary: Crear o actualizar política de acceso (Policy as Code)
      operationId: crearPolitica
      tags: [Politicas]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearPoliticaDTO'
      responses:
        '201':
          description: Política creada con versionado

  /api/v2/conflictos/detectar:
    post:
      summary: Detectar conflictos de interés (SoD violations)
      operationId: detectarConflictos
      tags: [Conflictos]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DetectarConflictosDTO'
      responses:
        '200':
          description: Conflictos detectados con severidad

  /api/v2/relaciones/zkp/verificar:
    post:
      summary: Verificar relación con Zero-Knowledge Proof (sin revelar detalles)
      operationId: verificarZKP
      tags: [ZKP]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/VerificarZKPDTO'
      responses:
        '200':
          description: Relación verificada sin exponer detalles

  /api/v2/grafo/visualizar:
    get:
      summary: Obtener visualización del grafo de relaciones
      operationId: visualizarGrafo
      tags: [Grafo]
      parameters:
        - name: tenant_id
          in: query
          required: true
          schema:
            type: string
            format: uuid
        - name: profundidad
          in: query
          schema:
            type: integer
            default: 3
      responses:
        '200':
          description: Grafo de relaciones para visualización

components:
  schemas:
    CrearRelacionDTO:
      type: object
      required: [sujeto_tipo, sujeto_id, relacion_tipo, objeto_tipo, objeto_id, tenant_id]
      properties:
        sujeto_tipo:
          type: string
          enum: [Actor, Equino, Instalacion, Expediente, Campaña]
        sujeto_id:
          type: string
          format: uuid
        relacion_tipo:
          type: string
          enum: [propiedad, acceso, custodia, adopcion, veterinario, staff, donante]
        objeto_tipo:
          type: string
          enum: [Equino, Expediente, Instalacion, Campaña, Donacion]
        objeto_id:
          type: string
          format: uuid
        contexto:
          type: object
          properties:
            ubicacion:
              type: object
            horario:
              type: string
            dispositivo:
              type: string
        fecha_expiracion:
          type: string
          format: date-time
        es_critica:
          type: boolean
          description: "Requiere firma PQC + LTV"

    EvaluarPermisoDTO:
      type: object
      required: [sujeto_id, recurso_id, accion, contexto]
      properties:
        sujeto_id:
          type: string
          format: uuid
        recurso_id:
          type: string
          format: uuid
        accion:
          type: string
          enum: [leer, escribir, eliminar, aprobar, delegar]
        contexto:
          type: object
          properties:
            ubicacion:
              type: object
            horario:
              type: string
            dispositivo:
              type: string
            ip:
              type: string

    DelegarRelacionDTO:
      type: object
      required: [delegado_id, permisos_delegados, fecha_fin]
      properties:
        delegado_id:
          type: string
          format: uuid
        permisos_delegados:
          type: array
          items:
            type: string
        fecha_fin:
          type: string
          format: date-time
        motivo:
          type: string

    CrearPoliticaDTO:
      type: object
      required: [nombre, lenguaje, codigo]
      properties:
        nombre:
          type: string
        descripcion:
          type: string
        lenguaje:
          type: string
          enum: [Rego, Datalog, Custom]
        codigo:
          type: string
        version:
          type: string

    DetectarConflictosDTO:
      type: object
      required: [sujeto_id]
      properties:
        sujeto_id:
          type: string
          format: uuid
        tipos_conflicto:
          type: array
          items:
            type: string
            enum: [SoD, SegregacionFunciones, DobleRol]

    VerificarZKPDTO:
      type: object
      required: [sujeto_id, objeto_id, relacion_tipo, zkp_proof]
      properties:
        sujeto_id:
          type: string
          format: uuid
        objeto_id:
          type: string
          format: uuid
        relacion_tipo:
          type: string
        zkp_proof:
          type: string
          description: "Zero-Knowledge Proof de la relación"
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **RelacionCreada** | `{relacion_id, sujeto, objeto, tipo, tenant_id}` | Nueva relación creada | KIZUSHI, Cache | SHA-512 + ML-DSA (+ LTV si crítica) |
| **RelacionEvaluada** | `{evaluacion_id, sujeto, recurso, accion, resultado}` | Evaluación de permiso completada | KIZUSHI (audit trail) | SHA-512 + ML-DSA |
| **RelacionDelegada** | `{delegacion_id, relacion_original, delegante, delegado}` | Relación delegada a otro actor | KIZUSHI, NOTIFY (delegado) | SHA-512 + ML-DSA + LTV |
| **RelacionRevocada** | `{relacion_id, motivo, revocado_por}` | Relación revocada | KIZUSHI, Cache (invalidar) | SHA-512 + ML-DSA |
| **RelacionExpirada** | `{relacion_id, fecha_expiracion}` | Relación temporal expirada | KIZUSHI, Cache (invalidar) | SHA-512 + ML-DSA |
| **PoliticaCreada** | `{politica_id, nombre, version, lenguaje}` | Nueva política de acceso creada | KIZUSHI, Policy Engine | SHA-512 + ML-DSA |
| **ConflictoDetectado** | `{conflicto_id, sujeto, tipo, severidad, relaciones}` | Conflicto de interés detectado | KIZUSHI, NOTIFY (alerta), HITO | SHA-512 + ML-DSA |
| **CacheHit** | `{cache_id, sujeto, objeto, accion, resultado}` | Relación encontrada en cache | Observability (métricas) | — |
| **CacheMiss** | `{cache_id, sujeto, objeto, accion}` | Relación no encontrada en cache | Observability (métricas) | — |
| **ZKPVerificado** | `{verificacion_id, sujeto, objeto, relacion_tipo, resultado}` | Relación verificada con ZKP | KIZUSHI, OMOTE (transparencia) | SHA-512 + ML-DSA |
| **GrafoActualizado** | `{grafo_id, tenant_id, nodos, aristas, version}` | Snapshot de grafo actualizado | KIZUSHI, Visualización | SHA-512 + ML-DSA |
| **MigracionEsquemaCompletada** | `{migracion_id, version_anterior, version_nueva, relaciones_migradas}` | Migración de esquema de relaciones | KIZUSHI, NOTIFY | SHA-512 + ML-DSA |
| **FederatedAuthSync** | `{sync_id, tenant_origen, tenant_destino, relaciones_sync}` | Sincronización de relaciones multi-tenant | KIZUSHI, otros tenants | SHA-512 + ML-DSA |
| **DelegacionRevocada** | `{delegacion_id, relacion_original, motivo}` | Delegación revocada | KIZUSHI, Cache, NOTIFY | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml KIZUNA_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor KIZUNA v2.0

actor "Motor de Dominio\n(ej: VITA)" as Motor
participant "KIZUNA Service" as KIZUNA
participant "Policy Engine\n(OPA + Rego)" as Policy
participant "Graph DB\n(Neo4j/Amazon Neptune)" as GraphDB
participant "ZKP Module\n(Privacidad)" as ZKP
participant "Crypto Module\n(PQC + LTV)" as Crypto
participant "Cache\n(Redis LRU)" as Cache
participant "Event Store\n(KIZUSHI)" as KIZUSHI

Motor -> KIZUNA : 1. POST /relaciones/evaluar\n(EvaluarPermisoDTO)
KIZUNA -> Cache : 2. Consulta cache\n(relación frecuente?)
Cache --> KIZUNA : 3a. Cache HIT\n(resultado previo)
Cache --> KIZUNA : 3b. Cache MISS\n(requiere evaluación)

alt Cache MISS
    KIZUNA -> GraphDB : 4. Consulta relaciones\n(sujeto → objeto)
    GraphDB --> KIZUNA : 5. Relaciones encontradas
    KIZUNA -> Policy : 6. Evalúa políticas\n(Rego + contexto ABAC)
    Policy --> KIZUNA : 7. Resultado: Permitido/Denegado
    KIZUNA -> KIZUNA : 8. Detecta conflictos\n(SoD check)
end

KIZUNA -> Crypto : 9. Firma evaluación\n(Ed25519 + ML-DSA)
Crypto --> KIZUNA : 10. Firma híbrida PQC
KIZUNA -> Cache : 11. Actualiza cache\n(TTL 300s)
KIZUNA -> KIZUSHI : 12. Persiste evento\n(RelacionEvaluada)
KIZUSHI -> KIZUSHI : 13. Sella con hash\n(SHA-512 + WORM)
KIZUNA --> Motor : 14. Response 200\n(resultado + contexto)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados de una Relación

```plantuml
@startuml KIZUNA_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Ciclo de Vida de Relación (KIZUNA) v2.0

[*] --> Creada : "Relación creada\n(con firma PQC si crítica)"

Creada --> Activa : "Validación completada\n(sin conflictos SoD)"
Creada --> Rechazada : "Conflicto detectado\no política violada"

Activa --> Evaluada : "Permiso evaluado\n(permit/deny)"
Evaluada --> Activa : "Evaluación completada\n(cache updated)"

Activa --> Delegada : "Relación delegada\na otro actor"
Delegada --> Activa : "Delegación revocada\n(vuelve a original)"

Activa --> Expirada : "Fecha de expiración\nalcanzada (TTL)"
Activa --> Revocada : "Revocación manual\npor administrador"

Expirada --> Archivada : "Relación archivada\n(KIZUSHI WORM)"
Revocada --> Archivada : "Relación archivada\n(KIZUSHI WORM)"

Archivada --> [*] : "Relación archivada\npermanentemente"
Rechazada --> [*] : "Relación rechazada\n(log de rechazo)"

note right of Creada
  Firma PQC + LTV
  si es relación crítica
  (propiedad, adopción)
end note

note right of Activa
  Relación vigente
  Evaluaciones en tiempo real
  Cache activo
end note

note right of Delegada
  Trazabilidad completa
  de delegación
  Permisos limitados
end note

note right of Archivada
  Inmutable en WORM
  Audit trail completo
  Validez legal 20+ años
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **Creada** | Activa | ValidacionExitosa | Sin conflictos SoD, políticas cumplidas, tenant válido | Ed25519 + ML-DSA (+ LTV si crítica) |
| **Creada** | Rechazada | ValidacionFallida | Conflicto SoD detectado o política violada | Ed25519 + ML-DSA |
| **Activa** | Evaluada | PermisoEvaluado | Evaluación completada con contexto ABAC | Ed25519 + ML-DSA |
| **Evaluada** | Activa | CacheActualizado | Resultado cacheado con TTL | — |
| **Activa** | Delegada | DelegacionCreada | Delegante tiene permisos, delegado válido, fecha_fin definida | Ed25519 + ML-DSA + LTV |
| **Delegada** | Activa | DelegacionRevocada | Delegación expirada o revocada manualmente | Ed25519 + ML-DSA |
| **Activa** | Expirada | FechaExpiracionAlcanzada | fecha_expiracion <= now() | Ed25519 + ML-DSA |
| **Activa** | Revocada | RevocacionManual | Administrador revoca, motivo documentado | Ed25519 + ML-DSA |
| **Expirada** | Archivada | ArchivadoCompletado | Relación enviada a WORM, cache invalidado | Ed25519 + ML-DSA + LTV |
| **Revocada** | Archivada | ArchivadoCompletado | Relación enviada a WORM, cache invalidado | Ed25519 + ML-DSA + LTV |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición Creada -> Activa con validación de SoD
interface TransicionActivaContext {
  relacion: {
    id: UUID;
    sujeto_tipo: string;
    sujeto_id: UUID;
    relacion_tipo: string;
    objeto_tipo: string;
    objeto_id: UUID;
    tenant_id: UUID;
    es_critica: boolean;
  };
  conflictos: {
    sod_violations: Array<{
      tipo: string;
      relaciones_conflictivas: UUID[];
      severidad: 'Bajo' | 'Medio' | 'Alto' | 'Critico';
    }>;
    politicas_violadas: Array<{
      politica_id: UUID;
      nombre: string;
      motivo: string;
    }>;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
    ltv_enabled: boolean;
  };
}

function puedeActivarRelacion(relacion: Relacion, contexto: TransicionActivaContext): boolean {
  // Guarda 1: No debe haber violaciones de SoD críticas
  const sodCriticos = contexto.conflictos.sod_violations.filter(
    v => v.severidad === 'Critico'
  );
  if (sodCriticos.length > 0) {
    return false;
  }
  
  // Guarda 2: No debe haber políticas violadas
  if (contexto.conflictos.politicas_violadas.length > 0) {
    return false;
  }
  
  // Guarda 3: Tenant debe ser válido y coincidir
  if (!relacion.tenant_id) {
    return false;
  }
  
  // Guarda 4: Si es relación crítica, debe tener firma PQC + LTV
  if (relacion.es_critica) {
    if (!contexto.firmaPQC?.clasica || !contexto.firmaPQC?.pqc) {
      return false;
    }
    if (!contexto.firmaPQC?.ltv_enabled) {
      return false; // LTV obligatorio para relaciones críticas
    }
  }
  
  // Guarda 5: Tipos de sujeto y objeto deben ser válidos
  const tiposSujetoValidos = ['Actor', 'Equino', 'Instalacion', 'Expediente', 'Campaña'];
  const tiposObjetoValidos = ['Equino', 'Expediente', 'Instalacion', 'Campaña', 'Donacion'];
  
  if (!tiposSujetoValidos.includes(relacion.sujeto_tipo)) {
    return false;
  }
  if (!tiposObjetoValidos.includes(relacion.objeto_tipo)) {
    return false;
  }
  
  return true;
}
```

---

## 6. Integración con SHUGO IAM

### 6.1. Modelo de Integración

```plantuml
@startuml KIZUNA_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración KIZUNA ↔ SHUGO IAM v2.0

package "HAYATE - KIZUNA Engine" {
    rectangle "KIZUNA Service" as KIZUNA
    rectangle "Relacion Aggregate" as Relacion
    rectangle "Policy Engine\n(OPA + Rego)" as Policy
    rectangle "Graph DB\n(Neo4j/Neptune)" as GraphDB
    rectangle "ZKP Module\n(Privacidad Relaciones)" as ZKP
    rectangle "Crypto Module\n(PQC + LTV)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization RBAC)" as TORII
    rectangle "KIZUNA_SHUGO\n(ReBAC Core)" as KIZUNA_SHUGO
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
KIZUNA --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> KIZUNA : "2. Token válido + claims"

' Flujo de autorización (RBAC + ReBAC)
KIZUNA --> TORII : "3. Evalúa permisos base\n(RBAC: rol → permisos)"
TORII --> KIZUNA : "4. Permisos RBAC"
KIZUNA --> KIZUNA_SHUGO : "5. Evalúa relaciones\n(ReBAC: sujeto → objeto)"
KIZUNA_SHUGO --> KIZUNA : "6. Relaciones válidas"
KIZUNA --> Policy : "7. Evalúa políticas\n(ABAC: contexto)"
Policy --> KIZUNA : "8. Políticas aplicadas"
KIZUNA --> KIZUNA : "9. Decisión final\n(RBAC + ReBAC + ABAC)"

' Flujo de ZKP para privacidad
KIZUNA --> ZKP : "10. Genera ZKP\nde relación sensible"
ZKP --> ZKP : "11. Prueba relación\nsin revelar detalles"
ZKP --> KIZUNA : "12. ZKP válido"

' Flujo de firma PQC + LTV
KIZUNA --> Crypto : "13. Solicita firma\npara relación crítica"
Crypto --> Crypto : "14. Firma con\nEd25519 + ML-DSA\n+ LTV archive"
Crypto --> KIZUNA : "15. Firma híbrida con LTV"

' Registro de evaluaciones en KIZUSHI
KIZUNA --> KIZUSHI : "16. Log de evaluación\n(sujeto + recurso + decisión)"
KIZUSHI --> KIZUSHI : "17. Sella con hash\n(SHA-512 + WORM)"

@enduml
```

### 6.2. Roles y Permisos en KIZUNA

| Rol SHUGO | Permisos en KIZUNA | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Admin_Relaciones** | CRUD completo de relaciones, políticas, delegaciones | Global | OIDC + ReBAC |
| **Policy_Engineer** | Creación y edición de políticas (Policy as Code) | Global | OIDC + ABAC |
| **Auditor_Relaciones** | Lectura de relaciones, evaluaciones, conflictos | Global | OIDC + WORM |
| **Delegador** | Delegación de relaciones propias | Solo relaciones propias | OIDC + ZKP |
| **Sistema_Motores** | Evaluación de permisos para acciones | Service Account | OIDC + Service Account |
| **Oficial_Compliance** | Detección de conflictos SoD, reportes | Global | OIDC + ABAC |
| **Visualizador_Grafo** | Lectura de grafo de relaciones para visualización | Tenant propio | OIDC + Graph DB |
| **Regulador** | Lectura de relaciones legales y audit trail | Global (regulatorio) | OIDC + WORM |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.relaciones:leer`, `hayate.relaciones:escribir`, `hayate.politicas:gestionar`, `hayate.evaluaciones:auditar`

**Autorización (RBAC + ReBAC + ABAC):**
- **RBAC**: Roles base definen permisos generales (ej: `veterinario` puede `leer` historias clínicas)
- **ReBAC**: Relaciones específicas definen accesos concretos (ej: `veterinario_X → historia_clínica_Y`)
- **ABAC**: Contexto añade condiciones (ej: `solo desde IP del santuario`, `solo en horario laboral`)
- Evaluación: RBAC → ReBAC → ABAC → Decisión final

**ZKP para Privacidad de Relaciones:**
- Protocolo: zk-STARKs (sin trusted setup)
- Uso: Probar relación sin revelar detalles (ej: "soy propietario del equino" sin revelar quién)
- Implementación: StarkWare / Circom
- Auditabilidad: ZKP válido registrado en KIZUSHI con firma PQC + LTV

**Policy as Code (OPA/Rego):**
- Lenguaje: Rego (Open Policy Agent)
- Versionado: Cada política tiene versión semántica
- Testing: Políticas testeables con unit tests
- Deployment: CI/CD para políticas (gitops)

**Cache de Relaciones:**
- Tecnología: Redis con LRU eviction
- TTL: 300 segundos (configurable por tipo de relación)
- Invalidation: Cache invalidado al crear/revocar/expirar relación
- Hit rate objetivo: > 80% para evaluaciones frecuentes

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Graph DB** | Sharding por tenant + read replicas | Neo4j causal cluster, Amazon Neptune |
| **Evaluación de Permisos** | Cache + policy engine distribuido | Redis cache, OPA sidecars |
| **ZKP Generation** | Off-chain computation | Generación en cliente, verificación en servidor |
| **Policy as Code** | GitOps + CI/CD | GitHub/GitLab, automated testing |
| **Cache** | Multi-layer (L1 local, L2 Redis) | Caffeine (local) + Redis (distribuido) |
| **Audit Trail** | Async writing a KIZUSHI | Message queue + batch processing |
| **Federated Auth** | Cross-tenant sync con conflict resolution | CRDTs para relaciones federadas |
| **Visualización** | Graph rendering en cliente | D3.js, Cytoscape.js |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (evaluación de permiso)** | < 50ms (con cache hit) | Prometheus + Grafana |
| **Latencia p95 (evaluación sin cache)** | < 200ms (graph traversal + policy) | Application metrics |
| **Latencia p95 (creación de relación)** | < 100ms | Application metrics |
| **Latencia p95 (firma PQC + LTV)** | < 100ms | Application metrics |
| **Latencia p95 (ZKP verification)** | < 500ms | ZKP metrics |
| **Throughput (evaluaciones/segundo)** | 10,000 eval/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.99% uptime (crítico para autorización) | Uptime monitoring |
| **Cache hit rate** | > 80% | Cache metrics |
| **Graph DB query time** | < 100ms (3 hops) | Graph DB metrics |
| **Policy evaluation time** | < 50ms | OPA metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Relaciones activas** | 1,000,000 | 50,000,000 | Capacidad de Graph DB |
| **Evaluaciones/segundo** | 1,000 | 50,000 | Throughput de policy engine |
| **Políticas activas** | 100 | 5,000 | Gestión de políticas |
| **Delegaciones activas** | 10,000 | 500,000 | Trazabilidad de delegaciones |
| **Cache entries** | 100,000 | 5,000,000 | Memoria de Redis |
| **ZKP verifications/hora** | 10,000 | 500,000 | Costo computacional |
| **Consultas API/minuto** | 100,000 | 5,000,000 | Rate limiting por tenant |
| **Grafo visualización (nodos)** | 10,000 | 500,000 | Rendering en cliente |

---

## 8. ADRs del Motor

### 8.1. ADR-KIZU-001: Graph Database para Modelado de Relaciones ReBAC

- **Estado**: Aceptado
- **Contexto**: Las relaciones entre actores y recursos son complejas, dinámicas y requieren traversals eficientes
- **Decisión**: Usar Graph Database (Neo4j o Amazon Neptune) en lugar de relational DB para modelado de relaciones
- **Consecuencias**:
  - ✅ Traversals eficientes (3+ hops en < 100ms)
  - ✅ Modelado natural de relaciones complejas
  - ✅ Escalabilidad horizontal con sharding
  - ⚠️ Costo de Graph DB (más alto que relational)
  - ⚠️ Complejidad de queries (Cypher/Gremlin)
  - ⚠️ Menor madurez de herramientas vs. relational

### 8.2. ADR-KIZU-002: Zero-Knowledge Proofs para Privacidad de Relaciones Sensibles

- **Estado**: Aceptado
- **Contexto**: Algunas relaciones son sensibles (ej: denunciante ↔ caso legal) y no deben revelarse incluso al verificar permisos
- **Decisión**: Implementar ZKP (zk-STARKs) para probar existencia de relación sin revelar detalles
- **Consecuencias**:
  - ✅ Privacidad absoluta de relaciones sensibles
  - ✅ Cumplimiento de GDPR/privacy by design
  - ✅ Verificación criptográfica sin exposición
  - ⚠️ Complejidad criptográfica muy alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 8.3. ADR-KIZU-003: Policy as Code con OPA/Rego para Autorización Dinámica

- **Estado**: Aceptado
- **Contexto**: Las políticas de acceso cambian frecuentemente y requieren versionado, testing y deployment ágil
- **Decisión**: Implementar Policy as Code con Open Policy Agent (OPA) y lenguaje Rego
- **Consecuencias**:
  - ✅ Políticas versionadas en Git (gitops)
  - ✅ Testing automatizado de políticas
  - ✅ Deployment ágil sin downtime
  - ⚠️ Curva de aprendizaje de Rego
  - ⚠️ Complejidad de políticas complejas
  - ⚠️ Requiere CI/CD para políticas

### 8.4. ADR-KIZU-004: Cache Multi-Layer para Evaluaciones de Permisos Frecuentes

- **Estado**: Aceptado
- **Contexto**: Las evaluaciones de permisos son frecuentes y costosas (graph traversal + policy evaluation)
- **Decisión**: Implementar cache multi-layer (L1 local Caffeine, L2 distribuido Redis) con TTL configurable
- **Consecuencias**:
  - ✅ Reducción de latencia (50ms → 5ms con cache hit)
  - ✅ Reducción de carga en Graph DB y Policy Engine
  - ✅ Escalabilidad horizontal
  - ⚠️ Complejidad de invalidación de cache
  - ⚠️ Posible consistencia eventual (stale cache)
  - ⚠️ Costo de infraestructura de cache

### 8.5. ADR-KIZU-005: Detección de Conflictos de Interés (SoD) en Tiempo Real

- **Estado**: Aceptado
- **Contexto**: Los conflictos de interés (Segregation of Duties) pueden llevar a fraude o abuso de permisos
- **Decisión**: Implementar detección de conflictos SoD en tiempo real durante creación de relaciones y evaluaciones de acceso
- **Consecuencias**:
  - ✅ Prevención proactiva de fraudes
  - ✅ Cumplimiento de regulaciones (SOX, ISO 27001)
  - ✅ Audit trail de conflictos detectados
  - ⚠️ Falsos positivos pueden bloquear operaciones legítimas
  - ⚠️ Complejidad de reglas de conflicto
  - ⚠️ Overhead de evaluación en cada creación de relación

### 8.6. ADR-KIZU-006: Federated Authorization para Relaciones Multi-Tenant

- **Estado**: Aceptado
- **Contexto**: Las organizaciones pueden tener múltiples tenants (santuarios) que necesitan compartir algunas relaciones (ej: veterinario externo)
- **Decisión**: Implementar Federated Authorization con sincronización de relaciones entre tenants y resolución de conflictos con CRDTs
- **Consecuencias**:
  - ✅ Colaboración multi-tenant segura
  - ✅ Aislamiento de datos por tenant
  - ✅ Relaciones compartidas con control granular
  - ⚠️ Complejidad de sincronización
  - ⚠️ Resolución de conflictos entre tenants
  - ⚠️ Latencia de sincronización federada

### 8.7. ADR-KIZU-007: Relaciones Críticas con Firma PQC + LTV para Validez Legal 20+ Años

- **Estado**: Aceptado
- **Contexto**: Las relaciones legales (propiedad, adopción, custodia) deben mantener validez criptográfica por 20+ años
- **Decisión**: Firmar relaciones críticas con firma híbrida PQC (Ed25519 + ML-DSA) y Long-Term Validation (LTV RFC 3126)
- **Consecuencias**:
  - ✅ Validez legal 20+ años garantizada
  - ✅ Resistencia a ruptura de algoritmos clásicos y cuánticos
  - ✅ Cumplimiento de normativas de documentos legales
  - ⚠️ Firmas más grandes (~2.4KB Dilithium3)
  - ⚠️ Costo adicional de almacenamiento LTV
  - ⚠️ Complejidad de gestión de archivos de validación

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **SHUGO IAM Architecture** | `00_Global/B_Arquitectura/SHUGO_Engine_Architecture.md` | Arquitectura general de IAM |
| **TORII Authorization Model** | `00_Global/B_Arquitectura/SHUGO_TORII_Authorization_Model.md` | Modelo de autorización RBAC |
| **KIZUNA ReBAC Model** | `00_Global/B_Arquitectura/SHUGO_KIZUNA_ReBAC_Model.md` | Modelo de relaciones ReBAC |
| **Business Rules** | `00_Global/G_Gobierno_Documental/03_Business_Rules_Catalog.md` | Reglas de negocio de autorización |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |
| **HAYATE-SHUGO Integration Contract** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |

### 9.2. UCs del Motor KIZUNA

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **KIZUNA-01** | Crear Relación entre Sujeto y Objeto | 🔴 Sí | Graph DB, PQC + LTV (si crítica) |
| **KIZUNA-02** | Evaluar Permiso de Acceso con Contexto ABAC | 🔴 Sí | Policy Engine (OPA), ABAC, Cache |
| **KIZUNA-03** | Delegar Relación a Otro Actor | 🔴 Sí | Delegation chains, PQC + LTV |
| **KIZUNA-04** | Revocar Relación Existente | 🔴 Sí | Cache invalidation, audit trail |
| **KIZUNA-05** | Crear Política de Acceso (Policy as Code) | 🟡 Fase 2 | OPA, Rego, GitOps |
| **KIZUNA-06** | Detectar Conflictos de Interés (SoD) | 🔴 Sí | SoD detection, real-time |
| **KIZUNA-07** | Verificar Relación con Zero-Knowledge Proof | 🔴 Sí | zk-STARKs, privacidad |
| **KIZUNA-08** | Visualizar Grafo de Relaciones | 🟡 Fase 2 | Graph visualization, D3.js |
| **KIZUNA-09** | Sincronizar Relaciones Multi-Tenant (Federated) | 🟢 Fase 3 | CRDTs, federated auth |
| **KIZUNA-10** | Migrar Esquema de Relaciones | 🟡 Fase 2 | Schema versioning, migrations |
| **KIZUNA-11** | Generar Reporte de Auditoría de Relaciones | 🔴 Sí | KIZUSHI integration, WORM |
| **KIZUNA-12** | Configurar Cache de Relaciones Frecuentes | 🔴 Sí | Redis, LRU, TTL |

### 9.3. Motores Relacionados

| Motor | Relación con KIZUNA | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **SHUGO IAM** | Proporciona roles y permisos base (RBAC) | OIDC, OAuth 2.0 | JWT, MFA |
| **HITO** | Proporciona identidad de actores para relaciones | API REST (GET /actores/{id}) | DIDs |
| **UMA** | Proporciona identidad de equinos para relaciones | API REST (GET /equinos/{id}) | DIDs |
| **KIZUSHI** | Registra evaluaciones de acceso en audit trail | Event (RelacionEvaluada) | WORM, PQC |
| **MATCH** | Crea relaciones de adopción con firma PQC | API REST (POST /relaciones) | Smart Contracts, PQC |
| **HOUSHI** | Crea relaciones legales (expedientes) | API REST (POST /relaciones) | Legal Hold, PQC |
| **VITA** | Crea relaciones clínicas (veterinario ↔ equino) | API REST (POST /relaciones) | FHIR, PQC |
| **TENPO** | Crea relaciones físicas (actor ↔ instalación) | API REST (POST /relaciones) | IoT, control de acceso |
| **OMOTE** | Crea relaciones públicas (donante ↔ campaña) | API REST (POST /relaciones) | ZKP, Publication Firewall |
| **Todos los Motores** | Consultan autorización para cada acción | API REST (POST /relaciones/evaluar) | Cache, Policy Engine |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor KIZUNA |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Zero-Knowledge Proofs (zk-STARKs) para privacidad de relaciones sensibles, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV) para relaciones legales de largo plazo, Policy as Code con OPA/Rego para autorización dinámica, Graph Database (Neo4j/Neptune) para modelado de relaciones complejas, Cache multi-layer (L1 Caffeine + L2 Redis) para optimización de evaluaciones, detección de conflictos de interés (SoD) en tiempo real, Federated Authorization para relaciones multi-tenant con CRDTs, Visualización de grafo de relaciones para auditores. Actualización de API a v2, nuevos eventos de dominio (14 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`00_Global/B_Arquitectura/KIZUNA_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`00_Global/G_Gobierno_Documental/03_Business_Rules_Catalog.md`)
- **Anexo C:** Modelo ReBAC de SHUGO (`00_Global/B_Arquitectura/SHUGO_KIZUNA_ReBAC_Model.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos y LTV (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Open Policy Agent (OPA) Documentation (`https://www.openpolicyagent.org/`)
- **Anexo H:** Neo4j Graph Database (`https://neo4j.com/`)
- **Anexo I:** Amazon Neptune (`https://aws.amazon.com/neptune/`)

---

<div align="center">
<i>絆 — "Vínculo / Relación" — El corazón de la autorización basada en relaciones de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>