Welcome to the yacc wiki!

In this document you'll find enough documentation to use yacc as
a parsing tool.

# Lexer

The lexer allows tokenizing complex structures easily. The approach consists
of defining multiple groups of token extractors and combining them together.

Such an approach has some degree of similarity with Backus-Naur notation on python classes
although it doesn't handle all general cases.

It permits validating some documents as well before the parsing step.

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
there are two kind of token extractors, the LexNode and LexSeq classes. 
These extractors instances are sequentially grouped by a LexMap class instance.

A LexMap instance holds regex extractors that are tested in a sequential order
against the input. When one of these extractors match then a token is generated.

The LexMap class constructor receives no parameter.

~~~python
class LexMap(XNode):
    def __init__(self):
~~~

You add both LexNode instances or LexSeq instances using the method.

~~~python
LexMap.add
~~~

In order to better clarify, a LexMap instance is a sequence of token extractor rules.

The LexNode class is used to extract tokens that do not depend on next tokens.
The LexNode constructor looks like.

~~~python
class LexNode(XNode):
    def __init__(self, regstr, type=TokVal, cast=None, discard=False):
~~~

The regstr parameter is the token regex, type is the token type and cast is usually a function
that converts the string into a specific type. It is useful when tokenizing numbers for example.
You could convert a given string into a float etc. The discard parameter means the token will not
be considered.

The LexSeq extractor is used to extract tokens based on a lookahead condition.
It is ideal for extracting tokens like keywords or strings.

The LexSeq constructor is defined below.

~~~python
class LexSeq(XNode):
    def __init__(self, *args):
        self.args = args
~~~

The parameter args is a sequence of SeqNode instances. The SeqNode class works
pretty much like the LexNode except it holds regex's for the LexSeq instance.

The LexSeq class is merely used to group regex's patterns that depend on each
other for the structure to be valid.

The SeqNode constructor is as follows:

~~~python
class SeqNode(LexNode):
    def __init__(self, regstr, type=TokVal, cast=None, discard=False):
~~~

As you can notice it receives the same arguments as the LexNode.

### Basic Example

The example below makes usage of both LexSeq and LexNode extractors.

Notice as the LexSeq is useful to correctly tokenize some strings into a handy
sequence of tokens. It automatically extracts the string content into a String token
and also it excludes the double quote chars.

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

## Token class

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

## Concrete Example

The below code tokenizes mathematical expressions.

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

That would output.

~~~
Example 1
Consumed: [Sof(''), Num('1'), Plus('+'), Num('1'), 
Plus('+'), LP('('), Num('3'), Mul('*'), Num('2'), 
Plus('+'), Num('4'), RP(')'), Eof('')]

~~~

## Sof/Eof 

Yacc generates automatically Sof and Eof tokens for specifying some grammar rules.
Whenever a document is tokenized it Sof and Eof will be prepended/appended to the sequence
of tokens.

## Lexical Errors 

When the document is not well formed it will generate a LexError exception.

The example below examplifies the scenaries.

~~~python
"""
This example tokenizes a document that is made up of sequences
of letters followed by blank characters. 

when a given set of non letter chars is used it generates
a lexical error. 

In the below example it generates an error due to mixing up
digits.
"""

from yacc.lexer import Lexer, LexMap, LexNode, XSpec
from yacc.token import Letter, Blank

class LetterTokens(XSpec):
    lexmap   = LexMap()
    t_blank  = LexNode(r' +', Blank)
    t_letter = LexNode(r'[a-zA-Z]', Letter)

    lexmap.add(t_letter, t_blank)
    root = [lexmap]

print('Example 1')
lex = Lexer(LetterTokens)
data = 'abc def uoc 123'
tokens = lex.feed(data)
print('Consumed:', list(tokens))
~~~

That would output.

