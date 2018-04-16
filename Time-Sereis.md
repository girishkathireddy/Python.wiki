## Time Sereis
It is a series indexed by timestamp. Time series data is an important form of structured data in many different fields, such as finance, economics, ecology, neuroscience, and physics.
```
from datetime import datetime
import numpy as np
import pandas as pd
dates = [datetime(2011, 1, 2), datetime(2011, 1, 5),
            datetime(2011, 1, 7), datetime(2011, 1, 8),
            datetime(2011, 1, 10), datetime(2011, 1, 12)]
ts = pd.Series(np.random.randn(6), index=dates)
ts
```
### Daily Frequency
```
ts = pd.Series(np.random.randn(10),index=pd.date_range('1/1/2000', periods=10))
output:
2000-01-01   -0.757935
2000-01-02    0.559675
2000-01-03   -1.522026
2000-01-04   -0.119307
2000-01-05    0.550205
2000-01-06    1.515248
2000-01-07   -0.493215
2000-01-08    0.792780
2000-01-09    0.474562
2000-01-10    0.007819
```
### Frequency for 4 hours
```
ts = pd.Series(np.random.randn(10),index=pd.date_range('1/1/2000', periods=10, freq='4H')) 
output:
2000-01-01 00:00:00   -0.543078
2000-01-01 04:00:00    1.992242
2000-01-01 08:00:00    0.529426
2000-01-01 12:00:00    0.535545
2000-01-01 16:00:00    0.972573
2000-01-01 20:00:00    0.195537
2000-01-02 00:00:00    0.041583
2000-01-02 04:00:00   -0.304283
2000-01-02 08:00:00    1.624377
2000-01-02 12:00:00   -1.009874
```
### Truncate
```
From above data
print (ts.truncate(after='2000-01-01 12:00:00'))
output:
2000-01-01 00:00:00   -0.543078
2000-01-01 04:00:00    1.992242
2000-01-01 08:00:00    0.529426
2000-01-01 12:00:00    0.535545
```
