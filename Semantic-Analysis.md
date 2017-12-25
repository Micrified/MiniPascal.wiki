# Semantic Analysis

### Defining YYTYPE

We must begin by defining the types returned by nonterminals. This is needed for actions in Bison. The example calculator used the following:
```
%token <fval> FLOATCONST INTCONST BOOLCONST
%token <strtabptr> IDENTIFIER
...
%union {
    char *strtabptr;
    float fval;
}
```

This is nice, but also problematic. We have a `factor`, which is effectively both a constant and an identifer at the same time. We need to be able to return both!

My solution is to define a dedicated return type for factor. We know factors can be identifiers or literal values. To accommodate both, I simple abstracted that into a single type and added as an field option for `YYTYPE`.

```
typedef union {
    float   fval;
    integer ival;
} Literal;

typedef union {
    Literal lit;    // A literal (3.14, 42).
    IdEntry *stp;   // Symbol table pointer (for everything else).
} FactorValue;

...

%union {
    FactorValue;
}
```

The most elementary nonterminal is the `factor`. Factors are either identifiers, or some literal constant (real or integer). 
For all literal values within our grammar (`3.14`, `42`, ...), we will return `fval`. This makes sense, and what else can you return anyways (they have no identifiers, and so can't be installed in the table.). For everything else, we'll install the identifier in the symbol table along with the associated token type. 

## Grammar Actions.