# Rewiring Waste–Drainage Connectivity in Karachi

**A climate-governance and systems-modeling study of Karachi, Pakistan**

This project examines how municipal solid-waste management, drainage, urban flooding, and governance interact. It applies a Human–Technical–Environmental (HTE) systems lens to Karachi's waste–drainage network, proposes a coordinated “Drain–Waste Handshake” intervention, and uses small MESSAGEix models to illustrate selected policy trade-offs.

The project was prepared for **ENV-462: Climate Change Governance** at the Lahore University of Management Sciences (LUMS). It develops selected course themes into a Karachi case study; it is not a comprehensive assessment of every sector or topic in the course.

## At a glance

- **Place and system:** Karachi's solid-waste collection and disposal system, stormwater drains (including nalas), and associated flood-risk pathways.
- **Analytical lens:** HTE network mapping of human actors, technical infrastructure, environmental processes, and their connections.
- **Policy proposal:** Coordinate waste and drainage operations, improve monitoring and routing, and include informal waste pickers in formal planning.
- **Quantitative exploration:** Three small MESSAGEix scenario models comparing stylized waste-management and intervention choices.
- **Intended use:** Explain system relationships and demonstrate how scenario models can frame policy questions—not provide an operational forecast or investment appraisal.

## Questions and approach

The report asks how the existing waste–drainage network contributes to climate-related flood risk, how the proposed intervention could change the network, and how qualitative systems analysis can be connected to quantitative scenario modeling.

1. **Build the case from existing evidence.** The report synthesizes published research, policy documents, and project materials on Karachi's waste system, drainage, governance, and climate planning. The figures cited in the report are contextual estimates from those sources, not measurements collected by this project.
2. **Map the system using HTE.** Human elements include municipal and provincial agencies, contractors, residents, and informal waste pickers. Technical elements include collection fleets, transfer facilities, drains, and monitoring systems. Environmental elements include rainfall, waste accumulation, water levels, and flood extent.
3. **Compare network structures.** The HTE notebook builds directed baseline and intervention graphs and calculates degree and betweenness centrality. These are exploratory structural indicators; they do not prove causation or measure real-world flood reduction.
4. **Explore alternative futures.** The MESSAGEix notebooks represent selected waste-system choices and policy costs using simplified technologies, emissions, and risk proxies. Their assumed inputs demonstrate model mechanics; they are not calibrated from Karachi operating data.
5. **Connect analysis to governance.** The report discusses how coordination, monitoring, infrastructure, and institutional arrangements could address links between waste mismanagement and drainage risk.

## What the terms mean

- **HTE (Human–Technical–Environmental):** A way to represent interactions among people and institutions, infrastructure and technologies, and environmental processes. In this project it is used to structure a qualitative network of Karachi's waste–drainage system.
- **MESSAGEix:** An open-source framework for formulating and solving integrated-assessment and energy-system scenarios. The notebooks use small, custom waste-system examples built with MESSAGEix; they are **not** a full city-scale or national integrated-assessment model.
- **ixmp:** The data and scenario platform used by MESSAGEix. It stores model inputs, scenario versions, and results.
- **GAMS:** The algebraic modeling system used to formulate and solve the MESSAGE model in these notebooks. It is separate from the Python `message_ix` package and must be installed and configured separately.
- **HSQLDB / JDBC platform:** The scenario notebooks configure local, file-backed databases through ixmp's Java Database Connectivity (JDBC) backend. These are working stores for model scenarios—not a geospatial database or a source of observed Karachi data.
- **Emissions tax and flood-risk penalty:** Phase 1 applies a stylized cost to modeled waste methane. Phases 2 and 3 also represent flood risk as a model cost/proxy. That flood-risk penalty is **not** a real carbon tax, a measured damage function, or an enacted Karachi policy.

## Project files

| File | Purpose |
| --- | --- |
| [`HTE_Project-ENV462.pdf`](HTE_Project-ENV462.pdf) | Main report, including the case background, HTE analysis, intervention proposal, modeling discussion, limitations, and full bibliography. |
| [`HTE_network_khi.ipynb`](HTE_network_khi.ipynb) | Baseline and intervention HTE networks, centrality comparisons, interaction matrices, and illustrative charts. |
| [`MESSAGEix_Phase_1_Landfill_and_Carbon_Tax.ipynb`](MESSAGEix_Phase_1_Landfill_and_Carbon_Tax.ipynb) | Compares open dumping and sanitary landfilling under a stylized methane-emissions tax. |
| [`MESSAGEix_Phase_2_Flood_Risk_and_HTE.ipynb`](MESSAGEix_Phase_2_Flood_Risk_and_HTE.ipynb) | Adds methane and flood-risk proxies and compares a baseline with an HTE intervention scenario. |
| [`MESSAGEix_Phase_3_Manual_Dumping_vs_Handshake.ipynb`](MESSAGEix_Phase_3_Manual_Dumping_vs_Handshake.ipynb) | Compares manual dumping with the proposed Drain–Waste Handshake under a flood-risk penalty. |

