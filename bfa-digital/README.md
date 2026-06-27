# BFA Digital - Interfaz Web

Este repositorio contiene la interfaz frontend web para **BFA Digital**, diseñada para interactuar con la API backend correspondiente.

---

## 🚀 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado en tu sistema:
- **Node.js** (versión 18.x o superior recomendada).
- **pnpm** (recomendado, ya que el proyecto cuenta con configuración de monorepositorio y bloqueo de versiones para `pnpm`). Puedes instalarlo globalmente ejecutando:
  ```bash
  npm install -g pnpm
  ```

---

## 🛠️ Instalación y Configuración

Sigue estos pasos para configurar el proyecto localmente:

1. **Clonar el repositorio** (si aún no lo has hecho):
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd bfa-digital
   ```

2. **Instalar las dependencias**:
   Se recomienda utilizar `pnpm` para asegurar la compatibilidad exacta de las dependencias instaladas:
   ```bash
   pnpm install
   ```
   *(Alternativamente, puedes usar `npm install`, pero se prefiere `pnpm`).*

3. **Configuración de la API**:
   Por defecto, la aplicación web está configurada para conectarse a la API en local en el puerto **`8080`**:
   - URL predeterminada: `http://localhost:8080/`
   
   Esta URL está definida de manera predeterminada en el cliente de Axios ([src/api/axios.ts](file:///c:/Users/Gabop/Desktop/Clases/4to%20a%C3%B1o/Dise%C3%B1o%20Web/bfa-digital/src/api/axios.ts#L5)):
   ```typescript
   baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8080/'
   ```

   Si necesitas cambiar la dirección de la API (por ejemplo, para apuntar a un entorno de staging o producción), crea un archivo `.env` en la raíz del proyecto y define la siguiente variable de entorno:
   ```env
   VITE_API_URL=http://localhost:8080/
   ```

---

## 💻 Desarrollo Local

Para iniciar el servidor de desarrollo local y previsualizar la aplicación:

```bash
pnpm dev
```
*(O `npm run dev` si no usas `pnpm`).*

Esto iniciará el servidor de desarrollo de **Vite** (por lo general en `http://localhost:5173`). Abre ese enlace en tu navegador para ver la interfaz de usuario.

---

## 📦 Producción (Compilación)

Para compilar la aplicación para producción:

```bash
pnpm build
```
*(O `npm run build` si no usas `pnpm`).*

Esto generará la carpeta `/dist` en la raíz del proyecto, lista para ser desplegada en cualquier servidor web estático (como Nginx, Netlify, Vercel, etc.).

---

## 📁 Estructura del Proyecto

* **`src/`**: Carpeta que contiene todo el código fuente de la aplicación.
  * **`api/`**: Contiene la configuración de Axios ([axios.ts](file:///c:/Users/Gabop/Desktop/Clases/4to%20a%C3%B1o/Dise%C3%B1o%20Web/bfa-digital/src/api/axios.ts)) para peticiones HTTP.
  * **`app/`**: Componentes generales de la aplicación.
  * **`routes/`**: Define las pantallas y vistas utilizando TanStack Router.
  * **`store/`**: Manejo del estado global de la aplicación (Zustand) y esquemas OpenAPI.
  * **`styles/`**: Estilos globales y configuración de temas.
* **`vite.config.ts`**: Configuración de Vite para la carga del proyecto, plugins de React, TanStack Router y Tailwind CSS.

---

## 🛠️ Tecnologías Principales Utilizadas

* **React** (v18)
* **Vite** (Herramienta de construcción rápida para el frontend)
* **Tailwind CSS** (Estilos y utilidades de CSS modernos)
* **TanStack Router** (Gestión robusta y segura de tipos de rutas)
* **TanStack Query** (Sincronización de datos con el servidor y caché)
* **Axios** (Cliente HTTP para peticiones a la API)
* **Zustand** (Gestión de estado global ligero y rápido)