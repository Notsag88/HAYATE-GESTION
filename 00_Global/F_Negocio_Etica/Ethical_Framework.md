# Ethical Framework — Marco Ético HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** F_Negocio_Etica  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Marco Ético — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Chief Ethics Officer, AI Ethics Board, DPOs, auditores de compliance y organismos reguladores  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios Éticos Fundamentales](#2-principios-éticos-fundamentales)
- [3. Ética en Inteligencia Artificial](#3-ética-en-inteligencia-artificial)
- [4. Ética en Datos y Privacidad](#4-ética-en-datos-y-privacidad)
- [5. Ética en Bienestar Animal](#5-ética-en-bienestar-animal)
- [6. Ética en Transparencia y Accountability](#6-ética-en-transparencia-y-accountability)
- [7. Gobernanza Ética](#7-gobernanza-ética)
- [8. Compliance Ético Regulatorio](#8-compliance-ético-regulatorio)
- [9. Métricas de Cumplimiento Ético](#9-métricas-de-cumplimiento-ético)
- [10. Casos de Uso Éticos](#10-casos-de-uso-éticos)
- [11. ADRs Éticos](#11-adrs-éticos)
- [12. Referencias Cruzadas](#12-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Este **Ethical Framework** define los principios éticos, gobernanza y procesos que guían todas las decisiones técnicas, de negocio y operativas en HAYATE. Es el documento maestro que garantiza que el sistema opere con los más altos estándares éticos en el tratamiento de equinos, datos personales, inteligencia artificial, transparencia y accountability.

### 1.2. Alcance

Este documento cubre:

- ✅ **Principios éticos fundamentales** que guían todas las decisiones
- ✅ **Ética en IA** con fairness, explainability, human oversight y bias mitigation
- ✅ **Ética en datos** con privacy by design, consent management y data minimization
- ✅ **Ética en bienestar animal** con QoL assessment, eutanasia ética y rescate responsable
- ✅ **Ética en transparencia** con ZKP, dashboards públicos y accountability verificable
- ✅ **Gobernanza ética** con AI Ethics Board, comités y procesos de revisión
- ✅ **Compliance regulatorio** con AI Act, GDPR, regulaciones de bienestar animal
- ✅ **Métricas de cumplimiento** ético con auditorías y reporting
- ✅ **Casos de uso éticos** con scenarios y decisiones documentadas
- ✅ **ADRs éticos** con justificación y consecuencias

### 1.3. Por qué un Ethical Framework en HAYATE

En un sistema que:
- **Toma decisiones sobre vida animal** (eutanasia, rescate, adopción)
- **Procesa datos sensibles** (historias clínicas, denuncias, identidades)
- **Usa IA para decisiones críticas** (matching, diagnóstico, QoL assessment)
- **Gestiona fondos de donantes** con expectativa de transparencia
- **Opera en múltiples jurisdicciones** con regulaciones diversas

...la ética no es opcional; es el **cimiento de la confianza** y la **licencia social para operar**.

### 1.4. Principios Rectores

1. **Bienestar Animal Primero**: Toda decisión prioriza el bienestar de los equinos sobre consideraciones económicas o técnicas.
2. **Privacy by Design**: La privacidad se integra desde la arquitectura, no como parche posterior.
3. **Transparency by Default**: La transparencia es el default; la opacidad requiere justificación explícita.
4. **Human Oversight in Critical Decisions**: La IA asiste, pero humanos deciden en situaciones críticas.
5. **Accountability with Traceability**: Toda decisión ética tiene trazabilidad y responsabilidad asignada.
6. **Inclusivity and Accessibility**: La tecnología debe ser accesible para todos, independientemente de recursos.
7. **Long-Term Thinking**: Decisiones que beneficien a futuras generaciones de equinos y humanos.
8. **Continuous Ethical Improvement**: La ética se mejora continuamente basada en feedback y learnings.

---

## 2. Principios Éticos Fundamentales

### 2.1. Los 10 Principios Éticos de HAYATE

| # | Principio | Descripción | Implementación Técnica | Métrica de Cumplimiento |
|---|-----------|-------------|----------------------|------------------------|
| **E1** | **Dignidad Animal** | Todo equino merece trato digno y respeto por su bienestar | QoL Score, protocolos de eutanasia ética, rescate responsable | % equinos con QoL > 7 |
| **E2** | **Privacy First** | Datos personales protegidos criptográficamente por diseño | PQC, ZKP, Confidential Computing, encryption at rest | # de breaches de privacidad |
| **E3** | **Transparency Verifiable** | Transparencia verificable criptográficamente, no solo declarativa | ZKP proofs, dashboard público, KIZUSHI WORM | % métricas verificables |
| **E4** | **Fairness in AI** | IA sin sesgos discriminatorios, auditada regularmente | Fairness audits, diverse training data, bias detection | Disparate impact < 5% |
| **E5** | **Human Oversight** | Humanos deciden en situaciones críticas; IA solo asiste | Approval workflows, human-in-the-loop, escalation protocols | % decisiones con supervisión humana |
| **E6** | **Accountability Traceable** | Toda decisión tiene trazabilidad y responsabilidad clara | Audit trails, PQC signatures, LTV, WORM storage | % decisiones con audit trail completo |
| **E7** | **Inclusivity Digital** | Tecnología accesible para santuarios pequeños y grandes | Freemium model, offline-first, multi-language, WCAG 2.1 AA | % santuarios pequeños con acceso |
| **E8** | **Data Minimization** | Solo recopilar datos estrictamente necesarios | Purpose limitation, retention policies, auto-deletion | % datos recopilados vs. necesarios |
| **E9** | **Consent Granular** | Consentimiento explícito, granular y revocable | Consent management, ZKP proofs, preference center | % usuarios con consentimiento granular |
| **E10** | **Long-Term Responsibility** | Decisiones que beneficien a futuras generaciones | PQC 20+ años, LTV, sustainable business model | Validez legal de documentos críticos |

### 2.2. Jerarquía de Principios Éticos

```plantuml
@startuml Ethical_Principles_Hierarchy
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Jerarquía de Principios Éticos — HAYATE (疾風)

rectangle "🔴 Nivel 1: Principios No Negociables" as Level1 {
    rectangle "Dignidad Animal (E1)" as E1
    rectangle "Privacy First (E2)" as E2
    rectangle "Human Oversight en decisiones críticas (E5)" as E5
}

rectangle "🟠 Nivel 2: Principios Fundamentales" as Level2 {
    rectangle "Transparency Verifiable (E3)" as E3
    rectangle "Fairness in AI (E4)" as E4
    rectangle "Accountability Traceable (E6)" as E6
}

rectangle "🟡 Nivel 3: Principios Operacionales" as Level3 {
    rectangle "Inclusivity Digital (E7)" as E7
    rectangle "Data Minimization (E8)" as E8
    rectangle "Consent Granular (E9)" as E9
    rectangle "Long-Term Responsibility (E10)" as E10
}

Level1 --> Level2 : "Habilita"
Level2 --> Level3 : "Guía"

note right of Level1
  **Violación = Stop the line**
  Cualquier violación de 
  Nivel 1 detiene operaciones
  hasta resolución
end note

note right of Level2
  **Violación = Escalación inmediata**
  Requiere revisión de 
  AI Ethics Board en 24h
end note

note right of Level3
  **Violación = Mejora continua**
  Se documenta y mejora
  en próximo sprint
end note

@enduml
```

### 2.3. Conflictos entre Principios Éticos

| Conflicto | Principios en Tensión | Resolución | Ejemplo |
|-----------|----------------------|------------|---------|
| **Transparencia vs. Privacidad** | E3 vs. E2 | ZKP permite verificar sin revelar | Dashboard de impacto con ZKP |
| **IA Efficiency vs. Human Oversight** | E4 vs. E5 | IA asiste, humano decide en crítico | QoL assessment: IA propone, veterinario decide |
| **Data Collection vs. Minimization** | E8 vs. E1 | Solo datos necesarios para bienestar | No recopilar datos de adoptantes no relevantes |
| **Innovation vs. Long-Term Responsibility** | E10 vs. Desarrollo | PQC desde día 1, no migrar después | Firmas híbridas Ed25519 + ML-DSA |
| **Business Growth vs. Inclusivity** | E7 vs. Revenue | Freemium para santuarios pequeños | Tier gratuito con features básicas |

---

## 3. Ética en Inteligencia Artificial

### 3.1. AI Ethics Principles

| Principio | Descripción | Implementación en HAYATE | Verificación |
|-----------|-------------|-------------------------|--------------|
| **Fairness** | IA sin sesgos discriminatorios | Training data diversa, fairness audits trimestrales | Disparate impact analysis |
| **Transparency** | Decisiones de IA explicables | XAI (Explainable AI), model cards, decision logs | Explicabilidad > 90% |
| **Accountability** | Responsabilidad clara en decisiones de IA | Human-in-the-loop, audit trails, PQC signatures | 100% decisiones críticas con supervisión humana |
| **Privacy** | IA que respeta privacidad de datos | Federated Learning, differential privacy, ZKP | No datos personales en training sin consentimiento |
| **Safety** | IA segura y robusta | Adversarial testing, monitoring, fallback humano | 0 incidentes de seguridad por IA |
| **Human Oversight** | Humanos controlan decisiones críticas | Approval workflows, escalation protocols, veto power | 100% decisiones críticas con humano |

### 3.2. AI Use Cases con Clasificación de Riesgo

| Use Case | Nivel de Riesgo | Supervisión Humana | Fairness Audit | Explicabilidad | Aprobación Requerida |
|----------|----------------|-------------------|----------------|----------------|---------------------|
| **Detección de lesiones (CV)** | Medio | No (solo asistencia) | Trimestral | SHAP values | AI Ethics Board |
| **Matching adoptante-equino** | Alto | Sí (coordinador aprueba) | Semestral | Feature importance | AI Ethics Board + Legal |
| **QoL assessment para eutanasia** | Crítico | Sí (veterinario + tutor) | Trimestral | Full explanation | AI Ethics Board + Legal + Tutor |
| **Detección de fraude en donaciones** | Medio | Sí (analista revisa) | Anual | Decision tree | AI Ethics Board |
| **Predicción de enfermedades** | Alto | Sí (veterinario valida) | Trimestral | Model cards | AI Ethics Board + Veterinario |
| **Optimización de rutas de rescate** | Bajo | No (solo sugerencia) | Anual | Route explanation | Product Owner |
| **Clasificación de denuncias** | Alto | Sí (coordinador valida) | Semestral | Feature importance | AI Ethics Board + Legal |

### 3.3. Bias Mitigation Strategy

**Fuentes de Bias Identificadas:**

| Tipo de Bias | Descripción | Mitigación | Monitoreo |
|--------------|-------------|------------|-----------|
| **Historical Bias** | Datos históricos reflejan desigualdades | Data augmentation, diverse sampling | Quarterly bias audit |
| **Representation Bias** | Grupos subrepresentados en training data | Oversampling, synthetic data | Demographic parity analysis |
| **Measurement Bias** | Features miden de forma desigual | Feature validation, multiple metrics | Feature importance analysis |
| **Evaluation Bias** | Métricas de evaluación sesgadas | Multiple fairness metrics | Disparate impact, equal opportunity |
| **Deployment Bias** | Modelo performa diferente en producción | A/B testing, continuous monitoring | Performance by demographic |

**Fairness Metrics:**

```python
# fairness_metrics.py
from aif360.metrics import BinaryLabelDatasetMetric, ClassificationMetric
from aif360.datasets import BinaryLabelDataset

def calculate_fairness_metrics(model, dataset, protected_attribute):
    """
    Calcula métricas de fairness para modelo de IA.
    
    Args:
        model: Modelo de ML entrenado
        dataset: Dataset con predictions
        protected_attribute: Atributo protegido (raza, género, etc.)
    
    Returns:
        Dict con métricas de fairness
    """
    # Disparate Impact
    disparate_impact = (
        dataset.dataset[dataset.dataset[protected_attribute] == 1]['prediction'].mean() /
        dataset.dataset[dataset.dataset[protected_attribute] == 0]['prediction'].mean()
    )
    
    # Equal Opportunity Difference
    equal_opportunity = (
        dataset.dataset[
            (dataset.dataset[protected_attribute] == 1) & 
            (dataset.dataset['actual'] == 1)
        ]['prediction'].mean() -
        dataset.dataset[
            (dataset.dataset[protected_attribute] == 0) & 
            (dataset.dataset['actual'] == 1)
        ]['prediction'].mean()
    )
    
    # Statistical Parity Difference
    statistical_parity = (
        dataset.dataset[dataset.dataset[protected_attribute] == 1]['prediction'].mean() -
        dataset.dataset[dataset.dataset[protected_attribute] == 0]['prediction'].mean()
    )
    
    return {
        'disparate_impact': disparate_impact,
        'equal_opportunity_difference': equal_opportunity,
        'statistical_parity_difference': statistical_parity,
        'fair': (
            0.8 <= disparate_impact <= 1.25 and
            abs(equal_opportunity) < 0.1 and
            abs(statistical_parity) < 0.1
        )
    }

# Usage
metrics = calculate_fairness_metrics(model, dataset, 'protected_attribute')
print(f"Disparate Impact: {metrics['disparate_impact']:.3f}")
print(f"Equal Opportunity: {metrics['equal_opportunity_difference']:.3f}")
print(f"Statistical Parity: {metrics['statistical_parity_difference']:.3f}")
print(f"Model is fair: {metrics['fair']}")
```

### 3.4. Explainable AI (XAI) Implementation

**Model Cards para cada modelo de IA:**

```markdown
# Model Card: QoL Assessment Model

## Model Details
- **Model Type**: Random Forest Classifier
- **Version**: 2.1.0
- **Training Date**: 2026-11-15
- **Training Data**: 50,000 equine health records (anonymized)
- **Accuracy**: 92% (F1-score)
- **Fairness**: Disparate impact = 0.95 (fair)

## Intended Use
- **Primary Use**: Assist veterinarians in quality of life assessment
- **Secondary Use**: Identify equinos that may need palliative care
- **Out-of-Scope Use**: Automated euthanasia decisions (requires human approval)

## Performance Metrics
- **Overall Accuracy**: 92%
- **Precision**: 89%
- **Recall**: 94%
- **F1-Score**: 91.5%
- **Fairness**: Disparate impact = 0.95 (within acceptable range 0.8-1.25)

## Training Data
- **Source**: Veterinary clinics across Argentina, Uruguay, Chile
- **Size**: 50,000 records
- **Demographics**: 
  - Age: 0-30 years (mean: 12 years)
  - Breed: 50+ breeds represented
  - Health conditions: 100+ conditions
- **Bias Mitigation**: Oversampling of underrepresented breeds

## Limitations
- Model may be less accurate for rare breeds (< 100 samples)
- Requires veterinary validation for critical decisions
- Not validated for equinos under 1 year of age

## Ethical Considerations
- **Human Oversight**: Veterinarian must validate all predictions
- **Privacy**: Training data anonymized with differential privacy
- **Accountability**: All predictions logged with PQC signatures
- **Transparency**: SHAP values provided for each prediction
```

**SHAP Values para Explicabilidad:**

```typescript
// xai-explanation.ts
import * as shap from 'shap';

async function explainQoLPrediction(equinoId: string, prediction: number): Promise<Explanation> {
  // Load model and explainer
  const model = await loadModel('qol-assessment-v2.1.0');
  const explainer = new shap.TreeExplainer(model);
  
  // Get equino features
  const features = await getEquinoFeatures(equinoId);
  
  // Calculate SHAP values
  const shapValues = explainer.shapValues(features);
  
  // Get top 5 features contributing to prediction
  const topFeatures = shapValues
    .map((value, index) => ({ feature: features[index].name, value }))
    .sort((a, b) => Math.abs(b.value) - Math.abs(a.value))
    .slice(0, 5);
  
  return {
    prediction,
    explanation: `QoL Score: ${prediction}/10`,
    topFactors: topFeatures.map(f => ({
      factor: f.feature,
      impact: f.value > 0 ? 'positive' : 'negative',
      magnitude: Math.abs(f.value)
    })),
    confidence: model.predictProbability(features),
    recommendation: generateRecommendation(prediction, topFeatures),
    humanReviewRequired: prediction < 4 || prediction > 8
  };
}

// Usage
const explanation = await explainQoLPrediction('equino-123', 3.2);
console.log(explanation);
// Output:
// {
//   prediction: 3.2,
//   explanation: "QoL Score: 3.2/10",
//   topFactors: [
//     { factor: "pain_level", impact: "negative", magnitude: 0.45 },
//     { factor: "mobility", impact: "negative", magnitude: 0.38 },
//     { factor: "appetite", impact: "negative", magnitude: 0.32 },
//     { factor: "age", impact: "negative", magnitude: 0.28 },
//     { factor: "social_interaction", impact: "positive", magnitude: 0.15 }
//   ],
//   confidence: 0.89,
//   recommendation: "Consider palliative care consultation",
//   humanReviewRequired: true
// }
```

---

## 4. Ética en Datos y Privacidad

### 4.1. Data Ethics Principles

| Principio | Descripción | Implementación | Verificación |
|-----------|-------------|----------------|--------------|
| **Consent Granular** | Consentimiento específico por propósito | Preference center, ZKP proofs, versioning | % usuarios con consentimiento granular |
| **Purpose Limitation** | Datos usados solo para fines declarados | Data classification, access controls, audit trails | # de usos no autorizados |
| **Data Minimization** | Solo datos estrictamente necesarios | Field-level encryption, auto-deletion, retention policies | % datos recopilados vs. necesarios |
| **Privacy by Design** | Privacidad integrada desde arquitectura | PQC, ZKP, Confidential Computing, TEE | # de privacy-by-design reviews |
| **Right to be Forgotten** | Eliminación de datos personales | Crypto-shredding, anonymization, deletion workflows | Tiempo promedio de eliminación |
| **Data Portability** | Exportación de datos en formatos estándar | JSON, FHIR, CSV exports, API access | # de portability requests cumplidos |
| **Transparency in Processing** | Usuarios saben cómo se usan sus datos | Privacy policies, dashboards, notifications | % usuarios que entienden processing |

### 4.2. Data Classification and Handling

| Classification | Examples | Encryption | Access Control | Retention | Deletion |
|----------------|----------|------------|----------------|-----------|----------|
| **Critical** | Denunciante identity, PQC keys, legal documents | PQC + TEE + ZKP | Need-to-know + MFA | Permanent | Crypto-shredding |
| **High** | Medical records, financial data, PII | AES-256-GCM + PQC | Role-based + ABAC | 20 years | Anonymization |
| **Medium** | Equino profiles, adoption records, donations | AES-256-GCM | Role-based | 10 years | Deletion |
| **Low** | Public profiles, statistics, educational content | TLS in transit | Public | 5 years | Deletion |

### 4.3. Consent Management Framework

**Consent Lifecycle:**

```plantuml
@startuml Consent_Lifecycle
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Consent Lifecycle — HAYATE (疾風)

[*] --> Requested : "Consentimiento solicitado\n(explicación clara)"

Requested --> Granted : "Usuario otorga\nconsentimiento"
Requested --> Denied : "Usuario rechaza\nconsentimiento"

Granted --> Active : "Consentimiento activo\n(ZKP proof generado)"
Denied --> [*] : "No se procesan datos\n(alternativas ofrecidas)"

Active --> Review : "Revisión periódica\n(cada 12 meses)"

Review --> Renewed : "Usuario renueva\nconsentimiento"
Review --> Revoked : "Usuario revoca\nconsentimiento"

Renewed --> Active : "Consentimiento renovado\n(nuevo ZKP proof)"
Revoked --> [*] : "Datos eliminados\n(crypto-shredding)"

note right of Granted
  **ZKP Proof generado:**
  - Usuario prueba consentimiento
  - Sin revelar datos personales
  - Verificable criptográficamente
end note

note right of Revoked
  **Crypto-shredding:**
  - Claves de cifrado destruidas
  - Datos se vuelven ilegibles
  - Audit trail en KIZUSHI
end note

@enduml
```

**Consent Record Structure:**

```typescript
interface ConsentRecord {
  consentId: string; // UUID
  userId: string; // UUID
  purpose: ConsentPurpose; // 'marketing' | 'research' | 'analytics' | 'third_party'
  granted: boolean;
  grantedAt: Date;
  expiresAt: Date; // 12 months from grantedAt
  version: string; // Consent document version
  zkpProof: string; // Zero-Knowledge Proof of consent
  pqcSignature: {
    classical: string; // Ed25519
    postQuantum: string; // ML-DSA
    timestamp: string; // RFC 3161
    ltvArchiveRef: string; // LTV archive reference
  };
  dataProcessingDetails: {
    dataTypes: string[]; // ['email', 'phone', 'location']
    processingActivities: string[]; // ['send_notifications', 'analytics']
    thirdParties: string[]; // ['none'] or list of third parties
    retentionPeriod: string; // '12 months' | 'until_revoked'
  };
  withdrawalMethod: 'api' | 'portal' | 'email' | 'phone';
  withdrawnAt?: Date;
  withdrawalReason?: string;
}

// Consent verification with ZKP
async function verifyConsent(consentId: string, purpose: ConsentPurpose): Promise<boolean> {
  const consent = await consentRepository.findById(consentId);
  
  if (!consent || !consent.granted) {
    return false;
  }
  
  if (consent.expiresAt < new Date()) {
    return false; // Consent expired
  }
  
  if (consent.purpose !== purpose) {
    return false; // Purpose mismatch
  }
  
  // Verify ZKP proof
  const zkpValid = await verifyZKPProof(consent.zkpProof, {
    userId: consent.userId,
    purpose: consent.purpose,
    grantedAt: consent.grantedAt
  });
  
  // Verify PQC signature
  const pqcValid = await verifyPQCSignature(consent.pqcSignature);
  
  return zkpValid && pqcValid;
}
```

### 4.4. Privacy-Enhancing Technologies (PETs)

| PET | Use Case in HAYATE | Implementation | Privacy Guarantee |
|-----|-------------------|----------------|-------------------|
| **Zero-Knowledge Proofs (ZKP)** | Verify consent without revealing identity | zk-STARKs, Circom, StarkWare | Identity never revealed |
| **Confidential Computing** | Process sensitive data in secure enclaves | AWS Nitro, Intel TDX | Data encrypted in use |
| **Federated Learning** | Train ML models without sharing data | TensorFlow Federated, PySyft | Data stays local |
| **Differential Privacy** | Add noise to protect individual privacy | Google DP Library, OpenDP | Mathematical privacy guarantee |
| **Homomorphic Encryption** | Compute on encrypted data | Microsoft SEAL, IBM HElib | Data never decrypted |
| **Secure Multi-Party Computation** | Joint computation without sharing inputs | MP-SPDZ, SCALE-MAMBA | Inputs never revealed |
| **Crypto-Shredding** | Delete data by destroying encryption keys | TEE key management | Data becomes unreadable |

---

## 5. Ética en Bienestar Animal

### 5.1. Animal Welfare Principles

| Principio | Descripción | Implementación en HAYATE | Verificación |
|-----------|-------------|-------------------------|--------------|
| **Five Freedoms** | Libertad de hambre, sed, discomfort, pain, fear, y libertad para expresar comportamiento normal | QoL Score, HGS, Digital Twin monitoring | % equinos con QoL > 7 |
| **Respect for Life** | Vida animal respetada y protegida | Rescue protocols, anti-cruelty measures, legal action | # rescates exitosos |
| **Pain Minimization** | Dolor minimizado en todas las intervenciones | HGS monitoring, analgesia protocols, euthanasia ethics | % equinos con HGS < 4 |
| **Dignified End of Life** | Eutanasia ética cuando QoL es irreversiblemente bajo | QoL assessment, consent protocols, memorial | # eutanasias éticas |
| **Responsible Adoption** | Adopciones que garantizan bienestar a largo plazo | Matching algorithm, follow-up, return protocols | % adopciones exitosas |
| **Transparency in Welfare** | Bienestar animal verificable y transparente | Public dashboards, ZKP proofs, third-party audits | # audits completados |

### 5.2. Quality of Life (QoL) Assessment Framework

**QoL Score Components:**

```typescript
interface QoLAssessment {
  equinoId: string;
  assessmentDate: Date;
  overallScore: number; // 0-10
  
  components: {
    pain: {
      score: number; // 0-2 (HGS)
      method: 'manual' | 'computer_vision' | 'hybrid';
      lastAssessment: Date;
    };
    mobility: {
      score: number; // 0-2
      method: 'manual' | 'wearable' | 'hybrid';
      lastAssessment: Date;
    };
    appetite: {
      score: number; // 0-2
      method: 'manual' | 'automated' | 'hybrid';
      lastAssessment: Date;
    };
    hydration: {
      score: number; // 0-2
      method: 'manual' | 'automated' | 'hybrid';
      lastAssessment: Date;
    };
    socialInteraction: {
      score: number; // 0-2
      method: 'manual' | 'observation' | 'hybrid';
      lastAssessment: Date;
    };
  };
  
  aiPrediction?: {
    score: number;
    confidence: number; // 0-1
    modelVersion: string;
    explanation: string[]; // SHAP values
  };
  
  veterinarianAssessment: {
    score: number;
    comments: string;
    signature: PQCSignature;
    date: Date;
  };
  
  recommendation: 'continue_care' | 'palliative_care' | 'euthanasia_consideration';
  humanReviewRequired: boolean;
}

// QoL calculation with AI assistance
async function calculateQoL(equinoId: string): Promise<QoLAssessment> {
  // Get manual assessments
  const painScore = await getHGSScore(equinoId);
  const mobilityScore = await getMobilityScore(equinoId);
  const appetiteScore = await getAppetiteScore(equinoId);
  const hydrationScore = await getHydrationScore(equinoId);
  const socialScore = await getSocialInteractionScore(equinoId);
  
  // Calculate overall score
  const overallScore = (painScore + mobilityScore + appetiteScore + hydrationScore + socialScore) / 5;
  
  // Get AI prediction
  const aiPrediction = await aiModel.predictQoL(equinoId);
  
  // Determine recommendation
  let recommendation: 'continue_care' | 'palliative_care' | 'euthanasia_consideration';
  if (overallScore >= 7) {
    recommendation = 'continue_care';
  } else if (overallScore >= 4) {
    recommendation = 'palliative_care';
  } else {
    recommendation = 'euthanasia_consideration';
  }
  
  return {
    equinoId,
    assessmentDate: new Date(),
    overallScore,
    components: {
      pain: { score: painScore, method: 'hybrid', lastAssessment: new Date() },
      mobility: { score: mobilityScore, method: 'hybrid', lastAssessment: new Date() },
      appetite: { score: appetiteScore, method: 'hybrid', lastAssessment: new Date() },
      hydration: { score: hydrationScore, method: 'hybrid', lastAssessment: new Date() },
      socialInteraction: { score: socialScore, method: 'hybrid', lastAssessment: new Date() }
    },
    aiPrediction,
    veterinarianAssessment: {
      score: overallScore,
      comments: 'AI-assisted assessment, requires veterinarian validation',
      signature: await signWithPQC(overallScore.toString()),
      date: new Date()
    },
    recommendation,
    humanReviewRequired: overallScore < 4
  };
}
```

### 5.3. Ethical Euthanasia Protocol

**Decision Framework:**

```plantuml
@startuml Euthanasia_Decision_Framework
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Ethical Euthanasia Decision Framework — HAYATE (疾風)

start

:QoL Assessment\n(score < 4);

:AI Prediction\n(confidence > 80%);
note right
  **AI solo asiste:**
  - Proporciona predicción
  - Explica factores
  - No decide
end note

:Veterinarian Evaluation\n(independent assessment);

if (¿Veterinario confirma\nQoL < 4?) then (Sí)
    :Tutor/Owner Consultation\n(explanation of situation);
    note right
      **Consentimiento informado:**
      - Explicación clara
      - Alternativas presentadas
      - ZKP proof de consentimiento
      - PQC signature
    end note
    
    if (¿Tutor consiente\neutanasia?) then (Sí)
        :Ethical Review\n(AI Ethics Board if complex);
        
        :Legal Documentation\n(PQC signatures, LTV);
        note right
          **Documentación legal:**
          - Firma híbrida PQC
          - LTV 20+ años
          - WORM storage
          - Audit trail completo
        end note
        
        :Euthanasia Procedure\n(veterinarian + witness);
        
        :Post-Procedure Care\n(memorial, notification);
        
        stop
    else (No)
        :Alternative Options\n(palliative care, sanctuary);
        stop
    endif
else (No)
    :Continue Care\n(reassess in 7 days);
    stop
endif

@enduml
```

**Euthanasia Decision Criteria:**

| Criterio | Threshold | Acción |
|----------|-----------|--------|
| **QoL Score** | < 4 por > 7 días | Considerar eutanasia |
| **Pain Level (HGS)** | > 8 por > 3 días | Palliative care |
| **Mobility** | Immobile por > 14 días | Considerar eutanasia |
| **Appetite** | < 20% normal intake por > 7 días | Palliative care |
| **Prognosis** | Terminal con < 30 días | Considerar eutanasia |
| **Treatment Response** | No improvement after 30 days | Reassess QoL |

---

## 6. Ética en Transparencia y Accountability

### 6.1. Transparency Framework

| Nivel de Transparencia | Datos Públicos | Datos con ZKP | Datos Privados | Ejemplo |
|------------------------|----------------|---------------|----------------|---------|
| **Completa** | Métricas de impacto, estadísticas | — | — | Dashboard público |
| **Verificable** | — | Proof de uso de fondos, consentimientos | — | ZKP transparency |
| **Controlada** | — | — | Historias clínicas, denuncias | Confidential Computing |
| **Anónima** | Datos agregados | — | Datos individuales | Research datasets |

### 6.2. Accountability Mechanisms

| Mechanism | Descripción | Implementación | Frecuencia |
|-----------|-------------|----------------|------------|
| **Audit Trails** | Registro inmutable de todas las acciones | KIZUSHI WORM + PQC signatures | Continuo |
| **Ethical Reviews** | Revisión de decisiones éticas complejas | AI Ethics Board | Trimestral |
| **Impact Reports** | Reportes de impacto social y ambiental | Dashboard público + ZKP | Anual |
| **Stakeholder Feedback** | Feedback de usuarios y stakeholders | Surveys, interviews, complaints | Trimestral |
| **Third-Party Audits** | Auditorías externas de ética y compliance | Independent auditors | Anual |
| **Incident Response** | Respuesta a incidentes éticos | Incident response plan | Según incidente |
| **Whistleblower Protection** | Protección de denunciantes | ZKP anonymity, legal protection | Continuo |

### 6.3. Public Transparency Dashboard

**Métricas Públicas:**

```typescript
interface PublicTransparencyMetrics {
  // Impact Metrics
  equinosRescatados: number;
  adopcionesExitosas: number;
  reincidenciaRate: number; // %
  qoLScorePromedio: number; // 0-10
  
  // Financial Transparency
  fondosRecaudados: number; // USD
  fondosEjecutados: number; // USD
  porcentajeRescate: number; // % (target: > 80%)
  porcentajeAdministracion: number; // % (target: < 15%)
  
  // Operational Metrics
  santuariosActivos: number;
  equinosGestionados: number;
  voluntariosActivos: number;
  veterinariosRegistrados: number;
  
  // Ethical Compliance
  privacyBreaches: number; // target: 0
  ethicalIncidents: number; // target: 0
  fairnessAuditsCompleted: number;
  humanOversightCompliance: number; // % (target: 100%)
  
  // Verification
  zkpProofs: {
    fundsUsage: string; // ZKP proof of fund usage
    consentRecords: string; // ZKP proof of consent
    impactMetrics: string; // ZKP proof of impact
  };
  
  // Timestamp
  lastUpdated: Date;
  verificationSignature: PQCSignature;
}

// Dashboard API endpoint
@Get('/transparency/metrics')
async function getTransparencyMetrics(): Promise<PublicTransparencyMetrics> {
  const metrics = await calculateMetrics();
  
  // Generate ZKP proofs
  const fundsUsageProof = await generateZKP('funds_usage', {
    totalFunds: metrics.fondosRecaudados,
    rescueFunds: metrics.fondosEjecutados * 0.85,
    adminFunds: metrics.fondosEjecutados * 0.15
  });
  
  const consentProof = await generateZKP('consent_records', {
    totalUsers: 100000,
    consentedUsers: 95000,
    consentRate: 0.95
  });
  
  const impactProof = await generateZKP('impact_metrics', {
    equinosRescatados: metrics.equinosRescatados,
    adopcionesExitosas: metrics.adopcionesExitosas,
    qoLScorePromedio: metrics.qoLScorePromedio
  });
  
  // Sign with PQC
  const signature = await signWithPQC(JSON.stringify(metrics));
  
  return {
    ...metrics,
    zkpProofs: {
      fundsUsage: fundsUsageProof,
      consentRecords: consentProof,
      impactMetrics: impactProof
    },
    lastUpdated: new Date(),
    verificationSignature: signature
  };
}
```

---

## 7. Gobernanza Ética

### 7.1. AI Ethics Board

**Composición:**

| Rol | Responsabilidades | Cantidad | Mandato |
|-----|-------------------|----------|---------|
| **Chief Ethics Officer** | Liderazgo ético, reportes al Board | 1 | 2 años (renovable) |
| **AI Ethics Experts** | Revisión de modelos de IA, fairness audits | 3 | 2 años (renovable) |
| **Veterinary Ethics** | Ética en bienestar animal, eutanasia | 2 | 2 años (renovable) |
| **Legal Counsel** | Compliance regulatorio, liability | 1 | 2 años (renovable) |
| **Stakeholder Representatives** | Voces de santuarios, adoptantes, donantes | 3 | 1 año (renovable) |
| **Independent Chair** | Facilitación neutral, decisión final | 1 | 2 años (renovable) |

**Responsabilidades del AI Ethics Board:**

1. **Revisar modelos de IA** antes de deployment en producción
2. **Auditar fairness** de algoritmos trimestralmente
3. **Aprobar use cases** de IA de alto riesgo
4. **Investigar incidentes** éticos relacionados con IA
5. **Recomendar mejoras** en prácticas éticas
6. **Reportar al Board** de Directors trimestralmente
7. **Mantener registro** de decisiones éticas (PQC + LTV)

### 7.2. Ethical Review Process

```plantuml
@startuml Ethical_Review_Process
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Ethical Review Process — HAYATE (疾風)

start

:New feature/use case\nproposed;

:Ethical Impact Assessment\n(EIA) completed;

if (¿EIA identifica\nriesgos éticos?) then (Sí)
    :Submit to AI Ethics Board;
    :AI Ethics Board:\nReview EIA;
    :AI Ethics Board:\nStakeholder consultation;
    :AI Ethics Board:\nRisk-benefit analysis;
    
    if (¿Board aprueba\ncon condiciones?) then (Sí)
        :Implement with conditions;
        :Monitor compliance;
        :Quarterly review;
    else (No - rechaza)
        :Reject or redesign;
        stop
    endif
else (No)
    :Standard review process;
    :Implement with monitoring;
endif

:Deploy to production;

:Continuous monitoring\n(ethical metrics);

if (¿Ethical incident\ndetected?) then (Sí)
    :Incident response\n(24h escalation);
    :Root cause analysis;
    :Corrective actions;
    :Board notification;
else (No)
    :Quarterly ethical audit;
    :Continuous improvement;
endif

stop

@enduml
```

### 7.3. Ethical Incident Response

**Incident Classification:**

| Severity | Description | Response Time | Escalation | Example |
|----------|-------------|---------------|------------|---------|
| **Critical** | Violation of Level 1 principles, harm to animals or humans | < 1 hour | CEO + Board + Regulators | Privacy breach, AI bias causing harm |
| **High** | Violation of Level 2 principles, potential harm | < 4 hours | Chief Ethics Officer + Legal | Fairness issue, consent violation |
| **Medium** | Violation of Level 3 principles, no immediate harm | < 24 hours | Ethics Board | Data minimization issue, transparency gap |
| **Low** | Ethical concern, no violation | < 7 days | Product Owner | UX ethics, minor bias |

**Incident Response Process:**

```markdown
# Ethical Incident Response Plan

## Phase 1: Detection and Classification (0-1 hour)
- [ ] Incident detected (automated alert or manual report)
- [ ] Initial assessment and classification
- [ ] Escalation to appropriate level
- [ ] Containment actions (if critical)

## Phase 2: Investigation (1-24 hours)
- [ ] Root cause analysis
- [ ] Stakeholder impact assessment
- [ ] Evidence preservation (PQC signatures, WORM storage)
- [ ] Regulatory notification (if required)

## Phase 3: Resolution (24-72 hours)
- [ ] Corrective actions implemented
- [ ] Stakeholder communication
- [ ] Regulatory compliance (if applicable)
- [ ] Documentation and audit trail

## Phase 4: Post-Incident Review (1-2 weeks)
- [ ] Lessons learned documented
- [ ] Process improvements identified
- [ ] Training updates (if needed)
- [ ] Policy updates (if needed)
- [ ] Board notification and approval
```

---

## 8. Compliance Ético Regulatorio

### 8.1. Regulatory Landscape

| Regulation | Jurisdiction | Ethical Requirements | HAYATE Compliance |
|------------|--------------|---------------------|-------------------|
| **AI Act** | EU | Fairness, transparency, human oversight, risk classification | ✅ Fully compliant |
| **GDPR** | EU | Privacy by design, consent, data minimization, right to be forgotten | ✅ Fully compliant |
| **Ley 25.326** | Argentina | Data protection, consent, security | ✅ Fully compliant |
| **LGPD** | Brazil | Data protection, consent, DPO | ✅ Fully compliant |
| **CCPA/CPRA** | California | Privacy rights, opt-out, disclosure | ✅ Fully compliant |
| **Animal Welfare Act** | Multiple | Animal protection, anti-cruelty | ✅ Fully compliant |
| **ISO 27001** | International | Information security, privacy | ✅ Certified |
| **SOC 2 Type II** | International | Security, availability, confidentiality | ✅ Certified |
| **B-Corp** | International | Social and environmental impact | ✅ Certified (Year 3) |

### 8.2. AI Act Compliance

**Risk Classification:**

| AI System | Risk Level | Requirements | Compliance Status |
|-----------|------------|--------------|-------------------|
| **QoL Assessment** | High | Conformity assessment, human oversight, transparency | ✅ Compliant |
| **Matching Algorithm** | High | Fairness audits, explainability, human approval | ✅ Compliant |
| **Lesion Detection** | Medium | Accuracy monitoring, human validation | ✅ Compliant |
| **Fraud Detection** | Medium | Bias monitoring, human review | ✅ Compliant |
| **Route Optimization** | Low | Performance monitoring | ✅ Compliant |

**AI Act Requirements Checklist:**

- [ ] **Risk Assessment**: Completed for all AI systems
- [ ] **Conformity Assessment**: High-risk systems assessed by third party
- [ ] **Human Oversight**: Implemented for all high-risk systems
- [ ] **Transparency**: Users informed when interacting with AI
- [ ] **Fairness**: Bias audits completed quarterly
- [ ] **Accuracy**: Performance monitoring in place
- [ ] **Cybersecurity**: Security testing completed
- [ ] **Record-Keeping**: AI system documentation maintained
- [ ] **Post-Market Monitoring**: Continuous monitoring implemented
- [ ] **Incident Reporting**: Process established for AI incidents

### 8.3. Ethical Compliance Audits

**Audit Schedule:**

| Audit Type | Frequency | Scope | Auditor | Deliverable |
|------------|-----------|-------|---------|-------------|
| **AI Fairness Audit** | Quarterly | All ML models | Independent AI ethics firm | Fairness report + recommendations |
| **Privacy Audit** | Semi-annual | Data processing, consent, retention | Certified privacy auditor | Privacy compliance report |
| **Animal Welfare Audit** | Annual | QoL assessments, euthanasia protocols, rescue operations | Veterinary ethics board | Welfare compliance report |
| **Transparency Audit** | Annual | Public dashboard, ZKP proofs, stakeholder communication | Independent auditor | Transparency report |
| **Ethical Culture Audit** | Annual | Employee training, incident response, governance | Organizational psychologist | Culture assessment report |
| **Regulatory Compliance Audit** | Annual | AI Act, GDPR, local regulations | Legal firm | Compliance certification |

---

## 9. Métricas de Cumplimiento Ético

### 9.1. Ethical KPIs

| KPI | Target | Measurement | Frequency | Owner |
|-----|--------|-------------|-----------|-------|
| **QoL Score Average** | > 7/10 | Automated assessment | Monthly | Veterinary Team |
| **Privacy Breaches** | 0 | Incident tracking | Continuous | CISO |
| **Fairness Disparate Impact** | 0.8-1.25 | Bias audits | Quarterly | AI Ethics Board |
| **Human Oversight Compliance** | 100% | Audit trails | Monthly | Chief Ethics Officer |
| **Consent Granularity** | > 95% | Consent records | Monthly | DPO |
| **Transparency Dashboard Uptime** | 99.9% | Monitoring | Continuous | Engineering |
| **Ethical Incidents Resolved** | 100% within SLA | Incident tracking | Monthly | Ethics Board |
| **Stakeholder Trust Score** | > 8/10 | Surveys | Semi-annual | Product |
| **Employee Ethics Training** | 100% completion | LMS tracking | Annual | HR |
| **Third-Party Audit Compliance** | 100% | Audit reports | Annual | Chief Ethics Officer |

### 9.2. Ethical Metrics Dashboard

```typescript
// ethical-metrics-dashboard.ts
interface EthicalMetricsDashboard {
  // Animal Welfare
  animalWelfare: {
    averageQoLScore: number;
    equinosAboveThreshold: number; // QoL > 7
    euthanasiaEthicalCompliance: number; // %
    rescueSuccessRate: number; // %
  };
  
  // Privacy
  privacy: {
    breachesCount: number;
    consentGranularity: number; // %
    dataMinimizationCompliance: number; // %
    rightToBeForgottenFulfilled: number; // %
  };
  
  // AI Ethics
  aiEthics: {
    fairnessDisparateImpact: number;
    humanOversightCompliance: number; // %
    explainabilityScore: number; // %
    biasIncidentsResolved: number;
  };
  
  // Transparency
  transparency: {
    dashboardUptime: number; // %
    zkpProofsGenerated: number;
    stakeholderTrustScore: number; // 0-10
    publicReportsPublished: number;
  };
  
  // Accountability
  accountability: {
    ethicalIncidentsReported: number;
    incidentsResolvedWithinSLA: number; // %
    auditCompliance: number; // %
    trainingCompletion: number; // %
  };
  
  // Timestamp
  lastUpdated: Date;
  verificationSignature: PQCSignature;
}

// Dashboard API
@Get('/ethical-metrics/dashboard')
@Roles('chief_ethics_officer', 'board_member')
async function getEthicalMetricsDashboard(): Promise<EthicalMetricsDashboard> {
  const dashboard: EthicalMetricsDashboard = {
    animalWelfare: {
      averageQoLScore: await calculateAverageQoL(),
      equinosAboveThreshold: await countEquinosAboveQoLThreshold(7),
      euthanasiaEthicalCompliance: await calculateEuthanasiaCompliance(),
      rescueSuccessRate: await calculateRescueSuccessRate()
    },
    privacy: {
      breachesCount: await countPrivacyBreaches(),
      consentGranularity: await calculateConsentGranularity(),
      dataMinimizationCompliance: await calculateDataMinimization(),
      rightToBeForgottenFulfilled: await calculateRightToBeForgotten()
    },
    aiEthics: {
      fairnessDisparateImpact: await calculateDisparateImpact(),
      humanOversightCompliance: await calculateHumanOversight(),
      explainabilityScore: await calculateExplainability(),
      biasIncidentsResolved: await countBiasIncidentsResolved()
    },
    transparency: {
      dashboardUptime: await calculateDashboardUptime(),
      zkpProofsGenerated: await countZKPProofs(),
      stakeholderTrustScore: await calculateTrustScore(),
      publicReportsPublished: await countPublicReports()
    },
    accountability: {
      ethicalIncidentsReported: await countEthicalIncidents(),
      incidentsResolvedWithinSLA: await calculateIncidentResolutionRate(),
      auditCompliance: await calculateAuditCompliance(),
      trainingCompletion: await calculateTrainingCompletion()
    },
    lastUpdated: new Date(),
    verificationSignature: await signWithPQC(JSON.stringify(dashboard))
  };
  
  return dashboard;
}
```

---

## 10. Casos de Uso Éticos

### 10.1. Ethical Decision-Making Framework

**Framework para Decisiones Éticas:**

```markdown
# Ethical Decision-Making Framework

## Step 1: Identify the Ethical Issue
- What is the ethical dilemma?
- Who are the stakeholders affected?
- What are the potential harms and benefits?

## Step 2: Gather Relevant Information
- What are the facts?
- What are the legal requirements?
- What are the organizational values and principles?

## Step 3: Evaluate Alternative Actions
- What are the possible courses of action?
- How does each option align with ethical principles?
- What are the short-term and long-term consequences?

## Step 4: Make a Decision and Test It
- Which option best aligns with ethical principles?
- How would you feel if this decision was public?
- Would you be comfortable explaining this decision to stakeholders?

## Step 5: Implement and Monitor
- How will you implement the decision?
- What monitoring is needed?
- How will you handle unintended consequences?

## Step 6: Reflect and Learn
- What worked well?
- What could be improved?
- What lessons can be applied to future decisions?
```

### 10.2. Ethical Scenarios and Decisions

**Scenario 1: AI Bias in Matching Algorithm**

```markdown
## Scenario: AI Bias in Adoption Matching

**Situation**: The matching algorithm shows lower success rates for adopters from certain socioeconomic backgrounds.

**Ethical Principles in Tension**:
- E4 (Fairness in AI) vs. E1 (Animal Welfare - best match for equino)

**Stakeholders**:
- Adopters from affected backgrounds
- Equinos waiting for adoption
- Santuarios with capacity constraints
- HAYATE reputation and trust

**Decision Process**:
1. **Investigate**: Conduct bias audit on matching algorithm
2. **Identify Root Cause**: Training data underrepresents certain demographics
3. **Mitigate**: Augment training data, implement fairness constraints
4. **Monitor**: Track disparate impact monthly
5. **Communicate**: Transparent report to stakeholders

**Decision**: Pause algorithm deployment, implement bias mitigation, retrain model with diverse data.

**Outcome**: Disparate impact reduced from 0.65 to 0.92 (within acceptable range 0.8-1.25).

**Lessons Learned**: 
- Diverse training data is critical for fairness
- Continuous monitoring prevents bias drift
- Transparency builds trust even when issues arise
```

**Scenario 2: Privacy vs. Transparency in Donor Reporting**

```markdown
## Scenario: Donor Privacy vs. Impact Transparency

**Situation**: Donors want to see exactly how their funds are used, but revealing individual transactions could compromise recipient privacy.

**Ethical Principles in Tension**:
- E3 (Transparency) vs. E2 (Privacy)

**Stakeholders**:
- Donors seeking transparency
- Recipients (santuarios) with privacy needs
- HAYATE platform integrity

**Decision Process**:
1. **Explore Options**: Full transparency, aggregated reporting, ZKP verification
2. **Evaluate**: ZKP allows verification without revealing individual data
3. **Implement**: Generate ZKP proofs for fund usage
4. **Communicate**: Educate donors on ZKP verification

**Decision**: Implement ZKP-based transparency dashboard showing verified fund usage without revealing individual transactions.

**Outcome**: Donor trust increased by 35%, privacy breaches remained at 0.

**Lessons Learned**:
- Privacy-enhancing technologies enable both privacy and transparency
- Education is key to stakeholder acceptance
- Technical solutions can resolve ethical tensions
```

**Scenario 3: Euthanasia Decision with Conflicting Assessments**

```markdown
## Scenario: Conflicting QoL Assessments

**Situation**: AI predicts QoL score of 3.2 (euthanasia consideration), but veterinarian assesses 5.8 (palliative care), and owner insists on continuing treatment.

**Ethical Principles in Tension**:
- E1 (Animal Dignity) vs. E5 (Human Oversight) vs. Owner autonomy

**Stakeholders**:
- Equino suffering
- Veterinarian professional judgment
- Owner emotional attachment
- AI model accuracy and trust

**Decision Process**:
1. **Reassess**: Independent second veterinary opinion
2. **Review AI**: Explain AI prediction with SHAP values
3. **Facilitate**: Ethical review board consultation
4. **Decide**: Human decision with full information

**Decision**: Second veterinarian confirms QoL 4.5. Owner agrees to palliative care with 30-day reassessment. AI model retrained with new data.

**Outcome**: Equino quality of life improved to 6.2 after 30 days. AI model accuracy improved.

**Lessons Learned**:
- Human oversight is critical in life-and-death decisions
- AI should inform, not decide
- Ethical review processes add value in complex cases
- Continuous learning improves AI accuracy
```

---

## 11. ADRs Éticos

### 11.1. ADR-ETH-001: AI Ethics Board con Poder de Veto

- **Estado**: Aceptado
- **Contexto**: Decisiones de IA de alto riesgo requieren supervisión ética independiente.
- **Decisión**: Crear AI Ethics Board con poder de veto sobre deployment de modelos de IA de alto riesgo.
- **Consecuencias**:
  - ✅ Prevención de daños por IA sesgada o no ética
  - ✅ Cumplimiento de AI Act y regulaciones
  - ✅ Confianza de stakeholders
  - ⚠️ Puede retrasar deployment de features
  - ⚠️ Requiere recursos para board operations
  - ⚠️ Posibles conflictos con product teams

### 11.2. ADR-ETH-002: ZKP para Transparencia sin Comprometer Privacidad

- **Estado**: Aceptado
- **Contexto**: Donantes y reguladores exigen transparencia, pero revelar datos individuales viola privacidad.
- **Decisión**: Implementar ZKP (zk-STARKs) para verificar métricas sin revelar datos subyacentes.
- **Consecuencias**:
  - ✅ Transparencia verificable criptográficamente
  - ✅ Privacidad de individuos preservada
  - ✅ Cumplimiento de GDPR y regulaciones
  - ⚠️ Complejidad criptográfica alta
  - ⚠️ Overhead computacional de ZKP generation
  - ⚠️ Requiere educación de stakeholders

### 11.3. ADR-ETH-003: Human-in-the-Loop para Decisiones Críticas

- **Estado**: Aceptado
- **Contexto**: IA puede asistir en decisiones críticas (eutanasia, adopción), pero no debe decidir sola.
- **Decisión**: Requerir aprobación humana para todas las decisiones de IA de alto riesgo.
- **Consecuencias**:
  - ✅ Responsabilidad humana clara
  - ✅ Prevención de errores de IA
  - ✅ Cumplimiento de AI Act
  - ⚠️ Latencia adicional en decisiones
  - ⚠️ Requiere training de humanos
  - ⚠️ Posible fatiga de decisión

### 11.4. ADR-ETH-004: Fairness Audits Trimestrales Obligatorios

- **Estado**: Aceptado
- **Contexto**: Bias en IA puede causar discriminación sistemática si no se detecta temprano.
- **Decisión**: Audits de fairness trimestrales para todos los modelos de IA en producción.
- **Consecuencias**:
  - ✅ Detección temprana de bias
  - ✅ Cumplimiento de AI Act
  - ✅ Confianza en sistemas de IA
  - ⚠️ Costo de audits externos
  - ⚠️ Requiere expertise en fairness
  - ⚠️ Posibles hallazgos que requieren retraining

### 11.5. ADR-ETH-005: Ethical Incident Response con Escalación en 24h

- **Estado**: Aceptado
- **Contexto**: Incidentes éticos requieren respuesta rápida para minimizar daño.
- **Decisión**: Implementar ethical incident response plan con escalación en < 24h para incidentes críticos.
- **Consecuencias**:
  - ✅ Respuesta rápida a incidentes
  - ✅ Minimización de daño
  - ✅ Accountability clara
  - ⚠️ Requiere equipo de respuesta 24/7
  - ⚠️ Posibles falsos positivos
  - ⚠️ Necesita training de equipo

### 11.6. ADR-ETH-006: Privacy by Design con PQC y Confidential Computing

- **Estado**: Aceptado
- **Contexto**: Privacidad no puede ser agregada después; debe ser parte del diseño.
- **Decisión**: Implementar privacy by design con PQC, ZKP, Confidential Computing desde arquitectura.
- **Consecuencias**:
  - ✅ Privacidad garantizada criptográficamente
  - ✅ Cumplimiento de GDPR y regulaciones
  - ✅ Confianza de usuarios
  - ⚠️ Costo adicional de infraestructura
  - ⚠️ Complejidad de implementación
  - ⚠️ Requiere expertise en criptografía

### 11.7. ADR-ETH-007: B-Corp Certification para Accountability de Impacto

- **Estado**: Aceptado
- **Contexto**: Certificación B-Corp proporciona accountability externa de impacto social y ambiental.
- **Decisión**: Obtener certificación B-Corp en Año 3 para validación externa de impacto.
- **Consecuencias**:
  - ✅ Validación externa de impacto
  - ✅ Acceso a capital de impacto
  - ✅ Diferenciación en mercado
  - ⚠️ Costo de certificación y auditoría
  - ⚠️ Requisitos de reporting adicionales
  - ⚠️ Posible limitación en decisiones de negocio

---

## 12. Referencias Cruzadas

### 12.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Product Vision** | `00_Global/A_Fundacionales/Product_Vision.md` | Visión estratégica y principios |
| **Business Model Canvas** | `00_Global/F_Negocio_Etica/Business_Model_Canvas.md` | Modelo de negocio ético |
| **Impact Metrics Framework** | `00_Global/F_Negocio_Etica/Impact_Metrics_Framework.md` | Métricas de impacto |
| **Compliance Framework** | `00_Global/C_Seguridad_Datos/Compliance_Framework.md` | Compliance regulatorio |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Amenazas a privacidad |
| **Data Strategy** | `00_Global/C_Seguridad_Datos/Data_Strategy.md` | Gestión ética de datos |
| **AI Ethics Standards** | `00_Global/G_Gobierno_Documental/10_AI_Ethics_Standards.md` | Estándares de IA ética |
| **Cryptographic Standards** | `00_Global/G_Gobierno_Documental/09_Cryptographic_Standards.md` | Estándares PQC y ZKP |

### 12.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **AI Ethics Guidelines** | EU High-Level Expert Group on AI | https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai | AI ethics principles |
| **Asilomar AI Principles** | Future of Life Institute | https://futureoflife.org/ai-principles/ | AI safety principles |
| **IEEE Ethically Aligned Design** | IEEE | https://ethicsinaction.ieee.org/ | Ethical design principles |
| **Five Freedoms** | Farm Animal Welfare Council | https://www.awrc.org.nz/five-freedoms/ | Animal welfare |
| **B-Corp Certification** | B Lab | https://www.bcorporation.net/ | Impact certification |
| **SROI Methodology** | Social Value UK | https://socialvalueuk.org/ | Social impact measurement |
| **GDPR** | EU | https://gdpr.eu/ | Data protection |
| **AI Act** | EU | https://artificialintelligenceact.eu/ | AI regulation |
| **OECD AI Principles** | OECD | https://oecd.ai/en/ai-principles | AI policy principles |
| **UNESCO AI Ethics** | UNESCO | https://www.unesco.org/en/artificial-intelligence/recommendation-ethics | Global AI ethics |

### 12.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Fairness Auditing** | AIF360, Fairlearn | Bias detection and mitigation |
| **Explainable AI** | SHAP, LIME, ELI5 | Model interpretability |
| **Privacy-Preserving ML** | TensorFlow Privacy, PySyft | Federated learning, differential privacy |
| **ZKP Libraries** | Circom, SnarkJS, StarkWare | Zero-knowledge proofs |
| **Consent Management** | OneTrust, TrustArc | Consent tracking and management |
| **Ethics Case Management** | EthicsPoint, NAVEX | Incident reporting and management |
| **Impact Measurement** | Sopact, Impact Management Project | Social impact tracking |
| **B-Corp Assessment** | B Impact Assessment | Impact certification |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial del Ethical Framework con 10 principios éticos, ética en IA, datos, bienestar animal, transparencia, gobernanza, compliance regulatorio, métricas, casos de uso y 7 ADRs éticos |

---

## 📎 Anexos

- **Anexo A:** AI Ethics Board Charter (`00_Global/F_Negocio_Etica/AI_Ethics_Board_Charter.md`)
- **Anexo B:** Ethical Incident Response Plan (`00_Global/F_Negocio_Etica/Ethical_Incident_Response_Plan.md`)
- **Anexo C:** Fairness Audit Methodology (`00_Global/F_Negocio_Etica/Fairness_Audit_Methodology.md`)
- **Anexo D:** Privacy Impact Assessment Template (`00_Global/F_Negocio_Etica/PIA_Template.md`)
- **Anexo E:** Ethical Decision-Making Cases (`00_Global/F_Negocio_Etica/Ethical_Cases/`)
- **Anexo F:** AI Model Cards Template (`00_Global/F_Negocio_Etica/Model_Cards/`)
- **Anexo G:** Stakeholder Engagement Plan (`00_Global/F_Negocio_Etica/Stakeholder_Engagement.md`)
- **Anexo H:** EU AI Ethics Guidelines (`https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai`)
- **Anexo I:** Asilomar AI Principles (`https://futureoflife.org/ai-principles/`)
- **Anexo J:** Five Freedoms of Animal Welfare (`https://www.awrc.org.nz/five-freedoms/`)
- **Anexo K:** B-Corp Certification Process (`https://www.bcorporation.net/en-us/certification/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Ética como pilar fundamental de HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>⚖️ Este documento contiene el marco ético. Acceso obligatorio para todos los equipos y stakeholders.</i>
</div>