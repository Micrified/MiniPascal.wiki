Implementing the semantic analysis stage for the MiniPascal compiler will be done in a simplified manner. There won't be any abstract syntax trees involved, only rules in Bison. We do have the support of a symbol table though, as well as a string (or identifier) table. The latter is mostly just a implementation detail of the symbol table though, so it's not important. 

### Defining YYSTYPE

It's important to define exactly what each nonterminal can return in Bison, and then list which rules will be returning what. An example of this was given in the calculator tutorial exercise.

```
%union {
    float fval;
    char *strtabptr;
}
```

This makes sense for a calculator, but not so much for our compiler. For one, a union only allows you to return _one_ type at a time. And we just can't have that. The factor in MiniPascal may be a number, or an identifier. This means it must be able to return both at any time. So we can't just define `factor` as `%token <fval> factor`, or `%token <strtabptr> factor`.

I thought the best strategy would be that every nonterminal returns an integer representing a certain token type. These aren't exactly the same tokens as those defined in `mpascal.y`, but they do have some overlap (you'll see later). Using the token type, we can properly include both numerical types and identifier types in the return value. 

```
%union {
  unsigned tokenType;
}
```

### Expression Semantics

To start off, semantic checking is applied to only a small subset of the grammar. I choose the subset of rules from `<expression>` and down to do this. Let's look at how that works. 

Before showing the full set of actions on the sub-grammar, I'll explain the rules used for `<factor>`:

```
factor  : MP_ID                                           { $$ = resolveClass(yytext, TT_LITERAL); }
        | MP_ID MP_POPEN expressionList MP_PCLOSE         { $$ = resolveClass(yytext, TT_FUNCTION); }
        | MP_ID MP_BOPEN expression MP_BCLOSE             { $$ = resolveClass(yytext, TT_ARRAY); }
        | MP_INTEGER                                      { $$ = TT_INTEGER; }
        | MP_REAL                                         { $$ = TT_REAL; }
        | MP_POPEN expression MP_PCLOSE                   { $$ = $2; }
        ;
```

I'll begin by showing the set of `Token-Types` for use within the symbol table. They're not the same as the tokens sent from `mpascal.lex`, and for good reason.

```
#define TT_INTEGER              1
#define TT_REAL                 2
#define TT_ARRAY_REAL           3
#define TT_ARRAY_INTEGER        4
#define TT_FUNCTION_REAL        5
#define TT_FUNCTION_INTEGER     6

#define TT_PRIMITIVE            TT_INTEGER * TT_REAL
#define TT_ARRAY                TT_ARRAY_INTEGER * TT_ARRAY_REAL
#define TT_FUNCTION             TT_FUNCTION_INTEGER * TT_FUNCTION_REAL
```

All token-types are defined so that they can be _resolved_ and _classified_. For example. I can resolve an array of integers to return primitive `TT_INTEGER` by applying `1 + (TT_ARRAY_INTEGER % 2)` to it. This 

(TBC: I've not been able to get classification to be working like I wanted, might need less elegant system).

When we encounter an identifier (`MP_ID`), we want to be able to find out what token type this identifier contains. The possibilities are as follows: 
1. It's not actually in the symbol table, in which case it's undefined (throw error).
2. It's in the symbol table, in which case it must contain a primitive value (`TT_INTEGER`, `TT_REAL`).

The function `resolveClass(const char *identifier, unsigned tt);` takes care of a couple of things. 
1. It tries to extract an `IdEntry` for the given identifier (and errors if it cannot).
2. It tries to make sure that the actual token is within the specified class (I.E: `TT_PRIMITIVE`).
3. It resolves the current class to the right primitive (`TT_INTEGER`, or `TT_REAL`).

The implementation of `resolveClass` is as follows:
```
unsigned resolveClass (const char *identifier, unsigned class) {
    IdEntry *entry;

    // Verify: IdEntry exists. 
    if ((entry = tableContains(identifier)) == NULL) {
        fprintf(stderr, "Error: %s is undefined!\n", identifier);
        exit(EXIT_SUCCESS);
    }

    // Verify: Token-Type is of expected class.
    if ((entry->tt & class) == 0) {
        fprintf(stderr, "Error: %s is not of class %u!\n", identifier, class);
        exit(EXIT_SUCCESS);
    }

    // Resolve class to literal (integer = 1, real = 2).
    return (1 + (entry->tt % 2));
}
```

* To verify the Token-Type is of the expected class, the Token-Type of the entry is bitwise-AND'd with the _expected_ token class. This makes a lot more sense if you see how I've defined the token types. They're done in such a way that an AND operation between `TT_PRIMTIVE` and (`TT_INTEGER` or `TT_REAL`) return a nonzero value. 