~~~
Example 1
Traceback (most recent call last):
  File "letter_lexer.py", line 19, in <module>
    print('Consumed:', list(tokens))
  File "/usr/lib/python3.8/site-packages/yacc/lexer.py", line 24, in feed
    yield from tseq
  File "/usr/lib/python3.8/site-packages/yacc/lexer.py", line 35, in process
    self.handle_error(data, pos)
  File "/usr/lib/python3.8/site-packages/yacc/lexer.py", line 49, in handle_error
    raise LexError(msg)
yacc.lexer.LexError: Unexpected token: '123'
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

## Discarded Tokens

When one want to discard tokens it is made as follow.

~~~python
class GrammarTokens(XSpec):
    lexmap = LexMap()
    t_token = LexNode(r'regex', type=sometype)
    t_blank  = LexNode(r' +', type=Blank, discard=True)
    lexmap.add(t_token, t_blank)
~~~

In the above example it discards the blank chars.

## Lexical Lookahead/Lexical Precedence

The LexSeq class is used to tokenize structures of a document that obey a given criteria. It is quite
useful to tokenize keywords correctly.

~~~python
"""
"""

from yacc.lexer import XSpec, Lexer, LexMap, SeqNode, LexNode, LexSeq
from yacc.token import Keyword, Identifier, RP, LP, Colon, Blank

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
Consumed: [Sof(''), Keyword('if'), Blank(' '), 
Identifier('ifnum'), Colon(':'), Blank(' '), 
Identifier('foobar'), LP('('), RP(')'), Eof('')]
~~~

The LexSeq class can be used with other LexMap's instances to validate more complex structures.

The lexical extractors are tested against the document in a sequential order. It allows to have
similar regex's to extract specific tokens depending on the context they appear.

In the above example, if t_identifier is added first to the lexmap then it would match incorrectly
the keywords in the document. The order in which extractors are added it matters.

## Rule Repeation

The lexer also provides rule repeation to be used to express
a specific pattern length.

The class below is used for such.

~~~python
yacc.lexer.R
~~~

The example below shows a simple usage.

~~~python
"""
The example below  tokenizes numbers whose number of digits is 3 <= n < 6.

When the number of digits is not in that range then it raises an error.
Thus the string below would give a lexical error.

    12 31 445
"""

from yacc.lexer import Lexer, LexMap, SeqNode, R, LexSeq, LexNode, XSpec
from yacc.token import Num, Blank

class NumsTokens(XSpec):
    lexmap  = LexMap()
    t_blank = LexNode(r' +', Blank)
    t_num   = SeqNode(r'[0-9]', Num)

    t_elem  = LexSeq(R(t_num, 3, 6))

    lexmap.add(t_elem, t_blank)
    root = [lexmap]

print('Example 1')
lex = Lexer(NumsTokens)
data = '332 3445 11234'
tokens = lex.feed(data)
print('Consumed:', list(tokens))
~~~

That would output:

~~~
Example 1
Consumed: [Sof(''), Num('3'), Num('3'), Num('2'), 
Blank(' '), Num('3'), Num('4'), Num('4'), Num('5'), 
Blank(' '), Num('1'), Num('1'), Num('2'), Num('3'), 
Num('4'), Eof('')]
~~~

The constructor of the class looks like:

~~~python
class R(XNode):
    def __init__(self, lex, min=1, max=9999999999999):
~~~

Where the argument lex can be a LexNode, SeqNode, LexMap or even a LexSeq instance.
The min and max define the amount of times the given class extractor has to succeed
in order for the outer pattern to succeed.

## Document Validation

The lexer can be used to tokenize and also validate some complex structures.

The example below shows the implementation of tokenizing a sequence of arguments.

~~~python
"""
The example below shows how to tokenize and also validate
a sequence of arguments like:

    1,2,3,4, ...
"""

from yacc.lexer import Lexer, LexMap, SeqNode, R, LexSeq, XSpec
from yacc.token import Num, Comma

class ArgsTokens(XSpec):
    lexmap  = LexMap()
    t_comma = SeqNode(r'\,', Comma)
    t_num   = SeqNode(r'[0-9]+', Num)

    t_elem  = LexSeq(t_comma, t_num)
    t_args  = LexSeq(t_num, R(t_elem, 0))

    lexmap.add(t_args)
    root = [lexmap]

