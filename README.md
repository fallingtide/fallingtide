<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/fallingtide/fallingtide/main/assets/profile-mobile.svg">
  <img src="https://raw.githubusercontent.com/fallingtide/fallingtide/main/assets/profile.svg" alt="Jing (Jesse) Wang · Quantitative Finance and Machine Learning" width="100%">
</picture>

I’m Jesse. I build models in **C++ and Python** to study how markets react to earnings, when to exercise options and how forecasts hold up in trading simulations.

## Selected projects

### [Russell 3000 earnings event study](https://github.com/fallingtide/earnings-event-study) · C++17

Our team grouped stocks by their Q2 2026 earnings surprises within each sector. We measured returns against the Russell 3000 ETF (IWV) using 1,000 bootstrap samples per group. For after-close releases, the next trading session was day zero.

[Event windows](https://github.com/fallingtide/earnings-event-study/blob/main/src/Stock.cpp) · [Bootstrap estimates](https://github.com/fallingtide/earnings-event-study/blob/main/src/Bootstrap.cpp) · [Offline tests](https://github.com/fallingtide/earnings-event-study/blob/main/tests/event_study_test.cpp)

### [American put options](https://github.com/fallingtide/quant-finance-lab/tree/main/american-put) · Q-learning

How much does it cost to exercise at the wrong time? In the seeded demo, the agent estimated a price of **3.25**. Its exercise decisions were worth **4.83** on the binomial tree, compared with **9.62** for optimal exercise.

[Python demo](https://github.com/fallingtide/quant-finance-lab/blob/main/american-put/demo.py) · [Policy evaluation](https://github.com/fallingtide/quant-finance-lab/blob/main/american-put/option_policy_analysis.py) · [Tree benchmark](https://github.com/fallingtide/quant-finance-lab/blob/main/american-put/tree_model.py)

### [AAPL return forecasting](https://github.com/fallingtide/applied-ml-lab/tree/main/return-forecast) · Time series

In my 2024 backtest, a GRU strategy returned **−3.42%** when it traded at the next open. Waiting one more day changed the return to **+15.73%**. Buy and hold beat both at **+34.39%**.

[Model training](https://github.com/fallingtide/applied-ml-lab/blob/main/return-forecast/train_pipeline.py) · [Trading rules](https://github.com/fallingtide/applied-ml-lab/blob/main/return-forecast/strategy_model.py) · [Recorded results](https://github.com/fallingtide/applied-ml-lab/blob/main/return-forecast/historical_results.json)

## More experiments

- **[ETF rotation](https://github.com/fallingtide/bootcamp_Jesse_Wang/tree/main/project)** · I tested how extreme returns and a shorter evaluation period affected a five-fund momentum strategy’s Sharpe ratio.
- **[Bankruptcy prediction](https://github.com/fallingtide/applied-ml-lab/tree/main/bankruptcy)** · This simulation compares alert thresholds when a missed bankruptcy costs five times as much as a false alarm.
- **[Hedge selection](https://github.com/fallingtide/applied-ml-lab/blob/main/hedge-selection/demo.py)** · The model chooses a hedge basket using past observations, then measures residual volatility in the next period.
- **[Ship detection](https://github.com/fallingtide/applied-ml-lab/tree/main/ship-detection)** · A small CNN correctly classified 395 of 400 satellite tiles in a random test split. Performance at new ports remains untested.

---

**中文索引** · [财报事件研究](https://github.com/fallingtide/earnings-event-study) · [美式期权定价](https://github.com/fallingtide/quant-finance-lab/tree/main/american-put) · [机器学习实验](https://github.com/fallingtide/applied-ml-lab) · [ETF 轮动](https://github.com/fallingtide/bootcamp_Jesse_Wang/tree/main/project)
