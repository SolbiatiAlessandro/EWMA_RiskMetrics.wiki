#R-Code

The R-Code section is the core of the Software, here is implemented the computational part.
Up to now there are 5 sub-functions and 1 main function.

The general algorithm is implemented in the main.R file, in the EWMA_RiskMetrics() function. It proceeds as follow:

***

1. Given a serie of historical data calculate its **returns()**

2. Compute the returns’ conditioned volatility with the EWMA formula –> **calc_Volatility()**

3. VaR_Z estimations from volatility with 3 different methods -> **calc_VaR(np / norm /t)**

4. Compute conditioned VaR serie from VaR_Z

5. Backtesting -> **exe_backtesting()** on the estimated VaR

6. Output VaR and test’s p-value 