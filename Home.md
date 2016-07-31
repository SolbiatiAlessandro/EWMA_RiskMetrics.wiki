# EWMA-RiskMetrics() project - DOCUMENTATION

An implementation on R of the EWMA filter for volatility by RiskMetrics™ (JPMorgan &amp; Reuters 1996)
This software use RiskMetrics™ volatility model to compute the risk associated with and asset's return.

Website of the project https://solbiatialessandro.github.io

The project is mainly divided in two parts
* [**R-code**](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/R-Code) : it's the core of the software, basically is the "computation" part
* [**Utility**](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/Utility) : it's the usage-oriented part of the software, includes all the utilities to make the computations happening

Here is a list of all the functions of the software

***

## R-code
* [R: calc_VaRnorm()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/R:-calc_VaRnorm())
* [R: calc_VaRnp()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/R:-calc_VaRnorm())
* [R: calc_VaRt()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/R:-calc_VaRt())
* [R: calc_Volatility()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/R:-calc_Volatility())
* [R: exe_backtesting()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/R:-exe_backtesting())
* [R: EWMA_RiskMetrics()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/R:-EWMA_RiskMetrics())

##Utility
* [U: getprice()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/U:-getprice())
* [U: pvs_mat()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/U:-pvs_mat())
* [U: max_pv()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/U:-max_pv())
* [U: study()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/U:-study())
* [U: display_study()](https://github.com/SolbiatiAlessandro/EWMA-RiskMetrics/wiki/U:-display_study())