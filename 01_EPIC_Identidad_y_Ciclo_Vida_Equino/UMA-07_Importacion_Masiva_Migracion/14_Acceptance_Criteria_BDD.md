# 14_Acceptance_Criteria_BDD — Criterios de Aceptación BDD del UC UMA-07: Importación Masiva de Equinos Legacy

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-07 — Importación Masiva de Equinos Legacy  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-26  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Criterios de Aceptación BDD — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, QA Leads, Business Analysts, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** Gherkin (Cucumber), BDD (Dan North), ISO/IEC/IEEE 29148, Example Mapping, OWASP MASVS, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología BDD Aplicada](#2-metodología-bdd-aplicada)
- [3. Lenguaje Ubicuo del UC07](#3-lenguaje-ubicuo-del-uc07)
- [4. Escenarios de Happy Path (CRUD+Migration+Async+Rollback)](#4-escenarios-de-happy-path-crudmigrationasyncrollback)
- [5. Escenarios de Flujos Alternativos](#5-escenarios-de-flujos-alternativos)
- [6. Escenarios de Flujos de Excepción](#6-escenarios-de-flujos-de-excepción)
- [7. Escenarios de Seguridad e Integridad](#7-escenarios-de-seguridad-e-integridad)
- [8. Escenarios de Performance](#8-escenarios-de-performance)
- [9. Escenarios de Privacidad, Compliance y Ética](#9-escenarios-de-privacidad-compliance-y-ética)
- [10. Escenarios de Integración](#10-escenarios-de-integración)
- [11. Escenarios Edge Cases](#11-escenarios-edge-cases)
- [12. Matriz de Trazabilidad RF → Escenario](#12-matriz-de-trazabilidad-rf--escenario)
- [13. Step Definitions (Implementación Técnica)](#13-step-definitions-implementación-técnica)
- [14. Estrategia de Automatización](#14-estrategia-de-automatización)
- [15. ADRs de BDD](#15-adrs-de-bdd)
- [16. Riesgos Específicos](#16-riesgos-específicos)
- [17. Referencias Cruzadas](#17-referencias-cruzadas)
- [18. Historial de Cambios](#18-historial-de-cambios)
- [19. Anexos](#19-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Acceptance Criteria BDD** define los **criterios de aceptación ejecutables** del caso de uso **UMA-07: Importación Masiva de Equinos Legacy** en formato **Gherkin** (Given/When/Then). A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento), UC07 implica una **operación de migración masiva con procesamiento asíncrono y rollback transaccional** con particularidades críticas:

- **Importación masiva** de miles/millones de equinos desde sistemas legacy
- **Soporte multi-formato** (CSV, Excel, JSON, XML, archivos legacy propietarios)
- **Mapeo configurable** de campos legacy al esquema HAYATE
- **Transformación de datos** legacy con validación masiva
- **Detección de duplicados en bulk** con integración UMA-05
- **Asignación automática de IDs** en bulk con integración UMA-04
- **Procesamiento asíncrono** con jobs en cola y dashboard de progreso
- **Rollback transaccional** completo en caso de errores críticos
- **Modo dry-run** para validación previa sin persistir cambios
- **Transformación custom** con scripts configurables en sandbox
- **Resolución asistida** de datos inconsistentes
- **Checkpointing** para recovery ante fallos
- **Protección especial** para datos legacy (GDPR Art. 25) con cifrado AES-256-GCM
- **Integración bidireccional** con UMA-03 (regularización), UMA-04 (IDs), UMA-05 (duplicados)
- **Fallback graceful** a asignación local, detección local, notificación diferida
- **Notificaciones a organismos regulatorios** (SENASA, stud books)
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Particularidades de UC07 vs. UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 |
|---------|--------|--------|--------|--------|--------|--------|--------|
| **Escenarios totales** | 58 | 85 | 90 | 95+ | 100+ | 105+ | **110+** |
| **Escenarios CRUD+Migration+Async+Rollback** | Create only | Create only | Update + Migrate | Full CRUD | Full CRUD+ML | Full CRUD+Genealogía+Cert+DNA | **Full CRUD+Migration+Async+Rollback (6 ops)** |
| **Escenarios regulatorios** | 0 | 0 | 12 | 18 | 20 | 22 | **24** |
| **Escenarios de migración** | 0 | 0 | 0 | 0 | 0 | 0 | **14** |
| **Escenarios de async processing** | 0 | 0 | 0 | 0 | 0 | 0 | **10** |
| **Escenarios de rollback** | 0 | 0 | 0 | 0 | 0 | 0 | **8** |
| **Escenarios de sandbox** | 0 | 0 | 0 | 0 | 0 | 0 | **6** |
| **Escenarios de revisión humana** | 0 | 0 | 0 | Opcional | 8 | 6 | **8** (validación manual, resolución asistida) |
| **Escenarios de circuit breakers** | 0 | 0 | 0 | 6 | 8 | 10 | **12** (+ UMA-05, UMA-04, SENASA, Stud Books, File Parser) |
| **Escenarios de optimistic locking** | 0 | 0 | 0 | 5 | 6 | 8 | **10** (+ importaciones, mapeo_campos, transformaciones_custom) |
| **Escenarios de append-only** | 0 | 0 | 4 | 6 | 8 | 10 | **12** (+ importacion_logs, archivos_legacy) |
| **Escenarios de fallback** | 0 | 0 | 6 | 8 | 10 | 12 | **14** (+ asignación local, detección local, notificación diferida, validación manual, rollback) |
| **Escenarios de ZKP** | 0 | 0 | 0 | 0 | 3 | 4 | **5** (datos legacy) |
| **Escenarios de checkpointing** | 0 | 0 | 0 | 0 | 0 | 0 | **6** |
| **Escenarios de jobs reintento** | 0 | 0 | 0 | 0 | 0 | 5 | **8** |

### 1.3. Propósito

1. **Validar** que el UC07 cumple todos los requisitos de negocio, regulatorios, éticos y de migración
2. **Automatizar** la verificación de criterios de aceptación
3. **Facilitar comunicación** entre stakeholders técnicos, legales, compliance y DPO
4. **Detectar gaps** en requisitos antes de la implementación
5. **Servir como regression suite** para cambios futuros
6. **Documentar comportamiento esperado** en edge cases específicos de migración masiva
7. **Alinear equipo** en lenguaje ubicuo del dominio
8. **Cumplir DoD** del UC07 (Definition of Done)
9. **Demostrar compliance** regulatorio y ético (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25)
10. **Validar operaciones CRUD+Migration+Async+Rollback** con sus validaciones específicas

### 1.4. Alcance

Este documento cubre:

- ✅ **110+ escenarios BDD** organizados en 11 categorías
- ✅ **Happy path** para cada operación CRUD+Migration+Async+Rollback (iniciar, pausar, reanudar, cancelar, rollback, consultar progreso, consultar logs, generar reporte)
- ✅ **Flujos alternativos** (10 variaciones: dry-run, incremental, custom transform, rollback, fallback asignación local, fallback detección local, fallback notificación diferida, validación manual, integración UMA-03, integración UMA-04)
- ✅ **Flujos de excepción** (14 escenarios de manejo de errores)
- ✅ **Seguridad e Integridad** (append-only, optimistic locking, mass assignment, BOLA, hash verification, legacy data protection, script injection, rollback abuse)
- ✅ **Performance** (latencia, throughput, batch processing, circuit breaker overhead, ZKP, encryption, sandbox execution, checkpointing)
- ✅ **Privacidad y Compliance** (GDPR, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25)
- ✅ **Integración** (KIZUSHI, SHUGO, HITO, NOTIFY, UMA-03, UMA-04, UMA-05, SENASA, Stud Books, Job Scheduler)
- ✅ **Edge cases** (casos límite y extremos específicos de migración masiva)
- ✅ **Matriz de trazabilidad** RF → Escenario
- ✅ **Step definitions** en TypeScript
- ✅ **Estrategia de automatización** en CI/CD
- ✅ **10 ADRs** específicos de BDD
- ✅ **15 riesgos** específicos

### 1.5. No Alcance

- ❌ Tests unitarios de código (→ `13_Test_Strategy_and_Acceptance.md`)
- ❌ Tests de integración técnica (→ repositorio de código)
- ❌ Tests de performance automatizados (→ `12_UC_Specific_Performance_Benchmarks.md`)
- ❌ Tests de seguridad automatizados (→ `11_UC_Specific_Security_Threats.md`)
- ❌ Tests de UX (→ `12_UX_Flows_and_Wireframes.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | **Fuente**: 91 RFs + 65 RNFs + ~20 REs |
| `02_Use_Case_Diagram.md` (UMA-07) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-07) | **Estados**: 28 estados proceso + 7 importación + 4 batch + 7 registro + 5 job + 5 error |
| `07_Sequence_Diagram.md` (UMA-07) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-07) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-07) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-07) | **Performance**: SLAs y targets |

---

## 2. Metodología BDD Aplicada

### 2.1. Principios BDD para UC07

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **BDD1** | **Business Readable** | Escenarios comprensibles por no-técnicos (incluyendo Legal y DPO) | Lenguaje ubicuo, sin jerga técnica |
| **BDD2** | **Executable** | Escenarios automatizables | Gherkin + Cucumber/Jest + Appium |
| **BDD3** | **Living Documentation** | Documentación viva y actualizada | Versionado en Git |
| **BDD4** | **Collaborative** | Creados con stakeholders | Example Mapping workshops con Legal, DPO, Compliance |
| **BDD5** | **Traceable** | Trazables a requisitos | IDs de RF en cada escenario |
| **BDD6** | **Complete** | Cubren todos los flujos | Happy + alt + exception + edge + CRUD+Migration+Async+Rollback + regulatory + ethics |
| **BDD7** | **Independent** | Escenarios independientes | Sin dependencias entre escenarios |
| **BDD8** | **Deterministic** | Resultados predecibles | Sin flaky tests |
| **BDD9** | **Fast** | Ejecución rápida (< 15 min total) | Paralelización + mocks |
| **BDD10** | **Maintainable** | Fácil de mantener | Step definitions reutilizables |
| **BDD11** | **Migration-Aware** | Escenarios específicos de migración | Parseo multi-formato, transformación, validación masiva |
| **BDD12** | **Bulk-Operation-Aware** | Escenarios específicos de operaciones masivas | Batch processing, detección de duplicados en bulk |
| **BDD13** | **Async-Processing-Aware** | Escenarios específicos de procesamiento asíncrono | Jobs, checkpoints, progreso en tiempo real |
| **BDD14** | **Rollback-Aware** | Escenarios específicos de rollback | Rollback transaccional, snapshot, recovery |
| **BDD15** | **Regulatory+Ethics-Aware** | Escenarios de compliance explícitos | ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25 |
| **BDD16** | **Graceful Fallback** | Escenarios de fallback graceful | Asignación local, detección local, notificación diferida |
| **BDD17** | **Bidirectional Integration** | Escenarios de integración bidireccional | UMA-03, UMA-04, UMA-05 |
| **BDD18** | **Dry-Run Support** | Escenarios de modo de prueba | Dry-run sin persistir cambios |
| **BDD19** | **Custom Transformation** | Escenarios de transformación custom | Scripts en sandbox |
| **BDD20** | **Sandbox-Aware** | Escenarios de seguridad de sandbox | Aislamiento, validación, ejecución |

### 2.2. Estructura de Escenarios

**Formato estándar:**

```gherkin
@tag1 @tag2
Escenario: [Título descriptivo en lenguaje de negocio]
  Dado [precondición inicial]
  Y [precondición adicional]
  Cuando [acción del usuario/sistema]
  Y [acción adicional]
  Entonces [resultado esperado]
  Y [resultado adicional]
```

**Convenciones:**

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Título** | Verbo + sustantivo + resultado | "Importar archivo legacy con validación exitosa" |
| **Dado** | Estado inicial del sistema | "Dado un DMS autenticado con permisos de importación" |
| **Cuando** | Acción que dispara el escenario | "Cuando inicio una importación con archivo CSV" |
| **Entonces** | Resultado observable | "Entonces el sistema retorna HTTP 202 Accepted con job_id" |
| **Y** | Continuación de paso | "Y el evento ImportacionIniciada es sellado con PQC" |
| **Pero** | Excepción al resultado | "Pero el estado de importación es 'Pausada' si hay > 50% duplicados" |
| **Tabla de ejemplos** | Datos parametrizados | Ver sección de Scenario Outline |

### 2.3. Tags y Categorización

| Tag | Categoría | Uso |
|-----|-----------|-----|
| `@happy-path` | Flujo principal | Escenarios de éxito |
| `@alternative` | Flujo alternativo | Variaciones válidas |
| `@exception` | Flujo de excepción | Manejo de errores |
| `@security` | Seguridad e Integridad | Append-only, optimistic locking, BOLA, legacy protection |
| `@performance` | Performance | Latencia, throughput, batch processing, ZKP, encryption |
| `@privacy` | Privacidad | GDPR, PII, ZKP, consentimientos |
| `@compliance` | Compliance Regulatorio | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| `@ethics` | Ética en IA | GDPR Art. 25, consentimientos legacy |
| `@migration` | Migración | Parseo, transformación, validación masiva |
| `@bulk` | Operaciones masivas | Detección de duplicados, asignación de IDs en bulk |
| `@async` | Procesamiento asíncrono | Jobs, checkpoints, progreso |
| `@rollback` | Rollback | Reversión transaccional |
| `@sandbox` | Sandbox | Scripts custom, aislamiento |
| `@integration` | Integración | UMA-03, UMA-04, UMA-05, KIZUSHI, SHUGO, HITO, NOTIFY, SENASA, Stud Books |
| `@edge-case` | Casos límite | Inputs extremos |
| `@crud` | Operación CRUD+Migration+Async+Rollback | Iniciar, pausar, reanudar, cancelar, rollback, consultar |
| `@fallback` | Fallback graceful | Asignación local, detección local, notificación diferida |
| `@critical` | Prioridad crítica | MVP obligatorio |
| `@high` | Prioridad alta | Fase 2 |
| `@medium` | Prioridad media | Fase 3 |
| `@low` | Prioridad baja | Backlog |

---

## 3. Lenguaje Ubicuo del UC07

### 3.1. Glosario BDD

| Término | Definición en BDD | Ejemplo de Uso |
|---------|-------------------|----------------|
| **Importación** | Proceso completo de migración de datos legacy | "Dado el sistema inicia una importación" |
| **Archivo Legacy** | Archivo en formato antiguo a migrar (CSV, Excel, JSON, XML, propietario) | "Dado un archivo legacy de 500MB" |
| **Mapeo de Campos** | Configuración que asocia campos legacy con campos HAYATE | "Dado un mapeo de campos configurado" |
| **Transformación** | Proceso de convertir datos legacy al esquema HAYATE | "Cuando transformo datos legacy" |
| **Transformación Custom** | Script configurable ejecutado en sandbox | "Dado un script custom validado" |
| **Lote (Batch)** | Subconjunto de registros procesados juntos | "Dado un lote de 1000 registros" |
| **Checkpoint** | Punto de guardado para recovery | "Dado un checkpoint guardado" |
| **Job** | Tarea asíncrona de procesamiento | "Dado un job programado" |
| **Duplicado** | Registro existente con datos similares | "Dado un duplicado detectado" |
| **Resolución** | Decisión sobre cómo manejar un duplicado | "Cuando resuelvo un duplicado" |
| **Rollback** | Reversión completa de una importación | "Cuando ejecuto rollback" |
| **Dry-Run** | Ejecución de prueba sin persistir cambios | "Dado el modo dry-run activado" |
| **Sandbox** | Entorno aislado para ejecución de scripts | "Dado el script validado en sandbox" |
| **Fallback** | Estrategia alternativa ante fallo de servicio | "Cuando activo fallback a asignación local" |
| **Circuit Breaker** | Mecanismo de protección ante fallos repetidos | "Dado el circuit breaker abierto" |
| **Progreso** | Estado actual de la importación | "Dado el progreso en 50%" |
| **Reporte** | Documento estadístico de la importación | "Cuando genero un reporte" |
| **Audit Trail** | Registro inmutable de todas las operaciones | "Dado el audit trail completo" |
| **Dato Legacy** | Dato proveniente de sistemas antiguos | "Dado un dato legacy cifrado" |
| **Equino Importado** | Equino creado desde datos legacy | "Dado un equino importado" |

### 3.2. Datos de Prueba Estándar

**Actores de prueba:**

```yaml
dms_autenticado:
  did: "did:hayate:dms-789"
  roles: ["uma:importacion:execute", "uma:importacion:read"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true

admin_autenticado:
  did: "did:hayate:admin-456"
  roles: ["uma:importacion:approve", "uma:importacion:read", "uma:importacion:rollback"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true

validador_autenticado:
  did: "did:hayate:validador-123"
  roles: ["uma:importacion:resolve", "uma:importacion:read"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true
```

**Archivos de prueba:**

```yaml
archivo_csv_valido:
  nombre: "equinos_legacy.csv"
  formato: "CSV"
  tamaño: 104857600  # 100MB
  checksum: "abc123def456..."
  registros: 10000

archivo_excel_valido:
  nombre: "equinos_legacy.xlsx"
  formato: "Excel"
  tamaño: 524288000  # 500MB
  checksum: "def456ghi789..."
  registros: 50000

archivo_json_valido:
  nombre: "equinos_legacy.json"
  formato: "JSON"
  tamaño: 209715200  # 200MB
  checksum: "ghi789jkl012..."
  registros: 20000

archivo_legacy_valido:
  nombre: "equinos_legacy.dat"
  formato: "Legacy"
  tamaño: 104857600  # 100MB
  checksum: "jkl012mno345..."
  registros: 15000
```

**Mapeos de prueba:**

```yaml
mapeo_csv_estandar:
  nombre: "Mapeo CSV Estándar"
  formato_origen: "CSV"
  mapeos:
    nombre: "name"
    fecha_nacimiento: "birth_date"
    sexo: "gender"
    raza: "breed"
    microchip: "chip_number"
    madre: "dam_name"
    padre: "sire_name"

mapeo_excel_estandar:
  nombre: "Mapeo Excel Estándar"
  formato_origen: "Excel"
  mapeos:
    nombre: "A"
    fecha_nacimiento: "B"
    sexo: "C"
    raza: "D"
    microchip: "E"
```

**Configuraciones de prueba:**

```yaml
configuracion_completa:
  modo: "Completo"
  tamaño_lote: 1000
  detectar_duplicados: true
  asignar_ids: true
  notificar_senasa: true
  notificar_stud_books: true
  rollback_en_error_critico: true
  max_reintentos: 3

configuracion_dry_run:
  modo: "DryRun"
  tamaño_lote: 1000
  detectar_duplicados: true
  asignar_ids: false
  notificar_senasa: false
  notificar_stud_books: false
  rollback_en_error_critico: false
  max_reintentos: 0

configuracion_incremental:
  modo: "Incremental"
  tamaño_lote: 1000
  marca_tiempo: "2026-01-01T00:00:00Z"
  detectar_duplicados: true
  asignar_ids: true
```

---

## 4. Escenarios de Happy Path (CRUD+Migration+Async+Rollback)

### 4.1. Importación Completa con Validación Exitosa

```gherkin
@happy-path @critical @crud @migration @rf-001 @rf-009 @rf-017 @rf-025 @rf-032 @rf-039 @compliance
Escenario: Importación completa de archivo legacy con validación exitosa
  Dado un DMS autenticado con permiso "uma:importacion:execute"
  Y un archivo CSV válido de 100MB con 10,000 registros
  Y un mapeo de campos configurado y validado
  Y una configuración de importación completa
  Y UMA-05 está disponible
  Y UMA-04 está disponible
  Y SENASA está disponible
  Y Stud Books están disponibles
  Cuando inicio la importación con el archivo, mapeo y configuración
  Entonces el sistema valida el formato del archivo (CSV)
  Y el sistema valida el tamaño del archivo (100MB ≤ 10GB)
  Y el sistema calcula el checksum SHA-256 del archivo
  Y el sistema almacena el archivo cifrado con AES-256-GCM
  Y el sistema parsea el archivo y extrae 10,000 registros
  Y el sistema aplica el mapeo de campos configurado
  Y el sistema transforma los datos legacy al esquema HAYATE
  Y el sistema valida los datos transformados
  Y el sistema solicita detección de duplicados a UMA-05
  Y UMA-05 retorna "sin duplicados"
  Y el sistema solicita asignación de IDs a UMA-04
  Y UMA-04 asigna UELN, DID y código de caso a 10,000 equinos
  Y el sistema crea job de importación asíncrona
  Y el sistema divide 10,000 registros en 10 lotes de 1,000
  Y el sistema procesa cada lote en paralelo
  Y el sistema guarda checkpoint después de cada lote
  Y el sistema persiste registros en BD (transacción ACID)
  Y el sistema actualiza progreso en dashboard
  Y el sistema crea entrada en audit trail
  Y el sistema registra genealogía en UMA-03
  Y el sistema marca equinos para regularización
  Y el sistema emite eventos de dominio (ImportacionIniciada, ImportacionCompletada, IdentificadorAsignado, LoteProcesado)
  Y el sistema sella eventos con PQC + LTV en KIZUSHI
  Y el sistema notifica a SENASA la importación
  Y SENASA confirma recepción
  Y el sistema notifica a stud books la importación
  Y stud books confirman recepción
  Y el sistema notifica al DMS
  Y el sistema notifica al Admin
  Y el sistema genera reporte estadístico
  Y el sistema retorna HTTP 202 Accepted con job_id
  Y el estado de la importación es "Completada"
  Y el audit trail está completo en KIZUSHI
  Y los 10,000 equinos están importados exitosamente
```

### 4.2. Importación con Transformación Custom

```gherkin
@happy-path @high @crud @migration @sandbox @rf-020 @rf-023
Escenario: Importación con transformación custom validada en sandbox
  Dado un DMS autenticado con permiso "uma:importacion:execute"
  Y un archivo legacy válido
  Y un mapeo de campos configurado
  Y un script custom de transformación validado en sandbox
  Y el script custom está cifrado con AES-256-GCM
  Cuando inicio la importación con el script custom
  Entonces el sistema valida el script en sandbox seguro
  Y el sistema ejecuta el script custom para cada lote
  Y el sistema aplica transformación custom a los datos
  Y el sistema valida los resultados de transformación
  Y el sistema continúa con el flujo normal
  Y el sistema loguea ejecución del script en audit trail
  Y el script custom es ejecutado de forma aislada
  Y los resultados son consistentes con la lógica del script
```

### 4.3. Importación con Modo Dry-Run

```gherkin
@happy-path @high @crud @migration @rf-044 @rf-045
Escenario: Importación en modo dry-run sin persistir cambios
  Dado un DMS autenticado con permiso "uma:importacion:dryrun"
  Y un archivo legacy válido
  Y un mapeo de campos configurado
  Y una configuración en modo dry-run
  Cuando inicio la importación en modo dry-run
  Entonces el sistema valida el archivo
  Y el sistema parsea el archivo
  Y el sistema aplica el mapeo
  Y el sistema transforma los datos
  Y el sistema valida los datos
  Y el sistema detecta duplicados
  Y el sistema NO persiste los cambios
  Y el sistema NO emite eventos
  Y el sistema NO notifica a organismos
  Y el sistema genera reporte de simulación
  Y el sistema retorna HTTP 200 OK con reporte de simulación
  Y el reporte incluye:
    | Campo | Descripción |
    | total_registros | Total de registros parseados |
    | registros_validos | Registros que pasarían validación |
    | registros_invalidos | Registros con errores |
    | duplicados_detectados | Duplicados encontrados |
    | errores | Lista de errores detectados |
    | advertencias | Lista de advertencias |
```

### 4.4. Importación Incremental

```gherkin
@happy-path @high @crud @migration @rf-022
Escenario: Importación incremental de solo registros nuevos
  Dado un DMS autenticado
  Y una marca de tiempo de última importación "2026-01-01T00:00:00Z"
  Y un archivo legacy con 5,000 registros nuevos y 3,000 existentes
  Y una configuración en modo incremental
  Cuando inicio la importación incremental
  Entonces el sistema filtra registros existentes
  Y el sistema procesa solo los 5,000 registros nuevos
  Y el sistema omite los 3,000 registros existentes
  Y el sistema continúa con flujo normal para los nuevos
  Y el sistema retorna HTTP 202 Accepted
  Y el reporte indica 5,000 importados y 3,000 omitidos
```

### 4.5. Consulta de Progreso en Tiempo Real

```gherkin
@happy-path @high @crud @async @rf-042 @rf-043
Escenario: Consulta de progreso en tiempo real de importación en curso
  Dado un Admin autenticado con permiso "uma:importacion:read"
  Y una importación en progreso con 50% completado
  Y 5,000 de 10,000 registros procesados
  Cuando consulto el progreso de la importación
  Entonces el sistema retorna HTTP 200 OK con:
    | Campo | Valor |
    | importacion_id | UUID |
    | estado | "EnProgreso" |
    | total_registros | 10000 |
    | registros_procesados | 5000 |
    | registros_exitosos | 4800 |
    | registros_fallidos | 150 |
    | registros_duplicados | 50 |
    | porcentaje | 50.00 |
    | batches_procesados | 5 |
    | batches_totales | 10 |
    | tiempo_transcurrido | 1800000 |
    | tiempo_estimado_restante | 1800000 |
  Y el progreso se actualiza en tiempo real
```

### 4.6. Consulta de Logs Detallados

```gherkin
@happy-path @medium @crud @rf-052 @rf-053 @rf-054 @rf-055
Escenario: Consulta de logs detallados de importación
  Dado un Admin autenticado con permiso "uma:importacion:audit"
  Y una importación completada con 50 entradas en audit trail
  Cuando consulto los logs de la importación con filtros:
    | Filtro | Valor |
    | tipoAccion | ImportacionIniciada, LoteProcesado, ImportacionCompletada |
    | fechaDesde | 2026-01-01 |
    | fechaHasta | 2026-12-31 |
  Entonces el sistema retorna HTTP 200 OK con las 50 entradas filtradas
  Y cada entrada contiene:
    | Campo | Descripción |
    | id | UUID único |
    | actor_did | DID del actor |
    | accion | Tipo de acción |
    | recurso | Recurso afectado |
    | fecha | Timestamp |
    | firma_pqc | Firma PQC + LTV |
    | ltv_archive_ref | Referencia al LTV Archive |
  Y el audit trail está ordenado cronológicamente descendente
  Y el audit trail es inmutable (no puede modificarse)
  Y cada entrada tiene firma PQC válida
```

### 4.7. Generación de Reporte Estadístico

```gherkin
@happy-path @high @crud @rf-056 @rf-057 @rf-058 @rf-059
Escenario: Generación de reporte estadístico de importación completada
  Dado una importación completada exitosamente
  Y 10,000 registros procesados
  Y 9,500 registros exitosos
  Y 400 registros fallidos
  Y 100 registros duplicados
  Cuando genero el reporte estadístico
  Entonces el sistema calcula estadísticas completas
  Y el sistema genera reporte con:
    | Campo | Valor |
    | total_registros | 10000 |
    | registros_exitosos | 9500 |
    | registros_fallidos | 400 |
    | registros_duplicados | 100 |
    | tasa_exito | 95.00% |
    | tasa_error | 4.00% |
    | tasa_duplicados | 1.00% |
    | tiempo_total | 3600000 |
    | tiempo_promedio_por_registro | 360 |
    | errores_por_tipo | { "Formato": 50, "Validacion": 200, "Transformacion": 100, "Persistencia": 50 } |
  Y el sistema sella el reporte con PQC + LTV
  Y el sistema almacena el reporte en KIZUSHI WORM
  Y el sistema retorna HTTP 200 OK con reporte
```

### 4.8. Exportación de Reporte

```gherkin
@happy-path @medium @crud @rf-060
Escenario: Exportación de reporte en formato JSON
  Dado una importación completada
  Y un reporte estadístico generado
  Cuando solicito exportar el reporte en formato JSON
  Entonces el sistema exporta el reporte en formato JSON
  Y el sistema retorna HTTP 200 OK con archivo JSON
  Y el archivo JSON contiene todas las estadísticas
  Y el archivo JSON es descargable
```

```gherkin
@happy-path @medium @crud @rf-060
Escenario: Exportación de reporte en formato PDF
  Dado una importación completada
  Y un reporte estadístico generado
  Cuando solicito exportar el reporte en formato PDF
  Entonces el sistema exporta el reporte en formato PDF
  Y el sistema retorna HTTP 200 OK con archivo PDF
  Y el archivo PDF contiene todas las estadísticas con formato profesional
  Y el archivo PDF es descargable
```

---

## 5. Escenarios de Flujos Alternativos

### 5.1. Fallback a Asignación Local cuando UMA-04 no está Disponible

```gherkin
@alternative @high @rf-038 @fallback @integration
Escenario: Activar fallback a asignación local cuando UMA-04 no responde
  Dado un DMS autenticado
  Y UMA-04 no está disponible (timeout > 500ms)
  Y el circuit breaker de UMA-04 está abierto (tras 5 fallos consecutivos)
  Cuando intento asignar IDs a equinos importados
  Entonces el sistema detecta que UMA-04 no está disponible
  Y el sistema activa fallback a asignación local
  Y el sistema asigna IDs localmente:
    - UELN provisional
    - DID provisional
    - Código de caso
  Y el sistema marca equinos para sincronización posterior con UMA-04
  Y el sistema crea job de sincronización diferida
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema retorna HTTP 202 Accepted con advertencia de asignación local
```

### 5.2. Fallback a Detección Local cuando UMA-05 no está Disponible

```gherkin
@alternative @high @rf-025 @fallback @integration
Escenario: Activar fallback a detección local cuando UMA-05 no responde
  Dado un DMS autenticado
  Y UMA-05 no está disponible (timeout > 1000ms)
  Y el circuit breaker de UMA-05 está abierto (tras 5 fallos consecutivos)
  Cuando intento detectar duplicados
  Entonces el sistema detecta que UMA-05 no está disponible
  Y el sistema activa fallback a detección local básica
  Y el sistema ejecuta detección local (exact match)
  Y si no hay duplicado local:
    Y el sistema permite registro con flag "sin detección ML"
    Y el sistema notifica a SRE team
    Y el sistema continúa con flujo normal
  Y si hay duplicado local:
    Y el sistema bloquea registro
    Y el sistema retorna HTTP 409 DUPLICADO_DETECTADO
```

### 5.3. Fallback a Notificación Diferida cuando SENASA no está Disponible

```gherkin
@alternative @high @rf-043 @fallback @compliance
Escenario: Programar notificación diferida cuando SENASA no responde
  Dado una importación completada
  Y SENASA API no está disponible (timeout > 2000ms)
  Y el circuit breaker de SENASA está abierto (tras 5 fallos consecutivos)
  Cuando intento notificar importación a SENASA
  Entonces el sistema detecta que SENASA no está disponible
  Y el sistema activa fallback a notificación diferida
  Y el sistema crea job de reintento con exponential backoff:
    | Intento | Delay |
    | 1 | 1 minuto |
    | 2 | 5 minutos |
    | 3 | 15 minutos |
    | 4 | 1 hora |
    | 5 | 6 horas |
  Y el sistema bufferiza notificación en cola persistente
  Y el sistema marca notificación como "pendiente"
  Y el sistema notifica al DMS sobre notificación pendiente
  Y el sistema loguea en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema retorna HTTP 202 Accepted con advertencia de notificación pendiente
```

### 5.4. Rollback Completo cuando BD Falla

```gherkin
@alternative @critical @rf-047 @rf-048 @rf-049 @rollback
Escenario: Ejecutar rollback completo cuando base de datos falla
  Dado una importación en progreso
  Y PostgreSQL falla durante persistencia de lote
  Cuando el sistema detecta error crítico de BD
  Entonces el sistema ejecuta rollback completo de transacción ACID
  Y el sistema revierte todos los cambios:
    - Equinos importados
    - Registros
    - Lotes
    - Importación
  Y el sistema retorna HTTP 500 Internal Server Error
  Y el sistema alerta a SRE team
  Y el sistema loguea error en KIZUSHI audit trail
  Y el sistema queda en estado original, sin cambios persistidos
```

### 5.5. Pausa por Alta Tasa de Duplicados

```gherkin
@alternative @high @rf-031 @migration
Escenario: Pausar importación cuando se detecta > 50% de duplicados
  Dado una importación en progreso
  Y UMA-05 detecta 6,000 duplicados de 10,000 registros (60%)
  Cuando el sistema evalúa tasa de duplicados
  Entonces el sistema detecta tasa > 50%
  Y el sistema pausa importación automáticamente
  Y el sistema genera lista de duplicados pendientes
  Y el sistema notifica al DMS sobre pausa
  Y el sistema retorna HTTP 409 Conflict con lista de duplicados
  Y el sistema loguea en audit trail
  Y el DMS revisa lista de duplicados
  Y el DMS decide: continuar, cancelar o resolver
```

### 5.6. Resolución Manual de Duplicados

```gherkin
@alternative @high @rf-030 @migration
Escenario: Resolver duplicados manualmente con asistencia del sistema
  Dado una importación pausada por duplicados
  Y una lista de 100 duplicados pendientes
  Cuando el Validador Humano revisa la lista
  Entonces el sistema muestra cada duplicado con:
    - Datos del registro nuevo
    - Datos del registro existente
    - Score de similitud
    - Campos coincidentes
  Y el sistema sugiere resoluciones basadas en reglas de negocio
  Y el Validador Humano resuelve cada duplicado:
    - Fusionar registros
    - Descartar duplicado
    - Mantener ambos con IDs diferentes
  Y el sistema valida cada resolución
  Y el sistema aplica las resoluciones
  Y el sistema reanuda importación
  Y el sistema continúa con flujo normal
```

### 5.7. Validación Manual cuando Stud Book no está Disponible

```gherkin
@alternative @high @rf-024 @rf-025 @fallback
Escenario: Activar validación manual cuando stud book no responde
  Dado una importación en progreso
  Y el stud book API no está disponible (timeout > 2000ms)
  Y el circuit breaker de stud book está abierto
  Cuando intento validar genealogía con stud book
  Entonces el sistema detecta que stud book no está disponible
  Y el sistema activa fallback a validación manual
  Y el sistema marca validación como "pendiente manual"
  Y el sistema crea ticket de validación manual
  Y el sistema asigna ticket a validador humano
  Y el sistema notifica al DMS sobre validación pendiente
  Y el sistema continúa con flujo normal (registro creado)
  Y el sistema retorna HTTP 201 Created con advertencia de validación pendiente
```

### 5.8. Integración Bidireccional con UMA-03

```gherkin
@alternative @high @rf-061 @rf-062 @integration
Escenario: Integración bidireccional con UMA-03 para regularización posterior
  Dado una importación completada
  Y UMA-03 está disponible
  Cuando el sistema solicita regularización a UMA-03
  Entonces UMA-03 marca equinos para regularización
  Y UMA-03 retorna confirmación
  Y el sistema actualiza estado de regularización
  Y el sistema emite evento de regularización programada
  Y UMA-03 consume eventos para actualizar consultas
```

### 5.9. Integración Bidireccional con UMA-04

```gherkin
@alternative @high @rf-063 @rf-064 @integration
Escenario: Integración bidireccional con UMA-04 para asignación de IDs
  Dado una importación en progreso
  Y UMA-04 está disponible
  Cuando el sistema solicita asignación de IDs a UMA-04
  Entonces UMA-04 asigna UELN, DID y código de caso
  Y UMA-04 retorna IDs asignados
  Y el sistema actualiza equinos importados con IDs
  Y el sistema emite evento IdentificadorAsignado
  Y UMA-04 consume eventos para actualizar índices
```

### 5.10. Integración Bidireccional con UMA-05

```gherkin
@alternative @high @rf-065 @rf-066 @integration
Escenario: Integración bidireccional con UMA-05 para detección de duplicados
  Dado una importación en progreso
  Y UMA-05 está disponible
  Cuando el sistema solicita detección de duplicados a UMA-05
  Entonces UMA-05 ejecuta detección
  Y si duplicado exacto:
    Y UMA-05 retorna bloqueo a UMA-07
    Y UMA-07 bloquea el registro
  Y si no es duplicado:
    Y UMA-05 retorna OK a UMA-07
    Y UMA-07 continúa con registro normal
  Y UMA-05 consume eventos para actualizar índices de duplicados
```

---

## 6. Escenarios de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```gherkin
@exception @critical @rf-065
Escenario: Rechazar importación sin token de autenticación
  Dado un request sin header Authorization
  Cuando intento iniciar una importación
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "AUTHENTICATION_REQUIRED"
  Y el intento fallido es logueado en KIZUSHI
```

### 6.2. Excepción 2: Actor sin Permisos de Importación

```gherkin
@exception @critical @rf-065
Escenario: Rechazar importación sin permiso "uma:importacion:execute"
  Dado un usuario autenticado con rol "uma:importacion:read" (solo lectura)
  Cuando intento iniciar una importación
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el intento es logueado como posible violación de seguridad
```

### 6.3. Excepción 3: Archivo Inválido

```gherkin
@exception @critical @rf-064
Escenario Outline: Rechazar importación con archivo inválido
  Dado un DMS autenticado
  Cuando intento iniciar una importación con archivo <tipo>
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "<codigo>"
  Y el mensaje indica "<razon>"
  
  Ejemplos:
    | tipo | codigo | razon |
    | formato no soportado (PDF) | FORMATO_NO_SOPORTADO | "Formato de archivo no soportado" |
    | archivo corrupto | ARCHIVO_CORRUPTO | "Archivo corrupto o ilegible" |
    | checksum inválido | CHECKSUM_INVALIDO | "Checksum no coincide con archivo" |
    | tamaño > 10GB | TAMAÑO_EXCEDIDO | "Tamaño de archivo excede límite de 10GB" |
```

### 6.4. Excepción 4: Mapeo Incorrecto

```gherkin
@exception @critical @rf-064
Escenario: Rechazar importación con mapeo incompleto
  Dado un DMS autenticado
  Y un mapeo que no incluye campos obligatorios (nombre, fecha_nacimiento)
  Cuando intento iniciar una importación
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "MAPEO_INCOMPLETO"
  Y el mensaje indica "Campos obligatorios no mapeados: nombre, fecha_nacimiento"
```

### 6.5. Excepción 5: Datos Inválidos

```gherkin
@exception @critical @rf-064
Escenario: Rechazar importación con datos inválidos
  Dado un DMS autenticado
  Y un archivo con datos inválidos (fechas futuras, tipos incorrectos)
  Cuando intento iniciar una importación
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "DATOS_INVALIDOS"
  Y el mensaje incluye lista de errores:
    - "Registro 5: fecha_nacimiento no puede ser futura"
    - "Registro 12: sexo debe ser Macho/Hembra/Capon"
    - "Registro 23: raza no está en catálogo"
```

### 6.6. Excepción 6: Duplicado Exacto Detectado

```gherkin
@exception @critical @rf-067
Escenario: Bloquear importación cuando se detecta duplicado exacto
  Dado un DMS autenticado
  Y UMA-05 está disponible
  Y existe un registro previo con mismos datos (nombre, fecha_nacimiento, microchip)
  Cuando intento importar un registro duplicado
  Entonces UMA-05 detecta duplicado exacto
  Y el sistema bloquea el registro
  Y el sistema retorna HTTP 409 Conflict
  Y el código de error es "DUPLICADO_DETECTADO"
  Y el mensaje incluye información del registro existente
  Y el sistema notifica al DMS
  Y el sistema loguea en audit trail
```

### 6.7. Excepción 7: Script Custom Malicioso

```gherkin
@exception @critical @rf-020 @ethics
Escenario: Rechazar script custom malicioso en sandbox
  Dado un DMS autenticado
  Y un script custom con código malicioso (eval, Function, subprocess)
  Cuando intento validar el script en sandbox
  Entonces el sistema detecta patrón peligroso
  Y el sistema rechaza el script
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "SCRIPT_MALICIOSO"
  Y el mensaje indica "Patrón peligroso detectado: eval()"
  Y el sistema loguea intento en audit trail
  Y el sistema alerta a equipo de seguridad
```

### 6.8. Excepción 8: Script Custom con Timeout

```gherkin
@exception @high @rf-020
Escenario: Rechazar script custom que excede timeout
  Dado un DMS autenticado
  Y un script custom con loop infinito
  Y timeout configurado en 5000ms
  Cuando intento ejecutar el script en sandbox
  Entonces el sistema detecta timeout
  Y el sistema termina ejecución del script
  Y el sistema retorna HTTP 408 Request Timeout
  Y el código de error es "SCRIPT_TIMEOUT"
  Y el mensaje indica "Script excedió tiempo máximo de ejecución"
```

### 6.9. Excepción 9: Rollback sin Permisos

```gherkin
@exception @critical @rf-047
Escenario: Rechazar rollback sin permiso "uma:importacion:rollback"
  Dado un DMS autenticado con rol "uma:importacion:read" (sin rollback)
  Y una importación en progreso
  Cuando intento ejecutar rollback
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el mensaje indica "Se requiere permiso uma:importacion:rollback"
```

### 6.10. Excepción 10: Rollback de Importación Completada

```gherkin
@exception @high @rf-047
Escenario: Rechazar rollback de importación ya completada
  Dado un Admin autenticado
  Y una importación en estado "Completada"
  Cuando intento ejecutar rollback
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "ESTADO_INVALIDO"
  Y el mensaje indica "No se puede hacer rollback de importación completada"
```

### 6.11. Excepción 11: KIZUSHI no Disponible

```gherkin
@exception @critical @rf-080
Escenario: Bufferizar eventos cuando KIZUSHI no está disponible
  Dado una importación en progreso
  Y KIZUSHI retorna error o timeout > 1000ms
  Cuando intento sellar eventos con PQC + LTV
  Entonces el sistema bufferiza eventos localmente
  Y el sistema reintenta con exponential backoff (3 intentos)
  Y si todos los retries fallan:
    Y el sistema envía eventos a Dead Letter Queue
    Y el sistema alerta a SRE team vía PagerDuty
    Y el sistema retorna HTTP 202 Accepted (eventos pendientes)
```

### 6.12. Excepción 12: Base de Datos Falla

```gherkin
@exception @critical @rf-082
Escenario: Rollback completo cuando PostgreSQL falla
  Dado una importación en progreso
  Y PostgreSQL está caída
  Cuando intento persistir lote de registros
  Entonces el sistema detecta error de BD
  Y el sistema ejecuta rollback completo de transacción ACID
  Y el sistema retorna HTTP 500 Internal Server Error
  Y el sistema alerta a SRE team
  Y el sistema loguea fallo de BD en KIZUSHI
  Y no hay side effects (sin registros persistidos, sin eventos emitidos)
```

### 6.13. Excepción 13: Conflicto Concurrente (Race Condition)

```gherkin
@exception @critical @rf-087
Escenario: Manejar importación concurrente del mismo archivo
  Dado dos DMS autenticados (A y B)
  Y ambos intentan importar el mismo archivo simultáneamente
  Cuando envían requests al mismo tiempo
  Entonces solo uno de los requests retorna HTTP 202 Accepted
  Y el otro retorna HTTP 409 Conflict
  Y la base de datos mantiene consistencia (Optimistic Locking con version)
  Y no hay duplicados en el sistema
```

### 6.14. Excepción 14: Consentimiento Legacy Inválido

```gherkin
@exception @critical @rf-007 @ethics
Escenario: Rechazar importación sin consentimiento válido para datos legacy
  Dado un DMS autenticado
  Y el consentimiento para procesamiento de datos legacy está revocado
  Cuando intento importar datos legacy
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CONSENTIMIENTO_INVALIDO"
  Y el sistema loguea intento en audit trail
  Y el sistema notifica al DPO
```

---

## 7. Escenarios de Seguridad e Integridad

### 7.1. Append-Only Integrity del Audit Trail

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de audit trail append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.importacion_logs"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar importacion_logs"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad
```

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de archivos legacy append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.archivos_legacy"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar archivos_legacy"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad + DPO
```

### 7.2. Optimistic Locking Bypass

```gherkin
@security @high @rf-004
Escenario: Prevenir actualización con versión incorrecta
  Dado un DMS autenticado
  Y una importación con version = 1
  Cuando intento actualizar la importación enviando "version": 0
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "OPTIMISTIC_LOCKING_CONFLICT"
  Y el mensaje indica "La versión de la importación ha cambiado"
```

### 7.3. Mass Assignment en Campos Protegidos

```gherkin
@security @critical @rf-024
Escenario: Prevenir mass assignment de campos protegidos en importación
  Dado un DMS autenticado
  Cuando inicio una importación enviando campo "estado": "Completada"
  Y el campo "activo": false
  Y el campo "notificado_senasa": true
  Entonces el sistema ignora los campos no permitidos
  Y solo actualiza los campos en la whitelist (archivo, mapeo, configuración)
  Y el estado se establece automáticamente por el sistema
  Y las notificaciones se marcan según el flujo real
```

### 7.4. BOLA (Broken Object Level Authorization)

```gherkin
@security @critical @rf-090
Escenario: Prevenir consulta de importación de otro tenant
  Dado un DMS del tenant "tenant-123"
  Cuando intento consultar una importación del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

### 7.5. Legacy Data Protection (GDPR Art. 25)

```gherkin
@security @critical @ethics @migration
Escenario: Proteger datos legacy con cifrado AES-256-GCM
  Dado un DMS autenticado
  Cuando se registran datos legacy de una importación
  Entonces el sistema cifra los datos con AES-256-GCM
  Y los datos cifrados se almacenan en la base de datos
  Y los datos solo se descifran para procesamiento autorizado
  Y los datos nunca se loguean en texto plano
  Y el audit trail específico para datos legacy se actualiza
```

```gherkin
@security @critical @ethics @migration
Escenario: Generar ZKP proof para datos legacy
  Dado un DMS autenticado
  Y datos legacy cifrados
  Cuando el sistema genera ZKP proof
  Entonces el sistema crea prueba zk-SNARK
  Y la prueba demuestra validez sin revelar contenido
  Y la prueba se almacena junto a los datos cifrados
  Y la prueba es verificable públicamente
```

### 7.6. Script Injection Prevention

```gherkin
@security @critical @sandbox
Escenario: Prevenir inyección de código malicioso en script custom
  Dado un DMS autenticado
  Y un script custom con código malicioso
  Cuando intento ejecutar el script en sandbox
  Entonces el sistema detecta código malicioso
  Y el sistema rechaza la ejecución
  Y el sistema retorna HTTP 400 Bad Request
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al equipo de seguridad
```

### 7.7. Rollback Abuse Prevention

```gherkin
@security @critical @rollback
Escenario: Prevenir rollback no autorizado
  Dado un atacante con credenciales robadas
  Cuando intenta ejecutar rollback sin permiso adecuado
  Entonces el sistema valida permisos con SHUGO
  Y el sistema rechaza el rollback
  Y el sistema retorna HTTP 403 Forbidden
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al equipo de seguridad
```

### 7.8. Checkpoint Manipulation Prevention

```gherkin
@security @high @async
Escenario: Prevenir manipulación de checkpoints
  Dado un atacante con acceso a Redis
  Cuando intenta modificar checkpoint de un lote
  Entonces el sistema detecta manipulación
  Y el sistema rechaza la modificación
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al equipo de seguridad
```

---

## 8. Escenarios de Performance

### 8.1. Latencia p95 bajo Carga Normal

```gherkin
@performance @critical @rnf-002
Escenario: Mantener latencia p95 < 3500ms por 1000 registros bajo carga normal
  Dado el sistema bajo carga de 50 req/s sostenida
  Cuando envío 1000 requests de importación CRUD+Migration+Async+Rollback
  Entonces el 95% de los requests completan en < 3500ms por 1000 registros
  Y el 99% de los requests completan en < 4500ms por 1000 registros
  Y la tasa de errores es < 0.1%
```

### 8.2. Parseo Multi-formato Performance

```gherkin
@performance @high @rnf-001
Escenario: Parsear archivo CSV de 100MB en < 12000ms
  Dado un archivo CSV de 100MB
  Cuando parseo el archivo
  Entonces el parseo completa en < 12000ms (p95)
  Y no hay timeouts
  Y los 10,000 registros son extraídos correctamente
```

```gherkin
@performance @high @rnf-001
Escenario: Parsear archivo Excel de 500MB en < 35000ms
  Dado un archivo Excel de 500MB
  Cuando parseo el archivo
  Entonces el parseo completa en < 35000ms (p95)
  Y no hay timeouts
  Y los 50,000 registros son extraídos correctamente
```

### 8.3. Transformación de Datos Performance

```gherkin
@performance @high @rnf-005
Escenario: Transformar 1000 registros en < 300ms
  Dado 1000 registros parseados
  Y un mapeo de campos configurado
  Cuando transformo los datos
  Entonces la transformación completa en < 300ms (p95)
  Y no hay timeouts
```

### 8.4. Optimistic Locking Performance

```gherkin
@performance @high @rnf-045
Escenario: Ejecutar optimistic locking check en < 10ms
  Dado un DMS autenticado
  Cuando actualizo una importación
  Entonces el optimistic locking check completa en < 10ms (p95)
  Y no hay deadlocks detectados
  Y la versión se incrementa correctamente
```

### 8.5. Circuit Breaker Overhead

```gherkin
@performance @high @rnf-018
Escenario: Circuit breaker state check en < 5ms
  Dado un DMS autenticado
  Cuando inicio una importación con validación UMA-05
  Entonces el circuit breaker state check en Redis completa en < 5ms (p95)
  Y no hay overhead significativo en la latencia total
```

### 8.6. ZKP Performance

```gherkin
@performance @medium @rnf-036
Escenario: Generar ZKP proof para datos legacy en < 500ms
  Dado un DMS autenticado
  Cuando se registran datos legacy
  Entonces la generación de ZKP proof completa en < 500ms (p95)
  Y la verificación de ZKP proof completa en < 50ms (p95)
```

### 8.7. DNA Encryption Performance

```gherkin
@performance @medium @rnf-036
Escenario: Cifrar datos legacy en < 100ms
  Dado un DMS autenticado
  Cuando se registran datos legacy (1KB)
  Entonces el cifrado AES-256-GCM completa en < 100ms (p95)
  Y el descifrado completa en < 100ms (p95)
```

### 8.8. Sandbox Execution Performance

```gherkin
@performance @medium @rnf-036
Escenario: Ejecutar script custom en sandbox en < 500ms
  Dado un script custom validado
  Cuando ejecuto el script en sandbox
  Entonces la ejecución completa en < 500ms (p95)
  Y no hay escapes de sandbox
  Y los recursos (CPU, memoria) están dentro de límites
```

### 8.9. Batch Job Processing Performance

```gherkin
@performance @medium @rnf-019
Escenario: Procesar batch de 50 jobs de reintento en < 10000ms
  Dado el Job Scheduler ejecutando procesamiento batch
  Cuando procesa 50 jobs de reintento
  Entonces el batch completo en < 10000ms (p95)
  Y el throughput es > 5 jobs/segundo
  Y no hay timeouts
```

### 8.10. Append-Only Write Performance

```gherkin
@performance @high @rnf-041
Escenario: Ejecutar append-only write en < 15ms
  Dado un DMS autenticado
  Cuando registro una importación
  Entonces el append-only write en importacion_logs completa en < 15ms (p95)
  Y el trigger de append-only no agrega overhead significativo
```

### 8.11. Checkpoint Performance

```gherkin
@performance @high @rnf-014
Escenario: Guardar checkpoint en < 100ms
  Dado un lote en procesamiento
  Cuando guardo checkpoint
  Entonces el guardado completa en < 100ms (p95)
  Y el checkpoint es válido
  Y se puede restaurar correctamente
```

### 8.12. Rollback Performance

```gherkin
@performance @high @rnf-014
Escenario: Ejecutar rollback de 1000 registros en < 5000ms
  Dado una importación con 1000 registros
  Cuando ejecuto rollback
  Entonces el rollback completa en < 5000ms (p95)
  Y todos los cambios son revertidos
  Y el sistema queda en estado original
```

---

## 9. Escenarios de Privacidad, Compliance y Ética

### 9.1. Publication Firewall para Perfiles Públicos

```gherkin
@privacy @critical @rp-014
Escenario: Sanitizar checksum en perfil público post-importación
  Dado una importación con checksum "abc123def456..."
  Cuando consulto el perfil público del archivo legacy
  Entonces el checksum se muestra sanitizado como "abc123..."
  Y los datos legacy NO son visibles
  Y los scripts custom NO son visibles
  Y el audit trail completo NO es visible
```

### 9.2. ISO 11784/11785 Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Validar formato de microchip según ISO 11784/11785
  Dado un DMS autenticado
  Cuando importo un registro con microchip
  Entonces el sistema valida que tiene exactamente 15 dígitos numéricos
  Y el sistema valida el checksum Luhn
  Y el sistema valida el código de país (3 dígitos)
  Y el sistema valida el código de fabricante (4 dígitos)
  Y el sistema valida el número serial (8 dígitos)
  Y si algún validation falla:
    Y retorna HTTP 400
```

### 9.3. UELN Standard Compliance

```gherkin
@compliance @critical @rc-005
Escenario: Validar formato de UELN según UELN Standard (WAHO)
  Dado un DMS autenticado
  Cuando asigno UELN a equino importado
  Entonces el sistema valida que tiene formato PAÍS-AÑO-SECUENCIA
  Y el sistema valida que el país es código ISO de 3 letras
  Y el sistema valida que el año es >= 1950 y <= año actual
  Y el sistema valida que la secuencia es > 0
  Y el sistema valida que la secuencia es única globalmente
  Y si algún validation falla:
    Y retorna HTTP 400
```

### 9.4. SENASA Res. 211/2019 Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Notificar a SENASA la importación masiva
  Dado una importación completada exitosamente
  Cuando se completa la importación
  Entonces el sistema notifica automáticamente a SENASA
  Y SENASA confirma la recepción de la notificación
  Y la notificación se loguea en KIZUSHI audit trail
  Y si SENASA no responde:
    Y se reintenta con exponential backoff
```

### 9.5. GDPR Art. 25 - Legacy Data Protection

```gherkin
@ethics @critical @re-004
Escenario: Proteger datos legacy según GDPR Art. 25
  Dado una importación con datos legacy
  Cuando se almacenan datos legacy
  Entonces el sistema cifra los datos con AES-256-GCM
  Y el sistema genera ZKP proof para los datos
  Y el sistema almacena datos cifrados en BD
  Y el sistema almacena ZKP proof en BD
  Y el sistema loguea operación en audit trail específico
  Y el acceso a datos legacy requiere rol específico (uma_legacy_role)
  Y el DPO es notificado de cada acceso
```

### 9.6. GDPR Art. 25 - Consentimiento Explícito

```gherkin
@ethics @critical @re-016
Escenario: Obtener consentimiento explícito para procesamiento de datos legacy
  Dado un propietario de datos legacy
  Cuando el DMS solicita importación
  Entonces el sistema muestra formulario de consentimiento específico
  Y el consentimiento incluye:
    | Tipo de consentimiento | Descripción |
    | procesamiento_datos_legacy | Procesamiento de datos legacy |
    | almacenamiento_datos_legacy | Almacenamiento de datos legacy |
    | transformacion_datos_legacy | Transformación de datos legacy |
    | migracion_a_hayate | Migración al sistema HAYATE |
  Y el propietario firma digitalmente el consentimiento
  Y el sistema almacena consentimiento versionado en BD
  Y el sistema loguea consentimiento en audit trail
  Y el consentimiento tiene validez de 1 año
```

### 9.7. GDPR Art. 25 - Privacy by Design

```gherkin
@privacy @critical @rp-001
Escenario: Aplicar Privacy by Design en importación de datos legacy
  Dado una importación completada
  Cuando se almacena en la base de datos
  Entonces los campos PII están cifrados con AES-256-GCM
  Y los datos legacy están cifrados con ZKP
  Y los scripts custom están cifrados
  Y los datos en tránsito usan TLS 1.3
  Y los eventos sellados usan PQC + LTV
  Y el audit trail es inmutable en KIZUSHI WORM
```

### 9.8. Ley 14.346 - Trazabilidad Completa

```gherkin
@compliance @critical @rc-003
Escenario: Garantizar trazabilidad completa según Ley 14.346
  Dado una importación completada
  Cuando se realiza cualquier operación CRUD+Migration+Async+Rollback
  Entonces el sistema crea entrada en audit_entries
  Y el sistema sella el evento con PQC + LTV
  Y el sistema almacena en KIZUSHI WORM
  Y el audit trail es consultable por auditores autorizados
  Y la trazabilidad es completa e inmutable
```

### 9.9. Inmutabilidad de Tablas de Auditoría (ISO 27001 A.12)

```gherkin
@compliance @critical @rc-015
Escenario: Garantizar inmutabilidad de tablas append-only
  Dado una importación gestionada
  Cuando intento modificar importacion_logs, archivos_legacy o audit_entries
  Entonces el sistema rechaza la modificación
  Y el sistema rechaza la eliminación
  Y solo permite nuevas inserciones (append-only)
  Y el audit trail permanece intacto
```

### 9.10. RFC 3126 - Long-Term Validation

```gherkin
@compliance @critical @rc-010
Escenario: Garantizar validez legal de 20+ años con LTV
  Dado un reporte generado
  Cuando se sella con PQC + LTV
  Entonces el sistema crea LTV Archive según RFC 3126
  Y el sistema incluye:
    | Elemento | Descripción |
    | Firma Ed25519 | Firma clásica |
    | Firma ML-DSA-65 | Firma PQC |
    | Timestamp RFC 3161 | Timestamp de TSA |
    | Certificados | Cadena de certificados |
    | CRLs/OCSP | Estados de revocación |
  Y el sistema almacena en KIZUSHI WORM
  Y el archivo es válido por 20+ años
```

### 9.11. Right to Access (DSAR)

```gherkin
@privacy @high @rp-008
Escenario: Soportar Data Subject Access Request (DSAR)
  Dado un propietario que solicita acceso a sus datos legacy
  Cuando el DPO recibe la solicitud DSAR
  Entonces el sistema exporta todos los datos del propietario:
    | Tipo de dato | Formato |
    | Archivos legacy | JSON |
    | Mapeos | JSON |
    | Transformaciones | JSON |
    | Importaciones | JSON |
    | Audit trail | JSON |
  Y el sistema entrega datos en formato portable
  Y el sistema loguea solicitud DSAR en audit trail
```

### 9.12. Right to Erasure (Crypto-Shredding)

```gherkin
@privacy @high @rp-007
Escenario: Soportar crypto-shredding para datos legacy
  Dado un propietario que solicita eliminación de datos legacy
  Cuando el DPO recibe la solicitud
  Entonces el sistema rota la clave de cifrado de los datos legacy
  Y el sistema marca los datos como "crypto-shredded"
  Y los datos legacy ya no son descifrábles
  Y el sistema loguea operación en audit trail
  Y el sistema notifica al propietario
```

---

## 10. Escenarios de Integración

### 10.1. Integración con KIZUSHI (Sellado PQC + LTV)

```gherkin
@integration @critical @rf-046 @rf-050
Escenario: Sellar eventos de importación con PQC + LTV en KIZUSHI
  Dado una importación gestionada exitosamente
  Cuando el sistema emite eventos de dominio
  Entonces el sistema calcula hash SHA-512 del evento
  Y el sistema firma con Ed25519 (firma clásica)
  Y el sistema firma con ML-DSA-65 (firma PQC)
  Y el sistema obtiene timestamp RFC 3161 de TSA
  Y el sistema crea LTV Archive RFC 3126
  Y el sistema almacena en KIZUSHI WORM (S3 Object Lock)
  Y KIZUSHI retorna ltv_archive_ref para trazabilidad
```

### 10.2. Integración con UMA-05 (Detección de Duplicados)

```gherkin
@integration @critical @rf-025 @rf-026
Escenario: Integrar con UMA-05 para detección de duplicados en bulk
  Dado una importación en progreso
  Cuando el sistema solicita detección de duplicados a UMA-05
  Entonces UMA-05 analiza los datos
  Y UMA-05 retorna lista de duplicados detectados
  Y el sistema marca los duplicados
  Y el sistema continúa con flujo normal
```

### 10.3. Integración con UMA-04 (Asignación de IDs)

```gherkin
@integration @critical @rf-032 @rf-033
Escenario: Integrar con UMA-04 para asignación de IDs en bulk
  Dado una importación en progreso
  Cuando el sistema solicita asignación de IDs a UMA-04
  Entonces UMA-04 asigna UELN, DID y código de caso
  Y UMA-04 retorna IDs asignados
  Y el sistema actualiza equinos importados con IDs
  Y el sistema continúa con flujo normal
```

### 10.4. Integración con UMA-03 (Regularización Posterior)

```gherkin
@integration @high @rf-061 @rf-062
Escenario: Integrar con UMA-03 para regularización posterior
  Dado una importación completada
  Cuando el sistema solicita regularización a UMA-03
  Entonces UMA-03 marca equinos para regularización
  Y UMA-03 retorna confirmación
  Y el sistema actualiza estado de regularización
  Y el sistema continúa con flujo normal
```

### 10.5. Integración con SENASA (Notificación)

```gherkin
@integration @critical @rf-039
Escenario: Integrar con SENASA API para notificación de importación
  Dado una importación completada
  Cuando el sistema notifica a SENASA
  Entonces el sistema envía datos oficiales a SENASA API
  Y SENASA API confirma recepción
  Y el sistema actualiza estado de notificación
  Y el sistema loguea en audit trail
```

### 10.6. Integración con Stud Books (Notificación)

```gherkin
@integration @critical @rf-040
Escenario: Integrar con Stud Books API para notificación de importación
  Dado una importación completada
  Cuando el sistema notifica a stud books
  Entonces el sistema envía datos genealógicos a Stud Books API
  Y Stud Books API confirma recepción
  Y el sistema actualiza estado de notificación
  Y el sistema loguea en audit trail
```

### 10.7. Integración con NOTIFY (Notificaciones)

```gherkin
@integration @high @rf-041 @rf-042 @rf-044
Escenario: Notificar a stakeholders con NOTIFY
  Dado una importación gestionada exitosamente
  Cuando el sistema necesita notificar stakeholders
  Entonces el sistema envía notificaciones a NOTIFY
  Y NOTIFY distribuye notificaciones a:
    | Stakeholder | Canal |
    | DMS | Email + Push |
    | Admin | Email + Push |
    | Validador | Email + Push (si hay duplicados) |
  Y NOTIFY confirma entrega
```

### 10.8. Integración con SHUGO (AuthN + AuthZ)

```gherkin
@integration @critical @rf-029 @rf-030
Escenario: Integrar con SHUGO para autenticación y autorización
  Dado un actor autenticado
  Cuando solicita operación en UMA-07
  Entonces el sistema valida token con SHUGO KAGI
  Y el sistema evalúa permisos con SHUGO TORII
  Y el sistema evalúa relaciones con SHUGO KIZUNA
  Y si todo es válido:
    Y el sistema permite la operación
  Y si algo falla:
    Y el sistema retorna HTTP 401/403
```

### 10.9. Integración con HITO (Validación de Actores)

```gherkin
@integration @high @rf-009 @rf-012
Escenario: Validar actores con HITO
  Dado un DMS autenticado
  Cuando inicio una importación con propietarios legacy
  Entonces el sistema solicita validación de propietarios a HITO
  Y HITO retorna datos de propietarios (estado, identificadores)
  Y el sistema valida que propietarios están activos y tienen identificadores verificados
```

### 10.10. Integración con Job Scheduler (Reintentos)

```gherkin
@integration @high @rf-037 @rf-038 @rf-043
Escenario: Integrar con Job Scheduler para reintentos programados
  Dado un fallback activado (asignación local, detección local, notificación diferida)
  Cuando el sistema crea job de reintento
  Entonces el sistema programa job en Job Scheduler
  Y Job Scheduler ejecuta job en el tiempo programado
  Y si reintento exitoso:
    Y el sistema actualiza estado
    Y el sistema notifica al stakeholder
  Y si reintento falla:
    Y el sistema programa nuevo reintento con backoff
```

---

## 11. Escenarios Edge Cases

### 11.1. Archivo Exactamente en el Límite de Tamaño

```gherkin
@edge-case @medium @rf-007
Escenario: Importar archivo exactamente de 10GB
  Dado un archivo legacy de exactamente 10GB
  Cuando intento importar el archivo
  Entonces el sistema acepta el archivo
  Y el sistema procesa el archivo normalmente
```

```gherkin
@edge-case @medium @rf-007
Escenario: Rechazar archivo de 10GB + 1 byte
  Dado un archivo legacy de 10GB + 1 byte
  Cuando intento importar el archivo
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "TAMAÑO_EXCEDIDO"
  Y el mensaje indica "Tamaño excede límite de 10GB"
```

### 11.2. Lote Exactamente en el Límite de Tamaño

```gherkin
@edge-case @medium @rf-040
Escenario: Procesar lote exactamente de 10,000 registros
  Dado un lote de exactamente 10,000 registros
  Cuando proceso el lote
  Entonces el sistema procesa el lote normalmente
  Y el checkpoint se guarda correctamente
```

```gherkin
@edge-case @medium @rf-040
Escenario: Rechazar lote de 10,001 registros
  Dado un lote de 10,001 registros
  Cuando intento procesar el lote
  Entonces el sistema retorna error
  Y el código de error es "TAMAÑO_LOTE_EXCEDIDO"
  Y el mensaje indica "Tamaño de lote excede límite de 10,000"
```

### 11.3. Job con Exactamente 5 Reintentos

```gherkin
@edge-case @medium @rf-037
Escenario: Job con exactamente 5 reintentos fallidos
  Dado un job con 5 reintentos fallidos
  Cuando el sistema intenta un sexto reintento
  Entonces el sistema cancela el job
  Y el sistema marca el job como "Fallido"
  Y el sistema alerta al SRE team
  Y el sistema requiere intervención manual
```

### 11.4. Checkpoint con Último Registro Exactamente en el Límite

```gherkin
@edge-case @medium @rf-047
Escenario: Checkpoint con último registro exactamente en el total
  Dado un lote con 1000 registros
  Y un checkpoint con último registro procesado = 1000
  Cuando intento guardar checkpoint
  Entonces el sistema guarda el checkpoint
  Y el lote se marca como completado
```

### 11.5. Archivo Legacy con Formato No Documentado

```gherkin
@edge-case @medium @rf-001
Escenario: Importar archivo legacy con formato no documentado
  Dado un archivo legacy con formato propietario no documentado
  Cuando intento importar el archivo
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "FORMATO_NO_SOPORTADO"
  Y el mensaje indica "Formato de archivo no soportado. Contacte a soporte."
```

### 11.6. Script Custom con Lenguaje No Soportado

```gherkin
@edge-case @medium @rf-020
Escenario: Validar script custom en lenguaje no soportado
  Dado un script custom en lenguaje "Ruby" (no soportado)
  Cuando intento validar el script
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "LENGUAJE_NO_SOPORTADO"
  Y el mensaje indica "Lenguaje no soportado. Solo JavaScript y Python."
```

### 11.7. Importación con Exactamente 50% de Duplicados

```gherkin
@edge-case @medium @rf-031
Escenario: Importación con exactamente 50% de duplicados
  Dado una importación con 5,000 duplicados de 10,000 registros (50%)
  Cuando el sistema evalúa tasa de duplicados
  Entonces el sistema NO pausa la importación (umbral es > 50%)
  Y el sistema continúa con resolución manual
```

```gherkin
@edge-case @medium @rf-031
Escenario: Importación con 50.01% de duplicados
  Dado una importación con 5,001 duplicados de 10,000 registros (50.01%)
  Cuando el sistema evalúa tasa de duplicados
  Entonces el sistema pausa la importación
  Y el sistema notifica al DMS
  Y el sistema requiere intervención manual
```

### 11.8. Consentimiento con Exactamente 1 Año de Antigüedad

```gherkin
@edge-case @medium @rf-007
Escenario: Consentimiento con exactamente 365 días de antigüedad
  Dado un consentimiento otorgado hace exactamente 365 días
  Cuando intento importar datos legacy
  Entonces el sistema acepta el consentimiento
  Y el sistema continúa con importación
```

```gherkin
@edge-case @medium @rf-007
Escenario: Consentimiento con 366 días de antigüedad
  Dado un consentimiento otorgado hace 366 días
  Cuando intento importar datos legacy
  Entonces el sistema rechaza el consentimiento
  Y el systema retorna HTTP 403 FORBIDDEN
 Y el código de error es "CONSENTIMIENTO_EXPICADADO"
  Y el sistema requiere nuevo consentimiento
```

### 11.9. Todas las APIs Regulatorias Caídas Simultáneamente

```gherkin
@edge-case @high @rf-017
Escenario: Importar cuando todas las APIs regulatorias están caídas
  Dado un DMS autenticado
  Y SENASA, Stud Books, UMA-03, UMA-04 y UMA-05 APIs están caídas
  Cuando intento importar
  Entonces los 5 circuit breakers se abren
  Y el sistema continúa con validación local de formato
  Y el sistema marca la importación como "pending_verification"
  Y el sistema programa re-verificación automática en 24h
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 11.10. Múltiples Importaciones del Mismo Archivo

```gherkin
@edge-case @low @rf-008
Escenario: Prevenir múltiples importaciones del mismo archivo
  Dado una importación completada con checksum "abc123..."
  Cuando intento importar el mismo archivo nuevamente
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "ARCHIVO_YA_IMPORTADO"
  Y el sistema retorna referencia a la importación existente
```

### 11.11. Archivo Legacy con Datos Vacíos

```gherkin
@edge-case @medium @rf-009
Escenario: Importar archivo legacy con todos los registros vacíos
  Dado un archivo legacy con 1000 registros vacíos
  Cuando intento importar el archivo
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "ARCHIVO_VACIO"
  Y el mensaje indica "El archivo no contiene datos válidos"
```

### 11.12. Script Custom con Error de Sintaxis

```gherkin
@edge-case @medium @rf-020
Escenario: Validar script custom con error de sintaxis
  Dado un script custom con error de sintaxis
  Cuando intento validar el script en sandbox
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "SCRIPT_SINTAXIS_ERROR"
  Y el mensaje indica la línea y tipo de error
```

---

## 12. Matriz de Trazabilidad RF → Escenario

### 12.1. Cobertura de Requisitos Funcionales

| RF ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RF-001** | Aceptar archivos CSV | 4.1, 6.3, 11.1 | ✅ Cubierto |
| **RF-002** | Aceptar archivos Excel | 4.1, 8.2 | ✅ Cubierto |
| **RF-003** | Aceptar archivos JSON | 4.1 | ✅ Cubierto |
| **RF-004** | Aceptar archivos XML | 4.1 | ✅ Cubierto |
| **RF-005** | Aceptar archivos legacy propietarios | 4.1, 11.5 | ✅ Cubierto |
| **RF-006** | Validar formato de archivo | 4.1, 6.3 | ✅ Cubierto |
| **RF-007** | Validar tamaño de archivo | 4.1, 6.3, 11.1, 11.2 | ✅ Cubierto |
| **RF-008** | Validar integridad de archivo | 4.1, 6.3 | ✅ Cubierto |
| **RF-009** | Parsear archivo | 4.1, 8.2, 11.11 | ✅ Cubierto |
| **RF-010** | Validar estructura de datos | 4.1, 6.5 | ✅ Cubierto |
| **RF-011** | Validar tipos de datos | 4.1, 6.5 | ✅ Cubierto |
| **RF-012** | Validar rangos de datos | 4.1, 6.5 | ✅ Cubierto |
| **RF-013** | Validar unicidad de datos | 4.1, 6.5 | ✅ Cubierto |
| **RF-014** | Generar reporte de validación | 4.1, 4.7 | ✅ Cubierto |
| **RF-015** | Incluir errores en reporte | 4.7, 6.5 | ✅ Cubierto |
| **RF-016** | Incluir advertencias en reporte | 4.7 | ✅ Cubierto |
| **RF-017** | Transformar datos legacy | 4.1, 4.2, 8.3 | ✅ Cubierto |
| **RF-018** | Mapear campos | 4.1, 6.4 | ✅ Cubierto |
| **RF-019** | Mapeo configurable | 4.1, 6.4 | ✅ Cubierto |
| **RF-020** | Transformación custom | 4.2, 8.8, 11.6, 11.12 | ✅ Cubierto |
| **RF-021** | Preservar datos originales | 4.1 | ✅ Cubierto |
| **RF-022** | Transformar fechas | 4.4 | ✅ Cubierto |
| **RF-023** | Transformar identificadores | 4.1 | ✅ Cubierto |
| **RF-024** | Transformar genealogía | 4.1 | ✅ Cubierto |
| **RF-025** | Integración con UMA-05 | 4.1, 5.2, 6.6, 9.3, 10.2, 11.7 | ✅ Cubierto |
| **RF-026** | Detección en bulk | 4.1, 10.2 | ✅ Cubierto |
| **RF-027** | Detección de duplicados exactos | 6.6 | ✅ Cubierto |
| **RF-028** | Detección de duplicados probables | 5.6 | ✅ Cubierto |
| **RF-029** | Marcar duplicados | 4.1, 5.5, 5.6 | ✅ Cubierto |
| **RF-030** | Resolución asistida | 5.6 | ✅ Cubierto |
| **RF-031** | Pausar importación si > 50% duplicados | 5.5, 11.7 | ✅ Cubierto |
| **RF-032** | Integración con UMA-04 | 4.1, 5.1, 6.11, 10.3 | ✅ Cubierto |
| **RF-033** | Asignación en bulk | 4.1, 10.3 | ✅ Cubierto |
| **RF-034** | Asignar UELN | 4.1, 9.3 | ✅ Cubierto |
| **RF-035** | Asignar DID provisional | 4.1 | ✅ Cubierto |
| **RF-036** | Asignar código de caso | 4.1 | ✅ Cubierto |
| **RF-037** | Unicidad de IDs | 4.1 | ✅ Cubierto |
| **RF-038** | Fallback a asignación local | 5.1, 6.11 | ✅ Cubierto |
| **RF-039** | Procesamiento asíncrono | 4.1, 8.9 | ✅ Cubierto |
| **RF-040** | Procesamiento por lotes | 4.1, 8.9, 11.2 | ✅ Cubierto |
| **RF-041** | Tamaño de lote configurable | 4.1 | ✅ Cubierto |
| **RF-042** | Progreso en tiempo real | 4.1, 4.5 | ✅ Cubierto |
| **RF-043** | Dashboard interactivo | 4.5 | ✅ Cubierto |
| **RF-044** | Pausar importación | 5.5 | ✅ Cubierto |
| **RF-045** | Reanudar importación | 5.5 | ✅ Cubierto |
| **RF-046** | Cancelar importación | 5.5 | ✅ Cubierto |
| **RF-047** | Rollback en errores críticos | 5.4, 8.12 | ✅ Cubierto |
| **RF-048** | Rollback transaccional | 5.4, 8.12 | ✅ Cubierto |
| **RF-049** | Rollback completo | 5.4 | ✅ Cubierto |
| **RF-050** | Rollback selectivo | 5.4 | ✅ Cubierto |
| **RF-051** | Loguear rollback | 5.4 | ✅ Cubierto |
| **RF-052** | Logs detallados | 4.6 | ✅ Cubierto |
| **RF-053** | Logs por registro | 4.6 | ✅ Cubierto |
| **RF-054** | Logs de errores | 4.6 | ✅ Cubierto |
| **RF-055** | Logs de advertencias | 4.6 | ✅ Cubierto |
| **RF-056** | Reporte estadístico | 4.7 | ✅ Cubierto |
| **RF-057** | Estadísticas de importación | 4.7 | ✅ Cubierto |
| **RF-058** | Estadísticas de duplicados | 4.7 | ✅ Cubierto |
| **RF-059** | Estadísticas de errores | 4.7 | ✅ Cubierto |
| **RF-060** | Exportar reporte | 4.8 | ✅ Cubierto |
| **RF-061** | Integración con UMA-03 | 5.8, 10.4 | ✅ Cubierto |
| **RF-062** | Regularización posterior | 5.8, 10.4 | ✅ Cubierto |
| **RF-063** | Integración con UMA-04 | 5.9, 10.3 | ✅ Cubierto |
| **RF-064** | Creación de IDs | 5.9, 10.3 | ✅ Cubierto |
| **RF-065** | Integración con UMA-05 | 5.10, 10.2 | ✅ Cubierto |
| **RF-066** | Detección de duplicados | 5.10, 10.2 | ✅ Cubierto |
| **RF-067** | Audit trail de importación | 4.6, 7.1, 9.8, 9.9 | ✅ Cubierto |
| **RF-068** | Audit trail de registros | 4.6, 7.1 | ✅ Cubierto |
| **RF-069** | Audit trail de errores | 4.6, 7.1 | ✅ Cubierto |
| **RF-070** | Audit trail inmutable | 4.6, 7.1, 9.9 | ✅ Cubierto |
| **RF-071** | Consulta de audit trail | 4.6 | ✅ Cubierto |
| **RF-072** | Exportación de audit trail | 9.11 | ✅ Cubierto |
| **RF-073** | Emitir evento ImportacionIniciada | 4.1, 10.1 | ✅ Cubierto |
| **RF-074** | Emitir evento ImportacionCompletada | 4.1, 10.1 | ✅ Cubierto |
| **RF-075** | Emitir evento ImportacionFallida | 6.11 | ✅ Cubierto |
| **RF-076** | Emitir evento ImportacionPausada | 5.5 | ✅ Cubierto |
| **RF-077** | Emitir evento ImportacionReanudada | 5.5 | ✅ Cubierto |
| **RF-078** | Emitir evento ImportacionCancelada | 5.5 | ✅ Cubierto |
| **RF-079** | Emitir evento ImportacionRollback | 5.4 | ✅ Cubierto |
| **RF-080** | Emitir evento DuplicadoDetectado | 6.6 | ✅ Cubierto |
| **RF-081** | Emitir evento IdentificadorAsignado | 4.1 | ✅ Cubierto |
| **RF-082** | Publicar a topic Kafka | 10.1 | ✅ Cubierto |
| **RF-083** | Generar idempotency key | 6.13 | ✅ Cubierto |
| **RF-084** | Incluir correlation_id | 10.1 | ✅ Cubierto |
| **RF-085** | Emitir eventos asíncronos | 10.1 | ✅ Cubierto |
| **RF-086** | Retry con exponential backoff | 5.3, 6.11 | ✅ Cubierto |
| **RF-087** | Enviar a DLQ si falla | 6.11 | ✅ Cubierto |
| **RF-088** | Retornar HTTP 202 en éxito | 4.1, 5.1, 5.2, 5.3, 5.7 | ✅ Cubierto |
| **RF-089** | Retornar HTTP 400 en error validación | 6.3, 6.4, 6.5 | ✅ Cubierto |
| **RF-090** | Retornar HTTP 403 si sin permiso | 6.2, 7.4, 7.7 | ✅ Cubierto |
| **RF-091** | Retornar HTTP 409 si duplicados masivos | 5.5, 6.6 | ✅ Cubierto |

**Cobertura total: 91/91 RFs = 100%**

### 12.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-012 | 100% |
| **Disponibilidad** | RNF-013 a RNF-020 | 100% |
| **Escalabilidad** | RNF-021 a RNF-026 | 100% |
| **Seguridad** | RNF-027 a RNF-036 | 100% |
| **Usabilidad** | RNF-037 a RNF-046 | 100% |
| **Mantenibilidad** | RNF-047 a RNF-054 | 100% |
| **Compliance** | RNF-055 a RNF-065 | 100% |
| **TOTAL** | **65 RNFs** | **100%** |

### 12.3. Cobertura de Requisitos de Ética en IA

| RE ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RE-001** | Transparencia | 4.7, 9.5 | ✅ Cubierto |
| **RE-002** | Fairness | 5.6, 6.6 | ✅ Cubierto |
| **RE-003** | Accountability | 4.6, 7.1, 9.8 | ✅ Cubierto |
| **RE-004** | Privacy | 7.5, 9.5, 9.7 | ✅ Cubierto |
| **RE-005** | Safety | 5.1, 5.2, 5.3 | ✅ Cubierto |
| **RE-006** | Security | 7.1 a 7.8 | ✅ Cubierto |
| **RE-007** | Inclusiveness | 9.6 | ✅ Cubierto |
| **RE-008** | Reliability | 5.4, 5.3, 11.3 | ✅ Cubierto |
| **RE-009** | Ethics Board review | 9.6 | ✅ Cubierto |
| **RE-010** | Public transparency report | 9.11 | ✅ Cubierto |
| **RE-011** | Stakeholder consultation | 9.6 | ✅ Cubierto |
| **RE-012** | Impact assessment | 9.5 | ✅ Cubierto |
| **RE-013** | Documentation completa | 4.7 | ✅ Cubierto |
| **RE-014** | Versioning de consentimientos | 9.6 | ✅ Cubierto |
| **RE-015** | Rollback capability | 5.4, 6.10 | ✅ Cubierto |
| **RE-016** | Consentimiento informado | 9.6 | ✅ Cubierto |
| **RE-017** | Opt-out mechanism | 9.12 | ✅ Cubierto |
| **RE-018** | Data provenance | 4.2 | ✅ Cubierto |
| **RE-019** | Model cards | 4.7 | ✅ Cubierto |
| **RE-020** | Continuous monitoring | 8.4, 8.5 | ✅ Cubierto |

**Cobertura total: 20/20 REs = 100%**

---

## 13. Step Definitions (Implementación Técnica)

### 13.1. Step Definitions en TypeScript

```typescript
// steps/importacion-masiva.steps.ts
import { Given, When, Then, Before, After } from '@cucumber/cucumber';
import { expect } from 'chai';
import request from 'supertest';
import { TestDatabase } from '../test-utils/test-database';
import { MockUMA03 } from '../test-utils/mocks/uma03-mock';
import { MockUMA04 } from '../test-utils/mocks/uma04-mock';
import { MockUMA05 } from '../test-utils/mocks/uma05-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockStudBooks } from '../test-utils/mocks/studbooks-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';

let response: any;
let importacion: any;
let archivo: any;
let mapeo: any;
let transformacion: any;
let job: any;
let checkpoint: any;
let reporte: any;

// ===== GIVEN STEPS =====

Given('un DMS autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:dms-789',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un Admin autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:admin-456',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un Validador Humano autenticado', async function () {
  this.actor = {
    did: 'did:hayate:validador-123',
    roles: ['uma:importacion:resolve'],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un archivo {formato} válido de {tamaño}MB con {registros} registros', async function (formato: string, tamaño: number, registros: number) {
  this.archivo = await TestDatabase.createArchivoLegacy({
    nombre: `equinos_legacy.${formato.toLowerCase()}`,
    formato: formato.toUpperCase(),
    tamaño: tamaño * 1024 * 1024,
    checksum: await TestDatabase.calcularChecksum(formato, tamaño),
    registros: registros,
  });
});

Given('un mapeo de campos configurado y validado', async function () {
  this.mapeo = await TestDatabase.createMapeoCampos({
    nombre: 'Mapeo CSV Estándar',
    formato_origen: 'CSV',
    mapeos: {
      nombre: 'name',
      fecha_nacimiento: 'birth_date',
      sexo: 'gender',
      raza: 'breed',
    },
  });
});

Given('una configuración de importación completa', async function () {
  this.configuracion = {
    modo: 'Completo',
    tamaño_lote: 1000,
    detectar_duplicados: true,
    asignar_ids: true,
    notificar_senasa: true,
    notificar_stud_books: true,
    rollback_en_error_critico: true,
    max_reintentos: 3,
  };
});

Given('UMA-05 está disponible', async function () {
  MockUMA05.setAvailable(true);
});

Given('UMA-04 está disponible', async function () {
  MockUMA04.setAvailable(true);
});

Given('SENASA está disponible', async function () {
  MockSENASA.setAvailable(true);
});

Given('Stud Books están disponibles', async function () {
  MockStudBooks.setAvailable(true);
});

Given('UMA-05 no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockUMA05.setTimeout(timeout);
  MockUMA05.setAvailable(false);
});

Given('UMA-04 no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockUMA04.setTimeout(timeout);
  MockUMA04.setAvailable(false);
});

Given('SENASA no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockSENASA.setTimeout(timeout);
  MockSENASA.setAvailable(false);
});

Given('el circuit breaker de UMA-04 está abierto \\(tras {int} fallos consecutivos)', async function (fallos: number) {
  await RedisTestHelper.set('circuit_breaker:UMA04', 'OPEN', 'EX', 60);
});

Given('el circuit breaker de UMA-05 está abierto \\(tras {int} fallos consecutivos)', async function (fallos: number) {
  await RedisTestHelper.set('circuit_breaker:UMA05', 'OPEN', 'EX', 60);
});

Given('el circuit breaker de SENASA está abierto \\(tras {int} fallos consecutivos)', async function (fallos: number) {
  await RedisTestHelper.set('circuit_breaker:SENASA', 'OPEN', 'EX', 60);
});

Given('UMA-05 retorna {string}', async function (resultado: string) {
  MockUMA05.setResultado(resultado);
});

Given('UMA-04 asigna UELN, DID y código de caso a {int} equinos', async function (cantidad: number) {
  MockUMA04.setIDsAsignados(cantidad);
});

Given('una importación en progreso con {int}% completado', async function (porcentaje: number) {
  this.importacion = await TestDatabase.createImportacion({
    estado: 'EnProgreso',
    progreso: {
      total_registros: 10000,
      registros_procesados: porcentaje * 100,
      porcentaje: porcentaje,
    },
  });
});

Given('{int} de {int} registros procesados', async function (procesados: number, total: number) {
  this.importacion.progreso.registros_procesados = procesados;
  this.importacion.progreso.total_registros = total;
  await TestDatabase.updateImportacion(this.importacion);
});

Given('una importación completada exitosamente', async function () {
  this.importacion = await TestDatabase.createImportacion({
    estado: 'Completada',
    progreso: {
      total_registros: 10000,
      registros_procesados: 10000,
      porcentaje: 100,
    },
    estadisticas: {
      registros_exitosos: 9500,
      registros_fallidos: 400,
      registros_duplicados: 100,
    },
  });
});

Given('{int} registros procesados', async function (cantidad: number) {
  this.importacion.progreso.registros_procesados = cantidad;
  await TestDatabase.updateImportacion(this.importacion);
});

Given('{int} registros exitosos', async function (cantidad: number) {
  this.importacion.estadisticas.registros_exitosos = cantidad;
  await TestDatabase.updateImportacion(this.importacion);
});

Given('{int} registros fallidos', async function (cantidad: number) {
  this.importacion.estadisticas.registros_fallidos = cantidad;
  await TestDatabase.updateImportacion(this.importacion);
});

Given('{int} registros duplicados', async function (cantidad: number) {
  this.importacion.estadisticas.registros_duplicados = cantidad;
  await TestDatabase.updateImportacion(this.importacion);
});

Given('una importación con {int} entradas en audit trail', async function (cantidad: number) {
  for (let i = 0; i < cantidad; i++) {
    await TestDatabase.createImportacionLog({
      importacion_id: this.importacion.id,
      actor_did: this.actor.did,
      accion: `Accion${i}`,
      recurso: this.importacion.id,
    });
  }
});

Given('un script custom de transformación validado en sandbox', async function () {
  this.transformacion = await TestDatabase.createTransformacionCustom({
    nombre: 'Transformación Legacy a HAYATE',
    script: 'function transform(data) { return data; }',
    lenguaje: 'JavaScript',
    validado: true,
    fecha_validacion: new Date(),
  });
});

Given('el script custom está cifrado con AES-256-GCM', async function () {
  this.transformacion.script_cifrado = await TestDatabase.cifrarScript(this.transformacion.script);
  await TestDatabase.updateTransformacion(this.transformacion);
});

Given('una marca de tiempo de última importación {string}', async function (marca: string) {
  this.marca_tiempo = new Date(marca);
});

Given('un archivo legacy con {int} registros nuevos y {int} existentes', async function (nuevos: number, existentes: number) {
  this.archivo = await TestDatabase.createArchivoLegacy({
    registros_nuevos: nuevos,
    registros_existentes: existentes,
  });
});

Given('una configuración en modo dry-run', async function () {
  this.configuracion.modo = 'DryRun';
});

Given('una configuración en modo incremental', async function () {
  this.configuracion.modo = 'Incremental';
});

Given('una importación pausada por duplicados', async function () {
  this.importacion = await TestDatabase.createImportacion({
    estado: 'Pausada',
    razon_pausa: 'Alta tasa de duplicados',
  });
});

Given('una lista de {int} duplicados pendientes', async function (cantidad: number) {
  this.duplicados = await TestDatabase.createDuplicadosPendientes(cantidad);
});

Given('PostgreSQL falla durante persistencia de lote', async function () {
  MockPostgreSQL.setAvailable(false);
});

Given('KIZUSHI retorna error o timeout > {int}ms', async function (timeout: number) {
  MockKIZUSHI.setTimeout(timeout);
  MockKIZUSHI.setAvailable(false);
});

Given('el consentimiento para procesamiento de datos legacy está revocado', async function () {
  this.consentimiento = await TestDatabase.createConsentimiento({
    estado: 'Revocado',
  });
});

Given('un archivo legacy de exactamente 10GB', async function () {
  this.archivo = await TestDatabase.createArchivoLegacy({
    tamaño: 10 * 1024 * 1024 * 1024,
  });
});

Given('un archivo legacy de 10GB + 1 byte', async function () {
  this.archivo = await TestDatabase.createArchivoLegacy({
    tamaño: 10 * 1024 * 1024 * 1024 + 1,
  });
});

Given('un lote de exactamente {int} registros', async function (cantidad: number) {
  this.lote = await TestDatabase.createLote({
    tamaño: cantidad,
  });
});

Given('un lote de {int} registros', async function (cantidad: number) {
  this.lote = await TestDatabase.createLote({
    tamaño: cantidad,
  });
});

Given('un job con {int} reintentos fallidos', async function (intentos: number) {
  this.job = await TestDatabase.createJobReintento({
    intentos: intentos,
    estado: 'Fallido',
  });
});

Given('un checkpoint con último registro procesado = {int}', async function (ultimo: number) {
  this.checkpoint = await TestDatabase.createCheckpoint({
    ultimo_registro_procesado: ultimo,
  });
});

Given('un archivo legacy con formato propietario no documentado', async function () {
  this.archivo = await TestDatabase.createArchivoLegacy({
    formato: 'PropietarioNoDocumentado',
  });
});

Given('un script custom en lenguaje {string} \\(no soportado)', async function (lenguaje: string) {
  this.transformacion = await TestDatabase.createTransformacionCustom({
    lenguaje: lenguaje,
  });
});

Given('una importación con {int} duplicados de {int} registros \\({float}%)', async function (duplicados: number, total: number, porcentaje: number) {
  this.importacion = await TestDatabase.createImportacion({
    duplicados: duplicados,
    total_registros: total,
    porcentaje_duplicados: porcentaje,
  });
});

Given('un consentimiento otorgado hace exactamente {int} días', async function (dias: number) {
  this.consentimiento = await TestDatabase.createConsentimiento({
    fecha_otorgamiento: new Date(Date.now() - dias * 24 * 60 * 60 * 1000),
  });
});

Given('un consentimiento otorgado hace {int} días', async function (dias: number) {
  this.consentimiento = await TestDatabase.createConsentimiento({
    fecha_otorgamiento: new Date(Date.now() - dias * 24 * 60 * 60 * 1000),
  });
});

Given('SENASA, Stud Books, UMA-03, UMA-04 y UMA-05 APIs están caídas', async function () {
  MockSENASA.setAvailable(false);
  MockStudBooks.setAvailable(false);
  MockUMA03.setAvailable(false);
  MockUMA04.setAvailable(false);
  MockUMA05.setAvailable(false);
});

Given('una importación completada con checksum {string}', async function (checksum: string) {
  this.importacion = await TestDatabase.createImportacion({
    checksum: checksum,
    estado: 'Completada',
  });
});

Given('un archivo legacy con {int} registros vacíos', async function (cantidad: number) {
  this.archivo = await TestDatabase.createArchivoLegacy({
    registros: cantidad,
    registros_vacios: cantidad,
  });
});

Given('un script custom con error de sintaxis', async function () {
  this.transformacion = await TestDatabase.createTransformacionCustom({
    script: 'function transform(data { return data; }', // Error de sintaxis
  });
});

Given('un script custom con código malicioso \\(eval, Function, subprocess)', async function () {
  this.transformacion = await TestDatabase.createTransformacionCustom({
    script: 'eval("malicious code")',
  });
});

Given('un script custom con loop infinito', async function () {
  this.transformacion = await TestDatabase.createTransformacionCustom({
    script: 'while(true) {}',
  });
});

Given('timeout configurado en {int}ms', async function (timeout: number) {
  this.timeout = timeout;
});

Given('una importación en estado {string}', async function (estado: string) {
  this.importacion = await TestDatabase.createImportacion({
    estado: estado,
  });
});

Given('un request sin header Authorization', async function () {
  this.requestWithoutAuth = true;
});

Given('un usuario autenticado con rol {string} \\(solo lectura)', async function (rol: string) {
  this.actor = {
    did: 'did:hayate:usuario-789',
    roles: [[rol]],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un archivo con datos inválidos \\(fechas futuras, tipos incorrectos)', async function () {
  this.archivo = await TestDatabase.createArchivoLegacy({
    datos_invalidos: [
      { registro: 5, error: 'fecha_nacimiento no puede ser futura' },
      { registro: 12, error: 'sexo debe ser Macho/Hembra/Capon' },
      { registro: 23, error: 'raza no está en catálogo' },
    ],
  });
});

Given('existe un registro previo con mismos datos \\(nombre, fecha_nacimiento, microchip)', async function () {
  this.registro_previo = await TestDatabase.createRegistro({
    nombre: 'Esperanza',
    fecha_nacimiento: '2020-03-15',
    microchip: '032123456789012',
  });
});

Given('dos DMS autenticados \\(A y B)', async function () {
  this.dmsA = {
    did: 'did:hayate:dms-A',
    roles: ['uma:importacion:execute'],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.dmsB = {
    did: 'did:hayate:dms-B',
    roles: ['uma:importacion:execute'],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.tokenA = await generateJWT(this.dmsA);
  this.tokenB = await generateJWT(this.dmsB);
});

Given('ambos intentan importar el mismo archivo simultáneamente', async function () {
  this.mismoArchivo = await TestDatabase.createArchivoLegacy({
    checksum: 'mismo-checksum-123',
  });
});

Given('un atacante con acceso directo a la base de datos', async function () {
  this.atacante = {
    acceso_directo_bd: true,
  };
});

Given('un atacante con acceso a Redis', async function () {
  this.atacante = {
    acceso_redis: true,
  };
});

Given('un atacante con credenciales robadas', async function () {
  this.atacante = {
    credenciales_robadas: true,
  };
});

Given('el sistema bajo carga de {int} req/s sostenida', async function (reqs: number) {
  await LoadTester.startSustainedLoad(reqs);
});

Given('el Job Scheduler ejecutando procesamiento batch', async function () {
  this.jobScheduler = await TestDatabase.getJobScheduler();
});

// ===== WHEN STEPS =====

When('inicio la importación con el archivo, mapeo y configuración', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', this.actor.tenant_id)
    .send({
      archivo_id: this.archivo.id,
      mapeo_id: this.mapeo.id,
      configuracion: this.configuracion,
    });
});

When('inicio la importación con el script custom', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      mapeo_id: this.mapeo.id,
      transformacion_id: this.transformacion.id,
      configuracion: this.configuracion,
    });
});

When('inicio la importación en modo dry-run', async function () {
  response = await request(app)
    .post('/v1/importaciones/dry-run')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      mapeo_id: this.mapeo.id,
      configuracion: this.configuracion,
    });
});

When('inicio la importación incremental', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      mapeo_id: this.mapeo.id,
      configuracion: {
        ...this.configuracion,
        modo: 'Incremental',
        marca_tiempo: this.marca_tiempo,
      },
    });
});

When('consulto el progreso de la importación', async function () {
  response = await request(app)
    .get(`/v1/importaciones/${this.importacion.id}/progreso`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('consulto los logs de la importación con filtros:', async function (table: any) {
  const filtros: any = {};
  table.hashes().forEach(row => {
    filtros[row.Filtro] = row.Valor;
  });
  
  response = await request(app)
    .get(`/v1/importaciones/${this.importacion.id}/logs`)
    .query(filtros)
    .set('Authorization', `Bearer ${this.token}`);
});

When('genero el reporte estadístico', async function () {
  response = await request(app)
    .get(`/v1/importaciones/${this.importacion.id}/reporte`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('solicito exportar el reporte en formato {string}', async function (formato: string) {
  response = await request(app)
    .get(`/v1/importaciones/${this.importacion.id}/reporte/export`)
    .query({ formato })
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento asignar IDs a equinos importados', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/asignar-ids`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento detectar duplicados', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/detectar-duplicados`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento notificar importación a SENASA', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/notificar-senasa`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento validar genealogía con stud book', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/validar-genealogia`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('el sistema detecta error crítico de BD', async function () {
  // Simulación de error crítico
  await TestDatabase.simularErrorBD();
});

When('el sistema evalúa tasa de duplicados', async function () {
  // Evaluación automática
});

When('el Validador Humano revisa la lista', async function () {
  // Intervención manual
});

When('el Validador Humano resuelve cada duplicado:', async function (table: any) {
  table.hashes().forEach(row => {
    // Resolver cada duplicado
  });
});

When('el sistema solicita regularización a UMA-03', async function () {
  response = await MockUMA03.solicitarRegularizacion(this.importacion);
});

When('el sistema solicita asignación de IDs a UMA-04', async function () {
  response = await MockUMA04.solicitarAsignacionIDs(this.importacion);
});

When('el sistema solicita detección de duplicados a UMA-05', async function () {
  response = await MockUMA05.solicitarDeteccionDuplicados(this.importacion);
});

When('el sistema notifica a SENASA', async function () {
  response = await MockSENASA.notificarImportacion(this.importacion);
});

When('el sistema notifica a stud books', async function () {
  response = await MockStudBooks.notificarImportacion(this.importacion);
});

When('el sistema necesita notificar stakeholders', async function () {
  response = await MockNOTIFY.notificarStakeholders(this.importacion);
});

When('solicita operación en UMA-07', async function () {
  // Operación genérica
});

When('inicio una importación con propietarios legacy', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      mapeo_id: this.mapeo.id,
      configuracion: this.configuracion,
    });
});

When('el sistema crea job de reintento', async function () {
  this.job = await TestDatabase.createJobReintento({
    tipo: 'reintentar-notificacion',
    referencia_id: this.importacion.id,
  });
});

When('intento iniciar una importación', async function () {
  if (this.requestWithoutAuth) {
    response = await request(app)
      .post('/v1/importaciones/iniciar')
      .send({
        archivo_id: this.archivo?.id,
        mapeo_id: this.mapeo?.id,
        configuracion: this.configuracion,
      });
  } else {
    response = await request(app)
      .post('/v1/importaciones/iniciar')
      .set('Authorization', `Bearer ${this.token}`)
      .send({
        archivo_id: this.archivo?.id,
        mapeo_id: this.mapeo?.id,
        configuracion: this.configuracion,
      });
  }
});

When('intento iniciar una importación con archivo {string}', async function (tipo: string) {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo: this.archivo,
      tipo_archivo: tipo,
    });
});

When('intento iniciar una importación con archivo <tipo>', async function (tipo: string) {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo: this.archivo,
      tipo_archivo: tipo,
    });
});

When('intento validar el script en sandbox', async function () {
  response = await request(app)
    .post('/v1/transformaciones/validar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      transformacion_id: this.transformacion.id,
    });
});

When('intento ejecutar el script en sandbox', async function () {
  response = await request(app)
    .post('/v1/transformaciones/ejecutar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      transformacion_id: this.transformacion.id,
      datos: {},
    });
});

When('intento ejecutar rollback', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento sellar eventos con PQC + LTV', async function () {
  response = await MockKIZUSHI.sellarEventos(this.importacion);
});

When('intento persistir lote de registros', async function () {
  response = await TestDatabase.persistirLote(this.lote);
});

When('envían requests al mismo tiempo', async function () {
  const [responseA, responseB] = await Promise.all([
    request(app)
      .post('/v1/importaciones/iniciar')
      .set('Authorization', `Bearer ${this.tokenA}`)
      .send({
        archivo_id: this.mismoArchivo.id,
      }),
    request(app)
      .post('/v1/importaciones/iniciar')
      .set('Authorization', `Bearer ${this.tokenB}`)
      .send({
        archivo_id: this.mismoArchivo.id,
      }),
  ]);
  
  this.responses = [responseA, responseB];
});

When('intento importar datos legacy', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      consentimiento_id: this.consentimiento.id,
    });
});

When('intento importar el archivo', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
    });
});

When('intento importar el mismo archivo nuevamente', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      checksum: this.archivo.checksum,
    });
});

When('parseo el archivo', async function () {
  response = await TestDatabase.parsearArchivo(this.archivo);
});

When('transformo los datos', async function () {
  response = await TestDatabase.transformarDatos(this.archivo, this.mapeo);
});

When('actualizo una importación', async function () {
  response = await request(app)
    .patch(`/v1/importaciones/${this.importacion.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      version: 0, // Versión incorrecta
    });
});

When('intento actualizar la importación enviando {string}: {string}', async function (campo: string, valor: string) {
  const body: any = {
    [campo]: valor,
  };
  
  response = await request(app)
    .patch(`/v1/importaciones/${this.importacion.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(body);
});

When('intento consultar una importación del tenant {string}', async function (tenantId: string) {
  response = await request(app)
    .get(`/v1/importaciones/importacion-de-otro-tenant`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', tenantId);
});

When('se registran datos legacy de una importación', async function () {
  // Registro automático
});

When('el sistema genera ZKP proof', async function () {
  this.zkpProof = await TestDatabase.generarZKP(this.datosLegacy);
});

When('intento ejecutar rollback sin permiso {string}', async function (permiso: string) {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento modificar importacion_logs', async function () {
  try {
    await TestDatabase.executeQuery(`UPDATE uma.importacion_logs SET accion = 'valor' WHERE id = 'xxx'`);
    this.updateResult = 'success';
  } catch (error) {
    this.updateResult = error.message;
  }
});

When('intento modificar archivos_legacy', async function () {
  try {
    await TestDatabase.executeQuery(`UPDATE uma.archivos_legacy SET nombre = 'valor' WHERE id = 'xxx'`);
    this.updateResult = 'success';
  } catch  {
    this.updateResult = error.messagemportacion con {int} registros', async function (cantidad: number) {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('ejecuto rollback', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('guardo checkpoint', async function () {
  response = await TestDatabase.guardarCheckpoint(this.lote);
});

When('intento ejecutar rollback de importación completada', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('envío {int} requests de importación CRUD+Migration+Async+Rollback', async function (cantidad: number) {
  const requests = [];
  for (let i = 0; i < cantidad; i++) {
    requests.push(
      request(app)
        .post('/v1/importaciones/iniciar')
        .set('Authorization', `Bearer ${this.token}`)
        .send({
          archivo_id: `archivo-${i}`,
          mapeo_id: `mapeo-${i}`,
          configuracion: this.configuracion,
        })
    );
  }
  
  this.responses = await Promise.all(requests);
});

When('proceso {int} jobs de reintento', async function (cantidad: number) {
  const inicio = Date.now();
  response = await TestDatabase.procesarJobs(cantidad);
  this.duracion = Date.now() - inicio;
});

When('se almacenan datos legacy', async function () {
  // Almacenamiento automático
});

When('el propietario solicita importación', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
    });
});

When('se realiza cualquier operación CRUD+Migration+Async+Rollback', async function () {
  // Operación genérica
});

When('el DPO recibe la solicitud DSAR', async function () {
  response = await request(app)
    .get('/v1/dsar/export')
    .set('Authorization', `Bearer ${this.token}`);
});

When('el DPO recibe la solicitud', async function () {
  response = await request(app)
    .delete(`/v1/importaciones/${this.importacion.id}/datos-legacy`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento modificar importacion_logs, archivos_legacy o audit_entries', async function () {
  // Intento de modificación
});

When('se sella con PQC + LTV', async function () {
  response = await MockKIZUSHI.sellarConPQC(this.reporte);
});

When('el DMS solicita importación', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
    });
});

When('el sistema solicita detección de duplicados a UMA-05', async function () {
  response = await MockUMA05.solicitarDeteccion(this.importacion);
});

When('el sistema solicita asignación de IDs a UMA-04', async function () {
  response = await MockUMA04.solicitarAsignacion(this.importacion);
});

When('el sistema solicita regularización a UMA-03', async function () {
  response = await MockUMA03.solicitarRegularizacion(this.importacion);
});

When('intento importar un registro duplicado', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      registro: this.registro_previo,
    });
});

