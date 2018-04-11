## Variance
- A large variance indicates that the data is spread out; a small variance indicates it is clustered closely around the mean.	
- ref: https://stackoverflow.com/questions/27600207/why-does-numpy-std-give-a-different-result-to-matlab-std
- np.var(X, ddof=1) # if ddof=1 it will divide x by n-1, if ddof=0 it will divide by n-0
		 
## Standard deviation		
- Basically, a small standard deviation means that the values in a statistical data set are close to the mean of the data set, on average, and a large standard deviation means that the values in the data set are farther away from the mean, on average. 
- It helps to estimate probablities using Chebyshev's inequality
- np.std(X,ddof=1)	