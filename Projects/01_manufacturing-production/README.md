# 01 — Manufacturing Production Optimization

Determine the weekly production quantities of three products that maximize contribution margin subject to two machine capacity constraints and maximum market demand.

[Open notebook in GitHub](Optimization.ipynb) · [Open in Colab](https://colab.research.google.com/github/aditya01ad/OR_project_manufacturing/blob/main/Projects/01_manufacturing-production/Optimization.ipynb)

## Model and approach

The model is a continuous linear program. Product contribution margins and maximum demand, processing requirements and available machine-hours form the input. NumPy and pandas are used to validate and align the data; SciPy's HiGHS solver computes an optimal plan. Independent primal feasibility, objective consistency, dual feasibility, strong duality, complementary slackness and column-order invariance checks validate the solution.

The notebook includes the mathematical formulation, a capacity sensitivity experiment, and business interpretation.

## Baseline results

| Metric | Value |
| --- | ---: |
| Total weekly production | 65 tonnes |
| Maximum weekly contribution margin | INR 221,000 |
| Machine M1 utilization | 100% |
| Machine M2 utilization | 100% |
| M1 shadow price | INR 1,666.67/hour |
| M2 shadow price | INR 666.67/hour |

| Product | Optimal production (tonnes) | Maximum demand (tonnes) |
| --- | ---: | ---: |
| A | 35 | 60 |
| B | 15 | 40 |
| C | 15 | 15 |

![Optimal production versus market demand](figures/production_vs_demand.png)

Product C reaches its demand limit; both machines are fully utilized. M1 has the higher local marginal value of additional capacity.

## Scenario analysis

Increasing M1 capacity from 100 to 106 hours gives a re-optimized weekly plan of 39 tonnes of A, 13 tonnes of B and 15 tonnes of C. Both the shadow-price prediction and re-optimization give a modeled contribution margin of INR 231,000, an additional INR 10,000 before capacity expansion costs.

This suggests investigating M1 expansion if its incremental cost and operational constraints justify it. Shadow prices are local; re-optimize for material changes.

## Reproduce the analysis

Open the notebook in Google Colab and run its cells in order, or use a local Jupyter environment. For a local run, start in this project directory, install the direct dependencies, and open the notebook with a Python kernel.

```bash
python -m pip install -r requirements.txt
```

The notebook has been verified by sequential execution using Python 3.12.16 and the pinned direct dependencies. Its input data are defined in the notebook and also exported as CSV files for inspection. Running it regenerates the CSV reports and figures in the current working directory. In Colab, these files are created in the runtime; saving the notebook alone does not commit them to GitHub.

- [Input data](data/)
- [Output reports](results/)
- [All figures](figures/)

## Assumptions and limitations

- Illustrative data, not industrial deployment or actual savings.
- Continuous quantities and deterministic demand, unit contributions, processing times and capacities.
- Setup costs, maintenance buffers, uncertainty, scheduling and multi-period decisions are not modeled.

**Tools:** Python, NumPy, pandas, SciPy (HiGHS), Matplotlib.
