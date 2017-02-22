## Constructor Terms
```
from QueryLayer import *
query = DataQuery(**terms)
```
The `terms` are of a simple `dict` with at least:
```
terms = {
    DataQuery.INPUT.METHODS.NAME = __data__
}
'''
Where:
    __data__ in DataQuery.INPUT.METHODS.IMAGE_LIST
'''
```
- For a list of all in INPUT.METHODS, see the [Keywords page](https://github.com/Rhoana/butterfly2/wiki/Keywords)