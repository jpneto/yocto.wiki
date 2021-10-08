Yöctọ (Yocto for ASCII friends) is a code-golf programming language.

Yöctọ is a tacit-programming language like [05AB1E](https://github.com/Adriandmen/05AB1E/), [Gaia](https://github.com/Glan9/Gaia), [Jelly](https://github.com/DennisMitchell/jellylanguage), [Stax](https://github.com/tomtheisen/stax) or [Ohm](https://github.com/nickbclifford/Ohm) (which were inspirations for this project).

The language has three types: Fractions, Strings and Lists and uses a custom [codepage](https://github.com/jpneto/yocto/wiki/Codepage).

As a Hello World example, here is the Yöctọ program to compute [FizzBuzz](https://codegolf.stackexchange.com/questions/58615/), for a total of 58 bytes (newlines included),

`Lw*` <br> `3%¬` <br> `5%¬` <br> `3%¹5%&` <br> `c` <br> `2Eẇw┅ẋ"Fizz"λ0x1Ṁ*"Buzz"λ0x2Ṁ*4Żx3Ċ4Ż`

Another solution (51 bytes) uses vectorized assignment,

`3*` <br> `5*` <br> `15*` <br> `101…ẇww0Ṁ"Fizz"Vw1Ṁ"Buzz"Vw2Ṁ"FizzBuzz"Vṫ`

Another solution with just 34 bytes:

`3%¹5%&` <br> `c` <br> `2E┅0ĊØ2*"Fizz"ạ34*1ŻØ4*"Buzz"ạ34*1Ż`

Check wiki for details on the use of these operators.