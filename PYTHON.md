### Find and add the path to your class:
```
import sys
sys.path.insert(1, '/pat/to/myclassdir')
import myclass
print(sys.path)
```

### [Convert bytes to a string](https://stackoverflow.com/questions/606191/convert-bytes-to-a-string)
[Decode the bytes object](https://docs.python.org/3/library/stdtypes.html#bytes.decode) to produce a string:

`>>> b"abcde".decode("utf-8")`