print('Example 1')
lex = Lexer(ArgsTokens)
data = '1,2,3,4,5'
tokens = lex.feed(data)
print('Consumed:', list(tokens))
~~~

The above example would output:

~~~
Example 1
Consumed: [Sof(''), Num('3'), Num('3'), Num('2'), 
Blank(' '), Num('3'), Num('4'), Num('4'), Num('5'), 
Blank(' '), Num('1'), Num('1'), Num('2'), Num('3'), 
Num('4'), Eof('')]
~~~

The example below tokenizes and validate tuples. When the tuple string
is not mapped to a valid tuple structure then it raises an error.

~~~python
from yacc.lexer import Lexer, LexMap, SeqNode, R, LexSeq, LexNode, XSpec
from yacc.token import Num, LP, RP, Blank, Comma

class TupleTokens(XSpec):
    lexmap  = LexMap()
    t_paren = LexSeq(SeqNode(r'\(', LP), 
    R(lexmap, 0), SeqNode(r'\)', RP))

    t_blank = LexNode(r' +', Blank)

    t_elem  = LexNode(r'[0-9]+', Num)

    lexmap.add(t_paren, t_elem, t_blank)
    root = [lexmap]

print('Example 1')
lex = Lexer(TupleTokens)
data = '(1 1 2) (1 2))'
tokens = lex.feed(data)
print('Consumed:', list(tokens))
~~~

That would give:

~~~
acc.lexer.LexError: Unexpected token: ')'
~~~

## Multiple Maps

Consider the problem of tokenizing structures like below:

~~~
([1 [2]] 3 [1] (1 2 3))
~~~

That means you can have lists inside tuples but not tuples inside lists.

~~~
"""
"""

from yacc.lexer import Lexer, LexSeq, SeqNode, R, LexMap, LexNode, XSpec
from yacc.token import Blank, Num, LP, RP, RB, LB

class TupleTokens(XSpec):
    lex_tuple  = LexMap()
    lex_list  = LexMap()

    t_paren = LexSeq(SeqNode(r'\(', LP), 
    R(lex_tuple, 0), SeqNode(r'\)', RP))

    t_bracket = LexSeq(SeqNode(r'\[', LB), 
    R(lex_list, 0), SeqNode(r'\]', RB))

    t_blank = LexNode(r' +', Blank)
    t_elem  = LexNode(r'[0-9]+', Num)

    lex_tuple.add(t_paren, t_bracket, t_elem, t_blank)

    lex_list.add(t_bracket, t_elem, t_blank)

    root = [lex_tuple]

print('Example 1')
lexer  = Lexer(TupleTokens)
data = '((1 2) ([3 [1] 4] ([1 [1] 2]) 2))'
tokens = lexer.feed(data)
print('Consumed:', list(tokens))

~~~

Which would output.

~~~
Consumed: [Sof(''), LP('('), LP('('), Num('1'), Blank(' '), 
Num('2'), RP(')'), Blank(' '), LP('('), LB('['), Num('3'), 
Blank(' '), LB('['), Num('1'), RB(']'), Blank(' '), Num('4'), 
RB(']'), Blank(' '), LP('('), LB('['), Num('1'), Blank(' '), 
LB('['), Num('1'), RB(']'), Blank(' '), Num('2'), RB(']'), 
RP(')'), Blank(' '), Num('2'), RP(')'), RP(')'), Eof('')]
~~~

A good way to think about LexMap's instances it is imagining it as a sequence of token
extractors that will be tested against the document string. These sequences of token
extractors can be combined with each other to form more complex patterns.

In the above example it tokenizes the structure and also check for its correctness
in the lexical step. You don't necessarily need to check for structure validity in the
lexical step at all. It is useful only in some specific cases.

# Parser

The parser works with an exhaustion method. Token patterns are evaluated to a type
then rematched again against the existing patterns. The final structure has
to be a pattern as well. Otherwise it results in an error.

