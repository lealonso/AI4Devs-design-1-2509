# Descripción general del producto, valor añadido, funciones principales y Lean Canvas

## Supuestos de contexto (validados para este paso)

* LTI ATS es una plataforma **SaaS por suscripción**.
* Público objetivo: **startups LATAM de 20–50 empleados**.
* Decisor principal de compra: **Founder / CEO**.
* Mercado inicial: **validación temprana** en empresas generalistas.
* Propuesta de valor prioriza:

  * mejor selección mediante screening estructurado, y
  * estandarización del proceso de reclutamiento.
* Enfoque estratégico: **automatización basada en reglas y heurísticas**, no IA compleja en MVP.
* Automatismos CORE en primera versión:

  * reglas automáticas de descarte básico,
  * clasificación automática de CVs,
  * recordatorios automáticos a recruiters.
* Métrica clave de validación:

  * **reducción del tiempo de revisión de candidatos**.
* Modelo de monetización:

  * **pago por usuario**.
* Posicionamiento aspiracional:

  * “**La plataforma de contratación simple y eficiente**”.

---

## 1. Descripción breve de LTI ATS

**LTI es una plataforma ATS SaaS diseñada para startups que necesitan estructurar, estandarizar y automatizar su proceso de reclutamiento sin depender de grandes equipos de RRHH.**

Su objetivo principal es **reducir el tiempo que los recruiters dedican a revisar candidatos**, mediante:

* screening automático basado en reglas,
* clasificación estructurada de perfiles,
* organización del pipeline de selección,
* recordatorios y automatismos operativos.

LTI se orienta especialmente a empresas que hoy reclutan de forma manual (spreadsheets, correos, mensajes informales) y desean evolucionar hacia un proceso **ordenado, repetible y medible**.

---

## 2. Valor añadido y ventajas competitivas

### 2.1. Enfoque en automatización pragmática (no IA innecesaria en MVP)

A diferencia de otros ATS que priorizan complejidad funcional o features poco utilizados, LTI se centra en:

* automatismos simples pero de alto impacto operativo,
* reglas de descarte objetivo,
* estandarización del pipeline,
* priorización automática de candidatos más relevantes.

Su ventaja está en **hacer eficiente el reclutamiento para startups pequeñas**, donde el tiempo del founder o hiring manager es limitado.

---

### 2.2. Ventajas competitivas clave

1. **Screening automático basado en reglas**

   * filtros mínimos configurables,
   * validación de requisitos obligatorios,
   * descarte automático objetivo y documentado.

2. **Clasificación y priorización estructurada**

   * agrupación de candidatos por nivel de ajuste,
   * organización visual del pipeline,
   * reducción de esfuerzo cognitivo en la selección inicial.

3. **Proceso de reclutamiento estandarizado**

   * flujos definidos y repetibles,
   * mismo criterio evaluador entre vacantes,
   * menor dependencia de decisiones improvisadas.

4. **Automatización administrativa**

   * recordatorios al recruiter,
   * seguimiento del pipeline,
   * visibilidad del avance de cada vacante.

5. **Curva de adopción baja**

   * pensado para empresas sin procesos previos,
   * rápida configuración,
   * funcionalidad enfocada a necesidades reales de startups.

---

## 3. Funciones principales del sistema (alineadas al flujo ATS)

1. **Creación de vacantes**

   * definición de requisitos mínimos,
   * competencias deseadas,
   * reglas básicas de descarte automáticas.

2. **Publicación de ofertas**

   * generación de página pública de la vacante,
   * recepción centralizada de candidatos.

3. **Recepción y registro de aplicaciones**

   * carga manual o automática,
   * unificación de información del candidato.

4. **Screening automático basado en reglas**

   * validación de requisitos excluyentes,
   * descarte automático documentado,
   * clasificación inicial de perfiles.

5. **Clasificación y priorización**

   * shortlist automática,
   * agrupación por nivel de ajuste.

