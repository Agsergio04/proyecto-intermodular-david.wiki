<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Metodología SCRUM - PrepáraT</h1>
<h2>Introducción</h2>
<p>El proyecto <strong>PrepáraT (InterviewAI)</strong> se ha desarrollado siguiendo la metodología <strong>SCRUM</strong>, un marco de trabajo ágil que permite entregar valor de forma iterativa e incremental mediante sprints de duración fija.</p>
<hr>
<h2>📋 ¿Qué es SCRUM?</h2>
<p><strong>SCRUM</strong> es un marco de trabajo ágil para gestión de proyectos que se basa en:</p>
<ul>
<li>✅ <strong>Iteraciones cortas</strong> (sprints de 1-4 semanas)</li>
<li>✅ <strong>Equipos autoorganizados</strong> y multifuncionales</li>
<li>✅ <strong>Entrega incremental</strong> de valor</li>
<li>✅ <strong>Mejora continua</strong> mediante retrospectivas</li>
<li>✅ <strong>Transparencia, inspección y adaptación</strong></li>
</ul>
<hr>
<h2>🎯 Implementación de SCRUM en PrepáraT</h2>
<h3>Parámetros de Nuestro SCRUM</h3>

Parámetro | Valor en PrepáraT
-- | --
Duración de Sprint | 1 semana (7 días naturales)
Número de Sprints | 6 sprints
Duración Total | 6 semanas (31/10/2024 - 11/12/2024)
Tamaño del Equipo | 2 desarrolladores full-stack
Horas por Sprint | ~30-40 horas/sprint (varía según complejidad)
Velocidad Promedio | 34-36 Story Points/sprint


<p><strong>Acciones de Mejora Sprint 3:</strong></p>
<ol>
<li>✅ Crear colección Postman para API endpoints</li>
<li>✅ Implementar pre-commit hook para ESLint</li>
<li>✅ Daily standups máximo 10 minutos</li>
</ol>
<p><strong>Seguimiento:</strong></p>
<ul>
<li>Acciones se convierten en tareas del Sprint Backlog del próximo sprint</li>
<li>Se revisan en la siguiente Retrospective para validar implementación</li>
</ul>
<hr>
<h2>📊 Artefactos de SCRUM</h2>
<h3>1. Product Backlog</h3>
<p><strong>Definición:</strong> Lista priorizada de todas las funcionalidades, mejoras y bugs del producto.</p>
<p><strong>Ubicación:</strong> GitHub Projects - Columna "Backlog"<br>
<strong>Responsable:</strong> Product Owner (con input del equipo)</p>
<p><strong>Formato de Items:</strong></p>
<pre><code class="language-markdown">**Título:** Como [rol], quiero [funcionalidad] para [beneficio]

**Descripción:**
- Criterios de aceptación claros
- Estimación en Story Points
- Prioridad (Crítica, Alta, Media, Baja)
- Categoría (Backend, Frontend, DevOps, etc.)

**Ejemplo:**
Título: Como usuario, quiero recibir feedback detallado después de cada respuesta para mejorar mi rendimiento

Criterios de aceptación:
- [ ] Feedback aparece inmediatamente después de responder
- [ ] Incluye puntuación numérica (0-100)
- [ ] Muestra fortalezas y áreas de mejora
- [ ] Feedback es personalizado (no genérico)

