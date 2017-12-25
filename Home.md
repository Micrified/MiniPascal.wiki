Welcome to the MiniPascal wiki!

# Semantic Analysis

### Specifying YYTYPE

We first have to define what kinds of C objects or types will be returned for each nonterminal. For now, the chosen object is:

`union {
  IdEntry *stp;      // Symbol table pointer (identifiers).
  float fval;        // Floating point value (constants).
}`

If we encounter a pure constant, like `3.14`, then we can't really install it in a symbol table, since it doesn't have an associated identifier. So you would return a constant floating point value. I.E: `{ $$ = atof(yytext); }`. However, if it's an undeclared identifier, then you can't return a float value yet, so you need to return a link to the symbol table where it might be given more information later (like in an assignment). 

This seems okay, until you take a glance at the slides and notice that they seem to only provide one type for each nonterminal to return.

<img src="https://imgur.com/0Zvm1GU.png" width="400" height="300">


Factor is `fval`. This is okay for arithmetic expressions. Not so okay for this grammar where it may be undefined until later. So you can't really pick either. Maybe a union within a union would be allowed. Or we define the union to be what the nonterminal returns itself. That would work.

After consulting the TA's about this matter, I was asked the rhetorical question of whether or not one really needs to know _what_ identifier they've encountered, and that a good principle is that we don't need to actually store all the involved information. 

I'm not sure how exactly this will help solve this problem. I suppose what you want to do in principle is substitute into known variable and function names, their return value or type. But this doesn't seem to matter for my examples because you can't know what a variable type is until you've parsed the declaration completely. I'll have to give it a try and see if I can get things to work.

### ExpressionList Analysis

Let's start simple, and only try to specify how we'll analyze the sub grammar `<ExpressionList>`. 

### Factor
**Rule**: `Factor : Id | Id (<ExpressionList>) | Id[<Expression>] | Num | (<Expression>)`
1. Case `Id` : `{ $$ = installEntry(newIdEntry(installId(yytext))); }`

Here we simply e ... (TBC)