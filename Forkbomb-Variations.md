# Classic
```
element Forkbomb {
    any(xyz) @. => @@
}
```
<br>

# New
```
element Forkbomb {
    change F () => new Forkbomb()
    any(xyz) @. => @F
}
```
<br>

# Kind
```
element Forkbomb {
    any(xyz) @_ => @@
}
```
<br>

# Inline
```
element Forkbomb any(xyz) @_ => @@
```
<br>

# Single-Line Rule Braces
```
element Forkbomb {
    any(xyz) { @_ => @@ }
}
```
<br>

# Multi-Line Braces
```
element Forkbomb {
    any(xyz) {
        @_ => @@
    }
}
```
<br>

# Per-Element Symmetry
```
element Forkbomb any(xyz) {
    @_ => @@
}
```
<br>

# Single-Line Braces
```
element Forkbomb { any(xyz) { @_ => @@ } }
```
<br>

# For
```
element Forkbomb {
    for(xyz) @_ => @@
}
```
<br>

# Action
```
element Forkbomb {
    action for(xyz) @_ => @@
}
```
<br>

# All
```
element Forkbomb {
    output a (sites, self) => sites.forEach(site => site.atom = self)
    @ => a
}
```
<br>
