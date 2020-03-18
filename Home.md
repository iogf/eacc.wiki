Welcome to the yacc wiki!

In this document you'll find enough documentation to use yacc as
a parsing tool.

# Lexer

## Basic Example

~~~python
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

That would print.

~~~
Example 1!
Consumed: [Sof(''), DoubleQuote('"'), String(' This will'), 
DoubleQuote('"'), Blank('       '), DoubleQuote('"'), 
String('rock!'), DoubleQuote('"'), Blank('     '), 
DoubleQuote('"'), String('For sure!'), 
DoubleQuote('"'), Eof('')]
~~~

The above example extracts strings off documents. It is not handling escape
sequences though.

## Token class/Discarded Tokens

When a regex matches it instantiates a Token class. The Token class
has the following constructor.

~~~python
class Token:
    def __init__(self, data, type=None, cast=None, 
        start=None, end=None, discard=False):
~~~

Where data is the string matched, type is the type you have specified, cast is a function
that can be used to turn the string into another data type. 

The start and end are the position of the string in the document. The discard
argument is used to specify when the token shouldn't be considered.

## Sof/Eof Handling

Yacc generates automatically Sof and Eof tokens for specifying some grammar rules.
Whenever a document is tokenized it Sof and Eof will be prepended/appended to the sequence
of tokens.

## Lexical Errors 

When the document is not well formed it will generate a LexError exception.

~~~python
from yacc.lexer import Lexer, LexMap, SeqNode, LexLink, LexSeq, LexNode, XSpec
from yacc.token import Num, LP, RP, Blank, Comma

class TupleTokens(XSpec):
    lexmap  = LexMap()
    t_paren = LexSeq(SeqNode(r'\(', LP), 
    LexLink(lexmap), SeqNode(r'\)', RP))

    t_elem  = LexSeq(SeqNode(r',', Comma), LexLink(lexmap))
    t_num   = LexNode(r'[0-9]+', Num)
    t_blank = LexNode(r' +', Blank)

    lexmap.add(t_paren, t_elem, t_num, t_blank)
    root = [lexmap]

print('Example 1')
lex = Lexer(TupleTokens)
data = '(1, 1, 2, (3)))'
tokens = lex.feed(data)
print('Consumed:', list(tokens))
~~~

That would give:

~~~
acc.lexer.LexError: Unexpected token: ')'
~~~

## Positional Tracking

When a token is extracted it contains positional information. The start and end
of the matched toke string.

~~~python
from yacc.lexer import Lexer, LexMap, LexNode, XSpec
from yacc.token import Char

class CharTokens(XSpec):
    lexmap = LexMap()

    t_char  = LexNode(r'.', Char)
    lexmap.add(t_char)

    root = [lexmap]

data = 'abc'
lexer  = Lexer(CharTokens)
tokens = lexer.feed(data)

for ind in tokens:
    print('%s\nStart:%s\nEnd:%s\n' % (ind, ind.start, ind.end))
~~~

Would output:

~~~
Sof('')
Start:None
End:None

Char('a')
Start:0
End:1

Char('b')
Start:1
End:2

Char('c')
Start:2
End:3

Eof('')
Start:None
End:None
~~~

## Lexical Lookahead/Lexical Precedence

The LexSeq class is used to tokenize structures of a document that obey a given criteria. It is quite
useful to tokenize keywords correctly.

~~~python
from yacc.lexer import XSpec, Lexer, LexMap, SeqNode, LexNode, LexSeq
from yacc.token import Token, Keyword, Identifier, RP, LP, Colon, Blank

class KeywordTokens(XSpec):
    lexmap = LexMap()
    t_if = LexSeq(SeqNode(r'if', type=Keyword),
    SeqNode(r'\s+', type=Blank))

    t_blank  = LexNode(r' +', type=Blank)
    t_lparen = LexNode(r'\(', type=LP)
    t_rparen = LexNode(r'\)', type=RP)
    t_colon  = LexNode(r'\:', type=Colon)

    # Match identifier only if it is not an if.
    t_identifier = LexNode(r'[a-zA-Z0-9]+', type=Identifier)

    lexmap.add(t_if, t_blank, t_lparen, 
    t_rparen, t_colon, t_identifier)
    root = [lexmap]

lex = Lexer(KeywordTokens)
data = 'if ifnum: foobar()'
tokens = lex.feed(data)
print('Consumed:', list(tokens))
~~~

That gives you:

~~~
[tau@archlinux demo]$ python keywords.py 
Consumed: [Sof(''), Keyword('if'), Blank(' '), Identifier('ifnum'), Colon(':'), Blank(' '), Identifier('foobar'), LP('('), RP(')'), Eof('')]
~~~

The LexSeq class can be used with other LexMap's instances to validate more complex structures.

The lexical extractors are tested against the document in a sequential order. It allows to have
similar regex's to extract specific tokens depending on the context they appear.

In the above example, if t_identifier is added first to the lexmap then it would match incorrectly
the keywords in the document. The order in which extractors are added it matters.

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
