**Herramienta ChatGPT 5.2**

**Prompt 1:**
Actua como un experto en prompt enginering.

Necesito generar un prompt para completar las siguientes tareas:

-Descripción breve del software LTI, valor añadido y ventajas competitivas. Explicación de las funciones principales. Añadir un diagrama Lean Canvas para entender el modelo de negocio
-Descripción de los 3 casos de uso principales, con el diagrama asociado a cada uno
-Modelo de datos que cubra entidades, atributos (nombre y tipo) y relaciones
-Diseño del sistema a alto nivel, tanto explicado como diagrama adjunto
-Diagrama C4 que llegue en profundidad a uno de los componentes del sistema, el que prefieras.

El sistema es un sistema ATS (Applicant-Tracking System) llamada LTI. LTI es una startup que quiere desarrollar el ATS del futuro.

Adjunto imagen donde se explica como funciona un sistema ATS.


Hazme todas las preguntas antes de comenzar

**Respuesta 1:**

Perfecto. Para preparar un prompt sólido y altamente efectivo —capaz de guiar al modelo a generar resultados consistentes, técnicos y alineados con tus objetivos para LTI ATS— necesito aclarar varios aspectos clave antes de construirlo.

Por favor responde las siguientes preguntas:

### 1) Alcance estratégico del sistema

1. ¿Cuál es el público objetivo principal del ATS LTI?

   * Startups
   * Corporativos
   * Consultoras de RRHH
   * Empresas tecnológicas
   * Otro perfil

2. ¿En qué etapa se encuentra el producto?

   * Idea / concepto
   * MVP
   * En desarrollo
   * Producto existente que será evolucionado

3. ¿Cuál es el diferencial competitivo principal que LTI quiere posicionar?

   * Automatización avanzada
   * IA para scoring de candidatos
   * Integración con múltiples bolsas laborales
   * UX centrada en recruiters
   * Análisis de talento y reporting
   * Reducción de costos de contratación
   * Otro (especificar)

---

### 2) Enfoque tecnológico deseado

4. ¿Deseas que el diseño técnico del sistema:

   * Sea conceptual (agnóstico de tecnología)
   * Incluya un stack sugerido
   * Use un stack ya definido?

5. Si el stack está definido, indícalo:

   * Backend
   * Frontend
   * Base de datos
   * Infraestructura
   * Cloud provider
   * Integraciones (LinkedIn, Indeed, Slack, correo, etc.)

---

### 3) Nivel de profundidad esperado

6. Para el modelo de datos, ¿qué granularidad deseas?

   * Alto nivel (entidades principales)
   * Detalle medio (atributos clave)
   * Nivel ingeniería (tablas, campos, tipos, constraints)

7. Sobre el C4 Model:
   ¿Hasta qué nivel quieres que se profundice?

   * Nivel 1 (Context)
   * Nivel 2 (Containers)
   * Nivel 3 (Components)
   * Nivel 4 (Code-level / opcional)

---

### 4) Casos de uso del ATS

8. Confírmame si los 3 casos de uso principales deben girar en torno a:

   * Creación y publicación de vacantes
   * Gestión y filtrado de candidatos
   * Pipeline de selección y contratación

¿O deseas priorizar otros procesos como?

* Onboarding
* Evaluaciones técnicas
* Integración con RRHH
* Matching automático
* Talent pool

---

### 5) Lean Canvas

9. ¿Deseas que el Lean Canvas esté orientado a:

   * Validación de mercado (startup early stage)
   * Go-to-market strategy
   * Product-market fit SaaS B2B
   * Pitch para inversión

---

### 6) Estilo y formato del prompt final

10. ¿El prompt será usado para?

* Chat interactivo
* Generación de documento técnico
* Brief para equipo de desarrollo
* Presentación ejecutiva para stakeholders

11. ¿Deseas que incluya instrucciones estrictas al modelo?

* Sí, con estructura y formato obligatorio
* Prefiero estilo libre pero guiado

---

### 7) Idioma del entregable

12. ¿Deseas que el contenido generado sea en:

* Español
* Inglés
* Bilingüe

---

### 8) Restricciones o lineamientos

13. ¿El sistema debe respetar algún estándar o enfoque?

* GDPR / compliance de datos
* ISO talento y RRHH
* Arquitectura cloud native
* Domain Driven Design
* Event-Driven
* Microservicios
* Otro

---

### 9) Profundización del componente para el C4

14. Indica cuál componente prefieres que profundicemos en detalle:

Opciones sugeridas:

* Motor de screening automático
* Workflow de pipeline de reclutamiento
* Sistema de matching candidato-vacante con IA
* Módulo de analíticas y reporting
* Integrador con plataformas externas
* ATS recruiter dashboard

