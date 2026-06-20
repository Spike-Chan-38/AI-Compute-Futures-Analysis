At the beginning of this project, CME group and Silicon Data had just recently (16 minutes ago as im writing this) announced a partnership to launch "compute futures".
Link: https://www.bloomberg.com/news/articles/2026-05-12/cme-to-create-futures-market-for-computing-power-backing-ai

Historically, major derivative markets emerge when there is large capital investment, significant uncertainty in future price (typically needs to be significant enough to justify the existence of a futures market) or when participants need forward visibility

A few examples (produced from ChatGPT) of the emergence of specific futures

| Underlying        | Why futures emerged                           |
|-------------------|-----------------------------------------------|
| Oil               | Airlines/refiners needed price certainty      |
| Electricity       | Utilities needed hedging                      |
| Interest rates    | Banks needed duration/rate hedging            |
| Semiconductors    | Supply chain pricing risk                     |
| Freight/shipping  | Logistics uncertainty                         |
| Carbon credits    | Regulatory exposure                           |

Similarly, the logic that that AI infrastructure ahs become economically large enough that firms need hedging instruments is one of the strongest confirmations that AI compute is transitioning from a technology (in its infancy) to an industrial input commodity. It is also justification that the underlying asset has become systemically important. However, futures market can ALSO legitimize sepculative manias, when a market gains standardized contracts, clearing, liquidity and institutional participation capital floods in more easily. This has happened in a number of historical crisis as well (examples generated using chatgpt - shown below)

Happened with:
- Mortgage derivatives pre-2008
- Crypto futures
- Volatility Products
- Commodity supercycles

So Compute futures could indeed increase leverage, financialize AI infrastructure, attract speculative capital and EVEN reinforce overinvestment.

Therefore, if compute futures become highly liquid and heavily speculative, then:
- leverage enters the ecosystem
- forward expectations detach from fundamentals
- pricing becomes reflexive
- "AI compute" becomes a tradable macro asset class
Which may cause us to see "bubble-like" dynamics


Therefore, as someone who has a strong innate sense of curiosity, I have embarked on a journey (quantitative study) to explore whether we can quantitatively assess whether newly launched futures contracts become viable/sustainable. I will do this assessment using a number of proxy contracts, focusing on those that are namely novel in nature (since underlying compute has yet to show evidence that it should be seen as a commodity)


Using historical analogues (shown below) as proxies, we can utilize historical data to explore if 


| Contract                   | Why useful                                   | First Launched  |
| -------------------------- | -------------------------------------------- |-----------------|
| Bitcoin futures (CME 2017) | New speculative tech asset                   | December 18 2017
| Ether futures              | Institutionalization of emerging tech        |
| Weather derivatives        | Novel/non-traditional underlying             |
| Electricity futures        | Infrastructure-linked commodity              |
| EUA Futures                | Policy-driven emerging asset                 |
| Freight futures            | Difficult-to-standardize underlying          |
| Volatility futures (VIX)   | Abstract/derived underlying                  |
| Uranium futures            | Thin institutional niche                     | May 7 2007
| Emissions markets          | Financialization of industrial externalities |



More detailed explainations on why the specific futures contracts are good proxies to the AI Compute Futures



## EUA Futures (CFI2Zc1)
European Union Allowance (EUA) Futures represent the right to emit 1 metric tonne of CO2-equivalent under the EU ETS (Emissions Trading System)

| Feature                                       | EUA Futures             | Hypothetical AI Compute Futures |
| --------------------------------------------- | ----------------------- | ------------------------------- |
| Artificially scarce underlying                | Yes (allowances capped) | Yes (GPU/compute constrained)   |
| Policy/regulatory influence                   | Very high               | Likely high                     |
| Hybrid physical-financial market              | Yes                     | Likely yes                      |
| Dominated by institutional participants early | Yes                     | Likely yes                      |
| Strong speculative participation              | Yes                     | Likely yes                      |
| Immature price discovery in early years       | Yes                     | Likely yes                      |
| Futures dominate spot discovery               | Yes                     | Likely yes                      |
| Narrative-driven adoption cycle               | Yes                     | Yes                             |

## Feature Research: Survival Analysis and Market Microstructure Evolution

### Main Research Question

What characteristics distinguish successful novel futures contracts from failed or niche contracts during their first 24 months?

The core goal is to explore which early observable features best predict whether a newly launched futures contract survives for at least 3 years.

### 1. Survival Analysis

Survival analysis treats each futures contract as an asset whose "survival" can be measured over time after launch.

Death can be defined as either:

- Volume falls below a chosen threshold after 3 years. A possible threshold is 50% of initial trading volume.
- Open interest falls below a chosen threshold for 6 consecutive months.

Potential features:

- Launch volume growth slope: estimate `log(V_t) = alpha + beta t` over the first 60-90 trading days, where `beta` is the feature.
- Early volume: percentage deviation from initial trading volume.
- Macro regime: this can potentially be modeled using a hidden Markov model.
- Underlying asset volatility: standard deviation of underlying returns.

### 2. Diffusion Models

Ignore for now.

### 3. Market Microstructure Evolution

Market microstructure evolution focuses on whether a new futures contract becomes more stable, liquid, and tradeable after launch.

Potential features:

- Volatility decay.
- Liquidity stabilization.
- Volume stabilization.
- Open interest persistence.
- Bid-ask spread compression, if spread data is available.
- Roll liquidity development across contract maturities, if contract-level data is available.

The survival analysis and market microstructure evolution studies are now split into separate notebooks:

- `notebooks/survival_analysis.ipynb`
- `notebooks/market_microstructure_evolution.ipynb`
