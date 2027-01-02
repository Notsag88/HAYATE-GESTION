# 11_UC_Specific_Security_Threats — Análisis de Amenazas de Seguridad del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Análisis de Amenazas de Seguridad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por CISO, Security Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores de integridad genética, protección de datos sensibles y compliance ético  
> **Estándar de Referencia:** STRIDE, LINDDUN, DREAD, OWASP API Security Top 10, NIST SP 800-30, ISO 27005, HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  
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

Este **UC-Specific Security Threats** presenta el análisis exhaustivo de amenazas para el caso de uso **UMA-11: Gestionar Genealogía y DNA**. A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias, UMA-10 de gestión de atributos versionados), UC11 implica una **operación de gestión de genealogía jerárquica y certificación genética mediante DNA con protección especial de datos sensibles (GDPR Art. 9), integración asíncrona con laboratorios externos, validación regulatoria compleja (WAHO/ISAG), y prevención ética de endogamia** con particularidades críticas desde el punto de vista de seguridad y privacidad:

- **Genealogía jerárquica**: Registro de padre, madre, abuelos, bisabuelos con validación de aciclicidad.
- **Datos genéticos sensibles**: Manejo estricto bajo GDPR Art. 9 con consentimiento explícito versionado.
- **Integración con laboratorios externos**: Flujo asíncrono para procesamiento de muestras y resultados.
- **Algoritmo de Wright**: Cálculo de coeficiente de consanguinidad con complejidad O(V+E).
- **Certificación criptográfica**: Sellado de certificados con PQC + LTV en KIZUSHI.
- **Validación regulatoria**: Cumplimiento de reglas WAHO Stud Book y estándares ISAG 2023.
- **Interoperabilidad clínica**: Conversión y exportación en HL7 FHIR R4 Genomics (MolecularSequence).
- **Crypto-shredding**: Eliminación criptográfica de datos genéticos ante revocación de consentimiento (GDPR Art. 17).
- **Prevención de fraude**: Certificación criptográfica de resultados de DNA y genealogía.

### 1.2. Propósito

1. **Identificar vectores de ataque** específicos de la gestión de genealogía y certificación genética.
2. **Evaluar riesgos** de integridad del audit trail, datos genéticos cifrados, muestras DNA y certificados.
3. **Definir controles técnicos** para APIs regulatorias, circuit breakers y append-only enforcement.
4. **Garantizar compliance** con GDPR Art. 9 (datos genéticos), WAHO Stud Book Rules, ISAG, SENASA, Ley 14.346.
5. **Servir como input** para el Threat Model global y equipos de Legal/Compliance/DPO.
6. **Documentar estrategias** de fallback graceful y reconciliación con laboratorios externos.
7. **Proteger datos genéticos** contra accesos no autorizados (GDPR Art. 9).
8. **Proteger historial inmutable** contra manipulación de genealogía y certificados.
9. **Proteger procesamiento asíncrono** contra ataques de denegación de servicio a laboratorios.
10. **Proteger algoritmos genéticos** contra manipulación de cálculos de endogamia.
11. **Proteger integración** con WAHO, ISAG, SENASA y HL7 FHIR Genomics.
12. **Proteger consentimiento** contra revocaciones no autorizadas y crypto-shredding fallido.

### 1.3. Alcance

Este documento cubre:

- ✅ **Superficie de ataque de genealogía y DNA** (genealogía, prueba, certificado, consentimiento, muestra, marcador).
- ✅ **Límites de confianza transaccionales** (Unit of Work, ACID boundaries, optimistic locking).
- ✅ **Análisis STRIDE** completo (40 amenazas específicas de UC11).
- ✅ **Análisis OWASP API Security Top 10** (14 amenazas específicas de API).
- ✅ **Análisis LINDDUN** para privacidad de datos genéticos, consentimientos y certificados.
- ✅ **Matriz DREAD** para priorización de riesgos.
- ✅ **Controles de mitigación** (mTLS, Append-Only triggers, Optimistic Locking, Circuit Breakers, ZKP, AES-256-GCM, PQC, UMA-06/15/17/WAHO/ISAG/SENASA invalidation).
- ✅ **Estrategia de Pentesting** (OWASP API Security Top 10 + identidad + sincronización + reconciliación + ML + crypto-shredding).
- ✅ **Playbooks de incidentes** regulatorios, legales, éticos y de laboratorios/WAHO/ISAG/SENASA.
- ✅ **10 ADRs de seguridad** y **20 riesgos residuales**.

---

## 2. Metodologías de Análisis de Amenazas

### 2.1. STRIDE (Seguridad e Integridad CRUD+Genealogy+DNA+Certify+Prevent)

| Amenaza | Descripción | Ejemplo en UC11 |
|---------|-------------|-----------------|
| **S**poofing | Suplantación de APIs regulatorias, laboratorios, WAHO, ISAG, SENASA o HL7 FHIR | Atacante intercepta y falsifica respuesta de Laboratorio API o WAHO Stud Book. |
| **T**ampering | Alteración del audit trail, genealogía, pruebas DNA, certificados o consentimientos | Modificar `audit_entries` para ocultar un cambio de genealogía, o alterar `pruebas_dna`. |
| **R**epudiation | Negación de una solicitud de certificación, validación de parentesco o revocación de consentimiento | El Genetista niega haber certificado pureza de raza; el Propietario niega haber otorgado consentimiento. |
| **I**nformation Disclosure | Fuga de datos genéticos, consentimientos cifrados o historial de pruebas | Revelar públicamente datos genéticos privados, o filtrar historial de certificados. |
| **D**enial of Service (DoS) | Bloqueo del registro de genealogía, procesamiento de pruebas o certificación | Flood de requests para agotar locks de optimistic locking, o saturar job scheduler de laboratorios. |
| **E**levation of Privilege | Bypass de validaciones de genealogía, consentimientos o firma digital | Forzar la ejecución de una certificación sin firma digital válida del Genetista. |

### 2.2. OWASP API Security Top 10 (Amenazas Específicas de API)

| # | Amenaza API | Descripción | Ejemplo en UC11 |
|---|-------------|-------------|-----------------|
| **API1** | **Broken Object Level Authorization (BOLA)** | Acceso a genealogía de otro tenant | Atacante consulta genealogía de otro santuario. |
| **API2** | **Broken Authentication** | Robo de tokens o sesiones | Atacante usa token expirado para certificar pureza. |
| **API3** | **Broken Object Property Level Authorization** | Mass assignment en campos protegidos | Inyectar `estado: 'Revocado'` en request de certificado. |
| **API4** | **Unrestricted Resource Consumption** | Agotamiento de recursos por datos genéticos largos | Flood de marcadores genéticos para agotar storage. |
| **API5** | **Broken Function Level Authorization** | Acceso a funciones de crypto-shredding sin permisos | DPO ejecuta crypto-shredding sin rol adecuado. |
| **API6** | **Unrestricted Access to Sensitive Business Flows** | Automatización de certificaciones masivas | Bot ejecuta miles de certificaciones falsas. |
| **API7** | **Server Side Request Forgery (SSRF)** | Inyección de URLs maliciosas en callbacks de laboratorio | Inyectar URL interna en `sincronizacion_laboratorio`. |
| **API8** | **Security Misconfiguration** | Configuración incorrecta de WAHO/ISAG/SENASA | WAHO sin invalidación rápida configurada. |
| **API9** | **Improper Inventory Management** | Uso de APIs deprecadas | Usar versión antigua de API HL7 FHIR Genomics. |
| **API10** | **Unsafe Consumption of APIs** | Consumo inseguro de APIs de laboratorios/WAHO/ISAG | No validar schema de respuesta de Laboratorio API. |

### 2.3. LINDDUN (Privacidad de Datos Genéticos, Consentimientos y Certificados)

| Amenaza | Descripción | Ejemplo en UC11 |
|---------|-------------|-----------------|
| **L**inkability | Vinculación de datos genéticos con equinos específicos | Cruzar marcadores genéticos para identificar equinos en diferentes santuarios. |
| **I**dentifiability | Identificación del Veterinario/Genetista que certificó | Actor DID en `audit_entries`. |
| **N**on-repudiation | Imposibilidad de negar (Privacidad) | Obligar al Genetista a revelar su identidad para certificar. |
| **D**etectability | Detección de patrones de certificación para inferir operativos masivos | Monitorizar la cola de certificaciones para inferir campañas de pureza. |
| **D**isclosure | Revelación de datos genéticos, consentimientos o certificados | Exponer el contenido completo de datos genéticos privados. |
| **U**nawareness | Falta de conciencia | El Propietario no sabe que sus datos genéticos fueron procesados. |
| **N**on-compliance | Incumplimiento de retención del audit trail | Eliminar entradas de `audit_entries` violando append-only. |

---

## 3. Superficie de Ataque y Límites de Confianza

