# Computer-Science-Fundamentals

# **Computer Organization and Architecture (COA)**

We’ll start with number systems and data representation. These concepts explain how computers store numbers, perform calculations, and represent information internally.

## **Number systems**

A number system defines how we represent numbers using a set of digits.

Computers commonly work with four number systems:

| Number system | Base | Digits used |
| ------------- | ---- | ----------- |
| Decimal       | 10   | 0–9         |
| Binary        | 2    | 0, 1        |
| Octal         | 8    | 0–7         |
| Hexadecimal   | 16   | 0–9, A–F    |

### **Decimal system**

This is the number system we use in everyday life.

It has base 10 because it uses ten digits.

Consider:

583

Each digit has a positional value:

583 = (5 * 100)+(8 * 10)+(3 * 1)

Or:

583 = (5 * 10^2)+(8 * 10^1)+(3 * 10^0)

The position determines the power of the base.

### **Binary system**

Computers use binary because digital circuits represent two states:

- 0 represents LOW or OFF.
- 1 represents HIGH or ON.

Binary has base 2.

Consider:

1011_2

Expand it using powers of 2:

(1 * 2^3)+(0 * 2^2)+(1 * 2^1)+(1 * 2^0)

=8+0+2+1

=11_{10}

Therefore:

1011_2=11_{10}

The subscripts identify the number system.

### **Hexadecimal system**

Hexadecimal has base 16.

It uses:

| Hex digit | Decimal value |
| --------- | ------------- |
| 0–9       | 0–9           |
| A         | 10            |
| B         | 11            |
| C         | 12            |
| D         | 13            |
| E         | 14            |
| F         | 15            |

For example:

2F_{16}

Expand it:

(2 * 16^1)+(15 * 16^0)

=32+15=47

Therefore:

2F_{16}=47_{10}

Hexadecimal is useful because it represents long binary values compactly.

For example:

11111111_2=FF_{16}

Each hexadecimal digit represents exactly four binary bits.

### **Octal system**

Octal uses eight digits, from 0 to 7.

For example:

25_8

Convert it to decimal:

(2 * 8^1)+(5 * 8^0)

=16+5=21

Therefore:

25_8=21_{10}

Each octal digit represents three binary bits.

## **Decimal to binary conversion**

Use repeated division by 2.

Let's convert decimal 13 into binary.

| Division | Quotient | Remainder |
| -------- | -------- | --------- |
| 13 ÷ 2   | 6        | 1         |
| 6 ÷ 2    | 3        | 0         |
| 3 ÷ 2    | 1        | 1         |
| 1 ÷ 2    | 0        | 1         |

Read the remainders from bottom to top:

13_{10}=1101_2

Why bottom to top?

Each remainder represents the next binary digit, starting from the least significant bit. Repeated division produces those digits in reverse order.

### **Another example: Convert 25 to binary**

| Division | Quotient | Remainder |
| -------- | -------- | --------- |
| 25 ÷ 2   | 12       | 1         |
| 12 ÷ 2   | 6        | 0         |
| 6 ÷ 2    | 3        | 0         |
| 3 ÷ 2    | 1        | 1         |
| 1 ÷ 2    | 0        | 1         |

Read upward:

25_{10}=11001_2

Check:

16+8+1=25

## **Binary to decimal conversion**

Multiply each binary digit by its positional power of 2.

Example:

11010_2

| Binary digit | Position power | Value |
| ------------ | -------------- | ----- |
| 1            |       2^4      | 16    |
| 1            |       2^3      | 8     |
| 0            |       2^2      | 0     |
| 1            |       2^1      | 2     |
| 0            |       2^0      | 0     |

Add the values:

16+8+0+2+0=26

Therefore:

11010_2=26_{10}

## **Binary to hexadecimal conversion**

Group the binary digits into sets of four, starting from the right.

Example:

11010110_2

Split into groups:

1101  0110

Convert each group:

| Binary | Hexadecimal |
| ------ | ----------- |
| 1101   | D           |
| 0110   | 6           |

Therefore:

11010110_2=D6_{16}

If the leftmost group has fewer than four digits, add leading zeros.

Example:

10101_2

Group it:

0001  0101

Therefore:

10101_2=15_{16}

## **Hexadecimal to binary conversion**

Replace every hexadecimal digit with its four-bit binary equivalent.

Example:

A7_{16}

- A = 1010
- 7 = 0111

Therefore:

A7_{16}=10100111_2

This is especially useful when reading memory addresses, debugging values, and examining network data.

## **Why hexadecimal matters in software engineering**

You will encounter hexadecimal in:

- Memory addresses.
- Debugger output.
- Machine code.
- Color codes such as `#FF0000`.
- Network packet analysis.
- Bitwise operations.

For example, the color `#FF0000` represents maximum red, zero green, and zero blue in RGB notation.

Each pair of hexadecimal digits represents one 8-bit color component.

## **Solved interview questions**

**Question: Convert binary&#x20;**`101101`**&#x20;into decimal.**

Answer:

(1 * 32)+(0 * 16)+(1 * 8)+(1 * 4)+(0 * 2)+(1 * 1)

32+8+4+1=45

Answer: 45.

**Question: Convert decimal 45 into binary.**

Answer:

Repeated division by 2 gives remainders:

1, 0, 1, 1, 0, 1.

Read from bottom to top:

45_{10}=101101_2

**Question: Convert hexadecimal&#x20;**`3A`**&#x20;into decimal.**

Answer:

(3 * 16)+(10 * 1)=58

Answer: 58.

**Question: How many bits does one hexadecimal digit represent?**

Answer: Four bits.

For example, `F` represents `1111`.

**Question: Why do programmers prefer hexadecimal over long binary values when debugging?**

Answer: Hexadecimal is more compact and maps directly to groups of four binary bits. It makes memory values and bit patterns easier to read.

## **Quick reference**

| Conversion            | Method                             |
| --------------------- | ---------------------------------- |
| Decimal → Binary      | Repeated division by 2             |
| Binary → Decimal      | Sum powers of 2                    |
| Decimal → Hexadecimal | Repeated division by 16            |
| Hexadecimal → Decimal | Sum powers of 16                   |
| Binary → Hexadecimal  | Group bits in fours                |
| Hexadecimal → Binary  | Replace each digit with four bits  |
| Binary → Octal        | Group bits in threes               |
| Octal → Binary        | Replace each digit with three bits |

# **Binary Arithmetic**

Computers perform arithmetic using binary numbers. The basic operations are addition, subtraction, multiplication, and division.

Let's learn each operation step by step.

## **Binary addition**

Binary addition follows four basic rules.

| Calculation | Result |
| ----------- | ------ |
| 0 + 0       | 0      |
| 0 + 1       | 1      |
| 1 + 0       | 1      |
| 1 + 1       | 10     |

The important rule is:

1+1=10_2

This means write 0 and carry 1 to the next column.

### **Example: Add 101 and 011**

```
    1 1       ← carries
    1 0 1
  + 0 1 1
  -------
  1 0 0 0
```

Step by step, from right to left:

- Right column: 1 + 1 = 10. Write 0, carry 1.
- Middle column: 0 + 1 + carry 1 = 10. Write 0, carry 1.
- Left column: 1 + 0 + carry 1 = 10. Write 0, carry 1.
- Write the remaining carry 1.

Therefore:

101_2+011_2=1000_2

Check in decimal:

5+3=8

And (1000_2=8_{10}).

### **Another example: Add 1101 and 1011**

```
      1 1 1
      1 1 0 1
    + 1 0 1 1
    ---------
    1 1 0 0 0
```

Therefore:

1101_2+1011_2=11000_2

Decimal verification:

13+11=24

## **Binary subtraction**

Binary subtraction follows these rules:

| Calculation | Result          |
| ----------- | --------------- |
| 0 − 0       | 0               |
| 1 − 0       | 1               |
| 1 − 1       | 0               |
| 0 − 1       | Borrow required |

When you subtract 1 from 0, borrow 1 from the next column.

In binary, borrowing 1 gives you `10`, which represents decimal 2.

So:

10_2-1_2=1_2

### **Example: Subtract 0101 from 1001**

```
    1 0 0 1
  - 0 1 0 1
  ---------
    0 1 0 0
```

Step by step:

- Right column: 1 − 1 = 0.
- Second column: 0 − 0 = 0.
- Third column: 0 − 1. Borrow from the leftmost column.
- The leftmost 1 becomes 0. The third column becomes `10`.
- `10 − 1 = 1`.
- Leftmost column: 0 − 0 = 0.

Therefore:

1001_2-0101_2=0100_2

Decimal verification:

9-5=4

## **Binary multiplication**

Binary multiplication is simpler than decimal multiplication because the multiplier contains only 0 and 1.

Rules:

| Calculation | Result |
| ----------- | ------ |
| 0 × 0       | 0      |
| 0 × 1       | 0      |
| 1 × 0       | 0      |
| 1 × 1       | 1      |

### **Example: Multiply 101 by 11**

```
       101
     ×  11
     -----
       101
      101
     -----
      1111
```

Explanation:

- Multiply 101 by the rightmost 1. Result: 101.
- Multiply 101 by the next 1. Shift one position left: 1010.
- Add both results: 1111.

Therefore:

101_2 * 11_2=1111_2

Decimal verification:

5 * 3=15

## **Binary division**

Binary division follows the same long-division principle as decimal division.

### **Example: Divide 1100 by 10**

1100_2 / 10_2

Convert to decimal to understand the result:

- 1100 binary = 12.
- 10 binary = 2.
- 12 ÷ 2 = 6.
- 6 in binary = 110.

Therefore:

1100_2 / 10_2=110_2

## **Carry and borrow**

These are important concepts in computer arithmetic.

- Carry occurs when a column's addition exceeds the available digit range.
- Borrow occurs when a column does not have enough value for subtraction.

For example:

```
  1
  1
+ 1
---
 10
```

The result requires a carry into the next position.

## **Fixed-width arithmetic**

Computers store values using a fixed number of bits.

Common sizes include:

| Data size    | Number of bits |
| ------------ | -------------- |
| 1 bit        | 1              |
| 1 byte       | 8              |
| 16-bit value | 16             |
| 32-bit value | 32             |
| 64-bit value | 64             |

Suppose a system stores an unsigned number using 4 bits.

The largest possible value is:

1111_2=15_{10}

Now add 1:

```
  1111
+ 0001
------
 10000
```

The result requires five bits.

But our storage has only four bits.

The extra leftmost bit is discarded:

```
0000
```

This is called overflow in fixed-width unsigned arithmetic.

The stored result becomes 0, even though the mathematical result is 16.

### **Unsigned number range**

For n bits:

Minimum=0

Maximum=2^n-1

Examples:

| Bits | Minimum | Maximum       |
| ---- | ------- | ------------- |
| 4    | 0       | 15            |
| 8    | 0       | 255           |
| 16   | 0       | 65,535        |
| 32   | 0       | 4,294,967,295 |

An 8-bit unsigned integer therefore stores values from 0 through 255.

## **Carry vs overflow**

These terms are related, but they are not identical.

- Carry indicates a bit was carried out of the most significant position.
- Overflow indicates the mathematical result cannot be represented in the chosen number format.

For unsigned arithmetic, a carry out indicates the result exceeded the unsigned range.

For signed two's complement arithmetic, overflow is determined differently. A carry out alone does not prove signed overflow.

We'll examine this carefully when we study signed numbers.

## **Bitwise operations**

Computers also perform operations directly on individual bits.

These operations are common in programming, memory handling, permissions, and low-level systems.

### **AND (**`&`**)**

The result is 1 only when both bits are 1.

| A | B | A AND B |
| - | - | ------- |
| 0 | 0 | 0       |
| 0 | 1 | 0       |
| 1 | 0 | 0       |
| 1 | 1 | 1       |

Example:

```
  1100
& 1010
------
  1000
```

### **OR (**`|`**)**

The result is 1 when at least one bit is 1.

```
  1100
| 1010
------
  1110
```

### **XOR (**`^`**)**

The result is 1 when the two bits are different.

```
  1100
^ 1010
------
  0110
```

### **NOT (**`~`**)**

NOT flips every bit.

- 0 becomes 1.
- 1 becomes 0.

For an 8-bit value:

```
Value:  00001111
NOT:    11110000
```

The exact numeric result depends on the bit width and signed representation.

### **Left shift (**`<<`**)**

Moves bits to the left and fills the empty right positions with zeros.

```
00000101 << 1
00001010
```

For unsigned values, shifting left by one position is equivalent to multiplying by 2 when the result fits the chosen width.

### **Right shift (**`>>`**)**

Moves bits to the right.

```
00001010 >> 1
00000101
```

For unsigned values, shifting right by one position is equivalent to integer division by 2.

In programming languages, signed and unsigned right shifts have different behavior. JavaScript also has its own 32-bit bitwise conversion rules.

## **JavaScript examples**

```
console.log(5 & 3);  // 1
console.log(5 | 3);  // 7
console.log(5 ^ 3);  // 6
console.log(5 << 1); // 10
console.log(5 >> 1); // 2
```

Why?

```
5 = 0101
3 = 0011
```

AND:

```
0101
0011
----
0001 = 1
```

OR:

```
0101
0011
----
0111 = 7
```

XOR:

```
0101
0011
----
0110 = 6
```

## **Interview questions with answers**

**Question: What is the result of&#x20;**`1011 + 0101`**?**

Answer:

```
   1011
 + 0101
 ------
  10000
```

Decimal check: 11 + 5 = 16.

**Question: What is the largest unsigned value represented by 8 bits?**

Answer:

2^8-1=255

**Question: What happens when an 8-bit unsigned value of 255 is incremented by 1?**

Answer: The mathematical result is 256, which requires nine bits. If stored in an 8-bit unsigned value, the result wraps to 0.

**Question: What is the difference between AND and OR?**

Answer:

- AND returns 1 only if both bits are 1.
- OR returns 1 if at least one bit is 1.

**Question: What does XOR do?**

Answer: XOR returns 1 when the two input bits differ.

**Question: Is a carry always the same as signed overflow?**

Answer: No. Carry describes an extra bit from unsigned addition. Signed overflow occurs when the mathematical result is outside the signed representation's range.

# **Signed Numbers and Two's Complement**

So far, we have represented only positive numbers and zero using binary.

But computers also need to represent negative numbers.

For example:

- 10
- 5
- 0
- -5
- -10

How does a computer represent negative numbers using only 0s and 1s?

There are three traditional methods:

- Sign-magnitude representation
- One's complement
- Two's complement

Let's understand each one.

## **Unsigned vs signed numbers**

First, understand the difference.

An unsigned number represents only zero and positive values.

A signed number represents positive and negative values, along with zero.

Consider an 8-bit value.

| Representation | Minimum | Maximum |
| -------------- | ------- | ------- |
| Unsigned 8-bit | 0       | 255     |
| Signed 8-bit   | -128    | 127     |

Why does the signed range change?

Because signed representation uses the available bit patterns to represent negative values too.

## **Sign-magnitude representation**

In this method:

- The leftmost bit represents the sign.
- The remaining bits represent the magnitude, or absolute value.

Sign bit:

| Sign bit | Meaning  |
| -------- | -------- |
| 0        | Positive |
| 1        | Negative |

Let's represent +5 and -5 using 8 bits.

First, convert 5 into binary:

5=0000101_2

Use the leftmost bit for the sign.

**+5**

```
00000101
^
Sign bit = 0
```

**-5**

```
10000101
^
Sign bit = 1
```

The remaining seven bits represent the magnitude 5.

### **Problem with sign-magnitude**

It has two representations for zero.

```
00000000 = +0
10000000 = -0
```

This wastes one bit pattern and makes arithmetic more complicated.

## **One's complement**

One's complement represents a negative number by flipping every bit of its positive representation.

- 0 becomes 1.
- 1 becomes 0.

Let's represent -5 using 8 bits.

First, represent +5:

```
00000101
```

Flip every bit:

```
11111010
```

Therefore:

-5=11111010

in 8-bit one's complement representation.

### **Another example: Represent -12**

First, convert +12:

```
00001100
```

Flip every bit:

```
11110011
```

Therefore, -12 in 8-bit one's complement is:

```
11110011
```

### **Problem with one's complement**

It also has two representations for zero.

```
00000000 = +0
11111111 = -0
```

It also requires special handling of the carry during arithmetic.

## **Two's complement**

Most important representation

Modern general-purpose CPUs commonly use two's complement for signed integer arithmetic.

To obtain the negative representation:

- Write the positive number in binary using the required bit width.
- Flip every bit.
- Add 1.

Let's represent -5 using 8 bits.

**Step 1: Write +5**

```
00000101
```

**Step 2: Flip every bit**

```
11111010
```

**Step 3: Add 1**

```
  11111010
+ 00000001
----------
  11111011
```

Therefore:

-5=11111011

in 8-bit two's complement.

### **Another example: Represent -12**

**Step 1: Write +12**

```
00001100
```

**Step 2: Flip every bit**

```
11110011
```

**Step 3: Add 1**

```
  11110011
+ 00000001
----------
  11110100
```

Therefore:

-12=11110100

in 8-bit two's complement.

## **Why two's complement is preferred**

Two's complement has several advantages:

