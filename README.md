# H2Sim

**Higher-Order Hybrid Dynamics with LLM-Augmented Core Agents for Opinion Evolution Simulation**

Wenbo Zhang · Kai Chen · Zhong Liu · Wenjie Tang  
National University of Defense Technology · **AAAI 2027**

<!-- When the paper and appendix are publicly available, replace these paths with their URLs or keep them if the files are in the repository.
[Paper](docs/h2sim-paper.pdf) · [Technical Appendix](docs/h2sim-appendix.pdf)
-->

H2Sim simulates how opinions evolve during real-world social-media events. It represents discussions as groups of co-participating users, dynamically selects a small set of agents for LLM reasoning, and updates the rest of the population with a mechanism-based model.

![H2Sim framework showing core-agent selection, LLM reasoning, and higher-order opinion propagation](assets/h2sim-overview.png)

## How H2Sim works

| Component | Role |
| --- | --- |
| **Higher-Order Core Selection (HCS)** | Screens candidates by their coverage of higher-order relations, then ranks them by neighborhood attitude entropy to select core agents at each time window. |
| **Higher-Order Friedkin–Johnsen Dynamics (HOFJ)** | Updates ordinary agents through an anchored opinion model that incorporates influence within discussion groups. |
| **Bidirectional Core–Mechanism Coupling (BCMC)** | Uses population states to contextualize core-agent reasoning, then feeds updated core attitudes back into population dynamics. |

## Results

### Trajectory alignment

With **1% of agents selected for LLM reasoning per time window**, H2Sim achieved the best result among the evaluated methods on all four trajectory-alignment metrics across the three events.

| Event | ΔBias ↓ | ΔVar ↓ | Pearson correlation ↑ | Fréchet distance ↓ |
| --- | ---: | ---: | ---: | ---: |
| Charlie Hebdo | 1.8167 | 1.4394 | 0.8988 | 3.4110 |
| Sydney Siege | 1.1904 | 1.2692 | 0.8308 | 3.9853 |
| Gu Ailing | 7.5526 | 26.7884 | 0.9862 | 18.1610 |

*H2Sim results from Table 2 of the paper. ΔBias measures mean absolute trajectory error, and ΔVar measures the variance of absolute errors across time windows.*

![Simulated and empirical mean-attitude trajectories for Charlie Hebdo](assets/charlie-hebdo-alignment.png)

### Attitude distributions

H2Sim also had the lowest **1-Wasserstein distance (W₁)** and **Jensen–Shannon divergence (JSD)** among the methods evaluated in Appendix A.10. The reductions below use the better result of HiSim and FDE-LLM for each event and metric.

| Event | W₁ ↓ | JSD ↓ | W₁ reduction | JSD reduction |
| --- | ---: | ---: | ---: | ---: |
| Charlie Hebdo | 6.72 | 0.099 | 45.01% | 2.94% |
| Sydney Siege | 6.49 | 0.055 | 34.51% | 52.17% |
| Gu Ailing | 5.21 | 0.009 | 58.55% | 90.82% |

### LLM token usage

On Charlie Hebdo, H2Sim used **2.44 million chat tokens**, compared with **7.12 million** for HiSim and **8.61 million** for FDE-LLM. This corresponds to reductions of **65.68%** and **71.59%**, respectively.

## Citation

```bibtex
@inproceedings{zhang2027h2sim,
  title     = {{H2Sim}: Higher-Order Hybrid Dynamics with {LLM}-Augmented Core Agents for Opinion Evolution Simulation},
  author    = {Zhang, Wenbo and Chen, Kai and Liu, Zhong and Tang, Wenjie},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