### 3.1. Diagrama de Límites de Confianza (Trust Boundaries)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph Cliente["Zona de Cliente (No Confiable)"]
        Attacker["Actor Malicioso<br/>(Veterinario/Genetista/Coordinador/Propietario)"]
        App["WebForm / MobileApp"]
    end

    subgraph DMZ["Zona Semi-Confiable (API Gateway / DMZ)"]
        Gateway["API Gateway<br/>(WAF, Rate Limiting)"]
    end

    subgraph Internal["Zona Confiable (Red Interna / VPC)"]
        UMA["UMA Engine<br/>(Gestion Genealogia y DNA)"]
        ValGenealogia["Validador Genealogia<br/>(Aciclicidad + Padres)"]
        CalculadorW["Calculador Wright<br/>(Endogamia)"]
        LabInt["Laboratorio Integration<br/>(Async Processing)"]
        WAHOVal["WAHO Validator<br/>(Pureza Raza)"]
        ISAGVal["ISAG Validator<br/>(Marcadores)"]
        ConsentimientoVal["Consentimiento Validator<br/>(GDPR Art. 9)"]
        GestorDatosGen["Gestor Datos Geneticos<br/>(Cifrado + Crypto-Shredding)"]
        DB["PostgreSQL<br/>(ACID, Append-Only, Optimistic Locking)"]
        Redis["Redis<br/>(Cache, Circuit Breakers, Locks, Checkpoints)"]
    end

    subgraph External["Zona de Integraciones Regulatorias (Extranet/Internet)"]
        LabExt["Laboratorios DNA<br/>(APIs Externas)"]
        WAHO["WAHO Stud Book"]
        ISAG["ISAG Standards"]
        SENASA["SENASA API"]
        HL7["HL7 FHIR Genomics Server"]
        UMA06["UMA-06"]
        UMA15["UMA-15"]
        UMA17["UMA-17"]
    end

    subgraph Crypto["Zona Criptografica (KIZUSHI + S3 WORM)"]
        KIZUSHI["KIZUSHI<br/>(PQC + LTV)"]
        S3WORM["S3 WORM<br/>(Datos Genéticos Cifrados + Muestras + Certificados + LTV)"]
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
    ValGenealogia --> UMA
    CalculadorW --> UMA
    LabInt --> UMA
    WAHOVal --> UMA
    ISAGVal --> UMA
    ConsentimientoVal --> UMA
    GestorDatosGen --> UMA
    UMA --> LabExt
    UMA --> WAHO
    UMA --> ISAG
    UMA --> SENASA
    UMA --> HL7
    UMA --> UMA06
    UMA --> UMA15
    UMA --> UMA17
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
| **Tabla `pruebas_dna`** | Integridad | 🔴 Crítica | Pérdida de trazabilidad de pruebas, violación WAHO/ISAG. |
| **Tabla `certificados_dna`** | Integridad | 🔴 Crítica | Certificaciones falsas, fraude en stud books. |
| **Tabla `consentimientos_dna`** | Privacidad | 🔴 Crítica | Fuga de consentimientos, violación de GDPR Art. 9. |
| **Tabla `genealogias`** | Integridad | 🟠 Alta | Genealogías falsas, problemas de endogamia no detectados. |
| **Tabla `marcadores_geneticos`** | Privacidad | 🔴 Crítica | Fuga de datos genéticos sensibles. |
| **Tabla `muestras_dna`** | Privacidad | 🔴 Crítica | Fuga de datos de muestras biológicas. |
| **Tabla `coeficientes_endogamia`** | Integridad | 🟠 Alta | Cálculos manipulados, prevención de endogamia comprometida. |
| **Tabla `resultados_concordancia`** | Integridad | 🟠 Alta | Validaciones de parentesco falsas. |
| **Tabla `paneles_isag`** | Integridad | 🟠 Alta | Estándares ISAG manipulados. |
| **Tabla `certificados_pureza`** | Integridad | 🟠 Alta | Certificaciones de pureza falsas. |
| **Tabla `laboratorios_certificados`** | Integridad | 🟠 Alta | Laboratorios no autorizados procesando muestras. |
| **Credenciales APIs Lab/WAHO/ISAG/SENASA/HL7** | Acceso | 🔴 Crítica | Falsificación de integraciones regulatorias. |
| **Claves de Firma PQC (KIZUSHI)** | Criptografía | 🔴 Crítica | Falsificación de certificados, invalidez legal. |
| **Claves de Cifrado de Datos Genéticos** | Criptografía | 🔴 Crítica | Acceso a datos genéticos sin autorización. |
| **Modelos ML de Endogamia** | Integridad | 🟠 Alta | Modelos envenenados, falsos negativos/positivos. |
| **LTV Archives en S3 WORM** | Integridad | 🔴 Crítica | Pérdida de validez legal de certificados. |
| **Circuit Breaker State** | Resiliencia | 🟠 Alta | Cascading failures, degradación de servicio. |
| **Distributed Locks** | Concurrencia | 🟠 Alta | Ejecución duplicada de jobs, race conditions. |
| **Laboratorio/WAHO/ISAG Cache** | Integridad | 🟠 Alta | Sincronizaciones obsoletas o manipuladas. |

---

## 4. Análisis de Amenazas STRIDE

### 4.1. Catálogo de Amenazas STRIDE para UC11

| ID | Categoría | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|-----------|---------|---------------------|------------------|---------|------|-------|--------|
| **T-UC11-001** | **Spoofing** | Suplantación de respuesta de Laboratorio | LabIntegration | DNS Spoofing / MitM en API Laboratorio | Alto | Baja | **8.5** | Mitigado |
| **T-UC11-002** | **Spoofing** | Suplantación de respuesta de WAHO | WAHOValidator | DNS Spoofing / MitM en API WAHO | Alto | Baja | **8.5** | Mitigado |
| **T-UC11-003** | **Spoofing** | Suplantación de respuesta de ISAG | ISAGValidator | DNS Spoofing / MitM en API ISAG | Alto | Baja | **8.5** | Mitigado |
| **T-UC11-004** | **Spoofing** | Suplantación de respuesta de SENASA | SENASANotifier | DNS Spoofing / MitM en API SENASA | Alto | Baja | **8.5** | Mitigado |
| **T-UC11-005** | **Spoofing** | Suplantación de respuesta de HL7 FHIR | HL7FHIRConverter | DNS Spoofing / MitM en HL7 Server | Alto | Baja | **8.5** | Mitigado |
| **T-UC11-006** | **Spoofing** | Suplantación de firma digital del Veterinario/Genetista | FirmaDigitalValidator | Robo de certificado o clave privada | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-007** | **Tampering** | Modificación de `audit_entries` (borrar registro) | PostgreSQL | Acceso directo a BD o inyección SQL | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC11-008** | **Tampering** | Alteración del campo `version` para bypass de optimistic locking | Genealogia Entity | Inyección en el proceso de versionado | Alto | Baja | **8.0** | Mitigado |
| **T-UC11-009** | **Tampering** | Modificación de `pruebas_dna` | PruebaDNA Entity | Acceso no autorizado a BD | Crítico | Muy Baja | **9.5** | Mitigado |
| **T-UC11-010** | **Tampering** | Alteración de `certificados_dna` | CertificadoDNA Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-011** | **Tampering** | Modificación de `consentimientos_dna` | ConsentimientoDNA Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-012** | **Tampering** | Alteración de `marcadores_geneticos` | MarcadorGenetico Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-013** | **Tampering** | Modificación de `muestras_dna` | MuestraDNA Entity | Acceso a BD o storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-014** | **Tampering** | Alteración de `coeficientes_endogamia` | CoeficienteEndogamia Entity | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC11-015** | **Tampering** | Modificación de `resultados_concordancia` | ResultadoConcordancia Entity | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC11-016** | **Tampering** | Alteración de `paneles_isag` | PanelISAG Entity | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC11-017** | **Tampering** | Modificación de `certificados_pureza` | CertificadoPureza Entity | Acceso a BD | Alto | Baja | **8.0** | Mitigado |
| **T-UC11-018** | **Tampering** | Alteración del estado de circuit breaker en Redis | CircuitBreaker | Acceso no autorizado a Redis | Alto | Baja | **8.0** | Mitigado |
| **T-UC11-019** | **Tampering** | Manipulación de jobs en Redis | Job Scheduler | Acceso no autorizado a Redis | Alto | Media | **8.5** | Mitigado |
| **T-UC11-020** | **Tampering** | Envenenamiento de modelos ML de endogamia | CalculadorWright | Adversarial attacks en datos de entrenamiento | Alto | Media | **8.5** | Mitigado |
| **T-UC11-021** | **Repudiation** | Negación de la certificación por parte del Genetista | CertificadoDNA Entity | Falta de firma PQC en el certificado | Medio | Media | **7.0** | Mitigado |
| **T-UC11-022** | **Repudiation** | Negación de la validación de parentesco | PruebaDNA Entity | Falta de firma del Genetista | Alto | Baja | **8.0** | Mitigado |
| **T-UC11-023** | **Repudiation** | Negación del crypto-shredding por parte del DPO | GestorDatosGeneticos | Falta de firma del DPO | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-024** | **Info Disclosure** | Fuga del valor completo de datos genéticos en perfil público | OMOTE / Publication Firewall | Query no autorizada a vista pública | Alto | Media | **8.0** | Mitigado |
| **T-UC11-025** | **Info Disclosure** | Fuga de consentimientos cifrados | ConsentimientoDNA Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-026** | **Info Disclosure** | Revelación de marcadores genéticos privados en logs | MarcadorGenetico Entity | Logs no sanitizados en errores de API | Alto | Media | **8.0** | Mitigado |
| **T-UC11-027** | **Info Disclosure** | Fuga de historial de pruebas DNA | PruebaDNA Entity | Acceso no autorizado a storage | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-028** | **Info Disclosure** | Fuga de contenido de certificados | CertificadoDNA Entity | Acceso no autorizado a storage | Alto | Media | **8.0** | Mitigado |
| **T-UC11-029** | **Info Disclosure** | Fuga de modelos ML de endogamia | CalculadorWright | Acceso no autorizado a modelos | Alto | Baja | **8.0** | Mitigado |
| **T-UC11-030** | **DoS** | Agotamiento de storage por marcadores genéticos largos | MarcadorGenetico | Flood de marcadores de 1000 caracteres | Alto | Media | **7.5** | Mitigado |
| **T-UC11-031** | **DoS** | Agotamiento de locks de BD por requests concurrentes | PostgreSQL | Flood de requests al mismo `genealogia_id` | Medio | Media | **7.5** | Mitigado |
| **T-UC11-032** | **DoS** | Saturación de job scheduler | JobSchedulerService | Flood de jobs | Medio | Baja | **6.0** | Mitigado |
| **T-UC11-033** | **DoS** | Saturación de detección de endogamia | CalculadorWright | Flood de requests de cálculo | Medio | Baja | **6.0** | Mitigado |
| **T-UC11-034** | **Elevation of Privilege** | Bypass de validación de aciclicidad | ValGenealogia | Manipulación de payload o cache poisoning | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-035** | **Elevation of Privilege** | Forzar ejecución de certificación maliciosa | GestorCertificados | Inyección de código en certificado | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-036** | **Elevation of Privilege** | Forzar crypto-shredding sin permisos | GestorDatosGeneticos | Bypass de validación de permisos | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-037** | **Elevation of Privilege** | Forzar transición de estado inválida en certificado | EstadoCertificado | Manipulación de parámetros en API | Alto | Baja | **8.5** | Mitigado |
| **T-UC11-038** | **Elevation of Privilege** | Cancelar alertas de endogamia de otro tenant | AlertCanceller | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **T-UC11-039** | **Elevation of Privilege** | Inyección de mass assignment en `CertificarPurezaRazaCommand` | API Endpoint | Envío de campos no permitidos (ej: `estado: 'Revocado'`) | Alto | Media | **8.5** | Mitigado |
| **T-UC11-040** | **Spoofing** | Suplantación de identidad del Veterinario | GestorPruebasDNA | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC11-041** | **Spoofing** | Suplantación de identidad del Genetista | GestorCertificados | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |
| **T-UC11-042** | **Spoofing** | Suplantación de identidad del Propietario | ConsentimientoValidator | Robo de token JWT o sesión | Alto | Media | **8.0** | Mitigado |

### 4.2. Controles Específicos para Amenazas STRIDE