- It has only one representation for zero.
- Addition and subtraction use the same binary adder circuitry.
- Sign extension is straightforward.
- It makes arithmetic hardware simpler.

Compare the three representations:

| Feature                              | Sign-magnitude  | One's complement | Two's complement        |
| ------------------------------------ | --------------- | ---------------- | ----------------------- |
| Negative number                      | Change sign bit | Flip all bits    | Flip all bits and add 1 |
| Positive zero                        | Yes             | Yes              | Yes                     |
| Negative zero                        | Yes             | Yes              | No                      |
| Common modern integer representation | No              | No               | Yes                     |

## **Understanding the two's complement range**

For an n-bit signed two's complement integer:

Minimum=-2^{n-1}

Maximum=2^{n-1}-1

Why?

The leftmost bit has a negative weight. The remaining bits represent positive powers of 2.

For an 8-bit number:

| Bit position | Weight |
| ------------ | ------ |
| Bit 7        | -128   |
| Bit 6        | 64     |
| Bit 5        | 32     |
| Bit 4        | 16     |
| Bit 3        | 8      |
| Bit 2        | 4      |
| Bit 1        | 2      |
| Bit 0        | 1      |

So the minimum is:

-128

And the maximum is:

64+32+16+8+4+2+1=127

Common signed ranges:

| Bits | Minimum        | Maximum        |
| ---- | -------------- | -------------- |
| 4    | -8             | 7              |
| 8    | -128           | 127            |
| 16   | -32,768        | 32,767         |
| 32   | -2,147,483,648 | 2,147,483,647  |
| 64   | -2^{63}        | 2^{63}-1)      |

Notice that the negative side has one extra value.

For 8 bits, there are 256 possible bit patterns:

- 128 negative values.
- 1 zero.
- 127 positive values.

Total: 256.

## **Converting two's complement back to decimal**

Suppose you receive:

```
11111011
```

How do you know its decimal value?

**Step 1: Check the leftmost bit.**

It is 1, so the number is negative.

**Step 2: Flip all bits.**

```
11111011
00000100
```

**Step 3: Add 1.**

```
00000100
+       1
---------
00000101
```

**Step 4: Convert the result to decimal.**

```
00000101 = 5
```

The original number was negative.

Answer:

11111011_2=-5_{10}

There is another useful method. Apply the signed positional weights directly:

-128+64+32+16+8+2+1

=-5 

Both methods produce the same result.

## **Performing subtraction using two's complement**

This is one of the most important reasons computers use two's complement.

Instead of building separate hardware for subtraction, a computer can calculate:

A-B=A+(-B)

Let's calculate:

7-5

Use 8-bit representation.

**Step 1: Represent 7**

```
00000111
```

**Step 2: Represent 5**

```
00000101
```

**Step 3: Convert 5 into -5**

Flip the bits:

```
11111010
```

Add 1:

```
11111011
```

**Step 4: Add 7 and -5**

```
  00000111
+ 11111011
----------
1 00000010
```

We use only 8 bits, so discard the extra leftmost carry.

```
00000010
```

Answer:

7-5=2

The CPU performs subtraction through binary addition using the two's complement representation.

### **Another example: Calculate 5 - 9**

Represent both numbers using 8 bits.

```
5 = 00000101
9 = 00001001
```

Convert 9 to -9.

Flip:

```
11110110
```

Add 1:

```
11110111
```

Now add:

```
  00000101
+ 11110111
----------
  11111100
```

The leftmost bit is 1, so the result is negative.

Find its magnitude.

Flip:

```
00000011
```

Add 1:

```
00000100
```

Magnitude = 4.

Therefore:

5-9=-4

## **Signed overflow**

Overflow happens when the correct mathematical result is outside the range representable by the chosen number of bits.

For 8-bit signed integers, the range is:

-128  to  127 

Consider:

100+50=150

But 150 exceeds the maximum value of 127.

Let's see what happens using 8-bit arithmetic.

```
  01100100   (+100)
+ 00110010   (+50)
----------
  10010110
```

The result starts with 1, so it represents a negative number.

Convert it to decimal:

Flip:

```
01101001
```

Add 1:

```
01101010
```

This equals 106.

So the stored result represents:

-106

But the mathematical answer is +150.

This is signed overflow.

### **How do you detect signed overflow?**

For addition:

- Positive + positive gives negative: overflow.
- Negative + negative gives positive: overflow.
- Positive + negative: no signed overflow.

For example:

| Calculation | Result            | Overflow? |
| ----------- | ----------------- | --------- |
| 50 + 20     | 70                | No        |
| 100 + 50    | Not representable | Yes       |
| -100 + -50  | Not representable | Yes       |
| 50 + (-20)  | 30                | No        |

A useful bit-level rule:

Signed addition overflows when both operands have the same sign and the result has the opposite sign.

For subtraction, overflow occurs when the operands have different signs and the result's sign differs from the first operand's sign.

## **Important edge case: Negating the minimum value**

In 8-bit two's complement:

-128=10000000

Try to negate it.

Flip:

```
01111111
```

Add 1:

```
10000000
```

The bit pattern remains the same.

Why?

Because +128 cannot be represented in an 8-bit signed integer. The maximum is only +127.

This is a common interview edge case.

## **JavaScript connection**

JavaScript's regular `Number` type uses IEEE 754 double-precision floating-point representation. It does not behave like a conventional 32-bit signed integer for ordinary arithmetic.

However, JavaScript bitwise operators convert their operands to 32-bit integer representations.

Example:

```
console.log(5 | 3);        // 7
console.log(~5);           // -6
console.log(-5 >> 1);      // -3
console.log(2147483647 + 1); // 2147483648
```

Notice the last result. Ordinary JavaScript number addition does not wrap at the signed 32-bit boundary.

But bitwise operations use 32-bit conversion rules.

```
console.log((2147483647 + 1) | 0); // -2147483648
```

This distinction matters when working with low-level bitwise operations in JavaScript.

## **Interview questions with answers**

**Question: What is two's complement?**

Answer: It is a method for representing signed binary integers. To represent a negative number, invert the positive number's bits and add 1.

**Question: Represent -18 using 8-bit two's complement.**

Answer:

18:

```
00010010
```

Invert:

```
11101101
```

Add 1:

```
11101110
```

Answer: `11101110`.

**Question: What is the range of a 16-bit signed integer?**

Answer:

-2^{15}  to  2^{15}-1

Answer: -32,768 to 32,767.

**Question: Why does two's complement have one extra negative value?**

Answer: Zero occupies one of the non-negative bit patterns. The remaining patterns are divided into 127 positive values and 128 negative values for an 8-bit representation.

**Question: What is the two's complement representation of zero?**

Answer: `00000000`. It has only one representation for zero.

**Question: What happens when you add 1 to the largest 8-bit signed integer?**

Answer:

```
  01111111
+ 00000001
----------
  10000000
```

The result represents -128, so signed overflow occurs.

**Question: Is the carry-out bit enough to detect signed overflow?**

Answer: No. Signed overflow depends on the signs of the operands and the result. Carry-out alone is not sufficient.

# **Floating-Point Number Representation**

So far, we've learned how computers represent whole numbers using binary.

But computers also need to represent decimal numbers such as:

- 10.5
- 3.14
- 0.25
- 123.456
- 0.000001

A normal integer representation cannot directly represent these fractional values.

Computers use floating-point representation for this purpose.

## **Integer vs floating-point representation**

Consider these numbers:

| Number | Type           |
| ------ | -------------- |
| 10     | Integer        |
| -25    | Integer        |
| 10.5   | Floating-point |
| 3.14   | Floating-point |
| 0.001  | Floating-point |

An integer stores a whole number.

A floating-point number stores a value using three components:

- Sign
- Exponent
- Fraction (also called significand or mantissa in common explanations)

This is similar to scientific notation.

## **Scientific notation**

Consider:

6250=6.25 * 10^3

Here:

- 6.25 is the significand.
- 10 is the base.
- 3 is the exponent.

Another example:

0.00625=6.25 * 10^{-3} 

The exponent moves the decimal point.

Floating-point representation follows a similar idea, but uses base 2 instead of base 10.

For example:

101.1_2=1.011_2 * 2^2

The binary point moves two positions to the left.

This is called normalized binary scientific notation.

## **IEEE 754 standard**

IEEE 754 defines widely used floating-point formats and their arithmetic behavior.

Two common formats are:

| Format           | Total bits | Sign | Exponent | Fraction |
| ---------------- | ---------- | ---- | -------- | -------- |
| Single precision | 32         | 1    | 8        | 23       |
| Double precision | 64         | 1    | 11       | 52       |

**32-bit single precision**

# **1**

Sign

# **8 bits**

Exponent

# **23 bits**

Fraction

1 + 8 + 23 = 32 bits

**64-bit double precision**

# **1**

Sign

# **11 bits**

Exponent

# **52 bits**

Fraction

1 + 11 + 52 = 64 bits

Let's understand each component.

## **Sign bit**

The sign bit determines whether the number is positive or negative.

| Sign bit | Meaning  |
| -------- | -------- |
| 0        | Positive |
| 1        | Negative |

For example:

- Sign bit 0: +5.5
- Sign bit 1: -5.5

## **Exponent**

The exponent determines the scale of the number.

For example:

1.01_2 * 2^3

The exponent is 3.

However, IEEE 754 does not store the exponent directly. It stores a biased exponent.

### **What is exponent bias?**

Bias is a fixed value added to the actual exponent before storing it.

For single precision:

Bias =127

For double precision:

Bias=1023

The stored exponent is:

Stored exponent = Actual exponent + Bias

Example:

Suppose the actual exponent is 3.

For single precision:

3+127=130

Convert 130 into 8-bit binary:

130=10000010_2

So the exponent field stores:

```
10000010
```

Why use a bias?

It allows positive and negative exponents to be represented using an unsigned exponent field.

## **Fraction field**

The fraction field stores the significant binary digits.

For normalized binary numbers, the value has the form:

1.fraction * 2^exponent

The leading 1 is implicit. It is not stored in the fraction field.

For example:

1.101_2

The stored fraction bits are:

```
10100000000000000000000
```

The leading 1 is understood automatically for a normal number.

This is called the hidden bit or implicit leading bit.

## **Complete IEEE 754 example**

Let's represent:

10.5

using 32-bit single precision.

### **Step 1: Convert the integer part to binary**

10 in binary:

10_{10}=1010_2

### **Step 2: Convert the fractional part to binary**

0.5 in binary:

0.5_{10}=0.1_2

So:

10.5_{10}=1010.1_2

### **Step 3: Normalize the binary number**

Move the binary point until one nonzero digit remains before it.

1010.1_2=1.0101_2 * 2^3

Therefore:

- Sign = 0
- Actual exponent = 3
- Fraction = 0101

### **Step 4: Calculate the biased exponent**

Single-precision bias = 127.

3+127=130

Convert 130 into binary:

```
10000010
```

### **Step 5: Fill the fraction field**

The normalized number is:

1.0101_2

Remove the implicit leading 1.

The fraction field becomes:

```
01010000000000000000000
```

### **Step 6: Combine all fields**

## **IEEE 754 representation of 10.5**

### **0**

Sign

### **10000010**

Exponent

#### **01010000000000000000000**

Fraction

Complete 32-bit representation

```
01000001001010000000000000000000
```

Hexadecimal representation

## **0x41280000**

This is the IEEE 754 single-precision representation of 10.5.

## **Single precision vs double precision**

| Feature                       | Single precision | Double precision |
| ----------------------------- | ---------------- | ---------------- |
| Total bits                    | 32               | 64               |
| Exponent bits                 | 8                | 11               |
| Fraction bits                 | 23               | 52               |
| Bias                          | 127              | 1023             |
| Approximate decimal precision | 7 digits         | 15–17 digits     |

Double precision provides greater precision and a wider range.

JavaScript's standard `Number` type uses IEEE 754 double precision.

This is why JavaScript numbers generally have around 15–17 significant decimal digits of precision.

## **Why does 0.1 + 0.2 produce 0.30000000000000004?**

This is a common JavaScript interview question.

Consider:

```
console.log(0.1 + 0.2);
```

Output:

```
0.30000000000000004
```

Why?

Because decimal fractions such as 0.1 and 0.2 do not have exact finite binary representations.

Let's compare.

In decimal:

0.5=0.5

It has an exact binary representation:

0.5=0.1_2

But 0.1 in binary becomes a repeating sequence:

0.1_{10}=0.0001100110011..._2 

The computer has limited storage bits.

It must round the repeating binary value to fit the available precision.

The stored values are therefore approximations.

When you add them, the small representation errors produce the familiar result.

This is called floating-point precision error.

### **How should you compare floating-point values?**

Avoid directly checking equality when rounding errors are possible.

Instead, compare the difference against a small tolerance.

```
const a = 0.1 + 0.2;
const b = 0.3;

console.log(Math.abs(a - b) < 1e-10);
```

Output:

```
true
```

For financial calculations, use integer minor units where appropriate, such as paise instead of rupees, or a suitable decimal arithmetic library. Choose precision and rounding rules explicitly.

## **Special floating-point values**

IEEE 754 defines special representations.

### **Positive and negative infinity**

```
console.log(1 / 0);
console.log(-1 / 0);
```

Output:

```
Infinity
-Infinity
```

Infinity represents a value beyond the finite range.

### **NaN**

NaN means "Not a Number".

```
console.log(0 / 0);
console.log(Number("hello"));
```

Output:

```
NaN
NaN
```

One unusual behavior:

```
console.log(NaN === NaN);
```

Output:

```
false
```

To check for NaN:

```
console.log(Number.isNaN(NaN));
```

Output:

```
true
```

### **Positive zero and negative zero**

IEEE 754 supports both.

```
console.log(0 === -0);
```

Output:

```
true
```

Although they compare equal, certain operations distinguish them:

```
console.log(1 / 0);
console.log(1 / -0);
```

Output:

```
Infinity
-Infinity
```

## **Normalized and denormalized numbers**

We have used normalized binary numbers such as:

1.0101_2 * 2^3

For normal IEEE 754 values:

- The exponent field is neither all zeros nor all ones.
- The leading significand bit is implicitly 1.

But very small values need another representation.

These are called subnormal numbers, also known as denormalized numbers.

For subnormal values:

- The exponent field is all zeros.
- The implicit leading bit is 0 instead of 1.
- They allow representation of values closer to zero than the smallest positive normal number.

Special exponent patterns:

| Exponent field                 | Fraction field | Meaning                       |
| ------------------------------ | -------------- | ----------------------------- |
| All zeros                      | All zeros      | Positive or negative zero     |
| All zeros                      | Nonzero        | Subnormal number              |
| Neither all zeros nor all ones | Any            | Normal number                 |
| All ones                       | All zeros      | Positive or negative infinity |
| All ones                       | Nonzero        | NaN                           |

## **Floating-point interview questions**

**Question: What is IEEE 754?**

Answer: It is a standard defining floating-point representation and arithmetic, including single precision, double precision, rounding, infinity and NaN.

**Question: How many bits does a single-precision float use?**

Answer: 32 bits, divided into 1 sign bit, 8 exponent bits and 23 fraction bits.

**Question: How many bits does a double-precision float use?**

Answer: 64 bits, divided into 1 sign bit, 11 exponent bits and 52 fraction bits.

**Question: What is exponent bias?**

Answer: It is a constant added to the actual exponent before storage. The bias is 127 for single precision and 1023 for double precision.

**Question: Why is there a hidden bit?**

Answer: Normalized binary numbers always have a leading 1. IEEE 754 does not need to store it, so the fraction field provides one additional bit of effective precision.

**Question: Why does&#x20;**`0.1 + 0.2`**&#x20;produce an unexpected result in JavaScript?**

Answer: Both decimal fractions have repeating binary representations. Finite floating-point storage rounds them, producing a small representation error.

**Question: Does JavaScript use single or double precision for its regular Number type?**

Answer: Double precision, based on IEEE 754 binary64.

**Question: What is the difference between infinity and NaN?**

Answer:

- Infinity represents an unbounded positive or negative result.
- NaN represents an undefined or invalid numeric result.

## **What you should remember**

- Integer representation handles whole numbers.
- Floating-point representation handles fractional and very large or small values.
- IEEE 754 defines common floating-point formats.
- Single precision uses 32 bits.
- Double precision uses 64 bits.
- Floating-point values have finite precision.
- JavaScript `Number` uses double precision.
- Decimal fractions such as 0.1 often cannot be represented exactly in binary.

# **Endianness: Big-Endian vs Little-Endian**

Endianness describes the order in which a computer stores the bytes of a multi-byte value in memory.

To understand it, first understand bits, bytes and memory.

## **Bits and bytes**

A bit is the smallest unit of data.

It stores either 0 or 1.

A byte contains 8 bits.

```
1 byte = 8 bits

10101010
```

A 32-bit integer contains:

32/8=4 bytes

For example:

```
12345678 (hexadecimal)
```

Split it into four bytes:

```
12 | 34 | 56 | 78
```

Each pair of hexadecimal digits represents one byte.

The question is: In which order should these four bytes be stored in memory?

That's where endianness comes in.

## **Big-endian**

Big-endian stores the most significant byte at the lowest memory address.

The most significant byte is the byte containing the highest-order bits.

Consider:

```
Value: 0x12345678
```

Memory layout:

