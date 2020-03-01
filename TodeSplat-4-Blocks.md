Most expressions in TodeSplat involve writing blocks. Blocks contain stuff.<br>
Blocks are started and ended with brace brackets.<br>
The insides of the block need to be indented.<br>
If your block is only a single line, you can leave off the brace brackets.<br>
Here are some examples of blocks being used:

**Diagram Block**
```
any(xyz) {
    @_ -> @@
}
```
```
any(xyz) { @_ -> @@ }
```
```
any(xyz) @_ -> @@
```
<br>

**Element Block**
```
element Forkbomb {
    any(xyz) @_ -> @@
}
```
```
element Forkbomb { any(xyz) @_ -> @@ }
```
```
element Forkbomb any(xyz) @_ -> @@
```
<br>

**Javascript Block**
```
given @ (self, atom) => self == atom
```
```
given @ {
    return (self, atom) => self == atom
}
```
```
maybe(1/100) @ -> _
```
```
maybe({ return 1/100 }) @ -> _
```
```
colour "#FC0"
```
```
colour {
    return "#FC0"
}
```
<br>

**Exception**<br>
If you indent within a naked javascript block (ie: one that isn't surrounded by brace brackets), the block will continue until you unindent.
```
change S () => {
    const sand = new Sand()
    return sand
}
```
```
change S {
    return () => {
        const sand = new Sand()
        return sand
    }
}
```