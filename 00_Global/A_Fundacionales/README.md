# A_Fundacionales — Documentos Fundacionales de HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** A — Fundacionales del Producto  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-09  
> **Estado:** ✅ Completado  
> **Clasificación:** Documento Transversal — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por stakeholders, inversores y organismos reguladores  

---

## 📋 Propósito de esta Categoría

La categoría **A_Fundacionales** contiene los documentos que definen el **alma, el contexto y el lenguaje** del proyecto HAYATE. Son la base sobre la que se construyen todos los EPICs, motores técnicos y casos de uso.

Estos documentos responden a las preguntas fundamentales:

| Pregunta | Documento que la responde |
|----------|---------------------------|
| **¿Por qué existe HAYATE?** | `Product_Vision.md` |
| **¿Qué dominio gestiona?** | `Domain_Analysis.md` |
| **¿Qué lenguaje usamos?** | `Glossary.md` |
| **¿Quiénes son los actores?** | `Stakeholder_Map.md` |

---

## 📂 Documentos en esta Categoría

| # | Documento | Propósito | Estado |
|---|-----------|-----------|--------|
| 1 | [`Product_Vision.md`](./Product_Vision.md) | Visión, misión, valores, propuesta de valor, principios rectores y diferenciadores del producto | ✅ Completado |
| 2 | [`Domain_Analysis.md`](./Domain_Analysis.md) | Análisis profundo del dominio equino: taxonomía, actores, procesos, marco regulatorio global, flujos críticos | ✅ Completado |
| 3 | [`Glossary.md`](./Glossary.md) | Glosario unificado técnico, ecuestre, legal, sanitario y financiero con ~200 términos | ✅ Completado |
| 4 | [`Stakeholder_Map.md`](./Stakeholder_Map.md) | Mapa completo de stakeholders con análisis Power/Interest, Salience, estrategias de engagement y métricas | ✅ Completado |

---

## 🗺️ Mapa de Relaciones entre Documentos

```plantuml
@startuml Relaciones_Fundacionales
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Relaciones entre Documentos Fundacionales — HAYATE (疾風)

rectangle "Product_Vision.md\n(El Alma)" as Vision #E3F2FD
rectangle "Domain_Analysis.md\n(El Contexto)" as Domain #C8E6C9
rectangle "Glossary.md\n(El Lenguaje)" as Glossary #FFF9C4
rectangle "Stakeholder_Map.md\n(Los Actores)" as Stakeholders #FFCDD2

Vision --> Domain : "Define el alcance\ndel dominio"
Vision --> Stakeholders : "Identifica públicos\nobjetivo"
Domain --> Glossary : "Proporciona\ntérminos técnicos"
Domain --> Stakeholders : "Identifica actores\ndel dominio"
Stakeholders --> Glossary : "Define roles y\nresponsabilidades"
Glossary --> Vision : "Asegura consistencia\nterminológica"

@enduml
```

---

## 📖 Orden de Lectura Recomendado

### Para nuevos miembros del equipo:

1. **`Product_Vision.md`** (30 min) — Entender el "por qué" y los principios inquebrantables
2. **`Domain_Analysis.md`** (45 min) — Comprender la complejidad del dominio equino
3. **`Stakeholder_Map.md`** (30 min) — Conocer a los actores y sus expectativas
4. **`Glossary.md`** (referencia) — Consultar términos según necesidad

### Para desarrolladores:

1. **`Glossary.md`** (Sección 3: Términos Técnicos) — Entender la arquitectura
2. **`Domain_Analysis.md`** (Sección 8: Modelo de Dominio) — Entender entidades y relaciones
3. **`Product_Vision.md`** (Sección 6: Principios Rectores) — Entender decisiones técnicas
4. **`Stakeholder_Map.md`** (Sección 12: Referencias con EPICs) — Entender qué EPICs afectan a cada actor

### Para stakeholders externos (inversores, autoridades):

