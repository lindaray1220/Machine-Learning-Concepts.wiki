

![imag
![image](https://user-images.githubusercontent.com/51871594/159051723-b69aa102-50f6-4ccd-9083-0aadf0e1ba3c.png)
e](https://user-images.githubusercontent.com/51871594/159051656-9a00ab81-b04f-4764-903a-50487ff62677.png)

The min value of K should be kept as 2 and the max value of K can be equal to the total number of data points. This is also called as Leave one out cross-validation
K = N/N*0.30
•	N = Size of data set
•	K = Fold
We can also choose 20% instead of 30%, depending on size you want to choose as your test set.
If data set size: N=1500; K=1500/1500*0.30 = 3.33; We can choose K value as 3 or 4
Large K value in leave one out cross-validation would result in over-fitting. Small K value in leave one out cross-validation would result in under-fitting.
high k => more computation time largely irrelevant


Ref
Multiple-k: Picking the number of folds for cross-validation
author: Ludvig Renbo Olsen
Abstract

When performing cross-validation, we tend to go with the common 10 folds (k=10). In this vignette, we try different number of folds settings and assess the differences in performance. To make our results robust to this choice, we average the results of different settings.   The functions of interest are cross_validate_fn() and groupdata2::fold().  
 
Contact the author at r-pkgs@ludvigolsen.dk 

Introduction
Does it matter?
Multiple-k repeated cross-validation
Creating folds
Performing cross-validation
Inspecting the effect of k
Class level results
https://cran.r-project.org/web/packages/cvms/vignettes/picking_the_number_of_folds_for_cross-validation.html