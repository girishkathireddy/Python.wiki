## Chebyshev's inequality
- There are no more than  1/(k^2) of a given distribution that are more than  k standard deviations away from the mean.
		 
```
			X = np.random.randint(100, size=20)
			print (X)
			xm = np.mean(X)
			k = np.sqrt(2)
			#k = 1.2
			dist = k*np.std(X,ddof=1) # k standard deviation
			print(dist)
			val_out = [x for x in X if abs(x - xm) >= dist]
			print ('Number of values greater than ', k, 'standard deviations away from the mean:', val_out)
			print ('Chebyshev\'s inequality hold for X:', float(len(val_out))/len(X), '<', 1/k**2)
			output:
			[61 90 96 90 74 64 82 53 16 26 26 29 74 27 84 57  5  8 21 29]
			42.7536394265
			Number of values greater than  1.41421356237 standard deviations away from the mean: [96, 5]
			Chebyshev's inequality hold for X: 0.1 < 0.5
```