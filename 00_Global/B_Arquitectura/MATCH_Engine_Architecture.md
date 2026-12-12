# MATCH Engine Architecture — Motor de Adopción y Apadrinamiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** B_Arquitectura  
> **Motor:** MATCH — Matching y Adopción  
> **EPIC:** 06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Arquitectónico de Motor — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por arquitectos de software, coordinadores de adopción, auditores técnicos y criptográficos  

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

### 1.1. ¿Qué es el Motor MATCH?

**MATCH** es el motor de **Adopción y Apadrinamiento** de HAYATE. Es el **corazón del propósito social** del proyecto, donde cada equino encuentra su hogar definitivo. MATCH gestiona el ciclo completo desde la publicación del perfil público hasta el seguimiento post-adopción a 365 días, incorporando tecnologías de vanguardia como **ML Matching con 50+ variables de compatibilidad**, **Smart Contracts para adopciones con cláusulas automáticas**, **Verifiable Credentials (W3C) para certificados de adopción**, **Publication Firewall para sanitización de datos sensibles**, **Zero-Knowledge Proofs para privacidad de adoptantes**, **Anti-Scraping para protección de perfiles**, **criptografía post-cuántica** para validez legal a 20+ años y **IA para detección de fraude en donaciones**.

### 1.2. Responsabilidades Principales

| Responsabilidad | Descripción | Criticalidad | Tecnologías Clave |
|-----------------|-------------|--------------|-------------------|
| **Preparación de Equino para Adopción** | Checklist formal de aptitud (salud, comportamiento, documentación) | 🔴 Crítica | Integración KAIFUKU/SHŪTEN |
| **Publicación de Perfil Público con Visibilidad Controlada** | Perfil con fotos, historia, aptitud; datos sensibles ocultos | 🔴 Crítica | Publication Firewall, ZKP |
| **Gestión de Lista de Espera de Adoptantes** | Priorización por experiencia, instalaciones, disponibilidad | 🟡 Alta | ML de priorización |
| **Gestión de Donaciones Vinculadas a Equinos** | Patrocinio específico con rendición de cuentas al donante | 🔴 Crítica | Smart Contracts, ZKP |
| **Pre-screening Automatizado de Postulaciones** | Filtros automáticos (ubicación, experiencia, instalaciones) | 🔴 Crítica | ML, KYC/KYB |
| **Entrevista Estructurada Pre-Adopción** | Protocolo formal con preguntas estandarizadas y scoring | 🔴 Crítica | ML de evaluación |
| **Curso Obligatorio Pre-Adopción** | Formación sobre cuidados, costos, compromisos | 🟡 Alta | LMS integration |
| **Algoritmo de Matching con Score de Compatibilidad** | Cruza aptitud del equino con perfil del adoptante (50+ variables) | 🔴 Crítica | ML Matching, Explainable AI |
| **Visita Pre-Adopción y Evaluación del Entorno** | Inspección del lugar donde vivirá el equino | 🔴 Crítica | IoT, Computer Vision |
| **Formalización con Contrato Digital y Firma Electrónica** | Contrato con cláusulas estándar, firma electrónica certificada | 🔴 Crítica | Smart Contracts, PQC |
| **Gestión de Depósito de Garantía y Cláusulas Financieras** | Depósito reembolsable, gastos veterinarios compartidos | 🔴 Crítica | Pasarelas de pago, Smart Contracts |
| **Transferencia de Microchip y Registro** | Transferencia formal a nombre del adoptante | 🔴 Crítica | SENASA API, DIDs |
| **Entrega de Kit de Adopción Estandarizado** | Historial médico, guía de cuidados, contacto de emergencia | 🟡 Alta | VC, Documentación |
| **Período de Prueba Post-Adopción (30-90 días)** | Seguimiento intensivo con hitos programados | 🔴 Crítica | IoT, Automated reporting |
| **Plan de Seguimiento con Hitos Fijos** | Visitas/calls en 7, 30, 90, 180, 365 días | 🔴 Crítica | Automated workflows |
| **Gestión de Reportes Fotográficos y de Estado** | Adoptante sube fotos/reportes periódicos | 🟡 Alta | Publication Firewall |
| **Detección y Gestión de Alertas de Reincidencia Temprana** | Señales de alerta: falta de reportes, fotos preocupantes | 🔴 Crítica | ML Predictivo, CV |
| **Gestión de Reincidencia o Retorno del Equino** | Protocolo de retorno: evaluación, cuarentena, nuevo proceso | 🔴 Crítica | Integración RESCUE |
| **Apadrinamiento Económico (Sin Adopción)** | Aporte recurrente con visitas supervisadas y reportes | 🔴 Crítica | Smart Contracts, ZKP |
| **Adopción Internacional con Requisitos Sanitarios** | SENASA, cuarentena, certificados zoosanitarios, transporte | 🟡 Alta | FHIR, APIs oficiales |

### 1.3. Principios de Diseño

1. **Adopción Responsable sobre Velocidad**: Mejor una adopción bien evaluada que muchas rápidas.
2. **Transparencia con Privacidad**: Perfiles públicos verificables pero con datos sensibles protegidos (Publication Firewall + ZKP).
3. **Matching Basado en Datos, No en Emoción**: Algoritmo de 50+ variables con explicabilidad (XAI).
4. **Contratos Inteligentes Ejecutables**: Cláusulas de adopción se ejecutan automáticamente (devolución, seguimiento).
5. **Seguimiento Post-Adopción Obligatorio**: 365 días de monitoreo con hitos programados.
6. **Validez Legal 20+ años**: Certificados de adopción firmados con criptografía post-cuántica.
7. **IA Responsable en Decisiones Críticas**: ML asiste pero nunca decide; humano siempre valida.
8. **Anti-Fraude Nativo**: Detección de donaciones fraudulentas, identidad falsa, reincidencia.

---

## 2. Fronteras y Solapamientos Resueltos

### 2.1. Límites del Motor MATCH

**MATCH es dueño de:**
- Preparación de equino para adopción (checklist de aptitud)
- Publicación de perfil público con Publication Firewall
- Gestión de lista de espera de adoptantes
- Pre-screening automatizado de postulaciones
- Entrevista estructurada pre-adopción
- Curso obligatorio pre-adopción
- Algoritmo de matching con score de compatibilidad
- Visita pre-adopción y evaluación del entorno
- Formalización con contrato digital y firma electrónica
- Gestión de depósito de garantía y cláusulas financieras
- Transferencia de microchip y registro
- Entrega de kit de adopción
- Período de prueba post-adopción (30-90 días)
- Plan de seguimiento con hitos fijos (7, 30, 90, 180, 365 días)
- Gestión de reportes fotográficos y de estado
- Detección y gestión de alertas de reincidencia temprana
- Gestión de reincidencia o retorno del equino
- Apadrinamiento económico (sin adopción)
- Adopción internacional con requisitos sanitarios
- Gestión de donaciones vinculadas a equinos específicos

**MATCH NO es dueño de:**
- Identidad y estado vital del equino (→ UMA)
- Evaluación de aptitud clínica y conductual (→ KAIFUKU, SHŪTEN)
- Historial clínico longitudinal (→ VITA)
- Gestión de instalaciones y paddocks (→ TENPO)
- Identidad de actores humanos y consentimientos (→ HITO)
- Portal público y publicación de historias (→ OMOTE)
- Expedientes judiciales e inhabilitados (→ HOUSHI)
- Trazabilidad y auditoría de eventos (→ KIZUSHI)

### 2.2. Solapamientos Resueltos

