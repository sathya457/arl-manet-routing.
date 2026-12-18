# ARL: Adversarially Trained Lightweight Reinforcement-Learning Routing for MANETs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25037536.svg)](https://doi.org/10.5281/zenodo.25037536)

Simulator, training and evaluation code, trained weights and raw results for the manuscript

> D. Sathiya, "Adversarially Trained Lightweight Reinforcement-Learning Routing for MANETs: Robustness to Adaptive Attackers with Energy Fairness."

**Important:** all results come from a custom, seeded NumPy simulator (`manet_sim.py`), not from NS-3. The simulator
has no MAC contention or interference. ARL's neighbour information is read directly, without modelling the beacons that
would carry it, so ARL's control overhead and energy per packet are understated relative to AODV-like and OLSR-like.
See the Limitations section of the paper.

## What ARL is

A next-hop routing policy for mobile ad hoc networks. It scores each neighbour with a linear function of nine features
(`progress, hop_succ, link_life, energy, spoof, fwd_ratio, fwd_evidence, is_dest, load`) and forwards to the best
unvisited neighbour, at O(degree) cost per packet. The nine weights are trained by evolution strategies against a pool of
attackers (blackhole, grayhole, on-off, flooder) that is mutated and filtered to keep the attackers most damaging to the
current policy. An energy-fairness term in the reward is optional.

## Main results (30 paired seeds, 40 nodes, 20% attackers; mean PDR % with 95% CI)

| Condition | Strongest baseline | ARL | Difference |
|---|---|---|---|
| Blackhole | RL-Rep 57.1 | 79.0 | +21.9 pp (±3.0) |
| On-off | RL-Rep 61.8 | 83.6 | +21.7 pp (±2.7) |
| Benign | OLSR 86.0 | 85.9 | −0.1 pp (±2.4), no significant difference |
| Collusion (held out of training) | RL-Rep 41.3 | 34.3 | −6.9 pp (±3.8): ARL does not generalise here |

Full tables: `results_tables.md`. The paper also reports results with training seeds 1 and 2 (`trainseed_pdr.csv`).

## Files

| File | Purpose |
|---|---|
| `manet_sim.py` | simulator, the four baseline routers and the ARL policy |
| `train.py` | evolution-strategies training with the adversarial attacker pool (`python train.py <ARL\|ARL-noE\|ARL-Benign> <iterations> [training_seed]`) |
| `evaluate.py` | 15 conditions × 7 methods × 30 paired seeds = 3,360 episodes → `results.csv` |
| `evaluate_seeds.py` | evaluation of the training-seed weights → `results_trainseeds.csv`, `trainseed_pdr.csv`, `trainseed_means.csv` |
| `analyze.py` | tables (`results_tables.md`, `summary_*.csv`) and figures (`fig1`–`fig5`) |
| `theta_*.json` | trained weights (`theta_ARL`, `theta_ARL-noE`, `theta_ARL-Benign`; `_s1`, `_s2` = other training seeds) |
| `reproduce.sh` | regenerates everything (about 35 minutes on one CPU core) |
| `paper_figures/` | figures as drawn for the manuscript, and their script |
| `logs/` | training and evaluation logs |

## Reproducing

```
pip install -r requirements.txt
python train.py ARL 60            # about 3.5 minutes
python evaluate.py 30             # about 3 minutes
python analyze.py                 # tables and figures
```

or run `./reproduce.sh` for everything. The simulator is seeded: re-running the evaluation and the training reproduced the
shipped `results.csv`, `results_trainseeds.csv`, `theta_*.json` and `results_tables.md` exactly (Python 3.12.3, NumPy 2.5.4,
pandas 3.0.6, SciPy 1.18.1, Matplotlib 3.11.2). Other library versions may change the random streams or the plots.
`theta_ARL_s1/_s2.json` and `theta_ARL-noE_s1/_s2.json` were not in the first archive; they were regenerated with
`python train.py <variant> 60 <seed>` and reproduce `results_trainseeds.csv` exactly.

Evaluation seeds are 1000–1029, disjoint from the training seeds.

## Limitations

- Custom simulator without MAC contention or interference; not NS-3.
- ARL's beacon overhead and energy are not modelled (see above).
- ARL is not robust to the held-out colluding attacker, and the version with the energy term is less robust than the variant without it.
- Results vary across training seeds (blackhole PDR 56.3% to 79.0% over three seeds for ARL).

## AI assistance

The simulator, the training and evaluation code and the experiments were produced with the assistance of an AI system
(Claude, Anthropic), working from the research topic and directions given by the author; see the Acknowledgment in the paper.

## Citation

Cite the archived release (`CITATION.cff`): D. Sathiya, ARL code and data, Zenodo, doi:10.5281/zenodo.25037536.
Please also cite the paper once it is published.

## Licence

MIT. See `LICENSE`.

## Contact

D. Sathiya, Department of Information Technology, Nandha Engineering College, Erode, Tamil Nadu, India. sathya@nandhaengg.org