The approach is quite simple but very handy to handle a lot of complexity coming
from parsing documents.

## Token Patterns

Token patterns when matched are converted into ParseTree lists that have a type.
The ParseTree will be matched against the existing patterns again. 

The Struct class holds these token patterns that are described using the Rule class.
It is possible to have multiple structs holding multiple rules.

The Rule class constructor looks like.

~~~python
class Rule:
    def __init__(self, *args, up=(), type=None):
~~~

The args parameter consists of a sequence of token types that should be matched. The up parameter
is a sequence of rules that determin the precedence that should be followed.

Thus a given rule x will be matched only if it doesn't match the rules in up. It is a lookahead
mechanism.

The type parameter is the type of the pattern when it is matched. The process is continous
until it results in a structure like:

~~~
Sof expression Eof
~~~

Where expression may be something else like a Num for example.

## Basic Example

The example below shows the implementation of a simple expression calculator.

~~~python

from yacc.yacc import Rule, Grammar, Struct, Yacc
from yacc.lexer import Lexer, LexMap, LexNode, XSpec
from yacc.token import Plus, Minus, LP, RP, Mul, Div, Num, Blank, Sof, Eof

class CalcTokens(XSpec):
    # The set of tokens that is used in the grammar.
    expression = LexMap()

    # Used to extract the tokens.
    t_plus   = LexNode(r'\+', Plus)
    t_minus  = LexNode(r'\-', Minus)

    t_lparen = LexNode(r'\(', LP)
    t_rparen = LexNode(r'\)', RP)
    t_mul    = LexNode(r'\*', Mul)
    t_div    = LexNode(r'\/', Div)

    t_num    = LexNode(r'[0-9]+', Num, float)
    t_blank  = LexNode(r' +', Blank, discard=True)

    expression.add(t_plus, t_minus, t_lparen, t_num, 
    t_blank, t_rparen, t_mul, t_div)

    root = [expression]

class CalcGrammar(Grammar):
    # The grammar struct.
    expression = Struct()

    # The token patterns when matched them become
    # ParseTree objects which have a type.
    r_paren = Rule(LP, Num, RP, type=Num)
    r_div   = Rule(Num, Div, Num, type=Num)
    r_mul   = Rule(Num, Mul, Num, type=Num)
    o_div   = Rule(Div)
    o_mul   = Rule(Mul)

    r_plus  = Rule(Num, Plus, Num, type=Num, up=(o_mul, o_div))
    r_minus = Rule(Num, Minus, Num, type=Num, up=(o_mul, o_div))

    # The final structure that is consumed. Once it is
    # consumed then the process stops.
    r_done  = Rule(Sof, Num, Eof)

    expression.add(r_paren, r_plus, r_minus, r_mul, r_div, r_done)
    root = [expression]

# The handles mapped to the patterns to compute the expression result.
def plus(expr, sign, term):
    return expr.val() + term.val()

def minus(expr, sign, term):
    return expr.val() - term.val()

def div(term, sign, factor):
    return term.val()/factor.val()

def mul(term, sign, factor):
    return term.val() * factor.val()

def paren(left, expression, right):
    return expression.val()

def done(sof, num, eof):
    print('Result:', num.val())
    return num.val()

data = '2 * 5 + 10 -(2 * 3 - 10 )+ 30/(1-3+ 4* 10 + (11/1))' 
lexer  = Lexer(CalcTokens)
tokens = lexer.feed(data)
yacc   = Yacc(CalcGrammar)

# Link the handles to the patterns.
yacc.add_handle(CalcGrammar.r_plus, plus)
yacc.add_handle(CalcGrammar.r_minus, minus)
yacc.add_handle(CalcGrammar.r_div, div)
yacc.add_handle(CalcGrammar.r_mul, mul)
yacc.add_handle(CalcGrammar.r_paren, paren)
yacc.add_handle(CalcGrammar.r_done, done)

ptree = yacc.build(tokens)
ptree = list(ptree)
~~~

## Pattern Length

The class below is used to express pattern length.

