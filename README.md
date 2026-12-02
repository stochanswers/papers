# List of papers

## Epidemiology

[Epidemic modelling for children](https://zenodo.org/records/23120076)

<details>
<summary>Abstract</summary>
The dynamics of epidemics are poorly understood with, typically, the general population parroting the exponential growth model of Malthus that was debunked by Darwin. Statistical modelling by Farr had already shown that was not the case for epidemics, the subsequent ordinary differential equations of the standard SIR model of Kermack & McKendrick made that explicit. There are stochastic extensions to that latter model, there are also other stochastic models with different average reproduction rates which haven't supplanted the standard model. All these models, quantitative and qualitative, require somewhat more Mathematical ability than that required by the model of Malthus. Here we show that a game of tag, an agent-based model, averages to the standard model corrected to meet the definition of the basic reproduction rate by using basic probability theory. This model is easily explainable to children and can also be viewed as a game of cards. It also supplants numerous stochastic models that cannot match its reproduction rate. Apart from being stochastic it is trivially extensible to animal social networks where a comparison can be made to flattening the curve. The use of sparse graphs also allows for modelling the geographic spread of an epidemic.
</details>

[A teachers guide to the modelling of epidemics](./epiteach.pdf)

## Nuclear

[The Hypergeometric and Neutron probability distributions](https://zenodo.org/records/24755519)

<details>
<summary>Abstract</summary>
The Neutron probability distribution is a discrete probability distribution with finite support that is typically skewed. Tables of such distributions for spontaneous and induced fission were fitted by the Hypergeometric distribution.
</details>

## Affine returns

[Affine returns on Bernoulli trials in finance](./affine.pdf)

<details>
<summary>Abstract</summary>
Offset returns of stock price movements were used to model the Paris Bourse in
1900. This first Mathematical model of Brownian motion
was superseded by Geometric Brownian motion in
the 1960s. i.e. the normal distribution was replaced by the log-normal and
offset returns by linear returns. The market crash
of 1998 caused the latter model to be questioned. This paper extends the model
to affine returns, matching the average behaviour seen on the S&P 500
to calculations from averages of the daily ups and downs along with their
probabilities. i.e. expected behaviour to noise.
Affine returns lead to a mixture distribution consisting of two components -
the log-normal distribution and one other which looks like the logit-normal
distribution scaled from [0, 1] to some other finite support.
For the shrinking case it was shown that the distribution was not
parameterisable.
</details>

[The affine growth of NBA players and other adults](./nba_heights.pdf)

<details>
<summary>Abstract</summary>
The heights of NBA players form a skewed distribution rather than follow the
normal distribution as the textbooks suggest. There has long been disquiet
around whether the normal is the appropriate distribution with some authors
using the log-normal instead. For Bernoulli trials offset returns are
approximated by the normal distribution, linear returns by the log-normal and
it has been recently shown affine returns may be approximated by an
appropriately scaled logit-normal distribution.
A good fit for the heights of the NBA players is performed by this latter
distribution whose parameters are derived using a mixture of Maximum Likelihood
Estimation and a grid search. Fitting adult heights of the general population
is also undertaken.
</details>

[The affine growth of river heights](./river_heights.pdf)

<details>
<summary>Abstract</summary>
River heights form a skewed distribution which is variously fit by the
log-normal, Gamma, Generalized Extreme Value, Weibull and Pareto distributions.
For Bernoulli trials it has been recently shown affine returns may be
approximated by an appropriately scaled logit-normal distribution.
A good fit for some of the river heights is performed by this latter
distribution whose parameters are derived using a mixture of Maximum Likelihood
Estimation and a grid search.
</details>

[The affine growth of hurricane speeds](./hurricanes.pdf)

<details>
<summary>Abstract</summary>
Hurricane strengths form a skewed distribution which is variously fit by the
Weibull or log-normal distributions.
For Bernoulli trials it has been recently shown affine returns may be
approximated by an appropriately scaled logit-normal distribution.
A reasonable fit for some of the hurricane strengths is performed by this latter
distribution whose parameters are derived using a mixture of Maximum Likelihood
Estimation and a grid search.
</details>


[The affine growth of wave heights](./waves.pdf)

<details>
<summary>Abstract</summary>
Wave heights in oceanography are modelled using the Rayleigh, Weibull,
Generalized Gamma and log-normal distributions.
For Bernoulli trials it has been recently shown affine returns may be
approximated by an appropriately scaled logit-normal distribution.
A good fit for some of the river heights is performed by this latter
distribution whose parameters are derived using a mixture of Maximum Likelihood
Estimation and a grid search.
</details>

[The affine growth of wealth](./wealth.pdf)

<details>
<summary>Abstract</summary>
Economists fit both the log-normal and Pareto distributions to wealth depending
on whether they are on the right tail or not.
For Bernoulli trials it has been recently shown affine returns may be
approximated by an appropriately scaled logit-normal distribution.
A good fit for some of the wealth statistics is performed by this latter
distribution whose parameters are derived using a mixture of Maximum Likelihood
Estimation and a grid search.
</details>


[The affine growth of insurance premiums](./insurance.pdf)

<details>
<summary>Abstract</summary>
Insurance premiums are modelled using the log-normal, Pareto, Gamma and Weibull
distributions.
For Bernoulli trials it has been recently shown affine returns may be
approximated by an appropriately scaled logit-normal distribution.
A good fit for some of the premiums is performed by this latter
distribution whose parameters are derived using a mixture of Maximum Likelihood
Estimation and a grid search.
</details>

## Turbulence

[A discrete stochastic model of turbulence](./decay.pdf)

<details>
<summary>Abstract</summary>
Direct Numerical Simulation of the decay of isotropic turbulence was
performed using a discrete stochastic model adapted from Molecular Dynamics.
Although resulting in the expected power law the resulting exponent was extreme.
</details>

[Wall functions and Reynolds stress models](./wallrsm.pdf)

<details>
<summary>Abstract</summary>
The Reynolds stress models of Launder, Reece and Rodi and of Speziale, Sarkar
and Gatski are analysed in the context of proportional wall functions for the
individual Reynolds stresses. The analysis shows an inconsistency between the
models and the wall functions. i.e. Both cannot be true.
</details>

[The modelling of axisymmetric turbulence](./rsm.pdf)

<details>
<summary>Abstract</summary>
The solution space for anisotropic turbulence is bounded on two sides by what
is known as axisymmetric turbulence.
It is shown that, for such turbulence, a basis needs only two terms -
the Kronecker delta and the anisotropy tensor since the square of the latter is a
linear combination of the other two.
This type of turbulence also has a fixed
relationship between the second and third invariants of the anisotropy tensor
which can be simplified to derive a constraint equation for one-dimensional shear
flows.
The subsequent derivation of a model which satisfies this constraint equation is only
partially successful but raises multiple issues with the Reynolds stress models
shipped with commercial software and with some instances of DNS data.
</details>

## Probability theory

[A Quartic Exponential approximation to the Hypergeometric distribution](./quartic.pdf)

<details>
<summary>Abstract</summary>
The Hypergeometric distribution is a, potentially, asymmetric distribution that,
at scale, is typically approximated by the Normal distribution. Numerical
differentiation shows that the Quartic Exponential distribution can account for
the asymmetry. Such a distribution was constructed using the Stirling
approximation, however testing showed that this only approximated the 
corresponding Hypergeometric distribution to about the same extent as a Normal
distribution.
</details>

## Traffic modelling

[Agent-based modelling of road traffic congestion at scale](./traffic.pdf)

<details>
<summary>Abstract</summary>
Three different Agent-based models of traffic flow were evaluated:
Nagel-Schreckenberg, constant speed and a multinomial distribution.
They were all implemented on an analogue computer. i.e. a Monopoly board.

Subsequent digital computer simulations performed at scale produced data that
was analysed.
The fundamental diagram for Nagel-Schreckenberg did not appear to relate to
real world data whereas the constant speed model matches that of Daganzo.
The multinomial model resulted in a smoothed version of the fundamental diagram
for constant speed and, due to congestion, the local speeds had a truncated
Quartic Exponential distribution. Distributions for local densities and momenta
were not categorised.
</details>

## Democracy

[Rebalancing First Past The Post voting](./fptp.pdf)

<details>
<summary>Abstract</summary>
The results of the UK General Election of 2024 resulted in the Labour party
gaining 63% of the seats with only 34% of the vote leading to calls for
electoral reform.
The First Past The Post (FPTP) voting system that delivered this result has
been in use since the Middle Ages and was challenged by referendum in 2011 when
it beat the Alternative Vote system by 68% to 32%.
This paper presents a variation on FPTP in which only the seats with the
largest votes are awarded to what would have been the winning party up to the
level of their vote share. The remaining seats are then divided based on how
many spare votes there are in neighbouring seats.
</details>
