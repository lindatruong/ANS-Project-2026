# Who Connects Europe's Research Network, and Who Benefits?

**Network analysis of Horizon Europe research projects**

Applied Network Science 2026 · Corvinus University of Budapest

**Authors:** Balázs Réka, Bíbor Bársony, Linda Truong, Grace McCullough

---

## Overview

A university with hundreds of research partners is an obvious candidate for one of Europe's most important research institutions. But a much smaller organization that links partners who would otherwise have little reason to work together may matter just as much for how the network holds together. A ranking based on partner counts alone struggles to tell these two roles apart.

This repository contains the data, code and analysis behind our paper, which asks:

> **How do brokers differ from the most connected organizations in Horizon Europe, and what does this reveal about the geography of research collaboration and the distribution of funding?**

We build an organization-level collaboration network from Horizon Europe projects, examine its community structure, compare large hubs ("giants") with unusually well-positioned institutions ("brokers"), and test whether the distinction holds up under changes to our methodology.

## Key Findings

- **Communities are more scientific than national.** Louvain detects four communities (modularity = 0.2426), each spanning 32–35 countries. Dominant scientific field is far more strongly associated with community membership (AMI = 0.202) than country (0.011) or organization type (0.006).
- **Giants and brokers are rarely the same organizations.** Degree and betweenness are highly correlated (Spearman ρ = 0.94), so raw betweenness mostly reproduces a degree ranking. After controlling for degree, only 4 of the top 50 brokers are also among the 50 highest-degree giants.
- **Geography differs by role.** North-West Europe contributes 35 giants but 22 brokers; Central-East Europe contributes 2 giants but 13 brokers (against 5.1 expected under proportional representation). This comparison is descriptive and should be read cautiously.
- **Giants hold a large share of funding.** The 50 giants (2.6% of sampled institutions) account for 24.4% of membership records and 30.3% of observed EU funding.
- **No clear funding premium for brokerage.** Conditional on controls, degree is positively associated with EU funding per project, but above-expected betweenness is not.
- **Giants matter more for connectivity.** Removing the 50 giants leaves 90.9% of nodes in the largest component, compared with 95.3% after removing brokers and 96.6% under one random ordering.
- **The role distinction is more stable than individual rankings.** Individual broker lists change substantially with the methodology and the projects observed, and a stricter null model suggests that research-area structure explains part of the apparent brokerage advantage.

See the paper for full results, caveats and robustness checks.

## Repository Structure

```
ANS-Project-2026/
├── horizon_europe/            # Horizon Europe data (nodes.csv, edges.csv)
├── h2020/                     # Horizon 2020 data from the same collection;
│                              #   the paper's analysis uses Horizon Europe only
├── ANS_06_utils.py            # Helper functions used by the notebook
├── network_project_new.ipynb  # Main analysis notebook (reproduces all results)
├── requirements.txt           # Python dependencies
└── README.md
```

## Getting Started

### Requirements

- Python 3.12 (the saved notebook was run with Python 3.12.10)
- Jupyter Notebook or JupyterLab
- The packages listed in `requirements.txt`

### Installation

