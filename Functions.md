Every line is considered an implicit function. The function id is the line number where the function is (first line has id 0). 

The last line is the main function where the computation will begin.

An example,

`¹+` &nbsp;&nbsp; function 1<br>
`λ0+` function 2 (main)

Symbols `¹ ² ³` should be used to access the i-th parameter value (ie, the parameter value is pushed into the stack).

To call a function use one symbol from `δλνμ` followed by the function id.

The arity of a function is defined by each symbol: `δ` for nullary functions, `λ` for unary functions, etc. (so, yöctọ only accepts definitions to up to ternary functions)

When a function call occurs, the engine will automatically assign the top values of the stack to the required parameters. These `¹ ² ³` parameters are available thru the function definition.

Notice that we don't need to push them initially, they are already on the stack.

The previous program, assuming initial arguments `5` and `10`, leaves the stack in final state `[25[`. That happens because at first, the stack will be `[5,10[` where `¹=5` and `²=10`. After the function call, the `¹` parameter of that function will be `10`. Since we call parameter `¹` the stack becomes `[5,10,10[`. After the two additions, the program computes `5+(10+10)` which is `25`.

