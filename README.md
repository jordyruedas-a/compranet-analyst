# 🇲🇽 Mexican Public Procurement Analytics (Compranet Historical Dataset)

**Author:** Jordan Emanuel Ruedas Vázquez  
**Project Type:** Data Science / Business Intelligence Portfolio  
**Core Technologies:** Python (Pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook, Microsoft Power BI (for visualization)  
**Dataset:** Mexican Government Open Data (Compranet Historical System 2010–2022)  
**File Size:** ~907 MB (CSV)  

---


<!-- demo -->
## Así se ve

Tablero ejecutivo de contratos públicos (`output_html/dashboard.html`): gasto total, número de contratos, monto promedio, principal proveedor y gráficas por procedimiento, proveedor y año.

<img src="docs/media/01-dashboard.png" alt="Tablero de Compranet con KPIs y gráficas">

Los KPIs que alimentan el tablero también se resumen en una sola imagen:

<img src="graficos_kpis.png" alt="Gráficos de KPIs" width="720">
<!-- /demo -->

## 📋 Executive Summary

This project demonstrates a complete end-to-end data analysis workflow using real-world Mexican government procurement data from the **Compranet** historical system (2010–2022). 

The primary objective was to transform a massive, raw CSV dataset (over 900 MB) into clean, structured data and actionable business insights. By leveraging Python for data wrangling and exploratory analysis, I extracted Key Performance Indicators (KPIs) that reveal spending patterns, top suppliers, and seasonal trends in public contracting. 

The final output includes a clean dataset ready for analysis and a pre-calculated metrics file designed to feed directly into a **Microsoft Power BI** dashboard for executive visualization.

---

## 🎯 Business Problem & Data Context

Public contracting data is often fragmented and difficult to analyze due to its size, inconsistent formatting, and lack of real-time integration. This project addresses the need for transparency and efficiency in analyzing public spending.

**Key challenges addressed:**
- Cleaning and standardizing supplier names to avoid duplicates.
- Converting string-based monetary values into numerical floats for aggregation.
- Parsing non-standard date formats to enable time-series analysis.
- Filtering and grouping data to identify top spenders and procedural trends.

---

## 🛠️ Technical Process & Methodology

### 1. Data Ingestion & Optimization (Python / Pandas)
- Loaded a ~907 MB CSV file using `pd.read_csv` with memory optimization (`usecols` to load only relevant columns).
- Parsed date columns (`fecha_inicio`, `fecha_fin`) into `datetime` objects for time-based analysis.
- Handled mixed data types and missing values through targeted imputation and filtering.

### 2. Data Cleaning & Feature Engineering
- **Text Normalization:** Converted supplier names and contracting entities to uppercase and stripped whitespace to ensure accurate aggregation (`groupby`).
- **Currency Filtering:** Isolated contracts denominated in Mexican Pesos (`MXN`) to ensure monetary consistency.
- **Temporal Features:** Engineered new columns for `Year` and `Month` extracted from the start date to analyze seasonality and annual trends.

### 3. Key Performance Indicators (KPIs) Extraction
Using `pandas` `groupby` and `agg` functions, the following core metrics were calculated and exported:
- **Annual Total Spending:** Sum of contract amounts aggregated by fiscal year.
- **Annual Contract Count:** Volume of public procurement events per year.
- **Average Contract Amount:** Mean value of contracts per year (to gauge inflation or budget shifts).
- **Top 10 Suppliers:** The highest-earning vendors by total contract value.
- **Monthly Spending Trends:** Identification of peak spending months (e.g., end-of-year budget execution).

### 4. Data Visualization (Matplotlib / Seaborn)
Four core visualizations were generated to communicate findings:
1.  Evolution of Annual Public Spending (Line Chart).
2.  Top 10 Suppliers by Total Contract Value (Bar Chart).
3.  Average Contract Value per Year (Bar Chart).
4.  Number of Contracts per Year (Bar Chart).

---

## 📊 Power BI Dashboard Integration *(Placeholder)*

The final step of this project is the creation of an interactive dashboard in **Microsoft Power BI**. 

This dashboard utilizes the `compranet_limpio.csv` for granular filtering and the `kpis_compranet.csv` for high-level executive summaries. 


---

## 📁 Repository Structure

```
/ (Root)
├── analisis_compranet.ipynb # Full Python analysis code (Jupyter Notebook)
├── kpis_compranet.csv # Pre-calculated aggregated KPIs ready for Power BI
├── graficos_kpis.png # Generated static visualizations from Python
├── README.md # Project documentation
└── output_graficas/ # (Optional folder if you save individual chart PNGs)
```



---

## 🚀 How to Run This Project

1.  **Clone the repository** to your local machine.
2.  Ensure you have the required Python libraries installed:
    ```bash
    pip install pandas numpy matplotlib seaborn

    Open Analisis_Compranet.ipynb in Jupyter Notebook or VS Code.

    Execute all cells (Kernel -> Restart & Run All).

    The script will generate compranet_limpio.csv, kpis_compranet.csv, and graficos_kpis.png in the project folder.

📈 Key Findings & Insights

    Budget Execution Trends: Significant spikes in public spending are observed in the final months of the fiscal year, indicating accelerated budget execution.

    Market Concentration: The top 10 suppliers account for a significant percentage of total contract value, suggesting a concentration of public procurement among a few key vendors.

    Procurement Methods: Adjudicaciones directas (direct awards) represent a large portion of the contract count, highlighting the dominance of simplified bidding procedures.

📬 Contact & Portfolio

Author: Jordan Emanuel Ruedas Vázquez
LinkedIn: [https://github.com/jordyruedas-a]

GitHub: [https://github.com/jordyruedas-a/compranet-analyst]

This project was developed as part of a Data Science and Business Intelligence portfolio to demonstrate proficiency in Python, data cleaning, and analytical thinking using open government data.



---

<!-- instalador -->
## Instalación en una PC nueva (sin Claude ni nada previo)

1. Descarga el repositorio (`Code` → `Download ZIP`, descomprime) o clónalo con `git clone`.
2. Haz doble clic en **`Instalar.bat`**.
3. Espera a que termine: prepara el entorno (Python/Node y librerías si hacen falta) y deja el proyecto listo para usarse.

Si algo falla, el instalador copia solo un **diagnóstico** al portapapeles (versión, sistema y registro de la instalación, sin datos personales). Pégalo en el chat para que te ayuden. El registro completo queda en `instalacion.log`.

Requisitos: Windows 10/11 con internet. Todo lo demás lo instala el propio `Instalar.bat` (usa `winget`).

<!-- readme-completo -->

## Requisitos

- Windows 10 u 11 con conexión a internet (para la primera instalación).
- Python 3.10+ (el instalador lo pone si falta) y las librerías del proyecto en un entorno virtual `.venv`.

## Uso

Ejecuta `Iniciar.bat` y abre `analisis_compranet.ipynb`. El tablero está en `compranet-insight.pbix` (Power BI Desktop).

## Cómo funciona (diagrama)

```mermaid
flowchart LR
  A[(CSV historico Compranet)] --> B[Optimizacion de memoria pandas]
  B --> C[KPIs]
  C --> D[graficos_kpis.png / kpis_compranet.csv]
  C --> E[Tablero Power BI]
```

## Estructura del repositorio

```text
├── output_html/
│   └── dashboard.html
├── .gitignore
├── analisis_compranet.ipynb
├── compranet-insight.pbix
├── graficos_kpis.png
├── Iniciar.bat
├── Instalar.bat
├── kpis_compranet.csv
├── LICENSE
└── README.md
```

## Pruebas

Ejecutar el cuaderno completo; revisar que `kpis_compranet.csv` se regenere.

## Solución de problemas

- Si `Instalar.bat` falla, pega en el chat el diagnóstico que quedó en el portapapeles (o abre `instalacion.log`).
- Vuelve a ejecutar `Instalar.bat`: es seguro repetirlo, no duplica nada.
- El conjunto de datos original no se incluye por tamaño: descárgalo del portal de Compranet.

## Diagnóstico

El instalador guarda un registro en `instalacion.log` (versión de Windows, pasos y errores) y, si algo falla, lo copia al portapapeles listo para pegar. No incluye contraseñas ni datos personales.

## Licencia

MIT, ver [`LICENSE`](LICENSE).
