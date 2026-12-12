# Testing Strategy — Estrategia de Testing HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** E_Calidad_Diseño  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estrategia de Testing — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por QA Leads, SREs, Security Engineers, auditores de compliance y equipos de desarrollo  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Testing](#2-principios-de-testing)
- [3. Testing Pyramid](#3-testing-pyramid)
- [4. Unit Testing](#4-unit-testing)
- [5. Integration Testing](#5-integration-testing)
- [6. End-to-End (E2E) Testing](#6-end-to-end-e2e-testing)
- [7. Behavior-Driven Development (BDD)](#7-behavior-driven-development-bdd)
- [8. Contract Testing](#8-contract-testing)
- [9. Performance Testing](#9-performance-testing)
- [10. Security Testing](#10-security-testing)
- [11. Chaos Engineering](#11-chaos-engineering)
- [12. PQC y Cryptographic Testing](#12-pqc-y-cryptographic-testing)
- [13. Edge y Offline Testing](#13-edge-y-offline-testing)
- [14. Accessibility Testing](#14-accessibility-testing)
- [15. Coverage Targets](#15-coverage-targets)
- [16. Test Data Management](#16-test-data-management)
- [17. CI/CD Integration](#17-cicd-integration)
- [18. ADRs de Testing](#18-adrs-de-testing)
- [19. Referencias Cruzadas](#19-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Testing Strategy** define el enfoque completo de pruebas para el ecosistema HAYATE, abarcando desde tests unitarios hasta chaos engineering en producción. Es el documento que garantiza que los ~3.800 archivos distribuidos en 15 EPICs y 251 casos de uso funcionen correctamente, sean seguros, performantes y resilientes ante fallos.

### 1.2. Alcance

Esta estrategia cubre:

- ✅ **Unit Testing**: Pruebas aisladas de componentes individuales
- ✅ **Integration Testing**: Pruebas de interacción entre componentes
- ✅ **End-to-End (E2E) Testing**: Pruebas de flujos completos de usuario
- ✅ **Behavior-Driven Development (BDD)**: Pruebas basadas en comportamiento
- ✅ **Contract Testing**: Pruebas de contratos entre servicios (Pact)
- ✅ **Performance Testing**: Load, stress, spike y endurance testing
- ✅ **Security Testing**: SAST, DAST, penetration testing, vulnerability scanning
- ✅ **Chaos Engineering**: Inyección de fallos controlados en producción
- ✅ **PQC Testing**: Validación de criptografía post-cuántica
- ✅ **Edge/Offline Testing**: Pruebas de funcionalidad sin conectividad
- ✅ **Accessibility Testing**: Validación de WCAG 2.1 AA
- ✅ **Test Data Management**: Generación y gestión de datos de prueba
- ✅ **CI/CD Integration**: Automatización de tests en pipelines

### 1.3. Principios de Testing

1. **Shift-Left Testing**: Las pruebas comienzan desde el diseño, no al final del desarrollo.
2. **Test Pyramid**: Más tests unitarios que de integración, más de integración que E2E.
3. **Automation First**: Todo test repetible debe estar automatizado.
4. **Fast Feedback**: Los tests deben ejecutarse en < 10 minutos para dar feedback rápido.
5. **Reliable Tests**: Tests deterministas, sin flaky tests.
6. **Maintainable Tests**: Tests legibles, con buen diseño y documentación.
7. **Business Value**: Los tests validan comportamiento de negocio, no implementación.
8. **Security by Testing**: Security testing integrado en cada fase del desarrollo.

---

## 2. Principios de Testing

### 2.1. Los 10 Principios de Testing HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **T1** | **Test Early, Test Often** | Las pruebas comienzan en el diseño y se ejecutan en cada commit | TDD, pre-commit hooks |
| **T2** | **Automate Everything** | Si un test se ejecuta más de una vez, debe estar automatizado | CI/CD pipelines |
| **T3** | **Test Behavior, Not Implementation** | Los tests validan qué hace el sistema, no cómo lo hace | BDD, contract testing |
| **T4** | **Fast Feedback Loop** | Los tests deben ejecutarse en < 10 minutos | Parallel execution, test optimization |
| **T5** | **Reliable and Deterministic** | Los tests deben ser consistentes, sin flaky tests | Test isolation, mocking |
| **T6** | **Maintainable and Readable** | Los tests deben ser fáciles de entender y mantener | Clean code, documentation |
| **T7** | **Business Value Focus** | Los tests validan requisitos de negocio, no detalles técnicos | BDD scenarios |
| **T8** | **Security Integrated** | Security testing en cada fase del desarrollo | SAST, DAST, dependency scanning |
| **T9** | **Performance as Requirement** | Performance testing es obligatorio, no opcional | Load testing en CI/CD |
| **T10** | **Chaos by Design** | La resiliencia se prueba inyectando fallos controlados | Chaos engineering |

### 2.2. Comparación: Testing Tradicional vs. HAYATE

| Aspecto | Testing Tradicional | Testing HAYATE |
|---------|---------------------|----------------|
| **Fase de testing** | Al final del sprint | Shift-left, desde el diseño |
| **Automatización** | 50-70% | > 95% |
| **Cobertura** | Code coverage > 80% | Code + business + security coverage |
| **Performance** | Test trimestral | Continuous performance testing |
| **Security** | Pen test anual | SAST/DAST en cada PR |
| **Chaos** | No se hace | Chaos engineering trimestral |
| **PQC** | No existe | Testing criptográfico obligatorio |
| **Edge/Offline** | No se prueba | Testing offline-first nativo |
| **Accessibility** | Audit anual | Automated en CI/CD |
| **Test data** | Datos hardcoded | Synthetic data + anonymization |

---

## 3. Testing Pyramid

### 3.1. Pirámide de Testing HAYATE

```plantuml
@startuml Testing_Pyramid
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Pirámide de Testing — HAYATE (疾風)

rectangle "🔺 E2E Tests (5%)\n(Flujos completos de usuario)" as E2E {
    rectangle "Critical user journeys" as E2E1
    rectangle "Multi-service workflows" as E2E2
    rectangle "Real browser testing" as E2E3
}

rectangle "🔺 Integration Tests (15%)\n(Interacción entre componentes)" as Integration {
    rectangle "API contract tests" as Int1
    rectangle "Database integration" as Int2
    rectangle "External service mocks" as Int3
    rectangle "Event-driven tests" as Int4
}

rectangle "🔺 Unit Tests (80%)\n(Componentes aislados)" as Unit {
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

### 3.2. Distribución de Tests por Tipo

| Tipo de Test | % del Total | Cantidad Estimada | Frecuencia de Ejecución | Duración |
|--------------|-------------|-------------------|------------------------|----------|
| **Unit Tests** | 80% | ~8,000 tests | Cada commit | < 2 min |
| **Integration Tests** | 15% | ~1,500 tests | Cada PR | < 10 min |
| **E2E Tests** | 5% | ~500 tests | Cada deploy | < 30 min |
| **Performance Tests** | — | ~200 scenarios | Semanal | < 60 min |
| **Security Tests** | — | ~300 scans | Cada PR | < 15 min |
| **Chaos Tests** | — | ~50 experiments | Trimestral | < 120 min |
| **Accessibility Tests** | — | ~1,000 checks | Cada PR | < 5 min |
| **PQC Tests** | — | ~100 cryptographic tests | Cada cambio criptográfico | < 10 min |

---

## 4. Unit Testing

### 4.1. Principios de Unit Testing

1. **Aislamiento**: Cada test prueba una unidad en aislamiento, sin dependencias externas.
2. **Determinismo**: Los tests producen el mismo resultado independientemente del orden de ejecución.
3. **Rapidez**: Cada test unitario debe ejecutarse en < 100ms.
4. **Legibilidad**: El nombre del test describe el comportamiento esperado.
5. **Maintainability**: Los tests son fáciles de mantener y refactorizar.

### 4.2. Estructura de un Test Unitario (AAA Pattern)

```typescript
// AAA Pattern: Arrange, Act, Assert
describe('EquinoService', () => {
  describe('registrarEquino', () => {
    it('debería registrar un equino con microchip válido', async () => {
      // Arrange
      const equinoData = {
        microchip: '012345678901234',
        nombre: 'Relámpago',
        especie: 'Equus caballus',
        raza: 'Criollo',
        sexo: 'Macho',
        fechaNacimiento: '2020-05-15'
      };
      
      const mockRepository = {
        findByMicrochip: jest.fn().mockResolvedValue(null),
        save: jest.fn().mockResolvedValue({ id: 'uuid-123', ...equinoData })
      };
      
      const service = new EquinoService(mockRepository);
      
      // Act
      const result = await service.registrarEquino(equinoData);
      
      // Assert
      expect(result).toBeDefined();
      expect(result.id).toBe('uuid-123');
      expect(result.microchip).toBe('012345678901234');
      expect(mockRepository.findByMicrochip).toHaveBeenCalledWith('012345678901234');
      expect(mockRepository.save).toHaveBeenCalledWith(expect.objectContaining(equinoData));
    });
    
    it('debería lanzar error si el microchip ya está registrado', async () => {
      // Arrange
      const equinoData = { microchip: '012345678901234', nombre: 'Relámpago' };
      const existingEquino = { id: 'uuid-456', ...equinoData };
      
      const mockRepository = {
        findByMicrochip: jest.fn().mockResolvedValue(existingEquino)
      };
      
      const service = new EquinoService(mockRepository);
      
      // Act & Assert
      await expect(service.registrarEquino(equinoData))
        .rejects
        .toThrow('Equino con microchip 012345678901234 ya está registrado');
    });
  });
});
```

### 4.3. Testing de Dominio con DDD

```typescript
describe('Equino Aggregate Root', () => {
  describe('cambiarEstadoVital', () => {
    it('debería permitir transición de Activo a En_Rescate', () => {
      // Arrange
      const equino = Equino.create({
        id: 'uuid-123',
        microchip: '012345678901234',
        estadoVital: 'Activo'
      });
      
      // Act
      equino.cambiarEstadoVital('En_Rescate', 'Rescate iniciado');
      
      // Assert
      expect(equino.estadoVital).toBe('En_Rescate');
      expect(equino.eventosDeDominio).toHaveLength(1);
      expect(equino.eventosDeDominio[0]).toBeInstanceOf(EstadoVitalCambiado);
    });
    
    it('debería rechazar transición inválida de Fallecido a Activo', () => {
      // Arrange
      const equino = Equino.create({
        id: 'uuid-123',
        microchip: '012345678901234',
        estadoVital: 'Fallecido'
      });
      
      // Act & Assert
      expect(() => {
        equino.cambiarEstadoVital('Activo', 'Error');
      }).toThrow('Transición de estado no permitida: Fallecido → Activo');
    });
  });
});
```

### 4.4. Mocking y Stubbing

**Herramientas recomendadas:**

| Lenguaje | Framework | Mocking Library |
|----------|-----------|-----------------|
| **TypeScript/Node.js** | Jest, Vitest | Jest mocks, TS-Mockito |
| **Python** | Pytest, Unittest | unittest.mock, pytest-mock |
| **Go** | Testing package | Testify, GoMock |
| **Java** | JUnit 5 | Mockito, MockK |

**Ejemplo de Mock con Jest:**

```typescript
// Mock de servicio externo
jest.mock('../services/SHUGOService', () => ({
  SHUGOService: jest.fn().mockImplementation(() => ({
    validarToken: jest.fn().mockResolvedValue({
      valido: true,
      usuario: { id: 'user-123', rol: 'Veterinario' }
    }),
    obtenerPermisos: jest.fn().mockResolvedValue(['equino:leer', 'equino:escribir'])
  }))
}));

// Mock de base de datos
const mockDB = {
  query: jest.fn().mockResolvedValue({ rows: [] }),
  transaction: jest.fn().mockImplementation((callback) => callback(mockDB))
};
```

---

## 5. Integration Testing

### 5.1. Tipos de Integration Tests

| Tipo | Descripción | Ejemplo en HAYATE | Herramienta |
|------|-------------|-------------------|-------------|
| **Database Integration** | Tests con base de datos real | CRUD de equinos en PostgreSQL | Testcontainers |
| **API Integration** | Tests de endpoints HTTP | POST /v1/equinos | Supertest, HTTPX |
| **Event-Driven Integration** | Tests de pub/sub | Eventos de KIZUSHI | Kafka Testcontainers |
| **External Service Integration** | Tests con servicios externos | SENASA API, FEI API | WireMock, Nock |
| **Cache Integration** | Tests con Redis | Cache de perfiles de equinos | Redis Testcontainers |
| **File Storage Integration** | Tests con S3/MinIO | Upload de fotos de equinos | MinIO Testcontainers |

### 5.2. Testcontainers para Integration Testing

```typescript
// Docker Compose para tests de integración
const postgresContainer = new PostgreSqlContainer('postgres:15-alpine')
  .withDatabase('hayate_test')
  .withUsername('test_user')
  .withPassword('test_password');

const redisContainer = new RedisContainer('redis:7-alpine');

const kafkaContainer = new KafkaContainer('confluentinc/cp-kafka:7.5.0');

beforeAll(async () => {
  await postgresContainer.start();
  await redisContainer.start();
  await kafkaContainer.start();
  
  // Configurar conexiones
  process.env.DATABASE_URL = postgresContainer.getConnectionUri();
  process.env.REDIS_URL = redisContainer.getConnectionString();
  process.env.KAFKA_BROKERS = kafkaContainer.getBootstrapServers();
  
  // Ejecutar migraciones
  await runMigrations();
});

afterAll(async () => {
  await postgresContainer.stop();
  await redisContainer.stop();
  await kafkaContainer.stop();
});

describe('EquinoRepository Integration Tests', () => {
  it('debería persistir y recuperar un equino', async () => {
    const repository = new EquinoRepository();
    
    const equino = await repository.save({
      microchip: '012345678901234',
      nombre: 'Relámpago',
      especie: 'Equus caballus'
    });
    
    const retrieved = await repository.findById(equino.id);
    
    expect(retrieved).toBeDefined();
    expect(retrieved.microchip).toBe('012345678901234');
  });
});
```

### 5.3. API Integration Testing

```typescript
import request from 'supertest';
import { app } from '../app';

describe('POST /v1/equinos', () => {
  it('debería crear un equino con datos válidos', async () => {
    const response = await request(app)
      .post('/v1/equinos')
      .set('Authorization', 'Bearer valid-jwt-token')
      .set('X-Hayate-Tenant-Id', 'tenant-123')
      .send({
        microchip: '012345678901234',
        nombre: 'Relámpago',
        especie: 'Equus caballus',
        raza: 'Criollo',
        sexo: 'Macho',
        fechaNacimiento: '2020-05-15'
      });
    
    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty('id');
    expect(response.body.microchip).toBe('012345678901234');
    expect(response.body.nombre).toBe('Relámpago');
  });
  
  it('debería retornar 400 con datos inválidos', async () => {
    const response = await request(app)
      .post('/v1/equinos')
      .set('Authorization', 'Bearer valid-jwt-token')
      .send({
        microchip: '123', // Inválido: debe tener 15 dígitos
        nombre: ''
      });
    
    expect(response.status).toBe(400);
    expect(response.body.error.code).toBe('VALIDATION_ERROR');
  });
  
  it('debería retornar 409 si el microchip ya existe', async () => {
    // Crear primer equino
    await request(app)
      .post('/v1/equinos')
      .set('Authorization', 'Bearer valid-jwt-token')
      .send({
        microchip: '012345678901234',
        nombre: 'Relámpago'
      });
    
    // Intentar crear equino duplicado
    const response = await request(app)
      .post('/v1/equinos')
      .set('Authorization', 'Bearer valid-jwt-token')
      .send({
        microchip: '012345678901234',
        nombre: 'Trueno'
      });
    
    expect(response.status).toBe(409);
    expect(response.body.error.code).toBe('DUPLICATE_RESOURCE');
  });
});
```

---

## 6. End-to-End (E2E) Testing

### 6.1. Critical User Journeys

**Flujos críticos a testear:**

| Flujo | Descripción | Prioridad | Frecuencia |
|-------|-------------|-----------|------------|
| **Registro de equino** | Crear equino con microchip, DID y VC | 🔴 Crítica | Cada deploy |
| **Rescate en campo** | Rescatista registra equino offline y sincroniza | 🔴 Crítica | Cada deploy |
| **Adopción completa** | Desde publicación hasta seguimiento post-adopción | 🔴 Crítica | Cada deploy |
| **Donación con pago** | Proceso completo de donación con pasarela | 🔴 Crítica | Cada deploy |
| **Consulta de historia clínica** | Veterinario accede a HC con FHIR | 🟡 Alta | Semanal |
| **Emitir certificado sanitario** | Generar VC con firma PQC | 🟡 Alta | Semanal |
| **Modo emergencia** | KIDŌ opera sin conectividad | 🔴 Crítica | Cada deploy |

### 6.2. E2E Testing con Playwright

```typescript
// tests/e2e/adopcion-flow.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Flujo de Adopción Completa', () => {
  test('debería completar una adopción desde publicación hasta seguimiento', async ({ page }) => {
    // 1. Login como coordinador de adopciones
    await page.goto('https://app.hayate.io/login');
    await page.fill('[data-testid="email"]', 'coordinador@hayate.io');
    await page.fill('[data-testid="password"]', 'password123');
    await page.click('[data-testid="login-button"]');
    
    // 2. Navegar a perfil de equino
    await page.goto('https://app.hayate.io/equinos/550e8400-e29b-41d4-a716-446655440000');
    await expect(page.locator('[data-testid="equino-nombre"]')).toHaveText('Relámpago');
    
    // 3. Iniciar proceso de adopción
    await page.click('[data-testid="iniciar-adopcion-button"]');
    await expect(page).toHaveURL(/.*\/adopcion\/nueva/);
    
    // 4. Completar formulario de adoptante
    await page.fill('[data-testid="adoptante-nombre"]', 'Juan Pérez');
    await page.fill('[data-testid="adoptante-email"]', 'juan@example.com');
    await page.fill('[data-testid="adoptante-telefono"]', '+54-11-1234-5678');
    await page.click('[data-testid="experiencia-previa"]');
    await page.check('[data-testid="tiene-instalaciones"]');
    
    // 5. Subir documentación
    await page.setInputFiles('[data-testid="documento-identidad"]', 'docs/dni.pdf');
    await page.setInputFiles('[data-testid="certificado-instalaciones"]', 'docs/certificado.pdf');
    
    // 6. Firmar contrato digital
    await page.click('[data-testid="firmar-contrato-button"]');
    await expect(page.locator('[data-testid="firma-confirmada"]')).toBeVisible();
    
    // 7. Verificar confirmación
    await expect(page.locator('[data-testid="adopcion-exitosa"]')).toBeVisible();
    await expect(page.locator('[data-testid="numero-adopcion"]')).toContainText('ADO-2026-');
    
    // 8. Verificar email de confirmación (mock)
    const emailContent = await getEmailContent('juan@example.com');
    expect(emailContent).toContain('Adopción confirmada');
    expect(emailContent).toContain('Relámpago');
  });
});
```

### 6.3. Visual Regression Testing

```typescript
// tests/e2e/visual-regression.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Visual Regression Tests', () => {
  test('perfil de equino debería verse correctamente', async ({ page }) => {
    await page.goto('https://app.hayate.io/equinos/550e8400');
    
    // Capturar screenshot y comparar con baseline
    await expect(page).toHaveScreenshot('perfil-equino.png', {
      maxDiffPixels: 100, // Tolerancia de 100 píxeles
      threshold: 0.2 // Tolerancia de 20% por píxel
    });
  });
  
  test('dashboard de transparencia debería ser responsive', async ({ page }) => {
    // Test en desktop
    await page.setViewportSize({ width: 1920, height: 1080 });
    await page.goto('https://app.hayate.io/transparencia');
    await expect(page).toHaveScreenshot('dashboard-desktop.png');
    
    // Test en tablet
    await page.setViewportSize({ width: 768, height: 1024 });
    await expect(page).toHaveScreenshot('dashboard-tablet.png');
    
    // Test en mobile
    await page.setViewportSize({ width: 375, height: 667 });
    await expect(page).toHaveScreenshot('dashboard-mobile.png');
  });
});
```

---

## 7. Behavior-Driven Development (BDD)

### 7.1. Gherkin Syntax para HAYATE

```gherkin
# features/adopcion.feature
Feature: Adopción de Equinos
  Como coordinador de adopciones
  Quiero gestionar el proceso de adopción
  Para asegurar que los equinos encuentren hogares responsables
  
  Background:
    Given existe un equino "Relámpago" con estado "Apto para adopción"
    And el equino tiene certificado de aptitud vigente
  
  Scenario: Adopción exitosa con adoptante verificado
    Given un adoptante "Juan Pérez" con verificación KYC completada
    And el adoptante tiene instalaciones aptas
    When el adoptante postula para "Relámpago"
    And el coordinador aprueba la postulación
    And el adoptante firma el contrato digital
    And se completa el período de prueba de 30 días
    Then la adopción se marca como "Exitosa"
    And el equino cambia su estado a "Adoptado"
    And se emite un Verifiable Credential de adopción
  
  Scenario: Adopción rechazada por instalaciones no aptas
    Given un adoptante "María González" con verificación KYC completada
    And el adoptante tiene instalaciones no aptas
    When el adoptante postula para "Relámpago"
    And el inspector evalúa las instalaciones
    Then la postulación se marca como "Rechazada"
    And se notifica al adoptante con el motivo
    And el equino permanece disponible para adopción
  
  Scenario Outline: Período de prueba con seguimiento
    Given una adopción en curso de "<equino>" por "<adoptante>"
    When pasan "<dias>" días desde la adopción
    Then se programa un seguimiento de tipo "<tipo>"
    And se notifica al adoptante
    
    Examples:
      | equino    | adoptante      | dias | tipo        |
      | Relámpago | Juan Pérez     | 7    | Videollamada |
      | Relámpago | Juan Pérez     | 30   | Visita       |
      | Relámpago | Juan Pérez     | 90   | Visita       |
      | Relámpago | Juan Pérez     | 180  | Cuestionario |
      | Relámpago | Juan Pérez     | 365  | Visita       |
```

### 7.2. Step Definitions con Cucumber

```typescript
// steps/adopcion.steps.ts
import { Given, When, Then } from '@cucumber/cucumber';
import { expect } from 'chai';

Given('existe un equino {string} con estado {string}', async function (nombre, estado) {
  this.equino = await this.equinoRepository.findByNombre(nombre);
  expect(this.equino.estadoVital).to.equal(estado);
});

When('el adoptante postula para {string}', async function (nombreEquino) {
  this.postulacion = await this.adopcionService.crearPostulacion({
    equinoId: this.equino.id,
    adoptanteId: this.adoptante.id
  });
});

Then('la adopción se marca como {string}', async function (estado) {
  const adopcion = await this.adopcionRepository.findById(this.postulacion.id);
  expect(adopcion.estado).to.equal(estado);
});

Then('se emite un Verifiable Credential de adopción', async function () {
  const vc = await this.vcService.findByAdopcionId(this.postulacion.id);
  expect(vc).to.exist;
  expect(vc.tipo).to.equal('AdopcionCredential');
  expect(vc.firmaPQC).to.exist;
});
```

---

## 8. Contract Testing

### 8.1. Pact Contract Testing

**Provider (UMA Service):**

```typescript
// tests/contract/uma-provider.spec.ts
import { PactV3, Matchers } from '@pact-foundation/pact';
import { Express } from 'express';
import { app } from '../../src/app';

const provider = new PactV3({
  consumer: 'MATCH',
  provider: 'UMA',
  port: 8992
});

describe('UMA API Provider', () => {
  describe('GET /v1/equinos/:id', () => {
    beforeAll(() => {
      provider.addInteraction({
        state: 'equino exists with id 550e8400-e29b-41d4-a716-446655440000',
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
            microchip: Matchers.string('012345678901234'),
            nombre: Matchers.string('Relámpago'),
            especie: Matchers.string('Equus caballus'),
            estadoVital: Matchers.string('Activo'),
            tenantId: Matchers.string('tenant-123')
          }
        }
      });
    });
    
    it('should return the equino', async () => {
      const response = await provider.executeTest((mockserver) => {
        return request(mockserver.url)
          .get('/v1/equinos/550e8400-e29b-41d4-a716-446655440000')
          .set('Authorization', 'Bearer valid-token')
          .set('X-Hayate-Tenant-Id', 'tenant-123');
      });
      
      expect(response.status).toBe(200);
      expect(response.body.nombre).toBe('Relámpago');
    });
  });
});
```

**Consumer (MATCH Service):**

```typescript
// tests/contract/match-consumer.spec.ts
import { PactV3 } from '@pact-foundation/pact';
import { UmaService } from '../../src/services/uma.service';

const mockProvider = new PactV3({
  consumer: 'MATCH',
  provider: 'UMA',
  dir: './pacts'
});

describe('MATCH Service - UMA Consumer', () => {
  describe('getEquinoById', () => {
    beforeAll(() => {
      mockProvider.addInteraction({
        state: 'equino exists',
        uponReceiving: 'a request to get equino by id',
        withRequest: {
          method: 'GET',
          path: '/v1/equinos/550e8400-e29b-41d4-a716-446655440000'
        },
        willRespondWith: {
          status: 200,
          body: {
            id: '550e8400-e29b-41d4-a716-446655440000',
            nombre: 'Relámpago',
            estadoVital: 'Activo'
          }
        }
      });
    });
    
    it('should return equino data', async () => {
      const umaService = new UmaService(mockProvider.mockService.baseUrl);
      const equino = await umaService.getEquinoById('550e8400-e29b-41d4-a716-446655440000');
      
      expect(equino.id).toBe('550e8400-e29b-41d4-a716-446655440000');
      expect(equino.nombre).toBe('Relámpago');
    });
  });
});
```

### 8.2. Pact Broker Integration

```yaml
# pact-broker-config.yaml
pactBroker:
  url: https://pact-broker.hayate.io
  authentication:
    username: ${PACT_BROKER_USERNAME}
    password: ${PACT_BROKER_PASSWORD}
  
publishVerificationResults: true
providerVersion: ${GIT_COMMIT_SHA}
providerVersionBranch: main

canIDeploy:
  toEnvironment: production
  retryWhileUnknown: 5
  retryWhileUnknownInterval: 60
```

---

## 9. Performance Testing

### 9.1. Tipos de Performance Tests

| Tipo | Objetivo | Duración | Concurrencia | Herramienta |
|------|----------|----------|--------------|-------------|
| **Load Test** | Validar comportamiento bajo carga esperada | 30 min | 100-1000 users | k6, Locust |
| **Stress Test** | Encontrar punto de ruptura | 1 hora | 1000-10000 users | k6, Gatling |
| **Spike Test** | Validar respuesta a picos súbitos | 15 min | 0 → 5000 users | k6 |
| **Endurance Test** | Detectar memory leaks | 4-8 horas | 100 users constante | k6, JMeter |
| **Scalability Test** | Validar horizontal scaling | 2 horas | Incremental | k6 + K8s HPA |

### 9.2. Load Testing con k6

```javascript
// tests/performance/load-test.js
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
    microchip: generateMicrochip(),
    nombre: `Equino-${__VU}-${__ITER}`,
    especie: 'Equus caballus',
    raza: 'Criollo',
    sexo: 'Macho',
    fechaNacimiento: '2020-05-15'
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

function generateMicrochip() {
  return Math.floor(Math.random() * 1000000000000000).toString().padStart(15, '0');
}
```

### 9.3. Performance Budgets

| Endpoint | p50 | p95 | p99 | Error Rate | Throughput |
|----------|-----|-----|-----|------------|------------|
| **GET /v1/equinos/:id** | < 50ms | < 100ms | < 200ms | < 0.1% | > 1000 req/s |
| **POST /v1/equinos** | < 100ms | < 200ms | < 500ms | < 0.1% | > 500 req/s |
| **GET /v1/historias-clinicas/:id** | < 80ms | < 150ms | < 300ms | < 0.1% | > 800 req/s |
| **POST /v1/donaciones** | < 200ms | < 500ms | < 1000ms | < 0.1% | > 200 req/s |
| **GET /v1/transparencia/metricas** | < 100ms | < 200ms | < 400ms | < 0.1% | > 500 req/s |

---

## 10. Security Testing

### 10.1. Security Testing Pyramid

```plantuml
@startuml Security_Testing_Pyramid
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Pirámide de Security Testing — HAYATE (疾風)

rectangle "🔴 Penetration Testing\n(Anual, terceros certificados)" as PenTest

rectangle "🟠 DAST\n(Dynamic Application Security Testing)" as DAST {
    rectangle "OWASP ZAP" as ZAP
    rectangle "Burp Suite" as Burp
}

rectangle "🟡 SAST\n(Static Application Security Testing)" as SAST {
    rectangle "SonarQube" as Sonar
    rectangle "Semgrep" as Semgrep
    rectangle "CodeQL" as CodeQL
}

rectangle "🟢 SCA\n(Software Composition Analysis)" as SCA {
    rectangle "Snyk" as Snyk
    rectangle "Dependabot" as Dependabot
    rectangle "FOSSA" as FOSSA
}

rectangle "🔵 Secrets Detection" as Secrets {
    rectangle "GitLeaks" as GitLeaks
    rectangle "TruffleHog" as TruffleHog
}

PenTest --> DAST : "1x año"
DAST --> SAST : "Cada PR"
SAST --> SCA : "Cada commit"
SCA --> Secrets : "Pre-commit"

@enduml
```

### 10.2. OWASP Top 10 Testing

| Vulnerabilidad | Herramienta | Frecuencia | Integración |
|----------------|-------------|------------|-------------|
| **A01: Broken Access Control** | ZAP, Manual testing | Cada release | CI/CD |
| **A02: Cryptographic Failures** | PQC validation, TLS scan | Cada cambio criptográfico | CI/CD |
| **A03: Injection** | SQLMap, ZAP | Cada PR | Pre-merge |
| **A04: Insecure Design** | Threat modeling | Cada feature | Design phase |
| **A05: Security Misconfiguration** | Kube-bench, Prow | Cada deploy | CI/CD |
| **A06: Vulnerable Components** | Snyk, Dependabot | Cada commit | Pre-merge |
| **A07: Authentication Failures** | Manual testing, ZAP | Cada release | CI/CD |
| **A08: Software Integrity Failures** | Cosign, Notation | Cada build | CI/CD |
| **A09: Logging Failures** | Manual review | Cada release | CI/CD |
| **A10: SSRF** | ZAP, Manual testing | Cada PR | Pre-merge |

### 10.3. SAST con Semgrep

```yaml
# .semgrep/rules/hayate-security.yml
rules:
  - id: hayate-no-hardcoded-secrets
    patterns:
      - pattern: |
          $VAR = "..."
      - metavariable-regex:
          metavariable: $VAR
          regex: '(?i)(password|secret|key|token|api_key)'
    message: "Hardcoded secret detected. Use environment variables or secrets manager."
    severity: ERROR
    languages: [python, javascript, typescript, go]
  
  - id: hayate-sql-injection
    patterns:
      - pattern: |
          db.query(`SELECT * FROM users WHERE id = ${$USER_INPUT}`)
    message: "Potential SQL injection. Use parameterized queries."
    severity: ERROR
    languages: [javascript, typescript]
  
  - id: hayate-pqc-signature-required
    patterns:
      - pattern: |
          signDocument($DOC)
      - pattern-not: |
          signDocument($DOC, { algorithm: "ML-DSA" })
    message: "PQC signature (ML-DSA) required for legal documents."
    severity: WARNING
    languages: [typescript]
```

### 10.4. DAST con OWASP ZAP

```yaml
# zap-scan-config.yaml
target: https://staging-api.hayate.io
rules:
  - name: "SQL Injection"
    threshold: MEDIUM
  - name: "Cross-Site Scripting (XSS)"
    threshold: MEDIUM
  - name: "Path Traversal"
    threshold: HIGH
  - name: "Remote File Inclusion"
    threshold: HIGH
  - name: "Server-Side Request Forgery (SSRF)"
    threshold: MEDIUM

authentication:
  type: "jwt"
  token: "${ZAP_AUTH_TOKEN}"

reporting:
  format: "html"
  output: "./zap-reports/"
  failOnSeverity: "HIGH"
```

---

## 11. Chaos Engineering

### 11.1. Chaos Engineering Principles

1. **Build a Hypothesis**: Definir qué se espera que pase durante el experimento.
2. **Vary Real-world Events**: Simular fallos reales (caída de región, latencia, errores).
3. **Run in Production**: Los experimentos se ejecutan en producción con blast radius controlado.
4. **Automate Continuously**: Chaos engineering es continuo, no puntual.
5. **Minimize Blast Radius**: Limitar el impacto a un subconjunto de usuarios/servicios.

### 11.2. Experimentos de Chaos

| Experimento | Descripción | Blast Radius | Frecuencia | Herramienta |
|-------------|-------------|--------------|------------|-------------|
| **Pod Kill** | Eliminar pods aleatoriamente | 10% de pods | Semanal | Chaos Mesh |
| **Network Latency** | Inyectar 500ms de latencia | 1 región | Mensual | Gremlin |
| **CPU Stress** | Consumir 90% CPU | 1 servicio | Mensual | Chaos Mesh |
| **Database Failure** | Simular caída de RDS | Read replica | Trimestral | Gremlin |
| **Region Failure** | Simular caída de región completa | Secondary region | Semestral | AWS Fault Injection |
| **Dependency Failure** | Simular fallo de servicio externo | 1 integración | Mensual | WireMock |
| **Disk Pressure** | Llenar disco al 95% | 1 nodo | Trimestral | Chaos Mesh |
| **DNS Failure** | Simular fallo de resolución DNS | 10% de tráfico | Trimestral | Gremlin |

### 11.3. Chaos Mesh Experiment

```yaml
# chaos-experiments/pod-kill.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: pod-kill-experiment
  namespace: hayate-production
spec:
  action: pod-kill
  mode: one
  selector:
    labelSelectors:
      app: hayate-uma
  duration: "5m"
  scheduler:
    cron: "@every 30m"
```

### 11.4. GameDay Procedures

**GameDay Trimestral:**

```markdown
# GameDay: Multi-Region Failover

**Fecha**: Primer sábado de cada trimestre
**Duración**: 4 horas
**Participantes**: SRE Team + CTO + Motor Owners

## Agenda

**Hora 0:00 - 0:30**: Briefing y objetivos
- Explicar experimentos planeados
- Definir métricas de éxito
- Establecer comunicación (Slack #gameday)

**Hora 0:30 - 1:30**: Experimento 1 - Region Failover
- Simular caída de us-east-1
- Validar failover automático a eu-west-1
- Medir RTO y RPO reales
- Documentar hallazgos

**Hora 1:30 - 2:30**: Experimento 2 - Database Corruption
- Corromper datos en RDS replica
- Validar detección y recovery
- Medir tiempo de detección
- Documentar hallazgos

**Hora 2:30 - 3:30**: Experimento 3 - Cascade Failure
- Inducir fallo en servicio crítico
- Validar circuit breakers
- Medir impacto en dependientes
- Documentar hallazgos

**Hora 3:30 - 4:00**: Debrief y Action Items
- Revisar métricas vs. objetivos
- Identificar mejoras
- Asignar action items
- Programar seguimiento

## Métricas de Éxito

- **RTO real** < 30 minutos (objetivo: < 1 hora)
- **RPO real** < 5 minutos (objetivo: < 15 minutos)
- **Detección automática** < 5 minutos
- **Recuperación sin data loss** = 100%
```

---

## 12. PQC y Cryptographic Testing

### 12.1. PQC Testing Strategy

| Aspecto | Qué Testear | Cómo | Frecuencia |
|---------|-------------|------|------------|
| **Firma ML-DSA** | Validez de firmas post-cuánticas | Vector de tests con known answers | Cada cambio de librería |
| **Hybrid Signatures** | Ed25519 + ML-DSA combinadas | Tests de verificación dual | Cada deploy |
| **Key Generation** | Generación de claves PQC | Tests de entropía y formato | Cada cambio de algoritmo |
| **LTV Validation** | Long-Term Validation RFC 3126 | Tests de validación a 20 años | Anual |
| **Performance** | Latencia de firmas PQC | Benchmarks < 100ms | Cada release |
| **Compatibility** | Interoperabilidad con librerías | Tests cross-library | Cada upgrade |

### 12.2. Cryptographic Test Vectors

```typescript
// tests/crypto/pqc-signatures.spec.ts
import { MLDSA, Ed25519, HybridSigner } from '../src/crypto';

describe('PQC Cryptographic Tests', () => {
  describe('ML-DSA Signatures', () => {
    it('debería firmar y verificar un documento con ML-DSA-65', () => {
      const signer = new MLDSA('ML-DSA-65');
      const document = Buffer.from('Documento legal de adopción');
      
      const signature = signer.sign(document);
      const isValid = signer.verify(document, signature);
      
      expect(isValid).toBe(true);
      expect(signature.length).toBe(2420); // ML-DSA-65 signature size
    });
    
    it('debería fallar si el documento fue modificado', () => {
      const signer = new MLDSA('ML-DSA-65');
      const document = Buffer.from('Documento original');
      
      const signature = signer.sign(document);
      const modifiedDocument = Buffer.from('Documento modificado');
      const isValid = signer.verify(modifiedDocument, signature);
      
      expect(isValid).toBe(false);
    });
  });
  
  describe('Hybrid Signatures (Ed25519 + ML-DSA)', () => {
    it('debería firmar con ambos algoritmos', () => {
      const hybridSigner = new HybridSigner();
      const document = Buffer.from('Certificado de defunción');
      
      const hybridSignature = hybridSigner.sign(document);
      
      expect(hybridSignature.classical).toBeDefined();
      expect(hybridSignature.pqc).toBeDefined();
      expect(hybridSignature.timestamp).toBeDefined();
    });
    
    it('debería verificar con ambos algoritmos', () => {
      const hybridSigner = new HybridSigner();
      const document = Buffer.from('Certificado de defunción');
      
      const hybridSignature = hybridSigner.sign(document);
      const isValid = hybridSigner.verify(document, hybridSignature);
      
      expect(isValid).toBe(true);
    });
    
    it('debería fallar si uno de los algoritmos es inválido', () => {
      const hybridSigner = new HybridSigner();
      const document = Buffer.from('Certificado');
      
      const hybridSignature = hybridSigner.sign(document);
      hybridSignature.pqc = 'invalid-signature';
      
      const isValid = hybridSigner.verify(document, hybridSignature);
      
      expect(isValid).toBe(false);
    });
  });
  
  describe('LTV (Long-Term Validation)', () => {
    it('debería generar archive de validación a largo plazo', () => {
      const ltvService = new LTVService();
      const document = Buffer.from('Sentencia judicial');
      const signature = new HybridSigner().sign(document);
      
      const ltvArchive = ltvService.createArchive(document, signature);
      
      expect(ltvArchive).toBeDefined();
      expect(ltvArchive.validationPeriod).toBe('20 years');
      expect(ltvArchive.renewalDate).toBeDefined();
    });
  });
});
```

### 12.3. Cryptographic Performance Benchmarks

```typescript
// tests/performance/crypto-benchmarks.spec.ts
import { Bench } from 'tinybench';
import { MLDSA, Ed25519, HybridSigner } from '../src/crypto';

const bench = new Bench({ time: 1000 });

const document = Buffer.from('Test document for benchmarking');
const mlDsa = new MLDSA('ML-DSA-65');
const ed25519 = new Ed25519();
const hybrid = new HybridSigner();

bench
  .add('Ed25519 sign', () => ed25519.sign(document))
  .add('ML-DSA-65 sign', () => mlDsa.sign(document))
  .add('Hybrid sign', () => hybrid.sign(document))
  .add('Ed25519 verify', () => {
    const sig = ed25519.sign(document);
    ed25519.verify(document, sig);
  })
  .add('ML-DSA-65 verify', () => {
    const sig = mlDsa.sign(document);
    mlDsa.verify(document, sig);
  })
  .add('Hybrid verify', () => {
    const sig = hybrid.sign(document);
    hybrid.verify(document, sig);
  });

await bench.run();

console.table(bench.table());

// Expected results:
// ┌─────────────────┬──────────────┬──────────────┐
// │ Task Name       │ ops/sec      │ Average (ns) │
// ├─────────────────┼──────────────┼──────────────┤
// │ Ed25519 sign    │ 15,000       │ 66,666       │
// │ ML-DSA-65 sign  │ 3,000        │ 333,333      │
// │ Hybrid sign     │ 2,500        │ 400,000      │
// │ Ed25519 verify  │ 5,000        │ 200,000      │
// │ ML-DSA-65 verify│ 1,500        │ 666,666      │
// │ Hybrid verify   │ 1,200        │ 833,333      │
// └─────────────────┴──────────────┴──────────────┘
```

---

## 13. Edge y Offline Testing

### 13.1. Offline-First Testing Strategy

| Escenario | Descripción | Herramienta | Frecuencia |
|-----------|-------------|-------------|------------|
| **Sin conectividad** | App funciona 100% offline | Network throttling | Cada release |
| **Sync después de offline** | Datos se sincronizan correctamente | Custom test harness | Cada release |
| **Conflictos de CRDTs** | Resolución automática de conflictos | CRDT test suite | Cada cambio de CRDT |
| **Edge AI inference** | Modelos funcionan offline | TFLite testing | Cada update de modelo |
| **Storage limitado** | App maneja storage bajo | Device simulators | Cada release |
| **Batería baja** | App optimiza consumo | Battery simulation | Cada release |
| **Remote wipe** | Dispositivo se limpia remotamente | MDM testing | Cada cambio de seguridad |

### 13.2. Offline Testing con Playwright

```typescript
// tests/e2e/offline-mode.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Offline-First Functionality', () => {
  test('debería permitir registro de equino sin conectividad', async ({ page, context }) => {
    // Simular modo offline
    await context.setOffline(true);
    
    await page.goto('https://app.hayate.io/rescate/nuevo');
    
    // Completar formulario
    await page.fill('[data-testid="equino-nombre"]', 'Esperanza');
    await page.fill('[data-testid="equino-descripcion"]', 'Yegua rescatada en campo');
    await page.setInputFiles('[data-testid="foto"]', 'test-data/horse.jpg');
    
    // Enviar formulario
    await page.click('[data-testid="submit-button"]');
    
    // Verificar que se guardó localmente
    await expect(page.locator('[data-testid="sync-pending"]')).toHaveText('1 cambio pendiente');
    await expect(page.locator('[data-testid="local-storage-count"]')).toHaveText('1');
  });
  
  test('debería sincronizar cuando se restaura la conectividad', async ({ page, context }) => {
    // Empezar offline
    await context.setOffline(true);
    await page.goto('https://app.hayate.io/rescate/nuevo');
    
    // Crear 3 registros offline
    for (let i = 0; i < 3; i++) {
      await page.fill('[data-testid="equino-nombre"]', `Equino-${i}`);
      await page.click('[data-testid="submit-button"]');
    }
    
    await expect(page.locator('[data-testid="sync-pending"]')).toHaveText('3 cambios pendientes');
    
    // Restaurar conectividad
    await context.setOffline(false);
    
    // Esperar sync
    await page.waitForSelector('[data-testid="sync-complete"]', { timeout: 30000 });
    
    // Verificar que se sincronizó
    await expect(page.locator('[data-testid="sync-pending"]')).toHaveText('0 cambios pendientes');
    await expect(page.locator('[data-testid="last-sync"]')).toContainText('hace menos de 1 minuto');
  });
  
  test('debería resolver conflictos de CRDTs automáticamente', async ({ page, context }) => {
    // Simular dos dispositivos editando el mismo equino
    const device1 = await context.newPage();
    const device2 = await context.newPage();
    
    await device1.goto('https://app.hayate.io/equinos/550e8400/edit');
    await device2.goto('https://app.hayate.io/equinos/550e8400/edit');
    
    // Device 1 cambia nombre
    await device1.fill('[data-testid="equino-nombre"]', 'Relámpago Modificado');
    await device1.click('[data-testid="save-button"]');
    
    // Device 2 cambia descripción (mismo tiempo)
    await device2.fill('[data-testid="equino-descripcion"]', 'Descripción actualizada');
    await device2.click('[data-testid="save-button"]');
    
    // Simular sync
    await context.setOffline(false);
    
    // Verificar que ambos cambios se preservaron (CRDT merge)
    await device1.reload();
    await expect(device1.locator('[data-testid="equino-nombre"]')).toHaveValue('Relámpago Modificado');
    await expect(device1.locator('[data-testid="equino-descripcion"]')).toHaveValue('Descripción actualizada');
  });
});
```

### 13.3. CRDT Testing

```typescript
// tests/unit/crdt-tests.spec.ts
import { LWWRegister, ORSet, PNCounter } from '../src/crdt';

describe('CRDT Tests', () => {
  describe('LWW-Register (Last-Writer-Wins)', () => {
    it('debería resolver conflictos por timestamp', () => {
      const register1 = new LWWRegister('Device-A', 'Valor-A', Date.now() - 1000);
      const register2 = new LWWRegister('Device-B', 'Valor-B', Date.now());
      
      const merged = register1.merge(register2);
      
      expect(merged.value).toBe('Valor-B'); // Más reciente gana
      expect(merged.deviceId).toBe('Device-B');
    });
  });
  
  describe('OR-Set (Observed-Remove Set)', () => {
    it('debería manejar adds y removes concurrentes', () => {
      const set1 = new ORSet('Device-A');
      set1.add('item-1');
      set1.add('item-2');
      
      const set2 = new ORSet('Device-B');
      set2.add('item-2');
      set2.add('item-3');
      set2.remove('item-1');
      
      const merged = set1.merge(set2);
      
      expect(merged.values()).toContain('item-2');
      expect(merged.values()).toContain('item-3');
      expect(merged.values()).not.toContain('item-1'); // Fue removido
    });
  });
  
  describe('PN-Counter (Positive-Negative Counter)', () => {
    it('debería manejar incrementos y decrementos concurrentes', () => {
      const counter1 = new PNCounter('Device-A');
      counter1.increment(5);
      counter1.decrement(2);
      
      const counter2 = new PNCounter('Device-B');
      counter2.increment(3);
      counter2.decrement(1);
      
      const merged = counter1.merge(counter2);
      
      expect(merged.value()).toBe(5); // (5-2) + (3-1) = 5
    });
  });
});
```

---

## 14. Accessibility Testing

### 14.1. WCAG 2.1 AA Compliance

**Herramientas de testing:**

| Herramienta | Tipo | Integración | Cobertura |
|-------------|------|-------------|-----------|
| **axe-core** | Automated | Jest, Playwright | 57% de WCAG 2.1 AA |
| **Lighthouse** | Automated | CI/CD, Chrome DevTools | 40% de WCAG 2.1 AA |
| **WAVE** | Automated | Browser extension | 45% de WCAG 2.1 AA |
| **Manual Testing** | Manual | Screen readers, keyboard | 100% de WCAG 2.1 AA |
| **User Testing** | Manual | Users with disabilities | Real-world validation |

### 14.2. Automated Accessibility Tests

```typescript
// tests/accessibility/a11y.spec.ts
import { test, expect } from '@playwright/test';
import { injectAxe, getAxeResults } from 'axe-playwright';

test.describe('Accessibility Tests', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('https://app.hayate.io');
    await injectAxe(page);
  });
  
  test('homepage debería cumplir WCAG 2.1 AA', async ({ page }) => {
    const results = await getAxeResults(page);
    
    // No violations allowed
    expect(results.violations).toHaveLength(0);
    
    // Log incomplete tests for manual review
    if (results.incomplete.length > 0) {
      console.log('Incomplete tests (require manual review):', results.incomplete);
    }
  });
  
  test('perfil de equino debería ser navegable por teclado', async ({ page }) => {
    await page.goto('https://app.hayate.io/equinos/550e8400');
    
    // Tab through all interactive elements
    const interactiveElements = await page.$$('a, button, input, select, textarea, [tabindex]');
    
    for (const element of interactiveElements) {
      await page.keyboard.press('Tab');
      const focusedElement = await page.evaluate(() => document.activeElement?.tagName);
      expect(focusedElement).toBeDefined();
    }
  });
  
  test('imágenes deberían tener alt text descriptivo', async ({ page }) => {
    await page.goto('https://app.hayate.io/equinos/550e8400');
    
    const images = await page.$$('img');
    
    for (const image of images) {
      const altText = await image.getAttribute('alt');
      expect(altText).toBeTruthy();
      expect(altText!.length).toBeGreaterThan(5);
    }
  });
  
  test('colores deberían tener contraste suficiente', async ({ page }) => {
    const results = await getAxeResults(page, {
      runOnly: {
        type: 'tag',
        values: ['wcag2aa', 'wcag21aa']
      }
    });
    
    const colorContrastViolations = results.violations.filter(
      v => v.id === 'color-contrast'
    );
    
    expect(colorContrastViolations).toHaveLength(0);
  });
});
```

### 14.3. Lighthouse CI Integration

```yaml
# .lighthouserc.yml
ci:
  collect:
    url:
      - https://app.hayate.io
      - https://app.hayate.io/equinos
      - https://app.hayate.io/adopcion
      - https://app.hayate.io/transparencia
    numberOfRuns: 3
  
  assert:
    assertions:
      categories:performance:
        - error
        - minScore: 0.9
      categories:accessibility:
        - error
        - minScore: 1.0
      categories:best-practices:
        - error
        - minScore: 0.9
      categories:seo:
        - warn
        - minScore: 0.9
  
  upload:
    target: temporary-public-storage
```

---

## 15. Coverage Targets

### 15.1. Code Coverage Requirements

| Tipo de Código | Coverage Target | Herramienta | Validación |
|----------------|-----------------|-------------|------------|
| **Business Logic** | > 90% | Jest, Pytest | CI/CD gate |
| **Domain Models** | > 95% | Jest, Pytest | CI/CD gate |
| **API Endpoints** | > 85% | Supertest, HTTPX | CI/CD gate |
| **Cryptographic Functions** | 100% | Custom tests | Manual review |
| **Security-Critical Code** | 100% | SAST + manual | Security review |
| **UI Components** | > 80% | React Testing Library | CI/CD gate |
| **Utilities** | > 85% | Jest, Pytest | CI/CD gate |

### 15.2. Coverage Reporting

```yaml
# jest.config.js
module.exports = {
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

### 15.3. Mutation Testing

```typescript
// Configuración de Stryker (mutation testing)
// stryker.conf.json
{
  "mutator": {
    "plugins": ["@stryker-mutator/typescript"]
  },
  "testRunner": "jest",
  "coverageAnalysis": "perTest",
  "thresholds": {
    "high": 80,
    "low": 60,
    "break": 70
  },
  "reporters": [
    "html",
    "clear-text",
    "progress"
  ]
}
```

**Mutation Score Targets:**

| Componente | Mutation Score Target | Justificación |
|------------|----------------------|---------------|
| **Domain Models** | > 85% | Lógica de negocio crítica |
| **Cryptographic Functions** | > 95% | Seguridad criptográfica |
| **API Endpoints** | > 75% | Validación de contratos |
| **Utilities** | > 70% | Funciones auxiliares |

---

## 16. Test Data Management

### 16.1. Synthetic Data Generation

```typescript
// tests/utils/test-data-factory.ts
import { faker } from '@faker-js/faker';

export class EquinoTestDataFactory {
  static createValidEquino(overrides = {}): EquinoDTO {
    return {
      microchip: faker.string.numeric(15),
      nombre: faker.person.firstName(),
      especie: faker.helpers.arrayElement(['Equus caballus', 'Equus asinus']),
      raza: faker.helpers.arrayElement(['Criollo', 'Árabe', 'Pura Sangre', 'Cuarto de Milla']),
      sexo: faker.helpers.arrayElement(['Macho', 'Hembra', 'Capón']),
      fechaNacimiento: faker.date.past({ years: 10 }).toISOString().split('T')[0],
      capa: faker.helpers.arrayElement(['Tordillo', 'Alazán', 'Negro', 'Overo']),
      ...overrides
    };
  }
  
  static createInvalidEquino(): EquinoDTO {
    return {
      microchip: '123', // Inválido: debe tener 15 dígitos
      nombre: '', // Inválido: requerido
      especie: 'Especie invalida',
      raza: null,
      sexo: 'Invalido',
      fechaNacimiento: 'fecha-invalida',
      capa: null
    };
  }
  
  static createEquinoWithPQC(): EquinoWithPQC {
    return {
      ...this.createValidEquino(),
      did: `did:hayate:${faker.string.uuid()}`,
      vc: {
        type: 'EquinoCredential',
        issuer: 'did:hayate:issuer-123',
        proof: {
          type: 'HybridProof2024',
          created: new Date().toISOString(),
          proofPurpose: 'assertionMethod',
          classicalSignature: faker.string.alphanumeric(88),
          pqcSignature: faker.string.alphanumeric(2420)
        }
      }
    };
  }
}
```

### 16.2. Data Anonymization

```typescript
// tests/utils/data-anonymizer.ts
export class DataAnonymizer {
  static anonymizePII(data: any): any {
    return {
      ...data,
      email: this.generateFakeEmail(),
      telefono: this.generateFakePhone(),
      direccion: this.generateFakeAddress(),
      nombre: faker.person.fullName(),
      documento: this.generateFakeDocument()
    };
  }
  
  private static generateFakeEmail(): string {
    return faker.internet.email({ provider: 'example.com' });
  }
  
  private static generateFakePhone(): string {
    return faker.phone.number('+54-11-####-####');
  }
  
  private static generateFakeAddress(): string {
    return faker.location.streetAddress();
  }
  
  private static generateFakeDocument(): string {
    return faker.string.numeric(8);
  }
}
```

### 16.3. Test Data Lifecycle

| Fase | Acción | Herramienta | Responsable |
|------|--------|-------------|-------------|
| **Generación** | Crear datos sintéticos | Faker, Factory bots | QA Engineers |
| **Anonimización** | Eliminar PII de datos reales | Custom scripts | Data Engineers |
| **Seed** | Cargar datos en test DB | Migration tools | DevOps |
| **Cleanup** | Eliminar datos post-test | Teardown scripts | CI/CD |
| **Refresh** | Actualizar datos periódicamente | Scheduled jobs | Data Engineers |

---

## 17. CI/CD Integration

### 17.1. Pipeline de Testing

```yaml
# .github/workflows/testing-pipeline.yml
name: Testing Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
  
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
      redis:
        image: redis:7
        ports:
          - 6379:6379
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:integration
  
  contract-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:contract
      - uses: pact-foundation/pact-broker-action@v2
        with:
          broker_base_url: https://pact-broker.hayate.io
          pact_files: ./pacts/
  
  security-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:security
      - uses: zaproxy/action-baseline@v0.7.0
        with:
          target: https://staging-api.hayate.io
  
  e2e-tests:
    runs-on: ubuntu-latest
    needs: integration-tests
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        with:
          name: e2e-screenshots
          path: tests/e2e/screenshots/
  
  performance-tests:
    runs-on: ubuntu-latest
    needs: e2e-tests
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: grafana/k6-action@v0.3.1
        with:
          filename: tests/performance/load-test.js
          flags: --out json=results.json
      - uses: actions/upload-artifact@v4
        with:
          name: performance-results
          path: results.json
```

### 17.2. Quality Gates

| Gate | Criterio | Acción si Falla |
|------|----------|-----------------|
| **Unit Tests** | 100% passing | Bloquea merge |
| **Code Coverage** | > 85% global, > 95% domain | Bloquea merge |
| **Security Scan** | 0 critical, 0 high vulnerabilities | Bloquea merge |
| **Contract Tests** | 100% passing | Bloquea deploy |
| **E2E Tests** | 100% critical flows passing | Bloquea deploy |
| **Performance** | p95 < 200ms, error rate < 0.1% | Alerta, no bloquea |
| **Accessibility** | Lighthouse a11y score > 95 | Bloquea merge |
| **Mutation Testing** | Score > 70% | Alerta, no bloquea |

---

## 18. ADRs de Testing

### 18.1. ADR-TEST-001: Test Pyramid con 80/15/5 Distribution

- **Estado**: Aceptado
- **Contexto**: Necesidad de balance entre velocidad de feedback y cobertura de testing.
- **Decisión**: Implementar pirámide de testing con 80% unit tests, 15% integration tests, 5% E2E tests.
- **Consecuencias**:
  - ✅ Fast feedback loop (< 2 min para unit tests)
  - ✅ High coverage de business logic
  - ✅ E2E tests focados en critical user journeys
  - ⚠️ Requiere disciplina de equipo para mantener proporción
  - ⚠️ Integration tests pueden ser lentos con Testcontainers
  - ⚠️ E2E tests requieren mantenimiento constante

### 18.2. ADR-TEST-002: Pact Contract Testing para Microservicios

- **Estado**: Aceptado
- **Contexto**: 17 motores interactúan entre sí; los cambios en uno pueden romper consumidores.
- **Decisión**: Implementar Pact contract testing para validar compatibilidad entre servicios.
- **Consecuencias**:
  - ✅ Detección temprana de breaking changes
  - ✅ Consumer-driven contracts
  - ✅ Pact broker para versionado de contratos
  - ⚠️ Complejidad de setup inicial
  - ⚠️ Requiere cultura de contract-first
  - ⚠️ Overhead de mantenimiento de contratos

### 18.3. ADR-TEST-003: Chaos Engineering Trimestral con GameDays

- **Estado**: Aceptado
- **Contexto**: La resiliencia no se puede probar solo en teoría; se necesitan fallos controlados en producción.
- **Decisión**: Implementar Chaos Engineering con GameDays trimestrales y experimentos automatizados.
- **Consecuencias**:
  - ✅ Validación real de DR plans
  - ✅ Identificación de single points of failure
  - ✅ Cultura de resiliencia en equipos
  - ⚠️ Riesgo de impacto en producción (mitigado con blast radius control)
  - ⚠️ Requiere tiempo de engineering (4 horas/trimestre)
  - ⚠️ Necesita aprobación de stakeholders

### 18.4. ADR-TEST-004: PQC Testing con Known Answer Tests (KATs)

- **Estado**: Aceptado
- **Contexto**: La criptografía post-cuántica debe validarse con test vectors conocidos para garantizar correctness.
- **Decisión**: Implementar KATs (Known Answer Tests) de NIST para ML-DSA, ML-KEM y SLH-DSA.
- **Consecuencias**:
  - ✅ Validación de correctness criptográfico
  - ✅ Compliance con NIST standards
  - ✅ Detección de implementaciones incorrectas
  - ⚠️ Requiere mantenimiento de test vectors
  - ⚠️ Tests pueden ser lentos (cryptographic operations)
  - ⚠️ Necesita expertise criptográfico en equipo

### 18.5. ADR-TEST-005: Accessibility Testing Automated en CI/CD

- **Estado**: Aceptado
- **Contexto**: WCAG 2.1 AA es requisito legal y ético; no puede depender de audits manuales anuales.
- **Decisión**: Integrar axe-core y Lighthouse CI en pipeline para validar accessibility en cada PR.
- **Consecuencias**:
  - ✅ Detección temprana de issues de accesibilidad
  - ✅ Compliance continuo con WCAG 2.1 AA
  - ✅ Reducción de deuda técnica de accessibility
  - ⚠️ Falsos positivos requieren tuning
  - ⚠️ No cubre 100% de WCAG (requiere testing manual complementario)
  - ⚠️ Puede ralentizar pipeline si hay muchos violations

### 18.6. ADR-TEST-006: Performance Testing Continuo con k6

- **Estado**: Aceptado
- **Contexto**: Performance degradation puede pasar desapercibida sin testing continuo.
- **Decisión**: Integrar k6 en CI/CD para performance testing en cada deploy a staging.
- **Consecuencias**:
  - ✅ Detección temprana de performance regressions
  - ✅ Performance budgets automatizados
  - ✅ Historical performance tracking
  - ⚠️ Requiere infraestructura de load testing
  - ⚠️ Tests pueden ser lentos (30-60 min)
  - ⚠️ Necesita mantenimiento de scripts de load

### 18.7. ADR-TEST-007: Test Data Management con Synthetic Data

- **Estado**: Aceptado
- **Contexto**: Usar datos de producción en tests viola GDPR y crea riesgos de seguridad.
- **Decisión**: Generar datos sintéticos con Faker y anonymizar datos reales cuando sea necesario.
- **Consecuencias**:
  - ✅ Compliance con GDPR y privacy regulations
  - ✅ Datos de test consistentes y reproducibles
  - ✅ No dependencia de datos de producción
  - ⚠️ Datos sintéticos pueden no cubrir edge cases reales
  - ⚠️ Requiere mantenimiento de factories y generators
  - ⚠️ Anonymization puede ser compleja para datos relacionales

---

## 19. Referencias Cruzadas

### 19.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **API Design Standards** | `00_Global/E_Calidad_Diseño/API_Design_Standards.md` | Contract testing de APIs |
| **Observability Strategy** | `00_Global/E_Calidad_Diseño/Observability_Strategy.md` | Testing de observabilidad |
| **UX/UI Design Guidelines** | `00_Global/E_Calidad_Diseño/UX_UI_Design_Guidelines.md` | Accessibility testing |
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD pipeline integration |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Security testing scenarios |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | Compliance testing requirements |
| **KIDŌ Engine Architecture** | `00_Global/B_Arquitectura/KIDO_Engine_Architecture.md` | Offline/edge testing |
| **KIZUSHI Engine Architecture** | `00_Global/B_Arquitectura/KIZUSHI_Engine_Architecture.md` | PQC cryptographic testing |

### 19.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **ISTQB** | ISTQB | https://www.istqb.org/ | Testing certification |
| **TDD** | Agile Alliance | https://www.agilealliance.org/ | Test-driven development |
| **BDD** | Cucumber | https://cucumber.io/ | Behavior-driven development |
| **Pact** | Pact Foundation | https://pact.io/ | Contract testing |
| **OWASP Top 10** | OWASP | https://owasp.org/www-project-top-ten/ | Security testing |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accessibility testing |
| **NIST PQC KATs** | NIST | https://csrc.nist.gov/projects/post-quantum-cryptography | Cryptographic testing |
| **Chaos Engineering** | Principles | https://principlesofchaos.org/ | Resilience testing |
| **k6** | Grafana | https://k6.io/ | Performance testing |
| **Playwright** | Microsoft | https://playwright.dev/ | E2E testing |
| **Jest** | Meta | https://jestjs.io/ | Unit testing |
| **Testcontainers** | Testcontainers | https://testcontainers.com/ | Integration testing |

### 19.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Unit Testing** | Jest, Pytest, JUnit | Component testing |
| **Integration Testing** | Testcontainers, Supertest | Service integration |
| **E2E Testing** | Playwright, Cypress | User journey testing |
| **Contract Testing** | Pact, Spring Cloud Contract | API contract validation |
| **Performance Testing** | k6, Locust, Gatling | Load and stress testing |
| **Security Testing** | OWASP ZAP, Snyk, Semgrep | Vulnerability scanning |
| **Chaos Engineering** | Chaos Mesh, Gremlin | Fault injection |
| **Accessibility Testing** | axe-core, Lighthouse | WCAG compliance |
| **Mutation Testing** | Stryker, PIT | Test quality validation |
| **Test Data Management** | Faker, Factory Bot | Synthetic data generation |
| **Code Coverage** | Istanbul, Coverage.py | Coverage reporting |
| **CI/CD** | GitHub Actions, GitLab CI | Test automation |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de la estrategia de testing con pirámide 80/15/5, unit/integration/E2E/BDD/contract/performance/security/chaos/PQC/edge/accessibility testing, coverage targets, test data management, CI/CD integration y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Test templates por tipo (`00_Global/E_Calidad_Diseño/Test_Templates/`)
- **Anexo B:** Mock data factories (`00_Global/E_Calidad_Diseño/Test_Data_Factories/`)
- **Anexo C:** Performance test scripts (k6) (`00_Global/E_Calidad_Diseño/Performance_Tests/`)
- **Anexo D:** Chaos engineering experiments (`00_Global/E_Calidad_Diseño/Chaos_Experiments/`)
- **Anexo E:** PQC test vectors (NIST KATs) (`00_Global/E_Calidad_Diseño/PQC_Test_Vectors/`)
- **Anexo F:** Accessibility test checklist (`00_Global/E_Calidad_Diseño/Accessibility_Checklist.md`)
- **Anexo G:** Security test runbooks (`00_Global/E_Calidad_Diseño/Security_Test_Runbooks/`)
- **Anexo H:** Pact contract examples (`00_Global/E_Calidad_Diseño/Pact_Contracts/`)
- **Anexo I:** Playwright E2E test examples (`00_Global/E_Calidad_Diseño/E2E_Tests/`)
- **Anexo J:** Coverage reports dashboard (`00_Global/E_Calidad_Diseño/Coverage_Dashboards/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — La calidad como pilar de confianza en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🧪 Este documento contiene la estrategia de testing. Acceso para equipos de QA, desarrollo y SRE.</i>
</div>