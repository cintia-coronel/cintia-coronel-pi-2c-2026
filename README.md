# Performance Digital aplicada al e-commerce | Meklab 3D

**Ciencia de Datos para la toma de decisiones comerciales y publicitarias**

Proyecto integrador final de la Tecnicatura Superior en Ciencia de Datos e Inteligencia Artificial — IFTS N.º 24, 2026.

## 1. Descripción del proyecto

Meklab 3D es un e-commerce ficticio especializado en la comercialización de impresoras 3D, insumos y repuestos, que opera bajo un modelo de negocio B2B y B2C.

El proyecto se desarrolla desde la perspectiva de DAGRADA, una consultora ficticia especializada en marketing digital y análisis de datos.

La problemática abordada consiste en la dificultad que presentan las PyMEs para aprovechar la información generada por sus tiendas online, plataformas publicitarias y herramientas de analítica web.

Como solución, se desarrolló un sistema de análisis que combina técnicas de procesamiento de datos, análisis descriptivo, minería de datos no supervisada y visualización interactiva.

## 2. Objetivos

- Integrar y analizar información comercial, publicitaria y de navegación.
- Identificar oportunidades de optimización de campañas digitales.
- Explorar asociaciones entre categorías de productos mediante Apriori.
- Segmentar clientes según su comportamiento transaccional mediante K-Means.
- Analizar la relación entre el tráfico pago y la disponibilidad de stock.
- Comunicar los resultados mediante un tablero interactivo orientado a la toma de decisiones.

## 3. Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Python | Desarrollo de los procesos analíticos |
| Random | Generación de datos pseudoaleatorios |
| Pandas | Limpieza, transformación e integración de datos |
| NumPy | Procesamiento numérico |
| mlxtend | Algoritmo Apriori y reglas de asociación |
| scikit-learn | K-Means, escalado y evaluación de clústeres |
| Google Colab | Entorno de desarrollo |
| Data Studio (Looker Studio) | Visualización y construcción del MVP |
| Google Sheets y CSV | Almacenamiento y conexión de datos |
| Notion | Planificación y gestión del proyecto |

## 4. Fuentes de datos

El proyecto utiliza un catálogo comercial de referencia obtenido mediante web scraping de un e-commerce especializado en impresión 3D y conjuntos de datos sintéticos que representan las estructuras de las siguientes plataformas:

- WooCommerce.
- Google Ads.
- Meta Ads.
- Google Analytics 4 (GA4).

Los datos comerciales fueron generados mediante simulación probabilística basada en reglas de negocio, utilizando una semilla pseudoaleatoria fija para favorecer la reproducibilidad.

### Dimensiones del escenario simulado

| Indicador | Valor |
|---|---:|
| Productos del catálogo | 65 |
| Clientes generados | 600 |
| Pedidos generados | 900 |
| Pedidos completados | 816 |
| Clientes compradores | 404 |
| Categorías analíticas | 5 |
| Período analizado | Enero – agosto de 2026 |

## 5. Arquitectura y flujo de trabajo

```mermaid
flowchart TD
    A[Catálogo comercial de referencia] --> B[Generación de datos sintéticos]
    B --> C[ETL y validación de datos]
    C --> D[Análisis descriptivo y publicitario]
    C --> E[Apriori]
    C --> F[K-Means]
    D --> G[Exportación de resultados]
    E --> G
    F --> G
    G --> H[Dashboard interactivo]
    H --> I[Recomendaciones comerciales y publicitarias]
```

## 6. Etapas de desarrollo

El proyecto se organizó mediante una metodología ágil adaptada, combinando prácticas de Scrum y Kanban.

### Sprint 1 — Generación y preparación de datos

- Adaptación del catálogo comercial de referencia.
- Generación de clientes, pedidos y detalles de pedidos.
- Simulación de datos publicitarios y de navegación.
- Validación de identificadores únicos e integridad referencial.
- Preparación de los conjuntos de datos.

### Sprint 2 — Análisis exploratorio y reglas de asociación

- Análisis descriptivo de ventas y rendimiento publicitario.
- Evaluación de términos de búsqueda.
- Análisis de inversión y compras atribuidas por categoría.
- Evaluación del tráfico pago según disponibilidad de stock.
- Implementación de Apriori.
- Evaluación de soporte, confianza y lift.

### Sprint 3 — Segmentación de clientes

- Construcción de variables transaccionales.
- Estandarización de variables.
- Evaluación de diferentes cantidades de clústeres.
- Implementación de K-Means.
- Caracterización comercial de los segmentos.
- Análisis de la composición de la facturación por segmento.

### Etapa de cierre — Construcción del MVP

- Exportación de resultados.
- Conexión de fuentes de datos.
- Construcción de indicadores, gráficos y tablas.
- Incorporación de filtros y controles interactivos.
- Documentación y comunicación de resultados.

## 7. Evaluación de hipótesis

