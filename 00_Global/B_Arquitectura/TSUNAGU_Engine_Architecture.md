# TSUNAGU Engine Architecture — Motor de Integraciones Avanzadas e IoT

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** TSUNAGU (繋ぐ) — Conectar  
> **EPIC:** 14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, ingenieros de integración, CISO, auditores de compliance y de IoT  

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

### 1.1. ¿Qué es el Motor TSUNAGU?

**TSUNAGU (繋ぐ)** es el motor de **Integraciones Avanzadas e IoT** de HAYATE. Es el **sistema nervioso periférico** que conecta HAYATE con el mundo exterior: organismos oficiales (SENASA, FEI, Stud Books), pasarelas de pago, dispositivos IoT (wearables, GPS, sensores ambientales), APIs de mensajería (WhatsApp, SMS, Push), firma electrónica (DocuSign, Adobe Sign), verificación de identidad (Veriff, Jumio), geolocalización (Google Maps, OSM), meteorología, redes sociales y webhooks. TSUNAGU incorpora tecnologías de vanguardia como **API Gateway unificado con GraphQL Federation**, **IoT con MQTT + Edge Computing**, **Webhooks con firma criptográfica PQC**, **OAuth 2.0 + OIDC para integraciones seguras**, **FHIR para interoperabilidad sanitaria**, **gRPC para comunicaciones internas de alta performance**, **Circuit Breakers y Retry Patterns para resiliencia**, **Observabilidad distribuida con OpenTelemetry**, **PQC para firmas de webhooks críticos** y **Smart Contracts para integraciones blockchain**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **API Gateway Unificado** | Punto único de entrada con rate limiting, auth, versionado, GraphQL Federation | 🔴 Crítica | Kong, GraphQL, OAuth 2.0 |
| **Conectores Oficiales (SENASA, FEI, Stud Books)** | Integración con organismos regulatorios y federaciones | 🔴 Crítica | REST APIs, FHIR, OAuth 2.0 |
| **Pasarelas de Pago (MercadoPago, Stripe, PayPal)** | Procesamiento de donaciones y pagos recurrentes | 🔴 Crítica | PCI-DSS, Webhooks, Idempotency |
| **Wearables e IoT (Monitores cardíacos, GPS, sensores)** | Ingesta de datos de dispositivos en tiempo real | 🔴 Crítica | MQTT, Edge Computing, Time Series DB |
| **APIs de Mensajería (WhatsApp, SMS, Push)** | Notificaciones multi-canal a usuarios | 🔴 Crítica | Twilio, Firebase, WhatsApp Business API |
| **APIs de Firma Electrónica (DocuSign, Adobe Sign)** | Firma digital de contratos y documentos | 🔴 Crítica | OAuth 2.0, Webhooks, PQC |
| **APIs de Verificación de Identidad (Veriff, Jumio)** | KYC/KYB para adoptantes y donantes | 🔴 Crítica | REST APIs, ML Fraud Detection |
| **APIs de Geolocalización (Google Maps, OSM)** | Mapas, rutas, geocoding para traslados | 🟡 Alta | REST APIs, Caching |
| **APIs Meteorológicas** | Alertas climáticas para operaciones en campo | 🟡 Alta | REST APIs, Webhooks |
| **APIs de Redes Sociales** | Publicación automática, tracking de menciones | 🟡 Alta | OAuth 2.0, Graph API |
| **Webhooks Internos y Externos** | Notificaciones de eventos a sistemas terceros | 🔴 Crítica | Firma PQC, Retry, Dead Letter Queue |
| **Gestión de API Gateway** | Rate limiting, auth, versionado, monetización | 🔴 Crítica | Kong, Apigee, AWS API Gateway |
| **Observabilidad de Integraciones** | Monitoreo de salud, latencia, errores de conectores | 🔴 Crítica | OpenTelemetry, Prometheus, Grafana |
| **Resiliencia de Integraciones** | Circuit breakers, retry patterns, fallbacks | 🔴 Crítica | Resilience4j, Polly |
| **FHIR para Interoperabilidad Sanitaria** | Integración con historiales clínicos veterinarios | 🔴 Crítica | HL7 FHIR, SNOMED-CT |
| **Smart Contracts para Integraciones Blockchain** | Contratos inteligentes para pagos y verificaciones | 🟢 Fase 3 | Ethereum, Polygon, Solidity |

### 1.3. Principios de Diseño

1. **Resiliencia Primero**: Las integraciones fallan; el sistema debe degradarse gracefulmente sin afectar operaciones críticas.
2. **Seguridad por Diseño**: Todas las integraciones usan OAuth 2.0/OIDC, cifrado en tránsito (TLS 1.3) y firmas PQC para webhooks críticos.
3. **Observabilidad Nativa**: Toda integración emite traces, métricas y logs para monitoreo en tiempo real.
4. **Escalabilidad Horizontal**: IoT y webhooks deben escalar automáticamente ante picos de tráfico.
5. **Estandarización**: APIs RESTful con OpenAPI 3.0, FHIR para salud, GraphQL para queries complejas.
6. **Edge Computing para IoT**: Procesamiento en el borde para reducir latencia y ancho de banda.
7. **Idempotencia**: Todas las operaciones críticas (pagos, firmas) deben ser idempotentes.
8. **Compliance Nativo**: PCI-DSS para pagos, GDPR para datos personales, FHIR para salud.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor TSUNAGU

**TSUNAGU es dueño de:**
- API Gateway unificado y gestión de rutas
- Conectores oficiales (SENASA, FEI, Stud Books, USDA, EFSA)
- Integración con pasarelas de pago (MercadoPago, Stripe, PayPal)
- Ingesta de datos IoT (wearables, GPS, sensores ambientales)
- APIs de mensajería (WhatsApp, SMS, Push notifications)
- APIs de firma electrónica (DocuSign, Adobe Sign)
- APIs de verificación de identidad (Veriff, Jumio)
- APIs de geolocalización (Google Maps, OpenStreetMap)
- APIs meteorológicas y de alertas climáticas
- APIs de redes sociales (Facebook, Instagram, Twitter)
- Webhooks internos (notificaciones entre motores HAYATE)
- Webhooks externos (notificaciones a sistemas terceros)
- Observabilidad y monitoreo de integraciones
- Resiliencia (circuit breakers, retry patterns, fallbacks)
- FHIR para interoperabilidad sanitaria
- Smart Contracts para integraciones blockchain (Fase 3)

