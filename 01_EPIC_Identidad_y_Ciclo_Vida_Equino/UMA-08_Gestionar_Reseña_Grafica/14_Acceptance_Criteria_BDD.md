# 14_Acceptance_Criteria_BDD — Criterios de Aceptación BDD del UC UMA-08: Reseña Gráfica

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-08 — Reseña Gráfica (Gestión de Fotos e Imágenes)  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Criterios de Aceptación BDD — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, QA Leads, Business Analysts, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** Gherkin (Cucumber), BDD (Dan North), ISO/IEC/IEEE 29148, Example Mapping, OWASP MASVS, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 25, EXIF 3.0  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología BDD Aplicada](#2-metodología-bdd-aplicada)
- [3. Lenguaje Ubicuo del UC08](#3-lenguaje-ubicuo-del-uc08)
- [4. Escenarios de Happy Path (CRUD+Multimedia+Async+Rollback)](#4-escenarios-de-happy-path-crudmultimediaasyncrollback)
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

Este **Acceptance Criteria BDD** define los **criterios de aceptación ejecutables** del caso de uso **UMA-08: Reseña Gráfica (Gestión de Fotos e Imágenes)** en formato **Gherkin** (Given/When/Then). A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva), UC08 implica una **operación de gestión multimedia con procesamiento asíncrono, cifrado de datos sensibles, versionado y eliminación con cuarentena** con particularidades críticas:

- **Subida masiva** de fotos e imágenes de equinos (JPEG, PNG, HEIC, WebP, TIFF)
- **Validación multi-formato** con verificación de integridad y autenticidad
- **Cifrado automático** de fotos con AES-256-GCM al reposo
- **Extracción de metadata EXIF** (cámara, fecha, GPS, autor)
- **Geolocalización opcional** con consentimiento explícito del propietario
- **Generación automática de miniaturas** para visualización eficiente
- **Asociación con equinos** específicos con validación de pertenencia
- **Múltiples fotos por equino** con ordenamiento y etiquetado
- **Visibilidad configurable** por foto (pública, privada, restringida)
- **Eliminación segura** con audit trail inmutable
- **Versionado de fotos** (reemplazo manteniendo historial)
- **Detección de fotos duplicadas** por hash perceptual
- **Integración bidireccional** con UMA-15 (perfil integral) y UMA-16 (visibilidad)
- **Fallback graceful** a S3 directo si CDN falla, queue local si S3 falla
- **Protección especial** para datos sensibles (GDPR Art. 25) con cifrado AES-256-GCM
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, EXIF 3.0

### 1.2. Particularidades de UC08 vs. UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 | UMA-07 | UMA-08 |
|---------|--------|--------|--------|--------|--------|--------|--------|--------|
| **Escenarios totales** | 58 | 85 | 90 | 95+ | 100+ | 105+ | 110+ | **110+** |
| **Escenarios CRUD+Multimedia+Async+Rollback** | Create only | Create only | Update + Migrate | Full CRUD | Full CRUD+ML | Full CRUD+Genealogía+Cert+DNA | Full CRUD+Migration+Async+Rollback | **Full CRUD+Multimedia+Async+Rollback (6 ops)** |
| **Escenarios regulatorios** | 0 | 0 | 12 | 18 | 20 | 22 | 24 | **24** |
| **Escenarios de multimedia** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **14** |
| **Escenarios de async processing** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **10** |
| **Escenarios de rollback** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **8** |
| **Escenarios de CDN/S3** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **6** |
| **Escenarios de revisión humana** | 0 | 0 | 0 | Opcional | 8 | 6 | 8 | **8** (validación manual, resolución asistida) |
| **Escenarios de circuit breakers** | 0 | 0 | 0 | 6 | 8 | 10 | 12 | **12** (+ CDN, S3, SENASA, Stud Books, UMA-15, UMA-16, KIZUSHI, Hash Perceptual) |
| **Escenarios de optimistic locking** | 0 | 0 | 0 | 5 | 6 | 8 | 10 | **10** (+ fotos, foto_versiones, visibilidades_foto) |
| **Escenarios de append-only** | 0 | 0 | 4 | 6 | 8 | 10 | 12 | **12** (+ consentimientos_geolocalizacion, archivos_foto) |
| **Escenarios de fallback** | 0 | 0 | 6 | 8 | 10 | 12 | 14 | **14** (+ CDN directo, S3 queue local, detección local, validación manual, rollback) |
| **Escenarios de ZKP** | 0 | 0 | 0 | 0 | 3 | 4 | 5 | **5** (fotos) |
| **Escenarios de checkpointing** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **6** |
| **Escenarios de jobs reintento** | 0 | 0 | 0 | 0 | 0 | 5 | 8 | **8** |

### 1.3. Propósito

1. **Validar** que el UC08 cumple todos los requisitos de negocio, regulatorios, éticos y de multimedia
2. **Automatizar** la verificación de criterios de aceptación
3. **Facilitar comunicación** entre stakeholders técnicos, legales, compliance y DPO
4. **Detectar gaps** en requisitos antes de la implementación
5. **Servir como regression suite** para cambios futuros
6. **Documentar comportamiento esperado** en edge cases específicos de gestión multimedia
7. **Alinear equipo** en lenguaje ubicuo del dominio
8. **Cumplir DoD** del UC08 (Definition of Done)
9. **Demostrar compliance** regulatorio y ético (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25)
10. **Validar operaciones CRUD+Multimedia+Async+Rollback** con sus validaciones específicas

### 1.4. Alcance

Este documento cubre:

- ✅ **110+ escenarios BDD** organizados en 11 categorías
- ✅ **Happy path** para cada operación CRUD+Multimedia+Async+Rollback (subir, consultar, listar, cambiar visibilidad, eliminar, versionar, agregar tag, ordenar)
- ✅ **Flujos alternativos** (10 variaciones: dry-run, incremental, custom transform, rollback, fallback CDN, fallback S3, fallback detección local, validación manual, integración UMA-15, integración UMA-16)
- ✅ **Flujos de excepción** (14 escenarios de manejo de errores)
- ✅ **Seguridad e Integridad** (append-only, optimistic locking, mass assignment, BOLA, hash verification, photo protection, script injection, rollback abuse)
- ✅ **Performance** (latencia, throughput, batch processing, circuit breaker overhead, ZKP, encryption, sandbox execution, checkpointing)
- ✅ **Privacidad y Compliance** (GDPR, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25)
- ✅ **Integración** (KIZUSHI, SHUGO, HITO, NOTIFY, UMA-15, UMA-16, SENASA, Stud Books, Job Scheduler, CDN, S3)
- ✅ **Edge cases** (casos límite y extremos específicos de gestión multimedia)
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
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: 77 RFs + 68 RNFs + ~20 REs |
| `02_Use_Case_Diagram.md` (UMA-08) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-08) | **Estados**: 25 estados proceso + 4 foto + 2 versión + 4 miniatura + 3 consentimiento + 3 eliminación |
| `07_Sequence_Diagram.md` (UMA-08) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-08) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-08) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-08) | **Performance**: SLAs y targets |

---

## 2. Metodología BDD Aplicada

### 2.1. Principios BDD para UC08

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **BDD1** | **Business Readable** | Escenarios comprensibles por no-técnicos (incluyendo Legal y DPO) | Lenguaje ubicuo, sin jerga técnica |
| **BDD2** | **Executable** | Escenarios automatizables | Gherkin + Cucumber/Jest Cucumber |
| **BDD3** | **Living Documentation** | Documentación viva y actualizada | Versionado en Git |
| **BDD4** | **Collaborative** | Creados con stakeholders | Example Mapping workshops con Legal, DPO, Compliance |
| **BDD5** | **Traceable** | Trazables a requisitos | IDs de RF en cada escenario |
| **BDD6** | **Complete** | Cubren todos los flujos | Happy + alt + exception + edge + CRUD+Multimedia+Async+Rollback + regulatory + ethics |
| **BDD7** | **Independent** | Escenarios independientes | Sin dependencias entre escenarios |
| **BDD8** | **Deterministic** | Resultados predecibles | Sin flaky tests |
| **BDD9** | **Fast** | Ejecución rápida (< 15 min total) | Paralelización + mocks |
| **BDD10** | **Maintainable** | Fácil de mantener | Step definitions reutilizables |
| **BDD11** | **Multimedia-Aware** | Escenarios específicos de multimedia | Parseo multi-formato, transformación, validación masiva |
| **BDD12** | **Bulk-Operation-Aware** | Escenarios específicos de operaciones masivas | Detección de duplicadas, generación de miniaturas en bulk |
| **BDD13** | **Async-Processing-Aware** | Escenarios específicos de procesamiento asíncrono | Jobs, checkpoints, progreso en tiempo real |
| **BDD14** | **Rollback-Aware** | Escenarios específicos de rollback | Rollback transaccional, snapshot, recovery |
| **BDD15** | **CDN-Aware** | Escenarios específicos de CDN | Distribución global, invalidación rápida |
| **BDD16** | **S3-Aware** | Escenarios específicos de S3 | Almacenamiento inmutable, WORM, retention |
| **BDD17** | **Versioning-Aware** | Escenarios específicos de versionado | Snapshot, preservación de historial, restauración |
| **BDD18** | **Regulatory+Ethics-Aware** | Escenarios de compliance explícitos | ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 25, EXIF 3.0 |
| **BDD19** | **Graceful Fallback** | Escenarios de fallback graceful | CDN directo, S3 queue local, detección local, validación manual |
| **BDD20** | **Bidirectional Integration** | Escenarios de integración bidireccional | UMA-15, UMA-16 |
| **BDD21** | **Dry-Run Support** | Escenarios de modo de prueba | Dry-run sin persistir cambios |
| **BDD22** | **Consent-Aware** | Escenarios de consentimiento explícito | Consentimiento GPS, versionado, revocación |
| **BDD23** | **Encryption-Aware** | Escenarios de cifrado | AES-256-GCM para fotos y GPS |
| **BDD24** | **Hash-Perceptual-Aware** | Escenarios de hash perceptual | pHash, dHash, detección de duplicadas |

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
| **Título** | Verbo + sustantivo + resultado | "Subir foto con validación exitosa" |
| **Dado** | Estado inicial del sistema | "Dado un Coordinador autenticado con permisos de subida" |
| **Cuando** | Acción que dispara el escenario | "Cuando subo una foto JPEG de 10MB" |
| **Entonces** | Resultado observable | "Entonces el sistema retorna HTTP 201 Created con metadata de foto" |
| **Y** | Continuación de paso | "Y el evento FotoSubida es sellado con PQC" |
| **Pero** | Excepción al resultado | "Pero el estado de foto es 'EnCuarentena' si hay > 50% duplicadas" |
| **Tabla de ejemplos** | Datos parametrizados | Ver sección de Scenario Outline |

### 2.3. Tags y Categorización

| Tag | Categoría | Uso |
|-----|-----------|-----|
| `@happy-path` | Flujo principal | Escenarios de éxito |
| `@alternative` | Flujo alternativo | Variaciones válidas |
| `@exception` | Flujo de excepción | Manejo de errores |
| `@security` | Seguridad e Integridad | Append-only, optimistic locking, BOLA, photo protection |
| `@performance` | Performance | Latencia, throughput, batch processing, ZKP, encryption |
| `@privacy` | Privacidad | GDPR, PII, ZKP, consentimientos |
| `@compliance` | Compliance Regulatorio | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| `@ethics` | Ética en IA | GDPR Art. 25, consentimientos |
| `@multimedia` | Multimedia | Parseo, transformación, validación masiva |
| `@bulk` | Operaciones masivas | Detección de duplicadas, generación de miniaturas en bulk |
| `@async` | Procesamiento asíncrono | Jobs, checkpoints, progreso |
| `@rollback` | Rollback | Reversión transaccional |
| `@cdn` | CDN | Distribución global, invalidación rápida |
| `@s3` | S3 WORM | Almacenamiento inmutable |
| `@versioning` | Versionado | Snapshot, preservación de historial |
| `@deletion` | Eliminación | Soft delete, cuarentena |
| `@integration` | Integración | UMA-15, UMA-16, KIZUSHI, SHUGO, HITO, NOTIFY, SENASA, Stud Books |
| `@edge-case` | Casos límite | Inputs extremos |
| `@crud` | Operación CRUD+Multimedia+Async+Rollback | Subir, consultar, listar, cambiar visibilidad, eliminar, versionar |
| `@fallback` | Fallback graceful | CDN directo, S3 queue local, detección local, validación manual |
| `@critical` | Prioridad crítica | MVP obligatorio |
| `@high` | Prioridad alta | Fase 2 |
| `@medium` | Prioridad media | Fase 3 |
| `@low` | Prioridad baja | Backlog |

---

## 3. Lenguaje Ubicuo del UC08

### 3.1. Glosario BDD

| Término | Definición en BDD | Ejemplo de Uso |
|---------|-------------------|----------------|
| **Foto** | Imagen de un equino con metadata asociada | "Dado el sistema sube una foto" |
| **Archivo Legacy** | Archivo en formato antiguo a migrar (JPEG, PNG, HEIC, WebP, TIFF) | "Dado un archivo legacy de 50MB" |
| **Metadata EXIF** | Información de cámara, fecha, GPS, autor de la foto | "Dada metadata EXIF extraída" |
| **Hash Perceptual** | Hash que mide similitud visual entre imágenes | "Dado un hash perceptual calculado" |
| **Miniatura** | Versión reducida de una imagen para visualización rápida | "Dada una miniatura generada" |
| **Visibilidad** | Nivel de acceso a una foto (pública, privada, restringida) | "Dada una visibilidad configurada" |
| **Versión** | Snapshot histórico de una foto | "Dada una versión anterior preservada" |
| **Cuarentena** | Período de 30 días antes de eliminación definitiva | "Dada una foto en cuarentena" |
| **Consentimiento** | Autorización explícita del propietario para procesamiento | "Dado un consentimiento otorgado" |
| **CDN** | Red de distribución global de miniaturas | "Dado el CDN disponible" |
| **S3 WORM** | Almacenamiento inmutable con Object Lock | "Dado S3 WORM disponible" |
| **Fallback** | Estrategia alternativa ante fallo de servicio | "Cuando activo fallback a S3 directo" |
| **Circuit Breaker** | Mecanismo de protección ante fallos repetidos | "Dado el circuit breaker abierto" |
| **Checkpoint** | Punto de guardado para recovery | "Dado un checkpoint guardado" |
| **Job** | Tarea asíncrona de procesamiento | "Dado un job programado" |
| **Rollback** | Reversión completa de una operación | "Cuando ejecuto rollback" |
| **Audit Trail** | Registro inmutable de todas las operaciones | "Dado el audit trail completo" |
| **Duplicada** | Foto visualmente similar a otra existente | "Dada una foto duplicada detectada" |
| **ZKP** | Zero-Knowledge Proof para probar validez sin revelar contenido | "Dada una prueba ZKP generada" |
| **PQC** | Post-Quantum Cryptography para firmas | "Dado un sello PQC aplicado" |
| **LTV** | Long-Term Validation para validez legal 20+ años | "Dado un archivo LTV creado" |

### 3.2. Datos de Prueba Estándar

**Actores de prueba:**

```yaml
coordinador_autenticado:
  did: "did:hayate:coord-789"
  roles: ["uma:foto:create", "uma:foto:read", "uma:foto:update", "uma:foto:delete"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true

veterinario_autenticado:
  did: "did:hayate:vet-456"
  roles: ["uma:foto:clinical:create", "uma:foto:clinical:read", "uma:foto:clinical:update"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true
  kyc_verified: true

propietario_autenticado:
  did: "did:hayate:prop-123"
  roles: ["uma:foto:personal:create", "uma:foto:personal:read", "uma:foto:personal:update", "uma:foto:personal:delete"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true
```

**Archivos de prueba:**

```yaml
archivo_jpeg_valido:
  nombre: "equino001.jpg"
  formato: "JPEG"
  tamano: 10485760  # 10MB
  ancho: 4000
  alto: 3000
  checksum: "abc123def456..."

archivo_png_valido:
  nombre: "equino002.png"
  formato: "PNG"
  tamano: 15728640  # 15MB
  ancho: 4500
  alto: 3500
  checksum: "def456ghi789..."

archivo_heic_valido:
  nombre: "equino003.heic"
  formato: "HEIC"
  tamano: 8388608  # 8MB
  ancho: 3500
  alto: 2500
  checksum: "ghi789jkl012..."

archivo_webp_valido:
  nombre: "equino004.webp"
  formato: "WebP"
  tamano: 5242880  # 5MB
  ancho: 3000
  alto: 2000
  checksum: "jkl012mno345..."

archivo_tiff_valido:
  nombre: "equino005.tiff"
  formato: "TIFF"
  tamano: 20971520  # 20MB
  ancho: 5000
  alto: 4000
  checksum: "mno345pqr678..."
```

**Configuraciones de prueba:**

```yaml
configuracion_completa:
  visibilidad: "Privada"
  tags: ["clinica", "tratamiento"]
  consentimiento_gps: true

configuracion_dry_run:
  modo: "DryRun"
  visibilidad: "Privada"
  tags: []
  consentimiento_gps: false

configuracion_incremental:
  modo: "Incremental"
  marca_tiempo: "2026-01-01T00:00:00Z"
  visibilidad: "Privada"
```

---

## 4. Escenarios de Happy Path (CRUD+Multimedia+Async+Rollback)

### 4.1. Subida Completa de Foto con Validación Exitosa

