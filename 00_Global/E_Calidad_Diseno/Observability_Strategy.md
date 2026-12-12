# Observability Strategy — Estrategia de Observabilidad HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** E_Calidad_Diseño  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estrategia de Observabilidad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, arquitectos de software, auditores de compliance y equipos de operaciones  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Observabilidad](#2-principios-de-observabilidad)
- [3. Three Pillars of Observability](#3-three-pillars-of-observability)
- [4. OpenTelemetry: Estándar Unificado](#4-opentelemetry-estándar-unificado)
- [5. SLIs, SLOs y SLAs por Motor](#5-slis-slos-y-slas-por-motor)
- [6. Estrategia de Alerting](#6-estrategia-de-alerting)
- [7. AIOps y Detección de Anomalías](#7-aiops-y-detección-de-anomalías)
- [8. Dashboards y Visualización](#8-dashboards-y-visualización)
- [9. Costos de Observabilidad (FinOps)](#9-costos-de-observabilidad-finops)
- [10. Integración con KIZUSHI para Audit Trail](#10-integración-con-kizushi-para-audit-trail)
- [11. Observabilidad en Edge y Offline](#11-observabilidad-en-edge-y-offline)
- [12. ADRs de Observabilidad](#12-adrs-de-observabilidad)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Observability Strategy** define cómo HAYATE implementa la observabilidad completa del sistema: desde los 17 motores de dominio y 2 motores transversales, pasando por la infraestructura multi-región, hasta los dispositivos edge en campo. Es el documento que garantiza que **podemos entender el comportamiento interno del sistema a partir de sus salidas externas**, sin necesidad de instrumentación ad-hoc ni debugging reactivo.

### 1.2. Alcance

Este documento cubre:

- ✅ **Three Pillars**: Logs, métricas y traces unificados con OpenTelemetry
- ✅ **SLIs/SLOs/SLAs** definidos por motor y componente crítico
- ✅ **Alerting inteligente** con escalación automática y AIOps
- ✅ **Dashboards** operacionales, de negocio y de compliance
- ✅ **Costos de observabilidad** con estrategia FinOps
- ✅ **Audit trail** integrado con KIZUSHI WORM + PQC + LTV
- ✅ **Edge observability** para dispositivos offline (KIDŌ)
- ✅ **Detección de anomalías** con ML y patrones predictivos

### 1.3. Por qué Observabilidad (no solo Monitoreo)

| Aspecto | Monitoreo Tradicional | Observabilidad HAYATE |
|---------|----------------------|----------------------|
| **Enfoque** | ¿Está funcionando? | ¿Por qué se comporta así? |
| **Preguntas** | Conocidas de antemano | Exploratorias e impredecibles |
| **Datos** | Métricas agregadas | Logs + Métricas + Traces correlacionados |
| **Respuesta** | Dashboards estáticos | Query ad-hoc sobre datos crudos |
| **Incidentes** | Reactivo (alerta → investigar) | Proactivo (anomalía → prevenir) |
| **Contexto** | Aislado por componente | Correlacionado end-to-end |
| **Edge/Offline** | No soportado | Nativo con sync diferido |

---

## 2. Principios de Observabilidad

### 2.1. Los 10 Principios de Observabilidad HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **O1** | **Instrumentation by Default** | Todo servicio emite telemetría desde el primer commit | OpenTelemetry auto-instrumentation |
| **O2** | **Correlation over Collection** | Logs, métricas y traces se correlacionan, no se acumulan | Trace ID propagado end-to-end |
| **O3** | **High Cardinality is OK** | Aceptar dimensiones de alta cardinalidad (tenant, user, equino) | ClickHouse/Prometheus con labels |
| **O4** | **Sampling with Purpose** | Muestreo inteligente, no aleatorio | Tail-based sampling para errores |
| **O5** | **Context is King** | Cada telemetry lleva contexto de negocio | Custom attributes: tenant_id, equino_id, epic |
| **O6** | **SLO-Driven** | Las alertas se basan en SLOs, no en thresholds arbitrarios | Error budget policies |
| **O7** | **Observability as Code** | Dashboards, alertas y SLOs versionados en Git | Terraform + Grafana provisioning |
| **O8** | **Privacy-Aware Telemetry** | No emitir PII en logs/traces | Data masking + ZKP para datos sensibles |
| **O9** | **Edge-Native** | Dispositivos offline generan y almacenan telemetría local | KIDŌ sync diferido con CRDTs |
| **O10** | **Cost-Conscious** | Observabilidad tiene costo; optimizar sin perder valor | Retención por tier, sampling adaptativo |

### 2.2. Comparación: Stack de Observabilidad

```plantuml
@startuml Observability_Stack
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Stack de Observabilidad — HAYATE (疾風)

package "📊 Metrics" {
    rectangle "Prometheus\n(Time Series DB)" as Prometheus
    rectangle "Thanos\n(Long-term storage)" as Thanos
    rectangle "Grafana\n(Dashboards)" as Grafana
}

package "📝 Logs" {
    rectangle "OpenTelemetry Collector" as OTelCollector
    rectangle "Loki\n(Log aggregation)" as Loki
    rectangle "Elasticsearch\n(Full-text search)" as ES
}

package "🔗 Traces" {
    rectangle "Jaeger\n(Distributed tracing)" as Jaeger
    rectangle "Tempo\n(Backend storage)" as Tempo
    rectangle "OpenTelemetry SDK" as OTelSDK
}

package "🤖 AIOps" {
    rectangle "Anomaly Detection\n(ML models)" as AnomalyML
    rectangle "Root Cause Analysis" as RCA
    rectangle "Predictive Alerting" as Predictive
}

package "📱 Edge" {
    rectangle "KIDŌ Local Store\n(SQLCipher)" as KidoLocal
    rectangle "Sync Queue" as SyncQueue
    rectangle "Deferred Telemetry" as Deferred
}

OTelSDK --> OTelCollector : "Export"
OTelCollector --> Prometheus : "Metrics"
OTelCollector --> Loki : "Logs"
OTelCollector --> Jaeger : "Traces"

Prometheus --> Thanos : "Long-term"
Thanos --> Grafana : "Query"
Loki --> Grafana : "Query"
Jaeger --> Grafana : "Query via Tempo"

AnomalyML --> Prometheus : "Read metrics"
RCA --> Jaeger : "Read traces"
Predictive --> Grafana : "Alert rules"

KidoLocal --> SyncQueue : "Store locally"
SyncQueue --> Deferred : "When online"
Deferred --> OTelCollector : "Sync batch"

@enduml
```

---

## 3. Three Pillars of Observability

### 3.1. Logs: Registro Estructurado

**Estándar: JSON estructurado con OpenTelemetry Logs**

```json
{
  "timestamp": "2026-12-10T14:30:00.123Z",
  "level": "INFO",
  "service": "hayate-uma",
  "version": "2.1.0",
  "environment": "production",
  "region": "us-east-1",
  "tenant_id": "tenant-123",
  "trace_id": "abc123def456",
  "span_id": "span789",
  "actor_id": "user-456",
  "equino_id": "550e8400-e29b-41d4-a716-446655440000",
  "epic": "UMA",
  "message": "Equino registrado exitosamente",
  "operation": "POST /v1/equinos",
  "duration_ms": 145,
  "http.status_code": 201,
  "attributes": {
    "microchip": "012345678901234",
    "estado_vital": "Activo"
  }
}
```

**Niveles de Log:**

| Nivel | Uso | Ejemplo | Retención |
|-------|-----|---------|-----------|
| **TRACE** | Debug detallado | "SQL query executed in 5ms" | 7 días |
| **DEBUG** | Información de desarrollo | "Cache miss for key X" | 7 días |
| **INFO** | Operaciones normales | "Equino registrado" | 90 días |
| **WARN** | Anomalías no críticas | "Rate limit approaching" | 180 días |
| **ERROR** | Errores recuperables | "Database connection timeout" | 1 año |
| **FATAL** | Errores no recuperables | "Out of memory" | 7 años |
| **AUDIT** | Acciones de auditoría | "User X accessed record Y" | Permanente (KIZUSHI WORM) |

**Reglas de Log:**

1. **Nunca loguear PII** sin masking (emails, teléfonos, direcciones)
2. **Siempre incluir** trace_id, span_id, tenant_id, service
3. **Usar structured logging** (JSON), nunca string concatenation
4. **Loguear en inglés** para consistencia internacional
5. **Niveles apropiados**: no usar ERROR para warnings
6. **Contexto de negocio**: incluir equino_id, actor_id cuando aplique

### 3.2. Métricas: Medidas Cuantitativas

**Tipos de Métricas:**

| Tipo | Descripción | Ejemplo en HAYATE |
|------|-------------|-------------------|
| **Counter** | Valor que solo incrementa | `http_requests_total{method="POST", status="201"}` |
| **Gauge** | Valor que sube y baja | `active_connections{service="uma"}` |
| **Histogram** | Distribución de valores | `http_request_duration_seconds{service="uma"}` |
| **Summary** | Percentiles pre-calculados | `api_latency_p95{endpoint="/equinos"}` |

**Métricas RED (para servicios):**

```
# Request rate
rate(http_requests_total{service="uma"}[5m])

# Error rate
sum(rate(http_requests_total{service="uma", status=~"5.."}[5m])) 
/ 
sum(rate(http_requests_total{service="uma"}[5m]))

# Duration (latency)
histogram_quantile(0.95, 
  rate(http_request_duration_seconds_bucket{service="uma"}[5m]))
```

**Métricas USE (para infraestructura):**

```
# Utilization
node_cpu_seconds_total{mode="idle"} / node_cpu_seconds_total

# Saturation
node_load1 / count(node_cpu_seconds_total{mode="idle"})

# Errors
node_network_receive_errs_total
```

**Métricas de Negocio HAYATE:**

| Métrica | Descripción | Frecuencia |
|---------|-------------|------------|
| `equinos_registrados_total` | Total de equinos registrados | Counter |
| `adopciones_completadas_total` | Adopciones exitosas | Counter |
| `donaciones_procesadas_total` | Donaciones procesadas | Counter |
| `rescates_activos` | Rescates en curso | Gauge |
| `reincidencia_rate` | Tasa de reincidencia | Gauge |
| `qol_score_avg` | Score promedio de calidad de vida | Gauge |
| `nps_score` | Net Promoter Score | Gauge |
| `mrr_usd` | Monthly Recurring Revenue | Gauge |

### 3.3. Traces: Seguimiento de Requests

**Estructura de Trace:**

```
Trace: abc123def456
├── Span: API Gateway (150ms)
│   ├── Span: UMA Service (120ms)
│   │   ├── Span: PostgreSQL Query (45ms)
│   │   ├── Span: Crypto Module - PQC Sign (30ms)
│   │   └── Span: KIZUSHI Event Store (25ms)
│   └── Span: NOTIFY Service (20ms)
│       └── Span: Email Provider API (15ms)
└── Span: Background Job - Digital Twin Update (80ms)
    └── Span: ML Inference (60ms)
```

**Propagación de Contexto:**

```http
GET /v1/equinos/550e8400 HTTP/1.1
traceparent: 00-abc123def456-span789-01
tracestate: hayate=tenant-123:uma:v2.1
X-Hayate-Tenant-Id: tenant-123
X-Hayate-Request-Id: req-abc123
```

**Atributos Custom en Spans:**

| Atributo | Tipo | Ejemplo |
|----------|------|---------|
| `hayate.tenant_id` | string | "tenant-123" |
| `hayate.epic` | string | "UMA" |
| `hayate.actor_id` | string | "user-456" |
| `hayate.equino_id` | string | "550e8400-..." |
| `hayate.operation` | string | "registrar_equino" |
| `hayate.pqc_signature` | boolean | true |
| `hayate.zkp_verified` | boolean | true |
| `hayate.offline_sync` | boolean | false |

---

## 4. OpenTelemetry: Estándar Unificado

### 4.1. Arquitectura OpenTelemetry

```plantuml
@startuml OpenTelemetry_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura OpenTelemetry — HAYATE (疾風)

package "📱 Application Layer" {
    rectangle "UMA Service" as UMA
    rectangle "VITA Service" as VITA
    rectangle "RESCUE Service" as RESCUE
    rectangle "KIDŌ Mobile" as KIDO
}

package "🔌 SDK Layer" {
    rectangle "OTel SDK\n(Auto-instrumentation)" as SDK
    rectangle "OTel API\n(Manual instrumentation)" as API
}

package "📤 Export Layer" {
    rectangle "OTel Collector\n(Gateway)" as Collector
    rectangle "Processors\n(Batch, Filter, Transform)" as Processors
    rectangle "Exporters\n(Prometheus, OTLP, Loki)" as Exporters
}

package "📊 Backend Layer" {
    rectangle "Prometheus + Thanos" as Prometheus
    rectangle "Loki + Elasticsearch" as Loki
    rectangle "Tempo + Jaeger" as Tempo
    rectangle "Grafana (Unified)" as Grafana
}

UMA --> SDK : "Auto-instrument"
VITA --> SDK : "Auto-instrument"
RESCUE --> SDK : "Auto-instrument"
KIDO --> API : "Manual (offline)"

SDK --> API : "Fallback"
API --> Collector : "OTLP/gRPC"
Collector --> Processors : "Process"
Processors --> Exporters : "Export"

Exporters --> Prometheus : "Metrics"
Exporters --> Loki : "Logs"
Exporters --> Tempo : "Traces"

Prometheus --> Grafana
Loki --> Grafana
Tempo --> Grafana

@enduml
```

### 4.2. Configuración del Collector

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    send_batch_size: 10000
    timeout: 10s
  
  filter:
    logs:
      include:
        match_type: strict
        log_levels:
          - INFO
          - WARN
          - ERROR
          - FATAL
          - AUDIT
  
  attributes:
    actions:
      - key: hayate.environment
        value: "production"
        action: upsert
      - key: hayate.version
        value: "${HAYATE_VERSION}"
        action: upsert

exporters:
  prometheusremotewrite:
    endpoint: "https://prometheus.hayate.io/api/v1/write"
  
  loki:
    endpoint: "https://loki.hayate.io/loki/api/v1/push"
    labels:
      - service
      - environment
      - tenant_id
  
  otlp:
    endpoint: "tempo.hayate.io:4317"
    tls:
      insecure: false

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [prometheusremotewrite]
    
    logs:
      receivers: [otlp]
      processors: [batch, filter, attributes]
      exporters: [loki]
    
    traces:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [otlp]
```

### 4.3. Instrumentation por Lenguaje

**Node.js (NestJS):**
```typescript
import { NodeSDK } from '@opentelemetry/sdk-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-grpc';
import { PrometheusExporter } from '@opentelemetry/exporter-prometheus';

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({
    url: 'http://otel-collector:4317'
  }),
  metricExporter: new PrometheusExporter({
    port: 9464
  }),
  serviceName: 'hayate-uma',
  resource: new Resource({
    'hayate.epic': 'UMA',
    'hayate.version': '2.1.0'
  })
});

sdk.start();
```

**Python (FastAPI):**
```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider(
    resource=Resource.create({
        "service.name": "hayate-vita",
        "hayate.epic": "VITA"
    })
)
provider.add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="otel-collector:4317"))
)
trace.set_tracer_provider(provider)
```

**Go (gRPC):**
```go
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
    "go.opentelemetry.io/otel/sdk/resource"
)

exporter, _ := otlptracegrpc.New(ctx,
    otlptracegrpc.WithEndpoint("otel-collector:4317"),
)

tp := sdktrace.NewTracerProvider(
    sdktrace.WithBatcher(exporter),
    sdktrace.WithResource(resource.NewWithAttributes(
        semconv.SchemaURL,
        semconv.ServiceNameKey.String("hayate-rescue"),
        attribute.String("hayate.epic", "RESCUE"),
    )),
)
otel.SetTracerProvider(tp)
```

---

## 5. SLIs, SLOs y SLAs por Motor

### 5.1. Definiciones

| Término | Definición | Ejemplo HAYATE |
|---------|------------|----------------|
| **SLI** (Service Level Indicator) | Métrica que mide un aspecto del servicio | Latencia p95 de POST /equinos |
| **SLO** (Service Level Objective) | Target interno para el SLI | Latencia p95 < 200ms |
| **SLA** (Service Level Agreement) | Compromiso externo con penalización | 99.9% uptime o crédito |
| **Error Budget** | 100% - SLO; margen de error aceptable | 0.1% = 43 min/mes |

### 5.2. SLIs por Categoría de Motor

**Motores Críticos (P0):**

| Motor | SLI | SLO | Error Budget/Mes |
|-------|-----|-----|------------------|
| **UMA** | Disponibilidad | 99.99% | 4.3 min |
| **UMA** | Latencia p95 (read) | < 100ms | — |
| **UMA** | Latencia p95 (write) | < 200ms | — |
| **VITA** | Disponibilidad | 99.99% | 4.3 min |
| **VITA** | Latencia p95 (HC query) | < 100ms | — |
| **RESCUE** | Disponibilidad | 99.99% | 4.3 min |
| **RESCUE** | Sync success rate (offline) | 99.95% | 21 min |
| **KIZUSHI** | Event sealing latency | < 50ms | — |
| **KIZUSHI** | WORM durability | 99.999999999% | — |
| **HITO** | Auth success rate | 99.99% | 4.3 min |
| **HITO** | Token validation latency | < 50ms | — |

**Motores Importantes (P1):**

| Motor | SLI | SLO | Error Budget/Mes |
|-------|-----|-----|------------------|
| **MATCH** | Disponibilidad | 99.95% | 21 min |
| **MATCH** | ML matching latency | < 500ms | — |
| **OMOTE** | Disponibilidad | 99.95% | 21 min |
| **OMOTE** | Core Web Vitals (LCP) | < 2.5s | — |
| **TENPO** | Disponibilidad | 99.9% | 43 min |
| **TENPO** | IoT ingestion latency | < 1s | — |
| **HOUSHI** | Disponibilidad | 99.95% | 21 min |
| **HOUSHI** | ZKP verification latency | < 2s | — |
| **MEMORIA** | Disponibilidad | 99.95% | 21 min |
| **MEMORIA** | PQC signature latency | < 100ms | — |

**Motores Secundarios (P2):**

| Motor | SLI | SLO | Error Budget/Mes |
|-------|-----|-----|------------------|
| **KAIFUKU** | Disponibilidad | 99.9% | 43 min |
| **SHŪTEN** | Disponibilidad | 99.9% | 43 min |
| **VAL** | Disponibilidad | 99.9% | 43 min |
| **TSUNAGU** | Disponibilidad | 99.9% | 43 min |
| **KIDŌ** | Sync success rate | 99.9% | 43 min |
| **KIZUNA** | Policy evaluation latency | < 50ms | — |
| **NOTIFY** | Delivery rate | 99.5% | 2.1 horas |

### 5.3. SLOs de Negocio

| SLI de Negocio | SLO | Medición |
|----------------|-----|----------|
| **Tiempo de onboarding de santuario** | < 90 días | Time-to-Value |
| **Tasa de adopción exitosa** | > 95% | Adopciones sin reincidencia / total |
| **Tiempo de respuesta a emergencias** | < 30 min | Desde alerta a equipo en ruta |
| **Disponibilidad de portal de donaciones** | 99.99% | Uptime de OMOTE payments |
| **Precisión de ML matching** | > 85% | Adopciones exitosas / total matching |
| **Satisfacción de usuarios (NPS)** | > 60 | Encuestas trimestrales |

### 5.4. Error Budget Policy

```yaml
# error-budget-policy.yaml
slo:
  name: "UMA Availability"
  target: 99.99
  window: "30d"
  
burn_rate_alerts:
  - name: "Critical burn rate"
    threshold: 14.4  # 14.4x = 5% budget en 1h
    severity: "P0"
    actions:
      - "Page on-call SRE"
      - "Freeze deployments"
      - "Invoke war room"
  
  - name: "High burn rate"
    threshold: 6  # 6x = 5% budget en 6h
    severity: "P1"
    actions:
      - "Notify team Slack"
      - "Review recent deploys"
  
  - name: "Medium burn rate"
    threshold: 2  # 2x = 5% budget en 24h
    severity: "P2"
    actions:
      - "Log incident"
      - "Schedule review"

exhaustion_policy:
  when_budget_exhausted:
    - "Halt feature deployments"
    - "Only bug fixes allowed"
    - "Daily review with CTO"
  recovery:
    - "Budget resets after 30d window"
    - "Post-mortem required"
```

---

## 6. Estrategia de Alerting

### 6.1. Principios de Alerting

1. **Alertas accionables**: Cada alerta debe tener un runbook claro
2. **Sin fatiga de alertas**: Máximo 5 alertas/noche por on-call
3. **Basadas en SLOs**: No en thresholds arbitrarios
4. **Escalonamiento inteligente**: P3 → P2 → P1 → P0 automático
5. **Deduplicación**: Mismo root cause = una sola alerta

### 6.2. Matriz de Alertas

| Severidad | Tiempo de Respuesta | Canal | Ejemplo |
|-----------|---------------------|-------|---------|
| **P0 - Critical** | < 15 min | PagerDuty + SMS + Call | Site down, data breach, PQC failure |
| **P1 - High** | < 30 min | PagerDuty + Slack | SLO breach > 5%, payment failures |
| **P2 - Medium** | < 2 hours | Slack + Email | Elevated error rate, latency degradation |
| **P3 - Low** | < 24 hours | Email | Non-critical warnings, capacity planning |
| **P4 - Info** | Next business day | Dashboard only | Info logs, routine metrics |

### 6.3. Alert Rules (Prometheus)

```yaml
# alerts/slo-alerts.yaml
groups:
  - name: hayate-slo-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) 
          / 
          sum(rate(http_requests_total[5m])) > 0.01
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }} for {{ $labels.service }}"
          runbook: "https://runbooks.hayate.io/high-error-rate"
      
      - alert: HighLatencyP95
        expr: |
          histogram_quantile(0.95, 
            rate(http_request_duration_seconds_bucket[5m])) > 0.5
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High p95 latency"
          description: "P95 latency is {{ $value }}s for {{ $labels.service }}"
      
      - alert: SLOBurnRateCritical
        expr: |
          (1 - (sum(rate(http_requests_total{status=~"5.."}[1h])) 
          / sum(rate(http_requests_total[1h])))) 
          < 0.999
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Critical SLO burn rate"
          description: "Burning error budget at 14.4x rate"
      
      - alert: DiskSpaceLow
        expr: node_filesystem_avail_bytes / node_filesystem_size_bytes < 0.1
        for: 1h
        labels:
          severity: warning
        annotations:
          summary: "Low disk space"
          description: "{{ $labels.instance }} has {{ $value | humanizePercentage }} disk available"
```

### 6.4. Escalación Automática

```plantuml
@startuml Alert_Escalation
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Escalación Automática de Alertas — HAYATE (疾風)

start

:Alerta generada\n(Prometheus/Grafana);

:Clasificación automática\n(severidad + SLO impact);

if (¿P0 - Critical?) then (Sí)
    :PagerDuty + SMS + Call\na on-call SRE;
    :Si no responde en 5 min\n→ escalar a SRE Manager;
    :Si no responde en 10 min\n→ escalar a CTO;
else (No)
    if (¿P1 - High?) then (Sí)
        :PagerDuty + Slack\na on-call SRE;
        :Si no responde en 15 min\n→ escalar a SRE Manager;
    else (No)
        :Slack + Email\nal equipo responsable;
    endif
endif

:On-call investiga\ncon runbook;

if (¿Resuelto en SLA?) then (Sí)
    :Cerrar alerta;
    :Log en KIZUSHI;
else (No)
    :Escalar a war room;
    :Incident Commander\nasignado;
endif

stop

@enduml
```

---

## 7. AIOps y Detección de Anomalías

### 7.1. Arquitectura AIOps

```plantuml
@startuml AIOps_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura AIOps — HAYATE (疾風)

package "📊 Data Sources" {
    rectangle "Metrics\n(Prometheus)" as Metrics
    rectangle "Logs\n(Loki)" as Logs
    rectangle "Traces\n(Tempo)" as Traces
    rectangle "Business Events\n(KIZUSHI)" as Events
}

package "🤖 ML Models" {
    rectangle "Anomaly Detection\n(Isolation Forest, LSTM)" as Anomaly
    rectangle "Root Cause Analysis\n(Graph neural networks)" as RCA
    rectangle "Predictive Alerting\n(Time series forecasting)" as Predictive
    rectangle "Log Pattern Mining\n(NLP clustering)" as LogMining
}

package "🎯 Actions" {
    rectangle "Auto-Remediation\n(Runbooks automatizados)" as Remediation
    rectangle "Smart Alerting\n(Deduplication + correlation)" as SmartAlert
    rectangle "Capacity Planning\n(Predictive scaling)" as Capacity
    rectangle "Incident Correlation\n(Link related alerts)" as Correlation
}

Metrics --> Anomaly : "Feed"
Logs --> LogMining : "Feed"
Traces --> RCA : "Feed"
Events --> Predictive : "Feed"

Anomaly --> SmartAlert : "Anomalies"
RCA --> Correlation : "Root causes"
Predictive --> Capacity : "Forecasts"
LogMining --> RCA : "Patterns"

SmartAlert --> Remediation : "Trigger"
Correlation --> Remediation : "Trigger"
Capacity --> Remediation : "Trigger"

@enduml
```

### 7.2. Modelos de ML para Observabilidad

| Modelo | Input | Output | Uso |
|--------|-------|--------|-----|
| **Isolation Forest** | Métricas multivariadas | Anomaly score (0-1) | Detección de anomalías en tiempo real |
| **LSTM Autoencoder** | Time series de métricas | Reconstruction error | Anomalías temporales complejas |
| **Graph Neural Network** | Topología de servicios | Root cause probability | RCA en microservicios |
| **Prophet/ARIMA** | Métricas históricas | Forecast + confidence interval | Predictive alerting |
| **BERT/NLP Clustering** | Logs no estructurados | Patrones + clusters | Log pattern mining |
| **Random Forest** | Features de incidentes | Severity prediction | Auto-clasificación de alertas |

### 7.3. Detección de Anomalías en Tiempo Real

```python
# anomaly_detection.py
from sklearn.ensemble import IsolationForest
import numpy as np

class MetricAnomalyDetector:
    def __init__(self, contamination=0.01):
        self.model = IsolationForest(
            contamination=contamination,
            random_state=42
        )
        self.features = [
            'request_rate',
            'error_rate',
            'latency_p50',
            'latency_p95',
            'latency_p99',
            'cpu_usage',
            'memory_usage',
            'disk_io'
        ]
    
    def fit(self, historical_data):
        """Train on 30 days of normal behavior"""
        X = historical_data[self.features]
        self.model.fit(X)
    
    def detect(self, current_metrics):
        """Detect anomalies in real-time"""
        X = np.array([current_metrics[self.features]])
        prediction = self.model.predict(X)
        score = self.model.decision_function(X)[0]
        
        is_anomaly = prediction[0] == -1
        confidence = abs(score)
        
        return {
            'is_anomaly': is_anomaly,
            'confidence': confidence,
            'score': score,
            'features': self.features
        }

# Usage
detector = MetricAnomalyDetector(contamination=0.01)
detector.fit(historical_30d_data)

anomaly = detector.detect(current_metrics)
if anomaly['is_anomaly'] and anomaly['confidence'] > 0.7:
    trigger_alert(
        severity='P1',
        message=f"Anomaly detected: {anomaly['score']}",
        context=anomaly
    )
```

---

## 8. Dashboards y Visualización

### 8.1. Dashboard Strategy

**Niveles de Dashboards:**

| Nivel | Audiencia | Frecuencia de Uso | Ejemplos |
|-------|-----------|-------------------|----------|
| **L1 - Executive** | CEO, Board | Semanal | MRR, NPS, equinos gestionados, adopciones |
| **L2 - Business** | Product, Marketing | Diario | Funnel de adopción, conversión de donantes |
| **L3 - Operational** | SRE, DevOps | Continuo | SLOs, error rates, latency, throughput |
| **L4 - Tactical** | Developers | Por incidente | Service-specific metrics, traces |
| **L5 - Compliance** | Auditores, Legal | Trimestral | Audit trail, access logs, PQC signatures |

### 8.2. Dashboard L3: Operational (SRE)

```json
{
  "dashboard": {
    "title": "HAYATE Operations - L3",
    "panels": [
      {
        "title": "SLO Compliance (30d)",
        "type": "gauge",
        "targets": [
          {
            "expr": "slo_compliance_ratio{service=~\"uma|vita|rescue\"}",
            "legendFormat": "{{service}}"
          }
        ]
      },
      {
        "title": "Error Budget Remaining",
        "type": "timeseries",
        "targets": [
          {
            "expr": "error_budget_remaining{service=\"uma\"}",
            "legendFormat": "UMA"
          }
        ]
      },
      {
        "title": "Request Rate by Service",
        "type": "timeseries",
        "targets": [
          {
            "expr": "sum(rate(http_requests_total[5m])) by (service)",
            "legendFormat": "{{service}}"
          }
        ]
      },
      {
        "title": "Latency Heatmap (p95)",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))",
            "legendFormat": "{{service}}"
          }
        ]
      },
      {
        "title": "Active Incidents",
        "type": "stat",
        "targets": [
          {
            "expr": "count(active_incidents) by (severity)",
            "legendFormat": "{{severity}}"
          }
        ]
      },
      {
        "title": "Multi-Region Health",
        "type": "geomap",
        "targets": [
          {
            "expr": "region_health_status{region=~\"us-east-1|eu-west-1|ap-southeast-1\"}"
          }
        ]
      }
    ]
  }
}
```

### 8.3. Dashboard L1: Executive

**Métricas clave:**

| Métrica | Target Actual | Target Año 1 | Target Año 3 |
|---------|---------------|--------------|--------------|
| **Santuarios activos** | 5 | 50 | 500 |
| **Equinos gestionados** | 200 | 2,000 | 50,000 |
| **Adopciones exitosas** | 0 | 200 | 5,000 |
| **Donantes recurrentes** | 0 | 1,000 | 20,000 |
| **MRR (USD)** | 0 | 15,000 | 300,000 |
| **NPS** | N/A | > 50 | > 65 |
| **System uptime** | N/A | 99.9% | 99.99% |
| **SLO compliance** | N/A | 95% | 99% |

---

## 9. Costos de Observabilidad (FinOps)

### 9.1. Distribución de Costos

| Componente | Costo Mensual | % del Total | Optimización |
|------------|---------------|-------------|--------------|
| **Prometheus + Thanos** | USD 800 | 18% | Retención por tier, downsampling |
| **Loki (Logs)** | USD 1,200 | 27% | Sampling, retención 90d hot |
| **Tempo (Traces)** | USD 600 | 14% | Tail-based sampling 10% |
| **Elasticsearch** | USD 500 | 11% | Index lifecycle management |
| **Grafana Cloud** | USD 400 | 9% | Dashboards compartidos |
| **Datadog (APM)** | USD 700 | 16% | Host-based pricing optimization |
| **PagerDuty** | USD 200 | 5% | On-call rotation optimization |
| **Total** | **USD 4,400** | **100%** | **Target: < USD 3,500** |

### 9.2. Estrategias de Optimización

| Estrategia | Ahorro Estimado | Complejidad | Implementación |
|------------|-----------------|-------------|----------------|
| **Log sampling (10% INFO)** | 30% en Loki | Baja | Configurar OTel processor |
| **Trace tail-based sampling** | 40% en Tempo | Media | Implementar sampler |
| **Metric aggregation (5m → 1h)** | 25% en Prometheus | Baja | Recording rules |
| **Log retention tiers** | 35% en storage | Media | Lifecycle policies |
| **Drop DEBUG logs in prod** | 20% en Loki | Baja | Filter processor |
| **Custom metrics pruning** | 15% en Prometheus | Media | Label cardinality review |

### 9.3. Cost per Motor

| Motor | Costo Observabilidad/mes | % del Total | Justificación |
|-------|-------------------------|-------------|---------------|
| **KIZUSHI** | USD 900 | 20% | WORM storage + audit logs permanentes |
| **VITA** | USD 600 | 14% | FHIR logs + confidential computing traces |
| **RESCUE** | USD 500 | 11% | Edge sync logs + offline telemetry |
| **UMA** | USD 400 | 9% | Identity events + PQC signature logs |
| **OMOTE** | USD 350 | 8% | High traffic + CDN logs |
| **MATCH** | USD 300 | 7% | ML model metrics + matching traces |
| **HITO** | USD 250 | 6% | Auth logs + consent tracking |
| **Otros 10 motores** | USD 1,100 | 25% | Distribuido |

---

## 10. Integración con KIZUSHI para Audit Trail

### 10.1. Flujo de Audit Trail

```plantuml
@startuml Audit_Trail_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Audit Trail — Observabilidad → KIZUSHI WORM

