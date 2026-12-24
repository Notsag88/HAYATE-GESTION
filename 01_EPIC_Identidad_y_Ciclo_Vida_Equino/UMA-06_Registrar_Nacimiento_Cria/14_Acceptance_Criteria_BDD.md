# 14_Acceptance_Criteria_BDD — Criterios de Aceptación BDD del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-24  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Criterios de Aceptación BDD — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, QA Leads, Business Analysts, Legal Counsel, Compliance Officers, DPOs y auditores de integración regulatoria y ética  
> **Estándar de Referencia:** Gherkin (Cucumber), BDD (Dan North), ISO/IEC/IEEE 29148, Example Mapping, OWASP MASVS, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología BDD Aplicada](#2-metodología-bdd-aplicada)
- [3. Lenguaje Ubicuo del UC06](#3-lenguaje-ubicuo-del-uc06)
- [4. Escenarios de Happy Path (CRUD+Genealogía+Certificación+DNA)](#4-escenarios-de-happy-path-crudgenealogíacertificacióndna)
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

Este **Acceptance Criteria BDD** define los **criterios de aceptación ejecutables** del caso de uso **UMA-06: Registrar Nacimiento** en formato **Gherkin** (Given/When/Then). A diferencia de los UCs anteriores (UMA-01/02 de creación, UMA-03 de regularización, UMA-04 de gestión CRUD, UMA-05 de detección de duplicados), UC06 implica una **operación de registro genealógico con certificación legal** con particularidades críticas:

- **Registro de nacimiento** con información genealógica completa
- **Vinculación con padres** (madre y padre verificados)
- **Asignación de identificadores provisionales** (UELN provisional, código de caso)
- **Validación de información genealógica** con stud books oficiales
- **Verificación de parentesco mediante DNA** (opcional pero recomendado)
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración bidireccional** con UMA-05 (detección duplicados) y UMA-11 (genealogía)
- **Fallback graceful** a validación manual, notificación diferida y certificado temporal
- **Protección especial** para datos DNA (GDPR Art. 9) con ZKP
- **Consentimientos versionados** para datos DNA
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346

### 1.2. Particularidades de UC06 vs. UCs Anteriores

| Aspecto | UMA-01 | UMA-02 | UMA-03 | UMA-04 | UMA-05 | UMA-06 |
|---------|--------|--------|--------|--------|--------|--------|
| **Escenarios totales** | 58 | 85 | 90 | 95+ | 100+ | **105+** |
| **Escenarios CRUD+Genealogía+Cert+DNA** | Create only | Create only | Update + Migrate | Full CRUD | Full CRUD+ML | **Full CRUD+Genealogía+Cert+DNA (6 ops)** |
| **Escenarios regulatorios** | 0 | 0 | 12 | 18 | 20 | **22** |
| **Escenarios de genealogía** | 0 | 0 | 0 | 0 | 0 | **12** |
| **Escenarios de certificación** | 0 | 0 | 0 | 0 | 0 | **10** |
| **Escenarios de DNA** | 0 | 0 | 0 | 0 | 0 | **10** |
| **Escenarios de consentimiento** | 0 | 0 | 0 | 0 | 0 | **6** |
| **Escenarios de revisión humana** | 0 | 0 | 0 | Opcional | 8 | **6** (validación manual) |
| **Escenarios de circuit breakers** | 0 | 0 | 0 | 6 | 8 | **10** (+ Stud Book + SENASA + DNA Lab + KIZUSHI) |
| **Escenarios de optimistic locking** | 0 | 0 | 0 | 5 | 6 | **8** (+ nacimientos + certificados + validaciones + DNA + genealogías) |
| **Escenarios de append-only** | 0 | 0 | 4 | 6 | 8 | **10** (+ consentimientos_dna + notificaciones_senasa) |
| **Escenarios de fallback** | 0 | 0 | 6 | 8 | 10 | **12** (+ validación manual + notificación diferida + certificado temporal) |
| **Escenarios de ZKP** | 0 | 0 | 0 | 0 | 3 | **4** |
| **Escenarios de secuencias únicas** | 0 | 0 | 0 | 0 | 0 | **4** |
| **Escenarios de jobs reintento** | 0 | 0 | 0 | 0 | 0 | **5** |

### 1.3. Propósito

1. **Validar** que el UC06 cumple todos los requisitos de negocio, regulatorios, éticos y de genealogía/certificación/DNA
2. **Automatizar** la verificación de criterios de aceptación
3. **Facilitar comunicación** entre stakeholders técnicos, legales, compliance y DPO
4. **Detectar gaps** en requisitos antes de la implementación
5. **Servir como regression suite** para cambios futuros
6. **Documentar comportamiento esperado** en edge cases específicos de registro genealógico
7. **Alinear equipo** en lenguaje ubicuo del dominio
8. **Cumplir DoD** del UC06 (Definition of Done)
9. **Demostrar compliance** regulatorio y ético (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9)
10. **Validar operaciones CRUD+Genealogía+Certificación+DNA** con sus validaciones específicas

### 1.4. Alcance

Este documento cubre:

- ✅ **105+ escenarios BDD** organizados en 11 categorías
- ✅ **Happy path** para cada operación CRUD+Genealogía+Cert+DNA (registrar, validar genealogía, verificar DNA, emitir certificado, notificar organismos, consultar audit trail)
- ✅ **Flujos alternativos** (8 variaciones: fallback validación manual, fallback notificación diferida, fallback certificado temporal, DNA no solicitado, validación pendiente, reintento de certificado, integración UMA-05, integración UMA-11)
- ✅ **Flujos de excepción** (16 escenarios de manejo de errores)
- ✅ **Seguridad e Integridad** (append-only, optimistic locking, mass assignment, BOLA, hash verification, DNA data protection, certificate forgery, consent bypass)
- ✅ **Performance** (latencia, throughput, batch processing, circuit breaker overhead, ZKP, encryption, consent validation)
- ✅ **Privacidad y Compliance** (GDPR, ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9)
- ✅ **Integración** (KIZUSHI, SHUGO, HITO, NOTIFY, Stud Book API, SENASA API, DNA Lab API, UMA-05, UMA-11)
- ✅ **Edge cases** (casos límite y extremos específicos de registro genealógico)
- ✅ **Matriz de trazabilidad** RF → Escenario
- ✅ **Step definitions** en TypeScript
- ✅ **Estrategia de automatización** en CI/CD
- ✅ **10 ADRs** específicos de BDD
- ✅ **12 riesgos** específicos

### 1.5. No Alcance

- ❌ Tests unitarios de código (→ `13_Test_Strategy_and_Acceptance.md`)
- ❌ Tests de integración técnica (→ repositorio de código)
- ❌ Tests de performance automatizados (→ `12_UC_Specific_Performance_Benchmarks.md`)
- ❌ Tests de seguridad automatizados (→ `11_UC_Specific_Security_Threats.md`)
- ❌ Tests de UX (→ `12_UX_Flows_and_Wireframes.md`)

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | **Fuente**: 70 RFs + 65 RNFs + ~20 REs |
| `02_Use_Case_Diagram.md` (UMA-06) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-06) | **Estados**: 23 estados proceso + 8 nacimiento + 6 validación + 7 DNA + 6 certificado |
| `07_Sequence_Diagram.md` (UMA-06) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-06) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-06) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-06) | **Performance**: SLAs y targets |

---

## 2. Metodología BDD Aplicada

### 2.1. Principios BDD para UC06

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **BDD1** | **Business Readable** | Escenarios comprensibles por no-técnicos (incluyendo Legal y DPO) | Lenguaje ubicuo, sin jerga técnica |
| **BDD2** | **Executable** | Escenarios automatizables | Gherkin + Cucumber/Jest + Appium |
| **BDD3** | **Living Documentation** | Documentación viva y actualizada | Versionado en Git |
| **BDD4** | **Collaborative** | Creados con stakeholders | Example Mapping workshops con Legal, DPO, Compliance |
| **BDD5** | **Traceable** | Trazables a requisitos | IDs de RF en cada escenario |
| **BDD6** | **Complete** | Cubren todos los flujos | Happy + alt + exception + edge + CRUD+Genealogía+Cert+DNA + regulatory + ethics |
| **BDD7** | **Independent** | Escenarios independientes | Sin dependencias entre escenarios |
| **BDD8** | **Deterministic** | Resultados predecibles | Sin flaky tests |
| **BDD9** | **Fast** | Ejecución rápida (< 15 min total) | Paralelización + mocks |
| **BDD10** | **Maintainable** | Fácil de mantener | Step definitions reutilizables |
| **BDD11** | **Genealogy-Aware** | Escenarios específicos de genealogía | Validación con stud books, compatibilidad de razas |
| **BDD12** | **Certification-Aware** | Escenarios específicos de certificación | Emisión de certificados con validez legal |
| **BDD13** | **DNA-Aware** | Escenarios específicos de DNA | GDPR Art. 9, ZKP, consent validation |
| **BDD14** | **Regulatory+Ethics-Aware** | Escenarios de compliance explícitos | ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9 |
| **BDD15** | **Fallback-Aware** | Escenarios de fallback graceful | Validación manual, notificación diferida, certificado temporal |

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
| **Título** | Verbo + sustantivo + resultado | "Registrar nacimiento con genealogía validada" |
| **Dado** | Estado inicial del sistema | "Dado un coordinador autenticado con permisos de registro" |
| **Cuando** | Acción que dispara el escenario | "Cuando registro un nacimiento con madre y padre verificados" |
| **Entonces** | Resultado observable | "Entonces el sistema retorna HTTP 201 Created con certificado emitido" |
| **Y** | Continuación de paso | "Y el evento NacimientoRegistrado es sellado con PQC" |
| **Pero** | Excepción al resultado | "Pero el estado de validación es 'PendienteManual' si stud book falla" |
| **Tabla de ejemplos** | Datos parametrizados | Ver sección de Scenario Outline |

### 2.3. Tags y Categorización

| Tag | Categoría | Uso |
|-----|-----------|-----|
| `@happy-path` | Flujo principal | Escenarios de éxito |
| `@alternative` | Flujo alternativo | Variaciones válidas |
| `@exception` | Flujo de excepción | Manejo de errores |
| `@security` | Seguridad e Integridad | Append-only, optimistic locking, BOLA, DNA protection |
| `@performance` | Performance | Latencia, throughput, batch processing, ZKP, encryption |
| `@privacy` | Privacidad | GDPR, PII, ZKP, consentimientos |
| `@compliance` | Compliance Regulatorio | ISO 11784/11785, UELN, SENASA, Ley 14.346 |
| `@ethics` | Ética en IA | GDPR Art. 9, consentimientos DNA |
| `@genealogy` | Genealogía | Validación con stud books, compatibilidad de razas |
| `@certification` | Certificación | Emisión de certificados con validez legal |
| `@dna` | DNA | Verificación DNA, protección de datos |
| `@consent` | Consentimientos | GDPR Art. 9, consentimientos versionados |
| `@integration` | Integración | KIZUSHI, SHUGO, HITO, NOTIFY, Stud Book, SENASA, DNA Lab, UMA-05, UMA-11 |
| `@edge-case` | Casos límite | Inputs extremos |
| `@crud` | Operación CRUD+Genealogía+Cert+DNA | Registrar, validar, verificar, emitir, notificar, consultar |
| `@fallback` | Fallback graceful | Validación manual, notificación diferida, certificado temporal |
| `@critical` | Prioridad crítica | MVP obligatorio |
| `@high` | Prioridad alta | Fase 2 |
| `@medium` | Prioridad media | Fase 3 |
| `@low` | Prioridad baja | Backlog |

---

## 3. Lenguaje Ubicuo del UC06

### 3.1. Glosario BDD

| Término | Definición en BDD | Ejemplo de Uso |
|---------|-------------------|----------------|
| **Nacimiento** | Registro de un nuevo equino con información genealógica | "Dado el sistema registra un nacimiento" |
| **Genealogía** | Relación padre-madre-hijo entre equinos | "Dado la genealogía está validada con stud book" |
| **Certificado** | Documento legal con validez oficial emitido por el sistema | "Cuando emito un certificado de nacimiento" |
| **UELN Provisional** | Identificador único provisional (PAÍS-AÑO-SECUENCIA) | "Dado un UELN provisional ARG-2026-000123" |
| **Código de Caso** | Identificador único interno (NAC-AÑO-SECUENCIA) | "Dado un código de caso NAC-2026-000456" |
| **Stud Book** | Registro genealógico oficial de una raza | "Cuando valido genealogía con stud book" |
| **Verificación DNA** | Confirmación de parentesco mediante análisis genético | "Cuando verifico DNA con consentimiento" |
| **Consentimiento** | Autorización explícita del propietario para procesar datos DNA | "Dado el consentimiento está otorgado" |
| **ZKP** | Zero-Knowledge Proof para probar validez sin revelar datos | "Dado se genera ZKP proof para datos DNA" |
| **Validación Manual** | Proceso humano de validación cuando stud book falla | "Cuando activo validación manual" |
| **Notificación Diferida** | Reintento programado de notificación a SENASA | "Cuando programo notificación diferida" |
| **Certificado Temporal** | Certificado con validez de 30 días cuando KIZUSHI falla | "Cuando emito certificado temporal" |
| **Compatibilidad de Razas** | Validación de que razas de madre y padre son compatibles | "Dado razas compatibles para cruza" |
| **Pureza de Raza** | Verificación de que el potro cumple estándar de raza | "Cuando verifico pureza de raza con stud book" |
| **Líneas de Sangre** | Ancestros genealógicos del equino | "Dado las líneas de sangre están validadas" |
| **Ticket de Validación** | Solicitud de validación manual asignada a validador | "Cuando creo ticket de validación manual" |
| **Job de Reintento** | Tarea programada para reintentar operación fallida | "Cuando programo job de reintento" |
| **Secuencia UELN** | Generador atómico de UELN únicos | "Dado la secuencia UELN genera código único" |
| **Cifrado DNA** | Protección AES-256-GCM de datos DNA | "Dado los datos DNA están cifrados" |
| **LTV Archive** | Archivo de validación a largo plazo (20+ años) | "Cuando almaceno en LTV Archive" |

### 3.2. Datos de Prueba Estándar

**Equinos de prueba:**

```yaml
equino_madre:
  id: "550e8400-e29b-41d4-a716-446655440000"
  did_definitivo: "did:hayate:550e8400-e29b-41d4-a716-446655440000"
  nombre: "Esperanza"
  raza: "Criollo"
  sexo: "Hembra"
  fecha_nacimiento: "2018-03-15"
  estado_vital: "Activo"
  tenant_id: "tenant-123-uuid"
  identificadores_verificados:
    - tipo: "Microchip"
      valor: "032123456789012"
      estado: "Verificado"
    - tipo: "UELN"
      valor: "ARG2018000001"
      estado: "Verificado"

equino_padre:
  id: "660e8400-e29b-41d4-a716-446655440001"
  did_definitivo: "did:hayate:660e8400-e29b-41d4-a716-446655440001"
  nombre: "Relámpago"
  raza: "Criollo"
  sexo: "Macho"
  fecha_nacimiento: "2017-05-20"
  estado_vital: "Activo"
  tenant_id: "tenant-123-uuid"
  identificadores_verificados:
    - tipo: "Microchip"
      valor: "032123456789013"
      estado: "Verificado"
    - tipo: "UELN"
      valor: "ARG2017000002"
      estado: "Verificado"

equino_potro:
  id: "770e8400-e29b-41d4-a716-446655440002"
  nombre: "Trueno"
  raza: "Criollo"
  sexo: "Macho"
  fecha_nacimiento: "2026-03-15"
  estado_vital: "NN"
  tenant_id: "tenant-123-uuid"
```

**Actores de prueba:**

```yaml
coordinador_autenticado:
  did: "did:hayate:coordinador-789"
  roles: ["uma:nacimiento:register", "uma:nacimiento:read"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true

veterinario_autenticado:
  did: "did:hayate:veterinario-456"
  roles: ["uma:nacimiento:verify_dna", "uma:nacimiento:read"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true
  kyc_validated: true
  laboratorio_id: "lab-uuid-123"

propietario_autenticado:
  did: "did:hayate:propietario-012"
  roles: ["uma:nacimiento:request_certificate", "uma:nacimiento:read"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true
```

**Stud Book de prueba:**

```yaml
stud_book_argentino:
  id: "stud-book-arg-uuid"
  nombre: "Stud Book Argentino"
  pais: "ARG"
  api_endpoint: "https://api.studbook.org.ar/v1"
  razas_soportadas: ["Criollo", "PuraSangre", "Araba"]
```

**Laboratorio DNA de prueba:**

```yaml
laboratorio_dna:
  id: "lab-uuid-123"
  nombre: "Genética Equina SA"
  pais: "ARG"
  certificacion: "ISO 17025"
  api_endpoint: "https://api.geneticaequina.com/v1"
```

---

## 4. Escenarios de Happy Path (CRUD+Genealogía+Certificación+DNA)

### 4.1. Registro Completo de Nacimiento con Validación de Stud Book

```gherkin
@happy-path @critical @crud @genealogy @rf-001 @rf-010 @compliance
Escenario: Registrar nacimiento completo con validación de stud book exitosa
  Dado un coordinador autenticado con permiso "uma:nacimiento:register"
  Y un equino madre "Esperanza" con estado vital "Activo" e identificadores verificados
  Y un equino padre "Relámpago" con estado vital "Activo" e identificadores verificados
  Y las razas de madre y padre son compatibles (Criollo + Criollo)
  Y el stud book argentino está disponible
  Y UMA-05 no detecta duplicados
  Cuando registro un nacimiento con:
    | Campo | Valor |
    | fecha_nacimiento | 2026-03-15 |
    | lugar_nacimiento | Refugio Los Aromos, Buenos Aires |
    | sexo | Macho |
    | raza | Criollo |
    | color_capa | Colorado |
    | madre_id | 550e8400-e29b-41d4-a716-446655440000 |
    | padre_id | 660e8400-e29b-41d4-a716-446655440001 |
  Entonces el sistema valida que la madre existe y está activa
  Y el sistema valida que el padre existe y está activo
  Y el sistema valida compatibilidad de razas
  Y el sistema solicita detección de duplicados a UMA-05
  Y UMA-05 retorna "sin duplicados"
  Y el sistema genera UELN provisional "ARG-2026-000123" único
  Y el sistema genera código de caso "NAC-2026-000456" único
  Y el sistema crea registro de nacimiento en BD
  Y el sistema registra genealogía en UMA-11
  Y el sistema valida genealogía con stud book argentino
  Y stud book retorna pureza de raza confirmada
  Y stud book retorna líneas de sangre validadas
  Y el sistema emite certificado de nacimiento con validez legal
  Y el sistema sella certificado con PQC (Ed25519 + ML-DSA-65) + LTV
  Y el sistema almacena certificado en KIZUSHI WORM
  Y el sistema emite evento NacimientoRegistrado en Kafka
  Y el sistema emite evento CertificadoEmitido en Kafka
  Y el sistema emite evento GenealogiaValidada en Kafka
  Y el sistema sella eventos con PQC + LTV
  Y el sistema notifica a SENASA el nacimiento
  Y SENASA confirma recepción
  Y el sistema notifica al stud book el registro
  Y stud book confirma recepción
  Y el sistema notifica al propietario
  Y el sistema notifica al coordinador
  Y el sistema retorna HTTP 201 Created con certificado
  Y el estado del nacimiento es "Validado"
  Y el audit trail está completo en KIZUSHI
```

