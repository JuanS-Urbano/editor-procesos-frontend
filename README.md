# Editor de procesos · Frontend

Aplicación web (SPA) para **diseñar y administrar procesos de negocio** de forma visual: lienzo de edición con actividades, arcos y gateways, gestión de usuarios y roles por empresa, historial de cambios y mensajería.

> Proyecto académico en equipo — Pontificia Universidad Javeriana, 2026.
> Backend: [editor-procesos-backend](https://github.com/JuanS-Urbano/editor-procesos-backend)

## Funcionalidades

- **Editor visual de diagramas** construido desde cero con Angular CDK: lienzo, barra de herramientas y paneles de propiedades para actividades, arcos y gateways.
- Autenticación con JWT, guards de rutas y registro de empresas.
- Gestión de procesos, lanes, roles y usuarios por empresa.
- Historial de cambios, mensajería entre procesos y dashboard.

## Tecnologías

| Área | Herramientas |
|---|---|
| Frontend | Angular 21 (componentes standalone, rutas con carga diferida) · TypeScript · RxJS · Angular CDK · Angular SSR |
| Pruebas | Vitest (unitarias) · Selenium WebDriver (end-to-end, rama `DEV2`) |
| Despliegue | Docker + Nginx · Kubernetes (MicroK8s) · GitHub Actions · GHCR |

## Estructura

```
src/app/
├── core/        → servicios base, interceptores y guards de autenticación
├── services/    → clientes HTTP de la API (procesos, lanes, gateways, actividades…)
├── shared/      → componentes reutilizables
└── features/    → auth · dashboard · editor · procesos · lanes · roles · usuarios · historial · mensajeria · layout
```

## Cómo ejecutarlo

Requisitos: Node.js 20+ y el [backend](https://github.com/JuanS-Urbano/editor-procesos-backend) corriendo en `http://localhost:8080`.

```bash
npm install
npm start        # http://localhost:4200 (las llamadas a /api pasan por proxy.conf.json)
npm test         # pruebas unitarias con Vitest
```

Con Docker:

```bash
docker build -t editor-procesos-frontend .
docker run -p 80:80 editor-procesos-frontend
```

## Mi aporte

Desarrollé la mayor parte de las funcionalidades del frontend: el **editor de diagramas** (lienzo y paneles de propiedades), los módulos de **procesos, roles, lanes, usuarios, historial y mensajería**, los **componentes compartidos**, los **guards** de autenticación, el **pipeline de despliegue** y las **pruebas end-to-end con Selenium**.

## Equipo

Juan Sebastian Urbano · Pardo250 · Yosefh · Julio César Useche Llanos