| Amenaza | Control de Mitigación | Implementación |
|---------|----------------------|----------------|
| **T-UC11-001 a T-UC11-005** | mTLS + Payload Signing + Certificate Pinning | LabClient, WAHOClient, ISAGClient, SENASAClient, HL7Client |
| **T-UC11-006** | Firma Digital con Certificado X.509 + Biometría | FirmaDigitalValidator + SHUGO IAM |
| **T-UC11-007** | Append-Only Triggers + PQC Signatures | AuditTrailManager con KIZUSHI WORM |
| **T-UC11-008** | Optimistic Locking con campo `version` | Genealogia, PruebaDNA entities |
| **T-UC11-009 a T-UC11-013** | Append-Only Triggers + PQC Signatures | PruebaDNA, CertificadoDNA, ConsentimientoDNA con KIZUSHI WORM |
| **T-UC11-014 a T-UC11-017** | Database Constraints + Audit Trail | Coeficientes, Resultados, Paneles, Certificados con triggers |
| **T-UC11-018** | Redis Access Control + State Verification | CircuitBreaker con signed state |
| **T-UC11-019** | Redis Access Control + Audit Trail | JobSchedulerService con audit |
| **T-UC11-020** | Model Validation + Adversarial Testing | CalculadorWright con validación |
| **T-UC11-021 a T-UC11-023** | PQC Signatures + Digital Signatures | AuditEntry con firmas PQC |
| **T-UC11-024** | Publication Firewall + Data Masking | Vistas SQL con masking |
| **T-UC11-025 a T-UC11-029** | AES-256-GCM Encryption + Access Control | GestorDatosGeneticos, GestorPruebasDNA |
| **T-UC11-030 a T-UC11-033** | Rate Limiting + Circuit Breakers | API Gateway + Resilience4j |
| **T-UC11-034 a T-UC11-039** | Input Validation + DTOs Estrictos + Triggers | Validators + Database Constraints |
| **T-UC11-040 a T-UC11-042** | OAuth 2.0 + MFA + KYC | SHUGO IAM + HITO |

---

## 5. Análisis de Amenazas OWASP API Security Top 10

### 5.1. Catálogo de Amenazas API para UC11

| ID | Categoría OWASP API | Amenaza | Componente Afectado | Vector de Ataque | Impacto | Prob | Score | Estado |
|----|---------------------|---------|---------------------|------------------|---------|------|-------|--------|
| **API-UC11-001** | **API1: BOLA** | Acceso a genealogía de otro tenant | GenealogiaController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC11-002** | **API1: BOLA** | Acceso a consentimiento de otro tenant | ConsentimientoController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC11-003** | **API1: BOLA** | Acceso a certificado de otro tenant | CertificadoController | Fallo en RLS de PostgreSQL | Crítico | Baja | **9.0** | Mitigado |
| **API-UC11-004** | **API2: Broken Auth** | Uso de token expirado | API Gateway | Falta de validación de expiración | Alto | Media | **8.0** | Mitigado |
| **API-UC11-005** | **API2: Broken Auth** | Robo de token JWT | SHUGO IAM | Falta de MFA | Crítico | Baja | **9.0** | Mitigado |
| **API-UC11-006** | **API3: Mass Assignment** | Inyección de `estado: 'Revocado'` | CertificadoController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC11-007** | **API3: Mass Assignment** | Inyección de `activo: false` | GenealogiaController | DTO no estricto | Alto | Media | **8.5** | Mitigado |
| **API-UC11-008** | **API4: Unrestricted Resource** | Agotamiento de storage con marcadores largos | MarcadorGeneticoController | Flood de marcadores de 1000 caracteres | Alto | Media | **7.5** | Mitigado |
| **API-UC11-009** | **API5: Broken Function Level** | Ejecución de crypto-shredding sin rol | CryptoShreddingController | Fallo en RBAC | Crítico | Baja | **9.0** | Mitigado |
| **API-UC11-010** | **API6: Unrestricted Sensitive Flow** | Certificación masiva automatizada | CertificadoController | Falta de rate limiting | Alto | Media | **7.5** | Mitigado |
| **API-UC11-011** | **API7: SSRF** | Inyección de URL maliciosa en `sincronizacion_laboratorio` | LabIntegration | Falta de validación de URL | Alto | Baja | **8.0** | Mitigado |
| **API-UC11-012** | **API8: Security Misconfiguration** | Laboratorio/WAHO/ISAG sin invalidación rápida | LabIntegration, WAHOValidator, ISAGValidator | Falta de configuración | Alto | Media | **8.0** | Mitigado |
| **API-UC11-013** | **API9: Improper Inventory** | Uso de API HL7 FHIR Genomics deprecada | HL7FHIRConverter | Falta de versionado | Medio | Media | **6.5** | Mitigado |
| **API-UC11-014** | **API10: Unsafe Consumption** | No validar schema de respuesta de Laboratorio/WAHO/ISAG | LabIntegration, WAHOValidator, ISAGValidator | Falta de validación | Alto | Media | **8.0** | Mitigado |

### 5.2. Controles Específicos para Amenazas API

| Amenaza API | Control de Mitigación | Implementación |
|-------------|----------------------|----------------|
| **API1: BOLA** | RLS + Tenant Isolation | PostgreSQL policies + `tenant_id` validation |
| **API2: Broken Auth** | OAuth 2.0 + MFA + Token Validation | SHUGO IAM + JWT introspection |
| **API3: Mass Assignment** | DTOs Estrictos + @JsonIgnore | NestJS DTOs + class-validator |
| **API4: Unrestricted Resource** | Rate Limiting + Distributed Locks | API Gateway + Redis locks |
| **API5: Broken Function Level** | RBAC + ABAC + ReBAC | SHUGO TORII + OPA policies |
| **API6: Unrestricted Sensitive Flow** | Rate Limiting + Anomaly Detection | API Gateway + ML-based detection |
| **API7: SSRF** | URL Validation + Allowlist | LabIntegration + allowlist |
| **API8: Security Misconfiguration** | Configuration Management + Monitoring | Helm charts + Prometheus alerts |
| **API9: Improper Inventory** | API Versioning + Deprecation Policy | OpenAPI versioning + sunset headers |
| **API10: Unsafe Consumption** | Schema Validation + Response Sanitization | LabIntegration, WAHOValidator, ISAGValidator + JSON Schema |

---

## 6. Análisis de Privacidad LINDDUN

### 6.1. Amenazas de Privacidad Específicas

| ID | Categoría LINDDUN | Amenaza | Datos Afectados | Mitigación |
|----|-------------------|---------|-----------------|------------|
| **P-UC11-001** | **Linkability** | Vinculación de datos genéticos con equinos específicos | `marcadores_geneticos`, `muestras_dna` | Separación de contextos, acceso restringido a tabla `marcadores_geneticos`. |
| **P-UC11-002** | **Identifiability** | Identificación del Veterinario/Genetista que certificó | Actor DID en `audit_entries` | Uso de ZKP para consentimientos sensibles, nunca almacenar DID del Veterinario/Genetista en texto plano en logs. |
| **P-UC11-003** | **Detectability** | Detección de patrones de certificación para inferir operativos masivos | Timestamps de certificación, Tenant ID | Minimización de logs, randomización de tiempos de notificación. |
| **P-UC11-004** | **Disclosure** | Revelación del valor completo de datos genéticos en el perfil público | Datos genéticos en `genealogias_public_profile` | Publication Firewall con masking (mostrar solo primeros 8 caracteres). |
| **P-UC11-005** | **Unawareness** | Procesamiento de datos genéticos sin notificación explícita al propietario | Datos genéticos, PII del propietario | Validación de consentimiento vía ConsentimientoValidator antes de permitir el procesamiento. |
| **P-UC11-006** | **Non-compliance** | Eliminación o modificación del audit trail (violación de append-only) | `audit_entries` | Triggers append-only en BD, WORM storage en KIZUSHI. |
| **P-UC11-007** | **Linkability** | Vinculación de certificados con Genetistas específicos | `certificados_dna` | Cifrado AES-256-GCM, access control estricto. |
| **P-UC11-008** | **Disclosure** | Revelación de contenido de certificados en respuesta de error | `certificados_dna.certificado_pureza` | Sanitización de respuestas de error, nunca incluir contenido completo. |
| **P-UC11-009** | **Identifiability** | Identificación del Coordinador que ejecutó certificación masiva | `audit_entries.actor_did` | Uso de DID pseudónimo, nunca almacenar DID real en logs. |
| **P-UC11-010** | **Disclosure** | Revelación de datos de checkpoints en logs | `checkpoints_sincronizacion` | Sanitización de logs, PII masking. |
| **P-UC11-011** | **Unawareness** | Procesamiento de datos genéticos sin consentimiento explícito | Datos genéticos, Consentimiento | Consent tracking versionado, validación antes de procesamiento. |
| **P-UC11-012** | **Non-compliance** | Retención de consentimientos más allá del período permitido | `consentimientos_dna` | Retention policies automáticas, purga programada. |
| **P-UC11-013** | **Linkability** | Vinculación de alertas de endogamia con datos clínicos específicos | `coeficientes_endogamia`, `alertas_endogamia` | Anonimización de datos para entrenamiento ML. |
| **P-UC11-014** | **Disclosure** | Fuga de modelos ML de endogamia entrenados con datos clínicos | CalculadorWright | Model encryption, access control estricto. |

### 6.2. Controles de Privacidad para Datos Genéticos y Consentimientos (GDPR Art. 9, 7, 16, 17, 20)

| Control | Implementación | Tabla/Campo Afectado |
|---------|----------------|---------------------|
| **Consentimiento Explícito** | ConsentimientoDNA con versioning | `consentimientos_dna`, `consentimiento_versiones` |
| **Cifrado AES-256-GCM** | GestorDatosGeneticos con triggers automáticos | `pruebas_dna.resultado`, `marcadores_geneticos.valor_marcador`, `muestras_dna.*`, `consentimientos_dna.texto_consentimiento` |
| **Access Control Estricto** | RLS + roles específicos (uma_app_role, uma_dpo_role, uma_audit_role) | `pruebas_dna`, `certificados_dna`, `consentimientos_dna`, `marcadores_geneticos`, `muestras_dna`, `justificaciones`, `audit_entries` |
| **Audit Trail Específico** | AuditEntry con firmas PQC | `audit_entries` con tipo "Genealogia", "PruebaDNA", "Certificado", "Consentimiento" |
| **Data Minimization** | Solo datos necesarios para certificación | Todos los campos opcionales |
| **Purpose Limitation** | Solo para certificación y prevención | Consentimiento versionado |
| **Storage Limitation** | Retención de 2 años + purga automática | `consentimientos_dna` revocados |
| **Right to Access** | DSAR support para propietarios | Audit trail + exportación |
| **Right to Erasure** | Crypto-shredding para datos genéticos | GestorDatosGeneticos con key rotation |
| **Right to Portability** | JSON/PDF/HL7 FHIR Genomics export de genealogía | Genealogia con export |
| **Breach Notification** | Notificación a DPO en 72h | Security incident response plan |

---

## 7. Matriz de Riesgos DREAD

### 7.1. Scoring y Priorización