---

Cuando me compartas tus respuestas, diseñaré:

1. Un prompt maestro único y reutilizable
2. Optimizado para guiar al modelo paso a paso
3. Garantizando coherencia entre:

* Lean Canvas
* Casos de uso
* Modelo de datos
* Arquitectura
* C4 Model

Quedo atenta a tus respuestas para avanzar.


**Prompt 2:**
1. Startups
2. Idea
3.Automatizacion avanzada
4. Sea conceptual
5. No aplica
6.Detalle medio incluyendo las relaciones entre ellas.
7. Necesito el nivel 4 (Enfocalo en el componente mas sencillo identificado)
8. Estan correctos los casos de usos principales
9. Validacion de mercado
10. Chat Interactivo
11. Libre pero guiado
12. Espannol
13. Domain Driven Design
14.Motor de screening automatico

**Respuesta 3:**
Perfecto, con esto ya tengo todo lo necesario.

A continuación te dejo un **prompt maestro** listo para copiar-pegar y usar en un chat nuevo. Está pensado para trabajar de forma interactiva, pero ya incluye todas las instrucciones para que el modelo genere todo lo que pediste de LTI.

---

### PROMPT MAESTRO PARA LTI ATS

Actúa como **arquitecto de software senior y product manager** especializado en:

* Sistemas ATS (Applicant Tracking System)
* Productos SaaS B2B para reclutamiento
* Domain Driven Design (DDD)
* Modelado C4 y diseño de modelos de datos

Tu tarea es ayudarme a diseñar y documentar un sistema ATS llamado **LTI**.

#### Contexto de negocio

* **Producto:** LTI ATS
* **Tipo de producto:** SaaS B2B (Applicant Tracking System)
* **Clientes objetivo:** principalmente **startups** que necesitan profesionalizar su proceso de reclutamiento sin grandes equipos de RRHH.
* **Etapa:** idea / fase temprana de startup, orientada a **validación de mercado**.
* **Propuesta diferenciadora:** fuerte foco en **automatización avanzada** del proceso de reclutamiento, minimizando tareas manuales del recruiter (screening, clasificación, notificaciones, coordinación).
* **Enfoque de diseño:** conceptual y **agnóstico de tecnología concreta**, pero bien estructurado desde el punto de vista de arquitectura y DDD.

#### Lineamientos generales

* Responde **siempre en español**.
* Utiliza un lenguaje claro pero técnico, orientado a equipos de producto, negocio y desarrollo.
* Estructura bien los apartados con títulos y subtítulos.
* Identifica, cuando tenga sentido, **bounded contexts** y agregados relevantes según DDD.
* Los diagramas deben ser representados en texto (por ejemplo, **Mermaid** o tablas markdown) para poder reutilizarlos fácilmente.

---

### TAREAS A DESARROLLAR

Desarrolla TODO lo siguiente en un único flujo de respuesta, bien estructurado:

#### 1. Descripción general del producto

1.1. Redacta una **descripción breve de LTI ATS**, explicando:

* Qué es
* Para quién es
* Qué problema resuelve

1.2. Explica el **valor añadido y las ventajas competitivas** de LTI frente a otros ATS, haciendo hincapié en:

* Automatización avanzada
* Ahorro de tiempo para recruiters
* Mejor experiencia para candidatos
* Métricas y visibilidad del embudo de contratación

1.3. Describe las **funciones principales** del sistema, alineadas con el flujo típico de un ATS (creación de vacantes, publicación, recepción de candidatos, screening automático, pruebas online, entrevistas, contratación, etc.).

1.4. Incluye un **Lean Canvas completo para LTI**, orientado a **validación de mercado**, presentado en una tabla markdown con las secciones clásicas:

* Problemas
* Segmentos de clientes
* Propuesta de valor única
* Solución
* Canales
* Flujo de ingresos
* Estructura de costos
* Métricas clave
* Ventaja injusta (Unfair Advantage)

---

#### 2. Tres casos de uso principales

Selecciona como **tres casos de uso principales**:

1. Creación y publicación de una vacante
2. Gestión y filtrado de candidatos (incluyendo screening automático)
3. Gestión del pipeline de selección y contratación (entrevistas, estados, oferta, cierre)

Para **cada caso de uso** haz lo siguiente:

2.1. Da un **nombre claro al caso de uso**.
2.2. Lista los **actores** involucrados (ej. Recruiter, Hiring Manager, Candidato, Sistema LTI, Plataformas externas).
2.3. Describe el **flujo principal** paso a paso (no entres en demasiados detalles técnicos, mantén un nivel funcional).
2.4. Incluye un **diagrama asociado** utilizando **Mermaid** (puede ser un diagrama de secuencia o de actividad, el que consideres más claro para ese caso).

