# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-10: Actualizar Atributos con Versionado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-10 — Actualizar Atributos con Versionado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs, Ethics Board y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP API Security Top 10, NIST SP 800-30, ISO 27005, HL7 FHIR R4, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20, UCUM, Escala de Henneke  
> **Mermaid Version:** 11.x (flowchart con subgraphs)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodologías de Análisis de Amenazas](#2-metodologías-de-análisis-de-amenazas)
- [3. Superficie de Ataque y Límites de Confianza](#3-superficie-de-ataque-y-límites-de-confianza)
- [4. Análisis de Amenazas STRIDE](#4-análisis-de-amenazas-stride)
- [5. Análisis de Amenazas OWASP API Security Top 10](#5-análisis-de-amenazas-owasp-api-security-top-10)
- [6. Análisis de Privacidad LINDDUN](#6-análisis-de-privacidad-linddun)
- [7. Matriz de Riesgos DREAD](#7-matriz-de-riesgos-dread)
- [8. Controles de Seguridad y Mitigaciones](#8-controles-de-seguridad-y-mitigaciones)
- [9. Seguridad del Identity Lifecycle](#9-seguridad-del-identity-lifecycle)
- [10. Seguridad del Async Processing Lifecycle](#10-seguridad-del-async-processing-lifecycle)
- [11. Seguridad en Integraciones Regulatorias](#11-seguridad-en-integraciones-regulatorias)
- [12. Estrategia de Pruebas de Penetración (Pentesting)](#12-estrategia-de-pruebas-de-penetración-pentesting)
- [13. Gestión de Incidentes y Respuesta](#13-gestión-de-incidentes-y-respuesta)
- [14. ADRs de Seguridad](#14-adrs-de-seguridad)
- [15. Riesgos Residuales Específicos](#15-riesgos-residuales-específicos)
- [16. Referencias Cruzadas](#16-referencias-cruzadas)
- [17. Historial de Cambios](#17-historial-de-cambios)
- [18. Anexos](#18-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UC-Specific Security Threats** presenta el análisis exhaustivo de amenazas para el caso de uso **UMA-10: Actualizar Atributos con Versionado**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias), UC10 implica una **operación de versionado temporal de atributos clínicos y operativos con validación multi-nivel, sincronización eventual con UMA-15/17/SENASA, firma digital del veterinario, detección de anomalías y tendencias con ML, y exportación en HL7 FHIR R4** con particularidades críticas desde el punto de vista de seguridad y privacidad:

- **Versionado temporal explícito** con `valid_from` y `valid_to`
- **Almacenamiento Snapshot + Delta** para optimización de storage
- **Validación multi-nivel** (rangos por especie/raza/edad, unidades UCUM, coherencia temporal, coherencia entre atributos)
- **Firma digital obligatoria** para atributos clínicos críticos
- **Registro histórico inmutable** con firmas PQC + LTV en KIZUSHI
- **Sincronización eventual** con UMA-15 (perfil), UMA-17 (pasaporte) y SENASA
- **Detección de anomalías y tendencias** mediante ML
- **Exportación en formatos estándar** (PDF, JSON, HL7 FHIR R4 Observation)
- **Cumplimiento de estándares** HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos del versionado temporal de atributos clínicos y operativos
2. **Evaluar riesgos** de integridad del audit trail, justificaciones cifradas, snapshots, deltas y versiones
3. **Definir controles técnicos** para APIs regulatorias, circuit breakers y append-only enforcement
4. **Garantizar compliance** con HL7 FHIR R4, UCUM, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 16 y 20
5. **Servir como input** para el Threat Model global y equipos de Legal/Compliance/DPO
6. **Documentar estrategias** de fallback graceful y reconciliación
7. **Proteger justificaciones** contra accesos no autorizados (GDPR Art. 5, 7)
8. **Proteger historial inmutable** contra manipulación
9. **Proteger procesamiento masivo** contra ataques de denegación de servicio
10. **Proteger rangos y umbrales** contra manipulación
11. **Proteger sincronización** contra ejecución no autorizada
12. **Proteger integración** con UMA-15, UMA-17, SENASA y HL7 FHIR
13. **Proteger detección ML** contra adversarial attacks

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque de versionado temporal** (atributo, versión, snapshot, delta, alerta)
- ✅ **Límites de confianza transaccionales** (Unit of Work, ACID boundaries, optimistic locking)
- ✅ **Análisis STRIDE** completo (35 amenazas específicas de UC10)
- ✅ **Análisis OWASP API Security Top 10** (14 amenazas específicas de API)
- ✅ **Análisis LINDDUN** para privacidad de justificaciones, atributos clínicos e historial
- ✅ **Matriz DREAD** para priorización de riesgos
- ✅ **Controles de mitigación** (mTLS, Append-Only triggers, Optimistic Locking, Circuit Breakers, ZKP, AES-256-GCM, PQC, UMA-15/17/SENASA invalidation)
- ✅ **Estrategia de Pentesting** (OWASP API Security Top 10 + identidad + sincronización + reconciliación + ML)
- ✅ **Playbooks de incidentes** regulatorios, legales, éticos y de UMA-15/17/SENASA
- ✅ **10 ADRs de seguridad** y **20 riesgos residuales**

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad e Integridad CRUD+Version+Track+Alert)

| Amenaza | Descripción | Ejemplo en UC10 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de APIs regulatorias, UMA-15/17, SENASA o HL7 FHIR | Atacante intercepta y falsifica respuesta de UMA-15 API. |
| **T**ampering | Alteración del audit trail, historial, versiones, snapshots, deltas o justificaciones | Modificar `audit_entries` para ocultar un cambio de atributo, o alterar `versiones`. |
| **R**epudiation | Negación de una solicitud de cambio, restauración de versión o exportación | El Veterinario niega haber registrado una versión; el Coordinador niega haber ejecutado actualización masiva. |
| **I**nformation Disclosure | Fuga de justificaciones, atributos clínicos privados o historial | Revelar públicamente justificaciones privadas, o filtrar historial de versiones. |
| **D**enial of Service (DoS) | Bloqueo del versionado de atributos, sincronización o reconciliación | Flood de requests para agotar locks de optimistic locking, o saturar job scheduler. |
| **E**levation of Privilege | Bypass de validaciones de atributos, rangos, umbrales o firma digital | Forzar la ejecución de una versión sin firma digital válida. |

### 2.2. OWASP API Security Top 10 (Amenazas Específicas de API)

| # | Amenaza API | Descripción | Ejemplo en UC10 |
|---|-------------|-------------|-----------------|
| **API1** | **Broken Object Level Authorization (BOLA)** | Acceso a atributos de otro tenant | Atacante consulta atributo de otro santuario. |
| **API2** | **Broken Authentication** | Robo de tokens o sesiones | Atacante usa token expirado para crear versión. |
| **API3** | **Broken Object Property Level Authorization** | Mass assignment en campos protegidos | Inyectar `estado: 'Invalidada'` en request de versión. |
| **API4** | **Unrestricted Resource Consumption** | Agotamiento de recursos por justificaciones largas | Flood de justificaciones de 1000 caracteres para agotar storage. |
| **API5** | **Broken Function Level Authorization** | Acceso a funciones de rollback sin permisos | Coordinador ejecuta rollback sin rol adecuado. |
| **API6** | **Unrestricted Access to Sensitive Business Flows** | Automatización de versiones masivas | Bot ejecuta miles de versiones falsas. |
| **API7** | **Server Side Request Forgery (SSRF)** | Inyección de URLs maliciosas en callbacks | Inyectar URL interna en `sincronizacion_externa`. |
| **API8** | **Security Misconfiguration** | Configuración incorrecta de UMA-15/17 | UMA-15 sin invalidación rápida configurada. |
| **API9** | **Improper Inventory Management** | Uso de APIs deprecadas | Usar versión antigua de API HL7 FHIR. |
| **API10** | **Unsafe Consumption of APIs** | Consumo inseguro de APIs de UMA-15/17 | No validar schema de respuesta de UMA-15. |

### 2.3. LINDDUN (Privacidad de Justificaciones, Atributos Clínicos e Historial)

| Amenaza | Descripción | Ejemplo en UC10 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de atributos con equinos específicos | Cruzar atributos para identificar equinos en diferentes santuarios. |
| **I**dentifiability | Identificación del Veterinario que registró la versión | Actor DID en `audit_entries`. |
| **N**on-repudiation | Imposibilidad de negar (Privacidad) | Obligar al Veterinario a revelar su identidad para registrar versión. |
| **D**etectability | Detección de patrones de versionado | Monitorizar la cola de versiones para inferir operativos masivos. |
| **D**isclosure | Revelación de justificaciones, atributos o historial | Exponer el contenido completo de justificaciones privadas. |
| **U**nawareness | Falta de conciencia | El Propietario no sabe que sus atributos fueron versionados. |
| **N**on-compliance | Incumplimiento de retención del audit trail | Eliminar entradas de `audit_entries` violando append-only. |

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Cliente["Zona de Cliente (No Confiable)"]
        Attacker["Actor Malicioso<br/>(Veterinario/Coordinador/Propietario)"]
        App["WebForm / MobileApp"]
    end

    subgraph DMZ["Zona Semi-Confiable (API Gateway / DMZ)"]
        Gateway["API Gateway<br/>(WAF, Rate Limiting)"]
    end

    subgraph Internal["Zona Confiable (Red Interna / VPC)"]
        UMA["UMA Engine<br/>(Gestion Versionado Atributos)"]
        Validation["Validation Services<br/>(Multi-nivel)"]
        MLDetection["ML Detection Services<br/>(Anomalias + Tendencias)"]
        Jobs["Job Services<br/>(Async Processing)"]
        Checkpoint["Checkpoint Services<br/>(Recovery)"]
        DB["PostgreSQL<br/>(ACID, Append-Only, Optimistic Locking)"]
        Redis["Redis<br/>(Cache, Circuit Breakers, Locks, Checkpoints)"]
    end

    subgraph External["Zona de Integraciones Regulatorias (Extranet/Internet)"]
        UMA15["UMA-15 API"]
        UMA17["UMA-17 API"]
        SENASA["SENASA API"]
        HL7["HL7 FHIR Server"]
        UMA01["UMA-01"]
        UMA02["UMA-02"]
        UMA04["UMA-04"]
        UMA06["UMA-06"]
        UMA08["UMA-08"]
        UMA09["UMA-09"]
    end

    subgraph Crypto["Zona Criptografica (KIZUSHI + S3 WORM)"]
        KIZUSHI["KIZUSHI<br/>(PQC + LTV)"]
        S3WORM["S3 WORM<br/>(Justificaciones + Snapshots + Deltas + LTV)"]
    end

    Cliente -->|1: TLS 1.3 + JWT| DMZ
    DMZ -->|2: mTLS + Internal Auth| Internal
    Internal -->|3: mTLS + Payload Signing| External
    Internal -->|4: mTLS + PQC Signatures| Crypto

    Attacker --> App
    App --> Gateway
    Gateway --> UMA
    UMA --> DB
    UMA --> Redis
    Validation --> UMA
    MLDetection --> UMA
    Jobs --> Redis
    Checkpoint --> Redis
    UMA --> UMA15
    UMA --> UMA17
    UMA --> SENASA
    UMA --> HL7
    UMA --> UMA01
    UMA --> UMA02
    UMA --> UMA04
    UMA --> UMA06
    UMA --> UMA08
    UMA --> UMA09
    UMA --> KIZUSHI
    KIZUSHI --> S3WORM

    classDef untrusted fill:#c0392b,stroke:#922b21,color:#fff
    classDef semi fill:#f39c12,stroke:#d35400,color:#fff
    classDef trusted fill:#27ae60,stroke:#1e8449,color:#fff
    classDef crypto fill:#8e44ad,stroke:#6c3483,color:#fff

    class Cliente untrusted
    class DMZ semi
    class Internal trusted
    class External trusted
    class Crypto crypto
```

### 3.2. Activos Críticos

| Activo | Tipo | Criticidad | Impacto si es comprometido |
|--------|------|------------|----------------------------|
| **Tabla `audit_entries`** | Integridad | 🔴 Crítica | Pérdida de audit trail legal, incumplimiento ISO 27001/SOC 2. |
| **Tabla `versiones`** | Integridad | 🔴 Crítica | Pérdida de trazabilidad de cambios, violación HL7 FHIR. |
| **Tabla `justificaciones`** | Privacidad | 🔴 Crítica | Fuga de datos personales, violación de GDPR Art. 5, 7. |
| **Tabla `atributos_versionados`** | Integridad | 🟠 Alta | Registros falsos de atributos. |
| **Tabla `snapshots`** | Integridad | 🟠 Alta | Snapshots alterados, pérdida de datos históricos. |
| **Tabla `deltas`** | Integridad | 🟠 Alta | Deltas manipulados, reconstrucción incorrecta de versiones. |
| **Tabla `alertas_anomalias`** | Integridad | 🟠 Alta | Alertas falsas o suprimidas. |
| **Tabla `alertas_tendencias`** | Integridad | 🟠 Alta | Tendencias manipuladas. |
| **Tabla `configuraciones_umbrales`** | Integridad | 🟠 Alta | Umbrales manipulados, detección ML comprometida. |
| **Tabla `patrones_tendencia`** | Integridad | 🟠 Alta | Patrones ML manipulados. |
| **Tabla `rangos_validos`** | Integridad | 🟠 Alta | Rangos alterados, validación comprometida. |
| **Tabla `firmas_digitales`** | Integridad | 🔴 Crítica | Firmas falsificadas, no repudio perdido. |
| **Credenciales APIs UMA-15/17/SENASA/HL7** | Acceso | 🔴 Crítica | Falsificación de sincronizaciones. |
| **Claves de Firma PQC (KIZUSHI)** | Criptografía | 🔴 Crítica | Falsificación de eventos de versionado, invalidez legal. |
| **Claves de Cifrado de Justificaciones** | Criptografía | 🔴 Crítica | Acceso a justificaciones sin autorización. |
| **Modelos ML de Detección** | Integridad | 🟠 Alta | Modelos envenenados, falsos negativos/positivos. |
| **LTV Archives en S3 WORM** | Integridad | 🔴 Crítica | Pérdida de validez legal de reportes. |
| **Circuit Breaker State** | Resiliencia | 🟠 Alta | Cascading failures, degradación de servicio. |
| **Distributed Locks** | Concurrencia | 🟠 Alta | Ejecución duplicada de jobs, race conditions. |
| **UMA-15/17/SENASA Cache** | Integridad | 🟠 Alta | Sincronizaciones obsoletas o manipuladas. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC10

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-----------|---------|---------------------|------------------|---------|------|-------|--------|
| **T-UC10-001** | **Spoofing** | Suplantación de respuesta de UMA-15 | UMA15Integration | DNS Spoofing / MitM en API UMA-15 | Alto | Baja | **8.5** | Mitigado |
| **T-UC10-002** | **Spoofing** | Suplantación de respuesta de UMA-17 | UMA17Integration | DNS Spoofing / MitM en API UMA-17 | Alto | Baja | **8.5** | Mitigado |
| **T-UC10-003** | **Spoofing** | Suplantación de respuesta de SENASA | SENASANotifier | DNS Spoofing / MitM en API SENASA | Alto | Baja | **8.5** | Mitigado |
| **T-UC10-004** | **Spoofing** | Suplantación de respuesta de HL7 FHIR | HL7FHIRConverter | DNS Spoofing / MitM en HL7 Server | Alto | Baja | **8.5** | Mitigado |
| **T-UC10-005** | **Spoofing** | Suplantación de firma digital del Veterinario | FirmaDigitalValidator | Robo de certificado o clave privada | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-006** | **Tampering** | Modificación de `audit_entries` (borrar registro) | PostgreSQL | Acceso directo a BD o inyección SQL | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC10-007** | **Tampering** | Alteración del campo `version` para bypass de optimistic locking | AtributoVersionado Entity | Inyección en el proceso de versionado | Alto | Baja | **8.0** | Mitigado |
| **T-UC10-008** | **Tampering** | Modificación de `versiones` | Version Entity | Acceso no autorizado a BD | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC10-009** | **Tampering** | Alteración de `snapshots` | Snapshot Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-010** | **Tampering** | Modificación de `deltas` | Delta Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-011** | **Tampering** | Alteración de `justificaciones.texto_cifrado` | Justificacion Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-012** | **Tampering** | Modificación de `rangos_validos` | RangoValido Entity | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC10-013** | **Tampering** | Alteración de `configuraciones_umbrales` | ConfiguracionUmbrales Entity | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC10-014** | **Tampering** | Modificación de `patrones_tendencia` | PatronTendencia Entity | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC10-015** | **Tampering** | Alteración del estado de circuit breaker en Redis | CircuitBreaker | Acceso no autorizado a Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC10-016** | **Tampering** | Manipulación de jobs en Redis | Job Scheduler | Acceso no autorizado a Redis | Alto | Media | **8.5** | Mitigado |
| **T-UC10-017** | **Tampering** | Modificación de `alertas_anomalias` o `alertas_tendencias` | Alerta Entities | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC10-018** | **Tampering** | Envenenamiento de modelos ML | ML Detection Services | Adversarial attacks en datos de entrenamiento | Alto | Media | **8.5** | Mitigado |
| **T-UC10-019** | **Repudiation** | Negación de la creación de versión por parte del Veterinario | Version Entity | Falta de firma PQC en el registro | Medio | Media | **7.0** | Mitigado |
| **T-UC10-020** | **Repudiation** | Negación de la ejecución de restauración | Version Entity | Falta de firma del Veterinario | Alto | Baja | **8.0** | Mitigado |
| **T-UC10-021** | **Repudiation** | Negación del rollback por parte del Administrador | RollbackManager | Falta de firma del Admin | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-022** | **Info Disclosure** | Fuga del valor completo del checksum en perfil público | OMOTE / Publication Firewall | Query no autorizada a vista pública | Alto | Media | **8.0** | Mitigado |
| **T-UC10-023** | **Info Disclosure** | Fuga de justificaciones cifradas | Justificacion Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-024** | **Info Disclosure** | Revelación de atributos clínicos privados en logs | AtributoVersionado Entity | Logs no sanitizados en errores de API | Alto | Media | **8.0** | Mitigado |
| **T-UC10-025** | **Info Disclosure** | Fuga de historial de versiones | Version Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-026** | **Info Disclosure** | Fuga de contenido de alertas | AlertaAnomalia/AlertaTendencia | Acceso no autorizado a storage | Alto | Media | **8.0** | Mitigado |
| **T-UC10-027** | **Info Disclosure** | Fuga de modelos ML | ML Detection Services | Acceso no autorizado a modelos | Alto | Baja | **8.0** | Mitigado |
| **T-UC10-028** | **DoS** | Agotamiento de storage por justificaciones largas | Justificacion | Flood de justificaciones de 1000 caracteres | Alto | Media | **7.5** | Mitigado |
| **T-UC10-029** | **DoS** | Agotamiento de locks de BD por requests concurrentes | PostgreSQL | Flood de requests al mismo `atributo_id` | Medio | Media | **7.5** | Mitigado |
| **T-UC10-030** | **DoS** | Saturación de job scheduler | JobSchedulerService | Flood de jobs | Medio | Baja | **6.0** | Mitigado |
| **T-UC10-031** | **DoS** | Saturación de detección ML | ML Detection Services | Flood de requests de detección | Medio | Baja | **6.0** | Mitigado |
| **T-UC10-032** | **Elevation of Privilege** | Bypass de validación de rangos | ValidadorAtributos | Manipulación de payload o cache poisoning | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-033** | **Elevation of Privilege** | Forzar ejecución de versión maliciosa | GestorVersiones | Inyección de código en versión | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-034** | **Elevation of Privilege** | Forzar rollback sin permisos | RollbackManager | Bypass de validación de permisos | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-035** | **Elevation of Privilege** | Forzar transición de estado inválida en versión | EstadoVersion | Manipulación de parámetros en API | Alto | Baja | **8.5** | Mitigado |
| **T-UC10-036** | **Elevation of Privilege** | Cancelar alertas de re-verificación de otro tenant | AlertCanceller | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **T-UC10-037** | **Elevation of Privilege** | Inyección de mass assignment en `CrearVersionCommand` | API Endpoint | Envío de campos no permitidos (ej: `estado: 'Invalidada'`) | Alto | Media | **8.5** | Mitigado |
| **T-UC10-038** | **Spoofing** | Suplantación de identidad del Veterinario | GestorVersiones | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC10-039** | **Spoofing** | Suplantación de identidad del Coordinador | GestorVersiones | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC10-040** | **Spoofing** | Suplantación de identidad del Propietario | ExportadorHistorial | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |

### 4.2. Controles Específicos para Amenazas STRIDE

| Amenaza | Control de Mitigación | Implementación |
|---------|----------------------|----------------|
| **T-UC10-001 a T-UC10-004** | mTLS + Payload Signing + Certificate Pinning | UMA15Client, UMA17Client, SENASAClient, HL7Client |
| **T-UC10-005** | Firma Digital con Certificado X.509 + Biometría | FirmaDigitalValidator + SHUGO IAM |
| **T-UC10-006** | Append-Only Triggers + PQC Signatures | AuditTrailManager con KIZUSHI WORM |
| **T-UC10-007** | Optimistic Locking con campo `version` | AtributoVersionado, Version entities |
| **T-UC10-008** | Append-Only Triggers + PQC Signatures | Version con KIZUSHI WORM |
| **T-UC10-009 a T-UC10-010** | AES-256-GCM Encryption + Integrity Checksums | GestorSnapshots, GestorDeltas |
| **T-UC10-011** | AES-256-GCM Encryption | GestorJustificaciones |
| **T-UC10-012 a T-UC10-014** | Database Constraints + Audit Trail | Rangos, Umbrales, Patrones con triggers |
| **T-UC10-015** | Redis Access Control + State Verification | CircuitBreaker con signed state |
| **T-UC10-016** | Redis Access Control + Audit Trail | JobSchedulerService con audit |
| **T-UC10-017** | Append-Only Triggers + PQC Signatures | Alertas con KIZUSHI WORM |
| **T-UC10-018** | Model Validation + Adversarial Testing | ML Detection Services con validación |
| **T-UC10-019 a T-UC10-021** | PQC Signatures + Digital Signatures | AuditEntry con firmas PQC |
| **T-UC10-022** | Publication Firewall + Data Masking | Vistas SQL con masking |
| **T-UC10-023 a T-UC10-027** | AES-256-GCM Encryption + Access Control | GestorJustificaciones, GestorVersiones |
| **T-UC10-028 a T-UC10-031** | Rate Limiting + Circuit Breakers | API Gateway + Resilience4j |
| **T-UC10-032 a T-UC10-037** | Input Validation + DTOs Estrictos + Triggers | Validators + Database Constraints |
| **T-UC10-038 a T-UC10-040** | OAuth 2.0 + MFA + KYC | SHUGO IAM + HITO |

---

## 5. Análisis de Amenazas OWASP API Security Top 10

### 5.1. Catálogo de Amenazas API para UC10

| ID | Categoría OWASP API | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|---------------------|---------|---------------------|------------------|---------|------|-------|--------|
| **API-UC10-001** | **API1: BOLA** | Acceso a atributo de otro tenant | AtributoController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC10-002** | **API1: BOLA** | Acceso a justificación de otro tenant | JustificacionController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC10-003** | **API1: BOLA** | Acceso a historial de otro tenant | HistorialController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC10-004** | **API2: Broken Auth** | Uso de token expirado | API Gateway | Falta de validación de expiración | Alto | Media | **8.0** | Mitigado |
| **API-UC10-005** | **API2: Broken Auth** | Robo de token JWT | SHUGO IAM | Falta de MFA | Crítico | Baja | **9.0** | Mitigado |
| **API-UC10-006** | **API3: Mass Assignment** | Inyección de `estado: 'Invalidada'` | AtributoController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC10-007** | **API3: Mass Assignment** | Inyección de `activo: false` | AtributoController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC10-008** | **API4: Unrestricted Resource** | Agotamiento de storage con justificaciones largas | GestorJustificaciones | Flood de justificaciones de 1000 caracteres | Alto | Media | **7.5** | Mitigado |
| **API-UC10-009** | **API5: Broken Function Level** | Ejecución de rollback sin rol | RollbackController | Fallo en RBAC | Crítico | Baja | **9.0** | Mitigado |
| **API-UC10-010** | **API6: Unrestricted Sensitive Flow** | Versionado masivo automatizado | AtributoController | Falta de rate limiting | Alto | Media | **7.5** | Mitigado |
| **API-UC10-011** | **API7: SSRF** | Inyección de URL maliciosa en `sincronizacion_externa` | SincronizadorUMA15 | Falta de validación de URL | Alto | Baja | **8.0** | Mitigado |
| **API-UC10-012** | **API8: Security Misconfiguration** | UMA-15/17 sin invalidación rápida | SincronizadorUMA15 | Falta de configuración | Alto | Media | **8.0** | Mitigado |
| **API-UC10-013** | **API9: Improper Inventory** | Uso de API HL7 FHIR deprecada | HL7FHIRConverter | Falta de versionado | Medio | Media | **6.5** | Mitigado |
| **API-UC10-014** | **API10: Unsafe Consumption** | No validar schema de respuesta de UMA-15/17 | SincronizadorUMA15 | Falta de validación | Alto | Media | **8.0** | Mitigado |

### 5.2. Controles Específicos para Amenazas API

| Amenaza API | Control de Mitigación | Implementación |
|-------------|----------------------|----------------|
| **API1: BOLA** | RLS + Tenant Isolation | PostgreSQL policies + `tenant_id` validation |
| **API2: Broken Auth** | OAuth 2.0 + MFA + Token Validation | SHUGO IAM + JWT introspection |
| **API3: Mass Assignment** | DTOs Estrictos + @JsonIgnore | NestJS DTOs + class-validator |
| **API4: Unrestricted Resource** | Rate Limiting + Distributed Locks | API Gateway + Redis locks |
| **API5: Broken Function Level** | RBAC + ABAC + ReBAC | SHUGO TORII + OPA policies |
| **API6: Unrestricted Sensitive Flow** | Rate Limiting + Anomaly Detection | API Gateway + ML-based detection |
| **API7: SSRF** | URL Validation + Allowlist | SincronizadorUMA15 + allowlist |
| **API8: Security Misconfiguration** | Configuration Management + Monitoring | Helm charts + Prometheus alerts |
| **API9: Improper Inventory** | API Versioning + Deprecation Policy | OpenAPI versioning + sunset headers |
| **API10: Unsafe Consumption** | Schema Validation + Response Sanitization | SincronizadorUMA15 + JSON Schema |

---

## 6. Análisis de Privacidad LINDDUN

### 6.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC10-001** | **Linkability** | Vinculación de atributos con equinos específicos | `valores_atributo`, `atributos_versionados` | Separación de contextos, acceso restringido a tabla `valores_atributo`. |
| **P-UC10-002** | **Identifiability** | Identificación del Veterinario que registró la versión | Actor DID en `audit_entries` | Uso de ZKP para justificaciones sensibles, nunca almacenar DID del Veterinario en texto plano en logs. |
| **P-UC10-003** | **Detectability** | Detección de patrones de versionado para inferir operativos masivos | Timestamps de versión, Tenant ID | Minimización de logs, randomización de tiempos de notificación. |
| **P-UC10-004** | **Disclosure** | Revelación del valor completo del checksum en el perfil público | Checksum en `atributos_public_profile` | Publication Firewall con masking (mostrar solo primeros 8 caracteres). |
| **P-UC10-005** | **Unawareness** | Versionado de atributo sin notificación explícita al propietario | Atributo, PII del propietario | Validación de nombre vía HITO antes de permitir la versión. |
| **P-UC10-006** | **Non-compliance** | Eliminación o modificación del audit trail (violación de append-only) | `audit_entries` | Triggers append-only en BD, WORM storage en KIZUSHI. |
| **P-UC10-007** | **Linkability** | Vinculación de versiones con Veterinarios específicos | `versiones` | Cifrado AES-256-GCM, access control estricto. |
| **P-UC10-008** | **Disclosure** | Revelación de contenido de versiones en respuesta de error | `versiones.justificacion` | Sanitización de respuestas de error, nunca incluir contenido completo. |
| **P-UC10-009** | **Identifiability** | Identificación del Coordinador que ejecutó actualización masiva | `audit_entries.actor_did` | Uso de DID pseudónimo, nunca almacenar DID real en logs. |
| **P-UC10-010** | **Disclosure** | Revelación de datos de checkpoints en logs | `checkpoints_sincronizacion` | Sanitización de logs, PII masking. |
| **P-UC10-011** | **Unawareness** | Versionado de atributos sin consentimiento explícito | Atributos, Consentimiento | Consent tracking versionado, validación antes de versionado. |
| **P-UC10-012** | **Non-compliance** | Retención de justificaciones más allá del período permitido | `justificaciones` | Retention policies automáticas, purga programada. |
| **P-UC10-013** | **Linkability** | Vinculación de alertas ML con datos clínicos específicos | `alertas_anomalias`, `alertas_tendencias` | Anonimización de datos para entrenamiento ML. |
| **P-UC10-014** | **Disclosure** | Fuga de modelos ML entrenados con datos clínicos | ML Detection Services | Model encryption, access control estricto. |

### 6.2. Controles de Privacidad para Justificaciones y Atributos Clínicos (GDPR Art. 5, 7, 16, 20)

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | FirmaDigital con versioning | `firmas_digitales` |
| **Cifrado AES-256-GCM** | GestorJustificaciones con triggers automáticos | `justificaciones.texto_cifrado` |
| **Access Control Estricto** | RLS + roles específicos (uma_app_role, uma_dpo_role, uma_audit_role) | `justificaciones`, `versiones`, `alertas_anomalias`, `alertas_tendencias`, `audit_entries` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `audit_entries` con tipo "Atributo" |
| **Data Minimization** | Solo datos necesarios para gestión | Todos los campos opcionales |
| **Purpose Limitation** | Solo para cuidado del equino | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `justificaciones` |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para justificaciones | GestorJustificaciones con key rotation |
| **Right to Portability** | JSON/PDF/HL7 FHIR export de atributos | Atributo con export |
| **Breach Notification** | Notificación a DPO en 72h | Security incident response plan |

---

## 7. Matriz de Riesgos DREAD

### 7.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Detección) | **Score** | **Prioridad** |
|------------|----------|----------------------|---------------------|------------------------|--------------------|-----------|---------------|
| **T-UC10-006 (Audit Trail Tampering)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por BD) |
| **T-UC10-032 (Range Validation Bypass)** | 10 | 4 | 5 | 1 | 4 | **7.6** | 🟠 Alta |
| **T-UC10-001 (UMA-15 Spoofing)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |
| **T-UC10-022 (Checksum Leak)** | 8 | 6 | 5 | 10 | 6 | **7.0** | 🟠 Alta |
| **T-UC10-023 (Justification Theft)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC10-037 (Mass Assignment)** | 8 | 8 | 7 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC10-036 (Cross-Tenant Alert Cancel)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC10-035 (Invalid State Transition)** | 9 | 6 | 6 | 10 | 6 | **7.4** | 🟠 Alta |
| **T-UC10-033 (Malicious Version Execution)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por sandbox) |
| **T-UC10-034 (Rollback Bypass)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC10-018 (ML Model Poisoning)** | 9 | 4 | 5 | 10 | 5 | **6.6** | 🟠 Alta |
| **T-UC10-005 (Digital Signature Spoofing)** | 10 | 2 | 4 | 10 | 3 | **5.8** | 🟠 Alta |

### 7.2. Mapa de Calor de Riesgos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Critico["Crítico (8.0 - 10.0)"]
        T37["T-UC10-037: Mass Assignment (8.2)"]
        T6["T-UC10-006: Audit Trail Tampering (9.5 Impact)"]
        T8["T-UC10-008: Versiones Tampering (9.5 Impact)"]
        T9["T-UC10-009: Snapshots Tampering (9.0 Impact)"]
        T10["T-UC10-010: Deltas Tampering (9.0 Impact)"]
        T11["T-UC10-011: Justification Tampering (9.0 Impact)"]
    end

    subgraph Alto["Alto (7.0 - 7.9)"]
        T32["T-UC10-032: Range Validation Bypass (7.6)"]
        T35["T-UC10-035: Invalid State Transition (7.4)"]
        T1["T-UC10-001: UMA-15 Spoofing (7.0)"]
        T22["T-UC10-022: Checksum Leak (7.0)"]
        T23["T-UC10-023: Justification Theft (7.0)"]
        T34["T-UC10-034: Rollback Bypass (7.0)"]
        T36["T-UC10-036: Cross-Tenant Alert Cancel (6.8)"]
        T18["T-UC10-018: ML Model Poisoning (6.6)"]
        T5["T-UC10-005: Digital Signature Spoofing (5.8)"]
    end

    subgraph Medio["Medio (5.0 - 6.9)"]
        T28["T-UC10-028: Storage Exhaustion (7.5)"]
        T17["T-UC10-017: Alertas Tampering (7.0)"]
        T33["T-UC10-033: Malicious Version Execution (5.6)"]
        T7["T-UC10-007: Version Tampering (5.8)"]
    end

    subgraph Bajo["Bajo (1.0 - 4.9)"]
        T30["T-UC10-030: Job Scheduler Saturation (6.0)"]
        T19["T-UC10-019: Repudiation (7.0)"]
    end

    classDef critical fill:#c0392b,stroke:#922b21,color:#fff
    classDef high fill:#e67e22,stroke:#d35400,color:#fff
    classDef medium fill:#f39c12,stroke:#d35400,color:#000
    classDef low fill:#27ae60,stroke:#1e8449,color:#fff

    class T37,T6,T8,T9,T10,T11 critical
    class T32,T35,T1,T22,T23,T34,T36,T18,T5 high
    class T28,T17,T33,T7 medium
    class T30,T19 low
```

---

## 8. Controles de Seguridad y Mitigaciones

### 8.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **API Gateway** | Strict Input Validation (Mass Assignment) | T-UC10-037 | DTOs inmutables, `@JsonIgnore` en campos sensibles |
| **API Gateway** | Rate Limiting por Tenant y Endpoint | T-UC10-028, T-UC10-029 | Token bucket algorithm, Redis |
| **Aplicación (UMA)** | Optimistic Locking (`version` field) | T-UC10-007, Race Conditions | Check `version` en UPDATE, rollback si mismatch |
| **Aplicación (UMA)** | State Machine Validation | T-UC10-035 | `EstadoVersion.esTransicionValida()` antes de actualizar |
| **Aplicación (UMA)** | Unit of Work Pattern | T-UC10-006, T-UC10-008 | Transacción ACID, rollback atómico |
| **Aplicación (Validation)** | Hash Verification de Respuestas | T-UC10-001, T-UC10-002, T-UC10-003, T-UC10-004 | SHA-512 hash en cada respuesta |
| **Aplicación (Validation)** | AES-256-GCM Encryption | T-UC10-011, T-UC10-023 | GestorJustificaciones con triggers automáticos |
| **Aplicación (Validation)** | UMA-15/17/SENASA Integrity Verification | T-UC10-001, T-UC10-002, T-UC10-003 | Sincronizadores con validación de respuestas |
| **Base de Datos** | Append-Only Triggers | T-UC10-006, T-UC10-008, T-UC10-017 | Triggers `prevent_update/delete` en `audit_entries`, `versiones`, `alertas_anomalias`, `alertas_tendencias` |
| **Base de Datos** | Row Level Security (RLS) | T-UC10-036, BOLA | `tenant_id = current_setting('app.current_tenant_id')` |
| **Base de Datos** | State Transition Triggers | T-UC10-035 | Triggers que validan transiciones permitidas |
| **Base de Datos** | Encryption Triggers | T-UC10-011, T-UC10-023 | Triggers `cifrar_justificacion` |
| **Base de Datos** | Column-Level Encryption | T-UC10-011, T-UC10-023 | AES-256-GCM para justificaciones, snapshots, deltas |
| **Integraciones** | Mutual TLS (mTLS) | T-UC10-001, T-UC10-002, T-UC10-003, T-UC10-004 | Certificados X.509 rotados para UMA-15/17/SENASA/HL7 |
| **Integraciones** | Payload Signing & Nonce | T-UC10-001, T-UC10-002, T-UC10-003, T-UC10-004, Replay Attacks | Firma HMAC de requests, timestamps de validez |
| **Integraciones** | Circuit Breakers | T-UC10-030, T-UC10-031, DoS | Resilience4j, fallback a validación local + flag |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC10-019, T-UC10-020, T-UC10-034 | KIZUSHI WORM, LTV Archives |
| **Criptografía** | Zero-Knowledge Proofs (ZKP) | P-UC10-001, P-UC10-002 | zk-SNARKs para justificaciones |
| **Criptografía** | Distributed Locks | T-UC10-028, T-UC10-029 | Redis lock para versiones y reconciliación |
| **Privacidad** | Publication Firewall | P-UC10-004, P-UC10-008 | Vistas SQL con masking, nunca exponer checksum completo |
| **Privacidad** | Metadata Sanitization | P-UC10-010, P-UC10-024 | Nunca incluir contenido completo de justificaciones en respuestas de error |
| **ML Security** | Model Validation + Adversarial Testing | T-UC10-018 | Validación de modelos ML, testing adversarial |
| **Scheduler** | Job Authentication | T-UC10-016 | JWT + mTLS para Job Scheduler |
| **UMA-15/17** | UMA-15/17 Invalidation | T-UC10-001, T-UC10-002 | Invalidación rápida (< 100ms) al cambiar atributo |
| **S3** | S3 Object Lock | T-UC10-009, T-UC10-010, T-UC10-011 | WORM storage para justificaciones, snapshots, deltas y LTV Archives |
| **S3** | Bucket Policies | T-UC10-023 | Restricción de acceso por rol |

### 8.2. Ejemplo de Implementación: Prevención de Unsafe Version Execution

**Nivel Base de Datos (PostgreSQL Constraint + Trigger):**

```sql
-- Trigger para prevenir ejecución de versión sin validación
CREATE OR REPLACE FUNCTION uma.check_version_before_execution()
RETURNS TRIGGER AS $$
DECLARE
    v_atributo RECORD;
BEGIN
    -- Solo aplicar si la versión está siendo activada
    IF NEW.estado = 'Vigente' AND OLD.estado = 'Borrador' THEN
        -- Verificar que existe atributo asociado
        SELECT * INTO v_atributo
        FROM uma.atributos_versionados
        WHERE id = NEW.atributo_id
        AND estado IN ('Activo', 'PendienteValidacion');
        
        IF v_atributo IS NULL THEN
            RAISE EXCEPTION 'No se puede activar versión sin atributo activo';
        END IF;
        
        -- Verificar que el atributo no ha sido modificado desde la última validación
        IF NEW.version <> v_atributo.version THEN
            RAISE EXCEPTION 'Atributo modificado desde la última validación';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER versiones_check_before_execution
    BEFORE UPDATE OF estado ON uma.versiones
    FOR EACH ROW
    EXECUTE FUNCTION uma.check_version_before_execution();
```

**Nivel Aplicación (GestorVersiones):**

```typescript
// application/services/gestor-versiones.service.ts
export class GestorVersiones {
  async crearVersion(
    atributoId: UUID,
    command: CrearVersionCommand,
    actor: ActorContext
  ): Promise<Result<Version, Error>> {
    // 1. Validar que el atributo existe
    const atributo = await this.atributoRepo.findById(atributoId);
    if (atributo.isFailure) {
      return Result.fail(new AtributoNoEncontradoError(atributoId));
    }
    
    // 2. Validar permisos del actor
    const authzResult = await this.authzVal.checkPermission(
      actor.claims,
      'uma:atributo:create'
    );
    if (authzResult.isFailure) {
      return Result.fail(authzResult.error);
    }
    
    // 3. Validar estado del atributo
    if (atributo.value.estado !== 'Activo') {
      return Result.fail(new EstadoAtributoInvalidoError(atributo.value.estado));
    }
    
    // 4. Validar integridad de la versión
    const integrityResult = await this.validateVersionIntegrity(command);
    if (integrityResult.isFailure) {
      return Result.fail(integrityResult.error);
    }
    
    // 5. Crear versión en sandbox
    const resultado = await this.crearVersionEnSandbox(atributo.value, command);
    
    // 6. Validar versión creada
    if (resultado.isFailure) {
      return Result.fail(resultado.error);
    }
    
    // 7. Loggear en audit trail
    await this.auditLogger.log({
      type: 'VersionCreada',
      atributoId,
      versionId: resultado.value.id,
      actorDID: actor.did,
      timestamp: new Date(),
    });
    
    return Result.ok(resultado.value);
  }
  
  private async validateVersionIntegrity(command: CrearVersionCommand): Promise<Result<void, Error>> {
    // Validar checksum
    const checksumValid = await this.checksumCalculator.validate(command.valor);
    if (!checksumValid) {
      return Result.fail(new ChecksumInvalidoError());
    }
    
    // Validar cifrado de justificación si es crítico
    if (command.justificacion && !command.justificacion.esCifrada()) {
      return Result.fail(new JustificacionNoCifradaError());
    }
    
    return Result.ok(undefined);
  }
}
```

---

## 9. Seguridad del Identity Lifecycle

### 9.1. Seguridad por Fase del Identity Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Registro de Versión** | Versión inválida, formato incorrecto | Validación de formato, rango, unidad, coherencia temporal |
| **Validación Multi-Nivel** | Error de validación, datos malformados | Validación de estructura, tipos, rangos |
| **Cifrado de Justificación** | Error de cifrado, clave comprometida | AES-256-GCM, KMS, key rotation |
| **Almacenamiento** | Acceso no autorizado, pérdida de datos | S3 WORM, RLS, access control |
| **Sincronización con UMA-15/17** | Spoofing de UMA-15/17, manipulación de respuesta | mTLS, payload signing, hash verification |
| **Reconciliación** | Inconsistencias no detectadas, manipulación | ReconciliationService con validación |
| **Aplicación de Versión** | Ejecución maliciosa, escape de sandbox | Sandbox isolation, validación |
| **Distribución** | Manipulación de versiones, cache stale | UMA-15/17 integrity verification, invalidación rápida |
| **Cálculo de Validación** | Error de cálculo, falsificación | ValidadorAtributos, validación multi-nivel |
| **Detección de Anomalías** | Falsificación de resultados | Hash verification, mTLS |
| **Detección de Tendencias** | Falsificación de resultados | Hash verification, mTLS |
| **Asociación con Equino** | Asociación no autorizada | ReBAC, validación de relación |
| **Aplicación de Visibilidad** | Cambio no autorizado | Optimistic locking, validación de permisos |
| **Persistencia** | Error de BD, violación de constraints | Transacción ACID, rollback automático |
| **Notificación** | Spoofing de APIs regulatorias | mTLS, payload signing |
| **Exportación** | Fuga de datos en exportación | Access control, encryption in transit |
| **Restauración** | Restauración no autorizada | Firma digital obligatoria, justificación |

### 9.2. Matriz de Controles por Fase

| Control | Registro | Validación | Cifrado | Almacenamiento | Sincronización | Reconciliación | Aplicación | Distribución | Validación | Detección Anomalías | Detección Tendencias | Asociación | Visibilidad | Persistencia | Notificación | Exportación | Restauración |
|---------|:--------:|:----------:|:-------:|:--------------:|:--------------:|:--------------:|:----------:|:------------:|:----------:|:-------------------:|:--------------------:|:----------:|:-----------:|:------------:|:------------:|:-----------:|:-----------:|
| **Autenticación (OAuth 2.0 + MFA)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Autorización (RBAC + ABAC)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Hash Verification** | ✅ | — | — | — | ✅ | — | ✅ | — | ✅ | ✅ | ✅ | — | — | — | ✅ | — | ✅ |
| **mTLS** | — | — | — | — | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | — | — | — | ✅ | — | — |
| **Payload Signing** | — | — | — | — | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | — | — | — | ✅ | — | — |
| **Sandbox Isolation** | — | — | — | — | — | — | ✅ | — | — | — | — | — | — | — | — | — | — |
| **Optimistic Locking** | — | — | ✅ | — | — | — | — | — | — | — | — | — | ✅ | — | — | — | — |
| **State Transition Validation** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — | — | — | — | — | ✅ |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **RLS** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Event Sourcing** | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | — | ✅ |

### 9.3. Seguridad del Validador de Atributos

```typescript
// infrastructure/adapters/validador-atributos.adapter.ts
import { CircuitBreaker } from 'cockatiel';

export class ValidadorAtributosAdapter implements IValidadorAtributos {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly validators: Map<TipoValidacionEnum, IValidador>,
    private readonly redisClient: RedisClient,
    private readonly auditLogger: AuditLogger
  ) {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5,  // 50% fallos
        samplingDuration: 10000
      });
  }

  public async validar(
    atributo: AtributoVersionado,
    valor: ValorAtributo,
    unidad: UnidadMedida,
    periodo: PeriodoVigencia
  ): Promise<Result<ValidacionResultado, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:ValidadorAtributos`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return Result.fail(new ValidadorAtributosUnavailableError());
    }
    
    try {
      // 2. Intentar validación con el validador específico
      const validator = this.validators.get(atributo.tipoAtributo);
      if (!validator) {
        return Result.fail(new TipoAtributoNoSoportadoError(atributo.tipoAtributo));
      }
      
      const response = await this.circuitBreaker.execute(() =>
        validator.validar(atributo, valor, unidad, periodo, {
          timeout: 5000,
          maxSize: 1000,
        })
      );
      
      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero validación falló
        await this.redisClient.set(`circuit_breaker:ValidadorAtributos`, 'CLOSED', 'EX', 60);
        return Result.fail(new ValidadorAtributosError(response.status));
      }
      
      // 3. Validar integridad de la respuesta
      const hashValid = this.validateResponseHash(response);
      if (!hashValid) {
        await this.auditLogger.log({
          type: 'ValidadorAtributosResponseHashMismatch',
          atributoId: atributo.id,
          timestamp: new Date()
        });
        return Result.fail(new ValidadorAtributosResponseIntegrityError());
      }
      
      // 4. Validar schema de la respuesta
      const schemaValid = this.validateResponseSchema(response.data);
      if (!schemaValid) {
        await this.auditLogger.log({
          type: 'ValidadorAtributosResponseSchemaInvalid',
          atributoId: atributo.id,
          timestamp: new Date()
        });
        return Result.fail(new ValidadorAtributosResponseSchemaError());
      }
      
      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:ValidadorAtributos`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 5. Fallback graceful
      return Result.fail(error);
    }
  }
  
  private validateResponseHash(response: Response): boolean {
    const expectedHash = response.headers.get('X-Response-Hash');
    const actualHash = crypto.createHash('sha512').update(response.body).digest('hex');
    return expectedHash === actualHash;
  }
  
  private validateResponseSchema(data: any): boolean {
    const schema = {
      type: 'object',
      required: ['resultado', 'tipo_validacion', 'fuente_validacion'],
      properties: {
        resultado: { type: 'string' },
        tipo_validacion: { type: 'string' },
        fuente_validacion: { type: 'string' },
      }
    };
    
    return validate(schema, data);
  }
}
```

---

## 10. Seguridad del Async Processing Lifecycle

### 10.1. Seguridad por Fase del Async Processing Lifecycle

| Fase | Amenazas Principales | Controles Específicos |
|------|---------------------|----------------------|
| **Programación de Job** | Job duplicado, programación incorrecta | Distributed locks, idempotency keys |
| **Ejecución de Job** | Ejecución duplicada, timeout | Checkpointing, timeouts estrictos |
| **Reintento** | Reintentos infinitos, backoff incorrecto | Max reintentos, exponential backoff |
| **Completación** | Estado incorrecto, pérdida de progreso | State machine validation, audit trail |
| **Fallo** | Pérdida de estado, notificación incorrecta | Checkpoint restoration, notification |

### 10.2. Matriz de Controles por Fase

| Control | Programación | Ejecución | Reintento | Completación | Fallo |
|---------|:------------:|:---------:|:---------:|:------------:|:-----:|
| **Distributed Locks** | ✅ | ✅ | — | — | — |
| **Idempotency Keys** | ✅ | — | — | — | — |
| **Checkpointing** | — | ✅ | ✅ | — | ✅ |
| **Timeouts** | — | ✅ | ✅ | — | — |
| **Max Reintentos** | — | — | ✅ | — | — |
| **Exponential Backoff** | — | — | ✅ | — | — |
| **State Machine Validation** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Append-Only Audit** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Notification** | — | — | — | ✅ | ✅ |

### 10.3. Seguridad del Job Scheduler

```typescript
// infrastructure/schedulers/job-scheduler.service.ts
export class JobSchedulerService {
  constructor(
    private readonly distributedLock: DistributedLock,
    private readonly jobRepo: JobRepository,
    private readonly auditLogger: AuditLogger
  ) {}
  
  public async scheduleRetryJob(
    jobType: string,
    data: JSONB,
    delay: number
  ): Promise<Result<JobSincronizacion, Error>> {
    // 1. Adquirir distributed lock para evitar ejecución duplicada
    const lockAcquired = await this.distributedLock.acquire(
      `job-scheduler-${jobType}-${JSON.stringify(data)}`,
      { ttl: 30000 } // 30 segundos
    );
    
    if (!lockAcquired) {
      await this.auditLogger.log({
        type: 'JobSchedulerLockContention',
        jobType,
        data,
        timestamp: new Date()
      });
      return Result.fail(new JobSchedulerLockError());
    }
    
    try {
      // 2. Validar idempotency key
      const idempotencyKey = this.generateIdempotencyKey(jobType, data);
      const existingJob = await this.jobRepo.findByIdempotencyKey(idempotencyKey);
      
      if (existingJob.isSuccess) {
        return Result.ok(existingJob.value);
      }
      
      // 3. Crear job
      const jobResult = JobSincronizacion.crear(jobType);
      if (jobResult.isFailure) {
        return Result.fail(jobResult.error);
      }
      
      const job = jobResult.value;
      job.idempotencyKey = idempotencyKey;
      job.data = data;
      job.delay = delay;
      job.proximoReintento = new Date(Date.now() + delay);
      
      // 4. Guardar job
      await this.jobRepo.save(job);
      
      // 5. Loggear en audit trail
      await this.auditLogger.log({
        type: 'JobScheduled',
        jobId: job.id,
        jobType,
        delay,
        timestamp: new Date()
      });
      
      return Result.ok(job);
      
    } finally {
      // 6. Liberar lock
      await this.distributedLock.release(`job-scheduler-${jobType}-${JSON.stringify(data)}`);
    }
  }
  
  public async executeJob(jobId: UUID): Promise<Result<void, Error>> {
    // 1. Adquirir distributed lock para evitar ejecución duplicada
    const lockAcquired = await this.distributedLock.acquire(
      `job-execution-${jobId}`,
      { ttl: 3600000 } // 1 hora
    );
    
    if (!lockAcquired) {
      await this.auditLogger.log({
        type: 'JobExecutionLockContention',
        jobId,
        timestamp: new Date()
      });
      return Result.fail(new JobExecutionLockError());
    }
    
    try {
      // 2. Cargar job
      const jobResult = await this.jobRepo.findById(jobId);
      if (jobResult.isFailure) {
        return Result.fail(jobResult.error);
      }
      
      const job = jobResult.value;
      
      // 3. Validar estado del job
      if (job.estado !== EstadoJob.Pendiente) {
        return Result.fail(new JobEstadoInvalidoError(job.estado));
      }
      
      // 4. Ejecutar job
      job.iniciar();
      await this.jobRepo.save(job);
      
      try {
        // 5. Ejecutar lógica del job
        await this.executeJobLogic(job);
        
        // 6. Marcar como completado
        job.completar();
        await this.jobRepo.save(job);
        
        // 7. Loggear en audit trail
        await this.auditLogger.log({
          type: 'JobCompleted',
          jobId,
          timestamp: new Date()
        });
        
        return Result.ok(undefined);
        
      } catch (error) {
        // 8. Marcar como fallido
        job.fallar();
        
        if (job.reintentos < job.maxReintentos) {
          // 9. Programar reintento con exponential backoff
          const delay = Math.pow(2, job.reintentos) * 60000; // 1min, 2min, 4min, 8min, 16min
          job.reintentar();
          job.proximoReintento = new Date(Date.now() + delay);
        }
        
        await this.jobRepo.save(job);
        
        // 10. Loggear en audit trail
        await this.auditLogger.log({
          type: 'JobFailed',
          jobId,
          error: error.message,
          reintentos: job.reintentos,
          timestamp: new Date()
        });
        
        return Result.fail(error);
      }
      
    } finally {
      // 11. Liberar lock
      await this.distributedLock.release(`job-execution-${jobId}`);
    }
  }
  
  private generateIdempotencyKey(jobType: string, data: JSONB): string {
    return crypto
      .createHash('sha256')
      .update(`${jobType}-${JSON.stringify(data)}`)
      .digest('hex');
  }
  
  private async executeJobLogic(job: JobSincronizacion): Promise<void> {
    // Lógica específica por tipo de job
    switch (job.tipo) {
      case 'reintentar-notificacion-senasa':
        await this.retrySENASANotification(job.data);
        break;
      case 'reintentar-sincronizacion-uma15':
        await this.retryUMA15Synchronization(job.data);
        break;
      case 'reintentar-sincronizacion-uma17':
        await this.retryUMA17Synchronization(job.data);
        break;
      case 'reintentar-reconciliacion':
        await this.retryReconciliation(job.data);
        break;
      default:
        throw new JobTypeNoSoportadoError(job.tipo);
    }
  }
}
```

---

## 11. Seguridad en Integraciones Regulatorias

### 11.1. Matriz de Seguridad de Integraciones

| Integración | Protocolo | Autenticación | Cifrado | Controles Adicionales |
|-------------|-----------|---------------|---------|----------------------|
| **UMA-15** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **UMA-17** | HTTPS REST | API Key + mTLS | TLS 1.3 | Payload signing, Hash verification, Circuit breaker, Fallback graceful |
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **HL7 FHIR** | HTTPS REST + FHIR | API Key + OAuth 2.0 + mTLS | TLS 1.3 | FHIR validation, Schema verification, Circuit breaker |
| **UMA-01** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-02** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-04** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-06** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-08** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-09** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **KIZUSHI** | gRPC + REST | mTLS + JWT | TLS 1.3 | PQC signatures, LTV Archive, WORM storage |
| **Job Scheduler** | REST interno | JWT + mTLS | TLS 1.3 | Distributed locks, Authentication, Audit trail |
| **Reconciliation** | REST interno | JWT + mTLS | TLS 1.3 | Periodic execution, Validation, Audit trail |
| **ML Detection** | gRPC interno | mTLS | TLS 1.3 | Model validation, Adversarial testing |

### 11.2. Manejo de Fallos de Integración (Resiliencia como Seguridad)

```typescript
// infrastructure/adapters/uma15-regulatory.validator.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class UMA15RegulatoryValidator implements IRegulatoryValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly uma15Client: UMA15HttpClient,
    private readonly redisClient: RedisClient,
    private readonly auditLogger: AuditLogger
  ) {
    this.circuitBreaker = new CircuitBreaker()
      .handleAll()
      .circuitBreaker({
        duration: 30000, // 30 segundos abierto
        threshold: 0.5,  // 50% fallos
        samplingDuration: 10000
      });
  }

  public async sincronizarAtributo(
    atributo: AtributoVersionado
  ): Promise<Result<SincronizacionResponse, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:UMA15`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackGraceful(atributo, 'Circuit breaker abierto');
    }
    
    try {
      // 2. Intentar sincronización con UMA-15
      const response = await this.circuitBreaker.execute(() => 
        this.uma15Client.sincronizarAtributo(atributo, {
          timeout: 500,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(atributo),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );

      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero sincronización falló
        await this.redisClient.set(`circuit_breaker:UMA15`, 'CLOSED', 'EX', 60);
        return Result.fail(new UMA15ValidationError(response.status));
      }

      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:UMA15`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 3. Fallback graceful: Marcar como pendiente de verificación
      return this.fallbackGraceful(atributo, error.message);
    }
  }
  
  private async fallbackGraceful(
    atributo: AtributoVersionado,
    reason: string
  ): Promise<Result<SincronizacionResponse, Error>> {
    // Loggear el fallo para auditoría
    await this.auditLogger.log({
      type: 'UMA15Fallback',
      atributoId: atributo.id,
      reason,
      timestamp: new Date()
    });
    
    // Retornar respuesta con flag pending_verification
    return Result.ok({
      valido: true, // Formato válido localmente
      verificado: false, // No verificado oficialmente
      pendiente: true,
      motivo: reason,
      fallbackActivado: true,
      proximaVerificacion: new Date(Date.now() + 24 * 60 * 60 * 1000) // 24h
    });
  }
}
```

---

## 12. Estrategia de Pruebas de Penetración (Pentesting)

### 12.1. Enfoque de Testing

| Fase | Descripción | Herramientas | Frecuencia |
|------|-------------|--------------|------------|
| **SAST** | Análisis estático de código | SonarQube, Semgrep | Cada PR |
| **DAST API** | Análisis dinámico de API | OWASP ZAP, Burp Suite | Cada deploy a staging |
| **SCA** | Análisis de dependencias | Snyk, Dependabot | Cada PR + semanal |
| **Pentesting Manual** | Pruebas de penetración manuales | Custom scripts, Burp Pro | Anual + post-cambios críticos |
| **Chaos Engineering** | Pruebas de resiliencia regulatoria | Gremlin, Chaos Monkey | Trimestral |
| **ML Adversarial Testing** | Pruebas de robustez de modelos ML | Adversarial Robustness Toolbox | Trimestral |

### 12.2. Casos de Prueba Específicos para UC10 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC10 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar consultar atributo de equino de otro tenant. | 403 Forbidden (RLS). |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para crear versión. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `estado: 'Invalidada'` en el body de versión. | Campo ignorado (DTO estricto). |
| **API4** | Unrestricted Resource Consumption | Flood de requests de versión al mismo `atributo_id`. | 429 Too Many Requests (Rate Limit). |
| **API5** | Broken Function Level Authorization | Intentar ejecutar rollback con rol `uma:atributo:read`. | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar versiones para evadir validaciones. | Bloqueado por validación de atributo + rate limiting. |
| **API7** | Server Side Request Forgery (SSRF) | Inyectar URL maliciosa en `sincronizacion_externa`. | Validación de allowlist de dominios. |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check con detalles de BD. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada para gestionar atributos. | 410 Gone. |
| **API10** | Unsafe Consumption of APIs | UMA-15 comprometida devuelve payload malicioso. | Validación de schema + firma de payload. |

### 12.3. Casos de Prueba Específicos de Seguridad de Identidad

| ID | Categoría | Caso de Prueba UC10 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **ID1** | Integridad de Versión | Intentar modificar versión después de creación. | 409 Conflict (Optimistic Locking). |
| **ID2** | Validación de Rangos | Rangos no responden por 5 intentos consecutivos. | Circuit breaker abre, fallback a validación local. |
| **ID3** | Compatibilidad de Unidades | Intentar ejecutar versión con unidades inválidas. | 400 Bad Request (Sandbox rejection). |
| **ID4** | Unicidad de Versión | Intentar crear dos versiones para el mismo atributo simultáneamente. | 409 Conflict (Unicidad validada). |
| **ID5** | Secuencia de Jobs | Flood de requests para agotar cola de jobs. | Rate limiting + distributed lock. |
| **ID6** | Validación Manual | Validador humano intenta aprobar versión inválida. | 403 Forbidden (Validación de versión). |

### 12.4. Casos de Prueba Específicos de Seguridad de UMA-15/17/SENASA

| ID | Categoría | Caso de Prueba UC10 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **SB1** | UMA-15 Integrity | Intentar modificar respuesta de UMA-15. | 403 Forbidden (Hash verification). |
| **SB2** | UMA-15 Invalidation | Cambiar atributo y verificar invalidación. | Invalidación completa en < 100ms. |
| **SB3** | UMA-15 Fallback | Simular caída de UMA-15 y verificar fallback. | Fallback a validación local activado. |
| **S3-1** | S3 WORM Integrity | Intentar modificar justificación en S3 WORM. | 403 Forbidden (Object Lock). |
| **S3-2** | S3 Retention | Intentar eliminar justificación antes de 20 años. | 403 Forbidden (Retention policy). |
| **S3-3** | S3 Fallback | Simular caída de S3 y verificar fallback. | Fallback a queue local activado. |

### 12.5. Casos de Prueba Específicos de Seguridad de ML Detection

| ID | Categoría | Caso de Prueba UC10 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **ML1** | Model Integrity | Intentar modificar modelo ML. | 403 Forbidden (Model signing). |
| **ML2** | Adversarial Attack | Enviar datos adversariales al detector. | Detección de anomalía + alerta. |
| **ML3** | Data Poisoning | Intentar envenenar datos de entrenamiento. | Validación de datos + audit trail. |
| **ML4** | Model Extraction | Intentar extraer modelo ML. | Rate limiting + access control. |
| **ML5** | False Positive/Negative | Evaluar precisión del modelo. | Thresholds configurables + validación veterinaria. |

### 12.6. Casos de Prueba Específicos de Seguridad de Rollback

| ID | Categoría | Caso de Prueba UC10 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **RB1** | Autorización de Rollback | Intentar ejecutar rollback sin permiso `uma:atributo:rollback`. | 403 Forbidden. |
| **RB2** | Justificación Obligatoria | Ejecutar rollback sin justificación. | 400 Bad Request (Justificación requerida). |
| **RB3** | Estado de Versión | Intentar rollback de versión ya completada. | 400 Bad Request (Estado inválido). |
| **RB4** | Rollback Duplicado | Ejecutar rollback dos veces en paralelo. | 409 Conflict (Distributed lock). |
| **RB5** | Rollback Parcial | Intentar rollback de solo algunas versiones. | 400 Bad Request (Rollback debe ser completo). |
| **RB6** | Rollback sin Snapshot | Ejecutar rollback sin crear snapshot. | 500 Internal Error (Snapshot requerido). |

---

## 13. Gestión de Incidentes y Respuesta

### 13.1. Playbook de Incidentes para UC10

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Fuga de justificaciones** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `justificaciones`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Fuga de historial de versiones** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `versiones`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Ejecución de versión maliciosa** | 🔴 Crítica | < 1 hora | 1. Detener ejecución de versión. 2. Auditoría de versiones. 3. Notificar a Legal. 4. Investigar vector de ataque. | CISO + Legal |
| **Manipulación de audit trail** | 🔴 Crítica | < 1 hora | 1. Aislar instancia de BD. 2. Restaurar desde backup inmutable. 3. Investigar vector de ataque. 4. Notificar a autoridades regulatorias si aplica. | DBA Lead + CISO |
| **Manipulación de versión** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `versiones`. 2. Auditoría de versiones. 3. Restaurar desde backup. 4. Investigar vector de ataque. | SRE Lead + Security |
| **Compromiso de credenciales de UMA-15/17/SENASA** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de UMA-15/17/SENASA. 2. Revocar accesos. 3. Auditar sincronizaciones recientes. 4. Notificar a UMA-15/17/SENASA provider. | Integration Lead + Security |
| **Compromiso de credenciales de S3** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de S3. 2. Revocar accesos. 3. Auditar justificaciones/snapshots/deltas recientes. 4. Notificar a AWS. | Integration Lead + Security |
| **Compromiso de modelos ML** | 🟠 Alta | < 4 horas | 1. Aislar modelos ML comprometidos. 2. Revertir a versión anterior. 3. Auditar detecciones recientes. 4. Investigar vector de ataque. | Data Scientist + Security |
| **Circuit breaker de UMA-15/17/SENASA permanentemente abierto** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Reset manual del circuit breaker. 3. Ejecutar job de reconciliación. 4. Notificar a Integration Lead. | Integration Lead + SRE |
| **Job scheduler no ejecuta reintentos** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Ejecutar job manualmente. 3. Verificar distributed locks. 4. Notificar a SRE. | SRE Lead |
| **Agotamiento de storage por justificaciones largas** | 🟠 Alta | < 30 min | 1. Investigar causa raíz. 2. Reset de storage. 3. Notificar a DBA Lead. 4. Auditoría de justificaciones subidas. | DBA Lead + SRE |
| **Ataque DDoS a endpoint de versión** | 🟠 Alta | < 15 min | 1. Activar WAF rules. 2. Escalar rate limiting. 3. Habilitar CAPTCHA si aplica. | SRE Lead |
| **Manipulación de rangos válidos** | 🟠 Alta | < 1 hora | 1. Revertir cambios no autorizados. 2. Auditoría de rangos. 3. Notificar a propietarios. 4. Investigar vector de ataque. | CISO + Data Architect |
| **Fuga de metadata de atributos** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `valores_atributo`. 2. Notificar a DPO. 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Manipulación de consentimiento** | 🔴 Crítica | < 1 hora | 1. Revocar accesos a tabla `firmas_digitales`. 2. Notificar a DPO. 3. Auditoría de consentimientos. 4. Investigar vector de ataque. | DPO + Security |
| **Falsa alerta de anomalía/tendencia** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Ajustar umbrales/patrones ML. 3. Notificar a Veterinario. 4. Auditoría de alertas. | Data Scientist + Veterinario |

### 13.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Intentos de bypass de validación de atributo** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Fallos de validación regulatoria (UMA-15/17/SENASA/HL7)** | > 20% en 5 min | Slack #security-alerts | Activar Circuit Breaker |
| **Modificaciones a tablas append-only** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de transacción + alerta DBA |
| **Optimistic Locking failures** | > 10 / min por atributo | Slack #security-alerts | Rate limiting agresivo |
| **Accesos no autorizados a `justificaciones`** | > 50 / min | PagerDuty (P2) | Bloqueo de IP + rotación de tokens |
| **Intentos de ejecución de versión sin validación** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Job Scheduler ejecuciones fuera de horario** | > 0 (cualquier detección) | PagerDuty (P1) | Detener job + auditoría |
| **Circuit breakers abiertos persistentes** | > 1 hora | Slack #ops-alerts | Notificar a Integration Lead |
| **Fugas de justificaciones en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Fugas de historial de versiones en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Re-verificaciones masivas no programadas** | > 1000 / hora | PagerDuty (P1) | Detener job + investigación |
| **Transiciones de estado inválidas** | > 0 (cualquier detección) | PagerDuty (P2) | Bloqueo + auditoría |
| **Manipulación de versiones** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + auditoría |
| **Consentimientos expirados procesados** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de procesamiento + notificar a DPO |
| **Atributos accedidos sin autorización** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + notificar a DPO |
| **Anomalías en modelos ML** | > 5% desviación | Slack #ml-alerts | Revertir modelo + auditoría |
| **Adversarial attacks detectados** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de fuente + auditoría |

---

## 14. ADRs de Seguridad

### 14.1. ADR-SEC-UC10-001: Append-Only Enforcement a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** El audit trail de decisiones de versionado de atributos, versiones, alertas y consentimientos es crítico para compliance legal y regulatorio. Un atacante con acceso de escritura a la BD podría alterar el historial.
- **Decisión**: Implementar triggers de base de datos que prevengan explícitamente operaciones UPDATE y DELETE en tablas de auditoría (`audit_entries`, `versiones`, `alertas_anomalias`, `alertas_tendencias`).
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de storage.
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 5, 7, 16, 20.
  - ⚠️ Imposibilidad de corregir errores de datos sin proceso formal de enmienda (insertar nueva fila correctiva).
  - ⚠️ Requiere permisos de DBA elevados para mantenimiento.

### 14.2. ADR-SEC-UC10-002: Optimistic Locking para Prevención de Race Conditions en CRUD+Version+Track+Alert

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores (Veterinario, Coordinador, Propietario) podrían intentar modificar el mismo atributo, versión o visibilidad simultáneamente.
- **Decisión**: Implementar optimistic locking usando el campo `version` en las entidades `AtributoVersionado`, `Version`, `AlertaAnomalia`, `AlertaTendencia`.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones (Lost Update Problem).
  - ✅ Mejor performance que pessimistic locking (sin bloqueos de BD).
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 14.3. ADR-SEC-UC10-003: Mutual TLS (mTLS) para Todas las Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de UMA-15, UMA-17, SENASA y HL7 FHIR manejan datos sensibles y decisiones legales/éticas. La autenticación solo por API Key es insuficiente.
- **Decisión**: Requerir mTLS (certificados X.509 mutuos) para todas las comunicaciones con sistemas regulatorios externos.
- **Consecuencias**:
  - ✅ Autenticación fuerte de ambos extremos.
  - ✅ Cifrado de datos en tránsito de extremo a extremo.
  - ✅ Prevención de ataques MitM y spoofing de APIs.
  - ⚠️ Complejidad de gestión de ciclo de vida de certificados.
  - ⚠️ Requiere coordinación con entidades externas para intercambio de certificados.

### 14.4. ADR-SEC-UC10-004: Fail-Closed para Ejecución de Versiones, Fail-Open con Flag para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** Si la validación de versión falla, no se puede permitir la ejecución (riesgo de seguridad). Si UMA-15/17/SENASA no responden, se puede permitir la gestión pero marcándola como "pendiente de verificación" (riesgo operativo).
- **Decisión**: Implementar política de seguridad diferenciada: Fail-Closed para ejecución de versiones, Fail-Open con flagging para validación regulatoria.
- **Consecuencias**:
  - ✅ Protección de integridad máxima (no se ejecutan versiones sin validación).
  - ✅ Continuidad operativa (no se bloquea la gestión por caída de APIs externas).
  - ⚠️ Requiere job de reconciliación para versiones "pending_verification".
  - ⚠️ Complejidad de estados intermedios en el dominio.

### 14.5. ADR-SEC-UC10-005: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de UMA-15, UMA-17, SENASA, HL7 FHIR y KIZUSHI pueden fallar repetidamente, causando cascading failures en el sistema.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para UMA-15, UMA-17, SENASA, HL7, KIZUSHI, Reconciliation y Job Scheduler.
- **Consecuencias**:
  - ✅ Prevención de cascading failures.
  - ✅ Estado compartido entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de estado si Redis cae.
  - ⚠️ Necesita fallback a estado por defecto.

### 14.6. ADR-SEC-UC10-006: Zero-Knowledge Proofs (ZKP) para Justificaciones

- **Estado**: ✅ Accepted
- **Contexto:** Las justificaciones contienen información sensible de los Veterinarios que no debe revelarse ni siquiera durante el procesamiento.
- **Decisión**: Implementar ZKP (zk-SNARKs) para probar que las justificaciones son válidas sin revelar su contenido.
- **Consecuencias**:
  - ✅ Privacidad de justificaciones garantizada.
  - ✅ Cumplimiento de GDPR Art. 5, 7.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de implementación de ZKP.
  - ⚠️ Overhead de performance en generación/verificación de pruebas.
  - ⚠️ Requiere expertise en criptografía.

### 14.7. ADR-SEC-UC10-007: Cifrado de Snapshots y Deltas

- **Estado**: ✅ Accepted
- **Contexto:** Los snapshots y deltas pueden contener información propietaria que requiere protección especial.
- **Decisión**: Implementar cifrado AES-256-GCM para snapshots y deltas en reposo.
- **Consecuencias**:
  - ✅ Protección de snapshots y deltas.
  - ✅ Cumplimiento de seguridad.
  - ✅ Audit trail específico.
  - ⚠️ Complejidad de cifrado.
  - ⚠️ Overhead de performance.
  - ⚠️ Requiere key management.

### 14.8. ADR-SEC-UC10-008: Distributed Locks para Versiones y Reconciliación

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de versión y reconciliación deben ser únicas globalmente, incluso en entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para versiones y 1h para reconciliación.
- **Consecuencias**:
  - ✅ Prevención de colisiones de versión/reconciliación.
  - ✅ Coordinación entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de lock si Redis cae.
  - ⚠️ Necesita monitoring de locks.

### 14.9. ADR-SEC-UC10-009: UMA-15/17/SENASA Invalidation Rápida

- **Estado**: ✅ Accepted
- **Contexto:** Al cambiar atributo de un equino, UMA-15/17/SENASA debe invalidar cache rápidamente para evitar servir respuestas obsoletas.
- **Decisión**: Implementar invalidación rápida (< 100ms) en Sincronizadores con purge API.
- **Consecuencias**:
  - ✅ Performance global.
  - ✅ Mejor experiencia de usuario.
  - ✅ Reducción de carga en UMA-15/17/SENASA.
  - ⚠️ Costo adicional de UMA-15/17/SENASA.
  - ⚠️ Complejidad de invalidación.
  - ⚠️ Posible cache stale si invalidación falla.

### 14.10. ADR-SEC-UC10-010: Publication Firewall con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de atributos no deben revelar PII sensible ni detalles de auditoría.
- **Decisión**: Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias**:
  - ✅ Privacidad de datos sensibles.
  - ✅ Cumplimiento de GDPR Art. 5, 7, 16, 20.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de mantenimiento de vistas.
  - ⚠️ Requiere documentación clara de masking.
  - ⚠️ Necesita testing de vistas.

### 14.11. ADR-SEC-UC10-011: ML Model Validation + Adversarial Testing

- **Estado**: ✅ Accepted
- **Contexto:** Los modelos ML de detección de anomalías y tendencias pueden ser vulnerables a adversarial attacks y data poisoning.
- **Decisión**: Implementar validación de modelos ML con testing adversarial periódico y monitoring de precisión.
- **Consecuencias**:
  - ✅ Detección de adversarial attacks.
  - ✅ Prevención de data poisoning.
  - ✅ Monitoring de precisión del modelo.
  - ⚠️ Requiere expertise en ML security.
  - ⚠️ Overhead de testing adversarial.
  - ⚠️ Necesita actualización periódica de modelos.

---

## 15. Riesgos Residuales Específicos

### 15.1. Registro de Riesgos Residuales

| ID | Riesgo Residual | Descripción | Probabilidad | Impacto | Score | Plan de Contingencia | Owner |
|----|-----------------|-------------|--------------|---------|-------|----------------------|-------|
| **RR-UC10-001** | **Compromiso de Credenciales de UMA-15/17/SENASA** | Un atacante obtiene las credenciales de UMA-15/17/SENASA y falsifica sincronizaciones. | Baja | Crítico | **8.0** | Rotación inmediata de credenciales. Auditoría de sincronizaciones recientes. Notificación a UMA-15/17/SENASA provider. | Integration Lead + Security |
| **RR-UC10-002** | **Fallo en Triggers Append-Only** | Un bug en PostgreSQL o un admin con privilegios elevados desactiva los triggers de inmutabilidad. | Muy Baja | Crítico | **7.5** | Monitoring de cambios en schema de BD. Alertas de actividad de superusuarios. Backups inmutables en S3 WORM. | DBA Lead + SRE |
| **RR-UC10-003** | **Race Condition en Versionado Concurrente** | Múltiples actores modifican el mismo atributo simultáneamente causando conflictos frecuentes. | Media | Medio | **6.0** | Rate limiting por atributo. Retry automático con backoff. Notificación al usuario. | Architect |
| **RR-UC10-004** | **Fuga de Justificaciones por Error de Configuración** | Un error de configuración expone justificaciones sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC10-005** | **Fuga de Historial de Versiones por Error de Configuración** | Un error de configuración expone historial sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC10-006** | **Secuencia de Versiones Manipulada** | Un atacante con acceso a Redis manipula la secuencia de versiones para generar colisiones. | Muy Baja | Alto | **7.0** | Monitoring de secuencias. Alertas de cambios no autorizados. Backup de secuencias. | SRE Lead + Security |
| **RR-UC10-007** | **Job de Reintento No Ejecutado** | El job scheduler no ejecuta el reintento de notificación, dejando al usuario sin notificación válida. | Media | Medio | **6.0** | Monitoring de jobs. Alertas de jobs no ejecutados. Fallback manual. | SRE Lead |
| **RR-UC10-008** | **Versión Maliciosa Ejecutada** | Un Veterinario sube una versión maliciosa que escapa del sandbox. | Muy Baja | Crítico | **7.5** | Sandbox isolation estricto. Validación de sintaxis y seguridad. Auditoría de versiones ejecutadas. | Security Lead + Data Architect |
| **RR-UC10-009** | **UMA-15/17/SENASA API Cambia Sin Aviso** | El UMA-15/17/SENASA cambia su API sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC10-010** | **HL7 FHIR API Cambia Sin Aviso** | El HL7 FHIR cambia su API sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC10-011** | **ZKP Implementation Bug** | Un bug en la implementación de ZKP permite revelar justificaciones. | Muy Baja | Crítico | **7.0** | Auditoría de código ZKP. Testing exhaustivo. Fallback a encryption tradicional. | Crypto Lead + Security |
| **RR-UC10-012** | **Manipulación de Visibilidad por Actor Malicioso** | Un actor malicioso modifica la visibilidad de atributos para alterar el acceso. | Baja | Alto | **7.5** | Audit trail inmutable. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |
| **RR-UC10-013** | **Fuga de Versiones** | Un atacante accede a versiones cifradas y las descifra. | Baja | Medio | **6.5** | Cifrado fuerte (AES-256-GCM). Access control estricto. Auditoría de accesos. | Security Lead |
| **RR-UC10-014** | **Rollback Ejecutado Sin Autorización** | Un actor ejecuta rollback sin los permisos adecuados. | Baja | Crítico | **7.5** | Validación estricta de permisos. Justificación obligatoria. Audit trail completo. | Security Lead + Legal |
| **RR-UC10-015** | **Snapshot Corrupto Tras Fallo** | Un snapshot se corrompe durante un fallo, imposibilitando el recovery. | Muy Baja | Alto | **6.0** | Validation de integridad de snapshots. Backup de snapshots. Recovery manual. | SRE Lead + DBA |
| **RR-UC10-016** | **Modelo ML Envenenado** | Un atacante envenena el modelo ML con datos adversariales. | Baja | Alto | **7.5** | Validación de datos de entrenamiento. Monitoring de precisión. Revertir a versión anterior. | Data Scientist + Security |
| **RR-UC10-017** | **Falsos Positivos en Detección ML** | El modelo ML genera demasiadas alertas falsas. | Media | Medio | **6.0** | Ajuste de umbrales. Validación veterinaria. Feedback loop. | Data Scientist + Veterinario |
| **RR-UC10-018** | **Rangos Válidos Manipulados** | Un atacante modifica los rangos válidos para permitir valores incorrectos. | Baja | Alto | **7.5** | Audit trail de cambios en rangos. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |
| **RR-UC10-019** | **Configuraciones de Umbrales Manipuladas** | Un atacante modifica las configuraciones de umbrales para suprimir alertas. | Baja | Alto | **7.5** | Audit trail de cambios en umbrales. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |
| **RR-UC10-020** | **Patrones de Tendencia Manipulados** | Un atacante modifica los patrones de tendencia para generar alertas falsas. | Baja | Alto | **7.5** | Audit trail de cambios en patrones. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-10) | Requisitos de seguridad (RS-UC10-XXX) |
| `06_API_Contract_OpenAPI.md` (UMA-10) | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` (UMA-10) | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` (UMA-10) | Append-only tables, RLS, triggers, optimistic locking, cifrado justificaciones/snapshots/deltas, circuit breakers |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | **Crítico**: GDPR Art. 5, 7, 16, 20, Justification protection |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Compliance_Framework.md` | HL7 FHIR, UCUM, SENASA, Ley 14.346, GDPR |

### 16.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **STRIDE** | Microsoft | https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats | Análisis de amenazas |
| **LINDDUN** | KU Leuven | https://linddun.org/ | Análisis de privacidad |
| **DREAD** | Microsoft | https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc163292(v=msdn.10) | Priorización de riesgos |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **NIST SP 800-30** | NIST | https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final | Risk Assessment |
| **ISO 27005** | ISO | https://www.iso.org/standard/75281.html | Information Security Risk Management |
| **HL7 FHIR R4** | HL7 International | https://www.hl7.org/fhir/ | Intercambio de datos clínicos |
| **UCUM** | Regenstrief Institute | https://unitsofmeasure.org/ | Unidades de medida en salud |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación atributos-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Notificación de atributos críticos |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR Art. 5** | UE | https://gdpr.eu/article-5/ | Minimización de datos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Seguridad de identidad descentralizada |

---

## 17. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (40 amenazas), OWASP API Security Top 10 (14 amenazas), LINDDUN (14 amenazas), DREAD (scoring), controles de mitigación (Append-Only, Optimistic Locking, mTLS, Circuit Breakers, ZKP, AES-256-GCM, PQC, UMA-15/17/SENASA Invalidation), estrategia de pentesting API + identidad + UMA-15/17/SENASA + rollback + ML, gestión de incidentes de identidad/UMA-15/17/SENASA/rollback/ML, 11 ADRs de seguridad y 20 riesgos residuales |

---

## 18. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** OWASP API Security Top 10 Analysis
- **Anexo D:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo E:** DREAD Scoring Matrix
- **Anexo F:** OWASP API Security Checklist for UC10
- **Anexo G:** Identity Security Checklist
- **Anexo H:** UMA-15/17/SENASA Security Checklist
- **Anexo I:** Rollback Security Checklist
- **Anexo J:** ML Security Checklist
- **Anexo K:** Incident Response Playbook (PDF)
- **Anexo L:** Append-Only Triggers SQL Scripts
- **Anexo M:** Optimistic Locking Implementation Guide
- **Anexo N:** mTLS Configuration Guide for Regulatory APIs
- **Anexo O:** Circuit Breaker Configuration Guide
- **Anexo P:** ZKP Implementation Guide for Justifications
- **Anexo Q:** AES-256-GCM Encryption Guide
- **Anexo R:** UMA-15/17/SENASA Invalidation Guide
- **Anexo S:** S3 WORM Configuration Guide
- **Anexo T:** Distributed Locks Implementation Guide
- **Anexo U:** Publication Firewall SQL Views
- **Anexo V:** Metadata Sanitization Guide
- **Anexo W:** ML Model Validation Guide
- **Anexo X:** Adversarial Testing Guide
- **Anexo Y:** STRIDE Methodology Guide (Microsoft)
- **Anexo Z:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo AA:** OWASP API Security Top 10 Documentation
- **Anexo AB:** HL7 FHIR R4 Security Guide
- **Anexo AC:** UCUM Specification
- **Anexo AD:** ISO 11784/11785 - Vinculación atributos-microchip
- **Anexo AE:** UELN Standard (WAHO)
- **Anexo AF:** SENASA Resolución 211/2019 - Notificación de atributos críticos
- **Anexo AG:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AH:** GDPR Art. 5 - Minimización de Datos
- **Anexo AI:** GDPR Art. 7 - Consentimiento
- **Anexo AJ:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo AK:** GDPR Art. 20 - Derecho a la Portabilidad
- **Anexo AL:** W3C DID Core Security Considerations
- **Anexo AM:** Lista de UMA-15/17/SENASA Oficiales
- **Anexo AN:** Lista de Atributos Críticos para Notificación SENASA
- **Anexo AO:** Lista de Rangos Válidos por Raza y Edad
- **Anexo AP:** Lista de Umbrales Configurables para Alertas
- **Anexo AQ:** Lista de Patrones de Tendencia
- **Anexo AR:** Procedimiento de Rotación de Claves de Cifrado
- **Anexo AS:** Procedimiento de Auditoría de Versiones
- **Anexo AT:** Procedimiento de Recovery de Snapshots
- **Anexo AU:** Procedimiento de Notificación de Breach de Justificaciones
- **Anexo AV:** Procedimiento de Notificación de Breach de Historial de Versiones
- **Anexo AW:** Procedimiento de Validación de Modelos ML
- **Anexo AX:** Procedimiento de Testing Adversarial de Modelos ML

---

<div align="center">
<i>馬 — "Caballo" — Seguridad, integridad de versionado, protección de justificaciones y compliance ético como pilares del procesamiento de gestión de atributos en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-10 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-10. Acceso obligatorio para CISO, Security Architects, Veterinarios, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>