6. **Gestión del pipeline de selección**

   * estados configurables del proceso,
   * historial del candidato.

7. **Recordatorios y seguimiento**

   * candidatos sin gestionar,
   * vacantes estancadas,
   * acciones pendientes.

8. **Trazabilidad y registro estructurado**

   * todas las decisiones quedan documentadas,
   * mejora futura para analytics.

---

## 4. Lean Canvas para LTI (orientado a validación de mercado)

| Bloque                       | Contenido                                                                                                                                                                                                                    |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Problemas**                | + Reclutamiento manual y desorganizado en startups  + Tiempo excesivo revisando candidatos  + Falta de criterios objetivos de descarte  + Procesos distintos entre reclutadores  + Dependencia de hojas de cálculo y correos |
| **Segmentos de clientes**    | + Startups LATAM de 20–50 empleados  + Founder / CEO como decisor   + Hiring manager-operativo como usuario principal                                                                                                        |
| **Propuesta de valor única** | **“La plataforma de contratación simple y eficiente para startups, que estandariza el proceso de selección y reduce el tiempo de revisión de candidatos mediante screening automático basado en reglas.”**                   |
| **Solución**                 | + Screening automático de requisitos mínimos  + Clasificación y shortlist automática  + Pipeline estructurado y repetible  + Recordatorios automáticos                                                                       |
| **Canales**                  | + Referencias y networking startup  + Comunidades tech y emprendedores  + Partners de consultoría pequeña  + Demo directa y onboarding guiado                                                                                |
| **Flujo de ingresos**        | + Suscripción SaaS por usuario activo                                                                                                                                                                                        |
| **Estructura de costos**     | + Desarrollo de producto  + Infraestructura SaaS  + Soporte y atención temprana  + Ventas directas y marketing nicho                                                                                                         |
| **Métricas clave**           | + Reducción del tiempo de revisión inicial  + % candidatos clasificados automáticamente  + % vacantes gestionadas en pipeline                                                                                                |
| **Ventaja injusta**          | + Foco exclusivo en startups pequeñas + Simplicidad operativa + Automatización pragmática en MVP                                                                                                                             |




# Casos de uso principales y diagramas asociados

## Supuestos funcionales confirmados para este paso

- Creador principal de vacantes: **Recruiter interno**  
- Reglas automáticas configuradas como **requisitos deseables** (no excluyentes)  
- Publicación inicial en **página pública generada por LTI**  
- Fuente principal de candidatos: **formulario del portal LTI**  
- Descarte automático: clasificación con etiqueta **“no cumple”** (no bloquea candidatos)  
- No se registra motivo explícito de descarte en MVP  
- Pipeline de selección con **etapas fijas** definidas por el sistema  
- Movimiento entre etapas permitido a **Recruiter y Hiring Manager**  
- Registro de actividad limitado a **eventos principales**  
- Clasificación automática solo etiqueta sugerida  
- Recruiter puede modificar clasificación **dejando registro del cambio**  
- Recordatorios automáticos priorizan **candidatos sin revisar**  
- Frecuencia de recordatorios: **semanal**  


---

## Caso de Uso 1 — Creación y publicación de una vacante

### Actores
- **Recruiter interno** (primario)  
- **Hiring Manager** (consulta / validación)  
- **Sistema LTI ATS**  

### Flujo principal

1. El recruiter crea una nueva vacante.  
2. Define título, descripción, requisitos deseables y criterios de clasificación.  
3. El sistema valida los campos mínimos.  
4. La vacante se guarda en estado **Borrador**.  
5. El Hiring Manager puede revisar el contenido (opcional).  
6. El recruiter publica la vacante.  
7. LTI genera una **página pública** de la oferta.  
8. Se activa el **pipeline predefinido**.  
9. La vacante queda lista para recibir postulaciones.  


### Diagrama (Mermaid — Secuencia)

