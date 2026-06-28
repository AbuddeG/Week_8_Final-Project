# Week 8 Final Project – Global Health Inequality Analysis

## 📊 Project Overview

This is the final project for MSDS670 - Data Visualization. The project analyzes global health inequality using World Bank data (2019-2023) to understand how life expectancy varies across continents and how the COVID-19 pandemic affected different regions.

## 🎯 Research Question

**How has life expectancy varied across continents from 2019 to 2023, and what patterns emerge regarding the impact of COVID-19 on global health inequality?**

## 📈 Visualizations

Six visualizations were created using Python's matplotlib (stateless interface):

| # | Visualization | Description |
|---|---------------|-------------|
| 1 | **Bar Plot** | Average life expectancy by continent (2023) - horizontal, sorted |
| 2 | **Line Plot** | Life expectancy trends for five representative countries (1990-2023) |
| 3 | **Scatter Plot** | GDP per capita vs. life expectancy correlation |
| 4 | **Choropleth Map** | Geographic distribution of life expectancy (2023) |
| 5 | **Network Graph** | Countries with similar life expectancy trends |
| 6 | **Heatmap** | Life expectancy by continent over time (2019-2023) |

## 🛠️ Technologies

- **Python 3.8+**
- **matplotlib** (stateless interface)
- **seaborn**
- **geopandas**
- **networkx**
- **pandas_datareader**

## 📁 Repository Structure

```
Week-8-Final-Project/
├── final_visualizations.py        # Complete visualization code
├── generate_report.py              # Generate PDF paper
├── bar_plot.png                    # Bar plot
├── line_plot.png                   # Line plot
├── scatter_plot.png                # Scatter plot
├── choropleth_map.png              # Choropleth map
├── network_graph.png               # Network graph
├── heatmap.png                     # Heatmap
├── Final_Project_Paper.pdf         # Written paper
├── video_script.txt                # Video script
└── README.md
```

## 🚀 Usage

```bash
# Install dependencies
pip install pandas matplotlib seaborn geopandas networkx pandas_datareader

# Run visualization code
python final_visualizations.py

# Generate paper PDF
python report.py
```

## 📊 Key Findings

1. **Persistent Health Gap**: Africa lags behind Europe by ~15 years in life expectancy
2. **COVID-19 Uneven Impact**: The Americas suffered the sharpest decline (74.2 → 71.9)
3. **Progress is Possible**: Most continents recovered, but pace varies dramatically

## 🎥 Video

to be submitted to Lec.

## 📄 License

MIT License

---

**Author**: Abudde
**Course**: MSDS670 - Data Visualization
**Date**: 28/06/2026
