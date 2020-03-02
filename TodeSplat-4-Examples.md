# Element
```
element [Name] [Block]
```

For example:
```
element Wall
```
```
element Mover @_ => _@
```
```
element Copier { @_ => @@ }
```
```
element Faller {
    @ => _
    _    @
}
```
```
element Sand {

    colour "#FC0"

    @ => _
    _    @

    any(xz) {
        @  => _
        #_    #@
    }
}
```
```
element Forkbomb any(xyz) @_ => @@ 
```
```
element Res any(xyz) {
    colour "green"
    @_ => _@
}
```

# Rule
```
[Diagram] => [Diagram]
```
For example:
```
@_ => _@
```
```
@  => _
#_    #@
```
```
@     _
#_ => #@
```
```
@      _
    =>
  _      @
```

# Any
```
any(Symmetry) [Block]
```
For example:
```
any(xyz) @_ => _@
```
```
any(xyz) { @_ => _@ }
```
```
any(xyz) {
    @_ => _@
}
```
```
any(xyz) {
    @# => @_
    @_ => _@
}
```
# For
```
for(Symmetry) [Block]
```
For example:
```
for(xyz) @_ => @@
```
```
for(x) {
    @  => _
    #_    #@

    @_ => _@
}
```
# Property
```
[Name] [Javascript]
```
For example:
```
colour "blue"
```
```
opacity 1/2
```
```
colour prompt("What colour should I be?")
```
```
colour { return prompt("What colour should I be?") }
```
```
opacity {
    if (debugMode) {
        return 1
    } else {
        return 0
    }
}
```
```
meaningOfLife 42 
```

# Block
```
[Expression]
```
```
"{" [Expression] "}"
```
```
"{"
    [Expression]*
"}"
```
For example:
```
{ colour "red" }
```
```
colour "red"
```
```
{
    colour "red"
    @# => @_
    @_ => _@
}
```