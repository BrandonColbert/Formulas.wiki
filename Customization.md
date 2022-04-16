# Customization

Formulas may be customized to suit additional purposes. This mainly occurs through the [Features](https://github.com/BrandonColbert/Formulas/blob/master/Project/src/Features.cs) class, which allows new transformation functions to be registered.

## Transforms

Transforms are functions that convert a single input value into an output value. These functions are defined by the application and may be used within any formula to aid in achieving a desired result.

For example. To use `sin` within a formula, one would add the following line: `Features.Transforms.Add<double, double>("sin", System.Math.Sin);`.

This binds the name `sin` to the function `System.Math.Sin`, which is valid as it maps one input to one output. With `new Formula($"sin({System.Math.PI}/2)").Solve()`, the result `1` may be produced.

## IFormula

Implementing the [IFormula](https://github.com/BrandonColbert/Formulas/blob/master/Project/src/formulas/IFormula.cs) interface will enable the new class's usage in the same place as the standard [Formula](https://github.com/BrandonColbert/Formulas/blob/master/Project/src/formulas/Formula.cs).