```mermaid
sequenceDiagram
    participant R as Recruiter
    participant HM as Hiring Manager
    participant LTI as Sistema LTI

    R->>LTI: Crear nueva vacante
    LTI-->>R: Formulario de creación
    R->>LTI: Completa requisitos y criterios
    LTI-->>R: Validación de campos mínimos
    R->>LTI: Guardar como Borrador

    HM->>LTI: Consulta vacante (opcional)

    R->>LTI: Publicar vacante
    LTI-->>R: Generar página pública
    LTI-->>R: Activar pipeline predefinido
```


---

## Caso de Uso 2 — Recepción de candidatos y screening automático

### Actores
- **Candidato**  
- **Sistema LTI ATS**  
- **Recruiter**  
- **Hiring Manager** (consulta)  

### Flujo principal

1. El candidato accede a la página pública.  
2. Completa el **formulario de postulación**.  
3. LTI registra datos del candidato y CV.  
4. El sistema ejecuta **screening automático basado en reglas**:  
   - compara respuestas vs requisitos deseables  
   - asigna etiqueta inicial:  
     - Sugerido  
     - Potencial  
     - No cumple  
5. El sistema **no descarta candidatos**, solo etiqueta.  
6. El candidato queda **pendiente de revisión**.  
7. El recruiter revisa primero los sugeridos.  
8. Puede confirmar o modificar la clasificación.  
9. Se registra evento de **reclasificación manual**.  
10. El candidato entra al pipeline.  


### Diagrama (Mermaid — Actividad)

```mermaid
flowchart TD

A[Formulario de postulación] --> B[Registro del candidato en LTI]
B --> C[Screening automático por reglas]
C --> D{Cumple criterios deseables?}

D -- Sí --> E[Etiqueta: Sugerido]
D -- Parcial --> F[Etiqueta: Potencial]
D -- No --> G[Etiqueta: No cumple]

E --> H[Estado: Pendiente de revisión]
F --> H
G --> H

H --> I[Recruiter revisa]
I --> J{Modificar clasificación?}

J -- Sí --> K[Registrar cambio manual]
J -- No --> L[Mantener clasificación automática]

K --> M[Entrar a pipeline]
L --> M
```


---

## Caso de Uso 3 — Gestión del pipeline de selección y contratación

### Actores
- **Recruiter**  
- **Hiring Manager**  
- **Sistema LTI ATS**  

### Etapas fijas del pipeline (MVP)

1. Recibido  
2. En revisión  
3. Preseleccionado  
4. Entrevista  
5. Oferta  
6. Cerrado (Contratado / No contratado)  

### Flujo principal

1. El candidato entra en **Recibido**.  
2. Recruiter o Hiring Manager lo mueven a etapas siguientes.  
3. LTI registra **evento principal** por cada movimiento.  
4. Se mantiene historial mínimo del proceso.  
5. Si hay inactividad:
   - el sistema detecta candidatos sin gestionar  
   - programa **recordatorio semanal** al recruiter  
6. El proceso finaliza en:
   - Contratado  
   - No contratado  


### Diagrama (Mermaid — Pipeline)

```mermaid
flowchart LR

A[Recibido] --> B[En revisión]
B --> C[Preseleccionado]
C --> D[Entrevista]
D --> E[Oferta]
E --> F[Contratado]
E --> G[No contratado]
```


### Registro mínimo de actividad (MVP)

- Cambio de etapa  
- Cambio de clasificación  
- Usuario responsable  
- Fecha y hora  


### Automatismo asociado

- Detección de **candidatos sin revisar**  
- Envío de **recordatorio semanal** al recruiter  




#  Modelo de datos conceptual de LTI ATS

## 3.1. Supuestos de diseño

- LTI es un sistema **multi-empresa** (multi-tenant)
- Un **Usuario** pertenece siempre a **una sola Empresa**
- El **Candidato** es **global** (no ligado a una empresa específica)
- Un mismo candidato puede postularse a vacantes de distintas empresas
- En una misma empresa solo puede existir **una aplicación activa** por candidato
- Se modela explícitamente:
  - **Candidato** global
  - **Aplicación** como postulación (Candidate ↔ Vacante)