| Memory address | Stored byte |
| -------------- | ----------- |
| 1000           | 12          |
| 1001           | 34          |
| 1002           | 56          |
| 1003           | 78          |

**Big-endian memory layout**

# **12**

Address 1000

# **34**

Address 1001

# **56**

Address 1002

# **78**

Address 1003

Most significant byte comes first.

The bytes appear in the same order as the written hexadecimal value.

## **Little-endian**

Little-endian stores the least significant byte at the lowest memory address.

The least significant byte contains the lowest-order bits.

For the same value:

```
Value: 0x12345678
```

Memory layout:

| Memory address | Stored byte |
| -------------- | ----------- |
| 1000           | 78          |
| 1001           | 56          |
| 1002           | 34          |
| 1003           | 12          |

**Little-endian memory layout**

# **78**

Address 1000

# **56**

Address 1001

# **34**

Address 1002

# **12**

Address 1003

Least significant byte comes first.

Notice that the bytes are reversed in memory.

Important: The individual bits inside each byte are not reversed. Only the byte order changes.

## **Compare both formats**

For the value:

```
0x12345678
```

| Address | Big-endian | Little-endian |
| ------- | ---------- | ------------- |
| 1000    | 12         | 78            |
| 1001    | 34         | 56            |
| 1002    | 56         | 34            |
| 1003    | 78         | 12            |

The numeric value is identical. Only its memory layout differs.

## **Another example: Store 500 in memory**

First convert 500 to hexadecimal.

500_{10}=01F4_{16} 

Using a 16-bit integer, we have two bytes:

```
01 | F4
```

Big-endian:

| Address | Byte |
| ------- | ---- |
| 2000    | 01   |
| 2001    | F4   |

Little-endian:

| Address | Byte |
| ------- | ---- |
| 2000    | F4   |
| 2001    | 01   |

Both represent the same number, 500.

## **Why do computers use different endianness?**

Different processor architectures have historically adopted different byte-order conventions.

For example:

- x86 and x86-64 processors use little-endian memory representation for ordinary multi-byte values.
- ARM processors support little-endian operation and also have big-endian capabilities.
- Some other architectures support configurable byte order.

Little-endian is common in modern desktop and laptop processors.

Big-endian remains important in networking protocols and some data formats.

## **Network byte order**

Networking introduces an important concept called network byte order.

Network protocols commonly use big-endian byte order for multi-byte numeric fields.

For example, suppose a network protocol needs to send:

```
0x1234
```

It sends the bytes in this order:

```
12 34
```

This convention helps different systems communicate consistently, even when their CPUs use different native byte orders.

Network byte order is therefore big-endian.

You may encounter this term in socket programming and network protocol documentation.

## **How to identify endianness**

Suppose you have a 32-bit number:

```
0xA1B2C3D4
```

If the first byte at the lowest memory address is `A1`, it is big-endian.

If the first byte at the lowest memory address is `D4`, it is little-endian.

Remember:

- Big-endian: most significant byte first.
- Little-endian: least significant byte first.

## **JavaScript example**

JavaScript provides `ArrayBuffer` and `DataView` to work with binary data and specify byte order.

```
const buffer = new ArrayBuffer(4);

const view = new DataView(buffer);

view.setUint32(0, 0x12345678, false);

console.log(
  [...new Uint8Array(buffer)]
    .map(byte => byte.toString(16).padStart(2, "0"))
);
```

Output:

```
["12", "34", "56", "78"]
```

Here, `false` specifies big-endian byte order.

Now change it to `true`:

```
view.setUint32(0, 0x12345678, true);
```

Output:

```
["78", "56", "34", "12"]
```

Here, `true` specifies little-endian byte order.

This is useful when reading binary files, processing network packets and implementing file formats.

## **Common interview questions**

**Question: What is endianness?**

Answer: Endianness defines the order in which bytes of a multi-byte value are stored in memory.

**Question: What is the difference between big-endian and little-endian?**

Answer:

- Big-endian stores the most significant byte first.
- Little-endian stores the least significant byte first.

**Question: Does endianness change the actual numeric value?**

Answer: No. It changes only the order of bytes in memory.

**Question: Which byte order is used by network protocols?**

Answer: Big-endian, commonly called network byte order.

**Question: If&#x20;**`0x12345678`**&#x20;is stored in little-endian format, what is the first byte at the lowest address?**

Answer: `78`.

**Question: Are the bits inside each byte reversed in little-endian?**

Answer: No. Endianness changes byte order, not bit order within each byte.

**Question: Why does endianness matter?**

Answer: It matters when different systems exchange binary data, read files, communicate through network protocols, or interpret memory values.

# **CPU Organization and Architecture**

A computer runs programs by executing instructions.

But who executes those instructions?

The CPU, or Central Processing Unit.

The CPU is often called the brain of the computer because it performs calculations, makes decisions, and controls instruction execution.

Let's understand its internal components.

## **What is a CPU?**

The CPU is the main processing unit that executes program instructions.

For example, consider this JavaScript code:

```
let a = 10;
let b = 20;
let result = a + b;
```

At a high level, the computer must:

- Store the values 10 and 20.
- Retrieve the values when needed.
- Perform addition.
- Store the result.
- Continue executing the program.

The CPU performs the required machine instructions to accomplish these operations.


## **Main components of a CPU**

A CPU has several important components.

| Component      | Responsibility                                                    |
| -------------- | ----------------------------------------------------------------- |
| ALU            | Performs arithmetic and logical operations                        |
| Control Unit   | Coordinates instruction execution                                 |
| Registers      | Hold small amounts of data inside the CPU                         |
| Cache          | Stores frequently accessed data and instructions close to the CPU |
| Internal buses | Transfer data and control signals                                 |

Let's examine the most important components.

## **Arithmetic Logic Unit (ALU)**

The ALU performs arithmetic and logical operations.

### **Arithmetic operations**

- Addition
- Subtraction
- Multiplication
- Division
- Increment
- Decrement

Example:

10+20=30

The ALU performs the addition.

### **Logical operations**

- AND
- OR
- NOT
- XOR
- Comparisons

Example:

```
A = 1010
B = 1100

A AND B
  1010
& 1100
------
  1000
```

The ALU performs this bitwise operation.

It also evaluates comparisons such as:

10>5

The result is true.

**Important:** The ALU performs the operation. The Control Unit coordinates when and how the operation happens.

## **Control Unit (CU)**

The Control Unit manages and coordinates CPU operations.

It:

- Fetches instructions from memory.
- Decodes instructions.
- Determines what operation is required.
- Sends control signals to CPU components.
- Coordinates data movement.

Example:

Suppose the instruction is:

```
ADD R1, R2, R3
```

Assume this instruction means:

R1=R2+R3

The Control Unit:

- Identifies the instruction as addition.
- Selects the required registers.
- Directs the ALU to perform addition.
- Coordinates storing the result in R1.

The ALU performs the addition. The Control Unit coordinates the process.

## **CPU Registers**

Registers are small, high-speed storage locations inside the CPU.

They temporarily hold:

- Data being processed.
- Memory addresses.
- Instructions.
- Intermediate results.

Why do we need registers?

The CPU needs fast access to values while executing instructions. Accessing registers is generally faster than accessing main memory.

Important CPU registers include:

| Register                  | Full form               | Purpose                                          |
| ------------------------- | ----------------------- | ------------------------------------------------ |
| PC                        | Program Counter         | Holds the address of the next instruction        |
| IR                        | Instruction Register    | Holds the current instruction                    |
| MAR                       | Memory Address Register | Holds the memory address being accessed          |
| MDR                       | Memory Data Register    | Holds data being transferred to or from memory   |
| Accumulator               | AC                      | Holds intermediate arithmetic or logical results |
| General-purpose registers | GPRs                    | Store operands and temporary values              |

Let's understand the important ones.

### **Program Counter (PC)**

The Program Counter stores the address of the next instruction to be fetched.

Example:

Suppose instructions are stored at these memory addresses:

| Address | Instruction    |
| ------- | -------------- |
| 100     | LOAD R1, 10    |
| 104     | LOAD R2, 20    |
| 108     | ADD R3, R1, R2 |
| 112     | STORE R3, 200  |

Assume each instruction occupies 4 bytes.

Initially:

```
PC = 100
```

After fetching the instruction at address 100, the PC normally advances to:

```
PC = 104
```

Then it advances to 108, and so on.

A branch or jump instruction can change the PC to a different address.

### **Instruction Register (IR)**

The Instruction Register holds the instruction currently being decoded or executed.

For example:

```
IR = ADD R3, R1, R2
```

The CPU reads this instruction and determines what operation it represents.

### **Memory Address Register (MAR)**

MAR stores the memory address the CPU wants to access.

Example:

```
MAR = 200
```

The CPU wants to access memory location 200.

### **Memory Data Register (MDR)**

MDR temporarily stores the data being transferred between the CPU and memory.

For example:

```
MAR = 200
MDR = 50
```

This means the data value 50 is being transferred to or from memory location 200, depending on the operation.

Some processor architectures use different names or implementations for these functions. These registers are commonly taught using a simplified CPU model.

## **CPU buses**

A bus is a communication pathway used to transfer information between computer components.

Three commonly taught bus types are:

| Bus         | Purpose                         |
| ----------- | ------------------------------- |
| Data Bus    | Transfers data                  |
| Address Bus | Carries memory or I/O addresses |
| Control Bus | Carries control signals         |

### **Data Bus**

Transfers actual data.

Example:

```
CPU  <---- 50 ---->  Memory
```

The data bus carries the value 50.

### **Address Bus**

Carries the address of the location being accessed.

Example:

```
CPU  ---- 200 ---->  Memory
```

The address bus carries address 200.

### **Control Bus**

Carries signals that coordinate operations.

Examples:

- Read
- Write
- Interrupt
- Clock and control signals

### **Compare the three buses**

Imagine the CPU wants to read data from memory address 200.

1. Address bus carries address 200.
2. Control bus carries the read signal.
3. Memory returns the requested data through the data bus.


## **Fetch-Decode-Execute cycle**

Core COA concept

The CPU repeatedly performs a cycle called the instruction cycle.

It has three fundamental stages:

1. Fetch
2. Decode
3. Execute

Some descriptions break it into additional stages, such as memory access and write-back. We'll cover those when we study pipelining.

### **Fetch**

The CPU retrieves the next instruction from memory.

Suppose:

```
PC = 100
```

The CPU:

- Uses the address in the PC.
- Retrieves the instruction from memory address 100.
- Places the instruction into the IR.
- Advances the PC to the next instruction address, unless control flow changes it.

Example:

```
Memory[100] = LOAD R1, 10

IR = LOAD R1, 10
PC = 104
```

### **Decode**

The Control Unit interprets the instruction.

Suppose:

```
IR = ADD R3, R1, R2
```

The CPU identifies:

- Operation: ADD
- Destination: R3
- First operand: R1
- Second operand: R2

It determines which registers and execution units are needed.

### **Execute**

The CPU performs the required operation.

Suppose:

```
R1 = 10
R2 = 20
```

The ALU performs:

10+20=30

The result is written to R3:

```
R3 = 30
```

The CPU then continues with the next instruction.

## **Complete worked example**

Let's trace a small instruction sequence.

Assume the following initial values:

```
R1 = 10
R2 = 20
R3 = 0
PC = 100
```

Program:

| Address | Instruction    |
| ------- | -------------- |
| 100     | ADD R3, R1, R2 |
| 104     | SUB R1, R2, R3 |
| 108     | STORE R3, 200  |

We'll trace each instruction.

### **Instruction at address 100**

```
ADD R3, R1, R2
```

Fetch:

```
IR = ADD R3, R1, R2
PC = 104
```

Decode:

```
Operation = ADD
Source registers = R1, R2
Destination = R3
```

Execute:

R3=10+20=30

Registers now:

| Register | Value |
| -------- | ----- |
| R1       | 10    |
| R2       | 20    |
| R3       | 30    |

### **Instruction at address 104**

```
SUB R1, R2, R3
```

Fetch:

```
IR = SUB R1, R2, R3
PC = 108
```

Decode:

```
Operation = SUB
Source registers = R2, R3
Destination = R1
```

Execute:

R1=20-30=-10

Registers now:

| Register | Value |
| -------- | ----- |
| R1       | -10   |
| R2       | 20    |
| R3       | 30    |

### **Instruction at address 108**

```
STORE R3, 200
```

Fetch:

```
IR = STORE R3, 200
PC = 112
```

Decode:

```
Operation = STORE
Source register = R3
Memory address = 200
```

Execute:

```
Memory[200] = 30
```

Final state:

| Location    | Value |
| ----------- | ----- |
| R1          | -10   |
| R2          | 20    |
| R3          | 30    |
| Memory[200] | 30    |
| PC          | 112   |

This is a simplified educational instruction model. Real processors use architecture-specific instructions and execution mechanisms.

## **Instruction types**

CPU instructions are broadly classified into several categories.

| Instruction category | Purpose                    | Example          |
| -------------------- | -------------------------- | ---------------- |
| Data transfer        | Move data                  | LOAD, STORE, MOV |
| Arithmetic           | Calculate values           | ADD, SUB, MUL    |
| Logical              | Perform bitwise operations | AND, OR, XOR     |
| Control flow         | Change execution order     | JMP, CALL, RET   |
| Comparison           | Compare values             | CMP              |
| Shift                | Shift bits                 | SHL, SHR         |

### **Data transfer**

```
MOV R1, R2
```

Copies the value from R2 into R1.

### **Arithmetic**

```
ADD R1, R2, R3
```

Adds R2 and R3, then stores the result in R1.

### **Logical**

```
AND R1, R2, R3
```

Performs a bitwise AND.

### **Control flow**

```
JMP 500
```

Changes the instruction flow to address 500.

These examples use generic assembly-like syntax. Actual syntax varies by processor architecture.

## **What happens when a program runs?**

Let's connect CPU architecture to software development.

Consider:

```
let total = 10 + 20;
console.log(total);
```

At a high level:

- JavaScript source code is processed by the JavaScript engine.
- The engine interprets or compiles it into executable instructions.
- The CPU executes the resulting machine instructions.
- CPU registers and memory hold the values needed during execution.
- The result is eventually passed to the output mechanism.

Important distinction:

The CPU does not directly understand JavaScript syntax such as `let`, `console.log`, or `+`.

It executes machine instructions produced or used by the JavaScript engine.

We'll study compilation, interpretation and JIT later in the CS fundamentals section.

## **Interview questions with answers**

**Question: What are the main components of a CPU?**

Answer: The ALU, Control Unit and registers are fundamental components. Modern CPUs also include caches and other specialized execution units.

**Question: What is the responsibility of the ALU?**

Answer: It performs arithmetic and logical operations such as addition, subtraction, AND, OR and comparisons.

**Question: What does the Control Unit do?**

Answer: It coordinates instruction execution by fetching and decoding instructions and controlling the movement of data and operations.

**Question: What is the Program Counter?**

Answer: It holds the address of the next instruction to be fetched. Branch and jump instructions can change its value.

**Question: What is the difference between PC and IR?**

Answer:

- PC identifies the next instruction's address.
- IR holds the current instruction being processed.

**Question: What is the difference between MAR and MDR?**

Answer:

- MAR holds the memory address being accessed.
- MDR holds the data being transferred.

**Question: Explain the fetch-decode-execute cycle.**

Answer:

- Fetch: Retrieve an instruction from memory.
- Decode: Determine what the instruction requires.
- Execute: Perform the required operation.

**Question: What are the three main system buses?**

Answer:

- Data bus transfers data.
- Address bus carries addresses.
- Control bus carries control signals.

**Question: Does the CPU directly execute JavaScript code?**

Answer: No. A JavaScript engine processes the source code and produces or executes machine-level instructions that the CPU understands.

**Question: What happens to the Program Counter after a normal instruction fetch?**

Answer: It advances to the next instruction address. The amount depends on the instruction size and architecture. Branches and jumps can change it.

# **Machine Instructions, Instruction Formats and Addressing Modes**

In the previous lesson, we learned how the CPU fetches, decodes and executes instructions.

Now let's understand what an instruction contains and how the CPU finds the data needed to execute it.

## **What is a machine instruction?**

A machine instruction is a binary command that tells the CPU to perform a specific operation.

For example:

```
ADD R1, R2, R3
```

This is a human-readable assembly representation.

It tells the CPU:

R1=R2+R3

The actual machine instruction is encoded in binary.

For example, a hypothetical instruction might look like:

```
0001 001 010 011
```

This is an illustrative encoding, not the actual encoding of a particular CPU.

A machine instruction typically contains:

- Opcode
- Operand information
- Sometimes addressing-mode information

## **Opcode and operands**

### **Opcode**

Opcode means operation code.

It identifies what operation the CPU must perform.

Examples:

| Opcode | Operation                   |
| ------ | --------------------------- |
| ADD    | Addition                    |
| SUB    | Subtraction                 |
| MUL    | Multiplication              |
| AND    | Bitwise AND                 |
| OR     | Bitwise OR                  |
| LOAD   | Read data                   |
| STORE  | Write data                  |
| JMP    | Jump to another instruction |

### **Operand**

An operand identifies the data or location on which the operation works.

Consider:

```
ADD R1, R2, R3
```

Here:

