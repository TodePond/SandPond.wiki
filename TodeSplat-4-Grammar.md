Written in TodeForm language:
```
def Language :: [[Element] "\n"]*
def Element :: element [Name, ElementBlock]

def Block :: BlockNaked | BlockBrace | BlockMulti
def BlockNaked(inner) :: [inner]
def BlockBrace(inner) :: "{" [inner] "}"
def BlockMulti(inner) :: "{" [Indent, inner, Unindent] "}"
def Property :: [Name, Javascript]

def Rule = Block(RuleInner)

def Any :: any(Symmetry) [Rules]
def For :: for(Symmetry) [Rules]
```