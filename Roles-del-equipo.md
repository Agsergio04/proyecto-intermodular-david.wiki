<html>
<body>
# </html>Roles del Equipo - PrepáraT

## Introducción

El proyecto PrepáraT implementa un **sistema de roles rotativos** para fomentar el desarrollo de habilidades transversales, evitar cuellos de botella en el conocimiento y mejorar el ownership del equipo.

Cada sprint (1 semana), los roles técnicos rotan entre los 2 miembros del equipo de desarrollo.

---

## Roles Fijos

### Product Owner
**Representante:** Profesor/Tutor del proyecto  
**Duración:** Todo el proyecto (6 sprints)

#### Responsabilidades
- ✅ Definir y comunicar la visión del producto
- ✅ Gestionar y priorizar el Product Backlog
- ✅ Definir criterios de aceptación de historias de usuario
- ✅ Validar entregables en Sprint Reviews
- ✅ Tomar decisiones sobre scope y funcionalidades
- ✅ Representar las necesidades del cliente/usuario final

#### Disponibilidad
- **Reuniones semanales:** Viernes 4:00 PM (Sprint Review)
- **Email:** Disponible para consultas urgentes
- **Decisiones:** Tiempo de respuesta <24h

---

## 🔄 Roles Rotativos

El equipo de desarrollo (2 personas) rota entre 4 roles cada sprint:

1. **Scrum Master** - Facilitador del proceso
2. **Tech Lead** - Líder técnico
3. **QA Lead** - Líder de calidad
4. **DevOps Lead** - Líder de infraestructura

---

## 📊 Tabla de Rotación de Roles por Sprint

| Sprint | Período | Scrum Master | Tech Lead | QA Lead | DevOps Lead |
|--------|---------|--------------|-----------|---------|-------------|
| **Sprint 1** | 31/10 - 6/11 | **@Agsergio04** | **@Agsergio04** | @pablitoclavito04 | **@Agsergio04** |
| **Sprint 2** | 7/11 - 13/11 | @pablitoclavito04 | **@Agsergio04** | @pablitoclavito04 | **@Agsergio04** |
| **Sprint 3** | 14/11 - 20/11 | **@Agsergio04** | @pablitoclavito04 | **@Agsergio04** | @pablitoclavito04 |
| **Sprint 4** | 21/11 - 27/11 | @pablitoclavito04 | **@Agsergio04** | @pablitoclavito04 | **@Agsergio04** |
| **Sprint 5** | 28/11 - 4/12 | **@Agsergio04** | @pablitoclavito04 | **@Agsergio04** | @pablitoclavito04 |
| **Sprint 6** | 5/12 - 11/12 | @pablitoclavito04 | **@Agsergio04** | @pablitoclavito04 | **@Agsergio04** |

**Leyenda:**
- **Negrita:** Rol asumido por ese miembro en ese sprint
- Los 4 roles se distribuyen entre 2 personas, por lo que algunos miembros asumen múltiples roles

---

## 📋 Responsabilidades Detalladas por Rol

### 🎯 Scrum Master

#### Responsable de: Proceso Scrum y facilitación

**Tareas diarias:**
- ✅ **ACTUALIZAR GITHUB PROJECTS DIARIAMENTE** antes de 10:00 AM CET
  - Mover tarjetas entre columnas según progreso real
  - Actualizar estimaciones si tareas toman más/menos tiempo del previsto
  - Crear Issues para impedimentos encontrados
- ✅ Facilitar Daily Standups (formato async en GitHub Issues)
- ✅ Identificar y remover impedimentos del equipo
- ✅ Asegurar que se cumplen ceremonias Scrum (Planning, Review, Retro)

**Tareas semanales:**
- ✅ Preparar y facilitar Sprint Planning (Lunes 10:00 AM)
- ✅ Preparar y facilitar Sprint Review (Viernes 4:00 PM)
- ✅ Preparar y facilitar Sprint Retrospective (Viernes 5:00 PM)
- ✅ Calcular velocidad del sprint al finalizar
- ✅ Actualizar documento `/docs/recursos.md` con métricas del sprint

**Tareas por sprint:**
- ✅ Gestionar riesgos temporales con buffer de tiempo
- ✅ Identificar dependencias entre tareas
- ✅ Coordinar con Product Owner para priorización

