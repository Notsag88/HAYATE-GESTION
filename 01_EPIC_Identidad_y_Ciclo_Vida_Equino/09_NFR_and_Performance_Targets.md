# 09_NFR_and_Performance_Targets — Requisitos No Funcionales y Targets de Performance del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Requisitos No Funcionales — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por SREs, Arquitectos de Software, QA Leads y auditores de performance  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de NFRs](#2-principios-de-nfrs)
- [3. Categorías de Requisitos No Funcionales](#3-categorías-de-requisitos-no-funcionales)
- [4. Performance Targets por Operación](#4-performance-targets-por-operación)
- [5. SLAs y SLOs](#5-slas-y-slos)
- [6. Estrategias de Cumplimiento](#6-estrategias-de-cumplimiento)
- [7. Monitoreo y Alerting](#7-monitoreo-y-alerting)
- [8. Testing de Performance](#8-testing-de-performance)
- [9. Capacity Planning](#9-capacity-planning)
- [10. ADRs de Performance](#10-adrs-de-performance)
- [11. Referencias Cruzadas](#11-referencias-cruzadas)
- [12. Historial de Cambios](#12-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **NFR and Performance Targets** define los **requisitos no funcionales** y **targets de performance** del motor UMA (馬) en el ecosistema HAYATE. Establece las métricas cuantitativas de **latencia, throughput, disponibilidad, escalabilidad, seguridad y resiliencia** que debe cumplir el sistema, junto con las estrategias de implementación, monitoreo y testing para garantizar su cumplimiento.

### 1.2. Propósito

1. **Definir targets medibles** para todas las operaciones críticas del motor UMA
2. **Establecer SLAs y SLOs** con métricas de error budget
3. **Especificar estrategias** de cumplimiento (caching, indexing, partitioning)
4. **Documentar requisitos** de escalabilidad y capacidad
5. **Definir métricas de monitoreo** y alertas
6. **Especificar pruebas de performance** (load, stress, spike, endurance)
7. **Servir como contrato** entre desarrollo, operaciones y negocio

### 1.3. Alcance

Este documento cubre:

- ✅ **Performance targets** por tipo de operación (CRUD, búsqueda, transiciones)
- ✅ **SLAs y SLOs** con error budgets
- ✅ **Disponibilidad** y resiliencia
- ✅ **Escalabilidad** horizontal y vertical
- ✅ **Seguridad** y compliance
- ✅ **Estrategias de cumplimiento** (caching, indexing, CDN)
- ✅ **Monitoreo** y alerting
- ✅ **Testing de performance** (load, stress, spike, endurance)
- ✅ **Capacity planning** a 5 años

### 1.4. No Alcance

- ❌ NFRs de otros motores (VITA, RESCUE, etc.) — tienen sus propios documentos
- ❌ NFRs de infraestructura general (ver `Integration_Guide.md`)
- ❌ NFRs de seguridad criptográfica (ver `09_Cryptographic_Standards.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints con performance targets |
| `07_Domain_Events_Contract.md` | **Emite**: eventos con latencia garantizada |
| `08_SHUGO_Authorization_Matrix.md` | **Valida**: autorización con < 50ms |
| `Observability_Strategy.md` (Global) | **Monitorea**: métricas de performance |
| `Disaster_Recovery_Plan.md` (Global) | **Recupera**: RTO/RPO definidos |

---

## 2. Principios de NFRs

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **NFR1** | **Measurable** | Todo NFR debe ser cuantitativo y medible | Métricas con targets numéricos |
| **NFR2** | **Testable** | Todo NFR debe ser testeable automáticamente | Load testing en CI/CD |
| **NFR3** | **Realistic** | Targets alcanzables con tecnología actual | Basados en benchmarks |
| **NFR4** | **Business-Aligned** | NFRs alineados con objetivos de negocio | SLOs = experiencia de usuario |
| **NFR5** | **Prioritized** | NFRs críticos tienen mayor inversión | Performance budgets |
| **NFR6** | **Monitored** | Todo NFR se monitorea en producción | Dashboards + alerting |
| **NFR7** | **Documented** | Todo NFR está documentado y versionado | Este documento |
| **NFR8** | **Reviewed** | NFRs se revisan trimestralmente | Performance reviews |
| **NFR9** | **Optimized** | Performance se optimiza continuamente | Profiling + tuning |
| **NFR10** | **Resilient** | Sistema tolera fallos sin degradación crítica | Circuit breakers + fallbacks |

### 2.2. Comparación: NFRs Tradicionales vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Definición** | "El sistema debe ser rápido" | "p95 < 200ms para 99% de requests" |
| **Testing** | Manual, esporádico | Automatizado en CI/CD |
| **Monitoreo** | Dashboards básicos | OpenTelemetry + SLOs |
| **Alerting** | Reactivo | Proactivo con error budgets |
| **Optimización** | Post-deploy | Continuous profiling |
| **Documentación** | Wiki desactualizada | Git versionado |

---

## 3. Categorías de Requisitos No Funcionales

### 3.1. Categorías Principales

| Categoría | Descripción | Peso en Evaluación |
|-----------|-------------|-------------------|
| **Performance** | Latencia, throughput, response time | 30% |
| **Availability** | Uptime, fault tolerance, recovery | 25% |
| **Scalability** | Horizontal/vertical scaling, capacity | 20% |
| **Security** | Authentication, authorization, encryption | 15% |
| **Compliance** | GDPR, PQC, audit trail | 10% |

### 3.2. Subcategorías de Performance

| Subcategoría | Métricas Clave | Target |
|--------------|----------------|--------|
| **Latency** | p50, p95, p99 | < 200ms p95 |
| **Throughput** | Requests/second | > 1000 req/s |
| **Concurrency** | Simultaneous users | > 10,000 |
| **Resource Usage** | CPU, memory, I/O | < 70% utilization |

---

## 4. Performance Targets por Operación

### 4.1. Operaciones CRUD

| Operación | Endpoint | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|----------|-----|-----|-----|------------|------------|
| **Create Equino** | `POST /v1/equinos` | < 100ms | < 200ms | < 500ms | > 100 req/s | < 0.1% |
| **Read Equino** | `GET /v1/equinos/{id}` | < 50ms | < 100ms | < 200ms | > 1000 req/s | < 0.1% |
| **Update Equino** | `PATCH /v1/equinos/{id}` | < 100ms | < 200ms | < 500ms | > 100 req/s | < 0.1% |
| **Delete Equino** | `DELETE /v1/equinos/{id}` | < 50ms | < 100ms | < 200ms | > 50 req/s | < 0.1% |
| **List Equinos** | `GET /v1/equinos` | < 100ms | < 200ms | < 400ms | > 500 req/s | < 0.1% |

### 4.2. Operaciones de Búsqueda

| Operación | Endpoint | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|----------|-----|-----|-----|------------|------------|
| **Search by Microchip** | `GET /v1/equinos/microchip/{microchip}` | < 50ms | < 100ms | < 200ms | > 500 req/s | < 0.1% |
| **Search by DID** | `GET /v1/equinos/did/{did}` | < 50ms | < 100ms | < 200ms | > 500 req/s | < 0.1% |
| **Search by UELN** | `GET /v1/equinos/ueln/{ueln}` | < 50ms | < 100ms | < 200ms | > 500 req/s | < 0.1% |
| **Advanced Search** | `GET /v1/equinos/search` | < 200ms | < 500ms | < 1000ms | > 100 req/s | < 0.5% |

### 4.3. Operaciones de Estado

| Operación | Endpoint | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|----------|-----|-----|-----|------------|------------|
| **Change State** | `PATCH /v1/equinos/{id}/estado-vital` | < 150ms | < 300ms | < 600ms | > 50 req/s | < 0.1% |
| **Generate Passport** | `POST /v1/equinos/{id}/pasaporte-vida` | < 500ms | < 1000ms | < 2000ms | > 10 req/s | < 0.1% |

### 4.4. Operaciones de Identificadores

| Operación | Endpoint | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|----------|-----|-----|-----|------------|------------|
| **Add Identifier** | `POST /v1/equinos/{id}/identificadores` | < 100ms | < 200ms | < 400ms | > 100 req/s | < 0.1% |
| **Verify Identifier** | `POST /v1/identificadores/{id}/verify` | < 200ms | < 500ms | < 1000ms | > 50 req/s | < 0.5% |

### 4.5. Operaciones de Documentos

| Operación | Endpoint | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|----------|-----|-----|-----|------------|------------|
| **Upload Document** | `POST /v1/equinos/{id}/documentos` | < 1000ms | < 2000ms | < 5000ms | > 20 req/s | < 0.5% |
| **Download Document** | `GET /v1/documentos/{id}/download` | < 500ms | < 1000ms | < 2000ms | > 100 req/s | < 0.1% |

### 4.6. Operaciones de Autorización

| Operación | Descripción | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-------------|-----|-----|-----|------------|------------|
| **RBAC Check** | Validación de roles | < 5ms | < 10ms | < 20ms | > 10,000 req/s | < 0.01% |
| **ABAC Check** | Validación de atributos | < 10ms | < 20ms | < 50ms | > 5,000 req/s | < 0.01% |
| **ReBAC Check** | Validación de relaciones | < 20ms | < 50ms | < 100ms | > 2,000 req/s | < 0.1% |
| **SoD Check** | Separación de deberes | < 5ms | < 10ms | < 20ms | > 10,000 req/s | < 0.01% |
| **Combined AuthZ** | Todas las validaciones | < 30ms | < 50ms | < 100ms | > 2,000 req/s | < 0.1% |

### 4.7. Operaciones de Eventos

| Operación | Descripción | p50 | p95 | p99 | Throughput | Error Rate |
|-----------|-------------|-----|-----|-----|------------|------------|
| **Publish Event** | Publicar evento en Kafka | < 10ms | < 20ms | < 50ms | > 5,000 req/s | < 0.01% |
| **Seal with PQC** | Firmar evento con PQC | < 50ms | < 100ms | < 200ms | > 500 req/s | < 0.1% |
| **Store in WORM** | Almacenar en KIZUSHI | < 100ms | < 200ms | < 500ms | > 200 req/s | < 0.1% |

---

## 5. SLAs y SLOs

### 5.1. Service Level Agreements (SLAs)

| SLA | Target | Medición | Penalización |
|-----|--------|----------|--------------|
| **Disponibilidad** | 99.99% uptime | Monthly | Crédito de servicio |
| **Latencia p95** | < 200ms | Per endpoint | Review obligatorio |
| **Error rate** | < 0.1% | Per endpoint | Incidente crítico |
| **Data durability** | 99.999999999% (11 nueves) | Annual | Revisión arquitectónica |
| **RTO** | < 1 hora | Per incident | Post-mortem obligatorio |
| **RPO** | < 15 minutos | Per incident | Revisión de backups |

### 5.2. Service Level Objectives (SLOs)

| SLO | Target | Error Budget | Window |
|-----|--------|--------------|--------|
| **API Availability** | 99.99% | 4.3 min/month | 30 días |
| **API Latency p95** | < 200ms | 5% de requests > 200ms | 30 días |
| **API Latency p99** | < 500ms | 1% de requests > 500ms | 30 días |
| **Authorization Latency** | < 50ms | 5% de requests > 50ms | 30 días |
| **Event Publishing** | < 20ms | 5% de events > 20ms | 30 días |
| **Cache Hit Rate** | > 80% | < 80% hit rate | 7 días |
| **Database Query p95** | < 100ms | 5% de queries > 100ms | 30 días |

### 5.3. Error Budget Policy

```yaml
# error-budget-policy.yaml
slo: api_latency_p95
target: 200ms
window: 30d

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

## 6. Estrategias de Cumplimiento

### 6.1. Caching Strategy

| Recurso | TTL | Cache Level | Invalidation |
|---------|-----|-------------|--------------|
| **Equino by ID** | 5 min | L1 (Redis) + L2 (CDN) | On update |
| **Equino by DID** | 5 min | L1 (Redis) | On update |
| **Equino by Microchip** | 10 min | L1 (Redis) | On update |
| **Perfil público** | 1 hora | L2 (CDN) | On update |
| **Genealogía** | 30 min | L1 (Redis) | On update |
| **Roles y permisos** | 15 min | L1 (Redis) | On role change |

**Implementación:**

```typescript
// cache-strategy.ts
class CacheStrategy {
  private redis: Redis;
  private cdn: CDN;
  
  public async getEquino(equinoId: string): Promise<Equino | null> {
    // L1 Cache (Redis)
    const cached = await this.redis.get(`equino:${equinoId}`);
    if (cached) {
      return JSON.parse(cached);
    }
    
    // L2 Cache (CDN) - solo para perfiles públicos
    const cdnCached = await this.cdn.get(`equino:${equinoId}`);
    if (cdnCached) {
      // Populate L1
      await this.redis.set(`equino:${equinoId}`, cdnCached, 'EX', 300);
      return JSON.parse(cdnCached);
    }
    
    // Cache miss - fetch from database
    const equino = await equinoRepository.findById(equinoId);
    if (equino) {
      // Populate caches
      await this.redis.set(`equino:${equinoId}`, JSON.stringify(equino), 'EX', 300);
      await this.cdn.set(`equino:${equinoId}`, JSON.stringify(equino), 3600);
    }
    
    return equino;
  }
  
  public async invalidateEquino(equinoId: string): Promise<void> {
    await Promise.all([
      this.redis.del(`equino:${equinoId}`),
      this.cdn.invalidate(`equino:${equinoId}`)
    ]);
  }
}
```

### 6.2. Database Indexing Strategy

**Índices principales:**

```sql
-- Índices para búsquedas frecuentes
CREATE INDEX idx_equinos_did ON uma.equinos(did);
CREATE INDEX idx_equinos_tenant_id ON uma.equinos(tenant_id);
CREATE INDEX idx_equinos_estado_vital ON uma.equinos(estado_vital);
CREATE INDEX idx_equinos_sexo ON uma.equinos(sexo);
CREATE INDEX idx_equinos_raza ON uma.equinos(raza);
CREATE INDEX idx_equinos_created_at ON uma.equinos(created_at DESC);

-- Índices para identificadores
CREATE UNIQUE INDEX idx_identificadores_valor ON uma.identificadores(valor) WHERE activo = true;
CREATE INDEX idx_identificadores_tipo ON uma.identificadores(tipo);

-- Índices compuestos para queries comunes
CREATE INDEX idx_equinos_tenant_estado ON uma.equinos(tenant_id, estado_vital);
CREATE INDEX idx_equinos_tenant_created ON uma.equinos(tenant_id, created_at DESC);

-- Índices para genealogía
CREATE INDEX idx_genealogias_padre ON uma.genealogias(padre_did);
CREATE INDEX idx_genealogias_madre ON uma.genealogias(madre_did);
```

### 6.3. Query Optimization

**Ejemplos de queries optimizadas:**

```typescript
// Optimized queries
class EquinoRepository {
  public async findByIdOptimized(id: string): Promise<Equino | null> {
    // Usar índice único por ID
    const result = await this.db.query(
      `SELECT id, did, nombre, raza, sexo, fecha_nacimiento, capa, 
              estado_vital, tenant_id, version, created_at, updated_at
       FROM uma.equinos 
       WHERE id = $1 AND deleted_at IS NULL`,
      [id]
    );
    
    return result.rows[0] || null;
  }
  
  public async findByDIDOptimized(did: string): Promise<Equino | null> {
    // Usar índice único por DID
    const result = await this.db.query(
      `SELECT id, did, nombre, raza, sexo, fecha_nacimiento, capa, 
              estado_vital, tenant_id, version, created_at, updated_at
       FROM uma.equinos 
       WHERE did = $1 AND deleted_at IS NULL`,
      [did]
    );
    
    return result.rows[0] || null;
  }
  
  public async listByTenantOptimized(
    tenantId: string, 
    page: number, 
    pageSize: number
  ): Promise<{ data: Equino[]; total: number }> {
    // Usar índice compuesto tenant + created_at
    const offset = (page - 1) * pageSize;
    
    const [dataResult, countResult] = await Promise.all([
      this.db.query(
        `SELECT id, did, nombre, raza, sexo, fecha_nacimiento, capa, 
                estado_vital, tenant_id, version, created_at, updated_at
         FROM uma.equinos 
         WHERE tenant_id = $1 AND deleted_at IS NULL
         ORDER BY created_at DESC
         LIMIT $2 OFFSET $3`,
        [tenantId, pageSize, offset]
      ),
      this.db.query(
        `SELECT COUNT(*) as total
         FROM uma.equinos 
         WHERE tenant_id = $1 AND deleted_at IS NULL`,
        [tenantId]
      )
    ]);
    
    return {
      data: dataResult.rows,
      total: parseInt(countResult.rows[0].total)
    };
  }
}
```

### 6.4. Connection Pooling

```typescript
// connection-pool.ts
import { Pool } from 'pg';

class DatabasePool {
  private pool: Pool;
  
  constructor() {
    this.pool = new Pool({
      host: process.env.DB_HOST,
      port: parseInt(process.env.DB_PORT || '5432'),
      database: process.env.DB_NAME,
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      max: 20, // Máximo 20 conexiones
      idleTimeoutMillis: 30000, // 30 segundos
      connectionTimeoutMillis: 2000, // 2 segundos
      statement_timeout: 5000 // 5 segundos máximo por query
    });
    
    // Monitoreo de pool
    this.pool.on('error', (err) => {
      logger.error('Database pool error', { error: err });
    });
    
    this.pool.on('connect', (client) => {
      logger.debug('New database connection established');
    });
  }
  
  public async query(text: string, params?: any[]): Promise<QueryResult> {
    const start = Date.now();
    const result = await this.pool.query(text, params);
    const duration = Date.now() - start;
    
    // Log slow queries
    if (duration > 100) {
      logger.warn('Slow query detected', {
        duration,
        query: text.substring(0, 100),
        params
      });
    }
    
    return result;
  }
  
  public async end(): Promise<void> {
    await this.pool.end();
  }
}
```

---

## 7. Monitoreo y Alerting

### 7.1. Métricas de Performance

| Métrica | Descripción | Target | Alerta |
|---------|-------------|--------|--------|
| **Request rate** | Requests por segundo | > 1000 req/s | < 100 req/s |
| **Error rate** | Porcentaje de errores | < 0.1% | > 1% |
| **Latency p50** | Latencia mediana | < 100ms | > 200ms |
| **Latency p95** | Latencia 95th percentile | < 200ms | > 500ms |
| **Latency p99** | Latencia 99th percentile | < 500ms | > 1000ms |
| **Cache hit rate** | Porcentaje de hits en cache | > 80% | < 60% |
| **Database connection pool** | Conexiones activas | < 80% capacity | > 90% capacity |
| **CPU utilization** | Uso de CPU | < 70% | > 85% |
| **Memory utilization** | Uso de memoria | < 80% | > 90% |
| **Disk I/O** | Operaciones de disco | < 1000 IOPS | > 2000 IOPS |

### 7.2. Dashboards

**Dashboard de Performance:**

```typescript
// performance-dashboard.ts
interface PerformanceDashboard {
  requestMetrics: {
    totalRequests24h: number;
    averageLatency: number; // ms
    p50Latency: number;
    p95Latency: number;
    p99Latency: number;
    errorRate: number; // percentage
  };
  cacheMetrics: {
    hitRate: number; // percentage
    missRate: number;
    evictionRate: number;
  };
  databaseMetrics: {
    activeConnections: number;
    poolUtilization: number; // percentage
    slowQueries24h: number;
    averageQueryTime: number; // ms
  };
  systemMetrics: {
    cpuUtilization: number; // percentage
    memoryUtilization: number;
    diskIO: number; // IOPS
    networkIO: number; // Mbps
  };
  alerts: Array<{
    type: string;
    severity: 'low' | 'medium' | 'high' | 'critical';
    message: string;
    timestamp: Date;
  }>;
  lastUpdated: Date;
}
```

### 7.3. Alerting Rules

```yaml
# alerting-rules.yaml
groups:
  - name: uma-performance
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.01
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }} for {{ $labels.endpoint }}"
      
      - alert: HighLatencyP95
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 0.5
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High p95 latency"
          description: "P95 latency is {{ $value }}s for {{ $labels.endpoint }}"
      
      - alert: LowCacheHitRate
        expr: rate(cache_hits_total[1h]) / (rate(cache_hits_total[1h]) + rate(cache_misses_total[1h])) < 0.6
        for: 1h
        labels:
          severity: warning
        annotations:
          summary: "Low cache hit rate"
          description: "Cache hit rate is {{ $value | humanizePercentage }}"
      
      - alert: HighDatabaseConnections
        expr: pg_stat_activity_count > 18
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High database connection count"
          description: "{{ $value }} active connections (max 20)"
      
      - alert: HighCPUUtilization
        expr: rate(process_cpu_seconds_total[5m]) > 0.85
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High CPU utilization"
          description: "CPU utilization is {{ $value | humanizePercentage }}"
```

---

## 8. Testing de Performance

### 8.1. Tipos de Tests

| Tipo | Objetivo | Duración | Concurrencia | Herramienta |
|------|----------|----------|--------------|-------------|
| **Load Test** | Validar comportamiento bajo carga esperada | 30 min | 100-1000 users | k6, Locust |
| **Stress Test** | Encontrar punto de ruptura | 1 hora | 1000-10000 users | k6, Gatling |
| **Spike Test** | Validar respuesta a picos súbitos | 15 min | 0 → 5000 users | k6 |
| **Endurance Test** | Detectar memory leaks | 4-8 horas | 100 users constante | k6, JMeter |
| **Scalability Test** | Validar horizontal scaling | 2 horas | Incremental | k6 + K8s HPA |

### 8.2. Load Testing con k6

```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

// Custom metrics
const errorRate = new Rate('errors');
const requestDuration = new Trend('request_duration');

export const options = {
  stages: [
    { duration: '5m', target: 100 },   // Ramp up to 100 users
    { duration: '20m', target: 100 },  // Stay at 100 users
    { duration: '5m', target: 500 },   // Ramp up to 500 users
    { duration: '20m', target: 500 },  // Stay at 500 users
    { duration: '5m', target: 0 },     // Ramp down to 0 users
  ],
  thresholds: {
    http_req_duration: ['p(95)<200', 'p(99)<500'],
    errors: ['rate<0.01'],
    request_duration: ['avg<150'],
  },
};

export default function () {
  const params = {
    headers: {
      'Authorization': `Bearer ${getAuthToken()}`,
      'X-Hayate-Tenant-Id': 'tenant-123',
      'Content-Type': 'application/json',
    },
  };
  
  // Test GET /v1/equinos
  const getResponse = http.get('https://api.hayate.io/v1/equinos', params);
  
  check(getResponse, {
    'GET /equinos status is 200': (r) => r.status === 200,
    'GET /equinos duration < 200ms': (r) => r.timings.duration < 200,
    'GET /equinos has data': (r) => JSON.parse(r.body).data.length > 0,
  });
  
  errorRate.add(getResponse.status !== 200);
  requestDuration.add(getResponse.timings.duration);
  
  sleep(1);
  
  // Test POST /v1/equinos
  const payload = JSON.stringify({
    nombre: `Equino-${__VU}-${__ITER}`,
    sexo: 'Macho',
    tenant_id: 'tenant-123'
  });
  
  const postResponse = http.post('https://api.hayate.io/v1/equinos', payload, params);
  
  check(postResponse, {
    'POST /equinos status is 201': (r) => r.status === 201,
    'POST /equinos duration < 300ms': (r) => r.timings.duration < 300,
  });
  
  errorRate.add(postResponse.status !== 201);
  requestDuration.add(postResponse.timings.duration);
  
  sleep(2);
}

function getAuthToken() {
  // Implement token generation
  return 'valid-jwt-token';
}
```

### 8.3. Performance Budgets

| Métrica | Budget | Medición | Acción si se excede |
|---------|--------|----------|---------------------|
| **Bundle size (initial)** | < 250KB | Webpack analyzer | Code splitting |
| **Bundle size (maximum)** | < 500KB | Webpack analyzer | Lazy loading |
| **API response time p95** | < 200ms | APM | Optimize queries |
| **Database query time p95** | < 100ms | Query profiler | Add indexes |
| **Cache hit rate** | > 80% | Cache metrics | Review TTL |
| **Error rate** | < 0.1% | Monitoring | Investigate root cause |

---

## 9. Capacity Planning

### 9.1. Proyección de Crecimiento

| Año | Equinos | Requests/day | Storage | Bandwidth |
|-----|---------|--------------|---------|-----------|
| **1** | 2,000 | 100,000 | 500 GB | 1 TB/month |
| **2** | 10,000 | 500,000 | 2 TB | 5 TB/month |
| **3** | 50,000 | 2,500,000 | 10 TB | 25 TB/month |
| **4** | 150,000 | 7,500,000 | 30 TB | 75 TB/month |
| **5** | 500,000 | 25,000,000 | 100 TB | 250 TB/month |

### 9.2. Scaling Strategy

**Horizontal Scaling:**

```yaml
# k8s-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: uma-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: uma-api
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: 100
```

**Vertical Scaling:**

| Componente | Año 1 | Año 3 | Año 5 |
|------------|-------|-------|-------|
| **API Pods** | 3 × 2 CPU, 4GB RAM | 10 × 4 CPU, 8GB RAM | 20 × 8 CPU, 16GB RAM |
| **Database** | 1 × 4 CPU, 16GB RAM | 1 × 8 CPU, 32GB RAM | 1 × 16 CPU, 64GB RAM |
| **Cache (Redis)** | 1 × 2 CPU, 8GB RAM | 3 × 4 CPU, 16GB RAM | 5 × 8 CPU, 32GB RAM |
| **Event Store (Kafka)** | 3 × 2 CPU, 8GB RAM | 5 × 4 CPU, 16GB RAM | 9 × 8 CPU, 32GB RAM |

### 9.3. Cost Projections

| Componente | Año 1 | Año 3 | Año 5 |
|------------|-------|-------|-------|
| **Compute (EKS)** | USD 8,000/mes | USD 20,000/mes | USD 50,000/mes |
| **Database (RDS)** | USD 6,000/mes | USD 15,000/mes | USD 40,000/mes |
| **Cache (Redis)** | USD 2,500/mes | USD 8,000/mes | USD 20,000/mes |
| **Storage (S3)** | USD 500/mes | USD 2,000/mes | USD 10,000/mes |
| **Network (CloudFront)** | USD 1,000/mes | USD 5,000/mes | USD 20,000/mes |
| **TOTAL** | USD 18,000/mes | USD 50,000/mes | USD 140,000/mes |

---

## 10. ADRs de Performance

### 10.1. ADR-PERF-001: Caching Multi-Layer con Redis + CDN

- **Estado**: Aceptado
- **Contexto:** Necesidad de reducir latencia para operaciones de lectura frecuentes.
- **Decisión:** Implementar caching en dos niveles: Redis (L1) y CDN (L2).
- **Consecuencias:**
  - ✅ Latencia reducida de 200ms a 10ms (cache hit)
  - ✅ Menor carga en base de datos
  - ✅ Mejor experiencia de usuario
  - ⚠️ Complejidad de invalidación de cache
  - ⚠️ Posible stale data (TTL trade-off)
  - ⚠️ Costo adicional de infraestructura

### 10.2. ADR-PERF-002: Database Indexing Strategy

- **Estado**: Aceptado
- **Contexto:** Queries lentas en operaciones de búsqueda y listado.
- **Decisión:** Implementar índices estratégicos basados en patrones de acceso.
- **Consecuencias:**
  - ✅ Query time reducido de 500ms a 50ms
  - ✅ Mejor throughput de base de datos
  - ✅ Escalabilidad a millones de registros
  - ⚠️ Overhead de storage para índices
  - ⚠️ Write performance ligeramente menor
  - ⚠️ Requiere mantenimiento de índices

### 10.3. ADR-PERF-003: Connection Pooling con Límites Estrictos

- **Estado**: Aceptado
- **Contexto:** Conexiones de base de datos son recurso limitado y costoso.
- **Decisión:** Implementar connection pooling con máximo 20 conexiones y timeouts estrictos.
- **Consecuencias:**
  - ✅ Mejor utilización de recursos
  - ✅ Prevención de connection exhaustion
  - ✅ Latencia predecible
  - ⚠️ Requiere tuning de pool size
  - ⚠️ Posible queueing bajo carga alta
  - ⚠️ Necesita monitoreo de pool metrics

### 10.4. ADR-PERF-004: Horizontal Scaling con Kubernetes HPA

- **Estado**: Aceptado
- **Contexto:** Carga variable requiere scaling automático.
- **Decisión:** Implementar HPA con métricas de CPU, memoria y requests/second.
- **Consecuencias:**
  - ✅ Scaling automático según demanda
  - ✅ Costo optimizado (pagar solo lo usado)
  - ✅ Alta disponibilidad
  - ⚠️ Cold start latency en scaling up
  - ⚠️ Complejidad de configuración
  - ⚠️ Requiere stateless services

### 10.5. ADR-PERF-005: Event Publishing Asíncrono

- **Estado**: Aceptado
- **Contexto:** Publicación de eventos no debe bloquear operaciones principales.
- **Decisión:** Implementar event publishing asíncrono con retry y dead letter queue.
- **Consecuencias:**
  - ✅ Latencia de operaciones reducida
  - ✅ Mejor throughput
  - ✅ Resiliencia a fallos de message broker
  - ⚠️ Eventual consistency
  - ⚠️ Complejidad de retry logic
  - ⚠️ Requiere DLQ monitoring

### 10.6. ADR-PERF-006: Query Optimization con Prepared Statements

- **Estado**: Aceptado
- **Contexto:** Queries dinámicas son vulnerables a SQL injection y lentas.
- **Decisión:** Usar prepared statements para todas las queries de base de datos.
- **Consecuencias:**
  - ✅ Prevención de SQL injection
  - ✅ Mejor performance (query plan caching)
  - ✅ Código más legible
  - ⚠️ Requiere refactorización de queries
  - ⚠️ Posible overhead de preparación
  - ⚠️ Necesita testing exhaustivo

### 10.7. ADR-PERF-007: Performance Testing en CI/CD

- **Estado**: Aceptado
- **Contexto:** Performance regressions pasan desapercibidos sin testing continuo.
- **Decisión:** Integrar load testing en pipeline de CI/CD con performance budgets.
- **Consecuencias:**
  - ✅ Detección temprana de regressions
  - ✅ Performance garantizado en cada deploy
  - ✅ Cultura de performance en equipo
  - ⚠️ Tiempo adicional en CI/CD (30-60 min)
  - ⚠️ Requiere infraestructura de testing
  - ⚠️ Posibles falsos positivos

---

## 11. Referencias Cruzadas

### 11.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `06_API_Contract_OpenAPI.md` | Endpoints con performance targets |
| `07_Domain_Events_Contract.md` | Eventos con latencia garantizada |
| `08_SHUGO_Authorization_Matrix.md` | Autorización con < 50ms |
| `13_Test_Strategy_and_Acceptance.md` | Testing de performance |

### 11.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Observability_Strategy.md` (E) | Monitoreo de métricas |
| `Disaster_Recovery_Plan.md` (D) | RTO/RPO |
| `Integration_Guide.md` (D) | CI/CD de performance testing |
| `FinOps_and_Cloud_Cost_Model.md` (D) | Costos de infraestructura |

### 11.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **SLO Framework** | Google SRE | https://sre.google/workbook/ | Error budgets |
| **k6** | Grafana | https://k6.io/ | Load testing |
| **OpenTelemetry** | CNCF | https://opentelemetry.io/ | Observability |
| **Prometheus** | CNCF | https://prometheus.io/ | Metrics collection |
| **Grafana** | Grafana Labs | https://grafana.com/ | Dashboards |
| **Kubernetes HPA** | CNCF | https://kubernetes.io/ | Auto-scaling |

### 11.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Load Testing** | k6, Locust, Gatling | Performance testing |
| **APM** | Datadog, New Relic, Dynatrace | Application monitoring |
| **Metrics** | Prometheus, Grafana | Metrics collection |
| **Logging** | ELK Stack, Datadog | Log aggregation |
| **Tracing** | Jaeger, Tempo | Distributed tracing |
| **Caching** | Redis, Memcached | Performance optimization |
| **CDN** | CloudFront, CloudFlare | Content delivery |
| **Database** | PostgreSQL, Redis | Data storage |

---

## 12. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de NFR and Performance Targets con 10 principios, 7 categorías de NFRs, performance targets por operación, SLAs/SLOs, estrategias de cumplimiento, monitoreo, testing, capacity planning y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** k6 Load Testing Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/load-tests/`)
- **Anexo B:** Prometheus Alert Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/alert-rules.yaml`)
- **Anexo C:** Grafana Dashboard Templates (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/grafana-dashboards/`)
- **Anexo D:** Capacity Planning Spreadsheet (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/capacity-planning.xlsx`)
- **Anexo E:** Performance Budgets Configuration (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/performance-budgets.json`)
- **Anexo F:** SLO Framework Documentation (`https://sre.google/workbook/`)
- **Anexo G:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo H:** OpenTelemetry Specification (`https://opentelemetry.io/docs/`)
- **Anexo I:** Kubernetes HPA Documentation (`https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/`)
- **Anexo J:** Redis Caching Best Practices (`https://redis.io/docs/manual/patterns/`)

---

<div align="center">
<i>馬 — "Caballo" — Performance y resiliencia como pilares de confianza en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚡ Este documento contiene los requisitos no funcionales y targets de performance del motor UMA. Acceso obligatorio para SREs, arquitectos y desarrolladores.</i>
</div>