participant "Application\n(UMA/VITA/etc.)" as App
participant "OpenTelemetry\nCollector" as OTel
participant "Loki/Tempo\n(Hot storage)" as Hot
participant "KIZUSHI\n(WORM + PQC)" as KIZUSHI
participant "Grafana\n(Dashboards)" as Grafana

App -> OTel : "1. Emit log/trace\n(with audit=true attribute)"
OTel -> OTel : "2. Filter: audit logs only"
OTel -> Hot : "3. Store for 90 days\n(fast query)"
OTel -> KIZUSHI : "4. Forward to WORM\n(SHA-512 + PQC signature)"
KIZUSHI -> KIZUSHI : "5. Seal with hash chain\n(LTV enabled)"
KIZUSHI --> OTel : "6. Confirmation + event_id"

Grafana -> Hot : "7. Query recent logs\n(< 90 days)"
Grafana -> KIZUSHI : "8. Query audit logs\n(> 90 days or legal)"

note right of KIZUSHI
  **Inmutabilidad garantizada**
  - SHA-512 hash chain
  - Ed25519 + ML-DSA signatures
  - LTV (RFC 3126)
  - WORM storage
  - Validez legal 20+ años
end note

@enduml
```

### 10.2. Log Attributes para Audit

```json
{
  "audit": {
    "actor_id": "user-456",
    "actor_type": "Veterinario",
    "action": "UPDATE",
    "resource_type": "HistoriaClinica",
    "resource_id": "hc-789",
    "tenant_id": "tenant-123",
    "timestamp": "2026-12-10T14:30:00Z",
    "ip_address": "192.168.1.100",
    "user_agent": "HAYATE-Mobile/2.1.0",
    "changes": {
      "field": "diagnostico",
      "old_value": "[REDACTED]",
      "new_value": "[REDACTED]"
    },
    "justification": "Actualización post-consulta",
    "pqc_signature": "ML-DSA_signature_base64",
    "hash_sha512": "abc123..."
  }
}
```

### 10.3. Retención de Audit Logs

| Tipo de Log | Retención Hot | Retención WORM | Total |
|-------------|---------------|----------------|-------|
| **Accesos a datos clínicos** | 90 días | 20 años | 20 años + 90d |
| **Cambios en expedientes legales** | 90 días | Permanente | Permanente |
| **Firmas PQC de documentos** | 90 días | Permanente | Permanente |
| **Consentimientos ZKP** | 90 días | Permanente + 7 años | Permanente + 7 años |
| **Autenticaciones** | 90 días | 7 años | 7 años + 90d |
| **Operaciones financieras** | 90 días | 10 años | 10 años + 90d |
| **Logs operacionales** | 90 días | 1 año | 1 año + 90d |

---

## 11. Observabilidad en Edge y Offline

### 11.1. Arquitectura Edge Observability

```plantuml
@startuml Edge_Observability
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Observabilidad en Edge/Offline — KIDŌ + HAYATE