**Entregables del rol:**
| Entregable | Frecuencia | Ubicación |
|------------|------------|-----------|
| GitHub Projects actualizado | Diaria | https://github.com/users/Agsergio04/projects/1 |
| Velocidad del sprint | Por sprint | `/docs/recursos.md` |
| Acta de Retrospectiva | Por sprint | GitHub Issue "Retrospectiva Sprint X" |
| Riesgos identificados | Por sprint | `/docs/recursos.md` |

**Tiempo estimado:** 5-7 horas/sprint

---

### 💻 Tech Lead

#### Responsable de: Calidad técnica y decisiones arquitectónicas

**Tareas diarias:**
- ✅ Revisar **TODOS** los Pull Requests antes de merge
  - Verificar calidad del código (ESLint, Prettier)
  - Asegurar que sigue convenciones del proyecto
  - Validar que no hay warnings ni errores
  - Aprobar o solicitar cambios con feedback constructivo
- ✅ Resolver dudas técnicas del equipo
- ✅ Asegurar estándares de código (naming, estructura, patterns)

**Tareas semanales:**
- ✅ Tomar decisiones arquitectónicas importantes (consultar con equipo)
- ✅ Revisar diseño de base de datos para nuevas features
- ✅ Definir estructura de componentes React
- ✅ Revisar integraciones con APIs externas (OpenAI, PayPal, etc.)

**Tareas por sprint:**
- ✅ Refactoring de código cuando sea necesario
- ✅ Identificar y documentar deuda técnica
- ✅ Proponer mejoras de arquitectura en Retrospectiva

**Criterios de aprobación de PR:**
1. ✅ Código sigue convenciones del proyecto
2. ✅ Tests pasando (>80% cobertura si aplica)
3. ✅ Sin warnings o errores en consola
4. ✅ JSDoc completo para funciones nuevas
5. ✅ Sin vulnerabilidades de seguridad detectadas
6. ✅ Código revisado y aprobado

**Entregables del rol:**
| Entregable | Frecuencia | Ubicación |
|------------|------------|-----------|
| Code Reviews | Por PR | Comentarios en GitHub |
| Decisiones arquitectónicas | Según necesidad | GitHub Discussions |
| Refactoring proposals | Por sprint | GitHub Issues |

**Tiempo estimado:** 4-6 horas/sprint

---

### 🧪 QA Lead

#### Responsable de: Calidad del producto y testing

**Tareas diarias:**
- ✅ Ejecutar pruebas manuales de funcionalidades nuevas
- ✅ Documentar bugs encontrados en GitHub Issues con:
  - Pasos para reproducir
  - Resultado esperado vs. resultado actual
  - Screenshots/videos si aplica
  - Severidad (Crítica, Alta, Media, Baja)
- ✅ Validar que bugs reportados están resueltos

**Tareas semanales:**
- ✅ Planificar estrategia de testing para el sprint
- ✅ Crear y mantener casos de prueba (Test Cases)
- ✅ Ejecutar testing de regresión antes de Sprint Review
- ✅ Validar criterios de aceptación de todas las tareas "Done"

**Tareas por sprint:**
- ✅ Testing end-to-end de flujos completos
- ✅ Verificar accesibilidad y UX
- ✅ Testing en múltiples navegadores (Chrome, Firefox, Safari)
- ✅ Testing responsive (mobile, tablet, desktop)
- ✅ Crear reporte de bugs encontrados

**Tipos de testing ejecutados:**
| Tipo | Descripción | Frecuencia |
|------|-------------|------------|
| **Funcional** | Verifica que features funcionan según criterios | Por tarea |
| **Regresión** | Verifica que cambios no rompieron funcionalidad existente | Por sprint |
| **Exploratorio** | Buscar bugs no obvios, edge cases | Semanal |
| **Usabilidad** | UX, navegación, accesibilidad | Por sprint |
| **Performance** | Tiempos de carga, optimización | Sprint 5-6 |

**Entregables del rol:**
| Entregable | Frecuencia | Ubicación |
|------------|------------|-----------|
| Plan de testing | Por sprint | GitHub Issue "Testing Plan Sprint X" |
| Bugs documentados | Diaria | GitHub Issues con label `bug` |
| Reporte de bugs | Por sprint | `/docs/qa-reports/sprint-X.md` |
| Validación de criterios | Por tarea | Comentario en Issue |

