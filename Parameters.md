### Summary of Parameters
| Parameter | Code Name | Definition | Value |
| --------- | --------- | ---------- | ----- |
| $d^{(a)}$ | `p_v_symp_a` | Probability that an infected individual in age group $a$ develops symptoms | [0.068, 0.015, 0.021, 0.026, 0.067, 0.098, 0.104, 0.094, 0.101, 0.125, 0.193, 0.261, 0.293, 0.539, 0.633, 0.678] | 
| $p$ | `infec_asymp` | Infectiousness of an asymptomatic infected individual, relative to a symptomatic infected individual | 0.255 | 
| $1/\gamma$ | `mean_infec` | Mean infectious period (days) | 9 | 
| $\overline{\nu}(0)$ | `susceptibility` | Average susceptibility of the whole population to the novel variant at the start of the simulation | calculated at the start of the simulation | 
| $\beta^{(a)}$ | `infec_rate_params` | Infection rate parameter, reflecting the susceptibility of individuals in age group $a$ (per day) | [0.186, 0.108, 0.122, 0.131, 0.185, 0.213,  0.217, 0.210, 0.215, 0.233, 0.272, 0.305, 0.318, 0.397, 0.422, 0.430] |
| $M_{ab}$ | `contact_matrix` | Mean daily number of contacts that an individual in age group $b$ has with an individual in age group $a$ | contact matrix for UK |
| $\rho^{(a)}$ | `prop_indivs_a` | The proportion of individuals in age group $a$ | [0.05758, 0.06112, 0.05849, 0.05413, 0.06011, 0.06698, 0.06828, 0.06691, 0.06424, 0.06311, 0.06889, 0.06696, 0.05769, 0.05015, 0.05021, 0.08515] |
| $I^{(b)}$ | `n_infec_sympt` | Number of individuals in group $b$ that are infectious symptomatic | Calculated at the start of the simulation |
| $A^{(b)}$ | `n_infec_asympt` | Number of individuals in group $b$ that are infectious asymptomatic | Calculated at the start of the simulation |
| $k$ | `shape_param` | Shape parameter linking immunity level and protection against infection/hospitalisation | 2.5 |
| $n_{50_1}$ | `n50_ag_infec` | Immunity level at which 50% protection is conferred against infection | 0.091 |
| $n_{50_2}$ | `n50_ag_hd` | Immunity level at which 50% protection is conferred against hospitalisation and death | 0.021 |
| $t_s$ | `decay_switch` | Period of switching between the fast and slow decays (days) | 75 |
| $\pi_1$ | `decay_fast` | Rates for the initial period of fast antibody decay (1/day) | $-\frac{log(2)}{35}$ |
| $\pi_2$ | `decay_slow` | Rates for the initial period of slow antibody decay (1/day) | $-\frac{log(2)}{1000}$ |
| $n^0_{v_1}$ | `n0_exvacc` | Maximum immune recognition following vaccination with an existing vaccine | 0.22 |
| $n^0_{v_2}$ | `n0_newvacc` | Maximum immune recognition following vaccination with an variant-adapted vaccine | 0.44 |
| $n^0_{i}$ | `n0_infec` | Maximum immune recognition following infection | 0.66 |
| $1/\alpha$ | `mean_latent` | Mean latent period (days) | 5 |
| $p_{IH}^{(a)}$ | `p_nv_IH_list` | Probability that an unvaccinated symptomatic infectious individual in age group $a$ is hospitalised | [0.011, 0.011, 0.006, 0.005, 0.004, 0.003, 0.004, 0.006, 0.008, 0.011, 0.011, 0.01, 0.014, 0.016, 0.016, 0.017] |
| $p_{HD}^{(a)}$ | `p_nv_HD_list` | Probability that an unvaccinated hospitalised individual in age group $a$ dies | [0.001, 0.001, 0.014, 0.008, 0.009, 0.019, 0.017, 0.019, 0.028, 0.031, 0.047, 0.085, 0.146, 0.137, 0.246, 0.445] | 