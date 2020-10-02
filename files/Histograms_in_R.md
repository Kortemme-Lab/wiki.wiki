---
title: Histograms in R
permalink: /Histograms_in_R/
---

R \#\#\# run R (make sure X display is active) foo &lt;- read.table(“score_rmsd_all.out”) \#\#\# read data into data frame hist(foo\[,3\], 20, xlab=“Score”) \#\#\# make histogram of all rows, 3rd column, with 30 bins

pdf(“myplot.pdf”) \#\#\# write plot to pdf file dev.off() \#\#\# turn off writing future plots to pdf file