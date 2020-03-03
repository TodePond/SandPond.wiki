# Elements
### `element [Name] [Block]`
Creates a new element.
```
element Sand {}
```
<br>

# Properties
### `[Name] [Javascript]`
Sets an existing property.
```
colour "yellow"
```
<br>

### `prop [Name] [Javascript]`
Creates and sets a new property.
```
prop state "liquid"
```
<br>

### `data [Name] [Javascript]`
Creates and sets a default atom property.
```
data temperature 10
```
<br>

### `arg [Name] [Javascript]`
Creates and sets a default atom property, which gets added to and can be set by the constructor's parameters.  
```
arg temperature 10
```
<br>

# Control
### `any(Javascript) [Block]`
Chooses a random symmetry for that block.
```
any(xyz) {
    @_ => _@
}
```
<br>

### `for(Javascript) [Block]`
Loops through all symmetries for that block.
```
for(xyz) {
    @_ => @@
}
```
<br>

### `maybe(Javascript) [Block]`
Makes that block only happen a certain percentage of the time.
```
maybe(1/100) {
    @ => _
}
```