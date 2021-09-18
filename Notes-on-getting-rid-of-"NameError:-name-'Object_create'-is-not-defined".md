For such code:

```kotlin
fun box(): String {
    val list1 = ArrayList<Int>()
    return "OK"
}

```

Currently this is generated:

```python

def ArrayList_init__Init_(_this):                                       
    ArrayList.__init__(self, kotlin_Array_kotlin_Any__(js('[]')))       
    return _this

def ArrayList_init__Create_():                                          
    return ArrayList_init__Init_(Object_create())
    
class ArrayList(AbstractMutableList, MutableList, RandomAccess):        
    def __init__(self, array):                                          
        AbstractMutableList.__init__(self)                              
        self.array = array                                              
        self.isReadOnly = False  
    
    # other methods

def box():                                                              
    list1 = ArrayList_init__Create_()                                   
    return 'OK'
```

and fails with

```
  File "/home/piotr/repos/kotlin-python/python/experiments/out_ir.py", line 13373, in box
    list1 = ArrayList_init__Create_()
  File "/home/piotr/repos/kotlin-python/python/experiments/out_ir.py", line 8122, in ArrayList_init__Create_
    return ArrayList_init__Init_(Object_create())
NameError: name 'Object_create' is not defined
```

This can be generated instead (works properly):

```python
def ArrayList_init__Init_():                                            
    return ArrayList([]) 
    
def ArrayList_init__Create_():                                          
    return ArrayList_init__Init_() 
    
# Below - unchanged
    
class ArrayList(AbstractMutableList, MutableList, RandomAccess):        
    def __init__(self, array):                                          
        AbstractMutableList.__init__(self)                              
        self.array = array                                              
        self.isReadOnly = False  
    
    # other methods
    
def box():                                                              
    list1 = ArrayList_init__Create_()                                   
    return 'OK'
```

with these steps:

* when calling, if any argument is `Object_create()`, just omit it
* in function, if any argument is `_this`, omit it in its args and when returning value
* in function, if `self` is not known, remove it from any calls
* `kotlin_Array_kotlin_Any__(js('[]'))` should be replaced with just `[]`
* replace alls of `ArrayList.__init__([])` with just `ArrayList([])`
