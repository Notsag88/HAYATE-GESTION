# 02_Equine_Lifecycle_State_Model — Modelo de Estados del Ciclo de Vida Equino (UMA)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Modelo de Estados — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Domain Architects, Product Owners, Veterinarios Etólogos y auditores de compliance  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios del Modelo de Estados](#2-principios-del-modelo-de-estados)
- [3. Diagrama de la Máquina de Estados](#3-diagrama-de-la-máquina-de-estados)
- [4. Definición de Estados](#4-definición-de-estados)
- [5. Tabla de Transiciones Válidas](#5-tabla-de-transiciones-válidas)
- [6. Guardas y Condiciones](#6-guardas-y-condiciones)
- [7. Eventos de Transición](#7-eventos-de-transición)
- [8. Casos Especiales](#8-casos-especiales)
- [9. Integración con Otros Motores](#9-integración-con-otros-motores)
- [10. Ejemplos de Implementación](#10-ejemplos-de-implementación)
- [11. Métricas y Monitoreo de Estados](#11-métricas-y-monitoreo-de-estados)
- [12. Consideraciones de Seguridad y Auditoría](#12-consideraciones-de-seguridad-y-auditoría)
- [13. Evolución del Modelo de Estados](#13-evolución-del-modelo-de-estados)
- [14. Referencias Cruzadas](#14-referencias-cruzadas)
- [15. Historial de Cambios](#15-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Equine Lifecycle State Model** define la **máquina de estados completa** que gobierna el ciclo de vida de cada equino en el sistema HAYATE. Establece los **estados posibles**, las **transiciones válidas**, las **guardas (condiciones)** que deben cumplirse, los **eventos** que disparan cambios, y los **casos especiales** (eutanasia, fallecimiento sospechoso, equinos NN).

Este modelo es el **corazón del motor UMA** y sirve como contrato para todos los demás motores que interactúan con el ciclo de vida del equino (VITA, RESCUE, KAIFUKU, MATCH, SHŪTEN, MEMORIA).

### 1.2. Propósito

1. **Definir estados claros** para cada fase del ciclo de vida del equino
2. **Establecer transiciones válidas** con guardas estrictas
3. **Garantizar trazabilidad** de cada cambio de estado
4. **Prevenir transiciones inválidas** (ej: de Fallecido a Activo)
5. **Facilitar integración** con otros motores mediante eventos de dominio
6. **Cumplir regulaciones** (SENASA, FEI, Stud Books)
7. **Habilitar auditoría** con sellado PQC + LTV de cada transición

### 1.3. Alcance

Este modelo cubre:

- ✅ **7 estados principales** del ciclo de vida
- ✅ **15 transiciones válidas** con guardas
- ✅ **Eventos de dominio** emitidos en cada transición
- ✅ **Casos especiales**: eutanasia, fallecimiento sospechoso, NN
- ✅ **Integración** con VITA, RESCUE, KAIFUKU, MATCH, SHŪTEN, MEMORIA
- ✅ **Métricas** de tiempo en cada estado
- ✅ **Auditoría** con firmas PQC + LTV

### 1.4. No Alcance

- ❌ Estados clínicos detallados (→ **VITA**)
- ❌ Estados de rehabilitación específicos (→ **KAIFUKU**)
- ❌ Estados de adopción (→ **MATCH**)
- ❌ Estados de retiro geriátrico (→ **SHŪTEN**)
- ❌ Protocolos de necropsia (→ **MEMORIA**)

---

## 2. Principios del Modelo de Estados

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **SM1** | **Explicit Transitions** | Todas las transiciones son explícitas y validadas | State Machine pattern |
| **SM2** | **Guard Conditions** | Cada transición tiene condiciones que deben cumplirse | Guard functions |
| **SM3** | **Event-Driven** | Las transiciones son disparadas por eventos | Domain Events |
| **SM4** | **Immutable History** | El historial de estados es inmutable | Event Sourcing |
| **SM5** | **Audit Trail** | Cada transición se sella con PQC + LTV | KIZUSHI integration |
| **SM6** | **No Invalid States** | Transiciones inválidas son rechazadas | Validation layer |
| **SM7** | **Final State** | Fallecido es estado terminal | No outgoing transitions |
| **SM8** | **Reversibility Control** | Algunas transiciones son reversibles, otras no | Reversibility flags |
| **SM9** | **Time-Aware** | Se mide tiempo en cada estado | Duration tracking |
| **SM10** | **Multi-Actor** | Diferentes actores pueden disparar transiciones | RBAC + ReBAC |

### 2.2. Comparación: Modelo Tradicional vs. HAYATE

| Aspecto | Tradicional | HAYATE |
|---------|-------------|--------|
| **Estados** | 3-4 básicos | 7 estados detallados |
| **Transiciones** | Implícitas | Explícitas con guardas |
| **Auditoría** | Logs básicos | Event sourcing + PQC + LTV |
| **Reversibilidad** | No documentada | Explicitada por transición |
| **Integración** | Monolítica | Event-driven con otros motores |
| **Casos especiales** | No considerados | Eutanasia, NN, sospechoso |
| **Métricas** | No medidas | Tiempo en estado, transiciones/segundo |

---

## 3. Diagrama de la Máquina de Estados

### 3.1. Diagrama UML Completo

```plantuml
@startuml Equine_Lifecycle_State_Machine
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10
skinparam state {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    ArrowColor #424242
}

title Máquina de Estados del Ciclo de Vida Equino — HAYATE (疾風)

[*] --> NN : "Rescate inicial\n(sin identificación)"

NN --> Activo : "Identificación\ncompletada"
NN --> Fallecido : "Fallecimiento\nantes de identificar"

Activo --> En_Rescate : "Reporte de\nmaltrato/abandono"
Activo --> Retirado : "Evaluación\ngeriátrica"
Activo --> Fallecido : "Fallecimiento\nnatural"

En_Rescate --> En_Rehabilitacion : "Triage completado\nplan de rehab"
En_Rescate --> Fallecido : "Fallecimiento\ndurante rescate"

En_Rehabilitacion --> Activo : "Rehabilitación\ncompletada"
En_Rehabilitacion --> Adoptado : "Adopción\naprobada"
En_Rehabilitacion --> Retirado : "No apto para\nadopción"
En_Rehabilitacion --> Fallecido : "Fallecimiento\ndurante rehab"

Adoptado --> Activo : "Retorno al\nsantuario"
Adoptado --> Fallecido : "Fallecimiento\nen adopción"

Retirado --> Fallecido : "Fallecimiento\nen retiro"

Fallecido --> [*] : "Estado final\n(cierre de ciclo)"

note right of NN
  **Equino No Identificado**
  - Sin microchip/UELN
  - Identidad provisional
  - Regularización en 90 días
end note

note right of Activo
  **Estado Operativo**
  - Identidad completa
  - Puede participar en
  - competiciones, cría, etc.
end note

note right of En_Rescate
  **Operativo de Rescate**
  - Equipo en campo
  - Triage veterinario
  - Cadena de custodia
end note

note right of En_Rehabilitacion
  **Plan de Rehabilitación**
  - Física, conductual, nutricional
  - HGS monitoring
  - QoL assessment
end note

note right of Adoptado
  **En Familia Adoptiva**
  - Período de prueba 30-90 días
  - Seguimiento post-adopción
  - Smart Contract activo
end note

note right of Retirado
  **Retiro del Servicio**
  - Evaluación geriátrica
  - Santuario o particular
  - Sin exigencia física
end note

note right of Fallecido
  **Estado Terminal**
  - Certificado de defunción
  - Necropsia (si aplica)
  - Disposición final
  - Memorial digital
end note

@enduml
```

### 3.2. Diagrama de Transiciones con Guardas

```plantuml
@startuml State_Transitions_with_Guards
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 9

title Transiciones con Guardas — Ciclo de Vida Equino (疾風)

state NN
state Activo
state En_Rescate
state En_Rehabilitacion
state Adoptado
state Retirado
state Fallecido

NN --> Activo : "Identificación completada\n[guard: tieneMicrochip()]"
NN --> Fallecido : "Fallecimiento\n[guard: certificadoVet()]"

Activo --> En_Rescate : "Reporte de maltrato\n[guard: reporteValido()]"
Activo --> Retirado : "Evaluación geriátrica\n[guard: edad > 20 || QoL < 4]"
Activo --> Fallecido : "Fallecimiento natural\n[guard: certificadoDefuncion()]"

En_Rescate --> En_Rehabilitacion : "Triage completado\n[guard: planRehabAprobado()]"
En_Rescate --> Fallecido : "Fallecimiento en rescate\n[guard: certificadoVet()]"

En_Rehabilitacion --> Activo : "Rehab completada\n[guard: aptitudCertificada()]"
En_Rehabilitacion --> Adoptado : "Adopción aprobada\n[guard: adoptanteVerificado()]"
En_Rehabilitacion --> Retirado : "No apto adopción\n[guard: evaluacionGeriátrica()]"
En_Rehabilitacion --> Fallecido : "Fallecimiento en rehab\n[guard: certificadoVet()]"

Adoptado --> Activo : "Retorno al santuario\n[guard: adopcionRevocada()]"
Adoptado --> Fallecido : "Fallecimiento en adopción\n[guard: certificadoVet()]"

Retirado --> Fallecido : "Fallecimiento en retiro\n[guard: certificadoDefuncion()]"

note right of Fallecido
  **Estado Final**
  No hay transiciones
  salientes.
  Solo se puede archivar
  o crear memorial.
end note

@enduml
```

---

## 4. Definición de Estados

### 4.1. Tabla de Estados

| Estado | Código | Descripción | Duración Típica | Actor Responsable | Es Reversible |
|--------|--------|-------------|-----------------|-------------------|---------------|
| **NN** | `NN` | Equino No Identificado (rescate inicial sin microchip/UELN) | 1-90 días | Rescatista | ✅ Sí (→ Activo) |
| **Activo** | `ACTIVO` | Equino identificado y operativo (puede competir, reproducirse, etc.) | Variable (años) | Propietario | ✅ Sí (→ En_Rescate, Retirado) |
| **En Rescate** | `EN_RESCATE` | Operativo de rescate en curso (triage, cadena de custodia) | 1-14 días | Equipo de Rescate | ✅ Sí (→ En_Rehabilitacion) |
| **En Rehabilitación** | `EN_REHABILITACION` | Plan de rehabilitación activa (física, conductual, nutricional) | 30-365 días | Veterinario + Etólogo | ✅ Sí (→ Activo, Adoptado, Retirado) |
| **Adoptado** | `ADOPTADO` | En familia adoptiva con período de prueba y seguimiento | 30-90 días (prueba) + indefinido | Adoptante + Santuario | ✅ Sí (→ Activo si retorna) |
| **Retirado** | `RETIRADO` | Retiro del servicio por edad o condición (santuario o particular) | Indefinido | Propietario/Santuario | ❌ No (solo → Fallecido) |
| **Fallecido** | `FALLECIDO` | Estado terminal (certificado de defunción emitido) | Final | Veterinario + Propietario | ❌ No (estado final) |

### 4.2. Detalle de Cada Estado

#### **NN (Equino No Identificado)**

**Descripción:** Equino rescatado sin identificación previa (sin microchip, UELN, o documentos). Se le asigna una identidad provisional (DID temporal) hasta que se complete la identificación.

**Condiciones de Entrada:**
- Equino rescatado sin microchip verificable
- No hay registro en SENASA, FEI, o Stud Books
- Se asigna DID temporal: `did:hayate:nn:{uuid}`

**Condiciones de Salida:**
- ✅ → **Activo**: Microchip implantado y verificado, UELN asignado
- ✅ → **Fallecido**: Fallecimiento antes de completar identificación

**Datos Obligatorios:**
- Foto de reseña gráfica
- Descripción física (capa, sexo estimado, edad estimada)
- Ubicación del rescate (generalizada por privacidad)
- Equipo de rescate asignado

**Reglas de Negocio:**
- Debe regularizarse en 90 días (BR-UMA-004)
- Si no se regulariza, se escala a autoridades
- No puede participar en competiciones ni adopciones

**Métricas:**
- Tiempo promedio en estado NN: 14 días
- % de NN regularizados en 90 días: target > 90%

---

#### **Activo**

**Descripción:** Equino completamente identificado, con salud estable, apto para actividades normales (competencia, reproducción, trabajo, compañía).

**Condiciones de Entrada:**
- Desde **NN**: Identificación completada (microchip + UELN)
- Desde **En_Rehabilitacion**: Rehabilitación completada con aptitud certificada
- Desde **Adoptado**: Retorno al santuario (adopción revocada)

**Condiciones de Salida:**
- ✅ → **En_Rescate**: Reporte de maltrato/abandono validado
- ✅ → **Retirado**: Evaluación geriátrica (edad > 20 años o QoL < 4)
- ✅ → **Fallecido**: Fallecimiento natural certificado

**Datos Obligatorios:**
- DID definitivo
- Microchip verificado
- UELN registrado
- Propietario activo
- Certificado sanitario vigente

**Reglas de Negocio:**
- Debe tener certificado sanitario renovado anualmente
- Propietario debe pasar verificación KYC/KYB
- Puede participar en competiciones (si tiene aptitud deportiva)
- Puede reproducirse (si tiene derechos reproductivos)

**Métricas:**
- Tiempo promedio en estado Activo: 5-15 años
- % de equinos activos con certificado vigente: target 100%

---

#### **En Rescate**

**Descripción:** Operativo de rescate en curso. El equino está bajo custodia del equipo de rescate, con triage veterinario inicial y cadena de custodia activada.

**Condiciones de Entrada:**
- Desde **Activo**: Reporte de maltrato/abandono validado por HOUSHI
- (No hay otras entradas, ya que NN es el estado inicial de rescate)

**Condiciones de Salida:**
- ✅ → **En_Rehabilitacion**: Triage completado, plan de rehabilitación aprobado
- ✅ → **Fallecido**: Fallecimiento durante operativo de rescate

**Datos Obligatorios:**
- Reporte de rescate con evidencia (fotos, videos, testimonios)
- Triage veterinario inicial (escala de 4 niveles)
- Cadena de custodia iniciada
- Equipo de rescate asignado
- Ubicación segura (cuarentena)

**Reglas de Negocio:**
- Triage debe completarse en < 24 horas
- Cadena de custodia debe mantenerse ininterrumpida
- Evidencia debe sellarse con PQC + LTV
- No se puede mover al equino sin autorización judicial (si hay denuncia)

**Métricas:**
- Tiempo promedio en estado En_Rescate: 3-7 días
- % de rescates con triage en < 24h: target 100%

---

#### **En Rehabilitación**

**Descripción:** Equino bajo plan de rehabilitación activa (física, conductual, nutricional). Monitoreo constante con HGS (Horse Grimace Scale) y QoL assessment.

**Condiciones de Entrada:**
- Desde **En_Rescate**: Triage completado, plan de rehabilitación aprobado

**Condiciones de Salida:**
- ✅ → **Activo**: Rehabilitación completada, aptitud certificada
- ✅ → **Adoptado**: Adopción aprobada (adoptante verificado, matching exitoso)
- ✅ → **Retirado**: No apto para adopción (evaluación geriátrica)
- ✅ → **Fallecido**: Fallecimiento durante rehabilitación

**Datos Obligatorios:**
- Plan de rehabilitación SMART (Specific, Measurable, Achievable, Relevant, Time-bound)
- Evaluaciones HGS semanales
- QoL assessment mensual
- Veterinario responsable asignado
- Etólogo (si es rehabilitación conductual)

**Reglas de Negocio:**
- Plan de rehabilitación debe ser aprobado por veterinario
- HGS debe monitorearse semanalmente
- Si QoL < 4 por > 7 días, se evalúa eutanasia ética
- No se puede adoptar sin aptitud certificada

**Métricas:**
- Tiempo promedio en estado En_Rehabilitacion: 90-180 días
- % de rehabilitaciones exitosas: target > 75%
- % de eutanasias éticas: target < 5%

---

#### **Adoptado**

**Descripción:** Equino en familia adoptiva con período de prueba (30-90 días) y seguimiento post-adopción. Smart Contract de adopción activo.

**Condiciones de Entrada:**
- Desde **En_Rehabilitacion**: Adopción aprobada (adoptante verificado, matching exitoso)

**Condiciones de Salida:**
- ✅ → **Activo**: Adopción revocada (retorno al santuario)
- ✅ → **Fallecido**: Fallecimiento en adopción

**Datos Obligatorios:**
- Contrato de adopción firmado con PQC
- Adoptante verificado (KYC/KYB)
- Período de prueba definido (30/60/90 días)
- Plan de seguimiento post-adopción
- Smart Contract activo (Polygon)

**Reglas de Negocio:**
- Período de prueba mínimo: 30 días
- Seguimiento en días 7, 30, 90, 180, 365
- Si hay reincidencia, adopción se revoca
- Adoptante no puede transferir equino sin autorización

**Métricas:**
- Tiempo promedio en período de prueba: 60 días
- % de adopciones exitosas (sin retorno): target > 90%
- % de reincidencias: target < 5%

---

#### **Retirado**

**Descripción:** Equino retirado del servicio por edad avanzada o condición crónica. Vive en santuario o con propietario particular sin exigencia física.

**Condiciones de Entrada:**
- Desde **Activo**: Evaluación geriátrica (edad > 20 años o QoL < 4)
- Desde **En_Rehabilitacion**: No apto para adopción

**Condiciones de Salida:**
- ✅ → **Fallecido**: Fallecimiento en retiro (estado final)

**Datos Obligatorios:**
- Evaluación geriátrica completa
- Plan de cuidados paliativos (si aplica)
- Ubicación de retiro (santuario o particular)
- Responsable de cuidados asignado

**Reglas de Negocio:**
- No puede participar en competiciones
- No puede reproducirse
- Debe recibir cuidados paliativos si QoL < 6
- Evaluación QoL trimestral

**Métricas:**
- Tiempo promedio en estado Retirado: 2-5 años
- % de equinos retirados con QoL > 6: target > 80%

---

#### **Fallecido**

**Descripción:** Estado terminal. Certificado de defunción emitido, necropsia completada (si aplica), disposición final registrada.

**Condiciones de Entrada:**
- Desde cualquier estado: Fallecimiento certificado por veterinario

**Condiciones de Salida:**
- ❌ **Ninguna** (estado final)

**Datos Obligatorios:**
- Certificado de defunción con firma PQC + LTV
- Causa de muerte (natural, eutanasia, sospechosa)
- Necropsia (si es sospechosa o requerida legalmente)
- Disposición final (entierro, cremación, donación a ciencia)
- Memorial digital (opcional)

**Reglas de Negocio:**
- Certificado debe emitirse en < 48 horas
- Si causa es sospechosa, se notifica a HOUSHI
- Necropsia obligatoria si hay denuncia de maltrato
- Datos se archivan en WORM con retención permanente

**Métricas:**
- Tiempo promedio desde fallecimiento hasta certificado: < 48 horas
- % de necropsias en casos sospechosos: target 100%

---

## 5. Tabla de Transiciones Válidas

### 5.1. Matriz Completa de Transiciones

| # | Estado Origen | Estado Destino | Evento Disparador | Guarda | Actor Autorizado | Reversible |
|---|---------------|----------------|-------------------|--------|------------------|------------|
| 1 | **NN** | **Activo** | `IdentificacionCompletada` | `tieneMicrochip() && tieneUELN()` | Rescatista | ✅ Sí |
| 2 | **NN** | **Fallecido** | `FallecimientoAntesIdentificacion` | `certificadoVet()` | Veterinario | ❌ No |
| 3 | **Activo** | **En_Rescate** | `ReporteMaltratoValidado` | `reporteValido() && cadenaCustodiaIniciada()` | HOUSHI + Rescatista | ✅ Sí |
| 4 | **Activo** | **Retirado** | `EvaluacionGeriátrica` | `edad > 20 \|\| QoL < 4` | Veterinario + Propietario | ❌ No |
| 5 | **Activo** | **Fallecido** | `FallecimientoNatural` | `certificadoDefuncion()` | Veterinario | ❌ No |
| 6 | **En_Rescate** | **En_Rehabilitacion** | `TriageCompletado` | `planRehabAprobado() && cuarentenaSegura()` | Veterinario + Rescatista | ✅ Sí |
| 7 | **En_Rescate** | **Fallecido** | `FallecimientoEnRescate` | `certificadoVet()` | Veterinario | ❌ No |
| 8 | **En_Rehabilitacion** | **Activo** | `RehabCompletada` | `aptitudCertificada() && QoL > 7` | Veterinario | ✅ Sí |
| 9 | **En_Rehabilitacion** | **Adoptado** | `AdopcionAprobada` | `adoptanteVerificado() && matchingExitoso()` | MATCH + Veterinario | ✅ Sí |
| 10 | **En_Rehabilitacion** | **Retirado** | `NoAptoAdopcion` | `evaluacionGeriátrica() && QoL < 6` | Veterinario + Etólogo | ❌ No |
| 11 | **En_Rehabilitacion** | **Fallecido** | `FallecimientoEnRehab` | `certificadoVet()` | Veterinario | ❌ No |
| 12 | **Adoptado** | **Activo** | `AdopcionRevocada` | `reincidenciaDetectada() \|\| adoptanteSolicitaRetorno()` | MATCH + Santuario | ✅ Sí |
| 13 | **Adoptado** | **Fallecido** | `FallecimientoEnAdopcion` | `certificadoDefuncion()` | Veterinario + Adoptante | ❌ No |
| 14 | **Retirado** | **Fallecido** | `FallecimientoEnRetiro` | `certificadoDefuncion()` | Veterinario + Propietario | ❌ No |

### 5.2. Transiciones Inválidas (Rechazadas)

| Estado Origen | Estado Destino | Razón de Rechazo |
|---------------|----------------|------------------|
| **Fallecido** | Cualquier otro | Estado final, no hay transiciones salientes |
| **NN** | **Adoptado** | No se puede adoptar sin identificación completa |
| **NN** | **Retirado** | No se puede retirar sin historial de vida |
| **Activo** | **Adoptado** | Debe pasar por rehabilitación primero (si viene de rescate) |
| **Retirado** | **Activo** | No se puede "des-retirar" un equino |
| **Retirado** | **Adoptado** | Equinos retirados no son candidatos a adopción |
| **Adoptado** | **Retirado** | Si retorna, va a Activo, no a Retirado |

---

## 6. Guardas y Condiciones

### 6.1. Funciones de Guarda

```typescript
// guards.ts
class StateGuards {
  // Guarda para NN → Activo
  public static tieneMicrochip(equino: Equino): boolean {
    return equino.identificadores.some(
      id => id.tipo === TipoIdentificador.Microchip && id.verificado
    );
  }
  
  public static tieneUELN(equino: Equino): boolean {
    return equino.identificadores.some(
      id => id.tipo === TipoIdentificador.UELN && id.verificado
    );
  }
  
  // Guarda para Activo → En_Rescate
  public static reporteValido(reporte: ReporteMaltrato): boolean {
    return (
      reporte.evidencia.length >= 2 &&
      reporte.testimonios.length >= 1 &&
      reporte.firmaPQCValida() &&
      reporte.cadenaCustodiaIniciada()
    );
  }
  
  // Guarda para Activo → Retirado
  public static evaluacionGeriátrica(equino: Equino): boolean {
    const edad = equino.calcularEdad();
    const qol = equino.obtenerQoLScore();
    return edad > 20 || qol < 4;
  }
  
  // Guarda para En_Rescate → En_Rehabilitacion
  public static planRehabAprobado(plan: PlanRehabilitacion): boolean {
    return (
      plan.objetivos.length >= 3 &&
      plan.duracionEstimada > 0 &&
      plan.veterinarioResponsable !== null &&
      plan.aprobadoPorComite()
    );
  }
  
  // Guarda para En_Rehabilitacion → Activo
  public static aptitudCertificada(certificado: CertificadoAptitud): boolean {
    return (
      certificado.firmaPQCValida() &&
      certificado.veterinarioFirmante !== null &&
      certificado.fechaEmision > Date.now() - 30 * 24 * 60 * 60 * 1000 // 30 días
    );
  }
  
  // Guarda para En_Rehabilitacion → Adoptado
  public static adoptanteVerificado(adoptante: Adoptante): boolean {
    return (
      adoptante.kycCompletado() &&
      adoptante.instalacionesAptas() &&
      adoptante.experienciaPrevia !== null &&
      adoptante.entrevistaAprobada()
    );
  }
  
  // Guarda para cualquier estado → Fallecido
  public static certificadoVet(certificado: CertificadoDefuncion): boolean {
    return (
      certificado.veterinarioFirmante !== null &&
      certificado.firmaPQCValida() &&
      certificado.causaMuerte !== null &&
      certificado.fechaEmision > Date.now() - 48 * 60 * 60 * 1000 // 48 horas
    );
  }
}
```

### 6.2. Validación de Transiciones

```typescript
// state-machine.ts
class EquinoStateMachine {
  private static readonly TRANSITIONS = {
    [EstadoVital.NN]: {
      [EstadoVital.Activo]: StateGuards.tieneMicrochip,
      [EstadoVital.Fallecido]: StateGuards.certificadoVet
    },
    [EstadoVital.Activo]: {
      [EstadoVital.En_Rescate]: StateGuards.reporteValido,
      [EstadoVital.Retirado]: StateGuards.evaluacionGeriátrica,
      [EstadoVital.Fallecido]: StateGuards.certificadoVet
    },
    [EstadoVital.En_Rescate]: {
      [EstadoVital.En_Rehabilitacion]: StateGuards.planRehabAprobado,
      [EstadoVital.Fallecido]: StateGuards.certificadoVet
    },
    [EstadoVital.En_Rehabilitacion]: {
      [EstadoVital.Activo]: StateGuards.aptitudCertificada,
      [EstadoVital.Adoptado]: StateGuards.adoptanteVerificado,
      [EstadoVital.Retirado]: StateGuards.evaluacionGeriátrica,
      [EstadoVital.Fallecido]: StateGuards.certificadoVet
    },
    [EstadoVital.Adoptado]: {
      [EstadoVital.Activo]: StateGuards.adopcionRevocada,
      [EstadoVital.Fallecido]: StateGuards.certificadoVet
    },
    [EstadoVital.Retirado]: {
      [EstadoVital.Fallecido]: StateGuards.certificadoVet
    },
    [EstadoVital.Fallecido]: {} // No outgoing transitions
  };
  
  public static puedeTransicionar(
    estadoActual: EstadoVital,
    nuevoEstado: EstadoVital,
    contexto: TransicionContext
  ): Result<boolean, Error> {
    const transicionesValidas = EquinoStateMachine.TRANSITIONS[estadoActual];
    
    if (!transicionesValidas || !(nuevoEstado in transicionesValidas)) {
      return Result.fail(
        new TransicionInvalidaError(estadoActual, nuevoEstado)
      );
    }
    
    const guarda = transicionesValidas[nuevoEstado];
    const guardaCumplida = guarda(contexto);
    
    if (!guardaCumplida) {
      return Result.fail(
        new GuardaNoCumplidaError(estadoActual, nuevoEstado)
      );
    }
    
    return Result.ok(true);
  }
}
```

---

## 7. Eventos de Transición

### 7.1. Catálogo de Eventos

| Evento | Estado Origen | Estado Destino | Payload | Consumidores |
|--------|---------------|----------------|---------|--------------|
| **IdentificacionCompletada** | NN | Activo | `{equinoDID, microchip, ueln, actorDID}` | KIZUSHI, NOTIFY, OMOTE |
| **FallecimientoAntesIdentificacion** | NN | Fallecido | `{equinoDID, certificado, actorDID}` | KIZUSHI, MEMORIA, HOUSHI |
| **ReporteMaltratoValidado** | Activo | En_Rescate | `{equinoDID, reporteId, evidencia, actorDID}` | KIZUSHI, RESCUE, HOUSHI, NOTIFY |
| **EvaluacionGeriátrica** | Activo | Retirado | `{equinoDID, evaluacion, QoL, actorDID}` | KIZUSHI, SHŪTEN, NOTIFY |
| **FallecimientoNatural** | Activo | Fallecido | `{equinoDID, certificado, causa, actorDID}` | KIZUSHI, MEMORIA, NOTIFY |
| **TriageCompletado** | En_Rescate | En_Rehabilitacion | `{equinoDID, planRehab, veterinario, actorDID}` | KIZUSHI, KAIFUKU, NOTIFY |
| **FallecimientoEnRescate** | En_Rescate | Fallecido | `{equinoDID, certificado, actorDID}` | KIZUSHI, MEMORIA, HOUSHI |
| **RehabCompletada** | En_Rehabilitacion | Activo | `{equinoDID, certificadoAptitud, actorDID}` | KIZUSHI, MATCH, NOTIFY |
| **AdopcionAprobada** | En_Rehabilitacion | Adoptado | `{equinoDID, adoptanteId, contrato, actorDID}` | KIZUSHI, MATCH, OMOTE, NOTIFY |
| **NoAptoAdopcion** | En_Rehabilitacion | Retirado | `{equinoDID, evaluacion, actorDID}` | KIZUSHI, SHŪTEN, NOTIFY |
| **FallecimientoEnRehab** | En_Rehabilitacion | Fallecido | `{equinoDID, certificado, actorDID}` | KIZUSHI, MEMORIA, NOTIFY |
| **AdopcionRevocada** | Adoptado | Activo | `{equinoDID, razon, actorDID}` | KIZUSHI, MATCH, NOTIFY |
| **FallecimientoEnAdopcion** | Adoptado | Fallecido | `{equinoDID, certificado, actorDID}` | KIZUSHI, MEMORIA, NOTIFY |
| **FallecimientoEnRetiro** | Retirado | Fallecido | `{equinoDID, certificado, actorDID}` | KIZUSHI, MEMORIA, NOTIFY |

### 7.2. Estructura de Evento

```typescript
// domain-events.ts
class EstadoVitalCambiado implements DomainEvent {
  public readonly eventId: string;
  public readonly timestamp: Date;
  public readonly equinoDID: DID;
  public readonly estadoAnterior: EstadoVital;
  public readonly estadoNuevo: EstadoVital;
  public readonly razon: string;
  public readonly actorDID: DID;
  public readonly metadata: Record<string, any>;
  public readonly firmaPQC: FirmaHibrida;
  
  constructor(props: EstadoVitalCambiadoProps) {
    this.eventId = uuidv4();
    this.timestamp = new Date();
    this.equinoDID = props.equinoDID;
    this.estadoAnterior = props.estadoAnterior;
    this.estadoNuevo = props.estadoNuevo;
    this.razon = props.razon;
    this.actorDID = props.actorDID;
    this.metadata = props.metadata || {};
    this.firmaPQC = props.firmaPQC;
  }
  
  public toCloudEvent(): CloudEvent {
    return {
      specversion: '1.0',
      type: 'com.hayate.uma.estado-vital.cambiado',
      source: `/equinos/${this.equinoDID.toString()}`,
      id: this.eventId,
      time: this.timestamp.toISOString(),
      data: {
        equinoDID: this.equinoDID.toString(),
        estadoAnterior: this.estadoAnterior,
        estadoNuevo: this.estadoNuevo,
        razon: this.razon,
        actorDID: this.actorDID.toString(),
        metadata: this.metadata
      },
      datacontenttype: 'application/json',
      hayate: {
        epic: 'UMA',
        motor: 'UMA',
        firmaPQC: this.firmaPQC,
        ltvEnabled: true
      }
    };
  }
}
```

---

## 8. Casos Especiales

### 8.1. Eutanasia Ética

**Descripción:** Cuando el QoL del equino es irreversiblemente bajo (< 4 por > 7 días), se evalúa eutanasia ética como acto de compasión.

**Flujo:**

```plantuml
@startuml Euthanasia_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Eutanasia Ética — HAYATE (疾風)

start

:QoL menor a 4 por mas de 7 dias;

:Veterinario propone\neutanasia;

:AI Ethics Board\nrevisa propuesta;
note right
  **Requisitos:**
  - 2 veterinarios independientes
  - QoL assessment documentado
  - Alternativas agotadas
  - Consentimiento informado
end note

if (¿Aprobada?) then (Sí)
    :Tutor/Propietario\nconsiente (ZKP proof);
    
    :Documentación legal\n(PQC + LTV);
    
    :Procedimiento\neutanasia;
    
    :Certificado defunción\nemitido;
    
    :Estado -> Fallecido;
    
    :Memorial digital\n(opcional);
    
    stop
else (No)
    :Plan paliativo\nalternativo;
    
    :Re-evaluación\nen 7 días;
    
    stop
endif

@enduml
```

**Guardas Específicas:**

```typescript
class EuthanasiaGuards {
  public static qolIrreversiblementeBajo(equino: Equino): boolean {
    const qolHistory = equino.obtenerHistorialQoL(30); // últimos 30 días
    const diasBajoUmbral = qolHistory.filter(q => q.score < 4).length;
    return diasBajoUmbral >= 7;
  }
  
  public static alternativasAgotadas(equino: Equino): boolean {
    return (
      equino.tratamientosIntentados.length >= 3 &&
      equino.evaluacionEspecialistas.length >= 2
    );
  }
  
  public static consentimientoInformado(consentimiento: Consentimiento): boolean {
    return (
      consentimiento.otorgado &&
      consentimiento.zkpProofValido() &&
      consentimiento.fechaOtorgamiento > Date.now() - 24 * 60 * 60 * 1000 // 24 horas
    );
  }
}
```

### 8.2. Fallecimiento Sospechoso

**Descripción:** Cuando la causa de muerte es sospechosa (maltrato, envenenamiento, negligencia), se activa protocolo legal con HOUSHI.

**Flujo:**

1. Veterinario detecta causa sospechosa
2. Se notifica a HOUSHI inmediatamente
3. Se activa Legal Hold sobre todos los datos del equino
4. Necropsia forense obligatoria
5. Cadena de custodia de evidencia
6. Estado → Fallecido (pero con flag `sospechoso = true`)
7. HOUSHI investiga y determina responsabilidades

**Datos Adicionales:**

```typescript
interface FallecimientoSospechoso {
  equinoDID: DID;
  causaSospechosa: string;
  veterinarioReportante: DID;
  evidencia: DocumentoEquino[];
  necropsiaForense: NecropsiaForense;
  legalHoldActivado: boolean;
  notificadoHOUSHI: boolean;
  timestamp: Date;
}
```

### 8.3. Equino NN con Identificación Parcial

**Descripción:** Equino rescatado con algún identificador (ej: microchip pero no UELN, o viceversa).

**Flujo:**

1. Se registra como NN con identificadores parciales
2. Se intenta completar identificación en 30 días
3. Si se completa → Activo
4. Si no se completa → Se escala a autoridades (SENASA)
5. En casos excepcionales, se puede adoptar con identidad parcial (con consentimiento explícito)

**Regla Especial:**

```typescript
class NNRules {
  public static puedeAdoptarseConIdentificacionParcial(equino: Equino): boolean {
    // Solo si tiene al menos microchip verificado
    const tieneMicrochip = equino.identificadores.some(
      id => id.tipo === TipoIdentificador.Microchip && id.verificado
    );
    
    // Y consentimiento explícito del adoptante
    const consentimientoAdoptante = equino.obtenerConsentimientoAdoptante();
    
    return tieneMicrochip && consentimientoAdoptante?.otorgado;
  }
}
```

---

## 9. Integración con Otros Motores

### 9.1. Matriz de Integración

| Motor | Interacción con Estados | Eventos Recibidos | Eventos Emitidos |
|-------|------------------------|-------------------|------------------|
| **VITA** | Consulta estado para historia clínica | `EstadoVitalCambiado` | `CertificadoSanitarioEmitido` (valida Activo) |
| **RESCUE** | Crea estado En_Rescate | — | `ReporteMaltratoValidado` (dispara Activo → En_Rescate) |
| **KAIFUKU** | Gestiona estado En_Rehabilitacion | `TriageCompletado` | `RehabCompletada`, `NoAptoAdopcion` |
| **MATCH** | Gestiona estado Adoptado | `AdopcionAprobada` | `AdopcionRevocada` |
| **SHŪTEN** | Gestiona estado Retirado | `EvaluacionGeriátrica` | — |
| **MEMORIA** | Gestiona estado Fallecido | `Fallecimiento*` | `CertificadoDefuncionEmitido` |
| **KIZUSHI** | Sella todas las transiciones | Todos los eventos | `EventoSellado` (confirmación) |
| **HITO** | Valida actores en transiciones | `EstadoVitalCambiado` | `ActorVerificado` (guarda) |
| **HOUSHI** | Legal Hold en fallecimientos sospechosos | `FallecimientoSospechoso` | `LegalHoldActivado` |
| **OMOTE** | Publica estado (sanitizado) | `EstadoVitalCambiado` | — |
| **NOTIFY** | Notifica cambios de estado | `EstadoVitalCambiado` | `NotificacionEnviada` |

### 9.2. Ejemplo de Integración: RESCUE → UMA

```typescript
// rescue-uma-integration.ts
class RescueUMAIntegration {
  public async completarRescate(
    equinoDID: DID,
    triage: TriageVeterinario,
    actorDID: DID
  ): Promise<Result<void, Error>> {
    // 1. Validar que equino está en estado En_Rescate
    const equino = await umaRepository.findByDID(equinoDID);
    if (equino.estadoVital !== EstadoVital.En_Rescate) {
      return Result.fail(
        new EstadoInvalidoParaRescateError(equino.estadoVital)
      );
    }
    
    // 2. Validar triage completado
    if (!triage.completado) {
      return Result.fail(new TriageNoCompletadoError());
    }
    
    // 3. Crear plan de rehabilitación
    const planRehab = await kaifukuService.crearPlan(equinoDID, triage);
    
    // 4. Disparar transición En_Rescate → En_Rehabilitacion
    const result = await umaService.cambiarEstadoVital(
      equinoDID,
      EstadoVital.En_Rehabilitacion,
      'Triage completado, plan de rehabilitación iniciado',
      actorDID,
      { planRehabId: planRehab.id }
    );
    
    if (result.isFailure) {
      return Result.fail(result.error);
    }
    
    // 5. Publicar evento
    await eventPublisher.publish(new TriageCompletado({
      equinoDID,
      planRehab,
      veterinario: triage.veterinarioDID,
      actorDID,
      timestamp: new Date()
    }));
    
    return Result.ok(undefined);
  }
}
```

---

## 10. Ejemplos de Implementación

### 10.1. Transición Completa: NN → Activo → En_Rescate → En_Rehabilitacion → Adoptado

```typescript
// lifecycle-example.ts
async function ejemploCicloVidaCompleto(): Promise<void> {
  // 1. Rescate inicial (NN)
  const equinoNN = await umaService.crearEquinoNN({
    descripcion: 'Caballo marrón, aproximadamente 5 años',
    ubicacionRescate: 'Ruta 5, km 120 (generalizada)',
    equipoRescate: 'rescate-team-alpha',
    actorDID: 'did:hayate:rescatista-123'
  });
  
  console.log(`Equino creado en estado: ${equinoNN.estadoVital}`); // NN
  
  // 2. Identificación completada (NN → Activo)
  const microchip = await implantarMicrochip(equinoNN.did, '012345678901234');
  const ueln = await registrarUELN(equinoNN.did, 'ARG001234567890');
  
  await umaService.cambiarEstadoVital(
    equinoNN.did,
    EstadoVital.Activo,
    'Identificación completada: microchip y UELN verificados',
    'did:hayate:veterinario-456',
    { microchip, ueln }
  );
  
  console.log(`Equino transicionado a: ${EstadoVital.Activo}`);
  
  // 3. Reporte de maltrato (Activo → En_Rescate)
  const reporte = await houshiService.radicalDenuncia({
    equinoDID: equinoNN.did,
    evidencia: ['foto1.jpg', 'foto2.jpg', 'testimonio.pdf'],
    denunciante: 'did:hayate:denunciante-789', // Anónimo con ZKP
    actorDID: 'did:hayate:denunciante-789'
  });
  
  await umaService.cambiarEstadoVital(
    equinoNN.did,
    EstadoVital.En_Rescate,
    'Reporte de maltrato validado, operativo de rescate iniciado',
    'did:hayate:rescatista-123',
    { reporteId: reporte.id }
  );
  
  console.log(`Equino transicionado a: ${EstadoVital.En_Rescate}`);
  
  // 4. Triage completado (En_Rescate → En_Rehabilitacion)
  const triage = await vitaService.ejecutarTriage(equinoNN.did, {
    nivel: 3, // Severo
    lesiones: ['desnutrición', 'heridas en lomo'],
    veterinario: 'did:hayate:veterinario-456'
  });
  
  const planRehab = await kaifukuService.crearPlan({
    equinoDID: equinoNN.did,
    objetivos: ['recuperar peso', 'sanar heridas', 'rehabilitación conductual'],
    duracionEstimada: 180, // días
    veterinarioResponsable: 'did:hayate:veterinario-456'
  });
  
  await umaService.cambiarEstadoVital(
    equinoNN.did,
    EstadoVital.En_Rehabilitacion,
    'Triage completado, plan de rehabilitación aprobado',
    'did:hayate:veterinario-456',
    { planRehabId: planRehab.id }
  );
  
  console.log(`Equino transicionado a: ${EstadoVital.En_Rehabilitacion}`);
  
  // 5. Rehabilitación completada + Adopción (En_Rehabilitacion → Adoptado)
  await kaifukuService.completarRehabilitacion(equinoNN.did, {
    objetivosCumplidos: true,
    qolFinal: 8.5,
    aptitudCertificada: true
  });
  
  const adoptante = await hitoService.verificarAdoptante('did:hayate:adoptante-321');
  const matching = await matchService.ejecutarMatching(equinoNN.did, adoptante.id);
  
  if (matching.compatible) {
    const contrato = await matchService.firmarContratoAdopcion({
      equinoDID: equinoNN.did,
      adoptanteDID: adoptante.id,
      periodoPrueba: 90, // días
      actorDID: adoptante.id
    });
    
    await umaService.cambiarEstadoVital(
      equinoNN.did,
      EstadoVital.Adoptado,
      'Adopción aprobada, contrato firmado con PQC',
      adoptante.id,
      { contratoId: contrato.id, periodoPrueba: 90 }
    );
    
    console.log(`Equino transicionado a: ${EstadoVital.Adoptado}`);
  }
}
```

### 10.2. Consulta de Historial de Estados

```typescript
// state-history-query.ts
async function consultarHistorialEstados(equinoDID: DID): Promise<EstadoHistory[]> {
  // Consultar eventos de cambio de estado en KIZUSHI
  const eventos = await kizushiService.consultarEventos({
    equinoDID,
    tipoEvento: 'EstadoVitalCambiado',
    orden: 'asc'
  });
  
  return eventos.map(evento => ({
    estado: evento.data.estadoNuevo,
    fecha: evento.timestamp,
    razon: evento.data.razon,
    actor: evento.data.actorDID,
    firmaPQC: evento.data.firmaPQC,
    metadata: evento.data.metadata
  }));
}

// Ejemplo de uso
const historial = await consultarHistorialEstados(equinoDID);
console.log(historial);
// [
//   { estado: 'NN', fecha: '2026-12-01', razon: 'Rescate inicial', actor: 'did:hayate:rescatista-123' },
//   { estado: 'Activo', fecha: '2026-12-05', razon: 'Identificación completada', actor: 'did:hayate:veterinario-456' },
//   { estado: 'En_Rescate', fecha: '2027-03-15', razon: 'Reporte de maltrato', actor: 'did:hayate:rescatista-789' },
//   { estado: 'En_Rehabilitacion', fecha: '2027-03-20', razon: 'Triage completado', actor: 'did:hayate:veterinario-456' },
//   { estado: 'Adoptado', fecha: '2027-09-10', razon: 'Adopción aprobada', actor: 'did:hayate:adoptante-321' }
// ]
```

---

## 11. Métricas y Monitoreo de Estados

### 11.1. KPIs de Estados

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Tiempo promedio en NN** | < 14 días | Average(duration) | Mensual |
| **% NN regularizados en 90 días** | > 90% | Count(regularizados) / Count(NN) | Mensual |
| **Tiempo promedio en En_Rescate** | < 7 días | Average(duration) | Mensual |
| **% rescates con triage en < 24h** | 100% | Count(triage < 24h) / Count(rescates) | Mensual |
| **Tiempo promedio en En_Rehabilitacion** | 90-180 días | Average(duration) | Trimestral |
| **% rehabilitaciones exitosas** | > 75% | Count(→ Activo/Adoptado) / Count(En_Rehabilitacion) | Trimestral |
| **Tiempo promedio en Adoptado (período prueba)** | 60 días | Average(duration hasta Activo o consolidado) | Trimestral |
| **% adopciones exitosas (sin retorno)** | > 90% | Count(sin retorno) / Count(Adoptado) | Trimestral |
| **% eutanasias éticas** | < 5% | Count(eutanasias) / Count(Fallecido) | Trimestral |
| **Tiempo desde fallecimiento hasta certificado** | < 48 horas | Average(duration) | Mensual |

### 11.2. Dashboard de Estados

```typescript
// state-dashboard.ts
interface StateDashboard {
  totalEquinos: number;
  distribucionPorEstado: {
    [EstadoVital.NN]: number;
    [EstadoVital.Activo]: number;
    [EstadoVital.En_Rescate]: number;
    [EstadoVital.En_Rehabilitacion]: number;
    [EstadoVital.Adoptado]: number;
    [EstadoVital.Retirado]: number;
    [EstadoVital.Fallecido]: number;
  };
  transicionesUltimoMes: number;
  tiempoPromedioPorEstado: {
    [EstadoVital.NN]: number; // días
    [EstadoVital.En_Rescate]: number;
    [EstadoVital.En_Rehabilitacion]: number;
    [EstadoVital.Adoptado]: number;
  };
  alertas: {
    nnSinRegularizar90Dias: number;
    rescatesSinTriage24h: number;
    rehabilitacionesSinEvaluacion30Dias: number;
    adopcionesSinSeguimiento7Dias: number;
  };
  lastUpdated: Date;
}

// API endpoint
@Get('/dashboard/estados')
async function getStateDashboard(): Promise<StateDashboard> {
  const totalEquinos = await umaRepository.count();
  const distribucion = await umaRepository.countByEstado();
  const transiciones = await kizushiService.countTransicionesUltimoMes();
  const tiemposPromedio = await umaRepository.calcularTiemposPromedio();
  const alertas = await umaRepository.calcularAlertas();
  
  return {
    totalEquinos,
    distribucionPorEstado: distribucion,
    transicionesUltimoMes: transiciones,
    tiempoPromedioPorEstado: tiemposPromedio,
    alertas,
    lastUpdated: new Date()
  };
}
```

---

## 12. Consideraciones de Seguridad y Auditoría

### 12.1. Sellado de Transiciones

Cada transición de estado se sella en **KIZUSHI** con:

1. **Hash SHA-512** del evento completo
2. **Firma híbrida PQC** (Ed25519 + ML-DSA-65)
3. **Timestamp RFC 3161** de TSA confiable
4. **LTV Archive** para validez 20+ años
5. **WORM Storage** para inmutabilidad

```typescript
// audit-sealing.ts
async function sellarTransicion(evento: EstadoVitalCambiado): Promise<void> {
  // 1. Calcular hash del evento
  const hash = await calcularSHA512(JSON.stringify(evento));
  
  // 2. Firmar con PQC híbrido
  const firma = await firmarConPQC({
    clasica: await firmarEd25519(hash),
    pqc: await firmarMLDSA65(hash)
  });
  
  // 3. Obtener timestamp de TSA
  const timestamp = await tsaClient.timestamp(hash);
  
  // 4. Crear LTV Archive
  const ltvArchive = await ltvService.crearArchive({
    documentHash: hash,
    signature: firma,
    timestamp
  });
  
  // 5. Almacenar en WORM
  await kizushiService.store({
    eventType: 'EstadoVitalCambiado',
    eventData: evento,
    hash,
    firma,
    timestamp,
    ltvArchiveRef: ltvArchive.id
  });
}
```

### 12.2. Detección de Anomalías

**Patrones sospechosos:**

| Patrón | Descripción | Acción |
|--------|-------------|--------|
| **Transiciones rápidas** | Múltiples cambios en < 24h | Alerta a supervisor |
| **Transiciones fuera de horario** | Cambios a las 3 AM | Alerta a seguridad |
| **Actor no autorizado** | Usuario sin permisos | Bloqueo + investigación |
| **Guarda bypassed** | Transición sin guarda válida | Rechazo + alerta |
| **Firma PQC inválida** | Evento sin firma o firma incorrecta | Rechazo + alerta crítica |

```typescript
// anomaly-detection.ts
class StateAnomalyDetector {
  public async detectarAnomalias(evento: EstadoVitalCambiado): Promise<Anomalia[]> {
    const anomalias: Anomalia[] = [];
    
    // 1. Detectar transiciones rápidas
    const eventosRecientes = await kizushiService.consultarEventosRecientes(
      evento.equinoDID,
      24 * 60 * 60 * 1000 // 24 horas
    );
    
    if (eventosRecientes.length > 3) {
      anomalias.push({
        tipo: 'TRANSICIONES_RAPIDAS',
        severidad: 'ALTA',
        descripcion: `${eventosRecientes.length} transiciones en 24h`,
        evento
      });
    }
    
    // 2. Detectar transiciones fuera de horario
    const hora = evento.timestamp.getHours();
    if (hora < 6 || hora > 22) {
      anomalias.push({
        tipo: 'TRANSICION_FUERA_HORARIO',
        severidad: 'MEDIA',
        descripcion: `Transición a las ${hora}:00`,
        evento
      });
    }
    
    // 3. Validar firma PQC
    const firmaValida = await verificarFirmaPQC(evento.firmaPQC, evento);
    if (!firmaValida) {
      anomalias.push({
        tipo: 'FIRMA_PQC_INVALIDA',
        severidad: 'CRITICA',
        descripcion: 'Firma PQC no válida',
        evento
      });
    }
    
    return anomalias;
  }
}
```

---

## 13. Evolución del Modelo de Estados

### 13.1. Versionado de la Máquina de Estados

| Versión | Fecha | Cambios | Migración Requerida |
|---------|-------|---------|---------------------|
| **1.0** | 2026-12-10 | Modelo inicial con 7 estados | — |
| **1.1** | 2027-06-01 | Agregar estado `En_Adopcion` (período de prueba separado) | Sí (split de Adoptado) |
| **1.2** | 2028-01-01 | Agregar estado `En_Foster` (hogar temporal) | No (estado opcional) |
| **2.0** | 2028-06-01 | Refactorizar estados de rehabilitación (sub-estados) | Sí (migration script) |

### 13.2. Estrategia de Migración

**Principios:**

1. **Backward Compatibility**: Nuevos estados no rompen datos antiguos
2. **Migration Scripts**: Scripts automatizados para migrar datos
3. **Dual Write**: Durante migración, escribir en ambos esquemas
4. **Rollback Plan**: Capacidad de revertir migración si falla

**Ejemplo de Migración 1.0 → 1.1:**

```typescript
// migration-1.0-to-1.1.ts
export const migration = {
  fromVersion: '1.0',
  toVersion: '1.1',
  date: '2027-06-01',
  description: 'Separar período de prueba de adopción consolidada',
  
  up: async (db: Database) => {
    // 1. Agregar nuevo estado a enum
    await db.execute(`
      ALTER TYPE estado_vital ADD VALUE 'En_Adopcion'
    `);
    
    // 2. Migrar equinos en estado Adoptado con período de prueba activo
    await db.execute(`
      UPDATE equinos 
      SET estado_vital = 'En_Adopcion' 
      WHERE estado_vital = 'Adoptado' 
      AND id IN (
        SELECT equino_id 
        FROM adopciones 
        WHERE periodo_prueba_activo = true
      )
    `);
    
    // 3. Actualizar eventos históricos (no modificar, solo agregar metadato)
    await db.execute(`
      INSERT INTO migration_metadata (event_id, migration_version, migrated_at)
      SELECT event_id, '1.1', NOW()
      FROM equino_events
      WHERE event_type = 'AdopcionAprobada'
      AND timestamp < '2027-06-01'
    `);
  },
  
  down: async (db: Database) => {
    // Rollback: mover En_Adopcion de vuelta a Adoptado
    await db.execute(`
      UPDATE equinos 
      SET estado_vital = 'Adoptado' 
      WHERE estado_vital = 'En_Adopcion'
    `);
  }
};
```

---

## 14. Referencias Cruzadas

### 14.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `00_README.md` | Índice del EPIC |
| `01_EPIC_Domain_Model.md` | Modelo de dominio (entidades, value objects) |
| `03_Business_Rules_Catalog.md` | Reglas de negocio que validan transiciones |
| `07_Domain_Events_Contract.md` | Eventos emitidos en transiciones |
| `14_Traceability_Matrix.md` | Trazabilidad de UCs a estados |

### 14.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `UMA_Engine_Architecture.md` | Arquitectura del motor UMA |
| `09_Cryptographic_Standards.md` | Firmas PQC + LTV para auditoría |
| `10_AI_Ethics_Standards.md` | Ética en eutanasia asistida por IA |
| `11_Privacy_Framework.md` | Privacidad en estados sensibles |

### 14.3. Motores Relacionados

| Motor | Relación con Estados |
|-------|---------------------|
| **VITA** | Certificados sanitarios validan estado Activo |
| **RESCUE** | Dispara transición Activo → En_Rescate |
| **KAIFUKU** | Gestiona estado En_Rehabilitacion |
| **MATCH** | Gestiona estado Adoptado |
| **SHŪTEN** | Dispara transición Activo → Retirado |
| **MEMORIA** | Gestiona estado Fallecido |
| **KIZUSHI** | Sella todas las transiciones con PQC + LTV |
| **HITO** | Valida actores en transiciones |
| **HOUSHI** | Legal Hold en fallecimientos sospechosos |

### 14.4. Estándares Externos

| Estándar | URL | Aplicación |
|----------|-----|-----------|
| **W3C State Charts** | https://www.w3.org/TR/scxml/ | Modelado de estados |
| **ISO 11784/11785** | https://www.iso.org/ | Identificación animal |
| **FEI Regulations** | https://inside.fei.org/ | Estados para competiciones |
| **OIE Terrestrial Code** | https://www.woah.org/ | Bienestar animal |

---

## 15. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del modelo de estados con 7 estados, 14 transiciones válidas, guardas, eventos, casos especiales (eutanasia, fallecimiento sospechoso, NN), integración con motores, métricas, seguridad y evolución |

---

## 📎 Anexos

- **Anexo A:** State Chart XML (SCXML) completo (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/equine-lifecycle.scxml`)
- **Anexo B:** Migration Scripts (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/migrations/`)
- **Anexo C:** Anomaly Detection Rules (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/anomaly-rules.json`)
- **Anexo D:** Euthanasia Protocol (Veterinary) (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/euthanasia-protocol.md`)
- **Anexo E:** Suspicious Death Investigation Protocol (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/suspicious-death-protocol.md`)
- **Anexo F:** W3C State Charts Specification (`https://www.w3.org/TR/scxml/`)
- **Anexo G:** OIE Terrestrial Animal Health Code (`https://www.woah.org/en/what-we-do/standards/codes-and-manuals/terrestrial-code-online-access/`)

---

<div align="center">
<i>馬 — "Caballo" — El ciclo de vida del equino, desde el rescate hasta el memorial</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔄 Este documento contiene el modelo de estados del ciclo de vida equino. Acceso obligatorio para arquitectos, desarrolladores y veterinarios.</i>
</div>