| Solapamiento | Con Motor | Resolución |
|--------------|-----------|------------|
| **Evaluación de aptitud vs. Matching** | KAIFUKU (KAI-12), SHŪTEN (SHU-02) | **KAIFUKU/SHŪTEN evalúan** aptitud clínica, conductual y física (score de aptitud); **MATCH utiliza** ese score como input para el algoritmo de compatibilidad con adoptantes. Contrato: `CertificadoEmitido` → `PerfilPublicado`. |
| **Perfil público vs. Portal público** | OMOTE (OMO-02) | **MATCH genera** el perfil con datos del equino; **OMOTE publica** en portal público aplicando Publication Firewall y anti-scraping. |
| **Contrato de adopción vs. Marco legal** | HOUSHI (HOU-08) | **MATCH gestiona** el contrato específico de adopción con Smart Contracts; **HOUSHI gestiona** el marco regulatorio general y disputas legales. |
| **Transferencia de microchip vs. Identidad** | UMA (UMA-04) | **MATCH solicita** la transferencia; **UMA ejecuta** el cambio de propietario en el registro. |
| **Verificación de adoptante vs. Identidad humana** | HITO (HIT-09) | **HITO gestiona** la verificación KYC/KYB y registro de inhabilitados; **MATCH consulta** el estado de "Adoptante Verificado". |
| **Seguimiento post-adopción vs. Seguimiento post-transición** | SHŪTEN (SHU-13) | **SHŪTEN gestiona** seguimiento de transición a santuario; **MATCH gestiona** seguimiento de adopción definitiva con adoptante. |
| **Donaciones vinculadas vs. Gestión financiera** | OMOTE (OMO-04, OMO-10) | **MATCH gestiona** donaciones específicas por equino; **OMOTE consolida** en contabilidad general y reportes de transparencia. |
| **Adopción internacional vs. Certificados sanitarios** | VITA (VIT-04), TSUNAGU (TSU-01) | **VITA emite** certificados sanitarios; **TSUNAGU integra** con APIs de SENASA; **MATCH coordina** el proceso completo. |

### 2.3. Diagrama de Fronteras

```plantuml
@startuml MATCH_Boundaries_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Fronteras del Motor MATCH — HAYATE (疾風) v2.0

package "Motor MATCH (Límites del Motor)" {
    rectangle "Preparación de Equino\n(Checklist de Aptitud)" as Preparacion
    rectangle "Perfil Público\n(Publication Firewall + ZKP)" as Perfil
    rectangle "Lista de Espera\n(ML de Priorización)" as ListaEspera
    rectangle "Pre-screening\n(KYC/KYB + ML)" as PreScreening
    rectangle "Entrevista Estructurada\n(Scoring)" as Entrevista
    rectangle "Algoritmo de Matching\n(50+ variables + XAI)" as Matching
    rectangle "Visita Pre-Adopción\n(IoT + CV)" as Visita
    rectangle "Contrato Digital\n(Smart Contracts + PQC)" as Contrato
    rectangle "Depósito de Garantía\n(Pasarelas de Pago)" as Deposito
    rectangle "Período de Prueba\n(30-90 días)" as PeriodoPrueba
    rectangle "Seguimiento Post-Adopción\n(7/30/90/180/365 días)" as Seguimiento
    rectangle "Detección de Reincidencia\n(ML Predictivo + CV)" as Reincidencia
    rectangle "Apadrinamiento\n(Smart Contracts + ZKP)" as Apadrinamiento
    rectangle "Donaciones Vinculadas\n(Transparencia ZKP)" as Donaciones
    rectangle "Adopción Internacional\n(FHIR + APIs SENASA)" as Internacional
}

package "Motores Externos (Fuera de MATCH)" {
    rectangle "UMA\n(Identidad + DIDs)" as UMA
    rectangle "KAIFUKU\n(Aptitud + VC)" as KAIFUKU
    rectangle "SHŪTEN\n(Retiro + VC)" as SHUTEN
    rectangle "VITA\n(Certificados Sanitarios)" as VITA
    rectangle "TENPO\n(Instalaciones)" as TENPO
    rectangle "HITO\n(KYC/KYB + Inhabilitados)" as HITO
    rectangle "OMOTE\n(Portal Público)" as OMOTE
    rectangle "HOUSHI\n(Marco Legal)" as HOUSHI
    rectangle "KIZUSHI\n(Auditoría PQC)" as KIZUSHI
    rectangle "TSUNAGU\n(APIs SENASA)" as TSUNAGU
    rectangle "AI Platform\n(ML Matching)" as AI
}

' Relaciones
UMA --> MATCH : "Proporciona identidad\ndel equino"
KAIFUKU --> MATCH : "Emite VC de aptitud\npara adopción"
SHUTEN --> MATCH : "Emite VC de aptitud\npara retiro/adopción"
MATCH --> UMA : "Solicita transferencia\nde propietario"
VITA --> MATCH : "Emite certificados\nsanitarios"
MATCH --> VITA : "Consulta historial\nclínico"
TENPO --> MATCH : "Proporciona instalaciones\npara visitas"
HITO --> MATCH : "Verifica adoptante\n(KYC/KYB + inhabilitados)"
MATCH --> HITO : "Registra nuevo adoptante\nverificado"
OMOTE --> MATCH : "Publica perfil público\ncon Publication Firewall"
HOUSHI --> MATCH : "Consulta marco legal\nde adopción"
KIZUSHI --> MATCH : "Sella eventos\ncon firma PQC"
TSUNAGU --> MATCH : "Integra con SENASA\npara adopción internacional"
AI --> MATCH : "Ejecuta algoritmo\nde matching"
MATCH --> AI : "Comparte datos\nanonimizados para FL"

@enduml
```

---

## 3. Modelo de Dominio

### 3.1. Entidades Principales

