# API Design Standards — Estándares de Diseño de APIs HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** E_Calidad_Diseño  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estándares de Calidad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, API designers, security engineers y auditores de compliance  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Diseño de APIs](#2-principios-de-diseño-de-apis)
- [3. Estándares REST](#3-estándares-rest)
- [4. Estándares GraphQL](#4-estándares-graphql)
- [5. Estándares gRPC](#5-estándares-grpc)
- [6. Estándares de Eventos](#6-estándares-de-eventos)
- [7. Versionado de APIs](#7-versionado-de-apis)
- [8. Manejo de Errores](#8-manejo-de-errores)
- [9. Paginación](#9-paginación)
- [10. Idempotencia](#10-idempotencia)
- [11. Seguridad y Autenticación](#11-seguridad-y-autenticación)
- [12. Performance y Optimización](#12-performance-y-optimización)
- [13. Documentación con OpenAPI 3.0](#13-documentación-con-openapi-30)
- [14. Testing de APIs](#14-testing-de-apis)
- [15. Deprecation Strategy](#15-deprecation-strategy)
- [16. ADRs de Diseño de APIs](#16-adrs-de-diseño-de-apis)
- [17. Referencias Cruzadas](#17-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **API Design Standards** define los estándares técnicos y de diseño para todas las APIs del ecosistema HAYATE. Es el documento de referencia obligatorio para los 17 motores de dominio y 2 motores transversales, garantizando **consistencia, seguridad, performance y experiencia de desarrollador** en todas las interfaces del sistema.

### 1.2. Alcance

Este documento cubre:

- ✅ **APIs REST** para comunicación externa e interna
- ✅ **GraphQL** para queries complejas y flexibles
- ✅ **gRPC** para comunicación interna de alta performance
- ✅ **Event-driven APIs** para arquitectura reactiva
- ✅ **Versionado** y estrategia de deprecación
- ✅ **Seguridad** con PQC, ZKP y OAuth 2.0
- ✅ **Performance** con rate limiting, caching y compression
- ✅ **Documentación** con OpenAPI 3.0
- ✅ **Testing** con contract testing y integration testing

### 1.3. Principios Fundamentales

1. **API-First Design**: Las APIs se diseñan antes de implementar; son el contrato entre servicios.
2. **Consistency over Cleverness**: Patrones consistentes en todas las APIs.
3. **Security by Default**: Autenticación y autorización en cada endpoint.
4. **Performance as Feature**: Latencia p95 < 200ms es una promesa, no un target.
5. **Developer Experience**: Documentación clara, ejemplos prácticos, errores útiles.
6. **Backwards Compatibility**: Cambios no breaking siempre que sea posible.
7. **Observability Native**: Logs, métricas y traces en cada request.
8. **PQC Ready**: Preparado para criptografía post-cuántica desde el día 1.

---

## 2. Principios de Diseño de APIs

### 2.1. Los 10 Principios de APIs de HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **API1** | **Resource-Oriented** | Las APIs modelan recursos, no acciones | RESTful nouns, no verbs |
| **API2** | **Consistent Naming** | Convenciones de nombres uniformes | camelCase para JSON, snake_case para URLs |
| **API3** | **Predictable Structure** | Estructura predecible en todas las APIs | `{version}/{resource}/{id}/{subresource}` |
| **API4** | **Appropriate HTTP Methods** | Uso correcto de métodos HTTP | GET, POST, PUT, PATCH, DELETE |
| **API5** | **Meaningful Status Codes** | Códigos de estado semánticos | 200, 201, 400, 401, 403, 404, 500 |
| **API6** | **Pagination by Default** | Paginación en todas las listas | Cursor-based o offset-based |
| **API7** | **Filtering and Sorting** | Capacidades de filtro y orden | Query parameters estándar |
| **API8** | **Partial Responses** | Soporte para campos específicos | `fields` parameter |
| **API9** | **Idempotency for Writes** | Operaciones idempotentes cuando sea posible | Idempotency keys |
| **API10** | **Versioning Strategy** | Versionado explícito de APIs | URL versioning (`/v1/`, `/v2/`) |

### 2.2. Comparación: APIs Tradicionales vs. HAYATE

| Aspecto | APIs Tradicionales | APIs HAYATE |
|---------|-------------------|-------------|
| **Autenticación** | API keys simples | OAuth 2.0 + OIDC + PQC signatures |
| **Autorización** | RBAC básico | RBAC + ReBAC + ABAC + ZKP |
| **Errores** | Códigos genéricos | Errores estructurados con context |
| **Paginación** | Offset-based | Cursor-based para performance |
| **Versionado** | Sin versionado o header | URL versioning explícito |
| **Rate Limiting** | Por IP | Por tenant + user + endpoint |
| **Caching** | Manual | Cache headers estándar + CDN |
| **Documentación** | Wiki o Confluence | OpenAPI 3.0 + examples |
| **Testing** | Manual o post-deploy | Contract testing en CI/CD |
| **Observability** | Logs básicos | OpenTelemetry traces + metrics |

---

## 3. Estándares REST

### 3.1. Estructura de URLs

**Patrón base:**
```
https://api.hayate.io/{version}/{resource}/{id}/{subresource}?{query_params}
```

**Ejemplos:**
```
GET    /v1/equinos                          # Lista de equinos
GET    /v1/equinos/{id}                     # Equino específico
POST   /v1/equinos                          # Crear equino
PUT    /v1/equinos/{id}                     # Actualizar equino (reemplazo)
PATCH  /v1/equinos/{id}                     # Actualizar equino (parcial)
DELETE /v1/equinos/{id}                     # Eliminar equino

GET    /v1/equinos/{id}/historia-clinica    # Subrecurso
GET    /v1/equinos/{id}/propietarios        # Colección relacionada
POST   /v1/equinos/{id}/transferencias      # Acción sobre recurso
```

### 3.2. Convenciones de Nombres

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Recursos** | Sustantivos plurales, kebab-case | `/v1/equinos`, `/v1/historias-clinicas` |
| **IDs** | UUID v4 en path | `/v1/equinos/550e8400-e29b-41d4-a716-446655440000` |
| **Query params** | snake_case | `?estado_vital=Activo&fecha_desde=2026-01-01` |
| **Campos JSON** | camelCase | `{"fechaNacimiento": "2020-05-15"}` |
| **Headers custom** | kebab-case con prefijo `X-Hayate-` | `X-Hayate-Tenant-Id: tenant-123` |
| **Eventos** | PascalCase, pasado tense | `EquinoRegistrado`, `HistoriaClinicaActualizada` |

### 3.3. Métodos HTTP y Semántica

| Método | Idempotente | Safe | Uso | Ejemplo |
|--------|-------------|------|-----|---------|
| **GET** | ✅ | ✅ | Leer recurso | `GET /v1/equinos/{id}` |
| **POST** | ❌ | ❌ | Crear recurso | `POST /v1/equinos` |
| **PUT** | ✅ | ❌ | Reemplazar recurso | `PUT /v1/equinos/{id}` |
| **PATCH** | ❌ | ❌ | Actualizar parcialmente | `PATCH /v1/equinos/{id}` |
| **DELETE** | ✅ | ❌ | Eliminar recurso | `DELETE /v1/equinos/{id}` |
| **HEAD** | ✅ | ✅ | Metadata de recurso | `HEAD /v1/equinos/{id}` |
| **OPTIONS** | ✅ | ✅ | CORS preflight | `OPTIONS /v1/equinos` |

### 3.4. Request/Response Examples

**Create Equino:**
```http
POST /v1/equinos HTTP/1.1
Host: api.hayate.io
Authorization: Bearer {jwt_token}
X-Hayate-Tenant-Id: tenant-123
Content-Type: application/json
Idempotency-Key: unique-key-123

{
  "microchip": "012345678901234",
  "nombre": "Relámpago",
  "especie": "Equus caballus",
  "raza": "Criollo",
  "sexo": "Macho",
  "fechaNacimiento": "2020-05-15",
  "capa": "Tordillo",
  "tenantId": "tenant-123"
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /v1/equinos/550e8400-e29b-41d4-a716-446655440000
X-Request-Id: req-abc123
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999

{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "microchip": "012345678901234",
  "nombre": "Relámpago",
  "especie": "Equus caballus",
  "raza": "Criollo",
  "sexo": "Macho",
  "fechaNacimiento": "2020-05-15",
  "capa": "Tordillo",
  "estadoVital": "Activo",
  "tenantId": "tenant-123",
  "createdAt": "2026-12-10T14:30:00Z",
  "updatedAt": "2026-12-10T14:30:00Z"
}
```

---

## 4. Estándares GraphQL

### 4.1. Cuándo Usar GraphQL

**Usar GraphQL cuando:**
- Queries complejas con múltiples recursos relacionados
- Frontend necesita flexibilidad en campos retornados
- Mobile apps con limitaciones de bandwidth
- Aggregations y reporting

**No usar GraphQL cuando:**
- APIs simples CRUD
- Streaming en tiempo real (usar WebSockets)
- File uploads grandes (usar REST multipart)
- Cache HTTP estándar es crítico

### 4.2. Schema Design

**Ejemplo de Schema:**
```graphql
type Equino {
  id: ID!
  microchip: String
  nombre: String!
  especie: Especie!
  raza: String
  sexo: Sexo!
  fechaNacimiento: Date
  capa: String
  estadoVital: EstadoVital!
  propietario: Actor
  historiaClinica: [EpisodioAtencion]
  digitalTwin: DigitalTwin
  createdAt: DateTime!
  updatedAt: DateTime!
}

type Query {
  equino(id: ID!): Equino
  equinos(
    filter: EquinoFilter
    sort: [EquinoSort!]
    pagination: PaginationInput
  ): EquinoConnection!
}

type Mutation {
  crearEquino(input: CrearEquinoInput!): Equino!
  actualizarEquino(id: ID!, input: ActualizarEquinoInput!): Equino!
  eliminarEquino(id: ID!): Boolean!
}

input EquinoFilter {
  estadoVital: EstadoVital
  raza: String
  fechaNacimientoDesde: Date
  fechaNacimientoHasta: Date
}

input PaginationInput {
  first: Int
  after: String
  last: Int
  before: String
}

type EquinoConnection {
  edges: [EquinoEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type EquinoEdge {
  cursor: String!
  node: Equino!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}
```

### 4.3. Query Examples

**Query simple:**
```graphql
query GetEquino($id: ID!) {
  equino(id: $id) {
    id
    nombre
    estadoVital
    propietario {
      nombre
      email
    }
  }
}
```

**Query con paginación:**
```graphql
query GetEquinos($first: Int, $after: String) {
  equinos(pagination: { first: $first, after: $after }) {
    edges {
      cursor
      node {
        id
        nombre
        estadoVital
      }
    }
    pageInfo {
      hasNextPage
      endCursor
    }
    totalCount
  }
}
```

**Mutation:**
```graphql
mutation CrearEquino($input: CrearEquinoInput!) {
  crearEquino(input: $input) {
    id
    nombre
    estadoVital
    createdAt
  }
}
```

---

## 5. Estándares gRPC

### 5.1. Cuándo Usar gRPC

**Usar gRPC cuando:**
- Comunicación interna entre microservicios
- Alta performance requerida (< 10ms latency)
- Streaming bidireccional
- Strong typing con protobuf

**No usar gRPC cuando:**
- APIs públicas externas
- Browser clients (usar REST/GraphQL)
- Simple CRUD operations
- Cache HTTP es importante

### 5.2. Service Definition

**Ejemplo de Proto:**
```protobuf
syntax = "proto3";

package hayate.uma.v1;

option go_package = "github.com/hayate/uma/api/v1;umav1";

import "google/protobuf/timestamp.proto";
import "google/protobuf/empty.proto";

service EquinoService {
  rpc GetEquino(GetEquinoRequest) returns (EquinoResponse);
  rpc ListEquinos(ListEquinosRequest) returns (ListEquinosResponse);
  rpc CreateEquino(CreateEquinoRequest) returns (EquinoResponse);
  rpc UpdateEquino(UpdateEquinoRequest) returns (EquinoResponse);
  rpc DeleteEquino(DeleteEquinoRequest) returns (google.protobuf.Empty);
  
  // Streaming
  rpc WatchEquinos(WatchEquinosRequest) returns (stream EquinoEvent);
}

message GetEquinoRequest {
  string id = 1;
  string tenant_id = 2;
}

message EquinoResponse {
  Equino equino = 1;
}

message Equino {
  string id = 1;
  string microchip = 2;
  string nombre = 3;
  Especie especie = 4;
  string raza = 5;
  Sexo sexo = 6;
  google.protobuf.Timestamp fecha_nacimiento = 7;
  string capa = 8;
  EstadoVital estado_vital = 9;
  string tenant_id = 10;
  google.protobuf.Timestamp created_at = 11;
  google.protobuf.Timestamp updated_at = 12;
}

enum Especie {
  ESPECIE_UNSPECIFIED = 0;
  EQUUS_CABALLUS = 1;
  EQUUS_ASINUS = 2;
}

enum Sexo {
  SEXO_UNSPECIFIED = 0;
  MACHO = 1;
  HEMBRA = 2;
  CAPON = 3;
}

enum EstadoVital {
  ESTADO_VITAL_UNSPECIFIED = 0;
  ACTIVO = 1;
  EN_RESCATE = 2;
  EN_REHABILITACION = 3;
  RETIRADO = 4;
  FALLECIDO = 5;
}

message ListEquinosRequest {
  string tenant_id = 1;
  EquinoFilter filter = 2;
  int32 page_size = 3;
  string page_token = 4;
}

message EquinoFilter {
  optional EstadoVital estado_vital = 1;
  optional string raza = 2;
}

message ListEquinosResponse {
  repeated Equino equinos = 1;
  string next_page_token = 2;
  int32 total_count = 3;
}

message CreateEquinoRequest {
  Equino equino = 1;
  string idempotency_key = 2;
}

message UpdateEquinoRequest {
  string id = 1;
  Equino equino = 2;
  google.protobuf.FieldMask update_mask = 3;
}

message DeleteEquinoRequest {
  string id = 1;
}

message WatchEquinosRequest {
  string tenant_id = 1;
  repeated string equino_ids = 2;
}

message EquinoEvent {
  string equino_id = 1;
  EquinoEventType type = 2;
  Equino equino = 3;
  google.protobuf.Timestamp timestamp = 4;
}

enum EquinoEventType {
  EVENT_TYPE_UNSPECIFIED = 0;
  CREATED = 1;
  UPDATED = 2;
  DELETED = 3;
}
```

### 5.3. gRPC Interceptors

**Authentication Interceptor:**
```go
func AuthInterceptor() grpc.UnaryServerInterceptor {
    return func(
        ctx context.Context,
        req interface{},
        info *grpc.UnaryServerInfo,
        handler grpc.UnaryHandler,
    ) (interface{}, error) {
        // Extract JWT from metadata
        md, ok := metadata.FromIncomingContext(ctx)
        if !ok {
            return nil, status.Errorf(codes.Unauthenticated, "missing metadata")
        }
        
        token := md.Get("authorization")
        if len(token) == 0 {
            return nil, status.Errorf(codes.Unauthenticated, "missing token")
        }
        
        // Validate JWT
        claims, err := validateJWT(token[0])
        if err != nil {
            return nil, status.Errorf(codes.Unauthenticated, "invalid token: %v", err)
        }
        
        // Add claims to context
        ctx = context.WithValue(ctx, claimsKey, claims)
        
        return handler(ctx, req)
    }
}
```

**Logging Interceptor:**
```go
func LoggingInterceptor() grpc.UnaryServerInterceptor {
    return func(
        ctx context.Context,
        req interface{},
        info *grpc.UnaryServerInfo,
        handler grpc.UnaryHandler,
    ) (interface{}, error) {
        start := time.Now()
        
        resp, err := handler(ctx, req)
        
        duration := time.Since(start)
        log.WithFields(log.Fields{
            "method": info.FullMethod,
            "duration": duration,
            "error": err,
        }).Info("gRPC call")
        
        return resp, err
    }
}
```

---

## 6. Estándares de Eventos

### 6.1. CloudEvents Standard

**Estructura de Evento:**
```json
{
  "specversion": "1.0",
  "type": "com.hayate.uma.equino.registrado",
  "source": "/tenants/tenant-123/equinos/550e8400-e29b-41d4-a716-446655440000",
  "id": "event-abc123",
  "time": "2026-12-10T14:30:00Z",
  "datacontenttype": "application/json",
  "tenantid": "tenant-123",
  "actorid": "user-456",
  "epic": "UMA",
  "data": {
    "equino_id": "550e8400-e29b-41d4-a716-446655440000",
    "microchip": "012345678901234",
    "nombre": "Relámpago",
    "estado_vital": "Activo"
  }
}
```

### 6.2. Event Naming Convention

**Patrón:** `{domain}.{entity}.{action}`

**Ejemplos:**
- `com.hayate.uma.equino.registrado`
- `com.hayate.vita.historia-clinica.actualizada`
- `com.hayate.rescue.rescate.iniciado`
- `com.hayate.match.adopcion.completada`
- `com.hayate.kizushi.evento.sellado`

### 6.3. Event Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EquinoRegistrado",
  "type": "object",
  "required": ["equino_id", "microchip", "nombre", "tenant_id"],
  "properties": {
    "equino_id": {
      "type": "string",
      "format": "uuid"
    },
    "microchip": {
      "type": "string",
      "pattern": "^[0-9]{15}$"
    },
    "nombre": {
      "type": "string",
      "maxLength": 100
    },
    "tenant_id": {
      "type": "string",
      "format": "uuid"
    },
    "actor_id": {
      "type": "string",
      "format": "uuid"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time"
    }
  }
}
```

---

## 7. Versionado de APIs

### 7.1. Estrategia de Versionado

**URL Versioning (Recomendado):**
```
/v1/equinos
/v2/equinos
```

**Header Versioning (Alternativo):**
```
Accept: application/vnd.hayate.v1+json
```

### 7.2. Semantic Versioning para APIs

| Cambio | Versión | Ejemplo |
|--------|---------|---------|
| **Breaking change** | Major (v1 → v2) | Eliminar campo, cambiar tipo, renombrar recurso |
| **Non-breaking addition** | Minor (v1.0 → v1.1) | Agregar campo opcional, nuevo endpoint |
| **Bug fix** | Patch (v1.0.0 → v1.0.1) | Corregir comportamiento incorrecto |

### 7.3. Deprecation Policy

**Timeline:**
- **Month 0**: Anunciar deprecación en documentación
- **Month 3**: Agregar header `Deprecation: true` en responses
- **Month 6**: Agregar header `Sunset: <date>` en responses
- **Month 12**: API version removida

**Headers de Deprecación:**
```http
HTTP/1.1 200 OK
Deprecation: true
Sunset: Sat, 01 Jan 2028 00:00:00 GMT
Link: </v2/equinos>; rel="successor-version"
```

---

## 8. Manejo de Errores

### 8.1. Error Response Structure

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "El campo 'microchip' es obligatorio",
    "details": [
      {
        "field": "microchip",
        "message": "Debe tener 15 dígitos numéricos",
        "value": "123"
      }
    ],
    "requestId": "req-abc123",
    "timestamp": "2026-12-10T14:30:00Z",
    "documentation": "https://docs.hayate.io/errors/VALIDATION_ERROR"
  }
}
```

### 8.2. HTTP Status Codes

| Código | Uso | Ejemplo |
|--------|-----|---------|
| **200** | OK | GET exitoso |
| **201** | Created | POST exitoso |
| **204** | No Content | DELETE exitoso |
| **400** | Bad Request | Validación fallida |
| **401** | Unauthorized | No autenticado |
| **403** | Forbidden | Sin permisos |
| **404** | Not Found | Recurso no existe |
| **409** | Conflict | Recurso duplicado |
| **422** | Unprocessable Entity | Validación semántica |
| **429** | Too Many Requests | Rate limit excedido |
| **500** | Internal Server Error | Error no esperado |
| **503** | Service Unavailable | Servicio caído |

### 8.3. Error Codes

| Error Code | HTTP Status | Descripción |
|------------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Error de validación de input |
| `AUTHENTICATION_REQUIRED` | 401 | No autenticado |
| `INSUFFICIENT_PERMISSIONS` | 403 | Sin permisos suficientes |
| `RESOURCE_NOT_FOUND` | 404 | Recurso no encontrado |
| `DUPLICATE_RESOURCE` | 409 | Recurso ya existe |
| `BUSINESS_RULE_VIOLATION` | 422 | Regla de negocio violada |
| `RATE_LIMIT_EXCEEDED` | 429 | Límite de requests excedido |
| `INTERNAL_ERROR` | 500 | Error interno del servidor |
| `SERVICE_UNAVAILABLE` | 503 | Servicio no disponible |
| `PQC_SIGNATURE_INVALID` | 400 | Firma PQC inválida |
| `ZKP_VERIFICATION_FAILED` | 403 | Verificación ZKP falló |

---

## 9. Paginación

### 9.1. Cursor-Based Pagination (Recomendado)

**Request:**
```http
GET /v1/equinos?first=20&after=cursor-abc123
```

**Response:**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "nombre": "Relámpago"
    }
  ],
  "pagination": {
    "hasNextPage": true,
    "hasPreviousPage": false,
    "startCursor": "cursor-abc123",
    "endCursor": "cursor-def456",
    "totalCount": 150
  }
}
```

### 9.2. Offset-Based Pagination (Alternativo)

**Request:**
```http
GET /v1/equinos?page=2&pageSize=20&sortBy=nombre&sortOrder=asc
```

**Response:**
```json
{
  "data": [...],
  "pagination": {
    "page": 2,
    "pageSize": 20,
    "totalPages": 8,
    "totalCount": 150
  }
}
```

### 9.3. Best Practices

- **Default page size**: 20 items
- **Maximum page size**: 100 items
- **Use cursor-based** para datasets grandes o en tiempo real
- **Use offset-based** para UI con navegación de páginas
- **Always return total count** cuando sea posible
- **Include navigation links** en responses

---

## 10. Idempotencia

### 10.1. Idempotency Keys

**Header:**
```http
Idempotency-Key: unique-key-123
```

**Implementación:**
```typescript
async function createEquino(req: Request, res: Response) {
  const idempotencyKey = req.headers['idempotency-key'];
  
  if (idempotencyKey) {
    // Check if request already processed
    const existing = await idempotencyStore.get(idempotencyKey);
    if (existing) {
      return res.status(200).json(existing.response);
    }
  }
  
  // Process request
  const equino = await equinoService.create(req.body);
  
  // Store response
  if (idempotencyKey) {
    await idempotencyStore.set(idempotencyKey, {
      response: equino,
      expiresAt: Date.now() + 24 * 60 * 60 * 1000 // 24 hours
    });
  }
  
  return res.status(201).json(equino);
}
```

### 10.2. Idempotent Operations

| Método | Idempotente | Estrategia |
|--------|-------------|------------|
| **GET** | ✅ | Natural |
| **PUT** | ✅ | Replace entire resource |
| **DELETE** | ✅ | Natural (404 if already deleted) |
| **POST** | ❌ | Requiere idempotency key |
| **PATCH** | ❌ | Requiere idempotency key |

---

## 11. Seguridad y Autenticación

### 11.1. Authentication Methods

| Método | Uso | Implementación |
|--------|-----|----------------|
| **OAuth 2.0 + OIDC** | APIs públicas y privadas | Authorization Code Flow + PKCE |
| **JWT Bearer Tokens** | Service-to-service | RS256 + ML-DSA (hybrid PQC) |
| **API Keys** | Third-party integrations | Header `X-API-Key` |
| **Mutual TLS** | Internal services | mTLS con certificados X.509 |
| **Webhook Signatures** | Webhook verification | HMAC-SHA256 + PQC |

### 11.2. Authorization Headers

```http
Authorization: Bearer {jwt_token}
X-Hayate-Tenant-Id: tenant-123
X-Hayate-Request-Id: req-abc123
X-Hayate-Signature: Ed25519_signature_base64
X-Hayate-PQC-Signature: ML-DSA_signature_base64
```

### 11.3. Rate Limiting

**Headers:**
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1638316800
Retry-After: 60
```

**Limits por Tenant:**
| Endpoint Type | Limit | Window |
|---------------|-------|--------|
| **Read operations** | 1000 requests | per minute |
| **Write operations** | 100 requests | per minute |
| **Authentication** | 10 requests | per minute |
| **File uploads** | 50 requests | per hour |

---

## 12. Performance y Optimización

### 12.1. Caching Strategy

**Cache Headers:**
```http
Cache-Control: public, max-age=3600
ETag: "abc123"
Last-Modified: Wed, 10 Dec 2026 14:30:00 GMT
```

**Cache Levels:**
| Level | TTL | Uso |
|-------|-----|-----|
| **CDN (CloudFront)** | 1 hora | Static assets, public APIs |
| **API Gateway (Redis)** | 5 minutos | Read operations |
| **Application (L1 cache)** | 1 minuto | Frequent queries |
| **Database (query cache)** | 30 segundos | Complex queries |

### 12.2. Compression

**Request/Response Compression:**
```http
Accept-Encoding: gzip, deflate, br
Content-Encoding: gzip
```

**Compression Levels:**
- **gzip**: General purpose (60-70% reduction)
- **brotli**: Text-heavy content (70-80% reduction)
- **protobuf**: Binary serialization (80-90% reduction)

### 12.3. Performance Budgets

| Métrica | Target | Medición |
|---------|--------|----------|
| **Latency p50** | < 100ms | APM (Datadog, New Relic) |
| **Latency p95** | < 200ms | APM |
| **Latency p99** | < 500ms | APM |
| **Throughput** | > 1000 req/s | Load testing (k6) |
| **Error rate** | < 0.1% | Monitoring |
| **Payload size** | < 100KB | Response analysis |

---

## 13. Documentación con OpenAPI 3.0

### 13.1. OpenAPI Specification

**Ejemplo completo:**
```yaml
openapi: 3.0.3
info:
  title: HAYATE UMA API
  description: Motor de Identidad y Ciclo de Vida Equino
  version: 1.0.0
  contact:
    name: HAYATE API Support
    email: api-support@hayate.io
  license:
    name: Proprietary

servers:
  - url: https://api.hayate.io/v1
    description: Production
  - url: https://staging-api.hayate.io/v1
    description: Staging

paths:
  /equinos:
    get:
      summary: Listar equinos
      operationId: listEquinos
      tags:
        - Equinos
      parameters:
        - name: estado_vital
          in: query
          schema:
            type: string
            enum: [Activo, En_Rescate, En_Rehabilitacion, Retirado, Fallecido]
        - name: tenant_id
          in: query
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Lista de equinos
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/Equino'
                  pagination:
                    $ref: '#/components/schemas/Pagination'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
    
    post:
      summary: Crear equino
      operationId: createEquino
      tags:
        - Equinos
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearEquinoRequest'
      responses:
        '201':
          description: Equino creado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Equino'
        '400':
          $ref: '#/components/responses/BadRequest'
        '409':
          $ref: '#/components/responses/Conflict'

components:
  schemas:
    Equino:
      type: object
      properties:
        id:
          type: string
          format: uuid
        microchip:
          type: string
          pattern: '^[0-9]{15}$'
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
        fechaNacimiento:
          type: string
          format: date
        estadoVital:
          type: string
          enum: [Activo, En_Rescate, En_Rehabilitacion, Retirado, Fallecido]
        tenantId:
          type: string
          format: uuid
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time
    
    CrearEquinoRequest:
      type: object
      required: [microchip, nombre, especie, sexo, tenantId]
      properties:
        microchip:
          type: string
          pattern: '^[0-9]{15}$'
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
        fechaNacimiento:
          type: string
          format: date
        tenantId:
          type: string
          format: uuid
    
    Pagination:
      type: object
      properties:
        hasNextPage:
          type: boolean
        hasPreviousPage:
          type: boolean
        startCursor:
          type: string
        endCursor:
          type: string
        totalCount:
          type: integer
  
  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Unauthorized:
      description: Unauthorized
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Forbidden:
      description: Forbidden
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Conflict:
      description: Conflict
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
  
  schemas:
    Error:
      type: object
      properties:
        error:
          type: object
          properties:
            code:
              type: string
            message:
              type: string
            details:
              type: array
              items:
                type: object
            requestId:
              type: string
            timestamp:
              type: string
              format: date-time
            documentation:
              type: string
              format: uri
  
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key

security:
  - BearerAuth: []
  - ApiKeyAuth: []
```

### 13.2. Documentation Best Practices

- **Always provide examples** for requests and responses
- **Document all error codes** with descriptions
- **Include authentication requirements** for each endpoint
- **Specify rate limits** per endpoint
- **Provide curl examples** for quick testing
- **Link to related resources** and documentation

---

## 14. Testing de APIs

### 14.1. Testing Pyramid

```
        ┌─────────┐
        │   E2E   │  10%
       ┌┴─────────┴┐
       │Integration│  20%
      ┌┴───────────┴┐
      │    Unit     │  70%
      └─────────────┘
```

### 14.2. Contract Testing

**Herramienta: Pact**

```typescript
// Provider test
import { Pact } from '@pact-foundation/pact';

describe('UMA API Provider', () => {
  const provider = new Pact({
    consumer: 'MATCH',
    provider: 'UMA',
  });

  beforeAll(() => provider.setup());
  afterAll(() => provider.finalize());

  it('should accept a valid getEquino request', async () => {
    await provider.addInteraction({
      state: 'equino exists',
      uponReceiving: 'a request to get an equino',
      withRequest: {
        method: 'GET',
        path: '/v1/equinos/550e8400-e29b-41d4-a716-446655440000',
      },
      willRespondWith: {
        status: 200,
        body: {
          id: '550e8400-e29b-41d4-a716-446655440000',
          nombre: 'Relámpago',
          estadoVital: 'Activo',
        },
      },
    });

    // Test implementation
  });
});
```

### 14.3. Load Testing

**Herramienta: k6**

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 100 },
    { duration: '1m', target: 100 },
    { duration: '30s', target: 0 },
  ],
};

export default function () {
  const res = http.get('https://api.hayate.io/v1/equinos');
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });
  
  sleep(1);
}
```

---

## 15. Deprecation Strategy

### 15.1. Deprecation Timeline

| Fase | Duración | Acción |
|------|----------|--------|
| **Announcement** | Month 0 | Documentar deprecación en changelog |
| **Warning** | Month 3 | Agregar header `Deprecation: true` |
| **Sunset Warning** | Month 6 | Agregar header `Sunset: <date>` |
| **Removal** | Month 12 | API version removida |

### 15.2. Deprecation Headers

```http
HTTP/1.1 200 OK
Deprecation: true
Sunset: Sat, 01 Jan 2028 00:00:00 GMT
Link: </v2/equinos>; rel="successor-version"
```

### 15.3. Migration Guide

**Documentar:**
- Razón de deprecación
- Guía de migración paso a paso
- Ejemplos de código antes/después
- Timeline claro de soporte
- Contacto de soporte para migración

---

## 16. ADRs de Diseño de APIs

### 16.1. ADR-API-001: API-First Design con OpenAPI 3.0

- **Estado**: Aceptado
- **Contexto**: Necesidad de consistencia y documentación en todas las APIs
- **Decisión**: Todas las APIs se diseñan primero en OpenAPI 3.0 antes de implementar
- **Consecuencias**:
  - ✅ Documentación automática
  - ✅ Contract testing
  - ✅ Client generation
  - ⚠️ Overhead inicial de diseño
  - ⚠️ Requiere disciplina de equipo

### 16.2. ADR-API-002: URL Versioning para APIs Públicas

- **Estado**: Aceptado
- **Contexto**: Necesidad de backwards compatibility para clientes externos
- **Decisión**: Usar URL versioning (`/v1/`, `/v2/`) para APIs públicas
- **Consecuencias**:
  - ✅ Clear versioning
  - ✅ Easy routing
  - ✅ Browser-friendly
  - ⚠️ URL proliferation
  - ⚠️ Requires proxy/gateway

### 16.3. ADR-API-003: Cursor-Based Pagination para Datasets Grandes

- **Estado**: Aceptado
- **Contexto**: Offset-based pagination tiene performance issues con datasets grandes
- **Decisión**: Usar cursor-based pagination para todas las APIs con > 10K registros
- **Consecuencias**:
  - ✅ Consistent performance
  - ✅ No duplicate/missing items
  - ⚠️ No random access
  - ⚠️ More complex implementation

### 16.4. ADR-API-004: Idempotency Keys para Operaciones Críticas

- **Estado**: Aceptado
- **Contexto**: Operaciones financieras y legales deben ser idempotentes
- **Decisión**: Requerir `Idempotency-Key` header para POST/PATCH en endpoints críticos
- **Consecuencias**:
  - ✅ Safe retries
  - ✅ No duplicate charges
  - ⚠️ Client must generate keys
  - ⚠️ Storage overhead for key tracking

### 16.5. ADR-API-005: PQC Signatures en Headers para Documentos Legales

- **Estado**: Aceptado
- **Contexto**: APIs que manejan documentos legales requieren firmas PQC
- **Decisión**: Agregar headers `X-Hayate-Signature` (Ed25519) y `X-Hayate-PQC-Signature` (ML-DSA)
- **Consecuencias**:
  - ✅ Legal validity 20+ years
  - ✅ Quantum-resistant
  - ⚠️ Larger headers (~3KB)
  - ⚠️ Performance overhead

### 16.6. ADR-API-006: Rate Limiting por Tenant y Endpoint

- **Estado**: Aceptado
- **Contexto**: Necesidad de proteger APIs de abuso y garantizar fairness
- **Decisión**: Implementar rate limiting por tenant, user, y endpoint type
- **Consecuencias**:
  - ✅ Fair resource usage
  - ✅ Protection against abuse
  - ⚠️ Complexity in implementation
  - ⚠️ Potential false positives

### 16.7. ADR-API-007: GraphQL para Queries Complejas, REST para CRUD

- **Estado**: Aceptado
- **Contexto**: Diferentes patrones de acceso requieren diferentes protocolos
- **Decisión**: REST para operaciones CRUD simples, GraphQL para queries complejas y flexibles
- **Consecuencias**:
  - ✅ Right tool for each job
  - ✅ Flexibility where needed
  - ⚠️ Two protocols to maintain
  - ⚠️ Learning curve for team

---

## 17. Referencias Cruzadas

### 17.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **System Architecture Overview** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD para APIs |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Seguridad de APIs |
| **Testing Strategy** | `00_Global/E_Calidad_Diseño/Testing_Strategy.md` | Testing de APIs |
| **Observability Strategy** | `00_Global/E_Calidad_Diseño/Observability_Strategy.md` | Monitoreo de APIs |

### 17.2. Estándares Externos

| Estándar | Organización | URL |
|----------|--------------|-----|
| **OpenAPI 3.0** | OpenAPI Initiative | https://www.openapis.org/ |
| **REST** | Fielding | https://restfulapi.net/ |
| **GraphQL** | GraphQL Foundation | https://graphql.org/ |
| **gRPC** | CNCF | https://grpc.io/ |
| **CloudEvents** | CNCF | https://cloudevents.io/ |
| **OAuth 2.0** | IETF | https://oauth.net/2/ |
| **JWT** | IETF | https://jwt.io/ |
| **PQC Standards** | NIST | https://csrc.nist.gov/projects/post-quantum-cryptography |

### 17.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **API Design** | Stoplight, Apimatic | OpenAPI design |
| **API Gateway** | Kong, AWS API Gateway | Routing, auth, rate limiting |
| **Testing** | Postman, Pact, k6 | Contract, load testing |
| **Documentation** | Swagger UI, Redoc | API documentation |
| **Monitoring** | Datadog, New Relic | API performance |
| **Security** | OWASP ZAP, 42Crunch | API security testing |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de API Design Standards con REST, GraphQL, gRPC, eventos, versionado, errores, paginación, idempotencia, seguridad, performance, OpenAPI, testing y deprecación |

---

## 📎 Anexos

- **Anexo A:** OpenAPI templates por motor (`00_Global/E_Calidad_Diseño/API_Templates/`)
- **Anexo B:** Postman collections (`00_Global/E_Calidad_Diseño/Postman_Collections/`)
- **Anexo C:** Contract testing examples (`00_Global/E_Calidad_Diseño/Contract_Tests/`)
- **Anexo D:** Load testing scripts (`00_Global/E_Calidad_Diseño/Load_Tests/`)
- **Anexo E:** API changelog (`00_Global/E_Calidad_Diseño/API_Changelog.md`)
- **Anexo F:** Migration guides (`00_Global/E_Calidad_Diseño/Migration_Guides/`)
- **Anexo G:** OpenAPI 3.0 Specification (`https://spec.openapis.org/oas/v3.0.3`)
- **Anexo H:** REST API Design Guide (`https://restfulapi.net/`)
- **Anexo I:** GraphQL Best Practices (`https://graphql.org/learn/best-practices/`)
- **Anexo J:** gRPC Documentation (`https://grpc.io/docs/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — APIs consistentes, seguras y de alta performance</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>