# Classic Sand
```
element Sand {
    @ => _
    _    @

    any(xz) {
        @  => _
        #_    #@
    }
}
```

# Displacing Sand
```
element Sand {
    given D (atom, element) => !atom || element == Water
    select D (atom) => atom
    change D (selected) => selected

    @ => D
    D    @

    any(xz) {
        @  => D
        #D    #@
    }
}
```

# Gap-Proof Sand
```
element Sand {
    @ => _
    _    @

    any(xz) {
        @_ => __
        #_    #@
    }
}
```

# Super-Slide Sand
```
element Sand {
    @ => _
    _    @

    for(xz) {
        @  => _
        #_    #@
    }
}
```

# Concise Sand
```
element Sand {
    @ => _
    _    @

    any(xz) {
        @  => _
         _     @
    }
}
```

# Efficient-First Sand
```
element Sand {
    @ => _
    _    @

    origin o
    any(xz) {
        o  => _
         _     @
    }
}
```

# Displacing-Through Sand
```
element Sand {
    given D (atom, element) => !atom || element == Water
    select D (atom) => atom
    change D (selected) => selected

    @ => D
    D    @

    symbol T D
    any(xz) {
        @T => TD
        #D    #@
    }
}
```

# Property Sand
```
element Sand {
    prop state "solid"

    given D (atom, element) !atom || element.state != "solid"
    select D (atom) => atom
    change D (selected) => selected

    @ => D
    D    @

    any(xz) {
        @  => D
        #D    #@
    }
}
```

# Vote Sand
```
element Sand {
    vote D (atom) => !atom
    vote D (element) => element == Water
    check D (votes) => votes >= 1
    select D (atom) => atom
    change D (selected) => selected

    @ => D
    D    @

    any(xz) {
        @  => D
        #D    #@
    }
}
```