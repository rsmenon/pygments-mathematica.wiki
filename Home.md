# Ideas and requirements for implementing a full parser

Here are some ideas that I, [halirutan](https://github.com/halirutan), consider important when we try to implement a full-fledged Mathematica parser for pygments to support very advanced highlighting for patterns and local variables. I hope that some of my experiences and difficulties I had when working on the [Mathematica IntelliJ Plugin parser](https://github.com/halirutan/Mathematica-IntelliJ-Plugin) will be helpful to make this adventure as painless as possible. When I speak about "the plugin", I'm always referring to the Mathematica IntelliJ Plugin.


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

Other minor, but still important things are that we need to track the recursion depth, because on depth 0, which is "file scope", we are allowed to make separate expressions by a newline. If you are inside e.g. a List, a newline is considered to be a multiplication at some point. Confusing examples: At file scope, this here

    a
    -b

are two separate expressions `a` and `-b` that are evaluated one after another. This here

    a-
    b

is the expression `a-b`. Inside a list, both examples are a subtraction. Something like

    a + b
    c

are two separate expressions at file scope but inside a list or a group, it is `a+b*c`.
Therefore, it is not sufficient to get the next operator-parselet by looking at the token. We need to look at important line breaks too and manually use `Times` as operator if required. This is done (probably not in the best way) with `myImportantLinebreakHandler.hadLineBreak()` inside the method `getInfixOrMultiplyParselet`.

## What we could learn from the IntelliJ framework

### Parse trees represented by parenthesized nested expressions

For the creation of the tree, IntelliJ uses annotated markers that bracket expressions. The expression `a+b*c` would be `((a),+,((b),*,(c)))` and each bracket pair knows what kind of node it is. During the work of each parselet, it can insert and close such bracket-marks creating the AST on its way. The interface to this marker class and the tree-builder itself is worth a detailed look. It is Ideas central structure for a builder that has access to the lexer tokes, can access the code-text and builds the tree. It is heavily documented and we should steal some ideas from there: [PsiBuilder.java](https://github.com/halirutan/intellij-community/blob/master/platform/core-api/src/com/intellij/lang/PsiBuilder.java)

### Two different kinds of tree

This is important: Idea basically has two kinds of tree, (1) an AST and (2) a program structure interface (PSI). The AST is transparently visible through the PSI and what I do in the parselets is building basically building only the PSI. The AST is formed automatically. The idea behind it is very simple. Assume these two examples `a+b` and `Plus[a,b]`. The AST for them is `((a),+,(b))` and `(Plus,[,(a,b),])` (if we consider `Sequence` an additional node). The problem is, that both expressions are equivalent and while the AST is a *tree over tokens only*, the PSI can represent this by information and store both versions as `Plus[a,b]`.

This is one point in the Plugin implementation that is source of constant annoyances. Let me give a simple example why. When I parse `RuleDelayed[a,b]`, then I use the [FunctionCallParselet.java](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/develop/src/de/halirutan/mathematica/parsing/prattparser/parselets/FunctionCallParselet.java) which does not look at the head (which is the `left` operator in line 48). Therefore, it is always parsed as a function call with head `RuleDelayed`. When I'm trying to make pattern highlighting, and I want to support it for 

    RuleDelayed[a_, a+a]

then I need to go through the whole tree and look at every function call to find out whether it has the head `RuleDelayed`.

The same is true for highlighting of `Module`, `Block`, `Table` and friends. Maybe this OK, because you can never do it right since someone could come up with e.g. `ToExpression["RuleDelayed"][a_, a+a]`, but I wanted to make this particular point clear because I have to workaround this in every function that analyses code: highlighing, local variable matching, etc..

The downside would be, that PSI *RuleDelayed* nodes could then have different structures. While this `a_ :> a` would be represented as 

    RuleDelayed(Blank(Symbol(a)),Token(RuleDelayed),Symbol(a))

this `RuleDelayed[a_,a]` would be represented as

    RuleDelayed(Symbol(RuleDelayed), Token([), Blank(Symbol(a)), Symbol(a))

The PSI class RuleDelayed would need to take which one of its children is the pattern `a_` and replacement `a`, but at least the logic for this would be at a central place in the RuleDelayed class. In the plugin, this logic is widespread between different node visitor implementations. 

### Difficulties between Part and a function call

Not sure you already handle this, but be aware of the lexer/parsing problems with `Part` and function calls. Assume the following example

    a[[ f[1+g[3]] ]]

This makes clear why you cannot match `]]` in a lexer as *closing part* and it is the reason why I don't even match `[[`. I'm really parsing `Part` inside the `FunctionCallParselet`. So when I see a `[`, I assume it's a function all and then, I'll check whether there is a second `[` and return a `Part` node.

This, and association slot expressions like `#["blub"]` are the reason why `FunctionCallParselet` is rather long.