package "📱 Dispositivo Edge" {
    rectangle "Local Metrics Store\n(SQLite + CRDTs)" as LocalMetrics
    rectangle "Local Log Store\n(SQLCipher)" as LocalLogs
    rectangle "Trace Buffer\n(Ring buffer)" as TraceBuffer
    rectangle "Sync Queue\n(Pending telemetry)" as SyncQueue
}

package "☁️ Cloud Backend" {
    rectangle "OTel Collector" as Collector
    rectangle "Merge Engine\n(CRDT resolution)" as Merge
    rectangle "Time Alignment\n(NTP sync)" as TimeAlign
    rectangle "Deduplication" as Dedup
}

LocalMetrics --> SyncQueue : "Queue metrics"
LocalLogs --> SyncQueue : "Queue logs"
TraceBuffer --> SyncQueue : "Queue traces"

SyncQueue --> Collector : "When online\n(delta sync)"
Collector --> Merge : "Resolve conflicts"
Merge --> TimeAlign : "Align timestamps"
TimeAlign --> Dedup : "Remove duplicates"
Dedup --> Hot : "Store in Loki/Tempo"

note right of LocalMetrics
  **Almacenamiento local:**
  - Últimos 30 días
  - Cifrado AES-256-GCM
  - CRDTs para merge