| ID Amenaza | D (Daño) | R (Reproducibilidad) | E (Explotabilidad) | A (Usuarios Afectados) | D (Detección) | **Score** | **Prioridad** |
|------------|----------|----------------------|---------------------|------------------------|--------------------|-----------|---------------|
| **T-UC11-007 (Audit Trail Tampering)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por BD) |
| **T-UC11-034 (Aciclicidad Validation Bypass)** | 10 | 4 | 5 | 1 | 4 | **7.6** | 🟠 Alta |
| **T-UC11-001 (Laboratorio Spoofing)** | 9 | 5 | 6 | 10 | 5 | **7.0** | 🟠 Alta |
| **T-UC11-024 (Datos Genéticos Leak)** | 8 | 6 | 5 | 10 | 6 | **7.0** | 🟠 Alta |
| **T-UC11-025 (Consentimiento Theft)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC11-039 (Mass Assignment)** | 8 | 8 | 7 | 10 | 8 | **8.2** | 🔴 Crítica |
| **T-UC11-038 (Cross-Tenant Alert Cancel)** | 9 | 5 | 5 | 10 | 5 | **6.8** | 🟠 Alta |
| **T-UC11-037 (Invalid State Transition)** | 9 | 6 | 6 | 10 | 6 | **7.4** | 🟠 Alta |
| **T-UC11-035 (Malicious Certification Execution)** | 10 | 2 | 3 | 10 | 3 | **5.6** | 🟡 Media (Mitigado por sandbox) |
| **T-UC11-036 (Crypto-Shredding Bypass)** | 10 | 3 | 4 | 10 | 4 | **6.2** | 🟠 Alta |
| **T-UC11-020 (ML Model Poisoning)** | 9 | 4 | 5 | 10 | 5 | **6.6** | 🟠 Alta |
| **T-UC11-006 (Digital Signature Spoofing)** | 10 | 2 | 4 | 10 | 3 | **5.8** | 🟠 Alta |

### 7.2. Mapa de Calor de Riesgos

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    subgraph Critico["Crítico (8.0 - 10.0)"]
        T39["T-UC11-039: Mass Assignment (8.2)"]
        T7["T-UC11-007: Audit Trail Tampering (9.5 Impact)"]
        T9["T-UC11-009: PruebasDNA Tampering (9.5 Impact)"]
        T10["T-UC11-010: CertificadosDNA Tampering (9.0 Impact)"]
        T11["T-UC11-011: ConsentimientosDNA Tampering (9.0 Impact)"]
        T12["T-UC11-012: MarcadoresGeneticos Tampering (9.0 Impact)"]
        T13["T-UC11-013: MuestrasDNA Tampering (9.0 Impact)"]
    end

    subgraph Alto["Alto (7.0 - 7.9)"]
        T34["T-UC11-034: Aciclicidad Validation Bypass (7.6)"]
        T37["T-UC11-037: Invalid State Transition (7.4)"]
        T1["T-UC11-001: Laboratorio Spoofing (7.0)"]
        T24["T-UC11-024: Datos Genéticos Leak (7.0)"]
        T25["T-UC11-025: Consentimiento Theft (7.0)"]
        T36["T-UC11-036: Crypto-Shredding Bypass (7.0)"]
        T38["T-UC11-038: Cross-Tenant Alert Cancel (6.8)"]
        T20["T-UC11-020: ML Model Poisoning (6.6)"]
        T6["T-UC11-006: Digital Signature Spoofing (5.8)"]
    end

    subgraph Medio["Medio (5.0 - 6.9)"]
        T30["T-UC11-030: Storage Exhaustion (7.5)"]
        T19["T-UC11-019: Alertas Tampering (7.0)"]
        T35["T-UC11-035: Malicious Certification Execution (5.6)"]
        T8["T-UC11-008: Version Tampering (5.8)"]
    end

    subgraph Bajo["Bajo (1.0 - 4.9)"]
        T32["T-UC11-032: Job Scheduler Saturation (6.0)"]
        T21["T-UC11-021: Repudiation (7.0)"]
    end

    classDef critical fill:#c0392b,stroke:#922b21,color:#fff
    classDef high fill:#e67e22,stroke:#d35400,color:#fff
    classDef medium fill:#f39c12,stroke:#d35400,color:#000
    classDef low fill:#27ae60,stroke:#1e8449,color:#fff

    class T39,T7,T9,T10,T11,T12,T13 critical
    class T34,T37,T1,T24,T25,T36,T38,T20,T6 high
    class T30,T19,T35,T8 medium
    class T32,T21 low
```

---

## 8. Controles de Seguridad y Mitigaciones

### 8.1. Controles Técnicos por Capa

| Capa | Control | Amenazas Mitigadas | Implementación |
|------|---------|--------------------|----------------|
| **API Gateway** | Strict Input Validation (Mass Assignment) | T-UC11-039 | DTOs inmutables, `@JsonIgnore` en campos sensibles |
| **API Gateway** | Rate Limiting por Tenant y Endpoint | T-UC11-030, T-UC11-031 | Token bucket algorithm, Redis |
| **Aplicación (UMA)** | Optimistic Locking (`version` field) | T-UC11-008, Race Conditions | Check `version` en UPDATE, rollback si mismatch |
| **Aplicación (UMA)** | State Machine Validation | T-UC11-037 | `EstadoCertificado.esTransicionValida()` antes de actualizar |
| **Aplicación (UMA)** | Unit of Work Pattern | T-UC11-007, T-UC11-009 | Transacción ACID, rollback atómico |
| **Aplicación (Validation)** | Hash Verification de Respuestas | T-UC11-001, T-UC11-002, T-UC11-003, T-UC11-004, T-UC11-005 | SHA-512 hash en cada respuesta |
| **Aplicación (Validation)** | AES-256-GCM Encryption | T-UC11-011, T-UC11-012, T-UC11-013, T-UC11-025 | GestorDatosGeneticos con triggers automáticos |
| **Aplicación (Validation)** | Laboratorio/WAHO/ISAG Integrity Verification | T-UC11-001, T-UC11-002, T-UC11-003 | Sincronizadores con validación de respuestas |
| **Base de Datos** | Append-Only Triggers | T-UC11-007, T-UC11-009, T-UC11-010, T-UC11-011, T-UC11-019 | Triggers `prevent_update/delete` en `audit_entries`, `pruebas_dna`, `certificados_dna`, `consentimientos_dna` |
| **Base de Datos** | Row Level Security (RLS) | T-UC11-038, BOLA | `tenant_id = current_setting('app.current_tenant_id')` |
| **Base de Datos** | State Transition Triggers | T-UC11-037 | Triggers que validan transiciones permitidas |
| **Base de Datos** | Encryption Triggers | T-UC11-011, T-UC11-012, T-UC11-013, T-UC11-025 | Triggers `cifrar_datos_geneticos` |
| **Base de Datos** | Column-Level Encryption | T-UC11-011, T-UC11-012, T-UC11-013, T-UC11-025 | AES-256-GCM para datos genéticos, consentimientos, muestras |
| **Integraciones** | Mutual TLS (mTLS) | T-UC11-001, T-UC11-002, T-UC11-003, T-UC11-004, T-UC11-005 | Certificados X.509 rotados para Laboratorios/WAHO/ISAG/SENASA/HL7 |
| **Integraciones** | Payload Signing & Nonce | T-UC11-001, T-UC11-002, T-UC11-003, T-UC11-004, T-UC11-005, Replay Attacks | Firma HMAC de requests, timestamps de validez |
| **Integraciones** | Circuit Breakers | T-UC11-031, T-UC11-032, T-UC11-033, DoS | Resilience4j, fallback a validación local + flag |
| **Criptografía** | Firmas PQC (ML-DSA-65) | T-UC11-021, T-UC11-022, T-UC11-023, T-UC11-036 | KIZUSHI WORM, LTV Archives |
| **Criptografía** | Zero-Knowledge Proofs (ZKP) | P-UC11-001, P-UC11-002 | zk-SNARKs para consentimientos |
| **Criptografía** | Distributed Locks | T-UC11-030, T-UC11-031 | Redis lock para genealogías y reconciliación |
| **Privacidad** | Publication Firewall | P-UC11-004, P-UC11-008 | Vistas SQL con masking, nunca exponer datos genéticos completos |
| **Privacidad** | Metadata Sanitization | P-UC11-010, P-UC11-026 | Nunca incluir contenido completo de consentimientos en respuestas de error |
| **ML Security** | Model Validation + Adversarial Testing | T-UC11-020 | Validación de modelos ML, testing adversarial |
| **Scheduler** | Job Authentication | T-UC11-019 | JWT + mTLS para Job Scheduler |
| **Laboratorio/WAHO/ISAG** | Laboratorio/WAHO/ISAG Invalidation | T-UC11-001, T-UC11-002, T-UC11-003 | Invalidación rápida (< 100ms) al cambiar genealogía |
| **S3** | S3 Object Lock | T-UC11-010, T-UC11-012, T-UC11-013 | WORM storage para consentimientos, datos genéticos, muestras y LTV Archives |
| **S3** | Bucket Policies | T-UC11-025 | Restricción de acceso por rol |

### 8.2. Ejemplo de Implementación: Prevención de Unsafe Certification Execution

**Nivel Base de Datos (PostgreSQL Constraint + Trigger):**

```sql
-- Trigger para prevenir ejecución de certificación sin validación
CREATE OR REPLACE FUNCTION uma.check_certificado_before_execution()
RETURNS TRIGGER AS $$
DECLARE
    v_prueba RECORD;
BEGIN
    -- Solo aplicar si el certificado está siendo emitido
    IF NEW.estado = 'Emitido' AND OLD.estado = 'PendienteFirma' THEN
        -- Verificar que existe prueba asociada
        SELECT * INTO v_prueba
        FROM uma.pruebas_dna
        WHERE id = NEW.prueba_id
        AND estado IN ('Validada', 'Certificada');
        
        IF v_prueba IS NULL THEN
            RAISE EXCEPTION 'No se puede emitir certificado sin prueba validada';
        END IF;
        
        -- Verificar que la prueba no ha sido modificada desde la última validación
        IF NEW.version <> v_prueba.version THEN
            RAISE EXCEPTION 'Prueba modificada desde la última validación';
        END IF;
    END IF;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER certificados_check_before_execution
    BEFORE UPDATE OF estado ON uma.certificados_dna
    FOR EACH ROW
    EXECUTE FUNCTION uma.check_certificado_before_execution();