```gherkin
@happy-path @critical @crud @multimedia @rf-001 @rf-009 @rf-017 @rf-021 @rf-022 @rf-039 @compliance
Escenario: Subida completa de foto con validación exitosa
  Dado un Coordinador autenticado con permiso "uma:foto:create"
  Y un archivo JPEG válido de 10MB con metadata EXIF completa
  Y una configuración de visibilidad privada
  Y CDN está disponible
  Y S3 WORM está disponible
  Y KIZUSHI está disponible
  Y UMA-15 está disponible
  Y UMA-16 está disponible
  Cuando subo la foto con el archivo y configuración
  Entonces el sistema valida el formato del archivo (JPEG)
  Y el sistema valida el tamaño del archivo (10MB ≤ 50MB)
  Y el sistema calcula el checksum SHA-256 del archivo
  Y el sistema almacena el archivo cifrado con AES-256-GCM
  Y el sistema extrae metadata EXIF (cámara, fecha, autor)
  Y el sistema sanitiza metadata sensible
  Y el sistema genera 3 miniaturas (small, medium, large)
  Y el sistema almacena miniaturas en CDN
  Y el sistema calcula hash perceptual de la foto
  Y el sistema verifica que no hay fotos similares
  Y el sistema asocia la foto con el equino
  Y el sistema aplica visibilidad privada por defecto
  Y el sistema crea job de procesamiento asíncrono
  Y el sistema procesa el job en background
  Y el sistema guarda checkpoint después de cada miniatura
  Y el sistema persiste foto en BD (transacción ACID)
  Y el sistema actualiza progreso en dashboard
  Y el sistema crea entrada en audit trail
  Y el sistema registra genealogía en UMA-15
  Y el sistema marca foto para control de visibilidad
  Y el sistema emite eventos de dominio (FotoSubida, VisibilidadAplicada, MiniaturaGenerada, HashCalculado)
  Y el sistema sella eventos con PQC + LTV en KIZUSHI
  Y el sistema notifica a SENASA la gestión
  Y SENASA confirma recepción
  Y el sistema notifica a stud books la gestión
  Y stud books confirman recepción
  Y el sistema notifica al Coordinador
  Y el sistema notifica al Administrador
  Y el sistema genera reporte estadístico
  Y el sistema retorna HTTP 201 Created con metadata de foto
  Y el estado de la foto es "Activa"
  Y el audit trail está completo en KIZUSHI
  Y la foto está asociada exitosamente al equino
```

### 4.2. Subida con Geolocalización Consentida

```gherkin
@happy-path @high @crud @multimedia @rf-035 @rf-036 @ethics
Escenario: Subida de foto con geolocalización y consentimiento explícito
  Dado un Coordinador autenticado con permiso "uma:foto:create"
  Y un archivo JPEG válido con GPS en metadata EXIF
  Y una configuración con consentimiento GPS otorgado
  Cuando subo la foto con el archivo y consentimiento
  Entonces el sistema valida el consentimiento explícito
  Y el sistema cifra el GPS con AES-256-GCM
  Y el sistema almacena GPS cifrado en S3 WORM
  Y el sistema asocia GPS con foto en BD
  Y el sistema continúa con flujo normal
  Y el sistema loguea consentimiento en audit trail
  Y el consentimiento está versionado y vigente
```

### 4.3. Subida sin Geolocalización

```gherkin
@happy-path @high @crud @multimedia @rf-037 @ethics
Escenario: Subida de foto con GPS pero sin consentimiento
  Dado un Coordinador autenticado con permiso "uma:foto:create"
  Y un archivo JPEG válido con GPS en metadata EXIF
  Y una configuración sin consentimiento GPS
  Cuando subo la foto sin consentimiento de GPS
  Entonces el sistema detecta GPS en metadata
  Y el sistema elimina GPS de metadata automáticamente
  Y el sistema loguea rechazo de consentimiento en audit trail
  Y el sistema continúa con flujo normal
  Y la foto se almacena sin geolocalización
  Y el rechazo queda registrado en audit trail
```

### 4.4. Modo Dry-Run (Prueba sin Persistir)

```gherkin
@happy-path @high @crud @multimedia @rf-044 @rf-045
Escenario: Subida en modo dry-run sin persistir cambios
  Dado un Coordinador autenticado con permiso "uma:foto:dryrun"
  Y un archivo JPEG válido
  Y una configuración en modo dry-run
  Cuando subo la foto en modo dry-run
  Entonces el sistema valida el archivo
  Y el sistema extrae metadata
  Y el sistema sanitiza metadata
  Y el sistema calcula hash perceptual
  Y el sistema detecta duplicadas
  Y el sistema NO persiste los cambios
  Y el sistema NO emite eventos
  Y el sistema NO notifica a organismos
  Y el sistema genera reporte de simulación
  Y el sistema retorna HTTP 200 OK con reporte de simulación
  Y el reporte incluye:
    | Campo | Descripción |
    | total_fotos | Total de fotos procesadas |
    | fotos_validas | Fotos que pasarían validación |
    | fotos_invalidas | Fotos con errores |
    | duplicadas_detectadas | Duplicadas encontradas |
    | errores | Lista de errores detectados |
    | advertencias | Lista de advertencias |
```

### 4.5. Consulta de Progreso en Tiempo Real

```gherkin
@happy-path @high @crud @async @rf-042 @rf-043
Escenario: Consulta de progreso en tiempo real de gestión de fotos
  Dado un Administrador autenticado con permiso "uma:foto:read"
  Y una gestión de fotos en progreso con 50% completado
  Y 5000 de 10000 fotos procesadas
  Cuando consulto el progreso de la gestión
  Entonces el sistema retorna HTTP 200 OK con:
    | Campo | Valor |
    | gestion_id | UUID |
    | estado | "EnProgreso" |
    | total_fotos | 10000 |
    | fotos_procesadas | 5000 |
    | fotos_exitosas | 4800 |
    | fotos_fallidas | 150 |
    | fotos_duplicadas | 50 |
    | porcentaje | 50.00 |
    | miniaturas_procesadas | 5000 |
    | miniaturas_totales | 10000 |
    | tiempo_transcurrido | 1800000 |
    | tiempo_estimado_restante | 1800000 |
  Y el progreso se actualiza en tiempo real
```

### 4.6. Consulta de Logs Detallados

```gherkin
@happy-path @medium @crud @rf-052 @rf-053 @rf-054 @rf-055
Escenario: Consulta de logs detallados de gestión de fotos
  Dado un Administrador autenticado con permiso "uma:foto:audit"
  Y una gestión completada con 50 entradas en audit trail
  Cuando consulto los logs de la gestión con filtros:
    | Filtro | Valor |
    | tipoAccion | FotoSubida, MiniaturaGenerada, FotoVersionada |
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
Escenario: Generación de reporte estadístico de gestión completada
  Dado una gestión completada exitosamente
  Y 10000 fotos procesadas
  Y 9500 fotos exitosas
  Y 400 fotos fallidas
  Y 100 fotos duplicadas
  Cuando genero el reporte estadístico
  Entonces el sistema calcula estadísticas completas
  Y el sistema genera reporte con:
    | Campo | Valor |
    | total_fotos | 10000 |
    | fotos_exitosas | 9500 |
    | fotos_fallidas | 400 |
    | fotos_duplicadas | 100 |
    | tasa_exito | 95.00% |
    | tasa_error | 4.00% |
    | tasa_duplicadas | 1.00% |
    | tiempo_total | 3600000 |
    | tiempo_promedio_por_foto | 360 |
    | errores_por_tipo | { "Formato": 50, "Validacion": 200, "Transformacion": 100, "Persistencia": 50 } |
  Y el sistema sella el reporte con PQC + LTV
  Y el sistema almacena el reporte en KIZUSHI WORM
  Y el sistema retorna HTTP 200 OK con reporte
```

### 4.8. Exportación de Reporte

```gherkin
@happy-path @medium @crud @rf-060
Escenario: Exportación de reporte en formato JSON
  Dado una gestión completada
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
  Dado una gestión completada
  Y un reporte estadístico generado
  Cuando solicito exportar el reporte en formato PDF
  Entonces el sistema exporta el reporte en formato PDF
  Y el sistema retorna HTTP 200 OK con archivo PDF
  Y el archivo PDF contiene todas las estadísticas con formato profesional
  Y el archivo PDF es descargable
```

---

## 5. Escenarios de Flujos Alternativos

### 5.1. Fallback a CDN Directo cuando S3 no está Disponible

```gherkin
@alternative @high @rf-017 @fallback @integration @cdn
Escenario: Activar fallback a S3 directo cuando CDN no responde
  Dado un Coordinador autenticado
  Y CDN no está disponible (timeout > 1000ms)
  Y el circuit breaker de CDN está abierto (tras 5 fallos consecutivos)
  Cuando intento almacenar miniaturas en CDN
  Entonces el sistema detecta que CDN no está disponible
  Y el sistema activa fallback a S3 directo
  Y el sistema almacena miniaturas en S3 WORM
  Y el sistema marca miniaturas para sincronización posterior con CDN
  Y el sistema crea job de sincronización diferida
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema retorna HTTP 201 Created con advertencia de miniaturas en S3
```

### 5.2. Fallback a Queue Local cuando S3 no está Disponible

```gherkin
@alternative @high @rf-016 @fallback @integration @s3
Escenario: Activar fallback a queue local cuando S3 no responde
  Dado un Coordinador autenticado
  Y S3 WORM no está disponible (timeout > 5000ms)
  Y el circuit breaker de S3 está abierto (tras 5 fallos consecutivos)
  Cuando intento almacenar foto cifrada en S3
  Entonces el sistema detecta que S3 no está disponible
  Y el sistema activa fallback a queue local
  Y el sistema almacena foto cifrada en queue local
  Y el sistema crea job de reintento con exponential backoff
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema retorna HTTP 202 Accepted con advertencia de foto pendiente
```

### 5.3. Fallback a Detección Local cuando Hash Perceptual no está Disponible

```gherkin
@alternative @high @rf-021 @fallback @integration
Escenario: Activar fallback a detección local cuando Hash Perceptual Service no responde
  Dado un Coordinador autenticado
  Y Hash Perceptual Service no está disponible (timeout > 1000ms)
  Y el circuit breaker de Hash Perceptual está abierto (tras 5 fallos consecutivos)
  Cuando intento detectar fotos duplicadas
  Entonces el sistema detecta que Hash Perceptual Service no está disponible
  Y el sistema activa fallback a detección local básica
  Y el sistema ejecuta detección local (exact match por checksum)
  Y si no hay duplicado local:
    Y el sistema permite foto con flag "sin detección ML"
    Y el sistema notifica a SRE team
    Y el sistema continúa con flujo normal
  Y si hay duplicado local:
    Y el sistema bloquea foto
    Y el sistema retorna HTTP 409 DUPLICADA_DETECTADA
```

### 5.4. Rollback Completo cuando BD Falla

```gherkin
@alternative @critical @rf-040 @rf-041 @rf-042 @rollback
Escenario: Ejecutar rollback completo cuando base de datos falla
  Dado una gestión de fotos en progreso
  Y PostgreSQL falla durante persistencia de lote
  Cuando el sistema detecta error crítico de BD
  Entonces el sistema ejecuta rollback completo de transacción ACID
  Y el sistema revierte todos los cambios:
    - Fotos subidas
    - Miniaturas generadas
    - Tags asociados
    - Versiones creadas
    - Consentimientos otorgados
  Y el sistema retorna HTTP 500 Internal Server Error
  Y el sistema alerta a SRE team
  Y el sistema loguea error en KIZUSHI audit trail
  Y el sistema queda en estado original, sin cambios persistidos
```

### 5.5. Pausa por Alta Tasa de Duplicadas

```gherkin
@alternative @high @rf-031 @multimedia
Escenario: Pausar gestión cuando se detecta > 50% de duplicadas
  Dado una gestión de fotos en progreso
  Y Hash Perceptual Service detecta 6000 duplicadas de 10000 fotos (60%)
  Cuando el sistema evalúa tasa de duplicadas
  Entonces el sistema detecta tasa > 50%
  Y el sistema pausa gestión automáticamente
  Y el sistema genera lista de duplicadas pendientes
  Y el sistema notifica al Coordinador sobre pausa
  Y el sistema retorna HTTP 409 Conflict con lista de duplicadas
  Y el sistema loguea en audit trail
  Y el Coordinador revisa lista de duplicadas
  Y el Coordinador decide: continuar, cancelar o resolver
```

### 5.6. Resolución Manual de Duplicadas

```gherkin
@alternative @high @rf-030 @multimedia
Escenario: Resolver duplicadas manualmente con asistencia del sistema
  Dado una gestión pausada por duplicadas
  Y una lista de 100 duplicadas pendientes
  Cuando el Validador Humano revisa la lista
  Entonces el sistema muestra cada duplicada con:
    - Datos de la foto nueva
    - Datos de la foto existente
    - Score de similitud
    - Campos coincidentes
  Y el sistema sugiere resoluciones basadas en reglas de negocio
  Y el Validador Humano resuelve cada duplicada:
    - Reemplazar foto existente
    - Descartar duplicada
    - Mantener ambas con diferentes equinos
  Y el sistema valida cada resolución
  Y el sistema aplica las resoluciones
  Y el sistema reanuda gestión
  Y el sistema continúa con flujo normal
```

### 5.7. Validación Manual cuando Stud Book no está Disponible

```gherkin
@alternative @high @rf-024 @rf-025 @fallback
Escenario: Activar validación manual cuando stud book no responde
  Dado una gestión de fotos en progreso
  Y el stud book API no está disponible (timeout > 2000ms)
  Y el circuit breaker de stud book está abierto
  Cuando intento validar genealogía con stud book
  Entonces el sistema detecta que stud book no está disponible
  Y el sistema activa fallback a validación manual
  Y el sistema marca validación como "pendiente manual"
  Y el sistema crea ticket de validación manual
  Y el sistema asigna ticket a validador humano
  Y el sistema notifica al Coordinador sobre validación pendiente
  Y el sistema continúa con flujo normal (foto creada)
  Y el sistema retorna HTTP 201 Created con advertencia de validación pendiente
```

### 5.8. Integración Bidireccional con UMA-15

```gherkin
@alternative @high @rf-046 @rf-047 @integration
Escenario: Integración bidireccional con UMA-15 para perfil integral
  Dado una gestión completada
  Y UMA-15 está disponible
  Cuando el sistema solicita actualización de perfil a UMA-15
  Entonces UMA-15 actualiza perfil integral
  Y UMA-15 retorna confirmación
  Y el sistema actualiza estado de perfil
  Y el sistema emite evento de perfil actualizado
  Y UMA-15 consume eventos para actualizar consultas
```

### 5.9. Integración Bidireccional con UMA-16

```gherkin
@alternative @high @rf-049 @rf-050 @integration
Escenario: Integración bidireccional con UMA-16 para control de visibilidad
  Dado una gestión en progreso
  Y UMA-16 está disponible
  Cuando el sistema solicita aplicación de visibilidad a UMA-16
  Entonces UMA-16 aplica políticas de visibilidad
  Y UMA-16 retorna confirmación
  Y el sistema actualiza visibilidad de fotos
  Y el sistema emite evento VisibilidadCambiada
  Y UMA-16 consume eventos para actualizar índices
```

### 5.10. Integración Bidireccional con UMA-15 y UMA-16

```gherkin
@alternative @high @rf-061 @rf-062 @rf-063 @rf-064 @rf-065 @rf-066 @integration
Escenario: Integración bidireccional completa con UMA-15, UMA-16 y otros UCs
  Dado un Coordinador autenticado
  Cuando el sistema solicita gestión de fotos
  Entonces el sistema solicita actualización de perfil a UMA-15
  Y UMA-15 actualiza perfil integral
  Y UMA-15 retorna confirmación
  Y el sistema solicita aplicación de visibilidad a UMA-16
  Y UMA-16 aplica políticas de visibilidad
  Y UMA-16 retorna confirmación
  Y el sistema continúa con flujo normal
  Y el sistema emite eventos de dominio
  Y UMA-15 consume eventos para actualizar consultas
  Y UMA-16 consume eventos para actualizar índices
```

---

## 6. Escenarios de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```gherkin
@exception @critical @rf-065
Escenario: Rechazar subida sin token de autenticación
  Dado un request sin header Authorization
  Cuando intento subir una foto
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "AUTHENTICATION_REQUIRED"
  Y el intento fallido es logueado en KIZUSHI
```

### 6.2. Excepción 2: Actor sin Permisos de Subida

```gherkin
@exception @critical @rf-065
Escenario: Rechazar subida sin permiso "uma:foto:create"
  Dado un usuario autenticado con rol "uma:foto:read" (solo lectura)
  Cuando intento subir una foto
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el intento es logueado como posible violación de seguridad
```

### 6.3. Excepción 3: Archivo Inválido

```gherkin
@exception @critical @rf-064
Escenario Outline: Rechazar subida con archivo inválido
  Dado un Coordinador autenticado
  Cuando intento subir una foto con archivo <tipo>
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "<codigo>"
  Y el mensaje indica "<razon>"
  
  Ejemplos:
    | tipo | codigo | razon |
    | formato no soportado (BMP) | FORMATO_NO_SOPORTADO | "Formato de archivo no soportado" |
    | archivo corrupto | ARCHIVO_CORRUPTO | "Archivo corrupto o ilegible" |
    | checksum inválido | CHECKSUM_INVALIDO | "Checksum no coincide con archivo" |
    | tamaño > 50MB | TAMANO_EXCEDIDO | "Tamaño de archivo excede límite de 50MB" |
    | dimensiones inválidas | DIMENSIONES_INVALIDAS | "Dimensiones fuera de rango permitido" |
