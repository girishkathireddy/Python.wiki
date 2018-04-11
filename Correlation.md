## Correlation  
- Coorelation is obtained by normalizing covariance by the standard deviation. This is particularly useful when the variables ( xx  and  yy ) are on different scales.
## Correlation Matrix
```
corr_mat = [[ corr_xx,  corr_xy ],[ corr_yx,   corr_yy]]
```

# using numpy
```
D = np.array([ [0.1, 0.3, 0.4, 0.8, 0.9],
               [5.5,  3.0, 2.6,  2.4, 1.2]
             ])
print( np.corrcoef(D) ) 
```