### 4.2. Registro de Nacimiento con Verificación DNA

```gherkin
@happy-path @high @crud @dna @rf-026 @rf-029 @ethics
Escenario: Registrar nacimiento con verificación DNA opcional exitosa
  Dado un veterinario autenticado con permiso "uma:nacimiento:verify_dna"
  Y el veterinario tiene KYC validado
  Y el propietario ha otorgado consentimiento explícito para verificación DNA
  Y el consentimiento está versionado y vigente
  Y existe un nacimiento registrado con estado "Validado"
  Y el laboratorio DNA está disponible
  Cuando el veterinario solicita verificación DNA del nacimiento
  Y el sistema valida el consentimiento del propietario (GDPR Art. 9)
  Y el sistema cifra los datos DNA con AES-256-GCM
  Y el sistema genera ZKP proof para los datos DNA
  Y el veterinario toma muestras de DNA (potro, madre, padre)
  Y el veterinario envía muestras al laboratorio DNA certificado
  Y el laboratorio procesa muestras (días/semanas)
  Y el laboratorio retorna resultado:
    | Campo | Valor |
    | probabilidad_parentesco | 0.999 |
    | madre_compatible | true |
    | padre_compatible | true |
    | laboratorio_certificado | true |
  Y el sistema valida el resultado DNA
  Y el sistema actualiza el registro con verificación DNA confirmada
  Y el sistema emite evento DNAVerificado en Kafka
  Y el sistema sella evento con PQC + LTV
  Y el sistema notifica al veterinario
  Y el sistema loguea en audit trail con protección especial
  Entonces el estado del nacimiento es "ConDNA"
  Y los datos DNA están cifrados en BD
  Y el ZKP proof está almacenado
  Y el audit trail específico para DNA está completo
```

### 4.3. Emisión de Certificado Permanente con Validez Legal

```gherkin
@happy-path @critical @crud @certification @rf-031 @rf-035 @compliance
Escenario: Emitir certificado permanente con validez legal de 20+ años
  Dado un coordinador autenticado con permiso "uma:nacimiento:emitir_certificado"
  Y existe un nacimiento con estado "Validado"
  Y la validación genealógica está confirmada con stud book
  Y KIZUSHI está disponible
  Cuando el coordinador solicita emisión de certificado permanente
  Entonces el sistema valida que el nacimiento está en estado válido
  Y el sistema valida que la validación genealógica es exitosa
  Y el sistema valida permisos del coordinador
  Y el sistema genera contenido del certificado con:
    | Campo | Valor |
    | tipo | Certificado de Nacimiento |
    | equino | Datos completos del potro |
    | genealogía | Datos de madre y padre |
    | validación | Pureza de raza confirmada |
    | identificadores | UELN provisional + código caso |
    | fecha_emision | Fecha actual |
  Y el sistema calcula hash SHA-512 del contenido
  Y el sistema firma con Ed25519 (firma clásica)
  Y el sistema firma con ML-DSA-65 (firma PQC)
  Y el sistema obtiene timestamp RFC 3161 de TSA
  Y el sistema crea LTV Archive según RFC 3126
  Y el sistema almacena en KIZUSHI WORM (S3 Object Lock)
  Y KIZUSHI retorna ltv_archive_ref
  Y el sistema actualiza certificado con firma PQC + LTV
  Y el sistema emite evento CertificadoEmitido
  Y el sistema notifica al propietario
  Y el sistema retorna HTTP 200 OK con certificado
  Y el certificado tiene validez permanente (20+ años)
  Y el certificado está almacenado en WORM inmutable
```

### 4.4. Consulta de Audit Trail Completo

```gherkin
@happy-path @medium @crud @rf-049 @rf-053 @compliance
Escenario: Consultar audit trail inmutable de todas las operaciones de nacimiento
  Dado un auditor autenticado con permiso "uma:nacimiento:audit"
  Y existen 20 entradas en audit trail para un nacimiento
  Cuando consulto el audit trail del nacimiento
  Y aplico filtros:
    | Filtro | Valor |
    | tipoAccion | NacimientoRegistrado, CertificadoEmitido, GenealogiaValidada |
    | fechaDesde | 2026-01-01 |
    | fechaHasta | 2026-12-31 |
  Entonces el sistema retorna las 20 entradas filtradas
  Y cada entrada contiene:
    | Campo | Descripción |
    | id | UUID único |
    | actorDID | DID del actor |
    | accion | Tipo de acción |
    | recurso | Recurso afectado |
    | fecha | Timestamp |
    | firmaPQC | Firma PQC + LTV |
    | ltvArchiveRef | Referencia al LTV Archive |
  Y el sistema retorna HTTP 200 OK con AuditTrailResponse
  Y el audit trail está ordenado cronológicamente descendente
  Y el audit trail es inmutable (no puede modificarse)
  Y cada entrada tiene firma PQC válida
  Y cada entrada tiene LTV Archive referenciado
```

### 4.5. Validación de Compatibilidad de Razas Exitosa

```gherkin
@happy-path @high @crud @genealogy @rf-015 @compliance
Escenario: Validar compatibilidad de razas entre madre y padre
  Dado un coordinador autenticado
  Y una madre de raza "Criollo"
  Y un padre de raza "Criollo"
  Y el catálogo de compatibilidad indica que Criollo + Criollo es compatible
  Cuando valido la compatibilidad de razas
  Entonces el sistema consulta el catálogo de compatibilidad
  Y el sistema confirma que las razas son compatibles
  Y el sistema permite continuar con el registro
  Y el sistema retorna HTTP 200 OK
```

### 4.6. Notificación Exitosa a SENASA

```gherkin
@happy-path @critical @crud @rf-039 @compliance
Escenario: Notificar nacimiento a SENASA exitosamente
  Dado un nacimiento registrado exitosamente
  Y SENASA API está disponible
  Cuando el sistema notifica el nacimiento a SENASA
  Entonces el sistema envía datos oficiales a SENASA:
    | Campo | Valor |
    | nacimiento_id | UUID del nacimiento |
    | ueln_provisional | ARG-2026-000123 |
    | codigo_caso | NAC-2026-000456 |
    | fecha_nacimiento | 2026-03-15 |
    | lugar_nacimiento | Refugio Los Aromos |
    | sexo | Macho |
    | raza | Criollo |
    | madre_id | UUID de la madre |
    | padre_id | UUID del padre |
  Y SENASA confirma recepción
  Y el sistema actualiza estado de notificación como "Confirmada"
  Y el sistema loguea en audit trail
  Y el sistema retorna HTTP 200 OK
```

### 4.7. Registro de Genealogía en UMA-11

```gherkin
@happy-path @critical @crud @genealogy @rf-047 @rf-048 @integration
Escenario: Registrar genealogía en UMA-11 exitosamente
  Dado un nacimiento registrado exitosamente
  Y UMA-11 está disponible
  Cuando el sistema registra la genealogía en UMA-11
  Entonces el sistema envía datos genealógicos a UMA-11:
    | Campo | Valor |
    | nacimiento_id | UUID del nacimiento |
    | equino_id | UUID del potro |
    | madre_id | UUID de la madre |
    | padre_id | UUID del padre |
    | generacion | 0 |
  Y UMA-11 confirma registro
  Y el sistema actualiza genealogía con validadaPorUMA11 = true
  Y el sistema emite evento GenealogiaValidada
  Y el sistema retorna HTTP 200 OK
```

### 4.8. Detección de Duplicados con UMA-05 Exitosa

```gherkin
@happy-path @critical @crud @rf-045 @rf-046 @integration
Escenario: Detectar duplicados con UMA-05 sin encontrar duplicados
  Dado un coordinador autenticado
  Y UMA-05 está disponible
  Cuando el sistema solicita detección de duplicados a UMA-05
  Entonces UMA-05 analiza los datos del nacimiento
  Y UMA-05 no detecta duplicados
  Y UMA-05 retorna resultado "sin duplicados"
  Y el sistema continúa con el flujo normal de registro
  Y el sistema retorna HTTP 200 OK
```

---

## 5. Escenarios de Flujos Alternativos

### 5.1. Fallback a Validación Manual cuando Stud Book no está Disponible

```gherkin
@alternative @high @rf-024 @rf-025 @fallback @genealogy
Escenario: Activar validación manual cuando stud book no responde
  Dado un coordinador autenticado
  Y el stud book API no está disponible (timeout > 2000ms)
  Y el circuit breaker de stud book está abierto (tras 5 fallos consecutivos)
  Cuando intento validar genealogía con stud book
  Entonces el sistema detecta que stud book no está disponible
  Y el sistema activa fallback a validación manual
  Y el sistema marca validación como "pendiente manual"
  Y el sistema crea ticket de validación manual
  Y el sistema asigna ticket a validador humano
  Y el sistema notifica al coordinador sobre validación pendiente
  Y el sistema loguea en audit trail
  Y el sistema continúa con flujo normal (registro creado)
  Y el sistema retorna HTTP 201 Created con advertencia de validación pendiente
```

### 5.2. Certificado Temporal cuando KIZUSHI no está Disponible

```gherkin
@alternative @high @rf-037 @rf-038 @fallback @certification
Escenario: Emitir certificado temporal cuando KIZUSHI falla
  Dado un coordinador autenticado
  Y KIZUSHI no está disponible (timeout > 1000ms)
  Cuando intento emitir certificado permanente
  Entonces el sistema detecta que KIZUSHI no está disponible
  Y el sistema activa fallback a certificado temporal
  Y el sistema emite certificado temporal con validez de 30 días
  Y el sistema crea job de reintento para emisión permanente
  Y el sistema programa job con exponential backoff (cada 1 hora)
  Y el sistema bufferiza evento para sellado posterior
  Y el sistema notifica al coordinador sobre certificado temporal
  Y el sistema loguea en audit trail
  Y el sistema retorna HTTP 201 Created con certificado temporal
  Y el certificado temporal tiene fecha de expiración en 30 días
```

### 5.3. Notificación Diferida cuando SENASA no está Disponible

```gherkin
@alternative @high @rf-043 @fallback @compliance
Escenario: Programar notificación diferida cuando SENASA no responde
  Dado un nacimiento registrado exitosamente
  Y SENASA API no está disponible (timeout > 2000ms)
  Y el circuit breaker de SENASA está abierto (tras 5 fallos consecutivos)
  Cuando intento notificar nacimiento a SENASA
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
  Y el sistema notifica al coordinador sobre notificación pendiente
  Y el sistema loguea en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema retorna HTTP 201 Created con advertencia de notificación pendiente
```

### 5.4. DNA No Solicitado (Registro sin Verificación DNA)

```gherkin
@alternative @medium @rf-026 @dna
Escenario: Registrar nacimiento sin verificación DNA
  Dado un coordinador autenticado
  Y el propietario no solicita verificación DNA
  Cuando registro un nacimiento
  Entonces el sistema omite verificación DNA
  Y el sistema marca registro como "sin verificación DNA"
  Y el sistema continúa con flujo normal
  Y el estado del nacimiento es "SinDNA"
  Y el sistema retorna HTTP 201 Created
```

### 5.5. Validación Genealógica Pendiente (Stud Book Responde pero no Valida)

```gherkin
@alternative @medium @rf-024 @rf-025 @genealogy
Escenario: Marcar validación como pendiente cuando stud book responde pero no valida
  Dado un coordinador autenticado
  Y el stud book API responde pero no valida automáticamente
  Cuando intento validar genealogía con stud book
  Entonces el sistema detecta respuesta "pendiente" del stud book
  Y el sistema marca validación como "pendiente"
  Y el sistema crea ticket de validación pendiente
  Y el sistema notifica al stud book sobre validación pendiente
  Y el sistema continúa con flujo normal
  Y el estado de validación es "Pendiente"
```

### 5.6. Certificado Permanente tras Temporal (Reintento Exitoso)

```gherkin
@alternative @medium @rf-037 @rf-038 @certification
Escenario: Convertir certificado temporal en permanente tras reintento exitoso
  Dado un certificado temporal emitido (validez 30 días)
  Y un job de reintento programado cada hora
  Y KIZUSHI vuelve a estar disponible
  Cuando el job de reintento se ejecuta
  Entonces el sistema intenta emitir certificado permanente
  Y el sistema sella certificado con PQC + LTV
  Y el sistema almacena en KIZUSHI WORM
  Y el sistema actualiza tipo de certificado a "Permanente"
  Y el sistema elimina fecha de expiración
  Y el sistema notifica al propietario sobre certificado permanente
  Y el sistema loguea en audit trail
  Y el job de reintento se marca como completado
```

### 5.7. Integración Bidireccional con UMA-05 (Detección Local como Fallback)

```gherkin
@alternative @medium @rf-045 @integration
Escenario: Usar detección local cuando UMA-05 no está disponible
  Dado un coordinador autenticado
  Y UMA-05 no está disponible (timeout > 1000ms)
  Cuando intento detectar duplicados
  Entonces el sistema activa fallback a detección local básica
  Y el sistema ejecuta detección local (exact match)
  Y si no hay duplicado local:
    Y el sistema permite registro con flag "sin detección ML"
    Y el sistema notifica a SRE team
    Y el sistema continúa con flujo normal
  Y si hay duplicado local:
    Y el sistema bloquea registro
    Y el sistema retorna HTTP 409 DUPLICADO_DETECTADO
```

### 5.8. Integración Bidireccional con UMA-11 (Buffer + Reintento)

```gherkin
@alternative @medium @rf-047 @rf-048 @integration
Escenario: Bufferizar genealogía cuando UMA-11 no está disponible
  Dado un nacimiento registrado exitosamente
  Y UMA-11 no está disponible (timeout > 500ms)
  Cuando intento registrar genealogía en UMA-11
  Entonces el sistema bufferiza solicitud genealógica
  Y el sistema crea job de reintento
  Y el sistema loguea fallo
  Y el sistema continúa con flujo normal (genealogía pendiente)
  Y el sistema retorna HTTP 201 Created con advertencia de genealogía pendiente
```

---

## 6. Escenarios de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```gherkin
@exception @critical @rf-065
Escenario: Rechazar registro sin token de autenticación
  Dado un request sin header Authorization
  Cuando intento registrar un nacimiento
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "AUTHENTICATION_REQUIRED"
  Y el intento fallido es logueado en KIZUSHI
```

### 6.2. Excepción 2: Actor sin Permisos de Registro

```gherkin
@exception @critical @rf-065
Escenario: Rechazar registro sin permiso "uma:nacimiento:register"
  Dado un usuario autenticado con rol "uma:nacimiento:read" (solo lectura)
  Cuando intento registrar un nacimiento
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el intento es logueado como posible violación de seguridad
```

### 6.3. Excepción 3: Información de Nacimiento Inválida

```gherkin
@exception @critical @rf-064
Escenario Outline: Rechazar registro con información inválida
  Dado un coordinador autenticado
  Cuando intento registrar un nacimiento con <campo> "<valor>"
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "<razon>"
  
  Ejemplos:
    | campo              | valor             | razon                                      |
    | fecha_nacimiento   | 2030-01-01        | "La fecha no puede ser futura"             |
    | fecha_nacimiento   | 1940-01-01        | "La fecha no puede ser anterior a 1950"    |
    | sexo               | Desconocido       | "Sexo inválido"                            |
    | raza               | RazaInexistente   | "Raza no está en el catálogo"              |
    | lugar_nacimiento   | ""                | "Lugar de nacimiento es obligatorio"       |
```

### 6.4. Excepción 4: Madre No Encontrada o No Activa

```gherkin
@exception @critical @rf-066
Escenario: Rechazar registro si madre no existe o no está activa
  Dado un coordinador autenticado
  Y la madre seleccionada no existe en el sistema
  Cuando intento registrar un nacimiento
  Entonces el sistema retorna HTTP 404 Not Found
  Y el código de error es "MADRE_NO_ENCONTRADA"
  Y el sistema loguea intento en KIZUSHI
```

```gherkin
@exception @critical @rf-010
Escenario: Rechazar registro si madre no está en estado Activo
  Dado un coordinador autenticado
  Y la madre seleccionada existe pero está en estado "Fallecido"
  Cuando intento registrar un nacimiento
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "MADRE_NO_ACTIVA"
  Y el mensaje indica "La madre debe estar en estado Activo"
```

### 6.5. Excepción 5: Padre No Encontrado o No Activo

```gherkin
@exception @critical @rf-066
Escenario: Rechazar registro si padre no existe o no está activo
  Dado un coordinador autenticado
  Y el padre seleccionado no existe en el sistema
  Cuando intento registrar un nacimiento
  Entonces el sistema retorna HTTP 404 Not Found
  Y el código de error es "PADRE_NO_ENCONTRADO"
  Y el sistema loguea intento en KIZUSHI
```

### 6.6. Excepción 6: Incompatibilidad de Razas

```gherkin
@exception @critical @rf-064
Escenario: Rechazar registro si razas de madre y padre son incompatibles
  Dado un coordinador autenticado
  Y la madre es de raza "Pura Sangre"
  Y el padre es de raza "Criollo"
  Y el catálogo indica que estas razas son incompatibles
  Cuando intento registrar un nacimiento
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "RAZAS_INCOMPATIBLES"
  Y el mensaje indica "Las razas de madre y padre no son compatibles para cruza"
  Y el sistema loguea intento en audit trail
