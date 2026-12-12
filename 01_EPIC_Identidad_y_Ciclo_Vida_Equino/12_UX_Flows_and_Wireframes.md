# 12_UX_Flows_and_Wireframes — Flujos de UX y Wireframes del EPIC 01: UMA (馬)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **EPIC:** 01_EPIC_Identidad_y_Ciclo_Vida_Equino  
> **Motor:** UMA (馬) — Identidad Equina  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de UX y Diseño — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por UX Designers, Product Managers, Frontend Developers, Accessibility Officers y auditores de UX  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de UX para UMA](#2-principios-de-ux-para-uma)
- [3. User Personas y Journeys](#3-user-personas-y-journeys)
- [4. Flujos de Usuario Principales](#4-flujos-de-usuario-principales)
- [5. Wireframes Descriptivos](#5-wireframes-descriptivos)
- [6. Design System Components](#6-design-system-components)
- [7. Mobile-First y Offline-First UX](#7-mobile-first-y-offline-first-ux)
- [8. Accessibility (WCAG 2.1 AA)](#8-accessibility-wcag-21-aa)
- [9. Publication Firewall UX](#9-publication-firewall-ux)
- [10. UX en Contextos Sensibles](#10-ux-en-contextos-sensibles)
- [11. Internationalization (i18n)](#11-internationalization-i18n)
- [12. Testing de UX](#12-testing-de-ux)
- [13. Métricas de UX](#13-métricas-de-ux)
- [14. ADRs de UX](#14-adrs-de-ux)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)
- [16. Historial de Cambios](#16-historial-de-cambios)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **UX Flows and Wireframes** define la **experiencia de usuario completa** para el motor UMA (馬) en el ecosistema HAYATE. Establece los **flujos de usuario**, **wireframes descriptivos**, **user journeys**, **design system components** y **consideraciones de accesibilidad** para todas las operaciones de identidad y ciclo de vida equino.

### 1.2. Propósito

1. **Definir flujos de usuario** claros y eficientes para todas las operaciones de UMA
2. **Establecer wireframes** descriptivos para guiar el desarrollo frontend
3. **Documentar user journeys** completos desde onboarding hasta operaciones avanzadas
4. **Especificar design system components** reutilizables
5. **Garantizar mobile-first** y offline-first UX
6. **Asegurar accessibility** WCAG 2.1 AA compliance
7. **Diseñar Publication Firewall** UX para perfiles públicos
8. **Manejar contextos sensibles** (eutanasia, fallecimiento, rescate) con empatía
9. **Soportar internationalization** (i18n) desde el diseño
10. **Definir métricas de UX** para medir éxito

### 1.3. Alcance

Este documento cubre:

- ✅ **10 principios de UX** específicos para HAYATE/UMA
- ✅ **5 user personas** con necesidades y pain points
- ✅ **8 flujos de usuario principales** con diagramas
- ✅ **12 wireframes descriptivos** para operaciones clave
- ✅ **Design system components** (botones, formularios, cards, etc.)
- ✅ **Mobile-first** y offline-first UX patterns
- ✅ **Accessibility** WCAG 2.1 AA compliance
- ✅ **Publication Firewall** UX para perfiles públicos
- ✅ **Contextos sensibles** (eutanasia, fallecimiento, rescate)
- ✅ **Internationalization** (i18n) considerations
- ✅ **Testing de UX** (usability, A/B, accessibility)
- ✅ **Métricas de UX** (NPS, CSAT, task completion, etc.)

### 1.4. No Alcance

- ❌ Diseño visual final (colores, tipografía, iconos) — ver Design System
- ❌ Implementación frontend (código React/Vue) — ver repositorio frontend
- ❌ UX de otros motores (VITA, RESCUE, etc.) — tienen sus propios documentos
- ❌ UX de portal público (OMOTE) — ver `OMOTE_Engine_Architecture.md`

### 1.5. Relación con Otros Documentos

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | **Expone**: entidades del dominio en UI |
| `06_API_Contract_OpenAPI.md` | **Consume**: APIs para operaciones |
| `09_NFR_and_Performance_Targets.md` | **Cumple**: performance targets de UX |
| `10_Privacy_Retention_LegalHold.md` | **Implementa**: Publication Firewall UX |
| `UX_UI_Design_Guidelines.md` (Global) | **Sigue**: guías globales de UX |

---

## 2. Principios de UX para UMA

### 2.1. Los 10 Principios

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **UX1** | **Empathy First** | Diseñar con empatía para contextos sensibles | Tone of voice, microcopy cuidadoso |
| **UX2** | **Clarity over Cleverness** | Claridad ante creatividad | Labels explícitos, no iconos crípticos |
| **UX3** | **Progressive Disclosure** | Mostrar complejidad solo cuando es necesaria | Wizards, step-by-step flows |
| **UX4** | **Mobile-First** | Diseñar para móvil primero | Responsive design, touch-friendly |
| **UX5** | **Offline-Capable** | Funcionar sin conectividad | Sync indicators, local storage |
| **UX6** | **Accessibility Native** | WCAG 2.1 AA desde el diseño | ARIA labels, keyboard navigation |
| **UX7** | **Performance as UX** | Latencia < 200ms es UX | Skeleton screens, lazy loading |
| **UX8** | **Consistency** | Patrones consistentes en toda la app | Design system, shared components |
| **UX9** | **Feedback Always** | El sistema siempre responde a acciones | Loading states, success messages |
| **UX10** | **Forgiveness** | Permitir deshacer acciones críticas | Undo, confirmations, soft deletes |

### 2.2. Comparación: UX Tradicional vs. HAYATE/UMA

| Aspecto | Tradicional | HAYATE/UMA |
|---------|-------------|------------|
| **Onboarding** | Tutorial genérico | Contextual según rol |
| **Forms** | Todos los campos visibles | Progressive disclosure |
| **Errors** | "Error 404" | Mensajes empáticos + acción |
| **Loading** | Spinner genérico | Skeleton screens + contexto |
| **Offline** | "Sin conexión" | Modo offline funcional |
| **Accessibility** | Audit anual | Automated en CI/CD |
| **Mobile** | Responsive adaptativo | Mobile-first design |
| **Feedback** | Solo en éxito | En cada acción (success, error, warning) |
| **Undo** | No disponible | Undo en acciones críticas |
| **Tone** | Técnico | Empático y claro |

---

## 3. User Personas y Journeys

### 3.1. User Personas

#### **Persona 1: María, Coordinadora de Santuario**

**Demografía:**
- Edad: 35-50 años
- Rol: Coordinadora de santuario de rescate
- Tech literacy: Media
- Dispositivo principal: Desktop (oficina) + Mobile (campo)

**Necesidades:**
- Registrar equinos rescatados rápidamente
- Gestionar identidades y documentación
- Coordinar equipo de rescatistas
- Reportar a autoridades (SENASA)

**Pain Points:**
- Caos administrativo con papeles
- Falta de trazabilidad legal
- Dificultad para captar fondos sin transparencia

**Goals:**
- Reducir tiempo administrativo 60%
- Cumplimiento legal garantizado
- Aumentar adopciones exitosas

**Scenario:**
> "María rescata 3 caballos abandonados. Necesita registrarlos rápidamente en campo sin conectividad, luego sincronizar cuando llegue al santuario. Requiere que cada equino tenga identidad legal para tramitar adopciones futuras."

---

#### **Persona 2: Dr. Carlos, Veterinario Ecuestre**

**Demografía:**
- Edad: 30-55 años
- Rol: Veterinario de clínica ecuestre
- Tech literacy: Alta
- Dispositivo principal: Tablet (consultorio) + Desktop (oficina)

**Necesidades:**
- Acceder a historial clínico completo
- Emitir certificados sanitarios
- Proponer eutanasia ética cuando sea necesario
- Integrar con laboratorios

**Pain Points:**
- Historiales clínicos fragmentados
- Falta de interoperabilidad entre sistemas
- Tiempo en paperwork

**Goals:**
- Historia clínica longitudinal completa
- IA asistida para diagnósticos
- Interoperabilidad FHIR

**Scenario:**
> "El Dr. Carlos atiende a 'Relámpago' con cólico severo. Necesita acceder al historial completo del equino, emitir certificado de emergencia, y si el caso es terminal, proponer eutanasia ética con todo el respaldo legal."

---

#### **Persona 3: Ana, Adoptante Potencial**

**Demografía:**
- Edad: 25-45 años
- Rol: Persona buscando adoptar equino
- Tech literacy: Media-Alta
- Dispositivo principal: Mobile (iOS/Android)

**Necesidades:**
- Ver perfiles de equinos disponibles
- Proceso de adopción transparente
- Seguimiento post-adopción
- Soporte continuo

**Pain Points:**
- Desconfianza en procesos de adopción
- Falta de información verificada
- Miedo a adopciones fallidas

**Goals:**
- Perfil 360° del equino
- Proceso claro y guiado
- Soporte post-adopción

**Scenario:**
> "Ana quiere adoptar un caballo rescatado. Busca en el portal público, encuentra a 'Relámpago' con perfil completo, historia verificada, y proceso de adopción transparente. Postula, pasa entrevista, y recibe seguimiento post-adopción."

---

#### **Persona 4: Juan, Donante Recurrente**

**Demografía:**
- Edad: 35-65 años
- Rol: Donante de santuarios
- Tech literacy: Media
- Dispositivo principal: Desktop + Mobile

**Necesidades:**
- Transparencia en uso de fondos
- Ver impacto de donaciones
- Certificados fiscales
- Dashboard de impacto

**Pain Points:**
- Falta de transparencia en ONGs
- No sabe impacto real de donaciones
- Procesos de donación complejos

**Goals:**
- Dashboard de impacto verificable
- Certificados fiscales automáticos
- Historias de éxito

**Scenario:**
> "Juan dona $100/mes al santuario. Quiere ver exactamente cómo se usan sus fondos, recibir certificado fiscal automático, y ver el impacto de sus donaciones en equinos específicos."

---

#### **Persona 5: Pedro, Rescatista en Campo**

**Demografía:**
- Edad: 20-40 años
- Rol: Rescatista de equinos
- Tech literacy: Media
- Dispositivo principal: Mobile (Android rugged)

**Necesidades:**
- Registrar equinos NN en campo
- Operar sin conectividad
- Subir evidencia (fotos, videos)
- Coordinar con equipo

**Pain Points:**
- Sin conectividad en zonas remotas
- Formularios en papel se pierden
- Dificultad para coordinar equipo

**Goals:**
- App offline-first
- Sync automático cuando hay conexión
- Formularios simples y rápidos

**Scenario:**
> "Pedro encuentra un caballo malnutrido en zona rural sin señal. Usa la app offline para registrar el equino NN, tomar fotos, y coordinar con el equipo. Cuando vuelve al santuario, todo se sincroniza automáticamente."

---

### 3.2. User Journey: Registro de Equino Identificado

**Actor:** María (Coordinadora de Santuario)

```plantuml
@startuml User_Journey_Register_Equino
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title User Journey: Registro de Equino Identificado — UMA (疾風)

actor "María" as Maria
participant "UMA Web App" as WebApp
participant "UMA API" as API
participant "KIZUSHI" as KIZUSHI

Maria -> WebApp : "1. Login con MFA"
WebApp --> Maria : "2. Dashboard principal"

Maria -> WebApp : "3. Click 'Registrar Equino'"
WebApp --> Maria : "4. Formulario paso a paso"

Maria -> WebApp : "5. Paso 1: Datos básicos\n(nombre, sexo, raza)"
WebApp -> API : "6. Validar datos"
API --> WebApp : "7. Datos válidos"

Maria -> WebApp : "8. Paso 2: Identificadores\n(microchip, UELN)"
WebApp -> API : "9. Verificar unicidad"
API --> WebApp : "10. Sin duplicados"

Maria -> WebApp : "11. Paso 3: Propietario\n(seleccionar santuario)"
WebApp -> API : "12. Validar propietario"
API --> WebApp : "13. Propietario válido"

Maria -> WebApp : "14. Paso 4: Revisar y confirmar"
WebApp --> Maria : "15. Resumen de datos"

Maria -> WebApp : "16. Confirmar registro"
WebApp -> API : "17. POST /v1/equinos"
API -> API : "18. Crear DID, validar reglas"
API -> KIZUSHI : "19. Log evento con PQC"
KIZUSHI --> API : "20. Confirmación"
API --> WebApp : "21. Equino creado"
WebApp --> Maria : "22. Success message + DID"

Maria -> WebApp : "23. Ver perfil del equino"
WebApp --> Maria : "24. Perfil completo"

note right of Maria
  **Tiempo total:**
  ~5 minutos
  
  **Satisfacción:**
  Alta (proceso guiado)
end note

@enduml
```

**Touchpoints y Emociones:**

| Paso | Touchpoint | Emoción | Oportunidad de Mejora |
|------|-----------|---------|----------------------|
| 1-2 | Login | Neutral | SSO para reducir fricción |
| 3-4 | Inicio formulario | Expectativa | Tutorial contextual |
| 5-7 | Datos básicos | Concentración | Autocomplete de razas |
| 8-10 | Identificadores | Precaución | Validación en tiempo real |
| 11-13 | Propietario | Confianza | Lista de propietarios frecuentes |
| 14-15 | Revisión | Alivio | Resumen claro y editable |
| 16-21 | Confirmación | Ansiedad → Alivio | Loading state + success message |
| 22-24 | Perfil | Satisfacción | Share button, print VC |

---

## 4. Flujos de Usuario Principales

### 4.1. Catálogo de Flujos

| # | Flujo | Actor Principal | Complejidad | Frecuencia |
|---|-------|-----------------|-------------|------------|
| **F01** | Registro de equino identificado | Coordinador | Media | Alta |
| **F02** | Registro de equino NN | Rescatista | Baja | Media |
| **F03** | Consulta de perfil integral | Veterinario/Propietario | Baja | Muy Alta |
| **F04** | Cambio de estado vital | Veterinario | Alta | Media |
| **F05** | Transferencia de propiedad | Propietario | Alta | Baja |
| **F06** | Generación de Pasaporte de Vida | Coordinador | Media | Baja |
| **F07** | Búsqueda avanzada de equinos | Cualquier usuario | Media | Alta |
| **F08** | Gestión de genealogía | Criador | Alta | Baja |

### 4.2. Flujo F01: Registro de Equino Identificado

**Descripción:** Registro completo de equino con microchip y/o UELN.

**Precondiciones:**
- Usuario autenticado con rol apropiado
- Tenant activo
- Microchip/UELN válidos y únicos

**Pasos:**

1. **Inicio**: Usuario navega a "Registrar Equino"
2. **Paso 1 - Datos Básicos**:
   - Nombre (obligatorio, 1-100 chars)
   - Sexo (obligatorio: Macho/Hembra/Capon)
   - Raza (opcional, autocomplete)
   - Fecha de nacimiento (opcional, date picker)
   - Capa/color (opcional, dropdown)
3. **Paso 2 - Identificadores**:
   - Microchip (opcional, validación 15 dígitos)
   - UELN (opcional, validación formato)
   - Otros identificadores (opcionales)
4. **Paso 3 - Propietario**:
   - Seleccionar propietario existente o crear nuevo
   - Tipo de propietario (Particular/Santuario/Haras/etc.)
5. **Paso 4 - Revisión**:
   - Resumen de todos los datos
   - Edición inline si es necesario
6. **Confirmación**:
   - Modal de confirmación
   - Loading state
   - Success message con DID generado
   - Opción de descargar VC

**Postcondiciones:**
- Equino creado con estado "Activo"
- DID generado y asociado
- Evento `EquinoRegistrado` emitido
- Notificación enviada a propietario

**Excepciones:**
- Microchip duplicado → Error con opción de verificar
- UELN duplicado → Error con opción de contactar soporte
- Validación fallida → Inline errors con sugerencias

---

### 4.3. Flujo F02: Registro de Equino NN

**Descripción:** Registro rápido de equino no identificado en campo.

**Precondiciones:**
- Usuario autenticado con rol rescatista
- App offline-first disponible

**Pasos:**

1. **Inicio rápido**: Botón "Rescate Rápido" en home
2. **Foto obligatoria**: Captura de foto con geolocalización
3. **Descripción mínima**:
   - Sexo (estimado)
   - Color/capa
   - Condición general (buena/regular/mala)
4. **Ubicación**: GPS automático + descripción textual
5. **Equipo de rescate**: Seleccionar equipo asignado
6. **Confirmación rápida**: Submit con un click

**Postcondiciones:**
- Equino creado con estado "NN"
- DID provisional generado
- 90 días para regularización
- Notificación a coordinador

**Offline Mode:**
- Datos guardados localmente
- Sync automático cuando hay conexión
- Indicador visual de estado de sync

---

### 4.4. Flujo F04: Cambio de Estado Vital

**Descripción:** Transición de estado vital del equino (ej: Activo → En_Rescate).

**Precondiciones:**
- Usuario autenticado con rol veterinario o coordinador
- Equino en estado válido para transición
- Documentación de soporte (si aplica)

**Pasos:**

1. **Selección de equino**: Buscar o seleccionar de lista
2. **Estado actual**: Mostrar estado actual claramente
3. **Nuevo estado**: Dropdown con transiciones válidas
4. **Justificación**: Textarea obligatorio (mínimo 50 caracteres)
5. **Documentación de soporte**: Upload de certificado/foto (si aplica)
6. **Revisión**: Resumen de cambios
7. **Confirmación**: Modal con advertencia si es irreversible
8. **Procesamiento**: Loading state con progress
9. **Éxito**: Success message + notificación a stakeholders

**Validaciones:**
- Transición válida según máquina de estados
- Justificación mínima 50 caracteres
- Documento firmado con PQC (si aplica)

**Excepciones:**
- Transición inválida → Error con explicación
- Falta documentación → Error con lista de documentos requeridos
- Legal Hold activo → Error con contacto de Legal Counsel

---

## 5. Wireframes Descriptivos

### 5.1. Wireframe: Dashboard Principal

```
┌─────────────────────────────────────────────────────────────┐
│  HAYATE Logo          [Search]  [Notifications]  [Profile]  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Welcome back, María!                                       │
│  Refugio Los Aromos                                         │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Quick Actions                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ + Nuevo  │ │ 🔍 Buscar│ │ 📊 Report│ │ ⚙️ Config│      │
│  │ Equino   │ │ Equino   │ │ es       │ │ uración  │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
├─────────────────────────────────────────────────────────────┤
│  Stats Overview                                             │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐             │
│  │ 156        │ │ 12         │ │ 98%        │             │
│  │ Equinos    │ │ En Rescate │ │ Salud      │             │
│  │ Activos    │ │            │ │            │             │
│  └────────────┘ └────────────┘ └────────────┘             │
├─────────────────────────────────────────────────────────────┤
│  Recent Activity                                            │
│  • Relámpago - Estado cambiado a Activo (2h ago)           │
│  • Tormenta - Vacunación registrada (5h ago)               │
│  • Nuevo equino NN registrado (1d ago)                     │
└─────────────────────────────────────────────────────────────┘
```

**Componentes:**
- **Header**: Logo, search bar, notifications, profile
- **Quick Actions**: 4 botones de acciones frecuentes
- **Stats Overview**: 3 cards con métricas clave
- **Recent Activity**: Lista de últimas actividades

**Accessibility:**
- ARIA labels en todos los botones
- Keyboard navigation (Tab order)
- High contrast mode support
- Screen reader friendly

---

### 5.2. Wireframe: Formulario de Registro (Paso 1)

```
┌─────────────────────────────────────────────────────────────┐
│  ← Back          Registrar Equino          Step 1 of 4      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Datos Básicos                                              │
│                                                             │
│  Nombre *                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Relámpago                                           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Sexo *                                                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                   │
│  │ ○ Macho  │ │ ○ Hembra │ │ ○ Capon  │                   │
│  └──────────┘ └──────────┘ └──────────┘                   │
│                                                             │
│  Raza                                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Criollo                                         🔍  │   │
│  └─────────────────────────────────────────────────────┘   │
│  Sugerencias: Criollo, Árabe, Pura Sangre Inglés           │
│                                                             │
│  Fecha de Nacimiento                                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 15/05/2020                                      📅  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Capa/Color                                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Tordillo                                          ▼  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  [Cancelar]                              [Siguiente →]      │
└─────────────────────────────────────────────────────────────┘
```

**Componentes:**
- **Progress indicator**: Step 1 of 4
- **Text input**: Nombre con validation
- **Radio buttons**: Sexo (3 opciones)
- **Autocomplete**: Raza con sugerencias
- **Date picker**: Fecha de nacimiento
- **Dropdown**: Capa/Color

**Validation:**
- Nombre: 1-100 chars, required
- Sexo: required
- Raza: optional, autocomplete
- Fecha: optional, no future dates
- Capa: optional, predefined list

---

### 5.3. Wireframe: Perfil de Equino (Vista Completa)

```
┌─────────────────────────────────────────────────────────────┐
│  ← Back          Relámpago              [Edit] [Share]      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────┐  DID: did:hayate:550e8400...          │
│  │                 │  Estado: 🟢 Activo                    │
│  │   [Foto]        │  Raza: Criollo                        │
│  │                 │  Sexo: Macho                          │
│  └─────────────────┘  Nacimiento: 15/05/2020 (6 años)      │
│                       Capa: Tordillo                       │
├─────────────────────────────────────────────────────────────┤
│  Tabs: [Overview] [Health] [Genealogy] [Documents] [Activity]│
├─────────────────────────────────────────────────────────────┤
│  Overview                                                   │
│                                                             │
│  Identificadores                                            │
│  • Microchip: 032****012 [Verified ✓]                      │
│  • UELN: ARG****890 [Verified ✓]                           │
│  • SENASA: SEN-2020-12345                                  │
│                                                             │
│  Propietario                                                │
│  • Refugio Los Aromos (Santuario)                          │
│  • Desde: 10/12/2026                                       │
│  • [Ver historial completo]                                │
│                                                             │
│  Genealogía                                                 │
│  • Padre: [Ver perfil]                                     │
│  • Madre: [Ver perfil]                                     │
│  • [Ver árbol genealógico completo]                        │
│                                                             │
│  Documentos (3)                                             │
│  • Certificado de Nacimiento [PDF]                         │
│  • Certificado Sanitario [PDF]                             │
│  • Foto de Perfil [JPG]                                    │
│  • [Ver todos los documentos]                              │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Quick Actions                                              │
│  [Actualizar Datos] [Cambiar Estado] [Generar Pasaporte]   │
└─────────────────────────────────────────────────────────────┘
```

**Componentes:**
- **Header**: Nombre, acciones (Edit, Share)
- **Profile card**: Foto + datos básicos
- **Tabs**: 5 secciones (Overview, Health, Genealogy, Documents, Activity)
- **Identifiers section**: Lista de identificadores con status
- **Owner section**: Propietario actual + historial
- **Genealogy section**: Padre/Madre + link a árbol completo
- **Documents section**: Lista de documentos + download
- **Quick Actions**: 3 botones de acciones frecuentes

**Privacy:**
- Microchip sanitizado: `032****012`
- UELN sanitizado: `ARG****890`
- Owner DID no mostrado en vista pública

---

### 5.4. Wireframe: Cambio de Estado Vital

```
┌─────────────────────────────────────────────────────────────┐
│  ← Back          Cambiar Estado Vital                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Equino: Relámpago                                          │
│  Estado Actual: 🟢 Activo                                   │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Nuevo Estado *                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ En Rescate                                      ▼  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Transiciones válidas desde Activo:                         │
│  • En Rescate                                               │
│  • Retirado                                                 │
│  • Fallecido                                                │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Justificación *                                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Reporte de maltrato validado por HOUSHI. Equino     │   │
│  │ encontrado en condiciones de desnutrición severa.   │   │
│  │                                                     │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│  147/1000 caracteres                                        │
├─────────────────────────────────────────────────────────────┤
│  Documentación de Soporte                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 📎 reporte-maltrato.pdf (2.3 MB)                [×] │   │
│  │ 📎 fotos-evidencia.zip (15.7 MB)                [×] │   │
│  │ [+ Agregar documento]                               │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│  ⚠️ Esta acción será registrada con firma criográfica      │
│  y no podrá ser revertida fácilmente.                       │
│                                                             │
│  [Cancelar]                              [Confirmar Cambio] │
└─────────────────────────────────────────────────────────────┘
```

**Componentes:**
- **Current state display**: Estado actual con color
- **Dropdown**: Nuevo estado (solo transiciones válidas)
- **Valid help text**: Lista de transiciones válidas
- **Textarea**: Justificación (mínimo 50 chars)
- **File upload**: Documentación de soporte
- **Warning message**: Advertencia de irreversibilidad
- **Action buttons**: Cancelar + Confirmar

**Validation:**
- Nuevo estado: required, debe ser transición válida
- Justificación: required, mínimo 50 caracteres
- Documentación: optional pero recomendado

---

### 5.5. Wireframe: Búsqueda Avanzada

```
┌─────────────────────────────────────────────────────────────┐
│  ← Back          Búsqueda de Equinos                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 🔍 Buscar por nombre, microchip, UELN...            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Filtros Avanzados                          [Limpiar]       │
│                                                             │
│  Estado Vital                                               │
│  ☑ Activo  ☐ En Rescate  ☐ En Rehabilitación              │
│  ☐ Adoptado  ☐ Retirado  ☐ Fallecido  ☐ NN                │
│                                                             │
│  Raza                                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Todas las razas                                 ▼  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Sexo                                                       │
│  ☑ Macho  ☑ Hembra  ☐ Capon                               │
│                                                             │
│  Fecha de Nacimiento                                        │
│  Desde: [01/01/2015]  Hasta: [31/12/2026]                  │
│                                                             │
│  Ubicación                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Buenos Aires, Argentina                         🔍  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Aplicar Filtros]                                          │
├─────────────────────────────────────────────────────────────┤
│  156 resultados encontrados                                 │
│  Ordenar por: [Más recientes ▼]                             │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐   │
│  │ [Foto]  Relámpago                              🟢   │   │
│  │         Criollo • Macho • 6 años                    │   │
│  │         Buenos Aires, Argentina                     │   │
│  │         Microchip: 032****012                       │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ [Foto]  Tormenta                               🟢   │   │
│  │         Árabe • Hembra • 4 años                     │   │
│  │         Córdoba, Argentina                          │   │
│  │         Microchip: 032****013                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Cargar más resultados]                                    │
└─────────────────────────────────────────────────────────────┘
```

**Componentes:**
- **Search bar**: Búsqueda full-text
- **Filters panel**: Filtros avanzados colapsables
- **Checkboxes**: Multi-select para estado y sexo
- **Dropdowns**: Raza, ordenamiento
- **Date range**: Fecha de nacimiento
- **Location search**: Autocomplete de ubicación
- **Results list**: Cards con foto + datos básicos
- **Pagination**: "Cargar más" (infinite scroll)

**Performance:**
- Debounce en search bar (300ms)
- Lazy loading de resultados
- Cache de filtros frecuentes

---

## 6. Design System Components

### 6.1. Componentes Principales

#### **Button**

**Variantes:**
- **Primary**: Acciones principales (Guardar, Confirmar)
- **Secondary**: Acciones secundarias (Cancelar, Volver)
- **Danger**: Acciones destructivas (Eliminar, Revocar)
- **Ghost**: Acciones mínimas (Editar, Compartir)
- **Loading**: Estado de carga

**Tamaños:**
- **Small**: 32px height (tablas, formularios compactos)
- **Medium**: 40px height (formularios estándar)
- **Large**: 48px height (CTAs principales)

**Estados:**
- **Default**: Normal
- **Hover**: Feedback visual
- **Active**: Click en progreso
- **Disabled**: No disponible
- **Loading**: Procesando

**Accessibility:**
- ARIA labels descriptivos
- Keyboard focus visible
- Minimum touch target 44x44px

---

#### **Input Field**

**Tipos:**
- **Text**: Texto libre
- **Number**: Números
- **Email**: Emails
- **Date**: Fechas
- **Select**: Dropdowns
- **Textarea**: Texto largo
- **File**: Upload de archivos

**Estados:**
- **Default**: Normal
- **Focus**: Borde destacado
- **Error**: Borde rojo + mensaje
- **Success**: Borde verde + check
- **Disabled**: Opacidad reducida

**Validation:**
- Inline validation on blur
- Error messages claros y accionables
- Character counters cuando aplica

---

#### **Card**

**Variantes:**
- **Basic**: Contenido simple
- **Interactive**: Clickable con hover
- **Media**: Con imagen/video
- **Stats**: Con métricas

**Componentes internos:**
- Header (título + acciones)
- Body (contenido principal)
- Footer (acciones secundarias)

---

#### **Modal**

**Tipos:**
- **Confirmation**: Confirmar acciones
- **Form**: Formularios complejos
- **Detail**: Ver detalles completos
- **Alert**: Alertas importantes

**Comportamiento:**
- Backdrop clickeable para cerrar
- ESC key para cerrar
- Focus trap dentro del modal
- Scroll interno si contenido largo

---

### 6.2. Componentes Específicos de UMA

#### **EquinoCard**

**Props:**
- `equino`: Equino data
- `showOwner`: Boolean
- `showIdentifiers`: Boolean
- `onEdit`: Callback
- `onDelete`: Callback

**Layout:**
```
┌─────────────────────────────────┐
│ [Foto]  Nombre                  │
│         Raza • Sexo • Edad      │
│         Ubicación               │
│         Estado: 🟢 Activo       │
│                                 │
│ [Editar] [Ver Perfil]           │
└─────────────────────────────────┘
```

---

#### **IdentifierBadge**

**Props:**
- `type`: 'DID' | 'Microchip' | 'UELN' | etc.
- `value`: string
- `verified`: boolean
- `onVerify`: Callback

**Layout:**
```
┌──────────────────────────────┐
│ 🏷️ Microchip: 032****012 ✓  │
└──────────────────────────────┘
```

---

#### **StateTransitionButton**

**Props:**
- `currentState`: EstadoVital
- `allowedTransitions`: EstadoVital[]
- `onTransition`: Callback

**Layout:**
```
┌──────────────────────────────┐
│ Cambiar Estado:              │
│ [En Rescate] [Retirado]      │
└──────────────────────────────┘
```

---

## 7. Mobile-First y Offline-First UX

### 7.1. Mobile-First Design

**Breakpoints:**

| Breakpoint | Width | Layout |
|------------|-------|--------|
| **Mobile** | < 768px | Single column, stacked |
| **Tablet** | 768px - 1024px | 2 columns |
| **Desktop** | > 1024px | 3+ columns |

**Mobile-Specific Patterns:**

1. **Bottom Navigation**: 4-5 tabs principales
2. **Pull-to-refresh**: Actualizar datos
3. **Swipe actions**: Editar/eliminar en listas
4. **Floating Action Button (FAB)**: Acción principal
5. **Full-screen modals**: Formularios complejos

**Touch Targets:**
- Minimum 44x44px
- Spacing 8px entre targets
- Gestures: tap, swipe, long-press

---

### 7.2. Offline-First UX

**Indicadores de Estado:**

```
┌─────────────────────────────────────────┐
│  📶 Online - Todos los cambios sync     │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  📡 Offline - 3 cambios pendientes sync │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  ⚠️ Sync fallido - Reintentando...      │
└─────────────────────────────────────────┘
```

**Offline Capabilities:**

1. **Read cached data**: Ver datos previamente cargados
2. **Create records**: Registrar equinos NN
3. **Update records**: Modificar datos locales
4. **Queue actions**: Encolar acciones para sync
5. **Conflict resolution**: Resolver conflictos post-sync

**Sync Queue UI:**

```
┌─────────────────────────────────────────┐
│  Cola de Sincronización (3)             │
│                                         │
│  • Equino NN-001 creado                 │
│  • Relámpago: estado cambiado           │
│  • Foto subida: tormenta.jpg            │
│                                         │
│  [Sincronizar Ahora]                    │
└─────────────────────────────────────────┘
```

---

## 8. Accessibility (WCAG 2.1 AA)

### 8.1. WCAG 2.1 AA Requirements

**Perceivable:**
- Text alternatives for non-text content
- Captions for multimedia
- Content can be presented in different ways
- Content is easy to see and hear

**Operable:**
- All functionality available from keyboard
- Users have enough time to read content
- Content does not cause seizures
- Users can easily navigate and find content

**Understandable:**
- Text is readable and understandable
- Content appears and operates in predictable ways
- Users are helped to avoid and correct mistakes

**Robust:**
- Content can be interpreted by a wide variety of user agents

### 8.2. Implementation Checklist

**Color and Contrast:**
- Text contrast ratio ≥ 4.5:1 (normal text)
- Text contrast ratio ≥ 3:1 (large text)
- Non-text contrast ratio ≥ 3:1
- Not using color alone to convey information

**Keyboard Navigation:**
- All interactive elements keyboard accessible
- Focus visible on all interactive elements
- Logical tab order
- No keyboard traps

**Screen Readers:**
- ARIA labels on all interactive elements
- Semantic HTML (h1-h6, nav, main, etc.)
- Alt text on all images
- Form labels associated with inputs

**Forms:**
- Clear error messages
- Error identification and description
- Labels and instructions
- Error prevention on legal/financial submissions

**Multimedia:**
- Captions for videos
- Audio descriptions for videos
- Transcripts for audio

### 8.3. Testing Tools

| Tool | Purpose | Integration |
|------|---------|-------------|
| **axe-core** | Automated accessibility testing | Jest, Playwright |
| **Lighthouse** | Performance + accessibility audit | CI/CD |
| **WAVE** | Visual accessibility evaluation | Browser extension |
| **NVDA** | Screen reader testing | Manual |
| **VoiceOver** | Screen reader testing (iOS/Mac) | Manual |
| **JAWS** | Screen reader testing (Windows) | Manual |

---

## 9. Publication Firewall UX

### 9.1. Public Profile View

**What's Visible:**
- Equino name
- Breed
- Sex
- Age (calculated from birth year)
- Color/coat
- Vital status
- Profile photo (EXIF removed)
- General region (not exact location)
- Brief story (sanitized)

**What's Hidden:**
- Full microchip number
- Full UELN
- Full DID
- Owner information
- Exact location
- Medical history
- Legal documents
- Financial information

### 9.2. Privacy Indicators

```
┌─────────────────────────────────────────┐
│  🔒 Información Protegida               │
│                                         │
│  • Microchip: 032****012                │
│  • Ubicación: Buenos Aires, Argentina   │
│  • Propietario: Información privada     │
│                                         │
│  [¿Por qué está protegido?]             │
└─────────────────────────────────────────┘
```

**Tooltip on hover:**
> "Esta información está protegida para garantizar la seguridad del equino y la privacidad del propietario. Solo usuarios autorizados pueden acceder a la información completa."

### 9.3. Consent Management UX

**Preference Center:**

```
┌─────────────────────────────────────────┐
│  Configuración de Privacidad            │
│                                         │
│  Visibilidad del Perfil                 │
│  ○ Público (cualquiera puede ver)       │
│  ○ Solo contactos                       │
│  ● Privado (solo yo)                    │
│                                         │
│  Compartir Datos                        │
│  ☑ Permitir uso anonimizado para        │
│    investigación                        │
│  ☐ Compartir con federaciones ecuestres │
│  ☐ Compartir con aseguradoras           │
│                                         │
│  Notificaciones                         │
│  ☑ Cambios de estado                    │
│  ☑ Nuevos documentos                    │
│  ☐ Marketing y novedades                │
│                                         │
│  [Guardar Configuración]                │
└─────────────────────────────────────────┘
```

---

## 10. UX en Contextos Sensibles

### 10.1. Eutanasia Ética

**Design Principles:**
- **Empathy first**: Tone respectful and compassionate
- **No rush**: Allow time for decision
- **Clear information**: All options presented
- **Support resources**: Links to grief support
- **Multiple confirmations**: Prevent accidental actions

**Flow:**

1. **Initial proposal**: Veterinarian proposes euthanasia
2. **Information screen**: QoL score, alternatives, prognosis
3. **Reflection period**: 24-hour minimum wait
4. **Owner consent**: Explicit consent with ZKP
5. **Final confirmation**: Double confirmation modal
6. **Procedure**: Veterinarian performs procedure
7. **Memorial option**: Create digital memorial

**Microcopy Examples:**

**Proposal Screen:**
> "Basado en la evaluación de calidad de vida, el Dr. [Nombre] propone considerar la eutanasia ética para [Equino]. Esta es una decisión difícil y queremos acompañarte en este proceso."

**Reflection Period:**
> "Te recomendamos tomar al menos 24 horas para considerar esta decisión. Puedes hablar con el equipo veterinario en cualquier momento para resolver dudas."

**Final Confirmation:**
> "Esta acción es irreversible. [Equino] será eutanasiado de manera humanitaria. ¿Confirmas que deseas proceder?"

---

### 10.2. Fallecimiento

**Design Principles:**
- **Respect**: Honor the equino's memory
- **Support**: Provide grief resources
- **Clarity**: Clear next steps
- **Privacy**: Respect owner's privacy

**Flow:**

1. **Notification**: Owner notified of death
2. **Information**: Cause of death, next steps
3. **Documentation**: Death certificate generation
4. **Memorial option**: Create digital memorial
5. **Support resources**: Grief counseling links

**Memorial Page:**

```
┌─────────────────────────────────────────┐
│  En Memoria de Relámpago                │
│  2020 - 2027                            │
│                                         │
│  [Foto principal]                       │
│                                         │
│  "Un corazón noble que tocó muchas      │
│   vidas"                                │
│                                         │
│  Galería de fotos (12)                  │
│  Historias compartidas (5)              │
│  Velas virtuales (47)                   │
│                                         │
│  [Agregar historia] [Encender vela]     │
└─────────────────────────────────────────┘
```

---

### 10.3. Rescate de Maltrato

**Design Principles:**
- **Urgency**: Clear, fast actions
- **Evidence**: Easy photo/video upload
- **Anonymity**: Protect whistleblower
- **Support**: Resources for reporter

**Flow:**

1. **Report button**: Prominent "Reportar Maltrato" button
2. **Information**: What to report, evidence needed
3. **Evidence upload**: Photos, videos, location
4. **Anonymity option**: Choose to remain anonymous
5. **Submission**: Confirmation + case number
6. **Follow-up**: Status updates (optional)

**Microcopy:**

**Report Screen:**
> "Si sospechas maltrato animal, tu reporte puede salvar una vida. Toda la información es tratada con confidencialidad absoluta."

**Anonymity Option:**
> "Puedes elegir permanecer anónimo. Tu identidad estará protegida con tecnología criptográfica de última generación."

---

## 11. Internationalization (i18n)

### 11.1. Supported Languages

| Language | Code | Priority | Phase |
|----------|------|----------|-------|
| **Spanish (Argentina)** | es-AR | 🔴 Critical | Phase 1 |
| **English** | en-US | 🔴 Critical | Phase 1 |
| **Portuguese (Brazil)** | pt-BR | 🟡 High | Phase 2 |
| **French** | fr-FR | 🟢 Medium | Phase 3 |
| **German** | de-DE | 🟢 Medium | Phase 3 |

### 11.2. i18n Implementation

**File Structure:**

```
locales/
├── es-AR/
│   ├── common.json
│   ├── equinos.json
│   ├── adopcion.json
│   └── errors.json
├── en-US/
│   ├── common.json
│   ├── equinos.json
│   ├── adopcion.json
│   └── errors.json
└── pt-BR/
    ├── common.json
    ├── equinos.json
    ├── adopcion.json
    └── errors.json
```

**Example Translation:**

```json
// es-AR/equinos.json
{
  "register": "Registrar equino",
  "fields": {
    "nombre": "Nombre",
    "raza": "Raza",
    "sexo": {
      "macho": "Macho",
      "hembra": "Hembra",
      "capon": "Capón"
    },
    "estadoVital": {
      "activo": "Activo",
      "enRescate": "En Rescate",
      "fallecido": "Fallecido"
    }
  },
  "actions": {
    "save": "Guardar",
    "cancel": "Cancelar",
    "edit": "Editar",
    "delete": "Eliminar"
  }
}
```

```json
// en-US/equinos.json
{
  "register": "Register equine",
  "fields": {
    "nombre": "Name",
    "raza": "Breed",
    "sexo": {
      "macho": "Male",
      "hembra": "Female",
      "capon": "Gelding"
    },
    "estadoVital": {
      "activo": "Active",
      "enRescate": "In Rescue",
      "fallecido": "Deceased"
    }
  },
  "actions": {
    "save": "Save",
    "cancel": "Cancel",
    "edit": "Edit",
    "delete": "Delete"
  }
}
```

### 11.3. RTL Support

**Future Consideration:**
- Arabic (ar-SA)
- Hebrew (he-IL)

**Implementation:**
- CSS logical properties (margin-inline-start)
- Flexbox direction switching
- Icon mirroring where appropriate

---

## 12. Testing de UX

### 12.1. Usability Testing

**Methodology:**
- **Participants**: 5-8 users per persona
- **Sessions**: 60 minutes each
- **Tasks**: 5-7 critical tasks
- **Metrics**: Success rate, time on task, error rate, satisfaction

**Critical Tasks:**

1. Register a new equino with microchip
2. Search for equino by name
3. Change equino vital status
4. Generate Life Passport (VC)
5. View public profile
6. Update owner information
7. Upload document with PQC signature

**Metrics:**

| Task | Success Rate Target | Time Target | Error Rate Target |
|------|---------------------|-------------|-------------------|
| Register equino | > 90% | < 5 min | < 5% |
| Search equino | > 95% | < 30 sec | < 2% |
| Change status | > 85% | < 3 min | < 10% |
| Generate VC | > 80% | < 2 min | < 15% |
| View profile | > 95% | < 10 sec | < 2% |
| Update owner | > 85% | < 3 min | < 10% |
| Upload document | > 90% | < 2 min | < 5% |

### 12.2. A/B Testing

**Test Cases:**

1. **Registration flow**: Step-by-step vs. single page
2. **Search results**: List view vs. card view
3. **CTA buttons**: "Registrar" vs. "Nuevo Equino"
4. **Error messages**: Technical vs. friendly tone
5. **Loading states**: Spinner vs. skeleton screen

**Metrics:**
- Conversion rate
- Time on task
- User satisfaction (NPS)
- Error rate

### 12.3. Accessibility Testing

**Automated Tests:**
- axe-core in CI/CD
- Lighthouse accessibility audit
- WAVE browser extension

**Manual Tests:**
- Keyboard navigation
- Screen reader testing (NVDA, VoiceOver, JAWS)
- Color contrast verification
- Focus management

**Compliance:**
- WCAG 2.1 AA: 100% compliance target
- Section 508: Compliance for US users
- EN 301 549: Compliance for EU users

---

## 13. Métricas de UX

### 13.1. KPIs de UX

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **Task Completion Rate** | > 90% | Analytics | Mensual |
| **Time on Task** | < target por tarea | Analytics | Mensual |
| **Error Rate** | < 5% | Analytics | Mensual |
| **NPS (Net Promoter Score)** | > 60 | Survey | Trimestral |
| **CSAT (Customer Satisfaction)** | > 4.5/5 | Survey | Trimestral |
| **SUS (System Usability Scale)** | > 80 | Survey | Semestral |
| **Accessibility Score** | 100/100 | Lighthouse | Por release |
| **Mobile Usability** | 100/100 | Lighthouse | Por release |
| **Performance (LCP)** | < 2.5s | RUM | Continuo |
| **Performance (FID)** | < 100ms | RUM | Continuo |
| **Performance (CLS)** | < 0.1 | RUM | Continuo |

### 13.2. Dashboard de UX

```typescript
// ux-dashboard.ts
interface UXDashboard {
  taskMetrics: {
    averageCompletionRate: number;
    averageTimeOnTask: number; // seconds
    averageErrorRate: number;
  };
  satisfactionMetrics: {
    nps: number; // -100 to +100
    csat: number; // 1-5
    sus: number; // 0-100
  };
  accessibilityMetrics: {
    wcagCompliance: number; // percentage
    lighthouseScore: number; // 0-100
    screenReaderCompatibility: number; // percentage
  };
  performanceMetrics: {
    lcp: number; // seconds
    fid: number; // milliseconds
    cls: number;
  };
  alerts: Array<{
    type: string;
    severity: 'low' | 'medium' | 'high' | 'critical';
    message: string;
    timestamp: Date;
  }>;
  lastUpdated: Date;
}
```

### 13.3. Alertas de UX

| Alerta | Condición | Severidad | Acción |
|--------|-----------|-----------|--------|
| **Low task completion** | < 80% en tarea crítica | 🔴 Crítica | Investigar + rediseñar |
| **High error rate** | > 10% en formulario | 🟠 Alta | Revisar validación + UX |
| **NPS drop** | < 50 (de > 60) | 🟠 Alta | Survey + interviews |
| **Accessibility regression** | < 95% WCAG | 🔴 Crítica | Fix inmediato |
| **Performance degradation** | LCP > 3s | 🟠 Alta | Optimize + investigate |
| **Mobile usability issues** | < 90/100 | 🟡 Media | Fix en próximo sprint |

---

## 14. ADRs de UX

### 14.1. ADR-UX-UMA-001: Mobile-First con PWA para Rescatistas

- **Estado**: Aceptado
- **Contexto:** Rescatistas operan principalmente en campo con dispositivos móviles, a menudo sin conectividad.
- **Decisión:** Diseñar mobile-first con PWA (Progressive Web App) para instalación en dispositivos y operación offline.
- **Consecuencias:**
  - ✅ Experiencia optimizada para contexto de uso real
  - ✅ Offline-first nativo con service workers
  - ✅ Instalación sin app stores
  - ⚠️ Limitaciones de PWA vs. native apps (iOS)
  - ⚠️ Complejidad de service worker caching
  - ⚠️ Testing en múltiples dispositivos y OS

### 14.2. ADR-UX-UMA-002: Progressive Disclosure para Formularios Complejos

- **Estado**: Aceptado
- **Contexto:** El registro de equinos tiene muchos campos opcionales que pueden abrumar al usuario.
- **Decisión:** Implementar progressive disclosure con wizard de 4 pasos.
- **Consecuencias:**
  - ✅ Menor carga cognitiva
  - ✅ Mejor completion rate
  - ✅ Claridad en progreso
  - ⚠️ Más clicks para completar
  - ⚠️ Requiere state management entre pasos
  - ⚠️ Posible frustración si usuario quiere saltar pasos

### 14.3. ADR-UX-UMA-003: Skeleton Screens sobre Spinners

- **Estado**: Aceptado
- **Contexto:** Los spinners genéricos no dan contexto sobre qué está cargando.
- **Decisión:** Usar skeleton screens que muestren la estructura del contenido mientras carga.
- **Consecuencias:**
  - ✅ Mejor perceived performance
  - ✅ Usuario entiende qué está cargando
  - ✅ Reduce ansiedad de espera
  - ⚠️ Requiere diseño de skeletons por página
  - ⚠️ Implementación más compleja
  - ⚠️ Puede ser confuso si skeleton no match contenido final

### 14.4. ADR-UX-UMA-004: Undo en Acciones Críticas

- **Estado**: Aceptado
- **Contexto:** Acciones como eliminar equinos o cambiar estado vital son irreversibles y pueden causar errores.
- **Decisión:** Implementar undo window de 30 segundos para acciones críticas.
- **Consecuencias:**
  - ✅ Prevención de errores accidentales
  - ✅ Mayor confianza del usuario
  - ✅ Reducción de soporte técnico
  - ⚠️ Complejidad de implementación (state rollback)
  - ⚠️ No aplicable a todas las acciones (ej: legal holds)
  - ⚠️ Requiere clear UI feedback

### 14.5. ADR-UX-UMA-005: Publication Firewall con Privacy Indicators

- **Estado**: Aceptado
- **Contexto:** Los usuarios necesitan entender qué información es pública y qué es privada.
- **Decisión:** Implementar privacy indicators visuales claros en perfiles públicos.
- **Consecuencias:**
  - ✅ Transparencia en privacidad
  - ✅ Confianza de usuarios
  - ✅ Cumplimiento de privacy by design
  - ⚠️ Complejidad de UI con múltiples niveles
  - ⚠️ Requiere educación de usuarios
  - ⚠️ Posible confusión en sanitización

### 14.6. ADR-UX-UMA-006: Empathy in Sensitive Contexts

- **Estado**: Aceptado
- **Contexto:** HAYATE opera en contextos emocionalmente complejos (eutanasia, fallecimiento, rescate de maltrato).
- **Decisión:** Implementar patrones de diseño empático con tono cuidadoso, confirmaciones múltiples y recursos de apoyo.
- **Consecuencias:**
  - ✅ Respeto por el estado emocional del usuario
  - ✅ Prevención de errores en decisiones críticas
  - ✅ Confianza y credibilidad de la plataforma
  - ⚠️ Flujos más largos para acciones irreversibles
  - ⚠️ Requiere UX writing especializado
  - ⚠️ Testing con usuarios en contextos reales es delicado

### 14.7. ADR-UX-UMA-007: Accessibility Native desde el Diseño

- **Estado**: Aceptado
- **Contexto:** WCAG 2.1 AA es requisito legal y ético; no puede ser afterthought.
- **Decisión:** Integrar accessibility testing en CI/CD y diseño desde el inicio.
- **Consecuencias:**
  - ✅ Inclusión de usuarios con discapacidades
  - ✅ Cumplimiento legal (EU Accessibility Act, ADA)
  - ✅ Mejor UX para todos los usuarios
  - ⚠️ Mayor esfuerzo de diseño y desarrollo
  - ⚠️ Testing de accesibilidad requiere expertise
  - ⚠️ Algunos patrones de diseño pueden ser limitados

---

## 15. Referencias Cruzadas

### 15.1. Documentos del EPIC 01

| Documento | Relación |
|-----------|----------|
| `01_EPIC_Domain_Model.md` | Entidades expuestas en UI |
| `06_API_Contract_OpenAPI.md` | APIs consumidas por frontend |
| `09_NFR_and_Performance_Targets.md` | Performance targets de UX |
| `10_Privacy_Retention_LegalHold.md` | Publication Firewall UX |

### 15.2. Documentos de 00_Global

| Documento | Relación |
|-----------|----------|
| `UX_UI_Design_Guidelines.md` (E) | Guías globales de UX |
| `09_Cryptographic_Standards.md` (G) | PQC signatures en UI |
| `11_Privacy_Framework.md` (G) | Privacy by design |

### 15.3. Estándares Externos

| Estándar | Organización | URL | Aplicación |
|----------|--------------|-----|------------|
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accessibility |
| **WAI-ARIA** | W3C | https://www.w3.org/TR/wai-aria/ | Accessible rich applications |
| **Material Design** | Google | https://material.io/ | Design system reference |
| **Apple HIG** | Apple | https://developer.apple.com/design/ | iOS design guidelines |
| **Core Web Vitals** | Google | https://web.dev/vitals/ | Performance metrics |
| **PWA** | Google | https://web.dev/progressive-web-apps/ | Progressive web apps |

### 15.4. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Design** | Figma, Sketch | UI design y prototyping |
| **Design System** | Storybook, Zeroheight | Component documentation |
| **Accessibility** | axe-core, Lighthouse, WAVE | Automated a11y testing |
| **Performance** | Lighthouse, WebPageTest | Performance auditing |
| **i18n** | i18next, react-intl | Internationalization |
| **PWA** | Workbox, Lighthouse PWA audit | Progressive web apps |
| **UX Research** | UserTesting, Maze, Hotjar | User research y analytics |
| **Prototyping** | Figma, InVision, ProtoPie | Interactive prototypes |
| **User Testing** | Playwright, Cypress | Automated UX testing |
| **Analytics** | Google Analytics, Mixpanel, Amplitude | User behavior tracking |

---

## 16. Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de UX Flows and Wireframes con 10 principios, 5 user personas, 8 flujos principales, 5 wireframes descriptivos, design system components, mobile-first, offline-first, accessibility WCAG 2.1 AA, publication firewall UX, contextos sensibles, i18n, testing de UX, métricas y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Design Tokens (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/design-tokens.json`)
- **Anexo B:** Component Library en Storybook (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/storybook/`)
- **Anexo C:** Figma Design System (`https://figma.com/file/hayate-uma-design-system`)
- **Anexo D:** Accessibility Audit Reports (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/a11y-reports/`)
- **Anexo E:** UX Research Findings (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/ux-research/`)
- **Anexo F:** i18n Translation Files (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/locales/`)
- **Anexo G:** Performance Budgets (`01_EPIC_Identidad_y_Ciclo_Vida_Equino/annexes/performance-budgets.json`)
- **Anexo H:** WCAG 2.1 Guidelines (`https://www.w3.org/TR/WCAG21/`)
- **Anexo I:** WAI-ARIA Authoring Practices (`https://www.w3.org/TR/wai-aria-practices/`)
- **Anexo J:** Core Web Vitals Documentation (`https://web.dev/vitals/`)
- **Anexo K:** Material Design System (`https://material.io/design`)
- **Anexo L:** Apple Human Interface Guidelines (`https://developer.apple.com/design/human-interface-guidelines/`)

---

<div align="center">
<i>馬 — "Caballo" — UX empática y accesible como pilar de confianza en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al EPIC 01 — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene los flujos de UX y wireframes del motor UMA. Acceso obligatorio para UX Designers, Frontend Developers y Product Managers.</i>
</div>