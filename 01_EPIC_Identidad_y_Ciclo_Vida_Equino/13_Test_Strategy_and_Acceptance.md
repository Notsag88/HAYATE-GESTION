# 13_Test_Strategy_and_Acceptance — Estrategia de Testing y Criterios de Aceptación del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estrategia de Testing — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por QA Leads, Test Engineers, Security Engineers, Accessibility Officers y auditores de calidad  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Testing](#2-principios-de-testing)
- [3. Pirámide de Testing](#3-pirámide-de-testing)
- [4. Tipos de Testing](#4-tipos-de-testing)
- [5. Criterios de Aceptación por Tipo de Test](#5-criterios-de-aceptación-por-tipo-de-test)
- [6. Testing de Casos de Uso Específicos](#6-testing-de-casos-de-uso-específicos)
- [7. BDD (Behavior-Driven Development)](#7-bdd-behavior-driven-development)
- [8. Testing de APIs](#8-testing-de-apis)
- [9. Testing de Eventos de Dominio](#9-testing-de-eventos-de-dominio)
- [10. Testing de Seguridad y Privacidad](#10-testing-de-seguridad-y-privacidad)
- [11. Testing de Performance](#11-testing-de-performance)
- [12. Testing de Accesibilidad](#12-testing-de-accesibilidad)
- [13. CI/CD Integration](#13-cicd-integration)
- [14. Métricas de Calidad](#14-métricas-de-calidad)
- [15. Herramientas y Frameworks](#15-herramientas-y-frameworks)
- [16. ADRs de Testing](#16-adrs-de-testing)
- [17. Referencias Cruzadas](#17-referencias-cruzadas)
- [18. Historial de Cambios](#18-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Test Strategy and Acceptance** define la **estrategia completa de testing** y los **criterios de aceptación** para el motor UMA (馬) en el ecosistema HAYATE. Establece los **tipos de tests**, **herramientas**, **cobertura requerida**, **criterios de aceptación** y **procesos de validación** que garantizan la calidad, seguridad, performance y accesibilidad del sistema.

### 1.2. Propósito

1. **Definir estrategia de testing** completa para el motor UMA
2. **Establecer criterios de aceptación** claros y medibles
3. **Especificar tipos de tests** (unit, integration, E2E, contract, performance, security, accessibility)
4. **Definir cobertura de código** targets por tipo de componente
5. **Documentar BDD scenarios** para casos de uso críticos
6. **Especificar testing de APIs** con OpenAPI validation
7. **Definir testing de eventos** de dominio
8. **Establecer testing de seguridad** y privacidad
9. **Especificar testing de performance** con SLAs
10. **Definir testing de accesibilidad** WCAG 2.1 AA
11. **Integrar testing en CI/CD** con quality gates
12. **Definir métricas de calidad** y dashboards

### 1.3. Alcance

Este documento cubre:

- ✅ **10 principios de testing** específicos para HAYATE/UMA
- ✅ **Pirámide de testing** con distribución 80/15/5
- ✅ **7 tipos de testing** (unit, integration, E2E, contract, performance, security, accessibility)
- ✅ **Criterios de aceptación** por tipo de test
- ✅ **Testing de 20 casos de uso** del EPIC 01
- ✅ **BDD scenarios** con Gherkin syntax
- ✅ **Testing de APIs** con OpenAPI validation
- ✅ **Testing de eventos** de dominio
- ✅ **Testing de seguridad** (SAST, DAST, penetration)
- ✅ **Testing de privacidad** (GDPR, consent, encryption)
- ✅ **Testing de performance** (load, stress, spike, endurance)
- ✅ **Testing de accesibilidad** (WCAG 2.1 AA)
- ✅ **CI/CD integration** con quality gates
- ✅ **Métricas de calidad** y dashboards
- ✅ **Herramientas y frameworks** recomendados
- ✅ **7 ADRs de testing**

### 1.4. No Alcance

- ❌ Testing de otros motores (VITA, RESCUE, etc.) — tienen sus propios documentos
- ❌ Testing de infraestructura (ver `Integration_Guide.md`)
- ❌ Testing de seguridad criptográfica (ver `09_Cryptographic_Standards.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | **Testea**: entidades y value objects |
| `02_Equine_Lifecycle_State_Model.md` | **Testea**: máquina de estados |
| `03_Business_Rules_Catalog.md` | **Valida**: reglas de negocio |
| `06_API_Contract_OpenAPI.md` | **Testea**: contratos de API |
| `07_Domain_Events_Contract.md` | **Testea**: eventos de dominio |
| `08_SHUGO_Authorization_Matrix.md` | **Testea**: autorización |
| `09_NFR_and_Performance_Targets.md` | **Valida**: performance targets |
| `10_Privacy_Retention_LegalHold.md` | **Testea**: privacidad y retención |
| `12_UX_Flows_and_Wireframes.md` | **Testea**: UX y accessibility |

---

## 2. Principios de Testing

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **T1** | **Shift-Left Testing** | Testing desde el diseño, no al final | TDD, BDD, pre-commit hooks |
| **T2** | **Test Pyramid** | Más unit tests, menos E2E tests | 80% unit, 15% integration, 5% E2E |
| **T3** | **Automation First** | Todo test repetible debe automatizarse | CI/CD pipelines |
| **T4** | **Fast Feedback** | Tests deben ejecutarse en < 10 min | Parallel execution, test optimization |
| **T5** | **Reliable Tests** | Tests deterministas, sin flaky tests | Test isolation, mocking |
| **T6** | **Maintainable Tests** | Tests legibles y mantenibles | Clean code, documentation |
| **T7** | **Business Value Focus** | Tests validan comportamiento de negocio | BDD scenarios |
| **T8** | **Security by Testing** | Security testing en cada fase | SAST, DAST, penetration testing |
| **T9** | **Performance as Requirement** | Performance testing obligatorio | Load testing en CI/CD |
| **T10** | **Accessibility Native** | Accessibility testing desde el diseño | Automated a11y tests |

### 2.2. Comparación: Testing Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Fase de testing** | Al final del sprint | Shift-left, desde el diseño |
| **Automatización** | 50-70% | > 95% |
| **Cobertura** | Code coverage > 80% | Code + business + security coverage |
| **Performance** | Test trimestral | Continuous performance testing |
| **Security** | Pen test anual | SAST/DAST en cada PR |
| **Accessibility** | Audit anual | Automated en CI/CD |
| **BDD** | Opcional | Obligatorio para UCs críticos |
| **Contract Testing** | No se hace | Pact testing en cada PR |
| **Chaos Testing** | No se hace | Trimestral en producción |

---

## 3. Pirámide de Testing

### 3.1. Distribución de Tests

```plantuml
@startuml Testing_Pyramid
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Pirámide de Testing — UMA (疾風)

rectangle "🔺 E2E Tests (5%)\n~500 tests" as E2E {
    rectangle "Critical user journeys" as E2E1
    rectangle "Multi-service workflows" as E2E2
    rectangle "Real browser testing" as E2E3
}

rectangle "🔺 Integration Tests (15%)\n~1,500 tests" as Integration {
    rectangle "API contract tests" as Int1
    rectangle "Database integration" as Int2
    rectangle "External service mocks" as Int3
    rectangle "Event-driven tests" as Int4
}

rectangle "🔺 Unit Tests (80%)\n~8,000 tests" as Unit {
    rectangle "Business logic" as Unit1
    rectangle "Domain models" as Unit2
    rectangle "Utility functions" as Unit3
    rectangle "PQC cryptographic functions" as Unit4
}

E2E --> Integration : "Depende de"
Integration --> Unit : "Depende de"

note right of E2E
  **Herramientas:**
  - Playwright
  - Cypress
  - Selenium
  
  **Frecuencia:**
  - Cada deploy a staging
  - Nightly en production
  
  **Duración:**
  - < 30 minutos
end note

note right of Integration
  **Herramientas:**
  - Pact (contract)
  - Testcontainers
  - WireMock
  
  **Frecuencia:**
  - Cada PR
  - Cada merge a main
  
  **Duración:**
  - < 10 minutos
end note

note right of Unit
  **Herramientas:**
  - Jest (Node.js)
  - Pytest (Python)
  - JUnit (Java/Go)
  
  **Frecuencia:**
  - Cada commit
  - Pre-commit hooks
  
  **Duración:**
  - < 2 minutos
end note

@enduml
```

### 3.2. Distribución por Tipo

| Tipo de Test | % del Total | Cantidad Estimada | Frecuencia de Ejecución | Duración |
|--------------|-------------|-------------------|------------------------|----------|
| **Unit Tests** | 80% | ~8,000 tests | Cada commit | < 2 min |
| **Integration Tests** | 15% | ~1,500 tests | Cada PR | < 10 min |
| **E2E Tests** | 5% | ~500 tests | Cada deploy | < 30 min |
| **Performance Tests** | — | ~200 scenarios | Semanal | < 60 min |
| **Security Tests** | — | ~300 scans | Cada PR | < 15 min |
| **Accessibility Tests** | — | ~1,000 checks | Cada PR | < 5 min |
| **Contract Tests** | — | ~500 contracts | Cada PR | < 10 min |

---

## 4. Tipos de Testing

### 4.1. Unit Testing

**Propósito:** Validar componentes individuales en aislamiento.

**Cobertura target:**
- Domain models: > 95%
- Business logic: > 90%
- Utility functions: > 85%
- Cryptographic functions: 100%

**Ejemplo:**

```typescript
// equino.entity.spec.ts
import { Equino } from './equino.entity';
import { Microchip } from '../value-objects/microchip.value-object';
import { InvalidEstadoVitalError } from '../errors/equino.errors';

describe('Equino', () => {
  describe('create', () => {
    it('should create a valid equino with correct data', () => {
      const command = {
        microchip: '032123456789012',
        nombre: 'Relámpago',
        especie: 'Equus_caballus' as const,
        raza: 'Criollo',
        sexo: 'Macho' as const,
        fechaNacimiento: new Date('2020-05-15'),
      };
      
      const equino = Equino.create(command);
      
      expect(equino.id).toBeDefined();
      expect(equino.microchip.value).toBe('032123456789012');
      expect(equino.nombre).toBe('Relámpago');
      expect(equino.estadoVital).toBe('Activo');
    });
    
    it('should throw error with invalid microchip', () => {
      const command = {
        microchip: '123', // Invalid: must be 15 digits
        nombre: 'Relámpago',
        especie: 'Equus_caballus',
        raza: 'Criollo',
        sexo: 'Macho',
        fechaNacimiento: new Date('2020-05-15'),
      };
      
      expect(() => Equino.create(command)).toThrow();
    });
  });
  
  describe('cambiarEstadoVital', () => {
    it('should allow valid state transition', () => {
      const equino = Equino.create({
        microchip: '032123456789012',
        nombre: 'Relámpago',
        especie: 'Equus_caballus',
        raza: 'Criollo',
        sexo: 'Macho',
        fechaNacimiento: new Date('2020-05-15'),
      });
      
      equino.cambiarEstadoVital('En_Rescate', 'Rescate iniciado');
      
      expect(equino.estadoVital).toBe('En_Rescate');
    });
    
    it('should throw error on invalid state transition', () => {
      const equino = Equino.create({
        microchip: '032123456789012',
        nombre: 'Relámpago',
        especie: 'Equus_caballus',
        raza: 'Criollo',
        sexo: 'Macho',
        fechaNacimiento: new Date('2020-05-15'),
      });
      
      equino.cambiarEstadoVital('Fallecido', 'Muerte natural');
      
      expect(() => {
        equino.cambiarEstadoVital('Activo', 'Error');
      }).toThrow(InvalidEstadoVitalError);
    });
  });
});
```

### 4.2. Integration Testing

**Propósito:** Validar interacción entre componentes.

**Cobertura target:**
- API endpoints: > 85%
- Database operations: > 90%
- External service integrations: > 80%

**Ejemplo:**

```typescript
// equino-api.integration.spec.ts
import request from 'supertest';
import { app } from '../app';
import { TestDatabase } from '../test-utils/test-database';

describe('POST /v1/equinos', () => {
  beforeAll(async () => {
    await TestDatabase.setup();
  });
  
  afterAll(async () => {
    await TestDatabase.teardown();
  });
  
  it('should create an equino with valid data', async () => {
    const response = await request(app)
      .post('/v1/equinos')
      .set('Authorization', 'Bearer valid-jwt-token')
      .set('X-Hayate-Tenant-Id', 'tenant-123')
      .send({
        nombre: 'Relámpago',
        sexo: 'Macho',
        microchip: '032123456789012',
        raza: 'Criollo',
        fecha_nacimiento: '2020-05-15'
      });
    
    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty('id');
    expect(response.body.nombre).toBe('Relámpago');
    expect(response.body.microchip).toBe('032123456789012');
  });
  
  it('should return 400 with invalid microchip', async () => {
    const response = await request(app)
      .post('/v1/equinos')
      .set('Authorization', 'Bearer valid-jwt-token')
      .send({
        nombre: 'Relámpago',
        sexo: 'Macho',
        microchip: '123' // Invalid
      });
    
    expect(response.status).toBe(400);
    expect(response.body.error.code).toBe('VALIDATION_ERROR');
  });
  
  it('should return 409 with duplicate microchip', async () => {
    // Create first equino
    await request(app)
      .post('/v1/equinos')
      .set('Authorization', 'Bearer valid-jwt-token')
      .send({
        nombre: 'Relámpago',
        sexo: 'Macho',
        microchip: '032123456789012'
      });
    
    // Try to create duplicate
    const response = await request(app)
      .post('/v1/equinos')
      .set('Authorization', 'Bearer valid-jwt-token')
      .send({
        nombre: 'Trueno',
        sexo: 'Macho',
        microchip: '032123456789012' // Duplicate
      });
    
    expect(response.status).toBe(409);
    expect(response.body.error.code).toBe('DUPLICATE_RESOURCE');
  });
});
```

### 4.3. E2E Testing

**Propósito:** Validar flujos completos de usuario.

**Cobertura target:**
- Critical user journeys: 100%
- Multi-service workflows: > 90%

**Ejemplo:**

```typescript
// e2e/registro-equino.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Registro de Equino Identificado', () => {
  test('should complete registration flow successfully', async ({ page }) => {
    // 1. Login
    await page.goto('https://app.hayate.io/login');
    await page.fill('[data-testid="email"]', 'coordinador@hayate.io');
    await page.fill('[data-testid="password"]', 'password123');
    await page.click('[data-testid="login-button"]');
    
    // 2. Navigate to registration
    await page.click('[data-testid="registrar-equino-button"]');
    await expect(page).toHaveURL(/.*\/equinos\/nuevo/);
    
    // 3. Fill step 1: Basic data
    await page.fill('[data-testid="nombre"]', 'Relámpago');
    await page.click('[data-testid="sexo-macho"]');
    await page.fill('[data-testid="raza"]', 'Criollo');
    await page.click('[data-testid="next-button"]');
    
    // 4. Fill step 2: Identifiers
    await page.fill('[data-testid="microchip"]', '032123456789012');
    await page.click('[data-testid="next-button"]');
    
    // 5. Fill step 3: Owner
    await page.click('[data-testid="propietario-santuario"]');
    await page.click('[data-testid="next-button"]');
    
    // 6. Review and confirm
    await expect(page.locator('[data-testid="resumen-nombre"]')).toHaveText('Relámpago');
    await expect(page.locator('[data-testid="resumen-microchip"]')).toHaveText('032123456789012');
    await page.click('[data-testid="confirmar-button"]');
    
    // 7. Verify success
    await expect(page.locator('[data-testid="success-message"]')).toBeVisible();
    await expect(page.locator('[data-testid="equino-did"]')).toContainText('did:hayate:');
  });
});
```

### 4.4. Contract Testing

**Propósito:** Validar contratos entre servicios.

**Herramienta:** Pact

**Ejemplo:**

```typescript
// contract/uma-provider.spec.ts
import { PactV3, Matchers } from '@pact-foundation/pact';

const provider = new PactV3({
  consumer: 'MATCH',
  provider: 'UMA',
  port: 8992
});

describe('UMA API Provider', () => {
  describe('GET /v1/equinos/:id', () => {
    beforeAll(() => {
      provider.addInteraction({
        state: 'equino exists with id 550e8400',
        uponReceiving: 'a request to get an equino by id',
        withRequest: {
          method: 'GET',
          path: '/v1/equinos/550e8400-e29b-41d4-a716-446655440000',
          headers: {
            'Authorization': 'Bearer valid-token',
            'X-Hayate-Tenant-Id': 'tenant-123'
          }
        },
        willRespondWith: {
          status: 200,
          headers: {
            'Content-Type': 'application/json'
          },
          body: {
            id: '550e8400-e29b-41d4-a716-446655440000',
            did: Matchers.string('did:hayate:550e8400'),
            nombre: Matchers.string('Relámpago'),
            estado_vital: Matchers.string('Activo')
          }
        }
      });
    });
    
    it('should return the equino', async () => {
      const response = await provider.executeTest((mockserver) => {
        return request(mockserver.url)
          .get('/v1/equinos/550e8400-e29b-41d4-a716-446655440000')
          .set('Authorization', 'Bearer valid-token');
      });
      
      expect(response.status).toBe(200);
      expect(response.body.nombre).toBe('Relámpago');
    });
  });
});
```

### 4.5. Performance Testing

**Propósito:** Validar performance bajo carga.

**Herramienta:** k6

**Ejemplo:**

```javascript
// performance/load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '5m', target: 100 },
    { duration: '20m', target: 100 },
    { duration: '5m', target: 500 },
    { duration: '20m', target: 500 },
    { duration: '5m', target: 0 },
  ],
  thresholds: {
    http_req_duration: ['p(95)<200', 'p(99)<500'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const params = {
    headers: {
      'Authorization': `Bearer ${getAuthToken()}`,
      'X-Hayate-Tenant-Id': 'tenant-123',
    },
  };
  
  const res = http.get('https://api.hayate.io/v1/equinos', params);
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'duration < 200ms': (r) => r.timings.duration < 200,
  });
  
  sleep(1);
}
```

### 4.6. Security Testing

**Propósito:** Validar seguridad del sistema.

**Tipos:**
- **SAST** (Static Application Security Testing): SonarQube, Semgrep
- **DAST** (Dynamic Application Security Testing): OWASP ZAP
- **Penetration Testing**: Manual + automated
- **Dependency Scanning**: Snyk, Dependabot

**Ejemplo:**

```yaml
# .github/workflows/security-test.yml
name: Security Testing

on:
  pull_request:
    branches: [main]

jobs:
  sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run SonarQube Scan
        uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
  
  dast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run OWASP ZAP
        uses: zaproxy/action-baseline@v0.7.0
        with:
          target: 'https://staging-api.hayate.io'
  
  dependency-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Snyk
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

### 4.7. Accessibility Testing

**Propósito:** Validar cumplimiento WCAG 2.1 AA.

**Herramientas:**
- **axe-core**: Automated testing
- **Lighthouse**: Performance + accessibility
- **WAVE**: Visual evaluation
- **Screen readers**: NVDA, JAWS, VoiceOver

**Ejemplo:**

```typescript
// accessibility/a11y.spec.ts
import { test, expect } from '@playwright/test';
import { injectAxe, getAxeResults } from 'axe-playwright';

test.describe('Accessibility Tests', () => {
  test('homepage should comply with WCAG 2.1 AA', async ({ page }) => {
    await page.goto('https://app.hayate.io');
    await injectAxe(page);
    
    const results = await getAxeResults(page);
    
    expect(results.violations).toHaveLength(0);
  });
  
  test('registration form should be keyboard navigable', async ({ page }) => {
    await page.goto('https://app.hayate.io/equinos/nuevo');
    
    // Tab through all interactive elements
    const interactiveElements = await page.$$('a, button, input, select, textarea');
    
    for (const element of interactiveElements) {
      await page.keyboard.press('Tab');
      const focusedElement = await page.evaluate(() => document.activeElement?.tagName);
      expect(focusedElement).toBeDefined();
    }
  });
});
```

---

## 5. Criterios de Aceptación por Tipo de Test

### 5.1. Unit Tests

| Criterio | Target | Validación |
|----------|--------|------------|
| **Code coverage** | > 90% domain, > 85% total | Istanbul, Coverage.py |
| **Branch coverage** | > 85% | Istanbul, Coverage.py |
| **Mutation score** | > 80% | Stryker, PIT |
| **Execution time** | < 2 min total | CI/CD metrics |
| **Flaky tests** | 0 | Test stability tracking |

### 5.2. Integration Tests

| Criterio | Target | Validación |
|----------|--------|------------|
| **API coverage** | > 85% endpoints | Postman, Supertest |
| **Database coverage** | > 90% operations | Testcontainers |
| **External services** | > 80% integrations | WireMock, Nock |
| **Execution time** | < 10 min total | CI/CD metrics |
| **Test isolation** | 100% | No shared state between tests |

### 5.3. E2E Tests

| Criterio | Target | Validación |
|----------|--------|------------|
| **Critical journeys** | 100% coverage | Playwright, Cypress |
| **Browser coverage** | Chrome, Firefox, Safari | Cross-browser testing |
| **Mobile coverage** | iOS, Android | Responsive testing |
| **Execution time** | < 30 min total | CI/CD metrics |
| **Flaky tests** | < 2% | Test stability tracking |

### 5.4. Performance Tests

| Criterio | Target | Validación |
|----------|--------|------------|
| **Latency p95** | < 200ms | k6, Locust |
| **Latency p99** | < 500ms | k6, Locust |
| **Throughput** | > 1000 req/s | k6, Locust |
| **Error rate** | < 0.1% | k6, Locust |
| **Resource usage** | < 70% CPU, < 80% memory | APM tools |

### 5.5. Security Tests

| Criterio | Target | Validación |
|----------|--------|------------|
| **Critical vulnerabilities** | 0 | Snyk, SonarQube |
| **High vulnerabilities** | 0 | Snyk, SonarQube |
| **Medium vulnerabilities** | < 5 | Snyk, SonarQube |
| **OWASP Top 10** | 100% covered | OWASP ZAP |
| **Penetration test** | Annual | Third-party firm |

### 5.6. Accessibility Tests

| Criterio | Target | Validación |
|----------|--------|------------|
| **WCAG 2.1 AA** | 100% compliance | axe-core, Lighthouse |
| **Lighthouse score** | > 95 | Lighthouse CI |
| **Keyboard navigation** | 100% | Manual testing |
| **Screen reader** | 100% compatible | NVDA, VoiceOver |
| **Color contrast** | ≥ 4.5:1 | axe-core |

---

## 6. Testing de Casos de Uso Específicos

### 6.1. Matriz de Testing por UC

| UC ID | Unit Tests | Integration Tests | E2E Tests | BDD Scenarios | Priority |
|-------|-----------|-------------------|-----------|---------------|----------|
| **UMA-01** | 15 | 8 | 3 | 5 | 🔴 Critical |
| **UMA-02** | 12 | 6 | 2 | 4 | 🔴 Critical |
| **UMA-03** | 10 | 5 | 2 | 3 | 🔴 Critical |
| **UMA-04** | 18 | 10 | 4 | 6 | 🔴 Critical |
| **UMA-05** | 8 | 4 | 1 | 2 | 🟡 High |
| **UMA-06** | 10 | 5 | 2 | 3 | 🟡 High |
| **UMA-11** | 15 | 8 | 3 | 5 | 🔴 Critical |
| **UMA-14** | 12 | 6 | 2 | 4 | 🔴 Critical |
| **UMA-15** | 10 | 5 | 2 | 3 | 🔴 Critical |
| **UMA-17** | 20 | 12 | 5 | 8 | 🔴 Critical |
| **UMA-18** | 25 | 15 | 6 | 10 | 🔴 Critical |
| **UMA-20** | 15 | 8 | 3 | 5 | 🔴 Critical |

### 6.2. Testing de UC Crítico: UMA-01 (Registrar Equino Identificado)

**Unit Tests:**

```typescript
// uma-01-register-equino.spec.ts
describe('UMA-01: Registrar Equino Identificado', () => {
  describe('Validaciones', () => {
    it('should validate microchip format (15 digits)', () => {
      const result = MicrochipValidator.validate('032123456789012');
      expect(result.valid).toBe(true);
    });
    
    it('should reject invalid microchip format', () => {
      const result = MicrochipValidator.validate('123');
      expect(result.valid).toBe(false);
      expect(result.errors).toContain('Microchip debe tener 15 dígitos');
    });
    
    it('should validate UELN format', () => {
      const result = UELNValidator.validate('ARG001234567890');
      expect(result.valid).toBe(true);
    });
    
    it('should validate nombre length (1-100 chars)', () => {
      const result = NombreValidator.validate('Relámpago');
      expect(result.valid).toBe(true);
    });
    
    it('should validate sexo enum', () => {
      const result = SexoValidator.validate('Macho');
      expect(result.valid).toBe(true);
    });
  });
  
  describe('Creación de Equino', () => {
    it('should create equino with valid data', async () => {
      const command = {
        nombre: 'Relámpago',
        sexo: 'Macho',
        microchip: '032123456789012',
        raza: 'Criollo',
        fecha_nacimiento: '2020-05-15',
        tenant_id: 'tenant-123'
      };
      
      const result = await equinoService.create(command);
      
      expect(result.success).toBe(true);
      expect(result.equino.did).toBeDefined();
      expect(result.equino.estado_vital).toBe('Activo');
    });
    
    it('should emit EquinoRegistrado event', async () => {
      const command = { /* ... */ };
      
      await equinoService.create(command);
      
      expect(eventPublisher.publish).toHaveBeenCalledWith(
        expect.objectContaining({
          type: 'EquinoRegistrado',
          data: expect.objectContaining({
            nombre: 'Relámpago'
          })
        })
      );
    });
    
    it('should generate DID for new equino', async () => {
      const command = { /* ... */ };
      
      const result = await equinoService.create(command);
      
      expect(result.equino.did).toMatch(/^did:hayate:[0-9a-f-]{36}$/);
    });
  });
});
```

**Integration Tests:**

```typescript
// uma-01-integration.spec.ts
describe('UMA-01 Integration Tests', () => {
  it('should create equino and store in database', async () => {
    const command = {
      nombre: 'Relámpago',
      sexo: 'Macho',
      microchip: '032123456789012',
      tenant_id: 'tenant-123'
    };
    
    const response = await request(app)
      .post('/v1/equinos')
      .send(command);
    
    expect(response.status).toBe(201);
    
    // Verify in database
    const equino = await database.query(
      'SELECT * FROM equinos WHERE id = $1',
      [response.body.id]
    );
    
    expect(equino.rows[0].nombre).toBe('Relámpago');
  });
  
  it('should reject duplicate microchip', async () => {
    // Create first equino
    await request(app)
      .post('/v1/equinos')
      .send({ nombre: 'Relámpago', microchip: '032123456789012' });
    
    // Try to create duplicate
    const response = await request(app)
      .post('/v1/equinos')
      .send({ nombre: 'Trueno', microchip: '032123456789012' });
    
    expect(response.status).toBe(409);
  });
});
```

**BDD Scenarios:**

```gherkin
# uma-01-register-equino.feature
Feature: Registrar Equino Identificado
  Como coordinador de santuario
  Quiero registrar un equino con microchip
  Para tener trazabilidad legal completa

  Scenario: Registro exitoso con microchip válido
    Given un coordinador autenticado
    When registro un equino con microchip "032123456789012"
    And nombre "Relámpago"
    And sexo "Macho"
    Then el equino debe ser creado con estado "Activo"
    And se debe generar un DID válido
    And se debe emitir evento "EquinoRegistrado"

  Scenario: Rechazo por microchip duplicado
    Given un equino existente con microchip "032123456789012"
    When intento registrar otro equino con el mismo microchip
    Then debe retornar error 409
    And el mensaje debe indicar "Microchip ya registrado"

  Scenario: Rechazo por microchip inválido
    When intento registrar un equino con microchip "123"
    Then debe retornar error 400
    And el mensaje debe indicar "Microchip debe tener 15 dígitos"
```

---

## 7. BDD (Behavior-Driven Development)

### 7.1. BDD para Casos de Uso Críticos

**Estructura de escenarios BDD:**

```gherkin
# equino-lifecycle.feature
Feature: Ciclo de Vida del Equino
  Como sistema HAYATE
  Quiero gestionar transiciones de estado vital
  Para mantener trazabilidad completa

  Background:
    Given un equino "Relámpago" con estado "Activo"

  Scenario: Transición válida de Activo a En_Rescate
    When cambio el estado a "En_Rescate"
    And razón "Reporte de maltrato validado"
    Then el estado debe ser "En_Rescate"
    And se debe emitir evento "EstadoVitalCambiado"

  Scenario: Transición inválida de Fallecido a Activo
    Given un equino "Tormenta" con estado "Fallecido"
    When intento cambiar el estado a "Activo"
    Then debe retornar error
    And el mensaje debe indicar "Transición no permitida"

  Scenario: Eutanasia ética con aprobación
    Given un equino con QoL score < 4 por 7 días
    When el veterinario propone eutanasia
    And el AI Ethics Board aprueba
    And el propietario da consentimiento
    Then el estado debe cambiar a "Fallecido"
    And se debe emitir certificado con PQC + LTV
```

### 7.2. Step Definitions

```typescript
// steps/equino-lifecycle.steps.ts
import { Given, When, Then } from '@cucumber/cucumber';
import { expect } from 'chai';

Given('un equino {string} con estado {string}', async function (nombre, estado) {
  this.equino = await equinoRepository.create({
    nombre,
    estado_vital: estado,
    // ... otros campos
  });
});

When('cambio el estado a {string}', async function (nuevoEstado) {
  this.result = await equinoService.cambiarEstadoVital(
    this.equino.id,
    nuevoEstado,
    'Test transition',
    'did:hayate:test-user'
  );
});

Then('el estado debe ser {string}', async function (estadoEsperado) {
  const equino = await equinoRepository.findById(this.equino.id);
  expect(equino.estado_vital).to.equal(estadoEsperado);
});
```

---

## 8. Testing de APIs

### 8.1. OpenAPI Validation

**Herramienta:** openapi-validator

**Ejemplo:**

```typescript
// api-validation.spec.ts
import { validateRequest, validateResponse } from 'openapi-validator';

describe('API Contract Validation', () => {
  it('should validate POST /v1/equinos request', async () => {
    const request = {
      method: 'POST',
      path: '/v1/equinos',
      body: {
        nombre: 'Relámpago',
        sexo: 'Macho',
        microchip: '032123456789012'
      }
    };
    
    const errors = await validateRequest(request, openApiSpec);
    expect(errors).toHaveLength(0);
  });
  
  it('should validate POST /v1/equinos response', async () => {
    const response = {
      status: 201,
      body: {
        id: '550e8400-e29b-41d4-a716-446655440000',
        did: 'did:hayate:550e8400-e29b-41d4-a716-446655440000',
        nombre: 'Relámpago',
        estado_vital: 'Activo'
      }
    };
    
    const errors = await validateResponse(response, openApiSpec);
    expect(errors).toHaveLength(0);
  });
});
```

### 8.2. API Performance Testing

**Herramienta:** k6

**Ejemplo:**

```javascript
// api-performance.spec.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 100,
  duration: '5m',
  thresholds: {
    http_req_duration: ['p(95)<200'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const res = http.get('https://api.hayate.io/v1/equinos', {
    headers: {
      'Authorization': 'Bearer test-token',
    },
  });
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });
}
```

---

## 9. Testing de Eventos de Dominio

### 9.1. Event Schema Validation

**Herramienta:** AJV (Another JSON Schema Validator)

**Ejemplo:**

```typescript
// event-validation.spec.ts
import Ajv from 'ajv';
import { EquinoRegistradoSchema } from '../schemas/equino-registrado.schema';

describe('Event Schema Validation', () => {
  const ajv = new Ajv();
  const validate = ajv.compile(EquinoRegistradoSchema);
  
  it('should validate valid EquinoRegistrado event', () => {
    const event = {
      specversion: '1.0',
      type: 'com.hayate.uma.equino.registrado',
      source: '/tenants/tenant-123/equinos/550e8400',
      id: 'event-123',
      time: '2026-12-10T14:30:00Z',
      data: {
        equino_id: '550e8400-e29b-41d4-a716-446655440000',
        did: 'did:hayate:550e8400-e29b-41d4-a716-446655440000',
        nombre: 'Relámpago',
        sexo: 'Macho',
        estado_vital: 'Activo'
      }
    };
    
    const valid = validate(event);
    expect(valid).toBe(true);
  });
  
  it('should reject invalid event without required fields', () => {
    const event = {
      specversion: '1.0',
      type: 'com.hayate.uma.equino.registrado',
      // Missing required fields
    };
    
    const valid = validate(event);
    expect(valid).toBe(false);
    expect(validate.errors).toBeDefined();
  });
});
```

### 9.2. Event Publishing Tests

```typescript
// event-publishing.spec.ts
describe('Event Publishing', () => {
  it('should publish EquinoRegistrado event to Kafka', async () => {
    const event = {
      type: 'com.hayate.uma.equino.registrado',
      data: { /* ... */ }
    };
    
    await eventPublisher.publish(event);
    
    // Verify event was published
    const consumedEvent = await kafkaConsumer.consume('uma.equinos');
    expect(consumedEvent.type).toBe('com.hayate.uma.equino.registrado');
  });
  
  it('should seal event with PQC in KIZUSHI', async () => {
    const event = { /* ... */ };
    
    await eventPublisher.publish(event);
    
    // Verify event was sealed
    const sealedEvent = await kizushiRepository.findByEventId(event.id);
    expect(sealedEvent.firmaPQC).toBeDefined();
    expect(sealedEvent.ltvArchiveRef).toBeDefined();
  });
});
```

---

## 10. Testing de Seguridad y Privacidad

### 10.1. Security Testing

**SAST (Static Application Security Testing):**

```yaml
# .github/workflows/sast.yml
name: SAST

on:
  pull_request:
    branches: [main]

jobs:
  sonarqube:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: SonarQube Scan
        uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
  
  semgrep:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Semgrep Scan
        uses: returntocorp/semgrep-action@v1
        with:
          config: >-
            p/security-audit
            p/owasp-top-ten
```

**DAST (Dynamic Application Security Testing):**

```yaml
# .github/workflows/dast.yml
name: DAST

on:
  deployment:
    environments: [staging]

jobs:
  owasp-zap:
    runs-on: ubuntu-latest
    steps:
      - name: OWASP ZAP Scan
        uses: zaproxy/action-baseline@v0.7.0
        with:
          target: 'https://staging-api.hayate.io'
          rules_file_name: 'zap-rules.tsv'
```

### 10.2. Privacy Testing

**GDPR Compliance Testing:**

```typescript
// privacy/gdpr-compliance.spec.ts
describe('GDPR Compliance', () => {
  it('should anonymize PII in public profiles', async () => {
    const equino = await equinoRepository.findById('550e8400');
    
    const publicProfile = await publicationFirewall.sanitize(equino);
    
    expect(publicProfile.microchip).not.toBe(equino.microchip);
    expect(publicProfile.microchip).toMatch(/032\*\*\*\*012/);
  });
  
  it('should enforce consent before data processing', async () => {
    const consent = await consentRepository.findByActor('did:hayate:user-123');
    
    expect(consent.granted).toBe(true);
    expect(consent.purposes).toContain('data_processing');
  });
  
  it('should support right to be forgotten', async () => {
    const actorDID = 'did:hayate:user-123';
    
    await rightToBeForgottenService.execute(actorDID);
    
    const userData = await userRepository.findById(actorDID);
    expect(userData).toBeNull();
  });
});
```

---

## 11. Testing de Performance

### 11.1. Load Testing

**Herramienta:** k6

**Escenarios:**

```javascript
// performance/load-scenarios.js
export const options = {
  scenarios: {
    // Scenario 1: Steady load
    steady_load: {
      executor: 'constant-vus',
      vus: 100,
      duration: '10m',
    },
    
    // Scenario 2: Ramp up
    ramp_up: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '5m', target: 500 },
        { duration: '10m', target: 500 },
        { duration: '5m', target: 0 },
      ],
    },
    
    // Scenario 3: Spike
    spike: {
      executor: 'ramping-arrival-rate',
      startRate: 10,
      timeUnit: '1s',
      preAllocatedVUs: 100,
      stages: [
        { duration: '2m', target: 1000 },
        { duration: '5m', target: 1000 },
        { duration: '2m', target: 10 },
      ],
    },
  },
};
```

### 11.2. Stress Testing

**Objetivo:** Encontrar punto de ruptura del sistema.

```javascript
// performance/stress-test.js
export const options = {
  stages: [
    { duration: '10m', target: 1000 },  // Normal load
    { duration: '10m', target: 2000 },  // High load
    { duration: '10m', target: 5000 },  // Very high load
    { duration: '10m', target: 10000 }, // Extreme load
    { duration: '10m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed: ['rate<0.05'],
  },
};
```

### 11.3. Endurance Testing

**Objetivo:** Detectar memory leaks y degradation.

```javascript
// performance/endurance-test.js
export const options = {
  stages: [
    { duration: '1h', target: 100 },   // Warm up
    { duration: '6h', target: 100 },   // Sustained load
    { duration: '1h', target: 0 },     // Cool down
  ],
  thresholds: {
    http_req_duration: ['p(95)<200'],
    http_req_failed: ['rate<0.01'],
  },
};
```

---

## 12. Testing de Accesibilidad

### 12.1. Automated Accessibility Testing

**Herramienta:** axe-core

**Ejemplo:**

```typescript
// accessibility/axe-tests.spec.ts
import { configureAxe, toHaveNoViolations } from 'jest-axe';

const axe = configureAxe({
  rules: {
    // Disable specific rules if needed
    'color-contrast': { enabled: true },
  },
});

expect.extend(toHaveNoViolations);

describe('Accessibility Tests', () => {
  it('should have no accessibility violations on homepage', async () => {
    const { container } = render(<HomePage />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });
  
  it('should have no accessibility violations on registration form', async () => {
    const { container } = render(<RegistrationForm />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });
});
```

### 12.2. Manual Accessibility Testing

**Checklist:**

- [ ] Keyboard navigation works for all interactive elements
- [ ] Focus is visible on all interactive elements
- [ ] Screen reader announces all content correctly
- [ ] Color contrast meets WCAG 2.1 AA (≥ 4.5:1)
- [ ] Text can be resized up to 200% without loss of content
- [ ] All images have alt text
- [ ] Forms have associated labels
- [ ] Error messages are announced by screen readers
- [ ] Skip links are present and functional
- [ ] ARIA roles and attributes are used correctly

---

## 13. CI/CD Integration

### 13.1. Quality Gates

```yaml
# .github/workflows/quality-gates.yml
name: Quality Gates

on:
  pull_request:
    branches: [main, develop]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:coverage
      - name: Check coverage threshold
        run: |
          coverage=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
          if (( $(echo "$coverage < 85" | bc -l) )); then
            echo "❌ Coverage $coverage% < 85%"
            exit 1
          fi
  
  integration-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: hayate_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:integration
  
  e2e-tests:
    runs-on: ubuntu-latest
    needs: integration-tests
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:e2e
  
  security-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    steps:
      - uses: actions/checkout@v4
      - name: Run Snyk
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      - name: Run OWASP ZAP
        uses: zaproxy/action-baseline@v0.7.0
        with:
          target: 'https://staging-api.hayate.io'
  
  accessibility-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:a11y
  
  performance-tests:
    runs-on: ubuntu-latest
    needs: integration-tests
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: grafana/k6-action@v0.3.1
        with:
          filename: tests/performance/load-test.js
```

### 13.2. Quality Gate Criteria

| Gate | Criterio | Acción si Falla |
|------|----------|-----------------|
| **Unit Tests** | 100% passing | Bloquea merge |
| **Code Coverage** | > 85% | Bloquea merge |
| **Integration Tests** | 100% passing | Bloquea merge |
| **E2E Tests** | 100% critical flows passing | Bloquea deploy |
| **Security Scan** | 0 critical/high vulnerabilities | Bloquea merge |
| **Accessibility** | 0 WCAG violations | Bloquea merge |
| **Performance** | p95 < 200ms | Alerta, no bloquea |

---

## 14. Métricas de Calidad

### 14.1. KPIs de Testing

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Code coverage** | > 85% | Istanbul, Coverage.py | Cada PR |
| **Branch coverage** | > 80% | Istanbul, Coverage.py | Cada PR |
| **Mutation score** | > 75% | Stryker, PIT | Semanal |
| **Test execution time** | < 10 min total | CI/CD metrics | Cada PR |
| **Flaky test rate** | < 2% | Test stability tracking | Semanal |
| **Bug escape rate** | < 5% | Production incidents / Total bugs | Mensual |
| **Test automation rate** | > 95% | Automated tests / Total tests | Mensual |
| **Accessibility score** | 100/100 | Lighthouse, axe-core | Cada PR |
| **Performance p95** | < 200ms | k6, APM | Semanal |
| **Security vulnerabilities** | 0 critical/high | Snyk, SonarQube | Cada PR |

### 14.2. Dashboard de Calidad

```typescript
// quality-dashboard.ts
interface QualityDashboard {
  coverage: {
    lines: number; // percentage
    branches: number;
    functions: number;
    statements: number;
  };
  tests: {
    total: number;
    passing: number;
    failing: number;
    skipped: number;
    flaky: number;
  };
  performance: {
    p50: number; // ms
    p95: number;
    p99: number;
    errorRate: number; // percentage
  };
  security: {
    criticalVulnerabilities: number;
    highVulnerabilities: number;
    mediumVulnerabilities: number;
    lowVulnerabilities: number;
  };
  accessibility: {
    wcagCompliance: number; // percentage
    lighthouseScore: number;
    violations: number;
  };
  lastUpdated: Date;
}
```

---

## 15. Herramientas y Frameworks

### 15.1. Toolchain de Testing

| Categoría | Herramienta | Uso | Lenguaje |
|-----------|-------------|-----|----------|
| **Unit Testing** | Jest, Pytest, JUnit | Unit tests | TypeScript, Python, Java |
| **Integration Testing** | Testcontainers, Supertest | Database, API integration | TypeScript, Python |
| **E2E Testing** | Playwright, Cypress | Browser automation | TypeScript |
| **Contract Testing** | Pact, Spring Cloud Contract | API contracts | TypeScript, Java |
| **Performance Testing** | k6, Locust, Gatling | Load, stress, spike tests | JavaScript, Python, Java |
| **Security Testing** | Snyk, SonarQube, OWASP ZAP | SAST, DAST, dependency scan | Multi-language |
| **Accessibility Testing** | axe-core, Lighthouse, WAVE | WCAG compliance | JavaScript |
| **BDD** | Cucumber, Jest Cucumber | Behavior-driven tests | TypeScript, Java |
| **Mutation Testing** | Stryker, PIT | Test quality validation | TypeScript, Java |
| **Coverage** | Istanbul, Coverage.py | Code coverage reporting | TypeScript, Python |
| **Mocking** | Jest mocks, WireMock, Nock | Service mocking | TypeScript, Java |
| **CI/CD** | GitHub Actions, GitLab CI | Test automation | YAML |

### 15.2. Configuración de Herramientas

**Jest Configuration:**

```javascript
// jest.config.js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  roots: ['<rootDir>/src', '<rootDir>/tests'],
  testMatch: ['**/*.spec.ts', '**/*.test.ts'],
  collectCoverage: true,
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/index.ts',
    '!src/**/__tests__/**'
  ],
  coverageDirectory: 'coverage',
  coverageReporters: ['text', 'lcov', 'clover', 'html'],
  coverageThresholds: {
    global: {
      branches: 85,
      functions: 90,
      lines: 90,
      statements: 90
    },
    'src/domain/**': {
      branches: 95,
      functions: 95,
      lines: 95,
      statements: 95
    },
    'src/crypto/**': {
      branches: 100,
      functions: 100,
      lines: 100,
      statements: 100
    }
  }
};
```

**Playwright Configuration:**

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  timeout: 30000,
  retries: 2,
  use: {
    baseURL: 'https://app.hayate.io',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: { browserName: 'chromium' },
    },
    {
      name: 'firefox',
      use: { browserName: 'firefox' },
    },
    {
      name: 'webkit',
      use: { browserName: 'webkit' },
    },
  ],
});
```

---

## 16. ADRs de Testing

### 16.1. ADR-TEST-UMA-001: Pirámide de Testing 80/15/5

- **Estado**: Aceptado
- **Contexto:** Necesidad de balance entre velocidad de feedback y cobertura de testing.
- **Decisión:** Implementar pirámide con 80% unit tests, 15% integration tests, 5% E2E tests.
- **Consecuencias:**
  - ✅ Fast feedback loop (< 2 min para unit tests)
  - ✅ High coverage de business logic
  - ✅ E2E tests focados en critical user journeys
  - ⚠️ Requiere disciplina de equipo para mantener proporción
  - ⚠️ Integration tests pueden ser lentos con Testcontainers
  - ⚠️ E2E tests requieren mantenimiento constante

### 16.2. ADR-TEST-UMA-002: BDD Obligatorio para UCs Críticos

- **Estado**: Aceptado
- **Contexto:** Los 12 UCs críticos del MVP requieren validación exhaustiva con lenguaje de negocio.
- **Decisión:** Implementar BDD con Gherkin syntax para todos los UCs de prioridad crítica.
- **Consecuencias:**
  - ✅ Validación con lenguaje de negocio
  - ✅ Documentación viva de requisitos
  - ✅ Facilita collaboration entre negocio y tech
  - ⚠️ Overhead de escribir escenarios BDD
  - ⚠️ Requiere mantenimiento de escenarios
  - ⚠️ Curva de aprendizaje de Gherkin

### 16.3. ADR-TEST-UMA-003: Contract Testing con Pact para Microservicios

- **Estado**: Aceptado
- **Contexto:** 17 motores interactúan entre sí; cambios en uno pueden romper consumidores.
- **Decisión:** Implementar Pact contract testing para todas las integraciones entre motores.
- **Consecuencias:**
  - ✅ Detección temprana de breaking changes
  - ✅ Consumer-driven contracts
  - ✅ Pact broker para versionado de contratos
  - ⚠️ Complejidad de setup inicial
  - ⚠️ Requiere cultura de contract-first
  - ⚠️ Overhead de mantenimiento de contratos

### 16.4. ADR-TEST-UMA-004: Performance Testing Continuo en CI/CD

- **Estado**: Aceptado
- **Contexto:** Performance degradation puede pasar desapercibida sin testing continuo.
- **Decisión:** Integrar k6 en CI/CD para performance testing en cada deploy a staging.
- **Consecuencias:**
  - ✅ Detección temprana de performance regressions
  - ✅ Performance budgets automatizados
  - ✅ Historical performance tracking
  - ⚠️ Requiere infraestructura de load testing
  - ⚠️ Tests pueden ser lentos (30-60 min)
  - ⚠️ Necesita mantenimiento de scripts de load

### 16.5. ADR-TEST-UMA-005: Security Testing en Cada PR

- **Estado**: Aceptado
- **Contexto:** Vulnerabilidades de seguridad deben detectarse antes de merge.
- **Decisión:** Integrar SAST (SonarQube, Semgrep) y DAST (OWASP ZAP) en CI/CD.
- **Consecuencias:**
  - ✅ Detección temprana de vulnerabilidades
  - ✅ Prevención de código inseguro en production
  - ✅ Compliance con security policies
  - ⚠️ Puede bloquear PRs legítimos (false positives)
  - ⚠️ Requiere mantenimiento de reglas y excepciones
  - ⚠️ Costo de herramientas comerciales

### 16.6. ADR-TEST-UMA-006: Accessibility Testing Automated en CI/CD

- **Estado**: Aceptado
- **Contexto:** WCAG 2.1 AA es requisito legal y ético; no puede depender de audits manuales anuales.
- **Decisión:** Integrar axe-core y Lighthouse CI en pipeline para validar accessibility en cada PR.
- **Consecuencias:**
  - ✅ Detección temprana de issues de accesibilidad
  - ✅ Compliance continuo con WCAG 2.1 AA
  - ✅ Reducción de deuda técnica de accessibility
  - ⚠️ Falsos positivos requieren tuning
  - ⚠️ No cubre 100% de WCAG (requiere testing manual complementario)
  - ⚠️ Puede ralentizar pipeline si hay muchas violaciones

### 16.7. ADR-TEST-UMA-007: Mutation Testing para Validar Calidad de Tests

- **Estado**: Aceptado
- **Contexto:** Code coverage alto no garantiza tests de calidad; mutation testing valida efectividad.
- **Decisión:** Implementar Stryker (TypeScript) y PIT (Java) para mutation testing en componentes críticos.
- **Consecuencias:**
  - ✅ Validación de calidad de tests
  - ✅ Detección de tests débiles
  - ✅ Mejor confidence en test suite
  - ⚠️ Mutation testing es lento (30-60 min)
  - ⚠️ Requiere configuración cuidadosa de mutadores
  - ⚠️ Posible resistencia de equipo por complejidad

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | Entidades a testear |
| `02_Equine_Lifecycle_State_Model.md` | Máquina de estados a testear |
| `03_Business_Rules_Catalog.md` | Reglas de negocio a validar |
| `06_API_Contract_OpenAPI.md` | APIs a testear |
| `07_Domain_Events_Contract.md` | Eventos a testear |
| `08_SHUGO_Authorization_Matrix.md` | Autorización a testear |
| `09_NFR_and_Performance_Targets.md` | Performance targets a validar |
| `10_Privacy_Retention_LegalHold.md` | Privacidad a testear |
| `12_UX_Flows_and_Wireframes.md` | UX y accessibility a testear |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `Testing_Strategy.md` (E) | Estrategia global de testing |
| `09_Cryptographic_Standards.md` (G) | Testing criptográfico |
| `10_AI_Ethics_Standards.md` (G) | Testing de ética en IA |
| `11_Privacy_Framework.md` (G) | Testing de privacidad |

### 17.3. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **ISTQB** | ISTQB | https://www.istqb.org/ | Testing certification |
| **TDD** | Agile Alliance | https://www.agilealliance.org/ | Test-driven development |
| **BDD** | Cucumber | https://cucumber.io/ | Behavior-driven development |
| **Pact** | Pact Foundation | https://pact.io/ | Contract testing |
| **OWASP Top 10** | OWASP | https://owasp.org/www-project-top-ten/ | Security testing |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accessibility testing |
| **k6** | Grafana | https://k6.io/ | Performance testing |
| **Playwright** | Microsoft | https://playwright.dev/ | E2E testing |
| **Jest** | Meta | https://jestjs.io/ | Unit testing |
| **Testcontainers** | Testcontainers | https://testcontainers.com/ | Integration testing |

### 17.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Unit Testing** | Jest, Pytest, JUnit | Component testing |
| **Integration Testing** | Testcontainers, Supertest | Service integration |
| **E2E Testing** | Playwright, Cypress | User journey testing |
| **Contract Testing** | Pact, Spring Cloud Contract | API contract validation |
| **Performance Testing** | k6, Locust, Gatling | Load and stress testing |
| **Security Testing** | OWASP ZAP, Snyk, Semgrep | Vulnerability scanning |
| **Accessibility Testing** | axe-core, Lighthouse | WCAG compliance |
| **BDD** | Cucumber, Jest Cucumber | Behavior-driven tests |
| **Mutation Testing** | Stryker, PIT | Test quality validation |
| **Coverage** | Istanbul, Coverage.py | Coverage reporting |
| **CI/CD** | GitHub Actions, GitLab CI | Test automation |
| **Monitoring** | Datadog, New Relic | Performance monitoring |

---

## 18. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Test Strategy and Acceptance con 10 principios, pirámide 80/15/5, 7 tipos de testing, criterios de aceptación, testing de 20 UCs, BDD, API testing, event testing, security testing, performance testing, accessibility testing, CI/CD integration, métricas, herramientas y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Test templates por tipo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/test-templates/`)
- **Anexo B:** BDD scenarios library (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/bdd-scenarios/`)
- **Anexo C:** Performance test scripts (k6) (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/performance-tests/`)
- **Anexo D:** Security test runbooks (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/security-tests/`)
- **Anexo E:** Accessibility test checklist (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/accessibility-checklist.md`)
- **Anexo F:** Pact contract examples (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/pact-contracts/`)
- **Anexo G:** Coverage reports dashboard (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/coverage-dashboard.md`)
- **Anexo H:** ISTQB Foundation Level Syllabus (`https://www.istqb.org/downloads/send/9-foundation-2018.html`)
- **Anexo I:** BDD Introduction (Dan North) (`https://dannorth.net/introducing-bdd/`)
- **Anexo J:** Pact Documentation (`https://docs.pact.io/`)
- **Anexo K:** OWASP Testing Guide (`https://owasp.org/www-project-web-security-testing-guide/`)
- **Anexo L:** WCAG 2.1 Guidelines (`https://www.w3.org/TR/WCAG21/`)
- **Anexo M:** k6 Documentation (`https://k6.io/docs/`)
- **Anexo N:** Playwright Documentation (`https://playwright.dev/docs/intro`)

---

<div align="center">
<i>馬 — "Caballo" — Testing exhaustivo como pilar de calidad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🧪 Este documento contiene la estrategia de testing y criterios de aceptación del motor UMA. Acceso obligatorio para QA Leads, Test Engineers y desarrolladores.</i>
</div>