Estimación: 5 SP
Prioridad: Alta
Categoría: Backend + Frontend
</code></pre>
<hr>
<h3>2. Sprint Backlog</h3>
<p><strong>Definición:</strong> Subconjunto del Product Backlog seleccionado para el sprint actual.</p>
<p><strong>Ubicación:</strong> GitHub Projects - Columnas "To Do", "In Progress", "In Review"<br>
<strong>Responsable:</strong> Development Team</p>
<p><strong>Características:</strong></p>
<ul>
<li>✅ Tareas seleccionadas en Sprint Planning</li>
<li>✅ Estimadas y asignadas a desarrolladores</li>
<li>✅ Incluye tareas técnicas (no solo features)</li>
<li>✅ Se actualiza diariamente según progreso</li>
</ul>
<p><strong>Estados de una tarea:</strong></p>
<ol>
<li><strong>To Do:</strong> Pendiente de comenzar</li>
<li><strong>In Progress:</strong> En desarrollo activo</li>
<li><strong>In Review:</strong> Pull Request creado, esperando code review</li>
<li><strong>Done:</strong> Merged a <code>main</code>, cumple Definition of Done</li>
</ol>
<hr>
<h3>3. Increment (Incremento)</h3>
<p><strong>Definición:</strong> Suma de todos los items del Product Backlog completados en el sprint + incrementos de sprints anteriores.</p>
<p><strong>Requisito:</strong> Debe ser <strong>potencialmente desplegable</strong> (cumple Definition of Done).</p>
<p><strong>En PrepáraT:</strong></p>
<ul>
<li>Al final de cada sprint, el increment incluye:
<ul>
<li>Código funcional y testeado</li>
<li>Documentación actualizada</li>
<li>Desplegable en entorno de staging</li>
</ul>
</li>
</ul>
<p><strong>Ejemplo Sprint 2:</strong></p>
<pre><code>Increment Sprint 2:
- CRUD completo de entrevistas funcional
- Sistema de estados validado
- 5 componentes React nuevos
- Tests con 82% cobertura
- API documentada en API.md

Estado: ✅ Desplegable en staging
</code></pre>
<hr>
<h2>✅ Definition of Done (DoD)</h2>
<p>Una tarea/historia se considera <strong>"Done"</strong> cuando cumple <strong>TODOS</strong> estos criterios:</p>
<h3>1. Código</h3>
<ul>
<li>[x] Funcionalidad implementada completamente según criterios de aceptación</li>
<li>[x] Código sigue convenciones del proyecto (ESLint + Prettier)</li>
<li>[x] Sin warnings ni errors en consola (navegador o terminal)</li>
<li>[x] Sin código comentado o debug statements (<code>console.log</code>)</li>
</ul>
<h3>2. Testing</h3>
<ul>
<li>[x] Tests unitarios escritos y pasando (si aplica)</li>
<li>[x] Cobertura de tests &gt;80% para funciones críticas</li>
<li>[x] Testing manual ejecutado por QA Lead</li>
<li>[x] Sin bugs críticos conocidos</li>
</ul>
<h3>3. Code Review</h3>
<ul>
<li>[x] Pull Request creado en GitHub</li>
<li>[x] Al menos 1 aprobación del Tech Lead</li>
<li>[x] Todos los comentarios del review resueltos</li>
<li>[x] CI/CD pipeline pasando (cuando esté configurado)</li>
</ul>
<h3>4. Documentación</h3>
<ul>
<li>[x] JSDoc completo para nuevas funciones/componentes</li>
<li>[x] README.md actualizado si hay cambios de setup</li>
<li>[x] Comentarios en código para lógica compleja</li>
<li>[x] API.md actualizado si hay nuevos endpoints</li>
</ul>
<h3>5. Integración</h3>
<ul>
<li>[x] Código merged a rama <code>main</code></li>
<li>[x] Build de producción exitoso</li>
<li>[x] Sin conflictos con otras ramas</li>
<li>[x] Desplegable en entorno de staging (Sprint 6+)</li>
</ul>
<h3>6. Validación</h3>
<ul>
<li>[x] Criterios de aceptación 100% cumplidos</li>
<li>[x] QA Lead ha validado funcionalidad</li>
<li>[x] Product Owner satisfecho (si revisó)</li>
<li>[x] Documentado en Sprint Review</li>
</ul>
<p><strong>Solo cuando se cumplen los 6 criterios</strong>, la tarea se mueve a columna "Done" en GitHub Projects.</p>
<hr>
<h2>🔧 Herramientas para SCRUM</h2>
<h3>GitHub Projects</h3>
<p><strong>URL:</strong> https://github.com/users/Agsergio04/projects/1</p>
<p><strong>Configuración:</strong></p>
<ul>
<li><strong>Columnas:</strong> Backlog, To Do, In Progress, In Review, Done</li>
<li><strong>Campos personalizados:</strong>
<ul>
<li>Sprint (S1, S2, S3, S4, S5, S6)</li>
<li>Prioridad (Crítica, Alta, Media, Baja)</li>
<li>Estimación (horas)</li>
<li>Categoría (Backend, Frontend, DevOps, Database, Documentation, Testing)</li>
<li>Estado (sincronizado con columnas)</li>
<li>Assignee (@Agsergio04, @pablitoclavito04)</li>
</ul>
</li>
</ul>
<p><strong>Responsabilidad:</strong></p>
<ul>
<li><strong>Scrum Master</strong> actualiza diariamente antes de 10:00 AM</li>
<li><strong>Development Team</strong> actualiza según progreso en tareas asignadas</li>
</ul>
<hr>
<h3>GitHub Issues</h3>
<p><strong>Uso:</strong></p>
<ul>
<li>Bugs encontrados por QA Lead</li>
<li>Daily Standups (Issue por sprint)</li>
<li>Impediments identificados</li>
<li>Feature requests del Product Owner</li>
</ul>
<p><strong>Etiquetas (Labels):</strong></p>
<ul>
<li><code>bug</code> - Error funcional</li>
<li><code>enhancement</code> - Nueva funcionalidad</li>
<li><code>documentation</code> - Mejora de docs</li>
<li><code>help wanted</code> - Necesita ayuda externa</li>
<li><code>impediment</code> - Bloqueador del equipo</li>
<li><code>sprint-X</code> - Pertenece al Sprint X</li>
</ul>
<hr>
<h3>Discord</h3>
<p><strong>Canales:</strong></p>
<ul>
<li><code>#general</code> - Comunicación casual</li>
<li><code>#standup</code> - Daily standups async</li>
<li><code>#tech</code> - Discusiones técnicas</li>
<li><code>#resources</code> - Links útiles, docs</li>
<li><code>#announcements</code> - Anuncios importantes</li>
</ul>
<hr>
<h2>📈 Métricas y Seguimiento</h2>
<h3>Velocity Chart (Gráfico de Velocidad)</h3>
<p>Tracking de Story Points completados por sprint:</p>
<pre><code>Story Points
40 │                    ╭─── S6 (est.)
   │               ╭────┤
