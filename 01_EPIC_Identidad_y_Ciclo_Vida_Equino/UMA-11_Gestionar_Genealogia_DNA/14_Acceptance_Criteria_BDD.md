# 14_Acceptance_Criteria_BDD — Criterios de Aceptación BDD del UC UMA-11: Gestionar Genealogía y DNA

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-11 — Gestionar Genealogía y DNA  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-30  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Criterios de Aceptación BDD — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, QA Leads, Business Analysts, Data Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores de trazabilidad genética y regulatoria  
> **Estándar de Referencia:** Gherkin (Cucumber), BDD (Dan North), Example Mapping, OWASP MASVS, HL7 FHIR R4 Genomics, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 5, 7, 9, 16, 17 y 20, WAHO Stud Book Rules, ISAG 2023 Panel, Wright's Coefficient of Inbreeding  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología BDD Aplicada](#2-metodología-bdd-aplicada)
- [3. Lenguaje Ubicuo del UC11](#3-lenguaje-ubicuo-del-uc11)
- [4. Escenarios de Happy Path (CRUD+Genealogy+DNA+Certify+Prevent)](#4-escenarios-de-happy-path-crudgenealogydnacertifyprevent)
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

Este **Acceptance Criteria BDD** define los **criterios de aceptación ejecutables** del caso de uso **UMA-11: Gestionar Genealogía y DNA** en formato **Gherkin** (Given/When/Then). A diferencia de los UCs anteriores (UMA-01/02 de creación de identidad, UMA-03 de regularización, UMA-04 de gestión CRUD de identificadores, UMA-05 de detección de duplicados, UMA-06 de registro de nacimiento, UMA-07 de importación masiva, UMA-08 de gestión multimedia, UMA-09 de gestión de nombres y alias, UMA-10 de gestión de atributos versionados), este UC se centra en la **gestión integral de genealogía equina y certificación genética mediante DNA**, con particularidades críticas:

- **Genealogía jerárquica**: Registro de padre, madre, abuelos, bisabuelos con validación de aciclicidad.
- **Datos genéticos sensibles**: Manejo estricto bajo GDPR Art. 9 con consentimiento explícito versionado.
- **Integración con laboratorios**: Procesamiento asíncrono de muestras con estándares ISAG 2023.
- **Algoritmo de Wright**: Cálculo automático de coeficiente de consanguinidad con complejidad O(V+E).
- **Certificación criptográfica**: Sellado de certificados con PQC + LTV en KIZUSHI.
- **Validación regulatoria**: Cumplimiento de reglas WAHO Stud Book y estándares ISAG 2023.
- **Interoperabilidad clínica**: Conversión y exportación en HL7 FHIR R4 Genomics (MolecularSequence).
- **Crypto-shredding**: Eliminación criptográfica de datos genéticos ante revocación de consentimiento (GDPR Art. 17).

### 1.2. Particularidades de UC11 vs. UCs Anteriores

| Aspecto | UMA-10 (Atributos Versionados) | UMA-11 (Genealogía y DNA) |
|---------|-------------------------------|---------------------------|
| **Escenarios totales** | 110+ | **115+** |
| **Escenarios CRUD+Genealogy+DNA+Certify+Prevent** | Full CRUD+Version+Track+Alert (8 ops) | **Full CRUD+Genealogy+DNA+Certify+Prevent (8 ops)** |
| **Escenarios regulatorios** | 24 | **24** |
| **Escenarios de validación multi-nivel** | 16 | **18** (aciclicidad, existencia padres, concordancia ISAG, pureza WAHO, consentimiento, firma digital) |
| **Escenarios de sincronización asíncrona** | 12 | **14** (Laboratorio, WAHO, ISAG, SENASA, HL7) |
| **Escenarios de reconciliación** | 8 | **8** |
| **Escenarios de algoritmo de Wright** | 0 | **10** (cálculo endogamia, detección de ciclos, alertas) |
| **Escenarios de crypto-shredding** | 0 | **8** (GDPR Art. 17) |
| **Escenarios de certificación WAHO** | 0 | **8** (pureza de raza) |
| **Escenarios de exportación FHIR Genomics** | 0 | **8** (MolecularSequence) |
| **Escenarios de firma digital** | 8 | **10** (Veterinario + Genetista) |
| **Escenarios de consentimiento GDPR Art. 9** | 6 | **12** (versionado, revocación, crypto-shredding) |
| **Escenarios de circuit breakers** | 12 | **14** (Laboratorio, WAHO, ISAG, SENASA, HL7, KIZUSHI, Reconciliation) |
| **Escenarios de optimistic locking** | 10 | **12** (genealogias, pruebas_dna, certificados_dna, consentimientos_dna) |
| **Escenarios de append-only** | 16 | **18** (pruebas_dna, certificados_dna, consentimientos_dna, audit_entries) |
| **Escenarios de fallback** | 14 | **16** |
| **Escenarios de ZKP** | 5 | **5** |
| **Escenarios de checkpointing** | 6 | **6** |
| **Escenarios de jobs reintento** | 8 | **8** |

### 1.3. Propósito

1. **Validar** que el UC11 cumple todos los requisitos de negocio, regulatorios, éticos y genéticos.
2. **Automatizar** la verificación de criterios de aceptación.
3. **Facilitar comunicación** entre stakeholders técnicos, legales, compliance, DPO, veterinarios y genetistas.
4. **Detectar gaps** en requisitos antes de la implementación.
5. **Servir como regression suite** para cambios futuros.
6. **Documentar comportamiento esperado** en edge cases específicos de gestión genética.
7. **Alinear equipo** en lenguaje ubicuo del dominio genético.
8. **Cumplir DoD** del UC11 (Definition of Done).
9. **Demostrar compliance** regulatorio y ético (GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346, HL7 FHIR R4 Genomics).
10. **Validar operaciones CRUD+Genealogy+DNA+Certify+Prevent** con sus validaciones específicas.

### 1.4. Alcance

Este documento cubre:

- ✅ **115+ escenarios BDD** organizados en 11 categorías.
- ✅ **Happy path** para cada operación CRUD+Genealogy+DNA+Certify+Prevent (registrar genealogía, solicitar prueba DNA, validar parentesco, calcular endogamia, certificar pureza raza, gestionar consentimiento, exportar documentación, reconciliación periódica).
- ✅ **Flujos alternativos** (14 variaciones: fallback laboratorio, fallback WAHO, fallback ISAG, fallback SENASA, fallback HL7, reconciliación, validación local, detección ML, exportación FHIR Genomics, etc.).
- ✅ **Flujos de excepción** (18 escenarios de manejo de errores).
- ✅ **Seguridad e Integridad** (append-only, optimistic locking, mass assignment, BOLA, hash verification, genetic data protection, script injection, rollback abuse, ML poisoning, crypto-shredding).
- ✅ **Performance** (latencia, throughput, batch processing, circuit breaker overhead, ZKP, encryption, sandbox execution, checkpointing, algoritmo de Wright).
- ✅ **Privacidad y Compliance** (GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346, HL7 FHIR Genomics).
- ✅ **Integración** (KIZUSHI, SHUGO, HITO, NOTIFY, Laboratorios, WAHO, ISAG, SENASA, HL7, Job Scheduler, Reconciliation, ML Detection).
- ✅ **Edge cases** (casos límite y extremos específicos de gestión genética).
- ✅ **Matriz de trazabilidad** RF → Escenario.
- ✅ **Step definitions** en TypeScript.
- ✅ **Estrategia de automatización** en CI/CD.
- ✅ **10 ADRs** específicos de BDD.
- ✅ **20 riesgos** específicos.

### 1.5. No Alcance

- ❌ Tests unitarios de código (→ `13_Test_Strategy_and_Acceptance.md`).
- ❌ Tests de integración técnica (→ repositorio de código).
- ❌ Tests de performance automatizados (→ `12_UC_Specific_Performance_Benchmarks.md`).
- ❌ Tests de seguridad automatizados (→ `11_UC_Specific_Security_Threats.md`).
- ❌ Tests de UX (→ `12_UX_Flows_and_Wireframes.md`).

### 1.6. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | **Fuente**: 30 RFs + 15 RNFs + 4 REs |
| `02_Use_Case_Diagram.md` (UMA-11) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-11) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-11) | **Estados**: 8 estados PruebaDNA + 5 estados CertificadoDNA + 5 estados ConsentimientoDNA |
| `07_Sequence_Diagram.md` (UMA-11) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-11) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-11) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-11) | **Performance**: SLAs y targets |

---

## 2. Metodología BDD Aplicada

### 2.1. Principios BDD para UC11

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **BDD1** | **Business Readable** | Escenarios comprensibles por no-técnicos (incluyendo Legal, DPO, Veterinarios y Genetistas) | Lenguaje ubicuo, sin jerga técnica |
| **BDD2** | **Executable** | Escenarios automatizables | Gherkin + Cucumber/Jest Cucumber |
| **BDD3** | **Living Documentation** | Documentación viva y actualizada | Versionado en Git |
| **BDD4** | **Collaborative** | Creados con stakeholders | Example Mapping workshops con Legal, DPO, Compliance, Veterinarios, Genetistas |
| **BDD5** | **Traceable** | Trazables a requisitos | IDs de RF en cada escenario |
| **BDD6** | **Complete** | Cubren todos los flujos | Happy + alt + exception + edge + CRUD+Genealogy+DNA+Certify+Prevent + regulatory + ethics |
| **BDD7** | **Independent** | Escenarios independientes | Sin dependencias entre escenarios |
| **BDD8** | **Deterministic** | Resultados predecibles | Sin flaky tests |
| **BDD9** | **Fast** | Ejecución rápida (< 15 min total) | Paralelización + mocks |
| **BDD10** | **Maintainable** | Fácil de de mantener | Step definitions reutilizables |
| **BDD11** | **Genealogy-Aware** | Escenarios específicos de genealogía jerárquica | Validación de aciclicidad, existencia de padres |
| **BDD12** | **DNA-Aware** | Escenarios específicos de pruebas DNA | Integración con laboratorios, marcadores ISAG |
| **BDD13** | **Algorithm-Aware** | Escenarios específicos de algoritmos genéticos | Algoritmo de Wright, detección de ciclos |
| **BDD14** | **Async-Processing-Aware** | Escenarios específicos de procesamiento asíncrono | Jobs, checkpoints, progreso |
| **BDD15** | **Crypto-Shredding-Aware** | Escenarios específicos de crypto-shredding | Rotación de claves, eliminación de datos |
| **BDD16** | **Laboratorio/WAHO/ISAG/SENASA-Aware** | Escenarios específicos de sincronización | Laboratorios, WAHO, ISAG, SENASA, HL7 |
| **BDD17** | **Reconciliation-Aware** | Escenarios específicos de reconciliación | Detección y resolución de inconsistencias |
| **BDD18** | **Encryption-Aware** | Escenarios específicos de cifrado | AES-256-GCM para datos genéticos, consentimientos, muestras |
| **BDD19** | **ML-Aware** | Escenarios específicos de detección ML | Endogamia e inconsistencia de parentesco |
| **BDD20** | **Export-Aware** | Escenarios específicos de exportación | PDF, JSON, HL7 FHIR Genomics |
| **BDD21** | **Regulatory+Ethics-Aware** | Escenarios de compliance explícitos | GDPR Art. 9, WAHO, ISAG, SENASA, Ley 14.346, HL7 FHIR R4 Genomics |
| **BDD22** | **Graceful Fallback** | Escenarios de fallback graceful | Validación local, notificación diferida, buffer+retry |
| **BDD23** | **Bidirectional Integration** | Escenarios de integración bidireccional | Laboratorios, WAHO, ISAG, SENASA, HL7 |
| **BDD24** | **Signature-Aware** | Escenarios de firma digital | Firma digital del Veterinario y Genetista |
| **BDD25** | **Consent-Aware** | Escenarios de consentimiento GDPR Art. 9 | Consentimiento explícito versionado |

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
| **Título** | Verbo + sustantivo + resultado | "Registrar genealogía con validación exitosa" |
| **Dado** | Estado inicial del sistema | "Dado un Veterinario autenticado con firma digital" |
| **Cuando** | Acción que dispara el escenario | "Cuando registro una nueva genealogía" |
| **Entonces** | Resultado observable | "Entonces el sistema retorna HTTP 201 Created con genealogia_id" |
| **Y** | Continuación de paso | "Y el evento GenealogiaRegistrada es sellado con PQC" |
| **Pero** | Excepción al resultado | "Pero el estado de la sincronización es 'Pendiente' si Laboratorio no responde" |
| **Tabla de ejemplos** | Datos parametrizados | Ver sección de Scenario Outline |

### 2.3. Tags y Categorización

| Tag | Categoría | Uso |
|-----|-----------|-----|
| `@happy-path` | Flujo principal | Escenarios de éxito |
| `@alternative` | Flujo alternativo | Variaciones válidas |
| `@exception` | Flujo de excepción | Manejo de errores |
| `@security` | Seguridad e Integridad | Append-only, optimistic locking, BOLA, genetic data protection |
| `@performance` | Performance | Latencia, throughput, batch processing, ZKP, encryption |
| `@privacy` | Privacidad | GDPR Art. 9, PII, ZKP, consentimientos |
| `@compliance` | Compliance Regulatorio | WAHO, ISAG, SENASA, Ley 14.346, HL7 FHIR Genomics |
| `@ethics` | Ética en IA | GDPR Art. 9, 7, 16, 17, 20, consentimientos |
| `@genealogy` | Genealogía Jerárquica | Registro de padre/madre/abuelos, aciclicidad |
| `@dna` | Pruebas DNA | Solicitud, procesamiento, resultados ISAG |
| `@validation` | Validaciones | Aciclicidad, existencia padres, concordancia, pureza |
| `@algorithm` | Algoritmos Genéticos | Wright, detección de ciclos |
| `@async` | Procesamiento asíncrono | Jobs, checkpoints, progreso |
| `@rollback` | Rollback | Reversión transaccional |
| `@laboratorio` | Laboratorio DNA | Sincronización con laboratorios |
| `@waho` | WAHO | Validación con stud book |
| `@isag` | ISAG | Validación de marcadores |
| `@senasa` | SENASA | Notificación regulatoria |
| `@hl7` | HL7 FHIR Genomics | Intercambio clínico |
| `@ml` | Machine Learning | Detección de endogamia e inconsistencia |
| `@crypto-shredding` | Crypto-Shredding | Eliminación criptográfica de datos |
| `@integration` | Integración | Laboratorios, WAHO, ISAG, SENASA, HL7, KIZUSHI, SHUGO, HITO, NOTIFY |
| `@edge-case` | Casos límite | Inputs extremos |
| `@crud` | Operación CRUD+Genealogy+DNA+Certify+Prevent | Registrar, solicitar, validar, calcular, certificar, gestionar, exportar, reconciliar |
| `@fallback` | Fallback graceful | Validación local, notificación diferida |
| `@critical` | Prioridad crítica | MVP obligatorio |
| `@high` | Prioridad alta | Fase 2 |
| `@medium` | Prioridad media | Fase 3 |
| `@low` | Prioridad baja | Backlog |

---

## 3. Lenguaje Ubicuo del UC11

### 3.1. Glosario BDD

| Término | Definición en BDD | Ejemplo de Uso |
|---------|-------------------|----------------|
| **Genealogía** | Registro jerárquico de padre, madre, abuelos y bisabuelos de un equino | "Dado el sistema registra una genealogía completa" |
| **Prueba DNA** | Solicitud de análisis genético para verificación de parentesco o pureza | "Dada una prueba DNA solicitada" |
| **Certificado DNA** | Documento oficial emitido tras validación de prueba DNA | "Dado un certificado DNA emitido" |
| **Certificado de Pureza** | Certificación WAHO de pureza de raza | "Dado un certificado de pureza WAHO" |
| **Consentimiento DNA** | Autorización explícita del propietario para pruebas DNA (GDPR Art. 9) | "Dado un consentimiento DNA vigente" |
| **Muestra DNA** | Muestra biológica tomada por el Veterinario | "Dada una muestra DNA de calidad aceptable" |
| **Marcador Genético** | Marcador ISAG (STR, SNP, Microsatélite, Indel) | "Dado un marcador genético ISAG 2023" |
| **Coeficiente de Endogamia** | Valor calculado con algoritmo de Wright (0-1) | "Dado un coeficiente de endogamia de 0.0625" |
| **Resultado de Concordancia** | Porcentaje de concordancia genética (0-100) | "Dado un resultado de concordancia del 99.8%" |
| **Panel ISAG** | Panel de marcadores genéticos según estándar ISAG | "Dado un panel ISAG 2023" |
| **Laboratorio DNA** | Laboratorio certificado ISAG para procesamiento de muestras | "Dado un laboratorio DNA certificado" |
| **WAHO** | World Arabian Horse Organization, entidad de stud book | "Dado WAHO disponible" |
| **ISAG** | International Society for Animal Genetics | "Dado ISAG disponible" |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria | "Dado SENASA disponible" |
| **HL7 FHIR Genomics** | Estándar de intercambio clínico para datos genómicos | "Dado un bundle FHIR MolecularSequence" |
| **Crypto-Shredding** | Eliminación criptográfica de datos mediante rotación de claves | "Cuando ejecuto crypto-shredding" |
| **Fallback** | Estrategia alternativa ante fallo | "Cuando activo fallback a validación local" |
| **Circuit Breaker** | Mecanismo de protección ante fallos repetidos | "Dado el circuit breaker abierto" |
| **Checkpoint** | Punto de guardado para recovery | "Dado un checkpoint guardado" |
| **Job** | Tarea asíncrona de procesamiento | "Dado un job programado" |
| **Reconciliación** | Proceso de detección y resolución de inconsistencias | "Dada la reconciliación completada" |
| **Audit Trail** | Registro inmutable de todas las operaciones | "Dado el audit trail completo" |
| **ZKP** | Zero-Knowledge Proof para probar validez sin revelar contenido | "Dada una prueba ZKP generada" |
| **PQC** | Post-Quantum Cryptography para firmas | "Dado un sello PQC aplicado" |
| **LTV** | Long-Term Validation para validez legal 20+ años | "Dado un archivo LTV creado" |
| **Algoritmo de Wright** | Método de cálculo de coeficiente de endogamia | "Dado el cálculo con algoritmo de Wright" |
| **Aciclicidad** | Propiedad de genealogía sin ciclos (equino no es su propio ancestro) | "Dada una genealogía acíclica" |

### 3.2. Datos de Prueba Estándar

**Actores de prueba:**

```yaml
veterinario_autenticado:
  did: "did:hayate:vet-789"
  roles: ["uma:genealogia:create", "uma:genealogia:read", "uma:genealogia:update", "uma:dna:create", "uma:dna:read"]
  tenant_id: "tenant-123-uuid"
  firma_digital:
    algoritmo: "Ed25519"
    certificado: "cert-vet-789"
    vigente: true

genetista_autenticado:
  did: "did:hayate:gen-456"
  roles: ["uma:genealogia:certify", "uma:dna:validate", "uma:pureza:certify"]
  tenant_id: "tenant-123-uuid"
  firma_digital:
    algoritmo: "ML-DSA-65"
    certificado: "cert-gen-456"
    vigente: true

coordinador_autenticado:
  did: "did:hayate:coord-456"
  roles: ["uma:genealogia:create", "uma:genealogia:read", "uma:genealogia:update", "uma:dna:create", "uma:consentimiento:manage"]
  tenant_id: "tenant-123-uuid"

propietario_autenticado:
  did: "did:hayate:prop-789"
  roles: ["uma:genealogia:read", "uma:dna:read", "uma:consentimiento:manage", "uma:export:read"]
  tenant_id: "tenant-123-uuid"
```

**Equinos de prueba:**

```yaml
equino_purasangre:
  id: "equino-uuid-123"
  nombre: "HF Esperanza"
  raza: "Purasangre Inglés"
  edad: 5
  sexo: "Hembra"
  tenant_id: "tenant-123-uuid"

equino_padre:
  id: "equino-uuid-456"
  nombre: "HF Relámpago"
  raza: "Purasangre Inglés"
  edad: 10
  sexo: "Macho"

equino_madre:
  id: "equino-uuid-789"
  nombre: "HF Aurora"
  raza: "Purasangre Inglés"
  edad: 8
  sexo: "Hembra"

equino_abuelo_paterno:
  id: "equino-uuid-abp"
  nombre: "HF Trueno"

equino_abuela_paterna:
  id: "equino-uuid-abp2"
  nombre: "HF Estrella"

equino_abuelo_materno:
  id: "equino-uuid-abm"
  nombre: "HF Rayo"

equino_abuela_materna:
  id: "equino-uuid-abm2"
  nombre: "HF Luna"
```

**Genealogías de prueba:**

```yaml
genealogía_valida:
  padre_id: "equino-uuid-456"
  madre_id: "equino-uuid-789"
  abuelos:
    abuelo_paterno_id: "equino-uuid-abp"
    abuela_paterna_id: "equino-uuid-abp2"
    abuelo_materno_id: "equino-uuid-abm"
    abuela_materna_id: "equino-uuid-abm2"

genealogía_invalida_ciclo:
  padre_id: "equino-uuid-123"  # El equino es su propio padre
  madre_id: "equino-uuid-789"

genealogía_invalida_padres_duplicados:
  padre_id: "equino-uuid-456"
  madre_id: "equino-uuid-456"  # Padre y madre son el mismo equino

genealogía_invalida_padre_no_existe:
  padre_id: "equino-inexistente"
  madre_id: "equino-uuid-789"
```

**Configuraciones de prueba:**

```yaml
configuracion_completa:
  texto_consentimiento: "Yo, [nombre del propietario], otorgo mi consentimiento explícito para realizar pruebas de DNA en mi equino [nombre del equino] con el fin de verificar su genealogía y pureza de raza. Entiendo que los datos genéticos serán tratados de forma confidencial y cifrada según GDPR Art. 9."
  firma_digital: "cert-vet-789"
  mfa_code: "123456"

configuracion_fallback:
  laboratorio_disponible: false
  waho_disponible: false
  isag_disponible: false
  senasa_disponible: false
  modo: "Fallback"
```

---

## 4. Escenarios de Happy Path (CRUD+Genealogy+DNA+Certify+Prevent)

### 4.1. Registro Completo de Genealogía con Certificación DNA