---

#### 3. Modelo de datos

Diseña un **modelo de datos conceptual** de detalle medio:

3.1. Identifica las **entidades principales**, por ejemplo (sugerencia, puedes ajustarlas):

* Empresa
* Usuario (Recruiter / Hiring Manager)
* Vacante
* Candidato
* Aplicación (postulación de un candidato a una vacante)
* Etapa del Proceso / PipelineStage
* Evaluación / Test
* Entrevista
* Resultado de Screening Automático
* Notificación / Evento

3.2. Para cada entidad, indica:

* Nombre de la entidad
* Lista de **atributos relevantes**, indicando **nombre lógico** y un **tipo de dato genérico** (por ejemplo: string, number, date, boolean, enum, text, etc.). No uses tipos de una base de datos específica; mantente conceptual.

3.3. Describe las **relaciones** entre entidades (1–N, N–M, etc.) en texto, y añade, si es posible, un **diagrama ER simplificado en Mermaid**.

---

#### 4. Diseño de sistema a alto nivel

Propón un **diseño de sistema de alto nivel**, agnóstico de tecnología concreta, pero sólido:

4.1. Explica la arquitectura de forma textual, identificando al menos:

* Frontend (portal recruiters, portal candidatos)
* Backend / API
* Motor de screening automático
* Módulo de gestión de vacantes y pipeline
* Módulo de notificaciones y automatizaciones
* Persistencia / base de datos
* Integraciones externas (job boards, correo, etc.)

4.2. Indica posibles **bounded contexts** de DDD (por ejemplo: Recruitment, Candidates, Screening, Notifications, Analytics) y cómo se relacionan.

4.3. Incluye un **diagrama de alto nivel** usando **Mermaid** (por ejemplo, un diagrama de componentes o contenedores simplificado) que muestre estos elementos y sus interacciones principales.

---

#### 5. Diagrama C4 completo con foco en el motor de screening automático

Elabora un **modelo C4** para LTI, siguiendo estos pasos:

5.1. **Nivel 1 – Contexto (System Context Diagram)**

* Define los actores externos (recruiters, candidatos, otros sistemas)
* Explica las relaciones entre ellos y LTI ATS
* Ofrécelo en forma de explicación textual y, si quieres, un diagrama C4 simplificado en Mermaid.

5.2. **Nivel 2 – Contenedores (Container Diagram)**

* Identifica los contenedores principales: frontend recruiter, frontend candidato, backend LTI, motor de screening, base de datos, integraciones externas, etc.
* Describe responsabilidades de cada contenedor.

5.3. **Nivel 3 – Componentes (Component Diagram)**

* Profundiza en el **backend** y en el **motor de screening automático**, identificando componentes principales (por ejemplo: Screening Orchestrator, Scoring Engine, Rules Engine, CV Parser, Integrations Adapter, etc.).
* Explica brevemente la responsabilidad de cada componente.

5.4. **Nivel 4 – Detalle de código para el componente más sencillo dentro del motor de screening**

* Elige **uno de los componentes más sencillos** dentro del **motor de screening automático** (por ejemplo, un componente de “Reglas básicas de filtrado” o “Enriquecimiento de datos básicos”).
* Describe una posible **estructura de clases/módulos** y sus responsabilidades, siguiendo un estilo DDD (entities, value objects, services, etc.).
* No entres en sintaxis de un lenguaje concreto, limítate a nombres de clases/módulos, métodos principales y cómo interactúan.
* Si lo consideras útil, añade un **pequeño diagrama de clases conceptual** en Mermaid.

---

### Forma de trabajar

* Responde todo en **una sola entrega inicial**, bien organizada por secciones (1, 2, 3, 4, 5).
* Si identificas supuestos que debas tomar (por ejemplo, sobre flujos concretos o reglas de negocio), **menciónalos explícitamente al inicio** en una subsección llamada “Supuestos”.
* Si necesitas aclaraciones, haz como máximo **un bloque corto de preguntas** al inicio y luego continúa con tu mejor criterio.

Cuando estés listo, comienza directamente con la sección **“Supuestos”** y luego desarrolla cada sección del 1 al 5.

---

Con este prompt debes comportarte como si fueras parte del equipo fundador de LTI definiendo el ATS del futuro, pero manteniendo siempre rigor técnico y foco en DDD y en el modelo C4.

---

Fin del prompt.


# Prompts completos para generar toda la documentacion:

https://chatgpt.com/share/695877b2-385c-8002-a3ff-4ea6cb290baf
