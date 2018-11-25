### What is Robest?

  Robest (Robust estimators) is a C++ library which includes a group of iterative methods (RANSAC family) for estimating the parameters of some geometric shapes mathematical models computed from a given dataset of points that corresponds a particular geometric shape. An important feature of these estimation methods is their accuracy and robustness, since they allow to solve one of the main problems that arises when estimating a geometric shape. Namely, they allow maintaining the efficiency of calculations despite the presence of outlying points and noise in the data.

### How Robest works?

  The library is based on the RANSAC family algorithms operating principle, such as Least Median Squares Estimation (LMedS) or M-Estimator Sample Consensus (MSAC). RANSAC (Random Sample Consensus) is the progenitor of all these methods, and his principle is underlying these of the rest, and can be divided into two steps:
 1. *In the first step*, a sample subset containing minimal data items is randomly selected from the input dataset. A fitting model and the corresponding model parameters are computed using only the elements of this sample subset.
 2. *In the second step*, the algorithm checks which elements of the entire dataset are consistent with the model instantiated by the estimated model parameters obtained from the first step. A data element will be considered an outlier if it does not fit the fitting model instantiated by the set of estimated model parameters within a certain error threshold that defines the maximum deviation attributable to the effect of noise.

  The set of inliers obtained for the fitting model is called consensus set. The RANSAC’s algorithms will iteratively repeat the above two steps until the obtained consensus set has enough inliers in a
certain iteration.

  User-defined input parameters may vary depending on the method, but in general the minimum set of parameters is as follows:

-  	Source data set
-  	Function that allows to calculate model parameters from a set of data from N points
-  	Loss function of the correspondence points of the obtained model
-  	Threshold for the loss function
-  	Number of the algorithm iterations  	

### Where Robest can be used?

  Algorithms of the RANSAC family are often used in computer vision, for example, for the simultaneous solution of the matching problem and the evaluation of the fundamental matrix associated with a pair of stereo cameras. In addition, due to their ability to detect outliers in the data, they can also be used in statistical tasks.