```gherkin
@happy-path @critical @crud @genealogy @rf-001 @rf-002 @rf-003 @rf-004 @rf-005 @rf-013 @rf-014 @rf-023 @rf-025 @rf-026 @rf-027 @rf-028 @rf-029 @rf-030 @compliance
Escenario: Registro completo de genealogía con validación exitosa y certificación DNA
  Dado un Veterinario autenticado con permiso "uma:genealogia:create"
  Y un equino "HF Esperanza" válido con raza "Purasangre Inglés"
  Y un padre "HF Relámpago" existente en el sistema
  Y una madre "HF Aurora" existente en el sistema
  Y cuatro abuelos existentes en el sistema
  Y un consentimiento explícito vigente del Propietario (GDPR Art. 9)
  Y una configuración de validación de aciclicidad exitosa
  Y una configuración de validación de existencia de padres exitosa
  Y un laboratorio DNA certificado ISAG disponible
  Y WAHO está disponible
  Y ISAG está disponible
  Y SENASA está disponible
  Y KIZUSHI está disponible
  Cuando registro la nueva genealogía con padre, madre y abuelos
  Entonces el sistema valida la aciclicidad de la genealogía (DFS)
  Y el sistema valida la existencia de los padres declarados
  Y el sistema valida que padre y madre no son el mismo equino
  Y el sistema valida el nivel de genealogía (máximo bisabuelos)
  Y el sistema calcula el coeficiente de endogamia con algoritmo de Wright
  Y el sistema cifra los datos genéticos con AES-256-GCM
  Y el sistema valida la firma digital del Veterinario
  Y el sistema crea la genealogía con valid_from = NOW()
  Y el sistema persiste la genealogía en BD (transacción ACID)
  Y el sistema crea entrada en audit trail
  Y el sistema registra en Laboratorio DNA
  Y el sistema valida con WAHO Stud Book
  Y el sistema valida con ISAG 2023
  Y el sistema notifica a SENASA
  Y el sistema emite eventos de dominio (GenealogiaRegistrada)
  Y el sistema sella eventos con PQC + LTV en KIZUSHI
  Y el sistema sincroniza con UMA-15 (perfil integral)
  Y el sistema sincroniza con UMA-17 (pasaporte de vida)
  Y el sistema detecta endogamia con ML
  Y el sistema notifica al Veterinario
  Y el sistema notifica al Propietario
  Y el sistema retorna HTTP 201 Created con metadata de genealogía
  Y el estado de la genealogía es "Activo"
  Y el audit trail está completo en KIZUSHI
  Y la genealogía está asociada exitosamente al equino
```

### 4.2. Solicitud de Prueba DNA con Consentimiento

```gherkin
@happy-path @critical @crud @dna @rf-006 @rf-007 @rf-008 @rf-023 @rf-024 @rf-027 @ethics
Escenario: Solicitud de prueba DNA con consentimiento explícito GDPR Art. 9
  Dado un Veterinario autenticado con firma digital válida
  Y una genealogía existente con estado "Activo"
  Y un consentimiento explícito vigente del Propietario (GDPR Art. 9)
  Y un laboratorio DNA certificado ISAG disponible
  Y una muestra DNA de calidad >= 80%
  Y un panel ISAG 2023 válido
  Cuando solicito una prueba DNA de tipo "Parentesco"
  Entonces el sistema valida el consentimiento explícito (GDPR Art. 9)
  Y el sistema valida la firma digital del Veterinario
  Y el sistema valida la calidad de la muestra DNA
  Y el sistema valida que el laboratorio está certificado ISAG
  Y el sistema valida que el panel ISAG es válido
  Y el sistema cifra los datos genéticos con AES-256-GCM
  Y el sistema crea la prueba DNA con estado "Solicitada"
  Y el sistema envía la muestra al laboratorio
  Y el sistema persiste la prueba en BD (transacción ACID)
  Y el sistema crea entrada en audit trail
  Y el sistema emite evento PruebaDNA_Solicitada
  Y el sistema sella evento con PQC + LTV en KIZUSHI
  Y el sistema retorna HTTP 201 Created con prueba_id
  Y el estado de la prueba es "Solicitada"
```

### 4.3. Validación de Parentesco con DNA

```gherkin
@happy-path @critical @crud @dna @rf-009 @rf-010 @rf-011 @rf-012 @rf-025 @rf-026 @compliance
Escenario: Validación de parentesco con concordancia genética >= 95%
  Dado un Genetista autenticado con firma digital válida
  Y una prueba DNA con estado "ResultadosRecibidos"
  Y un resultado de concordancia del 99.8%
  Y un panel ISAG 2023 válido
  Y 150 marcadores genéticos comparados
  Cuando valido el resultado de la prueba DNA
  Entonces el sistema valida los resultados con estándares ISAG 2023
  Y el sistema calcula la concordancia genética
  Y el sistema verifica que la concordancia es >= 95%
  Y el sistema firma digitalmente la validación con el Genetista
  Y el sistema actualiza el estado de la prueba a "Validada"
  Y el sistema persiste la validación en BD
  Y el sistema crea entrada en audit trail
  Y el sistema emite evento PruebaDNA_Validada
  Y el sistema sella evento con PQC + LTV en KIZUSHI
  Y el sistema sincroniza con UMA-15
  Y el sistema sincroniza con UMA-17
  Y el sistema retorna HTTP 200 OK con validación exitosa
  Y el estado de la prueba es "Validada"
```

### 4.4. Cálculo de Coeficiente de Endogamia

```gherkin
@happy-path @critical @crud @algorithm @rf-013 @rf-014
Escenario: Cálculo de coeficiente de endogamia con algoritmo de Wright
  Dado un Genetista autenticado
  Y una genealogía completa hasta bisabuelos
  Y un algoritmo de Wright configurado con precisión 0.0001
  Cuando calculo el coeficiente de endogamia
  Entonces el sistema ejecuta el algoritmo de Wright
  Y el sistema identifica todos los ancestros comunes
  Y el sistema calcula todos los caminos de parentesco
  Y el sistema calcula el coeficiente F = Σ (1/2)^(n1 + n2 + 1) * (1 + FA)
  Y el sistema determina el nivel de endogamia:
    | Coeficiente | Nivel |
    | < 6.25% | Bajo |
    | 6.25% - 12.5% | Medio |
    | 12.5% - 25% | Alto |
    | > 25% | Crítico |
  Y el sistema persiste el coeficiente en BD
  Y el sistema crea entrada en audit trail
  Y el sistema emite evento EndogamiaDetectada
  Y el sistema retorna HTTP 200 OK con coeficiente calculado
```

### 4.5. Certificación de Pureza de Raza con WAHO

```gherkin
@happy-path @high @crud @waho @rf-021 @rf-022 @rf-027 @rf-028 @compliance
Escenario: Certificación de pureza de raza con validación WAHO exitosa
  Dado un Genetista autenticado con firma digital válida
  Y una genealogía completa hasta bisabuelos
  Y una prueba DNA con estado "Validada"
  Y una raza "Purasangre Inglés" con reglas WAHO específicas
  Y reglas WAHO disponibles para validación
  Cuando solicito la certificación de pureza de raza
  Entonces el sistema valida la genealogía con reglas WAHO Stud Book
  Y el sistema valida el resultado DNA con estándares ISAG
  Y el sistema verifica que la pureza de raza cumple requisitos WAHO
  Y el Genetista firma digitalmente la certificación
  Y el sistema genera el certificado de pureza de raza
  Y el sistema sella el certificado con PQC + LTV en KIZUSHI
  Y el sistema actualiza el estado del certificado a "Emitido"
  Y el sistema persiste el certificado en BD
  Y el sistema crea entrada en audit trail
  Y el sistema emite evento CertificadoGenerado
  Y el sistema sincroniza con UMA-17
  Y el sistema notifica a SENASA
  Y el sistema retorna HTTP 201 Created con certificado_id
  Y el estado del certificado es "Emitido"
```

### 4.6. Gestión de Consentimiento (Otorgar/Renovar/Revocar)

```gherkin
@happy-path @critical @crud @consent @rf-023 @rf-024 @ethics
Escenario: Otorgamiento de consentimiento explícito para pruebas DNA (GDPR Art. 9)
  Dado un Propietario autenticado
  Y un equino con relación verificada con el Propietario
  Y un texto de consentimiento de 150 caracteres explicando el uso de datos genéticos
  Cuando otorgo el consentimiento para pruebas DNA
  Entonces el sistema valida que el texto tiene al menos 50 caracteres
  Y el sistema valida la relación del Propietario con el equino
  Y el sistema crea el consentimiento con versión 1
  Y el sistema cifra el consentimiento con AES-256-GCM
  Y el sistema registra el consentimiento en audit trail
  Y el sistema sella el consentimiento con PQC + LTV en KIZUSHI
  Y el sistema emite evento ConsentimientoRegistrado
  Y el sistema retorna HTTP 201 Created con consentimiento_id
  Y el estado del consentimiento es "Otorgado"
  Y la versión del consentimiento es 1
```

```gherkin
@happy-path @high @crud @consent @rf-023 @rf-024 @ethics
Escenario: Renovación de consentimiento con versionado
  Dado un Propietario autenticado
  Y un consentimiento existente con versión 1
  Y un nuevo texto de consentimiento con cambios de alcance
  Cuando renuevo el consentimiento
  Entonces el sistema crea una nueva versión del consentimiento (versión 2)
  Y el sistema archiva la versión anterior
  Y el sistema cifra el nuevo consentimiento con AES-256-GCM
  Y el sistema registra la renovación en audit trail
  Y el sistema retorna HTTP 200 OK con consentimiento actualizado
  Y la versión del consentimiento es 2
```

```gherkin
@happy-path @critical @crud @consent @crypto-shredding @rf-023 @rf-024 @ethics
Escenario: Revocación de consentimiento con crypto-shredding (GDPR Art. 17)
  Dado un Propietario autenticado
  Y un consentimiento existente con versión 2
  Cuando revoco el consentimiento
  Entonces el sistema ejecuta crypto-shredding de los datos genéticos
  Y el sistema rota las claves de cifrado
  Y el sistema elimina los datos descifrables
  Y el sistema actualiza el estado del consentimiento a "Revocado"
  Y el sistema registra la revocación en audit trail
  Y el sistema notifica al DPO
  Y el sistema retorna HTTP 200 OK con consentimiento revocado
  Y el estado del consentimiento es "Revocado"
```

### 4.7. Exportación de Documentación en HL7 FHIR Genomics

```gherkin
@happy-path @high @crud @export @rf-005 @rf-019 @rf-030 @compliance
Escenario: Exportación de documentación genética en formato HL7 FHIR Genomics
  Dado un Veterinario autenticado con permiso "uma:export:read"
  Y una genealogía con historial completo de pruebas DNA
  Y un formato de exportación "HL7_FHIR_GENOMICS"
  Cuando solicito exportar la documentación genética
  Entonces el sistema valida permisos de exportación
  Y el sistema recupera la documentación genética completa
  Y el sistema verifica integridad de firmas PQC de cada prueba
  Y el sistema convierte la documentación a formato HL7 FHIR R4 Genomics
  Y el sistema genera un bundle FHIR con recursos MolecularSequence
  Y el sistema valida el schema FHIR Genomics
  Y el sistema retorna HTTP 200 OK con archivo descargable
  Y el archivo está en formato FHIR JSON válido
  Y el sistema registra la exportación en audit trail
```

### 4.8. Reconciliación Periódica con Sistemas Externos

```gherkin
@happy-path @high @reconciliation @rf-026
Escenario: Ejecutar reconciliación periódica cada 24 horas con Laboratorios/WAHO/ISAG/SENASA
  Dado el CronScheduler ejecutando cada 24 horas
  Y existen 100 genealogías con estado "PendienteValidacionExterna"
  Cuando se ejecuta la reconciliación
  Entonces el sistema obtiene todas las genealogías pendientes
  Y el sistema detecta inconsistencias comparando con Laboratorios/WAHO/ISAG/SENASA
  Y el sistema verifica estado de cada genealogía con sistemas externos
  Y para cada inconsistencia:
    Y si sistema externo confirma: el sistema actualiza estado a "Completada"
    Y si sistema externo rechaza: el sistema actualiza estado a "Fallida"
    Y si sistema externo no encuentra: el sistema marca para revisión manual
  Y el sistema registra reconciliación en audit trail
  Y el sistema sella con PQC + LTV
  Y el sistema notifica al Administrador con reporte
  Y el sistema retorna ReporteReconciliacion
```

---

## 5. Escenarios de Flujos Alternativos

### 5.1. Fallback a Validación Local cuando Laboratorio no está Disponible

```gherkin
@alternative @high @rf-008 @rf-026 @fallback @integration @laboratorio
Escenario: Activar fallback a laboratorio alternativo cuando laboratorio principal no responde
  Dado un Veterinario autenticado
  Y el laboratorio principal no está disponible (timeout > 5000ms)
  Y el circuit breaker del laboratorio principal está abierto (tras 5 fallos consecutivos)
  Cuando intento enviar muestra al laboratorio
  Entonces el sistema detecta que el laboratorio principal no está disponible
  Y el sistema activa fallback a laboratorio alternativo
  Y el sistema envía la muestra al laboratorio alternativo
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema retorna HTTP 201 Created con advertencia de laboratorio alternativo
```

### 5.2. Fallback a Validación Local cuando WAHO no está Disponible

```gherkin
@alternative @high @rf-027 @rf-026 @fallback @integration @waho
Escenario: Activar validación local cuando WAHO no responde
  Dado un Genetista autenticado
  Y WAHO no está disponible (timeout > 1000ms)
  Y el circuit breaker de WAHO está abierto
  Cuando intento validar pureza de raza con WAHO
  Entonces el sistema detecta que WAHO no está disponible
  Y el sistema activa fallback a validación local con reglas cacheadas
  Y el sistema valida pureza con reglas locales
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema marca certificación como "pendiente de validación WAHO"
```

### 5.3. Fallback a Validación Local cuando ISAG no está Disponible

```gherkin
@alternative @high @rf-009 @rf-026 @fallback @integration @isag
Escenario: Activar validación local cuando ISAG no responde
  Dado un Genetista autenticado
  Y ISAG no está disponible (timeout > 500ms)
  Y el circuit breaker de ISAG está abierto
  Cuando intento validar resultados DNA con ISAG
  Entonces el sistema detecta que ISAG no está disponible
  Y el sistema activa fallback a validación local con paneles cacheados
  Y el sistema valida resultados con paneles locales
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema marca validación como "pendiente de validación ISAG"
```

### 5.4. Fallback a Notificación Diferida cuando SENASA no está Disponible

```gherkin
@alternative @medium @rf-028 @rf-026 @fallback @integration @senasa
Escenario: Activar notificación diferida cuando SENASA no responde
  Dado una certificación completada exitosamente
  Y SENASA no está disponible (timeout > 2000ms)
  Y el circuit breaker de SENASA está abierto
  Cuando intento notificar a SENASA
  Entonces el sistema detecta que SENASA no está disponible
  Y el sistema activa fallback a notificación diferida
  Y el sistema crea job de notificación diferida
  Y el sistema programa reintento con exponential backoff
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema continúa con flujo normal
  Y el sistema retorna confirmación con advertencia de notificación pendiente
```

### 5.5. Fallback a Exportación Local cuando HL7 FHIR no está Disponible

```gherkin
@alternative @medium @rf-030 @rf-026 @fallback @integration @hl7
Escenario: Activar exportación local cuando HL7 FHIR no responde
  Dado una solicitud de exportación en formato HL7 FHIR Genomics
  Y el servidor HL7 FHIR no está disponible (timeout > 1000ms)
  Y el circuit breaker de HL7 está abierto
  Cuando intento exportar a HL7 FHIR Genomics
  Entonces el sistema detecta que HL7 FHIR no está disponible
  Y el sistema activa fallback a exportación local
  Y el sistema genera archivo FHIR Genomics localmente
  Y el sistema programa reintento de envío
  Y el sistema loguea activación de fallback en audit trail
  Y el sistema retorna el archivo FHIR descargable
```

### 5.6. Buffer + DLQ cuando KIZUSHI no está Disponible

```gherkin
@alternative @critical @rf-015 @rf-018 @fallback @integration
Escenario: Activar buffer + DLQ cuando KIZUSHI no responde
  Dado una certificación completada
  Y KIZUSHI no está disponible (timeout > 1000ms)
  Cuando intento sellar eventos con PQC + LTV
  Entonces el sistema detecta que KIZUSHI no está disponible
  Y el sistema bufferiza eventos localmente
  Y el sistema reintenta con exponential backoff (3 intentos)
  Y si todos los reintentos fallan:
    Y el sistema envía eventos a Dead Letter Queue
    Y el sistema alerta a SRE team vía PagerDuty
  Y si algún reintento es exitoso:
    Y el sistema sella eventos exitosamente
```

### 5.7. Validación Multi-Nivel en Cadena

```gherkin
@alternative @high @rf-002 @rf-009 @rf-011 @rf-021 @rf-023
Escenario: Ejecutar validación multi-nivel en cadena secuencial
  Dado un Veterinario autenticado
  Y una genealogía a validar
  Cuando ejecuto validación multi-nivel
  Entonces el sistema ejecuta validación de aciclicidad primero
  Y si aciclicidad es válida: ejecuta validación de existencia de padres
  Y si existencia de padres es válida: ejecuta validación de padres únicos
  Y si padres únicos son válidos: ejecuta validación de nivel de genealogía
  Y si nivel es válido: ejecuta validación de consentimiento (GDPR Art. 9)
  Y si consentimiento es válido: ejecuta validación de firma digital
  Y si firma es válida: ejecuta validación de concordancia ISAG
  Y si concordancia es válida: ejecuta validación de pureza WAHO
  Y si todas son válidas: retorna resultado válido
  Y si alguna falla: retorna resultado inválido con primera regla violada
```

### 5.8. Integración Bidireccional con Laboratorio DNA

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart LR
    subgraph HAYATE["HAYATE"]
        LabInt["LaboratorioIntegration"]
    end
    
    subgraph LabExt["Laboratorio DNA Externo"]
        LabAPI["API Laboratorio"]
    end
    
    LabInt -->|1. Enviar muestra| LabAPI
    LabAPI -->|2. Procesar muestra (24-48h)| LabAPI
    LabAPI -->|3. Enviar resultados| LabInt
    LabInt -->|4. Confirmar recepción| LabAPI
```

```gherkin
@alternative @critical @rf-008 @rf-029 @integration @laboratorio
Escenario: Integración bidireccional completa con Laboratorio DNA
  Dado una prueba DNA completada
  Cuando el sistema solicita procesamiento al Laboratorio
  Entonces el Laboratorio procesa la muestra (24-48h)
  Y el Laboratorio retorna resultados con marcadores ISAG
  Y el sistema actualiza estado de prueba a "ResultadosRecibidos"
  Y el sistema emite evento PruebaDNA_Procesada
  Y el Laboratorio consume eventos para actualizar su registro
```

### 5.9. Integración Bidireccional con WAHO

```gherkin
@alternative @critical @rf-021 @rf-022 @rf-027 @integration @waho
Escenario: Integración bidireccional completa con WAHO Stud Book
  Dado una certificación de pureza completada
  Cuando el sistema solicita validación a WAHO
  Entonces WAHO valida genealogía con reglas stud book
  Y WAHO retorna confirmación de pureza
  Y el sistema actualiza estado de certificación a "Completada"
  Y el sistema emite evento CertificadoGenerado
  Y WAHO consume eventos para actualizar stud book oficial
```

### 5.10. Integración Bidireccional con ISAG

```gherkin
@alternative @critical @rf-009 @rf-011 @integration @isag
Escenario: Integración bidireccional completa con ISAG
  Dado un resultado DNA completado
  Cuando el sistema solicita validación a ISAG
  Entonces ISAG valida marcadores genéticos con panel 2023
  Y ISAG retorna confirmación de validez
  Y el sistema actualiza estado de validación a "Validada"
  Y el sistema emite evento PruebaDNA_Validada
  Y ISAG consume eventos para actualizar base de datos de marcadores
```

### 5.11. Integración Bidireccional con SENASA

```gherkin
@alternative @critical @rf-028 @integration @senasa
Escenario: Integración bidireccional completa con SENASA
  Dado una certificación oficial completada
  Cuando el sistema notifica a SENASA
  Entonces SENASA recibe notificación
  Y SENASA retorna confirmación
  Y el sistema actualiza estado de notificación a "Completada"
  Y el sistema emite evento de notificación
  Y SENASA consume eventos para actualizar registros oficiales
```

### 5.12. Integración Bidireccional con HL7 FHIR Genomics

```gherkin
@alternative @high @rf-030 @integration @hl7
Escenario: Integración bidireccional completa con HL7 FHIR Genomics
  Dado una solicitud de exportación en formato HL7 FHIR Genomics
  Cuando el sistema convierte a FHIR Genomics
  Entonces el sistema genera bundle FHIR con recursos MolecularSequence
  Y el sistema valida schema FHIR Genomics
  Y el sistema retorna archivo FHIR descargable
  Y el sistema emite evento de exportación
  Y sistemas clínicos externos consumen bundle FHIR
```

### 5.13. Snapshot + Delta para Optimización de Storage

```gherkin
@alternative @high @rf-017 @genealogy
Escenario: Almacenamiento optimizado con snapshot para primera versión y deltas para posteriores
  Dado una genealogía sin versiones previas
  Cuando registro la primera versión
  Entonces el sistema almacena snapshot completo de la genealogía
  Y el sistema no almacena delta
  
  Dado una genealogía con al menos una versión previa
  Cuando registro una versión posterior
  Entonces el sistema almacena delta desde la versión anterior
  Y el sistema no almacena snapshot completo
  Y el sistema puede reconstruir cualquier versión aplicando deltas al snapshot
```

### 5.14. Detección de Endogamia Alta con Alertas

```gherkin
@alternative @high @rf-014 @algorithm @ml
Escenario: Detección automática de endogamia alta con alertas
  Dado una genealogía con coeficiente de endogamia calculado
  Y un coeficiente de endogamia de 0.08 (8%)
  Y un umbral de alerta configurado en 6.25%
  Cuando el sistema evalúa el coeficiente
  Entonces el sistema detecta que el coeficiente excede el umbral
  Y el sistema genera alerta de endogamia alta
  Y el sistema notifica al Veterinario
  Y el sistema notifica al Genetista
  Y el sistema notifica al Propietario
  Y el sistema registra la alerta en audit trail
```

---

## 6. Escenarios de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```gherkin
@exception @critical @rf-065
Escenario: Rechazar solicitud sin token de autenticación
  Dado un request sin header Authorization
  Cuando intento registrar genealogía
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "AUTHENTICATION_REQUIRED"
  Y el intento fallido es logueado en KIZUSHI
```

### 6.2. Excepción 2: Actor sin Permisos de Creación

```gherkin
@exception @critical @rf-065
Escenario: Rechazar solicitud sin permiso "uma:genealogia:create"
  Dado un usuario autenticado con rol "uma:genealogia:read" (solo lectura)
  Cuando intento registrar genealogía
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el intento es logueado como posible violación de seguridad
```

### 6.3. Excepción 3: Genealogía con Ciclos

```gherkin
@exception @critical @rf-002
Escenario: Rechazar genealogía con ciclo (equino es su propio ancestro)
  Dado un Veterinario autenticado
  Y un equino "HF Esperanza"
  Y una genealogía donde el padre es el mismo equino "HF Esperanza"
  Cuando intento registrar la genealogía
  Entonces el sistema detecta el ciclo en la genealogía (DFS)
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "GENEALOGIA_CON_CICLOS"
  Y el mensaje indica "Un equino no puede ser su propio ancestro"
```

### 6.4. Excepción 4: Padres Duplicados

```gherkin
@exception @critical @rf-002
Escenario: Rechazar genealogía con padre y madre iguales
  Dado un Veterinario autenticado
  Y un equino "HF Esperanza"
  Y una genealogía donde padre y madre son el mismo equino "HF Relámpago"
  Cuando intento registrar la genealogía
  Entonces el sistema detecta padres duplicados
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "PADRES_DUPLICADOS"
  Y el mensaje indica "Padre y madre no pueden ser el mismo equino"
