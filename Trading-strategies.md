In ta4j, a **trading strategy** is a pair of rules designed to achieve a profitable return over a time series.

See the definition on Wikipedia: http://en.wikipedia.org/wiki/Trading_strategy

### Trading rules

Trading rules in ta4j are designed according to the [specification pattern](http://en.wikipedia.org/wiki/Specification_pattern). They can be combined and chained together using boolean logic.

Ta4j provides a set of basic rules. They are all implementations of the Rule interface.