# Ideas and requirements for implementing a full parser

## Background

We will try to steal as much from the [Mathematica IntelliJ Plugin parser](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/tree/develop/src/de/halirutan/mathematica/parsing) which uses a so-called Pratt-parser after [Vaughan Pratt](https://en.wikipedia.org/wiki/Vaughan_Pratt). The publications of Pratt is rather cryptic, but there are easy tutorials [here](http://journal.stuffwithstuff.com/2011/03/19/pratt-parsers-expression-parsing-made-easy/), [here](http://effbot.org/zone/simple-top-down-parsing.htm) and [here](http://javascript.crockford.com/tdop/tdop.html) that communicate the idea very nicely.

## How to navigate through the Java implementation of the parser

### Understanding how each specific operator is parsed

In a Pratt-parser, every token that comes from the lexer is regarded as an *operator* that has a corresponding parselet (a small parser for a particular expression like a Plus expression).Therefore, we need a parselet for every possible token. Parselets aka operators can be prefix, infix or postfix and, yes, we can map every expression on this scheme. So for instances a group-operator (parenthesis around an expression) is just a prefix operator that additionally, is required to read the closing `)` at the end. Just look at [GroupParselet.java](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/develop/src/de/halirutan/mathematica/parsing/prattparser/parselets/GroupParselet.java) to see that the `(`-operator does nothing more than (1) move the lexer-forward and parse the contents as a new expression and (2) check for the closing `)`.

The centralized way to find the corresponding parselet to a lexer token is given in the file [ParseletProvider.java](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/develop/src/de/halirutan/mathematica/parsing/prattparser/ParseletProvider.java).
This has proven to be very convenient, since we have all operators, their precedence and their grouping direction at one place. There, all parselets are registered into translation maps `token` <-> `parselet`. Note, that we only have infix-parselets and prefix-parselets. A postfix operator is just an infix operator where we don't parse the second argument (see [PostfixOperatorParselet.java](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/develop/src/de/halirutan/mathematica/parsing/prattparser/parselets/PostfixOperatorParselet.java)).

Many operators can be parsed with the same standard-code and therefore, a registration line like 

    infixRight(MathematicaElementTypes.SET, MathematicaElementTypes.SET_EXPRESSION, 6);

will use the default [infix operator parselet](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/develop/src/de/halirutan/mathematica/parsing/prattparser/parselets/InfixOperatorParselet.java) where the precedence is 6 and the operator is right-associative. 

If there is a need to do something special, than we can register a parselet by giving a specific implementation. For instance the `name::msg` operator is special as there are certain restrictions what `msg` can be and there is a form `symbol::name::language` which is parsed into one `MessageName` node. Therefore, this is registered with a specific implementation class

    register(MathematicaElementTypes.DOUBLE_COLON, MathematicaElementTypes.MESSAGE_NAME_EXPRESSION, new MessageNameParselet(78));


### The main loop of parsing code

The main parsing function  of an expression is stunningly short and easy and you find it [here in MathematicaParser.java](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/develop/src/de/halirutan/mathematica/parsing/prattparser/MathematicaParser.java#L131-L164). If you want to understand the most crucial core idea of the precedence parsing, just use the two simple examples `a+b*c` and `a*b+c` and follow the code there and the code in [InfixOperatorParselet](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/develop/src/de/halirutan/mathematica/parsing/prattparser/parselets/InfixOperatorParselet.java). The most crucial part is to understand how line 157

      if (precedence >= infix.getMyPrecedence()) {
        break;
      }

makes that the above expressions are parsed into the correct syntax tree (AST). Especially, please note how you can achieve right-associative operators, by decreasing the operators precedence a tiny on the [recursive parse call](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/develop/src/de/halirutan/mathematica/parsing/prattparser/parselets/InfixOperatorParselet.java#L55) so that the second operator binds stronger in e.g. `a->b->c` which is indeed parsed as `a->(b->c)`.

Other minor, but still important things are that we need to track the recursion depth, because on depth 0, which is "file scope", we are allowed to make separate expressions by a newline. If you inside another expression (like a list or a group), a newline is considered to be a multiplication iff the expression in the first line is complete! Confusing examples: At file scope, this here

    a
    -b

are two separate expressions `a` and `-b` that are evaluated one after another. This here

    a-
    b

is the expression `a-b`. Inside a list, both examples are a subtraction. Therefore, it is not sufficient to get the next operator-parselet by looking at the token. We need to look at important line breaks too and manually use `Times` as operator if required. This is done (probably not in the best way) with `myImportantLinebreakHandler.hadLineBreak()` inside the method `getInfixOrMultiplyParselet`.

