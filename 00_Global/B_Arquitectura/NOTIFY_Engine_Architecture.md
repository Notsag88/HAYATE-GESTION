# NOTIFY Engine Architecture — Motor de Notificaciones Multi-Canal

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** NOTIFY — Notificaciones y Comunicaciones  
> **EPIC:** 00_Global (Motor Transversal)  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor Transversal — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, CMOs, CISOs, auditores de compliance de comunicaciones y de privacidad  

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

### 1.1. ¿Qué es el Motor NOTIFY?

**NOTIFY** es el motor de **Notificaciones Multi-Canal y Comunicaciones** de HAYATE. Es el **sistema de mensajería centralizado** que gestiona todas las comunicaciones salientes del sistema hacia usuarios, actores externos y otros sistemas, garantizando entrega confiable, personalización inteligente, respeto a preferencias de consentimiento y trazabilidad completa. NOTIFY incorpora tecnologías de vanguardia como **Multi-Channel Orchestration (email, SMS, push, WhatsApp, in-app, webhooks)**, **Template Engine dinámico con personalización ML**, **Zero-Knowledge Proofs para notificaciones sensibles**, **criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV)** para notificaciones legales, **AIOps para optimización de tiempos de envío**, **Edge Computing para notificaciones offline**, **Rate Limiting inteligente con throttling adaptativo**, **Retry con backoff exponencial y dead letter queues**, **Tracking de entregas y aperturas en tiempo real**, **Preference Center granular con consentimiento GDPR/CCPA**, **Observabilidad completa con OpenTelemetry** y **Compliance nativo con CAN-SPAM, GDPR, TCPA**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Orquestación Multi-Canal** | Envío coordinado a través de email, SMS, push, WhatsApp, in-app, webhooks | 🔴 Crítica | Channel adapters, routing engine |
| **Template Engine Dinámico** | Plantillas con personalización ML y variables contextuales | 🔴 Crítica | ML personalization, template engine |
| **Preference Center Granular** | Gestión de preferencias de usuarios por canal, tipo y frecuencia | 🔴 Crítica | Consent management, GDPR compliance |
| **Rate Limiting y Throttling** | Control de volumen de envíos para evitar spam y costos excesivos | 🔴 Crítica | Adaptive throttling, ML prediction |
| **Retry con Backoff Exponencial** | Reintentos inteligentes ante fallos de entrega | 🔴 Crítica | Exponential backoff, DLQ |
| **Tracking de Entregas y Aperturas** | Monitoreo en tiempo real de estado de notificaciones | 🔴 Crítica | Webhooks, real-time analytics |
| **Notificaciones Legales con PQC + LTV** | Comunicaciones legales con validez criptográfica 20+ años | 🔴 Crítica | PQC, LTV, WORM |
| **Privacidad con ZKP** | Notificaciones sensibles sin exponer datos privados | 🔴 Crítica | zk-STARKs, encryption |
| **AIOps para Optimización de Envíos** | ML para determinar mejor canal, horario y contenido | 🟡 Alta | ML optimization, A/B testing |
| **Edge Computing para Offline** | Notificaciones en dispositivo sin conectividad | 🟡 Alta | Edge AI, local queue |
| **Observabilidad Completa** | Traces, métricas y logs de todas las notificaciones | 🔴 Crítica | OpenTelemetry, Prometheus |
| **Compliance Nativo** | CAN-SPAM, GDPR, CCPA, TCPA integrados desde el diseño | 🔴 Crítica | Compliance engine, audit trail |
| **Webhooks para Integraciones** | Notificaciones programáticas a sistemas externos | 🔴 Crítica | Webhook management, signature verification |
| **Campañas de Comunicación** | Envíos masivos segmentados con A/B testing | 🟡 Alta | Campaign management, segmentation |
| **Notificaciones de Emergencia** | Broadcast prioritario para situaciones críticas | 🔴 Crítica | Priority queue, multi-channel blast |
| **Archivo Histórico de Comunicaciones** | Retención de notificaciones con búsqueda y auditoría | 🟡 Alta | WORM storage, search engine |

### 1.3. Principios de Diseño

1. **Entrega Confiable Primero**: Cada notificación debe llegar o reintentarse inteligentemente; nunca perderse silenciosamente.
2. **Respeto Absoluto al Consentimiento**: Sin consentimiento explícito, no hay envío. Periodo de gracia cero.
3. **Privacidad por Diseño**: Datos sensibles cifrados end-to-end; ZKP para notificaciones que requieren verificación sin exposición.
4. **Optimización Inteligente**: ML determina el mejor canal, horario y contenido para cada usuario.
5. **Observabilidad Nativa**: Cada notificación es trazable desde creación hasta entrega/apertura.
6. **Escalabilidad Horizontal**: Capacidad de enviar millones de notificaciones por hora sin degradación.
7. **Compliance Automático**: GDPR, CAN-SPAM, TCPA integrados; no son parches posteriores.
8. **Resiliencia ante Fallos**: Circuit breakers, fallbacks de canal, graceful degradation.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor NOTIFY

**NOTIFY es dueño de:**
- Orquestación y envío de notificaciones multi-canal
- Gestión de templates y personalización de contenido
- Preference center y gestión de consentimientos de comunicación
- Rate limiting, throttling y control de volumen
- Retry logic, dead letter queues y recuperación de fallos
- Tracking de entregas, aperturas, clicks y conversiones
- Notificaciones legales con firma PQC + LTV
- Privacidad de notificaciones sensibles con ZKP
- AIOps para optimización de envíos
- Edge computing para notificaciones offline
- Observabilidad y monitoreo de comunicaciones
- Compliance con regulaciones de comunicaciones
- Webhooks para integraciones externas
- Campañas de comunicación masiva
- Notificaciones de emergencia y broadcast prioritario
- Archivo histórico de comunicaciones

**NOTIFY NO es dueño de:**
- Identidad técnica de usuarios (→ SHUGO IAM)
- Preferencias de consentimiento legal base (→ HITO, NOTIFY solo consume)
- Contenido específico de dominio (cada motor genera su contenido)
- Procesamiento de pagos (→ TSUNAGU)
- Gestión de contactos/CRM (→ OMOTE para donantes, HITO para actores)
- Almacenamiento de archivos multimedia (→ TENPO/OMOTE)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Preferencias de consentimiento vs. consentimiento legal** | HITO (HIT-03) | **HITO gestiona** consentimiento legal base (tratamiento de datos); **NOTIFY gestiona** preferencias de comunicación (canales, frecuencia, tipos). Contrato: `ConsentimientoActualizado` → `PreferenciasSincronizadas`. |
| **Notificaciones de dominio vs. orquestación** | Todos los motores | **Cada motor genera** contenido específico; **NOTIFY orquesta** el envío multi-canal. Contrato: `NotificacionSolicitada` → `NotificacionEnviada`. |
| **Campañas de marketing vs. notificaciones transaccionales** | OMOTE (OMO-18) | **OMOTE gestiona** campañas de marketing y segmentación; **NOTIFY ejecuta** el envío y tracking. |
| **Webhooks externos vs. integraciones** | TSUNAGU (TSU-18) | **TSUNAGU gestiona** webhooks de integraciones técnicas; **NOTIFY gestiona** webhooks de notificaciones a usuarios. |
| **Notificaciones legales vs. documentos legales** | HOUSHI (HOU-05), MEMORIA (MEM-10) | **HOUSHI/MEMORIA generan** documentos legales; **NOTIFY entrega** con firma PQC + LTV y tracking de recepción. |
| **Notificaciones de emergencia vs. modo emergencia** | KIDŌ (KID-11) | **KIDŌ detecta** emergencias y activa modo; **NOTIFY ejecuta** broadcast multi-canal prioritario. |
| **Tracking de aperturas vs. analítica web** | OMOTE (OMO-24) | **NOTIFY rastrea** aperturas de emails/clicks; **OMOTE analiza** comportamiento en portal. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml NOTIFY_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor NOTIFY — HAYATE (疾風) v2.0

