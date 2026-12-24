# 📊 Proyecto: Dashboard Inmobiliario - Valle de Aburrá (2023-2026)
🔗 **Ver dashboard interactivo en vivo:** https://techapy-cs.github.io/dashboard-inmobiliario-valle-aburra/
## Curso Avanzado de Análisis de Datos e Inteligencia de Negocios

Este repositorio contiene el desarrollo completo de un tablero de control interactivo en Power BI para el análisis del mercado inmobiliario en el Valle de Aburrá. El objetivo principal es transformar datos brutos de transacciones en insights estratégicos para optimizar la toma de decisiones comerciales, la gestión de inventario y las estrategias de marketing.

---

## 📅 Estructura de Datos del Proyecto

El análisis se fundamenta en una base de datos principal de **4,000 registros de transacciones** distribuidos en los diferentes municipios de la subregión del Valle de Aburrá, consolidados en los siguientes componentes clave:

### 1. Resumen de Indicadores Clave (KPIs)
* **Total Transacciones:** 4,000 registros analizados.
* **Precio Promedio:** $311.7M COP por propiedad.
* **Días en Mercado (Atípicos):** 104.66 días promedio para propiedades de baja rotación (identificadas mediante el método IQR).

### 2. Segmentación de Mercado por Precios
* **Económico (< $150M):** 1,528 propiedades (38.20% del mercado) - Rotación Media-alta.
* **Zona Estrella ($150M – $400M):** 1,173 propiedades (29.33% del mercado) - Rotación Alta.
* **Premium (> $400M):** 884 propiedades (22.10% del mercado) - Rotación Baja.

### 3. Comportamiento Geográfico (Zonas de Enfoque)
* **Envigado / Medellín (Poblado):** Clasificados como segmento *Premium*. Precios muy altos, rotación baja a media (Días estimados: 65 - 90 días).
* **Sabaneta:** Clasificado como *Alta Rotación*. Precios medios y excelente dinamismo (Días estimados: 28 días).
* *** * *Nota de conciliación:* Los tres segmentos suman **3,585 propiedades (89.63%)**. El segmento **Zona Estrella** aplica un doble criterio (precio entre $150M y $400M **y** área entre 50 y 100 m²), por lo que las **415 propiedades restantes (10.37%)** quedan fuera de esa intersección (por área fuera de rango u otras condiciones en la base).
---

## 🛠️ Paso a Paso del Desarrollo en Power BI

### Paso 1: Conexión y Limpieza de Datos (Power Query)
1. Importación del archivo origen `Datos_Dashboard_InmobiliariaVA.xlsx`.
2. Verificación de tipos de datos: Configuración de la columna `Precio` como moneda y `Area` como número entero.
3. Creación de una columna condicional para clasificar la `Rotación` de los inmuebles con base en los días en el mercado.

### Paso 2: Modelado de Datos y Fórmulas DAX Dinámicas
Para garantizar que el tablero sea 100% interactivo al filtrar por municipio, se desarrollaron las siguientes medidas avanzadas:

* **Transacciones Dinámicas:**
```dax
  Transacciones Dinamicas = COUNTROWS('Dashboard_Inmobiliario_Valle de Aburrá 2023-2026')

Propiedades Segmento Estrella = 
  CALCULATE(
      COUNTROWS('Dashboard_Inmobiliario_Valle de Aburrá 2023-2026'), 
      'Dashboard_Inmobiliario_Valle de Aburrá 2023-2026'[Precio] >= 150000000 && 
      'Dashboard_Inmobiliario_Valle de Aburrá 2023-2026'[Precio] <= 400000000 && 
      'Dashboard_Inmobiliario_Valle de Aburrá 2023-2026'[Area] >= 50 && 
      'Dashboard_Inmobiliario_Valle de Aburrá 2023-2026'[Area] <= 100
  )

Dias Promedio Atipicos = 
  CALCULATE(
      AVERAGE('Dashboard_Inmobiliario_Valle de Aburrá 2023-2026'[Dias_Mercado]), 
      'Dashboard_Inmobiliario_Valle de Aburrá 2023-2026'[Rotacion] = "Atípica"
  )
