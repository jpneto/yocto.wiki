

## Nulary Functions (Nilads)




## Unary Functions (Monads)

Assuming `a` as top of stack

|   |      Fraction         |          String       |         List          |
|---|-----------------------|-----------------------|-----------------------|
|`↑`| a+1                   | next char in codebase | map to elems          |
|`↓`| a-1                   | prev char in codebase | map to elems          |
|`!`| Factorial of a        | Factorial of code(a)  | map to elems          |


## Notes:

+ code(char) is the value of char in the codebase
+ ucode(n) is the char with codebase n
+ unless stated, string operators consider a circular codebase (eg, i=(i+1)%256 )