```

**Nivel Aplicación (GestorCertificados):**

```typescript
// application/services/gestor-certificados.service.ts
export class GestorCertificados {
  async certificarPurezaRaza(
    pruebaId: UUID,
    command: CertificarPurezaRazaCommand,
    actor: ActorContext
  ): Promise<Result<CertificadoDNA, Error>> {
    // 1. Validar que la prueba existe
    const prueba = await this.pruebaRepo.findById(pruebaId);
    if (prueba.isFailure) {
      return Result.fail(new PruebaNoEncontradaError(pruebaId));
    }
    
    // 2. Validar permisos del actor
    const authzResult = await this.authzVal.checkPermission(
      actor.claims,
      'uma:certificado:create'
    );
    if (authzResult.isFailure) {
      return Result.fail(authzResult.error);
    }
    
    // 3. Validar estado de la prueba
    if (prueba.value.estado !== 'Validada') {
      return Result.fail(new EstadoPruebaInvalidoError(prueba.value.estado));
    }
    
    // 4. Validar integridad de la certificación
    const integrityResult = await this.validateCertificationIntegrity(command);
    if (integrityResult.isFailure) {
      return Result.fail(integrityResult.error);
    }
    
    // 5. Crear certificado en sandbox
    const resultado = await this.crearCertificadoEnSandbox(prueba.value, command);
    
    // 6. Validar certificado creado
    if (resultado.isFailure) {
      return Result.fail(resultado.error);
    }
    
    // 7. Loggear en audit trail
    await this.auditLogger.log({
      type: 'CertificadoCreado',
      pruebaId,
      certificadoId: resultado.value.id,
      actorDID: actor.did,
      timestamp: new Date(),
    });
    
    return Result.ok(resultado.value);
  }
  
