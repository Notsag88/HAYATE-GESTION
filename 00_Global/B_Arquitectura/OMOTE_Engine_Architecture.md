# OMOTE Engine Architecture — Motor de Portal Público, Transparencia y Financiación

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** OMOTE (表) — Superficie / Cara Pública  
> **EPIC:** 13_EPIC_Portal_Publico_Transparencia_y_Financiacion  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, CMOs, CISOs, auditores de PCI-DSS y de compliance de privacidad  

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

### 1.1. ¿Qué es el Motor OMOTE?

**OMOTE (表)** es el motor de **Portal Público, Transparencia y Financiación** de HAYATE. Es la **cara pública y el motor de crecimiento** del ecosistema, conectando el trabajo interno de los santuarios con la sociedad, los donantes, los adoptantes y los organismos de control. OMOTE gestiona la publicación segura de información, la recaudación de fondos con cumplimiento PCI-DSS, la relación con donantes (CRM), la transparencia verificable y la gestión de contenidos. Incorpora tecnologías de vanguardia como **Publication Firewall para sanitización automática de datos sensibles**, **Zero-Knowledge Proofs (ZKP) para transparencia financiera sin exponer PII de donantes**, **Anti-Scraping inteligente**, **firmas híbridas PQC + LTV para certificados fiscales**, **CMS con gestión granular de consentimientos (GDPR/CCPA)**, **Graceful Degradation para picos virales** y **CDN/Edge Computing para performance global**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Publication Firewall** | Sanitización automática de datos sensibles antes de publicar (ubicación, historial médico, denunciantes) | 🔴 Crítica | NLP, PII detection, ZKP |
| **Catálogo Público Anti-Scraping** | Perfiles de equinos aptos con protección contra extracción masiva | 🔴 Crítica | Rate limiting, CAPTCHA, Token rotation |
| **CMS con Workflow Editorial y Consentimiento** | Gestión de historias, blog, con versionado y consentimiento de uso de imagen | 🔴 Crítica | CMS headless, GDPR consent |
| **Procesamiento de Donaciones (PCI-DSS)** | Donaciones puntuales y recurrentes con idempotencia y cumplimiento PCI | 🔴 Crítica | Payment Gateways, Idempotency keys |
| **CRM de Donantes con Tiering** | Segmentación, historial, beneficios, comunicación personalizada | 🔴 Crítica | Marketing automation, ML |
| **Certificados Fiscales con PQC + LTV** | Emisión automática de comprobantes con validez legal 20+ años | 🔴 Crítica | PQC, LTV, W3C VC |
| **Campañas de Crowdfunding con Metas** | Campañas específicas con progreso visual, countdown y matching gifts | 🔴 Crítica | Real-time updates, Smart Contracts |
| **Dashboard de Transparencia Verificable** | Métricas de impacto en tiempo real, verificadas criptográficamente por KIZUSHI | 🔴 Crítica | ZKP, KIZUSHI integration |
| **Portal de Autoservicio (Adoptantes/Padrinos)** | Seguimiento post-adopción, subida de fotos, gestión de apadrinamiento | 🔴 Crítica | Self-service UI, Publication Firewall |
| **Gestión de Comunicaciones (Double Opt-In)** | Newsletters, preferencias, automatización de flujos (bienvenida, impacto) | 🟡 Alta | Email marketing, Consent management |
| **SEO, Accesibilidad (WCAG 2.1 AA) e i18n** | Optimización para motores de búsqueda, accesibilidad universal, multi-idioma | 🔴 Crítica | Edge SEO, i18n frameworks |
| **Gestión de Picos Virales y Degradación Elegante** | Mantener operatividad crítica durante tráfico masivo inesperado | 🔴 Crítica | Circuit breakers, Feature flags, CDN |
| **Detección de Fraude y AML/KYB** | Screening de donantes y adoptantes para prevención de lavado de dinero | 🔴 Crítica | ML Fraud detection, APIs AML |
| **Conciliación con ERP y Ledger** | Sincronización de ingresos con contabilidad general | 🟡 Alta | ERP integration, Double-entry ledger |
| **Gestión de Eventos de Recaudación** | Inscripciones, pagos, aforo, seguimiento post-evento | 🟡 Alta | Ticketing, QR codes |
| **Marketplace de Servicios Ecuestres** | Conexión con veterinarios, seguros, transporte verificados | 🟢 Fase 3 | API Economy, ReBAC |

### 1.3. Principios de Diseño

1. **Privacidad por Diseño (Publication Firewall)**: Ningún dato sensible (ubicación de rescatados, identidad de denunciantes) se publica sin sanitización automática y validación.
2. **Transparencia Verificable, No Solo Declarativa**: Las métricas de impacto se firman criptográficamente por KIZUSHI; los donantes pueden verificar el uso de fondos con ZKP.
3. **Performance y Accesibilidad Universales**: WCAG 2.1 AA, Core Web Vitals optimizados, multi-idioma nativo.
4. **Resiliencia ante Viralidad**: El sistema degrada funcionalidades no críticas (animaciones, recomendaciones) antes de caer, manteniendo donaciones y adopciones operativas.
5. **Cumplimiento Financiero Estricto**: PCI-DSS, AML/KYB, idempotencia en pagos, conciliación automática.
6. **Consentimiento Granular y Revocable**: El usuario controla exactamente qué datos se usan para qué (comunicaciones, entrenamiento de IA, terceros).
7. **IA Responsable en Marketing**: Personalización sin manipulación; segmentación ética.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor OMOTE

**OMOTE es dueño de:**
- La capa de presentación pública y portales de autoservicio.
- El Publication Firewall y las reglas de sanitización de datos.
- El procesamiento de donaciones y la relación financiera con donantes (CRM).
- La generación de certificados fiscales y comprobantes.
- El CMS, las historias públicas y la gestión de consentimientos de marketing.
- El Dashboard de Transparencia (visualización de métricas verificadas).
- Las campañas de crowdfunding y eventos de recaudación.
- La protección anti-scraping y gestión de tráfico público.
- La conciliación financiera de ingresos (no de gastos operativos).

