# Usefull Tips

```
- cretaing list: squares = [x**2 for x in range(10)]
               Ex2: [(x, y) for x in [1,2,3] for y in [3,1,4] if x != y]
			   
- apply one function to all elements in the list: [abs(x) for x in vec]	
		   
- Zip: x = [1, 2, 3] y = [4, 5, 6] zipped = zip(x, y)	(object)	list(zipped) = [(1, 4), (2, 5), (3, 6)]	 

- List to set : set(list)  

- Set to list: List(set)

- String start with :  x.startswith('x')

- 2 List--->List of tuples(zip())---> dict (dict())

- newaxis is used to increase the dimension 
   xs = np.array([1, 2, 3, 4, 5])
      #xs.shape (5,)  1D
   xs[:, np.newaxis].shape 
      #(5, 1) 2D
   xs[np.newaxis, :].shape
      #(1, 5)  
   xs[:, np.newaxis, np.newaxis].shape
      #(5, 1, 1) 3D
	  
- One use of Underscore:
    [ np.random.randint(1, 6) for _ in range(10) ]  # prints list of random numbers in [1,6)
    https://stackoverflow.com/questions/5893163/what-is-the-purpose-of-the-single-underscore-variable-in-python
	
- import matplotlib.mlab as mlab   # for plotting probability distribution function 

- Multiplication: 2*3

- Power: 2**3 (2 cube)

- Sum:np.sum(isum) #sum	 


```