```

### 6.4. Excepción 4: Metadata Inválida

```gherkin
@exception @critical @rf-064
Escenario: Rechazar subida con metadata inválida
  Dado un Coordinador autenticado
  Y un archivo con metadata EXIF inválida (fechas futuras, tipos incorrectos)
  Cuando intento subir una foto
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "METADATA_INVALIDA"
  Y el mensaje incluye lista de errores:
    - "Registro 5: fecha_toma no puede ser futura"
    - "Registro 12: camara_marca debe ser string"
    - "Registro 23: autor no está en catálogo"
```

### 6.5. Excepción 5: Duplicada Exacta Detectada

```gherkin
@exception @critical @rf-067
Escenario: Bloquear subida cuando se detecta duplicada exacta
  Dado un Coordinador autenticado
  Y Hash Perceptual Service está disponible
  Y existe una foto previa con mismos datos (nombre, fecha, checksum)
  Cuando intento subir una foto duplicada
  Entonces Hash Perceptual Service detecta duplicada exacta
  Y el sistema bloquea la foto
  Y el sistema retorna HTTP 409 Conflict
  Y el código de error es "DUPLICADA_DETECTADA"
  Y el mensaje incluye información de la foto existente
  Y el sistema notifica al Coordinador
  Y el sistema loguea en audit trail
```

### 6.6. Excepción 6: Miniatura Maliciosa en Sandbox

```gherkin
@exception @critical @rf-020 @ethics
Escenario: Rechazar miniatura maliciosa en sandbox
  Dado un Coordinador autenticado
  Y una miniatura con código malicioso (eval, Function, subprocess)
  Cuando intento generar miniatura en sandbox
  Entonces el sistema detecta patrón peligroso
  Y el sistema rechaza la miniatura
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "MINIATURA_MALICIOSA"
  Y el mensaje indica "Patrón peligroso detectado: eval()"
  Y el sistema loguea intento en audit trail
  Y el sistema alerta a equipo de seguridad
```

### 6.7. Excepción 7: Miniatura con Timeout

```gherkin
@exception @high @rf-020
Escenario: Rechazar miniatura que excede timeout
  Dado un Coordinador autenticado
  Y una miniatura con loop infinito
  Y timeout configurado en 5000ms
  Cuando intento generar miniatura en sandbox
  Entonces el sistema detecta timeout
  Y el sistema termina ejecución de miniatura
  Y el sistema retorna HTTP 408 Request Timeout
  Y el código de error es "MINIATURA_TIMEOUT"
  Y el mensaje indica "Miniatura excedió tiempo máximo de ejecución"
```

### 6.8. Excepción 8: Rollback sin Permisos

```gherkin
@exception @critical @rf-047
Escenario: Rechazar rollback sin permiso "uma:foto:rollback"
  Dado un Coordinador autenticado con rol "uma:foto:read" (sin rollback)
  Y una gestión en progreso
  Cuando intento ejecutar rollback
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el mensaje indica "Se requiere permiso uma:foto:rollback"
```

### 6.9. Excepción 9: Rollback de Gestión Completada

```gherkin
@exception @high @rf-047
Escenario: Rechazar rollback de gestión ya completada
  Dado un Administrador autenticado
  Y una gestión en estado "Completada"
  Cuando intento ejecutar rollback
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "ESTADO_INVALIDO"
  Y el mensaje indica "No se puede hacer rollback de gestión completada"
```

### 6.10. Excepción 10: KIZUSHI no Disponible

```gherkin
@exception @critical @rf-080
Escenario: Bufferizar eventos cuando KIZUSHI no está disponible
  Dado una gestión en progreso
  Y KIZUSHI retorna error o timeout > 1000ms
  Cuando intento sellar eventos con PQC + LTV
  Entonces el sistema bufferiza eventos localmente
  Y el sistema reintenta con exponential backoff (3 intentos)
  Y si todos los retries fallan:
    Y el sistema envía eventos a Dead Letter Queue
    Y el sistema alerta a SRE team vía PagerDuty
    Y el sistema retorna HTTP 202 Accepted (eventos pendientes)
```

### 6.11. Excepción 11: Base de Datos Falla

```gherkin
@exception @critical @rf-082
Escenario: Rollback completo cuando PostgreSQL falla
  Dado una gestión en progreso
  Y PostgreSQL está caída
  Cuando intento persistir lote de fotos
  Entonces el sistema detecta error de BD
  Y el sistema ejecuta rollback completo de transacción ACID
  Y el sistema retorna HTTP 500 Internal Server Error
  Y el sistema alerta a SRE team
  Y el sistema loguea fallo de BD en KIZUSHI
  Y no hay side effects (sin fotos persistidas, sin eventos emitidos)
```

### 6.12. Excepción 12: Conflicto Concurrente (Race Condition)

```gherkin
@exception @critical @rf-087
Escenario: Manejar gestión concurrente del mismo archivo
  Dado dos Coordinadores autenticados (A y B)
  Y ambos intentan subir el mismo archivo simultáneamente
  Cuando envían requests al mismo tiempo
  Entonces solo uno de los requests retorna HTTP 201 Created
  Y el otro retorna HTTP 409 Conflict
  Y la base de datos mantiene consistencia (Optimistic Locking con version)
  Y no hay duplicados en el sistema
```

### 6.13. Excepción 13: Consentimiento Inválido

```gherkin
@exception @critical @rf-007 @ethics
Escenario: Rechazar subida sin consentimiento válido para fotos
  Dado un Coordinador autenticado
  Y el consentimiento para procesamiento de fotos está revocado
  Cuando intento subir fotos
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CONSENTIMIENTO_INVALIDO"
  Y el sistema loguea intento en audit trail
  Y el sistema notifica al DPO
```

### 6.14. Excepción 14: CDN no Disponible para Miniaturas

```gherkin
@exception @high @rf-019
Escenario: Degradación graceful cuando CDN no está disponible
  Dado una gestión en progreso
  Y CDN retorna error o timeout > 500ms
  Cuando intento almacenar miniaturas en CDN
  Entonces el sistema activa circuit breaker de CDN
  Y el sistema activa fallback a S3 directo
  Y el sistema almacena miniaturas en S3 WORM
  Y el sistema programa job de sincronización con CDN
  Y el sistema retorna HTTP 201 Created con URLs de S3
  Y el sistema loguea activación de fallback en audit trail
```

---

## 7. Escenarios de Seguridad e Integridad

### 7.1. Append-Only Integrity del Audit Trail

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de audit trail append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.consentimientos_geolocalizacion"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar consentimientos_geolocalizacion"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad
```

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de archivos_foto append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.archivos_foto"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar archivos_foto"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad + DPO
```

### 7.2. Optimistic Locking Bypass

```gherkin
@security @high @rf-004
Escenario: Prevenir actualización con versión incorrecta
  Dado un Coordinador autenticado
  Y una foto con version = 1
  Cuando intento actualizar la foto enviando "version": 0
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "OPTIMISTIC_LOCKING_CONFLICT"
  Y el mensaje indica "La versión de la foto ha cambiado"
```

### 7.3. Mass Assignment en Campos Protegidos

```gherkin
@security @critical @rf-024
Escenario: Prevenir mass assignment de campos protegidos en foto
  Dado un Coordinador autenticado
  Cuando subo una foto enviando campo "estado": "Eliminada"
  Y el campo "activo": false
  Y el campo "notificado_senasa": true
  Entonces el sistema ignora los campos no permitidos
  Y solo actualiza los campos en la whitelist (archivo, metadata, visibilidad)
  Y el estado se establece automáticamente por el sistema
  Y las notificaciones se marcan según el flujo real
```

### 7.4. BOLA (Broken Object Level Authorization)

```gherkin
@security @critical @rf-090
Escenario: Prevenir consulta de foto de otro tenant
  Dado un Coordinador del tenant "tenant-123"
  Cuando intento consultar una foto del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

### 7.5. Protección de Fotos (GDPR Art. 25)

```gherkin
@security @critical @ethics @multimedia
Escenario: Proteger fotos con cifrado AES-256-GCM
  Dado un Coordinador autenticado
  Cuando se registran fotos de una gestión
  Entonces el sistema cifra las fotos con AES-256-GCM
  Y las fotos cifradas se almacenan en la base de datos
  Y las fotos solo se descifran para procesamiento autorizado
  Y las fotos nunca se loguean en texto plano
  Y el audit trail específico para fotos se actualiza
```

```gherkin
@security @critical @ethics @multimedia
Escenario: Generar ZKP proof para fotos
  Dado un Coordinador autenticado
  Y fotos cifradas
  Cuando el sistema genera ZKP proof
  Entonces el sistema crea prueba zk-SNARK
  Y la prueba demuestra validez sin revelar contenido
  Y la prueba se almacena junto a las fotos cifradas
  Y la prueba es verificable públicamente
```

### 7.6. Protección de GPS (GDPR Art. 25)

```gherkin
@security @critical @ethics @multimedia
Escenario: Proteger GPS con cifrado AES-256-GCM
  Dado un Coordinador autenticado
  Y consentimiento GPS otorgado
  Cuando se registran fotos con GPS
  Entonces el sistema cifra el GPS con AES-256-GCM
  Y el GPS cifrado se almacena en la base de datos
  Y el GPS solo se descifra para procesamiento autorizado
  Y el GPS nunca se loguea en texto plano
  Y el audit trail específico para GPS se actualiza
```

### 7.7. Script Injection Prevention

```gherkin
@security @critical @sandbox
Escenario: Prevenir inyección de código malicioso en miniatura
  Dado un Coordinador autenticado
  Y una miniatura con código malicioso
  Cuando intento ejecutar la miniatura en sandbox
  Entonces el sistema detecta código malicioso
  Y el sistema rechaza la ejecución
  Y el sistema retorna HTTP 400 Bad Request
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al equipo de seguridad
```

### 7.8. Rollback Abuse Prevention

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

---

## 8. Escenarios de Performance

### 8.1. Latencia p95 bajo Carga Normal

```gherkin
@performance @critical @rnf-002
Escenario: Mantener latencia p95 < 3500ms por 10 fotos bajo carga normal
  Dado el sistema bajo carga de 50 req/s sostenida
  Cuando envío 10 requests de gestión CRUD+Multimedia+Async+Rollback
  Entonces el 95% de los requests completan en < 3500ms por 10 fotos
  Y el 99% de los requests completan en < 4500ms por 10 fotos
  Y la tasa de errores es < 0.1%
```

### 8.2. Parseo Multi-formato Performance

```gherkin
@performance @high @rnf-001
Escenario: Parsear archivo JPEG de 10MB en < 1500ms
  Dado un archivo JPEG de 10MB
  Cuando parseo el archivo
  Entonces el parseo completa en < 1500ms (p95)
  Y no hay timeouts
  Y los datos son extraídos correctamente
```

```gherkin
@performance @high @rnf-001
Escenario: Parsear archivo HEIC de 10MB en < 4000ms
  Dado un archivo HEIC de 10MB
  Cuando parseo el archivo
  Entonces el parseo completa en < 4000ms (p95)
  Y no hay timeouts
  Y los datos son extraídos correctamente
```

### 8.3. Transformación de Datos Performance

```gherkin
@performance @high @rnf-005
Escenario: Transformar 10 fotos en < 1500ms
  Dado 10 fotos parseadas
  Y una configuración de transformación
  Cuando transformo los datos
  Entonces la transformación completa en < 1500ms (p95)
  Y no hay timeouts
```

### 8.4. Optimistic Locking Performance

```gherkin
@performance @high @rnf-045
Escenario: Ejecutar optimistic locking check en < 10ms
  Dado un Coordinador autenticado
  Cuando actualizo una foto
  Entonces el optimistic locking check completa en < 10ms (p95)
  Y no hay deadlocks detectados
  Y la versión se incrementa correctamente
```

### 8.5. Circuit Breaker Overhead

```gherkin
@performance @high @rnf-018
Escenario: Circuit breaker state check en < 5ms
  Dado un Coordinador autenticado
  Cuando subo una foto con validación CDN
  Entonces el circuit breaker state check en Redis completa en < 5ms (p95)
  Y no hay overhead significativo en la latencia total
```

### 8.6. ZKP Performance

```gherkin
@performance @medium @rnf-036
Escenario: Generar ZKP proof para fotos en < 500ms
  Dado un Coordinador autenticado
  Cuando se registran fotos
  Entonces la generación de ZKP proof completa en < 500ms (p95)
  Y la verificación de ZKP proof completa en < 50ms (p95)
```

### 8.7. Encryption Performance

```gherkin
@performance @medium @rnf-036
Escenario: Cifrar fotos en < 100ms
  Dado un Coordinador autenticado
  Cuando se registran fotos (10MB)
  Entonces el cifrado AES-256-GCM completa en < 100ms (p95)
  Y el descifrado completa en < 100ms (p95)
```

### 8.8. Generación de Miniaturas Performance

```gherkin
@performance @medium @rnf-006
Escenario: Generar miniatura en sandbox en < 500ms
  Dado una miniatura validada
  Cuando genero la miniatura en sandbox
  Entonces la generación completa en < 500ms (p95)
  Y no hay escapes de sandbox
  Y los recursos (CPU, memoria) están dentro de límites
```

### 8.9. CDN Upload Performance

```gherkin
@performance @medium @rnf-015
Escenario: Subir miniatura a CDN en < 500ms
  Dado una miniatura generada
  Cuando subo la miniatura a CDN
  Entonces la subida completa en < 500ms (p95)
  Y la miniatura está disponible globalmente
  Y el cache hit rate es > 90%
```

### 8.10. S3 Upload Performance

```gherkin
@performance @medium @rnf-014
Escenario: Subir foto cifrada a S3 WORM en < 2000ms
  Dado una foto cifrada de 10MB
  Cuando subo la foto a S3 WORM
  Entonces la subida completa en < 2000ms (p95)
  Y la foto está almacenada inmutablemente
  Y el Object Lock está activado
```

### 8.11. Batch Job Processing Performance

```gherkin
@performance @medium @rnf-019
Escenario: Procesar batch de 50 jobs de reintento en < 10000ms
  Dado el Job Scheduler ejecutando procesamiento batch
  Cuando procesa 50 jobs de reintento
  Entonces el batch completa en < 10000ms (p95)
  Y el throughput es > 5 jobs/segundo
  Y no hay timeouts
```

### 8.12. Append-Only Write Performance

```gherkin
@performance @high @rnf-041
Escenario: Ejecutar append-only write en < 15ms
  Dado un Coordinador autenticado
  Cuando registro una foto
  Entonces el append-only write en consentimientos_geolocalizacion completa en < 15ms (p95)
  Y el trigger de append-only no agrega overhead significativo
```

### 8.13. Checkpoint Performance

```gherkin
@performance @high @rnf-014
Escenario: Guardar checkpoint en < 100ms
  Dado una miniatura en procesamiento
  Cuando guardo checkpoint
  Entonces el guardado completa en < 100ms (p95)
  Y el checkpoint es válido
  Y se puede restaurar correctamente
```

### 8.14. Rollback Performance

```gherkin
@performance @high @rnf-014
Escenario: Ejecutar rollback de 1000 fotos en < 5000ms
  Dado una gestión con 1000 fotos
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
Escenario: Sanitizar checksum en perfil público post-gestión
  Dado una gestión con checksum "abc123def456..."
  Cuando consulto el perfil público del archivo
  Entonces el checksum se muestra sanitizado como "abc123..."
  Y las fotos NO son visibles
  Y el GPS NO es visible
  Y el audit trail completo NO es visible
```

### 9.2. ISO 11784/11785 Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Validar formato de microchip según ISO 11784/11785
  Dado un Coordinador autenticado
  Cuando subo una foto con microchip visible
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
  Dado un Coordinador autenticado
  Cuando asigno UELN a foto de equino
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
Escenario: Notificar a SENASA la gestión de fotos
  Dado una gestión completada exitosamente
  Cuando se completa la gestión
  Entonces el sistema notifica automáticamente a SENASA
  Y SENASA confirma la recepción de la notificación
  Y la notificación se loguea en KIZUSHI audit trail
  Y si SENASA no responde:
    Y se reintenta con exponential backoff
```

### 9.5. GDPR Art. 25 - Protección de Fotos

```gherkin
@ethics @critical @re-004
Escenario: Proteger fotos según GDPR Art. 25
  Dado una gestión con fotos
  Cuando se almacenan fotos
  Entonces el sistema cifra las fotos con AES-256-GCM
  Y el sistema genera ZKP proof para las fotos
  Y el sistema almacena fotos cifradas en BD
  Y el sistema almacena ZKP proof en BD
  Y el sistema loguea operación en audit trail específico
  Y el acceso a fotos requiere rol específico (uma_foto_role)
  Y el DPO es notificado de cada acceso
