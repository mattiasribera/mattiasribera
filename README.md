<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Mattias Ribera — C# / .NET · Angular · SQL Server" width="100%">
</picture>

Desarrollo aplicaciones web con **C# / .NET** en el backend y **Angular** en el frontend, sobre SQL Server y PostgreSQL. Cada proyecto de abajo tiene el código abierto y, cuando se puede, una **demo en vivo con entrada de un clic**: no hace falta registrarse para probarlos.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://terranova-marketplace.vercel.app"><img src="assets/terranova-marketplace.webp" alt="TerraNova Marketplace" width="100%"></a>
<h3><a href="https://github.com/mattiasribera/TerraNova-Marketplace">TerraNova Marketplace</a></h3>
<p>Portal inmobiliario: catálogo con mapa, planes pagos y verificación de anunciantes con documentos privados y marca de agua.</p>
<p><sub>ASP.NET Core 10 · SQL Server · Angular 21 SSR</sub><br><b><a href="https://terranova-marketplace.vercel.app">Demo</a> · <a href="https://github.com/mattiasribera/TerraNova-Marketplace">Código</a></b></p>
</td>
<td width="50%" valign="top">
<a href="https://samaipata-demo.vercel.app"><img src="assets/samaipata.webp" alt="Turismo Samaipata" width="100%"></a>
<h3><a href="https://github.com/mattiasribera/plataforma-turismo-samaipata">Turismo Samaipata</a></h3>
<p>Portal turístico con mapa, estado de la carretera y panel por roles. Clean Architecture, CQRS y más de 800 tests.</p>
<p><sub>.NET 8 · PostGIS · Next.js</sub><br><b><a href="https://samaipata-demo.vercel.app">Demo</a> · <a href="https://github.com/mattiasribera/plataforma-turismo-samaipata">Código</a></b></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://soporte-tecnico-demo.vercel.app"><img src="assets/upds.webp" alt="Plataforma Sistemas UPDS" width="100%"></a>
<h3><a href="https://github.com/mattiasribera/plataforma-sistemas-upds">Plataforma Sistemas UPDS</a></h3>
<p>Sistema interno en uso: soporte técnico, laboratorios, horarios y auxiliares. PWA con permisos por rol.</p>
<p><sub>Angular · FastAPI · PostgreSQL</sub><br><b><a href="https://soporte-tecnico-demo.vercel.app">Demo</a> · <a href="https://github.com/mattiasribera/plataforma-sistemas-upds">Código</a></b></p>
</td>
<td width="50%" valign="top">
<a href="https://kernelcrew-demo.vercel.app"><img src="assets/kernelcrew.webp" alt="KernelCrew" width="100%"></a>
<h3><a href="https://github.com/mattiasribera/KernelCrew">KernelCrew</a></h3>
<p>Plataforma de cursos con créditos, moderación de contenido y certificados. Proyecto en equipo.</p>
<p><sub>Angular · Laravel · Sanctum</sub><br><b><a href="https://kernelcrew-demo.vercel.app">Demo</a> · <a href="https://github.com/mattiasribera/KernelCrew">Código</a></b></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://plomeria-demo.vercel.app"><img src="assets/plomeria.webp" alt="Plomería" width="100%"></a>
<h3><a href="https://github.com/mattiasribera/Plomeria-app">Plomería</a></h3>
<p>Órdenes de trabajo para plomeros con materiales, mano de obra y exportación a Excel; seguridad con RLS.</p>
<p><sub>Next.js · Supabase · PostgreSQL</sub><br><b><a href="https://plomeria-demo.vercel.app">Demo</a> · <a href="https://github.com/mattiasribera/Plomeria-app">Código</a></b></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/mattiasribera/feedback-rag-engine"><img src="assets/feedback-rag-engine.svg" alt="feedback-rag-engine" width="100%"></a>
<h3><a href="https://github.com/mattiasribera/feedback-rag-engine">feedback-rag-engine</a></h3>
<p>Motor de asistentes RAG configurable por dominio, con evaluación medida y ciclo de feedback.</p>
<p><sub>Python · Django · ChromaDB</sub><br><b><a href="https://github.com/mattiasribera/feedback-rag-engine">Código</a></b></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/mattiasribera/WarriorsReborn/releases"><img src="assets/warriorsreborn.svg" alt="WarriorsReborn" width="100%"></a>
<h3><a href="https://github.com/mattiasribera/WarriorsReborn">WarriorsReborn</a></h3>
<p>Port nativo a PC de un juego de Xbox (2005) con renderizador Vulkan. No incluye datos del juego.</p>
<p><sub>C · Vulkan · ingeniería inversa</sub><br><b><a href="https://github.com/mattiasribera/WarriorsReborn/releases">Releases</a> · <a href="https://github.com/mattiasribera/WarriorsReborn">Código</a></b></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/mattiasribera/SignBridge"><img src="assets/signbridge.svg" alt="SignBridge" width="100%"></a>
<h3><a href="https://github.com/mattiasribera/SignBridge">SignBridge</a></h3>
<p>Práctica del alfabeto de señas y traducción de señas a voz con IA en el dispositivo.</p>
<p><sub>.NET 10 MAUI · ONNX</sub><br><b><a href="https://github.com/mattiasribera/SignBridge">Código</a></b></p>
</td>
</tr>
</table>

<sub>Las demos usan datos inventados y corren en servidores gratuitos: si estuvieron inactivas, la primera carga tarda unos segundos.</sub>

### Cómo trabajo

- **Pruebas primero:** escribo el test que falla antes del arreglo; los proyectos grandes tienen CI en GitHub Actions.
- **Seguro por defecto:** JWT con roles, políticas RLS, límites de pedidos y revisión de cada cambio sensible.
- **Desplegado de verdad:** IIS, Render, Vercel y Supabase, con la configuración fuera del código.
- **IA como herramienta:** trabajo con agentes de código (Claude Code y otros) y reviso lo que producen antes de integrarlo.

### Tecnologías

**Backend:** C#, ASP.NET Core, Entity Framework Core, xUnit · FastAPI, Laravel  
**Frontend:** Angular, TypeScript, Tailwind CSS · React / Next.js  
**Datos:** SQL Server, PostgreSQL (PostGIS), Supabase  
**Herramientas:** Git, GitHub Actions, Docker, Linux
