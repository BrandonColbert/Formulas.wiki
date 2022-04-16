# Formatting

Whitespace may be included in the text representing a Formula, but will be fully ignored by the parser.

## Comments

When describing a formula accepted as an argument to a function in documentation comments, it may be represented by 'f(v<sub>1</sub>,v<sub>2</sub>,...,v<sub>n</sub>)=r'. In this case, 'v<sub>n</sub>' is the type of nth input and 'r' is the expected return type.

## Description

The formula description is represented by the text preceding the `=`.

### Variables

The comma separated elements within the description of a formula serve as its variables, or inputs. These variables are case-sensitive and composed of single letters with optional subscript text. Subscript text may be specified by proceeding the letter with an underscore followed by the desired alphanumeric text as the subscript.

## Definition

The formula definition is represented by the text proceeding the `=` sign.

### Values

Numeric text consisting of digits and potentially a decimal point within the definition of a formula is considered to be a value. These values will be parsed as a [Number](https://github.com/BrandonColbert/Formulas/blob/master/Project/src/Number.cs), allowing compatibility with standard arithmetic operations.

### Inputs/Variables

During evaluation, variables will take their values from the arguments supplied at the [`Solve(input)`](https://github.com/BrandonColbert/Formulas/blob/master/Project/src/formulas/IFormula.cs#L8) function.

Non-numeric inputs must support the operators used on them. Otherwise, a [SolveException](https://github.com/BrandonColbert/Formulas/blob/master/Project/src/exceptions/SolveException.cs) may be thrown when the function is used.

For non-numeric inputs with types that allow member or indexer accesses, `.` and `:` may proceed the variable to perform the respective operation.

### Blocks

Sequences of operations may be grouped together using parentheses `(` or vertical bars `|`. When grouped with vertical bars, the result of evaluation will be the magnitude.

### Implicit Operations

In specific situations, implicit operations will occur within a formula.

Multiplication among adjacent elements occurs in the following scenarios.
- Variables (without subscripts) and values
- Values and blocks

Functions are applied to a block's result when the block is preceded by a name (text consisting of two or more alphabetic characters).


## Declaration

Additional variables derived using the formula's inputs may be declared before the function itself.

This may allow a function to be more easily readable.

Example:

```JavaScript
new Formula(
	"e = t:LeftExtension",
	"x = rvs(rnd(0.2e))",
	"y = uvs(rnd(0.5) - 0.25)",
	"z = fvs(k_Hand.length * e)",
	"s_offset = a_Head.rotation * (x + y + z) + (1 - e)(a_Head.rotation * o)",
	"s_initial = a_Eyes.position",
	"f(a_Eyes: Axes, a_Head: Axes, k_Hand: EndIK, t: Tags, o: vec3) = s_initial + s_offset"
)
```