 ### Modelling the Infectiousness of the Variant

 At the start of the model, `100` random individuals are infected with the novel variant. 

The variant has an effective reproduction number $R_e$, or the transmissibility of the novel variant at the beginning of each simulation, accounting for the immunity and susceptibility of the host population at the time, $\beta$. The simulation period is then adapted given a value of $R_e$, such that for `t = 1 year`, $R_e=1.5$, and for `t = 185 days`, $R_e=3$.

$R_e$ is calculated by finding the largest eigenvalue from the next-generation matrix with entries $R_{ab}$.
```math
R_{ab} = \left( s^{(b)} + p(1-s^{(b)}) \right) \left( \frac{1}{\gamma}\overline{\nu}^{(a)}(0)\beta^{(a)}M_{ab} \right)
```
where:
- $s^{(a)}$ is the probability that an infected individual in age group $a$ develops symptoms
- $p$ is the infectiousness of an asymptomatic infected individual, relative to a symptomatic infected individual
- $1/\gamma$ is the mean infectious period
- $\overline{\nu}^{(a)}(0)$ is the average susceptibility of the population in age group $a$ to the new variant at the start of the simulation
- $\beta^{(a)}$ is the infection rate parameter, reflecting the susceptibility of individuals in age group $a$
- $M_{ab}$ is the mean daily number of contacts that an individual in age group $b$ has with an individual age group $a$


### Modelling the Transmission of the Variant

The probability that an individual is infected by the new variant is dependent on the force of infection and relative susceptibility, given by:
```math
P(i_\text{infected}) = 1 - \exp^{-\nu_i(t)\Lambda^{(a)}(t)}
```

The force of infection $\Lambda$ in an age group, $a$, $\Lambda^{(a)}$ is given by:
```math
\Lambda^{(a)}(t) = \beta^{(a)} \sum_{b=1}^{16} \frac{M_{ab}}{N^{(a)}} \left(I^{(b)} + pA^{(b)} \right)
```
where
- $\beta^{(a)}$, $M_{ab}$, and $p$ are defined as above
- $N^{(a)}$ is the number of individuals in age group $a$
- $I^{(b)}$ and $A^{(b)}$ are the numbers of individuals in group $b$ that are infectious symptomatic and asymptomatic, relatively

A 'susceptible' individual refers to individuals who are partially susceptible, where the level of susceptibility is determined by their immune status. The relative susceptibility of an individual is given by:
```math
\nu_i(t) = 1 - \text{max} \left[ f_1(\tau_1(t)), f_2(\tau_2(t)), f_3(\tau_3(t)) \right]
```
where each function $f_x(\tau_x(t))$ is a possible source of immunity for each individual, and $\tau_x(t)$ is the time since receiving this source of immunity, and where $x={1,2,3}$, represents vaccination with an existing vaccine, vaccination with a variant-adapted vaccine, and infection with the novel variant, respectively. 

A logistic relationship is assumed between the immunity level and the protection against infection with the novel variant and hospitalisation, where:
```math
f_x(\tau_x(t)) = \frac{1}{ 1 + \exp[ -k (\log_{10}(n_x) - \log_{10}(n_{50_m}) ) ]}
```
and
- $k$ is the shape parameter
- $n_{50_m}$ is the immunity level at which 50% protection is conferred, where $m={1,2}$ and represents infection and hospitalisation/death, respectively

The immunity levels, $n_x$, from each source of immunity are tracked individually and are modelled using a biphasic exponential decay function, to model the waning immunity seen in individuals given previous infection and vaccination:
```math
n_x(t) = n^0_x \frac{ \exp(\pi_1\tau_x(t) + \pi_2t_s) + \exp(\pi_2\tau_x(t) + \pi_1t_s) }{ \exp(\pi_1t_s) + \exp(\pi_2t_s) }
```
where
- $t_s$ is the period of switching between the fast and slow decays (days)
- $\pi_1$ and $\pi_2$ are rates for the initial period of fast or slow antibody decay, respectively (1/day)
- $n^0_x$ is the initial immunity level
  - $n^0_{\nu_1}$ is the maximum immune recognition following vaccination with an existing vaccine
  - $n^0_{\nu_2}$ is the maximum immune recognition following vaccination with a variant-adapted vaccine, which varies with vaccine efficacy, VE
  - $\text{VE} = \frac{n^0_{v_2}}{n^0_{v_1}}$
  - $n^0_{i}$ is the maximum immune recognition following infection


### Modelling Patient Behaviour Once Exposed

Once an individual is exposed:
- the latent period, or the time between when a person is exposed and when they become infectious, $t_L$ is drawn from a discretised gamma distribution
  - $L_l = \int_{l-1}^{l+1} (1 - |u-l|)g(u) du$
  - with $l$ days following exposure, chosen such that $l=1$ gives a valid distribution for $L_1$
  - the mean latent period is given as $1/\alpha$ 
- after the latent period is finished, a sample is taken to determine how long the patient is infectious. The infectious period, $t_I$, is drawn from a discretised gamma distribution
  - $I_l = \int_{l-1}^{l+1} (1 - |u-l|)g(u) du$ with
  - the mean infectious period is given as $1/\gamma$ 
  - the patient is also determined as either symptomatic or asymptomatic infectious, given as age-dependent probability $s^{(a)}$

If a patient is symptomatic infectious:
- a sample is taken to determine if they are hospitalised, $h_i(t)$
  - a time is sampled $t_H$ from a discretised Weibull distribution which determines the time they were hospitalised
- a further sample is then taken to determine if they die as a result $d^{(a)}$
  -  if so, a time is sampled $t_D$ from a discretised gamma distribution which determines the time they died following hospitalisation

Individuals who remain asymptomatic throughout infection and those who have an infectious period will only recover and transition to being susceptible after their infectious period. Individuals who die are removed from the population after time of death.