# C4 Model – Daily Tracker para Acme Corp

> **Repositorio sugerido:** `s2026q2c-c4model-rsandoval`  
> **Autor:** Ricardo (semillero 2026 Q2C)  
> **Fecha:** Junio 2026

---

## Parte preliminar – ¿Qué es el C4 Model?

El **C4 Model** es una técnica para documentar arquitecturas de software usando cuatro niveles de abstracción progresiva, similares a los niveles de zoom en un mapa. Cada nivel responde una pregunta distinta sobre el sistema:

### Nivel 1 – Contexto (C1)
Responde: *¿Qué hace el sistema y quién lo usa?*  
Muestra el sistema como una caja negra en su entorno: qué personas interactúan con él y qué sistemas externos lo rodean. No hay detalles tecnológicos. Es útil para comunicarse con stakeholders no técnicos.

### Nivel 2 – Contenedores (C2)
Responde: *¿Cuáles son las piezas de software que componen el sistema?*  
Un "contenedor" en C4 no es Docker; es cualquier unidad desplegable de forma independiente: una aplicación web, una API, una base de datos, un proceso background. Se muestra cómo se comunican entre sí.

### Nivel 3 – Componentes (C3)
Responde: *¿Qué hay dentro de cada contenedor?*  
Desglosa un contenedor en sus componentes lógicos internos (controladores, servicios, repositorios). Es el nivel más cercano al código y es útil para guiar el diseño de módulos.

---

## C1 – Diagrama de Contexto

### Descripción

El sistema **Daily Tracker** vive dentro del ecosistema de Microsoft Teams de Acme Corp. Sus dos tipos de usuarios son los **integrantes del equipo Scrum** (quienes envían sus reportes diarios respondiendo mensajes del bot) y el **Scrum Master** (quien recibe alertas sobre ausencias o bloqueos repetidos). Externamente, el sistema se apoya en **Microsoft Teams** como canal de comunicación y en **Azure Scheduler** para disparar notificaciones a una hora predefinida cada día.

La decisión de usar Teams como única interfaz de usuario (en lugar de una app web separada) simplifica la adopción: los equipos ya trabajan en Teams, por lo que el bot se integra en su flujo natural sin curva de aprendizaje adicional.

---

## C2 – Diagrama de Contenedores

### Descripción

El sistema se compone de cuatro contenedores principales:

| Contenedor | Tecnología | Responsabilidad |
|---|---|---|
| **Teams Bot** | Node.js + Bot Framework SDK | Intermediario con MS Teams: recibe mensajes de usuarios y envía respuestas/notificaciones |
| **API Backend** | Node.js + Express | Toda la lógica de negocio: guardar reportes, validar ausencias, detectar bloqueos |
| **Job Scheduler** | Node.js + node-cron | Ejecuta tareas programadas: enviar recordatorios a la hora definida y verificar quién no reportó |
| **Reportes DB** | PostgreSQL | Persiste reportes diarios, configuración de equipos y registro de alertas |

Se eligió **Node.js** para todos los procesos del servidor porque permite compartir código y tipos entre el bot y la API, reduciendo la complejidad del proyecto. **PostgreSQL** se prefirió sobre NoSQL porque los reportes tienen estructura fija y se necesitan consultas de historial ordenado (detección de tres temas consecutivos iguales).

El **Job Scheduler** corre como un proceso separado del API para que las notificaciones no bloqueen peticiones HTTP, y puede escalar o desplegarse de forma independiente.

---

## C3 – Diagrama de Componentes (API Backend)

### Descripción

El API Backend concentra toda la lógica de negocio y se organiza en capas:

- **Report Controller** (Express Router): punto de entrada HTTP. Valida el formato de las peticiones y delega al servicio correspondiente. Expone los endpoints `POST /report` (nuevo reporte) y `GET /check-missing` (llamado por el scheduler).

- **Report Service**: orquesta el flujo principal. Recibe el reporte, lo persiste a través del `Report Repository` y solicita validación al `Validation Service`.

- **Validation Service**: contiene las dos reglas críticas de negocio: (1) detectar si un integrante no ha reportado en el día, y (2) comparar el tema de los últimos tres reportes consecutivos de la misma persona para identificar posibles bloqueos. Cuando detecta un problema, delega la alerta al `Notification Service`.

- **Notification Service**: construye y envía el mensaje de alerta al canal del Scrum Master a través del Teams Bot. Es el único componente que conoce el formato de mensajes de Teams, aislando ese detalle del resto de la lógica.

- **Report Repository** y **Team Repository**: capa de acceso a datos usando `pg` (driver nativo de PostgreSQL). Separan las queries de reportes de las de configuración de equipo.

La separación en servicios y repositorios sigue el principio de responsabilidad única y facilita escribir pruebas unitarias por componente, algo importante si el sistema se expande en sprints futuros.

---

## Decisiones de diseño

1. **Bot Framework SDK en lugar de webhooks crudos**: simplifica la autenticación con Teams (OAuth integrado) y provee un modelo de actividades (Activity) que abstrae los distintos tipos de mensajes.

2. **node-cron en lugar de Azure Logic Apps**: mantiene el scheduler dentro del mismo repositorio Node.js, lo que reduce la configuración de infraestructura y hace el proyecto más portable.

3. **PostgreSQL en lugar de Firebase/Cosmos DB**: las consultas de historial ordenado por usuario y fecha se expresan de forma natural en SQL; las bases NoSQL requerirían lógica adicional en el servidor para ordenar y comparar temas consecutivos.

4. **Simplicidad sobre completitud**: el diseño evita agregar servicios (colas, API Gateway, autenticación propia) que no son estrictamente necesarios para las cinco funcionalidades del enunciado, dado que el sistema deberá implementarse en sprints posteriores.

---

## Archivos del repositorio

```
s2026q2a-c4model-rdavila/
├── README.md                  ← este documento
├── diagramas/
│   ├── c4model_Ricardo_Sandoval.drawio
  ```