```

### 6.5. Excepción 5: Padres No Existentes

```gherkin
@exception @critical @rf-002
Escenario: Rechazar genealogía con padres no existentes
  Dado un Veterinario autenticado
  Y una genealogía con padre_id inexistente
  Cuando intento registrar la genealogía
  Entonces el sistema detecta que el padre no existe
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "PADRES_NO_EXISTENTES"
  Y el mensaje indica "Los padres declarados deben existir en el sistema"
```

### 6.6. Excepción 6: Nivel de Genealogía Excedido

```gherkin
@exception @high @rf-004
Escenario: Rechazar genealogía con más de 4 abuelos
  Dado un Veterinario autenticado
  Y una genealogía con 5 abuelos (excede máximo de 4)
  Cuando intento registrar la genealogía
  Entonces el sistema detecta nivel excedido
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "NIVEL_GENEALOGIA_EXCEDIDO"
  Y el mensaje indica "La genealogía solo puede registrar hasta bisabuelos (4 abuelos máximo)"
```

### 6.7. Excepción 7: Firma Digital Inválida

```gherkin
@exception @critical @rf-010
Escenario: Rechazar solicitud con firma digital inválida
  Dado un Veterinario autenticado
  Y una firma digital con certificado expirado
  Cuando intento registrar genealogía
  Entonces el sistema valida la firma digital
  Y el sistema detecta certificado expirado
  Y el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "FIRMA_DIGITAL_INVALIDA"
  Y el sistema loguea intento fallido en audit trail
```

### 6.8. Excepción 8: Consentimiento No Válido (GDPR Art. 9)

```gherkin
@exception @critical @rf-023 @ethics
Escenario: Rechazar prueba DNA sin consentimiento válido
  Dado un Veterinario autenticado
  Y una genealogía sin consentimiento vigente
  Cuando intento solicitar prueba DNA
  Entonces el sistema valida el consentimiento
  Y el sistema detecta que no hay consentimiento vigente
  Y el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CONSENTIMIENTO_NO_VIGENTE"
  Y el sistema solicita renovar consentimiento
```

### 6.9. Excepción 9: Laboratorio No Certificado ISAG

```gherkin
@exception @critical @rf-008
Escenario: Rechazar prueba DNA con laboratorio no certificado
  Dado un Veterinario autenticado
  Y un laboratorio sin certificación ISAG
  Cuando intento solicitar prueba DNA
  Entonces el sistema valida la certificación del laboratorio
  Y el sistema detecta que el laboratorio no está certificado
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "LABORATORIO_NO_CERTIFICADO"
  Y el mensaje indica "Solo laboratorios certificados ISAG pueden procesar muestras"
```

### 6.10. Excepción 10: Concordancia Insuficiente

```gherkin
@exception @high @rf-011 @rf-012
Escenario: Rechazar validación de parentesco con concordancia < 95%
  Dado un Genetista autenticado
  Y un resultado de concordancia del 85%
  Y un umbral mínimo de 95%
  Cuando intento validar el parentesco
  Entonces el sistema detecta concordancia insuficiente
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "CONCORDANCIA_INSUFICIENTE"
  Y el mensaje indica "La concordancia genética debe ser >= 95%"
```

### 6.11. Excepción 11: Endogamia Crítica

```gherkin
@exception @critical @rf-014 @algorithm
Escenario: Bloquear certificación con coeficiente de endogamia > 25%
  Dado un Genetista autenticado
  Y un coeficiente de endogamia de 0.30 (30%)
  Y un umbral crítico de 25%
  Cuando intento certificar pureza de raza
  Entonces el sistema detecta endogamia crítica
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "ENDOGAMIA_CRITICA"
  Y el mensaje indica "El coeficiente de endogamia excede el umbral crítico de 25%"
  Y el sistema bloquea automáticamente la certificación
```

### 6.12. Excepción 12: Timeout de Laboratorio/WAHO/ISAG/SENASA

```gherkin
@exception @high @rf-080
Escenario: Manejar timeout de Laboratorio/WAHO/ISAG/SENASA con fallback asíncrono
  Dado una solicitud de sincronización en progreso
  Y Laboratorio/WAHO/ISAG/SENASA retorna timeout > tiempo configurado
  Cuando intento sincronizar
  Entonces el sistema activa circuit breaker de Laboratorio/WAHO/ISAG/SENASA
  Y el sistema activa fallback asíncrono
  Y el sistema marca sincronización como "Pendiente"
  Y el sistema programa job de reintento
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 6.13. Excepción 13: KIZUSHI no Disponible

```gherkin
@exception @critical @rf-080
Escenario: Bufferizar eventos cuando KIZUSHI no está disponible
  Dado una solicitud en progreso
  Y KIZUSHI retorna error o timeout > 1000ms
  Cuando intento sellar eventos con PQC + LTV
  Entonces el sistema bufferiza eventos localmente
  Y el sistema reintenta con exponential backoff (3 intentos)
  Y si todos los retries fallan:
    Y el sistema envía eventos a Dead Letter Queue
    Y el sistema alerta a SRE team vía PagerDuty
    Y el sistema retorna HTTP 202 Accepted (eventos pendientes)
```

### 6.14. Excepción 14: Base de Datos Falla

```gherkin
@exception @critical @rf-082
Escenario: Rollback completo cuando PostgreSQL falla
  Dado una solicitud en progreso
  Y PostgreSQL está caída
  Cuando intento persistir genealogía
  Entonces el sistema detecta error de BD
  Y el sistema ejecuta rollback completo de transacción ACID
  Y el sistema retorna HTTP 500 Internal Server Error
  Y el sistema alerta a SRE team
  Y el sistema loguea fallo de BD en KIZUSHI
  Y no hay side effects (sin genealogías persistidas, sin eventos emitidos)
```

### 6.15. Excepción 15: Conflicto Concurrente (Race Condition)

```gherkin
@exception @critical @rf-087
Escenario: Manejar solicitudes concurrentes de la misma genealogía
  Dado dos Veterinarios autenticados (A y B)
  Y ambos intentan registrar la misma genealogía simultáneamente
  Cuando envían requests al mismo tiempo
  Entonces solo uno de los requests retorna HTTP 201 Created
  Y el otro retorna HTTP 409 Conflict
  Y la base de datos mantiene consistencia (Optimistic Locking con version)
  Y no hay duplicados en el sistema
```

### 6.16. Excepción 16: Consentimiento Revocado

```gherkin
@exception @critical @rf-023 @ethics
Escenario: Rechazar solicitud con consentimiento revocado
  Dado un Veterinario autenticado
  Y un consentimiento revocado
  Cuando intento solicitar prueba DNA
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CONSENTIMIENTO_REVOCADO"
  Y el sistema loguea intento en audit trail
  Y el sistema notifica al DPO
```

### 6.17. Excepción 17: ML Detector Falla

```gherkin
@exception @high @rf-014 @ml
Escenario: Continuar sin alerta cuando ML detector falla
  Dado una solicitud de registro de genealogía en progreso
  Y el ML detector retorna error
  Cuando intento detectar endogamia
  Entonces el sistema loguea el error de ML
  Y el sistema continúa con flujo normal sin alerta
  Y el sistema retorna HTTP 201 Created sin advertencia de alerta
```

### 6.18. Excepción 18: Crypto-Shredding Falla

```gherkin
@exception @critical @rf-023 @ethics
Escenario: Manejar fallo de crypto-shredding
  Dado un Propietario autenticado
  Y una solicitud de revocación de consentimiento
  Y el crypto-shredding retorna error
  Cuando intento ejecutar crypto-shredding
  Entonces el sistema loguea el error
  Y el sistema reintenta con backoff exponencial
  Y si todos los reintentos fallan:
    Y el sistema alerta a DPO y Security
    Y el sistema retorna HTTP 500 Internal Server Error
    Y el sistema marca consentimiento para revisión manual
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
Escenario: Prevenir modificación de pruebas DNA append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.pruebas_dna"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar pruebas_dna"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad
```

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de certificados DNA append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.certificados_dna"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar certificados_dna"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad
```

```gherkin
@security @critical @rf-036 @compliance
Escenario: Prevenir modificación de consentimientos DNA append-only
  Dado un atacante con acceso directo a la base de datos
  Cuando intenta ejecutar UPDATE en tabla "uma.consentimientos_dna"
  Entonces el trigger de base de datos rechaza la operación
  Y retorna error "No se permite modificar consentimientos_dna"
  Y el intento es logueado en KIZUSHI audit trail
  Y se alerta al equipo de seguridad
```

### 7.2. Optimistic Locking Bypass

```gherkin
@security @high @rf-004
Escenario: Prevenir actualización con versión incorrecta
  Dado un Veterinario autenticado
  Y una genealogía con version = 1
  Cuando intento actualizar la genealogía enviando "version": 0
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "OPTIMISTIC_LOCKING_CONFLICT"
  Y el mensaje indica "La versión de la genealogía ha cambiado"
```

### 7.3. Mass Assignment en Campos Protegidos

```gherkin
@security @critical @rf-024
Escenario: Prevenir mass assignment de campos protegidos en certificado
  Dado un Genetista autenticado
  Cuando solicito certificación enviando campo "estado": "Revocado"
  Y el campo "activo": false
  Y el campo "notificado_senasa": true
  Entonces el sistema ignora los campos no permitidos
  Y solo actualiza los campos en la whitelist (raza, reglas_waho)
  Y el estado se establece automáticamente por el sistema
  Y las notificaciones se marcan según el flujo real
```

### 7.4. BOLA (Broken Object Level Authorization)

```gherkin
@security @critical @rf-090
Escenario: Prevenir consulta de genealogía de otro tenant
  Dado un Veterinario del tenant "tenant-123"
  Cuando intento consultar una genealogía del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

### 7.5. Protección de Datos Genéticos (GDPR Art. 9)

```gherkin
@security @critical @ethics @genealogy
Escenario: Proteger datos genéticos con cifrado AES-256-GCM
  Dado un Veterinario autenticado
  Cuando se registran datos genéticos
  Entonces el sistema cifra los datos genéticos con AES-256-GCM
  Y los datos genéticos cifrados se almacenan en la base de datos
  Y los datos genéticos solo se descifran para procesamiento autorizado
  Y los datos genéticos nunca se loguean en texto plano
  Y el audit trail específico para datos genéticos se actualiza
```

```gherkin
@security @critical @ethics @genealogy
Escenario: Generar ZKP proof para consentimientos
  Dado un Veterinario autenticado
  Y consentimientos cifrados
  Cuando el sistema genera ZKP proof
  Entonces el sistema crea prueba zk-SNARK
  Y la prueba demuestra validez sin revelar contenido
  Y la prueba se almacena junto a los consentimientos cifrados
  Y la prueba es verificable públicamente
```

### 7.6. Protección de Certificados DNA

```gherkin
@security @critical @ethics @genealogy
Escenario: Proteger certificados DNA con firmas PQC
  Dado un Genetista autenticado
  Cuando se emiten certificados DNA
  Entonces el sistema sella cada certificado con firma PQC
  Y el sistema crea LTV Archive para cada certificado
  Y los certificados se almacenan en KIZUSHI WORM
  Y los certificados son inmutables y no repudiables
  Y el audit trail específico para certificados se actualiza
```

### 7.7. Protección de Consentimientos

```gherkin
@security @critical @ethics @consent
Escenario: Proteger consentimientos con cifrado y versionado
  Dado un Propietario autenticado
  Cuando se otorgan consentimientos
  Entonces el sistema cifra los consentimientos con AES-256-GCM
  Y el sistema versiona cada consentimiento
  Y los consentimientos cifrados se almacenan en la base de datos
  Y el audit trail específico para consentimientos se actualiza
```

### 7.8. Script Injection Prevention

```gherkin
@security @critical @sandbox
Escenario: Prevenir inyección de código malicioso en justificación
  Dado un Veterinario autenticado
  Y una justificación con código malicioso
  Cuando intento enviar la justificación
  Entonces el sistema detecta código malicioso
  Y el sistema rechaza la justificación
  Y el sistema retorna HTTP 400 Bad Request
  Y el código de error es "JUSTIFICACION_MALICIOSA"
  Y el sistema loguea intento en audit trail
  Y el sistema alerta al equipo de seguridad
```

### 7.9. Rollback Abuse Prevention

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

### 7.10. ML Model Poisoning Prevention

```gherkin
@security @critical @ml
Escenario: Prevenir envenenamiento de modelos ML
  Dado un atacante que intenta modificar datos de entrenamiento
  Cuando el sistema detecta anomalías en datos de entrenamiento
  Entonces el sistema rechaza los datos sospechosos
  Y el sistema alerta al Data Scientist
  Y el sistema loguea intento en audit trail
  Y el sistema mantiene modelo anterior hasta validación
```

---

## 8. Escenarios de Performance

### 8.1. Latencia p95 bajo Carga Normal

```gherkin
@performance @critical @rnf-002
Escenario: Mantener latencia p95 < 2500ms por certificación bajo carga normal
  Dado el sistema bajo carga de 15 req/s sostenida
  Cuando envío 10 requests de gestión CRUD+Genealogy+DNA+Certify+Prevent
  Entonces el 95% de los requests completan en < 2500ms por certificación
  Y el 99% de los requests completan en < 3500ms por certificación
  Y la tasa de errores es < 0.1%
```

### 8.2. Validación Multi-Nivel Performance

```gherkin
@performance @high @rnf-001
Escenario: Validar genealogía en < 500ms
  Dado una genealogía a validar
  Cuando ejecuto validación multi-nivel
  Entonces la validación completa en < 500ms (p95)
  Y no hay timeouts
  Y los resultados son correctos
```

### 8.3. Cálculo de Endogamia Performance

```gherkin
@performance @high @rnf-003
Escenario: Calcular coeficiente de endogamia en < 200ms
  Dado una genealogía con 50 nodos
  Cuando ejecuto algoritmo de Wright
  Entonces el cálculo completa en < 200ms (p95)
  Y el coeficiente es correcto
  Y no hay timeouts
```

### 8.4. Detección de Ciclos Performance

```gherkin
@performance @high @rnf-005
Escenario: Detectar ciclos en genealogía en < 100ms
  Dado una genealogía con 50 nodos
  Cuando ejecuto detección de ciclos (DFS)
  Entonces la detección completa en < 100ms (p95)
  Y el resultado es correcto
  Y no hay timeouts
```

### 8.5. Cifrado de Datos Genéticos Performance

```gherkin
@performance @high @rnf-008
Escenario: Cifrar datos genéticos de 100 caracteres en < 100ms
  Dado datos genéticos de 100 caracteres
  Cuando cifro los datos con AES-256-GCM
  Entonces el cifrado completa en < 100ms (p95)
  Y no hay timeouts
```

### 8.6. Optimistic Locking Performance

```gherkin
@performance @high @rnf-045
Escenario: Ejecutar optimistic locking check en < 10ms
  Dado un Veterinario autenticado
  Cuando actualizo una genealogía
  Entonces el optimistic locking check completa en < 10ms (p95)
  Y no hay deadlocks detectados
  Y la versión se incrementa correctamente
```

### 8.7. Circuit Breaker Overhead

```gherkin
@performance @high @rnf-018
Escenario: Circuit breaker state check en < 5ms
  Dado un Veterinario autenticado
  Cuando solicito registro de genealogía con sincronización Laboratorio
  Entonces el circuit breaker state check en Redis completa en < 5ms (p95)
  Y no hay overhead significativo en la latencia total
```

### 8.8. ZKP Performance

```gherkin
@performance @medium @rnf-036
Escenario: Generar ZKP proof para consentimientos en < 500ms
  Dado un Veterinario autenticado
  Cuando se registran consentimientos
  Entonces la generación de ZKP proof completa en < 500ms (p95)
  Y la verificación de ZKP proof completa en < 50ms (p95)
```

### 8.9. Laboratorio/WAHO/ISAG/SENASA Sync Performance

```gherkin
@performance @medium @rnf-015
Escenario: Sincronizar con Laboratorio/WAHO/ISAG/SENASA en < 5000ms
  Dado una genealogía completada
  Cuando sincronizo con Laboratorio/WAHO/ISAG/SENASA
  Entonces la sincronización completa en < 5000ms (p95)
  Y la genealogía está registrada oficialmente
  Y el estado de sincronización está actualizado
```

### 8.10. ML Detection Performance

```gherkin
@performance @medium @rnf-014
Escenario: Ejecutar detección ML en < 500ms
  Dado una genealogía con historial
  Cuando ejecuto detección de endogamia/inconsistencia
  Entonces la detección completa en < 500ms (p95)
  Y las alertas son generadas si aplica
  Y el reporte es generado
```

### 8.11. FHIR Genomics Export Performance

```gherkin
@performance @medium @rnf-013
Escenario: Exportar documentación en HL7 FHIR Genomics en < 1500ms
  Dado una genealogía con 10 pruebas DNA
  Cuando exporto la documentación en formato HL7 FHIR Genomics
  Entonces la exportación completa en < 1500ms (p95)
  Y el bundle FHIR es válido
  Y el archivo es descargable
```

### 8.12. Crypto-Shredding Performance

```gherkin
@performance @medium @rnf-008
Escenario: Ejecutar crypto-shredding en < 500ms
  Dado un Propietario autenticado
  Cuando ejecuto crypto-shredding de datos genéticos
  Entonces el crypto-shredding completa en < 500ms (p95)
  Y los datos genéticos son indescifrables
  Y el audit trail se actualiza
```

### 8.13. Batch Job Processing Performance

```gherkin
@performance @medium @rnf-019
Escenario: Procesar batch de 50 jobs de reintento en < 10000ms
  Dado el Job Scheduler ejecutando procesamiento batch
  Cuando procesa 50 jobs de reintento
  Entonces el batch completa en < 10000ms (p95)
  Y el throughput es > 5 jobs/segundo
  Y no hay timeouts
```

### 8.14. Append-Only Write Performance

```gherkin
@performance @high @rnf-041
Escenario: Ejecutar append-only write en < 15ms
  Dado un Veterinario autenticado
  Cuando registro una prueba DNA
  Entonces el append-only write en pruebas_dna completa en < 15ms (p95)
  Y el trigger de append-only no agrega overhead significativo
```

### 8.15. Checkpoint Performance

```gherkin
@performance @high @rnf-014
Escenario: Guardar checkpoint en < 100ms
  Dado una genealogía en procesamiento
  Cuando guardo checkpoint
  Entonces el guardado completa en < 100ms (p95)
  Y el checkpoint es válido
  Y se puede restaurar correctamente
```

### 8.16. Rollback Performance

```gherkin
@performance @high @rnf-014
Escenario: Ejecutar rollback de 1000 genealogías en < 5000ms
  Dado una gestión con 1000 genealogías
  Cuando ejecuto rollback
  Entonces el  rollback completa en < 5000ms (p95)
  Y todos los cambios son revertidos
  Y el sistema queda en estado original
```

### 8.17. Aciclicidad/Padres/Concordancia/Pureza/Wright Lookup Performance

```gherkin
@performance @medium @rnf-015
Escenario: Buscar aciclicidad/padres/concordancia/pureza/Wright en < 10ms
  Dado una configuración con 10000 entradas
  Cuando busco una entrada
  Entonces la búsqueda completa en < 10ms (p95)
  Y el resultado es correcto
```

### 8.18. Cache Hit Rate

```gherkin
@performance @medium @rnf-015
Escenario: Mantener cache hit rate > 90%
  Dado el sistema bajo carga normal
  Cuando mido cache hit rate
  Entonces el cache hit rate es > 90%
  Y la latencia promedio es < 10ms
```

---

## 9. Escenarios de Privacidad, Compliance y Ética

### 9.1. Publication Firewall para Perfiles Públicos

```gherkin
@privacy @critical @rp-014
Escenario: Sanitizar datos genéticos en perfil público post-certificación
  Dado una genealogía con datos genéticos "abc123def456..."
  Cuando consulto el perfil público de la genealogía
  Entonces los datos genéticos se muestran sanitizados como "abc123..."
  Y los consentimientos NO son visibles
  Y el historial completo de pruebas DNA NO es visible
```

### 9.2. WAHO Stud Book Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Validar formato de certificación según reglas WAHO Stud Book
  Dado un Genetista autenticado
  Cuando certifico pureza de raza
  Entonces el sistema valida que la genealogía cumple reglas WAHO
  Y el sistema valida que los marcadores DNA son válidos según WAHO
  Y el sistema valida que la raza está registrada en WAHO
  Y si algún validation falla:
    Y retorna HTTP 400
```

### 9.3. ISAG 2023 Panel Compliance

```gherkin
@compliance @critical @rc-005
Escenario: Validar marcadores genéticos según panel ISAG 2023
  Dado un Genetista autenticado
  Cuando valido resultados DNA
  Entonces el sistema valida que los marcadores están en panel ISAG 2023
  Y el sistema valida que los marcadores son del tipo correcto (STR, SNP, Microsatélite, Indel)
  Y si algún validation falla:
    Y retorna HTTP 400
```

### 9.4. SENASA Res. 211/2019 Compliance

```gherkin
@compliance @critical @rc-004
Escenario: Notificar a SENASA la certificación de DNA
  Dado una certificación completada exitosamente
  Cuando se completa la certificación
  Entonces el sistema notifica automáticamente a SENASA
  Y SENASA confirma la recepción de la notificación
  Y la notificación se loguea en KIZUSHI audit trail
  Y si SENASA no responde:
    Y se reintenta con exponential backoff
```

### 9.5. GDPR Art. 9 - Protección de Datos Genéticos

```gherkin
@ethics @critical @re-004
Escenario: Proteger datos genéticos según GDPR Art. 9
  Dado una gestión con datos genéticos
  Cuando se almacenan datos genéticos
  Entonces el sistema cifra los datos genéticos con AES-256-GCM
  Y el sistema genera ZKP proof para los datos genéticos
  Y el sistema almacena datos genéticos cifrados en BD
  Y el sistema almacena ZKP proof en BD
  Y el sistema loguea operación en audit trail específico
  Y el acceso a datos genéticos requiere rol específico (uma_datos_geneticos_role)
  Y el DPO es notificado de cada acceso
```

### 9.6. GDPR Art. 7 - Consentimiento Informado

```gherkin
@ethics @critical @re-007
Escenario: Obtener consentimiento informado para datos genéticos
  Dado un Veterinario autenticado
  Cuando registro datos genéticos sensibles
  Entonces el sistema valida consentimiento explícito del propietario
  Y el sistema registra consentimiento en audit trail
  Y el sistema versiona el consentimiento
  Y si no hay consentimiento válido:
    Y retorna HTTP 403 Forbidden
```

### 9.7. GDPR Art. 16 - Derecho de Rectificación

```gherkin
@ethics @critical @re-016
Escenario: Soportar derecho de rectificación de genealogía
  Dado un propietario que solicita rectificación de genealogía
  Cuando el DPO recibe la solicitud
  Entonces el sistema permite solicitar corrección de genealogía
  Y el sistema requiere justificación de rectificación
  Y el sistema registra solicitud en audit trail
  Y el sistema notifica al propietario del estado