- ADD is the operation.
- R2 and R3 are source operands.
- R1 is the destination operand.

Another example:

```
ADD R1, R2, 10
```

Here, 10 is an immediate operand.

The exact operand order depends on the instruction set architecture (ISA).

## **Instruction formats**

An instruction format defines how the bits of an instruction are organized.

Consider a hypothetical 16-bit instruction:

```
| Opcode | Destination | Source 1 | Source 2 |
| 4 bits |   4 bits    |  4 bits  |  4 bits  |
```

Total:

4+4+4+4=16 bits

For example:

```
0001 0001 0010 0011
```

Suppose:

- `0001` = ADD
- `0001` = R1
- `0010` = R2
- `0011` = R3

The instruction means:

```
ADD R1, R2, R3
```

The CPU decodes the opcode and register fields to determine what to do.

Actual instruction formats differ across architectures. Some instructions have variable lengths, while others use fixed-length formats.

## **Types of instruction formats**

A common way to classify instructions is by the number of explicit address fields.

### **Three-address instruction**

Contains three operands.

```
ADD R1, R2, R3
```

Meaning:

R1=R2+R3

Advantages:

- Clear source and destination operands.
- Fewer instructions may be needed.

### **Two-address instruction**

Contains two operands.

```
ADD R1, R2
```

Meaning:

R1=R1+R2

The first operand acts as both source and destination.

### **One-address instruction**

Uses an implicit accumulator.

```
ADD X
```

Meaning:

AC=AC+Memory[X]

The accumulator is an implied operand.

### **Zero-address instruction**

Uses an implicit stack.

```
ADD
```

The CPU takes the top two values from the stack, adds them and pushes the result.

For example, suppose the stack contains:

```
Top → 20
       10
```

After ADD:

```
Top → 30
```

These are traditional instruction-format categories. Modern architectures use a variety of instruction formats.

# **Addressing modes**

Addressing modes define how an instruction identifies its operand.

This is an important concept because the CPU needs to know where the data is located.

Let's use the following example values:

```
R1 = 10
R2 = 20

Memory[100] = 50
Memory[200] = 75
```

## **Immediate addressing**

The actual value is included directly in the instruction.

Example:

```
MOV R1, #25
```

Meaning:

```
R1 = 25
```

The value 25 is part of the instruction itself.

It does not need to be fetched from a separate data memory location.

**Immediate addressing**

**Instruction**

MOV R1, #25

**Register R1**

# **25**

Use immediate addressing when the instruction needs a constant value.

## **Register addressing**

The operand is stored in a CPU register.

Example:

```
ADD R1, R2
```

Meaning:

```
R1 = R1 + R2
```

If:

```
R1 = 10
R2 = 20
```

Then:

```
R1 = 30
```

The CPU obtains the operands directly from registers.

This is generally fast because registers are inside the CPU.

## **Direct addressing**

The instruction contains the memory address where the operand is stored.

Example:

```
LOAD R1, [100]
```

Meaning:

```
R1 = Memory[100]
```

Given:

```
Memory[100] = 50
```

The result is:

```
R1 = 50
```

The instruction directly specifies the memory address.

## **Indirect addressing**

The instruction points to a location that contains the actual operand's address.

Example:

```
R1 = 100
Memory[100] = 200
Memory[200] = 75
```

Instruction:

```
LOAD R2, [[R1]]
```

Conceptually:

- R1 contains 100.
- Memory address 100 contains 200.
- Memory address 200 contains 75.
- The CPU loads 75 into R2.

Result:

```
R2 = 75
```

The important distinction:

- Direct addressing: the instruction identifies the operand's memory address.
- Indirect addressing: the instruction identifies a location that leads to the operand's address.

The notation above is illustrative. Actual assembly syntax varies.

## **Register indirect addressing**

A register contains the memory address of the operand.

Example:

```
R1 = 100
Memory[100] = 50
```

Instruction:

```
LOAD R2, [R1]
```

Meaning:

```
R2 = Memory[R1]
```

Result:

```
R2 = 50
```

Here, the register stores the address, not the actual data.

## **Indexed addressing**

The effective address is calculated by adding an index to a base address.

EA=Base+Index 

Example:

```
Base address = 100
Index = 4
```

Therefore:

EA=100+4=104

If:

```
Memory[104] = 80
```

The CPU accesses the value 80.

This is useful when accessing array elements.

For example, an array stored in consecutive memory locations:

| Address | Value |
| ------- | ----- |
| 100     | 10    |
| 104     | 20    |
| 108     | 30    |
| 112     | 40    |

To access the third element, the CPU calculates the appropriate address using the base and index.

The actual index calculation also depends on the element size.

## **Base plus offset addressing**

The effective address is calculated using a base register and a constant offset.

EA=Base+Offset

Example:

```
R1 = 1000
Offset = 8
```

Then:

EA=1000+8=1008

If the instruction loads from that address, the CPU accesses `Memory[1008]`.

This addressing mode is commonly used to access fields within structures and local variables in stack frames.

## **Relative addressing**

The effective address is calculated relative to the current instruction location, commonly using the Program Counter.

EA=PC+Offset

Example:

```
PC = 1000
Offset = 40
```

Then:

EA=1040 

This is useful for branch instructions.

The precise base used by a branch calculation depends on the architecture. Some architectures use the current instruction address, while others use the address of the next instruction.

## **Addressing modes comparison**

| Addressing mode   | Where is the operand?                     | Example                 |
| ----------------- | ----------------------------------------- | ----------------------- |
| Immediate         | Inside instruction                        | `MOV R1, #25`           |
| Register          | CPU register                              | `ADD R1, R2`            |
| Direct            | Memory address specified in instruction   | `LOAD R1, [100]`        |
| Indirect          | Address obtained through another location | `LOAD R1, [[100]]`      |
| Register indirect | Memory address stored in register         | `LOAD R1, [R2]`         |
| Indexed           | Base plus index                           | `LOAD R1, [Base+Index]` |
| Base plus offset  | Base register plus constant               | `LOAD R1, [R2+8]`       |
| Relative          | PC plus offset                            | `BEQ +40`               |

Different ISAs support different subsets and variations of these addressing modes.

# **Stack operations**

A stack is a data structure that follows LIFO.

LIFO means Last In, First Out.

The last item inserted is the first item removed.

Think of a stack of plates.

- You place a plate on top.
- You remove the top plate first.

A CPU uses stack memory for function calls, local variables, return addresses and temporary values.

## **PUSH operation**

PUSH adds a value to the top of the stack.

Example:

```
PUSH 10
PUSH 20
PUSH 30
```

Stack:

```
Top → 30
       20
       10
```

## **POP operation**

POP removes the top value.

```
POP
```

The value 30 is removed.

Stack:

```
Top → 20
       10
```

The exact way the stack pointer changes depends on the architecture and stack convention.

## **Stack Pointer (SP)**

The Stack Pointer is a CPU register that tracks the current top of the stack.

When you push or pop values, the stack pointer changes.

Example:

```
PUSH 10
PUSH 20
POP
```

After these operations:

```
Stack contains: 10
```

The Stack Pointer points to the remaining top element.

# **CALL and RETURN instructions**

Functions in programs need a way to transfer execution to another location and then return.

CPU architectures provide call and return mechanisms.

Consider this pseudocode:

```
MAIN:
    CALL ADD_NUMBERS
    PRINT RESULT

ADD_NUMBERS:
    ADD R1, R2
    RETURN
```

What happens?

### **CALL**

When the CPU executes CALL:

- It saves the return address, usually on the stack or in a link register.
- It transfers control to the function's starting address.

### **Function execution**

The CPU executes the function's instructions.

### **RETURN**

When the CPU executes RETURN:

- It retrieves the saved return address.
- It resumes execution from that location.

**Function call flow**

1. MAIN executes CALL ADD_NUMBERS
2. Return address is saved
3. CPU jumps to ADD_NUMBERS
4. Function instructions execute
5. RETURN transfers control back to MAIN
6. MAIN continues with PRINT RESULT

## **Connection to JavaScript**

Consider:

```
function add(a, b) {
    return a + b;
}

const result = add(10, 20);
console.log(result);
```

Output:

```
30
```

At a conceptual level:

- The function is called.
- Arguments are made available to the function.
- Execution moves into the function.
- The addition is performed.
- The result is returned.
- Execution continues after the function call.

The JavaScript engine manages these operations. It might use stack frames, registers, optimized machine code and other runtime mechanisms.

Do not assume every JavaScript function call maps directly to one specific CPU CALL instruction. Modern engines optimize execution.

# **Solved interview questions**

**Question: What is an opcode?**

Answer: An opcode is the part of a machine instruction that identifies the operation to perform, such as ADD, SUB or LOAD.

**Question: What is the difference between opcode and operand?**

Answer:

- Opcode identifies the operation.
- Operand identifies the data or location used by the operation.

**Question: What is immediate addressing?**

Answer: The operand value is included directly in the instruction.

Example:

```
MOV R1, #10
```

**Question: What is the difference between direct and indirect addressing?**

Answer:

- Direct addressing specifies the operand's memory address.
- Indirect addressing obtains the operand's address through another location.

**Question: What is indexed addressing used for?**

Answer: It calculates an effective address using a base address and an index. It is useful for accessing array elements.

**Question: What is a stack?**

Answer: A stack is a LIFO data structure. It is used for function calls, return addresses, local variables and temporary data.

**Question: What is the difference between PUSH and POP?**

Answer:

- PUSH adds an item to the stack.
- POP removes the top item.

**Question: What happens when a function is called at the CPU level?**

Answer: Execution transfers to the function. The return address and required execution state are preserved using architecture-specific mechanisms. The function executes and eventually returns control to the caller.

**Question: What is the difference between PC and SP?**

Answer:

- PC tracks the instruction execution location.
- SP tracks the top of the current stack.

**Question: What is a zero-address instruction?**

Answer: It is an instruction that uses implicit operands, usually from a stack. For example, ADD removes two values from the stack and pushes their sum.

# **CPU Memory Hierarchy**

Your CPU works with different types of memory. Some are extremely fast but small. Others are slower but store much more data.

The CPU uses a memory hierarchy to balance speed, storage capacity, and cost.

Let's understand how it works.

## **Why does a computer need different memory levels?**

Imagine your CPU needs to execute this instruction:

```
total = price * quantity;
```

It needs the values of `price` and `quantity`.

The CPU cannot efficiently fetch every value directly from RAM because RAM is slower than the CPU's internal operations.

Instead, computers use several levels of memory.

- Small, fast memory stays close to the CPU.
- Larger, slower memory stores more data.
- Frequently used data gets kept closer to the CPU.

## **The memory hierarchy**

## **Memory hierarchy**

**CPU Registers**

Fastest · Smallest capacity

**L1 Cache**

Very fast · Very small

**L2 Cache**

Fast · Small

**L3 Cache**

Larger · Slower than L1 and L2

**RAM**

Main memory · Larger capacity

**SSD / HDD**

Largest capacity · Much slower

Top to bottom: capacity generally increases, while access speed decreases.

| Memory    | Typical purpose                                |
| --------- | ---------------------------------------------- |
| Registers | Hold values currently used by CPU instructions |
| L1 cache  | Keep immediately needed instructions and data  |
| L2 cache  | Store additional frequently accessed data      |
| L3 cache  | Larger cache, often shared between CPU cores   |
| RAM       | Hold currently running programs and their data |
| SSD/HDD   | Store files and programs permanently           |

The exact sizes and speeds depend on the processor and device.

## **Registers**

Registers are tiny storage locations inside the CPU.

They hold values the CPU needs immediately.

For example:

```
A = 10
B = 20
C = A + B
```

The CPU might place `10` and `20` in registers, perform the addition in the ALU, and store `30` in another register.

You already studied registers such as:

- Program Counter (PC)
- Instruction Register (IR)
- Memory Address Register (MAR)
- Memory Data Register (MDR)
- General-Purpose Registers (GPRs)

Registers are faster to access than cache and RAM.

## **Cache memory**

Cache is a small, high-speed memory located on or very close to the CPU.

Its purpose is to reduce the time the CPU spends waiting for data from RAM.

Consider this JavaScript code:

```
const numbers = [10, 20, 30, 40, 50];

let total = 0;

for (let i = 0; i < numbers.length; i++) {
    total += numbers[i];
}
```

The CPU repeatedly reads elements from the array.

If the required data is already in cache, the CPU gets it much faster than fetching it from RAM.

This is why cache improves performance.

## **L1, L2 and L3 cache**

Modern CPUs often have three cache levels.

| Cache | Characteristics                      |
| ----- | ------------------------------------ |
| L1    | Smallest and fastest                 |
| L2    | Larger, usually slower than L1       |
| L3    | Larger still, usually slower than L2 |

Typical illustrative capacities:

| Level | Example capacity                       |
| ----- | -------------------------------------- |
| L1    | 32–128 KB per core                     |
| L2    | 256 KB–2 MB per core                   |
| L3    | Several MB to tens of MB, often shared |

These are examples, not fixed specifications.

### **How does the CPU search for data?**

Suppose the CPU needs a value.

1. It checks L1 cache.
2. If the value is absent, it checks L2.
3. If absent there, it checks L3.
4. If absent there, it fetches the required data from RAM.

The exact cache organization and lookup process depend on the processor.

This leads to two important terms.

- Cache hit: The requested data is found in the cache.
- Cache miss: The requested data is not found at that cache level.

Example:

```
CPU requests value X.

L1: Miss
L2: Hit

Result: X is obtained from L2.
```

The CPU does not need to fetch X from RAM in this example.

## **SRAM vs DRAM**

Two important types of memory are SRAM and DRAM.

| Feature          | SRAM       | DRAM        |
| ---------------- | ---------- | ----------- |
| Full form        | Static RAM | Dynamic RAM |
| Common use       | CPU cache  | Main memory |
| Speed            | Faster     | Slower      |
| Cost per bit     | Higher     | Lower       |
| Density          | Lower      | Higher      |
| Refresh required | No         | Yes         |

### **SRAM**

SRAM stores each bit using a circuit made from multiple transistors.

It retains its value while power is supplied. It does not require periodic refreshing.

Its speed and cost make it suitable for CPU caches.

### **DRAM**

DRAM stores each bit using a capacitor and a transistor.

The capacitor gradually loses its charge. Therefore, DRAM needs periodic refreshing while powered.

DRAM is cheaper and supports higher storage density.

It is commonly used for main memory, such as your computer's RAM.

Important distinction:

- SRAM is commonly used for cache.
- DRAM is commonly used for main memory.
- Both are volatile. They lose their contents when power is removed.

## **Locality of reference**

This is one of the most important concepts behind cache memory.

Programs tend to access the same data or nearby data repeatedly.

This behavior is called locality of reference.

There are two main types.

### **Temporal locality**

If a program accesses a particular value now, it is likely to access the same value again soon.

Example:

```
let total = 0;

for (let i = 0; i < 100; i++) {
    total += i;
}
```

The variable `total` gets accessed repeatedly.

The CPU benefits from keeping frequently used data close by.

### **Spatial locality**

If a program accesses one memory location, it is likely to access nearby memory locations soon.

Example:

```
const numbers = [10, 20, 30, 40, 50];

for (let i = 0; i < numbers.length; i++) {
    console.log(numbers[i]);
}
```

The array elements are stored in nearby memory locations in a typical contiguous array representation.

When the CPU accesses `numbers[0]`, nearby elements are likely to be needed soon.

The cache often fetches a block of nearby memory rather than only one individual value.

This is called a cache line.

A cache line is a fixed-size block of data transferred between memory and cache. A common cache-line size is 64 bytes, though this depends on the architecture.

### **Temporal vs spatial locality**

| Temporal locality                   | Spatial locality                    |
| ----------------------------------- | ----------------------------------- |
| Reuse the same location             | Access nearby locations             |
| Example: repeated access to `total` | Example: sequential array traversal |

## **Cache hit ratio**

The cache hit ratio measures how often requested data is found in cache.

Formula:

Hit Ratio=Cache Hits/Total Accesses

Suppose the CPU makes 1,000 memory accesses.

- Cache hits = 900
- Cache misses = 100

Hit Ratio =900/1000 =0.9

=90% 

The cache hit ratio is 90%.

The miss ratio is:

Miss Ratio =1- Hit Ratio

=1-0.9=0.1=10%

A higher hit ratio generally means fewer expensive accesses to lower memory levels.

## **Average Memory Access Time (AMAT)**

This is a common Computer Organization and Architecture interview topic.

AMAT estimates the average time required to access memory.

For a simple one-level cache:

- AMAT = Hit Time + (Miss Rate * Miss Penalty)

Where:

- Hit time: Time needed to check the cache and return data on a hit.
- Miss rate: Probability that the requested data is absent.
- Miss penalty: Additional time needed to obtain data after a miss.

### **Worked example**

Suppose:

- Cache hit time = 2 ns
- Cache hit ratio = 90%
- Miss penalty = 50 ns

First, calculate the miss rate:

Miss Rate=1-0.90=0.10

Now calculate AMAT:

AMAT=2+(0.10 * 50)

AMAT=2+5

Answer: 7 ns

The average memory access time is 7 nanoseconds.

### **Another example**

Suppose:

- Hit time = 4 ns
- Hit ratio = 95%
- Miss penalty = 100 ns

