calc_Volatility <- function(X_t, N)

***
##Description

Computes the estimated volatility serie of the data with and EWMA formula specified in the RiskMetrics document. (see reference or code for more detailed information).

More precisely estimates the 77th terms of the volatility serie and then compute all the other with a loop.

***

##Arguments

* X_t -> a timeSerie object with the returns
* N -> the number of observations