This blog post will cover two recent features of SymEngine and SymPy

1. Using SymEngine as the symbolic backend for `sympy.physics.mechanics`
2. Generating LLVM IR for SymEngine expressions

SymEngine is a C++ library with Python wrappers which hopes to replace SymPy's core in the future. SymPy's core itself is huge and there are many things in SymPy's core (`sympy.core`, `sympy.functions`) that need to ported over to SymEngine. As the first step of this transition, we made a proof of concept by using `sympy.physics.mechanics`. Reason for using the mechanics submodule was that it was small, doesn't have any dependees and the most important of all, uses a very small subset of SymPy. Most of this subset of SymPy have been ported over to SymEngine and therefore we can try using SymEngine.

With the latest SymPy master, you can use SymEngine as the backend for the mechanics submodule. Mechanics submodules doesn't import sympy objects by simply doing `from sympy import Symbol`. It imports them by doing, `from sympy.core.backend import Symbol`. `Symbol` from `sympy.core.backend` will be either `sympy.core.symbol.Symbol` or `symengine.lib.symengine_wrapper.Symbol` depending on the value of an environment variable `USE_SYMENGINE`. Set it to `1` to use symengine. With this change, the mechanics module works and all tests in mechanics module passes.

Now that we can use SymEngine in SymPy's mechanics module, let's try a benchmark from PyDy. PyDy, short for Python Dynamics, is a tool kit written in Python to enable the study of multibody dynamics. It uses SymPy for generating equations of motion of a dynamic system symbolically and then use the equations for simulating the system. For simulation, ODEs representing the system have to be numerically integrated and therefore requires multiple evaluations of the equations with numeric values.

That's where code generation comes in. Substituting numerical values for symbols in the expression tree and reevaluating the tree is very slow when the expressions are large. Therefore, the expression is converted to an equivalent form (it can be a compiled C function or a Python lambda function. etc.) that can be used for fast numeric evaluation. This step of conversion will be called code generation. PyDy has following code generators,

1. `LambdifyGenerator` - Uses SymPy's lambdify to output Python code for converting an expression to a Python lambda function
2. `TheanoGenerator`   - Uses Theano to convert an expression to a compiled C function
3. `CythonGenerator`   - Uses SymPy to output C code equivalent to an expression and uses Cython to compile it and use from Python

These generators have different benefits. When you want to do fast prototyping, `LambdifyGenerator` is useful as code generation is fastest, but numerical evaluation is the slowest among the three. `CythonGenerator` is the fastest when it comes to numerical evaluation, but is very slow in code generation compared to `LambdifyGenerator`