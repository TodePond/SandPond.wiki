Everything you write in TodeSplat is in a block:
```
{
    // I am in a multi-line block
}

{ /* I am in a single-line block */ }
```

At the highest level, there is the global block:
```
// I am in the global block
```
Everything is scoped to the block that you create it in.<br>
You can create a block-scoped element:
```
element Foo {
    element Bar {}
    change B () => new Bar()
    @ => B
}
```