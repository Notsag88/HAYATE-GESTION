# 02_Use_Case_Diagram — Diagrama de Casos de Uso del UC UMA-09: Gestionar Nombres y Alias

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Caso de Uso:** UMA-09 — Gestionar Nombres y Alias  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.1  
> **Fecha:** 2026-12-27  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diagrama de Casos de Uso — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Product Owners, Business Analysts, Legal Counsel, Compliance Officers, Registradores de Stud Book y auditores de integridad de identidad  
> **Estándar de Referencia:** UML 2.5 Use Case Diagrams, Reglas de Nomenclatura de Stud Books Internacionales (WAHO), ISO 11784/11785, Ley 14.346, GDPR Art. 5 y 16  
> **Mermaid Version:** 11.x (flowchart con formas UML-like)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Metodología y Estándares Aplicados](#2-metodología-y-estándares-aplicados)
- [3. Actores del Sistema](#3-actores-del-sistema)
- [4. Diagrama de Casos de Uso Principal](#4-diagrama-de-casos-de-uso-principal)
- [5. Especificación Detallada de Casos de Uso](#5-especificación-detallada-de-casos-de-uso)
- [6. Relaciones entre Casos de Uso](#6-relaciones-entre-casos-de-uso)
- [7. Matriz de Actores vs. Casos de Uso](#7-matriz-de-actores-vs-casos-de-uso)
- [8. Reglas de Negocio Aplicadas](#8-reglas-de-negocio-aplicadas)
- [9. Consideraciones de Seguridad y Compliance](#9-consideraciones-de-seguridad-y-compliance)
- [10. Trazabilidad](#10-trazabilidad)
- [11. ADRs del Diagrama](#11-adrs-del-diagrama)
- [12. Riesgos Específicos](#12-riesgos-específicos)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)
- [14. Historial de Cambios](#14-historial-de-cambios)
- [15. Anexos](#15-anexos)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este documento define el **Diagrama de Casos de Uso** y sus especificaciones detalladas para el caso de uso **UMA-09: Gestionar Nombres y Alias**. A diferencia de la creación inicial de la identidad (UMA-01/02), este UC se centra en la **gestión dinámica, histórica y segura** de los nombres registrados, nombres de establo, alias y apodos de un equino a lo largo de su vida.

Este proceso es crítico para la integridad de la identidad equina, ya que los cambios de nombre o la adición de alias deben cumplir con estrictas regulaciones de los Stud Books (ej. unicidad dentro del año de nacimiento, prohibición de nombres ofensivos o reservados) y deben dejar un rastro de auditoría inmutable para prevenir fraudes de identidad, suplantación o "lavado" de historial competitivo.

### 1.2. Propósito

1. **Visualizar las interacciones** entre los actores humanos y el sistema HAYATE.
2. **Definir claramente los límites** del sistema y las dependencias de sistemas externos (APIs de Stud Books, KIZUSHI).
3. **Documentar los flujos principales, alternativos y de excepción** para cada caso de uso con granularidad paso a paso.
4. **Establecer la base** para el diseño de dominio, modelos de datos y casos de prueba BDD.
5. **Garantizar la trazabilidad** desde los requisitos de negocio hasta la implementación técnica.

### 1.3. Alcance

Este documento cubre:
- ✅ Creación, lectura, actualización y desactivación de nombres y alias.
- ✅ Validación automática de reglas de nomenclatura (longitud, caracteres, palabras reservadas, unicidad).
- ✅ Registro histórico inmutable de cambios de nombre.
- ✅ Integración con APIs de Stud Books para validación de disponibilidad de nombres.
- ✅ Prevención de fraude y suplantación de identidad mediante MFA y auditoría criptográfica.

### 1.4. No Alcance

- ❌ Creación inicial de la identidad del equino (→ **UMA-01 / UMA-02**).
- ❌ Cambio de propiedad legal del equino (→ **UMA-10**).
- ❌ Gestión y validación de genealogía (→ **UMA-11**).

---

## 2. Metodología y Estándares Aplicados

### 2.1. UML 2.5 Use Case Diagrams

Se utiliza el estándar UML 2.5 para la modelación de casos de uso, incluyendo:
- **Actores**: Primarios (inician la interacción) y Secundarios (sistemas externos que responden).
- **Casos de Uso**: Óvalos que representan funcionalidades discretas y valiosas para el actor.
- **Relaciones**:
  - `<<include>>`: Comportamiento obligatorio incluido en el caso de uso base.
  - `<<extend>>`: Comportamiento opcional o condicional que extiende el caso de uso base bajo condiciones específicas.
  - **Generalización**: Relación "es un tipo de" entre actores o casos de uso.

### 2.2. Representación en Mermaid

Dado que Mermaid no tiene un tipo de diagrama `usecaseDiagram` nativo, utilizamos `flowchart` con formas estilizadas que simulan visualmente la notación UML:

| Elemento UML | Representación Mermaid | Forma |
|--------------|------------------------|-------|
| **Actor Primario** | `id((Texto))` | Círculo |
| **Actor Secundario (Sistema)** | `id([Texto])` | Rectángulo con bordes |
| **Caso de Uso** | `id([Texto])` con classDef oval | Óvalo (stadium) |
| **System Boundary** | `subgraph Nombre { ... }` | Subgrafo |
| **Asociación Actor→UC** | `Actor --> UC` | Línea sólida |
| **Include** | `UC1 -.->\|<<include>>\| UC2` | Línea punteada con etiqueta |
| **Extend** | `UC1 -.->\|<<extend>>\| UC2` | Línea punteada con etiqueta |
| **Invoke** | `UC -.->\|<<invoke>>\| Sistema` | Línea punteada con etiqueta |

### 2.3. Principios de Modelado

| # | Principio | Descripción |
|---|-----------|-------------|
| **UC1** | **Valor para el Actor** | Cada caso de uso debe entregar un resultado observable y valioso. |
| **UC2** | **Nivel de Abstracción Correcto** | Evitar detalles de implementación; centrarse en el "qué", no en el "cómo". |
| **UC3** | **Límites Claros** | Definir claramente qué está dentro y fuera del sistema HAYATE. |
| **UC4** | **Nomenclatura Consistente** | Verbos en infinitivo para casos de uso (ej. "Registrar Nombre"). |
| **UC5** | **Trazabilidad** | Cada caso de uso debe vincularse a uno o más Requisitos Funcionales (RF). |
| **UC6** | **Exhaustividad** | Todos los flujos alternativos y de excepción deben estar documentados paso a paso. |

---

## 3. Actores del Sistema

### 3.1. Actores Primarios (Humanos)

| Actor | Descripción | Responsabilidades en UC09 |
|-------|-------------|---------------------------|
| **Propietario** | Dueño legal del equino | Solicita cambios de nombre oficial o adición de alias. Proporciona justificación obligatoria para cambios. Debe autenticarse con MFA para cambios oficiales. |
| **Coordinador de Santuario** | Gestor operativo del santuario | Gestiona nombres de establo y alias internos para identificación operativa diaria. Gestiona solicitudes de cambio de nombre de propietarios en nombre de estos. |

### 3.2. Actores Secundarios (Sistemas Externos)

| Actor | Descripción | Rol en UC09 |
|-------|-------------|-------------|
| **Validador Automático de Nombres** | Motor interno de reglas de negocio | Valida automáticamente longitud, caracteres permitidos, palabras reservadas y unicidad interna antes de cualquier solicitud externa. |
| **API de Stud Book** | Sistema externo de registro oficial | Valida la disponibilidad global del nombre oficial y registra los cambios aprobados en el libro genealógico oficial. |
| **KIZUSHI (Audit)** | Sistema de auditoría inmutable | Registra de forma inmutable (PQC + LTV) cada solicitud, aprobación o cambio de nombre para prevenir fraudes y garantizar el no repudio. |

---

## 4. Diagrama de Casos de Uso Principal

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#2c3e50', 'primaryTextColor': '#ecf0f1', 'primaryBorderColor': '#3498db', 'lineColor': '#95a5a6', 'secondaryColor': '#34495e', 'tertiaryColor': '#1a1a1a'}}}%%
flowchart LR
    %% ===== ACTORES PRIMARIOS =====
    Propietario(("Propietario<br/>(Humano)"))
    Coordinador(("Coordinador<br/>de Santuario<br/>(Humano)"))

    %% ===== ACTORES SECUNDARIOS (SISTEMAS) =====
    ValidadorAuto[["Validador<br/>Automatico<br/>(Sistema)"]]
    StudBookAPI[["API de<br/>Stud Book<br/>(Externo)"]]
    KIZUSHI[["KIZUSHI<br/>(Audit Inmutable)"]]

    %% ===== SYSTEM BOUNDARY =====
    subgraph SistemaHAYATE["Sistema HAYATE - UC09: Gestionar Nombres y Alias"]
        direction TB
        
        %% Casos de Uso Principales (óvalos)
        UC09_1(["UC09.1: Registrar<br/>Alias Interno"])
        UC09_2(["UC09.2: Solicitar Cambio<br/>de Nombre Oficial"])
        UC09_3(["UC09.3: Consultar<br/>Historial de Nombres"])
        UC09_4(["UC09.4: Desactivar<br/>Alias"])
        UC09_5(["UC09.5: Establecer<br/>Nombre Principal"])
        
        %% Casos de Uso de Soporte (óvalos)
        UC09_6(["UC09.6: Validar Reglas<br/>de Nomenclatura"])
        UC09_7(["UC09.7: Verificar Disponibilidad<br/>en Stud Book"])
        UC09_8(["UC09.8: Registrar Cambio<br/>en Historial Inmutable"])
        UC09_9(["UC09.9: Sincronizar con<br/>API de Stud Book"])
    end

    %% ===== RELACIONES PRINCIPALES (ACTORES → CASOS DE USO) =====
    Coordinador --> UC09_1
    Coordinador --> UC09_3
    Coordinador --> UC09_4
    Coordinador --> UC09_5
    
    Propietario --> UC09_2
    Propietario --> UC09_3

    %% ===== RELACIONES <<include>> (OBLIGATORIAS) =====
    UC09_1 -. "include" .-> UC09_6
    UC09_1 -. "include" .-> UC09_8
    
    UC09_2 -. "include" .-> UC09_6
    UC09_2 -. "include" .-> UC09_7
    UC09_2 -. "include" .-> UC09_8
    UC09_2 -. "include" .-> UC09_9
    
    UC09_4 -. "include" .-> UC09_8
    UC09_5 -. "include" .-> UC09_8

    %% ===== RELACIONES <<invoke>> (INVOCACIONES A SISTEMAS) =====
    UC09_6 -. "invoke" .-> ValidadorAuto
    UC09_7 -. "invoke" .-> StudBookAPI
    UC09_8 -. "invoke" .-> KIZUSHI
    UC09_9 -. "invoke" .-> StudBookAPI

    %% ===== ESTILOS =====
    classDef actorPrimary fill:#3498db,stroke:#2980b9,stroke-width:3px,color:#fff,font-weight:bold
    classDef actorSecondary fill:#e74c3c,stroke:#c0392b,stroke-width:2px,color:#fff,font-weight:bold
    classDef usecaseMain fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff,font-weight:bold
    classDef usecaseSupport fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff
    classDef systemBoundary fill:#1a1a1a,stroke:#95a5a6,stroke-width:2px,color:#ecf0f1,font-weight:bold

    class Propietario,Coordinador actorPrimary
    class ValidadorAuto,StudBookAPI,KIZUSHI actorSecondary
    class UC09_1,UC09_2,UC09_3,UC09_4,UC09_5 usecaseMain
    class UC09_6,UC09_7,UC09_8,UC09_9 usecaseSupport
    class SistemaHAYATE systemBoundary
```

### 4.1. Leyenda del Diagrama

| Símbolo | Significado | Color |
|---------|-------------|-------|
| **Círculo azul** | Actor Primario (Humano) | 🔵 Azul |
| **Rectángulo rojo** | Actor Secundario (Sistema) | 🔴 Rojo |
| **Óvalo verde** | Caso de Uso Principal | 🟢 Verde |
| **Óvalo naranja** | Caso de Uso de Soporte | 🟠 Naranja |
| **Línea sólida** | Asociación Actor → Caso de Uso | — |
| **Línea punteada con "include"** | Inclusión obligatoria | - - |
| **Línea punteada con "invoke"** | Invocación a sistema externo | - - |
| **Fondo oscuro** | Límite del Sistema HAYATE | ⬛ |

### 4.2. Interpretación del Diagrama

El diagrama muestra claramente:

1. **Dos actores humanos** (Propietario y Coordinador) interactúan con el sistema a través de casos de uso principales.
2. **Tres sistemas externos** (Validador Automático, API de Stud Book, KIZUSHI) son invocados por los casos de uso de soporte.
3. **Los casos de uso de soporte** (UC09.6 a UC09.9) son reutilizados por múltiples casos de uso principales mediante relaciones `<<include>>`, garantizando consistencia en la validación y auditoría.
4. **El límite del sistema** (subgraph) encapsula toda la lógica de negocio de UC09, dejando claramente fuera a los actores y sistemas externos.

---

## 5. Especificación Detallada de Casos de Uso

### 5.1. UC09.1: Registrar Alias Interno

**Descripción:** Permite al Coordinador de Santuario registrar un alias o nombre de establo para un equino, facilitando su identificación operativa interna sin afectar el nombre oficial registrado.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC09.1 |
| **Actor Primario** | Coordinador de Santuario |
| **Actores Secundarios** | Validador Automático, KIZUSHI |
| **Precondiciones** | 1. El Coordinador está autenticado y tiene el rol `uma:alias:create`. <br> 2. El equino existe y está activo en el sistema. <br> 3. El equino tiene menos de 5 alias activos. |
| **Postcondiciones** | 1. El alias se registra como activo en la base de datos. <br> 2. Se registra el cambio en el historial inmutable (KIZUSHI). |
| **Flujo Principal** | 1. El Coordinador selecciona el equino y solicita "Agregar Alias". <br> 2. El sistema muestra el formulario de registro de alias. <br> 3. El Coordinador ingresa el nuevo alias. <br> 4. El sistema incluye "Validar Reglas de Nomenclatura" (UC09.6). <br> 5. El sistema guarda el alias y lo marca como activo. <br> 6. El sistema incluye "Registrar Cambio en Historial Inmutable" (UC09.8). <br> 7. El sistema confirma el registro exitoso al Coordinador. |
| **Flujo Alternativo A** | 4a. El alias ya existe para otro equino en el mismo santuario: <br> 4a1. El sistema muestra un error de unicidad: "Este alias ya está en uso". <br> 4a2. El flujo retorna al paso 3 para que el Coordinador ingrese un alias diferente. |
| **Flujo de Excepción A** | 4b. El alias contiene caracteres prohibidos o palabras de la lista negra: <br> 4b1. El sistema rechaza la entrada y muestra la regla específica violada (ej. "No se permiten caracteres especiales"). <br> 4b2. El flujo termina. |
| **Reglas de Negocio** | BR-UMA-09-001, BR-UMA-09-002, BR-UMA-09-004, BR-UMA-09-008, BR-UMA-09-009 |

### 5.2. UC09.2: Solicitar Cambio de Nombre Oficial

**Descripción:** Permite al Propietario (o Coordinador en su nombre) solicitar un cambio de nombre oficial registrado, sujeto a validación estricta, justificación obligatoria y aprobación externa.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC09.2 |
| **Actor Primario** | Propietario (requiere MFA) |
| **Actores Secundarios** | Validador Automático, API de Stud Book, KIZUSHI |
| **Precondiciones** | 1. El Propietario está autenticado con MFA. <br> 2. El equino tiene un nombre oficial registrado previamente. |
| **Postcondiciones** | 1. La solicitud queda en estado "Pendiente de Aprobación" o "Aprobado". <br> 2. El historial de nombres se actualiza inmutablemente con la solicitud. |
| **Flujo Principal** | 1. El Propietario solicita "Cambiar Nombre Oficial". <br> 2. El sistema solicita el nuevo nombre y una justificación obligatoria (mín. 50 caracteres). <br> 3. El Propietario ingresa los datos. <br> 4. El sistema incluye "Validar Reglas de Nomenclatura" (UC09.6). <br> 5. El sistema incluye "Verificar Disponibilidad en Stud Book" (UC09.7). <br> 6. Si está disponible, el sistema registra la solicitud y actualiza el historial (UC09.8). <br> 7. El sistema incluye "Sincronizar con API de Stud Book" (UC09.9). <br> 8. El sistema confirma la solicitud y notifica que está pendiente de aprobación final. |
| **Flujo Alternativo A** | 7a. La API de Stud Book no está disponible (Timeout > 2000ms): <br> 7a1. El sistema marca la solicitud como "Pendiente de Validación Externa". <br> 7a2. El sistema programa un job de reintento automático en segundo plano. <br> 7a3. El sistema notifica al usuario que la aprobación final está pendiente. |
| **Flujo de Excepción A** | 4a. El nombre viola las reglas de nomenclatura: El sistema rechaza la solicitud inmediatamente y muestra el motivo. <br> 5a. El nombre ya está registrado en el Stud Book para ese año: El sistema rechaza la solicitud citando la regla de unicidad. |
| **Reglas de Negocio** | BR-UMA-09-001 a BR-UMA-09-007, BR-UMA-09-010 |

### 5.3. UC09.3: Consultar Historial de Nombres

**Descripción:** Permite a cualquier usuario autorizado ver la línea de tiempo completa de nombres y alias de un equino, incluyendo fechas y responsables.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC09.3 |
| **Actor Primario** | Propietario, Coordinador de Santuario |
| **Precondiciones** | 1. El usuario está autenticado. <br> 2. El usuario tiene permisos de lectura (`uma:nombre:read`) sobre el equino. |
| **Postcondiciones** | 1. Se muestra el historial completo y ordenado cronológicamente. |
| **Flujo Principal** | 1. El usuario selecciona un equino y solicita "Ver Historial de Nombres". <br> 2. El sistema recupera el historial de la base de datos. <br> 3. El sistema muestra el nombre actual (marcado como "Actual") y todos los nombres/alias anteriores con sus fechas de inicio/fin y el DID del actor que realizó el cambio. |
| **Flujo de Excepción A** | 2a. El equino no tiene historial de cambios: <br> 2a1. El sistema muestra un mensaje: "No hay cambios de nombre registrados para este equino". |
| **Reglas de Negocio** | N/A (Solo consulta) |

### 5.4. UC09.4: Desactivar Alias

**Descripción:** Permite al Coordinador marcar un alias interno como inactivo, sin eliminarlo del historial, para mantener la trazabilidad.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC09.4 |
| **Actor Primario** | Coordinador de Santuario |
| **Actores Secundarios** | KIZUSHI |
| **Precondiciones** | 1. El Coordinador está autenticado. <br> 2. El alias existe y está actualmente activo. |
| **Postcondiciones** | 1. El alias se marca como inactivo con fecha de fin. <br> 2. Se registra la desactivación en KIZUSHI. |
| **Flujo Principal** | 1. El Coordinador selecciona un alias activo y solicita "Desactivar". <br> 2. El sistema solicita confirmación. <br> 3. El Coordinador confirma. <br> 4. El sistema marca el alias como inactivo. <br> 5. El sistema incluye "Registrar Cambio en Historial Inmutable" (UC09.8). <br> 6. El sistema confirma la desactivación. |
| **Reglas de Negocio** | BR-UMA-09-009 (Unicidad de alias interno) |

### 5.5. UC09.5: Establecer Nombre Principal

**Descripción:** Permite designar uno de los nombres o alias registrados como el "nombre principal" visible en vistas públicas o documentos oficiales internos.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC09.5 |
| **Actor Primario** | Propietario, Coordinador de Santuario |
| **Actores Secundarios** | KIZUSHI |
| **Precondiciones** | 1. El usuario está autenticado. <br> 2. El equino tiene al menos un nombre o alias registrado. |
| **Postcondiciones** | 1. El nombre seleccionado se marca como "Principal". <br> 2. El cambio se registra en KIZUSHI. |
| **Flujo Principal** | 1. El usuario selecciona un nombre/alias y solicita "Establecer como Principal". <br> 2. El sistema valida que el nombre sea elegible. <br> 3. El sistema actualiza el flag `es_principal` a `true` y lo establece en `false` para los demás. <br> 4. El sistema incluye "Registrar Cambio en Historial Inmutable" (UC09.8). <br> 5. El sistema confirma el cambio. |
| **Reglas de Negocio** | N/A |

### 5.6. UC09.6: Validar Reglas de Nomenclatura (Soporte)

**Descripción:** Motor interno que valida automáticamente las reglas de nomenclatura aplicables a cualquier nombre o alias antes de su persistencia.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC09.6 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | Validador Automático |
| **Entrada** | Nombre o alias a validar |
| **Salida** | Resultado de validación (válido/inválido + lista de reglas violadas) |
| **Reglas Validadas** | BR-UMA-09-001 (longitud), BR-UMA-09-002 (caracteres), BR-UMA-09-003 (no números puros), BR-UMA-09-004 (lista negra), BR-UMA-09-006 (prefijo criadero) |
| **SLA** | < 200ms (p95) |

### 5.7. UC09.7: Verificar Disponibilidad en Stud Book (Soporte)

**Descripción:** Consulta la API externa del Stud Book para verificar que un nombre oficial no esté ya registrado para otro equino del mismo año de nacimiento.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC09.7 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | API de Stud Book |
| **Entrada** | Nombre oficial + año de nacimiento del equino |
| **Salida** | Disponibilidad (disponible/no disponible + motivo) |
| **Timeout** | 2000ms |
| **Fallback** | Si timeout → marcar como "Pendiente de Validación Externa" |
| **Reglas Validadas** | BR-UMA-09-005 (unicidad en año), BR-UMA-09-010 (fallback) |

### 5.8. UC09.8: Registrar Cambio en Historial Inmutable (Soporte)

**Descripción:** Registra cada cambio de nombre o alias en KIZUSHI con firma PQC + LTV, garantizando inmutabilidad y no repudio.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC09.8 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | KIZUSHI |
| **Entrada** | Tipo de cambio, actor DID, equino ID, nombre anterior, nombre nuevo, timestamp |
| **Salida** | LTV Archive Reference |
| **SLA** | < 500ms (p95) |
| **Garantías** | Inmutabilidad, no repudio, validez legal 20+ años |

### 5.9. UC09.9: Sincronizar con API de Stud Book (Soporte)

**Descripción:** Envía el cambio de nombre aprobado a la API del Stud Book para su registro oficial.

| Atributo | Descripción |
|----------|-------------|
| **ID** | UC09.9 |
| **Tipo** | Caso de Uso de Soporte (`<<include>>`) |
| **Actor Secundario** | API de Stud Book |
| **Entrada** | Datos del cambio de nombre aprobado |
| **Salida** | Confirmación de sincronización |
| **Timeout** | 2000ms |
| **Fallback** | Si falla → job de reintento con exponential backoff |

---

## 6. Relaciones entre Casos de Uso

### 6.1. Relaciones `<<include>>` (Obligatorias)

| Caso de Uso Base | Caso de Uso Incluido | Justificación |
|------------------|----------------------|---------------|
| UC09.1 (Registrar Alias) | UC09.6 (Validar Reglas) | Todo alias debe pasar por el validador interno antes de guardarse para prevenir entradas malformadas. |
| UC09.1 (Registrar Alias) | UC09.8 (Registrar en Historial) | Todo cambio de estado debe quedar registrado en KIZUSHI para auditoría y no repudio. |
| UC09.2 (Cambiar Nombre) | UC09.6 (Validar Reglas) | Todo nombre oficial debe cumplir las reglas de nomenclatura antes de ser procesado. |
| UC09.2 (Cambiar Nombre) | UC09.7 (Verificar en Stud Book) | La unicidad global debe verificarse con la fuente de verdad externa antes de aprobar el cambio. |
| UC09.2 (Cambiar Nombre) | UC09.8 (Registrar en Historial) | La solicitud de cambio debe quedar auditada inmutablemente, incluso si está pendiente. |
| UC09.4 (Desactivar Alias) | UC09.8 (Registrar en Historial) | La desactivación es un cambio de estado que debe auditarse para mantener la trazabilidad. |
| UC09.5 (Establecer Principal) | UC09.8 (Registrar en Historial) | El cambio de nombre principal debe quedar registrado en el historial inmutable. |

### 6.2. Relaciones `<<extend>>` (Condicionales)

| Caso de Uso Base | Punto de Extensión | Caso de Uso Extensor | Condición |
|------------------|--------------------|----------------------|-----------|
| UC09.2 (Cambiar Nombre) | Después de verificar en Stud Book | Solicitar Revisión Manual | Si la API del Stud Book devuelve un error de validación ambiguo o requiere documentación adicional que requiere intervención humana. |
| UC09.2 (Cambiar Nombre) | Al intentar sincronizar | Fallback de Sincronización | Si la API del Stud Book no responde (timeout > 2000ms), se programa reintento y se notifica al usuario. |

### 6.3. Diagrama de Relaciones Detallado

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TB
    %% Casos de Uso Principales
    UC09_1(["UC09.1: Registrar Alias"])
    UC09_2(["UC09.2: Cambiar Nombre"])
    UC09_3(["UC09.3: Consultar Historial"])
    UC09_4(["UC09.4: Desactivar Alias"])
    UC09_5(["UC09.5: Establecer Principal"])
    
    %% Casos de Uso de Soporte
    UC09_6(["UC09.6: Validar Reglas"])
    UC09_7(["UC09.7: Verificar Stud Book"])
    UC09_8(["UC09.8: Historial Inmutable"])
    UC09_9(["UC09.9: Sincronizar Stud Book"])
    
    %% Relaciones <<include>>
    UC09_1 -. "include" .-> UC09_6
    UC09_1 -. "include" .-> UC09_8
    UC09_2 -. "include" .-> UC09_6
    UC09_2 -. "include" .-> UC09_7
    UC09_2 -. "include" .-> UC09_8
    UC09_2 -. "include" .-> UC09_9
    UC09_4 -. "include" .-> UC09_8
    UC09_5 -. "include" .-> UC09_8
    
    %% Estilos
    classDef principal fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
    classDef soporte fill:#f39c12,stroke:#d35400,stroke-width:2px,color:#fff
    
    class UC09_1,UC09_2,UC09_3,UC09_4,UC09_5 principal
    class UC09_6,UC09_7,UC09_8,UC09_9 soporte
```

---

## 7. Matriz de Actores vs. Casos de Uso

| Caso de Uso | Propietario | Coordinador | Validador Auto | API Stud Book | KIZUSHI |
|-------------|:-----------:|:-----------:|:--------------:|:-------------:|:-------:|
| **UC09.1: Registrar Alias Interno** | ❌ | ✅ | ✅ | ❌ | ✅ |
| **UC09.2: Solicitar Cambio de Nombre Oficial** | ✅ (MFA) | ✅ (en nombre del) | ✅ | ✅ | ✅ |
| **UC09.3: Consultar Historial de Nombres** | ✅ | ✅ | ❌ | ❌ | ❌ |
| **UC09.4: Desactivar Alias** | ❌ | ✅ | ✅ | ❌ | ✅ |
| **UC09.5: Establecer Nombre Principal** | ✅ | ✅ | ✅ | ❌ | ✅ |
| **UC09.6: Validar Reglas de Nomenclatura** | ❌ | ❌ | ✅ (Ejecuta) | ❌ | ❌ |
| **UC09.7: Verificar Disponibilidad en Stud Book** | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ |
| **UC09.8: Registrar Cambio en Historial Inmutable** | ❌ | ❌ | ❌ | ❌ | ✅ (Ejecuta) |
| **UC09.9: Sincronizar con API de Stud Book** | ❌ | ❌ | ❌ | ✅ (Responde) | ❌ |

### 7.1. Análisis de la Matriz

**Observaciones clave:**

1. **Propietario** solo interactúa directamente con 3 casos de uso (UC09.2, UC09.3, UC09.5), todos relacionados con el nombre oficial o la consulta.
2. **Coordinador** tiene el rol más amplio, interactuando con 4 casos de uso principales y actuando como intermediario para el Propietario en UC09.2.
3. **KIZUSHI** es invocado en 5 de los 9 casos de uso, reflejando su papel central en la auditoría inmutable.
4. **API de Stud Book** solo participa en UC09.2 y UC09.9, ambos relacionados con la validación externa de nombres oficiales.
5. **Validador Automático** participa en 4 casos de uso, garantizando la consistencia de las reglas de nomenclatura.

---

## 8. Reglas de Negocio Aplicadas

| ID Regla | Descripción | Casos de Uso Aplicados |
|----------|-------------|------------------------|
| **BR-UMA-09-001** | Longitud mínima y máxima: Un nombre debe tener entre 2 y 50 caracteres. | UC09.1, UC09.2, UC09.6 |
| **BR-UMA-09-002** | Caracteres permitidos: Solo se permiten letras (A-Z), números (0-9), espacios y guiones (-). | UC09.1, UC09.2, UC09.6 |
| **BR-UMA-09-003** | Prohibición de números puros: Un nombre no puede consistir únicamente en números. | UC09.1, UC09.2, UC09.6 |
| **BR-UMA-09-004** | Lista negra de palabras: El nombre no puede contener palabras de la lista negra (ej. "SOLD", "TEST", "UNKNOWN", o palabras ofensivas configuradas). | UC09.1, UC09.2, UC09.6 |
| **BR-UMA-09-005** | Unicidad en año de nacimiento: Un nombre oficial no puede estar registrado previamente para otro equino nacido en el mismo año en el mismo Stud Book. | UC09.2, UC09.7 |
| **BR-UMA-09-006** | Prefijo de criadero: Si el equino tiene un criadero registrado, el nombre debe comenzar con el prefijo del criadero seguido de un espacio (ej. "HF NOMBRE"). | UC09.2, UC09.6 |
| **BR-UMA-09-007** | Justificación de cambio: Cualquier cambio de nombre oficial requiere una justificación escrita de al menos 50 caracteres. | UC09.2 |
| **BR-UMA-09-008** | Límite de alias: Un equino puede tener un máximo de 5 alias activos simultáneamente. | UC09.1 |
| **BR-UMA-09-009** | Unicidad de alias interno: Un alias no puede estar activo para más de un equino dentro del mismo tenant/santuario al mismo tiempo. | UC09.1, UC09.4 |
| **BR-UMA-09-010** | Fallback de validación externa: Si la API del Stud Book no responde en 2000ms, el nombre se marca como "Pendiente de Validación Externa" y se permite continuar con una advertencia. | UC09.2, UC09.7 |

---

## 9. Consideraciones de Seguridad y Compliance

### 9.1. Seguridad

1. **Autenticación Fuerte (MFA)**: Cualquier solicitud de cambio de nombre oficial (UC09.2) requiere re-autenticación con MFA para prevenir suplantación en momentos críticos (ej. antes de una venta o competición).
2. **Inmutabilidad del Historial**: El historial de nombres se almacena utilizando KIZUSHI (PQC + LTV), garantizando que ningún administrador o usuario pueda borrar o alterar un nombre anterior para ocultar el historial del equino.
3. **Sanitización de Entrada**: Todas las entradas de texto para nombres y alias se sanitizan estrictamente en el backend para prevenir ataques de Inyección (SQLi) y Cross-Site Scripting (XSS).
4. **Control de Acceso Basado en Roles (RBAC)**: Los permisos `uma:alias:create`, `uma:nombre:update`, `uma:nombre:read` están estrictamente controlados.
5. **No Repudio Criptográfico**: Cada cambio queda sellado con firma PQC en KIZUSHI, vinculando al actor responsable de forma irrefutable.

### 9.2. Compliance y Ética

1. **Cumplimiento WAHO/Stud Book**: El sistema aplica programáticamente las reglas de nomenclatura de los organismos rectores, evitando el rechazo de documentos oficiales y multas.
2. **Prevención de Fraude**: Al mantener un historial inmutable y requerir justificación para cambios, se mitiga el riesgo de "lavado" de historial competitivo (ej. cambiar el nombre de un caballo con mal historial de salud o comportamiento para venderlo).
3. **Derecho de Rectificación (GDPR Art. 16)**: Si un nombre contiene un error tipográfico que afecta datos personales del propietario, el sistema permite la corrección con un flujo de auditoría claro que justifica la rectificación.
4. **Principio de Minimización de Datos (GDPR Art. 5)**: Solo se almacenan los datos estrictamente necesarios para la identificación y trazabilidad del equino.
5. **Transparencia**: El historial completo de nombres es accesible para usuarios autorizados, promoviendo la transparencia en la identidad del equino.

---

## 10. Trazabilidad

### 10.1. Trazabilidad hacia Atrás (Backward)

| Elemento del Diagrama | Origen |
|-----------------------|--------|
| **UC09.1: Registrar Alias** | RF-002 (Requisitos Funcionales) |
| **UC09.2: Cambiar Nombre** | RF-001, RF-004, RF-016 (Requisitos Funcionales) |
| **UC09.3: Consultar Historial** | RF-003, RF-015 (Requisitos Funcionales) |
| **UC09.4: Desactivar Alias** | RF-005 (Requisitos Funcionales) |
| **UC09.5: Establecer Principal** | RF-006 (Requisitos Funcionales) |
| **UC09.6: Validar Reglas** | RF-007, RF-008, RF-009 (Requisitos Funcionales) |
| **UC09.7: Verificar en Stud Book** | RF-010 (Requisitos Funcionales) |
| **UC09.8: Historial Inmutable** | RF-013, RF-014 (Requisitos Funcionales) |
| **UC09.9: Sincronizar** | RF-016, RF-017, RF-018 (Requisitos Funcionales) |

### 10.2. Trazabilidad hacia Adelante (Forward)

| Elemento del Diagrama | Destino |
|-----------------------|---------|
| **UC09.1 a UC09.5** | `03_Activity_Diagram.md` (Flujos detallados) |
| **UC09.6 a UC09.9** | `04_Initial_Domain_Model.md` (Entidades y VOs) |
| **Relaciones `<<include>>`** | `07_Sequence_Diagram.md` (Interacciones) |
| **Actores Primarios** | `08_SHUGO_Authorization_Matrix.md` (Permisos) |
| **Reglas de Negocio** | `14_Acceptance_Criteria_BDD.md` (Criterios BDD) |

### 10.3. Matriz Completa de Trazabilidad

| Elemento del Diagrama | Requisito Funcional (RF) | Requisito No Funcional (RNF) | Regla de Negocio (BR) |
|-----------------------|--------------------------|------------------------------|-----------------------|
| **UC09.1: Registrar Alias** | RF-002, RF-005 | RNF-005, RNF-007 | BR-09-001, BR-09-002, BR-09-008, BR-09-009 |
| **UC09.2: Cambiar Nombre** | RF-001, RF-004, RF-016 | RNF-002, RNF-004, RNF-006 | BR-09-001 a BR-09-007, BR-09-010 |
| **UC09.3: Consultar Historial** | RF-003, RF-015 | RNF-003, RNF-008 | N/A |
| **UC09.4: Desactivar Alias** | RF-005, RF-013 | RNF-004 | BR-09-009 |
| **UC09.5: Establecer Principal** | RF-006, RF-013 | RNF-004 | N/A |
| **UC09.6: Validar Reglas** | RF-007, RF-008, RF-009 | RNF-001, RNF-005 | BR-09-001, BR-09-002, BR-09-003, BR-09-004 |
| **UC09.7: Verificar en Stud Book** | RF-010 | RNF-002 | BR-09-005, BR-09-006 |
| **UC09.8: Historial Inmutable** | RF-013, RF-014 | RNF-004 | BR-09-007 |
| **UC09.9: Sincronizar** | RF-016, RF-017, RF-018 | RNF-002 | BR-09-010 |

---

## 11. ADRs del Diagrama

### 11.1. ADR-UCD-09-001: Separación entre Alias Interno y Nombre Oficial

- **Estado**: ✅ Accepted
- **Contexto**: Los santuarios necesitan flexibilidad para nombrar equinos operativamente, pero los Stud Books requieren procesos formales y costosos para cambiar nombres oficiales.
- **Decisión**: Modelar dos conceptos distintos: "Alias" (gestión interna, validación ligera) y "Nombre Oficial" (gestión externa, validación estricta con MFA y sync con Stud Book).
- **Consecuencias**:
  - ✅ Mayor flexibilidad operativa para los santuarios.
  - ✅ Cumplimiento estricto de las normas de los Stud Books solo cuando es necesario.
  - ⚠️ Requiere lógica de UI clara para que el usuario no confunda ambos conceptos.
  - ⚠️ Dos flujos de validación distintos que mantener.

### 11.2. ADR-UCD-09-002: Fallback Asíncrono para Validación Externa

- **Estado**: ✅ Accepted
- **Contexto**: Las APIs de Stud Books pueden ser lentas o estar inactivas, bloqueando la experiencia del usuario si se hace síncrono estricto.
- **Decisión**: Si la validación externa supera los 2000ms, el sistema acepta la solicitud localmente en estado "Pendiente de Validación Externa" y delega la sincronización a un job en segundo plano.
- **Consecuencias**:
  - ✅ Experiencia de usuario fluida sin bloqueos.
  - ✅ Resiliencia ante caídas de servicios externos.
  - ⚠️ Requiere un mecanismo robusto de reintento y notificación de rechazo diferido.
  - ⚠️ Posible estado intermedio de "pendiente" que debe gestionarse.

### 11.3. ADR-UCD-09-003: Inmutabilidad Criptográfica del Historial

- **Estado**: ✅ Accepted
- **Contexto**: Los cambios de nombre son vectores comunes de fraude en el mundo ecuestre (lavado de historial).
- **Decisión**: Cada cambio de nombre o alias debe ser sellado en KIZUSHI con PQC + LTV, haciendo imposible su alteración o eliminación sin dejar rastro.
- **Consecuencias**:
  - ✅ Prevención máxima de fraude y suplantación.
  - ✅ Cumplimiento de no repudio legal.
  - ⚠️ Overhead de performance mínimo por el sellado criptográfico (~500ms).
  - ⚠️ Dependencia crítica de KIZUSHI.

### 11.4. ADR-UCD-09-004: Validación de Lista Negra en Tiempo Real

- **Estado**: ✅ Accepted
- **Contexto**: Permitir nombres ofensivos o reservados daña la reputación del sistema y viola las reglas de los Stud Books.
- **Decisión**: Integrar la validación de la lista negra como un paso `<<include>>` obligatorio en el validador automático, ejecutado en el backend antes de cualquier persistencia.
- **Consecuencias**:
  - ✅ Prevención proactiva de entradas inválidas.
  - ✅ Cumplimiento de normas de Stud Books.
  - ⚠️ Requiere mantenimiento periódico de la lista negra.
  - ⚠️ Posibles falsos positivos que requieren revisión manual.

### 11.5. ADR-UCD-09-005: Reutilización de Casos de Uso de Soporte

- **Estado**: ✅ Accepted
- **Contexto**: Múltiples casos de uso principales requieren las mismas operaciones de validación, auditoría y sincronización.
- **Decisión**: Modelar operaciones comunes (UC09.6, UC09.7, UC09.8, UC09.9) como casos de uso de soporte reutilizables mediante relaciones `<<include>>`.
- **Consecuencias**:
  - ✅ Reducción de duplicación en el modelo.
  - ✅ Consistencia en la aplicación de reglas y auditoría.
  - ✅ Facilidad de mantenimiento (un cambio en UC09.6 afecta a todos los que lo incluyen).
  - ⚠️ Mayor complejidad del diagrama.

---

## 12. Riesgos Específicos

| ID | Riesgo | Prob | Impact | Score | Mitigación | Owner |
|----|--------|------|--------|-------|------------|-------|
| **R-UCD-09-001** | Colisión de nombres no detectada por fallo en API de Stud Book | Media | Alto | 12 | Fallback a "Pendiente de Validación" + reintento programado + alerta manual. |
| **R-UCD-09-002** | Intento de fraude con cambio de nombre para ocultar historial | Baja | Crítico | 8 | Historial inmutable (KIZUSHI) que muestra todos los nombres anteriores de forma visible e inalterable. |
| **R-UCD-09-003** | Inyección de nombres maliciosos (XSS/SQLi) | Media | Alto | 12 | Sanitización estricta de entrada y validación de regex en el backend. |
| **R-UCD-09-004** | Lista negra de palabras desactualizada | Media | Medio | 9 | Proceso automatizado o semestral para actualizar la lista negra desde fuentes de Stud Books. |
| **R-UCD-09-005** | Pérdida de trazabilidad de cambios de nombre | Baja | Crítico | 8 | Uso obligatorio de KIZUSHI para sellar criptográficamente cada cambio. |
| **R-UCD-09-006** | Bypass de MFA en cambios de nombre | Baja | Crítico | 8 | Validación estricta de MFA en el backend antes de procesar UC09.2. |
| **R-UCD-09-007** | Confusión de usuario entre Alias y Nombre Oficial | Alta | Medio | 12 | Diseño de UI claro que diferencie visualmente ambos conceptos. |
| **R-UCD-09-008** | Timeout de API de Stud Book bloqueando el flujo | Alta | Medio | 12 | Implementación del ADR-UCD-09-002 (Fallback asíncrono). |
| **R-UCD-09-009** | Exceso de alias activos (>5) | Media | Bajo | 6 | Validación estricta en UC09.1 (BR-UMA-09-008). |
| **R-UCD-09-010** | Justificación de cambio de nombre insuficiente | Media | Bajo | 6 | Validación de longitud mínima (50 caracteres) en el backend. |
| **R-UCD-09-011** | Duplicidad de alias interno en el mismo tenant | Media | Medio | 9 | Validación de unicidad de alias interno (BR-UMA-09-009). |
| **R-UCD-09-012** | Fallo en el registro de KIZUSHI | Baja | Alto | 8 | Reintento automático y alerta crítica si el sellado falla. |
| **R-UCD-09-013** | Modificación no autorizada de nombre principal | Baja | Alto | 8 | Control de acceso estricto (RBAC) para UC09.5. |
| **R-UCD-09-014** | Inconsistencia entre nombre local y nombre en Stud Book | Media | Alto | 12 | Job de reconciliación periódica que compara ambos registros. |
| **R-UCD-09-015** | Exposición de datos personales en justificación de cambio | Baja | Medio | 6 | Sanitización y control de acceso a la justificación (GDPR Art. 16). |

---

## 13. Referencias Cruzadas

### 13.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_Requirements_Specification.md` (UMA-09) | **Fuente**: Requisitos que este diagrama visualiza y detalla. |
| `03_Activity_Diagram.md` (UMA-09) | **Evoluciona**: Flujos detallados paso a paso. |
| `04_Initial_Domain_Model.md` (UMA-09) | **Complementa**: Entidades `Nombre`, `Alias`, `HistorialNombre`. |
| `07_Sequence_Diagram.md` (UMA-09) | **Evoluciona**: Interacciones detalladas entre actores y sistemas. |
| `08_Final_Class_Design.md` (UMA-09) | **Evoluciona**: Clases concretas que implementan los casos de uso. |
| `11_UC_Specific_Security_Threats.md` (UMA-09) | **Complementa**: Análisis de amenazas de fraude de identidad. |
| `14_Acceptance_Criteria_BDD.md` (UMA-09) | **Deriva**: Casos de prueba BDD basados en estos flujos. |

### 13.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `08_SHUGO_Authorization_Matrix.md` | Permisos de actores (RBAC). |
| `09_Cryptographic_Standards.md` | PQC + LTV en KIZUSHI. |
| `10_Privacy_Retention_LegalHold.md` | GDPR Art. 16 (rectificación). |
| `11_Privacy_Framework.md` | GDPR Art. 5 (minimización). |
| `Compliance_Framework.md` | WAHO, ISO 11784/11785. |

### 13.3. Estándares Externos

| Estándar | Organización | URL | Aplicación en UC09 |
|----------|--------------|-----|---------------------|
| **UML 2.5** | OMG | https://www.omg.org/spec/UML/ | Notación de casos de uso. |
| **WAHO Naming Rules** | World Arabian Horse Organization | https://www.waho.org/ | Reglas de longitud, caracteres y unicidad. |
| **GDPR Art. 16** | Unión Europea | https://gdpr.eu/article-16/ | Derecho de rectificación. |
| **GDPR Art. 5** | Unión Europea | https://gdpr.eu/article-5/ | Principios de minimización. |
| **ISO 11784/11785** | ISO | https://www.iso.org/standard/16416.html | Vinculación nombre-microchip. |

---

## 14. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-27 | Gastón Ruiz | Creación inicial del Diagrama de Casos de Uso para UMA-09. |
| 1.1 | 2026-12-27 | Gastón Ruiz | Corrección crítica: migración de `usecaseDiagram` (no soportado en Mermaid) a `flowchart` con formas estilizadas que simulan notación UML. Agregada sección 2.2 con tabla de equivalencias Mermaid-UML. Mejora de diagramas con classDef semánticos. |

---

## 15. Anexos

- **Anexo A:** Lista de Palabras Reservadas y Prohibidas (Lista Negra).
- **Anexo B:** Reglas de Nomenclatura Específicas de Stud Books (WAHO, Jockey Club, etc.).
- **Anexo C:** Diagrama de Flujo de Validación de Nombres (Detalle de UC09.6).
- **Anexo D:** Plantilla de Justificación para Cambio de Nombre Oficial.
- **Anexo E:** Referencia UML 2.5 Use Case Diagrams (https://www.omg.org/spec/UML/).
- **Anexo F:** Referencia Mermaid Flowchart (https://mermaid.js.org/syntax/flowchart.html).
- **Anexo G:** Ejemplos de Nombres Válidos e Inválidos.
- **Anexo H:** Configuración de MFA para Propietarios.
- **Anexo I:** Configuración de KIZUSHI para Sellado PQC + LTV.

---

<div align="center">
<i>馬 — "Caballo" — La integridad del nombre es la base de la identidad y el historial del equino en HAYATE.</i>
</div>

<div align="center">
<i>Documento perteneciente al Caso de Uso UMA-09 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>📝 Este documento contiene el diagrama de casos de uso del UC UMA-09. Acceso obligatorio para Product Owners, Business Analysts, Legal Counsel y auditores.</i>
</div>