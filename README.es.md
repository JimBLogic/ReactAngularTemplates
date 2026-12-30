# Biblioteca de componentes frontend

[English](README.md) · **Español**

Colección de ejemplos frontend de React (TSX) y Angular (HTML) con estilos de Tailwind CSS. Son plantillas de código y ejemplos de integración, no una aplicación autónoma ni un paquete de interfaz listo para producción.

## Explorar las colecciones de componentes

| Tema | React | HTML de Angular |
| --- | --- | --- |
| [Ciberpunk (Template1)](Template1/) | Autenticación, panel de control, página de inicio, formulario de contacto, perfil, tabla | Panel de control, página de inicio, formulario de contacto, perfil, tabla |
| [Moderno (Template2)](Template2/) | Autenticación, panel de control, página de inicio, formulario de contacto, perfil, tabla | Panel de control, página de inicio, formulario de contacto, perfil, tabla |
| [Clásico (Template3)](Template3/) | Autenticación, panel de control, página de inicio, formulario de contacto, perfil, tabla | No disponible |

Algunos ejemplos están incompletos: en Template1 y Template2, los archivos de React del panel de control, perfil y tabla solo contienen comentarios de marcador de posición. Se conservan archivos antiguos `.old.tsx` en ambas carpetas; revisa su contenido y dependencias antes de elegir un punto de partida.

## Primeros pasos

1. Explora las carpetas de código anteriores. Para consultar el catálogo en un navegador, descarga o clona el repositorio y abre [component-viewer.html](component-viewer.html). Muestra descripciones y rutas de los componentes React, no una vista interactiva de todos los componentes; carga scripts desde CDN externos.
2. Comprueba que tienes Node.js y npm instalados. [package.json](package.json) declara Node.js 16+ y npm 8+ como mínimos; utiliza una versión de Node.js con soporte para comenzar nuevos proyectos.

```bash
node --version
npm --version
```

3. Desde la raíz del repositorio, instala las dependencias fijadas y ejecuta las comprobaciones del código:

```bash
npm ci
npm run validate
npm run build
```

4. Integra el código elegido en tu propio proyecto de React o Angular. Consulta la [guía de integración y publicación](DEPLOYMENT.es.md).

## Alcance de la integración

- Los ejemplos de React están pensados para React 18+ con TypeScript y Tailwind CSS.
- Los ejemplos de Angular son fragmentos de plantillas HTML; necesitan una aplicación Angular existente, la lógica de componentes correspondiente, enlaces de datos, rutas y recursos. Este repositorio no incluye un espacio de trabajo de Angular.
- Los ejemplos contienen patrones de diseño adaptable, accesibilidad y validación de entradas, así como recursos de traducción en inglés, español, japonés y urdu. Son ejemplos, no garantías de accesibilidad, seguridad o localización verificadas de forma independiente.
- Revisa los formularios, recursos de ejemplo, servicios externos y enlaces de analítica antes de integrarlos; no introduzcas credenciales reales ni datos personales en el catálogo o los ejemplos.
- Algunas rutas de recursos de ejemplo (por ejemplo, `/favicon.ico`, `/assets/images/about-company.jpg` y `/images/illumination1.jpg`) no se proporcionan. Algunas anclas de navegación tampoco tienen una sección correspondiente en el ejemplo (como `#contact` en la página de inicio clásica). Proporciona los recursos y las secciones o rutas correspondientes en tu aplicación de destino antes de activar esos enlaces.

## Qué comprueba el repositorio

`npm run validate` y `npm run build` comprueban TypeScript sin generar un paquete de producción. La [configuración de TypeScript](tsconfig.json) incluye Template1, Template2 y Template3, no una compilación completa de Angular. Excluye expresamente solo dos archivos históricos del panel de control ([Template1](Template1/DashboardTailwindReact.old.tsx), [Template2](Template2/DashboardTailwindReact.old.tsx)) porque falta su dependencia `../devsecops-security`. Se conservan como referencias históricas, no como componentes utilizables o validados. Los otros seis archivos `.old.tsx` siguen incluidos en las comprobaciones TypeScript; los marcadores de posición actuales del panel de control también se comprueban, y superar la comprobación de tipos no significa que estén implementados. Los scripts `test` y `dev` son informativos y no existe un script `npm start`. El script `preview` indica el nombre correcto del archivo del catálogo; abre directamente el HTML.

Estas comprobaciones no acreditan compatibilidad con navegadores, accesibilidad completa, seguridad, preparación para producción ni pruebas de extremo a extremo.

**Versión del paquete:** 2.0.0 · **Licencia declarada:** MIT en package.json. No hay un archivo LICENSE independiente en esta revisión.

Lee la [atribución de terceros y comprobación de derechos](THIRD_PARTY_NOTICES.md#español) antes de reutilizar o publicar los ejemplos, en particular las fotografías de ejemplo remotas, las marcas y los avisos de dependencias.
