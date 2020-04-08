Welcome to the eacc wiki!

In this document you'll find enough documentation to use eacc as
a parsing tool.


# Lexer

## Token Types

## Token Extractors

## Lexical Errors 

## Positional Tracking

## Discarded Tokens

## Lexical Lookahead

## Rule Repetition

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

from eacc.eacc import Rule, Grammar, Struct, Eacc
from eacc.lexer import Lexer, LexMap, LexNode, XSpec
from eacc.token import Plus, Minus, LP, RP, Mul, Div, Num, Blank, Sof, Eof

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
eacc   = Eacc(CalcGrammar)

# Link the handles to the patterns.
eacc.add_handle(CalcGrammar.r_plus, plus)
eacc.add_handle(CalcGrammar.r_minus, minus)
eacc.add_handle(CalcGrammar.r_div, div)
eacc.add_handle(CalcGrammar.r_mul, mul)
eacc.add_handle(CalcGrammar.r_paren, paren)
eacc.add_handle(CalcGrammar.r_done, done)

ptree = eacc.build(tokens)
ptree = list(ptree)
~~~

## Pattern Length

The class below is used to express pattern length.

~~~python
eacc.eacc.T
~~~

The class constructor looks like.

~~~python
class T:
    def __init__(self, token, min=1, max=9999999999999):
~~~

Where token is either a Token or a Struct instance.

The example below shows a simple application of such a tool.

~~~python
from eacc.lexer import Lexer, LexMap, LexNode, XSpec
from eacc.eacc import Grammar, Rule, T, Eacc, Struct
from eacc.token import Blank, Num, Sof, Eof, LP, RP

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
eacc   = Eacc(TupleGrammar)
eacc.add_handle(TupleGrammar.r_done, done)

data   = '(1 (2 3) 4 (5 (6) 7))'
tokens = lexer.feed(data)
ptree  = eacc.build(tokens)
ptree  = list(ptree)

~~~

## Character Literals

The TokVal class is used to specify tokens based on value but not on type.

The example below shows how to make usage of the TokVal to match literal strings.

~~~python
from eacc.eacc import Eacc,  Rule, Grammar, Struct
from eacc.lexer import XSpec, Lexer, LexMap, LexNode, TokVal
from eacc.token import Token, Blank, Eof, Sof, Num, Plus, Blank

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
eacc  = Eacc(NumGrammar)
tokens = lexer.feed(data)
ptree  = eacc.build(tokens)
print('Consumed:', list(ptree))

~~~

That would print.

~~~
~~~

## Ambiguous Grammars

It is possible to handle ambiguous grammar in a succinct manner. The example below
demonstrates how to do so.

~~~
from eacc.eacc import Rule, Grammar, Struct, Eacc
from eacc.lexer import Lexer, LexMap, LexNode, XSpec
from eacc.token import Plus, Minus, LP, RP, Mul, Div, Num, Blank, Sof, Eof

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
eacc   = Eacc(CalcGrammar)

# Map the patterns to handles to evaluate the expression.
eacc.add_handle(CalcGrammar.r_plus, plus)
eacc.add_handle(CalcGrammar.r_minus, minus)
eacc.add_handle(CalcGrammar.r_div, div)
eacc.add_handle(CalcGrammar.r_mul, mul)
eacc.add_handle(CalcGrammar.r_paren, paren)
eacc.add_handle(CalcGrammar.r_done, done)
eacc.add_handle(CalcGrammar.r_num, num)

# Finally build the AST.
ptree = eacc.build(tokens)
ptree = list(ptree)
~~~

However it is not quite optmal because it takes some extra steps turning Num tokens
into expression type. It shouldn't need that step if it were turning math operationn results
into PTree instances of type Num. 

## Errors

When you have defined a grammar that is correct and a given document is not well formed
then it will result in an EaccError exception.

It happens when the document wasn't entirely consumed by the defined rules.

## Multiple Structs

You can define multiple structs to model your grammar. It is pretty much like what you can
do in the lexer step.

