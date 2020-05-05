Welcome to the eacc wiki!

In this document you'll find enough documentation to use eacc as
a parsing tool.

# Lexer

The lexer design is quite succinct. You define token extractors using classes. 
The order in which the extractors are defined it allows a fine control of what is
gonna be matched.

## Token class

The Token class is what token extractors produce when its regex's are matched against the 
document string.

~~~python
class Token:
    def __init__(self, data, type=None, value=None, 
        start=None, end=None):
~~~

The Token instance contains the attributes below.

**data**

The token raw string that was extracted.

**type**

The token type that was specified in the token extractor.

**value**

The casted data value when it is specified. 

**start**

The start of the token in the document string.

**end**

The end of the token in the document string.

## Token Types

A token has a type associated to it. When a chunk of text is matched against a token regex
it instantiates a Token class and a type is passed to it as an argument.

## Token Extractors

There are two kind of extractors. The LexTok class is used to extract tokens that do not demand 
a lexical lookahead. The most scenaries will demand just LexTok class to tokenize a document.

~~~python
class LexTok(XNode):
    def __init__(self, regstr, type=TokVal, cast=None, discard=False, wrapper=None):

~~~


**regstr**

The regex that corresponds to the token.

**type**

The token type.

**cast**

A function that receives the extracted string and can be used to cast
the token value. Like int, float etc.

**discard**

It defines whether the tokenn will be considered or not.

**wrapper**

A function that receives the regex match object and can be used to give better control
on what the Token instance will hold.

There are circumstances that it is necessary to extract tokens that are associated
with next tokens. For example when matching keywords in a programming language.

The below classes are used to handle these situations.

~~~python
class SeqTok(LexTok):
    def __init__(self, regstr, type=TokVal, cast=None, discard=False):
~~~

~~~python
class LexSeq(XNode):
    def __init__(self, *args, wrapper=None):
~~~

The SeqTok class arguments are the same given to LexTok. The piece of code below examplifies how it looks like.

### Basic Example

This example is used to tokenize keywords correctly. You define your extractors then set your document
token specification.

~~~python
from eacc.lexer import XSpec, Lexer, SeqTok, LexTok, LexSeq
from eacc.token import Keyword, Identifier, RP, LP, Colon, Blank

class KeywordTokens(XSpec):
    t_if = LexSeq(SeqTok(r'if', type=Keyword),
    SeqTok(r'\s+', type=Blank))

    t_blank  = LexTok(r' +', type=Blank)
    t_lparen = LexTok(r'\(', type=LP)
    t_rparen = LexTok(r'\)', type=RP)
    t_colon  = LexTok(r'\:', type=Colon)

    # Match identifier only if it is not an if.
    t_identifier = LexTok(r'[a-zA-Z0-9]+', type=Identifier)

    root = [t_if, t_blank, t_lparen, 
    t_rparen, t_colon, t_identifier]

lex = Lexer(KeywordTokens)
data = 'if ifnum: foobar()'
tokens = lex.feed(data)
print('Consumed:', list(tokens))
~~~

Would output.

~~~
[tau@archlinux demo]$ python keywords.py 
Consumed: [Keyword('if'), Blank(' '), Identifier('ifnum'), 
Colon(':'), Blank(' '), Identifier('foobar'), LP('('), RP(')')]
~~~

That basically means it will match 'if' only if it is followed by a string made of blank characters.
A given document token specification is defined as above. You inherit your document spec class from XSpec,
you define your extractors then you make a list of token extractors as above. 

The class attribute root will contain all extractors and it will be processed by the lexer to produce the tokens.

## Lexical Errors 

The Lexer class accepts an argument no_errors to allow the lexer tokenizing documents 
that aren't well formed in terms of token types. 

Whnn no_errors is False it will raise a LexError in case the document contains a string that 
wasn't consumed by any of the token extractors.

## Positional Tracking

The Token class has the attributes start and end to mean the token position in the document string.

~~~python
from eacc.lexer import Lexer, LexTok, XSpec
from eacc.token import Char

class CharTokens(XSpec):
    t_char  = LexTok(r'.', Char)
    root = [t_char]

data = 'abc'
lexer  = Lexer(CharTokens)
tokens = lexer.feed(data)

for ind in tokens:
    print('%s\nStart:%s\nEnd:%s\n' % (ind, ind.start, ind.end))

~~~

Would output:

~~~
[tau@archlinux demo]$ python chars.py 
Char('a')
Start:0
End:1

Char('b')
Start:1
End:2

Char('c')
Start:2
End:3

~~~

## Discarded Tokens

There will exist situations that some tokens aren't necessary and should be discarded. The token extractor
cnstructors receive a discard argument to avoid a given token to be considered.

You would merely need to do something like below to discard white space strings.

~~~python
    t_blank  = LexTok(r' +', Blank, discard=True)
~~~

# Parser

## Token Patterns

## Basic Example

## Character Literals

## Ambiguous Grammars

## Errors

## Multiple Structs