end note

note right of SyncQueue
  **Priorización:**
  1. Errores críticos
  2. Audit logs
  3. Métricas de negocio
  4. Logs operacionales
end note

@enduml
```

### 11.2. Telemetría Offline

**Estructura de evento offline:**

```json
{
  "telemetry_id": "tel-abc123",
  "device_id": "device-456",
  "generated_at": "2026-12-10T14:30:00Z",
  "synced_at": null,
  "vector_clock": {
    "device-456": 142,
    "server": 1250
  },
  "type": "metric",
  "data": {
    "name": "edge_ai_inference_latency",
    "value": 287,
    "unit": "ms",
    "labels": {
      "model": "lesion_detection_v2",
      "equino_id": "550e8400-..."
    }
  },
  "signature": "Ed25519_signature",
  "priority": "high"
}
```

### 11.3. Estrategia de Sync

| Condición | Frecuencia de Sync | Tamaño de Batch | Prioridad |
|-----------|-------------------|-----------------|-----------|
| **WiFi + batería > 50%** | Cada 5 min | Ilimitado | Normal |
| **4G/5G + batería > 50%** | Cada 15 min | < 10 MB | Normal |
| **4G/5G + batería < 50%** | Cada 30 min | < 5 MB | Reducida |
| **3G** | Cada 60 min | < 2 MB | Mínima |
| **2G/Edge** | Cada 2 horas | < 500 KB | Solo errores críticos |
| **Offline** | N/A | Acumular local | — |
| **Batería < 20%** | Cada 2 horas | < 1 MB | Crítica (solo esencial) |

---

## 12. ADRs de Observabilidad

### 12.1. ADR-OBS-001: OpenTelemetry como Estándar Unificado

- **Estado**: Aceptado
- **Contexto**: Múltiples herramientas de observabilidad (Prometheus, Jaeger, ELK) crean silos de datos y complejidad operativa.
- **Decisión**: Adoptar OpenTelemetry como estándar único para traces, metrics y logs, con backends agnósticos.
- **Consecuencias**:
  - ✅ Vendor-neutral (no lock-in)
  - ✅ Correlación automática de traces con logs y métricas
  - ✅ Context propagation end-to-end
  - ⚠️ Overhead de instrumentation (~5% latency)
  - ⚠️ Requiere adopción en todos los 17 motores
  - ⚠️ Costo de storage de traces (sampling necesario)

### 12.2. ADR-OBS-002: SLO-Driven Alerting en lugar de Threshold Alerts

- **Estado**: Aceptado
- **Contexto**: Las alertas basadas en thresholds arbitrarios generan fatiga y no reflejan impacto real en usuarios.
- **Decisión**: Implementar alerting basado en SLOs con error budgets y burn rates.
- **Consecuencias**:
  - ✅ Alertas accionables y significativas
  - ✅ Reducción de fatiga de alertas (> 60% menos alertas)
  - ✅ Alineación con experiencia de usuario
  - ⚠️ Requiere definición cuidadosa de SLOs
  - ⚠️ Curva de aprendizaje para equipos
  - ⚠️ No cubre todos los escenarios (complementar con synthetic monitoring)

### 12.3. ADR-OBS-003: Tail-Based Sampling para Traces

- **Estado**: Aceptado
- **Contexto**: Almacenar 100% de traces es prohibitivamente caro; el sampling aleatorio pierde traces importantes.
- **Decisión**: Implementar tail-based sampling que preserva 100% de traces con errores y 10% de traces exitosos.
- **Consecuencias**:
  - ✅ Reducción de 70% en costos de storage
  - ✅ Preservación de traces críticos (errores, lentos)
  - ✅ Mejor signal-to-noise ratio
  - ⚠️ Complejidad de implementación (requiere collector centralizado)
  - ⚠️ Latencia adicional de decisión de sampling
  - ⚠️ No apto para debugging de problemas intermitentes raros

### 12.4. ADR-OBS-004: Audit Trail en KIZUSHI WORM con PQC + LTV

- **Estado**: Aceptado
- **Contexto**: Los logs de auditoría deben ser inmutables y mantener validez legal por 20+ años.
- **Decisión**: Todos los audit logs se sellan en KIZUSHI con hash SHA-512 encadenado, firma híbrida PQC (Ed25519 + ML-DSA) y LTV (RFC 3126).
- **Consecuencias**:
  - ✅ Validez legal 20+ años garantizada
  - ✅ Inmutabilidad criptográfica
  - ✅ Cumplimiento de ISO 27001, SOC 2, GDPR
  - ⚠️ Costo de WORM storage (3x vs. storage estándar)
  - ⚠️ Overhead de firma PQC en cada log de auditoría
  - ⚠️ Complejidad de gestión de LTV archives

### 12.5. ADR-OBS-005: Edge Observability con Sync Diferido

- **Estado**: Aceptado
- **Contexto**: Los dispositivos en campo (KIDŌ) operan offline pero deben generar telemetría para debugging y compliance.
- **Decisión**: Implementar almacenamiento local cifrado (SQLCipher) con CRDTs para sync diferido cuando hay conectividad.
- **Consecuencias**:
  - ✅ Observabilidad completa incluso offline
  - ✅ No pérdida de datos en campo
  - ✅ Compliance con audit trail en dispositivos edge
  - ⚠️ Complejidad de resolución de conflictos (CRDTs)
  - ⚠️ Storage limitado en dispositivo (30 días)
  - ⚠️ Timestamp alignment requiere NTP sync

### 12.6. ADR-OBS-006: Privacy-Aware Telemetry con Data Masking

- **Estado**: Aceptado
- **Contexto**: Los logs y traces pueden contener PII (datos de adoptantes, denunciantes, historiales clínicos).
- **Decisión**: Implementar data masking automático en OTel Collector para PII, con ZKP para datos ultrasensibles.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR, Ley 25.326, LGPD
  - ✅ Protección de denunciantes y datos clínicos
  - ✅ Telemetría útil sin comprometer privacidad
  - ⚠️ Complejidad de detección de PII (NLP + regex)
  - ⚠️ Overhead de procesamiento en collector
  - ⚠️ Posibles falsos positivos (over-masking)

### 12.7. ADR-OBS-007: AIOps con Modelos de Anomaly Detection

- **Estado**: Aceptado
- **Contexto**: El alerting basado en reglas estáticas no escala; se necesita detección proactiva de anomalías.
- **Decisión**: Implementar modelos de ML (Isolation Forest, LSTM) para detección de anomalías en métricas, con alertas predictivas.
- **Consecuencias**:
  - ✅ Detección temprana de incidentes (antes de que afecten usuarios)
  - ✅ Reducción de alertas falsas (context-aware)
  - ✅ Root cause analysis automatizado
  - ⚠️ Requiere dataset histórico de 30+ días para entrenamiento
  - ⚠️ Falsos positivos iniciales (tuning period)
  - ⚠️ Costo de infraestructura ML (GPU para inference)

---

## 13. Referencias Cruzadas

### 13.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD para deployment de observabilidad |
| **Disaster Recovery Plan** | `00_Global/D_Operaciones/Disaster_Recovery_Plan.md` | Alertas de DR y failover |
| **Crisis Management Protocol** | `00_Global/D_Operaciones/Crisis_Management_Protocol.md` | Detección y gestión de incidentes |
| **FinOps and Cloud Cost Model** | `00_Global/D_Operaciones/FinOps_and_Cloud_Cost_Model.md` | Costos de observabilidad |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Detección de amenazas |
| **KIZUSHI Engine Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | Audit trail WORM |
| **KIDŌ Engine Architecture** | `00_Global/B_Arquitectura/KIDO_Engine_Architecture.md` | Edge observability |
| **API Design Standards** | `00_Global/E_Calidad_Diseño/API_Design_Standards.md` | Headers de tracing |
| **Testing Strategy** | `00_Global/E_Calidad_Diseño/Testing_Strategy.md` | Testing de observabilidad |

### 13.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **OpenTelemetry** | CNCF | https://opentelemetry.io/ | Traces, metrics, logs |
| **Prometheus** | CNCF | https://prometheus.io/ | Time series metrics |
| **Grafana** | Grafana Labs | https://grafana.com/ | Dashboards y alerting |
| **Loki** | Grafana Labs | https://grafana.com/oss/loki/ | Log aggregation |
| **Tempo** | Grafana Labs | https://grafana.com/oss/tempo/ | Distributed tracing |
| **Jaeger** | CNCF | https://www.jaegertracing.io/ | Distributed tracing |
| **Thanos** | CNCF | https://thanos.io/ | Long-term metrics storage |
| **SLO Framework** | Google SRE | https://sre.google/workbook/ | SLO definition |
| **RED Metrics** | Weaveworks | https://www.weave.works/ | Request, Error, Duration |
| **USE Metrics** | Brendan Gregg | http://www.brendangregg.com/ | Utilization, Saturation, Errors |
| **DORA Metrics** | DevOps Research | https://dora.dev/ | DevOps performance |
| **ISO 27001** | ISO | https://www.iso.org/ | Audit trail requirements |
| **SOC 2 Type II** | AICPA | https://www.aicpa.org/ | Monitoring controls |

### 13.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso | Costo Mensual Estimado |
|-----------|-------------|-----|----------------------|
| **Metrics** | Prometheus + Thanos | Time series storage | USD 800 |
| **Logs** | Loki + Elasticsearch | Log aggregation + search | USD 1,200 |
| **Traces** | Tempo + Jaeger | Distributed tracing | USD 600 |
| **Dashboards** | Grafana Cloud | Visualization | USD 400 |
| **APM** | Datadog / New Relic | Application performance | USD 700 |
| **Alerting** | PagerDuty + Grafana Alerting | Incident management | USD 200 |
| **AIOps** | Custom ML models | Anomaly detection | USD 300 |
| **Synthetic Monitoring** | Grafana Synthetic Monitoring | Uptime checks | USD 100 |
| **Real User Monitoring** | Grafana RUM | Frontend performance | USD 100 |
| **TOTAL** | | | **USD 4,400** |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de la estrategia de observabilidad con OpenTelemetry, three pillars, SLOs por motor, alerting, AIOps, dashboards, FinOps, audit trail KIZUSHI, edge observability y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** OpenTelemetry Collector configurations (`00_Global/E_Calidad_Diseño/Otel_Configs/`)
- **Anexo B:** SLO definitions por motor (`00_Global/E_Calidad_Diseño/SLO_Definitions/`)
- **Anexo C:** Alert rules (Prometheus/Grafana) (`00_Global/E_Calidad_Diseño/Alert_Rules/`)
- **Anexo D:** Dashboard templates (Grafana JSON) (`00_Global/E_Calidad_Diseño/Dashboard_Templates/`)
- **Anexo E:** Runbooks de alertas (`00_Global/E_Calidad_Diseño/Alert_Runbooks/`)
- **Anexo F:** AIOps model training pipeline (`00_Global/E_Calidad_Diseño/AIOps_Pipeline/`)
- **Anexo G:** Edge telemetry sync protocol (`00_Global/E_Calidad_Diseño/Edge_Telemetry_Protocol.md`)
- **Anexo H:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo I:** Google SRE Workbook (`https://sre.google/workbook/`)
- **Anexo J:** DORA Metrics Research (`https://dora.dev/research/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — La observabilidad como pilar de confianza operacional en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📊 Este documento contiene la estrategia de observabilidad. Acceso para equipos de SRE, DevOps y arquitectura.</i>
</div>