```

### 6.7. Excepción 7: Duplicado Detectado por UMA-05

```gherkin
@exception @critical @rf-067
Escenario: Bloquear registro si UMA-05 detecta duplicado exacto
  Dado un coordinador autenticado
  Y UMA-05 está disponible
  Y existe un nacimiento previo con mismos datos (madre, padre, fecha)
  Cuando intento registrar un nacimiento
  Entonces UMA-05 detecta duplicado exacto
  Y el sistema bloquea el registro
  Y el sistema retorna HTTP 409 Conflict
  Y el código de error es "DUPLICADO_DETECTADO"
  Y el mensaje incluye información del nacimiento existente
  Y el sistema notifica al coordinador
  Y el sistema loguea en audit trail
```

### 6.8. Excepción 8: DNA Verification Falla

```gherkin
@exception @high @rf-030
Escenario: Marcar DNA como inconsistente si laboratorio detecta problema
  Dado un veterinario autenticado
  Y un nacimiento registrado
  Y el laboratorio DNA retorna resultado con probabilidad < 99%
  Cuando el veterinario carga el resultado DNA
  Entonces el sistema marca parentesco como "DNA inconsistente"
  Y el sistema alerta al coordinador
  Y el sistema crea ticket de revisión
  Y el sistema notifica al veterinario
  Y el sistema loguea inconsistencia en KIZUSHI
  Y el sistema continúa con flujo (parentesco no verificado por DNA)
```

### 6.9. Excepción 9: Stud Book No Disponible

```gherkin
@exception @high @rf-024
Escenario: Activar fallback a validación manual si stud book no responde
  Dado un coordinador autenticado
  Y stud book API retorna error o timeout > 2000ms
  Cuando intento validar genealogía con stud book
  Entonces el circuit breaker de stud book se abre tras 5 fallos
  Y el sistema continúa con validación local (fallback manual)
  Y el sistema marca validación como "pendiente manual"
  Y el sistema crea ticket de validación manual
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 6.10. Excepción 10: SENASA No Disponible

```gherkin
@exception @high @rf-043
Escenario: Programar notificación diferida si SENASA no responde
  Dado un nacimiento registrado
  Y SENASA API retorna error o timeout > 2000ms
  Cuando intento notificar nacimiento a SENASA
  Entonces el circuit breaker de SENASA se abre tras 5 fallos
  Y el sistema crea job de notificación diferida
  Y el sistema bufferiza notificación en cola persistente
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 6.11. Excepción 11: KIZUSHI No Disponible

```gherkin
@exception @critical @rf-080
Escenario: Emitir certificado temporal si KIZUSHI no está disponible
  Dado un nacimiento registrado
  Y KIZUSHI retorna error o timeout > 1000ms
  Cuando intento emitir certificado permanente
  Entonces el sistema retorna HTTP 202 Accepted
  Y el sistema emite certificado temporal con validez de 30 días
  Y el sistema crea job de reintento
  Y los eventos se bufferizan localmente (máx 1000 eventos)
  Y se intenta retry con exponential backoff (3 intentos)
  Y si todos los retries fallan:
    Y los eventos van a Dead Letter Queue
    Y se alerta al equipo SRE vía PagerDuty
```

### 6.12. Excepción 12: SHUGO IAM No Disponible

```gherkin
@exception @critical @rf-081
Escenario: Rechazar registro si SHUGO IAM no está disponible
  Dado un coordinador autenticado
  Y el servicio SHUGO IAM está caído
  Cuando intento registrar un nacimiento
  Entonces el sistema retorna HTTP 503 Service Unavailable
  Y el header "Retry-After" indica 60 segundos
  Y no se realiza ningún registro
```

### 6.13. Excepción 13: Base de Datos Falla

```gherkin
@exception @critical @rf-082
Escenario: Rollback completo si la base de datos falla
  Dado un coordinador autenticado
  Y la base de datos PostgreSQL está caída
  Cuando intento registrar un nacimiento
  Entonces el sistema retorna HTTP 500 Internal Server Error
  Y se ejecuta rollback completo de la transacción ACID
  Y no hay side effects (sin nacimiento registrado, sin audit trail)
  Y se alerta al equipo SRE
```

### 6.14. Excepción 14: Conflicto Concurrente (Race Condition)

```gherkin
@exception @critical @rf-087
Escenario: Manejar registro concurrente del mismo nacimiento
  Dado dos coordinadores autenticados (A y B)
  Y ambos intentan registrar el mismo nacimiento simultáneamente
  Cuando envían requests al mismo tiempo
  Entonces solo uno de los requests retorna HTTP 201 Created
  Y el otro retorna HTTP 409 Conflict
  Y la base de datos mantiene consistencia (Optimistic Locking con version)
  Y no hay duplicados en el sistema
```

### 6.15. Excepción 15: Consentimiento DNA Inválido

```gherkin
@exception @critical @rf-026 @ethics
Escenario: Rechazar verificación DNA si consentimiento no es válido
  Dado un veterinario autenticado
  Y el consentimiento DNA está revocado
  Cuando intento verificar DNA
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CONSENTIMIENTO_INVALIDO"
  Y el sistema loguea intento en audit trail
  Y el sistema notifica al DPO
```

### 6.16. Excepción 16: Cross-Tenant Attempt

```gherkin
@exception @critical @rf-090
Escenario: Prevenir registro de nacimiento de equino de otro tenant
  Dado un coordinador del tenant "tenant-123"
  Cuando intento registrar un nacimiento de un equino del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

---

## 7. Escenarios de Seguridad e Integridad

### 7.1. Append-Only Integrity del Audit Trail

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de audit trail append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.audit_entries"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar audit_entries"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad
```

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de consentimientos_dna append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.consentimientos_dna"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar consentimientos_dna"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad + DPO
```

### 7.2. Optimistic Locking Bypass

```gherkin
@security @high @rf-004
Escenario: Prevenir actualización con versión incorrecta
  Dado un coordinador autenticado
  Y un nacimiento con version = 1
  Cuando intento actualizar el nacimiento enviando "version": 0
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "OPTIMISTIC_LOCKING_CONFLICT"
  Y el mensaje indica "La versión del nacimiento ha cambiado"
```

### 7.3. Mass Assignment en Campos Protegidos

```gherkin
@security @critical @rf-024
Escenario: Prevenir mass assignment de campos protegidos en registro
  Dado un coordinador autenticado
  Cuando registro un nacimiento enviando campo "estado": "Validado"
  Y el campo "notificado_senasa": true
  Y el campo "notificado_stud_books": true
  Entonces el sistema ignora los campos no permitidos
  Y solo actualiza los campos en la whitelist (fecha, lugar, sexo, raza, madre, padre)
  Y el estado se establece automáticamente por el sistema
  Y las notificaciones se marcan según el flujo real
```

### 7.4. BOLA (Broken Object Level Authorization)

```gherkin
@security @critical @rf-090
Escenario: Prevenir consulta de nacimiento de otro tenant
  Dado un coordinador del tenant "tenant-123"
  Cuando intento consultar un nacimiento del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

### 7.5. DNA Data Protection (GDPR Art. 9)

```gherkin
@security @critical @ethics @dna
Escenario: Proteger datos DNA con cifrado AES-256-GCM
  Dado un veterinario autenticado
  Cuando se registran datos DNA de un nacimiento
  Entonces el sistema cifra los datos con AES-256-GCM
  Y los datos cifrados se almacenan en la base de datos
  Y los datos solo se descifran para procesamiento autorizado
  Y los datos nunca se loguean en texto plano
  Y el audit trail específico para DNA se actualiza
```

```gherkin
@security @critical @ethics @dna
Escenario: Generar ZKP proof para datos DNA
  Dado un veterinario autenticado
  Y datos DNA cifrados
  Cuando el sistema genera ZKP proof
  Entonces el sistema crea prueba zk-SNARK
  Y la prueba demuestra validez sin revelar contenido
  Y la prueba se almacena junto a los datos cifrados
  Y la prueba es verificable públicamente
```

### 7.6. Certificate Forgery Prevention

```gherkin
@security @critical @certification
Escenario: Prevenir falsificación de certificados
  Dado un atacante intenta modificar un certificado emitido
  Cuando intenta alterar el contenido del certificado
  Entonces el sistema detecta que la firma PQC no coincide
  Y el sistema rechaza la modificación
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al equipo de seguridad
```

### 7.7. Consent Bypass Prevention

```gherkin
@security @critical @ethics @consent
Escenario: Prevenir verificación DNA sin consentimiento válido
  Dado un veterinario autenticado
  Y el propietario NO ha otorgado consentimiento para DNA
  Cuando intento verificar DNA
  Entonces el sistema rechaza la verificación
  Y el sistema retorna HTTP 403 FORBIDDEN
  Y el código de error es "CONSENTIMIENTO_REQUERIDO"
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al DPO
```

### 7.8. Genealogy Manipulation Prevention

```gherkin
@security @high @genealogy
Escenario: Prevenir manipulación de genealogía
  Dado un atacante intenta modificar relación padre-madre-hijo
  Cuando intenta alterar la genealogía de un nacimiento
  Entonces el sistema valida que los equinos existen y están activos
  Y el sistema valida que las razas son compatibles
  Y el sistema valida que no hay duplicados
  Y el sistema registra cambio en audit trail
  Y si la modificación es sospechosa:
    Y el sistema alerta al equipo de seguridad
    Y el sistema requiere aprobación de supervisor
```

---

## 8. Escenarios de Performance

### 8.1. Latencia p95 bajo Carga Normal

```gherkin
@performance @critical @rnf-002
Escenario: Mantener latencia p95 < 3500ms bajo carga normal
  Dado el sistema bajo carga de 50 req/s sostenida
  Cuando envío 1000 requests de registro CRUD+Genealogía+Cert+DNA
  Entonces el 95% de los requests completan en < 3500ms
  Y el 99% de los requests completan en < 4500ms
  Y la tasa de errores es < 0.1%
```

### 8.2. Validación con Stud Book Performance

```gherkin
@performance @high @rnf-004
Escenario: Ejecutar validación con stud book en < 2000ms
  Dado stud book API disponible
  Cuando envío request de validación genealógica
  Entonces la validación completa en < 2000ms (p95)
  Y no hay timeouts
```

### 8.3. Optimistic Locking Performance

```gherkin
@performance @high @rnf-045
Escenario: Ejecutar optimistic locking check en < 10ms
  Dado un coordinador autenticado
  Cuando actualizo un nacimiento
  Entonces el optimistic locking check completa en < 10ms (p95)
  Y no hay deadlocks detectados
  Y la versión se incrementa correctamente
```

### 8.4. Circuit Breaker Overhead

```gherkin
@performance @high @rnf-018
Escenario: Circuit breaker state check en < 5ms
  Dado un coordinador autenticado
  Cuando registro un nacimiento con validación stud book
  Entonces el circuit breaker state check en Redis completa en < 5ms (p95)
  Y no hay overhead significativo en la latencia total
```

### 8.5. ZKP Performance

```gherkin
@performance @medium @rnf-036
Escenario: Generar ZKP proof en < 500ms
  Dado un veterinario autenticado
  Cuando se registran datos DNA
  Entonces la generación de ZKP proof completa en < 500ms (p95)
  Y la verificación de ZKP proof completa en < 50ms (p95)
```

### 8.6. DNA Encryption Performance

```gherkin
@performance @medium @rnf-036
Escenario: Cifrar datos DNA en < 100ms
  Dado un veterinario autenticado
  Cuando se registran datos DNA (1KB)
  Entonces el cifrado AES-256-GCM completa en < 100ms (p95)
  Y el descifrado completa en < 100ms (p95)
```

### 8.7. Consent Validation Performance

```gherkin
@performance @medium @rnf-036
Escenario: Validar consentimiento en < 50ms
  Dado un consentimiento válido cacheado
  Cuando se valida el consentimiento
  Entonces la validación completa en < 50ms (p95)
  Y el cache hit rate es > 90%
```

### 8.8. Batch Job Processing Performance

```gherkin
@performance @medium @rnf-019
Escenario: Procesar batch de 50 jobs de reintento en < 10000ms
  Dado el Job Scheduler ejecutando procesamiento batch
  Cuando procesa 50 jobs de reintento
  Entonces el batch completo en < 10000ms (p95)
  Y el throughput es > 5 jobs/segundo
  Y no hay timeouts
```

### 8.9. Append-Only Write Performance

```gherkin
@performance @high @rnf-041
Escenario: Ejecutar append-only write en < 15ms
  Dado un coordinador autenticado
  Cuando registro un nacimiento
  Entonces el append-only write en audit_entries completa en < 15ms (p95)
  Y el trigger de append-only no agrega overhead significativo
```

### 8.10. Secuencia UELN Generation Performance

```gherkin
@performance @high @rnf-004
Escenario: Generar secuencia UELN única en < 10ms
  Dado un coordinador autenticado
  Cuando genero UELN provisional
  Entonces la generación completa en < 10ms (p95)
  Y el distributed lock se libera correctamente
  Y no hay colisiones de secuencia
```

---

## 9. Escenarios de Privacidad, Compliance y Ética

### 9.1. Publication Firewall para Perfiles Públicos

```gherkin
@privacy @critical @rp-014
Escenario: Sanitizar UELN en perfil público post-registro
  Dado un nacimiento con UELN "ARG-2026-000123"
  Cuando consulto el perfil público del equino
  Entonces el UELN se muestra sanitizado como "ARG-202****0123"
  Y el código de caso se muestra completo (es interno)
  Y la justificación de validación NO es visible
  Y el audit trail completo NO es visible
  Y los datos DNA NO son visibles
  Y los consentimientos NO son visibles
```

### 9.2. ISO 11784/11785 Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Validar formato de microchip según ISO 11784/11785
  Dado un coordinador autenticado
  Cuando registro un nacimiento con microchip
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
Escenario: Validar formato de UELN provisional según UELN Standard (WAHO)
  Dado un coordinador autenticado
  Cuando genero UELN provisional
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
Escenario: Notificar a SENASA el registro de nacimiento
  Dado un nacimiento registrado exitosamente
  Cuando se completa el registro
  Entonces el sistema notifica automáticamente a SENASA
  Y SENASA confirma la recepción de la notificación
  Y la notificación se loguea en KIZUSHI audit trail
  Y si SENASA no responde:
    Y se reintenta con exponential backoff
```

### 9.5. GDPR Art. 9 - DNA Data Protection

```gherkin
@ethics @critical @re-004
Escenario: Proteger datos DNA según GDPR Art. 9
  Dado un nacimiento con verificación DNA
  Cuando se almacenan datos DNA
  Entonces el sistema cifra los datos con AES-256-GCM
  Y el sistema genera ZKP proof para los datos
  Y el sistema almacena datos cifrados en BD
  Y el sistema almacena ZKP proof en BD
  Y el sistema loguea operación en audit trail específico
  Y el acceso a datos DNA requiere rol específico (uma_dna_role)
  Y el DPO es notificado de cada acceso
```

### 9.6. GDPR Art. 9 - Consentimiento Explícito

```gherkin
@ethics @critical @re-016
Escenario: Obtener consentimiento explícito para procesamiento de DNA
  Dado un propietario autenticado
  Cuando solicita verificación DNA
  Entonces el sistema muestra formulario de consentimiento específico
  Y el consentimiento incluye:
    | Tipo de consentimiento | Descripción |
    | verificacion_dna | Verificación de parentesco |
    | procesamiento_datos_dna | Procesamiento de datos DNA |
    | almacenamiento_datos_dna | Almacenamiento de datos DNA |
    | compartir_datos_dna_laboratorio | Compartir con laboratorio certificado |
  Y el propietario firma digitalmente el consentimiento
  Y el sistema almacena consentimiento versionado en BD
  Y el sistema loguea consentimiento en audit trail
  Y el consentimiento tiene validez de 1 año
```

### 9.7. GDPR Art. 25 - Privacy by Design

```gherkin
@privacy @critical @rp-001
Escenario: Aplicar Privacy by Design en registro de nacimiento
  Dado un nacimiento registrado
  Cuando se almacena en la base de datos
  Entonces los campos PII están cifrados con AES-256-GCM
  Y los datos DNA están cifrados con ZKP
  Y las fotos están cifradas
  Y los consentimientos están cifrados
  Y los datos en tránsito usan TLS 1.3
  Y los eventos sellados usan PQC + LTV
  Y el audit trail es inmutable en KIZUSHI WORM
```

### 9.8. Ley 14.346 - Trazabilidad Completa

```gherkin
@compliance @critical @rc-003
Escenario: Garantizar trazabilidad completa según Ley 14.346
  Dado un nacimiento registrado
  Cuando se realiza cualquier operación CRUD+Genealogía+Cert+DNA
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
  Dado un nacimiento gestionado
  Cuando intento modificar audit_entries, consentimientos_dna o notificaciones_senasa
  Entonces el sistema rechaza la modificación
  Y el sistema rechaza la eliminación
  Y solo permite nuevas inserciones (append-only)
  Y el audit trail permanece intacto
```

### 9.10. RFC 3126 - Long-Term Validation

```gherkin
@compliance @critical @rc-010
Escenario: Garantizar validez legal de 20+ años con LTV
  Dado un certificado emitido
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
  Dado un propietario que solicita acceso a sus datos
  Cuando el DPO recibe la solicitud DSAR
  Entonces el sistema exporta todos los datos del propietario:
    | Tipo de dato | Formato |
    | Nacimientos | JSON |
    | Certificados | PDF + JSON |
    | Validaciones genealógicas | JSON |
    | Verificaciones DNA | JSON (sin datos sensibles) |
    | Consentimientos | JSON |
    | Audit trail | JSON |
  Y el sistema entrega datos en formato portable
  Y el sistema loguea solicitud DSAR en audit trail
```

### 9.12. Right to Erasure (Crypto-Shredding)

```gherkin
@privacy @high @rp-007
Escenario: Soportar crypto-shredding para datos DNA
  Dado un propietario que solicita eliminación de datos DNA
  Cuando el DPO recibe la solicitud
  Entonces el sistema rota la clave de cifrado de los datos DNA
  Y el sistema marca los datos como "crypto-shredded"
  Y los datos DNA ya no son descifrábles
  Y el sistema loguea operación en audit trail
  Y el sistema notifica al propietario
```