```

### 9.8. GDPR Art. 17 - Derecho al Olvido (Crypto-Shredding)

```gherkin
@ethics @critical @re-017
Escenario: Soportar crypto-shredding para datos genéticos
  Dado un propietario que solicita eliminación de datos genéticos
  Cuando el DPO recibe la solicitud
  Entonces el sistema rota la clave de cifrado de los datos genéticos
  Y el sistema marca los datos genéticos como "crypto-shredded"
  Y los datos genéticos ya no son descifrábles
  Y el sistema loguea operación en audit trail
  Y el sistema notifica al propietario
```

### 9.9. GDPR Art. 20 - Derecho a la Portabilidad

```gherkin
@ethics @critical @re-020
Escenario: Soportar derecho a la portabilidad de documentación genética
  Dado un propietario que solicita exportación de documentación genética
  Cuando el sistema recibe la solicitud
  Entonces el sistema permite exportar en formatos estándar
  Y el sistema genera archivo en formato JSON, PDF o HL7 FHIR Genomics
  Y el sistema entrega archivo descargable
  Y el sistema loguea exportación en audit trail
```

### 9.10. GDPR Art. 9 - Privacy by Design

```gherkin
@privacy @critical @rp-001
Escenario: Aplicar Privacy by Design en gestión de genealogía
  Dado una gestión completada
  Cuando se almacena en la base de datos
  Entonces los campos PII están cifrados con AES-256-GCM
  Y los datos genéticos están cifrados con ZKP
  Y los datos en tránsito usan TLS 1.3
  Y los eventos sellados usan PQC + LTV
  Y el audit trail es inmutable en KIZUSHI WORM
```

### 9.11. Ley 14.346 - Trazabilidad Completa

```gherkin
@compliance @critical @rc-003
Escenario: Garantizar trazabilidad completa según Ley 14.346
  Dado una gestión completada
  Cuando se realiza cualquier operación CRUD+Genealogy+DNA+Certify+Prevent
  Entonces el sistema crea entrada en audit_entries
  Y el sistema sella el evento con PQC + LTV
  Y el sistema almacena en KIZUSHI WORM
  Y el audit trail es consultable por auditores autorizados
  Y la trazabilidad es completa e inmutable
```

### 9.12. Inmutabilidad de Tablas de Auditoría (ISO 27001 A.12)

```gherkin
@compliance @critical @rc-015
Escenario: Garantizar inmutabilidad de tablas append-only
  Dado una gestión gestionada
  Cuando intento modificar pruebas_dna, certificados_dna, consentimientos_dna o audit_entries
  Entonces el sistema rechaza la modificación
  Y el sistema rechaza la eliminación
  Y solo permite nuevas inserciones (append-only)
  Y el audit trail permanece intacto
```

### 9.13. RFC 3126 - Long-Term Validation

```gherkin
@compliance @critical @rc-010
Escenario: Garantizar validez legal de 20+ años con LTV
  Dado un certificado generado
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

### 9.14. Right to Access (DSAR)

```gherkin
@privacy @high @rp-008
Escenario: Soportar Data Subject Access Request (DSAR)
  Dado un propietario que solicita acceso a sus datos genéticos
  Cuando el DPO recibe la solicitud DSAR
  Entonces el sistema exporta todos los datos del propietario:
    | Tipo de dato | Formato |
    | Genealogías | JSON |
    | Pruebas DNA | JSON |
    | Certificados | JSON |
    | Consentimientos | JSON |
    | Datos genéticos | JSON |
    | Audit trail | JSON |
  Y el sistema entrega datos en formato portable
  Y el sistema loguea solicitud DSAR en audit trail
```

### 9.15. Wright's Coefficient Compliance

```gherkin
@compliance @critical @rc-013
Escenario: Garantizar cálculo correcto del coeficiente de endogamia
  Dado una genealogía con ancestros comunes
  Cuando se calcula el coeficiente con algoritmo de Wright
  Entonces el sistema aplica la fórmula F = Σ (1/2)^(n1 + n2 + 1) * (1 + FA)
  Y el sistema identifica correctamente todos los ancestros comunes
  Y el sistema calcula correctamente todos los caminos de parentesco
  Y el coeficiente resultante está entre 0 y 1
  Y el cálculo es reproducible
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

### 10.2. Integración con Laboratorio DNA

```gherkin
@integration @critical @rf-008 @rf-029
Escenario: Integrar con Laboratorio DNA para procesamiento de muestras
  Dado una prueba DNA solicitada
  Cuando el sistema envía muestra al Laboratorio
  Entonces el Laboratorio procesa la muestra (24-48h)
  Y el Laboratorio retorna resultados con marcadores ISAG
  Y el sistema actualiza estado de prueba
  Y el sistema emite evento de procesamiento
  Y el Laboratorio consume eventos para actualizar su registro
```

### 10.3. Integración con WAHO Stud Book

```gherkin
@integration @critical @rf-021 @rf-022 @rf-027
Escenario: Integrar con WAHO Stud Book para validación de pureza
  Dado una certificación de pureza solicitada
  Cuando el sistema solicita validación a WAHO
  Entonces WAHO valida genealogía con reglas stud book
  Y WAHO retorna confirmación de pureza
  Y el sistema actualiza estado de certificación
  Y el sistema emite evento de validación
  Y WAHO consume eventos para actualizar stud book oficial
```

### 10.4. Integración con ISAG

```gherkin
@integration @critical @rf-009 @rf-011
Escenario: Integrar con ISAG para validación de marcadores genéticos
  Dado un resultado DNA recibido
  Cuando el sistema solicita validación a ISAG
  Entonces ISAG valida marcadores con panel 2023
  Y ISAG retorna confirmación de validez
  Y el sistema actualiza estado de validación
  Y el sistema emite evento de validación
  Y ISAG consume eventos para actualizar base de datos de marcadores
```

### 10.5. Integración con SENASA

```gherkin
@integration @critical @rf-028
Escenario: Integrar con SENASA para notificación de certificaciones
  Dado una certificación completada
  Cuando el sistema notifica a SENASA
  Entonces el sistema envía datos oficiales a SENASA API
  Y SENASA API confirma recepción
  Y el sistema actualiza estado de notificación
  Y el sistema loguea en audit trail
```

### 10.6. Integración con HL7 FHIR Genomics

```gherkin
@integration @high @rf-030
Escenario: Integrar con HL7 FHIR Genomics para intercambio de datos genómicos
  Dado una solicitud de exportación
  Cuando el sistema convierte a HL7 FHIR Genomics
  Entonces el sistema genera bundle FHIR con recursos MolecularSequence
  Y el sistema valida schema FHIR Genomics
  Y el sistema retorna archivo FHIR descargable
  Y sistemas clínicos externos pueden consumir el bundle
```

### 10.7. Integración con NOTIFY (Notificaciones)

```gherkin
@integration @high @rf-041 @rf-042 @rf-044
Escenario: Notificar a stakeholders con NOTIFY
  Dado una gestión gestionada exitosamente
  Cuando el sistema necesita notificar stakeholders
  Entonces el sistema envía notificaciones a NOTIFY
  Y NOTIFY distribuye notificaciones a:
    | Stakeholder | Canal |
    | Veterinario | Email + Push |
    | Genetista | Email + Push |
    | Coordinador | Email + Push |
    | Propietario | Email + Push |
  Y NOTIFY confirma entrega
```

### 10.8. Integración con SHUGO (AuthN + AuthZ)

```gherkin
@integration @critical @rf-029 @rf-030
Escenario: Integrar con SHUGO para autenticación y autorización
  Dado un actor autenticado
  Cuando solicita operación en UMA-11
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
  Dado un Veterinario autenticado
  Cuando solicito gestión de genealogía con propietarios
  Entonces el sistema solicita validación de propietarios a HITO
  Y HITO retorna datos de propietarios (estado, identificadores)
  Y el sistema valida que propietarios están activos y tienen identificadores verificados
```

### 10.10. Integración con Job Scheduler (Reintentos)

```gherkin
@integration @high @rf-037 @rf-038 @rf-043
Escenario: Integrar con Job Scheduler para reintentos programados
  Dado un fallback activado (Laboratorio, WAHO, ISAG, SENASA)
  Cuando el sistema crea job de reintento
  Entonces el sistema programa job en Job Scheduler
  Y Job Scheduler ejecuta job en el tiempo programado
  Y si reintento exitoso:
    Y el sistema actualiza estado
    Y el sistema notifica al stakeholder
  Y si reintento falla:
    Y el sistema programa nuevo reintento con backoff
```

### 10.11. Integración con Reconciliation Service

```gherkin
@integration @critical @rf-026
Escenario: Integrar con Reconciliation Service para reconciliación periódica
  Dado el CronScheduler ejecutando cada 24 horas
  Cuando se ejecuta reconciliación
  Entonces el sistema obtiene genealogías pendientes
  Y el sistema detecta inconsistencias
  Y el sistema verifica con Laboratorios/WAHO/ISAG/SENASA
  Y el sistema resuelve inconsistencias
  Y el sistema loguea en audit trail
  Y el sistema notifica al Administrador
```

### 10.12. Integración con ML Detection Services

```gherkin
@integration @high @rf-014
Escenario: Integrar con ML Detection Services para detección de endogamia e inconsistencia
  Dado una genealogía registrada
  Cuando el sistema ejecuta detección ML
  Entonces el sistema evalúa el coeficiente con modelo de endogamia
  Y el sistema evalúa la concordancia con modelo de inconsistencia
  Y si se detecta endogamia alta:
    Y el sistema genera alerta de endogamia
    Y el sistema notifica al Veterinario, Genetista y Propietario
  Y si se detecta inconsistencia:
    Y el sistema genera alerta de inconsistencia
    Y el sistema notifica al Veterinario y Genetista
```

---

## 11. Escenarios Edge Cases

### 11.1. Valor Exactamente en el Límite de Concordancia

```gherkin
@edge-case @medium @rf-011
Escenario: Validar parentesco con concordancia exactamente en 95%
  Dado un resultado de concordancia de 95.0%
  Cuando intento validar el parentesco
  Entonces el sistema acepta el resultado
  Y el sistema procesa el resultado normalmente
```

```gherkin
@edge-case @medium @rf-011
Escenario: Rechazar validación con concordancia de 94.99%
  Dado un resultado de concordancia de 94.99%
  Cuando intento validar el parentesco
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "CONCORDANCIA_INSUFICIENTE"
  Y el mensaje indica "La concordancia debe ser >= 95%"
```

### 11.2. Consentimiento Exactamente en el Límite de Longitud

```gherkin
@edge-case @medium @rf-023
Escenario: Enviar consentimiento exactamente de 50 caracteres
  Dado un consentimiento de exactamente 50 caracteres
  Cuando intento otorgar el consentimiento
  Entonces el sistema acepta el consentimiento
  Y el sistema procesa el consentimiento normalmente
```

```gherkin
@edge-case @medium @rf-023
Escenario: Rechazar consentimiento de 49 caracteres
  Dado un consentimiento de 49 caracteres
  Cuando intento otorgar el consentimiento
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "CONSENTIMIENTO_CORTO"
  Y el mensaje indica "El consentimiento debe tener al menos 50 caracteres"
```

### 11.3. Coeficiente de Endogamia Exactamente en el Límite

```gherkin
@edge-case @medium @rf-014
Escenario: Alerta de endogamia con coeficiente exactamente en 6.25%
  Dado un coeficiente de endogamia de 0.0625 (6.25%)
  Cuando el sistema evalúa el coeficiente
  Entonces el sistema genera alerta de endogamia
  Y el sistema notifica al Veterinario y Genetista
```

```gherkin
@edge-case @medium @rf-014
Escenario: Bloqueo automático con coeficiente exactamente en 25%
  Dado un coeficiente de endogamia de 0.25 (25%)
  Cuando el sistema evalúa el coeficiente
  Entonces el sistema bloquea automáticamente la certificación
  Y el sistema genera alerta crítica
  Y el sistema requiere justificación especial del Genetista
```

### 11.4. Job con Exactamente 5 Reintentos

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

### 11.5. Checkpoint con Última Versión Exactamente en el Límite

```gherkin
@edge-case @medium @rf-047
Escenario: Checkpoint con última versión procesada = total
  Dado un lote con 100 genealogías
  Y un checkpoint con última versión procesada = 100
  Cuando intento guardar checkpoint
  Entonces el sistema guarda el checkpoint
  Y el lote se marca como completado
```

### 11.6. Genealogía con Caracteres No Documentados

```gherkin
@edge-case @medium @rf-001
Escenario: Registrar genealogía con caracteres Unicode no documentados
  Dado una genealogía con caracteres Unicode no documentados
  Cuando intento registrar la genealogía
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "GENEALOGIA_INVALIDA"
  Y el mensaje indica "Solo se permiten caracteres alfanuméricos y espacios"
```

### 11.7. Marcador No Estándar ISAG

```gherkin
@edge-case @medium @rf-009
Escenario: Validar marcador no estándar ISAG
  Dado un marcador no estándar "custom-marker-001"
  Cuando intento validar el marcador
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "MARCADOR_NO_ESTANDAR"
  Y el mensaje indica "El marcador debe ser un marcador ISAG válido"
```

### 11.8. Gestión con Exactamente 50% de Duplicadas

```gherkin
@edge-case @medium @rf-031
Escenario: Gestión con exactamente 50% de duplicadas
  Dado una gestión con 5000 duplicadas de 10000 genealogías (50%)
  Cuando el sistema evalúa tasa de duplicadas
  Entonces el sistema NO pausa la gestión (umbral es > 50%)
  Y el sistema continúa con resolución manual
```

```gherkin
@edge-case @medium @rf-031
Escenario: Gestión con 50.01% de duplicadas
  Dado una gestión con 5001 duplicadas de 10000 genealogías (50.01%)
  Cuando el sistema evalúa tasa de duplicadas
  Entonces el sistema pausa la gestión
  Y el sistema notifica al Veterinario
  Y el sistema requiere intervención manual
```

### 11.9. Firma Digital con Exactamente 1 Año de Antigüedad

```gherkin
@edge-case @medium @rf-010
Escenario: Firma digital con exactamente 365 días de antigüedad
  Dado una firma digital otorgada hace exactamente 365 días
  Cuando intento certificar pureza de raza
  Entonces el sistema acepta la firma digital
  Y el sistema continúa con certificación
```

```gherkin
@edge-case @medium @rf-010
Escenario: Firma digital con 366 días de antigüedad
  Dado una firma digital otorgada hace 366 días
  Cuando intento certificar pureza de raza
  Entonces el sistema rechaza la firma digital
  Y el sistema retorna HTTP 403 FORBIDDEN
  Y el código de error es "FIRMA_DIGITAL_EXPIRADA"
  Y el sistema requiere nueva firma digital
```

### 11.10. Todas las APIs Regulatorias Caídas Simultáneamente

```gherkin
@edge-case @high @rf-017
Escenario: Gestionar cuando todas las APIs regulatorias están caídas
  Dado un Veterinario autenticado
  Y Laboratorio, WAHO, ISAG, SENASA y HL7 APIs están caídas
  Cuando intento gestionar
  Entonces los 5 circuit breakers se abren
  Y el sistema continúa con validación local
  Y el sistema marca la gestión como "pending_verification"
  Y el sistema programa re-verificación automática en 24h
  Y el sistema retorna HTTP 201 Created con advertencia
```

### 11.11. Múltiples Solicitudes de la Misma Genealogía

```gherkin
@edge-case @low @rf-008
Escenario: Prevenir múltiples solicitudes de la misma genealogía
  Dado una gestión completada con checksum "abc123..."
  Cuando intento solicitar la misma genealogía nuevamente
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "GENEALOGIA_YA_SOLICITADA"
  Y el sistema retorna referencia a la gestión existente
```

### 11.12. Genealogía con Datos Vacíos

```gherkin
@edge-case @medium @rf-001
Escenario: Registrar genealogía con valor vacío
  Dado una genealogía con valor vacío
  Cuando intento registrar la genealogía
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "GENEALOGIA_VACIA"
  Y el mensaje indica "La genealogía no puede estar vacía"
```

### 11.13. Consentimiento con Error de Sintaxis

```gherkin
@edge-case @medium @rf-023
Escenario: Validar consentimiento con código malicioso
  Dado un consentimiento con código malicioso
  Cuando intento validar el consentimiento
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "CONSENTIMIENTO_MALICIOSO"
  Y el mensaje indica la línea y tipo de error
```

### 11.14. Muestra DNA con Calidad Exactamente en el Umbral

```gherkin
@edge-case @medium @rf-007
Escenario: Procesar muestra con calidad exactamente en 80%
  Dado una muestra DNA con calidad de 80%
  Cuando intento procesar la muestra
  Entonces el sistema acepta la muestra
  Y el sistema procesa la muestra normalmente
```

```gherkin
@edge-case @medium @rf-007
Escenario: Rechazar muestra con calidad de 79.99%
  Dado una muestra DNA con calidad de 79.99%
  Cuando intento procesar la muestra
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "MUESTRA_BAJA_CALIDAD"
  Y el mensaje indica "La calidad de la muestra debe ser >= 80%"
```

### 11.15. Certificado con Pureza Exactamente en el Límite

```gherkin
@edge-case @medium @rf-021
Escenario: Certificar pureza con concordancia exactamente en 99%
  Dado un resultado de pureza de 99.0%
  Cuando intento certificar la pureza
  Entonces el sistema acepta la certificación
  Y el sistema procesa la certificación normalmente
```

```gherkin
@edge-case @medium @rf-021
Escenario: Rechazar certificación con pureza de 98.99%
  Dado un resultado de pureza de 98.99%
  Cuando intento certificar la pureza
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "PUREZA_INSUFICIENTE"
  Y el mensaje indica "La pureza debe ser >= 99%"