38 │          ╭────┤    │
   │     ╭────┤    └─── S3 (en progreso)
36 │─────┤    └──────── S5 (proy.)
   │     └──────────── S2
34 │
   │─────────────────── S4 (proy.)
32 │───── S1
   │
30 └─────────────────────────────
   S1   S2   S3   S4   S5   S6
</code></pre>
<p><strong>Velocidad promedio:</strong> 34-36 SP/sprint</p>
<hr>
<h3>Burndown Chart (Gráfico de Quemado)</h3>
<p>Tracking de trabajo restante durante el sprint:</p>
<pre><code>Horas Restantes
40 │╲
   │ ╲
30 │  ╲     Ideal
   │   ╲___
20 │       ╲___
   │           ╲___  Real
10 │               ╲___
   │                   ╲___
 0 └─────────────────────────╲
   D1  D2  D3  D4  D5  D6  D7
</code></pre>
<p><strong>Calculado por:</strong> Scrum Master al final de cada día</p>
<hr>
<h3>Cumulative Flow Diagram</h3>
<p>Estado de tareas a lo largo del sprint:</p>
<pre><code>Nº Tareas
30 │                    ┌─────── Done
   │               ┌────┤
25 │          ┌────┤    └─────── In Review
   │     ┌────┤    └──────────── In Progress
20 │─────┤    └─────────────────
   │     └────────────────────── To Do
15 │
   │
10 └───────────────────────────
   D1  D2  D3  D4  D5  D6  D7
