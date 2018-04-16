## Series

- A Series is a one-dimensional array-like object containing a sequence of values 
(of similar types to NumPy types) and an associated array of data labels, called its index.
 The simplest Series is formed from only an array of data
 
 ```
 import pandas as pd
 obj = pd.Series([4, 7, -5, 3]) # no index specified, default
 print (obj)
 output:
 0    4
 1    7
 2   -5
 3    3
 ```
- Specifying index 
```
obj2 = pd.Series([4, 7, -5, 3], index=['d', 'b', 'a', 'c']) 
```
- Filter
```
print (obj2[obj2 > 0]) 
output:
d    4
b    7
c    3

print (obj2[0:2])
output:
d    4
b    7


print (obj2[::2])
output:
d    4
a   -5

```
- Create a series from dict
```
sdata = {'Ohio': 35000, 'Texas': 71000, 'Oregon': 16000, 'Utah': 5000}
obj3 = pd.Series(sdata)
obj3
output:
Ohio      35000
Oregon    16000
Texas     71000
Utah       5000
```
- sereis from List 
```
List1=['Ohio', 'Texas', 'Oregon', 'Utah']
List2=[35000, 71000, 16000, 5000]
obj3 = pd.Series(dict(zip(List1,List2))) 
```

 