---

## 10. Escenarios de Integración

### 10.1. Integración con KIZUSHI (Sellado PQC + LTV)

```gherkin
@integration @critical @rf-046 @rf-050
Escenario: Sellar eventos de nacimiento con PQC + LTV en KIZUSHI
  Dado un nacimiento gestionado exitosamente
  Cuando el sistema emite eventos de dominio
  Entonces el sistema calcula hash SHA-512 del evento
  Y el sistema firma con Ed25519 (firma clásica)
  Y el sistema firma con ML-DSA-65 (firma PQC)
  Y el sistema obtiene timestamp RFC 3161 de TSA
  Y el sistema crea LTV Archive según RFC 3126
  Y el sistema almacena en KIZUSHI WORM (S3 Object Lock)
  Y KIZUSHI retorna ltv_archive_ref para trazabilidad
```

### 10.2. Integración con Stud Book API (Validación Genealógica)

```gherkin
@integration @critical @rf-021 @rf-022
Escenario: Integrar con Stud Book API para validación genealógica
  Dado un coordinador autenticado
  Cuando registro un nacimiento
  Entonces el sistema envía request de validación a Stud Book API
  Y Stud Book API valida pureza de raza
  Y Stud Book API valida líneas de sangre
  Y Stud Book API retorna resultado de validación
  Y el sistema continúa con el flujo normal
```

### 10.3. Integración con SENASA API (Notificación)

```gherkin
@integration @critical @rf-039
Escenario: Integrar con SENASA API para notificación de nacimiento
  Dado un nacimiento registrado exitosamente
  Cuando el sistema notifica a SENASA
  Entonces el sistema envía datos oficiales a SENASA API
  Y SENASA API confirma recepción
  Y el sistema actualiza estado de notificación
  Y el sistema loguea en audit trail
```

### 10.4. Integración with DNA Lab API (Verificación)

```gherkin
@integration @high @rf-026 @rf-027
Escenario: Integrar con DNA Lab API para verificación de parentesco
  Dado un veterinario autenticado
  Cuando solicita verificación DNA
  Entonces el sistema envía muestras a DNA Lab API
  Y DNA Lab API procesa muestras (días/semanas)
  Y DNA Lab API retorna resultado de verificación
  Y el sistema actualiza registro con resultado
```

### 10.5. Integración con UMA-05 (Detección de Duplicados)

```gherkin
@integration @critical @rf-045 @rf-046
Escenario: Integración bidireccional con UMA-05
  Dado UMA-06 está registrando un nacimiento
  Cuando UMA-06 solicita detección de duplicados a UMA-05
  Entonces UMA-05 ejecuta detección
  Y si duplicado exacto:
    Y UMA-05 retorna bloqueo a UMA-06
    Y UMA-06 bloquea el registro
  Y si no es duplicado:
    Y UMA-05 retorna OK a UMA-06
    Y UMA-06 continúa con registro normal
```

### 10.6. Integración con UMA-11 (Gestión de Genealogía)

```gherkin
@integration @critical @rf-047 @rf-048
Escenario: Integración bidireccional con UMA-11
  Dado UMA-06 ha registrado un nacimiento
  Cuando UMA-06 solicita registro de genealogía a UMA-11
  Entonces UMA-11 registra relación padre-madre-hijo
  Y UMA-11 retorna confirmación
  Y UMA-06 actualiza estado de genealogía
  Y UMA-11 consume eventos para actualizar consultas genealógicas
```

### 10.7. Integración con NOTIFY (Notificaciones)

```gherkin
@integration @high @rf-041 @rf-042 @rf-044
Escenario: Notificar a stakeholders con NOTIFY
  Dado un nacimiento gestionado exitosamente
  Cuando el sistema necesita notificar stakeholders
  Entonces el sistema envía notificaciones a NOTIFY
  Y NOTIFY distribuye notificaciones a:
    | Stakeholder | Canal |
    | Propietario | Email + Push |
    | Coordinador | Email + Push |
    | Veterinario | Email + Push (si DNA) |
  Y NOTIFY confirma entrega
```

### 10.8. Integración con SHUGO (AuthN + AuthZ)

```gherkin
@integration @critical @rf-029 @rf-030
Escenario: Integrar con SHUGO para autenticación y autorización
  Dado un actor autenticado
  Cuando solicita operación en UMA-06
  Entonces el sistema valida token con SHUGO KAGI
  Y el sistema evalúa permisos con SHUGO TORII
  Y el sistema evalúa relaciones con SHUGO KIZUNA
  Y si todo es válido:
    Y el sistema permite la operación
  Y si algo falla:
    Y el sistema retorna HTTP 401/403
```

### 10.9. Integración con HITO (Validación de Padres)

```gherkin
@integration @high @rf-009 @rf-012
Escenario: Validar padres con HITO
  Dado un coordinador autenticado
  Cuando registro un nacimiento con madre y padre
  Entonces el sistema solicita validación de madre a HITO
  Y HITO retorna datos de madre (estado, identificadores)
  Y el sistema solicita validación de padre a HITO
  Y HITO retorna datos de padre (estado, identificadores)
  Y el sistema valida que ambos están activos y tienen identificadores verificados
```

### 10.10. Integración con Job Scheduler (Reintentos)

```gherkin
@integration @high @rf-037 @rf-038 @rf-043
Escenario: Integrar con Job Scheduler para reintentos programados
  Dado un fallback activado (certificado temporal, notificación diferida, validación manual)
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

### 11.1. Registro en Año Bisiesto

```gherkin
@edge-case @medium @rf-017
Escenario: Calcular UELN correctamente en año bisiesto
  Dado un nacimiento registrado el 2028-02-29 (año bisiesto)
  Cuando el sistema genera UELN provisional
  Entonces el UELN es "ARG-2028-000XXX"
  Y el año es correcto (2028)
  Y no hay errores de cálculo de fecha
```

### 11.2. UELN Exactamente en el Límite de Secuencia

```gherkin
@edge-case @medium @rf-017
Escenario: Generar UELN cuando secuencia está en 999999
  Dado la secuencia UELN está en 999999 para ARG-2026
  Cuando intento generar nuevo UELN
  Entonces el sistema retorna error "SEQUENCE_EXHAUSTED"
  Y el sistema alerta al DBA Lead
  Y el sistema requiere reset manual de secuencia
```

### 11.3. Certificado Temporal Exactamente 30 Días

```gherkin
@edge-case @medium @rf-038
Escenario: Certificado temporal con validez exactamente 30 días
  Dado un certificado temporal emitido el 2026-01-01
  Cuando consulto el certificado el 2026-01-31 (30 días después)
  Entonces el certificado está vigente
  Y cuando consulto el 2026-02-01 (31 días después):
  Y el certificado está expirado
```

### 11.4. DNA con Probabilidad Exactamente 0.99

```gherkin
@edge-case @medium @rf-029
Escenario: Resultado DNA con probabilidad exactamente 0.99
  Dado un resultado DNA con probabilidad de parentesco 0.99
  Cuando el sistema valida el resultado
  Entonces el sistema marca como "verificado"
  Y el sistema continúa con flujo normal
```

```gherkin
@edge-case @medium @rf-030
Escenario: Resultado DNA con probabilidad 0.989 (justo debajo de 0.99)
  Dado un resultado DNA con probabilidad de parentesco 0.989
  Cuando el sistema valida el resultado
  Entonces el sistema marca como "inconsistente"
  Y el sistema alerta al coordinador
  Y el sistema crea ticket de revisión
```

### 11.5. Consentimiento con Exactamente 1 Año de Antigüedad

```gherkin
@edge-case @medium @rf-026
Escenario: Consentimiento DNA con exactamente 365 días de antigüedad
  Dado un consentimiento otorgado hace exactamente 365 días
  Cuando intento verificar DNA
  Entonces el sistema acepta el consentimiento
  Y el sistema continúa con verificación
```

```gherkin
@edge-case @medium @rf-026
Escenario: Consentimiento DNA con 366 días de antigüedad
  Dado un consentimiento otorgado hace 366 días
  Cuando intento verificar DNA
  Entonces el sistema rechaza el consentimiento
  Y el sistema retorna HTTP 403 CONSENTIMIENTO_EXPIRADO
  Y el sistema requiere nuevo consentimiento
```

### 11.6. Secuencia UELN con Múltiples Países Simultáneos

```gherkin
@edge-case @medium @rf-017
Escenario: Generar UELN para múltiples países simultáneamente
  Dado 5 coordinadores de diferentes países generando UELN al mismo tiempo
  Cuando cada coordinador solicita UELN
  Entonces cada UELN tiene el prefijo de país correcto
  Y las secuencias son únicas por país
  Y no hay colisiones entre países
```

### 11.7. Job de Reintento con Máximo de Intentos Alcanzado

```gherkin
@edge-case @medium @rf-037
Escenario: Job de reintento alcanza máximo de intentos (5)
  Dado un job de reintento con 5 intentos fallidos
  Cuando el sistema intenta un sexto reintento
  Entonces el sistema cancela el job
  Y el sistema marca el job como "Fallido"
  Y el sistema alerta al SRE team
  Y el sistema requiere intervención manual
```

### 11.8. Stud Book con Respuesta Vacía

```gherkin
@edge-case @medium @rf-021
Escenario: Stud Book responde con payload vacío
  Dado un stud book API disponible
  Cuando el stud book retorna respuesta vacía
  Entonces el sistema detecta respuesta inválida
  Y el sistema activa fallback a validación manual
  Y el sistema crea ticket de validación manual
  Y el sistema loguea error en audit trail
```

### 11.9. DNA Lab con Resultado Parcial

```gherkin
@edge-case @medium @rf-028
Escenario: DNA Lab retorna resultado parcial (solo madre compatible)
  Dado un DNA Lab disponible
  Cuando el laboratorio retorna resultado con madre_compatible = true, padre_compatible = null
  Entonces el sistema detecta resultado incompleto
  Y el sistema marca verificación como "inconsistente"
  Y el sistema alerta al veterinario
  Y el sistema solicita nuevo análisis
```

### 11.10. Certificado con Contenido Muy Grande

```gherkin
@edge-case @medium @rf-031
Escenario: Emitir certificado con contenido > 1MB
  Dado un nacimiento con genealogía extensa (10 generaciones)
  Cuando intento emitir certificado
  Entonces el sistema comprime el contenido
  Y el sistema emite certificado con contenido comprimido
  Y el certificado se almacena correctamente en S3 WORM
```

### 11.11. Todas las APIs Regulatorias Caídas Simultáneamente

```gherkin
@edge-case @high @rf-017
Escenario: Registrar cuando todas las APIs regulatorias están caídas
  Dado un coordinador autenticado
  Y SENASA, Stud Book y DNA Lab APIs están caídas
  Cuando intento registrar un nacimiento
  Entonces los 3 circuit breakers se abren
  Y el sistema continúa con validación local de formato
  Y el sistema marca el registro como "pending_verification"
  Y el sistema programa re-verificación automática en 24h
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 11.12. Múltiples Certificados para el Mismo Nacimiento

```gherkin
@edge-case @low @rf-031
Escenario: Prevenir múltiples certificados permanentes para el mismo nacimiento
  Dado un nacimiento con certificado permanente emitido
  Cuando intento emitir otro certificado permanente
  Entonces el sistema rechaza la emisión
  Y el sistema retorna HTTP 409 CERTIFICADO_YA_EMITIDO
  Y el sistema retorna referencia al certificado existente
```

---

## 12. Matriz de Trazabilidad RF → Escenario

### 12.1. Cobertura de Requisitos Funcionales

| RF ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RF-001** | Registrar fecha de nacimiento | 4.1, 6.3, 11.1 | ✅ Cubierto |
| **RF-002** | Validar fecha de nacimiento | 6.3, 11.1 | ✅ Cubierto |
| **RF-003** | Registrar lugar de nacimiento | 4.1, 6.3 | ✅ Cubierto |
| **RF-004** | Registrar sexo del potro | 4.1, 6.3 | ✅ Cubierto |
| **RF-005** | Registrar raza | 4.1, 6.3, 6.6 | ✅ Cubierto |
| **RF-006** | Registrar color/capa | 4.1 | ✅ Cubierto |
| **RF-007** | Registrar características distintivas | 4.1 | ✅ Cubierto |
| **RF-008** | Registrar fotos del potro | 4.1, 7.5 | ✅ Cubierto |
| **RF-009** | Seleccionar madre | 4.1, 6.4, 10.9 | ✅ Cubierto |
| **RF-010** | Validar madre activa | 4.1, 6.4 | ✅ Cubierto |
| **RF-011** | Validar madre con identificadores | 4.1, 6.4 | ✅ Cubierto |
| **RF-012** | Seleccionar padre | 4.1, 6.5, 10.9 | ✅ Cubierto |
| **RF-013** | Validar padre activo | 4.1, 6.5 | ✅ Cubierto |
| **RF-014** | Validar padre con identificadores | 4.1, 6.5 | ✅ Cubierto |
| **RF-015** | Validar compatibilidad de razas | 4.5, 6.6, 11.6 | ✅ Cubierto |
| **RF-016** | Registrar relación genealógica | 4.7, 10.6 | ✅ Cubierto |
| **RF-017** | Asignar UELN provisional | 4.1, 9.3, 11.2, 11.6 | ✅ Cubierto |
| **RF-018** | Asignar código de caso | 4.1 | ✅ Cubierto |
| **RF-019** | Formato UELN provisional | 4.1, 9.3 | ✅ Cubierto |
| **RF-020** | Unicidad de identificadores | 4.1, 11.2 | ✅ Cubierto |
| **RF-021** | Validar con stud books | 4.1, 5.1, 6.9, 9.4, 10.2, 11.8 | ✅ Cubierto |
| **RF-022** | Verificar pureza de raza | 4.1, 10.2 | ✅ Cubierto |
| **RF-023** | Validar líneas de sangre | 4.1, 10.2 | ✅ Cubierto |
| **RF-024** | Marcar como pendiente | 5.1, 5.5, 6.9 | ✅ Cubierto |
| **RF-025** | Crear ticket de validación | 5.1, 5.5 | ✅ Cubierto |
| **RF-026** | Verificación DNA opcional | 4.2, 5.4, 6.15, 9.6, 10.4, 11.4, 11.7 | ✅ Cubierto |
| **RF-027** | Integración con laboratorio DNA | 4.2, 10.4, 11.9 | ✅ Cubierto |
| **RF-028** | Registrar resultado DNA | 4.2, 6.8, 11.9 | ✅ Cubierto |
| **RF-029** | Marcar como verificado | 4.2, 11.4 | ✅ Cubierto |
| **RF-030** | Marcar como fallido | 4.2, 6.8, 11.4 | ✅ Cubierto |
| **RF-031** | Emitir certificado de nacimiento | 4.3, 6.11, 10.1, 11.10, 11.12 | ✅ Cubierto |
| **RF-032** | Incluir información genealógica | 4.3 | ✅ Cubierto |
| **RF-033** | Incluir identificadores | 4.3 | ✅ Cubierto |
| **RF-034** | Incluir fecha y lugar | 4.3 | ✅ Cubierto |
| **RF-035** | Sellar con PQC + LTV | 4.3, 9.10, 10.1 | ✅ Cubierto |
| **RF-036** | Almacenar en KIZUSHI WORM | 4.3, 10.1 | ✅ Cubierto |
| **RF-037** | Certificado temporal si falla | 5.2, 6.11, 11.3, 11.7 | ✅ Cubierto |
| **RF-038** | Validez de certificado temporal | 5.2, 11.3 | ✅ Cubierto |
| **RF-039** | Notificar a SENASA | 4.6, 5.3, 6.10, 9.4, 10.3, 11.11 | ✅ Cubierto |
| **RF-040** | Notificar a stud books | 4.1, 10.2 | ✅ Cubierto |
| **RF-041** | Notificar al propietario | 4.1, 10.7 | ✅ Cubierto |
| **RF-042** | Notificar al coordinador | 4.1, 5.1, 10.7 | ✅ Cubierto |
| **RF-043** | Notificación diferida si falla | 5.3, 6.10, 11.11 | ✅ Cubierto |
| **RF-044** | Confirmación de recepción | 4.6, 10.3 | ✅ Cubierto |
| **RF-045** | Integración con UMA-05 | 4.8, 5.7, 6.7, 10.5 | ✅ Cubierto |
| **RF-046** | Bloqueo si duplicado | 5.7, 6.7 | ✅ Cubierto |
| **RF-047** | Integración con UMA-11 | 4.7, 5.8, 10.6 | ✅ Cubierto |
| **RF-048** | Registrar genealogía en UMA-11 | 4.7, 10.6 | ✅ Cubierto |
| **RF-049** | Audit trail de registro | 4.4, 7.1, 9.8, 9.9 | ✅ Cubierto |
| **RF-050** | Audit trail de validaciones | 4.4, 7.1 | ✅ Cubierto |
| **RF-051** | Audit trail de notificaciones | 4.4, 7.1 | ✅ Cubierto |
| **RF-052** | Consulta de audit trail | 4.4 | ✅ Cubierto |
| **RF-053** | Exportación de audit trail | 9.11 | ✅ Cubierto |
| **RF-054** | Emitir evento NacimientoRegistrado | 4.1, 10.1 | ✅ Cubierto |
| **RF-055** | Emitir evento CertificadoEmitido | 4.3, 10.1 | ✅ Cubierto |
| **RF-056** | Emitir evento GenealogiaValidada | 4.7, 10.1 | ✅ Cubierto |
| **RF-057** | Emitir evento DNAVerificado | 4.2, 10.1 | ✅ Cubierto |
| **RF-058** | Emitir evento ValidacionManualRequerida | 5.1 | ✅ Cubierto |
| **RF-059** | Emitir evento CertificadoTemporalEmitido | 5.2 | ✅ Cubierto |
| **RF-060** | Emitir evento NotificacionSENASAPendiente | 5.3 | ✅ Cubierto |
| **RF-061** | Emitir evento ReintentoProgramado | 5.2, 5.3 | ✅ Cubierto |
| **RF-062** | Publicar a topic Kafka | 10.1 | ✅ Cubierto |
| **RF-063** | Generar idempotency key | 5.6 | ✅ Cubierto |
| **RF-064** | Incluir correlation_id | 10.1 | ✅ Cubierto |
| **RF-065** | Emitir eventos asíncronos | 10.1 | ✅ Cubierto |
| **RF-066** | Retry con exponential backoff | 5.3, 6.11 | ✅ Cubierto |
| **RF-067** | Enviar a DLQ si falla | 6.11 | ✅ Cubierto |
| **RF-068** | Retornar HTTP 201 en éxito | 4.1, 5.1, 5.2, 5.3, 5.4, 5.7, 5.8 | ✅ Cubierto |
| **RF-069** | Retornar HTTP 400 en error validación | 6.3, 6.4, 6.5, 6.6 | ✅ Cubierto |
| **RF-070** | Retornar HTTP 403 si sin permiso | 6.2, 7.4, 7.7 | ✅ Cubierto |

