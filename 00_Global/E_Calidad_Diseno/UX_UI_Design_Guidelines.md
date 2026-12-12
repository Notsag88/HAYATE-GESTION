# UX/UI Design Guidelines — Guías de Diseño de Experiencia e Interfaz de Usuario

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** E_Calidad_Diseño  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Diseño UX/UI — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Design Leads, Product Managers, Accessibility Officers y equipos de desarrollo frontend  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Diseño UX/UI](#2-principios-de-diseño-uxui)
- [3. Design System](#3-design-system)
- [4. Accesibilidad WCAG 2.1 AA](#4-accesibilidad-wcag-21-aa)
- [5. Internacionalización (i18n) y Localización](#5-internacionalización-i18n-y-localización)
- [6. Mobile-First y Responsive Design](#6-mobile-first-y-responsive-design)
- [7. Empatía Tecnológica](#7-empatía-tecnológica)
- [8. Publication Firewall UX](#8-publication-firewall-ux)
- [9. Offline UX](#9-offline-ux)
- [10. Performance UX (Core Web Vitals)](#10-performance-ux-core-web-vitals)
- [11. UX por Rol de Usuario](#11-ux-por-rol-de-usuario)
- [12. UX Writing y Microcopy](#12-ux-writing-y-microcopy)
- [13. Testing de UX](#13-testing-de-ux)
- [14. ADRs de Diseño UX/UI](#14-adrs-de-diseño-uxui)
- [15. Referencias Cruzadas](#15-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Estas **UX/UI Design Guidelines** definen los estándares de diseño de experiencia e interfaz de usuario para todo el ecosistema HAYATE. Es el documento de referencia para garantizar que las ~251 funcionalidades distribuidas en 15 EPICs no solo funcionen correctamente, sino que sean **intuitivas, accesibles, empáticas y performantes** para todos los usuarios: desde rescatistas en campo sin conectividad hasta donantes que buscan transparencia, desde veterinarios que necesitan precisión clínica hasta adoptantes que buscan conexión emocional.

### 1.2. Alcance

Este documento cubre:

- ✅ **Design System** completo con tokens, componentes y patrones
- ✅ **Accesibilidad WCAG 2.1 AA** como mínimo, AAA como target
- ✅ **Internacionalización** nativa (español, inglés, portugués, francés, alemán)
- ✅ **Mobile-First** con responsive design para todos los breakpoints
- ✅ **Empatía tecnológica** para contextos sensibles (rescate, fallecimiento, eutanasia)
- ✅ **Publication Firewall UX** para mostrar información sin comprometer privacidad
- ✅ **Offline UX** para operación sin conectividad
- ✅ **Performance UX** con Core Web Vitals optimizados
- ✅ **UX por rol** para los 8+ perfiles de usuario
- ✅ **UX Writing** con tono y voz consistentes

### 1.3. Principios Fundamentales

1. **Human-Centered Design**: Cada decisión de diseño se valida con usuarios reales.
2. **Accessibility First**: WCAG 2.1 AA no es un target; es el mínimo aceptable.
3. **Empathy over Efficiency**: En contextos sensibles (eutanasia, rescate), la empatía precede a la eficiencia.
4. **Progressive Disclosure**: Mostrar complejidad solo cuando es necesaria.
5. **Consistency**: Patrones consistentes en toda la plataforma.
6. **Performance as UX**: Latencia > 200ms es una falla de UX.
7. **Offline by Default**: La UX debe funcionar sin conectividad.
8. **Privacy by Design**: La privacidad se integra en la UX, no se agrega después.

---

## 2. Principios de Diseño UX/UI

### 2.1. Los 12 Principios de Diseño HAYATE

| # | Principio | Descripción | Ejemplo de Aplicación |
|---|-----------|-------------|----------------------|
| **UX1** | **Clarity over Cleverness** | La claridad siempre precede a la creatividad | Labels explícitos, no iconos crípticos |
| **UX2** | **Consistency** | Mismos patrones en toda la plataforma | Botones primarios siempre del mismo color |
| **UX3** | **Feedback** | El sistema siempre responde a las acciones | Loading states, success messages, error details |
| **UX4** | **Forgiveness** | Permitir deshacer acciones críticas | "Undo" en eliminaciones, confirmaciones en acciones destructivas |
| **UX5** | **Efficiency** | Minimizar pasos para tareas frecuentes | Atajos de teclado, autocompletado, defaults inteligentes |
| **UX6** | **Accessibility** | Diseñar para todos, incluyendo discapacidades | Contraste AA, navegación por teclado, screen readers |
| **UX7** | **Empathy** | Contexto emocional del usuario | Tono cuidadoso en notificaciones de fallecimiento |
| **UX8** | **Trust** | Transparencia y seguridad visibles | Indicadores de cifrado, verificación de identidad |
| **UX9** | **Simplicity** | Eliminar lo innecesario | Progressive disclosure, no sobrecargar con opciones |
| **UX10** | **Performance** | Velocidad como feature | Skeleton screens, lazy loading, optimización de imágenes |
| **UX11** | **Offline-First** | Funcionar sin conectividad | Indicadores de sync, cola de acciones pendientes |
| **UX12** | **Privacy** | Privacidad visible y controlable | Consentimientos granulares, indicadores de datos protegidos |

### 2.2. Comparación: UX Tradicional vs. HAYATE

| Aspecto | UX Tradicional | UX HAYATE |
|---------|----------------|-----------|
| **Accesibilidad** | Audit anual | Automated en CI/CD, WCAG 2.1 AA mínimo |
| **Performance** | Optimización post-launch | Performance budgets desde el diseño |
| **Offline** | No considerado | Native offline-first con CRDTs |
| **Empatía** | Genérica | Context-aware (rescate, fallecimiento, adopción) |
| **Privacidad** | Legal terms | UX visible con controles granulares |
| **i18n** | Traducción post-launch | Nativa desde el diseño |
| **Mobile** | Responsive adaptativo | Mobile-first con PWA |
| **Feedback** | Genérico | Contextual y empático |

---

## 3. Design System

### 3.1. Arquitectura del Design System

```plantuml
@startuml Design_System_Architecture
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Arquitectura del Design System — HAYATE (疾風)

package "🎨 Foundation" {
    rectangle "Color Tokens" as Colors
    rectangle "Typography Tokens" as Typography
    rectangle "Spacing Tokens" as Spacing
    rectangle "Border Radius" as Radius
    rectangle "Shadow Tokens" as Shadows
    rectangle "Motion Tokens" as Motion
}

package "🧩 Components" {
    rectangle "Atoms\n(Button, Input, Icon)" as Atoms
    rectangle "Molecules\n(SearchBar, Card)" as Molecules
    rectangle "Organisms\n(Header, Form)" as Organisms
    rectangle "Templates\n(Page Layouts)" as Templates
}

package "📋 Patterns" {
    rectangle "Navigation" as Nav
    rectangle "Data Display" as Data
    rectangle "Feedback" as Feedback
    rectangle "Input" as Input
    rectangle "Accessibility" as A11y
}

package "🛠️ Tools" {
    rectangle "Figma Library" as Figma
    rectangle "Storybook" as Storybook
    rectangle "Documentation" as Docs
    rectangle "Testing" as Testing
}

Colors --> Atoms : "Define"
Typography --> Atoms : "Define"
Spacing --> Molecules : "Define"
Atoms --> Molecules : "Componen"
Molecules --> Organisms : "Componen"
Organisms --> Templates : "Componen"
Templates --> Nav : "Implement"
Templates --> Data : "Implement"
Templates --> Feedback : "Implement"
Figma --> Storybook : "Sync"
Storybook --> Docs : "Generate"
Testing --> Storybook : "Validate"

@enduml
```

### 3.2. Design Tokens

**Color Tokens:**

```typescript
// tokens/colors.ts
export const colors = {
  // Primary
  primary: {
    50: '#E6F4FF',
    100: '#BAE0FF',
    200: '#7EC8FF',
    300: '#40A9FF',
    400: '#1890FF',
    500: '#096DD9',
    600: '#0050B3',
    700: '#003A8C',
    800: '#002766',
    900: '#001540'
  },
  
  // Semantic
  success: {
    light: '#B7EB8F',
    main: '#52C41A',
    dark: '#237804'
  },
  warning: {
    light: '#FFE58F',
    main: '#FAAD14',
    dark: '#AD6800'
  },
  error: {
    light: '#FFA39E',
    main: '#F5222D',
    dark: '#A8071A'
  },
  info: {
    light: '#91D5FF',
    main: '#1890FF',
    dark: '#003A8C'
  },
  
  // Neutral
  neutral: {
    0: '#FFFFFF',
    50: '#FAFAFA',
    100: '#F5F5F5',
    200: '#E8E8E8',
    300: '#D9D9D9',
    400: '#BFBFBF',
    500: '#8C8C8C',
    600: '#595959',
    700: '#262626',
    800: '#1F1F1F',
    900: '#141414'
  },
  
  // Equine-specific (contextual)
  equine: {
    rescue: '#FF6B6B',      // Rojo para rescates
    rehabilitation: '#4ECDC4', // Verde para rehabilitación
    adoption: '#45B7D1',     // Azul para adopción
    memorial: '#96CEB4',     // Verde suave para memoriales
    veterinary: '#FFEAA7'    // Amarillo para veterinaria
  }
};
```

**Typography Tokens:**

```typescript
// tokens/typography.ts
export const typography = {
  fontFamily: {
    primary: "'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif",
    secondary: "'Merriweather', Georgia, serif",
    mono: "'Fira Code', 'Courier New', monospace"
  },
  
  fontSize: {
    xs: '0.75rem',    // 12px
    sm: '0.875rem',   // 14px
    base: '1rem',     // 16px
    lg: '1.125rem',   // 18px
    xl: '1.25rem',    // 20px
    '2xl': '1.5rem',  // 24px
    '3xl': '1.875rem', // 30px
    '4xl': '2.25rem',  // 36px
    '5xl': '3rem'      // 48px
  },
  
  fontWeight: {
    light: 300,
    regular: 400,
    medium: 500,
    semibold: 600,
    bold: 700
  },
  
  lineHeight: {
    tight: 1.25,
    normal: 1.5,
    relaxed: 1.75
  }
};
```

### 3.3. Component Library

**Componentes Atómicos:**

| Componente | Variantes | Uso | Accesibilidad |
|------------|-----------|-----|---------------|
| **Button** | Primary, Secondary, Tertiary, Danger, Ghost | Acciones principales | ARIA labels, keyboard focus |
| **Input** | Text, Number, Email, Password, Search | Entrada de datos | Labels asociados, error messages |
| **Select** | Single, Multi, Searchable | Selección de opciones | ARIA expanded, keyboard navigation |
| **Checkbox** | Single, Group | Opciones booleanas | ARIA checked, group labeling |
| **Radio** | Group | Selección única | ARIA checked, group labeling |
| **Toggle** | On/Off | Activar/desactivar | ARIA checked, keyboard |
| **Icon** | 200+ icons | Visual indicators | ARIA labels, decorative flag |
| **Avatar** | User, Equine, Organization | Representación visual | Alt text, fallback |
| **Badge** | Status, Count, Notification | Indicadores | Color + text redundancy |
| **Tooltip** | Information, Warning | Contextual help | ARIA describedby, keyboard |

**Componentes Moleculares:**

| Componente | Composición | Uso |
|------------|-------------|-----|
| **SearchBar** | Input + Button + Icon | Búsqueda global |
| **Card** | Container + Header + Body + Footer | Contenedores de información |
| **FormItem** | Label + Input + Error + Help | Formularios accesibles |
| **Alert** | Icon + Message + Action | Notificaciones contextuales |
| **Breadcrumb** | Link + Separator | Navegación jerárquica |
| **Pagination** | Button + Input + Text | Navegación de listas |
| **Tabs** | TabList + Tab + TabPanel | Contenido organizado |
| **Modal** | Overlay + Container + Header + Body + Footer | Diálogos modales |
| **Dropdown** | Trigger + Menu + MenuItem | Menús contextuales |
| **Toast** | Container + Message + Action | Notificaciones temporales |

**Componentes Organismos:**

| Componente | Composición | Uso |
|------------|-------------|-----|
| **Header** | Logo + Navigation + Search + UserMenu | Navegación principal |
| **Sidebar** | Navigation + CollapsibleSections | Navegación secundaria |
| **Footer** | Links + Legal + Social | Pie de página |
| **DataTable** | Header + Rows + Pagination + Filters | Tablas de datos |
| **Form** | FormItems + Actions + Validation | Formularios complejos |
| **Dashboard** | Cards + Charts + KPIs | Paneles de control |
| **Timeline** | Events + Connectors | Historiales cronológicos |
| **Map** | Markers + Clusters + Controls | Visualización geográfica |

### 3.4. Storybook Documentation

```typescript
// Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'Components/Atoms/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'tertiary', 'danger', 'ghost']
    },
    size: {
      control: 'select',
      options: ['sm', 'md', 'lg']
    },
    disabled: {
      control: 'boolean'
    },
    loading: {
      control: 'boolean'
    }
  }
};

export default meta;
type Story = StoryObj<typeof Button>;

export const Primary: Story = {
  args: {
    variant: 'primary',
    children: 'Guardar cambios'
  }
};

export const Secondary: Story = {
  args: {
    variant: 'secondary',
    children: 'Cancelar'
  }
};

export const Danger: Story = {
  args: {
    variant: 'danger',
    children: 'Eliminar equino'
  }
};

export const Loading: Story = {
  args: {
    variant: 'primary',
    loading: true,
    children: 'Guardando...'
  }
};

export const Disabled: Story = {
  args: {
    variant: 'primary',
    disabled: true,
    children: 'No disponible'
  }
};
```

---

## 4. Accesibilidad WCAG 2.1 AA

### 4.1. WCAG 2.1 AA Requirements

**Nivel A (Must Have):**

| Criterio | Descripción | Implementación HAYATE |
|----------|-------------|----------------------|
| **1.1.1** Non-text Content | Alt text para imágenes | Obligatorio en todas las imágenes |
| **1.3.1** Info and Relationships | Estructura semántica | HTML5 semántico, ARIA roles |
| **1.3.2** Meaningful Sequence | Orden lógico | DOM order = visual order |
| **1.4.1** Use of Color | No solo color para información | Iconos + texto + color |
| **2.1.1** Keyboard | Navegación completa por teclado | Tab, Enter, Space, Escape |
| **2.1.2** No Keyboard Trap | No atrapar foco | Focus management en modales |
| **2.4.1** Bypass Blocks | Skip links | "Saltar al contenido principal" |
| **2.4.2** Page Titled | Títulos descriptivos | `<title>` dinámico por página |
| **2.4.3** Focus Order | Orden de foco lógico | Tab order = lectura |
| **2.4.4** Link Purpose | Links autoexplicativos | "Ver perfil de Relámpago" no "Click aquí" |
| **3.1.1** Language of Page | Idioma declarado | `<html lang="es">` |
| **3.2.1** On Focus | No cambios al hacer foco | Sin auto-submit en focus |
| **3.2.2** On Input | No cambios al input | Validación on-blur, no on-input |
| **3.3.1** Error Identification | Errores identificados | Mensajes claros + campo resaltado |
| **3.3.2** Labels or Instructions | Labels en inputs | `<label for="...">` obligatorio |
| **4.1.1** Parsing | HTML válido | Validación en CI/CD |
| **4.1.2** Name, Role, Value | ARIA correcto | Roles, states, properties |

**Nivel AA (Should Have):**

| Criterio | Descripción | Implementación HAYATE |
|----------|-------------|----------------------|
| **1.4.3** Contrast (Minimum) | 4.5:1 para texto normal | Verificado con axe-core |
| **1.4.4** Resize text | Hasta 200% sin pérdida | Relative units (rem, em) |
| **1.4.5** Images of Text | No usar imágenes de texto | Icon fonts + SVG |
| **2.4.5** Multiple Ways | Múltiples formas de navegar | Search + Menu + Breadcrumbs |
| **2.4.6** Headings and Labels | Descriptivos | Jerarquía h1-h6 correcta |
| **2.4.7** Focus Visible | Foco visible | Outline 2px solid primary |
| **3.1.2** Language of Parts | Idioma de fragmentos | `lang` attribute en spans |
| **3.2.3** Consistent Navigation | Navegación consistente | Mismo menú en todas las páginas |
| **3.2.4** Consistent Identification | Identificación consistente | Mismos iconos para mismas acciones |
| **3.3.3** Error Suggestion | Sugerencias de corrección | "El microchip debe tener 15 dígitos" |
| **3.3.4** Error Prevention (Legal) | Prevención en acciones legales | Confirmación + undo en adopciones |
| **4.1.3** Status Messages | Anuncios de estado | ARIA live regions |

### 4.2. Accessibility Testing Automation

```typescript
// tests/accessibility/a11y-audit.spec.ts
import { test, expect } from '@playwright/test';
import { injectAxe, getAxeResults, reportAxeViolations } from 'axe-playwright';

test.describe('WCAG 2.1 AA Compliance', () => {
  const pages = [
    '/',
    '/equinos',
    '/equinos/550e8400-e29b-41d4-a716-446655440000',
    '/adopcion',
    '/donaciones',
    '/transparencia',
    '/perfil'
  ];
  
  pages.forEach(page => {
    test(`${page} debe cumplir WCAG 2.1 AA`, async ({ page: browserPage }) => {
      await browserPage.goto(`https://app.hayate.io${page}`);
      await injectAxe(browserPage);
      
      const results = await getAxeResults(browserPage, {
        runOnly: {
          type: 'tag',
          values: ['wcag2a', 'wcag2aa', 'wcag21aa']
        }
      });
      
      // No violations allowed
      if (results.violations.length > 0) {
        console.error('Accessibility violations:', results.violations);
      }
      
      expect(results.violations).toHaveLength(0);
    });
  });
});
```

### 4.3. Accessibility Checklist

**Pre-merge Checklist:**

- [ ] Todos los imágenes tienen `alt` text descriptivo
- [ ] Formularios tienen `<label>` asociados con `for`
- [ ] Contraste de color ≥ 4.5:1 para texto normal
- [ ] Contraste de color ≥ 3:1 para texto grande
- [ ] Navegación completa por teclado (Tab, Enter, Space, Escape)
- [ ] Focus visible en todos los elementos interactivos
- [ ] ARIA roles correctos en componentes custom
- [ ] ARIA labels en iconos y botones sin texto
- [ ] ARIA live regions para cambios dinámicos
- [ ] Skip link "Saltar al contenido principal"
- [ ] Jerarquía de headings correcta (h1 → h2 → h3)
- [ ] No usar color como único indicador
- [ ] Textos no son imágenes
- [ ] Idioma declarado en `<html lang="...">`
- [ ] Errores de formulario identificados y sugeridos
- [ ] Modales atrapan foco y retornan al trigger

---

## 5. Internacionalización (i18n) y Localización

### 5.1. Idiomas Soportados

| Idioma | Código | Prioridad | Fase | Consideraciones |
|--------|--------|-----------|------|-----------------|
| **Español (Argentina)** | es-AR | 🔴 Crítica | Fase 1 | Variantes regionales (vos/tú) |
| **Inglés** | en-US | 🔴 Crítica | Fase 1 | Internacional, FEI, Stud Books |
| **Portugués (Brasil)** | pt-BR | 🟡 Alta | Fase 2 | Mercado grande, LGPD |
| **Francés** | fr-FR | 🟢 Media | Fase 3 | FEI (sede en Suiza) |
| **Alemán** | de-DE | 🟢 Media | Fase 3 | Mercado ecuestre fuerte |
| **Italiano** | it-IT | 🟢 Media | Fase 3 | Mercado ecuestre fuerte |

### 5.2. i18n Implementation

**Estructura de archivos:**

```
locales/
├── es-AR/
│   ├── common.json
│   ├── equinos.json
│   ├── adopcion.json
│   ├── donaciones.json
│   └── errores.json
├── en-US/
│   ├── common.json
│   ├── equinos.json
│   ├── adopcion.json
│   ├── donaciones.json
│   └── errores.json
└── pt-BR/
    ├── common.json
    ├── equinos.json
    ├── adopcion.json
    ├── donaciones.json
    └── errores.json
```

**Ejemplo de traducción:**

```json
// locales/es-AR/equinos.json
{
  "title": "Gestión de Equinos",
  "register": "Registrar equino",
  "fields": {
    "microchip": "Microchip",
    "nombre": "Nombre",
    "especie": "Especie",
    "raza": "Raza",
    "sexo": {
      "macho": "Macho",
      "hembra": "Hembra",
      "capon": "Capón"
    },
    "estadoVital": {
      "activo": "Activo",
      "enRescate": "En rescate",
      "enRehabilitacion": "En rehabilitación",
      "retirado": "Retirado",
      "fallecido": "Fallecido"
    }
  },
  "actions": {
    "save": "Guardar",
    "cancel": "Cancelar",
    "delete": "Eliminar",
    "edit": "Editar"
  },
  "messages": {
    "success": "Equino registrado exitosamente",
    "error": "Error al registrar el equino",
    "confirmDelete": "¿Estás seguro de que deseas eliminar este equino?"
  }
}
```

**Uso en componentes React:**

```typescript
// components/EquinoForm.tsx
import { useTranslation } from 'react-i18next';

export function EquinoForm() {
  const { t } = useTranslation('equinos');
  
  return (
    <form>
      <label htmlFor="microchip">
        {t('fields.microchip')}
      </label>
      <input
        id="microchip"
        name="microchip"
        pattern="[0-9]{15}"
        aria-describedby="microchip-help"
      />
      <span id="microchip-help">
        {t('help.microchip', '15 dígitos numéricos')}
      </span>
      
      <label htmlFor="sexo">
        {t('fields.sexo')}
      </label>
      <select id="sexo" name="sexo">
        <option value="macho">{t('fields.sexo.macho')}</option>
        <option value="hembra">{t('fields.sexo.hembra')}</option>
        <option value="capon">{t('fields.sexo.capon')}</option>
      </select>
      
      <button type="submit">
        {t('actions.save')}
      </button>
    </form>
  );
}
```

### 5.3. Localización de Formatos

| Tipo | es-AR | en-US | pt-BR | fr-FR |
|------|-------|-------|-------|-------|
| **Fecha** | 10/12/2026 | 12/10/2026 | 10/12/2026 | 10/12/2026 |
| **Hora** | 14:30 | 2:30 PM | 14:30 | 14:30 |
| **Número** | 1.234,56 | 1,234.56 | 1.234,56 | 1 234,56 |
| **Moneda** | $ 1.234,56 | $1,234.56 | R$ 1.234,56 | 1 234,56 € |
| **Teléfono** | +54 11 1234-5678 | +1 (555) 123-4567 | +55 11 1234-5678 | +33 1 23 45 67 89 |

---

## 6. Mobile-First y Responsive Design

### 6.1. Breakpoints

```typescript
// tokens/breakpoints.ts
export const breakpoints = {
  xs: '0px',        // Mobile pequeño
  sm: '480px',      // Mobile grande
  md: '768px',      // Tablet
  lg: '1024px',     // Desktop pequeño
  xl: '1280px',     // Desktop grande
  '2xl': '1536px'   // Desktop extra grande
};
```

### 6.2. Mobile-First Approach

**Ejemplo de componente responsive:**

```css
/* Mobile-first styles */
.card {
  padding: 1rem;
  margin-bottom: 1rem;
}

.card__title {
  font-size: 1.125rem;
  margin-bottom: 0.5rem;
}

.card__body {
  font-size: 0.875rem;
  line-height: 1.5;
}

/* Tablet and up */
@media (min-width: 768px) {
  .card {
    padding: 1.5rem;
    display: grid;
    grid-template-columns: 200px 1fr;
    gap: 1.5rem;
  }
  
  .card__title {
    font-size: 1.5rem;
  }
  
  .card__body {
    font-size: 1rem;
  }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .card {
    grid-template-columns: 300px 1fr;
  }
}
```

### 6.3. PWA (Progressive Web App)

**manifest.json:**

```json
{
  "name": "HAYATE - Sistema de Gestión Equina",
  "short_name": "HAYATE",
  "description": "Plataforma premium para gestión del ciclo de vida equino",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#FFFFFF",
  "theme_color": "#096DD9",
  "orientation": "portrait-primary",
  "icons": [
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ],
  "categories": ["business", "productivity"],
  "lang": "es-AR"
}
```

**Service Worker para offline:**

```javascript
// sw.js
const CACHE_NAME = 'hayate-v1.0.0';
const OFFLINE_URL = '/offline.html';

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll([
        '/',
        '/offline.html',
        '/styles/main.css',
        '/scripts/main.js',
        '/icons/icon-192x192.png'
      ]);
    })
  );
  self.skipWaiting();
});

self.addEventListener('fetch', (event) => {
  if (event.request.mode === 'navigate') {
    event.respondWith(
      fetch(event.request).catch(() => {
        return caches.match(OFFLINE_URL);
      })
    );
  }
});
```

---

## 7. Empatía Tecnológica

### 7.1. Contextos Emocionales Sensibles

HAYATE opera en contextos emocionalmente complejos que requieren diseño empático:

| Contexto | Emoción del Usuario | Principio de Diseño | Ejemplo |
|----------|---------------------|---------------------|---------|
| **Rescate de equino maltratado** | Angustia, urgencia, impotencia | Claridad + eficiencia + soporte | UI minimalista, pasos claros, contacto de emergencia visible |
| **Eutanasia** | Dolor, culpa, decisión difícil | Empatía + tiempo + validación | Tono cuidadoso, sin prisa, confirmación múltiple, recursos de apoyo |
| **Fallecimiento** | Duelo, tristeza | Respeto + memoria + privacidad | Colores suaves, espacio para memorial, controles de privacidad |
| **Adopción** | Esperanza, ansiedad, amor | Transparencia + guía + confianza | Proceso claro, información completa, soporte post-adopción |
| **Denuncia de maltrato** | Miedo, valentía, vulnerabilidad | Anonimato + seguridad + validación | ZKP visible, confirmación de anonimato, recursos legales |
| **Donación** | Generosidad, confianza, impacto | Transparencia + gratitud + impacto | Dashboard de impacto, certificados, historias de éxito |

### 7.2. Design Patterns para Contextos Sensibles

**Patrón: Confirmación Empática para Acciones Irreversibles**

```typescript
// components/EuthanasiaConfirmation.tsx
export function EuthanasiaConfirmation({ equino, onConfirm, onCancel }) {
  const [step, setStep] = useState(1);
  const [reason, setReason] = useState('');
  
  return (
    <Modal size="lg" aria-labelledby="euthanasia-title">
      {step === 1 && (
        <div>
          <h2 id="euthanasia-title">
            Confirmar eutanasia de {equino.nombre}
          </h2>
          <p>
            Entendemos que esta es una decisión difícil. Por favor, 
            tomáte el tiempo que necesites.
          </p>
          <p>
            <strong>Equino:</strong> {equino.nombre}
          </p>
          <p>
            <strong>QoL Score:</strong> {equino.qolScore}/10
          </p>
          <p>
            <strong>Recomendación veterinaria:</strong> {equino.vetRecommendation}
          </p>
          <Button onClick={() => setStep(2)} variant="secondary">
            Continuar
          </Button>
          <Button onClick={onCancel} variant="ghost">
            Necesito más tiempo
          </Button>
        </div>
      )}
      
      {step === 2 && (
        <div>
          <h2>Razón de la eutanasia</h2>
          <p>
            Por favor, describí la razón principal. Esta información 
            será registrada con firma criptográfica para validez legal.
          </p>
          <Textarea
            label="Razón"
            value={reason}
            onChange={setReason}
            required
            aria-required="true"
          />
          <Button 
            onClick={() => setStep(3)} 
            variant="secondary"
            disabled={!reason.trim()}
          >
            Continuar
          </Button>
          <Button onClick={() => setStep(1)} variant="ghost">
            Volver
          </Button>
        </div>
      )}
      
      {step === 3 && (
        <div>
          <h2>Confirmación final</h2>
          <Alert variant="warning">
            Esta acción es irreversible. El equino será eutanasiado 
            y su estado cambiará a "Fallecido" permanentemente.
          </Alert>
          <Checkbox
            label="Confirmo que he considerado todas las alternativas"
            required
          />
          <Checkbox
            label="Entiendo que esta acción no se puede deshacer"
            required
          />
          <Button 
            onClick={onConfirm} 
            variant="danger"
            disabled={!allChecked}
          >
            Confirmar eutanasia
          </Button>
          <Button onClick={() => setStep(2)} variant="ghost">
            Volver
          </Button>
        </div>
      )}
    </Modal>
  );
}
```

### 7.3. Tono y Voz por Contexto

| Contexto | Tono | Voz | Ejemplo de Microcopy |
|----------|------|-----|---------------------|
| **Rescate** | Urgente pero calmado | Directo, claro | "Equino rescatado. Triage iniciado. Equipo en camino." |
| **Eutanasia** | Respetuoso, compasivo | Suave, validador | "Entendemos que esta es una decisión difícil. Estamos aquí para acompañarte." |
| **Fallecimiento** | Solemne, respetuoso | Formal, cálido | "Relámpago ha partido. Su memoria vivirá en quienes lo amaron." |
| **Adopción** | Esperanzador, celebratorio | Alegre, inclusivo | "¡Felicitaciones! Relámpago ha encontrado su hogar para siempre." |
| **Denuncia** | Seguro, validador | Confidencial, empoderador | "Tu identidad está protegida criptográficamente. Gracias por tu valentía." |
| **Donación** | Agradecido, transparente | Claro, impactante | "Tu donación de $500 alimentará a 3 equinos durante un mes." |

---

## 8. Publication Firewall UX

### 8.1. Qué Mostrar vs. Qué Ocultar

El **Publication Firewall** no solo sanitiza datos técnicamente; también guía la UX para mostrar información de forma segura:

| Dato | Mostrar en Portal Público | Ocultar/Sanitizar | Alternativa UX |
|------|---------------------------|-------------------|----------------|
| **Ubicación exacta del equino** | ❌ Nunca | Coordenadas GPS | Región aproximada ("Buenos Aires, Argentina") |
| **Identidad del denunciante** | ❌ Nunca | Nombre, contacto, DNI | "Denunciante anónimo protegido criptográficamente" |
| **Historial médico detallado** | ⚠️ Resumido | Diagnósticos sensibles | Resumen general ("En tratamiento de rehabilitación") |
| **Fotos con metadata EXIF** | ⚠️ Sanitizadas | GPS, cámara, fecha exacta | Fotos sin metadata, fecha aproximada |
| **Propietario anterior** | ❌ Nunca | Nombre, contacto | "Rescatado de situación de vulnerabilidad" |
| **Causa de fallecimiento** | ⚠️ General | Detalles forenses | "Fallecimiento natural" o "Eutanasia por calidad de vida" |
| **Monto de donaciones individuales** | ❌ Nunca | Montos específicos | "150 donantes contribuyeron a esta campaña" |
| **Datos de adoptantes** | ❌ Nunca | PII completa | "Adoptado por familia verificada" |

### 8.2. UX Patterns para Publication Firewall

**Patrón: Indicador de Privacidad**

```typescript
// components/PrivacyIndicator.tsx
export function PrivacyIndicator({ level, explanation }) {
  const icons = {
    public: <Icon name="globe" />,
    restricted: <Icon name="lock" />,
    private: <Icon name="eye-off" />,
    anonymous: <Icon name="user-x" />
  };
  
  const labels = {
    public: 'Información pública',
    restricted: 'Información restringida',
    private: 'Información privada',
    anonymous: 'Identidad protegida criptográficamente'
  };
  
  return (
    <div className="privacy-indicator" role="status" aria-live="polite">
      {icons[level]}
      <span>{labels[level]}</span>
      {explanation && (
        <Tooltip content={explanation}>
          <Icon name="info" aria-label="Más información sobre privacidad" />
        </Tooltip>
      )}
    </div>
  );
}
```

**Patrón: Sanitización Visual**

```typescript
// components/SanitizedLocation.tsx
export function SanitizedLocation({ exactLocation, region }) {
  const [showDetails, setShowDetails] = useState(false);
  
  return (
    <div className="sanitized-location">
      <div className="location-public">
        <Icon name="map-pin" />
        <span>{region}</span>
        <PrivacyIndicator level="restricted" />
      </div>
      
      {showDetails && (
        <Alert variant="info">
          La ubicación exacta está protegida para seguridad del equino. 
          Solo personal autorizado puede acceder a esta información.
        </Alert>
      )}
      
      <Button
        variant="ghost"
        size="sm"
        onClick={() => setShowDetails(!showDetails)}
        aria-expanded={showDetails}
      >
        {showDetails ? 'Ocultar detalles' : 'Ver por qué'}
      </Button>
    </div>
  );
}
```

---

## 9. Offline UX

### 9.1. Indicadores de Estado de Conectividad

```typescript
// components/ConnectivityStatus.tsx
export function ConnectivityStatus() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);
  const [pendingSync, setPendingSync] = useState(0);
  
  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);
    
    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);
    
    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);
  
  if (isOnline && pendingSync === 0) {
    return null; // No mostrar nada si está online y sync completo
  }
  
  return (
    <div 
      className={`connectivity-status ${isOnline ? 'syncing' : 'offline'}`}
      role="status"
      aria-live="polite"
    >
      {isOnline ? (
        <>
          <Icon name="sync" spin />
          <span>Sincronizando {pendingSync} cambios...</span>
        </>
      ) : (
        <>
          <Icon name="wifi-off" />
          <span>Modo offline. Los cambios se guardarán localmente.</span>
        </>
      )}
    </div>
  );
}
```

### 9.2. Offline-First Forms

```typescript
// components/OfflineForm.tsx
export function OfflineForm({ onSubmit, initialValues }) {
  const [formData, setFormData] = useState(initialValues);
  const [isOffline, setIsOffline] = useState(!navigator.onLine);
  const [pendingSave, setPendingSave] = useState(false);
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    
    if (isOffline) {
      // Guardar localmente
      await localDB.save('pending_forms', {
        type: 'equino_registration',
        data: formData,
        timestamp: new Date().toISOString(),
        vectorClock: { [deviceId]: increment() }
      });
      
      setPendingSave(true);
      toast.success('Guardado localmente. Se sincronizará cuando haya conexión.');
    } else {
      // Enviar directamente
      try {
        await onSubmit(formData);
        toast.success('Registrado exitosamente');
      } catch (error) {
        toast.error('Error al registrar. Intenta de nuevo.');
      }
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      {isOffline && (
        <Alert variant="warning">
          Estás trabajando sin conexión. Los cambios se guardarán localmente.
        </Alert>
      )}
      
      {pendingSave && (
        <Alert variant="info">
          Tienes {pendingSave} formulario(s) pendiente(s) de sincronización.
        </Alert>
      )}
      
      {/* Form fields */}
      <Input
        label="Nombre del equino"
        value={formData.nombre}
        onChange={(e) => setFormData({...formData, nombre: e.target.value})}
        required
      />
      
      {/* More fields... */}
      
      <Button type="submit" variant="primary">
        {isOffline ? 'Guardar localmente' : 'Registrar'}
      </Button>
    </form>
  );
}
```

### 9.3. Sync Queue UI

```typescript
// components/SyncQueue.tsx
export function SyncQueue() {
  const [pendingItems, setPendingItems] = useState([]);
  const [isSyncing, setIsSyncing] = useState(false);
  
  useEffect(() => {
    loadPendingItems();
    
    const handleOnline = () => {
      if (navigator.onLine) {
        syncPendingItems();
      }
    };
    
    window.addEventListener('online', handleOnline);
    return () => window.removeEventListener('online', handleOnline);
  }, []);
  
  const syncPendingItems = async () => {
    setIsSyncing(true);
    
    for (const item of pendingItems) {
      try {
        await api.post(`/sync/${item.type}`, item.data);
        await localDB.remove('pending_forms', item.id);
      } catch (error) {
        console.error('Sync failed for item:', item.id, error);
      }
    }
    
    setIsSyncing(false);
    loadPendingItems();
  };
  
  if (pendingItems.length === 0) {
    return null;
  }
  
  return (
    <div className="sync-queue">
      <h3>Sincronización pendiente ({pendingItems.length})</h3>
      
      {isSyncing && (
        <Progress 
          label="Sincronizando..." 
          value={syncProgress} 
          max={pendingItems.length}
        />
      )}
      
      <ul>
        {pendingItems.map(item => (
          <li key={item.id}>
            <Icon name={getIconForType(item.type)} />
            <span>{item.type}: {item.summary}</span>
            <span className="timestamp">{formatDate(item.timestamp)}</span>
          </li>
        ))}
      </ul>
      
      <Button 
        onClick={syncPendingItems} 
        disabled={isSyncing || !navigator.onLine}
        variant="primary"
      >
        {isSyncing ? 'Sincronizando...' : 'Sincronizar ahora'}
      </Button>
    </div>
  );
}
```

---

## 10. Performance UX (Core Web Vitals)

### 10.1. Core Web Vitals Targets

| Métrica | Target | Medición | Optimización |
|---------|--------|----------|--------------|
| **LCP (Largest Contentful Paint)** | < 2.5s | RUM (Real User Monitoring) | Lazy loading, CDN, image optimization |
| **FID (First Input Delay)** | < 100ms | RUM | Code splitting, web workers |
| **CLS (Cumulative Layout Shift)** | < 0.1 | RUM | Fixed dimensions, font loading |
| **INP (Interaction to Next Paint)** | < 200ms | RUM | Debouncing, virtualization |
| **TTFB (Time to First Byte)** | < 100ms | Synthetic | Edge caching, SSR |
| **FCP (First Contentful Paint)** | < 1.8s | RUM | Critical CSS, font optimization |

### 10.2. Performance Budgets

```json
{
  "performance-budgets": {
    "bundle-size": {
      "initial": "250KB",
      "maximum": "500KB"
    },
    "image-size": {
      "thumbnail": "50KB",
      "full": "500KB",
      "format": "WebP"
    },
    "font-size": {
      "maximum": "100KB",
      "format": "WOFF2"
    },
    "third-party": {
      "maximum": "100KB",
      "allowed": ["analytics", "maps"]
    },
    "lighthouse": {
      "performance": 90,
      "accessibility": 100,
      "best-practices": 90,
      "seo": 90
    }
  }
}
```

### 10.3. Optimization Techniques

**Image Optimization:**

```typescript
// components/OptimizedImage.tsx
import { useState } from 'react';