- Se incluye:
  - **Actividad** como log mínimo de eventos
  - **Notificación** para recordatorios
  - **Rol** como entidad separada
- Se dejan fuera del MVP:
  - entrevistas
  - evaluaciones/tests
  - notas avanzadas


---

## 3.2. Entidades principales

1. **Empresa**
2. **Rol**
3. **Usuario**
4. **Vacante**
5. **Candidato (global)**
6. **Aplicación (postulación)**
7. **Actividad (log de eventos)**
8. **Notificación**


---

## 3.3. Detalle de entidades y atributos


### 3.3.1. Empresa

| Atributo | Tipo | Descripción |
|---------|------|-------------|
| idEmpresa | number | Identificador único |
| nombreComercial | string | Nombre visible |
| razonSocial | string | Nombre legal |
| pais | string | País principal |
| ciudad | string | Ciudad principal |
| tamanoEmpresa | enum | Rango de tamaño |
| fechaRegistro | date | Fecha de alta |
| activa | boolean | Estado |


### 3.3.2. Rol

| Atributo | Tipo | Descripción |
|---------|------|-------------|
| idRol | number | Identificador único |
| nombreRol | enum | ADMIN / RECRUITER / HIRING_MANAGER |
| descripcion | string | Descripción breve |


### 3.3.3. Usuario

| Atributo | Tipo | Descripción |
|---------|------|-------------|
| idUsuario | number | Identificador |
| idEmpresa | number (FK) | Empresa |
| idRol | number (FK) | Rol |
| nombre | string | Nombre |
| apellido | string | Apellido |
| email | string | Email único por empresa |
| hashPassword | string | Hash |
| activo | boolean | Acceso |
| fechaAlta | date | Alta |
| ultimoAcceso | datetime | Último login |


### 3.3.4. Vacante

| Atributo | Tipo | Descripción |
|---------|------|-------------|
| idVacante | number | Identificador |
| idEmpresa | number (FK) | Empresa |
| titulo | string | Título del puesto |
| descripcion | text | Descripción |
| ubicacion | string | Ubicación |
| tipoContrato | enum | Tipo |
| fechaCreacion | date | Fecha |
| estadoVacante | enum | BORRADOR / PUBLICADA / CERRADA |
| urlPublica | string | URL generada |
| requisitosDeseables | text | Requisitos |
| criteriosClasificacion | text | Reglas |
| fechaPublicacion | date | Publicación |
| fechaCierre | date | Cierre |


### 3.3.5. Candidato (global)

| Atributo | Tipo | Descripción |
|---------|------|-------------|
| idCandidato | number | Identificador |
| nombre | string | Nombre |
| apellido | string | Apellido |
| email | string | Email |
| telefono | string | Teléfono |
| ubicacion | string | Ciudad / país |
| aniosExperiencia | number | Años de experiencia |
| areaPrincipal | string | Área profesional |
| pretensionSalarial | number | Pretensión |
| cvUrl | string | Referencia a archivo |
| fechaRegistro | date | Registro |


### 3.3.6. Aplicación (postulación)

| Atributo | Tipo | Descripción |
|---------|------|-------------|
| idAplicacion | number | Identificador |
| idCandidato | number (FK) | Candidato |
| idVacante | number (FK) | Vacante |
| idEmpresa | number (FK) | Empresa |
| fechaPostulacion | date | Fecha |
| estadoPipeline | enum | Estados del pipeline |
| clasificacionAutomatica | enum | SUGERIDO / POTENCIAL / NO_CUMPLE |
| clasificacionManual | enum | Manual o SIN_CAMBIOS |
| origen | enum | PORTAL_LTI (MVP) |
| comentariosInternos | text | Comentarios |
| ultimaActualizacion | datetime | Última acción |

**Restricción conceptual sugerida:**  
No más de **una aplicación activa** por (idCandidato, idEmpresa).