```bash
git clone https://github.com/lindatruong/ANS-Project-2026.git
cd ANS-Project-2026

# Optional: create a virtual environment
python -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

### Running the Analysis

Run the notebook **from the repository root** so that it can find the data files and `ANS_06_utils.py`:

```bash
jupyter notebook network_project_new.ipynb
```

Then run all cells in order. The notebook builds the network, runs the community detection, brokerage, funding, removal and robustness analyses, and produces the figures used in the paper.

## Data

We use the **Horizon Europe** subset of the Netzschleuder CORDIS collection (European Commission, 2026; Netzschleuder, 2026), provided here as:

- `horizon_europe/nodes.csv`
- `horizon_europe/edges.csv`

The supplied snapshot does not cover the complete 2021–2027 programme.

**Sources**

- European Commission (2026). *CORDIS – EU research projects under Horizon Europe (2021–2027).* https://doi.org/10.2906/112117098108/20
- Netzschleuder (2026). *EU research projects and their participants (CORDIS).* https://networks.skewed.de/net/cordis_projects

## Methodology in Brief

### Sample

| Criterion | Setting |
| --- | --- |
| Funding schemes | Research and Innovation Actions and Innovation Actions, including Joint Undertaking equivalents (`HORIZON-RIA`, `HORIZON-IA`, `HORIZON-JU-RIA`, `HORIZON-JU-IA`) |
| Organization types | Higher and secondary education establishments (HES) and research organizations (REC) |
| Geography | EU-27, UK, EFTA, Western Balkans, Ukraine and Moldova (Türkiye excluded) |
| Minimum participation | At least three distinct eligible projects per organization |

### Network construction

The original data is a bipartite network of organizations and projects. We project it onto organizations, connecting any pair that shares a project. Following Newman (2001), each shared project contributes `1 / (n − 1)` to the edge weight, where `n` is the full consortium size (including organizations outside the sample), and contributions are summed across projects. This limits the influence of very large consortia. The unweighted count of shared projects is also retained.

The resulting graph has **1,890 organizations**, **105,855 undirected edges** and **4,906 represented projects** (density = 0.0593).

### Analysis

1. **Community detection:** Louvain on the Newman-weighted graph (best of 20 seeds, plus a resolution sweep from 0.5 to 1.5). Communities are compared with country, dominant scientific field and activity type using adjusted mutual information (AMI), benchmarked against 200 permutations.
2. **Giants:** the 50 organizations with the highest degree.
3. **Brokers:** among organizations with at least ten eligible projects (N = 794), we regress log betweenness on log degree. The 50 organizations with the largest positive residuals are brokers. This measures relative network position, not deliberate brokering or actual information exchange.
4. **Funding models:** regressions of log recorded EU funding per project on centrality measures, controlling for coordination share, research-organization status and log average consortium size, with country fixed effects and country-clustered standard errors.
5. **Node-removal experiment:** targeted removal (giants, brokers) versus random removal on the repeated-collaboration graph (ties supported by at least two projects).
6. **Robustness checks:** alternative brokerage definitions, randomized project memberships (unrestricted and within research areas) and separate project periods.

### Data handling notes

- Scientific orientation is each organization's most frequent second-level EuroSciVoc field across its projects.
- Coordination is proxied by `order = 1`, since only 23% of selected projects have exactly one coordinator-labelled row, compared with 92% having exactly one `order = 1` row.
- UK and Swiss EC contributions are treated as missing rather than zero. Funding is available for 1,722 organizations.

## Limitations

- Co-membership in a project does not establish direct communication or knowledge transfer, and the projection creates triangles by construction.
- Brokerage here is a structural position, not evidence of strategy or hidden institutional power.
- Funding models are cross-sectional and based on funded institutions only, so they cannot establish causal returns to degree or brokerage.
- Coordination and funding attributes depend on the quality of the membership records.
- Broker rankings are sensitive to methodology and to which projects are observed.
- Excluding firms, less active institutions and organizations outside the geographic scope changes the available paths.

## Responsible AI Use

ChatGPT and Claude were used as supportive tools for paper drafting and editing, methodological critique, and code suggestions and corrections.

## Citation

If you use this work, please cite:

```bibtex
@misc{ans_project_2026,
  title  = {Who Connects Europe's Research Network, and Who Benefits?},
  author = {Bal{\'a}zs, R{\'e}ka and B{\'a}rsony, B{\'i}bor and Truong, Linda and McCullough, Grace},
  year   = {2026},
  note   = {Applied Network Science, Corvinus University of Budapest},
  url    = {https://github.com/lindatruong/ANS-Project-2026}
}
```

## References

- Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008). Fast unfolding of communities in large networks. *Journal of Statistical Mechanics*, P10008. https://doi.org/10.1088/1742-5468/2008/10/P10008
- Freeman, L. C. (1977). A set of measures of centrality based on betweenness. *Sociometry*, 40(1), 35–41. https://doi.org/10.2307/3033543
- Newman, M. E. J. (2001). Scientific collaboration networks. II. Shortest paths, weighted networks, and centrality. *Physical Review E*, 64, 016132. https://doi.org/10.1103/PhysRevE.64.016132
- Vinh, N. X., Epps, J., & Bailey, J. (2010). Information theoretic measures for clusterings comparison. *Journal of Machine Learning Research*, 11, 2837–2854.
