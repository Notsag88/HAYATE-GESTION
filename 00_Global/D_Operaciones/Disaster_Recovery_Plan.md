# Disaster Recovery Plan — Plan de Recuperación ante Desastres y Continuidad de Negocio

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** D_Operaciones  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Operaciones Críticas — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CTOs, SREs, auditores de continuidad de negocio y reguladores  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Business Impact Analysis (BIA)](#2-business-impact-analysis-bia)
- [3. Estrategia de Recuperación Multi-Región](#3-estrategia-de-recuperación-multi-región)
- [4. RTO y RPO por Motor y Componente](#4-rto-y-rpo-por-motor-y-componente)
- [5. Plan de Backups y Retención](#5-plan-de-backups-y-retención)
- [6. Procedimientos de Failover](#6-procedimientos-de-failover)
- [7. DR Drills y Simulacros](#7-dr-drills-y-simulacros)
- [8. Business Continuity Plan (BCP)](#8-business-continuity-plan-bcp)
- [9. Roles y Responsabilidades](#9-roles-y-responsabilidades)
- [10. Comunicación Durante Incidentes](#10-comunicación-durante-incidentes)
- [11. Post-Mortem y Mejora Continua](#11-post-mortem-y-mejora-continua)
- [12. ADRs de Disaster Recovery](#12-adrs-de-disaster-recovery)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Disaster Recovery Plan (DRP)** define la estrategia completa de HAYATE para **recuperar operaciones críticas** ante desastres naturales, fallos de infraestructura, ataques cibernéticos, errores humanos o cualquier evento que comprometa la disponibilidad del sistema. Es el documento maestro que garantiza que HAYATE pueda continuar operando (o recuperarse rápidamente) ante cualquier escenario de crisis, protegiendo la vida de los equinos, la integridad de los datos legales y la confianza de los stakeholders.

### 1.2. Alcance

Este plan cubre:

- ✅ **Recuperación de infraestructura cloud** (AWS/GCP multi-región)
- ✅ **Recuperación de datos** (backups, replicación, WORM storage)
- ✅ **Failover de aplicaciones** (17 motores + 2 transversales)
- ✅ **Continuidad de operaciones críticas** (rescate, veterinaria de emergencia)
- ✅ **Comunicación de crisis** (stakeholders, reguladores, medios)
- ✅ **DR drills semestrales** (pruebas de recuperación)
- ✅ **Business Continuity** (operaciones manuales si es necesario)

### 1.3. Principios del DR Plan

1. **Vidas primero**: La recuperación de operaciones de rescate y veterinaria de emergencia tiene prioridad absoluta.
2. **Datos inmutables**: Los datos sellados con PQC + LTV en KIZUSHI WORM son irrecuperables si se pierden; deben tener redundancia máxima.
3. **Recuperación probada**: Un plan no probado es un plan que fallará; DR drills semestrales obligatorios.
4. **Automatización total**: El failover debe ser automático siempre que sea posible; intervención manual solo para decisiones críticas.
5. **Transparencia radical**: Los stakeholders deben ser informados inmediatamente ante cualquier incidente.
6. **Mejora continua**: Cada incidente y drill genera action items trackeados hasta cierre.

---

## 2. Business Impact Analysis (BIA)

### 2.1. Identificación de Procesos Críticos

```plantuml
@startuml BIA_Critical_Processes
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Business Impact Analysis — Procesos Críticos de HAYATE (疾風)

rectangle "🔴 CRÍTICO (RTO < 1h)" as Critical {
    rectangle "Operaciones de Rescate\n(RESCUE + KIDŌ)" as Rescue
    rectangle "Veterinaria de Emergencia\n(VITA + KIDŌ)" as Vita
    rectangle "Autenticación y Autorización\n(SHUGO IAM + HITO)" as Auth
    rectangle "Trazabilidad y Audit\n(KIZUSHI)" as Audit
}

rectangle "🟠 ALTO (RTO < 4h)" as High {
    rectangle "Portal de Adopción\n(MATCH + OMOTE)" as Adoption
    rectangle "Gestión de Donaciones\n(OMOTE + TSUNAGU)" as Donations
    rectangle "Notificaciones de Emergencia\n(NOTIFY)" as Notify
    rectangle "Integraciones Oficiales\n(SENASA, FEI)" as Integrations
}

rectangle "🟡 MEDIO (RTO < 24h)" as Medium {
    rectangle "Rehabilitación\n(KAIFUKU)" as Rehab
    rectangle "Instalaciones y Logística\n(TENPO)" as Facilities
    rectangle "Reportes y Analytics\n(OMOTE + KIZUSHI)" as Reports
}

rectangle "🟢 BAJO (RTO < 72h)" as Low {
    rectangle "Vida Activa y Rendimiento\n(VAL)" as Performance
    rectangle "Transición y Retiro\n(SHŪTEN)" as Retirement
    rectangle "Fallecimiento y Memoriales\n(MEMORIA)" as Memorial
    rectangle "Marco Legal\n(HOUSHI)" as Legal
}

@enduml
```

### 2.2. Matriz de Impacto por Proceso

| Proceso Crítico | Impacto Financiero (USD/h) | Impacto Reputacional | Impacto Legal | Impacto en Bienestar Animal | Prioridad |
|-----------------|---------------------------|---------------------|---------------|----------------------------|-----------|
| **Operaciones de Rescate** | 50,000 | 🔴 Crítico | 🔴 Alto (denuncias) | 🔴 Crítico (vidas en riesgo) | **P0** |
| **Veterinaria de Emergencia** | 30,000 | 🔴 Crítico | 🔴 Alto (negligencia) | 🔴 Crítico (sufrimiento animal) | **P0** |
| **Autenticación/Autorización** | 20,000 | 🔴 Alto | 🟡 Medio | 🟡 Medio (acceso bloqueado) | **P1** |
| **Trazabilidad/Audit** | 10,000 | 🟡 Medio | 🔴 Alto (evidencia legal) | 🟢 Bajo | **P1** |
| **Portal de Adopción** | 15,000 | 🟡 Medio | 🟢 Bajo | 🟡 Medio (adopciones retrasadas) | **P2** |
| **Gestión de Donaciones** | 25,000 | 🔴 Alto | 🟡 Medio | 🟡 Medio (fondos para rescate) | **P2** |
| **Notificaciones Emergencia** | 20,000 | 🔴 Crítico | 🟡 Medio | 🔴 Alto (coordinación) | **P1** |
| **Integraciones Oficiales** | 10,000 | 🟡 Medio | 🔴 Alto (compliance) | 🟢 Bajo | **P2** |
| **Rehabilitación** | 5,000 | 🟢 Bajo | 🟢 Bajo | 🟡 Medio | **P3** |
| **Instalaciones/Logística** | 8,000 | 🟡 Medio | 🟢 Bajo | 🟡 Medio | **P3** |
| **Reportes/Analytics** | 2,000 | 🟢 Bajo | 🟢 Bajo | 🟢 Bajo | **P4** |
| **Vida Activa/Rendimiento** | 3,000 | 🟢 Bajo | 🟢 Bajo | 🟢 Bajo | **P4** |
| **Transición/Retiro** | 2,000 | 🟢 Bajo | 🟢 Bajo | 🟡 Medio | **P4** |
| **Fallecimiento/Memoriales** | 1,000 | 🟡 Medio | 🟡 Medio | 🟢 Bajo | **P4** |
| **Marco Legal** | 5,000 | 🟡 Medio | 🔴 Alto (expedientes) | 🟢 Bajo | **P3** |

### 2.3. Maximum Tolerable Downtime (MTD)

| Proceso | MTD | Justificación |
|---------|-----|---------------|
| **Operaciones de Rescate** | 2 horas | Equinos en riesgo inmediato no pueden esperar |
| **Veterinaria de Emergencia** | 4 horas | Cólico y emergencias requieren intervención rápida |
| **Autenticación/Autorización** | 8 horas | Sin auth, ningún usuario puede operar |
| **Trazabilidad/Audit** | 24 horas | Datos WORM son irrecuperables si se pierden |
| **Portal de Adopción** | 48 horas | Impacto en ingresos y adopciones |
| **Gestión de Donaciones** | 24 horas | Pérdida de confianza de donantes |
| **Notificaciones Emergencia** | 1 hora | Coordinación de rescates en tiempo real |
| **Integraciones Oficiales** | 72 horas | Reportes regulatorios pueden esperar |
| **Rehabilitación** | 1 semana | Planes pueden pausarse temporalmente |
| **Instalaciones/Logística** | 48 horas | Operaciones manuales posibles |
| **Reportes/Analytics** | 1 semana | No crítico para operaciones |
| **Vida Activa/Rendimiento** | 1 semana | No crítico para bienestar inmediato |
| **Transición/Retiro** | 1 semana | Procesos de largo plazo |
| **Fallecimiento/Memoriales** | 2 semanas | Procesos sensibles pero no urgentes |
| **Marco Legal** | 48 horas | Expedientes tienen plazos legales |

---

## 3. Estrategia de Recuperación Multi-Región

### 3.1. Arquitectura de Regiones

```plantuml
@startuml Multi_Region_DR_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura Multi-Región para DR — HAYATE (疾風)

cloud "🌎 Región Primaria\n(us-east-1 - Virginia)" as Primary {
    rectangle "EKS Cluster\n(Active - 90% traffic)" as EKS1
    rectangle "RDS PostgreSQL\n(Primary - Multi-AZ)" as RDS1
    rectangle "ElastiCache Redis\n(Primary Cluster)" as Redis1
    rectangle "S3\n(WORM + Versioning)" as S31
    rectangle "OpenSearch\n(Logs + Analytics)" as OS1
}

cloud "🌍 Región Secundaria\n(eu-west-1 - Irlanda)" as Secondary {
    rectangle "EKS Cluster\n(Standby - 10% traffic)" as EKS2
    rectangle "RDS PostgreSQL\n(Read Replica)" as RDS2
    rectangle "ElastiCache Redis\n(Replica)" as Redis2
    rectangle "S3\n(Cross-Region Replication)" as S32
    rectangle "OpenSearch\n(Replica)" as OS2
}

cloud "🌏 Región Terciaria\n(ap-southeast-1 - Singapur)" as Tertiary {
    rectangle "EKS Cluster\n(Cold Standby)" as EKS3
    rectangle "RDS PostgreSQL\n(Snapshot Replication)" as RDS3
    rectangle "S3\n(Cross-Region Replication)" as S33
}

database "🌐 Route 53\n(Global DNS + Health Checks)" as DNS
rectangle "🚀 CloudFront\n(CDN Global)" as CDN

Users --> CDN : "1. Request"
CDN --> DNS : "2. Resolve"
DNS --> EKS1 : "3. Primary (90%)"
DNS --> EKS2 : "4. Secondary (10%)"

EKS1 --> RDS1 : "5. Read/Write"
EKS1 --> Redis1 : "6. Cache"
RDS1 --> RDS2 : "7. Async Replication\n(< 1s lag)"
S31 --> S32 : "8. Cross-Region Sync"
S31 --> S33 : "9. Cross-Region Sync"

EKS2 --> RDS2 : "10. Read-only"
EKS2 --> Redis2 : "11. Cache replica"

note right of Primary
  **Active Region**
  - 90% del tráfico
  - RDS Primary (Multi-AZ)
  - S3 WORM storage
  - RTO: < 1 hora
  - RPO: < 15 minutos
end note

note right of Secondary
  **Warm Standby**
  - 10% del tráfico (canary)
  - RDS Read Replica
  - Auto-promotion en failover
  - RTO: < 30 minutos
  - RPO: < 5 minutos
end note

note right of Tertiary
  **Cold Standby**
  - Sin tráfico activo
  - Snapshots replicados
  - Activation manual
  - RTO: < 4 horas
  - RPO: < 1 hora
end note

@enduml
```

### 3.2. Estrategia por Tipo de Componente

| Componente | Estrategia de DR | RTO | RPO | Costo Relativo |
|------------|------------------|-----|-----|----------------|
| **EKS Clusters** | Active-Standby con Flagger | < 30 min | 0 (stateless) | 2.5x |
| **RDS PostgreSQL** | Multi-AZ + Cross-Region Read Replica | < 15 min | < 1 min | 2x |
| **ElastiCache Redis** | Cluster mode + Cross-Region Replica | < 10 min | < 5 min | 1.8x |
| **S3 (WORM)** | Cross-Region Replication (CRR) | < 1 hora | 0 (versioning) | 1.5x |
| **OpenSearch** | Cross-Cluster Replication | < 2 horas | < 15 min | 1.7x |
| **Kafka/Event Streaming** | MirrorMaker 2.0 | < 30 min | < 1 min | 2x |
| **KIZUSHI (WORM)** | Triple replicación (3 regiones) | < 1 hora | 0 (inmutable) | 3x |
| **Backups** | Daily snapshots + Cross-Region | < 4 horas | 24 horas | 1.3x |

### 3.3. Decision Tree de Failover

```plantuml
@startuml Failover_Decision_Tree
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Decision Tree de Failover — HAYATE (疾風)

start

:Detectar anomalía\n(health check failure);

if (¿Es región\ncompleta?) then (Sí)
    if (¿RDS Primary\ncaído?) then (Sí)
        :Promover RDS Read Replica\na Primary (eu-west-1);
        :Actualizar Route 53\n(100% → eu-west-1);
        :Notificar a SRE on-call;
    else (No)
        :Failover de EKS cluster\n(a eu-west-1);
        :Route 53 weight adjustment;
    endif
else (No - partial failure)
    if (¿Error rate\n> 10%?) then (Sí)
        :Activar circuit breakers;
        :Canary deployment rollback;
        :Investigar root cause;
    else (No)
        :Monitorear\n(no action required);
    endif
endif

:Validar health checks\nen región activa;

if (¿Health checks\nOK?) then (Sí)
    :Failover completado\nexitosamente;
    :Post-mortem en 48h;
else (No)
    :Escalar a región terciaria\n(ap-southeast-1);
    :Activar cold standby;
    :War room con CTO;
endif

stop

@enduml
```

---

## 4. RTO y RPO por Motor y Componente

### 4.1. Tabla Maestra de RTO/RPO

| Motor/Componente | RTO Objetivo | RPO Objetivo | Estrategia de Recuperación | Prioridad |
|------------------|--------------|--------------|----------------------------|-----------|
| **RESCUE** (Operaciones de campo) | < 30 min | < 5 min | KIDŌ offline-first + sync cuando disponible | **P0** |
| **VITA** (Veterinaria de emergencia) | < 1 hora | < 15 min | Multi-AZ RDS + failover automático | **P0** |
| **KIZUSHI** (Audit trail + WORM) | < 1 hora | 0 (inmutable) | Triple replicación + WORM storage | **P0** |
| **HITO + SHUGO IAM** (Autenticación) | < 30 min | < 5 min | Multi-region auth + token caching | **P0** |
| **NOTIFY** (Notificaciones de emergencia) | < 30 min | < 15 min | Multi-provider (SendGrid + AWS SES) | **P1** |
| **MATCH** (Adopciones) | < 4 horas | < 1 hora | Warm standby + DB replica | **P2** |
| **OMOTE** (Portal público + donaciones) | < 2 horas | < 30 min | CDN + static fallback + DB replica | **P2** |
| **TENPO** (Instalaciones + IoT) | < 4 horas | < 1 hora | Edge caching + sync cuando disponible | **P3** |
| **UMA** (Identidad equina) | < 4 horas | < 1 hora | DB replica + VC cache | **P3** |
| **KAIFUKU** (Rehabilitación) | < 8 horas | < 4 horas | Daily backups + restore | **P3** |
| **HOUSHI** (Legal) | < 8 horas | < 4 horas | WORM backups + legal hold | **P3** |
| **SHŪTEN** (Retiro) | < 24 horas | < 12 horas | Daily backups | **P4** |
| **MEMORIA** (Fallecimiento) | < 24 horas | < 12 horas | WORM backups | **P4** |
| **VAL** (Vida activa) | < 24 horas | < 12 horas | Daily backups | **P4** |
| **TSUNAGU** (Integraciones) | < 8 horas | < 4 horas | Circuit breakers + fallback | **P3** |
| **KIDŌ** (Offline-first) | < 1 hora | 0 (local) | Device-local storage + sync | **P0** |
| **KIZUNA** (ReBAC) | < 2 horas | < 30 min | Graph DB replica | **P2** |
| **AI Platform** | < 24 horas | < 12 horas | Model registry + retrain | **P4** |

### 4.2. Matriz de Dependencias de Recuperación

| Motor | Depende de | Orden de Recuperación | Tiempo Total |
|-------|------------|----------------------|--------------|
| **KIZUSHI** | RDS, S3 WORM | 1° (base de todo) | 30 min |
| **SHUGO IAM** | KIZUSHI (audit) | 2° (auth primero) | 45 min |
| **HITO** | SHUGO IAM, KIZUSHI | 3° (actores) | 1 hora |
| **UMA** | KIZUSHI, SHUGO | 4° (identidad equina) | 1.5 horas |
| **VITA** | UMA, KIZUSHI | 5° (veterinaria) | 2 horas |
| **RESCUE** | UMA, VITA, KIDŌ | 6° (rescate) | 2.5 horas |
| **KIDŌ** | KIZUSHI | 7° (offline sync) | 3 horas |
| **NOTIFY** | HITO, KIZUSHI | 8° (notificaciones) | 3.5 horas |
| **MATCH** | UMA, HITO, KIZUSHI | 9° (adopción) | 4 horas |
| **OMOTE** | MATCH, KIZUSHI | 10° (portal) | 5 horas |
| **TENPO** | UMA, KIZUSHI | 11° (instalaciones) | 6 horas |
| **KAIFUKU** | UMA, VITA | 12° (rehab) | 8 horas |
| **HOUSHI** | UMA, KIZUSHI | 13° (legal) | 10 horas |
| **SHŪTEN** | UMA, KAIFUKU | 14° (retiro) | 12 horas |
| **MEMORIA** | UMA, VITA, KIZUSHI | 15° (fallecimiento) | 16 horas |
| **VAL** | UMA, VITA | 16° (rendimiento) | 20 horas |
| **TSUNAGU** | Todos | 17° (integraciones) | 24 horas |
| **KIZUNA** | SHUGO, KIZUSHI | 18° (ReBAC) | 2 horas |
| **AI Platform** | KIZUSHI, todos | 19° (IA) | 24 horas |

---

## 5. Plan de Backups y Retención

### 5.1. Estrategia de Backups por Tipo de Dato

| Tipo de Dato | Frecuencia | Retención | Almacenamiento | Cifrado | Ubicación |
|--------------|------------|-----------|----------------|---------|-----------|
| **Eventos KIZUSHI (WORM)** | Continuo (streaming) | Permanente | S3 WORM + Glacier | AES-256 + PQC | 3 regiones |
| **RDS PostgreSQL** | Cada 5 min (WAL) + daily snapshot | 35 días + 7 años (archival) | RDS Multi-AZ + S3 | AES-256 | 2 regiones |
| **ElastiCache Redis** | Daily RDB snapshot | 7 días | S3 | AES-256 | 2 regiones |
| **S3 (archivos)** | Versioning + CRR | Permanente | S3 + Glacier | SSE-KMS | 3 regiones |
| **OpenSearch** | Daily snapshot | 30 días | S3 | SSE-KMS | 2 regiones |
| **Kafka topics** | MirrorMaker 2.0 | 7 días | Kafka cluster | TLS in-transit | 2 regiones |
| **Backups locales (KIDŌ)** | Cada hora (dispositivo) | 30 días | SQLCipher | AES-256-GCM | Device + cloud sync |
| **Modelos ML** | Por versión | Permanente | S3 + model registry | AES-256 | 2 regiones |
| **Logs de aplicación** | Streaming | 90 días (hot) + 7 años (cold) | OpenSearch + S3 Glacier | SSE-KMS | 2 regiones |
| **Secrets (Vault)** | Daily snapshot | 30 días | Vault HA + S3 | Transit encryption | 2 regiones |

### 5.2. Procedimiento de Backup Automatizado

```plantuml
@startuml Backup_Procedure
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Procedimiento de Backup Automatizado — HAYATE (疾風)

start

:Trigger de backup\n(schedule o event-based);

if (¿Tipo de dato?) then (RDS PostgreSQL)
    :WAL archiving continuo\n+ snapshot cada 24h;
    :Verificar integridad\n(pg_verifybackup);
    :Replicar a región secundaria\n(cross-region snapshot);
elseif (S3 WORM - KIZUSHI) then
    :Versioning automático\n+ MFA delete;
    :Cross-Region Replication\n(3 regiones);
    :Lifecycle policy\n(hot → warm → cold);
elseif (ElastiCache Redis) then
    :RDB snapshot diario\n(03:00 UTC);
    :Replicar a S3\n(cross-region);
    :Verificar restore\n(test restore semanal);
elseif (Backups locales KIDŌ) then
    :Incremental cada hora\n(SQLCipher);
    :Sync cuando hay conectividad\n(delta sync);
    :Verificar hash SHA-512;
else (Otros)
    :Backup según política\nespecífica del componente;
endif

:Registrar en KIZUSHI\n(evento de backup);

:Verificar integridad\n(hash SHA-512);

if (¿Backup exitoso?) then (Sí)
    :Notificar éxito\n(Slack + dashboard);
else (No)
    :Alerta crítica\n(PagerDuty + SMS);
    :Reintentar backup;
    :Escalar si 3° fallo;
endif

stop

@enduml
```

### 5.3. Verificación y Testing de Backups

| Tipo de Verificación | Frecuencia | Responsable | Métrica de Éxito |
|----------------------|------------|-------------|------------------|
| **Backup completion check** | Cada backup | Automated (CloudWatch) | 100% success rate |
| **Integrity verification (hash)** | Cada backup | Automated | SHA-512 match |
| **Test restore (RDS)** | Semanal | SRE Team | < 2 horas restore time |
| **Test restore (S3 WORM)** | Mensual | SRE Team | 100% data recovery |
| **Test restore (Redis)** | Semanal | SRE Team | < 30 min restore time |
| **Cross-region replication lag** | Continuo | Automated | < 15 min lag |
| **Backup encryption validation** | Mensual | Security Team | 100% encrypted |
| **DR drill (full restore)** | Semestral | SRE + CTO | RTO < 1 hora |

---

## 6. Procedimientos de Failover

### 6.1. Failover Automático (Región Primaria → Secundaria)

**Trigger:**
- Health check failure > 3 min consecutivos
- RDS Multi-AZ failover automático
- Error rate > 50% por 5 min
- Latencia p95 > 5s por 10 min

**Procedimiento Automatizado:**

```plantuml
@startuml Automatic_Failover
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Failover Automático — Región Primaria a Secundaria

start

:Prometheus detecta\nanomalía crítica;

:AlertManager dispara\nalerta P0;

:Runbook automatizado\nevalúa severidad;

if (¿Región primaria\ncompletamente caída?) then (Sí)
    :Route 53 health check\nfalla 3 veces consecutivas;
    :DNS weight adjustment\n(90% primary → 0%, 10% secondary → 100%);
    :RDS Read Replica\npromovida a Primary;
    :ElastiCache replica\npromovida a Primary;
    :ArgoCD sync en\nregión secundaria;
    :Validar health checks\nen nueva región activa;
    :Notificar a stakeholders\n(Slack, email, SMS);
else (No - partial failure)
    :Circuit breakers\nactivados;
    :Traffic rerouting\na instancias sanas;
    :Investigar root cause;
endif

:Monitorear métricas\npost-failover;

if (¿Métricas estables\npor 30 min?) then (Sí)
    :Failover completado\nexitosamente;
    :Post-mortem en 48h;
else (No)
    :Escalar a región terciaria\n(cold standby);
    :War room con CTO;
endif

stop

@enduml
```

### 6.2. Failover Manual (Decisión Humana)

**Escenarios que requieren failover manual:**
- Ataque cibernético activo (ransomware, DDoS)
- Corrupción de datos detectada
- Fallo de múltiples componentes simultáneos
- Desastre natural afectando región completa
- Decisión estratégica (maintenance, migration)

**Procedimiento Manual:**

1. **Declaración de crisis**: Incident Commander declara nivel P0
2. **War room**: Convocatoria inmediata de SRE, CTO, Security, Legal
3. **Evaluación**: Análisis de impacto y opciones de recuperación
4. **Decisión**: Go/No-Go para failover manual
5. **Ejecución**: Runbook manual con checklists paso a paso
6. **Validación**: Health checks, smoke tests, user acceptance
7. **Comunicación**: Stakeholders, clientes, reguladores
8. **Post-mortem**: Análisis de causa raíz en 48h

### 6.3. Runbook de Failover (Checklist)

```markdown
# Runbook: Failover de Región Primaria a Secundaria

## Pre-Failover
- [ ] Confirmar anomalía con Prometheus/Grafana
- [ ] Verificar que no es false positive
- [ ] Notificar a Incident Commander
- [ ] Declarar nivel de incidente (P0/P1)
- [ ] Convocar war room si es P0

## Ejecución de Failover
- [ ] Route 53: Ajustar weights (primary 0%, secondary 100%)
- [ ] RDS: Promover Read Replica a Primary
- [ ] ElastiCache: Promover replica a Primary
- [ ] ArgoCD: Verificar sync en región secundaria
- [ ] S3: Confirmar CRR completado
- [ ] Kafka: Verificar MirrorMaker 2.0 sync

## Validación Post-Failover
- [ ] Health checks pasando en región secundaria
- [ ] Latencia p95 < 200ms
- [ ] Error rate < 1%
- [ ] RDS lag < 1s
- [ ] S3 replication lag < 15 min
- [ ] Smoke tests pasando (login, query, write)

## Comunicación
- [ ] Notificar a stakeholders internos (Slack #incidents)
- [ ] Notificar a clientes afectados (email + status page)
- [ ] Actualizar status page (status.hayate.io)
- [ ] Notificar a reguladores si aplica (GDPR 72h)

## Post-Failover
- [ ] Monitorear métricas por 2 horas
- [ ] Documentar timeline de incidente
- [ ] Programar post-mortem en 48h
- [ ] Identificar action items
- [ ] Actualizar runbook con lecciones aprendidas
```

---

## 7. DR Drills y Simulacros

### 7.1. Calendario de DR Drills

| Tipo de Drill | Frecuencia | Alcance | Participantes | Duración |
|---------------|------------|---------|---------------|----------|
| **Tabletop Exercise** | Trimestral | Escenario hipotético | CTO, SRE, Security, Legal | 2 horas |
| **Partial Failover** | Semestral | 1 componente (RDS o EKS) | SRE Team | 4 horas |
| **Full Failover** | Anual | Región completa | Toda la organización | 8 horas |
| **Chaos Engineering** | Trimestral | Fault injection en producción | SRE + Dev teams | 2 horas |
| **Backup Restore Test** | Mensual | 1 componente (RDS, S3, Redis) | SRE Team | 2 horas |
| **Ransomware Simulation** | Anual | Ataque simulado + recovery | Security + SRE + Legal | 8 horas |
| **Communication Drill** | Semestral | Stakeholder notification | PR + Legal + CTO | 1 hora |

### 7.2. Escenarios de DR Drills

| Escenario | Descripción | Complejidad | Impacto Esperado |
|-----------|-------------|-------------|------------------|
| **Escenario 1: RDS Primary Failure** | RDS primary cae, failover a replica | Media | RTO: 15 min, RPO: 1 min |
| **Escenario 2: EKS Cluster Failure** | Cluster Kubernetes completo cae | Alta | RTO: 30 min, RPO: 0 |
| **Escenario 3: Región Completa Caída** | us-east-1 completamente indisponible | Muy Alta | RTO: 1 hora, RPO: 15 min |
| **Escenario 4: Ransomware Attack** | Datos cifrados por atacante | Crítica | RTO: 4 horas, RPO: 24 horas |
| **Escenario 5: S3 WORM Corruption** | Datos WORM corruptos (extremadamente raro) | Crítica | RTO: 2 horas, RPO: 0 |
| **Escenario 6: Network Partition** | Split-brain entre regiones | Alta | RTO: 30 min, RPO: 5 min |
| **Escenario 7: DDoS Attack** | Ataque de denegación de servicio | Media | RTO: 15 min, RPO: 0 |
| **Escenario 8: Insider Threat** | Empleado malicioso borra datos | Alta | RTO: 2 horas, RPO: 1 hora |

### 7.3. Métricas de DR Drills

| Métrica | Objetivo | Medición |
|---------|----------|----------|
| **RTO real vs. objetivo** | < 110% del objetivo | Tiempo de recovery medido |
| **RPO real vs. objetivo** | < 100% del objetivo | Datos perdidos medidos |
| **% de pasos completados** | 100% | Checklist de runbook |
| **Tiempo de detección** | < 5 min | Desde fallo hasta alerta |
| **Tiempo de decisión** | < 15 min | Desde alerta hasta decisión de failover |
| **Tiempo de comunicación** | < 30 min | Desde decisión hasta stakeholders informados |
| **% de action items cerrados** | > 90% en 30 días | Post-mortem follow-up |

---

## 8. Business Continuity Plan (BCP)

### 8.1. Operaciones Manuales de Contingencia

**Escenario: Caída total de HAYATE por > 24 horas**

| Proceso Crítico | Procedimiento Manual | Responsable | Recursos Necesarios |
|-----------------|---------------------|-------------|---------------------|
| **Rescate de equinos** | Formularios en papel + fotos con timestamp | Rescatistas | Formularios impresos, cámaras |
| **Veterinaria de emergencia** | Historias clínicas en papel + llamadas telefónicas | Veterinarios | Formularios clínicos, teléfonos |
| **Adopciones** | Contratos en papel + verificación manual | Coordinadores | Contratos impresos, listas de espera |
| **Donaciones** | Transferencias bancarias manuales + recibos en papel | Finanzas | Cuentas bancarias, talonarios |
| **Notificaciones** | SMS masivos + llamadas telefónicas | Comunicaciones | Listas de contactos, teléfonos |
| **Reportes a SENASA** | Formularios oficiales en papel + envío físico | Compliance | Formularios oficiales, courier |

### 8.2. Plan de Comunicación de Crisis

| Audiencia | Canal | Mensaje Clave | Frecuencia |
|-----------|-------|---------------|------------|
| **Stakeholders internos** | Slack #incidents + email | Estado técnico, ETA de recuperación | Cada 30 min |
| **Clientes (santuarios)** | Email + status page | Impacto en operaciones, workarounds | Cada 1 hora |
| **Adoptantes/Donantes** | Email + redes sociales | Tranquilidad, datos seguros, ETA | Cada 2 horas |
| **Reguladores (SENASA)** | Email certificado + teléfono | Compliance, reportes alternativos | Según requerimiento |
| **Medios de comunicación** | Press release + vocero | Transparencia, acciones correctivas | Según severidad |
| **Empleados** | All-hands meeting + email | Rol de cada uno, próximos pasos | Cada 4 horas |

### 8.3. Workarounds por Motor

| Motor | Workaround Manual | Tiempo Máximo de Operación Manual |
|-------|-------------------|-----------------------------------|
| **RESCUE** | Formularios en papel + sync cuando disponible | 72 horas |
| **VITA** | Historias clínicas en papel + fotos | 48 horas |
| **MATCH** | Lista de espera en spreadsheet + llamadas | 1 semana |
| **OMOTE** | Landing page estática + formulario de contacto | 2 semanas |
| **KIZUSHI** | Logs locales en dispositivos + sync posterior | 72 horas |
| **HITO** | Lista de usuarios en spreadsheet + passwords temporales | 24 horas |
| **TENPO** | Control manual de instalaciones + formularios | 1 semana |

---

## 9. Roles y Responsabilidades

### 9.1. Equipo de Respuesta a Incidentes

| Rol | Responsabilidades | Contacto | Disponibilidad |
|-----|-------------------|----------|----------------|
| **Incident Commander** | Liderazgo de respuesta, decisiones críticas, comunicación ejecutiva | CTO o VP Engineering | 24/7/365 |
| **SRE Lead** | Ejecución de failover, recuperación de infraestructura | SRE Manager | 24/7/365 |
| **Security Lead** | Análisis de ataque, contención de brechas | CISO | 24/7/365 |
| **Communications Lead** | Comunicación con stakeholders, medios, reguladores | PR Manager | Business hours + on-call |
| **Legal Counsel** | Implicaciones legales, notificaciones regulatorias | General Counsel | Business hours + on-call |
| **Motor Owners** | Recuperación de motores específicos, validación de datos | Lead de cada motor | Business hours + on-call |
| **Customer Success** | Comunicación con clientes, workarounds | CS Manager | Business hours + on-call |

### 9.2. Matriz RACI de DR

| Actividad | Incident Commander | SRE Lead | Security Lead | Comms Lead | Legal | Motor Owners |
|-----------|-------------------|----------|---------------|------------|-------|--------------|
| **Detectar incidente** | I | R | C | I | I | I |
| **Declarar crisis** | A | C | C | I | I | I |
| **Ejecutar failover** | A | R | C | I | I | C |
| **Contener ataque** | A | C | R | I | C | I |
| **Comunicar a stakeholders** | A | I | I | R | C | I |
| **Notificar a reguladores** | A | I | C | C | R | I |
| **Recuperar datos** | A | R | C | I | I | C |
| **Validar recuperación** | A | C | C | I | I | R |
| **Post-mortem** | A | R | R | C | C | C |
| **Action items follow-up** | A | R | R | C | C | R |

**RACI Legend**: R = Responsible, A = Accountable, C = Consulted, I = Informed

---

## 10. Comunicación Durante Incidentes

### 10.1. Status Page Pública

**URL**: `status.hayate.io`

**Componentes monitoreados:**

| Componente | Estado | Última Actualización |
|------------|--------|---------------------|
| **API Gateway** | 🟢 Operational | 2026-12-10 14:30 UTC |
| **Autenticación (SHUGO)** | 🟢 Operational | 2026-12-10 14:30 UTC |
| **Operaciones de Rescate** | 🟢 Operational | 2026-12-10 14:30 UTC |
| **Veterinaria de Emergencia** | 🟢 Operational | 2026-12-10 14:30 UTC |
| **Portal de Adopción** | 🟢 Operational | 2026-12-10 14:30 UTC |
| **Gestión de Donaciones** | 🟢 Operational | 2026-12-10 14:30 UTC |
| **Notificaciones** | 🟢 Operational | 2026-12-10 14:30 UTC |
| **Integraciones Oficiales** | 🟢 Operational | 2026-12-10 14:30 UTC |

**Estados posibles:**
- 🟢 **Operational**: Todo funcionando normalmente
- 🟡 **Degraded Performance**: Lentitud o errores intermitentes
- 🟠 **Partial Outage**: Algunos componentes caídos
- 🔴 **Major Outage**: Servicio principal caído
- ⚫ **Maintenance**: Mantenimiento programado

### 10.2. Templates de Comunicación

**Template 1: Detección de Incidente**

```
Asunto: [INCIDENTE P0] Degradación de servicio en HAYATE

Hola [Stakeholder],

Hemos detectado una anomalía en nuestros sistemas a las [HH:MM UTC].

**Impacto**: [Descripción del impacto en operaciones]
**Acciones tomadas**: [Failover en progreso / Investigación en curso]
**ETA de resolución**: [TBD / XX horas]

Próxima actualización en [30 min / 1 hora].

Status page: status.hayate.io
Contacto de emergencia: incidents@hayate.io

Saludos,
Equipo de Operaciones HAYATE
```

**Template 2: Resolución de Incidente**

```
Asunto: [RESUELTO] Incidente P0 - Servicio restaurado

Hola [Stakeholder],

El incidente detectado a las [HH:MM UTC] ha sido resuelto a las [HH:MM UTC].

**Duración total**: [X horas Y minutos]
**Causa raíz**: [Descripción técnica]
**Datos afectados**: [Ninguno / Descripción]
**Acciones preventivas**: [Lista de action items]

Post-mortem completo disponible en: [link]

Disculpas por las molestias.

Saludos,
Equipo de Operaciones HAYATE
```

---

## 11. Post-Mortem y Mejora Continua

### 11.1. Formato de Post-Mortem

```markdown
# Post-Mortem: [Título del Incidente]

**Fecha**: YYYY-MM-DD  
**Duración**: X horas Y minutos  
**Severidad**: P0/P1/P2/P3  
**Incident Commander**: [Nombre]  

## Resumen Ejecutivo
[Breve descripción del incidente, impacto y resolución]

## Timeline
- **HH:MM UTC** - Detección de anomalía
- **HH:MM UTC** - Declaración de incidente P0
- **HH:MM UTC** - Inicio de failover
- **HH:MM UTC** - Failover completado
- **HH:MM UTC** - Servicio restaurado

## Causa Raíz
[Análisis técnico de qué falló y por qué]

## Impacto
- **Usuarios afectados**: [Número]
- **Datos perdidos**: [Descripción]
- **Impacto financiero**: [USD estimado]
- **Impacto reputacional**: [Descripción]

## Qué Funcionó Bien
- [Lista de aspectos positivos]

## Qué Podría Mejorar
- [Lista de aspectos a mejorar]

## Action Items
| # | Acción | Responsable | Fecha Límite | Estado |
|---|--------|-------------|--------------|--------|
| 1 | [Acción específica] | [Nombre] | YYYY-MM-DD | [Open/In Progress/Done] |
| 2 | [Acción específica] | [Nombre] | YYYY-MM-DD | [Open/In Progress/Done] |

## Lecciones Aprendidas
- [Lista de aprendizajes clave]

## Métricas
- **MTTD (Mean Time to Detect)**: X minutos
- **MTTR (Mean Time to Resolve)**: X horas
- **RTO real**: X minutos (objetivo: Y minutos)
- **RPO real**: X minutos (objetivo: Y minutos)
```

### 11.2. Seguimiento de Action Items

| Action Item | Responsable | Fecha Límite | Estado | Bloqueadores |
|-------------|-------------|--------------|--------|--------------|
| [Ejemplo] Actualizar runbook de failover | SRE Lead | 2026-12-20 | ✅ Done | — |
| [Ejemplo] Implementar health check adicional | DevOps | 2026-12-25 | 🟡 In Progress | Dependencia de motor UMA |
| [Ejemplo] Capacitación de equipo en nuevo procedimiento | Training | 2027-01-10 | 🔴 Open | Programación de sesiones |

---

## 12. ADRs de Disaster Recovery

### 12.1. ADR-DR-001: Multi-Región Active-Standby con RTO < 1h

- **Estado**: Aceptado
- **Contexto**: HAYATE opera en múltiples jurisdicciones con requisitos de disponibilidad crítica; una caída de región no puede detener operaciones de rescate.
- **Decisión**: Implementar arquitectura multi-región active-standby con RDS cross-region replication, S3 CRR y Route 53 failover.
- **Consecuencias**:
  - ✅ RTO < 1 hora, RPO < 15 minutos
  - ✅ Resiliencia ante caídas de región completa
  - ✅ Compliance con regulaciones de data residency
  - ⚠️ Costo 2.5x vs. single-region
  - ⚠️ Complejidad de replicación de datos
  - ⚠️ Testing de failover requiere coordinación

### 12.2. ADR-DR-002: KIZUSHI WORM con Triple Replicación

- **Estado**: Aceptado
- **Contexto**: Los datos de auditoría sellados con PQC + LTV son irrecuperables si se pierden; deben tener redundancia máxima.
- **Decisión**: Implementar triple replicación de KIZUSHI WORM en 3 regiones geográficas con verificación de integridad continua.
- **Consecuencias**:
  - ✅ Durabilidad de 99.999999999% (11 nueves)
  - ✅ Recuperación ante desastre de región completa
  - ✅ Compliance con requisitos legales de retención
  - ⚠️ Costo 3x de almacenamiento
  - ⚠️ Latencia de escritura (3 regiones)
  - ⚠️ Complejidad de consistencia eventual

### 12.3. ADR-DR-003: KIDŌ Offline-First como DR Natural

- **Estado**: Aceptado
- **Contexto**: Las operaciones de rescate no pueden detenerse ni siquiera ante caídas totales de infraestructura.
- **Decisión**: KIDŌ permite operación 100% offline con sync cuando hay conectividad; esto actúa como DR natural para operaciones de campo.
- **Consecuencias**:
  - ✅ Operación continua sin conectividad
  - ✅ Resiliencia inherente a caídas de infraestructura
  - ✅ Datos protegidos en dispositivo (SQLCipher + TEE)
  - ⚠️ Conflictos de sync requieren CRDTs
  - ⚠️ Storage limitado en dispositivo
  - ⚠️ Complejidad de resolución de conflictos

### 12.4. ADR-DR-004: DR Drills Semestrales Obligatorios

- **Estado**: Aceptado
- **Contexto**: Un plan de DR no probado es un plan que fallará en producción; se necesitan pruebas regulares.
- **Decisión**: Implementar DR drills semestrales con escenarios realistas, medición de RTO/RPO real, y post-mortem obligatorio.
- **Consecuencias**:
  - ✅ Validación real de planes de recuperación
  - ✅ Identificación de gaps antes de incidentes reales
  - ✅ Cultura de resiliencia en la organización
  - ⚠️ Costo de tiempo de engineering (8 horas/drill)
  - ⚠️ Posible impacto en producción (mitigado con blast radius control)
  - ⚠️ Requiere coordinación multi-equipo

### 12.5. ADR-DR-005: Chaos Engineering Trimestral en Producción

- **Estado**: Aceptado
- **Contexto**: Los fallos reales son más complejos que los simulados; se necesita inyección de caos controlado en producción.
- **Decisión**: Implementar Chaos Engineering con Gremlin/Chaos Toolkit, inyectando fallos controlados (caída de región, latencia, pérdida de paquetes) en producción.
- **Consecuencias**:
  - ✅ Identificación de single points of failure
  - ✅ Validación de circuit breakers y fallbacks
  - ✅ Cultura de resiliencia proactiva
  - ⚠️ Riesgo de impacto en usuarios (mitigado con blast radius control)
  - ⚠️ Requiere madurez operativa
  - ⚠️ Costo de herramientas y tiempo de engineering

### 12.6. ADR-DR-006: Backups Inmutables con WORM + PQC

- **Estado**: Aceptado
- **Contexto**: Los ataques de ransomware pueden cifrar backups si no están protegidos; se necesita inmutabilidad criptográfica.
- **Decisión**: Implementar backups en S3 WORM con Object Lock, cifrados con PQC y verificación de integridad con hash SHA-512 encadenado.
- **Consecuencias**:
  - ✅ Protección contra ransomware (backups inmutables)
  - ✅ Validez legal 20+ años (PQC + LTV)
  - ✅ Compliance con regulaciones de retención
  - ⚠️ Costo de WORM storage (más alto que estándar)
  - ⚠️ No se pueden eliminar backups antes de retención
  - ⚠️ Complejidad de gestión de claves PQC

### 12.7. ADR-DR-007: Business Continuity con Operaciones Manuales

- **Estado**: Aceptado
- **Contexto**: Si HAYATE cae por > 24 horas, las operaciones de rescate y veterinaria deben continuar manualmente.
- **Decisión**: Mantener procedimientos manuales documentados, formularios impresos y protocolos de comunicación alternativos para operaciones críticas.
- **Consecuencias**:
  - ✅ Continuidad de operaciones críticas sin sistema
  - ✅ Protección de vidas animales ante caídas prolongadas
  - ✅ Compliance con requisitos de continuidad de negocio
  - ⚠️ Costo de mantenimiento de procedimientos manuales
  - ⚠️ Requiere capacitación periódica de personal
  - ⚠️ Riesgo de errores humanos en operaciones manuales

---

## 13. Referencias Cruzadas

### 13.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD, DevSecOps, GitOps |
| **Crisis Management Protocol** | `00_Global/D_Operaciones/Crisis_Management_Protocol.md` | Gestión de incidentes |
| **Offline First Strategy** | `00_Global/D_Operaciones/Offline_First_Strategy.md` | KIDŌ offline-first |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Amenazas y controles |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | Requisitos regulatorios |
| **Data Strategy** | `00_Global/C_Seguridad_Datos/Data_Strategy.md` | Retención y archivado |
| **KIDŌ Engine Architecture** | `00_Global/B_Arquitectura/KIDO_Engine_Architecture.md` | Offline-first + CRDTs |
| **KIZUSHI Engine Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | WORM + audit trail |
| **System Architecture Overview** | `00_Global/B_Arquitectura/System_Architecture_Overview.md` | Arquitectura multi-región |

### 13.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **ISO 22301** | ISO | https://www.iso.org/ | Business continuity management |
| **ISO 27031** | ISO | https://www.iso.org/ | ICT readiness for business continuity |
| **NIST SP 800-34** | NIST | https://csrc.nist.gov/ | Contingency planning |
| **ITIL 4** | Axelos | https://www.axelos.com/ | Service continuity management |
| **SRE Book** | Google | https://sre.google/ | Site reliability engineering |
| **Chaos Engineering** | Principles | https://principlesofchaos.org/ | Resilience testing |
| **Well-Architected Framework** | AWS | https://aws.amazon.com/ | Reliability pillar |
| **Azure Well-Architected** | Microsoft | https://learn.microsoft.com/ | Reliability pillar |

### 13.3. Herramientas de DR Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Backup** | AWS Backup, Veeam, Rubrik | Automated backups |
| **DR Orchestration** | AWS CloudEndure, Zerto | Automated failover |
| **Chaos Engineering** | Gremlin, Chaos Toolkit, Litmus | Fault injection |
| **Monitoring** | Prometheus, Grafana, Datadog | Anomaly detection |
| **Incident Management** | PagerDuty, Opsgenie, Jira Service Management | Alerting + on-call |
| **Status Page** | Atlassian Statuspage, Instatus | Public communication |
| **Post-Mortem** | Jira, Notion, Blameless | Incident learning |
| **Communication** | Slack, Microsoft Teams, Zoom | War room coordination |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Disaster Recovery Plan con BIA, multi-región, RTO/RPO, backups, failover, DR drills, BCP, roles, comunicación y post-mortem |

---

## 📎 Anexos

- **Anexo A:** Runbooks de failover por componente (`00_Global/D_Operaciones/Runbooks/Failover_Runbooks/`)
- **Anexo B:** Checklist de DR drills (`00_Global/D_Operaciones/DR_Drill_Checklist.md`)
- **Anexo C:** Templates de comunicación de crisis (`00_Global/D_Operaciones/Crisis_Communication_Templates.md`)
- **Anexo D:** Formato de post-mortem (`00_Global/D_Operaciones/Post_Mortem_Template.md`)
- **Anexo E:** Matriz de contactos de emergencia (`00_Global/D_Operaciones/Emergency_Contacts.xlsx`)
- **Anexo F:** Procedimientos manuales de contingencia (`00_Global/D_Operaciones/Manual_Procedures/`)
- **Anexo G:** Reportes de DR drills históricos (`00_Global/D_Operaciones/DR_Drill_Reports/`)
- **Anexo H:** ISO 22301 Compliance Checklist (`00_Global/D_Operaciones/ISO22301_Checklist.md`)
- **Anexo I:** AWS Well-Architected Reliability Pillar (`https://aws.amazon.com/architecture/well-architected/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — La resiliencia como pilar de confianza en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚠️ Este documento contiene información sensible de operaciones. Acceso restringido.</i>
</div>