### 3.3.7. Actividad (log)

| Atributo | Tipo | Descripción |
|---------|------|-------------|
| idActividad | number | Identificador |
| idAplicacion | number (FK) | Aplicación |
| idUsuario | number (FK) | Usuario |
| tipoActividad | enum | CAMBIO_ESTADO / CAMBIO_CLASIFICACION / NOTA |
| estadoAnterior | string | Valor previo |
| estadoNuevo | string | Valor nuevo |
| descripcion | text | Descripción |
| fechaHora | datetime | Momento del evento |


### 3.3.8. Notificación

| Atributo | Tipo | Descripción |
|---------|------|-------------|
| idNotificacion | number | Identificador |
| idUsuarioDestino | number (FK) | Usuario |
| idEmpresa | number (FK) | Empresa |
| tipoNotificacion | enum | CANDIDATOS_SIN_REVISAR |
| fechaProgramada | datetime | Programación |
| fechaEnviada | datetime | Envío |
| leida | boolean | Estado |
| payloadResumen | text | Resumen asociado |


---

## 3.4. Relaciones principales

- Empresa 1 ── N Usuario  
- Empresa 1 ── N Vacante  
- Empresa 1 ── N Aplicación  
- Rol 1 ── N Usuario  
- Candidato 1 ── N Aplicación  
- Vacante 1 ── N Aplicación  
- Aplicación 1 ── N Actividad  
- Usuario 1 ── N Actividad  
- Usuario 1 ── N Notificación  
- Empresa 1 ── N Notificación  


---

## 3.5. Diagrama ER (Mermaid)

```mermaid
erDiagram

    EMPRESA ||--o{ USUARIO : tiene
    EMPRESA ||--o{ VACANTE : publica
    EMPRESA ||--o{ APLICACION : recibe
    EMPRESA ||--o{ NOTIFICACION : contextualiza

    ROL ||--o{ USUARIO : define

    CANDIDATO ||--o{ APLICACION : realiza
    VACANTE ||--o{ APLICACION : recibe

    APLICACION ||--o{ ACTIVIDAD : genera

    USUARIO ||--o{ ACTIVIDAD : registra
    USUARIO ||--o{ NOTIFICACION : recibe
```


# Diseño del sistema a alto nivel (arquitectura conceptual)

## 4.1. Supuestos de arquitectura

- Arquitectura: **monolito modular** (un solo backend con módulos internos bien delimitados)
- Enfoque: **Domain Driven Design (DDD)** con bounded contexts dentro del monolito
- Frontends MVP:
  - **Portal web Recruiter / Hiring Manager** (backoffice)
  - **Mini portal Candidato** (puede ver estado de su aplicación)
- Integraciones externas (job boards, etc.): solo **mencionadas a futuro**, no parte del MVP
- Notificaciones:
  - **Notification Service** modelado como contenedor lógico separado (dentro del monolito)
  - Canal principal: **email**
- Datos:
  - **Única base de datos multitenant** con discriminador `idEmpresa`
- Diseño centrado en **módulos funcionales**, sin profundizar en logging/observabilidad
- Diagrama: vista tipo **contenedores** (Frontends / Backend / DB / Motor de Screening / Notificaciones)


---

## 4.2. Bounded contexts (DDD) dentro del monolito

Dentro del backend monolítico, organizamos el dominio en los siguientes **bounded contexts**:

1. **Accounts and Tenancy Context**
   - Empresa
   - Usuario
   - Rol
   - Gestión de tenants (multi-empresa, `idEmpresa`)

2. **Recruitment Context**
   - Vacante
   - Pipeline de estados por vacante
   - Publicación de vacantes
   - Configuración de requisitos deseables y criterios de clasificación

3. **Candidates Context**
   - Candidato global
   - Datos básicos del candidato
   - Gestión de CV (`cvUrl`)

4. **Applications Context**
   - Aplicación (postulación)
   - Estado del pipeline por aplicación
   - Clasificación automática y manual
   - Reglas de negocio (una aplicación activa por candidato/empresa)

