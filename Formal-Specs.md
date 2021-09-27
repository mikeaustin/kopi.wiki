Block
  = Newline* head:Statement? tail:(Newline+ Statement)* Newline*

Statement
  = Assignment
  / Expression

Assignment
  = pattern:AssignmentPattern _ "=" _ expr:Expression

Expression
  = LowPrecedenceApplyExpression

LowPrecedenceApplyExpression
  = head:PipeExpression tail:(_ "$" _ PipeExpression)*

PipeExpression
  = head:ConcatinationExpression tail:(_ "|" _ ConcatinationExpression)*

ConcatinationExpression
  = head:ApplyExpression tail:(_ "++" _ Expression)*

ApplyExpression
  = expr:FunctionExpression args:(_ FunctionExpression)*
  / expr:("+" / "-" / "*" / "/" / "%") args:(_ FunctionExpression)*

NoFunctionApplyExpression
  = expr:TupleExpression args:(_ TupleExpression)*
  / expr:("+" / "-" / "*" / "/" / "%") args:(_ TupleExpression)*

FunctionExpression
  = "()" _ "=>" _ expr:Expression
  / params:Pattern _ "=>" _ expr:Expression
  / TupleExpression

TupleExpression
  = "()"
  / headName:((Identifier ":") _ NewlineTupleExpression)
    tailNames:(_ "," _ (Identifier ":") _ NewlineTupleExpression)*
  / head:NewlineTupleExpression
    tail:(_ "," _ !(Identifier ":") NewlineTupleExpression)*
    tailNames:(_ "," _ (Identifier ":") _ NewlineTupleExpression)*

NewlineTupleExpression
  = "("
      _ exprsNames:(Newline+ (_ Identifier ":" _) Expression)+ Newline+ _
    ")"
  / "("
       _ exprs:(Newline+ !(_ Identifier ":" _) Expression)+
       exprsNames:(Newline+ (_ Identifier ":" _) Expression)* Newline+ _
    ")"
  / ArrayExpression

ArrayExpression
  = "[" _ head:OperatorExpression tail:(_ "," _ OperatorExpression)* _ "]"
  / "["
       _ exprs:(Newline+ Expression)+ Newline+ _
    "]"
  / OperatorExpression

OperatorExpression
  = EqualityExpression

EqualityExpression
  = head:AddExpression tail:(_ ("==" / "!=" / "<=" / ">=" / "<" / ">") _ AddExpression)*

AddExpression
  = head:MultiplyExpression tail:(_ ("+" / "-") _ MultiplyExpression)*

MultiplyExpression
  = head:RangeExpression tail:(_ ("*" / "/" / "%") _ RangeExpression)*

RangeExpression
  = from:MemberExpression _ ".." _ to:MemberExpression
  / MemberExpression

MemberExpression
  = head:PrimaryExpression tail:("." (Identifier / NumericLiteral))*

PrimaryExpression
  = _ "(" _ expr:Expression _ ")"
  / _ "{" _ block:Block _ "}"
  / NumericLiteral
  / StringLiteral
  / AstLiteral
  / Identifier

AssignmentPattern
  = AssignmentTuplePattern

AssignmentTuplePattern
  = head:AssignmentPrimaryPattern tail:("," _ AssignmentPrimaryPattern)+
  / AssignmentPrimaryPattern

AssignmentPrimaryPattern
  = AssignmentFunctionPattern
  / AssignmentNumericLiteralPattern
  / AssignmentIdentifierPattern

AssignmentNumericLiteralPattern
  = number:NumericLiteral

AssignmentIdentifierPattern
  = ident:Identifier

AssignmentFunctionPattern
  = ident:Identifier _ params:AssignmentPattern

//

Pattern
  = pattern:TuplePattern predicate:(_ "@" _ NoFunctionApplyExpression)?

TuplePattern
  = head:PrimaryPattern tail:(_ "," _ PrimaryPattern)+
  / PrimaryPattern

PrimaryPattern
  = _ "(" pattern:Pattern ")"
  / NumericLiteralPattern
  / StringLiteralPattern
  // / ConstructorPatern
  / BooleanPattern
  / IdentifierPattern

NumericLiteralPattern
  = number:NumericLiteral

StringLiteralPattern
  = string:StringLiteral

ConstructorPatern
  = ident:Identifier _ pattern:PrimaryPattern

BooleanPattern
  = value:("true" / "false")

IdentifierPattern
  = ident:Identifier init:(_ "=" _ PrimaryExpression)?

Identifier
  = _ name:([_a-zA-Z][_a-zA-Z0-9]*) _

NumericLiteral "number"
  = _ value:([0-9]+ ("." !"." [0-9]+)?) _

StringLiteral "string"
  = _ "\"" value:[^"]* "\"" _

AstLiteral
  = "'("
      exprs:(Newline+ Expression)+ Newline+
    ")"
  / "'" "(" expr:Statement ")"
  / "'" ident:Identifier

_
  = Whitespace*

Whitespace "whitespace"
  = [ \t]

Comment "comment"
  = "#" (!Newline .)*

Newline "newline"
  = Comment? [\n\r]