**TSUNAGU NO es dueño de:**
- Lógica de negocio de los motores de dominio (cada motor es dueño de su dominio)
- Procesamiento de pagos (solo integra pasarelas, no procesa directamente)
- Almacenamiento de datos IoT (solo ingesta, TENPO/KIZUSHI almacenan)
- Gestión de consentimientos para comunicaciones (→ HITO)
- Generación de documentos para firma (→ MATCH, HOUSHI, MEMORIA)
- Verificación de identidad base (→ HITO, TSUNAGU solo integra APIs externas)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Pasarelas de pago vs. procesamiento de donaciones** | OMOTE (OMO-05) | **TSUNAGU integra** las APIs de MercadoPago/Stripe; **OMOTE gestiona** la experiencia de usuario, idempotencia y registro de donación. Contrato: `PagoConfirmado` → `DonacionRegistrada`. |
| **Webhooks vs. eventos de dominio** | KIZUSHI (KIZ-01) | **KIZUSHI genera** eventos de dominio sellados; **TSUNAGU los transforma** en webhooks para sistemas externos con firma PQC. |
| **IoT vs. monitoreo de instalaciones** | TENPO (TEN-02) | **TSUNAGU ingesta** datos de sensores IoT; **TENPO gestiona** alertas y mantenimiento de instalaciones. |
| **FHIR vs. historia clínica** | VITA (VIT-01) | **VITA es dueño** de la historia clínica; **TSUNAGU expone** endpoints FHIR para interoperabilidad con clínicas externas. |
| **APIs de mensajería vs. comunicaciones** | OMOTE (OMO-18) | **OMOTE gestiona** preferencias y consentimientos; **TSUNAGU ejecuta** el envío vía WhatsApp/SMS/Push. |
| **Firma electrónica vs. contratos** | MATCH (MAT-10), HOUSHI (HOU-06) | **MATCH/HOUSHI generan** contratos; **TSUNAGU integra** DocuSign/Adobe Sign para firma digital. |
| **Verificación de identidad vs. KYC** | HITO (HIT-09) | **HITO gestiona** el workflow de KYC; **TSUNAGU integra** APIs de Veriff/Jumio para verificación automática. |
| **Smart Contracts vs. adopciones** | MATCH (MAT-10), MEMORIA (MEM-05) | **MATCH/MEMORIA definen** cláusulas; **TSUNAGU despliega** Smart Contracts en blockchain. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml TSUNAGU_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor TSUNAGU — HAYATE (疾風) v2.0

package "Motor TSUNAGU (Límites del Motor)" {
    rectangle "API Gateway Unificado\n(Rate Limiting + Auth + Versioning)" as APIGateway
    rectangle "Conectores Oficiales\n(SENASA, FEI, Stud Books)" as Conectores
    rectangle "Pasarelas de Pago\n(MercadoPago, Stripe, PayPal)" as Pagos
    rectangle "IoT y Wearables\n(MQTT + Edge Computing)" as IoT
    rectangle "APIs de Mensajería\n(WhatsApp, SMS, Push)" as Mensajeria
    rectangle "Firma Electrónica\n(DocuSign, Adobe Sign)" as Firma
    rectangle "Verificación de Identidad\n(Veriff, Jumio)" as Verificacion
    rectangle "Geolocalización\n(Google Maps, OSM)" as Geo
    rectangle "APIs Meteorológicas\n(Alertas climáticas)" as Meteorologia
    rectangle "Redes Sociales\n(Facebook, Instagram, Twitter)" as Redes
    rectangle "Webhooks Internos/Externos\n(Firma PQC + Retry)" as Webhooks
    rectangle "FHIR Interoperabilidad\n(Historiales clínicos)" as FHIR
    rectangle "Smart Contracts\n(Blockchain Layer 2)" as Blockchain
    rectangle "Observabilidad\n(OpenTelemetry + Prometheus)" as Observabilidad
}

package "Motores Externos (Fuera de TSUNAGU)" {
    rectangle "OMOTE\n(Donaciones + Comunicaciones)" as OMOTE
    rectangle "KIZUSHI\n(Eventos de Dominio)" as KIZUSHI
    rectangle "TENPO\n(Instalaciones + IoT)" as TENPO
    rectangle "VITA\n(Historia Clínica)" as VITA
    rectangle "MATCH\n(Contratos de Adopción)" as MATCH
    rectangle "HOUSHI\n(Expedientes Legales)" as HOUSHI
    rectangle "HITO\n(KYC/KYB)" as HITO
    rectangle "MEMORIA\n(Seguros de Vida)" as MEMORIA
    rectangle "UMA\n(Identidad del Equino)" as UMA
    rectangle "AI Platform\n(Fraud Detection)" as AI
}

' Relaciones
OMOTE --> TSUNAGU : "Solicita procesamiento\nde pagos"
TSUNAGU --> OMOTE : "Confirma pagos\nvía webhooks"
KIZUSHI --> TSUNAGU : "Envía eventos de dominio\npara webhooks externos"
TSUNAGU --> KIZUSHI : "Registra eventos de\nintegraciones"
TENPO --> TSUNAGU : "Solicita ingesta de datos\nIoT de instalaciones"
TSUNAGU --> TENPO : "Envía métricas IoT\nprocesadas"
VITA --> TSUNAGU : "Expone endpoints FHIR\npara clínicas externas"
TSUNAGU --> VITA : "Recibe historiales clínicos\nexternos"
MATCH --> TSUNAGU : "Solicita firma electrónica\nde contratos"
TSUNAGU --> MATCH : "Confirma firma\ncompletada"
HOUSHI --> TSUNAGU : "Solicita firma electrónica\nde sentencias"
TSUNAGU --> HOUSHI : "Confirma firma\ncompletada"
HITO --> TSUNAGU : "Solicita verificación\nde identidad"
TSUNAGU --> HITO : "Confirma verificación\ncompletada"
MEMORIA --> TSUNAGU : "Solicita integración\ncon aseguradoras"
TSUNAGU --> MEMORIA : "Confirma reclamo\nde seguro"
UMA --> TSUNAGU : "Solicita geolocalización\npara traslados"
TSUNAGU --> UMA : "Proporciona rutas\noptimizadas"
AI --> TSUNAGU : "Analiza transacciones\npara fraud detection"
TSUNAGU --> AI : "Envía transacciones\nsospechosas"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml TSUNAGU_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor TSUNAGU (Integraciones e IoT) v2.0

