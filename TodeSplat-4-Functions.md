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