# Intranet GIS de Monitoreo — Procesadora Perú S.A.C.

Mapa en tiempo real de los operarios que hacen la toma de inventario en los almacenes de una empresa
agroindustrial, con reportes de avance, tiempo por conteo e incidencias.

[![Demo de la Intranet GIS](https://img.youtube.com/vi/w3HSixlCdi0/maxresdefault.jpg)](https://youtu.be/w3HSixlCdi0)

<p align="center"><b><a href="https://youtu.be/w3HSixlCdi0">▶ Ver la demo en YouTube</a></b> ·
<a href="https://alonsousat.github.io/intranet-procesadora-peru">Sitio desplegado</a> (requiere credenciales de la empresa) ·
<a href="docs/Manual%20de%20usuario%20-%20Web%20e%20Intranet.pdf">Manual de usuario</a> ·
<a href="docs/Presentacion%20Procesadora%20Peru.pdf">Presentación del proyecto</a></p>

**Mi rol:** fui uno de los 3 líderes técnicos de un equipo de 25 desarrolladores, a cargo del frente web:
desarrollé esta intranet y el [sitio web corporativo](https://github.com/AlonsoUSAT/web-procesadora-peru).

## El problema

La toma de inventario se llevaba en hojas Excel: la supervisión no veía en tiempo real quién estaba contando,
en qué almacén ni cuánto tardaba cada conteo. Para eso el equipo construyó una app Android para los operarios y
esta intranet para la oficina, ambas sobre la API oficial de la empresa.

## Resultados del ecosistema

- La app de inventario la usan **más de 100 operarios** en **más de 20 almacenes**.
- Redujo el tiempo de toma de inventario en **más de 40 %** frente a las hojas Excel.
- La intranet muestra cada conteo sobre el mapa y se actualiza sola **cada 15 segundos**.
- La Pedidos App (requerimientos internos de insumos) se entregó con **776 pruebas automáticas** y **19 servicios
  de la API** integrados.

## Arquitectura

```
 App Android de inventario ──┐
 (offline-first, operarios)  │        API REST oficial                  Intranet GIS (este repo)
                             ├──►   api.procesadoraperu.com    ◄──   supervisión en la oficina
 Pedidos App (Android)     ──┘      JWT · integra el ERP Nisira        mapa · reportes · incidencias
 (requerimientos de insumos)        (productos, stock, sucursales)

 Sitio web corporativo (React + Vite) — público, en Vercel
```

**Por qué estas decisiones:**

| Decisión | Motivo |
|---|---|
| Solo frontend sobre la API oficial | Una sola fuente de verdad con la app y el ERP: la intranet no duplica datos ni necesita su propia base. |
| JavaScript sin frameworks + Leaflet | Sin paso de compilación ni dependencias pesadas; se publica como sitio estático (GitHub Pages) y el mapa con OpenStreetMap no tiene costo de licencias. |
| Polling cada 15 s | Suficiente para supervisar en tiempo real y mucho más simple que montar WebSockets sobre una API existente. |
| JWT con refresco cada 10 min y tokens en `sessionStorage` | La sesión se renueva sola mientras se usa y se borra al cerrar el navegador. |
| Escape de HTML en todo dato de la API (`escaparHTML`) | Evita inyección de scripts (XSS) a partir de nombres o productos registrados desde campo. |

## Funcionalidades

- **Inicio de sesión** con JWT y renovación automática del token.
- **Monitor GIS:** ubicación de los operarios sobre el mapa (Leaflet + OpenStreetMap), con cuenta regresiva hasta la
  siguiente actualización.
- **Panel de acopio logístico:** operarios con registro en el día, total de productos contados y mapa de ubicaciones.
- **Reporte de permanencia:** cuánto tomó cada conteo, producto por producto y por sesión.
- **Reporte de incidencias:** eventos operativos por almacén.

## Tecnologías

HTML5 · CSS3 · JavaScript (ES6, sin frameworks) · Leaflet.js · OpenStreetMap · API REST con JWT · GitHub Pages

<!--
CAPTURAS: guarda 3 imágenes en docs/capturas/ (puedes exportarlas del video de demostración) y descomenta esta sección.

## Capturas

| Monitor GIS | Reporte de permanencia | Reporte de incidencias |
|---|---|---|
| ![Monitor GIS](docs/capturas/monitor-gis.png) | ![Reporte de permanencia](docs/capturas/reporte-permanencia.png) | ![Reporte de incidencias](docs/capturas/reporte-incidencias.png) |
-->

## Ejecutarlo localmente

No necesita instalar dependencias: es un sitio estático.

```powershell
git clone https://github.com/AlonsoUSAT/intranet-procesadora-peru.git
cd intranet-procesadora-peru
python -m http.server 8000
```

Abre `http://localhost:8000`. El inicio de sesión usa las credenciales de la API de la empresa, que no son públicas;
para ver el funcionamiento completo, usa el [video de demostración](https://youtu.be/w3HSixlCdi0).
La URL de la API y los intervalos de refresco y de actualización están en `js/api-config.js`.

## Estructura

```
intranet-procesadora-peru/
├── index.html              # Redirige al inicio de sesión
├── templates/              # Páginas: login, monitor GIS y reportes
├── js/
│   ├── api-config.js       # URL de la API, sesión e intervalos
│   ├── loginIntranet.js    # Inicio de sesión y renovación del token
│   ├── app.js              # Monitor GIS (mapa y polling)
│   └── reporte-*.js        # Lógica de cada reporte
├── css/                    # Estilos por página
├── assets/leaflet/         # Leaflet local
└── docs/                   # Manual de usuario, presentación y capturas
```

## El ecosistema completo

Cuatro sistemas, cada uno con su líder técnico. El frente web (intranet y sitio corporativo) estuvo a mi cargo.

| Sistema | Usuarios | Repositorio |
|---|---|---|
| App Android de inventario (offline-first) | Operarios en los almacenes | Privado (código de la empresa) |
| Pedidos App (Android) | Áreas que piden insumos y almacén | Privado (código de la empresa) |
| **Intranet GIS** | Supervisión | Este repositorio · [sitio](https://alonsousat.github.io/intranet-procesadora-peru) |
| **Sitio web corporativo** | Público | [web-procesadora-peru](https://github.com/AlonsoUSAT/web-procesadora-peru) · [sitio](https://web-procesadora-peru.vercel.app) |

### En imágenes

| Sitio web corporativo | App de inventario: sucursal y almacén |
|---|---|
| ![Sitio web corporativo de Procesadora Perú](docs/capturas/web-corporativo.png) | ![App de inventario: selección de sucursal y almacén](docs/capturas/app-inventario-sucursal.png) |
| **App de inventario: registrar un conteo** | **Pedidos App: requerimiento de insumos** |
| ![App de inventario: registro de un conteo sin conexión](docs/capturas/app-inventario-conteo.png) | ![Pedidos App: nuevo requerimiento, confirmación y mis pedidos](docs/capturas/pedidos-app.png) |

Más detalle en la [presentación del proyecto](docs/Presentacion%20Procesadora%20Peru.pdf) (19 diapositivas).

## Autor

**Fernando A. Hernández León** · [LinkedIn](https://linkedin.com/in/fernando-alonso-hernandez/) · [GitHub](https://github.com/AlonsoUSAT)
