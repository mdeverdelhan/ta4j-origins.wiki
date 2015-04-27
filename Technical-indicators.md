Technical indicators are used to analyze short-term price movements and to help identify good entry and exit points for the stock. They provide metrics whose values are derived from a time series or other indicators.

About technical indicators:

  * [Wikipedia's article on Technical indicators](http://en.wikipedia.org/wiki/Technical_indicator)
  * [Investopedia's definition](http://www.investopedia.com/terms/t/technicalindicator.asp)

In ta4j, all technical indicators implement the `Indicator` interface.

### Title

TODO

### Caching mechanism

Some indicators need recursive calls and/or values from the previous ticks in order to calculate their last value. For that reason, a caching mechanism has been implemented for all the indicators provided by ta4j.

**Warning!** If a maximum tick count has been set for the related time series, then the results calculated for evicted ticks are evicted too. They also cannot be recomputed since the related ticks have been removed. That being said, moving time series should not be used when you need to access long-term past ticks.
