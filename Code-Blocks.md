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
