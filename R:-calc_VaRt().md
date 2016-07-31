# 	compute Value at Risk under Student's t distr Hypotesis (Var), if VaR==FALSE compute Expected Shortfall
#


#first define the density function for student's t
funzDens<- function(x,me,ds,nu)
{
  out<- 1/ds*dt((x-me)/ds,nu)
  out
}
   
calc_VaRt <- function(Serie,conf,VaR,s_startdate,s_enddate,init=c(0,1,1))