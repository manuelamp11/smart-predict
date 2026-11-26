# Guión de Sustentación Final — Smart Predict (Ingeniería de Software II)

> **Duración total:** 8 a 10 minutos  
> **Participantes:** Estiven Cano Rendón & Manuela Miranda Puerta  
> **Servidor local para la demo:** `http://localhost:3000` (Activo)

---

## ⏱️ Estructura y División del Tiempo

```mermaid
flowchart TD
    subgraph PARTE_1 ["PARTE 1: ESTIVEN (~4 min)"]
        E1["1. Introducción y Problema del Negocio"]
        E2["2. Arquitectura y Reglas RN001 - RN005"]
        E3["3. Tablero Jira: Sprints, Alcance y Deuda Técnica"]
    end
    subgraph PARTE_2 ["PARTE 2: MANUELA (~5-6 min)"]
        M1["4. Arquitectura de Código y Pruebas Jest + Cobertura"]
        M2["5. Retos Técnicos de Testing (Mocks 15 min, MC/DC, RBAC)"]
        M3["6. Pruebas E2E en Playwright (13/13 en vivo)"]
        M4["7. Demostración en Vivo de la UI Estilo Linear"]
    end
    PARTE_1 --> PARTE_2
```

---

## 👤 PARTE 1: ESTIVEN CANO (~4:00 min)
### *Introducción, Arquitectura, Gestión en Jira y Trabajo Futuro*