export function OptimizedImage({ src, alt, width, height, priority = false }) {
  const [isLoaded, setIsLoaded] = useState(false);
  
  return (
    <div className="image-container" style={{ width, height }}>
      {!isLoaded && <Skeleton width={width} height={height} />}
      
      <img
        src={`${src}?w=${width}&q=80&fm=webp`}
        alt={alt}
        width={width}
        height={height}
        loading={priority ? 'eager' : 'lazy'}
        decoding="async"
        onLoad={() => setIsLoaded(true)}
        style={{ opacity: isLoaded ? 1 : 0 }}
      />
    </div>
  );
}
```

**Code Splitting:**

```typescript
// App.tsx
import { lazy, Suspense } from 'react';

const EquinoList = lazy(() => import('./pages/EquinoList'));
const EquinoDetail = lazy(() => import('./pages/EquinoDetail'));
const AdopcionForm = lazy(() => import('./pages/AdopcionForm'));

function App() {
  return (
    <Router>
      <Suspense fallback={<LoadingSpinner />}>
        <Routes>
          <Route path="/equinos" element={<EquinoList />} />
          <Route path="/equinos/:id" element={<EquinoDetail />} />
          <Route path="/adopcion" element={<AdopcionForm />} />
        </Routes>
      </Suspense>
    </Router>
  );
}
```

---

## 11. UX por Rol de Usuario

### 11.1. Perfiles de Usuario

| Rol | Contexto de Uso | Dispositivo Principal | Necesidades UX | Frecuencia |
|-----|-----------------|----------------------|----------------|------------|
| **Rescatista** | Campo, sin conectividad, situaciones de estrés | Mobile (Android/iOS) | Offline-first, rápido, claro, soporte de emergencia | Diaria |
| **Veterinario** | Clínica, consulta, cirugía | Tablet + Desktop | Precisión, FHIR integration, historial completo | Diaria |
| **Coordinador de Adopciones** | Oficina, entrevistas | Desktop | Formularios completos, matching, seguimiento | Diaria |
| **Adoptante** | Casa, emocional | Mobile + Desktop | Transparencia, guía, soporte post-adopción | Puntual |
| **Donante** | Casa, generoso | Mobile + Desktop | Impacto visible, transparencia, facilidad de pago | Mensual |
| **Voluntario** | Santuario, operativo | Mobile | Turnos, tareas, capacitación | Semanal |
| **Auditor** | Oficina, revisión | Desktop | Logs completos, filtros, exportación | Trimestral |
| **Regulador (SENASA)** | Oficina, compliance | Desktop | Reportes, certificados, trazabilidad | Según requerimiento |

### 11.2. UX Patterns por Rol

**Rescatista (Mobile, Offline, Urgente):**

```typescript
// components/RescueQuickAction.tsx
export function RescueQuickAction() {
  return (
    <div className="rescue-quick-action">
      <h1>Rescate Rápido</h1>
      
      <Button 
        variant="danger" 
        size="lg" 
        icon="camera"
        onClick={captureEvidence}
      >
        Capturar Evidencia
      </Button>
      
      <Button 
        variant="primary" 
        size="lg" 
        icon="map-pin"
        onClick={recordLocation}
      >
        Registrar Ubicación
      </Button>
      
      <Button 
        variant="secondary" 
        size="lg" 
        icon="phone"
        onClick={callEmergency}
      >
        Llamar a Emergencias
      </Button>
      
      <OfflineIndicator />
      <SyncQueue />
    </div>
  );
}
```

**Veterinario (Desktop, Precisión, FHIR):**

```typescript
// components/ClinicalRecord.tsx
export function ClinicalRecord({ equinoId }) {
  return (
    <div className="clinical-record">
      <header>
        <h1>Historia Clínica</h1>
        <FHIRBadge resourceType="Patient" id={equinoId} />
      </header>
      
      <Tabs>
        <Tab label="Resumen">
          <SummaryView equinoId={equinoId} />
        </Tab>
        <Tab label="Episodios">
          <EpisodesList equinoId={equinoId} />
        </Tab>
        <Tab label="Medicación">
          <MedicationList equinoId={equinoId} />
        </Tab>
        <Tab label="Laboratorio">
          <LabResults equinoId={equinoId} />
        </Tab>
        <Tab label="Imagen">
          <ImagingStudies equinoId={equinoId} />
        </Tab>
      </Tabs>
      
      <ClinicalDecisionSupport equinoId={equinoId} />
    </div>
  );
}
```

**Adoptante (Emotional, Guided, Transparent):**

```typescript
// components/AdoptionJourney.tsx
export function AdoptionJourney({ equino, stage }) {
  const stages = [
    { id: 1, name: 'Conocer', icon: 'heart' },
    { id: 2, name: 'Postular', icon: 'file-text' },
    { id: 3, name: 'Entrevista', icon: 'users' },
    { id: 4, name: 'Visita', icon: 'home' },
    { id: 5, name: 'Contrato', icon: 'file-signature' },
    { id: 6, name: 'Período de Prueba', icon: 'clock' },
    { id: 7, name: 'Adopción Final', icon: 'check-circle' }
  ];
  
  return (
    <div className="adoption-journey">
      <h1>Tu camino hacia la adopción de {equino.nombre}</h1>
      
      <Stepper stages={stages} currentStage={stage} />
      
      {stage === 1 && <ConocerEquino equino={equino} />}
      {stage === 2 && <PostularForm equino={equino} />}
      {stage === 3 && <EntrevistaGuide />}
      {stage === 4 && <VisitaChecklist />}
      {stage === 5 && <ContratoReview />}
      {stage === 6 && <PeriodoPruebaTracker />}
      {stage === 7 && <AdopcionCelebracion equino={equino} />}
      
      <SupportContact />
    </div>
  );
}
```

---

## 12. UX Writing y Microcopy

### 12.1. Tone of Voice

**Características del tono HAYATE:**

| Atributo | Descripción | Ejemplo |
|----------|-------------|---------|
| **Claro** | Sin jerga técnica innecesaria | "Guardar cambios" no "Persistir modificaciones" |
| **Cálido** | Empático pero profesional | "Entendemos que es difícil" no "Error 404" |
| **Directo** | Va al punto sin rodeos | "Equino registrado" no "El proceso de registro se ha completado exitosamente" |
| **Inclusivo** | Lenguaje no sexista, accesible | "Persona adoptante" no "El adoptante" |
| **Transparente** | Explica el porqué | "Protegido criptográficamente para tu seguridad" |
| **Acción-orientado** | Verbos activos | "Registrar equino" no "Registro de equino" |

### 12.2. Microcopy Patterns

**Buttons:**

| Contexto | Texto | Variante |
|----------|-------|----------|
| Guardar cambios | "Guardar" | Primary |
| Cancelar acción | "Cancelar" | Ghost |
| Eliminar registro | "Eliminar" | Danger |
| Enviar formulario | "Enviar" | Primary |
| Cargar más | "Ver más" | Secondary |
| Sincronizar offline | "Sincronizar ahora" | Primary |
| Confirmar acción destructiva | "Sí, eliminar" | Danger |

**Empty States:**

```typescript
// components/EmptyState.tsx
export function EmptyState({ type, action }) {
  const states = {
    noEquinos: {
      icon: 'horse',
      title: 'Aún no hay equinos registrados',
      description: 'Comenzá registrando el primer equino del santuario.',
      action: 'Registrar equino'
    },
    noAdopciones: {
      icon: 'heart',
      title: 'No hay adopciones en curso',
      description: 'Explorá los equinos disponibles para adopción.',
      action: 'Ver equinos disponibles'
    },
    noDonaciones: {
      icon: 'gift',
      title: 'Aún no hay donaciones',
      description: 'Sé el primero en contribuir a esta campaña.',
      action: 'Donar ahora'
    },
    offline: {
      icon: 'wifi-off',
      title: 'Sin conexión a internet',
      description: 'Podés seguir trabajando. Los cambios se sincronizarán automáticamente.',
      action: null
    }
  };
  
  const state = states[type];
  
  return (
    <div className="empty-state" role="status">
      <Icon name={state.icon} size="xl" />
      <h3>{state.title}</h3>
      <p>{state.description}</p>
      {state.action && (
        <Button onClick={action} variant="primary">
          {state.action}
        </Button>
      )}
    </div>
  );
}
```

**Error Messages:**

```typescript
// utils/error-messages.ts
export const errorMessages = {
  validation: {
    required: (field: string) => `${field} es obligatorio`,
    invalidEmail: 'El email no es válido',
    invalidMicrochip: 'El microchip debe tener 15 dígitos numéricos',
    invalidDate: 'La fecha no es válida',
    minLength: (field: string, min: number) => `${field} debe tener al menos ${min} caracteres`,
    maxLength: (field: string, max: number) => `${field} no puede tener más de ${max} caracteres`
  },
  api: {
    networkError: 'No pudimos conectar con el servidor. Verificá tu conexión.',
    serverError: 'Ocurrió un error en el servidor. Intentá de nuevo en unos minutos.',
    unauthorized: 'Tu sesión expiró. Por favor, iniciá sesión nuevamente.',
    forbidden: 'No tenés permisos para realizar esta acción.',
    notFound: 'El recurso que buscás no existe.',
    conflict: 'Ya existe un registro con estos datos.'
  },
  offline: {
    saveLocal: 'Guardado localmente. Se sincronizará cuando haya conexión.',
    syncFailed: 'No pudimos sincronizar. Los cambios están guardados localmente.',
    syncSuccess: 'Sincronización completada exitosamente.'
  }
};
```

---

## 13. Testing de UX

### 13.1. UX Testing Methods

| Método | Cuándo Usar | Participantes | Duración | Entregable |
|--------|-------------|---------------|----------|------------|
| **Usability Testing** | Antes del launch | 5-8 usuarios por rol | 60 min/session | Reporte de usabilidad |
| **A/B Testing** | Optimización continua | Miles de usuarios | 2-4 semanas | Métricas de conversión |
| **Heuristic Evaluation** | Review de diseño | 3-5 expertos UX | 2-3 horas | Lista de issues |
| **Accessibility Audit** | Cada release | Expertos a11y + usuarios con discapacidad | 4-8 horas | Reporte WCAG |
| **Performance Testing** | Cada deploy | Synthetic + RUM | Continuo | Core Web Vitals |
| **User Interviews** | Discovery | 10-15 usuarios | 30-60 min | Insights cualitativos |
| **Surveys (NPS, CSAT)** | Trimestral | Base de usuarios | 5 min | Métricas de satisfacción |
| **Analytics Review** | Mensual | Product + UX | 2-4 horas | Reporte de comportamiento |

### 13.2. Usability Testing Script

```markdown
# Usability Testing: Flujo de Adopción

