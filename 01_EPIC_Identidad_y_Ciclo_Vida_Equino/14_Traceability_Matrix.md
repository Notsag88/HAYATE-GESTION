# 14_Traceability_Matrix — Matriz de Trazabilidad del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Trazabilidad Específica — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por QA Leads, Chief Architect, DPO, CISO y auditores de compliance  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Trazabilidad en EPIC 01](#2-principios-de-trazabilidad-en-epic-01)
- [3. Arquitectura de Trazabilidad](#3-arquitectura-de-trazabilidad)
- [4. Matriz Maestra de Trazabilidad (UMA)](#4-matriz-maestra-de-trazabilidad-uma)
- [5. Trazabilidad de Requisitos a Casos de Uso](#5-trazabilidad-de-requisitos-a-casos-de-uso)
- [6. Trazabilidad de Casos de Uso a Modelo de Dominio](#6-trazabilidad-de-casos-de-uso-a-modelo-de-dominio)
- [7. Trazabilidad de Modelo de Dominio a APIs y Eventos](#7-trazabilidad-de-modelo-de-dominio-a-apis-y-eventos)
- [8. Trazabilidad de APIs y Eventos a Tests](#8-trazabilidad-de-apis-y-eventos-a-tests)
- [9. Trazabilidad a Compliance y Seguridad](#9-trazabilidad-a-compliance-y-seguridad)
- [10. Automatización de la Trazabilidad](#10-automatización-de-la-trazabilidad)
- [11. Métricas de Cobertura y Salud](#11-métricas-de-cobertura-y-salud)
- [12. Gestión de Cambios e Impacto](#12-gestión-de-cambios-e-impacto)
- [13. ADRs de Trazabilidad (EPIC 01)](#13-adrs-de-trazabilidad-epic-01)
- [14. Referencias Cruzadas](#14-referencias-cruzadas)
- [15. Historial de Cambios](#15-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Esta **Traceability Matrix** es la **implementación específica para el EPIC 01 (UMA)** del marco global definido en `06_Master_Traceability_Matrix.md`. Conecta de forma bidireccional y criptográficamente verificable los **requisitos de negocio**, los **20 casos de uso**, el **modelo de dominio**, los **contratos de API**, los **eventos**, las **pruebas automatizadas** y los **requisitos de compliance** (GDPR, PQC, AI Act).

### 1.2. Propósito

1. **Garantizar cobertura total**: Ningún requisito de negocio queda sin implementar ni sin testear.
2. **Prevenir "Orphan Code"**: Todo código en producción se traza a un caso de uso válido.
3. **Facilitar Impact Analysis**: Ante un cambio en un requisito, saber exactamente qué APIs, eventos y tests se ven afectados.
4. **Auditoría regulatoria**: Demostrar a reguladores (SENASA, GDPR DPOs) cómo se cumple cada artículo técnico.
5. **Automatización**: Integrar la validación de trazabilidad en el pipeline de CI/CD.

### 1.3. Alcance

Este documento cubre la trazabilidad end-to-end de los **20 casos de uso** del motor UMA, desde el nivel de negocio (Requisitos) hasta el nivel de validación (Tests y Compliance).

### 1.4. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `06_Master_Traceability_Matrix.md` (Global) | **Regido por**: sigue el framework global de trazabilidad |
| `04_Master_UC_Registry.md` (Global) | **Fuente de datos**: lista oficial de los 20 UCs |
| `01_EPIC_Domain_Model.md` | **Implementa**: entidades y value objects |
| `06_API_Contract_OpenAPI.md` | **Expone**: endpoints y contratos |
| `07_Domain_Events_Contract.md` | **Emite**: eventos de dominio |
| `13_Test_Strategy_and_Acceptance.md` | **Valida**: suites de pruebas |

---

## 2. Principios de Trazabilidad en EPIC 01

### 2.1. Los 8 Principios Específicos

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **TR-UMA1** | **Cryptographic Traceability** | Los cambios críticos se sellan criptográficamente | KIZUSHI WORM + PQC signatures |
| **TR-UMA2** | **Test Naming Convention** | Los IDs de tests reflejan el UC de origen | `UMA-XX-T-[Tipo]-[NN]` |
| **TR-UMA3** | **Code Annotation** | El código referencia explícitamente al UC | JSDoc/TSDoc `@uc UMA-XX` |
| **TR-UMA4** | **Automated Validation** | La matriz se valida en cada PR | CI/CD traceability checker |
| **TR-UMA5** | **Compliance as Code** | Los requisitos legales se mapean a reglas | Rego policies + BDD scenarios |
| **TR-UMA6** | **Bidirectionality** | Forward (Req→Test) y Backward (Test→Req) | Scripts de análisis estático |
| **TR-UMA7** | **Zero Orphans** | 0 tests sin UC, 0 UCs sin tests | Quality gates en CI/CD |
| **TR-UMA8** | **Living Document** | La matriz se actualiza con el código | Generación parcial automática |

---

## 3. Arquitectura de Trazabilidad

### 3.1. Diagrama de Flujo de Trazabilidad

```plantuml
@startuml EPIC01_Traceability_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Trazabilidad End-to-End — EPIC 01 UMA (疾風)

rectangle "📋 Capa de Negocio" as Business {
    rectangle "Product Vision" as Vision
    rectangle "Stakeholder Needs" as Needs
}

rectangle "🎯 Capa de Requisitos" as Requirements {
    rectangle "20 User Cases\n(04_Master_UC_Registry)" as UCs
    rectangle "45 Business Rules\n(03_Business_Rules)" as Rules
}

rectangle "🏗️ Capa de Dominio" as Domain {
    rectangle "Domain Model\n(5 Entities, 7 VOs)" as Model
    rectangle "State Machine\n(7 States, 14 Transitions)" as States
}

rectangle "🔌 Capa Técnica" as Technical {
    rectangle "OpenAPI 3.0\n(21 Endpoints)" as APIs
    rectangle "CloudEvents\n(20 Domain Events)" as Events
}

rectangle "🧪 Capa de Validación" as Validation {
    rectangle "Unit Tests (~8,000)" as Unit
    rectangle "Integration Tests (~1,500)" as Int
    rectangle "E2E Tests (~500)" as E2E
    rectangle "BDD Scenarios" as BDD
}

rectangle "⚖️ Capa de Compliance" as Compliance {
    rectangle "GDPR / Ley 25.326" as GDPR
    rectangle "PQC / LTV Standards" as PQC
    rectangle "AI Act (si aplica)" as AI
}

Vision --> UCs : "Refina"
Needs --> Rules : "Define"
UCs --> Model : "Implementa"
Rules --> States : "Valida"
Model --> APIs : "Expone"
Model --> Events : "Emite"
APIs --> Unit : "Testea"
Events --> Int : "Testea"
UCs --> E2E : "Valida"
UCs --> BDD : "Describe"
Rules --> GDPR : "Cumple"
Model --> PQC : "Asegura"
States --> AI : "Supervisa"

@enduml
```

---

## 4. Matriz Maestra de Trazabilidad (UMA)

### 4.1. Matriz Consolidada (Extracto de UCs Críticos)

*Nota: Se muestra un extracto de los 5 UCs más críticos para ilustrar la profundidad. La matriz completa reside en el repositorio de trazabilidad (`annexes/traceability-full-matrix.json`).*

| Req ID | UC ID | UC Nombre | Entidad Dominio | API Endpoint | Evento Dominio | Test IDs (Unit/Int/E2E/BDD) | Compliance / Seguridad |
|--------|-------|-----------|-----------------|--------------|----------------|-----------------------------|------------------------|
| **REQ-001** | **UMA-01** | Registrar equino identificado | `Equino`, `Identificador` | `POST /v1/equinos` | `EquinoRegistrado` | `UMA-01-T-U-01..15`, `UMA-01-T-I-01..08`, `UMA-01-T-E-01`, `UMA-01-T-B-01..05` | GDPR Art. 5, BR-UMA-001, 002, 003 |
| **REQ-001** | **UMA-02** | Registrar equino no identificado (NN) | `Equino` | `POST /v1/equinos/nn` | `EquinoNNCreado` | `UMA-02-T-U-01..12`, `UMA-02-T-I-01..05`, `UMA-02-T-E-01`, `UMA-02-T-B-01..04` | Ley 14.346, BR-UMA-012 |
| **REQ-009** | **UMA-11** | Validar identidad con ZKP | `DID`, `FirmaHibrida` | `POST /v1/equinos/{id}/verify-zkp` | `IdentidadValidada` | `UMA-11-T-U-01..20`, `UMA-11-T-I-01..10`, `UMA-11-T-E-01`, `UMA-11-T-B-01..06` | GDPR Art. 25, BR-UMA-040, PQC Std |
| **REQ-017** | **UMA-17** | Generar Pasaporte de Vida (VC) | `VerifiableCredential`, `Documento` | `POST /v1/equinos/{id}/pasaporte-vida` | `PasaporteVidaEmitido` | `UMA-17-T-U-01..25`, `UMA-17-T-I-01..12`, `UMA-17-T-E-01`, `UMA-17-T-B-01..08` | W3C VC, RFC 3126 (LTV), BR-UMA-031, 032 |
| **REQ-014** | **UMA-18** | Gestionar transiciones de ciclo de vida | `Equino`, `EstadoVital` | `PATCH /v1/equinos/{id}/estado-vital` | `EstadoVitalCambiado` | `UMA-18-T-U-01..30`, `UMA-18-T-I-01..15`, `UMA-18-T-E-01..03`, `UMA-18-T-B-01..10` | BR-UMA-011, 013, 014, 015, AI Act Art. 14 |

### 4.2. Convención de IDs de Tests

Para mantener la trazabilidad automatizable, se utiliza la siguiente nomenclatura estricta:

```
[UC-ID]-T-[Tipo]-[Secuencia]
```

**Donde:**
- **UC-ID**: `UMA-01` a `UMA-20`
- **Tipo**: 
  - `U` = Unit Test
  - `I` = Integration Test
  - `E` = E2E Test
  - `B` = BDD Scenario
  - `P` = Performance Test
  - `S` = Security Test
  - `A` = Accessibility Test
- **Secuencia**: Número de 2 dígitos (01, 02...)

**Ejemplo:** `UMA-18-T-B-04` es el cuarto escenario BDD del caso de uso UMA-18 (Gestionar transiciones de ciclo de vida).

---

## 5. Trazabilidad de Requisitos a Casos de Uso

### 5.1. Mapa de Requisitos de Negocio

Los requisitos de negocio provienen del `Product_Vision.md` y `Stakeholder_Map.md`.

| Requisito de Negocio (ID) | Descripción | UCs Asociados | Prioridad |
|---------------------------|-------------|---------------|-----------|
| **REQ-001** | Identidad única y verificable para cada equino | UMA-01, UMA-02, UMA-03, UMA-04, UMA-05 | 🔴 Crítica |
| **REQ-002** | Trazabilidad legal inmutable del ciclo de vida | UMA-18, UMA-19, UMA-20 | 🔴 Crítica |
| **REQ-003** | Interoperabilidad con organismos oficiales | UMA-04, UMA-11, UMA-17 | 🟡 Alta |
| **REQ-004** | Privacidad y soberanía de la identidad | UMA-16, UMA-11 | 🔴 Crítica |
| **REQ-005** | Prevención de fraude y duplicados | UMA-05, UMA-07 | 🟡 Alta |

### 5.2. Validación de Cobertura de Requisitos

```typescript
// scripts/validate-requirements-coverage.ts
import { requirements } from '../data/requirements.json';
import { useCases } from '../data/use-cases.json';

function validateCoverage() {
  const uncoveredReqs = [];
  
  for (const req of requirements) {
    const linkedUCs = useCases.filter(uc => uc.requirementIds.includes(req.id));
    if (linkedUCs.length === 0) {
      uncoveredReqs.push(req.id);
    }
  }
  
  if (uncoveredReqs.length > 0) {
    throw new Error(`Requirements without UCs: ${uncoveredReqs.join(', ')}`);
  }
  
  console.log('✅ 100% of business requirements are covered by Use Cases.');
}

validateCoverage();
```

---

## 6. Trazabilidad de Casos de Uso a Modelo de Dominio

### 6.1. Mapeo UC → Entidades y Value Objects

Cada UC manipula un subconjunto específico del modelo de dominio definido en `01_EPIC_Domain_Model.md`.

| UC ID | Aggregate Root | Entities Involucradas | Value Objects Involucrados |
|-------|----------------|-----------------------|----------------------------|
| **UMA-01** | `Equino` | `Identificador`, `Propietario` | `DID`, `Microchip`, `UELN`, `EstadoVital` |
| **UMA-02** | `Equino` | `Identificador` | `DID` (provisional), `EstadoVital` (NN) |
| **UMA-05** | `Equino` | `Identificador` | `Microchip`, `UELN`, `FirmaHibrida` |
| **UMA-11** | `Equino` | — | `DID`, `FirmaHibrida` |
| **UMA-17** | `Equino` | `Documento` | `VerifiableCredential`, `FirmaHibrida` |
| **UMA-18** | `Equino` | — | `EstadoVital`, `AtributoVersionado` |

### 6.2. Anotación en Código (Code-Level Traceability)

Para garantizar la trazabilidad hacia atrás (Backward Traceability), todo archivo de dominio debe incluir el tag `@uc`.

```typescript
// src/domain/entities/equino.entity.ts

/**
 * Aggregate Root: Equino
 * 
 * @uc UMA-01 Registrar equino identificado
 * @uc UMA-02 Registrar equino no identificado (NN)
 * @uc UMA-18 Gestionar transiciones de ciclo de vida
 */
export class Equino extends AggregateRoot<EquinoProps> {
  // ... implementation
}
```

---

## 7. Trazabilidad de Modelo de Dominio a APIs y Eventos

### 7.1. Mapeo Entidad → Endpoint OpenAPI

| Entidad / VO | Operación | Método HTTP | Endpoint OpenAPI | UC Asociado |
|--------------|-----------|-------------|------------------|-------------|
| `Equino` | Crear | POST | `/v1/equinos` | UMA-01, UMA-02 |
| `Equino` | Leer | GET | `/v1/equinos/{id}` | UMA-15 |
| `Equino` | Actualizar | PATCH | `/v1/equinos/{id}` | UMA-10 |
| `Equino` | Eliminar (Soft) | DELETE | `/v1/equinos/{id}` | UMA-19 |
| `Equino` | Listar | GET | `/v1/equinos` | UMA-14 |
| `Equino` | Buscar | GET | `/v1/equinos/search` | UMA-14 |
| `Identificador` | Vincular | POST | `/v1/equinos/{id}/identificadores` | UMA-04 |
| `Identificador` | Desvincular | DELETE | `/v1/equinos/{id}/identificadores/{id}` | UMA-04 |
| `EstadoVital` | Transicionar | PATCH | `/v1/equinos/{id}/estado-vital` | UMA-18 |
| `VerifiableCredential` | Emitir | POST | `/v1/equinos/{id}/pasaporte-vida` | UMA-17 |

### 7.2. Mapeo Operación → Evento de Dominio

Cada operación de escritura (Command) que modifica el estado del Aggregate Root debe emitir un Evento de Dominio definido en `07_Domain_Events_Contract.md`.

| Operación (Command) | Evento Emitido | Consumer Principales |
|---------------------|----------------|----------------------|
| `CrearEquinoCommand` | `EquinoRegistrado` | KIZUSHI, NOTIFY, OMOTE |
| `CambiarEstadoVitalCommand` | `EstadoVitalCambiado` | KIZUSHI, VITA, MATCH, MEMORIA |
| `VincularIdentificadorCommand` | `IdentificadorVinculado` | KIZUSHI, TSUNAGU |
| `TransferirPropiedadCommand` | `PropietarioTransferido` | KIZUSHI, NOTIFY, MATCH |
| `EmitirPasaporteCommand` | `PasaporteVidaEmitido` | KIZUSHI, OMOTE, TSUNAGU |

---

## 8. Trazabilidad de APIs y Eventos a Tests

### 8.1. Matriz de Cobertura de Tests

Para cada endpoint y evento, se definen los tipos de tests obligatorios según la estrategia de `13_Test_Strategy_and_Acceptance.md`.

| Endpoint / Evento | Unit Tests | Integration Tests | E2E Tests | Contract Tests (Pact) | BDD Scenarios |
|-------------------|:----------:|:-----------------:|:---------:|:---------------------:|:-------------:|
| `POST /v1/equinos` | ✅ | ✅ | ✅ | ✅ (Provider) | ✅ |
| `GET /v1/equinos/{id}` | ✅ | ✅ | ✅ | ✅ (Provider) | ✅ |
| `PATCH /v1/equinos/{id}/estado-vital` | ✅ | ✅ | ✅ | ✅ (Provider) | ✅ |
| `POST /v1/equinos/{id}/pasaporte-vida` | ✅ | ✅ | ✅ | ✅ (Provider) | ✅ |
| `EquinoRegistrado` (Event) | ✅ | ✅ | N/A | ✅ (Consumer) | ✅ |
| `EstadoVitalCambiado` (Event) | ✅ | ✅ | N/A | ✅ (Consumer) | ✅ |

### 8.2. Ejemplo de Trazabilidad en Código de Test

```typescript
// tests/unit/domain/equino.entity.spec.ts

/**
 * @uc UMA-01
 * @test UMA-01-T-U-01
 * @req REQ-001
 */
describe('Equino.create', () => {
  it('should create an identified equino with valid microchip', () => {
    // Arrange
    const command = {
      nombre: 'Relámpago',
      sexo: 'Macho',
      microchip: '032123456789012',
      // ...
    };

    // Act
    const result = Equino.create(command);

    // Assert
    expect(result.isOk()).toBe(true);
    expect(result.value.microchip.value).toBe('032123456789012');
    expect(result.value.estadoVital).toBe(EstadoVital.Activo);
  });
});
```

---

## 9. Trazabilidad a Compliance y Seguridad

### 9.1. Matriz de Compliance

Cada UC y API se mapea a los requisitos regulatorios y de seguridad definidos en los estándares globales.

| UC ID | GDPR | Ley 25.326 | AI Act | PQC Standards | W3C DID/VC | ISO 11784 |
|-------|------|------------|--------|---------------|------------|-----------|
| **UMA-01** | Art. 5, 6 | Art. 5 | — | FIPS 204 (Firma) | DID Core | 11784/5 |
| **UMA-02** | Art. 5, 14 | Art. 5 | — | FIPS 204 | DID Core | — |
| **UMA-11** | Art. 25 | Art. 11 | — | FIPS 203, 204 | DID Resolution | — |
| **UMA-17** | Art. 20 | Art. 14 | — | FIPS 204, RFC 3126 | VC Data Model | — |
| **UMA-18** | Art. 5, 17 | Art. 5, 16 | Art. 14 (si usa IA) | FIPS 204 | — | — |

### 9.2. Trazabilidad de Seguridad (Threat Model)

Basado en `Security_Threat_Model.md` y `08_SHUGO_Authorization_Matrix.md`:

| UC ID | Amenaza Principal (STRIDE) | Control de Seguridad | Test de Seguridad Asociado |
|-------|----------------------------|----------------------|----------------------------|
| **UMA-01** | Spoofing (Identidad falsa) | Validación de Microchip/UELN + ZKP | `UMA-01-T-S-01` (Pen test: Microchip spoofing) |
| **UMA-04** | Tampering (Alteración de ID) | Firmas PQC + Hash Chain en KIZUSHI | `UMA-04-T-S-01` (Integrity check) |
| **UMA-11** | Repudiation (Negar validación) | Audit trail inmutable + LTV | `UMA-11-T-S-01` (Non-repudiation test) |
| **UMA-17** | Info Disclosure (Fuga de VC) | Encryption at rest + Publication Firewall | `UMA-17-T-S-01` (Data leak test) |
| **UMA-18** | Elevation of Privilege | RBAC + ABAC + ReBAC (SHUGO) | `UMA-18-T-S-01` (AuthZ bypass test) |

---

## 10. Automatización de la Trazabilidad

### 10.1. Pipeline de Validación de Trazabilidad

La trazabilidad no es un documento estático; se valida automáticamente en cada Pull Request.

```yaml
# .github/workflows/traceability-validation.yml
name: EPIC 01 Traceability Validation

on:
  pull_request:
    paths:
      - '01_EPIC_Identidad_y_Ciclo_Vida_Equino/**'

jobs:
  validate-traceability:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Run Traceability Checker
        run: |
          npx ts-node scripts/traceability-checker.ts \
            --uc-registry docs/04_Master_UC_Registry.md \
            --domain-model src/domain/ \
            --api-contract docs/06_API_Contract_OpenAPI.md \
            --tests tests/ \
            --output reports/traceability-report.json
            
      - name: Check for Orphans
        run: |
          orphan_tests=$(cat reports/traceability-report.json | jq '.orphans.tests | length')
          orphan_code=$(cat reports/traceability-report.json | jq '.orphans.code | length')
          
          if [ "$orphan_tests" -gt 0 ] || [ "$orphan_code" -gt 0 ]; then
            echo "❌ Found $orphan_tests orphan tests and $orphan_code orphan code files."
            exit 1
          fi
          
      - name: Upload Traceability Report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: epic01-traceability-report
          path: reports/traceability-report.json
```

### 10.2. Script de Detección de "Orphans"

```typescript
// scripts/traceability-checker.ts
import * as fs from 'fs';
import * as path from 'path';

interface TraceabilityReport {
  coverage: {
    ucToTest: number; // percentage
    testToUc: number;
    apiToTest: number;
  };
  orphans: {
    tests: string[]; // Tests without a UC tag
    code: string[];  // Code files without a UC tag
    ucs: string[];   // UCs without tests
  };
}

function findOrphanTests(testsDir: string): string[] {
  const orphans: string[] = [];
  const files = getAllFiles(testsDir);
  
  for (const file of files) {
    const content = fs.readFileSync(file, 'utf-8');
    // Check if file contains @uc UMA-XX tag
    const hasUCTag = /@uc\s+UMA-\d{2}/.test(content);
    
    if (!hasUCTag) {
      orphans.push(file);
    }
  }
  
  return orphans;
}

// ... implementation of other checks
```

---

## 11. Métricas de Cobertura y Salud

### 11.1. KPIs de Trazabilidad

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **UC to Test Coverage** | 100% | (UCs con tests / Total UCs) * 100 | Cada PR |
| **Test to UC Coverage** | 100% | (Tests con tag UC / Total tests) * 100 | Cada PR |
| **API to Test Coverage** | 100% | (Endpoints testeados / Total endpoints) * 100 | Cada PR |
| **Orphan Code Ratio** | 0% | (Archivos sin tag UC / Total archivos) * 100 | Semanal |
| **Orphan Test Ratio** | 0% | (Tests sin tag UC / Total tests) * 100 | Semanal |
| **Compliance Mapping** | 100% | (Reqs compliance mapeados / Total) * 100 | Trimestral |
| **Bidirectional Consistency** | 100% | (Links consistentes / Total links) * 100 | Cada PR |

### 11.2. Dashboard de Trazabilidad (TypeScript Interface)

```typescript
// src/monitoring/traceability-dashboard.ts
export interface EPIC01TraceabilityDashboard {
  summary: {
    totalUCs: 20;
    totalAPIs: 21;
    totalEvents: 20;
    totalTests: 10500; // Approximate
  };
  coverage: {
    ucToTest: { target: 100, actual: 98.5 };
    apiToTest: { target: 100, actual: 100 };
    eventToTest: { target: 100, actual: 95.0 };
    complianceMapping: { target: 100, actual: 100 };
  };
  health: {
    orphanTests: 12;
    orphanCodeFiles: 3;
    brokenLinks: 0;
    staleUCs: 0;
  };
  lastValidated: Date;
  ciPipelineStatus: 'passing' | 'failing';
}
```

---

## 12. Gestión de Cambios e Impacto

### 12.1. Proceso de Impact Analysis

Cuando un requisito o UC cambia, la matriz de trazabilidad permite identificar instantáneamente el "blast radius" del cambio.

**Ejemplo: Cambio en la regla BR-UMA-012 (Regularización de NN en 90 días → 60 días)**

1. **Identificar Regla**: `BR-UMA-012`
2. **Consultar Matriz**:
   - UCs afectados: `UMA-02`, `UMA-03`
   - Entidades afectadas: `Equino` (campo `fecha_registro`, `estado_vital`)
   - APIs afectadas: `POST /v1/equinos/nn`, `PATCH /v1/equinos/{id}/regularizar`
   - Eventos afectados: `NNRegularizado`
   - Tests afectados: `UMA-02-T-B-03`, `UMA-03-T-U-05`, `UMA-03-T-I-02`
3. **Ejecutar Tests**: Correr suite de tests afectados.
4. **Actualizar Documentación**: Actualizar `03_Business_Rules_Catalog.md` y esta matriz.
5. **Deploy**: Merge a main con validación de CI/CD.

### 12.2. Herramienta de Impacto (CLI)

```bash
$ hayate-trace impact --rule BR-UMA-012

Analyzing impact for Business Rule: BR-UMA-012
---------------------------------------------
Affected Use Cases:
  - UMA-02: Registrar equino no identificado (NN)
  - UMA-03: Regularizar identidad provisional

Affected APIs:
  - POST /v1/equinos/nn
  - PATCH /v1/equinos/{id}/regularizar

Affected Domain Entities:
  - Equino (Aggregate Root)
  - EstadoVital (Value Object)

Affected Tests (Total: 45):
  - Unit: 30
  - Integration: 10
  - E2E: 3
  - BDD: 2

Affected Compliance:
  - Ley 14.346 (Bienestar Animal Argentina)

Recommendation: Update validation logic in Equino.validateNNRegularization()
```

---

## 13. ADRs de Trazabilidad (EPIC 01)

### 13.1. ADR-TR-UMA-001: Test Naming Convention Estricta

- **Estado**: Aceptado
- **Contexto**: Sin una convención estricta, es imposible automatizar la trazabilidad entre tests y UCs.
- **Decisión**: Adoptar nomenclatura `[UC-ID]-T-[Tipo]-[NN]` para todos los archivos y suites de test.
- **Consecuencias**:
  - ✅ Trazabilidad automatizable mediante parsing de nombres.
  - ✅ Facilita la búsqueda y filtrado en IDEs y CI/CD.
  - ⚠️ Requiere disciplina estricta del equipo de QA/Dev.
  - ⚠️ Nombres de tests pueden volverse largos.

### 13.2. ADR-TR-UMA-002: Code Annotations (@uc) Obligatorias

- **Estado**: Aceptado
- **Contexto**: El código "huérfano" (sin trazabilidad a un UC) es deuda técnica y riesgo de seguridad.
- **Decisión**: Todo archivo de dominio, API o servicio debe incluir JSDoc/TSDoc con el tag `@uc UMA-XX`.
- **Consecuencias**:
  - ✅ Backward traceability (Código → UC) garantizada.
  - ✅ Detección de código muerto en CI/CD.
  - ⚠️ Overhead inicial de anotación.
  - ⚠️ Requiere linter personalizado para validar tags.

### 13.3. ADR-TR-UMA-003: Trazabilidad Criptográfica para Eventos Legales

- **Estado**: Aceptado
- **Contexto**: Los eventos que modifican el estado vital o la propiedad tienen implicaciones legales.
- **Decisión**: Estos eventos específicos (ej: `EstadoVitalCambiado` → Fallecido, `PropietarioTransferido`) deben incluir un hash de trazabilidad firmado con PQC en su payload.
- **Consecuencias**:
  - ✅ Audit trail legalmente vinculante.
  - ✅ Prevención de repudio.
  - ⚠️ Overhead computacional en la publicación de eventos.
  - ⚠️ Requiere integración estrecha con KIZUSHI.

### 13.4. ADR-TR-UMA-004: Validación de Trazabilidad en CI/CD (Quality Gate)

- **Estado**: Aceptado
- **Contexto**: La matriz de trazabilidad manual se desactualiza rápidamente.
- **Decisión**: Implementar un job de CI/CD que parsea código, tests y documentos para generar la matriz dinámicamente y fallar el build si hay "orphans" o cobertura < 100%.
- **Consecuencias**:
  - ✅ Matriz siempre actualizada ("Living Document").
  - ✅ Prevención de merge de código no trazado.
  - ⚠️ Aumenta el tiempo del pipeline de CI/CD.
  - ⚠️ Requiere mantenimiento del parser de trazabilidad.

### 13.5. ADR-TR-UMA-005: Mapeo de Compliance como Código (Policy as Code)

- **Estado**: Aceptado
- **Contexto**: Los requisitos de GDPR, PQC y AI Act son complejos de trazar manualmente a código.
- **Decisión**: Expresar los requisitos de compliance como políticas OPA/Rego y tests BDD específicos.
- **Consecuencias**:
  - ✅ Compliance verificable automáticamente.
  - ✅ Trazabilidad directa de Regla Legal → Policy → Test.
  - ⚠️ Curva de aprendizaje de Rego para el equipo.
  - ⚠️ Requiere colaboración estrecha con Legal/DPO.

### 13.6. ADR-TR-UMA-006: Bidireccionalidad Estricta

- **Estado**: Aceptado
- **Contexto**: La trazabilidad unidireccional (solo hacia adelante) deja "puntos ciegos".
- **Decisión**: Exigir bidireccionalidad. Si un Test T apunta a UC U, el UC U debe listar al Test T en su matriz.
- **Consecuencias**:
  - ✅ Consistencia de datos garantizada.
  - ✅ Facilita el "Impact Analysis" completo.
  - ⚠️ Duplicación de esfuerzo en mantenimiento (mitigado con automatización).

### 13.7. ADR-TR-UMA-007: Matriz en JSON/CSV para Integración con Tools

- **Estado**: Aceptado
- **Contexto**: Una matriz solo en Markdown no es legible por máquinas para herramientas de gestión (Jira, DOORS).
- **Decisión**: Mantener la "Single Source of Truth" en formato JSON/CSV estructurado, y generar el Markdown de este documento automáticamente.
- **Consecuencias**:
  - ✅ Integración con ecosistema de herramientas enterprise.
  - ✅ Generación automática de reportes para auditores.
  - ⚠️ Requiere pipeline de generación de documentación.

---

## 14. Referencias Cruzadas

### 14.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | Fuente de entidades y value objects |
| `03_Business_Rules_Catalog.md` | Fuente de reglas de negocio |
| `06_API_Contract_OpenAPI.md` | Fuente de contratos de API |
| `07_Domain_Events_Contract.md` | Fuente de eventos de dominio |
| `13_Test_Strategy_and_Acceptance.md` | Estrategia y tipos de tests |

### 14.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `06_Master_Traceability_Matrix.md` | Framework global de trazabilidad |
| `04_Master_UC_Registry.md` | Registro canónico de UCs |
| `09_Cryptographic_Standards.md` | Estándares PQC para trazabilidad criptográfica |
| `11_Privacy_Framework.md` | Requisitos de privacidad a trazar |

### 14.3. Herramientas de Trazabilidad

| Herramienta | Uso en EPIC 01 |
|-------------|----------------|
| **Jira / Azure DevOps** | Gestión de UCs y Bugs |
| **GitHub / GitLab** | Versionado de código y matriz |
| **SonarQube** | Code coverage y quality gates |
| **Pact Broker** | Versionado de contratos de API |
| **Custom CLI (`hayate-trace`)** | Impact analysis y validación |

---

## 15. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de la Matriz de Trazabilidad específica para EPIC 01, incluyendo arquitectura, matriz maestra, convenciones de IDs, automatización en CI/CD, métricas de salud y 7 ADRs específicos. |

---

## 📎 Anexos

- **Anexo A:** Matriz Completa en JSON (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/traceability-matrix.json`)
- **Anexo B:** Script de Validación CI/CD (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/scripts/traceability-checker.ts`)
- **Anexo C:** CLI de Impact Analysis (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/scripts/hayate-trace-cli.ts`)
- **Anexo D:** Plantilla de Reporte para Auditores (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/audit-report-template.md`)
- **Anexo E:** Global Traceability Framework (`00_Global/G_Gobierno_Documental/06_Master_Traceability_Matrix.md`)
- **Anexo F:** Master UC Registry (`00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md`)

---

<div align="center">
<i>馬 — "Caballo" — Trazabilidad end-to-end como garantía de calidad y compliance en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔗 Este documento contiene la matriz de trazabilidad específica del motor UMA. Acceso obligatorio para QA Leads, Arquitectos y Auditores.</i>
</div>