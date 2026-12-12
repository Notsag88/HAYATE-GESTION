# 02_Naming_and_ID_Conventions — Convenciones de Nombres e Identificadores HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** G_Gobierno_Documental  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Estándares Transversal — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Chief Architect, Tech Leads, desarrolladores y auditores de compliance  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Naming](#2-principios-de-naming)
- [3. Convenciones para Motores](#3-convenciones-para-motores)
- [4. Convenciones para Identificadores](#4-convenciones-para-identificadores)
- [5. Convenciones para Casos de Uso](#5-convenciones-para-casos-de-uso)
- [6. Convenciones para APIs](#6-convenciones-para-apis)
- [7. Convenciones para Eventos de Dominio](#7-convenciones-para-eventos-de-dominio)
- [8. Convenciones para Entidades del Modelo](#8-convenciones-para-entidades-del-modelo)
- [9. Convenciones para Archivos y Carpetas](#9-convenciones-para-archivos-y-carpetas)
- [10. Convenciones para Código](#10-convenciones-para-código)
- [11. Convenciones para Bases de Datos](#11-convenciones-para-bases-de-datos)
- [12. Convenciones para Mensajes de Error](#12-convenciones-para-mensajes-de-error)
- [13. Convenciones para Logs y Auditoría](#13-convenciones-para-logs-y-auditoría)
- [14. ADRs de Naming](#14-adrs-de-naming)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este documento establece las **convenciones de nombres e identificadores** para todo el ecosistema HAYATE. Es el estándar que garantiza **consistencia, claridad y trazabilidad** en los ~3.800 archivos distribuidos en 15 EPICs y 251 casos de uso, permitiendo que cualquier desarrollador pueda entender, navegar y contribuir al proyecto sin ambigüedades.

### 1.2. Alcance

Este estándar aplica a:

- ✅ **Nombres de motores** (UMA, VITA, RESCUE, etc.)
- ✅ **Identificadores únicos** (UUIDs, DIDs, microchips, UELN)
- ✅ **Casos de uso** (UC-XXX)
- ✅ **APIs** (endpoints, métodos HTTP, parámetros)
- ✅ **Eventos de dominio** (EquinoRegistrado, AdopcionCompletada)
- ✅ **Entidades del modelo** (Equino, HistoriaClinica, Rescate)
- ✅ **Archivos y carpetas** (estructura de repositorio)
- ✅ **Código** (variables, funciones, clases, tipos)
- ✅ **Bases de datos** (tablas, columnas, índices)
- ✅ **Mensajes de error** (códigos y descripciones)
- ✅ **Logs y auditoría** (formatos y niveles)

### 1.3. No Alcance

Este estándar **NO** cubre:

- ❌ Estándares de documentación (ver `01_Documentation_Standards.md`)
- ❌ Estándares de código (ver `Coding_Standards.md` en E_Calidad_Diseño)
- ❌ Estándares de APIs (ver `API_Design_Standards.md` en E_Calidad_Diseño)
- ❌ Estándares criptográficos (ver `09_Cryptographic_Standards.md`)

### 1.4. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Documentation_Standards.md` | **Complementario**: este define nombres; aquel define estructura |
| `03_Motor_Registry.md` | **Referenciado**: lista canónica de motores |
| `04_Master_UC_Registry.md` | **Referenciado**: lista canónica de UCs |
| `Coding_Standards.md` | **Subordinado**: este define nombres; aquel define estilo de código |
| `API_Design_Standards.md` | **Subordinado**: este define nombres de endpoints; aquel define diseño de APIs |

---

## 2. Principios de Naming

### 2.1. Los 10 Principios de Naming HAYATE

| # | Principio | Descripción | Ejemplo |
|---|-----------|-------------|---------|
| **N1** | **Clarity over Brevity** | Nombres claros y descriptivos, no abreviaciones crípticas | `equinoId` ✅ vs `eqId` ❌ |
| **N2** | **Consistency** | Mismo patrón en todo el proyecto | Todos los IDs terminan en `Id` |
| **N3** | **Domain-Driven** | Nombres del dominio, no técnicos | `HistoriaClinica` ✅ vs `MedicalRecord` ❌ |
| **N4** | **Single Language** | Español para dominio, inglés para código | `equino` (dominio) vs `horse` (código) |
| **N5** | **Predictable Patterns** | Patrones predecibles para tipos similares | Todos los eventos terminan en pasado |
| **N6** | **No Ambiguity** | Un nombre = un concepto | `fechaNacimiento` ≠ `fechaCreacion` |
| **N7** | **Searchable** | Nombres fáciles de buscar (grep-friendly) | `MICROCHIP_LENGTH` ✅ vs `ML` ❌ |
| **N8** | **Pronounceable** | Nombres que se pueden pronunciar | `equino` ✅ vs `eqn` ❌ |
| **N9** | **Meaningful Context** | El nombre indica el contexto | `veterinarioId` ✅ vs `actorId` ❌ |
| **N10** | **Immutable IDs** | IDs no cambian una vez asignados | UUID generado una vez |

### 2.2. Comparación: Naming Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Idioma** | Mezcla español/inglés | Español dominio, inglés código |
| **Abreviaciones** | Comunes (usr, prod, dev) | Prohibidas (usuario, producto, desarrollo) |
| **IDs** | Auto-incrementales | UUIDs v4 |
| **Eventos** | Sustantivos (UserCreate) | Verbos en pasado (UsuarioCreado) |
| **APIs** | Verbos en URLs (/createUser) | Sustantivos (/usuarios) |
| **Errores** | Códigos numéricos | Códigos semánticos (USER_NOT_FOUND) |
| **Logs** | Texto libre | Estructurado JSON |

---

## 3. Convenciones para Motores

### 3.1. Formato de Nombres de Motores

**Patrón:**

```
[MOTOR] ([Kanji]) — [Significado en español]
```

**Reglas:**

1. **MAYÚSCULAS** para el nombre del motor
2. **Kanji** entre paréntesis cuando aplica
3. **Significado** en español después del guión largo
4. **Sin espacios** en el nombre del motor

**Ejemplos correctos:**

```
UMA (馬) — Caballo
VITA (生命) — Vida
RESCUE — Rescate
KAIFUKU (回復) — Recuperación
SHŪTEN (終点) — Punto Final
MATCH — Matching
MEMORIA — Memoria
TENPO (店舗) — Establecimiento
HITO (人) — Persona
HOUSHI (法司) — Jurista
KIZUSHI (記録士) — Archivista
OMOTE (表) — Superficie
TSUNAGU (繋ぐ) — Conectar
KIDŌ (稼働) — Operación
KIZUNA (絆) — Vínculo
NOTIFY — Notificaciones
VAL — Vida Activa
```

**Ejemplos incorrectos:**

```
❌ Uma — Caballo (debe ser MAYÚSCULAS)
❌ UMA - Caballo (debe ser guión largo —)
❌ UMA (马) — Caballo (kanji incorrecto, debe ser 馬)
❌ UMA — Caballo (falta kanji cuando existe)
```

### 3.2. IDs de Motores

**Formato:**

```
[MOTOR]-[EPIC_NUMBER]
```

**Ejemplos:**

| Motor | ID | EPIC |
|-------|-----|------|
| UMA | `UMA-01` | EPIC 01 |
| VAL | `VAL-02` | EPIC 02 |
| RESCUE | `RES-03` | EPIC 03 |
| KAIFUKU | `KAI-04` | EPIC 04 |
| SHŪTEN | `SHU-05` | EPIC 05 |
| MATCH | `MAT-06` | EPIC 06 |
| VITA | `VIT-07` | EPIC 07 |
| MEMORIA | `MEM-08` | EPIC 08 |
| TENPO | `TEN-09` | EPIC 09 |
| HITO | `HIT-10` | EPIC 10 |
| HOUSHI | `HOU-11` | EPIC 11 |
| KIZUSHI | `KIZ-12` | EPIC 12 |
| OMOTE | `OMO-13` | EPIC 13 |
| TSUNAGU | `TSU-14` | EPIC 14 |
| KIDŌ | `KID-15` | EPIC 15 |
| KIZUNA | `KIZUNA-00` | Transversal |
| NOTIFY | `NOTIFY-00` | Transversal |

**Reglas:**

1. **3-4 letras** para el prefijo del motor
2. **2 dígitos** para el número de EPIC
3. **Guión** separando prefijo y número
4. **00** para motores transversales (sin EPIC específico)

### 3.3. Prefijos de Casos de Uso por Motor

| Motor | Prefijo UC | Ejemplo |
|-------|-----------|---------|
| UMA | `UMA-` | `UMA-01: Registrar equino identificado` |
| VAL | `VAL-` | `VAL-01: Registrar competencia` |
| RESCUE | `RES-` | `RES-01: Recibir reporte de hallazgo` |
| KAIFUKU | `KAI-` | `KAI-01: Ejecutar evaluación baseline` |
| SHŪTEN | `SHU-` | `SHU-01: Ejecutar evaluación geriátrica` |
| MATCH | `MAT-` | `MAT-01: Preparar equino para adopción` |
| VITA | `VIT-` | `VIT-01: Gestionar historia clínica` |
| MEMORIA | `MEM-` | `MEM-01: Registrar fallecimiento natural` |
| TENPO | `TEN-` | `TEN-01: Registrar santuario multi-sede` |
| HITO | `HIT-` | `HIT-01: Provisionar identidad SHUGO` |
| HOUSHI | `HOU-` | `HOU-01: Radicar denuncia formal` |
| KIZUSHI | `KIZ-` | `KIZ-01: Registrar evento con sellado` |
| OMOTE | `OMO-` | `OMO-01: Ejecutar Publication Firewall` |
| TSUNAGU | `TSU-` | `TSU-01: Integrar SENASA` |
| KIDŌ | `KID-` | `KID-01: Gestionar almacenamiento local` |
| KIZUNA | `KIZUNA-` | `KIZUNA-01: Crear relación ReBAC` |
| NOTIFY | `NOTIFY-` | `NOTIFY-01: Enviar notificación multi-canal` |

---

## 4. Convenciones para Identificadores

### 4.1. Tipos de Identificadores

| Tipo | Formato | Ejemplo | Uso | Longitud |
|------|---------|---------|-----|----------|
| **UUID v4** | `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx` | `550e8400-e29b-41d4-a716-446655440000` | IDs internos de entidades | 36 chars |
| **DID** | `did:method:identifier` | `did:hayate:550e8400-e29b-41d4-a716-446655440000` | Identidad descentralizada | Variable |
| **Microchip** | 15 dígitos numéricos | `012345678901234` | Identificación física de equinos | 15 chars |
| **UELN** | `[País][Raza][Número]` | `ARG00123456789` | Número de vida universal | 15 chars |
| **Código de Caso** | `[MOTOR]-[AÑO]-[NNNNN]` | `RES-2026-00142` | Casos de rescate, adopción, etc. | 14 chars |
| **Hash SHA-512** | 128 caracteres hexadecimales | `a1b2c3...` | Integridad de datos | 128 chars |
| **Firma PQC** | Base64 encoded | `ML-DSA_signature_base64...` | Firmas criptográficas | Variable |
| **ZKP Proof** | JSON serializado | `{"proof": "...", "public_inputs": {...}}` | Zero-Knowledge Proofs | Variable |

### 4.2. Reglas de Generación de IDs

**UUID v4:**

```typescript
// ✅ CORRECTO: UUID v4 para IDs internos
import { v4 as uuidv4 } from 'uuid';

const equinoId = uuidv4(); // '550e8400-e29b-41d4-a716-446655440000'
```

**DID:**

```typescript
// ✅ CORRECTO: DID para identidad descentralizada
const did = `did:hayate:${equinoId}`; // 'did:hayate:550e8400-...'
```

**Microchip:**

```typescript
// ✅ CORRECTO: Validación de microchip
const MICROCHIP_REGEX = /^[0-9]{15}$/;

function validateMicrochip(microchip: string): boolean {
  return MICROCHIP_REGEX.test(microchip);
}
```

**Código de Caso:**

```typescript
// ✅ CORRECTO: Generación de código de caso
function generateCaseCode(motor: string, year: number, sequence: number): string {
  return `${motor}-${year}-${sequence.toString().padStart(5, '0')}`;
}

const caseCode = generateCaseCode('RES', 2026, 142); // 'RES-2026-00142'
```

### 4.3. Naming de IDs en Código

**Reglas:**

1. **camelCase** para variables de ID en código
2. **Sufijo `Id`** para todos los identificadores
3. **Prefijo del contexto** cuando hay ambigüedad

**Ejemplos:**

```typescript
// ✅ CORRECTO
const equinoId = '550e8400-...';
const veterinarioId = 'user-123';
const tenantId = 'tenant-456';
const historiaClinicaId = 'hc-789';

// ❌ INCORRECTO
const equino_id = '550e8400-...'; // snake_case en TypeScript
const eqId = '550e8400-...'; // abreviación
const id = '550e8400-...'; // ambiguo
const identifier = '550e8400-...'; // demasiado genérico
```

### 4.4. Naming de IDs en Bases de Datos

**Reglas:**

1. **snake_case** para columnas en bases de datos
2. **Sufijo `_id`** para foreign keys
3. **Prefijo de tabla** cuando hay ambigüedad

**Ejemplos:**

```sql
-- ✅ CORRECTO
CREATE TABLE equinos (
    id UUID PRIMARY KEY,
    microchip VARCHAR(15) UNIQUE,
    nombre VARCHAR(100),
    veterinario_responsable_id UUID REFERENCES veterinarios(id),
    tenant_id UUID REFERENCES tenants(id)
);

-- ❌ INCORRECTO
CREATE TABLE equinos (
    equinoId UUID PRIMARY KEY, -- camelCase en SQL
    vetId UUID, -- abreviación
    id_tenant UUID -- prefijo inconsistente
);
```

---

## 5. Convenciones para Casos de Uso

### 5.1. Formato de IDs de UCs

**Patrón:**

```
[PREFIJO_MOTOR]-[NÚMERO]
```

**Reglas:**

1. **Prefijo del motor** (3-4 letras MAYÚSCULAS)
2. **Guión** separando prefijo y número
3. **Número de 2 dígitos** (01-99)
4. **Secuencial** dentro del motor

**Ejemplos:**

```
UMA-01: Registrar equino identificado
UMA-02: Registrar equino no identificado (NN)
UMA-03: Regularizar identidad provisional
...
UMA-20: Gestionar retención y anonimización

VIT-01: Gestionar historia clínica única longitudinal
VIT-02: Registrar anamnesis y examen físico estructurado
...
VIT-24: Gestionar evidencia clínica forense y peritajes
```

### 5.2. Naming de UCs en Documentos

**Formato:**

```
**[UC-ID]** [Nombre del UC en infinitivo]
```

**Ejemplos:**

```markdown
**UMA-01** Registrar equino identificado
**UMA-02** Registrar equino no identificado (NN)
**VIT-01** Gestionar historia clínica única longitudinal
**RES-01** Recibir reporte de hallazgo/SOS
```

**Reglas:**

1. **Negrita** para el ID del UC
2. **Infinitivo** para el nombre (Registrar, Gestionar, Ejecutar)
3. **Claridad** sobre qué hace el UC
4. **Sin abreviaciones** en el nombre

### 5.3. Referencias a UCs en Código

**Formato:**

```typescript
// Referencia a UC en comentarios de código
// UC: UMA-01 - Registrar equino identificado
async function registrarEquino(command: RegistrarEquinoCommand): Promise<Result<Equino, EquinoError>> {
  // Implementation
}
```

**Reglas:**

1. **Comentario** con ID y nombre del UC
2. **Función** que implementa el UC
3. **Trazabilidad** desde código a UC

---

## 6. Convenciones para APIs

### 6.1. Naming de Endpoints REST

**Patrón:**

```
/[versión]/[recurso]/[id]/[subrecurso]?[query_params]
```

**Reglas:**

1. **kebab-case** para URLs
2. **Sustantivos plurales** para recursos
3. **Versión** en el path (`/v1/`, `/v2/`)
4. **IDs** como path parameters
5. **Filtros** como query parameters

**Ejemplos:**

```
✅ CORRECTO:
GET    /v1/equinos
GET    /v1/equinos/{id}
POST   /v1/equinos
PUT    /v1/equinos/{id}
PATCH  /v1/equinos/{id}/estado-vital
DELETE /v1/equinos/{id}
GET    /v1/equinos/{id}/historia-clinica
POST   /v1/equinos/{id}/certificados

❌ INCORRECTO:
GET    /v1/getEquinos
POST   /v1/createEquino
GET    /v1/equinos/{id}/getHistoriaClinica
```

### 6.2. Naming de Operaciones en OpenAPI

**Formato:**

```typescript
operationId: [verbo][Recurso]
```

**Reglas:**

1. **camelCase** para operationId
2. **Verbo en infinitivo** (registrar, consultar, actualizar, eliminar)
3. **Recurso en singular** y PascalCase
4. **Claridad** sobre qué hace la operación

**Ejemplos:**

```yaml
paths:
  /v1/equinos:
    post:
      operationId: registrarEquino
    get:
      operationId: listarEquinos
  
  /v1/equinos/{id}:
    get:
      operationId: consultarEquino
    put:
      operationId: actualizarEquino
    delete:
      operationId: eliminarEquino
```

### 6.3. Naming de Parámetros

**Path Parameters:**

```typescript
// ✅ CORRECTO
/equinos/{equinoId}
/veterinarios/{veterinarioId}
/tenant/{tenantId}

// ❌ INCORRECTO
/equinos/{id} // ambiguo
/equinos/{equino_id} // snake_case en URL
```

**Query Parameters:**

```typescript
// ✅ CORRECTO
?estadoVital=Activo&fechaDesde=2026-01-01
?pageSize=20&cursor=abc123

// ❌ INCORRECTO
?estado_vital=Activo // snake_case
?size=20 // ambiguo
```

**Request/Response Bodies:**

```typescript
// ✅ CORRECTO: camelCase en JSON
interface RegistrarEquinoDTO {
  microchip: string;
  nombre: string;
  fechaNacimiento: string;
  tenantId: string;
}

// ❌ INCORRECTO: snake_case en JSON
interface RegistrarEquinoDTO {
  microchip: string;
  nombre: string;
  fecha_nacimiento: string; // snake_case
  tenant_id: string; // snake_case
}
```

---

## 7. Convenciones para Eventos de Dominio

### 7.1. Formato de Nombres de Eventos

**Patrón:**

```
[Entidad][AcciónEnPasado]
```

**Reglas:**

1. **PascalCase** para nombres de eventos
2. **Entidad en singular**
3. **Acción en pasado participio** (Registrado, Actualizado, Eliminado, Emitido)
4. **Claridad** sobre qué ocurrió

**Ejemplos:**

```typescript
// ✅ CORRECTO
class EquinoRegistrado { }
class HistoriaClinicaActualizada { }
class RescateIniciado { }
class AdopcionCompletada { }
class CertificadoEmitido { }
class FallecimientoRegistrado { }

// ❌ INCORRECTO
class equinoRegistrado { } // camelCase
class EquinoRegister { } // presente
class EquinoRegistration { } // sustantivo
class RegistroDeEquino { } // preposición
```

### 7.2. Naming de Campos en Eventos

**Formato:**

```typescript
interface EquinoRegistrado {
  equinoId: string;
  microchip: string;
  nombre: string;
  tenantId: string;
  actorId: string;
  timestamp: Date;
}
```

**Reglas:**

1. **camelCase** para campos
2. **Sufijo `Id`** para identificadores
3. **Timestamp** siempre incluido
4. **ActorId** para quién generó el evento

### 7.3. Topics de Eventos (Message Queue)

**Patrón:**

```
[dominio].[entidad].[acción]
```

**Ejemplos:**

```
com.hayate.uma.equino.registrado
com.hayate.vita.historia-clinica.actualizada
com.hayate.rescue.rescate.iniciado
com.hayate.match.adopcion.completada
```

**Reglas:**

1. **Dominio inverso** (com.hayate.[motor])
2. **kebab-case** para entidades compuestas
3. **minúsculas** para todo el topic
4. **Puntos** como separadores

---

## 8. Convenciones para Entidades del Modelo

### 8.1. Naming de Entidades

**Reglas:**

1. **PascalCase** para nombres de clases/entidades
2. **Sustantivos en singular**
3. **Nombres del dominio** en español
4. **Sin abreviaciones**

**Ejemplos:**

```typescript
// ✅ CORRECTO
class Equino { }
class HistoriaClinica { }
class Rescate { }
class Adopcion { }
class Veterinario { }
class Donante { }

// ❌ INCORRECTO
class equino { } // camelCase
class Equinos { } // plural
class Horse { } // inglés
class Eq { } // abreviación
```

### 8.2. Naming de Value Objects

**Reglas:**

1. **PascalCase** para nombres
2. **Sustantivos compuestos** cuando describe un concepto
3. **Inmutabilidad** implícita en el nombre

**Ejemplos:**

```typescript
// ✅ CORRECTO
class Microchip { }
class FechaNacimiento { }
class EstadoVital { }
class FirmaHibridaPQC { }
class GeoJSON { }

// ❌ INCORRECTO
class microchip { } // camelCase
class Chip { } // ambiguo
class DateOfBirth { } // inglés
```

### 8.3. Naming de Agregados

**Reglas:**

1. **PascalCase** para nombres
2. **Sustantivo principal** del aggregate
3. **Claridad** sobre qué controla el aggregate

**Ejemplos:**

```typescript
// ✅ CORRECTO
class EquinoAggregate { }
class HistoriaClinicaAggregate { }
class RescateAggregate { }

// ❌ INCORRECTO
class equinoAggregate { } // camelCase
class AggregateEquino { } // orden inverso
class EquinoAgg { } // abreviación
```

### 8.4. Naming de Campos en Entidades

**Reglas:**

1. **camelCase** para campos
2. **Sustantivos descriptivos**
3. **Sufijos tipo** cuando hay ambigüedad (`Id`, `Date`, `Count`)

**Ejemplos:**

```typescript
// ✅ CORRECTO
class Equino {
  id: string;
  microchip: string;
  nombre: string;
  fechaNacimiento: Date;
  estadoVital: EstadoVital;
  tenantId: string;
  createdAt: Date;
  updatedAt: Date;
}

// ❌ INCORRECTO
class Equino {
  ID: string; // MAYÚSCULAS
  micro_chip: string; // snake_case
  Nombre: string; // PascalCase
  fecha_nacimiento: Date; // snake_case
  estado: string; // ambiguo
}
```

---

## 9. Convenciones para Archivos y Carpetas

### 9.1. Estructura de Repositorio

```
hayate/
├── 00_Global/
│   ├── A_Fundacionales/
│   ├── B_Arquitectura/
│   ├── C_Seguridad_Datos/
│   ├── D_Operaciones/
│   ├── E_Calidad_Diseño/
│   ├── F_Negocio_Etica/
│   └── G_Gobierno_Documental/
├── 01_EPIC_Identidad_y_Ciclo_Vida_Equino/
├── 02_EPIC_Vida_Activa_y_Rendimiento/
├── 03_EPIC_Rescate_e_Ingreso_Emergencia/
├── ...
└── 15_EPIC_Movilidad_Offline_First_y_Resiliencia/
```

### 9.2. Naming de Archivos

**Reglas:**

1. **kebab-case** para nombres de archivos
2. **Descriptivo** y conciso
3. **Extensión** apropiada (.md, .ts, .py, .yaml)
4. **Sin espacios** ni caracteres especiales

**Ejemplos:**

```
✅ CORRECTO:
uma-engine-architecture.md
01-documentation-standards.md
security-threat-model.md
business-model-canvas.md

❌ INCORRECTO:
UmaEngineArchitecture.md // PascalCase
uma_engine_architecture.md // snake_case
uma engine architecture.md // espacios
UMA-Engine-Architecture.md // MAYÚSCULAS
```

### 9.3. Naming de Carpetas

**Reglas:**

1. **kebab-case** para nombres de carpetas
2. **Prefijo numérico** cuando hay orden específico
3. **Descriptivo** del contenido

**Ejemplos:**

```
✅ CORRECTO:
00_Global/
01_EPIC_Identidad_y_Ciclo_Vida_Equino/
A_Fundacionales/
B_Arquitectura/
C_Seguridad_Datos/

❌ INCORRECTO:
00_global/ // minúsculas
01_Epic_Identidad/ // PascalCase parcial
A-Fundacionales/ // guión en lugar de guión bajo
```

### 9.4. Naming de Archivos de Código

**TypeScript/JavaScript:**

```
✅ CORRECTO:
equino.service.ts
historia-clinica.repository.ts
rescate.aggregate.ts
adopcion.controller.ts

❌ INCORRECTO:
EquinoService.ts // PascalCase
equinoService.ts // camelCase
equino_service.ts // snake_case
```

**Python:**

```
✅ CORRECTO:
equino_service.py
historia_clinica_repository.py
rescate_aggregate.py

❌ INCORRECTO:
equinoService.py // camelCase
EquinoService.py // PascalCase
```

**Go:**

```
✅ CORRECTO:
equino_service.go
historia_clinica_repository.go
rescate_aggregate.go

❌ INCORRECTO:
equinoService.go // camelCase
EquinoService.go // PascalCase
```

---

## 10. Convenciones para Código

### 10.1. Naming de Variables

**Reglas:**

1. **camelCase** para variables
2. **Sustantivos descriptivos**
3. **Sin abreviaciones** (excepto las estándar: `id`, `db`, `api`)

**Ejemplos:**

```typescript
// ✅ CORRECTO
const equinoId = '550e8400-...';
const fechaNacimiento = new Date('2020-05-15');
const historiaClinica = await getHistoriaClinica(equinoId);
const totalAdopciones = 150;

// ❌ INCORRECTO
const eqId = '550e8400-...'; // abreviación
const fecha_nacimiento = new Date('2020-05-15'); // snake_case
const hc = await getHC(id); // abreviaciones
const total = 150; // ambiguo
```

### 10.2. Naming de Funciones

**Reglas:**

1. **camelCase** para funciones
2. **Verbo + sustantivo** describe la acción
3. **Claridad** sobre qué hace la función

**Ejemplos:**

```typescript
// ✅ CORRECTO
async function registrarEquino(command: RegistrarEquinoCommand): Promise<Result<Equino, EquinoError>> { }
async function consultarHistoriaClinica(equinoId: string): Promise<Result<HistoriaClinica, HistoriaClinicaError>> { }
async function ejecutarRescate(command: EjecutarRescateCommand): Promise<Result<Rescate, RescateError>> { }

// ❌ INCORRECTO
async function equino(command) { } // sin verbo
async function getHC(id) { } // abreviaciones
async function process(data) { } // ambiguo
```

### 10.3. Naming de Clases

**Reglas:**

1. **PascalCase** para clases
2. **Sustantivos** describen la entidad
3. **Sin sufijos** innecesarios (Manager, Helper, Utils)

**Ejemplos:**

```typescript
// ✅ CORRECTO
class Equino { }
class HistoriaClinica { }
class Rescate { }
class Adopcion { }

// ❌ INCORRECTO
class equino { } // camelCase
class EquinoManager { } // sufijo innecesario
class EquinoHelper { } // sufijo innecesario
class EquinoUtils { } // sufijo innecesario
```

### 10.4. Naming de Constantes

**Reglas:**

1. **UPPER_SNAKE_CASE** para constantes
2. **Descriptivo** del valor
3. **Agrupadas** por contexto

**Ejemplos:**

```typescript
// ✅ CORRECTO
const MICROCHIP_LENGTH = 15;
const MAX_RETRY_ATTEMPTS = 3;
const DEFAULT_PAGE_SIZE = 20;
const API_VERSION = 'v1';

// ❌ INCORRECTO
const microchipLength = 15; // camelCase
const MAX_RETRY = 3; // ambiguo
const pageSize = 20; // no es constante real
```

### 10.5. Naming de Tipos e Interfaces

**Reglas:**

1. **PascalCase** para tipos e interfaces
2. **Sustantivos** describen la estructura
3. **Sufijo** según tipo (`DTO`, `Command`, `Event`, `Error`)

**Ejemplos:**

```typescript
// ✅ CORRECTO
interface EquinoDTO { }
interface RegistrarEquinoCommand { }
class EquinoRegistrado { }
class EquinoNotFoundError extends AppError { }
type EstadoVital = 'Activo' | 'En_Rescate' | 'Fallecido';

// ❌ INCORRECTO
interface equinoDTO { } // camelCase
interface RegisterEquino { } // inglés
class equinoRegistrado { } // camelCase
type estadoVital = 'Activo'; // camelCase
```

---

## 11. Convenciones para Bases de Datos

### 11.1. Naming de Tablas

**Reglas:**

1. **snake_case** para nombres de tablas
2. **Sustantivos plurales**
3. **Prefijo de motor** cuando hay ambigüedad

**Ejemplos:**

```sql
-- ✅ CORRECTO
CREATE TABLE equinos ( ... );
CREATE TABLE historias_clinicas ( ... );
CREATE TABLE rescates ( ... );
CREATE TABLE uma_equinos ( ... ); -- con prefijo si hay ambigüedad

-- ❌ INCORRECTO
CREATE TABLE Equinos ( ... ); -- PascalCase
CREATE TABLE equino ( ... ); -- singular
CREATE TABLE tblEquinos ( ... ); -- prefijo hungarian
```

### 11.2. Naming de Columnas

**Reglas:**

1. **snake_case** para nombres de columnas
2. **Sustantivos descriptivos**
3. **Sufijo `_id`** para foreign keys
4. **Sufijo `_at`** para timestamps

**Ejemplos:**

```sql
-- ✅ CORRECTO
CREATE TABLE equinos (
    id UUID PRIMARY KEY,
    microchip VARCHAR(15) UNIQUE,
    nombre VARCHAR(100),
    fecha_nacimiento DATE,
    estado_vital VARCHAR(20),
    veterinario_responsable_id UUID REFERENCES veterinarios(id),
    tenant_id UUID REFERENCES tenants(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- ❌ INCORRECTO
CREATE TABLE equinos (
    ID UUID PRIMARY KEY, -- MAYÚSCULAS
    microChip VARCHAR(15), -- camelCase
    Nombre VARCHAR(100), -- PascalCase
    fechaNacimiento DATE, -- camelCase
    vetId UUID, -- abreviación
    createdAt TIMESTAMP -- camelCase
);
```

### 11.3. Naming de Índices

**Patrón:**

```
idx_[tabla]_[columna1]_[columna2]
```

**Ejemplos:**

```sql
-- ✅ CORRECTO
CREATE INDEX idx_equinos_microchip ON equinos(microchip);
CREATE INDEX idx_equinos_tenant_id_estado ON equinos(tenant_id, estado_vital);
CREATE UNIQUE INDEX idx_equinos_did ON equinos(did);

-- ❌ INCORRECTO
CREATE INDEX microchip_index ON equinos(microchip); -- orden inverso
CREATE INDEX idx1 ON equinos(microchip); -- nombre no descriptivo
```

### 11.4. Naming de Constraints

**Patrón:**

```
[tipo]_[tabla]_[columna]
```

**Ejemplos:**

```sql
-- ✅ CORRECTO
ALTER TABLE equinos ADD CONSTRAINT pk_equinos PRIMARY KEY (id);
ALTER TABLE equinos ADD CONSTRAINT fk_equinos_tenant FOREIGN KEY (tenant_id) REFERENCES tenants(id);
ALTER TABLE equinos ADD CONSTRAINT uq_equinos_microchip UNIQUE (microchip);
ALTER TABLE equinos ADD CONSTRAINT chk_equinos_estado CHECK (estado_vital IN ('Activo', 'En_Rescate', 'Fallecido'));

-- ❌ INCORRECTO
ALTER TABLE equinos ADD CONSTRAINT primary_key PRIMARY KEY (id); -- genérico
ALTER TABLE equinos ADD CONSTRAINT fk1 FOREIGN KEY (tenant_id); -- no descriptivo
```

---

## 12. Convenciones para Mensajes de Error

### 12.1. Formato de Códigos de Error

**Patrón:**

```
[MOTOR]_[ENTIDAD]_[ERROR]
```

**Ejemplos:**

```typescript
// ✅ CORRECTO
const errors = {
  UMA_EQUINO_NOT_FOUND: 'Equino no encontrado',
  UMA_MICROCHIP_DUPLICADO: 'Ya existe un equino con este microchip',
  VIT_HISTORIA_CLINICA_NO_ENCONTRADA: 'Historia clínica no encontrada',
  RES_RESCATE_YA_INICIADO: 'Ya existe un rescate activo para este equino',
  MAT_ADOPCION_NO_PERMITIDA: 'El equino no está apto para adopción'
};

// ❌ INCORRECTO
const errors = {
  404: 'Not found', // código HTTP genérico
  ERR001: 'Equino no encontrado', // código críptico
  error: 'Equino no encontrado', // sin contexto
  'equino-not-found': 'Equino no encontrado' // kebab-case
};
```

### 12.2. Naming de Clases de Error

**Reglas:**

1. **PascalCase** para nombres de clases
2. **Sufijo `Error`** para todas las clases de error
3. **Específico** del dominio

**Ejemplos:**

```typescript
// ✅ CORRECTO
class EquinoNotFoundError extends AppError { }
class MicrochipDuplicadoError extends AppError { }
class HistoriaClinicaNoEncontradaError extends AppError { }
class RescateYaIniciadoError extends AppError { }

// ❌ INCORRECTO
class equinoNotFoundError { } // camelCase
class NotFoundError { } // genérico
class EquinoError { } // sin especificidad
class EquinoNotFound { } // sin sufijo Error
```

### 12.3. Mensajes de Error para Usuarios

**Reglas:**

1. **Claro y accionable**
2. **En español** para usuarios finales
3. **Sin detalles técnicos** sensibles
4. **Sugerencia** de solución cuando sea posible

**Ejemplos:**

```typescript
// ✅ CORRECTO (para usuarios)
const userMessages = {
  EQUINO_NOT_FOUND: 'No encontramos el equino que buscás. Verificá el ID o contactá a soporte.',
  MICROCHIP_DUPLICADO: 'Ya existe un equino registrado con este microchip. Si creés que es un error, contactá a soporte.',
  ADOPCION_NO_PERMITIDA: 'Este equino no está disponible para adopción en este momento.'
};

// ✅ CORRECTO (para desarrolladores)
const devMessages = {
  EQUINO_NOT_FOUND: `Equino con ID ${equinoId} no encontrado en tenant ${tenantId}`,
  MICROCHIP_DUPLICADO: `Microchip ${microchip} ya registrado en equino ${existingEquinoId}`
};

// ❌ INCORRECTO
const messages = {
  ERROR_404: 'Not found', // inglés, genérico
  ERR: 'Error', // demasiado vago
  'No se pudo completar la operación': 'Sin contexto ni acción'
};
```

---

## 13. Convenciones para Logs y Auditoría

### 13.1. Niveles de Log

| Nivel | Uso | Ejemplo |
|-------|-----|---------|
| **TRACE** | Debug detallado | "SQL query executed in 5ms" |
| **DEBUG** | Información de desarrollo | "Cache miss for key X" |
| **INFO** | Operaciones normales | "Equino registrado exitosamente" |
| **WARN** | Anomalías no críticas | "Rate limit approaching" |
| **ERROR** | Errores recuperables | "Database connection timeout" |
| **FATAL** | Errores no recuperables | "Out of memory" |
| **AUDIT** | Acciones de auditoría | "User X accessed record Y" |

### 13.2. Formato de Logs

**Estructura JSON:**

```json
{
  "timestamp": "2026-12-10T14:30:00.123Z",
  "level": "INFO",
  "service": "hayate-uma",
  "version": "2.1.0",
  "environment": "production",
  "region": "us-east-1",
  "tenant_id": "tenant-123",
  "trace_id": "abc123def456",
  "span_id": "span789",
  "actor_id": "user-456",
  "equino_id": "550e8400-e29b-41d4-a716-446655440000",
  "epic": "UMA",
  "message": "Equino registrado exitosamente",
  "operation": "POST /v1/equinos",
  "duration_ms": 145,
  "http.status_code": 201
}
```

**Reglas:**

1. **snake_case** para claves de log
2. **Timestamp ISO 8601** con timezone
3. **Contexto completo** (tenant, actor, trace)
4. **Structured logging** (JSON, no texto plano)
5. **No PII** sin masking

### 13.3. Naming de Campos de Auditoría

**Reglas:**

1. **snake_case** para campos de auditoría
2. **Sufijo `_id`** para identificadores
3. **Timestamps** con sufijo `_at`
4. **Actor** siempre registrado

**Ejemplos:**

```typescript
interface AuditRecord {
  record_id: string;
  actor_id: string;
  actor_type: string;
  action: string;
  resource_type: string;
  resource_id: string;
  tenant_id: string;
  timestamp: Date;
  ip_address: string;
  user_agent: string;
  changes: Record<string, any>;
  justification: string;
  pqc_signature: string;
  hash_sha512: string;
}
```

---

## 14. ADRs de Naming

### 14.1. ADR-NAME-001: Español para Dominio, Inglés para Código

- **Estado**: Aceptado
- **Contexto**: Equipo multilingüe (LATAM, España, otros); necesidad de consistencia.
- **Decisión**: Español rioplatense para nombres de dominio (entidades, casos de uso), inglés para código (variables, funciones, APIs).
- **Consecuencias**:
  - ✅ Accesible para equipo LATAM
  - ✅ Consistencia con estándares de la industria
  - ✅ Facilita contratación global
  - ⚠️ Requiere glossary para términos ambiguos
  - ⚠️ Posible confusión en traducciones
  - ⚠️ Necesita revisión de lenguaje inclusivo

### 14.2. ADR-NAME-002: UUIDs v4 para IDs Internos

- **Estado**: Aceptado
- **Contexto**: IDs auto-incrementales son predecibles y no escalan en sistemas distribuidos.
- **Decisión**: Usar UUIDs v4 para todos los IDs internos de entidades.
- **Consecuencias**:
  - ✅ No predecibles (seguridad)
  - ✅ Escalables en sistemas distribuidos
  - ✅ Sin coordinación central
  - ⚠️ Más grandes que integers (16 bytes vs 4 bytes)
  - ⚠️ No ordenables por tiempo de creación
  - ⚠️ Requiere índice adecuado en DB

### 14.3. ADR-NAME-003: DIDs para Identidad Descentralizada

- **Estado**: Aceptado
- **Contexto**: Equinos y actores necesitan identidad verificable sin depender de HAYATE.
- **Decisión**: Usar W3C DIDs con método `did:hayate:` para identidad descentralizada.
- **Consecuencias**:
  - ✅ Soberanía de identidad
  - ✅ Verificación criptográfica por terceros
  - ✅ Interoperabilidad global (estándar W3C)
  - ⚠️ Complejidad de gestión de DIDs
  - ⚠️ Requiere resolución de DIDs
  - ⚠️ Overhead de verificación criptográfica

### 14.4. ADR-NAME-004: Eventos en Pasado Participio

- **Estado**: Aceptado
- **Contexto**: Los eventos representan algo que ya ocurrió; el nombre debe reflejarlo.
- **Decisión**: Todos los eventos de dominio en PascalCase con verbo en pasado participio.
- **Consecuencias**:
  - ✅ Claridad temporal (ya ocurrió)
  - ✅ Consistencia en naming
  - ✅ Fácil de buscar y filtrar
  - ⚠️ Requiere traducción correcta al español
  - ⚠️ Posible confusión con commands (futuro)
  - ⚠️ Necesita convención clara de verbos

### 14.5. ADR-NAME-005: kebab-case para URLs y Archivos

- **Estado**: Aceptado
- **Contexto**: URLs y archivos deben ser legibles, searchables y consistentes.
- **Decisión**: kebab-case para URLs de APIs y nombres de archivos.
- **Consecuencias**:
  - ✅ Legible en URLs (`/historia-clinica` vs `/historiaClinica`)
  - ✅ Searchable con grep
  - ✅ Consistencia con estándares web
  - ⚠️ Requiere normalización de acentos
  - ⚠️ Posible confusión con snake_case
  - ⚠️ Necesita linting automático

### 14.6. ADR-NAME-006: snake_case para Bases de Datos

- **Estado**: Aceptado
- **Contexto**: SQL es case-insensitive en muchos motores; snake_case es el estándar de la industria.
- **Decisión**: snake_case para tablas, columnas, índices y constraints en bases de datos.
- **Consecuencias**:
  - ✅ Estándar de la industria
  - ✅ Case-insensitive friendly
  - ✅ Legible en queries SQL
  - ⚠️ Requiere mapeo ORM (camelCase ↔ snake_case)
  - ⚠️ Posible confusión con camelCase en código
  - ⚠️ Necesita migraciones cuidadosas

### 14.7. ADR-NAME-007: Códigos de Error Semánticos

- **Estado**: Aceptado
- **Contexto**: Códigos numéricos (404, 500) no dan contexto del dominio; se necesitan códigos semánticos.
- **Decisión**: Códigos de error en formato `[MOTOR]_[ENTIDAD]_[ERROR]` con mensajes claros.
- **Consecuencias**:
  - ✅ Contexto del dominio en el error
  - ✅ Fácil de buscar y documentar
  - ✅ Internacionalizable (código constante, mensaje variable)
  - ⚠️ Requiere registro central de errores
  - ⚠️ Posible proliferación de códigos
  - ⚠️ Necesita versionado de errores

---

## 15. Referencias Cruzadas

### 15.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **01_Documentation_Standards** | `00_Global/G_Gobierno_Documental/01_Documentation_Standards.md` | Estándares de documentación |
| **03_Motor_Registry** | `00_Global/G_Gobierno_Documental/03_Motor_Registry.md` | Registro de motores |
| **04_Master_UC_Registry** | `00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md` | Registro de UCs |
| **Coding_Standards** | `00_Global/E_Calidad_Diseño/Coding_Standards.md` | Estándares de código |
| **API_Design_Standards** | `00_Global/E_Calidad_Diseño/API_Design_Standards.md` | Estándares de APIs |

### 15.2. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **W3C DID Core** | W3C | https://www.w3.org/TR/did-core/ | Identidad descentralizada |
| **UUID RFC 4122** | IETF | https://tools.ietf.org/html/rfc4122 | UUIDs |
| **ISO 11784/11785** | ISO | https://www.iso.org/ | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Semantic Versioning** | SemVer | https://semver.org/ | Versionado |
| **Conventional Commits** | Conventional Commits | https://www.conventionalcommits.org/ | Mensajes de commit |
| **REST API Naming** | Microsoft | https://docs.microsoft.com/ | APIs REST |
| **SQL Naming Conventions** | Various | https://www.sqlstyle.guide/ | Bases de datos |

### 15.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **UUID Generation** | uuid (npm), uuid (Python) | Generación de UUIDs |
| **DID Resolution** | did-resolver (npm) | Resolución de DIDs |
| **Linting** | ESLint, Prettier | Validación de naming en código |
| **SQL Linting** | sqlfluff | Validación de naming en SQL |
| **Markdown Linting** | markdownlint | Validación de naming en docs |
| **Git Hooks** | Husky, pre-commit | Validación de naming en commits |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Naming and ID Conventions con 10 principios, convenciones para motores, IDs, UCs, APIs, eventos, entidades, archivos, código, bases de datos, errores, logs y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Glossary of Technical Terms (`00_Global/A_Fundacionales/Glossary.md`)
- **Anexo B:** Motor Registry (`00_Global/G_Gobierno_Documental/03_Motor_Registry.md`)
- **Anexo C:** Master UC Registry (`00_Global/G_Gobierno_Documental/04_Master_UC_Registry.md`)
- **Anexo D:** W3C DID Core Specification (`https://www.w3.org/TR/did-core/`)
- **Anexo E:** UUID RFC 4122 (`https://tools.ietf.org/html/rfc4122`)
- **Anexo F:** ISO 11784/11785 Animal Identification (`https://www.iso.org/`)
- **Anexo G:** UELN Universal Equine Life Number (`https://www.waho.org/`)
- **Anexo H:** SQL Style Guide (`https://www.sqlstyle.guide/`)
- **Anexo I:** REST API Naming Best Practices (`https://docs.microsoft.com/`)
- **Anexo J:** Conventional Commits Specification (`https://www.conventionalcommits.org/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Naming consistente como pilar de claridad en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📝 Este documento contiene las convenciones de nombres e IDs. Acceso obligatorio para todos los desarrolladores.</i>
</div>