  private async validateCertificationIntegrity(command: CertificarPurezaRazaCommand): Promise<Result<void, Error>> {
    // Validar checksum
    const checksumValid = await this.checksumCalculator.validate(command.reglas_waho);
    if (!checksumValid) {
      return Result.fail(new ChecksumInvalidoError());
    }
    
    // Validar cifrado de consentimiento si es crítico
    if (command.consentimiento && !command.consentimiento.esCifrado()) {
      return Result.fail(new ConsentimientoNoCifradoError());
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
| **Registro de Genealogía** | Genealogía inválida, formato incorrecto | Validación de formato, aciclicidad, existencia de padres |
| **Validación de Consistencia** | Error de validación, datos malformados | Validación de estructura, tipos, rangos |
| **Cifrado de Datos Genéticos** | Error de cifrado, clave comprometida | AES-256-GCM, KMS, key rotation |
| **Almacenamiento** | Acceso no autorizado, pérdida de datos | S3 WORM, RLS, access control |
| **Sincronización con Laboratorios** | Spoofing de Laboratorio, manipulación de respuesta | mTLS, payload signing, hash verification |
| **Reconciliación** | Inconsistencias no detectadas, manipulación | ReconciliationService con validación |
| **Aplicación de Certificación** | Ejecución maliciosa, escape de sandbox | Sandbox isolation, validación |
| **Distribución** | Manipulación de certificados, cache stale | Laboratorio/WAHO/ISAG integrity verification, invalidación rápida |
| **Cálculo de Validación** | Error de cálculo, falsificación | CalculadorWright, validación multi-nivel |
| **Detección de Endogamia** | Falsificación de resultados | Hash verification, mTLS |
| **Detección de Inconsistencia** | Falsificación de resultados | Hash verification, mTLS |
| **Asociación con Equino** | Asociación no autorizada | ReBAC, validación de relación |
| **Aplicación de Visibilidad** | Cambio no autorizado | Optimistic locking, validación de permisos |
| **Persistencia** | Error de BD, violación de constraints | Transacción ACID, rollback automático |
| **Notificación** | Spoofing de APIs regulatorias | mTLS, payload signing |
| **Exportación** | Fuga de datos en exportación | Access control, encryption in transit |
| **Revocación de Consentimiento** | Revocación no autorizada | Firma digital obligatoria, justificación |

### 9.2. Matriz de Controles por Fase

| Control | Registro | Validación | Cifrado | Almacenamiento | Sincronización | Reconciliación | Aplicación | Distribución | Validación | Detección Endogamia | Detección Inconsistencia | Asociación | Visibilidad | Persistencia | Notificación | Exportación | Revocación |
|---------|:--------:|:----------:|:-------:|:--------------:|:--------------:|:--------------:|:----------:|:------------:|:----------:|:-------------------:|:------------------------:|:----------:|:-----------:|:------------:|:------------:|:-----------:|:----------:|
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
| **Event Sourcing** | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | — | ✅ | — | — | — | ✅ |

### 9.3. Seguridad del Validador de Genealogía

```typescript
// infrastructure/adapters/validador-genealogia.adapter.ts
import { CircuitBreaker } from 'cockatiel';

export class ValidadorGenealogiaAdapter implements IValidadorGenealogia {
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
    genealogia: Genealogia
  ): Promise<Result<ValidacionResultado, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:ValidadorGenealogia`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return Result.fail(new ValidadorGenealogiaUnavailableError());
    }
    
    try {
      // 2. Intentar validación con el validador específico
      const validator = this.validators.get(genealogia.tipo);
      if (!validator) {
        return Result.fail(new TipoGenealogiaNoSoportadoError(genealogia.tipo));
      }
      
      const response = await this.circuitBreaker.execute(() =>
        validator.validar(genealogia, {
          timeout: 5000,
          maxSize: 1000,
        })
      );
      
      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero validación falló
        await this.redisClient.set(`circuit_breaker:ValidadorGenealogia`, 'CLOSED', 'EX', 60);
        return Result.fail(new ValidadorGenealogiaError(response.status));
      }
      
      // 3. Validar integridad de la respuesta
      const hashValid = this.validateResponseHash(response);
      if (!hashValid) {
        await this.auditLogger.log({
          type: 'ValidadorGenealogiaResponseHashMismatch',
          genealogiaId: genealogia.id,
          timestamp: new Date()
        });
        return Result.fail(new ValidadorGenealogiaResponseIntegrityError());
      }
      
      // 4. Validar schema de la respuesta
      const schemaValid = this.validateResponseSchema(response.data);
      if (!schemaValid) {
        await this.auditLogger.log({
          type: 'ValidadorGenealogiaResponseSchemaInvalid',
          genealogiaId: genealogia.id,
          timestamp: new Date()
        });
        return Result.fail(new ValidadorGenealogiaResponseSchemaError());
      }
      
      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:ValidadorGenealogia`, 'CLOSED', 'EX', 60);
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
      case 'reintentar-notificacion-laboratorio':
        await this.retryLaboratorioNotification(job.data);
        break;
      case 'reintentar-validacion-waho':
        await this.retryWAHOValidation(job.data);
        break;
      case 'reintentar-validacion-isag':
        await this.retryISAGValidation(job.data);
        break;
      case 'reintentar-notificacion-senasa':
        await this.retrySENASANotification(job.data);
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
| **Laboratorio DNA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **WAHO Stud Book** | HTTPS REST | API Key + mTLS | TLS 1.3 | Payload signing, Hash verification, Circuit breaker, Fallback graceful |
| **ISAG Standards** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **SENASA** | HTTPS REST | API Key + OAuth 2.0 + mTLS | TLS 1.3 | Payload signing, Nonce, Circuit breaker, Fallback graceful |
| **HL7 FHIR** | HTTPS REST + FHIR | API Key + OAuth 2.0 + mTLS | TLS 1.3 | FHIR validation, Schema verification, Circuit breaker |
| **UMA-06** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-15** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **UMA-17** | Event-driven + REST | mTLS + JWT | TLS 1.3 | Event integrity check, Optimistic locking |
| **KIZUSHI** | gRPC + REST | mTLS + JWT | TLS 1.3 | PQC signatures, LTV Archive, WORM storage |
| **Job Scheduler** | REST interno | JWT + mTLS | TLS 1.3 | Distributed locks, Authentication, Audit trail |
| **Reconciliation** | REST interno | JWT + mTLS | TLS 1.3 | Periodic execution, Validation, Audit trail |
| **ML Detection** | gRPC interno | mTLS | TLS 1.3 | Model validation, Adversarial testing |

### 11.2. Manejo de Fallos de Integración (Resiliencia como Seguridad)

```typescript
// infrastructure/adapters/laboratorio-regulatory.validator.ts
import { CircuitBreaker, FallbackPolicy } from 'cockatiel';

export class LaboratorioRegulatoryValidator implements IRegulatoryValidator {
  private circuitBreaker: CircuitBreaker;
  
  constructor(
    private readonly laboratorioClient: LaboratorioHttpClient,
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

  public async sincronizarMuestra(
    prueba: PruebaDNA
  ): Promise<Result<SincronizacionResponse, Error>> {
    // 1. Verificar estado del circuit breaker en Redis
    const cbState = await this.redisClient.get(`circuit_breaker:Laboratorio`);
    if (cbState === 'OPEN') {
      // Circuit breaker abierto, usar fallback inmediatamente
      return this.fallbackGraceful(prueba, 'Circuit breaker abierto');
    }
    
    try {
      // 2. Intentar sincronización con Laboratorio
      const response = await this.circuitBreaker.execute(() => 
        this.laboratorioClient.sincronizarMuestra(prueba, {
          timeout: 5000,
          headers: {
            'Authorization': `Bearer ${this.getAccessToken()}`,
            'X-Payload-Signature': this.signPayload(prueba),
            'X-Request-Nonce': crypto.randomUUID(),
            'X-Timestamp': new Date().toISOString(),
            'Content-Type': 'application/json'
          }
        })
      );

      if (!response.ok) {
        // Reset circuit breaker si la respuesta es válida pero sincronización falló
        await this.redisClient.set(`circuit_breaker:Laboratorio`, 'CLOSED', 'EX', 60);
        return Result.fail(new LaboratorioValidationError(response.status));
      }

      // Reset circuit breaker en éxito
      await this.redisClient.set(`circuit_breaker:Laboratorio`, 'CLOSED', 'EX', 60);
      return Result.ok(response.data);
      
    } catch (error) {
      // 3. Fallback graceful: Marcar como pendiente de verificación
      return this.fallbackGraceful(prueba, error.message);
    }
  }
  
  private async fallbackGraceful(
    prueba: PruebaDNA,
    reason: string
  ): Promise<Result<SincronizacionResponse, Error>> {
    // Loggear el fallo para auditoría
    await this.auditLogger.log({
      type: 'LaboratorioFallback',
      pruebaId: prueba.id,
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

### 12.2. Casos de Prueba Específicos para UC11 (OWASP API Security Top 10)

| ID | OWASP API Risk | Caso de Prueba UC11 | Resultado Esperado |
|----|----------------|---------------------|--------------------|
| **API1** | Broken Object Level Authorization (BOLA) | Intentar consultar genealogía de equino de otro tenant. | 403 Forbidden (RLS). |
| **API2** | Broken Authentication | Usar JWT expirado o manipulado para certificar pureza. | 401 Unauthorized. |
| **API3** | Broken Object Property Level Authorization | Enviar campo `estado: 'Revocado'` en el body de certificado. | Campo ignorado (DTO estricto). |
| **API4** | Unrestricted Resource Consumption | Flood de requests de certificación al mismo `prueba_id`. | 429 Too Many Requests (Rate Limit). |
| **API5** | Broken Function Level Authorization | Intentar ejecutar crypto-shredding con rol `uma:consentimiento:read`. | 403 Forbidden. |
| **API6** | Unrestricted Access to Sensitive Business Flows | Automatizar certificaciones para evadir validaciones. | Bloqueado por validación de prueba + rate limiting. |
| **API7** | Server Side Request Forgery (SSRF) | Inyectar URL maliciosa en `sincronizacion_laboratorio`. | Validación de allowlist de dominios. |
| **API8** | Security Misconfiguration | Acceder a endpoint de health check con detalles de BD. | 404 o respuesta genérica. |
| **API9** | Improper Inventory Management | Usar versión de API deprecada para gestionar genealogía. | 410 Gone. |
| **API10** | Unsafe Consumption of APIs | Laboratorio comprometida devuelve payload malicioso. | Validación de schema + firma de payload. |

### 12.3. Casos de Prueba Específicos de Seguridad de Identidad

| ID | Categoría | Caso de Prueba UC11 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **ID1** | Integridad de Certificación | Intentar modificar certificado después de creación. | 409 Conflict (Optimistic Locking). |
| **ID2** | Validación de Aciclicidad | Genealogía no responde por 5 intentos consecutivos. | Circuit breaker abre, fallback a validación local. |
| **ID3** | Compatibilidad de Marcadores | Intentar ejecutar certificación con marcadores inválidos. | 400 Bad Request (Sandbox rejection). |
| **ID4** | Unicidad de Consentimiento | Intentar crear dos consentimientos para el mismo equino simultáneamente. | 409 Conflict (Unicidad validada). |
| **ID5** | Secuencia de Jobs | Flood de requests para agotar cola de jobs. | Rate limiting + distributed lock. |
| **ID6** | Validación Manual | Validador humano intenta aprobar certificación inválida. | 403 Forbidden (Validación de certificación). |

### 12.4. Casos de Prueba Específicos de Seguridad de Laboratorio/WAHO/ISAG/SENASA

| ID | Categoría | Caso de Prueba UC11 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **SB1** | Laboratorio Integrity | Intentar modificar respuesta de Laboratorio. | 403 Forbidden (Hash verification). |
| **SB2** | Laboratorio Invalidation | Cambiar genealogía y verificar invalidación. | Invalidación completa en < 100ms. |
| **SB3** | Laboratorio Fallback | Simular caída de Laboratorio y verificar fallback. | Fallback a validación local activado. |
| **S3-1** | S3 WORM Integrity | Intentar modificar consentimiento en S3 WORM. | 403 Forbidden (Object Lock). |
| **S3-2** | S3 Retention | Intentar eliminar consentimiento antes de 20 años. | 403 Forbidden (Retention policy). |
| **S3-3** | S3 Fallback | Simular caída de S3 y verificar fallback. | Fallback a queue local activado. |

### 12.5. Casos de Prueba Específicos de Seguridad de ML Detection

| ID | Categoría | Caso de Prueba UC11 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **ML1** | Model Integrity | Intentar modificar modelo ML de endogamia. | 403 Forbidden (Model signing). |
| **ML2** | Adversarial Attack | Enviar datos adversariales al detector. | Detección de anomalía + alerta. |
| **ML3** | Data Poisoning | Intentar envenenar datos de entrenamiento. | Validación de datos + audit trail. |
| **ML4** | Model Extraction | Intentar extraer modelo ML. | Rate limiting + access control. |
| **ML5** | False Positive/Negative | Evaluar precisión del modelo. | Thresholds configurables + validación genetista. |

### 12.6. Casos de Prueba Específicos de Seguridad de Crypto-Shredding

| ID | Categoría | Caso de Prueba UC11 | Resultado Esperado |
|----|-----------|---------------------|--------------------|
| **CS1** | Autorización de Crypto-Shredding | Intentar ejecutar crypto-shredding sin permiso `uma:consentimiento:shred`. | 403 Forbidden. |
| **CS2** | Justificación Obligatoria | Ejecutar crypto-shredding sin justificación. | 400 Bad Request (Justificación requerida). |
| **CS3** | Estado de Consentimiento | Intentar crypto-shredding de consentimiento ya revocado. | 400 Bad Request (Estado inválido). |
| **CS4** | Crypto-Shredding Duplicado | Ejecutar crypto-shredding dos veces en paralelo. | 409 Conflict (Distributed lock). |
| **CS5** | Crypto-Shredding Parcial | Intentar crypto-shredding de solo algunos datos genéticos. | 400 Bad Request (Crypto-shredding debe ser completo). |
| **CS6** | Crypto-Shredding sin Key Rotation | Ejecutar crypto-shredding sin rotar claves. | 500 Internal Error (Key rotation requerido). |

---

## 13. Gestión de Incidentes y Respuesta

### 13.1. Playbook de Incidentes para UC11

| Escenario de Incidente | Severidad | Tiempo de Respuesta | Acciones Inmediatas | Owner |
|------------------------|-----------|---------------------|---------------------|-------|
| **Fuga de datos genéticos** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `marcadores_geneticos`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Fuga de consentimientos** | 🔴 Crítica | < 4 horas | 1. Revocar accesos a tabla `consentimientos_dna`. 2. Notificar a DPO (GDPR breach). 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Ejecución de certificación maliciosa** | 🔴 Crítica | < 1 hora | 1. Detener ejecución de certificación. 2. Auditoría de certificaciones. 3. Notificar a Legal. 4. Investigar vector de ataque. | CISO + Legal |
| **Manipulación de audit trail** | 🔴 Crítica | < 1 hora | 1. Aislar instancia de BD. 2. Restaurar desde backup inmutable. 3. Investigar vector de ataque. 4. Notificar a autoridades regulatorias si aplica. | DBA Lead + CISO |
| **Manipulación de prueba DNA** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `pruebas_dna`. 2. Auditoría de pruebas. 3. Restaurar desde backup. 4. Investigar vector de ataque. | SRE Lead + Security |
| **Compromiso de credenciales de Laboratorio/WAHO/ISAG/SENASA** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de Laboratorio/WAHO/ISAG/SENASA. 2. Revocar accesos. 3. Auditar sincronizaciones recientes. 4. Notificar a Laboratorio/WAHO/ISAG/SENASA provider. | Integration Lead + Security |
| **Compromiso de credenciales de S3** | 🟠 Alta | < 4 horas | 1. Rotar todas las credenciales de S3. 2. Revocar accesos. 3. Auditar consentimientos/datos genéticos/muestras recientes. 4. Notificar a AWS. | Integration Lead + Security |
| **Compromiso de modelos ML** | 🟠 Alta | < 4 horas | 1. Aislar modelos ML comprometidos. 2. Revertir a versión anterior. 3. Auditar detecciones recientes. 4. Investigar vector de ataque. | Data Scientist + Security |
| **Circuit breaker de Laboratorio/WAHO/ISAG/SENASA permanentemente abierto** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Reset manual del circuit breaker. 3. Ejecutar job de reconciliación. 4. Notificar a Integration Lead. | Integration Lead + SRE |
| **Job scheduler no ejecuta reintentos** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Ejecutar job manualmente. 3. Verificar distributed locks. 4. Notificar a SRE. | SRE Lead |
| **Agotamiento de storage por marcadores genéticos largos** | 🟠 Alta | < 30 min | 1. Investigar causa raíz. 2. Reset de storage. 3. Notificar a DBA Lead. 4. Auditoría de marcadores subidos. | DBA Lead + SRE |
| **Ataque DDoS a endpoint de certificación** | 🟠 Alta | < 15 min | 1. Activar WAF rules. 2. Escalar rate limiting. 3. Habilitar CAPTCHA si aplica. | SRE Lead |
| **Manipulación de coeficientes de endogamia** | 🟠 Alta | < 1 hora | 1. Revertir cambios no autorizados. 2. Auditoría de coeficientes. 3. Notificar a propietarios. 4. Investigar vector de ataque. | CISO + Data Architect |
| **Fuga de metadata de muestras DNA** | 🟠 Alta | < 4 horas | 1. Revocar accesos a tabla `muestras_dna`. 2. Notificar a DPO. 3. Rotar claves de cifrado. 4. Auditoría de accesos. | DPO + Security |
| **Manipulación de consentimiento** | 🔴 Crítica | < 1 hora | 1. Revocar accesos a tabla `consentimientos_dna`. 2. Notificar a DPO. 3. Auditoría de consentimientos. 4. Investigar vector de ataque. | DPO + Security |
| **Falsa alerta de endogamia** | 🟡 Media | < 2 horas | 1. Investigar causa raíz. 2. Ajustar umbrales/patrones ML. 3. Notificar a Genetista. 4. Auditoría de alertas. | Data Scientist + Genetista |
| **Crypto-shredding fallido** | 🔴 Crítica | < 1 hora | 1. Detener crypto-shredding. 2. Auditoría de datos genéticos. 3. Notificar a DPO. 4. Investigar vector de ataque. | Security Lead + DPO |

### 13.2. Monitoreo y Alertas de Seguridad

| Métrica de Seguridad | Umbral de Alerta | Canal de Alerta | Acción Automática |
|----------------------|------------------|-----------------|-------------------|
| **Intentos de bypass de validación de genealogía** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Fallos de validación regulatoria (Laboratorio/WAHO/ISAG/SENASA/HL7)** | > 20% en 5 min | Slack #security-alerts | Activar Circuit Breaker |
| **Modificaciones a tablas append-only** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de transacción + alerta DBA |
| **Optimistic Locking failures** | > 10 / min por genealogía | Slack #security-alerts | Rate limiting agresivo |
| **Accesos no autorizados a `consentimientos_dna`** | > 50 / min | PagerDuty (P2) | Bloqueo de IP + rotación de tokens |
| **Intentos de ejecución de certificación sin validación** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de cuenta + revisión manual |
| **Job Scheduler ejecuciones fuera de horario** | > 0 (cualquier detección) | PagerDuty (P1) | Detener job + auditoría |
| **Circuit breakers abiertos persistentes** | > 1 hora | Slack #ops-alerts | Notificar a Integration Lead |
| **Fugas de consentimientos en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Fugas de datos genéticos en logs** | > 0 (cualquier detección) | PagerDuty (P1) | Rotar claves + auditoría |
| **Certificaciones masivas no programadas** | > 1000 / hora | PagerDuty (P1) | Detener job + investigación |
| **Transiciones de estado inválidas** | > 0 (cualquier detección) | PagerDuty (P2) | Bloqueo + auditoría |
| **Manipulación de certificaciones** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + auditoría |
| **Consentimientos expirados procesados** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de procesamiento + notificar a DPO |
| **Genealogías accedidas sin autorización** | > 0 (cualquier detección) | PagerDuty (P1) | Revocar accesos + notificar a DPO |
| **Anomalías en modelos ML** | > 5% desviación | Slack #ml-alerts | Revertir modelo + auditoría |
| **Adversarial attacks detectados** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de fuente + auditoría |
| **Crypto-shredding fallidos** | > 0 (cualquier detección) | PagerDuty (P1) | Bloqueo de crypto-shredding + notificar a DPO |

---

## 14. ADRs de Seguridad

### 14.1. ADR-SEC-UC11-001: Append-Only Enforcement a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** El audit trail de decisiones de certificación de genealogía, pruebas DNA, certificados y consentimientos es crítico para compliance legal y regulatorio. Un atacante con acceso de escritura a la BD podría alterar el historial.
- **Decisión**: Implementar triggers de base de datos que prevengan explícitamente operaciones UPDATE y DELETE en tablas de auditoría (`audit_entries`, `pruebas_dna`, `certificados_dna`, `consentimientos_dna`).
- **Consecuencias**:
  - ✅ Inmutabilidad garantizada a nivel de storage.
  - ✅ Compliance con ISO 27001 A.12, SOC 2, GDPR Art. 9.
  - ⚠️ Imposibilidad de corregir errores de datos sin proceso formal de enmienda (insertar nueva fila correctiva).
  - ⚠️ Requiere permisos de DBA elevados para mantenimiento.

### 14.2. ADR-SEC-UC11-002: Optimistic Locking para Prevención de Race Conditions en CRUD+Genealogy+DNA+Certify+Prevent

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores (Veterinario, Genetista, Coordinador, Propietario) podrían intentar modificar la misma genealogía, prueba, certificado o consentimiento simultáneamente.
- **Decisión**: Implementar optimistic locking usando el campo `version` en las entidades `Genealogia`, `PruebaDNA`, `CertificadoDNA`, `ConsentimientoDNA`.
- **Consecuencias**:
  - ✅ Prevención de pérdida de actualizaciones (Lost Update Problem).
  - ✅ Mejor performance que pessimistic locking (sin bloqueos de BD).
  - ⚠️ Requiere manejo de errores y reintentos en la capa de aplicación.
  - ⚠️ Posible frustración de usuario si hay alta contención.

### 14.3. ADR-SEC-UC11-003: Mutual TLS (mTLS) para Todas las Integraciones Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de Laboratorios, WAHO, ISAG, SENASA y HL7 FHIR manejan datos sensibles y decisiones legales/éticas. La autenticación solo por API Key es insuficiente.
- **Decisión**: Requerir mTLS (certificados X.509 mutuos) para todas las comunicaciones con sistemas regulatorios externos.
- **Consecuencias**:
  - ✅ Autenticación fuerte de ambos extremos.
  - ✅ Cifrado de datos en tránsito de extremo a extremo.
  - ✅ Prevención de ataques MitM y spoofing de APIs.
  - ⚠️ Complejidad de gestión de ciclo de vida de certificados.
  - ⚠️ Requiere coordinación con entidades externas para intercambio de certificados.

### 14.4. ADR-SEC-UC11-004: Fail-Closed para Ejecución de Certificaciones, Fail-Open con Flag para Validación Regulatoria

- **Estado**: ✅ Accepted
- **Contexto:** Si la validación de certificación falla, no se puede permitir la ejecución (riesgo de seguridad). Si Laboratorio/WAHO/ISAG/SENASA no responden, se puede permitir la gestión pero marcándola como "pendiente de verificación" (riesgo operativo).
- **Decisión**: Implementar política de seguridad diferenciada: Fail-Closed para ejecución de certificaciones, Fail-Open con flagging para validación regulatoria.
- **Consecuencias**:
  - ✅ Protección de integridad máxima (no se ejecutan certificaciones sin validación).
  - ✅ Continuidad operativa (no se bloquea la gestión por caída de APIs externas).
  - ⚠️ Requiere job de reconciliación para certificaciones "pending_verification".
  - ⚠️ Complejidad de estados intermedios en el dominio.

### 14.5. ADR-SEC-UC11-005: Circuit Breakers en Redis para APIs Regulatorias

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de Laboratorios, WAHO, ISAG, SENASA, HL7 FHIR y UMA-06/15/17 pueden fallar repetidamente, causando cascading failures en el sistema.
- **Decisión**: Implementar circuit breakers con estado almacenado en Redis (TTL 60s) para Laboratorio, WAHO, ISAG, SENASA, HL7, KIZUSHI, Reconciliation y Job Scheduler.
- **Consecuencias**:
  - ✅ Prevención de cascading failures.
  - ✅ Estado compartido entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de estado si Redis cae.
  - ⚠️ Necesita fallback a estado por defecto.

### 14.6. ADR-SEC-UC11-006: Zero-Knowledge Proofs (ZKP) para Consentimientos

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos contienen información sensible de los Propietarios que no debe revelarse ni siquiera durante el procesamiento.
- **Decisión**: Implementar ZKP (zk-SNARKs) para probar que los consentimientos son válidos sin revelar su contenido.
- **Consecuencias**:
  - ✅ Privacidad de consentimientos garantizada.
  - ✅ Cumplimiento de GDPR Art. 9.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de implementación de ZKP.
  - ⚠️ Overhead de performance en generación/verificación de pruebas.
  - ⚠️ Requiere expertise en criptografía.

### 14.7. ADR-SEC-UC11-007: Cifrado de Datos Genéticos, Consentimientos y Muestras DNA

- **Estado**: ✅ Accepted
- **Contexto:** Los datos genéticos, consentimientos y muestras DNA pueden contener información propietaria que requiere protección especial.
- **Decisión**: Implementar cifrado AES-256-GCM para datos genéticos, consentimientos y muestras DNA en reposo.
- **Consecuencias**:
  - ✅ Protección de datos genéticos, consentimientos y muestras.
  - ✅ Cumplimiento de GDPR Art. 9.
  - ✅ Audit trail específico.
  - ⚠️ Complejidad de cifrado.
  - ⚠️ Overhead de performance.
  - ⚠️ Requiere key management.

### 14.8. ADR-SEC-UC11-008: Distributed Locks para Certificaciones y Reconciliación

- **Estado**: ✅ Accepted
- **Contexto:** Las operaciones de certificación y reconciliación deben ser únicas globalmente, incluso en entorno distribuido.
- **Decisión**: Implementar distributed locks en Redis con TTL de 30s para certificaciones y 1h para reconciliación para prevenir ejecución duplicada.
- **Consecuencias**:
  - ✅ Prevención de colisiones de certificación/reconciliación.
  - ✅ Coordinación entre instancias.
  - ✅ Auto-expiración con TTL.
  - ⚠️ Requiere Redis disponible.
  - ⚠️ Posible pérdida de lock si Redis cae.
  - ⚠️ Necesita monitoring de locks.

### 14.9. ADR-SEC-UC11-009: Laboratorio/WAHO/ISAG/SENASA Invalidation Rápida

- **Estado**: ✅ Accepted
- **Contexto:** Al cambiar genealogía de un equino, Laboratorio/WAHO/ISAG/SENASA debe invalidar cache rápidamente para evitar servir respuestas obsoletas.
- **Decisión**: Implementar invalidación rápida (< 100ms) en Sincronizadores con purge API.
- **Consecuencias**:
  - ✅ Performance global.
  - ✅ Mejor experiencia de usuario.
  - ✅ Reducción de carga en Laboratorio/WAHO/ISAG/SENASA.
  - ⚠️ Costo adicional de Laboratorio/WAHO/ISAG/SENASA.
  - ⚠️ Complejidad de invalidación.
  - ⚠️ Posible cache stale si invalidación falla.

### 14.10. ADR-SEC-UC11-010: Publication Firewall con Data Masking

- **Estado**: ✅ Accepted
- **Contexto:** Los perfiles públicos de genealogías no deben revelar PII sensible ni detalles de auditoría.
- **Decisión**: Crear vistas con data masking para perfiles públicos, con grants específicos.
- **Consecuencias**:
  - ✅ Privacidad de datos sensibles.
  - ✅ Cumplimiento de GDPR Art. 9.
  - ✅ Publication Firewall efectivo.
  - ⚠️ Complejidad de mantenimiento de vistas.
  - ⚠️ Requiere documentación clara de masking.
  - ⚠️ Necesita testing de vistas.

### 14.11. ADR-SEC-UC11-011: ML Model Validation + Adversarial Testing

- **Estado**: ✅ Accepted
- **Contexto:** Los modelos ML de detección de endogamia pueden ser vulnerables a adversarial attacks y data poisoning.
- **Decisión**: Implementar validación de modelos ML con testing adversarial periódico y monitoring de precisión.
- **Consecuencias**:
  - ✅ Detección de adversarial attacks.
  - ✅ Prevención de data poisoning.
  - ✅ Monitoring de precisión del modelo.
  - ⚠️ Requiere expertise en ML security.
  - ⚠️ Overhead de testing adversarial.
  - ⚠️ Necesita actualización periódica de modelos.

### 14.12. ADR-SEC-UC11-012: Crypto-Shredding con Key Rotation Automática

- **Estado**: ✅ Accepted
- **Contexto:** El derecho al olvido (GDPR Art. 17) requiere eliminación efectiva de datos genéticos cuando el propietario revoca el consentimiento.
- **Decisión**: Implementar crypto-shredding con rotación automática de claves de cifrado para datos genéticos, consentimientos y muestras DNA.
- **Consecuencias**:
  - ✅ Cumplimiento de GDPR Art. 17.
  - ✅ Eliminación efectiva de datos sensibles.
  - ✅ Audit trail de crypto-shredding.
  - ⚠️ Complejidad de key management.
  - ⚠️ Requiere validación de eliminación completa.
  - ⚠️ Necesita monitoring de crypto-shredding.

---

## 15. Riesgos Residuales Específicos

### 15.1. Registro de Riesgos Residuales

| ID | Riesgo Residual | Descripción | Probabilidad | Impacto | Score | Plan de Contingencia | Owner |
|----|-----------------|-------------|--------------|---------|-------|----------------------|-------|
| **RR-UC11-001** | **Compromiso de Credenciales de Laboratorio/WAHO/ISAG/SENASA** | Un atacante obtiene las credenciales de Laboratorio/WAHO/ISAG/SENASA y falsifica sincronizaciones. | Baja | Crítico | **8.0** | Rotación inmediata de credenciales. Auditoría de sincronizaciones recientes. Notificación a Laboratorio/WAHO/ISAG/SENASA provider. | Integration Lead + Security |
| **RR-UC11-002** | **Fallo en Triggers Append-Only** | Un bug en PostgreSQL o un admin con privilegios elevados desactiva los triggers de inmutabilidad. | Muy Baja | Crítico | **7.5** | Monitoring de cambios en schema de BD. Alertas de actividad de superusuarios. Backups inmutables en S3 WORM. | DBA Lead + SRE |
| **RR-UC11-003** | **Race Condition en Certificación Concurrente** | Múltiples actores modifican la misma genealogía/prueba/certificado/consentimiento simultáneamente causando conflictos frecuentes. | Media | Medio | **6.0** | Rate limiting por genealogía. Retry automático con backoff. Notificación al usuario. | Architect |
| **RR-UC11-004** | **Fuga de Consentimientos por Error de Configuración** | Un error de configuración expone consentimientos sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC11-005** | **Fuga de Datos Genéticos por Error de Configuración** | Un error de configuración expone datos genéticos sin cifrar. | Baja | Crítico | **8.0** | Configuration management automatizado. Auditar configuración de cifrado. Alertas de accesos no autorizados. | Security Lead + DevOps |
| **RR-UC11-006** | **Secuencia de Certificaciones Manipulada** | Un atacante con acceso a Redis manipula la secuencia de certificaciones para generar colisiones. | Muy Baja | Alto | **7.0** | Monitoring de secuencias. Alertas de cambios no autorizados. Backup de secuencias. | SRE Lead + Security |
| **RR-UC11-007** | **Job de Reintento No Ejecutado** | El job scheduler no ejecuta el reintento de notificación, dejando al usuario sin notificación válida. | Media | Medio | **6.0** | Monitoring de jobs. Alertas de jobs no ejecutados. Fallback manual. | SRE Lead |
| **RR-UC11-008** | **Certificación Maliciosa Ejecutada** | Un Genetista sube una certificación maliciosa que escapa del sandbox. | Muy Baja | Crítico | **7.5** | Sandbox isolation estricto. Validación de sintaxis y seguridad. Auditoría de certificaciones ejecutadas. | Security Lead + Data Architect |
| **RR-UC11-009** | **Laboratorio/WAHO/ISAG/SENASA API Cambia Sin Aviso** | El Laboratorio/WAHO/ISAG/SENASA cambia su API sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC11-010** | **HL7 FHIR API Cambia Sin Aviso** | El HL7 FHIR cambia su API sin notificar, rompiendo la integración. | Media | Alto | **8.0** | Versioned integration. Monitoring de cambios. Partnership agreements. | Integration Lead |
| **RR-UC11-011** | **ZKP Implementation Bug** | Un bug en la implementación de ZKP permite revelar consentimientos. | Muy Baja | Crítico | **7.0** | Auditoría de código ZKP. Testing exhaustivo. Fallback a encryption tradicional. | Crypto Lead + Security |
| **RR-UC11-012** | **Manipulación de Visibilidad por Actor Malicioso** | Un actor malicioso modifica la visibilidad de genealogías para alterar el acceso. | Baja | Alto | **7.5** | Audit trail inmutable. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |
| **RR-UC11-013** | **Fuga de Certificaciones** | Un atacante accede a certificaciones cifradas y las descifra. | Baja | Medio | **6.5** | Cifrado fuerte (AES-256-GCM). Access control estricto. Auditoría de accesos. | Security Lead |
| **RR-UC11-014** | **Crypto-Shredding Ejecutado Sin Autorización** | Un actor ejecuta crypto-shredding sin los permisos adecuados. | Baja | Crítico | **7.5** | Validación estricta de permisos. Justificación obligatoria. Audit trail completo. | Security Lead + Legal |
| **RR-UC11-015** | **Certificado Corrupto Tras Fallo** | Un certificado se corrompe durante un fallo, imposibilitando el recovery. | Muy Baja | Alto | **6.0** | Validation de integridad de certificados. Backup de certificados. Recovery manual. | SRE Lead + DBA |
| **RR-UC11-016** | **Modelo ML de Endogamia Envenenado** | Un atacante envenena el modelo ML con datos adversariales. | Baja | Alto | **7.5** | Validación de datos de entrenamiento. Monitoring de precisión. Revertir a versión anterior. | Data Scientist + Security |
| **RR-UC11-017** | **Falsos Positivos en Detección de Endogamia** | El modelo ML genera demasiadas alertas falsas. | Media | Medio | **6.0** | Ajuste de umbrales. Validación genetista. Feedback loop. | Data Scientist + Genetista |
| **RR-UC11-018** | **Coeficientes de Endogamia Manipulados** | Un atacante modifica los coeficientes de endogamia para permitir valores incorrectos. | Baja | Alto | **7.5** | Audit trail de cambios en coeficientes. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |
| **RR-UC11-019** | **Configuraciones de Umbrales Manipuladas** | Un atacante modifica las configuraciones de umbrales para suprimir alertas. | Baja | Alto | **7.5** | Audit trail de cambios en umbrales. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |
| **RR-UC11-020** | **Paneles ISAG Manipulados** | Un atacante modifica los paneles ISAG para generar validaciones falsas. | Baja | Alto | **7.5** | Audit trail de cambios en paneles. Validación de cambios. Alertas de modificaciones sospechosas. | Security Lead + Data Architect |

---

## 16. Referencias Cruzadas

### 16.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | Requisitos de seguridad (RS-UC11-XXX) |
| `06_API_Contract_OpenAPI.md` (UMA-11) | OWASP API Security Top 10 mapping |
| `08_SHUGO_Authorization_Matrix.md` | Controles de AuthN/AuthZ |
| `09_Modern_Artifacts.md` (UMA-11) | Data Flow Diagrams para LINDDUN |
| `10_UC_Specific_Data_Model.md` (UMA-11) | Append-only tables, RLS, triggers, optimistic locking, cifrado consentimientos/datos genéticos/muestras, circuit breakers |

### 16.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Security_Threat_Model.md` | Threat Model global de HAYATE |
| `09_Cryptographic_Standards.md` | Algoritmos PQC, LTV, ZKP |
| `10_Privacy_Framework.md` | **Crítico**: GDPR Art. 9, Consentimiento protection |
| `11_Privacy_Framework.md` | Marco de privacidad global |
| `Compliance_Framework.md` | Marco regulatorio (Laboratorio, WAHO, ISAG, SENASA, GDPR Art. 9) |

### 16.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **STRIDE** | Microsoft | https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats | Análisis de amenazas |
| **LINDDUN** | KU Leuven | https://linddun.org/ | Análisis de privacidad |
| **DREAD** | Microsoft | https://learn.microsoft.com/en-us/previous-versions/tn-archive/cc163292(v=msdn.10) | Priorización de riesgos |
| **OWASP API Security Top 10** | OWASP | https://owasp.org/API-Security/ | Vulnerabilidades de API |
| **NIST SP 800-30** | NIST | https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final | Risk Assessment |
| **ISO 27005** | ISO | https://www.iso.org/standard/75281.html | Information Security Risk Management |
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 17** | UE | https://gdpr.eu/article-17/ | Derecho al olvido |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Seguridad de identidad descentralizada |

---

## 17. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial del análisis de amenazas con STRIDE (42 amenazas), OWASP API Security Top 10 (14 amenazas), LINDDUN (14 amenazas), DREAD (scoring), controles de mitigación (Append-Only, Optimistic Locking, mTLS, Circuit Breakers, ZKP, AES-256-GCM, PQC, Laboratorio/WAHO/ISAG/SENASA Invalidation), estrategia de pentesting API + identidad + Laboratorio/WAHO/ISAG/SENASA + crypto-shredding + ML, gestión de incidentes de identidad/Laboratorio/WAHO/ISAG/SENASA/crypto-shredding/ML, 12 ADRs de seguridad y 20 riesgos residuales |

---

## 18. Anexos

- **Anexo A:** Threat Model Diagram (Microsoft TMT format)
- **Anexo B:** STRIDE Analysis Spreadsheet (completo)
- **Anexo C:** OWASP API Security Top 10 Analysis
- **Anexo D:** LINDDUN Privacy Impact Assessment (PIA)
- **Anexo E:** DREAD Scoring Matrix
- **Anexo F:** OWASP API Security Checklist for UC11
- **Anexo G:** Identity Security Checklist
- **Anexo H:** Laboratorio/WAHO/ISAG/SENASA Security Checklist
- **Anexo I:** Crypto-Shredding Security Checklist
- **Anexo J:** ML Security Checklist
- **Anexo K:** Incident Response Playbook (PDF)
- **Anexo L:** Append-Only Triggers SQL Scripts
- **Anexo M:** Optimistic Locking Implementation Guide
- **Anexo N:** mTLS Configuration Guide for Regulatory APIs
- **Anexo O:** Circuit Breaker Configuration Guide
- **Anexo P:** ZKP Implementation Guide for Consentimientos
- **Anexo Q:** AES-256-GCM Encryption Guide
- **Anexo R:** PQC Implementation Guide
- **Anexo S:** Laboratorio/WAHO/ISAG/SENASA Invalidation Guide
- **Anexo T:** S3 WORM Configuration Guide
- **Anexo U:** Distributed Locks Implementation Guide
- **Anexo V:** Publication Firewall SQL Views
- **Anexo W:** Metadata Sanitization Guide
- **Anexo X:** ML Model Validation Guide
- **Anexo Y:** Adversarial Testing Guide
- **Anexo Z:** Crypto-Shredding Implementation Guide
- **Anexo AA:** Key Rotation Guide
- **Anexo AB:** STRIDE Methodology Guide (Microsoft)
- **Anexo AC:** LINDDUN Methodology Guide (KU Leuven)
- **Anexo AD:** OWASP API Security Top 10 Documentation
- **Anexo AE:** HL7 FHIR R4 Genomics Security Guide
- **Anexo AF:** ISAG 2023 Panel Specification
- **Anexo AG:** WAHO Stud Book Rules
- **Anexo AH:** SENASA Resolución 211/2019 - Certificación de DNA
- **Anexo AI:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo AJ:** GDPR Art. 9 - Protección de Datos Genéticos
- **Anexo AK:** GDPR Art. 7 - Consentimiento
- **Anexo AL:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo AM:** GDPR Art. 17 - Derecho al Olvido
- **Anexo AN:** GDPR Art. 20 - Derecho a la Portabilidad
- **Anexo AO:** W3C DID Core Security Considerations
- **Anexo AP:** Lista de Laboratorios DNA Oficiales
- **Anexo AQ:** Lista de WAHO Stud Book Officials
- **Anexo AR:** Lista de ISAG Standards
- **Anexo AS:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo AT:** Lista de Umbrales Configurables para Alertas de Endogamia
- **Anexo AU:** Lista de Paneles ISAG Soportados
- **Anexo AV:** Procedimiento de Rotación de Claves de Cifrado
- **Anexo AW:** Procedimiento de Auditoría de Certificaciones
- **Anexo AX:** Procedimiento de Recovery de Certificados
- **Anexo AY:** Procedimiento de Notificación de Breach de Consentimientos
- **Anexo AZ:** Procedimiento de Notificación de Breach de Datos Genéticos
- **Anexo BA:** Procedimiento de Validación de Modelos ML
- **Anexo BB:** Procedimiento de Testing Adversarial de Modelos ML
- **Anexo BC:** Procedimiento de Crypto-Shredding
- **Anexo BD:** Procedimiento de Key Rotation

---

<div align="center">
<i>馬 — "Caballo" — Seguridad, integridad de genealogía, protección de datos genéticos y compliance ético como pilares del procesamiento de gestión de genealogía y certificación genética en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🛡️ Este documento contiene el análisis de amenazas de seguridad del UC UMA-11. Acceso obligatorio para CISO, Security Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores.</i>
</div>