package "Motor NOTIFY (Límites del Motor)" {
    rectangle "Orquestación Multi-Canal\n(Email, SMS, Push, WhatsApp, In-App)" as Orquestacion
    rectangle "Template Engine\n(ML Personalization)" as Templates
    rectangle "Preference Center\n(Consentimiento granular)" as Preferencias
    rectangle "Rate Limiting\n(Adaptive Throttling)" as RateLimit
    rectangle "Retry & DLQ\n(Backoff exponencial)" as Retry
    rectangle "Tracking en Tiempo Real\n(Entregas, aperturas, clicks)" as Tracking
    rectangle "Notificaciones Legales\n(PQC + LTV + WORM)" as Legales
    rectangle "Privacidad ZKP\n(Notificaciones sensibles)" as Privacidad
    rectangle "AIOps Optimization\n(Mejor canal/horario)" as AIOps
    rectangle "Edge Computing\n(Notificaciones offline)" as Edge
    rectangle "Observabilidad\n(OpenTelemetry)" as Observabilidad
    rectangle "Compliance Engine\n(GDPR, CAN-SPAM, TCPA)" as Compliance
    rectangle "Webhooks Management\n(Signature verification)" as Webhooks
    rectangle "Campaign Management\n(Segmentación + A/B)" as Campañas
    rectangle "Emergency Broadcast\n(Priority queue)" as Emergencia
    rectangle "Archivo Histórico\n(WORM + Search)" as Archivo
}

package "Motores Externos (Fuera de NOTIFY)" {
    rectangle "HITO\n(Consentimientos legales)" as HITO
    rectangle "OMOTE\n(Campañas marketing)" as OMOTE
    rectangle "TSUNAGU\n(Webhooks técnicos)" as TSUNAGU
    rectangle "HOUSHI\n(Documentos legales)" as HOUSHI
    rectangle "MEMORIA\n(Notificaciones sensibles)" as MEMORIA
    rectangle "KIDŌ\n(Emergencias)" as KIDO
    rectangle "Todos los Motores\n(Solicitudes de notificación)" as Motores
    rectangle "SHUGO IAM\n(Identidad de usuarios)" as SHUGO
    rectangle "KIZUSHI\n(Audit trail)" as KIZUSHI
    rectangle "AI Platform\n(ML optimization)" as AI
}

' Relaciones
HITO --> NOTIFY : "Proporciona consentimientos\nlegales base"
NOTIFY --> HITO : "Sincroniza preferencias\nde comunicación"
OMOTE --> NOTIFY : "Solicita campañas\nde marketing"
NOTIFY --> OMOTE : "Reporta métricas\nde campañas"
TSUNAGU --> NOTIFY : "Coordina webhooks\ntécnicos vs. usuarios"
NOTIFY --> TSUNAGU : "Comparte infraestructura\nde webhooks"
HOUSHI --> NOTIFY : "Solicita notificaciones\nlegales con PQC"
NOTIFY --> HOUSHI : "Confirma entrega\ncon tracking"
MEMORIA --> NOTIFY : "Solicita notificaciones\nsensibles con ZKP"
NOTIFY --> MEMORIA : "Confirma entrega\nprivada"
KIDŌ --> NOTIFY : "Activa broadcast\nde emergencia"
NOTIFY --> KIDŌ : "Confirma envío\nmasivo completado"
Motores --> NOTIFY : "Solicitan notificaciones\nde dominio"
NOTIFY --> Motores : "Confirma entrega\na usuarios"
SHUGO --> NOTIFY : "Proporciona identidad\ny canales de usuarios"
NOTIFY --> SHUGO : "Actualiza últimos\naccesos y preferencias"
KIZUSHI --> NOTIFY : "Registra audit trail\nde notificaciones"
NOTIFY --> KIZUSHI : "Envía logs de\nentregas y aperturas"
AI --> NOTIFY : "Proporciona modelos\nde optimización"
NOTIFY --> AI : "Envía métricas\npara entrenamiento"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml NOTIFY_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor NOTIFY (Notificaciones Multi-Canal) v2.0

entity "Notificacion" as Notificacion {
    * id: UUID
    --
    tipo: enum(Transaccional, Marketing, Legal, Emergencia, Sistema)
    prioridad: enum(Baja, Normal, Alta, Critica)
    canal: enum(Email, SMS, Push, WhatsApp, InApp, Webhook)
    destinatario_tipo: string (Actor, Equino, Grupo)
    destinatario_id: UUID
    asunto: string
    cuerpo: text (template renderizado)
    metadata: JSONB (contexto, variables)
    estado: enum(Creada, EnCola, Enviada, Entregada, Abierta, Clicked, Fallida, Cancelada)
    fecha_creacion: datetime
    fecha_envio: datetime
    fecha_entrega: datetime
    fecha_apertura: datetime
    intentos: integer
    max_intentos: integer
    error_message: text
    firma_pqc: JSONB (Ed25519 + ML-DSA + LTV, si legal)
    tenant_id: UUID
    campaign_id: UUID (opcional)
}

entity "Template" as Template {
    * id: UUID
    --
    nombre: string
    tipo: enum(Email, SMS, Push, WhatsApp, InApp)
    lenguaje: enum(Handlebars, Liquid, Custom)
    contenido: text (template con variables)
    version: string
    estado: enum(Borrador, Activo, Deprecated, Archivado)
    variables_requeridas: JSONB
    pruebas_ab: JSONB (variantes para A/B testing)
    fecha_creacion: datetime
    fecha_actualizacion: datetime
    autor: UUID
}

entity "PreferenciaUsuario" as Preferencia {
    * id: UUID
    --
    usuario_id: UUID
    canal: enum(Email, SMS, Push, WhatsApp, InApp)
    tipo_notificacion: string (categoria)
    frecuencia: enum(Inmediata, Diaria, Semanal, Mensual, Nunca)
    horario_preferido: JSONB (días y horas)
    consentimiento: boolean
    fecha_consentimiento: datetime
    version_consentimiento: string
    zkp_proof: string (opcional, para privacidad)
}

