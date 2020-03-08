# Expression Mixup
Consider this element:
```
element {
    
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
element {
    
    given a true
    given r true
    given g true

    keep f
    keep o 

    arg foo
    .@. => ...

}
```
Or is it interpreted as this:
```
element {
    
    given a true
    given r true
    given g true

    keep f
    keep o 

    arg => foo
    .@.    ...


}
```
The answer is... it throws an error, saying that you can't write arbitrary code.

# Rule Mixup
Consider this element:
```
element {
    @_ => _@
    __    __
    _@ => @_
}
```
Should it be interpreted like this:
```
element {
    @_ => _@
    __    __

    _@ => @_
}
```
Or like this:
```
element {
    @_ => _@

    __    __
    _@ => @_
}
```