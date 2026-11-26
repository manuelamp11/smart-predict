# Guión y Estructura Oficial para el Video de Sustentación Final
## Proyecto: Smart Predict — Ingeniería de Software II

> **Duración objetivo:** 8 a 10 minutos  
> **Modalidad:** Video pregrabado (Loom / YouTube / Teams / Drive público)  
> **Requisito obligatorio:** Participación activa y visible de los integrantes del equipo.

---

## ⏱️ Distribución de Tiempos y Roles

| Bloque | Tema | Tiempo Sugerido | Responsable / Rol Recomendado |
| :--- | :--- | :---: | :--- |
| **Bloque 1** | Introducción, Arquitectura y Alcance vs. Jira | 0:00 - 2:30 (2.5 min) | Integrante 1 (Gestión / Arquitectura) |
| **Bloque 2** | Demostración Operativa de Pruebas Unitarias y Cobertura (Jest) | 2:30 - 4:30 (2 min) | Integrante 2 (Pruebas Unitarias / Dominio) |
| **Bloque 3** | Demostración de Pruebas Funcionales E2E y UI en Vivo (Playwright) | 4:30 - 7:30 (3 min) | Integrante 1 o 2 (Frontend / E2E) |
| **Bloque 4** | Retos de Testing, Trabajo Futuro y Deuda Técnica | 7:30 - 9:30 (2 min) | Integrantes en conjunto (Cierre reflexivo) |

---

## 🎬 Bloque 1: Introducción, Arquitectura y Gestión en Jira (2:30 min)

