---
---


# Trading pipeline 

There’s many ways to translate ideas into trades in a repeatable, disciplined way. Here’s a simple and bullet proof one. The flow chart shows how data and hypothetical ideas flow into trade orders that are passed to a prime broker for execution. Below the chart you'll find details on most of the items.

The three signals / ideas:

- Reversal - a technical signal that trades against recent price trends, i.e. “buy low, sell high”
- Beta Timing - a complex beta timing signal that uses multiple data sources to time the market
- CLARITY - a one-off event signal that bets on passing of CLARITY act  

    note: these are oversimplified for demonstration


Architecture:

- single linux box, no external services
- everything written to disk in parquet, no db services
- orchestrate in cron with shell scripts for most all jobs
- streaming jobs managed with supervisor
- custody, leverage and execution through prime broker
- daily rebalances 


```mermaid
graph TB

%% =====================
%% Feature Engineering
%% =====================
subgraph FE["Feature Engineering"]
    direction LR

    MarketData["Market Data"]
    Returns["Returns"]
    SearchTrends["Search Trends"]
    NewsSentiment["News Sentiment"]
    Macro["Macro Conditions"]
    OnChain["On-Chain Exposure"]

    %% PB-sourced bundle (declare last)
    subgraph PB["Prime Broker Data"]
        direction TB
        ShortInventory["Short Inventory"]
        PBPositions["Positions"]
    end

    %% Invisible ordering constraint: push PB to the right/end
    OnChain ~~~ PBPositions
end

%% Style the PB-sourced nodes
classDef pb fill:#E6F0FF,stroke:#4C78FF,stroke-width:1px,color:#111;
class ShortInventory,PBPositions pb;

MarketData --> Returns
PBPositions --> Trades
OnChain --> Trades

%% =====================
%% Signals
%% =====================
subgraph CS["Signals"]
    BetaTiming["Beta Timing"]
    Reversal["Reversal"]
    Clarity["CLARITY"]
end

Returns --> BetaTiming
Returns --> Reversal
SearchTrends --> BetaTiming
NewsSentiment --> BetaTiming
Macro --> BetaTiming

%% =====================
%% Alpha + Trades
%% =====================
BetaTiming --> Alpha["Alphas"]
Reversal --> Alpha
Clarity --> Alpha

Alpha --> Trades["Trades"]
ShortInventory --> Trades
MarketData --> Trades

```


### Feature engineering 

generic, unopinionated, inputs to downstream processes

- each job is a script in `/code/features/...`  that writes new observations to `/data/features/...`
- jobs:
    - market data 
        - pulls from vendor like coingecko

        | date       | token | price | volume |
        |------------|-------|-------|--------|
        | 2026-02-03 | A     | 1     | 10     |
        | 2026-02-03 | B     | 5     | 12     |
        | 2026-02-03 | C     | 2     | 20     |

    - returns
        - derived from market data
        - specific returns remove effect of factors like “overall market”

        | date       | token  | style     | 1 day | 10 day | 20 day |
        |------------|--------|-----------|-------|--------|--------|
        | 2026-02-03 | market | total     | 0.08  | 0.00   | 1.60   |
        | 2026-02-03 | A      | total     | -0.10 | -0.30  | -0.80  |
        | 2026-02-03 | B      | total     | -0.02 | -0.70  | -1.40  |
        | 2026-02-03 | C      | total     | -0.08 | 0.50   | -1.80  |
        | 2026-02-03 | A      | specific  | 0.07  | -0.20  | 0.60   |
        | 2026-02-03 | B      | specific  | 0.08  | -0.60  | 0.80   |
        | 2026-02-03 | C      | specific  | 0.04  | 0.50   | 1.40   |
    - search trends
        - imagine something like google trends

        | date       | bitcoin | crypto |
        |------------|---------|--------|
        | 2026-02-03 | 86      | 40     |
    - news sentiment
        - pulls from publisher api
        - sentiment scorer applied to news filtered for keyword, category, etc

        | date       | source    | headline                 | score |
        |------------|-----------|--------------------------|-------|
        | 2026-02-03 | bloomberg | saylor underwater        | -0.5  |
        | 2026-02-03 | bloomberg | ai hires humans          | 0.25  |
    - macro conditions
        | date       | source | metric          | score |
        |------------|--------|-----------------|-------|
        | 2026-02-03 | fred   | spreads         | 1     |
        | 2026-02-03 | fred   | expected cuts   | 3     |
        | 2026-02-03 | fred   | vol             | 2     |


