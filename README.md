# flex-pool-sim

**How much is a 1 MW / 2 MWh battery worth on French electricity markets,
and how much more does a pool of flexible assets earn?**

![Distribution of daily price spreads](report/figures/daily_spreads.png)

## Status
Work in progress (step 2 of 6: data exploration).

## Preliminary result
Using French day-ahead prices (15-min resolution, Dec 2025 – Nov 2026), one charge/discharge
cycle per day is profitable on every day of the year with 90 % round-trip efficiency.
A first rough estimate gives **≈ 73 k€ per MW per year** from day-ahead arbitrage alone
(perfect foresight, no degradation, no grid fees). This figure will be refined with
a linear program (step 3) and receding-horizon control (step 4).

## Roadmap
1. Scope and assumptions ✅
2. Data: ENTSO-E day-ahead prices and generation mix ✅ (in progress)
3. Single battery, perfect foresight (linear programming)
4. Realistic model: forecast errors (MPC) and degradation cost
5. Pool of heterogeneous assets (batteries, EVs), day-ahead + FCR
6. Technical note

## Run it
pip install -r requirements.txt
Add your ENTSO-E API token in a `.env` file: ENTSOE_API_KEY=...
Then open notebooks/01_exploration.ipynb