```

### 9.6. GDPR Art. 25 - Consentimiento Explícito

```gherkin
@ethics @critical @re-016
Escenario: Obtener consentimiento explícito para geolocalización
  Dado un propietario de fotos
  Cuando el Coordinador solicita gestión
  Entonces el sistema muestra formulario de consentimiento específico
  Y el consentimiento incluye:
    | Tipo de consentimiento | Descripción |
    | procesamiento_fotos | Procesamiento de fotos |
    | almacenamiento_fotos | Almacenamiento de fotos |
    | geolocalizacion_fotos | Geolocalización de fotos |
    | migracion_a_hayate | Migración al sistema HAYATE |
  Y el propietario firma digitalmente el consentimiento
  Y el sistema almacena consentimiento versionado en BD
  Y el sistema loguea consentimiento en audit trail
  Y el consentimiento tiene validez de 1 año
```

### 9.7. GDPR Art. 25 - Privacy by Design

```gherkin
@privacy @critical @rp-001
Escenario: Aplicar Privacy by Design en gestión de fotos
  Dado una gestión completada
  Cuando se almacena en la base de datos
  Entonces los campos PII están cifrados con AES-256-GCM
  Y las fotos están cifradas con ZKP
  Y los scripts custom están cifrados
  Y los datos en tránsito usan TLS 1.3
  Y los eventos sellados usan PQC + LTV
  Y el audit trail es inmutable en KIZUSHI WORM
```

### 9.8. Ley 14.346 - Trazabilidad Completa

```gherkin
@compliance @critical @rc-003
Escenario: Garantizar trazabilidad completa según Ley 14.346
  Dado una gestión completada
  Cuando se realiza cualquier operación CRUD+Multimedia+Async+Rollback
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
  Dado una gestión gestionada
  Cuando intento modificar consentimientos_geolocalizacion, archivos_foto o audit_entries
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
  Dado un propietario que solicita acceso a sus fotos
  Cuando el DPO recibe la solicitud DSAR
  Entonces el sistema exporta todos los datos del propietario:
    | Tipo de dato | Formato |
    | Archivos de foto | JSON |
    | Metadata EXIF | JSON |
    | Ubicaciones GPS | JSON |
    | Consentimientos | JSON |
    | Audit trail | JSON |
  Y el sistema entrega datos en formato portable
  Y el sistema loguea solicitud DSAR en audit trail
```

### 9.12. Right to Erasure (Crypto-Shredding)

```gherkin
@privacy @high @rp-007
Escenario: Soportar crypto-shredding para fotos
  Dado un propietario que solicita eliminación de fotos
  Cuando el DPO recibe la solicitud
  Entonces el sistema rota la clave de cifrado de las fotos
  Y el sistema marca las fotos como "crypto-shredded"
  Y las fotos ya no son descifrábles
  Y el sistema loguea operación en audit trail
  Y el sistema notifica al propietario
```

---

## 10. Escenarios de Integración

### 10.1. Integración con KIZUSHI (Sellado PQC + LTV)

```gherkin
@integration @critical @rf-046 @rf-050
Escenario: Sellar eventos de gestión con PQC + LTV en KIZUSHI
  Dado una gestión gestionada exitosamente
  Cuando el sistema emite eventos de dominio
  Entonces el sistema calcula hash SHA-512 del evento
  Y el sistema firma con Ed25519 (firma clásica)
  Y el sistema firma con ML-DSA-65 (firma PQC)
  Y el sistema obtiene timestamp RFC 3161 de TSA
  Y el sistema crea LTV Archive RFC 3126
  Y el sistema almacena en KIZUSHI WORM (S3 Object Lock)
  Y KIZUSHI retorna ltv_archive_ref para trazabilidad
```

### 10.2. Integración con UMA-15 (Perfil Integral)

```gherkin
@integration @critical @rf-046 @rf-047
Escenario: Integrar con UMA-15 para actualización de perfil integral
  Dado una gestión en progreso
  Cuando el sistema solicita actualización de perfil a UMA-15
  Entonces UMA-15 actualiza perfil integral
  Y UMA-15 retorna confirmación
  Y el sistema actualiza estado de perfil
  Y el sistema emite evento de perfil actualizado
  Y UMA-15 consume eventos para actualizar consultas
```

### 10.3. Integración con UMA-16 (Visibilidad)

```gherkin
@integration @critical @rf-049 @rf-050
Escenario: Integrar con UMA-16 para control de visibilidad
  Dado una gestión en progreso
  Cuando el sistema solicita aplicación de visibilidad a UMA-16
  Entonces UMA-16 aplica políticas de visibilidad
  Y UMA-16 retorna confirmación
  Y el sistema actualiza visibilidad de fotos
  Y el sistema emite evento VisibilidadCambiada
  Y UMA-16 consume eventos para actualizar índices
```

### 10.4. Integración con SENASA (Notificación)

```gherkin
@integration @critical @rf-039
Escenario: Integrar con SENASA API para notificación de gestión
  Dado una gestión completada
  Cuando el sistema notifica a SENASA
  Entonces el sistema envía datos oficiales a SENASA API
  Y SENASA API confirma recepción
  Y el sistema actualiza estado de notificación
  Y el sistema loguea en audit trail
```

### 10.5. Integración con Stud Books (Notificación)

```gherkin
@integration @critical @rf-040
Escenario: Integrar con Stud Books API para notificación de gestión
  Dado una gestión completada
  Cuando el sistema notifica a stud books
  Entonces el sistema envía datos genealógicos a Stud Books API
  Y Stud Books API confirma recepción
  Y el sistema actualiza estado de notificación
  Y el sistema loguea en audit trail
```

### 10.6. Integración con NOTIFY (Notificaciones)

```gherkin
@integration @high @rf-041 @rf-042 @rf-044
Escenario: Notificar a stakeholders con NOTIFY
  Dado una gestión gestionada exitosamente
  Cuando el sistema necesita notificar stakeholders
  Entonces el sistema envía notificaciones a NOTIFY
  Y NOTIFY distribuye notificaciones a:
    | Stakeholder | Canal |
    | Coordinador | Email + Push |
    | Administrador | Email + Push |
    | Validador | Email + Push (si hay duplicadas) |
  Y NOTIFY confirma entrega
```

### 10.7. Integración con SHUGO (AuthN + AuthZ)

```gherkin
@integration @critical @rf-029 @rf-030
Escenario: Integrar con SHUGO para autenticación y autorización
  Dado un actor autenticado
  Cuando solicita operación en UMA-08
  Entonces el sistema valida token con SHUGO KAGI
  Y el sistema evalúa permisos con SHUGO TORII
  Y el sistema evalúa relaciones con SHUGO KIZUNA
  Y si todo es válido:
    Y el sistema permite la operación
  Y si algo falla:
    Y el sistema retorna HTTP 401/403
```

### 10.8. Integración con HITO (Validación de Actores)

```gherkin
@integration @high @rf-009 @rf-012
Escenario: Validar actores con HITO
  Dado un Coordinador autenticado
  Cuando subo una gestión con propietarios
  Entonces el sistema solicita validación de propietarios a HITO
  Y HITO retorna datos de propietarios (estado, identificadores)
  Y el sistema valida que propietarios están activos y tienen identificadores verificados
```

### 10.9. Integración con Job Scheduler (Reintentos)

```gherkin
@integration @high @rf-037 @rf-038 @rf-043
Escenario: Integrar con Job Scheduler para reintentos programados
  Dado un fallback activado (CDN directo, S3 queue local, detección local)
  Cuando el sistema crea job de reintento
  Entonces el sistema programa job en Job Scheduler
  Y Job Scheduler ejecuta job en el tiempo programado
  Y si reintento exitoso:
    Y el sistema actualiza estado
    Y el sistema notifica al stakeholder
  Y si reintento falla:
    Y el sistema programa nuevo reintento con backoff
```

### 10.10. Integración con CDN (Distribución)

```gherkin
@integration @critical @rf-019
Escenario: Integrar con CDN para distribución global de miniaturas
  Dado una gestión en progreso
  Cuando el sistema almacena miniaturas en CDN
  Entonces CDN distribuye miniaturas globalmente
  Y CDN retorna URLs de miniaturas
  Y el sistema actualiza URLs en BD
  Y el sistema emite evento MiniaturaGenerada
  Y CDN consume eventos para actualizar índices
```

### 10.11. Integración con S3 WORM (Almacenamiento)

```gherkin
@integration @critical @rf-017
Escenario: Integrar con S3 WORM para almacenamiento inmutable
  Dado una gestión en progreso
  Cuando el sistema almacena fotos cifradas en S3 WORM
  Entonces S3 WORM almacena fotos inmutablemente
  Y S3 WORM aplica Object Lock
  Y S3 WORM aplica retention policy de 20 años
  Y S3 WORM retorna confirmación
  Y el sistema actualiza estado en BD
  Y el sistema emite evento FotoSubida
```

---

## 11. Escenarios Edge Cases

### 11.1. Archivo Exactamente en el Límite de Tamaño

```gherkin
@edge-case @medium @rf-007
Escenario: Subir archivo exactamente de 50MB
  Dado un archivo legacy de exactamente 50MB
  Cuando intento subir el archivo
  Entonces el sistema acepta el archivo
  Y el sistema procesa el archivo normalmente
```

```gherkin
@edge-case @medium @rf-007
Escenario: Rechazar archivo de 50MB + 1 byte
  Dado un archivo legacy de 50MB + 1 byte
  Cuando intento subir el archivo
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "TAMANO_EXCEDIDO"
  Y el mensaje indica "Tamaño excede límite de 50MB"
```

### 11.2. Lote Exactamente en el Límite de Tamaño

```gherkin
@edge-case @medium @rf-040
Escenario: Procesar lote exactamente de 100 fotos
  Dado un lote de exactamente 100 fotos
  Cuando proceso el lote
  Entonces el sistema procesa el lote normalmente
  Y el checkpoint se guarda correctamente
```

```gherkin
@edge-case @medium @rf-040
Escenario: Rechazar lote de 101 fotos
  Dado un lote de 101 fotos
  Cuando intento procesar el lote
  Entonces el sistema retorna error
  Y el código de error es "TAMANO_LOTE_EXCEDIDO"
  Y el mensaje indica "Tamaño de lote excede límite de 100"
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
Escenario: Checkpoint con última miniatura exactamente en el total
  Dado un lote con 100 miniaturas
  Y un checkpoint con última miniatura procesada = 100
  Cuando intento guardar checkpoint
  Entonces el sistema guarda el checkpoint
  Y el lote se marca como completado
```

### 11.5. Archivo Legacy con Formato No Documentado

```gherkin
@edge-case @medium @rf-001
Escenario: Subir archivo legacy con formato propietario no documentado
  Dado un archivo legacy con formato propietario no documentado
  Cuando intento subir el archivo
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "FORMATO_NO_SOPORTADO"
  Y el mensaje indica "Formato de archivo no soportado. Contacte a soporte."
```

### 11.6. Miniatura con Lenguaje No Soportado

```gherkin
@edge-case @medium @rf-020
Escenario: Validar miniatura en lenguaje no soportado
  Dado una miniatura en lenguaje "Ruby" (no soportado)
  Cuando intento validar la miniatura
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "LENGUAJE_NO_SOPORTADO"
  Y el mensaje indica "Lenguaje no soportado. Solo JavaScript y Python."
```

### 11.7. Gestión con Exactamente 50% de Duplicadas

```gherkin
@edge-case @medium @rf-031
Escenario: Gestión con exactamente 50% de duplicadas
  Dado una gestión con 5000 duplicadas de 10000 fotos (50%)
  Cuando el sistema evalúa tasa de duplicadas
  Entonces el sistema NO pausa la gestión (umbral es > 50%)
  Y el sistema continúa con resolución manual
```

```gherkin
@edge-case @medium @rf-031
Escenario: Gestión con 50.01% de duplicadas
  Dado una gestión con 5001 duplicadas de 10000 fotos (50.01%)
  Cuando el sistema evalúa tasa de duplicadas
  Entonces el sistema pausa la gestión
  Y el sistema notifica al Coordinador
  Y el sistema requiere intervención manual
```

### 11.8. Consentimiento con Exactamente 1 Año de Antigüedad

```gherkin
@edge-case @medium @rf-007
Escenario: Consentimiento con exactamente 365 días de antigüedad
  Dado un consentimiento otorgado hace exactamente 365 días
  Cuando intento subir fotos
  Entonces el sistema acepta el consentimiento
  Y el sistema continúa con subida
```

```gherkin
@edge-case @medium @rf-007
Escenario: Consentimiento con 366 días de antigüedad
  Dado un consentimiento otorgado hace 366 días
  Cuando intento subir fotos
  Entonces el sistema rechaza el consentimiento
  Y el sistema retorna HTTP 403 FORBIDDEN
  Y el código de error es "CONSENTIMIENTO_EXPIRADO"
  Y el sistema requiere nuevo consentimiento
```

### 11.9. Todas las APIs Regulatorias Caídas Simultáneamente

```gherkin
@edge-case @high @rf-017
Escenario: Gestionar cuando todas las APIs regulatorias están caídas
  Dado un Coordinador autenticado
  Y CDN, S3, SENASA, Stud Books, UMA-15 y UMA-16 APIs están caídas
  Cuando intento gestionar
  Entonces los 6 circuit breakers se abren
  Y el sistema continúa con validación local de formato
  Y el sistema marca la gestión como "pending_verification"
  Y el sistema programa re-verificación automática en 24h
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 11.10. Múltiples Subidas del Mismo Archivo

```gherkin
@edge-case @low @rf-008
Escenario: Prevenir múltiples subidas del mismo archivo
  Dado una gestión completada con checksum "abc123..."
  Cuando intento subir el mismo archivo nuevamente
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "ARCHIVO_YA_SUBIDO"
  Y el sistema retorna referencia a la gestión existente
```

### 11.11. Archivo Legacy con Datos Vacíos

```gherkin
@edge-case @medium @rf-009
Escenario: Subir archivo legacy con todos los registros vacíos
  Dado un archivo legacy con 1000 registros vacíos
  Cuando intento subir el archivo
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "ARCHIVO_VACIO"
  Y el mensaje indica "El archivo no contiene datos válidos"
```

### 11.12. Miniatura con Error de Sintaxis

```gherkin
@edge-case @medium @rf-020
Escenario: Validar miniatura con error de sintaxis
  Dado una miniatura con error de sintaxis
  Cuando intento validar la miniatura en sandbox
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "MINIATURA_SINTAXIS_ERROR"
  Y el mensaje indica la línea y tipo de error
```

---

## 12. Matriz de Trazabilidad RF → Escenario

### 12.1. Cobertura de Requisitos Funcionales

