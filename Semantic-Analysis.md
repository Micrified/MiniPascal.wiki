### Semantic Analysis

## Defining YYTYPE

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

My solution is to define a dedicated return type for factor. We know that a factor may be the following.
```
typedef union factor {
    float   fval;
    integer ival;

}
%union {
  IdEntry *stp;      // Symbol table pointer (identifiers).
  float fval;        // Floating point value (constants).
}
```

The most elementary nonterminal is the `factor`. Factors are either identifiers, or some literal constant (real or integer). 
For all literal values within our grammar (`3.14`, `42`, ...), we will return `fval`. 