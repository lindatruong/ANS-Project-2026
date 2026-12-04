# Horizon Europe Research Collaboration Networks

**Who Connects Europe's Research Network, and Who Benefits?**

Balázs Réka, Bíbor Bársony, Linda Truong, Grace McCullough  
Corvinus University of Budapest · Applied Network Science 2026

This project examines how brokers differ from the most connected organizations in Horizon Europe, and what this reveals about the geography of research collaboration and the distribution of funding. We define giants as the 50 organizations with the most distinct collaborators and brokers as the 50 organizations with the highest betweenness relative to what their degree and coordination activity predict.

## Key findings

- **Communities are more scientific than national.** Four Louvain communities each span 32–35 countries. Community membership is more closely associated with broad scientific field (AMI = 0.224) than with country (0.011) or organization type (0.006). Scientific fields are derived from the same projects as the network ties, so this association is partly expected by construction.
- **Giants and brokers capture different network positions.** None of the top 50 brokers are among the 50 highest-degree giants under the revised brokerage model. Some separation is expected because brokerage is defined relative to degree.
- **Geography differs by role.** North-West Europe has 35 giants and 23 brokers, while Central-East Europe has 2 giants and 13 brokers.
- **No clear funding premium for brokerage.** Degree is positively associated with recorded EU funding per project, but excess betweenness is not. In the additional temporal analysis, early-period betweenness is also not significantly associated with later funding per project after controlling for early network size and coordination. Earlier funding is a stronger predictor of later funding.
- **Giants matter more for connectivity.** Removing the 50 giants reduces the largest connected component of the repeated-collaboration network to about 90.9% of its original node count, compared with 96.5% after removing brokers and 96.8% on average across 20 random removal sequences.
- **Brokerage is sensitive to the network specification.** Individual broker rankings vary with methodological choices and the projects observed. The unrestricted randomization suggests excess brokerage, but the more restrictive legal-basis-area null model weakens this result for the top 50. Brokerage measures a structural position, not direct knowledge transfer, deliberate strategy or causal advantage.

See the paper and notebook for the full results and robustness checks.

## Repository structure

- `network_project_new.ipynb`: Main notebook containing data preparation, network construction, community detection, centrality analysis, funding regressions and robustness checks.
- `ANS_06_utils.py`: Supporting network analysis functions.
- `horizon_europe/`: Input dataset used in the analysis.
- `h2020/`: Horizon 2020 data, not used in the main analysis.
- `requirements.txt`: Python dependencies for the analysis and notebook execution.

## Data

The project uses the Horizon Europe subset of the Netzschleuder CORDIS network collection. We use the snapshot included in this repository rather than downloading a new version. It does not cover the complete 2021–2027 programme.

Data source: https://networks.skewed.de/net/cordis_projects

Required input files:

- `horizon_europe/nodes.csv`
- `horizon_europe/edges.csv`

**Sample:** Research and Innovation Actions (RIA) and Innovation Actions (IA), including their Joint Undertaking equivalents; higher and secondary education establishments (HES) and research organizations (REC); EU-27, UK, EFTA, Western Balkans, Ukraine and Moldova, excluding Türkiye; at least three distinct eligible projects per organization. The resulting network contains 1,890 organizations, 105,855 undirected edges and 4,906 represented projects.

The bipartite organization–project network is projected onto organizations using Newman (2001) weights. Each shared project contributes `1/(n - 1)` to the tie between two organizations, where `n` is the full consortium size before institutional and geographical filtering. Scientific specialization is based on each organization's most frequent first-level EuroSciVoc field across its project memberships. All membership roles are retained; `order == 1` is used as a proxy for project coordination because the role field is unreliable. UK and Swiss funding values are treated as missing rather than zero.

## Reproducing the analysis

The notebook was developed using Python 3.12.10. Use Python 3.12 for the following steps.

1. Clone or download the repository and open a terminal in its root directory:

   ```bash
   git clone https://github.com/lindatruong/ANS-Project-2026.git
   cd ANS-Project-2026
   ```

2. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

3. Activate the environment:
   - Windows (PowerShell): `.venv\Scripts\Activate.ps1`
   - Windows (Command Prompt): `.venv\Scripts\activate.bat`
   - macOS/Linux: `source .venv/bin/activate`

4. Install the dependencies and check the environment:

   ```bash
   python -m pip install -r requirements.txt
   python -m pip check
   ```

5. Launch Jupyter Notebook:

   ```bash
   python -m notebook
   ```

6. Open `network_project_new.ipynb`, select the Python kernel from the virtual environment, restart the kernel and run all cells from top to bottom.

### Command-line execution (optional)

From the repository root, with the virtual environment active:

```bash
python -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 --ExecutePreprocessor.kernel_name=python3 --output network_project_executed.ipynb network_project_new.ipynb
```

This saves an executed copy without overwriting the original notebook. Ensure the selected `python3` kernel points to the virtual environment. If necessary, register it first with `python -m ipykernel install --user --name ans-env --display-name "Python (ANS)"`, then select that kernel in Jupyter or replace `python3` with `ans-env` in the command above.

The notebook must be executed from the repository root so that relative data paths resolve correctly. Random seeds are set for the randomized analyses. Exact betweenness calculations and randomized network validation can be computationally intensive. The requirements file retains the original analysis package pins and includes the notebook execution tools; transitive dependencies are resolved by pip.

## Analysis structure

- **P1 – Network and communities:** Data filtering, Newman-weighted projection, node attributes, Louvain community detection (20 runs), stability and comparison of community membership with first-level scientific fields, country and organization type.
- **P2 – Giants, brokers and funding:** Degree and betweenness centrality, institutional and regional comparisons, targeted node removal against 20 random sequences, and funding regressions. The baseline brokerage model regresses log betweenness on log degree, squared log degree and coordination share among organizations with at least ten eligible projects and positive betweenness. The top 50 residuals define brokers. P2.7 uses 2021–2023 network characteristics to examine 2024–2026 funding per project, including a specification that controls for earlier funding.
- **P3 – Robustness and validation:** Alternative participation thresholds, weighted betweenness, alternative brokerage specifications, sensitivity to the number of giants and brokers, unrestricted and legal-basis-area randomization, temporal and random project splits, and coordinator-proxy validation.

The main notebook is intended to regenerate the reported results using the supplied data and environment.

## Responsible AI use

ChatGPT and Claude were used as supportive tools for paper editing, methodological critique, and code suggestions and corrections.

## References

- Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008). Fast unfolding of communities in large networks. *Journal of Statistical Mechanics*, P10008. https://doi.org/10.1088/1742-5468/2008/10/P10008
- European Commission (2026). *CORDIS – EU research projects under Horizon Europe (2021–2027).* https://doi.org/10.2906/112117098108/20
- Newman, M. E. J. (2001). Scientific collaboration networks. II. Shortest paths, weighted networks, and centrality. *Physical Review E*, 64, 016132. https://doi.org/10.1103/PhysRevE.64.016132