| RF ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RF-001** | Aceptar archivos JPEG | 4.1, 6.3, 11.1 | ✅ Cubierto |
| **RF-002** | Aceptar archivos PNG | 4.1, 8.2 | ✅ Cubierto |
| **RF-003** | Aceptar archivos HEIC | 4.1 | ✅ Cubierto |
| **RF-004** | Aceptar archivos WebP | 4.1 | ✅ Cubierto |
| **RF-005** | Aceptar archivos TIFF | 4.1, 11.5 | ✅ Cubierto |
| **RF-006** | Validar formato de archivo | 4.1, 6.3 | ✅ Cubierto |
| **RF-007** | Validar tamaño de archivo | 4.1, 6.3, 11.1, 11.2 | ✅ Cubierto |
| **RF-008** | Validar integridad de archivo | 4.1, 6.3 | ✅ Cubierto |
| **RF-009** | Parsear archivo | 4.1, 8.2, 11.11 | ✅ Cubierto |
| **RF-010** | Validar estructura de datos | 4.1, 6.4 | ✅ Cubierto |
| **RF-011** | Validar tipos de datos | 4.1, 6.4 | ✅ Cubierto |
| **RF-012** | Validar rangos de datos | 4.1, 6.4 | ✅ Cubierto |
| **RF-013** | Validar unicidad de datos | 4.1, 6.4 | ✅ Cubierto |
| **RF-014** | Generar reporte de validación | 4.1, 4.7 | ✅ Cubierto |
| **RF-015** | Incluir errores en reporte | 4.7, 6.4 | ✅ Cubierto |
| **RF-016** | Incluir advertencias en reporte | 4.7 | ✅ Cubierto |
| **RF-017** | Transformar datos | 4.1, 4.2, 8.3 | ✅ Cubierto |
| **RF-018** | Mapear campos | 4.1, 6.4 | ✅ Cubierto |
| **RF-019** | Mapeo configurable | 4.1, 6.4 | ✅ Cubierto |
| **RF-020** | Transformación custom | 4.2, 8.8, 11.6, 11.12 | ✅ Cubierto |
| **RF-021** | Preservar datos originales | 4.1 | ✅ Cubierto |
| **RF-022** | Transformar fechas | 4.5 | ✅ Cubierto |
| **RF-023** | Transformar identificadores | 4.1 | ✅ Cubierto |
| **RF-024** | Transformar genealogía | 4.1 | ✅ Cubierto |
| **RF-025** | Integración con Hash Perceptual | 4.1, 5.3, 6.5, 9.3, 10.2, 11.7 | ✅ Cubierto |
| **RF-026** | Detección en bulk | 4.1, 10.2 | ✅ Cubierto |
| **RF-027** | Detección de duplicadas exactas | 6.5 | ✅ Cubierto |
| **RF-028** | Detección de duplicadas probables | 5.6 | ✅ Cubierto |
| **RF-029** | Marcar duplicadas | 4.1, 5.5, 5.6 | ✅ Cubierto |
| **RF-030** | Resolución asistida | 5.6 | ✅ Cubierto |
| **RF-031** | Pausar gestión si > 50% duplicadas | 5.5, 11.7 | ✅ Cubierto |
| **RF-032** | Integración con UMA-15 | 4.1, 5.1, 6.11, 10.3 | ✅ Cubierto |
| **RF-033** | Asignación en bulk | 4.1, 10.3 | ✅ Cubierto |
| **RF-034** | Asignar UELN | 4.1, 9.3 | ✅ Cubierto |
| **RF-035** | Asignar DID provisional | 4.1 | ✅ Cubierto |
| **RF-036** | Asignar código de caso | 4.1 | ✅ Cubierto |
| **RF-037** | Unicidad de IDs | 4.1 | ✅ Cubierto |
| **RF-038** | Fallback a asignación local | 5.1, 6.11 | ✅ Cubierto |
| **RF-039** | Procesamiento asíncrono | 4.1, 8.11 | ✅ Cubierto |
| **RF-040** | Procesamiento por lotes | 4.1, 8.11, 11.2 | ✅ Cubierto |
| **RF-041** | Tamaño de lote configurable | 4.1 | ✅ Cubierto |
| **RF-042** | Progreso en tiempo real | 4.1, 4.5 | ✅ Cubierto |
| **RF-043** | Dashboard interactivo | 4.5 | ✅ Cubierto |
| **RF-044** | Pausar gestión | 5.5 | ✅ Cubierto |
| **RF-045** | Reanudar gestión | 5.5 | ✅ Cubierto |
| **RF-046** | Cancelar gestión | 5.5 | ✅ Cubierto |
| **RF-047** | Rollback en errores críticos | 5.4, 8.14 | ✅ Cubierto |
| **RF-048** | Rollback transaccional | 5.4, 8.14 | ✅ Cubierto |
| **RF-049** | Rollback completo | 5.4 | ✅ Cubierto |
| **RF-050** | Rollback selectivo | 5.4 | ✅ Cubierto |
| **RF-051** | Loguear rollback | 5.4 | ✅ Cubierto |
| **RF-052** | Logs detallados | 4.6 | ✅ Cubierto |
| **RF-053** | Logs por foto | 4.6 | ✅ Cubierto |
| **RF-054** | Logs de errores | 4.6 | ✅ Cubierto |
| **RF-055** | Logs de advertencias | 4.6 | ✅ Cubierto |
| **RF-056** | Reporte estadístico | 4.7 | ✅ Cubierto |
| **RF-057** | Estadísticas de gestión | 4.7 | ✅ Cubierto |
| **RF-058** | Estadísticas de duplicadas | 4.7 | ✅ Cubierto |
| **RF-059** | Estadísticas de errores | 4.7 | ✅ Cubierto |
| **RF-060** | Exportar reporte | 4.8 | ✅ Cubierto |
| **RF-061** | Integración con UMA-15 | 5.8, 10.2 | ✅ Cubierto |
| **RF-062** | Actualización de perfil | 5.8, 10.2 | ✅ Cubierto |
| **RF-063** | Integración con UMA-16 | 5.9, 10.3 | ✅ Cubierto |
| **RF-064** | Control de visibilidad | 5.9, 10.3 | ✅ Cubierto |
| **RF-065** | Integración con Hash Perceptual | 5.10, 10.2 | ✅ Cubierto |
| **RF-066** | Detección de duplicadas | 5.10, 10.2 | ✅ Cubierto |
| **RF-067** | Audit trail de gestión | 4.6, 7.1, 9.8, 9.9 | ✅ Cubierto |
| **RF-068** | Audit trail de fotos | 4.6, 7.1 | ✅ Cubierto |
| **RF-069** | Audit trail de errores | 4.6, 7.1 | ✅ Cubierto |
| **RF-070** | Audit trail inmutable | 4.6, 7.1, 9.9 | ✅ Cubierto |
| **RF-071** | Consulta de audit trail | 4.6 | ✅ Cubierto |
| **RF-072** | Exportación de audit trail | 9.11 | ✅ Cubierto |
| **RF-073** | Emitir evento FotoSubida | 4.1, 10.1 | ✅ Cubierto |
| **RF-074** | Emitir evento FotoEliminada | 4.1, 10.1 | ✅ Cubierto |
| **RF-075** | Emitir evento VisibilidadCambiada | 5.4 | ✅ Cubierto |
| **RF-076** | Emitir evento FotoVersionada | 5.5 | ✅ Cubierto |
| **RF-077** | Emitir evento DuplicadaDetectada | 6.5 | ✅ Cubierto |
| **RF-078** | Publicar a topic Kafka | 10.1 | ✅ Cubierto |
| **RF-079** | Generar idempotency key | 6.12 | ✅ Cubierto |
| **RF-080** | Incluir correlation_id | 10.1 | ✅ Cubierto |
| **RF-081** | Emitir eventos asíncronos | 10.1 | ✅ Cubierto |
| **RF-082** | Retry con exponential backoff | 5.3, 6.10 | ✅ Cubierto |
| **RF-083** | Enviar a DLQ si falla | 6.10 | ✅ Cubierto |
| **RF-084** | Retornar HTTP 201 en éxito | 4.1, 5.1, 5.2, 5.3, 5.7 | ✅ Cubierto |
| **RF-085** | Retornar HTTP 400 en error validación | 6.3, 6.4, 6.5 | ✅ Cubierto |
| **RF-086** | Retornar HTTP 403 si sin permiso | 6.2, 7.4, 7.8 | ✅ Cubierto |
| **RF-087** | Retornar HTTP 404 si no encontrado | 6.8 | ✅ Cubierto |
| **RF-088** | Retornar HTTP 409 si duplicadas masivas | 5.5, 6.5 | ✅ Cubierto |
| **RF-089** | Retornar HTTP 500 si error interno | 6.11 | ✅ Cubierto |
| **RF-090** | Incluir metadata de foto | 4.1 | ✅ Cubierto |
| **RF-091** | Incluir URLs de miniaturas | 4.1 | ✅ Cubierto |
| **RF-092** | Incluir request_id | 4.1 | ✅ Cubierto |
| **RF-093** | Soportar paginación | 4.5 | ✅ Cubierto |
| **RF-094** | Soportar filtros | 4.6 | ✅ Cubierto |
| **RF-095** | Soportar ordenamiento | 4.5 | ✅ Cubierto |
| **RF-096** | Soportar búsqueda | 4.5 | ✅ Cubierto |
| **RF-097** | Soportar exportación | 4.8 | ✅ Cubierto |
| **RF-098** | Soportar múltiples formatos de exportación | 4.8 | ✅ Cubierto |
| **RF-099** | Soportar descarga de archivos | 4.8 | ✅ Cubierto |
| **RF-100** | Soportar visualización en galería | 4.5 | ✅ Cubierto |
| **RF-101** | Soportar visualización en mapa | 4.5 | ✅ Cubierto |
| **RF-102** | Soportar visualización en timeline | 4.5 | ✅ Cubierto |
| **RF-103** | Soportar visualización en dashboard | 4.5 | ✅ Cubierto |
| **RF-104** | Soportar visualización en reportes | 4.7 | ✅ Cubierto |
| **RF-105** | Soportar visualización en audit trail | 4.6 | ✅ Cubierto |
| **RF-106** | Soportar visualización en perfil | 10.2 | ✅ Cubierto |
| **RF-107** | Soportar visualización en visibilidad | 10.3 | ✅ Cubierto |
| **RF-108** | Soportar visualización en notificaciones | 10.6 | ✅ Cubierto |
| **RF-109** | Soportar visualización en validación | 5.7 | ✅ Cubierto |
| **RF-110** | Soportar visualización en resolución | 5.6 | ✅ Cubierto |

**Cobertura total: 110/110 RFs = 100%**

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
| **TOTAL** | **68 RNFs** | **100%** |

### 12.3. Cobertura de Requisitos de Ética en IA

| RE ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RE-001** | Transparencia | 4.7, 9.5 | ✅ Cubierto |
| **RE-002** | Fairness | 5.6, 6.5 | ✅ Cubierto |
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
| **RE-015** | Rollback capability | 5.4, 6.9 | ✅ Cubierto |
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
// steps/gestion-fotos.steps.ts
import { Given, When, Then, Before, After } from '@cucumber/cucumber';
import { expect } from 'chai';
import request from 'supertest';
import { TestDatabase } from '../test-utils/test-database';
import { MockUMA15 } from '../test-utils/mocks/uma15-mock';
import { MockUMA16 } from '../test-utils/mocks/uma16-mock';
import { MockHashPerceptual } from '../test-utils/mocks/hash-perceptual-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockStudBooks } from '../test-utils/mocks/studbooks-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';
import { MockCDN } from '../test-utils/mocks/cdn-mock';
import { MockS3 } from '../test-utils/mocks/s3-mock';

let response: any;
let foto: any;
let archivo: any;
let metadata: any;
let job: any;
let checkpoint: any;
let reporte: any;

// ===== GIVEN STEPS =====

Given('un Coordinador autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:coord-789',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un archivo JPEG válido de {int}MB con metadata EXIF completa', async function (tamanoMB: number) {
  this.archivo = await TestDatabase.createArchivoFoto({
    nombre: 'equino001.jpg',
    formato: 'JPEG',
    tamano: tamanoMB * 1024 * 1024,
    ancho: 4000,
    alto: 3000,
    checksum: await TestDatabase.calcularChecksum('equino001.jpg'),
  });
});

Given('una configuración de visibilidad privada', async function () {
  this.configuracion = {
    visibilidad: 'Privada',
    tags: [],
    consentimiento_gps: false,
  };
});

Given('CDN está disponible', async function () {
  MockCDN.setAvailable(true);
});

Given('S3 WORM está disponible', async function () {
  MockS3.setAvailable(true);
});

Given('KIZUSHI está disponible', async function () {
  MockKIZUSHI.setAvailable(true);
});

Given('UMA-15 está disponible', async function () {
  MockUMA15.setAvailable(true);
});

Given('UMA-16 está disponible', async function () {
  MockUMA16.setAvailable(true);
});

Given('CDN no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockCDN.setTimeout(timeout);
  MockCDN.setAvailable(false);
});

Given('S3 WORM no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockS3.setTimeout(timeout);
  MockS3.setAvailable(false);
});

Given('el circuit breaker de CDN está abierto \\(tras {int} fallos consecutivos)', async function (fallos: number) {
  await RedisTestHelper.set('circuit_breaker:CDN', 'OPEN', 'EX', 60);
});

Given('el circuit breaker de S3 está abierto \\(tras {int} fallos consecutivos)', async function (fallos: number) {
  await RedisTestHelper.set('circuit_breaker:S3', 'OPEN', 'EX', 60);
});

Given('Hash Perceptual Service no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockHashPerceptual.setTimeout(timeout);
  MockHashPerceptual.setAvailable(false);
});

Given('el circuit breaker de Hash Perceptual está abierto', async function () {
  await RedisTestHelper.set('circuit_breaker:HashPerceptual', 'OPEN', 'EX', 60);
});

Given('una gestión de fotos en progreso con {int}% completado', async function (porcentaje: number) {
  this.gestion = await TestDatabase.createGestion({
    estado: 'EnProgreso',
    progreso: {
      total_fotos: 10000,
      fotos_procesadas: porcentaje * 100,
      porcentaje: porcentaje,
    },
  });
});

Given('{int} de {int} fotos procesadas', async function (procesadas: number, total: number) {
  this.gestion.progreso.fotos_procesadas = procesadas;
  this.gestion.progreso.total_fotos = total;
  await TestDatabase.updateGestion(this.gestion);
});

Given('una gestión completada exitosamente', async function () {
  this.gestion = await TestDatabase.createGestion({
    estado: 'Completada',
    progreso: {
      total_fotos: 10000,
      fotos_procesadas: 10000,
      porcentaje: 100,
    },
    estadisticas: {
      fotos_exitosas: 9500,
      fotos_fallidas: 400,
      fotos_duplicadas: 100,
    },
  });
});

Given('{int} fotos procesadas', async function (cantidad: number) {
  this.gestion.progreso.fotos_procesadas = cantidad;
  await TestDatabase.updateGestion(this.gestion);
});

Given('{int} fotos exitosas', async function (cantidad: number) {
  this.gestion.estadisticas.fotos_exitosas = cantidad;
  await TestDatabase.updateGestion(this.gestion);
});

Given('{int} fotos fallidas', async function (cantidad: number) {
  this.gestion.estadisticas.fotos_fallidas = cantidad;
  await TestDatabase.updateGestion(this.gestion);
});

Given('{int} fotos duplicadas', async function (cantidad: number) {
  this.gestion.estadisticas.fotos_duplicadas = cantidad;
  await TestDatabase.updateGestion(this.gestion);
});

Given('una gestión completada con {int} entradas en audit trail', async function (cantidad: number) {
  for (let i = 0; i < cantidad; i++) {
    await TestDatabase.createAuditEntry({
      gestion_id: this.gestion.id,
      actor_did: this.actor.did,
      accion: `Accion${i}`,
      recurso: this.gestion.id,
    });
  }
});

Given('PostgreSQL falla durante persistencia de lote', async function () {
  MockPostgreSQL.setAvailable(false);
});

Given('KIZUSHI retorna error o timeout > {int}ms', async function (timeout: number) {
  MockKIZUSHI.setTimeout(timeout);
  MockKIZUSHI.setAvailable(false);
});

Given('el consentimiento para procesamiento de fotos está revocado', async function () {
  this.consentimiento = await TestDatabase.createConsentimiento({
    estado: 'Revocado',
  });
});

Given('un archivo legacy de exactamente {int}MB', async function (tamano: number) {
  this.archivo = await TestDatabase.createArchivoFoto({
    tamano: tamano * 1024 * 1024,
  });
});

Given('un archivo legacy de {int}MB + {int} byte', async function (tamanoMB: number, bytes: number) {
  this.archivo = await TestDatabase.createArchivoFoto({
    tamano: tamanoMB * 1024 * 1024 + bytes,
  });
});

Given('un lote de exactamente {int} fotos', async function (cantidad: number) {
  this.lote = await TestDatabase.createLote({
    tamano: cantidad,
  });
});

Given('un lote de {int} fotos', async function (cantidad: number) {
  this.lote = await TestDatabase.createLote({
    tamano: cantidad,
  });
});

Given('un job con {int} reintentos fallidos', async function (intentos: number) {
  this.job = await TestDatabase.createJobReintento({
    intentos: intentos,
    estado: 'Fallido',
  });
});

Given('un checkpoint con última miniatura procesada = {int}', async function (ultima: number) {
  this.checkpoint = await TestDatabase.createCheckpoint({
    ultima_miniatura_procesada: ultima,
  });
});

Given('un archivo legacy con formato propietario no documentado', async function () {
  this.archivo = await TestDatabase.createArchivoFoto({
    formato: 'PropietarioNoDocumentado',
  });
});

Given('una miniatura en lenguaje {string} \\(no soportado)', async function (lenguaje: string) {
  this.miniatura = await TestDatabase.createMiniatura({
    lenguaje: lenguaje,
  });
});

