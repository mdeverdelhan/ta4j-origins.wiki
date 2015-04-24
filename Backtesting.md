Backtesting is the main use case of ta4j.

In financial analysis, backtesting seeks to estimate the performance of a strategy if it had been employed during a past period.

More on Wikipedia: http://en.wikipedia.org/wiki/Backtesting

Once you constructed your time series and your trading strategy, you can backtest the strategy by just calling:

```java
TimeSeries series = ...
Strategy myStrategy = ...
TradingRecord tradingRecord = series.run(myStrategy);
```

You get a `TradingRecord` object which is the record of the resulting trading session.
By providing different strategies to the `TimeSeries#run(Strategy)` method, you get different `TradingRecord` objects and you can compare them according to analysis criteria.

### Analyzing strategies

Let's assume you backtested `strategy1` and `strategy2` over a `series`. You get two `TradingRecord` objects: `record1` and `record2`.

In order to get the profitability ratio of each strategy you have to give those records to an analysis criterion:

```java
AnalysisCriterion criterion = new TotalProfitCriterion();
criterion.calculate(series, record1); // Returns the result for strategy1
criterion.calculate(series, record2); // Returns the result for strategy2
```

If you just want to get the best strategy according to an analysis criterion you just have to call:

```java
Strategy bestStrategy = criterion.chooseBest(series, Arrays.asList(strategy1, strategy2));
```
