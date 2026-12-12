# 06_API_Contract_OpenAPI — Contrato de APIs OpenAPI 3.0 del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Contrato de APIs — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por API Architects, Frontend/Backend Developers, Integration Specialists y auditores de seguridad  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Diseño de APIs](#2-principios-de-diseño-de-apis)
- [3. Especificación OpenAPI 3.0 Completa](#3-especificación-openapi-30-completa)
- [4. Endpoints por Recurso](#4-endpoints-por-recurso)
- [5. Autenticación y Autorización](#5-autenticación-y-autorización)
- [6. Versionado y Deprecation](#6-versionado-y-deprecation)
- [7. Request/Response Examples](#7-requestresponse-examples)
- [8. Error Handling](#8-error-handling)
- [9. Pagination, Filtering y Sorting](#9-pagination-filtering-y-sorting)
- [10. Rate Limiting y Throttling](#10-rate-limiting-y-throttling)
- [11. Performance Targets](#11-performance-targets)
- [12. Security Considerations](#12-security-considerations)
- [13. Integration with Other Motors](#13-integration-with-other-motors)
- [14. SDKs y Client Libraries](#14-sdks-y-client-libraries)
- [15. ADRs de APIs](#15-adrs-de-apis)
- [16. Referencias Cruzadas](#16-referencias-cruzadas)
- [17. Historial de Cambios](#17-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **API Contract** define el **contrato completo de APIs REST** del motor UMA (馬) en formato **OpenAPI 3.0**. Establece todos los **endpoints**, **request/response schemas**, **autenticación**, **autorización**, **validaciones**, **error handling** y **performance targets** que deben cumplir las APIs de identidad y ciclo de vida equino.

### 1.2. Propósito

1. **Contrato formal** entre frontend, backend y consumidores externos
2. **Documentación viva** que se mantiene sincronizada con la implementación
3. **Base para code generation** de SDKs y client libraries
4. **Referencia para testing** de APIs (contract testing, integration testing)
5. **Especificación para API Gateway** (routing, rate limiting, auth)
6. **Guía para desarrolladores** de integraciones externas

### 1.3. Alcance

Este contrato cubre:

- ✅ **CRUD completo** de equinos y sus entidades relacionadas
- ✅ **Búsqueda y filtrado** avanzado de equinos
- ✅ **Gestión de identificadores** (DID, microchip, UELN)
- ✅ **Gestión de propietarios** y transferencias
- ✅ **Gestión de genealogía** y DNA
- ✅ **Gestión de documentos** con firmas PQC
- ✅ **Transiciones de estado** del ciclo de vida
- ✅ **Generación de Pasaporte de Vida** (VC)
- ✅ **Publicación Firewall** para perfiles públicos
- ✅ **Eventos de dominio** emitidos por las APIs
- ✅ **Autenticación OAuth 2.0 + OIDC**
- ✅ **Autorización RBAC + ABAC + ReBAC**
- ✅ **Rate limiting y throttling**
- ✅ **Versionado y deprecation policy**

### 1.4. No Alcance

- ❌ APIs de historia clínica (→ **VITA**)
- ❌ APIs de operativos de rescate (→ **RESCUE**)
- ❌ APIs de rehabilitación (→ **KAIFUKU`)
- ❌ APIs de adopción (→ **MATCH**)
- ❌ APIs de actores humanos (→ **HITO**)
- ❌ APIs de eventos sellados (→ **KIZUSHI**)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | **Implementa**: las APIs exponen el modelo de dominio |
| `04_Identifier_Standards.md` | **Valida**: las APIs validan identificadores según estándares |
| `05_Data_Dictionary.md` | **Expone**: las APIs exponen los datos definidos en el diccionario |
| `03_Business_Rules_Catalog.md` | **Aplica**: las APIs aplican reglas de negocio |
| `API_Design_Standards.md` (Global) | **Sigue**: sigue los estándares globales de diseño de APIs |

---

## 2. Principios de Diseño de APIs

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **API1** | **Resource-Oriented** | APIs modelan recursos, no acciones | Sustantivos plurales en URLs |
| **API2** | **RESTful** | Sigue restricciones REST | HTTP methods semánticos |
| **API3** | **Consistent** | Mismos patrones en todas las APIs | Naming conventions, error format |
| **API4** | **Versioned** | APIs versionadas explícitamente | URL versioning (`/v1/`) |
| **API5** | **Secure by Default** | Autenticación y autorización en cada endpoint | OAuth 2.0 + RBAC/ABAC |
| **API6** | **Performant** | Latencia p95 < 200ms | Caching, pagination, field selection |
| **API7** | **Documented** | Documentación completa y actualizada | OpenAPI 3.0 + examples |
| **API8** | **Testable** | APIs diseñadas para testing | Contract testing, mock servers |
| **API9** | **Observable** | Logs, métricas y traces en cada request | OpenTelemetry integration |
| **API10** | **Evolvable** | APIs pueden evolucionar sin breaking changes | Deprecation policy, backward compatibility |

### 2.2. Comparación: APIs Tradicionales vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Formato** | SOAP o REST básico | REST + OpenAPI 3.0 + GraphQL (opcional) |
| **Autenticación** | API keys simples | OAuth 2.0 + OIDC + PQC signatures |
| **Autorización** | RBAC básico | RBAC + ABAC + ReBAC + ZKP |
| **Versionado** | Sin versionado o header | URL versioning explícito |
| **Error handling** | Códigos genéricos | Errores estructurados con context |
| **Pagination** | Offset-based | Cursor-based para performance |
| **Rate limiting** | Por IP | Por tenant + user + endpoint |
| **Documentation** | Wiki o Confluence | OpenAPI 3.0 + examples + SDKs |
| **Testing** | Manual o post-deploy | Contract testing en CI/CD |
| **Observability** | Logs básicos | OpenTelemetry traces + metrics |

---

## 3. Especificación OpenAPI 3.0 Completa

### 3.1. OpenAPI Specification

```yaml
openapi: 3.0.3
info:
  title: HAYATE UMA API — Identidad y Ciclo de Vida Equino
  description: |
    API REST para gestionar la identidad y ciclo de vida de equinos en el sistema HAYATE.
    
    ## Características principales:
    - Gestión completa de identidad equina (DID, microchip, UELN)
    - Ciclo de vida desde nacimiento hasta fallecimiento
    - Genealogía y pedigree certificado
    - Documentos con firma PQC + LTV
    - Pasaporte de Vida (Verifiable Credential)
    - Publication Firewall para privacidad
    - Integración con SENASA, FEI, Stud Books
    
    ## Autenticación:
    - OAuth 2.0 + OIDC
    - JWT Bearer tokens
    - API keys para integraciones externas
    
    ## Versionado:
    - URL versioning (/v1/, /v2/)
    - Deprecation policy de 12 meses
    
    ## Rate Limiting:
    - 1000 requests/minuto para operaciones de lectura
    - 100 requests/minuto para operaciones de escritura
    - 10 requests/minuto para operaciones de autenticación
    
  version: 1.0.0
  contact:
    name: HAYATE API Support
    email: api-support@hayate.io
    url: https://docs.hayate.io/api
  license:
    name: Proprietary
    url: https://hayate.io/license

servers:
  - url: https://api.hayate.io/v1
    description: Production
  - url: https://staging-api.hayate.io/v1
    description: Staging
  - url: https://dev-api.hayate.io/v1
    description: Development

tags:
  - name: Equinos
    description: Gestión de equinos (CRUD completo)
  - name: Identificadores
    description: Gestión de identificadores (DID, microchip, UELN)
  - name: Propietarios
    description: Gestión de propietarios y transferencias
  - name: Genealogía
    description: Gestión de genealogía y pedigree
  - name: Documentos
    description: Gestión de documentos con firma PQC
  - name: Estado Vital
    description: Transiciones de estado del ciclo de vida
  - name: Pasaporte de Vida
    description: Generación de Verifiable Credentials
  - name: Búsqueda
    description: Búsqueda avanzada de equinos
  - name: Publicación
    description: Perfiles públicos con Publication Firewall

paths:
  /equinos:
    get:
      tags:
        - Equinos
      summary: Listar equinos
      description: Retorna una lista paginada de equinos del tenant del usuario autenticado
      operationId: listarEquinos
      parameters:
        - $ref: '#/components/parameters/PageSize'
        - $ref: '#/components/parameters/Cursor'
        - name: estado_vital
          in: query
          description: Filtrar por estado vital
          schema:
            type: string
            enum: [NN, Activo, En_Rescate, En_Rehabilitacion, Adoptado, Retirado, Fallecido]
        - name: raza
          in: query
          description: Filtrar por raza
          schema:
            type: string
        - name: sexo
          in: query
          description: Filtrar por sexo
          schema:
            type: string
            enum: [Macho, Hembra, Capon]
        - name: search
          in: query
          description: Búsqueda por nombre o identificador
          schema:
            type: string
        - name: sort
          in: query
          description: Campo de ordenamiento
          schema:
            type: string
            enum: [nombre, fecha_nacimiento, created_at, updated_at]
            default: created_at
        - name: order
          in: query
          description: Dirección de ordenamiento
          schema:
            type: string
            enum: [asc, desc]
            default: desc
      responses:
        '200':
          description: Lista de equinos
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoListResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '429':
          $ref: '#/components/responses/TooManyRequests'
      security:
        - bearerAuth: []
        - apiKeyAuth: []
    
    post:
      tags:
        - Equinos
      summary: Crear equino
      description: Crea un nuevo equino con identidad única (DID)
      operationId: crearEquino
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearEquinoRequest'
            examples:
              equino_identificado:
                $ref: '#/components/examples/CrearEquinoIdentificado'
              equino_nn:
                $ref: '#/components/examples/CrearEquinoNN'
      responses:
        '201':
          description: Equino creado exitosamente
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '409':
          $ref: '#/components/responses/Conflict'
        '422':
          $ref: '#/components/responses/UnprocessableEntity'
        '429':
          $ref: '#/components/responses/TooManyRequests'
      security:
        - bearerAuth: []
      x-rate-limit:
        requests: 100
        period: 60

  /equinos/{equinoId}:
    get:
      tags:
        - Equinos
      summary: Consultar equino por ID
      description: Retorna los detalles completos de un equino
      operationId: consultarEquino
      parameters:
        - $ref: '#/components/parameters/EquinoId'
        - name: fields
          in: query
          description: Campos a incluir en la respuesta (field selection)
          schema:
            type: string
          example: "id,did,nombre,estado_vital,identificadores"
      responses:
        '200':
          description: Detalles del equino
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '429':
          $ref: '#/components/responses/TooManyRequests'
      security:
        - bearerAuth: []
        - apiKeyAuth: []
    
    patch:
      tags:
        - Equinos
      summary: Actualizar equino
      description: Actualiza atributos de un equino con versionado
      operationId: actualizarEquino
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ActualizarEquinoRequest'
      responses:
        '200':
          description: Equino actualizado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          $ref: '#/components/responses/Conflict'
        '422':
          $ref: '#/components/responses/UnprocessableEntity'
        '429':
          $ref: '#/components/responses/TooManyRequests'
      security:
        - bearerAuth: []
    
    delete:
      tags:
        - Equinos
      summary: Eliminar equino (soft delete)
      description: Marca un equino como eliminado (soft delete con deleted_at)
      operationId: eliminarEquino
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      responses:
        '204':
          description: Equino eliminado
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '429':
          $ref: '#/components/responses/TooManyRequests'
      security:
        - bearerAuth: []

  /equinos/{equinoId}/identificadores:
    get:
      tags:
        - Identificadores
      summary: Listar identificadores de un equino
      operationId: listarIdentificadores
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      responses:
        '200':
          description: Lista de identificadores
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IdentificadorListResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
      security:
        - bearerAuth: []
    
    post:
      tags:
        - Identificadores
      summary: Agregar identificador a equino
      operationId: agregarIdentificador
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AgregarIdentificadorRequest'
      responses:
        '201':
          description: Identificador agregado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IdentificadorResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          $ref: '#/components/responses/Conflict'
      security:
        - bearerAuth: []

  /equinos/{equinoId}/identificadores/{identificadorId}:
    delete:
      tags:
        - Identificadores
      summary: Desvincular identificador
      operationId: desvincularIdentificador
      parameters:
        - $ref: '#/components/parameters/EquinoId'
        - $ref: '#/components/parameters/IdentificadorId'
      responses:
        '204':
          description: Identificador desvinculado
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
      security:
        - bearerAuth: []

  /equinos/{equinoId}/propietarios:
    get:
      tags:
        - Propietarios
      summary: Listar historial de propietarios
      operationId: listarPropietarios
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      responses:
        '200':
          description: Historial de propietarios
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PropietarioListResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
      security:
        - bearerAuth: []
    
    post:
      tags:
        - Propietarios
      summary: Transferir propiedad
      operationId: transferirPropiedad
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/TransferirPropiedadRequest'
      responses:
        '201':
          description: Propiedad transferida
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PropietarioResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          $ref: '#/components/responses/Conflict'
      security:
        - bearerAuth: []

  /equinos/{equinoId}/genealogia:
    get:
      tags:
        - Genealogía
      summary: Consultar genealogía
      operationId: consultarGenealogia
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      responses:
        '200':
          description: Genealogía del equino
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GenealogiaResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
      security:
        - bearerAuth: []
    
    put:
      tags:
        - Genealogía
      summary: Actualizar genealogía
      operationId: actualizarGenealogia
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ActualizarGenealogiaRequest'
      responses:
        '200':
          description: Genealogía actualizada
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/GenealogiaResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '422':
          $ref: '#/components/responses/UnprocessableEntity'
      security:
        - bearerAuth: []

  /equinos/{equinoId}/documentos:
    get:
      tags:
        - Documentos
      summary: Listar documentos de un equino
      operationId: listarDocumentos
      parameters:
        - $ref: '#/components/parameters/EquinoId'
        - name: tipo
          in: query
          description: Filtrar por tipo de documento
          schema:
            type: string
            enum: [CertificadoNacimiento, CertificadoDefuncion, ContratoAdopcion, ContratoTransferencia, CertificadoSanitario, CertificadoVacunacion, CertificadoDNA, CertificadoCompetencia, PasaporteVida, Foto, Video, Otro]
      responses:
        '200':
          description: Lista de documentos
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DocumentoListResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
      security:
        - bearerAuth: []
    
    post:
      tags:
        - Documentos
      summary: Subir documento
      operationId: subirDocumento
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              $ref: '#/components/schemas/SubirDocumentoRequest'
      responses:
        '201':
          description: Documento subido
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DocumentoResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '413':
          description: Payload Too Large
        '429':
          $ref: '#/components/responses/TooManyRequests'
      security:
        - bearerAuth: []

  /equinos/{equinoId}/estado-vital:
    patch:
      tags:
        - Estado Vital
      summary: Cambiar estado vital
      description: Transiciona el estado vital del equino (requiere validación de máquina de estados)
      operationId: cambiarEstadoVital
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CambiarEstadoVitalRequest'
      responses:
        '200':
          description: Estado vital cambiado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          $ref: '#/components/responses/Conflict'
        '422':
          $ref: '#/components/responses/UnprocessableEntity'
      security:
        - bearerAuth: []
      x-rate-limit:
        requests: 50
        period: 60

  /equinos/{equinoId}/pasaporte-vida:
    post:
      tags:
        - Pasaporte de Vida
      summary: Generar Pasaporte de Vida (VC)
      description: Genera un Verifiable Credential consolidado con toda la identidad del equino
      operationId: generarPasaporteVida
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      responses:
        '201':
          description: Pasaporte de Vida generado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PasaporteVidaResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          $ref: '#/components/responses/Conflict'
        '429':
          $ref: '#/components/responses/TooManyRequests'
      security:
        - bearerAuth: []
      x-rate-limit:
        requests: 10
        period: 60

  /equinos/search:
    get:
      tags:
        - Búsqueda
      summary: Búsqueda avanzada de equinos
      description: Búsqueda full-text con filtros avanzados
      operationId: buscarEquinos
      parameters:
        - name: q
          in: query
          description: Query de búsqueda (nombre, identificador, raza)
          required: true
          schema:
            type: string
            minLength: 2
        - $ref: '#/components/parameters/PageSize'
        - $ref: '#/components/parameters/Cursor'
      responses:
        '200':
          description: Resultados de búsqueda
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoSearchResponse'
        '400':
          $ref: '#/components/responses/BadRequest'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '429':
          $ref: '#/components/responses/TooManyRequests'
      security:
        - bearerAuth: []

  /equinos/microchip/{microchip}:
    get:
      tags:
        - Búsqueda
      summary: Buscar equino por microchip
      operationId: buscarEquinoPorMicrochip
      parameters:
        - name: microchip
          in: path
          required: true
          description: Microchip ISO 11784/11785 (15 dígitos)
          schema:
            type: string
            pattern: '^[0-9]{15}$'
      responses:
        '200':
          description: Equino encontrado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
      security:
        - bearerAuth: []

  /equinos/did/{did}:
    get:
      tags:
        - Búsqueda
      summary: Buscar equino por DID
      operationId: buscarEquinoPorDID
      parameters:
        - name: did
          in: path
          required: true
          description: DID W3C del equino
          schema:
            type: string
            pattern: '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
      responses:
        '200':
          description: Equino encontrado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
      security:
        - bearerAuth: []

  /equinos/ueln/{ueln}:
    get:
      tags:
        - Búsqueda
      summary: Buscar equino por UELN
      operationId: buscarEquinoPorUELN
      parameters:
        - name: ueln
          in: path
          required: true
          description: UELN (15 caracteres)
          schema:
            type: string
            pattern: '^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$'
      responses:
        '200':
          description: Equino encontrado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/EquinoResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
      security:
        - bearerAuth: []

  /equinos/{equinoId}/perfil-publico:
    get:
      tags:
        - Publicación
      summary: Obtener perfil público (sanitizado)
      description: Retorna perfil público con Publication Firewall aplicado (sin PII)
      operationId: obtenerPerfilPublico
      parameters:
        - $ref: '#/components/parameters/EquinoId'
      responses:
        '200':
          description: Perfil público sanitizado
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PerfilPublicoResponse'
        '404':
          $ref: '#/components/responses/NotFound'
      security: []  # Público, sin autenticación

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: |
        JWT token obtenido via OAuth 2.0 Authorization Code Flow + PKCE
    apiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key
      description: API key para integraciones externas (third-party services)

  parameters:
    EquinoId:
      name: equinoId
      in: path
      required: true
      description: UUID del equino
      schema:
        type: string
        format: uuid
    IdentificadorId:
      name: identificadorId
      in: path
      required: true
      description: UUID del identificador
      schema:
        type: string
        format: uuid
    PageSize:
      name: page_size
      in: query
      description: Número de elementos por página (máximo 100)
      schema:
        type: integer
        minimum: 1
        maximum: 100
        default: 20
    Cursor:
      name: cursor
      in: query
      description: Cursor para paginación (obtenido de respuesta anterior)
      schema:
        type: string

  schemas:
    EquinoResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        did:
          type: string
          pattern: '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
        nombre:
          type: string
          maxLength: 100
        raza:
          type: string
          maxLength: 100
        sexo:
          type: string
          enum: [Macho, Hembra, Capon]
        fecha_nacimiento:
          type: string
          format: date
        capa:
          type: string
          maxLength: 50
        estado_vital:
          type: string
          enum: [NN, Activo, En_Rescate, En_Rehabilitacion, Adoptado, Retirado, Fallecido]
        tenant_id:
          type: string
          format: uuid
        version:
          type: integer
          minimum: 0
        created_at:
          type: string
          format: date-time
        updated_at:
          type: string
          format: date-time
        identificadores:
          type: array
          items:
            $ref: '#/components/schemas/IdentificadorResponse'
        propietario_activo:
          $ref: '#/components/schemas/PropietarioResponse'
        genealogia:
          $ref: '#/components/schemas/GenealogiaResponse'
      required:
        - id
        - did
        - nombre
        - sexo
        - estado_vital
        - tenant_id
        - version
        - created_at
        - updated_at

    CrearEquinoRequest:
      type: object
      properties:
        nombre:
          type: string
          minLength: 1
          maxLength: 100
          pattern: '^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s\-'']+$'
        raza:
          type: string
          maxLength: 100
        sexo:
          type: string
          enum: [Macho, Hembra, Capon]
        fecha_nacimiento:
          type: string
          format: date
        capa:
          type: string
          maxLength: 50
        microchip:
          type: string
          pattern: '^[0-9]{15}$'
          description: Microchip ISO 11784/11785 (15 dígitos)
        ueln:
          type: string
          pattern: '^[A-Z]{3}[A-Z0-9]{3}[0-9]{9}$'
          description: UELN (15 caracteres)
        tenant_id:
          type: string
          format: uuid
      required:
        - nombre
        - sexo
        - tenant_id

    ActualizarEquinoRequest:
      type: object
      properties:
        nombre:
          type: string
          minLength: 1
          maxLength: 100
        raza:
          type: string
          maxLength: 100
        capa:
          type: string
          maxLength: 50
        fecha_nacimiento:
          type: string
          format: date
        justificacion:
          type: string
          minLength: 10
          maxLength: 500
          description: Justificación del cambio (requerida para audit trail)
      required:
        - justificacion

    IdentificadorResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [DID, Microchip, UELN, RegistroSENASA, RegistroFEI, RegistroStudBook, NombreRegistrado, Tattoo, Otro]
        valor:
          type: string
        verificado:
          type: boolean
        fecha_vinculacion:
          type: string
          format: date-time
        organismo_certificador:
          type: string
        fecha_verificacion:
          type: string
          format: date-time
        activo:
          type: boolean
        metadata:
          type: object
          additionalProperties: true
      required:
        - id
        - tipo
        - valor
        - verificado
        - fecha_vinculacion
        - activo

    AgregarIdentificadorRequest:
      type: object
      properties:
        tipo:
          type: string
          enum: [Microchip, UELN, RegistroSENASA, RegistroFEI, RegistroStudBook, NombreRegistrado, Tattoo, Otro]
        valor:
          type: string
          minLength: 1
          maxLength: 255
        organismo_certificador:
          type: string
          maxLength: 255
        metadata:
          type: object
          additionalProperties: true
      required:
        - tipo
        - valor

    PropietarioResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        actor_did:
          type: string
          pattern: '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
        tipo:
          type: string
          enum: [Particular, Santuario, Haras, Federacion, Estado, Otro]
        fecha_adquisicion:
          type: string
          format: date-time
        fecha_transferencia:
          type: string
          format: date-time
        activo:
          type: boolean
        metadata:
          type: object
          additionalProperties: true
      required:
        - id
        - actor_did
        - tipo
        - fecha_adquisicion
        - activo

    TransferirPropiedadRequest:
      type: object
      properties:
        nuevo_propietario_did:
          type: string
          pattern: '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
        tipo:
          type: string
          enum: [Particular, Santuario, Haras, Federacion, Estado, Otro]
        documento_transferencia_id:
          type: string
          format: uuid
          description: UUID del documento de transferencia firmado con PQC
        metadata:
          type: object
          additionalProperties: true
      required:
        - nuevo_propietario_did
        - tipo
        - documento_transferencia_id

    GenealogiaResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        padre_did:
          type: string
          pattern: '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
        madre_did:
          type: string
          pattern: '^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$'
        abuelo_paterno_did:
          type: string
        abuela_paterna_did:
          type: string
        abuelo_materno_did:
          type: string
        abuela_materna_did:
          type: string
        certificado_dna_id:
          type: string
          format: uuid
        stud_book:
          type: string
        numero_registro:
          type: string
        coeficiente_consanguinidad:
          type: number
          minimum: 0
          maximum: 1
          format: double
        metadata:
          type: object
          additionalProperties: true

    ActualizarGenealogiaRequest:
      type: object
      properties:
        padre_did:
          type: string
        madre_did:
          type: string
        abuelo_paterno_did:
          type: string
        abuela_paterna_did:
          type: string
        abuelo_materno_did:
          type: string
        abuela_materna_did:
          type: string
        certificado_dna_id:
          type: string
          format: uuid
        stud_book:
          type: string
        numero_registro:
          type: string

    DocumentoResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        tipo:
          type: string
          enum: [CertificadoNacimiento, CertificadoDefuncion, ContratoAdopcion, ContratoTransferencia, CertificadoSanitario, CertificadoVacunacion, CertificadoDNA, CertificadoCompetencia, PasaporteVida, Foto, Video, Otro]
        url:
          type: string
          format: uri
        hash_sha512:
          type: string
          pattern: '^[a-f0-9]{128}$'
        firma_pqc:
          $ref: '#/components/schemas/FirmaHibrida'
        fecha_emision:
          type: string
          format: date-time
        organismo_emisor:
          type: string
        ltv_archive_ref:
          type: string
        tamano_bytes:
          type: integer
          format: int64
        mime_type:
          type: string
        metadata:
          type: object
          additionalProperties: true
      required:
        - id
        - tipo
        - url
        - hash_sha512
        - firma_pqc
        - fecha_emision

    FirmaHibrida:
      type: object
      properties:
        clasica:
          type: string
          description: Firma Ed25519 (base64)
        pqc:
          type: string
          description: Firma ML-DSA-65 (base64)
        timestamp:
          type: string
          format: date-time
          description: Timestamp RFC 3161
        ltv_archive_ref:
          type: string
          description: Referencia al archivo LTV
      required:
        - clasica
        - pqc
        - timestamp

    SubirDocumentoRequest:
      type: object
      properties:
        tipo:
          type: string
          enum: [CertificadoNacimiento, CertificadoDefuncion, ContratoAdopcion, ContratoTransferencia, CertificadoSanitario, CertificadoVacunacion, CertificadoDNA, CertificadoCompetencia, PasaporteVida, Foto, Video, Otro]
        archivo:
          type: string
          format: binary
          description: Archivo del documento (máximo 50MB)
        organismo_emisor:
          type: string
          maxLength: 255
        metadata:
          type: object
          additionalProperties: true
      required:
        - tipo
        - archivo

    CambiarEstadoVitalRequest:
      type: object
      properties:
        nuevo_estado:
          type: string
          enum: [NN, Activo, En_Rescate, En_Rehabilitacion, Adoptado, Retirado, Fallecido]
        razon:
          type: string
          minLength: 10
          maxLength: 1000
          description: Justificación del cambio de estado
        documento_soporte_id:
          type: string
          format: uuid
          description: UUID de documento que soporta el cambio (ej: certificado veterinario)
        metadata:
          type: object
          additionalProperties: true
      required:
        - nuevo_estado
        - razon

    PasaporteVidaResponse:
      type: object
      properties:
        vc_id:
          type: string
          description: ID del Verifiable Credential
        vc_jwt:
          type: string
          description: VC en formato JWT
        vc_json:
          type: object
          description: VC en formato JSON-LD
        firma_pqc:
          $ref: '#/components/schemas/FirmaHibrida'
        fecha_emision:
          type: string
          format: date-time
        fecha_expiracion:
          type: string
          format: date-time
      required:
        - vc_id
        - vc_jwt
        - firma_pqc
        - fecha_emision

    PerfilPublicoResponse:
      type: object
      description: Perfil público sanitizado (sin PII)
      properties:
        did:
          type: string
        nombre:
          type: string
        raza:
          type: string
        sexo:
          type: string
        edad_anos:
          type: integer
        capa:
          type: string
        estado_vital:
          type: string
        foto_perfil:
          type: string
          format: uri
          description: URL de foto sanitizada (sin EXIF)
        region_general:
          type: string
          description: Región general (no ubicación exacta)
        historia_resumen:
          type: string
          description: Resumen de historia (sanitizado)
      required:
        - did
        - nombre
        - estado_vital

    EquinoListResponse:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/EquinoResponse'
        pagination:
          $ref: '#/components/schemas/CursorPagination'
      required:
        - data
        - pagination

    EquinoSearchResponse:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/EquinoResponse'
        pagination:
          $ref: '#/components/schemas/CursorPagination'
        query:
          type: string
        total_results:
          type: integer
      required:
        - data
        - pagination
        - query

    CursorPagination:
      type: object
      properties:
        next_cursor:
          type: string
          description: Cursor para siguiente página (null si no hay más)
        previous_cursor:
          type: string
          description: Cursor para página anterior (null si es primera)
        page_size:
          type: integer
        has_next:
          type: boolean
        has_previous:
          type: boolean
      required:
        - next_cursor
        - page_size
        - has_next
        - has_previous

    ErrorResponse:
      type: object
      properties:
        error:
          type: object
          properties:
            code:
              type: string
              description: Código de error máquina-readable
            message:
              type: string
              description: Mensaje de error humano-readable
            details:
              type: array
              items:
                type: object
                properties:
                  field:
                    type: string
                  message:
                    type: string
                  value:
                    type: string
            request_id:
              type: string
              description: ID de request para debugging
            timestamp:
              type: string
              format: date-time
            documentation:
              type: string
              format: uri
              description: URL a documentación del error
          required:
            - code
            - message
            - request_id
            - timestamp
      required:
        - error

  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error:
              code: VALIDATION_ERROR
              message: Datos de entrada inválidos
              details:
                - field: nombre
                  message: Nombre debe tener entre 1 y 100 caracteres
                  value: ""
              request_id: req-abc123
              timestamp: "2026-12-10T14:30:00Z"
              documentation: https://docs.hayate.io/errors/VALIDATION_ERROR
    
    Unauthorized:
      description: Unauthorized
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error:
              code: AUTHENTICATION_REQUIRED
              message: Autenticación requerida
              request_id: req-abc123
              timestamp: "2026-12-10T14:30:00Z"
    
    Forbidden:
      description: Forbidden
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error:
              code: INSUFFICIENT_PERMISSIONS
              message: No tienes permisos para realizar esta acción
              request_id: req-abc123
              timestamp: "2026-12-10T14:30:00Z"
    
    NotFound:
      description: Not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error:
              code: RESOURCE_NOT_FOUND
              message: Equino no encontrado
              request_id: req-abc123
              timestamp: "2026-12-10T14:30:00Z"
    
    Conflict:
      description: Conflict
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error:
              code: DUPLICATE_RESOURCE
              message: Ya existe un equino con este microchip
              request_id: req-abc123
              timestamp: "2026-12-10T14:30:00Z"
    
    UnprocessableEntity:
      description: Unprocessable entity
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error:
              code: BUSINESS_RULE_VIOLATION
              message: Transición de estado no permitida: Activo → NN
              request_id: req-abc123
              timestamp: "2026-12-10T14:30:00Z"
    
    TooManyRequests:
      description: Too many requests
      headers:
        X-RateLimit-Limit:
          schema:
            type: integer
          example: 1000
        X-RateLimit-Remaining:
          schema:
            type: integer
          example: 0
        X-RateLimit-Reset:
          schema:
            type: integer
          example: 1638316800
        Retry-After:
          schema:
            type: integer
          example: 60
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error:
              code: RATE_LIMIT_EXCEEDED
              message: Límite de requests excedido. Intenta de nuevo en 60 segundos.
              request_id: req-abc123
              timestamp: "2026-12-10T14:30:00Z"

  examples:
    CrearEquinoIdentificado:
      summary: Crear equino identificado
      value:
        nombre: Relámpago
        raza: Criollo
        sexo: Macho
        fecha_nacimiento: "2020-05-15"
        capa: Tordillo
        microchip: "032123456789012"
        ueln: ARG001234567890
        tenant_id: 550e8400-e29b-41d4-a716-446655440000
    
    CrearEquinoNN:
      summary: Crear equino no identificado (NN)
      value:
        nombre: NN-2026-001
        sexo: Macho
        tenant_id: 550e8400-e29b-41d4-a716-446655440000
```

---

## 4. Endpoints por Recurso

### 4.1. Resumen de Endpoints

| Recurso | Método | Endpoint | Descripción | Auth | Rate Limit |
|---------|--------|----------|-------------|------|------------|
| **Equinos** | GET | `/v1/equinos` | Listar equinos | ✅ | 1000/min |
| **Equinos** | POST | `/v1/equinos` | Crear equino | ✅ | 100/min |
| **Equinos** | GET | `/v1/equinos/{id}` | Consultar equino | ✅ | 1000/min |
| **Equinos** | PATCH | `/v1/equinos/{id}` | Actualizar equino | ✅ | 100/min |
| **Equinos** | DELETE | `/v1/equinos/{id}` | Eliminar equino (soft) | ✅ | 50/min |
| **Identificadores** | GET | `/v1/equinos/{id}/identificadores` | Listar identificadores | ✅ | 1000/min |
| **Identificadores** | POST | `/v1/equinos/{id}/identificadores` | Agregar identificador | ✅ | 100/min |
| **Identificadores** | DELETE | `/v1/equinos/{id}/identificadores/{id}` | Desvincular identificador | ✅ | 50/min |
| **Propietarios** | GET | `/v1/equinos/{id}/propietarios` | Listar propietarios | ✅ | 1000/min |
| **Propietarios** | POST | `/v1/equinos/{id}/propietarios` | Transferir propiedad | ✅ | 50/min |
| **Genealogía** | GET | `/v1/equinos/{id}/genealogia` | Consultar genealogía | ✅ | 1000/min |
| **Genealogía** | PUT | `/v1/equinos/{id}/genealogia` | Actualizar genealogía | ✅ | 100/min |
| **Documentos** | GET | `/v1/equinos/{id}/documentos` | Listar documentos | ✅ | 1000/min |
| **Documentos** | POST | `/v1/equinos/{id}/documentos` | Subir documento | ✅ | 50/min |
| **Estado Vital** | PATCH | `/v1/equinos/{id}/estado-vital` | Cambiar estado vital | ✅ | 50/min |
| **Pasaporte Vida** | POST | `/v1/equinos/{id}/pasaporte-vida` | Generar Pasaporte de Vida | ✅ | 10/min |
| **Búsqueda** | GET | `/v1/equinos/search` | Búsqueda avanzada | ✅ | 500/min |
| **Búsqueda** | GET | `/v1/equinos/microchip/{microchip}` | Buscar por microchip | ✅ | 1000/min |
| **Búsqueda** | GET | `/v1/equinos/did/{did}` | Buscar por DID | ✅ | 1000/min |
| **Búsqueda** | GET | `/v1/equinos/ueln/{ueln}` | Buscar por UELN | ✅ | 1000/min |
| **Publicación** | GET | `/v1/equinos/{id}/perfil-publico` | Perfil público sanitizado | ❌ | 1000/min |

### 4.2. Diagrama de Recursos

```plantuml
@startuml API_Resources
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Recursos de API UMA — HAYATE (疾風)

package "🐎 Equinos (Aggregate Root)" {
    rectangle "POST /v1/equinos" as Create
    rectangle "GET /v1/equinos" as List
    rectangle "GET /v1/equinos/{id}" as Get
    rectangle "PATCH /v1/equinos/{id}" as Update
    rectangle "DELETE /v1/equinos/{id}" as Delete
}

package "🔗 Identificadores" {
    rectangle "GET /v1/equinos/{id}/identificadores" as ListId
    rectangle "POST /v1/equinos/{id}/identificadores" as AddId
    rectangle "DELETE /v1/equinos/{id}/identificadores/{id}" as RemoveId
}

package "👤 Propietarios" {
    rectangle "GET /v1/equinos/{id}/propietarios" as ListProp
    rectangle "POST /v1/equinos/{id}/propietarios" as TransferProp
}

package "🧬 Genealogía" {
    rectangle "GET /v1/equinos/{id}/genealogia" as GetGen
    rectangle "PUT /v1/equinos/{id}/genealogia" as UpdateGen
}

package "📄 Documentos" {
    rectangle "GET /v1/equinos/{id}/documentos" as ListDoc
    rectangle "POST /v1/equinos/{id}/documentos" as UploadDoc
}

package "🔄 Estado Vital" {
    rectangle "PATCH /v1/equinos/{id}/estado-vital" as ChangeState
}

package "📜 Pasaporte de Vida" {
    rectangle "POST /v1/equinos/{id}/pasaporte-vida" as GenerateVC
}

package "🔍 Búsqueda" {
    rectangle "GET /v1/equinos/search" as Search
    rectangle "GET /v1/equinos/microchip/{microchip}" as ByMicrochip
    rectangle "GET /v1/equinos/did/{did}" as ByDID
    rectangle "GET /v1/equinos/ueln/{ueln}" as ByUELN
}

package "🌐 Publicación" {
    rectangle "GET /v1/equinos/{id}/perfil-publico" as PublicProfile
}

@enduml
```

---

## 5. Autenticación y Autorización

### 5.1. Métodos de Autenticación

| Método | Uso | Seguridad | Ejemplo |
|--------|-----|-----------|---------|
| **OAuth 2.0 + OIDC** | Usuarios humanos (web/mobile) | Alta | Authorization Code Flow + PKCE |
| **JWT Bearer Tokens** | Service-to-service | Alta | RS256 + ML-DSA (hybrid PQC) |
| **API Keys** | Third-party integrations | Media | Header `X-API-Key` |
| **Mutual TLS** | Internal services | Muy Alta | mTLS con certificados X.509 |

### 5.2. OAuth 2.0 Flow

```plantuml
@startuml OAuth2_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title OAuth 2.0 Authorization Code Flow + PKCE — HAYATE (疾風)

actor "Usuario" as User
participant "Frontend App" as App
participant "SHUGO IAM" as IAM
participant "UMA API" as API

User -> App : "1. Iniciar sesión"
App -> App : "2. Generar code_verifier + code_challenge (PKCE)"
App -> IAM : "3. GET /oauth2/authorize\n(client_id, redirect_uri, code_challenge, state)"
IAM -> User : "4. Login page (username/password + MFA)"
User -> IAM : "5. Credenciales + MFA"
IAM -> IAM : "6. Validar credenciales + MFA"
IAM -> App : "7. Redirect to redirect_uri\nwith authorization_code + state"
App -> App : "8. Validar state"
App -> IAM : "9. POST /oauth2/token\n(code, code_verifier, client_id)"
IAM -> IAM : "10. Validar code + code_verifier"
IAM --> App : "11. Token response\n(access_token, id_token, refresh_token)"
App -> App : "12. Store tokens securely\n(Secure Enclave/Keychain)"
App -> API : "13. API request\n(Authorization: Bearer {access_token})"
API -> IAM : "14. Token introspection\n(OIDC userinfo endpoint)"
IAM --> API : "15. Token valid + user claims"
API -> API : "16. Evaluate authorization\n(RBAC + ABAC + ReBAC)"
API --> App : "17. API response"
App --> User : "18. Display data"

note right of IAM
  **Token lifetime:**
  - Access token: 15 min
  - Refresh token: 7 days
  - Id token: 1 hour
end note

@enduml
```

### 5.3. Autorización RBAC + ABAC + ReBAC

**Matriz de Permisos:**

| Rol | Leer Equinos | Crear Equinos | Actualizar Equinos | Eliminar Equinos | Transferir Propiedad | Cambiar Estado |
|-----|--------------|---------------|-------------------|------------------|---------------------|----------------|
| **Administrador** | ✅ | ✅ | ✅ | ✅ (soft) | ✅ | ✅ |
| **Veterinario** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ (con certificado) |
| **Rescatista** | ✅ | ✅ | ✅ (limitado) | ❌ | ❌ | ✅ (rescate) |
| **Propietario** | ✅ (propios) | ❌ | ✅ (propios) | ❌ | ✅ (propios) | ❌ |
| **Adoptante** | ✅ (público) | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Público** | ✅ (sanitizado) | ❌ | ❌ | ❌ | ❌ | ❌ |

**Ejemplo de Policy (OPA/Rego):**

```rego
package hayate.uma.authz

default allow = false

# Administradores pueden hacer todo
allow {
    input.user.roles[_] == "administrador"
}

# Veterinarios pueden actualizar equinos
allow {
    input.user.roles[_] == "veterinario"
    input.action == "update"
    input.resource.type == "equino"
}

# Propietarios solo pueden modificar sus propios equinos
allow {
    input.user.roles[_] == "propietario"
    input.action == "update"
    input.resource.type == "equino"
    input.resource.equino_id == input.user.equino_ids[_]
}

# Público solo puede ver perfiles sanitizados
allow {
    input.user.roles[_] == "publico"
    input.action == "read"
    input.resource.type == "perfil_publico"
}
```

---

## 6. Versionado y Deprecation

### 6.1. Estrategia de Versionado

**URL Versioning (Recomendado):**

```
/v1/equinos          # Versión actual
/v2/equinos          # Versión futura (breaking changes)
```

**Header Versioning (Alternativo):**

```
Accept: application/vnd.hayate.v1+json
```

### 6.2. Semantic Versioning para APIs

| Cambio | Versión | Ejemplo |
|--------|---------|---------|
| **Breaking change** | Major (v1 → v2) | Eliminar campo, cambiar tipo, renombrar recurso |
| **Non-breaking addition** | Minor (v1.0 → v1.1) | Agregar campo opcional, nuevo endpoint |
| **Bug fix** | Patch (v1.0.0 → v1.0.1) | Corregir comportamiento incorrecto |

### 6.3. Deprecation Policy

**Timeline:**

| Fase | Duración | Acción |
|------|----------|--------|
| **Announcement** | Month 0 | Documentar deprecación en changelog |
| **Warning** | Month 3 | Agregar header `Deprecation: true` |
| **Sunset Warning** | Month 6 | Agregar header `Sunset: <date>` |
| **Removal** | Month 12 | API version removida |

**Headers de Deprecación:**

```http
HTTP/1.1 200 OK
Deprecation: true
Sunset: Sat, 01 Jan 2028 00:00:00 GMT
Link: </v2/equinos>; rel="successor-version"
```

---

## 7. Request/Response Examples

### 7.1. Crear Equino Identificado

**Request:**

```http
POST /v1/equinos HTTP/1.1
Host: api.hayate.io
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
X-Hayate-Tenant-Id: tenant-123-uuid
Content-Type: application/json
Idempotency-Key: unique-key-123

{
  "nombre": "Relámpago",
  "raza": "Criollo",
  "sexo": "Macho",
  "fecha_nacimiento": "2020-05-15",
  "capa": "Tordillo",
  "microchip": "032123456789012",
  "ueln": "ARG001234567890",
  "tenant_id": "tenant-123-uuid"
}
```

**Response:**

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /v1/equinos/550e8400-e29b-41d4-a716-446655440000
X-Request-Id: req-abc123
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99

{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "did": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
  "nombre": "Relámpago",
  "raza": "Criollo",
  "sexo": "Macho",
  "fecha_nacimiento": "2020-05-15",
  "capa": "Tordillo",
  "estado_vital": "Activo",
  "tenant_id": "tenant-123-uuid",
  "version": 1,
  "created_at": "2026-12-10T14:30:00Z",
  "updated_at": "2026-12-10T14:30:00Z",
  "identificadores": [
    {
      "id": "id-uuid-123",
      "tipo": "DID",
      "valor": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
      "verificado": true,
      "fecha_vinculacion": "2026-12-10T14:30:00Z",
      "organismo_certificador": "HAYATE System",
      "activo": true
    },
    {
      "id": "id-uuid-124",
      "tipo": "Microchip",
      "valor": "032123456789012",
      "verificado": true,
      "fecha_vinculacion": "2026-12-10T14:30:00Z",
      "organismo_certificador": "SENASA Argentina",
      "fecha_verificacion": "2026-12-11T10:00:00Z",
      "activo": true,
      "metadata": {
        "lector": "Allflex RS320",
        "ubicacion_implantacion": "Cuello izquierdo"
      }
    },
    {
      "id": "id-uuid-125",
      "tipo": "UELN",
      "valor": "ARG001234567890",
      "verificado": true,
      "fecha_vinculacion": "2026-12-10T14:30:00Z",
      "organismo_certificador": "Federación Gaucha Argentina",
      "fecha_verificacion": "2026-12-12T09:00:00Z",
      "activo": true
    }
  ],
  "propietario_activo": {
    "id": "prop-uuid-123",
    "actor_did": "did:hayate:user-123",
    "tipo": "Santuario",
    "fecha_adquisicion": "2026-12-10T14:30:00Z",
    "activo": true,
    "metadata": {
      "santuario_nombre": "Refugio Los Aromos",
      "santuario_registro": "SENASA-12345"
    }
  },
  "genealogia": null
}
```

### 7.2. Cambiar Estado Vital

**Request:**

```http
PATCH /v1/equinos/550e8400-e29b-41d4-a716-446655440000/estado-vital HTTP/1.1
Host: api.hayate.io
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "nuevo_estado": "En_Rescate",
  "razon": "Reporte de maltrato validado por HOUSHI. Equino encontrado en condiciones de desnutrición severa.",
  "documento_soporte_id": "doc-uuid-456",
  "metadata": {
    "reporte_id": "rep-789",
    "equipo_rescate": "rescate-team-alpha"
  }
}
```

**Response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json
X-Request-Id: req-def456

{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "did": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
  "nombre": "Relámpago",
  "estado_vital": "En_Rescate",
  "version": 6,
  "updated_at": "2026-12-15T10:00:00Z",
  ...
}
```

---

## 8. Error Handling

### 8.1. Estructura de Error

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Datos de entrada inválidos",
    "details": [
      {
        "field": "microchip",
        "message": "El microchip debe tener 15 dígitos numéricos",
        "value": "123"
      }
    ],
    "request_id": "req-abc123",
    "timestamp": "2026-12-10T14:30:00Z",
    "documentation": "https://docs.hayate.io/errors/VALIDATION_ERROR"
  }
}
```

### 8.2. Códigos de Error

| Código | HTTP Status | Descripción |
|--------|-------------|-------------|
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
| `STATE_TRANSITION_INVALID` | 409 | Transición de estado no permitida |
| `IDENTIFIER_ALREADY_EXISTS` | 409 | Identificador ya registrado |
| `DOCUMENT_INTEGRITY_FAILED` | 400 | Integridad de documento comprometida |

---

## 9. Pagination, Filtering y Sorting

### 9.1. Cursor-Based Pagination

**Request:**

```http
GET /v1/equinos?page_size=20&cursor=eyJpZCI6IjU1MGU4NDAwIn0=
```

**Response:**

```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJpZCI6IjU1MGU4NDAxIn0=",
    "previous_cursor": null,
    "page_size": 20,
    "has_next": true,
    "has_previous": false
  }
}
```

### 9.2. Filtering

**Query Parameters:**

| Parámetro | Tipo | Descripción | Ejemplo |
|-----------|------|-------------|---------|
| `estado_vital` | enum | Filtrar por estado vital | `?estado_vital=Activo` |
| `raza` | string | Filtrar por raza | `?raza=Criollo` |
| `sexo` | enum | Filtrar por sexo | `?sexo=Macho` |
| `search` | string | Búsqueda full-text | `?search=Relámpago` |

### 9.3. Sorting

**Query Parameters:**

| Parámetro | Tipo | Descripción | Valores |
|-----------|------|-------------|---------|
| `sort` | string | Campo de ordenamiento | `nombre`, `fecha_nacimiento`, `created_at`, `updated_at` |
| `order` | enum | Dirección | `asc`, `desc` (default) |

### 9.4. Field Selection

**Query Parameter:**

```http
GET /v1/equinos/550e8400?fields=id,did,nombre,estado_vital
```

**Response (partial):**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "did": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
  "nombre": "Relámpago",
  "estado_vital": "Activo"
}
```

---

## 10. Rate Limiting y Throttling

### 10.1. Límites por Tipo de Operación

| Tipo de Operación | Límite | Ventana | Headers |
|-------------------|--------|---------|---------|
| **Read operations** | 1000 requests | per minute | `X-RateLimit-Limit: 1000` |
| **Write operations** | 100 requests | per minute | `X-RateLimit-Limit: 100` |
| **Authentication** | 10 requests | per minute | `X-RateLimit-Limit: 10` |
| **File uploads** | 50 requests | per hour | `X-RateLimit-Limit: 50` |
| **Pasaporte de Vida** | 10 requests | per minute | `X-RateLimit-Limit: 10` |

### 10.2. Headers de Rate Limiting

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1638316800
Retry-After: 60
```

### 10.3. Throttling por Tenant

```yaml
# rate-limit-config.yaml
tenants:
  default:
    read: 1000/min
    write: 100/min
    auth: 10/min
  
  premium:
    read: 5000/min
    write: 500/min
    auth: 50/min
  
  enterprise:
    read: 10000/min
    write: 1000/min
    auth: 100/min
```

---

## 11. Performance Targets

### 11.1. SLAs por Endpoint

| Endpoint | p50 | p95 | p99 | Error Rate |
|----------|-----|-----|-----|------------|
| **GET /v1/equinos/{id}** | < 50ms | < 100ms | < 200ms | < 0.1% |
| **POST /v1/equinos** | < 100ms | < 200ms | < 500ms | < 0.1% |
| **GET /v1/equinos** | < 80ms | < 150ms | < 300ms | < 0.1% |
| **PATCH /v1/equinos/{id}/estado-vital** | < 150ms | < 300ms | < 600ms | < 0.1% |
| **POST /v1/equinos/{id}/pasaporte-vida** | < 500ms | < 1000ms | < 2000ms | < 0.1% |

### 11.2. Caching Strategy

| Recurso | TTL | Cache Level | Invalidation |
|---------|-----|-------------|--------------|
| **Equino by ID** | 5 min | L1 (Redis) + L2 (CDN) | On update |
| **Equino by DID** | 5 min | L1 (Redis) | On update |
| **Equino by Microchip** | 10 min | L1 (Redis) | On update |
| **Perfil público** | 1 hora | L2 (CDN) | On update |
| **Genealogía** | 30 min | L1 (Redis) | On update |

---

## 12. Security Considerations

### 12.1. Input Validation

**Reglas:**

1. **Sanitización**: Todos los inputs se sanitizan contra XSS e injection
2. **Validación de tipo**: Tipos estrictos (no `any`)
3. **Validación de formato**: Regex para emails, DIDs, microchips, etc.
4. **Validación de rango**: Límites en strings, numbers, arrays
5. **Validación de negocio**: Reglas de dominio (BR-UMA-XXX)

### 12.2. SQL Injection Prevention

```typescript
// ✅ CORRECTO: Parameterized queries
const equino = await db.query(
  'SELECT * FROM equinos WHERE did = $1 AND tenant_id = $2',
  [did, tenantId]
);

// ❌ INCORRECTO: String concatenation
const equino = await db.query(
  `SELECT * FROM equinos WHERE did = '${did}' AND tenant_id = '${tenantId}'`
);
```

### 12.3. XSS Prevention

```typescript
// ✅ CORRECTO: React escapes by default
function EquinoName({ name }: { name: string }) {
  return <h1>{name}</h1>; // Auto-escaped
}

// ❌ INCORRECTO: dangerouslySetInnerHTML
function EquinoName({ name }: { name: string }) {
  return <h1 dangerouslySetInnerHTML={{ __html: name }} />; // XSS vulnerability
}
```

### 12.4. PQC Signatures en Responses

**Endpoints críticos incluyen firma PQC:**

```http
HTTP/1.1 200 OK
Content-Type: application/json
X-Hayate-Signature: Ed25519_signature_base64...
X-Hayate-PQC-Signature: ML-DSA-65_signature_base64...
X-Hayate-Timestamp: 2026-12-10T14:30:00Z
```

---

## 13. Integration with Other Motors

### 13.1. Event Publishing

**Eventos emitidos por APIs de UMA:**

| Evento | Endpoint Disparador | Consumidores |
|--------|---------------------|--------------|
| **EquinoRegistrado** | POST /v1/equinos | KIZUSHI, NOTIFY, OMOTE |
| **EstadoVitalCambiado** | PATCH /v1/equinos/{id}/estado-vital | KIZUSHI, VITA, MATCH, MEMORIA |
| **IdentificadorVinculado** | POST /v1/equinos/{id}/identificadores | KIZUSHI, TSUNAGU |
| **PropietarioTransferido** | POST /v1/equinos/{id}/propietarios | KIZUSHI, NOTIFY, MATCH |
| **PasaporteVidaEmitido** | POST /v1/equinos/{id}/pasaporte-vida | KIZUSHI, OMOTE, TSUNAGU |

### 13.2. Webhook Integration

**Configuración de webhooks:**

```typescript
interface WebhookConfig {
  url: string;
  events: string[];
  secret: string; // Para firma HMAC
  active: boolean;
}

// Ejemplo de webhook payload
{
  "event": "EquinoRegistrado",
  "timestamp": "2026-12-10T14:30:00Z",
  "data": {
    "equino_id": "550e8400-e29b-41d4-a716-446655440000",
    "did": "did:hayate:550e8400-e29b-41d4-a716-446655440000",
    "nombre": "Relámpago"
  },
  "signature": "hmac_sha256_signature..."
}
```

---

## 14. SDKs y Client Libraries

### 14.1. SDKs Disponibles

| Lenguaje | Package | Version | Install |
|----------|---------|---------|---------|
| **TypeScript** | `@hayate/uma-sdk` | 1.0.0 | `npm install @hayate/uma-sdk` |
| **Python** | `hayate-uma` | 1.0.0 | `pip install hayate-uma` |
| **Go** | `github.com/hayate/uma-go` | 1.0.0 | `go get github.com/hayate/uma-go` |
| **Java** | `io.hayate:uma-java` | 1.0.0 | Maven/Gradle |
| **Swift** | `HayateUMA` | 1.0.0 | Swift Package Manager |
| **Kotlin** | `io.hayate:uma-kotlin` | 1.0.0 | Maven/Gradle |

### 14.2. Example: TypeScript SDK

```typescript
import { HayateUMAClient } from '@hayate/uma-sdk';

const client = new HayateUMAClient({
  baseUrl: 'https://api.hayate.io/v1',
  accessToken: 'eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...',
  tenantId: 'tenant-123-uuid'
});

// Crear equino
const equino = await client.equinos.create({
  nombre: 'Relámpago',
  raza: 'Criollo',
  sexo: 'Macho',
  fecha_nacimiento: '2020-05-15',
  microchip: '032123456789012',
  ueln: 'ARG001234567890'
});

console.log(equino.did); // "did:hayate:550e8400-e29b-41d4-a716-446655440000"

// Cambiar estado vital
await client.equinos.changeState(equino.id, {
  nuevo_estado: 'En_Rescate',
  razon: 'Reporte de maltrato validado'
});

// Generar Pasaporte de Vida
const pasaporte = await client.equinos.generatePasaporteVida(equino.id);
console.log(pasaporte.vc_jwt);
```

---

## 15. ADRs de APIs

### 15.1. ADR-API-001: REST sobre GraphQL para Operaciones CRUD

- **Estado**: Aceptado
- **Contexto:** GraphQL es poderoso para queries complejas, pero REST es más simple para CRUD.
- **Decisión:** Usar REST para operaciones CRUD, GraphQL solo para queries complejas de reporting.
- **Consecuencias:**
  - ✅ Simplicidad para operaciones comunes
  - ✅ Cache HTTP nativo
  - ✅ Tooling maduro (OpenAPI, SDKs)
  - ⚠️ Over-fetching en algunos casos
  - ⚠️ Múltiples requests para datos relacionados
  - ⚠️ GraphQL puede ser mejor para frontend complejo

### 15.2. ADR-API-002: Cursor-Based Pagination sobre Offset-Based

- **Estado**: Aceptado
- **Contexto:** Offset-based pagination tiene performance issues con datasets grandes.
- **Decisión:** Usar cursor-based pagination para todas las APIs con > 10K registros.
- **Consecuencias:**
  - ✅ Consistent performance
  - ✅ No duplicate/missing items
  - ⚠️ No random access
  - ⚠️ More complex implementation
  - ⚠️ Cursors pueden expirar

### 15.3. ADR-API-003: PQC Signatures en Headers para Documentos Legales

- **Estado**: Aceptado
- **Contexto:** APIs que manejan documentos legales requieren firmas PQC.
- **Decisión:** Agregar headers `X-Hayate-Signature` (Ed25519) y `X-Hayate-PQC-Signature` (ML-DSA-65).
- **Consecuencias:**
  - ✅ Legal validity 20+ years
  - ✅ Quantum-resistant
  - ⚠️ Larger headers (~3KB)
  - ⚠️ Performance overhead
  - ⚠️ Requiere librerías PQC en clientes

### 15.4. ADR-API-004: Rate Limiting por Tenant y Endpoint

- **Estado**: Aceptado
- **Contexto:** Necesidad de proteger APIs de abuso y garantizar fairness.
- **Decisión:** Implementar rate limiting por tenant, user, y endpoint type.
- **Consecuencias:**
  - ✅ Fair resource usage
  - ✅ Protection against abuse
  - ⚠️ Complexity in implementation
  - ⚠️ Potential false positives
  - ⚠️ Requiere monitoring de quotas

### 15.5. ADR-API-005: Publication Firewall para Perfiles Públicos

- **Estado**: Aceptado
- **Contexto:** Perfiles públicos no deben revelar PII (ubicación exacta, propietario, etc.).
- **Decisión:** Implementar endpoint separado `/perfil-publico` con sanitización automática.
- **Consecuencias:**
  - ✅ Privacy protection
  - ✅ Compliance con GDPR
  - ✅ Separation of concerns
  - ⚠️ Duplicación de lógica de sanitización
  - ⚠️ Requiere mantenimiento de reglas de firewall
  - ⚠️ Posible over-sanitization

### 15.6. ADR-API-006: Idempotency Keys para Operaciones Críticas

- **Estado**: Aceptado
- **Contexto:** Operaciones financieras y legales deben ser idempotentes.
- **Decisión:** Requerir `Idempotency-Key` header para POST/PATCH en endpoints críticos.
- **Consecuencias:**
  - ✅ Safe retries
  - ✅ No duplicate charges
  - ⚠️ Client must generate keys
  - ⚠️ Storage overhead for key tracking
  - ⚠️ Requiere documentación clara

### 15.7. ADR-API-007: OpenAPI 3.0 como Contrato Formal

- **Estado**: Aceptado
- **Contexto:** Necesidad de documentación viva y code generation.
- **Decisión:** Usar OpenAPI 3.0 como contrato formal, generado desde código.
- **Consecuencias:**
  - ✅ Documentación automática
  - ✅ Contract testing
  - ✅ Client generation
  - ⚠️ Overhead inicial de diseño
  - ⚠️ Requiere disciplina de equipo
  - ⚠️ Tooling dependency

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | Modelo de dominio expuesto por APIs |
| `04_Identifier_Standards.md` | Validaciones de identificadores |
| `05_Data_Dictionary.md` | Schemas de datos |
| `03_Business_Rules_Catalog.md` | Reglas de negocio aplicadas |
| `13_Test_Strategy_and_Acceptance.md` | Testing de APIs |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `API_Design_Standards.md` (Categoría E) | Estándares de diseño de APIs |
| `09_Cryptographic_Standards.md` | Firmas PQC en headers |
| `11_Privacy_Framework.md` | Publication Firewall |
| `HAYATE_SHUGO_Integration_Contract.md` | Autenticación OAuth 2.0 |

### 16.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **OpenAPI 3.0** | OpenAPI Initiative | https://www.openapis.org/ | Especificación de APIs |
| **OAuth 2.0** | IETF | https://oauth.net/2/ | Autenticación |
| **OIDC** | OpenID Foundation | https://openid.net/connect/ | Autenticación |
| **JWT** | IETF | https://jwt.io/ | Tokens |
| **RFC 6585** | IETF | https://tools.ietf.org/html/rfc6585 | HTTP status codes |
| **RFC 7807** | IETF | https://tools.ietf.org/html/rfc7807 | Problem details |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **W3C Verifiable Credentials** | W3C | https://www.w3.org/TR/vc-data-model-2.0/ | Pasaporte de Vida |

### 16.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **API Design** | Stoplight, Apimatic | OpenAPI design |
| **API Gateway** | Kong, AWS API Gateway | Routing, auth, rate limiting |
| **Testing** | Postman, Pact, k6 | Contract, load testing |
| **Documentation** | Swagger UI, Redoc | API documentation |
| **Monitoring** | Datadog, New Relic | API performance |
| **Security** | OWASP ZAP, 42Crunch | API security testing |
| **SDK Generation** | OpenAPI Generator, Swagger Codegen | Client libraries |

---

## 17. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del API Contract con OpenAPI 3.0 completo, 21 endpoints, autenticación OAuth 2.0, autorización RBAC/ABAC/ReBAC, versionado, error handling, pagination, rate limiting, performance targets, security considerations, integration con otros motores, SDKs y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** OpenAPI Specification completa (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/openapi.yaml`)
- **Anexo B:** Postman Collection (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/postman-collection.json`)
- **Anexo C:** SDK TypeScript (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/typescript-sdk/`)
- **Anexo D:** SDK Python (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/python-sdk/`)
- **Anexo E:** Contract Tests (Pact) (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/contract-tests/`)
- **Anexo F:** Load Testing Scripts (k6) (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests/`)
- **Anexo G:** API Changelog (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/api-changelog.md`)
- **Anexo H:** Migration Guides (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migration-guides/`)
- **Anexo I:** OpenAPI 3.0 Specification (`https://spec.openapis.org/oas/v3.0.3`)
- **Anexo J:** OAuth 2.0 Specification (`https://oauth.net/2/`)
- **Anexo K:** OIDC Specification (`https://openid.net/connect/`)
- **Anexo L:** JWT Specification (`https://jwt.io/`)
- **Anexo M:** RFC 7807 Problem Details (`https://tools.ietf.org/html/rfc7807`)

---

<div align="center">
<i>馬 — "Caballo" — APIs consistentes, seguras y de alta performance para identidad equina</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔌 Este documento contiene el contrato de APIs OpenAPI 3.0 del motor UMA. Acceso obligatorio para desarrolladores frontend, backend e integradores.</i>
</div>