~~~python
yacc.yacc.T
~~~

The class constructor looks like.

~~~python
class T:
    def __init__(self, token, min=1, max=9999999999999):
~~~

Where token is either a Token or a Struct instance.

The example below shows a simple application of such a tool.

~~~python
from yacc.lexer import Lexer, LexMap, LexNode, XSpec
from yacc.yacc import Grammar, Rule, T, Yacc, Struct
from yacc.token import Blank, Num, Sof, Eof, LP, RP

class TupleTokens(XSpec):
    lexmap = LexMap()
    r_lparen = LexNode(r'\(', LP)
    r_rparen = LexNode(r'\)', RP)

    r_num    = LexNode(r'[0-9]+', Num)
    r_blank  = LexNode(r' +', Blank, discard=True)

    lexmap.add(r_lparen, r_rparen, r_num, r_blank)
    root = [lexmap]

class TupleGrammar(Grammar):
    struct = Struct()

    # It means to accumulate as many Num tokens as possible.
    g_num = T(Num, min=1)

    # Then we trigge such a pattern in this rule.
    r_paren = Rule(LP, g_num, RP, type=Num)
    r_done  = Rule(Sof, Num, Eof)

    struct.add(r_paren, r_done)
    root = [struct]

def done(sof, expr, eof):
    print('Result:', expr)

print('Example 1')
lexer  = Lexer(TupleTokens)
yacc   = Yacc(TupleGrammar)
yacc.add_handle(TupleGrammar.r_done, done)

data   = '(1 (2 3) 4 (5 (6) 7))'
tokens = lexer.feed(data)
ptree  = yacc.build(tokens)
ptree  = list(ptree)

~~~

## Character Literals

The TokVal class is used to specify tokens based on value but not on type.

The example below shows how to make usage of the TokVal to match literal strings.

~~~python
from yacc.yacc import Yacc,  Rule, Grammar, Struct
from yacc.lexer import XSpec, Lexer, LexMap, LexNode, TokVal
from yacc.token import Token, Blank, Eof, Sof, Num, Plus, Blank

class NumTokens(XSpec):
    lexmap  = LexMap()
    t_num = LexNode(r'[1-9]+', type=Num)
    t_plus = LexNode(r'\+', type=Plus)

    t_blank = LexNode(r' +', type=Blank, discard=True)
    lexmap.add(t_num, t_plus, t_blank)

    root = [lexmap]

class NumGrammar(Grammar):
    type0   = Struct()
    type1   = Struct()

    r_type0 = Rule(TokVal('1'), TokVal('+'), TokVal('2'), type=type0)
    type0.add(r_type0)

    r_type1 = Rule(type0, TokVal('+'), TokVal('2'), type=type1)
    r_end   = Rule(Sof, type1, Eof)
    type1.add(r_type1, r_end)

    root = [type0, type1]

data = '1 + 2 + 2'
lexer = Lexer(NumTokens)
yacc  = Yacc(NumGrammar)
tokens = lexer.feed(data)
ptree  = yacc.build(tokens)
print('Consumed:', list(ptree))

~~~

That would print.

~~~
Consumed: [[Num('1'), Plus('+'), Num('2')], [[Num('1'), Plus('+'), 
Num('2')], Plus('+'), Num('2')], [Sof(''), [[Num('1'), Plus('+'), 
Num('2')], Plus('+'), Num('2')], Eof('')]]
~~~

## Ambiguous Grammars

It is possible to handle ambiguous grammar in a succinct manner. The example below
demonstrates how to do so.

~~~
from yacc.yacc import Rule, Grammar, Struct, Yacc
from yacc.lexer import Lexer, LexMap, LexNode, XSpec
from yacc.token import Plus, Minus, LP, RP, Mul, Div, Num, Blank, Sof, Eof

