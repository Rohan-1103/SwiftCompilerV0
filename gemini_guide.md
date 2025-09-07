# Gemini Guide

This guide provides an overview of the project structure, how to run the project, and some common commands.

## Project Structure

```
c:\SwiftCompilerV0\
├───.gitignore
├───components.json
├───manual_changes.md
├───middleware.ts
├───next.config.js
├───package.json
├───pnpm-lock.yaml
├───postcss.config.mjs
├───tsconfig.json
├───app\
│   ├───globals.css
│   ├───layout.tsx
│   ├───manifest.json
│   ├───not-found.tsx
│   ├───page.tsx
│   ├───robots.ts
│   ├───sitemap.ts
│   ├───api\
│   │   ├───compile\
│   │   │   └───route.ts
│   │   └───projects\
│   │       ├───route.tsx
│   │       ├───[id]\
│   │       │   ├───route.ts
│   │       │   └───files\
│   │       │       └───route.ts
│   │       └───[projectId]\
│   │           └───files\
│   │               └───[fileId]\
│   │                   └───route.ts
│   ├───auth\
│   │   ├───error\
│   │   │   └───page.tsx
│   │   ├───login\
│   │   │   └───page.tsx
│   │   ├───sign-up\
│   │   │   └───page.tsx
│   │   └───sign-up-success\
│   │       └───page.tsx
│   └───projects\
│       └───page.tsx
├───components\
│   ├───code-editor.tsx
│   ├───error-boundary.tsx
│   ├───file-explorer.tsx
│   ├───header.tsx
│   ├───loading-spinner.tsx
│   ├───project-manager.tsx
│   ├───sidebar.tsx
│   ├───theme-provider.tsx
│   ├───user-menu.tsx
│   └───ui\
│       ├───accordion.tsx
│       ├───alert-dialog.tsx
│       ├───alert.tsx
│       ├───aspect-ratio.tsx
│       ├───avatar.tsx
│       ├───badge.tsx
│       ├───breadcrumb.tsx
│       ├───button.tsx
│       ├───calendar.tsx
│       ├───carousel.tsx
│       ├───chart.tsx
│       ├───checkbox.tsx
│       ├───collapsible.tsx
│       ├───command.tsx
│       ├───context-menu.tsx
│       ├───dialog.tsx
│       ├───drawer.tsx
│       ├───dropdown-menu.tsx
│       ├───form.tsx
│       ├───hover-card.tsx
│       ├───input-otp.tsx
│       ├───input.tsx
│       ├───label.tsx
│       ├───menubar.tsx
│       ├───navigation-menu.tsx
│       ├───pagination.tsx
│       ├───popover.tsx
│       ├───progress.tsx
│       ├───radio-group.tsx
│       ├───resizable.tsx
│       ├───scroll-area.tsx
│       ├───select.tsx
│       ├───separator.tsx
│       ├───sheet.tsx
│       ├───sidebar.tsx
│       ├───skeleton.tsx
│       ├───slider.tsx
│       ├───sonner.tsx
│       ├───switch.tsx
│       ├───table.tsx
│       ├───tabs.tsx
│       ├───textarea.tsx
│       ├───toast.tsx
│       ├───toaster.tsx
│       ├───toggle-group.tsx
│       ├───toggle.tsx
│       ├───tooltip.tsx
│       ├───use-mobile.tsx
│       └───use-toast.ts
├───hooks\
│   ├───use-mobile.ts
│   └───use-toast.ts
├───lib\
│   ├───compilation-service.ts
│   ├───utils.ts
│   └───supabase\
│       ├───client.ts
│       ├───middleware.ts
│       └───server.ts
├───public\
│   ├───placeholder-logo.png
│   ├───placeholder-logo.svg
│   ├───placeholder-user.jpg
│   ├───placeholder.jpg
│   └───placeholder.svg
├───scripts\
│   ├───001_create_users_profiles.sql
│   ├───002_create_projects_table.sql
│   ├───003_create_project_files_table.sql
│   ├───004_create_compilation_logs_table.sql
│   └───005_create_project_templates.sql
└───styles\
    └───globals.css
```

## How to Run the Project

1.  **Install Dependencies:**

    ```bash
    npm install
    ```

2.  **Run the Development Server:**

    ```bash
    npm run dev
    ```

    This will start the Next.js development server. You can access the application in your browser at `http://localhost:3000` (or another port if 3000 is in use).

## Common Commands

*   **Linting:**

    ```bash
    npm run lint
    ```

    This command runs ESLint to check for code style and quality issues.

*   **Building for Production:**

    ```bash
    npm run build
    ```

    This command builds the application for production deployment.

*   **Starting Production Server:**

    ```bash
    npm run start
    ```

    This command starts the Next.js production server after building the application.

## Supabase Configuration

This project uses Supabase for authentication and database operations. You will need to set up your Supabase project and configure the environment variables.

1.  **Create a Supabase Project:** Go to [Supabase](https://supabase.io/) and create a new project.
2.  **Get API Keys:** In your Supabase project dashboard, navigate to `Settings > API` to find your `Project URL` and `anon public` key.
3.  **Environment Variables:** Create a `.env.local` file in the root of your project and add the following:

    ```
    NEXT_PUBLIC_SUPABASE_URL=YOUR_SUPABASE_PROJECT_URL
    NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
    ```

4.  **Database Schema:** The `scripts` directory contains SQL files to set up the necessary tables in your Supabase database. You can run these scripts directly in your Supabase SQL editor.

    *   `001_create_users_profiles.sql`
    *   `002_create_projects_table.sql`
    *   `003_create_project_files_table.sql`
    *   `004_create_compilation_logs_table.sql`
    *   `005_create_project_templates.sql`

## Notes

*   The project uses `pnpm-lock.yaml` but `npm` is used for package management. You can switch to `pnpm` if you prefer.
*   The project includes dependencies for Svelte, Vue, and Remix, which are not actively used in the current Next.js setup. These might be remnants of previous experiments or future plans.
*   **Edge Runtime Compatibility:** Some Supabase modules use Node.js APIs that are not supported in the Edge Runtime. This might cause issues if deploying to an Edge environment. Consider alternative Supabase client configurations or serverless functions for Edge deployments.