# Elements
### `element [name: Name] [body: Block]`
Creates a new element.
```
element Sand {}
```
<br>

# Properties
### `[name: Name] [value: Javascript]`
Sets an existing property.
```
colour "yellow"
```
<br>

### `prop [name: Name] [value: Javascript]`
Creates and sets a new property.
```
prop state "liquid"
```
<br>

### `data [name: Name] [default: Javascript]`
Creates and sets a default atom property.
```
data temperature 10
```
<br>

### `arg [name: Name] [default: Javascript]`
Creates and sets a default atom property, which gets added to and can be set by the constructor's parameters.  
```
arg temperature 10
```
<br>

# Control
### `any(symmetries: Symmetries) [block: Block]`
Chooses a random symmetry for that block.
```
any(xyz) {
    @_ => _@
}
```
<br>

### `for(symmetries: Javascript) [block: Block]`
Loops through all symmetries for that block.
```
for(xyz) {
    @_ => @@
}
```
<br>

### `maybe(chance: Javascript) [block: Block]`
Makes that block only happen a certain percentage of the time.
```
maybe(1/100) {
    @ => _
}
```

### `pov(pov: Javascript) [block: Block]`
Makes a block get processed from a different point of view.
```
pov(top) {
    _ => @
    @    _
}
```

### `mimic(element: Javascript)`
Makes an element mimic all the rules of another element.
```
mimic(Sand)
```

# Symbols
### `given [symbol: Symbol] [function: Javascript]`
```
given S (element) => element == Sand
```

### `select [symbol: Symbol] [function: Javascript`
```
select W (atom) => atom
```

### `check [symbol: Symbol] [function: Javascript]`
```
check D () => Math.random() < 1/3
```e