Miss rate:

1-0.95=0.05

AMAT:

4+(0.05 * 100)=4+5

Answer: 9 ns

Notice how a 95% hit ratio still produces an average of 9 ns because cache misses are expensive.

## **Multi-level cache AMAT**

Now consider a CPU with L1 and L2 caches.

Suppose:

- L1 hit time = 1 ns
- L1 miss rate = 10%
- L2 hit time = 5 ns
- L2 local miss rate = 20%
- RAM access time = 100 ns

First, calculate the average access time after an L1 miss.

5+(0.20 * 100)=25 ns

Then calculate the total AMAT:

AMAT=1+(0.10 * 25)

 =1+2.5

Answer: 3.5 ns

The CPU spends an average of 3.5 ns per memory access under these assumptions.

Important: The L2 miss rate here is the local miss rate, measured among accesses that reach L2. Do not confuse it with the global miss rate.

## **RAM vs ROM**

You should also know the difference between RAM and ROM.

| RAM                             | ROM                                                                         |
| ------------------------------- | --------------------------------------------------------------------------- |
| Random Access Memory            | Read-Only Memory                                                            |
| Usually volatile                | Non-volatile                                                                |
| Stores active programs and data | Stores firmware or persistent instructions                                  |
| Commonly read and written       | Often read, with writing restricted or performed through special procedures |

Modern firmware storage often uses flash memory, which is rewritable. So the term ROM does not always mean physically impossible to modify.

## **Memory hierarchy and virtual memory**

Your computer might have 8 GB of RAM, but your running programs may collectively need more physical memory.

The operating system manages virtual memory.

- Each process gets its own virtual address space.
- The Memory Management Unit (MMU) translates virtual addresses into physical addresses using page tables and TLB caching.
- Pages not currently in RAM may reside in secondary storage through a backing store.
- Accessing a page that is not resident in RAM triggers a page fault.

You studied paging and page faults in Operating Systems.

Keep these concepts separate:

- CPU cache reduces the time needed to access main memory.
- Virtual memory provides each process with a managed virtual address space and supports memory protection and isolation.

They solve different problems.

## **Interview questions with answers**

### **Why do computers use a memory hierarchy?**

Because no single memory type offers maximum speed, capacity, and low cost at the same time.

Registers and caches provide fast access to frequently used data. RAM stores active programs. SSDs and HDDs provide larger, persistent storage.

### **Why is cache faster than RAM?**

Cache typically uses SRAM, which is faster than DRAM. Cache also sits close to the CPU and uses hardware designed for rapid access.

### **What is a cache hit?**

A cache hit occurs when the CPU finds the requested data in the cache.

### **What is a cache miss?**

A cache miss occurs when the requested data is absent from the checked cache level. The CPU must obtain it from a lower memory level.

### **Why is L1 faster than L3?**

L1 is smaller and closer to the CPU execution units. L3 is larger and often shared among multiple CPU cores, so accessing it generally takes longer.

### **What is temporal locality?**

The tendency to access the same memory location repeatedly within a short period.

Example: repeatedly accessing a loop counter.

### **What is spatial locality?**

The tendency to access memory locations near a recently accessed location.

Example: traversing an array sequentially.

### **Why does DRAM need refreshing?**

DRAM stores bits using capacitors that gradually lose their charge. Refresh operations restore the stored charge.

### **What happens when the cache hit ratio increases?**

The CPU generally needs fewer accesses to slower memory levels. Average memory access time usually decreases.

### **Is cache memory volatile?**

Yes. Cache is typically built using SRAM, which loses its stored contents when power is removed.

### **Is cache the same as virtual memory?**

No. Cache reduces memory access latency. Virtual memory provides virtual address spaces, protection, and memory management.

## **Quick revision**

| Concept           | Remember                            |
| ----------------- | ----------------------------------- |
| Registers         | Inside CPU, fastest                 |
| L1                | Smallest and fastest cache          |
| L2                | Larger than L1                      |
| L3                | Larger, often shared                |
| RAM               | Main memory, usually DRAM           |
| SRAM              | Commonly used for cache             |
| DRAM              | Commonly used for RAM               |
| Temporal locality | Reuse the same location             |
| Spatial locality  | Access nearby locations             |
| Cache hit         | Data found in cache                 |
| Cache miss        | Data absent from that cache         |
| Hit ratio         | Hits / Total accesses               |
| AMAT              | Hit time + Miss rate × Miss penalty |

## **Practice calculations with answers**

**Problem A**

A cache has 800 hits out of 1,000 accesses. Find the hit ratio and miss ratio.

Answer:

Hit Ratio=800/1000=80%

Miss Ratio=20% 

**Problem B**

Hit time is 3 ns. Miss rate is 5%. Miss penalty is 40 ns. Find AMAT.

Answer:

AMAT=3+(0.05 * 40)

=3+2=5 ns

**Problem C**

L1 hit time is 1 ns. L1 miss rate is 20%. The average time after an L1 miss, including L2 and any RAM access, is 15 ns. Find AMAT.

Answer:

AMAT=1+(0.20 * 15)
=4 ns

# **Cache Organization and Mapping**

In the previous lesson, you learned what cache memory does and how cache hits and misses affect performance.

Now let's understand how a CPU decides where to place data inside a cache.

This is called **cache mapping**.

## **Why does cache mapping matter?**

Suppose:

- Main memory contains 1,000 blocks.
- Cache can store only 100 blocks.

The cache cannot hold all the blocks from RAM at once.

When the CPU needs a memory block, the system must decide:

1. Where should the block go in cache?
2. How will the CPU find it later?
3. What happens if another block needs the same cache location?

Cache mapping answers these questions.

There are three main mapping techniques:

- Direct-mapped cache
- Fully associative cache
- Set-associative cache

## **Direct-mapped cache**

In direct mapping, each memory block has exactly one possible location in the cache.

The mapping formula is:

Cache Line = Memory Block Number mod Number of Cache Lines

Let's work through an example.

Suppose:

- Cache contains 4 lines.
- Main memory has several blocks.
- Each memory block maps to one cache line.

| Memory block | Calculation | Cache line |
| ------------ | ----------- | ---------- |
| 0            | 0 % 4       | 0          |
| 1            | 1 % 4       | 1          |
| 2            | 2 % 4       | 2          |
| 3            | 3 % 4       | 3          |
| 4            | 4 % 4       | 0          |
| 5            | 5 % 4       | 1          |
| 6            | 6 % 4       | 2          |
| 7            | 7 % 4       | 3          |
| 8            | 8 % 4       | 0          |

Notice the pattern.

**Cache lines**

**Line 0**

# **0, 4, 8**

Possible memory blocks

**Line 1**

# **1, 5, 9**

Possible memory blocks

**Line 2**

# **2, 6, 10**

Possible memory blocks

**Line 3**

# **3, 7, 11**

Possible memory blocks

Memory blocks 0, 4, and 8 all compete for cache line 0.

If block 0 is stored there and the CPU later accesses block 4, block 4 replaces block 0.

This can produce frequent cache misses.

### **Direct-mapped example**

Assume the CPU accesses these memory blocks:

```
0 → 4 → 0 → 4
```

Initially, the cache is empty.

| Access | Cache line | Result                |
| ------ | ---------- | --------------------- |
| 0      | 0          | Miss, load block 0    |
| 4      | 0          | Miss, replace block 0 |
| 0      | 0          | Miss, replace block 4 |
| 4      | 0          | Miss, replace block 0 |

All four accesses are misses.

This problem is called a conflict miss. Two or more frequently accessed blocks compete for the same cache location.

**Advantages**

- Simple hardware.
- Fast lookup.
- Low implementation cost.

**Disadvantages**

- Frequent conflict misses.
- A block has only one possible location.

## **Fully associative cache**

Fully associative mapping gives a memory block freedom to occupy any cache line.

Suppose the cache has four lines.

Memory block 0 can occupy line 0, 1, 2, or 3.

Memory block 4 can also occupy any of those lines.

**Fully associative cache**

**Cache line 0**

Any memory block

**Cache line 1**

Any memory block

**Cache line 2**

Any memory block

**Cache line 3**

Any memory block

Every memory block can be placed in any available line.

Let's repeat the previous sequence:

```
0 → 4 → 0 → 4
```

Assume block 0 goes into line 0 and block 4 goes into line 1.

| Access | Cache status           | Result |
| ------ | ---------------------- | ------ |
| 0      | Block 0 already stored | Hit    |
| 4      | Block 4 not stored     | Miss   |
| 0      | Block 0 still stored   | Hit    |
| 4      | Block 4 still stored   | Hit    |

There are three hits and one miss.

**Advantages**

- Fewer conflict misses.
- Flexible placement.
- Blocks do not compete for one predetermined line.

**Disadvantages**

- More complex hardware.
- The cache must compare the requested tag against tags from all cache lines.
- Higher implementation cost.

## **Set-associative cache**

Set-associative mapping combines direct mapping and fully associative mapping.

The cache is divided into sets.

Each set contains multiple cache lines, called ways.

For example, a 2-way set-associative cache has two lines in each set.

Suppose:

- Total cache lines = 8.
- Number of ways = 2.
- Number of sets = 4.

Sets=Cache Lines/Ways

=8/2=4 

Each set has two lines.

**2-way set-associative cache**

**Set 0**

Way 0

Way 1

**Set 1**

Way 0

Way 1

**Set 2**

Way 0

Way 1

**Set 3**

Way 0

Way 1

A memory block maps to one particular set, but it can occupy either way inside that set.

The mapping formula is:

\\[ Set\ Number=Memory\ Block\ Number\bmod Number\ of\ Sets \\]

For four sets:

| Memory block | Calculation | Set |
| ------------ | ----------- | --- |
| 0            | 0 % 4       | 0   |
| 1            | 1 % 4       | 1   |
| 2            | 2 % 4       | 2   |
| 3            | 3 % 4       | 3   |
| 4            | 4 % 4       | 0   |
| 5            | 5 % 4       | 1   |
| 6            | 6 % 4       | 2   |
| 7            | 7 % 4       | 3   |
| 8            | 8 % 4       | 0   |

Blocks 0, 4, and 8 all map to set 0.

But set 0 has two ways.

It can store two of those blocks simultaneously.

If a third block arrives and both ways are occupied, the cache must replace one of them.

Common replacement policies include:

- LRU: Least Recently Used.
- FIFO: First In, First Out.
- Random replacement.

Actual policies vary by processor and cache level.

**Advantages**

- Fewer conflict misses than direct mapping.
- Less complex than fully associative mapping.
- Good balance between speed, flexibility, and hardware cost.

**Disadvantages**

- More complex than direct mapping.
- Conflicts still occur when too many blocks map to the same set.

## **Compare the three mapping techniques**

| Feature         | Direct-mapped  | Fully associative | Set-associative                  |
| --------------- | -------------- | ----------------- | -------------------------------- |
| Placement       | One fixed line | Any line          | Any way within one set           |
| Complexity      | Low            | High              | Medium                           |
| Conflict misses | More likely    | Least restrictive | Reduced                          |
| Hardware cost   | Low            | High              | Medium                           |
| Lookup          | One tag        | Compare all tags  | Compare tags within selected set |

Remember this:

- Direct mapping: one possible line.
- Fully associative: any line.
- Set-associative: any line within one set.

## **Cache address breakdown**

Now let's understand how the CPU identifies a memory block inside the cache.

A memory address is divided into three fields:

- Tag
- Index
- Block offset

Consider a 32-bit address.

Assume:

- Cache size = 16 KB.
- Cache-line size = 64 bytes.
- Cache is direct-mapped.

### **Calculate the number of cache lines**

Cache Lines=Cache Size / Line Size

=(16 * 1024)/64 =256

There are 256 cache lines.

### **Calculate the offset bits**

Each cache line contains 64 bytes.

Offset Bits=log_2(64)=6

Six bits identify the byte inside the cache line.

### **Calculate the index bits**

There are 256 cache lines.

Index Bits=log_2(256)=8

Eight bits identify the cache line.

### **Calculate the tag bits**

Total address size = 32 bits.

Tag Bits=32-8-6

=18

**32-bit memory address**

**Tag**

# **18 bits**

**Index**

# **8 bits**

**Offset**

# **6 bits**

18 + 8 + 6 = 32 bits

What does each field do?

| Field  | Purpose                                 |
| ------ | --------------------------------------- |
| Tag    | Identifies which memory block is stored |
| Index  | Selects the cache line                  |
| Offset | Selects a byte inside the cache line    |

### **What happens during a cache lookup?**

Suppose the CPU requests a memory address.

1. The index selects a cache line.
2. The cache compares the requested tag with the stored tag.
3. If the tag matches and the valid bit is set, it is a hit.
4. The offset selects the required byte.
5. If the tag does not match, it is a miss.

The valid bit tells the cache whether a line contains meaningful data.

A cache line can also have a dirty bit, which we will discuss shortly.

## **Write policies**

So far, we focused on reading data.

What happens when the CPU modifies data?

Two common cache write policies are:

- Write-through
- Write-back

### **Write-through**

Whenever the CPU writes data into cache, the system also writes that data to the next memory level.

Example:

```
CPU writes X = 50

Cache: X = 50
RAM:   X = 50
```

Both copies get updated.

**Advantages**

- RAM stays up to date with the cache.
- Simpler consistency and recovery considerations.

**Disadvantages**

- More memory traffic.
- Writes can be slower.

A write buffer often helps reduce the CPU's waiting time.

### **Write-back**

The CPU updates the cache first.

RAM is updated later, when the modified cache line is evicted or explicitly written back.

Example:

```
Initially:
Cache: X = 10
RAM:   X = 10

CPU writes X = 50

After write:
Cache: X = 50
RAM:   X = 10
```

The cache line is marked as dirty because its value differs from the next memory level.

When the dirty line gets evicted, the updated value is written back.

**Advantages**

- Fewer writes to RAM.
- Less memory traffic.
- Often better write performance.

**Disadvantages**

- More complex control logic.
- RAM might temporarily contain an older value.
- Evicting a dirty line requires a write-back.

### **Write-through vs write-back**

| Feature        | Write-through                        | Write-back  |
| -------------- | ------------------------------------ | ----------- |
| Cache updated  | Immediately                          | Immediately |
| RAM updated    | On each write                        | Later       |
| Dirty bit      | Usually unnecessary for this purpose | Required    |
| Memory traffic | Higher                               | Lower       |
| Complexity     | Lower                                | Higher      |

## **Write-allocate vs no-write-allocate**

These policies decide what happens when the CPU writes to a memory block that is not currently in cache.

### **Write-allocate**

On a write miss:

1. Bring the memory block into cache.
2. Update the cache line.
3. Follow the selected write policy.

### **No-write-allocate**

On a write miss:

1. Write the data to the next memory level.
2. Do not load the missed block into cache.

A common combination is:

| Write policy  | Common allocation choice |
| ------------- | ------------------------ |
| Write-back    | Write-allocate           |
| Write-through | No-write-allocate        |

These are common combinations, not mandatory rules.

## **Fully worked interview problems**

### **Problem: Direct-mapped cache**

A cache contains 8 lines. Find the cache line for memory block 29.

Formula:

Line=29 mod 8

=5

Answer: Memory block 29 maps to cache line 5.

### **Problem: Set-associative cache**

A cache has 16 lines and is 4-way set-associative. Find the number of sets.

Sets=16/4

=4

Now find the set for memory block 22.

Set=22 mod 4

= 2

Answer: Block 22 maps to set 2 and can occupy any of its four ways.

### **Problem: Address breakdown**

A direct-mapped cache has:

- Address size = 32 bits.
- Cache size = 32 KB.
- Cache-line size = 128 bytes.

Find the tag, index, and offset bits.

Cache lines:

(32 * 1024)/128 =256

Index bits:

log_2(256)=8

Offset bits:

log_2(128)=7 

Tag bits:

32-8-7=17

Answer:

- Tag = 17 bits.
- Index = 8 bits.
- Offset = 7 bits.

### **Problem: Write policy**

A CPU uses write-back cache. It changes a value from 100 to 200.

What happens immediately to RAM?

Answer: RAM might still contain 100. The cache contains 200 and marks the cache line dirty. The updated value reaches RAM when the dirty line is written back.

## **Interview questions**

**Why does fully associative mapping reduce conflict misses?**

Because any memory block can occupy any cache line. Blocks do not compete for one predetermined location.

**Why don't all caches use fully associative mapping?**

Searching all cache tags requires more hardware and complexity. It becomes expensive as the cache grows.

**What is a cache conflict miss?**

A conflict miss happens when multiple memory blocks map to the same cache line or set and compete for limited space.

**What is a dirty bit?**

A dirty bit indicates that a cache line has been modified and its contents have not yet been written to the next memory level.

**What is the difference between a tag and an index?**

The index selects a cache line or set. The tag identifies which memory block currently occupies that location.

**What is the purpose of the block offset?**

It identifies the required byte within a cache line.

**Which cache mapping provides the simplest hardware?**

Direct mapping.

**Which cache mapping offers the most flexible placement?**

Fully associative mapping.

**Can set-associative cache still have conflict misses?**

Yes. If more blocks map to the same set than the set has ways, some blocks must be evicted.

## **Revision summary**