entity "APIGateway" as Gateway {
    * id: UUID
    --
    nombre: string
    tipo: enum(REST, GraphQL, gRPC, WebSocket)
    version: string
    rate_limit: integer (requests/minute)
    auth_type: enum(OAuth2, APIKey, JWT, MutualTLS)
    estado: enum(Activo, Inactivo, Deprecated)
    endpoints: JSONB (array de rutas)
    fecha_creacion: datetime
    fecha_actualizacion: datetime
}

entity "ConectorOficial" as Conector {
    * id: UUID
    --
    organismo: enum(SENASA, FEI, StudBook, USDA, EFSA)
    tipo: enum(REST, SOAP, FHIR, GraphQL)
    base_url: string
    auth_method: string (OAuth2, APIKey)
    credentials_encrypted: string (AES-256-GCM)
    rate_limit_externo: integer
    timeout_ms: integer
    circuit_breaker_state: enum(Closed, Open, HalfOpen)
    ultimo_health_check: datetime
    estado: enum(Activo, Degradado, Inactivo)
}

entity "PasarelaPago" as Pasarela {
    * id: UUID
    --
    proveedor: enum(MercadoPago, Stripe, PayPal)
    api_key_encrypted: string (AES-256-GCM)
    webhook_secret: string
    modo: enum(Test, Production)
    monedas_soportadas: JSONB
    comisiones: JSONB
    estado: enum(Activo, Inactivo)
}

entity "DispositivoIoT" as IoT {
    * id: UUID
    --
    tipo: enum(Wearable, GPS, SensorAmbiental, Camara)
    modelo: string
    serial_number: string
    equino_id: UUID (opcional)
    instalacion_id: UUID (opcional)
    protocolo: enum(MQTT, HTTP, CoAP)
    topic_mqtt: string
    frecuencia_reporte_ms: integer
    ultimo_reporte: datetime
    estado: enum(Activo, Inactivo, Mantenimiento)
    firmware_version: string
}

entity "MensajeIoT" as MensajeIoT {
    * id: UUID
    --
    dispositivo_id: UUID
    timestamp: datetime (RFC 3339)
    payload: JSONB (datos del sensor)
    topic: string
    qos: integer (0, 1, 2)
    procesado: boolean
    procesado_en: datetime
}

entity "Webhook" as Webhook {
    * id: UUID
    --
    nombre: string
    url: string
    metodo: enum(POST, PUT)
    headers: JSONB
    secret_encrypted: string (AES-256-GCM)
    firma_pqc: boolean (Ed25519 + ML-DSA)
    retry_policy: JSONB (intentos, backoff)
    timeout_ms: integer
    estado: enum(Activo, Inactivo, Fallando)
    ultimo_disparo: datetime
    exitos_consecutivos: integer
    fallos_consecutivos: integer
}

entity "WebhookLog" as WebhookLog {
    * id: UUID
    --
    webhook_id: UUID
    evento_tipo: string
    payload_enviado: JSONB (cifrado)
    respuesta_status: integer
    respuesta_body: text
    duracion_ms: integer
    timestamp: datetime
    reintentos: integer
}

entity "IntegracionFHIR" as FHIR {
    * id: UUID
    --
    clinica_externa_id: UUID
    base_url: string
    auth_token_encrypted: string
    recursos_suscritos: JSONB (Patient, Observation, Condition)
    ultimo_sync: datetime
    estado: enum(Activo, Inactivo)
}

entity "SmartContract" as Contract {
    * id: UUID
    --
    tipo: enum(Adopcion, Seguro, Donacion)
    blockchain: enum(Ethereum, Polygon)
    address: string (0x...)
    abi: JSONB
    funciones_expuestas: JSONB
    estado: enum(Desplegado, Pausado, Terminado)
    gas_limit: integer
    ultimo_evento: datetime
}

entity "ObservabilityMetric" as Metrica {
    * id: UUID
    --
    integracion_id: UUID
    tipo: enum(Latencia, ErrorRate, Throughput, Availability)
    valor: decimal
    unidad: string
    timestamp: datetime
    labels: JSONB (tags para filtrado)
}

