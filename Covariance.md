## Covariance 
Covariance of two random variables measures how the two variables move together. If they move in the same direction the covariance is positive and if they move in opposite direction the covariance is negative.
```
  X = np.random.rand(50)
  Y = np.random.rand(50)
  np.cov(X,Y)
```
## Covariance Matrix 
```
cov_mat = [[ cov_xx,  cov_xy ],[ cov_yx,   cov_yy]]
D = np.array([ [0.1, 0.3, 0.4, 0.8, 0.9],
               [5.5,  3.0, 2.6,  2.4, 1.2]
             ])      
np.cov(D, ddof=1)
```	