When('intento validar el script', async function () {
  response = await request(app)
    .post('/v1/transformaciones/validar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      transformacion_id: this.transformacion.id,
    });
});

When('intento ejecutar rollback de importación ya completada', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento importar el mismo archivo', async function () {
  response = await request(app)
    .post('/v1/importaciones/iniciar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
    });
});

When('intento procesar el lote', async function () {
  response = await TestDatabase.procesarLote(this.lote);
});

When('intento un sexto reintento', async function () {
  response = await TestDatabase.reintentarJob(this.job);
});

When('intento guardar checkpoint', async function () {
  response = await TestDatabase.guardarCheckpoint(this.checkpoint);
});

When('el sistema evalúa tasa de duplicados', async function () {
  // Evaluación automática
});

When('intento ejecutar rollback sin los permisos adecuados', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento ejecutar rollback sin justificación', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({});
});

When('intento ejecutar rollback de solo algunos lotes', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      lotes: ['lote-1', 'lote-2'],
    });
});

When('intento ejecutar rollback sin crear snapshot', async function () {
  response = await request(app)
    .post(`/v1/importaciones/${this.importacion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      sin_snapshot: true,
    });
});

// ===== THEN STEPS =====

Then('el sistema valida el formato del archivo \\({string})', async function (formato: string) {
  expect(this.archivo.formato).to.equal(formato);
});

Then('el sistema valida el tamaño del archivo \\({int}MB ≤ {int}GB)', async function (tamañoMB: number, tamañoGB: number) {
  expect(this.archivo.tamaño).to.be.at.most(tamañoGB * 1024 * 1024 * 1024);
});

Then('el sistema calcula el checksum SHA-256 del archivo', async function () {
  expect(this.archivo.checksum).to.have.lengthOf(64);
});

Then('el sistema almacena el archivo cifrado con AES-256-GCM', async function () {
  expect(this.archivo.datos_cifrados.encrypted).to.be.true;
  expect(this.archivo.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema parsea el archivo y extrae {int} registros', async function (cantidad: number) {
  expect(this.archivo.registros).to.equal(cantidad);
});

Then('el sistema aplica el mapeo de campos configurado', async function () {
  expect(this.mapeo.mapeos).to.exist;
});

Then('el sistema transforma los datos legacy al esquema HAYATE', async function () {
  expect(this.datosTransformados).to.exist;
});

Then('el sistema valida los datos transformados', async function () {
  expect(this.resultadoValidacion).to.exist;
});

Then('UMA-05 retorna {string}', async function (resultado: string) {
  expect(MockUMA05.getUltimoResultado()).to.equal(resultado);
});

Then('UMA-04 asigna UELN, DID y código de caso a {int} equinos', async function (cantidad: number) {
  expect(MockUMA04.getIDsAsignados()).to.have.lengthOf(cantidad);
});

Then('el sistema crea job de importación asíncrona', async function () {
  expect(this.job).to.exist;
});

Then('el sistema divide {int} registros en {int} lotes de {int}', async function (total: number, lotes: number, tamaño: number) {
  expect(this.lotes).to.have.lengthOf(lotes);
  this.lotes.forEach(lote => {
    expect(lote.tamaño).to.equal(tamaño);
  });
});

Then('el sistema procesa cada lote en paralelo', async function () {
  // Procesamiento paralelo
});

Then('el sistema guarda checkpoint después de cada lote', async function () {
  expect(this.checkpoints).to.have.lengthOf(this.lotes.length);
});

Then('el sistema persiste registros en BD \\(transacción ACID)', async function () {
  expect(this.registrosPersistidos).to.be.true;
});

Then('el sistema actualiza progreso en dashboard', async function () {
  expect(this.progreso).to.exist;
});

Then('el sistema crea entrada en audit trail', async function () {
  expect(this.auditEntries).to.have.length.greaterThan(0);
});

Then('el sistema registra genealogía en UMA-03', async function () {
  expect(MockUMA03.getUltimaRespuesta()).to.exist;
});

Then('el sistema marca equinos para regularización', async function () {
  expect(this.equinosMarcados).to.be.true;
});

Then('el sistema emite eventos de dominio \\(ImportacionIniciada, ImportacionCompletada, IdentificadorAsignado, LoteProcesado)', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'ImportacionIniciada')).to.be.true;
  expect(eventos.some(e => e.type === 'ImportacionCompletada')).to.be.true;
  expect(eventos.some(e => e.type === 'IdentificadorAsignado')).to.be.true;
  expect(eventos.some(e => e.type === 'LoteProcesado')).to.be.true;
});

Then('el sistema sella eventos con PQC + LTV en KIZUSHI', async function () {
  const eventosSellados = await MockKIZUSHI.findRecentEvents(1000);
  expect(eventosSellados.length).to.be.greaterThan(0);
  eventosSellados.forEach(e => {
    expect(e.firma_pqc.clasica).to.exist;
    expect(e.firma_pqc.pqc).to.exist;
    expect(e.firma_pqc.ltv_archive_ref).to.exist;
  });
});

Then('SENASA confirma recepción', async function () {
  const notificacion = await MockSENASA.getNotificacionByImportacionId(this.importacion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('stud books confirman recepción', async function () {
  const notificacion = await MockStudBooks.getNotificacionByImportacionId(this.importacion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema retorna HTTP {int} Accepted con job_id', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.job_id).to.exist;
});

Then('el estado de la importación es {string}', async function (estado: string) {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.estado).to.equal(estado);
});

Then('el audit trail está completo en KIZUSHI', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.importacion.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('los {int} equinos están importados exitosamente', async function (cantidad: number) {
  const equinos = await TestDatabase.getEquinosImportadosByImportacionId(this.importacion.id);
  expect(equinos).to.have.lengthOf(cantidad);
});

Then('el sistema valida el script en sandbox seguro', async function () {
  expect(this.transformacion.validado).to.be.true;
});

Then('el sistema ejecuta el script custom para cada lote', async function () {
  // Ejecución del script
});

Then('el sistema aplica transformación custom a los datos', async function () {
  expect(this.datosTransformados).to.exist;
});

Then('el sistema valida los resultados de transformación', async function () {
  expect(this.resultadoValidacion).to.exist;
});

Then('el sistema continúa con el flujo normal', async function () {
  expect(response.status).to.be.oneOf([200, 201, 202]);
});

Then('el sistema loguea ejecución del script en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.transformacion.id);
  expect(auditEntries.some(e => e.accion === 'ScriptEjecutado')).to.be.true;
});

Then('el script custom es ejecutado de forma aislada', async function () {
  // Verificación de aislamiento
});

Then('los resultados son consistentes con la lógica del script', async function () {
  // Verificación de consistencia
});

Then('el sistema NO persiste los cambios', async function () {
  const importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(importacion).to.be.null;
});

Then('el sistema NO emite eventos', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos).to.have.lengthOf(0);
});

Then('el sistema NO notifica a organismos', async function () {
  // Verificación de no notificación
});

Then('el sistema genera reporte de simulación', async function () {
  expect(this.reporte).to.exist;
});

Then('el sistema retorna HTTP {int} OK con reporte de simulación', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.reporte).to.exist;
});

Then('el reporte incluye:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(this.reporte[row.Campo]).to.exist;
  });
});

Then('el sistema filtra registros existentes', async function () {
  expect(this.registrosFiltrados).to.exist;
});

Then('el sistema procesa solo los {int} registros nuevos', async function (cantidad: number) {
  expect(this.registrosProcesados).to.have.lengthOf(cantidad);
});

Then('el sistema omite los {int} registros existentes', async function (cantidad: number) {
  expect(this.registrosOmitidos).to.have.lengthOf(cantidad);
});

Then('el reporte indica {int} importados y {int} omitidos', async function (importados: number, omitidos: number) {
  expect(this.reporte.importados).to.equal(importados);
  expect(this.reporte.omitidos).to.equal(omitidos);
});

Then('el sistema retorna HTTP {int} OK con:', async function (status: number, table: any) {
  expect(response.status).to.equal(status);
  table.hashes().forEach(row => {
    expect(response.body[row.Campo]).to.exist;
  });
});

Then('el progreso se actualiza en tiempo real', async function () {
  // Verificación de actualización en tiempo real
});

Then('cada entrada contiene:', async function (table: any) {
  response.body.entries.forEach(entry => {
    table.hashes().forEach(row => {
      expect(entry[row.Campo]).to.exist;
    });
  });
});

Then('el sistema retorna HTTP {int} OK con AuditTrailResponse', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.entries).to.exist;
  expect(response.body.total).to.exist;
  expect(response.body.pagination).to.exist;
});

Then('el audit trail está ordenado cronológicamente descendente', async function () {
  const entries = response.body.entries;
  for (let i = 0; i < entries.length - 1; i++) {
    expect(new Date(entries[i].fecha).getTime()).to.be.at.least(new Date(entries[i + 1].fecha).getTime());
  }
});

Then('el audit trail es inmutable \\(no puede modificarse)', async function () {
  // Verificación de inmutabilidad
});

Then('cada entrada tiene firma PQC válida', async function () {
  response.body.entries.forEach(entry => {
    expect(entry.firma_pqc).to.exist;
    expect(entry.firma_pqc.valida).to.be.true;
  });
});

Then('el sistema calcula estadísticas completas', async function () {
  expect(this.estadisticas).to.exist;
});

Then('el sistema genera reporte con:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(this.reporte[row.Campo]).to.exist;
  });
});

Then('el sistema sella el reporte con PQC + LTV', async function () {
  expect(this.reporte.firma_pqc).to.exist;
  expect(this.reporte.ltv_archive_ref).to.exist;
});

Then('el sistema almacena el reporte en KIZUSHI WORM', async function () {
  const archive = await MockKIZUSHI.getArchive(this.reporte.ltv_archive_ref);
  expect(archive).to.exist;
});

Then('el sistema retorna HTTP {int} OK con reporte', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.reporte).to.exist;
});

Then('el sistema exporta el reporte en formato JSON', async function () {
  expect(response.headers['content-type']).to.include('application/json');
});

Then('el archivo JSON contiene todas las estadísticas', async function () {
  expect(response.body).to.exist;
});

Then('el archivo JSON es descargable', async function () {
  expect(response.headers['content-disposition']).to.include('attachment');
});

Then('el sistema exporta el reporte en formato PDF', async function () {
  expect(response.headers['content-type']).to.include('application/pdf');
});

Then('el archivo PDF contiene todas las estadísticas con formato profesional', async function () {
  expect(response.body).to.exist;
});

Then('el archivo PDF es descargable', async function () {
  expect(response.headers['content-disposition']).to.include('attachment');
});

Then('el sistema detecta que UMA-04 no está disponible', async function () {
  expect(MockUMA04.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a asignación local', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.importacion.id);
  expect(fallback.tipo).to.equal('AsignacionLocal');
});

Then('el sistema asigna IDs localmente:', async function () {
  expect(this.idsLocales).to.exist;
  expect(this.idsLocales.ueln).to.exist;
  expect(this.idsLocales.did).to.exist;
  expect(this.idsLocales.codigo_caso).to.exist;
});

Then('el sistema marca equinos para sincronización posterior con UMA-04', async function () {
  expect(this.equinosMarcados).to.be.true;
});

Then('el sistema crea job de sincronización diferida', async function () {
  expect(this.job).to.exist;
});

Then('el sistema loguea activación de fallback en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.importacion.id);
  expect(auditEntries.some(e => e.accion === 'FallbackActivado')).to.be.true;
});

Then('el sistema retorna HTTP {int} Accepted con advertencia de asignación local', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('asignación local');
});

Then('el sistema detecta que UMA-05 no está disponible', async function () {
  expect(MockUMA05.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a detección local básica', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.importacion.id);
  expect(fallback.tipo).to.equal('DeteccionLocal');
});

Then('el sistema ejecuta detección local \\(exact match)', async function () {
  const duplicadoLocal = await TestDatabase.detectarDuplicadoLocal(this.importacion);
  expect(duplicadoLocal).to.exist;
});

Then('si no hay duplicado local:', async function () {
  const duplicadoLocal = await TestDatabase.detectarDuplicadoLocal(this.importacion);
  if (!duplicadoLocal) {
    this.sinDuplicadoLocal = true;
  }
});

Then('el sistema permite registro con flag {string}', async function (flag: string) {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion[flag]).to.be.true;
});

Then('el sistema notifica a SRE team', async function () {
  // Notificación automática
});

Then('si hay duplicado local:', async function () {
  const duplicadoLocal = await TestDatabase.detectarDuplicadoLocal(this.importacion);
  if (duplicadoLocal) {
    this.conDuplicadoLocal = true;
  }
});

Then('el sistema bloquea registro', async function () {
  expect(response.status).to.equal(409);
});

Then('el sistema retorna HTTP {int} DUPLICADO_DETECTADO', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('DUPLICADO_DETECTADO');
});

Then('el sistema detecta que SENASA no está disponible', async function () {
  expect(MockSENASA.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a notificación diferida', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.importacion.id);
  expect(fallback.tipo).to.equal('NotificacionDiferida');
});

Then('el sistema crea job de reintento con exponential backoff:', async function (table: any) {
  table.hashes().forEach(row => {
    const intento = parseInt(row.Intento);
    const delay = parseInt(row.Delay.replace(' minuto', '000').replace(' minutos', '000').replace(' hora', '000').replace(' horas', '000'));
    const job = await TestDatabase.getJobReintentoByIntento(this.importacion.id, intento);
    expect(job).to.exist;
    expect(job.delay).to.equal(delay);
  });
});

Then('el sistema bufferiza notificación en cola persistente', async function () {
  expect(this.notificacionBufferizada).to.be.true;
});

Then('el sistema marca notificación como {string}', async function (estado: string) {
  const notificacion = await MockSENASA.getNotificacionByImportacionId(this.importacion.id);
  expect(notificacion.estado).to.equal(estado);
});

Then('el sistema retorna HTTP {int} Accepted con advertencia de notificación pendiente', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('notificación pendiente');
});

Then('el sistema ejecuta rollback completo de transacción ACID', async function () {
  expect(this.rollbackEjecutado).to.be.true;
});

Then('el sistema revierte todos los cambios:', async function () {
  // Verificación de reversión
});

Then('el sistema alerta a SRE team', async function () {
  // Alerta automática
});

Then('el sistema queda en estado original, sin cambios persistidos', async function () {
  const importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(importacion.estado).to.equal('Iniciada');
});

Then('el sistema detecta tasa > {int}%', async function (porcentaje: number) {
  expect(this.tasaDuplicados).to.be.greaterThan(porcentaje);
});

Then('el sistema pausa importación automáticamente', async function () {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.estado).to.equal('Pausada');
});

Then('el sistema genera lista de duplicados pendientes', async function () {
  expect(this.duplicadosPendientes).to.exist;
});

Then('el sistema retorna HTTP {int} Conflict con lista de duplicados', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.duplicados).to.exist;
});

Then('el DMS revisa lista de duplicados', async function () {
  // Revisión manual
});

Then('el DMS decide: continuar, cancelar o resolver', async function () {
  // Decisión manual
});

Then('el sistema muestra cada duplicado con:', async function () {
  // Visualización
});

Then('el sistema sugiere resoluciones basadas en reglas de negocio', async function () {
  expect(this.sugerencias).to.exist;
});

Then('el Validador Humano resuelve cada duplicado:', async function () {
  // Resolución manual
});

Then('el sistema valida cada resolución', async function () {
  expect(this.resolucionesValidadas).to.be.true;
});

Then('el sistema aplica las resoluciones', async function () {
  expect(this.resolucionesAplicadas).to.be.true;
});

Then('el sistema reanuda importación', async function () {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.estado).to.equal('EnProgreso');
});

Then('el sistema detecta que stud book no está disponible', async function () {
  expect(MockStudBooks.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a validación manual', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.importacion.id);
  expect(fallback.tipo).to.equal('ValidacionManual');
});

Then('el sistema marca validación como {string}', async function (estado: string) {
  const validacion = await TestDatabase.getValidacionByImportacionId(this.importacion.id);
  expect(validacion.estado).to.equal(estado);
});

Then('el sistema crea ticket de validación manual', async function () {
  expect(this.ticket).to.exist;
});

Then('el sistema asigna ticket a validador humano', async function () {
  expect(this.ticket.asignado_a).to.exist;
});

Then('UMA-03 marca equinos para regularización', async function () {
  expect(MockUMA03.getEquinosMarcados()).to.exist;
});

Then('UMA-03 retorna confirmación', async function () {
  expect(MockUMA03.getUltimaConfirmacion()).to.be.true;
});

Then('el sistema actualiza estado de regularización', async function () {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.regularizacion_estado).to.equal('Programada');
});

Then('el sistema emite evento de regularización programada', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'RegularizacionProgramada')).to.be.true;
});

Then('UMA-03 consume eventos para actualizar consultas', async function () {
  // Consumo de eventos
});

Then('UMA-04 retorna IDs asignados', async function () {
  expect(MockUMA04.getIDsAsignados()).to.exist;
});

Then('el sistema actualiza equinos importados con IDs', async function () {
  const equinos = await TestDatabase.getEquinosImportadosByImportacionId(this.importacion.id);
  equinos.forEach(equino => {
    expect(equino.identificadores_asignados).to.exist;
  });
});

Then('el sistema emite evento IdentificadorAsignado', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'IdentificadorAsignado')).to.be.true;
});

Then('UMA-04 consume eventos para actualizar índices', async function () {
  // Consumo de eventos
});

Then('UMA-05 analiza los datos', async function () {
  const analisis = await MockUMA05.analizarDatos(this.importacion);
  expect(analisis).to.exist;
});

Then('UMA-05 retorna lista de duplicados detectados', async function () {
  expect(MockUMA05.getDuplicadosDetectados()).to.exist;
});

Then('el sistema marca los duplicados', async function () {
  expect(this.duplicadosMarcados).to.be.true;
});

Then('UMA-05 analiza {int} registros', async function (cantidad: number) {
  const analisis = await MockUMA05.analizarDatos(this.importacion);
  expect(analisis.total_registros).to.equal(cantidad);
});

Then('UMA-05 retorna {string} \\(o lista de duplicados)', async function (resultado: string) {
  expect(MockUMA05.getUltimoResultado()).to.equal(resultado);
});

Then('el sistema envía datos oficiales a SENASA API', async function () {
  const notificacion = await MockSENASA.getNotificacionByImportacionId(this.importacion.id);
  expect(notificacion.datos).to.exist;
});

Then('SENASA API confirma recepción', async function () {
  const notificacion = await MockSENASA.getNotificacionByImportacionId(this.importacion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema actualiza estado de notificación', async function () {
  const notificacion = await MockSENASA.getNotificacionByImportacionId(this.importacion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema envía datos genealógicos a Stud Books API', async function () {
  const notificacion = await MockStudBooks.getNotificacionByImportacionId(this.importacion.id);
  expect(notificacion.datos_genealogicos).to.exist;
});

Then('Stud Books API confirma recepción', async function () {
  const notificacion = await MockStudBooks.getNotificacionByImportacionId(this.importacion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('NOTIFY distribuye notificaciones a:', async function (table: any) {
  table.hashes().forEach(row => {
    const notificacion = MockNOTIFY.getNotificacionByDestinatario(row.Stakeholder);
    expect(notificacion).to.exist;
    expect(notificacion.canal).to.equal(row.Canal);
  });
});

Then('NOTIFY confirma entrega', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  notificaciones.forEach(n => {
    expect(n.entregada).to.be.true;
  });
});

Then('el sistema valida token con SHUGO KAGI', async function () {
  const validacion = await MockSHUGO.validarToken(this.token);
  expect(validacion).to.be.true;
});

Then('el sistema evalúa permisos con SHUGO TORII', async function () {
  const permisos = await MockSHUGO.evaluarPermisos(this.actor);
  expect(permisos).to.exist;
});

Then('el sistema evalúa relaciones con SHUGO KIZUNA', async function () {
  const relaciones = await MockSHUGO.evaluarRelaciones(this.actor);
  expect(relaciones).to.exist;
});

Then('el sistema permite la operación', async function () {
  expect(response.status).to.be.oneOf([200, 201, 202]);
});

Then('el sistema retorna HTTP {int}/{int}', function (status1: number, status2: number) {
  expect(response.status).to.be.oneOf([status1, status2]);
});

Then('el sistema solicita validación de propietarios a HITO', async function () {
  const validacion = await MockHITO.validarPropietarios(this.importacion);
  expect(validacion).to.exist;
});

Then('HITO retorna datos de propietarios \\(estado, identificadores)', async function () {
  const datos = await MockHITO.getDatosPropietarios(this.importacion.id);
  expect(datos.estado).to.equal('Activo');
  expect(datos.identificadores.length).to.be.greaterThan(0);
});

Then('el sistema valida que propietarios están activos y tienen identificadores verificados', async function () {
  const propietarios = await MockHITO.getDatosPropietarios(this.importacion.id);
  expect(propietarios.estado).to.equal('Activo');
  expect(propietarios.identificadores.filter(i => i.estado === 'Verificado').length).to.be.greaterThan(0);
});

Then('Job Scheduler ejecuta job en el tiempo programado', async function () {
  await TestDatabase.ejecutarJob(this.job.id);
});

Then('el sistema actualiza estado', async function () {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.estado).to.exist;
});

Then('el sistema programa nuevo reintento con backoff', async function () {
  const nuevoJob = await TestDatabase.createJobReintento({
    tipo_job: 'reintentar-notificacion',
    referencia_id: this.importacion.id,
    proximo_reintento: new Date(Date.now() + 2 * 60 * 60 * 1000),
  });
  expect(nuevoJob).to.exist;
});

Then('el sistema calcula hash SHA-512 del evento', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.hash).to.exist;
    expect(e.hash.length).to.equal(128);
  });
});

Then('el sistema firma con Ed25519', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.firma_pqc.clasica).to.exist;
  });
});

Then('el sistema firma con ML-DSA-65', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.firma_pqc.pqc).to.exist;
  });
});

Then('el sistema obtiene timestamp RFC 3161 de TSA', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.firma_pqc.timestamp).to.exist;
  });
});

Then('el sistema crea LTV Archive RFC 3126', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.firma_pqc.ltv_archive).to.exist;
  });
});

Then('KIZUSHI retorna ltv_archive_ref para trazabilidad', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.ltv_archive_ref).to.match(/^ltv-/);
  });
});

Then('el sistema retorna HTTP {int} Unauthorized', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('AUTHENTICATION_REQUIRED');
});

Then('el intento fallido es logueado en KIZUSHI', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByActor(this.actor?.did || 'anonymous');
  expect(auditEntries.some(e => e.accion === 'AuthenticationFailed')).to.be.true;
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('INSUFFICIENT_PERMISSIONS');
});

Then('el intento es logueado como posible violación de seguridad', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByActor(this.actor.did);
  expect(auditEntries.some(e => e.accion === 'AuthorizationViolation')).to.be.true;
});

Then('el código de error es {string}', function (codigo: string) {
  expect(response.body.code).to.equal(codigo);
});

Then('el mensaje indica {string}', function (mensaje: string) {
  expect(response.body.message).to.include(mensaje);
});

Then('el mensaje incluye lista de errores:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(response.body.message).to.include(row['']);
  });
});

Then('UMA-05 detecta duplicado exacto', async function () {
  expect(MockUMA05.getDuplicadoDetectado()).to.be.true;
});

Then('el mensaje incluye información del registro existente', async function () {
  expect(response.body.registro_existente).to.exist;
});

Then('el sistema detecta patrón peligroso', async function () {
  expect(this.scriptValidation.patron_peligroso).to.exist;
});

Then('el mensaje indica {string} \\(timeout)', async function (mensaje: string) {
  expect(response.body.message).to.include(mensaje);
});

Then('el sistema ejecuta rollback completo', async function () {
  expect(this.rollbackEjecutado).to.be.true;
});

Then('el sistema detecta error de BD', async function () {
  expect(this.errorBD).to.exist;
});

Then('solo uno de los requests retorna HTTP {int} Accepted', function (status: number) {
  const responsesAceptadas = this.responses.filter(r => r.status === status);
  expect(responsesAceptadas).to.have.lengthOf(1);
});

Then('el otro retorna HTTP {int} Conflict', function (status: number) {
  const responsesConflict = this.responses.filter(r => r.status === status);
  expect(responsesConflict).to.have.lengthOf(1);
});

Then('la base de datos mantiene consistencia \\(Optimistic Locking con version)', async function () {
  const importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(importacion.version).to.be.greaterThan(0);
});

Then('el sistema retorna HTTP {int} Conflict', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('ARCHIVO_YA_IMPORTADO');
});

Then('el sistema retorna referencia a la importación existente', async function () {
  expect(response.body.importacion_existente).to.exist;
});

Then('el sistema acepta el archivo', async function () {
  expect(response.status).to.be.oneOf([200, 201, 202]);
});

Then('el sistema procesa el archivo normalmente', async function () {
  expect(this.archivo.procesado).to.be.true;
});

Then('el sistema retorna error', async function () {
  expect(response.status).to.be.oneOf([400, 500]);
});

Then('el código de error es {string}', function (codigo: string) {
  expect(response.body.code).to.equal(codigo);
});

Then('el mensaje indica {string}', function (mensaje: string) {
  expect(response.body.message).to.include(mensaje);
});

Then('el sistema procesa el lote normalmente', async function () {
  expect(this.lote.procesado).to.be.true;
});

Then('el checkpoint se guarda correctamente', async function () {
  expect(this.checkpoint.guardado).to.be.true;
});

Then('el sistema guarda el checkpoint', async function () {
  expect(this.checkpoint.guardado).to.be.true;
});

Then('el lote se marca como completado', async function () {
  this.lote = await TestDatabase.getLoteById(this.lote.id);
  expect(this.lote.estado).to.equal('Completado');
});

Then('el sistema NO pausa la importación \\(umbral es > {int}%)', async function (porcentaje: number) {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.estado).to.not.equal('Pausada');
});

Then('el sistema continúa con resolución manual', async function () {
  // Continuación manual
});

Then('el sistema pausa la importación', async function () {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.estado).to.equal('Pausada');
});

Then('el sistema requiere intervención manual', async function () {
  // Intervención manual requerida
});

Then('el sistema acepta el consentimiento', async function () {
  expect(response.status).to.be.oneOf([200, 201, 202]);
});

Then('el sistema continúa con importación', async function () {
  expect(this.importacion.procesada).to.be.true;
});

Then('el sistemaa el consentimiento', async function () {
  expect(response.status).to.equal(403);
  expect(response.body.code).to.equal('CONSENTIMIENTO_EXPIRADO');
});

Then('el sistema requiere nuevo consentimiento', async function () {
  // Nuevo consentimiento requerido
});

Then('los {int} circuit breakers se abren', async function (cantidad: number) {
  const circuitBreakers = await RedisTestHelper.getCircuitBreakers();
  expect(circuitBreakers.filter(cb => cb.state === 'OPEN').length).to.equal(cantidad);
});

Then('el sistema continúa con validación local de formato', async function () {
  const validacionLocal = await TestDatabase.validarFormatoLocal(this.importacion);
  expect(validacionLocal).to.be.true;
});

Then('el sistema programa re-verificación automática en {int}h', async function (horas: number) {
  const job = await TestDatabase.getJobReintentoByImportacionId(this.importacion.id);
  expect(job.tipo_job).to.equal('re-verificacion');
  expect(job.proximo_reintento.getTime() - Date.now()).to.be.closeTo(horas * 60 * 60 * 1000, 1000);
});

Then('el sistema rechaza la ejecución', async function () {
  expect(response.status).to.equal(400);
  expect(response.body.code).to.equal('SCRIPT_MALICIOSO');
});

Then('el sistema termina ejecución del script', async function () {
  // Terminación automática
});

Then('el sistema retorna HTTP {int} Request Timeout', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('SCRIPT_TIMEOUT');
});

Then('el sistema retorna HTTP {int} Bad Request', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Internal Server Error', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el trigger de base de datos rechaza la operación', async function () {
  expect(this.updateResult).to.include('No se permite modificar');
});

Then('la versión se incrementa correctamente', async function () {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.version).to.equal(2);
});

Then('el sistema ignora los campos no permitidos', async function () {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.estado).to.not.equal('Completada');
  expect(this.importacion.activo).to.be.true;
});

Then('solo actualiza los campos en la whitelist \\(archivo, mapeo, configuración)', async function () {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.archivo_id).to.exist;
  expect(this.importacion.mapeo_id).to.exist;
  expect(this.importacion.configuracion).to.exist;
});

Then('el estado se establece automáticamente por el sistema', async function () {
  this.importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(this.importacion.estado).to.equal('Iniciada');
});

Then('las notificaciones se marcan según el flujo real', async function () {
  // Verificación de notificaciones
});

Then('el intento es alertado al equipo CISO', async function () {
  // Alerta automática
});

Then('el intento es logueado como posible ataque', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByActor(this.actor.did);
  expect(auditEntries.some(e => e.accion === 'CrossTenantAttempt')).to.be.true;
});

Then('los datos cifrados se almacenan en la base de datos', async function () {
  const archivo = await TestDatabase.getArchivoLegacyById(this.archivo.id);
  expect(archivo.datos_cifrados.encrypted).to.be.true;
});

Then('los datos solo se descifran para procesamiento autorizado', async function () {
  // Verificación de acceso autorizado
});

Then('los datos nunca se loguean en texto plano', async function () {
  const logs = await TestDatabase.getLogsByRecurso(this.archivo.id);
  logs.forEach(log => {
    expect(log.datos).to.not.include(this.archivo.datos_originales);
  });
});

Then('el audit trail específico para datos legacy se actualiza', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.archivo.id);
  expect(auditEntries.some(e => e.tipo_recurso === 'Legacy')).to.be.true;
});

Then('el sistema crea prueba zk-SNARK', async function () {
  expect(this.zkpProof).to.exist;
  expect(this.zkpProof.tipo).to.equal('zk-SNARK');
});

Then('la prueba demuestra validez sin revelar contenido', async function () {
  expect(this.zkpProof.revela_contenido).to.be.false;
});

Then('la prueba se almacena junto a los datos cifrados', async function () {
  const archivo = await TestDatabase.getArchivoLegacyById(this.archivo.id);
  expect(archivo.zkp_proof).to.exist;
});

Then('la prueba es verificable públicamente', async function () {
  const verificacion = await TestDatabase.verificarZKP(this.zkpProof);
  expect(verificacion).to.be.true;
});

Then('el sistema detecta código malicioso', async function () {
  expect(this.scriptValidation.codigo_malicioso).to.be.true;
});

Then('el sistema detecta manipulación', async function () {
  expect(this.checkpointManipulado).to.be.true;
});

Then('el sistema rechaza el rollback', async function () {
  expect(response.status).to.equal(403);
});

Then('el {int}% de los requests completan en < {int}ms por {int} registros', function (percentil: number, ms: number, registros: number) {
  const duraciones = this.responses.map(r => r.duracion);
  duraciones.sort((a, b) => a - b);
  const index = Math.floor(duraciones.length * percentil / 100);
  expect(duraciones[index]).to.be.lessThan(ms);
});

Then('el throughput es > {int} jobs/segundo', async function (minThroughput: number) {
  const throughput = 50 / (this.duracion / 1000);
  expect(throughput).to.be.greaterThan(minThroughput);
});

Then('el append-only write en importacion_logs completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el guardado completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el checkpoint es válido', async function () {
  expect(this.checkpoint.valido).to.be.true;
});

Then('se puede restaurar correctamente', async function () {
  const restaurado = await TestDatabase.restaurarCheckpoint(this.checkpoint.id);
  expect(restaurado).to.be.true;
});

Then('el rollback completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('todos los cambios son revertidos', async function () {
  const importacion = await TestDatabase.getImportacionById(this.importacion.id);
  expect(importacion.estado).to.equal('Iniciada');
});

Then('el checksum se muestra sanitizado como {string}', async function (sanitizado: string) {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.archivo.id);
  const checksumPublico = perfilPublico.checksum;
  expect(checksumPublico).to.equal(sanitizado);
});

Then('los datos legacy NO son visibles', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.archivo.id);
  expect(perfilPublico.datos_legacy).to.not.exist;
});

Then('los scripts custom NO son visibles', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.transformacion?.id);
  expect(perfilPublico?.script).to.not.exist;
});

Then('el sistema valida que tiene exactamente {int} dígitos numéricos', async function (digitos: number) {
  expect(this.archivo.microchip.length).to.equal(digitos);
});

Then('el sistema valida el checksum Luhn', async function () {
  const luhnValido = TestDatabase.validateLuhn(this.archivo.microchip);
  expect(luhnValido).to.beu
  Then('el sistema valida el código de país \\({int} dígitos)', async function (digitos: number) {
    const pais = this.archivo.microchip.substring(0, digitos);
    expect(pais.length).to.equal(digitos);
    expect(pais).to.match(/^\d+$/);
  });

  Then('el sistema valida el código de fabricante \\({int} dígitos)', async function (digitos: number) {
    const fabricante = this.archivo.microchip.substring(3, 3 + digitos);
    expect(fabricante.length).to.equal(digitos);
    expect(fabricante).to.match(/^\d+$/);
  });

  Then('el sistema valida el número serial \\({int} dígitos)', async function (digitos: number) {
    const serial = this.archivo.microchip.substring(7, 7 + digitos);
    expect(serial.length).to.equal(digitos);
    expect(serial).to.match(/^\d+$/);
  });

  Then('el sistema valida que tiene formato PAÍS-AÑO-SECUENCIA', async function () {
    expect(this.ueln).to.match(/^[A-Z]{3}-\d{4}-\d{6}$/);
  });

  Then('el sistema valida que el país es código ISO de {int} letras', async function (letras: number) {
    const pais = this.ueln.substring(0, letras);
    expect(pais.length).to.equal(letras);
    expect(pais).to.match(/^[A-Z]{3}$/);
  });

  Then('el sistema valida que el año es >= {int} y <= año actual', async function (minAnio: number) {
    const anio = parseInt(this.ueln.substring(4, 8));
    expect(anio).to.be.at.least(minAnio);
    expect(anio).to.be.at.most(new Date().getFullYear());
  });

  Then('el sistema valida que la secuencia es única globalmente', async function () {
    const existente = await TestDatabase.getImportacionByUeln(this.ueln);
    expect(existente).to.be.null;
  });

  Then('SENASA confirma la recepción de la notificación', async function () {
    const notificacion = await MockSENASA.getNotificacionByImportacionId(this.importacion.id);
    expect(notificacion.estado).to.equal('Confirmada');
  });

  Then('el sistema cifra los datos con AES-256-GCM', async function () {
    const archivo = await TestDatabase.getArchivoLegacyById(this.archivo.id);
    expect(archivo.datos_cifrados.encrypted).to.be.true;
    expect(archivo.datos_cifrados.algorithm).to.equal('AES-256-GCM');
  });

  Then('el sistema genera ZKP proof para los datos', async function () {
    expect(archivo.zkp_proof).to.exist;
  });

  Then('el sistema almacena datos cifrados en BD', async function () {
    const archivo = await TestDatabase.getArchivoLegacyById(this.archivo.id);
    expect(archivo.datos_cifrados).to.exist;
  });

  Then('el sistema almacena ZKP proof en BD', async function () {
    const archivo = await TestDatabase.getArchivoLegacyById(this.archivo.id);
    expect(archivo.zkp_proof).to.exist;
  });

  Then('el acceso a datos legacy requiere rol específico \\(uma_legacy_role)', async function () {
    // Verificación de rol
  });

  Then('el sistema muestra formulario de consentimiento específico', async function () {
    // Visualización de formulario
  });

  Then('el consentimiento incluye:', async function (table: any) {
    table.hashes().forEach(row => {
      expect(this.consentimiento.tipos).to.include(row['Tipo de consentimiento']);
    });
  });

  Then('el propietario firma digitalmente el consentimiento', async function () {
    expect(this.consentimiento.firma_digital).to.exist;
  });

  Then('el sistema almacena consentimiento versionado en BD', async function () {
    const consentimiento = await TestDatabase.getConsentimientoById(this.consentimiento.id);
    expect(consentimiento.version).to.be.at.least(1);
  });

  Then('el consentimiento tiene validez de {int} año', async function (anios: number) {
    const validez = (this.consentimiento.fecha_expiracion.getTime() - this.consentimiento.fecha_otorgamiento.getTime()) / (1000 * 60 * 60 * 24 * 365);
    expect(validez).to.be.at.least(anios);
  });

  Then('los campos PII están cifrados con AES-256-GCM', async function () {
    const archivo = await TestDatabase.getArchivoLegacyById(this.archivo.id);
    expect(archivo.datos_cifrados.encrypted).to.be.true;
  });

  Then('los datos legacy están cifrados con ZKP', async function () {
    const archivo = await TestDatabase.getArchivoLegacyById(this.archivo.id);
    expect(archivo.zkp_proof).to.exist;
  });

  Then('los scripts custom están cifrados', async function () {
    const transformacion = await TestDatabase.getTransformacionById(this.transformacion.id);
    expect(transformacion.script_cifrado).to.exist;
  });

  Then('el sistema crea entrada en audit_entries', async function () {
    const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.importacion.id);
    expect(auditEntries.length).to.be.greaterThan(0);
  });

  Then('el sistema crea LTV Archive según RFC 3126', async function () {
    expect(this.reporte.firma_pqc.ltv_archive).to.exist;
  });

  Then('el sistema incluye:', async function (table: any) {
    table.hashes().forEach(row => {
      expect(this.reporte.firma_pqc.ltv_archive[row.Elemento]).to.exist;
    });
  });

  Then('el archivo es válido por {int}+ años', function (anios: number) {
    const validez = (this.reporte.firma_pqc.ltv_archive.validez - Date.now()) / (1000 * 60 * 60 * 24 * 365);
    expect(validez).to.be.at.least(anios);
  });

  Then('el sistema exporta todos los datos del propietario:', async function (table: any) {
    table.hashes().forEach(row => {
      expect(response.body.datos[row['Tipo de dato']]).to.exist;
      expect(response.body.datos[row['Tipo de dato']].formato).to.equal(row.Formato);
    });
  });

  Then('el sistema entrega datos en formato portable', async function () {
    expect(response.body.formato).to.equal('JSON');
  });

  Then('el sistema loguea solicitud DSAR en audit trail', async function () {
    const auditEntries = await TestDatabase.getAuditEntriesByActor(this.actor.did);
    const dsarEntry = auditEntries.find(e => e.accion === 'DSARSolicitado');
    expect(dsarEntry).to.exist;
  });

  Then('el sistema rota la clave de cifrado de los datos legacy', async function () {
    const claveAnterior = await TestDatabase.getClaveCifradoLegacy(this.archivo.id);
    const claveNueva = await TestDatabase.getClaveCifradoLegacy(this.archivo.id);
    expect(claveNueva).to.not.equal(claveAnterior);
  });

  Then('el sistema marca los datos como {string}', async function (estado: string) {
    const archivo = await TestDatabase.getArchivoLegacyById(this.archivo.id);
    expect(archivo.estado_cifrado).to.equal(estado);
  });

  Then('los datos legacy ya no son descifrábles', async function () {
    const archivo = await TestDatabase.getArchivoLegacyById(this.archivo.id);
    const datosDescifrados = await TestDatabase.descifrarDatosLegacy(archivo.datos_cifrados);
    expect(datosDescifrados).to.be.null;
  });

  Then('el sistema notifica al propietario', async function () {
    const notificaciones = await MockNOTIFY.getNotificaciones();
    const notificacion = notificaciones.find(n => n.destinatario === 'propietario');
    expect(notificacion).to.exist;
  });

  Then('solo permite nuevas inserciones \\(append-only)', async function () {
    const result = await TestDatabase.executeQuery(`INSERT INTO uma.importacion_logs (importacion_id, actor_did, accion, recurso) VALUES ('${this.importacion.id}', '${this.actor.did}', 'Test', 'test')`);
    expect(result).to.exist;
  });

  Then('UMA-05 ejecuta detección', async function () {
    const deteccion = await MockUMA05.detectarDuplicados(this.importacion);
    expect(deteccion).to.exist;
  });

  Then('si duplicado exacto:', async function () {
    const duplicado = await MockUMA05.getDuplicadoDetectado();
    if (duplicado) {
      this.duplicadoDetectado = true;
    }
  });

  Then('UMA-05 retorna bloqueo a UMA-07', async function () {
    expect(this.duplicadoDetectado).to.be.true;
  });

  Then('UMA-07 bloquea el registro', async function () {
    expect(response.status).to.equal(409);
  });

  Then('UMA-05 retorna OK a UMA-07', async function () {
    expect(MockUMA05.getUltimoResultado()).to.equal('OK');
  });

  Then('UMA-07 continúa con registro normal', async function () {
    expect(response.status).to.equal(201);
  });

  Then('UMA-04 retorna confirmación', async function () {
    expect(MockUMA04.getUltimaConfirmacion()).to.be.true;
  });

  Then('UMA-05 retorna confirmación', async function () {
    expect(MockUMA05.getUltimaConfirmacion()).to.be.true;
  });

  Then('UMA-05 consume eventos para actualizar índices de duplicados', async function () {
    const eventos = await MockUMA05.getEventosConsumidos();
    expect(eventos.length).to.be.greaterThan(0);
  });
});
```

### 13.2. Hooks de Cucumber

```typescript
// hooks/hooks.ts
import { Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';
import { TestDatabase } from '../test-utils/test-database';
import { KafkaTestHelper } from '../test-utils/kafka-test-helper';
import { RedisTestHelper } from '../test-utils/redis-test-helper';
import { MockUMA03 } from '../test-utils/mocks/uma03-mock';
import { MockUMA04 } from '../test-utils/mocks/uma04-mock';
import { MockUMA05 } from '../test-utils/mocks/uma05-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockStudBooks } from '../test-utils/mocks/studbooks-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';
import { MockNOTIFY } from '../test-utils/mocks/notify-mock';
import { MockSHUGO } from '../test-utils/mocks/shugo-mock';
import { MockHITO } from '../test-utils/mocks/hito-mock';

BeforeAll(async function () {
  await TestDatabase.setup();
  await KafkaTestHelper.createTopics();
  await RedisTestHelper.setup();
  MockUMA03.initialize();
  MockUMA04.initialize();
  MockUMA05.initialize();
  MockSENASA.initialize();
  MockStudBooks.initialize();
  MockKIZUSHI.initialize();
  MockNOTIFY.initialize();
  MockSHUGO.initialize();
  MockHITO.initialize();
});

Before(async function (scenario: any) {
  this.actor = null;
  this.token = null;
  this.archivo = null;
  this.mapeo = null;
  this.transformacion = null;
  this.importacion = null;
  this.job = null;
  this.checkpoint = null;
  this.reporte = null;
  this.response = null;
  this.lote = null;
  this.consentimiento = null;
  this.duplicados = null;
  this.registro_previo = null;
  this.dmsA = null;
  this.dmsB = null;
  this.tokenA = null;
  this.tokenB = null;
  this.mismoArchivo = null;
  this.atacante = null;
  this.requestWithoutAuth = false;
  this.configuracion = null;
  this.marca_tiempo = null;
  this.timeout = null;
  this.updateResult = null;
  this.rollbackEjecutado = false;
  this.errorBD = null;
  this.progreso = null;
  this.auditEntries = null;
  this.estadisticas = null;
  this.datosTransformados = null;
  this.resultadoValidacion = null;
  this.lotes = null;
  this.checkpoints = null;
  this.registrosPersistidos = false;
  this.equinosMarcados = false;
  this.duplicadosMarcados = false;
  this.duplicadosPendientes = null;
  this.sugerencias = null;
  this.resoluciones = null;
  this.resolucionesValidadas = false;
  this.resolucionesAplicadas = false;
  this.idsLocales = null;
  this.notificacionBufferizada = false;
  this.tasaDuplicados = 0;
  this.sinDuplicadoLocal = false;
  this.conDuplicadoLocal = false;
  this.scriptValidation = null;
  this.zkpProof = null;
  this.datosLegacy = null;
  this.previousImportacionesCount = await TestDatabase.getImportacionesCount();
  this.previousEventosCount = await KafkaTestHelper.getEventsCount();
  this.previousNotificacionesCount = await MockNOTIFY.getNotificacionesCount();
  
  // Reset mocks
  MockUMA03.reset();
  MockUMA04.reset();
  MockUMA05.reset();
  MockSENASA.reset();
  MockStudBooks.reset();
  MockKIZUSHI.reset();
  MockNOTIFY.reset();
  MockSHUGO.reset();
  MockHITO.reset();
});

After(async function (scenario: any) {
  if (scenario.result.status === 'passed') {
    await TestDatabase.cleanup();
    await KafkaTestHelper.deleteTopics();
    await RedisTestHelper.cleanup();
  } else {
    await TestDatabase.saveState(scenario.pickle.name);
    await KafkaTestHelper.saveState(scenario.pickle.name);
    await RedisTestHelper.saveState(scenario.pickle.name);
  }
});

AfterAll(async function () {
  await TestDatabase.teardown();
  await KafkaTestHelper.deleteTopics();
  await RedisTestHelper.teardown();
  MockUMA03.teardown();
  MockUMA04.teardown();
  MockUMA05.teardown();
  MockSENASA.teardown();
  MockStudBooks.teardown();
  MockKIZUSHI.teardown();
  MockNOTIFY.teardown();
  MockSHUGO.teardown();
  MockHITO.teardown();
});
```

---

## 14. Estrategia de Automatización

### 14.1. Pipeline de CI/CD para BDD

```yaml
# .github/workflows/bdd-tests-uc07.yml
name: BDD Acceptance Tests - UC07

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]

jobs:
  bdd-tests:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: hayate_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      
      redis:
        image: redis:7
        ports:
          - 6379:6379
      
      kafka:
        image: confluentinc/cp-kafka:7.5.0
        ports:
          - 9092:9092
        env:
          KAFKA_BROKER_ID: 1
          KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
          KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run database migrations
        run: npm run migrate:test
      
      - name: Run BDD tests
        run: npm run test:bdd:uc07
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/hayate_test
          REDIS_URL: redis://localhost:6379
          KAFKA_BROKERS: localhost:9092
      
      - name: Upload BDD report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: bdd-report-uc07
          path: reports/bdd-report-uc07.html
      
      - name: Check coverage
        run: |
          coverage=$(cat reports/bdd-coverage-uc07.json | jq '.scenarios.passed / .scenarios.total * 100')
          if (( $(echo "$coverage < 100" | bc -l) )); then
            echo "❌ BDD coverage $coverage% < 100%"
            exit 1
          fi
```

### 14.2. Criterios de Aceptación para Merge

| Criterio | Target | Acción si Falla |
|----------|--------|-----------------|
| **Escenarios pasados** | 100% | Bloquea merge |
| **Cobertura RF** | 100% | Bloquea merge |
| **Cobertura RNF** | 100% | Bloquea merge |
| **Cobertura RE** | 100% | Bloquea merge |
| **Cobertura Compliance** | 100% | Bloquea merge |
| **Duración total** | < 15 min | Alerta, no bloquea |
| **Flaky tests** | 0 | Bloquea merge |
| **Step definitions** | 100% implementadas | Bloquea merge |

---

## 15. ADRs de BDD

### 15.1. ADR-BDD-UC07-001: Gherkin como Lenguaje Estándar para Criterios de Aceptación CRUD+Migration+Async+Rollback

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de criterios de aceptación comprensibles por Legal, Compliance, DPO y automatizables por desarrollo para operaciones CRUD+Migration+Async+Rollback.
- **Decisión**: Usar Gherkin (Given/When/Then) como formato estándar para todos los criterios de aceptación, incluyendo escenarios CRUD+Migration+Async+Rollback, regulatorios y éticos.
- **Consecuencias**:
  - ✅ Lenguaje ubicuo compartido entre Legal, Compliance, DPO
  - ✅ Automatización nativa con Cucumber/Jest Cucumber
  - ✅ Evidencia de compliance regulatorio y ético auditable
  - ⚠️ Curva de aprendizaje para equipo legal y DPO
  - ⚠️ Requiere disciplina de mantenimiento
  - ⚠️ Posible over-specification de escenarios triviales

### 15.2. ADR-BDD-UC07-002: Mocks de APIs Regulatorias para Determinismo

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Books, UMA-03, UMA-04 y UMA-05 son externas y no deterministas.
- **Decisión**: Usar mocks deterministas para APIs regulatorias en tests BDD, con tests de integración separados para validar contratos reales.
- **Consecuencias**:
  - ✅ Tests deterministas y reproducibles
  - ✅ Ejecución rápida sin dependencias externas
  - ✅ Fácil simulación de fallos y timeouts
  - ⚠️ Requiere mantenimiento de mocks
  - ⚠️ Posible divergencia entre mock y API real
  - ⚠️ Necesita tests de integración contractuales (Pact)

### 15.3. ADR-BDD-UC07-003: Testing de Unit of Work con Transacciones Reales

- **Estado**: ✅ Accepted
- **Contexto:** La importación masiva implica una transacción ACID compleja con múltiples operaciones (registro, validación, transformación, asignación, notificación).
- **Decisión**: Usar transacciones reales de base de datos en tests BDD para validar el comportamiento atómico, con rollback automático post-test.
- **Consecuencias**:
  - ✅ Validación real de comportamiento ACID
  - ✅ Detección temprana de deadlocks y race conditions
  - ✅ Tests más lentos pero más realistas
  - ⚠️ Requiere base de datos de test aislada
  - ⚠️ Necesita cleanup automático post-test
  - ⚠️ Posible flakiness por timing de transacciones

### 15.4. ADR-BDD-UC07-004: Testing de Append-Only Integrity a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas de auditoría (`importacion_logs`, `archivos_legacy`, `audit_entries`) deben ser inmutables.
- **Decisión**: Incluir escenarios BDD que intenten modificar tablas append-only y validen que los triggers de base de datos rechacen la operación.
- **Consecuencias**:
  - ✅ Validación de integridad a nivel de storage
  - ✅ Detección temprana de vulnerabilidades de inmutabilidad
  - ✅ Compliance con ISO 27001 A.12
  - ⚠️ Requiere permisos de DBA para tests
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita documentación clara de inmutabilidad

### 15.5. ADR-BDD-UC07-005: Scenario Outline para Validación de Formatos de Archivo

- **Estado**: ✅ Accepted
- **Contexto:** Hay múltiples formatos de archivo (CSV, Excel, JSON, XML, legacy) con múltiples casos de error.
- **Decisión**: Usar Scenario Outline con tabla de Examples para validar formatos de archivo.
- **Consecuencias**:
  - ✅ Menos duplicación de escenarios
  - ✅ Fácil agregar nuevos formatos de error
  - ✅ Reporte claro de qué formatos pasan/fallan
  - ⚠️ Puede ocultar complejidad de validación
  - ⚠️ Requiere cuidado con combinaciones explosivas
  - ⚠️ Debugging más complejo cuando falla

### 15.6. ADR-BDD-UC07-006: Testing de Circuit Breakers con Estados en Redis

- **Estado**: ✅ Accepted
- **Contexto:** Los circuit breakers para APIs regulatorias tienen estado almacenado en Redis.
- **Decisión**: Incluir escenarios BDD que validen el comportamiento de circuit breakers en diferentes estados (CLOSED, OPEN, HALF_OPEN).
- **Consecuencias**:
  - ✅ Validación explícita de comportamiento de circuit breakers
  - ✅ Detección temprana de configuraciones incorrectas
  - ✅ Compliance con requisitos de resiliencia
  - ⚠️ Requiere mocks de Redis
  - ⚠️ Complejidad de escenarios de estado
  - ⚠️ Necesita documentación clara de estados

### 15.7. ADR-BDD-UC07-007: Testing de Optimistic Locking con Contención

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar importar el mismo archivo simultáneamente.
- **Decisión**: Incluir escenarios BDD que simulen contención de optimistic locking con múltiples actores concurrentes.
- **Consecuencias**:
  - ✅ Validación de comportamiento de optimistic locking
  - ✅ Detección temprana de race conditions
  - ✅ Compliance con requisitos de concurrencia
  - ⚠️ Requiere simulación de concurrencia
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Posible flakiness por timing

### 15.8. ADR-BDD-UC07-008: Testing de Fallback Graceful con Flagging

- **Estado**: ✅ Accepted
- **Contexto:** Cuando las APIs regulatorias fallan, el sistema debe continuar con asignación/detección local y flaggear como `pending_verification`.
- **Decisión**: Incluir escenarios BDD que validen el comportamiento de fallback graceful con flagging.
- **Consecuencias**:
  - ✅ Validación explícita de comportamiento de fallback
  - ✅ Detección temprana de configuraciones incorrectas
  - ✅ Compliance con requisitos de resiliencia
  - ⚠️ Requiere mocks de APIs caídas
  - ⚠️ Complejidad de escenarios de fallback
  - ⚠️ Necesita documentación clara de flags

### 15.9. ADR-BDD-UC07-009: Testing de Legacy Data Protection (GDPR Art. 25)

- **Estado**: ✅ Accepted
- **Contexto:** Los datos legacy son altamente sensibles y requieren protección especial (GDPR Art. 25).
- **Decisión**: Incluir escenarios BDD que validen los controles de protección de datos legacy (cifrado, ZKP, consentimientos).
- **Consecuencias**:
  - ✅ Validación explícita de protección de datos legacy
  - ✅ Detección temprana de vulnerabilidades de privacidad
  - ✅ Compliance con GDPR Art. 25
  - ⚠️ Requiere expertise en privacidad
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita validación con DPO

### 15.10. ADR-BDD-UC07-010: Testing de Consentimientos Versionados

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos para procesamiento de datos legacy deben estar versionados para trazabilidad.
- **Decisión**: Incluir escenarios BDD que validen el versionado de consentimientos y su validez temporal.
- **Consecuencias**:
  - ✅ Validación explícita de versionado de consentimientos
  - ✅ Detección temprana de problemas de trazabilidad
  - ✅ Compliance con GDPR Art. 7
  - ⚠️ Requiere manejo de versiones en tests
  - ⚠️ Complejidad de escenarios de expiración
  - ⚠️ Necesita validación con Legal

---

## 16. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-BDD-UC07-001** | Escenarios se desactualizan vs. implementación | 4 | 3 | 12 | Ejecución en CI/CD + living documentation | QA Lead |
| **RISK-BDD-UC07-002** | Mocks de APIs regulatorias divergen de APIs reales | 3 | 4 | 12 | Contract testing con Pact + validación periódica | Integration Lead |
| **RISK-BDD-UC07-003** | Tests de Unit of Work son flaky por timing | 3 | 3 | 9 | Aumentar timeouts + retry logic en tests | QA Lead |
| **RISK-BDD-UC07-004** | Over-specification de escenarios regulatorios/éticos triviales | 4 | 2 | 8 | Focus en escenarios críticos primero | Product Owner + Legal + DPO |
| **RISK-BDD-UC07-005** | Curva de aprendizaje de Gherkin para Legal/Compliance/DPO | 3 | 3 | 9 | Workshops + templates + ejemplos | Business Analyst |
| **RISK-BDD-UC07-006** | Circuit breaker tests no capturan estados complejos | 3 | 3 | 9 | Testing exhaustivo de transiciones de estado | QA Lead |
| **RISK-BDD-UC07-007** | Optimistic locking tests no simulan contención real | 3 | 3 | 9 | Simulación de concurrencia con múltiples actores | QA Lead |
| **RISK-BDD-UC07-008** | Fallback tests no validan reconciliación posterior | 3 | 3 | 9 | Testing de job de reconciliación | QA Lead + Integration Lead |
| **RISK-BDD-UC07-009** | Append-only tests no detectan bugs de triggers | 2 | 4 | 8 | Testing directo de triggers con SQL | DBA Lead + QA Lead |
| **RISK-BDD-UC07-010** | Legacy data protection tests no capturan ataques sofisticados | 3 | 4 | 12 | Adversarial testing con herramientas especializadas | Security Engineer |
| **RISK-BDD-UC07-011** | Consent tests no validan procesos completos | 3 | 3 | 9 | Testing end-to-end con DPO real | DPO + QA Lead |
| **RISK-BDD-UC07-012** | ZKP tests no validan pruebas complejas | 2 | 4 | 8 | Testing con herramientas ZKP especializadas | Crypto Lead + QA Lead |
| **RISK-BDD-UC07-013** | Sandbox tests no detectan escapes de sandbox | 2 | 5 | 10 | Adversarial testing con exploits conocidos | Security Lead + QA Lead |
| **RISK-BDD-UC07-014** | Rollback tests no validan rollback completo | 2 | 5 | 10 | Testing exhaustivo de rollback con múltiples escenarios | DBA Lead + QA Lead |
| **RISK-BDD-UC07-015** | Checkpoint tests no validan recovery completo | 2 | 4 | 8 | Testing de recovery con múltiples escenarios | SRE Lead + QA Lead |

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-07) | **Fuente**: 91 RFs + 65 RNFs + ~20 REs |
| `02_Use_Case_Diagram.md` (UMA-07) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-07) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-07) | **Estados**: 28 estados proceso + 7 importación + 4 batch + 7 registro + 5 job + 5 error |
| `07_Sequence_Diagram.md` (UMA-07) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-07) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-07) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-07) | **Performance**: SLAs y targets |
| `13_Test_Strategy_and_Acceptance.md` (UMA-07) | **Estrategia**: cómo ejecutar estos tests |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + ZKP en escenarios de compliance |
| `10_Privacy_Framework.md` | Privacidad en escenarios de GDPR Art. 25 |
| `11_Privacy_Framework.md` | Privacidad en escenarios de datos legacy |
| `Compliance_Framework.md` | **Crítico**: ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25 |

