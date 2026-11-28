# Data Visualization

Published: yes
Medium: [https://medium.com/@kyle-t-jones/the-purpose-of-data-visualization-in-business-analytics-8c9992df73eb](https://medium.com/@kyle-t-jones/the-purpose-of-data-visualization-in-business-analytics-8c9992df73eb)


This project demonstrates various data visualization techniques using matplotlib, seaborn, and other libraries.

## Business context

Data visualization is a form of reasoning. It is how we surface patterns and gaps, how we test hypotheses, how we communicate arguments, and how we make decisions.

> Code is available on > [github](https://github.com/kylejones200/medium/tree/main/article-2025-05-12-data-visualization)

A good visual clarifies something essential. A bad viz distorts or conceals. Every visual carries assumptions. The decision to use a bar chart over a line chart, the scale of the y-axis, the ordering of categories, the use of red to mark one data point instead of another --- these are all choices that shape how someone interprets your message.

## Files

- `data_visualization.py`: the article's examples (seaborn line chart, Plotly, Altair, Streamlit dashboard) on synthetic monthly sales data.
- `2025-05-15 data visualization with real simple stats.ipynb` and its `.py` export: descriptive statistics and distribution plots with `real-simple-stats`.
- `article.mplstyle`: the shared matplotlib style the scripts load.

## How to run

```bash
uv sync
uv run python data_visualization.py
```

The Streamlit section runs as a dashboard with `uv run streamlit run data_visualization.py`.

## Caveats

- By default, generates synthetic sales data.

## Disclaimer

Educational/demo code only. Not financial, safety, or engineering advice. Use at your own risk. Verify results independently before any production or operational use.

## License

MIT — see [LICENSE](LICENSE).