**Objetivo**: Validar que adoptantes puedan completar el proceso de adopción sin fricción.

**Participantes**: 5 adoptantes potenciales (mix de experiencia tecnológica)

**Duración**: 60 minutos por sesión

## Tareas

1. **Explorar perfil de equino** (5 min)
   - Navegar al catálogo de equinos
   - Filtrar por tipo de adopción
   - Ver perfil detallado de "Relámpago"

2. **Iniciar postulación** (10 min)
   - Click en "Postularme para adopción"
   - Completar formulario de datos personales
   - Subir documentación requerida

3. **Agendar entrevista** (5 min)
   - Seleccionar fecha y hora
   - Confirmar por email

4. **Completar curso pre-adopción** (15 min)
   - Ver módulos del curso
   - Completar quiz final
   - Obtener certificado

5. **Firmar contrato digital** (10 min)
   - Revisar términos y condiciones
   - Firmar digitalmente
   - Recibir copia por email

6. **Acceder a portal de seguimiento** (10 min)
   - Login con credenciales
   - Ver estado de adopción
   - Subir foto de seguimiento

## Métricas

- **Task Success Rate**: % de tareas completadas sin ayuda
- **Time on Task**: Tiempo promedio por tarea
- **Error Rate**: Número de errores por tarea
- **SUS Score**: System Usability Scale (0-100)
- **NPS**: Net Promoter Score (-100 a +100)

