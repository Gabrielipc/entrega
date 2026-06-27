# BFA Digital - Plataforma de Evaluación

Este es el directorio raíz del proyecto **BFA Digital**, un sistema diseñado para la digitalización, aplicación y calificación de subtests de la Batería Factorial de Aptitudes (BFA).

El proyecto está compuesto por dos componentes principales (repositorios separados):

---

## 📁 Componentes del Proyecto

### 1. 🖥️ Frontend (React & TypeScript)
* **Carpeta**: [`bfa-digital`](./bfa-digital)
* **Tecnologías**: React 18, TypeScript, Vite, Tailwind CSS, TanStack Router y Zustand.
* **Propósito**: Proporcionar la interfaz de usuario web para los administradores, psicólogos y participantes que toman las pruebas.
* **Instrucciones de configuración**: Consulta el [README de Frontend](./bfa-digital/README.md) para instalar dependencias (`pnpm` / `npm`) e iniciar el servidor de desarrollo.

### 2. ⚙️ Backend (Spring Boot)
* **Carpeta**: [`psycho-form`](./psycho-form)
* **Tecnologías**: Java, Spring Boot, Maven, JPA/Hibernate.
* **Propósito**: Exponer la API REST, manejar la persistencia de datos, lógica de calificación de las pruebas, seguridad/autenticación y reportería.
* **Instrucciones de configuración**: Consulta el [README de Backend](./psycho-form/README.md) para la configuración de la base de datos, compilación y ejecución de la API.

---

## 🔌 Conectividad entre Frontend y Backend en Local

Para que la aplicación funcione correctamente de forma local:
1. **Iniciar el Backend (Spring Boot)**: Se ejecutará y expondrá la API en el puerto **`8080`** (`http://localhost:8080`).
2. **Iniciar el Frontend (Vite)**: Por defecto, el frontend está preconfigurado para realizar peticiones HTTP directamente a `http://localhost:8080/`.

> [!NOTE]
> Si deseas utilizar una dirección o puerto diferente para la API, puedes configurar la variable de entorno `VITE_API_URL` en un archivo `.env` en la raíz de la carpeta `bfa-digital`.