**Tiempo estimado:** 5-8 horas/sprint

---

### 🚀 DevOps Lead

#### Responsable de: Infraestructura, deploy y CI/CD

**Tareas diarias:**
- ✅ Monitorizar estado de infraestructura (Docker, MongoDB)
- ✅ Revisar logs de errores en backend
- ✅ Verificar que servicios externos están funcionando (OpenAI, MongoDB Atlas)

**Tareas semanales:**
- ✅ Gestionar deployments a staging (cuando esté configurado)
- ✅ Mantener variables de entorno (.env) actualizadas
- ✅ Gestionar backups de base de datos
- ✅ Optimizar Dockerfiles si es necesario

**Tareas por sprint:**
- ✅ Configurar y mantener CI/CD pipelines (GitHub Actions) - Sprint 6
- ✅ Deploy a producción - Sprint 6
- ✅ Configurar monitoreo y alertas
- ✅ Documentar proceso de deployment

**Herramientas gestionadas:**
| Herramienta | Uso | Responsabilidad |
|-------------|-----|-----------------|
| **Docker** | Contenedorización | Optimizar Dockerfiles, docker-compose |
| **MongoDB Atlas** | Base de datos | Backups, monitoreo, performance |
| **GitHub Actions** | CI/CD | Configurar workflows, troubleshooting |
| **Vercel/Railway** | Hosting | Deploy frontend/backend |
| **.env files** | Configuración | Gestionar secretos, variables |

**Entregables del rol:**
| Entregable | Frecuencia | Ubicación |
|------------|------------|-----------|
| Backups de BD | Semanal | MongoDB Atlas |
| Documentación deployment | Por sprint | `/docs/deployment.md` |
| CI/CD pipeline | Sprint 6 | `.github/workflows/` |
| Monitoreo configurado | Sprint 6 | Dashboard (Grafana/Datadog) |

**Tiempo estimado:** 3-5 horas/sprint (aumenta en Sprint 6)

---

## 🎯 Matriz de Responsabilidades (RACI)

**Leyenda:**
- **R** (Responsible): Responsable de ejecutar la tarea
- **A** (Accountable): Responsable final/aprobador
- **C** (Consulted): Consultado antes de tomar decisión
- **I** (Informed): Informado del resultado

| Tarea | Scrum Master | Tech Lead | QA Lead | DevOps Lead | Ambos Devs | Product Owner |
|-------|--------------|-----------|---------|-------------|------------|---------------|
| **Actualizar GitHub Projects** | **R** | C | I | I | I | I |
| **Code Reviews** | C | **R** | I | C | A | I |
| **Testing Manual** | I | C | **R** | I | A | I |
| **Deployments** | C | C | I | **R** | I | I |
| **Daily Standups** | **R** | A | A | A | A | I |
| **Sprint Planning** | **R** | C | C | C | A | **A** |
| **Sprint Review** | **R** | A | A | A | A | **A** |
| **Sprint Retrospective** | **R** | A | A | A | A | I |
| **Documentación técnica** | C | C | C | C | **R** | I |
| **Gestión de Riesgos** | **R** | C | C | C | I | C |
| **Decisiones arquitectura** | C | **A** | I | C | C | C |
| **Crear/cerrar Issues** | A | C | **R** | C | **R** | C |
| **Priorizar Backlog** | C | I | I | I | I | **A** |
| **Validar entregables** | I | C | **R** | I | A | **A** |
| **Gestionar infraestructura** | I | C | I | **R** | I | I |

---

## 📈 Beneficios de la Rotación de Roles

### Para el Equipo
✅ **Conocimiento transversal**: Todos conocen todas las áreas del proyecto  
✅ **Reducción de riesgos**: No hay "single point of failure" en conocimiento  
✅ **Mejor colaboración**: Empatía al entender responsabilidades de otros roles  
✅ **Autonomía**: Capacidad de resolver problemas sin depender de un único experto

### Para el Proyecto
✅ **Continuidad**: Proyecto puede avanzar si un miembro no está disponible  
✅ **Calidad**: Múltiples perspectivas en code reviews y decisiones  
✅ **Innovación**: Diferentes enfoques según quien lidera técnicamente  
✅ **Documentación**: Mejor documentación al cambiar de contexto