5. **Screening Context**
   - Motor de screening basado en reglas (heurísticas)
   - Evaluación de postulaciones contra criterios de la vacante
   - Asignación de etiquetas SUGERIDO / POTENCIAL / NO_CUMPLE

6. **Notifications Context**
   - Notificación
   - Lógica de recordatorios (candidatos sin revisar, semanal)
   - Orquestación del envío de emails


---

## 4.3. Contenedores principales del sistema

A alto nivel, el sistema LTI ATS se compone de los siguientes contenedores:

1. **Frontend Recruiter / Hiring Manager (Web Backoffice)**
   - Permite:
     - crear y publicar vacantes
     - revisar y clasificar candidatos
     - gestionar pipeline
     - ver notificaciones básicas
   - Se comunica con el Backend LTI vía **API HTTP/JSON**.

2. **Frontend Candidato (Mini portal)**
   - Permite al candidato:
     - ver detalle de la vacante
     - aplicar vía formulario
     - consultar el estado básico de su postulación
   - Se comunica con el Backend LTI vía **API HTTP/JSON**.

3. **Backend LTI Monolito (Domain App Server)**
   - Implementa todos los bounded contexts DDD
   - Expone una **API REST/HTTP** para los frontends
   - Módulos internos principales:
     - Accounts and Tenancy
     - Recruitment
     - Candidates
     - Applications
     - Screening Engine
     - Notification Service

4. **Screening Engine (contenedor lógico dentro del backend)**
   - Motor de reglas de screening:
     - recibe datos de la aplicación y la vacante
     - aplica heurísticas
     - devuelve clasificación automática
   - Forma parte del monolito, pero se trata como contenedor lógico independiente.

5. **Notification Service (contenedor lógico dentro del backend)**
   - Identifica candidatos sin revisar
   - Programa y dispara notificaciones semanales
   - Envía emails a través de un proveedor externo

6. **Database (DB Multitenant)**
   - Almacena:
     - Empresas, Usuarios, Roles
     - Vacantes
     - Candidatos
     - Aplicaciones
     - Actividades (log)
     - Notificaciones
   - Multi-tenant: entidades relevantes discriminan por `idEmpresa`.

7. **Email Provider (Servicio externo)**
   - Proveedor SMTP / API de envío de correo
   - Utilizado por el Notification Service para enviar emails


---

## 4.4. Flujos típicos a alto nivel


### 4.4.1. Creación y publicación de vacante

1. El recruiter accede al **Frontend Backoffice**.
2. El frontend llama al **Backend LTI** (Recruitment Context).
3. El backend almacena la vacante en la **DB** (con `idEmpresa`).
4. Al publicar, el backend genera una URL pública para el **Frontend Candidato**.


### 4.4.2. Postulación con screening automático

1. El candidato usa el **Frontend Candidato** y envía el formulario.
2. El frontend llama al **Backend LTI** (Candidates + Applications).
3. El backend:
   - crea/actualiza el **Candidato** global
   - crea la **Aplicación** asociada
4. El backend delega al **Screening Engine**:
   - el motor evalúa y devuelve la clasificación automática
5. El backend actualiza la **Aplicación** con la clasificación automática.
6. En el siguiente ciclo de tareas, el **Notification Service**:
   - identifica aplicaciones pendientes de revisión
   - programa notificaciones al recruiter.


### 4.4.3. Recordatorios semanales

1. El **Notification Service** ejecuta un job semanal.
2. Consulta la **DB**:
   - encuentra candidatos sin revisar
   - genera **Notificaciones** asociadas a usuarios.
3. Envía emails a través del **Email Provider**.
4. Marca notificaciones como enviadas.


---

## 4.5. Diagrama de contenedores (Mermaid corregido)

