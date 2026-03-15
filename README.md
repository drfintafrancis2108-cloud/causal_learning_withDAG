# causal_learning_withDAG

# Causal Learning DAG: Smoking and Mortality

## Overview
This project demonstrates causal inference using DAGs in R, with a focus on the effect of smoking on mortality. The DAG includes confounders such as age, sex, SES, prior smoking history, and mediators such as lung cancer. 

## Purpose
- Learning DAG-based adjustment sets
- Understanding total, direct, and biased effects
- Demonstrating causal methods like inverse probability weighting (IPW)

## Sources
- DAGitty: A SEM user's guide to DAGitty for R, Johannes Textor, 2023-12-07
- BIPS Git: [Data causal learning examples](https://github.com/bips-hb/DataTrainCausalLearning)

The DAG assumptions (smoking → lung cancer → mortality, etc.) were created for **learning purposes**.  

## Usage
1. Open `causal_learning_dag.Rmd` in RStudio.  
2. Run all chunks sequentially.  
3. Examine adjustment sets, open backdoor paths, and regression/IPW results.  

## Contact
Finta_Francis_R_project  