</code></pre>
<hr>
<h2>🎯 Mejora Continua</h2>
<h3>Adaptación de SCRUM</h3>
<p>A medida que avanzamos en sprints, hemos adaptado SCRUM a nuestras necesidades:</p>
<p><strong>Sprint 1 → Sprint 2:</strong></p>
<ul>
<li>✅ Daily standups de sync a async (más eficiente para equipo pequeño)</li>
<li>✅ Code reviews en &lt;24h (antes era &lt;48h)</li>
<li>✅ Añadido buffer de tiempo 10-15% por sprint</li>
</ul>
<p><strong>Sprint 2 → Sprint 3:</strong></p>
<ul>
<li>✅ Implementado TDD para funciones críticas</li>
<li>✅ Swagger docs para API (mejor colaboración)</li>
<li>✅ Pre-commit hooks para ESLint</li>
</ul>
<p><strong>Sprint 3 → Sprint 4 (planificado):</strong></p>
<ul>
<li>Implementar CI/CD con GitHub Actions</li>
<li>Automatizar deployment a staging</li>
<li>Añadir tests E2E con Cypress</li>
</ul>
<hr>
<h2>📚 Recursos Adicionales</h2>
<h3>Documentación SCRUM Oficial</h3>
<ul>
<li><a href="https://scrumguides.org/">Scrum Guide</a> - Guía oficial de Scrum.org</li>
<li><a href="https://www.scrum.org/">Scrum.org</a> - Recursos y training</li>
</ul>
<h3>Nuestros Documentos</h3>
<ul>
<li><a href="https://claude.ai/chat/Roles-del-Equipo">Roles del Equipo</a> - Rotación de roles por sprint</li>
<li><a href="https://claude.ai/chat/Planificaci%C3%B3n-de-Sprints">Planificación de Sprints</a> - Detalles de los 6 sprints</li>
<li><a href="https://claude.ai/docs/recursos.md"><code>/docs/recursos.md</code></a> - Gestión de recursos y tiempos</li>
</ul>
<hr>
<h2>🙌 Conclusión</h2>
<p>La implementación de SCRUM en PrepáraT nos ha permitido:</p>
<p>✅ <strong>Entregas incrementales</strong> cada semana<br>
✅ <strong>Alta visibilidad</strong> del progreso del proyecto<br>
✅ <strong>Adaptación rápida</strong> a cambios y problemas<br>
✅ <strong>Mejora continua</strong> mediante retrospectivas<br>
✅ <strong>Trabajo en equipo</strong> efectivo con roles claros<br>
✅ <strong>Calidad alta</strong> gracias a Definition of Done estricto</p>
<p><strong>Resultado:</strong> Proyecto en tiempo, alta calidad, equipo motivado y aprendiendo continuamente.</p>
<hr>
<p><strong>Última actualización:</strong> 11 de diciembre de 2024<br>
<strong>Responsable:</strong> @Agsergio04 (Scrum Master Sprint 3)</p></body></html><!--EndFragment-->
</body>
</html># 🔄 Metodología SCRUM - PrepáraT

## Introducción

El proyecto **PrepáraT (InterviewAI)** se ha desarrollado siguiendo la metodología **SCRUM**, un marco de trabajo ágil que permite entregar valor de forma iterativa e incremental mediante sprints de duración fija.

---

## 📋 ¿Qué es SCRUM?

**SCRUM** es un marco de trabajo ágil para gestión de proyectos que se basa en:

- ✅ **Iteraciones cortas** (sprints de 1-4 semanas)
- ✅ **Equipos autoorganizados** y multifuncionales
- ✅ **Entrega incremental** de valor
- ✅ **Mejora continua** mediante retrospectivas
- ✅ **Transparencia, inspección y adaptación**

---

## 🎯 Implementación de SCRUM en PrepáraT

### Parámetros de Nuestro SCRUM

| Parámetro | Valor en PrepáraT |
|-----------|-------------------|
| **Duración de Sprint** | 1 semana (7 días naturales) |
| **Número de Sprints** | 6 sprints |
| **Duración Total** | 6 semanas (31/10/2024 - 11/12/2024) |
| **Tamaño del Equipo** | 2 desarrolladores full-stack |
| **Horas por Sprint** | ~30-40 horas/sprint (varía según complejidad) |
| **Velocidad Promedio** | 34-36 Story Points/sprint |

---

## 👥 Roles en SCRUM

### 1. Product Owner
**Representado por:** Profesor/Tutor del proyecto

