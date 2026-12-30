# Integration and deployment guide

**English** · [Español](DEPLOYMENT.es.md) · [Component catalogue](README.md)

This repository supplies source templates. Build, run and deploy the application that integrates them; it does not supply a development server, production bundle, Dockerfile or environment-variable template.

## 1. Prepare and validate the source collection

From the repository root, check Node.js and npm and install the locked dependencies. The declared minimums are Node.js 16+ and npm 8+; choose a supported release for new projects.

```bash
node --version
npm --version
npm ci
npm run validate
npm run build
```

The commands validate TypeScript without producing JavaScript or a deployable build directory; [tsconfig.json](tsconfig.json) includes all three template directories. Two explicitly excluded historical dashboard files ([Template1](Template1/DashboardTailwindReact.old.tsx), [Template2](Template2/DashboardTailwindReact.old.tsx)) depend on an unavailable `../devsecops-security` module and cannot be integrated as supplied. The remaining six `.old.tsx` files and all current React source examples are still checked. The existing CI uses `npm install` and Node.js 18 and 20; passing a type check does not establish that placeholders are implemented or that a browser integration is safe.

## 2. Inspect the catalogue

Open [component-viewer.html](component-viewer.html) in your browser from a local checkout. It displays the React catalogue metadata and paths, not live examples of every component. It requests React, React DOM, Babel and Tailwind scripts from external CDNs, so it requires network access to those resources. Do not treat its status badges as proof of production readiness.

There is no `npm start` server in this repository. The `dev` and `preview` scripts print instructions; `npm run preview` names the catalogue file but does not open it or start a server.

## 3. Integrate React examples

1. Create or choose a React TypeScript project. Configure Tailwind CSS using the setup recommended for that project's chosen toolchain.
2. Inspect a source example such as [Template1/LandingPageTailwindReact.tsx](Template1/LandingPageTailwindReact.tsx). Inspect its imports and copy the required related modules and translation resources to appropriate paths in the destination project.
3. Replace sample data, assets, routes and callbacks with your application equivalents. Avoid copying placeholder-only files or relying on legacy source without review. Some example image paths are not included and some fragment links lack matching sections (for example, `#contact` in the classic landing page). Verify each route and anchor in the integrated application rather than assuming these are complete.
4. Use the destination project's development, test and build instructions. Validate the integrated components, including all interactions, responsive states, navigation and accessibility.

## 4. Integrate Angular HTML examples

1. Use an existing Angular application with Tailwind CSS configured.
2. Inspect a fragment such as [Template1/DashboardTailwindAngular.html](Template1/DashboardTailwindAngular.html).
3. Supply the TypeScript component, bindings, event handlers, routes, translation resources and assets required by the fragment.
4. Use the destination Angular project's build and test commands. The root TypeScript check does not compile an Angular application.

## 5. Deploy and protect visitor privacy

Check the [third-party attribution and rights checklist](THIRD_PARTY_NOTICES.md). Replace sample brands and unverified photographs with your own or documented licensed assets before deployment; a source link or package license is not clearance for third-party images.

- Build the destination application and deploy its generated output using that project's instructions. No root Docker image, `.env.example` or web service is provided here.
- The collection includes analytics-ready examples, not a configured analytics service. Inspect hooks and network requests, keep optional analytics disabled unless explicitly needed, and avoid sending real data to examples. Never embed private keys or service credentials into frontend variables or source.
- Review dependencies, security, accessibility, translations, network requests and any storage or cookies in the integrated application. Document necessary third-party resources and any data collection; where optional cookies or tracking require consent, obtain it before activation. A privacy or security guarantee is outside this collection's scope.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Missing npm or Node.js | Verify installed versions and use a supported Node.js release. |
| Source validation fails | Inspect the command output and confirm the locked dependencies installed correctly; do not bypass errors. |
| Missing styles | Check Tailwind configuration and CSS imports in the destination project. |
| Missing modules or unknown Angular bindings | Bring across the required companion modules or implement destination-specific logic. |
| Expected a production bundle | The root build is a TypeScript check, not an application build. |

Run these commands from the correct project directory to inspect React/Tailwind installations:

```bash
npm list react tailwindcss
```
