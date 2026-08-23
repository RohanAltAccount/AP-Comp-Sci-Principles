<style>
    @import url('https://googleapis.com');
  body {
    font-family: 'Jetbrains Mono', 'Apple System', 'Segoe UI', 'Roboto', 'Ubuntu', 'Cantarell', 'Noto Sans', 'Helvetica Neue', sans-serif;
    line-height: 1.6;
    margin: 20px;
    color: #efefefff;
  }
  h1 {
    color: #d8cfcfff;
    font-family: 'Roboto', sans-serif;
  }
  h2 {
    color: #ece9e9ff;
    font-family: 'Roboto', sans-serif;
  }
  a {
    color: #c1c1c1ff;

    transition: color 0.2s ease;
  }
  a:hover {
    color: #ffffffff;
    text-decoration: none;
  }
  p {
    margin-bottom: 15px;
    font-size: 16px;
  }
  section {
    background-color: #373737ff;

    padding: 100px;
    transform: translateY(-14px);
    transition: transform 0.3s ease;
  }
  section:hover {

        transform: translateY(0px);

  }

</style>
</style>
<section>
<h1>Data Unit</h1>
<p>All notes are self written in an attempt to quickly write down what I know about the class. Click <a href="courseOverview.md">here</a> to go back to the table of contents.</p>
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


| 2<sup>7</sup> | 2<sup>6</sup> | 2<sup>5</sup> | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup> |

| 128 | 64 | 32 | 16 | 8 | 4 | 2   |    1   |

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
<h3>Base 10 to 16</h3>
<p>To convert from base 10 to base 16, we can use the same method as we did for base 10 to base 2. We can use the powers of 16
$$
16^3   16^2   16^1   16^0
4096   256    16     1
$$
</p>
<h4>Full Byte</h4>
<p>A full byte is 8 bits. A full byte can be represented in hexadecimal as two hex digits. Each hex digit represents 4 bits. For example, the binary number 11011011 can be represented in hexadecimal as DB. The first 4 bits (1101) correspond to the hex digit D, and the last 4 bits (1011) correspond to the hex digit B. Therefore, the binary number 11011011 is equivalent to the hexadecimal number DB.</p>
<p>255 is the max value that can be represented in the standard 8-bit byte. In hexadecimal, this is represented as FF. The binary representation of 255 is 11111111, which corresponds to the hexadecimal digits F and F.

To go further, we can represent 256 by adding a place value to make it a 9-bit number. In hexadecimal, this would be represented as 100. The binary representation of 256 is 100000000, which corresponds to the hexadecimal digits 1 and 0.</p>
</section>