**Responsabilidades:**
- ✅ Define la visión del producto
- ✅ Prioriza el Product Backlog
- ✅ Valida que los entregables cumplen requisitos
- ✅ Toma decisiones sobre scope y funcionalidades
- ✅ Acepta o rechaza el trabajo completado

**Disponibilidad:** Reuniones semanales + email

---

### 2. Scrum Master (Rol Rotativo)
**Asignación:** Rota cada sprint entre @Agsergio04 y @pablitoclavito04

**Responsabilidades:**
- ✅ **Facilitar ceremonias** SCRUM (Planning, Daily, Review, Retro)
- ✅ **Actualizar GitHub Projects DIARIAMENTE** (antes de 10:00 AM)
- ✅ **Remover impedimentos** del equipo
- ✅ **Gestionar riesgos** temporales con buffer de tiempo
- ✅ **Calcular velocidad** del sprint al finalizar
- ✅ **Mantener documentación** actualizada (`/docs/recursos.md`)
- ✅ Asegurar que el equipo sigue la metodología

**Rotación por sprint:**
- Sprint 1: @Agsergio04
- Sprint 2: @pablitoclavito04
- Sprint 3: @Agsergio04
- Sprint 4: @pablitoclavito04
- Sprint 5: @Agsergio04
- Sprint 6: @pablitoclavito04

---

### 3. Development Team (Roles Rotativos)
**Miembros:** @Agsergio04 y @pablitoclavito04

Además del Scrum Master, implementamos **3 roles técnicos rotativos**:

#### Tech Lead
- Revisar código (Code Reviews)
- Tomar decisiones arquitectónicas
- Asegurar calidad técnica y estándares
- Resolver dudas técnicas del equipo

#### QA Lead
- Planificar estrategia de testing
- Ejecutar pruebas manuales end-to-end
- Documentar bugs en GitHub Issues
- Validar criterios de aceptación

#### DevOps Lead
- Gestionar deployments (staging/producción)
- Mantener CI/CD pipelines (GitHub Actions)
- Monitorizar infraestructura (Docker, MongoDB)
- Gestionar backups y variables de entorno

