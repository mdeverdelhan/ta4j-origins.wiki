A `TimeSeries` contains the aggregated data of a security/commodity into fixed intervals. Each interval ending is represented by a Tick.

A `Tick` contains aggregated data of a security/commodity during a time period. "Aggregated" means that the Tick object does not contain direct exchange data. It merges all the orders operated during the time period and extract:

  * an open price
  * a high price
  * a low price
  * a close price
  * a volume

A Tick is the basic building block of a TimeSeries. Then the time series is used for backtesting or live trading.

### Time series for backtesting

TODO

### Time series for live trading

TODO