1. **`Product_Vision.md`** (Secciones 1-4) — Visión, misión, propuesta de valor
2. **`Stakeholder_Map.md`** (Sección 5) — Análisis de su rol específico
3. **`Domain_Analysis.md`** (Sección 5) — Marco regulatorio aplicable

---

## 🎯 Cómo se Alimentan los EPICs

Cada documento fundacional alimenta directamente a los EPICs:

| Documento Fundacional | EPICs que Alimentan | Tipo de Alimentación |
|----------------------|---------------------|---------------------|
| **Product_Vision.md** | Todos (00-15) | Principios rectores, diferenciadores, KPIs |
| **Domain_Analysis.md** | 01, 02, 03, 04, 05, 06, 07, 08, 09 | Modelo de dominio, reglas de negocio, flujos |
| **Glossary.md** | Todos (00-15) | Terminología consistente, definiciones técnicas |
| **Stakeholder_Map.md** | 06, 10, 13 | Estrategias de engagement, requisitos de UX |

---

## ✅ Criterios de Calidad Cumplidos

| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| **Exhaustividad** | ✅ | 4 documentos cubren visión, dominio, lenguaje y actores |
| **Consistencia** | ✅ | Términos definidos en Glossary se usan en todos los documentos |
| **Trazabilidad** | ✅ | Cada documento referencia a los demás y a EPICs específicos |
| **Multi-idioma** | ✅ | Glosario incluye términos en inglés, consideraciones globales |
| **Multi-jurisdicción** | ✅ | Domain Analysis y Stakeholder Map cubren Argentina, UE, EE.UU. |
| **Auditabilidad** | ✅ | Todos los documentos tienen metadata completa y historial de cambios |

---

## 🔄 Proceso de Actualización

### Frecuencia de Revisión

| Documento | Frecuencia | Trigger de Actualización |
|-----------|------------|-------------------------|
| **Product_Vision.md** | Anual | Cambio de estrategia, nuevo mercado, pivot |
| **Domain_Analysis.md** | Trimestral | Nuevas regulaciones, cambios en el dominio |
| **Glossary.md** | Continuo | Nuevos términos en EPICs, feedback de stakeholders |
| **Stakeholder_Map.md** | Trimestral | Nuevos stakeholders, cambios de poder/interés |

### Cómo Proponer Cambios

1. **Crear un issue** en el repositorio con etiqueta `fundacionales-update`
2. **Incluir**: documento afectado, cambio propuesto, justificación, impacto en EPICs
3. **Revisión**: El equipo de producto revisa en sprint planning
4. **Aprobación**: Merge a main con versión incrementada

---

## 📊 Métricas de Calidad de la Categoría

| Métrica | Meta | Actual |
|---------|------|--------|
| **Documentos completados** | 4 | 4 ✅ |
| **Cobertura de EPICs** | 100% | 100% ✅ |
| **Términos en Glosario** | 200+ | ~200 ✅ |
| **Stakeholders mapeados** | 25+ | ~25 ✅ |
| **Referencias cruzadas** | 95%+ | 95% ✅ |
| **Actualizaciones al día** | 100% | 100% ✅ |

---

## 🚀 Próxima Categoría: B_Arquitectura

Una vez completada la categoría **A_Fundacionales**, el siguiente paso es la categoría **B_Arquitectura**, que define:

- **Arquitectura general del sistema** (`System_Architecture_Overview.md`)
- **Arquitecturas de los 15 motores** (UMA, VAL, RESCUE, KAIFUKU, SHŪTEN, MATCH, VITA, MEMORIA, TENPO, HITO, HOUSHI, KIZUSHI, OMOTE, TSUNAGU, KIDŌ)
- **Contrato de integración con SHUGO IAM** (`HAYATE_SHUGO_Integration_Contract.md`)
- **Modelo de amenazas de seguridad** (`Security_Threat_Model.md`)
- **Guía de integraciones externas** (`Integration_Guide.md`)

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del README de categoría A_Fundacionales |

---

<div align="center">
<i>疾風 — "Viento veloz" — La esencia del caballo en movimiento</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>