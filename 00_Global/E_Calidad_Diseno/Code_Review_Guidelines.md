# Code Review Guidelines — Guías de Revisión de Código HAYATE (疾風)

> **Proyecto:** HAYATE — Sistema de Gestión Equina Premium  
> **Categoría:** E_Calidad_Diseño  
> **Motor Transversal:** —  
> **Autor:** Gastón Ruiz  
> **Versión:** 1.0  
> **Fecha:** 2026-12-10  
> **Estado:** 📝 Borrador Inicial  
> **Clasificación:** Documento de Guías de Revisión de Código — Nivel Premium Enterprise  
> **Auditoría:** Apto para revisión por Tech Leads, QA Leads, Security Engineers y equipos de desarrollo  

---

## 📋 Tabla de Contenidos

- [1. Introducción y Propósito](#1-introducción-y-propósito)
- [2. Principios de Code Review](#2-principios-de-code-review)
- [3. Proceso de Review](#3-proceso-de-review)
- [4. Roles y Responsabilidades](#4-roles-y-responsabilidades)
- [5. Checklists de Review](#5-checklists-de-review)
- [6. Criterios de Aceptación](#6-criterios-de-aceptación)
- [7. Definition of Done](#7-definition-of-done)
- [8. Cultura de Review](#8-cultura-de-review)
- [9. Herramientas y Automatización](#9-herramientas-y-automatización)
- [10. Métricas de Calidad de Reviews](#10-métricas-de-calidad-de-reviews)
- [11. Anti-Patterns de Review](#11-anti-patterns-de-review)
- [12. ADRs de Code Review](#12-adrs-de-code-review)
- [13. Referencias Cruzadas](#13-referencias-cruzadas)

---

## 1. Introducción y Propósito

### 1.1. ¿Qué es este documento?

Estas **Code Review Guidelines** definen el proceso, estándares y cultura de revisión de código para todo el ecosistema HAYATE. Es el documento de referencia obligatorio para los ~3.800 archivos distribuidos en 15 EPICs y 251 casos de uso, garantizando que cada línea de código que llega a producción sea **segura, performante, mantenible, testeable y alineada con los principios arquitectónicos** del proyecto.

### 1.2. Alcance

Este documento cubre:

- ✅ **Principios de review** que guían todas las revisiones
- ✅ **Proceso de review** paso a paso desde el PR hasta el merge
- ✅ **Roles y responsabilidades** de autores, reviewers y approvers
- ✅ **Checklists específicos** por tipo de cambio (feature, bugfix, refactor, security)
- ✅ **Criterios de aceptación** claros y medibles
- ✅ **Definition of Done** para cada tipo de trabajo
- ✅ **Cultura de review** blameless, constructiva y de aprendizaje
- ✅ **Herramientas y automatización** para reviews eficientes
- ✅ **Métricas de calidad** para mejorar continuamente
- ✅ **Anti-patterns** a evitar en reviews

### 1.3. Por qué Code Review en HAYATE

En un sistema que maneja:
- **Vidas animales** (rescates, eutanasias, adopciones)
- **Datos legales sensibles** (expedientes judiciales, denuncias)
- **Transacciones financieras** (donaciones, pagos)
- **Criptografía post-cuántica** (validez legal 20+ años)
- **Datos de salud** (historias clínicas veterinarias)

...un bug no es solo un inconveniente técnico; puede tener **consecuencias legales, éticas y de vida o muerte**. Por eso, el code review no es opcional; es una **barrera de calidad crítica**.

---

## 2. Principios de Code Review

### 2.1. Los 10 Principios de Code Review HAYATE

| # | Principio | Descripción | Implementación |
|---|-----------|-------------|----------------|
| **CR1** | **Blameless Culture** | Se revisa el código, no a la persona | Feedback constructivo, nunca personal |
| **CR2** | **Learning Opportunity** | Cada review es una oportunidad de aprendizaje | Explicar el "por qué", no solo el "qué" |
| **CR3** | **Quality over Speed** | Mejor un review lento y thorough que uno rápido y superficial | Timebox: 24-48h para reviews |
| **CR4** | **Small PRs** | PRs pequeños son más fáciles de revisar | Máximo 400 líneas de cambio |
| **CR5** | **Context is King** | El reviewer debe entender el contexto del cambio | Descripción clara, screenshots, videos |
| **CR6** | **Automate What You Can** | No revisar manualmente lo que una herramienta puede revisar | Linters, formatters, SAST en CI |
| **CR7** | **Security First** | Toda revisión debe considerar implicaciones de seguridad | Security checklist obligatorio |
| **CR8** | **Test Coverage** | Sin tests no hay review | Cobertura mínima 85% |
| **CR9** | **Performance Conscious** | Considerar impacto en performance desde el review | Performance checklist para cambios críticos |
| **CR10** | **Documentation Matters** | El código debe ser auto-documentado; lo que no, debe estar documentado | JSDoc/TSDoc, ADRs, comentarios estratégicos |

### 2.2. Comparación: Review Tradicional vs. HAYATE

| Aspecto | Review Tradicional | Review HAYATE |
|---------|-------------------|---------------|
| **Enfoque** | "¿Funciona?" | "¿Funciona, es seguro, performante y mantenible?" |
| **Tamaño de PR** | Sin límite | Máximo 400 líneas |
| **Tiempo de review** | Variable, a veces días | 24-48h máximo |
| **Automatización** | Mínima | Máxima (linters, SAST, tests) |
| **Cultura** | A veces punitiva | Siempre blameless y constructiva |
| **Seguridad** | Revisión puntual | Checklist obligatorio en cada PR |
| **Performance** | No considerado | Considerado en cambios críticos |
| **Documentación** | Opcional | Obligatoria para cambios complejos |
| **Testing** | A veces olvidado | Gate obligatorio |
| **Feedback** | "Cambia esto" | "¿Qué te parece si...? Porque..." |

---

## 3. Proceso de Review

### 3.1. Flujo de Code Review

```plantuml
@startuml Code_Review_Flow
skinparam backgroundColor #FEFEFE
skinparam defaultFontName Arial
skinparam defaultFontSize 10

title Flujo de Code Review — HAYATE (疾風)

actor "Author" as Author
participant "GitHub/GitLab" as Git
participant "CI/CD Pipeline" as CI
participant "Reviewer 1" as R1
participant "Reviewer 2" as R2
participant "Tech Lead" as TL

Author -> Git : "1. Crear PR desde feature branch"
Git -> CI : "2. Trigger CI/CD pipeline"
CI -> CI : "3. Ejecutar checks automáticos"

alt Checks Fallan
    CI --> Author : "4a. Notificar fallos"
    Author -> Author : "5a. Corregir y force push"
    Git -> CI : "6a. Re-trigger CI"
else Checks Pasan
    CI --> Git : "4b. Checks passing"
end

Git -> R1 : "5. Asignar Reviewer 1 (auto o manual)"
Git -> R2 : "6. Asignar Reviewer 2 (auto o manual)"

R1 -> R1 : "7. Review del código"
R1 --> Git : "8a. Request changes"
R1 --> Git : "8b. Approve"

R2 -> R2 : "9. Review del código"
R2 --> Git : "10a. Request changes"
R2 --> Git : "10b. Approve"

alt Changes Requested
    Git --> Author : "11. Notificar cambios solicitados"
    Author -> Author : "12. Address feedback"
    Author -> Git : "13. Push cambios"
    Git -> R1 : "14. Re-review"
    Git -> R2 : "15. Re-review"
end

alt Ambos Aprueban
    Git -> TL : "16. TL hace final review"
    TL --> Git : "17. TL approve"
    Git -> Git : "18. Merge to main/develop"
    Git --> Author : "19. Notificar merge"
    Author -> Author : "20. Delete feature branch"
else No Aprueban en 48h
    Git -> TL : "21. Escalar a Tech Lead"
    TL -> TL : "22. Review y decisión"
    TL --> Git : "23. Approve o reject"
end

@enduml
```

### 3.2. Timeline de Review

| Fase | Duración Máxima | Responsable | Acción si se Excede |
|------|-----------------|-------------|---------------------|
| **CI/CD Checks** | 15 minutos | Automated | Investigar y fix |
| **First Review** | 24 horas | Reviewer asignado | Escalar a Tech Lead |
| **Second Review** | 24 horas | Segundo reviewer | Escalar a Tech Lead |
| **Author Addressing Feedback** | 24 horas | Author | Discuss en PR |
| **Re-review** | 12 horas | Reviewer | Approve si cambios menores |
| **TL Final Approval** | 12 horas | Tech Lead | Merge o reject |
| **Total End-to-End** | 48-72 horas | Todos | Escalar a VP Engineering |

### 3.3. PR Template

```markdown
## Descripción
<!-- Describe qué hace este PR y por qué -->

## Tipo de Cambio
- [ ] 🚀 Feature
- [ ] 🐛 Bugfix
- [ ] ♻️ Refactor
- [ ] 🔒 Security
- [ ] ⚡ Performance
- [ ] 📝 Documentation
- [ ] 🧪 Testing
- [ ] 🔧 Configuration

## Contexto
<!-- Por qué este cambio es necesario, contexto de negocio, etc. -->

## Cambios Realizados
<!-- Lista de cambios principales -->
- Cambio 1
- Cambio 2

## Screenshots/Videos (si aplica)
<!-- Para cambios de UI -->

## Testing
<!-- Cómo probaste estos cambios -->
- [ ] Tests unitarios pasando
- [ ] Tests de integración pasando
- [ ] Tests E2E pasando
- [ ] Manual testing realizado

## Checklist de Seguridad
- [ ] No hay secrets hardcodeados
- [ ] Input validation implementado
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (escaping)
- [ ] Authentication/Authorization verificada
- [ ] PII no está siendo logueada
- [ ] Dependencies actualizadas y sin vulnerabilidades

## Checklist de Performance
- [ ] No hay N+1 queries
- [ ] Indexes de DB considerados
- [ ] Caching implementado si aplica
- [ ] Bundle size no aumentó significativamente
- [ ] Lazy loading donde aplica

## Checklist de Testing
- [ ] Cobertura de código > 85%
- [ ] Tests para happy path
- [ ] Tests para edge cases
- [ ] Tests para error scenarios
- [ ] Mocks apropiados

## Checklist de Documentación
- [ ] JSDoc/TSDoc actualizado
- [ ] README actualizado si aplica
- [ ] ADR creado si es decisión arquitectónica
- [ ] API docs actualizados si aplica

## Breaking Changes
<!-- Lista de breaking changes, si los hay -->
- [ ] No hay breaking changes
- [ ] Breaking changes documentados abajo:
  - Cambio 1: [descripción y migración]

## Related Issues
<!-- Links a issues relacionados -->
Closes #123
Related to #456

## Reviewers
<!-- @mention de reviewers específicos -->
@tech-lead
@security-team (si aplica)
```

---

## 4. Roles y Responsabilidades

### 4.1. Matriz de Roles

| Rol | Responsabilidades | Cantidad Mínima | Cantidad Máxima |
|-----|-------------------|-----------------|-----------------|
| **Author** | Crear PR, describir cambios, address feedback, tests | 1 | 2 (pair programming) |
| **Reviewer** | Revisar código, dar feedback, approve o request changes | 2 | 3 |
| **Tech Lead** | Final approval, escalación, decisiones arquitectónicas | 1 | 1 |
| **Security Reviewer** | Review de seguridad para cambios críticos | 0 | 1 (si aplica) |
| **Domain Expert** | Review de lógica de dominio compleja | 0 | 1 (si aplica) |

### 4.2. Asignación de Reviewers

**Reglas de asignación:**

```yaml
# codeowners.yml
# Asignación automática basada en CODEOWNERS

paths:
  # Domain changes require domain expert
  "src/domain/**":
    - "@hayate/domain-experts"
  
  # Security-critical changes require security review
  "src/crypto/**":
    - "@hayate/security-team"
  "src/auth/**":
    - "@hayate/security-team"
  
  # Infrastructure changes require DevOps review
  "infra/**":
    - "@hayate/devops-team"
  
  # UI changes require design review
  "src/components/ui/**":
    - "@hayate/design-team"
  
  # Default reviewers
  "*":
    - "@hayate/tech-leads"
```

**Criterios de selección de reviewers:**

1. **No self-review**: El author no puede ser reviewer de su propio PR
2. **Diversidad de perspectiva**: Al menos un reviewer de otro equipo/módulo
3. **Expertise relevante**: Reviewers con conocimiento del dominio afectado
4. **Disponibilidad**: Reviewers que puedan responder en < 24h
5. **Seniority balance**: Al menos un reviewer senior para cambios complejos

### 4.3. Responsabilidades del Author

**Antes de crear el PR:**

- [ ] Código formateado con Prettier/Black/gofmt
- [ ] Linting pasando sin errores
- [ ] Tests unitarios pasando
- [ ] Tests de integración pasando (si aplica)
- [ ] Coverage > 85%
- [ ] No hay console.logs o debug code
- [ ] No hay secrets hardcodeados
- [ ] Descripción del PR completa
- [ ] Screenshots/videos para cambios de UI
- [ ] Breaking changes documentados

**Durante el review:**

- [ ] Responder a todos los comentarios en < 24h
- [ ] Address feedback constructivamente
- [ ] Explicar decisiones técnicas cuando se cuestionen
- [ ] Push cambios en batches lógicos (no uno por comentario)
- [ ] Re-request review después de address feedback

**Después del merge:**

- [ ] Delete feature branch
- [ ] Verificar deploy en staging/production
- [ ] Monitorear métricas post-deploy
- [ ] Documentar learnings si aplica

### 4.4. Responsabilidades del Reviewer

**Durante el review:**

- [ ] Leer descripción del PR completamente
- [ ] Entender el contexto del cambio
- [ ] Revisar código línea por línea (no skim)
- [ ] Probar cambios localmente si es posible
- [ ] Verificar tests y coverage
- [ ] Considerar implicaciones de seguridad
- [ ] Considerar implicaciones de performance
- [ ] Dar feedback específico y accionable
- [ ] Explicar el "por qué" de cada sugerencia
- [ ] Approve solo si realmente está listo

**Tipos de comentarios:**

| Tipo | Sintaxis | Uso |
|------|----------|-----|
| **Suggestion** | "¿Qué te parece si...?" | Mejora opcional |
| **Question** | "¿Por qué...?" | Entender decisión |
| **Nitpick** | "Nit: ..." | Cambio menor, no bloqueante |
| **Blocker** | "Must fix: ..." | Cambio obligatorio antes de merge |
| **Praise** | "👍 Excelente..." | Reconocer buen trabajo |

**Ejemplos de feedback constructivo:**

```markdown
# ❌ INCORRECTO: Feedback destructivo
"Este código está mal. Cámbialo."

# ✅ CORRECTO: Feedback constructivo
"¿Qué te parece si usamos el patrón Result aquí en lugar de excepciones? 
Nos daría un manejo de errores más explícito y tipado, que es lo que 
estamos usando en todo el dominio. Algo como:

```typescript
const result = await equinoRepository.findByMicrochip(microchip);
if (result.isFailure) {
  return Result.fail(new EquinoNotFoundError(microchip));
}
```

¿Qué opinas?"
```

```markdown
# ❌ INCORRECTO: Vago
"Esto puede ser un problema de seguridad."

# ✅ CORRECTO: Específico y accionable
"🔒 **Security concern**: Esta query usa string concatenation, lo que 
la hace vulnerable a SQL injection. Te sugiero usar parameterized queries:

```typescript
// ❌ Vulnerable
const result = await db.query(`SELECT * FROM equinos WHERE id = '${id}'`);

// ✅ Seguro
const result = await db.query(
  'SELECT * FROM equinos WHERE id = $1',
  [id]
);
```

Más info: https://owasp.org/www-community/attacks/SQL_Injection"
```

---

## 5. Checklists de Review

### 5.1. Checklist General (Todos los PRs)

```markdown
## ✅ Checklist General

### Código
- [ ] Código sigue Coding Standards del proyecto
- [ ] Naming conventions correctas (camelCase, PascalCase, etc.)
- [ ] Funciones/métodos < 30 líneas
- [ ] Clases/módulos < 300 líneas
- [ ] No hay código duplicado (DRY)
- [ ] No hay dead code o commented-out code
- [ ] Imports ordenados y sin usar eliminados
- [ ] No hay `any` en TypeScript (usar tipos explícitos)
- [ ] Error handling apropiado (no silent failures)
- [ ] Logging estructurado (no console.log en production)

### Testing
- [ ] Tests unitarios para nueva lógica
- [ ] Tests de integración para cambios de infraestructura
- [ ] Tests E2E para flujos críticos
- [ ] Coverage > 85% (95% para dominio)
- [ ] Tests nombrados claramente (describe/it pattern)
- [ ] Tests independientes (no dependen de orden)
- [ ] Mocks apropiados (no over-mocking)

### Documentación
- [ ] JSDoc/TSDoc para funciones públicas
- [ ] README actualizado si cambia API
- [ ] ADR creado si es decisión arquitectónica
- [ ] Comentarios solo para "por qué", no "qué"

### Performance
- [ ] No hay N+1 queries
- [ ] Indexes de DB considerados
- [ ] Caching implementado si aplica
- [ ] Bundle size no aumentó > 10%
- [ ] Lazy loading donde aplica

### Seguridad
- [ ] No hay secrets hardcodeados
- [ ] Input validation implementado
- [ ] SQL injection prevention
- [ ] XSS prevention
- [ ] Authentication/Authorization verificada
- [ ] PII no logueada
- [ ] Dependencies sin vulnerabilidades críticas
```

### 5.2. Checklist para Features

```markdown
## ✅ Checklist de Feature

### Funcionalidad
- [ ] Feature implementada según requisitos
- [ ] Happy path funcionando
- [ ] Edge cases considerados
- [ ] Error scenarios manejados
- [ ] Feature flags si es rollout gradual

### UX/UI (si aplica)
- [ ] Responsive design
- [ ] Accesibilidad WCAG 2.1 AA
- [ ] i18n implementado
- [ ] Loading states
- [ ] Error states
- [ ] Empty states

### Integración
- [ ] API contracts definidos (OpenAPI)
- [ ] Contract tests pasando
- [ ] Integration tests con servicios externos
- [ ] Webhooks configurados (si aplica)
```

### 5.3. Checklist para Bugfixes

```markdown
## ✅ Checklist de Bugfix

### Root Cause
- [ ] Root cause identificado y documentado
- [ ] Fix aborda root cause, no solo síntomas
- [ ] No introduce nuevos bugs

### Testing
- [ ] Test que reproduce el bug (falla antes del fix)
- [ ] Test pasa después del fix
- [ ] Regression tests agregados
- [ ] No rompe tests existentes

### Impact Analysis
- [ ] Análisis de impacto en otros módulos
- [ ] Breaking changes documentados
- [ ] Migration plan si aplica
```

### 5.4. Checklist para Refactoring

```markdown
## ✅ Checklist de Refactoring

### Scope
- [ ] Refactoring acotado (no mixing con features)
- [ ] Behavior preserved (tests pasando)
- [ ] No functional changes

### Testing
- [ ] Todos los tests existentes pasando
- [ ] Coverage no disminuyó
- [ ] Performance no degradó (benchmarks si aplica)

### Documentation
- [ ] ADR creado si cambia arquitectura
- [ ] README actualizado si cambia API
- [ ] Comentarios actualizados si cambió lógica compleja
```

### 5.5. Checklist para Security Changes

```markdown
## ✅ Checklist de Security

### Vulnerability
- [ ] Vulnerabilidad identificada y clasificada (CVSS score)
- [ ] Fix aborda vulnerabilidad completamente
- [ ] No introduce nuevas vulnerabilidades

### Testing
- [ ] Security tests agregados (SAST, DAST)
- [ ] Penetration testing si es crítico
- [ ] Regression tests para security

### Compliance
- [ ] GDPR compliance si afecta PII
- [ ] PCI-DSS compliance si afecta pagos
- [ ] PQC compliance si afecta criptografía
- [ ] Audit trail actualizado

### Incident Response
- [ ] Security team notificado
- [ ] Incident report creado si es breach
- [ ] Post-mortem programado
```

---

## 6. Criterios de Aceptación

### 6.1. Criterios Obligatorios (Must Have)

| Criterio | Descripción | Validación |
|----------|-------------|------------|
| **CI/CD Passing** | Todos los checks automáticos pasando | GitHub Actions/GitLab CI |
| **Tests Passing** | 100% de tests unitarios e integración pasando | Jest/Pytest/Go test |
| **Coverage Threshold** | Cobertura > 85% (95% dominio) | Coverage report |
| **No Security Issues** | 0 vulnerabilidades críticas o altas | Snyk/Semgrep |
| **2 Approvals** | Mínimo 2 reviewers aprobaron | GitHub/GitLab |
| **No Conflicts** | Branch actualizado con main/develop | Git merge/rebase |
| **Description Complete** | PR template completado | Manual review |
| **No Breaking Changes** | O documentados con migration plan | Manual review |

### 6.2. Criterios Recomendados (Should Have)

| Criterio | Descripción | Validación |
|----------|-------------|------------|
| **Performance Budget** | No degradar performance > 5% | k6/Lighthouse |
| **Bundle Size** | No aumentar bundle > 10% | Webpack analyzer |
| **Accessibility** | WCAG 2.1 AA compliance | axe-core/Lighthouse |
| **Documentation** | JSDoc/TSDoc actualizado | Manual review |
| **Code Complexity** | Cyclomatic complexity < 10 | SonarQube/CodeClimate |

### 6.3. Criterios Opcionales (Nice to Have)

| Criterio | Descripción | Validación |
|----------|-------------|------------|
| **Performance Improvement** | Mejora performance > 10% | Benchmarks |
| **Code Simplification** | Reduce complejidad | Manual review |
| **Better UX** | Mejora experiencia de usuario | User testing |
| **Tech Debt Reduction** | Reduce deuda técnica | SonarQube |

---

## 7. Definition of Done

### 7.1. DoD por Tipo de Trabajo

**Feature:**

```markdown
## Definition of Done: Feature

- [ ] Código implementado y revisado
- [ ] Tests unitarios (> 85% coverage)
- [ ] Tests de integración pasando
- [ ] Tests E2E para flujos críticos
- [ ] Documentación actualizada (JSDoc, README, ADR)
- [ ] Security review completado
- [ ] Performance review completado (si aplica)
- [ ] Accessibility review completado (si es UI)
- [ ] i18n implementado (si aplica)
- [ ] Feature flags configurados (si es rollout gradual)
- [ ] Deploy en staging y validado
- [ ] Smoke tests en staging pasando
- [ ] Product Owner aprobó funcionalidad
- [ ] Merge a main/develop
- [ ] Deploy en production
- [ ] Monitoring post-deploy (24h)
```

**Bugfix:**

```markdown
## Definition of Done: Bugfix

- [ ] Root cause identificado
- [ ] Fix implementado
- [ ] Test que reproduce el bug (falla antes, pasa después)
- [ ] Regression tests agregados
- [ ] No rompe tests existentes
- [ ] Impact analysis completado
- [ ] Deploy en staging y validado
- [ ] QA validó fix
- [ ] Merge a main/develop
- [ ] Deploy en production
- [ ] Monitoring post-deploy (24h)
- [ ] Incident cerrado (si aplica)
```

**Refactoring:**

```markdown
## Definition of Done: Refactoring

- [ ] Refactoring acotado (sin features nuevas)
- [ ] Behavior preserved (todos los tests pasando)
- [ ] Coverage no disminuyó
- [ ] Performance no degradó
- [ ] Documentación actualizada
- [ ] ADR creado (si cambia arquitectura)
- [ ] Code review completado
- [ ] Merge a main/develop
- [ ] Deploy en staging y validado
- [ ] Deploy en production
```

**Security Fix:**

```markdown
## Definition of Done: Security Fix

- [ ] Vulnerabilidad identificada y clasificada (CVSS)
- [ ] Fix implementado
- [ ] Security tests agregados
- [ ] Penetration testing (si es crítico)
- [ ] No introduce nuevas vulnerabilidades
- [ ] Security team aprobó
- [ ] Deploy urgente en staging
- [ ] Validation en staging
- [ ] Deploy urgente en production
- [ ] Incident report creado
- [ ] Post-mortem programado
- [ ] Lessons learned documentados
```

### 7.2. DoD Checklist Automation

```yaml
# .github/workflows/dod-check.yml
name: Definition of Done Check

on:
  pull_request:
    branches: [main, develop]

jobs:
  dod-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Check CI/CD Passing
        uses: actions/github-script@v6
        with:
          script: |
            const checks = await github.rest.checks.listForRef({
              owner: context.repo.owner,
              repo: context.repo.repo,
              ref: context.payload.pull_request.head.sha
            });
            const failed = checks.data.check_runs.filter(c => c.conclusion === 'failure');
            if (failed.length > 0) {
              core.setFailed(`${failed.length} checks failed`);
            }
      
      - name: Check Coverage
        run: |
          npm run test:coverage
          coverage=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
          if (( $(echo "$coverage < 85" | bc -l) )); then
            core.setFailed "Coverage $coverage% < 85%"
          fi
      
      - name: Check Security
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
      
      - name: Check Approvals
        uses: actions/github-script@v6
        with:
          script: |
            const reviews = await github.rest.pulls.listReviews({
              owner: context.repo.owner,
              repo: context.repo.repo,
              pull_number: context.payload.pull_request.number
            });
            const approvals = reviews.data.filter(r => r.state === 'APPROVED');
            if (approvals.length < 2) {
              core.setFailed(`Need 2 approvals, got ${approvals.length}`);
            }
```

---

## 8. Cultura de Review

### 8.1. Principios de Cultura Blameless

1. **El código es del equipo, no del individuo**: Los bugs son fallas del sistema, no de personas.
2. **Preguntar, no asumir**: Si no entiendes algo, pregunta. No asumas intención.
3. **Feedback es un regalo**: Recibir feedback es una oportunidad de crecer.
4. **Celebra el aprendizaje**: Cada error es una lección para todo el equipo.
5. **Psicological safety**: Todos deben sentirse seguros para hacer preguntas y admitir errores.

### 8.2. Frases Recomendadas vs. No Recomendadas

| ❌ No Decir | ✅ Decir en su Lugar |
|-------------|---------------------|
| "Esto está mal" | "¿Qué te parece si probamos...?" |
| "¿Por qué hiciste esto?" | "¿Podrías ayudarme a entender el razonamiento detrás de...?" |
| "Necesitas cambiar esto" | "Te sugiero considerar..." |
| "Este código es confuso" | "¿Podríamos agregar un comentario aquí para clarificar...?" |
| "No me gusta" | "Tengo una preocupación sobre..." |
| "Siempre haces esto" | "He notado este patrón en varios places..." |
| "Esto es obvio" | "Para asegurarnos de que todos entendemos..." |

### 8.3. Ejemplos de Feedback Constructivo

**Ejemplo 1: Sugerencia de mejora**

```markdown
## 💡 Suggestion

Vi que usaste un `for` loop aquí. ¿Qué te parece si usamos `map` para 
hacerlo más funcional y conciso?

```typescript
// Antes
const results = [];
for (const equino of equinos) {
  results.push(transformEquino(equino));
}

// Después
const results = equinos.map(transformEquino);
```

Es más legible y sigue el principio de inmutabilidad que estamos usando 
en todo el proyecto. ¿Qué opinas?
```

**Ejemplo 2: Pregunta para entender**

```markdown
## 🤔 Question

No estoy seguro de entender por qué elegiste usar `setTimeout` aquí en 
lugar de `requestAnimationFrame`. ¿Podrías ayudarme a entender el 
razonamiento?

Estoy preguntando porque `requestAnimationFrame` suele ser mejor para 
animaciones ya que se sincroniza con el refresh rate del browser.

¡Gracias!
```

**Ejemplo 3: Security concern**

```markdown
## 🔒 Security Concern

Noté que esta query usa string interpolation:

```typescript
const result = await db.query(`SELECT * FROM equinos WHERE id = '${id}'`);
```

Esto podría ser vulnerable a SQL injection si `id` viene de input de usuario. 
Te sugiero usar parameterized queries:

```typescript
const result = await db.query(
  'SELECT * FROM equinos WHERE id = $1',
  [id]
);
```

Más info: https://owasp.org/www-community/attacks/SQL_Injection

¿Podrías actualizar esto?
```

**Ejemplo 4: Praise**

```markdown
## 👏 Great Work

Me encanta cómo implementaste el patrón Result aquí. El manejo de errores 
es muy claro y explícito. Este es exactamente el tipo de código que 
queremos en todo el proyecto.

¡Excelente trabajo!
```

### 8.4. Manejo de Disagreements

**Cuando author y reviewer no están de acuerdo:**

1. **Discutir en el PR**: Ambos exponen sus argumentos con respeto
2. **Buscar datos**: Benchmarks, docs, best practices
3. **Involucrar terceros**: Tech Lead, arquitecto, equipo
4. **Timebox**: Máximo 2 días de discusión
5. **Decisión final**: Tech Lead decide si no hay consenso
6. **Documentar**: ADR si es decisión arquitectónica

**Template para disagreements:**

```markdown
## 🤝 Disagreement Resolution

**Author's position**: [Descripción]
**Reviewer's position**: [Descripción]

**Data/Evidence**:
- [Link a docs]
- [Benchmark results]
- [Best practices]

**Proposed resolution**: [Solución propuesta]

**Decision**: [Decisión final y razonamiento]

**Learnings**: [Qué aprendimos de esta discusión]
```

---

## 9. Herramientas y Automatización

### 9.1. Herramientas de Review

| Categoría | Herramienta | Uso | Integración |
|-----------|-------------|-----|-------------|
| **Code Review Platform** | GitHub PRs, GitLab MRs | Review colaborativo | Native |
| **Automated Linting** | ESLint, Ruff, golangci-lint | Code quality | Pre-commit, CI |
| **Type Checking** | TypeScript, mypy | Type safety | CI |
| **Testing** | Jest, Pytest, Go test | Unit/integration tests | CI |
| **Security Scanning** | Snyk, Semgrep, CodeQL | Vulnerability detection | CI |
| **Code Quality** | SonarQube, CodeClimate | Complexity, duplication | CI |
| **Performance** | Lighthouse, k6 | Performance budgets | CI |
| **Accessibility** | axe-core, Lighthouse | WCAG compliance | CI |
| **Documentation** | TypeDoc, Sphinx | Auto-generated docs | CI |
| **AI Assistant** | GitHub Copilot, CodeRabbit | Suggestions, summaries | PR comments |

### 9.2. GitHub Actions para Review Automation

```yaml
# .github/workflows/code-review.yml
name: Automated Code Review

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint
      - run: npm run format:check
  
  type-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run type-check
  
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:integration
      - run: npm run test:coverage
  
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      - uses: github/codeql-action/init@v2
        with:
          languages: javascript, typescript, python, go
      - uses: github/codeql-action/analyze@v2
  
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
  
  accessibility:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dequelabs/axe-core-github-action@v1
        with:
          urls: |
            https://staging.hayate.io
            https://staging.hayate.io/equinos
            https://staging.hayate.io/adopcion
  
  pr-size-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check PR size
        uses: pascalgn/size-label-action@v0.5.2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          max_size: 400
          labels: 'size/large'
  
  auto-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: CodeRabbit AI Review
        uses: coderabbitai/ai-pr-reviewer@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

### 9.3. AI-Powered Review Assistance

**GitHub Copilot para reviews:**

```markdown
## 🤖 AI Review Summary

**Changes**: 15 files, 342 lines added, 89 lines removed

**Key changes**:
- Implemented Result pattern for error handling in EquinoService
- Added PQC hybrid signatures for document signing
- Updated tests for new error handling approach

**Potential issues**:
- ⚠️ Line 45: Consider using `const` instead of `let` for `equinoId`
- ⚠️ Line 78: This function could benefit from early return pattern
- ℹ️ Line 102: Good use of dependency injection

**Suggestions**:
- Consider adding a test for the edge case where microchip is null
- The error handling in `createEquino` could be simplified with the Result pattern

**Security**:
- ✅ No secrets detected
- ✅ Input validation present
- ✅ SQL injection prevention (parameterized queries)

**Performance**:
- ✅ No N+1 queries detected
- ✅ Caching implemented for frequent queries
```

---

## 10. Métricas de Calidad de Reviews

### 10.1. Métricas de Proceso

| Métrica | Target | Medición | Frecuencia |
|---------|--------|----------|------------|
| **PR Size** | < 400 líneas | GitHub API | Por PR |
| **Time to First Review** | < 24 horas | GitHub API | Por PR |
| **Time to Merge** | < 72 horas | GitHub API | Por PR |
| **Review Depth** | > 3 comentarios/PR | GitHub API | Por PR |
| **Approval Rate** | > 90% first-time | GitHub API | Mensual |
| **Re-work Rate** | < 20% (changes requested) | GitHub API | Mensual |
| **CI Pass Rate** | > 95% | CI/CD metrics | Mensual |
| **Bug Escape Rate** | < 5% (bugs en production) | Incident tracking | Mensual |

### 10.2. Métricas de Calidad de Código

| Métrica | Target | Herramienta | Frecuencia |
|---------|--------|-------------|------------|
| **Code Coverage** | > 85% | Jest/Pytest | Por PR |
| **Cyclomatic Complexity** | < 10 | SonarQube | Por PR |
| **Code Duplication** | < 3% | SonarQube | Por PR |
| **Technical Debt Ratio** | < 5% | SonarQube | Mensual |
| **Security Vulnerabilities** | 0 critical/high | Snyk/Semgrep | Por PR |
| **Accessibility Issues** | 0 WCAG AA violations | axe-core | Por PR |
| **Performance Regressions** | 0 | k6/Lighthouse | Por PR |

### 10.3. Dashboard de Métricas

```typescript
// scripts/review-metrics.ts
import { Octokit } from '@octokit/rest';

const octokit = new Octokit({
  auth: process.env.GITHUB_TOKEN
});

async function getReviewMetrics(repo: string, owner: string, days: number = 30) {
  const since = new Date();
  since.setDate(since.getDate() - days);
  
  const { data: pullRequests } = await octokit.pulls.list({
    owner,
    repo,
    state: 'closed',
    sort: 'updated',
    direction: 'desc',
    per_page: 100
  });
  
  const recentPRs = pullRequests.filter(pr => 
    new Date(pr.merged_at) >= since
  );
  
  const metrics = {
    totalPRs: recentPRs.length,
    avgPRSize: 0,
    avgTimeToFirstReview: 0,
    avgTimeToMerge: 0,
    avgCommentsPerPR: 0,
    approvalRate: 0,
    reworkRate: 0
  };
  
  for (const pr of recentPRs) {
    const { data: reviews } = await octokit.pulls.listReviews({
      owner,
      repo,
      pull_number: pr.number
    });
    
    const { data: comments } = await octokit.issues.listComments({
      owner,
      repo,
      issue_number: pr.number
    });
    
    metrics.avgPRSize += pr.additions + pr.deletions;
    metrics.avgCommentsPerPR += comments.length;
    
    if (reviews.length > 0) {
      const firstReview = reviews[0];
      const timeToFirstReview = 
        new Date(firstReview.submitted_at).getTime() - 
        new Date(pr.created_at).getTime();
      metrics.avgTimeToFirstReview += timeToFirstReview;
    }
    
    if (pr.merged_at) {
      const timeToMerge = 
        new Date(pr.merged_at).getTime() - 
        new Date(pr.created_at).getTime();
      metrics.avgTimeToMerge += timeToMerge;
    }
    
    const approvals = reviews.filter(r => r.state === 'APPROVED');
    if (approvals.length >= 2) {
      metrics.approvalRate++;
    }
    
    const changesRequested = reviews.filter(r => r.state === 'CHANGES_REQUESTED');
    if (changesRequested.length > 0) {
      metrics.reworkRate++;
    }
  }
  
  // Calculate averages
  metrics.avgPRSize /= recentPRs.length;
  metrics.avgTimeToFirstReview /= recentPRs.length;
  metrics.avgTimeToMerge /= recentPRs.length;
  metrics.avgCommentsPerPR /= recentPRs.length;
  metrics.approvalRate = (metrics.approvalRate / recentPRs.length) * 100;
  metrics.reworkRate = (metrics.reworkRate / recentPRs.length) * 100;
  
  return metrics;
}

// Usage
const metrics = await getReviewMetrics('hayate', 'hayate-org', 30);
console.log('Review Metrics (last 30 days):', metrics);
```

### 10.4. Reporte Mensual de Reviews

```markdown
# Code Review Metrics Report - Diciembre 2026

## Resumen
- **Total PRs**: 156
- **PRs Merged**: 142 (91%)
- **PRs Closed sin merge**: 14 (9%)

## Métricas de Proceso
- **PR Size promedio**: 287 líneas (target: < 400) ✅
- **Time to First Review**: 18 horas (target: < 24h) ✅
- **Time to Merge**: 52 horas (target: < 72h) ✅
- **Comments per PR**: 4.2 (target: > 3) ✅
- **Approval Rate**: 94% (target: > 90%) ✅
- **Re-work Rate**: 15% (target: < 20%) ✅

## Métricas de Calidad
- **Code Coverage**: 89% (target: > 85%) ✅
- **Security Vulnerabilities**: 0 critical/high ✅
- **Accessibility Issues**: 2 minor (target: 0) ⚠️
- **Performance Regressions**: 0 ✅

## Top Contributors
1. **Gastón Ruiz**: 23 PRs merged, 45 reviews
2. **María González**: 19 PRs merged, 38 reviews
3. **Carlos López**: 17 PRs merged, 32 reviews

## Areas de Mejora
- **Accessibility**: 2 issues menores en componentes de formulario
- **PR Size**: 3 PRs excedieron 400 líneas (necesitan ser split)
- **Review Time**: 2 PRs tardaron > 48h en primer review

## Action Items
- [ ] Workshop de accessibility para equipo de frontend
- [ ] Recordatorio de split PRs grandes en team meeting
- [ ] Rotación de reviewers para distribuir carga
```

---

## 11. Anti-Patterns de Review

### 11.1. Anti-Patterns del Author

| Anti-Pattern | Descripción | Impacto | Solución |
|--------------|-------------|---------|----------|
| **PR Dump** | PR gigante con múltiples cambios no relacionados | Imposible de revisar | Split en PRs pequeños y focados |
| **No Description** | PR sin descripción o contexto | Reviewer pierde tiempo | Usar PR template |
| **Ignore Feedback** | No responder a comentarios de review | Bloquea merge, genera frustración | Responder en < 24h |
| **Defensive** | Tomar feedback personalmente | Cultura tóxica | Adoptar mindset de aprendizaje |
| **Bikeshedding** | Discutir detalles triviales en lugar de lo importante | Pierde tiempo del equipo | Focus en lo crítico |
| **Rubber Stamp** | Approve sin revisar realmente | Bugs llegan a production | Review thorough |
| **LGTM Only** | "Looks Good To Me" sin comentarios | No aporta valor | Dar feedback específico |

### 11.2. Anti-Patterns del Reviewer

| Anti-Pattern | Descripción | Impacto | Solución |
|--------------|-------------|---------|----------|
| **Nitpick Overload** | Múltiples comentarios sobre detalles menores | Frustra al author | Group nits en un solo comentario |
| **Blocking Without Reason** | Request changes sin explicar por qué | Confunde al author | Siempre explicar el "por qué" |
| **Scope Creep** | Pedir cambios fuera del scope del PR | Delaya merge | Sugerir PR separado |
| **Perfectionism** | Pedir cambios perfectos antes de merge | Parálisis por análisis | Balance entre perfecto y bueno |
| **Slow Review** | Tardar días en revisar | Bloquea al author y al equipo | Timebox 24-48h |
| **Inconsistent Standards** | Aplicar standards diferentes a diferentes authors | Injusticia y confusión | Usar checklists objetivos |
| **Personal Attacks** | Comentarios sobre la persona, no el código | Cultura tóxica | Focus en el código, nunca en la persona |

### 11.3. Ejemplos de Anti-Patterns

**❌ PR Dump:**

```markdown
# Título: "Actualización varios cambios"

## Descripción:
"Hice varios cambios"

## Cambios:
- 47 archivos modificados
- 2,340 líneas agregadas
- 891 líneas eliminadas
- Incluye: nueva feature, bugfix, refactoring, y actualización de dependencies
```

**✅ PR Focado:**

```markdown
# Título: "feat(uma): implementar patrón Result para manejo de errores"

## Descripción:
"Implementa el patrón Result<T, E> en EquinoService para manejo explícito 
de errores de dominio, reemplazando el uso de excepciones."

## Cambios:
- 8 archivos modificados
- 234 líneas agregadas
- 89 líneas eliminadas
- Scope: Solo EquinoService y tests relacionados
```

**❌ Nitpick Overload:**

```markdown
## Review Comments (15 comentarios):
1. "Nit: usar const en lugar de let aquí"
2. "Nit: agregar espacio después de coma"
3. "Nit: renombrar variable x a equinoId"
4. "Nit: cambiar orden de imports"
5. "Nit: agregar punto y coma"
... (10 más)
```

**✅ Feedback Focado:**

```markdown
## Review Comments (3 comentarios):
1. "🔒 **Security**: Esta query es vulnerable a SQL injection. Te sugiero 
   usar parameterized queries. [código de ejemplo]"
2. "💡 **Suggestion**: Considera usar el patrón Result aquí para manejo 
   de errores más explícito. [código de ejemplo]"
3. "📝 **Documentation**: ¿Podrías agregar JSDoc a esta función pública? 
   Ayudaría a otros desarrolladores."

**Nits** (agrupados):
- Line 23: `const` en lugar de `let`
- Line 45: espacio después de coma
- Line 67: renombrar `x` a `equinoId`
```

---

## 12. ADRs de Code Review

### 12.1. ADR-CR-001: PR Size Limit de 400 Líneas

- **Estado**: Aceptado
- **Contexto**: PRs grandes son difíciles de revisar thoroughly, generan fatiga de review y aumentan el riesgo de bugs.
- **Decisión**: Máximo 400 líneas de cambio por PR (additions + deletions).
- **Consecuencias**:
  - ✅ Reviews más thorough y rápidos
  - ✅ Menor riesgo de bugs
  - ✅ Easier to revert si hay problemas
  - ⚠️ Requiere disciplina de split de features grandes
  - ⚠️ Puede generar más PRs para una misma feature
  - ⚠️ Necesita excepción process para cambios inevitables grandes

### 12.2. ADR-CR-002: Mandatory 2 Approvals Before Merge

- **Estado**: Aceptado
- **Contexto**: Un solo reviewer puede pasar por alto issues críticos.
- **Decisión**: Requiere mínimo 2 approvals antes de merge, con al menos un reviewer senior.
- **Consecuencias**:
  - ✅ Mayor calidad de código
  - ✅ Knowledge sharing entre equipo
  - ✅ Reducción de bus factor
  - ⚠️ Puede delayar merges si reviewers no están disponibles
  - ⚠️ Requiere proceso de escalación para urgencias
  - ⚠️ Necesita rotation de reviewers para evitar bottlenecks

### 12.3. ADR-CR-003: Blameless Review Culture

- **Estado**: Aceptado
- **Contexto**: Cultura punitiva inhibe la transparencia y el aprendizaje.
- **Decisión**: Implementar cultura blameless donde el foco está en el código y el sistema, no en la persona.
- **Consecuencias**:
  - ✅ Mayor psychological safety
  - ✅ Más feedback honesto y constructivo
  - ✅ Mejor aprendizaje y crecimiento del equipo
  - ⚠️ Requiere cambio cultural significativo
  - ⚠️ Necesita training y modelado de comportamiento por líderes
  - ⚠️ Puede ser malinterpretado como falta de accountability

### 12.4. ADR-CR-004: Automated Checks Before Human Review

- **Estado**: Aceptado
- **Contexto**: Reviewers humanos no deberían gastar tiempo en issues que herramientas automáticas pueden detectar.
- **Decisión**: Todos los checks automatizados (linting, tests, security, performance) deben pasar antes de solicitar review humano.
- **Consecuencias**:
  - ✅ Reviewers focados en lógica de negocio y arquitectura
  - ✅ Menos tiempo en reviews
  - ✅ Consistency en code quality
  - ⚠️ Requiere configuración y mantenimiento de herramientas
  - ⚠️ Puede generar false positives que necesitan tuning
  - ⚠️ Necesita balance entre strictness y developer experience

### 12.5. ADR-CR-005: Security Checklist Obligatorio para Cambios Críticos

- **Estado**: Aceptado
- **Contexto**: Cambios en código crítico (auth, crypto, payments, PII) requieren review de seguridad explícito.
- **Decisión**: Security checklist obligatorio + approval de security team para cambios en módulos críticos.
- **Consecuencias**:
  - ✅ Mayor seguridad en código crítico
  - ✅ Compliance con regulaciones (GDPR, PCI-DSS)
  - ✅ Detección temprana de vulnerabilidades
  - ⚠️ Puede delayar merges de cambios críticos
  - ⚠️ Requiere security team disponible
  - ⚠️ Necesita definición clara de qué es "crítico"

### 12.6. ADR-CR-006: Timeboxed Reviews (24-48h)

- **Estado**: Aceptado
- **Contexto**: Reviews que tardan días bloquean el trabajo del author y delayan delivery.
- **Decisión**: Máximo 24h para primer review, 48h para merge. Escalación automática si se excede.
- **Consecuencias**:
  - ✅ Faster delivery
  - ✅ Mejor developer experience
  - ✅ Menos context switching para authors
  - ⚠️ Requiere disponibilidad de reviewers
  - ⚠️ Puede generar reviews superficiales si hay presión de tiempo
  - ⚠️ Necesita rotation y backup de reviewers

### 12.7. ADR-CR-007: AI-Assisted Reviews con Supervisión Humana

- **Estado**: Aceptado
- **Contexto**: AI tools pueden ayudar con reviews rutinarios, pero no reemplazan el juicio humano.
- **Decisión**: Usar AI (GitHub Copilot, CodeRabbit) para sugerencias automáticas, pero siempre con supervisión y aprobación humana.
- **Consecuencias**:
  - ✅ Faster reviews para cambios rutinarios
  - ✅ Detección de issues que humanos pueden pasar por alto
  - ✅ Consistency en aplicación de standards
  - ⚠️ AI puede generar false positives
  - ⚠️ Requiere validación humana de sugerencias
  - ⚠️ No reemplaza understanding de contexto de negocio

---

## 13. Referencias Cruzadas

### 13.1. Documentos Relacionados

| Documento | Ubicación | Relación |
|-----------|-----------|----------|
| **Coding Standards** | `00_Global/E_Calidad_Diseño/Coding_Standards.md` | Standards que se revisan |
| **API Design Standards** | `00_Global/E_Calidad_Diseño/API_Design_Standards.md` | API reviews |
| **Testing Strategy** | `00_Global/E_Calidad_Diseño/Testing_Strategy.md` | Testing reviews |
| **Security Threat Model** | `00_Global/C_Seguridad_Datos/Security_Threat_Model.md` | Security reviews |
| **Integration Guide** | `00_Global/D_Operaciones/Integration_Guide.md` | CI/CD integration |
| **Observability Strategy** | `00_Global/E_Calidad_Diseño/Observability_Strategy.md` | Logging reviews |

### 13.2. Estándares y Frameworks Externos

| Estándar/Framework | Organización | URL | Aplicación |
|--------------------|--------------|-----|------------|
| **Google Engineering Practices** | Google | https://google.github.io/eng-practices/ | Code review best practices |
| **Atlassian Code Review Guide** | Atlassian | https://www.atlassian.com/agile/software-development/code-reviews | Review process |
| **OWASP Code Review Guide** | OWASP | https://owasp.org/www-project-code-review-guide/ | Security reviews |
| **Clean Code** | Robert C. Martin | https://www.oreilly.com/library/view/clean-code/9780136083238/ | Code quality |
| **The Art of Readable Code** | Dustin Boswell | https://www.oreilly.com/library/view/the-art-of/9781449318482/ | Readability |
| **Conventional Commits** | Conventional Commits | https://www.conventionalcommits.org/ | Commit messages |
| **Semantic Versioning** | SemVer | https://semver.org/ | Versioning |

### 13.3. Herramientas Recomendadas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| **Code Review Platform** | GitHub PRs, GitLab MRs, Bitbucket | Collaborative review |
| **AI Assistant** | GitHub Copilot, CodeRabbit, Sourcery | Automated suggestions |
| **Linting** | ESLint, Ruff, golangci-lint | Code quality |
| **Security** | Snyk, Semgrep, CodeQL | Vulnerability detection |
| **Quality** | SonarQube, CodeClimate | Complexity, duplication |
| **Testing** | Jest, Pytest, Go test | Unit/integration tests |
| **Performance** | Lighthouse, k6 | Performance budgets |
| **Accessibility** | axe-core, Lighthouse | WCAG compliance |
| **Documentation** | TypeDoc, Sphinx | Auto-generated docs |
| **Metrics** | GitHub Insights, GitLab Analytics | Review metrics |

---

## 📝 Historial de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-12-10 | Gastón Ruiz | Creación inicial de Code Review Guidelines con principios, proceso, roles, checklists, DoD, cultura, herramientas, métricas, anti-patterns y 7 ADRs |

---

## 📎 Anexos

- **Anexo A:** PR Template (`00_Global/E_Calidad_Diseño/Code_Review/PR_Template.md`)
- **Anexo B:** Review Checklist Templates (`00_Global/E_Calidad_Diseño/Code_Review/Checklists/`)
- **Anexo C:** CODEOWNERS Configuration (`00_Global/E_Calidad_Diseño/Code_Review/CODEOWNERS`)
- **Anexo D:** GitHub Actions for Review Automation (`00_Global/E_Calidad_Diseño/Code_Review/GitHub_Actions/`)
- **Anexo E:** Review Metrics Dashboard (`00_Global/E_Calidad_Diseño/Code_Review/Metrics_Dashboard.md`)
- **Anexo F:** Blameless Culture Guide (`00_Global/E_Calidad_Diseño/Code_Review/Blameless_Culture.md`)
- **Anexo G:** Security Review Checklist (`00_Global/E_Calidad_Diseño/Code_Review/Security_Checklist.md`)
- **Anexo H:** Google Engineering Practices Documentation (`https://google.github.io/eng-practices/review/`)
- **Anexo I:** Atlassian Code Review Guide (`https://www.atlassian.com/agile/software-development/code-reviews`)
- **Anexo J:** OWASP Code Review Guide (`https://owasp.org/www-project-code-review-guide/`)

---

<div align="center">
<i>疾風 — "Viento veloz" — Code review como pilar de calidad y aprendizaje en HAYATE</i>
</div>

<div align="center">
<i>Documento perteneciente al proyecto HAYATE — Nivel: Premium Enterprise</i>
</div>

<div align="center">
<i>🔍 Este documento contiene las guías de code review. Acceso obligatorio para todos los desarrolladores y reviewers.</i>
</div>