### Qué mostrar en pantalla:
1. Diapositiva de portada o README con badges (`Jest 178 passed`, `Playwright 13 passed`, `CI passing`).
2. Tablero de **Jira** del proyecto Smart Predict (`manuelamirandap2023.atlassian.net`) mostrando el sprint cerrado y las historias en **Finalizado**.
3. Repositorio en GitHub mostrando la rama `develop` y los Pull Requests mergeados (#4, #6, #7, #8, #9, #10).

### Guión a decir (puedes adaptarlo con tus palabras):
> *"Buenas tardes profesor y compañeros. En este video presentamos el balance final y sustentación técnica del proyecto **Smart Predict**, una plataforma IoT para supervisión de presurización, detección temprana de anomalías, despacho georreferenciado de cuadrillas y cierre técnico auditado de órdenes de trabajo.*
>
> *Para cumplir con los objetivos del curso de Ingeniería de Software II, trabajamos bajo metodología ágil estructurada en 4 sprints en Jira:*
> * *En el **Sprint 1**, abordamos la ingesta de telemetría y el motor analítico de severidad con **HU-001** (SCRUM-5) y **HU-002** (SCRUM-6).*
> * *En el **Sprint 2**, añadimos resiliencia con el Watchdog de 10 minutos para pérdida de señal (**HU-005**, SCRUM-25) y el algoritmo de despacho geográfico por cuadrante y menor distancia euclidiana (**HU-003**, SCRUM-7).*
> * *En el **Sprint 3**, construimos el módulo de cierre auditado de 15 minutos con RBAC (**HU-004**, SCRUM-8) y las interfaces operativas SPA con App Shell estilo Linear (**HU-009**, **HU-010**, **HU-011**, **HU-012**).*
> * *Y en el **Sprint 4 final**, consolidamos la API HTTP REST v1 (**HU-007**, SCRUM-34), la automatización de CI con GitHub Actions (**SCRUM-43**) y completamos los criterios de aceptación de auditoría en vivo (**SCRUM-54**).*
>
> *Como podemos observar en nuestro tablero de Jira y en el historial de Pull Requests de GitHub, el **100% de las historias de usuario comprometidas para el release** fueron implementadas, testeadas e integradas exitosamente en la rama `develop`."*

---

## 🧪 Bloque 2: Demostración de Pruebas Unitarias y Cobertura (2:00 min)

### Qué mostrar en pantalla:
Terminal dividida ejecutando el comando:
```bash
npm test -- --coverage
```

### Guión a decir:
> *"A nivel de pruebas estructurales y unitarias, diseñamos una suite robusta en Jest con **178 pruebas automatizadas** distribuidas en **8 suites**, garantizando el desacoplamiento de la lógica de dominio respecto al framework de entrega.*
>
> *(Ejecutar `npm test -- --coverage` en la terminal)*
>
> *Al ejecutar la suite con reporte de cobertura podemos evidenciar:*
> 1. *El módulo de **Telemetría** alcanza un **100% de cobertura** en sentencias, ramas y líneas, validando rangos físicos y parseo JSON estricto.*
> 2. *El módulo de **Detección de Anomalías** tiene un **98.11% de cobertura**, evaluando los límites matemáticos del 10% para advertencia (`WARNING_L2`), 30% sostenido durante 3 ciclos consecutivos para alertas críticas (`CRITICAL_ALERT_L1`) y los casos de borde del Watchdog de 10 minutos.*
> 3. *El módulo de **Enrutamiento** cuenta con **91.66% de cobertura**, con pruebas de condición compuesta MC/DC para selección de cuadrillas disponibles en el cuadrante.*
> 4. *El módulo de **Cierre Auditado** alcanza un **79.41% de cobertura**, validando la ventana de estabilización matemática y las restricciones de seguridad RBAC.*
> 5. *Y la suite de **Integración Continua** (`ci-workflow.test.ts`), que valida estáticamente la integridad sintáctica y los jobs del workflow de GitHub Actions.*
>
> *Las 178 pruebas pasan limpiamente en menos de 2 segundos, lo que asegura retroalimentación inmediata durante el ciclo de desarrollo."*

---

## 🖥️ Bloque 3: Demostración de Pruebas E2E y Funcionamiento de la UI (3:00 min)

### Qué mostrar en pantalla:
1. En la terminal, correr la suite de Playwright:
```bash
npx playwright test
```
2. Inmediatamente después, abrir el navegador en `http://localhost:3000` para mostrar la aplicación en vivo.

### Guión a decir:
> *"Para validar los criterios de aceptación funcionales desde la perspectiva del usuario final (caja negra), implementamos una suite E2E en Playwright compuesta por **13 escenarios de prueba automatizados** basados en el plan de pruebas RTF4 y la historia SCRUM-54.*
>
> *(Correr `npx playwright test` en terminal y mostrar los 13 checks verdes)*
>
> *Los 13 tests pasan al 100%, validando:*
> * *Autenticación y manejo de errores (CPF-01 y CPF-03).*
> * *Ingesta reactiva y clasificación visual de advertencia y crítico (CPF-05, CPF-11, CPF-13).*
> * *Cierre conforme tras 15 minutos continuos y rechazo inmediato por inestabilidad técnica (CPF-21 y CPF-22).*
> * *Seguridad RBAC y ocultamiento estricto del panel de cierre forzado en el DOM (CPF-23, CPF-25, SCRUM-54 CA4 y CA5).*
>
> *(Cambiar al navegador en `http://localhost:3000`)*
>
> *Veamos ahora la interfaz en vivo, diseñada con estética SaaS minimalista estilo Linear:*
> 1. *En la pantalla de login observamos el canvas de 'Loops' dinámicos y usamos el acceso rápido como **Operador CCO**.*
> 2. *Entramos a la Consola CCO con su sidebar colapsable, breadcrumbs contextuales y tarjetas de monitoreo con tipografía monoespaciada en cifras de presión.*
> 3. *Desplegamos el **Drawer QA** lateral e inyectamos telemetría:*
>    - *Con `41.2 PSI` el sensor se mantiene en estado `NORMAL`.*
>    - *Con `47.0 PSI` cambia dinámicamente a color ámbar (`WARNING_L2`).*
>    - *Con 3 ciclos consecutivos de `60.0 PSI`, el sistema escala automáticamente a `CRITICAL_ALERT_L1` en rojo y notifica el despacho geográfico de la cuadrilla más cercana en el cuadrante.*
> 4. *Iniciamos sesión como **Supervisor CCO** e ingresamos a la vista de **Cierre Auditado**:*
>    - *Vemos la cuenta regresiva en vivo de 15 minutos (`15:00` hacia `00:00`) y la tabla de lecturas registradas.*
>    - *Si simulamos la estabilización completa (30 muestras nominales), el botón 'Cerrar orden' se habilita conforme.*
>    - *Pero si inyectamos una muestra de `62.0 PSI` a los 13 minutos, el sistema detecta la inestabilidad inmediatamente, aborta el temporizador y regresa la orden al estado `EN_INTERVENCION`.*
>    - *Por último, el formulario de Cierre Forzado solo existe en el DOM para el Supervisor y bloquea la operación si la justificación está vacía.*

---

## 🧠 Bloque 4: Retos de Testing, Trabajo Futuro y Deuda Técnica (2:00 min)

### Qué mostrar en pantalla:
Diapositiva o sección del README / Jira con la tabla de Retos y Deuda Técnica.

### Guión a decir:
> *"Para finalizar nuestra sustentación, queremos compartir el análisis reflexivo sobre los retos técnicos encontrados y la proyección futura del sistema:*
>
> ### 1. Principales Retos y Dificultades en Testing:
> * **Simulación Temporal de 15 Minutos Continuos (Ventana de Estabilización):**
>   * *Reto:* Probar una regla que requiere 15 minutos de tiempo real (30 muestras cada 30 segundos) sin ralentizar la ejecución de las pruebas unitarias ni de Playwright.
>   * *Solución:* Implementamos mocks de temporizadores y un endpoint de prueba determinístico (`/simulate-stabilization`) que inyecta secuencias temporales compactas para validar tanto el camino feliz como el aborto por inestabilidad en milisegundos.
> * **Aislamiento de Seguridad RBAC en el DOM:**
>   * *Reto:* Evitar vulnerabilidades de UI donde controles críticos (como el cierre forzado) estuvieran simplemente ocultos por CSS (`display: none`).
>   * *Solución:* Las pruebas de Playwright verifican explícitamente que los elementos protegidos no existan en el árbol DOM cuando el usuario autenticado tiene roles operativos como `OPERADOR_CCO` o `TECNICO_CAMPO`.
> * **Condiciones Compuestas MC/DC en Despacho:**
>   * *Reto:* Probar todas las combinaciones lógicas de estado de cuadrilla (`AVAILABLE` vs ocupado), cuadrante (`mismo` vs diferente) y cálculo de distancias euclidianas.
>
> ### 2. Trabajo Futuro y Deuda Técnica Identificada:
> * **Protocolo de Ingesta IoT por Streaming (MQTT - SCRUM-30):** En esta versión priorizamos la API REST HTTP v1; queda en el backlog la integración de brokers MQTT nativos para dispositivos embebidos.
> * **Notificaciones en Tiempo Real por WebSockets (SCRUM-38):** Migrar de eventos en DOM a WebSockets bidireccionales y notificaciones Push en navegador.
> * **Persistencia en Base de Datos Relacional / Time Series:** Migrar los repositorios en memoria (`InMemoryRepository`) a motores como PostgreSQL con TimescaleDB para almacenamiento histórico masivo.
> * **Pruebas No Funcionales:** Proyectar la incorporación de pruebas de carga con k6 o Artillery para validar la saturación de ingesta masiva de sensores concurrentes.
>
> *Con esto demostramos un proyecto completamente alineado con la ingeniería de software moderna: arquitectura limpia, alta cobertura, trazabilidad estricta en Jira y una experiencia de usuario sólida. Muchas gracias."*

---

## 📝 Plantilla para la Publicación en el Foro del Curso

Al publicar en la plataforma de tu universidad, puedes usar este texto exacto:

```markdown
Estimado profesor y compañeros,

Compartimos la entrega final del proyecto Smart Predict correspondiente al curso de Ingeniería de Software II:

1. Enlace al video de sustentación: [INSERTAR ENLACE DE YOUTUBE / LOOM / DRIVE]
2. Enlace al repositorio GitHub (rama develop): https://github.com/manuelamp11/smart-predict
3. Enlace al tablero y proyecto en Jira: https://manuelamirandap2023.atlassian.net/jira/software/projects/SCRUM/boards/1

Resumen de resultados técnicos:
- Pruebas Unitarias / Integración (Jest): 8 suites, 178 pruebas aprobadas (100% pasando).
- Cobertura de lógica de negocio: Telemetría 100%, Anomalías 98.11%, Routing 91.66%, Closure 79.41%.
- Pruebas Funcionales E2E (Playwright): 13 pruebas de caja negra aprobadas (RTF4 y SCRUM-54).
- Pipeline CI con GitHub Actions (.github/workflows/ci.yml).
- UI SPA interactiva con diseño SaaS estilo Linear y control RBAC.

Integrantes del equipo:
- Manuela Miranda Puerta
- Estiven Cano Rendón
```