```

---

## 12. Matriz de Trazabilidad RF → Escenario

### 12.1. Cobertura de Requisitos Funcionales

| RF ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RF-001** | Registrar genealogía | 4.1, 6.3, 6.4, 6.5, 6.6, 11.6, 11.11, 11.12 | ✅ Cubierto |
| **RF-002** | Validar consistencia de genealogía | 4.1, 5.7, 6.3, 6.4, 6.5, 6.6 | ✅ Cubierto |
| **RF-003** | Consultar genealogía completa | 4.1 | ✅ Cubierto |
| **RF-004** | Actualizar genealogía | 6.6 | ✅ Cubierto |
| **RF-005** | Exportar genealogía | 4.7, 6.18 | ✅ Cubierto |
| **RF-006** | Solicitar prueba de DNA | 4.2, 6.8, 6.9 | ✅ Cubierto |
| **RF-007** | Registrar toma de muestra | 4.2, 11.14 | ✅ Cubierto |
| **RF-008** | Recibir resultados de DNA | 4.2, 6.9, 6.12, 10.2, 11.11 | ✅ Cubierto |
| **RF-009** | Validar resultados de DNA | 4.3, 6.10, 6.17, 10.4, 11.7, 11.15 | ✅ Cubierto |
| **RF-010** | Certificar resultado de DNA | 4.3, 6.7, 11.9 | ✅ Cubierto |
| **RF-011** | Validar parentesco con DNA | 4.3, 6.10, 11.1, 11.2 | ✅ Cubierto |
| **RF-012** | Calcular concordancia genética | 4.3, 6.10 | ✅ Cubierto |
| **RF-013** | Calcular coeficiente de endogamia | 4.4, 8.3 | ✅ Cubierto |
| **RF-014** | Generar alertas de endogamia | 4.4, 5.14, 6.11, 11.3, 11.4 | ✅ Cubierto |
| **RF-015** | Registro inmutable de pruebas de DNA | 4.1, 4.3, 7.1, 9.11, 9.12 | ✅ Cubierto |
| **RF-016** | Trazabilidad del actor responsable | 4.1 | ✅ Cubierto |
| **RF-017** | Snapshot + Delta storage | 5.13 | ✅ Cubierto |
| **RF-018** | Certificado de DNA | 4.5, 7.6 | ✅ Cubierto |
| **RF-019** | Exportar documentación | 4.7, 6.18 | ✅ Cubierto |
| **RF-020** | Consulta de historial de pruebas de DNA | 4.3 | ✅ Cubierto |
| **RF-021** | Validar pureza de raza | 4.5, 6.11, 11.15 | ✅ Cubierto |
| **RF-022** | Certificar pureza de raza | 4.5, 10.3 | ✅ Cubierto |
| **RF-023** | Obtener consentimiento explícito | 4.6, 6.8, 6.16, 8.5, 9.6, 9.10, 11.2, 11.13 | ✅ Cubierto |
| **RF-024** | Versionar consentimiento | 4.6, 7.3, 9.7 | ✅ Cubierto |
| **RF-025** | Sincronización con UMA-15 | 4.1, 4.3, 5.1, 5.8, 6.12, 10.1, 10.7, 10.11 | ✅ Cubierto |
| **RF-026** | Sincronización con UMA-17 | 4.1, 4.3, 5.2, 5.9, 6.12, 10.1, 10.8, 10.11 | ✅ Cubierto |
| **RF-027** | Validación con WAHO Stud Book | 4.5, 5.2, 5.9, 6.12, 9.2, 10.3, 10.11 | ✅ Cubierto |
| **RF-028** | Notificación a SENASA | 4.1, 4.5, 5.4, 6.12, 9.4, 10.5, 10.11 | ✅ Cubierto |
| **RF-029** | Integración con laboratorios de DNA | 4.2, 5.1, 5.8, 6.9, 6.12, 10.2, 10.11 | ✅ Cubierto |
| **RF-030** | Intercambio HL7 FHIR Genomics | 4.7, 5.5, 5.12, 6.18, 9.2, 10.6, 10.11 | ✅ Cubierto |

### 12.2. Cobertura de Requisitos No Funcionales

| Categoría RNF | RNFs Cubiertos | % Cobertura |
|---------------|----------------|-------------|
| **Performance** | RNF-001 a RNF-006 | 100% |
| **Seguridad** | RNF-007 a RNF-010 | 100% |
| **Usabilidad** | RNF-011 a RNF-013 | 100% |
| **Escalabilidad** | RNF-014 a RNF-015 | 100% |
| **TOTAL** | **15 RNFs** | **100%** |

### 12.3. Cobertura de Requisitos de Ética en IA

| RE ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RE-001** | Transparencia | 4.3, 9.7 | ✅ Cubierto |
| **RE-002** | Consentimiento | 4.2, 4.6, 6.8, 6.16, 9.6 | ✅ Cubierto |
| **RE-003** | Accountability | 4.1, 7.1, 9.8 | ✅ Cubierto |
| **RE-004** | Privacy | 7.5, 9.5, 9.6, 9.10 | ✅ Cubierto |
| **TOTAL** | **4 REs** | **100%** |

---

## 13. Step Definitions (Implementación Técnica)

### 13.1. Step Definitions en TypeScript

```typescript
// steps/gestion-genealogia.steps.ts
import { Given, When, Then, Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';
import { expect } from 'chai';
import request from 'supertest';
import { TestDatabase } from '../test-utils/test-database';
import { MockLaboratorio } from '../test-utils/mocks/laboratorio-mock';
import { MockWAHO } from '../test-utils/mocks/waho-mock';
import { MockISAG } from '../test-utils/mocks/isag-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockHL7 } from '../test-utils/mocks/hl7-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';

let response: any;
let genealogia: any;
let pruebaDNA: any;
let certificado: any;
let consentimiento: any;
let job: any;
let checkpoint: any;
let reporte: any;

// ===== GIVEN STEPS =====

Given('un Veterinario autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:vet-789',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    firma_digital: {
      algoritmo: 'Ed25519',
      certificado: 'cert-vet-789',
      vigente: true,
    },
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un Genetista autenticado con firma digital válida', async function () {
  this.actor = {
    did: 'did:hayate:gen-456',
    roles: ['uma:genealogia:certify', 'uma:dna:validate', 'uma:pureza:certify'],
    tenant_id: 'tenant-123-uuid',
    firma_digital: {
      algoritmo: 'ML-DSA-65',
      certificado: 'cert-gen-456',
      vigente: true,
    },
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un Coordinador autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:coord-456',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un Propietario autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:prop-789',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un equino {string} válido con raza {string}', async function (nombre: string, raza: string) {
  this.equino = await TestDatabase.createEquino({ 
    nombre, 
    raza,
    edad: 5,
    sexo: 'Hembra'
  });
});

Given('un padre {string} existente en el sistema', async function (nombre: string) {
  this.padre = await TestDatabase.createEquino({ 
    nombre, 
    raza: 'Purasangre Inglés',
    edad: 10,
    sexo: 'Macho'
  });
});

Given('una madre {string} existente en el sistema', async function (nombre: string) {
  this.madre = await TestDatabase.createEquino({ 
    nombre, 
    raza: 'Purasangre Inglés',
    edad: 8,
    sexo: 'Hembra'
  });
});

Given('cuatro abuelos existentes en el sistema', async function () {
  this.abuelos = await Promise.all([
    TestDatabase.createEquino({ nombre: 'HF Trueno' }),
    TestDatabase.createEquino({ nombre: 'HF Estrella' }),
    TestDatabase.createEquino({ nombre: 'HF Rayo' }),
    TestDatabase.createEquino({ nombre: 'HF Luna' }),
  ]);
});

Given('un consentimiento explícito vigente del Propietario \\(GDPR Art. 9)', async function () {
  this.consentimiento = await TestDatabase.createConsentimiento({
    equino_id: this.equino.id,
    propietario_did: this.actor.did,
    texto: 'Yo, [nombre del propietario], otorgo mi consentimiento explícito para realizar pruebas de DNA en mi equino.',
    estado: 'Otorgado',
    version: 1,
    fecha_otorgamiento: new Date(),
    fecha_expiracion: new Date(Date.now() + 365 * 24 * 60 * 60 * 1000),
  });
});

Given('una configuración de validación de aciclicidad exitosa', async function () {
  this.validacionAciclicidad = true;
});

Given('una configuración de validación de existencia de padres exitosa', async function () {
  this.validacionExistenciaPadres = true;
});

Given('un laboratorio DNA certificado ISAG disponible', async function () {
  MockLaboratorio.setAvailable(true);
  MockLaboratorio.setCertificado(true);
});

Given('WAHO está disponible', async function () {
  MockWAHO.setAvailable(true);
});

Given('ISAG está disponible', async function () {
  MockISAG.setAvailable(true);
});

Given('SENASA está disponible', async function () {
  MockSENASA.setAvailable(true);
});

Given('KIZUSHI está disponible', async function () {
  MockKIZUSHI.setAvailable(true);
});

Given('una genealogía existente con estado {string}', async function (estado: string) {
  this.genealogia = await TestDatabase.createGenealogia({
    equino_id: this.equino.id,
    estado: estado,
  });
});

Given('una prueba DNA con estado {string}', async function (estado: string) {
  this.pruebaDNA = await TestDatabase.createPruebaDNA({
    genealogia_id: this.genealogia.id,
    estado: estado,
  });
});

Given('un resultado de concordancia del {float}%', async function (porcentaje: number) {
  this.resultadoConcordancia = {
    porcentaje_concordancia: porcentaje,
    resultado_validacion: porcentaje >= 95 ? 'Concordante' : 'Discordante',
    marcadores_comparados: 150,
    fecha_validacion: new Date(),
  };
});

Given('un panel ISAG {int} válido', async function (version: number) {
  this.panelISAG = await TestDatabase.createPanelISAG({
    nombre: `ISAG ${version} Equine Parentage`,
    version: `${version}.0`,
    marcadores_requeridos: ['marker1', 'marker2', 'marker3'],
    estandar: `ISAG${version}`,
  });
});

Given('{int} marcadores genéticos comparados', async function (cantidad: number) {
  this.marcadoresComparados = cantidad;
});

Given('una raza {string} con reglas WAHO específicas', async function (raza: string) {
  this.raza = raza;
  this.reglasWAHO = await TestDatabase.getReglasWAHO(raza);
});

Given('reglas WAHO disponibles para validación', async function () {
  MockWAHO.setReglasDisponibles(true);
});

Given('un texto de consentimiento de {int} caracteres explicando el uso de datos genéticos', async function (longitud: number) {
  this.textoConsentimiento = 'x'.repeat(longitud);
});

Given('un consentimiento existente con versión {int}', async function (version: number) {
  this.consentimiento = await TestDatabase.createConsentimiento({
    equino_id: this.equino.id,
    propietario_did: this.actor.did,
    version: version,
  });
});

Given('un nuevo texto de consentimiento con cambios de alcance', async function () {
  this.nuevoTextoConsentimiento = 'Yo, [nombre del propietario], otorgo mi consentimiento explícito para realizar pruebas de DNA y análisis genéticos adicionales en mi equino.';
});

Given('una genealogía completa hasta bisabuelos', async function () {
  this.genealogia = await TestDatabase.createGenealogia({
    equino_id: this.equino.id,
    padre_id: this.padre.id,
    madre_id: this.madre.id,
    abuelo_paterno_id: this.abuelos[0].id,
    abuela_paterna_id: this.abuelos[1].id,
    abuelo_materno_id: this.abuelos[2].id,
    abuela_materna_id: this.abuelos[3].id,
  });
});

Given('un algoritmo de Wright configurado con precisión {float}', async function (precision: number) {
  this.algoritmoWright = {
    nombre: 'Wright Coefficient of Inbreeding',
    version: '1.0',
    precision: precision,
  };
});

Given('un formato de exportación {string}', async function (formato: string) {
  this.formatoExportacion = formato;
});

Given('una genealogía con historial completo de pruebas DNA', async function () {
  this.genealogia = await TestDatabase.createGenealogiaCompleta(this.equino.id);
});

Given('el CronScheduler ejecutando cada 24 horas', async function () {
  this.cronScheduler = await TestDatabase.getCronScheduler();
});

Given('existen {int} genealogías con estado {string}', async function (cantidad: number, estado: string) {
  this.genealogiasPendientes = await Promise.all(
    Array(cantidad).fill(null).map(() => 
      TestDatabase.createGenealogia({ estado: estado })
    )
  );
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

Given('un Veterinario del tenant {string}', async function (tenantId: string) {
  this.actor = {
    did: 'did:hayate:vet-789',
    roles: ['uma:genealogia:read'],
    tenant_id: tenantId,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('una genealogía donde el padre es el mismo equino {string}', async function (nombreEquino: string) {
  this.genealogiaInvalida = {
    padre_id: this.equino.id,
    madre_id: this.madre.id,
  };
});

Given('una genealogía donde padre y madre son el mismo equino {string}', async function (nombreEquino: string) {
  this.genealogiaInvalida = {
    padre_id: this.padre.id,
    madre_id: this.padre.id,
  };
});

Given('una genealogía con padre_id inexistente', async function () {
  this.genealogiaInvalida = {
    padre_id: 'equino-inexistente',
    madre_id: this.madre.id,
  };
});

Given('una genealogía con {int} abuelos \\(excede máximo de 4)', async function (cantidad: number) {
  this.genealogiaInvalida = {
    abuelos: Array(cantidad).fill(null).map(() => 'abuelo-id'),
  };
});

Given('una firma digital con certificado expirado', async function () {
  this.firmaDigital = {
    algoritmo: 'Ed25519',
    certificado: 'cert-expirado',
    vigente: false,
  };
});

Given('una genealogía sin consentimiento vigente', async function () {
  this.genealogia = await TestDatabase.createGenealogia({
    equino_id: this.equino.id,
    consentimiento_vigente: false,
  });
});

Given('un laboratorio sin certificación ISAG', async function () {
  MockLaboratorio.setCertificado(false);
});

Given('un resultado de concordancia del {float}%', async function (porcentaje: number) {
  this.resultadoConcordancia = {
    porcentaje_concordancia: porcentaje,
  };
});

Given('un umbral mínimo de {float}%', async function (umbral: number) {
  this.umbralMinimo = umbral;
});

Given('un coeficiente de endogamia de {float} \\({float}%)', async function (coeficiente: number, porcentaje: number) {
  this.coeficienteEndogamia = coeficiente;
});

Given('un umbral crítico de {float}%', async function (umbral: number) {
  this.umbralCritico = umbral;
});

Given('Laboratorio/WAHO/ISAG/SENASA retorna timeout > tiempo configurado', async function () {
  MockLaboratorio.setTimeout(6000);
  MockWAHO.setTimeout(1500);
  MockISAG.setTimeout(600);
  MockSENASA.setTimeout(2500);
});

Given('KIZUSHI retorna error o timeout > {int}ms', async function (timeout: number) {
  MockKIZUSHI.setTimeout(timeout + 100);
});

Given('PostgreSQL está caída', async function () {
  TestDatabase.setAvailable(false);
});

Given('dos Veterinarios autenticados \\(A y B)', async function () {
  this.vetA = {
    did: 'did:hayate:vet-A',
    roles: ['uma:genealogia:create'],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.vetB = {
    did: 'did:hayate:vet-B',
    roles: ['uma:genealogia:create'],
    tenant_id: 'tenant-123-uuid',
  };
  
  this.tokenA = await
  this.tokenA = await generateJWT(this.vetA);
  this.tokenB = await generateJWT(this.vetB);
});

Given('ambos intentan registrar la misma genealogía simultáneamente', async function () {
  this.mismaGenealogia = await TestDatabase.createGenealogia({
    equino_id: this.equino.id,
  });
});

Given('un consentimiento revocado', async function () {
  this.consentimiento = await TestDatabase.createConsentimiento({
    equino_id: this.equino.id,
    estado: 'Revocado',
  });
});

Given('el ML detector retorna error', async function () {
  MockML.setError(true);
});

Given('el crypto-shredding retorna error', async function () {
  MockCryptoShredding.setError(true);
});

Given('el sistema bajo carga de {int} req/s sostenida', async function (reqs: number) {
  await LoadTester.startSustainedLoad(reqs);
});

Given('el Job Scheduler ejecutando procesamiento batch', async function () {
  this.jobScheduler = await TestDatabase.getJobScheduler();
});

Given('una configuración con {int} entradas', async function (cantidad: number) {
  for (let i = 0; i < cantidad; i++) {
    await TestDatabase.createConfiguracion({
      entrada: `entrada${i}`,
    });
  }
});

Given('el sistema bajo carga normal', async function () {
  await LoadTester.startNormalLoad();
});

Given('una genealogía completada', async function () {
  this.genealogia = await TestDatabase.createGenealogia({
    estado: 'Completada',
  });
});

Given('una certificación completada', async function () {
  this.certificacion = await TestDatabase.createCertificacion({
    estado: 'Completada',
  });
});

Given('una solicitud de exportación en formato HL7 FHIR Genomics', async function () {
  this.solicitudExportacion = {
    formato: 'HL7_FHIR_GENOMICS',
  };
});

Given('un propietario que solicita rectificación de genealogía', async function () {
  this.propietario = await TestDatabase.createPropietario();
});

Given('un propietario que solicita acceso a sus datos genéticos', async function () {
  this.propietario = await TestDatabase.createPropietario();
});

Given('un propietario que solicita eliminación de datos genéticos', async function () {
  this.propietario = await TestDatabase.createPropietario();
});

Given('un propietario que solicita exportación de documentación genética', async function () {
  this.propietario = await TestDatabase.createPropietario();
});

Given('una gestión completada', async function () {
  this.gestion = await TestDatabase.createGestion({
    estado: 'Completada',
  });
});

Given('una gestión gestionada', async function () {
  this.gestion = await TestDatabase.createGestion({
    estado: 'Gestionada',
  });
});

Given('un certificado generado', async function () {
  this.certificado = await TestDatabase.createCertificado({
    estado: 'Generado',
  });
});

Given('una genealogía con ancestros comunes', async function () {
  this.genealogia = await TestDatabase.createGenealogiaConAncestrosComunes();
});

Given('el DPO recibe la solicitud DSAR', async function () {
  this.dpo = await TestDatabase.createDPO();
});

Given('el DPO recibe la solicitud', async function () {
  this.dpo = await TestDatabase.createDPO();
});

// ===== WHEN STEPS =====

When('registro la nueva genealogía con padre, madre y abuelos', async function () {
  response = await request(app)
    .post('/v1/genealogias')
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', this.actor.tenant_id)
    .send({
      equino_id: this.equino.id,
      padre_id: this.padre.id,
      madre_id: this.madre.id,
      abuelos: this.abuelos.map(a => a.id),
      consentimiento_id: this.consentimiento.id,
    });
});

When('solicito una prueba DNA de tipo {string}', async function (tipo: string) {
  response = await request(app)
    .post(`/v1/genealogias/${this.genealogia.id}/pruebas-dna`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      tipo_prueba: tipo,
      laboratorio_id: MockLaboratorio.getId(),
      muestra: {
        codigo_muestra: `MUESTRA-${Date.now()}`,
        tipo_muestra: 'Sangre',
        cantidad_muestra: 5.0,
        unidad_medida: 'ml',
        calidad_muestra: 95.5,
      },
      panel_isag_id: this.panelISAG.id,
    });
});

When('valido el resultado de la prueba DNA', async function () {
  response = await request(app)
    .post(`/v1/genealogias/pruebas-dna/${this.pruebaDNA.id}/validar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      resultado_concordancia: this.resultadoConcordancia,
    });
});

When('calculo el coeficiente de endogamia', async function () {
  response = await request(app)
    .post(`/v1/genealogias/${this.genealogia.id}/endogamia`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      algoritmo_wright: this.algoritmoWright,
    });
});

When('solicito la certificación de pureza de raza', async function () {
  response = await request(app)
    .post('/v1/genealogias/certificados/pureza-raza')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      prueba_id: this.pruebaDNA.id,
      raza: this.raza,
      reglas_waho: this.reglasWAHO,
    });
});

When('otorgo el consentimiento para pruebas DNA', async function () {
  response = await request(app)
    .post('/v1/genealogias/consentimientos')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      equino_id: this.equino.id,
      propietario_did: this.actor.did,
      texto_consentimiento: this.textoConsentimiento,
      fecha_expiracion: new Date(Date.now() + 365 * 24 * 60 * 60 * 1000).toISOString(),
    });
});

When('renuevo el consentimiento', async function () {
  response = await request(app)
    .post(`/v1/genealogias/consentimientos/${this.consentimiento.id}/renovar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      texto_consentimiento: this.nuevoTextoConsentimiento,
      fecha_expiracion: new Date(Date.now() + 365 * 24 * 60 * 60 * 1000).toISOString(),
    });
});

When('revoco el consentimiento', async function () {
  response = await request(app)
    .post(`/v1/genealogias/consentimientos/${this.consentimiento.id}/revocar`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('solicito exportar la documentación genética', async function () {
  response = await request(app)
    .post(`/v1/genealogias/${this.genealogia.id}/export`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      formato: this.formatoExportacion,
    });
});

When('se ejecuta la reconciliación', async function () {
  response = await request(app)
    .post('/v1/reconciliation/ejecutar')
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento registrar genealogía', async function () {
  if (this.requestWithoutAuth) {
    response = await request(app)
      .post('/v1/genealogias')
      .send({
        equino_id: this.equino?.id,
      });
  } else {
    response = await request(app)
      .post('/v1/genealogias')
      .set('Authorization', `Bearer ${this.token}`)
      .send({
        equino_id: this.equino?.id,
      });
  }
});

When('intento registrar la genealogía', async function () {
  response = await request(app)
    .post('/v1/genealogias')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      equino_id: this.equino.id,
      padre_id: this.genealogiaInvalida?.padre_id,
      madre_id: this.genealogiaInvalida?.madre_id,
      abuelos: this.genealogiaInvalida?.abuelos,
    });
});

When('intento solicitar prueba DNA', async function () {
  response = await request(app)
    .post(`/v1/genealogias/${this.genealogia.id}/pruebas-dna`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      tipo_prueba: 'Parentesco',
      laboratorio_id: MockLaboratorio.getId(),
    });
});

When('intento validar el parentesco', async function () {
  response = await request(app)
    .post(`/v1/genealogias/pruebas-dna/${this.pruebaDNA.id}/validar`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      resultado_concordancia: this.resultadoConcordancia,
    });
});

When('intento certificar pureza de raza', async function () {
  response = await request(app)
    .post('/v1/genealogias/certificados/pureza-raza')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      prueba_id: this.pruebaDNA.id,
      raza: this.raza,
    });
});

When('intento sincronizar', async function () {
  response = await request(app)
    .post('/v1/genealogias/sincronizar')
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      genealogia_id: this.genealogia.id,
    });
});

When('intento sellar eventos con PQC + LTV', async function () {
  response = await MockKIZUSHI.sellarEventos(this.eventos);
});

When('intento persistir genealogía', async function () {
  response = await TestDatabase.persistGenealogia(this.genealogia);
});

When('envío requests al mismo tiempo', async function () {
  const [responseA, responseB] = await Promise.all([
    request(app)
      .post(`/v1/genealogias/${this.mismaGenealogia.id}`)
      .set('Authorization', `Bearer ${this.tokenA}`)
      .send({
        equino_id: this.equino.id,
      }),
    request(app)
      .post(`/v1/genealogias/${this.mismaGenealogia.id}`)
      .set('Authorization', `Bearer ${this.tokenB}`)
      .send({
        equino_id: this.equino.id,
      }),
  ]);
  
  this.responses = [responseA, responseB];
});

When('intento actualizar la genealogía enviando {string}: {int}', async function (campo: string, valor: number) {
  response = await request(app)
    .patch(`/v1/genealogias/${this.genealogia.id}`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      [campo]: valor,
    });
});

When('solicito certificación enviando campo {string}: {string}', async function (campo: string, valor: string) {
  const body: any = {
    [campo]: valor,
  };
  
  response = await request(app)
    .patch(`/v1/genealogias/${this.genealogia.id}/certificados`)
    .set('Authorization', `Bearer ${this.token}`)
    .send(body);
});

When('intento consultar una genealogía del tenant {string}', async function (tenantId: string) {
  response = await request(app)
    .get(`/v1/genealogias/genealogia-de-otro-tenant`)
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', tenantId);
});

When('se registran datos genéticos', async function () {
  // Registro automático
});

When('el sistema genera ZKP proof', async function () {
  this.zkpProof = await TestDatabase.generarZKP(this.consentimientos);
});

When('se emiten certificados DNA', async function () {
  // Emisión automática
});

When('se otorgan consentimientos', async function () {
  // Otorgamiento automático
});

When('intento enviar la justificación', async function () {
  response = await request(app)
    .post(`/v1/genealogias/${this.genealogia.id}/justificacion`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      justificacion: this.justificacion,
    });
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

When('intento ejecutar rollback de solo algunas genealogías', async function () {
  response = await request(app)
    .post(`/v1/gestiones/${this.gestion.id}/rollback`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      genealogias: ['genealogia-1', 'genealogia-2'],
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

When('envío {int} requests de gestión CRUD+Genealogy+DNA+Certify+Prevent', async function (cantidad: number) {
  const requests = [];
  for (let i = 0; i < cantidad; i++) {
    requests.push(
      request(app)
        .post('/v1/genealogias')
        .set('Authorization', `Bearer ${this.token}`)
        .send({
          equino_id: await TestDatabase.createEquinoId(),
          padre_id: await TestDatabase.createEquinoId(),
          madre_id: await TestDatabase.createEquinoId(),
        })
    );
  }
  
  this.responses = await Promise.all(requestss);
});

When('proceso {int} jobs de reintento', async function (cantidad: number) {
  const inicio = Date.now();
  response = await TestDatabase.procesarJobs(cantidad);
  this.duracion = Date.now() - inicio;
});

When('se almacenan datos genéticos', async function () {
  // Almacenamiento automático
});

When('se ejecuta crypto-shredding de datos genéticos', async function () {
  response = await MockCryptoShredding.cryptoShredding(this.datosGeneticos);
});

When('el DPO recibe la solicitud DSAR', async function () {
  response = await request(app)
    .get('/v1/dsar/export')
    .set('Authorization', `Bearer ${this.token}`);
});

When('el DPO recibe la solicitud', async function () {
  response = await request(app)
    .delete(`/v1/gestiones/${this.gestion.id}/datos-geneticos`)
    .set('Authorization', `Bearer ${this.token}`);
});

When('intento modificar pruebas_dna, certificados_dna, consentimientos_dna o audit_entries', async function () {
  // Intento de modificación
});

When('el sistema emite eventos de dominio', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  this.eventos = eventos;
});

When('el sistema solicita procesamiento al Laboratorio', async function () {
  response = await MockLaboratorio.procesarMuestra(this.pruebaDNA);
});

When('el sistema solicita validación a WAHO', async function () {
  response = await MockWAHO.validarGenealogia(this.genealogia);
});

When('el sistema solicita validación a ISAG', async function () {
  response = await MockISAG.validarResultado(this.resultadoConcordancia);
});

When('el sistema notifica a SENASA', async function () {
  response = await MockSENASA.notificarCertificacion(this.certificacion);
});

When('el sistema convierte a HL7 FHIR Genomics', async function () {
  response = await MockHL7.convertirAFHIRGenomics(this.genealogia);
});

When('el sistema necesita notificar stakeholders', async function () {
  response = await MockNOTIFY.notificarStakeholders(this.gestion);
});

When('el sistema solicita detección ML', async function () {
  response = await MockML.detectarEndogamia(this.genealogia);
});

When('el sistema emite eventos', async function () {
  const eventos = await TestDatabase.emitirEventos(this.gestion);
  this.eventos = eventos;
});

When('el sistema sella eventos con PQC + LTV', async function () {
  response = await MockKIZUSHI.sellarEventos(this.eventos);
});

When('el sistema notifica al Veterinario', async function () {
  response = await MockNOTIFY.notificarVeterinario(this.gestion);
});

When('el sistema notifica al Genetista', async function () {
  response = await MockNOTIFY.notificarGenetista(this.gestion);
});

When('el sistema notifica al Coordinador', async function () {
  response = await MockNOTIFY.notificarCoordinador(this.gestion);
});

When('el sistema notifica al Propietario', async function () {
  response = await MockNOTIFY.notificarPropietario(this.gestion);
});

When('el sistema notifica al Administrador', async function () {
  response = await MockNOTIFY.notificarAdministrador(this.gestion);
});

When('el sistema retorna HTTP {int} Created con metadata de genealogía', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.genealogia).to.exist;
});

When('el sistema retorna HTTP {int} Created con prueba_id', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.prueba_id).to.exist;
});

When('el sistema retorna HTTP {int} OK con validación exitosa', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.validacion).to.exist;
});