| Hipótesis | Resultado principal | Evaluación |
|---|---|---|
| H1 — Cobertura de términos de búsqueda | El 10,69 % de los clics corresponde a búsquedas de alta intención sin cobertura específica. | No confirmada |
| H2 — Distribución de inversión publicitaria | Ninguna categoría cumple simultáneamente las condiciones de inversión y compras atribuidas establecidas. | No confirmada |
| H3 — Venta cruzada | Se identificaron 52 reglas exploratorias, pero ninguna cumplió simultáneamente los umbrales originales. | No confirmada |
| H4 — Tráfico pago y stock | El 37,11 % de las sesiones pagas está asociado a productos con stock crítico. | Respaldo exploratorio |
| H5 — Segmentación de clientes | Se identificaron cinco segmentos transaccionales, sin posibilidad de incorporar navegación individual. | Respaldo parcial |

### Análisis de reglas de asociación

Se implementó Apriori para identificar patrones de compra conjunta y explorar oportunidades de venta cruzada.

Como análisis complementario, se incorporaron controles interactivos en el MVP para evaluar la sensibilidad de las reglas frente a diferentes umbrales de soporte, confianza y lift.

Con criterios alternativos se identificó la siguiente regla candidata:

**Resinas → Impresoras**

| Métrica | Resultado |
|---|---:|
| Soporte | 5,64 % |
| Confianza | 31,29 % |
| Lift | 1,47 |

Este resultado constituye una oportunidad exploratoria y no modifica la evaluación de la hipótesis original.

### Segmentación de clientes

Se aplicó K-Means sobre 404 clientes compradores, considerando las siguientes variables:

- Gasto acumulado.
- Frecuencia de compra.
- Ticket promedio.
- Diversidad de categorías adquiridas.

Se seleccionó una configuración de cinco clústeres, con un coeficiente de silueta aproximado de 0,381.

| Segmento | Perfil comercial | Clientes |
|---|---|---:|
| 0 | Alto ticket | 83 |
| 1 | Bajo gasto | 85 |
| 2 | Recurrentes de insumos | 113 |
| 3 | Ocasionales | 58 |
| 4 | Recurrentes de alto valor | 65 |
| **Total** | | **404** |

Los perfiles obtenidos permiten plantear estrategias diferenciadas de fidelización, reactivación, reposición de insumos y venta complementaria.

## 8. Producto mínimo viable (MVP)

El entregable principal del proyecto consiste en un tablero interactivo desarrollado en Data Studio, denominado **Reporte de Performance Digital — Meklab 3D**.

El tablero se organiza en seis dimensiones analíticas:

1. Performance comercial.
2. Rendimiento publicitario.
3. Oportunidades publicitarias.
4. Comportamiento web y disponibilidad de stock.
5. Venta cruzada.
6. Segmentación de clientes.

Incluye indicadores clave de rendimiento, gráficos, tablas, filtros y controles interactivos que permiten explorar los resultados desde una perspectiva comercial y publicitaria.

**Acceso al dashboard:** [Ver Reporte de Performance Digital]((https://datastudio.google.com/reporting/f0b01586-0e7f-48e0-8dc4-3f4de67cb6ab))

## 9. Reproducibilidad

Los procesos de generación, preparación y análisis de datos se desarrollaron mediante cuadernos de Google Colab.

Para reproducir el proyecto:

1. Clonar o descargar el repositorio.
2. Abrir los cuadernos en Google Colab.
3. Configurar las rutas de acceso a los conjuntos de datos.
4. Verificar la disponibilidad de las bibliotecas utilizadas.
5. Ejecutar los cuadernos siguiendo el orden de los sprints.
6. Utilizar los archivos CSV resultantes como fuentes del tablero.

La generación de los datos comerciales utiliza la semilla `SEED = 20261116`.

## 10. Limitaciones

- Los datos comerciales, publicitarios y de navegación son sintéticos y no representan comportamientos de consumidores reales.
- Las fuentes fueron simuladas de manera independiente, por lo que no es posible establecer una atribución individual entre publicidad y ventas.
- Los datos de GA4 no incluyen un identificador común con la base de clientes.
- La información de stock corresponde a una fotografía del catálogo y no a un historial de inventario.
- Los patrones identificados están condicionados por las probabilidades y reglas definidas durante la simulación.
- Las recomendaciones comerciales no fueron implementadas ni evaluadas en un entorno real.

## 11. Futuras líneas de desarrollo

- Integración con fuentes de datos reales mediante APIs.
- Automatización de los procesos de extracción, transformación y carga.
- Incorporación de identificadores comunes entre navegación y transacciones.
- Monitoreo histórico de inventario.
- Validación de estrategias de venta cruzada y fidelización.
- Evaluación del impacto comercial y publicitario de las recomendaciones.

## 12. Conclusiones

El proyecto demuestra la aplicabilidad de técnicas de Ciencia de Datos para abordar problemáticas comerciales y publicitarias en un contexto de e-commerce.

La combinación de análisis descriptivo, reglas de asociación, segmentación de clientes y visualización interactiva permitió transformar conjuntos de datos dispersos en información organizada y orientada a la toma de decisiones.

El MVP constituye una primera versión de una solución analítica que puede evolucionar hacia un sistema integrado con fuentes de información reales.

## 13. Autora

**Cintia Coronel**

Tecnicatura Superior en Ciencia de Datos e Inteligencia Artificial.

Instituto de Formación Técnica Superior Nº 24 — 2026.

Áreas de interés: Ciencia de Datos, Marketing Digital, Paid Media, Business Intelligence y e-commerce.

---

Proyecto desarrollado con fines académicos.
