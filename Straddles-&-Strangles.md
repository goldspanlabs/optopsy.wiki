## Straddles
`optopsy.straddles(data, dte_interval=7, max_entry_dte=180, exit_dte=0, otm_pct_interval= 0.05, max_otm_pct=1, min_bid_ask=0.05, side=None, drop_nan=True, raw=False)`

Generate combinations of straddles on the specified dataset.

**Parameters** 

* **data** (_pandas.DataFrame, required_): Pandas DataFrame containing the data to generate calls strategies for
* **dte_interval** (_int, default: 7_): An integer representing the exit 'days to expiration' to group generated strategies by
* **max_entry_dte** (_int, default: 180_): An integer representing the max days to expiration on entry to consider
* **exit_dte** (_int, default: 0_): An integer representing the days to expiration on exit, defaults to exit on expiration date
* **otm_pct_interval** (_float, default: 0.05_): A percentage numeral representing the OTM percent to group generated strategies by. _(formula: (strike - underlying price) / strike)_
* **max_otm_pct** (_float, default: 1.00_): Maximum OTM percentage to consider when generating strategy
* **min_bid_as** (_float, default: 0.05_): The smallest bid/ask price to consider on entry. This is generally the price at which the option is considered worthless
* **side** (_str, default: "None"_): The side of the strategy to return in output. Possible values are `"long", "short"`
* **drop_nan** (_bool, default: True_): Remove rows where NaN were returned, likely due to insufficient data 
* **raw** (_bool, default: False_): Return generated trades without grouping by dte_interval and otm_pct_interval. Use this flag to return trades only.


***

## Strangles
`optopsy.strangles(data, dte_interval=7, max_entry_dte=180, exit_dte=0, otm_pct_interval= 0.05, max_otm_pct=1, min_bid_ask=0.05, side=None, drop_nan=True, raw=False)`

Generate combinations of strangles on the specified dataset.

**Parameters** 

* **data** (_pandas.DataFrame, required_): Pandas DataFrame containing the data to generate calls strategies for
* **dte_interval** (_int, default: 7_): An integer representing the exit 'days to expiration' to group generated strategies by
* **max_entry_dte** (_int, default: 180_): An integer representing the max days to expiration on entry to consider
* **exit_dte** (_int, default: 0_): An integer representing the days to expiration on exit, defaults to exit on expiration date
* **otm_pct_interval** (_float, default: 0.05_): A percentage numeral representing the OTM percent to group generated strategies by. _(formula: (strike - underlying price) / strike)_
* **max_otm_pct** (_float, default: 1.00_): Maximum OTM percentage to consider when generating strategy
* **min_bid_as** (_float, default: 0.05_): The smallest bid/ask price to consider on entry. This is generally the price at which the option is considered worthless
* **side** (_str, default: "None"_): The side of the strategy to return in output. Possible values are `"long", "short"`
* **drop_nan** (_bool, default: True_): Remove rows where NaN were returned, likely due to insufficient data 
* **raw** (_bool, default: False_): Return generated trades without grouping by dte_interval and otm_pct_interval. Use this flag to return trades only.