class CalcTokens(XSpec):
    # The set of tokens that is used in the grammar.
    expression = LexMap()

    # Token extractors. When it matches the regex's it instantiate
    # a Token class with the specified type.
    t_plus  = LexNode(r'\+', Plus)
    t_minus = LexNode(r'\-', Minus)

    t_lparen = LexNode(r'\(', LP)
    t_rparen = LexNode(r'\)', RP)
    t_mul    = LexNode(r'\*', Mul)
    t_div    = LexNode(r'\/', Div)

    # Automatically convert the token value to a float.
    t_num    = LexNode(r'[0-9]+', Num, float)

    # White spaces are discarded.
    t_blank  = LexNode(r' +', Blank, discard=True)

    expression.add(t_plus, t_minus, t_lparen, t_num, 
    t_blank, t_rparen, t_mul, t_div)

    # You can model your lexer with multiple LexMap
    # instances and combine them with LexSeq it turns possible
    # and easy to validate documents in the lexical step.
    root = [expression]

class CalcGrammar(Grammar):
    # A mathematical expression is a structure
    # of data.
    expression = Struct()
    
    # The rules to parse the structure.
    r_paren = Rule(LP, expression, RP, type=expression)
        
    # The resulting parse tree will have type expression it will be
    # rematched again against all the rules.
    r_div   = Rule(expression, Div, expression, type=expression)
    r_mul   = Rule(expression, Mul, expression, type=expression)

    # The lookahead rules to fix ambiguity.
    o_div   = Rule(Div)
    o_mul   = Rule(Mul)

    r_plus  = Rule(expression, Plus, expression, 
    type=expression, up=(o_mul, o_div))

    r_minus = Rule(expression, Minus, expression, 
    type=expression, up=(o_mul, o_div))

    # When a Num is matched it is associated to the type
    # expression then rematched against the previous rules
    r_num = Rule(Num, type=expression)

    # When a math expression is fully evaluated it will result
    # in the below pattern. This rule is used to consume the resulting
    # structure. Sof stands for stard of file. 
    #
    # The resulting structure will contain the math expression
    # value.
    r_done  = Rule(Sof, expression, Eof)

    expression.add(r_paren, r_plus, r_minus, 
    r_mul, r_div, r_num, r_done)

    # You can define multiple structures to simplify
    # handling more complex grammars and combine them
    # inside rules.
    root = [expression]

def plus(expr, sign, term):
    return expr.val() + term.val()

def minus(expr, sign, term):
    return expr.val() - term.val()

def div(term, sign, factor):
    return term.val()/factor.val()

def mul(term, sign, factor):
    return term.val() * factor.val()

def paren(left, expression, right):
    return expression.val()

def num(num):
    """
    The result will be a ParseTree instance with type
    expression and value equal to the token num.
    """
    return num.val()

def done(sof, expression, eof):
    """
    When this pattern is trigged then the expression is
    fully evaluated. 
    """
    print('Result:', expression.val())
    return expression.val()


data = '2 * 5 + 10 -(2 * 3 - 10 )+ 30/(1-3+ 4* 10 + (11/1))'
lexer  = Lexer(CalcTokens)
tokens = lexer.feed(data)
yacc   = Yacc(CalcGrammar)

# Map the patterns to handles to evaluate the expression.
yacc.add_handle(CalcGrammar.r_plus, plus)
yacc.add_handle(CalcGrammar.r_minus, minus)
yacc.add_handle(CalcGrammar.r_div, div)
yacc.add_handle(CalcGrammar.r_mul, mul)
yacc.add_handle(CalcGrammar.r_paren, paren)
yacc.add_handle(CalcGrammar.r_done, done)
yacc.add_handle(CalcGrammar.r_num, num)

# Finally build the AST.
ptree = yacc.build(tokens)
ptree = list(ptree)
~~~

However it is not quite optmal because it takes some extra steps turning Num tokens
into expression type. It shouldn't need that step if it were turning math operationn results
into PTree instances of type Num. 

## Errors

When you have defined a grammar that is correct and a given document is not well formed
then it will result in an YaccError exception.

It happens when the document wasn't entirely consumed by the defined rules.

## Multiple Structs

You can define multiple structs to model your grammar. It is pretty much like what you can
do in the lexer step.