### 1. Introducción General del Proyecto (1:00 min)
* **Qué mostrar en pantalla:** Portada o [README.md](file:///Users/manuelamiranda/smart-predict-1/README.md) en GitHub con los badges en verde (`TypeScript`, `Node 22`, `Jest 178 passed`, `Playwright 13 passed`, `CI passing`).
* **Qué decir:**
> *"Buenas tardes profesor y compañeros. Mi nombre es Estiven Cano y junto a mi compañera Manuela Miranda les presentamos la sustentación final de nuestro proyecto de aula de Ingeniería de Software II: **Smart Predict**.*
>
> ***Smart Predict** es una plataforma IoT orientada a la supervisión operativa de redes de distribución de fluidos y presurización. Su objetivo principal es resolver la falta de visibilidad en tiempo real ante fugas, sobrepresiones o fallas mecánicas.*
>
> *El sistema opera bajo 5 reglas de negocio estrictas:*
> 1. *Validación de rangos físicos de telemetría (presión, temperatura y vibración).*
> 2. *Clasificación matemática de anomalías respecto a 40 PSI nominales: Normal ($\le 10\%$), Advertencia ($> 10\%$ a $30\%$) y Alerta Crítica ($> 30\%$ sostenida durante 3 ciclos consecutivos).*
> 3. *Watchdog de señal que declara `SIN_SEÑAL` si un sensor pasa más de 10 minutos sin emitir telemetría.*
> 4. *Despacho geográfico automático a la cuadrilla disponible más cercana en el mismo cuadrante.*
> 5. *Cierre técnico auditado que exige una ventana de estabilización ininterrumpida de 15 minutos en banda nominal, con control de acceso por roles (RBAC) para cierres forzados."*

---

### 2. Gestión y Alcance Logrado en Jira vs. GitHub (2:00 min)
* **Qué mostrar en pantalla:**
  1. Tablero de **Jira** (`manuelamirandap2023.atlassian.net`) mostrando el proyecto `SCRUM`, los Sprints y las tareas en estado **Finalizado**.
  2. Pestaña de Pull Requests en GitHub con PR #4, #6, #7, #8, #9 y #10 mergeados en `develop`.
* **Qué decir:**
> *"Para garantizar una gestión ágil y trazable, organizamos el desarrollo a lo largo de **4 Sprints** en Jira:*
> * *En el **Sprint 1**, implementamos la ingesta básica y el motor analítico con **HU-001** (`SCRUM-5`) y **HU-002** (`SCRUM-6`).*
> * *En el **Sprint 2**, añadimos la resiliencia del Watchdog con **HU-005** (`SCRUM-25`) y el algoritmo de despacho territorial con **HU-003** (`SCRUM-7`).*
> * *En el **Sprint 3**, construimos el módulo de cierre auditado con **HU-004** (`SCRUM-8`) y las 4 interfaces web operativas correspondientes a **HU-009**, **HU-010**, **HU-011** y **HU-012**.*
> * *Y en el **Sprint 4 final**, incorporamos la API HTTP REST v1 con **HU-007** (`SCRUM-34`), el pipeline de Integración Continua con GitHub Actions (`SCRUM-43`) y el refinamiento de los criterios de aceptación del cierre auditado (`SCRUM-54`).*
>
> *Como se evidencia en Jira y en la lista de Pull Requests mergeados a `develop`, **el 100% de las historias de usuario comprometidas para el release del sistema fueron completadas y verificadas**."*

---

### 3. Deuda Técnica y Trabajo Futuro en Jira (1:00 min)
* **Qué mostrar en pantalla:** Vista del Backlog de Jira con los ítems pendientes futuros (`SCRUM-30`, `SCRUM-38`, `SCRUM-29`).
* **Qué decir:**
> *"Como parte del análisis reflexivo sobre la evolución del sistema, identificamos la siguiente deuda técnica y trabajo futuro debidamente registrado en nuestro backlog de Jira:*
> 1. * **Protocolo IoT Streaming (HU-006 / `SCRUM-30`):** En este ciclo priorizamos la API REST HTTP v1; queda en backlog la conexión nativa a brokers MQTT para dispositivos de bajo consumo.*
> 2. * **Notificaciones en Tiempo Real (HU-008 / `SCRUM-38`):** Migrar de renderizado reactivo a WebSockets bidireccionales y Web Push para la consola del CCO.*
> 3. * **Refinamiento de Regla (`SCRUM-29`):** Analizar si golpes de ariete con desviaciones extremas mayores al 50% deben alertar inmediatamente sin esperar los 3 ciclos reglamentarios.*
> 4. * **Persistencia:** Migrar los repositorios en memoria (`InMemoryRepository`) a una base de datos relacional y de series de tiempo como PostgreSQL con TimescaleDB.*
>
> *A continuación, le doy la palabra a mi compañera Manuela Miranda, quien expondrá la arquitectura del código, la ejecución de las pruebas y la demostración de la interfaz en vivo."*

---

## 👩‍💻 PARTE 2: MANUELA MIRANDA (~5:00 a 6:00 min)
### *Arquitectura del Código, Pruebas Estructurales/Funcionales y Demo UI*

### 4. Arquitectura del Código y Pruebas Unitarias en Jest (1:30 min)
* **Qué mostrar en pantalla:**
  1. Árbol de carpetas en VS Code (`src/modules/telemetry`, `anomaly`, `routing`, `closure`, `server.ts`).
  2. Terminal ejecutando:
     ```bash
     npm test -- --coverage
     ```
* **Qué decir:**
> *"Muchas gracias, Estiven. Siguiendo con la parte técnica, en el código aplicamos una arquitectura limpia y modular mediante principios de puertos y adaptadores. Separamos estrictamente la lógica de dominio y los modelos en `src/modules` de la capa de entrega en Express.*
>
> *Para validar el comportamiento estructural del sistema, implementamos una suite en Jest con **178 pruebas unitarias e integración** distribuidas en **8 suites**.*
>
> *(Correr `npm test -- --coverage` en terminal y señalar la tabla)*
>
> *Como pueden observar en el reporte de cobertura en vivo:*
> * *El módulo de **Telemetría** alcanza un **100% de cobertura** total.*
> * *El motor de **Anomalías y Watchdog** alcanza un **98.11%** de cobertura de sentencias y 96.29% de ramas, validando las condiciones de frontera de 10% y 30%.*
> * *El módulo de **Routing territorial** tiene un **91.66%**, cubriendo exhaustivamente los criterios de despacho.*
> * *Y el módulo de **Cierre Auditado** alcanza un **79.41%**, cubriendo la ventana matemática de estabilización y el control de acceso RBAC.*
>
> *Todas las 178 pruebas se ejecutan en 1.4 segundos, permitiendo una retroalimentación inmediata en el pipeline de CI."*

---

### 5. Retos Técnicos del Testing y Pruebas E2E en Playwright (1:30 min)
* **Qué mostrar en pantalla:**
  1. Terminal ejecutando:
     ```bash
     npx playwright test
     ```
* **Qué decir:**
> *"A nivel de diseño de pruebas, enfrentamos 3 retos técnicos fundamentales:*
> 1. * **Simulación de la ventana de 15 minutos:** No era viable esperar 15 minutos de tiempo real en cada ejecución. Lo resolvimos implementando un servicio determinístico de simulación que inyecta secuencias temporales compactas para validar los 15 minutos y las 30 muestras en milisegundos.*
> 2. * **Pruebas de condición compuesta MC/DC:** En el algoritmo de despacho evaluamos combinaciones múltiples de cuadrantes, estado de la cuadrilla y distancias euclidianas para garantizar que nunca se asigne personal ocupado.*
> 3. * **Aislamiento RBAC a nivel DOM:** Nos aseguramos de que los controles restringidos (como el Cierre Forzado) no estuvieran simplemente ocultos por CSS, sino que no fueran renderizados en el DOM para usuarios no autorizados.*
>
> *Para verificar estos escenarios de extremo a extremo y en caja negra, construimos una suite en Playwright con **13 pruebas funcionales**.*
>
> *(Mostrar los 13 checks verdes en la terminal)*
>
> *Los 13 tests pasan al 100%, cubriendo los casos de prueba del plan RTF4 y los criterios de aceptación de SCRUM-54."*

---

### 6. Demostración en Vivo de la Interfaz Web SaaS (2:30 min)
* **Qué mostrar en pantalla:** Navegador en **`http://localhost:3000`**.
* **Qué hacer y decir:**

#### Paso 1: Login con Estética Linear
> *(En la pantalla de Login)*  
> *"Aquí tenemos la aplicación en vivo, rediseñada con la estética minimalista de **Linear**. Observamos el canvas de anillos y ondas de flujo animadas a 60 fps. Para agilizar la demostración, incorporamos botones de acceso rápido por rol. Ingresamos primero como **Operador CCO**."*  
> *(Hacer clic en 'Operador')*

#### Paso 2: Consola CCO y Drawer QA
> *(En la Consola CCO)*  
> *"En la Consola CCO contamos con un App Shell con sidebar colapsable, breadcrumbs contextuales y tarjetas de monitoreo que usan tipografía JetBrains Mono para los valores telemétricos.*
>
> *Abrimos el **Drawer QA** lateral para inyectar telemetría en vivo:*
> 1. *Inyectamos una lectura nominal de **41.2 PSI**: el sensor se mantiene en estado `NORMAL`.*
> 2. *Inyectamos una lectura de **47.0 PSI**: el sistema detecta la desviación mayor al 10% y actualiza reactivamente a estado `WARNING_L2` con color ámbar.*
> 3. *Inyectamos **3 ciclos consecutivos de 60.0 PSI**: se cumple la racha sostenida mayor al 30%, escalando inmediatamente a `CRITICAL_ALERT_L1` en rojo y despachando automáticamente a la cuadrilla técnica disponible más cercana en el cuadrante."*

#### Paso 3: Cierre Técnico Auditado (Rol Supervisor)
> *(Cerrar sesión e iniciar como 'Supervisor', luego ir a 'Cierre Auditado')*  
> *"Ahora cerramos sesión e ingresamos con el rol **Supervisor CCO** hacia la pantalla de Cierre Auditado:*
> 1. *Observamos la **cuenta regresiva en vivo** de los 15 minutos (`15:00` $\to$ `00:00`) y la tabla de muestras de auditoría en tiempo real.*
> 2. *Simulamos la estabilización completa de las 30 muestras en banda nominal: el botón **'Cerrar orden'** se habilita dinámicamente y permite el cierre conforme.*
> 3. *Si durante la auditoría inyectamos una lectura inestable de **62.0 PSI**, el sistema inmediatamente detecta la inestabilidad técnica, aborta la auditoría y regresa la orden al estado `EN_INTERVENCION`.*
> 4. *Finalmente, el panel de **Cierre Forzado** solo está montado en el DOM para el rol Supervisor. Si intentamos confirmar sin justificación técnica, el sistema bloquea la acción exigiendo la justificación obligatoria.*
>
> *Con esto demostramos un sistema robusto, completamente testeado en todas sus capas y listo para su operación. Muchas gracias."*