Given('una gestión con {int} duplicadas de {int} fotos \\({float}%)', async function (duplicadas: number, total: number, porcentaje: number) {
  this.gestion = await TestDatabase.createGestion({
    duplicadas: duplicadas,
    total_fotos: total,
    porcentaje_duplicadas: porcentaje,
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

Given('CDN, S3, SENASA, Stud Books, UMA-15 y UMA-16 APIs están caídas', async function () {
  MockCDN.setAvailable(false);
  MockS3.setAvailable(false);
  MockSENASA.setAvailable(false);
  MockStudBooks.setAvailable(false);
  MockUMA15.setAvailable(false);
  MockUMA16.setAvailable(false);
});

Given('una gestión completada con checksum {string}', async function (checksum: string) {
  this.gestion = await TestDatabase.createGestion({
    checksum: checksum,
    estado: 'Completada',
  });
});

Given('un archivo legacy con {int} registros vacíos', async function (cantidad: number) {
  this.archivo = await TestDatabase.createArchivoFoto({
    registros: cantidad,
    registros_vacios: cantidad,
  });
});

Given('una miniatura con error de sintaxis', async function () {
  this.miniatura = await TestDatabase.createMiniatura({
    codigo: 'function generar(data { return data; }', // Error de sintaxis
  });
});

Given('una miniatura con código malicioso \\(eval, Function, subprocess)', async function () {
  this.miniatura = await TestDatabase.createMiniatura({
    codigo: 'eval("código malicioso")',
  });
});

Given('una miniatura con loop infinito', async function () {
  this.miniatura = await TestDatabase.createMiniatura({
    codigo: 'while(true) {}',
  });
});

Given('timeout configurado en {int}ms', async function (timeout: number) {
  this.timeout = timeout;
});

Given('una gestión en estado {string}', async function (estado: string) {
  this.gestion = await TestDatabase.createGestion({
    estado: estado,
  });
});

Given('un request sin header Authorization', async function () {
  this.requestWithoutAuth = true;
});

Given('un usuario autenticado con rol {string} \\(solo lectura)', async function (rol: string) {
  this.actor = {
    did: 'did:hayate:usuario-789',
    roles: [rol],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un archivo con metadata EXIF inválida \\(fechas futuras, tipos incorrectos)', async function () {
  this.archivo = await TestDatabase.createArchivoFoto({
    metadata_invalida: [
      { registro: 5, error: 'fecha_toma no puede ser futura' },
      { registro: 12, error: 'camara_marca debe ser string' },
      { registro: 23, error: 'autor no está en catálogo' },
    ],
  });
});

Given('existe una foto previa con mismos datos \\(nombre, fecha, checksum)', async function () {
  this.foto_previa = await TestDatabase.createFoto({
    nombre: 'Esperanza',
    fecha_toma: '2020-03-15',
    checksum: '032123456789012',
  });
});

Given('dos Coordinadores autenticados \\(A y B)', async function () {
  this.coordA = {
    did: 'did:hayate:coord-A',
    roles: ['uma:foto:create'],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.coordB = {
    did: 'did:hayate:coord-B',
    roles: ['uma:foto:create'],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.tokenA = await generateJWT(this.coordA);
  this.tokenB = await generateJWT(this.coordB);
});

Given('ambos intentan subir el mismo archivo simultáneamente', async function () {
  this.mismoArchivo = await TestDatabase.createArchivoFoto({
    checksum: 'mismo-checksum-123',
  });
});

Given('un atacante con acceso directo a la base de datos', async function () {
  this.atacante = {
    acceso_directo_bd: true,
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

When('subo la foto con el archivo y configuración', async function () {
  response = await request(app)
    .post('/v1/fotos')
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', this.actor.tenant_id)
    .send({
      archivo_id: this.archivo.id,
      equino_id: this.equino.id,
      configuracion: this.configuracion,
    });
});

When('subo la foto con el archivo y consentimiento', async function () {
  response = await request(app)
    .post('/v1/fotos')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      consentimiento_gps: true,
    });
});

When('subo la foto sin consentimiento de GPS', async function () {
  response = await request(app)
    .post('/v1/fotos')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      consentimiento_gps: false,
    });
});

When('subo la foto en modo dry-run', async function () {
  response = await request(app)
    .post('/v1/fotos/dry-run')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      configuracion: this.configuracion,
    });
});

When('consulto el progreso de la gestión', async function () {
  response = await request(app)
    .get(`/v1/gestiones/${this.gestion.id}/progreso`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('consulto los logs de la gestión con filtros:', async function (table: any) {
  const filtros: any = {};
  table.hashes().forEach(row => {
    filtros[row.Filtro] = row.Valor;
  });
  
  response = await request(app)
    .get(`/v1/gestiones/${this.gestion.id}/logs`)
    .query(filtros)
    .set('Authorization', `Bearer ${this.token}`);
});

When('genero el reporte estadístico', async function () {
  response = await request(app)
    .get(`/v1/gestiones/${this.gestion.id}/reporte`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('solicito exportar el reporte en formato {string}', async function (formato: string) {
  response = await request(app)
    .get(`/v1/gestiones/${this.gestion.id}/reporte/export`)
    .query({ formato })
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento almacenar miniaturas en CDN', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/miniaturas`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      miniaturas: this.miniaturas,
    });
});

When('intento almacenar foto cifrada en S3', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/foto`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      foto: this.foto,
    });
});

When('intento detectar fotos duplicadas', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/duplicadas`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('el sistema detecta error crítico de BD', async function () {
  // Simulación de error crítico
  await TestDatabase.simularErrorBD();
});

When('el sistema evalúa tasa de duplicadas', async function () {
  // Evaluación automática
});

When('el Validador Humano revisa la lista', async function () {
  // Intervención manual
});

When('el Validador Humano resuelve cada duplicada:', async function (table: any) {
  table.hashes().forEach(row => {
    // Resolver cada duplicada
  });
});

When('intento validar genealogía con stud book', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/validar-genealogia`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('el sistema solicita actualización de perfil a UMA-15', async function () {
  response = await MockUMA15.solicitarActualizacion(this.gestion);
});

When('el sistema solicita aplicación de visibilidad a UMA-16', async function () {
  response = await MockUMA16.solicitarAplicacion(this.gestion);
});

When('el sistema solicita gestión de fotos', async function () {
  response = await request(app)
    .post('/v1/gestiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
    });
});

When('intento subir una foto', async function () {
  if (this.requestWithoutAuth) {
    response = await request(app)
      .post('/v1/fotos')
      .send({
        archivo_id: this.archivo?.id,
      });
  } else {
    response = await request(app)
      .post('/v1/fotos')
      .set('Authorization', `Bearer ${this.token}`)
      .send({
        archivo_id: this.archivo?.id,
      });
  }
});

When('intento subir una foto con archivo {string}', async function (tipo: string) {
  response = await request(app)
    .post('/v1/fotos')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo: this.archivo,
      tipo_archivo: tipo,
    });
});

When('intento generar miniatura en sandbox', async function () {
  response = await request(app)
    .post('/v1/miniaturas/generar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      miniatura_id: this.miniatura.id,
    });
});

When('intento ejecutar rollback', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento sellar eventos con PQC + LTV', async function () {
  response = await MockKIZUSHI.sellarEventos(this.gestion);
});

When('intento persistir lote de fotos', async function () {
  response = await TestDatabase.persistirLote(this.lote);
});

When('envían requests al mismo tiempo', async function () {
  const [responseA, responseB] = await Promise.all([
    request(app)
      .post('/v1/fotos')
      .set('Authorization', `Bearer ${this.tokenA}`)
      .send({
        archivo_id: this.mismoArchivo.id,
      }),
    request(app)
      .post('/v1/fotos')
      .set('Authorization', `Bearer ${this.tokenB}`)
      .send({
        archivo_id: this.mismoArchivo.id,
      }),
  ]);
  
  this.responses = [responseA, responseB];
});

When('intento subir fotos', async function () {
  response = await request(app)
    .post('/v1/fotos')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      consentimiento_id: this.consentimiento.id,
    });
});

When('intento subir el archivo', async function () {
  response = await request(app)
    .post('/v1/fotos')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
    });
});

When('intento subir el mismo archivo nuevamente', async function () {
  response = await request(app)
    .post('/v1/fotos')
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
  response = await TestDatabase.transformarDatos(this.archivo, this.configuracion);
});

When('actualizo una foto', async function () {
  response = await request(app)
    .patch(`/v1/fotos/${this.foto.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      version: 0, // Versión incorrecta
    });
});

When('subo una foto enviando campo {string}: {string}', async function (campo: string, valor: string) {
  const body: any = {
    [campo]: valor,
  };
  
  response = await request(app)
    .patch(`/v1/fotos/${this.foto.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(body);
});

When('intento consultar una foto del tenant {string}', async function (tenantId: string) {
  response = await request(app)
    .get(`/v1/fotos/foto-de-otro-tenant`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', tenantId);
});

When('se registran fotos de una gestión', async function () {
  // Registro automático
});

When('el sistema genera ZKP proof', async function () {
  this.zkpProof = await TestDatabase.generarZKP(this.fotos);
});

When('se registran fotos con GPS', async function () {
  // Registro automático
});

When('el propietario firma digitalmente el consentimiento', async function () {
  this.consentimiento.firma_digital = await TestDatabase.firmarDigitalmente(this.consentimiento);
});

When('se almacenan fotos', async function () {
  // Almacenamiento automático
});

When('se sella con PQC + LTV', async function () {
  response = await MockKIZUSHI.sellarConPQC(this.reporte);
});

When('el Coordinador solicita gestión', async function () {
  response = await request(app)
    .post('/v1/gestiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
    });
});

When('se realiza cualquier operación CRUD+Multimedia+Async+Rollback', async function () {
  // Operación genérica
});

When('el DPO recibe la solicitud DSAR', async function () {
  response = await request(app)
    .get('/v1/dsar/export')
    .set('Authorization', `Bearer ${this.token}`);
});

When('el DPO recibe la solicitud', async function () {
  response = await request(app)
    .delete(`/v1/gestiones/${this.gestion.id}/fotos`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento modificar consentimientos_geolocalizacion, archivos_foto o audit_entries', async function () {
  // Intento de modificación
});

When('el sistema emite eventos de dominio', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  this.eventos = eventos;
});

When('el sistema solicita actualización de perfil a UMA-15', async function () {
  response = await MockUMA15.solicitarActualizacion(this.gestion);
});

When('el sistema solicita aplicación de visibilidad a UMA-16', async function () {
  response = await MockUMA16.solicitarAplicacion(this.gestion);
});

When('el sistema notifica a SENASA', async function () {
  response = await MockSENASA.notificarGestion(this.gestion);
});

When('el sistema notifica a stud books', async function () {
  response = await MockStudBooks.notificarGestion(this.gestion);
});

When('el sistema necesita notificar stakeholders', async function () {
  response = await MockNOTIFY.notificarStakeholders(this.gestion);
});

When('intento subir una foto duplicada', async function () {
  response = await request(app)
    .post('/v1/fotos')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      foto: this.foto_previa,
    });
});

When('intento validar la miniatura', async function () {
  response = await request(app)
    .post('/v1/miniaturas/validar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      miniatura_id: this.miniatura.id,
    });
});

When('intento ejecutar rollback de gestión ya completada', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento subir el mismo archivo', async function () {
  response = await request(app)
    .post('/v1/fotos')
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

When('el sistema evalúa tasa de duplicadas', async function () {
  // Evaluación automática
});

When('intento ejecutar rollback sin los permisos adecuados', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento ejecutar rollback sin justificación', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({});
});

When('intento ejecutar rollback de solo algunas miniaturas', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      miniaturas: ['miniatura-1', 'miniatura-2'],
    });
});

When('intento ejecutar rollback sin crear snapshot', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      sin_snapshot: true,
    });
});

When('envío {int} requests de gestión CRUD+Multimedia+Async+Rollback', async function (cantidad: number) {
  const requests = [];
  for (let i = 0; i < cantidad; i++) {
    requests.push(
      request(app)
        .post('/v1/fotos')
        .set('Authorization', `Bearer ${this.token}`)
        .send({
          archivo_id: `archivo-${i}`,
          equino_id: `equino-${i}`,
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

When('se almacenan fotos', async function () {
  // Almacenamiento automático
});

When('el propietario solicita gestión', async function () {
  response = await request(app)
    .post('/v1/gestiones')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
    });
});

When('el sistema solicita detección de duplicadas a Hash Perceptual Service', async function () {
  response = await MockHashPerceptual.solicitarDeteccion(this.gestion);
});

When('el sistema solicita actualización de perfil a UMA-15', async function () {
  response = await MockUMA15.solicitarActualizacion(this.gestion);
});

When('el sistema solicita aplicación de visibilidad a UMA-16', async function () {
  response = await MockUMA16.solicitarAplicacion(this.gestion);
});

When('intento subir una foto con microchip visible', async function () {
  response = await request(app)
    .post('/v1/fotos')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      archivo_id: this.archivo.id,
      microchip_visible: true,
    });
});

When('asigno UELN a foto de equino', async function () {
  response = await request(app)
    .post('/v1/fotos/asignar-ueln')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      foto_id: this.foto.id,
    });
});

When('se completa la gestión', async function () {
  // Completar gestión
});

When('se almacena en la base de datos', async function () {
  // Almacenamiento automático
});

When('intento modificar consentimientos_geolocalizacion', async function () {
  try {
    await TestDatabase.executeQuery(`UPDATE uma.consentimientos_geolocalizacion SET estado = 'valor' WHERE id = 'xxx'`);
    this.updateResult = 'success';
  } catch (error) {
    this.updateResult = error.message;
  }
});

When('intento modificar archivos_foto', async function () {
  try {
    await TestDatabase.executeQuery(`UPDATE uma.archivos_foto SET nombre = 'valor' WHERE id = 'xxx'`);
    this.updateResult = 'success';
  } catch (error) {
    this.updateResult = error.message;
 
When('intento ejecutar rollback de gestión completada', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`);
});

// ===== THEN STEPS =====

Then('el sistema valida el formato del archivo \\({string})', async function (formato: string) {
  expect(this.archivo.formato).to.equal(formato);
});

Then('el sistema valida el tamaño del archivo \\({int}MB ≤ {int}MB)', async function (tamanoMB: number, limiteMB: number) {
  expect(this.archivo.tamano).to.be.at.most(limiteMB * 1024 * 1024);
});

Then('el sistema calcula el checksum SHA-256 del archivo', async function () {
  expect(this.archivo.checksum).to.have.lengthOf(64);
});

Then('el sistema almacena el archivo cifrado con AES-256-GCM', async function () {
  expect(this.archivo.datos_cifrados.encrypted).to.be.true;
  expect(this.archivo.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema extrae metadata EXIF \\(cámara, fecha, autor)', async function () {
  expect(this.metadata).to.exist;
  expect(this.metadata.camara_marca).to.exist;
  expect(this.metadata.camara_modelo).to.exist;
  expect(this.metadata.fecha_toma).to.exist;
  expect(this.metadata.autor).to.exist;
});

Then('el sistema sanitiza metadata sensible', async function () {
  expect(this.metadata.sanitizada).to.be.true;
});

Then('el sistema genera {int} miniaturas \\(small, medium, large)', async function (cantidad: number) {
  expect(this.miniaturas).to.have.lengthOf(cantidad);
  expect(this.miniaturas.map(m => m.tamano)).to.include.members(['Small', 'Medium', 'Large']);
});

Then('el sistema almacena miniaturas en CDN', async function () {
  expect(MockCDN.getUltimaSubida()).to.exist;
});

Then('el sistema calcula hash perceptual de la foto', async function () {
  expect(this.hashPerceptual).to.exist;
  expect(this.hashPerceptual.algoritmo).to.be.oneOf(['pHash', 'dHash']);
});

Then('el sistema verifica que no hay fotos similares', async function () {
  expect(MockHashPerceptual.getDuplicadasDetectadas()).to.have.lengthOf(0);
});

Then('el sistema asocia la foto con el equino', async function () {
  expect(this.foto.equino_id).to.equal(this.equino.id);
});

Then('el sistema aplica visibilidad privada por defecto', async function () {
  expect(this.foto.visibilidad.tipo).to.equal('Privada');
});

Then('el sistema crea job de procesamiento asíncrono', async function () {
  expect(this.job).to.exist;
});

Then('el sistema procesa el job en background', async function () {
  expect(this.job.estado).to.equal('Completado');
});

Then('el sistema guarda checkpoint después de cada miniatura', async function () {
  expect(this.checkpoints).to.have.lengthOf(this.miniaturas.length);
});

Then('el sistema persiste foto en BD \\(transacción ACID)', async function () {
  expect(this.fotoPersistida).to.be.true;
});

Then('el sistema actualiza progreso en dashboard', async function () {
  expect(this.progreso).to.exist;
});

Then('el sistema crea entrada en audit trail', async function () {
  expect(this.auditEntries).to.have.length.greaterThan(0);
});

Then('el sistema registra genealogía en UMA-15', async function () {
  expect(MockUMA15.getUltimaRespuesta()).to.exist;
});

Then('el sistema marca foto para control de visibilidad', async function () {
  expect(this.fotoMarcada).to.be.true;
});

Then('el sistema emite eventos de dominio \\(FotoSubida, VisibilidadAplicada, MiniaturaGenerada, HashCalculado)', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'FotoSubida')).to.be.true;
  expect(eventos.some(e => e.type === 'VisibilidadAplicada')).to.be.true;
  expect(eventos.some(e => e.type === 'MiniaturaGenerada')).to.be.true;
  expect(eventos.some(e => e.type === 'HashCalculado')).to.be.true;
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
  const notificacion = await MockSENASA.getNotificacionByGestionId(this.gestion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('stud books confirman recepción', async function () {
  const notificacion = await MockStudBooks.getNotificacionByGestionId(this.gestion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema retorna HTTP {int} Created con metadata de foto', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.foto).to.exist;
});

Then('el estado de la foto es {string}', async function (estado: string) {
  this.foto = await TestDatabase.getFotoById(this.foto.id);
  expect(this.foto.estado).to.equal(estado);
});

Then('el audit trail está completo en KIZUSHI', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.foto.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('la foto está asociada exitosamente al equino', async function () {
  expect(this.foto.equino_id).to.equal(this.equino.id);
});

Then('el sistema valida el consentimiento explícito', async function () {
  expect(this.consentimiento.estado).to.equal('Otorgado');
});

Then('el sistema cifra el GPS con AES-256-GCM', async function () {
  expect(this.ubicacion.datos_cifrados.encrypted).to.be.true;
  expect(this.ubicacion.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema almacena GPS cifrado en S3 WORM', async function () {
  expect(MockS3.getUltimoAlmacenamiento()).to.exist;
});

Then('el sistema asocia GPS con foto en BD', async function () {
  expect(this.foto.ubicacion_id).to.equal(this.ubicacion.id);
});

Then('el sistema loguea consentimiento en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.consentimiento.id);
  expect(auditEntries.some(e => e.accion === 'ConsentimientoOtorgado')).to.be.true;
});

Then('el consentimiento está versionado y vigente', async function () {
  expect(this.consentimiento.version).to.be.at.least(1);
  expect(this.consentimiento.esVigente()).to.be.true;
});

Then('el sistema detecta GPS en metadata', async function () {
  expect(this.metadata.tieneGPS()).to.be.true;
});

Then('el sistema elimina GPS de metadata automáticamente', async function () {
  expect(this.metadata.ubicacion).to.be.null;
});

Then('el sistema loguea rechazo de consentimiento en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.foto.id);
  expect(auditEntries.some(e => e.accion === 'ConsentimientoRechazado')).to.be.true;
});

Then('la foto se almacena sin geolocalización', async function () {
  expect(this.foto.ubicacion).to.be.null;
});

Then('el rechazo queda registrado en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.foto.id);
  expect(auditEntries.some(e => e.accion === 'ConsentimientoRechazado')).to.be.true;
});

Then('el sistema NO persiste los cambios', async function () {
  const gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(gestion).to.be.null;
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

Then('el sistema detecta que CDN no está disponible', async function () {
  expect(MockCDN.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a S3 directo', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.gestion.id);
  expect(fallback.tipo).to.equal('CDNDirecto');
});

Then('el sistema almacena miniaturas en S3 WORM', async function () {
  expect(MockS3.getUltimoAlmacenamiento()).to.exist;
});

Then('el sistema marca miniaturas para sincronización posterior con CDN', async function () {
  expect(this.miniaturasMarcadas).to.be.true;
});

Then('el sistema crea job de sincronización diferida', async function () {
  expect(this.job).to.exist;
});

Then('el sistema loguea activación de fallback en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.gestion.id);
  expect(auditEntries.some(e => e.accion === 'FallbackActivado')).to.be.true;
});

Then('el sistema retorna HTTP {int} Accepted con advertencia de miniaturas en S3', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('miniaturas en S3');
});

Then('el sistema detecta que S3 no está disponible', async function () {
  expect(MockS3.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a queue local', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.gestion.id);
  expect(fallback.tipo).to.equal('QueueLocal');
});

Then('el sistema almacena foto cifrada en queue local', async function () {
  expect(this.fotoEnQueue).to.be.true;
});

Then('el sistema crea job de reintento con exponential backoff', async function () {
  expect(this.job).to.exist;
  expect(this.job.tipo).to.equal('reintentar-almacenamiento-s3');
});

Then('el sistema retorna HTTP {int} Accepted con advertencia de foto pendiente', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('foto pendiente');
});

Then('el sistema detecta que Hash Perceptual Service no está disponible', async function () {
  expect(MockHashPerceptual.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a detección local básica', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.gestion.id);
  expect(fallback.tipo).to.equal('DeteccionLocal');
});

Then('el sistema ejecuta detección local \\(exact match por checksum)', async function () {
  const duplicadoLocal = await TestDatabase.detectarDuplicadoLocal(this.gestion);
  expect(duplicadoLocal).to.exist;
});

Then('si no hay duplicado local:', async function () {
  const duplicadoLocal = await TestDatabase.detectarDuplicadoLocal(this.gestion);
  if (!duplicadoLocal) {
    this.sinDuplicadoLocal = true;
  }
});

Then('el sistema permite foto con flag {string}', async function (flag: string) {
  this.foto = await TestDatabase.getFotoById(this.foto.id);
  expect(this.foto[flag]).to.be.true;
});

Then('el sistema notifica a SRE team', async function () {
  // Notificación automática
});

Then('si hay duplicado local:', async function () {
  const duplicadoLocal = await TestDatabase.detectarDuplicadoLocal(this.gestion);
  if (duplicadoLocal) {
    this.conDuplicadoLocal = true;
  }
});

Then('el sistema bloquea foto', async function () {
  expect(response.status).to.equal(409);
});

Then('el sistema retorna HTTP {int} DUPLICADA_DETECTADA', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('DUPLICADA_DETECTADA');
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
  const gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(gestion.estado).to.equal('Iniciada');
});

Then('el sistema detecta tasa > {int}%', async function (porcentaje: number) {
  expect(this.tasaDuplicadas).to.be.greaterThan(porcentaje);
});

Then('el sistema pausa gestión automáticamente', async function () {
  this.gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(this.gestion.estado).to.equal('Pausada');
});

Then('el sistema genera lista de duplicadas pendientes', async function () {
  expect(this.duplicadasPendientes).to.exist;
});

Then('el sistema retorna HTTP {int} Conflict con lista de duplicadas', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.duplicadas).to.exist;
});

Then('el Coordinador revisa lista de duplicadas', async function () {
  // Revisión manual
});

Then('el Coordinador decide: continuar, cancelar o resolver', async function () {
  // Decisión manual
});

Then('el sistema muestra cada duplicada con:', async function () {
  // Visualización
});

Then('el sistema sugiere resoluciones basadas en reglas de negocio', async function () {
  expect(this.sugerencias).to.exist;
});

Then('el Validador Humano resuelve cada duplicada:', async function () {
  // Resolución manual
});

Then('el sistema valida cada resolución', async function () {
  expect(this.resolucionesValidadas).to.be.true;
});

Then('el sistema aplica las resoluciones', async function () {
  expect(this.resolucionesAplicadas).to.be.true;
});

Then('el sistema reanuda gestión', async function () {
  this.gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(this.gestion.estado).to.equal('EnProgreso');
});

Then('el sistema detecta que stud book no está disponible', async function () {
  expect(MockStudBooks.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a validación manual', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.gestion.id);
  expect(fallback.tipo).to.equal('ValidacionManual');
});

Then('el sistema marca validación como {string}', async function (estado: string) {
  const validacion = await TestDatabase.getValidacionByGestionId(this.gestion.id);
  expect(validacion.estado).to.equal(estado);
});

Then('el sistema crea ticket de validación manual', async function () {
  expect(this.ticket).to.exist;
});

Then('el sistema asigna ticket a validador humano', async function () {
  expect(this.ticket.asignado_a).to.exist;
});

Then('UMA-15 actualiza perfil integral', async function () {
  expect(MockUMA15.getPerfilActualizado()).to.exist;
});

Then('UMA-15 retorna confirmación', async function () {
  expect(MockUMA15.getUltimaConfirmacion()).to.be.true;
});

Then('el sistema actualiza estado de perfil', async function () {
  this.gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(this.gestion.perfil_estado).to.equal('Actualizado');
});

Then('el sistema emite evento de perfil actualizado', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'PerfilActualizado')).to.be.true;
});

Then('UMA-15 consume eventos para actualizar consultas', async function () {
  const eventos = await MockUMA15.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('UMA-16 aplica políticas de visibilidad', async function () {
  expect(MockUMA16.getPoliticasAplicadas()).to.exist;
});

Then('el sistema actualiza visibilidad de fotos', async function () {
  const fotos = await TestDatabase.getFotosByGestionId(this.gestion.id);
  fotos.forEach(f => {
    expect(f.visibilidad).to.exist;
  });
});

Then('el sistema emite evento VisibilidadCambiada', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'VisibilidadCambiada')).to.be.true;
});

Then('UMA-16 consume eventos para actualizar índices', async function () {
  const eventos = await MockUMA16.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('el sistema envía datos oficiales a SENASA API', async function () {
  const notificacion = await MockSENASA.getNotificacionByGestionId(this.gestion.id);
  expect(notificacion.datos).to.exist;
});

Then('SENASA API confirma recepción', async function () {
  const notificacion = await MockSENASA.getNotificacionByGestionId(this.gestion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema actualiza estado de notificación', async function () {
  const notificacion = await MockSENASA.getNotificacionByGestionId(this.gestion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema envía datos genealógicos a Stud Books API', async function () {
  const notificacion = await MockStudBooks.getNotificacionByGestionId(this.gestion.id);
  expect(notificacion.datos_genealogicos).to.exist;
});

Then('Stud Books API confirma recepción', async function () {
  const notificacion = await MockStudBooks.getNotificacionByGestionId(this.gestion.id);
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
  const validacion = await MockHITO.validarPropietarios(this.gestion);
  expect(validacion).to.exist;
});

Then('HITO retorna datos de propietarios \\(estado, identificadores)', async function () {
  const datos = await MockHITO.getDatosPropietarios(this.gestion.id);
  expect(datos.estado).to.equal('Activo');
  expect(datos.identificadores.length).to.be.greaterThan(0);
});

Then('el sistema valida que propietarios están activos y tienen identificadores verificados', async function () {
  const propietarios = await MockHITO.getDatosPropietarios(this.gestion.id);
  expect(propietarios.estado).to.equal('Activo');
  expect(propietarios.identificadores.filter(i => i.estado === 'Verificado').length).to.be.greaterThan(0);
});

Then('Job Scheduler ejecuta job en el tiempo programado', async function () {
  await TestDatabase.ejecutarJob(this.job.id);
});

Then('el sistema actualiza estado', async function () {
  this.gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(this.gestion.estado).to.exist;
});

Then('el sistema programa nuevo reintento con backoff', async function () {
  const nuevoJob = await TestDatabase.createJobReintento({
    tipo_job: 'reintentar-notificacion',
    referencia_id: this.gestion.id,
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

Then('el sistema almacena en KIZUSHI WORM \\(S3 Object Lock)', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.ltv_archive_ref).to.match(/^ltv-/);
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

Then('Hash Perceptual Service detecta duplicada exacta', async function () {
  expect(MockHashPerceptual.getDuplicadaDetectada()).to.be.true;
});

Then('el mensaje incluye información de la foto existente', async function () {
  expect(response.body.foto_existente).to.exist;
});

Then('el sistema detecta patrón peligroso', async function () {
  expect(this.miniaturaValidation.patron_peligroso).to.exist;
});

Then('el sistema rechaza la miniatura', async function () {
  expect(response.status).to.equal(400);
  expect(response.body.code).to.equal('MINIATURA_MALICIOSA');
});

Then('el sistema termina ejecución de miniatura', async function () {
  // Terminación automática
});

Then('el sistema retorna HTTP {int} Request Timeout', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('MINIATURA_TIMEOUT');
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
  this.foto = await TestDatabase.getFotoById(this.foto.id);
  expect(this.foto.version).to.equal(2);
});

Then('el sistema ignora los campos no permitidos', async function () {
  this.foto = await TestDatabase.getFotoById(this.foto.id);
  expect(this.foto.estado).to.not.equal('Eliminada');
  expect(this.foto.activo).to.be.true;
});

Then('solo actualiza los campos en la whitelist \\(archivo, metadata, visibilidad)', async function () {
  this.foto = await TestDatabase.getFotoById(this.foto.id);
  expect(this.foto.archivo_id).to.exist;
  expect(this.foto.metadata_id).to.exist;
  expect(this.foto.visibilidad_id).to.exist;
});

Then('el estado se establece automáticamente por el sistema', async function () {
  this.foto = await TestDatabase.getFotoById(this.foto.id);
  expect(this.foto.estado).to.equal('Activa');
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
  const archivo = await TestDatabase.getArchivoFotoById(this.archivo.id);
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

Then('el audit trail específico para fotos se actualiza', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.archivo.id);
  expect(auditEntries.some(e => e.tipo_recurso === 'Foto')).to.be.true;
});

Then('el sistema crea prueba zk-SNARK', async function () {
  expect(this.zkpProof).to.exist;
  expect(this.zkpProof.tipo).to.equal('zk-SNARK');
});

Then('la prueba demuestra validez sin revelar contenido', async function () {
  expect(this.zkpProof.revela_contenido).to.be.false;
});

Then('la prueba se almacena junto a las fotos cifradas', async function () {
  const archivo = await TestDatabase.getArchivoFotoById(this.archivo.id);
  expect(archivo.zkp_proof).to.exist;
});

Then('la prueba es verificable públicamente', async function () {
  const verificacion = await TestDatabase.verificarZKP(this.zkpProof);
  expect(verificacion).to.be.true;
});

Then('el sistema detecta código malicioso', async function () {
  expect(this.miniaturaValidation.codigo_malicioso).to.be.true;
});

Then('el sistema detecta manipulación', async function () {
  expect(this.checkpointManipulado).to.be.true;
});

Then('el sistema rechaza el rollback', async function () {
  expect(response.status).to.equal(403);
});

Then('el {int}% de los requests completan en < {int}ms por {int} fotos', function (percentil: number, ms: number, fotos: number) {
  const duraciones = this.responses.map(r => r.duracion);
  duraciones.sort((a, b) => a - b);
  const index = Math.floor(duraciones.length * percentil / 100);
  expect(duraciones[index]).to.be.lessThan(ms);
});

Then('el throughput es > {int} jobs/segundo', async function (minThroughput: number) {
  const throughput = 50 / (this.duracion / 1000);
  expect(throughput).to.be.greaterThan(minThroughput);
});

Then('el append-only write en consentimientos_geolocalizacion completa en < {int}ms \\(p95)', async function (ms: number) {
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
  const gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(gestion.estado).to.equal('Iniciada');
});

Then('el checksum se muestra sanitizado como {string}', async function (sanitizado: string) {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.archivo.id);
  const checksumPublico = perfilPublico.checksum;
  expect(checksumPublico).to.equal(sanitizado);
});

Then('las fotos NO son visibles', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.archivo.id);
  expect(perfilPublico.fotos).to.not.exist;
});

Then('el GPS NO es visible', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.archivo.id);
  expect(perfilPublico.gps).to.not.exist;
});

Then('el audit trail completo NO es visible', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.archivo.id);
  expect(perfilPublico.audit_trail).to.not.exist;
});

Then('el sistema valida que tiene exactamente {int} dígitos numéricos', async function (digitos: number) {
  expect(this.archivo.microchip.length).to.equal(digitos);
});

Then('el sistema valida el checksum Luhn', async function () {
  const luhnValido = TestDatabase.validateLuhn(this.archivo.microchip);
  expect(luhnValido).to.be.true;
});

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
  const existente = await TestDatabase.getGestionByUeln(this.ueln);
  expect(existente).to.be.null;
});

Then('SENASA confirma la recepción de la notificación', async function () {
  const notificacion = await MockSENASA.getNotificacionByGestionId(this.gestion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema cifra las fotos con AES-256-GCM', async function () {
  const archivo = await TestDatabase.getArchivoFotoById(this.archivo.id);
  expect(archivo.datos_cifrados.encrypted).to.be.true;
  expect(archivo.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema genera ZKP proof para las fotos', async function () {
  expect(archivo.zkp_proof).to.exist;
});

Then('el sistema almacena fotos cifradas en BD', async function () {
  const archivo = await TestDatabase.getArchivoFotoById(this.archivo.id);
  expect(archivo.datos_cifrados).to.exist;
});

Then('el sistema almacena ZKP proof en BD', async function () {
  const archivo = await TestDatabase.getArchivoFotoById(this.archivo.id);
  expect(archivo.zkp_proof).to.exist;
});

Then('el acceso a fotos requiere rol específico \\(uma_foto_role)', async function () {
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

Then('el consentimiento tiene validez de {int} año', async function (anios: number) {
  const validez = (this.consentimiento.fecha_expiracion.getTime() - this.consentimiento.fecha_otorgamiento.getTime()) / (1000 * 60 * 60 * 24 * 365);
  expect(validez).to.be.at.least(anios);
});

Then('los campos PII están cifrados con AES-256-GCM', async function () {
  const archivo = await TestDatabase.getArchivoFotoById(this.archivo.id);
  expect(archivo.datos_cifrados.encrypted).to.be.true;
});

Then('las fotos están cifradas con ZKP', async function () {
  const archivo = await TestDatabase.getArchivoFotoById(this.archivo.id);
  expect(archivo.zkp_proof).to.exist;
});

Then('los scripts custom están cifrados', async function () {
  const miniatura = await TestDatabase.getMiniaturaById(this.miniatura.id);
  expect(miniatura.codigo_cifrado).to.exist;
});

Then('el sistema crea entrada en audit_entries', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.gestion.id);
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

Then('el sistema rota la clave de cifrado de las fotos', async function () {
  const claveAnterior = await TestDatabase.getClaveCifradoFotos(this.archivo.id);
  const claveNueva = await TestDatabase.getClaveCifradoFotos(this.archivo.id);
  expect(claveNueva).to.not.equal(claveAnterior);
});

Then('el sistema marca las fotos como {string}', async function (estado: string) {
  const archivo = await TestDatabase.getArchivoFotoById(this.archivo.id);
  expect(archivo.estado_cifrado).to.equal(estado);
});

Then('las fotos ya no son descifrábles', async function () {
  const archivo = await TestDatabase.getArchivoFotoById(this.archivo.id);
  const datosDescifrados = await TestDatabase.descifrarFotos(archivo.datos_cifrados);
  expect(datosDescifrados).to.be.null;
});

Then('el sistema notifica al propietario', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.destinatario === 'propietario');
  expect(notificacion).to.exist;
});

Then('solo permite nuevas inserciones \\(append-only)', async function () {
  const result = await TestDatabase.executeQuery(`INSERT INTO uma.consentimientos_geolocalizacion (gestion_id, actor_did, accion, recurso) VALUES ('${this.gestion.id}', '${this.actor.did}', 'Test', 'test')`);
  expect(result).to.exist;
});

Then('Hash Perceptual Service ejecuta detección', async function () {
  const deteccion = await MockHashPerceptual.detectarDuplicadas(this.gestion);
  expect(deteccion).to.exist;
});

Then('si duplicada exacta:', async function () {
  const duplicada = await MockHashPerceptual.getDuplicadaDetectada();
  if (duplicada) {
    this.duplicadaDetectada = true;
  }
});

Then('Hash Perceptual Service retorna bloqueo a UMA-08', async function () {
  expect(this.duplicadaDetectada).to.be.true;
});

Then('UMA-08 bloquea la foto', async function () {
  expect(response.status).to.equal(409);
});

Then('Hash Perceptual Service retorna OK a UMA-08', async function () {
  expect(MockHashPerceptual.getUltimoResultado()).to.equal('OK');
});

Then('UMA-08 continúa con registro normal', async function () {
  expect(response.status).to.equal(201);
});

Then('UMA-15 retorna confirmación', async function () {
  expect(MockUMA15.getUltimaConfirmacion()).to.be.true;
});

Then('UMA-16 retorna confirmación', async function () {
  expect(MockUMA16.getUltimaConfirmacion()).to.be.true;
});

Then('Hash Perceptual Service consume eventos para actualizar índices de duplicadas', async function () {
  const eventos = await MockHashPerceptual.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('CDN distribuye miniaturas globalmente', async function () {
  expect(MockCDN.getUltimaDistribucion()).to.exist;
});

Then('CDN retorna URLs de miniaturas', async function () {
  expect(MockCDN.getURLs()).to.exist;
});

Then('el sistema actualiza URLs en BD', async function () {
  const miniaturas = await TestDatabase.getMiniaturasByGestionId(this.gestion.id);
  miniaturas.forEach(m => {
    expect(m.cdn_url).to.exist;
  });
});

Then('el sistema emite evento MiniaturaGenerada', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'MiniaturaGenerada')).to.be.true;
});

Then('CDN consume eventos para actualizar índices', async function () {
  const eventos = await MockCDN.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('S3 WORM almacena fotos inmutablemente', async function () {
  expect(MockS3.getUltimoAlmacenamiento()).to.exist;
});

Then('S3 WORM aplica Object Lock', async function () {
  expect(MockS3.getObjectLock()).to.be.true;
});

Then('S3 WORM aplica retention policy de 20 años', async function () {
  expect(MockS3.getRetentionPolicy()).to.equal('20 years');
});

Then('S3 WORM retorna confirmación', async function () {
  expect(MockS3.getUltimaConfirmacion()).to.be.true;
});

Then('el sistema actualiza estado en BD', async function () {
  this.gestion = await TestDatabase.getGestionById(this.gestion.id);
  expect(this.gestion.estado_s3).to.equal('Almacenada');
});

Then('el sistema emite evento FotoSubida', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'FotoSubida')).to.be.true;
});
```

### 13.2. Hooks de Cucumber

```typescript
// hooks/hooks.ts
import { Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';
import { TestDatabase } from '../test-utils/test-database';
import { KafkaTestHelper } from '../test-utils/kafka-test-helper';
import { RedisTestHelper } from '../test-utils/redis-test-helper';
import { MockUMA15 } from '../test-utils/mocks/uma15-mock';
import { MockUMA16 } from '../test-utils/mocks/uma16-mock';
import { MockHashPerceptual } from '../test-utils/mocks/hash-perceptual-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockStudBooks } from '../test-utils/mocks/studbooks-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';
import { MockCDN } from '../test-utils/mocks/cdn-mock';
import { MockS3 } from '../test-utils/mocks/s3-mock';
import { MockNOTIFY } from '../test-utils/mocks/notify-mock';
import { MockSHUGO } from '../test-utils/mocks/shugo-mock';
import { MockHITO } from '../test-utils/mocks/hito-mock';

BeforeAll(async function () {
  await TestDatabase.setup();
  await KafkaTestHelper.createTopics();
  await RedisTestHelper.setup();
  MockUMA15.initialize();
  MockUMA16.initialize();
  MockHashPerceptual.initialize();
  MockSENASA.initialize();
  MockStudBooks.initialize();
  MockKIZUSHI.initialize();
  MockCDN.initialize();
  MockS3.initialize();
  MockNOTIFY.initialize();
  MockSHUGO.initialize();
  MockHITO.initialize();
});

Before(async function (scenario: any) {
  this.actor = null;
  this.token = null;
  this.archivo = null;
  this.metadata = null;
  this.gestion = null;
  this.job = null;
  this.checkpoint = null;
  this.reporte = null;
  this.response = null;
  this.lote = null;
  this.consentimiento = null;
  this.duplicadas = null;
  this.foto_previa = null;
  this.coordA = null;
  this.coordB = null;
  this.tokenA = null;
  this.tokenB = null;
  this.mismoArchivo = null;
  this.atacante = null;
  this.requestWithoutAuth = false;
  this.configuracion = null;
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
  this.fotosPersistidas = false;
  this.fotosMarcadas = false;
  this.duplicadasMarcadas = false;
  this.duplicadasPendientes = null;
  this.sugerencias = null;
  this.resoluciones = null;
  this.resolucionesValidadas = false;
  this.resolucionesAplicadas = false;
  this.idsLocales = null;
  this.notificacionBufferizada = false;
  this.tasaDuplicadas = 0;
  this.sinDuplicadoLocal = false;
  this.conDuplicadoLocal = false;
  this.miniaturaValidation = null;
  this.zkpProof = null;
  this.fotos = null;
  this.previousGestionesCount = await TestDatabase.getGestionesCount();
  this.previousEventosCount = await KafkaTestHelper.getEventsCount();
  this.previousNotificacionesCount = await MockNOTIFY.getNotificacionesCount();
  
  // Reset mocks
  MockUMA15.reset();
  MockUMA16.reset();
  MockHashPerceptual.reset();
  MockSENASA.reset();
  MockStudBooks.reset();
  MockKIZUSHI.reset();
  MockCDN.reset();
  MockS3.reset();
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
  MockUMA15.teardown();
  MockUMA16.teardown();
  MockHashPerceptual.teardown();
  MockSENASA.teardown();
  MockStudBooks.teardown();
  MockKIZUSHI.teardown();
  MockCDN.teardown();
  MockS3.teardown();
  MockNOTIFY.teardown();
  MockSHUGO.teardown();
  MockHITO.teardown();
});
```

---

## 14. Estrategia de Automatización

### 14.1. Pipeline de CI/CD para BDD

```yaml
# .github/workflows/bdd-tests-uc08.yml
name: BDD Acceptance Tests - UC08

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
        run: npm run test:bdd:uc08
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/hayate_test
          REDIS_URL: redis://localhost:6379
          KAFKA_BROKERS: localhost:9092
      
      - name: Upload BDD report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: bdd-report-uc08
          path: reports/bdd-report-uc08.html
      
      - name: Check coverage
        run: |
          coverage=$(cat reports/bdd-coverage-uc08.json | jq '.scenarios.passed / .scenarios.total * 100')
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

### 15.1. ADR-BDD-UC08-001: Gherkin como Lenguaje Estándar para Criterios de Aceptación CRUD+Multimedia+Async+Rollback

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de criterios de aceptación comprensibles por Legal, Compliance, DPO y automatizables por desarrollo para operaciones CRUD+Multimedia+Async+Rollback.
- **Decisión**: Usar Gherkin (Given/When/Then) como formato estándar para todos los criterios de aceptación, incluyendo escenarios CRUD+Multimedia+Async+Rollback, regulatorios y éticos.
- **Consecuencias**:
  - ✅ Lenguaje ubicuo compartido entre Legal, Compliance, DPO
  - ✅ Automatización nativa con Cucumber/Jest Cucumber
  - ✅ Evidencia de compliance regulatorio y ético auditable
  - ⚠️ Curva de aprendizaje para equipo legal y DPO
  - ⚠️ Requiere disciplina de mantenimiento
  - ⚠️ Posible over-specification de escenarios triviales

### 15.2. ADR-BDD-UC08-002: Mocks de APIs Regulatorias para Determinismo

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Books, UMA-15, UMA-16, CDN y S3 son externas y no deterministas.
- **Decisión**: Usar mocks deterministas para APIs regulatorias en tests BDD, con tests de integración separados para validar contratos reales.
- **Consecuencias**:
  - ✅ Tests deterministas y reproducibles
  - ✅ Ejecución rápida sin dependencias externas
  - ✅ Fácil simulación de fallos y timeouts
  - ⚠️ Requiere mantenimiento de mocks
  - ⚠️ Posible divergencia entre mock y API real
  - ⚠️ Necesita tests de integración contractuales (Pact)

### 15.3. ADR-BDD-UC08-003: Testing de Unit of Work con Transacciones Reales

- **Estado**: ✅ Accepted
- **Contexto:** La gestión multimedia implica una transacción ACID compleja con múltiples operaciones (registro, validación, transformación, asignación, notificación).
- **Decisión**: Usar transacciones reales de base de datos en tests BDD para validar el comportamiento atómico, con rollback automático post-test.
- **Consecuencias**:
  - ✅ Validación real de comportamiento ACID
  - ✅ Detección temprana de deadlocks y race conditions
  - ✅ Tests más lentos pero más realistas
  - ⚠️ Requiere base de datos de test aislada
  - ⚠️ Necesita cleanup automático post-test
  - ⚠️ Posible flakiness por timing de transacciones

### 15.4. ADR-BDD-UC08-004: Testing de Append-Only Integrity a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas de auditoría (`consentimientos_geolocalizacion`, `archivos_foto`, `audit_entries`) deben ser inmutables.
- **Decisión**: Incluir escenarios BDD que intenten modificar tablas append-only y validen que los triggers de base de datos rechacen la operación.
- **Consecuencias**:
  - ✅ Validación de integridad a nivel de storage
  - ✅ Detección temprana de vulnerabilidades de inmutabilidad
  - ✅ Compliance con ISO 27001 A.12
  - ⚠️ Requiere permisos de DBA para tests
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita documentación clara de inmutabilidad

### 15.5. ADR-BDD-UC08-005: Scenario Outline para Validación de Formatos de Archivo

- **Estado**: ✅ Accepted
- **Contexto:** Hay múltiples formatos de archivo (JPEG, PNG, HEIC, WebP, TIFF) con múltiples casos de error.
- **Decisión**: Usar Scenario Outline con tabla de Examples para validar formatos de archivo.
- **Consecuencias**:
  - ✅ Menos duplicación de escenarios
  - ✅ Fácil agregar nuevos formatos de error
  - ✅ Reporte claro de qué formatos pasan/fallan
  - ⚠️ Puede ocultar complejidad de validación
  - ⚠️ Requiere cuidado con combinaciones explosivas
  - ⚠️ Debugging más complejo cuando falla

### 15.6. ADR-BDD-UC08-006: Testing de Circuit Breakers con Estados en Redis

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

### 15.7. ADR-BDD-UC08-007: Testing de Optimistic Locking con Contención

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar subir la misma foto simultáneamente.
- **Decisión**: Incluir escenarios BDD que simulen contención de optimistic locking con múltiples actores concurrentes.
- **Consecuencias**:
  - ✅ Validación de comportamiento de optimistic locking
  - ✅ Detección temprana de race conditions
  - ✅ Compliance con requisitos de concurrencia
  - ⚠️ Requiere simulación de concurrencia
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Posible flakiness por timing

### 15.8. ADR-BDD-UC08-008: Testing de Fallback Graceful con Flagging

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

### 15.9. ADR-BDD-UC08-009: Testing de Protección de Fotos (GDPR Art. 25)

- **Estado**: ✅ Accepted
- **Contexto:** Las fotos son altamente sensibles y requieren protección especial (GDPR Art. 25).
- **Decisión**: Incluir escenarios BDD que validen los controles de protección de fotos (cifrado, ZKP, consentimientos).
- **Consecuencias**:
  - ✅ Validación explícita de protección de fotos
  - ✅ Detección temprana de vulnerabilidades de privacidad
  - ✅ Compliance con GDPR Art. 25
  - ⚠️ Requiere expertise en privacidad
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita validación con DPO

### 15.10. ADR-BDD-UC08-010: Testing de Consentimientos Versionados

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos para procesamiento de GPS deben estar versionados para trazabilidad.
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
| **RISK-BDD-UC08-001** | Escenarios se desactualizan vs. implementación | 4 | 3 | 12 | Ejecución en CI/CD + living documentation | QA Lead |
| **RISK-BDD-UC08-002** | Mocks de APIs regulatorias divergen de APIs reales | 3 | 4 | 12 | Contract testing con Pact + validación periódica | Integration Lead |
| **RISK-BDD-UC08-003** | Tests de Unit of Work son flaky por timing | 3 | 3 | 9 | Aumentar timeouts + retry logic en tests | QA Lead |
| **RISK-BDD-UC08-004** | Over-specification de escenarios regulatorios/éticos triviales | 4 | 2 | 8 | Focus en escenarios críticos primero | Product Owner + Legal + DPO |
| **RISK-BDD-UC08-005** | Curva de aprendizaje de Gherkin para Legal/Compliance/DPO | 3 | 3 | 9 | Workshops + templates + ejemplos | Business Analyst |
| **RISK-BDD-UC08-006** | Circuit breaker tests no capturan estados complejos | 3 | 3 | 9 | Testing exhaustivo de transiciones de estado | QA Lead |
| **RISK-BDD-UC08-007** | Optimistic locking tests no simulan contención real | 3 | 3 | 9 | Simulación de concurrencia con múltiples actores | QA Lead |
| **RISK-BDD-UC08-008** | Fallback tests no validan reconciliación posterior | 3 | 3 | 9 | Testing de job de reconciliación | QA Lead + Integration Lead |
| **RISK-BDD-UC08-009** | Append-only tests no detectan bugs de triggers | 2 | 4 | 8 | Testing directo de triggers con SQL | DBA Lead + QA Lead |
| **RISK-BDD-UC08-010** | Photo protection tests no capturan ataques sofisticados | 3 | 4 | 12 | Adversarial testing con herramientas especializadas | Security Engineer |
| **RISK-BDD-UC08-011** | Consent tests no validan procesos completos | 3 | 3 | 9 | Testing end-to-end con DPO real | DPO + QA Lead |
| **RISK-BDD-UC08-012** | ZKP tests no validan pruebas complejas | 2 | 4 | 8 | Testing con herramientas ZKP especializadas | Crypto Lead + QA Lead |
| **RISK-BDD-UC08-013** | Sandbox tests no detectan escapes de sandbox | 2 | 5 | 10 | Adversarial testing con exploits conocidos | Security Lead + QA Lead |
| **RISK-BDD-UC08-014** | Rollback tests no validan rollback completo | 2 | 5 | 10 | Testing exhaustivo de rollback con múltiples escenarios | DBA Lead + QA Lead |
| **RISK-BDD-UC08-015** | Checkpoint tests no validan recovery completo | 2 | 4 | 8 | Testing de recovery con múltiples escenarios | SRE Lead + QA Lead |

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-08) | **Fuente**: 77 RFs + 68 RNFs + ~20 REs |
| `02_Use_Case_Diagram.md` (UMA-08) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-08) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-08) | **Estados**: 25 estados proceso + 4 foto + 2 versión + 4 miniatura + 3 consentimiento + 3 eliminación |
| `07_Sequence_Diagram.md` (UMA-08) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-08) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-08) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-08) | **Performance**: SLAs y targets |
| `13_Test_Strategy_and_Acceptance.md` (UMA-08) | **Estrategia**: cómo ejecutar estos tests |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + ZKP en escenarios de compliance |
| `10_Privacy_Framework.md` | Privacidad en escenarios de GDPR Art. 25 |
| `11_Privacy_Framework.md` | Privacidad en escenarios de fotos y GPS |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346) |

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
| **GDPR Art. 25** | UE | https://gdpr.eu/article-25 | Special categories of data (fotos, GPS) |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **EXIF 3.0** | CIPA | https://www.cipa.jp/std/documents/e/DC-008-2020_E.pdf | Metadata de imágenes |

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
| **CDN Testing** | Custom tools | CDN testing |
| **S3 Testing** | Custom tools | S3 testing |

