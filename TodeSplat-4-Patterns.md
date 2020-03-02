# Element
```
element [Name] [ElementBlock]
```

For example:
```
element Wall
```
```
element Res @_ => _@
```
```
element Forkbomb { @_ => @@ }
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