```plantuml
@startuml MATCH_Domain_Model_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Modelo de Dominio — Motor MATCH (Adopción y Apadrinamiento) v2.0

entity "PerfilPublico" as Perfil {
    * id: UUID
    --
    equino_id: UUID
    vc_aptitud_id: UUID (de KAIFUKU/SHŪTEN)
    fotos_publicas: string[] (sanitizadas)
    historia: text (Publication Firewall)
    aptitud: enum(Adopcion, TrabajoLigero, Apadrinamiento)
    score_aptitud: integer (0-100)
    datos_sensibles_ocultos: JSONB (ubicación, historial médico detallado)
    estado: enum(Borrador, Publicado, Pausado, Adoptado)
    anti_scraping_token: string
    fecha_publicacion: datetime
}

entity "Postulacion" as Postulacion {
    * id: UUID
    --
    perfil_id: UUID
    adoptante_id: UUID
    fecha_postulacion: datetime
    pre_screening_resultado: enum(Aprobado, Rechazado, Pendiente)
    pre_screening_motivo: string
    kyc_estado: enum(Verificado, Pendiente, Rechazado)
    inhabilitados_check: boolean
    entrevista_programada: datetime
    entrevista_resultado: JSONB (scoring)
    curso_completado: boolean
    curso_certificado_id: UUID
    estado: enum(Inicial, PreScreening, Entrevista, Curso, Evaluacion, Aprobado, Rechazado)
}

entity "MatchingScore" as Matching {
    * id: UUID
    --
    equino_id: UUID
    adoptante_id: UUID
    score_total: integer (0-100)
    componentes: JSONB (experiencia, instalaciones, clima, estilo_vida, etc.)
    modelo_ml_version: string
    explicabilidad: JSONB (XAI: por qué este score)
    fecha_calculo: datetime
    aprobado_por_humano: boolean
}

entity "VisitaPreAdopcion" as Visita {
    * id: UUID
    --
    postulacion_id: UUID
    fecha: datetime
    ubicacion: GeoJSON
    inspector_id: UUID
    evaluacion_entorno: JSONB (cercas, agua, sombra, refugio)
    score_aptitud: integer (0-100)
    fotos_cv_analysis: JSONB
    recomendacion: enum(Aprobado, Rechazado, Condicionado)
    condiciones: JSONB (si es condicionado)
    firma_pqc: JSONB
}

entity "ContratoAdopcion" as Contrato {
    * id: UUID
    --
    postulacion_id: UUID
    tipo: enum(AdopcionCompleta, Apadrinamiento, AdopcionInternacional)
    clausulas: JSONB (Smart Contract)
    smart_contract_address: string (blockchain)
    deposit_garantia: decimal
    moneda: string
    estado_pago_deposito: enum(Pendiente, Pagado, Reembolsado, Retenido)
    firma_adoptante: JSONB (firma electrónica + PQC)
    firma_santuario: JSONB (firma electrónica + PQC)
    fecha_firma: datetime
    fecha_inicio: date
    periodo_prueba_dias: integer (30-90)
}

entity "TransferenciaMicrochip" as Transferencia {
    * id: UUID
    --
    contrato_id: UUID
    equino_id: UUID
    organismo: enum(SENASA, StudBook, FEI)
    propietario_anterior: UUID
    propietario_nuevo: UUID
    fecha_solicitud: datetime
    fecha_completada: datetime
    tracking_id: string
    estado: enum(Solicitada, EnProceso, Completada, Fallida)
}

entity "KitAdopcion" as Kit {
    * id: UUID
    --
    contrato_id: UUID
    historial_medico_url: string
    guia_cuidados_url: string
    contacto_emergencia: JSONB
    alimento_inicial_kg: decimal
    materiales_educativos: string[]
    fecha_entrega: datetime
    entregado_por: UUID
    recibido_conforme: boolean
}

entity "SeguimientoPostAdopcion" as Seguimiento {
    * id: UUID
    --
    contrato_id: UUID
    hito: enum(Dia7, Dia30, Dia90, Dia180, Dia365)
    fecha_programada: date
    fecha_realizada: date
    tipo: enum(Visita, Videollamada, Cuestionario)
    evaluacion: JSONB (salud, adaptación, bienestar)
    fotos: string[]
    alertas: JSONB
    recomendaciones: text
    responsable: UUID
    firma_pqc: JSONB
    estado: enum(Programado, Completado, Atrasado, ConAlertas)
}

entity "AlertaReincidencia" as Alerta {
    * id: UUID
    --
    seguimiento_id: UUID
    tipo: enum(FaltaReportes, FotosPreocupantes, CambiosComportamiento, Denuncia)
    severidad: enum(Bajo, Medio, Alto, Critico)
    descripcion: text
    ml_detection_score: float
    fecha_deteccion: datetime
    accion_tomada: string
    resuelta: boolean
}

entity "Apadrinamiento" as Apadrinamiento {
    * id: UUID
    --
    equino_id: UUID
    apadrinador_id: UUID
    monto_mensual: decimal
    moneda: string
    smart_contract_address: string
    estado: enum(Activo, Pausado, Cancelado)
    fecha_inicio: date
    fecha_fin: date
    visitas_supervisadas: integer
    reportes_periodicos: boolean
    zkp_consentimiento: string
}

entity "DonacionVinculada" as Donacion {
    * id: UUID
    --
    equino_id: UUID
    donante_id: UUID
    monto: decimal
    moneda: string
    destino_declarado: string
    smart_contract_address: string
    fecha: datetime
    zkp_transparencia: string (verificación sin exponer datos)
    estado: enum(Recibida, EnUso, Completada, Reembolsada)
}

' Relaciones
Perfil ||--o{ Postulacion : "recibe"
Postulacion ||--o| Matching : "genera"
Postulacion ||--o| Visita : "programa"
Postulacion ||--o| Contrato : "formaliza"
Contrato ||--o| Transferencia : "ejecuta"
Contrato ||--o| Kit : "entrega"
Contrato ||--o{ Seguimiento : "programa"
Seguimiento ||--o{ Alerta : "detecta"
Perfil ||--o{ Apadrinamiento : "gestiona"
Perfil ||--o{ Donacion : "recibe"

@enduml
```

### 3.2. Value Objects

| Value Object | Atributos | Invariante |
|--------------|-----------|------------|
| **MatchingScore_Component** | variable (string), peso (float 0-1), valor (float 0-100), explicacion (string) | Suma de pesos = 1.0 |
| **ClausulaSmartContract** | tipo (enum), descripcion (string), condicion (JSONB), accion (string), ejecutable (boolean) | Debe ser verificable en blockchain |
| **HitoSeguimiento** | dia (integer), tipo (Visita/Videollamada/Cuestionario), fecha_programada (date), obligatorio (boolean) | Días: 7, 30, 90, 180, 365 |
| **PublicacionSanitizada** | contenido_original (string), contenido_publico (string), datos_ocultos (JSONB), razon (string) | Ningún dato sensible en contenido_publico |
| **FirmaHibridaPQC** | clasica (Ed25519), pqc (ML-DSA), timestamp (RFC 3161) | Ambas firmas válidas |
| **GeoJSON** | type (Point/Polygon), coordinates (lat, lng), accuracy (meters) | Coordenadas válidas, precisión < 10m |
| **ZKP_Consentimiento** | proof (string), statement (string), timestamp (datetime) | Prueba válida sin revelar datos |
| **AntiScraping_Token** | token (string), expires_at (datetime), rate_limit (integer) | Token único por sesión |

### 3.3. Agregados

**Aggregate Root: ContratoAdopcion**
- Controla el ciclo de vida completo de una adopción desde la firma hasta el cierre del seguimiento.
- Valida que todas las etapas previas estén completas (pre-screening, entrevista, curso, visita, matching).
- Emite eventos de dominio firmados con PQC.
- Coordina con Smart Contracts para ejecución automática de cláusulas.
- Garantiza que el período de prueba se complete antes de la transferencia definitiva.

**Invariantes del Aggregate:**
1. Un contrato no puede firmarse sin visita pre-adopción aprobada.
2. El depósito de garantía debe estar pagado antes de la entrega del equino.
3. El período de prueba debe durar mínimo 30 días.
4. La transferencia de microchip solo se ejecuta después del período de prueba exitoso.
5. Todo contrato debe tener firma híbrida PQC de ambas partes.
6. Si se detecta alerta de reincidencia crítica, se activa protocolo de retorno.
7. Las donaciones vinculadas deben tener trazabilidad ZKP para transparencia.

---

## 4. APIs y Eventos Públicos

### 4.1. API REST Pública

