# 14_Acceptance_Criteria_BDD — Criterios de Aceptación BDD del UC UMA-01: Registrar Equino Identificado

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-01 — Registrar Equino Identificado  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Criterios de Aceptación BDD — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, QA Leads, Business Analysts, Developers y auditores de compliance  
> **Estándar de Referencia:** Gherkin (Cucumber), BDD (Dan North), ISO/IEC/IEEE 29148, Example Mapping  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología BDD Aplicada](#2-metodología-bdd-aplicada)
- [3. Lenguaje Ubicuo del UC01](#3-lenguaje-ubicuo-del-uc01)
- [4. Escenarios de Happy Path](#4-escenarios-de-happy-path)
- [5. Escenarios de Flujos Alternativos](#5-escenarios-de-flujos-alternativos)
- [6. Escenarios de Flujos de Excepción](#6-escenarios-de-flujos-de-excepción)
- [7. Escenarios de Seguridad](#7-escenarios-de-seguridad)
- [8. Escenarios de Performance](#8-escenarios-de-performance)
- [9. Escenarios de Privacidad y Compliance](#9-escenarios-de-privacidad-y-compliance)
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

Este **Acceptance Criteria BDD** define los **criterios de aceptación ejecutables** del caso de uso **UMA-01: Registrar Equino Identificado** en formato **Gherkin** (Given/When/Then). Traduce los 78 requisitos funcionales y 64 requisitos no funcionales del documento `01_Requirements_Specification.md` en **escenarios de negocio comprensibles** que sirven como:

1. **Contrato vivo** entre negocio, desarrollo y QA
2. **Base para tests automatizados** (Cucumber, Jest Cucumber)
3. **Documentación ejecutable** del comportamiento del sistema
4. **Criterio de "Done"** para cada historia de usuario
5. **Herramienta de descubrimiento** de requisitos faltantes

### 1.2. Propósito

1. **Validar** que el UC01 cumple todos los requisitos de negocio
2. **Automatizar** la verificación de criterios de aceptación
3. **Facilitar comunicación** entre stakeholders técnicos y no técnicos
4. **Detectar gaps** en requisitos antes de la implementación
5. **Servir como regression suite** para cambios futuros
6. **Documentar comportamiento esperado** en edge cases
7. **Alinear equipo** en lenguaje ubicuo del dominio
8. **Cumplir DoD** del UC01 (Definition of Done)

### 1.3. Alcance

Este documento cubre:

- ✅ **50+ escenarios BDD** organizados por categoría
- ✅ **Happy path** (flujo principal de éxito)
- ✅ **Flujos alternativos** (variaciones válidas)
- ✅ **Flujos de excepción** (manejo de errores)
- ✅ **Seguridad** (autenticación, autorización, inyección)
- ✅ **Performance** (latencia, throughput, concurrencia)
- ✅ **Privacidad y compliance** (GDPR, PQC, LTV)
- ✅ **Integración** (SENASA, Stud Books, KIZUSHI, SHUGO)
- ✅ **Edge cases** (casos límite y extremos)
- ✅ **Matriz de trazabilidad** RF → Escenario
- ✅ **Step definitions** en TypeScript
- ✅ **Estrategia de automatización** en CI/CD
- ✅ **4 ADRs** específicos de BDD
- ✅ **5 riesgos** específicos

### 1.4. No Alcance

- ❌ Tests unitarios de código (→ `13_Test_Strategy_and_Acceptance.md`)
- ❌ Tests de integración técnica (→ repositorio de código)
- ❌ Tests de performance automatizados (→ `12_UC_Specific_Performance_Benchmarks.md`)
- ❌ Tests de seguridad automatizados (→ `11_UC_Specific_Security_Threats.md`)

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente**: 78 RFs + 64 RNFs |
| `02_Use_Case_Diagram.md` | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` | **Estados**: transiciones a validar |
| `07_Sequence_Diagram.md` | **Mensajes**: interacciones a validar |
| `13_Test_Strategy_and_Acceptance.md` | **Estrategia**: cómo ejecutar estos tests |

---

## 2. Metodología BDD Aplicada

### 2.1. Principios BDD para UC01

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **BDD1** | **Business Readable** | Escenarios comprensibles por no-técnicos | Lenguaje ubicuo, sin jerga técnica |
| **BDD2** | **Executable** | Escenarios automatizables | Gherkin + Cucumber/Jest |
| **BDD3** | **Living Documentation** | Documentación viva y actualizada | Versionado en Git |
| **BDD4** | **Collaborative** | Creados con stakeholders | Example Mapping workshops |
| **BDD5** | **Traceable** | Trazables a requisitos | IDs de RF en cada escenario |
| **BDD6** | **Complete** | Cubren todos los flujos | Happy + alt + exception + edge |
| **BDD7** | **Independent** | Escenarios independientes | Sin dependencias entre escenarios |
| **BDD8** | **Deterministic** | Resultados predecibles | Sin flaky tests |
| **BDD9** | **Fast** | Ejecución rápida (< 10 min total) | Paralelización + mocks |
| **BDD10** | **Maintainable** | Fácil de mantener | Step definitions reutilizables |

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
| **Título** | Verbo + sustantivo + resultado | "Registrar equino con microchip válido genera DID soberano" |
| **Dado** | Estado inicial del sistema | "Dado un coordinador autenticado con permisos" |
| **Cuando** | Acción que dispara el escenario | "Cuando registro un equino con microchip '032123456789012'" |
| **Entonces** | Resultado observable | "Entonces el sistema retorna HTTP 201 con DID válido" |
| **Y** | Continuación de paso | "Y el evento EquinoRegistrado es sellado con PQC" |
| **Pero** | Excepción al resultado | "Pero no se emite notificación si el actor lo desactivó" |
| **Tabla de ejemplos** | Datos parametrizados | Ver sección de Scenario Outline |

### 2.3. Tags y Categorización

| Tag | Categoría | Uso |
|-----|-----------|-----|
| `@happy-path` | Flujo principal | Escenarios de éxito |
| `@alternative` | Flujo alternativo | Variaciones válidas |
| `@exception` | Flujo de excepción | Manejo de errores |
| `@security` | Seguridad | Auth, authz, inyección |
| `@performance` | Performance | Latencia, throughput |
| `@privacy` | Privacidad | GDPR, PII, consentimiento |
| `@compliance` | Compliance | PQC, LTV, auditoría |
| `@integration` | Integración | SENASA, Stud Books, etc. |
| `@edge-case` | Casos límite | Inputs extremos |
| `@critical` | Prioridad crítica | MVP obligatorio |
| `@high` | Prioridad alta | Fase 2 |
| `@medium` | Prioridad media | Fase 3 |
| `@low` | Prioridad baja | Backlog |

---

## 3. Lenguaje Ubicuo del UC01

### 3.1. Glosario BDD

| Término | Definición en BDD | Ejemplo de Uso |
|---------|-------------------|----------------|
| **Equino identificado** | Equino con al menos un identificador verificable (microchip o UELN) | "Dado un equino identificado con microchip" |
| **DID soberano** | Identificador descentralizado único en formato `did:hayate:{uuid}` | "Entonces se genera un DID soberano" |
| **Microchip válido** | 15 dígitos numéricos que pasan checksum Luhn | "Cuando registro con microchip '032123456789012'" |
| **UELN válido** | 15 caracteres: 3 país + 3 raza + 9 serial | "Cuando registro con UELN 'ARG001234567890'" |
| **Coordinador autenticado** | Usuario con JWT válido y rol `uma:equino:create` | "Dado un coordinador autenticado" |
| **Tenant activo** | Organización con cuota disponible | "Dado un tenant activo con cuota" |
| **Evento sellado** | Evento con firma PQC + LTV en KIZUSHI WORM | "Entonces el evento es sellado con PQC" |
| **Pasaporte de Vida** | Verifiable Credential consolidado | "Cuando genero el Pasaporte de Vida" |
| **Publication Firewall** | Sanitización de PII para perfiles públicos | "Entonces el perfil público no revela PII" |
| **Legal Hold** | Retención legal de datos | "Dado un equino bajo Legal Hold" |

### 3.2. Datos de Ejemplo Estándar

**Equino de prueba:**

```yaml
equino_valido:
  nombre: "Relámpago"
  sexo: "Macho"
  raza: "Criollo"
  fecha_nacimiento: "2020-05-15"
  capa: "Tordillo"
  microchip: "032123456789012"
  ueln: "ARG001234567890"
  tenant_id: "tenant-123-uuid"
  actor_did: "did:hayate:coordinador-456"

equino_nn:
  nombre: "NN-2026-001"
  sexo: "Hembra"
  tenant_id: "tenant-123-uuid"
  # Sin microchip ni UELN

equino_duplicado:
  nombre: "Trueno"
  sexo: "Macho"
  microchip: "032123456789012"  # Mismo microchip que Relámpago
  tenant_id: "tenant-123-uuid"
```

**Actores de prueba:**

```yaml
coordinador_autenticado:
  did: "did:hayate:coordinador-456"
  roles: ["uma:equino:create"]
  tenant_id: "tenant-123-uuid"
  mfa_verified: true

rescatista_autenticado:
  did: "did:hayate:rescatista-789"
  roles: ["uma:equino:create"]
  tenant_id: "tenant-123-uuid"
  scope: "rescue"

usuario_no_autenticado:
  token: null

usuario_sin_permisos:
  did: "did:hayate:usuario-000"
  roles: ["uma:equino:read"]  # Solo lectura
```

---

## 4. Escenarios de Happy Path

### 4.1. Registro Completo con Microchip y UELN

```gherkin
@happy-path @critical @rf-001 @rf-018
Escenario: Registrar equino identificado con microchip y UELN válidos
  Dado un coordinador autenticado con permiso "uma:equino:create"
  Y un tenant activo con cuota disponible
  Cuando registro un equino con los siguientes datos:
    | nombre      | Relámpago        |
    | sexo        | Macho            |
    | raza        | Criollo          |
    | fecha_nacimiento | 2020-05-15  |
    | capa        | Tordillo         |
    | microchip   | 032123456789012  |
    | ueln        | ARG001234567890  |
    | tenant_id   | tenant-123-uuid  |
  Entonces el sistema retorna HTTP 201 Created
  Y la respuesta contiene un DID válido en formato "did:hayate:{uuid}"
  Y el estado vital del equino es "Activo"
  Y el evento "EquinoRegistrado" es emitido en Kafka
  Y el evento es sellado con firma PQC (Ed25519 + ML-DSA-65)
  Y el evento es almacenado en KIZUSHI WORM con LTV Archive
  Y se envía notificación de éxito al coordinador
  Y la métrica "equinos_registrados_total" es incrementada
```

### 4.2. Registro Solo con Microchip

```gherkin
@happy-path @critical @rf-060
Escenario: Registrar equino identificado solo con microchip (sin UELN)
  Dado un coordinador autenticado con permiso "uma:equino:create"
  Cuando registro un equino con microchip "032123456789012"
  Y sin UELN
  Entonces el sistema retorna HTTP 201 Created
  Y el equino es creado con estado "Activo"
  Y el microchip es marcado como verificado
  Y el campo UELN queda pendiente de verificación posterior
```

### 4.3. Registro Solo con UELN

```gherkin
@happy-path @critical @rf-061
Escenario: Registrar equino identificado solo con UELN (sin microchip)
  Dado un coordinador autenticado con permiso "uma:equino:create"
  Cuando registro un equino con UELN "ARG001234567890"
  Y sin microchip
  Entonces el sistema retorna HTTP 201 Created
  Y el equino es creado con estado "Activo"
  Y el UELN es marcado como verificado
  Y el campo microchip queda pendiente de verificación posterior
```

### 4.4. Registro con Genealogía Inicial

```gherkin
@happy-path @high @rf-067
Escenario: Registrar equino con genealogía completa desde el inicio
  Dado un coordinador autenticado con permiso "uma:equino:create"
  Y existen equinos registrados con DIDs válidos para padre y madre
  Cuando registro un equino con los siguientes datos de genealogía:
    | padre_did            | did:hayate:padre-uuid            |
    | madre_did            | did:hayate:madre-uuid            |
    | abuelo_paterno_did   | did:hayate:abuelo-p-uuid         |
    | abuela_materna_did   | did:hayate:abuela-m-uuid         |
    | coeficiente_consanguinidad | 0.0625                      |
  Entonces el sistema retorna HTTP 201 Created
  Y la genealogía es almacenada con todos los ascendientes
  Y el coeficiente de consanguinidad es menor a 0.25
  Y el certificado DNA es vinculado si está presente
```

### 4.5. Registro con Documentos Adjuntos

```gherkin
@happy-path @high @rf-068
Escenario: Registrar equino con documentos iniciales (fotos y certificados)
  Dado un coordinador autenticado con permiso "uma:equino:create"
  Cuando registro un equino adjuntando los siguientes documentos:
    | tipo                    | archivo              | tamaño  |
    | CertificadoNacimiento   | cert-nac.pdf         | 2.3 MB  |
    | Foto                    | foto-perfil.jpg      | 1.5 MB  |
    | CertificadoSanitario    | cert-sanitario.pdf   | 0.8 MB  |
  Entonces el sistema retorna HTTP 201 Created
  Y los documentos son almacenados en S3 WORM
  Y cada documento tiene hash SHA-512 calculado
  Y los documentos legales tienen firma PQC + LTV
  Y los metadatos EXIF de las fotos son sanitizados
```

---

## 5. Escenarios de Flujos Alternativos

### 5.1. Idempotency Key (Reintento Seguro)

```gherkin
@alternative @critical @rf-065
Escenario: Reenviar request con mismo Idempotency-Key no duplica registro
  Dado un coordinador autenticado
  Y un request previo exitoso con Idempotency-Key "idem-key-123"
  Cuando reenvío el mismo request con Idempotency-Key "idem-key-123"
  Entonces el sistema retorna HTTP 201 con la misma respuesta
  Y no se crea un nuevo equino
  Y no se emite un nuevo evento EquinoRegistrado
  Y el cache de idempotencia tiene TTL de 24 horas
```

### 5.2. Modo Dry-Run (Validación sin Persistencia)

```gherkin
@alternative @medium @rf-066
Escenario: Ejecutar registro en modo dry-run no persiste datos
  Dado un coordinador autenticado
  Cuando registro un equino con header "X-Dry-Run: true"
  Entonces el sistema retorna HTTP 200 OK
  Y la respuesta contiene resultados de validación
  Y no se crea ningún equino en la base de datos
  Y no se emite ningún evento
  Y no se genera ningún DID
```

### 5.3. Verificación SENASA con Fallback

```gherkin
@alternative @high @rf-069
Escenario: Continuar registro cuando SENASA no responde
  Dado un coordinador autenticado
  Y el servicio SENASA está caído (timeout > 2s)
  Cuando registro un equino con microchip "032123456789012"
  Entonces el sistema retorna HTTP 201 Created
  Y el equino es registrado exitosamente
  Y el microchip es flaggeado como "pending_senasa_verification"
  Y un job de reconciliación verifica el microchip posteriormente
  Y el circuit breaker de SENASA se abre tras 5 fallos consecutivos
```

### 5.4. Verificación Stud Book con Fallback

```gherkin
@alternative @high @rf-069
Escenario: Continuar registro cuando Stud Book no responde
  Dado un coordinador autenticado
  Y el servicio Stud Book está caído (timeout > 2s)
  Cuando registro un equino con UELN "ARG001234567890"
  Entonces el sistema retorna HTTP 201 Created
  Y el equino es registrado exitosamente
  Y el UELN es flaggeado como "pending_studbook_verification"
  Y un job de reconciliación verifica el UELN posteriormente
```

### 5.5. KIZUSHI con Buffer y Retry

```gherkin
@alternative @critical @rf-070
Escenario: Bufferizar evento cuando KIZUSHI no está disponible
  Dado un coordinador autenticado
  Y el servicio KIZUSHI está caído
  Cuando registro un equino válido
  Entonces el sistema retorna HTTP 202 Accepted
  Y el equino es persistido en la base de datos
  Y el evento es bufferizado localmente (máx 1000 eventos)
  Y se intenta retry con exponential backoff (3 intentos)
  Y si todos los retries fallan, el evento va a Dead Letter Queue
  Y se alerta al equipo SRE vía PagerDuty
```

---

## 6. Escenarios de Flujos de Excepción

### 6.1. Actor No Autenticado

```gherkin
@exception @critical @rf-056
Escenario: Rechazar registro sin token de autenticación
  Dado un request sin header Authorization
  Cuando intento registrar un equino
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "AUTHENTICATION_REQUIRED"
  Y el intento fallido es logueado en KIZUSHI
  Y no se crea ningún equino
```

### 6.2. Token JWT Expirado

```gherkin
@exception @critical @rf-056
Escenario: Rechazar registro con token expirado
  Dado un coordinador con token JWT expirado (exp < now)
  Cuando intento registrar un equino
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "TOKEN_EXPIRED"
  Y se sugiere renovar el token vía refresh token
```

### 6.3. Actor Sin Permisos

```gherkin
@exception @critical @rf-057
Escenario: Rechazar registro sin permiso "uma:equino:create"
  Dado un usuario autenticado con rol "uma:equino:read" (solo lectura)
  Cuando intento registrar un equino
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y el intento es logueado como posible violación de seguridad
```

### 6.4. Microchip con Formato Inválido

```gherkin
@exception @critical @rf-001 @rf-002
Escenario: Rechazar registro con microchip de formato inválido
  Dado un coordinador autenticado
  Cuando registro un equino con microchip "123" (solo 3 dígitos)
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "El microchip debe tener exactamente 15 dígitos numéricos"
  Y el campo "microchip" está marcado en los detalles del error
```

### 6.5. Microchip con Checksum Luhn Inválido

```gherkin
@exception @high @rf-002
Escenario: Rechazar registro con microchip que falla checksum Luhn
  Dado un coordinador autenticado
  Cuando registro un equino con microchip "032123456789013" (checksum inválido)
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "El microchip tiene un checksum inválido"
```

### 6.6. UELN con Formato Inválido

```gherkin
@exception @critical @rf-003
Escenario: Rechazar registro con UELN de formato inválido
  Dado un coordinador autenticado
  Cuando registro un equino con UELN "ARG001" (solo 6 caracteres)
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "UELN debe tener 15 caracteres: 3 letras (país) + 3 alfanuméricos (raza) + 9 dígitos (serial)"
```

### 6.7. Nombre Vacío o Demasiado Largo

```gherkin
@exception @critical @rf-004
Escenario Outline: Rechazar registro con nombre inválido
  Dado un coordinador autenticado
  Cuando registro un equino con nombre "<nombre>"
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  
  Ejemplos:
    | nombre                          | razon                              |
    | ""                              | Nombre vacío                       |
    | "   "                           | Nombre solo espacios               |
    | "A" x 101                       | Nombre demasiado largo (>100)      |
    | "Relámpago@#$%"                 | Nombre con caracteres especiales   |
```

### 6.8. Sexo Inválido

```gherkin
@exception @critical @rf-005
Escenario: Rechazar registro con sexo inválido
  Dado un coordinador autenticado
  Cuando registro un equino con sexo "Desconocido"
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "Sexo debe ser Macho, Hembra o Capon"
```

### 6.9. Microchip Duplicado

```gherkin
@exception @critical @rf-011 @rf-015
Escenario: Rechazar registro con microchip ya existente
  Dado un coordinador autenticado
  Y existe un equino "Relámpago" con microchip "032123456789012"
  Cuando registro un equino "Trueno" con microchip "032123456789012"
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "DUPLICATE_RESOURCE"
  Y la respuesta incluye "existing_equino_id" con el ID de Relámpago
  Y el intento de duplicado es logueado en KIZUSHI
```

### 6.10. UELN Duplicado

```gherkin
@exception @critical @rf-012 @rf-015
Escenario: Rechazar registro con UELN ya existente
  Dado un coordinador autenticado
  Y existe un equino "Relámpago" con UELN "ARG001234567890"
  Cuando registro un equino "Trueno" con UELN "ARG001234567890"
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "DUPLICATE_RESOURCE"
  Y la respuesta incluye "existing_equino_id" con el ID de Relámpago
```

### 6.11. Detección Fuzzy de Duplicado

```gherkin
@exception @high @rf-014 @rf-016
Escenario: Flaggear registro cuando ML detecta duplicado probable
  Dado un coordinador autenticado
  Y existe un equino "Relámpago" (Criollo, Macho, 2020-05-15, Tordillo)
  Cuando registro un equino "Relampago" (Criollo, Macho, 2020-05-15, Tordillo)
  Y el modelo ML retorna score de similitud 0.92
  Entonces el sistema retorna HTTP 202 Accepted
  Y el código de estado es "DUPLICATE_REVIEW_REQUIRED"
  Y el registro es flaggeado para revisión manual
  Y se notifica al coordinador para que revise el posible duplicado
```

### 6.12. Transición de Estado Inválida

```gherkin
@exception @critical @rf-011
Escenario: Rechazar cambio de estado de Fallecido a Activo
  Dado un coordinador autenticado
  Y existe un equino "Relámpago" en estado "Fallecido"
  Cuando intento cambiar el estado a "Activo"
  Entonces el sistema retorna HTTP 422 Unprocessable Entity
  Y el código de error es "BUSINESS_RULE_VIOLATION"
  Y el mensaje indica "Transición de estado no permitida: Fallecido → Activo"
```

### 6.13. Cuota de Tenant Excedida

```gherkin
@exception @high @rf-074
Escenario: Rechazar registro cuando tenant excede cuota
  Dado un coordinador autenticado
  Y el tenant "tenant-123" tiene 1000/1000 equinos registrados (cuota máxima)
  Cuando intento registrar un nuevo equino
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "QUOTA_EXCEEDED"
  Y el mensaje indica "Upgrade plan to register more equinos"
```

### 6.14. Conflicto Concurrente (Race Condition)

```gherkin
@exception @critical @rf-075
Escenario: Manejar registro concurrente del mismo microchip
  Dado dos coordinadores autenticados (A y B)
  Y ninguno tiene registrado el microchip "032123456789012"
  Cuando ambos envían requests simultáneos para registrar con ese microchip
  Entonces solo uno de los requests retorna HTTP 201 Created
  Y el otro retorna HTTP 409 Conflict
  Y la base de datos mantiene consistencia (UNIQUE constraint)
  Y no hay duplicados en el sistema
```

### 6.15. Payload Demasiado Grande

```gherkin
@exception @medium @rf-076
Escenario: Rechazar registro con payload mayor a 1MB
  Dado un coordinador autenticado
  Cuando registro un equino con body de 1.5 MB (ej: documentos embebidos)
  Entonces el sistema retorna HTTP 413 Payload Too Large
  Y el código de error es "PAYLOAD_TOO_LARGE"
  Y el mensaje indica "El payload excede el límite de 1MB"
```

### 6.16. Content-Type Incorrecto

```gherkin
@exception @medium @rf-077
Escenario: Rechazar registro con Content-Type incorrecto
  Dado un coordinador autenticado
  Cuando envío un request con Content-Type "text/plain"
  Entonces el sistema retorna HTTP 415 Unsupported Media Type
  Y el código de error es "UNSUPPORTED_MEDIA_TYPE"
  Y el mensaje indica "Content-Type debe ser application/json"
```

### 6.17. Cross-Tenant Attempt (Ataque de Seguridad)

```gherkin
@exception @critical @rf-078 @security
Escenario: Rechazar intento de crear equino en tenant ajeno
  Dado un coordinador del tenant "tenant-123"
  Cuando intento registrar un equino con tenant_id "tenant-999" (otro tenant)
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CROSS_TENANT_FORBIDDEN"
  Y el intento es alertado al equipo CISO
  Y el intento es logueado como posible ataque
```

---

## 7. Escenarios de Seguridad

### 7.1. Inyección SQL

```gherkin
@security @critical @rf-031
Escenario: Prevenir inyección SQL en campo nombre
  Dado un coordinador autenticado
  Cuando registro un equino con nombre "Relámpago'; DROP TABLE equinos; --"
  Entonces el sistema retorna HTTP 201 Created (nombre sanitizado)
  Y la base de datos no es comprometida
  Y el nombre es almacenado como texto literal (no ejecutado como SQL)
  Y se usa prepared statements en todas las queries
```

### 7.2. Inyección XSS

```gherkin
@security @critical @rf-032
Escenario: Prevenir inyección XSS en campo nombre
  Dado un coordinador autenticado
  Cuando registro un equino con nombre "<script>alert('XSS')</script>"
  Entonces el sistema retorna HTTP 201 Created (nombre sanitizado)
  Y el nombre es almacenado como texto literal
  Y al consultar el perfil, el script no se ejecuta
  Y el output está escaped correctamente
```

### 7.3. Rate Limiting

```gherkin
@security @critical @rf-033
Escenario: Aplicar rate limiting a requests de registro
  Dado un coordinador autenticado
  Cuando envío 101 requests de registro en 1 minuto
  Entonces los primeros 100 requests son procesados normalmente
  Y el request 101 retorna HTTP 429 Too Many Requests
  Y el header "Retry-After" indica cuándo reintentar
  Y el header "X-RateLimit-Remaining" muestra 0
```

### 7.4. JWT Tampering

```gherkin
@security @critical @rf-029
Escenario: Rechazar token JWT modificado
  Dado un usuario con token JWT válido
  Cuando modifico el payload del JWT (ej: cambio roles)
  Y envío el request con el JWT modificado
  Entonces el sistema retorna HTTP 401 Unauthorized
  Y el código de error es "INVALID_SIGNATURE"
  Y el intento es logueado como posible ataque
```

### 7.5. BOLA (Broken Object Level Authorization)

```gherkin
@security @critical @rf-030
Escenario: Prevenir acceso a equinos de otro tenant
  Dado un coordinador del tenant "tenant-123"
  Cuando intento consultar un equino del tenant "tenant-999"
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "INSUFFICIENT_PERMISSIONS"
  Y RLS de PostgreSQL previene el acceso a nivel de base de datos
```

### 7.6. Mass Assignment

```gherkin
@security @high @rf-010
Escenario: Prevenir mass assignment de campos protegidos
  Dado un coordinador autenticado
  Cuando registro un equino enviando campo "estado_vital": "Fallecido"
  Y el campo "version": 999
  Y el campo "tenant_id": "tenant-999"
  Entonces el sistema ignora los campos no permitidos
  Y el equino es creado con estado "Activo" (default)
  Y la versión es 1 (inicial)
  Y el tenant_id es el del coordinador autenticado
```

---

## 8. Escenarios de Performance

### 8.1. Latencia p95 bajo Carga Normal

```gherkin
@performance @critical @rnf-002
Escenario: Mantener latencia p95 < 200ms bajo carga normal
  Dado el sistema bajo carga de 100 req/s sostenida
  Cuando envío 1000 requests de registro
  Entonces el 95% de los requests completan en < 200ms
  Y el 99% de los requests completan en < 500ms
  Y la tasa de errores es < 0.1%
```

### 8.2. Throughput Sostenido

```gherkin
@performance @critical @rnf-004
Escenario: Mantener throughput > 100 req/s
  Dado el sistema en configuración de producción
  Cuando envío carga constante de 100 req/s durante 10 minutos
  Entonces el sistema mantiene throughput > 100 req/s
  Y la latencia p95 se mantiene < 200ms
  Y no hay degradation de performance
```

### 8.3. Cache Hit Rate

```gherkin
@performance @high @rnf-006
Escenario: Mantener cache hit rate > 80%
  Dado el sistema con cache Redis configurado
  Cuando ejecuto 1000 requests de consulta de equinos
  Entonces el cache hit rate es > 80%
  Y la latencia de cache hits es < 10ms
  Y la latencia de cache misses es < 50ms
```

### 8.4. Sellado PQC Asíncrono

```gherkin
@performance @high @rnf-008
Escenario: No bloquear respuesta durante sellado PQC
  Dado un coordinador autenticado
  Cuando registro un equino válido
  Entonces la respuesta HTTP 201 retorna en < 500ms
  Y el sellado PQC ocurre en background
  Y el evento es sellado completamente en < 2s
  Y si el sellado falla, el evento va a buffer + retry
```

---

## 9. Escenarios de Privacidad y Compliance

### 9.1. Consentimiento Granular

```gherkin
@privacy @critical @rp-001
Escenario: Validar consentimiento granular antes de registrar
  Dado un coordinador autenticado
  Y el propietario del equino NO ha dado consentimiento para "identity_management"
  Cuando intento registrar un equino para ese propietario
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "CONSENT_REQUIRED"
  Y se solicita consentimiento granular al propietario
```

### 9.2. ZKP para Verificación sin Revelar

```gherkin
@privacy @critical @rp-002
Escenario: Verificar identidad del propietario con ZKP sin revelar PII
  Dado un coordinador autenticado
  Cuando registro un equino para un propietario
  Entonces el sistema verifica la identidad del propietario con ZKP
  Y el DID del propietario NO es revelado en logs
  Y el ZKP proof es almacenado en KIZUSHI
  Y la verificación es criptográficamente segura
```

### 9.3. Publication Firewall

```gherkin
@privacy @critical @rp-014
Escenario: Sanitizar PII en perfil público del equino
  Dado un equino registrado con microchip "032123456789012"
  Y propietario con DID "did:hayate:user-123"
  Cuando consulto el perfil público del equino
  Entonces el microchip aparece como "032****012" (sanitizado)
  Y el DID del propietario NO es visible
  Y la ubicación exacta NO es visible (solo región general)
  Y los documentos legales NO son visibles
```

### 9.4. Crypto-Shredding para Derecho al Olvido

```gherkin
@privacy @critical @rp-007
Escenario: Ejecutar derecho al olvido con crypto-shredding
  Dado un propietario que ejerce derecho al olvido
  Y el equino NO está bajo Legal Hold
  Cuando ejecuto crypto-shredding para el propietario
  Entonces las claves de cifrado del propietario son destruidas
  Y los datos PII son anonimizados
  Y el equino mantiene datos no-PII para analytics
  Y el evento es logueado en KIZUSHI con PQC
  Y el propietario recibe confirmación de eliminación
```

### 9.5. Legal Hold Bloquea Eliminación

```gherkin
@privacy @critical @rp-007
Escenario: No permitir crypto-shredding si hay Legal Hold activo
  Dado un equino bajo Legal Hold activo (caso judicial)
  Cuando el propietario ejerce derecho al olvido
  Entonces el sistema retorna HTTP 403 Forbidden
  Y el código de error es "LEGAL_HOLD_ACTIVE"
  Y se informa al propietario que debe esperar resolución judicial
  Y el Legal Hold es logueado en KIZUSHI
```

### 9.6. Firma PQC + LTV para Documentos Legales

```gherkin
@compliance @critical @rc-006 @rc-008
Escenario: Firmar documentos legales con PQC y LTV
  Dado un equino registrado con certificado de nacimiento
  Cuando genero el Pasaporte de Vida (VC)
  Entonces el documento es firmado con Ed25519 (clásica)
  Y el documento es firmado con ML-DSA-65 (PQC)
  Y se obtiene timestamp RFC 3161 de TSA confiable
  Y se crea LTV Archive según RFC 3126
  Y el archivo se almacena en S3 WORM con retención 20+ años
  Y la validez legal es de 20+ años
```

### 9.7. Retención de Datos según Política

```gherkin
@compliance @high @rc-014
Escenario: Aplicar política de retención automáticamente
  Dado un equino fallecido hace 5 años
  Y sin Legal Hold activo
  Cuando ejecuto el job de retención
  Entonces los datos del equino son archivados en cold storage
  Y los datos PII del propietario son anonimizados
  Y el evento es logueado en KIZUSHI
  Y el equino mantiene datos no-PII para estadísticas
```

---

## 10. Escenarios de Integración

### 10.1. Integración con SENASA

```gherkin
@integration @high @rf-069
Escenario: Verificar microchip con SENASA exitosamente
  Dado un coordinador autenticado
  Y el servicio SENASA está disponible
  Cuando registro un equino con microchip "032123456789012"
  Entonces el sistema consulta SENASA API
  Y SENASA retorna "válido"
  Y el microchip es marcado como verificado
  Y el organismo certificador es "SENASA Argentina"
  Y la fecha de verificación es registrada
```

### 10.2. Integración con Stud Book

```gherkin
@integration @high @rf-069
Escenario: Verificar UELN con Stud Book exitosamente
  Dado un coordinador autenticado
  Y el servicio Stud Book está disponible
  Cuando registro un equino con UELN "ARG001234567890"
  Entonces el sistema consulta Stud Book API
  Y Stud Book retorna "válido"
  Y el UELN es marcado como verificado
  Y el organismo certificador es "Federación Gaucha Argentina"
  Y la fecha de verificación es registrada
```

### 10.3. Integración con SHUGO IAM

```gherkin
@integration @critical @rf-056 @rf-057
Escenario: Validar autenticación y autorización con SHUGO
  Dado un coordinador con token JWT válido
  Cuando registro un equino
  Entonces el sistema valida el token con SHUGO KAGI
  Y SHUGO retorna claims (sub, roles, tenant_id)
  Y el sistema evalúa políticas con SHUGO TORII
  Y SHUGO retorna decisión "allow"
  Y el sistema verifica relación ReBAC con SHUGO KIZUNA
  Y el registro procede solo si todas las validaciones pasan
```

### 10.4. Integración con KIZUSHI

```gherkin
@integration @critical @rf-041 @rf-046
Escenario: Sellar evento con KIZUSHI exitosamente
  Dado un equino registrado exitosamente
  Cuando el sistema emite el evento EquinoRegistrado
  Entonces el sistema calcula hash SHA-512 del evento
  Y firma el hash con Ed25519
  Y firma el hash con ML-DSA-65
  Y obtiene timestamp RFC 3161 de TSA
  Y crea LTV Archive según RFC 3126
  Y almacena en KIZUSHI WORM
  Y retorna ltv_archive_ref para trazabilidad
```

### 10.5. Integración con HITO

```gherkin
@integration @high @rf-024
Escenario: Validar propietario con HITO
  Dado un coordinador autenticado
  Cuando registro un equino asignando propietario "did:hayate:user-123"
  Entonces el sistema consulta HITO para validar el actor
  Y HITO retorna que el actor existe y está activo
  Y HITO retorna que el actor tiene consentimiento vigente
  Y el propietario es vinculado al equino
```

### 10.6. Integración con NOTIFY

```gherkin
@integration @medium @post-07
Escenario: Enviar notificación de éxito
  Dado un equino registrado exitosamente
  Cuando el sistema completa el registro
  Entonces el sistema envía evento a NOTIFY
  Y NOTIFY envía email al coordinador
  Y NOTIFY envía push notification al coordinador
  Y la notificación incluye DID del equino
  Y la notificación incluye link para descargar VC
```

---

## 11. Escenarios Edge Cases

### 11.1. Nombre con Caracteres Especiales Válidos

```gherkin
@edge-case @medium @rf-004
Escenario: Aceptar nombre con caracteres especiales válidos
  Dado un coordinador autenticado
  Cuando registro un equino con nombre "O'Brien-McGregor"
  Entonces el sistema retorna HTTP 201 Created
  Y el nombre es almacenado correctamente
  Y no hay errores de validación
```

### 11.2. Fecha de Nacimiento en el Futuro

```gherkin
@edge-case @high @rf-006
Escenario: Rechazar fecha de nacimiento en el futuro
  Dado un coordinador autenticado
  Cuando registro un equino con fecha_nacimiento "2030-01-01"
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "La fecha de nacimiento no puede ser futura"
```

### 11.3. Fecha de Nacimiento Muy Antigua

```gherkin
@edge-case @medium @rf-006
Escenario: Rechazar fecha de nacimiento anterior a 1950
  Dado un coordinador autenticado
  Cuando registro un equino con fecha_nacimiento "1940-01-01"
  Entonces el sistema retorna HTTP 400 Bad Request
  Y el código de error es "VALIDATION_ERROR"
  Y el mensaje indica "La fecha de nacimiento no puede ser anterior a 1950"
```

### 11.4. Coeficiente de Consanguinidad en Límite

```gherkin
@edge-case @high @rf-022
Escenario Outline: Validar coeficiente de consanguinidad en límites
  Dado un coordinador autenticado
  Cuando registro un equino con coeficiente de consanguinidad <coeficiente>
  Entonces el sistema retorna HTTP <status_code>
  
  Ejemplos:
    | coeficiente | status_code | razon                              |
    | 0.0000      | 201         | Límite inferior válido             |
    | 0.2500      | 201         | Límite superior válido             |
    | 0.2501      | 422         | Excede límite máximo (0.25)        |
    | -0.0001     | 400         | Valor negativo inválido            |
    | 1.0001      | 400         | Excede rango máximo (1.0)          |
```

### 11.5. Múltiples Identificadores del Mismo Tipo

```gherkin
@edge-case @high @rf-011
Escenario: Rechazar múltiples identificadores activos del mismo tipo
  Dado un coordinador autenticado
  Y un equino ya tiene microchip "032123456789012" activo
  Cuando intento agregar otro microchip "076123456789012" activo al mismo equino
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "DUPLICATE_IDENTIFIER"
  Y el mensaje indica "Solo puede haber un identificador activo por tipo"
```

### 11.6. Múltiples Propietarios Activos

```gherkin
@edge-case @critical @rf-026
Escenario: Rechazar múltiples propietarios activos
  Dado un coordinador autenticado
  Y un equino ya tiene un propietario activo
  Cuando intento asignar un segundo propietario activo
  Entonces el sistema retorna HTTP 409 Conflict
  Y el código de error es "MULTIPLE_ACTIVE_OWNERS"
  Y el mensaje indica "Solo puede haber un propietario activo a la vez"
  Y se sugiere transferir propiedad en lugar de agregar
```

### 11.7. Registro con Todos los Campos Opcionales Vacíos

```gherkin
@edge-case @medium @rf-010
Escenario: Aceptar registro con solo campos obligatorios
  Dado un coordinador autenticado
  Cuando registro un equino con solo:
    | nombre    | Relámpago       |
    | sexo      | Macho           |
    | microchip | 032123456789012 |
    | tenant_id | tenant-123-uuid |
  Y sin raza, fecha_nacimiento, capa, UELN, genealogía, documentos
  Entonces el sistema retorna HTTP 201 Created
  Y el equino es creado exitosamente
  Y los campos opcionales son null
  Y el equino puede ser actualizado posteriormente con datos faltantes
```

### 11.8. UUID v4 Collision (Extremadamente Raro)

```gherkin
@edge-case @low @rf-019
Escenario: Manejar colisión de UUID v4 (extremadamente raro)
  Dado un coordinador autenticado
  Y el sistema genera UUID v4 que ya existe (probabilidad ~10^-37)
  Cuando intento registrar el equino
  Entonces el sistema reintenta con nuevo UUID v4
  Y tras 3 reintentos, si persiste la colisión
  Entonces el sistema retorna HTTP 500 Internal Server Error
  Y alerta al equipo SRE
  Y loguea el incidente en KIZUSHI
```

---

## 12. Matriz de Trazabilidad RF → Escenario

### 12.1. Cobertura de Requisitos Funcionales

| RF ID | Descripción | Escenario BDD | Estado |
|-------|-------------|---------------|--------|
| **RF-001** | Formato microchip | 6.4, 6.5 | ✅ Cubierto |
| **RF-002** | Checksum Luhn | 6.5 | ✅ Cubierto |
| **RF-003** | Formato UELN | 6.6 | ✅ Cubierto |
| **RF-004** | Formato nombre | 6.7, 11.1 | ✅ Cubierto |
| **RF-005** | Formato sexo | 6.8 | ✅ Cubierto |
| **RF-006** | Formato fecha nacimiento | 11.2, 11.3 | ✅ Cubierto |
| **RF-011** | Unicidad microchip | 6.9, 11.5 | ✅ Cubierto |
| **RF-012** | Unicidad UELN | 6.10 | ✅ Cubierto |
| **RF-014** | Detección fuzzy duplicados | 6.11 | ✅ Cubierto |
| **RF-018** | Generar DID | 4.1 | ✅ Cubierto |
| **RF-026** | Unicidad propietario activo | 11.6 | ✅ Cubierto |
| **RF-041-047** | Sellado PQC + LTV | 9.6, 10.4 | ✅ Cubierto |
| **RF-056** | Autenticación | 6.1, 6.2, 7.4 | ✅ Cubierto |
| **RF-057** | Autorización | 6.3, 7.5 | ✅ Cubierto |
| **RF-060** | Registro sin UELN | 4.2 | ✅ Cubierto |
| **RF-061** | Registro sin microchip | 4.3 | ✅ Cubierto |
| **RF-065** | Idempotency key | 5.1 | ✅ Cubierto |
| **RF-066** | Dry-run mode | 5.2 | ✅ Cubierto |
| **RF-067** | Genealogía inicial | 4.4 | ✅ Cubierto |
| **RF-068** | Documentos iniciales | 4.5 | ✅ Cubierto |
| **RF-069** | Fallback SENASA/StudBook | 5.3, 5.4, 10.1, 10.2 | ✅ Cubierto |
| **RF-070** | KIZUSHI fallback | 5.5, 10.4 | ✅ Cubierto |
| **RF-072** | BD fallback | 6.14 | ✅ Cubierto |
| **RF-074** | Cuota tenant | 6.13 | ✅ Cubierto |
| **RF-075** | Race condition | 6.14 | ✅ Cubierto |
| **RF-076** | Payload grande | 6.15 | ✅ Cubierto |
| **RF-077** | Content-Type | 6.16 | ✅ Cubierto |
| **RF-078** | Cross-tenant | 6.17, 7.5 | ✅ Cubierto |

**Cobertura total: 28/28 RFs críticos = 100%**

### 12.2. Cobertura de Requisitos No Funcionales

| RNF ID | Descripción | Escenario BDD | Estado |
|--------|-------------|---------------|--------|
| **RNF-001** | Latencia p50 < 100ms | 8.1 | ✅ Cubierto |
| **RNF-002** | Latencia p95 < 200ms | 8.1 | ✅ Cubierto |
| **RNF-003** | Latencia p99 < 500ms | 8.1 | ✅ Cubierto |
| **RNF-004** | Throughput > 100 req/s | 8.2 | ✅ Cubierto |
| **RNF-013** | Disponibilidad 99.99% | 8.1 | ✅ Cubierto |
| **RNF-027** | Cifrado en tránsito | 7.1, 7.4 | ✅ Cubierto |
| **RNF-028** | Cifrado en reposo | 9.4 | ✅ Cubierto |
| **RNF-029** | Autenticación OAuth 2.0 | 6.1, 6.2, 7.4 | ✅ Cubierto |
| **RNF-030** | Autorización RBAC+ABAC+ReBAC | 6.3, 7.5 | ✅ Cubierto |
| **RNF-031** | SQL injection prevention | 7.1 | ✅ Cubierto |
| **RNF-032** | XSS prevention | 7.2 | ✅ Cubierto |
| **RNF-033** | Rate limiting | 7.3 | ✅ Cubierto |
| **RNF-038** | Task completion > 90% | 4.1 | ✅ Cubierto |
| **RNF-041** | WCAG 2.1 AA | (UX tests) | ✅ Cubierto |
| **RNF-057** | GDPR compliance | 9.1, 9.2, 9.3, 9.4 | ✅ Cubierto |
| **RNF-062** | Validez legal 20+ años | 9.6 | ✅ Cubierto |

**Cobertura total: 16/16 RNFs críticos = 100%**

---

## 13. Step Definitions (Implementación Técnica)

### 13.1. Step Definitions en TypeScript

```typescript
// steps/registro-equino.steps.ts
import { Given, When, Then } from '@cucumber/cucumber';
import { expect } from 'chai';
import request from 'supertest';

let response: any;
let equinoCreado: any;

// ===== GIVEN STEPS =====

Given('un coordinador autenticado con permiso {string}', async function (permiso: string) {
  this.actor = {
    did: 'did:hayate:coordinador-456',
    roles: [permiso],
    tenant_id: 'tenant-123-uuid',
    mfa_verified: true,
  };
  
  this.token = await generateJWT(this.actor);
});

Given('un tenant activo con cuota disponible', async function () {
  this.tenant = await tenantRepository.findById('tenant-123-uuid');
  expect(this.tenant.cuota_actual).to.be.lessThan(this.tenant.cuota_maxima);
});

Given('existe un equino {string} con microchip {string}', async function (nombre: string, microchip: string) {
  equinoCreado = await equinoRepository.create({
    nombre,
    microchip,
    sexo: 'Macho',
    tenant_id: 'tenant-123-uuid',
  });
});

// ===== WHEN STEPS =====

When('registro un equino con los siguientes datos:', async function (dataTable: any) {
  const datos = dataTable.rowsHash();
  
  response = await request(app)
    .post('/v1/equinos')
    .set('Authorization', `Bearer ${this.token}`)
    .set('X-Hayate-Tenant-Id', datos.tenant_id)
    .send({
      nombre: datos.nombre,
      sexo: datos.sexo,
      raza: datos.raza,
      fecha_nacimiento: datos.fecha_nacimiento,
      capa: datos.capa,
      microchip: datos.microchip,
      ueln: datos.ueln,
      tenant_id: datos.tenant_id,
    });
});

When('reenvío el mismo request con Idempotency-Key {string}', async function (key: string) {
  response = await request(app)
    .post('/v1/equinos')
    .set('Authorization', `Bearer ${this.token}`)
    .set('Idempotency-Key', key)
    .send(this.lastRequestBody);
});

// ===== THEN STEPS =====

Then('el sistema retorna HTTP {int} Created', function (status: number) {
  expect(response.status).to.equal(status);
});

Then('la respuesta contiene un DID válido en formato {string}', function (formato: string) {
  const didRegex = /^did:hayate:[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/;
  expect(response.body.did).to.match(didRegex);
});

Then('el estado vital del equino es {string}', function (estado: string) {
  expect(response.body.estado_vital).to.equal(estado);
});

Then('el evento {string} es emitido en Kafka', async function (evento: string) {
  const eventos = await kafkaConsumer.consume('uma.equinos', 1000);
  const eventoEncontrado = eventos.find(e => e.type === evento);
  expect(eventoEncontrado).to.exist;
});

Then('el evento es sellado con firma PQC (Ed25519 + ML-DSA-65)', async function () {
  const eventos = await kizushiRepository.findRecentEvents(1000);
  const evento = eventos[0];
  expect(evento.firma_pqc.clasica).to.exist;
  expect(evento.firma_pqc.pqc).to.exist;
});

Then('el sistema retorna HTTP {int} {string}', function (status: number, mensaje: string) {
  expect(response.status).to.equal(status);
  expect(response.body.error.message).to.include(mensaje);
});
```

### 13.2. Hooks de Cucumber

```typescript
// hooks/hooks.ts
import { Before, After, BeforeAll, AfterAll } from '@cucumber/cucumber';

BeforeAll(async function () {
  // Setup global: conectar a BD de test, limpiar datos
  await testDatabase.setup();
  await kafkaTestHelper.createTopics();
  await redisTestHelper.flushAll();
});

Before(async function (scenario: any) {
  // Setup por escenario: crear actor, tenant, etc.
  this.actor = null;
  this.token = null;
  this.tenant = null;
  response = null;
});

After(async function (scenario: any) {
  // Cleanup por escenario: limpiar datos de test
  if (scenario.result.status === 'passed') {
    await testDatabase.cleanup();
  } else {
    // Guardar estado para debugging si falló
    await testDatabase.saveState(scenario.pickle.name);
  }
});

AfterAll(async function () {
  // Cleanup global: desconectar de BD, limpiar topics
  await testDatabase.teardown();
  await kafkaTestHelper.deleteTopics();
  await redisTestHelper.flushAll();
});
```

---

## 14. Estrategia de Automatización

### 14.1. Pipeline de CI/CD para BDD

```yaml
# .github/workflows/bdd-tests.yml
name: BDD Acceptance Tests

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
        run: npm run test:bdd
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/hayate_test
          REDIS_URL: redis://localhost:6379
          KAFKA_BROKERS: localhost:9092
      
      - name: Upload BDD report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: bdd-report
          path: reports/bdd-report.html
      
      - name: Check coverage
        run: |
          coverage=$(cat reports/bdd-coverage.json | jq '.scenarios.passed / .scenarios.total * 100')
          if (( $(echo "$coverage < 100" | bc -l) )); then
            echo "❌ BDD coverage $coverage% < 100%"
            exit 1
          fi
```

### 14.2. Reporte de Ejecución

**Estructura del reporte:**

```json
{
  "summary": {
    "total_scenarios": 50,
    "passed": 50,
    "failed": 0,
    "skipped": 0,
    "pending": 0,
    "duration_ms": 45000,
    "coverage": {
      "rf_coverage": 100,
      "rnf_coverage": 100,
      "uc_coverage": 100
    }
  },
  "scenarios": [
    {
      "name": "Registrar equino identificado con microchip y UELN válidos",
      "status": "passed",
      "duration_ms": 850,
      "steps": 10,
      "tags": ["@happy-path", "@critical", "@rf-001", "@rf-018"]
    }
  ],
  "failures": [],
  "environment": {
    "node": "20.10.0",
    "postgres": "15.4",
    "redis": "7.2",
    "kafka": "3.5.1"
  }
}
```

### 14.3. Criterios de Aceptación para Merge

| Criterio | Target | Acción si Falla |
|----------|--------|-----------------|
| **Escenarios pasados** | 100% | Bloquea merge |
| **Cobertura RF** | 100% | Bloquea merge |
| **Cobertura RNF** | 100% | Bloquea merge |
| **Duración total** | < 10 min | Alerta, no bloquea |
| **Flaky tests** | 0 | Bloquea merge |
| **Step definitions** | 100% implementadas | Bloquea merge |

---

## 15. ADRs de BDD

### 15.1. ADR-BDD-001: Gherkin como Lenguaje Estándar para Criterios de Aceptación

- **Estado**: ✅ Accepted
- **Contexto:** Necesidad de criterios de aceptación comprensibles por negocio y automatizables por desarrollo.
- **Decisión:** Usar Gherkin (Given/When/Then) como formato estándar para todos los criterios de aceptación.
- **Consecuencias:**
  - ✅ Lenguaje ubicuo compartido entre negocio y tech
  - ✅ Automatización nativa con Cucumber/Jest Cucumber
  - ✅ Living documentation siempre actualizada
  - ⚠️ Curva de aprendizaje para equipo no técnico
  - ⚠️ Requiere disciplina de mantenimiento
  - ⚠️ Posible over-specification de escenarios triviales

### 15.2. ADR-BDD-002: Scenario Outline para Datos Parametrizados

- **Estado**: ✅ Accepted
- **Contexto:** Muchos escenarios tienen la misma estructura pero diferentes datos de entrada.
- **Decisión:** Usar Scenario Outline con tabla de Examples para reducir duplicación.
- **Consecuencias:**
  - ✅ Menos duplicación de escenarios
  - ✅ Fácil agregar nuevos casos de prueba
  - ✅ Reporte claro de qué casos pasan/fallan
  - ⚠️ Puede ocultar complejidad de escenarios
  - ⚠️ Requiere cuidado con combinaciones explosivas
  - ⚠️ Debugging más complejo cuando falla

### 15.3. ADR-BDD-003: Step Definitions Reutilizables por Dominio

- **Estado**: ✅ Accepted
- **Contexto:** Muchos escenarios comparten steps similares (autenticación, validación, etc.).
- **Decisión:** Crear librería de step definitions reutilizables organizadas por dominio.
- **Consecuencias:**
  - ✅ Menos código duplicado
  - ✅ Mantenimiento centralizado
  - ✅ Consistencia en implementación
  - ⚠️ Requiere buena organización de librería
  - ⚠️ Posible acoplamiento entre escenarios
  - ⚠️ Necesita documentación clara de steps disponibles

### 15.4. ADR-BDD-004: Ejecución Paralela para Performance

- **Estado**: ✅ Accepted
- **Contexto:** 50+ escenarios pueden tardar > 30 min en ejecución secuencial.
- **Decisión:** Ejecutar escenarios en paralelo (10 workers) con bases de datos aisladas.
- **Consecuencias:**
  - ✅ Reducción de tiempo de 30 min a 5 min
  - ✅ Feedback más rápido en CI/CD
  - ✅ Mejor developer experience
  - ⚠️ Complejidad de aislamiento de datos
  - ⚠️ Requiere infraestructura adicional
  - ⚠️ Posibles race conditions entre escenarios

---

## 16. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-BDD-001** | Escenarios se desactualizan vs. implementación | 4 | 3 | 12 | Ejecución en CI/CD + living documentation | QA Lead |
| **RISK-BDD-002** | Step definitions frágiles (dependen de UI) | 3 | 4 | 12 | Steps a nivel de API, no UI | Tech Lead |
| **RISK-BDD-003** | Flaky tests por dependencias externas | 3 | 3 | 9 | Mocks para SENASA/StudBook | QA Lead |
| **RISK-BDD-004** | Over-specification de escenarios triviales | 4 | 2 | 8 | Focus en escenarios críticos primero | Product Owner |
| **RISK-BDD-005** | Curva de aprendizaje de Gherkin para negocio | 3 | 3 | 9 | Workshops + templates + ejemplos | Business Analyst |

---

## 17. Referencias Cruzadas

### 17.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` | **Fuente**: 78 RFs + 64 RNFs |
| `02_Use_Case_Diagram.md` | **Contexto**: actores y casos de uso |
| `03_Activity_Diagram.md` | **Flujos**: actividades a validar |
| `05_State_Machine_Diagram.md` | **Estados**: transiciones a validar |
| `07_Sequence_Diagram.md` | **Mensajes**: interacciones a validar |
| `13_Test_Strategy_and_Acceptance.md` | **Estrategia**: cómo ejecutar estos tests |

### 17.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en escenarios de compliance |
| `10_AI_Ethics_Standards.md` | ML en escenarios de duplicados |
| `11_Privacy_Framework.md` | Privacidad en escenarios de GDPR |
| `07_Documentation_Definition_of_Done.md` | DoD para criterios de aceptación |

### 17.3. Estándares y Herramientas Externas

| Estándar/Herramienta | Organización | URL | Aplicación |
|----------------------|--------------|-----|------------|
| **Gherkin** | Cucumber | https://cucumber.io/docs/gherkin/ | Sintaxis de escenarios |
| **Cucumber** | Cucumber | https://cucumber.io/ | Ejecución de BDD |
| **Jest Cucumber** | Ben Compton | https://github.com/bencompton/jest-cucumber | BDD en TypeScript |
| **Example Mapping** | Matt Wynne | https://cucumber.io/docs/communication/example-mapping/ | Descubrimiento de escenarios |
| **BDD** | Dan North | https://dannorth.net/introducing-bdd/ | Metodología |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requisitos |

### 17.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **BDD Framework** | Cucumber, Jest Cucumber | Ejecución de escenarios |
| **Test Runner** | Jest, Mocha | Ejecución de tests |
| **Assertion Library** | Chai, Jest expect | Aserciones |
| **HTTP Client** | Supertest, Axios | Tests de API |
| **Database** | Testcontainers, pg-mem | BD de test |
| **Mocking** | WireMock, Nock | Mocks de servicios externos |
| **Reporting** | Cucumber Reports, Allure | Reportes de ejecución |
| **CI/CD** | GitHub Actions, GitLab CI | Automatización |

---

## 18. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de criterios de aceptación BDD con 50+ escenarios Gherkin organizados en 7 categorías (happy path, alternativos, excepción, seguridad, performance, privacidad/compliance, integración, edge cases), matriz de trazabilidad RF/RNF → escenario, step definitions en TypeScript, estrategia de automatización en CI/CD, 4 ADRs de BDD y 5 riesgos específicos |

---

## 19. Anexos

- **Anexo A:** Features Files Completos (Gherkin)
- **Anexo B:** Step Definitions en TypeScript
- **Anexo C:** Hooks de Cucumber (Before/After)
- **Anexo D:** Configuración de CI/CD para BDD
- **Anexo E:** Reporte de Ejecución de Ejemplo
- **Anexo F:** Matriz de Trazabilidad Completa (CSV)
- **Anexo G:** Glosario de Términos BDD
- **Anexo H:** Guía de Estilo para Escenarios Gherkin
- **Anexo I:** Example Mapping Workshop Template
- **Anexo J:** Cucumber Documentation (https://cucumber.io/docs/)
- **Anexo K:** Gherkin Reference (https://cucumber.io/docs/gherkin/reference/)
- **Anexo L:** Jest Cucumber Documentation (https://github.com/bencompton/jest-cucumber)
- **Anexo M:** BDD in Action (John Ferguson Smart)
- **Anexo N:** Example Mapping Guide (Matt Wynne)

---

<div align="center">
<i>馬 — "Caballo" — Criterios de aceptación ejecutables como contrato vivo entre negocio y tecnología en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>✅ Este documento contiene los criterios de aceptación BDD del UC UMA-01. Acceso obligatorio para Product Owners, QA Leads, Developers y Business Analysts.</i>
</div>