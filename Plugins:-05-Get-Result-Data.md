getResultData() is called when a following process or the GUI needs an updated result of a process item.

```cpp
return _result;
```

*****************************************************
When offering multiple outputs, you need to return the corresponding result for a given index.

```cpp
if(index == 0)
    return _result;
else if(index == 1)
    return _kernel;
```