```yaml
openapi: 3.0.3
info:
  title: MATCH Engine API
  description: Motor de Adopción y Apadrinamiento con ML Matching, Smart Contracts y PQC
  version: 2.0.0

paths:
  /api/v2/perfiles-publicos:
    post:
      summary: Publicar perfil de equino con Publication Firewall
      operationId: publicarPerfil
      tags: [Perfil]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PublicarPerfilDTO'
      responses:
        '201':
          description: Perfil publicado con datos sensibles sanitizados

  /api/v2/postulaciones:
    post:
      summary: Enviar postulación con pre-screening automatizado
      operationId: enviarPostulacion
      tags: [Postulacion]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PostularDTO'
      responses:
        '201':
          description: Postulación recibida, pre-screening iniciado

  /api/v2/matching/calcular:
    post:
      summary: Calcular score de compatibilidad con explicabilidad (XAI)
      operationId: calcularMatching
      tags: [Matching]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CalcularMatchingDTO'
      responses:
        '200':
          description: Score calculado con explicación de factores

  /api/v2/contratos:
    post:
      summary: Formalizar adopción con Smart Contract y firma PQC
      operationId: formalizarAdopcion
      tags: [Contrato]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/FormalizarAdopcionDTO'
      responses:
        '201':
          description: Contrato firmado y Smart Contract desplegado

  /api/v2/seguimientos/{id}/reporte:
    post:
      summary: Registrar reporte de seguimiento post-adopción
      operationId: registrarSeguimiento
      tags: [Seguimiento]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegistrarSeguimientoDTO'
      responses:
        '201':
          description: Reporte registrado

  /api/v2/apadrinamientos:
    post:
      summary: Iniciar apadrinamiento con Smart Contract y ZKP
      operationId: iniciarApadrinamiento
      tags: [Apadrinamiento]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ApadrinarDTO'
      responses:
        '201':
          description: Apadrinamiento iniciado con contrato inteligente

components:
  schemas:
    PublicarPerfilDTO:
      type: object
      required: [equino_id, vc_aptitud_id, fotos, historia]
      properties:
        equino_id:
          type: string
          format: uuid
        vc_aptitud_id:
          type: string
          format: uuid
        fotos:
          type: array
          items:
            type: string
            format: uri
        historia:
          type: string
          maxLength: 5000
        aptitud:
          type: string
          enum: [Adopcion, TrabajoLigero, Apadrinamiento]

    PostularDTO:
      type: object
      required: [perfil_id, adoptante_id, datos_personales]
      properties:
        perfil_id:
          type: string
          format: uuid
        adoptante_id:
          type: string
          format: uuid
        datos_personales:
          type: object
        experiencia_previa:
          type: string
        instalaciones_descripcion:
          type: string
        zkp_consentimiento:
          type: string
          description: "Zero-Knowledge Proof de consentimiento"

    CalcularMatchingDTO:
      type: object
      required: [equino_id, adoptante_id]
      properties:
        equino_id:
          type: string
          format: uuid
        adoptante_id:
          type: string
          format: uuid
        factores_adicionales:
          type: object
          description: "Factores contextuales (clima, ubicación, etc.)"

    FormalizarAdopcionDTO:
      type: object
      required: [postulacion_id, clausulas, deposit_garantia, firma_pqc]
      properties:
        postulacion_id:
          type: string
          format: uuid
        clausulas:
          type: array
          items:
            $ref: '#/components/schemas/ClausulaDTO'
        deposit_garantia:
          type: number
        moneda:
          type: string
        periodo_prueba_dias:
          type: integer
          minimum: 30
          maximum: 90
        firma_pqc:
          type: object
          properties:
            adoptante:
              type: object
            santuario:
              type: object

    ClausulaDTO:
      type: object
      required: [tipo, descripcion, condicion, accion]
      properties:
        tipo:
          type: string
          enum: [Devolucion, Seguimiento, CuidadoVeterinario, ProhibicionVenta]
        descripcion:
          type: string
        condicion:
          type: object
        accion:
          type: string

    RegistrarSeguimientoDTO:
      type: object
      required: [contrato_id, hito, evaluacion]
      properties:
        contrato_id:
          type: string
          format: uuid
        hito:
          type: string
          enum: [Dia7, Dia30, Dia90, Dia180, Dia365]
        tipo:
          type: string
          enum: [Visita, Videollamada, Cuestionario]
        evaluacion:
          type: object
        fotos:
          type: array
          items:
            type: string
            format: uri

    ApadrinarDTO:
      type: object
      required: [equino_id, apadrinador_id, monto_mensual, zkp_consentimiento]
      properties:
        equino_id:
          type: string
          format: uuid
        apadrinador_id:
          type: string
          format: uuid
        monto_mensual:
          type: number
        moneda:
          type: string
        visitas_supervisadas:
          type: integer
        reportes_periodicos:
          type: boolean
        zkp_consentimiento:
          type: string
```

### 4.2. Eventos de Dominio

| Evento | Payload | Cuándo se Emite | Consumidores | Firma |
|--------|---------|-----------------|--------------|-------|
| **PerfilPublicado** | `{perfil_id, equino_id, aptitud, anti_scraping_token}` | Perfil publicado en portal | KIZUSHI, OMOTE (publicación), NOTIFY | SHA-512 + ML-DSA |
| **PostulacionRecibida** | `{postulacion_id, perfil_id, adoptante_id, fecha}` | Postulación enviada | KIZUSHI, HITO (verificación KYC) | SHA-512 + ML-DSA |
| **PreScreeningCompletado** | `{postulacion_id, resultado, motivo, filtros_aplicados}` | Pre-screening automatizado finalizado | KIZUSHI, NOTIFY (adoptante) | SHA-512 + ML-DSA |
| **EntrevistaCompletada** | `{postulacion_id, scoring, recomendacion, entrevistador_id}` | Entrevista estructurada finalizada | KIZUSHI, AI Platform (entrenamiento) | SHA-512 + ML-DSA |
| **MatchingCalculado** | `{matching_id, equino_id, adoptante_id, score_total, componentes, explicabilidad}` | Algoritmo de matching ejecutado | KIZUSHI, NOTIFY (coordinador) | SHA-512 + ML-DSA |
| **VisitaCompletada** | `{visita_id, postulacion_id, score_aptitud, recomendacion}` | Visita pre-adopción finalizada | KIZUSHI, TENPO (preparación) | SHA-512 + ML-DSA |
| **ContratoFirmado** | `{contrato_id, smart_contract_address, deposit_pagado, firmas_pqc}` | Contrato formalizado con Smart Contract | KIZUSHI, HITO (actualiza permisos), NOTIFY | SHA-512 + ML-DSA |
| **TransferenciaMicrochipSolicitada** | `{transferencia_id, equino_id, organismo, propietario_nuevo}` | Solicitud de transferencia enviada | KIZUSHI, UMA (ejecuta transferencia), TSUNAGU (SENASA) | SHA-512 + ML-DSA |
| **KitEntregado** | `{kit_id, contrato_id, fecha_entrega, recibido_conforme}` | Kit de adopción entregado | KIZUSHI, NOTIFY | SHA-512 + ML-DSA |
| **SeguimientoCompletado** | `{seguimiento_id, contrato_id, hito, evaluacion, alertas}` | Reporte de seguimiento registrado | KIZUSHI, NOTIFY, AI Platform (detección de reincidencia) | SHA-512 + ML-DSA |
| **AlertaReincidenciaDetectada** | `{alerta_id, seguimiento_id, tipo, severidad, ml_score}` | ML detecta señales de reincidencia | KIZUSHI, NOTIFY (alerta inmediata), HOUSHI (si es legal) | SHA-512 + ML-DSA |
| **AdopcionExitosa** | `{contrato_id, equino_id, adoptante_id, periodo_prueba_completado}` | Período de prueba completado exitosamente | KIZUSHI, UMA (cambio de estado), NOTIFY (celebración) | SHA-512 + ML-DSA |
| **ReincidenciaGestionada** | `{contrato_id, equino_id, motivo_retorno, nuevo_destino}` | Equino retornado al sistema | KIZUSHI, RESCUE (nuevo proceso), NOTIFY | SHA-512 + ML-DSA |
| **ApadrinamientoIniciado** | `{apadrinamiento_id, equino_id, apadrinador_id, smart_contract_address}` | Apadrinamiento formalizado | KIZUSHI, NOTIFY, OMOTE (transparencia) | SHA-512 + ML-DSA |
| **DonacionVinculadaRecibida** | `{donacion_id, equino_id, donante_id, monto, zkp_transparencia}` | Donación específica recibida | KIZUSHI, OMOTE (rendición de cuentas), NOTIFY | SHA-512 + ML-DSA |

### 4.3. Diagrama de Flujo de Eventos

```plantuml
@startuml MATCH_Events_Flow_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eventos — Motor MATCH v2.0

actor Adoptante
participant "MATCH Service" as MATCH
participant "Publication Firewall" as PF
participant "AI Platform\n(ML Matching + XAI)" as AI
participant "Smart Contract\n(Blockchain)" as SC
participant "Crypto Module\n(Agile + PQC)" as Crypto
participant "Event Store\n(KIZUSHI)" as KIZUSHI
participant "Message Queue" as MQ
participant "NOTIFY Engine" as NOTIFY

Adoptante -> MATCH : 1. POST /postulaciones\n(PostularDTO + ZKP)
MATCH -> MATCH : 2. Ejecuta pre-screening\n(KYC/KYB + inhabilitados)
MATCH -> AI : 3. Calcula matching score\n(50+ variables + XAI)
AI --> MATCH : 4. Score: 85/100\n(Explicabilidad: experiencia + instalaciones)
MATCH -> Crypto : 5. Firma evaluación\n(Ed25519 + ML-DSA)
Crypto --> MATCH : 6. Firma híbrida PQC
MATCH -> KIZUSHI : 7. Persiste evento\n(PostulacionRecibida)
KIZUSHI -> KIZUSHI : 8. Sella con hash\n(SHA-512 encadenado)
MATCH -> MQ : 9. Publica evento
MQ -> NOTIFY : 10. Notifica a coordinador\n"Nueva postulación aprobada"
MATCH --> Adoptante : 11. Response 201\n(Postulación recibida)

Adoptante -> MATCH : 12. POST /contratos\n(FormalizarAdopcionDTO)
MATCH -> SC : 13. Despliega Smart Contract\n(cláusulas automáticas)
SC --> MATCH : 14. Contrato desplegado\n(address: 0x...)
MATCH -> Crypto : 15. Firma contrato\n(ambas partes + PQC)
Crypto --> MATCH : 16. Firmas válidas
MATCH -> KIZUSHI : 17. Persiste evento\n(ContratoFirmado)
MATCH -> MQ : 18. Publica evento
MQ -> HITO : 19. Actualiza permisos\n(adoptante verificado)
MQ -> NOTIFY : 20. Notifica a ambas partes\n"Contrato firmado"
MATCH --> Adoptante : 21. Response 201\n(Contrato formalizado)

@enduml
```

