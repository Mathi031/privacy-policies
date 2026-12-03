# Manzanero Maps — Política de Privacidad

Última actualización: 3 de diciembre de 2026

🌐 [English version](./)

## 1. Introducción

Manzanero Maps es desarrollada por George Miguel Puma Salcedo ([georgepuma.dev](https://georgepuma.dev)), desarrollador individual. Esta política se aplica a la aplicación móvil **Manzanero Maps** (application ID `dev.mathi031.inkamapsfield`), distribuida en Google Play y/o App Store.

La app muestra un mapa de campo (Arequipa) usando la API de mapa de **InkaMaps**, render **MapLibre** y rutas de vista previa vía **OSRM**. No crea cuentas de usuario ni sincroniza datos personales a un backend propio de la app.

## 2. Resumen (TL;DR)

- No hay cuentas ni perfil de usuario en Manzanero Maps.
- La ubicación (When In Use) es opcional y se usa en el dispositivo para el puck y el origen de rutas.
- Destinos marcados y reverse geocode viven en memoria de sesión; no hay historial en la nube de esta app.
- Los tiles offline de Arequipa se guardan solo en el dispositivo y puedes borrarlos desde el menú.
- Hay internet para mapa online, geocode y rutas; el pack offline reduce la dependencia de red para pan/zoom en Arequipa.
- Sin analíticas propias, sin publicidad, sin rastreadores de la app.

## 3. Datos que trata la app

| Dato | Uso | Conservación |
|------|-----|--------------|
| Ubicación del dispositivo (When In Use) | Mostrar tu posición y calcular rutas Drive de vista previa | Solo en el dispositivo mientras usas la función; no se sube a servidores de Manzanero Maps |
| Coordenadas de destinos que marcas | Reverse geocode y preview de ruta | En memoria de la sesión |
| Tiles de mapa descargados (offline) | Ver el mapa sin red | Almacenamiento local; borrables desde el menú |

## 4. Servicios de terceros

- **InkaMaps** (mapa base y geocode): peticiones de estilo/tiles/geocode con una clave de API en el build. Consulta también la política de InkaMaps.
- **OSRM** (demo público u endpoint que configures): geometría de ruta Drive. Requiere red; no forma parte del pack offline.
- **MapLibre**: motor de renderizado open source en el dispositivo.

## 5. Permisos

- **Ubicación (aproximada/precisa, solo en uso):** opcional. Sin permiso el mapa sigue usable; no hay “Mi ubicación” ni origen GPS para rutas.
- **Internet:** necesario para mapa online, geocode y rutas.

## 6. Menores

La app no está dirigida a menores de 13 años y no recopila datos de menores de forma intencional.

## 7. Contacto

Preguntas sobre privacidad: [georgepuma.dev](https://georgepuma.dev) o la ficha de tienda de Manzanero Maps.
