## Data Frame
- A DataFrame represents a rectangular table of data and contains an ordered collection of columns, each of which can be a different value type (numeric, string, boolean, etc.). The DataFrame has both a row and column index; it can be thought of as a dict of Series all sharing the same index.

```
import pandas as pd
data = {'state': ['Ohio', 'Ohio', 'Ohio', 'Nevada', 'Nevada', 'Nevada'],
        'year': [2000, 2001, 2002, 2001, 2002, 2003],
        'pop': [1.5, 1.7, 3.6, 2.4, 2.9, 3.2]}
frame = pd.DataFrame(data)
print(frame)
output:
   pop   state  year
0  1.5    Ohio  2000
1  1.7    Ohio  2001
2  3.6    Ohio  2002
3  2.4  Nevada  2001
4  2.9  Nevada  2002
5  3.2  Nevada  2003

frame.info()
output:
RangeIndex: 6 entries, 0 to 5
Data columns (total 3 columns):
pop      6 non-null float64
state    6 non-null object
year     6 non-null int64
dtypes: float64(1), int64(1), object(1)
memory usage: 224.0+ bytes
```
### Access column
```
frame['state']
(or)
frame.state
```
### Access a row
```
# Access a row
frame.loc[3]
```
### Update
```
frame.iloc[4] =pd.Series(dict(pop=1.2,state='Virginia',year=1999))
frame
output:
	pop	state	year
0	1.5	Ohio	2000
1	1.7	Ohio	2001
2	3.6	Ohio	2002
3	2.4	Nevada	2001
4	1.2	Virginia	1999
5	3.2	Nevada	2003
```
### Slicing
```
print(frame[4:6])
frame
output:
   pop     state  year
4  1.2  Virginia  1999
5  3.2    Nevada  2003
```
### Implicitly frame
```
print(frame[::-1]) 
print(frame[5::-1])
Output: prints from last row to first
```
### Selection
```
frame.iloc[[1, 4], [0, 2]]  # select a subset identified by the intersection of row# and col#
output:
	pop	year
1	1.7	2001
4	1.2	1999
```
## Dataframe from Sereis
```
# create dataframe using series
d = {'one' : pd.Series([1., 2., 3.], index=['a', 'b', 'c']), 
     'two' : pd.Series([1., 2., 3., 4.], index=['a', 'b', 'c', 'd'])}
df = pd.DataFrame(d)
df
Output:

one	two
a	1.0	1.0
b	2.0	2.0
c	3.0	3.0
d	NaN	4.0
```]
### Delete
```
del df['two'] 
```
### Copy Object reference as pointers
```
df2 = df
```
### Copy by values 
```
df1 = pd.DataFrame(d)
df2 = df1.copy()
Output:
	one	two
a	1.0	1.0
b	2.0	2.0
c	3.0	3.0
d	0.0	4.0
```

