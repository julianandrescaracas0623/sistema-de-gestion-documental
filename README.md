# 📄 Sistema Web de Gestión Documental

Plataforma web para **digitalizar, organizar, consultar y controlar el acceso** a la documentación administrativa y de soporte de una organización, con un modelo de **control de acceso basado en roles (RBAC)** configurable desde la propia aplicación.

| | |
| --- | --- |
| 🖥️ **Sistema en producción** | [sistema-de-gestion-documental.vercel.app](https://sistema-de-gestion-documental.vercel.app) |
| 🎓 **Presentación del proyecto** | [julianandrescaracas0623.github.io/sistema-de-gestion-documental](https://julianandrescaracas0623.github.io/sistema-de-gestion-documental/) |

---

## 📑 Tabla de contenido

1. [Descripción](#-descripción)
2. [Origen del proyecto](#-origen-del-proyecto)
3. [Planteamiento del problema](#-planteamiento-del-problema)
4. [Solución implementada](#-solución-implementada)
5. [Objetivos](#-objetivos)
6. [Control de acceso basado en roles (RBAC)](#-control-de-acceso-basado-en-roles-rbac)
7. [Funcionalidades](#-funcionalidades)
8. [Marco legal](#️-marco-legal)
9. [Metodología](#-metodología)
10. [Tecnologías](#️-tecnologías)
11. [Arquitectura](#️-arquitectura)
12. [Instalación local](#️-instalación-local)
13. [Testing](#-testing)
14. [Scripts disponibles](#-scripts-disponibles)
15. [Despliegue](#-despliegue)
16. [Navegadores soportados](#️-navegadores-soportados)
17. [Impacto esperado](#-impacto-esperado)
18. [Proyecto de grado](#-proyecto-de-grado)

---

## 🚀 Descripción

El **Sistema Web de Gestión Documental** surge de una problemática común en muchas organizaciones, especialmente en el sector salud: la gestión manual de documentos físicos. Aunque muchas instituciones han avanzado en la digitalización de algunos procesos, gran parte de la documentación administrativa continúa almacenándose en carpetas, archivadores y cajas, lo que dificulta su búsqueda, control y conservación.

Para modernizar estos procesos se desarrolló una plataforma web que permite digitalizar, organizar, almacenar y consultar documentos de forma segura, optimizando la gestión documental y fortaleciendo el control de acceso a la información institucional.

El sistema **no está atado a una entidad en particular**: las categorías, etiquetas, roles y permisos se configuran desde la interfaz, de modo que cualquier organización que maneje documentación administrativa puede adoptarlo y adaptarlo a su propia estructura.

---

## 🌱 Origen del proyecto

La necesidad se identificó en la **IPS Salud Integral** de Cartago, Valle del Cauca, que sirvió como **caso de estudio** del trabajo de grado.

En esa institución las historias clínicas ya estaban sistematizadas en el software clínico, en línea con los procesos de digitalización del sistema de salud colombiano, como el *Resumen Digital de Atención en Salud*, que debía estar en funcionamiento a partir del 1 de abril de 2026 (Minsalud, s.f.). Sin embargo, una gran cantidad de **documentación administrativa** seguía manejándose solo en papel: órdenes médicas, autorizaciones de las EPS, paquetes de fisioterapia y soportes de facturación, entre otros.

Ese escenario no es exclusivo de una IPS. Lo comparten muchas organizaciones con procesos administrativos que dependen de soportes físicos, y por eso el sistema se diseñó como una solución genérica y configurable.

---

## 🎯 Planteamiento del problema

En las organizaciones que gestionan su documentación en papel, los documentos se revisan, clasifican y almacenan manualmente en carpetas que luego se agrupan en cajas dentro de un área de archivo. Todo el proceso depende de la organización manual del personal, lo que genera:

* Dificultad para localizar documentos con rapidez.
* Pérdida de tiempo en procesos de búsqueda y consulta.
* Riesgo de pérdida o deterioro de archivos físicos por manipulación constante, derrames accidentales, extravíos o desorden en la clasificación.
* Acumulación excesiva de papel, que ocupa un espacio considerable en las oficinas.
* Dependencia de procesos manuales.
* Falta de control sobre quién accede a la información.

Estas situaciones afectan procesos como la **facturación**, las **auditorías internas y externas**, la **verificación de soportes** y el **control documental** del área de talento humano. En el sector salud, la falta de disponibilidad de los documentos de soporte puede generar inconsistencias en las auditorías de las EPS o de los entes de control, con consecuencias como **glosas en las facturas**, **retrasos en los pagos** de servicios prestados o requerimientos administrativos de las entidades regulatorias.

### Pregunta de investigación

> ¿De qué manera la IPS Salud Integral de la ciudad de Cartago puede optimizar el manejo, almacenamiento y control de la documentación administrativa y de soporte institucional?

---

## 💡 Solución implementada

Se desarrolló un sistema web que permite:

* Digitalizar documentos institucionales.
* Centralizar la información en un único repositorio.
* Organizar documentos mediante categorías y etiquetas.
* Realizar búsquedas rápidas y eficientes.
* Gestionar usuarios, roles y permisos.
* Controlar el acceso a la información mediante **RBAC**.
* Almacenar documentos de forma segura en la nube.
* Facilitar la consulta y recuperación de archivos.
* Registrar la actividad de los usuarios para fines de auditoría.

---

## 🏆 Objetivos

### Objetivo general

Desarrollar un sistema web de gestión documental que permita la digitalización, organización, consulta y control de la documentación administrativa y de soporte institucional, contribuyendo a la modernización de los procesos mediante el uso de tecnologías de la información, **tomando como caso de estudio la IPS Salud Integral de Cartago**.

### Objetivos específicos

* Identificar los requerimientos del sistema web de gestión documental a partir del caso de estudio de la IPS Salud Integral de Cartago.
* Diseñar la arquitectura del sistema de gestión documental.
* Codificar el sistema web de gestión documental.

---

## 🔐 Control de acceso basado en roles (RBAC)

El control de acceso es el eje del sistema. Los documentos de soporte pueden contener **datos personales y sensibles**, así que no basta con que un usuario haya iniciado sesión: el sistema debe saber **qué puede hacer cada persona y sobre qué módulo**.

### ¿Por qué RBAC?

Con RBAC los permisos se asignan a **roles** (que representan cargos o funciones), y los roles se asignan a las **personas**. Se eligió este modelo frente a otras alternativas por estas razones:

| Necesidad | Cómo la resuelve RBAC |
| --- | --- |
| **Mínimo privilegio** | Cada persona accede solo a lo que necesita para su función, lo que reduce la exposición de información sensible (Ley 1581 de 2012). |
| **Administración sencilla** | Cuando alguien ingresa, cambia de cargo o se retira, se cambia su rol y no decenas de permisos individuales. |
| **Adaptable a cada organización** | Cada entidad crea los roles que reflejan su estructura (facturación, auditoría, talento humano, etc.) sin modificar código. |
| **Control y auditoría** | Siempre es claro quién puede hacer qué, lo que facilita revisiones internas y externas. |

Las alternativas descartadas fueron dos: **asignar permisos usuario por usuario**, que se vuelve inmanejable a medida que la organización crece, y **roles fijos definidos en el código**, que obligarían a modificar el sistema cada vez que una entidad tuviera una estructura distinta.

### Cómo funciona

```text
Usuario ──► Rol ──► Permisos (módulo.acción)
                     ├── documents.read
                     ├── documents.download
                     └── ...
```

Los permisos siguen el formato `módulo.acción` y se agrupan por módulo:

| Módulo | Permisos |
| --- | --- |
| **Documentos** | `read` (ver), `create` (cargar), `update` (editar), `delete` (enviar a la papelera), `download` (descargar) |
| **Usuarios** | `read`, `create`, `update`, `delete` |
| **Roles** | `read`, `create`, `update`, `delete` |
| **Categorías** | `read`, `create`, `update`, `delete` |
| **Etiquetas** | `read`, `create`, `update`, `delete` |
| **Auditoría** | `read` (consultar el registro de actividad) |

El permiso de **ver** un documento está separado del permiso de **descargarlo**, de modo que un rol puede consultar un archivo en pantalla sin poder llevarse una copia.

### Roles del sistema

| Rol | Descripción |
| --- | --- |
| **Administrador** | Acceso completo: usuarios, roles, categorías, etiquetas, documentos y auditoría. |
| **Usuario administrativo** | Gestión documental estándar: consulta, carga, edición y eliminación de documentos. |

Estos dos roles vienen incluidos y están protegidos contra eliminación. A partir de ellos, cada organización puede **crear roles personalizados** y marcar los permisos exactos que necesita cada uno.

### Defensa en profundidad

Cada permiso se verifica en **tres capas independientes**. Si una falla o se intenta saltar, las otras siguen protegiendo la información:

1. **Interfaz:** los menús, botones y acciones solo aparecen si el usuario tiene el permiso correspondiente.
2. **Servidor:** cada Server Action vuelve a validar la sesión y el permiso antes de ejecutar cualquier operación.
3. **Base de datos:** las políticas de **Row Level Security (RLS)** de PostgreSQL consultan la función `has_permission()`, así que la base de datos rechaza cualquier lectura o escritura no autorizada aunque la petición llegue por otra vía.

Además, el editor de roles **impide la escalada de privilegios**: un usuario solo puede otorgar a un rol los permisos que él mismo posee.

---

## 📦 Funcionalidades

### 🔐 Autenticación y seguridad

* Inicio y cierre de sesión.
* Recuperación de contraseña por correo electrónico.
* Control de acceso basado en roles (RBAC) con permisos granulares.
* Protección de datos mediante Row Level Security (RLS).

### 👥 Usuarios y roles

* Creación, edición y eliminación de usuarios.
* Asignación de roles.
* Creación de roles personalizados con permisos por módulo.
* Perfil de autoservicio: cada usuario actualiza sus datos personales (número de documento y teléfono).

### 📁 Gestión documental

* Carga de documentos con categoría obligatoria y etiquetas.
* Vista previa en el navegador, incluidos documentos de Office (Word y Excel).
* Descarga controlada por un permiso independiente.
* Edición de metadatos.
* **Papelera:** los documentos eliminados pueden restaurarse o eliminarse de forma permanente, de manera individual o masiva.
* Gestión de categorías y etiquetas.

### 🔍 Búsqueda y organización

* Búsqueda por nombre.
* Filtros por categoría, etiqueta y rango de fechas.
* Listado paginado de documentos.
* Navegación mediante breadcrumbs.

### 📊 Auditoría

* Registro de actividad: inicios de sesión, cargas, ediciones, descargas, eliminaciones, restauraciones y cambios en usuarios, roles, categorías y etiquetas.
* Consulta y exportación del registro, disponible solo para los roles con el permiso `audit.read`.

---

## ⚖️ Marco legal

El sistema se diseñó teniendo en cuenta la normativa colombiana sobre gestión documental y protección de la información:

| Norma | Alcance | Cómo la apoya el sistema |
| --- | --- | --- |
| **Ley 594 de 2000** — Ley General de Archivos (Congreso de Colombia, 2000) | Principios y procedimientos para la organización, conservación y acceso a los documentos de entidades públicas y privadas que cumplen funciones de interés público. | Repositorio centralizado, clasificación por categorías y etiquetas, conservación en la nube y papelera que evita pérdidas accidentales. |
| **Ley 1581 de 2012** — Protección de datos personales (Congreso de Colombia, 2012) | Condiciones para el tratamiento adecuado de la información personal y sensible. | Acceso restringido por roles y permisos, separación entre ver y descargar, y registro de actividad. |
| **Resolución 1995 de 1999** — Manejo de la historia clínica (Ministerio de Salud, 1999) | Normas para el manejo, archivo, custodia y confidencialidad de la historia clínica. | Aunque las historias clínicas se gestionan en el software clínico de cada institución, sus principios de custodia y confidencialidad orientaron el control de acceso a los soportes administrativos asociados. |

> **Nota:** el sistema es una herramienta que **apoya** el cumplimiento de estas normas; no reemplaza las políticas, procesos y responsabilidades internas de cada organización. Si se implementa fuera de Colombia, debe revisarse la normativa local aplicable.

---

## 🧭 Metodología

* **Kanban:** el desarrollo se organizó con un tablero Kanban, lo que permitió visualizar el flujo de trabajo y avanzar de forma incremental. Las etapas fueron la identificación de requerimientos funcionales y no funcionales, el diseño de la arquitectura y de la base de datos, y la codificación e implementación.
* **TDD (Test Driven Development):** las funcionalidades se construyeron escribiendo primero las pruebas, con metas de cobertura altas (ver [Testing](#-testing)).

---

## 🛠️ Tecnologías

### Frontend

* ⚛️ React 19
* ⚡ Next.js 16 (App Router, Server Actions)
* 🔷 TypeScript (modo estricto)
* 🎨 Tailwind CSS v4
* 📋 shadcn/ui
* 🔄 TanStack Query
* 📝 React Hook Form + Zod

### Backend y base de datos

* 🟢 Supabase: autenticación, base de datos PostgreSQL y almacenamiento de archivos (Storage)
* 🐘 PostgreSQL con Row Level Security
* 🌧️ Drizzle ORM (esquema y migraciones)

### Calidad de software

* ✅ Vitest
* 🎭 Playwright
* 🧪 TDD (Test Driven Development)
* 🛡️ Validación con Zod

### Infraestructura y despliegue

* ▲ Vercel (aplicación en producción)
* 📄 GitHub Pages (landing del proyecto)
* ☁️ Supabase Cloud
* 🔁 GitHub Actions (CI: typecheck, lint y tests)

---

## 🏗️ Arquitectura

```text
┌──────────────────────────────────────────────┐
│  Navegador                                   │
│  React 19 + Next.js · la UI filtra por       │
│  permisos (capa 1)                           │
└──────────────────────┬───────────────────────┘
                       ▼
┌──────────────────────────────────────────────┐
│  Servidor Next.js (Vercel)                   │
│  Server Actions · validación Zod ·           │
│  verificación de permisos (capa 2)           │
└──────────────────────┬───────────────────────┘
                       ▼
┌──────────────────────────────────────────────┐
│  Supabase (BaaS)                             │
│  Auth · PostgreSQL + RLS con has_permission  │
│  (capa 3) · Storage para los archivos        │
└──────────────────────────────────────────────┘
```

### Patrones y enfoques

* Arquitectura basada en features
* Arquitectura en capas
* Backend as a Service (BaaS)
* Server Actions
* Row Level Security (RLS)
* Role-Based Access Control (RBAC)

### Estructura del proyecto

```bash
src/
├── app/            # Rutas (auth, áreas protegidas, API)
├── features/       # Módulos funcionales
│   ├── auth/
│   ├── documents/
│   ├── categories/
│   ├── tags/
│   ├── user-admin/
│   ├── role-admin/
│   ├── user-profile/
│   └── audit/
├── shared/         # BD, autenticación, permisos y componentes comunes
└── e2e/            # Pruebas End-to-End
```

---

## ⚙️ Instalación local

**Requisitos:** Node.js, pnpm y un proyecto de Supabase.

```bash
# 1. Clonar el repositorio
git clone https://github.com/julianandrescaracas0623/sistema-de-gestion-documental.git
cd sistema-de-gestion-documental

# 2. Instalar dependencias
pnpm install

# 3. Configurar variables de entorno
cp .env.example .env.local   # completar con los datos del proyecto de Supabase

# 4. Preparar la base de datos (esquema + RBAC + storage) con datos semilla
pnpm db:setup -- --seed

# 5. Iniciar el entorno de desarrollo
pnpm dev
```

---

## 🧪 Testing

```bash
pnpm test            # Pruebas unitarias
pnpm test:coverage   # Cobertura
pnpm test:e2e        # Pruebas End-to-End
```

### Cobertura objetivo

| Métrica | Cobertura |
| --- | --- |
| Statements | 95% |
| Functions | 95% |
| Lines | 95% |
| Branches | 90% |

---

## 🚴 Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `pnpm dev` | Iniciar el entorno de desarrollo |
| `pnpm build` | Generar el build de producción |
| `pnpm start` | Ejecutar la aplicación en producción |
| `pnpm lint` | Ejecutar ESLint |
| `pnpm typecheck` | Verificar tipos de TypeScript |
| `pnpm test` | Ejecutar pruebas unitarias |
| `pnpm test:e2e` | Ejecutar pruebas End-to-End |
| `pnpm db:setup` | Poner la BD a punto (esquema + RBAC + storage, idempotente). `-- --seed` añade el administrador y las categorías |
| `pnpm db:migrate` | Solo migraciones Drizzle base (no incluye RBAC ni bucket; usa `db:setup`) |
| `pnpm db:studio` | Abrir Drizzle Studio |

---

## 🌐 Despliegue

El sistema usa un esquema híbrido: la **aplicación completa** en Vercel y una **landing estática** del proyecto de grado en GitHub Pages.

| Entorno | URL | Contenido |
| --- | --- | --- |
| **Sistema en producción** | [sistema-de-gestion-documental.vercel.app](https://sistema-de-gestion-documental.vercel.app) | Login, documentos, administración |
| **Presentación del proyecto** | [julianandrescaracas0623.github.io/sistema-de-gestion-documental](https://julianandrescaracas0623.github.io/sistema-de-gestion-documental/) | Landing del proyecto de grado |

Las instrucciones detalladas (variables de entorno, Supabase Auth y activación de Pages) están en [`docs/DEPLOY.md`](docs/DEPLOY.md).

### Variables de entorno en producción

| Variable | Obligatoria |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Sí: el build falla sin ella |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Sí: el build falla sin ella |
| `NEXT_PUBLIC_APP_URL` | Sí: URL real del despliegue; el build falla sin ella |
| `DATABASE_URL` | Sí, para `pnpm db:setup` |
| `SUPABASE_SERVICE_ROLE_KEY` | Sí, para el alta de usuarios y el correo de recuperación |

Las tres variables `NEXT_PUBLIC_*` se validan al arrancar (`src/shared/lib/env.ts`): si falta una o está malformada, el build falla mostrando su nombre en lugar de una pantalla en blanco.

---

## 🖥️ Navegadores soportados

Navegadores de escritorio y móvil en sus dos últimas versiones estables:

| Navegador | Versión mínima |
| --- | --- |
| Chrome / Edge (Chromium) | Últimas 2 |
| Firefox | Últimas 2 |
| Safari (macOS / iOS) | 16+ |

No se da soporte a Internet Explorer. Las pruebas E2E (`pnpm test:e2e`) corren en Chromium (Playwright).

---

## 📈 Impacto esperado

La implementación de esta solución permite:

* Reducir significativamente el uso de documentos físicos.
* Optimizar los tiempos de búsqueda y recuperación de información.
* Mejorar el control documental.
* Fortalecer la seguridad y confidencialidad de la información.
* Facilitar auditorías y procesos administrativos.
* Contribuir a la transformación digital de las organizaciones que lo adopten.

---

## 🎓 Proyecto de grado

Este proyecto fue desarrollado como trabajo de grado para optar al título de:

**Tecnólogo en Sistemas de Información**
**Corporación de Estudios Tecnológicos del Norte del Valle – COTECNOVA**
Cartago, Valle del Cauca – Colombia

**Caso de estudio:** IPS Salud Integral, Cartago.

### Referencias

* Congreso de Colombia. (2000). *Ley 594 de 2000, por medio de la cual se dicta la Ley General de Archivos*.
* Congreso de Colombia. (2012). *Ley Estatutaria 1581 de 2012, por la cual se dictan disposiciones generales para la protección de datos personales*.
* Ministerio de Salud de Colombia. (1999). *Resolución 1995 de 1999, por la cual se establecen normas para el manejo de la historia clínica*.
* Ministerio de Salud y Protección Social. (s.f.). *Resumen Digital de Atención en Salud (RDA)*.

---

## 👨‍💻 Autor

**Julián Andrés Caracas Sánchez**
GitHub: [@julianandrescaracas0623](https://github.com/julianandrescaracas0623)

---

## 📝 Licencia

Todos los derechos reservados © 2026 Julián Andrés Caracas Sánchez.
