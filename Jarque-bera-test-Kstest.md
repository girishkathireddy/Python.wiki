## jarque bera test/kstest

- jarque bera test whether sample data have the skewness and kurtosis matching a normal distribution
- Samples from a normal distribution have an expected skewness of 0 and an expected excess kurtosis of 0
### jarque test 
```
_, pvalue = stats.jarque_bera(returns)  # testing normality
pvalue  # typical pvalue > 0.05 indicates likely normal, works  for number of samples > 2000
```

### kstest
```
_, pvalue = stats.kstest(returns, 'norm')
print(pvalue) # > 0.05 most likely normal
```