**OMOTE NO es dueño de:**
- La lógica de matching de adopción (→ MATCH).
- La generación y sellado de métricas de impacto (→ KIZUSHI).
- La identidad técnica y consentimientos legales base (→ HITO).
- La integración técnica con pasarelas de pago (→ TSUNAGU).
- El historial clínico o operativo del equino (→ VITA, RESCUE, etc.).
- Los expedientes legales o inhabilitados (→ HOUSHI).

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Perfil público de adopción vs. proceso de adopción** | MATCH (MAT-02) | **MATCH gestiona** la lógica, evaluación y contrato de adopción; **OMOTE publica** el perfil sanitizado y recibe la postulación inicial. Contrato: `PerfilPublicado` → `PostulacionIniciada`. |
| **Métricas de transparencia vs. generación de métricas** | KIZUSHI (KIZ-09) | **KIZUSHI genera y sella** criptográficamente las métricas; **OMOTE las visualiza** en el dashboard público con verificación ZKP. |
| **Identidad del donante vs. CRM de donantes** | HITO (HIT-11) | **HITO gestiona** la identidad base, consentimientos legales y KYC; **OMOTE gestiona** la relación comercial, tiering, historial de aportes y comunicaciones. |
| **Procesamiento de pagos vs. integración de pasarelas** | TSUNAGU (TSU-05) | **TSUNAGU integra** las APIs de MercadoPago/Stripe; **OMOTE gestiona** la experiencia de usuario, idempotencia, y el registro de la donación en el ledger. |
| **Historias de rescate vs. memoriales** | MEMORIA (MEM-11) | **MEMORIA gestiona** el memorial privado/semi-público con filtros estrictos; **OMOTE publica** historias de éxito con consentimiento explícito. |
| **Estadísticas públicas vs. reportes legales** | HOUSHI (HOU-15) | **HOUSHI genera** reportes del dominio legal; **OMOTE publica** estadísticas generales de impacto (equinos rescatados, adopciones) con Publication Firewall. |
| **Voluntariado público vs. gestión interna** | HITO (HIT-10) | **HITO gestiona** el voluntario interno (competencias, turnos); **OMOTE gestiona** la captación pública, formularios y marketing de voluntariado. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml OMOTE_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor OMOTE — HAYATE (疾風) v2.0

package "Motor OMOTE (Límites del Motor)" {
    rectangle "Publication Firewall\n(Sanitización PII + ZKP)" as Firewall
    rectangle "Catálogo Público\n(Anti-Scraping)" as Catalogo
    rectangle "CMS y Consentimientos\n(Workflow editorial)" as CMS
    rectangle "Procesamiento de Donaciones\n(PCI-DSS + Idempotencia)" as Donaciones
    rectangle "CRM de Donantes\n(Tiering + AML)" as CRM
    rectangle "Certificados Fiscales\n(PQC + LTV)" as Certificados
    rectangle "Campañas Crowdfunding\n(Metas + Matching)" as Campañas
    rectangle "Dashboard Transparencia\n(Métricas verificadas)" as Transparencia
    rectangle "Portales Autoservicio\n(Adoptantes/Padrinos)" as Autoservicio
    rectangle "Comunicaciones\n(Double Opt-In)" as Comunicaciones
    rectangle "Performance y Accesibilidad\n(SEO, WCAG, i18n, CDN)" as Performance
    rectangle "Gestión de Picos Virales\n(Graceful Degradation)" as Viralidad
}

package "Motores Externos (Fuera de OMOTE)" {
    rectangle "MATCH\n(Lógica de Adopción)" as MATCH
    rectangle "KIZUSHI\n(Métricas Selladas)" as KIZUSHI
    rectangle "HITO\n(Identidad y Consentimientos)" as HITO
    rectangle "TSUNAGU\n(Pasarelas de Pago)" as TSUNAGU
    rectangle "MEMORIA\n(Memoriales)" as MEMORIA
    rectangle "HOUSHI\n(Reportes Legales)" as HOUSHI
    rectangle "UMA\n(Datos del Equino)" as UMA
    rectangle "AI Platform\n(Fraud Detection)" as AI
}

' Relaciones
MATCH --> OMOTE : "Envía equinos aptos\npara publicación"
OMOTE --> MATCH : "Redirige postulaciones\naprobadas"
KIZUSHI --> OMOTE : "Envía métricas selladas\npara dashboard"
OMOTE --> KIZUSHI : "Solicita verificación ZKP\nde fondos"
HITO --> OMOTE : "Proporciona identidad\ny consentimientos base"
OMOTE --> HITO : "Actualiza preferencias\nde comunicación"
TSUNAGU --> OMOTE : "Confirma pagos\ny webhooks"
OMOTE --> TSUNAGU : "Inicia transacciones\nPCI-DSS"
MEMORIA --> OMOTE : "Envía historias\npara memorial público"
HOUSHI --> OMOTE : "Envía estadísticas\nlegales agregadas"
UMA --> OMOTE : "Proporciona datos\nbásicos del equino"
AI --> OMOTE : "Detecta fraude\nen donaciones"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml OMOTE_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor OMOTE (Portal Público y Financiación) v2.0

entity "PerfilPublicoEquino" as Perfil {
    * id: UUID
    --
    equino_id: UUID
    nombre_publico: string (seudónimo si es rescatado)
    historia_sanitizada: text (Publication Firewall)
    fotos_publicas: string[] (sin metadata EXIF sensible)
    aptitud: enum(Adopcion, Apadrinamiento, Visita)
    ubicacion_approx: string (Solo región, nunca coords exactas)
    estado: enum(Borrador, Publicado, Pausado, Adoptado)
    anti_scraping_token: string
    fecha_publicacion: datetime
}

entity "CampañaCrowdfunding" as Campaña {
    * id: UUID
    --
    titulo: string
    descripcion: text
    meta_monto: decimal
    moneda: string
    monto_recaudado: decimal
    fecha_inicio: datetime
    fecha_fin: datetime
    estado: enum(Borrador, Publicada, EnCurso, Exitosa, Fallida, Cerrada)
    donantes_unicos: integer
    matching_gift_activo: boolean
}

entity "Donacion" as Donacion {
    * id: UUID
    --
    donante_id: UUID
    campaña_id: UUID (opcional)
    equino_id: UUID (opcional, apadrinamiento)
    monto: decimal
    moneda: string
    tipo: enum(Puntual, Recurrente, Legado, Grant)
    estado: enum(Pendiente, Procesando, Exitosa, Fallida, Reembolsada)
    idempotency_key: string
    payment_gateway_ref: string
    fecha: datetime
    zkp_transparencia: string (proof de uso de fondos)
}

