# WeShuttle — Rider Application 🚀

### 🏢 Plataforma Corporativa de Gestión de Logística y Transporte Distribuido

**WeShuttle** es una solución de transporte inteligente diseñada bajo una arquitectura de **microservicios interconectados**. Esta aplicación en particular (`weshuttle-rider`) es el núcleo comercial y operativo del sistema, encargada de la interfaz del pasajero, la administración de destinos, la lógica de reservas y la persistencia de manifiestos operativos.

El ecosistema completo se integra mediante **comunicación segura Server-to-Server** junto a otros tres microservicios principales (Driver App, Payments App, Feedback App) y una aplicación independiente de analítica de datos.

---

## 📸 Interfaz del Sistema (Pasajero & Administración)

### Vista de Usuario (Dashboard Principal & Reservas)
Aquí se gestiona el flujo del pasajero corporativo, mostrando métricas en tiempo real de ahorro, viajes completados, control de saldo mediante Clerk Auth y el agendado de nuevas rutas logísticas.

| Dashboard General del Pasajero | Módulo de Reserva de Asiento |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/0b479710-00fc-429e-83c5-0044e37ee58f" width="100%" alt="Dashboard Pasajero" /> | <img src="https://github.com/user-attachments/assets/3a372cd5-b8d5-4409-9a38-d8dd85fe9059" width="100%" alt="Módulo Reserva" /> |

| Mis Viajes Activos / Historial |
| :---: |
| <img src="https://github.com/user-attachments/assets/c5be432b-b247-42b3-90f5-ee29139a45d7" width="100%" alt="Historial" /> |

### Panel de Control de Administración (Backoffice)
El sistema cuenta con un set de interfaces protegidas para administradores que permiten auditar transacciones asíncronas, manejar el pool relacional y gestionar destinos distribuidos.

| Monitor Global de Reservas | Directorio de Usuarios de Clerk |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/450460d0-44a5-4045-93f9-7520f590034b" width="100%" alt="Monitor Reservas" /> | <img src="https://github.com/user-attachments/assets/9f3d4b50-1156-4fa3-9ede-34f94593bf64" width="100%" alt="Usuarios Clerk" /> |

| Base de Datos de Locaciones y Destinos |
| :---: |
| <img src="https://github.com/user-attachments/assets/5945793a-1dc0-4f03-abf2-8e11db810368" width="100%" alt="Base de Destinos" /> |

---

## 🛠️ Tech Stack (Ecosistema Tecnológico)

* **Framework:** Next.js 15 (App Router) con TypeScript para un tipado estricto de extremo a extremo.
* **Base de Datos:** PostgreSQL hospedado de forma distribuida y elástica en **Neon Database**.
* **ORM:** **Prisma ORM** para el modelado relacional de datos, control de migraciones y queries declarativas optimizadas.
* **Autenticación:** **Clerk Auth** para el manejo seguro de sesiones de usuarios y control estricto de roles (Pasajeros / Administradores).
* **Estilos:** Tailwind CSS.
* **Despliegue:** Vercel.

---

## 🧠 Desafíos Técnicos Resueltos & Arquitectura

### 1. Seguridad de Frontera con API Keys en Middleware (Malla de Confianza)
Para asegurar la comunicación e impedir fugas de información (*Data Leaks*) entre microservicios, se implementó una capa de seguridad criptográfica en el archivo `middleware.ts`. 
* Actúa como un **API Gateway perimetral** que intercepta de forma asíncrona todas las llamadas dirigidas hacia las rutas `/api/:path*`.
* Valida la presencia del header `x-api-key` utilizando la función nativa `timingSafeEqual` de Node.js para **mitigar ataques de análisis de tiempo (Timing Attacks)**.
* Separa las credenciales del Core mediante tokens independientes para el servicio externo de analítica aplicando el **Principio de Menor Privilegio**.

### 2. Consistencia y Persistencia Histórica mediante Snapshots Inmutables
Uno de los mayores retos en la arquitectura distribuida fue evitar que las actualizaciones dinámicas en el microservicio de conductores (ej: cambio de chofer, modificación de patente del vehículo) alteraran de forma retroactiva el historial de viajes ya realizados y cerrados por el pasajero.
* Se diseñó un patrón de **Snapshot Inmutable utilizando columnas JSONB** en PostgreSQL a través de Prisma.
* Al confirmarse un viaje, el sistema inyecta un clon estático del estado del conductor (`assigned_driver_snapshot`) en la fila de la reserva, blindando la auditoría histórica frente a mutaciones externas de la base de datos.

### 3. Optimización de Queries con Paginación Offset y Paralelismo
Para el panel de administración y el monitoreo masivo de reservas, se optimizó drásticamente el consumo de recursos de los hilos de conexión de Neon Database:
* Implementación de **Paginación Offset estructurada** mediante parámetros dinámicos `take` y `skip` para evitar lecturas de tablas completas (*Full Table Scans*).
* Uso estratégico de **`Promise.all`** para ejecutar en paralelo la consulta de registros paginados y el conteo total de filas (`count`), reduciendo el tiempo de respuesta del servidor (TTFB) a la mitad.

---

## 🗂️ Endpoints Clave Expuestos por esta Aplicación

Según el contrato de integración de microservicios de la plataforma:

* **`GET /api/pools/:pool_id/passengers`:** El endpoint más crítico del microservicio. Funciona como el Manifiesto de Pasajeros oficial. Es consumido por la *Driver App* para armar la hoja de ruta del chofer, por la *Payments App* para ejecutar el cobro automático, y por la *Feedback App* para pre-crear las encuestas a los usuarios con estado `PAID`.
* **`POST /api/pools/:pool_id/cancellations`:** Endpoint de escucha que permite a la *Driver App* notificar de manera reactiva la cancelación de un pool por falta de conductor asignado, forzando a nuestro sistema a pasar en cascada las reservas a estado `CANCELED`.

---

## 🧑‍💻 Mi Contribución en el Proyecto

Como desarrollador de la **Rider App**, asumí la responsabilidad integral de:
* Diseñar la estructura relacional de las tablas de Reservas, Destinos y Notificaciones en Prisma.
* Desarrollar las **Server Actions** seguras (`'use server'`) para conectar los formularios interactivos del cliente con las mutaciones de la base de datos de manera invisible para el cliente.
* Implementar el flujo completo de simulación de asignación y persistencia de estados de viaje (`AVAILABLE`, `ASSIGNED`, `LOCKED`, `COMPLETED`, `CANCELED`).
* Estructurar el control de accesos híbrido (Sesiones de Clerk para usuarios finales y validación de tokens estáticos para procesos automáticos).