| Topic             | Key point                               |
| ----------------- | --------------------------------------- |
| Direct mapping    | One fixed cache line                    |
| Fully associative | Any cache line                          |
| Set-associative   | Any way within one set                  |
| Tag               | Identifies memory block                 |
| Index             | Selects line or set                     |
| Offset            | Selects byte within line                |
| Write-through     | Update next memory level on every write |
| Write-back        | Update next memory level later          |
| Write-allocate    | Load block into cache on write miss     |
| No-write-allocate | Do not load block on write miss         |
| Dirty bit         | Marks modified cache data               |

# **CPU Pipelining and Performance**

Your CPU executes machine instructions. Each instruction requires several internal steps.

For example, the CPU might need to:

1. Fetch an instruction from memory.
2. Decode the instruction.
3. Read the required registers.
4. Execute the operation.
5. Access memory if needed.
6. Write the result back.

If the CPU completes every instruction before starting the next one, execution takes longer.

Pipelining improves CPU performance by overlapping the execution of multiple instructions.

Let's understand this from the beginning.

## **What is instruction pipelining?**

Think about a factory producing products.

Each product passes through five workstations:

- Station 1: Prepare materials.
- Station 2: Assemble.
- Station 3: Test.
- Station 4: Package.
- Station 5: Dispatch.

Without a pipeline, one product must finish all five steps before the next product starts.

With a pipeline, different products occupy different workstations simultaneously.

The CPU uses a similar approach.

## **CPU instruction pipeline**

A common simplified five-stage pipeline has these stages:

| Stage | Full form          | Responsibility                             |
| ----- | ------------------ | ------------------------------------------ |
| IF    | Instruction Fetch  | Fetch instruction from memory              |
| ID    | Instruction Decode | Decode instruction and read registers      |
| EX    | Execute            | Perform ALU operation or calculate address |
| MEM   | Memory Access      | Read or write data memory if needed        |
| WB    | Write Back         | Write result into a register               |

These are simplified textbook stages. Modern processors often use more stages and more complex execution units.

### **Understand each stage**

**Instruction Fetch (IF)**

The CPU fetches the next instruction using the Program Counter (PC).

**Instruction Decode (ID)**

The Control Unit identifies the instruction and determines which registers or operands it needs.

**Execute (EX)**

The ALU performs the operation.

Example:

```
ADD R1, R2, R3
```

The ALU calculates:

```
R1 = R2 + R3
```

**Memory Access (MEM)**

If the instruction is a load or store, the CPU accesses data memory.

For an arithmetic instruction, this stage might not need to access RAM.

**Write Back (WB)**

The CPU writes the result into the destination register.

## **How pipelining works**

Suppose we have three instructions:

```
I1: ADD R1, R2, R3
I2: SUB R4, R5, R6
I3: AND R7, R8, R9
```

Assume every stage takes one clock cycle.

Without pipelining, the CPU completes all five stages of one instruction before starting the next.

**Without pipelining**

One instruction completes before the next begins.

| Instruction | Cycles |
| ----------- | ------ |
| I1          | 1–5    |
| I2          | 6–10   |
| I3          | 11–15  |

# **15 cycles**

With pipelining, the CPU overlaps instructions.

**With pipelining**

Different instructions execute in different stages simultaneously.

| Cycle | 1  | 2  | 3  | 4   | 5   | 6   | 7  |
| ----- | -- | -- | -- | --- | --- | --- | -- |
| I1    | IF | ID | EX | MEM | WB  |     |    |
| I2    |    | IF | ID | EX  | MEM | WB  |    |
| I3    |    |    | IF | ID  | EX  | MEM | WB |

# **7 cycles**

Without pipelining: 15 cycles.

With pipelining: 7 cycles.

The pipeline improves the time required to complete all three instructions.

Notice something important:

The CPU still needs five stages to complete one instruction. Pipelining does not necessarily make an individual instruction finish faster. It improves overall throughput.

## **Latency vs throughput**

These two terms are important in interviews.

**Latency**

The time required to complete one instruction.

In our example:

Latency=5 cycles

**Throughput**

The number of instructions completed per unit of time.

In our ideal pipeline, after the pipeline fills, one instruction completes every cycle.

Throughput=1 instruction/cycle

| Latency                                 | Throughput                     |
| --------------------------------------- | ------------------------------ |
| Time for one operation to finish        | Rate of completed operations   |
| Measured per operation                  | Measured over time             |
| Pipeline does not necessarily reduce it | Pipeline generally improves it |

### **Important example**

Suppose a pipeline has five stages, each taking 2 ns.

Latency:

 5 * 2=10 ns

Once the pipeline fills, one instruction completes every 2 ns.

Throughput:

1/2 ns=0.5 billion instructions/second

The instruction still takes 10 ns to pass through the pipeline, but the CPU completes another instruction every 2 ns under ideal conditions.

## **Pipeline performance calculation**

For a pipeline with k stages and n instructions:

Without pipelining, assuming equal stage durations:

T_non-pipeline=n*k* t

With ideal pipelining:

T_pipeline=(k+n-1) * t

Where:

- k = number of stages.
- n = number of instructions.
- t = time per stage.

### **Worked example**

A CPU has:

- 5 pipeline stages.
- 10 instructions.
- 2 ns per stage.

Without pipelining:

T=10 * 5 * 2

=100 ns

With ideal pipelining:

T=(5+10-1)* 2

=14 * 2

=28 ns

Speedup:

Speedup=T_non-pipeline/T_pipeline

=100/28

=3.57

The pipelined CPU is approximately 3.57 times faster for this workload under these assumptions.

It does not achieve the theoretical maximum speedup of 5 because the pipeline needs time to fill and drain.

## **Pipeline hazards**

In real CPUs, pipelining does not always work perfectly.

Sometimes an instruction cannot proceed to the next stage because of a dependency or resource conflict.

These problems are called pipeline hazards.

There are three main types:

- Structural hazards.
- Data hazards.
- Control hazards.

## **Structural hazards**

A structural hazard occurs when two instructions need the same hardware resource at the same time, but the resource cannot serve both simultaneously.

Example:

Suppose the CPU uses one shared memory for instructions and data.

At the same time:

- Instruction 1 needs to fetch an instruction.
- Instruction 2 needs to read data from memory.

Both need the same memory resource.

The CPU must delay one operation.

This delay is called a stall.

**How can the CPU reduce structural hazards?**

- Use separate instruction and data caches.
- Add more hardware resources.
- Schedule instructions to avoid resource conflicts.

For example, Harvard-style organization separates instruction and data memory paths.

## **Data hazards**

A data hazard occurs when an instruction depends on the result of an earlier instruction that has not completed.

Consider:

```
I1: ADD R1, R2, R3
I2: SUB R4, R1, R5
```

Instruction 1 calculates:

```
R1 = R2 + R3
```

Instruction 2 needs the updated value of R1.

But suppose instruction 2 reaches its execution stage before instruction 1 writes R1 back.

Instruction 2 might read an old value.

This creates a data dependency.

### **Types of data hazards**

There are three commonly discussed types.

**RAW: Read After Write**

A later instruction reads a value before an earlier instruction writes it.

Example:

```
I1: R1 = R2 + R3
I2: R4 = R1 + R5
```

I2 needs the result produced by I1.

This is the most common true data dependency in simple in-order pipelines.

**WAR: Write After Read**

A later instruction writes a register before an earlier instruction has read its old value.

Example:

```
I1: R4 = R1 + R2
I2: R1 = R5 + R6
```

I1 must read the old R1 before I2 overwrites it.

WAR hazards are mainly relevant to more complex or out-of-order execution pipelines.

**WAW: Write After Write**

Two instructions write to the same destination. Their writes must happen in the correct logical order.

Example:

```
I1: R1 = R2 + R3
I2: R1 = R4 + R5
```

The final value of R1 must reflect I2.

WAW hazards can arise in out-of-order or variable-latency execution.

### **How does the CPU handle data hazards?**

Two important techniques are forwarding and stalling.

**Forwarding (bypassing)**

The CPU sends a result directly from one pipeline stage to another without waiting for it to be written into the register file.

Example:

```
I1: ADD R1, R2, R3
I2: SUB R4, R1, R5
```

The result produced by I1 is forwarded to I2.

**Forwarding concept**

**Instruction 1**\
ADD R1, R2, R3

Produces the new R1 value

**Forwarding path**

Sends the result directly

**Instruction 2**\
SUB R4, R1, R5

Uses the forwarded R1 value

Forwarding reduces stalls, but it cannot eliminate every data hazard.

**Stalling**

If the required data is not ready, the CPU pauses an instruction.

The pipeline inserts a bubble, which is an empty pipeline slot.

Example:

```
I1: LOAD R1, [R2]
I2: ADD R3, R1, R4
```

The LOAD instruction must retrieve data from memory.

The next instruction needs that data.

Depending on the pipeline, forwarding might not provide the result early enough. The CPU inserts a stall.

This is called a load-use hazard.

## **Control hazards**

A control hazard occurs when the CPU encounters a branch or jump instruction.

Example:

```
if (x > 10) {
    // execute block A
} else {
    // execute block B
}
```

The CPU does not know which instruction should execute next until the branch condition is resolved.

But the pipeline might already have fetched subsequent instructions.

What happens if the CPU fetches instructions from the wrong branch?

It must discard those incorrect instructions and fetch from the correct path.

This is called a pipeline flush.

### **Branch prediction**

Modern processors use branch prediction to guess which direction a branch will take.

For example:

```
if (x > 10)
```

The CPU predicts:

```
Branch taken
```

It starts fetching and executing instructions from the predicted path.

If the prediction is correct, the pipeline continues efficiently.

If the prediction is wrong, the CPU discards incorrect speculative work and restarts from the correct path.

Common prediction approaches include:

- Static prediction: Uses a fixed rule.
- Dynamic prediction: Uses information from previous branch behavior.
- Two-bit saturating counter: A common conceptual mechanism for tracking whether a branch is usually taken or not taken.

Branch prediction improves performance, especially in code with frequent conditional branches.

## **Pipeline hazards summary**

| Hazard     | Cause                      | Common solution                |
| ---------- | -------------------------- | ------------------------------ |
| Structural | Hardware resource conflict | Add or separate resources      |
| Data       | Instruction dependency     | Forwarding or stalls           |
| Control    | Branch or jump uncertainty | Branch prediction and flushing |

Remember:

- Structural: Hardware conflict.
- Data: Value dependency.
- Control: Uncertain next instruction.

## **RISC vs CISC**

These are two broad instruction-set design approaches.

**RISC: Reduced Instruction Set Computer**

RISC designs traditionally use simpler, more regular instructions.

Examples include ARM and RISC-V.

Characteristics:

- Generally simpler instruction formats.
- Often load/store architecture.
- Many instructions are designed for efficient pipelining.
- Compilers perform more instruction scheduling and register allocation work.

**CISC: Complex Instruction Set Computer**

CISC designs provide a richer instruction set, including more complex instruction forms.

The x86 architecture is a major example.

Characteristics:

- Many instruction formats and addressing modes.
- Some instructions perform complex operations.
- Instructions can have variable lengths.
- Modern x86 CPUs often translate instructions into simpler internal micro-operations.

| Feature            | RISC                     | CISC                       |
| ------------------ | ------------------------ | -------------------------- |
| Instruction design | Traditionally simpler    | Traditionally more complex |
| Instruction length | Often fixed or regular   | Often variable             |
| Addressing modes   | Generally fewer          | Generally more             |
| Pipeline design    | Often easier to organize | More complex decoding      |
| Examples           | ARM, RISC-V              | x86-64                     |

Important: Modern processors blur many traditional differences. Both RISC and CISC processors use sophisticated pipelines and performance techniques.

## **CPU performance calculations**

Now let's cover three important formulas.

### **CPU execution time**

A common CPU performance formula is:

CPU Time=Instruction Count * CPI * Clock Cycle Time

Where:

- Instruction Count = Number of instructions executed.
- CPI = Average cycles per instruction.
- Clock Cycle Time = Duration of one CPU cycle.

Since:

Clock Cycle Time= 1/(Clock Rate)

We also get:

CPU Time=(Instruction Count times CPI)/(Clock Rate)

### **Worked example**

Suppose:

- Instruction count = 1,000,000.
- Average CPI = 2.
- Clock rate = 2 GHz.

First, convert the clock rate:

2 GHz=2 * 10^9 cycles/second

Now:

CPU Time=(1,000,000 * 2}/(2 * 10^9)

= (2 * 10^6)/(2 * 10^9)

=0.001 seconds

The execution time is 1 millisecond.

### **Compare two CPUs**

Suppose both CPUs execute 10 million instructions.

| Feature    | CPU A | CPU B |
| ---------- | ----- | ----- |
| Clock rate | 2 GHz | 3 GHz |
| CPI        | 1     | 2     |

CPU A:

T_A= (10^7 * 1)/(2 * 10^9)

=0.005 seconds

CPU B:

T_B= (10^7 * 2)/(3 * 10^9)

~= 0.00667 seconds

CPU A finishes faster despite having a lower clock rate.

This is why clock speed alone does not determine CPU performance.

### **Clock cycles per instruction**

CPI means the average number of clock cycles needed to execute one instruction.

For example:

- Instruction 1 takes 1 cycle.
- Instruction 2 takes 3 cycles.
- Instruction 3 takes 2 cycles.

Average CPI:

CPI=(1+3+2)/3

= 2

Real processors execute different instruction types with different costs. CPI is an average over the workload.

## **Amdahl's Law**

Amdahl's Law explains the limits of performance improvement when only part of a program gets optimized.

Suppose a program takes 100 seconds.

- 80% of the execution time is spent on a part you can optimize.
- 20% cannot be improved.
- You make the optimizable part 4 times faster.

What is the total speedup?

Amdahl's Law:

Speedup= (1/1-P)+(P/S)

Where:

- P = Fraction of the program improved.
- S = Speedup of the improved part.

Substitute:

Speedup=1/((1-0.8)+(0.8/4))

=1/(0.2+0.2)

=1/0.4

 =2.5

The entire program becomes 2.5 times faster.

Original time = 100 seconds.

New time:

100/2.5= 40 seconds

Even though one part became four times faster, the whole program improved only 2.5 times.

Why?

Because the remaining 20% still takes the same amount of time.

This principle is useful when optimizing software and designing multi-core systems.

## **Interview questions with answers**

**What is pipelining?**

Pipelining overlaps the execution stages of multiple instructions to improve instruction throughput.

**Does pipelining reduce the latency of an individual instruction?**

Not necessarily. It primarily improves throughput. An instruction still passes through the required stages.

**What is a pipeline bubble?**

A bubble is an empty pipeline slot inserted when an instruction cannot proceed. It often results from a stall.

**What is a data hazard?**

A data hazard occurs when an instruction depends on a value that another instruction has not yet produced or committed.

**What is forwarding?**

Forwarding sends a result directly between pipeline stages instead of waiting for the result to be written into a register.

**What is a control hazard?**

A control hazard occurs when a branch or jump makes the next instruction address uncertain.

**Why does branch prediction help?**

It allows the CPU to continue fetching and executing instructions along a predicted path instead of waiting for the branch result.

**What is CPI?**

CPI is the average number of clock cycles required per instruction.

**Does a higher clock rate always mean a faster CPU?**

No. Instruction count, CPI, architecture, memory delays, and other factors also affect execution time.

**What does Amdahl's Law tell us?**

It shows the maximum overall speedup possible when only part of a program is improved.

## **Practice calculations with answers**

**Problem A: Pipeline execution time**

A CPU has 6 stages and executes 20 instructions. Each stage takes 1 ns.

Find ideal pipeline execution time.

T=(k+n-1) * t

=(6+20-1) * 1

=25 ns

**Problem B: CPU execution time**

A CPU executes 5 million instructions with CPI 2.5 at 2.5 GHz.

T= (5 * 10^6 * 2.5)/(2.5 * 10^9)

=0.005 seconds

Answer: 5 milliseconds.

**Problem C: Amdahl's Law**

A program has 60% of its execution time improved by a factor of 3.

Speedup=1/((1-0.6)+(0.6/3))

=1/(0.4+0.2)

=1.67

Answer: Approximately 1.67 times faster.

## **Final revision**

| Concept           | Remember                             |
| ----------------- | ------------------------------------ |
| Pipelining        | Overlaps instruction execution       |
| IF                | Instruction fetch                    |
| ID                | Instruction decode                   |
| EX                | Execute                              |
| MEM               | Memory access                        |
| WB                | Write back                           |
| Latency           | Time for one instruction             |
| Throughput        | Completed instructions per unit time |
| Structural hazard | Resource conflict                    |
| Data hazard       | Data dependency                      |
| Control hazard    | Branch uncertainty                   |
| Forwarding        | Direct result transfer               |
| Stall             | Pause pipeline progress              |
| Branch prediction | Predict branch direction             |
| RISC              | Simpler, regular instruction design  |
| CISC              | Richer, more complex instruction set |
| CPI               | Average cycles per instruction       |
| Amdahl's Law      | Limits total speedup                 |

# **I/O Systems and Parallel Processing**

Your CPU does not work alone.

It communicates with devices such as:

- Keyboard
- Mouse
- Monitor
- SSD
- Network adapter
- Printer
- USB devices

These devices are called input/output (I/O) devices.