---

## 5. Máquina de Estados

### 5.1. Estados del Proceso de Adopción

```plantuml
@startuml MATCH_State_Machine_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Máquina de Estados — Proceso de Adopción (MATCH) v2.0

[*] --> PerfilPublicado : "Equino apto publicado\n(Publication Firewall)"

PerfilPublicado --> PostulacionRecibida : "Adoptante envía postulación\n(con ZKP consentimiento)"

PostulacionRecibida --> PreScreening : "KYC/KYB + inhabilitados\n+ filtros automáticos"
PreScreening --> Rechazado : "No cumple requisitos\n(motivo documentado)"
PreScreening --> EntrevistaProgramada : "Aprobado en pre-screening"

EntrevistaProgramada --> EntrevistaCompletada : "Entrevista estructurada\n(scoring + ML)"
EntrevistaCompletada --> CursoObligatorio : "Aprobado en entrevista\n(scoring > 70)"
EntrevistaCompletada --> Rechazado : "Scoring < 70\n(motivo documentado)"

CursoObligatorio --> MatchingCalculado : "Curso completado\n(certificado emitido)"

MatchingCalculado --> VisitaProgramada : "Score matching > 75\n(coordinador aprueba)"
MatchingCalculado --> BusquedaAlternativa : "Score < 75\n(buscar otro adoptante)"

BusquedaAlternativa --> MatchingCalculado : "Nuevo candidato\ndisponible"

VisitaProgramada --> VisitaCompletada : "Inspección del entorno\n(IoT + CV)"
VisitaCompletada --> ContratoPreparado : "Aprobado\n(score > 70)"
VisitaCompletada --> Rechazado : "Entorno no apto\n(motivo documentado)"

ContratoPreparado --> ContratoFirmado : "Ambas partes firman\n(Smart Contract + PQC)"
ContratoFirmado --> DepositoPagado : "Depósito de garantía\ntransferido"

DepositoPagado --> TransferenciaMicrochip : "Microchip transferido\n(SENASA/Stud Book)"
TransferenciaMicrochip --> KitEntregado : "Kit de adopción entregado\n(historial + guía)"

KitEntregado --> PeriodoPrueba : "Período de prueba iniciado\n(30-90 días)"

PeriodoPrueba --> SeguimientoDia7 : "Seguimiento día 7"
SeguimientoDia7 --> SeguimientoDia30 : "Seguimiento día 30"
SeguimientoDia30 --> SeguimientoDia90 : "Seguimiento día 90"
SeguimientoDia90 --> SeguimientoDia180 : "Seguimiento día 180"
SeguimientoDia180 --> SeguimientoDia365 : "Seguimiento día 365"

SeguimientoDia365 --> AdopcionExitosa : "Todos los hitos completados\nsin alertas críticas"
SeguimientoDia365 --> ReincidenciaGestionada : "Alertas críticas detectadas\n(equino retornado)"

AdopcionExitosa --> [*] : "Adopción completada\n(VC emitido + PQC)"
ReincidenciaGestionada --> [*] : "Equino retornado\n(RESCUE asume)"
Rechazado --> [*] : "Postulación archivada\n(motivo documentado)"

note right of PerfilPublicado
  Publication Firewall
  sanitiza datos sensibles
  Anti-scraping activo
end note

note right of MatchingCalculado
  ML con 50+ variables
  Explicabilidad (XAI)
  Humano aprueba
end note

note right of ContratoFirmado
  Smart Contract en blockchain
  Cláusulas automáticas
  Firma híbrida PQC
end note

note right of PeriodoPrueba
  30-90 días de monitoreo
  IoT + reportes fotográficos
  ML detecta reincidencia
end note

note right of AdopcionExitosa
  Verifiable Credential
  Firma PQC
  Validez legal 20+ años
end note

@enduml
```

### 5.2. Transiciones Válidas

| Estado Origen | Estado Destino | Evento Disparador | Guarda | Firma Requerida |
|---------------|----------------|-------------------|--------|-----------------|
| **PerfilPublicado** | PostulacionRecibida | PostulacionEnviada | Adoptante verificado (HITO), no inhabilitado | Ed25519 + ML-DSA |
| **PostulacionRecibida** | PreScreening | PreScreeningIniciado | Datos mínimos completos | Ed25519 + ML-DSA |
| **PreScreening** | EntrevistaProgramada | PreScreeningAprobado | KYC/KYB aprobado, no inhabilitado, filtros automáticos OK | Ed25519 + ML-DSA |
| **PreScreening** | Rechazado | PreScreeningRechazado | No cumple requisitos mínimos | Ed25519 + ML-DSA |
| **EntrevistaProgramada** | EntrevistaCompletada | EntrevistaFinalizada | Scoring > 70, coordinador aprueba | Ed25519 + ML-DSA |
| **EntrevistaCompletada** | CursoObligatorio | CursoIniciado | Entrevista aprobada | Ed25519 + ML-DSA |
| **CursoObligatorio** | MatchingCalculado | CursoCompletado | Certificado de curso emitido | Ed25519 + ML-DSA |
| **MatchingCalculado** | VisitaProgramada | MatchingAprobado | Score matching > 75, coordinador aprueba | Ed25519 + ML-DSA |
| **MatchingCalculado** | BusquedaAlternativa | MatchingBajo | Score < 75 | Ed25519 + ML-DSA |
| **VisitaProgramada** | VisitaCompletada | VisitaFinalizada | Score aptitud > 70, inspector aprueba | Ed25519 + ML-DSA |
| **VisitaCompletada** | ContratoPreparado | VisitaAprobada | Entorno apto, condiciones cumplidas | Ed25519 + ML-DSA |
| **ContratoPreparado** | ContratoFirmado | ContratoFirmadoPQC | Ambas partes firman, Smart Contract desplegado | Ed25519 + ML-DSA |
| **ContratoFirmado** | DepositoPagado | DepositoConfirmado | Pasarela de pago confirma transferencia | Ed25519 + ML-DSA |
| **DepositoPagado** | TransferenciaMicrochip | TransferenciaSolicitada | SENASA/Stud Book acepta solicitud | Ed25519 + ML-DSA |
| **TransferenciaMicrochip** | KitEntregado | TransferenciaCompletada | Microchip a nombre del adoptante | Ed25519 + ML-DSA |
| **KitEntregado** | PeriodoPrueba | KitRecibidoConforme | Adoptante confirma recepción | Ed25519 + ML-DSA |
| **PeriodoPrueba** | SeguimientoDia7 | Dia7Completado | Reporte día 7 registrado | Ed25519 + ML-DSA |
| **SeguimientoDia7** | SeguimientoDia30 | Dia30Completado | Reporte día 30 registrado | Ed25519 + ML-DSA |
| **SeguimientoDia30** | SeguimientoDia90 | Dia90Completado | Reporte día 90 registrado | Ed25519 + ML-DSA |
| **SeguimientoDia90** | SeguimientoDia180 | Dia180Completado | Reporte día 180 registrado | Ed25519 + ML-DSA |
| **SeguimientoDia180** | SeguimientoDia365 | Dia365Completado | Reporte día 365 registrado | Ed25519 + ML-DSA |
| **SeguimientoDia365** | AdopcionExitosa | TodosHitosCompletados | Sin alertas críticas, VC emitido | Ed25519 + ML-DSA |
| **SeguimientoDia365** | ReincidenciaGestionada | AlertasCriticDetectadas | ML detecta reincidencia, protocolo activado | Ed25519 + ML-DSA |

