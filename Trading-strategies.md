### Trading rules

Trading rules in ta4j are designed according to the [specification pattern](http://en.wikipedia.org/wiki/Specification_pattern). They can be combined and chained together using boolean logic:

```java
Rule entryRule = new CrossedUpIndicatorRule(shortSma, longSma)
    .or(new CrossedDownIndicatorRule(closePrice, Decimal.valueOf("800")));
```

Ta4j provides a set of basic rules. They are all implementations of the Rule interface and they can be used to build both entry and exit rules.

```java
Rule exitRule = new CrossedDownIndicatorRule(shortSma, longSma)
    .or(new StopLossRule(closePrice, Decimal.valueOf("3")))
    .or(new StopGainRule(closePrice, Decimal.valueOf("2")));
```

### Trading strategies

A trading strategy is just a pair of rules designed to achieve a profitable return over a time series. It is made of an entry rule and an exit rule.

```java
Strategy myStrategy = new Strategy(entryRule, exitRule);
```

It can be backtested over a time series:

```java
TimeSeries series = ...
TradingRecord tradingRecord = series.run(myStrategy);
```

Or used for live trading, as we made in the examples.

See the definition on Wikipedia: http://en.wikipedia.org/wiki/Trading_strategy