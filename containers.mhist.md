[[source](https://github.com/dfujim/mudpy/blob/master/mudpy/mhist.py)]

Store histogram data. Also defines common list, numpy and math operators to operate on the data attribute. 

Example: 

```python
from mudpy import mdata 
import numpy as np
m = mdata('040123.msr') 

print(sum(m.Bp))       # sum the counts in the backward detector
print(np.cumsum(m.Bp)) # cumulative sum of counts
print(len(m.Bp))       # number of bins
```