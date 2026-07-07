
# Econometrics + ML/AI Sandbox

This repo is a sandbox of work-in-progress notebooks and scripts on econometric methods, simulation, and research design—mostly focused on how machine learning / AI interact with identification and inference. A common theme is: if you use ML/AI to select a model (or a hypothesis, or a breakpoint, or controls), what does valid inference look like afterward, and how should those choices be made transparent and interpretable?

## About

Much of the code here is exploratory: small simulations, partial implementations, and “scratchpad” experiments. The goal is not to be comprehensive or polished, but to document ideas I’m actively testing—especially around:
- **inference after model selection** (structural breaks, max statistics, post-selection restrictions),
- **sensitivity / robustness** to misspecification or biased moments,
- **ML/AI-assisted workflows** for generating and comparing empirical specifications (and making those workflows auditable),
- connecting these ideas back to standard econometric estimators (GMM/IV, TWFE, DML).

## Repository Structure

```text
.
├── hypothesis_generation/
├── sensitivity/
├── structural_breaks/
└── double_ml/
```

---

## `hypothesis_generation/`

This folder contains code for using LLMs to generate “adjacent” empirical hypotheses from a fixed dataset and then evaluate them using power simulations. The current example works with mortality data, collapses candidate programs to state-by-year panels, and compares minimum detectable effects across different filtering/design choices. The goal is to experiment with whether hypothesis generation can be made more transparent by forcing proposals into a restricted DSL and then evaluating them with a fixed simulation procedure.

Relevant links:

- [CDC WONDER mortality data](https://wonder.cdc.gov/)
- [OpenAI API](https://platform.openai.com/docs/)
- [Python `pydantic`](https://docs.pydantic.dev/)
- [Two-way fixed effects background](https://www.nber.org/papers/w25018)

---

## `sensitivity/`

This folder contains simple simulations for understanding sensitivity of estimators to biased moments. One example perturbs the OLS moment conditions directly and uses the sensitivity matrix to show how bias in different moments propagates into coefficient estimates. The purpose is to build intuition for local sensitivity, moment misspecification, and how estimators respond when identifying equations are distorted.

Relevant links:

- [Andrews, Gentzkow, and Shapiro 2017, “Measuring the Sensitivity of Parameter Estimates to Estimation Moments”](https://academic.oup.com/qje/article/132/4/1553/3857956)
- [GMM overview](https://en.wikipedia.org/wiki/Generalized_method_of_moments)

---

## `structural_breaks/`

This folder contains rough implementations and notes related to structural break testing, especially when the break date or selected covariates are unknown. The files are mostly exploratory simulations based on ideas from Elliott and Müller-style structural break tests and more recent work on inference after selecting the largest break statistic.

Current examples include:

- `em-2007-structural-break`  
  Rough implementation of the test in [Elliott and Müller 2007](https://www.princeton.edu/~umueller/confintP.pdf), especially the idea in Proposition 2. The code loops over possible break points and uses simulated Brownian bridge-type critical values rather than a simple normal approximation.

- `structural-break-3-akm`  
  Explores structural break inference when the break date is unknown, drawing on ideas from [Andrews et al. 2021](https://economics.mit.edu/sites/default/files/2023-06/normmaxpaper.pdf). Additional context is in the related NBER working paper [Andrews, Kitagawa, and McCloskey 2019](https://www.nber.org/papers/w25456).

- `structural-break-covariates-idea-fixed`  
  Investigates how selection over covariates or candidate break specifications affects inference. The notes work through how the event of selecting a particular break/covariate can impose quadratic restrictions on the target statistic, connecting to post-selection inference ideas such as [Lee et al. 2016](https://projecteuclid.org/journals/annals-of-statistics/volume-44/issue-3/Exact-post-selection-inference-with-application-to-the-lasso/10.1214/15-AOS1371.full).

Relevant links:

- [Elliott and Müller 2007](https://www.princeton.edu/~umueller/confintP.pdf)
- [Andrews et al. 2021](https://economics.mit.edu/sites/default/files/2023-06/normmaxpaper.pdf)
- [Andrews, Kitagawa, and McCloskey NBER working paper](https://www.nber.org/papers/w25456)
- [Lee et al. 2016, post-selection inference](https://projecteuclid.org/journals/annals-of-statistics/volume-44/issue-3/Exact-post-selection-inference-with-application-to-the-lasso/10.1214/15-AOS1371.full)

---

## `double_ml/`

This folder contains Monte Carlo simulations for understanding double/debiased machine learning, especially how control choice affects bias. The examples compare no controls, baseline controls, and post-treatment controls in settings where treatment may be randomized or endogenous. These simulations were developed in connection with work presented at ASHEcon and related CBO research.

The main simulation considers two clean scenarios:

1. **Exogenous treatment with bad post controls**  
   Treatment is randomized, so no-controls and baseline-control estimators are unbiased, but using post-treatment controls can introduce bias.

2. **Endogenous treatment with valid baseline controls**  
   Treatment depends on baseline covariates, so no-controls estimates are biased, while DML using baseline controls can recover the treatment effect more accurately. Post-treatment controls can still be problematic if they are contaminated by treatment.

Relevant links:

- [DoubleML Python package](https://docs.doubleml.org/stable/index.html)
- [Chernozhukov et al. 2018, Double/Debiased Machine Learning](https://academic.oup.com/ectj/article/21/1/C1/5056401)
- [Blog Post](https://www.cbo.gov/publication/62386)
- [ASHEcon 2025 presentation / paper listing](https://ashecon.confex.com/ashecon/2025/meetingapp.cgi/Paper/16698)

---

## Status

Everything here is experimental. Some notebooks are closer to “worked examples,” while others are partial or messy by design. If you’re looking at a file and something seems under-specified, that’s usually because it’s a scratch implementation meant to clarify one idea at a time.
