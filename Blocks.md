## Blocks

Blocks are yöctọ code surrounded by brackets, `{ code }`

These are associated with block functions, like conditionals and loops.

Blocks allow internal blocks.

### Block Functions

|   |  Use      |  Fraction     |  Character  |     List    | Observations  |
|---|-----------|---------------|-------------|-------------|---------------|
|`F`|`a{code}F` | `pop a` <br>`for î = 0..a-1`<br> &nbsp; `push î`<br> &nbsp; `code`<br>î can be used inside   |  NA  | `pop a` <br>`for î in a`<br> &nbsp; `push î`<br> &nbsp; `code`| for loop <br> progress variable î can be used inside |
|`G`|`a{code}G` | `pop a` <br>`for î = a-1..0`<br> &nbsp; `push î`<br> &nbsp; `code`<br>î can be used inside   |  NA  | `pop a` <br>`for î in invert(a)`<br> &nbsp; `push î`<br> &nbsp; `code`| inverted for loop <br> progress variable î can be used inside |
|`W`|`a{code}W` | `while pop()==True`<br> &nbsp; `code`<br> |  _ibid._  | _ibid._ |  while loop <br> a non-empty list and any Chr are considered True |

