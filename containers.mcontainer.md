[[source](https://github.com/dfujim/mudpy/blob/master/mudpy/mcontainer.py)]

Provides common functions for data containers. These include common arithmetic, casting, logic, and assignment operators such that these operations act on the contained data. For example, utilizing the [`mdata`] class to read a file: 

```python
from mudpy import mdata
m = mdata('040123.msr')
print(m.Bp * 2) # the multiplication here acts on the "data" attribute
```


[`mdata`]: mdata