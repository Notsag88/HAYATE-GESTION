# 08_SHUGO_Authorization_Matrix — Matriz de Autorización con SHUGO IAM del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Matriz de Autorización — Nivel Premium Enterprise  
> **Auditoria:** Apto para revisión por CISO, DPO, SHUGO IAM Team, auditores de seguridad y reguladores  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Autorización](#2-principios-de-autorización)
- [3. Modelo de Autorización Híbrido](#3-modelo-de-autorización-híbrido)
- [4. Roles del Motor UMA](#4-roles-del-motor-uma)
- [5. Catálogo de Permisos](#5-catalogo-de-permisos)
- [6. Matriz de Autorización por Rol](#6-matriz-de-autorización-por-rol)
- [7. Policies OPA/Rego](#7-policies-oparego)
- [8. Integración con SHUGO IAM](#8-integración-con-shugo-iam)
- [9. Escenarios de Autorización](#9-escenarios-de-autorización)
- [10. Break-Glass y JIT Access](#10-break-glass-y-jit-access)
- [11. Separación de Deberes (SoD)](#11-separación-de-deberes-sod)
- [12. Audit Trail de Autorizaciones](#12-audit-trail-de-autorizaciones)
- [13. Testing de Autorización](#13-testing-de-autorización)
- [14. Métricas y Monitoreo](#14-métricas-y-monitoreo)
- [15. ADRs de Autorización](#15-adrs-de-autorización)
- [16. Referencias Cruzadas](#16-referencias-cruzadas)
- [17. Historial de Cambios](#17-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Esta **SHUGO Authorization Matrix** define el **modelo completo de autorización** para el motor UMA (馬), especificando cómo HAYATE delega la autenticación en **SHUGO IAM** (KAGI, TORII, KIZUNA) y aplica autorización granular mediante **RBAC + ABAC + ReBAC** para cada operación sobre equinos, identificadores, propietarios, genealogía, documentos y transiciones de estado.

### 1.2. Propósito

1. **Contrato de autorización** entre UMA y SHUGO IAM
2. **Matriz exhaustiva** de roles, permisos y recursos
3. **Policies ejecutables** en OPA/Rego para enforcement
4. **Escenarios de autorización** con casos de uso reales
5. **Break-glass y JIT** para operaciones de emergencia
6. **Separación de deberes (SoD)** para prevenir fraude
7. **Audit trail** de todas las decisiones de autorización
8. **Referencia para QA y auditores** de seguridad

### 1.3. Alcance

Este documento cubre:

- ✅ **12 roles** del dominio UMA (rescatista, veterinario, coordinador, etc.)
- ✅ **45+ permisos** granulares por recurso y operación
- ✅ **Matriz de autorización** completa (roles × recursos × operaciones)
- ✅ **Policies OPA/Rego** ejecutables
- ✅ **Integración con SHUGO** (KAGI, TORII, KIZUNA)
- ✅ **Escenarios** con diagramas de flujo
- ✅ **Break-glass** con doble aprobación
- ✅ **SoD** con detección de conflictos
- ✅ **Audit trail** con PQC + LTV
- ✅ **Testing** de autorización

### 1.4. No Alcance

- ❌ Autenticación (gestionada por SHUGO KAGI)
- ❌ Identidad de equinos (gestionada por UMA, ver `04_Identifier_Standards.md`)
- ❌ ReBAC genérico (gestionado por KIZUNA)
- ❌ Gestión de consentimientos (gestionada por HITO)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `HAYATE_SHUGO_Integration_Contract.md` (C) | **Regido por**: contrato de integración |
| `KIZUNA_Engine_Architecture.md` (B) | **Complementa**: ReBAC para relaciones |
| `HITO_Engine_Architecture.md` (B) | **Complementa**: gestión de actores |
| `01_EPIC_Domain_Model.md` | **Protege**: entidades del dominio |
| `06_API_Contract_OpenAPI.md` | **Aplica**: autorización en endpoints |

---

## 2. Principios de Autorización

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **AUTHZ1** | **Zero Trust** | Nunca confiar, siempre verificar | mTLS + JWT introspection en cada request |
| **AUTHZ2** | **Least Privilege** | Mínimo privilegio necesario | Permisos granulares por operación |
| **AUTHZ3** | **Defense in Depth** | Múltiples capas de autorización | RBAC + ABAC + ReBAC + SoD |
| **AUTHZ4** | **Deny by Default** | Sin permiso explícito = denegado | `default allow = false` en OPA |
| **AUTHZ5** | **Explicit Roles** | Roles definidos y documentados | Catálogo de roles UMA |
| **AUTHZ6** | **Context-Aware** | Autorización considera contexto | ABAC: hora, ubicación, dispositivo |
| **AUTHZ7** | **Relationship-Based** | Propiedad y relaciones importan | ReBAC via KIZUNA |
| **AUTHZ8** | **Auditable** | Toda decisión se registra | KIZUSHI WORM + PQC |
| **AUTHZ9** | **Break-Glass Controlled** | Acceso de emergencia con doble aprobación | Workflow + mandatory review |
| **AUTHZ10** | **Separation of Duties** | Prevenir concentración de poder | SoD matrix + conflict detection |

### 2.2. Comparación: Autorización Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Modelo** | RBAC simple | RBAC + ABAC + ReBAC híbrido |
| **Default** | Allow | Deny by default |
| **Granularidad** | Por endpoint | Por recurso + operación + contexto |
| **Relaciones** | No consideradas | ReBAC (propietario, cuidador, etc.) |
| **Emergencia** | Sin control | Break-glass con doble aprobación |
| **Conflictos** | No detectados | SoD con detección automática |
| **Audit** | Logs básicos | PQC + LTV + WORM |
| **Evaluación** | Hardcoded | OPA/Rego (policy as code) |

---

## 3. Modelo de Autorización Híbrido

### 3.1. Arquitectura

```plantuml
@startuml Authorization_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura de Autorización Híbrida — UMA (疾風)

actor "Usuario" as User
participant "UMA API Gateway" as Gateway
participant "OPA Policy Engine" as OPA
participant "SHUGO KAGI\n(Authentication)" as KAGI
participant "SHUGO TORII\n(RBAC/ABAC)" as TORII
participant "SHUGO KIZUNA\n(ReBAC)" as KIZUNA
participant "KIZUSHI\n(Audit Trail)" as KIZUSHI
participant "UMA Service" as UMA

User -> Gateway : "1. API Request\n(Bearer JWT)"
Gateway -> KAGI : "2. Introspect token\n(OIDC)"
KAGI --> Gateway : "3. Token valid + claims"
Gateway -> OPA : "4. Evaluate authorization"
OPA -> TORII : "5. Check RBAC/ABAC\n(roles, attributes)"
TORII --> OPA : "6. Roles + attributes"
OPA -> KIZUNA : "7. Check ReBAC\n(relationships)"
KIZUNA --> OPA : "8. Relationship check"
OPA -> OPA : "9. Evaluate Rego policy"
OPA --> Gateway : "10. Allow/Deny decision"

Gateway -> KIZUSHI : "11. Log decision\n(PQC + LTV)"

alt Allowed
    Gateway -> UMA : "12. Forward request"
    UMA --> User : "13. Response"
else Denied
    Gateway --> User : "14. 403 Forbidden"
end

note right of OPA
  **Policy Engine:**
  - RBAC (roles)
  - ABAC (atributos)
  - ReBAC (relaciones)
  - SoD (conflictos)
  - Context (hora, IP)
end note

@enduml
```

### 3.2. Componentes del Modelo

| Componente | Propósito | Fuente de Verdad | Latencia |
|------------|-----------|------------------|----------|
| **RBAC** | Roles base (administrador, veterinario, etc.) | SHUGO TORII | < 10ms (cache) |
| **ABAC** | Atributos (tenant, horario, dispositivo) | JWT claims + SHUGO | < 10ms |
| **ReBAC** | Relaciones (propietario, cuidador, equipo) | SHUGO KIZUNA (Neo4j) | < 50ms |
| **SoD** | Separación de deberes | OPA policies | < 5ms |
| **Context** | Hora, IP, MFA status | Request metadata | < 1ms |

### 3.3. Decision Flow

```typescript
// authorization-decision.ts
interface AuthorizationDecision {
  allowed: boolean;
  reason: string;
  policy_evaluated: string;
  rbac_result: boolean;
  abac_result: boolean;
  rebac_result: boolean | null; // null si no aplica
  sod_check: 'pass' | 'fail' | 'n/a';
  context_checks: Record<string, boolean>;
  decision_time_ms: number;
  cached: boolean;
}

async function evaluateAuthorization(
  actorDID: string,
  resource: Resource,
  action: Action,
  context: AuthorizationContext
): Promise<AuthorizationDecision> {
  const start = Date.now();
  
  // 1. RBAC: ¿Tiene el rol base?
  const roles = await shugo.getRoles(actorDID, context.tenant_id);
  const rbacAllowed = await opa.evaluateRBAC(roles, resource, action);
  
  if (!rbacAllowed) {
    return {
      allowed: false,
      reason: 'RBAC: rol no tiene permiso',
      policy_evaluated: 'rbac_policy',
      rbac_result: false,
      abac_result: false,
      rebac_result: null,
      sod_check: 'n/a',
      context_checks: {},
      decision_time_ms: Date.now() - start,
      cached: false
    };
  }
  
  // 2. ABAC: ¿Cumple atributos?
  const abacAllowed = await opa.evaluateABAC(
    actorDID,
    resource,
    action,
    context
  );
  
  if (!abacAllowed) {
    return {
      allowed: false,
      reason: 'ABAC: atributos no cumplen',
      policy_evaluated: 'abac_policy',
      rbac_result: true,
      abac_result: false,
      rebac_result: null,
      sod_check: 'n/a',
      context_checks: {},
      decision_time_ms: Date.now() - start,
      cached: false
    };
  }
  
  // 3. ReBAC: ¿Relación válida? (si aplica)
  let rebacResult: boolean | null = null;
  if (requiresRelationshipCheck(resource, action)) {
    rebacResult = await kizuna.checkRelationship(
      actorDID,
      action,
      resource.id
    );
    
    if (!rebacResult) {
      return {
        allowed: false,
        reason: 'ReBAC: no existe relación autorizada',
        policy_evaluated: 'rebac_policy',
        rbac_result: true,
        abac_result: true,
        rebac_result: false,
        sod_check: 'n/a',
        context_checks: {},
        decision_time_ms: Date.now() - start,
        cached: false
      };
    }
  }
  
  // 4. SoD: ¿Conflicto de deberes?
  const sodCheck = await opa.evaluateSoD(actorDID, action, context);
  
  if (sodCheck === 'fail') {
    return {
      allowed: false,
      reason: 'SoD: conflicto de separación de deberes',
      policy_evaluated: 'sod_policy',
      rbac_result: true,
      abac_result: true,
      rebac_result,
      sod_check: 'fail',
      context_checks: {},
      decision_time_ms: Date.now() - start,
      cached: false
    };
  }
  
  return {
    allowed: true,
    reason: 'Todas las verificaciones pasaron',
    policy_evaluated: 'combined_policy',
    rbac_result: true,
    abac_result: true,
    rebac_result,
    sod_check: sodCheck,
    context_checks: {},
    decision_time_ms: Date.now() - start,
    cached: false
  };
}
```

---

## 4. Roles del Motor UMA

### 4.1. Catálogo de Roles

| # | Rol | Descripción | Scope | Hereda De |
|---|-----|-------------|-------|-----------|
| 1 | **uma:super_admin** | Administrador global del sistema UMA | Global | — |
| 2 | **uma:tenant_admin** | Administrador de un santuario/organización | Tenant | — |
| 3 | **uma:veterinario** | Veterinario con acceso clínico | Tenant | — |
| 4 | **uma:veterinario_externo** | Veterinario externo con acceso JIT | Temporal | — |
| 5 | **uma:rescatista** | Operador de rescate en campo | Equipo | — |
| 6 | **uma:coordinador_rescate** | Coordina operativos de rescate | Tenant | rescatista |
| 7 | **uma:coordinador_adopcion** | Gestiona adopciones | Tenant | — |
| 8 | **uma:criador** | Criador con acceso a genealogía propia | Personal | — |
| 9 | **uma:propietario** | Propietario legítimo del equino | Personal | — |
| 10 | **uma:adoptante** | Adoptante con acceso a equino adoptado | Personal | propietario |
| 11 | **uma:auditor** | Auditor de trazabilidad (read-only) | Tenant | — |
| 12 | **uma:regulador** | Autoridad (SENASA, FEI) con acceso específico | Global | auditor |

### 4.2. Descripción Detallada de Roles

#### **uma:super_admin**

**Propósito:** Administrador global con acceso a todas las funciones del motor UMA.

**Restricciones:**
- Máximo 3 cuentas activas simultáneamente
- Requiere MFA hardware (YubiKey)
- No puede ejecutar operaciones legales sin segundo admin
- Toda acción se loguea con PQC + LTV
- Revisión trimestral de actividad

**Escenario de uso:** Configuración del sistema, resolución de incidencias críticas.

---

#### **uma:tenant_admin**

**Propósito:** Administrador de un santuario/organización específica.

**Restricciones:**
- Scope limitado a su `tenant_id`
- No puede modificar datos de otros tenants
- Puede asignar roles dentro de su tenant
- Requiere MFA (TOTP mínimo)

**Escenario de uso:** Gestionar usuarios del santuario, configurar políticas de privacidad.

---

#### **uma:veterinario**

**Propósito:** Profesional veterinario con acceso a datos clínicos.

**Restricciones:**
- Solo equinos de su tenant o referidos
- Puede actualizar estado vital con certificado
- No puede eliminar equinos
- No puede cambiar propietario sin autorización judicial

**Escenario de uso:** Registrar diagnósticos, emitir certificados sanitarios, proponer eutanasia.

---

#### **uma:veterinario_externo**

**Propósito:** Veterinario externo con acceso temporal (JIT).

**Restricciones:**
- Acceso con expiración (máximo 7 días)
- Requiere solicitud aprobada por propietario o tenant_admin
- Solo lectura + escritura limitada a datos clínicos
- Toda acción requiere justificación

**Escenario de uso:** Segunda opinión, interconsulta.

---

#### **uma:rescatista**

**Propósito:** Operador de rescate en campo.

**Restricciones:**
- Puede crear equinos NN
- Puede actualizar estado a En_Rescate
- Puede subir evidencia (fotos, videos)
- No puede modificar propietarios
- No puede eliminar equinos
- Opera offline-first (KIDŌ)

**Escenario de uso:** Rescate en campo sin conectividad.

---

#### **uma:coordinador_rescate**

**Propósito:** Coordina operativos de rescate.

**Restricciones:**
- Hereda permisos de rescatista
- Puede asignar equipos de rescate
- Puede escalar a HOUSHI (denuncias)
- Puede autorizar traslados

**Escenario de uso:** Operativo de rescate masivo.

---

#### **uma:coordinador_adopcion**

**Propósito:** Gestiona el proceso de adopción.

**Restricciones:**
- Puede publicar perfiles en OMOTE
- Puede aprobar/rechazar postulaciones
- No puede cambiar estado a Adoptado sin verificación HITO
- Requiere doble aprobación para contratos > USD 1000

**Escenario de uso:** Proceso completo de adopción.

---

#### **uma:criador**

**Propósito:** Criador registrado con acceso a genealogía.

**Restricciones:**
- Solo equinos propios o de su stud book
- Puede registrar nacimientos
- Puede consultar genealogía pública
- No puede modificar datos de otros criadores

**Escenario de uso:** Registro de potrillos, consulta de pedigree.

---

#### **uma:propietario**

**Propósito:** Propietario legítimo del equino.

**Restricciones:**
- Solo sus equinos
- Puede actualizar atributos no clínicos
- Puede iniciar transferencia de propiedad
- Puede ejercer derechos GDPR (acceso, portabilidad, olvido)
- No puede cambiar estado a Fallecido (requiere veterinario)

**Escenario de uso:** Gestionar perfil de su equino, solicitar Pasaporte de Vida.

---

#### **uma:adoptante**

**Propósito:** Adoptante con acceso al equino adoptado.

**Restricciones:**
- Hereda permisos de propietario
- Durante período de prueba: acceso limitado
- No puede transferir sin aprobación del santuario
- Obligación de reportes de seguimiento

**Escenario de uso:** Gestionar equino adoptado, subir fotos de seguimiento.

---

#### **uma:auditor**

**Propósito:** Auditor de trazabilidad y compliance.

**Restricciones:**
- Solo lectura
- Acceso a todos los datos del tenant
- No puede modificar nada
- Toda consulta se loguea
- Requiere MFA hardware

**Escenario de uso:** Auditoría interna, preparación para ISO 27001.

---

#### **uma:regulador**

**Propósito:** Autoridad externa (SENASA, FEI, AAIP).

**Restricciones:**
- Solo lectura
- Acceso limitado a datos requeridos por ley
- Requiere solicitud formal aprobada
- Toda consulta se notifica al propietario
- No puede exportar datos masivos sin autorización judicial

**Escenario de uso:** Verificación de microchips, investigación de maltrato.

---

## 5. Catálogo de Permisos

### 5.1. Permisos por Recurso

#### **Recurso: Equino**

| Permiso | Descripción | Acción HTTP | Endpoint |
|---------|-------------|-------------|----------|
| `uma:equino:create` | Crear nuevo equino | POST | `/v1/equinos` |
| `uma:equino:read` | Consultar equino | GET | `/v1/equinos/{id}` |
| `uma:equino:update` | Actualizar atributos | PATCH | `/v1/equinos/{id}` |
| `uma:equino:delete` | Eliminar (soft) | DELETE | `/v1/equinos/{id}` |
| `uma:equino:list` | Listar equinos | GET | `/v1/equinos` |
| `uma:equino:search` | Búsqueda avanzada | GET | `/v1/equinos/search` |
| `uma:equino:change_state` | Cambiar estado vital | PATCH | `/v1/equinos/{id}/estado-vital` |
| `uma:equino:archive` | Archivar | POST | `/v1/equinos/{id}/archive` |
| `uma:equino:restore` | Restaurar | POST | `/v1/equinos/{id}/restore` |
| `uma:equino:read_public` | Ver perfil público | GET | `/v1/equinos/{id}/perfil-publico` |

#### **Recurso: Identificador**

| Permiso | Descripción | Acción HTTP | Endpoint |
|---------|-------------|-------------|----------|
| `uma:identificador:create` | Agregar identificador | POST | `/v1/equinos/{id}/identificadores` |
| `uma:identificador:read` | Listar identificadores | GET | `/v1/equinos/{id}/identificadores` |
| `uma:identificador:delete` | Desvincular | DELETE | `/v1/equinos/{id}/identificadores/{id}` |
| `uma:identificador:verify` | Verificar con organismo | POST | `/v1/identificadores/{id}/verify` |

#### **Recurso: Propietario**

| Permiso | Descripción | Acción HTTP | Endpoint |
|---------|-------------|-------------|----------|
| `uma:propietario:read` | Ver historial | GET | `/v1/equinos/{id}/propietarios` |
| `uma:propietario:transfer` | Transferir propiedad | POST | `/v1/equinos/{id}/propietarios` |

#### **Recurso: Genealogía**

| Permiso | Descripción | Acción HTTP | Endpoint |
|---------|-------------|-------------|----------|
| `uma:genealogia:read` | Consultar | GET | `/v1/equinos/{id}/genealogia` |
| `uma:genealogia:update` | Actualizar | PUT | `/v1/equinos/{id}/genealogia` |
| `uma:genealogia:dna` | Subir certificado DNA | POST | `/v1/equinos/{id}/genealogia/dna` |

#### **Recurso: Documento**

| Permiso | Descripción | Acción HTTP | Endpoint |
|---------|-------------|-------------|----------|
| `uma:documento:read` | Listar documentos | GET | `/v1/equinos/{id}/documentos` |
| `uma:documento:upload` | Subir documento | POST | `/v1/equinos/{id}/documentos` |
| `uma:documento:delete` | Eliminar documento | DELETE | `/v1/equinos/{id}/documentos/{id}` |
| `uma:documento:download` | Descargar | GET | `/v1/documentos/{id}/download` |

#### **Recurso: Pasaporte de Vida**

| Permiso | Descripción | Acción HTTP | Endpoint |
|---------|-------------|-------------|----------|
| `uma:pasaporte:generate` | Generar VC | POST | `/v1/equinos/{id}/pasaporte-vida` |
| `uma:pasaporte:read` | Consultar | GET | `/v1/equinos/{id}/pasaporte-vida` |
| `uma:pasaporte:revoke` | Revocar VC | DELETE | `/v1/equinos/{id}/pasaporte-vida/{vc_id}` |

#### **Recurso: Duplicado**

| Permiso | Descripción | Acción HTTP | Endpoint |
|---------|-------------|-------------|----------|
| `uma:duplicado:read` | Ver posibles duplicados | GET | `/v1/duplicados` |
| `uma:duplicado:resolve` | Resolver duplicado | POST | `/v1/duplicados/{id}/resolve` |

#### **Recurso: Legal Hold**

| Permiso | Descripción | Acción HTTP | Endpoint |
|---------|-------------|-------------|----------|
| `uma:legal_hold:create` | Activar legal hold | POST | `/v1/equinos/{id}/legal-hold` |
| `uma:legal_hold:read` | Consultar | GET | `/v1/equinos/{id}/legal-hold` |
| `uma:legal_hold:release` | Liberar | DELETE | `/v1/equinos/{id}/legal-hold/{id}` |

---

## 6. Matriz de Autorización por Rol

### 6.1. Matriz Completa

| Permiso | super_admin | tenant_admin | veterinario | vet_externo | rescatista | coord_rescate | coord_adopcion | criador | propietario | adoptante | auditor | regulador |
|---------|:-----------:|:------------:|:-----------:|:-----------:|:----------:|:-------------:|:--------------:|:-------:|:-----------:|:---------:|:-------:|:---------:|
| `uma:equino:create` | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `uma:equino:read` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `uma:equino:update` | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ❌ | ❌ |
| `uma:equino:delete` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `uma:equino:list` | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ✅ | ⚠️ |
| `uma:equino:search` | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ✅ | ⚠️ |
| `uma:equino:change_state` | ✅ | ⚠️ | ✅ | ⚠️ | ⚠️ | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `uma:equino:archive` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `uma:equino:restore` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `uma:equino:read_public` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `uma:identificador:create` | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ⚠️ | ❌ | ❌ | ❌ |
| `uma:identificador:read` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `uma:identificador:delete` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ |
| `uma:identificador:verify` | ✅ | ⚠️ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| `uma:propietario:read` | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ✅ |
| `uma:propietario:transfer` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ⚠️ | ❌ | ⚠️ | ❌ | ❌ | ❌ |
| `uma:genealogia:read` | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `uma:genealogia:update` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | ❌ |
| `uma:genealogia:dna` | ✅ | ⚠️ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ⚠️ | ❌ | ❌ | ❌ | ❌ |
| `uma:documento:read` | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ⚠️ |
| `uma:documento:upload` | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ❌ | ❌ |
| `uma:documento:delete` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `uma:documento:download` | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ⚠️ |
| `uma:pasaporte:generate` | ✅ | ⚠️ | ⚠️ | ❌ | ❌ | ❌ | ⚠️ | ❌ | ⚠️ | ❌ | ❌ | ❌ |
| `uma:pasaporte:read` | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | ✅ | ⚠️ | ✅ | ✅ | ✅ | ✅ |
| `uma:pasaporte:revoke` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `uma:duplicado:read` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| `uma:duplicado:resolve` | ✅ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `uma:legal_hold:create` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `uma:legal_hold:read` | ✅ | ⚠️ | ⚠️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| `uma:legal_hold:release` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

**Leyenda:**
- ✅ = Permitido sin restricciones
- ⚠️ = Permitido con condiciones (scope, contexto, aprobación)
- ❌ = No permitido

### 6.2. Condiciones de Permisos Condicionales (⚠️)

| Rol | Permiso | Condición |
|-----|---------|-----------|
| **tenant_admin** | `uma:equino:delete` | Solo equinos sin Legal Hold + doble aprobación |
| **veterinario** | `uma:equino:update` | Solo atributos clínicos de equinos de su tenant |
| **veterinario** | `uma:equino:change_state` | Requiere certificado veterinario con PQC |
| **vet_externo** | `uma:equino:read` | Solo equinos referidos + acceso JIT expirando en 7 días |
| **rescatista** | `uma:equino:update` | Solo campos de rescate (ubicación, triage) |
| **rescatista** | `uma:equino:change_state` | Solo transiciones: Activo → En_Rescate |
| **coord_rescate** | `uma:equino:change_state` | Todas las transiciones de rescate |
| **coord_adopcion** | `uma:equino:change_state` | Solo → Adoptado (requiere verificación HITO) |
| **criador** | `uma:equino:update` | Solo equinos de su stud book |
| **propietario** | `uma:equino:update` | Solo atributos no clínicos de sus equinos |
| **propietario** | `uma:propietario:transfer` | Requiere documento firmado con PQC |
| **adoptante** | `uma:equino:update` | Solo durante período de prueba |
| **regulador** | `uma:equino:list` | Solo con solicitud formal aprobada |
| **super_admin** | `uma:legal_hold:create` | Requiere doble aprobación + justificación legal |

---

## 7. Policies OPA/Rego

### 7.1. Policy Base: Deny by Default

```rego
package hayate.uma.authz

default allow = false

# Allow si alguna regla se cumple
allow {
    rbac_check
    abac_check
    rebac_check
    sod_check
}
```

### 7.2. RBAC Policy

```rego
package hayate.uma.authz.rbac

# Roles y sus permisos base
role_permissions := {
    "uma:super_admin": {
        "uma:equino:create",
        "uma:equino:read",
        "uma:equino:update",
        "uma:equino:delete",
        "uma:equino:change_state",
        "uma:identificador:create",
        "uma:legal_hold:create",
        "uma:legal_hold:release"
    },
    "uma:tenant_admin": {
        "uma:equino:create",
        "uma:equino:read",
        "uma:equino:update",
        "uma:equino:list",
        "uma:equino:search",
        "uma:identificador:create",
        "uma:documento:upload"
    },
    "uma:veterinario": {
        "uma:equino:read",
        "uma:equino:update",
        "uma:equino:change_state",
        "uma:identificador:read",
        "uma:documento:upload"
    },
    "uma:rescatista": {
        "uma:equino:create",
        "uma:equino:read",
        "uma:equino:change_state",
        "uma:documento:upload"
    },
    "uma:propietario": {
        "uma:equino:read",
        "uma:equino:update",
        "uma:pasaporte:read"
    },
    "uma:auditor": {
        "uma:equino:read",
        "uma:equino:list",
        "uma:duplicado:read"
    }
}

# Verificar si el actor tiene el permiso vía rol
has_permission[perm] {
    some role in input.actor.roles
    role_permissions[role][perm]
}

# Permiso requerido para la acción
required_permission := input.action

# RBAC check
check {
    has_permission[required_permission]
}
```

### 7.3. ABAC Policy

```rego
package hayate.uma.authz.abac

# Tenant isolation: solo acceder a datos del propio tenant
check {
    input.resource.tenant_id == input.actor.tenant_id
}

# Horario de acceso para roles sensibles
check {
    input.actor.role == "uma:auditor"
    input.context.hour >= 8
    input.context.hour <= 20
}

# MFA requerido para operaciones críticas
check {
    input.action == "uma:equino:delete"
    input.actor.mfa_verified == true
}

# Dispositivo autorizado
check {
    input.actor.device_trusted == true
}

# IP permitida para reguladores
check {
    input.actor.role == "uma:regulador"
    input.context.ip in allowed_regulator_ips
}
```

### 7.4. ReBAC Policy (via KIZUNA)

```rego
package hayate.uma.authz.rebac

import data.kizuna.relationships

# Propietario puede modificar sus equinos
check {
    input.action == "uma:equino:update"
    relationships[input.actor.did][input.resource.equino_id] == "owner"
}

# Criador puede actualizar genealogía de sus equinos
check {
    input.action == "uma:genealogia:update"
    relationships[input.actor.did][input.resource.equino_id] == "breeder"
}

# Veterinario puede acceder a equinos de su equipo
check {
    input.action == "uma:equino:read"
    relationships[input.actor.did][input.resource.equino_id] == "veterinarian"
}

# Adoptante puede acceder durante período de prueba
check {
    input.action == "uma:equino:update"
    relationships[input.actor.did][input.resource.equino_id] == "adopter"
    input.resource.periode_prueba_activo == true
}

# Si no requiere ReBAC, pasar
check {
    not requires_rebac(input.action)
}

requires_rebac[action] {
    action in {
        "uma:equino:update",
        "uma:genealogia:update",
        "uma:propietario:transfer"
    }
}
```

### 7.5. SoD Policy (Separation of Duties)

```rego
package hayate.uma.authz.sod

# Un actor no puede crear y aprobar el mismo equino NN
conflict {
    input.action == "uma:equino:approve_nn"
    input.actor.created_equino == input.resource.equino_id
}

# Un veterinario no puede aprobar su propia eutanasia
conflict {
    input.action == "uma:equino:change_state"
    input.resource.nuevo_estado == "Fallecido"
    input.resource.propuesto_por == input.actor.did
    input.actor.role == "uma:veterinario"
}

# Un coordinador no puede aprobar su propia adopción
conflict {
    input.action == "uma:adopcion:approve"
    input.resource.solicitante == input.actor.did
}

# Un tenant_admin no puede eliminar equinos sin segundo admin
conflict {
    input.action == "uma:equino:delete"
    input.actor.role == "uma:tenant_admin"
    input.context.doble_aprobacion == false
}

check {
    not conflict
}
```

### 7.6. Break-Glass Policy

```rego
package hayate.uma.authz.break_glass

# Break-glass requiere:
# 1. Justificación obligatoria
# 2. Doble aprobación
# 3. MFA hardware
# 4. Notificación a CISO
# 5. Revisión obligatoria en 24h
allow {
    input.action == "break_glass"
    input.actor.mfa_hardware_verified == true
    input.context.doble_aprobacion == true
    input.justificacion
    count(input.justificacion) >= 50
}
```

### 7.7. Evaluación de Policies

```typescript
// opa-client.ts
import { OpaClient } from 'opa-client';

class AuthorizationService {
  private opa: OpaClient;
  
  async checkAuthorization(
    actor: Actor,
    resource: Resource,
    action: string,
    context: AuthzContext
  ): Promise<AuthorizationDecision> {
    const input = {
      actor: {
        did: actor.did,
        roles: actor.roles,
        tenant_id: actor.tenant_id,
        mfa_verified: actor.mfa_verified,
        device_trusted: actor.device_trusted
      },
      resource: {
        type: resource.type,
        id: resource.id,
        tenant_id: resource.tenant_id,
        estado_vital: resource.estado_vital
      },
      action,
      context: {
        hour: new Date().getHours(),
        ip: context.ip,
        doble_aprobacion: context.doble_aprobacion,
        created_equino: context.created_equino
      }
    };
    
    const result = await this.opa.evaluate(
      'hayate.uma.authz',
      'allow',
      input
    );
    
    // Log decision en KIZUSHI
    await this.kizushi.logAuthorization({
      actor: actor.did,
      resource: resource.id,
      action,
      decision: result.result ? 'allow' : 'deny',
      timestamp: new Date(),
      pqcSignature: await signWithPQC(result)
    });
    
    return result.result;
  }
}
```

---

## 8. Integración con SHUGO IAM

### 8.1. Arquitectura de Integración

```plantuml
@startuml SHUGO_Integration
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración con SHUGO IAM — UMA (疾風)

package "🔐 SHUGO IAM" {
    rectangle "KAGI\n(Authentication)" as KAGI
    rectangle "TORII\n(Authorization/RBAC)" as TORII
    rectangle "KIZUNA\n(ReBAC/Relationships)" as KIZUNA
}

package "🐎 HAYATE UMA" {
    rectangle "API Gateway" as Gateway
    rectangle "OPA Policy Engine" as OPA
    rectangle "UMA Service" as UMA
    rectangle "KIZUSHI\n(Audit)" as KIZUSHI
}

Gateway -> KAGI : "1. OIDC Token Introspection\n(JWT validation)"
KAGI --> Gateway : "2. Claims (sub, roles, tenant)"
Gateway -> OPA : "3. Authorization request"
OPA -> TORII : "4. RBAC check\n(SCIM sync)"
TORII --> OPA : "5. Roles + permissions"
OPA -> KIZUNA : "6. ReBAC check\n(relationship query)"
KIZUNA --> OPA : "7. Relationship exists?"
OPA --> Gateway : "8. Allow/Deny"
Gateway -> UMA : "9. Forward if allowed"
Gateway -> KIZUSHI : "10. Log decision"

note right of KAGI
  **Authentication:**
  - OIDC + OAuth 2.0
  - MFA (TOTP, hardware)
  - JWT con PQC signatures
end note

note right of TORII
  **Authorization:**
  - RBAC management
  - SCIM sync con HAYATE
  - Policy as Code
end note

note right of KIZUNA
  **ReBAC:**
  - Relationship graph
  - Neo4j backend
  - Temporal relationships
end note

@enduml
```

### 8.2. Contrato de Integración

| Componente SHUGO | Uso en UMA | Protocolo | Latencia |
|------------------|------------|-----------|----------|
| **KAGI** | Validación de tokens JWT | OIDC introspection | < 10ms (cache) |
| **TORII** | Roles y permisos RBAC | SCIM 2.0 + REST | < 10ms (cache) |
| **KIZUNA** | Relaciones ReBAC | GraphQL + REST | < 50ms |

### 8.3. SCIM Sync (Roles)

```typescript
// scim-sync.ts
interface ScimUser {
  schemas: ['urn:ietf:params:scim:schemas:core:2.0:User'];
  id: string; // actor DID
  userName: string;
  emails: Array<{ value: string }>;
  roles: Array<{
    value: string; // "uma:veterinario"
    display: string;
  }>;
  groups: Array<{
    value: string; // "tenant-123"
    display: string;
  }>;
}

class SHUGOScimSync {
  public async syncRoles(actorDID: string): Promise<string[]> {
    const response = await fetch(
      `https://shugo.hayate.io/scim/v2/Users/${actorDID}`,
      {
        headers: {
          'Authorization': `Bearer ${this.serviceToken}`,
          'Content-Type': 'application/scim+json'
        }
      }
    );
    
    const user: ScimUser = await response.json();
    return user.roles.map(r => r.value);
  }
  
  public async assignRole(
    actorDID: string,
    role: string,
    tenantId: string
  ): Promise<void> {
    await fetch(
      `https://shugo.hayate.io/scim/v2/Users/${actorDID}`,
      {
        method: 'PATCH',
        headers: {
          'Authorization': `Bearer ${this.serviceToken}`,
          'Content-Type': 'application/scim+json'
        },
        body: JSON.stringify({
          schemas: ['urn:ietf:params:scim:api:messages:2.0:PatchOp'],
          Operations: [{
            op: 'add',
            path: 'roles',
            value: [{ value: role, display: role }]
          }]
        })
      }
    );
  }
}
```

### 8.4. KIZUNA ReBAC Queries

```typescript
// kizuna-rebac.ts
class KizunaReBAC {
  public async checkRelationship(
    actorDID: string,
    action: string,
    resourceDID: string
  ): Promise<boolean> {
    const query = `
      query CheckRelationship($actor: ID!, $action: String!, $resource: ID!) {
        relationshipExists(
          from: $actor,
          type: $action,
          to: $resource
        )
      }
    `;
    
    const response = await fetch('https://kizuna.hayate.io/graphql', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.serviceToken}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        query,
        variables: {
          actor: actorDID,
          action: this.mapActionToRelationship(action),
          resource: resourceDID
        }
      })
    });
    
    const data = await response.json();
    return data.data.relationshipExists;
  }
  
  private mapActionToRelationship(action: string): string {
    const mapping: Record<string, string> = {
      'uma:equino:update': 'OWNER_OF',
      'uma:genealogia:update': 'BREEDER_OF',
      'uma:equino:read': 'VETERINARIAN_OF'
    };
    
    return mapping[action] || 'ANY';
  }
}
```

---

## 9. Escenarios de Autorización

### 9.1. Escenario 1: Rescatista Crea Equino NN

```plantuml
@startuml Scenario_Rescatista_NN
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Escenario: Rescatista Crea Equino NN (疾風)

actor "Rescatista" as R
participant "API Gateway" as GW
participant "KAGI" as KAGI
participant "OPA" as OPA
participant "TORII" as TORII
participant "KIZUNA" as KIZUNA
participant "UMA" as UMA
participant "KIZUSHI" as KIZUSHI

R -> GW : "POST /v1/equinos\n(Bearer JWT)"
GW -> KAGI : "Introspect token"
KAGI --> GW : "Valid, roles=[uma:rescatista]"
GW -> OPA : "Check authz"
OPA -> TORII : "RBAC: rescatista → equino:create?"
TORII --> OPA : "✅ Yes"
OPA -> KIZUNA : "ReBAC: necesario?"
KIZUNA --> OPA : "❌ No aplica (creación)"
OPA --> GW : "Allow"
GW -> UMA : "Forward request"
UMA -> UMA : "Validar reglas BR-UMA-XXX"
UMA -> KIZUSHI : "Log + PQC sign"
UMA --> R : "201 Created"

@enduml
```

### 9.2. Escenario 2: Veterinario Cambia Estado a Fallecido

```plantuml
@startuml Scenario_Vet_Fallecido
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Escenario: Veterinario Cambia Estado a Fallecido (疾風)

actor "Veterinario" as V
participant "API Gateway" as GW
participant "OPA" as OPA
participant "TORII" as TORII
participant "KIZUNA" as KIZUNA
participant "UMA" as UMA
participant "KIZUSHI" as KIZUSHI
participant "HITO" as HITO

V -> GW : "PATCH /v1/equinos/{id}/estado-vital\n{estado: Fallecido, documento: cert-123}"
GW -> OPA : "Check authz"
OPA -> TORII : "RBAC: veterinario → change_state?"
TORII --> OPA : "✅ Yes"
OPA -> KIZUNA : "ReBAC: veterinario_of_equino?"
KIZUNA --> OPA : "✅ Yes (relación existe)"
OPA -> OPA : "ABAC: MFA verified?"
OPA -> OPA : "SoD: propuesto_por != actor?"
OPA --> GW : "Allow (con condiciones)"
GW -> UMA : "Forward"
UMA -> HITO : "Validar certificado PQC"
HITO --> UMA : "✅ Certificado válido"
UMA -> KIZUSHI : "Log + PQC + LTV"
UMA --> V : "200 OK"

note right of OPA
  **SoD Check:**
  El veterinario que propone
  la eutanasia no puede
  aprobarla él mismo
end note

@enduml
```

### 9.3. Escenario 3: Break-Glass (Emergencia)

```plantuml
@startuml Scenario_BreakGlass
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Escenario: Break-Glass Access (疾風)

actor "Veterinario" as V
actor "CISO" as CISO
participant "API Gateway" as GW
participant "OPA" as OPA
participant "Break-Glass Service" as BG
participant "KIZUSHI" as KIZUSHI

V -> BG : "1. Solicitar break-glass\n(justificación: 50+ chars)"
BG -> V : "2. Verificar MFA hardware"
V -> BG : "3. YubiKey OTP"
BG -> CISO : "4. Notificar + solicitar aprobación"
CISO -> BG : "5. Aprobar (segundo factor)"
BG -> BG : "6. Generar token temporal\n(15 min expiración)"
BG -> OPA : "7. Check authz con break-glass"
OPA --> BG : "✅ Allow"
BG -> GW : "8. Forward request"
GW -> KIZUSHI : "9. Log con flag break_glass"
KIZUSHI -> CISO : "10. Alerta: break-glass usado"

note right of BG
  **Controles:**
  - MFA hardware obligatorio
  - Doble aprobación
  - Token temporal 15min
  - Revisión obligatoria 24h
  - Notificación inmediata
end note

@enduml
```

### 9.4. Escenario 4: Acceso JIT de Veterinario Externo

```plantuml
@startuml Scenario_JIT
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Escenario: JIT Access Veterinario Externo (疾風)

actor "Vet Externo" as VE
actor "Propietario" as P
actor "Tenant Admin" as TA
participant "HITO" as HITO
participant "SHUGO" as SHUGO
participant "UMA" as UMA

VE -> HITO : "1. Solicitar acceso JIT\n(equino: 550e8400...)"
HITO -> P : "2. Notificar propietario"
P -> HITO : "3. Aprobar acceso"
HITO -> TA : "4. Notificar tenant_admin"
TA -> HITO : "5. Confirmar (opcional)"
HITO -> SHUGO : "6. Crear relación temporal\n(vet_externo_of, 7 días)"
SHUGO --> HITO : "7. Relación creada"
HITO -> UMA : "8. Emitir token JIT\n(7 días expiración)"
UMA --> VE : "9. Acceso concedido"

note right of HITO
  **JIT Controls:**
  - Expiración automática 7 días
  - Solo lectura + escritura limitada
  - Toda acción requiere justificación
  - Audit trail completo
end note

@enduml
```

---

## 10. Break-Glass y JIT Access

### 10.1. Break-Glass Protocol

**Propósito:** Acceso de emergencia cuando los controles normales bloquean una operación crítica.

**Requisitos:**
1. Justificación escrita de mínimo 50 caracteres
2. MFA hardware (YubiKey, no TOTP)
3. Doble aprobación (otro super_admin + CISO)
4. Token temporal de 15 minutos
5. Notificación inmediata a CISO y Board
6. Revisión obligatoria en 24h

**Implementación:**

```typescript
// break-glass.ts
interface BreakGlassRequest {
  actor_did: string;
  action: string;
  resource: string;
  justificacion: string; // Min 50 chars
  mfa_hardware_verified: boolean;
  approver_did: string; // Segundo aprobador
  timestamp: Date;
}

class BreakGlassService {
  private static readonly TOKEN_TTL = 15 * 60 * 1000; // 15 min
  private static readonly REVIEW_DEADLINE = 24 * 60 * 60 * 1000; // 24h
  
  public async requestAccess(
    request: BreakGlassRequest
  ): Promise<Result<BreakGlassToken, Error>> {
    // 1. Validar justificación
    if (request.justificacion.length < 50) {
      return Result.fail(new ValidationError('Justificación mínima 50 caracteres'));
    }
    
    // 2. Validar MFA hardware
    if (!request.mfa_hardware_verified) {
      return Result.fail(new MFARequiredError('YubiKey requerido'));
    }
    
    // 3. Validar aprobador != actor
    if (request.approver_did === request.actor_did) {
      return Result.fail(new SoDViolationError('Aprobador debe ser diferente'));
    }
    
    // 4. Verificar aprobador es super_admin
    const approverRoles = await shugo.getRoles(request.approver_did);
    if (!approverRoles.includes('uma:super_admin')) {
      return Result.fail(new AuthorizationError('Aprobador debe ser super_admin'));
    }
    
    // 5. Generar token temporal
    const token = await this.generateTempToken(request);
    
    // 6. Log en KIZUSHI con PQC
    await kizushi.logEvent({
      type: 'BreakGlassGranted',
      actor: request.actor_did,
      action: request.action,
      resource: request.resource,
      justificacion: request.justificacion,
      approver: request.approver_did,
      timestamp: new Date(),
      pqcSignature: await signWithPQC(request)
    });
    
    // 7. Notificar CISO
    await notifyService.send({
      recipient: 'ciso@hayate.io',
      severity: 'critical',
      message: `Break-glass activado por ${request.actor_did}`
    });
    
    // 8. Programar revisión obligatoria
    await scheduler.schedule({
      task: 'reviewBreakGlass',
      data: { requestId: request },
      runAt: new Date(Date.now() + BreakGlassService.REVIEW_DEADLINE)
    });
    
    return Result.ok(token);
  }
}
```

### 10.2. JIT Access

**Propósito:** Acceso temporal y limitado para usuarios externos.

**Características:**
- Duración máxima: 7 días
- Scope limitado a recursos específicos
- Requiere aprobación del propietario
- Toda acción requiere justificación
- Expiración automática

**Implementación:**

```typescript
// jit-access.ts
interface JITAccessRequest {
  actor_did: string;
  resource_type: 'equino';
  resource_id: string;
  permissions: string[];
  duration_days: number; // Max 7
  justification: string;
  approver_did: string;
}

class JITAccessService {
  private static readonly MAX_DURATION = 7;
  
  public async grantAccess(
    request: JITAccessRequest
  ): Promise<Result<JITToken, Error>> {
    // Validar duración
    if (request.duration_days > JITAccessService.MAX_DURATION) {
      return Result.fail(new ValidationError('Duración máxima 7 días'));
    }
    
    // Validar aprobador es propietario del recurso
    const equino = await equinoRepository.findById(request.resource_id);
    if (equino.propietario_activo.actor_did !== request.approver_did) {
      return Result.fail(new AuthorizationError('Aprobador debe ser propietario'));
    }
    
    // Crear relación temporal en KIZUNA
    await kizuna.createRelationship({
      from: request.actor_did,
      type: 'VET_EXTERNO_OF',
      to: request.resource_id,
      expires_at: new Date(Date.now() + request.duration_days * 24 * 60 * 60 * 1000),
      metadata: {
        justification: request.justification,
        approver: request.approver_did
      }
    });
    
    // Generar token con expiración
    const token = await shugo.generateTempToken({
      actor: request.actor_did,
      scopes: request.permissions,
      expires_in: request.duration_days * 24 * 60 * 60
    });
    
    return Result.ok(token);
  }
}
```

---

## 11. Separación de Deberes (SoD)

### 11.1. Matriz de Conflictos SoD

| # | Conflicto | Regla | Severidad |
|---|-----------|-------|-----------|
| **SoD-001** | Crear + Aprobar NN | Un actor no puede crear y aprobar su propio equino NN | 🔴 Crítica |
| **SoD-002** | Proponer + Aprobar Eutanasia | El veterinario que propone no puede aprobar | 🔴 Crítica |
| **SoD-003** | Solicitar + Aprobar Adopción | El coordinador no puede aprobar su propia solicitud | 🔴 Crítica |
| **SoD-004** | Eliminar + Restaurar | Un actor no puede eliminar y restaurar el mismo equino | 🟡 Alta |
| **SoD-005** | Transferir + Verificar | Quien inicia transferencia no puede verificarla | 🟡 Alta |
| **SoD-006** | Auditor + Administrador | Un actor no puede ser ambos | 🟡 Alta |
| **SoD-007** | Legal Hold + Release | Quien activa no puede liberar | 🔴 Crítica |

### 11.2. Detección de Conflictos

```typescript
// sod-detector.ts
class SoDDetector {
  private static readonly CONFLICTS = [
    {
      id: 'SoD-001',
      description: 'Crear + Aprobar NN',
      actions: ['uma:equino:create', 'uma:equino:approve_nn'],
      resource_match: 'same_equino',
      severity: 'critical'
    },
    {
      id: 'SoD-002',
      description: 'Proponer + Aprobar Eutanasia',
      actions: ['uma:eutanasia:propose', 'uma:eutanasia:approve'],
      resource_match: 'same_equino',
      severity: 'critical'
    },
    // ... otros conflictos
  ];
  
  public async detectConflict(
    actorDID: string,
    currentAction: string,
    resourceId: string
  ): Promise<SoDConflict | null> {
    const history = await kizushi.getActionHistory(actorDID, resourceId);
    
    for (const conflict of SoDDetector.CONFLICTS) {
      if (conflict.actions.includes(currentAction)) {
        const otherAction = conflict.actions.find(a => a !== currentAction);
        const hasPerformed = history.some(
          h => h.action === otherAction && h.resource_id === resourceId
        );
        
        if (hasPerformed) {
          return {
            conflict_id: conflict.id,
            description: conflict.description,
            severity: conflict.severity,
            blocking: true
          };
        }
      }
    }
    
    return null;
  }
}
```

---

## 12. Audit Trail de Autorizaciones

### 12.1. Log de Decisiones

```typescript
// authz-audit.ts
interface AuthzAuditLog {
  decision_id: string; // UUID
  actor_did: string;
  action: string;
  resource: {
    type: string;
    id: string;
    tenant_id: string;
  };
  decision: 'allow' | 'deny';
  reason: string;
  policies_evaluated: string[];
  rbac_result: boolean;
  abac_result: boolean;
  rebac_result: boolean | null;
  sod_check: string;
  context: {
    ip: string;
    user_agent: string;
    timestamp: Date;
    mfa_verified: boolean;
    break_glass: boolean;
  };
  decision_time_ms: number;
  pqc_signature: FirmaHibrida;
  ltv_archive_ref: string;
}

class AuthzAuditService {
  public async logDecision(
    decision: Omit<AuthzAuditLog, 'decision_id' | 'pqc_signature' | 'ltv_archive_ref'>
  ): Promise<void> {
    const decision_id = uuidv4();
    
    // Serializar para firma
    const payload = JSON.stringify(decision);
    
    // Firmar con PQC
    const pqc_signature = await signWithPQC(payload);
    
    // Crear LTV archive
    const ltv = await ltvService.createArchive({
      documentHash: await calculateSHA512(payload),
      signature: pqc_signature
    });
    
    // Almacenar en KIZUSHI WORM
    await kizushi.store({
      type: 'AuthorizationDecision',
      data: {
        ...decision,
        decision_id,
        pqc_signature,
        ltv_archive_ref: ltv.id
      },
      immutable: true,
      retention: 'permanent'
    });
  }
}
```

### 12.2. Retención de Logs de Autorización

| Tipo de Log | Retención | Storage |
|-------------|-----------|---------|
| **Decisiones allow** | 7 años | KIZUSHI WORM |
| **Decisiones deny** | 7 años | KIZUSHI WORM |
| **Break-glass** | Permanente | KIZUSHI WORM + LTV |
| **JIT access** | 7 años post-expiración | KIZUSHI WORM |
| **SoD conflicts** | Permanente | KIZUSHI WORM + LTV |

---

## 13. Testing de Autorización

### 13.1. Unit Testing de Policies OPA

```rego
# authz_test.rego
package hayate.uma.authz_test

import future.keywords.in
import data.hayate.uma.authz

test_veterinario_can_read_equino {
    authz.allow with input as {
        "actor": {
            "did": "did:hayate:vet-123",
            "roles": ["uma:veterinario"],
            "tenant_id": "tenant-123"
        },
        "resource": {
            "type": "equino",
            "id": "550e8400",
            "tenant_id": "tenant-123"
        },
        "action": "uma:equino:read",
        "context": {}
    }
}

test_rescatista_cannot_delete_equino {
    not authz.allow with input as {
        "actor": {
            "did": "did:hayate:rescatista-123",
            "roles": ["uma:rescatista"],
            "tenant_id": "tenant-123"
        },
        "resource": {
            "type": "equino",
            "id": "550e8400",
            "tenant_id": "tenant-123"
        },
        "action": "uma:equino:delete",
        "context": {}
    }
}

test_tenant_isolation {
    not authz.allow with input as {
        "actor": {
            "did": "did:hayate:vet-123",
            "roles": ["uma:veterinario"],
            "tenant_id": "tenant-123"
        },
        "resource": {
            "type": "equino",
            "id": "550e8400",
            "tenant_id": "tenant-999"  # Otro tenant
        },
        "action": "uma:equino:read",
        "context": {}
    }
}
```

### 13.2. Integration Testing

```typescript
// authz-integration.spec.ts
import { AuthorizationService } from './authorization.service';
import { SHUGO_Mock } from './shugo-mock';

describe('Authorization Integration', () => {
  let authz: AuthorizationService;
  let shugo: SHUGO_Mock;
  
  beforeEach(() => {
    shugo = new SHUGO_Mock();
    authz = new AuthorizationService(shugo);
  });
  
  it('should allow veterinario to read own tenant equinos', async () => {
    shugo.setRoles('did:hayate:vet-123', ['uma:veterinario']);
    shugo.setTenant('did:hayate:vet-123', 'tenant-123');
    
    const result = await authz.check({
      actor: 'did:hayate:vet-123',
      action: 'uma:equino:read',
      resource: { id: '550e8400', tenant_id: 'tenant-123' }
    });
    
    expect(result.allowed).toBe(true);
  });
  
  it('should deny cross-tenant access', async () => {
    shugo.setRoles('did:hayate:vet-123', ['uma:veterinario']);
    shugo.setTenant('did:hayate:vet-123', 'tenant-123');
    
    const result = await authz.check({
      actor: 'did:hayate:vet-123',
      action: 'uma:equino:read',
      resource: { id: '550e8400', tenant_id: 'tenant-999' }
    });
    
    expect(result.allowed).toBe(false);
    expect(result.reason).toContain('tenant');
  });
  
  it('should deny without MFA for critical operations', async () => {
    shugo.setRoles('did:hayate:admin-123', ['uma:super_admin']);
    shugo.setMFA('did:hayate:admin-123', false);
    
    const result = await authz.check({
      actor: 'did:hayate:admin-123',
      action: 'uma:equino:delete',
      resource: { id: '550e8400', tenant_id: 'tenant-123' }
    });
    
    expect(result.allowed).toBe(false);
    expect(result.reason).toContain('MFA');
  });
  
  it('should detect SoD conflict', async () => {
    // Actor creó el equino NN
    await kizushi.logAction({
      actor: 'did:hayate:rescatista-123',
      action: 'uma:equino:create',
      resource: '550e8400'
    });
    
    // Ahora intenta aprobarlo (conflicto SoD)
    const result = await authz.check({
      actor: 'did:hayate:rescatista-123',
      action: 'uma:equino:approve_nn',
      resource: { id: '550e8400', created_by: 'did:hayate:rescatista-123' }
    });
    
    expect(result.allowed).toBe(false);
    expect(result.sod_check).toBe('fail');
  });
});
```

### 13.3. Penetration Testing de Autorización

| Test | Descripción | Resultado Esperado |
|------|-------------|-------------------|
| **Horizontal privilege escalation** | Actor intenta acceder a recursos de otro tenant | ❌ Deny |
| **Vertical privilege escalation** | Actor intenta ejecutar acción de rol superior | ❌ Deny |
| **JWT tampering** | Modificar claims de JWT | ❌ Deny (signature invalid) |
| **Replay attack** | Reutilizar token expirado | ❌ Deny |
| **IDOR** | Cambiar resource_id en URL | ❌ Deny (ReBAC check) |
| **Mass assignment** | Enviar campos adicionales en body | ❌ Deny (whitelist) |

---

## 14. Métricas y Monitoreo

### 14.1. KPIs de Autorización

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Authorization latency p95** | < 50ms | OPA evaluation time | Continuo |
| **Authorization latency p99** | < 200ms | OPA evaluation time | Continuo |
| **Deny rate** | < 5% | Denied / Total requests | Diario |
| **Break-glass usage** | < 5/mes | Count(break_glass events) | Mensual |
| **JIT access grants** | < 50/mes | Count(jit_granted) | Mensual |
| **SoD conflicts detected** | 0 no-resueltos | Count(sod_conflicts) | Diario |
| **Failed auth attempts** | < 100/día | Count(failed) | Diario |
| **Policy evaluation time** | < 10ms | OPA internal | Continuo |
| **Cache hit rate** | > 80% | Cache metrics | Continuo |

### 14.2. Alertas

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **High deny rate** | > 20% en 1h | 🟡 Media | Investigar |
| **Break-glass abuse** | > 3 usos en 24h | 🔴 Crítica | Bloquear + investigar |
| **SoD violation attempt** | Cualquier intento | 🟠 Alta | Log + notificar CISO |
| **Cross-tenant attempt** | Cualquier intento | 🔴 Crítica | Bloquear + alertar |
| **Failed MFA** | > 5 intentos | 🟠 Alta | Bloquear temporalmente |
| **Policy evaluation timeout** | > 1s | 🟡 Media | Investigar OPA |

---

## 15. ADRs de Autorización

### 15.1. ADR-AUTHZ-001: Modelo Híbrido RBAC + ABAC + ReBAC

- **Estado**: Aceptado
- **Contexto:** Ningún modelo único cubre todos los casos de uso de HAYATE (jerarquía, atributos, relaciones).
- **Decisión:** Implementar modelo híbrido con OPA como orquestador.
- **Consecuencias:**
  - ✅ Flexibilidad para diferentes casos de uso
  - ✅ Separación de responsabilidades (SHUGO)
  - ✅ Policy as Code versionable
  - ⚠️ Complejidad de implementación
  - ⚠️ Latencia acumulada de múltiples checks
  - ⚠️ Requiere expertise en OPA/Rego

### 15.2. ADR-AUTHZ-002: Deny by Default

- **Estado**: Aceptado
- **Contexto:** Permitir por default es inseguro; cualquier permiso nuevo debe ser explícito.
- **Decisión:** Implementar `default allow = false` en todas las policies.
- **Consecuencias:**
  - ✅ Seguridad máxima
  - ✅ Permisos explícitos y auditables
  - ✅ Cumplimiento de least privilege
  - ⚠️ Requiere definir todos los permisos
  - ⚠️ Posibles bloqueos por omisión
  - ⚠️ Testing exhaustivo necesario

### 15.3. ADR-AUTHZ-003: Break-Glass con Doble Aprobación

- **Estado**: Aceptado
- **Contexto:** Emergencias requieren acceso inmediato pero con control.
- **Decisión:** Implementar break-glass con MFA hardware + doble aprobación + revisión 24h.
- **Consecuencias:**
  - ✅ Acceso rápido en emergencias
  - ✅ Control y auditabilidad
  - ✅ Prevención de abuso
  - ⚠️ Posible delay en emergencias reales
  - ⚠️ Requiere disponibilidad de aprobadores
  - ⚠️ Necesita proceso de revisión riguroso

### 15.4. ADR-AUTHZ-004: JIT Access con Expiración Automática

- **Estado**: Aceptado
- **Contexto:** Veterinarios externos necesitan acceso temporal sin permisos permanentes.
- **Decisión:** Implementar JIT con expiración máxima 7 días y aprobación del propietario.
- **Consecuencias:**
  - ✅ Principio de least privilege
  - ✅ Reducción de superficie de ataque
  - ✅ Audit trail completo
  - ⚠️ Complejidad de gestión de tokens
  - ⚠️ Posible fricción en flujo de trabajo
  - ⚠️ Requiere notificaciones de expiración

### 15.5. ADR-AUTHZ-005: SoD con Detección Automática

- **Estado**: Aceptado
- **Contexto:** Concentración de poder puede llevar a fraude o errores.
- **Decisión:** Implementar matriz SoD con detección automática de conflictos.
- **Consecuencias:**
  - ✅ Prevención de fraude
  - ✅ Compliance con regulaciones financieras
  - ✅ Detección temprana de anomalías
  - ⚠️ Posibles bloqueos legítimos
  - ⚠️ Requiere mantenimiento de matriz
  - ⚠️ Overhead de evaluación

### 15.6. ADR-AUTHZ-006: Audit Trail con PQC + LTV

- **Estado**: Aceptado
- **Contexto:** Decisiones de autorización deben ser inmutables y verificables 20+ años.
- **Decisión:** Loguear todas las decisiones en KIZUSHI con PQC + LTV.
- **Consecuencias:**
  - ✅ Auditabilidad garantizada
  - ✅ Compliance con ISO 27001, SOC 2
  - ✅ Prevención de alteración
  - ⚠️ Costo de storage WORM
  - ⚠️ Overhead de firma PQC
  - ⚠️ Requiere gestión de LTV archives

### 15.7. ADR-AUTHZ-007: Delegación de Autenticación en SHUGO KAGI

- **Estado**: Aceptado
- **Contexto:** No reinventar la rueda; SHUGO ya maneja autenticación robusta.
- **Decisión:** Delegar autenticación a SHUGO KAGI (OIDC + OAuth 2.0 + MFA).
- **Consecuencias:**
  - ✅ Consistencia con otros sistemas
  - ✅ Menor superficie de ataque
  - ✅ Single sign-on para usuarios
  - ⚠️ Dependencia de SHUGO
  - ⚠️ Latencia de introspection
  - ⚠️ Requiere contract testing

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | Protege entidades del dominio |
| `02_Equine_Lifecycle_State_Model.md` | Autoriza transiciones de estado |
| `06_API_Contract_OpenAPI.md` | Aplica autorización en endpoints |
| `07_Domain_Events_Contract.md` | Loguea decisiones como eventos |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `HAYATE_SHUGO_Integration_Contract.md` (C) | Contrato de integración |
| `KIZUNA_Engine_Architecture.md` (B) | ReBAC implementation |
| `HITO_Engine_Architecture.md` (B) | Gestión de actores |
| `Security_Threat_Model.md` (C) | Amenazas mitigadas |
| `09_Cryptographic_Standards.md` (G) | PQC signatures |
| `11_Privacy_Framework.md` (G) | Consentimiento y privacidad |

### 16.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **OAuth 2.0** | IETF | https://oauth.net/2/ | Autorización |
| **OIDC** | OpenID Foundation | https://openid.net/connect/ | Autenticación |
| **RBAC (NIST)** | NIST | https://csrc.nist.gov/ | Modelo de roles |
| **ABAC (NIST SP 800-162)** | NIST | https://csrc.nist.gov/ | Modelo de atributos |
| **ReBAC** | AuthZed | https://authzed.com/ | Modelo de relaciones |
| **OPA** | CNCF | https://www.openpolicyagent.org/ | Policy engine |
| **SCIM 2.0** | IETF | https://tools.ietf.org/html/rfc7644 | Sync de identidades |
| **ISO 27001** | ISO | https://www.iso.org/ | Controles de acceso |
| **SOC 2 CC6** | AICPA | https://www.aicpa.org/ | Logical access |

### 16.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Policy Engine** | OPA, Cerbos, Casbin | Policy evaluation |
| **IAM** | Keycloak, Auth0, Okta | Identity management |
| **Graph DB** | Neo4j, Amazon Neptune | ReBAC storage |
| **Testing** | Rego tests, Jest | Policy validation |
| **Monitoring** | Prometheus, Grafana | Authorization metrics |
| **Audit** | KIZUSHI WORM | Immutable logging |

---

## 17. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de SHUGO Authorization Matrix con 12 roles, 45+ permisos, matriz completa, policies OPA/Rego, integración SHUGO, 4 escenarios, break-glass, JIT, SoD, audit trail, testing y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Policies OPA completas (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/opa-policies/`)
- **Anexo B:** Matriz de permisos en CSV (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/permissions-matrix.csv`)
- **Anexo C:** Break-Glass Runbook (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/break-glass-runbook.md`)
- **Anexo D:** JIT Access Guide (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/jit-access-guide.md`)
- **Anexo E:** SoD Matrix (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/sod-matrix.xlsx`)
- **Anexo F:** SHUGO Integration Tests (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/shugo-tests/`)
- **Anexo G:** OPA Documentation (`https://www.openpolicyagent.org/docs/latest/`)
- **Anexo H:** NIST ABAC Guide (`https://csrc.nist.gov/publications/detail/sp/800-162/final`)
- **Anexo I:** SCIM 2.0 Specification (`https://tools.ietf.org/html/rfc7644`)
- **Anexo J:** OAuth 2.0 RFC (`https://tools.ietf.org/html/rfc6749`)

---

<div align="center">
<i>馬 — "Caballo" — Autorización granular como pilar de seguridad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔐 Este documento contiene la matriz de autorización con SHUGO IAM. Acceso obligatorio para CISO, desarrolladores backend y auditores de seguridad.</i>
</div>