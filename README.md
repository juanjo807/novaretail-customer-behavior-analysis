# 🛒 NovaRetail+: ¿qué comportamientos se asocian con el ingreso por cliente?

Análisis exploratorio de **15,000 clientes** de un comercio electrónico en Latinoamérica, con Python.

### 📓 [Ver el análisis completo](https://github.com/juanjo807/novaretail-customer-behavior-analysis/blob/main/S8%20Student%20Version-Project-NovaRetail.ipynb)

¿No carga? [Ábrelo en nbviewer](https://nbviewer.org/github/juanjo807/novaretail-customer-behavior-analysis/blob/main/S8%20Student%20Version-Project-NovaRetail.ipynb)

## 🎯 Pregunta de negocio

¿Qué factores del comportamiento del cliente están más asociados con el ingreso anual que genera?

## 💡 Respuesta corta

Las **compras mensuales** son el factor más asociado al ingreso anual (r = 0.97). Esta cifra debe tomarse con cautela, porque el ingreso podría calcularse en parte a partir de las compras.

| Relación | Pearson | Spearman |
|---|---|---|
| Compras al mes – ingreso anual | 0.97 | 0.97 |
| Gasto en publicidad – visitas al mes | 0.58 | 0.56 |
| Visitas al mes – ingreso anual | 0.34 | 0.32 |
| Gasto en publicidad – ingreso anual | 0.20 | 0.18 |

## 📌 Recomendaciones

- Segmentar a los clientes por nivel de compra y probar acciones de recurrencia.
- Evaluar la publicidad con pruebas A/B que midan compras e ingresos, no solo visitas.
- Confirmar cómo se calcula el ingreso anual antes de construir modelos.

> Es un análisis correlacional: las asociaciones no demuestran causalidad.

## 📊 Visualizaciones

![Heatmap de correlación](images/heatmap.png)

![Scatterplots de pares clave](images/scatterplots.png)

## 🛠️ Habilidades aplicadas

- **Herramientas:** Python, pandas, NumPy, seaborn, Matplotlib, SciPy y Jupyter.
- **Análisis:** exploración y preparación de datos, Pearson, Spearman, punto-biserial y V de Cramér.
- **Negocio:** interpretación de resultados, limitaciones y próximos pasos.

## 📁 Estructura

- `novaretail_comportamiento_clientes.ipynb`: análisis completo
- `images/`: gráficos
- `requirements.txt`: dependencias

El dataset no se incluye, pero el notebook conserva las tablas y gráficos para consultarlos sin ejecutar nada.

---

Proyecto del bootcamp de Data Analytics de TripleTen · [@juanjo807](https://github.com/juanjo807)
