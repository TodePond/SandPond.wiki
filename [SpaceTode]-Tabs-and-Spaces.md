These are some different things to consider if you are have trouble when writing SpaceTode.

# Console
If something goes wrong, try checking the console. There might be a message in the console about what was wrong with your code.<br>
You can access the console in most browsers by holding `Ctrl+Shift+J`, `Cmd+Opt+J` or `Cmd+Shift+J`. Otherwise, you could google how to open the console in your browser.<br>

# Contact
If you are still not sure what is wrong, please feel free to contact [@todepond](https://twitter.com/todepond) for some help :)

# Syntax Rules
SpaceTode has some strict syntax rules. [This page](SpaceTode-Tabs-and-Spaces-Rules) highlights some things that are not allowed by the parser.

# Consistent Indent Size
Every indent must be the same size.

**Bad, because indents are different sizes:**
```
element MyFirstElement {
   default true
  category "MyCoolElements"
     colour "blue"
}
```

**Good, because indents are the same size:**
```
element MyFirstElement {
   default true
   category "MyCoolElements"
   colour "blue"
}
```

**Good, because indents are the same size:**
```
element MyFirstElement {
        default true
        category "MyCoolElements"
        colour "blue"
}
```

# Consistent Indent Character
You are not allowed to mix up spaces and tabs in different indents.

**Bad, because some indents use tabs, and some use spaces:**
```
element MyFirstElement {
        default true
	category "MyCoolElements"
        colour "blue"
}
```

**Good, because all indents use tabs:**
```
element MyFirstElement {
	default true
	category "MyCoolElements"
	colour "blue"
}
```

**Good, because all indents use spaces:**
```
element MyFirstElement {
        default true
        category "MyCoolElements"
        colour "blue"
}
```

# Only Spaces in Diagrams
You must use spaces in between different parts of a diagram.

**Bad, because it uses tabs inside a diagram:**
```
element MyFirstElement {
	@  =>   _
	_	@
}
```
**Good, because it only uses spaces inside a diagram:**
```
element MyFirstElement {
	@  =>   _
	_       @
}
```