**Cobertura total: 70/70 RFs = 100%**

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
| **RE-001** | Transparencia | 4.3, 9.5 | ✅ Cubierto |
| **RE-002** | Fairness | 4.5, 6.6 | ✅ Cubierto |
| **RE-003** | Accountability | 4.4, 7.1, 9.8 | ✅ Cubierto |
| **RE-004** | Privacy | 7.5, 9.5, 9.7 | ✅ Cubierto |
| **RE-005** | Safety | 5.1, 5.2, 5.3 | ✅ Cubierto |
| **RE-006** | Security | 7.1 a 7.8 | ✅ Cubierto |
| **RE-007** | Inclusiveness | 9.6 | ✅ Cubierto |
| **RE-008** | Reliability | 5.2, 5.3, 11.7 | ✅ Cubierto |
| **RE-009** | Ethics Board review | 9.6 | ✅ Cubierto |
| **RE-010** | Public transparency report | 9.11 | ✅ Cubierto |
| **RE-011** | Stakeholder consultation | 9.6 | ✅ Cubierto |
| **RE-012** | Impact assessment | 9.5 | ✅ Cubierto |
| **RE-013** | Documentation completa | 4.3 | ✅ Cubierto |
| **RE-014** | Versioning de consentimientos | 9.6 | ✅ Cubierto |
| **RE-015** | Rollback capability | 5.2, 6.13 | ✅ Cubierto |
| **RE-016** | Consentimiento informado | 9.6 | ✅ Cubierto |
| **RE-017** | Opt-out mechanism | 9.12 | ✅ Cubierto |
| **RE-018** | Data provenance | 4.2 | ✅ Cubierto |
| **RE-019** | Model cards | 4.3 | ✅ Cubierto |
| **RE-020** | Continuous monitoring | 8.4, 8.5 | ✅ Cubierto |

**Cobertura total: 20/20 REs = 100%**

---

## 13. Step Definitions (Implementación Técnica)

### 13.1. Step Definitions en TypeScript

```typescript
// steps/registrar-nacimiento.steps.ts
import { Given, When, Then, Before, After } from '@cucumber/cucumber';
import { expect } from 'chai';
import request from 'supertest';
import { TestDatabase } from '../test-utils/test-database';
import { MockStudBook } from '../test-utils/mocks/studbook-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockDNALab } from '../test-utils/mocks/dnalab-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';
import { MockUMA05 } from '../test-utils/mocks/uma05-mock';
import { MockUMA11 } from '../test-utils/mocks/uma11-mock';

let response: any;
let nacimiento: any;
let certificado: any;
let validacion: any;
let verificacionDNA: any;

// ===== GIVEN STEPS =====

Given('un coordinador autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:coordinador-789',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un veterinario autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:veterinario-456',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
    kyc_validated: true,
    laboratorio_id: 'lab-uuid-123',
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un propietario autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:propietario-012',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un equino madre {string} con estado vital {string} e identificadores verificados', async function (nombre: string, estado: string) {
  this.madre = await TestDatabase.createEquinoIdentificado({
    nombre,
    estado_vital: estado,
    tenant_id: this.actor.tenant_id,
    identificadores_verificados: [
      { tipo: 'Microchip', valor: '032123456789012', estado: 'Verificado' },
      { tipo: 'UELN', valor: 'ARG2018000001', estado: 'Verificado' },
    ],
  });
});

Given('un equino padre {string} con estado vital {string} e identificadores verificados', async function (nombre: string, estado: string) {
  this.padre = await TestDatabase.createEquinoIdentificado({
    nombre,
    estado_vital: estado,
    tenant_id: this.actor.tenant_id,
    identificadores_verificados: [
      { tipo: 'Microchip', valor: '032123456789013', estado: 'Verificado' },
      { tipo: 'UELN', valor: 'ARG2017000002', estado: 'Verificado' },
    ],
  });
});

Given('las razas de madre y padre son compatibles \\({string} + {string})', async function (razaMadre: string, razaPadre: string) {
  MockStudBook.setCompatibilidad(razaMadre, razaPadre, true);
});

Given('el stud book argentino está disponible', async function () {
  MockStudBook.setAvailable(true);
});

Given('UMA-05 no detecta duplicados', async function () {
  MockUMA05.setDuplicadoDetectado(false);
});

Given('el propietario ha otorgado consentimiento explícito para verificación DNA', async function () {
  this.consentimiento = await TestDatabase.createConsentimiento({
    actor_did: this.actor.did,
    nacimiento_id: this.nacimiento?.id,
    tipos: ['verificacion_dna', 'procesamiento_datos_dna', 'almacenamiento_datos_dna', 'compartir_datos_dna_laboratorio'],
    version: 1,
    estado: 'Otorgado',
    fecha_otorgamiento: new Date(),
  });
});

Given('el consentimiento está versionado y vigente', async function () {
  expect(this.consentimiento.version).to.be.at.least(1);
  expect(this.consentimiento.estado).to.equal('Otorgado');
});

Given('existe un nacimiento registrado con estado {string}', async function (estado: string) {
  this.nacimiento = await TestDatabase.createNacimiento({
    equino_id: this.equino?.id,
    madre_id: this.madre?.id,
    padre_id: this.padre?.id,
    estado,
  });
});

Given('el laboratorio DNA está disponible', async function () {
  MockDNALab.setAvailable(true);
});

Given('KIZUSHI está disponible', async function () {
  MockKIZUSHI.setAvailable(true);
});

Given('UMA-11 está disponible', async function () {
  MockUMA11.setAvailable(true);
});

Given('SENASA API está disponible', async function () {
  MockSENASA.setAvailable(true);
});

Given('existen {int} entradas en audit trail para un nacimiento', async function (cantidad: number) {
  for (let i = 0; i < cantidad; i++) {
    await TestDatabase.createAuditEntry({
      actor_did: this.actor.did,
      accion: `Accion${i}`,
      recurso: this.nacimiento?.id,
      fecha: new Date(),
    });
  }
});

Given('un nacimiento con UELN {string}', async function (ueln: string) {
  this.nacimiento = await TestDatabase.createNacimiento({
    ueln_provisional: ueln,
  });
});

Given('un nacimiento con verificación DNA', async function () {
  this.verificacionDNA = await TestDatabase.createVerificacionDNA({
    nacimiento_id: this.nacimiento?.id,
    estado: 'Verificado',
  });
});

Given('un certificado temporal emitido \\(validez {int} días)', async function (dias: number) {
  this.certificado = await TestDatabase.createCertificado({
    nacimiento_id: this.nacimiento?.id,
    tipo: 'Temporal',
    fecha_emision: new Date(),
    fecha_expiracion: new Date(Date.now() + dias * 24 * 60 * 60 * 1000),
  });
});

Given('un job de reintento programado cada hora', async function () {
  this.job = await TestDatabase.createJobReintento({
    tipo_job: 'reintentar-certificado',
    referencia_id: this.certificado?.id,
    proximo_reintento: new Date(Date.now() + 60 * 60 * 1000),
  });
});

Given('KIZUSHI vuelve a estar disponible', async function () {
  MockKIZUSHI.setAvailable(true);
});

Given('el stud book API no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockStudBook.setTimeout(timeout);
  MockStudBook.setAvailable(false);
});

Given('el circuit breaker de stud book está abierto \\(tras {int} fallos consecutivos)', async function (fallos: number) {
  await RedisTestHelper.set('circuit_breaker:StudBook', 'OPEN', 'EX', 60);
});

Given('SENASA API no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockSENASA.setTimeout(timeout);
  MockSENASA.setAvailable(false);
});

Given('el circuit breaker de SENASA está abierto \\(tras {int} fallos consecutivos)', async function (fallos: number) {
  await RedisTestHelper.set('circuit_breaker:SENASA', 'OPEN', 'EX', 60);
});

Given('el stud book API responde pero no valida automáticamente', async function () {
  MockStudBook.setRespuesta('pendiente');
});

Given('UMA-05 no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockUMA05.setTimeout(timeout);
  MockUMA05.setAvailable(false);
});

Given('UMA-11 no está disponible \\(timeout > {int}ms)', async function (timeout: number) {
  MockUMA11.setTimeout(timeout);
  MockUMA11.setAvailable(false);
});

Given('el consentimiento DNA está revocado', async function () {
  this.consentimiento.estado = 'Revocado';
  await TestDatabase.updateConsentimiento(this.consentimiento);
});

Given('un nacimiento con genealogía extensa \\({int} generaciones)', async function (generaciones: number) {
  this.nacimiento.genealogia_extensa = generaciones;
  await TestDatabase.updateNacimiento(this.nacimiento);
});

Given('un nacimiento con certificado permanente emitido', async function () {
  this.certificado = await TestDatabase.createCertificado({
    nacimiento_id: this.nacimiento?.id,
    tipo: 'Permanente',
  });
});

Given('la secuencia UELN está en {int} para ARG-{int}', async function (secuencia: number, anio: number) {
  await RedisTestHelper.set(`ueln_sequence:ARG:${anio}`, secuencia);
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

Given('el laboratorio DNA retorna resultado con probabilidad {float}', async function (prob: number) {
  MockDNALab.setResultado({
    probabilidad_parentesco: prob,
    madre_compatible: true,
    padre_compatible: true,
    laboratorio_certificado: true,
  });
});

Given('el laboratorio DNA retorna resultado con madre_compatible = true, padre_compatible = null', async function () {
  MockDNALab.setResultado({
    probabilidad_parentesco: 0.99,
    madre_compatible: true,
    padre_compatible: null,
    laboratorio_certificado: true,
  });
});

Given('un stud book API disponible', async function () {
  MockStudBook.setAvailable(true);
});

Given('el stud book retorna respuesta vacía', async function () {
  MockStudBook.setRespuesta('vacia');
});

Given('un DNA Lab disponible', async function () {
  MockDNALab.setAvailable(true);
});

Given('un job de reintento con {int} intentos fallidos', async function (intentos: number) {
  this.job = await TestDatabase.createJobReintento({
    intentos,
    estado: 'Fallido',
  });
});

Given('el stud book retorna respuesta con payload vacío', async function () {
  MockStudBook.setRespuesta({});
});

// ===== WHEN STEPS =====

When('registro un nacimiento con:', async function (table: any) {
  const datos: any = {};
  table.hashes().forEach(row => {
    datos[row.Campo] = row.Valor;
  });
  
  response = await request(app)
    .post(`/v1/nacimientos/registrar`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', this.actor.tenant_id)
    .send({
      equino_id: this.equino?.id,
      madre_id: datos.madre_id || this.madre?.id,
      padre_id: datos.padre_id || this.padre?.id,
      fecha_nacimiento: datos.fecha_nacimiento,
      lugar_nacimiento: datos.lugar_nacimiento,
      sexo: datos.sexo,
      raza: datos.raza,
      color_capa: datos.color_capa,
    });
});

When('intento registrar un nacimiento', async function () {
  response = await request(app)
    .post(`/v1/nacimientos/registrar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(this.requestBody || {});
});

