# Cómo desplegar Coti Ai en Vercel

Dado que no puedo ejecutar comandos de `git` o `vercel` directamente en este entorno entrelazado, aquí tienes los pasos manuales para desplegar tu aplicación en Vercel. Es muy sencillo.

## Opción 1: Usando GitHub (Recomendado)

Esta es la forma estándar y más robusta, ya que permite actualizaciones automáticas cada vez que guardas cambios.

1.  **Inicializa un repositorio Git**:
    Abre tu terminal en la carpeta del proyecto (`antigraviti-ai`) y ejecuta:
    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    ```

2.  **Sube el código a GitHub**:
    -   Crea un nuevo repositorio en [GitHub.com](https://github.com/new).
    -   Sigue las instrucciones para empujar tu código:
        ```bash
        git remote add origin https://github.com/TU_USUARIO/coti-ai.git
        git branch -M main
        git push -u origin main
        ```

3.  **Importa en Vercel**:
    -   Ve a [Vercel Dashboard](https://vercel.com/dashboard).
    -   Haz clic en "Add New..." -> "Project".
    -   Selecciona tu repositorio de GitHub `coti-ai`.
    -   **Configuración del Proyecto**:
        -   **Framework Preset**: Next.js (se detectará automáticamente).
        -   **Root Directory**: `./` (o déjalo en blanco).
        -   **Environment Variables**: Copia las variables de tu archivo `.env`:
            -   `DATABASE_URL`
            -   `JWT_SECRET`
            -   `STRIPE_SECRET_KEY`
            -   etc.
    -   Haz clic en **Deploy**.

## Opción 2: Usando Vercel CLI

Si tienes Node.js instalado en tu máquina local, puedes usar la línea de comandos de Vercel.

1.  Abre una terminal en la carpeta del proyecto.
2.  Ejecuta:
    ```bash
    npx vercel
    ```
3.  Sigue las instrucciones en pantalla:
    -   `Set up and deploy?` -> `Y`
    -   `Which scope?` -> Selecciona tu cuenta.
    -   `Link to existing project?` -> `N`
    -   `Project name?` -> `coti-ai`
    -   `Directory?` -> `.` (Enter)
    -   `Want to modify settings?` -> `N` (Next.js se configura solo).

## Notas Importantes

-   **Base de Datos**: Asegúrate de que tu base de datos (PostgreSQL) sea accesible desde internet (ej. Neon, Supabase) para que Vercel pueda conectarse.
-   **Environment Variables**: No olvides configurarlas en el panel de Vercel (Settings -> Environment Variables), de lo contrario la aplicación fallará al intentar conectarse a la base de datos o Stripe.
