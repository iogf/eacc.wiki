Welcome to the yacc wiki!

In this document you'll find enough documentation to use yacc as
a parsing tool.

# Lexer

## Basic Example

~~~
from yacc.lexer import Lexer, LexMap, LexNode, XSpec
from yacc.token import Plus, Minus, LP, RP, Mul, Div, Num, Blank

class CalcTokens(XSpec):
    expression = LexMap()
    t_plus   = LexNode(r'\+', Plus)
    t_minus  = LexNode(r'\-', Minus)

    t_lparen = LexNode(r'\(', LP)
    t_rparen = LexNode(r'\)', RP)
    t_mul    = LexNode(r'\*', Mul)
    t_div    = LexNode(r'\/', Div)

    t_num    = LexNode(r'[0-9]+', Num, float)
    t_blank  = LexNode(r' +', Blank)

    expression.add(t_plus, t_minus, t_lparen, t_num, 
    t_blank, t_rparen, t_mul, t_div)

    root = [expression]

print('Example 1')
lex = Lexer(CalcTokens)
# data = '1+1+(3*2+4)+' * 80000 + '2'

data = '1+1+(3*2+4)'

tokens = lex.feed(data)
tk = list(tokens)
print('Consumed:', tk)
~~~

## Token Types

The process of tokenizing a document consists of defining a regex for each one of the
possible document tokens. A token is merely a class that is used to aggregate a type
to a specific string that was extracted from the document.

The token types are inherited from.

~~~python
token.TokType
~~~

There are some existing defined token types in the module.

~~~
yacc.token
~~~

However you're free to create yours.

## Token Extractors

Token extractors are used to extract tokens off the document. In yacc
there are two kind of token extractors. 

The LexNode class is used to extract
tokens that do not depend on next tokens.

The LexSeq extractor is used to extract tokens based on a lookahead condition.
It is ideal for extracting tokens like keywords or strings.

~~~python
from yacc.lexer import Lexer, LexMap, LexSeq, LexNode, SeqNode, XSpec
from yacc.token import DoubleQuote, String, Blank

class StringTokens(XSpec):
    lexmap = LexMap()

    t_dquote = LexSeq(SeqNode(r'\"', DoubleQuote),
    SeqNode(r'[^\"]+', String), SeqNode(r'\"', DoubleQuote))

    t_blank = LexNode(r' +', type=Blank)
    lexmap.add(t_dquote, t_blank)

    root = [lexmap]

lex = Lexer(StringTokens)
print('Example 1!')
data = '" This will"       "rock!"     "For sure!"'
tokens = lex.feed(data)
print('Consumed:', list(tokens))
~~~

The above example extracts strings off documents. It is not handling escape
sequences though.

## Discarded Tokens

## Sof/Eof Handling

## Lexical Errors 

## Positional Tracking

## Lexical Lookahead

## Lexical Precedence

## Multiple Maps

## Lexer Inheritance

## Debugging

# Parser

## Basic Example

## Sof/Eof Handling

## Rule Handles

## Character Literals

## Ambiguous Grammars

## Positional Tracking

## Empty Structs

## Multiple Structs

## Debugging
