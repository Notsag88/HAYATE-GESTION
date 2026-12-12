# Domain Analysis — Dominio Equino HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Fundacional — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por stakeholders, inversores, organismos reguladores y auditores técnicos  

---

## 📋 Tabla de Contenidos

- [1. Introducción al Dominio](#1-introducción-al-dominio)
- [2. Taxonomía del Dominio Equino](#2-taxonomía-del-dominio-equino)
- [3. Actores del Dominio](#3-actores-del-dominio)
- [4. Procesos de Negocio Principales](#4-procesos-de-negocio-principales)
- [5. Marco Regulatorio Global](#5-marco-regulatorio-global)
- [6. Flujos Críticos del Ciclo de Vida](#6-flujos-críticos-del-ciclo-de-vida)
- [7. Conceptos Clave y Definiciones](#7-conceptos-clave-y-definiciones)
- [8. Modelo de Dominio de Alto Nivel](#8-modelo-de-dominio-de-alto-nivel)
- [9. Restricciones y Reglas de Dominio](#9-restricciones-y-reglas-de-dominio)
- [10. Consideraciones Globales](#10-consideraciones-globales)
- [11. Riesgos del Dominio](#11-riesgos-del-dominio)
- [12. Referencias y Fuentes](#12-referencias-y-fuentes)

---

## 1. Introducción al Dominio

### 1.1. ¿Qué es el Dominio Equino?

El dominio equino abarca **todas las actividades, procesos, entidades y relaciones** relacionadas con la gestión integral del ciclo de vida de los équidos (caballos, ponis, asnos, mulas) en contextos de:

- **Rescate y rehabilitación** de animales en situación de vulnerabilidad
- **Gestión clínica y sanitaria** preventiva y curativa asistida por IA
- **Adopción y apadrinamiento** responsable con matching inteligente
- **Competición y vida activa** (deportiva, laboral, reproductiva)
- **Retiro y jubilación** digna
- **Fallecimiento y post-mortem** con trazabilidad legal criptográfica
- **Gemelo digital** (Digital Twin) para simulación predictiva de salud y rendimiento

### 1.2. Complejidad del Dominio

El dominio equino es **inherentemente complejo** debido a:

1. **Naturaleza biológica**: Los equinos son seres vivos con necesidades fisiológicas, psicológicas y sociales complejas, modelables mediante Digital Twins.
2. **Variabilidad regulatoria**: Cada país (y a veces cada región) tiene normativas sanitarias, de bienestar animal, de IA y de identificación distintas.
3. **Multiplicidad de actores**: Veterinarios, rescatistas, adoptantes, donantes, autoridades sanitarias, jueces, federaciones deportivas, Stud Books, aseguradoras, investigadores de IA.
4. **Ciclo de vida largo**: Un caballo puede vivir 25-30 años, generando décadas de datos que deben preservarse con integridad criptográfica post-cuántica.
5. **Sensibilidad emocional**: Las decisiones sobre eutanasia, adopción y rescate involucran dimensiones éticas y emocionales profundas, donde la IA asiste pero no decide.
6. **Riesgo legal**: Casos de maltrato, fraude de identidad, negligencia clínica y disputas de propiedad requieren trazabilidad inmutable con firmas híbridas PQC.
7. **Interoperabilidad sanitaria**: Integración con FHIR Veterinary y enfoque One Health (salud animal-humana-ambiental).

### 1.3. Alcance del Análisis

Este documento analiza el dominio desde una perspectiva **global, multi-jurisdiccional y tecnológicamente avanzada**, considerando:

- **Fase 1 (MVP)**: Argentina como beachhead (SENASA, Ley 25.326, normativas locales) con IA básica y PQC desde día 1
- **Fase 2**: Expansión LATAM (Uruguay, Chile, Brasil, México, Colombia) con Federated Learning y Confidential Computing
- **Fase 3**: Global (UE, EE.UU., Australia, Asia) con Digital Twin completo, API Economy y Marketplace

### 1.4. Visión Tecnológica del Dominio

HAYATE no es solo un sistema de gestión: es una **plataforma de inteligencia equina** que combina:

- **Criptografía post-cuántica** para validez legal a 20+ años
- **Inteligencia Artificial responsable** para detección temprana, matching y diagnóstico asistido
- **Digital Twin** para simulación predictiva de salud, rendimiento y envejecimiento
- **Federated Learning** para colaboración entre santuarios sin compartir datos sensibles
- **Edge AI** para operación offline con capacidades de IA en campo
- **Zero-Knowledge Proofs** para anonimato de denunciantes y verificación sin revelación
- **W3C Verifiable Credentials** para identidad equina descentralizada
- **FHIR Veterinary** para interoperabilidad sanitaria global
- **API Economy** para monetización de capacidades del ecosistema

---

## 2. Taxonomía del Dominio Equino

### 2.1. Clasificación Biológica

| Taxón | Nombre Científico | Ejemplos |
|-------|-------------------|----------|
| **Familia** | Equidae | Caballos, asnos, cebras |
| **Género** | *Equus* | Todas las especies del género |
| **Especie** | *Equus caballus* | Caballo doméstico |
| **Especie** | *Equus asinus* | Asno doméstico |
| **Híbrido** | *Equus caballus × asinus* | Mula, burdégano |

### 2.2. Clasificación por Uso y Disciplina

| Categoría | Subcategorías | Ejemplos |
|-----------|---------------|----------|
| **Deportivo** | Salto, Doma, Concurso Completo, Polo, Carreras, Endurance | Caballos de competición FEI |
| **Laboral** | Tiro, Monta, Policía, Agricultura, Terapia Asistida | Caballos de trabajo rural, equinoterapia |
| **Compañía** | Mascota, Apadrinamiento | Caballos de compañía en santuarios |
| **Reproductivo** | Semental, Yegua de Cría | Haras y centros de reproducción |
| **Rescate** | Vulnerable, Maltratado, Abandonado, Decomisado | Equinos en situación de riesgo |

### 2.3. Clasificación por Edad y Estado Fisiológico

| Etapa | Rango de Edad | Características Clave | Digital Twin |
|-------|---------------|----------------------|--------------|
| **Potro** | 0-6 meses | Lactancia, dependencia materna | Modelo de crecimiento acelerado |
| **Destete** | 6-12 meses | Separación de la madre, socialización | Modelo de desarrollo social |
| **Yearling** | 1-2 años | Crecimiento acelerado, inicio de manejo | Modelo de maduración ósea |
| **Juvenil** | 2-4 años | Maduración ósea, inicio de trabajo ligero | Modelo de carga de trabajo |
| **Adulto Joven** | 4-10 años | Peak físico, competición activa | Modelo de rendimiento máximo |
| **Adulto Maduro** | 10-20 años | Mantenimiento, posible retiro deportivo | Modelo de envejecimiento temprano |
| **Geriátrico** | 20+ años | Cuidados especiales, artritis, problemas dentales | Modelo de cuidados paliativos |

### 2.4. Clasificación por Estado en HAYATE

| Estado | Descripción | Transiciones Válidas |
|--------|-------------|---------------------|
| **Activo** | En vida activa (competición, trabajo, cría) | → En Rescate, → Retirado, → Fallecido |
| **En Rescate** | Rescatado, en evaluación inicial | → En Rehabilitación, → Fallecido |
| **En Rehabilitación** | En proceso de recuperación física/conductual | → Activo, → Retirado, → Fallecido |
| **Retirado** | Jubilado, en santuario o adopción para compañía | → Fallecido, → Activo (reevaluación) |
| **Fallecido** | Estado terminal, expediente sellado | (ninguna, estado final) |

---

## 3. Actores del Dominio

### 3.1. Actores Internos (Operadores del Sistema)

| Actor | Rol Principal | Responsabilidades Clave | Interacción con IA |
|-------|---------------|------------------------|-------------------|
| **Administrador de Santuario** | Gestión operativa | Configuración del sistema, reportes financieros, gestión de personal | Dashboard con insights predictivos |
| **Veterinario** | Salud clínica | Diagnósticos asistidos por IA, tratamientos, cirugías, certificados sanitarios | IA sugiere diagnósticos, veterinario decide |
| **Rescatista** | Operaciones de campo | Rescate con Edge AI, triage, transporte, documentación de evidencia | Computer Vision en dispositivo para detectar lesiones |
| **Etólogo** | Comportamiento | Evaluación conductual, rehabilitación, matching con adoptantes | ML analiza patrones de comportamiento |
| **Coordinador de Adopciones** | Adopción y seguimiento | Entrevistas, matching con IA, contratos, seguimiento post-adopción | Algoritmo de matching con 50+ variables |
| **Staff de Cuidados** | Cuidado diario | Alimentación, grooming, ejercicio, observación | Alertas predictivas de salud |
| **Data Scientist** | Modelos de IA | Entrenamiento de modelos con Federated Learning | Desarrollo y monitoreo de modelos |

### 3.2. Actores Externos (Stakeholders)

| Actor | Relación con HAYATE | Intereses y Necesidades |
|-------|---------------------|------------------------|
| **Adoptante** | Usuario final | Información verificada con VCs, proceso transparente, soporte post-adopción |
| **Donante** | Financiamiento | Transparencia con ZKP, impacto medible, certificados fiscales |
| **Padrino** | Financiamiento recurrente | Seguimiento del equino apadrinado, reportes periódicos |
| **Voluntario** | Fuerza de trabajo | Gestión de turnos, capacitación, seguimiento de horas |
| **Propietario Anterior** | Contexto histórico | Información del equino previo al rescate |
| **Aseguradora** | Cliente B2B | Underwriting con datos reales, detección de fraude con IA |

### 3.3. Actores Institucionales (Autoridades y Organismos)

| Actor | Jurisdicción | Función en el Dominio |
|-------|--------------|----------------------|
| **SENASA** (Argentina) | Nacional | Control sanitario, certificados zoosanitarios, enfermedades de denuncia obligatoria |
| **USDA** (EE.UU.) | Nacional | Regulación de bienestar animal, importación/exportación |
| **EFSA** (UE) | Regional | Seguridad alimentaria, bienestar animal en UE |
| **Ministerio de Agricultura** | Nacional | Políticas de bienestar animal, registro de establecimientos |
| **Poder Judicial** | Nacional/Provincial | Expedientes de maltrato, medidas cautelares, sentencias, inhabilitaciones |
| **Federación Ecuestre Internacional (FEI)** | Internacional | Regulación de competiciones, antidoping, rankings |
| **Stud Books Nacionales** | Nacional | Registro genealógico, verificación de parentesco, emisión de pedigríes |
| **Organismos de Bienestar Animal** | Variado | Auditorías, certificaciones, rescates coordinados |
| **Universidades y Centros de Investigación** | Académico | Investigación con datos anonimizados, protocolos clínicos, Federated Learning |
| **Autoridades de IA** (AI Act UE) | Regional | Regulación de IA responsable, fairness, explicabilidad |
| **Autoridades de Certificación PQC** (NIST, ENISA) | Internacional | Validación de algoritmos post-cuánticos |

### 3.4. Actores del Ecosistema (Marketplace)

| Actor | Rol en el Ecosistema | Valor para HAYATE |
|-------|---------------------|-------------------|
| **Veterinarios independientes** | Proveedores de servicios en marketplace | Amplían oferta para santuarios |
| **Empresas de transporte especializado** | Logística de traslados | Integración con módulo de traslados |
| **Aseguradoras ecuestres** | Pólizas con underwriting basado en datos | Revenue share por APIs |
| **Laboratorios veterinarios** | Análisis clínicos con integración FHIR | Resultados automáticos en HC |
| **Proveedores de alimentación** | Trazabilidad de lotes | Integración con inventario |
| **Herreros y podólogos** | Servicios de mantenimiento | Agenda integrada con historial por equino |

---

## 4. Procesos de Negocio Principales

### 4.1. Macro-Procesos del Ciclo de Vida

```plantuml
@startuml Ciclo_Vida_Equino_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Modelo de Ciclo de Vida Equino — HAYATE (疾風) v2.0

rectangle "NACIMIENTO / RESCATE" as Nacimiento #C8E6C9
rectangle "IDENTIFICACIÓN\n(UMA + VC + DID)" as Identificacion #FFF9C4
rectangle "DIGITAL TWIN\n(Simulación predictiva)" as DigitalTwin #BBDEFB
rectangle "VIDA ACTIVA\n(Activo + IA predictiva)" as VidaActiva #E1BEE7
rectangle "COMPETICIÓN / TRABAJO" as Competencia #DCEDC8
rectangle "TRANSICIÓN\n(Retiro)" as Transicion #FFE0B2
rectangle "ADOPCIÓN / SANTUARIO" as Adopcion #F8BBD0
rectangle "REHABILITACIÓN\n(KAIFUKU + ML)" as Rehabilitacion #FFCDD2
rectangle "FALLECIMIENTO / MEMORIAL\n(MEMORIA + PQC)" as Fallecimiento #CFD8DC

Nacimiento --> Identificacion
Identificacion --> DigitalTwin
DigitalTwin --> VidaActiva
VidaActiva --> Competencia
VidaActiva --> Transicion
Competencia --> Transicion
Transicion --> Adopcion
Nacimiento --> Rehabilitacion : "Rescate"
Rehabilitacion --> Adopcion
Adopcion --> Fallecimiento
VidaActiva --> Fallecimiento : "Muerte natural / Eutanasia"
Rehabilitacion --> Fallecimiento : "Pronóstico reservado"

note right of DigitalTwin
  Gemelo digital con
  simulación de salud,
  rendimiento y envejecimiento
end note

note right of VidaActiva
  IA predictiva para
  detección temprana
  de enfermedades
end note

@enduml
```

### 4.2. Procesos Operativos Críticos

| Proceso | Descripción | Frecuencia | Criticalidad | Tecnología Clave |
|---------|-------------|------------|--------------|------------------|
| **Rescate de Emergencia** | Captura, triage con Edge AI, transporte, documentación de evidencia con PQC | Variable (según denuncias) | 🔴 Crítica | Edge AI, Computer Vision, PQC |
| **Evaluación Clínica Inicial** | Examen físico, laboratorio, diagnóstico asistido por IA | Cada ingreso | 🔴 Crítica | ML Predictivo, FHIR |
| **Cirugía de Emergencia** | Intervención quirúrgica urgente (cólico, traumatismos) | Baja frecuencia, alta criticidad | 🔴 Crítica | Digital Twin para simulación |
| **Adopción con Matching IA** | Proceso completo con algoritmo de compatibilidad | Continua | 🟡 Alta | ML Matching, Smart Contracts |
| **Eutanasia Ética** | Decisión asistida por IA de calidad de vida, ejecución con protocolo | Baja frecuencia, alta sensibilidad | 🔴 Crítica | IA QoL, PQC para certificados |
| **Auditoría Sanitaria** | Revisión periódica de cumplimiento normativo | Trimestral/Anual | 🟡 Alta | Automated Compliance |
| **Entrenamiento de Modelos IA** | Federated Learning entre santuarios | Continuo | 🟡 Alta | Federated Learning, Synthetic Data |

### 4.3. Procesos de Soporte

| Proceso | Descripción | Frecuencia |
|---------|-------------|------------|
| **Gestión de Inventario** | Control de alimentos, medicamentos, insumos con trazabilidad de lotes | Diaria |
| **Mantenimiento de Instalaciones** | Reparación de cercas, boxes, sistemas de riego | Semanal/Mensual |
| **Capacitación de Voluntarios** | Formación en manejo, primeros auxilios, protocolos | Mensual |
| **Recaudación de Fondos** | Campañas, eventos, donaciones recurrentes con ZKP | Continua |
| **Comunicación Pública** | Redes sociales, newsletter, reportes de transparencia | Semanal/Mensual |
| **Monitoreo de Modelos IA** | Detección de drift, fairness, performance | Continuo |
| **Rotación de Algoritmos PQC** | Actualización de algoritmos criptográficos | Anual o según NIST |

---

## 5. Marco Regulatorio Global

### 5.1. Regulaciones por Jurisdicción

#### 5.1.1. Argentina (Fase 1 - MVP)

| Normativa | Alcance | Requisitos Clave para HAYATE |
|-----------|---------|------------------------------|
| **Ley 25.326** | Protección de datos personales | Consentimiento explícito, derecho al olvido, portabilidad |
| **Ley 14.346** | Bienestar animal (maltrato) | Registro de denuncias, evidencia con PQC, seguimiento judicial |
| **Resoluciones SENASA** | Sanidad animal | Certificados zoosanitarios, vacunación, enfermedades de denuncia |
| **Código Civil y Comercial** | Propiedad y responsabilidad | Trazabilidad de propiedad, responsabilidad por daños |
| **Ley 27.592** | Acceso a la información pública | Transparencia en uso de fondos públicos (si aplica) |

#### 5.1.2. Unión Europea (Fase 3 - Global)

| Normativa | Alcance | Requisitos Clave para HAYATE |
|-----------|---------|------------------------------|
| **GDPR** | Protección de datos | Consentimiento granular, DPO, breach notification 72h |
| **AI Act** | Regulación de IA | Explicabilidad, fairness, supervisión humana en IA de alto riesgo |
| **Reglamento 2016/429** | Sanidad animal | Identificación y registro de équidos, pasaporte equino |
| **Directiva 98/58/EC** | Bienestar animal en granjas | Estándares mínimos de cuidado |
| **Reglamento 2015/262** | Identificación de équidos | Microchip, pasaporte, base de datos centralizada |
| **eIDAS 2.0** | Identidad digital | DIDs, Verifiable Credentials reconocidos |

#### 5.1.3. Estados Unidos (Fase 3 - Global)

| Normativa | Alcance | Requisitos Clave para HAYATE |
|-----------|---------|------------------------------|
| **Animal Welfare Act** | Bienestar animal | Estándares de cuidado, inspecciones |
| **Horse Protection Act** | Protección de caballos | Prohibición de soring (crueldad en Tennessee Walking Horses) |
| **State Laws** | Variado por estado | Registro de maltrato, licencias de santuarios |
| **CCPA** | Privacidad en California | Opt-out de venta de datos |
| **NIST PQC Standards** | Criptografía post-cuántica | Migración a algoritmos PQC (FIPS 203, 204, 205) |

### 5.2. Estándares Internacionales

| Estándar | Organización | Aplicación en HAYATE |
|----------|--------------|---------------------|
| **ISO 27001** | ISO | Gestión de seguridad de la información |
| **SOC 2 Type II** | AICPA | Controles de seguridad, disponibilidad, confidencialidad |
| **PCI DSS** | PCI Security Standards Council | Procesamiento seguro de pagos y donaciones |
| **SNOMED-CT** | SNOMED International | Terminología clínica veterinaria |
| **LOINC** | Regenstrief Institute | Identificación de pruebas de laboratorio |
| **DICOM** | NEMA | Imágenes médicas (radiografías, ecografías) |
| **FHIR Veterinary** | HL7 | Interoperabilidad de historiales clínicos veterinarios |
| **ISO 11784/11785** | ISO | Microchips para identificación animal |
| **W3C Verifiable Credentials** | W3C | Pasaporte de Vida y certificados verificables |
| **DID Core** | W3C | Identificadores descentralizados para equinos |
| **NIST PQC (FIPS 203, 204, 205)** | NIST | Criptografía post-cuántica (ML-KEM, ML-DSA, SLH-DSA) |
| **One Health** | OMS/FAO/OIE | Enfoque integrado de salud animal-humana-ambiental |

---

## 6. Flujos Críticos del Ciclo de Vida

### 6.1. Flujo de Rescate (End-to-End)

```plantuml
@startuml Flujo_Rescate_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11
skinparam activity {
    BackgroundColor #E3F2FD
    BorderColor #1976D2
    FontColor #0D47A1
    ArrowColor #424242
}
skinparam diamond {
    BackgroundColor #FFF9C4
    BorderColor #F57F17
    FontColor #E65100
}

title Flujo End-to-End: Rescate de Emergencia con IA y PQC

start

:Denuncia / Hallazgo\n(con anonimato ZKP);

if (¿Evaluación de riesgo\nconfirma urgencia?) then (Sí)
    :Activación de operativo\n(asignación de equipo, vehículo, EPP);
else (No)
    :Derivación a seguimiento\nprogramado;
    stop
endif

:Rescate en campo\n(Offline-first + Edge AI para detección de lesiones);

:Ingreso y Triage Veterinario\n(Escala 4 niveles + Computer Vision para heridas);

if (¿Estable?) then (Sí)
    :Cuarentena y aislamiento\nsanitario (14-21 días);
else (No)
    :Estabilización de emergencia\n(Cirugía / UCI con Digital Twin);
    :Cuarentena y aislamiento\nsanitario (14-21 días);
endif

:Rehabilitación\n(KAIFUKU: física + conductual + ML predictivo);

if (¿Apto para adopción?\n(ML Matching)) then (Sí)
    :Publicación en portal\ncon Publication Firewall;
    :Proceso de adopción\n(MATCH + Smart Contract);
    :Seguimiento post-adopción\n(7, 30, 90, 180, 365 días);
else (No)
    :Santuario permanente\no trabajo ligero;
endif

:Acta de cierre de caso\n(KIZUSHI: sellado con SHA-512 + firma híbrida PQC);

stop

@enduml
```

**Puntos críticos de control:**
1. **Cadena de custodia de evidencia** con hash SHA-512 y timestamp RFC 3161
2. **Triage veterinario objetivo** con Computer Vision para detectar lesiones no visibles
3. **Documentación legal** con firmas híbridas (Ed25519 + ML-DSA) para validez 20+ años
4. **Consentimiento informado** con Verifiable Credentials
5. **Notificación a autoridades** con APIs oficiales (SENASA, justicia)
6. **Anonimato del denunciante** con Zero-Knowledge Proofs (zk-STARKs)

### 6.2. Flujo de Adopción (End-to-End)

```plantuml
@startuml Flujo_Adopcion_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11
skinparam activity {
    BackgroundColor #E8F5E9
    BorderColor #388E3C
    FontColor #1B5E20
    ArrowColor #424242
}
skinparam diamond {
    BackgroundColor #FFF9C4
    BorderColor #F57F17
    FontColor #E65100
}

title Flujo End-to-End: Adopción Responsable con IA y Smart Contracts

start

:Equino apto publicado\nen portal público (Publication Firewall + VC);

:Postulación del adoptante\n(con consentimiento y datos);

:Pre-screening automatizado\n(filtros: ubicación, experiencia, instalaciones);

if (¿Cumple requisitos\nmínimos?) then (Sí)
    :Entrevista estructurada\ny curso obligatorio pre-adopción;
else (No)
    :Rechazo con motivo\ndocumentado;
    stop
endif

:Algoritmo de Matching IA\n(50+ variables, Federated Learning);

:Visita pre-adopción\n(inspección del entorno);

if (¿Entorno apto?) then (Sí)
    :Smart Contract de adopción\n(cláusulas automáticas);
    :Firma con VC + PQC\n(Ed25519 + ML-DSA);
    :Transferencia de microchip\ny registro oficial (DID);
    :Kit de adopción entregado;
    :Período de prueba (30-90 días)\ncon seguimiento intensivo;
else (No)
    :Rechazo con motivo\ndocumentado;
    stop
endif

if (¿Adopción exitosa\nal final del período?) then (Sí)
    :Adopción confirmada\ny seguimiento a 180/365 días;
else (No - Reincidencia)
    :Retorno del equino\nal sistema (cuarentena + re-evaluación);
    :Nuevo proceso de adopción;
endif

stop

@enduml
```

**Puntos críticos de control:**
1. **Verificación de antecedentes** del adoptante con KYC/KYB y registro de inhabilitados
2. **Evaluación de compatibilidad** con ML (50+ variables: temperamento, experiencia, entorno)
3. **Inspección del entorno** con fotos geolocalizadas y metadata EXIF
4. **Smart Contract** con cláusulas ejecutadas automáticamente (devolución, seguimiento)
5. **Verifiable Credential** de adopción verificable globalmente
6. **Transferencia oficial** de microchip con DID descentralizado

### 6.3. Flujo de Fallecimiento y Post-Mortem

```plantuml
@startuml Flujo_Fallecimiento_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11
skinparam activity {
    BackgroundColor #ECEFF1
    BorderColor #546E7A
    FontColor #263238
    ArrowColor #424242
}
skinparam diamond {
    BackgroundColor #FFCDD2
    BorderColor #C62828
    FontColor #B71C1C
}

title Flujo End-to-End: Fallecimiento y Post-Mortem con PQC

start

:Evento (Muerte natural /\nEutanasia / Sospechoso);

if (¿Tipo de fallecimiento?) then (Natural)
    :Certificación veterinaria\n(con testigos + firma PQC);
elseif (Eutanasia) then
    :Consentimiento firmado +\nregistro de sustancia controlada (VITA);
    :IA de Calidad de Vida\n(QoL Score predictivo);
else (Sospechoso)
    :Bandera "Investigación Pendiente"\n→ bloqueo de disposición;
    :Notificación a HOUSHI\n(expediente judicial);
endif

if (¿Sospechoso o\nreclamo de seguro?) then (Sí)
    :Solicitud de necropsia\ncon cadena de custodia PQC;
    :Envío a laboratorio patológico\ny carga de reporte oficial;
else (No)
endif

:Disposición final del cadáver\n(Incineración / Renderización / Entierro autorizado);
:Certificado de disposición\nfinal con firma híbrida PQC;

:Baja oficial en registros\n(SENASA / Stud Book / DID);

:Notificación sensible a actores\n(propietario, padrinos, equipo);

:Memorial digital\n(con filtros de privacidad + ZKP);

:Conciliación financiera\n(facturas, seguros, cierre);

:Sellado inmutable del expediente\n(KIZUSHI: SHA-512 + ML-DSA, solo lectura);

stop

@enduml
```

**Puntos críticos de control:**
1. **Certificación veterinaria** de causa de muerte con firma híbrida PQC
2. **Registro de sustancias controladas** (si fue eutanasia) con libro legal
3. **Trazabilidad ambiental** de disposición final (incineración, entierro)
4. **Baja oficial** en registros (SENASA, Stud Book, DID)
5. **Sellado inmutable** del expediente clínico con SHA-512 + ML-DSA
6. **IA de Calidad de Vida** para fundamentar decisión de eutanasia

---

## 7. Conceptos Clave y Definiciones

### 7.1. Términos Técnicos del Dominio

| Término | Definición | Contexto de Uso |
|---------|------------|-----------------|
| **Microchip** `ISO 11784/11785` | Dispositivo electrónico de identificación implantado subcutáneamente | Identificación única del equino |
| **UELN** (Universal Equine Life Number) | Número de vida único internacional para équidos | Identificación internacional |
| **DID** (Decentralized Identifier) | Identificador descentralizado W3C para identidad soberana | Identidad equina en blockchain/DLT |
| **Verifiable Credential (VC)** | Credencial verificable W3C con firma criptográfica | Pasaporte de Vida, certificados |
| **Digital Twin** | Gemelo digital con simulación predictiva de salud y rendimiento | Simulación de envejecimiento, enfermedades |
| **Federated Learning** | Entrenamiento de modelos IA sin compartir datos sensibles | Colaboración entre santuarios |
| **Edge AI** | Modelos de IA corriendo en dispositivo local | Rescatistas en campo offline |
| **Zero-Knowledge Proof (ZKP)** | Prueba criptográfica que verifica sin revelar información | Anonimato de denunciantes |
| **Post-Quantum Cryptography (PQC)** | Algoritmos resistentes a computación cuántica | Firmas de documentos legales |
| **Agile Cryptography** | Capacidad de rotar algoritmos criptográficos sin cambiar lógica | Migración PQC |
| **FHIR Veterinary** | Estándar de interoperabilidad para historiales clínicos veterinarios | Integración con clínicas |
| **One Health** | Enfoque integrado de salud animal, humana y ambiental | Zoonosis, epidemiología |
| **Smart Contract** | Contrato auto-ejecutable en blockchain | Adopciones con cláusulas automáticas |
| **Publication Firewall** | Sanitización automática de datos sensibles antes de publicar | Portal público |
| **Confidential Computing** | Procesamiento de datos en enclaves seguros | Historias clínicas en cloud |

### 7.2. Términos Legales y Regulatorios

| Término | Definición | Jurisdicción |
|---------|------------|--------------|
| **Denuncia** | Acto formal de poner en conocimiento de la autoridad un hecho ilícito | Universal |
| **Querella** | Denuncia con constitución en parte querellante | Argentina, España |
| **Medida Cautelar** | Resolución judicial preventiva (secuestro, prohibición de enajenar) | Universal |
| **Inhabilitación** | Prohibición legal de tener animales bajo tenencia | Universal |
| **Eutanasia** | Muerte inducida por compasión para evitar sufrimiento irreversible | Universal |
| **Necropsia** | Examen post-mortem para determinar causa de muerte | Universal |
| **Cadena de Custodia** | Trazabilidad documentada de evidencia con hash criptográfico | Universal |
| **Legal Hold** | Suspensión de destrucción de documentos por litigio | Universal |
| **GDPR** | Reglamento General de Protección de Datos | Unión Europea |
| **AI Act** | Regulación de inteligencia artificial en UE | Unión Europea |
| **DPO** (Data Protection Officer) | Responsable de protección de datos | GDPR |
| **Long-Term Validation (LTV)** | Mecanismo de validación de firmas a largo plazo | Universal |

### 7.3. Términos de Inteligencia Artificial

| Término | Definición | Aplicación en HAYATE |
|---------|------------|---------------------|
| **Computer Vision** | IA para análisis de imágenes | Detección de lesiones en fotos de rescate |
| **NLP** (Natural Language Processing) | IA para procesamiento de lenguaje | Extracción de entidades de historiales clínicos |
| **ML Predictivo** | Machine Learning para predicción | Detección temprana de enfermedades |
| **Federated Learning** | Entrenamiento colaborativo sin compartir datos | Modelos de salud entre santuarios |
| **Edge AI** | IA en dispositivo local | Detección de lesiones en campo offline |
| **Model Drift** | Degradación de performance de modelo IA | Monitoreo de modelos en producción |
| **Fairness (IA)** | Ausencia de sesgos en modelos IA | Auditoría de matching equino-adoptante |
| **Explicabilidad** | Capacidad de explicar decisiones de IA | Diagnósticos asistidos por IA |
| **Synthetic Data** | Datos generados artificialmente para entrenar modelos | Entrenamiento sin exponer datos reales |
| **AIOps** | IA para operaciones de TI | Detección automática de anomalías en infra |

### 7.4. Términos Operativos del Dominio

| Término | Definición | Contexto |
|---------|------------|----------|
| **Santuario** | Establecimiento que alberga equinos rescatados de forma permanente | Operación |
| **Refugio** | Establecimiento temporal hasta encontrar adopción | Operación |
| **Hara** | Establecimiento de cría y reproducción | Vida activa |
| **Box** | Establo individual para un equino | Instalaciones |
| **Paddock** | Corral al aire libre para ejercicio y socialización | Instalaciones |
| **Cuarentena** | Aislamiento sanitario de nuevo ingreso o enfermo (14-21 días) | Sanidad |
| **Triage** | Clasificación por urgencia en emergencias (Rojo/Amarillo/Verde/Negro) | Rescate |
| **Matching** | Algoritmo de compatibilidad equino-adoptante con IA | Adopción |
| **Apadrinamiento** | Aporte económico recurrente sin adopción | Financiación |
| **Tiering** | Segmentación de donantes por nivel de aporte | Financiación |
| **SROI** (Social Return on Investment) | Retorno social de la inversión | Impacto social |
| **B-Corp** | Certificación de empresa con impacto social y ambiental | ESG |

---

## 8. Modelo de Dominio de Alto Nivel

### 8.1. Diagrama de Entidades Principales

```plantuml
@startuml Modelo_Dominio_HAYATE_v2
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 11

title Modelo de Dominio de Alto Nivel — HAYATE (疾風) v2.0

skinparam rectangle {
    BackgroundColor #E3F2FD
    BorderColor #1565C0
    FontColor #0D47A1
    RoundCorner 10
}

skinparam package {
    BackgroundColor #F5F5F5
    BorderColor #9E9E9E
    FontColor #424242
}

package "Dominio Equino" {
    rectangle "EQUINO\n(UMA + DID)" as Equino
    rectangle "DIGITAL TWIN\n(Simulación)" as DigitalTwin
    rectangle "EVENTO DE VIDA\n(Ciclo vital)" as EventoVida
    rectangle "DOCUMENTO\n(VC + PQC)" as Documento
}

package "Dominio Humano" {
    rectangle "ACTOR HUMANO\n(HITO + DID)" as Actor
    rectangle "ROL\n(SHUGO IAM)" as Rol
}

package "Dominio de IA" {
    rectangle "MODELO IA\n(ML, CV, NLP)" as ModeloIA
    rectangle "DATASET\n(Anonimizado)" as Dataset
}

package "Dominio Operativo" {
    rectangle "INSTALACIÓN\n(TENPO)" as Instalacion
    rectangle "OPERATIVO\n(RESCUE)" as Operativo
}

package "Dominio Financiero" {
    rectangle "DONACIÓN\n(OMOTE + ZKP)" as Donacion
    rectangle "SMART CONTRACT\n(MATCH)" as Contrato
}

' Relaciones
Equino --> DigitalTwin : "tiene gemelo"
Equino --> Actor : "pertenece a / es cuidado por"
Equino --> EventoVida : "experimenta"
Equino --> Documento : "tiene (VC firmado)"
Equino --> Instalacion : "reside en"
Equino --> Operativo : "es sujeto de"
Equino --> ModeloIA : "entrenado con datos de"
Actor --> Rol : "tiene asignado"
Actor --> Donacion : "realiza"
Actor --> Contrato : "firma"
Operativo --> Documento : "genera (evidencia PQC)"
Contrato --> Equino : "vincula"
ModeloIA --> Dataset : "entrenado con"

@enduml
```

### 8.2. Relaciones Clave

| Entidad Origen | Relación | Entidad Destino | Cardinalidad | Descripción |
|----------------|----------|-----------------|--------------|-------------|
| Equino | tiene | Identificador (Microchip, UELN, DID) | 1:N | Un equino puede tener múltiples identificadores |
| Equino | tiene | Digital Twin | 1:1 | Gemelo digital para simulación predictiva |
| Equino | pertenece a | Propietario/Tutor | N:1 | Un equino tiene un tutor activo, pero historial de propietarios |
| Equino | nace de | Madre (Yegua) | N:1 | Relación genealógica |
| Equino | tiene | Historia Clínica (FHIR) | 1:1 | Un expediente clínico por equino |
| Equino | participa en | Evento (Rescate, Competición) | N:M | Un equino puede participar en múltiples eventos |
| Equino | reside en | Instalación (Box, Paddock) | N:1 | Un equino tiene una ubicación activa |
| Actor Humano | tiene | Rol (Veterinario, Adoptante) | 1:N | Un actor puede tener múltiples roles |
| Actor Humano | gestiona | Equino | N:M | Relación de custodia o responsabilidad |
| Actor Humano | dona a | Campaña/Equino | N:M | Relación de financiamiento con ZKP |
| Modelo IA | entrena con | Dataset Anonimizado | N:M | Federated Learning sin compartir datos |
| Instalación | pertenece a | Santuario/Sede | N:1 | Jerarquía de instalaciones |
| Documento (VC) | refiere a | Equino/Actor | N:1 | Un documento está vinculado a una entidad |
| Smart Contract | ejecuta | Cláusulas de Adopción | 1:N | Cláusulas automáticas (devolución, seguimiento) |

### 8.3. Atributos Críticos por Entidad

#### Equino
- **ID único** (interno, generado por HAYATE)
- **DID** (Decentralized Identifier W3C)
- **Microchip** (ISO 11784/11785, 15 dígitos)
- **UELN** (Universal Equine Life Number, si aplica)
- **Nombre** (puede cambiar a lo largo de la vida)
- **Especie/Raza** (Equus caballus, árabe, criollo, etc.)
- **Sexo** (Macho, Hembra, Capón)
- **Fecha de nacimiento** (estimada o exacta)
- **Capa/Pelaje** (color y patrón)
- **Señas particulares** (marcas, remolinos, cicatrices)
- **Estado vital** (Activo, En Rescate, En Rehabilitación, Retirado, Fallecido)
- **Ubicación actual** (Santuario, Adoptante, Haras)
- **Digital Twin ID** (referencia al gemelo digital)

#### Digital Twin
- **ID único** (vinculado al equino)
- **Modelo de salud** (parámetros fisiológicos simulados)
- **Modelo de rendimiento** (capacidad física predicha)
- **Modelo de envejecimiento** (proyección de deterioro)
- **Datos de IoT** (wearables, sensores en tiempo real)
- **Predicciones** (enfermedades, lesiones, calidad de vida)

#### Actor Humano
- **ID único** (interno, generado por HAYATE)
- **DID** (Decentralized Identifier W3C)
- **Identidad SHUGO** (vinculación con IAM)
- **Tipo** (Staff, Voluntario, Adoptante, Donante, Veterinario, Autoridad)
- **Datos de contacto** (email, teléfono, dirección)
- **Consentimientos** (comunicaciones, uso de imagen, tratamiento de datos, entrenamiento de IA)
- **Certificaciones** (veterinario matriculado, voluntario capacitado)
- **Antecedentes** (verificación KYC/KYB, registro de inhabilitados)

#### Modelo IA
- **ID único** (interno)
- **Tipo** (Computer Vision, NLP, ML Predictivo, Matching)
- **Versión** (versionado de modelos)
- **Performance** (accuracy, precision, recall, F1)
- **Fairness** (métricas de sesgo)
- **Training Data** (referencia a datasets anonimizados)
- **Federated** (boolean: si fue entrenado con FL)

---

## 9. Restricciones y Reglas de Dominio

### 9.1. Reglas de Integridad

| ID | Regla | Descripción | Criticalidad |
|----|-------|-------------|--------------|
| **BR-001** | Un equino no puede ser purgado del sistema | El historial es inmutable; solo se archiva o anonimiza | 🔴 Crítica |
| **BR-002** | Todo cambio de estado vital debe estar certificado | Fallecimiento, eutanasia, adopción requieren documentación con firma PQC | 🔴 Crítica |
| **BR-003** | La evidencia legal debe tener cadena de custodia | Fotos, videos, testimonios con hash SHA-512 y timestamp RFC 3161 | 🔴 Crítica |
| **BR-004** | Los datos clínicos son confidenciales | Solo el tutor y veterinarios autorizados acceden (Confidential Computing) | 🟡 Alta |
| **BR-005** | Las sustancias controladas requieren doble firma | Ketamina, opioides, barbitúricos con trazabilidad de mg | 🔴 Crítica |
| **BR-006** | El consentimiento es revocable en cualquier momento | El actor puede retirar consentimiento de comunicaciones y entrenamiento de IA | 🟡 Alta |
| **BR-007** | Los expedientes judiciales tienen legal hold | No se destruyen mientras el caso esté activo | 🔴 Crítica |
| **BR-008** | La ubicación de equinos rescatados es sensible | No se publica en portal público sin autorización (Publication Firewall) | 🟡 Alta |
| **BR-009** | Los documentos legales deben tener validez 20+ años | Firmas híbridas PQC (Ed25519 + ML-DSA) obligatorias | 🔴 Crítica |
| **BR-010** | Los modelos de IA deben ser explicables | Especialmente en matching y diagnóstico asistido | 🔴 Crítica |

### 9.2. Reglas de Negocio

| ID | Regla | Descripción | Ejemplo |
|----|-------|-------------|---------|
| **BR-101** | Un equino no puede ser adoptado sin evaluación de aptitud | Debe completar rehabilitación y evaluación conductual con IA | Equino con agresividad no apto para familias con niños |
| **BR-102** | El adoptante debe pasar verificación de antecedentes | KYC/KYB, visita al entorno, entrevista | Adoptante con antecedentes de maltrato es rechazado |
| **BR-103** | El período de prueba post-adopción es de 90 días | Seguimiento intensivo con hitos a 7, 30, 90 días | Adoptante no reporta a 30 días → alerta |
| **BR-104** | Las donaciones recurrentes pueden cancelarse en cualquier momento | Sin penalización, con confirmación por email | Donante cancela suscripción → cese inmediato |
| **BR-105** | Los fondos restringidos se usan solo para el fin declarado | Donación para "Rescate de 10 caballos" no se usa para infraestructura | Campaña específica con trazabilidad ZKP |
| **BR-106** | El consentimiento para uso de imagen es específico por contexto | Foto para adopción ≠ foto para campaña de donación | Adoptante autoriza uso en perfil pero no en redes |
| **BR-107** | Los modelos de IA deben auditarse trimestralmente | Fairness, explicabilidad, performance | Modelo de matching con sesgo por raza → reentrenamiento |
| **BR-108** | Los datos para entrenamiento de IA requieren consentimiento explícito | Opt-in claro, opt-out fácil | Santuario acepta compartir datos anonimizados |

### 9.3. Restricciones Técnicas

| ID | Restricción | Descripción | Impacto |
|----|-------------|-------------|---------|
| **TR-001** | Los hashes criptográficos son inmutables | SHA-512 encadenado no puede alterarse | Integridad de auditoría |
| **TR-002** | Los logs de auditoría son WORM | Write Once, Read Many | Cumplimiento normativo |
| **TR-003** | La sincronización offline usa CRDTs | Sin conflictos en merge | Operación en campo |
| **TR-004** | Las APIs son versionadas (v1, v2) | Sin breaking changes en producción | Estabilidad de integraciones |
| **TR-005** | Los datos personales se cifran en reposo | AES-256-GCM para PII | Protección de privacidad |
| **TR-006** | Las sesiones expiran tras inactividad | 30 minutos para roles sensibles | Seguridad de acceso |
| **TR-007** | Los algoritmos criptográficos deben ser ágiles | Rotación sin tocar lógica de negocio | Preparación PQC |
| **TR-008** | Los modelos de IA deben tener fallback humano | Decisiones críticas siempre con validación humana | IA responsable |

---

## 10. Consideraciones Globales

### 10.1. Multi-Idioma

| Idioma | Prioridad | Fase | Consideraciones Especiales |
|--------|-----------|------|---------------------------|
| **Español** | 🔴 Crítica | Fase 1 (MVP) | Argentina, LATAM |
| **Inglés** | 🔴 Crítica | Fase 1 (MVP) | Internacional, FEI, Stud Books |
| **Portugués** | 🟡 Alta | Fase 2 | Brasil (mercado grande) |
| **Francés** | 🟢 Media | Fase 3 | FEI (sede en Suiza), Canadá |
| **Alemán** | 🟢 Media | Fase 3 | Mercado ecuestre fuerte |
| **Italiano** | 🟢 Media | Fase 3 | Mercado ecuestre fuerte |

**Requisitos técnicos:**
- **Unicode UTF-8** en toda la aplicación
- **i18n frameworks** (react-intl, i18next)
- **Pluralización** compleja (español: 1 caballo, 2 caballos; inglés: 1 horse, 2 horses)
- **Formatos de fecha** (DD/MM/YYYY vs. MM/DD/YYYY)
- **Formatos de número** (1.000,50 vs. 1,000.50)

### 10.2. Multi-Moneda

| Moneda | Código ISO | Prioridad | Fase | Consideraciones |
|--------|-----------|-----------|------|----------------|
| **Peso Argentino** | ARS | 🔴 Crítica | Fase 1 | Alta inflación, actualización diaria |
| **Dólar Estadounidense** | USD | 🔴 Crítica | Fase 1 | Referencia internacional |
| **Real Brasileño** | BRL | 🟡 Alta | Fase 2 | Mercado grande |
| **Euro** | EUR | 🟡 Alta | Fase 3 | Unión Europea |
| **Libra Esterlina** | GBP | 🟢 Media | Fase 3 | Mercado ecuestre fuerte |
| **Dólar Australiano** | AUD | 🟢 Media | Fase 3 | Mercado ecuestre fuerte |

**Requisitos técnicos:**
- **Conversión en tiempo real** (APIs de tipo de cambio)
- **Redondeo contable** por moneda
- **Impuestos por jurisdicción** (IVA, VAT, sales tax)
- **Reportes consolidados** en moneda base (USD)

### 10.3. Compliance Internacional

| Marco | Aplicación | Requisitos Clave |
|-------|------------|------------------|
| **GDPR** | UE y ciudadanos UE | Consentimiento explícito, DPO, breach notification 72h, derecho al olvido |
| **AI Act** | UE | Explicabilidad de IA, fairness, supervisión humana, registro de modelos de alto riesgo |
| **CCPA** | California, EE.UU. | Opt-out de venta de datos, disclosure de recopilación |
| **LGPD** | Brasil | Similar a GDPR, autoridad nacional (ANPD) |
| **PIPEDA** | Canadá | Consentimiento, acceso, corrección |
| **POPIA** | Sudáfrica | Similar a GDPR, autoridad nacional |
| **NIST PQC** | Global | Migración a algoritmos post-cuánticos (FIPS 203, 204, 205) |
| **W3C VC/DID** | Global | Estándares de identidad descentralizada |
| **FHIR Veterinary** | Global | Interoperabilidad de historiales clínicos |
| **One Health** | Global | Enfoque integrado de salud animal-humana-ambiental |

### 10.4. Interoperabilidad Sanitaria

**FHIR Veterinary (HL7):**
- Estándar para intercambio de historiales clínicos veterinarios
- Integración con laboratorios, imágenes DICOM, farmacias
- Compatibilidad con FHIR humano para enfoque One Health
- APIs RESTful con recursos: Patient (Equino), Observation, Condition, Procedure, Medication

**One Health:**
- Enfoque integrado de salud animal, humana y ambiental
- Detección temprana de zoonosis (rabia, leptospirosis, tiña)
- Colaboración con organismos de salud pública
- Datos anonimizados para investigación epidemiológica

---

## 11. Riesgos del Dominio

### 11.1. Riesgos Operativos

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| **Fallecimiento inesperado en campo** | Media | 🔴 Alto | Protocolo de eutanasia, seguro de vida, fondo de emergencia |
| **Brote de enfermedad infecciosa** | Baja | 🔴 Alto | Cuarentena, vacunación, notificación SENASA, IA predictiva |
| **Fuga o robo de equino** | Media | 🟡 Medio | Identificación microchip + DID, GPS, seguros |
| **Lesión de staff o voluntario** | Media | 🟡 Medio | EPP, capacitación, seguros de accidentes |
| **Fallo de infraestructura crítica** | Baja | 🔴 Alto | Mantenimiento preventivo, backups, DR, chaos engineering |
| **Model Drift en IA** | Media | 🟡 Medio | Monitoreo continuo, reentrenamiento trimestral |

### 11.2. Riesgos Legales

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| **Demanda por negligencia clínica** | Baja | 🔴 Alto | Historial clínico detallado, consentimiento informado, seguros |
| **Fraude de identidad equina** | Media | 🟡 Medio | Microchip + DID + verificación DNA, pasaporte VC |
| **Incumplimiento normativo** | Media | 🔴 Alto | Auditorías periódicas, consultoría legal, actualizaciones |
| **Violación de datos personales** | Baja | 🔴 Alto | PQC, Confidential Computing, penetration testing |
| **Disputa de propiedad** | Media | 🟡 Medio | Registro de propiedad, contratos, trazabilidad |
| **Ruptura criptográfica** | Baja | 🔴 Alto | Agile Cryptography, hybrid signatures, monitoreo NIST |
| **Regulación de IA restrictiva** | Media | 🟡 Medio | IA responsable desde día 1, compliance AI Act |

### 11.3. Riesgos Reputacionales

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| **Caso de maltrato en instalación** | Baja | 🔴 Alto | Auditorías, cámaras, protocolo de denuncia |
| **Mal uso de fondos donados** | Baja | 🔴 Alto | Transparencia con ZKP, auditoría externa, dashboard público |
| **Adopción fallida con difusión mediática** | Media | 🟡 Medio | Screening riguroso, seguimiento post-adopción, protocolo de comunicación |
| **Filtración de datos sensibles** | Baja | 🔴 Alto | PQC, Confidential Computing, controles de acceso |
| **Sesgo en modelos de IA** | Media | 🟡 Medio | Auditoría de fairness trimestral, diversidad en training data |

### 11.4. Riesgos Tecnológicos

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| **Ataque cuántico a criptografía** | Baja (corto plazo), Alta (largo plazo) | 🔴 Alto | PQC desde día 1, Agile Cryptography |
| **Fallo de modelo de IA en producción** | Media | 🟡 Medio | Fallback humano, monitoreo de performance |
| **Dependencia de proveedor cloud** | Media | 🟡 Medio | Multi-cloud strategy, containers |
| **Brecha de seguridad en integraciones** | Media | 🔴 Alto | API Gateway, rate limiting, OAuth 2.0 |
| **Fallo de sincronización offline** | Baja | 🟡 Medio | CRDTs, conflict resolution, testing exhaustivo |

---

## 12. Referencias y Fuentes

### 12.1. Normativas y Regulaciones

- **Ley 25.326** - Protección de los Datos Personales (Argentina)
- **Ley 14.346** - Bienestar Animal (Argentina)
- **Reglamento (UE) 2016/429** - Ley de Sanidad Animal (UE)
- **Reglamento (UE) 2015/262** - Identificación de équidos (UE)
- **AI Act (UE) 2024** - Regulación de Inteligencia Artificial
- **Animal Welfare Act** - EE.UU.
- **GDPR** - Reglamento General de Protección de Datos (UE)
- **NIST FIPS 203, 204, 205** - Estándares de Criptografía Post-Cuántica (2024)

### 12.2. Estándares Técnicos

- **ISO 11784/11785** - Identificación de animales con transpondedores
- **ISO 27001** - Gestión de Seguridad de la Información
- **SNOMED-CT** - Terminología clínica
- **LOINC** - Identificación de pruebas de laboratorio
- **DICOM** - Imágenes médicas
- **FHIR Veterinary** - Interoperabilidad de historiales clínicos veterinarios (HL7)
- **W3C Verifiable Credentials** - Credenciales verificables
- **W3C DID Core** - Identificadores descentralizados
- **OpenAPI 3.0** - Documentación de APIs REST

### 12.3. Organizaciones de Referencia

- **FEI** - Fédération Équestre Internationale (fei.org)
- **SENASA** - Servicio Nacional de Sanidad y Calidad Agroalimentaria (senasa.gob.ar)
- **OIE** - Organización Mundial de Sanidad Animal (oie.int)
- **AVMA** - American Veterinary Medical Association (avma.org)
- **RSPCA** - Royal Society for the Prevention of Cruelty to Animals (rspca.org.uk)
- **NIST** - National Institute of Standards and Technology (nist.gov)
- **HL7** - Health Level Seven International (hl7.org)
- **W3C** - World Wide Web Consortium (w3.org)

### 12.4. Literatura Científica

- **Horse Grimace Scale (HGS)** - Dalla Costa et al., 2014
- **Fecal Egg Count Reduction Test (FECRT)** - Coles et al., 1992
- **Equine Welfare Guidelines** - AVMA, 2020
- **Equine Biosecurity** - AAEP, 2019
- **Federated Learning for Healthcare** - Rieke et al., 2020
- **Post-Quantum Cryptography** - NIST, 2024
- **Digital Twin in Agriculture** - Verdouw et al., 2021
- **AI Ethics Guidelines** - EU High-Level Expert Group on AI, 2019

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del documento |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de IA/ML, Digital Twin, PQC, Federated Learning, Edge AI, FHIR Veterinary, One Health, Smart Contracts, API Economy, nuevos actores (aseguradoras, autoridades de IA), nuevos riesgos (IA, PQC, Model Drift), nuevas reglas (IA responsable, PQC) |

---

## 📎 Anexos

- **Anexo A:** Glosario completo de términos (`00_Global/A_Fundacionales/Glossary.md`)
- **Anexo B:** Mapa de stakeholders (`00_Global/A_Fundacionales/Stakeholder_Map.md`)
- **Anexo C:** Visión del producto (`00_Global/A_Fundacionales/Product_Vision.md`)
- **Anexo D:** Arquitectura del sistema (`00_Global/B_Arquitectura/System_Architecture_Overview.md`)
- **Anexo E:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`) — **por crear**
- **Anexo F:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`) — **por crear**

---

<div align="center">
<i>疾風 — "Viento veloz" — La esencia del caballo en movimiento</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>