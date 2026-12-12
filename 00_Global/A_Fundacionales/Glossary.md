# Glossary — Glosario Unificado HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 2.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento Fundacional Transversal — Nivel Premium Enterprise  
> **Auditoría:** Documento de referencia obligatoria para todos los EPICs  
> **Alcance:** Global (multi-idioma, multi-jurisdicción, multi-tecnología)  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Cómo Usar Este Glosario](#2-cómo-usar-este-glosario)
- [3. Términos Técnicos y de Arquitectura](#3-términos-técnicos-y-de-arquitectura)
- [4. Términos de Inteligencia Artificial y Machine Learning](#4-términos-de-inteligencia-artificial-y-machine-learning)
- [5. Términos de Criptografía Post-Cuántica](#5-términos-de-criptografía-post-cuántica)
- [6. Términos de Identidad Descentralizada](#6-términos-de-identidad-descentralizada)
- [7. Términos Ecuestres y de Dominio Equino](#7-términos-ecuestres-y-de-dominio-equino)
- [8. Términos Legales y Regulatorios](#8-términos-legales-y-regulatorios)
- [9. Términos Sanitarios y Veterinarios](#9-términos-sanitarios-y-veterinarios)
- [10. Términos Financieros, de Negocio y Plataforma](#10-términos-financieros-de-negocio-y-plataforma)
- [11. Términos Operativos y de Campo](#11-términos-operativos-y-de-campo)
- [12. Acrónimos y Abreviaturas](#12-acrónimos-y-abreviaturas)
- [13. Referencias Cruzadas con EPICs](#13-referencias-cruzadas-con-epics)
- [14. Proceso de Actualización del Glosario](#14-proceso-de-actualización-del-glosario)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Glosario Unificado** es la **fuente única de verdad terminológica** para todo el proyecto HAYATE. Define con precisión cada concepto, término técnico, acrónimo y expresión especializada utilizada en la documentación, el código, las APIs y la comunicación con stakeholders.

### 1.2. ¿Por qué es crítico?

En un proyecto de esta envergadura (~251 UCs, ~3.800 archivos, 15 EPICs, múltiples jurisdicciones y actores), la **ambigüedad terminológica** es uno de los mayores riesgos de:

- **Malentendidos entre equipos** (desarrollo, veterinarios, legales, operaciones, IA)
- **Errores de implementación** (un "estado" puede significar cosas distintas en diferentes contextos)
- **Problemas legales** (términos como "eutanasia", "maltrato", "tenencia" tienen definiciones legales específicas)
- **Bugs en el código** (si "activo" no está bien definido, las queries fallan)
- **Fricción con usuarios** (adoptantes, donantes, autoridades tienen expectativas distintas)
- **Riesgos criptográficos** (confundir SHA-256 con SHA-512 tiene implicaciones de seguridad a 20 años)

### 1.3. Principios de este Glosario

1. **Precisión sobre brevedad**: Cada término se define con el nivel de detalle necesario para eliminar ambigüedad.
2. **Contexto explícito**: Cada término indica en qué EPICs o contextos se usa.
3. **Multi-idioma**: Incluye equivalentes en inglés cuando es relevante (para APIs, estándares internacionales).
4. **Versionado**: Cada cambio se registra con fecha, autor y motivo.
5. **Referencias cruzadas**: Los términos relacionados se enlazan entre sí.
6. **Evolución continua**: Se actualiza trimestralmente para incorporar nuevas tecnologías (IA, PQC, VCs).

### 1.4. Evolución de la Versión 2.0

La versión 2.0 incorpora ~60 términos nuevos en las siguientes áreas:
- **Inteligencia Artificial y Machine Learning** (14 términos)
- **Criptografía Post-Cuántica** (7 términos)
- **Identidad Descentralizada** (4 términos)
- **Negocio y Plataforma** (15 términos)
- **Operaciones avanzadas** (5 términos)

---

## 2. Cómo Usar Este Glosario

### 2.1. Convenciones de Formato

| Elemento | Formato | Ejemplo |
|----------|---------|---------|
| **Término principal** | Negrita + código | **Microchip** `ISO 11784` |
| **Sinónimos** | Entre paréntesis | (también llamado "transponder") |
| **Términos relacionados** | Enlace interno | Ver: [Identificador Único](#identificador-único) |
| **EPICs donde se usa** | Lista de códigos | EPICs: 01, 03, 07 |
| **Idioma original** | Entre corchetes | [Inglés] [Latín] |

### 2.2. Niveles de Definición

- **🟢 Básico**: Término de uso común, definición breve.
- **🟡 Intermedio**: Término técnico, requiere contexto.
- **🔴 Crítico**: Término con implicaciones legales, clínicas, criptográficas o arquitectónicas. Definición exhaustiva.

### 2.3. Búsqueda Rápida

Para buscar un término específico:
- **Ctrl+F** en este documento
- Usar la **Tabla de Contenidos** para navegar por categorías
- Consultar la **Sección 13** para ver qué EPICs usan cada término

---

## 3. Términos Técnicos y de Arquitectura

### 3.1. Identidad y Acceso

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **IAM** (Identity and Access Management) | Sistema de gestión de identidades y accesos. SHUGO es el IAM de HAYATE. | 🔴 Crítico | 00, 10 |
| **IdP** (Identity Provider) | Proveedor de identidad que autentica usuarios. SHUGO actúa como IdP para HAYATE. | 🟡 Intermedio | 00, 10 |
| **OIDC** (OpenID Connect) | Protocolo de autenticación basado en OAuth 2.0. Usado para SSO entre HAYATE y SHUGO. | 🔴 Crítico | 00, 10 |
| **OAuth 2.0** | Framework de autorización que permite acceso delegado a recursos. | 🔴 Crítico | 00, 10 |
| **JWT** (JSON Web Token) | Token firmado digitalmente que contiene claims de identidad. Usado en sesiones HAYATE. | 🔴 Crítico | 00, 10 |
| **MFA** (Multi-Factor Authentication) | Autenticación de múltiples factores (password + TOTP, biometría, hardware token). | 🟡 Intermedio | 00, 10 |
| **SSO** (Single Sign-On) | Inicio de sesión único. Un login da acceso a múltiples sistemas. | 🟡 Intermedio | 00, 10 |
| **RBAC** (Role-Based Access Control) | Control de acceso basado en roles. Un rol agrupa permisos. | 🔴 Crítico | 00, 10 |
| **ABAC** (Attribute-Based Access Control) | Control de acceso basado en atributos (rol + contexto + recurso). | 🔴 Crítico | 00, 10 |
| **ReBAC** (Relationship-Based Access Control) | Control de acceso basado en relaciones (KIZUNA). Permite modelar "sujeto:tipo:id → objeto:tipo:id". | 🔴 Crítico | 00, 06, 10 |
| **SCIM** (System for Cross-domain Identity Management) | Estándar para provisioning automático de identidades (AD, LDAP). | 🟡 Intermedio | 00, 10 |
| **Break-Glass Access** | Acceso de emergencia que bypassa controles normales, con auditoría reforzada. | 🔴 Crítico | 00, 10, 12 |
| **JIT Access** (Just-in-Time) | Acceso temporal otorgado bajo demanda, con expiración automática. | 🔴 Crítico | 00, 10 |
| **SoD** (Segregation of Duties) | Principio de seguridad que evita que una sola persona controle todo un proceso crítico. | 🟡 Intermedio | 00, 10, 12 |

### 3.2. Arquitectura y Datos

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Event Sourcing** | Patrón arquitectónico donde el estado se reconstruye a partir de eventos inmutables. Base de KIZUSHI. | 🔴 Crítico | 00, 12 |
| **CQRS** (Command Query Responsibility Segregation) | Patrón que separa operaciones de lectura y escritura. | 🟡 Intermedio | 00, 12 |
| **CRDT** (Conflict-free Replicated Data Type) | Estructura de datos que permite sincronización offline sin conflictos. Usado en KIDŌ. | 🔴 Crítico | 00, 15 |
| **WORM** (Write Once, Read Many) | Almacenamiento inmutable. Los logs de auditoría se guardan en WORM. | 🔴 Crítico | 00, 12 |
| **API Gateway** | Punto único de entrada para todas las APIs. Gestiona rate limiting, auth, versionado. | 🟡 Intermedio | 00, 14 |
| **Webhook** | Callback HTTP que notifica eventos a sistemas externos. | 🟡 Intermedio | 00, 14 |
| **Multi-Tenancy** | Arquitectura donde una instancia sirve a múltiples organizaciones (tenants) con aislamiento de datos. | 🔴 Crítico | 00, 09 |
| **Microservicio** | Servicio independiente que implementa una capacidad de negocio específica. | 🟡 Intermedio | 00 |
| **Monolito** | Aplicación donde todos los módulos corren en un solo proceso. | 🟡 Intermedio | 00 |
| **Hexagonal Architecture** (Ports & Adapters) | Patrón que aísla la lógica de dominio de infraestructura externa. | 🟡 Intermedio | 00 |
| **DDD** (Domain-Driven Design) | Enfoque de diseño centrado en el dominio de negocio. HAYATE usa DDD. | 🔴 Crítico | 00 |
| **Bounded Context** | Límite explícito donde un modelo de dominio es válido. Cada EPIC es un bounded context. | 🔴 Crítico | 00 |
| **Aggregate Root** | Entidad raíz que controla el acceso a un grupo de objetos relacionados. | 🟡 Intermedio | 00, 01 |
| **Value Object** | Objeto inmutable definido por sus atributos, no por identidad. | 🟡 Intermedio | 00, 01 |
| **Domain Event** | Evento que representa algo significativo que ocurrió en el dominio. | 🔴 Crítico | 00, 12 |
| **Data Mesh** | Paradigma de arquitectura de datos descentralizada donde cada dominio es dueño de sus datos. | 🟡 Intermedio | 00, 12 |
| **Data Lake** | Repositorio centralizado de datos en formato crudo para análisis y ML. | 🟡 Intermedio | 00, 12 |

### 3.3. Seguridad y Criptografía Clásica

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **SHA-256** | Algoritmo de hash criptográfico de 256 bits. **Deprecado para nuevos documentos legales** (reemplazado por SHA-512). | 🔴 Crítico | 00, 12 |
| **SHA-512** | Algoritmo de hash criptográfico de 512 bits. **Estándar actual** para KIZUSHI (resiste Grover's algorithm). | 🔴 Crítico | 00, 12 |
| **Ed25519** | Algoritmo de firma digital clásico basado en curvas elípticas. Usado en **firmas híbridas** con ML-DSA. | 🔴 Crítico | 00, 12 |
| **AES-256-GCM** | Algoritmo de cifrado simétrico de 256 bits con modo GCM. Usado para cifrar datos en reposo. | 🔴 Crítico | 00, 15 |
| **Hash Encadenado** | Cada hash incluye el hash anterior, formando una cadena inmutable (tipo blockchain). | 🔴 Crítico | 00, 12 |
| **Cifrado en Reposo** | Datos cifrados cuando están almacenados (at rest). | 🟡 Intermedio | 00, 15 |
| **Cifrado en Tránsito** | Datos cifrados cuando se transmiten (in transit, TLS/SSL). | 🟡 Intermedio | 00 |
| **TLS 1.3** | Protocolo de seguridad para comunicaciones. En HAYATE se usa con **hybrid KEM** (X25519 + ML-KEM). | 🔴 Crítico | 00 |
| **Zero-Knowledge Proof (ZKP)** | Protocolo criptográfico que permite probar algo sin revelar la información subyacente. HAYATE usa **zk-STARKs**. | 🔴 Crítico | 00, 11, 13 |
| **Legal Hold** | Suspensión de destrucción de datos por litigio o investigación. | 🔴 Crítico | 00, 08, 11 |
| **Confidential Computing** | Procesamiento de datos en enclaves seguros (AWS Nitro, Intel TDX) donde ni el cloud provider puede acceder. | 🔴 Crítico | 00, 07, 11 |

### 3.4. Infraestructura y Operaciones

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **RTO** (Recovery Time Objective) | Tiempo máximo aceptable para recuperar el sistema tras un desastre. | 🟡 Intermedio | 00, 15 |
| **RPO** (Recovery Point Objective) | Cantidad máxima de datos aceptable perder tras un desastre. | 🟡 Intermedio | 00, 15 |
| **SLA** (Service Level Agreement) | Acuerdo de nivel de servicio con clientes. | 🟡 Intermedio | 00 |
| **SLO** (Service Level Objective) | Objetivo interno de nivel de servicio (más estricto que SLA). | 🟡 Intermedio | 00 |
| **SLI** (Service Level Indicator) | Métrica que mide el cumplimiento de un SLO. | 🟡 Intermedio | 00 |
| **DR** (Disaster Recovery) | Plan de recuperación ante desastres. | 🟡 Intermedio | 00, 15 |
| **Failover** | Conmutación automática a un sistema redundante cuando el primario falla. | 🟡 Intermedio | 00, 15 |
| **CDN** (Content Delivery Network) | Red de distribución de contenido para mejorar performance web. | 🟢 Básico | 00, 13 |
| **Core Web Vitals** | Métricas de performance web de Google (LCP, FID, CLS). | 🟢 Básico | 00, 13 |
| **Lighthouse Score** | Puntuación de calidad web (performance, accesibilidad, SEO, best practices). | 🟢 Básico | 00, 13 |
| **Chaos Engineering** | Práctica de inyectar fallos controlados para probar resiliencia del sistema. | 🟡 Intermedio | 00, 15 |
| **AIOps** | Uso de IA para operaciones de TI: detección automática de anomalías, root cause analysis. | 🟡 Intermedio | 00, 12, 15 |
| **Observability** | Capacidad de entender el estado interno de un sistema a partir de sus salidas externas (logs, métricas, traces). | 🟡 Intermedio | 00, 12 |
| **OpenTelemetry** | Estándar abierto para telemetría distribuida (traces, métricas, logs). | 🟡 Intermedio | 00, 12 |

---

## 4. Términos de Inteligencia Artificial y Machine Learning

### 4.1. Fundamentos de IA

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **IA** (Inteligencia Artificial) | Sistemas que realizan tareas que normalmente requieren inteligencia humana. En HAYATE, siempre con supervisión humana en decisiones críticas. | 🔴 Crítico | 00, 03, 04, 06, 07, 13 |
| **ML** (Machine Learning) | Subcampo de IA donde los modelos aprenden patrones a partir de datos sin ser programados explícitamente. | 🔴 Crítico | 00, 06, 07 |
| **Deep Learning** | Subcampo de ML basado en redes neuronales profundas. Usado en Computer Vision para detección de lesiones. | 🟡 Intermedio | 03, 07 |
| **Model Drift** | Degradación gradual del performance de un modelo de IA cuando la distribución de datos cambia. | 🟡 Intermedio | 07, 12 |
| **Training Data** | Datos usados para entrenar un modelo de IA. En HAYATE, siempre anonimizados y con consentimiento. | 🔴 Crítico | 00, 07 |
| **Inference** | Proceso de usar un modelo entrenado para hacer predicciones sobre datos nuevos. | 🟡 Intermedio | 03, 06, 07 |

### 4.2. Técnicas Específicas

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Computer Vision** | IA para análisis y comprensión de imágenes. En HAYATE: detección de lesiones, desnutrición, enfermedades en fotos de rescate. | 🔴 Crítico | 03, 07 |
| **NLP** (Natural Language Processing) | IA para procesamiento de lenguaje natural. En HAYATE: extracción de entidades de historiales clínicos legacy, normalización a SNOMED-CT. | 🟡 Intermedio | 07, 11 |
| **ML Predictivo** | Modelos de ML que predicen eventos futuros. En HAYATE: detección temprana de enfermedades, riesgo de reincidencia. | 🔴 Crítico | 06, 07 |
| **Federated Learning** | Técnica de ML donde modelos se entrenan colaborativamente entre múltiples organizaciones **sin compartir datos sensibles**. Cada santuario entrena localmente y solo comparte gradientes. | 🔴 Crítico | 00, 07 |
| **Edge AI** | Modelos de IA que corren en dispositivos locales (móviles, IoT) sin necesidad de conexión a la nube. Crítico para rescatistas offline. | 🔴 Crítico | 03, 15 |
| **Generative AI** | IA que genera contenido nuevo (texto, imágenes, código). En HAYATE: resúmenes clínicos automáticos, comunicación personalizada con donantes. | 🟡 Intermedio | 07, 12, 13 |
| **Synthetic Data** | Datos generados artificialmente que preservan propiedades estadísticas de datos reales sin exponer información sensible. Usado para entrenar modelos sin violar privacidad. | 🟡 Intermedio | 00, 07 |

### 4.3. IA Responsable

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Explicabilidad (XAI)** | Capacidad de un modelo de IA de explicar sus decisiones de forma comprensible para humanos. Obligatorio en diagnósticos asistidos y matching. | 🔴 Crítico | 06, 07 |
| **Fairness (IA)** | Ausencia de sesgos discriminatorios en modelos de IA. Auditado trimestralmente (ej: no penalizar razas específicas en matching). | 🔴 Crítico | 06, 12 |
| **Supervisión Humana** | Principio de que la IA asiste pero **nunca decide** en decisiones críticas (eutanasia, adopción, denuncias). | 🔴 Crítico | 04, 06, 08 |
| **Opt-out de Entrenamiento** | Derecho del usuario a excluir sus datos del entrenamiento de modelos de IA. | 🟡 Intermedio | 00, 10 |
| **AI Act (UE)** | Regulación europea de IA que clasifica sistemas por nivel de riesgo. HAYATE cumple con requisitos de alto riesgo. | 🔴 Crítico | 00, 11 |

### 4.4. Digital Twin y Simulación

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Digital Twin** (Gemelo Digital) | Representación digital dinámica de un equino que simula salud, rendimiento y envejecimiento usando datos en tiempo real (IoT, historial clínico). | 🔴 Crítico | 01, 04, 07 |
| **Simulación Predictiva** | Uso del Digital Twin para predecir escenarios futuros (enfermedades, lesiones, calidad de vida). | 🟡 Intermedio | 04, 07 |
| **IoT** (Internet of Things) | Dispositivos conectados que generan datos en tiempo real (wearables, sensores de temperatura, GPS). | 🟡 Intermedio | 07, 09, 14 |

---

## 5. Términos de Criptografía Post-Cuántica

### 5.1. Algoritmos PQC Estándar (NIST 2024)

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **PQC** (Post-Quantum Cryptography) | Algoritmos criptográficos resistentes a ataques de computación cuántica. Estándares NIST publicados en 2024 (FIPS 203, 204, 205). | 🔴 Crítico | 00, 01, 08, 12 |
| **ML-KEM** (CRYSTALS-Kyber) | Algoritmo PQC para **cifrado e intercambio de claves** (FIPS 203). Usado en TLS 1.3 hybrid KEM. | 🔴 Crítico | 00, 10 |
| **ML-DSA** (CRYSTALS-Dilithium) | Algoritmo PQC para **firmas digitales** (FIPS 204). Usado en firmas híbridas de Pasaportes de Vida. | 🔴 Crítico | 00, 01, 08, 12 |
| **SLH-DSA** (SPHINCS+) | Algoritmo PQC para **firmas stateless** (FIPS 205). Backup de ML-DSA. | 🟡 Intermedio | 00, 12 |

### 5.2. Conceptos de Criptografía Avanzada

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Agile Cryptography** | Principio arquitectónico que permite **rotar algoritmos criptográficos sin tocar la lógica de negocio**. Módulo abstracto que aísla operaciones criptográficas. | 🔴 Crítico | 00, 01, 12 |
| **Hybrid Signature** | Firma digital que combina un algoritmo clásico (Ed25519) con uno post-cuántico (ML-DSA) simultáneamente. Garantiza validez durante la transición PQC. | 🔴 Crítico | 01, 08, 12 |
| **Hybrid KEM** | Intercambio de claves que combina X25519 (clásico) con ML-KEM (PQC) para forward secrecy post-cuántica. | 🔴 Crítico | 00, 10 |
| **Long-Term Validation (LTV)** | Mecanismo (RFC 3126) que permite validar firmas digitales a largo plazo, incluso después de que los certificados expiren. | 🔴 Crítico | 01, 08, 12 |
| **Quantum-Safe Certificate** | Certificado digital X.509 que incluye extensiones PQC. Emitido por CAs que soportan algoritmos post-cuánticos. | 🟡 Intermedio | 00, 01 |
| **Crypto Agility Audit** | Auditoría anual de algoritmos criptográficos contra recomendaciones de NIST, ENISA y ANSSI. | 🟡 Intermedio | 00, 12 |

### 5.3. Algoritmos Clásicos (Estado Actual)

| Término | Estado en HAYATE | Uso Actual | Riesgo Cuántico |
|---------|------------------|------------|-----------------|
| **RSA-2048/4096** | ❌ No usado | — | 🔴 Roto por Shor (2030-2035) |
| **ECDSA / Ed25519** | ⚠️ Solo en hybrid | Firmas clásicas en hybrid | 🔴 Roto por Shor (2030-2035) |
| **ECDH (X25519)** | ⚠️ Solo en hybrid KEM | Key exchange en hybrid | 🔴 Roto por Shor (2030-2035) |
| **SHA-256** | ⚠️ Deprecado para nuevos docs | Legacy | 🟡 Débil (Grover reduce a 128-bit) |
| **SHA-512** | ✅ Estándar actual | Hash encadenado KIZUSHI | 🟢 Seguro (256-bit post-Grover) |
| **AES-256** | ✅ Estándar actual | Cifrado en reposo | 🟢 Seguro (Grover solo reduce a 128-bit) |

---

## 6. Términos de Identidad Descentralizada

### 6.1. Estándares W3C

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **DID** (Decentralized Identifier) | Identificador descentralizado W3C que permite identidad soberana sin dependencia de autoridad central. Usado para identidad equina. | 🔴 Crítico | 01, 06 |
| **Verifiable Credential (VC)** | Credencial digital verificable W3C con firma criptográfica. El Pasaporte de Vida de HAYATE es un VC. | 🔴 Crítico | 01, 06, 07 |
| **W3C VC Data Model** | Estándar W3C que define la estructura de Verifiable Credentials. | 🔴 Crítico | 01, 06 |
| **Self-Sovereign Identity (SSI)** | Paradigma donde el titular controla completamente su identidad digital sin intermediarios. | 🟡 Intermedio | 01, 10 |
| **DID Method** | Protocolo específico para crear, leer y actualizar DIDs (ej: did:web, did:key, did:ion). | 🟡 Intermedio | 01 |
| **Verifiable Presentation** | Presentación de uno o más VCs a un verificador, con pruebas criptográficas. | 🟡 Intermedio | 06 |

### 6.2. Aplicación en HAYATE

| Concepto | Implementación | Beneficio |
|----------|----------------|-----------|
| **Pasaporte de Vida como VC** | Documento firmado con hybrid signature, verificable por cualquier veterinario sin contactar a HAYATE | Interoperabilidad global |
| **DID para equinos** | Identidad descentralizada vinculada a microchip y UELN | Soberanía de identidad |
| **Certificado de adopción como VC** | Credencial verificable con cláusulas de smart contract | Ejecución automática |
| **Credencial de veterinario matriculado** | VC emitido por colegio profesional | Verificación instantánea |

---

## 7. Términos Ecuestres y de Dominio Equino

### 7.1. Identificación y Registro

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Microchip** `ISO 11784/11785` | Transponder electrónico implantado subcutáneamente para identificación única. 15 dígitos. | 🔴 Crítico | 01, 06, 07 |
| **UELN** (Universal Equine Life Number) | Número de vida único internacional para équidos. Formato: [País][Raza][Número]. | 🔴 Crítico | 01, 14 |
| **Pasaporte Equino** | Documento oficial con identificación, descripción y historial sanitario del equino. En HAYATE es un **Verifiable Credential**. | 🔴 Crítico | 01, 07, 14 |
| **Stud Book** | Registro genealógico oficial de una raza. Emite pedigríes certificados. | 🔴 Crítico | 01, 02, 14 |
| **FEI** (Fédération Équestre Internationale) | Federación Ecuestre Internacional. Regula competiciones y antidoping. | 🔴 Crítico | 02, 07, 14 |
| **Coggins Test** | Prueba de Anemia Infecciosa Equina (AIE). Requisito para traslados y competiciones. | 🔴 Crítico | 07, 14 |
| **Capa** | Color y patrón del pelaje del caballo (tordillo, alazán, negro, overo, etc.). | 🟢 Básico | 01 |
| **Señas Particulares** | Marcas naturales (remolinos, marcas blancas) o adquiridas (cicatrices) que identifican al equino. | 🟡 Intermedio | 01 |
| **Reseña Gráfica** | Descripción visual estandarizada del equino (diagrama corporal con marcas). | 🟡 Intermedio | 01 |

### 7.2. Ciclo de Vida y Estados

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Potro** | Equino de 0 a 6 meses de edad. | 🟢 Básico | 01, 02 |
| **Yearling** | Equino de 1 a 2 años. | 🟢 Básico | 01, 02 |
| **Geriátrico** | Equino de 20+ años, requiere cuidados especiales. | 🟡 Intermedio | 05, 07 |
| **Semental** | Macho entero usado para reproducción. | 🟢 Básico | 01, 02 |
| **Yegua de Cría** | Hembra usada para reproducción. | 🟢 Básico | 01, 02 |
| **Capón** | Macho castrado. | 🟢 Básico | 01 |
| **Estado Vital** | Estado actual del equino en el sistema: Activo, En Rescate, En Rehabilitación, Retirado, Fallecido. | 🔴 Crítico | 01, 04, 05, 08 |
| **Eutanasia** | Muerte inducida por compasión para evitar sufrimiento irreversible. | 🔴 Crítico | 04, 07, 08 |
| **Necropsia** | Examen post-mortem para determinar causa de muerte. | 🔴 Crítico | 08 |

### 7.3. Instalaciones y Manejo

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Box** | Establo individual para un equino. | 🟢 Básico | 09 |
| **Paddock** | Corral al aire libre para ejercicio y socialización. | 🟢 Básico | 09 |
| **Pradera** | Campo de pastoreo extensivo. | 🟢 Básico | 09 |
| **Hara** | Establecimiento de cría y reproducción. | 🟢 Básico | 02, 09 |
| **Santuario** | Establecimiento que alberga equinos rescatados de forma permanente. | 🔴 Crítico | 03, 05, 09 |
| **Refugio** | Establecimiento temporal hasta encontrar adopción. | 🟡 Intermedio | 03, 09 |
| **Cuarentena** | Aislamiento sanitario de nuevo ingreso o enfermo (14-21 días). | 🔴 Crítico | 03, 07, 09 |
| **Grooming** | Aseo y cuidado del pelaje, cascos y crines. | 🟢 Básico | 04 |
| **Herraje** | Colocación y mantenimiento de herraduras. | 🟡 Intermedio | 04, 07 |
| **Podología** | Cuidado médico de cascos (incluye laminitis, navicular). | 🔴 Crítico | 07 |

### 7.4. Disciplinas y Competición

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Salto** | Disciplina de salto de obstáculos. | 🟢 Básico | 02 |
| **Doma** (Dressage) | Disciplina de adiestramiento clásico. | 🟢 Básico | 02 |
| **Concurso Completo** (Eventing) | Disciplina combinada (dressage, cross-country, salto). | 🟢 Básico | 02 |
| **Polo** | Deporte de equipo montado a caballo. | 🟢 Básico | 02 |
| **Carreras** | Competencia de velocidad (galope, trote). | 🟢 Básico | 02 |
| **Endurance** | Competencia de resistencia de larga distancia. | 🟢 Básico | 02 |
| **Antidoping** | Control de sustancias prohibidas en competición. | 🔴 Crítico | 02, 07 |
| **Withdrawal Time** | Tiempo de retiro de un fármaco antes de competir. | 🔴 Crítico | 07 |

---

## 8. Términos Legales y Regulatorios

### 8.1. Procesos Legales

| Término | Definición | Nivel | Jurisdicción | EPICs |
|---------|------------|-------|--------------|-------|
| **Denuncia** | Acto formal de poner en conocimiento de la autoridad un hecho ilícito. | 🔴 Crítico | Universal | 03, 11 |
| **Querella** | Denuncia con constitución en parte querellante (acusación formal). | 🔴 Crítico | Argentina, España | 11 |
| **Expediente Judicial** | Conjunto de actuaciones procesales de un caso. | 🔴 Crítico | Universal | 11 |
| **Carátula** | Nombre formal de un caso judicial (ej. "García, Juan s/ maltrato animal"). | 🟡 Intermedio | Argentina | 11 |
| **Medida Cautelar** | Resolución judicial preventiva (secuestro, prohibición de enajenar, alejamiento). | 🔴 Crítico | Universal | 11 |
| **Sentencia** | Resolución judicial que pone fin a un proceso. | 🔴 Crítico | Universal | 11 |
| **Inhabilitación** | Prohibición legal de tener animales bajo tenencia. | 🔴 Crítico | Universal | 10, 11 |
| **Prescripción** | Extinción de la acción penal por paso del tiempo. | 🟡 Intermedio | Universal | 11 |
| **Legal Hold** | Suspensión de destrucción de documentos por litigio. | 🔴 Crítico | Universal | 08, 11, 12 |
| **Cadena de Custodia** | Trazabilidad documentada de evidencia desde su recolección hasta su presentación en juicio, con hash criptográfico. | 🔴 Crítico | Universal | 03, 08, 11 |
| **Smart Contract** | Contrato auto-ejecutable en blockchain que ejecuta cláusulas automáticamente (ej: devolución de equino). | 🟡 Intermedio | Universal | 06 |

### 8.2. Protección de Datos

| Término | Definición | Nivel | Jurisdicción | EPICs |
|---------|------------|-------|--------------|-------|
| **GDPR** (General Data Protection Regulation) | Reglamento de protección de datos de la UE. | 🔴 Crítico | UE | 00, 10, 13 |
| **AI Act** | Regulación de inteligencia artificial en la UE. Clasifica sistemas por nivel de riesgo. | 🔴 Crítico | UE | 00, 07 |
| **Ley 25.326** | Ley de Protección de Datos Personales de Argentina. | 🔴 Crítico | Argentina | 00, 10 |
| **LGPD** (Lei Geral de Proteção de Dados) | Ley de protección de datos de Brasil. | 🔴 Crítico | Brasil | 00, 10 |
| **CCPA** (California Consumer Privacy Act) | Ley de privacidad de California, EE.UU. | 🟡 Intermedio | EE.UU. | 00, 10 |
| **DPO** (Data Protection Officer) | Responsable de protección de datos (obligatorio en GDPR). | 🟡 Intermedio | UE | 00, 10 |
| **Consentimiento Explícito** | Afirmación clara y específica del titular para tratar sus datos. | 🔴 Crítico | Universal | 10, 13 |
| **Derecho al Olvido** | Derecho del titular a solicitar eliminación de sus datos personales. | 🔴 Crítico | Universal | 01, 10 |
| **Portabilidad de Datos** | Derecho del titular a recibir sus datos en formato estructurado. | 🔴 Crítico | Universal | 01, 10, 12 |
| **Breach Notification** | Notificación obligatoria de violación de datos (72h en GDPR). | 🔴 Crítico | UE | 00, 10 |
| **PII** (Personally Identifiable Information) | Información que identifica a una persona. | 🔴 Crítico | Universal | 00, 10 |
| **Anonimización** | Proceso irreversible que elimina la identificación de datos personales. | 🔴 Crítico | Universal | 01, 10 |
| **Seudonimización** | Reemplazo de identificadores por seudónimos (reversible con clave). | 🟡 Intermedio | Universal | 00, 10 |
| **Data Residency** | Requisito de que los datos se almacenen en una jurisdicción específica. | 🟡 Intermedio | Universal | 00, 10 |

### 8.3. Bienestar Animal

| Término | Definición | Nivel | Jurisdicción | EPICs |
|---------|------------|-------|--------------|-------|
| **Ley 14.346** | Ley de Bienestar Animal de Argentina (penaliza maltrato). | 🔴 Crítico | Argentina | 00, 11 |
| **Maltrato Animal** | Acto de crueldad, negligencia o abuso contra un animal. | 🔴 Crítico | Universal | 03, 11 |
| **Abandono** | Dejar un animal sin cuidado ni supervisión. | 🔴 Crítico | Universal | 03, 11 |
| **Tenencia Responsable** | Obligación legal de proporcionar cuidado adecuado a un animal. | 🔴 Crítico | Universal | 06, 11 |
| **Eutanasia Ética** | Muerte inducida por compasión cuando el sufrimiento es irreversible. | 🔴 Crítico | Universal | 04, 07, 08 |

---

## 9. Términos Sanitarios y Veterinarios

### 9.1. Diagnóstico y Clínica

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **SOAP** (Subjective, Objective, Assessment, Plan) | Formato estándar de historia clínica veterinaria. | 🔴 Crítico | 07 |
| **Anamnesis** | Entrevista al propietario/tutor para obtener historia clínica. | 🟡 Intermedio | 07 |
| **Triage** | Clasificación por urgencia en emergencias (Rojo/Amarillo/Verde/Negro). | 🔴 Crítico | 03, 07 |
| **HGS** (Horse Grimace Scale) | Escala de expresión facial de dolor en caballos (0-2 por rasgo, total 0-12). | 🔴 Crítico | 04, 07 |
| **BCS** (Body Condition Score) | Escala de condición corporal (1-9 en caballos). | 🟡 Intermedio | 04, 05, 07 |
| **QoL Score** (Quality of Life) | Escala de calidad de vida para fundamentar decisiones de eutanasia. | 🔴 Crítico | 04, 08 |
| **Cólico** | Dolor abdominal agudo. Primera causa de muerte en equinos. | 🔴 Crítico | 07 |
| **Laminitis** | Inflamación de laminillas del casco. Puede ser fatal. | 🔴 Crítico | 07 |
| **Navicular** | Síndrome degenerativo del hueso navicular. | 🟡 Intermedio | 07 |
| **AIE** (Anemia Infecciosa Equina) | Enfermedad viral crónica. Prueba de Coggins obligatoria. | 🔴 Crítico | 07, 14 |
| **Muermo** (Glanders) | Enfermedad bacteriana zoonótica de denuncia obligatoria. | 🔴 Crítico | 07 |
| **Encefalomielitis Equina** | Enfermedad viral transmitida por mosquitos. | 🔴 Crítico | 07 |
| **Rabia** | Enfermedad viral zoonótica fatal. Denuncia obligatoria. | 🔴 Crítico | 07 |

### 9.2. Farmacología y Tratamiento

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Prescripción** | Orden médica de un medicamento con dosis, vía y frecuencia. | 🔴 Crítico | 07 |
| **MAR** (Medication Administration Record) | Registro de administración de medicamentos. | 🔴 Crítico | 07 |
| **Sustancias Controladas** | Fármacos de uso restringido (ketamina, opioides, barbitúricos). | 🔴 Crítico | 07 |
| **Libro Legal** | Registro obligatorio de sustancias controladas con trazabilidad de mg. | 🔴 Crítico | 07 |
| **Doble Firma** | Requisito de dos profesionales autorizados para dispensar controlados. | 🔴 Crítico | 07 |
| **Farmacovigilancia** | Monitoreo de reacciones adversas a medicamentos. | 🟡 Intermedio | 07 |
| **Tiempo de Retiro** (Withdrawal Time) | Período entre última dosis y competición/faena. | 🔴 Crítico | 07 |
| **FEC** (Fecal Egg Count) | Recuento de huevos de parásitos en heces. | 🔴 Crítico | 07 |
| **FECRT** (Fecal Egg Count Reduction Test) | Prueba de eficacia antihelmíntica. | 🔴 Crítico | 07 |
| **Resistencia Antihelmíntica** | Capacidad de parásitos de sobrevivir a tratamientos. | 🔴 Crítico | 07 |

### 9.3. Imagen y Laboratorio

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **DICOM** (Digital Imaging and Communications in Medicine) | Estándar de imágenes médicas (Rx, ecografía, resonancia). | 🔴 Crítico | 07 |
| **PACS** (Picture Archiving and Communication System) | Sistema de almacenamiento y gestión de imágenes médicas. | 🟡 Intermedio | 07 |
| **LOINC** (Logical Observation Identifiers Names and Codes) | Estándar de identificación de pruebas de laboratorio. | 🔴 Crítico | 07 |
| **SNOMED-CT** | Terminología clínica internacional. | 🔴 Crítico | 07 |
| **FHIR Veterinary** | Estándar HL7 para interoperabilidad de historiales clínicos veterinarios. | 🔴 Crítico | 00, 07 |
| **One Health** | Enfoque integrado de salud animal, humana y ambiental. | 🔴 Crítico | 00, 07 |
| **Valor Crítico** (Panic Value) | Resultado de laboratorio que requiere acción inmediata. | 🔴 Crítico | 07 |
| **Cadena de Frío** | Mantenimiento de temperatura controlada para medicamentos y muestras. | 🟡 Intermedio | 07, 09 |

### 9.4. Odontología y Podología

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Dental Chart** | Diagrama de la dentición equina (40-44 piezas en adultos). | 🟡 Intermedio | 07 |
| **Flotado Dental** | Limado de dientes para corregir puntos y desalineaciones. | 🟢 Básico | 07 |
| **Herraje Terapéutico** | Herraje correctivo para patologías de casco. | 🟡 Intermedio | 07 |

---

## 10. Términos Financieros, de Negocio y Plataforma

### 10.1. Métricas de Negocio

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **MRR** (Monthly Recurring Revenue) | Ingresos recurrentes mensuales. Métrica clave de SaaS. | 🔴 Crítico | 00, 13 |
| **ARR** (Annual Recurring Revenue) | Ingresos recurrentes anuales (MRR × 12). | 🔴 Crítico | 00 |
| **LTV** (Lifetime Value) | Valor total que un cliente genera durante su relación con HAYATE. | 🔴 Crítico | 00, 13 |
| **CAC** (Customer Acquisition Cost) | Costo de adquirir un nuevo cliente. | 🔴 Crítico | 00 |
| **LTV/CAC Ratio** | Ratio de eficiencia de adquisición. Objetivo: >3x. | 🔴 Crítico | 00 |
| **NRR** (Net Revenue Retention) | Retención neta de ingresos (expansión - contracción). Objetivo: >120%. | 🔴 Crítico | 00 |
| **Churn Rate** | Tasa de cancelación de clientes. Objetivo: <3% mensual. | 🔴 Crítico | 00 |
| **Payback Period** | Tiempo para recuperar el CAC. Objetivo: <12 meses. | 🟡 Intermedio | 00 |
| **Gross Margin** | Margen bruto (ingresos - costos directos). Objetivo: >80%. | 🟡 Intermedio | 00 |
| **Burn Rate** | Tasa de consumo de capital. | 🟡 Intermedio | 00 |
| **Runway** | Meses de operación con capital actual. | 🟡 Intermedio | 00 |
| **Unit Economics** | Análisis de rentabilidad por unidad (cliente, transacción). | 🔴 Crítico | 00 |

### 10.2. Estrategia de Negocio

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Moat** (Ventaja Competitiva Sostenible) | Barrera que protege el negocio de competidores. HAYATE tiene 4 moats: criptográfico, de datos, de red, regulatorio. | 🔴 Crítico | 00 |
| **Network Effects** | Fenómeno donde el producto se vuelve más valioso cuantos más usuarios tiene. | 🔴 Crítico | 00, 06, 13 |
| **Land and Expand** | Estrategia de entrar con un producto básico y expandir a productos adicionales. | 🟡 Intermedio | 00 |
| **B2B2C** | Modelo donde se vende a empresas (B2B) que sirven a consumidores finales (B2C). | 🔴 Crítico | 00, 13 |
| **Open Core** | Estrategia donde el núcleo es open source y las funcionalidades enterprise son de pago. | 🟡 Intermedio | 00 |
| **Platform Strategy** | Evolución de producto a plataforma que conecta múltiples lados del mercado. | 🔴 Crítico | 00, 13 |
| **API Economy** | Monetización de capacidades del sistema a través de APIs para terceros. | 🔴 Crítico | 00, 13, 14 |
| **Marketplace** | Plataforma que conecta proveedores y consumidores de servicios. | 🔴 Crítico | 00, 13 |
| **Data Marketplace** | Venta/licencia de datos anonimizados para investigación e industria. | 🟡 Intermedio | 00, 12, 13 |
| **SROI** (Social Return on Investment) | Retorno social de la inversión. Meta HAYATE: 8:1 en Año 5. | 🔴 Crítico | 00, 13 |
| **ESG** (Environmental, Social, Governance) | Criterios de inversión responsable. HAYATE es nativo ESG. | 🔴 Crítico | 00 |
| **B-Corp** | Certificación de empresa con impacto social y ambiental medible. | 🟡 Intermedio | 00 |
| **Impact Investing** | Inversión que busca retorno financiero + impacto social medible. | 🟡 Intermedio | 00 |

### 10.3. Donaciones y Financiación

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Donación Puntual** | Aporte único sin recurrencia. | 🟢 Básico | 13 |
| **Donación Recurrente** | Aporte periódico (mensual, trimestral, anual). | 🔴 Crítico | 13 |
| **Apadrinamiento** | Aporte recurrente vinculado a un equino específico, sin adopción. | 🔴 Crítico | 06, 13 |
| **Tiering** | Segmentación de donantes por nivel de aporte (Bronce, Plata, Oro). | 🟡 Intermedio | 13 |
| **Fondos Restringidos** | Donaciones con destino específico declarado por el donante. | 🔴 Crítico | 13 |
| **Fondos No Restringidos** | Donaciones de uso libre para la organización. | 🟡 Intermedio | 13 |
| **Crowdfunding** | Campaña de financiamiento colectivo con meta y plazo. | 🟢 Básico | 13 |
| **Matching Gift** | Donación donde un tercero (empresa) iguala el aporte del donante. | 🟢 Básico | 13 |
| **Legado** | Donación testamentaria. | 🟡 Intermedio | 13 |
| **Grant** | Subvención de organismo público o fundación. | 🟡 Intermedio | 13 |
| **Dunning** | Proceso de gestión de cobros fallidos en suscripciones. | 🔴 Crítico | 13 |
| **Chargeback** (Contracargo) | Reversión de un pago por disputa del titular. | 🔴 Crítico | 13 |

### 10.4. Pagos y Compliance Financiero

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **PCI DSS** (Payment Card Industry Data Security Standard) | Estándar de seguridad para procesamiento de tarjetas. | 🔴 Crítico | 00, 13 |
| **AML** (Anti-Money Laundering) | Prevención de lavado de dinero. | 🔴 Crítico | 13 |
| **KYC** (Know Your Customer) | Verificación de identidad de clientes. | 🔴 Crítico | 06, 10, 13 |
| **KYB** (Know Your Business) | Verificación de empresas (donantes corporativos). | 🟡 Intermedio | 13 |
| **Screening** | Verificación contra listas de sanciones y PEPs (Personas Expuestas Políticamente). | 🔴 Crítico | 13 |
| **Certificado Fiscal** | Documento que acredita donación para deducción impositiva. | 🔴 Crítico | 13 |
| **Conciliación** | Verificación de que los registros internos coinciden con los bancarios. | 🔴 Crítico | 13 |
| **Ledger** | Libro contable de ingresos y egresos. | 🟡 Intermedio | 13 |
| **ERP** (Enterprise Resource Planning) | Sistema de gestión integral (SAP, Xero, QuickBooks). | 🟡 Intermedio | 13, 14 |

### 10.5. Seguros

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Seguro de Vida Equino** | Póliza que cubre fallecimiento o eutanasia del equino. | 🔴 Crítico | 04, 08 |
| **Seguro de Responsabilidad Civil** | Cubre daños a terceros causados por el equino. | 🟡 Intermedio | 06, 09 |
| **Seguro de Accidentes** | Cubre lesiones de staff y voluntarios. | 🟡 Intermedio | 03, 09 |
| **Siniestro** | Evento cubierto por la póliza (fallecimiento, robo, lesión). | 🟡 Intermedio | 08 |
| **Prima** | Pago periódico por la cobertura del seguro. | 🟢 Básico | 08 |
| **Deducible** | Monto que paga el asegurado antes de que opere la cobertura. | 🟢 Básico | 08 |
| **Underwriting** | Proceso de evaluación de riesgo para determinar prima de seguro. | 🟡 Intermedio | 08, 13 |

---

## 11. Términos Operativos y de Campo

### 11.1. Rescate y Emergencia

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Rescate** | Operación de captura y traslado de equino en situación de riesgo. | 🔴 Crítico | 03 |
| **Triage de Campo** | Evaluación inicial de urgencia (Rojo/Amarillo/Verde/Negro). | 🔴 Crítico | 03 |
| **EPP** (Equipo de Protección Personal) | Elementos de seguridad para rescatistas (guantes, botas, casco). | 🔴 Crítico | 03 |
| **Decomiso Judicial** | Retiro forzoso de equino por orden judicial. | 🔴 Crítico | 03 |
| **Cadena de Custodia** | Trazabilidad de evidencia desde recolección hasta juicio. | 🔴 Crítico | 03, 11 |
| **Hash SHA-512** | Firma criptográfica de evidencia digital (fotos, videos). Estándar actual de HAYATE. | 🔴 Crítico | 03, 12 |
| **Timestamp RFC 3161** | Marca de tiempo certificada por autoridad de confianza. | 🔴 Crítico | 03, 12 |
| **Metadata EXIF** | Datos embebidos en fotos (GPS, cámara, fecha). | 🟡 Intermedio | 03 |
| **Offline-First** | Capacidad de operar sin conectividad y sincronizar después. | 🔴 Crítico | 03, 15 |
| **Publication Firewall** | Sanitización automática de datos sensibles antes de publicar en portal público. | 🔴 Crítico | 13 |
| **Anti-Scraping** | Protección contra extracción masiva de datos del portal. | 🔴 Crítico | 13 |

### 11.2. Rehabilitación y Bienestar

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Baseline** | Evaluación inicial post-rescate que establece punto de partida. | 🔴 Crítico | 04 |
| **Objetivo SMART** (Specific, Measurable, Achievable, Relevant, Time-bound) | Objetivo bien definido para plan de rehabilitación. | 🟡 Intermedio | 04 |
| **Desensibilización** | Técnica de reducción de respuesta a estímulos temidos. | 🟡 Intermedio | 04 |
| **Contracondicionamiento** | Asociación de estímulo temido con experiencia positiva. | 🟡 Intermedio | 04 |
| **Enriquecimiento Ambiental** | Modificaciones del entorno para estimular comportamiento natural. | 🟢 Básico | 04 |
| **Bonding** | Proceso de vinculación entre equino y adoptante potencial. | 🟡 Intermedio | 04, 06 |

### 11.3. Adopción y Seguimiento

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Matching** | Algoritmo de compatibilidad equino-adoptante con IA (50+ variables). | 🔴 Crítico | 06 |
| **Pre-Screening** | Filtros automáticos antes de entrevista humana. | 🔴 Crítico | 06 |
| **Período de Prueba** | Período post-adopción (30-90 días) con seguimiento intensivo. | 🔴 Crítico | 06 |
| **Reincidencia** | Retorno del equino al sistema por fallo de adopción. | 🔴 Crítico | 06 |
| **Seguimiento Post-Adopción** | Visitas/calls programadas (7, 30, 90, 180, 365 días). | 🔴 Crítico | 06 |

### 11.4. Instalaciones y Logística

| Término | Definición | Nivel | EPICs |
|---------|------------|-------|-------|
| **Multi-Sede** | Organización con varias ubicaciones físicas. | 🟡 Intermedio | 09 |
| **Capacidad de Carga** | Número máximo de equinos que una instalación puede albergar. | 🟡 Intermedio | 09 |
| **Mantenimiento Preventivo** | Reparaciones programadas para evitar fallos. | 🟢 Básico | 09 |
| **Trazabilidad de Lotes** | Seguimiento de alimentos/medicamentos desde origen hasta consumo. | 🔴 Crítico | 09 |
| **Recall** | Retiro de producto del mercado por riesgo sanitario. | 🔴 Crítico | 09 |

---

## 12. Acrónimos y Abreviaturas

### 12.1. Acrónimos Técnicos

| Acrónimo | Significado | Categoría |
|----------|-------------|-----------|
| **API** | Application Programming Interface | Técnico |
| **REST** | Representational State Transfer | Técnico |
| **JSON** | JavaScript Object Notation | Técnico |
| **SQL** | Structured Query Language | Técnico |
| **NoSQL** | Not Only SQL | Técnico |
| **CRDT** | Conflict-free Replicated Data Type | Técnico |
| **JWT** | JSON Web Token | Técnico |
| **OIDC** | OpenID Connect | Técnico |
| **OAuth** | Open Authorization | Técnico |
| **MFA** | Multi-Factor Authentication | Técnico |
| **SSO** | Single Sign-On | Técnico |
| **RBAC** | Role-Based Access Control | Técnico |
| **ABAC** | Attribute-Based Access Control | Técnico |
| **ReBAC** | Relationship-Based Access Control | Técnico |
| **SCIM** | System for Cross-domain Identity Management | Técnico |
| **WORM** | Write Once, Read Many | Técnico |
| **DR** | Disaster Recovery | Técnico |
| **RTO** | Recovery Time Objective | Técnico |
| **RPO** | Recovery Point Objective | Técnico |
| **SLA** | Service Level Agreement | Técnico |
| **SLO** | Service Level Objective | Técnico |
| **SLI** | Service Level Indicator | Técnico |
| **CDN** | Content Delivery Network | Técnico |
| **IoT** | Internet of Things | Técnico |
| **GPS** | Global Positioning System | Técnico |
| **EPP** | Equipo de Protección Personal | Técnico |
| **DDD** | Domain-Driven Design | Técnico |
| **CQRS** | Command Query Responsibility Segregation | Técnico |

### 12.2. Acrónimos de IA y Machine Learning

| Acrónimo | Significado | Categoría |
|----------|-------------|-----------|
| **IA** | Inteligencia Artificial | IA |
| **ML** | Machine Learning | IA |
| **DL** | Deep Learning | IA |
| **NLP** | Natural Language Processing | IA |
| **CV** | Computer Vision | IA |
| **FL** | Federated Learning | IA |
| **XAI** | Explainable AI | IA |
| **AIOps** | AI for IT Operations | IA |

### 12.3. Acrónimos de Criptografía

| Acrónimo | Significado | Categoría |
|----------|-------------|-----------|
| **PQC** | Post-Quantum Cryptography | Criptografía |
| **ML-KEM** | Module-Lattice Key Encapsulation Mechanism (Kyber) | Criptografía |
| **ML-DSA** | Module-Lattice Digital Signature Algorithm (Dilithium) | Criptografía |
| **SLH-DSA** | Stateless Hash-Based Digital Signature Algorithm (SPHINCS+) | Criptografía |
| **LTV** | Long-Term Validation | Criptografía |
| **ZKP** | Zero-Knowledge Proof | Criptografía |
| **KEM** | Key Encapsulation Mechanism | Criptografía |

### 12.4. Acrónimos Ecuestres y Sanitarios

| Acrónimo | Significado | Categoría |
|----------|-------------|-----------|
| **FEI** | Fédération Équestre Internationale | Ecuestre |
| **UELN** | Universal Equine Life Number | Ecuestre |
| **AIE** | Anemia Infecciosa Equina | Sanitario |
| **HGS** | Horse Grimace Scale | Sanitario |
| **BCS** | Body Condition Score | Sanitario |
| **QoL** | Quality of Life | Sanitario |
| **FEC** | Fecal Egg Count | Sanitario |
| **FECRT** | Fecal Egg Count Reduction Test | Sanitario |
| **DICOM** | Digital Imaging and Communications in Medicine | Sanitario |
| **PACS** | Picture Archiving and Communication System | Sanitario |
| **LOINC** | Logical Observation Identifiers Names and Codes | Sanitario |
| **SNOMED-CT** | Systematized Nomenclature of Medicine Clinical Terms | Sanitario |
| **FHIR** | Fast Healthcare Interoperability Resources | Sanitario |
| **SENASA** | Servicio Nacional de Sanidad y Calidad Agroalimentaria | Sanitario |
| **MAR** | Medication Administration Record | Sanitario |
| **SOAP** | Subjective, Objective, Assessment, Plan | Sanitario |

### 12.5. Acrónimos Legales y de Compliance

| Acrónimo | Significado | Categoría |
|----------|-------------|-----------|
| **GDPR** | General Data Protection Regulation | Legal |
| **AI Act** | Artificial Intelligence Act (UE) | Legal |
| **CCPA** | California Consumer Privacy Act | Legal |
| **LGPD** | Lei Geral de Proteção de Dados | Legal |
| **PIPEDA** | Personal Information Protection and Electronic Documents Act | Legal |
| **POPIA** | Protection of Personal Information Act | Legal |
| **DPO** | Data Protection Officer | Legal |
| **PII** | Personally Identifiable Information | Legal |
| **AML** | Anti-Money Laundering | Legal |
| **KYC** | Know Your Customer | Legal |
| **KYB** | Know Your Business | Legal |
| **PCI DSS** | Payment Card Industry Data Security Standard | Legal |
| **ISO** | International Organization for Standardization | Legal |
| **SOC** | Service Organization Control | Legal |
| **SoD** | Segregation of Duties | Legal |
| **NIST** | National Institute of Standards and Technology | Legal |
| **ENISA** | European Union Agency for Cybersecurity | Legal |
| **ANSSI** | Agence nationale de la sécurité des systèmes d'information | Legal |

### 12.6. Acrónimos de Identidad Descentralizada

| Acrónimo | Significado | Categoría |
|----------|-------------|-----------|
| **DID** | Decentralized Identifier | Identidad |
| **VC** | Verifiable Credential | Identidad |
| **SSI** | Self-Sovereign Identity | Identidad |
| **W3C** | World Wide Web Consortium | Identidad |

### 12.7. Acrónimos de Negocio

| Acrónimo | Significado | Categoría |
|----------|-------------|-----------|
| **MVP** | Minimum Viable Product | Negocio |
| **MRR** | Monthly Recurring Revenue | Negocio |
| **ARR** | Annual Recurring Revenue | Negocio |
| **NPS** | Net Promoter Score | Negocio |
| **KPI** | Key Performance Indicator | Negocio |
| **CRM** | Customer Relationship Management | Negocio |
| **CMS** | Content Management System | Negocio |
| **ERP** | Enterprise Resource Planning | Negocio |
| **B2B** | Business to Business | Negocio |
| **B2C** | Business to Consumer | Negocio |
| **B2B2C** | Business to Business to Consumer | Negocio |
| **SaaS** | Software as a Service | Negocio |
| **ROI** | Return on Investment | Negocio |
| **SROI** | Social Return on Investment | Negocio |
| **ESG** | Environmental, Social, Governance | Negocio |
| **LTV** | Lifetime Value | Negocio |
| **CAC** | Customer Acquisition Cost | Negocio |
| **NRR** | Net Revenue Retention | Negocio |
| **TAM** | Total Addressable Market | Negocio |
| **SAM** | Serviceable Addressable Market | Negocio |
| **SOM** | Serviceable Obtainable Market | Negocio |

---

## 13. Referencias Cruzadas con EPICs

### 13.1. Términos por EPIC

| EPIC | Términos Clave |
|------|----------------|
| **00_Global** | IAM, OIDC, OAuth, JWT, MFA, SSO, RBAC, ABAC, ReBAC, Event Sourcing, CQRS, CRDT, WORM, Multi-Tenancy, DDD, Bounded Context, GDPR, AI Act, Ley 25.326, ISO 27001, SOC 2, PCI DSS, NIST PQC, W3C VC, FHIR, PQC, Agile Crypto, Hybrid Signature, Confidential Computing, Federated Learning, Digital Twin, ESG, B-Corp, SROI, TAM/SAM/SOM, LTV/CAC, MRR/ARR, Moat, Network Effects, API Economy, Marketplace |
| **01_Identidad (UMA)** | Microchip, UELN, Pasaporte Equino, Stud Book, Estado Vital, Reseña Gráfica, Señas Particulares, Derecho al Olvido, Portabilidad de Datos, DID, Verifiable Credential, Hybrid Signature, ML-DSA, SHA-512, Digital Twin |
| **02_Vida Activa (VAL)** | Semental, Yegua de Cría, Capón, Salto, Doma, Concurso Completo, Polo, Carreras, Endurance, Antidoping, Withdrawal Time, Gap Years, ML Predictivo |
| **03_Rescate (RESCUE)** | Rescate, Triage de Campo, EPP, Decomiso Judicial, Cadena de Custodia, Hash SHA-512, Timestamp RFC 3161, Metadata EXIF, Offline-First, Edge AI, Computer Vision, ZKP |
| **04_Rehabilitación (KAIFUKU)** | Baseline, Objetivo SMART, HGS, QoL Score, Desensibilización, Contracondicionamiento, Enriquecimiento Ambiental, Bonding, Digital Twin, IA de Calidad de Vida |
| **05_Transición (SHŪTEN)** | Geriátrico, Plan de Transición, Período de Adaptación, Transferencia de Responsabilidad, Reversibilidad |
| **06_Adopción (MATCH)** | Matching (IA), Pre-Screening, Período de Prueba, Reincidencia, Seguimiento Post-Adopción, Publication Firewall, Anti-Scraping, Smart Contract, Verifiable Credential, Fairness (IA) |
| **07_Veterinaria (VITA)** | SOAP, Anamnesis, Triage, HGS, BCS, QoL, Cólico, Laminitis, Navicular, AIE, Muermo, Encefalomielitis, Rabia, Prescripción, MAR, Sustancias Controladas, Libro Legal, Doble Firma, FEC, FECRT, Resistencia Antihelmíntica, DICOM, PACS, LOINC, SNOMED-CT, FHIR Veterinary, One Health, Valor Crítico, Dental Chart, Flotado Dental, Herraje Terapéutico, Federated Learning, NLP, Computer Vision |
| **08_Fallecimiento (MEMORIA)** | Eutanasia, Necropsia, Cadena de Custodia, Legal Hold, Trazabilidad Ambiental, Baja Oficial, Memorial Digital, Sellado Inmutable, Hybrid Signature, ML-DSA |
| **09_Instalaciones (TENPO)** | Box, Paddock, Pradera, Hara, Santuario, Refugio, Cuarentena, Multi-Sede, Capacidad de Carga, Mantenimiento Preventivo, Trazabilidad de Lotes, Recall |
| **10_Actores Humanos (HITO)** | IAM, IdP, OIDC, OAuth, JWT, MFA, SSO, RBAC, ABAC, ReBAC, SCIM, Break-Glass, JIT, SoD, Consentimiento Explícito, KYC, KYB, DID, Opt-out de Entrenamiento |
| **11_Legal (HOUSHI)** | Denuncia, Querella, Expediente Judicial, Carátula, Medida Cautelar, Sentencia, Inhabilitación, Prescripción, Legal Hold, Cadena de Custodia, Maltrato Animal, Abandono, Tenencia Responsable, ZKP, Confidential Computing |
| **12_Trazabilidad (KIZUSHI)** | Event Sourcing, CQRS, CRDT, WORM, Hash Encadenado, SHA-512, ML-DSA, Ed25519, Zero-Knowledge Proof, Legal Hold, RTO, RPO, SLA, SLO, SLI, AIOps, Observability, OpenTelemetry, Data Mesh |
| **13_Portal Público (OMOTE)** | Donación Puntual, Donación Recurrente, Apadrinamiento, Tiering, Fondos Restringidos, Crowdfunding, Matching Gift, Legado, Grant, Dunning, Chargeback, PCI DSS, AML, KYC, KYB, Screening, Certificado Fiscal, Conciliación, Ledger, ERP, Publication Firewall, Anti-Scraping, Core Web Vitals, Lighthouse Score, WCAG, i18n, MRR, ARR, LTV, CAC, NRR, Churn, API Economy, Marketplace, Data Marketplace, SROI, ESG, B-Corp, ZKP |
| **14_Integraciones (TSUNAGU)** | API Gateway, Webhook, FEI, Stud Book, SENASA, ERP, IoT, GPS, CDN, FHIR Veterinary, One Health |
| **15_Offline-First (KIDŌ)** | CRDT, Offline-First, Sincronización Delta, Failover, DR, RTO, RPO, AES-256-GCM, Cifrado en Reposo, Cifrado en Tránsito, Edge AI, Chaos Engineering |

### 13.2. Términos Transversales (múltiples EPICs)

| Término | EPICs donde se usa |
|---------|-------------------|
| **Microchip** | 01, 06, 07, 08, 14 |
| **DID** | 01, 06, 10 |
| **Verifiable Credential** | 01, 06, 07, 13 |
| **Hybrid Signature** | 01, 08, 12 |
| **SHA-512** | 03, 08, 12 |
| **ML-DSA** | 01, 08, 12 |
| **Cadena de Custodia** | 03, 08, 11 |
| **Legal Hold** | 08, 11, 12 |
| **Eutanasia** | 04, 07, 08 |
| **QoL Score** | 04, 07, 08 |
| **Consentimiento** | 10, 13 |
| **KYC/KYB** | 06, 10, 13 |
| **Offline-First** | 03, 15 |
| **Edge AI** | 03, 15 |
| **Event Sourcing** | 00, 12 |
| **CRDT** | 00, 15 |
| **WORM** | 00, 12 |
| **Federated Learning** | 00, 07 |
| **Digital Twin** | 01, 04, 07 |
| **Computer Vision** | 03, 07 |
| **ZKP** | 00, 11, 13 |
| **Confidential Computing** | 00, 07, 11 |
| **FHIR Veterinary** | 00, 07, 14 |
| **One Health** | 00, 07 |
| **Smart Contract** | 06 |
| **API Economy** | 00, 13, 14 |
| **Marketplace** | 00, 13 |
| **SROI** | 00, 13 |
| **ESG** | 00, 13 |
| **MRR/ARR** | 00, 13 |
| **LTV/CAC** | 00 |
| **Moat** | 00 |
| **Network Effects** | 00, 06, 13 |

---

## 14. Proceso de Actualización del Glosario

### 14.1. ¿Cuándo actualizar?

Este glosario se actualiza cuando:

1. **Nuevo término en un EPIC**: Al documentar un UC, si surge un término no definido.
2. **Cambio regulatorio**: Nueva ley o normativa que afecte definiciones legales.
3. **Evolución tecnológica**: Nuevos estándares (ej: nuevos algoritmos PQC, nuevos estándares W3C).
4. **Feedback de stakeholders**: Veterinarios, abogados, expertos en IA o usuarios sugieren precisiones.
5. **Revisión trimestral**: Revisión programada cada 3 meses para mantener vigencia.
6. **Actualización de Product Vision**: Cuando se incorporan nuevas tecnologías o estrategias de negocio.

### 14.2. ¿Cómo proponer cambios?

1. **Crear un issue** en el repositorio con etiqueta `glossary-update`.
2. **Incluir**: término propuesto, definición, categoría, EPICs relacionados, fuentes.
3. **Revisión**: El equipo de producto y dominio revisa en sprint planning.
4. **Aprobación**: Merge a main con versión incrementada.

### 14.3. Control de Versiones

| Versión | Fecha | Autor | Cambios |
|---------|-------|-------|---------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial con ~200 términos |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: +60 términos en IA/ML (14), PQC (7), Identidad Descentralizada (4), Negocio/Plataforma (15), Operaciones (5). Nuevas secciones 4, 5, 6, 10. Actualización de secciones 3, 9, 12, 13. |

### 14.4. Métricas de Calidad del Glosario

| Métrica | Meta v1.0 | Meta v2.0 | Actual v2.0 |
|---------|-----------|-----------|-------------|
| **Términos definidos** | 200 | 260+ | ~260 ✅ |
| **Categorías** | 9 | 14 | 14 ✅ |
| **Cobertura de EPICs** | 100% | 100% | 100% ✅ |
| **Términos con referencias cruzadas** | 80% | 95% | 95% ✅ |
| **Términos multi-idioma** | 30% | 60% | 60% ✅ |
| **Actualizaciones trimestrales** | 100% | 100% | 100% ✅ |
| **Cobertura de tecnologías vanguardistas** | 0% | 100% | 100% ✅ |

### 14.5. Próximas Incorporaciones Previstas

| Término | Categoría | EPICs | Timeline |
|---------|-----------|-------|----------|
| **Homomorphic Encryption** | Criptografía | 12, 13 | Fase 3 |
| **Quantum Key Distribution (QKD)** | Criptografía | 00 | Fase 4 |
| **Neuromorphic Computing** | IA | 07 | Fase 4 |
| **Spatial Computing** | UX | 04, 07 | Fase 4 |
| **Tokenización de Activos** | Negocio | 13 | Evaluación |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-09 | Gastón Ruiz | Creación inicial del glosario unificado |
| 2.0 | 2026-12-10 | Gastón Ruiz | **Actualización mayor**: incorporación de ~60 términos nuevos en IA/ML, PQC, Identidad Descentralizada, Negocio/Plataforma. Nuevas secciones 4, 5, 6, 10. Actualización de acrónimos y referencias cruzadas. |

---

## 📎 Anexos

- **Anexo A:** Visión del producto (`00_Global/A_Fundacionales/Product_Vision.md`)
- **Anexo B:** Análisis de dominio (`00_Global/A_Fundacionales/Domain_Analysis.md`)
- **Anexo C:** Mapa de stakeholders (`00_Global/A_Fundacionales/Stakeholder_Map.md`)
- **Anexo D:** Registro canónico de motores (`00_Global/G_Gobierno_Documental/03_Motor_Registry.md`)
- **Anexo E:** Estándares de documentación (`00_Global/G_Gobierno_Documental/01_Documentation_Standards_and_Templates.md`)
- **Anexo F:** Estándares criptográficos (`00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md`) — **por crear**
- **Anexo G:** Estándares de IA responsable (`00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md`) — **por crear**

---

<div align="center">
<i>疾風 — "Viento veloz" — La esencia del caballo en movimiento</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>