entity "DonanteCRM" as Donante {
    * id: UUID
    --
    actor_id: UUID (vinculación HITO)
    tier: enum(Bronce, Plata, Oro, Platino, Legacy)
    monto_total_historico: decimal
    ultima_donacion: datetime
    frecuencia_promedio: integer (días)
    canal_preferido: string
    aml_status: enum(Limpio, EnRevision, Bloqueado)
    consentimiento_marketing: boolean
}

entity "CertificadoFiscal" as Certificado {
    * id: UUID
    --
    donacion_id: UUID
    donante_id: UUID
    periodo_fiscal: string (ej: "2026")
    monto_total: decimal
    vc_id: UUID (Verifiable Credential)
    firma_clasica: string (Ed25519)
    firma_pqc: string (ML-DSA)
    ltv_archive_ref: string
    fecha_emision: datetime
}

entity "ContenidoCMS" as Contenido {
    * id: UUID
    --
    tipo: enum(Historia, Blog, Noticia, Educativo)
    titulo: string
    cuerpo: text
    autor: UUID
    estado: enum(Borrador, EnRevision, Publicado, Archivado)
    consentimiento_imagenes: JSONB (actores que aparecen)
    version: integer
    fecha_publicacion: datetime
}

entity "MetricaTransparencia" as Metrica {
    * id: UUID
    --
    tipo: enum(EquinosRescatados, AdopcionesExitosas, FondosRecaudados, FondosEjecutados)
    valor: decimal
    periodo: string (ej: "2026-Q4")
    firma_kizushi: string (hash PQC de KIZUSHI)
    fecha_actualizacion: datetime
}

entity "Comunicacion" as Comunicacion {
    * id: UUID
    --
    donante_id: UUID
    tipo: enum(Welcome, Impacto, Recordatorio, ReEngagement)
    canal: enum(Email, SMS, Push, WhatsApp)
    estado: enum(Programada, Enviada, Abierta, Clicked, Bounced)
    fecha_envio: datetime
    consentimiento_id: UUID
}

