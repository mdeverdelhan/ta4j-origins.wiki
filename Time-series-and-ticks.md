A `TimeSeries` contains the aggregated data of a security/commodity into fixed intervals. Each interval ending is represented by a Tick.

A `Tick` contains aggregated data of a security/commodity during a time period. "Aggregated" means that the Tick object does not contain direct exchange data. It merges all the orders operated during the time period and extract:

  * an open price
  * a high price
  * a low price
  * a close price
  * a volume

A Tick is the basic building block of a TimeSeries. Then the time series is used for backtesting or live trading.

### Time series for backtesting

In order to backtest a strategy you need to fill a time series with past data. To do that you have to load each tick of your period and give your list of ticks to your time series.

```java
DateTime endTime = DateTime.now();
List<Tick> ticks = Arrays.asList(
    new Tick(endTime, 105.42, 112.99, 104.01, 111.42, 1337),
    new Tick(endTime.plusDays(1), 111.43, 112.83, 107.77, 107.99, 1234),
    new Tick(endTime.plusDays(2), 107.90, 117.50, 107.90, 115.42, 4242),
    //...
);
TimeSeries series = new TimeSeries("my_2014_series", ticks);
```

[Those examples](Usage examples#time-series-loading) show how to load time series in order to backtest strategies over them.

### Time series for live trading

TODO