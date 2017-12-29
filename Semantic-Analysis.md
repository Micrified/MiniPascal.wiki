Implementing the semantic analysis stage for the MiniPascal compiler will be done in a simplified manner. There won't be any abstract syntax trees involved, only rules in Bison. We do have the support of a symbol table though, as well as a string (or identifier) table. The latter is mostly just a implementation detail of the symbol table, and therefore not important. 

### Defining YYSTYPE

It's necessary to define exactly what each nonterminal rule can return in Bison. An example of this was given in the calculator tutorial exercise.

```
%union {
    float fval;
    char *strtabptr;
}
```

This union type makes sense for a calculator, but not so much for a compiler. For one, a union only allows you to return _one_ type at a time. We need more. The factor in MiniPascal may be a number, or an identifier. This means it must be able to return both at any time. Hence, defining the token `factor` as `%token <fval> factor`, or `%token <strtabptr> factor` is not complete.

I thought it would be simpler to just have all nonterminals return an integer that represents a token type. These won't be exactly the same tokens as are defined in `mpascal.y`. 

```
%union {
  unsigned tokenType;
}
```

Let me give some justifications for this.

1. First of all, we need to be able to deduce exactly what kind of information things like arrays and functions will be returning. So we need custom token types in our symbol table for arrays of integers and floats individually. The regular tokens don't cover this.
2. We also need a way to "reduce" each token type to it's "primitive" form. For instance, a "Array of integers" returns an "integer" when indexed. A function returning a "real" may be tokenized as "function_real" but should be reduced to "real" when something is assigned the value of it's call. 


With that said, here's how I defined the token types to be used in our symbol table (in `symtab.h`). 

```
/* Token Types */
#define TT_INTEGER              0
#define TT_REAL                 1
#define TT_ARRAY_INTEGER        2
#define TT_ARRAY_REAL           3
#define TT_FUNCTION_INTEGER     4
#define TT_FUNCTION_REAL        5

#define TT_UNDEFINED            ~0

/* Token Type Class Masks */
#define TC_ARRAY                2
#define TC_FUNCTION             4
```

This does everything I want. You can "reduce" everything here to a primitive using `TT_? % 2`. An array of integers becomes an integer: `(TT_ARRAY_INTEGER % 2) => 0 => TT_INTEGER`. A function returning a real reduces to a real. `(TT_FUNCTION_REAL % 2) => 1 => TT_REAL`. 

Furthermore, you can basically classify them with the `TC_ARRAY` and `TC_FUNCTION` constants. Only `TT_ARRAY_INTEGER` and `TT_ARRAY_REAL` have the second bit set. Only `TT_FUNCTION_INTEGER` and `TT_FUNCTION_REAL` have the third bit set. If you mask an unknown number them `2` or `4` (the second and third bits), you can find out if they match the class you want by checking if the result is nonzero. Convenient (for now).


### Expression Semantics

To start off, semantic checking is applied to only a small subset of the grammar. I choose the subset of rules from `<expression>` and down to do this. Let's look at how that works. 

Before showing the full set of actions on the sub-grammar, I'll explain the rules used for `<factor>`:

```
factor  : MP_ID                                           { $$ = getTypeElseInstall(yytext, TT_UNDEFINED); }
        | MP_ID MP_POPEN expressionList MP_PCLOSE         { $$ = resolveClass(yytext, TC_FUNCTION); }
        | MP_ID MP_BOPEN expression MP_BCLOSE             { $$ = resolveClass(yytext, TC_ARRAY); }
        | MP_INTEGER                                      { $$ = TT_INTEGER; }
        | MP_REAL                                         { $$ = TT_REAL; }
        | MP_POPEN expression MP_PCLOSE                   { $$ = $2; }
        ;
```

Let's start with what happens when you encounter `MP_ID`. The first thing to do is realize that an identifier may be several things.
1. The name of a FUNCTION.
2. The name of a PROGRAM.
3. The name of a PROCEDURE.
4. The name of a variable assigned a `real` or array of `real`. 
5. The name of a variable assigned a `integer` or array of `integer`.
6. A parameter name inside a function signature. 

And maybe some more I missed. For simply parsing an `MP_ID`, we really don't know exactly what it is. That would only be clear inside a more abstract rule. The best we can do is check if it already exists in our symbol table, and return the given type. If it doesn't exist, we'll just install it as an `TT_UNDEFINED` type. 

That's exactly what `getTypeElseInstall(const char *identifier, unsigned tt)` does. It's located in `semantics.c`. 

The next two rules refer to a function called `resolveClass`. It's also located in `semantics.c`, but I've copied it here for convenience.

```
unsigned resolveClass (const char *identifier, unsigned mask) {
    IdEntry *entry;

    // Verify: IdEntry exists. 
    if ((entry = tableContains(identifier)) == NULL) {
        fprintf(stderr, "Error: %s is undefined!\n", identifier);
        exit(EXIT_SUCCESS);
    }

    // Verify: Token-Type is of expected class.
    if ((entry->tt & mask) == 0) {
        fprintf(stderr, "Error: %s is not of class %u!\n", identifier, mask);
        exit(EXIT_SUCCESS);
    }

    // Resolve class to primitive (integer = 0, real = 1).
    return (entry->tt % 2);
}
```

It essentially takes an identifier, extracts the `IdEntry` for it (expecting it to exist), and then makes sure it is of the correct class (using a bitmask called `mask`). Finally, it resolves the class to the primitive it contains (as explained before). 

This makes sense in the context of the rules I'm using it in. One of them is clearly supposed to extract the value of a function, and the other the value of an indexed array. In both cases, you're going to expect an appropriate class (array or function) and want to resolve it down to the primitive types they contain (integer or real). 

The rest of the grammar is as follows: 

```
expression  : simpleExpression                            { $$ = $1; }
            | simpleExpression MP_RELOP simpleExpression  { $$ = resolveOperation($1, $3); }
            ;

simpleExpression  : term                                  { $$ = $1; }
                  | sign term                             { $$ = $2; }
                  | simpleExpression MP_ADDOP term        { $$ = resolveOperation($1, $3); }
                  ;

term  : factor                                            { $$ = $1 }
      | term MP_MULOP factor                              { $$ = resolveOperation($1, $3); }
      ;

factor  : MP_ID                                           { $$ = getTypeElseInstall(yytext, TT_UNDEFINED); }
        | MP_ID MP_POPEN expressionList MP_PCLOSE         { $$ = resolveClass(yytext, TC_FUNCTION); }
        | MP_ID MP_BOPEN expression MP_BCLOSE             { $$ = resolveClass(yytext, TC_ARRAY); }
        | MP_INTEGER                                      { $$ = TT_INTEGER; }
        | MP_REAL                                         { $$ = TT_REAL; }
        | MP_POPEN expression MP_PCLOSE                   { $$ = $2; }
        ;

sign  : MP_ADDOP
      ;
```

The `resolveOperation` function, found in `semantics.c` as well, simply ensures that the given primitives have matching classes. If they do not, it throws a warning, and type promotes the result to `real`. Simple enough.

I've not put too much thought into the rest of the grammar yet, and there remain more things to do. For one, I think the `term` rule should verify no division by zero occurs. 

EDIT: Can't do that if we're just returning token-types. There's no way to know what is being divided except that it is an integer or float. This makes things quite nasty... 