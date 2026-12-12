# HAYATE-SHUGO Integration Contract — Contrato de Integración con SHUGO IAM

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** C_Seguridad_Datos  
> **Motor Transversal:** SHUGO IAM (Identity Provider)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contrato de Integración — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISOs, arquitectos de seguridad, auditores de compliance y equipos de integración  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Alcance de la Integración](#2-alcance-de-la-integración)
- [3. Modelo de Integración](#3-modelo-de-integración)
- [4. Protocolos y Estándares](#4-protocolos-y-estándares)
- [5. Endpoints y APIs](#5-endpoints-y-apis)
- [6. Flujos de Autenticación y Autorización](#6-flujos-de-autenticación-y-autorización)
- [7. Modelo de Datos Compartido](#7-modelo-de-datos-compartido)
- [8. Seguridad y Criptografía](#8-seguridad-y-criptografía)
- [9. Compliance y Auditoría](#9-compliance-y-auditoría)
- [10. SLA y Métricas](#10-sla-y-métricas)
- [11. ADRs de Integración](#11-adrs-de-integración)
- [12. Referencias Cruzadas](#12-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Contrato de Integración** define formalmente la relación técnica, funcional y de seguridad entre **HAYATE** (Sistema de Gestión Equina Premium) y **SHUGO IAM** (Sistema de Gestión de Identidades y Accesos). Establece los protocolos, endpoints, flujos, modelos de datos y garantías de seguridad que rigen toda interacción entre ambos sistemas.

### 1.2. Propósito del Contrato

1. **Definir responsabilidades**: Qué sistema es dueño de qué capacidad (identidad vs. dominio).
2. **Estandarizar integración**: Protocolos únicos para todos los 17 motores de HAYATE.
3. **Garantizar seguridad**: Cifrado PQC, ZKP para privacidad, LTV para validez legal.
4. **Asegurar compliance**: GDPR, AI Act, ISO 27001, SOC 2, NIST PQC.
5. **Facilitar auditoría**: Trazabilidad completa de todas las interacciones.
6. **Permitir evolución**: Versionado de APIs y contratos para cambios futuros.

### 1.3. Principios de la Integración

1. **Separación de Responsabilidades**: SHUGO gestiona identidad (quién eres); HAYATE gestiona dominio (qué puedes hacer aquí).
2. **Seguridad por Diseño**: Cifrado end-to-end, PQC para largo plazo, ZKP para privacidad.
3. **Interoperabilidad Estándar**: OIDC/OAuth 2.0, SCIM 2.0, FHIR para salud.
4. **Auditabilidad Completa**: Todo acceso y autorización registrado en KIZUSHI con firma PQC.
5. **Resiliencia**: Circuit breakers, fallbacks, graceful degradation.
6. **Performance**: Latencia < 100ms para evaluaciones de autorización.

---

## 2. Alcance de la Integración

### 2.1. Capacidades de SHUGO IAM

| Capacidad | Descripción | Responsabilidad |
|-----------|-------------|-----------------|
| **Autenticación** | Verificación de identidad de usuarios y dispositivos | SHUGO (KAGI) |
| **Autorización Base (RBAC)** | Permisos basados en roles | SHUGO (TORII) |
| **Gestión de Identidades** | Ciclo de vida de usuarios (provisioning, deprovisioning) | SHUGO (KAGAMI) |
| **Relaciones (ReBAC)** | Permisos basados en relaciones entre entidades | SHUGO (KIZUNA) |
| **Multi-Factor Authentication** | MFA, passwordless, biometría | SHUGO (KAGI) |
| **Session Management** | Tokens JWT, refresh tokens, revocación | SHUGO (KAGI) |
| **Audit Trail de Identidad** | Logs de autenticación y autorización | SHUGO (KAGI) |
| **Policy Engine** | Evaluación de políticas de acceso | SHUGO (TORII) |

### 2.2. Capacidades de HAYATE

| Capacidad | Descripción | Responsabilidad |
|-----------|-------------|-----------------|
| **Dominio Equino** | Gestión del ciclo de vida de equinos | HAYATE (UMA, VITA, etc.) |
| **Autorización de Dominio (ABAC)** | Permisos basados en atributos de dominio | HAYATE (KIZUNA motor) |
| **Consentimientos Legales** | Gestión de consentimientos GDPR/CCPA | HAYATE (HITO) |
| **Trazabilidad de Acciones** | Registro de acciones de dominio | HAYATE (KIZUSHI) |
| **Datos de Dominio** | Historiales clínicos, legales, financieros | HAYATE (todos los motores) |
| **Notificaciones** | Comunicaciones a usuarios | HAYATE (NOTIFY) |
| **Integraciones Externas** | APIs con terceros (SENASA, FEI, etc.) | HAYATE (TSUNAGU) |

### 2.3. Límites de la Integración

**SHUGO es dueño de:**
- Identidad técnica de usuarios (credentials, tokens, sessions)
- Roles base y permisos RBAC
- Relaciones ReBAC entre identidades
- Políticas de acceso globales
- Audit trail de autenticación/autorización

**HAYATE es dueño de:**
- Identidad de dominio (equinos, actores humanos en contexto HAYATE)
- Permisos ABAC basados en atributos de dominio
- Consentimientos legales específicos
- Datos de dominio (clínicos, legales, financieros)
- Audit trail de acciones de dominio

**Compartido:**
- Evaluación de autorización (SHUGO evalúa RBAC+ReBAC, HAYATE evalúa ABAC)
- Audit trail consolidado (SHUGO → KIZUSHI para sellado PQC)

---

## 3. Modelo de Integración

### 3.1. Diagrama de Arquitectura de Integración

```plantuml
@startuml HAYATE_SHUGO_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura de Integración HAYATE ↔ SHUGO IAM v1.0

package "HAYATE System" {
    rectangle "API Gateway\n(Kong + GraphQL)" as APIGW
    rectangle "Motores de Dominio\n(UMA, VITA, RESCUE, etc.)" as Motores
    rectangle "KIZUNA Engine\n(ReBAC + ABAC)" as KIZUNA_H
    rectangle "HITO Engine\n(Actores Humanos)" as HITO
    rectangle "KIZUSHI Engine\n(Audit Trail + PQC)" as KIZUSHI
    rectangle "NOTIFY Engine\n(Notificaciones)" as NOTIFY
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication + MFA)" as KAGI
    rectangle "TORII\n(Authorization + RBAC)" as TORII
    rectangle "KIZUNA\n(ReBAC + Relations)" as KIZUNA_S
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
    rectangle "Audit Log\n(Identity Events)" as SHUGO_AUDIT
}

package "External Systems" {
    rectangle "Users\n(Web/Mobile)" as Users
    rectangle "Devices\n(IoT, Wearables)" as Devices
    rectangle "Third Parties\n(SENASA, FEI, etc.)" as ThirdParties
}

' Flujos de autenticación
Users --> KAGI : "1. Login (OIDC/OAuth 2.0)"
Devices --> KAGI : "1. Device auth (Mutual TLS)"
KAGI --> Users : "2. Tokens (JWT + Refresh)"
KAGI --> Devices : "2. Device certificates"

' Flujos de autorización
APIGW --> TORII : "3. Validate token + request permission"
TORII --> KIZUNA_S : "4. Evaluate ReBAC relations"
KIZUNA_S --> TORII : "5. Relations result"
TORII --> KIZUNA_H : "6. Request ABAC evaluation"
KIZUNA_H --> TORII : "7. ABAC result"
TORII --> APIGW : "8. Allow/Deny decision"

' Flujos de gestión de identidad
HITO --> KAGAMI : "9. Provision/deprovision users"
KAGAMI --> HITO : "10. Identity confirmation"

' Flujos de auditoría
KIZUSHI --> SHUGO_AUDIT : "11. Consolidate audit logs"
SHUGO_AUDIT --> KIZUSHI : "12. Seal with PQC + LTV"

' Flujos de notificaciones
NOTIFY --> KAGAMI : "13. Query user preferences"
KAGAMI --> NOTIFY : "14. Communication channels"

' Flujos externos
ThirdParties --> APIGW : "15. API calls (OAuth 2.0)"
APIGW --> ThirdParties : "16. API responses"

@enduml
```

### 3.2. Principios de Separación de Responsabilidades

| Aspecto | SHUGO IAM | HAYATE | Justificación |
|---------|-----------|--------|---------------|
| **Identidad técnica** | ✅ Dueño | ❌ Solo consume | SHUGO es IAM enterprise reutilizable |
| **Identidad de dominio** | ❌ No conoce | ✅ Dueño | HAYATE gestiona equinos, actores en contexto |
| **Autenticación** | ✅ Dueño | ❌ Solo valida tokens | SHUGO tiene KAGI especializado |
| **Autorización RBAC** | ✅ Dueño | ❌ Solo consulta | SHUGO tiene TORII especializado |
| **Autorización ReBAC** | ✅ Dueño | ❌ Solo consulta | SHUGO tiene KIZUNA especializado |
| **Autorización ABAC** | ❌ No evalúa | ✅ Dueño | HAYATE tiene contexto de dominio |
| **Consentimientos legales** | ❌ No gestiona | ✅ Dueño (HITO) | Específico de dominio HAYATE |
| **Audit de identidad** | ✅ Dueño | ❌ Solo correlaciona | SHUGO tiene logs de auth/authorización |
| **Audit de acciones** | ❌ No registra | ✅ Dueño (KIZUSHI) | HAYATE tiene contexto de dominio |
| **Notificaciones** | ❌ No envía | ✅ Dueño (NOTIFY) | Específico de dominio HAYATE |

---

## 4. Protocolos y Estándares

### 4.1. Protocolos de Autenticación

| Protocolo | Versión | Uso | Implementación |
|-----------|---------|-----|----------------|
| **OIDC** | 1.0 | Autenticación de usuarios web/mobile | Authorization Code Flow + PKCE |
| **OAuth 2.0** | 2.1 | Autorización delegada | Client Credentials, Authorization Code |
| **Mutual TLS** | 1.3 | Autenticación de dispositivos IoT | X.509 certificates + mTLS |
| **SAML 2.0** | 2.0 | Federated identity (enterprise) | SP-initiated SSO |
| **WebAuthn** | Level 2 | Passwordless authentication | FIDO2 security keys, biometrics |
| **SCIM** | 2.0 | Provisioning de identidades | User/Group management |

### 4.2. Protocolos de Autorización

| Protocolo | Versión | Uso | Implementación |
|-----------|---------|-----|----------------|
| **JWT** | RFC 7519 | Tokens de acceso | RS256 + ML-DSA (hybrid PQC) |
| **OAuth 2.0 Scopes** | 2.1 | Permisos granulares | `hayate.equinos:read`, `hayate.hc:write`, etc. |
| **ReBAC Tuples** | Custom | Relaciones entre entidades | `sujeto:tipo:id → objeto:tipo:id` |
| **ABAC Policies** | Custom | Políticas basadas en atributos | JSON policies con context evaluation |
| **XACML** | 3.0 | Policy language (opcional) | XML policies para compliance estricto |

### 4.3. Protocolos de Comunicación

| Protocolo | Versión | Uso | Cifrado |
|-----------|---------|-----|---------|
| **HTTPS** | 1.3 | API REST | TLS 1.3 + hybrid KEM (X25519 + ML-KEM) |
| **gRPC** | 1.5 | Comunicación interna | mTLS + PQC |
| **WebSocket** | RFC 6455 | Real-time updates | WSS (TLS 1.3) |
| **MQTT** | 5.0 | IoT devices | MQTT over TLS 1.3 |
| **GraphQL** | 2021 | Queries complejas | HTTPS + JWT |

### 4.4. Estándares de Datos

| Estándar | Versión | Uso | Implementación |
|----------|---------|-----|----------------|
| **FHIR** | R4 | Historiales clínicos | Patient, Observation, Condition resources |
| **W3C VC** | 2.0 | Credenciales verificables | Pasaporte de Vida, certificados |
| **W3C DID** | 1.0 | Identificadores descentralizados | `did:hayate:{id}` |
| **JSON Schema** | 2020-12 | Validación de payloads | OpenAPI 3.0 schemas |
| **CloudEvents** | 1.0 | Eventos de dominio | Standardized event format |

---

## 5. Endpoints y APIs

### 5.1. Endpoints de SHUGO IAM (Consumidos por HAYATE)

```yaml
# SHUGO IAM Public API (v2.0)
openapi: 3.0.3
info:
  title: SHUGO IAM API
  description: Identity Provider para HAYATE
  version: 2.0.0

paths:
  # Autenticación
  /oauth2/authorize:
    get:
      summary: OIDC Authorization Endpoint
      parameters:
        - name: client_id
          in: query
          required: true
        - name: response_type
          in: query
          required: true
          schema:
            enum: [code, token, id_token]
        - name: redirect_uri
          in: query
          required: true
        - name: scope
          in: query
          required: true
        - name: state
          in: query
          required: true
        - name: code_challenge
          in: query
          description: "PKCE challenge"
        - name: code_challenge_method
          in: query
          schema:
            enum: [S256]
      responses:
        '302':
          description: Redirect to login or callback

  /oauth2/token:
    post:
      summary: Token Endpoint
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                grant_type:
                  type: string
                  enum: [authorization_code, refresh_token, client_credentials]
                code:
                  type: string
                refresh_token:
                  type: string
                client_id:
                  type: string
                client_secret:
                  type: string
                code_verifier:
                  type: string
      responses:
        '200':
          description: Token response
          content:
            application/json:
              schema:
                type: object
                properties:
                  access_token:
                    type: string
                  token_type:
                    type: string
                    enum: [Bearer]
                  expires_in:
                    type: integer
                  refresh_token:
                    type: string
                  id_token:
                    type: string

  /oauth2/userinfo:
    get:
      summary: User Info Endpoint
      security:
        - bearerAuth: []
      responses:
        '200':
          description: User profile
          content:
            application/json:
              schema:
                type: object
                properties:
                  sub:
                    type: string
                  name:
                    type: string
                  email:
                    type: string
                  roles:
                    type: array
                    items:
                      type: string
                  tenant_id:
                    type: string

  /oauth2/revoke:
    post:
      summary: Token Revocation Endpoint
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                token:
                  type: string
                token_type_hint:
                  type: string
                  enum: [access_token, refresh_token]
      responses:
        '200':
          description: Token revoked

  # Autorización
  /api/v2/authorize:
    post:
      summary: Authorization Decision Endpoint
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AuthorizationRequest'
      responses:
        '200':
          description: Authorization decision
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthorizationResponse'

  # Gestión de Identidades (SCIM)
  /scim/v2/Users:
    get:
      summary: List Users
      security:
        - bearerAuth: []
      parameters:
        - name: filter
          in: query
        - name: startIndex
          in: query
        - name: count
          in: query
      responses:
        '200':
          description: User list

    post:
      summary: Create User
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SCIMUser'
      responses:
        '201':
          description: User created

  /scim/v2/Users/{id}:
    get:
      summary: Get User
      security:
        - bearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
      responses:
        '200':
          description: User details

    put:
      summary: Update User
      security:
        - bearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/SCIMUser'
      responses:
        '200':
          description: User updated

    delete:
      summary: Delete User
      security:
        - bearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
      responses:
        '204':
          description: User deleted

  # Relaciones ReBAC
  /api/v2/relations:
    post:
      summary: Create Relation
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Relation'
      responses:
        '201':
          description: Relation created

    get:
      summary: Query Relations
      security:
        - bearerAuth: []
      parameters:
        - name: subject_type
          in: query
        - name: subject_id
          in: query
        - name: relation_type
          in: query
        - name: object_type
          in: query
        - name: object_id
          in: query
      responses:
        '200':
          description: Relations list

  /api/v2/relations/{id}:
    delete:
      summary: Delete Relation
      security:
        - bearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
      responses:
        '204':
          description: Relation deleted

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    AuthorizationRequest:
      type: object
      required: [subject, action, resource, context]
      properties:
        subject:
          type: object
          properties:
            id:
              type: string
            type:
              type: string
            roles:
              type: array
              items:
                type: string
        action:
          type: string
          enum: [read, write, delete, approve, delegate]
        resource:
          type: object
          properties:
            id:
              type: string
            type:
              type: string
            tenant_id:
              type: string
        context:
          type: object
          properties:
            ip_address:
              type: string
            timestamp:
              type: string
              format: date-time
            location:
              type: object
            device_id:
              type: string

    AuthorizationResponse:
      type: object
      properties:
        decision:
          type: string
          enum: [Permit, Deny, Conditional]
        obligations:
          type: array
          items:
            type: object
        attributes:
          type: object

    SCIMUser:
      type: object
      required: [userName, displayName, emails]
      properties:
        userName:
          type: string
        displayName:
          type: string
        emails:
          type: array
          items:
            type: object
            properties:
              value:
                type: string
              type:
                type: string
              primary:
                type: boolean
        roles:
          type: array
          items:
            type: string
        tenant_id:
          type: string
        active:
          type: boolean

    Relation:
      type: object
      required: [subject_type, subject_id, relation_type, object_type, object_id]
      properties:
        subject_type:
          type: string
          enum: [User, Group, Role, Service]
        subject_id:
          type: string
        relation_type:
          type: string
          enum: [owns, manages, can_access, can_edit, can_delete, is_member_of]
        object_type:
          type: string
          enum: [Equino, HistoriaClinica, Expediente, Instalacion, Campaña]
        object_id:
          type: string
        context:
          type: object
          properties:
            tenant_id:
              type: string
            expiration:
              type: string
              format: date-time
```

### 5.2. Endpoints de HAYATE (Consumidos por SHUGO)

```yaml
# HAYATE Callback APIs (v2.0)
openapi: 3.0.3
info:
  title: HAYATE Callback APIs
  description: APIs para SHUGO IAM
  version: 2.0.0

paths:
  # Consentimientos
  /api/v2/consentimientos/verificar:
    post:
      summary: Verificar consentimiento del usuario
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                usuario_id:
                  type: string
                  format: uuid
                tipo_consentimiento:
                  type: string
                  enum: [comunicaciones, uso_imagen, tratamiento_datos, entrenamiento_ia]
      responses:
        '200':
          description: Consentimiento verificado
          content:
            application/json:
              schema:
                type: object
                properties:
                  otorgado:
                    type: boolean
                  fecha:
                    type: string
                    format: date-time
                  version:
                    type: string

  # Preferencias de comunicación
  /api/v2/preferencias/comunicacion:
    get:
      summary: Obtener preferencias de comunicación
      parameters:
        - name: usuario_id
          in: query
          required: true
      responses:
        '200':
          description: Preferencias del usuario

  # Auditoría de dominio
  /api/v2/audit-trail:
    post:
      summary: Registrar acción de dominio
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                usuario_id:
                  type: string
                  format: uuid
                accion:
                  type: string
                recurso:
                  type: object
                timestamp:
                  type: string
                  format: date-time
                metadata:
                  type: object
      responses:
        '201':
          description: Acción registrada

  # Validación de dominio
  /api/v2/validar-recurso:
    post:
      summary: Validar existencia y estado de recurso
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                tipo_recurso:
                  type: string
                  enum: [Equino, HistoriaClinica, Expediente, Instalacion]
                recurso_id:
                  type: string
                  format: uuid
                tenant_id:
                  type: string
                  format: uuid
      responses:
        '200':
          description: Recurso validado
          content:
            application/json:
              schema:
                type: object
                properties:
                  existe:
                    type: boolean
                  estado:
                    type: string
                  propietario_id:
                    type: string
```

---

## 6. Flujos de Autenticación y Autorización

### 6.1. Flujo de Autenticación de Usuario (OIDC Authorization Code + PKCE)

```plantuml
@startuml OIDC_Authorization_Code_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Autenticación — OIDC Authorization Code + PKCE

actor Usuario
participant "HAYATE Frontend\n(Web/Mobile)" as Frontend
participant "SHUGO KAGI\n(Authentication)" as KAGI
participant "HAYATE Backend\n(API Gateway)" as Backend

Usuario -> Frontend : 1. Intenta acceder a HAYATE
Frontend -> Frontend : 2. Genera code_verifier + code_challenge (PKCE)
Frontend -> KAGI : 3. GET /oauth2/authorize\n(client_id, redirect_uri, code_challenge, state)
KAGI -> Usuario : 4. Login page (username/password + MFA)
Usuario -> KAGI : 5. Credenciales + MFA
KAGI -> KAGI : 6. Valida credenciales + MFA
KAGI -> Frontend : 7. Redirect to redirect_uri\nwith authorization_code + state
Frontend -> Frontend : 8. Valida state
Frontend -> KAGI : 9. POST /oauth2/token\n(code, code_verifier, client_id)
KAGI -> KAGI : 10. Valida code + code_verifier
KAGI --> Frontend : 11. Token response\n(access_token, id_token, refresh_token)
Frontend -> Frontend : 12. Stores tokens securely\n(Secure Enclave/Keychain)
Frontend -> Backend : 13. API request\n(Authorization: Bearer {access_token})
Backend -> KAGI : 14. Token introspection\n(OIDC userinfo endpoint)
KAGI --> Backend : 15. Token valid + user claims
Backend -> Backend : 16. Evaluates authorization\n(RBAC + ReBAC + ABAC)
Backend --> Frontend : 17. API response
Frontend --> Usuario : 18. Display data

note right of KAGI
  Token lifetime:
  - Access token: 15 min
  - Refresh token: 7 days
  - Id token: 1 hour
end note

@enduml
```

### 6.2. Flujo de Autorización (RBAC + ReBAC + ABAC)

```plantuml
@startuml Authorization_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Autorización — RBAC + ReBAC + ABAC

actor Usuario
participant "HAYATE API\nGateway" as APIGW
participant "SHUGO TORII\n(RBAC + ReBAC)" as TORII
participant "SHUGO KIZUNA\n(ReBAC Relations)" as KIZUNA_S
participant "HAYATE KIZUNA\n(ABAC Policies)" as KIZUNA_H
participant "HAYATE Motor\n(ej: VITA)" as Motor
participant "KIZUSHI\n(Audit Trail)" as KIZUSHI

Usuario -> APIGW : 1. Request: GET /equinos/{id}/historia-clinica\n(Bearer token)
APIGW -> APIGW : 2. Extract token + validate signature
APIGW -> TORII : 3. Authorization request\n(subject, action, resource, context)
TORII -> TORII : 4. Evaluate RBAC policies\n(roles → permissions)

alt RBAC Denied
    TORII --> APIGW : 5a. Deny (insufficient role)
    APIGW --> Usuario : 6a. 403 Forbidden
else RBAC Allowed
    TORII -> KIZUNA_S : 5b. Query ReBAC relations\n(subject → resource)
    KIZUNA_S --> TORII : 6b. Relations result\n(e.g., "veterinario owns this equino")
    TORII -> KIZUNA_H : 7. Request ABAC evaluation\n(context attributes)
    KIZUNA_H -> Motor : 8. Query domain attributes\n(e.g., equino status, tenant)
    Motor --> KIZUNA_H : 9. Domain attributes
    KIZUNA_H -> KIZUNA_H : 10. Evaluate ABAC policies\n(context + attributes)
    KIZUNA_H --> TORII : 11. ABAC decision (Permit/Deny/Conditional)
    TORII -> TORII : 12. Final decision\n(RBAC + ReBAC + ABAC)
    
    alt Final Decision = Permit
        TORII --> APIGW : 13a. Permit + obligations
        APIGW -> Motor : 14. Forward request
        Motor --> APIGW : 15. Response data
        APIGW --> Usuario : 16. 200 OK + data
        APIGW -> KIZUSHI : 17. Log authorization decision\n(subject, action, resource, decision)
    else Final Decision = Deny
        TORII --> APIGW : 13b. Deny + reason
        APIGW --> Usuario : 14b. 403 Forbidden + reason
        APIGW -> KIZUSHI : 15b. Log authorization denial
    else Final Decision = Conditional
        TORII --> APIGW : 13c. Conditional + obligations\n(e.g., "require MFA re-authentication")
        APIGW --> Usuario : 14c. 403 + additional requirements
    end
end

@enduml
```

### 6.3. Flujo de Provisioning de Identidad (SCIM 2.0)

```plantuml
@startuml SCIM_Provisioning_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Provisioning — SCIM 2.0

actor "HITO Engine\n(HAYATE)" as HITO
participant "SHUGO KAGAMI\n(Identity Management)" as KAGAMI
participant "SHUGO KIZUNA\n(ReBAC Relations)" as KIZUNA_S
participant "KIZUSHI\n(Audit Trail)" as KIZUSHI

HITO -> KAGAMI : 1. POST /scim/v2/Users\n(create new user)
KAGAMI -> KAGAMI : 2. Validate user data\n(username, email, roles)
KAGAMI -> KAGAMI : 3. Create identity\n(generate sub, store credentials)
KAGAMI -> KIZUNA_S : 4. Create base relations\n(user → tenant, user → roles)
KIZUNA_S --> KAGAMI : 5. Relations created
KAGAMI --> HITO : 6. 201 Created + user details\n(sub, id, metadata)
HITO -> HITO : 7. Store SHUGO identity reference\n(shugo_identity_id)
HITO -> KIZUSHI : 8. Log provisioning event\n(PQC + LTV signature)
KIZUSHI -> KIZUSHI : 9. Seal with hash\n(SHA-512 + WORM)

note right of KAGAMI
  User creation includes:
  - Unique identifier (sub)
  - Credentials (password hash / MFA)
  - Base roles
  - Tenant assignment
end note

@enduml
```

---

## 7. Modelo de Datos Compartido

### 7.1. Entidades de Identidad (SHUGO)

```plantuml
@startuml SHUGO_Identity_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Datos — SHUGO IAM Identity Entities

entity "User" as User {
    * sub: string (unique identifier)
    --
    username: string
    display_name: string
    email: string
    phone: string
    tenant_id: UUID
    active: boolean
    created_at: datetime
    updated_at: datetime
    last_login: datetime
    mfa_enabled: boolean
    password_hash: string (bcrypt/argon2)
}

entity "Role" as Role {
    * id: UUID
    --
    name: string
    description: text
    tenant_id: UUID
    permissions: JSONB (array de permisos base)
    created_at: datetime
}

entity "UserRole" as UserRole {
    * id: UUID
    --
    user_sub: string
    role_id: UUID
    tenant_id: UUID
    assigned_at: datetime
    assigned_by: UUID
    expiration: datetime (null = permanente)
}

entity "Relation" as Relation {
    * id: UUID
    --
    subject_type: string (User, Group, Role)
    subject_id: string
    relation_type: string (owns, manages, can_access, etc.)
    object_type: string (Equino, HistoriaClinica, etc.)
    object_id: string
    tenant_id: UUID
    context: JSONB (ABAC attributes)
    created_at: datetime
    expiration: datetime (null = permanente)
}

entity "Policy" as Policy {
    * id: UUID
    --
    name: string
    description: text
    language: enum(Rego, Datalog, Custom)
    code: text (policy as code)
    version: string
    active: boolean
    created_at: datetime
    updated_at: datetime
}

' Relaciones
User ||--o{ UserRole : "has"
UserRole }o--|| Role : "assigns"
User ||--o{ Relation : "subject of"
Relation ||--o| Policy : "evaluated by"

@enduml
```

### 7.2. Entidades de Dominio (HAYATE)

```plantuml
@startuml HAYATE_Domain_Model
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Datos — HAYATE Domain Entities (Referencia a SHUGO)

entity "ActorHumano" as Actor {
    * id: UUID
    * shugo_sub: string (reference to SHUGO User.sub)
    --
    tipo: enum(Staff, Voluntario, Veterinario, Adoptante, etc.)
    tenant_id: UUID
    consentimientos: JSONB
    competencias: JSONB
    created_at: datetime
}

entity "Equino" as Equino {
    * id: UUID
    --
    microchip: string
    nombre: string
    estado_vital: enum
    tenant_id: UUID
    propietario_shugo_sub: string (reference)
    created_at: datetime
}

entity "Consentimiento" as Consentimiento {
    * id: UUID
    --
    actor_id: UUID
    tipo: enum
    otorgado: boolean
    zkp_proof: string
    firma_pqc: JSONB
    created_at: datetime
}

' Relaciones
Actor }o--|| User : "references (shugo_sub)"
Equino }o--|| User : "propietario (shugo_sub)"
Actor ||--o{ Consentimiento : "grants"

note right of Actor
  shugo_sub es la clave foránea\nque vincula HAYATE con SHUGO
end note

@enduml
```

### 7.3. Mapeo de Atributos

| Atributo SHUGO | Atributo HAYATE | Tipo de Mapeo | Notas |
|----------------|-----------------|---------------|-------|
| `User.sub` | `ActorHumano.shugo_sub` | 1:1 | Clave foránea principal |
| `User.tenant_id` | `ActorHumano.tenant_id` | 1:1 | Debe coincidir |
| `User.email` | `ActorHumano.email` | 1:1 | Sincronizado vía SCIM |
| `Role.name` | `ActorHumano.tipo` | N:1 | Mapeo de roles a tipos de actor |
| `Relation.subject_id` | `ActorHumano.id` | 1:N | Relaciones ReBAC |
| `Relation.object_id` | `Equino.id` | 1:N | Relaciones con equinos |

---

## 8. Seguridad y Criptografía

### 8.1. Cifrado de Transporte

| Componente | Protocolo | Cifrado | Key Exchange | Autenticación |
|------------|-----------|---------|--------------|---------------|
| **APIs Públicas** | TLS 1.3 | AES-256-GCM | X25519 + ML-KEM (hybrid PQC) | X.509 certificates |
| **APIs Internas** | mTLS 1.3 | AES-256-GCM | X25519 + ML-KEM (hybrid PQC) | Mutual X.509 |
| **IoT Devices** | MQTT over TLS 1.3 | AES-256-GCM | X25519 + ML-KEM | Device certificates |
| **WebSockets** | WSS (TLS 1.3) | AES-256-GCM | X25519 + ML-KEM | JWT + certificate pinning |

### 8.2. Cifrado de Datos en Reposo

| Tipo de Dato | Algoritmo | Key Management | Notas |
|--------------|-----------|----------------|-------|
| **Credenciales de usuario** | Argon2id (password hashing) | SHUGO KAGAMI | Nunca almacenar passwords en claro |
| **Tokens de sesión** | JWT firmado (RS256 + ML-DSA) | SHUGO KAGI | Firma híbrida PQC |
| **Datos personales (PII)** | AES-256-GCM | HAYATE TEE/Secure Enclave | Cifrado en reposo y en uso |
| **Historiales clínicos** | AES-256-GCM + Confidential Computing | HAYATE VITA | Procesamiento en enclaves seguros |
| **Relaciones sensibles** | ZKP (zk-STARKs) | HAYATE KIZUNA | Privacidad sin revelar datos |
| **Audit logs** | SHA-512 + firma PQC + LTV | KIZUSHI WORM | Inmutabilidad criptográfica |

### 8.3. Gestión de Claves

| Tipo de Clave | Algoritmo | Rotación | Almacenamiento | Responsable |
|---------------|-----------|----------|----------------|-------------|
| **Signing keys (JWT)** | RS256 + ML-DSA | 90 días | HSM (Hardware Security Module) | SHUGO KAGI |
| **Encryption keys (PII)** | AES-256-GCM | 365 días | TEE/Secure Enclave | HAYATE |
| **TLS certificates** | ECDSA P-256 + ML-DSA | 365 días | Certificate Manager | Ambos |
| **Device certificates (IoT)** | ECDSA P-256 | 1 año o hasta compromiso | Device Secure Element | HAYATE TENPO |
| **ZKP proving keys** | zk-STARKs | Por versión de protocolo | Secure storage | HAYATE KIZUNA |

### 8.4. Zero-Knowledge Proofs (ZKP)

**Casos de uso de ZKP en la integración:**

1. **Consentimientos**: Probar que el usuario otorgó consentimiento sin revelar el contenido específico.
2. **Antidoping (VAL)**: Probar que el equino está "limpio" sin revelar el historial clínico completo.
3. **Inhabilitados (HOUSHI)**: Probar que el adoptante no está inhabilitado sin revelar la lista completa.
4. **Donaciones (OMOTE)**: Probar que los fondos se usaron correctamente sin exponer transacciones individuales.

**Protocolo ZKP:**
- Algoritmo: zk-STARKs (sin trusted setup)
- Implementación: StarkWare / Circom
- Verificación: En servidor HAYATE, proof generado en cliente
- Auditabilidad: ZKP válido registrado en KIZUSHI con firma PQC + LTV

---

## 9. Compliance y Auditoría

### 9.1. Marcos Regulatorios Aplicables

| Marco | Aplicación | Responsabilidad |
|-------|------------|-----------------|
| **GDPR (UE)** | Protección de datos personales de usuarios UE | SHUGO (identity data) + HAYATE (domain data) |
| **AI Act (UE)** | Regulación de IA en decisiones automatizadas | HAYATE (AI Platform) + SHUGO (authorization AI) |
| **Ley 25.326 (Argentina)** | Protección de datos personales | SHUGO + HAYATE |
| **LGPD (Brasil)** | Protección de datos personales | SHUGO + HAYATE |
| **CCPA (California)** | Privacidad de consumidores | SHUGO + HAYATE |
| **ISO 27001** | Gestión de seguridad de la información | SHUGO + HAYATE |
| **SOC 2 Type II** | Controles de seguridad, disponibilidad, confidencialidad | SHUGO + HAYATE |
| **NIST PQC** | Criptografía post-cuántica | SHUGO (tokens) + HAYATE (documentos) |
| **PCI-DSS** | Seguridad de datos de tarjetas | HAYATE (OMOTE, TSUNAGU) |
| **FHIR** | Interoperabilidad sanitaria | HAYATE (VITA) |
| **W3C VC/DID** | Credenciales verificables | HAYATE (UMA, MATCH, etc.) |

### 9.2. Audit Trail Consolidado

**Flujo de auditoría:**

1. **SHUGO registra**: Autenticación, autorización, provisioning de identidades
2. **HAYATE registra**: Acciones de dominio (crear equino, prescribir medicamento, etc.)
3. **KIZUSHI consolida**: Todos los eventos se sellan con SHA-512 + firma PQC + LTV
4. **WORM storage**: Eventos inmutables para auditoría forense

**Eventos auditados:**

| Evento | Origen | Datos Registrados | Retención |
|--------|--------|-------------------|-----------|
| **Login exitoso/fallido** | SHUGO KAGI | user_id, timestamp, IP, device, MFA method | 7 años |
| **Token issued/revoked** | SHUGO KAGI | user_id, token_id, scopes, timestamp | 7 años |
| **Authorization decision** | SHUGO TORII | subject, action, resource, decision, context | 7 años |
| **User provisioned/deprovisioned** | SHUGO KAGAMI | user_id, operator_id, timestamp, changes | Permanente |
| **Relation created/deleted** | SHUGO KIZUNA | subject, relation_type, object, operator_id | 7 años |
| **Domain action** | HAYATE Motores | user_id, action, resource, timestamp, metadata | Permanente |
| **Consentimiento otorgado/revocado** | HAYATE HITO | user_id, consent_type, zkp_proof, timestamp | Permanente |
| **Datos clínicos accedidos** | HAYATE VITA | user_id, equino_id, action, timestamp | 20 años |
| **Documento legal firmado** | HAYATE HOUSHI/MEMORIA | user_id, document_id, firma_pqc, timestamp | Permanente |

### 9.3. Derechos de los Titulares de Datos (GDPR)

| Derecho | Implementación | Responsable |
|---------|----------------|-------------|
| **Acceso** | API `/api/v2/users/{id}/data-export` | SHUGO + HAYATE |
| **Rectificación** | API `/scim/v2/Users/{id}` (update) | SHUGO KAGAMI |
| **Supresión (Derecho al olvido)** | API `/scim/v2/Users/{id}` (delete) + anonimización | SHUGO + HAYATE |
| **Portabilidad** | Export en JSON/FHIR estándar | SHUGO + HAYATE |
| **Oposición** | Preference center en HAYATE HITO | HAYATE HITO |
| **Limitación del tratamiento** | Flag en user record + audit | SHUGO KAGAMI |

---

## 10. SLA y Métricas

### 10.1. Service Level Agreements (SLA)

| Métrica | Objetivo | Medición | Penalización |
|---------|----------|----------|--------------|
| **Disponibilidad de autenticación** | 99.99% uptime | Uptime monitoring | Crédito de servicio |
| **Disponibilidad de autorización** | 99.99% uptime | Uptime monitoring | Crédito de servicio |
| **Latencia p95 (autenticación)** | < 200ms | APM (Application Performance Monitoring) | Revisión de arquitectura |
| **Latencia p95 (autorización)** | < 100ms | APM | Revisión de arquitectura |
| **Latencia p95 (provisioning)** | < 500ms | APM | Revisión de procesos |
| **Tiempo de recuperación (RTO)** | < 1 hora | DR drills | Revisión de DR plan |
| **Punto de recuperación (RPO)** | < 15 minutos | Backup verification | Revisión de backup strategy |
| **Tasa de errores de autenticación** | < 0.1% | Error monitoring | Investigación inmediata |
| **Tasa de falsos positivos en autorización** | < 1% | Audit review | Revisión de políticas |

### 10.2. Métricas de Negocio

| Métrica | Objetivo | Frecuencia de Reporte |
|---------|----------|----------------------|
| **Usuarios activos** | Crecimiento 10% mensual | Mensual |
| **Tasa de adopción de MFA** | > 95% | Trimestral |
| **Tiempo promedio de provisioning** | < 5 minutos | Mensual |
| **Satisfacción de usuarios (NPS)** | > 50 | Trimestral |
| **Incidentes de seguridad** | 0 críticos | Continuo |
| **Cumplimiento de SLA** | > 99.9% | Mensual |

### 10.3. Métricas de Seguridad

| Métrica | Objetivo | Frecuencia de Reporte |
|---------|----------|----------------------|
| **Intentos de login fallidos** | < 5% del total | Diario |
| **Tokens comprometidos** | 0 | Continuo |
| **Vulnerabilidades críticas** | 0 en producción | Continuo |
| **Tiempo de detección de brechas** | < 1 hora | Continuo |
| **Tiempo de respuesta a incidentes** | < 4 horas | Por incidente |
| **Auditorías de seguridad completadas** | 100% anual | Anual |

---

## 11. ADRs de Integración

### 11.1. ADR-INT-001: Separación de Identidad Técnica (SHUGO) y Dominio (HAYATE)

- **Estado**: Aceptado
- **Contexto**: SHUGO es un IAM enterprise reutilizable; HAYATE es específico del dominio equino
- **Decisión**: SHUGO gestiona identidad técnica (autenticación, tokens, MFA); HAYATE gestiona dominio (roles HAYATE, competencias, consentimientos)
- **Consecuencias**:
  - ✅ Reutilización de SHUGO en otros proyectos
  - ✅ Especialización de cada sistema
  - ✅ Cumplimiento de principios de separación de responsabilidades
  - ⚠️ Complejidad de integración entre SHUGO y HAYATE
  - ⚠️ Dependencia de SHUGO para autenticación
  - ⚠️ Sincronización de estados entre ambos sistemas

### 11.2. ADR-INT-002: OIDC/OAuth 2.0 con PKCE para Autenticación

- **Estado**: Aceptado
- **Contexto**: Necesidad de autenticación segura para web, mobile y dispositivos IoT
- **Decisión**: Implementar OIDC 1.0 con OAuth 2.0 Authorization Code Flow + PKCE para todos los clientes
- **Consecuencias**:
  - ✅ Estándar industry-best-practice
  - ✅ Protección contra code interception attacks
  - ✅ Soporte para web, mobile, SPA, IoT
  - ⚠️ Complejidad de implementación de PKCE
  - ⚠️ Requiere gestión de code_verifier/code_challenge

### 11.3. ADR-INT-003: JWT con Firma Híbrida PQC (RS256 + ML-DSA)

- **Estado**: Aceptado
- **Contexto**: Los tokens JWT deben mantener validez criptográfica por 20+ años
- **Decisión**: Firmar JWT con firma híbrida (RS256 clásico + ML-DSA post-cuántico) para resistencia a ataques cuánticos futuros
- **Consecuencias**:
  - ✅ Validez legal 20+ años
  - ✅ Resistencia a ruptura de algoritmos clásicos
  - ✅ Cumplimiento de NIST PQC standards
  - ⚠️ Tokens más grandes (~2.4KB Dilithium3 + ~256B RS256)
  - ⚠️ Overhead de verificación de doble firma
  - ⚠️ Requiere librerías PQC en todos los clientes

### 11.4. ADR-INT-004: ReBAC con Graph Database para Relaciones Complejas

- **Estado**: Aceptado
- **Contexto**: Las relaciones entre actores y recursos son complejas y dinámicas
- **Decisión**: Usar Graph Database (Neo4j/Amazon Neptune) para modelar relaciones ReBAC en lugar de relational DB
- **Consecuencias**:
  - ✅ Traversals eficientes (3+ hops en < 100ms)
  - ✅ Modelado natural de relaciones complejas
  - ✅ Escalabilidad horizontal con sharding
  - ⚠️ Costo de Graph DB (más alto que relational)
  - ⚠️ Complejidad de queries (Cypher/Gremlin)
  - ⚠️ Menor madurez de herramientas vs. relational

### 11.5. ADR-INT-005: Zero-Knowledge Proofs para Privacidad de Consentimientos

- **Estado**: Aceptado
- **Contexto**: Los consentimientos legales deben ser verificables sin revelar detalles sensibles
- **Decisión**: Implementar ZKP (zk-STARKs) para que usuarios prueben consentimiento sin revelar datos personales
- **Consecuencias**:
  - ✅ Privacidad real de consentimientos
  - ✅ Cumplimiento de GDPR/privacy by design
  - ✅ Verificación criptográfica sin exposición
  - ⚠️ Complejidad criptográfica muy alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 11.6. ADR-INT-006: Audit Trail Consolidado con KIZUSHI

- **Estado**: Aceptado
- **Contexto**: Necesidad de trazabilidad completa de autenticación, autorización y acciones de dominio
- **Decisión**: SHUGO y HAYATE envían logs a KIZUSHI para sellado criptográfico con PQC + LTV + WORM
- **Consecuencias**:
  - ✅ Audit trail inmutable y verificable
  - ✅ Cumplimiento de ISO 27001, SOC 2, GDPR
  - ✅ Forensics digital completo
  - ⚠️ Costo de almacenamiento WORM
  - ⚠️ Complejidad de correlación de logs
  - ⚠️ Requiere sincronización de timestamps (NTP)

### 11.7. ADR-INT-007: Circuit Breakers y Fallbacks para Resiliencia

- **Estado**: Aceptado
- **Contexto**: La integración entre SHUGO y HAYATE es crítica; fallos no deben cascada
- **Decisión**: Implementar circuit breakers en todos los puntos de integración con fallbacks graceful
- **Consecuencias**:
  - ✅ Resiliencia ante fallos de SHUGO
  - ✅ Prevención de cascada de fallos
  - ✅ Degradación graceful en lugar de caída total
  - ⚠️ Complejidad de implementación de circuit breakers
  - ⚠️ Requiere monitoreo constante de salud
  - ⚠️ Fallbacks pueden tener funcionalidad limitada

---

## 12. Referencias Cruzadas

### 12.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **SHUGO IAM Architecture** | `SHUGO_Project/Architecture/SHUGO_Engine_Architecture.md` | Arquitectura general de SHUGO |
| **HAYATE System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general de HAYATE |
| **HITO Engine Architecture** | `00_Global/B_Arquitectura/HITO_Engine_Architecture.md` | Motor de actores humanos |
| **KIZUNA Engine Architecture** | `00_Global/B_Arquitectura/KIZUNA_Engine_Architecture.md` | Motor ReBAC de HAYATE |
| **KIZUSHI Engine Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | Motor de audit trail |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **Privacy and Consent Framework** | `00_Global/G_Gobierno_Documental/10_Privacy_and_Consent_Framework.md` | Marco de privacidad |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Modelo de amenazas |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | Marco de compliance |
| **Data Strategy** | `00_Global/C_Seguridad_Datos/Data_Strategy.md` | Estrategia de datos |

### 12.2. Especificaciones Externas

| Especificación | Versión | URL | Aplicación |
|----------------|---------|-----|------------|
| **OpenID Connect Core** | 1.0 | https://openid.net/specs/openid-connect-core-1_0.html | Autenticación |
| **OAuth 2.0** | 2.1 | https://oauth.net/2/ | Autorización |
| **RFC 7519 (JWT)** | 1.0 | https://tools.ietf.org/html/rfc7519 | Tokens |
| **RFC 7636 (PKCE)** | 1.0 | https://tools.ietf.org/html/rfc7636 | PKCE |
| **SCIM 2.0** | 2.0 | https://tools.ietf.org/html/rfc7643 | Provisioning |
| **FHIR R4** | 4.0 | http://hl7.org/fhir/R4/ | Historiales clínicos |
| **W3C Verifiable Credentials** | 2.0 | https://www.w3.org/TR/vc-data-model-2.0/ | Credenciales |
| **W3C DID Core** | 1.0 | https://www.w3.org/TR/did-core/ | Identificadores |
| **NIST PQC Standards** | 2024 | https://csrc.nist.gov/projects/post-quantum-cryptography | Criptografía PQC |
| **RFC 3126 (LTV)** | 1.0 | https://tools.ietf.org/html/rfc3126 | Long-Term Validation |
| **GDPR** | 2016/679 | https://gdpr.eu/ | Protección de datos UE |
| **AI Act** | 2024 | https://artificialintelligenceact.eu/ | Regulación de IA UE |
| **ISO 27001** | 2022 | https://www.iso.org/iso-27001-information-security.html | Gestión de seguridad |
| **SOC 2 Type II** | 2017 | https://www.aicpa.org/interestareas/frc/assuranceadvisoryservices/socforserviceorganizations.html | Controles de seguridad |

### 12.3. Motores de HAYATE que Consumen esta Integración

| Motor | Uso de SHUGO IAM | Criticalidad |
|-------|------------------|--------------|
| **UMA** | Autenticación de usuarios que gestionan equinos | 🔴 Crítica |
| **VAL** | Autenticación de entrenadores, veterinarios deportivos | 🔴 Crítica |
| **RESCUE** | Autenticación de rescatistas en campo | 🔴 Crítica |
| **KAIFUKU** | Autenticación de etólogos, veterinarios rehabilitadores | 🔴 Crítica |
| **SHŪTEN** | Autenticación de veterinarios geriatras | 🔴 Crítica |
| **MATCH** | Autenticación de adoptantes, coordinadores | 🔴 Crítica |
| **VITA** | Autenticación de veterinarios clínicos | 🔴 Crítica |
| **MEMORIA** | Autenticación de veterinarios certificantes | 🔴 Crítica |
| **TENPO** | Autenticación de staff de instalaciones | 🔴 Crítica |
| **HITO** | **Integración directa** con SHUGO para gestión de actores | 🔴 Crítica |
| **HOUSHI** | Autenticación de fiscales, jueces, abogados | 🔴 Crítica |
| **KIZUSHI** | Autenticación de auditores | 🔴 Crítica |
| **OMOTE** | Autenticación de donantes, adoptantes (portal público) | 🔴 Crítica |
| **TSUNAGU** | Autenticación de APIs externas | 🔴 Crítica |
| **KIDŌ** | Autenticación de dispositivos móviles | 🔴 Crítica |
| **KIZUNA** | **Integración directa** con SHUGO KIZUNA para ReBAC | 🔴 Crítica |
| **NOTIFY** | Autenticación para gestión de preferencias | 🟡 Alta |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del contrato de integración HAYATE-SHUGO |

---

## 📎 Anexos

- **Anexo A:** Guía de implementación de OIDC + PKCE (`00_Global/C_Seguridad_Datos/Implementation_Guides/OIDC_PKCE_Implementation.md`)
- **Anexo B:** Guía de implementación de SCIM 2.0 (`00_Global/C_Seguridad_Datos/Implementation_Guides/SCIM_Implementation.md`)
- **Anexo C:** Guía de implementación de ReBAC con Graph DB (`00_Global/C_Seguridad_Datos/Implementation_Guides/ReBAC_GraphDB_Implementation.md`)
- **Anexo D:** Guía de implementación de ZKP para consentimientos (`00_Global/C_Seguridad_Datos/Implementation_Guides/ZKP_Consent_Implementation.md`)
- **Anexo E:** Guía de implementación de PQC para JWT (`00_Global/C_Seguridad_Datos/Implementation_Guides/PQC_JWT_Implementation.md`)
- **Anexo F:** OpenID Connect Core 1.0 Specification (`https://openid.net/specs/openid-connect-core-1_0.html`)
- **Anexo G:** OAuth 2.0 Specification (`https://oauth.net/2/`)
- **Anexo H:** SCIM 2.0 Specification (`https://tools.ietf.org/html/rfc7643`)
- **Anexo I:** NIST PQC Standards (`https://csrc.nist.gov/projects/post-quantum-cryptography`)

---

<div align="center">
<i>Este documento es un contrato vinculante entre los equipos de HAYATE y SHUGO IAM</i>
</div>

<div align="center">
<i>Cualquier cambio requiere aprobación de ambos equipos de arquitectura</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>