' Relaciones
Gateway ||--o{ Conector : "expone"
Gateway ||--o{ Pasarela : "integra"
Gateway ||--o{ Webhook : "dispara"
IoT ||--o{ MensajeIoT : "genera"
Webhook ||--o{ WebhookLog : "registra"
Conector ||--o| FHIR : "usa"
Contract ||--o| Pasarela : "integra"
Gateway ||--o{ Metrica : "monitorea"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **APIEndpoint** | path (string), method (GET/POST/PUT/DELETE), version (string), rate_limit (integer) | Path válido, method HTTP estándar |
| **OAuth2Credentials** | client_id (string), client_secret_encrypted (AES-256-GCM), token_url (string), scopes (array) | Token URL válido, scopes no vacíos |
| **WebhookSignature** | algoritmo (Ed25519 + ML-DSA), timestamp (RFC 3339), signature (string) | Firma válida, timestamp no futuro |
| **RetryPolicy** | max_intentos (integer), backoff_multiplier (float), initial_delay_ms (integer) | max_intentos > 0, backoff > 1.0 |
| **CircuitBreakerState** | estado (Closed/Open/HalfOpen), fallos_consecutivos (integer), ultimo_fallo (datetime) | Transiciones válidas según patrón |
| **IoTProtocol** | tipo (MQTT/HTTP/CoAP), qos (0/1/2), topic (string) | QoS válido para protocolo |
| **BlockchainAddress** | blockchain (Ethereum/Polygon), address (string 0x...) | Formato válido según blockchain |
| **FHIRResource** | tipo (Patient/Observation/Condition), url (string), version (string) | Tipo FHIR válido |
| **ObservabilityLabel** | key (string), value (string) | Key no vacía, value no nulo |

### 3.3. Agregados

**Aggregate Root: APIGateway**
- Controla todas las rutas y integraciones expuestas por el gateway.
- Valida que las integraciones tengan autenticación y rate limiting configurados.
- Emite eventos de dominio firmados con PQC.
- Coordina con Observability para monitoreo de salud de integraciones.
- Garantiza que los circuit breakers se activen ante fallos repetidos.

**Invariantes del Aggregate:**
1. Toda integración debe tener autenticación configurada (OAuth2, APIKey, MutualTLS).
2. Los rate limits deben estar definidos para prevenir abusos.
3. Los webhooks críticos deben tener firma PQC habilitada.
4. Los circuit breakers deben activarse tras 5 fallos consecutivos.
5. Las credenciales deben almacenarse cifradas con AES-256-GCM.
6. Todo webhook debe tener retry policy configurada.
7. Las métricas de observabilidad deben emitirse cada 60 segundos.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: TSUNAGU Engine API
  description: Motor de Integraciones Avanzadas e IoT con API Gateway, FHIR y Smart Contracts
  version: 2.0.0

paths:
  /api/v2/gateway/endpoints:
    get:
      summary: Listar endpoints del API Gateway
      operationId: listarEndpoints
      tags: [Gateway]
      responses:
        '200':
          description: Lista de endpoints con rate limits y auth

  /api/v2/conectores/{organismo}/health:
    get:
      summary: Verificar salud de conector oficial
      operationId: healthCheck
      tags: [Conectores]
      parameters:
        - name: organismo
          in: path
          required: true
          schema:
            type: string
            enum: [SENASA, FEI, StudBook, USDA, EFSA]
      responses:
        '200':
          description: Estado del conector (Activo/Degradado/Inactivo)

  /api/v2/pagos/procesar:
    post:
      summary: Procesar pago con pasarela externa
      operationId: procesarPago
      tags: [Pagos]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProcesarPagoDTO'
      responses:
        '201':
          description: Pago procesado exitosamente
        '402':
          description: Pago rechazado

  /api/v2/iot/dispositivos:
    post:
      summary: Registrar nuevo dispositivo IoT
      operationId: registrarDispositivo
      tags: [IoT]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarDispositivoDTO'
      responses:
        '201':
          description: Dispositivo registrado con topic MQTT

  /api/v2/webhooks:
    post:
      summary: Registrar webhook externo con firma PQC
      operationId: registrarWebhook
      tags: [Webhooks]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarWebhookDTO'
      responses:
        '201':
          description: Webhook registrado con firma PQC

  /api/v2/fhir/patient/{id}:
    get:
      summary: Consultar paciente equino vía FHIR
      operationId: consultarPatient
      tags: [FHIR]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Patient resource en formato FHIR

  /api/v2/smart-contracts/deploy:
    post:
      summary: Desplegar Smart Contract en blockchain
      operationId: deployContract
      tags: [Blockchain]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DeployContractDTO'
      responses:
        '201':
          description: Contract desplegado con address

components:
  schemas:
    ProcesarPagoDTO:
      type: object
      required: [pasarela, monto, moneda, idempotency_key, payment_method]
      properties:
        pasarela:
          type: string
          enum: [MercadoPago, Stripe, PayPal]
        monto:
          type: number
        moneda:
          type: string
        idempotency_key:
          type: string
        payment_method:
          type: object
        donor_id:
          type: string
          format: uuid

    RegistrarDispositivoDTO:
      type: object
      required: [tipo, modelo, serial_number, protocolo]
      properties:
        tipo:
          type: string
          enum: [Wearable, GPS, SensorAmbiental, Camara]
        modelo:
          type: string
        serial_number:
          type: string
        equino_id:
          type: string
          format: uuid
        instalacion_id:
          type: string
          format: uuid
        protocolo:
          type: string
          enum: [MQTT, HTTP, CoAP]
        frecuencia_reporte_ms:
          type: integer

    RegistrarWebhookDTO:
      type: object
      required: [nombre, url, metodo, firma_pqc]
      properties:
        nombre:
          type: string
        url:
          type: string
          format: uri
        metodo:
          type: string
          enum: [POST, PUT]
        headers:
          type: object
        firma_pqc:
          type: boolean
        retry_policy:
          type: object
          properties:
            max_intentos:
              type: integer
            backoff_multiplier:
              type: number
            initial_delay_ms:
              type: integer

    DeployContractDTO:
      type: object
      required: [tipo, blockchain, abi, funciones_expuestas]
      properties:
        tipo:
          type: string
          enum: [Adopcion, Seguro, Donacion]
        blockchain:
          type: string
          enum: [Ethereum, Polygon]
        abi:
          type: array
          items:
            type: object
        funciones_expuestas:
          type: array
          items:
            type: string
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **IntegracionConfigurada** | `{integracion_id, tipo, organismo, estado}` | Nueva integración configurada | KIZUSHI, Observability | SHA-512 + ML-DSA |
| **PagoProcesado** | `{pago_id, pasarela, monto, moneda, idempotency_key}` | Pago confirmado por pasarela | OMOTE, KIZUSHI, HITO | SHA-512 + ML-DSA |
| **PagoFallido** | `{pago_id, motivo, pasarela}` | Pago rechazado o error | OMOTE, NOTIFY (recuperación) | SHA-512 + ML-DSA |
| **DispositivoIoTRegistrado** | `{dispositivo_id, tipo, topic_mqtt, equino_id}` | Dispositivo IoT registrado | TENPO, KIZUSHI | SHA-512 + ML-DSA |
| **MensajeIoTRecibido** | `{dispositivo_id, timestamp, payload, topic}` | Datos IoT recibidos | TENPO, AI Platform (anomalías) | SHA-512 + ML-DSA |
| **WebhookDisparado** | `{webhook_id, evento_tipo, url, respuesta_status}` | Webhook ejecutado | KIZUSHI, Observability | SHA-512 + ML-DSA |
| **WebhookFallido** | `{webhook_id, motivo, reintentos}` | Webhook falló tras retries | NOTIFY (alerta), KIZUSHI | SHA-512 + ML-DSA |
| **CircuitBreakerActivado** | `{integracion_id, estado_anterior, estado_nuevo}` | Circuit breaker se abre | NOTIFY (alerta), Observability | SHA-512 + ML-DSA |
| **FHIRResourceSynced** | `{clinica_id, resource_type, count}` | Sync FHIR completado | VITA, KIZUSHI | SHA-512 + ML-DSA |
| **SmartContractDesplegado** | `{contract_id, blockchain, address, tipo}` | Contract desplegado | MATCH, MEMORIA, KIZUSHI | SHA-512 + ML-DSA + LTV |
| **ConectorDegradado** | `{conector_id, organismo, error_rate}` | Error rate > 10% | NOTIFY (alerta), Observability | SHA-512 + ML-DSA |
| **MetricaObservabilidad** | `{integracion_id, tipo, valor, timestamp}` | Métrica emitida cada 60s | Observability, AI Platform | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml TSUNAGU_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor TSUNAGU v2.0

actor "Sistema Externo\n(ej: SENASA)" as Externo
participant "TSUNAGU Service" as TSUNAGU
participant "API Gateway\n(Rate Limiting + Auth)" as Gateway
participant "Circuit Breaker" as CB
participant "Crypto Module\n(PQC para Webhooks)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ
participant "Observability\n(OpenTelemetry)" as Obs

Externo -> Gateway : 1. GET /conectores/senasa/health\n(APIKey + TLS 1.3)
Gateway -> Gateway : 2. Valida APIKey\ny rate limit
Gateway -> CB : 3. Evalúa estado\ncircuit breaker
CB --> Gateway : 4. Closed (OK)
Gateway -> TSUNAGU : 5. Forward request
TSUNAGU -> Externo : 6. Health check\n(SENASA API)
Externo --> TSUNAGU : 7. 200 OK\n(latencia: 45ms)
TSUNAGU -> Obs : 8. Emite métrica\n(latencia, status)
TSUNAGU -> KIZUSHI : 9. Persiste evento\n(ConectorSaludable)
KIZUSHI -> KIZUSHI : 10. Sella con hash\n(SHA-512)
TSUNAGU --> Externo : 11. Response 200\n(estado: Activo)

' Flujo de Webhook con firma PQC
TSUNAGU -> TSUNAGU : 12. Evento de dominio\nrecibido (ej: DonacionRecibida)
TSUNAGU -> Crypto : 13. Firma payload\n(Ed25519 + ML-DSA)
Crypto --> TSUNAGU : 14. Firma híbrida PQC
TSUNAGU -> Externo : 15. POST /webhook\n(payload + firma + timestamp)
Externo --> TSUNAGU : 16. 200 OK
TSUNAGU -> KIZUSHI : 17. Persiste evento\n(WebhookExitoso)
TSUNAGU -> Obs : 18. Emite métrica\n(latencia, status)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados de un Conector Oficial

```plantuml
@startuml TSUNAGU_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Conector Oficial (TSUNAGU) v2.0

[*] --> Configurando : "Integración creada\n(credentials + endpoints)"

Configurando --> Activo : "Health check exitoso\n(rate limit configurado)"
Configurando --> Fallido : "Health check falló\n(credenciales inválidas)"

Activo --> Degradado : "Error rate > 10%\n(latencia > 1s)"
Degradado --> Activo : "Error rate < 5%\n(latencia < 500ms)"
Degradado --> CircuitBreakerOpen : "Error rate > 50%\n(fallos consecutivos)"

CircuitBreakerOpen --> HalfOpen : "Timeout de 60s\n(reintentos limitados)"
HalfOpen --> Activo : "Health check exitoso\n(reset de contadores)"
HalfOpen --> CircuitBreakerOpen : "Health check falló\n(vuelta a open)"

Activo --> Inactivo : "Desactivación manual\n(mantenimiento)"
Inactivo --> Activo : "Reactivación manual\n(health check OK)"

Fallido --> Configurando : "Credenciales actualizadas\n(reintentar configuración)"

note right of Activo
  Operación normal
  Rate limiting activo
  Métricas emitidas
end note

note right of Degradado
  Alertas enviadas
  Fallback activado
  Monitoreo intensivo
end note

note right of CircuitBreakerOpen
  Integración pausada
  Fallback a cache
  Alerta crítica enviada
end note

note right of HalfOpen
  Reintentos limitados
  Health check cada 10s
  Transición inminente
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **Configurando** | Activo | HealthCheckExitoso | Credenciales válidas, rate limit configurado, timeout < 5s | Ed25519 + ML-DSA |
| **Configurando** | Fallido | HealthCheckFallido | Credenciales inválidas o endpoint inaccesible | Ed25519 + ML-DSA |
| **Activo** | Degradado | ErrorRateAlto | Error rate > 10% en últimos 5 minutos | Ed25519 + ML-DSA |
| **Degradado** | Activo | ErrorRateNormal | Error rate < 5% en últimos 5 minutos | Ed25519 + ML-DSA |
| **Degradado** | CircuitBreakerOpen | FallosConsecutivos | 5 fallos consecutivos o error rate > 50% | Ed25519 + ML-DSA |
| **CircuitBreakerOpen** | HalfOpen | TimeoutTranscurrido | 60 segundos desde último fallo | Ed25519 + ML-DSA |
| **HalfOpen** | Activo | HealthCheckExitoso | 3 health checks exitosos consecutivos | Ed25519 + ML-DSA |
| **HalfOpen** | CircuitBreakerOpen | HealthCheckFallido | 1 health check fallido | Ed25519 + ML-DSA |
| **Activo** | Inactivo | DesactivacionManual | Solicitud de administrador | Ed25519 + ML-DSA |
| **Inactivo** | Activo | ReactivacionManual | Health check exitoso post-reactivación | Ed25519 + ML-DSA |
| **Fallido** | Configurando | CredencialesActualizadas | Nuevas credenciales proporcionadas | Ed25519 + ML-DSA |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición Activo -> Degradado con métricas de observabilidad
interface TransicionDegradadoContext {
  conector: {
    id: UUID;
    organismo: 'SENASA' | 'FEI' | 'StudBook' | 'USDA' | 'EFSA';
    rate_limit: number;
    timeout_ms: number;
  };
  metricas: {
    error_rate_5min: number; // 0-100%
    latencia_p95_5min: number; // ms
    requests_5min: number;
    fallos_consecutivos: number;
  };
  circuit_breaker: {
    estado: 'Closed' | 'Open' | 'HalfOpen';
    fallos_consecutivos: number;
    ultimo_fallo: datetime;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
  };
}

function puedeDegradarConector(conector: Conector, contexto: TransicionDegradadoContext): boolean {
  // Guarda 1: Error rate debe ser > 10% en últimos 5 minutos
  if (contexto.metricas.error_rate_5min <= 10) {
    return false;
  }
  
  // Guarda 2: Latencia p95 debe ser > 1000ms
  if (contexto.metricas.latencia_p95_5min <= 1000) {
    return false;
  }
  
  // Guarda 3: Debe haber al menos 10 requests en últimos 5 minutos
  if (contexto.metricas.requests_5min < 10) {
    return false; // Muestra insuficiente
  }
  
  // Guarda 4: Circuit breaker debe estar en estado Closed
  if (contexto.circuit_breaker.estado !== 'Closed') {
    return false; // Ya está en transición
  }
  
  // Guarda 5: Fallos consecutivos < 5 (si no, iría directo a CircuitBreakerOpen)
  if (contexto.metricas.fallos_consecutivos >= 5) {
    return false;
  }
  
  // Guarda 6: Firma PQC válida requerida para transición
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
@startuml TSUNAGU_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración TSUNAGU ↔ SHUGO IAM v2.0

package "HAYATE - TSUNAGU Engine" {
    rectangle "TSUNAGU Service" as TSUNAGU
    rectangle "API Gateway Aggregate" as Gateway
    rectangle "OAuth2 Client\n(Credentials Manager)" as OAuth2
    rectangle "Crypto Module\n(PQC para Webhooks)" as Crypto
    rectangle "Observability\n(OpenTelemetry)" as Obs
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación para APIs externas
TSUNAGU --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> TSUNAGU : "2. Token válido + claims"

' Flujo de autorización
TSUNAGU --> TORII : "3. Evalúa permiso\n(ej: 'integracion:configurar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: admin → integracion)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> TSUNAGU : "6. Decisión de acceso"

' Flujo de OAuth2 para conectores externos
TSUNAGU --> OAuth2 : "7. Solicita token\npara conector externo"
OAuth2 --> OAuth2 : "8. Renueva token\nsi está expirado"
OAuth2 --> TSUNAGU : "9. Token válido\n(access token)"

' Flujo de firma PQC para webhooks
TSUNAGU --> Crypto : "10. Solicita firma\npara webhook crítico"
Crypto --> Crypto : "11. Firma con\nEd25519 + ML-DSA"
Crypto --> TSUNAGU : "12. Firma híbrida PQC"

' Flujo de observabilidad
TSUNAGU --> Obs : "13. Emite traces y métricas\n(OpenTelemetry)"
Obs --> Obs : "14. Agrega y almacena\n(Prometheus + Grafana)"

@enduml
```

### 6.2. Roles y Permisos en TSUNAGU

| Rol SHUGO | Permisos en TSUNAGU | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Admin_Integraciones** | CRUD completo de conectores, webhooks, API Gateway | Global | OIDC + ReBAC |
| **DevOps_Engineer** | Configuración de circuit breakers, rate limits, observabilidad | Global | OIDC + ABAC |
| **Desarrollador** | Lectura de integraciones, creación de webhooks propios | Tenant propio | OIDC + ABAC |
| **Auditor_Externo** | Lectura de logs de webhooks y métricas de integraciones | Global | OIDC + WORM |
| **Sistema_OMOTE** | Acceso a pasarelas de pago para procesar donaciones | Service Account | OIDC + Service Account |
| **Sistema_TENPO** | Acceso a IoT para ingesta de datos de sensores | Service Account | OIDC + Service Account |
| **Sistema_VITA** | Acceso a FHIR para interoperabilidad sanitaria | Service Account | OIDC + Service Account |
| **Regulador (SENASA)** | Lectura de reportes de integraciones oficiales | Global (regulatorio) | OIDC + ABAC |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.integraciones:leer`, `hayate.integraciones:escribir`, `hayate.webhooks:gestionar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `admin_integraciones:tipo:id → integracion:tipo:id` con relación `puede_configurar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_integracion != 'Inactivo' OR rol == 'Auditor'`

**OAuth2 para Conectores Externos:**
- Grant types: `client_credentials` para service-to-service, `authorization_code` para user-facing
- Token storage: Cifrado AES-256-GCM en base de datos
- Token refresh: Automático 5 minutos antes de expiración
- Scopes: Definidos por cada organismo (SENASA, FEI, etc.)

**Webhooks con Firma PQC:**
- Firma: Ed25519 + ML-DSA (híbrida)
- Timestamp: RFC 3339 con timezone UTC
- Header: `X-HAYATE-Signature: <firma>`
- Header: `X-HAYATE-Timestamp: <timestamp>`
- Validación: Receptor verifica firma con clave pública de HAYATE

**Circuit Breaker Pattern:**
- Estado Closed: Operación normal, fallos < 5
- Estado Open: Integración pausada, fallos >= 5
- Estado HalfOpen: Reintentos limitados tras 60s timeout
- Métricas: Error rate, latencia p95, fallos consecutivos

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **API Gateway** | Horizontal scaling + CDN | Kong cluster + AWS CloudFront |
| **IoT Ingestion** | MQTT Broker + Edge Computing | EMQX + AWS IoT Core |
| **Webhooks** | Async processing + Dead Letter Queue | RabbitMQ + DLQ |
| **Pagos** | Idempotency + Async confirmation | Idempotency keys + Webhooks |
| **FHIR** | Caching + Read replicas | Redis + PostgreSQL read replicas |
| **Observability** | Distributed tracing + Time Series DB | OpenTelemetry + InfluxDB |
| **Circuit Breakers** | Distributed state | Redis cluster |
| **Smart Contracts** | Layer 2 blockchain | Polygon (bajo costo, alta velocidad) |
| **Caché** | Multi-layer caching | Redis + Edge cache (CDN) |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (API Gateway)** | < 50ms (sin integración externa) | Prometheus + Grafana |
| **Latencia p95 (Conector oficial)** | < 500ms (depende de externo) | OpenTelemetry |
| **Latencia p95 (Pasarela de pago)** | < 2s (end-to-end) | Application metrics |
| **Latencia p95 (IoT ingestion)** | < 100ms (MQTT) | IoT metrics |
| **Latencia p95 (Webhook delivery)** | < 1s (first attempt) | Webhook metrics |
| **Latencia p95 (FHIR query)** | < 300ms | FHIR metrics |
| **Latencia p95 (Smart Contract)** | < 30s (blockchain confirmation) | Blockchain metrics |
| **Throughput (API Gateway)** | 10,000 req/s | Load testing (k6) |
| **Throughput (IoT)** | 100,000 mensajes/s | MQTT metrics |
| **Throughput (Webhooks)** | 1,000 webhooks/s | Webhook metrics |
| **Disponibilidad** | 99.99% uptime | Uptime monitoring |
| **Circuit Breaker activation** | < 100ms desde detección | Circuit breaker metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Endpoints API Gateway** | 1,000 | 50,000 | Capacidad de routing |
| **Conectores oficiales activos** | 10 | 500 | Límite de organismos |
| **Pasarelas de pago configuradas** | 5 | 250 | Límite de proveedores |
| **Dispositivos IoT registrados** | 10,000 | 500,000 | Capacidad de MQTT broker |
| **Mensajes IoT/segundo** | 1,000 | 50,000 | Ancho de banda de red |
| **Webhooks activos** | 100 | 5,000 | Capacidad de delivery |
| **Webhook logs/día** | 100,000 | 5,000,000 | Almacenamiento |
| **Smart Contracts desplegados** | 50 | 2,500 | Costo de gas en blockchain |
| **Requests API/minuto** | 100,000 | 5,000,000 | Rate limiting global |
| **FHIR queries/segundo** | 1,000 | 50,000 | Capacidad de FHIR server |

---

## 8. ADRs del Motor

### 8.1. ADR-TSU-001: API Gateway Unificado con GraphQL Federation

- **Estado**: Aceptado
- **Contexto**: Múltiples motores exponen APIs REST; se necesita un punto único de entrada con capacidad de query compleja
- **Decisión**: Implementar API Gateway con Kong + GraphQL Federation para unificar APIs REST y permitir queries complejas
- **Consecuencias**:
  - ✅ Punto único de entrada para todas las integraciones
  - ✅ GraphQL permite queries complejas sin over-fetching
  - ✅ Rate limiting y auth centralizados
  - ⚠️ Complejidad de configuración de GraphQL Federation
  - ⚠️ Overhead de traducción REST → GraphQL
  - ⚠️ Requiere schema registry centralizado

### 8.2. ADR-TSU-002: IoT con MQTT + Edge Computing

- **Estado**: Aceptado
- **Contexto**: Miles de dispositivos IoT generan datos en tiempo real; enviar todo a la nube es costoso y lento
- **Decisión**: Usar MQTT para comunicación ligera y Edge Computing para procesamiento local (filtrado, agregación) antes de enviar a la nube
- **Consecuencias**:
  - ✅ Reducción de ancho de banda (90% de datos filtrados en edge)
  - ✅ Latencia reducida para alertas críticas
  - ✅ Operación offline temporal (edge almacena y sincroniza)
  - ⚠️ Complejidad de gestión de dispositivos edge
  - ⚠️ Requiere firmware personalizado para dispositivos
  - ⚠️ Seguridad de dispositivos edge (firmware updates, autenticación)

### 8.3. ADR-TSU-003: Webhooks con Firma Criptográfica PQC

- **Estado**: Aceptado
- **Contexto**: Los webhooks transmiten datos sensibles (pagos, firmas, eventos legales) que deben ser verificables e inmutables
- **Decisión**: Firmar todos los webhooks críticos con firma híbrida PQC (Ed25519 + ML-DSA) y timestamp RFC 3339
- **Consecuencias**:
  - ✅ Verificación criptográfica de autenticidad
  - ✅ Validez legal 20+ años (resistente a computación cuántica)
  - ✅ Prevención de replay attacks (timestamp)
  - ⚠️ Overhead de firma en cada webhook
  - ⚠️ Receptores deben implementar validación de firma PQC
  - ⚠️ Complejidad de gestión de claves públicas/privadas

### 8.4. ADR-TSU-004: Circuit Breaker Pattern para Resiliencia de Integraciones

- **Estado**: Aceptado
- **Contexto**: Las integraciones externas fallan; no podemos permitir que un fallo en cascada afecte todo el sistema
- **Decisión**: Implementar Circuit Breaker pattern con estados Closed/Open/HalfOpen y métricas de error rate/latencia
- **Consecuencias**:
  - ✅ Aislamiento de fallos en integraciones externas
  - ✅ Fallback automático a cache o respuestas degradadas
  - ✅ Prevención de cascada de fallos
  - ⚠️ Complejidad de configuración de umbrales
  - ⚠️ Posibles falsos positivos (integración lenta vs. caída)
  - ⚠️ Requiere monitoreo constante de estados

### 8.5. ADR-TSU-005: FHIR para Interoperabilidad Sanitaria

- **Estado**: Aceptado
- **Contexto**: Las clínicas veterinarias externas necesitan acceder a historiales clínicos de equinos
- **Decisión**: Exponer endpoints FHIR (Patient, Observation, Condition) para interoperabilidad con sistemas de salud veterinaria
- **Consecuencias**:
  - ✅ Estándar internacional de interoperabilidad sanitaria
  - ✅ Integración con clínicas externas sin desarrollo custom
  - ✅ Compatibilidad con One Health (salud animal-humana)
  - ⚠️ Complejidad de implementación de FHIR server
  - ⚠️ Requiere mapeo de modelo interno a FHIR resources
  - ⚠️ Seguridad de datos clínicos (OAuth2 + encryption)

### 8.6. ADR-TSU-006: Idempotencia en Procesamiento de Pagos

- **Estado**: Aceptado
- **Contexto**: Los pagos online son susceptibles a duplicados por reintentos de red o errores de usuario
- **Decisión**: Implementar idempotency keys en todas las operaciones de pago para prevenir cobros duplicados
- **Consecuencias**:
  - ✅ Prevención de cobros duplicados
  - ✅ Experiencia de usuario robusta ante fallos de red
  - ✅ Reconciliación simplificada con pasarelas de pago
  - ⚠️ Complejidad de gestión de idempotency keys (expiración, storage)
  - ⚠️ Requiere coordinación con pasarelas de pago (Stripe, MP)
  - ⚠️ Posibles conflictos si key se reusa incorrectamente

### 8.7. ADR-TSU-007: Observabilidad Distribuida con OpenTelemetry

- **Estado**: Aceptado
- **Contexto**: Las integraciones distribuidas son difíciles de debuggear sin trazabilidad completa
- **Decisión**: Implementar OpenTelemetry para traces distribuidos, métricas y logs centralizados
- **Consecuencias**:
  - ✅ Trazabilidad completa de requests a través de integraciones
  - ✅ Detección rápida de cuellos de botella
  - ✅ Debugging eficiente de problemas en producción
  - ⚠️ Overhead de performance (traces añaden latencia)
  - ⚠️ Costo de almacenamiento de traces y métricas
  - ⚠️ Complejidad de configuración de OpenTelemetry

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 14 README** | `14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/00_README.md` | Índice del EPIC |
| **Domain Model** | `14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Integration Patterns and Gateway Model** | `14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/02_TSUNAGU_Integration_Patterns_and_Gateway_Model.md` | Patrones de integración |
| **Business Rules** | `14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/03_Business_Rules_Catalog.md` | Reglas BR-TSU-XXX |
| **External APIs and Protocols Standards** | `14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/04_External_APIs_and_Protocols_Standards.md` | Estándares de APIs externas |
| **Data Dictionary** | `14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Integration Monitoring and Observability Strategy** | `14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/11_Integration_Monitoring_and_Observability_Strategy.md` | Estrategia de observabilidad |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor TSUNAGU

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **TSU-01** | Integrar SENASA para Certificados, Traslados y Bajas | 🔴 Sí | REST APIs, OAuth 2.0, FHIR |
| **TSU-02** | Integrar Stud Books Oficiales para Genealogía | 🔴 Sí | REST APIs, OAuth 2.0 |
| **TSU-03** | Integrar FEI y Federaciones para Resultados y Rankings | 🔴 Sí | REST APIs, OAuth 2.0 |
| **TSU-04** | Integrar Organismos de Bienestar Animal para Reportes | 🔴 Sí | REST APIs, OAuth 2.0 |
| **TSU-05** | Integrar Pasarelas de Pago (MercadoPago, Stripe, PayPal) | 🔴 Sí | PCI-DSS, Webhooks, Idempotency |
| **TSU-06** | Integrar ERP y Contabilidad (AFIP/ARCA, SAP, Xero) | 🟡 Fase 2 | REST APIs, SOAP, OAuth 2.0 |
| **TSU-07** | Integrar APIs AML/KYB para Screening de Donantes | 🔴 Sí | REST APIs, ML Fraud Detection |
| **TSU-08** | Ingestar Datos de Wearables y Monitores Cardíacos | 🔴 Sí | MQTT, Edge Computing, Time Series DB |
| **TSU-09** | Ingestar Datos de GPS y Sensores de Ubicación | 🔴 Sí | MQTT, GPS protocols, Geofencing |
| **TSU-10** | Ingestar Datos de Sensores Ambientales (Temperatura, Humedad) | 🔴 Sí | MQTT, IoT protocols, Alerting |
| **TSU-11** | Integrar APIs de Mensajería (WhatsApp, SMS, Push) | 🔴 Sí | Twilio, Firebase, WhatsApp Business API |
| **TSU-12** | Integrar APIs de Firma Electrónica (DocuSign, Adobe Sign) | 🔴 Sí | OAuth 2.0, Webhooks, PQC |
| **TSU-13** | Integrar APIs de Verificación de Identidad (Veriff, Jumio) | 🔴 Sí | REST APIs, ML, OAuth 2.0 |
| **TSU-14** | Integrar APIs de Geolocalización y Mapas (Google, OSM) | 🟡 Fase 2 | REST APIs, Caching, Geocoding |
| **TSU-15** | Integrar APIs Meteorológicas para Alertas Climáticas | 🟡 Fase 2 | REST APIs, Webhooks, Alerting |
| **TSU-16** | Integrar APIs de Redes Sociales para Portal Público | 🟡 Fase 2 | OAuth 2.0, Graph API, Scheduling |
| **TSU-17** | Gestionar API Gateway Unificado (Rate Limiting, Auth, Versionado) | 🔴 Sí | Kong, GraphQL Federation, OAuth 2.0 |
| **TSU-18** | Gestionar Webhooks Internos y Externos con Monitoreo | 🔴 Sí | Firma PQC, Retry, Dead Letter Queue |

### 9.3. Motores Relacionados

| Motor | Relación con TSUNAGU | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **OMOTE** | Solicita procesamiento de pagos y envío de comunicaciones | API REST (POST /pagos, /mensajes) | PCI-DSS, Webhooks |
| **KIZUSHI** | Envía eventos de dominio para webhooks externos | Event (EventoRegistrado → WebhookDisparado) | Firma PQC |
| **TENPO** | Solicita ingesta de datos IoT de instalaciones | API REST (POST /iot/mensajes) | MQTT, Edge Computing |
| **VITA** | Expone endpoints FHIR para clínicas externas | FHIR API (GET /Patient, /Observation) | HL7 FHIR, OAuth 2.0 |
| **MATCH** | Solicita firma electrónica de contratos de adopción | API REST (POST /firmas) | DocuSign, Adobe Sign |
| **HOUSHI** | Solicita firma electrónica de sentencias | API REST (POST /firmas) | DocuSign, Adobe Sign |
| **HITO** | Solicita verificación de identidad para KYC/KYB | API REST (POST /verificaciones) | Veriff, Jumio |
| **MEMORIA** | Solicita integración con aseguradoras para reclamos | API REST (POST /reclamos) | OAuth 2.0 |
| **UMA** | Solicita geolocalización para traslados de equinos | API REST (POST /rutas) | Google Maps, OSM |
| **AI Platform** | Analiza transacciones para detección de fraude | gRPC / Event-driven | ML Fraud Detection |
| **SHUGO IAM** | Proporciona autenticación y autorización para integraciones | OIDC/OAuth 2.0 | JWT, MFA |
| **APIs Externas** | SENASA, FEI, Stud Books, USDA, EFSA | REST APIs, FHIR, OAuth 2.0 | Circuit Breakers |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor TSUNAGU |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de API Gateway unificado con GraphQL Federation, IoT con MQTT + Edge Computing, webhooks con firma criptográfica PQC (Ed25519 + ML-DSA), Circuit Breaker pattern para resiliencia de integraciones, FHIR para interoperabilidad sanitaria, idempotencia en procesamiento de pagos, observabilidad distribuida con OpenTelemetry, Smart Contracts para integraciones blockchain (Polygon), OAuth 2.0 + OIDC para integraciones seguras, gRPC para comunicaciones internas de alta performance. Actualización de API a v2, nuevos eventos de dominio (12 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/03_Business_Rules_Catalog.md`)
- **Anexo C:** Patrones de integración y modelo de Gateway (`14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/02_TSUNAGU_Integration_Patterns_and_Gateway_Model.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos y PQC (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estándares de APIs externas y protocolos (`14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/04_External_APIs_and_Protocols_Standards.md`)
- **Anexo H:** Estrategia de monitoreo y observabilidad de integraciones (`14_EPIC_Integraciones_Avanzadas_IoT_y_Conectividad/11_Integration_Monitoring_and_Observability_Strategy.md`)
- **Anexo I:** HL7 FHIR Specification (`http://hl7.org/fhir/`)
- **Anexo J:** MQTT Protocol Specification (`https://mqtt.org/`)
- **Anexo K:** OpenTelemetry Specification (`https://opentelemetry.io/`)

---

<div align="center">
<i>繋ぐ — "Conectar" — El sistema nervioso periférico de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>