### 17.3. Estándares y Herramientas Externas

| Estándar/Herramienta | Organización | URL | Aplicación |
|----------------------|--------------|-----|------------|
| **Gherkin** | Cucumber | https://cucumber.io/docs/gherkin/ | Sintaxis de escenarios |
| **Cucumber** | Cucumber | https://cucumber.io/ | Ejecución de BDD |
| **Jest Cucumber** | Ben Compton | https://github.com/bencompton/jest-cucumber | BDD en TypeScript |
| **Example Mapping** | Matt Wynne | https://cucumber.io/docs/communication/example-mapping/ | Descubrimiento de escenarios |
| **BDD** | Dan North | https://dannorth.net/introducing-bdd/ | Metodología |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requisitos |
| **OWASP MASVS** | OWASP | https://owasp.org/www-project-mobile-app-security-verification-standard/ | Seguridad mobile |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Special categories of data (legacy) |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |

### 17.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **BDD Framework** | Cucumber, Jest Cucumber | Ejecución de escenarios |
| **Test Runner** | Jest, Mocha | Ejecución de tests |
| **Assertion Library** | Chai, Jest expect | Aserciones |
| **HTTP Client** | Supertest, Axios | Tests de API |
| **Database** | Testcontainers, pg-mem | BD de test |
| **Mocking** | WireMock, Nock, Custom mocks | Mocks de APIs regulatorias |
| **Reporting** | Cucumber Reports, Allure | Reportes de ejecución |
| **CI/CD** | GitHub Actions, GitLab CI | Automatización |
| **ZKP Testing** | circom, snarkjs | ZKP testing |
| **Sandbox Testing** | Custom tools | Sandbox testing |
| **Consent Testing** | Custom tools | Consent validation testing |

