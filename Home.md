Welcome to the MiniPascal wiki!

# Semantic Analysis

### Specifying YYTYPE

We first have to define what kinds of C objects or types will be returned for each nonterminal. For now, the chosen object is:

```
union {
  IdEntry *stp;      // Symbol table pointer (identifiers).
  float fval;        // Floating point value (constants).
}
```

If we encounter a pure constant, like `3.14`, then we can't really install it in a symbol table, since it doesn't have an associated identifier. So you would return a constant floating point value. I.E: `{ $$ = atof(yytext); }`. However, if it's an undeclared identifier, then you can't return a float value yet, so you need to return a link to the symbol table where it might be given more information later (like in an assignment). 

This seems okay, until you take a glance at the slides and notice that they seem to only provide one type for each nonterminal to return.

<img src="https://imgur.com/0Zvm1GU.png" width="400" height="300">


Factor is `fval`. This is okay for arithmetic expressions. Not so okay for this grammar where it may be undefined until later. So you can't really pick either.

After consulting the TA's about this matter, I was asked the rhetorical question of whether or not one really needs to know _what_ identifier they've encountered, and that a good principle is that we don't need to actually store all the involved information. 

I think I understand a bit about how to design a better set of types for the semantic analyses. Let's start by some ground rules.

Variables may be:
1. An `integer`.
2. An array of `[integer]`.
3. A `real`.
4. An array of `[real]`

Variables may be assigned an `integer` value by:
1. Literal assignment.
2. Indexing an array of `[integer]`.
3. Being assigned the return value of a function returning an `integer`.

Variables may be assigned a `real` value by>
1. Literal assignment.
2. Indexing an array of `[real]`.
3. Being assigned the return value of a function returning a `real`.

Variables may also be 
```
%token MP_TYPE_INTEGER
%token MP_TYPE_REAL
%token MP_FUNCTION
%token MP_PROCEDURE
%token MP_ARRAY
%token MP_VAR
```

Upon encountering any identifiers, we should try to resolve them to either `MP_TYPE_INTEGER` or `MP_TYPE_REAL`. After all, any variable with a direct assignment or assigned the return value of a function should get one of these types. We do have a question of what to do for procedures though, that have no return value, and whether or not assigning a variable the result of a procedure is valid. I'm not sure about that for now, but what we can definitely do is assign identifiers types `MP_FUNCTION` or `MP_PROCEDURE` until they are resolved later. The same goes for arrays.

## ExpressionList Analysis

Before going onto analysis, a helper function I'll be using is the following:
```
/* Returns alternative token type if no IdEntry for given identifier */
unsigned try (const char *identifier, unsigned otherwise) {
  IdEntry *entry;
  if ((entry = tableContains(identifier)) == NULL) {
    return otherwise;
  }
  return entry->tt;
}
```
This function simply abstracts some redundant code and makes actions a lot less messy.

Let's start simple, and only try to specify how we'll analyze the sub grammar `<ExpressionList>`. 

### Factor
**Rule**: `Factor : Id | Id (<ExpressionList>) | Id[<Expression>] | Num | (<Expression>)`
1. Case `Id` : `{ $$ = try(yytext, MP_VAR); }`

An `Id` may be a function, the result
An `Id` is either undefined yet, or has been given a type in the symbol table. Therefore, what we want to do upon encountering an `Id` is try to fetch it's type. If it doesn't exist yet, it doesn't have one, and is unknown. If it does, we use that type as the return value. 