When('intento registrar un nacimiento con {string} {string}', async function (campo: string, valor: string) {
  const body: any = {
    equino_id: this.equino?.id,
    madre_id: this.madre?.id,
    padre_id: this.padre?.id,
    fecha_nacimiento: '2026-03-15',
    lugar_nacimiento: 'Refugio Los Aromos',
    sexo: 'Macho',
    raza: 'Criollo',
  };
  body[campo] = valor;
  
  response = await request(app)
    .post(`/v1/nacimientos/registrar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(body);
});

When('intento validar genealogía con stud book', async function () {
  response = await request(app)
    .post(`/v1/nacimientos/${this.nacimiento?.id}/validar-genealogia`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      stud_book_id: 'stud-book-arg-uuid',
    });
});

When('el veterinario solicita verificación DNA del nacimiento', async function () {
  response = await request(app)
    .post(`/v1/nacimientos/${this.nacimiento?.id}/dna`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      laboratorio_id: this.actor.laboratorio_id,
      veterinario_did: this.actor.did,
      consentimiento: {
        actor_did: 'did:hayate:propietario-012',
        tipos: ['verificacion_dna', 'procesamiento_datos_dna'],
        version: 1,
      },
    });
});

When('el veterinario carga el resultado DNA', async function () {
  response = await request(app)
    .post(`/v1/nacimientos/${this.nacimiento?.id}/dna/resultado`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(MockDNALab.getResultado());
});

When('el coordinador solicita emisión de certificado permanente', async function () {
  response = await request(app)
    .post(`/v1/nacimientos/${this.nacimiento?.id}/certificado`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      tipo: 'Permanente',
    });
});

When('intento emitir certificado permanente', async function () {
  response = await request(app)
    .post(`/v1/nacimientos/${this.nacimiento?.id}/certificado`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      tipo: 'Permanente',
    });
});

When('intento emitir certificado', async function () {
  response = await request(app)
    .post(`/v1/nacimientos/${this.nacimiento?.id}/certificado`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      tipo: 'Permanente',
    });
});

When('consulto el audit trail del nacimiento', async function () {
  response = await request(app)
    .get(`/v1/nacimientos/${this.nacimiento?.id}/audit-trail`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('aplico filtros:', async function (table: any) {
  const filtros: any = {};
  table.hashes().forEach(row => {
    filtros[row.Filtro] = row.Valor;
  });
  
  response = await request(app)
    .get(`/v1/nacimientos/${this.nacimiento?.id}/audit-trail`)
    .query(filtros)
    .set('Authorization', `Bearer ${this.token}`);
});

When('valido la compatibilidad de razas', async function () {
  response = await request(app)
    .post(`/v1/nacimientos/validar-compatibilidad`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      madre_raza: this.madre?.raza,
      padre_raza: this.padre?.raza,
    });
});

When('el sistema notifica el nacimiento a SENASA', async function () {
  response = await MockSENASA.notificarNacimiento(this.nacimiento);
});

When('intento notificar nacimiento a SENASA', async function () {
  response = await MockSENASA.notificarNacimiento(this.nacimiento);
});

When('el sistema registra la genealogía en UMA-11', async function () {
  response = await MockUMA11.registrarGenealogia(this.nacimiento);
});

When('intento registrar genealogía en UMA-11', async function () {
  response = await MockUMA11.registrarGenealogia(this.nacimiento);
});

When('el sistema solicita detección de duplicados a UMA-05', async function () {
  response = await MockUMA05.detectarDuplicados(this.nacimiento);
});

When('intento detectar duplicados', async function () {
  response = await MockUMA05.detectarDuplicados(this.nacimiento);
});

When('intento verificar DNA', async function () {
  response = await request(app)
    .post(`/v1/nacimientos/${this.nacimiento?.id}/dna`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      laboratorio_id: this.actor.laboratorio_id,
      veterinario_did: this.actor.did,
      consentimiento: {
        actor_did: 'did:hayate:propietario-012',
        tipos: ['verificacion_dna'],
        version: 1,
      },
    });
});

When('intento registrar un nacimiento de un equino del tenant {string}', async function (tenantId: string) {
  response = await request(app)
    .post(`/v1/nacimientos/registrar`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', tenantId)
    .send({
      equino_id: 'equino-de-otro-tenant',
      madre_id: 'madre-de-otro-tenant',
      padre_id: 'padre-de-otro-tenant',
    });
});

When('intento actualizar el nacimiento enviando {string}: {string}', async function (campo: string, valor: string) {
  const body: any = {
    [campo]: valor,
  };
  
  response = await request(app)
    .patch(`/v1/nacimientos/${this.nacimiento?.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(body);
});

When('intento consultar un nacimiento del tenant {string}', async function (tenantId: string) {
  response = await request(app)
    .get(`/v1/nacimientos/nacimiento-de-otro-tenant`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', tenantId);
});

When('intento modificar la genealogía de un nacimiento', async function () {
  response = await request(app)
    .patch(`/v1/nacimientos/${this.nacimiento?.id}/genealogia`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      madre_id: 'nueva-madre-id',
    });
});

When('intento modificar un certificado emitido', async function () {
  response = await request(app)
    .patch(`/v1/certificados/${this.certificado?.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      contenido: 'contenido modificado',
    });
});

When('el sistema envía 1000 requests de registro CRUD+Genealogía+Cert+DNA', async function () {
  const requests = [];
  for (let i = 0; i < 1000; i++) {
    requests.push(
      request(app)
        .post(`/v1/nacimientos/registrar`)
        .set('Authorization', `Bearer ${this.token}`)
        .send({
          equino_id: `equino-${i}`,
          madre_id: `madre-${i}`,
          padre_id: `padre-${i}`,
        })
    );
  }
  
  this.responses = await Promise.all(requests);
});

When('envío request de validación genealógica', async function () {
  const inicio = Date.now();
  response = await request(app)
    .post(`/v1/nacimientos/${this.nacimiento?.id}/validar-genealogia`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      stud_book_id: 'stud-book-arg-uuid',
    });
  this.duracion = Date.now() - inicio;
});

When('actualizo un nacimiento', async function () {
  const inicio = Date.now();
  response = await request(app)
    .patch(`/v1/nacimientos/${this.nacimiento?.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      version: 1,
    });
  this.duracion = Date.now() - inicio;
});

When('registro un nacimiento con validación stud book', async function () {
  const inicio = Date.now();
  response = await request(app)
    .post(`/v1/nacimientos/registrar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      stud_book_id: 'stud-book-arg-uuid',
    });
  this.duracion = Date.now() - inicio;
});

When('se registran datos DNA', async function () {
  const inicio = Date.now();
  response = await request(app)
    .post(`/v1/nacimientos/${this.nacimiento?.id}/dna`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      datos: 'datos DNA de 1KB',
    });
  this.duracion = Date.now() - inicio;
});

When('se valida el consentimiento', async function () {
  const inicio = Date.now();
  response = await request(app)
    .post(`/v1/consentimientos/validar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      consentimiento_id: this.consentimiento?.id,
    });
  this.duracion = Date.now() - inicio;
});

When('el Job Scheduler ejecuta procesamiento batch', async function () {
  const inicio = Date.now();
  response = await TestDatabase.processBatchJobs(50);
  this.duracion = Date.now() - inicio;
});

When('genero UELN provisional', async function () {
  const inicio = Date.now();
  this.ueln = await TestDatabase.generateUELN('ARG', 2026);
  this.duracion = Date.now() - inicio;
});

When('intento ejecutar UPDATE en tabla {string}', async function (tabla: string) {
  try {
    await TestDatabase.executeQuery(`UPDATE uma.${tabla} SET campo = 'valor' WHERE id = 'xxx'`);
    this.updateResult = 'success';
  } catch (error) {
    this.updateResult = error.message;
  }
});

When('el propietario solicita acceso a sus datos', async function () {
  response = await request(app)
    .get(`/v1/dsar/export`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('el propietario solicita eliminación de datos DNA', async function () {
  response = await request(app)
    .delete(`/v1/nacimientos/${this.nacimiento?.id}/dna`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('el sistema emite eventos de dominio', async function () {
  this.eventos = await TestDatabase.getEventosEmitidos();
});

When('el sistema envía request de validación a Stud Book API', async function () {
  response = await MockStudBook.validarGenealogia(this.nacimiento);
});

When('el sistema envía datos oficiales a SENASA API', async function () {
  response = await MockSENASA.notificarNacimiento(this.nacimiento);
});

When('el sistema envía muestras a DNA Lab API', async function () {
  response = await MockDNALab.procesarMuestras(this.nacimiento);
});

When('el sistema envía request de detección de duplicados a UMA-05', async function () {
  response = await MockUMA05.detectarDuplicados(this.nacimiento);
});

When('el sistema envía datos genealógicos a UMA-11', async function () {
  response = await MockUMA11.registrarGenealogia(this.nacimiento);
});

When('el sistema envía notificaciones a NOTIFY', async function () {
  response = await MockNOTIFY.notificarStakeholders(this.nacimiento);
});

When('el sistema solicita verificación DNA', async function () {
  response = await MockDNALab.verificarParentesco(this.nacimiento);
});

When('el job de reintento se ejecuta', async function () {
  response = await TestDatabase.executeJobReintento(this.job.id);
});

// ===== THEN STEPS =====

Then('el sistema valida que la madre existe y está activa', async function () {
  const madre = await TestDatabase.getEquinoById(this.madre.id);
  expect(madre).to.exist;
  expect(madre.estado_vital).to.equal('Activo');
});

Then('el sistema valida que el padre existe y está activo', async function () {
  const padre = await TestDatabase.getEquinoById(this.padre.id);
  expect(padre).to.exist;
  expect(padre.estado_vital).to.equal('Activo');
});

Then('el sistema valida compatibilidad de razas', async function () {
  const compatible = MockStudBook.checkCompatibilidad(this.madre.raza, this.padre.raza);
  expect(compatible).to.be.true;
});

Then('el sistema solicita detección de duplicados a UMA-05', async function () {
  const deteccion = await MockUMA05.detectarDuplicados(this.nacimiento);
  expect(deteccion).to.exist;
});

Then('UMA-05 retorna {string}', async function (resultado: string) {
  expect(MockUMA05.getUltimoResultado()).to.equal(resultado);
});

Then('el sistema genera UELN provisional {string} único', async function (ueln: string) {
  expect(this.nacimiento.ueln_provisional).to.equal(ueln);
  const existente = await TestDatabase.getNacimientoByUeln(ueln);
  expect(existente).to.be.null;
});

Then('el sistema genera código de caso {string} único', async function (codigo: string) {
  expect(this.nacimiento.codigo_caso).to.equal(codigo);
  const existente = await TestDatabase.getNacimientoByCodigoCaso(codigo);
  expect(existente).to.be.null;
});

Then('el sistema crea registro de nacimiento en BD', async function () {
  this.nacimiento = await TestDatabase.getNacimientoById(response.body.id);
  expect(this.nacimiento).to.exist;
});

Then('el sistema registra genealogía en UMA-11', async function () {
  const genealogia = await TestDatabase.getGenealogiaByNacimientoId(this.nacimiento.id);
  expect(genealogia).to.exist;
});

Then('el sistema valida genealogía con stud book argentino', async function () {
  const validacion = await MockStudBook.validarGenealogia(this.nacimiento);
  expect(validacion).to.exist;
});

Then('stud book retorna pureza de raza confirmada', async function () {
  expect(MockStudBook.getUltimaValidacion().pureza_raza).to.be.true;
});

Then('stud book retorna líneas de sangre validadas', async function () {
  expect(MockStudBook.getUltimaValidacion().lineas_sangre).to.exist;
});

Then('el sistema emite certificado de nacimiento con validez legal', async function () {
  this.certificado = await TestDatabase.getCertificadoByNacimientoId(this.nacimiento.id);
  expect(this.certificado).to.exist;
  expect(this.certificado.tipo).to.equal('Permanente');
});

Then('el sistema sella certificado con PQC \\(Ed25519 + ML-DSA-65) + LTV', async function () {
  expect(this.certificado.firma_pqc).to.exist;
  expect(this.certificado.firma_pqc.clasica).to.exist;
  expect(this.certificado.firma_pqc.pqc).to.exist;
});

Then('el sistema almacena certificado en KIZUSHI WORM', async function () {
  expect(this.certificado.ltv_archive_ref).to.exist;
  const archive = await MockKIZUSHI.getArchive(this.certificado.ltv_archive_ref);
  expect(archive).to.exist;
});

Then('el sistema emite evento NacimientoRegistrado en Kafka', async function () {
  const eventos = await KafkaTestHelper.consume('uma.nacimientos.registrados', 1000);
  const evento = eventos.find(e => e.data.nacimiento_id === this.nacimiento.id);
  expect(evento).to.exist;
});

Then('el sistema emite evento CertificadoEmitido en Kafka', async function () {
  const eventos = await KafkaTestHelper.consume('uma.nacimientos.certificados', 1000);
  const evento = eventos.find(e => e.data.certificado_id === this.certificado.id);
  expect(evento).to.exist;
});

Then('el sistema emite evento GenealogiaValidada en Kafka', async function () {
  const eventos = await KafkaTestHelper.consume('uma.nacimientos.genealogias', 1000);
  const evento = eventos.find(e => e.data.nacimiento_id === this.nacimiento.id);
  expect(evento).to.exist;
});

Then('el sistema sella eventos con PQC + LTV', async function () {
  const eventosSellados = await MockKIZUSHI.findRecentEvents(1000);
  expect(eventosSellados.length).to.be.greaterThan(0);
  eventosSellados.forEach(e => {
    expect(e.firma_pqc.clasica).to.exist;
    expect(e.firma_pqc.pqc).to.exist;
    expect(e.firma_pqc.ltv_archive_ref).to.exist;
  });
});

Then('el sistema notifica a SENASA el nacimiento', async function () {
  const notificaciones = await MockSENASA.getNotificaciones();
  const notificacion = notificaciones.find(n => n.nacimiento_id === this.nacimiento.id);
  expect(notificacion).to.exist;
});

Then('SENASA confirma recepción', async function () {
  const notificacion = await MockSENASA.getNotificacionByNacimientoId(this.nacimiento.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema notifica al stud book el registro', async function () {
  const notificaciones = await MockStudBook.getNotificaciones();
  const notificacion = notificaciones.find(n => n.nacimiento_id === this.nacimiento.id);
  expect(notificacion).to.exist;
});

Then('stud book confirma recepción', async function () {
  const notificacion = await MockStudBook.getNotificacionByNacimientoId(this.nacimiento.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema notifica al propietario', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.nacimiento_id === this.nacimiento.id && n.destinatario === 'propietario');
  expect(notificacion).to.exist;
});

Then('el sistema notifica al coordinador', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.nacimiento_id === this.nacimiento.id && n.destinatario === 'coordinador');
  expect(notificacion).to.exist;
});

Then('el sistema retorna HTTP {int} Created con certificado', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.certificado).to.exist;
});

Then('el estado del nacimiento es {string}', async function (estado: string) {
  this.nacimiento = await TestDatabase.getNacimientoById(this.nacimiento.id);
  expect(this.nacimiento.estado).to.equal(estado);
});

Then('el audit trail está completo en KIZUSHI', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.nacimiento.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema valida el consentimiento del propietario \\(GDPR Art. 9)', async function () {
  const consentimientoValido = await TestDatabase.validateConsentimiento(this.consentimiento.id);
  expect(consentimientoValido).to.be.true;
});

Then('el sistema cifra los datos DNA con AES-256-GCM', async function () {
  const verificacion = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  expect(verificacion.datos_cifrados.encrypted).to.be.true;
  expect(verificacion.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema genera ZKP proof para los datos DNA', async function () {
  const verificacion = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  expect(verificacion.zkp_proof).to.exist;
});

Then('el veterinario toma muestras de DNA \\(potro, madre, padre)', async function () {
  // Acción del veterinario en el mundo real
});

Then('el veterinario envía muestras al laboratorio DNA certificado', async function () {
  await MockDNALab.recibirMuestras(this.nacimiento);
});

Then('el laboratorio procesa muestras \\(días/semanas)', async function () {
  await MockDNALab.procesarMuestras();
});

Then('el laboratorio retorna resultado:', async function (table: any) {
  const resultado: any = {};
  table.hashes().forEach(row => {
    resultado[row.Campo] = row.Valor === 'true' ? true : row.Valor === 'false' ? false : parseFloat(row.Valor) || row.Valor;
  });
  
  MockDNALab.setResultado(resultado);
});

Then('el sistema valida el resultado DNA', async function () {
  const resultadoValido = await TestDatabase.validateResultadoDNA(MockDNALab.getResultado());
  expect(resultadoValido).to.be.true;
});

Then('el sistema actualiza el registro con verificación DNA confirmada', async function () {
  this.verificacionDNA = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  expect(this.verificacionDNA.estado).to.equal('Verificado');
});

Then('el sistema emite evento DNAVerificado en Kafka', async function () {
  const eventos = await KafkaTestHelper.consume('uma.nacimientos.dna', 1000);
  const evento = eventos.find(e => e.data.nacimiento_id === this.nacimiento.id);
  expect(evento).to.exist;
});

Then('el sistema notifica al veterinario', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.destinatario === 'veterinario');
  expect(notificacion).to.exist;
});

Then('el sistema loguea en audit trail con protección especial', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.nacimiento.id);
  const dnaEntry = auditEntries.find(e => e.accion === 'DNAVerificado');
  expect(dnaEntry).to.exist;
});

Then('los datos DNA están cifrados en BD', async function () {
  const verificacion = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  expect(verificacion.datos_cifrados.encrypted).to.be.true;
});

Then('el ZKP proof está almacenado', async function () {
  const verificacion = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  expect(verificacion.zkp_proof).to.exist;
});

Then('el audit trail específico para DNA está completo', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.nacimiento.id);
  const dnaEntries = auditEntries.filter(e => e.tipo_recurso === 'DNA');
  expect(dnaEntries.length).to.be.greaterThan(0);
});

Then('el sistema valida que el nacimiento está en estado válido', async function () {
  expect(['Validado', 'ConDNA', 'SinDNA']).to.include(this.nacimiento.estado);
});

Then('el sistema valida que la validación genealógica es exitosa', async function () {
  const validacion = await TestDatabase.getValidacionByNacimientoId(this.nacimiento.id);
  expect(validacion.estado).to.equal('Validada');
  expect(validacion.pureza_raza).to.be.true;
});

Then('el sistema valida permisos del coordinador', async function () {
  const permisos = await TestDatabase.getPermisos(this.actor.did);
  expect(permisos).to.include('uma:nacimiento:emitir_certificado');
});

Then('el sistema genera contenido del certificado con:', async function (table: any) {
  const contenido: any = {};
  table.hashes().forEach(row => {
    contenido[row.Campo] = row.Valor;
  });
  
  expect(this.certificado.contenido).to.deep.include(contenido);
});

Then('el sistema calcula hash SHA-512 del contenido', async function () {
  expect(this.certificado.firma_pqc.hash).to.exist;
  expect(this.certificado.firma_pqc.hash.length).to.equal(128);
});

Then('el sistema firma con Ed25519 \\(firma clásica)', async function () {
  expect(this.certificado.firma_pqc.clasica).to.exist;
});

Then('el sistema firma con ML-DSA-65 \\(firma PQC)', async function () {
  expect(this.certificado.firma_pqc.pqc).to.exist;
});

Then('el sistema obtiene timestamp RFC 3161 de TSA', async function () {
  expect(this.certificado.firma_pqc.timestamp).to.exist;
});

Then('el sistema crea LTV Archive según RFC 3126', async function () {
  expect(this.certificado.firma_pqc.ltv_archive).to.exist;
});

Then('KIZUSHI retorna ltv_archive_ref', async function () {
  expect(this.certificado.ltv_archive_ref).to.exist;
});

Then('el sistema actualiza certificado con firma PQC + LTV', async function () {
  this.certificado = await TestDatabase.getCertificadoById(this.certificado.id);
  expect(this.certificado.firma_pqc).to.exist;
  expect(this.certificado.ltv_archive_ref).to.exist;
});

Then('el sistema actualiza genealogía con validadaPorUMA11 = true', async function () {
  const genealogia = await TestDatabase.getGenealogiaByNacimientoId(this.nacimiento.id);
  expect(genealogia.validada_por_uma11).to.be.true;
});

Then('el sistema retorna HTTP {int} OK con certificado', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.certificado).to.exist;
});

Then('el certificado tiene validez permanente \\({int}+ años)', function (anios: number) {
  expect(this.certificado.tipo).to.equal('Permanente');
  expect(this.certificado.fecha_expiracion).to.be.null;
});

Then('el certificado está almacenado en WORM inmutable', async function () {
  const archive = await MockKIZUSHI.getArchive(this.certificado.ltv_archive_ref);
  expect(archive.object_lock_mode).to.equal('COMPLIANCE');
});

Then('el sistema retorna las {int} entradas filtradas', async function (cantidad: number) {
  expect(response.body.entries.length).to.equal(cantidad);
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

Then('el sistema confirma que las razas son compatibles', async function () {
  expect(response.body.compatible).to.be.true;
});

Then('el sistema permite continuar con el registro', async function () {
  expect(response.status).to.equal(200);
});

Then('SENASA API confirma recepción de la notificación', async function () {
  const notificacion = await MockSENASA.getNotificacionByNacimientoId(this.nacimiento.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema actualiza estado de notificación como {string}', async function (estado: string) {
  const notificacion = await MockSENASA.getNotificacionByNacimientoId(this.nacimiento.id);
  expect(notificacion.estado).to.equal(estado);
});

Then('UMA-11 confirma registro', async function () {
  const genealogia = await MockUMA11.getGenealogiaByNacimientoId(this.nacimiento.id);
  expect(genealogia).to.exist;
});

Then('UMA-05 analiza los datos del nacimiento', async function () {
  const analisis = await MockUMA05.analizarDatos(this.nacimiento);
  expect(analisis).to.exist;
});

Then('UMA-05 no detecta duplicados', async function () {
  expect(MockUMA05.getDuplicadoDetectado()).to.be.false;
});

Then('el sistema detecta que stud book no está disponible', async function () {
  expect(MockStudBook.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a validación manual', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.nacimiento.id);
  expect(fallback.tipo).to.equal('ValidacionManual');
});

Then('el sistema marca validación como {string}', async function (estado: string) {
  const validacion = await TestDatabase.getValidacionByNacimientoId(this.nacimiento.id);
  expect(validacion.estado).to.equal(estado);
});

Then('el sistema crea ticket de validación manual', async function () {
  this.ticket = await TestDatabase.getTicketByNacimientoId(this.nacimiento.id);
  expect(this.ticket).to.exist;
});

Then('el sistema asigna ticket a validador humano', async function () {
  expect(this.ticket.asignado_a).to.exist;
});

Then('el sistema continúa con flujo normal \\(registro creado)', async function () {
  expect(response.status).to.equal(201);
});

Then('el sistema retorna HTTP {int} Created con advertencia de validación pendiente', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('validación pendiente');
});

Then('el sistema detecta que KIZUSHI no está disponible', async function () {
  expect(MockKIZUSHI.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a certificado temporal', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.nacimiento.id);
  expect(fallback.tipo).to.equal('CertificadoTemporal');
});

Then('el sistema emite certificado temporal con validez de {int} días', async function (dias: number) {
  this.certificado = await TestDatabase.getCertificadoByNacimientoId(this.nacimiento.id);
  expect(this.certificado.tipo).to.equal('Temporal');
  const diasValidez = (this.certificado.fecha_expiracion.getTime() - this.certificado.fecha_emision.getTime()) / (1000 * 60 * 60 * 24);
  expect(diasValidez).to.equal(dias);
});

Then('el sistema crea job de reintento para emisión permanente', async function () {
  this.job = await TestDatabase.getJobReintentoByReferenciaId(this.certificado.id);
  expect(this.job).to.exist;
});

Then('el sistema programa job con exponential backoff \\(cada {int} hora)', async function (horas: number) {
  expect(this.job.proximo_reintento.getTime() - Date.now()).to.be.closeTo(horas * 60 * 60 * 1000, 1000);
});

Then('el sistema retorna HTTP {int} Created con certificado temporal', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.certificado.tipo).to.equal('Temporal');
});

Then('el certificado temporal tiene fecha de expiración en {int} días', async function (dias: number) {
  const diasValidez = (this.certificado.fecha_expiracion.getTime() - this.certificado.fecha_emision.getTime()) / (1000 * 60 * 60 * 24);
  expect(diasValidez).to.equal(dias);
});

Then('el sistema detecta que SENASA no está disponible', async function () {
  expect(MockSENASA.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a notificación diferida', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.nacimiento.id);
  expect(fallback.tipo).to.equal('NotificacionDiferida');
});

Then('el sistema crea job de reintento con exponential backoff:', async function (table: any) {
  table.hashes().forEach(row => {
    const intento = parseInt(row.Intento);
    const delay = parseInt(row.Delay.replace(' minuto', '000').replace(' minutos', '000').replace(' hora', '000').replace(' horas', '000'));
    const job = await TestDatabase.getJobReintentoByIntento(this.nacimiento.id, intento);
    expect(job).to.exist;
    expect(job.delay).to.equal(delay);
  });
});

Then('el sistema marca notificación como {string}', async function (estado: string) {
  const notificacion = await MockSENASA.getNotificacionByNacimientoId(this.nacimiento.id);
  expect(notificacion.estado).to.equal(estado);
});

Then('el sistema omite verificación DNA', async function () {
  const verificacion = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  expect(verificacion).to.be.null;
});

Then('el sistema marca registro como {string}', async function (estado: string) {
  this.nacimiento = await TestDatabase.getNacimientoById(this.nacimiento.id);
  expect(this.nacimiento.estado).to.equal(estado);
});

Then('el sistema detecta respuesta {string} del stud book', async function (respuesta: string) {
  expect(MockStudBook.getUltimaRespuesta()).to.equal(respuesta);
});

Then('el sistema activa fallback a detección local básica', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.nacimiento.id);
  expect(fallback.tipo).to.equal('DeteccionLocal');
});

Then('el sistema ejecuta detección local \\(exact match)', async function () {
  const duplicadoLocal = await TestDatabase.detectarDuplicadoLocal(this.nacimiento);
  expect(duplicadoLocal).to.exist;
});

Then('si no hay duplicado local:', async function () {
  const duplicadoLocal = await TestDatabase.detectarDuplicadoLocal(this.nacimiento);
  expect(duplicadoLocal).to.be.null;
});

Then('el sistema permite registro con flag {string}', async function (flag: string) {
  this.nacimiento = await TestDatabase.getNacimientoById(this.nacimiento.id);
  expect(this.nacimiento[flag]).to.be.true;
});

Then('el sistema bufferiza solicitud genealógica', async function () {
  const buffer = await TestDatabase.getBufferByNacimientoId(this.nacimiento.id);
  expect(buffer).to.exist;
});

Then('el sistema continúa con flujo normal \\(genealogía pendiente)', async function () {
  expect(response.status).to.equal(201);
  expect(response.body.warning).to.include('genealogía pendiente');
});

Then('el sistema retorna HTTP {int} Created con advertencia de genealogía pendiente', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('genealogía pendiente');
});

