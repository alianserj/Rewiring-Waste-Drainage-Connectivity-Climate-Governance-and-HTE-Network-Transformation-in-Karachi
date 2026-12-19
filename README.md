# Rewiring Waste–Drainage Connectivity in Karachi

This project examines how solid-waste management, urban drainage, climate risk, and governance interact in Karachi, Pakistan. It uses a Human–Technical–Environmental (HTE) perspective to describe the actors, infrastructure, and environmental processes that shape the city's waste–drainage system, then explores how coordination and institutional changes could alter those connections.

## Project files

- [`HTE_Project-ENV462.pdf`](HTE_Project-ENV462.pdf) — the project report, including its background, HTE analysis, proposed Drain–Waste Handshake intervention, and references.
- [`HTE_network_khi.ipynb`](HTE_network_khi.ipynb) — the qualitative HTE network analysis: baseline and intervention networks, centrality comparisons, interaction matrices, and illustrative trends.
- [`MESSAGEix_Phase_1_Landfill_and_Carbon_Tax.ipynb`](MESSAGEix_Phase_1_Landfill_and_Carbon_Tax.ipynb) — compares open dumping with sanitary landfilling under a methane-emissions tax.
- [`MESSAGEix_Phase_2_Flood_Risk_and_HTE.ipynb`](MESSAGEix_Phase_2_Flood_Risk_and_HTE.ipynb) — extends the waste model to include flood-risk costs and an HTE intervention scenario.
- [`MESSAGEix_Phase_3_Manual_Dumping_vs_Handshake.ipynb`](MESSAGEix_Phase_3_Manual_Dumping_vs_Handshake.ipynb) — compares the manual-dumping regime with the proposed Drain–Waste Handshake using a flood-risk penalty.

The MESSAGEix notebooks correspond to the report's three modeling phases. They use stylized, assumed inputs to demonstrate scenario mechanisms; they are not calibrated forecasts, spatial simulations of specific garbage locations, or validated estimates of avoided flood damages. The HTE network notebook is a separate qualitative and illustrative analysis.

## Run the notebook

Use Python 3 with Jupyter installed. From a terminal, install the notebook's Python dependencies:

```bash
python -m pip install jupyter matplotlib networkx numpy pandas seaborn
```

Then start Jupyter in this repository and open `HTE_network_khi.ipynb`. Run the cells in order; the notebook builds its network inputs in code and displays its charts inline. It writes `centrality_table.csv` and `hte_matrix_cropped.png` to the current working directory.

The three scenario notebooks additionally require `message_ix` and `ixmp`, plus a configured MESSAGEix platform/backend and solver. Those requirements depend on the local MESSAGEix installation; the notebooks' assumed parameters and scenario definitions are documented in their code.

## Authors

The report lists **Amina Batool** and **Ali Anser Jaffri** as its authors. Background sources and the project's bibliography are included in the report.

## Credits

Co-author credit: **Amina Batool**, co-author of this project and its report.