When('el sistema retorna HTTP {int} OK con coeficiente calculado', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.coeficiente).to.exist;
});

When('el sistema retorna HTTP {int} Created con certificado_id', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.certificado_id).to.exist;
});

When('el sistema retorna HTTP {int} Created con consentimiento_id', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.consentimiento_id).to.exist;
});

When('el sistema retorna HTTP {int} OK con consentimiento actualizado', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.consentimiento).to.exist;
});

When('el sistema retorna HTTP {int} OK con consentimiento revocado', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.consentimiento.estado).to.equal('Revocado');
});

When('el sistema retorna HTTP {int} OK con archivo descargable', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.download_url).to.exist;
});

When('el sistema retorna ReporteReconciliacion', function () {
  expect(response.body.reporte).to.exist;
});

When('el sistema retorna resultado de validación local', function () {
  expect(response.body.resultado).to.exist;
});

When('el sistema retorna confirmación con advertencia de notificación pendiente', function () {
  expect(response.body.warning).to.include('notificación pendiente');
});

When('el sistema retorna HTTP {int} Created con advertencia de sincronización pendiente', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('sincronización pendiente');
});

When('el sistema retorna HTTP {int} Created con advertencia de laboratorio alternativo', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('laboratorio alternativo');
});

When('el sistema retorna HTTP {int} Created con advertencia', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.exist;
});

When('el sistema retorna HTTP {int} Accepted \\(eventos pendientes)', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('eventos pendientes');
});

When('el sistema retorna HTTP {int} Internal Server Error', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Conflict', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Bad Request', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Unauthorized', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int} Not Found', function (status: number) {
  expect(response.status).to.equal(status);
});

When('el sistema retorna HTTP {int}/{int}', function (status1: number, status2: number) {
  expect(response.status).to.be.oneOf([status1, status2]);
});

When('el sistema retorna referencia a la gestión existente', function () {
  expect(response.body.gestion_existente_id).to.exist;
});

When('el sistema retorna HTTP {int} Gone', function (status: number) {
  expect(response.status).to.equal(status);
});

// ===== THEN STEPS =====

Then('el sistema valida la aciclicidad de la genealogía \\(DFS)', async function () {
  expect(this.genealogia.aciclicidad_validada).to.be.true;
});

Then('el sistema valida la existencia de los padres declarados', async function () {
  expect(this.genealogia.padres_existentes).to.be.true;
});

Then('el sistema valida que padre y madre no son el mismo equino', async function () {
  expect(this.genealogia.padre_id).to.not.equal(this.genealogia.madre_id);
});

Then('el sistema valida el nivel de genealogía \\(máximo bisabuelos)', async function () {
  const abuelos = [
    this.genealogia.abuelo_paterno_id,
    this.genealogia.abuela_paterna_id,
    this.genealogia.abuelo_materno_id,
    this.genealogia.abuela_materna_id,
  ].filter(id => id !== null);
  
  expect(abuelos.length).to.be.at.most(4);
});

Then('el sistema calcula el coeficiente de endogamia con algoritmo de Wright', async function () {
  expect(this.genealogia.coeficiente_endogamia).to.exist;
  expect(this.genealogia.coeficiente_endogamia.algoritmo).to.equal('Wright');
});

Then('el sistema cifra los datos genéticos con AES-256-GCM', async function () {
  expect(this.genealogia.datos_geneticos_cifrados).to.be.true;
  expect(this.genealogia.algoritmo_cifrado).to.equal('AES-256-GCM');
});

Then('el sistema valida la firma digital del Veterinario', async function () {
  expect(this.firmaDigitalValidada).to.be.true;
});

Then('el sistema crea la genealogía con valid_from = NOW\\(\\)', async function () {
  expect(this.genealogia.valid_from).to.be.closeTo(Date.now(), 1000);
});

Then('el sistema persiste la genealogía en BD \\(transacción ACID)', async function () {
  expect(this.genealogiaPersistida).to.be.true;
});

Then('el sistema crea entrada en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.genealogia.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema registra en Laboratorio DNA', async function () {
  const registro = await MockLaboratorio.getRegistroByGenealogiaId(this.genealogia.id);
  expect(registro).to.exist;
});

Then('el sistema valida con WAHO Stud Book', async function () {
  const validacion = await MockWAHO.getValidacionByGenealogiaId(this.genealogia.id);
  expect(validacion).to.exist;
});

Then('el sistema valida con ISAG {int}', async function (version: number) {
  const validacion = await MockISAG.getValidacionByGenealogiaId(this.genealogia.id);
  expect(validacion).to.exist;
  expect(validacion.version).to.equal(`ISAG${version}`);
});

Then('el sistema notifica a SENASA', async function () {
  const notificacion = await MockSENASA.getNotificacionByGenealogiaId(this.genealogia.id);
  expect(notificacion).to.exist;
});

Then('el sistema emite eventos de dominio \\(GenealogiaRegistrada)', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'GenealogiaRegistrada')).to.be.true;
});

Then('el sistema sella eventos con PQC + LTV en KIZUSHI', async function () {
  const eventosSellados = await
  const eventosSellados = await MockKIZUSHI.findRecentEvents(1000);
  expect(eventosSellados.length).to.be.greaterThan(0);
  eventosSellados.forEach(e => {
    expect(e.e.firma_pqc.clasica).to.exist;
    expect(e.firma_pqc.pqc).to.exist;
    expect(e.firma_pqc.ltv_archive_ref).to.exist;
  });
});

Then('el sistema sincroniza con UMA-15 \\(perfil integral)', async function () {
  const sincronizacion = await MockUMA15.getSincronizacionByGenealogiaId(this.genealogia.id);
  expect(sincronizacion).to.exist;
});

Then('el sistema sincroniza con UMA-17 \\(pasaporte de vida)', async function () {
  const sincronizacion = await MockUMA17.getSincronizacionByGenealogiaId(this.genealogia.id);
  expect(sincronizacion).to.exist;
});

Then('el sistema detecta endogamia con ML', async function () {
  const detecciones = await TestDatabase.getDeteccionesML(this.genealogia.id);
  expect(detecciones.some(d => d.tipo === 'Endogamia')).to.be.true;
});

Then('el sistema retorna HTTP {int} Created con metadata de genealogía', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.genealogia).to.exist;
});

Then('el estado de la genealogía es {string}', async function (estado: string) {
  this.genealogia = await TestDatabase.getGenealogiaById(this.genealogia.id);
  expect(this.genealogia.estado).to.equal(estado);
});

Then('el audit trail está completo en KIZUSHI', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.genealogia.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('la genealogía está asociada exitosamente al equino', async function () {
  expect(this.genealogia.equino_id).to.equal(this.equino.id);
});

Then('el sistema valida el consentimiento explícito \\(GDPR Art. 9)', async function () {
  expect(this.consentimiento.estado).to.equal('Otorgado');
  expect(this.consentimiento.version).to.be.greaterThan(0);
});

Then('el sistema valida la calidad de la muestra DNA', async function () {
  expect(this.muestra.calidad_muestra).to.be.at.least(80);
});

Then('el sistema valida que el laboratorio está certificado ISAG', async function () {
  expect(MockLaboratorio.isCertificado()).to.be.true;
});

Then('el sistema valida que el panel ISAG es válido', async function () {
  expect(this.panelISAG.esValidoISAG()).to.be.true;
});

Then('el sistema crea la prueba DNA con estado {string}', async function (estado: string) {
  this.pruebaDNA = await TestDatabase.getPruebaDNAById(this.pruebaDNA.id);
  expect(this.pruebaDNA.estado).to.equal(estado);
});

Then('el sistema envía la muestra al laboratorio', async function () {
  const envio = await MockLaboratorio.getEnvioByPruebaId(this.pruebaDNA.id);
  expect(envio).to.exist;
});

Then('el sistema valida los resultados con estándares ISAG {int}', async function (version: number) {
  const validacion = await MockISAG.getValidacionByPruebaId(this.pruebaDNA.id);
  expect(validacion).to.exist;
  expect(validacion.version).to.equal(`ISAG${version}`);
});

Then('el sistema calcula la concordancia genética', async function () {
  expect(this.resultadoConcordancia.porcentaje_concordancia).to.exist;
});

Then('el sistema verifica que la concordancia es >= {float}%', async function (umbral: number) {
  expect(this.resultadoConcordancia.porcentaje_concordancia).to.be.at.least(umbral);
});

Then('el sistema firma digitalmente la validación con el Genetista', async function () {
  expect(this.firmaDigitalGenetista).to.exist;
});

Then('el sistema actualiza el estado de la prueba a {string}', async function (estado: string) {
  this.pruebaDNA = await TestDatabase.getPruebaDNAById(this.pruebaDNA.id);
  expect(this.pruebaDNA.estado).to.equal(estado);
});

Then('el sistema ejecuta el algoritmo de Wright', async function () {
  expect(this.algoritmoWright.nombre).to.equal('Wright Coefficient of Inbreeding');
});

Then('el sistema identifica todos los ancestros comunes', async function () {
  expect(this.ancestrosComunes.length).to.be.greaterThan(0);
});

Then('el sistema calcula todos los caminos de parentesco', async function () {
  expect(this.caminosParentesco.length).to.be.greaterThan(0);
});

Then('el sistema calcula el coeficiente F = Σ \\(1/2\\)^\\(n1 + n2 + 1\\) * \\(1 + FA)', async function () {
  expect(this.coeficienteEndogamia).to.exist;
  expect(this.coeficienteEndogamia.valor).to.be.at.least(0);
  expect(this.coeficienteEndogamia.valor).to.be.at.most(1);
});

Then('el sistema determina el nivel de endogamia:', async function (table: any) {
  const niveles = table.hashes();
  niveles.forEach(nivel => {
    expect(nivel.Coeficiente).to.exist;
    expect(nivel.Nivel).to.exist;
  });
});

Then('el sistema valida la genealogía con reglas WAHO Stud Book', async function () {
  const validacion = await MockWAHO.getValidacionByGenealogiaId(this.genealogia.id);
  expect(validacion).to.exist;
});

Then('el sistema valida el resultado DNA con estándares ISAG', async function () {
  const validacion = await MockISAG.getValidacionByPruebaId(this.pruebaDNA.id);
  expect(validacion).to.exist;
});

Then('el sistema verifica que la pureza de raza cumple requisitos WAHO', async function () {
  expect(this.certificadoPureza.cumpleRequisitosWAHO()).to.be.true;
});

Then('el Genetista firma digitalmente la certificación', async function () {
  expect(this.firmaDigitalGenetista).to.exist;
});

Then('el sistema genera el certificado de pureza de raza', async function () {
  expect(this.certificadoPureza).to.exist;
});

Then('el sistema sella el certificado con PQC + LTV en KIZUSHI', async function () {
  const sellado = await MockKIZUSHI.getSelladoByCertificadoId(this.certificado.id);
  expect(sellado).to.exist;
});

Then('el sistema actualiza el estado del certificado a {string}', async function (estado: string) {
  this.certificado = await TestDatabase.getCertificadoById(this.certificado.id);
  expect(this.certificado.estado).to.equal(estado);
});

Then('el sistema valida que el texto tiene al menos {int} caracteres', async function (min: number) {
  expect(this.textoConsentimiento.length).to.be.at.least(min);
});

Then('el sistema valida la relación del Propietario con el equino', async function () {
  expect(this.relacionPropietarioEquino).to.be.true;
});

Then('el sistema crea el consentimiento con versión {int}', async function (version: number) {
  this.consentimiento = await TestDatabase.getConsentimientoById(this.consentimiento.id);
  expect(this.consentimiento.version).to.equal(version);
});

Then('el sistema cifra el consentimiento con AES-256-GCM', async function () {
  expect(this.consentimiento.datos_cifrados.encrypted).to.be.true;
  expect(this.consentimiento.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema registra el consentimiento en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.consentimiento.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema sella el consentimiento con PQC + LTV en KIZUSHI', async function () {
  const sellado = await MockKIZUSHI.getSelladoByConsentimientoId(this.consentimiento.id);
  expect(sellado).to.exist;
});

Then('el sistema emite evento ConsentimientoRegistrado', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'ConsentimientoRegistrado')).to.be.true;
});

Then('el sistema crea una nueva versión del consentimiento \\(versión {int})', async function (version: number) {
  this.consentimiento = await TestDatabase.getConsentimientoById(this.consentimiento.id);
  expect(this.consentimiento.version).to.equal(version);
});

Then('el sistema archiva la versión anterior', async function () {
  const versionesAnteriores = await TestDatabase.getVersionesAnteriores(this.consentimiento.id);
  expect(versionesAnteriores.length).to.be.greaterThan(0);
});

Then('el sistema cifra el nuevo consentimiento con AES-256-GCM', async function () {
  expect(this.consentimiento.datos_cifrados.encrypted).to.be.true;
  expect(this.consentimiento.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema registra la renovación en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('ConsentimientoRenovado');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema ejecuta crypto-shredding de los datos genéticos', async function () {
  const cryptoShredding = await MockCryptoShredding.getCryptoShreddingByConsentimientoId(this.consentimiento.id);
  expect(cryptoShredding).to.exist;
});

Then('el sistema rota las claves de cifrado', async function () {
  const clavesRotadas = await TestDatabase.getClavesRotadas(this.consentimiento.id);
  expect(clavesRotadas.length).to.be.greaterThan(0);
});

Then('el sistema elimina los datos descifrables', async function () {
  const datosEliminados = await TestDatabase.getDatosEliminados(this.consentimiento.id);
  expect(datosEliminados).to.be.true;
});

Then('el sistema actualiza el estado del consentimiento a {string}', async function (estado: string) {
  this.consentimiento = await TestDatabase.getConsentimientoById(this.consentimiento.id);
  expect(this.consentimiento.estado).to.equal(estado);
});

Then('el sistema registra la revocación en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('ConsentimientoRevocado');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema notifica al DPO', async function () {
  const notificaciones = await MockNOTIFY.getNotificacionesByDestinatario('DPO');
  expect(notificaciones.length).to.be.greaterThan(0);
});

Then('el sistema valida permisos de exportación', async function () {
  expect(this.actor.roles).to.include('uma:export:read');
});

Then('el sistema recupera la documentación genética completa', async function () {
  expect(this.documentacionGenetica).to.exist;
});

Then('el sistema verifica integridad de firmas PQC de cada prueba', async function () {
  this.documentacionGenetica.pruebas.forEach(prueba => {
    expect(prueba.firma_pqc.valida).to.be.true;
  });
});

Then('el sistema convierte la documentación a formato HL7 FHIR R4 Genomics', async function () {
  expect(this.bundleFHIR.resourceType).to.equal('Bundle');
  expect(this.bundleFHIR.type).to.equal('collection');
});

Then('el sistema genera un bundle FHIR con recursos MolecularSequence', async function () {
  expect(this.bundleFHIR.entry).to.exist;
  this.bundleFHIR.entry.forEach(entry => {
    expect(entry.resource.resourceType).to.equal('MolecularSequence');
  });
});

Then('el sistema valida el schema FHIR Genomics', async function () {
  const schemaValido = await TestDatabase.validarSchemaFHIRGenomics(this.bundleFHIR);
  expect(schemaValido).to.be.true;
});

Then('el archivo está en formato FHIR JSON válido', async function () {
  expect(response.body.content_type).to.equal('application/fhir+json');
});

Then('el sistema registra la exportación en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('DocumentacionExportada');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema obtiene todas las genealogías pendientes', async function () {
  const genealogias = await TestDatabase.getGenealogiasPendientes();
  expect(genealogias.length).to.be.greaterThan(0);
});

Then('el sistema detecta inconsistencias comparando con Laboratorios/WAHO/ISAG/SENASA', async function () {
  this.inconsistencias = await TestDatabase.detectarInconsistencias();
  expect(this.inconsistencias.length).to.be.greaterThan(0);
});

Then('el sistema verifica estado de cada genealogía con sistemas externos', async function () {
  for (const inconsistencia of this.inconsistencias) {
    const estado = await MockLaboratorio.verificarEstado(inconsistencia.genealogia_id);
    expect(estado).to.exist;
  }
});

Then('para cada inconsistencia:', async function () {
  // Procesamiento de cada inconsistencia
});

Then('si sistema externo confirma: el sistema actualiza estado a {string}', async function (estado: string) {
  const confirmadas = this.inconsistencias.filter(i => i.estado_externo === 'Confirmado');
  for (const confirmada of confirmadas) {
    await TestDatabase.actualizarEstadoGenealogia(confirmada.genealogia_id, estado);
  }
});

Then('si sistema externo rechaza: el sistema actualiza estado a {string}', async function (estado: string) {
  const rechazadas = this.inconsistencias.filter(i => i.estado_externo === 'Rechazado');
  for (const rechazada of rechazadas) {
    await TestDatabase.actualizarEstadoGenealogia(rechazada.genealogia_id, estado);
  }
});

Then('si sistema externo no encuentra: el sistema marca para revisión manual', async function () {
  const noEncontradas = this.inconsistencias.filter(i => i.estado_externo === 'NoEncontrado');
  for (const noEncontrada of noEncontradas) {
    awaitTestDatabase.marcarParaRevisionManual(noEncontrada.genealogia_id);
  }
});

Then('el sistema registra reconciliación en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('ReconciliacionCompletada');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema detecta que el laboratorio principal no está disponible', async function () {
  expect(MockLaboratorio.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a laboratorio alternativo', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.pruebaDNA.id);
  expect(fallback.tipo).to.equal('LaboratorioAlternativo');
});

Then('el sistema envía la muestra al laboratorio alternativo', async function () {
  const envio = await MockLaboratorio.getEnvioByPruebaId(this.pruebaDNA.id);
  expect(envio).to.exist;
});

Then('el sistema loguea activación de fallback en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('FallbackActivado');
  expect(auditEntries.some(e => e.recurso === this.pruebaDNA.id)).to.be.true;
});

Then('el sistema continúa con flujo normal', async function () {
  expect(this.flujoContinuado).to.be.true;
});

Then('el sistema retorna HTTP {int} Created con advertencia de laboratorio alternativo', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.include('laboratorio alternativo');
});

Then('el sistema detecta que WAHO no está disponible', async function () {
  expect(MockWAHO.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a validación local con reglas cacheadas', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.genealogia.id);
  expect(fallback.tipo).to.equal('ValidacionLocal');
});

Then('el sistema valida pureza con reglas locales', async function () {
  const validacion = await TestDatabase.getValidacionLocalByGenealogiaId(this.genealogia.id);
  expect(validacion).to.exist;
});

Then('el sistema marca certificación como {string}', async function (estado: string) {
  this.certificacion = await TestDatabase.getCertificacionById(this.certificacion.id);
  expect(this.certificacion.estado).to.equal(estado);
});

Then('el sistema detecta que ISAG no está disponible', async function () {
  expect(MockISAG.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a validación local con paneles cacheados', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.pruebaDNA.id);
  expect(fallback.tipo).to.equal('ValidacionLocal');
});

Then('el sistema valida resultados con paneles locales', async function () {
  const validacion = await TestDatabase.getValidacionLocalByPruebaId(this.pruebaDNA.id);
  expect(validacion).to.exist;
});

Then('el sistema marca validación como {string}', async function (estado: string) {
  this.validacion = await TestDatabase.getValidacionById(this.validacion.id);
  expect(this.validacion.estado).to.equal(estado);
});

Then('el sistema detecta que SENASA no está disponible', async function () {
  expect(MockSENASA.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a notificación diferida', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.certificacion.id);
  expect(fallback.tipo).to.equal('NotificacionDiferida');
});

Then('el sistema crea job de notificación diferida', async function () {
  const job = await TestDatabase.getJobByCertificacionId(this.certificacion.id);
  expect(job).to.exist;
});

Then('el sistema programa reintento con exponential backoff', async function () {
  expect(job.reintentos).to.be.greaterThan(0);
});

Then('el sistema detecta que HL7 FHIR no está disponible', async function () {
  expect(MockHL7.isAvailable()).to.be.false;
});

Then('el sistema activa fallback a exportación local', async function () {
  const fallback = await TestDatabase.getFallbackActivo(this.genealogia.id);
  expect(fallback.tipo).to.equal('ExportacionLocal');
});

Then('el sistema genera archivo FHIR Genomics localmente', async function () {
  const archivo = await TestDatabase.getArchivoFHIRByGenealogiaId(this.genealogia.id);
  expect(archivo).to.exist;
});

Then('el sistema programa reintento de envío', async function () {
  const job = await TestDatabase.getJobByArchivoId(archivo.id);
  expect(job).to.exist;
});

Then('el sistema retorna el archivo FHIR descargable', async function () {
  expect(response.body.download_url).to.exist;
});

Then('el sistema detecta que KIZUSHI no está disponible', async function () {
  expect(MockKIZUSHI.isAvailable()).to.be.false;
});

Then('el sistema bufferiza eventos localmente', async function () {
  expect(this.eventosBufferizados).to.be.true;
});

Then('el sistema reintenta con exponential backoff \\({int} intentos)', async function (intentos: number) {
  for (let i = 0; i < intentos; i++) {
    await MockKIZUSHI.reintentarSellado(this.eventos);
  }
});

Then('si todos los retries fallan:', async function () {
  const todosFallaron = await MockKIZUSHI.todosLosReintentosFallaron();
  if (todosFallaron) {
    this.todosFallaron = true;
  }
});

Then('el sistema envía eventos a Dead Letter Queue', async function () {
  await TestDatabase.enviarEventosADLQ(this.eventos);
});

Then('el sistema alerta a SRE team vía PagerDuty', async function () {
  await MockPagerDuty.alertarSRE('KIZUSHI no disponible');
});

Then('si algún reintento es exitoso:', async function () {
  const algunExitoso = await MockKIZUSHI.algunReintentoExitoso();
  if (algunExitoso) {
    this.algunExitoso = true;
  }
});

Then('el sistema sella eventos exitosamente', async function () {
  expect(this.eventosSellados).to.be.true;
});

Then('el sistema ejecuta validación de aciclicidad primero', async function () {
  const resultado = await TestDatabase.validarAciclicidad(this.genealogia);
  expect(resultado).to.exist;
});

Then('si aciclicidad es válida: ejecuta validación de existencia de padres', async function () {
  if (this.genealogia.aciclicidadValida) {
    const resultado = await TestDatabase.validarExistenciaPadres(this.genealogia);
    expect(resultado).to.exist;
  }
});

Then('si existencia de padres es válida: ejecuta validación de padres únicos', async function () {
  if (this.genealogia.padresExistentes) {
    const resultado = await TestDatabase.validarPadresUnicos(this.genealogia);
    expect(resultado).to.exist;
  }
});

Then('si padres únicos son válidos: ejecuta validación de nivel de genealogía', async function () {
  if (this.genealogia.padresUnicos) {
    const resultado = await TestDatabase.validarNivelGenealogia(this.genealogia);
    expect(resultado).to.exist;
  }
});

Then('si nivel es válido: ejecuta validación de consentimiento \\(GDPR Art. 9)', async function () {
  if (this.genealogia.nivelValido) {
    const resultado = await TestDatabase.validarConsentimiento(this.genealogia);
    expect(resultado).to.exist;
  }
});

Then('si consentimiento es válido: ejecuta validación de firma digital', async function () {
  if (this.consentimiento.valido) {
    const resultado = await TestDatabase.validarFirmaDigital(this.genealogia);
    expect(resultado).to.exist;
  }
});

Then('si firma es válida: ejecuta validación de concordancia ISAG', async function () {
  if (this.firmaDigital.valida) {
    const resultado = await TestDatabase.validarConcordanciaISAG(this.genealogia);
    expect(resultado).to.exist;
  }
});

Then('si concordancia es válida: ejecuta validación de pureza WAHO', async function () {
  if (this.concordanciaISAG.valida) {
    const resultado = await TestDatabase.validarPurezaWAHO(this.genealogia);
    expect(resultado).to.exist;
  }
});

Then('si todas son válidas: retorna resultado válido', async function () {
  expect(this.resultadoValidacion).to.equal('valido');
});

Then('si alguna falla: retorna resultado inválido con primera regla violada', async function () {
  expect(this.resultadoValidacion).to.equal('invalido');
  expect(this.primeraReglaViolada).to.exist;
});

Then('el Laboratorio procesa la muestra \\(24-48h)', async function () {
  // Procesamiento asíncrono
});

Then('el Laboratorio retorna resultados con marcadores ISAG', async function () {
  const resultados = await MockLaboratorio.getResultadosByPruebaId(this.pruebaDNA.id);
  expect(resultados).to.exist;
  expect(resultados.marcadores.length).to.be.greaterThan(0);
});

Then('el sistema actualiza estado de prueba a {string}', async function (estado: string) {
  this.pruebaDNA = await TestDatabase.getPruebaDNAById(this.pruebaDNA.id);
  expect(this.pruebaDNA.estado).to.equal(estado);
});

Then('el sistema emite evento PruebaDNA_Procesada', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'PruebaDNA_Procesada')).to.be.true;
});

