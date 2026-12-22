# 03_Activity_Diagram — Diagrama de Actividad del UC UMA-06: Registrar Nacimiento

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-06 — Registrar Nacimiento  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-22  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Actividad — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, Business Analysts, UX Designers, QA Leads, Legal Counsel, Compliance Officers y auditores de procesos regulatorios y genealógicos  
> **Estándar de Referencia:** UML 2.5, BPMN 2.0, ISO/IEC/IEEE 29148, ISO 11784/11785, UELN Standard, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Principios de Diseño del Diagrama](#3-principios-de-diseño-del-diagrama)
- [4. Diagrama de Actividad Principal (Flujo de Éxito)](#4-diagrama-de-actividad-principal-flujo-de-éxito)
- [5. Diagramas de Flujos Alternativos](#5-diagramas-de-flujos-alternativos)
- [6. Diagramas de Flujos de Excepción](#6-diagramas-de-flujos-de-excepción)
- [7. Descripción Detallada de Nodos](#7-descripción-detallada-de-nodos)
- [8. Matriz de Actividades vs. Requisitos](#8-matriz-de-actividades-vs-requisitos)
- [9. Consideraciones de Concurrencia y Sincronización](#9-consideraciones-de-concurrencia-y-sincronización)
- [10. Consideraciones de Performance](#10-consideraciones-de-performance)
- [11. Consideraciones Regulatorias, de Compliance y Éticas](#11-consideraciones-regulatorias-de-compliance-y-éticas)
- [12. Trazabilidad](#12-trazabilidad)
- [13. ADRs del Diagrama](#13-adrs-del-diagrama)
- [14. Riesgos Específicos](#14-riesgos-específicos)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)
- [17. Anexos](#17-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Activity Diagram** modela formalmente el **comportamiento dinámico** del caso de uso **UMA-06: Registrar Nacimiento** utilizando el estándar **UML 2.5** complementado con **BPMN 2.0**. Documenta los **flujos de control**, las **decisiones**, las **concurrencias**, las **sincronizaciones** y las **excepciones** que ocurren durante el registro de nacimientos con información genealógica completa, con énfasis en las particularidades únicas de este UC:

- **Registro de nacimiento** con información genealógica completa
- **Vinculación con padres** (madre y padre verificados)
- **Asignación de identificadores provisionales** (UELN provisional, código de caso)
- **Validación de información genealógica** con stud books oficiales
- **Verificación de parentesco mediante DNA** (opcional pero recomendado)
- **Emisión de certificado de nacimiento** con validez legal y firma PQC
- **Notificación a organismos regulatorios** (SENASA, stud books)
- **Integración con UMA-05** para detección de duplicados en nacimientos
- **Integración con UMA-11** para gestión de genealogía
- **Fallback graceful** a validación manual cuando stud books fallan
- **Certificado temporal** cuando emisión permanente falla
- **Notificación diferida** cuando SENASA no responde
- **Cumplimiento de estándares** ISO 11784/11785, UELN, SENASA Res. 211/2019, Ley 14.346, GDPR Art. 9

### 1.2. Propósito

1. **Visualizar el flujo de control** del UC06 de forma ejecutable
2. **Documentar swimlanes** por actor/rol/sistema para clarificar responsabilidades
3. **Modelar decisiones** (gateways) con condiciones explícitas
4. **Modelar concurrencia** (forks/joins) donde aplica
5. **Servir como contrato** entre negocio, desarrollo, legal y compliance
6. **Facilitar la trazabilidad** desde requisitos hasta implementación
7. **Servir de base** para los diagramas de secuencia y robustez
8. **Identificar puntos de fallo** y estrategias de manejo de excepciones
9. **Validar performance** con tiempos estimados por actividad
10. **Documentar compliance regulatorio** (ISO 11784/11785, UELN, SENASA, Ley 14.346)
11. **Documentar compliance ético** (GDPR Art. 9 para datos DNA)
12. **Modelar integración bidireccional** con UMA-05 y UMA-11
13. **Modelar fallbacks graceful** (validación manual, notificación diferida, certificado temporal)
14. **Modelar certificación** con validez legal (PQC + LTV)

### 1.3. Alcance

Este documento cubre:

- ✅ **1 diagrama principal** con 12+ swimlanes (~50 pasos)
- ✅ **5 diagramas de flujos alternativos** (fallback validación manual, certificado temporal, notificación diferida, verificación DNA opcional, validación pendiente)
- ✅ **16 diagramas de flujos de excepción**
- ✅ **Descripción detallada** de cada nodo (acción, decisión, fork, join)
- ✅ **Matriz de actividades vs. requisitos** (RFs, RNFs, reglas)
- ✅ **Consideraciones de concurrencia** y sincronización
- ✅ **Consideraciones de performance** con tiempos estimados
- ✅ **Consideraciones regulatorias, de compliance y éticas**
- ✅ **Trazabilidad completa** hacia atrás y adelante
- ✅ **10 ADRs** específicos del diagrama
- ✅ **10 riesgos** específicos

### 1.4. No Alcance

- ❌ Diagrama de secuencia (→ `07_Sequence_Diagram.md`)
- ❌ Diagrama de robustez (→ `06_Robustness_Diagram.md`)
- ❌ Diagrama de estados (→ `05_State_Machine_Diagram.md`)
- ❌ Casos de uso de otros UCs del EPIC

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | **Fuente**: flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-06) | **Complementa**: actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | **Integración**: validación de padres |
| `01_Requirements_Specification.md` (UMA-05) | **Integración bidireccional**: detección de duplicados |
| `01_Requirements_Specification.md` (UMA-11) | **Integración bidireccional**: gestión de genealogía |
| `04_Initial_Domain_Model.md` (UMA-06) | **Complementa**: entidades y VOs |
| `05_State_Machine_Diagram.md` (UMA-06) | **Complementa**: estados de registro/certificación |
| `07_Sequence_Diagram.md` | **Evoluciona**: interacciones entre objetos |
| `08_Final_Class_Design.md` | **Evoluciona**: implementación de clases |
| `10_AI_Ethics_Standards.md` | **Rige**: ética en IA (si aplica) |

---

## 2. Metodología y Estándares Aplicados

### 2.1. Estándares UML 2.5

| Elemento | Notación | Uso en UC06 |
|----------|----------|-------------|
| **Initial Node** | Círculo negro con borde | Punto de inicio del flujo |
| **Final Node** | Círculo negro con círculo alrededor | Punto de fin exitoso |
| **Flow Final Node** | Círculo con X | Fin de flujo alternativo/excepción |
| **Action** | Rectángulo redondeado | Actividad atómica |
| **Decision/Merge** | Rombo | Gateway con condiciones mutuamente excluyentes |
| **Fork/Join** | Barra gruesa horizontal/vertical | Concurrencia y sincronización |
| **Swimlane** | Partición vertical/horizontal | Responsabilidad por actor/rol/sistema |
| **Object Flow** | Línea con objeto | Paso de datos entre acciones |
| **Interruptible Region** | Rectángulo con borde punteado | Región cancelable |
| **Expansion Region** | Rectángulo con borde punteado | Iteración sobre colección |

### 2.2. Complemento BPMN 2.0

| Elemento | Notación | Uso |
|----------|----------|-----|
| **Pool** | Rectángulo grande | Participante (actor/sistema) |
| **Lane** | Sub-rectángulo | Rol dentro del pool |
| **Task** | Rectángulo redondeado | Actividad |
| **Gateway (XOR)** | Rombo con X | Decisión exclusiva |
| **Gateway (AND)** | Rombo con + | Fork/Join paralelo |
| **Gateway (OR)** | Rombo con O | Decisión inclusiva |
| **Message Flow** | Línea punteada con flecha abierta | Comunicación entre pools |
| **Error Event** | Círculo con borde grueso | Manejo de excepciones |
| **Timer Event** | Círculo con reloj | Timeouts, alertas programadas |
| **Compensation** | Círculo con flecha de retorno | Rollback |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **AD1** | **Single Entry, Single Exit** | Cada actividad tiene un punto de entrada y uno de salida |
| **AD2** | **No Dead Ends** | Todos los caminos llevan a un nodo final o de excepción |
| **AD3** | **Explicit Conditions** | Todas las decisiones tienen condiciones documentadas |
| **AD4** | **Named Activities** | Cada acción tiene un nombre claro y accionable |
| **AD5** | **Swimlane Clarity** | Cada swimlane representa un actor/rol/sistema claro |
| **AD6** | **Concurrency Explicit** | Forks/joins explícitos donde hay paralelismo |
| **AD7** | **Exception Handling** | Excepciones modeladas, no ignoradas |
| **AD8** | **Performance Annotations** | Tiempos estimados en actividades críticas |
| **AD9** | **Regulatory Compliance** | Validaciones regulatorias explícitas |
| **AD10** | **Ethics Compliance** | Protección de datos DNA (GDPR Art. 9) |
| **AD11** | **Genealogy-Aware** | Gestión genealógica integrada |
| **AD12** | **Certification-Aware** | Certificación con validez legal |
| **AD13** | **Graceful Fallback** | Fallback a validación manual/notificación diferida |
| **AD14** | **Bidirectional Integration** | Integración con UMA-05 y UMA-11 |
| **AD15** | **DNA Verification** | Verificación opcional de parentesco |

---

## 3. Principios de Diseño del Diagrama

### 3.1. Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| **Acción** | Verbo + sustantivo en infinitivo | `Registrar información de nacimiento` |
| **Decisión** | Pregunta con ¿? | `¿Stud book disponible?` |
| **Swimlane Actor** | Nombre del rol | `Coordinador`, `Veterinario` |
| **Swimlane Sistema** | Nombre del sistema/motor | `UMA Engine`, `Stud Books` |
| **Objeto** | Sustantivo con tipo | `Nacimiento : Entity` |
| **Excepción** | Nombre del error | `STUD_BOOK_UNAVAILABLE` |

### 3.2. Paleta de Colores (Semántica)

| Color | Tipo | Uso |
|-------|------|-----|
| **🔵 Azul** | Actor primario (humano) | Coordinador, Veterinario, Propietario |
| **🟢 Verde** | Sistema UMA (interno) | UMA Engine, Domain Services |
| **🟠 Naranja** | Sistemas internos transversales | SHUGO, KIZUSHI, HITO, NOTIFY, UMA-05, UMA-11 |
| **🟣 Morado** | Sistemas externos regulatorios | SENASA, Stud Books, Laboratorio DNA |
| **🔴 Rojo** | Excepciones y errores | Nodos de error, flow final de excepción |
| **⚫ Negro** | Nodos de control | Initial, final, decision, fork, join |
| **🟡 Amarillo** | Async/Notificaciones | NOTIFY, SENASA, Stud Book notifications |
| **🟤 Marrón** | DNA/Certificación | DNA verification, certificate emission |

### 3.3. Anotaciones de Performance

Cada actividad crítica incluye:

```
[SLA: <target] [p50: Xms] [p95: Yms] [p99: Zms]
```

**Ejemplo:**

```
[SLA: <2000ms] [p50: 1000ms] [p95: 1800ms] [p99: 2000ms]
```

### 3.4. Anotaciones Regulatorias y Éticas

Cada actividad regulatoria/ética incluye:

```
[REG: Ley/Resolución] [ETH: GDPR Art. 9] [Compliance: Obligatorio/Condicional]
```

**Ejemplo:**

```
[REG: ISO 11784/11785] [ETH: GDPR Art. 9 - DNA Data] [Compliance: Obligatorio]
```

---

## 4. Diagrama de Actividad Principal (Flujo de Éxito)

### 4.1. Diagrama UML con Swimlanes

```plantuml
@startuml UC06_Main_Activity_Diagram
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8
skinparam ActivityBackgroundColor #E3F2FD
skinparam ActivityBorderColor #1976D2
skinparam ActivityDiamondBackgroundColor #FFF3E0
skinparam ActivityDiamondBorderColor #F57C00
skinparam PartitionBackgroundColor #F5F5F5

title Diagrama de Actividad Principal - UMA-06: Registrar Nacimiento

|🔵 Coordinador de Santuario|

start

:Iniciar proceso de registro\nde nacimiento;
note right
  **Trigger:**
  - Nacimiento de potro
  - Coordinador inicia registro
  - Información básica disponible
end note

:Ingresar información básica:
- Fecha de nacimiento
- Lugar de nacimiento
- Sexo del potro
- Raza
- Color/capa
- Características distintivas;

:Adjuntar fotos del potro\n(opcional);

:Seleccionar madre de lista\nde equinos activos;

:Seleccionar padre de lista\nde equinos activos;

|🟠 SHUGO IAM|

:Validar autenticación\n(OAuth 2.0 + MFA);
note right
  **RF-UMA-06-029**
  **RNF-UMA-06-029**
  SLA: < 50ms
end note

if (¿Token válido?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-06-065**
    **Excepción 1**
  end note
  stop

else (Sí)

  :Validar permisos\n(uma:nacimiento:register);
  note right
    **RF-UMA-06-030**
    **RNF-UMA-06-030**
    SLA: < 50ms
  end note
endif

if (¿Permisos OK?) then (No)

  |🟢 UMA Engine|
  :Retornar HTTP 403\nINSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-06-065**
    **Excepción 2**
  end note
  stop

else (Sí)
endif

|🟢 UMA Engine|

:Validar información ingresada;
note right
  **RF-UMA-06-001 a RF-06-008**
  Validación de:
  - Fecha (no futura, no < 1950)
  - Sexo (Macho/Hembra/Capon)
  - Raza (catálogo)
  - Color (catálogo)
  SLA: < 100ms
end note

if (¿Información válida?) then (No)
  :Retornar HTTP 400\nVALIDATION_ERROR;
  note right
    **RF-UMA-06-064**
    **Excepción 3**
  end note
  stop
else (Sí)
endif

:Validar madre seleccionada;
note right
  **RF-UMA-06-009 a RF-06-011**
  - Existe en sistema
  - Estado = Activo
  - Tiene identificadores verificados
  SLA: < 100ms
end note

if (¿Madre válida?) then (No)
  :Retornar HTTP 404\nMADRE_NO_ENCONTRADA;
  note right
    **RF-UMA-06-066**
    **Excepción 4**
  end note
  stop
else (Sí)
endif

:Validar padre seleccionado;
note right
  **RF-UMA-06-012 a RF-06-014**
  - Existe en sistema
  - Estado = Activo
  - Tiene identificadores verificados
  SLA: < 100ms
end note

if (¿Padre válido?) then (No)
  :Retornar HTTP 404\nPADRE_NO_ENCONTRADO;
  note right
    **RF-UMA-06-066**
    **Excepción 5**
  end note
  stop
else (Sí)
endif

:Validar compatibilidad\nde razas;
note right
  **RF-UMA-06-015**
  Catálogo de compatibilidad
  SLA: < 50ms
end note

if (¿Razas compatibles?) then (No)
  :Retornar HTTP 400\nRAZAS_INCOMPATIBLES;
  note right
    **RF-UMA-06-064**
    **Excepción 6**
  end note
  stop
else (Sí)
endif

|🟠 UMA-05|

:Detectar duplicados\nen nacimiento;
note right
  **RF-UMA-06-045, RF-06-046**
  Integración con UMA-05
  SLA: < 1000ms
end note

if (¿Duplicado detectado?) then (Sí)
  :Retornar HTTP 409\nDUPLICADO_DETECTADO;
  note right
    **RF-UMA-06-067**
    **Excepción 7**
  end note
  stop
else (No)
endif

|🟢 UMA Engine|

:Asignar UELN provisional;
note right
  **RF-UMA-06-017, RF-06-019**
  Formato: PAÍS-AÑO-SECUENCIA
  Ej: ARG-2026-000123
  SLA: < 50ms
end note

:Asignar código de caso único;
note right
  **RF-UMA-06-018, RF-06-020**
  Formato: NAC-AÑO-SECUENCIA
  Ej: NAC-2026-000456
  SLA: < 50ms
end note

:Crear registro de nacimiento\nen base de datos;
note right
  **RF-UMA-06-001 a RF-06-008**
  Transacción ACID
  SLA: < 100ms
end note

|🟠 UMA-11|

:Registrar relación genealógica\npadre-madre-hijo;
note right
  **RF-UMA-06-047, RF-06-048**
  Integración con UMA-11
  SLA: < 500ms
end note

|🟣 Stud Books|

:Validar genealogía\ncon stud book oficial;
note right
  **RF-UMA-06-021, RF-06-022**
  - Pureza de raza
  - Líneas de sangre
  SLA: < 2000ms
end note

if (¿Stud book disponible?) then (No)

  |🟢 UMA Engine|
  :Activar fallback a\nvalidación manual;
  note right
    **RF-UMA-06-024, RF-06-025**
    **UC06.17 (Fallback)**
    Circuit breaker se abre
  end note

  :Marcar validación como\n"pendiente manual";

  :Crear ticket de validación manual;

  :Continuar con flujo\n(normal con validación pendiente);

else (Sí)

  if (¿Validación exitosa?) then (No)

    |🟢 UMA Engine|
    :Marcar validación como\n"pendiente revisión";

    :Crear ticket de revisión;

    :Continuar con flujo\n(normal con validación pendiente);

  else (Sí)

    |🟢 UMA Engine|
    :Marcar validación como\n"exitosa";

  endif

endif

|🔵 Veterinario DNA|

:¿Se solicita verificación DNA?;

if (¿DNA solicitado?) then (Sí)

  :Tomar muestras de DNA\n(potro + padres);

  :Enviar muestras a\nlaboratorio certificado;

  |🟣 Laboratorio DNA|

  :Procesar muestras\n(días/semanas);

  :Retornar resultado\nde verificación;

  |🔵 Veterinario DNA|

  :Cargar resultado\nen sistema;

  |🟢 UMA Engine|

  :Validar resultado DNA;

  if (¿DNA válido?) then (Sí)
    :Marcar parentesco\ncomo "verificado por DNA";
    note right
      **RF-UMA-06-029**
      **UC06.20 (DNA Opcional)**
    end note
  else (No)
    :Marcar parentesco\ncomo "DNA inconsistente";
    note right
      **RF-UMA-06-030**
      **Excepción 8**
    end note
    :Alertar a coordinador;
  endif

else (No)
  :Marcar parentesco\ncomo "no verificado por DNA";
endif

|🟢 UMA Engine|

:Emitir certificado\nde nacimiento;
note right
  **RF-UMA-06-031 a RF-06-036**
  - Información genealógica
  - Identificadores
  - Fecha y lugar
  - Validez legal
  SLA: < 1000ms
end note

if (¿KIZUSHI disponible?) then (No)

  :Emitir certificado temporal\n(validez 30 días);
  note right
    **RF-UMA-06-037, RF-06-038**
    **UC06.18 (Certificado Temporal)**
    Buffer + retry
  end note

  :Crear job para reintentar\nemisión permanente;

  :Bufferizar evento para\nsellado posterior;

else (Sí)

  :Sellar certificado con\nPQC + LTV;
  note right
    **RF-UMA-06-035**
    - Ed25519 (firma clásica)
    - ML-DSA-65 (firma PQC)
    - Timestamp RFC 3161
    - LTV Archive RFC 3126
    SLA: < 500ms
  end note

  :Almacenar certificado\nen KIZUSHI WORM;
  note right
    **RF-UMA-06-036**
    S3 Object Lock
    SLA: < 200ms
  end note

endif

:Crear entrada en audit trail\ncon firma PQC;
note right
  **RF-UMA-06-049 a RF-053**
  Audit trail inmutable
  SLA: < 200ms
end note

fork

  :Emitir evento\nNacimientoRegistrado;
  note right
    **RF-UMA-06-054**
    Topic: uma.nacimientos.registrados
  end note

fork again

  :Emitir evento\nCertificadoEmitido;
  note right
    **RF-UMA-06-055**
    Topic: uma.nacimientos.certificados
  end note

fork again

  :Emitir evento\nGenealogiaValidada;
  note right
    **RF-UMA-06-056**
    Topic: uma.nacimientos.genealogias
  end note

fork again

  :Emitir evento\nDNAVerificado (si aplica);
  note right
    **RF-UMA-06-056**
    Topic: uma.nacimientos.dna
  end note

end fork

:Sellado de eventos\ncon PQC + LTV;
note right
  **RF-UMA-06-012**
  KIZUSHI WORM
  SLA: < 500ms
end note

fork

  |🟠 NOTIFY|
  :Notificar al propietario;
  note right
    **RF-UMA-06-041**
    Email + Push
    SLA: < 500ms
  end note

fork again

  :Notificar al coordinador;
  note right
    **RF-UMA-06-042**
    Email + Push
    SLA: < 500ms
  end note

fork again

  |🟣 SENASA|
  :Notificar nacimiento\na SENASA;
  note right
    **RF-UMA-06-039**
    SENASA Res. 211/2019
    SLA: < 2000ms
  end note

  if (¿SENASA disponible?) then (No)

    |🟢 UMA Engine|
    :Crear job para notificación\ndiferida;
    note right
      **RF-UMA-06-043**
      **UC06.19 (Notificación Diferida)**
      Circuit breaker se abre
    end note

    :Reintentar con exponential\nbackoff (3 intentos);

  else (Sí)
    :Confirmación de recepción;
  endif

fork again

  |🟣 Stud Books|
  :Notificar registro\na stud books;
  note right
    **RF-UMA-06-040**
    SLA: < 2000ms
  end note

end fork

|🟢 UMA Engine|

:Retornar HTTP 201 Created\ncon certificado;
note right
  **RF-UMA-06-063, RF-06-069**
  Incluye certificado o referencia
end note

:Incrementar métricas;

:Loguear operación\nen KIZUSHI audit trail;
note right
  **RF-UMA-06-049**
  SLA: < 50ms
end note

|🔵 Coordinador de Santuario|

:Recibe confirmación\ncon certificado;

stop

legend right
  **Validación Genealógica (Stud Books):**
  - Consulta stud books oficiales
  - Verifica pureza de raza
  - Valida líneas de sangre
  - Fallback a validación manual

  **Verificación DNA (Laboratorio DNA):**
  - Opcional pero recomendada
  - Confirma parentesco biológico
  - Realizada por veterinario
  - Laboratorio certificado

  **Certificado con Validez Legal (KIZUSHI):**
  - Firma PQC (Ed25519 + ML-DSA-65)
  - Timestamp RFC 3161
  - LTV Archive RFC 3126
  - Almacenado en WORM
  - Validez 20+ años
endlegend

@enduml

```

### 4.2. Descripción del Flujo Principal

**Resumen Ejecutivo:**

El flujo principal de UMA-06 consta de **~50 pasos** distribuidos en **12+ swimlanes** (Coordinador, Veterinario, Propietario, SHUGO IAM, UMA Engine, UMA-05, UMA-11, Stud Books, SENASA, Laboratorio DNA, KIZUSHI, NOTIFY) con **4 forks de concurrencia** y **15+ decisiones (gateways)**.

**Métricas del Flujo:**

| Métrica | Valor |
|---------|-------|
| **Total de actividades** | ~50 |
| **Total de decisiones** | 15+ |
| **Total de forks** | 4 |
| **Total de joins** | 4 |
| **Swimlanes** | 12+ |
| **Tiempo total estimado (p50)** | < 2000ms (registro completo) |
| **Tiempo total estimado (p95)** | < 3500ms (con validación stud book) |
| **Tiempo total estimado (p99)** | < 5000ms (con DNA verification) |

**Distribución por Swimlane:**

| Swimlane | Actividades | % del Total |
|----------|-------------|-------------|
| **Coordinador** | 6 | 12% |
| **Veterinario** | 4 | 8% |
| **SHUGO IAM** | 2 | 4% |
| **UMA Engine** | 20 | 40% |
| **UMA-05** | 1 | 2% |
| **UMA-11** | 1 | 2% |
| **Stud Books** | 2 | 4% |
| **SENASA** | 1 | 2% |
| **Laboratorio DNA** | 2 | 4% |
| **KIZUSHI** | 3 | 6% |
| **NOTIFY** | 1 | 2% |
| **Propietario** | 1 | 2% |

---

## 5. Diagramas de Flujos Alternativos

### 5.1. Alternativa 1: Fallback a Validación Manual cuando Stud Book no está Disponible

**Condición de activación:** Stud book API no responde o retorna error.

```plantuml
@startuml UC06_Alt_FallbackManual
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 1 — Fallback a Validación Manual (疾風)

start

:UMA Engine intenta validar\ngenealogía con stud book;

:Stud book API retorna error\no timeout > 2000ms;

:Circuit breaker de stud book\nse abre (tras 5 fallos);
note right
  **RNF-UMA-06-018**
  Resilience4j
end note

:UMA Engine activa fallback\na validación manual;
note right
  **RF-UMA-06-024**
  **UC06.17 (Fallback)**
end note

:Marcar validación como\n"pendiente manual";

:Crear ticket de validación manual;

:Asignar ticket a validador\nhumano;

:Notificar a coordinador\nsobre validación pendiente;

:Continuar con flujo normal\n(normal con validación pendiente);
note right
  **RF-UMA-06-024**
  El registro continúa
  pero la validación queda
  pendiente
end note

stop

@enduml
```

**Resultado:** Validación manual creada, registro continúa con estado "pendiente de validación manual".

---

### 5.2. Alternativa 2: Certificado Temporal cuando KIZUSHI no está Disponible

**Condición de activación:** KIZUSHI no responde o retorna error durante emisión de certificado.

```plantuml
@startuml UC06_Alt_CertificadoTemporal
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 2 — Certificado Temporal (疾風)

start

:UMA Engine intenta emitir\ncertificado permanente;

:KIZUSHI retorna error\no timeout > 1000ms;

:UMA Engine activa fallback\na certificado temporal;
note right
  **RF-UMA-06-037**
  **UC06.18 (Certificado Temporal)**
end note

:Emitir certificado temporal\ncon validez de 30 días;

:Crear job para reintentar\nemisión permanente;
note right
  Job programado cada hora
  hasta éxito o expiración
end note

:Bufferizar evento para\nsellado posterior;

:Notificar a coordinador\nsobre certificado temporal;

:Continuar con flujo normal\n(con certificado temporal);

stop

@enduml
```

**Resultado:** Certificado temporal emitido, job de reintento creado, evento bufferizado.

---

### 5.3. Alternativa 3: Notificación Diferida cuando SENASA no está Disponible

**Condición de activación:** SENASA API no responde o retorna error.

```plantuml
@startuml UC06_Alt_NotificacionDiferida
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 3 — Notificación Diferida a SENASA (疾風)

start

:UMA Engine intenta notificar\nnacimiento a SENASA;

:SENASA API retorna error\no timeout > 2000ms;

:Circuit breaker de SENASA\nse abre (tras 5 fallos);
note right
  **RNF-UMA-06-019**
  Resilience4j
end note

:UMA Engine activa fallback\na notificación diferida;
note right
  **RF-UMA-06-043**
  **UC06.19 (Notificación Diferida)**
end note

:Crear job para reintentar\nnotificación;
note right
  Job programado con
  exponential backoff:
  1min, 5min, 15min, 1h, 6h
end note

:Bufferizar notificación\nen cola persistente;

:Continuar con flujo normal\n(notificación pendiente);

stop

@enduml
```

**Resultado:** Job de reintento creado, notificación bufferizada, flujo continúa.

---

### 5.4. Alternativa 4: Verificación DNA Opcional

**Condición de activación:** Veterinario solicita verificación DNA.

```plantuml
@startuml UC06_Alt_DNAOpcional
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 4 — Verificación DNA Opcional (疾風)

start

:Veterinario decide realizar\nverificación DNA;

:Veterinario toma muestras\nde DNA (potro + padres);

:Veterinario envía muestras\na laboratorio certificado;

:Laboratorio procesa muestras\n(días/semanas);

:Laboratorio retorna resultado\nde verificación;

if (¿Resultado válido?) then (Sí)
  :Veterinario carga resultado\nen sistema;
  
  :UMA Engine valida resultado;
  
  :Marcar parentesco como\n"verificado por DNA";
  note right
    **RF-UMA-06-029**
    **UC06.20 (DNA Opcional)**
  end note
  
  :Emitir evento DNAVerificado;
  
  :Actualizar audit trail;
  
else (No)
  :Veterinario carga resultado\nen sistema;
  
  :UMA Engine valida resultado;
  
  :Marcar parentesco como\n"DNA inconsistente";
  note right
    **RF-UMA-06-030**
    **Excepción 8**
  end note
  
  :Alertar a coordinador;
  
  :Crear ticket de revisión;
  
endif

stop

@enduml
```

**Resultado:** Parentesco verificado por DNA o ticket de revisión creado.

---

### 5.5. Alternativa 5: Validación Genealógica Pendiente

**Condición de activación:** Stud book responde pero no valida automáticamente.

```plantuml
@startuml UC06_Alt_ValidacionPendiente
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Flujo Alternativo 5 — Validación Genealógica Pendiente (疾風)

start

:UMA Engine intenta validar\ngenealogía con stud book;

:Stud book responde pero\nno valida automáticamente;

:Stud book retorna estado\n"pendiente de revisión";

:UMA Engine marca validación\ncomo "pendiente";
note right
  **RF-UMA-06-024**
  **UC06.21 (Validación Pendiente)**
end note

:Crear ticket de validación\npendiente;

:Notificar a stud book\nsobre validación pendiente;

:Continuar con flujo normal\n(validación pendiente);

stop

@enduml
```

**Resultado:** Validación marcada como pendiente, ticket creado, notificación enviada a stud book.

---

## 6. Diagramas de Flujos de Excepción

### 6.1. Excepción 1: Actor no Autenticado

```plantuml
@startuml UC06_Exc_NoAuth
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 1 — Actor no Autenticado (疾風)

start

:Actor envía request de registro\nsin token o con token expirado;

:SHUGO KAGI valida token;

if (¿Token válido?) then (No)
  :UMA Engine retorna HTTP 401\nAUTHENTICATION_REQUIRED;
  note right
    **RF-UMA-06-065**
    **RNF-UMA-06-029**
  end note
  
  :KIZUSHI loguea intento fallido;
  note right
    **RNF-UMA-06-033**
  end note
  
  stop
else (Sí)
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.2. Excepción 2: Actor sin Permisos de Registro

```plantuml
@startuml UC06_Exc_SinPermisos
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 2 — Sin Permisos de Registro (疾風)

start

:Actor autenticado pero sin permiso\n"uma:nacimiento:register";

:SHUGO TORII evalúa permisos;

if (¿Permisos OK?) then (No)
  :UMA Engine retorna HTTP 403\nINSUFFICIENT_PERMISSIONS;
  note right
    **RF-UMA-06-065**
    **RNF-UMA-06-030**
  end note
  
  :KIZUSHI loguea intento;
  note right
    **RNF-UMA-06-033**
  end note
  
  stop
else (Sí)
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.3. Excepción 3: Información de Nacimiento Inválida

```plantuml
@startuml UC06_Exc_InfoInvalida
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 3 — Información de Nacimiento Inválida (疾風)

start

:Coordinador ingresa información\nde nacimiento;

:UMA Engine valida información;

if (¿Información válida?) then (No)
  :Determinar tipo de error;
  
  switch (Tipo de error)
    case (Fecha futura)
      :Retornar HTTP 400\nFECHA_FUTURA_INVALIDA;
    case (Fecha < 1950)
      :Retornar HTTP 400\nFECHA_ANTIGUA_INVALIDA;
    case (Sexo inválido)
      :Retornar HTTP 400\nSEXO_INVALIDO;
    case (Raza no en catálogo)
      :Retornar HTTP 400\nRAZA_NO_EN_CONTRADO;
    case (Color no en catálogo)
      :Retornar HTTP 400\nCOLOR_NO_EN_CONTRADO;
  endswitch
  
  :KIZUSHI loguea error;
  
  stop
else (Sí)
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.4. Excepción 4: Madre No Encontrada o No Activa

```plantuml
@startuml UC06_Exc_MadreNoEncontrada
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 4 — Madre No Encontrada o No Activa (疾風)

start

:Coordinador selecciona madre;

:UMA Engine valida madre;

if (¿Madre existe?) then (No)
  :Retornar HTTP 404\nMADRE_NO_ENCONTRADA;
  note right
    **RF-UMA-06-066**
  end note
  stop
else (Sí)
  if (¿Madre está activa?) then (No)
    :Retornar HTTP 400\nMADRE_NO_ACTIVA;
    note right
      **RF-UMA-06-010**
    end note
    stop
  else (Sí)
    if (¿Madre tiene identificadores verificados?) then (No)
      :Retornar HTTP 400\nMADRE_SIN_IDENTIFICADORES;
      note right
        **RF-UMA-06-011**
      end note
      stop
    else (Sí)
      :Continuar con flujo principal;
      stop
    endif
  endif
endif

@enduml
```

---

### 6.5. Excepción 5: Padre No Encontrado o No Activo

```plantuml
@startuml UC06_Exc_PadreNoEncontrado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 5 — Padre No Encontrado o No Acto (疾風)

start

:Coordinador selecciona padre;

:UMA Engine valida padre;

if (¿Padre existe?) then (No)
  :Retornar HTTP 404\nPADRE_NO_ENCONTRADO;
  note right
    **RF-UMA-06-066**
  end note
  stop
else (Sí)
  if (¿Padre está activo?) then (No)
    :Retornar HTTP 400\nPADRE_NO_ACTIVO;
    note right
      **RF-UMA-06-013**
    end note
    stop
  else (Sí)
    if (¿Padre tiene identificadores verificados?) then (No)
      :Retornar HTTP 400\nPADRE_SIN_IDENTIFICADORES;
      note right
        **RF-UMA-06-014**
      end note
      stop
    else (Sí)
      :Continuar con flujo principal;
      stop
    endif
  endif
endif

@enduml
```

---

### 6.6. Excepción 6: Incompatibilidad de Razas

```plantuml
@startuml UC06_Exc_RazasIncompatibles
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 6 — Incompatibilidad de Razas (疾風)

start

:UMA Engine valida compatibilidad\nde razas entre madre y padre;

if (¿Razas compatibles?) then (No)
  :Retornar HTTP 400\nRAZAS_INCOMPATIBLES;
  note right
    **RF-UMA-06-015**
    **RF-UMA-06-064**
    **Excepción 6**
  end note
  
  :Mostrar mensaje:\n"Las razas de madre y padre\nno son compatibles para cruza";
  
  :KIZUSHI loguea intento;
  
  stop
else (Sí)
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.7. Excepción 7: Duplicado Detectado por UMA-05

```plantuml
@startuml UC06_Exc_DuplicadoDetectado
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 7 — Duplicado Detectado por UMA-05 (疾風)

start

:UMA Engine solicita detección\nde duplicados a UMA-05;

:UMA-05 analiza datos\nde nacimiento;

if (¿Duplicado detectado?) then (Sí)
  :UMA-05 retorna duplicado\ndetectado;
  
  :UMA Engine bloquea registro;
  note right
    **RF-UMA-06-046**
    **Excepción 7**
  end note
  
  :Retornar HTTP 409\nDUPLICADO_DETECTADO;
  
  :Incluir información del\nnacimiento existente;
  
  :Notificar a coordinador;
  
  :KIZUSHI loguea intento;
  
  stop
else (No)
  :UMA-05 retorna sin duplicados;
  
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.8. Excepción 8: DNA Verification Falla

```plantuml
@startuml UC06_Exc_DNAFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 8 — DNA Verification Falla (疾風)

start

:Veterinario carga resultado\nDNA en sistema;

:UMA Engine valida resultado;

if (¿DNA válido?) then (No)
  :Marcar parentesco como\n"DNA inconsistente";
  note right
    **RF-UMA-06-030**
    **Excepción 8**
  end note
  
  :Alertar a coordinador;
  
  :Crear ticket de revisión;
  
  :Notificar a veterinario;
  
  :KIZUSHI loguea inconsistencia;
  
  :Continuar con flujo\n(parentesco no verificado por DNA);
  
  stop
else (Sí)
  :Marcar parentesco como\n"verificado por DNA";
  
  :Continuar con flujo principal;
  stop
endif

@enduml
```

---

### 6.9. Excepción 9: Stud Book no Disponible

```plantuml
@startuml UC06_Exc_StudBookNoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 9 — Stud Book no Disponible (疾風)

start

:UMA Engine intenta validar\ngenealogía con stud book;

:Stud book retorna error\no timeout > 2000ms;

:Circuit breaker de stud book\nse abre (tras 5 fallos);
note right
  **RNF-UMA-06-018**
end note

:UMA Engine activa fallback\na validación manual;
note right
  **RF-UMA-06-024**
  **UC06.17 (Fallback)**
end note

:Marcar validación como\n"pendiente manual";

:Crear ticket de validación manual;

:Notificar a coordinador;

:UMA Engine loguea fallo;

:Continuar con flujo normal\n(validación pendiente);

stop

@enduml
```

---

### 6.10. Excepción 10: SENASA no Disponible

```plantuml
@startuml UC06_Exc_SENASANoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 10 — SENASA no Disponible (疾風)

start

:UMA Engine intenta notificar\nnacimiento a SENASA;

:SENASA retorna error\no timeout > 2000ms;

:Circuit breaker de SENASA\nse abre (tras 5 fallos);
note right
  **RNF-UMA-06-019**
end note

:UMA Engine activa fallback\na notificación diferida;
note right
  **RF-UMA-06-043**
  **UC06.19 (Notificación Diferida)**
end note

:Crear job para reintentar\nnotificación;

:Bufferizar notificación\nen cola persistente;

:UMA Engine loguea fallo;

:Continuar con flujo normal\n(notificación pendiente);

stop

@enduml
```

---

### 6.11. Excepción 11: KIZUSHI no Disponible

```plantuml
@startuml UC06_Exc_KIZUSHINoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 11 — KIZUSHI no Disponible (疾風)

start

:UMA Engine intenta sellar\ncertificado con KIZUSHI;

:KIZUSHI retorna error\no timeout > 1000ms;

:UMA Engine activa fallback\na certificado temporal;
note right
  **RF-UMA-06-037**
  **UC06.18 (Certificado Temporal)**
end note

:Emitir certificado temporal\ncon validez de 30 días;

:Crear job para reintentar\nemisión permanente;

:Bufferizar evento para\nsellado posterior;

:UMA Engine loguea fallo;

:Continuar con flujo normal\n(certificado temporal);

stop

@enduml
```

---

### 6.12. Excepción 12: SHUGO IAM no Disponible

```plantuml
@startuml UC06_Exc_SHUGONoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 12 — SHUGO IAM no Disponible (疾風)

start

:UMA Engine intenta validar\nautenticación con SHUGO;

:SHUGO retorna error 5xx\no timeout;

:UMA Engine retorna HTTP 503\nSERVICE_UNAVAILABLE;

:UMA Engine incluye header\nRetry-After: 60;

note right
  **RF-UMA-06-068**
  **RNF-UMA-06-013**
end note

stop

@enduml
```

---

### 6.13. Excepción 13: Base de Datos Falla

```plantuml
@startuml UC06_Exc_BDFalla
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 13 — Base de Datos Falla (疾風)

start

:UMA Engine intenta persistir\nregistro en transacción ACID;

:PostgreSQL retorna error\no timeout;

:UMA Engine ejecuta rollback\ncompleto de transacción;
note right
  **RF-UMA-06-028**
  Atomicidad garantizada
end note

:UMA Engine retorna HTTP 500\nINTERNAL_ERROR;

:UMA Engine alerta a SRE team;

:KIZUSHI loguea fallo\nde base de datos;

note right
  Sin side effects:
  - No registro creado
  - No evento emitido
  - No notificación enviada
end note

stop

@enduml
```

---

### 6.14. Excepción 14: UMA-05 no Disponible

```plantuml
@startuml UC06_Exc_UMA05NoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 14 — UMA-05 no Disponible (疾風)

start

:UMA Engine solicita detección\nde duplicados a UMA-05;

:UMA-05 retorna error\no timeout > 1000ms;

:UMA Engine activa fallback\na detección local básica;
note right
  **RF-UMA-06-045**
  Detección local sin ML
end note

:UMA Engine ejecuta detección\nbásica (exact match);

if (¿Duplicado exacto local?) then (Sí)
  :Bloquear registro;
  :Retornar HTTP 409\nDUPLICADO_DETECTADO;
  stop
else (No)
  :Permitir registro con flag\n"sin detección ML";
  :Notificar a SRE team;
  :Continuar con flujo normal;
  stop
endif

@enduml
```

---

### 6.15. Excepción 15: UMA-11 no Disponible

```plantuml
@startuml UC06_Exc_UMA11NoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 15 — UMA-11 no Disponible (疾風)

start

:UMA Engine solicita registro\ngenealógico a UMA-11;

:UMA-11 retorna error\no timeout > 500ms;

:UMA Engine bufferiza solicitud\ngenealógica;

:UMA Engine crea job para\nreintentar registro;

:UMA Engine loguea fallo;

:Continuar con flujo normal\n(genealogía pendiente);

stop

@enduml
```

---

### 6.16. Excepción 16: Laboratorio DNA no Disponible

```plantuml
@startuml UC06_Exc_LabDNANoDisponible
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Excepción 16 — Laboratorio DNA no Disponible (疾風)

start

:Veterinario solicita\nverificación DNA;

:UMA Engine intenta contactar\nlaboratorio DNA;

:Laboratorio DNA retorna error\no no disponible;

:UMA Engine notifica a veterinario\nsobre no disponibilidad;

:Veterinario decide:
  - Continuar sin DNA
  - Reintentar más tarde
  - Usar laboratorio alternativo;

if (¿Continuar sin DNA?) then (Sí)
  :Marcar parentesco como\n"no verificado por DNA";
  :Continuar con flujo normal;
  stop
else (No)
  :Cancelar verificación DNA;
  :Continuar con flujo normal\n(sin DNA);
  stop
endif

@enduml
```

---

### 6.17. Diagrama Consolidado de Excepciones

```plantuml
@startuml UC06_All_Exceptions
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 8

title Diagrama Consolidado de Excepciones — UC06 (疾風)

start

:Coordinador solicita registro\nde nacimiento;

fork
  :Validar autenticación;
fork again
  :Validar permisos;
fork again
  :Validar información;
fork again
  :Validar madre;
fork again
  :Validar padre;
fork again
  :Validar compatibilidad razas;
fork again
  :Detectar duplicados (UMA-05);
fork again
  :Asignar identificadores;
fork again
  :Crear registro;
fork again
  :Registrar genealogía (UMA-11);
fork again
  :Validar con stud book;
fork again
  :Verificar DNA (opcional);
fork again
  :Emitir certificado;
fork again
  :Persistir en BD;
fork again
  :Emitir eventos;
fork again
  :Sellar con PQC;
fork again
  :Notificar stakeholders;
end fork

if (¿Alguna excepción?) then (Sí)

  switch (Tipo de excepción)
    case (1: No autenticado)
      :Retornar 401;
    case (2: Sin permisos)
      :Retornar 403;
    case (3: Info inválida)
      :Retornar 400;
    case (4: Madre no encontrada)
      :Retornar 404;
    case (5: Padre no encontrado)
      :Retornar 404;
    case (6: Razas incompatibles)
      :Retornar 400;
    case (7: Duplicado detectado)
      :Retornar 409;
    case (8: DNA falla)
      :Marcar como no verificado;
    case (9: Stud book no disponible)
      :Fallback a validación manual;
    case (10: SENASA no disponible)
      :Notificación diferida;
    case (11: KIZUSHI no disponible)
      :Certificado temporal;
    case (12: SHUGO no disponible)
      :Retornar 503;
    case (13: BD falla)
      :Rollback → 500;
    case (14: UMA-05 no disponible)
      :Detección local básica;
    case (15: UMA-11 no disponible)
      :Genealogía pendiente;
    case (16: Laboratorio DNA no disponible)
      :Continuar sin DNA;
  endswitch

  stop

else (No)

  :Continuar con flujo principal;
  :Retornar 201 Created;
  stop

endif

@enduml
```

---

## 7. Descripción Detallada de Nodos

### 7.1. Tipos de Nodos

| Tipo | Símbolo UML | Cantidad en UC06 | Descripción |
|------|-------------|------------------|-------------|
| **Initial Node** | ● | 1 | Punto de inicio del flujo |
| **Final Node** | ●⊙ | 1 | Punto de fin exitoso |
| **Flow Final Node** | ⊗ | 16 | Fin de flujos de excepción |
| **Action** | ▭ | ~50 | Actividades atómicas |
| **Decision/Merge** | ◇ | 15+ | Gateways con condiciones |
| **Fork** | ▬ | 4 | Inicio de concurrencia |
| **Join** | ▬ | 4 | Sincronización de concurrencia |
| **Object Flow** | → con objeto | ~25 | Paso de datos |
| **Note** | 📝 | ~30 | Anotaciones y referencias |

### 7.2. Descripción de Actividades Críticas

| ID | Actividad | Swimlane | SLA | RFs Relacionados | RNFs Relacionados |
|----|-----------|----------|-----|------------------|-------------------|
| **A01** | Validar autenticación | SHUGO IAM | < 50ms | RF-029 | RNF-029 |
| **A02** | Validar permisos | SHUGO IAM | < 50ms | RF-030 | RNF-030 |
| **A03** | Validar información | UMA Engine | < 100ms | RF-001 a RF-008 | RNF-031 |
| **A04** | Validar madre | UMA Engine | < 100ms | RF-009 a RF-011 | RNF-031 |
| **A05** | Validar padre | UMA Engine | < 100ms | RF-012 a RF-014 | RNF-031 |
| **A06** | Validar compatibilidad razas | UMA Engine | < 50ms | RF-015 | RNF-031 |
| **A07** | Detectar duplicados | UMA-05 | < 1000ms | RF-045, RF-046 | RNF-010 |
| **A08** | Asignar UELN provisional | UMA Engine | < 50ms | RF-017, RF-019 | RNF-004 |
| **A09** | Asignar código de caso | UMA Engine | < 50ms | RF-018, RF-020 | RNF-004 |
| **A10** | Crear registro | UMA Engine | < 100ms | RF-001 a RF-008 | RNF-008 |
| **A11** | Registrar genealogía | UMA-11 | < 500ms | RF-047, RF-048 | RNF-008 |
| **A12** | Validar con stud book | Stud Books | < 2000ms | RF-021, RF-022 | RNF-004 |
| **A13** | Verificar DNA | Laboratorio DNA | Variable | RF-026 a RF-030 | RNF-004 |
| **A14** | Emitir certificado | UMA Engine | < 1000ms | RF-031 a RF-036 | RNF-006 |
| **A15** | Sellar con PQC | KIZUSHI | < 500ms | RF-035 | RNF-062, RNF-063 |
| **A16** | Crear audit trail | KIZUSHI | < 200ms | RF-049 a RF-053 | RNF-062 |
| **A17** | Emitir eventos | Kafka | < 20ms | RF-054 a RF-062 | RNF-051 |
| **A18** | Notificar stakeholders | NOTIFY | < 500ms | RF-039 a RF-044 | RNF-019 |

### 7.3. Descripción de Decisiones (Gateways)

| ID | Decisión | Condiciones | Salidas | RFs Relacionados |
|----|----------|-------------|---------|------------------|
| **D01** | ¿Token válido? | JWT válido + no expirado | Sí/No | RF-029 |
| **D02** | ¿Permisos OK? | RBAC + ABAC | Sí/No | RF-030 |
| **D03** | ¿Información válida? | Validaciones de formato | Sí/No | RF-001 a RF-008 |
| **D04** | ¿Madre válida? | Existe + Activa + IDs verificados | Sí/No | RF-009 a RF-011 |
| **D05** | ¿Padre válido? | Existe + Activo + IDs verificados | Sí/No | RF-012 a RF-014 |
| **D06** | ¿Razas compatibles? | Catálogo de compatibilidad | Sí/No | RF-015 |
| **D07** | ¿Duplicado detectado? | UMA-05 analysis | Sí/No | RF-045, RF-046 |
| **D08** | ¿Stud book disponible? | Health check + circuit breaker | Sí/No | RF-021 |
| **D09** | ¿Validación exitosa? | Stud book response | Sí/No/Pendiente | RF-021 a RF-025 |
| **D10** | ¿DNA solicitado? | Decisión de veterinario | Sí/No | RF-026 |
| **D11** | ¿DNA válido? | Laboratorio response | Sí/No | RF-029, RF-030 |
| **D12** | ¿KIZUSHI disponible? | Health check | Sí/No | RF-035 |
| **D13** | ¿SENASA disponible? | Health check + circuit breaker | Sí/No | RF-039 |
| **D14** | ¿UMA-05 disponible? | Health check | Sí/No | RF-045 |
| **D15** | ¿UMA-11 disponible? | Health check | Sí/No | RF-047 |

---

## 8. Matriz de Actividades vs. Requisitos

### 8.1. Cobertura de Requisitos Funcionales

| Actividad | RFs Cubiertos | % Cobertura |
|-----------|---------------|-------------|
| **A01 (Auth)** | RF-029 | 1.4% |
| **A02 (Permisos)** | RF-030 | 1.4% |
| **A03 (Info)** | RF-001 a RF-008 | 11.4% |
| **A04 (Madre)** | RF-009 a RF-011 | 4.3% |
| **A05 (Padre)** | RF-012 a RF-014 | 4.3% |
| **A06 (Compatibilidad)** | RF-015 | 1.4% |
| **A07 (Duplicados)** | RF-045, RF-046 | 2.9% |
| **A08 (UELN)** | RF-017, RF-019 | 2.9% |
| **A09 (Código)** | RF-018, RF-020 | 2.9% |
| **A10 (Registro)** | RF-001 a RF-008 | 11.4% |
| **A11 (Genealogía)** | RF-047, RF-048 | 2.9% |
| **A12 (Stud book)** | RF-021 a RF-025 | 7.1% |
| **A13 (DNA)** | RF-026 a RF-030 | 7.1% |
| **A14 (Certificado)** | RF-031 a RF-038 | 11.4% |
| **A15 (Sellado)** | RF-035 | 1.4% |
| **A16 (Audit)** | RF-049 a RF-053 | 7.1% |
| **A17 (Eventos)** | RF-054 a RF-062 | 12.9% |
| **A18 (Notificaciones)** | RF-039 a RF-044 | 8.6% |
| **Flujos Alternativos** | RF-017, RF-024, RF-037, RF-043 | 5.7% |
| **Flujos de Excepción** | RF-063 a RF-070 | 11.4% |
| **TOTAL** | **70 RFs** | **100%** |

### 8.2. Cobertura de Requisitos No Funcionales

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

---

## 9. Consideraciones de Concurrencia y Sincronización

### 9.1. Puntos de Concurrencia (Forks)

| ID | Fork | Actividades Paralelas | Join Condition | RNF Relacionado |
|----|------|----------------------|----------------|-----------------|
| **F01** | Emisión de eventos | NacimientoRegistrado + CertificadoEmitido + GenealogiaValidada + DNAVerificado | Todas completadas | RNF-051 |
| **F02** | Notificaciones | Propietario + Coordinador + SENASA + Stud Books | Todas completadas | RNF-019 |
| **F03** | Validaciones iniciales | Autenticación + Permisos | Ambas completadas | RNF-029, RNF-030 |
| **F04** | Sellado criptográfico | SHA-512 + Ed25519 + ML-DSA-65 + Timestamp | Todas completadas | RNF-062, RNF-063 |

### 9.2. Consideraciones de Transacciones

| Aspecto | Estrategia | Justificación |
|---------|------------|---------------|
| **Registro de nacimiento** | Transacción ACID completa | Consistencia fuerte requerida |
| **Validación con stud book** | Asíncrona con fallback | Performance + resiliencia |
| **Verificación DNA** | Asíncrona (días/semanas) | Tiempo de procesamiento externo |
| **Emisión de certificado** | Síncrona con fallback temporal | Performance + resiliencia |
| **Notificaciones** | Asíncronas best-effort | Performance + resiliencia |
| **Sellado en KIZUSHI** | Asíncrono con buffer + retry | Performance + resiliencia |

### 9.3. Manejo de Race Conditions

**Escenario:** Dos coordinadores intentan registrar el mismo nacimiento simultáneamente.

**Estrategia:**

1. **Database constraint:** `UNIQUE(fecha_nacimiento, madre_id, padre_id, codigo_caso)`
2. **Optimistic locking:** `version` field en registro de nacimiento
3. **Idempotency key:** `Idempotency-Key` header para reintentos seguros

**Resultado:** Solo un registro tiene éxito, el segundo recibe HTTP 409.

---

## 10. Consideraciones de Performance

### 10.1. Tiempos Estimados por Actividad

| Actividad | p50 | p95 | p99 | SLA | Timeout |
|-----------|-----|-----|-----|-----|---------|
| **A01: Validar autenticación** | 10ms | 40ms | 50ms | < 50ms | 500ms |
| **A02: Validar permisos** | 20ms | 45ms | 50ms | < 50ms | 500ms |
| **A03: Validar información** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A04: Validar madre** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A05: Validar padre** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A06: Validar compatibilidad** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A07: Detectar duplicados** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **A08: Asignar UELN** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A09: Asignar código** | 25ms | 45ms | 50ms | < 50ms | 200ms |
| **A10: Crear registro** | 50ms | 90ms | 100ms | < 100ms | 500ms |
| **A11: Registrar genealogía** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A12: Validar con stud book** | 1000ms | 1800ms | 2000ms | < 2000ms | 3000ms |
| **A13: Verificar DNA** | Variable | Variable | Variable | Variable | Variable |
| **A14: Emitir certificado** | 500ms | 900ms | 1000ms | < 1000ms | 2000ms |
| **A15: Sellar con PQC** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **A16: Crear audit trail** | 100ms | 180ms | 200ms | < 200ms | 500ms |
| **A17: Emitir eventos** | 10ms | 18ms | 20ms | < 20ms | 100ms |
| **A18: Notificar stakeholders** | 250ms | 450ms | 500ms | < 500ms | 1000ms |
| **TOTAL (sin DNA)** | 2000ms | 3200ms | 3500ms | < 3500ms | — |
| **TOTAL (con DNA)** | Variable | Variable | Variable | Variable | — |

### 10.2. Optimizaciones de Performance

| Optimización | Actividad Afectada | Impacto | Implementación |
|--------------|-------------------|---------|----------------|
| **Forks paralelos** | A17, A18 | -40% latencia total | Secciones 4.1, 9.1 |
| **Cache de stud books** | A12 | -80% latencia | Redis cache (24h TTL) |
| **Cache de validaciones** | A03, A04, A05 | -50% latencia | Redis cache (1h TTL) |
| **Batch inserts** | A10, A11 | -40% latencia | Múltiples INSERTs en una query |
| **Async notifications** | A18 | No bloquea | NOTIFY event-driven |
| **Async sealing** | A15 | No bloquea | Buffer + retry |
| **Circuit breakers** | A12, A13 | Previene cascading failures | Resilience4j |
| **Fallback graceful** | A12, A13, A15 | No bloquea | Validación manual, certificado temporal |

### 10.3. Bottlenecks Identificados

| Bottleneck | Actividad | Causa | Mitigación | Owner |
|------------|-----------|-------|------------|-------|
| **Validación con stud book** | A12 | API externa lenta | Cache + circuit breaker | Integration Lead |
| **Verificación DNA** | A13 | Proceso externo (días/semanas) | Opcional + async | Integration Lead |
| **Emisión de certificado** | A14 | PQC signing lento | Async sealing + buffer | Crypto Lead |
| **Notificaciones múltiples** | A18 | Múltiples destinos | Batch notifications | Integration Lead |
| **Detección de duplicados** | A07 | ML inference intensivo | GPU + caching | ML Engineer |

---

## 11. Consideraciones Regulatorias, de Compliance y Éticas

### 11.1. Cumplimiento de Estándares Internacionales

| Estándar | Requisito | Implementación en UC06 | Verificación |
|----------|-----------|------------------------|--------------|
| **ISO 11784/11785** | Formato de microchip | Validación en A08 | Unit test |
| **UELN Standard** | Formato de UELN | Validación en A08 | Unit test |
| **SENASA Res. 211/2019** | Notificación de nacimientos | A18 + fallback | Integration test |
| **GDPR Art. 9** | Datos sensibles (DNA) | Cifrado + consentimiento | Privacy audit |
| **GDPR Art. 25** | Privacy by design | ZKP, encryption, audit trail | Privacy audit |
| **GDPR Art. 30** | ROPA | Audit trail inmutable | Compliance audit |
| **Ley 14.346** | Registro de nacimientos | UC06 completo | Legal audit |
| **Ley 25.326** | Protección de datos | Consentimiento + cifrado | Legal audit |
| **ISO 27001 A.12** | Seguridad de operaciones | Audit trail + access control | Internal audit |
| **SOC 2 Type II** | Controles de seguridad | Audit trail + access control | External audit |

### 11.2. Consideraciones Éticas Específicas

| Principio Ético | Implementación | Verificación |
|-----------------|----------------|--------------|
| **Privacy (DNA)** | Cifrado AES-256-GCM, ZKP | Privacy audit |
| **Consent** | Consentimiento explícito para DNA | Consent tracking |
| **Transparency** | Certificado con información completa | UX test |
| **Accountability** | Audit trail inmutable | Compliance audit |
| **Data Minimization** | Solo datos necesarios para registro | Privacy audit |

### 11.3. Audit Trail Regulatorio y Ético

| Evento | Log en KIZUSHI | Retención | Acceso |
|--------|----------------|-----------|--------|
| **Registro de nacimiento** | ✅ Sí | Permanente | Auditores |
| **Validación con stud book** | ✅ Sí | Permanente | Auditores |
| **Verificación DNA** | ✅ Sí | Permanente | Auditores + DPO |
| **Emisión de certificado** | ✅ Sí | Permanente | Auditores |
| **Notificaciones** | ✅ Sí | Permanente | Auditores |
| **Fallbacks activados** | ✅ Sí | Permanente | Auditores + SRE |
| **Excepciones** | ✅ Sí | Permanente | Auditores + Security |

### 11.4. Compliance Checklist

| Requisito | Estado | Verificación |
|-----------|--------|--------------|
| **ISO 11784/11785: Formato de microchip** | ✅ Cumplido | A08 |
| **UELN Standard: Formato de UELN** | ✅ Cumplido | A08 |
| **SENASA Res. 211/2019: Notificación** | ✅ Cumplido | A18 + fallback |
| **GDPR Art. 9: Datos DNA** | ✅ Cumplido | Cifrado + consentimiento |
| **GDPR Art. 25: Privacy by design** | ✅ Cumplido | ZKP + encryption |
| **GDPR Art. 30: ROPA** | ✅ Cumplido | Audit trail |
| **Ley 14.346: Registro de nacimientos** | ✅ Cumplido | UC06 completo |
| **RFC 3126: Long-Term Validation** | ✅ Cumplido | LTV Archive |
| **RFC 3161: Timestamp** | ✅ Cumplido | TSA timestamp |
| **ISO 27001: Gestión de seguridad** | ✅ Cumplido | Security controls |
| **SOC 2 Type II: Controles de seguridad** | ✅ Cumplido | External audit |

---

## 12. Trazabilidad

### 12.1. Trazabilidad hacia Atrás

| Elemento del Diagrama | Origen |
|----------------------|--------|
| **Swimlanes** | `02_Use_Case_Diagram.md` (actores) |
| **Actividades** | `01_Requirements_Specification.md` (sección 5: flujos) |
| **Decisiones** | `03_Business_Rules_Catalog.md` (reglas) |
| **Forks/Joins** | `09_NFR_and_Performance_Targets.md` (SLAs) |
| **Excepciones** | `16_Risk_Register_and_Assumptions.md` (riesgos) |

### 12.2. Trazabilidad hacia Adelante

| Elemento del Diagrama | Destino |
|----------------------|---------|
| **Actividades** | `07_Sequence_Diagram.md` (interacciones) |
| **Decisiones** | `08_Final_Class_Design.md` (lógica) |
| **Excepciones** | `11_UC_Specific_Security_Threats.md` (amenazas) |
| **Performance** | `12_UC_Specific_Performance_Benchmarks.md` (benchmarks) |
| **Todas** | `14_Acceptance_Criteria_BDD.md` (criterios BDD) |

### 12.3. Matriz de Trazabilidad de Actividades

| Actividad | RFs | RNFs | Reglas | APIs | Eventos | Tests |
|-----------|-----|------|--------|------|---------|-------|
| **A01** | RF-029 | RNF-029 | — | SHUGO KAGI | — | UMA-06-T-S-01 |
| **A02** | RF-030 | RNF-030 | — | SHUGO TORII | — | UMA-06-T-S-02 |
| **A03** | RF-001 a RF-008 | RNF-031 | BR-UMA-101 a BR-108 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-01 |
| **A04** | RF-009 a RF-011 | RNF-031 | BR-UMA-109 a BR-111 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-02 |
| **A05** | RF-012 a RF-014 | RNF-031 | BR-UMA-112 a BR-114 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-03 |
| **A06** | RF-015 | RNF-031 | BR-UMA-115 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-04 |
| **A07** | RF-045, RF-046 | RNF-010 | BR-UMA-145, BR-146 | UMA-05 | DuplicadoDetectado | UMA-06-T-I-01 |
| **A08** | RF-017, RF-019 | RNF-004 | BR-UMA-117, BR-119 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-05 |
| **A09** | RF-018, RF-020 | RNF-004 | BR-UMA-118, BR-120 | POST /v1/nacimientos/registrar | — | UMA-06-T-U-06 |
| **A10** | RF-001 a RF-008 | RNF-008 | BR-UMA-101 a BR-108 | PostgreSQL | NacimientoRegistrado | UMA-06-T-I-02 |
| **A11** | RF-047, RF-048 | RNF-008 | BR-UMA-147, BR-148 | UMA-11 | GenealogiaValidada | UMA-06-T-I-03 |
| **A12** | RF-021 a RF-025 | RNF-004 | BR-UMA-121 a BR-125 | Stud Books | GenealogiaValidada | UMA-06-T-I-04 |
| **A13** | RF-026 a RF-030 | RNF-004 | BR-UMA-126 a BR-130 | Laboratorio DNA | DNAVerificado | UMA-06-T-I-05 |
| **A14** | RF-031 a RF-038 | RNF-006 | BR-UMA-131 a BR-138 | POST /v1/nacimientos/{id}/certificado | CertificadoEmitido | UMA-06-T-I-06 |
| **A15** | RF-035 | RNF-062, RNF-063 | BR-UMA-135 | KIZUSHI | EventSealed | UMA-06-T-I-07 |
| **A16** | RF-049 a RF-053 | RNF-062 | BR-UMA-149 a BR-153 | KIZUSHI | — | UMA-06-T-I-08 |
| **A17** | RF-054 a RF-062 | RNF-051 | — | Kafka | Todos | UMA-06-T-I-09 |
| **A18** | RF-039 a RF-044 | RNF-019 | BR-UMA-139 a BR-144 | NOTIFY, SENASA, Stud Books | — | UMA-06-T-I-10 |

---

## 13. ADRs del Diagrama

### 13.1. ADR-AD-UC06-001: Validación Genealógica con Stud Books

- **Estado**: ✅ Accepted
- **Contexto:** La genealogía debe validarse con stud books oficiales para garantizar pureza de raza.
- **Decisión**: Implementar validación automática con stud books cuando sea posible, con fallback a validación manual cuando no lo sea.
- **Consecuencias**:
  - ✅ Validación oficial de genealogía
  - ✅ Cumplimiento de requisitos de stud books
  - ✅ Fallback graceful si stud book no disponible
  - ⚠️ Dependencia de APIs de stud books
  - ⚠️ Heterogeneidad de APIs de stud books
  - ⚠️ Costo de validación manual

### 13.2. ADR-AD-UC06-002: Verificación DNA Opcional

- **Estado**: ✅ Accepted
- **Contexto:** La verificación DNA es costosa y no siempre necesaria.
- **Decisión**: Implementar verificación DNA como opcional pero recomendada, con integración con laboratorios certificados.
- **Consecuencias**:
  - ✅ Verificación científica de parentesco
  - ✅ Opcional para reducir costos
  - ✅ Integración con laboratorios certificados
  - ⚠️ Requiere coordinación con laboratorios
  - ⚠️ Tiempo de procesamiento (días/semanas)
  - ⚠️ Costo por test

### 13.3. ADR-AD-UC06-003: Certificado de Nacimiento con Validez Legal

- **Estado**: ✅ Accepted
- **Contexto:** El certificado de nacimiento debe tener validez legal para trámites oficiales.
- **Decisión**: Implementar certificado con firma PQC + LTV, almacenado en KIZUSHI WORM con validez de 20+ años.
- **Consecuencias**:
  - ✅ Validez legal del certificado
  - ✅ Inmutabilidad del certificado
  - ✅ Validez a largo plazo (20+ años)
  - ⚠️ Complejidad de PQC + LTV
  - ⚠️ Costo de storage WORM
  - ⚠️ Requiere TSA confiable

### 13.4. ADR-AD-UC06-004: Integración Bidireccional con UMA-05

- **Estado**: ✅ Accepted
- **Contexto:** UC06 debe integrarse con UMA-05 para detectar duplicados en nacimientos.
- **Decisión**: Implementar integración bidireccional: UC06 llama a UC05 para detección, UC05 notifica a UC06 de bloqueos.
- **Consecuencias**:
  - ✅ Detección de duplicados en nacimientos
  - ✅ Prevención de registros duplicados
  - ✅ Integridad del sistema
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 13.5. ADR-AD-UC06-005: Integración Bidireccional con UMA-11

- **Estado**: ✅ Accepted
- **Contexto:** UC06 debe integrarse con UMA-11 para gestionar genealogía.
- **Decisión**: Implementar integración bidireccional: UC06 registra genealogía en UC11, UC11 provee consultas genealógicas.
- **Consecuencias**:
  - ✅ Gestión centralizada de genealogía
  - ✅ Consultas genealógicas completas
  - ✅ Integridad de información genealógica
  - ⚠️ Complejidad de integración
  - ⚠️ Dependencias entre UCs
  - ⚠️ Posible latencia adicional

### 13.6. ADR-AD-UC06-006: Fallback Graceful para Stud Books

- **Estado**: ✅ Accepted
- **Contexto:** Las APIs de stud books pueden fallar o no estar disponibles.
- **Decisión**: Implementar fallback graceful: si stud book falla, marcar como "pendiente de validación manual" y crear ticket.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de stud books
  - ✅ Registro no bloqueado
  - ⚠️ Validación diferida
  - ⚠️ Requiere proceso manual
  - ⚠️ Necesita circuit breakers

### 13.7. ADR-AD-UC06-007: Notificación Diferida para SENASA

- **Estado**: ✅ Accepted
- **Contexto:** SENASA API puede fallar o no estar disponible.
- **Decisión**: Implementar notificación diferida: si SENASA falla, crear job para reintentar notificación.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de SENASA
  - ✅ Registro no bloqueado
  - ⚠️ Notificación diferida
  - ⚠️ Requiere job scheduler
  - ⚠️ Necesita circuit breakers

### 13.8. ADR-AD-UC06-008: Certificado Temporal si Permanente Falla

- **Estado**: ✅ Accepted
- **Contexto:** La emisión de certificado permanente puede fallar (KIZUSHI no disponible).
- **Decisión**: Implementar certificado temporal con validez de 30 días si permanente falla, con job para reintentar emisión permanente.
- **Consecuencias**:
  - ✅ Continuidad del servicio
  - ✅ Resiliencia ante fallos de KIZUSHI
  - ✅ Usuario tiene certificado provisional
  - ⚠️ Certificado temporal tiene validez limitada
  - ⚠️ Requiere job de reintento
  - ⚠️ Necesita buffer + DLQ

### 13.9. ADR-AD-UC06-009: Protección Especial para Datos DNA

- **Estado**: ✅ Accepted
- **Contexto:** Los datos DNA son altamente sensibles y requieren protección especial (GDPR Art. 9).
- **Decisión**: Implementar cifrado AES-256-GCM para datos DNA, con acceso restringido y audit trail específico.
- **Consecuencias**:
  - ✅ Protección de datos sensibles
  - ✅ Cumplimiento de GDPR Art. 9
  - ✅ Audit trail específico
  - ⚠️ Complejidad de cifrado
  - ⚠️ Overhead de performance
  - ⚠️ Requiere key management

### 13.10. ADR-AD-UC06-010: UELN Provisional con Conversión a Definitivo

- **Estado**: ✅ Accepted
- **Contexto:** Los nacimientos requieren un identificador único antes de que el stud book asigne UELN definitivo.
- **Decisión**: Implementar UELN provisional con formato estándar (PAÍS-AÑO-SECUENCIA) que se convierte en definitivo tras validación de stud book.
- **Consecuencias**:
  - ✅ Identificación única desde el nacimiento
  - ✅ Compatible con estándar UELN
  - ✅ Fácil conversión a definitivo
  - ⚠️ Requiere coordinación con stud books
  - ⚠️ Posible conflicto si stud book asigna diferente UELN
  - ⚠️ Necesita proceso de conversión

---

## 14. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **RISK-AD-UC06-001** | Stud book API no disponible | 3 | 4 | 12 | Circuit breaker + fallback a validación manual | Integration Lead |
| **RISK-AD-UC06-002** | SENASA API no disponible | 3 | 4 | 12 | Circuit breaker + notificación diferida | Integration Lead |
| **RISK-AD-UC06-003** | Laboratorio DNA no certificado | 2 | 3 | 6 | Verificación de certificaciones | Legal Counsel |
| **RISK-AD-UC06-004** | KIZUSHI no disponible | 2 | 5 | 10 | Buffer + retry + DLQ + certificado temporal | SRE Lead |
| **RISK-AD-UC06-005** | UMA-05 no detecta duplicados | 2 | 5 | 10 | Testing exhaustivo + fallback local | QA Lead |
| **RISK-AD-UC06-006** | UMA-11 no registra genealogía | 2 | 4 | 8 | Testing exhaustivo + retry | QA Lead |
| **RISK-AD-UC06-007** | Padres no están correctamente registrados | 3 | 4 | 12 | Validación exhaustiva de padres | QA Lead |
| **RISK-AD-UC06-008** | Razas incompatibles no detectadas | 2 | 4 | 8 | Catálogo de compatibilidad de razas | Domain Expert |
| **RISK-AD-UC06-009** | Certificado temporal no se convierte en permanente | 2 | 3 | 6 | Job de reintento + alertas | SRE Lead |
| **RISK-AD-UC06-010** | Datos DNA se filtran | 1 | 5 | 5 | Cifrado + access control + audit | Security Lead |

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-06) | Fuente de flujos y requisitos |
| `02_Use_Case_Diagram.md` (UMA-06) | Actores y casos de uso |
| `01_Requirements_Specification.md` (UMA-01/02/03/04) | Validación de padres |
| `01_Requirements_Specification.md` (UMA-05) | Integración bidireccional |
| `01_Requirements_Specification.md` (UMA-11) | Integración bidireccional |
| `04_Initial_Domain_Model.md` (UMA-06) | Entidades y VOs |
| `06_Robustness_Diagram.md` | Boundary-Control-Entity |
| `07_Sequence_Diagram.md` | Interacciones entre objetos |
| `08_Final_Class_Design.md` | Implementación de clases |
| `13_Test_Strategy_and_Acceptance.md` | Tests de actividades |
| `14_Traceability_Matrix.md` | Trazabilidad completa |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `09_Cryptographic_Standards.md` | PQC + LTV en sellado |
| `11_Privacy_Framework.md` | Privacidad en flujos |
| `Security_Threat_Model.md` | Amenazas STRIDE |
| `Compliance_Framework.md` | Marco regulatorio (ISO 11784/11785, UELN, SENASA, Ley 14.346, GDPR Art. 9) |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de diagramas |
| **BPMN 2.0** | OMG | https://www.omg.org/spec/BPMN/ | Procesos de negocio |
| **ISO/IEC/IEEE 29148** | ISO | https://www.iso.org/standard/72083.html | Requirements engineering |
| **RFC 2119** | IETF | https://tools.ietf.org/html/rfc2119 | MUST/SHOULD/MAY |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Microchips de animales |
| **UELN** | WAHO | https://www.waho.org/ | Número de vida universal |
| **Ley 14.346** | Argentina | http://www.sai.gob.ar/ | Bienestar animal |
| **SENASA Res. 211/2019** | SENASA | https://www.argentina.gob.ar/senasa | Identificación equina |
| **GDPR Art. 9** | UE | https://gdpr.eu/article-9 | Special categories of data (DNA) |
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Diagramming** | PlantUML, Lucidchart, draw.io | Creación de diagramas |
| **Simulation** | Simul8, AnyLogic | Simulación de flujos |
| **Validation** | Custom scripts | Trazabilidad automática |
| **Documentation** | Markdown, Git | Versionado |
| **Testing** | Playwright, Cypress | Automated UX testing |
| **Monitoring** | Datadog, Grafana | Métricas de actividades |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-22 | Gastón Ruiz | Creación inicial del Activity Diagram con diagrama principal (~50 pasos, 12+ swimlanes, 4 forks, 15+ decisiones), 5 diagramas de flujos alternativos, 16 diagramas de flujos de excepción, descripción detallada de nodos, matriz de actividades vs. requisitos, consideraciones de concurrencia/performance/regulatorias/éticas, trazabilidad completa, 10 ADRs y 10 riesgos |

---

## 17. Anexos

- **Anexo A:** Diagrama Principal en PlantUML (source code)
- **Anexo B:** Diagramas de Flujos Alternativos (source code)
- **Anexo C:** Diagramas de Flujos de Excepción (source code)
- **Anexo D:** Matriz de Actividades vs. Requisitos (CSV)
- **Anexo E:** Performance Benchmarks por Actividad
- **Anexo F:** Regulatory Compliance Checklist (ISO 11784/11785, UELN, SENASA, Ley 14.346)
- **Anexo G:** Ethics Compliance Checklist (GDPR Art. 9)
- **Anexo H:** Lista de Stud Books Oficiales
- **Anexo I:** Lista de Laboratorios DNA Certificados
- **Anexo J:** Catálogo de Razas Equinas
- **Anexo K:** Catálogo de Compatibilidad de Razas
- **Anexo L:** Formato de UELN Provisional
- **Anexo M:** Formato de Código de Caso
- **Anexo N:** Template de Certificado de Nacimiento
- **Anexo O:** UML 2.5 Specification (https://www.omg.org/spec/UML/)
- **Anexo P:** BPMN 2.0 Specification (https://www.omg.org/spec/BPMN/)
- **Anexo Q:** ISO/IEC/IEEE 29148 (https://www.iso.org/standard/72083.html)
- **Anexo R:** ISO 11784/11785 - Microchips de Animales
- **Anexo S:** UELN Standard (WAHO)
- **Anexo T:** SENASA Resolución 211/2019 - Identificación Equina
- **Anexo U:** Ley 14.346 - Bienestar Animal Argentina
- **Anexo V:** GDPR Art. 9 - Special Categories of Data

---

<div align="center">
<i>馬 — "Caballo" — El flujo de actividades como corazón operativo del registro genealógico en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-06 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el diagrama de actividad del UC UMA-06. Acceso obligatorio para Tech Leads, Business Analysts, UX Designers, QA Leads, Legal Counsel, Compliance Officers y auditores.</i>
</div>