# Frontend Component Library

**English** · [Español](README.es.md)

A collection of React (TSX) and Angular (HTML) frontend examples styled with Tailwind CSS. These are source templates and integration examples, not a standalone application or a production-ready UI package.

## Browse the component sets

| Theme | React | Angular HTML |
| --- | --- | --- |
| [Cyberpunk (Template1)](Template1/) | Authentication, dashboard, landing page, contact form, profile, table | Dashboard, landing page, contact form, profile, table |
| [Modern (Template2)](Template2/) | Authentication, dashboard, landing page, contact form, profile, table | Dashboard, landing page, contact form, profile, table |
| [Classic (Template3)](Template3/) | Authentication, dashboard, landing page, contact form, profile, table | Not provided |

Some examples are incomplete: in Template1 and Template2, the React dashboard, profile and table files contain only placeholder comments. Legacy `.old.tsx` files remain in both folders; review their contents and dependencies before selecting a starting point.

## Getting started

1. Browse the source directories above. To explore the catalogue in a browser, download or clone the repository and open [component-viewer.html](component-viewer.html). It shows React component descriptions and source paths, not live renderings of all components; it loads scripts from external CDNs.
2. Check that Node.js and npm are installed. [package.json](package.json) declares Node.js 16+ and npm 8+ as minimums; use a supported Node.js release for new work.

```bash
node --version
npm --version
```

3. From the repository root, install locked dependencies and run the source checks:

```bash
npm ci
npm run validate
npm run build
```

4. Integrate the selected source into your own React or Angular project. See the [integration and deployment guide](DEPLOYMENT.md).

## Integration scope

- React examples target React 18+ with TypeScript and Tailwind CSS.
- Angular examples are HTML template fragments; they require an existing Angular application, matching component logic, bindings, routing and assets. This repository does not include an Angular workspace.
- Examples include responsive design, accessibility and input-validation patterns, and translation resources in English, Spanish, Japanese and Urdu. These are examples rather than independently verified accessibility, security or localization guarantees.
- Review forms, sample assets, external services and analytics hooks before integrating; do not enter real credentials or personal data into the catalogue or examples.
- Some sample asset paths (for example `/favicon.ico`, `/assets/images/about-company.jpg` and `/images/illumination1.jpg`) are not supplied. Some navigation anchors have no matching section in the example (such as `#contact` in the classic landing page). Supply the assets and matching sections or routes in your destination application before enabling those links.

## What the repository checks

`npm run validate` and `npm run build` perform TypeScript checks without emitting a production bundle. The [TypeScript configuration](tsconfig.json) includes Template1, Template2 and Template3, not a complete Angular build. It explicitly omits only two archived dashboard source files ([Template1](Template1/DashboardTailwindReact.old.tsx), [Template2](Template2/DashboardTailwindReact.old.tsx)) because their `../devsecops-security` dependency is not present. They remain historical references, not usable or validated components. The other six `.old.tsx` files remain in the TypeScript checks; the current dashboard placeholders are still included, and passing the type check does not mean they are implemented. The `test` and `dev` scripts are informational, and there is no `npm start` script. The `preview` script prints the correct catalogue filename; open the HTML file directly.

These checks do not establish browser compatibility, full accessibility, security, production readiness or end-to-end testing.

**Package version:** 2.0.0 · **License declaration:** MIT in package.json. A standalone LICENSE file is not present in this revision.

Read the [third-party attribution and rights checklist](THIRD_PARTY_NOTICES.md) before reusing or publishing examples, particularly remote sample photos, brand references and dependency notices.