entity "Campana" as Campana {
    * id: UUID
    --
    nombre: string
    descripcion: text
    tipo: enum(Marketing, Informativa, Emergencia)
    segmentacion: JSONB (criterios de audiencia)
    templates: JSONB (array de template IDs)
    canales: JSONB (array de canales)
    estado: enum(Borrador, Programada, EnCurso, Completada, Cancelada)
    fecha_programada: datetime
    fecha_inicio: datetime
    fecha_fin: datetime
    metricas: JSONB (enviados, entregados, abiertos, clicks, conversiones)
    ab_testing: boolean
    ganador_ab: UUID (template ID)
}

entity "WebhookConfig" as Webhook {
    * id: UUID
    --
    nombre: string
    url: string
    metodo: enum(POST, PUT)
    headers: JSONB
    secret_encrypted: string (AES-256-GCM)
    firma_pqc: boolean
    eventos_suscritos: JSONB (array de tipos de evento)
    retry_policy: JSONB
    timeout_ms: integer
    estado: enum(Activo, Inactivo, Fallando)
    ultimo_disparo: datetime
}

entity "RateLimit" as RateLimit {
    * id: UUID
    --
    tipo: enum(PorUsuario, PorTenant, PorCanal, Global)
    identificador: string (usuario_id, tenant_id, canal)
    limite: integer (mensajes por período)
    periodo: enum(Hora, Dia, Semana, Mes)
    usados: integer
    reset_at: datetime
    estado: enum(Activo, Excedido)
}

entity "TrackingEvento" as Tracking {
    * id: UUID
    --
    notificacion_id: UUID
    tipo: enum(Enviado, Entregado, Abierto, Clicked, Rebotado, Quejado, Desuscrito)
    timestamp: datetime
    metadata: JSONB (IP, user-agent, ubicación, dispositivo)
    firma_pqc: JSONB (para eventos legales)
}

entity "OptimizacionML" as Optimizacion {
    * id: UUID
    --
    notificacion_id: UUID
    canal_recomendado: string
    horario_recomendado: datetime
    contenido_recomendado: string (template variante)
    confianza: float (0-1)
    modelo_version: string
    resultado_real: string (canal usado, horario real)
    accuracy: float
}

entity "ComplianceLog" as Compliance {
    * id: UUID
    --
    notificacion_id: UUID
    regulacion: enum(GDPR, CAN_SPAM, TCPA, CCPA)
    requisito: string
    cumplido: boolean
    evidencia: JSONB (consentimiento, unsubscribe, etc.)
    fecha_verificacion: datetime
    firma_pqc: JSONB (para auditoría legal)
}

