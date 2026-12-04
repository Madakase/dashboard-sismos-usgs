# 🌎 Dashboard de Monitoreo Sísmico Global

Dashboard interactivo para la visualización y análisis de registros sísmicos a nivel global, desarrollado con **React, TypeScript y Material UI**. El proyecto permite explorar información de terremotos mediante indicadores estadísticos, gráficos y tablas dinámicas, facilitando la interpretación de los datos.

🔗 **[Ver aplicación publicada](https://madakase.github.io/dashboard-sismos-usgs/)**

## 📌 Descripción del proyecto

Este proyecto consiste en una aplicación web que permite consultar y analizar registros de actividad sísmica recopilados por el Servicio Geológico de los Estados Unidos (USGS).

La información se presenta mediante un dashboard que integra indicadores clave, visualizaciones estadísticas y una tabla detallada de registros. Además, incorpora filtros interactivos para explorar los eventos según su magnitud, fecha y estado de revisión.

**Período de datos:** 19 de octubre al 18 de noviembre.

> Nota: El dashboard trabaja con un conjunto de datos correspondiente al período indicado. No representa un sistema de monitoreo sísmico en tiempo real.

## ✨ Funcionalidades

- **Indicadores estadísticos (KPI):** visualización del total de sismos, magnitud promedio, magnitud máxima y profundidad promedio.
- **Gráficos interactivos:** representación de la actividad sísmica por día, distribución de magnitudes, regiones con mayor actividad y registros por red sísmica.
- **Filtros dinámicos:** búsqueda de registros mediante rangos de magnitud, fechas y estado de revisión.
- **Tabla de registros:** consulta detallada de los eventos sísmicos, incluyendo fecha, ubicación, magnitud, profundidad, escala, red y estado.
- **Paginación:** navegación entre los registros para facilitar la consulta de grandes cantidades de información.
- **Diseño adaptable:** interfaz responsive para dispositivos móviles y escritorio.

## 🛠️ Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| React | Desarrollo de interfaces mediante componentes. |
| TypeScript | Tipado estático y organización del código. |
| Vite | Herramienta de desarrollo y construcción. |
| Material UI | Componentes y diseño de la interfaz. |
| Firebase Realtime Database | Almacenamiento y consulta de los registros sísmicos. |
| Git y GitHub | Control de versiones y gestión del repositorio. |
| GitHub Pages | Despliegue de la aplicación. |

## 📊 Fuente de datos

Los registros sísmicos utilizados en el proyecto tienen como fuente el **United States Geological Survey (USGS)**, organismo encargado de recopilar y proporcionar información sobre eventos sísmicos a nivel mundial.

- **Fuente:** [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/earthquakes/)
- **Período analizado:** 19/10 – 18/11.
- **Información utilizada:** fecha y hora, ubicación, magnitud, profundidad, tipo de magnitud, red sísmica y estado del registro.

Los datos se almacenan en Firebase Realtime Database para su posterior consulta desde la aplicación.

## 🚀 Instalación y ejecución local

### Requisitos previos

- Node.js
- npm
- Git

### 1. Clonar el repositorio

```bash
git clone https://github.com/Madakase/dashboard-sismos-usgs.git
```

### 2. Ingresar al directorio

```bash
cd dashboard-sismos-usgs
```

### 3. Instalar dependencias

```bash
npm install
```

### 4. Configurar Firebase

Configurar las credenciales y la conexión a Firebase Realtime Database mediante las variables de entorno requeridas por el proyecto.

### 5. Ejecutar en modo desarrollo

```bash
npm run dev
```

Vite proporcionará una dirección local para acceder a la aplicación desde el navegador.

## 📁 Estructura del proyecto

```text
src/
├── components/
│   ├── Header.tsx
│   ├── FilterBar.tsx
│   ├── KpiSection.tsx
│   ├── ChartsSection.tsx
│   ├── DataTable.tsx
│   ├── Bubble.tsx
│   └── Pagination.tsx
│
├── hooks/
│   └── useFetchData.ts
│
├── services/
│   └── sismosService.ts
│
├── utils/
│   └── calculos.ts
│
├── types/
│   └── types.ts
│
├── firebase/
│   └── firebase.ts
│
└── App.tsx
```

*La estructura presentada es una referencia basada en los módulos principales del proyecto.*

## 🌐 Despliegue

La aplicación está publicada mediante GitHub Pages y puede consultarse en el siguiente enlace:

**[Dashboard de Monitoreo Sísmico Global](https://madakase.github.io/dashboard-sismos-usgs/)**

---

Desarrollado como proyecto académico para aplicar conocimientos de desarrollo frontend, visualización de datos y consumo de servicios externos.
