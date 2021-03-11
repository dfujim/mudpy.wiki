[[source](https://github.com/dfujim/mudpy/blob/master/mudpy/mdict.py)]

Provides common functions for dictionaries of data containers. In particular, new representation, and the ability to use keys as attributes. 

Example: 

```python
from mudpy import mdata 
m = mdata('040123.msr') 

# the hist attribute is an mdict
print(m.hist)

# get "B+" as a key and an attribute. Note that the "+" can b substituted with "p" to keep things legal
print(m.hist['B+'])
print(m.hist.Bp)
```