' Relaciones
Perfil ||--o{ Donacion : "recibe (apadrinamiento)"
Campaña ||--o{ Donacion : "recibe"
Donante ||--o{ Donacion : "realiza"
Donante ||--o{ Certificado : "recibe"
Donante ||--o{ Comunicacion : "recibe"
Contenido ||--o| Perfil : "ilustra"
Metrica ||--o| Campaña : "mide impacto"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **PublicationFirewall_Rule** | tipo_dato (PII, Ubicación, Médico), accion (Ocultar, Generalizar, Eliminar), nivel_strictness | Regla válida y testeable |
| **IdempotencyKey** | key (string[64]), timestamp (datetime) | Key única global, timestamp no futuro |
| **ZKP_TransparencyProof** | proof (string), statement (string), public_inputs (JSONB) | Prueba válida sin revelar donantes individuales |
| **FirmaHibridaPQC_LTV** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161), ltv_archive_ref | Validez 20+ años garantizada |
| **AntiScraping_Token** | token (string), expires_at (datetime), rate_limit (integer) | Token único por sesión/IP |
| **Tier_Donante** | nivel (enum), monto_minimo (decimal), beneficios (JSONB) | Montos crecientes por nivel |
| **Consentimiento_Marketing** | tipo (enum), otorgado (boolean), fecha (datetime), version (string) | Versión del documento legal |
| **GeoJSON_Generalizado** | type (Polygon), coordinates (región amplia), precision (km) | Precisión > 50km para equinos rescatados |

### 3.3. Agregados

**Aggregate Root: CampañaCrowdfunding**
- Controla el ciclo de vida de una campaña de recaudación.
- Valida que las donaciones no excedan la meta (o permitan overflow según configuración).
- Emite eventos de dominio firmados con PQC.
- Coordina con TSUNAGU para el procesamiento de pagos y con KIZUSHI para la verificación de métricas.

**Invariantes del Aggregate:**
1. Una campaña no puede recibir donaciones si su estado no es "EnCurso".
2. El monto recaudado debe ser la suma exacta de donaciones exitosas (conciliación).
3. Las donaciones recurrentes deben tener un método de pago válido y consentimiento vigente.
4. El certificado fiscal solo se emite si la donación está en estado "Exitosa" y conciliada.
5. El Publication Firewall debe ejecutarse antes de cualquier cambio de estado a "Publicado".

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: OMOTE Engine API
  description: Motor de Portal Público, Transparencia y Financiación con PQC y ZKP
  version: 2.0.0

paths:
  /api/v2/perfiles-equinos:
    get:
      summary: Listar perfiles públicos de equinos (con anti-scraping)
      operationId: listarPerfiles
      tags: [Catalogo]
      parameters:
        - name: aptitud
          in: query
          schema:
            type: string
            enum: [Adopcion, Apadrinamiento]
        - name: anti_scraping_token
          in: header
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Lista de perfiles sanitizados

  /api/v2/donaciones:
    post:
      summary: Procesar donación con idempotencia y PCI-DSS
      operationId: procesarDonacion
      tags: [Donaciones]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProcesarDonacionDTO'
      responses:
        '201':
          description: Donación procesada
        '409':
          description: Donación duplicada (idempotency key)

  /api/v2/campanas/{id}/donar:
    post:
      summary: Donar a una campaña específica con matching gift
      operationId: donarACampaña
      tags: [Campañas]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DonarCampañaDTO'
      responses:
        '201':
          description: Donación asignada a campaña

  /api/v2/certificados-fiscales:
    post:
      summary: Generar certificado fiscal con firma PQC + LTV
      operationId: generarCertificado
      tags: [Certificados]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GenerarCertificadoDTO'
      responses:
        '201':
          description: Certificado emitido como Verifiable Credential

  /api/v2/transparencia/metricas:
    get:
      summary: Obtener métricas de transparencia verificadas
      operationId: obtenerMetricas
      tags: [Transparencia]
      parameters:
        - name: periodo
          in: query
          schema:
            type: string
      responses:
        '200':
          description: Métricas con proof de verificación KIZUSHI

  /api/v2/comunicaciones/preferencias:
    patch:
      summary: Actualizar preferencias de comunicación (Double Opt-In)
      operationId: actualizarPreferencias
      tags: [Comunicaciones]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PreferenciasDTO'
      responses:
        '200':
          description: Preferencias actualizadas

components:
  schemas:
    ProcesarDonacionDTO:
      type: object
      required: [monto, moneda, idempotency_key, payment_method_id]
      properties:
        monto:
          type: number
        moneda:
          type: string
        idempotency_key:
          type: string
        payment_method_id:
          type: string
        donante_id:
          type: string
          format: uuid
        campaña_id:
          type: string
          format: uuid
        equino_id:
          type: string
          format: uuid
        zkp_consentimiento:
          type: string

    DonarCampañaDTO:
      type: object
      required: [campaña_id, monto, idempotency_key]
      properties:
        campaña_id:
          type: string
          format: uuid
        monto:
          type: number
        idempotency_key:
          type: string
        matching_gift:
          type: boolean

    GenerarCertificadoDTO:
      type: object
      required: [donante_id, periodo_fiscal]
      properties:
        donante_id:
          type: string
          format: uuid
        periodo_fiscal:
          type: string
        firma_pqc_solicitante:
          type: object

    PreferenciasDTO:
      type: object
      required: [donante_id, consentimientos]
      properties:
        donante_id:
          type: string
          format: uuid
        consentimientos:
          type: array
          items:
            type: object
            properties:
              tipo:
                type: string
              otorgado:
                type: boolean
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **PerfilPublicado** | `{perfil_id, equino_id, aptitud, anti_scraping_token}` | Perfil sanitizado y publicado | KIZUSHI, MATCH (notificación) | SHA-512 + ML-DSA |
| **DonacionRecibida** | `{donacion_id, donante_id, monto, campaña_id, idempotency_key}` | Pago confirmado por pasarela | KIZUSHI, HITO (actualiza tier), CRM, TSUNAGU | SHA-512 + ML-DSA |
| **DonacionFallida** | `{donacion_id, motivo, donante_id}` | Pago rechazado o error | NOTIFY (recuperación de carrito), CRM | SHA-512 + ML-DSA |
| **CampañaActualizada** | `{campaña_id, monto_recaudado, porcentaje_meta, estado}` | Actualización de progreso | KIZUSHI, NOTIFY (donantes de la campaña) | SHA-512 + ML-DSA |
| **CertificadoFiscalEmitido** | `{certificado_id, donante_id, periodo, vc_id}` | Certificado generado | KIZUSHI, NOTIFY (envío a donante) | SHA-512 + ML-DSA + LTV |
| **MetricaTransparenciaActualizada** | `{metrica_id, tipo, valor, periodo, firma_kizushi}` | Nueva métrica verificada | OMOTE (actualiza dashboard), KIZUSHI | SHA-512 + ML-DSA |
| **FraudeDetectado** | `{donacion_id, donante_id, ml_score, motivo}` | ML detecta anomalía | KIZUSHI, HITO (bloqueo), NOTIFY (investigación) | SHA-512 + ML-DSA |
| **PreferenciasActualizadas** | `{donante_id, consentimientos}` | Usuario actualiza preferencias | KIZUSHI, HITO (sincroniza consentimientos) | SHA-512 + ML-DSA |
| **PicoViralDetectado** | `{endpoint, requests_per_sec, degradacion_activada}` | Tráfico excede umbrales | KIZUSHI, NOTIFY (equipo técnico) | SHA-512 + ML-DSA |
| **ContenidoPublicado** | `{contenido_id, tipo, autor, consentimiento_imagenes}` | Historia o blog publicado | KIZUSHI, NOTIFY (suscriptores) | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml OMOTE_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor OMOTE v2.0

actor Donante
participant "OMOTE Service" as OMOTE
participant "Publication Firewall" as Firewall
participant "TSUNAGU\n(Pasarela de Pago)" as TSUNAGU
participant "AI Platform\n(Fraud Detection)" as AI
participant "Crypto Module\n(PQC + LTV)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY

Donante -> OMOTE : 1. POST /donaciones\n(ProcesarDonacionDTO + ZKP)
OMOTE -> OMOTE : 2. Valida idempotency key\n(previene duplicados)
OMOTE -> Firewall : 3. Sanitiza datos\n(PII detection)
Firewall --> OMOTE : 4. Datos limpios
OMOTE -> TSUNAGU : 5. Inicia pago\n(PCI-DSS compliant)
TSUNAGU --> OMOTE : 6. Pago exitoso\n(webhook confirmado)
OMOTE -> AI : 7. Analiza transacción\n(Fraud detection ML)
AI --> OMOTE : 8. Score: 0.05 (Limpio)
OMOTE -> Crypto : 9. Firma donación\n(Ed25519 + ML-DSA)
Crypto --> OMOTE : 10. Firma híbrida PQC
OMOTE -> KIZUSHI : 11. Persiste evento\n(DonacionRecibida)
KIZUSHI -> KIZUSHI : 12. Sella con hash\n(SHA-512 + WORM)
OMOTE -> MQ : 13. Publica evento
MQ -> NOTIFY : 14. Envía email\n"Gracias por tu donación"
MQ -> HITO : 15. Actualiza tier\ndel donante
OMOTE --> Donante : 16. Response 201\n(Donación exitosa + Certificado)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados de una Campaña de Crowdfunding

```plantuml
@startuml OMOTE_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Campaña de Crowdfunding (OMOTE) v2.0

[*] --> Borrador : "Campaña creada\n(contenido inicial)"

Borrador --> EnRevision : "Solicitud de publicación\n(revisión legal/ética)"
EnRevision --> Borrador : "Correcciones requeridas"
EnRevision --> Publicada : "Aprobada por Compliance\n(Publication Firewall OK)"

Publicada --> EnCurso : "Fecha de inicio alcanzada\n(aceptando donaciones)"

EnCurso --> Exitosa : "Meta alcanzada 100%\nantes de fecha fin"
EnCurso --> Fallida : "Fecha fin alcanzada\n(< 50% de meta)"
EnCurso --> Cerrada : "Cierre manual por admin\n(causa justificada)"

Exitosa --> Cerrada : "Período de gracia\nfinalizado (30 días)"
Fallida --> Cerrada : "Reembolsos procesados\n(si aplica)"
Cerrada --> Archivada : "Reporte final generado\nmétricas enviadas a KIZUSHI"

Archivada --> [*] : "Campaña archivada\n(datos retenidos según política)"

note right of Publicada
  Publication Firewall
  verifica que no haya
  datos sensibles expuestos
end note

note right of EnCurso
  Acepta donaciones
  puntuales y recurrentes
  Anti-scraping activo
end note

note right of Exitosa
  Matching gifts
  activados si aplica
  Certificados fiscales
  emitidos automáticamente
end note

note right of Archivada
  Métricas verificadas
  por KIZUSHI
  Reporte de impacto
  publicado
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **Borrador** | EnRevision | SolicitudPublicacion | Contenido completo, imágenes con consentimiento | Ed25519 + ML-DSA |
| **EnRevision** | Publicada | AprobacionCompliance | Publication Firewall pasa, legal OK | Ed25519 + ML-DSA |
| **EnRevision** | Borrador | CorreccionesSolicitadas | Feedback de revisor documentado | Ed25519 + ML-DSA |
| **Publicada** | EnCurso | FechaInicioAlcanzada | Fecha actual >= fecha_inicio | Ed25519 + ML-DSA |
| **EnCurso** | Exitosa | MetaAlcanzada | monto_recaudado >= meta_monto | Ed25519 + ML-DSA |
| **EnCurso** | Fallida | FechaFinAlcanzada | Fecha actual > fecha_fin AND monto < 50% meta | Ed25519 + ML-DSA |
| **EnCurso** | Cerrada | CierreManual | Justificación documentada, donantes notificados | Ed25519 + ML-DSA |
| **Exitosa** | Cerrada | PeriodoGraciaFinalizado | 30 días post-meta, todos los certificados emitidos | Ed25519 + ML-DSA |
| **Fallida** | Cerrada | ReembolsosProcesados | Donaciones reembolsadas (si política lo requiere) | Ed25519 + ML-DSA |
| **Cerrada** | Archivada | ReporteFinalGenerado | Métricas enviadas a KIZUSHI, datos anonimizados | Ed25519 + ML-DSA + LTV |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición EnRevision -> Publicada con Publication Firewall
interface TransicionPublicadaContext {
  campaña: {
    id: UUID;
    contenido: string;
    imagenes: string[];
    meta_monto: number;
  };
  publicationFirewall: {
    pii_detectada: boolean;
    ubicacion_sensible: boolean;
    denunciantes_expuestos: boolean;
    score_riesgo: number; // 0-100
  };
  legalCompliance: {
    consentimiento_imagenes: boolean;
    terminos_legales: boolean;
    revisor_id: UUID;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
  };
}

function puedePublicarCampaña(campaña: Campaña, contexto: TransicionPublicadaContext): boolean {
  // Guarda 1: Publication Firewall no debe detectar PII crítica
  if (contexto.publicationFirewall.pii_detectada) {
    return false;
  }
  
  // Guarda 2: No debe exponer ubicación sensible de equinos rescatados
  if (contexto.publicationFirewall.ubicacion_sensible) {
    return false;
  }
  
  // Guarda 3: No debe exponer identidad de denunciantes
  if (contexto.publicationFirewall.denunciantes_expuestos) {
    return false;
  }
  
  // Guarda 4: Score de riesgo debe ser < 20
  if (contexto.publicationFirewall.score_riesgo >= 20) {
    return false;
  }
  
  // Guarda 5: Consentimiento de imágenes debe estar documentado
  if (!contexto.legalCompliance.consentimiento_imagenes) {
    return false;
  }
  
  // Guarda 6: Términos legales aceptados
  if (!contexto.legalCompliance.terminos_legales) {
    return false;
  }
  
  // Guarda 7: Firma PQC válida del revisor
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
@startuml OMOTE_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración OMOTE ↔ SHUGO IAM v2.0

package "HAYATE - OMOTE Engine" {
    rectangle "OMOTE Service" as OMOTE
    rectangle "Campaña Aggregate" as Campaña
    rectangle "Publication Firewall\n(Sanitización PII)" as Firewall
    rectangle "ZKP Module\n(Privacidad Donantes)" as ZKP
    rectangle "Crypto Module\n(PQC + LTV)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación (para portales de autoservicio)
OMOTE --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> OMOTE : "2. Token válido + claims"

' Flujo de autorización
OMOTE --> TORII : "3. Evalúa permiso\n(ej: 'campaña:editar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: admin_marketing → campaña)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> OMOTE : "6. Decisión de acceso"

' Flujo de ZKP para transparencia
OMOTE --> ZKP : "7. Genera ZKP\nde uso de fondos"
ZKP --> ZKP : "8. Prueba que el 90%\nfue a rescate (sin revelar PII)"
ZKP --> OMOTE : "9. ZKP válido"

' Flujo de firma PQC + LTV para certificados
OMOTE --> Crypto : "10. Solicita firma\ncertificado fiscal"
Crypto --> Crypto : "11. Firma con\nEd25519 + ML-DSA\n+ LTV archive"
Crypto --> OMOTE : "12. Firma híbrida con LTV"

' Registro de eventos de auditoría
OMOTE --> KIZUSHI : "13. Log de acción\n(donante + campaña\ndonación + firma PQC)"

@enduml
```

### 6.2. Roles y Permisos en OMOTE

| Rol SHUGO | Permisos en OMOTE | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Admin_Marketing** | CRUD completo de campañas, CMS, comunicaciones | Tenant propio | OIDC + ReBAC |
| **Coordinador_Fundraising** | Gestión de donantes CRM, certificados fiscales, conciliación | Tenant propio | OIDC + ABAC |
| **Editor_Contenido** | Creación y edición de historias, blog (requiere aprobación para publicar) | Tenant propio | OIDC + ABAC |
| **Donante** | Acceso a portal de autoservicio, historial de donaciones, certificados | Solo datos propios | OIDC + ZKP |
| **Adoptante** | Acceso a portal de autoservicio, subida de fotos de seguimiento | Solo equinos adoptados | OIDC + JIT + ZKP |
| **Visitante_Público** | Lectura de perfiles públicos, campañas, dashboard de transparencia | Global (anonimato) | API Key + Anti-Scraping |
| **Auditor_Externo** | Lectura completa de logs de donaciones y certificados | Tenant asignado | OIDC + WORM |
| **Regulador (AFIP/IRS)** | Lectura de certificados fiscales y reportes financieros | Global (regulatorio) | OIDC + ABAC |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.donaciones:leer`, `hayate.donaciones:escribir`, `hayate.campanas:gestionar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `admin_marketing:tipo:id → campaña:tipo:id` con relación `puede_editar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_campaña != 'Archivada' OR rol == 'Auditor'`

**Publication Firewall:**
- Integración: OMOTE envía contenido a Firewall antes de publicar.
- Reglas: Detección de PII (nombres, direcciones, teléfonos), geolocalización precisa, metadata EXIF en fotos.
- Acción: Generalización (ej: "Buenos Aires" en lugar de coordenadas), ocultamiento o bloqueo de publicación.

**ZKP para Transparencia:**
- Protocolo: zk-STARKs (sin trusted setup)
- Uso: Donantes prueban que sus fondos se usaron para el fin declarado sin exponer datos de otros donantes.
- Implementación: StarkWare / Circom
- Auditabilidad: ZKP válido registrado en KIZUSHI con firma PQC + LTV.

**Anti-Scraping:**
- Técnicas: Rate limiting por IP y token, CAPTCHA adaptativo, honeypots, detección de patrones de bot.
- Respuesta: Bloqueo temporal, desafío de CAPTCHA, o served de datos falsos (tarpitting).

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura Pública** | CDN + Edge Caching | Cloudflare/AWS CloudFront para perfiles, campañas y dashboard |
| **Escritura (Donaciones)** | Event Sourcing + Colas | RabbitMQ/SQS para procesar donaciones de forma asíncrona |
| **Anti-Scraping** | Rate Limiting + WAF | Kong/AWS WAF con reglas dinámicas basadas en ML |
| **Picos Virales** | Graceful Degradation | Circuit breakers para features no críticas (animaciones, recomendaciones) |
| **CMS** | Headless CMS + GraphQL | Strapi/Contentful con API GraphQL para flexibilidad |
| **Búsqueda** | Elasticsearch | Búsqueda full-text de historias y perfiles |
| **Caché** | Multi-layer caching | Redis para sesiones, Edge cache para contenido estático |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento de datos de donantes |
| **ZKP Generation** | Off-chain computation | Generación de ZKP en cliente o servidor dedicado, verificación en API |
| **PCI-DSS** | Tokenization | Datos de tarjeta nunca tocan servidores de HAYATE (Stripe/MP tokens) |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura perfil público)** | < 100ms (Edge cache hit) | Prometheus + Grafana |
| **Latencia p95 (procesamiento donación)** | < 2s (end-to-end) | Application metrics |
| **Latencia p95 (firma PQC + LTV)** | < 100ms | Application metrics |
| **Latencia Publication Firewall** | < 200ms por contenido | Application metrics |
| **Throughput (donaciones/segundo)** | 100 transacciones/segundo | Load testing (k6) |
| **Disponibilidad** | 99.99% uptime (crítico para donaciones) | Uptime monitoring |
| **Core Web Vitals** | LCP < 2.5s, FID < 100ms, CLS < 0.1 | Lighthouse, Web Vitals |
| **Anti-Scraping detection** | < 100ms (decisión de bloqueo) | WAF metrics |
| **Generación de Certificado VC** | < 5s (PDF firmado PQC + LTV) | Application metrics |
| **Graceful Degradation activation** | < 30s desde detección de pico | Circuit breaker metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Perfiles públicos activos** | 1,000 | 50,000 | Capacidad de CDN y storage |
| **Donaciones por segundo** | 50 | 2,500 | Límite de pasarelas de pago |
| **Campañas activas** | 50 | 2,500 | Capacidad de gestión |
| **Certificados fiscales/día** | 10,000 | 500,000 | Costo de firma PQC + LTV |
| **Requests API públicos/minuto** | 10,000 | 500,000 | Rate limiting por IP/token |
| **Emails de marketing/mes** | 100,000 | 5,000,000 | Límites de proveedores (SendGrid) |
| **ZKP generations por hora** | 1,000 | 50,000 | Costo computacional |
| **Storage de fotos/videos** | 1 TB | 50 TB | Almacenamiento en S3 + CDN |

---

## 8. ADRs del Motor

### 8.1. ADR-OMO-001: Publication Firewall para Sanitización Automática de Datos Sensibles

- **Estado**: Aceptado
- **Contexto**: Publicar historias de rescate puede exponer inadvertidamente la ubicación de equinos vulnerables o la identidad de denunciantes, poniéndolos en riesgo.
- **Decisión**: Implementar un Publication Firewall que analiza automáticamente todo contenido (texto, imágenes, metadata EXIF) antes de publicar, aplicando reglas de sanitización (generalización de ubicación, ocultamiento de PII).
- **Consecuencias**:
  - ✅ Protección automática de datos sensibles
  - ✅ Cumplimiento de privacidad por diseño
  - ✅ Reducción de riesgo legal y ético
  - ⚠️ Falsos positivos pueden ocultar información relevante (requiere revisión manual)
  - ⚠️ Complejidad de detección de contexto en texto e imágenes
  - ⚠️ Latencia adicional en el flujo de publicación

### 8.2. ADR-OMO-002: Zero-Knowledge Proofs para Transparencia Financiera

- **Estado**: Aceptado
- **Contexto**: Los donantes exigen transparencia en el uso de fondos, pero revelar transacciones individuales viola la privacidad de otros donantes y beneficiarios.
- **Decisión**: Implementar ZKP (zk-STARKs) para probar afirmaciones como "el 90% de los fondos de la Campaña X se usaron para rescates" sin revelar las transacciones subyacentes.
- **Consecuencias**:
  - ✅ Transparencia verificable sin comprometer privacidad
  - ✅ Diferenciador único en el sector de donaciones
  - ✅ Cumplimiento nativo de GDPR/CCPA
  - ⚠️ Complejidad criptográfica muy alta
  - ⚠️ Overhead computacional significativo
  - ⚠️ Requiere educación del donante para entender el concepto

### 8.3. ADR-OMO-003: Idempotencia y PCI-DSS Compliance en Donaciones

- **Estado**: Aceptado
- **Contexto**: Las donaciones online son susceptibles a duplicados por reintentos de red o errores de usuario, y el manejo de datos de tarjeta requiere cumplimiento estricto.
- **Decisión**: Implementar idempotencia a nivel de API (idempotency keys) y nunca almacenar datos de tarjeta (tokenización vía TSUNAGU/pasarelas).
- **Consecuencias**:
  - ✅ Prevención de cobros duplicados
  - ✅ Cumplimiento PCI-DSS simplificado (SAQ-A)
  - ✅ Experiencia de usuario robusta ante fallos de red
  - ⚠️ Complejidad de gestión de claves de idempotencia
  - ⚠️ Dependencia crítica de la pasarela de pago
  - ⚠️ Reconciliación de estados en caso de timeout

### 8.4. ADR-OMO-004: Graceful Degradation para Picos Virales

- **Estado**: Aceptado
- **Contexto**: Una historia viral puede multiplicar el tráfico por 100x en minutos, risking la caída del sistema y la pérdida de donaciones.
- **Decisión**: Implementar circuit breakers y feature flags que desactiven funcionalidades no críticas (animaciones, recomendaciones personalizadas, historial detallado) para preservar las críticas (donaciones, adopciones, login).
- **Consecuencias**:
  - ✅ Disponibilidad mantenida durante picos de tráfico
  - ✅ Protección de la infraestructura crítica
  - ✅ Experiencia de usuario degradada pero funcional
  - ⚠️ Complejidad de implementación de circuit breakers
  - ⚠️ Requiere monitoreo en tiempo real para activación manual/automática
  - ⚠️ Posible confusión de usuarios si no se comunica bien

### 8.5. ADR-OMO-005: Certificados Fiscales con PQC + LTV

- **Estado**: Aceptado
- **Contexto**: Los certificados fiscales deben ser válidos legalmente por años, incluso si los algoritmos criptográficos actuales se rompen.
- **Decisión**: Emitir certificados fiscales como Verifiable Credentials (W3C) con firma híbrida PQC (Ed25519 + ML-DSA) y Long-Term Validation (LTV RFC 3126).
- **Consecuencias**:
  - ✅ Validez legal 20+ años garantizada
  - ✅ Verificación criptográfica por terceros (AFIP, IRS) sin contactar a HAYATE
  - ✅ Interoperabilidad global (estándar W3C)
  - ⚠️ Firmas más grandes (~2.4KB Dilithium3)
  - ⚠️ Costo de almacenamiento LTV
  - ⚠️ Dependencia de autoridades de certificación PQC

### 8.6. ADR-OMO-006: Anti-Scraping Inteligente con ML

- **Estado**: Aceptado
- **Contexto**: Los perfiles de equinos son objetivo de scraping para fraude de identidad, venta ilegal o acoso.
- **Decisión**: Implementar sistema anti-scraping con rate limiting, CAPTCHA adaptativo, token rotation y ML para detección de patrones de bot.
- **Consecuencias**:
  - ✅ Protección de perfiles contra uso malicioso
  - ✅ Prevención de fraude de identidad equina
  - ✅ Protección de ubicación de equinos rescatados
  - ⚠️ Puede afectar experiencia de usuarios legítimos (falsos positivos)
  - ⚠️ Requiere mantenimiento constante de reglas y modelos
  - ⚠️ Costo de infraestructura de WAF y ML

### 8.7. ADR-OMO-007: CMS con Gestión Granular de Consentimientos (GDPR/CCPA)

- **Estado**: Aceptado
- **Contexto**: Las historias y fotos publicadas pueden incluir datos de personas (adoptantes, voluntarios, denunciantes) que requieren consentimiento explícito y revocable.
- **Decisión**: Implementar CMS con workflow de consentimiento granular, donde cada imagen o mención de persona requiere un consentimiento vinculado, revocable en cualquier momento.
- **Consecuencias**:
  - ✅ Cumplimiento nativo de GDPR/CCPA/Ley 25.326
  - ✅ Respeto a la privacidad de las personas involucradas
  - ✅ Trazabilidad completa de consentimientos
  - ⚠️ Complejidad de workflow editorial
  - ⚠️ Overhead administrativo para gestionar consentimientos
  - ⚠️ Revocación de consentimiento requiere retirada retroactiva de contenido

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 13 README** | `13_EPIC_Portal_Publico_Transparencia_y_Financiacion/00_README.md` | Índice del EPIC |
| **Domain Model** | `13_EPIC_Portal_Publico_Transparencia_y_Financiacion/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Publication Firewall Model** | `13_EPIC_Portal_Publico_Transparencia_y_Financiacion/02_OMO_Publication_Firewall_and_Privacy_Model.md` | Modelo de Firewall |
| **Business Rules** | `13_EPIC_Portal_Publico_Transparencia_y_Financiacion/03_Business_Rules_Catalog.md` | Reglas BR-OMO-XXX |
| **Payment PCI and Fiscal Standards** | `13_EPIC_Portal_Publico_Transparencia_y_Financiacion/04_Payment_PCI_and_Fiscal_Standards.md` | Estándares PCI y fiscales |
| **Data Dictionary** | `13_EPIC_Portal_Publico_Transparencia_y_Financiacion/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `13_EPIC_Portal_Publico_Transparencia_y_Financiacion/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Restricted Funds and Transparency Strategy** | `13_EPIC_Portal_Publico_Transparencia_y_Financiacion/11_Restricted_Funds_and_Transparency_Strategy.md` | Estrategia de fondos restringidos |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y LTV |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor OMOTE

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **OMO-01** | Ejecutar Publication Firewall (Redacción y Sanitización) | 🔴 Sí | NLP, PII detection, ZKP |
| **OMO-02** | Publicar Catálogo Público de Equinos (Anti-Scraping) | 🔴 Sí | Rate limiting, CAPTCHA, Token rotation |
| **OMO-03** | Gestionar CMS de Historias y Blog (con Consentimiento) | 🔴 Sí | Headless CMS, GDPR consent |
| **OMO-04** | Publicar Memoriales y Anuncios Sensibles | 🟡 Fase 2 | Publication Firewall, ZKP |
| **OMO-05** | Procesar Donación Puntual (PCI-DSS + Idempotencia) | 🔴 Sí | Payment Gateways, Idempotency keys |
| **OMO-06** | Gestionar Donaciones Recurrentes (Mandatos + Dunning) | 🔴 Sí | Payment Gateways, Dunning management |
| **OMO-07** | Gestionar Reembolsos, Contracargos y Disputas | 🔴 Sí | Payment Gateways, Workflow |
| **OMO-08** | Detectar Fraude y Screening AML/KYB | 🔴 Sí | ML Fraud detection, APIs AML |
| **OMO-09** | Gestionar Donaciones en Especie, Legados, Sponsors y Grants | 🟡 Fase 2 | Workflow manual, CRM |
| **OMO-10** | Gestionar Fondos Restringidos y Reasignación con Consentimiento | 🔴 Sí | Smart Contracts, ZKP |
| **OMO-11** | Emitir Certificados de Donación con Cumplimiento Fiscal | 🔴 Sí | PQC, LTV, W3C VC |
| **OMO-12** | Conciliar Ingresos con Ledger y ERP (Cierre de Período) | 🟡 Fase 2 | ERP integration, Double-entry ledger |
| **OMO-13** | Publicar Dashboard de Transparencia con Métricas Verificables | 🔴 Sí | KIZUSHI integration, ZKP |
| **OMO-14** | Generar Informe de Impacto Anual Auditado | 🔴 Sí | Automated reporting, PQC |
| **OMO-15** | Gestionar Campañas de Crowdfunding (Metas + Matching) | 🔴 Sí | Real-time updates, Smart Contracts |
| **OMO-16** | Portal de Apadrinador/Donante (Suscripciones y Certificados) | 🔴 Sí | Self-service UI, ZKP |
| **OMO-17** | Portal de Adoptante (Reportes de Seguimiento y Hitos) | 🔴 Sí | Self-service UI, Publication Firewall |
| **OMO-18** | Gestionar Comunicaciones y Preferencias (Double Opt-In) | 🔴 Sí | Email marketing, Consent management |
| **OMO-19** | Gestionar SEO, Accesibilidad (WCAG 2.1 AA), i18n y CDN | 🔴 Sí | Edge SEO, i18n frameworks, CDN |
| **OMO-20** | Gestionar Picos Virales y Degradación Elegante (Anti-Abuso) | 🔴 Sí | Circuit breakers, Feature flags, WAF |
| **OMO-21** | Gestionar Programa de Voluntariado Público y Embajadores | 🟡 Fase 2 | HITO integration, CRM |
| **OMO-22** | Gestionar Contenido Educativo, Cursos y Webinars | 🟢 Fase 3 | LMS integration, Video streaming |
| **OMO-23** | Gestionar Eventos de Recaudación y Jornadas de Puertas Abiertas | 🟡 Fase 2 | Ticketing, QR codes, IoT |
| **OMO-24** | Gestionar Analítica Web y Métricas de Engagement | 🟡 Fase 2 | Web analytics, A/B testing |
| **OMO-25** | Gestionar Moderación de Comunidad y Testimonios | 🟡 Fase 2 | ML moderation, Workflow |

### 9.3. Motores Relacionados

| Motor | Relación con OMOTE | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **MATCH** | Envía equinos aptos para publicación | Event (CertificadoEmitido) | Publication Firewall |
| **KIZUSHI** | Envía métricas selladas para dashboard | API REST (GET /metricas) | ZKP, PQC |
| **HITO** | Proporciona identidad y consentimientos de donantes | SHUGO IAM (OIDC) | ZKP, Consent management |
| **TSUNAGU** | Integra con pasarelas de pago para donaciones | API REST (Pagos) | PCI-DSS, Webhooks |
| **MEMORIA** | Envía historias para memoriales públicos | Event (MemorialCreado) | Publication Firewall |
| **HOUSHI** | Envía estadísticas legales agregadas | API REST (GET /reportes) | Publication Firewall |
| **UMA** | Proporciona datos básicos del equino | API REST (GET /equinos/{id}) | DIDs |
| **AI Platform** | Detecta fraude en donaciones y patrones de scraping | gRPC / Event-driven | ML Fraud Detection |
| **TENPO** | Proporciona datos de eventos de recaudación | API REST (GET /eventos) | IoT, QR codes |
| **VITA** | Proporciona datos clínicos sanitizados para historias | API REST (GET /historias-clinicas) | Publication Firewall |
| **RESCUE** | Proporciona datos de rescates para historias | API REST (GET /rescates) | Publication Firewall |
| **KAIFUKU** | Proporciona datos de rehabilitación para historias | API REST (GET /rehabilitaciones) | Publication Firewall |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor OMOTE |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de Publication Firewall para sanitización automática de datos sensibles, Zero-Knowledge Proofs (zk-STARKs) para transparencia financiera sin exponer PII de donantes, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA + LTV) para certificados fiscales, Anti-Scraping inteligente con ML, Graceful Degradation para picos virales, CMS con gestión granular de consentimientos (GDPR/CCPA), idempotencia y PCI-DSS compliance en donaciones, dashboard de transparencia con métricas verificadas por KIZUSHI. Actualización de API a v2, nuevos eventos de dominio (10 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`13_EPIC_Portal_Publico_Transparencia_y_Financiacion/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`13_EPIC_Portal_Publico_Transparencia_y_Financiacion/03_Business_Rules_Catalog.md`)
- **Anexo C:** Modelo de Publication Firewall y Privacidad (`13_EPIC_Portal_Publico_Transparencia_y_Financiacion/02_OMO_Publication_Firewall_and_Privacy_Model.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos y LTV (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estándares de pago PCI y fiscales (`13_EPIC_Portal_Publico_Transparencia_y_Financiacion/04_Payment_PCI_and_Fiscal_Standards.md`)
- **Anexo H:** Estrategia de fondos restringidos y transparencia (`13_EPIC_Portal_Publico_Transparencia_y_Financiacion/11_Restricted_Funds_and_Transparency_Strategy.md`)

---

<div align="center">
<i>表 — "Superficie / Cara Pública" — La voz de HAYATE hacia el mundo</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>