# Usefull pieces of code
 ```
# print lines from a file  
# with for file streams/unmanaged resources 
		import os
		dir = 'resources'
		filename = os.path.join(dir, 'test_house.csv')
		print(filename)
		with open(filename) as f:
		    for i, line in enumerate(f):
			print(line,i)
			if i > 1:
			    break
		f.close()

# read from file
	    dir = 'resources'
	    filename = os.path.join(dir, 'ttest.csv')
	    try:
		f = open(filename, 'r')
		text = f.read()
		print(text)
		f.close()
	    except IOError:
		sys.stderr.write('problem reading:' + filename)
	    print('After handling exception')


# sort dict by value
	tel = {'sape': 4139, 'guido': 4127, 'jack': 4098}
	sorted(tel.items(),key=lambda x: (x[1],x[0]))
 
# Boolean Mask
	C = np.array([123,188,190,99,77,88,100])
	A = np.array([4,7,2,8,6,9,5])
	R = C[A<=5]
	print(R) #output: [123 190 100]


# Boolean Indexing
	import numpy as np
	A = np.array([4, 7, 3, 4, 2, 8])
	print(A == 4)
	[ True False False  True False False]

# function that is called with a parameter p, which is a probabilty value between 0 and 1. 
# The function returns a 1 with a probability of p, and zeros with probability of (1-p).
	def prob(a):
	    x=np.random.random()
	    if x< a:
		return 1
	    else:
		return 0
	n=1000
	sum(prob(0.2) for _ in range(n))/n

# dummy data generation 
	1.data = [ np.random.choice(array) for _ in range(1000) ]
	2.data =np.random.randint(10,size=1000)
```

## CSV 
```
	    import csv
		# check first few liines to see the data
		with open('resources/diamonds.csv') as csvfile:
			reader = csv.reader(csvfile)
			for i, row in enumerate(reader):
				print(row)
				if i > 5:
					break   
```					
## Data read Directly from Yahoo
```
import pandas_datareader as pdr
import matplotlib.pyplot as plt
import pandas as pd
from datetime import datetime

aapl = pdr.get_data_yahoo(symbols='AAPL', start=datetime(2016, 1, 1), end=datetime(2018, 1, 1))     
pd.DataFrame.to_csv(aapl, 'aapl.csv')   # Will store data in CSV File.

spy = pdr.get_data_yahoo(symbols='SPY', start=datetime(2016, 1, 1), end=datetime(2018, 1, 1))
pd.DataFrame.to_csv(spy, 'spy.csv')

df_aapl = pd.read_csv('aapl.csv')
aapl = list(df_aapl['Adj Close'])

df_spy = pd.read_csv('spy.csv')
spy = list(df_spy['Adj Close'])
```				

### Simple Normal Distribution
```
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

# Plot between mu-5*sigma and mu+5*sigma with .001 steps.
mu = 2.5
sigma =2.0
x_axis = np.arange(mu-5*sigma, mu+5*sigma, 0.001)

plt.plot(x_axis, norm.pdf(x_axis,mu,sigma))
plt.show()
```

## Basic T Distribution
```
s = rng.standard_t(5, size=10000) 
binedges=np.linspace(-4,4,60)
plt.hist(s, bins=binedges, normed=True)
p = stats.t.pdf(binedges, 5)
plt.plot(binedges, p, 'r', linewidth=2)   #The correct distribution is Student-t 
plt.show()
```
