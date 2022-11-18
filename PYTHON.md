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

### Creating virtual environments
Install virtualenv in Debian:
`apt-get install python3.5-venv`

Creation of [virtual environments](https://docs.python.org/3/library/venv.html#venv-def) is done by executing the command venv:
`python3 -m venv /path/to/new/virtual/environment`

### OS.POPEN store result for calling later
When you read it from os.popen it gets removed from the call. You need to store it 
```
ss_grain = os.popen("salt-call grains.get BLAH | grep -c True | tr -d '\n'")
ss_grain_value = ss_grain.read()
ss_grain.close()
```
### Why my program start fail after few hours?

If you declare a function that returns a value and stores it in a variable at the top of your class file, but it is a function **outside the class section**. When the class is **imported/loaded** by the program the function it is executed and stores de result in the variable **OUT of the class**. 
When an Object is created by the CLASS instantiation, it will inherit the value from the function out of class because it has been executed once (when imported/loaded). But adter few hours, the **garbage collector** will find that variable it is not in used and it will remove it from memory. Then your program start to fail.

**Solutions**

* Pass the variable like a parameter to the class.
* Declare the `global variable `inside the class methods. That will tell to python the variable out of the class is used by the class methods. 