The three MESSAGEix notebooks correspond to the report's three modeling phases. Phase 1 models waste-treatment choices; it does **not** map individual garbage locations or compare geographically defined “garbage areas.” Spatial service differences and dumping hotspots are discussed qualitatively, not simulated from GIS data.

## Connection to ENV-462

The course combines climate science, policy and governance, scenario analysis, integrated assessment, data visualization, and resilience across the water–energy–food (WEF) nexus. This project applies selected elements of that curriculum:

| Course theme | How it appears in this project | Scope note |
| --- | --- | --- |
| Climate science and emissions | The report discusses methane from waste and monsoon-related flood exposure. | The course also covers Earth's energy balance, the carbon cycle, radiative forcing, and feedbacks; the notebooks do not calculate these or a city-specific climate projection/carbon budget. |
| Climate governance and policy instruments | The report examines fragmented responsibilities and discusses emissions pricing, adaptation, and coordination in the context of Pakistan's climate plans. | The course also covers the UNFCCC, Paris Agreement, NDCs, and climate reporting; the modeled tax and risk prices are illustrative, not an evaluation of an adopted policy or a national inventory. |
| Scenarios and integrated assessment | The three MESSAGEix notebooks compare simplified baseline and intervention scenarios. | These are teaching-scale demonstrations, not a calibrated MESSAGEix implementation for Karachi. |
| Water systems, nexus thinking, and resilience | The study focuses on connections between waste accumulation, drainage, and urban flood risk. | The course also covers water supply/demand and stress, hydrology, agriculture and crop/climate risk, and WEF trade-offs; this project does not model those sectors or a full WEF nexus. |
| Data analysis, visualization, and communication | Python notebooks visualize HTE structures and scenario outputs; the report interprets them for a policy audience. | Network measures and modeled outcomes should be read alongside the assumptions and limitations below. |

This mapping reflects selected topics and learning outcomes in the ENV-462 course outline: climate foundations; emissions, accountability, and policy; scenario and integrated-assessment modeling; and the WEF nexus and resilience. The course also covers energy and AFOLU systems, water equity, and national/community climate-action planning. Those broader topics inform the course context but are outside this project's modeled scope. Course slides, readings, and other teaching materials are not redistributed in this repository.

## Evidence and sources

The report's bibliography contains the full references. These selected sources provide public entry points to important parts of the evidence base:

