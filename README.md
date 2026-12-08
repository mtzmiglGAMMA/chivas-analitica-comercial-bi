# Analítica Comercial, Audiencias y Patrocinadores — Caso Estadio Akron (BI & Data Analytics)

**Autor:** Dr. Miguel Ángel García Martínez  
**Stack demostrado:** Python (VS Code) · R (Estadística) · SQL · Excel / Access · Business Intelligence (Dashboard interactivo + dataset listo para Power BI / Looker Studio)  
**Contacto:** `mtz.migl@gmail.com` · [ORCID](https://orcid.org/0000-0002-8472-7295) · Zapopan / Guadalajara, Jalisco, México

> **Dashboard Interactivo en Vivo (GitHub Pages):** https://mtzmiglgamma.github.io/chivas-analitica-comercial-bi/ 
> *(Una vez activado GitHub Pages, reemplaza esta línea por tu enlace: `https://<tu-usuario>.github.io/<nombre-del-repo>/`)*

---

## 1. Objetivo de Negocio

Este proyecto demuestra un flujo completo de **Analítica de Datos y Business Intelligence** orientado al negocio del fútbol profesional en el **Estadio Akron**: transformar datos operativos de estadio y métricas de plataformas digitales en **indicadores clave (KPIs), visualizaciones ejecutivas, modelos predictivos y recomendaciones accionables** para:

1. **Optimizar la ocupación e ingresos de estadio** (taquilla + alimentos/mercancía) detectando brechas por día, horario y categoría de rival.
2. **Maximizar el valor comercial de los patrocinadores** midiendo exposición mediática estimada (*Earned Media Value* — EMV) y retorno promedio por activación.
3. **Conectar la audiencia digital con la conversión comercial**, integrando métricas de Instagram, TikTok, YouTube y X/App-Web con el calendario de partidos locales.
4. **Proyectar escenarios comerciales** mediante un modelo estadístico interpretable de regresión lineal múltiple.

> **Nota de transparencia metodológica:** Este repositorio es un **caso de estudio técnico de portafolio** construido sobre el aforo público de referencia del Estadio Akron (~46,355 espectadores) y un escenario comercial/digital modelado de 4 torneos (34 partidos locales + 72 registros mensuales por plataforma digital). No contiene ni utiliza datos internos confidenciales de ninguna organización.

---

## 2. Arquitectura del Repositorio

```text
├── index.html                                    # Dashboard ejecutivo interactivo (HTML/JS/SVG, listo para GitHub Pages)
├── requirements.txt                              # Dependencias de Python
├── data/
│   ├── chivas_estadio_akron_comercial_2024_2026.csv   # Fuente 1: Operación comercial y asistencia (34 partidos)
│   ├── audiencia_plataformas_digitales.csv            # Fuente 2: Métricas digitales mensuales (4 plataformas × 18 meses)
│   ├── dataset_integrado_bi.csv                       # Tabla maestra integrada y lista para Power BI / Looker Studio
│   └── dashboard_data.json                            # Datos sincronizados para el tablero web
├── src/
│   ├── 01_etl_limpieza_integracion.py            # Auditoría de calidad, homologación temporal e ingeniería de KPIs (Python)
│   ├── 02_analisis_y_modelo_predictivo.py        # Segmentación de KPIs, regresión lineal y 3 escenarios comerciales (Python)
│   └── analisis_estadistico_R.R                  # Pruebas formales en R: t-test, ANOVA, regresión múltiple y correlación
└── sql/
    └── consultas_kpis_comerciales.sql            # 6 consultas SQL de negocio (GROUP BY, CASE WHEN, CTE, INNER JOIN)
```

---

## 3. Hallazgos y KPIs Principales (4 Torneos Analizados)

| Indicador Clave (KPI) | Resultado | Lectura de Negocio |
|---|---:|---|
| **Ocupación Promedio Estadio Akron** | **82.34%** | Sólida base de asistencia acumulada (**1,297,686 aficionados** en 34 partidos). |
| **Brecha Fin de Semana vs. Entre Semana** | **85.46% vs. 67.79%** | **-17.67 pts %** en partidos martes/miércoles: principal oportunidad de ingresos incrementales mediante precios dinámicos y paquetes familiares/universitarios. |
| **Ingreso Comercial Estadio (Modelado)** | **\$1,290.1M MXN** | Suma de taquilla y consumo en alimentos/mercancía; fuerte elasticidad ante categoría de rival y posición en tabla. |
| **Valor de Exposición Patrocinadores (EMV)** | **\$32.6M MXN** | Los Clásicos y partidos de Alta Demanda concentran el mayor EMV por activación, justificando inventario de patrocinio por niveles (*tiers*). |
| **Engagement Rate Digital Promedio** | **4.80%** | TikTok impulsa alcance/engagement de nuevas audiencias, mientras Instagram y X/App lideran clics directos hacia boletos y tienda oficial. |

---

## 4. Cómo Explorar o Ejecutar el Proyecto

### Opción A — Ver el Dashboard Interactivo sin instalar nada
Abre `index.html` directamente en cualquier navegador (o visita la URL de **GitHub Pages**). Incluye:
- Filtros dinámicos por **Torneo**, **Tipo de Jornada** y **Categoría de Rival**.
- Gráficas interactivas de ocupación, ingresos, plataformas digitales y tabla filtrable.
- **Simulador Predictivo Comercial** en tiempo real (regresión lineal ajustada dinámicamente sobre el histórico de partidos).

### Opción B — Conectar el dataset a Power BI o Looker Studio
Carga directamente el archivo `data/dataset_integrado_bi.csv` (tabla ya depurada, homologada y con KPIs calculados) en **Looker Studio** (vía Google Sheets/CSV) o **Power BI Desktop**.

### Opción C — Ejecutar los scripts en Visual Studio Code (Python / R)
```bash
pip install -r requirements.txt
python src/01_etl_limpieza_integracion.py
python src/02_analisis_y_modelo_predictivo.py
```
Para análisis estadístico formal en R:
```bash
Rscript src/analisis_estadistico_R.R
```
