# Compilation

Compilation is a beta feature intended to provide more performance to the `Solve` calls of frequently used formulas by converting them into a Linq Expression.

The requirement for a formula to be applicable for compilation is the presence of type specifiers within its description.

By default, type deduction is used determine types from their specified name when not found explicitly in Features. To register new types under various aliases, `Features.Types.Enable<T>()` must be used.