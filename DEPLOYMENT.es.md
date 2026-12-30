# Guía de integración y publicación

[English](DEPLOYMENT.md) · **Español** · [Catálogo de componentes](README.es.md)

Este repositorio contiene plantillas de código. Compila, ejecuta y publica la aplicación que las integra; aquí no se incluye un servidor de desarrollo, un paquete de producción, un Dockerfile ni una plantilla de variables de entorno.

## 1. Preparar y validar la colección de código

Desde la raíz del repositorio, comprueba Node.js y npm e instala las dependencias fijadas. Los mínimos declarados son Node.js 16+ y npm 8+; elige una versión con soporte para nuevos proyectos.

```bash
node --version
npm --version
npm ci
npm run validate
npm run build
```

Los comandos validan TypeScript sin generar JavaScript ni un directorio de compilación publicable; [tsconfig.json](tsconfig.json) incluye las tres carpetas de plantillas. Dos archivos históricos del panel de control excluidos expresamente ([Template1](Template1/DashboardTailwindReact.old.tsx), [Template2](Template2/DashboardTailwindReact.old.tsx)) dependen de un módulo `../devsecops-security` que no está disponible y no pueden integrarse tal como están. Los otros seis archivos `.old.tsx` y todos los ejemplos de código React actuales siguen comprobándose. La integración continua existente usa `npm install` y Node.js 18 y 20; superar la comprobación de tipos no acredita que estén implementados los marcadores de posición ni que la integración en el navegador sea segura.

## 2. Consultar el catálogo

Abre [component-viewer.html](component-viewer.html) en tu navegador desde una copia local. Muestra los datos descriptivos y rutas del catálogo React, no ejemplos interactivos de todos los componentes. Solicita scripts de React, React DOM, Babel y Tailwind a CDN externos, por lo que requiere acceso a esos recursos a través de la red. No interpretes las etiquetas de estado como prueba de preparación para producción.

Este repositorio no dispone de servidor `npm start`. Los scripts `dev` y `preview` muestran instrucciones; `npm run preview` indica el archivo del catálogo, pero no lo abre ni inicia un servidor.

## 3. Integrar ejemplos de React

1. Crea o elige un proyecto React con TypeScript. Configura Tailwind CSS siguiendo el procedimiento recomendado para las herramientas elegidas en ese proyecto.
2. Examina un ejemplo de código como [Template1/LandingPageTailwindReact.tsx](Template1/LandingPageTailwindReact.tsx). Revisa sus importaciones y copia los módulos relacionados y recursos de traducción necesarios a las rutas correspondientes del proyecto de destino.
3. Sustituye datos, recursos, rutas y funciones de ejemplo por los equivalentes de tu aplicación. Evita copiar archivos que solo contengan marcadores de posición o depender de código antiguo sin revisarlo. Algunas rutas de imágenes de ejemplo no están incluidas y algunos enlaces a anclas carecen de su sección correspondiente (por ejemplo, `#contact` en la página de inicio clásica). Comprueba cada ruta y ancla en la aplicación integrada, en lugar de dar por hecho que están completas.
4. Sigue las instrucciones de desarrollo, pruebas y compilación del proyecto de destino. Valida los componentes integrados: interacciones, estados adaptables, navegación y accesibilidad.

## 4. Integrar ejemplos HTML de Angular

1. Utiliza una aplicación Angular existente con Tailwind CSS configurado.
2. Examina un fragmento como [Template1/DashboardTailwindAngular.html](Template1/DashboardTailwindAngular.html).
3. Proporciona el componente TypeScript, los enlaces de datos, gestores de eventos, rutas, recursos de traducción y otros recursos que necesita el fragmento.
4. Utiliza los comandos de compilación y pruebas del proyecto Angular de destino. La comprobación TypeScript de la raíz no compila una aplicación Angular.

## 5. Publicar y proteger la privacidad de visitantes

Consulta la [atribución de terceros y comprobación de derechos](THIRD_PARTY_NOTICES.md#español). Sustituye las marcas de ejemplo y fotografías no verificadas por recursos propios o de licencia documentada antes de publicar; un enlace a la fuente o la licencia del paquete no acredita derechos sobre imágenes de terceros.

- Compila la aplicación de destino y publica su resultado siguiendo las instrucciones de ese proyecto. Aquí no se proporciona una imagen Docker en la raíz, un archivo `.env.example` ni un servicio web.
- La colección contiene ejemplos preparados para incorporar analítica, no un servicio de analítica configurado. Examina las conexiones y peticiones de red, mantén desactivada la analítica opcional salvo que sea expresamente necesaria y evita enviar datos reales a los ejemplos. Nunca incorpores claves privadas ni credenciales de servicios en variables o código frontend.
- Revisa dependencias, seguridad, accesibilidad, traducciones, peticiones de red y cualquier almacenamiento o cookie de la aplicación integrada. Documenta los recursos de terceros necesarios y cualquier recopilación de datos; cuando las cookies o el seguimiento opcionales requieran consentimiento, obtén ese consentimiento antes de activarlos. Esta colección no ofrece garantías de privacidad ni seguridad.

## Resolución de problemas

| Síntoma | Comprobación |
| --- | --- |
| Falta npm o Node.js | Comprueba las versiones instaladas y utiliza una versión de Node.js con soporte. |
| Falla la validación del código | Revisa la salida del comando y confirma que las dependencias fijadas se instalaron correctamente; no eludas los errores. |
| Faltan estilos | Comprueba la configuración de Tailwind y las importaciones CSS del proyecto de destino. |
| Faltan módulos o enlaces de datos de Angular | Incorpora los módulos relacionados necesarios o implementa la lógica específica del proyecto de destino. |
| Esperabas un paquete de producción | La compilación de la raíz es una comprobación TypeScript, no la compilación de una aplicación. |

Ejecuta estos comandos desde el directorio correcto del proyecto para consultar las instalaciones de React y Tailwind:

```bash
npm list react tailwindcss
```