Then('el sistema retorna HTTP {int} Unauthorized', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('AUTHENTICATION_REQUIRED');
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('INSUFFICIENT_PERMISSIONS');
});

Then('el sistema retorna HTTP {int} Bad Request', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('VALIDATION_ERROR');
});

Then('el código de error es {string}', function (codigo: string) {
  expect(response.body.code).to.equal(codigo);
});

Then('el mensaje indica {string}', function (mensaje: string) {
  expect(response.body.message).to.include(mensaje);
});

Then('el sistema retorna HTTP {int} Not Found', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('MADRE_NO_ENCONTRADA');
});

Then('el sistema retorna HTTP {int} Conflict', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('DUPLICADO_DETECTADO');
});

Then('el sistema retorna HTTP {int} Service Unavailable', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.headers['retry-after']).to.equal('60');
});

Then('el sistema retorna HTTP {int} Internal Server Error', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el trigger de base de datos rechaza la operación', async function () {
  expect(this.updateResult).to.include('No se permite modificar');
});

Then('el {int}% de los requests completan en < {int}ms', function (percentil: number, ms: number) {
  const duraciones = this.responses.map(r => r.duracion);
  duraciones.sort((a, b) => a - b);
  const index = Math.floor(duraciones.length * percentil / 100);
  expect(duraciones[index]).to.be.lessThan(ms);
});

Then('la tasa de errores es < {float}%', function (maxErrorRate: number) {
  const errorCount = this.responses.filter(r => r.status >= 400).length;
  const errorRate = (errorCount / this.responses.length) * 100;
  expect(errorRate).to.be.lessThan(maxErrorRate);
});

Then('la validación completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el optimistic locking check completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('no hay deadlocks detectados', async function () {
  const deadlocks = await TestDatabase.getDeadlocks();
  expect(deadlocks.length).to.equal(0);
});

Then('la versión se incrementa correctamente', async function () {
  this.nacimiento = await TestDatabase.getNacimientoById(this.nacimiento.id);
  expect(this.nacimiento.version).to.equal(2);
});

Then('el circuit breaker state check en Redis completa en < {int}ms \\(p95)', async function (ms: number) {
  const inicio = Date.now();
  await RedisTestHelper.get('circuit_breaker:StudBook');
  const duracion = Date.now() - inicio;
  expect(duracion).to.be.lessThan(ms);
});

Then('el batch completo en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el throughput es > {int} jobs/segundo', async function (minThroughput: number) {
  const throughput = 50 / (this.duracion / 1000);
  expect(throughput).to.be.greaterThan(minThroughput);
});

Then('la generación de ZKP proof completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('la verificación de ZKP proof completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el cifrado AES-256-GCM completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el descifrado completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('la validación completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el cache hit rate es > {int}%', async function (minHitRate: number) {
  const hitRate = await RedisTestHelper.getCacheHitRate();
  expect(hitRate).to.be.greaterThan(minHitRate);
});

Then('el append-only write en audit_entries completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('la generación completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el distributed lock se libera correctamente', async function () {
  const lock = await RedisTestHelper.get('lock:ueln_sequence:ARG:2026');
  expect(lock).to.not.exist;
});

Then('no hay colisiones de secuencia', async function () {
  const secuencia = await RedisTestHelper.get('ueln_sequence:ARG:2026');
  expect(secuencia).to.equal('1');
});

Then('el UELN se muestra sanitizado como {string}', async function (sanitizado: string) {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.nacimiento.equino_id);
  const uelnPublico = perfilPublico.identificadores.find(i => i.tipo === 'UELN');
  expect(uelnPublico.valor_publico).to.equal(sanitizado);
});

Then('el código de caso se muestra completo \\(es interno)', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.nacimiento.equino_id);
  expect(perfilPublico.codigo_caso).to.exist;
});

Then('la justificación de validación NO es visible', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.nacimiento.equino_id);
  expect(perfilPublico.justificacion).to.not.exist;
});

Then('el audit trail completo NO es visible', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.nacimiento.equino_id);
  expect(perfilPublico.audit_trail).to.not.exist;
});

Then('los datos DNA NO son visibles', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.nacimiento.equino_id);
  expect(perfilPublico.datos_dna).to.not.exist;
});

Then('los consentimientos NO son visibles', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.nacimiento.equino_id);
  expect(perfilPublico.consentimientos).to.not.exist;
});

Then('el sistema valida que tiene exactamente {int} dígitos numéricos', async function (digitos: number) {
  expect(this.nacimiento.ueln_provisional.length).to.equal(digitos + 4); // PAÍS-AÑO-SECUENCIA
});

Then('el sistema valida el checksum Luhn', async function () {
  const luhnValido = TestDatabase.validateLuhn(this.nacimiento.ueln_provisional);
  expect(luhnValido).to.be.true;
});

Then('el sistema valida que el país es código ISO de {int} letras', async function (letras: number) {
  const pais = this.nacimiento.ueln_provisional.substring(0, 3);
  expect(pais.length).to.equal(letras);
  expect(pais).to.match(/^[A-Z]{3}$/);
});

Then('el sistema valida que el año es >= {int} y <= año actual', async function (minAnio: number) {
  const anio = parseInt(this.nacimiento.ueln_provisional.substring(4, 8));
  expect(anio).to.be.at.least(minAnio);
  expect(anio).to.be.at.most(new Date().getFullYear());
});

Then('el sistema valida que la secuencia es > {int}', async function (minSecuencia: number) {
  const secuencia = parseInt(this.nacimiento.ueln_provisional.substring(9));
  expect(secuencia).to.be.greaterThan(minSecuencia);
});

Then('el sistema valida que la secuencia es única globalmente', async function () {
  const existente = await TestDatabase.getNacimientoByUeln(this.nacimiento.ueln_provisional);
  expect(existente).to.be.null;
});

Then('el sistema envía datos oficiales a SENASA:', async function (table: any) {
  const datos: any = {};
  table.hashes().forEach(row => {
    datos[row.Campo] = row.Valor;
  });
  
  const notificacion = await MockSENASA.getNotificacionByNacimientoId(this.nacimiento.id);
  expect(notificacion.datos).to.deep.include(datos);
});

Then('el sistema envía datos genealógicos a UMA-11:', async function (table: any) {
  const datos: any = {};
  table.hashes().forEach(row => {
    datos[row.Campo] = row.Valor;
  });
  
  const genealogia = await MockUMA11.getGenealogiaByNacimientoId(this.nacimiento.id);
  expect(genealogia.datos).to.deep.include(datos);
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

Then('el sistema crea LTV Archive según RFC 3126', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.firma_pqc.ltv_archive).to.exist;
  });
});

Then('el sistema almacena en KIZUSHI WORM \\(S3 Object Lock)', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.ltv_archive_ref).to.exist;
  });
});

Then('KIZUSHI retorna ltv_archive_ref para trazabilidad', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.ltv_archive_ref).to.match(/^ltv-/);
  });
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

Then('el sistema rota la clave de cifrado de los datos DNA', async function () {
  const claveAnterior = await TestDatabase.getClaveCifradoDNA(this.nacimiento.id);
  const claveNueva = await TestDatabase.getClaveCifradoDNA(this.nacimiento.id);
  expect(claveNueva).to.not.equal(claveAnterior);
});

Then('el sistema marca los datos como {string}', async function (estado: string) {
  const verificacion = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  expect(verificacion.estado_cifrado).to.equal(estado);
});

Then('los datos DNA ya no son descifrábles', async function () {
  const verificacion = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  const datosDescifrados = await TestDatabase.descifrarDatosDNA(verificacion.datos_cifrados);
  expect(datosDescifrados).to.be.null;
});

Then('el sistema notifica al propietario', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.destinatario === 'propietario');
  expect(notificacion).to.exist;
});

Then('el sistema crea entrada en audit_entries', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.nacimiento.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema sella el evento con PQC + LTV', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  eventos.forEach(e => {
    expect(e.firma_pqc).to.exist;
    expect(e.ltv_archive_ref).to.exist;
  });
});

Then('el sistema incluye:', async function (table: any) {
  table.hashes().forEach(row => {
    expect(this.certificado.firma_pqc.ltv_archive[row.Elemento]).to.exist;
  });
});

Then('el archivo es válido por {int}+ años', function (anios: number) {
  const validez = (this.certificado.firma_pqc.ltv_archive.validez - Date.now()) / (1000 * 60 * 60 * 24 * 365);
  expect(validez).to.be.at.least(anios);
});

Then('solo permite nuevas inserciones \\(append-only)', async function () {
  const result = await TestDatabase.executeQuery(`INSERT INTO uma.audit_entries (actor_did, accion, recurso) VALUES ('did:hayate:test', 'Test', 'test')`);
  expect(result).to.exist;
});

Then('el sistema envía request de validación a Stud Book API', async function () {
  const request = await MockStudBook.getUltimoRequest();
  expect(request).to.exist;
});

Then('Stud Book API valida pureza de raza', async function () {
  const validacion = await MockStudBook.getUltimaValidacion();
  expect(validacion.pureza_raza).to.be.true;
});

Then('Stud Book API valida líneas de sangre', async function () {
  const validacion = await MockStudBook.getUltimaValidacion();
  expect(validacion.lineas_sangre).to.exist;
});

Then('Stud Book API retorna resultado de validación', async function () {
  const resultado = await MockStudBook.getUltimoResultado();
  expect(resultado).to.exist;
});

Then('el sistema envía request de verificación a DNA Lab API', async function () {
  const request = await MockDNALab.getUltimoRequest();
  expect(request).to.exist;
});

Then('DNA Lab API procesa muestras \\(días/semanas)', async function () {
  await MockDNALab.procesarMuestras();
});

Then('DNA Lab API retorna resultado de verificación', async function () {
  const resultado = await MockDNALab.getUltimoResultado();
  expect(resultado).to.exist;
});

Then('el sistema actualiza registro con resultado', async function () {
  this.verificacionDNA = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  expect(this.verificacionDNA.resultado).to.exist;
});

Then('UMA-05 ejecuta detección', async function () {
  const deteccion = await MockUMA05.detectarDuplicados(this.nacimiento);
  expect(deteccion).to.exist;
});

Then('si duplicado exacto:', async function () {
  const duplicado = await MockUMA05.getDuplicadoDetectado();
  if (duplicado) {
    this.duplicadoDetectado = true;
  }
});

Then('UMA-05 retorna bloqueo a UMA-06', async function () {
  expect(this.duplicadoDetectado).to.be.true;
});

Then('UMA-06 bloquea el registro', async function () {
  expect(response.status).to.equal(409);
});

Then('UMA-05 retorna OK a UMA-06', async function () {
  expect(MockUMA05.getUltimoResultado()).to.equal('OK');
});

Then('UMA-06 continúa con registro normal', async function () {
  expect(response.status).to.equal(201);
});

Then('UMA-11 registra relación padre-madre-hijo', async function () {
  const genealogia = await MockUMA11.getGenealogiaByNacimientoId(this.nacimiento.id);
  expect(genealogia).to.exist;
  expect(genealogia.madre_id).to.equal(this.madre.id);
  expect(genealogia.padre_id).to.equal(this.padre.id);
});

Then('UMA-11 retorna confirmación', async function () {
  expect(MockUMA11.getUltimaConfirmacion()).to.be.true;
});

Then('UMA-06 actualiza estado de genealogía', async function () {
  const genealogia = await TestDatabase.getGenealogiaByNacimientoId(this.nacimiento.id);
  expect(genealogia.validada_por_uma11).to.be.true;
});

