Everything you write in TodeSplat is in a block:
```
// Multi-Line Block
element Mover {
    @_ => _@
}

// Single-Line Block
element Mover { @_ => _@ }

// Inline Block
element Mover @_ => _@
```

Everything is scoped to the block that you create it in.<br>
For example, you can create a block-scoped element:
```
element Seed {
    element Mover @_ => _@
    change M () => new Mover()
    @ => M
}
```