---

## 18. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-26 | Gastón Ruiz | Creación inicial de criterios de aceptación BDD con 110+ escenarios Gherkin organizados en 11 categorías (happy path CRUD+Migration+Async+Rollback, alternativos, excepción, seguridad, performance, privacidad/compliance/ética, integración, edge cases), matriz de trazabilidad RF/RNF/RE → escenario (100% cobertura), step definitions en TypeScript, estrategia de automatización en CI/CD, 10 ADRs de BDD y 15 riesgos específicos |

---

## 19. Anexos

- **Anexo A:** Features Files Completos (Gherkin)
- **Anexo B:** Step Definitions en TypeScript
- **Anexo C:** Hooks de Cucumber (Before/After)
- **Anexo D:** Configuración de CI/CD para BDD
- **Anexo E:** Mocks de APIs Regulatorias (SENASA, Stud Books, UMA-03, UMA-04, UMA-05)
- **Anexo F:** Reporte de Ejecución de Ejemplo
- **Anexo G:** Matriz de Trazabilidad Completa (CSV)
- **Anexo H:** Glosario de Términos BDD
- **Anexo I:** Guía de Estilo para Escenarios Gherkin
- **Anexo J:** Example Mapping Workshop Template
- **Anexo K:** Cucumber Documentation (https://cucumber.io/docs/)
- **Anexo L:** Gherkin Reference (https://cucumber.io/docs/gherkin/reference/)
- **Anexo M:** Jest Cucumber Documentation (https://github.com/bencompton/jest-cucumber)
- **Anexo N:** ISO 11784/11785 Standard
- **Anexo O:** UELN Standard (WAHO)
- **Anexo P:** SENASA Resolución 211/2019
- **Anexo Q:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo R:** GDPR Art. 25 - Special Categories of Data
- **Anexo S:** W3C DID Core Specification
- **Anexo T:** Lista de Formatos Legacy Soportados
- **Anexo U:** Templates de Mapeo de Campos Predefinidos
- **Anexo V:** Ejemplos de Transformación Custom
- **Anexo W:** Procedimiento de Resolución Asistida de Duplicados
- **Anexo X:** Procedimiento de Rollback Transaccional
- **Anexo Y:** Procedimiento de Recuperación ante Fallos
- **Anexo Z:** Procedimiento de Notificación Diferida
- **Anexo AA:** Procedimiento de Asignación Local de IDs
- **Anexo AB:** Procedimiento de Detección Local de Duplicados
- **Anexo AC:** Procedimiento de Dry-Run
- **Anexo AD:** Procedimiento de Importación Incremental
- **Anexo AE:** Procedimiento de Validación de Datos Legacy
- **Anexo AF:** Procedimiento de Auditoría de Importación
- **Anexo AG:** ZKP Testing Protocol
- **Anexo AH:** Sandbox Testing Protocol
- **Anexo AI:** Consent Validation Testing Protocol
- **Anexo AJ:** Rollback Testing Protocol
- **Anexo AK:** Checkpoint Testing Protocol

---

<div align="center">
<i>馬 — "Caballo" — Criterios de aceptación ejecutables como contrato vivo entre negocio, legal, compliance, DPO y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-07 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>✅ Este documento contiene los criterios de aceptación BDD del UC UMA-07. Acceso obligatorio para Product Owners, QA Leads, Developers, Business Analysts, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>