### 5.3. Reglas de Transición (Guardas)

```typescript
// Ejemplo de guarda para transición MatchingCalculado -> VisitaProgramada con XAI
interface TransicionVisitaContext {
  matching: {
    score_total: number; // 0-100
    componentes: Array<{
      variable: string;
      peso: number;
      valor: number;
      explicacion: string;
    }>;
    modelo_version: string;
  };
  coordinador: {
    id: UUID;
    aprueba: boolean;
    observaciones: string;
  };
  adoptante: {
    id: UUID;
    kyc_verificado: boolean;
    curso_completado: boolean;
    entrevista_aprobada: boolean;
  };
  firmaPQC?: {
    clasica: string;
    pqc: string;
    timestamp: string;
  };
}

function puedeProgramarVisita(postulacion: Postulacion, contexto: TransicionVisitaContext): boolean {
  // Guarda 1: Matching score debe ser > 75
  if (contexto.matching.score_total < 75) {
    return false;
  }
  
  // Guarda 2: Coordinador debe aprobar manualmente (IA no decide sola)
  if (!contexto.coordinador.aprueba) {
    return false;
  }
  
  // Guarda 3: Adoptante debe tener KYC verificado
  if (!contexto.adoptante.kyc_verificado) {
    return false;
  }
  
  // Guarda 4: Curso obligatorio debe estar completado
  if (!contexto.adoptante.curso_completado) {
    return false;
  }
  
  // Guarda 5: Entrevista debe estar aprobada
  if (!contexto.adoptante.entrevista_aprobada) {
    return false;
  }
  
  // Guarda 6: Explicabilidad del matching debe estar documentada (XAI)
  if (contexto.matching.componentes.length === 0) {
    return false;
  }
  
  // Guarda 7: Firma PQC válida requerida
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
@startuml MATCH_SHUGO_Integration_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Integración MATCH ↔ SHUGO IAM v2.0

package "HAYATE - MATCH Engine" {
    rectangle "MATCH Service" as MATCH
    rectangle "Contrato Aggregate" as Contrato
    rectangle "Publication Firewall\n(Sanitización)" as PF
    rectangle "ZKP Module\n(Privacidad Adoptante)" as ZKP
    rectangle "Crypto Module\n(Agile + PQC)" as Crypto
}

package "SHUGO IAM" {
    rectangle "KAGI\n(Authentication\nhybrid KEM)" as KAGI
    rectangle "TORII\n(Authorization)" as TORII
    rectangle "KIZUNA\n(ReBAC)" as KIZUNA
    rectangle "KAGAMI\n(Identity Management)" as KAGAMI
}

' Flujo de autenticación
MATCH --> KAGI : "1. Valida token JWT\n(OIDC introspection\nTLS 1.3 hybrid KEM)"
KAGI --> MATCH : "2. Token válido + claims"

' Flujo de autorización
MATCH --> TORII : "3. Evalúa permiso\n(ej: 'adopcion:formalizar')"
TORII --> KIZUNA : "4. Evalúa relación\n(ReBAC: coordinador → postulacion)"
KIZUNA --> TORII : "5. Permite/Deniega"
TORII --> MATCH : "6. Decisión de acceso"

' Flujo de verificación de adoptante
MATCH --> KAGAMI : "7. Consulta estado KYC\n(SCIM /userinfo)"
KAGAMI --> MATCH : "8. Adoptante verificado\n(o inhabilitado)"

' Flujo de Publication Firewall
MATCH --> PF : "9. Sanitiza datos sensibles\n(ubicación, historial médico)"
PF --> MATCH : "10. Perfil público seguro"

' Flujo de ZKP para privacidad
MATCH --> ZKP : "11. Genera ZKP\nde consentimiento adoptante"
ZKP --> MATCH : "12. Prueba válida\n(sin revelar datos)"

' Flujo de firma PQC
MATCH --> Crypto : "13. Solicita firma\nhíbrida PQC"
Crypto --> Crypto : "14. Firma con\nEd25519 + ML-DSA"
Crypto --> MATCH : "15. Firma híbrida"

' Registro de eventos de auditoría
MATCH --> KIZUSHI : "16. Log de acción\n(adoptante + equino\n+ contrato + firma PQC)"

@enduml
```

### 6.2. Roles y Permisos en MATCH

| Rol SHUGO | Permisos en MATCH | Alcance | Tecnologías |
|-----------|-----------------|---------|-------------|
| **Coordinador_Adopciones** | CRUD completo de postulaciones, entrevistas, matching, contratos | Tenant propio | OIDC + ReBAC |
| **Entrevistador** | Gestión de entrevistas estructuradas, scoring | Tenant propio | OIDC + ABAC |
| **Inspector_Instalaciones** | Evaluación de entorno pre-adopción | Tenant propio | OIDC + ABAC |
| **Adoptante** | Postulación, seguimiento post-adopción, reportes fotográficos | Solo equinos postulados | OIDC + JIT + ZKP |
| **Apadrinador** | Gestión de apadrinamiento, visitas supervisadas | Solo equinos apadrinados | OIDC + ZKP |
| **Donante** | Donaciones vinculadas, transparencia ZKP | Global | OIDC + ZKP |
| **Auditor_Externo** | Lectura completa de contratos y seguimientos (logs de auditoría) | Tenant asignado | OIDC + WORM |
| **SENASA** | Lectura de transferencias de microchip | Todos los tenants (regulatorio) | OIDC + ABAC |
| **Legal_Counsel** | Gestión de disputas legales, reincidencias | Global | OIDC + Smart Contracts |

### 6.3. Contratos de Integración

**Autenticación:**
- Protocolo: OIDC 1.0 / OAuth 2.0
- Cifrado de transporte: TLS 1.3 con hybrid KEM (X25519 + ML-KEM Kyber)
- Token lifetime: 15 min (access), 7 días (refresh)
- Scopes: `openid`, `profile`, `hayate.adopcion:leer`, `hayate.adopcion:escribir`, `hayate.contratos:firmar`, `hayate.seguimiento:registrar`

**Autorización:**
- Modelo: RBAC + ReBAC (KIZUNA) + ABAC
- ReBAC tuples: `coordinador:tipo:id → postulacion:tipo:id` con relación `puede_gestionar`
- ABAC conditions: `tenant_id == actor.tenant_id` AND `estado_contrato != 'Cerrado' OR rol == 'Auditor'`

**Publication Firewall:**
- Sanitización automática de: ubicación exacta, historial médico detallado, identidad de denunciantes, datos de propietarios anteriores
- Reglas configurables por tipo de equino (rescatado vs. vida activa)
- Revisión manual para casos complejos

**ZKP para Privacidad:**
- Protocolo: zk-STARKs (sin trusted setup)
- Uso: Adoptantes prueben consentimiento sin revelar datos personales
- Implementación: StarkWare / Circom
- Auditabilidad: ZKP válido registrado en KIZUSHI

**Smart Contracts:**
- Plataforma: Ethereum / Polygon (según jurisdicción)
- Funciones: Transferencia de responsabilidad, cláusulas de devolución, seguimiento automático
- Cláusulas ejecutables: Devolución si no cumple cuidados, seguimiento obligatorio, prohibición de venta
- Audit: Todo contrato se registra en KIZUSHI con firma PQC

---

## 7. Consideraciones de Escalabilidad

### 7.1. Estrategias de Escalabilidad

