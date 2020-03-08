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

### `for(symmetries: Symmetries) [block: Block]`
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
<br>

### `pov(pov: POV) [block: Block]`
Makes a block get processed from a different point of view.
```
pov(top) {
    _ => @
    @    _
}
```
<br>

### `mimic(element: Javascript)`
Makes an element mimic all the rules of another element.
```
mimic(Sand)
```
<br>

# Symbols
In the order that they happen:
<br><br>

### `given [symbol: Symbol] [function: Javascript]`
All `given` functions must return `true` for a rule to pass.<br>
The results of `given` functions sometimes get cached, so they may not run every time.
```
given S (element) => element == Sand
```
<br>

### `vote [symbol: Symbol] [function: Javascript]`
The number of `vote` functions that return `true` is counted. (`votes`)<br>
One successful site is randomly chosen as the winner.<br>
```
vote f (element) => element == Fire
```
<br>

### `select [symbol: Symbol] [function: Javascript]`
Stores a value or object in the `selected` argument.<br>
The `selected` argument can be accessed in functions with the same symbol as this function.
```
select W (atom) => atom
```
<br>

### `check [symbol: Symbol] [function: Javascript]`
All `check` functions must return `true` for a rule to pass.<br>
The results of `check` functions never get cached, so you can be sure that they will run every time.
```
check f (votes) => votes > 3
```
<br>

### `change [symbol: Symbol] [function: Javascript]`
A `change` function returns the atom to place in that site.
```
change S () => new Sand()
```
<br>

### `keep [symbol: Symbol] [function: Javascript]?`
Keeps the atom that is in that site.<br>
Optionally runs a function.
```
keep .
```
<br>