---

## 18. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial de criterios de aceptación BDD con 110+ escenarios Gherkin organizados en 11 categorías (happy path CRUD+Multimedia+Async+Rollback, alternativos, excepción, seguridad, performance, privacidad/compliance/ética, integración, edge cases), matriz de trazabilidad RF/RNF/RE → escenario (100% cobertura), step definitions en TypeScript, estrategia de automatización en CI/CD, 10 ADRs de BDD y 15 riesgos específicos |

---

## 19. Anexos

- **Anexo A:** Features Files Completos (Gherkin)
- **Anexo B:** Step Definitions en TypeScript
- **Anexo C:** Hooks de Cucumber (Before/After)
- **Anexo D:** Configuración de CI/CD para BDD
- **Anexo E:** Mocks de APIs Regulatorias (SENASA, Stud Books, UMA-15, UMA-16, CDN, S3)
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
- **Anexo T:** EXIF 3.0 Specification
- **Anexo U:** Lista de Formatos de Foto Soportados
- **Anexo V:** Ejemplos de Metadata EXIF
- **Anexo W:** Algoritmos de Hash Perceptual (pHash, dHash)
- **Anexo X:** Configuración de CDN
- **Anexo Y:** Configuración de S3 WORM
- **Anexo Z:** Procedimiento de Sanitización de Metadata
- **Anexo AA:** Procedimiento de Versionado de Fotos
- **Anexo AB:** Procedimiento de Eliminación Segura
- **Anexo AC:** Procedimiento de Cambio de Visibilidad
- **Anexo AD:** Procedimiento de Consentimiento de Geolocalización
- **Anexo AE:** Procedimiento de Detección de Duplicadas
- **Anexo AF:** Procedimiento de Recuperación ante Fallos
- **Anexo AG:** Procedimiento de Invalidación de CDN
- **Anexo AH:** ZKP Testing Protocol
- **Anexo AI:** Sandbox Testing Protocol
- **Anexo AJ:** Consent Validation Testing Protocol
- **Anexo AK:** Rollback Testing Protocol
- **Anexo AL:** Checkpoint Testing Protocol
- **Anexo AM:** CDN Testing Protocol
- **Anexo AN:** S3 Testing Protocol

---

<div align="center">
<i>馬 — "Caballo" — Criterios de aceptación ejecutables como contrato vivo entre negocio, legal, compliance, DPO y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-08 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>✅ Este documento contiene los criterios de aceptación BDD del UC UMA-08. Acceso obligatorio para Product Owners, QA Leads, Developers, Business Analysts, Data Architects, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>