### Para los Desarrolladores
✅ **Desarrollo profesional**: Habilidades más amplias (full-stack real)  
✅ **Experiencia**: Práctica en roles de liderazgo  
✅ **Motivación**: Variedad previene monotonía  
✅ **CV**: Experiencia demostrable en múltiples roles

---

## 📊 Tracking de Roles

### Dashboard de Responsabilidades Actual

**Sprint 3 (14/11 - 20/11):**

| Responsabilidad | Responsable | Estado |
|-----------------|-------------|--------|
| Actualizar GitHub Projects | [@Agsergio04](https://github.com/Agsergio04) (SM) | ✅ Actualizado diariamente |
| Code Reviews | @pablitoclavito04 (TL) | ✅ <24h turnaround |
| Testing de nuevas features | @Agsergio04 (QA) | 🔄 En progreso |
| Monitoreo infraestructura | @pablitoclavito04 (DevOps) | ✅ Sin issues |

---

## 🔄 Proceso de Handover (Traspaso de Rol)

Al final de cada sprint, el rol se traspasa al siguiente responsable:

### Checklist de Handover

**Scrum Master → Nuevo Scrum Master:**
- [ ] Transferir acceso a GitHub Projects (si necesario)
- [ ] Compartir plantilla de Daily Standup
- [ ] Explicar impedimentos actuales no resueltos
- [ ] Compartir calendario de ceremonias

**Tech Lead → Nuevo Tech Lead:**
- [ ] Revisar PRs pendientes de merge
- [ ] Compartir decisiones arquitectónicas recientes
- [ ] Explicar deuda técnica identificada
- [ ] Transferir conocimiento de integraciones críticas

**QA Lead → Nuevo QA Lead:**
- [ ] Compartir casos de prueba actuales
- [ ] Transferir bugs abiertos y en progreso
- [ ] Explicar áreas que necesitan más testing
- [ ] Compartir accesos a herramientas de testing

**DevOps Lead → Nuevo DevOps Lead:**
- [ ] Compartir credenciales necesarias (.env, MongoDB, etc.)
- [ ] Explicar estado de infraestructura
- [ ] Transferir responsabilidad de backups
- [ ] Documentar cambios recientes en deployment

**Tiempo estimado de handover:** 30 minutos por rol (en Retrospectiva)

---

## 👤 Perfiles de los Miembros del Equipo

### Sergio García (@Agsergio04)

**Rol principal:** Full-Stack Developer con especialización Backend/DevOps

**Especialización:**
- ✅ Backend con Node.js, Express, MongoDB
- ✅ DevOps: Docker, CI/CD, infraestructura
- ✅ Integraciones con APIs externas (OpenAI, PayPal)
- ✅ Diseño de base de datos

**Fortalezas:**
- Experiencia con arquitecturas escalables
- Conocimiento profundo de MongoDB y Mongoose
- Habilidad para optimizar performance backend

**Áreas de mejora identificadas:**
- Testing automatizado (E2E con Cypress)
- Frontend avanzado (animaciones, UX compleja)

**GitHub:** [@Agsergio04](https://github.com/Agsergio04)  
**Email:** sergio.garcia@preparat.com

---

### Pablo Sanz ([@pablitoclavito04](https://github.com/pablitoclavito04))

**Rol principal:** Full-Stack Developer con especialización Frontend/UI-UX

**Especialización:**
- ✅ Frontend con React, hooks, state management (Zustand)
- ✅ UI/UX: Diseño responsive, accesibilidad, Figma
- ✅ Testing: Testing manual exhaustivo, QA mindset
- ✅ Internacionalización (i18next)

**Fortalezas:**
- Excelente sentido de UX y diseño visual
- Habilidad para crear interfaces intuitivas
- Testing manual meticuloso

**Áreas de mejora identificadas:**
- Backend: Diseño de APIs REST
- DevOps: Docker, CI/CD pipelines

**GitHub:** [@pablitoclavito04](https://github.com/pablitoclavito04)  
**Email:** pablo.sanz@preparat.com

---

## 📞 Canales de Comunicación por Rol

| Rol | Canal Principal | Urgencias |
|-----|----------------|-----------|
| **Scrum Master** | GitHub Projects + Discord #standup | Discord DM |
| **Tech Lead** | GitHub PR Comments + Discord #tech | Discord DM |
| **QA Lead** | GitHub Issues (bugs) + Discord #qa | Discord DM |
| **DevOps Lead** | Discord #devops + Email | Teléfono (outages) |
| **Product Owner** | Email + Reuniones semanales | Email urgente |

---

## 🎓 Aprendizajes de la Rotación

### Sprint 1 → Sprint 2
**@pablitoclavito04 asume Scrum Master por primera vez:**
- ✅ Aprendió a facilitar ceremonias efectivamente
- ✅ Mejoró visión global del proyecto
- ⚠️ Dificultad inicial con cálculo de velocidad (resuelto con documentación)

**@Agsergio04 continúa como Tech Lead:**
- ✅ Refinó criterios de code review
- ✅ Definió estándares de código más claros
- ✅ Implementó pre-commit hooks

### Sprint 2 → Sprint 3
**@Agsergio04 asume Scrum Master + QA Lead:**
- ✅ Mayor consciencia de calidad al hacer ambos roles
- ✅ Identificó bugs temprano en desarrollo
- ⚠️ Carga de trabajo alta (mitigado con mejor organización)

**@pablitoclavito04 asume Tech Lead + DevOps Lead:**
- ✅ Aprendió sobre infraestructura y deployment
- ✅ Mejoró conocimiento de Docker
- ✅ Primeras experiencias con decisiones arquitectónicas

---

## 📚 Recursos para Cada Rol

### Scrum Master
- 📖 [[Scrum Guide Oficial](https://scrumguides.org/)](https://scrumguides.org/)
- 📖 [[GitHub Projects Documentation](https://docs.github.com/en/issues/planning-and-tracking-with-projects)](https://docs.github.com/en/issues/planning-and-tracking-with-projects)
- 📄 Plantillas en `/docs/templates/scrum-master/`

### Tech Lead
- 📖 [[Google Engineering Practices - Code Review](https://google.github.io/eng-practices/review/)](https://google.github.io/eng-practices/review/)
- 📖 [[Clean Code Principles](https://github.com/ryanmcdermott/clean-code-javascript)](https://github.com/ryanmcdermott/clean-code-javascript)
- 📄 Convenciones del proyecto en `/docs/code-conventions.md`

### QA Lead
- 📖 [[WebAIM - Web Accessibility](https://webaim.org/)](https://webaim.org/)
- 📖 [[Testing Best Practices](https://testingjavascript.com/)](https://testingjavascript.com/)
- 📄 Test Cases en `/docs/test-cases/`

### DevOps Lead
- 📖 [[Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)](https://docs.docker.com/develop/dev-best-practices/)
- 📖 [[GitHub Actions Documentation](https://docs.github.com/en/actions)](https://docs.github.com/en/actions)
- 📄 Deployment guide en `/docs/deployment.md`

---

## ✅ Checklist de Responsabilidades por Rol

### Scrum Master - Daily Checklist
- [ ] Leer todos los Daily Standups antes de 10:00 AM
- [ ] Actualizar GitHub Projects según progreso
- [ ] Identificar impedimentos y trabajar en removerlos
- [ ] Verificar que tareas en "In Review" avanzan

### Tech Lead - PR Review Checklist
- [ ] Código sigue convenciones del proyecto
- [ ] Tests pasando
- [ ] Sin warnings en consola
- [ ] JSDoc completo
- [ ] Sin vulnerabilidades de seguridad
- [ ] Aprobar o solicitar cambios

### QA Lead - Testing Checklist
- [ ] Funcionalidad cumple criterios de aceptación
- [ ] Testeado en Chrome, Firefox, Safari
- [ ] Responsive en mobile, tablet, desktop
- [ ] Sin errores en consola
- [ ] Accesibilidad básica verificada
- [ ] Documentar bugs encontrados

### DevOps Lead - Daily Checklist
- [ ] Verificar estado de contenedores Docker
- [ ] Revisar logs de backend para errores
- [ ] Verificar conectividad con MongoDB Atlas
- [ ] Monitorear uso de APIs externas (costos)
- [ ] Verificar backups programados

---

**Última actualización:** 11 de diciembre de 2024
</body>