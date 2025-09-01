# FashionHub Project

Este proyecto es un monorepo que contiene una aplicación de comercio electrónico completa con un frontend de React y un backend de Node.js/Express.

## Estructura del Proyecto

-   `/FashionHub/frontend`: Contiene la aplicación de React creada con `create-react-app`.
-   `/FashionHub/backend`: Contiene la API de Express y la lógica del servidor.
-   `/vercel.json`: Archivo de configuración para el despliegue en Vercel.

## Despliegue en Vercel

Este proyecto está optimizado para un despliegue sencillo en Vercel. Sigue estos pasos:

### 1. Importar el Proyecto en Vercel

-   Conecta tu cuenta de Git (GitHub, GitLab, Bitbucket) a Vercel.
-   Importa el repositorio del proyecto.

### 2. Configurar el Proyecto

Vercel detectará automáticamente que es un monorepo y te pedirá que selecciones el directorio raíz.

-   **Root Directory**: Selecciona `FashionHub/frontend` en la configuración del proyecto de Vercel. Vercel usará este directorio como la raíz para ejecutar los comandos de build.

Vercel usará la configuración de `vercel.json` en la raíz del repositorio para manejar los builds y el enrutamiento:
-   El frontend se construirá como un sitio estático.
-   El backend en `FashionHub/backend` se desplegará como una función *serverless*.
-   Las solicitudes a `/api/...` serán redirigidas automáticamente a la función del backend.

### 3. Añadir Variables de Entorno

En la configuración de tu proyecto en Vercel, ve a `Settings > Environment Variables` y añade las siguientes variables. Estas son cruciales para que el backend funcione correctamente.

-   `MONGO_URI`: La cadena de conexión a tu base de datos de MongoDB.
    -   *Ejemplo*: `mongodb+srv://<user>:<password>@cluster.mongodb.net/myFirstDatabase?retryWrites=true&w=majority`
-   `JWT_SECRET`: Una cadena secreta larga y aleatoria para firmar los tokens de autenticación.
    -   *Puedes generar una usando `openssl rand -base64 32` en tu terminal.*
-   `ADMIN_SETUP_KEY`: Una clave secreta para proteger la ruta de creación del primer administrador (`/api/auth/setup-admin`).
-   `STRIPE_SECRET_KEY`: Tu clave secreta de la API de Stripe (ej. `sk_test_...`).

### 4. Desplegar

-   Haz clic en el botón "Deploy". Vercel construirá el frontend, desplegará la API del backend y conectará todo según la configuración de `vercel.json`.

¡Y eso es todo! Tu aplicación de FashionHub estará en vivo.