' Relaciones
Notificacion ||--o| Template : "usa"
Notificacion ||--o{ Tracking : "genera"
Notificacion ||--o| Preferencia : "respeta"
Notificacion ||--o| Campana : "pertenece a"
Notificacion ||--o| Optimizacion : "aplica"
Notificacion ||--o{ ComplianceLog : "cumple"
Campana ||--o{ Template : "incluye"
Webhook ||--o{ Notificacion : "recibe"
RateLimit ||--o{ Notificacion : "controla"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **DireccionEmail** | email (string), validado (boolean), bounce_count (integer) | Formato RFC 5322 válido, bounce_count < 5 |
| **NumeroTelefono** | codigo_pais (string), numero (string), tipo (enum: Movil, Fijo), whatsapp_capable (boolean) | Formato E.164 válido |
| **DeviceToken** | token (string), plataforma (iOS/Android/Web), fecha_registro (datetime), activo (boolean) | Token no vacío, plataforma válida |
| **TemplateVariable** | nombre (string), tipo (string), requerido (boolean), default (any) | Nombre único en template |
| **RateLimitWindow** | inicio (datetime), fin (datetime), limite (integer), usados (integer) | fin > inicio, usados <= limite |
| **RetryPolicy** | max_intentos (integer), backoff_base_ms (integer), backoff_multiplier (float), jitter (boolean) | max_intentos > 0, backoff_multiplier > 1.0 |
| **FirmaHibridaPQC_LTV** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161), ltv_archive_ref | Validez 20+ años garantizada |
| **ZKP_NotificationProof** | proof (string), statement (string), public_inputs (JSONB) | Prueba válida sin revelar contenido sensible |
| **ABTestVariant** | template_id (UUID), traffic_percentage (float 0-100), metrica_objetivo (string) | Suma de percentages = 100 |
| **ComplianceRequirement** | regulacion (enum), requisito (string), evidencia_requerida (JSONB) | Requisito válido según regulacion |

### 3.3. Agregados

**Aggregate Root: Notificacion**
- Controla el ciclo de vida completo de una notificación desde creación hasta entrega/apertura.
- Valida que existan preferencias de usuario y consentimientos antes de enviar.
- Aplica rate limiting y throttling según políticas configuradas.
- Coordina reintentos con backoff exponencial ante fallos.
- Emite eventos de dominio firmados con PQC (si es notificación legal).
- Garantiza compliance con regulaciones (GDPR, CAN-SPAM, TCPA).

**Invariantes del Aggregate:**
1. Toda notificación debe tener destinatario válido (tipo + ID).
2. No se puede enviar notificación de marketing sin consentimiento explícito del usuario.
3. Las notificaciones legales deben tener firma PQC + LTV antes de enviarse.
4. El rate limit no debe excederse; si se excede, la notificación se encola para después.
5. Los reintentos deben seguir la política configurada (max_intentos, backoff).
6. El tracking de entregas debe registrarse incluso para notificaciones fallidas.
7. Las notificaciones de emergencia tienen prioridad sobre todas las demás.
8. El contenido debe renderizarse desde template válido con todas las variables requeridas.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: NOTIFY Engine API
  description: Motor de Notificaciones Multi-Canal con PQC, ZKP y AIOps
  version: 2.0.0

paths:
  /api/v2/notificaciones:
    post:
      summary: Crear y enviar notificación multi-canal
      operationId: crearNotificacion
      tags: [Notificaciones]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearNotificacionDTO'
      responses:
        '201':
          description: Notificación creada y encolada para envío
        '400':
          description: Error de validación (sin consentimiento, rate limit excedido)

  /api/v2/notificaciones/{id}/estado:
    get:
      summary: Consultar estado y tracking de notificación
      operationId: consultarEstado
      tags: [Notificaciones]
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Estado actual con métricas de tracking

  /api/v2/templates:
    post:
      summary: Crear o actualizar template de notificación
      operationId: crearTemplate
      tags: [Templates]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearTemplateDTO'
      responses:
        '201':
          description: Template creado con versionado

  /api/v2/preferencias/{usuario_id}:
    get:
      summary: Consultar preferencias de comunicación de usuario
      operationId: consultarPreferencias
      tags: [Preferencias]
      parameters:
        - name: usuario_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Preferencias del usuario con consentimientos

  /api/v2/preferencias/{usuario_id}:
    patch:
      summary: Actualizar preferencias de comunicación
      operationId: actualizarPreferencias
      tags: [Preferencias]
      parameters:
        - name: usuario_id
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
              $ref: '#/components/schemas/ActualizarPreferenciasDTO'
      responses:
        '200':
          description: Preferencias actualizadas

  /api/v2/campanas:
    post:
      summary: Crear y programar campaña de comunicación
      operationId: crearCampana
      tags: [Campañas]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CrearCampanaDTO'
      responses:
        '201':
          description: Campaña creada y programada

  /api/v2/webhooks:
    post:
      summary: Configurar webhook para notificaciones externas
      operationId: configurarWebhook
      tags: [Webhooks]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ConfigurarWebhookDTO'
      responses:
        '201':
          description: Webhook configurado con firma PQC

  /api/v2/notificaciones-legales/{id}/verificar:
    post:
      summary: Verificar autenticidad de notificación legal con ZKP
      operationId: verificarNotificacionLegal
      tags: [Legales]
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
              $ref: '#/components/schemas/VerificarLegalDTO'
      responses:
        '200':
          description: Notificación verificada con ZKP

components:
  schemas:
    CrearNotificacionDTO:
      type: object
      required: [tipo, canal, destinatario_tipo, destinatario_id, template_id]
      properties:
        tipo:
          type: string
          enum: [Transaccional, Marketing, Legal, Emergencia, Sistema]
        canal:
          type: string
          enum: [Email, SMS, Push, WhatsApp, InApp, Webhook]
        destinatario_tipo:
          type: string
          enum: [Actor, Equino, Grupo]
        destinatario_id:
          type: string
          format: uuid
        template_id:
          type: string
          format: uuid
        variables:
          type: object
          description: "Variables para renderizar template"
        prioridad:
          type: string
          enum: [Baja, Normal, Alta, Critica]
          default: Normal
        metadata:
          type: object
        es_legal:
          type: boolean
          description: "Requiere firma PQC + LTV"
        zkp_privacy:
          type: boolean
          description: "Aplicar ZKP para privacidad"

    CrearTemplateDTO:
      type: object
      required: [nombre, tipo, lenguaje, contenido]
      properties:
        nombre:
          type: string
        tipo:
          type: string
          enum: [Email, SMS, Push, WhatsApp, InApp]
        lenguaje:
          type: string
          enum: [Handlebars, Liquid, Custom]
        contenido:
          type: string
        variables_requeridas:
          type: array
          items:
            type: object
        pruebas_ab:
          type: array
          items:
            type: object
            description: "Variantes para A/B testing"

    ActualizarPreferenciasDTO:
      type: object
      required: [preferencias]
      properties:
        preferencias:
          type: array
          items:
            type: object
            properties:
              canal:
                type: string
              tipo_notificacion:
                type: string
              frecuencia:
                type: string
              consentimiento:
                type: boolean
        zkp_consentimiento:
          type: string
          description: "ZKP proof de consentimiento"

    CrearCampanaDTO:
      type: object
      required: [nombre, tipo, segmentacion, templates, canales]
      properties:
        nombre:
          type: string
        descripcion:
          type: string
        tipo:
          type: string
          enum: [Marketing, Informativa, Emergencia]
        segmentacion:
          type: object
          description: "Criterios de audiencia"
        templates:
          type: array
          items:
            type: string
            format: uuid
        canales:
          type: array
          items:
            type: string
        fecha_programada:
          type: string
          format: date-time
        ab_testing:
          type: boolean

    ConfigurarWebhookDTO:
      type: object
      required: [nombre, url, metodo, eventos_suscritos]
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
        eventos_suscritos:
          type: array
          items:
            type: string
        retry_policy:
          type: object
          properties:
            max_intentos:
              type: integer
            backoff_multiplier:
              type: number

    VerificarLegalDTO:
      type: object
      required: [zkp_proof]
      properties:
        zkp_proof:
          type: string
          description: "Zero-Knowledge Proof de autenticidad"
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **NotificacionCreada** | `{notificacion_id, tipo, canal, destinatario, template_id}` | Notificación creada y encolada | KIZUSHI, Tracking | SHA-512 + ML-DSA |
| **NotificacionEnviada** | `{notificacion_id, canal, proveedor_ref, timestamp}` | Notificación enviada a proveedor | KIZUSHI, Tracking | SHA-512 + ML-DSA |
| **NotificacionEntregada** | `{notificacion_id, timestamp, metadata}` | Confirmación de entrega del proveedor | KIZUSHI, Tracking, AI (optimización) | SHA-512 + ML-DSA |
| **NotificacionAbierta** | `{notificacion_id, timestamp, ip, user_agent, ubicacion}` | Usuario abre email/click push | KIZUSHI, Tracking, AI (engagement) | SHA-512 + ML-DSA |
| **NotificacionClickada** | `{notificacion_id, url, timestamp, metadata}` | Usuario hace click en link | KIZUSHI, Tracking, AI (conversión) | SHA-512 + ML-DSA |
| **NotificacionFallida** | `{notificacion_id, error_code, error_message, intento}` | Fallo de entrega tras reintentos | KIZUSHI, DLQ, NOTIFY (retry) | SHA-512 + ML-DSA |
| **NotificacionLegalFirmada** | `{notificacion_id, firma_pqc, ltv_archive_ref}` | Notificación legal firmada con PQC + LTV | KIZUSHI, WORM | SHA-512 + ML-DSA + LTV |
| **PreferenciasActualizadas** | `{usuario_id, preferencias, zkp_consentimiento}` | Usuario actualiza preferencias | KIZUSHI, HITO (sincronizar consentimientos) | SHA-512 + ML-DSA |
| **CampanaIniciada** | `{campana_id, nombre, audiencia_count, canales}` | Campaña comienza envío | KIZUSHI, Tracking, AI (monitoreo) | SHA-512 + ML-DSA |
| **CampanaCompletada** | `{campana_id, metricas_finales, ab_ganador}` | Campaña finalizada | KIZUSHI, OMOTE (reportes) | SHA-512 + ML-DSA |
| **RateLimitExcedido** | `{tipo, identificador, limite, usados}` | Rate limit excedido | NOTIFY (throttling), KIZUSHI | SHA-512 + ML-DSA |
| **WebhookDisparado** | `{webhook_id, evento, url, respuesta_status}` | Webhook ejecutado | KIZUSHI, TSUNAGU (monitoreo) | SHA-512 + ML-DSA |
| **WebhookFallido** | `{webhook_id, error, reintentos}` | Webhook falló tras retries | KIZUSHI, NOTIFY (alerta) | SHA-512 + ML-DSA |
| **OptimizacionMLAplicada** | `{notificacion_id, canal_recomendado, horario, confianza}` | AIOps optimiza envío | KIZUSHI, AI (feedback loop) | SHA-512 + ML-DSA |
| **EmergencyBroadcastActivado** | `{broadcast_id, tipo_emergencia, audiencia_count, canales}` | Broadcast de emergencia activado | KIZUSHI, KIDŌ, todos los usuarios | SHA-512 + ML-DSA |
| **ComplianceVerificado** | `{notificacion_id, regulacion, cumplido, evidencia}` | Compliance verificado antes de envío | KIZUSHI, Compliance Engine | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml NOTIFY_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor NOTIFY v2.0

actor "Motor de Dominio\n(ej: MATCH)" as Motor
participant "NOTIFY Service" as NOTIFY
participant "Template Engine\n(ML Personalization)" as Template
participant "Preference Center" as Preferences
participant "AIOps\n(Optimization)" as AIOps
participant "Compliance Engine" as Compliance
participant "Channel Adapter\n(Email/SMS/Push)" as Channel
participant "Crypto Module\n(PQC + LTV)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Tracking Service" as Tracking

Motor -> NOTIFY : 1. POST /notificaciones\n(CrearNotificacionDTO)
NOTIFY -> Preferences : 2. Consulta preferencias\ny consentimiento
Preferences --> NOTIFY : 3. Consentimiento válido\n(canal permitido)
NOTIFY -> Compliance : 4. Verifica compliance\n(GDPR, CAN-SPAM)
Compliance --> NOTIFY : 5. Compliance OK
NOTIFY -> AIOps : 6. Solicita optimización\n(mejor canal/horario)
AIOps --> NOTIFY : 7. Recomendación:\nEmail a las 10am
NOTIFY -> Template : 8. Renderiza template\ncon variables + ML
Template --> NOTIFY : 9. Contenido personalizado
NOTIFY -> Crypto : 10. Firma notificación\n(si es legal: PQC + LTV)
Crypto --> NOTIFY : 11. Firma híbrida PQC
NOTIFY -> Channel : 12. Envía vía canal\noptimizado (Email)
Channel --> NOTIFY : 13. Enviado\n(provider_ref: xyz)
NOTIFY -> KIZUSHI : 14. Persiste evento\n(NotificacionEnviada)
KIZUSHI -> KIZUSHI : 15. Sella con hash\n(SHA-512 + WORM)
NOTIFY -> Tracking : 16. Inicia tracking\n(entrega, apertura)
NOTIFY --> Motor : 17. Response 201\n(notificacion_id + estado)

note right of Channel
  Si falla: retry con\nbackoff exponencial.
  Tras max_intentos:\nDLQ + alerta.
end note

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados de una Notificación

```plantuml
@startuml NOTIFY_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Ciclo de Vida de Notificación (NOTIFY) v2.0

[*] --> Creada : "Notificación creada\n(template renderizado)"

Creada --> Validando : "Validación de consentimiento\ny compliance"
Validando --> Cancelada : "Sin consentimiento\no compliance fallido"
Validando --> EnCola : "Validación exitosa\n(rate limit OK)"

EnCola --> Enviando : "Turno de envío\n(canál seleccionado)"
Enviando --> Enviada : "Proveedor confirma\naceptación"
Enviando --> Fallida : "Error de envío\n(retry programado)"

Fallida --> EnCola : "Reintentando\n(backoff exponencial)"
Fallida --> DLQ : "Max intentos alcanzados\n(dead letter queue)"

Enviada --> Entregada : "Proveedor confirma\nentrega al destinatario"
Enviada --> Rebotada : "Email rebota\n(bounce hard/soft)"

Entregada --> Abierta : "Usuario abre\nemail/push notification"
Entregada --> Clicked : "Usuario hace click\nen link"
Entregada --> Expirada : "Tiempo sin interacción\n(7 días)"

Abierta --> Archivada : "Notificación completada\n(tracking finalizado)"
Clicked --> Archivada : "Notificación completada\n(conversión registrada)"
Expirada --> Archivada : "Notificación archivada\n(sin interacción)"
Rebotada --> Archivada : "Notificación archivada\n(bounce registrado)"
DLQ --> Archivada : "Notificación archivada\n(fallo permanente)"
Cancelada --> Archivada : "Notificación archivada\n(cancelada antes de envío)"

Archivada --> [*] : "Notificación archivada\n(WORM si legal)"

note right of Creada
  Template renderizado
  con variables contextuales
  y personalización ML
end note

note right of Validando
  Consentimiento verificado
  Compliance check
  (GDPR, CAN-SPAM, TCPA)
end note

note right of Enviando
  Canal optimizado por AIOps
  Rate limiting aplicado
  Priority queue si emergencia
end note

note right of Enviada
  Proveedor acepta
  Tracking iniciado
  (entrega, apertura, click)
end note

note right of Archivada
  WORM storage si legal
  Audit trail completo
  Retención según política
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **Creada** | Validando | NotificacionCreada | Template válido, destinatario válido, variables completas | Ed25519 + ML-DSA |
| **Validando** | EnCola | ValidacionExitosa | Consentimiento válido, compliance OK, rate limit disponible | Ed25519 + ML-DSA |
| **Validando** | Cancelada | ValidacionFallida | Sin consentimiento o compliance fallido | Ed25519 + ML-DSA |
| **EnCola** | Enviando | TurnoEnvio | Rate limit no excedido, canal disponible, prioridad evaluada | Ed25519 + ML-DSA |
| **Enviando** | Enviada | EnvioExitoso | Proveedor confirma aceptación (200/202) | Ed25519 + ML-DSA |
| **Enviando** | Fallida | EnvioFallido | Error de proveedor (4xx/5xx/timeout) | Ed25519 + ML-DSA |
| **Fallida** | EnCola | Reintentar | Intentos < max_intentos, backoff calculado | Ed25519 + ML-DSA |
| **Fallida** | DLQ | MaxIntentosAlcanzados | Intentos >= max_intentos | Ed25519 + ML-DSA |
| **Enviada** | Entregada | EntregaConfirmada | Webhook de proveedor confirma entrega | Ed25519 + ML-DSA |
| **Enviada** | Rebotada | BounceDetectado | Webhook de proveedor indica bounce | Ed25519 + ML-DSA |
| **Entregada** | Abierta | AperturaDetectada | Pixel tracking o push notification opened | Ed25519 + ML-DSA |
| **Entregada** | Clicked | ClickDetectado | Link clicked con tracking parameters | Ed25519 + ML-DSA |
| **Entregada** | Expirada | TiempoSinInteraccion | 7 días sin apertura ni click | Ed25519 + ML-DSA |
| **Abierta** | Archivada | TrackingFinalizado | Todos los eventos de tracking procesados | Ed25519 + ML-DSA (+ LTV si legal) |
| **Clicked** | Archivada | ConversionRegistrada | Click registrado y atribuido | Ed25519 + ML-DSA (+ LTV si legal) |
| **Expirada** | Archivada | RetencionAplicada | Política de retención aplicada | Ed25519 + ML-DSA |
| **Rebotada** | Archivada | BounceRegistrado | Bounce type registrado (hard/soft) | Ed25519 + ML-DSA |
| **DLQ** | Archivada | FalloPermanente | Notificación marcada como fallo permanente | Ed25519 + ML-DSA |
| **Cancelada** | Archivada | CancelacionRegistrada | Motivo de cancelación documentado | Ed25519 + ML-DSA |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición Validando -> EnCola con compliance y consentimiento
interface TransicionEnColaContext {
  notificacion: {
    id: UUID;
    tipo: 'Transaccional' | 'Marketing' | 'Legal' | 'Emergencia' | 'Sistema';
    canal: 'Email' | 'SMS' | 'Push' | 'WhatsApp' | 'InApp' | 'Webhook';
    destinatario_id: UUID;
    tenant_id: UUID;
    es_legal: boolean;
  };
  consentimiento: {
    otorgado: boolean;
    canal_permitido: boolean;
    tipo_permitido: boolean;
    fecha_consentimiento: datetime;
    version: string;
    zkp_proof?: string;
  };
  compliance: {
    gdpr_compliant: boolean;
    can_spam_compliant: boolean;
    tcpa_compliant: boolean;
    unsubscribe_link: boolean; // Para marketing
    sender_identification: boolean; // Para marketing
  };
  rateLimit: {
    disponible: boolean;
    limite: number;
    usados: number;
    reset_at: datetime;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
    ltv_enabled: boolean;
  };
}

function puedeEncolarNotificacion(notificacion: Notificacion, contexto: TransicionEnColaContext): boolean {
  // Guarda 1: Para marketing, consentimiento debe estar otorgado
  if (notificacion.tipo === 'Marketing' && !contexto.consentimiento.otorgado) {
    return false;
  }
  
  // Guarda 2: Canal debe estar permitido en preferencias
  if (!contexto.consentimiento.canal_permitido) {
    return false;
  }
  
  // Guarda 3: Tipo de notificación debe estar permitido
  if (!contexto.consentimiento.tipo_permitido) {
    return false;
  }
  
  // Guarda 4: Compliance GDPR debe estar verificado
  if (!contexto.compliance.gdpr_compliant) {
    return false;
  }
  
  // Guarda 5: Para marketing, CAN-SPAM debe cumplirse (unsubscribe + sender ID)
  if (notificacion.tipo === 'Marketing') {
    if (!contexto.compliance.can_spam_compliant) {
      return false;
    }
    if (!contexto.compliance.unsubscribe_link) {
      return false;
    }
    if (!contexto.compliance.sender_identification) {
      return false;
    }
  }
  
  // Guarda 6: Rate limit debe estar disponible
  if (!contexto.rateLimit.disponible) {
    return false; // Se encolará para después
  }
  
  // Guarda 7: Si es notificación legal, debe tener firma PQC + LTV
  if (notificacion.es_legal) {
    if (!contexto.firmaPQC?.clasica || !contexto.firmaPQC?.pqc) {
      return false;
    }
    if (!contexto.firmaPQC?.ltv_enabled) {
      return false; // LTV obligatorio para notificaciones legales
    }
  }
  
  return true;
}
```

---

## 6. Integración con SHUGO IAM

### 6.1. Modelo de Integración

```plantuml
@startuml NOTIFY_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración NOTIFY ↔ SHUGO IAM v2.0

package "HAYATE - NOTIFY Engine" {
    rectangle "NOTIFY Service" as NOTIFY
    rectangle "Notificacion Aggregate" as Notificacion
    rectangle "Preference Center" as Preferences
    rectangle "ZKP Module\n(Privacidad)" as ZKP
    rectangle "Crypto Module\n(PQC + LTV)" as Crypto
    rectangle "Channel Adapters\n(Email, SMS, Push, etc.)" as Channels
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación para APIs de gestión
NOTIFY --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> NOTIFY : "2. Token válido + claims"

' Flujo de autorización para gestión de notificaciones
NOTIFY --> TORII : "3. Evalúa permiso\n(ej: 'notificacion:enviar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: remitente → destinatario)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> NOTIFY : "6. Decisión de acceso"

' Flujo de consulta de identidad para envío
NOTIFY --> KAGAMI : "7. Consulta datos\ndel destinatario"
KAGAMI --> NOTIFY : "8. Email, teléfono,\ndevice tokens"

' Flujo de ZKP para notificaciones sensibles
NOTIFY --> ZKP : "9. Genera ZKP\npara notificación sensible"
ZKP --> ZKP : "10. Prueba autenticidad\nsin revelar contenido"
ZKP --> NOTIFY : "11. ZKP válido"

' Flujo de firma PQC + LTV para notificaciones legales
NOTIFY --> Crypto : "12. Solicita firma\npara notificación legal"
Crypto --> Crypto : "13. Firma con\nEd25519 + ML-DSA\n+ LTV archive"
Crypto --> NOTIFY : "14. Firma híbrida con LTV"

' Flujo de envío multi-canal
NOTIFY --> Channels : "15. Envía vía canales\nseleccionados"
Channels --> NOTIFY : "16. Confirmaciones\nde entrega"

' Registro de eventos en KIZUSHI
NOTIFY --> KIZUSHI : "17. Log de notificación\n(envío, entrega, apertura)"
KIZUSHI --> KIZUSHI : "18. Sella con hash\n(SHA-512 + WORM)"

@enduml
```

### 6.2. Roles y Permisos en NOTIFY

| Rol SHUGO | Permisos en NOTIFY | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Admin_Comunicaciones** | CRUD completo de templates, campañas, webhooks | Global | OIDC + ReBAC |
| **Marketing_Manager** | Creación y gestión de campañas de marketing | Tenant propio | OIDC + ABAC |
| **Compliance_Officer** | Auditoría de compliance, aprobación de campañas legales | Global | OIDC + WORM |
| **Desarrollador** | Configuración de webhooks, templates técnicos | Tenant propio | OIDC + ABAC |
| **Usuario_Final** | Gestión de propias preferencias de comunicación | Solo preferencias propias | OIDC + ZKP |
| **Sistema_Motores** | Envío de notificaciones transaccionales y legales | Service Account | OIDC + Service Account |
| **Auditor_Externo** | Lectura de logs de notificaciones y compliance | Global | OIDC + WORM |
| **Regulador** | Lectura de notificaciones legales y audit trail | Global (regulatorio) | OIDC + ABAC |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.notificaciones:enviar`, `hayate.templates:gestionar`, `hayate.campanas:crear`, `hayate.webhooks:configurar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `remitente:tipo:id → destinatario:tipo:id` con relación `puede_notificar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `tipo_notificacion != 'Legal' OR rol == 'Compliance_Officer'`

**Preference Center:**
- Sincronización con HITO: Cambios en consentimientos legales se reflejan en preferencias de comunicación
- Granularidad: Por canal, tipo de notificación, frecuencia y horario
- ZKP: Usuarios pueden probar consentimiento sin revelar detalles específicos
- Portabilidad: Exportación de preferencias en formato estándar (JSON)

**Channel Adapters:**
- Email: SendGrid, AWS SES, Mailgun (SMTP fallback)
- SMS: Twilio, AWS SNS, Vonage
- Push: Firebase Cloud Messaging, Apple Push Notification Service
- WhatsApp: WhatsApp Business API (Meta)
- In-App: WebSocket connections, Service Workers
- Webhooks: HTTP POST con firma PQC, retry con backoff

**Compliance Engine:**
- GDPR: Consentimiento explícito, derecho al olvido, portabilidad
- CAN-SPAM: Unsubscribe link, sender identification, physical address
- TCPA: Consentimiento para SMS, opt-out mechanism
- CCPA: Opt-out de venta de datos, disclosure de recopilación
- Audit: Todos los checks de compliance registrados en KIZUSHI

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Envío de Notificaciones** | Horizontal scaling + colas distribuidas | RabbitMQ/Kafka, auto-scaling de workers |
| **Template Rendering** | Cache de templates + rendering distribuido | Redis cache, worker pools |
| **Tracking de Eventos** | Stream processing + time series DB | Apache Kafka, InfluxDB |
| **Rate Limiting** | Distributed rate limiting | Redis cluster, token bucket algorithm |
| **AIOps Optimization** | Model serving escalable | TensorFlow Serving, batch predictions |
| **Webhooks** | Async processing + DLQ | Message queues, dead letter queues |
| **Campaign Management** | Batch processing + segmentation | Apache Spark, segmentación en paralelo |
| **Observabilidad** | Distributed tracing + metrics | OpenTelemetry, Prometheus, Grafana |
| **Edge Computing** | Local queue + sync cuando hay conectividad | KIDŌ integration, offline-first |
| **ZKP Generation** | Off-chain computation | Generación en cliente, verificación en servidor |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (creación de notificación)** | < 100ms | Application metrics |
| **Latencia p95 (template rendering)** | < 50ms | Template engine metrics |
| **Latencia p95 (envío a proveedor)** | < 500ms | Channel adapter metrics |
| **Latencia p95 (firma PQC + LTV)** | < 100ms | Crypto metrics |
| **Latencia p95 (ZKP verification)** | < 500ms | ZKP metrics |
| **Throughput (notificaciones/segundo)** | 10,000 notificaciones/s | Load testing (k6) |
| **Throughput (emails/hora)** | 1,000,000 emails/hora | Provider metrics |
| **Throughput (SMS/hora)** | 100,000 SMS/hora | Provider metrics |
| **Throughput (push/hora)** | 5,000,000 push/hora | FCM/APNS metrics |
| **Disponibilidad** | 99.99% uptime | Uptime monitoring |
| **Tracking latency** | < 1s desde evento a registro | Tracking metrics |
| **AIOps prediction time** | < 100ms por predicción | ML metrics |
| **Cache hit rate** | > 85% para templates frecuentes | Cache metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Notificaciones/día** | 1,000,000 | 50,000,000 | Capacidad de proveedores |
| **Emails/día** | 500,000 | 25,000,000 | Límites de SendGrid/SES |
| **SMS/día** | 100,000 | 5,000,000 | Costo y límites de Twilio |
| **Push notifications/día** | 2,000,000 | 100,000,000 | FCM/APNS límites |
| **Templates activos** | 1,000 | 50,000 | Gestión de versiones |
| **Campañas activas** | 100 | 5,000 | Capacidad de gestión |
| **Webhooks activos** | 500 | 25,000 | Capacidad de delivery |
| **Usuarios con preferencias** | 1,000,000 | 50,000,000 | Storage de preferencias |
| **Tracking events/día** | 10,000,000 | 500,000,000 | Storage y procesamiento |
| **Rate limit (notificaciones/min)** | 10,000 | 500,000 | Prevención de abuso |

---

## 8. ADRs del Motor

### 8.1. ADR-NOT-001: Multi-Channel Orchestration con Fallback Inteligente

- **Estado**: Aceptado
- **Contexto**: Los usuarios tienen diferentes preferencias de canal y los canales pueden fallar; se necesita orquestación inteligente con fallback
- **Decisión**: Implementar orquestación multi-canal con ML para selección de canal óptimo y fallback automático a canal alternativo si el primario falla
- **Consecuencias**:
  - ✅ Mayor tasa de entrega y engagement
  - ✅ Resiliencia ante fallos de canales específicos
  - ✅ Experiencia de usuario personalizada
  - ⚠️ Complejidad de lógica de fallback
  - ⚠️ Costo de múltiples proveedores de canales
  - ⚠️ Tracking unificado de múltiples canales

### 8.2. ADR-NOT-002: Template Engine con Personalización ML

- **Estado**: Aceptado
- **Contexto**: Las notificaciones genéricas tienen baja tasa de engagement; se necesita personalización inteligente
- **Decisión**: Implementar template engine con variables dinámicas y personalización ML basada en historial de engagement del usuario
- **Consecuencias**:
  - ✅ Mayor relevancia y engagement de notificaciones
  - ✅ A/B testing automatizado de variantes
  - ✅ Aprendizaje continuo de preferencias
  - ⚠️ Complejidad de modelo ML de personalización
  - ⚠️ Requiere dataset de engagement histórico
  - ⚠️ Privacidad de datos de comportamiento (mitigado con ZKP)

### 8.3. ADR-NOT-003: Zero-Knowledge Proofs para Notificaciones Sensibles

- **Estado**: Aceptado
- **Contexto**: Algunas notificaciones contienen información sensible (legal, médica, financiera) que no debe exponerse en logs o tracking
- **Decisión**: Implementar ZKP (zk-STARKs) para notificaciones sensibles, permitiendo verificación de autenticidad sin revelar contenido
- **Consecuencias**:
  - ✅ Privacidad absoluta de notificaciones sensibles
  - ✅ Verificación criptográfica sin exposición
  - ✅ Cumplimiento de GDPR/privacidad por diseño
  - ⚠️ Complejidad criptográfica muy alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 8.4. ADR-NOT-004: AIOps para Optimización de Tiempos de Envío

- **Estado**: Aceptado
- **Contexto**: El timing de notificaciones impacta significativamente en engagement; enviar en el momento equivocado reduce efectividad
- **Decisión**: Implementar AIOps con ML para predecir mejor canal, horario y contenido para cada usuario basado en historial de engagement
- **Consecuencias**:
  - ✅ Mayor tasa de apertura y conversión
  - ✅ Reducción de fatiga de notificaciones
  - ✅ Optimización automática continua
  - ⚠️ Requiere modelo ML entrenado con datos históricos
  - ⚠️ Cold start para usuarios nuevos
  - ⚠️ Privacidad de datos de comportamiento

### 8.5. ADR-NOT-005: Rate Limiting Adaptativo con ML

- **Estado**: Aceptado
- **Contexto**: El rate limiting estático puede ser demasiado restrictivo o permisivo; se necesita adaptabilidad según contexto
- **Decisión**: Implementar rate limiting adaptativo con ML que ajusta límites según tipo de notificación, historial de usuario, y carga del sistema
- **Consecuencias**:
  - ✅ Prevención de spam y fatiga de usuarios
  - ✅ Optimización de costos de proveedores
  - ✅ Flexibilidad para notificaciones críticas
  - ⚠️ Complejidad de modelo ML de rate limiting
  - ⚠️ Posibles falsos positivos (bloquear notificaciones legítimas)
  - ⚠️ Requiere monitoreo continuo de métricas

### 8.6. ADR-NOT-006: Edge Computing para Notificaciones Offline

- **Estado**: Aceptado
- **Contexto**: Los usuarios en campo (rescatistas, veterinarios) pueden estar sin conectividad; las notificaciones críticas no pueden esperar
- **Decisión**: Implementar edge computing con cola local en dispositivo (KIDŌ) y sincronización cuando hay conectividad
- **Consecuencias**:
  - ✅ Notificaciones críticas entregadas incluso offline
  - ✅ Sincronización automática al reconectar
  - ✅ Integración con KIDŌ para offline-first
  - ⚠️ Complejidad de sincronización de estado
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Conflictos de timing (notificación expirada)

### 8.7. ADR-NOT-007: Notificaciones Legales con Firma PQC + LTV para Validez 20+ Años

- **Estado**: Aceptado
- **Contexto**: Las notificaciones legales (sentencias, certificados, contratos) deben mantener validez criptográfica por 20+ años
- **Decisión**: Firmar notificaciones legales con firma híbrida PQC (Ed25519 + ML-DSA) y Long-Term Validation (LTV RFC 3126)
- **Consecuencias**:
  - ✅ Validez legal garantizada por 20+ años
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
| **HITO Engine Architecture** | `00_Global/B_Arquitectura/HITO_Engine_Architecture.md` | Gestión de consentimientos |
| **OMOTE Engine Architecture** | `00_Global/B_Arquitectura/OMOTE_Engine_Architecture.md` | Campañas de marketing |
| **KIDŌ Engine Architecture** | `00_Global/B_Arquitectura/KIDO_Engine_Architecture.md` | Notificaciones offline |
| **KIZUSHI Engine Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | Audit trail de notificaciones |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |
| **HAYATE-SHUGO Integration Contract** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |

### 9.2. UCs del Motor NOTIFY

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **NOTIFY-01** | Enviar Notificación Multi-Canal | 🔴 Sí | Channel adapters, routing engine |
| **NOTIFY-02** | Gestionar Templates Dinámicos con ML | 🔴 Sí | Template engine, ML personalization |
| **NOTIFY-03** | Gestionar Preferencias de Usuario (Preference Center) | 🔴 Sí | Consent management, GDPR compliance |
| **NOTIFY-04** | Aplicar Rate Limiting y Throttling Adaptativo | 🔴 Sí | ML prediction, adaptive throttling |
| **NOTIFY-05** | Reintentar Envíos con Backoff Exponencial | 🔴 Sí | Exponential backoff, DLQ |
| **NOTIFY-06** | Trackear Entregas, Aperturas y Clicks | 🔴 Sí | Webhooks, real-time analytics |
| **NOTIFY-07** | Firmar Notificaciones Legales con PQC + LTV | 🔴 Sí | PQC, LTV, WORM |
| **NOTIFY-08** | Proteger Notificaciones Sensibles con ZKP | 🔴 Sí | zk-STARKs, encryption |
| **NOTIFY-09** | Optimizar Envíos con AIOps | 🟡 Fase 2 | ML optimization, A/B testing |
| **NOTIFY-10** | Enviar Notificaciones Offline (Edge Computing) | 🟡 Fase 2 | KIDŌ integration, local queue |
| **NOTIFY-11** | Gestionar Webhooks para Integraciones | 🔴 Sí | Webhook management, signature verification |
| **NOTIFY-12** | Crear y Ejecutar Campañas de Comunicación | 🟡 Fase 2 | Campaign management, segmentation |
| **NOTIFY-13** | Activar Broadcast de Emergencia | 🔴 Sí | Priority queue, multi-channel blast |
| **NOTIFY-14** | Verificar Compliance Automático (GDPR, CAN-SPAM, TCPA) | 🔴 Sí | Compliance engine, audit trail |
| **NOTIFY-15** | Archivar Notificaciones Históricas con Búsqueda | 🟡 Fase 2 | WORM storage, search engine |

### 9.3. Motores Relacionados

| Motor | Relación con NOTIFY | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **SHUGO IAM** | Proporciona identidad y canales de usuarios | API REST (GET /usuarios/{id}/canales) | OIDC, DIDs |
| **HITO** | Proporciona consentimientos legales de comunicación | Event (ConsentimientoActualizado) | ZKP, GDPR |
| **OMOTE** | Solicita campañas de marketing y segmentación | API REST (POST /campanas) | ML segmentation |
| **KIDŌ** | Recibe notificaciones para entrega offline | Event (NotificacionOffline) | Edge computing, local queue |
| **KIZUSHI** | Registra audit trail de notificaciones | Event (NotificacionEnviada, Entregada, etc.) | WORM, PQC |
| **MATCH** | Solicita notificaciones de adopción | API REST (POST /notificaciones) | Templates, tracking |
| **HOUSHI** | Solicita notificaciones legales con PQC | API REST (POST /notificaciones-legales) | PQC, LTV, ZKP |
| **MEMORIA** | Solicita notificaciones sensibles con ZKP | API REST (POST /notificaciones-sensibles) | ZKP, encryption |
| **VITA** | Solicita notificaciones clínicas | API REST (POST /notificaciones) | Templates, tracking |
| **TENPO** | Solicita notificaciones de instalaciones | API REST (POST /notificaciones) | Templates, tracking |
| **Todos los Motores** | Solicitan notificaciones transaccionales | API REST (POST /notificaciones) | Multi-channel, tracking |
| **AI Platform** | Proporciona modelos de optimización | gRPC / Event-driven | ML optimization |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor NOTIFY |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Zero-Knowledge Proofs (zk-STARKs) para privacidad de notificaciones sensibles, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV) para notificaciones legales, AIOps con ML para optimización de tiempos de envío, Edge Computing para notificaciones offline (integración KIDŌ), Template Engine con personalización ML y A/B testing, Rate Limiting adaptativo con ML, Preference Center granular con consentimiento GDPR/CCPA, Compliance Engine nativo (GDPR, CAN-SPAM, TCPA, CCPA), Webhooks con firma PQC, Campaign Management con segmentación, Emergency Broadcast con priority queue, Archivo histórico con WORM + search. Actualización de API a v2, nuevos eventos de dominio (16 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`00_Global/B_Arquitectura/NOTIFY_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`00_Global/G_Gobierno_Documental/03_Business_Rules_Catalog.md`)
- **Anexo C:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo D:** Estándares criptográficos y LTV (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo E:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo F:** GDPR Compliance Guidelines (`https://gdpr.eu/`)
- **Anexo G:** CAN-SPAM Act Requirements (`https://www.ftc.gov/tips-advice/business-center/guidance/can-spam-act-compliance-guide-business`)
- **Anexo H:** TCPA Regulations (`https://www.fcc.gov/consumers/guides/telephone-consumer-protection-act-tcpa`)
- **Anexo I:** RFC 3126 - Long-Term Validation (`https://tools.ietf.org/html/rfc3126`)

---

<div align="center">
<i>NOTIFY — "Notificaciones y Comunicaciones" — El sistema de mensajería centralizado de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>