| Dimensión | Estrategia | Implementación |
|-----------|------------|----------------|
| **Lectura** | Read models materializados | Elasticsearch para búsquedas de perfiles, PostgreSQL para queries transaccionales |
| **Escritura** | Event Sourcing + CQRS | Command side optimizado para escritura, Query side para lectura |
| **ML Matching** | Model serving escalable | TensorFlow Serving para algoritmo de matching con XAI |
| **Publication Firewall** | Content sanitization pipeline | Procesamiento asíncrono de sanitización antes de publicar |
| **Anti-Scraping** | Rate limiting + CAPTCHA + Token rotation | Kong rate limiting, Cloudflare protection |
| **Smart Contracts** | Blockchain Layer 2 | Polygon para adopciones (bajo costo, alta velocidad) |
| **Caché** | Multi-layer caching | Redis para perfiles públicos frecuentes, CDN para fotos |
| **Sharding** | Tenant-based sharding | Schema-per-tenant en PostgreSQL para aislamiento |
| **IoT Ingestion** | Time Series DB + Streaming | InfluxDB para métricas de seguimiento, Apache Kafka para streaming |
| **ZKP Generation** | Off-chain computation | Generación de ZKP en cliente, verificación en servidor |

### 7.2. Objetivos de Rendimiento

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **Latencia p95 (lectura perfil)** | < 100ms | Prometheus + Grafana |
| **Latencia p95 (cálculo matching)** | < 2s (con XAI) | AI metrics |
| **Latencia p95 (firma PQC)** | < 50ms | Application metrics |
| **Latencia Smart Contract** | < 30s (confirmación blockchain) | Blockchain metrics |
| **Latencia Publication Firewall** | < 500ms (sanitización) | Application metrics |
| **Throughput** | 500 req/s por instancia | Load testing (k6) |
| **Disponibilidad** | 99.9% uptime | Uptime monitoring |
| **Anti-Scraping detection** | < 1s (detección y bloqueo) | Security metrics |
| **ZKP generation (cliente)** | < 5s | Client metrics |
| **Emisión de VC de adopción** | < 5s (PDF firmado PQC) | Application metrics |

### 7.3. Límites y Cuotas

| Recurso | Límite por Tenant | Límite Global | Justificación |
|---------|-------------------|---------------|---------------|
| **Perfiles públicos activos** | 500 | 25,000 | Capacidad de coordinación |
| **Postulaciones por perfil/mes** | 100 | 5,000 | Prevención de spam |
| **Matching calculations/día** | 1,000 | 50,000 | Costo de ML |
| **Smart Contracts ejecutados/día** | 50 | 2,000 | Costo de transacciones blockchain |
| **Certificados VC emitidos/día** | 50 | 2,000 | Costo de firma PQC |
| **Consultas API por minuto** | 1,000 | 50,000 | Rate limiting por tenant |
| **ZKP generations por hora** | 100 | 5,000 | Costo computacional |
| **Fotos por seguimiento** | 20 | — | Almacenamiento en S3 |
| **Apadrinamientos activos** | 1,000 | 50,000 | Capacidad de gestión |

---

## 8. ADRs del Motor

### 8.1. ADR-MAT-001: ML Matching con 50+ Variables y Explicabilidad (XAI)

- **Estado**: Aceptado
- **Contexto**: El matching entre equino y adoptante debe ser objetivo, basado en datos, y explicable para generar confianza
- **Decisión**: Implementar algoritmo de ML con 50+ variables (experiencia, instalaciones, clima, estilo de vida, comportamiento del equino, etc.) con explicabilidad obligatoria (XAI) para cada recomendación
- **Consecuencias**:
  - ✅ Matching objetivo y basado en datos
  - ✅ Explicabilidad genera confianza en adoptantes y coordinadores
  - ✅ Cumplimiento AI Act (UE) para sistemas de alto riesgo
  - ⚠️ Requiere dataset diverso de adopciones exitosas/fallidas
  - ⚠️ Complejidad de implementación de XAI
  - ⚠️ La IA solo recomienda; humano siempre decide

### 8.2. ADR-MAT-002: Publication Firewall para Sanitización Automática de Datos Sensibles

- **Estado**: Aceptado
- **Contexto**: Los perfiles públicos deben proteger ubicación de equinos rescatados, identidad de denunciantes y datos médicos sensibles
- **Decisión**: Implementar Publication Firewall que sanitiza automáticamente datos sensibles antes de publicar, con reglas configurables y revisión manual para casos complejos
- **Consecuencias**:
  - ✅ Protección de equinos rescatados y denunciantes
  - ✅ Cumplimiento GDPR/Ley 25.326 nativo
  - ✅ Transparencia pública manteniendo privacidad
  - ⚠️ Complejidad de detección de datos sensibles
  - ⚠️ Falsos positivos pueden ocultar información relevante
  - ⚠️ Requiere revisión manual para casos complejos

### 8.3. ADR-MAT-003: Smart Contracts para Adopciones con Cláusulas Automáticas

- **Estado**: Aceptado
- **Contexto**: Las adopciones necesitan cláusulas ejecutables automáticamente (devolución, seguimiento, prohibición de venta)
- **Decisión**: Implementar Smart Contracts en blockchain (Polygon) para gestionar adopciones con cláusulas automáticas y trazabilidad inmutable
- **Consecuencias**:
  - ✅ Cláusulas ejecutadas automáticamente sin intermediarios
  - ✅ Trazabilidad inmutable de adopciones
  - ✅ Transparencia total para todas las partes
  - ⚠️ Complejidad de implementación de Smart Contracts
  - ⚠️ Costo de transacciones blockchain (mitigado con Layer 2)
  - ⚠️ Requiere educación legal sobre blockchain

### 8.4. ADR-MAT-004: Anti-Scraping para Protección de Perfiles Públicos

- **Estado**: Aceptado
- **Contexto**: Los perfiles de equinos son objetivo de scraping para fraude de identidad, venta ilegal o acoso
- **Decisión**: Implementar sistema anti-scraping con rate limiting, CAPTCHA, token rotation y detección de patrones de scraping
- **Consecuencias**:
  - ✅ Protección de perfiles contra uso malicioso
  - ✅ Prevención de fraude de identidad equina
  - ✅ Protección de ubicación de equinos rescatados
  - ⚠️ Puede afectar experiencia de usuarios legítimos
  - ⚠️ Requiere mantenimiento constante de reglas
  - ⚠️ Costo de infraestructura de protección

### 8.5. ADR-MAT-005: ZKP para Privacidad de Adoptantes y Donantes

- **Estado**: Aceptado
- **Contexto**: Adoptantes y donantes necesitan privacidad en sus datos personales mientras mantienen transparencia en el proceso
- **Decisión**: Implementar Zero-Knowledge Proofs (zk-STARKs) para que adoptantes/donantes prueben consentimiento y elegibilidad sin revelar datos personales
- **Consecuencias**:
  - ✅ Privacidad real de adoptantes y donantes
  - ✅ Transparencia verificable sin exposición de datos
  - ✅ Cumplimiento GDPR/LGPD nativo
  - ⚠️ Complejidad criptográfica alta
  - ⚠️ Overhead computacional de ZKP
  - ⚠️ Requiere educación de usuarios sobre ZKP

### 8.6. ADR-MAT-006: Período de Prueba Obligatorio (30-90 días) con Seguimiento Estructurado

- **Estado**: Aceptado
- **Contexto**: Las adopciones sin período de prueba tienen alta tasa de reincidencia; se necesita seguimiento estructurado
- **Decisión**: Implementar período de prueba obligatorio de 30-90 días con hitos de seguimiento programados (7, 30, 90, 180, 365 días) y alertas automáticas de reincidencia
- **Consecuencias**:
  - ✅ Reducción de reincidencias en adopciones
  - ✅ Detección temprana de problemas
  - ✅ Soporte proactivo a adoptantes
  - ⚠️ Requiere recursos de coordinadores para seguimiento
  - ⚠️ Adoptantes pueden percibir como invasivo
  - ⚠️ Costo de monitoreo IoT y reportes

### 8.7. ADR-MAT-007: Detección de Reincidencia con ML Predictivo y Computer Vision