```mermaid
flowchart LR

    subgraph ClientSide[Cliente]
        RUI[Frontend Recruiter / Hiring Manager - Backoffice]
        CUI[Frontend Candidato - Mini portal]
    end

    subgraph Backend[LTI ATS - Backend Monolito]
        API[API HTTP - Aplicacion de Dominio]

        subgraph Domain[Bounded Contexts DDD]
            ACC[Accounts and Tenancy]
            REC[Recruitment]
            CAN[Candidates]
            APP[Applications]
            SCR[Screening Engine]
            NOTIF[Notification Service]
        end
    end

    DB[(DB Multitenant - idEmpresa)]
    EMAIL[(Proveedor de Email - SMTP / API)]

    RUI -->|HTTP/JSON| API
    CUI -->|HTTP/JSON| API

    API --> ACC
    API --> REC
    API --> CAN
    API --> APP
    API --> SCR
    API --> NOTIF

    ACC --> DB
    REC --> DB
    CAN --> DB
    APP --> DB
    NOTIF --> DB

    NOTIF -->|Envio de correo| EMAIL
```


# Modelo C4 con foco en el motor de screening automático

## 5.0. Supuestos específicos de screening

- Reglas de screening admiten operadores **>, <, =, IN**, etc.
- Existen:
  - **reglas globales** definidas por Admin de empresa
  - **reglas específicas de vacante** definidas por recruiter
- Cuando una regla no se cumple:
  - impacta la **clasificación automática**
  - se registra el **motivo o regla incumplida**
- Lógica conceptual:
  - Cumple todas las reglas clave → **SUGERIDO**
  - Cumple parcialmente → **POTENCIAL**
  - Cumple pocas o ninguna → **NO_CUMPLE**
- No hay score visible (solo 3 estados).
- El motor se ejecuta cuando:
  - se crea una **Aplicación**
  - se edita una **Vacante**
  - se actualiza un **Candidato**
- La **clasificación manual tiene prioridad absoluta** sobre la automática.


---

## 5.1. C4 Nivel 1 — System Context

### Descripción

LTI ATS es un sistema SaaS que interactúa con:

- Recruiter
- Hiring Manager
- Admin de Empresa
- Candidato
- Email Provider (externo)

### Alcance de responsabilidades

- Publicación de vacantes y postulaciones
- Ejecución del **screening automático**
- Gestión del pipeline
- Envío de recordatorios

### Diagrama Nivel 1

```mermaid
flowchart LR

    CAND[Candidato]
    REC[Recruiter]
    HM[Hiring Manager]
    ADMIN[Admin Empresa]

    LTI[LTI ATS Sistema SaaS]

    EMAIL[Email Provider]

    CAND <-->|HTTP Web| LTI
    REC <-->|HTTP Web| LTI
    HM <-->|HTTP Web| LTI
    ADMIN <-->|HTTP Web| LTI

    LTI -->|Envio email| EMAIL
```


---

## 5.2. C4 Nivel 2 — Contenedores

### Contenedores principales

- Frontend Recruiter / Hiring
- Frontend Candidato
- Backend LTI Monolito
- Screening Engine (contenedor lógico interno)
- Notification Service
- Database Multitenant
- Email Provider

### Diagrama Nivel 2

```mermaid
flowchart LR

    subgraph ClientSide[Cliente]
        RUI[Frontend Recruiter Hiring]
        CUI[Frontend Candidato]
    end

    subgraph Backend[LTI ATS Backend Monolito]
        API[API HTTP]
        subgraph Domain[Dominios DDD]
            MOD_ACC[Accounts and Tenancy]
            MOD_REC[Recruitment]
            MOD_CAN[Candidates]
            MOD_APP[Applications]
        end
        SCR_ENGINE[Screening Engine]
        NOTIF_SVC[Notification Service]
    end

    DB[(DB Multitenant)]
    EMAIL[Email Provider]

    RUI -->|HTTP JSON| API
    CUI -->|HTTP JSON| API

    API --> MOD_ACC
    API --> MOD_REC
    API --> MOD_CAN
    API --> MOD_APP
    API --> SCR_ENGINE
    API --> NOTIF_SVC

    MOD_ACC --> DB
    MOD_REC --> DB
    MOD_CAN --> DB
    MOD_APP --> DB
    SCR_ENGINE --> DB
    NOTIF_SVC --> DB

    NOTIF_SVC -->|Envio email| EMAIL
```