The CPU also works with multiple processing units to execute tasks faster. This is called parallel processing.

Let's understand both topics.

## **What is an I/O system?**

I/O stands for Input/Output.

- Input: Data enters the computer.
- Output: Data leaves the computer.

Examples:

| Device          | Type                  |
| --------------- | --------------------- |
| Keyboard        | Input                 |
| Mouse           | Input                 |
| Microphone      | Input                 |
| Monitor         | Output                |
| Printer         | Output                |
| Speaker         | Output                |
| SSD             | Both input and output |
| Network adapter | Both input and output |

The CPU needs a way to communicate with these devices.

Three important I/O techniques are:

- Polling
- Interrupts
- Direct Memory Access (DMA)

## **Polling**

Polling means the CPU repeatedly checks whether an I/O device needs attention or has completed an operation.

Imagine you are downloading data from a device.

The CPU repeatedly asks:

```
Is the device ready?
Is the device ready?
Is the device ready?
```

When the device becomes ready, the CPU processes the data.

### **Example**

Suppose a CPU checks a device every 1 millisecond.

```
Time 0 ms: Device not ready
Time 1 ms: Device not ready
Time 2 ms: Device not ready
Time 3 ms: Device ready
```

The CPU detects the device's readiness at 3 ms.

### **Advantages**

- Simple to implement.
- Predictable checking intervals.
- Useful for simple or fast devices in some systems.

### **Disadvantages**

- Wastes CPU time when the device is not ready.
- Frequent checks create unnecessary work.
- CPU attention is needed even when nothing has happened.

## **Interrupts**

An interrupt is a signal that tells the CPU that an event needs attention.

Instead of continuously checking a device, the CPU performs other work.

When the device needs attention, it sends an interrupt.

### **Example: Keyboard input**

Suppose you are typing.

1. The CPU is executing another program.
2. You press the letter A.
3. The keyboard controller generates an interrupt.
4. The CPU temporarily pauses its current execution at a suitable point.
5. The CPU runs the appropriate interrupt handler.
6. The CPU returns to the interrupted work.

**Interrupt flow**

**CPU executes a program**

**Device generates interrupt**

Example: Keyboard key pressed

**CPU saves execution context**

**Interrupt handler executes**

**CPU resumes previous work**

### **What is an interrupt handler?**

An interrupt handler is a special routine that handles an interrupt.

For example:

- Keyboard interrupt handler processes keyboard input.
- Network interrupt handler processes a network event.
- Timer interrupt handler handles timer events.

### **What happens during interrupt handling?**

The simplified process is:

- CPU receives an interrupt.
- CPU identifies the interrupt source.
- CPU saves the necessary execution state.
- CPU transfers control to the appropriate handler.
- Handler processes the event.
- CPU restores the state and resumes execution.

The exact process depends on the processor architecture and operating system.

### **Types of interrupts**

**Hardware interrupts**

Generated by hardware devices.

Examples:

- Keyboard
- Mouse
- Network card
- Timer

**Software-generated interrupts**

Generated through software mechanisms, such as instructions that request a processor service.

**Exceptions**

Generated by the CPU when it detects conditions during instruction execution.

Examples:

- Division by zero.
- Invalid instruction.
- Page fault.

An exception is not exactly the same as an external hardware interrupt, although both use the processor's event-handling mechanisms.

### **Polling vs interrupts**

| Feature           | Polling                          | Interrupts           |
| ----------------- | -------------------------------- | -------------------- |
| CPU checks device | Repeatedly                       | Device signals CPU   |
| CPU usage         | Can waste time                   | Often more efficient |
| Implementation    | Simple                           | More complex         |
| Suitable for      | Frequent checks, simple hardware | Asynchronous events  |

## **Direct Memory Access (DMA)**

Now consider a large data transfer.

Suppose you download a 500 MB file to your computer.

Should the CPU manually copy every byte from the network device into RAM?

That would waste a lot of CPU time.

DMA solves this problem.

DMA stands for Direct Memory Access.

It allows a DMA-capable device or DMA controller to transfer data directly between the device and main memory, with limited CPU involvement.

### **How DMA works**

Suppose an SSD needs to transfer data into RAM.

1. CPU prepares the transfer.
2. CPU provides the source, destination, and transfer size.
3. DMA controller manages the data transfer.
4. Data moves between the device and RAM without the CPU copying every byte.
5. DMA controller signals completion, often through an interrupt.
6. CPU handles the completion event.

**DMA transfer**

**SSD / Device**

**RAM**

**DMA controller**

Coordinates the data transfer

CPU configures the transfer and handles completion. It does not need to copy every byte itself.

### **Why is DMA useful?**

Without DMA:

```
Device → CPU → RAM
```

The CPU participates in moving each piece of data.

With DMA:

```
Device → RAM
```

The DMA mechanism handles the transfer.

The CPU remains available for other work.

### **Does DMA completely avoid the CPU?**

No.

The CPU usually:

- Configures the transfer.
- Sets up buffers and permissions.
- Handles completion notifications.
- Handles errors when needed.

DMA reduces CPU involvement. It does not eliminate it.

### **DMA and interrupts**

DMA and interrupts often work together.

- DMA transfers a block of data.
- The DMA controller signals completion through an interrupt.
- The CPU processes the completed transfer.

### **Polling vs interrupts vs DMA**

| Feature         | Polling                | Interrupts          | DMA                               |
| --------------- | ---------------------- | ------------------- | --------------------------------- |
| Main idea       | CPU checks device      | Device notifies CPU | Transfer handled by DMA mechanism |
| CPU involvement | Frequent checks        | Event handling      | Setup and completion handling     |
| Main purpose    | Detect readiness       | Notify events       | Efficient bulk data transfer      |
| Example         | Checking device status | Keyboard input      | Large disk or network transfers   |

These techniques are not mutually exclusive. A system can combine DMA, interrupts, and polling.

## **I/O buses**

A bus is a communication pathway used to transfer information between computer components.

You studied data, address, and control buses earlier. Let's connect those ideas to I/O.

### **Data bus**

Carries the actual data.

Example:

```
CPU sends data to a device.
```

### **Address bus**

Identifies the memory location or device register being accessed.

Example:

```
CPU selects a particular device register.
```

### **Control bus**

Carries control signals.

Examples:

- Read
- Write
- Interrupt request
- Timing and synchronization signals

### **Common interconnects**

| Interconnect       | Common use                                           |
| ------------------ | ---------------------------------------------------- |
| PCI Express (PCIe) | Graphics cards, NVMe SSDs, network cards             |
| USB                | Keyboards, mice, storage devices                     |
| SATA               | Storage devices                                      |
| I²C                | Communication between embedded components            |
| SPI                | High-speed communication between embedded components |

Modern computers use several interconnected buses and point-to-point links rather than one simple shared bus.

## **Memory-mapped I/O**

How does the CPU communicate with an I/O device?

One common technique is memory-mapped I/O.

In memory-mapped I/O, device registers are assigned addresses within the processor's address space.

The CPU accesses these registers using normal load and store instructions.

Example:

```
Device register address: 0x40000000

CPU writes a value to that address.
The device receives the command.
```

The address represents a device register, not ordinary RAM.

### **Example: Sending a command**

Imagine a device has a control register.

```
#define DEVICE_CONTROL (*(volatile unsigned int*)0x40000000)

DEVICE_CONTROL = 1;
```

This is a simplified embedded C example.

The CPU writes `1` to the device's control register.

The `volatile` qualifier tells the compiler that accesses to this object have externally observable effects and should not be optimized away as ordinary unused memory accesses.

Real systems also require correct memory attributes, access permissions, and device-specific ordering rules.

### **Memory-mapped I/O vs port-mapped I/O**

| Feature       | Memory-mapped I/O              | Port-mapped I/O                                           |
| ------------- | ------------------------------ | --------------------------------------------------------- |
| Address space | Shares memory address space    | Separate I/O address space                                |
| Access        | Normal load/store instructions | Special I/O instructions on architectures that support it |
| Example       | Common in ARM systems          | x86 IN/OUT instructions                                   |

# **Parallel Processing**

Now let's move to the second part.

## **What is parallel processing?**

Parallel processing means performing multiple computations at the same time using multiple processing resources.

Imagine you have four independent tasks:

```
Task A
Task B
Task C
Task D
```

With one processing core, the tasks might execute one after another.

With four available cores, the system might execute all four simultaneously, provided the tasks are independent and the operating system schedules them that way.

**Single-core execution**

Task A

Task B

Task C

Task D

**Four-core parallel execution**

**Core 1**

Task A

**Core 2**

Task B

**Core 3**

Task C

**Core 4**

Task D

Parallel processing is useful for:

- Video rendering.
- Scientific calculations.
- Image processing.
- Machine learning.
- Large data processing.
- Servers handling many requests.

## **Multi-core processors**

A multi-core processor contains multiple CPU cores within one processor package or chip.

Each core has its own execution resources.

For example, a four-core processor has four CPU cores.

Each core can execute instructions independently.

| Processor   | Number of cores |
| ----------- | --------------- |
| Single-core | 1               |
| Dual-core   | 2               |
| Quad-core   | 4               |
| Octa-core   | 8               |

Modern CPUs also include shared resources, such as some cache levels and memory controllers.

### **Single-core vs multi-core**

**Single-core**

One core executes instructions. It switches between tasks to share CPU time.

**Multi-core**

Multiple cores execute instructions simultaneously.

Important distinction:

- Concurrency: Multiple tasks make progress during overlapping periods.
- Parallelism: Multiple tasks execute at the same instant.

Concurrency does not always require multiple cores. Parallel execution requires multiple processing resources.

## **Threads and multi-core processors**

A process can contain multiple threads.

A thread is an execution path within a process.

For example, a browser might have work involving:

- JavaScript execution.
- Rendering.
- Network operations.
- Background tasks.

Different threads might run on different CPU cores.

The operating system schedules threads onto available cores.

However, having four threads does not guarantee that they will all run simultaneously. Scheduling, dependencies, available cores, and runtime constraints matter.

## **SIMD**

SIMD stands for Single Instruction, Multiple Data.

It is a form of data-level parallelism.

One instruction performs the same operation on multiple data elements.

Example:

Suppose you want to add two arrays:

```
A = [1, 2, 3, 4]
B = [10, 20, 30, 40]
```

Expected result:

```
C = [11, 22, 33, 44]
```

A normal scalar approach performs four additions:

```
1 + 10
2 + 20
3 + 30
4 + 40
```

SIMD processes multiple values using one vector instruction.

**SIMD example**

**Array A**

# **1 · 2 · 3 · 4**

**Array B**

# **10 · 20 · 30 · 40**

**One vector operation**

# **11 · 22 · 33 · 44**

SIMD is useful when the same operation applies to many values.

Examples:

- Image filters.
- Audio processing.
- Matrix calculations.
- Video encoding.
- Scientific computing.

Modern processors provide vector instruction sets such as:

- Intel/AMD SSE.
- AVX and AVX2.
- AVX-512 on supported processors.
- ARM NEON.
- ARM SVE.

The actual speedup depends on data layout, instruction support, memory bandwidth, and workload.

## **SIMD vs multi-core processing**

These concepts are related but different.

| Multi-core                             | SIMD                                                      |
| -------------------------------------- | --------------------------------------------------------- |
| Multiple CPU cores execute work        | One vector instruction operates on multiple data elements |
| Often supports different tasks         | Applies the same operation to multiple values             |
| Task-level or thread-level parallelism | Data-level parallelism                                    |
| Example: four independent threads      | Example: add four pairs of numbers                        |

A processor can use both techniques together.

## **Flynn's taxonomy**

Computer architecture often classifies processing systems into four categories.

| Type | Full form                           | Meaning                                                              |
| ---- | ----------------------------------- | -------------------------------------------------------------------- |
| SISD | Single Instruction, Single Data     | One instruction operates on one data stream                          |
| SIMD | Single Instruction, Multiple Data   | One instruction operates on multiple data elements                   |
| MISD | Multiple Instruction, Single Data   | Multiple instructions operate on one data stream                     |
| MIMD | Multiple Instruction, Multiple Data | Multiple processors execute different instructions on different data |

### **Examples**

**SISD**

A traditional single-core processor executing a sequential instruction stream.

**SIMD**

A vector processor performing the same addition on several values.

**MISD**

A rare architecture category. Some fault-tolerant systems are described using MISD-like concepts.

**MIMD**

A multi-core CPU running different threads independently.

## **Parallel processing challenges**

Adding more cores does not automatically make a program proportionally faster.

Several problems affect performance.

### **Race conditions**

A race condition occurs when multiple threads access shared data and the result depends on their execution order.

Example:

Two threads increment a shared variable.

Initially:

```
counter = 5
```

Both threads read 5.

- Thread A calculates 6.
- Thread B calculates 6.
- Thread A writes 6.
- Thread B writes 6.

Expected result:

```
counter = 7
```

Actual result:

```
counter = 6
```

One increment gets lost.

This is a lost-update race condition.

Synchronization techniques such as mutexes and atomic operations help prevent it.

You studied mutexes, semaphores, and race conditions in Operating Systems.

### **Synchronization overhead**

Threads sometimes need to wait for each other.

For example, one thread cannot continue until another thread finishes producing data.

This waiting reduces the benefit of parallelism.

### **Communication overhead**

Parallel tasks often need to exchange data.

Moving data between cores or machines takes time.

### **Load imbalance**

Suppose four cores receive these workloads:

| Core   | Workload   |
| ------ | ---------- |
| Core 1 | 10 seconds |
| Core 2 | 10 seconds |
| Core 3 | 10 seconds |
| Core 4 | 40 seconds |

The first three cores finish early and wait for the fourth.

The total execution time is still at least 40 seconds.

Good workload distribution improves parallel performance.

## **Parallel speedup calculation**

Suppose a program takes 100 seconds on one core.

After parallelization, it takes 30 seconds on four cores.

Speedup:

Speedup=Original Time/New Time

=100/30

=3.33

Efficiency:

Efficiency=Speedup/Number of Cores

=3.33/4

=0.8325

=83.25%

The four-core system achieves approximately 83.25% parallel efficiency.

Perfect efficiency would be 100%.

# **Interview questions with answers**

**What is polling?**

Polling is a technique where the CPU repeatedly checks a device's status to determine whether it needs attention.

**What is an interrupt?**

An interrupt is a signal that causes the CPU to handle an event by executing an appropriate handler.

**What is DMA?**

DMA allows a device or DMA controller to transfer data directly between an I/O device and memory, reducing CPU involvement.

**Why is DMA useful for large data transfers?**

It avoids making the CPU manually copy every piece of data, freeing CPU resources for other tasks.

**Do DMA transfers use interrupts?**

Often yes. A DMA controller commonly generates an interrupt when a transfer completes.

**What is memory-mapped I/O?**

It is a technique where device registers are assigned addresses in the memory address space and accessed using load/store operations.

**What is a multi-core processor?**

A processor containing multiple CPU cores capable of executing instructions independently.

**What is the difference between concurrency and parallelism?**

Concurrency means multiple tasks make progress over overlapping periods. Parallelism means multiple tasks execute simultaneously.

**What is SIMD?**

SIMD is a processing technique where one instruction performs the same operation on multiple data elements.

**What is the difference between SIMD and MIMD?**

SIMD uses one instruction across multiple data elements. MIMD allows multiple processors to execute different instructions on different data.

**Why doesn't doubling CPU cores always double performance?**

Sequential work, synchronization, communication, and load imbalance limit the benefit of additional cores. Amdahl's Law also limits maximum speedup.

# **Practice calculations with answers**

**Problem A: DMA transfer**

A device transfers 100 MB of data. The CPU would otherwise spend 20% of its time managing the transfer. What happens when DMA handles the data movement?

Answer: DMA reduces the CPU's data-copying workload. The CPU still configures the transfer and handles completion or errors. The exact CPU time saved depends on setup, driver, and completion overhead.

**Problem B: Parallel speedup**

A program takes 80 seconds on one core and 25 seconds on four cores.

Calculate speedup.

Speedup=80/25

=3.2

**Problem C: Parallel efficiency**

Using the previous problem:

Efficiency=(3.2/4)*100

=80%

**Problem D: Amdahl's Law**

A program has 75% parallelizable work. It runs on four cores. Assume perfect parallel execution of that portion.

Speedup=1/((1-0.75)+(0.75/4))

=1/(0.25+0.1875)

=2.29

Even with four cores, the maximum speedup under these assumptions is approximately 2.29.

## **Final revision**

| Topic             | Key point                                   |
| ----------------- | ------------------------------------------- |
| Polling           | CPU repeatedly checks device                |
| Interrupt         | Device signals CPU                          |
| DMA               | Transfers data with limited CPU involvement |
| Interrupt handler | Routine that handles an interrupt           |
| Bus               | Communication pathway                       |
| Memory-mapped I/O | Device registers use memory addresses       |
| Multi-core        | Multiple CPU cores                          |
| Concurrency       | Overlapping task progress                   |
| Parallelism       | Simultaneous execution                      |
| SIMD              | One instruction, multiple data              |
| MIMD              | Multiple instructions, multiple data        |
| Race condition    | Result depends on execution order           |
| Speedup           | Original time / New time                    |
| Efficiency        | Speedup / Number of cores                   |

