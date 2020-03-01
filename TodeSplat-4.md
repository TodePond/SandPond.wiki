# Block
Most expressions in TodeSplat involve writing blocks. Blocks contain stuff.<br>
Blocks are started and ended with brace brackets.<br>
The insides of the block need to be indented.<br>
If your block is only a single line, you can leave off the brace brackets.<br>
Here are some examples of blocks being used:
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
```
element Sand {
    colour "#FC0"
}
```
```
element Sand { colour "#FC0" }
```
```
element Sand colour "#FC0"
```