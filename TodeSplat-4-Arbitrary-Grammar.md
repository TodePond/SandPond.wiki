Consider this element:
```
element Arbitrary {
    
    given a true
    given r true
    given g true

    keep f
    keep o 

    arg    foo
    .@. => ...

}
```
Is this interpreted as:
```
element Arbitrary {
    
    given a true
    given r true
    given g true

    keep f
    keep o 

    { arg    foo }
    { .@. => ... }

}
```
Or is it interpreted as this:
```
element Arbitrary {
    
    given a true
    given r true
    given g true

    keep f
    keep o 

    {
        arg    foo
        .@. => ...
    }

}
```
The answer is... it throws an error, saying that you can't write arbitrary code.