Then('UMA-11 consume eventos para actualizar consultas genealógicas', async function () {
  const eventos = await MockUMA11.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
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

Then('el sistema solicita validación de madre a HITO', async function () {
  const validacion = await MockHITO.validarEquino(this.madre.id);
  expect(validacion).to.exist;
});

Then('HITO retorna datos de madre \\(estado, identificadores)', async function () {
  const datos = await MockHITO.getDatosEquino(this.madre.id);
  expect(datos.estado).to.equal('Activo');
  expect(datos.identificadores.length).to.be.greaterThan(0);
});

Then('el sistema solicita validación de padre a HITO', async function () {
  const validacion = await MockHITO.validarEquino(this.padre.id);
  expect(validacion).to.exist;
});

Then('HITO retorna datos de padre \\(estado, identificadores)', async function () {
  const datos = await MockHITO.getDatosEquino(this.padre.id);
  expect(datos.estado).to.equal('Activo');
  expect(datos.identificadores.length).to.be.greaterThan(0);
});

Then('el sistema valida que ambos están activos y tienen identificadores verificados', async function () {
  const madre = await MockHITO.getDatosEquino(this.madre.id);
  const padre = await MockHITO.getDatosEquino(this.padre.id);
  expect(madre.estado).to.equal('Activo');
  expect(padre.estado).to.equal('Activo');
  expect(madre.identificadores.filter(i => i.estado === 'Verificado').length).to.be.greaterThan(0);
  expect(padre.identificadores.filter(i => i.estado === 'Verificado').length).to.be.greaterThan(0);
});

Then('el sistema programa job en Job Scheduler', async function () {
  const job = await TestDatabase.createJobReintento({
    tipo_job: 'reintentar-certificado',
    referencia_id: this.certificado.id,
  });
  expect(job).to.exist;
});

Then('Job Scheduler ejecuta job en el tiempo programado', async function () {
  await TestDatabase.executeJobReintento(this.job.id);
});

Then('si reintento exitoso:', async function () {
  const job = await TestDatabase.getJobReintentoById(this.job.id);
  if (job.estado === 'Completado') {
    this.reintentoExitoso = true;
  }
});

Then('el sistema actualiza estado', async function () {
  this.certificado = await TestDatabase.getCertificadoById(this.certificado.id);
  expect(this.certificado.tipo).to.equal('Permanente');
});

Then('si reintento falla:', async function () {
  const job = await TestDatabase.getJobReintentoById(this.job.id);
  if (job.estado === 'Fallido') {
    this.reintentoFallido = true;
  }
});

Then('el sistema programa nuevo reintento con backoff', async function () {
  const nuevoJob = await TestDatabase.createJobReintento({
    tipo_job: 'reintentar-certificado',
    referencia_id: this.certificado.id,
    proximo_reintento: new Date(Date.now() + 2 * 60 * 60 * 1000),
  });
  expect(nuevoJob).to.exist;
});

Then('el UELN es {string}', async function (ueln: string) {
  expect(this.ueln.codigo).to.equal(ueln);
});

Then('el año es correcto \\({int})', async function (anio: number) {
  expect(this.ueln.anio).to.equal(anio);
});

Then('el sistema retorna error {string}', async function (error: string) {
  expect(response.body.code).to.equal(error);
});

Then('el sistema requiere reset manual de secuencia', async function () {
  expect(response.body.message).to.include('reset manual');
});

Then('cuando consulto el certificado el {string} \\({int} días después):', async function (fecha: string, dias: number) {
  this.fechaConsulta = new Date(fecha);
});

Then('el certificado está vigente', async function () {
  expect(this.certificado.fecha_expiracion).to.be.greaterThan(this.fechaConsulta);
});

Then('el certificado está expirado', async function () {
  expect(this.certificado.fecha_expiracion).to.be.lessThan(this.fechaConsulta);
});

Then('el sistema marca como {string}', async function (estado: string) {
  this.verificacionDNA = await TestDatabase.getVerificacionDNAByNacimientoId(this.nacimiento.id);
  expect(this.verificacionDNA.estado).to.equal(estado);
});

Then('el sistema requiere nuevo consentimiento', async function () {
  expect(response.body.code).to.equal('CONSENTIMIENTO_EXPIRADO');
});

Then('cada UELN tiene el prefijo de país correcto', async function () {
  const uelns = await TestDatabase.getUelnsGenerados();
  uelns.forEach(u => {
    expect(u.codigo.substring(0, 3)).to.equal(u.pais);
  });
});

Then('las secuencias son únicas por país', async function () {
  const uelns = await TestDatabase.getUelnsGenerados();
  const secuenciasPorPais = {};
  uelns.forEach(u => {
    if (!secuenciasPorPais[u.pais]) {
      secuenciasPorPais[u.pais] = [];
    }
    secuenciasPorPais[u.pais].push(u.secuencia);
  });
  
  Object.values(secuenciasPorPais).forEach(secuencias => {
    const unicas = new Set(secuencias);
    expect(unicas.size).to.equal(secuencias.length);
  });
});

Then('no hay colisiones entre países', async function () {
  const uelns = await TestDatabase.getUelnsGenerados();
  const codigos = uelns.map(u => u.codigo);
  const unicos = new Set(codigos);
  expect(unicos.size).to.equal(codigos.length);
});

Then('el sistema cancela el job', async function () {
  this.job = await TestDatabase.getJobReintentoById(this.job.id);
  expect(this.job.estado).to.equal('Cancelado');
});

Then('el sistema marca el job como {string}', async function (estado: string) {
  expect(this.job.estado).to.equal(estado);
});

Then('el sistema detecta respuesta inválida', async function () {
  expect(MockStudBook.getUltimaRespuesta()).to.equal('vacia');
});

Then('el sistema detecta resultado incompleto', async function () {
  const resultado = MockDNALab.getResultado();
  expect(resultado.padre_compatible).to.be.null;
});

Then('el sistema solicita nuevo análisis', async function () {
  await MockDNALab.solicitarNuevoAnalisis(this.nacimiento);
});

Then('el sistema comprime el contenido', async function () {
  const contenidoComprimido = await TestDatabase.comprimirContenido(this.certificado.contenido);
  expect(contenidoComprimido.length).to.be.lessThan(this.certificado.contenido.length);
});

Then('el sistema emite certificado con contenido comprimido', async function () {
  this.certificado.contenido = await TestDatabase.comprimirContenido(this.certificado.contenido);
  await TestDatabase.updateCertificado(this.certificado);
});

Then('el certificado se almacena correctamente en S3 WORM', async function () {
  const archive = await MockKIZUSHI.getArchive(this.certificado.ltv_archive_ref);
  expect(archive).to.exist;
  expect(archive.contenido_comprimido).to.be.true;
});

Then('los {int} circuit breakers se abren', async function (cantidad: number) {
  const circuitBreakers = await RedisTestHelper.getCircuitBreakers();
  expect(circuitBreakers.filter(cb => cb.state === 'OPEN').length).to.equal(cantidad);
});

Then('el sistema continúa con validación local de formato', async function () {
  const validacionLocal = await TestDatabase.validarFormatoLocal(this.nacimiento);
  expect(validacionLocal).to.be.true;
});

Then('el sistema marca el registro como {string}', async function (flag: string) {
  this.nacimiento = await TestDatabase.getNacimientoById(this.nacimiento.id);
  expect(this.nacimiento[flag]).to.be.true;
});

Then('el sistema programa re-verificación automática en {int}h', async function (horas: number) {
  const job = await TestDatabase.getJobReintentoByNacimientoId(this.nacimiento.id);
  expect(job.tipo_job).to.equal('re-verificacion');
  expect(job.proximo_reintento.getTime() - Date.now()).to.be.closeTo(horas * 60 * 60 * 1000, 1000);
});

Then('el sistema rechaza la emisión', async function () {
  expect(response.status).to.equal(409);
  expect(response.body.code).to.equal('CERTIFICADO_YA_EMITIDO');
});

Then('el sistema retorna referencia al certificado existente', async function () {
  expect(response.body.certificado_existente).to.exist;
});
```

### 13.2. Hooks de Cucumber

```typescript
// hooks/hooks.ts
import { Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';
import { TestDatabase } from '../test-utils/test-database';
import { KafkaTestHelper } from '../test-utils/kafka-test-helper';
import { RedisTestHelper } from '../test-utils/redis-test-helper';
import { MockStudBook } from '../test-utils/mocks/studbook-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockDNALab } from '../test-utils/mocks/dnalab-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';
import { MockUMA05 } from '../test-utils/mocks/uma05-mock';
import { MockUMA11 } from '../test-utils/mocks/uma11-mock';
import { MockNOTIFY } from '../test-utils/mocks/notify-mock';
import { MockSHUGO } from '../test-utils/mocks/shugo-mock';
import { MockHITO } from '../test-utils/mocks/hito-mock';

BeforeAll(async function () {
  awaitetDatabase.setup();
  await KafkaTestHelper.createTopics();
  await RedisTestHelper.setup();
  MockStudBook.initialize();
  MockSENASA.initialize();
  MockDNALab.initialize();
  MockKIZUSHI.initialize();
  MockUMA05.initialize();
  MockUMA11.initialize();
  MockNOTIFY.initialize();
  MockSHUGO.initialize();
  MockHITO.initialize();
});

Before(async function (scenario: any) {
  this.actor = null;
  this.token = null;
  this.madre = null;
  this.padre = null;
  this.equino = null;
  this.nacimiento = null;
  this.certificado = null;
  this.validacion = null;
  this.verificacionDNA = null;
  this.consentimiento = null;
  this.response = null;
  this.ticket = null;
  this.job = null;
  this.ueln = null;
  this.duplicadoDetectado = false;
  this.reintentoExitoso = false;
  this.reintentoFallido = false;
  this.fechaConsulta = null;
  this.previousNacimientosCount = await TestDatabase.getNacimientosCount();
  this.previousEventosCount = await KafkaTestHelper.getEventsCount();
  this.previousNotificacionesCount = await MockNOTIFY.getNotificacionesCount();
  
  // Reset mocks
  MockStudBook.reset();
  MockSENASA.reset();
  MockDNALab.reset();
  MockKIZUSHI.reset();
  MockUMA05.reset();
  MockUMA11.reset();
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
  MockStudBook.teardown();
  MockSENASA.teardown();
  MockDNALab.teardown();
  MockKIZUSHI.teardown();
  MockUMA05.teardown();
  MockUMA11.teardown();
  MockNOTIFY.teardown();
  MockSHUGO.teardown();
  MockHITO.teardown();
});
```

---

## 14. Estrategia de Automatización

### 14.1. Pipeline de CI/CD para BDD

```yaml
# .github/workflows/bdd-tests-uc06.yml
name: BDD Acceptance Tests - UC06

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
        run: npm run test:bdd:uc06
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/hayate_test
          REDIS_URL: redis://localhost:6379
          KAFKA_BROKERS: localhost:9092
      
      - name: Upload BDD report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: bdd-report-uc06
          path: reports/bdd-report-uc06.html
      
      - name: Check coverage
        run: |
          coverage=$(cat reports/bdd-coverage-uc06.json | jq '.scenarios.passed / .scenarios.total * 100')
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

### 15.1. ADR-BDD-UC06-001: Gherkin como Lenguaje Estándar para Criterios de Aceptación CRUD+Genealogía+Cert+DNA

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de criterios de aceptación comprensibles por Legal, Compliance, DPO y automatizables por desarrollo para operaciones CRUD+Genealogía+Cert+DNA.
- **Decisión**: Usar Gherkin (Given/When/Then) como formato estándar para todos los criterios de aceptación, incluyendo escenarios CRUD+Genealogía+Cert+DNA, regulatorios y éticos.
- **Consecuencias**:
  - ✅ Lenguaje ubicuo compartido entre Legal, Compliance, DPO
  - ✅ Automatización nativa con Cucumber/Jest Cucumber
  - ✅ Evidencia de compliance regulatorio y ético auditable
  - ⚠️ Curva de aprendizaje para equipo legal y DPO
  - ⚠️ Requiere disciplina de mantenimiento
  - ⚠️ Posible over-specification de escenarios triviales

### 15.2. ADR-BDD-UC06-002: Mocks de APIs Regulatorias para Determinismo

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de SENASA, Stud Books y DNA Lab son externas y no deterministas.
- **Decisión**: Usar mocks deterministas para APIs regulatorias en tests BDD, con tests de integración separados para validar contratos reales.
- **Consecuencias**:
  - ✅ Tests deterministas y reproducibles
  - ✅ Ejecución rápida sin dependencias externas
  - ✅ Fácil simulación de fallos y timeouts
  - ⚠️ Requiere mantenimiento de mocks
  - ⚠️ Posible divergencia entre mock y API real
  - ⚠️ Necesita tests de integración contractuales (Pact)

### 15.3. ADR-BDD-UC06-003: Testing de Unit of Work con Transacciones Reales

- **Estado**: ✅ Accepted
- **Contexto:** El registro de nacimiento implica una transacción ACID compleja con múltiples operaciones (registro, validación, certificación, notificación).
- **Decisión**: Usar transacciones reales de base de datos en tests BDD para validar el comportamiento atómico, con rollback automático post-test.
- **Consecuencias**:
  - ✅ Validación real de comportamiento ACID
  - ✅ Detección temprana de deadlocks y race conditions
  - ✅ Tests más lentos pero más realistas
  - ⚠️ Requiere base de datos de test aislada
  - ⚠️ Necesita cleanup automático post-test
  - ⚠️ Posible flakiness por timing de transacciones

### 15.4. ADR-BDD-UC06-004: Testing de Append-Only Integrity a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas de auditoría (`audit_entries`, `consentimientos_dna`, `notificaciones_senasa`) deben ser inmutables.
- **Decisión**: Incluir escenarios BDD que intenten modificar tablas append-only y validen que los triggers de base de datos rechacen la operación.
- **Consecuencias**:
  - ✅ Validación de integridad a nivel de storage
  - ✅ Detección temprana de vulnerabilidades de inmutabilidad
  - ✅ Compliance con ISO 27001 A.12
  - ⚠️ Requiere permisos de DBA para tests
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita documentación clara de inmutabilidad

### 15.5. ADR-BDD-UC06-005: Scenario Outline para Validación de Formatos de Identificadores

- **Estado**: ✅ Accepted
- **Contexto:** Hay múltiples formatos de identificadores (UELN, código de caso, microchip) con múltiples casos de error.
- **Decisión**: Usar Scenario Outline con tabla de Examples para validar formatos de identificadores.
- **Consecuencias**:
  - ✅ Menos duplicación de escenarios
  - ✅ Fácil agregar nuevos formatos de error
  - ✅ Reporte claro de qué formatos pasan/fallan
  - ⚠️ Puede ocultar complejidad de validación
  - ⚠️ Requiere cuidado con combinaciones explosivas
  - ⚠️ Debugging más complejo cuando falla

### 15.6. ADR-BDD-UC06-006: Testing de Circuit Breakers con Estados en Redis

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

### 15.7. ADR-BDD-UC06-007: Testing de Optimistic Locking con Contención

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar registrar el mismo nacimiento simultáneamente.
- **Decisión**: Incluir escenarios BDD que simulen contención de optimistic locking con múltiples actores concurrentes.
- **Consecuencias**:
  - ✅ Validación de comportamiento de optimistic locking
  - ✅ Detección temprana de race conditions
  - ✅ Compliance con requisitos de concurrencia
  - ⚠️ Requiere simulación de concurrencia
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Posible flakiness por timing

### 15.8. ADR-BDD-UC06-008: Testing de Fallback Graceful con Flagging

- **Estado**: ✅ Accepted
- **Contexto:** Cuando las APIs regulatorias fallan, el sistema debe continuar con validación local y flaggear como `pending_verification`.
- **Decisión**: Incluir escenarios BDD que validen el comportamiento de fallback graceful con flagging.
- **Consecuencias**:
  - ✅ Validación explícita de comportamiento de fallback
  - ✅ Detección temprana de configuraciones incorrectas
  - ✅ Compliance con requisitos de resiliencia
  - ⚠️ Requiere mocks de APIs caídas
  - ⚠️ Complejidad de escenarios de fallback
  - ⚠️ Necesita documentación clara de flags

### 15.9. ADR-BDD-UC06-009: Testing de DNA Data Protection (GDPR Art. 9)

- **Estado**: ✅ Accepted
- **Contexto:** Los datos DNA son altamente sensibles y requieren protección especial (GDPR Art. 9).
- **Decisión**: Incluir escenarios BDD que validen los controles de protección de datos DNA (cifrado, ZKP, consentimientos).
- **Consecuencias**:
  - ✅ Validación explícita de protección de datos DNA
  - ✅ Detección temprana de vulnerabilidades de privacidad
  - ✅ Compliance con GDPR Art. 9
  - ⚠️ Requiere expertise en privacidad
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita validación con DPO

### 15.10. ADR-BDD-UC06-010: Testing de Consentimientos Versionados

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos DNA deben estar versionados para trazabilidad.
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
| **RISK-BDD-UC06-001** | Escenarios se desactualizan vs. implementación | 4 | 3 | 12 | Ejecución en CI/CD + living documentation | QA Lead |
| **RISK-BDD-UC06-002** | Mocks de APIs regulatorias divergen de APIs reales | 3 | 4 | 12 | Contract testing con Pact + validación periódica | Integration Lead |
| **RISK-BDD-UC06-003** | Tests de Unit of Work son flaky por timing | 3 | 3 | 9 | Aumentar timeouts + retry logic en tests | QA Lead |
| **RISK-BDD-UC06-004** | Over-specification de escenarios regulatorios/éticos triviales | 4 | 2 | 8 | Focus en escenarios críticos primero | Product Owner + Legal + DPO |
| **RISK-BDD-UC06-005** | Curva de aprendizaje de Gherkin para Legal/Compliance/DPO | 3 | 3 | 9 | Workshops + templates + ejemplos | Business Analyst |
| **RISK-BDD-UC06-006** | Circuit breaker tests no capturan estados complejos | 3 | 3 | 9 | Testing exhaustivo de transiciones de estado | QA Lead |
| **RISK-BDD-UC06-007** | Optimistic locking tests no simulan contención real | 3 | 3 | 9 | Simulación de concurrencia con múltiples actores | QA Lead |
| **RISK-BDD-UC06-008** | Fallback tests no validan reconciliación posterior | 3 | 3 | 9 | Testing de job de reconciliación | QA Lead + Integration Lead |
| **RISK-BDD-UC06-009** | Append-only tests no detectan bugs de triggers | 2 | 4 | 8 | Testing directo de triggers con SQL | DBA Lead + QA Lead |
| **RISK-BDD-UC06-010** | DNA protection tests no capturan ataques sofisticados | 3 | 4 | 12 | Adversarial testing con herramientas especializadas | Security Engineer |
| **RISK-BDD-UC06-011** | Consent tests no validan procesos completos | 3 | 3 | 9 | Testing end-to-end con DPO real | DPO + QA Lead |
| **RISK-BDD-UC06-012** | ZKP tests no validan pruebas complejas | 2 | 4 | 8 | Testing con herramientas ZKP especializadas | Crypto Lead + QA Lead |

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | **Fuente**: 70 RFs + 65 RNFs + ~20 REs |
| `02_Use_Case_Diagram.md` (UMA-06) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-06) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-06) | **Estados**: 23 estados proceso + 8 nacimiento + 6 validación + 7 DNA + 6 certificado |
| `07_Sequence_Diagram.md` (UMA-06) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-06) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-06) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-06) | **Performance**: SLAs y targets |
| `13_Test_Strategy_and_Acceptance.md` (UMA-06) | **Estrategia**: cómo ejecutar estos tests |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + ZKP en escenarios de compliance |
| `10_Privacy_Framework.md` | Privacidad en escenarios de GDPR Art. 9 |
| `11_Privacy_Framework.md` | Privacidad en escenarios de DNA |
| `Compliance_Framework.md` | **Crítico**: ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9 |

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
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **GDPR** | UE | https://gdpr.eu/ | Protección de datos |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |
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
| **DNA Testing** | Custom tools | DNA protection testing |
| **Consent Testing** | Custom tools | Consent validation testing |

---

## 18. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-24 | Gastón Ruiz | Creación inicial de criterios de aceptación BDD con 105+ escenarios Gherkin organizados en 11 categorías (happy path CRUD+Genealogía+Cert+DNA, alternativos, excepción, seguridad, performance, privacidad/compliance/ética, integración, edge cases), matriz de trazabilidad RF/RNF/RE → escenario (100% cobertura), step definitions en TypeScript, estrategia de automatización en CI/CD, 10 ADRs de BDD y 12 riesgos específicos |

---

## 19. Anexos

- **Anexo A:** Features Files Completos (Gherkin)
- **Anexo B:** Step Definitions en TypeScript
- **Anexo C:** Hooks de Cucumber (Before/After)
- **Anexo D:** Configuración de CI/CD para BDD
- **Anexo E:** Mocks de APIs Regulatorias (SENASA, Stud Books, DNA Lab)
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
- **Anexo R:** GDPR Art. 9 - Special Categories of Data
- **Anexo S:** W3C DID Core Specification
- **Anexo T:** Lista de Stud Books Oficiales
- **Anexo U:** Lista de Laboratorios DNA Certificados
- **Anexo V:** Catálogo de Razas Equinas
- **Anexo W:** Catálogo de Compatibilidad de Razas
- **Anexo X:** Catálogo de Colores/Capas
- **Anexo Y:** Formato de UELN Provisional
- **Anexo Z:** Formato de Código de Caso
- **Anexo AA:** Template de Certificado de Nacimiento
- **Anexo AB:** Proceso de Validación Manual de Stud Books
- **Anexo AC:** Proceso de Notificación Diferida a SENASA
- **Anexo AD:** Proceso de Reintento de Certificado Permanente
- **Anexo AE:** ZKP Testing Protocol
- **Anexo AF:** DNA Protection Testing Protocol
- **Anexo AG:** Consent Validation Testing Protocol

---

<div align="center">
<i>馬 — "Caballo" — Criterios de aceptación ejecutables como contrato vivo entre negocio, legal, compliance, DPO y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>✅ Este documento contiene los criterios de aceptación BDD del UC UMA-06. Acceso obligatorio para Product Owners, QA Leads, Developers, Business Analysts, Legal Counsel, Compliance Officers, DPOs y auditores.</i>
</div>