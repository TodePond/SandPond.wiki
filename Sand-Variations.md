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
<br>

# One-Symmetry Sand
```
element Sand any(xz) {
    @ => _
    _    @

    @  => _
    #_    #@
}
```
<br>

# Displacing Sand
```
element Sand {
    given D (space) => space
    given D (element) => !element || element == Water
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
<br>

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
<br>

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
<br>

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
<br>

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
<br>

# Displacing-Through Sand
```
element Sand {
    given D (space) => space
    given D (element) => !element || element == Water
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
<br>

# Property Sand
```
element Sand {
    prop state "solid"

    given D (space) => space
    given D (element) => !element || element.state != "solid"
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
<br>

# Displace-Vote Sand
```
element Sand {
    given D (space) => space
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
<br>

# Printing Sand
```
element Sand {
    symbol F (self) => self
    keep F () => print("I'm falling!")
    @ => _
    _    F

    symbol S (self) => self
    keep S () => print("I'm sliding!")
    any(xz) {
        @  => _
        #_    #@
    }
}
```
<br>

# 2D Sand
```
element Sand {
    @ => _
    _    @

    any(x) {
        @  => _
        #_    #@
    }
}
```
<br>

# 2D-Vote Sand
```
element Sand {
    @ => _
    _    @

    vote e (space, atom) => space && !atom
    check e (votes) => votes >= 1
    change s (winner, self, atom) => winner? self : atom 
     @  =>  _
    e#e    s#s
}
```
<br>

# Pre-Slide Sand
```
element Sand any(xz) {
    
    @ => _
    _    @

    @_ => _@ 
    #_    #_

}
```
<br>

# Pusher Sand
```
element Sand any(xz) {
    given D (space) => space
    given D (element) => !element || element == Water
    select D (atom) => atom
    change D (selected) => selected

    @ => _
    D    @
    _    D

    @     _
    D  => @
     _     D

    @  => _
    D_    @D

    @_ => _D
    D     @

    @ => D
    D    @

    @     _
    #D => #@
     _     D

    @      _
    #D  => #@
      _      D

    @      _
    #D_ => #@D

    @ _ => _ D
    #D     #@

    @_ => _D
    #D    #@

    @  => D
    #D    #@

}
```
<br>

# Pre-Slide Pusher Sand
```
element Sand any(xz) {
    given D (space) => space
    given D (element) => !element || element == Water
    select D (atom) => atom
    change D (selected) => selected
    symbol d D

    @ => _
    D    @
    _    D

    @     _
    D  => @
     _     D

    @  => _
    D_    @D

    @_ => _D
    D     @

    @ => D
    D    @

    @D_ => _@D
    #d     #d

    @D  => _@
    #d_    #dD

      _      D
    @D  => _@
    #d     #d

     _      D
    @D  => _@
    #d     #d

    _      D
    @D  => _@
    #d     #d

    @D => D@
    #d    #d

}
```
<br>

