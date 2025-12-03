Sistema de Agendamiento de Citas – Jorge Alfredo Aquino Reyes

Sistema completo de gestión de calendario y reservas desarrollado por Jorge Alfredo Aquino Reyes, construido con Next.js, TypeScript, React Big Calendar, TanStack Query y SQLite.

Características:
- Calendario interactivo con vistas mensual, semanal y diaria
- Crear, editar, reprogramar y cancelar citas
- Administración de proveedores y tipos de servicios
- Validación automática de disponibilidad y detección de choques de horarios
- Interfaz moderna usando Tailwind CSS
- Base de datos local SQLite (sin configuración compleja)Sistema de Agendamiento de Citas – Jorge Alfredo Aquino Reyes

Sistema completo de gestión de calendario y reservas desarrollado por Jorge Alfredo Aquino Reyes, construido con Next.js, TypeScript, React Big Calendar, TanStack Query y SQLite.

Características:
- Calendario interactivo con vistas mensual, semanal y diaria
- Crear, editar, reprogramar y cancelar citas
- Administración de proveedores y tipos de servicios
- Validación automática de disponibilidad y detección de choques de horarios
- Interfaz moderna usando Tailwind CSS
- Base de datos local SQLite (sin configuración compleja)
- Actualizaciones casi en tiempo real con React Query

Tecnologías:
- Frontend: Next.js 16, React 19, TypeScript
- Estilos: Tailwind CSS
- Calendario: React Big Calendar
- Formularios: React Hook Form + Zod
- Estado del servidor: TanStack Query (React Query)
- Base de datos: SQLite (better-sqlite3)
- Fechas: Day.js

Instalación:
Las dependencias ya vienen instaladas. Si es necesario reinstalarlas:
npm install

Inicializar Base de Datos:
Ejecuta este comando para crear la base de datos con información de prueba:
npm run db:seed

Este proceso generará el archivo local.db con:
- 3 proveedores de ejemplo
- 5 tipos de servicios
- Horarios de atención (Lunes a Viernes, 9AM - 5PM)
- 3 citas de demostración

Puedes adaptar estos datos de ejemplo al flujo de trabajo de Jorge Alfredo Aquino Reyes o sustituirlos por tus propios proveedores y servicios.

Ejecutar en Desarrollo:
npm run dev

Luego abre http://localhost:3000 en tu navegador.

Uso:
Crear una cita:
1. Haz clic en "Nueva Cita" o selecciona un espacio vacío en el calendario
2. Llena el formulario con los datos del cliente y la información de la cita
3. Haz clic en "Guardar cita"

Ver detalles de una cita:
- Haz clic sobre cualquier cita dentro del calendario

Cancelar una cita:
- Abre los detalles de la cita
- Haz clic en "Cancelar cita"

Base de Datos:
El archivo local.db se guarda en la raíz del proyecto.

Reiniciar la base de datos:
rm local.db
npm run db:seed

Esto restablece la base de datos a los datos de ejemplo definidos por Jorge Alfredo Aquino Reyes.

API Endpoints:
- GET /api/appointments - Listar citas
- POST /api/appointments - Crear una nueva cita
- PUT /api/appointments/[id] - Actualizar una cita existente
- DELETE /api/appointments/[id] - Cancelar una cita
- GET /api/availability - Consultar horarios disponibles
- GET /api/providers - Listar proveedores
- GET /api/services - Listar servicios

Estructura del Proyecto:
src/
├── app/              # Next.js App Router
├── components/       # Componentes React
├── db/               # Base de datos SQLite
├── hooks/            # Hooks de React Query
├── lib/              # Utilidades y validaciones
└── types/            # Tipos de TypeScript

Personalización:
Modificar horarios de negocio:
Edita src/lib/business-rules.ts:

export const DEFAULT_BUSINESS_HOURS: BusinessHours = {
  start: '09:00',
  end: '17:00',
  daysOfWeek: [1, 2, 3, 4, 5], // Lunes a Viernes
};

Puedes ajustar estos valores para que coincidan con los horarios de atención de Jorge Alfredo Aquino Reyes o de tu negocio.

Licencia:
MIT – Proyecto mantenido y personalizado por Jorge Alfredo Aquino Reyes.

- Actualizaciones casi en tiempo real con React Query

Tecnologías:
- Frontend: Next.js 16, React 19, TypeScript
- Estilos: Tailwind CSS
- Calendario: React Big Calendar
- Formularios: React Hook Form + Zod
- Estado del servidor: TanStack Query (React Query)
- Base de datos: SQLite (better-sqlite3)
- Fechas: Day.js

Instalación:
Las dependencias ya vienen instaladas. Si es necesario reinstalarlas:
npm install

Inicializar Base de Datos:
Ejecuta este comando para crear la base de datos con información de prueba:
npm run db:seed

Este proceso generará el archivo local.db con:
- 3 proveedores de ejemplo
- 5 tipos de servicios
- Horarios de atención (Lunes a Viernes, 9AM - 5PM)
- 3 citas de demostración

Puedes adaptar estos datos de ejemplo al flujo de trabajo de Jorge Alfredo Aquino Reyes o sustituirlos por tus propios proveedores y servicios.

Ejecutar en Desarrollo:
npm run dev

Luego abre http://localhost:3000 en tu navegador.

Uso:
Crear una cita:
1. Haz clic en "Nueva Cita" o selecciona un espacio vacío en el calendario
2. Llena el formulario con los datos del cliente y la información de la cita
3. Haz clic en "Guardar cita"

Ver detalles de una cita:
- Haz clic sobre cualquier cita dentro del calendario

Cancelar una cita:
- Abre los detalles de la cita
- Haz clic en "Cancelar cita"

Base de Datos:
El archivo local.db se guarda en la raíz del proyecto.

Reiniciar la base de datos:
rm local.db
npm run db:seed

Esto restablece la base de datos a los datos de ejemplo definidos por Jorge Alfredo Aquino Reyes.

API Endpoints:
- GET /api/appointments - Listar citas
- POST /api/appointments - Crear una nueva cita
- PUT /api/appointments/[id] - Actualizar una cita existente
- DELETE /api/appointments/[id] - Cancelar una cita
- GET /api/availability - Consultar horarios disponibles
- GET /api/providers - Listar proveedores
- GET /api/services - Listar servicios

Estructura del Proyecto:
src/
├── app/              # Next.js App Router
├── components/       # Componentes React
├── db/               # Base de datos SQLite
├── hooks/            # Hooks de React Query
├── lib/              # Utilidades y validaciones
└── types/            # Tipos de TypeScript

Personalización:
Modificar horarios de negocio:
Edita src/lib/business-rules.ts:

export const DEFAULT_BUSINESS_HOURS: BusinessHours = {
  start: '09:00',
  end: '17:00',
  daysOfWeek: [1, 2, 3, 4, 5], // Lunes a Viernes
};

Puedes ajustar estos valores para que coincidan con los horarios de atención de Jorge Alfredo Aquino Reyes o de tu negocio.

Licencia:
MIT – Proyecto mantenido y personalizado por Jorge Alfredo Aquino Reyes.
