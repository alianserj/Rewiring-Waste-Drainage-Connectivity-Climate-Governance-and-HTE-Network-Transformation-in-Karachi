# Rewiring Waste–Drainage Connectivity in Karachi

This project examines how solid-waste management, urban drainage, climate risk, and governance interact in Karachi, Pakistan. It uses a Human–Technical–Environmental (HTE) perspective to describe the actors, infrastructure, and environmental processes that shape the city's waste–drainage system, then explores how coordination and institutional changes could alter those connections.

## Project files

- [`HTE_Project-ENV462.pdf`](HTE_Project-ENV462.pdf) — the project report, including its background, HTE analysis, proposed Drain–Waste Handshake intervention, and references.
- [`HTE_network_khi.ipynb`](HTE_network_khi.ipynb) — an exploratory Jupyter notebook for constructing and visualizing baseline and intervention networks, comparing network centrality measures, and illustrating selected system relationships and scenarios.

The notebook is supplementary to the report. It contains exploratory and illustrative analyses; its hand-entered trend and scenario values are not a calibrated forecast or a substitute for documented empirical data. The project does not include a calibrated MESSAGEix implementation or validated estimates of avoided flood damages.

## Run the notebook

Use Python 3 with Jupyter installed. From a terminal, install the notebook's Python dependencies:

```bash
python -m pip install jupyter matplotlib networkx numpy pandas seaborn
```

Then start Jupyter in this repository, open `HTE_network_khi.ipynb`, and run the cells in order. The notebook builds its network inputs in code and displays its charts inline. One analysis cell also writes a `centrality_table.csv` file to the current working directory.

## Authors

The report lists **Amina Batool** and **Ali Anser Jaffri** as its authors. Background sources and the project's bibliography are included in the report.

## Credits

Co-author credit: **Amina Batool**, co-author of this project and its report.
