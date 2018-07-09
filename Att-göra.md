* [ ] Hantering av multipla aktier
* [ ] Jämförande visualisering av olika strategiers resultat
* [ ] Testdata för stängningspris:
* Sinus + no trend 
* Sinus + up trend
* Sinus + down trend
* [ ] Mätetal - Calmar Ratio
* [ ] Mätetal - Sharpe Ratio
* [ ] Mätetal - Total Return 
* [ ] Mätetal - Average Return 
* [ ] Mätetal - Annualized Returns
* [ ] Mätetal - Maximum Draw Down

* [ ] Generera/spara data till .csv baserat på teknisk indikator. Data ska användas som träningsdata till ML.


* [x] Jämförelsestrategi - Random: 
* vid varje tidssteg _t_ slumpmässigt BUY, SELL or HOLD.
* [x] Jämförelsestrategi - Naive: 
  * if close price at time _t_ > close price at time _t-1_ then BUY.
  * elif close price at time _t_ < close price at time _t-1_ then SELL.
  * else HOLD. 
* [x] Jämförelsestrategi - Buy&Hold

## blablablabla
Comparison with expert recommendations
Avanza, Nordnet, Google Finance, Bloomberg etc. all give buy/sell advice about future investments.
Get and save recommendation data from different sites
Use saved data as input to ML-algo in order to determine if and to what extent the recommendations are good. 
Saved data to be used as input data for ML algo.
save indicators and all other input data (i.e. stock data feed(s), forex, oil, etc.) to one single csv-file.