---

## 5.3. C4 Nivel 3 — Componentes (Screening Engine)

### Componentes del backend

- **Application API**
- **Application Service**
- **Vacancy Service**
- **Candidate Service**

### Componentes del Screening Engine

- RuleDefinitionRepository
- RuleEvaluator
- ClassificationMapper
- ScreeningOrchestrator

### Prioridad de clasificación manual

- La aplicación guarda:
  - `clasificacionAutomatica`
  - **no sobreescribe** la `clasificacionManual`

### Diagrama Nivel 3

```mermaid
flowchart LR

    subgraph Backend[LTI Backend]
        API[Application API]
        APP_SVC[Application Service]
        VAC_SVC[Vacancy Service]
        CAN_SVC[Candidate Service]

        subgraph SCR[Screening Engine]
            RULE_REPO[Rule Definition Repository]
            RULE_EVAL[Rule Evaluator]
            CLASS_MAP[Classification Mapper]
            SCR_ORCH[Screening Orchestrator]
        end
    end

    DB[(DB Multitenant)]

    API --> APP_SVC
    API --> VAC_SVC
    API --> CAN_SVC

    APP_SVC --> SCR_ORCH
    SCR_ORCH --> RULE_REPO
    SCR_ORCH --> RULE_EVAL
    SCR_ORCH --> CLASS_MAP

    RULE_REPO --> DB
    VAC_SVC --> DB
    CAN_SVC --> DB
    APP_SVC --> DB
```


---

## 5.4. C4 Nivel 4 — Classification Mapper (detalle)

### Responsabilidad

- Recibe un `MatchSummary`
- Define clasificación:
  - SUGERIDO
  - POTENCIAL
  - NO_CUMPLE
- Genera lista de **motivos**

### Entradas

- totalRules
- matchedRules
- unmatchedRules
- mandatoryRulesFailed

### Salida

- classification
- reasons[]

### Reglas conceptuales

- mandatoryRulesFailed vacío y ratio ≥ 0.8 → SUGERIDO
- sin críticas y ratio 0.4 – 0.8 → POTENCIAL
- con críticas → NO_CUMPLE
- ratio < 0.4 → NO_CUMPLE

### Diagrama de clases

```mermaid
classDiagram

    class MatchRule {
        +id : string
        +name : string
        +isMandatory : boolean
        +field : string
        +operator : string
        +expectedValue : string
    }

    class MatchSummary {
        +totalRules : int
        +matchedRules : int
        +unmatchedRules : List~MatchRule~
        +mandatoryRulesFailed : List~MatchRule~
    }

    class ClassificationResult {
        +classification : string
        +reasons : List~string~
    }

    class ClassificationMapper {
        +mapFromSummary(summary : MatchSummary) : ClassificationResult
    }

    ClassificationMapper --> MatchSummary
    ClassificationMapper --> ClassificationResult
    MatchSummary --> MatchRule
```


---

## 5.5. Secuencia de ejecución de screening

```mermaid
sequenceDiagram
    participant API as Application API
    participant APP as Application Service
    participant SCR as Screening Orchestrator
    participant EVAL as Rule Evaluator
    participant CM as Classification Mapper
    participant DB as DB

    API->>APP: crearAplicacion()
    APP->>SCR: ejecutarScreening()
    SCR->>DB: cargar reglas
    SCR->>EVAL: evaluarReglas()
    EVAL-->>SCR: MatchSummary
    SCR->>CM: mapFromSummary()
    CM-->>SCR: ClassificationResult
    SCR-->>APP: resultadoScreening()

    APP->>DB: guardar clasificacionAutomatica y motivos
    APP-->>API: respuesta
```

