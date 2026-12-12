## Welfare in Performative Prediction with Interventions

Seungeun Lee, Reetahan Mukhopadhyay, Esther Plotnick

### Simulation setup

We use randomized controlled trial data from the [International Stroke Trial (IST)](https://datashare.ed.ac.uk/items/91709c88-d913-45d8-8019-380027133d54) to simulate how risk-based aspirin allocation affects six-month mortality.

- **Data:** 6,241 patients with nonnegative estimated treatment benefits.
- **Risk estimation:** T-learner (5-fold) estimates mortality risk with and without aspirin using age, blood pressure, and consciousness.
- **Predictors:** Unrestricted predictor (oracle-like), logistic regression, XGBoost, and MLP.
- **Solutions:** Supervised learning (SL), performative stability (PS), performative optimality (PO), and welfare-optimal allocation (WO).
- **Welfare objectives:** We consider four allocation rules (M1-M4) under $W_\alpha(T)$ where $\alpha \in \[0,1\]$. 

### Experimental results

For $\alpha=0$, PO reduces mean welfare regret relative to SL by 2.5-11.5% across M1–M4. However, as shown in our analysis, lower forecasting loss does not consistently lead to higher welfare. PS, when found, generally achieves similar welfare to SL.

| Allocation rule | SL regret | PO regret | Regret reduction |
|---|---:|---:|---:|
| M1 | 0.025814 | 0.024968 | 3.3% |
| M2 | 0.005538 | 0.004909 | 11.4% |
| M3 | 0.005865 | 0.005193 | 11.5% |
| M4 | 0.014441 | 0.014075 | 2.5% |

**Effect of welfare objectives.** The comparison also depends on whom we prioritize for treatment. Under M2 and M3, PO achieves higher welfare than SL at $\alpha=0$, but SL becomes more favorable as $\alpha$ increases. The choice of a welfare objective can thus reverse the welfare ranking of forecasting solutions.

![Welfare regret](asset/welfare_regret.png)

**Welfare regret across predictors, allocation rules, and welfare objectives.** Lower values indicate better welfare. Increasing $\alpha$ shifts the priority from patients with larger treatment benefits to patients with higher baseline risks.

**Welfare bound.** The estimated $\tau_i$ is positively associated with $q_i(0)$ (Spearman $\rho=0.61$). After enforcing monotonicity of treatment benefits in baseline risks, we empirically confirm the validity of the bound in Theorem 1 in all 294 evaluated cases, though it is not always tight.