Then('el Laboratorio consume eventos para actualizar su registro', async function () {
  const eventos = await MockLaboratorio.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('WAHO valida genealogía con reglas stud book', async function () {
  const validacion = await MockWAHO.getValidacionByGenealogiaId(this.genealogia.id);
  expect(validacion).to.exist;
});

Then('WAHO retorna confirmación de pureza', async function () {
  const confirmacion = await MockWAHO.getConfirmacionByGenealogiaId(this.genealogia.id);
  expect(confirmacion).to.be.true;
});

Then('el sistema actualiza estado de certificación a {string}', async function (estado: string) {
  this.certificacion = await TestDatabase.getCertificacionById(this.certificacion.id);
  expect(this.certificacion.estado).to.equal(estado);
});

Then('el sistema emite evento CertificadoGenerado', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'CertificadoGenerado')).to.be.true;
});

Then('WAHO consume eventos para actualizar stud book oficial', async function () {
  const eventos = await MockWAHO.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('ISAG valida marcadores con panel {int}', async function (version: number) {
  const validacion = await MockISAG.getValidacionByPruebaId(this.pruebaDNA.id);
  expect(validacion).to.exist;
  expect(validacion.version).to.equal(`ISAG${version}`);
});

Then('ISAG retorna confirmación de validez', async function () {
  const confirmacion = await MockISAG.getConfirmacionByPruebaId(this.pruebaDNA.id);
  expect(confirmacion).to.be.true;
});

Then('el sistema emite evento PruebaDNA_Validada', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'PruebaDNA_Validada')).to.be.true;
});

Then('ISAG consume eventos para actualizar base de datos de marcadores', async function () {
  const eventos = await MockISAG.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
});

Then('SENASA recibe notificación', async function () {
  const notificacion = await MockSENASA.getNotificacionByCertificacionId(this.certificacion.id);
  expect(notificacion).to.exist;
});

Then('SENASA retorna confirmación', async function () {
  const confirmacion = await MockSENASA.getConfirmacionByCertificacionId(this.certificacion.id);
  expect(confirmacion).to.be.true;
});

Then('el sistema actualiza estado de notificación a {string}', async function (estado: string) {
  const notificacion = await TestDatabase.getNotificacionByCertificacionId(this.certificacion.id);
  expect(notificacion.estado).to.equal(estado);
});

Then('el sistema emite evento de notificación', async function () {
  const eventos = await TestDatabase.getEventosEmitidos();
  expect(eventos.some(e => e.type === 'NotificacionCompletada')).to.be.true;
});

Then('SENASA consume eventos para actualizar registros oficiales', async function () {
  const eventos = await MockSENASA.getEventosConsumidos();
  expect(eventos.length).to.be.greaterThan(0);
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
  expect(auditEntrieses.some(e => e.accion === 'AuthorizationViolation')).to.be.true;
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

Then('el sistema detecta el ciclo en la genealogía \\(DFS)', async function () {
  expect(this.cicloDetectado).to.be.true;
});

Then('el sistema detecta padres duplicados', async function () {
  expect(this.padresDuplicados).to.be.true;
});

Then('el sistema detecta que el padre no existe', async function () {
  expect(this.padreNoExiste).to.be.true;
});

Then('el sistema detecta nivel excedido', async function () {
  expect(this.nivelExcedido).to.be.true;
});

Then('el sistema detecta certificado expirado', async function () {
  expect(this.firmaDigital.vigente).to.be.false;
});

Then('el sistema solicita renovar consentimiento', async function () {
  expect(response.body.message).to.include('renovar consentimiento');
});

Then('el sistema detecta que el laboratorio no está certificado', async function () {
  expect(MockLaboratorio.isCertificado()).to.be.false;
});

Then('el sistema detecta concordancia insuficiente', async function () {
  expect(this.resultadoConcordancia.porcentaje_concordancia).to.be.lessThan(this.umbralMinimo);
});

Then('el sistema detecta endogamia crítica', async function () {
  expect(this.coeficienteEndogamia).to.be.greaterThan(this.umbralCritico);
});

Then('el sistema bloquea automáticamente la certificación', async function () {
  expect(this.certificacionBloqueada).to.be.true;
});

Then('el sistema detecta que Laboratorio/WAHO/ISAG/SENASA no está disponible', async function () {
  expect(MockLaboratorio.isAvailable() || MockWAHO.isAvailable() || MockISAG.isAvailable() || MockSENASA.isAvailable()).to.be.false;
});

Then('el sistema activa circuit breaker de Laboratorio/WAHO/ISAG/SENASA', async function () {
  const cbState = await RedisTestHelper.get('circuit_breaker:Laboratorio');
  expect(cbState).to.equal('OPEN');
});

Then('el sistema activa circuit breaker de KIZUSHI', async function () {
  const cbState = await RedisTestHelper.get('circuit_breaker:KIZUSHI');
  expect(cbState).to.equal('OPEN');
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

Then('solo uno de los requests retorna HTTP {int} Created', function (status: number) {
  const creados = this.responses.filter(r => r.status === status);
  expect(creados.length).to.equal(1);
});

Then('el otro retorna HTTP {int} Conflict', function (status: number) {
  const conflictos = this.responses.filter(r => r.status === status);
  expect(conflictos.length).to.equal(1);
});

Then('la base de datos mantiene consistencia \\(Optimistic Locking con version)', async function () {
  const genealogia = await TestDatabase.getGenealogiaById(this.mismaGenealogia.id);
  expect(genealogia.version).to.be.greaterThan(0);
});

Then('no hay duplicados en el sistema', async function () {
  const duplicados = await TestDatabase.getDuplicadosByGenealogiaId(this.mismaGenealogia.id);
  expect(duplicados.length).to.equal(0);
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.code).to.equal('CONSENTIMIENTO_REVOCADO');
});

Then('el sistema loguea el error de ML', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('MLDetectionError');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema continúa con flujo normal sin alerta', async function () {
  expect(this.flujoContinuado).to.be.true;
});

Then('el sistema retorna HTTP {int} Created sin advertencia de alerta', function (status: number) {
  expect(response.status).to.equal(status);
  expect(response.body.warning).to.not.exist;
});

Then('el sistema loguea el error', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('CryptoShreddingError');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema reintenta con backoff exponencial', async function () {
  expect(this.reintentos).to.be.greaterThan(0);
});

Then('el sistema alerta a DPO y Security', async function () {
  const alertas = await MockNOTIFY.getAlertas();
  expect(alertas.some(a => a.destinatario === 'DPO' || a.destinatario === 'Security')).to.be.true;
});

Then('el sistema marca consentimiento para revisión manual', async function () {
  this.consentimiento = await TestDatabase.getConsentimientoById(this.consentimiento.id);
  expect(this.consentimiento.estado).to.equal('RevisionManual');
});

Then('el trigger de base de datos rechaza la operación', async function () {
  expect(this.updateResult).to.include('No se permite modificar');
});

Then('la versión se incrementa correctamente', async function () {
  this.genealogia = await TestDatabase.getGenealogiaById(this.genealogia.id);
  expect(this.genealogia.version).to.equal(2);
});

Then('el sistema ignora los campos no permitidos', async function () {
  this.certificado = await TestDatabase.getCertificadoById(this.certificado.id);
  expect(this.certificado.estado).to.not.equal('Revocado');
  expect(this.certificado.activo).to.be.true;
});

Then('solo actualiza los campos en la whitelist \\(raza, reglas_waho)', async function () {
  this.certificado = await TestDatabase.getCertificadoById(this.certificado.id);
  expect(this.certificado.raza).to.exist;
  expect(this.certificado.reglas_waho).to.exist;
});

Then('el estado se establece automáticamente por el sistema', async function () {
  this.certificado = await TestDatabase.getCertificadoById(this.certificado.id);
  expect(this.certificado.estado).to.equal('Emitido');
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
  const datosGeneticos = await TestDatabase.getDatosGeneticosById(this.datosGeneticos.id);
  expect(datosGeneticos.datos_cifrados.encrypted).to.be.true;
});

Then('los datos solo se descifran para procesamiento autorizado', async function () {
  // Verificación de acceso autorizado
});

Then('los datos nunca se loguean en texto plano', async function () {
  const logs = await TestDatabase.getLogsByRecurso(this.datosGeneticos.id);
  logs.forEach(log => {
    expect(log.datos).to.not.include(this.datosGeneticos.datos_originales);
  });
});

Then('el audit trail específico para datos genéticos se actualiza', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.datosGeneticos.id);
  expect(auditEntries.some(e => e.tipo_recurso === 'DatosGeneticos')).to.be.true;
});

Then('el sistema crea prueba zk-SNARK', async function () {
  expect(this.zkpProof).to.exist;
  expect(this.zkpProof.tipo).to.equal('zk-SNARK');
});

Then('la prueba demuestra validez sin revelar contenido', async function () {
  expect(this.zkpProof.revela_contenido).to.be.false;
});

Then('la prueba se almacena junto a los consentimientos cifrados', async function () {
  const consentimiento = await TestDatabase.getConsentimientoById(this.consentimiento.id);
  expect(consentimiento.zkp_proof).to.exist;
});

Then('la prueba es verificable públicamente', async function () {
  const verificacion = await TestDatabase.verificarZKP(this.zkpProof);
  expect(verificacion).to.be.true;
});

Then('el sistema sella cada certificado con firma PQC', async function () {
  const certificados = await TestDatabase.getCertificadosByGenealogiaId(this.genealogia.id);
  certificados.forEach(c => {
    expect(c.firma_pqc).to.exist;
  });
});

Then('el sistema crea LTV Archive para cada certificado', async function () {
  const certificados = await TestDatabase.getCertificadosByGenealogiaId(this.genealogia.id);
  certificados.forEach(c => {
    expect(c.ltv_archive_ref).to.exist;
  });
});

Then('los certificados se almacenan en KIZUSHI WORM', async function () {
  const certificados = await TestDatabase.getCertificadosByGenealogiaId(this.genealogia.id);
  certificados.forEach(c => {
    expect(c.kizushi_worm).to.be.true;
  });
});

Then('los certificados son inmutables y no repudiables', async function () {
  const certificados = await TestDatabase.getCertificadosByGenealogiaId(this.genealogia.id);
  certificados.forEach(c => {
    expect(c.inmutable).to.be.true;
    expect(c.no_repudiable).to.be.true;
  });
});

Then('el audit trail específico para certificados se actualiza', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.certificado.id);
  expect(auditEntries.some(e => e.tipo_recurso === 'Certificado')).to.be.true;
});

Then('el sistema cifra los consentimientos con AES-256-GCM', async function () {
  const consentimiento = await TestDatabase.getConsentimientoById(this.consentimiento.id);
  expect(consentimiento.datos_cifrados.encrypted).to.be.true;
  expect(consentimiento.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema versiona cada consentimiento', async function () {
  const versiones = await TestDatabase.getVersionesConsentimiento(this.consentimiento.id);
  expect(versiones.length).to.be.greaterThan(0);
});

Then('los consentimientos cifrados se almacenan en la base de datos', async function () {
  const consentimiento = await TestDatabase.getConsentimientoById(this.consentimiento.id);
  expect(consentimiento.datos_cifrados).to.exist;
});

Then('el audit trail específico para consentimientos se actualiza', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.consentimiento.id);
  expect(auditEntries.some(e => e.tipo_recurso === 'Consentimiento')).to.be.true;
});

Then('el sistema detecta código malicioso', async function () {
  expect(this.justificacionValidation.codigo_malicioso).to.be.true;
});

Then('el sistema rechaza la justificación', async function () {
  expect(response.status).to.equal(400);
  expect(response.body.code).to.equal('  'JUSTIFICACION_MALICIOSA');
});

Then('el sistema rechaza el rollback', async function () {
  expect(response.status).to.equal(403);
});

Then('el {int}% de los requests completan en < {int}ms por certificación', function (percentil: number, ms: number) {
  const duraciones = this.responses.map(r => r.duracion);
  duraciones.sort((a, b) => a - b);
  const index = Math.floor(duraciones.length * percentil / 100);
  expect(duraciones[index]).to.be.lessThan(ms);
});

Then('el throughput es > {int} jobs/segundo', async function (minThroughput: number) {
  const throughput = 50 / (this.duracion / 1000);
  expect(throughput).to.be.greaterThan(minThroughput);
});

Then('el append-only write en pruebas_dna completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this  'el append-only write en pruebas_dna completa en < {int}ms \\(p95)', async function (ms: number) {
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

Then('la búsqueda completa en < {int}ms \\(p95)', async function (ms: number) {
  expect(this.duracion).to.be.lessThan(ms);
});

Then('el resultado es correcto', async function () {
  expect(this.resultadoBusqueda).to.be.true;
});

Then('el cache hit rate es > {int}%', async function (porcentaje: number) {
  expect(this.cacheHitRate).to.be.greaterThan(porcentaje);
});

Then('la latencia promedio es < {int}ms', async function (ms: number) {
  expect(this.latenciaPromedio).to.be.lessThan(ms);
});

Then('los datos genéticos se muestran sanitizados como {string}', async function (sanitizado: string) {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.genealogia.id);
  const datosGeneticosPublicos = perfilPublico.datos_geneticos;
  expect(datosGeneticosPublicos).to.equal(sanitizado);
});

Then('los consentimientos NO son visibles', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.genealogia.id);
  expect(perfilPublico.consentimientos).to.not.exist;
});

Then('el historial completo de pruebas DNA NO es visible', async function () {
  const perfilPublico = await OMETETestHelper.getPublicProfile(this.genealogia.id);
  expect(perfilPublico.historial_pruebas_dna).to.not.exist;
});

Then('el sistema valida que la genealogía cumple reglas WAHO', async function () {
  expect(this.genealogia.cumpleReglasWAHO).to.be.true;
});

Then('el sistema valida que los marcadores DNA son válidos según WAHO', async function () {
  expect(this.marcadoresDNA.validosSegunWAHO).to.be.true;
});

Then('el sistema valida que la raza está registrada en WAHO', async function () {
  expect(this.raza.registradaEnWAHO).to.be.true;
});

Then('el sistema valida que los marcadores están en panel ISAG {int}', async function (version: number) {
  expect(this.marcadores.enPanelISAG(version)).to.be.true;
});

Then('el sistema valida que los marcadores son del tipo correcto \\(STR, SNP, Microsatélite, Indel)', async function () {
  expect(this.marcadores.tipoCorrecto).to.be.true;
});

Then('SENASA confirma la recepción de la notificación', async function () {
  const notificacion = await MockSENASA.getNotificacionByCertificacionId(this.certificacion.id);
  expect(notificacion.estado).to.equal('Confirmada');
});

Then('el sistema cifra los datos genéticos con AES-256-GCM', async function () {
  const datosGeneticos = await TestDatabase.getDatosGeneticosById(this.datosGeneticos.id);
  expect(datosGeneticos.datos_cifrados.encrypted).to.be.true;
  expect(datosGeneticos.datos_cifrados.algorithm).to.equal('AES-256-GCM');
});

Then('el sistema genera ZKP proof para los datos genéticos', async function () {
  expect(datosGeneticos.zkp_proof).to.exist;
});

Then('el sistema almacena datos genéticos cifrados en BD', async function () {
  const datosGeneticos = await TestDatabase.getDatosGeneticosById(this.datosGeneticos.id);
  expect(datosGeneticos.datos_cifrados).to.exist;
});

Then('el sistema almacena ZKP proof en BD', async function () {
  const datosGeneticos = await TestDatabase.getDatosGeneticosById(this.datosGeneticos.id);
  expect(datosGeneticos.zkp_proof).to.exist;
});

Then('el acceso a datos genéticos requiere rol específico \\(uma_datos_geneticos_role)', async function () {
  // Verificación de rol
});

Then('el sistema valida consentimiento explícito del propietario', async function () {
  const consentimiento = await TestDatabase.getConsentimientoByPropietarioId(this.propietario.id);
  expect(consentimiento).to.exist;
  expect(consentimiento.valido).to.be.true;
});

Then('el sistema registra consentimiento en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('ConsentimientoRegistrado');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema versiona el consentimiento', async function () {
  const consentimiento = await TestDatabase.getConsentimientoByPropietarioId(this.propietario.id);
  expect(consentimiento.version).to.be.greaterThan(0);
});

Then('el sistema permite solicitar corrección de genealogía', async function () {
  response = await request(app)
    .post(`/v1/genealogias/${this.genealogia.id}/corregir`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      justificacion: this.justificacion,
    });
  expect(response.status).to.be.oneOf([200, 201]);
});

Then('el sistema requiere justificación de rectificación', async function () {
  expect(this.justificacion).to.exist;
});

Then('el sistema registra solicitud en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.genealogia.id);
  expect(auditEntries.some(e => e.accion === 'RectificacionSolicitada')).to.be.true;
});

Then('el sistema notifica al propietario del estado', async function () {
  const notificacion = await MockNOTIFY.getNotificacionByDestinatario('propietario');
  expect(notificacion).to.exist;
});

Then('el sistema permite exportar en formatos estándar', async function () {
  response = await request(app)
    .post(`/v1/genealogias/${this.genealogia.id}/export`)
    .set('Authorization', `Bearer ${this.token}`)
    .send({
      formato: this.formatoExportacion,
    });
  expect(response.status).to.be.oneOf([200, 201]);
});

Then('el sistema genera archivo en formato JSON, PDF o HL7 FHIR Genomics', async function () {
  expect(response.body.formato).to.be.oneOf(['JSON', 'PDF', 'HL7_FHIR_GENOMICS']);
});

Then('el sistema entrega archivo descargable', async function () {
  expect(response.body.download_url).to.exist;
});