## Questions Post-Test

1. ¿Qué fue lo más fácil del proceso?
2. ¿Qué fue lo más difícil?
3. ¿Algo te confundió o frustró?
4. ¿Qué mejorarías?
5. ¿Recomendarías esta plataforma a otros?
```

### 13.3. Accessibility Audit Checklist

**Automated (axe-core):**

- [ ] No violations en WCAG 2.1 AA
- [ ] Color contrast ≥ 4.5:1 (texto normal)
- [ ] Color contrast ≥ 3:1 (texto grande)
- [ ] Focus visible en todos los elementos interactivos
- [ ] ARIA roles correctos
- [ ] Alt text en todas las imágenes
- [ ] Labels en todos los form controls
- [ ] Heading hierarchy correcta (h1 → h2 → h3)
- [ ] Language attribute en `<html>`
- [ ] Skip link presente

**Manual:**

- [ ] Navegación completa por teclado (Tab, Enter, Space, Escape)
- [ ] Screen reader testing (NVDA, JAWS, VoiceOver)
- [ ] Zoom hasta 200% sin pérdida de funcionalidad
- [ ] Reducción de movimiento respetada (prefers-reduced-motion)
- [ ] Alto contraste respetado (prefers-contrast)
- [ ] Testing con usuarios con discapacidades reales
- [ ] Testing en diferentes dispositivos y navegadores
- [ ] Testing de formularios con validación de errores
- [ ] Testing de modales y dialogs (focus trap)
- [ ] Testing de notificaciones (ARIA live regions)

---

## 14. ADRs de Diseño UX/UI

### 14.1. ADR-UX-001: WCAG 2.1 AA como Mínimo, AAA como Target

- **Estado**: Aceptado
- **Contexto**: HAYATE es usado por personas con diversas capacidades, incluyendo rescatistas con discapacidades visuales o motoras.
- **Decisión**: Implementar WCAG 2.1 AA como requisito mínimo obligatorio, con aspiración a AAA en componentes críticos.
- **Consecuencias**:
  - ✅ Inclusión de usuarios con discapacidades
  - ✅ Cumplimiento legal (EU Accessibility Act, ADA)
  - ✅ Mejor UX para todos los usuarios
  - ⚠️ Mayor esfuerzo de diseño y desarrollo
  - ⚠️ Testing de accesibilidad requiere expertise
  - ⚠️ Algunos patrones de diseño pueden ser limitados

### 14.2. ADR-UX-002: Mobile-First con PWA para Rescatistas en Campo

- **Estado**: Aceptado
- **Contexto**: Los rescatistas operan principalmente en campo con dispositivos móviles, a menudo sin conectividad.
- **Decisión**: Diseñar mobile-first con PWA (Progressive Web App) para instalación en dispositivos y operación offline.
- **Consecuencias**:
  - ✅ Experiencia optimizada para contexto de uso real
  - ✅ Offline-first nativo con service workers
  - ✅ Instalación sin app stores
  - ⚠️ Limitaciones de PWA vs. native apps (iOS)
  - ⚠️ Complejidad de service worker caching
  - ⚠️ Testing en múltiples dispositivos y OS

### 14.3. ADR-UX-003: Empatía Tecnológica en Contextos Sensibles

- **Estado**: Aceptado
- **Contexto**: HAYATE opera en contextos emocionalmente complejos (eutanasia, fallecimiento, rescate de maltrato).
- **Decisión**: Implementar patrones de diseño empático con tono cuidadoso, confirmaciones múltiples y recursos de apoyo.
- **Consecuencias**:
  - ✅ Respeto por el estado emocional del usuario
  - ✅ Prevención de errores en decisiones críticas
  - ✅ Confianza y credibilidad de la plataforma
  - ⚠️ Flujos más largos para acciones irreversibles
  - ⚠️ Requiere UX writing especializado
  - ⚠️ Testing con usuarios en contextos reales es delicado

### 14.4. ADR-UX-004: Publication Firewall con UX Transparente

- **Estado**: Aceptado
- **Contexto**: Los usuarios necesitan entender por qué cierta información está oculta o sanitizada.
- **Decisión**: Implementar indicadores visuales de privacidad con explicaciones claras de qué se oculta y por qué.
- **Consecuencias**:
  - ✅ Transparencia en protección de datos
  - ✅ Confianza de usuarios y denunciantes
  - ✅ Cumplimiento de privacy by design
  - ⚠️ Complejidad de UI con múltiples niveles de privacidad
  - ⚠️ Requiere educación de usuarios sobre ZKP
  - ⚠️ Balance entre transparencia y seguridad

### 14.5. ADR-UX-005: Offline UX con Sync Queue Visible

- **Estado**: Aceptado
- **Contexto**: Los usuarios necesitan saber qué está sincronizado y qué está pendiente cuando operan offline.
- **Decisión**: Implementar indicadores visuales de estado de sync, cola de pendientes y control manual de sincronización.
- **Consecuencias**:
  - ✅ Control y visibilidad del estado offline
  - ✅ Prevención de pérdida de datos
  - ✅ Confianza en operación sin conectividad
  - ⚠️ Complejidad de UI con múltiples estados
  - ⚠️ Requiere manejo de conflictos de CRDTs
  - ⚠️ Testing de escenarios offline complejos

### 14.6. ADR-UX-006: Performance Budgets con Core Web Vitals

- **Estado**: Aceptado
- **Contexto**: La performance es UX; latencia > 200ms es percibida como lentitud.
- **Decisión**: Establecer performance budgets estrictos (LCP < 2.5s, FID < 100ms, CLS < 0.1) y validarlos en CI/CD.
- **Consecuencias**:
  - ✅ Experiencia rápida y fluida
  - ✅ Mejor SEO y conversión
  - ✅ Accesibilidad para usuarios con conexiones lentas
  - ⚠️ Requiere optimización constante
  - ⚠️ Trade-offs entre features y performance
  - ⚠️ Testing de performance requiere infraestructura

### 14.7. ADR-UX-007: i18n Nativa desde el Diseño

- **Estado**: Aceptado
- **Contexto**: HAYATE operará en múltiples países y idiomas; la i18n no puede ser un afterthought.
- **Decisión**: Implementar i18n nativa desde el diseño con soporte para RTL, pluralización compleja y formatos locales.
- **Consecuencias**:
  - ✅ Expansión global sin refactorización
  - ✅ Inclusión de usuarios no hispanohablantes
  - ✅ Cumplimiento de regulaciones locales
  - ⚠️ Complejidad de traducción y mantenimiento
  - ⚠️ Testing en múltiples idiomas y locales
  - ⚠️ Costo de traducción profesional

---

## 15. Referencias Cruzadas

### 15.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **API Design Standards** | `00_Global/E_Calidad_Diseño/API_Design_Standards.md` | UX de APIs (errores, loading states) |
| **Observability Strategy** | `00_Global/E_Calidad_Diseño/Observability_Strategy.md` | UX de monitoreo y alertas |
| **Testing Strategy** | `00_Global/E_Calidad_Diseño/Testing_Strategy.md` | Testing de UX y accesibilidad |
| **Product Vision** | `00_Global/A_Fundacionales/Product_Vision.md` | Principios de producto |
| **Stakeholder Map** | `00_Global/A_Fundacionales/Stakeholder_Map.md` | Perfiles de usuario |
| **Offline First Strategy** | `00_Global/D_Operaciones/Offline_First_Strategy.md` | UX offline |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | UX de seguridad |

### 15.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **WCAG 2.1** | W3C | https://www.w3.org/TR/WCAG21/ | Accesibilidad web |
| **WAI-ARIA** | W3C | https://www.w3.org/TR/wai-aria/ | Accessible rich applications |
| **Material Design** | Google | https://material.io/ | Design system reference |
| **Apple HIG** | Apple | https://developer.apple.com/design/ | iOS design guidelines |
| **Fluent Design** | Microsoft | https://www.microsoft.com/design/fluent/ | Windows design guidelines |
| **Core Web Vitals** | Google | https://web.dev/vitals/ | Performance metrics |
| **PWA** | Google | https://web.dev/progressive-web-apps/ | Progressive web apps |
| **i18n Best Practices** | W3C | https://www.w3.org/International/ | Internationalization |
| **UX Writing Guidelines** | Nielsen Norman Group | https://www.nngroup.com/ | Microcopy y tono |
| **Design Tokens** | W3C | https://design-tokens.github.io/ | Design system tokens |

### 15.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Design** | Figma, Sketch | UI design y prototyping |
| **Design System** | Storybook, Zeroheight | Component documentation |
| **Accessibility** | axe-core, Lighthouse, WAVE | Automated a11y testing |
| **Performance** | Lighthouse, WebPageTest, GTmetrix | Performance auditing |
| **i18n** | i18next, react-intl, FormatJS | Internationalization |
| **PWA** | Workbox, Lighthouse PWA audit | Progressive web apps |
| **UX Research** | UserTesting, Maze, Hotjar | User research y analytics |
| **Prototyping** | Figma, InVision, ProtoPie | Interactive prototypes |
| **User Testing** | Playwright, Cypress | Automated UX testing |
| **Analytics** | Google Analytics, Mixpanel, Amplitude | User behavior tracking |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de UX/UI Design Guidelines con design system, WCAG 2.1 AA, i18n, mobile-first, empatía tecnológica, publication firewall UX, offline UX, performance UX, UX por rol, UX writing, testing de UX y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** Design tokens completos (`00_Global/E_Calidad_Diseño/Design_Tokens/`)
- **Anexo B:** Component library en Storybook (`00_Global/E_Calidad_Diseño/Storybook/`)
- **Anexo C:** Figma design system (`https://figma.com/file/hayate-design-system`)
- **Anexo D:** Accessibility audit reports (`00_Global/E_Calidad_Diseño/A11y_Reports/`)
- **Anexo E:** UX research findings (`00_Global/E_Calidad_Diseño/UX_Research/`)
- **Anexo F:** i18n translation files (`00_Global/E_Calidad_Diseño/Locales/`)
- **Anexo G:** Performance budgets y reports (`00_Global/E_Calidad_Diseño/Performance/`)
- **Anexo H:** WCAG 2.1 Guidelines (`https://www.w3.org/TR/WCAG21/`)
- **Anexo I:** WAI-ARIA Authoring Practices (`https://www.w3.org/TR/wai-aria-practices/`)
- **Anexo J:** Core Web Vitals Documentation (`https://web.dev/vitals/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — La empatía y accesibilidad como pilares de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🎨 Este documento contiene las guías de diseño UX/UI. Acceso para equipos de diseño, desarrollo y producto.</i>
</div>