- **Estado**: Aceptado
- **Contexto**: La reincidencia (retorno de equino) es costosa y traumática; se necesita detección temprana
- **Decisión**: Implementar ML Predictivo para analizar patrones de reportes y Computer Vision para detectar señales preocupantes en fotos (desnutrición, lesiones, condiciones de vivienda)
- **Consecuencias**:
  - ✅ Detección temprana de problemas antes de crisis
  - ✅ Intervención proactiva para prevenir reincidencia
  - ✅ Protección del bienestar del equino
  - ⚠️ Requiere dataset de reincidencias para entrenamiento
  - ⚠️ Falsos positivos pueden generar desconfianza
  - ⚠️ Privacidad de adoptantes (mitigado con ZKP)

---

## 9. Referencias Cruzadas

### 9.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **EPIC 06 README** | `06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/00_README.md` | Índice del EPIC |
| **Domain Model** | `06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/01_EPIC_Domain_Model.md` | Modelo detallado |
| **Matching Algorithm** | `06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/02_MAT_Matching_Algorithm.md` | Algoritmo de matching |
| **Business Rules** | `06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/03_Business_Rules_Catalog.md` | Reglas BR-MAT-XXX |
| **Pre-Adoption Standards** | `06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/04_Pre_Adoption_Standards.md` | Estándares de pre-adopción |
| **Data Dictionary** | `06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/05_Data_Dictionary.md` | Diccionario de datos |
| **API Contract** | `06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/06_API_Contract_OpenAPI.md` | Especificación OpenAPI completa |
| **Post-Adoption Followup Strategy** | `06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/11_Post_Adoption_Followup_Strategy.md` | Estrategia de seguimiento |
| **SHUGO Integration** | `00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md` | Contrato de integración |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Principios de IA responsable |
| **System Architecture** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura general |

### 9.2. UCs del Motor MATCH

| UC ID | Nombre | Prioridad MVP | Tecnologías Clave |
|-------|--------|---------------|-------------------|
| **MAT-01** | Preparar Equino para Adopción (Checklist de Aptitud) | 🔴 Sí | Integración KAIFUKU/SHŪTEN |
| **MAT-02** | Publicar Perfil Público de Adopción con Visibilidad Controlada | 🔴 Sí | Publication Firewall, ZKP, Anti-Scraping |
| **MAT-03** | Gestionar Lista de Espera de Adoptantes | 🟡 Fase 2 | ML de priorización |
| **MAT-04** | Gestionar Donaciones Vinculadas a Equinos Específicos | 🔴 Sí | Smart Contracts, ZKP |
| **MAT-05** | Gestionar Postulaciones con Pre-screening Automatizado | 🔴 Sí | ML, KYC/KYB |
| **MAT-06** | Ejecutar Entrevista Estructurada Pre-Adopción | 🔴 Sí | ML de evaluación |
| **MAT-07** | Gestionar Curso Obligatorio Pre-Adopción | 🟡 Fase 2 | LMS integration |
| **MAT-08** | Ejecutar Algoritmo de Matching con Score de Compatibilidad | 🔴 Sí | ML Matching, XAI |
| **MAT-09** | Registrar Visita Pre-Adopción y Evaluación del Entorno | 🔴 Sí | IoT, Computer Vision |
| **MAT-10** | Formalizar Adopción con Contrato Digital y Firma Electrónica | 🔴 Sí | Smart Contracts, PQC |
| **MAT-11** | Gestionar Depósito de Garantía y Cláusulas Financieras | 🔴 Sí | Pasarelas de pago, Smart Contracts |
| **MAT-12** | Ejecutar Transferencia de Microchip y Registro a Nombre del Adoptante | 🔴 Sí | SENASA API, DIDs |
| **MAT-13** | Entregar Kit de Adopción Estandarizado | 🟡 Fase 2 | VC, Documentación |
| **MAT-14** | Gestionar Período de Prueba Post-Adopción (30-90 días) | 🔴 Sí | IoT, Automated reporting |
| **MAT-15** | Ejecutar Plan de Seguimiento con Hitos Fijos (7, 30, 90, 180, 365 días) | 🔴 Sí | Automated workflows |
| **MAT-16** | Gestionar Reportes Fotográficos y de Estado del Adoptante | 🟡 Fase 2 | Publication Firewall |
| **MAT-17** | Detectar y Gestionar Alertas de Reincidencia Temprana | 🔴 Sí | ML Predictivo, CV |
| **MAT-18** | Gestionar Reincidencia o Retorno del Equino al Sistema | 🔴 Sí | Integración RESCUE |
| **MAT-19** | Gestionar Apadrinamiento Económico (Sin Adopción) | 🔴 Sí | Smart Contracts, ZKP |
| **MAT-20** | Gestionar Adopción Internacional con Requisitos Sanitarios | 🟡 Fase 2 | FHIR, APIs oficiales |

### 9.3. Motores Relacionados

| Motor | Relación con MATCH | Tipo de Integración | Tecnologías |
|-------|---------------------|---------------------|-------------|
| **UMA** | Proporciona identidad del equino; ejecuta transferencia de propietario | API REST (GET /equinos/{id}, POST /transferencias) | DIDs |
| **KAIFUKU** | Emite VC de aptitud para adopción | Event (CertificadoEmitido) | W3C VC, PQC |
| **SHŪTEN** | Emite VC de aptitud para retiro/adopción | Event (CertificadoEmitido) | W3C VC, PQC |
| **VITA** | Emite certificados sanitarios para adopción internacional | API REST (GET /certificados) | FHIR |
| **TENPO** | Proporciona instalaciones para visitas pre-adopción | API REST (POST /instalaciones/reservar) | IoT |
| **HITO** | Verifica adoptante (KYC/KYB + inhabilitados) | SHUGO IAM (OIDC) | KYC/KYB |
| **OMOTE** | Publica perfil público con Publication Firewall | API REST (POST /perfiles) | Anti-Scraping |
| **HOUSHI** | Consulta marco legal de adopción | API REST (GET /legislacion) | Smart Contracts |
| **KIZUSHI** | Sella todos los eventos de MATCH | Event Sourcing (hash encadenado) | SHA-512, ML-DSA |
| **TSUNAGU** | Integra con SENASA para adopción internacional | API REST (SENASA) | FHIR |
| **AI Platform** | Ejecuta algoritmo de matching con XAI | gRPC / Event-driven | ML Matching, XAI |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento de arquitectura del motor MATCH |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de ML Matching con 50+ variables y explicabilidad (XAI), Publication Firewall para sanitización de datos sensibles, Smart Contracts para adopciones con cláusulas automáticas, Zero-Knowledge Proofs para privacidad de adoptantes y donantes, Anti-Scraping para protección de perfiles, criptografía post-cuántica (firmas híbridas Ed25519 + ML-DSA) para contratos y certificados, ML Predictivo y Computer Vision para detección de reincidencia, período de prueba obligatorio (30-90 días) con seguimiento estructurado, apadrinamiento con Smart Contracts y ZKP, donaciones vinculadas con transparencia ZKP, adopción internacional con integración FHIR y APIs SENASA. Actualización de API a v2, nuevos eventos de dominio (15 eventos), nuevos ADRs (001-007). |

---

## 📎 Anexos

- **Anexo A:** Especificación completa de API (`06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/06_API_Contract_OpenAPI.md`)
- **Anexo B:** Catálogo de reglas de negocio (`06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/03_Business_Rules_Catalog.md`)
- **Anexo C:** Algoritmo de Matching (`06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/02_MAT_Matching_Algorithm.md`)
- **Anexo D:** Contrato de integración con SHUGO IAM (`00_Global/C_Seguridad_Datos/HAYATE_SHUGO_Integration_Contract.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`)
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`)
- **Anexo G:** Estándares de Pre-Adopción (`06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/04_Pre_Adoption_Standards.md`)
- **Anexo H:** Estrategia de Seguimiento Post-Adopción (`06_EPIC_Adopcion_Apadrinamiento_y_Seguimiento/11_Post_Adoption_Followup_Strategy.md`)

---

<div align="center">
<i>MATCH — "Encuentro" — El corazón del propósito social en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>