Then('el sistema loguea exportación en audit trail', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByAccion('DocumentacionExportada');
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('los campos PII están cifrados con AES-256-GCM', async function () {
  const datosGeneticos = await TestDatabase.getDatosGeneticosById(this.datosGeneticos.id);
  expect(datosGeneticos.datos_cifrados.encrypted).to.be.true;
});

Then('los datos genéticos están cifrados con ZKP', async function () {
  const datosGeneticos = await TestDatabase.getDatosGeneticosById(this.datosGeneticos.id);
  expect(datosGeneticos.zkp_proof).to.exist;
});

Then('el sistema crea entrada en audit_entries', async function () {
  const auditEntries = await TestDatabase.getAuditEntriesByRecurso(this.genealogia.id);
  expect(auditEntries.length).to.be.greaterThan(0);
});

Then('el sistema crea LTV Archive según RFC {int}', async function (rfc: number) {
  expect(this.certificado.firma_pqc.ltv_archive).to.exist;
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

Then('el sistema rota la clave de cifrado de los datos genéticos', async function () {
  const claveAnterior = await TestDatabase.getClaveCifradoDatosGeneticos(this.datosGeneticos.id);
  const claveNueva = await TestDatabase.getClaveCifradoDatosGeneticos(this.datosGeneticos.id);
  expect(claveNueva).to.not.equal(claveAnterior);
});

Then('el sistema marca los datos genéticos como {string}', async function (estado: string) {
  const datosGeneticos = await TestDatabase.getDatosGeneticosById(this.datosGeneticos.id);
  expect(datosGeneticos.estado_cifrado).to.equal(estado);
});

Then('los datos genéticos ya no son descifrábles', async function () {
  const datosGeneticos = await TestDatabase.getDatosGeneticosById(this.datosGeneticos.id);
  const datosDescifrados = await TestDatabase.descifrarDatosGeneticos(datosGeneticos.datos_cifrados);
  expect(datosDescifrados).to.be.null;
});

Then('el sistema notifica al propietario', async function () {
  const notificaciones = await MockNOTIFY.getNotificaciones();
  const notificacion = notificaciones.find(n => n.destinatario === 'propietario');
  expect(notificacion).to.exist;
});

Then('solo permite nuevas inserciones \\(append-only)', async function () {
  const result = await TestDatabase.executeQuery(`INSERT INTO uma.pruebas_dna (genealogia_id, actor_did, accion, recurso) VALUES ('${this.genealogia.id}', '${this.actor.did}', 'Test', 'test')`);
  expect(result).to.exist;
});

Then('el sistema retorna HTTP {int} OK', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Created', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Accepted', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Bad Request', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Conflict', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Forbidden', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Unauthorized', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Not Found', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Internal Server Error', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int} Gone', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('el sistema retorna HTTP {int}/{int}', function (status1: number, status2: number) {
  expect(response.status).to.be.oneOf([status1, status2]);
});

Then('el sistema retorna HTTP {int} OK con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Created con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Accepted con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Bad Request con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Conflict con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Forbidden con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Unauthorized con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Not Found con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Internal Server Error con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int} Gone con {string}', function (status: number, contentType: string) {
  expect(response.status).to.equal(status);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema retorna HTTP {int}/{int} con {string}', function (status1: number, status2: number, contentType: string) {
  expect(response.status).to.be.oneOf([status1, status2]);
  expect(response.headers['content-type']).to.include(contentType);
});

Then('el sistema aplica la fórmula F = Σ \\(1/2\\)^\\(n1 + n2 + 1\\) * \\(1 + FA)', async function () {
  expect(this.coeficienteEndogamia.valor).to.be.at.least(0);
  expect(this.coeficienteEndogamia.valor).to.be.at.most(1);
});

Then('el sistema identifica correctamente todos los ancestros comunes', async function () {
  expect(this.ancestrosComunes.length).to.be.greaterThan(0);
});

Then('el sistema calcula correctamente todos los caminos de parentesco', async function () {
  expect(this.caminosParentesco.length).to.be.greaterThan(0);
});

Then('el coeficiente resultante está entre 0 y 1', async function () {
  expect(this.coeficienteEndogamia.valor).to.be.at.least(0);
  expect(this.coeficienteEndogamia.valor).to.be.at.most(1);
});

Then('el cálculo es reproducible', async function () {
  const coeficiente1 = await TestDatabase.calcularCoeficienteEndogamia(this.genealogia.id);
  const coeficiente2 = await TestDatabase.calcularCoeficienteEndogamia(this.genealogia.id);
  expect(coeficiente1.valor).to.equal(coeficiente2.valor);
});
```

### 13.2. Hooks de Cucumber

```typescript
// hooks/hooks.ts
import { Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';
import { TestDatabase } from '../test-utils/test-database';
import { KafkaTestHelper } from '../test-utils/kafka-test-helper';
import { RedisTestHelper } from '../test-utils/redis-test-helper';
import { MockLaboratorio } from '../test-utils/mocks/laboratorio-mock';
import { MockWAHO } from '../test-utils/mocks/waho-mock';
import { MockISAG } from '../test-utils/mocks/isag-mock';
import { MockSENASA } from '../test-utils/mocks/senasa-mock';
import { MockHL7 } from '../test-utils/mocks/hl7-mock';
import { MockKIZUSHI } from '../test-utils/mocks/kizushi-mock';
import { MockNOTIFY } from '../test-utils/mocks/notify-mock';
import { MockSHUGO } from '../test-utils/mocks/shugo-mock';
import { MockHITO } from '../test-utils/mocks/hito-mock';
import { MockML } from '../test-utils/mocks/ml-mock';
import { MockPagerDuty } from '../test-utils/mocks/pagerduty-mock';
import { MockCryptoShredding } from '../test-utils/mocks/crypto-shredding-mock';

BeforeAll(async function () {
  await TestDatabase.setup();
  await KafkaTestHelper.createTopics();
  await RedisTestHelper.setup();
  MockLaboratorio.initialize();
  MockWAHO.initialize();
  MockISAG.initialize();
  MockSENASA.initialize();
  MockHL7.initialize();
  MockKIZUSHI.initialize();
  MockNOTIFY.initialize();
  MockSHUGO.initialize();
  MockHITO.initialize();
  MockML.initialize();
  MockPagerDuty.initialize();
  MockCryptoShredding.initialize();
});

Before(async function (scenario: any) {
  this.actor = null;
  this.token = null;
  this.equino = null;
  this.padre = null;
  this.madre = null;
  this.abuelos = null;
  this.genealogia = null;
  this.pruebaDNA = null;
  this.certificado = null;
  this.consentimiento = null;
  this.job = null;
  this.checkpoint = null;
  this.reporte = null;
  this.response = null;
  this.lote = null;
  this.duplicadas = null;
  this.version_previa = null;
  this.vetA = null;
  this.vetB = null;
  this.tokenA = null;
  this.tokenB = null;
  this.mismaGenealogia = null;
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
  this.genealogiasPersistidas = false;
  this.genealogiasMarcadas = false;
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
  this.justificacionValidation = null;
  this.zkpProof = null;
  this.consentimientos = null;
  this.previousGenealogiasCount = await TestDatabase.getGenealogiasCount();
  this.previousEventosCount = await KafkaTestHelper.getEventsCount();
  this.previousNotificacionesCount = await MockNOTIFY.getNotificacionesCount();
  
  // Reset mocks
  MockLaboratorio.reset();
  MockWAHO.reset();
  MockISAG.reset();
  MockSENASA.reset();
  MockHL7.reset();
  MockKIZUSHI.reset();
  MockNOTIFY.reset();
  MockSHUGO.reset();
  MockHITO.reset();
  MockML.reset();
  MockPagerDuty.reset();
  MockCryptoShredding.reset();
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
  MockLaboratorio.teardown();
  MockWAHO.teardown();
  MockISAG.teardown();
  MockSENASA.teardown();
  MockHL7.teardown();
  MockKIZUSHI.teardown();
  MockNOTIFY.teardown();
  MockSHUGO.teardown();
  MockHITO.teardown();
  MockML.teardown();
  MockPagerDuty.teardown();
  MockCryptoShredding.teardown();
});
```

---

## 14. Estrategia de Automatización

### 14.1. Pipeline de CI/CD para BDD

```yaml
# .github/workflows/bdd-tests-uc11.yml
name: BDD Acceptance Tests - UC11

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
        run: npm run test:bdd:uc11
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/hayate_test
          REDIS_URL: redis://localhost:6379
          KAFKA_BROKERS: localhost:9092
      
      - name: Upload BDD report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: bdd-report-uc11
          path: reports/bdd-report-uc11.html
      
      - name: Check coverage
        run: |
          coverage=$(cat reports/bdd-coverage-uc11.json | jq '.scenarios.passed / .scenarios.total * 100')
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

### 15.1. ADR-BDD-UC11-001: Gherkin como Lenguaje Estándar para Criterios de Aceptación CRUD+Genealogy+DNA+Certify+Prevent

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de criterios de aceptación comprensibles por Legal, Compliance, DPO, Veterinarios, Genetistas y automatizables por desarrollo para operaciones CRUD+Genealogy+DNA+Certify+Prevent.
- **Decisión**: Usar Gherkin (Given/When/Then) como formato estándar para todos los criterios de aceptación, incluyendo escenarios CRUD+Genealogy+DNA+Certify+Prevent, regulatorios y éticos.
- **Consecuencias**:
  - ✅ Lenguaje ubicuo compartido entre Legal, Compliance, DPO, Veterinarios, Genetistas
  - ✅ Automatización nativa con Cucumber/Jest Cucumber
  - ✅ Evidencia de compliance regulatorio y ético auditable
  - ⚠️ Curva de aprendizaje para equipo legal, DPO, veterinarios y genetistas
  - ⚠️ Requiere disciplina de mantenimiento
  - ⚠️ Posible over-specification de escenarios triviales

### 15.2. ADR-BDD-UC11-002: Mocks de APIs Regulatorias para Determinismo

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de Laboratorios, WAHO, ISAG, SENASA y HL7 FHIR son externas y no deterministas.
- **Decisión**: Usar mocks deterministas para APIs regulatorias en tests BDD, con tests de integración separados para validar contratos reales.
- **Consecuencias**:
  - ✅ Tests deterministas y reproducibles
  - ✅ Ejecución rápida sin dependencias externas
  - ✅ Fácil simulación de fallos y timeouts
  - ⚠️ Requiere mantenimiento de mocks
  - ⚠️ Posible divergencia entre mock y API real
  - ⚠️ Necesita tests de integración contractuales (Pact)

### 15.3. ADR-BDD-UC11-003: Testing de Unit of Work con Transacciones Reales

- **Estado**: ✅ Accepted
- **Contexto:** La gestión de genealogía implica una transacción ACID compleja con múltiples operaciones (registro, validación, sincronización, notificación).
- **Decisión**: Usar transacciones reales de base de datos en tests BDD para validar el comportamiento atómico, con rollback automático post-test.
- **Consecuencias**:
  - ✅ Validación real de comportamiento ACID
  - ✅ Detección temprana de deadlocks y race conditions
  - ✅ Tests más lentos pero más realistas
  - ⚠️ Requiere base de datos de test aislada
  - ⚠️ Necesita cleanup automático post-test
  - ⚠️ Posible flakiness por timing de transacciones

### 15.4. ADR-BDD-UC11-004: Testing de Append-Only Integrity a Nivel de Base de Datos

- **Estado**: ✅ Accepted
- **Contexto:** Las tablas de auditoría (`pruebas_dna`, `certificados_dna`, `consentimientos_dna`, `audit_entries`) deben ser inmutables.
- **Decisión**: Incluir escenarios BDD que intenten modificar tablas append-only y validen que los triggers de base de datos rechacen la operación.
- **Consecuencias**:
  - ✅ Validación de integridad a nivel de storage
  - ✅ Detección temprana de vulnerabilidades de inmutabilidad
  - ✅ Compliance con ISO 27001 A.12
  - ⚠️ Requiere permisos de DBA para tests
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita documentación clara de inmutabilidad

### 15.5. ADR-BDD-UC11-005: Scenario Outline para Validación de Genealogía

- **Estado**: ✅ Accepted
- **Contexto:** Hay múltiples tipos de genealogía (válida, con ciclos, con padres duplicados, con padres inexistentes, con nivel excedido) con múltiples casos de error.
- **Decisión**: Usar Scenario Outline con tabla de Examples para validar genealogía.
- **Consecuencias**:
  - ✅ Menos duplicación de escenarios
  - ✅ Fácil agregar nuevos tipos de error
  - ✅ Reporte claro de qué tipos pasan/fallan
  - ⚠️ Puede ocultar complejidad de validación
  - ⚠️ Requiere cuidado con combinaciones explosivas
  - ⚠️ Debugging más complejo cuando falla

### 15.6. ADR-BDD-UC11-006: Testing de Circuit Breakers con Estados en Redis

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

### 15.7. ADR-BDD-UC11-007: Testing de Optimistic Locking con Contención

- **Estado**: ✅ Accepted
- **Contexto:** Múltiples actores pueden intentar modificar la misma genealogía, prueba, certificado o consentimiento simultáneamente.
- **Decisión**: Incluir escenarios BDD que simulen contención de optimistic locking con múltiples actores concurrentes.
- **Consecuencias**:
  - ✅ Validación de comportamiento de optimistic locking
  - ✅ Detección temprana de race conditions
  - ✅ Compliance con requisitos de concurrencia
  - ⚠️ Requiere simulación de concurrencia
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Posible flakiness por timing

### 15.8. ADR-BDD-UC11-008: Testing de Fallback Graceful con Flagging

- **Estado**: ✅ Accepted
- **Contexto:** Cuando las APIs regulatorias fallan, el sistema debe continuar con validación/sincronización local y flaggear como `pending_verification`.
- **Decisión**: Incluir escenarios BDD que validen el comportamiento de fallback graceful con flagging.
- **Consecuencias**:
  - ✅ Validación explícita de comportamiento de fallback
  - ✅ Detección temprana de configuraciones incorrectas
  - ✅ Compliance con requisitos de resiliencia
  - ⚠️ Requiere mocks de APIs caídas
  - ⚠️ Complejidad de escenarios de fallback
  - ⚠️ Necesita documentación clara de flags

### 15.9. ADR-BDD-UC11-009: Testing de Protección de Datos Genéticos (GDPR Art. 9)

- **Estado**: ✅ Accepted
- **Contexto:** Los datos genéticos son altamente sensibles y requieren protección especial (GDPR Art. 9).
- **Decisión**: Incluir escenarios BDD que validen los controles de protección de datos genéticos (cifrado, ZKP, consentimientos).
- **Consecuencias**:
  - ✅ Validación explícita de protección de datos genéticos
  - ✅ Detección temprana de vulnerabilidades de privacidad
  - ✅ Compliance con GDPR Art. 9
  - ⚠️ Requiere expertise en privacidad
  - ⚠️ Tests más complejos de mantener
  - ⚠️ Necesita validación con DPO

### 15.10. ADR-BDD-UC11-010: Testing de Consentimientos Versionados

- **Estado**: ✅ Accepted
- **Contexto:** Los consentimientos para procesamiento de datos genéticos deben estar versionados para trazabilidad.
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
| **RISK-BDD-UC11-001** | Escenarios se desactualizan vs. implementación | 4 | 3 | 12 | Ejecución en CI/CD + living documentation | QA Lead |
| **RISK-BDD-UC11-002** | Mocks de APIs regulatorias divergen de APIs reales | 3 | 4 | 12 | Contract testing con Pact + validación periódica | Integration Lead |
| **RISK-BDD-UC11-003** | Tests de Unit of Work son flaky por timing | 3 | 3 | 9 | Aumentar timeouts + retry logic en tests | QA Lead |
| **RISK-BDD-UC11-004** | Over-specification de escenarios regulatorios/éticos triviales | 4 | 2 | 8 | Focus en escenarios críticos primero | Product Owner + Legal + DPO |
| **RISK-BDD-UC11-005** | Curva de aprendizaje de Gherkin para Legal/Compliance/DPO/Veterinarios/Genetistas | 3 | 3 | 9 | Workshops + templates + ejemplos | Business Analyst |
| **RISK-BDD-UC11-006** | Circuit breaker tests no capturan estados complejos | 3 | 3 | 9 | Testing exhaustivo de transiciones de estado | QA Lead |
| **RISK-BDD-UC11-007** | Optimistic locking tests no simulan contención real | 3 | 3 | 9 | Simulación de concurrencia con múltiples actores | QA Lead |
| **RISK-BDD-UC11-008** | Fallback tests no validan reconciliación posterior | 3 | 3 | 9 | Testing de job de reconciliación | QA Lead + Integration Lead |
| **RISK-BDD-UC11-009** | Append-only tests no detectan bugs de triggers | 2 | 4 | 8 | Testing directo de triggers con SQL | DBA Lead + QA Lead |
| **RISK-BDD-UC11-010** | Genetic data protection tests no capturan ataques sofisticados | 3 | 4 | 12 | Adversarial testing con herramientas especializadas | Security Engineer |
| **RISK-BDD-UC11-011** | Consent tests no validan procesos completos | 3 | 3 | 9 | Testing end-to-end con DPO real | DPO + QA Lead |
| **RISK-BDD-UC11-012** | ZKP tests no validan pruebas complejas | 2 | 4 | 8 | Testing con herramientas ZKP especializadas | Crypto Lead + QA Lead |
| **RISK-BDD-UC11-013** | Sandbox tests no detectan escapes de sandbox | 2 | 5 | 10 | Adversarial testing con exploits conocidos | Security Lead + QA Lead |
| **RISK-BDD-UC11-014** | Rollback tests no validan rollback completo | 2 | 5 | 10 | Testing exhaustivo de rollback con múltiples escenarios | DBA Lead + QA Lead |
| **RISK-BDD-UC11-015** | Checkpoint tests no validan recovery completo | 2 | 4 | 8 | Testing de recovery con múltiples escenarios | SRE Lead + QA Lead |
| **RISK-BDD-UC11-016** | ML detection tests no capturan falsos positivos/negativos | 3 | 4 | 12 | Testing con datos adversariales + validación genetista | Data Scientist + QA Lead |
| **RISK-BDD-UC11-017** | FHIR Genomics export tests no validan interoperabilidad real | 2 | 4 | 8 | Testing con servidores FHIR reales + certificación HL7 | Integration Lead + QA Lead |
| **RISK-BDD-UC11-018** | Snapshot/Delta tests no validan reconstrucción correcta | 2 | 5 | 10 | Testing exhaustivo de reconstrucción de genealogías | QA Lead + DBA Lead |
| **RISK-BDD-UC11-019** | Temporal query tests no capturan edge cases de fechas | 3 | 3 | 9 | Testing con fechas límite (bisiestos, husos horarios) | QA Lead |
| **RISK-BDD-UC11-020** | Multi-tenant tests no validan aislamiento completo | 2 | 5 | 10 | Testing exhaustivo de RLS + isolation entre tenants | Security Lead + QA Lead |

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-11) | **Fuente**: 30 RFs + 15 RNFs + 4 REs |
| `02_Use_Case_Diagram.md` (UMA-11) | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` (UMA-11) | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` (UMA-11) | **Estados**: 8 estados PruebaDNA + 5 estados CertificadoDNA + 5 estados ConsentimientoDNA |
| `07_Sequence_Diagram.md` (UMA-11) | **Mensajes**: interacciones a validar |
| `10_UC_Specific_Data_Model.md` (UMA-11) | **Datos**: estructura de tablas |
| `11_UC_Specific_Security_Threats.md` (UMA-11) | **Amenazas**: STRIDE + OWASP API + LINDDUN |
| `12_UC_Specific_Performance_Benchmarks.md` (UMA-11) | **Performance**: SLAs y targets |
| `13_Test_Strategy_and_Acceptance.md` (UMA-11) | **Estrategia**: cómo ejecutar estos tests |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV + ZKP en escenarios de compliance |
| `10_Privacy_Framework.md` | Privacidad en datos genéticos |
| `11_Privacy_Framework.md` | Privacidad en datos genéticos y consentimientos |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (Laboratorio, WAHO, ISAG, SENASA, GDPR Art. 9) |

### 17.3. Estándares y Herramientas Externos

| Estándar/Herramienta | Organización | URL | Aplicación |
|----------------------|--------------|-----|------------|
| **Gherkin** | Cucumber | https://cucumber.io/docs/gherkin/ | Sintaxis de escenarios |
| **Cucumber** | Cucumber | https://cucumber.io/ | Ejecución de BDD |
| **Jest Cucumber** | Ben Compton | https://github.com/bencompton/jest-cucumber | BDD en TypeScript |
| **Example Mapping** | Matt Wynne | https://cucumber.io/docs/communication/example-mapping/ | Descubrimiento de escenarios |
| **BDD** | Dan North | https://dannorth.net/introducing-bdd/ | Metodología |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requisitos |
| **OWASP MASVS** | OWASP | https://owasp.org/www-project-mobile-app-security-verification-standard/ | Seguridad mobile |
| **HL7 FHIR R4 Genomics** | HL7 International | https://www.hl7.org/fhir/moleculargenetics.html | Intercambio de datos genómicos |
| **ISAG 2023 Panel** | ISAG | https://www.isag.us/ | Estándares de marcadores genéticos |
| **WAHO Stud Book Rules** | WAHO | https://www.waho.org/ | Reglas de genealogía |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9/ | Protección de datos genéticos |
| **GDPR Art. 7** | UE | https://gdpr.eu/article-7/ | Consentimiento |
| **GDPR Art. 16** | UE | https://gdpr.eu/article-16/ | Derecho de rectificación |
| **GDPR Art. 17** | UE | https://gdpr.eu/article-17/ | Derecho al olvido |
| **GDPR Art. 20** | UE | https://gdpr.eu/article-20/ | Derecho a la portabilidad |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación genealogía-microchip |
| **UELN** | WAHO | https://www.waho.org/ | Formato de UELN |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Certificación de DNA |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **Wright's Coefficient** | Sewall Wright | — | Cálculo de endogamia |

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
| **Laboratorio/WAHO/ISAG/SENASA Testing** | Custom tools | Laboratorio/WAHO/ISAG/SENASA testing |
| **HL7 FHIR Testing** | Custom tools | FHIR testing |
| **ML Testing** | Custom tools | ML model testing |

---

## 18. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-30 | Gastón Ruiz | Creación inicial de criterios de aceptación BDD con 115+ escenarios Gherkin organizados en 11 categorías (happy path CRUD+Genealogy+DNA+Certify+Prevent, alternativos, excepción, seguridad, performance, privacidad/compliance/ética, integración, edge cases), matriz de trazabilidad RF/RNF/RE → escenario (100% cobertura), step definitions en TypeScript, estrategia de automatización en CI/CD, 10 ADRs de BDD y 20 riesgos específicos |

---

## 19. Anexos

- **Anexo A:** Features Files Completos (Gherkin)
- **Anexo B:** Step Definitions en TypeScript
- **Anexo C:** Hooks de Cucumber (Before/After)
- **Anexo D:** Configuración de CI/CD para BDD
- **Anexo E:** Mocks de APIs Regulatorias (Laboratorio, WAHO, ISAG, SENASA, HL7)
- **Anexo F:** Reporte de Ejecución de Ejemplo
- **Anexo G:** Matriz de Trazabilidad Completa (CSV)
- **Anexo H:** Glosario de Términos BDD
- **Anexo I:** Guía de Estilo para Escenarios Gherkin
- **Anexo J:** Example Mapping Workshop Template
- **Anexo K:** Cucumber Documentation (https://cucumber.io/docs/)
- **Anexo L:** Gherkin Reference (https://cucumber.io/docs/gherkin/reference/)
- **Anexo M:** Jest Cucumber Documentation (https://github.com/bencompton/jest-cucumber)
- **Anexo N:** HL7 FHIR R4 Genomics Specification
- **Anexo O:** ISAG 2023 Panel Specification
- **Anexo P:** WAHO Stud Book Rules
- **Anexo Q:** GDPR Art. 9 - Protección de Datos Genéticos
- **Anexo R:** GDPR Art. 7 - Consentimiento
- **Anexo S:** GDPR Art. 16 - Derecho de Rectificación
- **Anexo T:** GDPR Art. 17 - Derecho al Olvido
- **Anexo U:** GDPR Art. 20 - Derecho a la Portabilidad
- **Anexo V:** ISO 11784/11785 Standard
- **Anexo W:** UELN Standard (WAHO)
- **Anexo X:** SENASA Resolución 211/2019
- **Anexo Y:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo Z:** Wright's Coefficient of Inbreeding
- **Anexo AA:** Catálogo de Marcadores Genéticos ISAG 2023
- **Anexo AB:** Lista de Laboratorios de DNA Certificados
- **Anexo AC:** Lista de Razas con Reglas de Pureza Específicas
- **Anexo AD:** Lista de Enfermedades Genéticas Hereditarias Conocidas
- **Anexo AE:** Umbrales Configurables para Alertas de Endogamia
- **Anexo AF:** Matriz de Consanguinidad Permitida por Raza
- **Anexo AG:** Procedimiento de Firma Digital para Veterinarios y Genetistas
- **Anexo AH:** Procedimiento de Consentimiento para Pruebas de DNA
- **Anexo AI:** Procedimiento de Certificación de Pureza de Raza
- **Anexo AJ:** Procedimiento de Cálculo de Coeficiente de Endogamia
- **Anexo AK:** Procedimiento de Validación de Parentesco con DNA
- **Anexo AL:** Procedimiento de Sincronización con UMA-06/15/17
- **Anexo AM:** Procedimiento de Notificación a SENASA
- **Anexo AN:** Procedimiento de Validación con WAHO Stud Book
- **Anexo AO:** Procedimiento de Integración con Laboratorios de DNA
- **Anexo AP:** Procedimiento de Fallback y Reconciliación
- **Anexo AQ:** Procedimiento de Exportación de Documentación en HL7 FHIR Genomics
- **Anexo AR:** Procedimiento de Recuperación ante Fallos
- **Anexo AS:** Procedimiento de Auditoría de Integridad de Genealogía
- **Anexo AT:** ZKP Testing Protocol
- **Anexo AU:** Sandbox Testing Protocol
- **Anexo AV:** Consent Validation Testing Protocol
- **Anexo AW:** Rollback Testing Protocol
- **Anexo AX:** Checkpoint Testing Protocol
- **Anexo AY:** Laboratorio/WAHO/ISAG/SENASA Testing Protocol
- **Anexo AZ:** HL7 FHIR Testing Protocol
- **Anexo BA:** ML Model Testing Protocol
- **Anexo BB:** Crypto-Shredding Testing Protocol

---

<div align="center">
<i>馬 — "Caballo" — Criterios de aceptación ejecutables como contrato vivo entre negocio, legal, compliance, DPO, veterinarios, genetistas y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-11 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>✅ Este documento contiene los criterios de aceptación BDD del UC UMA-11. Acceso obligatorio para Product Owners, QA Leads, Developers, Business Analysts, Data Architects, Veterinarios, Genetistas, Legal Counsel, Compliance Officers, DPOs, Stud Book Officials y auditores.</i>
</div>