### Signals 

each is a standalone tradable idea that transforms upstream feature data into returns forecasts

- each job is a script in `/code/signals/...`  that writes to `/data/signals/...`, trained models cached to `/data/models/...`
- continuous signals
    - long running, always on, usually involves fitting a model to data
    - predict some version of returns, `y` , given some set of features, `X`
        - forecast horizon and signal holding period should be consistent
        - models range in complexity based motivating hypothesis and feature set
        - if modeling factor returns, e.g. “overall market” or “ai tokens”, forecasts must be translated into token-specific views
- event signals
    - discretionary, one-time events, less data-driven
    - a script may output returns forecasts given hand picked parameters based on
        - expected returns
            - this can be data driven, based on similar events in history
        - relevant universe
        - risk budget % (i.e. bet sizing)
- jobs:
    - Reversal
        - A simple transformation of past returns data, e.g. -1 * rolling window average

        | date       | token | y_hat (10 day specific) | X (10 day specific) |
        |------------|-------|-------------------------|---------------------|
        | 2026-02-03 | A     | 0.2                     | -0.2                |
        | 2026-02-03 | B     | 0.6                     | -0.6                |
        | 2026-02-03 | C     | -0.5                    | 0.5                 |



    - Beta Timing
        - A nonlinear model using transformations of input data to forecast overall market returns, e.g. GBM.fit(X, y)


        | date       | token  | y_hat (20 day total) | y (20 day total) | X (20 day total) | X (bitcoin) | X (crypto) | X (news sentiment) | X (spreads) | X (exp cuts) | X (vol) |
        |------------|--------|----------------------|------------------|------------------|-------------|------------|--------------------|-------------|--------------|---------|
        | 2026-02-03 | market | 0.1                  | 0.2              | 1.6              | 50          | -20        | -0.125             | 0.2         | 1            | -0.2    |

        translated into token speciific views:
        | date       | token | y_hat (20 day total) |
        |------------|-------|----------------------|
        | 2026-02-03 | A     | 0.1                  |
        | 2026-02-03 | B     | 0.1                  |
        | 2026-02-03 | C     | 0.1                  |


    - CLARITY
        - event signal thesis: legislation will pass with .75 prob, impact will be +10% return to DeFi tokens if passes, -5% if fails
            - expected return is (.75 * .1) + (.25 * - .05)
        - willing to allocate 1% of total risk to the bet 


        | date       | token | y_hat  |
        |------------|-------|--------|
        | 2026-02-03 | C     | 0.0625 |


### Alphas

the model’s aggregate returns forecast over the next period by token

- write to `/data/alphas/...`
- scale signal forecasts to reflect expected skill level over the next one day (rebalance horizon)
    - for continuous signals
        - e.g. regress `y` on `y_hat` scale by coefficient
        - divide rebalance horizon by forecast horizon
            - a 10 day signal is scaled down by .9 if strategy rebalances daily
    - for event signals, scale to target share of total risk budget
- with alphas scaled appropriately, simply sum together to get aggregate view
    - this ignores collinearity, varying skill by liquidity, or factor loading but it’s simplicity makes it very quick to add new signals to the model



| date       | token | y_hat (alpha) | y_hat (reversal) | y_hat (beta timing) | y_hat (clarity) |
|------------|-------|---------------|------------------|---------------------|-----------------|
| 2026-02-03 | A     | 0.09          | 0.01             | 0.08                |                 |
| 2026-02-03 | B     | 0.11          | 0.03             | 0.08                |                 |
| 2026-02-03 | C     | 0.075         | -0.025           | 0.08                | 0.02            |

### Trades 

the final output, possibly an excel file to pass to prime broker

- write to `/data/trades/...`
- using a portfolio construction tool
    - input:
        - alphas (our view of the future)
        - current positions:
            - prime broker custodied
            - on chain, aggregated to notional factor exposure, e.g. “1b value with 1.5 market beta”
        - short inventory, borrow costs, financing costs
        - token liquidity to estimate market impact
        - hyperparamers
            - penalties - risk level, trading cost, holding cost
            - constraints - leverage, net position, available short positions
    - output: trade list