**Ver rotación completa:** [[Roles del Equipo](https://claude.ai/chat/Roles-del-Equipo)](./Roles-del-Equipo)

---

## 📅 Ceremonias SCRUM

### 1. Sprint Planning (Planificación del Sprint)

**Cuándo:** Primer día de cada sprint - Lunes 10:00 AM CET  
**Duración:** 1 hora  
**Participantes:** Todo el equipo + Product Owner (opcional)

**Objetivos:**
1. Revisar y priorizar Product Backlog
2. Seleccionar tareas para el Sprint Backlog
3. Definir **Sprint Goal** (objetivo del sprint)
4. Estimar tareas en Story Points
5. Asignar responsables (Assignees)
6. Identificar dependencias y riesgos

**Salida:**
- ✅ Sprint Backlog completo en GitHub Projects
- ✅ Sprint Goal documentado
- ✅ Tareas estimadas y asignadas
- ✅ Riesgos identificados con mitigaciones

**Ejemplo Sprint 3:**
```
Sprint Goal: "Integrar OpenAI/Gemini para generación y evaluación de preguntas con IA"

Tareas seleccionadas:
- Instalar SDK OpenAI (0.5h) - @Agsergio04
- Crear OpenAIService (1h) - @Agsergio04
- Endpoint análisis respuestas (2h) - @Agsergio04
- Componente LiveInterviewPage (2h) - @pablitoclavito04
- MediaRecorder API (1.5h) - @pablitoclavito04
...

Story Points: 42 SP
Riesgos: Web Speech API compatibilidad, costos OpenAI
```

---

### 2. Daily Standup (Reunión Diaria)

**Cuándo:** Lunes a Viernes 9:00 AM CET  
**Duración:** 15 minutos (máximo)  
**Formato:** Asíncrono en GitHub Issues

**Cada miembro responde:**
1. ¿Qué hice ayer?
2. ¿Qué haré hoy?
3. ¿Tengo algún impedimento?

**Implementación en GitHub:**
Cada dev comenta en el Issue "Daily Standup Sprint X" con el formato:

```markdown
## @Agsergio04 - 14/11/2024

**Ayer:**
- ✅ Implementé OpenAIService con retry logic
- ✅ Creé endpoint POST /api/ai/analyze-response
- ⚠️ Bug en rate limiting (Issue #45 creado)

**Hoy:**
- [ ] Resolver bug de rate limiting
- [ ] Implementar sistema de caché de respuestas
- [ ] Comenzar endpoint generate-followup

**Impedimentos:**
- Ninguno (rate limiting es menor, se resolverá hoy)
```

**Responsabilidad del Scrum Master:**
- Leer todos los dailies antes de 10:00 AM
- Identificar impedimentos y trabajar en removerlos
- Actualizar GitHub Projects según progreso reportado

---

### 3. Sprint Review (Revisión del Sprint)

**Cuándo:** Último día del sprint - Viernes 4:00 PM CET  
**Duración:** 1 hora  
**Participantes:** Todo el equipo + Product Owner

**Objetivos:**
1. **Demostrar** funcionalidades completadas (Demo en vivo)
2. Revisar qué se completó vs. qué quedó pendiente
3. Actualizar Product Backlog según feedback
4. Validar que se cumplió el Sprint Goal

**Estructura de la Review:**
1. **Intro** (5 min): Scrum Master presenta objetivo del sprint
2. **Demo** (40 min): Development Team muestra funcionalidades
3. **Q&A** (10 min): Product Owner hace preguntas y da feedback
4. **Cierre** (5 min): Decisiones sobre próximo sprint

**Ejemplo Sprint 2:**
```
✅ Completado:
- CRUD de entrevistas (GET, POST, PUT, DELETE)
- Sistema de estados (DRAFT → SCHEDULED → IN_PROGRESS → COMPLETED)
- Página CreateInterviewPage con flujo multi-paso
- 5 componentes React reutilizables
- Tests unitarios >80% cobertura

⚠️ Pendiente para Sprint 3:
- Bug #23: Validación de fecha en DateTimePicker
- Mejora: Swagger documentation para API

📊 Métricas:
- 36/38 Story Points completados (95%)
- 11 Pull Requests merged
- 0 bugs críticos en producción
```

---

### 4. Sprint Retrospective (Retrospectiva del Sprint)

**Cuándo:** Último día del sprint - Viernes 5:00 PM CET  
**Duración:** 30 minutos  
**Participantes:** Development Team (SIN Product Owner)

**Objetivos:**
- Reflexionar sobre el sprint desde perspectiva de **proceso** (no producto)
- Identificar qué funcionó bien y qué mejorar
- Definir acciones concretas de mejora para próximo sprint

**Formato - Start, Stop, Continue:**

| Categoría | Sprint 2 - Ejemplo |
|-----------|-------------------|
| 🚀 **START** (Empezar a hacer) | - Implementar TDD en funciones críticas<br>- Usar Swagger para documentación de API<br>- Hacer code reviews en <24h |
| 🛑 **STOP** (Dejar de hacer) | - Commits directos a `main` sin PR<br>- Documentar al final del sprint (hacerlo mientras desarrollamos)<br>- Daily standups >15 minutos |
| ✅ **CONTINUE** (Seguir haciendo) | - Comunicación fluida en Discord<br>- Tests unitarios antes de merge<br>- Actualización diaria de GitHub Projects |

**Acciones de Mejora Sprint 3:**
1. ✅ Crear colección Postman para API endpoints
2. ✅ Implementar pre-commit hook para ESLint
3. ✅ Daily standups máximo 10 minutos

**Seguimiento:**
- Acciones se convierten en tareas del Sprint Backlog del próximo sprint
- Se revisan en la siguiente Retrospective para validar implementación

---

## 📊 Artefactos de SCRUM

### 1. Product Backlog

**Definición:** Lista priorizada de todas las funcionalidades, mejoras y bugs del producto.

**Ubicación:** GitHub Projects - Columna "Backlog"  
**Responsable:** Product Owner (con input del equipo)

**Formato de Items:**
```markdown
**Título:** Como [rol], quiero [funcionalidad] para [beneficio]

**Descripción:**
- Criterios de aceptación claros
- Estimación en Story Points
- Prioridad (Crítica, Alta, Media, Baja)
- Categoría (Backend, Frontend, DevOps, etc.)

**Ejemplo:**
Título: Como usuario, quiero recibir feedback detallado después de cada respuesta para mejorar mi rendimiento

Criterios de aceptación:
- [ ] Feedback aparece inmediatamente después de responder
- [ ] Incluye puntuación numérica (0-100)
- [ ] Muestra fortalezas y áreas de mejora
- [ ] Feedback es personalizado (no genérico)

Estimación: 5 SP
Prioridad: Alta
Categoría: Backend + Frontend
```

---

### 2. Sprint Backlog

**Definición:** Subconjunto del Product Backlog seleccionado para el sprint actual.

**Ubicación:** GitHub Projects - Columnas "To Do", "In Progress", "In Review"  
**Responsable:** Development Team

**Características:**
- ✅ Tareas seleccionadas en Sprint Planning
- ✅ Estimadas y asignadas a desarrolladores
- ✅ Incluye tareas técnicas (no solo features)
- ✅ Se actualiza diariamente según progreso

**Estados de una tarea:**
1. **To Do:** Pendiente de comenzar
2. **In Progress:** En desarrollo activo
3. **In Review:** Pull Request creado, esperando code review
4. **Done:** Merged a `main`, cumple Definition of Done

---

### 3. Increment (Incremento)

**Definición:** Suma de todos los items del Product Backlog completados en el sprint + incrementos de sprints anteriores.

**Requisito:** Debe ser **potencialmente desplegable** (cumple Definition of Done).

**En PrepáraT:**
- Al final de cada sprint, el increment incluye:
  - Código funcional y testeado
  - Documentación actualizada
  - Desplegable en entorno de staging

**Ejemplo Sprint 2:**
```
Increment Sprint 2:
- CRUD completo de entrevistas funcional
- Sistema de estados validado
- 5 componentes React nuevos
- Tests con 82% cobertura
- API documentada en API.md

Estado: ✅ Desplegable en staging
```

---

## ✅ Definition of Done (DoD)

Una tarea/historia se considera **"Done"** cuando cumple **TODOS** estos criterios:

### 1. Código
- [x] Funcionalidad implementada completamente según criterios de aceptación
- [x] Código sigue convenciones del proyecto (ESLint + Prettier)
- [x] Sin warnings ni errors en consola (navegador o terminal)
- [x] Sin código comentado o debug statements (`console.log`)

### 2. Testing
- [x] Tests unitarios escritos y pasando (si aplica)
- [x] Cobertura de tests >80% para funciones críticas
- [x] Testing manual ejecutado por QA Lead
- [x] Sin bugs críticos conocidos

### 3. Code Review
- [x] Pull Request creado en GitHub
- [x] Al menos 1 aprobación del Tech Lead
- [x] Todos los comentarios del review resueltos
- [x] CI/CD pipeline pasando (cuando esté configurado)

### 4. Documentación
- [x] JSDoc completo para nuevas funciones/componentes
- [x] README.md actualizado si hay cambios de setup
- [x] Comentarios en código para lógica compleja
- [x] API.md actualizado si hay nuevos endpoints

### 5. Integración
- [x] Código merged a rama `main`
- [x] Build de producción exitoso
- [x] Sin conflictos con otras ramas
- [x] Desplegable en entorno de staging (Sprint 6+)

### 6. Validación
- [x] Criterios de aceptación 100% cumplidos
- [x] QA Lead ha validado funcionalidad
- [x] Product Owner satisfecho (si revisó)
- [x] Documentado en Sprint Review

**Solo cuando se cumplen los 6 criterios**, la tarea se mueve a columna "Done" en GitHub Projects.

---

## 🔧 Herramientas para SCRUM

### GitHub Projects
**URL:** https://github.com/users/Agsergio04/projects/1

**Configuración:**
- **Columnas:** Backlog, To Do, In Progress, In Review, Done
- **Campos personalizados:**
  - Sprint (S1, S2, S3, S4, S5, S6)
  - Prioridad (Crítica, Alta, Media, Baja)
  - Estimación (horas)
  - Categoría (Backend, Frontend, DevOps, Database, Documentation, Testing)
  - Estado (sincronizado con columnas)
  - Assignee (@Agsergio04, @pablitoclavito04)

**Responsabilidad:**
- **Scrum Master** actualiza diariamente antes de 10:00 AM
- **Development Team** actualiza según progreso en tareas asignadas

---

### GitHub Issues
**Uso:**
- Bugs encontrados por QA Lead
- Daily Standups (Issue por sprint)
- Impediments identificados
- Feature requests del Product Owner

**Etiquetas (Labels):**
- `bug` - Error funcional
- `enhancement` - Nueva funcionalidad
- `documentation` - Mejora de docs
- `help wanted` - Necesita ayuda externa
- `impediment` - Bloqueador del equipo
- `sprint-X` - Pertenece al Sprint X

---

### Discord
**Canales:**
- `#general` - Comunicación casual
- `#standup` - Daily standups async
- `#tech` - Discusiones técnicas
- `#resources` - Links útiles, docs
- `#announcements` - Anuncios importantes

---

## 📈 Métricas y Seguimiento

### Velocity Chart (Gráfico de Velocidad)

Tracking de Story Points completados por sprint:

```
Story Points
40 │                    ╭─── S6 (est.)
   │               ╭────┤
38 │          ╭────┤    │
   │     ╭────┤    └─── S3 (en progreso)
36 │─────┤    └──────── S5 (proy.)
   │     └──────────── S2
34 │
   │─────────────────── S4 (proy.)
32 │───── S1
   │
30 └─────────────────────────────
   S1   S2   S3   S4   S5   S6
```

**Velocidad promedio:** 34-36 SP/sprint

---

### Burndown Chart (Gráfico de Quemado)

Tracking de trabajo restante durante el sprint:

```
Horas Restantes
40 │╲
   │ ╲
30 │  ╲     Ideal
   │   ╲___
20 │       ╲___
   │           ╲___  Real
10 │               ╲___
   │                   ╲___
 0 └─────────────────────────╲
   D1  D2  D3  D4  D5  D6  D7
```

**Calculado por:** Scrum Master al final de cada día

---

### Cumulative Flow Diagram

Estado de tareas a lo largo del sprint:

```
Nº Tareas
30 │                    ┌─────── Done
   │               ┌────┤
25 │          ┌────┤    └─────── In Review
   │     ┌────┤    └──────────── In Progress
20 │─────┤    └─────────────────
   │     └────────────────────── To Do
15 │
   │
10 └───────────────────────────
   D1  D2  D3  D4  D5  D6  D7
```

---

## 🎯 Mejora Continua

### Adaptación de SCRUM

A medida que avanzamos en sprints, hemos adaptado SCRUM a nuestras necesidades:

**Sprint 1 → Sprint 2:**
- ✅ Daily standups de sync a async (más eficiente para equipo pequeño)
- ✅ Code reviews en <24h (antes era <48h)
- ✅ Añadido buffer de tiempo 10-15% por sprint

**Sprint 2 → Sprint 3:**
- ✅ Implementado TDD para funciones críticas
- ✅ Swagger docs para API (mejor colaboración)
- ✅ Pre-commit hooks para ESLint

**Sprint 3 → Sprint 4 (planificado):**
- Implementar CI/CD con GitHub Actions
- Automatizar deployment a staging
- Añadir tests E2E con Cypress



---

## Conclusión

La implementación de SCRUM en PrepáraT nos ha permitido:

✅ **Entregas incrementales** cada semana  
✅ **Alta visibilidad** del progreso del proyecto  
✅ **Adaptación rápida** a cambios y problemas  
✅ **Mejora continua** mediante retrospectivas  
✅ **Trabajo en equipo** efectivo con roles claros  
✅ **Calidad alta** gracias a Definition of Done estricto

**Resultado:** Proyecto en tiempo, alta calidad, equipo motivado y aprendiendo continuamente.

---

**Última actualización:** 11 de diciembre de 2024  
**Responsable:** @Agsergio04 (Scrum Master Sprint 3)