# **Computer Organization and Architecture (COA) Assessment**

## **Section A: Number Systems and Binary Arithmetic**

### **Question 1. Convert binary&#x20;**`101101`**&#x20;into decimal.**

Answer:

101101_2

Expand using powers of 2:

=1(32)+0(16)+1(8)+1(4)+0(2)+1(1)

=32+8+4+1

45

### **Question 2. Convert decimal 156 into binary.**

Answer:

Repeated division by 2:

| Division | Remainder |
| -------- | --------- |
| 156 / 2  | 0         |
| 78 / 2   | 0         |
| 39 / 2   | 1         |
| 19 / 2   | 1         |
| 9 / 2    | 1         |
| 4 / 2    | 0         |
| 2 / 2    | 0         |
| 1 / 2    | 1         |

Read the remainders from bottom to top.

10011100_2

### **Question 3. Convert hexadecimal&#x20;**`3A7`**&#x20;into decimal.**

Answer:

3A7_{16}

Remember A = 10.

=3(16^2)+10(16^1)+7(16^0)

=768+160+7

935

### **Question 4. Calculate binary addition.**

```
  1011
+ 0110
------
 10001
```

Answer:

11+6=17

10001_2

Explanation: Binary addition follows the same carry principle as decimal addition, but each column uses base 2.

### **Question 5. What is the difference between overflow and carry?**

Answer:

- Carry occurs when an arithmetic operation produces a carry beyond a bit position.
- Overflow occurs when the mathematical result cannot fit within the available signed representation.

Example using 4-bit two's complement:

```
  0111  (+7)
+ 0001  (+1)
------
  1000  (-8)
```

The result is incorrect for signed 4-bit arithmetic because +8 cannot be represented.

This is signed overflow.

### **Question 6. Calculate the range of an 8-bit two's complement number.**

Answer:

Formula:

-2^{n-1} to 2^{n-1}-1

For 8 bits:

-2^7 to 2^7-1

-128 to +127

### **Question 7. Represent -13 using 8-bit two's complement.**

Answer:

First represent +13:

```
00001101
```

Invert all bits:

```
11110010
```

Add 1:

```
11110010
+       1
---------
11110011
```

11110011

### **Question 8. Why does a computer use two's complement?**

Answer:

Two's complement provides:

- A single representation for zero.
- Straightforward signed addition and subtraction.
- Hardware reuse for addition and subtraction.
- A simple representation for negative integers.

## **Section B: Floating-Point and Data Representation**

### **Question 9. What is IEEE 754?**

Answer:

IEEE 754 is a widely used standard for floating-point arithmetic.

It defines how floating-point values are represented and how operations behave.

A 32-bit single-precision number contains:

| Field    | Bits |
| -------- | ---- |
| Sign     | 1    |
| Exponent | 8    |
| Fraction | 23   |

A 64-bit double-precision number contains:

| Field    | Bits |
| -------- | ---- |
| Sign     | 1    |
| Exponent | 11   |
| Fraction | 52   |

### **Question 10. Why does JavaScript produce this result?**

```
console.log(0.1 + 0.2);
```

Output:

```
0.30000000000000004
```

Answer:

JavaScript uses IEEE 754 double-precision floating-point numbers for ordinary numeric values.

Some decimal fractions cannot be represented exactly in binary.

The stored approximations produce a small rounding difference.

For currency, use integer minor units such as paise or an appropriate decimal arithmetic library.

### **Question 11. What is the difference between big-endian and little-endian?**

Answer:

Both describe byte ordering when storing multi-byte values.

Suppose a 32-bit value is:

```
0x12345678
```

Big-endian memory layout:

```
Address 0: 12
Address 1: 34
Address 2: 56
Address 3: 78
```

Little-endian memory layout:

```
Address 0: 78
Address 1: 56
Address 2: 34
Address 3: 12
```

Big-endian stores the most significant byte first. Little-endian stores the least significant byte first.

### **Question 12. What is the difference between volatile and non-volatile memory?**

Answer:

- Volatile memory loses stored contents when power is removed.
- Non-volatile memory retains stored contents without power.

Examples:

| Volatile  | Non-volatile |
| --------- | ------------ |
| Registers | SSD          |
| CPU cache | HDD          |
| RAM       | Flash memory |

## **Section C: CPU Organization and Instructions**

### **Question 13. What are the main components of a CPU?**

Answer:

The main components include:

- ALU: Performs arithmetic and logical operations.
- Control Unit: Coordinates instruction execution.
- Registers: Store immediately needed values.
- Cache: Stores frequently accessed data.
- Internal buses and interconnects: Transfer information between components.

### **Question 14. Explain the fetch-decode-execute cycle.**

Answer:

The CPU repeatedly performs these steps:

1. Fetch the next instruction.
2. Decode the instruction.
3. Read the required operands.
4. Execute the operation.
5. Access memory if required.
6. Write back the result.
7. Update the instruction address and continue.

This is a simplified instruction execution model.

### **Question 15. What is the difference between MAR and MDR?**

Answer:

| MAR                        | MDR                          |
| -------------------------- | ---------------------------- |
| Memory Address Register    | Memory Data Register         |
| Holds the memory address   | Holds data being transferred |
| Identifies where to access | Holds what is transferred    |

Example:

To read address 1000:

- MAR receives 1000.
- Memory returns its contents.
- MDR receives the returned data.

### **Question 16. What is an addressing mode?**

Answer:

An addressing mode specifies how an instruction identifies its operand.

Examples:

- Immediate: Operand value is included in the instruction.
- Register: Operand is in a register.
- Direct: Instruction contains a memory address.
- Indirect: Instruction identifies a location containing the effective address.
- Indexed: Address is calculated using a base and index.
- Base-plus-offset: Address is calculated using a base register and displacement.

### **Question 17. What is the role of the Program Counter?**

Answer:

The Program Counter stores the address of the next instruction to be fetched, subject to control-flow changes such as branches and jumps.

### **Question 18. What is a stack pointer?**

Answer:

The Stack Pointer stores information identifying the current top of the stack.

The stack supports:

- Function calls.
- Return addresses.
- Local variables.
- Saved registers.
- Temporary data.

The exact stack growth direction depends on the architecture and calling convention.

## **Section D: Memory Hierarchy and Cache**

### **Question 19. Arrange these memory types from fastest to slowest.**

Registers, SSD, RAM, L1 cache, L3 cache, L2 cache.

Answer:

```
Registers
   ↓
L1 cache
   ↓
L2 cache
   ↓
L3 cache
   ↓
RAM
   ↓
SSD
```

This is a typical ordering. Actual performance varies by hardware.

### **Question 20. Why is SRAM used in cache and DRAM used in RAM?**

Answer:

SRAM is faster but more expensive and less dense.

DRAM is cheaper and offers higher storage density but requires refreshing.

Therefore:

- SRAM is commonly used for CPU cache.
- DRAM is commonly used for main memory.

### **Question 21. What is temporal locality?**

Answer:

The tendency to access the same memory location repeatedly within a short time.

Example: A loop repeatedly accesses its counter variable.

### **Question 22. What is spatial locality?**

Answer:

The tendency to access nearby memory locations.

Example: Sequentially traversing an array.

### **Question 23. Calculate cache hit ratio.**

A cache has 850 hits out of 1,000 accesses.

Answer:

Hit Ratio=850/1000

=85%

Miss ratio:

100% - 85% = 15%

### **Question 24. Calculate AMAT.**

Given:

- Cache hit time = 2 ns.
- Hit ratio = 90%.
- Miss penalty = 40 ns.

Answer:

Miss Rate=1-0.9=0.1

AMAT=2+(0.1 * 40)

=6 ns

### **Question 25. A direct-mapped cache has 16 lines. Which cache line receives memory block 45?**

Answer:

Line=45 mod 16

=13

### **Question 26. A 4-way set-associative cache contains 32 lines. Find the number of sets.**

Answer:

Sets= 32/4

 = 8

### **Question 27. In the previous cache, which set receives memory block 27?**

Answer:

Set=27 mod 8

 = 3

### **Question 28. Calculate the tag, index and offset bits.**

A direct-mapped cache has:

- Address size = 32 bits.
- Cache size = 64 KB.
- Cache-line size = 64 bytes.

Answer:

Number of cache lines:

(64 * 1024)/64 =1024

Index bits:

log_2(1024)=10

Offset bits:

log_2(64)=6

Tag bits:

32-10-6=16

Therefore:

| Field  | Bits |
| ------ | ---- |
| Tag    | 16   |
| Index  | 10   |
| Offset | 6    |

### **Question 29. What is the difference between write-through and write-back?**

Answer:

- Write-through updates the next memory level on every write.
- Write-back updates cache first and writes modified data to the next level later.

Write-back generally reduces memory traffic but needs dirty-bit tracking.

### **Question 30. What is a conflict miss?**

Answer:

A conflict miss occurs when multiple memory blocks compete for the same cache line or set, causing eviction even when other cache locations are available.

## **Section E: Pipelining and Performance**

### **Question 31. What is instruction pipelining?**

Answer:

Pipelining overlaps different stages of multiple instructions.

It improves throughput by allowing multiple instructions to be in progress simultaneously.

### **Question 32. What is the difference between latency and throughput?**

Answer:

- Latency: Time required to complete one operation.
- Throughput: Number of operations completed per unit time.

A pipeline can improve throughput without reducing the latency of an individual instruction.

### **Question 33. Calculate ideal pipeline execution time.**

A CPU has 5 stages. It executes 12 instructions. Each stage takes 2 ns.

Answer:

T=(k+n-1) * t

=(5+12-1)*2

=16 * 2

 = 32 ns

### **Question 34. Identify the hazard.**

```
I1: ADD R1, R2, R3
I2: SUB R4, R1, R5
```

Answer:

RAW data hazard.

I2 reads R1, which I1 produces.

Forwarding can often resolve this dependency without waiting for write-back.

### **Question 35. What are the three types of pipeline hazards?**

Answer:

| Type       | Meaning                    |
| ---------- | -------------------------- |
| Structural | Hardware resource conflict |
| Data       | Data dependency            |
| Control    | Branch or jump uncertainty |

### **Question 36. What is branch prediction?**

Answer:

Branch prediction estimates whether a conditional branch will be taken.

The CPU uses this prediction to continue fetching instructions without waiting for the branch to resolve.

### **Question 37. Calculate CPU execution time.**

Given:

- Instruction count = 20 million.
- CPI = 2.
- Clock rate = 4 GHz.

Answer:

CPU Time=Instruction Count times CPI/Clock Rate

=(20 * 10^6 * 2)/(4*10^9)

=0.01 seconds

Answer: 10 milliseconds.

### **Question 38. Which CPU is faster?**

CPU A:

- Clock rate = 2 GHz.
- CPI = 1.

CPU B:

- Clock rate = 3 GHz.
- CPI = 2.

Assume equal instruction counts.

Answer:

Execution time is proportional to:

CPI/Clock Rate

CPU A:

1/2=0.5

CPU B:

2/3 ~= 0.667

CPU A is faster for the same instruction count.

### **Question 39. Calculate Amdahl's Law speedup.**

80% of a program is improved by a factor of 5.

Answer:

Speedup= 1/((1-P)+ P/S))

= 1/(0.2+ (0.8/5))

= 1/(0.2+0.16)

=2.78

The overall program becomes approximately 2.78 times faster.

### **Question 40. What is the difference between RISC and CISC?**

Answer:

RISC generally uses simpler, more regular instruction designs.

CISC provides a richer and often more complex instruction set.

Examples:

- RISC: ARM, RISC-V.
- CISC: x86-64.

Modern implementations combine sophisticated techniques, so the traditional distinction is not absolute.

## **Section F: I/O Systems**

### **Question 41. What is polling?**

Answer:

Polling means the CPU repeatedly checks a device's status to see whether it needs attention.

### **Question 42. What is an interrupt?**

Answer:

An interrupt is a signal that causes the CPU to handle an event through an appropriate interrupt handler.

### **Question 43. What is DMA?**

Answer:

DMA allows data to move between an I/O device and memory with limited CPU involvement.

The CPU typically configures the transfer and handles its completion.

### **Question 44. Compare polling, interrupts and DMA.**

Answer:

| Technique  | Main responsibility                         |
| ---------- | ------------------------------------------- |
| Polling    | CPU repeatedly checks device                |
| Interrupts | Device notifies CPU                         |
| DMA        | Transfers data with limited CPU involvement |

### **Question 45. What is memory-mapped I/O?**

Answer:

Device registers are assigned addresses in the processor's memory address space.

The CPU accesses them using normal memory load/store instructions.

### **Question 46. What is the difference between data, address and control buses?**

Answer:

- Data bus: Carries actual data.
- Address bus: Identifies the memory location or device register.
- Control bus: Carries read, write and other control signals.

## **Section G: Parallel Processing**

### **Question 47. What is the difference between concurrency and parallelism?**

Answer:

Concurrency means multiple tasks make progress during overlapping periods.

Parallelism means multiple tasks execute simultaneously.

### **Question 48. What is SIMD?**

Answer:

SIMD means Single Instruction, Multiple Data.

One vector instruction performs the same operation on multiple data elements.

Example: Adding four pairs of array values using one vector operation.

### **Question 49. What is MIMD?**

Answer:

MIMD means Multiple Instruction, Multiple Data.

Multiple processing units execute different instructions on different data.

Example: Different CPU cores running independent threads.

### **Question 50. Why doesn't doubling CPU cores always double performance?**

Answer:

Because some program sections remain sequential.

Other limitations include:

- Synchronization overhead.
- Communication overhead.
- Memory bandwidth.
- Load imbalance.
- Thread scheduling.

Amdahl's Law explains the fundamental limitation imposed by sequential work.

# **Section H: Practical Google-style scenarios**

### **Scenario 1: A program performs repeated array operations. Why might sequential array traversal be faster than random access?**

Answer:

Sequential traversal benefits from spatial locality.

The CPU cache fetches memory in cache lines. Nearby array elements are likely to be available when needed.

Random access often has poorer spatial locality and can cause more cache misses.

### **Scenario 2: A program spends most of its time waiting for memory. Will increasing CPU clock speed solve the problem?**

Answer:

Not necessarily.

The bottleneck is memory latency or bandwidth.

A faster CPU clock does not automatically make RAM faster.

Useful approaches include:

- Improving cache locality.
- Reducing memory accesses.
- Improving data layout.
- Increasing cache hit ratio.
- Using prefetching where appropriate.

### **Scenario 3: Two instructions use the same register, and the second needs the result of the first. What should the CPU do?**

Answer:

This is a RAW data hazard.

The processor can use forwarding if the result is ready.

Otherwise, it inserts stalls until the value becomes available.

### **Scenario 4: A conditional branch is frequently mispredicted. What happens?**

Answer:

The CPU discards instructions fetched or executed along the incorrect predicted path.

It redirects execution to the correct path.

This causes a performance penalty called a branch misprediction penalty.

### **Scenario 5: A computer copies a large file from an SSD to RAM. Why is DMA useful?**

Answer:

DMA transfers data without requiring the CPU to manually copy every piece.

The CPU configures the transfer and handles completion. This reduces CPU workload.

### **Scenario 6: A multi-threaded program produces inconsistent counter values. What is the likely cause?**

Answer:

A race condition.

Multiple threads access and modify shared data without adequate synchronization.

Use a mutex or an appropriate atomic operation.

### **Scenario 7: A four-core CPU executes a program only 1.5 times faster than a single-core CPU. Is the CPU faulty?**

Answer:

Not necessarily.

The program might have:

- A large sequential section.
- Synchronization overhead.
- Uneven workload distribution.
- Memory bottlenecks.
- Limited parallelizable work.

More cores do not guarantee proportional speedup.

### **Scenario 8: Why does a cache need a tag?**

Answer:

Multiple memory blocks can map to the same cache line or set.

The index selects the location. The tag identifies which memory block is currently stored there.

Without the tag, the CPU cannot reliably determine whether the requested block is present.

# **Rapid-fire interview revision**

| Question                        | Answer                                         |
| ------------------------------- | ---------------------------------------------- |
| Fastest CPU storage?            | Registers                                      |
| Common cache technology?        | SRAM                                           |
| Common RAM technology?          | DRAM                                           |
| Does SRAM require refresh?      | No                                             |
| Does DRAM require refresh?      | Yes                                            |
| What is a cache line?           | Fixed-size block transferred into cache        |
| What is a dirty bit?            | Indicates modified cache data                  |
| What is LRU?                    | Least Recently Used replacement                |
| What is PC?                     | Program Counter                                |
| What is IR?                     | Instruction Register                           |
| What is ALU?                    | Arithmetic Logic Unit                          |
| What is CPI?                    | Average cycles per instruction                 |
| What is a pipeline bubble?      | Empty pipeline slot                            |
| What is forwarding?             | Direct transfer of a result between stages     |
| What is a branch misprediction? | Incorrect branch prediction                    |
| What is DMA?                    | Direct Memory Access                           |
| What is SIMD?                   | Single Instruction, Multiple Data              |
| What is MIMD?                   | Multiple Instruction, Multiple Data            |
| What is memory-mapped I/O?      | Device registers in memory address space       |
| What is Amdahl's Law?           | Limits total speedup from partial optimization |
