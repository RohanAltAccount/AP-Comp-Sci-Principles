<h1>Data Unit</h1>
<p>All notes are self written in an attempt to quickly write down what I know about the class.</p>
<h2>Number systems</h2>

<p>There are multiply number systems.

We use decimal (base 10). Each place value in base 10 is called a digit.

Binary is a computational number system that uses _bits_ instead of _digits_.

**Bits = Binary Digits**
Binary is **base 2.**

Hexadecimal is **base 16.**
Hexadecimal digits are called hex digits.

</p>
<h2>Converting from and to bases</h2>
<h3>Base 10 (decimal) to 2 (binary)</h3>
<p>
  example
$$
2^7   2^6   2^5   2^4   2^3   2^2   2^1   2^0
128   64    32    16    8     4     2     1
$$

Can 128 subtract from 157 without reaching the negatives? Yes. 
157 - 128 = 29.
So, we write a 1 in the place of 2^7.
Can 29 subtract 128 without getting negative? Nope.

Keep going. Can 29 subtract 64 without getting negative? No.

Can 29 subtract 32 without getting negative? No.

Can 29 subtract 16 without getting negative? Yes.

29-16 = 13.
Put a 0 in the all left place values after 2^7, up until 2^4, where you put a 1.
13 subtracts 8 with a leftover of 5.
Repeat until you get:

10011101.

</p>

<h3>Base 2 to 10 </h3>

<p>Now, we can check our previous answer.

</p>
