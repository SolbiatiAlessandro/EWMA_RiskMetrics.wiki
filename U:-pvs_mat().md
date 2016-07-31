#	pvs_mat() : computes pvalues matrix
#	rows: confidence level (0.9,0.95,0.99,0.995) 
#	cols: usage (1,2,3)
#
#	Usage:
#		my_matrix=pvs_mat(IBM,"start_date","end_date")
#		my_matrix
#

pvs_mat <- function(serie,start,end){