- **Karachi waste services and flood context:** [World Bank, Karachi Solid Waste Emergency and Efficiency Project (P173021)](https://projects.worldbank.org/en/projects-operations/project-detail/P173021) and its [Project Information Document](https://documents1.worldbank.org/curated/en/204501600235469468/txt/Project-Information-Document-Karachi-Solid-Waste-Emergency-and-Efficiency-Project-P173021.txt). The report draws on published estimates of waste generation and collection; these are source-reported estimates, not project measurements.
- **Landfill and methane context:** Sohoo et al. (2022), [“Municipal Solid Waste Management through Sustainable Landfilling: In View of the Situation in Karachi, Pakistan”](https://doi.org/10.3390/ijerph19020773). The report uses this literature as background; notebook parameters are not a calibration of that study's results.
- **HTE network inspiration:** Siddiqi, Wescoat, and Selin (2024), [“Evolution of system connectivity to support food production in the Indus Basin in Pakistan”](https://doi.org/10.1073/pnas.2215682121). This study concerns Indus Basin food production; the report adapts its systems-connectivity perspective to a different case, Karachi's waste–drainage system.
- **Local climate policy context:** [Karachi Climate Action Plan](https://www.undp.org/pakistan/publications/karachi-climate-action-plan-kcap) and Pakistan's [Updated Nationally Determined Contribution (2021)](https://www.mocc.gov.pk/SiteImage/Misc/files/PakistanUpdatedNDC2021-compressed.pdf?fklufbzahydxsklw).
- **Modeling framework:** Huppmann et al. (2019), [MESSAGEix and ixmp](https://doi.org/10.1016/j.envsoft.2018.11.012), plus the [MESSAGEix documentation](https://docs.messageix.org/en/latest/) and [ixmp documentation](https://docs.messageix.org/projects/ixmp/en/stable/).

### Evidence versus modeled assumptions

The report's literature and policy sources support the case context and help motivate the intervention. They do not make the scenario outputs empirical findings. The notebooks use simplified demands, technology costs, emissions factors, and risk values; these assumptions are visible in the notebook code. Replace them with verified local data, documented units, and a validated model before using results for policy decisions.

## Reproducibility and setup

The notebooks have different requirements. The HTE analysis needs Python packages only; solving the MESSAGEix scenarios additionally requires GAMS and an ixmp database backend.

### 1. HTE network notebook

Use Python 3 and Jupyter. From the repository directory, create an environment and install the notebook packages:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install jupyter ipykernel matplotlib networkx numpy pandas seaborn
.\.venv\Scripts\python.exe -m jupyter lab
```

Open `HTE_network_khi.ipynb` and run the cells in order. The notebook builds its graph inputs in code and displays figures inline. It writes `centrality_table.csv` and `hte_matrix_cropped.png` to the current working directory.

### 2. MESSAGEix scenario notebooks

Before attempting to solve the scenario models:

1. Install a Python version supported by your chosen MESSAGEix release and create a dedicated virtual environment.
2. Install MESSAGEix and Jupyter in that environment. For a pip-based setup, the basic package command is:

   ```powershell
   python -m pip install message_ix jupyter ipykernel pandas matplotlib seaborn
   ```

   `ixmp` is installed as a MESSAGEix dependency. Follow the [official installation guide](https://docs.messageix.org/en/latest/install.html) for the current supported setup and troubleshooting.
3. Install **GAMS separately** and ensure your installation/license permits running the MESSAGE model. The current MESSAGEix installation guide specifies GAMS 24.8.1 or later. These notebooks hard-code `GAMS_SYS_DIR = r"C:\GAMS\51"`; change that setup cell if GAMS is installed elsewhere. MESSAGEix itself is not a substitute for GAMS.
4. Configure Java for ixmp's JDBC backend. With a pip/JDBC installation, the current ixmp documentation requires a Java Runtime Environment (JRE); use the version specified by the [ixmp installation guide](https://docs.messageix.org/projects/ixmp/en/stable/install.html). The conda installation route may handle Java differently.
5. Run Jupyter from the repository root and create the local database parent directory if it does not exist:

   ```powershell
   New-Item -ItemType Directory -Force Project_DB
   ```

6. Open a phase notebook and run from its first cell. Each phase configures its own local ixmp platform under `Project_DB/` and then builds and solves its scenario. Run the phases separately; they do not share a pre-populated database.

The project does **not** include database files or a remote database service. ixmp creates and stores local scenario data under `Project_DB/`; generated database contents should remain local and should not be committed. The scenario notebooks also write or display charts. Generated database and output files are excluded by the repository's `.gitignore`.

The notebooks do not pin package versions. Results or APIs may differ across MESSAGEix/ixmp versions, and a successful Python import does not by itself confirm that GAMS and the database backend are configured correctly.

## Limitations

- The HTE network is a qualitative representation. Its edges and centrality values depend on the modeled network definition and are not causal estimates.
- The MESSAGEix models are stylized, aggregate demonstrations with assumed values. They are not calibrated to audited municipal waste flows, actual contractor costs, measured flood damages, or a validated methane inventory.
- The work does not include spatial GIS analysis of dumping locations, a hydrological flood model, or neighborhood-level service data.
- Flood risk is represented as a proxy/cost in the scenario models, not calculated by a physical drainage or flood model.
- Phase 3 presents a simplified choice between two regimes; it does not model a gradual, politically negotiated transition.
- Results should therefore be interpreted as illustrations of possible system mechanisms, not forecasts, verified impact estimates, or investment recommendations.

The report discusses these limitations and proposes future work, including district-level spatial detail, seasonal time steps, measured data, and more realistic flood-damage functions.

## Reuse

The repository does not currently include a license. Please contact the authors before reusing or adapting the report or analysis, and cite the report and its underlying sources. Course materials are not included.

## Authors and credits

**Project co-authors: Amina Batool and Ali Anser Jaffri.** Please credit both co-authors when citing or reusing this collaborative work.
