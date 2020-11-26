Blocks are yöctọ code surrounded by brackets, `{ code }`.

There is also an alternative syntax when blocks are just one character, use an umlaut: `¨`

These are associated with block functions, like conditionals and loops.

## Block Functions

|   |  Use      |  Fraction     |  String     |     List    | Observations  |
|---|-----------|---------------|-------------|-------------|---------------|
|`?`|`{code}?` | `if pop`<br> &nbsp; `code` |  _ibid._  | _ibid._| if-then |
|`⁇`|`{c1}{c2}⁇` | `if pop`<br> &nbsp; `c1`<br>`else`<br> &nbsp; `c2` |  _ibid._  | _ibid._| if-then-else|
|`F`|`{code}F` | `a = pop` <br>`for ï = 0..a-1`<br> &nbsp; `push ï`<br> &nbsp; `code` |  NA  | `pop a` <br>`for ï in a`<br> &nbsp; `push ï`<br> &nbsp; `code`| for/for-each loop <br> progress variable `ï` can be used inside |
|`G`|`{code}G` | `a = pop` <br>`for ï = a-1..0`<br> &nbsp; `push ï`<br> &nbsp; `code` |  NA  | `pop a` <br>`for ï in invert(a)`<br> &nbsp; `push ï`<br> &nbsp; `code`| inverted for loop <br> progress variable `ï` can be used inside |
|`R`|`{code}R` | `a = pop` <br>`repeat a`<br> &nbsp; `code` |  NA  | `a = pop` <br>`repeat la`<br> &nbsp; `code` | same as for but<br> with no progress variable |
|`W`|`{code}W` | `while pop`<br> &nbsp; `code` |  _ibid._  | _ibid._ |  while loop  |
|`Y`|`{code}Y` | `a = top` <br> `do`<br> &nbsp; `code`<br> `while top≠a` |  _ibid._  | _ibid._ |  fixed-point loop  |

Notes:

+ A non-zero Fraction, any non-empty string, and non-empty lists are considered True
+ Blocks allow internal blocks