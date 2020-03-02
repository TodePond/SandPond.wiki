# Element
```
element [Name] [ElementBlock]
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

# Any
```
any(Symmetry) [RuleBlock]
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