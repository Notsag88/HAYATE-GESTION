# Coding Standards — Estándares de Código HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** E_Calidad_Diseño  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estándares de Código — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Arquitectos de Software, Security Engineers y equipos de desarrollo  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Código](#2-principios-de-código)
- [3. Estándares por Lenguaje](#3-estándares-por-lenguaje)
- [4. Naming Conventions](#4-naming-conventions)
- [5. Estructura de Proyectos](#5-estructura-de-proyectos)
- [6. Patrones de Diseño](#6-patrones-de-diseño)
- [7. Anti-Patterns](#7-anti-patterns)
- [8. Manejo de Errores](#8-manejo-de-errores)
- [9. Logging y Observabilidad](#9-logging-y-observabilidad)
- [10. Seguridad en Código](#10-seguridad-en-código)
- [11. Performance](#11-performance)
- [12. Testing en Código](#12-testing-en-código)
- [13. Documentación de Código](#13-documentación-de-código)
- [14. Code Quality Tools](#14-code-quality-tools)
- [15. ADRs de Coding Standards](#15-adrs-de-coding-standards)
- [16. Referencias Cruzadas](#16-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Coding Standards** define los estándares técnicos y de calidad para todo el código del ecosistema HAYATE. Es el documento de referencia obligatorio para los ~3.800 archivos distribuidos en 15 EPICs y 251 casos de uso, garantizando **consistencia, legibilidad, mantenibilidad, seguridad y performance** en TypeScript/Node.js (backend), TypeScript/React (frontend), Python (AI/ML) y Go (infraestructura).

### 1.2. Alcance

Este documento cubre:

- ✅ **Principios de código** que guían todas las decisiones técnicas
- ✅ **Estándares por lenguaje** (TypeScript, Python, Go) con reglas específicas
- ✅ **Naming conventions** consistentes en todo el proyecto
- ✅ **Estructura de proyectos** estandarizada por tipo de servicio
- ✅ **Patrones de diseño** recomendados y anti-patterns prohibidos
- ✅ **Manejo de errores** estructurado y consistente
- ✅ **Logging y observabilidad** nativa en cada componente
- ✅ **Seguridad en código** con prácticas de secure coding
- ✅ **Performance** con optimizaciones desde el diseño
- ✅ **Testing** integrado en el flujo de desarrollo
- ✅ **Documentación** de código con JSDoc/TSDoc y comentarios estratégicos
- ✅ **Herramientas de calidad** automatizadas en CI/CD

### 1.3. Principios Fundamentales

1. **Readability over Cleverness**: El código se lee más veces de las que se escribe.
2. **Consistency over Personal Preference**: Un estilo uniforme en todo el proyecto.
3. **Security by Default**: Prácticas seguras desde el primer commit.
4. **Performance Conscious**: Optimización sin premature optimization.
5. **Testability First**: Código diseñado para ser testeable.
6. **Maintainability**: Código que futuros desarrolladores puedan entender y modificar.
7. **Documentation as Code**: La documentación vive junto al código.
8. **Automation over Manual**: Todo lo automatizable, se automatiza.

---

## 2. Principios de Código

### 2.1. Los 12 Principios de Código HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CS1** | **Single Responsibility** | Cada módulo, clase o función hace una sola cosa | SRP en SOLID |
| **CS2** | **DRY (Don't Repeat Yourself)** | Sin duplicación de lógica | Shared libraries, utilities |
| **CS3** | **KISS (Keep It Simple, Stupid)** | Simplicidad sobre complejidad innecesaria | Evitar over-engineering |
| **CS4** | **YAGNI (You Ain't Gonna Need It)** | No implementar hasta que se necesite | Iterative development |
| **CS5** | **Composition over Inheritance** | Preferir composición sobre herencia profunda | Functional programming patterns |
| **CS6** | **Immutability by Default** | Datos inmutables siempre que sea posible | `const`, `readonly`, `Object.freeze()` |
| **CS7** | **Explicit over Implicit** | Código explícito y auto-documentado | Tipos explícitos, nombres descriptivos |
| **CS8** | **Fail Fast** | Detectar errores lo antes posible | Validación temprana, assertions |
| **CS9** | **Defense in Depth** | Múltiples capas de validación y seguridad | Input validation, auth, encryption |
| **CS10** | **Observability Native** | Logs, métricas y traces desde el diseño | OpenTelemetry, structured logging |
| **CS11** | **Testability First** | Código diseñado para ser testeable | Dependency injection, mocking |
| **CS12** | **Performance Conscious** | Optimización sin premature optimization | Profiling, benchmarks, lazy loading |

### 2.2. Comparación: Código Tradicional vs. HAYATE

| Aspecto | Código Tradicional | Código HAYATE |
|---------|-------------------|---------------|
| **Tipado** | Dinámico o débil | Estático fuerte (TypeScript, Go) |
| **Inmutabilidad** | Mutable por defecto | Inmutable por defecto |
| **Errores** | Excepciones genéricas | Errores tipados y contextuales |
| **Logging** | `console.log` disperso | Structured logging con OpenTelemetry |
| **Seguridad** | Patched post-development | Secure by design desde el inicio |
| **Testing** | Al final del sprint | TDD, tests en cada PR |
| **Documentación** | Wiki separada | JSDoc/TSDoc inline + ADRs |
| **Performance** | Optimización reactiva | Performance budgets proactivos |
| **Dependencies** | Latest version | Pinned versions con SCA |
| **Code Review** | Opcional | Obligatorio con checklist |

---

## 3. Estándares por Lenguaje

### 3.1. TypeScript/Node.js (Backend)

**Configuración de TypeScript:**

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts", "**/*.spec.ts"]
}
```

**Estructura de Proyecto:**

```
src/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── aggregates/
│   ├── events/
│   └── services/
├── application/
│   ├── use-cases/
│   ├── dto/
│   ├── mappers/
│   └── interfaces/
├── infrastructure/
│   ├── persistence/
│   ├── external-services/
│   ├── message-queue/
│   └── cache/
├── api/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   └── validators/
├── shared/
│   ├── utils/
│   ├── constants/
│   ├── types/
│   └── errors/
└── index.ts
```

**Reglas de Código:**

```typescript
// ✅ CORRECTO: Tipos explícitos, inmutabilidad, manejo de errores
interface CreateEquinoCommand {
  readonly microchip: string;
  readonly nombre: string;
  readonly especie: Especie;
  readonly raza: string;
  readonly sexo: Sexo;
  readonly fechaNacimiento: Date;
}

class EquinoService {
  constructor(
    private readonly equinoRepository: EquinoRepository,
    private readonly eventPublisher: EventPublisher
  ) {}

  async create(command: CreateEquinoCommand): Promise<Result<Equino, EquinoError>> {
    try {
      const existing = await this.equinoRepository.findByMicrochip(command.microchip);
      
      if (existing.isSuccess()) {
        return Result.fail(new DuplicateMicrochipError(command.microchip));
      }

      const equino = Equino.create(command);
      const saved = await this.equinoRepository.save(equino);
      
      await this.eventPublisher.publish(new EquinoCreatedEvent(saved.value));
      
      return Result.ok(saved.value);
    } catch (error) {
      Logger.error('Error creating equino', { error, command });
      return Result.fail(new InternalError('Error al crear equino'));
    }
  }
}
```

```typescript
// ❌ INCORRECTO: Tipos implícitos, mutable, sin manejo de errores
class EquinoService {
  async create(data) {
    const equino = new Equino(data);
    await equino.save();
    return equino;
  }
}
```

### 3.2. TypeScript/React (Frontend)

**Configuración de ESLint:**

```json
// .eslintrc.json
{
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "plugin:jsx-a11y/recommended",
    "prettier"
  ],
  "plugins": ["@typescript-eslint", "react", "react-hooks", "jsx-a11y"],
  "rules": {
    "react/prop-types": "off",
    "react/react-in-jsx-scope": "off",
    "@typescript-eslint/explicit-function-return-type": "warn",
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-unused-vars": ["error", { "argsIgnorePattern": "^_" }],
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn",
    "jsx-a11y/anchor-is-valid": "error",
    "jsx-a11y/click-events-have-key-events": "error",
    "jsx-a11y/no-static-element-interactions": "error"
  },
  "settings": {
    "react": {
      "version": "detect"
    }
  }
}
```

**Estructura de Componentes:**

```typescript
// components/EquinoCard.tsx
import React, { memo, useCallback } from 'react';
import { useTranslation } from 'react-i18next';
import { Equino } from '@/domain/entities/Equino';
import { Card, Badge, Button } from '@/components/ui';
import { useEquinoActions } from '@/hooks/useEquinoActions';

interface EquinoCardProps {
  equino: Equino;
  onEdit?: (equino: Equino) => void;
  onDelete?: (equino: Equino) => void;
}

export const EquinoCard = memo(function EquinoCard({ 
  equino, 
  onEdit, 
  onDelete 
}: EquinoCardProps) {
  const { t } = useTranslation('equinos');
  const { handleEdit, handleDelete, isDeleting } = useEquinoActions({
    equino,
    onEdit,
    onDelete
  });

  const getStatusColor = useCallback((estado: string) => {
    const colors = {
      Activo: 'success',
      En_Rescate: 'warning',
      En_Rehabilitacion: 'info',
      Retirado: 'neutral',
      Fallecido: 'error'
    };
    return colors[estado] || 'neutral';
  }, []);

  return (
    <Card data-testid="equino-card">
      <Card.Header>
        <h3>{equino.nombre}</h3>
        <Badge color={getStatusColor(equino.estadoVital)}>
          {t(`estados.${equino.estadoVital}`)}
        </Badge>
      </Card.Header>
      
      <Card.Body>
        <dl>
          <div>
            <dt>{t('campos.microchip')}</dt>
            <dd>{equino.microchip}</dd>
          </div>
          <div>
            <dt>{t('campos.raza')}</dt>
            <dd>{equino.raza}</dd>
          </div>
          <div>
            <dt>{t('campos.sexo')}</dt>
            <dd>{t(`sexos.${equino.sexo}`)}</dd>
          </div>
        </dl>
      </Card.Body>
      
      <Card.Footer>
        <Button 
          variant="secondary" 
          onClick={handleEdit}
          aria-label={`${t('acciones.editar')} ${equino.nombre}`}
        >
          {t('acciones.editar')}
        </Button>
        <Button 
          variant="danger" 
          onClick={handleDelete}
          loading={isDeleting}
          disabled={isDeleting}
          aria-label={`${t('acciones.eliminar')} ${equino.nombre}`}
        >
          {t('acciones.eliminar')}
        </Button>
      </Card.Footer>
    </Card>
  );
});
```

### 3.3. Python (AI/ML)

**Configuración de Proyecto:**

```toml
# pyproject.toml
[tool.poetry]
name = "hayate-ai"
version = "2.0.0"
description = "HAYATE AI Platform - Machine Learning Models"
authors = ["HAYATE Team <dev@hayate.io>"]
license = "Proprietary"

[tool.poetry.dependencies]
python = "^3.11"
tensorflow = "^2.15.0"
pytorch = "^2.1.0"
scikit-learn = "^1.3.0"
pandas = "^2.1.0"
numpy = "^1.26.0"
opencv-python = "^4.8.0"
pillow = "^10.0.0"

[tool.poetry.dev-dependencies]
pytest = "^7.4.0"
pytest-cov = "^4.1.0"
black = "^23.0.0"
ruff = "^0.1.0"
mypy = "^1.6.0"
pre-commit = "^3.5.0"

[tool.black]
line-length = 100
target-version = ['py311']

[tool.ruff]
line-length = 100
select = ["E", "F", "W", "I", "N", "UP", "B", "A", "C4", "SIM"]

[tool.mypy]
python_version = "3.11"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
disallow_incomplete_defs = true
check_untyped_defs = true
```

**Estructura de Proyecto:**

```
src/
├── models/
│   ├── base_model.py
│   ├── lesion_detection.py
│   ├── disease_classification.py
│   └── matching_algorithm.py
├── data/
│   ├── loaders/
│   ├── preprocessors/
│   ├── augmenters/
│   └── validators/
├── training/
│   ├── trainers/
│   ├── evaluators/
│   └── callbacks/
├── inference/
│   ├── predictors/
│   ├── postprocessors/
│   └── exporters/
├── utils/
│   ├── logging.py
│   ├── metrics.py
│   └── config.py
└── tests/
    ├── unit/
    ├── integration/
    └── e2e/
```

**Reglas de Código:**

```python
# ✅ CORRECTO: Type hints, docstrings, manejo de errores
from typing import Optional, Dict, Any
import logging
from dataclasses import dataclass

logger = logging.getLogger(__name__)

@dataclass(frozen=True)
class PredictionResult:
    """Resultado de predicción de modelo ML."""
    label: str
    confidence: float
    bounding_box: Optional[Dict[str, float]]
    model_version: str
    inference_time_ms: float

class LesionDetector:
    """Detector de lesiones en equinos usando Computer Vision."""
    
    def __init__(
        self,
        model_path: str,
        confidence_threshold: float = 0.7,
        device: str = "cpu"
    ) -> None:
        self._model_path = model_path
        self._confidence_threshold = confidence_threshold
        self._device = device
        self._model = self._load_model()
    
    def _load_model(self) -> Any:
        """Carga el modelo desde el path especificado."""
        try:
            model = tf.keras.models.load_model(self._model_path)
            logger.info(f"Model loaded from {self._model_path}")
            return model
        except Exception as e:
            logger.error(f"Failed to load model: {e}")
            raise ModelLoadError(f"Cannot load model from {self._model_path}") from e
    
    def predict(self, image: np.ndarray) -> PredictionResult:
        """
        Predice lesiones en una imagen.
        
        Args:
            image: Array numpy de la imagen (H, W, C)
            
        Returns:
            PredictionResult con label, confidence y bounding box
            
        Raises:
            InvalidInputError: Si la imagen no tiene el formato correcto
            InferenceError: Si falla la inferencia
        """
        if image.ndim != 3:
            raise InvalidInputError(f"Expected 3D array, got {image.ndim}D")
        
        try:
            preprocessed = self._preprocess(image)
            predictions = self._model.predict(preprocessed)
            
            label, confidence = self._postprocess(predictions)
            
            if confidence < self._confidence_threshold:
                logger.warning(
                    f"Low confidence prediction: {confidence:.2f} < {self._confidence_threshold}"
                )
            
            return PredictionResult(
                label=label,
                confidence=confidence,
                bounding_box=None,
                model_version=self._model_version,
                inference_time_ms=0.0
            )
        except Exception as e:
            logger.error(f"Inference failed: {e}", exc_info=True)
            raise InferenceError(f"Prediction failed: {e}") from e
```

```python
# ❌ INCORRECTO: Sin type hints, sin docstrings, manejo de errores pobre
class LesionDetector:
    def __init__(self, model_path):
        self.model = load_model(model_path)
    
    def predict(self, image):
        result = self.model.predict(image)
        return result
```

### 3.4. Go (Infraestructura)

**Estructura de Proyecto:**

```
cmd/
├── api/
│   └── main.go
├── worker/
│   └── main.go
└── cli/
    └── main.go

internal/
├── domain/
│   ├── entity/
│   ├── valueobject/
│   ├── repository/
│   └── service/
├── application/
│   ├── usecase/
│   ├── dto/
│   └── mapper/
├── infrastructure/
│   ├── persistence/
│   ├── external/
│   └── config/
└── api/
    ├── handler/
    ├── middleware/
    └── router/

pkg/
├── errors/
├── logging/
├── tracing/
└── utils/

tests/
├── unit/
├── integration/
└── e2e/
```

**Reglas de Código:**

```go
// ✅ CORRECTO: Idiomatic Go, manejo de errores explícito, interfaces
package service

import (
    "context"
    "fmt"
    "time"

    "github.com/hayate/uma/internal/domain/entity"
    "github.com/hayate/uma/internal/domain/repository"
    "github.com/hayate/uma/pkg/errors"
    "github.com/hayate/uma/pkg/logging"
)

type EquinoService struct {
    repo    repository.EquinoRepository
    logger  logging.Logger
}

func NewEquinoService(
    repo repository.EquinoRepository,
    logger logging.Logger,
) *EquinoService {
    return &EquinoService{
        repo:   repo,
        logger: logger,
    }
}

func (s *EquinoService) CreateEquino(
    ctx context.Context,
    cmd CreateEquinoCommand,
) (*entity.Equino, error) {
    ctx, span := tracing.Start(ctx, "EquinoService.CreateEquino")
    defer span.End()

    s.logger.InfoContext(ctx, "Creating equino", 
        "microchip", cmd.Microchip,
        "nombre", cmd.Nombre,
    )

    existing, err := s.repo.FindByMicrochip(ctx, cmd.Microchip)
    if err != nil {
        return nil, fmt.Errorf("finding equino by microchip: %w", err)
    }
    if existing != nil {
        return nil, errors.NewDuplicateMicrochipError(cmd.Microchip)
    }

    equino, err := entity.NewEquino(cmd)
    if err != nil {
        return nil, fmt.Errorf("creating equino entity: %w", err)
    }

    saved, err := s.repo.Save(ctx, equino)
    if err != nil {
        return nil, fmt.Errorf("saving equino: %w", err)
    }

    s.logger.InfoContext(ctx, "Equino created successfully",
        "equino_id", saved.ID,
        "microchip", saved.Microchip,
    )

    return saved, nil
}
```

```go
// ❌ INCORRECTO: Ignorar errores, no usar context, logging inconsistente
func (s *EquinoService) CreateEquino(cmd CreateEquinoCommand) *entity.Equino {
    existing, _ := s.repo.FindByMicrochip(cmd.Microchip)
    if existing != nil {
        return nil
    }
    
    equino := entity.NewEquino(cmd)
    saved, _ := s.repo.Save(equino)
    
    fmt.Println("Equino created")
    
    return saved
}
```

---

## 4. Naming Conventions

### 4.1. General Naming Rules

| Elemento | Convención | Ejemplo | Anti-ejemplo |
|----------|-----------|---------|--------------|
| **Archivos** | kebab-case | `equino-service.ts` | `equinoService.ts`, `EquinoService.ts` |
| **Carpetas** | kebab-case | `domain/entities/` | `domain/Entities/` |
| **Variables** | camelCase | `equinoId`, `fechaNacimiento` | `equino_id`, `EquinoId` |
| **Constantes** | UPPER_SNAKE_CASE | `MAX_RETRY_ATTEMPTS` | `maxRetryAttempts` |
| **Funciones** | camelCase | `createEquino()`, `findByMicrochip()` | `create_equino()`, `CreateEquino()` |
| **Clases** | PascalCase | `EquinoService`, `HistoriaClinica` | `equinoService`, `historia_clinica` |
| **Interfaces** | PascalCase con "I" o sin prefijo | `IEquinoRepository` o `EquinoRepository` | `iEquinoRepository` |
| **Enums** | PascalCase | `EstadoVital`, `TipoRescate` | `estado_vital`, `EstadoVitalEnum` |
| **Enum Values** | PascalCase | `EstadoVital.Activo`, `EstadoVital.Fallecido` | `ACTIVO`, `activo` |
| **Types** | PascalCase | `EquinoDTO`, `CreateEquinoCommand` | `equinoDTO`, `CreateEquino` |
| **Tests** | kebab-case + .spec/.test | `equino-service.spec.ts` | `EquinoServiceTest.ts` |

### 4.2. Domain-Specific Naming

**Entidades de Dominio:**

```typescript
// ✅ CORRECTO: Nombres de dominio, no técnicos
class Equino { }
class HistoriaClinica { }
class Rescate { }
class Adopcion { }

// ❌ INCORRECTO: Nombres técnicos o genéricos
class Entity { }
class Record { }
class Data { }
class Object { }
```

**Value Objects:**

```typescript
// ✅ CORRECTO: Nombres que expresan el concepto
class Microchip { }
class UELN { }
class FechaNacimiento { }
class EstadoVital { }

// ❌ INCORRECTO: Tipos primitivos o genéricos
class String { }
class Number { }
class Value { }
```

**Use Cases:**

```typescript
// ✅ CORRECTO: Verbos en infinitivo + sustantivo
class RegistrarEquino { }
class ConsultarHistoriaClinica { }
class EjecutarRescate { }
class FormalizarAdopcion { }

// ❌ INCORRECTO: Sustantivos o nombres vagos
class EquinoHandler { }
class HistoriaManager { }
class RescateController { }
```

### 4.3. API Naming

**Endpoints REST:**

```typescript
// ✅ CORRECTO: Sustantivos plurales, kebab-case, versionados
GET    /v1/equinos
GET    /v1/equinos/:id
POST   /v1/equinos
PUT    /v1/equinos/:id
PATCH  /v1/equinos/:id/estado-vital
DELETE /v1/equinos/:id

GET    /v1/equinos/:id/historia-clinica
POST   /v1/equinos/:id/certificados

// ❌ INCORRECTO: Verbos en URLs, camelCase, sin versionar
GET    /getEquinos
POST   /createEquino
GET    /v1/getEquinoById/:id
GET    /equinos/:id/historiaClinica
```

**Eventos de Dominio:**

```typescript
// ✅ CORRECTO: Sustantivo + verbo en pasado, PascalCase
class EquinoRegistrado { }
class HistoriaClinicaActualizada { }
class RescateIniciado { }
class AdopcionFormalizada { }
class CertificadoEmitido { }

// ❌ INCORRECTO: Verbos en infinitivo, camelCase
class registerEquino { }
class updateHistoriaClinica { }
class startRescate { }
```

---

## 5. Estructura de Proyectos

### 5.1. Monorepo Structure

```
hayate/
├── apps/
│   ├── api/                    # Backend API (NestJS)
│   ├── web/                    # Frontend Web (Next.js)
│   ├── mobile/                 # Mobile App (React Native)
│   └── worker/                 # Background Workers
├── packages/
│   ├── domain/                 # Domain models y logic
│   ├── application/            # Application services
│   ├── infrastructure/         # External adapters
│   ├── shared/                 # Shared utilities
│   ├── ui/                     # Shared UI components
│   └── config/                 # Shared configurations
├── tools/
│   ├── generators/             # Code generators
│   ├── scripts/                # Utility scripts
│   └── templates/              # Project templates
├── docs/
│   ├── architecture/           # Architecture docs
│   ├── api/                    # API documentation
│   └── guides/                 # Developer guides
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── performance/
└── root configuration files
    ├── package.json
    ├── tsconfig.json
    ├── eslint.config.js
    ├── prettier.config.js
    └── nx.json
```

### 5.2. Module Structure (Clean Architecture)

```
src/
├── domain/
│   ├── entities/
│   │   ├── equino.entity.ts
│   │   ├── equino.entity.spec.ts
│   │   └── index.ts
│   ├── value-objects/
│   │   ├── microchip.value-object.ts
│   │   └── index.ts
│   ├── aggregates/
│   │   ├── equino.aggregate.ts
│   │   └── index.ts
│   ├── events/
│   │   ├── equino-registrado.event.ts
│   │   └── index.ts
│   ├── services/
│   │   ├── identidad.service.ts
│   │   └── index.ts
│   ├── repositories/
│   │   ├── equino.repository.interface.ts
│   │   └── index.ts
│   └── errors/
│       ├── equino.errors.ts
│       └── index.ts
├── application/
│   ├── use-cases/
│   │   ├── registrar-equino/
│   │   │   ├── registrar-equino.use-case.ts
│   │   │   ├── registrar-equino.use-case.spec.ts
│   │   │   ├── registrar-equino.command.ts
│   │   │   └── index.ts
│   │   └── index.ts
│   ├── dto/
│   │   ├── equino.dto.ts
│   │   └── index.ts
│   ├── mappers/
│   │   ├── equino.mapper.ts
│   │   └── index.ts
│   └── interfaces/
│       ├── handlers/
│       └── index.ts
├── infrastructure/
│   ├── persistence/
│   │   ├── postgresql/
│   │   │   ├── equino-postgresql.repository.ts
│   │   │   ├── equino.schema.ts
│   │   │   └── index.ts
│   │   └── index.ts
│   ├── external-services/
│   │   ├── shugo/
│   │   ├── senasa/
│   │   └── index.ts
│   ├── message-queue/
│   │   ├── rabbitmq/
│   │   └── index.ts
│   └── cache/
│       ├── redis/
│       └── index.ts
├── api/
│   ├── controllers/
│   │   ├── equino.controller.ts
│   │   ├── equino.controller.spec.ts
│   │   └── index.ts
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   ├── logging.middleware.ts
│   │   └── index.ts
│   ├── routes/
│   │   ├── equino.routes.ts
│   │   └── index.ts
│   ├── validators/
│   │   ├── equino.validator.ts
│   │   └── index.ts
│   └── index.ts
└── shared/
    ├── utils/
    ├── constants/
    ├── types/
    └── errors/
```

### 5.3. File Organization Rules

1. **Un archivo = Una responsabilidad principal**
2. **Máximo 300 líneas por archivo** (excepto tests)
3. **Exportaciones explícitas** con `index.ts`
4. **Tests junto al código** (`.spec.ts` o `.test.ts`)
5. **Imports ordenados**: externos → internos → relativos
6. **No circular dependencies** (validar con madge)

---

## 6. Patrones de Diseño

### 6.1. Patrones Recomendados

| Patrón | Cuándo Usar | Ejemplo en HAYATE |
|--------|-------------|-------------------|
| **Repository** | Abstracción de persistencia | `EquinoRepository` |
| **Factory** | Creación compleja de objetos | `EquinoFactory.create()` |
| **Strategy** | Algoritmos intercambiables | `PaymentStrategy` (Stripe, MercadoPago) |
| **Observer** | Eventos y notificaciones | `EventPublisher`, `EventSubscriber` |
| **Decorator** | Extender funcionalidad | `@Cacheable()`, `@LogExecutionTime()` |
| **Adapter** | Integrar sistemas externos | `SENASAAdapter`, `FEIAdapter` |
| **Command** | Encapsular operaciones | `RegistrarEquinoCommand` |
| **Result** | Manejo de errores funcional | `Result<T, E>` |
| **CQRS** | Separar lecturas y escrituras | `QueryHandler`, `CommandHandler` |
| **Event Sourcing** | Trazabilidad completa | `EventStore`, `Aggregate` |

### 6.2. Result Pattern para Manejo de Errores

```typescript
// shared/utils/result.ts
export class Result<T, E = Error> {
  private constructor(
    private readonly _value: T | null,
    private readonly _error: E | null,
    private readonly _isSuccess: boolean
  ) {}

  static ok<T>(value: T): Result<T, never> {
    return new Result(value, null, true);
  }

  static fail<E>(error: E): Result<never, E> {
    return new Result(null, error, false);
  }

  get isSuccess(): boolean {
    return this._isSuccess;
  }

  get isFailure(): boolean {
    return !this._isSuccess;
  }

  get value(): T {
    if (this.isFailure) {
      throw new Error('Cannot get value from failed result');
    }
    return this._value as T;
  }

  get error(): E {
    if (this.isSuccess) {
      throw new Error('Cannot get error from successful result');
    }
    return this._error as E;
  }

  map<U>(fn: (value: T) => U): Result<U, E> {
    if (this.isFailure) {
      return Result.fail(this.error);
    }
    return Result.ok(fn(this.value));
  }

  async mapAsync<U>(fn: (value: T) => Promise<U>): Promise<Result<U, E>> {
    if (this.isFailure) {
      return Result.fail(this.error);
    }
    const result = await fn(this.value);
    return Result.ok(result);
  }

  match<U>(patterns: {
    ok: (value: T) => U;
    fail: (error: E) => U;
  }): U {
    if (this.isSuccess) {
      return patterns.ok(this.value);
    }
    return patterns.fail(this.error);
  }
}
```

**Uso:**

```typescript
// ✅ CORRECTO: Manejo explícito de errores
async function registrarEquino(command: RegistrarEquinoCommand): Promise<void> {
  const result = await equinoService.create(command);
  
  result.match({
    ok: (equino) => {
      logger.info('Equino registrado', { equinoId: equino.id });
      res.status(201).json(equino);
    },
    fail: (error) => {
      if (error instanceof DuplicateMicrochipError) {
        res.status(409).json({ error: error.message });
      } else {
        logger.error('Error registrando equino', { error });
        res.status(500).json({ error: 'Error interno' });
      }
    }
  });
}
```

### 6.3. Dependency Injection

```typescript
// infrastructure/di/container.ts
import { Container } from 'inversify';
import { TYPES } from './types';

const container = new Container();

// Domain
container.bind<EquinoRepository>(TYPES.EquinoRepository)
  .to(PostgreSQLEquinoRepository);
container.bind<EventPublisher>(TYPES.EventPublisher)
  .to(RabbitMQEventPublisher);

// Application
container.bind<RegistrarEquinoUseCase>(TYPES.RegistrarEquinoUseCase)
  .to(RegistrarEquinoUseCase);

// Infrastructure
container.bind<Logger>(TYPES.Logger)
  .to(WinstonLogger);
container.bind<CacheService>(TYPES.CacheService)
  .to(RedisCacheService);

export { container };
```

---

## 7. Anti-Patterns

### 7.1. Anti-Patterns Prohibidos

| Anti-Pattern | Descripción | Por qué es Malo | Alternativa |
|--------------|-------------|-----------------|-------------|
| **God Object** | Clase que hace todo | Difícil de mantener, testear | Single Responsibility |
| **Spaghetti Code** | Flujo de control enredado | Ilegible, imposible de debuggear | Funciones pequeñas, claras |
| **Copy-Paste** | Duplicación de código | Bugs se replican, mantenimiento costoso | DRY, shared utilities |
| **Magic Numbers** | Números sin contexto | Ilegible, difícil de cambiar | Constantes con nombres |
| **God Function** | Función de 100+ líneas | Difícil de entender, testear | Funciones pequeñas (< 30 líneas) |
| **Deep Nesting** | 4+ niveles de anidación | Ilegible, complejo | Early returns, guard clauses |
| **Silent Failures** | Errores ignorados | Bugs ocultos, difícil debugging | Manejo explícito de errores |
| **Global State** | Variables globales mutables | Race conditions, difícil testing | Dependency injection |
| **Premature Optimization** | Optimizar sin medir | Complejidad innecesaria | Profile first, optimize later |
| **Big Ball of Mud** | Sin arquitectura clara | Imposible de mantener | Clean Architecture |

### 7.2. Ejemplos de Anti-Patterns

```typescript
// ❌ God Object
class EquinoService {
  create() { }
  update() { }
  delete() { }
  findByMicrochip() { }
  findByNombre() { }
  calculateAge() { }
  generateCertificate() { }
  sendEmail() { }
  logAction() { }
  // 50 métodos más...
}

// ✅ CORRECTO: Separación de responsabilidades
class EquinoWriteService {
  create() { }
  update() { }
  delete() { }
}

class EquinoReadService {
  findByMicrochip() { }
  findByNombre() { }
}

class EquinoCertificateService {
  generateCertificate() { }
}

class NotificationService {
  sendEmail() { }
}
```

```typescript
// ❌ Magic Numbers
if (user.age > 18 && user.age < 65) {
  if (score >= 70) {
    return 'approved';
  }
}

// ✅ CORRECTO: Constantes con nombres
const EDAD_MINIMA_ADOPTANTE = 18;
const EDAD_MAXIMA_ADOPTANTE = 65;
const SCORE_MINIMO_APROBACION = 70;

if (user.age > EDAD_MINIMA_ADOPTANTE && user.age < EDAD_MAXIMA_ADOPTANTE) {
  if (score >= SCORE_MINIMO_APROBACION) {
    return EstadoAdopcion.Aprobado;
  }
}
```

```typescript
// ❌ Deep Nesting
function processAdoption(adoption) {
  if (adoption) {
    if (adoption.applicant) {
      if (adoption.applicant.verified) {
        if (adoption.applicant.score > 70) {
          if (adoption.equino) {
            if (adoption.equino.available) {
              // 100 líneas de lógica...
            }
          }
        }
      }
    }
  }
}

// ✅ CORRECTO: Early returns y guard clauses
function processAdoption(adoption: Adoption): Result<Adoption, AdoptionError> {
  if (!adoption) {
    return Result.fail(new AdoptionNotFoundError());
  }
  
  if (!adoption.applicant?.verified) {
    return Result.fail(new ApplicantNotVerifiedError());
  }
  
  if (adoption.applicant.score < SCORE_MINIMO_APROBACION) {
    return Result.fail(new ApplicantScoreTooLowError());
  }
  
  if (!adoption.equino?.available) {
    return Result.fail(new EquinoNotAvailableError());
  }
  
  // Lógica principal (máximo 20-30 líneas)
  return Result.ok(adoption);
}
```

---

## 8. Manejo de Errores

### 8.1. Error Hierarchy

```typescript
// shared/errors/base.errors.ts
export class AppError extends Error {
  constructor(
    public readonly code: string,
    message: string,
    public readonly statusCode: number,
    public readonly cause?: Error
  ) {
    super(message);
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }
}

// shared/errors/domain.errors.ts
export class DomainError extends AppError {
  constructor(code: string, message: string, cause?: Error) {
    super(code, message, 400, cause);
  }
}

export class DuplicateMicrochipError extends DomainError {
  constructor(microchip: string) {
    super(
      'DUPLICATE_MICROCHIP',
      `Equino con microchip ${microchip} ya está registrado`,
    );
  }
}

export class InvalidEstadoVitalError extends DomainError {
  constructor(from: string, to: string) {
    super(
      'INVALID_TRANSITION',
      `Transición de estado no permitida: ${from} → ${to}`,
    );
  }
}

// shared/errors/infrastructure.errors.ts
export class InfrastructureError extends AppError {
  constructor(code: string, message: string, cause?: Error) {
    super(code, message, 500, cause);
  }
}

export class DatabaseConnectionError extends InfrastructureError {
  constructor(cause?: Error) {
    super('DATABASE_CONNECTION', 'Error de conexión a base de datos', cause);
  }
}

// shared/errors/external.errors.ts
export class ExternalServiceError extends AppError {
  constructor(service: string, code: string, message: string, statusCode: number) {
    super(
      `EXTERNAL_${service}_${code}`,
      `Error en servicio externo ${service}: ${message}`,
      statusCode,
    );
  }
}
```

### 8.2. Error Handling Strategy

```typescript
// api/middleware/error-handler.middleware.ts
export function errorHandler(
  error: Error,
  req: Request,
  res: Response,
  next: NextFunction
): void {
  // Log structured error
  logger.error('Unhandled error', {
    error: {
      name: error.name,
      message: error.message,
      stack: error.stack,
      code: (error as AppError).code,
      statusCode: (error as AppError).statusCode,
    },
    request: {
      method: req.method,
      url: req.url,
      userId: req.user?.id,
      tenantId: req.headers['x-hayate-tenant-id'],
    },
  });

  // Handle known errors
  if (error instanceof AppError) {
    res.status(error.statusCode).json({
      error: {
        code: error.code,
        message: error.message,
        details: (error as any).details,
        requestId: req.id,
        timestamp: new Date().toISOString(),
      },
    });
    return;
  }

  // Handle unknown errors
  res.status(500).json({
    error: {
      code: 'INTERNAL_ERROR',
      message: 'Error interno del servidor',
      requestId: req.id,
      timestamp: new Date().toISOString(),
    },
  });
}
```

### 8.3. Error Boundaries en React

```typescript
// components/ErrorBoundary.tsx
import React, { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, errorInfo: ErrorInfo) => void;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo): void {
    logger.error('React component error', {
      error: error.message,
      componentStack: errorInfo.componentStack,
    });
    
    this.props.onError?.(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div role="alert" className="error-boundary">
          <h2>Algo salió mal</h2>
          <p>
            Ha ocurrido un error inesperado. Por favor, recarga la página 
            o contacta a soporte si el problema persiste.
          </p>
          <Button onClick={() => window.location.reload()}>
            Recargar página
          </Button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

---

## 9. Logging y Observabilidad

### 9.1. Structured Logging

```typescript
// shared/utils/logger.ts
import winston from 'winston';
import { CorrelationId } from './correlation-id';

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  defaultMeta: {
    service: 'hayate-uma',
    version: process.env.APP_VERSION,
    environment: process.env.NODE_ENV,
  },
  transports: [
    new winston.transports.Console({
      format: winston.format.combine(
        winston.format.colorize(),
        winston.format.simple()
      ),
    }),
    new winston.transports.File({ 
      filename: 'error.log', 
      level: 'error' 
    }),
    new winston.transports.File({ 
      filename: 'combined.log' 
    }),
  ],
});

// Helper para agregar correlation ID
export function createLogger(module: string) {
  return {
    info: (message: string, meta?: Record<string, unknown>) => {
      logger.info(message, {
        module,
        correlationId: CorrelationId.get(),
        ...meta,
      });
    },
    error: (message: string, meta?: Record<string, unknown>) => {
      logger.error(message, {
        module,
        correlationId: CorrelationId.get(),
        ...meta,
      });
    },
    warn: (message: string, meta?: Record<string, unknown>) => {
      logger.warn(message, {
        module,
        correlationId: CorrelationId.get(),
        ...meta,
      });
    },
    debug: (message: string, meta?: Record<string, unknown>) => {
      logger.debug(message, {
        module,
        correlationId: CorrelationId.get(),
        ...meta,
      });
    },
  };
}
```

**Uso:**

```typescript
const logger = createLogger('EquinoService');

logger.info('Equino registrado exitosamente', {
  equinoId: equino.id,
  microchip: equino.microchip,
  tenantId: tenantId,
  duration: performance.now() - startTime,
});

logger.error('Error al registrar equino', {
  error: error.message,
  stack: error.stack,
  command: sanitize(command), // Nunca loguear datos sensibles
});
```

### 9.2. OpenTelemetry Integration

```typescript
// shared/utils/tracing.ts
import { trace, context, SpanStatusCode } from '@opentelemetry/api';

const tracer = trace.getTracer('hayate-uma');

export async function withSpan<T>(
  name: string,
  fn: (span: any) => Promise<T>,
  attributes?: Record<string, string | number | boolean>
): Promise<T> {
  return tracer.startActiveSpan(name, async (span) => {
    try {
      if (attributes) {
        Object.entries(attributes).forEach(([key, value]) => {
          span.setAttribute(key, value);
        });
      }
      
      const result = await fn(span);
      span.setStatus({ code: SpanStatusCode.OK });
      return result;
    } catch (error) {
      span.setStatus({
        code: SpanStatusCode.ERROR,
        message: error instanceof Error ? error.message : 'Unknown error',
      });
      span.recordException(error as Error);
      throw error;
    } finally {
      span.end();
    }
  });
}

// Uso
async function createEquino(command: CreateEquinoCommand) {
  return withSpan('EquinoService.create', async (span) => {
    span.setAttribute('equino.microchip', command.microchip);
    span.setAttribute('equino.nombre', command.nombre);
    
    const equino = await this.repository.save(command);
    
    span.setAttribute('equino.id', equino.id);
    
    return equino;
  }, {
    'service.name': 'uma',
    'operation.type': 'write',
  });
}
```

---

## 10. Seguridad en Código

### 10.1. Secure Coding Practices

**Input Validation:**

```typescript
// ✅ CORRECTO: Validación estricta con Zod
import { z } from 'zod';

const CreateEquinoSchema = z.object({
  microchip: z
    .string()
    .regex(/^[0-9]{15}$/, 'El microchip debe tener 15 dígitos numéricos'),
  nombre: z
    .string()
    .min(1, 'El nombre es obligatorio')
    .max(100, 'El nombre no puede tener más de 100 caracteres'),
  especie: z.enum(['Equus_caballus', 'Equus_asinus']),
  raza: z.string().max(50),
  sexo: z.enum(['Macho', 'Hembra', 'Capón']),
  fechaNacimiento: z.coerce.date(),
  tenantId: z.string().uuid(),
});

type CreateEquinoCommand = z.infer<typeof CreateEquinoSchema>;

// Validación en controller
async function createEquino(req: Request, res: Response) {
  const validationResult = CreateEquinoSchema.safeParse(req.body);
  
  if (!validationResult.success) {
    return res.status(400).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Datos de entrada inválidos',
        details: validationResult.error.issues,
      },
    });
  }
  
  const command = validationResult.data;
  // ... continuar con lógica de negocio
}
```

**SQL Injection Prevention:**

```typescript
// ✅ CORRECTO: Parameterized queries
const equino = await db.query(
  'SELECT * FROM equinos WHERE microchip = $1 AND tenant_id = $2',
  [microchip, tenantId]
);

// ❌ INCORRECTO: String concatenation
const equino = await db.query(
  `SELECT * FROM equinos WHERE microchip = '${microchip}' AND tenant_id = '${tenantId}'`
);
```

**XSS Prevention:**

```typescript
// ✅ CORRECTO: React escapes by default
function EquinoName({ name }: { name: string }) {
  return <h1>{name}</h1>; // Auto-escaped
}

// ❌ INCORRECTO: dangerouslySetInnerHTML
function EquinoName({ name }: { name: string }) {
  return <h1 dangerouslySetInnerHTML={{ __html: name }} />; // XSS vulnerability
}
```

**Secrets Management:**

```typescript
// ✅ CORRECTO: Environment variables, nunca hardcodeados
const databaseUrl = process.env.DATABASE_URL;
const apiKey = process.env.SENASA_API_KEY;

// ❌ INCORRECTO: Secrets en código
const databaseUrl = 'postgresql://user:password@localhost:5432/hayate';
const apiKey = 'sk-1234567890abcdef';
```

### 10.2. Cryptographic Standards

```typescript
// ✅ CORRECTO: PQC hybrid signatures
import { Ed25519, MLDSA } from '@hayate/crypto';

async function signDocument(document: Buffer): Promise<HybridSignature> {
  const classicalSignature = await Ed25519.sign(document, privateKey);
  const pqcSignature = await MLDSA.sign(document, pqcPrivateKey);
  
  return {
    classical: classicalSignature,
    pqc: pqcSignature,
    timestamp: new Date().toISOString(),
    algorithm: 'hybrid-ed25519-ml-dsa-65',
  };
}

// ❌ INCORRECTO: Algoritmos débiles
import { createHash } from 'crypto';

const hash = createHash('md5').update(data).digest('hex'); // MD5 is broken
const signature = crypto.createSign('RSA-SHA1').update(data).sign(privateKey); // SHA1 is weak
```

---

## 11. Performance

### 11.1. Performance Best Practices

**Database Queries:**

```typescript
// ✅ CORRECTO: Selective fields, pagination, indexing
const equinos = await db.query(
  `SELECT id, nombre, microchip, estado_vital 
   FROM equinos 
   WHERE tenant_id = $1 
   AND estado_vital = $2
   ORDER BY created_at DESC
   LIMIT $3 OFFSET $4`,
  [tenantId, estadoVital, limit, offset]
);

// ❌ INCORRECTO: SELECT *, sin paginación
const equinos = await db.query(
  `SELECT * FROM equinos WHERE tenant_id = '${tenantId}'`
);
```

**Caching:**

```typescript
// ✅ CORRECTO: Cache con TTL y invalidación
class EquinoCacheService {
  private readonly CACHE_TTL = 300; // 5 minutos
  
  async getEquino(id: string): Promise<Equino | null> {
    const cacheKey = `equino:${id}`;
    
    const cached = await this.cache.get(cacheKey);
    if (cached) {
      return JSON.parse(cached);
    }
    
    const equino = await this.repository.findById(id);
    if (equino) {
      await this.cache.set(cacheKey, JSON.stringify(equino), this.CACHE_TTL);
    }
    
    return equino;
  }
  
  async invalidateCache(id: string): Promise<void> {
    await this.cache.del(`equino:${id}`);
  }
}
```

**Lazy Loading:**

```typescript
// ✅ CORRECTO: Lazy loading de relaciones
class Equino {
  private _historiaClinica?: HistoriaClinica;
  
  async getHistoriaClinica(): Promise<HistoriaClinica> {
    if (!this._historiaClinica) {
      this._historiaClinica = await this.historiaClinicaRepository
        .findByEquinoId(this.id);
    }
    return this._historiaClinica;
  }
}
```

### 11.2. Performance Metrics

| Métrica | Target | Medición |
|---------|--------|----------|
| **API Response Time (p95)** | < 200ms | APM (Datadog, New Relic) |
| **Database Query Time (p95)** | < 100ms | Query profiler |
| **Time to First Byte (TTFB)** | < 100ms | Synthetic monitoring |
| **Largest Contentful Paint (LCP)** | < 2.5s | RUM (Real User Monitoring) |
| **First Input Delay (FID)** | < 100ms | RUM |
| **Cumulative Layout Shift (CLS)** | < 0.1 | RUM |
| **Bundle Size (initial)** | < 250KB | Webpack analyzer |
| **Memory Usage** | < 512MB per instance | APM |
| **CPU Usage** | < 70% average | APM |

---

## 12. Testing en Código

### 12.1. Unit Testing Standards

```typescript
// domain/entities/equino.entity.spec.ts
import { Equino } from './equino.entity';
import { Microchip } from '../value-objects/microchip.value-object';
import { InvalidEstadoVitalError } from '../errors/equino.errors';

describe('Equino', () => {
  describe('create', () => {
    it('should create a valid equino with correct data', () => {
      const command = {
        microchip: '012345678901234',
        nombre: 'Relámpago',
        especie: 'Equus_caballus' as const,
        raza: 'Criollo',
        sexo: 'Macho' as const,
        fechaNacimiento: new Date('2020-05-15'),
      };
      
      const equino = Equino.create(command);
      
      expect(equino.id).toBeDefined();
      expect(equino.microchip.value).toBe('012345678901234');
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
        microchip: '012345678901234',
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
        microchip: '012345678901234',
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

### 12.2. Test Naming Convention

```typescript
describe('ClassName', () => {
  describe('methodName', () => {
    it('should [expected behavior] when [condition]', () => {
      // Arrange
      // Act
      // Assert
    });
    
    it('should throw [ErrorType] when [invalid condition]', () => {
      // Arrange
      // Act & Assert
    });
  });
});
```

### 12.3. Test Coverage Requirements

| Component Type | Minimum Coverage | Critical Paths |
|----------------|------------------|----------------|
| **Domain Entities** | 95% | 100% |
| **Value Objects** | 100% | 100% |
| **Use Cases** | 90% | 100% |
| **Repositories** | 85% | 100% |
| **Controllers** | 80% | 100% |
| **Utilities** | 85% | 100% |
| **Cryptographic Functions** | 100% | 100% |

---

## 13. Documentación de Código

### 13.1. JSDoc/TSDoc Standards

```typescript
/**
 * Servicio para gestionar la identidad y ciclo de vida de equinos.
 * 
 * @remarks
 * Este servicio es responsable de:
 * - Registrar nuevos equinos con identidad única
 * - Gestionar transiciones de estado vital
 * - Emitir eventos de dominio para trazabilidad
 * 
 * @example
 * ```typescript
 * const service = new EquinoService(repository, eventPublisher);
 * const result = await service.create({
 *   microchip: '012345678901234',
 *   nombre: 'Relámpago',
 *   especie: 'Equus_caballus',
 * });
 * 
 * if (result.isSuccess()) {
 *   console.log('Equino creado:', result.value.id);
 * }
 * ```
 */
export class EquinoService {
  /**
   * Registra un nuevo equino en el sistema.
   * 
   * @param command - Comando con los datos del equino a registrar
   * @returns Result con el equino creado o un error de dominio
   * 
   * @throws {DuplicateMicrochipError} Si el microchip ya está registrado
   * @throws {InvalidEquinoDataError} Si los datos del equino son inválidos
   * 
   * @example
   * ```typescript
   * const command: CreateEquinoCommand = {
   *   microchip: '012345678901234',
   *   nombre: 'Relámpago',
   *   especie: 'Equus_caballus',
   *   raza: 'Criollo',
   *   sexo: 'Macho',
   *   fechaNacimiento: new Date('2020-05-15'),
   * };
   * 
   * const result = await service.create(command);
   * ```
   */
  async create(command: CreateEquinoCommand): Promise<Result<Equino, EquinoError>> {
    // Implementation
  }
}
```

### 13.2. ADR (Architecture Decision Records)

```markdown
# ADR-001: Usar Result Pattern para Manejo de Errores

## Estado
Aceptado

## Contexto
Necesitamos un manejo de errores explícito y tipado en el dominio, 
sin depender de excepciones que pueden ser ignoradas.

## Decisión
Implementar el patrón Result<T, E> para todas las operaciones de dominio 
que pueden fallar.

## Consecuencias
### Positivas
- Errores explícitos y tipados
- No se pueden ignorar accidentalmente
- Mejor testabilidad

### Negativas
- Más verboso que try/catch
- Curva de aprendizaje para el equipo
```

### 13.3. Code Comments Strategy

**Cuándo comentar:**

```typescript
// ✅ COMENTAR: Por qué, no qué
// Usamos CRDTs aquí porque necesitamos resolución automática de conflictos
// cuando múltiples rescatistas editan el mismo equino offline
const mergedState = crdtEngine.merge(localState, remoteState);

// ✅ COMENTAR: Workarounds y decisiones técnicas
// FIXME: Este workaround es necesario hasta que actualicemos a PostgreSQL 16
// que soporta JSONB native full-text search
const searchResults = await this.workaroundSearch(query);

// ✅ COMENTAR: TODOs con contexto y owner
// TODO(gaston): Migrar a ML-DSA cuando NIST publique el estándar final
// Expected: Q2 2027
const signature = this.signWithEd25519(document);

// ❌ NO COMENTAR: Obvio
// Obtener el equino por ID
const equino = await this.repository.findById(id);

// ❌ NO COMENTAR: Código muerto
// const oldFunction = () => { ... } // No se usa desde v2.0
```

---

## 14. Code Quality Tools

### 14.1. Toolchain

| Herramienta | Propósito | Configuración | Integración |
|-------------|-----------|---------------|-------------|
| **ESLint** | Linting TypeScript/React | `.eslintrc.json` | Pre-commit, CI/CD |
| **Prettier** | Formateo automático | `.prettierrc` | Pre-commit, CI/CD |
| **TypeScript** | Type checking | `tsconfig.json` | CI/CD |
| **Jest** | Unit testing | `jest.config.js` | CI/CD |
| **Playwright** | E2E testing | `playwright.config.ts` | CI/CD |
| **k6** | Performance testing | `k6.config.js` | CI/CD (staging) |
| **Snyk** | Dependency scanning | `snyk.config` | CI/CD |
| **SonarQube** | Code quality | `sonar-project.properties` | CI/CD |
| **Husky** | Git hooks | `.husky/` | Local |
| **lint-staged** | Lint en staged files | `lint-staged.config.js` | Pre-commit |

### 14.2. Pre-commit Hooks

```json
// .lintstagedrc.json
{
  "*.{ts,tsx}": [
    "eslint --fix",
    "prettier --write",
    "tsc --noEmit"
  ],
  "*.{js,jsx}": [
    "eslint --fix",
    "prettier --write"
  ],
  "*.py": [
    "black",
    "ruff check --fix",
    "mypy"
  ],
  "*.go": [
    "gofmt -w",
    "golangci-lint run --fix"
  ],
  "*.{json,md}": [
    "prettier --write"
  ]
}
```

### 14.3. CI/CD Quality Gates

```yaml
# .github/workflows/quality-gates.yml
name: Quality Gates

on:
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run lint
      - run: npm run format:check
  
  type-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run type-check
  
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
  
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run security:scan
      - uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
  
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
```

---

## 15. ADRs de Coding Standards

### 15.1. ADR-CS-001: TypeScript Strict Mode para Backend y Frontend

- **Estado**: Aceptado
- **Contexto**: Necesidad de type safety completo para prevenir bugs en runtime.
- **Decisión**: Habilitar `strict: true` en todos los proyectos TypeScript.
- **Consecuencias**:
  - ✅ Type safety completo
  - ✅ Mejor IDE support
  - ✅ Refactoring seguro
  - ⚠️ Curva de aprendizaje para desarrolladores junior
  - ⚠️ Más verboso inicialmente

### 15.2. ADR-CS-002: Clean Architecture con Domain-Driven Design

- **Estado**: Aceptado
- **Contexto**: Sistema complejo con 15 EPICs y 251 use cases necesita arquitectura escalable.
- **Decisión**: Implementar Clean Architecture con DDD para todos los motores de dominio.
- **Consecuencias**:
  - ✅ Separación de responsabilidades clara
  - ✅ Testabilidad de dominio
  - ✅ Escalabilidad
  - ⚠️ Más archivos y carpetas
  - ⚠️ Overhead inicial de setup

### 15.3. ADR-CS-003: Result Pattern sobre Excepciones para Dominio

- **Estado**: Aceptado
- **Contexto**: Las excepciones pueden ser ignoradas y hacen el flujo de errores implícito.
- **Decisión**: Usar Result<T, E> pattern para todas las operaciones de dominio.
- **Consecuencias**:
  - ✅ Errores explícitos y tipados
  - ✅ Mejor testabilidad
  - ✅ Flow typing
  - ⚠️ Más verboso
  - ⚠️ Requiere disciplina de equipo

### 15.4. ADR-CS-004: Structured Logging con OpenTelemetry

- **Estado**: Aceptado
- **Contexto**: Logs dispersos dificultan debugging y observabilidad.
- **Decisión**: Implementar structured logging con OpenTelemetry en todos los servicios.
- **Consecuencias**:
  - ✅ Correlación de logs con traces
  - ✅ Queryable logs
  - ✅ Mejor debugging
  - ⚠️ Overhead de performance (~5%)
  - ⚠️ Requiere cambio de mentalidad

### 15.5. ADR-CS-005: PQC Hybrid Signatures desde el Día 1

- **Estado**: Aceptado
- **Contexto**: Documentos legales deben tener validez 20+ años resistente a quantum attacks.
- **Decisión**: Implementar hybrid signatures (Ed25519 + ML-DSA) en todas las operaciones críticas.
- **Consecuencias**:
  - ✅ Validez legal 20+ años
  - ✅ Quantum-resistant
  - ✅ Compliance con NIST PQC
  - ⚠️ Firmas más grandes (~2.4KB)
  - ⚠️ Overhead computacional

### 15.6. ADR-CS-006: Monorepo con Nx para Gestión de Múltiples Paquetes

- **Estado**: Aceptado
- **Contexto**: 17 motores + 2 transversales necesitan coordinación y shared code.
- **Decisión**: Implementar monorepo con Nx para gestión de dependencias y builds.
- **Consecuencias**:
  - ✅ Shared code fácil
  - ✅ Atomic commits
  - ✅ Consistent tooling
  - ⚠️ Build times más largos
  - ⚠️ Complejidad de configuración

### 15.7. ADR-CS-007: Pre-commit Hooks con Husky y lint-staged

- **Estado**: Aceptado
- **Contexto**: Código inconsistente y errores de linting llegan a production.
- **Decisión**: Implementar pre-commit hooks para linting, formatting y type checking.
- **Consecuencias**:
  - ✅ Código consistente desde el commit
  - ✅ Menos errores en CI/CD
  - ✅ Mejor developer experience
  - ⚠️ Commit más lento (~2-5 segundos)
  - ⚠️ Requiere configuración inicial

---

## 16. Referencias Cruzadas

### 16.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **API Design Standards** | `00_Global/E_Calidad_Diseño/API_Design_Standards.md` | APIs siguen estos standards |
| **Testing Strategy** | `00_Global/E_Calidad_Diseño/Testing_Strategy.md` | Testing de código |
| **Observability Strategy** | `00_Global/E_Calidad_Diseño/Observability_Strategy.md` | Logging y tracing |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Secure coding practices |
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD integration |

### 16.2. Estándares Externos

| Estándar | Organización | URL |
|----------|--------------|-----|
| **SOLID Principles** | Robert C. Martin | https://en.wikipedia.org/wiki/SOLID |
| **Clean Architecture** | Robert C. Martin | https://blog.cleancoder.com/ |
| **Domain-Driven Design** | Eric Evans | https://domainlanguage.com/ |
| **TypeScript Handbook** | Microsoft | https://www.typescriptlang.org/docs/ |
| **ESLint Rules** | ESLint | https://eslint.org/docs/rules/ |
| **Prettier Options** | Prettier | https://prettier.io/docs/en/options.html |
| **OpenTelemetry** | CNCF | https://opentelemetry.io/docs/ |
| **OWASP Secure Coding** | OWASP | https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/ |

### 16.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Linting** | ESLint, Ruff, golangci-lint | Code quality |
| **Formatting** | Prettier, Black, gofmt | Consistent style |
| **Type Checking** | TypeScript, mypy | Type safety |
| **Testing** | Jest, Pytest, Go testing | Unit/integration tests |
| **Security** | Snyk, Semgrep, CodeQL | Vulnerability scanning |
| **Performance** | k6, Lighthouse, Profiler | Performance testing |
| **Documentation** | TypeDoc, Sphinx, GoDoc | Auto-generated docs |
| **Git Hooks** | Husky, pre-commit | Pre-commit validation |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Coding Standards con principios, estándares por lenguaje (TypeScript, Python, Go), naming conventions, estructura de proyectos, patrones de diseño, anti-patterns, manejo de errores, logging, seguridad, performance, testing, documentación, tools y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** ESLint configuration (`00_Global/E_Calidad_Diseño/Code_Quality/.eslintrc.json`)
- **Anexo B:** Prettier configuration (`00_Global/E_Calidad_Diseño/Code_Quality/.prettierrc`)
- **Anexo C:** TypeScript configuration (`00_Global/E_Calidad_Diseño/Code_Quality/tsconfig.json`)
- **Anexo D:** Jest configuration (`00_Global/E_Calidad_Diseño/Code_Quality/jest.config.js`)
- **Anexo E:** Husky hooks (`00_Global/E_Calidad_Diseño/Code_Quality/.husky/`)
- **Anexo F:** Code templates (`00_Global/E_Calidad_Diseño/Code_Quality/Templates/`)
- **Anexo G:** ADR templates (`00_Global/E_Calidad_Diseño/Code_Quality/ADR_Template.md`)
- **Anexo H:** SOLID Principles (`https://en.wikipedia.org/wiki/SOLID`)
- **Anexo I:** Clean Architecture (`https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html`)
- **Anexo J:** Domain-Driven Design (`https://domainlanguage.com/ddd/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Código limpio, seguro y de alta calidad</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>💻 Este documento contiene los estándares de código. Acceso obligatorio para todos los desarrolladores.</i>
</div>